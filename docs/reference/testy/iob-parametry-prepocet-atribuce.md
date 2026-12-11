# Testy IOB: parametry, přepočet, atribuce, strop G2 a mobil

**Vlastník oblasti:** vývoj / testy parametrů a přepočtu aktivního inzulinu, atribuce IOB, stropu G2 a mobilních karet.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_iob_attribution_phase0_2026_08.py` | `96932853ff113dbb921f6585e2e0678fa655b74ebe49bac9d69f59ce3063d936` | 291 |
| `backend/tests/test_iob_parametry_2026_10_02.py` | `a705b7a4f85fd62d81df6d43a42258672600e961f8e984ae48584076e1e7369a` | 499 |
| `backend/tests/test_iob_prepocet_neblokuje_2026_09_25.py` | `026f16233d304c5ec55f59873deb18efd4d993f1aa4cdd83852beafc5f3f611c` | 359 |
| `backend/tests/test_nightly_model_c_confirm_iobp2.py` | `2a8c6f963d31e89c9a9014d2a0d2342ce757fbe3e4b85287bb560739b380be87` | 109 |
| `backend/tests/test_r3_hranice_a1_zbytek_iob_2026_10_03.py` | `efd83536ba7db049b6726bb0cb0bac373f99ea4178404bb80062bb6dcf9014aa` | 35 |
| `mobile/test/iob_nabeh_nanecisto_2026_10_02_test.dart` | `a6abde397238950c70501334f137fcd27630c516e4085a5826b026c86501b86e` | 132 |
| `mobile/test/presentation/c3_krizek_n3_pasmo_iob_2026_10_03_test.dart` | `2c579c2edabd3a1f4882b2af6266c2962fdfdf429ae5c95819dca10ebd2ae245` | 41 |
| `mobile/test/utils/iob_parametry_2026_10_02_test.dart` | `0b433be4a3735b83ca752c9cce8d63afc0734e8f0a3fccb8b19e9a53a50c4d86` | 628 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Testy IOB: model a DB parametry](iob-model-a-parametry.md) · [Aktivní inzulin](../../medicina/iob.md) · [Dávka](../../medicina/davka.md) · [Mobilní IOB](../../technika/iob-mobil.md) · [Výběr dávek v bolusové službě](../../technika/bolus-omezeni-iob.md) · [Náběh IOB](../../technika/iob-nabeh.md) · [Korekční upozornění](../../technika/korekcni-upozorneni.md)

Osm testových modulů navazuje na [testy modelu IOB](iob-model-a-parametry.md). Hlídají parametry aktivního inzulinu nastavitelné pro každého uživatele na serveru i v mobilu, přepočet časové osy IOB, který nesmí blokovat uložení dávky, informativní atribuci IOB k jídlu bez vlivu na dávku, hranici stropu G2, odhad náběhu „nanečisto“, skrývání rady N3 a zmrazené výzkumné artefakty modelu C nad daty IOBP2. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 198 evidovaných identit: 91 terminálních test cases, 72 vlastních pomocných definic, 20 registračních kořenů (pět serverových modulů jako celek, tři mobilní `main`, jejich skupiny a lifecycle `setUpAll`, `setUp` a `tearDown`) a 15 vnořených callbacků. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky a vazba na výpočetní karty

Dávky a IOB jsou v jednotkách inzulinu U, glykemie v mmol/l, DIA (doba působení) a vrchol v minutách. Zbývající podíl dávky je bezrozměrný v intervalu 0 až 1. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet IOB, dávky ani omezení tato stránka nemění ani nehodnotí.

- [CALC-IOB](../../medicina/iob.md) — rovnice zbývajícího podílu, agregace a výchozí tabulka serverových funkcí.
- [CALC-IOB-PARAMETRY](../../medicina/iob.md) — validace, efektivní sada parametrů podle podtypu a času, šablona v1 a zachované parametry migrovaného účtu.
- [CALC-IOB-OKNO](../../medicina/iob.md) — serverová časová osa a okna přepočtu.
- [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md) — mobilní kalkulátor, jeho tabulka a cache parametrů.
- [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md) — celkový a přiřazený IOB bolusové služby.
- [CALC-DAVKA](../../medicina/davka.md) — složky doporučené dávky.
- [CALC-IOB-AUTORITA](../../medicina/davka.md) — který IOB vstupuje do dávky.
- [CALC-DAVKA-GUARDY](../../medicina/davka.md) — omezení dávky včetně stropu G2 a upozornění na 40 % TDD.
- [CALC-IOB-UI-PREVIEW](../../technika/iob-nastaveni-obrazovka.md) — živý příklad IOB na obrazovce nastavení.
- [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md) — informační rady ke korekci a jejich skrývání.

Komentáře a docstringy testů uvádějí záměr a odvození čísel. Jde o tvrzení autora testu, ne o nový výpočet této reference. Kde komentář nebo název testu odporuje kódu, platí kód; rozpor je uveden v mezích případu.

## Modul 1: `test_iob_attribution_phase0_2026_08.py`

**Zdroj:** `backend/tests/test_iob_attribution_phase0_2026_08.py`

Serverový modul hlídá fázi 0 atribuce aktivního inzulinu: bolusová služba smí k odpovědi přidat informativní rozpad IOB na část navázanou na jídlo a volnou část, ale doporučená dávka se má počítat stejně jako dřív, tedy odečtem celého aktuálního IOB. Tři případy jdou přes celý [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) nad atrapou databáze `FakeDb`, která vrací připravené výsledky v pořadí volání; obsah SQL dotazů proto tyto případy nedokládají. Dva případy volají čistou funkci [`build_iob_breakdown`](../backend/bolus-omezeni-iob.md#symbol-458934123fd49356) a dva funkce přiřazeného IOB [`_compute_matched_iob`](../backend/bolus-omezeni-iob.md#symbol-5b5a43c5d1311e9a) a [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9). Modul importuje z `tests/test_bolus_golden.py` autouse fixture `bez_vypocteneho_isf` (podle komentáře drží vypočtený ISF mimo atrapu DB); ten modul patří do odložené dávky a v tomto balíku se nečetl, proto její účinek popisuji jen podle komentáře.

### Dohledatelné test cases

<a id="symbol-1034e91caf16b44c"></a>
#### 1. Dávka je stejná, ať atribuce vrátí cokoli

**ID:** `SYMBOL-1034e91caf16b44c` · **Funkce:** `157–194` · **Původní název:** `test_dose_is_bit_identical_whatever_attribution_returns`

**Příprava:** `detect_delayed_absorption` nahrazuje `_no_pizza`, [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) vrací 1,5 U přes `_server_iob`. Tři výpočty přes `_suggest`: A s dotazem na přiřazený IOB (`_db(with_probe=True)`), B s náhradou [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9) helperem `_huge` (99 U), C s náhradou `_boom`, která vyhodí výjimku.

**Požadovaný assert contract:** Varianta A vrací `suggested_dose == 5.5` U a `breakdown["iob_adjustment"] == -1.5` U. Otisk odpovědi bez atribučních polí (`_dose_fingerprint`) je u A, B i C přesně stejný.

**Meze:** Komentář testu skládá 5,5 U jako jídlo 6,0 + korekce (8,0 − 6,0) / 2,0 − IOB 1,5; jde o poznámku autora testu, ne nový výpočet. Jediná sada vstupů. Atrapa DB ignoruje dotazy. Zprávy asercí jsou pokyny autora testu, co dělat při selhání. Fixture `bez_vypocteneho_isf` se nečetla. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md), [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md).

<a id="symbol-fb761fe7c0d7a05e"></a>
#### 2. Chyba atribuce neshodí výpočet dávky

**ID:** `SYMBOL-fb761fe7c0d7a05e` · **Funkce:** `197–215` · **Původní název:** `test_attribution_failure_does_not_crash_the_calculator`

**Příprava:** Stejné náhrady jako výše; [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9) nahrazuje `_boom` s výjimkou `RuntimeError`. Jeden výpočet přes `_suggest(_db(with_probe=False))`.

**Požadovaný assert contract:** `suggested_dose == 5.5` U, `iob_breakdown is None`, `breakdown["iob_matched"] == 0.0` a `breakdown["iob_free"] == 1.5` U.

**Meze:** Jen jeden typ výjimky. Docstring vykládá `None` jako „nevím“; test ověřuje jen hodnotu, ne zobrazení v mobilu. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md).

<a id="symbol-4c45d4e20acea9d6"></a>
#### 3. Tvar a součet informativního rozpadu IOB

**ID:** `SYMBOL-4c45d4e20acea9d6` · **Funkce:** `222–248` · **Původní název:** `test_iob_breakdown_shape_and_arithmetic`

**Příprava:** Náhrada `_attr` vrací přiřazený IOB 0,9 U a jednu dávku 6,0 U podanou před 95 min se zbytkem 0,9 U. Celkový IOB je 1,5 U.

**Požadovaný assert contract:** `iob_breakdown` není `None`; `total == 1.5`, `meal_attributed == 0.9`, `correction == 0.6` (U); `round(meal_attributed + correction, 2) == total`; `informational_only is True`, `phase == 0` a `meal_doses` je přesně připravený seznam. Dávka zůstává `5.5` U a `iob_adjustment == -1.5` U.

**Meze:** Neověřuje text pro mobil zmíněný v docstringu ani případ, kdy by přiřazený IOB převýšil celkový. Vazba: [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-a03ce4247960df6c"></a>
#### 4. Čistá funkce rozpadu a její „nevím“

**ID:** `SYMBOL-a03ce4247960df6c` · **Funkce:** `251–262` · **Původní název:** `test_build_iob_breakdown_is_pure_and_failsafe`

**Příprava:** Přímá volání [`build_iob_breakdown`](../backend/bolus-omezeni-iob.md#symbol-458934123fd49356) bez DB.

**Požadovaný assert contract:** Pro `current_iob=3.0`, `matched_iob=2.0`, `free_iob=1.0`, `meal_doses=[]` vrací `total == 3.0`, `meal_attributed == 2.0`, `correction == 1.0` a `meal_doses == []`. Při `meal_doses=None` i při `matched_iob=None` a `free_iob=None` vrací `None`.

**Meze:** Pole `informational_only` a `phase` zde nekontroluje. Vazba: [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md).

<a id="symbol-66920c799daf2a6a"></a>
#### 5. Prázdný seznam dávek není „nevím“

**ID:** `SYMBOL-66920c799daf2a6a` · **Funkce:** `265–269` · **Původní název:** `test_empty_list_is_not_the_same_as_none`

**Příprava:** Volání [`build_iob_breakdown`](../backend/bolus-omezeni-iob.md#symbol-458934123fd49356) s `current_iob=1.0`, `matched_iob=0.0`, `free_iob=1.0` a `meal_doses=[]`.

**Požadovaný assert contract:** Výsledek není `None`.

**Meze:** Obsah výsledku nekontroluje; reakci mobilu z docstringu neověřuje. Vazba: [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md).

<a id="symbol-f56d08481a297e54"></a>
#### 6. Obal přiřazeného IOB vrací jen číslo

**ID:** `SYMBOL-f56d08481a297e54` · **Funkce:** `276–282` · **Původní název:** `test_matched_iob_wrapper_returns_only_the_float`

**Příprava:** [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9) nahrazuje `_attr`, která vrací 1,23 U a jednu dávku.

**Požadovaný assert contract:** `await bcs._compute_matched_iob(None, 1) == 1.23` ([`_compute_matched_iob`](../backend/bolus-omezeni-iob.md#symbol-5b5a43c5d1311e9a)).

**Meze:** DB se nepředává (`None`); ověřuje jen rozbalení dvojice. Vazba: [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md).

<a id="symbol-4f37945ff65b0ab8"></a>
#### 7. Bez navázaných dávek jeden dotaz a nula

**ID:** `SYMBOL-4f37945ff65b0ab8` · **Funkce:** `285–291` · **Původní název:** `test_no_linked_doses_returns_zero_and_empty_detail`

**Příprava:** `FakeDb` s jediným výsledkem `FakeResult(scalar=0)`.

**Požadovaný assert contract:** [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9)`(db, 1)` vrací `(0.0, [])` a `db.remaining == 0`, tedy spotřeboval právě jeden připravený výsledek.

**Meze:** Obsah dotazu ani filtry účtu neověřuje. Vazba: [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-iob-attribution-phase0-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_iob_attribution_phase0_2026_08.py` · **Umístění:** `1–291` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje fázi 0 atribuce IOB: jen zobrazení, doporučená dávka se dál počítá odečtem celého `current_iob`, a golden sada `tests/test_bolus_golden.py` má podle něj projít beze změny. Importuje `services.meal_protocol_service` jako `mps`, `bolus_calculator_service` jako `bcs` a autouse fixture `bez_vypocteneho_isf` z `tests.test_bolus_golden`. Na úrovni modulu jsou konstanty `_ATTRIBUTION_KEYS = {"iob_breakdown"}` a `_ATTRIBUTION_BREAKDOWN_KEYS = {"iob_matched", "iob_free"}` (ř. 141–142) bez vlastní identity. Nemá `pytestmark`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Docstring doporučuje běh s `--noconftest`; je to projektový pokyn, ne zde provedený běh.

<a id="symbol-c8522195e4fac14c"></a>
#### `setup_schema`

**ID:** `SYMBOL-c8522195e4fac14c` · **Umístění:** `35–36` · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 34), která jen předá řízení (`yield`) a nic nepřipraví. Nahrazuje stejnojmennou fixture z `conftest.py`, aby modul nepotřeboval PostgreSQL; ta se zde nečetla. Žádný případ ji nežádá jménem.

<a id="symbol-b004776510786d34"></a>
#### `FakeResult`

**ID:** `SYMBOL-b004776510786d34` · **Umístění:** `39–52` · **Role:** pomocná definice

Náhrada výsledku `db.execute()` se třemi připravenými odpověďmi: seznam pro `scalars().all()`, skalár a řádek pro `fetchone()`. Logiku dotazu nemá. Použití: 1 z 7 případů modulu ([`test_no_linked_doses_returns_zero_and_empty_detail`](#symbol-4f37945ff65b0ab8)); v definici [`_db`](#symbol-cd1eed163d0dc043).

<a id="symbol-2aa40ea8735a0b00"></a>
#### `FakeResult.__init__`

**ID:** `SYMBOL-2aa40ea8735a0b00` · **Umístění:** `40–43` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-b004776510786d34)

Vstupy jen jako klíčová slova `scalars_all=None`, `scalar=None`, `fetchone=None`. Chybějící `scalars_all` nahradí prázdným seznamem, ostatní uloží beze změny.

<a id="symbol-2461e146dd75c095"></a>
#### `FakeResult.scalars`

**ID:** `SYMBOL-2461e146dd75c095` · **Umístění:** `45–46` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-b004776510786d34)

Vrátí `SimpleNamespace` s atributem `all`, vnořeným callbackem, a napodobí tak řetězec `result.scalars().all()`.

<a id="symbol-616de5d5f8d9c51f"></a>
#### `FakeResult.scalar`

**ID:** `SYMBOL-616de5d5f8d9c51f` · **Umístění:** `48–49` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-b004776510786d34)

Vrátí uložený skalár. Podle komentářů `_db` jde o odpovědi existenčních a počtových dotazů.

<a id="symbol-4fbde89130530bd4"></a>
#### `FakeResult.fetchone`

**ID:** `SYMBOL-4fbde89130530bd4` · **Umístění:** `51–52` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-b004776510786d34)

Vrátí uložený řádek; v `_db` je to profil z `_profile_row`.

<a id="symbol-48e9d45138226174"></a>
#### `FakeDb`

**ID:** `SYMBOL-48e9d45138226174` · **Umístění:** `55–81` · **Role:** pomocná definice

Náhrada asynchronní DB session: `execute` vrací připravené výsledky v pořadí volání, `add` sbírá objekty do `added`, `commit` nastaví `committed`, `refresh` doplní chybějící `id`. Dotazy ani parametry nečte, takže test nedokládá obsah SQL. Žádný případ `added` ani `committed` nekontroluje. Použití: 1 z 7 případů modulu ([`test_no_linked_doses_returns_zero_and_empty_detail`](#symbol-4f37945ff65b0ab8)); v definici [`_db`](#symbol-cd1eed163d0dc043).

<a id="symbol-a76205e4466b9a98"></a>
#### `FakeDb.__init__`

**ID:** `SYMBOL-a76205e4466b9a98` · **Umístění:** `56–59` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-48e9d45138226174)

Vstup: posloupnost výsledků. Uloží její kopii jako seznam a nastaví `added = []` a `committed = False`.

<a id="symbol-a8a95e64238c66d2"></a>
#### `FakeDb.execute`

**ID:** `SYMBOL-a8a95e64238c66d2` · **Umístění:** `61–64` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-48e9d45138226174)

Asynchronní metoda s libovolnými argumenty, které ignoruje. Při prázdné frontě vyhodí `AssertionError` se zprávou, že `suggest_dose` provedl víc dotazů, než test čekal; jinak odebere a vrátí první výsledek. Mění vnitřní frontu.

<a id="symbol-d02996bb9acc5677"></a>
#### `FakeDb.add`

**ID:** `SYMBOL-d02996bb9acc5677` · **Umístění:** `66–67` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-48e9d45138226174)

Přidá objekt do seznamu `added`. Nic nevrací.

<a id="symbol-3a5303ce058d9b0d"></a>
#### `FakeDb.commit`

**ID:** `SYMBOL-3a5303ce058d9b0d` · **Umístění:** `69–70` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-48e9d45138226174)

Asynchronně nastaví `committed = True`. Skutečný commit neprobíhá.

<a id="symbol-72b0bd4b6d82d16f"></a>
#### `FakeDb.flush`

**ID:** `SYMBOL-72b0bd4b6d82d16f` · **Umístění:** `72–73` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-48e9d45138226174)

Asynchronní metoda bez účinku.

<a id="symbol-8b3c7a1cb7343e8c"></a>
#### `FakeDb.refresh`

**ID:** `SYMBOL-8b3c7a1cb7343e8c` · **Umístění:** `75–77` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-48e9d45138226174)

Pokud objekt nemá `id` nebo je `None`, nastaví mu `id = 999`. Napodobuje přidělení klíče databází.

<a id="symbol-6fda2976319a27db"></a>
#### `FakeDb.remaining`

**ID:** `SYMBOL-6fda2976319a27db` · **Umístění:** `80–81` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-48e9d45138226174)

Vlastnost (`@property` na ř. 79) vracející počet nespotřebovaných výsledků.

<a id="symbol-115c31a489dbe992"></a>
#### `_proto`

**ID:** `SYMBOL-115c31a489dbe992` · **Umístění:** `84–86` · **Role:** pomocná definice

Vstup `amount` (U). Vrátí `SimpleNamespace` protokolu jídla s jedinou akcí `{"type": "bolus", "amount": amount, "linked_to": "this_meal"}`. Bez účinků. Použití: v definici [`_db`](#symbol-cd1eed163d0dc043).

<a id="symbol-b44534c463317e71"></a>
#### `_profile_row`

**ID:** `SYMBOL-b44534c463317e71` · **Umístění:** `89–91` · **Role:** pomocná definice

Vrátí profil s cílovým rozmezím 4,0–8,0 mmol/l, cílem po jídle 6,0 mmol/l a ručním ISF 2,0 mmol/l na 1 U. Bez účinků. Použití: v definici [`_db`](#symbol-cd1eed163d0dc043).

<a id="symbol-5b8a5cea7923c43e"></a>
#### `_no_pizza`

**ID:** `SYMBOL-5b8a5cea7923c43e` · **Umístění:** `94–96` · **Role:** pomocná definice

Náhrada `detect_delayed_absorption`: přijme `db`, `user_id`, `meal_id` a libovolná klíčová slova a vrátí `{"detected": False}`, tedy bez zpožděného vstřebávání. Použití: 3 z 7 případů modulu ([`test_dose_is_bit_identical_whatever_attribution_returns`](#symbol-1034e91caf16b44c), [`test_attribution_failure_does_not_crash_the_calculator`](#symbol-fb761fe7c0d7a05e), [`test_iob_breakdown_shape_and_arithmetic`](#symbol-4c45d4e20acea9d6)).

<a id="symbol-1f473ce1e79673d4"></a>
#### `_server_iob`

**ID:** `SYMBOL-1f473ce1e79673d4` · **Umístění:** `99–102` · **Role:** pomocná definice

Továrna: vstup `value` (U), výstup asynchronní funkce `_inner`, která nahrazuje [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) a vrací pevný celkový IOB. Použití: 3 z 7 případů modulu ([`test_dose_is_bit_identical_whatever_attribution_returns`](#symbol-1034e91caf16b44c), [`test_attribution_failure_does_not_crash_the_calculator`](#symbol-fb761fe7c0d7a05e), [`test_iob_breakdown_shape_and_arithmetic`](#symbol-4c45d4e20acea9d6)).

<a id="symbol-93411ace3f151fde"></a>
#### `_server_iob._inner`

**ID:** `SYMBOL-93411ace3f151fde` · **Umístění:** `100–101` · **Role:** pomocná definice · **Vlastník:** [`_server_iob`](#symbol-1f473ce1e79673d4)

Přijme `db` a `user_id`, ignoruje je a vrátí zachycenou hodnotu `value` (U).

<a id="symbol-4e193926d300a38e"></a>
#### `_fresh_cgm_ts`

**ID:** `SYMBOL-4e193926d300a38e` · **Umístění:** `105–106` · **Role:** pomocná definice

Vrátí aktuální čas UTC minus 2 min jako čerstvé měření CGM. Výsledek závisí na skutečném čase běhu. Použití: 1 z 7 případů modulu ([`test_dose_is_bit_identical_whatever_attribution_returns`](#symbol-1034e91caf16b44c)); v definici [`_suggest`](#symbol-403794d7a4efca3c).

<a id="symbol-cd1eed163d0dc043"></a>
#### `_db`

**ID:** `SYMBOL-cd1eed163d0dc043` · **Umístění:** `109–127` · **Role:** pomocná definice

Vstup `with_probe` jen jako klíčové slovo. Vrátí `FakeDb` s výsledky v pořadí: kontrola směsného inzulinu (0), pět úspěšných protokolů po 6,0 U z `_proto`, profil z `_profile_row`, při `with_probe=True` navíc dotaz na přiřazený IOB (0), TDD (prázdné, tedy bez TDD), kontrola G10 (0) a historie protokolů (prázdná). Docstring uvádí stejnou sekvenci jako GOLDEN #1 v `test_bolus_golden.py`; to se zde neověřovalo. Použití: 3 z 7 případů modulu ([`test_dose_is_bit_identical_whatever_attribution_returns`](#symbol-1034e91caf16b44c), [`test_attribution_failure_does_not_crash_the_calculator`](#symbol-fb761fe7c0d7a05e), [`test_iob_breakdown_shape_and_arithmetic`](#symbol-4c45d4e20acea9d6)).

<a id="symbol-403794d7a4efca3c"></a>
#### `_suggest`

**ID:** `SYMBOL-403794d7a4efca3c` · **Umístění:** `130–136` · **Role:** pomocná definice

Zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) pro uživatele 1, jídlo 10, jednu porci, CGM 8,0 mmol/l, IOB 1,5 U, stabilní trend s rychlostí 0 a čerstvé měření z `_fresh_cgm_ts`. Vrátí odpověď služby. Použití: 3 z 7 případů modulu ([`test_dose_is_bit_identical_whatever_attribution_returns`](#symbol-1034e91caf16b44c), [`test_attribution_failure_does_not_crash_the_calculator`](#symbol-fb761fe7c0d7a05e), [`test_iob_breakdown_shape_and_arithmetic`](#symbol-4c45d4e20acea9d6)).

<a id="symbol-b27a9f3bd8db486d"></a>
#### `_dose_fingerprint`

**ID:** `SYMBOL-b27a9f3bd8db486d` · **Umístění:** `145–150` · **Role:** pomocná definice

Vstup: odpověď služby jako slovník. Vrátí kopii bez klíčů z `_ATTRIBUTION_KEYS` a s `breakdown` bez `iob_matched` a `iob_free`. Docstring ji popisuje jako vše, co ovlivní velikost dávky. Použití: 1 z 7 případů modulu ([`test_dose_is_bit_identical_whatever_attribution_returns`](#symbol-1034e91caf16b44c)).

<a id="symbol-4db7fbc43cbf3153"></a>
#### `test_dose_is_bit_identical_whatever_attribution_returns._huge`

**ID:** `SYMBOL-4db7fbc43cbf3153` · **Umístění:** `173–176` · **Role:** pomocná definice · **Vlastník:** [`test_dose_is_bit_identical_whatever_attribution_returns`](#symbol-1034e91caf16b44c)

Náhrada [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9) pro variantu B: vrátí přiřazený IOB 99,0 U a jednu dávku 99,0 U se zbytkem 99,0 U před 2 min. Záměrně nesmyslná hodnota.

<a id="symbol-60be0ca891f56f92"></a>
#### `test_dose_is_bit_identical_whatever_attribution_returns._boom`

**ID:** `SYMBOL-60be0ca891f56f92` · **Umístění:** `180–181` · **Role:** pomocná definice · **Vlastník:** [`test_dose_is_bit_identical_whatever_attribution_returns`](#symbol-1034e91caf16b44c)

Náhrada pro variantu C: vždy vyhodí `RuntimeError`.

<a id="symbol-f68be9a9ec1a770e"></a>
#### `test_attribution_failure_does_not_crash_the_calculator._boom`

**ID:** `SYMBOL-f68be9a9ec1a770e` · **Umístění:** `206–207` · **Role:** pomocná definice · **Vlastník:** [`test_attribution_failure_does_not_crash_the_calculator`](#symbol-fb761fe7c0d7a05e)

Náhrada [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9): vždy vyhodí `RuntimeError` s textem o vypršení DB.

<a id="symbol-980576d756670aaa"></a>
#### `test_iob_breakdown_shape_and_arithmetic._attr`

**ID:** `SYMBOL-980576d756670aaa` · **Umístění:** `230–232` · **Role:** pomocná definice · **Vlastník:** [`test_iob_breakdown_shape_and_arithmetic`](#symbol-4c45d4e20acea9d6)

Náhrada [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9): vrátí 0,9 U a jednu dávku 6,0 U se zbytkem 0,9 U, časem `_ts` (95 min zpět) a `minutes_ago` 95.

<a id="symbol-269cf6417eca5dc5"></a>
#### `test_matched_iob_wrapper_returns_only_the_float._attr`

**ID:** `SYMBOL-269cf6417eca5dc5` · **Umístění:** `278–280` · **Role:** pomocná definice · **Vlastník:** [`test_matched_iob_wrapper_returns_only_the_float`](#symbol-f56d08481a297e54)

Náhrada [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9): vrátí 1,23 U a jednu dávku 5,0 U se zbytkem 1,23 U a časem `"x"`.

## Modul 2: `test_iob_parametry_2026_10_02.py`

**Zdroj:** `backend/tests/test_iob_parametry_2026_10_02.py`

Serverový modul pokrývá parametry aktivního inzulinu nastavitelné pro každého uživatele (B7) bez databáze: shodu výpočtu u migrovaného uživatele s výpočtem před B7, golden čísla šablony v1 pro nové uživatele, validaci mezí a české hlášky, platnost parametrů v čase, službu načtení a uložení nad atrapou `_Db`, předání parametrů do bolusové služby a okna přestavby jídel a reportu. DB varianta téhož tématu je [DB modul parametrů IOB](iob-model-a-parametry.md#pymodule-test-iob-parametry-db-2026-10-02). Sdílený soubor `backend/tests/fixtures/iob_parametry_shoda_2026_10_02.json`, migrace `0101_iob_parametry.py` ani hodnoty konstant `PARAMETRY_PRED_B7`, `SABLONA_V1`, `PREDVOLBA_AAPS` a `SUBTYPY` se zde nečetly; případy, které na nich stojí, popisuji jen podle volání.

### Dohledatelné test cases

<a id="symbol-d84fa473d53a75f3"></a>
#### 1. Migrovaný uživatel: IOB bit po bitu jako před B7

**ID:** `SYMBOL-d84fa473d53a75f3` · **Funkce:** `67–77` · **Původní název:** `test_migrovany_uzivatel_iob_bit_po_bitu_stejny_jako_pred_b7_2026_10_02`

**Příprava:** Sada deseti dávek `_SADA_DAVEK` a parametry `_migrovany()`. Časy od `NOW − 2 h` po 5 min do `NOW + 6 h` (97 bodů).

**Požadovaný assert contract:** [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) bez parametrů, s `iob_params=par` a s `iob_params=ip.PARAMETRY_PRED_B7` vrací v každém bodě přesně stejnou dvojici (IOB v U, aktivní stav); porovnání je rovností, ne tolerancí.

**Meze:** Hodnoty `PARAMETRY_PRED_B7` se zde nečetly. Ověřuje shodu tří volání, ne hodnotu IOB. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-2ed088fed40a9b89"></a>
#### 2. Migrovaný uživatel: zapůsobený inzulin pro ISF beze změny

**ID:** `SYMBOL-2ed088fed40a9b89` · **Funkce:** `80–87` · **Původní název:** `test_migrovany_uzivatel_zapusobeny_inzulin_isf_beze_zmeny_2026_10_02`

**Příprava:** `_SADA_DAVEK`, parametry `_migrovany()`, okna tři hodiny začínající 1, 2, 3 a 4 h před `NOW`.

**Požadovaný assert contract:** [`insulin_acted_in_window`](../backend/iob-timeline.md#symbol-a2cc94d81dfda845) vrací s parametry a bez nich stejnou hodnotu (U) ve všech čtyřech oknech.

**Meze:** Jen čtyři okna; výpočet ISF samotný netestuje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-ce17341d1d7f623c"></a>
#### 3. Okno dávek migrovaného uživatele zůstává 300 min

**ID:** `SYMBOL-ce17341d1d7f623c` · **Funkce:** `90–93` · **Původní název:** `test_migrovany_uzivatel_okno_davek_300_min_jako_dnes_2026_10_02`

**Příprava:** Tři volání [`max_dia`](../backend/iob-timeline.md#symbol-354a51b3e83e8ffe).

**Požadovaný assert contract:** Bez argumentu, s `_migrovany()` i s `ip.PARAMETRY_PRED_B7` vrací `300` (min).

**Meze:** Neověřuje, kde se okno používá. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md), [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-efaa8649b23bdc41"></a>
#### 4. Tabulka před B7 a migrace 0101 opisují stejné hodnoty

**ID:** `SYMBOL-efaa8649b23bdc41` · **Funkce:** `96–109` · **Původní název:** `test_tabulka_pred_b7_je_dnesni_a_migrace_ji_opisuje_2026_10_02`

**Příprava:** Porovnání konstant a načtení souboru `backend/migrations/versions/0101_iob_parametry.py` přes `importlib`; test modul migrace vykoná jako Python import, nespouští migraci databáze.

**Požadovaný assert contract:** `PARAMETRY_PRED_B7 == INSULIN_SUBTYPE_PARAMS` a nejde o tentýž objekt; migrace má `revision == "0101"` a `down_revision == "0100"`; její `DNESNI` a `SABLONA_V1` převedené na slovníky `{"dia", "peak"}` se rovnají `ip.PARAMETRY_PRED_B7` a `ip.SABLONA_V1`; `MIGRACE_POZNAMKA` a `SABLONA_V1_ZDROJ` se shodují.

**Meze:** Soubor migrace se v tomto balíku nečetl. Shodu s daty v produkční DB test neověřuje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-20d0fa061842616d"></a>
#### 5. Golden čísla šablony v1 pro nového uživatele

**ID:** `SYMBOL-20d0fa061842616d` · **Funkce:** `116–126` · **Původní název:** `test_novy_uzivatel_golden_runbooku_v1_2026_10_02`

**Příprava:** Parametry nového účtu bez řádků: [`EfektivniIobParametry`](../backend/iob-parametry.md#symbol-d9fde66b275af073)`((), nahradni=ip.SABLONA_V1, bez_nastaveni=True)`. Dávky z `_d` v čase `NOW`.

**Požadovaný assert contract:** Fiasp 4,0 U po 120 min: s v1 `approx(1.26, abs=0.05)` U, bez parametrů `approx(0.96, abs=0.05)` U. NovoRapid 12,0 U po 180 min s v1 `approx(2.50, abs=0.05)` U. Fiasp 12,0 U po 180 min s v1 `approx(1.38, abs=0.05)` U. [`max_dia`](../backend/iob-timeline.md#symbol-354a51b3e83e8ffe)`(v1) == 360` min.

**Meze:** Golden hodnota dokládá očekávání programu, ne medicínskou správnost. Hodnoty `SABLONA_V1` se nečetly. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-0d110fb4d9896237"></a>
#### 6. Tabulka „kolik zbývá“ pro šablonu v1

**ID:** `SYMBOL-0d110fb4d9896237` · **Funkce:** `129–136` · **Původní název:** `test_kolik_zbyva_v1_tabulka_runbooku_2026_10_02`

**Příprava:** Parametry `ip.SABLONA_V1` pro `fiasp`, `humalog` a `novorapid`; stáří 2, 3 a 4 h.

**Požadovaný assert contract:** Zaokrouhlené procento zbývající dávky `round(100 * _iob_fraction_biexp(...))` ([`_iob_fraction_biexp`](../backend/iob-timeline.md#symbol-fccde6af6cf45ddb)) je pro Fiasp `(31, 11, 3)`, pro Humalog a NovoRapid `(45, 21, 7)`.

**Meze:** Docstring jmenuje jen Fiasp a Humalog; kód kontroluje navíc NovoRapid. Bezrozměrný podíl je převeden na celá procenta. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-38ce7c6f63f062b5"></a>
#### 7. Shoda se sdíleným souborem: IOB

**ID:** `SYMBOL-38ce7c6f63f062b5` · **Funkce:** `143–154` · **Původní název:** `test_shoda_server_mobil_fixture_iob_2026_10_02`

**Příprava:** Načte sdílený JSON `FIXTURE`. Dávky každého případu skládá přes `_d` (množství, minuty, podtyp, název, typ).

**Požadovaný assert contract:** Předvolby `migrace`, `loop` a `aaps` se rovnají `PARAMETRY_PRED_B7`, `SABLONA_V1` a `PREDVOLBA_AAPS`; případů je aspoň 8; pro každý [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) s parametry případu nebo jeho předvolbou dává IOB `approx(ocekavane_iob, abs=1e-9)` U.

**Meze:** Obsah souboru se nečetl. Helper `_d` nastavuje vždy `is_prime=False`; případné `is_prime` ze souboru serverová strana nepředává, mobilní protějšek ano. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-1b253d36e016c45e"></a>
#### 8. Shoda se sdíleným souborem: validace

**ID:** `SYMBOL-1b253d36e016c45e` · **Funkce:** `157–162` · **Původní název:** `test_shoda_server_mobil_fixture_validace_2026_10_02`

**Příprava:** Načte sdílený JSON `FIXTURE`, sekci `validace`.

**Požadovaný assert contract:** Položek je aspoň 10 a pro každou [`validuj`](../backend/iob-parametry.md#symbol-a3fa82b2068a5448)`(subtyp, dia, peak)` vrací přesně dvojici `(chyby, varovani)` ze souboru, včetně pořadí.

**Meze:** Obsah souboru se nečetl. Mobilní protějšek porovnává seznamy bez ohledu na pořadí. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-50f9d896853027ae"></a>
#### 9. Meze validace (devět sad)

**ID:** `SYMBOL-50f9d896853027ae` · **Funkce:** `180–181` · **Původní název:** `test_validace_mezi_2026_10_02`

**Příprava:** Parametrizace `@pytest.mark.parametrize` na řádcích 169–179 s devíti sadami (podtyp, DIA v min, vrchol v min). Jedno ID pokrývá všech devět běhů.

**Požadovaný assert contract:** [`validuj`](../backend/iob-parametry.md#symbol-a3fa82b2068a5448) vrací přesně: Fiasp 200/55 chyby `dia_mimo_meze`, `dia_krok`; jiný rychlý 600/75 `dia_mimo_meze`; Fiasp 360/30 `peak_mimo_meze`; Fiasp 240/55 bez chyb s varováním `dia_pod_5h`; NovoRapid 240/120 `peak_nad_polovinou_dia`; jiný rychlý 240/115 bez chyb s `dia_pod_5h`; Lyumjev 300/45 a NovoRapid 360/75 bez chyb a varování; neznámý `xyz` 360/75 `neznamy_subtyp`.

**Meze:** Komentář u sady 240/115 počítá 240 / 2 − 5 = 115 jako přípustnou mez vrcholu. Jiné kroky než uvedené netestuje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-277cffc0c02986b3"></a>
#### 10. Všechny předvolby i migrované hodnoty projdou validací

**ID:** `SYMBOL-277cffc0c02986b3` · **Funkce:** `184–189` · **Původní název:** `test_vsechny_predvolby_i_migrace_projdou_validaci_2026_10_02`

**Příprava:** Tabulky `PARAMETRY_PRED_B7`, `SABLONA_V1` a `PREDVOLBA_AAPS`, každý podtyp.

**Požadovaný assert contract:** [`validuj`](../backend/iob-parametry.md#symbol-a3fa82b2068a5448) vrací prázdný seznam chyb; varování se nekontrolují.

**Meze:** Hodnoty tabulek se zde nečetly; docstring uvádí u migrace DIA 240–300 min. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-901e0747738152be"></a>
#### 11. Hlášky validace česky a anglicky

**ID:** `SYMBOL-901e0747738152be` · **Funkce:** `192–198` · **Původní název:** `test_ceske_hlasky_validace_2026_10_02`

**Příprava:** Volání [`text_kodu`](../backend/iob-parametry.md#symbol-d683bfad9c7d2ae0) s kódem chyby, podtypem, DIA, vrcholem a jazykem.

**Požadovaný assert contract:** Česky: `dia_mimo_meze` (Fiasp 200/55) obsahuje „240–540 min“ a „Fiasp“; `peak_mimo_meze` (360/30) „35–100 min“; `dia_pod_5h` (240/55) „Kratší než 5 h“; `peak_nad_polovinou_dia` (jiný rychlý 240/120) „nejvýš 115 min“. Anglicky `dia_pod_5h` obsahuje „Shorter than 5 h“.

**Meze:** Kontroluje jen podřetězce, ne celé věty. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-a940479c2623d126"></a>
#### 12. Parametry platné k času (A6)

**ID:** `SYMBOL-a940479c2623d126` · **Funkce:** `221–231` · **Původní název:** `test_a6_parametry_podle_casu_2026_10_02`

**Příprava:** Historie z `_s_historii`: Fiasp 240/55 platil od `t0` do `t1`, od `t1` platí 360/55.

**Požadovaný assert contract:** [`k_casu`](../backend/iob-parametry.md#symbol-6352c7af0a94dec5) vrací pro Fiasp 240/55 sekundu před `t1`, 360/55 v `t1` a 240/55 i 200 dní před `t0` (nejstarší řádek platí zpětně). [`aktualni`](../backend/iob-parametry.md#symbol-a4406d90bf56e678) dává Fiasp 360/55 a NovoRapid 300/75, [`max_dia`](../backend/iob-parametry.md#symbol-9aac4f7c1ffe9ba0) 360 min. Čas bez zóny se bere jako UTC a dává 360/55.

**Meze:** Jen podtyp Fiasp mění historii. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-68bce030d8744ae7"></a>
#### 13. Změna nastavení nepřepíše starší body osy

**ID:** `SYMBOL-68bce030d8744ae7` · **Funkce:** `234–245` · **Původní název:** `test_zmena_nastaveni_neprepise_starsi_casovou_osu_2026_10_02`

**Příprava:** Historie z `_s_historii`; dávky Fiasp 4,0 U před 150 min a 2,0 U před 100 min.

**Požadovaný assert contract:** Ve 12 bodech po 5 min před `t1` dává [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) s historií stejnou dvojici jako bez parametrů. Pět minut po `t1` je IOB s historií větší než bez parametrů.

**Meze:** Testuje čistou funkci, ne uloženou časovou osu v DB. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md), [CALC-IOB-OKNO](../../medicina/iob.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-b0a89f82de8a6885"></a>
#### 14. Nová šablona nezmění existující uživatele

**ID:** `SYMBOL-b0a89f82de8a6885` · **Funkce:** `248–254` · **Původní název:** `test_nova_verze_sablony_nezmeni_existujici_uzivatele_2026_10_02`

**Příprava:** Šablona v2 s DIA 420 a vrcholem 75 min pro všechny `ip.SUBTYPY`; řádky migrovaného uživatele čtené ze soukromého atributu `_radky`.

**Požadovaný assert contract:** [`aktualni`](../backend/iob-parametry.md#symbol-a4406d90bf56e678) vrací přesně `ip.PARAMETRY_PRED_B7`.

**Meze:** Test sahá na soukromý atribut `_radky`; neověřuje chybějící podtyp, pro který by se šablona použila. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-97c47ce527aa75cb"></a>
#### 15. Odvolaný řádek bez náhrady vrací šablonu

**ID:** `SYMBOL-97c47ce527aa75cb` · **Funkce:** `257–263` · **Původní název:** `test_odvolany_radek_bez_nahrady_bere_sablonu_2026_10_02`

**Příprava:** Jediný řádek [`Radek`](../backend/iob-parametry.md#symbol-8d36517ee72cebff) Fiasp 240/55 platný od `NOW − 2 dny`, odvolaný v `NOW − 1 den`; výchozí náhradní tabulka.

**Požadovaný assert contract:** [`aktualni`](../backend/iob-parametry.md#symbol-a4406d90bf56e678) vrací pro Fiasp `ip.SABLONA_V1["fiasp"]`; [`k_casu`](../backend/iob-parametry.md#symbol-6352c7af0a94dec5) hodinu před odvoláním vrací 240/55.

**Meze:** Hodnota `SABLONA_V1` se nečetla. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-8969e008a5689750"></a>
#### 16. Uživatel bez řádků dostane šablonu v1 a varování v logu

**ID:** `SYMBOL-8969e008a5689750` · **Funkce:** `305–314` · **Původní název:** `test_a7_uzivatel_bez_radku_dostane_v1_a_varovani_2026_10_02`

**Příprava:** `ip.logger.warning` nahrazuje lambda, která zapisuje do seznamu `zapsano`. `_Db` se dvěma výsledky: prázdné řádky a prázdná šablona.

**Požadovaný assert contract:** [`efektivni_iob_parametry`](../backend/iob-parametry.md#symbol-28dd69ba15056bba)`(db, 42)` spotřebuje oba výsledky, vrací `bez_nastaveni is True` a `aktualni() == ip.SABLONA_V1`; první zápis do logu má událost `iob.parametry.bez_nastaveni` a `user_id == 42`.

**Meze:** Atrapa ignoruje dotazy; další zápisy logu nekontroluje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-858dd4caec391f87"></a>
#### 17. Migrovaný uživatel z DB: jeden dotaz a popis

**ID:** `SYMBOL-858dd4caec391f87` · **Funkce:** `317–331` · **Původní název:** `test_migrovany_uzivatel_z_db_jeden_dotaz_2026_10_02`

**Příprava:** ORM řádky jako `SimpleNamespace` pro každou položku `PARAMETRY_PRED_B7` se zdrojem `migrace`; `_Db` s jedním výsledkem.

**Požadovaný assert contract:** [`efektivni_iob_parametry`](../backend/iob-parametry.md#symbol-28dd69ba15056bba) spotřebuje jediný výsledek (komentář: šablona se nečte, když nic nechybí), `bez_nastaveni is False`, `aktualni() == PARAMETRY_PRED_B7`. [`popis_nastaveni`](../backend/iob-parametry.md#symbol-d54f081276b738ac) má u všech položek předvolbu `prevzato`, Fiasp `{"dia_min": 240, "peak_min": 55}`, `max_dia_min == 300` a předvolbu `loop` pro Fiasp 360/55.

**Meze:** Atrapa ignoruje dotazy. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-ba8f2b7f8d9400ae"></a>
#### 18. Serverový IOB kalkulačky bere parametry uživatele

**ID:** `SYMBOL-ba8f2b7f8d9400ae` · **Funkce:** `342–358` · **Původní název:** `test_server_iob_s_parametry_uzivatele_2026_10_02`

**Příprava:** Dávka Fiasp 4,0 U před 120 min podle skutečného `now` UTC. Helper `_iob` nastaví kontextovou proměnnou a zavolá [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8).

**Požadovaný assert contract:** Bez parametrů a s migrovanými parametry je IOB stejný a `approx(0.96, abs=0.02)` U; se šablonou v1 `approx(1.26, abs=0.02)` U.

**Meze:** Atrapa vrací dávku bez ohledu na dotaz; filtry dotazu neověřuje. Vazba: [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-cf8b4749143ee7ed"></a>
#### 19. Dekorátor nastaví a vrátí kontext parametrů

**ID:** `SYMBOL-cf8b4749143ee7ed` · **Funkce:** `361–373` · **Původní název:** `test_dekorator_nastavi_a_vrati_parametry_2026_10_02`

**Příprava:** Lokální `_f` obalená dekorátorem [`_s_iob_parametry`](../backend/bolus-pomocne.md#symbol-a1f45c0b3fc2ef16).

**Požadovaný assert contract:** `_f(2, iob_parametry=par) == 4`, `_f(3) == 6`; uvnitř viděné hodnoty jsou `[par, None]` a po volání je kontext `None`.

**Meze:** Neověřuje souběh více úloh. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-edda8465c9cb4614"></a>
#### 20. Router: přímé volání bez parametrů

**ID:** `SYMBOL-edda8465c9cb4614` · **Funkce:** `376–388` · **Původní název:** `test_router_primym_volanim_bez_parametru_2026_10_02`

**Příprava:** Import `fastapi.Depends` a `routers.bolus_calculator`.

**Požadovaný assert contract:** [`_jen_parametry`](../backend/bolus-router.md#symbol-83be5f1ca5d34859) vrací pro značku `Depends(_iob_parametry_uzivatele)` ([`_iob_parametry_uzivatele`](../backend/bolus-router.md#symbol-7ab3f1e60f2effeb)) `None` a pro předané parametry tentýž objekt. Funkce `suggest`, `korekce` a `confirm` mají v signatuře parametr `iob_parametry`.

**Meze:** Žádný HTTP požadavek; kontrola signatury, ne chování endpointu. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-8ca51a24c08e5f70"></a>
#### 21. Uložení mimo meze vrátí 422 a nic neuloží

**ID:** `SYMBOL-8ca51a24c08e5f70` · **Funkce:** `395–421` · **Původní název:** `test_put_mimo_meze_422_cesky_nic_neulozi_2026_10_02`

**Příprava:** `_Db([])`, jejíž `execute` nahrazuje `_profil` (jediný dotaz na profil kvůli jazyku). Tělo se třemi položkami: Fiasp 200/55, jiný rychlý 600/75, Fiasp 360/30.

**Požadovaný assert contract:** [`put_iob_nastaveni`](../backend/iob-api.md#symbol-f7662a0e4d338a9d) vyhodí `HTTPException` se stavem 422; `detail["kod"] == "iob_parametry_neplatne"`, kódy chyb jsou přesně `["dia_mimo_meze", "dia_krok", "dia_mimo_meze", "peak_mimo_meze"]`, `zprava` obsahuje „doba působení“; nic se nepřidalo a proběhl rollback.

**Meze:** Volá funkci routeru přímo, ne přes HTTP; profil uživatele chybí. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-02aef383e1159321"></a>
#### 22. Uložení 240 min s varováním a auditem

**ID:** `SYMBOL-02aef383e1159321` · **Funkce:** `424–443` · **Původní název:** `test_ulozeni_240_min_s_varovanim_a_audit_logem_2026_10_02`

**Příprava:** Existující řádek Fiasp 360/55 se zdrojem `vychozi_v1`; [`uloz_nastaveni`](../backend/iob-parametry.md#symbol-3b8afeafdb7a6391) s Fiasp 240/55, předvolbou `vlastni` a časem `NOW`.

**Požadovaný assert contract:** Varování jsou `["dia_pod_5h"]`; starý řádek má `revoked_at == NOW`; přibyl jeden `UserIobSetting` 240/55 se zdrojem `uzivatel` a `created_at == NOW`; jeden `AuditLog` s akcí `iob.nastaveni.zmena`, staré DIA 360 a nové 240 min; `zmeny[0]["z"]["dia_min"] == 360`.

**Meze:** Atrapa ignoruje dotazy; commit netestuje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-d93ca67555979370"></a>
#### 23. Uložení beze změny nic nezapíše

**ID:** `SYMBOL-d93ca67555979370` · **Funkce:** `446–453` · **Původní název:** `test_ulozeni_beze_zmeny_nic_nezapise_2026_10_02`

**Příprava:** Stejný řádek Fiasp 360/55; uložení 360/55 s předvolbou `loop`.

**Požadovaný assert contract:** `zmeny == []`, nic nepřibylo a `revoked_at` zůstává `None`.

**Meze:** Jen jeden podtyp. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-fc103571fd7138b9"></a>
#### 24. Vrácení výchozí hodnoty bere šablonu v1

**ID:** `SYMBOL-fc103571fd7138b9` · **Funkce:** `456–463` · **Původní název:** `test_vratit_vychozi_bere_sablonu_2026_10_02`

**Příprava:** `_Db` se dvěma výsledky (komentář: šablona prázdná, tedy v1); uložení NovoRapid bez hodnot s předvolbou `vychozi`.

**Požadovaný assert contract:** První nový `UserIobSetting` má DIA 360 min, vrchol 75 min a zdroj `vychozi_v1`.

**Meze:** Počet nových řádků ani odvolání starých nekontroluje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-1b9c9eb9fe75780c"></a>
#### 25. Okno přestavby jídel podle největší DIA

**ID:** `SYMBOL-1b9c9eb9fe75780c` · **Funkce:** `470–476` · **Původní název:** `test_okno_prestavby_jidel_podle_max_dia_uzivatele_2026_10_02`

**Příprava:** Přímá volání [`okno_iob_davky`](../backend/prestavba-jidel.md#symbol-7b8172c3c4f61061).

**Požadovaný assert contract:** Bez argumentu a s 300 vrací 300 min, s 360 vrací 360 min, s 540 vrací 540 min.

**Meze:** Hodnoty pod 300 min netestuje. Vazba: [CALC-IOB-OKNO](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-e13867d342593e1b"></a>
#### 26. Řádek reportu pro lékaře

**ID:** `SYMBOL-e13867d342593e1b` · **Funkce:** `479–488` · **Původní název:** `test_radek_reportu_pro_lekare_2026_10_02`

**Příprava:** Tři sady parametrů: šablona v1, migrovaný uživatel a historie z `_s_historii`.

**Požadovaný assert contract:** [`radek_reportu`](../backend/iob-parametry.md#symbol-dca3faedc5948605) vrací přesně „Aktivní inzulin: Fiasp 6 h / vrchol 55 min (výchozí)“, „Aktivní inzulin: Humalog 4,5 h / vrchol 65 min (převzato z dřívější verze)“ a pro historii Fiasp 6 h / vrchol 55 min „(nastaveno uživatelem D. M. RRRR)“ s datem `t1`.

**Meze:** Anglický text netestuje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-cec1b39e39136353"></a>
#### 27. Zdroj reportu zná parametry uživatele

**ID:** `SYMBOL-cec1b39e39136353` · **Funkce:** `491–499` · **Původní název:** `test_report_html_bere_parametry_uzivatele_2026_10_02`

**Příprava:** `inspect.getsource(routers.report_html)`.

**Požadovaný assert contract:** Zdrojový text obsahuje `iob_params_by_subtype` i `iob_aktivni_inzulin`.

**Meze:** Jen textová kontrola zdroje; vykreslení reportu neověřuje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-iob-parametry-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_iob_parametry_2026_10_02.py` · **Umístění:** `1–499` · **Role:** registrační kořen

Pytest modul jako kořen sběru bez `pytestmark`. Docstring: parametry IOB nastavitelné pro každého uživatele (B7), testy bez databáze s `--noconftest`, hlavní pojistka je shoda migrovaného uživatele bit po bitu a shoda serveru s mobilem přes sdílený soubor. Importuje `services.bolus_calculator_service`, `services.iob_parametry` jako `ip` a z `services.iob_service` `INSULIN_SUBTYPE_PARAMS`, `_iob_fraction_biexp`, `calculate_iob_at_time`, `insulin_acted_in_window` a `max_dia`. Konstanty modulu bez vlastní identity: `NOW` = 2. 10. 2026 12:00 UTC, `FIXTURE` (cesta ke sdílenému souboru) a `_SADA_DAVEK` (ř. 55–60) s deseti dávkami: NovoRapid 8,0 U před 30 min, Fiasp 2,0 U/95 min, Humalog 4,0 U/210 min, Apidra 1,5 U/40 min, Lyumjev 3,0 U/170 min, jiný rychlý 2,5 U/120 min, bez podtypu „Fiasp pero“ 1,0 U/15 min, bez podtypu „Neznámé“ 2,0 U/250 min, bazální Tresiba 10,0 U/60 min a NovoRapid 1,0 U v čase `NOW`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-f569093c91dca41b"></a>
#### `_d`

**ID:** `SYMBOL-f569093c91dca41b` · **Umístění:** `37–42` · **Role:** pomocná definice

Vstupy `amount` (U), `minut_pred` (min), volitelně `subtype`, `name` (výchozí „Pero“), `typ` (výchozí `rapid`) a klíčové `now` (výchozí `NOW`). Vrátí `SimpleNamespace` dávky s časem `now − minut_pred`, `is_prime=False` a `meal_event_id=None`. Bez účinků. Použití: 4 z 27 případů modulu ([`test_novy_uzivatel_golden_runbooku_v1_2026_10_02`](#symbol-20d0fa061842616d), [`test_shoda_server_mobil_fixture_iob_2026_10_02`](#symbol-38ce7c6f63f062b5), [`test_zmena_nastaveni_neprepise_starsi_casovou_osu_2026_10_02`](#symbol-68bce030d8744ae7), [`test_server_iob_s_parametry_uzivatele_2026_10_02`](#symbol-ba8f2b7f8d9400ae)); konstanta modulu `_SADA_DAVEK` (ř. 55–60) z něj skládá dávky pro další 2 případy ([`test_migrovany_uzivatel_iob_bit_po_bitu_stejny_jako_pred_b7_2026_10_02`](#symbol-d84fa473d53a75f3), [`test_migrovany_uzivatel_zapusobeny_inzulin_isf_beze_zmeny_2026_10_02`](#symbol-2ed088fed40a9b89)).

<a id="symbol-0a1de93822edb1f4"></a>
#### `_migrovany`

**ID:** `SYMBOL-0a1de93822edb1f4` · **Umístění:** `45–52` · **Role:** pomocná definice

Vstup `platne_od` (výchozí `NOW − 1 den`). Vrátí [`EfektivniIobParametry`](../backend/iob-parametry.md#symbol-d9fde66b275af073) s jedním řádkem [`Radek`](../backend/iob-parametry.md#symbol-8d36517ee72cebff) pro každou položku `ip.PARAMETRY_PRED_B7`: zdroj `migrace`, bez odvolání, poznámka `ip.MIGRACE_POZNAMKA`, verze `6-6-0`. Docstring uvádí šest řádků; počet závisí na nečtené konstantě. Použití: 8 z 27 případů modulu ([`test_migrovany_uzivatel_iob_bit_po_bitu_stejny_jako_pred_b7_2026_10_02`](#symbol-d84fa473d53a75f3), [`test_migrovany_uzivatel_zapusobeny_inzulin_isf_beze_zmeny_2026_10_02`](#symbol-2ed088fed40a9b89), [`test_migrovany_uzivatel_okno_davek_300_min_jako_dnes_2026_10_02`](#symbol-ce17341d1d7f623c), [`test_nova_verze_sablony_nezmeni_existujici_uzivatele_2026_10_02`](#symbol-b0a89f82de8a6885), [`test_server_iob_s_parametry_uzivatele_2026_10_02`](#symbol-ba8f2b7f8d9400ae), [`test_dekorator_nastavi_a_vrati_parametry_2026_10_02`](#symbol-cf8b4749143ee7ed), [`test_router_primym_volanim_bez_parametru_2026_10_02`](#symbol-edda8465c9cb4614), [`test_radek_reportu_pro_lekare_2026_10_02`](#symbol-e13867d342593e1b)).

<a id="symbol-f7329546054a69c0"></a>
#### `_s_historii`

**ID:** `SYMBOL-f7329546054a69c0` · **Umístění:** `205–218` · **Role:** pomocná definice

Vytvoří historii: `t0 = NOW − 30 dní`, `t1 = NOW − 1 h`; Fiasp 240/55 min (migrace) platný od `t0`, odvolaný v `t1`; Fiasp 360/55 min (uživatel) od `t1`; ostatní podtypy z `PARAMETRY_PRED_B7` jako migrace od `t0`. Vrátí trojici (parametry s verzí `7-7-1`, `t0`, `t1`). Použití: 3 z 27 případů modulu ([`test_a6_parametry_podle_casu_2026_10_02`](#symbol-a940479c2623d126), [`test_zmena_nastaveni_neprepise_starsi_casovou_osu_2026_10_02`](#symbol-68bce030d8744ae7), [`test_radek_reportu_pro_lekare_2026_10_02`](#symbol-e13867d342593e1b)).

<a id="symbol-f2f3a2fc091e8ab6"></a>
#### `_Res`

**ID:** `SYMBOL-f2f3a2fc091e8ab6` · **Umístění:** `266–278` · **Role:** pomocná definice

Náhrada výsledku dotazu: skalár, seznam pro `scalars().all()` a vždy prázdná iterace. Použití: 6 z 27 případů modulu ([`test_a7_uzivatel_bez_radku_dostane_v1_a_varovani_2026_10_02`](#symbol-8969e008a5689750), [`test_migrovany_uzivatel_z_db_jeden_dotaz_2026_10_02`](#symbol-858dd4caec391f87), [`test_server_iob_s_parametry_uzivatele_2026_10_02`](#symbol-ba8f2b7f8d9400ae), [`test_ulozeni_240_min_s_varovanim_a_audit_logem_2026_10_02`](#symbol-02aef383e1159321), [`test_ulozeni_beze_zmeny_nic_nezapise_2026_10_02`](#symbol-d93ca67555979370), [`test_vratit_vychozi_bere_sablonu_2026_10_02`](#symbol-fc103571fd7138b9)); v definici [`_PenRes`](#symbol-8dc1293007a61024).

<a id="symbol-6ef4f7accfaa69f1"></a>
#### `_Res.__init__`

**ID:** `SYMBOL-6ef4f7accfaa69f1` · **Umístění:** `267–269` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-f2f3a2fc091e8ab6)

Klíčová slova `scalar=None` a `scalars_all=()`; uloží skalár a kopii seznamu.

<a id="symbol-1f58ce18918b1db4"></a>
#### `_Res.scalar`

**ID:** `SYMBOL-1f58ce18918b1db4` · **Umístění:** `271–272` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-f2f3a2fc091e8ab6)

Vrátí uložený skalár.

<a id="symbol-b03c596ce8e4ac36"></a>
#### `_Res.scalars`

**ID:** `SYMBOL-b03c596ce8e4ac36` · **Umístění:** `274–275` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-f2f3a2fc091e8ab6)

Vrátí `SimpleNamespace` s atributem `all`, vnořeným callbackem.

<a id="symbol-d641ffdb00119118"></a>
#### `_Res.__iter__`

**ID:** `SYMBOL-d641ffdb00119118` · **Umístění:** `277–278` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-f2f3a2fc091e8ab6)

Vrátí prázdný iterátor bez ohledu na data; řádky přes iteraci tedy nikdy nedodá.

<a id="symbol-90734e80b086cfb5"></a>
#### `_Db`

**ID:** `SYMBOL-90734e80b086cfb5` · **Umístění:** `281–302` · **Role:** pomocná definice

Náhrada asynchronní DB session: fronta výsledků, seznam `added` a příznak `rolled_back`. Dotazy nečte. Použití: 7 z 27 případů modulu ([`test_a7_uzivatel_bez_radku_dostane_v1_a_varovani_2026_10_02`](#symbol-8969e008a5689750), [`test_migrovany_uzivatel_z_db_jeden_dotaz_2026_10_02`](#symbol-858dd4caec391f87), [`test_server_iob_s_parametry_uzivatele_2026_10_02`](#symbol-ba8f2b7f8d9400ae), [`test_put_mimo_meze_422_cesky_nic_neulozi_2026_10_02`](#symbol-8ca51a24c08e5f70), [`test_ulozeni_240_min_s_varovanim_a_audit_logem_2026_10_02`](#symbol-02aef383e1159321), [`test_ulozeni_beze_zmeny_nic_nezapise_2026_10_02`](#symbol-d93ca67555979370), [`test_vratit_vychozi_bere_sablonu_2026_10_02`](#symbol-fc103571fd7138b9)).

<a id="symbol-8433e4bf389c43ca"></a>
#### `_Db.__init__`

**ID:** `SYMBOL-8433e4bf389c43ca` · **Umístění:** `282–285` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-90734e80b086cfb5)

Uloží kopii výsledků, `added = []`, `rolled_back = False`.

<a id="symbol-2fc049bd7c04931c"></a>
#### `_Db.execute`

**ID:** `SYMBOL-2fc049bd7c04931c` · **Umístění:** `287–289` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-90734e80b086cfb5)

Ignoruje argumenty; při prázdné frontě selže asercí „víc dotazů, než test připravil“, jinak vrátí první výsledek. Jeden případ ji na instanci nahrazuje funkcí `_profil`.

<a id="symbol-39b499714fa0f392"></a>
#### `_Db.add`

**ID:** `SYMBOL-39b499714fa0f392` · **Umístění:** `291–292` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-90734e80b086cfb5)

Přidá objekt do `added`.

<a id="symbol-76421d085400ca28"></a>
#### `_Db.flush`

**ID:** `SYMBOL-76421d085400ca28` · **Umístění:** `294–295` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-90734e80b086cfb5)

Asynchronní metoda bez účinku.

<a id="symbol-11bcd57367173ca1"></a>
#### `_Db.rollback`

**ID:** `SYMBOL-11bcd57367173ca1` · **Umístění:** `297–298` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-90734e80b086cfb5)

Nastaví `rolled_back = True`.

<a id="symbol-2eb536b45888fe9a"></a>
#### `_Db.remaining`

**ID:** `SYMBOL-2eb536b45888fe9a` · **Umístění:** `301–302` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-90734e80b086cfb5)

Vlastnost (`@property` na ř. 300) s počtem nespotřebovaných výsledků.

<a id="symbol-8dc1293007a61024"></a>
#### `_PenRes`

**ID:** `SYMBOL-8dc1293007a61024` · **Umístění:** `338–339` · **Role:** pomocná definice

Podtřída `_Res` beze změn. V případě serverového IOB představuje výsledek dotazu na podtypy per; díky zděděné `__iter__` je vždy prázdný. Použití: 1 z 27 případů modulu ([`test_server_iob_s_parametry_uzivatele_2026_10_02`](#symbol-ba8f2b7f8d9400ae)).

<a id="symbol-b3041c84b3b0962a"></a>
#### `test_server_iob_s_parametry_uzivatele_2026_10_02._iob`

**ID:** `SYMBOL-b3041c84b3b0962a` · **Umístění:** `346–352` · **Role:** pomocná definice · **Vlastník:** [`test_server_iob_s_parametry_uzivatele_2026_10_02`](#symbol-ba8f2b7f8d9400ae)

Vstup `par`. Nastaví kontextovou proměnnou `bcs._IOB_PARAMETRY`, zavolá [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nad `_Db` s dávkou a prázdným `_PenRes` pro uživatele 1 a v `finally` proměnnou vrátí. Výstup: IOB v U.

<a id="symbol-e927941332fcd96c"></a>
#### `test_dekorator_nastavi_a_vrati_parametry_2026_10_02._f`

**ID:** `SYMBOL-e927941332fcd96c` · **Umístění:** `365–367` · **Role:** pomocná definice · **Vlastník:** [`test_dekorator_nastavi_a_vrati_parametry_2026_10_02`](#symbol-cf8b4749143ee7ed)

Lokální funkce s dekorátorem [`_s_iob_parametry`](../backend/bolus-pomocne.md#symbol-a1f45c0b3fc2ef16) na ř. 364. Zapíše aktuální hodnotu `bcs._IOB_PARAMETRY` do seznamu `videno` a vrátí dvojnásobek vstupu.

<a id="symbol-56f24a5300702e8a"></a>
#### `test_put_mimo_meze_422_cesky_nic_neulozi_2026_10_02._profil`

**ID:** `SYMBOL-56f24a5300702e8a` · **Umístění:** `402–403` · **Role:** pomocná definice · **Vlastník:** [`test_put_mimo_meze_422_cesky_nic_neulozi_2026_10_02`](#symbol-8ca51a24c08e5f70)

Náhrada `db.execute` s libovolnými argumenty. Vrátí objekt, jehož `scalar_one_or_none` vrací `None` (profil nenalezen). Komentář: jediný dotaz je profil kvůli jazyku.

## Modul 3: `test_iob_prepocet_neblokuje_2026_09_25.py`

**Zdroj:** `backend/tests/test_iob_prepocet_neblokuje_2026_09_25.py`

Serverový modul hlídá, kdy a pro jaké okno se spouští přepočet časové osy IOB a že jeho chyba nikdy nezablokuje uložení dávky. Výpočet IOB se nahrazuje atrapou `_FakeIob`; vzorec tedy testy neověřují. Příprava závisí na fixture `client`, `auth_headers`, `test_user`, `db` a `fresh_engine_pool` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Podle jmen fixture jde o testovací databázi a HTTP klienta aplikace. Dva případy C20 žádnou fixture z `conftest.py` nežádají a volají službu s `db=None`.

### Dohledatelné test cases

<a id="symbol-916cc283cc5e9ade"></a>
#### 1. Druhý požadavek během přepočtu se provede po doběhnutí (C21-a)

**ID:** `SYMBOL-916cc283cc5e9ade` · **Funkce:** `118–154` · **Původní název:** `test_c21_druhy_pozadavek_behem_prepoctu_se_provede_po_dobehnuti`

**Příprava:** Atrapa `_FakeIob` blokuje první volání. Úloha [`_bg_recalculate`](../backend/iob-api.md#symbol-5e06468c6ad069d8) od `now − 2 h` drží mutex; mezitím `POST /api/v1/iob/recalculate` ([`recalculate_iob`](../backend/iob-api.md#symbol-7a89826312d8b5e2)) od `now − 6 h`.

**Požadovaný assert contract:** Odpověď je 2xx. Po uvolnění brány proběhnou právě 2 volání, druhé začíná nejpozději `now − 6 h + 5 min` a mutex uživatele je volný.

**Meze:** Výpočet IOB je atrapa. `_wait_for` při vypršení 5 s nic nevyhodí, rozhodují následné aserce. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-d022e2cf20aefc5a"></a>
#### 2. Přepočet po editaci dávky se během běhu nezahodí (C21-b)

**ID:** `SYMBOL-d022e2cf20aefc5a` · **Funkce:** `159–183` · **Původní název:** `test_c21_hook_po_editaci_davky_se_behem_prepoctu_nezahodi`

**Příprava:** Běžící přepočet od `now − 1 h`; invalidační [`_recompute_iob_window`](../backend/invalidace.md#symbol-9a6e0caaea20a5b5) s počátkem `now − 10 h`.

**Požadovaný assert contract:** Proběhnou právě 2 volání, druhé začíná nejpozději `now − 10 h + 5 min`, mutex je volný.

**Meze:** Komentář uvádí ilustrační hodiny (dávka 8:00, přepočet od 3:00); kód pracuje s relativním `now − 10 h`. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-dc48546e54645801"></a>
#### 3. Chyba prvního přepočtu neblokuje čekající (C21-c)

**ID:** `SYMBOL-dc48546e54645801` · **Funkce:** `188–211` · **Původní název:** `test_c21_chyba_prvniho_prepoctu_neblokuje_cekajici`

**Příprava:** Atrapa s `fail_first=True`; běžící přepočet od `now − 1 h` a druhý `POST /api/v1/iob/recalculate` od `now − 3 h`.

**Požadovaný assert contract:** Odpověď je 2xx; čekání na první úlohu nevyhodí výjimku; proběhnou 2 volání a mutex je volný.

**Meze:** Počátek okna druhého volání nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-eb7b05c5e9562b0a"></a>
#### 4. Push dávky spustí přepočet a jeho chyba dávku neblokuje (C21-d)

**ID:** `SYMBOL-eb7b05c5e9562b0a` · **Funkce:** `229–254` · **Původní název:** `test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`

**Příprava:** Atrapa bez blokování, která vždy selže. `POST /api/v1/sync/push/` s tělem `_push_body` (6,0 U, 30 min zpět).

**Požadovaný assert contract:** Odpověď 2xx s `insulin_doses.accepted == 1`; přepočet byl zavolán a začíná nejpozději časem dávky; v DB je pro uživatele právě jedna dávka 6,0 U; mutex se uvolní.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-5a160de351c79a9e"></a>
#### 5. Selhání naplánování přepočtu dávku neblokuje (C21-e)

**ID:** `SYMBOL-5a160de351c79a9e` · **Funkce:** `257–274` · **Původní název:** `test_c21_selhani_naplanovani_prepoctu_davku_neblokuje`

**Příprava:** [`schedule_iob_recalc_after_dose_save`](../backend/invalidace.md#symbol-638d34968f926d52) nahrazuje `_boom`, která vyhodí výjimku. `POST /api/v1/sync/push/` s dávkou 10 min zpět. Atrapa výpočtu se zde neinstaluje.

**Požadovaný assert contract:** Odpověď 2xx a v DB je pro uživatele právě jedna dávka.

**Meze:** Množství dávky ani text odpovědi nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-8ed032d4ada1a462"></a>
#### 6. Pravidelná kontrola přepočítá IOB za 24 h (C21-f)

**ID:** `SYMBOL-8ed032d4ada1a462` · **Funkce:** `287–305` · **Původní název:** `test_c21_pravidelna_kontrola_prepocita_iob_za_24h`

**Příprava:** Atrapa bez blokování; `run_full_historical` nahrazuje `_nic`, `calculate_isf_from_corrections` nahrazuje `_nic_isf`. Volání [`_recalc_user`](../backend/prepocty-monitory.md#symbol-c79902a9f7f68f16).

**Požadovaný assert contract:** Vrací `failed == 0`; přepočet byl zavolán pro uživatele a začíná mezi `pred − 24 h 10 min` a `pred − 23 h`.

**Meze:** Ostatní části monitoru jsou nahrazené. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-9b1f35344a52fc3a"></a>
#### 7. Chyba pravidelné kontroly se počítá do failed

**ID:** `SYMBOL-9b1f35344a52fc3a` · **Funkce:** `308–323` · **Původní název:** `test_c21_chyba_pravidelne_kontroly_iob_se_pocita_do_failed`

**Příprava:** Atrapa, která vždy selže; stejné náhrady jako výše.

**Požadovaný assert contract:** [`_recalc_user`](../backend/prepocty-monitory.md#symbol-c79902a9f7f68f16) vrací `failed == 1` a přepočet byl zavolán.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-e0d79af0a549e088"></a>
#### 8. Dávka z roku 1900 ořízne okno na 90 dní (C20)

**ID:** `SYMBOL-e0d79af0a549e088` · **Funkce:** `328–344` · **Původní název:** `test_c20_stara_davka_1900_orizne_okno_na_90_dni`

**Příprava:** Atrapa bez blokování; [`recalculate_iob_since_new_doses`](../backend/iob-timeline.md#symbol-70f89e6dea9ef80f) s `db=None`, uživatelem 1 a časem dávky 1. 1. 1900 UTC.

**Požadovaný assert contract:** Přepočet začíná nejdříve `pred − 90 dní − 10 min` a končí nejpozději v aktuálním čase.

**Meze:** Fixture z `conftest.py` nežádá; autouse `_cisty_mutex` ale platí. Vazba: [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-804087f0bec5e69b"></a>
#### 9. Dávka z budoucnosti neposune okno za současnost

**ID:** `SYMBOL-804087f0bec5e69b` · **Funkce:** `347–359` · **Původní název:** `test_c20_davka_z_budoucnosti_neposune_okno_za_ted`

**Příprava:** Stejně jako výše, čas dávky `now + 400 dní`.

**Požadovaný assert contract:** Začátek i konec okna jsou nejpozději v aktuálním čase.

**Meze:** Neověřuje, že okno je neprázdné. Vazba: [CALC-IOB-OKNO](../../medicina/iob.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-iob-prepocet-neblokuje-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_iob_prepocet_neblokuje_2026_09_25.py` · **Umístění:** `1–359` · **Role:** registrační kořen

Pytest modul jako kořen sběru bez `pytestmark`. Docstring popisuje rozhodnutí Q13 A: přepočet grafu IOB je spolehlivý, ale nikdy neblokuje uložení dávky; vzorec IOB se nemění a testy hlídají jen kdy a pro jaké okno se přepočet zavolá (body C21-a až C21-f a C20). Importuje `asyncio`, `uuid`, `select` ze SQLAlchemy a model `InsulinDose`. Příprava závisí na fixture `client`, `auth_headers`, `test_user`, `db` a `fresh_engine_pool` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-153b535e4b9dd834"></a>
#### `_FakeIob`

**ID:** `SYMBOL-153b535e4b9dd834` · **Umístění:** `40–67` · **Role:** pomocná definice

Atrapa [`recalculate_iob_timeline`](../backend/iob-timeline.md#symbol-35423e7dc37dcbea) se stavem: seznam volání `calls`, události `started` a `gate` a příznaky `block_first`, `fail_first`, `always_fail`. Docstring: první volání volitelně čeká na bránu a volitelně selže. Použití: 8 z 9 případů modulu ([`test_c21_druhy_pozadavek_behem_prepoctu_se_provede_po_dobehnuti`](#symbol-916cc283cc5e9ade), [`test_c21_hook_po_editaci_davky_se_behem_prepoctu_nezahodi`](#symbol-d022e2cf20aefc5a), [`test_c21_chyba_prvniho_prepoctu_neblokuje_cekajici`](#symbol-dc48546e54645801), [`test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`](#symbol-eb7b05c5e9562b0a), [`test_c21_pravidelna_kontrola_prepocita_iob_za_24h`](#symbol-8ed032d4ada1a462), [`test_c21_chyba_pravidelne_kontroly_iob_se_pocita_do_failed`](#symbol-9b1f35344a52fc3a), [`test_c20_stara_davka_1900_orizne_okno_na_90_dni`](#symbol-e0d79af0a549e088), [`test_c20_davka_z_budoucnosti_neposune_okno_za_ted`](#symbol-804087f0bec5e69b)); v definici [`_install_fake`](#symbol-0672a7cc9baf5e04).

<a id="symbol-3b7d6e3a60352948"></a>
#### `_FakeIob.__init__`

**ID:** `SYMBOL-3b7d6e3a60352948` · **Umístění:** `46–55` · **Role:** pomocná definice · **Vlastník:** [`_FakeIob`](#symbol-153b535e4b9dd834)

Klíčová slova `block_first=True`, `fail_first=False`, `always_fail=False`. Vytvoří prázdný seznam volání a dvě `asyncio.Event`; bez blokování bránu rovnou otevře.

<a id="symbol-abfb06de81c315a6"></a>
#### `_FakeIob.__call__`

**ID:** `SYMBOL-abfb06de81c315a6` · **Umístění:** `57–67` · **Role:** pomocná definice · **Vlastník:** [`_FakeIob`](#symbol-153b535e4b9dd834)

Přijme argumenty jako [`recalculate_iob_timeline`](../backend/iob-timeline.md#symbol-35423e7dc37dcbea) (`db`, `user_id`, `from_time`, `to_time`, `calculation_basis`, `pen_subtypes`, další klíčová slova). Zapíše uživatele, okno a základ výpočtu. U prvního volání nastaví `started` a čeká na `gate`. Při `always_fail` nebo při prvním volání s `fail_first` vyhodí `RuntimeError`, jinak vrátí 1.

<a id="symbol-0672a7cc9baf5e04"></a>
#### `_install_fake`

**ID:** `SYMBOL-0672a7cc9baf5e04` · **Umístění:** `70–81` · **Role:** pomocná definice

Přes `monkeypatch` nahradí `recalculate_iob_timeline` v `services.iob_service` i v `routers.iob` (tam s `raising=False`, komentář: router používá přímo importované jméno) a [`_find_anchor_point`](../backend/iob-timeline.md#symbol-d05ce42eb3c16f1b) funkcí `_no_anchor`. Nic nevrací. Použití: 8 z 9 případů modulu ([`test_c21_druhy_pozadavek_behem_prepoctu_se_provede_po_dobehnuti`](#symbol-916cc283cc5e9ade), [`test_c21_hook_po_editaci_davky_se_behem_prepoctu_nezahodi`](#symbol-d022e2cf20aefc5a), [`test_c21_chyba_prvniho_prepoctu_neblokuje_cekajici`](#symbol-dc48546e54645801), [`test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`](#symbol-eb7b05c5e9562b0a), [`test_c21_pravidelna_kontrola_prepocita_iob_za_24h`](#symbol-8ed032d4ada1a462), [`test_c21_chyba_pravidelne_kontroly_iob_se_pocita_do_failed`](#symbol-9b1f35344a52fc3a), [`test_c20_stara_davka_1900_orizne_okno_na_90_dni`](#symbol-e0d79af0a549e088), [`test_c20_davka_z_budoucnosti_neposune_okno_za_ted`](#symbol-804087f0bec5e69b)).

<a id="symbol-aed1fc99877861fd"></a>
#### `_install_fake._no_anchor`

**ID:** `SYMBOL-aed1fc99877861fd` · **Umístění:** `78–79` · **Role:** pomocná definice · **Vlastník:** [`_install_fake`](#symbol-0672a7cc9baf5e04)

Přijme klíčová slova a vrátí `None`: přepočet tak nemá kotevní bod.

<a id="symbol-e375f4f6250bade3"></a>
#### `_wait_for`

**ID:** `SYMBOL-e375f4f6250bade3` · **Umístění:** `84–89` · **Role:** pomocná definice

Vstupy: predikát a `timeout` (výchozí 5,0 s). Každých 0,02 s ověřuje predikát; po vypršení se tiše vrátí bez výjimky. O výsledku rozhodují až aserce volajícího. Použití: 4 z 9 případů modulu ([`test_c21_druhy_pozadavek_behem_prepoctu_se_provede_po_dobehnuti`](#symbol-916cc283cc5e9ade), [`test_c21_hook_po_editaci_davky_se_behem_prepoctu_nezahodi`](#symbol-d022e2cf20aefc5a), [`test_c21_chyba_prvniho_prepoctu_neblokuje_cekajici`](#symbol-dc48546e54645801), [`test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`](#symbol-eb7b05c5e9562b0a)).

<a id="symbol-44eb060cf7331c94"></a>
#### `_mutex`

**ID:** `SYMBOL-44eb060cf7331c94` · **Umístění:** `92–96` · **Role:** pomocná definice

Vrátí sdílenou množinu běžících přepočtů `routers.iob._running_recalculations` (docstring: router ji re-exportuje). Použití: 4 z 9 případů modulu ([`test_c21_druhy_pozadavek_behem_prepoctu_se_provede_po_dobehnuti`](#symbol-916cc283cc5e9ade), [`test_c21_hook_po_editaci_davky_se_behem_prepoctu_nezahodi`](#symbol-d022e2cf20aefc5a), [`test_c21_chyba_prvniho_prepoctu_neblokuje_cekajici`](#symbol-dc48546e54645801), [`test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`](#symbol-eb7b05c5e9562b0a)); v definici [`_cisty_mutex`](#symbol-f972896716b28b98).

<a id="symbol-f972896716b28b98"></a>
#### `_cisty_mutex`

**ID:** `SYMBOL-f972896716b28b98` · **Umístění:** `100–113` · **Role:** pomocná definice

Autouse fixture (dekorátor na ř. 99) platná pro všech devět případů modulu. Před i po každém případu vyprázdní množinu z `_mutex` a, pokud existuje, `recalc_invalidation._pending_recalculations`; výjimky při úklidu čekajících požadavků polyká.

<a id="symbol-077f5f5906127a37"></a>
#### `_push_body`

**ID:** `SYMBOL-077f5f5906127a37` · **Umístění:** `216–226` · **Role:** pomocná definice

Vstup `ts`. Vrátí tělo `POST /api/v1/sync/push/` s jedinou dávkou 6,0 U typu `rapid`, název NovoRapid, zdroj `nfc_pen`, čas `ts` a náhodným idempotenčním klíčem UUID. Použití: 2 z 9 případů modulu ([`test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`](#symbol-eb7b05c5e9562b0a), [`test_c21_selhani_naplanovani_prepoctu_davku_neblokuje`](#symbol-5a160de351c79a9e)).

<a id="symbol-49662615f482ac59"></a>
#### `test_c21_selhani_naplanovani_prepoctu_davku_neblokuje._boom`

**ID:** `SYMBOL-49662615f482ac59` · **Umístění:** `262–263` · **Role:** pomocná definice · **Vlastník:** [`test_c21_selhani_naplanovani_prepoctu_davku_neblokuje`](#symbol-5a160de351c79a9e)

Náhrada [`schedule_iob_recalc_after_dose_save`](../backend/invalidace.md#symbol-638d34968f926d52): s libovolnými argumenty vždy vyhodí `RuntimeError` o chybě fronty přepočtu.

<a id="symbol-afa47fcb22318ead"></a>
#### `_nic`

**ID:** `SYMBOL-afa47fcb22318ead` · **Umístění:** `279–280` · **Role:** pomocná definice

Náhrada `meal_auc_service.run_full_historical`: s libovolnými argumenty vrátí `(0, 0)`. Použití: 2 z 9 případů modulu ([`test_c21_pravidelna_kontrola_prepocita_iob_za_24h`](#symbol-8ed032d4ada1a462), [`test_c21_chyba_pravidelne_kontroly_iob_se_pocita_do_failed`](#symbol-9b1f35344a52fc3a)).

<a id="symbol-23954b2c9b41a978"></a>
#### `_nic_isf`

**ID:** `SYMBOL-23954b2c9b41a978` · **Umístění:** `283–284` · **Role:** pomocná definice

Náhrada `isf_service.calculate_isf_from_corrections`: vrátí 0. Použití: 2 z 9 případů modulu ([`test_c21_pravidelna_kontrola_prepocita_iob_za_24h`](#symbol-8ed032d4ada1a462), [`test_c21_chyba_pravidelne_kontroly_iob_se_pocita_do_failed`](#symbol-9b1f35344a52fc3a)).

## Modul 4: `test_nightly_model_c_confirm_iobp2.py`

**Zdroj:** `backend/tests/test_nightly_model_c_confirm_iobp2.py`

Serverový modul nekontroluje výpočet IOB ani dávky. Ověřuje zmrazené výzkumné artefakty potvrzení modelu C nad veřejnými daty IOBP2: otisk zmrazené specifikace, tvar normalizovaného datového souboru, záznam výsledku brány a bajtovou reprodukci. Výklad modelu je v [referenci modelu C IOBP2](../backend/model-c-iobp2.md) a ve [vývojové kapitole](../../vyvoj/model-c-iobp2.md). Soubory v `docs/` a `data/` se v tomto balíku nečetly; čísla níže jsou literály testu.

### Dohledatelné test cases

<a id="symbol-6b16f3720cc69cb2"></a>
#### 1. Otisk zmrazené specifikace a vyloučení bazálu

**ID:** `SYMBOL-6b16f3720cc69cb2` · **Funkce:** `57–67` · **Původní název:** `test_frozen_spec_sha_and_basal_exclusion`

**Příprava:** Čte bajty `docs/MODEL-C-CONFIRM-IOBP2-FROZEN-SPEC.json`.

**Požadovaný assert contract:** `"sha256:" + sha256(payload)` se rovná `SPEC_SHA256` ze skriptu `scripts.nightly_model_c_confirm_iobp2`; `action_policy.basal_used_as_action_or_iob is False`; `iobp2_source.device_ilet.physical_delivered_bolus_units == "BolusDelivPrev"`; `serving_approved is False`.

**Meze:** Bez výpočetní karty: výzkumný artefakt, ne výpočet IOB ani dávky. Soubor a skript se nečetly.

<a id="symbol-c18003c1e3015448"></a>
#### 2. Normalizovaný datový soubor IOBP2 je úplný

**ID:** `SYMBOL-c18003c1e3015448` · **Funkce:** `71–78` · **Původní název:** `test_normalized_iobp2_artifact_is_complete`

**Příprava:** Značka `bez_artefaktu` (ř. 70) případ přeskočí, když chybí `data/dm1-public-ingest/model-c-iobp2/iobp2-model-c-v2.npz`. Jinak `np.load(..., allow_pickle=False)`.

**Požadovaný assert contract:** `features` má tvar `(89_122, len(RISK_FEATURE_NAMES_V2))`, `labels` tvar `(89_122,)` se součtem 1 248, `subjects` má 341 různých hodnot a `decision_times_ns` délku 89 122.

**Meze:** V kopii bez adresáře `data/` je případ přeskočen; přeskočení není výsledek. Bez výpočetní karty.

<a id="symbol-32fa7d13e04b48dc"></a>
#### 3. Výstup zaznamenává neúspěch brány bez nasazení

**ID:** `SYMBOL-32fa7d13e04b48dc` · **Funkce:** `81–96` · **Původní název:** `test_report_records_frozen_fail_without_serving`

**Příprava:** Čte `docs/MODEL-C-CONFIRM-IOBP2-VYSTUP.json`.

**Požadovaný assert contract:** `iobp2_absolute_result == "FAIL_IOBP2_ABSOLUTE_GATE"`, `overall_m3_v2_status == "NO_GO_MODEL_C_M3_V2"`, obě `support_checks` jsou `True`; z kontrol brány `absolute_mean_bias_le_1pp is False`, `ece_le_1_5pp is True`, `supported_risk_bands_safe is True`; `public_absolute_confirmation_path_closed is True` a `serving_approved is False`.

**Meze:** Kontroluje uložený záznam, ne nový výpočet metrik. Bez výpočetní karty.

<a id="symbol-16001b6b7a8c238b"></a>
#### 4. Reprodukce je bajtově shodná

**ID:** `SYMBOL-16001b6b7a8c238b` · **Funkce:** `100–109` · **Původní název:** `test_reproduction_is_byte_identical`

**Příprava:** Značka `bez_artefaktu` (ř. 99); čte `data/dm1-public-ingest/model-c-iobp2/reproduction.json`.

**Požadovaný assert contract:** Obsah je přesně slovník se čtyřmi příznaky `True`: `all_pass`, `manifest_byte_identical`, `report_json_byte_identical` a `report_markdown_byte_identical`.

**Meze:** Bez artefaktu přeskočen; příznaky zapsal dřívější běh skriptu, test reprodukci sám neprovádí.

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-nightly-model-c-confirm-iobp2"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_nightly_model_c_confirm_iobp2.py` · **Umístění:** `1–109` · **Role:** registrační kořen

Pytest modul jako kořen sběru bez docstringu a bez `pytestmark`. Importuje `sha256`, `json`, `Path`, `numpy`, `pytest`, `SPEC_SHA256` ze `scripts.nightly_model_c_confirm_iobp2` a `RISK_FEATURE_NAMES_V2` ze `services.model_c_risk_v2`. Konstanty modulu bez vlastní identity: `REPO_ROOT` (kořen repozitáře), `_ARTEFAKTY` a značka `bez_artefaktu = pytest.mark.skipif(...)` (ř. 40–49), která případ přeskočí jen tehdy, když chybí soubor `iobp2-model-c-v2.npz`, a důvod jmenuje konkrétní soubor. Komentář na ř. 16–37 vysvětluje, proč: adresář `data/` není v gitu a kopie přes `git archive` ho nemá; chybějící vstup se má vykázat jako nezměřený, ne jako vada. Používají ji dva případy.

<a id="symbol-408e60a773cf2010"></a>
#### `setup_schema`

**ID:** `SYMBOL-408e60a773cf2010` · **Umístění:** `53–54` · **Role:** pomocná definice

Autouse fixture s rozsahem `session` (dekorátor na ř. 52), jen s docstringem: kontroly neměnných artefaktů nepotřebují PostgreSQL. Nahrazuje stejnojmennou fixture z `conftest.py` (nečtena) a nic nepřipravuje. Jako autouse platí pro všechny 4 případy modulu; žádný ji nežádá jménem.

## Modul 5: `test_r3_hranice_a1_zbytek_iob_2026_10_03.py`

**Zdroj:** `backend/tests/test_r3_hranice_a1_zbytek_iob_2026_10_03.py`

Serverový modul hlídá hranici stropu aktivního inzulinu G2 ve společných omezeních dávky: zbytek IOB pod 0,05 U už strop nespustí, IOB 0,05 U ho spustí. Oba případy volají [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) přímo, bez databáze. Docstring uvádí, že tato změna mění číslo dávky směrem nahoru a že ji potvrdil vlastník; to je projektové tvrzení, ne výsledek této reference.

### Dohledatelné test cases

<a id="symbol-7ec8bb16b4dcf0d8"></a>
#### 1. Zbytek IOB 0,03 U nespustí strop G2

**ID:** `SYMBOL-7ec8bb16b4dcf0d8` · **Funkce:** `25–29` · **Původní název:** `test_zbytek_iob_pod_0_05_nespusti_g2_2026_10_03`

**Příprava:** `_g(0.03)`: výpočet 18,0 U, CGM 8,0 mmol/l, TDD 40 U.

**Požadovaný assert contract:** Výsledná dávka je přesně `18.0` U; mezi kódy omezení není `G2_kombiob_limit`, je tam `G_tdd40_warning`.

**Meze:** Komentář „dnes 16,0 (G2)“ popisuje stav před změnou. Jen jedna kombinace vstupů. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-d38e0c81348acf76"></a>
#### 2. IOB 0,05 U strop G2 dál spustí

**ID:** `SYMBOL-d38e0c81348acf76` · **Funkce:** `32–35` · **Původní název:** `test_iob_0_05_dal_spusti_g2_2026_10_03`

**Příprava:** `_g(0.05)` se stejnými vstupy.

**Požadovaný assert contract:** Kódy omezení obsahují `G2_kombiob_limit` a dávka je přesně `15.9` U.

**Meze:** Komentář vysvětluje 15,9 jako 16,0 − 0,05 po zaokrouhlení; porovnání je přesnou rovností čísla s plovoucí čárkou. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-r3-hranice-a1-zbytek-iob-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r3_hranice_a1_zbytek_iob_2026_10_03.py` · **Umístění:** `1–35` · **Role:** registrační kořen

Pytest modul jako kořen sběru bez `pytestmark`, bez DB. Docstring: strop aktivního inzulinu G2 zasahuje jen při `round(current_iob, 1) > 0`; modelová situace IOB 0,03 U, výpočet 18 U, TDD 40 U dávala dříve 16,0 U, po změně 18,0 U s upozorněním na 40 % TDD; pojistka IOB 0,05 U (zaokrouhleno 0,1) G2 dál spustí. Importuje jen `services.bolus_calculator_service`.

<a id="symbol-4c7a4b3b6281473a"></a>
#### `_g`

**ID:** `SYMBOL-4c7a4b3b6281473a` · **Umístění:** `15–22` · **Role:** pomocná definice

Vstup `iob` (U). Zavolá [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) s výpočtem 18,0 U, bez relativního stropu, CGM 8,0 mmol/l, TDD 40,0 U, prázdnými seznamy omezení a varování, jazykem `cs` a vlastním seznamem `limits`. Vrátí dvojici (výsledná dávka v U, seznam kódů `guardrail` ze `limits`). Použití: 2 z 2 případů modulu ([`test_zbytek_iob_pod_0_05_nespusti_g2_2026_10_03`](#symbol-7ec8bb16b4dcf0d8), [`test_iob_0_05_dal_spusti_g2_2026_10_03`](#symbol-d38e0c81348acf76)).

## Modul 6: `iob_nabeh_nanecisto_2026_10_02_test.dart`

**Zdroj:** `mobile/test/iob_nabeh_nanecisto_2026_10_02_test.dart`

Mobilní modul pokrývá fázi 1 odhadu náběhu inzulinu z vlastních dat „nanečisto“: parser odpovědi serveru, texty karty a widget karty bez akčního tlačítka. Komentář souboru říká, že jde jen o zobrazení, že chybějící údaj znamená „nevím“ a nikdy 0. Odhad se zde nepočítá; čísla jsou syntetické vstupy v minutách z helperu `_json`. Výklad karty je na stránce [Náběh IOB](../../technika/iob-nabeh.md).

### Dohledatelné test cases

<a id="symbol-08947534605c9c6f"></a>
#### 1. Odhad se načte i s chybějícími hodnotami

**ID:** `SYMBOL-08947534605c9c6f` · **Callback:** `40–48` · **Původní název:** `odhad_se_nacte_vcetne_null_hodnot_2026_10_02`

**Příprava:** `_json` se stavem `malo_dat` a `null` u odhadu, intervalu a návrhu.

**Požadovaný assert contract:** [`IobNabehOdhad.fromJson`](../mobile/iob-klienti-cache.md#symbol-5e0c2bed3b3cda92) vrací objekt se `stav == "malo_dat"`, `nabehFitMin` a `navrhMin` jsou `null` a `nKorekci == 18`.

**Meze:** Interval od/do nekontroluje. Bez výpočetní karty: test se týká jen zobrazení.

<a id="symbol-201e0dd622320d09"></a>
#### 2. Vadná položka odpovědi se přeskočí

**ID:** `SYMBOL-201e0dd622320d09` · **Callback:** `50–63` · **Původní název:** `vadna_polozka_se_preskoci_2026_10_02`

**Příprava:** Odpověď `dostupne: true` se třemi položkami: platná z `_json`, neúplná mapa a řetězec.

**Požadovaný assert contract:** [`IobNabehOdpoved.fromJson`](../mobile/iob-klienti-cache.md#symbol-695a029137d1dd98) má `dostupne == true` a jedinou položku; `pro("novorapid")` dává `nabehFitMin == 50` a `pro("fiasp")` je `null`.

**Meze:** Neúplná mapa obsahuje jen `stav`; jiné tvary chyby netestuje.

<a id="symbol-d8a19dab8e425022"></a>
#### 3. Odpověď, která není objekt, je nedostupná

**ID:** `SYMBOL-d8a19dab8e425022` · **Callback:** `65–69` · **Původní název:** `neni_objekt_je_nedostupne_2026_10_02`

**Příprava:** `IobNabehOdpoved.fromJson(null)`.

**Požadovaný assert contract:** `dostupne == false` a `odhady` je prázdný seznam.

**Meze:** Jiné typy než `null` netestuje.

<a id="symbol-c7130bdf3416c478"></a>
#### 4. Návrh je jen informace bez změny

**ID:** `SYMBOL-c7130bdf3416c478` · **Callback:** `73–83` · **Původní název:** `navrh_jen_informace_bez_zmeny_2026_10_02`

**Příprava:** Výchozí `_json` (odhad 50 min, interval 45–55, vrchol 75, návrh 65), jazyk `cs`.

**Požadovaný assert contract:** Text z [`textyNabehu`](../mobile/iob-nabeh-karta.md#symbol-8afa7679dd623771) obsahuje „🔬“, „~50 min“, „45–55“, „75 min“, „65 min“, „nic nemění“ a „Výpočet dávky ani aktivního inzulinu se tím nemění.“

**Meze:** Kontroluje podřetězce; pořadí řádků ani anglickou verzi neověřuje.

<a id="symbol-3dc4d341e726ed4e"></a>
#### 5. Málo dat: „nevím“ a kolik chybí, ne nula

**ID:** `SYMBOL-3dc4d341e726ed4e` · **Callback:** `85–95` · **Původní název:** `malo_dat_rika_nevim_a_kolik_chybi_ne_nulu_2026_10_02`

**Příprava:** `_json` se stavem `malo_dat` a `null` hodnotami, jazyk `cs`.

**Požadovaný assert contract:** Text obsahuje „Zatím nevím“ a „aspoň 15 z 10“ a neobsahuje „~0 min“.

**Meze:** Podřetězec „aspoň 15 z 10“ je literál testu; celou větu neověřuje.

<a id="symbol-65acfcb5a1906d81"></a>
#### 6. Chyba načtení je „nevím“

**ID:** `SYMBOL-65acfcb5a1906d81` · **Callback:** `97–100` · **Původní název:** `chyba_nacteni_je_nevim_2026_10_02`

**Příprava:** `textyNabehu(null, jazyk: "cs", chyba: true)`.

**Požadovaný assert contract:** Text obsahuje „nevím“.

**Meze:** Jen český text.

<a id="symbol-78e7059bb504c878"></a>
#### 7. Bez odhadu pro daný inzulin

**ID:** `SYMBOL-78e7059bb504c878` · **Callback:** `102–105` · **Původní název:** `bez_odhadu_pro_inzulin_2026_10_02`

**Příprava:** `textyNabehu(null, jazyk: "en")`.

**Požadovaný assert contract:** Text obsahuje „No estimate“.

**Meze:** Jen anglický text.

<a id="symbol-a0f1ed73f5cf1c49"></a>
#### 8. Ruční nastavení se nepřepíše

**ID:** `SYMBOL-a0f1ed73f5cf1c49` · **Callback:** `107–113` · **Původní název:** `rucni_nastaveni_se_neprepise_2026_10_02`

**Příprava:** `_json(rucni: true)`, jazyk `cs`.

**Požadovaný assert contract:** Text obsahuje „nikdy nepřepíše“.

**Meze:** Že se nastavení skutečně nepřepíše, text nedokládá; test kontroluje jen sdělení.

<a id="symbol-eac231990935f976"></a>
#### 9. Karta bez lokalizací a bez tlačítka „Použít“

**ID:** `SYMBOL-eac231990935f976` · **Callback:** `117–131` (volání na ř. 116) · **Původní název:** `karta_bez_lokalizaci_a_bez_tlacitka_pouzit_2026_10_02`

**Příprava:** `MaterialApp` se `Scaffold` a [`IobNabehKarta`](../mobile/iob-nabeh-karta.md#symbol-752aabb79ca6179e) s odhadem z výchozího `_json`; bez lokalizačních delegátů.

**Požadovaný assert contract:** Klíč `IobNabehKarta.kartaKey` je nalezen jednou, text s „🔬“ jednou; `FilledButton`, `OutlinedButton` ani `TextButton` nejsou nalezeny.

**Meze:** Jiné typy tlačítek nebo gest nekontroluje. Komentář: nabídka „Použít / Ponechat“ patří až do fáze 2.

### Vlastní pomocné definice a lifecycle

<a id="symbol-4027e48f336c4e93"></a>
#### `_json`

**ID:** `SYMBOL-4027e48f336c4e93` · **Umístění:** `10–36` · **Role:** pomocná definice

Vrátí `Map<String, dynamic>` odpovědi pro jeden odhad: podtyp `novorapid`, `stav` (výchozí `navrh`), důvod `rychlejsi_nabeh`, DIA 300 min, aktuální vrchol 75 min, zdroj `migrace`, 18 korekcí za 12 dní, odhad náběhu `fit` (50 min), interval `od`–`ddo` (45–55 min), návrh `navrh` (65 min), `rucni_nastaveni` (výchozí `false`), minimum 15 korekcí a 10 dní, čas výpočtu a verzi výpočtu. Číselné parametry mohou být `null`. Bez účinků. Použití: 6 z 9 případů modulu ([`main.@group:1.@test:1`](#symbol-08947534605c9c6f), [`main.@group:1.@test:2`](#symbol-201e0dd622320d09), [`main.@group:2.@test:1`](#symbol-c7130bdf3416c478), [`main.@group:2.@test:2`](#symbol-3dc4d341e726ed4e), [`main.@group:2.@test:5`](#symbol-a0f1ed73f5cf1c49), [`main.@testWidgets:1`](#symbol-eac231990935f976)).

<a id="symbol-9502f4b255747c11"></a>
#### `main`

**ID:** `SYMBOL-9502f4b255747c11` · **Umístění:** `38–132` · **Role:** registrační kořen

Lokální `void main()`. Registruje dvě skupiny a jeden `testWidgets` na nejvyšší úrovni. Nemá `setUp` ani `tearDown`. Volajícím je testovací framework.

<a id="symbol-13757c9ca8de4eed"></a>
#### `main.@group:1`

**ID:** `SYMBOL-13757c9ca8de4eed` · **Umístění:** `39–70` · **Role:** registrační kořen

Registruje skupinu „B30.2 f1 — parser odpovědi“ se třemi případy parseru.

<a id="symbol-31a19d7bd83ce446"></a>
#### `main.@group:2`

**ID:** `SYMBOL-31a19d7bd83ce446` · **Umístění:** `72–114` · **Role:** registrační kořen

Registruje skupinu „B30.2 f1 — texty karty“ s pěti případy textů.

## Modul 7: `c3_krizek_n3_pasmo_iob_2026_10_03_test.dart`

**Zdroj:** `mobile/test/presentation/c3_krizek_n3_pasmo_iob_2026_10_03_test.dart`

Mobilní modul hlídá skrývání informační rady ke korekci (křížek) na Přehledu: rada N3 „ještě ti působí X U“ se po schování znovu ukáže až po nové dávce, která zvedne aktivní inzulin do vyššího pásma; pokles ji neobnoví. Rada N2 se po skončení poklesu zapomene. Případy pracují se statickým stavem [`SkryteRadyKorekce`](../mobile/korekcni-upozorneni-box.md#symbol-70376558390ed496). Řádek 17 deklaruje konstantu `_n2` (rada N2 bez IOB) a `main` na řádku 20 registruje `setUp(SkryteRadyKorekce.reset)` jako tear-off; ani jedno nemá v inventáři vlastní identitu a do C1 se nepočítá.

### Dohledatelné test cases

<a id="symbol-94abf18d16c64131"></a>
#### 1. Schovaná N3 se po nové velké dávce znovu ukáže

**ID:** `SYMBOL-94abf18d16c64131` · **Callback:** `22–27` · **Původní název:** `schovaná N3 + nová velká dávka ⇒ rada znovu vidět_2026_10_03`

**Příprava:** Po resetu [`skryj`](../mobile/korekcni-upozorneni-box.md#symbol-84f35e1f5e0ae379) schová N3 s IOB 0,6 U.

**Požadovaný assert contract:** [`viditelne`](../mobile/korekcni-upozorneni-box.md#symbol-cf6bd7c513d8f8b3) pro N3 s 0,6 U vrací prázdný seznam; pro N3 s 4,2 U vrací jedinou radu s kódem `n3`.

**Meze:** Jen jeden skok pásma; hranici pásma netestuje. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md).

<a id="symbol-2dd62eb0308c76c4"></a>
#### 2. Pokles aktivního inzulinu N3 neobnoví

**ID:** `SYMBOL-2dd62eb0308c76c4` · **Callback:** `29–33` · **Původní název:** `aktivní inzulin klesá ⇒ N3 zůstane schovaná_2026_10_03`

**Příprava:** Schová N3 s 2,4 U.

**Požadovaný assert contract:** Viditelné rady pro N3 s 1,8 U i s 2,9 U jsou prázdné.

**Meze:** Název mluví o poklesu; druhá aserce ověřuje i vzestup v rámci stejného pásma (2,9 U). Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md).

<a id="symbol-19f8833db1a1f129"></a>
#### 3. N2: skončený a znovu začatý pokles radu ukáže

**ID:** `SYMBOL-19f8833db1a1f129` · **Callback:** `35–40` · **Původní název:** `N2: pokles skončí a začne znovu ⇒ rada vidět_2026_10_03`

**Příprava:** Schová N2 (konstanta `_n2`).

**Požadovaný assert contract:** Hned potom je N2 skrytá; po volání `viditelne([])` (komentář: pokles skončil) vrací `viditelne([_n2])` jednu radu.

**Meze:** Neověřuje pořadí s jinými radami. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-6a389c42c2da5e66"></a>
#### `_n3`

**ID:** `SYMBOL-6a389c42c2da5e66` · **Umístění:** `6–15` · **Role:** pomocná definice

Vstup `iob` (U). Vrátí `UpozorneniKorekce(UpozorneniKorekceKod.n3, iobU: iob)` ([`UpozorneniKorekce`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-fe0b9d7b619c9ff4)). Rozsah registru začíná dokumentačním komentářem souboru na ř. 6; samotná funkce je na ř. 14–15. Použití: 2 z 3 případů modulu ([`main.@test:1`](#symbol-94abf18d16c64131), [`main.@test:2`](#symbol-2dd62eb0308c76c4)).

<a id="symbol-7774981a221c5af4"></a>
#### `main`

**ID:** `SYMBOL-7774981a221c5af4` · **Umístění:** `19–41` · **Role:** registrační kořen

Lokální `void main()`. Registruje `setUp(SkryteRadyKorekce.reset)` jako tear-off (před každým případem vymaže skryté rady) a tři případy na nejvyšší úrovni.

## Modul 8: `iob_parametry_2026_10_02_test.dart`

**Zdroj:** `mobile/test/utils/iob_parametry_2026_10_02_test.dart`

Mobilní modul pokrývá parametry IOB v mobilu (B7): shodu s dnešní tabulkou, golden čísla šablony v1, okno dávek podle největší DIA, validaci, sdílený soubor se serverem, API kontrakt `GET /iob/nastaveni` a cache parametrů v [`IobParametryService`](../mobile/iob-klienti-cache.md#symbol-3b66f2330ec53ca7). Konstanta `_fixture` (ř. 33) míří na sdílený soubor `../backend/tests/fixtures/iob_parametry_shoda_2026_10_02.json`, cesta tedy předpokládá spuštění z `mobile/`; obsah souboru se zde nečetl. Pevný čas `_ted` (ř. 35) je 2. 10. 2026 12:00 UTC. `main` na řádku 125 registruje `tearDown(IobCalculator.resetNaNenactene)` jako tear-off bez vlastní identity: po každém případu se kalkulátor vrátí do stavu „nenačteno“.

### Dohledatelné test cases

<a id="symbol-55b2b6817303e548"></a>
#### 1. Výchozí stav „nenačteno“ používá dnešní tabulku

**ID:** `SYMBOL-55b2b6817303e548` · **Callback:** `128–142` · **Původní název:** `výchozí stav = nenačteno ⇒ dnešní tabulka`

**Příprava:** Čerstvý stav kalkulátoru.

**Požadovaný assert contract:** `IobCalculator.parametryNactene` je `false`; [`iobTabulkySeShoduji`](../mobile/iob-vypocet-parametry.md#symbol-702a1a6d1f96d7da) potvrdí shodu aktivních parametrů s `parametryPredB7` i předvolby `IobPredvolby.migrace` s `parametryPredB7`.

**Meze:** Hodnoty tabulky se nečetly. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-a0ca62d7b3c7edf4"></a>
#### 2. Bez parametrů je IOB stejný jako s migrovanými

**ID:** `SYMBOL-a0ca62d7b3c7edf4` · **Callback:** `144–166` · **Původní název:** `calculateIob: bez parametrů == s parametry migrace (každý čas)`

**Příprava:** `_pestreDavky()`; posun času od −30 do 327 min po 7 min (52 bodů).

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) bez parametrů i s `IobPredvolby.migrace` vrací stejné číslo; [`calculateIobPresne`](../mobile/iob-vypocet-parametry.md#symbol-94c96422148927aa) totéž bez zaokrouhlení.

**Meze:** Název slibuje „každý čas“; kód zkouší 52 bodů po 7 min. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-62f953fb6328b24e"></a>
#### 3. Po nastavení migrovaných parametrů se výpočet nezmění

**ID:** `SYMBOL-62f953fb6328b24e` · **Callback:** `168–187` · **Původní název:** `calculateIob po nastavParametry(migrace) == před načtením`

**Příprava:** `_pestreDavky()`; 25 bodů od 0 do 312 min po 13 min před a po [`nastavParametry`](../mobile/iob-vypocet-parametry.md#symbol-c8a868499581cd75)`(IobPredvolby.migrace)`.

**Požadovaný assert contract:** `parametryNactene` je po nastavení `true` a oba seznamy IOB se rovnají.

**Meze:** Jen předvolba migrace. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-92275e8d2d3bca9a"></a>
#### 4. Zaokrouhlený IOB je přesný IOB na jedno desetinné místo

**ID:** `SYMBOL-92275e8d2d3bca9a` · **Callback:** `189–196` · **Původní název:** `calculateIob = zaokrouhlené calculateIobPresne (1 desetina)`

**Příprava:** `_pestreDavky()` v čase `_ted`.

**Požadovaný assert contract:** `calculateIob` se rovná `double.parse(presne.toStringAsFixed(1))`.

**Meze:** Jediný čas. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-728aaed99b038722"></a>
#### 5. Golden A2 beze změny: 10 U NovoRapid po 120 min

**ID:** `SYMBOL-728aaed99b038722` · **Callback:** `198–203` · **Původní název:** `golden A2 beze změny: 10 U NovoRapid ve 120 min ≈ 4.1 U`

**Příprava:** Jedna dávka 10 U NovoRapid 120 min před `_ted`.

**Požadovaný assert contract:** Před i po nastavení předvolby migrace `closeTo(4.1, 0.05)` U.

**Meze:** Golden hodnota dokládá očekávání programu, ne medicínskou správnost. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-80e4b15cad84f29d"></a>
#### 6. Fiasp 4 U po 120 min: v1 1,26 U, dnes 0,96 U

**ID:** `SYMBOL-80e4b15cad84f29d` · **Callback:** `207–221` · **Původní název:** `Fiasp 4 U po 120 min ≈ 1,26 U (dnes 0,96)`

**Příprava:** Dávka Fiasp 4 U 120 min před `_ted`.

**Požadovaný assert contract:** [`calculateIobPresne`](../mobile/iob-vypocet-parametry.md#symbol-94c96422148927aa) s `IobPredvolby.loop` `closeTo(1.26, 0.05)` U, bez parametrů `closeTo(0.96, 0.05)` U.

**Meze:** Shoduje se se serverovým golden číslem jen podle literálů; server se nevolá. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-a593bf8307faca48"></a>
#### 7. NovoRapid 12 U po 180 min: v1 2,50 U, dnes 1,91 U

**ID:** `SYMBOL-a593bf8307faca48` · **Callback:** `223–239` · **Původní název:** `NovoRapid 12 U po 180 min ≈ 2,50 U (dnes 1,91)`

**Příprava:** Dávka NovoRapid 12 U 180 min před `_ted`.

**Požadovaný assert contract:** S předvolbou v1 `closeTo(2.50, 0.05)` U, bez parametrů `closeTo(1.91, 0.05)` U.

**Meze:** Dva body jednoho podtypu. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-02b3e1aab035503a"></a>
#### 8. Aktivní parametry ze serveru platí bez argumentu

**ID:** `SYMBOL-02b3e1aab035503a` · **Callback:** `241–252` · **Původní název:** `aktivní parametry (null) = nastavené ze serveru`

**Příprava:** `nastavParametry(IobPredvolby.loop, verze: "v1")`; dávka Fiasp 4 U po 120 min.

**Požadovaný assert contract:** Výpočet bez argumentu `parametry` se rovná výpočtu s explicitní předvolbou v1.

**Meze:** Jen jedna předvolba. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-802e85cbb8a01ab0"></a>
#### 9. Neznámý podtyp bere NovoRapid z aktivní tabulky

**ID:** `SYMBOL-802e85cbb8a01ab0` · **Callback:** `254–271` · **Původní název:** `neznámý subtyp ⇒ novorapid z AKTIVNÍ tabulky (jako server)`

**Příprava:** Dávka 5 U podtypu `xyz` a stejná dávka `novorapid`, obě 200 min před `_ted`, předvolba v1.

**Požadovaný assert contract:** Oba přesné výsledky jsou si rovny.

**Meze:** Neověřuje rozpoznání podtypu z názvu. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-5c07acf5a723fdae"></a>
#### 10. Živý příklad počítá stejnou funkcí jako dávka

**ID:** `SYMBOL-5c07acf5a723fdae` · **Callback:** `273–288` · **Původní název:** `živý příklad = stejná funkce jako výpočet dávky`

**Příprava:** Fiasp 4 U po 120 min, předvolba v1.

**Požadovaný assert contract:** [`prikladIob`](../mobile/iob-vypocet-parametry.md#symbol-47af1e88d1123222)`(subtyp: "fiasp", davkaU: 4, minutPo: 120, parametry: loop)` se rovná [`calculateIobPresne`](../mobile/iob-vypocet-parametry.md#symbol-94c96422148927aa) pro stejnou dávku.

**Meze:** Zobrazení příkladu na obrazovce neověřuje. Vazba: [CALC-IOB-UI-PREVIEW](../../technika/iob-nastaveni-obrazovka.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-1308d7bdfd422930"></a>
#### 11. Okno dávek podle předvolby: 300, 300, 360, 300 min

**ID:** `SYMBOL-1308d7bdfd422930` · **Callback:** `292–300` · **Původní název:** `nenačteno ⇒ 300, migrace ⇒ 300, Loop ⇒ 360, AAPS ⇒ 300`

**Příprava:** Postupně nenačteno, migrace, v1 (Loop) a předvolba 5 h.

**Požadovaný assert contract:** [`oknoMin`](../mobile/iob-vypocet-parametry.md#symbol-4b3b8ff5b869dd15) je 300, 300, 360 a 300 min.

**Meze:** Hodnoty předvoleb se nečetly. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md), [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-4896bee9ca7ca614"></a>
#### 12. Vlastní DIA 9 h zvětší okno, nikdy pod 300 min

**ID:** `SYMBOL-4896bee9ca7ca614` · **Callback:** `302–309` · **Původní název:** `vlastní 9 h u jednoho subtypu ⇒ 540; nikdy méně než 300`

**Příprava:** Tabulka DIA 255/vrchol 60 min pro všechny `kIobSubtypy`, potom Humalog 540/75.

**Požadovaný assert contract:** [`oknoProParametry`](../mobile/iob-vypocet-parametry.md#symbol-c9fdf59fcc985084) vrací 300 a po změně 540 min.

**Meze:** Jen jedna hodnota pod 300 min. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md), [CALC-IOB-OKNO](../../medicina/iob.md).

<a id="symbol-98e0d3c1d6e9a69b"></a>
#### 13. Okno DAO bez a s počtem hodin

**ID:** `SYMBOL-98e0d3c1d6e9a69b` · **Callback:** `311–320` · **Původní název:** `DAO okno: bez hoursBack = oknoMin, s hoursBack = hodiny`

**Příprava:** Předvolba v1, potom reset.

**Požadovaný assert contract:** [`InsulinDoseDao.oknoIob`](../mobile/inzulinove-davky-dao.md#symbol-64e6a706fa9556db) bez argumentu je 360 min, s `hoursBack: 720` je 720 h a po resetu 300 min.

**Meze:** Dotaz do databáze neprovádí. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-c03b01d823339645"></a>
#### 14. Dávka stará 330 min se počítá jen s v1

**ID:** `SYMBOL-c03b01d823339645` · **Callback:** `322–335` · **Původní název:** `dávka 330 min stará: s Loopem se počítá, s dnešní tabulkou ne`

**Příprava:** NovoRapid 10 U 330 min před `_ted`.

**Požadovaný assert contract:** Bez parametrů přesně `0.0` U, s předvolbou v1 víc než 0 U.

**Meze:** Jedno stáří. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-22fc81eed7c9eb0b"></a>
#### 15. Runbook B7.7: chyby a varování validace Fiaspu

**ID:** `SYMBOL-22fc81eed7c9eb0b` · **Callback:** `343–351` (volání na ř. 342) · **Původní název:** `runbook B7.7: 200 / 600 / peak 30 u Fiaspu ⇒ chyby; 240 ⇒ varování`

**Příprava:** Lokální `v` volá [`validujIobParametr`](../mobile/iob-vypocet-parametry.md#symbol-bf0bf278d88ac584).

**Požadovaný assert contract:** Fiasp 200/55 chyby `["dia_mimo_meze", "dia_krok"]`, 600/55 `["dia_mimo_meze"]`, 360/30 `["peak_mimo_meze"]`; 240/55 bez chyb s varováním `["dia_pod_5h"]`; 300/55 bez varování.

**Meze:** Jen Fiasp. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-3ac19eee783d0f4d"></a>
#### 16. A5: vrchol nejvýš DIA/2 − 5

**ID:** `SYMBOL-3ac19eee783d0f4d` · **Callback:** `353–357` · **Původní název:** `A5: peak ≤ DIA/2 − 5`

**Příprava:** Jiný rychlý inzulin s DIA 240 min.

**Požadovaný assert contract:** Vrchol 120 min dává chybu `peak_nad_polovinou_dia`, 115 min žádnou chybu; [`IobMeze.peakMaxProDia`](../mobile/iob-vypocet-parametry.md#symbol-442b5cbee4d39fac)`(240) == 115`.

**Meze:** Jedna DIA. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-b3b98b8aa02f19ee"></a>
#### 17. Kroky, rozsahy podtypů a neznámý podtyp

**ID:** `SYMBOL-b3b98b8aa02f19ee` · **Callback:** `359–375` · **Původní název:** `kroky, rozsahy subtypů, neznámý subtyp`

**Příprava:** Lokální `v` a všechny předvolby.

**Požadovaný assert contract:** NovoRapid 365/75 `["dia_krok"]`, 360/77 `["peak_krok"]`; Lyumjev 360/35 bez chyb; Humalog 360/45 `["peak_mimo_meze"]`; `xyz` `["neznamy_subtyp"]`. V1, předvolba 5 h i migrace jsou pro všechny `kIobSubtypy` bez chyb.

**Meze:** Varování u předvoleb nekontroluje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-4ef1bc2a9a12a400"></a>
#### 18. Nepoužitelná tabulka se odmítne a stav zůstane

**ID:** `SYMBOL-4ef1bc2a9a12a400` · **Callback:** `377–395` · **Původní název:** `nastavParametry odmítne nepoužitelnou tabulku a stav nezmění`

**Příprava:** Nastavená předvolba v1 (verze `l`); tabulka 240/120 pro všechny podtypy a neúplná tabulka jen s Fiaspem.

**Požadovaný assert contract:** Obě volání [`nastavParametry`](../mobile/iob-vypocet-parametry.md#symbol-c8a868499581cd75) vyhodí `ArgumentError`; `verzeParametru` zůstane `l` a `oknoMin` 360.

**Meze:** Text chyby nekontroluje. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-00a46f5a0516bddf"></a>
#### 19. Oznámení o změně parametrů

**ID:** `SYMBOL-00a46f5a0516bddf` · **Callback:** `397–406` · **Původní název:** `zmenaParametru hlásí změnu (dashboard přepočítá okno)`

**Příprava:** Posluchač `l` na `IobCalculator.zmenaParametru`; dvakrát stejné nastavení v1 a reset.

**Požadovaný assert contract:** Posluchač je zavolán právě dvakrát (druhé stejné nastavení se podle komentáře nehlásí).

**Meze:** Neověřuje přepočet okna na Přehledu zmíněný v názvu. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-bde39fe8c1fd0bdc"></a>
#### 20. Předvolby ve sdíleném souboru odpovídají mobilu

**ID:** `SYMBOL-bde39fe8c1fd0bdc` · **Callback:** `422–439` · **Původní název:** `předvolby ve fixture = předvolby v mobilu`

**Příprava:** Data `fx` z `setUpAll`; tabulky přes `_tabulkaZFixture`.

**Požadovaný assert contract:** [`iobTabulkySeShoduji`](../mobile/iob-vypocet-parametry.md#symbol-702a1a6d1f96d7da) potvrdí shodu `loop`, `aaps` a `migrace` se `IobPredvolby`.

**Meze:** Obsah souboru se nečetl. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-e5cfdf33cbe68868"></a>
#### 21. IOB ze sdíleného souboru odpovídá serveru

**ID:** `SYMBOL-e5cfdf33cbe68868` · **Callback:** `441–472` · **Původní název:** `IOB: calculateIobPresne == serverový calculate_iob_at_time`

**Příprava:** Případy `pripady` ze sdíleného souboru; dávky přes `_davka` včetně `is_prime`.

**Požadovaný assert contract:** Seznam případů není prázdný a [`calculateIobPresne`](../mobile/iob-vypocet-parametry.md#symbol-94c96422148927aa) v čase `_ted` je pro každý případ `closeTo(ocekavane_iob, 0.001)` U.

**Meze:** Název slibuje rovnost se serverovým `calculate_iob_at_time`, kód ale porovnává s tolerancí 0,001 U k číslu v souboru; platí kód. Server se nevolá; serverový protějšek používá toleranci `1e-9`. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-8e1716aad11eea51"></a>
#### 22. Validace ze sdíleného souboru odpovídá serveru

**ID:** `SYMBOL-8e1716aad11eea51` · **Callback:** `474–497` · **Původní název:** `validace: kódy chyb a varování == server`

**Příprava:** Položky `validace` ze sdíleného souboru.

**Požadovaný assert contract:** Seznam není prázdný a [`validujIobParametr`](../mobile/iob-vypocet-parametry.md#symbol-bf0bf278d88ac584) dává chyby i varování `unorderedEquals` se souborem.

**Meze:** Pořadí kódů nekontroluje (server ano). Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-e53ff31d7d49f9f5"></a>
#### 23. Odpověď GET /iob/nastaveni se přečte, vadná vyhodí výjimku

**ID:** `SYMBOL-e53ff31d7d49f9f5` · **Callback:** `501–539` · **Původní název:** `odpověď serveru se přečte; vadná ⇒ FormatException`

**Příprava:** Úplná mapa s verzí `17`, `bez_nastaveni: true`, parametry v1, jednou položkou Fiasp a `max_dia_min: 360`; neúplná mapa s verzí `1` a jen Fiaspem.

**Požadovaný assert contract:** [`IobNastaveni.fromJson`](../mobile/iob-klienti-cache.md#symbol-cd972b3c0f9985ab) dává `verze == "17"`, `bezNastaveni == true`, parametry shodné s v1 a `polozka("fiasp")?.predvolba == "loop"`; neúplná mapa vyhodí `FormatException`.

**Meze:** HTTP klienta nevolá. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-795ef80cee32689e"></a>
#### 24. Ze serveru do výpočtu a cache, po restartu z cache

**ID:** `SYMBOL-795ef80cee32689e` · **Callback:** `558–574` · **Původní název:** `server ⇒ výpočet + cache s user_id; restart ⇒ z cache`

**Příprava:** `setUp` připraví aktivní účet 7 a odpověď v1.

**Požadovaný assert contract:** `obnovZeServeru` vrátí nastavení, kalkulátor je načtený s oknem 360 min; cache pod `prefKlic` má `user_id == 7` a `verze == "v1"`. Po resetu `nactiZCache` vrátí `true`, verze je `v1` a okno 360 min.

**Meze:** Skutečný restart aplikace nenapodobuje, jen reset paměti. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-04013770e765411d"></a>
#### 25. Cache jiného účtu se nepoužije a smaže

**ID:** `SYMBOL-04013770e765411d` · **Callback:** `576–584` · **Původní název:** `⛔ cache jiného účtu se nepoužije (a smaže se)`

**Příprava:** Po načtení ze serveru reset a přepnutí aktivního účtu na 8.

**Požadovaný assert contract:** `nactiZCache` vrátí `false`, kalkulátor zůstane nenačtený a klíč cache je smazaný.

**Meze:** Jen změna ID účtu. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-eb7bcb345c33beb0"></a>
#### 26. Offline bez cache zůstane „nenačteno“

**ID:** `SYMBOL-eb7bcb345c33beb0` · **Callback:** `586–592` · **Původní název:** `offline bez cache ⇒ zůstane „nenačteno" (dnešní tabulka)`

**Příprava:** Odpověď `null`, takže `_FakeApi.nacti` vyhodí výjimku.

**Požadovaný assert contract:** `obnovKdyzTreba` zavolá API jednou, kalkulátor zůstane nenačtený s oknem 300 min.

**Meze:** Text chyby ani opakování nekontroluje. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-4fbbe8a238523e6f"></a>
#### 27. Offline s cache téhož účtu použije cache

**ID:** `SYMBOL-4fbbe8a238523e6f` · **Callback:** `594–601` · **Původní název:** `offline s cache téhož účtu ⇒ použije cache`

**Příprava:** Načtení ze serveru, reset, potom odpověď `null`.

**Požadovaný assert contract:** Po `obnovKdyzTreba` je kalkulátor načtený s verzí `v1`.

**Meze:** Počet volání API nekontroluje. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-7b971eb7ebc05022"></a>
#### 28. Čerstvé parametry nejdou znovu na server

**ID:** `SYMBOL-7b971eb7ebc05022` · **Callback:** `603–607` · **Původní název:** `čerstvé parametry ⇒ obnovKdyzTreba nejde na server`

**Příprava:** Načtení ze serveru a hned `obnovKdyzTreba`.

**Požadovaný assert contract:** API bylo zavoláno jen jednou.

**Meze:** Hranici čerstvosti netestuje. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-72c420c20ab67a62"></a>
#### 29. Změna generace účtu zruší načtení

**ID:** `SYMBOL-72c420c20ab67a62` · **Callback:** `609–614` · **Původní název:** `změna generace účtu ⇒ nenačteno`

**Příprava:** Načtení ze serveru, potom `AccountScope.bumpGeneration("test_b7")`.

**Požadovaný assert contract:** `parametryNactene` je před změnou `true` a po ní `false`.

**Meze:** Cache po změně generace nekontroluje. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-7eacb3b85f5f6af1"></a>
#### 30. Smazání cache maže i paměť

**ID:** `SYMBOL-7eacb3b85f5f6af1` · **Callback:** `616–626` · **Původní název:** `přepnutí účtu maže cache (prefsOsobni) i paměť`

**Příprava:** Načtení ze serveru.

**Požadovaný assert contract:** `AccountSwitchCleanup.prefsOsobni` obsahuje `IobParametryService.prefKlic`; po `smazCache` je klíč smazaný a kalkulátor nenačtený.

**Meze:** Název mluví o přepnutí účtu; test přepnutí nevolá, ověřuje seznam klíčů a přímé `smazCache`. Vazba: [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-17bac474e8ae47ae"></a>
#### `_davka`

**ID:** `SYMBOL-17bac474e8ae47ae` · **Umístění:** `37–66` · **Role:** pomocná definice

Vytvoří syntetický `InsulinDoseRow`. Vstupy: povinné `amount` (U) a `minutPred` (min), volitelně `insulinName` (výchozí NovoRapid), `insulinType` (výchozí `rapid`; `null` převede na `rapid`, komentář vysvětluje povinný sloupec), `insulinSubtype` a `isPrime`. Čas je `_ted − minutPred`; lokální UUID a idempotenční klíč skládá z času, množství, názvu a minut. Pevné `localId` a `userId` 1, zdroj `manual`, `isDeleted: false`, stav `synced`. Bez účinků. Použití: 8 z 30 případů modulu ([`main.@group:1.@test:5`](#symbol-728aaed99b038722), [`main.@group:2.@test:1`](#symbol-80e4b15cad84f29d), [`main.@group:2.@test:2`](#symbol-a593bf8307faca48), [`main.@group:2.@test:3`](#symbol-02b3e1aab035503a), [`main.@group:2.@test:4`](#symbol-802e85cbb8a01ab0), [`main.@group:2.@test:5`](#symbol-5c07acf5a723fdae), [`main.@group:3.@test:4`](#symbol-c03b01d823339645), [`main.@group:5.@test:2`](#symbol-e5cfdf33cbe68868)); v definici [`_pestreDavky`](#symbol-01c25f843c73922e).

<a id="symbol-01c25f843c73922e"></a>
#### `_pestreDavky`

**ID:** `SYMBOL-01c25f843c73922e` · **Umístění:** `68–86` · **Role:** pomocná definice

Vrátí 15 dávek podle dokumentačního komentáře (ř. 68–69): Fiasp 4 U v 0 a 37 min, NovoRapid 6,5 U/95, Humalog 3 U/130, Apidra 2,5 U/200, Lyumjev 5 U/61, jiný rychlý 1,5 U/250, název „Fiasp“ 2 U/45 a „Humalog Junior“ 2 U/75 bez podtypu, neznámý podtyp 3 U/110, prostřik 2 U/20, bazál 12 U/60, budoucí dávka 3 U za 10 min a dávky NovoRapid 8 U/299 a Fiasp 8 U/241 min. Použití: 3 z 30 případů modulu ([`main.@group:1.@test:2`](#symbol-a0ca62d7b3c7edf4), [`main.@group:1.@test:3`](#symbol-62f953fb6328b24e), [`main.@group:1.@test:4`](#symbol-92275e8d2d3bca9a)).

<a id="symbol-0b8c3fbcc8a0e68e"></a>
#### `_tabulkaZFixture`

**ID:** `SYMBOL-0b8c3fbcc8a0e68e` · **Umístění:** `88–92` · **Role:** pomocná definice

Převede surová data přes [`iobTabulkaZJson`](../mobile/iob-vypocet-parametry.md#symbol-0ed65297e2c0db2e). Obsahuje vlastní `expect(t, isNotNull)`, takže vadná tabulka ve sdíleném souboru shodí volající případ. Vrátí tabulku. Použití: 2 z 30 případů modulu ([`main.@group:5.@test:1`](#symbol-bde39fe8c1fd0bdc), [`main.@group:5.@test:2`](#symbol-e5cfdf33cbe68868)).

<a id="symbol-3902d9c8440c58c7"></a>
#### `_FakeApi`

**ID:** `SYMBOL-3902d9c8440c58c7` · **Umístění:** `94–107` · **Role:** pomocná definice

Podtřída `IobNastaveniApiClient` s měnitelnou funkcí `odpoved` a počítadlem `volani`. Síť nepoužívá. Použití: v definicích [`main.@group:7`](#symbol-938d487c4d9b5046), [`main.@group:7.@setUp:1`](#symbol-9472e0edaad17d86).

<a id="symbol-da856acbfa1a5c4a"></a>
#### `_FakeApi.new`

**ID:** `SYMBOL-da856acbfa1a5c4a` · **Umístění:** `95` · **Role:** pomocná definice · **Vlastník:** [`_FakeApi`](#symbol-3902d9c8440c58c7)

Konstruktor uloží `odpoved` a předá rodiči nový `Dio()`.

<a id="symbol-70127d140eb3ae5f"></a>
#### `_FakeApi.nacti`

**ID:** `SYMBOL-70127d140eb3ae5f` · **Umístění:** `100–106` · **Role:** pomocná definice · **Vlastník:** [`_FakeApi`](#symbol-3902d9c8440c58c7)

Přepisuje `nacti({Duration? timeout})`: zvýší `volani`, zavolá `odpoved()` a při `null` vyhodí `Exception("offline")`, jinak vrátí nastavení. `timeout` ignoruje.

<a id="symbol-5249c4ee686ffb29"></a>
#### `_odpoved`

**ID:** `SYMBOL-5249c4ee686ffb29` · **Umístění:** `109–122` · **Role:** pomocná definice

Vstupy: tabulka a verze. Vrátí [`IobNastaveni.fromJson`](../mobile/iob-klienti-cache.md#symbol-cd972b3c0f9985ab) s danou verzí, `bez_nastaveni: false`, parametry převedenými na `dia_min`/`peak_min` a prázdnými položkami. Použití: v definici [`main.@group:7.@setUp:1`](#symbol-9472e0edaad17d86).

<a id="symbol-b1dbdfba3340e2d8"></a>
#### `main`

**ID:** `SYMBOL-b1dbdfba3340e2d8` · **Umístění:** `124–628` · **Role:** registrační kořen

Lokální `void main()`. Registruje `tearDown(IobCalculator.resetNaNenactene)` jako tear-off ([`resetNaNenactene`](../mobile/iob-vypocet-parametry.md#symbol-25d224113a7b3b90) po každém případu) a sedm skupin.

<a id="symbol-908a00330ce981e3"></a>
#### `main.@group:1`

**ID:** `SYMBOL-908a00330ce981e3` · **Umístění:** `127–204` · **Role:** registrační kořen

Registruje skupinu „🔒 bit po bitu s dnešními parametry (migrace)“ s pěti případy.

<a id="symbol-a05189fcf52668e5"></a>
#### `main.@group:2`

**ID:** `SYMBOL-a05189fcf52668e5` · **Umístění:** `206–289` · **Role:** registrační kořen

Registruje skupinu „golden runbooku B7.3 (šablona v1 = Loop)“ s pěti případy.

<a id="symbol-cd2372ba11898e4d"></a>
#### `main.@group:3`

**ID:** `SYMBOL-cd2372ba11898e4d` · **Umístění:** `291–336` · **Role:** registrační kořen

Registruje skupinu „⭐ A8: okno dávek = max(DIA) uživatele“ se čtyřmi případy.

<a id="symbol-0222a44c6c5601b2"></a>
#### `main.@group:4`

**ID:** `SYMBOL-0222a44c6c5601b2` · **Umístění:** `338–407` · **Role:** registrační kořen

Registruje skupinu „validace mezí + A5 (kódy jako server)“: lokální funkci `v` a pět případů.

<a id="symbol-377ab848b45c77d9"></a>
#### `main.@group:4.v`

**ID:** `SYMBOL-377ab848b45c77d9` · **Umístění:** `339–340` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4`](#symbol-0222a44c6c5601b2)

Lokální funkce skupiny: `v(s, d, p)` vrací [`validujIobParametr`](../mobile/iob-vypocet-parametry.md#symbol-bf0bf278d88ac584)`(subtyp: s, diaMin: d, peakMin: p)`. Volají ji první tři případy skupiny 4: [`main.@group:4.@test:1`](#symbol-22fc81eed7c9eb0b), [`main.@group:4.@test:2`](#symbol-3ac19eee783d0f4d) a [`main.@group:4.@test:3`](#symbol-b3b98b8aa02f19ee).

<a id="symbol-08e72a5baa74ff38"></a>
#### `main.@group:4.@test:5.l`

**ID:** `SYMBOL-08e72a5baa74ff38` · **Umístění:** `399` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4.@test:5`](#symbol-00a46f5a0516bddf)

Lokální posluchač případu: zvýší počítadlo `pocet` o jednu.

<a id="symbol-52a036694ac293a7"></a>
#### `main.@group:5`

**ID:** `SYMBOL-52a036694ac293a7` · **Umístění:** `409–498` · **Role:** registrační kořen

Registruje skupinu „⭐ shoda se serverem (sdílený fixture)“ s proměnnou `late Map<String, dynamic> fx`, jedním `setUpAll` a třemi případy.

<a id="symbol-bc87318a25b3e23a"></a>
#### `main.@group:5.@setUpAll:1`

**ID:** `SYMBOL-bc87318a25b3e23a` · **Umístění:** `412–420` · **Role:** registrační kořen

Jednou před skupinou ověří `expect(f.existsSync(), isTrue)` pro soubor `_fixture` (s důvodem, že ho vytváří backend B7) a načte jeho JSON do `fx`. Když soubor chybí, selže příprava celé skupiny.

<a id="symbol-1da1c551a2f70d9f"></a>
#### `main.@group:6`

**ID:** `SYMBOL-1da1c551a2f70d9f` · **Umístění:** `500–540` · **Role:** registrační kořen

Registruje skupinu „API kontrakt GET /iob/nastaveni“ s jedním případem.

<a id="symbol-938d487c4d9b5046"></a>
#### `main.@group:7`

**ID:** `SYMBOL-938d487c4d9b5046` · **Umístění:** `542–627` · **Role:** registrační kořen

Registruje skupinu „cache a účty (IobParametryService)“ s proměnnými `api`, `sluzba` a `odpoved`, s `setUp`, `tearDown` a sedmi případy.

<a id="symbol-9472e0edaad17d86"></a>
#### `main.@group:7.@setUp:1`

**ID:** `SYMBOL-9472e0edaad17d86` · **Umístění:** `547–554` · **Role:** registrační kořen

Před každým případem skupiny nastaví mock `SharedPreferences` s aktivním účtem 7 (`AccountScope.prefKeyActiveAccountUserId`), odpověď `_odpoved(IobPredvolby.loop, "v1")`, novou `_FakeApi` a novou [`IobParametryService`](../mobile/iob-klienti-cache.md#symbol-3b66f2330ec53ca7) s továrnou na tuto atrapu.

<a id="symbol-f27a5426fc318eb6"></a>
#### `main.@group:7.@tearDown:1`

**ID:** `SYMBOL-f27a5426fc318eb6` · **Umístění:** `556` · **Role:** registrační kořen

Po každém případu skupiny zavolá `sluzba.dispose()`.

## Dohledatelnost vnořených callbacků

Vnořené callbacky nejsou samostatné test cases. Každý má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-66f99020664a4c23"></a>`SYMBOL-66f99020664a4c23` · 46 | `FakeResult.scalars.lambda#1`, `scalars().all()` | [helper `FakeResult.scalars`](#symbol-2461e146dd75c095) | Bez argumentů vrátí novou kopii seznamu `_scalars_all`; vlastní rozhodování nemá. |
| <a id="symbol-245fa093e3b6425a"></a>`SYMBOL-245fa093e3b6425a` · 275 | `_Res.scalars.lambda#1`, `scalars().all()` | [helper `_Res.scalars`](#symbol-b03c596ce8e4ac36) | Vrátí novou kopii seznamu `_all`. |
| <a id="symbol-93ec8f8dceadf057"></a>`SYMBOL-93ec8f8dceadf057` · 307 | `test_a7_uzivatel_bez_radku_dostane_v1_a_varovani_2026_10_02.lambda#1`, náhrada `ip.logger.warning` | [případ `test_a7_uzivatel_bez_radku_dostane_v1_a_varovani_2026_10_02`](#symbol-8969e008a5689750) | Přijme událost a klíčová slova a připíše dvojici do seznamu `zapsano`; případ z něj čte první zápis logu. |
| <a id="symbol-b41c02479e9d90f0"></a>`SYMBOL-b41c02479e9d90f0` · 403 | `test_put_mimo_meze_422_cesky_nic_neulozi_2026_10_02._profil.lambda#1`, `scalar_one_or_none()` | [helper `test_put_mimo_meze_422_cesky_nic_neulozi_2026_10_02._profil`](#symbol-56f24a5300702e8a) | Vrátí `None`: profil uživatele nenalezen. |
| <a id="symbol-11470196d23c0adb"></a>`SYMBOL-11470196d23c0adb` · 146 | `test_c21_druhy_pozadavek_behem_prepoctu_se_provede_po_dobehnuti.lambda#1`, predikát `_wait_for` | [případ `test_c21_druhy_pozadavek_behem_prepoctu_se_provede_po_dobehnuti`](#symbol-916cc283cc5e9ade) | Vrátí, zda atrapa zaznamenala aspoň 2 volání. |
| <a id="symbol-4520ba822727e412"></a>`SYMBOL-4520ba822727e412` · 179 | `test_c21_hook_po_editaci_davky_se_behem_prepoctu_nezahodi.lambda#1`, predikát `_wait_for` | [případ `test_c21_hook_po_editaci_davky_se_behem_prepoctu_nezahodi`](#symbol-d022e2cf20aefc5a) | Vrátí, zda atrapa zaznamenala aspoň 2 volání. |
| <a id="symbol-76edbdcb399e4c6e"></a>`SYMBOL-76edbdcb399e4c6e` · 209 | `test_c21_chyba_prvniho_prepoctu_neblokuje_cekajici.lambda#1`, predikát `_wait_for` | [případ `test_c21_chyba_prvniho_prepoctu_neblokuje_cekajici`](#symbol-dc48546e54645801) | Vrátí, zda atrapa zaznamenala aspoň 2 volání. |
| <a id="symbol-5d9882c9854ea96d"></a>`SYMBOL-5d9882c9854ea96d` · 241 | `test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje.lambda#1`, predikát `_wait_for` | [případ `test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`](#symbol-eb7b05c5e9562b0a) | Vrátí, zda atrapa zaznamenala aspoň 1 volání. |
| <a id="symbol-18f715ae3a90a143"></a>`SYMBOL-18f715ae3a90a143` · 253 | `test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje.lambda#2`, predikát `_wait_for` | [případ `test_c21_push_davky_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`](#symbol-eb7b05c5e9562b0a) | Vrátí, zda uživatel už není v množině běžících přepočtů. |
| <a id="symbol-7b32163cb0c5096f"></a>`SYMBOL-7b32163cb0c5096f` · 383 | `main.@group:4.@test:4.@expect:1`, `expect(..., throwsArgumentError)` | [případ `main.@group:4.@test:4`](#symbol-4ef1bc2a9a12a400) | Zavolá [`nastavParametry`](../mobile/iob-vypocet-parametry.md#symbol-c8a868499581cd75) s tabulkou 240/120 pro všechny podtypy a verzí `x`; `expect` čeká `ArgumentError`. |
| <a id="symbol-b42ecd3ba7ae8c47"></a>`SYMBOL-b42ecd3ba7ae8c47` · 390 | `main.@group:4.@test:4.@expect:2`, `expect(..., throwsArgumentError)` | [případ `main.@group:4.@test:4`](#symbol-4ef1bc2a9a12a400) | Zavolá [`nastavParametry`](../mobile/iob-vypocet-parametry.md#symbol-c8a868499581cd75) s neúplnou tabulkou jen s Fiaspem a verzí `y`; `expect` čeká `ArgumentError`. |
| <a id="symbol-41c79cbb9ac5318c"></a>`SYMBOL-41c79cbb9ac5318c` · 401 | `main.@group:4.@test:5.@addTearDown:1`, `addTearDown` | [případ `main.@group:4.@test:5`](#symbol-00a46f5a0516bddf) | Po případu odebere posluchače `l` z `IobCalculator.zmenaParametru`. |
| <a id="symbol-f83be4a51b5f1786"></a>`SYMBOL-f83be4a51b5f1786` · 531–536 | `main.@group:6.@test:1.@expect:1`, `expect(..., throwsFormatException)` | [případ `main.@group:6.@test:1`](#symbol-e53ff31d7d49f9f5) | Zavolá [`IobNastaveni.fromJson`](../mobile/iob-klienti-cache.md#symbol-cd972b3c0f9985ab) s neúplnou mapou (verze `1`, jen Fiasp, bez `bez_nastaveni` a `polozky`); `expect` čeká `FormatException`. |
| <a id="symbol-8820b8b6c920cdb3"></a>`SYMBOL-8820b8b6c920cdb3` · 552 | `main.@group:7.@setUp:1.@_FakeApi:1`, argument konstruktoru `_FakeApi` | [registrace `main.@group:7.@setUp:1`](#symbol-9472e0edaad17d86) | Vrátí aktuální hodnotu proměnné skupiny `odpoved`; případy ji tak mohou později nastavit na `null` a simulovat výpadek. |
| <a id="symbol-4d04335049398935"></a>`SYMBOL-4d04335049398935` · 553 | `main.@group:7.@setUp:1.@api:1`, pojmenovaný argument `api:` služby | [registrace `main.@group:7.@setUp:1`](#symbol-9472e0edaad17d86) | Továrna vrací atrapu `api` připravenou v `setUp`. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy a docstringy jako „bit po bitu“, „shoda server × mobil“ nebo „nikdy neblokuje“ popisují záměr autora testu; každý případ výše uvádí, co aserce skutečně porovnávají. Mobilní moduly server nevolají a porovnávají jen s pevnými čísly nebo se sdíleným souborem.

Přiřazení všech 198 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Dvě registrace typu tear-off (`tearDown(IobCalculator.resetNaNenactene)` a `setUp(SkryteRadyKorekce.reset)`) a konstanty modulů nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají.

Četba neobsahovala běh Flutter ani pytest testů, import aplikace do nástroje, databázi, HTTP klienta, fixture `conftest.py`, modul `test_bolus_golden.py`, sdílený soubor `iob_parametry_shoda_2026_10_02.json`, migraci 0101, artefakty modelu C ani zařízení. Produkční implementace a hodnoty importovaných konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
