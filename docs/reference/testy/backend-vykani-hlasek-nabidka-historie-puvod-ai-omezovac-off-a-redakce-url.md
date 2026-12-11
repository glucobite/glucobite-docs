# Testy backendu: vykání hlášek, důvod nenabídnutí historie, původ AI v katalogu, dohled potravin, odhlášení, omezovač OFF, úklid koše a redakce tajemství v URL

**Vlastník oblasti:** vývoj / serverové testy deseti bodů z října 2026: vykání hlášek serveru, čekací stránky reportu a zbylých textů, vysvětlení nenabídnuté dávky z historie, původ „AI“ v katalogu jídel, dohled nenalezených potravin, odhlášení s prošlým tokenem, omezovač skenů Open Food Facts, informační řádek úklidu koše a redakce tajemství v URL.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_url_secret_redaction_aud8_020.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností. Nové testy veřejného souboru mají karty „Nový symbol mimo zmrazený inventář“.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_u15_vykani_hlasky_serveru_2026_10_19.py` | `c78e1689d4bb065dda2cb51894eae893eeec0a887162a1a4607f55ec5f5d2e24` | 143 |
| `backend/tests/test_u2_1_duvod_nenabidnuti_2026_10_07.py` | `84de16c8ce4fed615fc583f5d02aa41117703296f0077acccde906594e6b445e` | 294 |
| `backend/tests/test_u2_f1_4_cekaci_stranka_vyka_2026_10_07.py` | `7f763bf05276d9bb6173c7dcd3b6453c0e3e971b40ea22219df67f352f644c60` | 159 |
| `backend/tests/test_u5_1_zdroj_ai_katalog_2026_10_12.py` | `290d7e9899a946a983246c444c6c1fe30150dbc11966e90cb0ad973ba60e79b9` | 445 |
| `backend/tests/test_u6_9_vykani_zbytek_2026_10_13.py` | `cb2075d8ca93fd04093c42e3fe2d0a528a0f5ff7d8eaeb4ccdb7ab3a2460365e` | 97 |
| `backend/tests/test_u7_dohled_potraviny_2026_10_15.py` | `5a7c17e2ffcdec6c95afb908b6314ac0dd27ada5998245fa5a0b88405407b832` | 127 |
| `backend/tests/test_u7_logout_db_2026_10_15.py` | `9aaeac73d344fce4a37e2b247eac246693b8e9b2cbfd22fd42a7649fba1f8925` | 51 |
| `backend/tests/test_u7_omezovac_skenu_2026_10_15.py` | `db2214f476db98c32c92b21f8db919c869f3fdb8a82496e97e3891631866f383` | 312 |
| `backend/tests/test_u7_uklid_kos_neoveren_2026_10_15.py` | `00fd091e00ef32a20379aaeb7822a576d5ad23b9610050ded75306efc3a98df9` | 78 |
| `backend/tests/test_url_secret_redaction_aud8_020.py` | `7622aeadea03454f1c49d31f5a4c13556fc9c1cb40d363681be49cea184e05f9` | 453 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Router kalkulačky](../backend/bolus-router.md) · [Vysvětlení nabídky historie](../backend/historie-nabidky.md) · [Routery katalogu jídel](../backend/katalog-routery.md) · [Nenalezené potraviny](../backend/potraviny-nenalezeno.md) · [Redakce URL v access logu](../backend/redakce-access-url.md)

Deset serverových testových modulů z 7. až 19. října 2026 hlídá různé dílčí opravy: vykání v hláškách serveru (U15, F1-4, U6-9), pole vysvětlující, proč se dávka „Z historie“ nenabízí (U2-1), původ „AI“ u položek katalogu (U5-1), cestu dohledu nenalezených potravin, odhlášení s prošlým tokenem, omezovač Open Food Facts, informační řádek úklidu (U7) a redakci tokenů v logu a odkaz pro reset hesla (AUD8-020, AUD8-014). Výpočet dávky ani IOB tyto testy nemění. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o serveru

Testy nedokládají, že server se v provozu chová správně. Dokládají jen, co by funkce, router nebo zdrojový text vrátily nad atrapami databáze, repozitářů a služeb Open Food Facts; jen modul 7 potřebuje testovací databázi. Řada případů čte místo běhu zdrojový text backendu, mobilu nebo konfigurace nginx. Příklady:

- [Modul 1, případ 6](#symbol-c76f714bca6a6047): při chybě parametrů IOB vrátí router kalkulačky 503 s kódem `iob_parametry_nedostupne` a vykající zprávou.
- [Modul 2, případ 6](#symbol-7938f348f917cbbd): pole `historie_nabidka` se přidá a návrh dávky zůstane jako v golden scénáři (15,9 U).
- [Modul 2, případ 7](#symbol-48ae15d835818dbc): chyba databáze při skládání pole návrh neshodí; pole je `None` a proběhne rollback.
- [Modul 3, případ 1](#symbol-019711f6f47dc7e0): česká čekací stránka generování reportu vyká.
- [Modul 4, případ 12](#symbol-9a29c0280be0acdc): úprava jídla bez `source` štítek `ai` neshodí.
- [Modul 4, případ 10](#symbol-ce9ee6a2ba8357b6): úprava se `source` `manual` změní `ai` na `manual` a zapíše audit.
- [Modul 6, případ 4](#symbol-471949e67bf45bf0): chyba čtení nenalezených potravin dá v dohledu stav `unknown`, ne prázdná data.
- [Modul 7, případ 1](#symbol-d075f08a78a43dac): odhlášení s prošlým přístupovým tokenem zneplatní obnovovací token (jen s databází).
- [Modul 8, případ 5](#symbol-54edeb5fe42cecb1): při plném okně omezovače vrátí sken 503 `off_rate_limited`, ne 404, a nepočítá se mezi nenalezené.
- [Modul 9, případ 1](#symbol-7d85f3e48a45b021): informační řádek úklidu nese `kos_neoveren`.
- [Modul 10, případ 10](#symbol-cbc2318ebbdc13fd): token reportu nezůstane v řádku access logu ani po skutečném formatteru uvicornu.

Případy volají produkční funkce a routery přímo; jejich zdroj se zde nečetl a odkazy vedou na přijaté reference. Docstringy s větami „dnes spadne“ nebo „padá N z N“ popisují stav před opravou; test ho nedokládá.

V souborech je 220 evidovaných identit: 90 terminálních test cases, 111 vlastních pomocných definic (42 definic nejvyšší úrovně včetně fixture a tříd, 51 metod tříd a 18 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 9 vnořených lambd (všechny v helperech, fixture, vnořené funkci nebo metodách tříd; přímo v těle případu žádná) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Mimo zmrazený inventář je jeden současný symbol (testový případ přidaný po zmrazení); má vlastní kotvu a popis, ale není klíčem C1.

## Jednotky a vazba na výpočetní karty

Inzulin je v jednotkách U, sacharidy a porce v gramech, glykémie v mmol/l, čas v sekundách a minutách. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-DAVKA](../../medicina/davka.md) — návrh dávky beze změny po přidání pole vysvětlení nabídky (modul 2).

Ostatní případy kontrolují texty, odpovědi API, původ položek katalogu, omezovač, logování a zdrojový text, ne výpočet; kartu nemají a uvádějí důvod. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_u15_vykani_hlasky_serveru_2026_10_19.py`

**Zdroj:** `backend/tests/test_u15_vykani_hlasky_serveru_2026_10_19.py`

Serverový modul hlídá podle docstringu bod U15 / E1 z 19. 10. 2026: chybové a vysvětlující hlášky serveru, které uživatel vidí, mají vykat. Podle docstringu jde jen o text; podmínky, stavové kódy, kódy chyb, limity ani výpočet dávky se nemění. Seznam `_TYKANI` má 26 tvarů tykání (zájmena a slovesa) a regulární výraz `_TYKANI_RE` je hledá jako celá slova bez ohledu na velikost písmen. Seznam `_SOUBORY` jmenuje 11 zdrojových souborů backendu, které případ 1 prohledá; řetězce z nich vybírá helper [`_literaly`](#symbol-741a45890d28caee). Ostatní případy importují produkční moduly přímo (router kalkulačky, `utils.validation_messages`, `locales.cs`, `services.wearable_source_priority`). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-fc60a19d06d46098"></a>
#### 1. Řetězce jedenácti souborů neobsahují tykání

**ID:** `SYMBOL-fc60a19d06d46098` · **Funkce:** `68–72` · **Dekorátor:** ř. 67 · **Původní název:** `test_hlasky_serveru_vykaji_2026_10_19`

**Příprava:** Parametr `soubor` (11 cest ze seznamu `_SOUBORY`); řetězce souboru vrátí helper [`_literaly`](#symbol-741a45890d28caee).

**Požadovaný assert contract:** Seznam dvojic (řádek, nalezené tvary) pro řetězce, ve kterých `_TYKANI_RE` něco najde, je prázdný.

**Meze:** Platí kód: případ prohledá všechny řetězcové literály souboru kromě docstringů, tedy i popisy OpenAPI, texty logů a klíče, ne jen hlášky pro uživatele, jak naznačuje komentář u `_SOUBORY` (FIND-D3-1840). Hledá jen 26 tvarů ze seznamu; jiné tvary tykání nezachytí. Docstring „DNES SPADNE“ popisuje stav před změnou. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-b727ad9a9163332f"></a>
#### 2. Validační akce vykají a obecná akce má nové znění

**ID:** `SYMBOL-b727ad9a9163332f` · **Funkce:** `75–81` · **Původní název:** `test_validacni_akce_vykaji_2026_10_19`

**Příprava:** Importuje `utils.validation_messages`; prochází hodnoty slovníku `FIELD_ACTIONS` a navíc `GENERIC_ACTION` pod klíčem `GENERIC`.

**Požadovaný assert contract:** Žádný z textů neobsahuje tvar ze `_TYKANI_RE`; `GENERIC_ACTION` se rovná `Zkontrolujte zadanou hodnotu a zkuste to znovu.`.

**Meze:** Znění jednotlivých akcí `FIELD_ACTIONS` test nekontroluje, jen nepřítomnost 26 tvarů. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-2c2a6c1968e7c469"></a>
#### 3. Věta „čtěte spolu“ u SpO2 a shoda s katalogem reportu

**ID:** `SYMBOL-2c2a6c1968e7c469` · **Funkce:** `84–92` · **Původní název:** `test_report_spo2_cte_se_spolu_vykani_a_katalog_sedi_2026_10_19`

**Příprava:** Text `METRIC_AGGREGATION["spo2_avg"]` z `services.wearable_source_priority` a český katalog `locales.cs.REPORT_TEXTS`.

**Požadovaný assert contract:** Text obsahuje `čtěte spolu se spo2_measurements` a hodnota klíče `report.p3b.mean_readings_per_day_read_together` v českém katalogu se mu přesně rovná.

**Meze:** Anglický překlad test nekontroluje; podle docstringu se hledá podle přesné shody s českým textem. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-08054329df373779"></a>
#### 4. Nápovědy porce a sacharidů vykají a nesou limity

**ID:** `SYMBOL-08054329df373779` · **Funkce:** `95–107` · **Původní název:** `test_bolus_hlasky_nove_zneni_a_limity_beze_zmeny_2026_10_19`

**Příprava:** Importuje router kalkulačky; volá [`_portions_hint`](../backend/bolus-router.md#symbol-43f3793e3ba3daab) s hodnotou 500 a [`_carbs_hint`](../backend/bolus-router.md#symbol-73afab7a0b9465f2) s hodnotami 900 a 400.

**Požadovaný assert contract:** Nápověda porce obsahuje `Zkontrolujte u jídla v katalogu`, `vaší běžné porci` a hodnotu `PORTIONS_ABSOLUTE_MAX` ve formátu `g`. Nápověda sacharidů obsahuje `Zkontrolujte u jídla zadanou porci`, `Pokud opravdu jíte tolik, zvyšte limit`, `(900 g)` a `400 g`.

**Meze:** Hodnotu limitu porce test nečte, jen její zápis v textu; podmínky, za kterých router nápovědu použije, se zde neověřují. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-c9c50b3b325683f2"></a>
#### 5. Validátory porce a sacharidů vykají

**ID:** `SYMBOL-c9c50b3b325683f2` · **Funkce:** `110–124` · **Původní název:** `test_bolus_validatory_vykaji_2026_10_19`

**Příprava:** Volá [`SuggestRequest.validate_portions`](../backend/bolus-router.md#symbol-6e61a1222bc66706) s hodnotou 0,0 a [`SuggestRequest.validate_carbs`](../backend/bolus-router.md#symbol-214f66a215881d9a) s hodnotami 0,0 a `nan`.

**Požadovaný assert contract:** Validace porce 0,0 vyvolá výjimku (libovolného typu) s textem `když jste nic nesnědli, dávku nezadávejte`. Validace sacharidů 0,0 vyvolá `ValueError` s textem `doplňte ji u jídla, nebo dávku zadejte ručně` a hodnota `nan` `ValueError` s textem `Zkontrolujte zadanou porci u jídla`.

**Meze:** Jen tyto tři vstupy; u porce test připouští jakýkoli typ výjimky. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-c76f714bca6a6047"></a>
#### 6. Nedostupné parametry IOB: kód 503 a vykající zpráva

**ID:** `SYMBOL-c76f714bca6a6047` · **Funkce:** `127–143` · **Původní název:** `test_bolus_503_iob_vykani_kod_beze_zmeny_2026_10_19`

**Příprava:** Monkeypatch nahradí `efektivni_iob_parametry` v routeru vnořenou funkcí [`test_bolus_503_iob_vykani_kod_beze_zmeny_2026_10_19._spadne`](#symbol-3d509ff0722f7778); [`_iob_parametry_uzivatele`](../backend/bolus-router.md#symbol-7ab3f1e60f2effeb) se spustí přes `asyncio.run` bez databáze a s uživatelem vnořené třídy [`test_bolus_503_iob_vykani_kod_beze_zmeny_2026_10_19._U`](#symbol-fce74fc547496619).

**Požadovaný assert contract:** Vznikne `HTTPException` se stavem 503, `detail["kod"]` je `iob_parametry_nedostupne` a `detail["zprava"]` končí `Zkuste to prosím za chvíli.`.

**Meze:** Simuluje se jen chyba načtení parametrů; výpočet IOB se zde nehodnotí. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u15-vykani-hlasky-serveru-2026-10-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u15_vykani_hlasky_serveru_2026_10_19.py` · **Umístění:** `1–143` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U15 / E1 zbytek (19. 10. 2026), soubory s tykáním před změnou a pojistky stavových kódů a limitů. Importuje `ast`, `asyncio`, `re`, `Path`, `pytest` a `HTTPException`. Konstanty `_BACKEND`, `_P` (písmeno v Unicode), `_TYKANI`, `_TYKANI_RE` a `_SOUBORY` nemají vlastní identitu.

<a id="symbol-741a45890d28caee"></a>
#### `_literaly`

**ID:** `SYMBOL-741a45890d28caee` · **Umístění:** `53–64` · **Role:** pomocná definice

Vstup: cesta k souboru. Text souboru staticky parsuje modulem `ast`, odloží docstringy modulu, funkcí a tříd (první výraz těla, který je konstantou) a vrátí dvojice (řádek, hodnota) pro ostatní řetězcové konstanty. Soubor nespouští ani neimportuje. Podle výskytu jména ve zdroji ho používá 1 ze 6 případů modulu (č. 1).

<a id="symbol-3d509ff0722f7778"></a>
#### `test_bolus_503_iob_vykani_kod_beze_zmeny_2026_10_19._spadne` (vnořená funkce)

**ID:** `SYMBOL-3d509ff0722f7778` · **Umístění:** `131–132` · **Role:** pomocná definice · **Vlastník:** [případ 1.6 `test_bolus_503_iob_vykani_kod_beze_zmeny_2026_10_19`](#symbol-c76f714bca6a6047)

Asynchronní atrapa načtení parametrů IOB: s libovolnými argumenty vyvolá `RuntimeError` se zprávou o chybějící migraci. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 134.

<a id="symbol-fce74fc547496619"></a>
#### `test_bolus_503_iob_vykani_kod_beze_zmeny_2026_10_19._U` (vnořená třída)

**ID:** `SYMBOL-fce74fc547496619` · **Umístění:** `136–137` · **Role:** pomocná definice · **Vlastník:** [případ 1.6 `test_bolus_503_iob_vykani_kod_beze_zmeny_2026_10_19`](#symbol-c76f714bca6a6047)

Atrapa přihlášeného uživatele s atributem třídy `id = 1`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 140.

## Modul 2: `test_u2_1_duvod_nenabidnuti_2026_10_07.py`

**Zdroj:** `backend/tests/test_u2_1_duvod_nenabidnuti_2026_10_07.py`

Serverový modul hlídá podle docstringu bod U2-1 C ze 7. 10. 2026: odpověď `/suggest` má říct, proč se dávka „Z historie“ nenabízí (kolik protokolů jídla čeká na vyhodnocení, nelze posoudit, je neúspěšných, se sdíleným bolusem nebo bez vlastní dávky). Podle docstringu je pole `historie_nabidka` aditivní: ostatní pole odpovědi i návrh dávky mají zůstat stejné, pole se počítá až po návrhu a jen čtením a výpočet dávky ani zmrazené měření ho nečtou. Případy 1–5 volají čisté funkce [`roztrid_protokoly`](../backend/historie-nabidky.md#symbol-341daf362b1a0714), [`sestav_pole`](../backend/historie-nabidky.md#symbol-7fdcc4db44f46796) a [`zapocteno_v_navrhu`](../backend/historie-nabidky.md#symbol-e9d8367ba3a313ad) (případy 1, 3 a 5 nad atrapami protokolů z helperu [`_p`](#symbol-aa5ccf22dc10d93d)); případy 6 a 7 volají router [`suggest`](../backend/bolus-router.md#symbol-01d58fd0d24d7ca3) s falešnou databází; případy 8–10 čtou zdrojový text. Z `tests.test_bolus_golden` importuje [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) a automatickou fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791), která se importem uplatní na případy tohoto modulu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Jediný asynchronní případ (6) nemá značku `asyncio` a spoléhá na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-85bf0fb23a41c3aa"></a>
#### 1. Roztřídění osmi protokolů do škatulek

**ID:** `SYMBOL-85bf0fb23a41c3aa` · **Funkce:** `52–71` · **Původní název:** `test_pocty_podle_stavu_2026_10_07`

**Příprava:** Osm atrap z [`_p`](#symbol-aa5ccf22dc10d93d): dva nevyhodnocené (jeden s úspěchem `None`, jeden `True`), jeden s úspěchem `None`, jeden neúspěšný, jeden se sdíleným bolusem, jeden bez vlastní dávky a dva výchozí.

**Požadovaný assert contract:** [`roztrid_protokoly`](../backend/historie-nabidky.md#symbol-341daf362b1a0714) vrátí přesně `celkem` 8, `ceka_na_vyhodnoceni` 2, `nelze_posoudit` 1, `neuspech` 1, `uspech` 4, `sdileny_bolus` 1, `bez_vlastni_davky` 1 a `pouzitelna` 2.

**Meze:** Jen tato kombinace; podle komentáře se nevyhodnocený protokol s úspěchem `True` počítá jako čekající. Vazba: bez CALC karty (doplňkové pole vysvětlení nabídky historie nemá vlastní výpočetní kartu; [technický popis](../../technika/historie-jidla-a-nabidka.md)).

<a id="symbol-afdab0e58abb4304"></a>
#### 2. Akce bez značky není vlastní dávka ani v návrhu, ani v poli

**ID:** `SYMBOL-afdab0e58abb4304` · **Funkce:** `74–81` · **Původní název:** `test_bez_vlastni_davky_stejne_pravidlo_jako_navrh_2026_10_07`

**Příprava:** Jedna atrapa protokolu (`SimpleNamespace`) s vyhodnoceným úspěchem, bez sdílení a s akcí bolusu bez klíče `linked_to`.

**Požadovaný assert contract:** [`davky_k_jidlu`](../backend/protokoly-jidel.md#symbol-5f532eb242abb2d8) vrátí prázdný seznam a [`roztrid_protokoly`](../backend/historie-nabidky.md#symbol-341daf362b1a0714) ji započte do `bez_vlastni_davky` (hodnota 1).

**Meze:** Podle docstringu jde o stejné pravidlo jako v návrhu; test to dokládá jen pro tento jeden tvar akce. Vazba: bez CALC karty (doplňkové pole vysvětlení nabídky historie nemá vlastní výpočetní kartu; [technický popis](../../technika/historie-jidla-a-nabidka.md)).

<a id="symbol-5a53767de98034a7"></a>
#### 3. Pole při třech použitelných podáních, z nichž návrh vzal dvě

**ID:** `SYMBOL-5a53767de98034a7` · **Funkce:** `84–93` · **Původní název:** `test_sestav_pole_jen_2_z_3_a_jina_skupina_2026_10_07`

**Příprava:** Počty z [`roztrid_protokoly`](../backend/historie-nabidky.md#symbol-341daf362b1a0714) pro tři výchozí atrapy z [`_p`](#symbol-aa5ccf22dc10d93d) a jednu s úspěchem `None`; [`sestav_pole`](../backend/historie-nabidky.md#symbol-7fdcc4db44f46796) s `meal_id` 7, `zapocteno` 2 a `min_podani` 3.

**Požadovaný assert contract:** `pouzitelna` 3, `zapocteno` 2, `jina_skupina_iob` 1, `nabizi_se` je `False`, `min_podani` 3, `meal_id_chybi` je `False` a `nelze_posoudit` 1.

**Meze:** Proč návrh vzal jen dvě podání, test neřeší; `zapocteno` je zadaný vstup. Vazba: bez CALC karty (doplňkové pole vysvětlení nabídky historie nemá vlastní výpočetní kartu; [technický popis](../../technika/historie-jidla-a-nabidka.md)).

<a id="symbol-093413e4b2781573"></a>
#### 4. Pole bez identifikátoru jídla

**ID:** `SYMBOL-093413e4b2781573` · **Funkce:** `96–100` · **Původní název:** `test_sestav_pole_bez_meal_id_2026_10_07`

**Příprava:** [`sestav_pole`](../backend/historie-nabidky.md#symbol-7fdcc4db44f46796) s počty `None`, `meal_id` 0, `zapocteno` 0 a `min_podani` 3.

**Požadovaný assert contract:** `meal_id_chybi` je `True`, `celkem` 0 a `nabizi_se` je `False`.

**Meze:** Ostatní klíče pole test nečte. Vazba: bez CALC karty (doplňkové pole vysvětlení nabídky historie nemá vlastní výpočetní kartu; [technický popis](../../technika/historie-jidla-a-nabidka.md)).

<a id="symbol-7adf36c71a06ca01"></a>
#### 5. Počet započtených podání jen tehdy, když se historie vyhodnocovala

**ID:** `SYMBOL-7adf36c71a06ca01` · **Funkce:** `103–117` · **Původní název:** `test_zapocteno_jen_kdyz_se_historie_vyhodnocovala_2026_10_07`

**Příprava:** Tři slovníky odpovědi návrhu pro [`zapocteno_v_navrhu`](../backend/historie-nabidky.md#symbol-e9d8367ba3a313ad); potom [`sestav_pole`](../backend/historie-nabidky.md#symbol-7fdcc4db44f46796) nad čtyřmi výchozími atrapami z [`_p`](#symbol-aa5ccf22dc10d93d) se `zapocteno` `None`.

**Požadovaný assert contract:** Plná odpověď s `midi_count` 2 a `midi_suggestion` `None` vrátí 2; krátká odpověď s pojistkou `G7_insufficient_data` a `midi_count` 1 vrátí 1; krátká odpověď s pojistkou `G_portion_unresolved` vrátí `None`. Pole pak má `zapocteno`, `jina_skupina_iob` i `nabizi_se` rovné `None`.

**Meze:** Jen tyto tři tvary odpovědi. Vazba: bez CALC karty (doplňkové pole vysvětlení nabídky historie nemá vlastní výpočetní kartu; [technický popis](../../technika/historie-jidla-a-nabidka.md)).

<a id="symbol-7938f348f917cbbd"></a>
#### 6. Router přidá pole a návrh dávky zůstane jako v golden scénáři

**ID:** `SYMBOL-7938f348f917cbbd` · **Funkce:** `174–218` · **Původní název:** `test_router_pridava_pole_a_navrh_beze_zmeny_2026_10_07`

**Příprava:** Monkeypatch: [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6) místo detekce opožděné absorpce, [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) s hodnotou 0,0 místo serverového IOB a vnořená [`test_router_pridava_pole_a_navrh_beze_zmeny_2026_10_07._bez_upozorneni`](#symbol-b9944f5a8221a526) místo upozornění ke korekci. Sedm atrap z [`_p`](#symbol-aa5ccf22dc10d93d) vrátí třída [`_VysledekRadky`](#symbol-3c7b15b320f84c9c) jako poslední výsledek falešné databáze z [`_golden_db`](#symbol-ff8bf418b0690455); volání přes [`_zavolej`](#symbol-fa2137a824de01ea). Druhý běh: [`historie_nabidka`](../backend/historie-nabidky.md#symbol-8f7ecb5b759d7336) nahradí vnořená [`test_router_pridava_pole_a_navrh_beze_zmeny_2026_10_07._boom`](#symbol-db344f1d082c83d9) a databáze je [`_golden_db`](#symbol-ff8bf418b0690455) bez extra výsledku. Srovnání přes [`_bez_casu`](#symbol-65c1f7af191ea0a8).

**Požadovaný assert contract:** První běh: `suggested_dose` 15.9 (U), `primary_source` `icr`, `midi_count` 0, falešná databáze vyčerpaná a `historie_nabidka` přesně rovná slovníku s `min_podani` 3, `meal_id_chybi` `False`, `celkem` 7, `ceka_na_vyhodnoceni` 1, `nelze_posoudit` 1, `neuspech` 1, `uspech` 4, `sdileny_bolus` 1, `bez_vlastni_davky` 1, `pouzitelna` 2, `zapocteno` 0, `jina_skupina_iob` 2 a `nabizi_se` `False`. Poslední dotaz je `SELECT` s `meal_protocols` a `EXISTS` a jeho parametry obsahují 1 a 7. Druhý běh: `historie_nabidka` je `None`, databáze vyčerpaná a JSON obou odpovědí bez `generated_at`, `expires_at` a `historie_nabidka` je shodný.

**Meze:** Shoda s golden scénářem stojí na pořadí výsledků falešné databáze; výpočet dávky se zde nehodnotí, test jen porovná hodnoty. Asynchronní případ bez značky `asyncio` (`asyncio_mode = auto`). Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-48ae15d835818dbc"></a>
#### 7. Chyba databáze při skládání pole neshodí návrh

**ID:** `SYMBOL-48ae15d835818dbc` · **Funkce:** `221–260` · **Původní název:** `test_router_chyba_pole_neshodi_navrh_2026_10_07`

**Příprava:** Monkeypatch: služba návrhu `suggest_dose` nahrazena vnořenou [`test_router_chyba_pole_neshodi_navrh_2026_10_07._fake_suggest`](#symbol-107d73964efcb771) (pevná dávka 4,2 U) a upozornění vnořenou [`test_router_chyba_pole_neshodi_navrh_2026_10_07._fake_upoz`](#symbol-06c796d64c5ee5d8). Databáze je vnořená třída [`test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil`](#symbol-06b8e455f7d4d9d0); router [`suggest`](../backend/bolus-router.md#symbol-01d58fd0d24d7ca3) se spustí přes `asyncio.run` s `meal_id` 5.

**Požadovaný assert contract:** `suggested_dose` je 4.2 (U), `historie_nabidka` je `None` a databáze zaznamenala právě jeden rollback.

**Meze:** Podle komentáře musí být jídlo v katalogu nalezeno, jinak by router (verze 1.41.0 a novější) poslal `meal_id` 0 a pole by databázi nečetlo; test to zajišťuje druhou odpovědí atrapy. Návrh je atrapa, výpočet dávky se nevolá. Vazba: bez CALC karty (doplňkové pole vysvětlení nabídky historie nemá vlastní výpočetní kartu; [technický popis](../../technika/historie-jidla-a-nabidka.md)).

<a id="symbol-2ef7f546649e8d50"></a>
#### 8. Pole se v routeru skládá až po návrhu

**ID:** `SYMBOL-2ef7f546649e8d50` · **Funkce:** `263–268` · **Původní název:** `test_pole_az_po_navrhu_v_routeru_2026_10_07`

**Příprava:** Zdrojový text [`suggest`](../backend/bolus-router.md#symbol-01d58fd0d24d7ca3) přes `inspect.getsource`.

**Požadovaný assert contract:** První výskyt `bolus_calculator_service.suggest_dose(` je před prvním výskytem `historie_nabidky.historie_nabidka(` a text obsahuje `result["historie_nabidka"] = None`.

**Meze:** Kontroluje pořadí textu ve zdroji, ne skutečné pořadí běhu. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-e6f8c5a66f73ab53"></a>
#### 9. Výpočet dávky ani zmrazené měření pole nečtou

**ID:** `SYMBOL-e6f8c5a66f73ab53` · **Funkce:** `281–287` · **Dekorátor:** ř. 273–280 · **Původní název:** `test_vypocet_ani_mereni_pole_necte_2026_10_07`

**Příprava:** Parametr `soubor`: šest souborů služeb a úloh (`services/bolus_calculator_service.py`, `services/meal_protocol_service.py`, `services/meal_protocol_rebuild.py`, `services/historie_rozpad.py`, `tasks/meal_protocol_rebuild_monitor.py`, `tasks/outcome_monitor.py`). Chybějící soubor se přeskočí (`pytest.skip`).

**Požadovaný assert contract:** Text souboru neobsahuje `historie_nabidka` ani `historie_nabidky`.

**Meze:** Textová kontrola jmen; nepřímé čtení jiným jménem nezachytí. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-ac17f48c8440c1be"></a>
#### 10. Modul vysvětlení nabídky jen čte

**ID:** `SYMBOL-ac17f48c8440c1be` · **Funkce:** `290–294` · **Původní název:** `test_modul_jen_cte_2026_10_07`

**Příprava:** Zdrojový text `services/historie_nabidky.py`.

**Požadovaný assert contract:** Text neobsahuje žádný z osmi řetězců `db.add(`, `db.commit(`, `db.flush(`, `update(`, `insert(`, `delete(`, `.success =` a `outcome_evaluated =`.

**Meze:** Textová kontrola osmi vzorů, ne rozbor všech možných zápisů. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u2-1-duvod-nenabidnuti-2026-10-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u2_1_duvod_nenabidnuti_2026_10_07.py` · **Umístění:** `1–294` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U2-1 C (7. 10. 2026), stav před změnou (modul `services.historie_nabidky` ani pole na tehdejším HEAD neexistovaly) a pojistky aditivního pole. Importuje `asyncio`, `copy`, `inspect`, `json`, `Path`, `SimpleNamespace`, `pytest`, router kalkulačky jako `bc_router`, `services.meal_protocol_service` jako `mps`, `SuggestRequest`, `services.bolus_calculator_service` jako `bcs`, `services.historie_nabidky` jako `hn` a sedm jmen z `tests.test_bolus_golden`. Konstanta `BACKEND` nemá vlastní identitu.

<a id="symbol-aa5ccf22dc10d93d"></a>
#### `_p`

**ID:** `SYMBOL-aa5ccf22dc10d93d` · **Umístění:** `43–47` · **Role:** pomocná definice

Jen jmenné vstupy: vyhodnoceno, úspěch, sdílený bolus a vlastní dávka (výchozí `True`, `True`, `False`, `True`). Vrátí atrapu protokolu (`SimpleNamespace`) s jednou akcí bolusu 4,0 U, jejíž `linked_to` je `this_meal` pro vlastní dávku, jinak `other_meal`. Podle výskytu jména ve zdroji ho používají 4 z 10 případů modulu (č. 1, 3, 5, 6).

<a id="symbol-3c7b15b320f84c9c"></a>
#### `_VysledekRadky`

**ID:** `SYMBOL-3c7b15b320f84c9c` · **Umístění:** `122–128` · **Role:** pomocná definice

Podtřída [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) z golden testů; drží řádky a jejich seznam vrací metodou `all`. Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 6).

<a id="symbol-cc0eb0be77b3b51f"></a>
#### `_VysledekRadky.__init__` (metoda)

**ID:** `SYMBOL-cc0eb0be77b3b51f` · **Umístění:** `123–125` · **Role:** pomocná definice · **Vlastník:** [`_VysledekRadky`](#symbol-3c7b15b320f84c9c)

Vstup: řádky. Zavolá konstruktor rodiče bez argumentů a řádky uloží.

<a id="symbol-0637effa4845df2e"></a>
#### `_VysledekRadky.all` (metoda)

**ID:** `SYMBOL-0637effa4845df2e` · **Umístění:** `127–128` · **Role:** pomocná definice · **Vlastník:** [`_VysledekRadky`](#symbol-3c7b15b320f84c9c)

Vrátí kopii uložených řádků jako seznam.

<a id="symbol-ff8bf418b0690455"></a>
#### `_golden_db`

**ID:** `SYMBOL-ff8bf418b0690455` · **Umístění:** `131–151` · **Role:** pomocná definice

Vstup: volitelný extra výsledek. Podle docstringu jde o scénář golden testu pro 300 g čokolády. Sestaví deset výsledků [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) v pořadí dotazů routeru a služby (profil, katalog jídla 300 g a 159 g sacharidů, smíšený inzulin, historie MIDI, řádek profilu z [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), IOB, TDD, G10, historie protokolů, ICR 10), přidá prázdný výsledek pro zápis „Na pero“, případně extra výsledek, a vrátí [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) s tímto seznamem. Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 6).

<a id="symbol-fa2137a824de01ea"></a>
#### `_zavolej`

**ID:** `SYMBOL-fa2137a824de01ea` · **Umístění:** `154–164` · **Role:** pomocná definice

Asynchronní; vstup: databáze. Zavolá router [`suggest`](../backend/bolus-router.md#symbol-01d58fd0d24d7ca3) s požadavkem na `meal_id` 7, 300 g, 159 g sacharidů, glykémii 6,0, IOB 0,0 a čerstvým časem CGM z [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), s prázdnými hlavičkami a uživatelem s `id` 1. Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 6).

<a id="symbol-65c1f7af191ea0a8"></a>
#### `_bez_casu`

**ID:** `SYMBOL-65c1f7af191ea0a8` · **Umístění:** `167–171` · **Role:** pomocná definice

Vstup: odpověď (slovník). Na hluboké kopii odebere `generated_at`, `expires_at` a `historie_nabidka` a vrátí JSON se seřazenými klíči. Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 6).

<a id="symbol-b9944f5a8221a526"></a>
#### `test_router_pridava_pole_a_navrh_beze_zmeny_2026_10_07._bez_upozorneni` (vnořená funkce)

**ID:** `SYMBOL-b9944f5a8221a526` · **Umístění:** `178–179` · **Role:** pomocná definice · **Vlastník:** [případ 2.6 `test_router_pridava_pole_a_navrh_beze_zmeny_2026_10_07`](#symbol-7938f348f917cbbd)

Asynchronní atrapa upozornění ke korekci: s libovolnými argumenty vrátí prázdný seznam. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 182.

<a id="symbol-db344f1d082c83d9"></a>
#### `test_router_pridava_pole_a_navrh_beze_zmeny_2026_10_07._boom` (vnořená funkce)

**ID:** `SYMBOL-db344f1d082c83d9` · **Umístění:** `210–211` · **Role:** pomocná definice · **Vlastník:** [případ 2.6 `test_router_pridava_pole_a_navrh_beze_zmeny_2026_10_07`](#symbol-7938f348f917cbbd)

Asynchronní atrapa skládání pole: s libovolnými argumenty vyvolá `RuntimeError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 213.

<a id="symbol-107d73964efcb771"></a>
#### `test_router_chyba_pole_neshodi_navrh_2026_10_07._fake_suggest` (vnořená funkce)

**ID:** `SYMBOL-107d73964efcb771` · **Umístění:** `222–224` · **Role:** pomocná definice · **Vlastník:** [případ 2.7 `test_router_chyba_pole_neshodi_navrh_2026_10_07`](#symbol-48ae15d835818dbc)

Asynchronní atrapa služby návrhu: s libovolnými jmennými argumenty vrátí slovník s dávkou 4.2 (U), `midi_count` 1, `midi_suggestion` `None` a prázdným seznamem pojistek. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 229.

<a id="symbol-06c796d64c5ee5d8"></a>
#### `test_router_chyba_pole_neshodi_navrh_2026_10_07._fake_upoz` (vnořená funkce)

**ID:** `SYMBOL-06c796d64c5ee5d8` · **Umístění:** `226–227` · **Role:** pomocná definice · **Vlastník:** [případ 2.7 `test_router_chyba_pole_neshodi_navrh_2026_10_07`](#symbol-48ae15d835818dbc)

Asynchronní atrapa upozornění ke korekci: vrátí prázdný seznam. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 230.

<a id="symbol-06b8e455f7d4d9d0"></a>
#### `test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil` (vnořená třída)

**ID:** `SYMBOL-06b8e455f7d4d9d0` · **Umístění:** `232–251` · **Role:** pomocná definice · **Vlastník:** [případ 2.7 `test_router_chyba_pole_neshodi_navrh_2026_10_07`](#symbol-48ae15d835818dbc)

Atrapa databáze s počítadlem dotazů a rollbacků; první dotaz vrátí prázdný profil, druhý nalezené jídlo bez porce a sacharidů, třetí a další vyvolají chybu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 253.

<a id="symbol-19e4e677245ae619"></a>
#### `test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil.__init__` (metoda)

**ID:** `SYMBOL-19e4e677245ae619` · **Umístění:** `233–235` · **Role:** pomocná definice · **Vlastník:** [`test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil`](#symbol-06b8e455f7d4d9d0)

Nastaví počítadlo dotazů `n` a počítadlo `rollbacky` na 0.

<a id="symbol-6bc9c79765e7e19b"></a>
#### `test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil.rollback` (metoda)

**ID:** `SYMBOL-6bc9c79765e7e19b` · **Umístění:** `237–238` · **Role:** pomocná definice · **Vlastník:** [`test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil`](#symbol-06b8e455f7d4d9d0)

Asynchronní; zvýší `rollbacky` o 1.

<a id="symbol-465c99aae1a6045f"></a>
#### `test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil.execute` (metoda)

**ID:** `SYMBOL-465c99aae1a6045f` · **Umístění:** `240–251` · **Role:** pomocná definice · **Vlastník:** [`test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil`](#symbol-06b8e455f7d4d9d0)

Asynchronní; vstup: dotaz. Zvýší `n`; při prvním dotazu vrátí výsledek, jehož `scalar_one_or_none` je první vnořená lambda, při druhém výsledek, jehož `fetchone` je druhá vnořená lambda (obě v tabulce vnořených funkcí), jinak vyvolá `RuntimeError` se zprávou o pádu databáze.

## Modul 3: `test_u2_f1_4_cekaci_stranka_vyka_2026_10_07.py`

**Zdroj:** `backend/tests/test_u2_f1_4_cekaci_stranka_vyka_2026_10_07.py`

Serverový modul hlídá podle docstringu bod F1-4 z U2-F1 (7. 10. 2026, rozhodnutí majitele „c“): čekací stránka „Report se právě generuje“ ([`_report_busy_response`](../backend/report-priprava.md#symbol-a92d6fd1252e061d), HTTP 503) a texty fází jobu (`services.report_jobs.PHASES`) mají vykat stejně jako report. Význam, HTTP kód, `Retry-After`, pole JSON a anglické texty se podle docstringu nemění; předstránka (202), chybové stránky a zpráva `/status` už vykaly a modul je hlídá jen jako pojistku. Podle docstringu čekací stránka není v cache reportu. Regulární výraz `_TYKANI` hledá tvary tykání v textu bez diakritiky; z jiných testových modulů se importují `_fold` a `_txt` z `backend/tests/test_r1_sanity_renderu_2026_10_06.py` (modul bez přijaté reference, zde nečten) a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13). Konstanty `_HTML` a `_JSON` jsou atrapy požadavku s hlavičkou `accept`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-019711f6f47dc7e0"></a>
#### 1. Česká čekací stránka vyká (vlastní i cizí report)

**ID:** `SYMBOL-019711f6f47dc7e0` · **Funkce:** `69–77` · **Dekorátor:** ř. 68 · **Původní název:** `test_f1_4_cekaci_stranka_cz_vyka_2026_10_07`

**Příprava:** Parametr `same_report` (`True` jako `svuj`, `False` jako `cizi`); tělo stránky z [`_busy`](#symbol-8323c87db342505d) pro `cs` a stav z [`_stav`](#symbol-7e727c17fae33501).

**Požadovaný assert contract:** Nálezy z [`_tykani`](#symbol-715b0565892b7a05) jsou prázdné a tělo obsahuje `nemusíte nic dělat`. Pro cizí report obsahuje `váš přijde hned po něm`, pro vlastní `Načítám a počítám vaše data`.

**Meze:** Docstring „Dnes spadne“ popisuje stav před změnou. Hledají se jen tvary z `_TYKANI`. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-9389427ab4c5827e"></a>
#### 2. Česká čekací stránka bez stavu netyká

**ID:** `SYMBOL-9389427ab4c5827e` · **Funkce:** `80–84` · **Původní název:** `test_f1_4_cekaci_stranka_zavod_cz_vyka_2026_10_07`

**Příprava:** Tělo stránky z [`_busy`](#symbol-8323c87db342505d) pro `cs` a stav `None`.

**Požadovaný assert contract:** Nálezy z [`_tykani`](#symbol-715b0565892b7a05) jsou prázdné a tělo obsahuje `Stránka se sama obnoví.`.

**Meze:** Podle docstringu jde o degradovanou hlášku bez stavu a o pojistku. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-a182eecc71f1ae30"></a>
#### 3. Texty fází jobu: čeština vyká, angličtina a klíče beze změny

**ID:** `SYMBOL-a182eecc71f1ae30` · **Funkce:** `87–102` · **Původní název:** `test_f1_4_faze_jobu_cz_vyka_en_beze_zmeny_2026_10_07`

**Příprava:** Šest čtveřic `PHASES` ze `services.report_jobs` (klíč, český text, anglický text, podlaha procent); text bez diakritiky přes `_fold` z modulu sanity renderu; [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13).

**Požadovaný assert contract:** Žádný český text nemá shodu s `_TYKANI`; český text fáze `data` je `Načítám a počítám vaše data`. Anglické texty jsou doslovně `Queued`, `Loading and computing data`, `Building the AGP profile`, `Adding report history`, `Rendering the report` a `Storing and sending` a `_czech_hits` v nich nic nenajde. Dvojice klíč a podlaha jsou `queued` 0, `data` 5, `agp` 70, `history` 80, `render` 85 a `store` 95.

**Meze:** Kontroluje konstanty modulu, ne zobrazení ve stránce. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-c172d13c55a2f5b8"></a>
#### 4. Anglická čekací stránka beze změny a bez češtiny

**ID:** `SYMBOL-c172d13c55a2f5b8` · **Funkce:** `106–115` · **Dekorátor:** ř. 105 · **Původní název:** `test_f1_4_cekaci_stranka_en_beze_zmeny_2026_10_07`

**Příprava:** Parametr `same_report`; tělo stránky z [`_busy`](#symbol-8323c87db342505d) pro `en` a stav z [`_stav`](#symbol-7e727c17fae33501).

**Požadovaný assert contract:** Tělo obsahuje větu `This page refreshes itself. The report is computed only once, extra tabs do not start a second run.`; pro cizí report `Another report is finishing first — yours starts right after.`, pro vlastní `Loading and computing data`. `_czech_hits` nad viditelným textem (`_txt`) nic nenajde.

**Meze:** Podle docstringu pojistka; kontroluje jen uvedené věty. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-01f3cdde6d519826"></a>
#### 5. Čekací stránka: kód 503, hlavičky a JSON

**ID:** `SYMBOL-01f3cdde6d519826` · **Funkce:** `118–127` · **Původní název:** `test_f1_4_chovani_cekaci_stranky_beze_zmeny_2026_10_07`

**Příprava:** [`_report_busy_response`](../backend/report-priprava.md#symbol-a92d6fd1252e061d) pro požadavek HTML a pro požadavek JSON, oba s českým jazykem a stavem z [`_stav`](#symbol-7e727c17fae33501).

**Požadovaný assert contract:** HTML odpověď má stav 503, `Retry-After` `30` a `Cache-Control` `no-store`. JSON odpověď má stav 503, tělo obsahuje bajty `"percent"` a text `Report se právě generuje. Stránka se sama obnoví.`.

**Meze:** Z polí JSON kontroluje jen přítomnost `percent`; ostatní pole a hlavičky JSON odpovědi test nečte. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-c0d6ed2c5b5a9ae0"></a>
#### 6. Texty čekací stránky nejsou ve zdroji skládání reportu

**ID:** `SYMBOL-c0d6ed2c5b5a9ae0` · **Funkce:** `130–135` · **Původní název:** `test_f1_4_cekaci_stranka_neni_v_cache_reportu_2026_10_07`

**Příprava:** Zdrojový text [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) přes `inspect.getsource`.

**Požadovaný assert contract:** Zdroj neobsahuje `přijde hned po něm`, `nemusíte nic dělat` ani `Report se právě generuje`.

**Meze:** Kontroluje jen zdrojový text jedné funkce, ne obsah cache ani verzi cache, o kterých mluví docstring. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-979e6eea808e9e2d"></a>
#### 7. Česká předstránka 202 vyká

**ID:** `SYMBOL-979e6eea808e9e2d` · **Funkce:** `144–147` · **Dekorátor:** ř. 140–143 · **Původní název:** `test_f1_4_predstranka_cz_vyka_2026_10_07`

**Příprava:** Parametr `status`: `None` (`bez-stavu`), vlastní report ve fázi `data` po 4 s (`svuj`) a cizí report (`cizi`); tělo z [`_report_pending_response`](../backend/report-priprava.md#symbol-00a2c94d832874b5) pro `cs`.

**Požadovaný assert contract:** Nálezy z [`_tykani`](#symbol-715b0565892b7a05) jsou prázdné a tělo obsahuje `nemusíte nic dělat`.

**Meze:** Pojistka; jen tři stavy. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-e5df1a8aa029b70d"></a>
#### 8. České chybové stránky vykají

**ID:** `SYMBOL-e5df1a8aa029b70d` · **Funkce:** `151–153` · **Dekorátor:** ř. 150 · **Původní název:** `test_f1_4_chybove_stranky_cz_vykaji_2026_10_07`

**Příprava:** Parametr `kind` (`not_found`, `failed`, `timeout`); tělo z [`_report_error_response`](../backend/report-priprava.md#symbol-07ac27cd7c5aad89) pro `cs` se stavem 404.

**Požadovaný assert contract:** Nálezy z [`_tykani`](#symbol-715b0565892b7a05) jsou prázdné.

**Meze:** Stav 404 je zadaný vstup pro všechny tři druhy; jiné stavové kódy test nezkouší. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-5fa142d48e3d64ab"></a>
#### 9. České věty fází předstránky vykají

**ID:** `SYMBOL-5fa142d48e3d64ab` · **Funkce:** `156–159` · **Původní název:** `test_f1_4_vety_fazi_predstranky_cz_vykaji_2026_10_07`

**Příprava:** Hodnoty `rh._PREPARE_PHASE_TEXT_CS` a text `rh._PREPARE_PHASE_FALLBACK_CS`; text bez diakritiky přes `_fold`.

**Požadovaný assert contract:** Žádný text nemá shodu s `_TYKANI`.

**Meze:** Kontroluje konstanty, ne zobrazení. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u2-f1-4-cekaci-stranka-vyka-2026-10-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u2_f1_4_cekaci_stranka_vyka_2026_10_07.py` · **Umístění:** `1–159` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U2-F1 bod F1-4 (7. 10. 2026), dřívější tykající věty, rozhodnutí o vykání a co zůstává beze změny (texty appky a kalkulačky dál tykají; mobil podle docstringu `phase_cs` nečte). Importuje `inspect`, `re`, `SimpleNamespace`, `pytest`, `routers.report_html` jako `rh`, `services.report_jobs`, `_fold` a `_txt` z modulu sanity renderu a `_czech_hits`. Konstanty `_TYKANI`, `_HTML` a `_JSON` nemají vlastní identitu.

<a id="symbol-7e727c17fae33501"></a>
#### `_stav`

**ID:** `SYMBOL-7e727c17fae33501` · **Umístění:** `45–53` · **Role:** pomocná definice

Vstup: příznak vlastního reportu (výchozí `True`). Vrátí slovník běžícího jobu: 90 dní, start 21:00, 12 s od startu, typicky 45 s, odhad 33 s, 27 %, fáze `data` s českým a anglickým textem z `PHASES[1]`, jeden ve frontě a zadaný příznak. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 1, 4, 5).

<a id="symbol-8323c87db342505d"></a>
#### `_busy`

**ID:** `SYMBOL-8323c87db342505d` · **Umístění:** `56–57` · **Role:** pomocná definice

Vstupy: jazyk a stav. Zavolá [`_report_busy_response`](../backend/report-priprava.md#symbol-a92d6fd1252e061d) s atrapou požadavku HTML a vrátí tělo odpovědi dekódované z UTF-8. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 1, 2, 4).

<a id="symbol-715b0565892b7a05"></a>
#### `_tykani`

**ID:** `SYMBOL-715b0565892b7a05` · **Umístění:** `60–63` · **Role:** pomocná definice

Vstup: HTML. Podle docstringu hledá tykání ve viditelném textu i v surovém HTML (titulek, skript): vrátí seřazené unikátní shody `_TYKANI` v textu `_fold(_txt(…))` a v `_fold` celého HTML. Podle výskytu jména ve zdroji ho používají 4 z 9 případů modulu (č. 1, 2, 7, 8).

## Modul 4: `test_u5_1_zdroj_ai_katalog_2026_10_12.py`

**Zdroj:** `backend/tests/test_u5_1_zdroj_ai_katalog_2026_10_12.py`

Serverový modul hlídá podle docstringu bod U5-1 z 12. 10. 2026: původ „AI“ u položek katalogu jídel. Import s `source=ai` zakládá položky s původem `ai`, bez parametru dál `import`, neznámá hodnota vrací 422 a obálka formátu v1 se nemění. Doplnění duplicity původ nemění. Úprava se `source` `manual` je potvrzení člověkem (`ai` na `manual`); úprava bez `source`, jiný původ a cizí položka štítek nemění. `MealSource` pro `POST /meals` hodnotu `ai` nepřijímá. Sekce A volá router importu [`import_meal_catalog`](../backend/katalog-routery.md#symbol-b598e66146dd20d2) přes `TestClient` s atrapou služby z fixture [`import_klient`](#symbol-c0dd084163e92629); sekce B volá službu [`import_catalog`](../backend/katalog-import.md#symbol-de287c7d39c76154) s atrapami repozitáře, databáze a auditu z fixture [`import_sluzba`](#symbol-c359f2187da72ce5); sekce C volá router [`update_meal`](../backend/katalog-routery.md#symbol-75591f5bbde89144) s instancí [`MealService`](../backend/katalog-sluzby.md#symbol-0583b418e0959a82), které helper [`_sluzba`](#symbol-d0d43fa993e0c0cf) podstrčí atrapy; schémata [`MealUpdate`](../backend/katalog-format.md#symbol-2cebfd3eceb6fc89), [`MealCreate`](../backend/katalog-format.md#symbol-1aaf7723355f1498) a [`MealRead`](../backend/katalog-format.md#symbol-8d5a55c7bbdeb16d) se volají přímo; sekce D čte zdrojový text souborů dávky. Podle docstringu běží testy bez databáze (`--noconftest`) a atrapy repozitářů mají stejnou sémantiku jako skutečné. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Docstring uvádí spuštění s volbou `--noconftest`; při běhu s conftestem by se uplatnila automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-194e48c8b7e7283b"></a>
#### 1. Import se `source=ai` předá službě původ `ai`

**ID:** `SYMBOL-194e48c8b7e7283b` · **Funkce:** `106–110` · **Původní název:** `test_import_source_ai_preda_ai_2026_10_12`

**Příprava:** Fixture [`import_klient`](#symbol-c0dd084163e92629); požadavek přes [`_post_import`](#symbol-6cb4cbe3d0b563d8) s parametrem `source` `ai`.

**Požadovaný assert contract:** Stav 200 a poslední zachycené volání atrapy služby má `source` `ai`.

**Meze:** Služba je atrapa; co se zapíše, ověřuje sekce B. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-e9d14179c7b327b9"></a>
#### 2. Import bez parametru zůstává `import`

**ID:** `SYMBOL-e9d14179c7b327b9` · **Funkce:** `113–117` · **Původní název:** `test_import_bez_source_zustava_import_2026_10_12`

**Příprava:** Fixture [`import_klient`](#symbol-c0dd084163e92629); požadavek přes [`_post_import`](#symbol-6cb4cbe3d0b563d8) bez parametrů.

**Požadovaný assert contract:** Stav 200 a poslední zachycené volání má `source` rovné `import`, nebo ho vůbec nemá (výchozí `import`).

**Meze:** Test připouští i chybějící klíč. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-48d39ea0f08f5d7a"></a>
#### 3. Neznámý původ importu: 422 a nic se neimportuje

**ID:** `SYMBOL-48d39ea0f08f5d7a` · **Funkce:** `120–125` · **Původní název:** `test_import_neznamy_source_422_nic_se_neimportuje_2026_10_12`

**Příprava:** Fixture [`import_klient`](#symbol-c0dd084163e92629); čtyři požadavky přes [`_post_import`](#symbol-6cb4cbe3d0b563d8) se `source` `xyz`, `manual`, `AI` a prázdným řetězcem.

**Požadovaný assert contract:** Každý vrátí 422 a atrapa služby nezachytila žádné volání.

**Meze:** Jen tyto čtyři hodnoty. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-45e5fd0e90395398"></a>
#### 4. Původ nesmí přijít klíčem v obálce

**ID:** `SYMBOL-45e5fd0e90395398` · **Funkce:** `128–134` · **Původní název:** `test_import_obalka_v1_dal_prisna_neznamy_klic_422_2026_10_12`

**Příprava:** Fixture [`import_klient`](#symbol-c0dd084163e92629); dokument z [`_soubor`](#symbol-ec173db8242927c6) s jednou položkou a navíc klíčem `source` `ai`, poslaný přes [`_post_import`](#symbol-6cb4cbe3d0b563d8) s parametrem `source` `ai`.

**Požadovaný assert contract:** Stav 422 a atrapa služby nezachytila žádné volání.

**Meze:** Kontroluje jen neznámý klíč `source` v obálce. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-b4041d2540e2e684"></a>
#### 5. Služba se `source=ai` založí položky s původem `ai`

**ID:** `SYMBOL-b4041d2540e2e684` · **Funkce:** `225–233` · **Původní název:** `test_sluzba_source_ai_zalozi_polozky_ai_2026_10_12`

**Příprava:** Fixture [`import_sluzba`](#symbol-c359f2187da72ce5) bez existujících jídel; databáze [`FakeImportDb`](#symbol-455e4360abb5180f); [`import_catalog`](../backend/katalog-import.md#symbol-de287c7d39c76154) přes [`_run`](#symbol-a4372efe230f439d) pro majitele (konstanta `MAJITEL` 1) a dvě položky z [`_soubor`](#symbol-ec173db8242927c6) se `source` `ai`.

**Požadovaný assert contract:** `summary.created` je 2, oba záznamy založené v atrapě repozitáře mají `source` `ai` a poslední záznam [`FakeAudit`](#symbol-68b9c5b29923ff62) má v `new_value` `source` `ai`.

**Meze:** Atrapy repozitáře a auditu; skutečný zápis do databáze se zde neověřuje. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-84c0c956b0e1390e"></a>
#### 6. Služba bez `source` založí `import`

**ID:** `SYMBOL-84c0c956b0e1390e` · **Funkce:** `236–242` · **Původní název:** `test_sluzba_bez_source_zalozi_import_2026_10_12`

**Příprava:** Fixture [`import_sluzba`](#symbol-c359f2187da72ce5); [`import_catalog`](../backend/katalog-import.md#symbol-de287c7d39c76154) přes [`_run`](#symbol-a4372efe230f439d) s databází [`FakeImportDb`](#symbol-455e4360abb5180f) a jednou položkou z [`_soubor`](#symbol-ec173db8242927c6).

**Požadovaný assert contract:** `summary.created` je 1 a založený záznam má `source` `import`.

**Meze:** Atrapa repozitáře. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-20e08f6f255a26f8"></a>
#### 7. Zkušební běh se `source=ai` nic nezapíše

**ID:** `SYMBOL-20e08f6f255a26f8` · **Funkce:** `245–252` · **Původní název:** `test_sluzba_source_ai_dry_run_nic_nezapise_2026_10_12`

**Příprava:** Fixture [`import_sluzba`](#symbol-c359f2187da72ce5); [`import_catalog`](../backend/katalog-import.md#symbol-de287c7d39c76154) přes [`_run`](#symbol-a4372efe230f439d) s databází [`FakeImportDb`](#symbol-455e4360abb5180f), jednou položkou z [`_soubor`](#symbol-ec173db8242927c6), `dry_run` `True` a `source` `ai`.

**Požadovaný assert contract:** `dry_run` je `True`, `summary.created` 1, atrapa repozitáře nic nezaložila a databáze nemá commit.

**Meze:** Atrapy. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-7522eb8ae64ea6f9"></a>
#### 8. Doplnění duplicity nemění původ

**ID:** `SYMBOL-7522eb8ae64ea6f9` · **Funkce:** `255–266` · **Původní název:** `test_sluzba_source_ai_doplneni_duplicity_puvod_nemeni_2026_10_12`

**Příprava:** Existující jídlo z [`_existujici_jidlo`](#symbol-772720fb37237b5a) s původem `manual`; fixture [`import_sluzba`](#symbol-c359f2187da72ce5) s tímto jídlem; [`import_catalog`](../backend/katalog-import.md#symbol-de287c7d39c76154) přes [`_run`](#symbol-a4372efe230f439d) s databází [`FakeImportDb`](#symbol-455e4360abb5180f), položkou z [`_soubor`](#symbol-ec173db8242927c6), `fill_empty_indexes` `[0]` a `source` `ai`.

**Požadovaný assert contract:** První položka výsledku má stav `filled`, existující jídlo má sacharidy 20 a původ `manual` a žádná úprava v atrapě repozitáře nemá pole `source`.

**Meze:** Podle docstringu doplní jen prázdná pole; test kontroluje jen sacharidy a původ. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-49268079d865529d"></a>
#### 9. Služba odmítne neznámý původ

**ID:** `SYMBOL-49268079d865529d` · **Funkce:** `269–274` · **Původní název:** `test_sluzba_neznamy_source_odmitne_2026_10_12`

**Příprava:** Fixture [`import_sluzba`](#symbol-c359f2187da72ce5); [`import_catalog`](../backend/katalog-import.md#symbol-de287c7d39c76154) přes [`_run`](#symbol-a4372efe230f439d) s databází [`FakeImportDb`](#symbol-455e4360abb5180f), položkou z [`_soubor`](#symbol-ec173db8242927c6) a `source` `xyz`.

**Požadovaný assert contract:** Vyvolá `ValueError`.

**Meze:** Jen hodnota `xyz`. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-ce9ee6a2ba8357b6"></a>
#### 10. Potvrzení člověkem změní `ai` na `manual`

**ID:** `SYMBOL-ce9ee6a2ba8357b6` · **Funkce:** `345–352` · **Původní název:** `test_potvrzeni_ai_na_manual_2026_10_12`

**Příprava:** Jídlo z [`_jidlo`](#symbol-2fc8ab7a2bf8898a) (původ `ai`); služba a databáze z [`_sluzba`](#symbol-d0d43fa993e0c0cf); úprava přes [`_put`](#symbol-c7a30ce3e7419258) pro majitele (konstanta `MAJITEL` 1) se `source` `manual`.

**Požadovaný assert contract:** Jídlo i výstup mají `source` `manual`, databáze má jeden commit a poslední záznam auditu má akci `meal.ai_confirmed`.

**Meze:** Atrapy repozitáře, databáze a auditu. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-fbe6fdb74d866207"></a>
#### 11. Úprava maker s potvrzením změní původ i hodnoty

**ID:** `SYMBOL-fbe6fdb74d866207` · **Funkce:** `355–359` · **Původní název:** `test_uprava_maker_s_potvrzenim_ai_na_manual_2026_10_12`

**Příprava:** Jídlo z [`_jidlo`](#symbol-2fc8ab7a2bf8898a); služba z [`_sluzba`](#symbol-d0d43fa993e0c0cf); úprava přes [`_put`](#symbol-c7a30ce3e7419258) se sacharidy 28, kcal 250 a `source` `manual`.

**Požadovaný assert contract:** Jídlo má původ `manual`, sacharidy 28 a kcal 250.

**Meze:** Audit ani commit test nečte. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-9a29c0280be0acdc"></a>
#### 12. Úprava bez `source` štítek `ai` neshodí

**ID:** `SYMBOL-9a29c0280be0acdc` · **Funkce:** `362–371` · **Původní název:** `test_nesouvisejici_uprava_ai_nezmeni_2026_10_12`

**Příprava:** Jídlo z [`_jidlo`](#symbol-2fc8ab7a2bf8898a); služba a databáze z [`_sluzba`](#symbol-d0d43fa993e0c0cf); úprava přes [`_put`](#symbol-c7a30ce3e7419258) s celým tělem (název, sacharidy 30, kcal 245, bílkoviny 4, tuky 12, vláknina 1, `portion_grams` `None`, oblíbená `True`) bez `source`.

**Požadovaný assert contract:** Jídlo má dál původ `ai` a je oblíbené, databáze má jeden commit a audit je prázdný.

**Meze:** Podle docstringu telefon posílá v PUT celé tělo; test zkouší jedno takové tělo. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-0fb51351a73c72eb"></a>
#### 13. Potvrzení nemění jiný původ než `ai`

**ID:** `SYMBOL-0fb51351a73c72eb` · **Funkce:** `375–380` · **Dekorátor:** ř. 374 · **Původní název:** `test_potvrzeni_jiny_puvod_nemeni_2026_10_12`

**Příprava:** Parametr `puvod` (`import`, `manual`, `barcode`, `food_db`, `None`); jídlo z [`_jidlo`](#symbol-2fc8ab7a2bf8898a) s tímto původem; služba z [`_sluzba`](#symbol-d0d43fa993e0c0cf); úprava přes [`_put`](#symbol-c7a30ce3e7419258) se `source` `manual` a oblíbenou `True`.

**Požadovaný assert contract:** Původ jídla se nezměnil a audit je prázdný.

**Meze:** Pro `manual` je původ stejný už před úpravou. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-b859d418f7690bd8"></a>
#### 14. Potvrzení cizího jídla: 404 a nic

**ID:** `SYMBOL-b859d418f7690bd8` · **Funkce:** `383–390` · **Původní název:** `test_potvrzeni_cizi_jidlo_404_a_nic_2026_10_12`

**Příprava:** Jídlo z [`_jidlo`](#symbol-2fc8ab7a2bf8898a) jiného uživatele (konstanta `CIZI` 2); služba a databáze z [`_sluzba`](#symbol-d0d43fa993e0c0cf); úprava přes [`_put`](#symbol-c7a30ce3e7419258) za majitele se `source` `manual`.

**Požadovaný assert contract:** Vznikne `HTTPException` 404, jídlo má dál původ `ai`, databáze nemá commit a audit je prázdný.

**Meze:** Atrapa repozitáře vrací jen vlastní aktivní jídlo; skutečný dotaz se neověřuje. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-c9bd99615b066b9c"></a>
#### 15. Potvrzení neexistujícího jídla: 404

**ID:** `SYMBOL-c9bd99615b066b9c` · **Funkce:** `393–397` · **Původní název:** `test_potvrzeni_neexistujici_jidlo_404_2026_10_12`

**Příprava:** Služba a databáze z [`_sluzba`](#symbol-d0d43fa993e0c0cf) bez jídel; úprava přes [`_put`](#symbol-c7a30ce3e7419258) jídla 999 se `source` `manual`.

**Požadovaný assert contract:** Vznikne `HTTPException` 404 a databáze nemá commit.

**Meze:** Atrapa repozitáře. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-fe2bc243816e2dfe"></a>
#### 16. Schéma úpravy přijme jen `source` `manual`

**ID:** `SYMBOL-fe2bc243816e2dfe` · **Funkce:** `401–403` · **Dekorátor:** ř. 400 · **Původní název:** `test_meal_update_source_jen_manual_2026_10_12`

**Příprava:** Parametr `spatne` (`ai`, `import`, `xyz`, prázdný řetězec); [`MealUpdate`](../backend/katalog-format.md#symbol-2cebfd3eceb6fc89) se `source` této hodnoty.

**Požadovaný assert contract:** Vznikne `ValidationError`.

**Meze:** Jen tyto čtyři hodnoty. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-e9403bb868df338e"></a>
#### 17. Schéma úpravy bez `source` dává `None`

**ID:** `SYMBOL-e9403bb868df338e` · **Funkce:** `406–409` · **Původní název:** `test_meal_update_bez_source_je_none_2026_10_12`

**Příprava:** [`MealUpdate`](../backend/katalog-format.md#symbol-2cebfd3eceb6fc89) jen s oblíbenou `True` a [`MealUpdate`](../backend/katalog-format.md#symbol-2cebfd3eceb6fc89) se `source` `manual`.

**Požadovaný assert contract:** První má `source` `None`, druhé `manual`.

**Meze:** Podle docstringu staré APK pole nezná; chování routeru při `None` ověřuje případ 12. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-3fd63d73cb26c06a"></a>
#### 18. Vytvoření jídla se `source` `ai` je zakázané

**ID:** `SYMBOL-3fd63d73cb26c06a` · **Funkce:** `412–415` · **Původní název:** `test_post_meals_ai_dal_nepovoleno_2026_10_12`

**Příprava:** [`MealCreate`](../backend/katalog-format.md#symbol-1aaf7723355f1498) s názvem, klíčem a `source` `ai`.

**Požadovaný assert contract:** Vznikne `ValidationError`.

**Meze:** Kontroluje schéma, ne cestu `POST /meals`. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-7fe29a5e01a3f631"></a>
#### 19. Čtecí schéma nese původ `ai`

**ID:** `SYMBOL-7fe29a5e01a3f631` · **Funkce:** `418–423` · **Původní název:** `test_meal_read_nese_ai_pro_pull_2026_10_12`

**Příprava:** Jídlo z [`_jidlo`](#symbol-2fc8ab7a2bf8898a); [`MealRead`](../backend/katalog-format.md#symbol-8d5a55c7bbdeb16d) přes `model_validate` a `model_dump`.

**Požadovaný assert contract:** Výsledný slovník má `source` `ai`.

**Meze:** Podle docstringu se tím původ rozšíří na další zařízení; synchronizaci test neověřuje. Vazba: bez CALC karty (případ kontroluje původ položky katalogu jídel, ne výpočet).

<a id="symbol-6214c081366e2e69"></a>
#### 20. Soubory výpočtu dávky nečtou původ jídla

**ID:** `SYMBOL-6214c081366e2e69` · **Funkce:** `441–445` · **Dekorátor:** ř. 440 · **Původní název:** `test_davka_necte_puvod_jidla_2026_10_12`

**Příprava:** Parametr `soubor`: šest cest ze seznamu `DAVKOVE_SOUBORY` (služba návrhu, protokoly jídel, vysvětlení nabídky, rozpad historie, ISF a router kalkulačky).

**Požadovaný assert contract:** Text souboru neobsahuje žádný z pěti řetězců `Meal.source`, `meal.source`, `SOURCE_AI`, `MEAL_SOURCE_AI` a `MEAL_SOURCE_MANUAL`.

**Meze:** Textová kontrola pěti vzorů; nepřímé čtení jiným jménem nezachytí. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u5-1-zdroj-ai-katalog-2026-10-12"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u5_1_zdroj_ai_katalog_2026_10_12.py` · **Umístění:** `1–445` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U5-1 (12. 10. 2026), návrh `docs/NAVRH-U5-AI-ASISTENT-SIWC-2026-10.md` §4 a rozhodnutí majitele z 11. 10. (nečteno), co dnes padá a co jsou pojistky. Importuje `asyncio`, `json`, `pathlib`, `datetime`, `SimpleNamespace`, `pytest`, `FastAPI`, `HTTPException`, `TestClient`, `ValidationError`, `routers.meals`, `get_db`, `get_current_user`, schémata katalogu a jídla, `meal_catalog_io` a `MealService`. Konstanty `MAJITEL`, `CIZI`, `BACKEND` a `DAVKOVE_SOUBORY` nemají vlastní identitu.

<a id="symbol-a4372efe230f439d"></a>
#### `_run`

**ID:** `SYMBOL-a4372efe230f439d` · **Umístění:** `54–55` · **Role:** pomocná definice

Vstup: korutina. Spustí ji přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 5 z 20 případů modulu (č. 5, 6, 7, 8, 9); dále helper [`_put`](#symbol-c7a30ce3e7419258).

<a id="symbol-ec173db8242927c6"></a>
#### `_soubor`

**ID:** `SYMBOL-ec173db8242927c6` · **Umístění:** `58–63` · **Role:** pomocná definice

Vstupy: názvy položek. Vrátí obálku importu (`FORMAT_ID`, verze 1) s položkou pro jednotlivé názvy: porce 100 g a 20 g sacharidů. Podle výskytu jména ve zdroji ho používá 6 z 20 případů modulu (č. 4, 5, 6, 7, 8, 9); dále helper [`_post_import`](#symbol-6cb4cbe3d0b563d8).

<a id="symbol-c0dd084163e92629"></a>
#### `import_klient`

**ID:** `SYMBOL-c0dd084163e92629` · **Umístění:** `71–94` · **Role:** pomocná definice

Fixture (funkce); vstup `monkeypatch`. Nahradí `meal_catalog_io.import_catalog` vnořenou atrapou [`import_klient.fake_import`](#symbol-cb633455b5e2c9a3), omezovač požadavků routeru vypne lambdou, zaregistruje router jídel pod `/api/v1`, databázi nahradí vnořeným generátorem [`import_klient.fake_db`](#symbol-7012e602b69fc0cc) a přihlášeného uživatele lambdou s `id` majitele. Vrátí `TestClient` a seznam zachycených volání. Jménem nebo přes `usefixtures` ji žádají 4 z 20 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-cb633455b5e2c9a3"></a>
#### `import_klient.fake_import` (vnořená funkce)

**ID:** `SYMBOL-cb633455b5e2c9a3` · **Umístění:** `74–81` · **Role:** pomocná definice · **Vlastník:** [`import_klient`](#symbol-c0dd084163e92629)

Asynchronní atrapa importu: zapíše uživatele, položky a jmenné argumenty do seznamu zachycených volání a vrátí prázdnou odpověď importu s nulovými počty s `dry_run` podle argumentu. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `import_klient`) na ř. 83.

<a id="symbol-7012e602b69fc0cc"></a>
#### `import_klient.fake_db` (vnořená funkce)

**ID:** `SYMBOL-7012e602b69fc0cc` · **Umístění:** `89–90` · **Role:** pomocná definice · **Vlastník:** [`import_klient`](#symbol-c0dd084163e92629)

Asynchronní generátor: vydá prázdný `SimpleNamespace` jako databázi. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `import_klient`) na ř. 92.

<a id="symbol-6cb4cbe3d0b563d8"></a>
#### `_post_import`

**ID:** `SYMBOL-6cb4cbe3d0b563d8` · **Umístění:** `97–103` · **Role:** pomocná definice

Vstupy: klient, volitelné parametry dotazu a dokument. Pošle `POST /api/v1/meals/import` s JSON dokumentem (výchozí obálka z [`_soubor`](#symbol-ec173db8242927c6) s jednou položkou) a hlavičkou `Content-Type` `application/json`; vrátí odpověď. Podle výskytu jména ve zdroji ho používají 4 z 20 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-3ed4831c910e2d48"></a>
#### `FakeImportRepo`

**ID:** `SYMBOL-3ed4831c910e2d48` · **Umístění:** `141–161` · **Role:** pomocná definice

Atrapa repozitáře jídel pro import: drží existující jídla, seznam založených a seznam upravených. Podle výskytu jména ve zdroji ho žádný z 20 případů modulu nevolá přímo; používá ho helper [`import_sluzba`](#symbol-c359f2187da72ce5).

<a id="symbol-c5db5404410cb053"></a>
#### `FakeImportRepo.__init__` (metoda)

**ID:** `SYMBOL-c5db5404410cb053` · **Umístění:** `142–145` · **Role:** pomocná definice · **Vlastník:** [`FakeImportRepo`](#symbol-3ed4831c910e2d48)

Vstup: existující jídla. Uloží je a založí prázdné seznamy `zalozene` a `upravene`.

<a id="symbol-0beb2f29e2680a3e"></a>
#### `FakeImportRepo.list_all_active` (metoda)

**ID:** `SYMBOL-0beb2f29e2680a3e` · **Umístění:** `147–148` · **Role:** pomocná definice · **Vlastník:** [`FakeImportRepo`](#symbol-3ed4831c910e2d48)

Asynchronní; vrátí aktivní existující jídla daného uživatele.

<a id="symbol-35627d7a204afa3f"></a>
#### `FakeImportRepo.list_keys` (metoda)

**ID:** `SYMBOL-35627d7a204afa3f` · **Umístění:** `150–151` · **Role:** pomocná definice · **Vlastník:** [`FakeImportRepo`](#symbol-3ed4831c910e2d48)

Asynchronní; vrátí množinu klíčů existujících jídel daného uživatele.

<a id="symbol-19b704622c0b4bbd"></a>
#### `FakeImportRepo.create` (metoda)

**ID:** `SYMBOL-19b704622c0b4bbd` · **Umístění:** `153–155` · **Role:** pomocná definice · **Vlastník:** [`FakeImportRepo`](#symbol-3ed4831c910e2d48)

Asynchronní; jmenné argumenty připíše do `zalozene` a vrátí objekt s nimi a s `id` 100 plus počet založených.

<a id="symbol-74f5e4a3e72def32"></a>
#### `FakeImportRepo.update` (metoda)

**ID:** `SYMBOL-74f5e4a3e72def32` · **Umístění:** `157–161` · **Role:** pomocná definice · **Vlastník:** [`FakeImportRepo`](#symbol-3ed4831c910e2d48)

Asynchronní; dvojici (jídlo, pole) připíše do `upravene`, pole nastaví na jídle a jídlo vrátí.

<a id="symbol-c038f0fd54be8a7e"></a>
#### `_Nested`

**ID:** `SYMBOL-c038f0fd54be8a7e` · **Umístění:** `164–169` · **Role:** pomocná definice

Atrapa vnořené transakce jako asynchronní správce kontextu. Podle výskytu jména ve zdroji ho žádný z 20 případů modulu nevolá přímo; používá ho helper [`FakeImportDb`](#symbol-455e4360abb5180f).

<a id="symbol-a09c5c4885fdf3df"></a>
#### `_Nested.__aenter__` (metoda)

**ID:** `SYMBOL-a09c5c4885fdf3df` · **Umístění:** `165–166` · **Role:** pomocná definice · **Vlastník:** [`_Nested`](#symbol-c038f0fd54be8a7e)

Asynchronní; vrátí sám sebe.

<a id="symbol-9976876a34998d67"></a>
#### `_Nested.__aexit__` (metoda)

**ID:** `SYMBOL-9976876a34998d67` · **Umístění:** `168–169` · **Role:** pomocná definice · **Vlastník:** [`_Nested`](#symbol-c038f0fd54be8a7e)

Asynchronní; vrátí `False`, výjimku tedy nepotlačí.

<a id="symbol-455e4360abb5180f"></a>
#### `FakeImportDb`

**ID:** `SYMBOL-455e4360abb5180f` · **Umístění:** `172–180` · **Role:** pomocná definice

Atrapa databáze pro import s počítadlem commitů. Podle výskytu jména ve zdroji ho používá 5 z 20 případů modulu (č. 5, 6, 7, 8, 9).

<a id="symbol-97e31884b2ed0291"></a>
#### `FakeImportDb.__init__` (metoda)

**ID:** `SYMBOL-97e31884b2ed0291` · **Umístění:** `173–174` · **Role:** pomocná definice · **Vlastník:** [`FakeImportDb`](#symbol-455e4360abb5180f)

Nastaví `commity` na 0.

<a id="symbol-6c02f21c963c3f09"></a>
#### `FakeImportDb.begin_nested` (metoda)

**ID:** `SYMBOL-6c02f21c963c3f09` · **Umístění:** `176–177` · **Role:** pomocná definice · **Vlastník:** [`FakeImportDb`](#symbol-455e4360abb5180f)

Vrátí novou instanci [`_Nested`](#symbol-c038f0fd54be8a7e).

<a id="symbol-829ddf4cecf21bd7"></a>
#### `FakeImportDb.commit` (metoda)

**ID:** `SYMBOL-829ddf4cecf21bd7` · **Umístění:** `179–180` · **Role:** pomocná definice · **Vlastník:** [`FakeImportDb`](#symbol-455e4360abb5180f)

Asynchronní; zvýší `commity` o 1.

<a id="symbol-68b9c5b29923ff62"></a>
#### `FakeAudit`

**ID:** `SYMBOL-68b9c5b29923ff62` · **Umístění:** `183–190` · **Role:** pomocná definice

Atrapa služby auditu; záznamy drží v atributu třídy `zaznamy`. Podle výskytu jména ve zdroji ho používá 1 z 20 případů modulu (č. 5); dále helper [`import_sluzba`](#symbol-c359f2187da72ce5).

<a id="symbol-381c4d11716dc00a"></a>
#### `FakeAudit.__init__` (metoda)

**ID:** `SYMBOL-381c4d11716dc00a` · **Umístění:** `186–187` · **Role:** pomocná definice · **Vlastník:** [`FakeAudit`](#symbol-68b9c5b29923ff62)

Vstup: databáze; nic neukládá.

<a id="symbol-210baa5c6d49ecb7"></a>
#### `FakeAudit.log` (metoda)

**ID:** `SYMBOL-210baa5c6d49ecb7` · **Umístění:** `189–190` · **Role:** pomocná definice · **Vlastník:** [`FakeAudit`](#symbol-68b9c5b29923ff62)

Asynchronní; jmenné argumenty připíše do seznamu třídy `FakeAudit.zaznamy`.

<a id="symbol-772720fb37237b5a"></a>
#### `_existujici_jidlo`

**ID:** `SYMBOL-772720fb37237b5a` · **Umístění:** `193–202` · **Role:** pomocná definice

Vstupy: název (výchozí `Snickers`), původ (výchozí `import`) a další pole. Vrátí aktivní jídlo majitele s `id` 7, klíčem `snickers`, porcí 100 g, prázdnými makry a zadaným původem; další pole nastaví. Podle výskytu jména ve zdroji ho používá 1 z 20 případů modulu (č. 8).

<a id="symbol-c359f2187da72ce5"></a>
#### `import_sluzba`

**ID:** `SYMBOL-c359f2187da72ce5` · **Umístění:** `206–222` · **Role:** pomocná definice

Fixture (funkce); vstup `monkeypatch`. Vrátí vnořenou funkci [`import_sluzba.nastav`](#symbol-6492d07ffdd106bd), kterou si případ zavolá s existujícími jídly. Jménem nebo přes `usefixtures` ji žádá 5 z 20 případů modulu (č. 5, 6, 7, 8, 9).

<a id="symbol-6492d07ffdd106bd"></a>
#### `import_sluzba.nastav` (vnořená funkce)

**ID:** `SYMBOL-6492d07ffdd106bd` · **Umístění:** `209–220` · **Role:** pomocná definice · **Vlastník:** [`import_sluzba`](#symbol-c359f2187da72ce5)

Vstup: existující jídla (výchozí žádná). Založí [`FakeImportRepo`](#symbol-3ed4831c910e2d48), `MealRepository` v `meal_catalog_io` nahradí lambdou vracející tento repozitář, strop sacharidů vnořenou [`import_sluzba.nastav.strop`](#symbol-5b6e09bacf8f3c39), vyprázdní záznamy [`FakeAudit`](#symbol-68b9c5b29923ff62) a `AuditService` nahradí touto třídou; vrátí repozitář. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `import_sluzba`) na ř. 222.

<a id="symbol-5b6e09bacf8f3c39"></a>
#### `import_sluzba.nastav.strop` (vnořená funkce)

**ID:** `SYMBOL-5b6e09bacf8f3c39` · **Umístění:** `214–215` · **Role:** pomocná definice · **Vlastník:** [`import_sluzba.nastav`](#symbol-6492d07ffdd106bd)

Asynchronní atrapa stropu sacharidů: vrátí 500,0. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `import_sluzba.nastav`) na ř. 217.

<a id="symbol-de4a79445ab734ba"></a>
#### `FakeMealRepo`

**ID:** `SYMBOL-de4a79445ab734ba` · **Umístění:** `281–296` · **Role:** pomocná definice

Atrapa repozitáře jídel pro úpravu: podle docstringu modulu `get_by_id` vrací vlastní a aktivní jídlo, `get_by_id_any_state` vlastní v jakémkoli stavu. Podle výskytu jména ve zdroji ho žádný z 20 případů modulu nevolá přímo; používá ho helper [`_sluzba`](#symbol-d0d43fa993e0c0cf).

<a id="symbol-ac22a91644295c22"></a>
#### `FakeMealRepo.__init__` (metoda)

**ID:** `SYMBOL-ac22a91644295c22` · **Umístění:** `282–283` · **Role:** pomocná definice · **Vlastník:** [`FakeMealRepo`](#symbol-de4a79445ab734ba)

Vstup: jídla. Uloží je do slovníku podle `id`.

<a id="symbol-2c875cb226245dcd"></a>
#### `FakeMealRepo.get_by_id` (metoda)

**ID:** `SYMBOL-2c875cb226245dcd` · **Umístění:** `285–287` · **Role:** pomocná definice · **Vlastník:** [`FakeMealRepo`](#symbol-de4a79445ab734ba)

Asynchronní; vrátí jídlo, jen když patří uživateli a je aktivní, jinak `None`.

<a id="symbol-6ba1b61f1966f412"></a>
#### `FakeMealRepo.get_by_id_any_state` (metoda)

**ID:** `SYMBOL-6ba1b61f1966f412` · **Umístění:** `289–291` · **Role:** pomocná definice · **Vlastník:** [`FakeMealRepo`](#symbol-de4a79445ab734ba)

Asynchronní; vrátí jídlo, jen když patří uživateli, jinak `None`.

<a id="symbol-7f9162f95dce8dba"></a>
#### `FakeMealRepo.update` (metoda)

**ID:** `SYMBOL-7f9162f95dce8dba` · **Umístění:** `293–296` · **Role:** pomocná definice · **Vlastník:** [`FakeMealRepo`](#symbol-de4a79445ab734ba)

Asynchronní; pole nastaví na jídle a jídlo vrátí.

<a id="symbol-aec6cf8314c76e50"></a>
#### `FakeUpdateDb`

**ID:** `SYMBOL-aec6cf8314c76e50` · **Umístění:** `299–307` · **Role:** pomocná definice

Atrapa databáze pro úpravu s počítadlem commitů. Podle výskytu jména ve zdroji ho žádný z 20 případů modulu nevolá přímo; používá ho helper [`_sluzba`](#symbol-d0d43fa993e0c0cf).

<a id="symbol-e11466558a93467d"></a>
#### `FakeUpdateDb.__init__` (metoda)

**ID:** `SYMBOL-e11466558a93467d` · **Umístění:** `300–301` · **Role:** pomocná definice · **Vlastník:** [`FakeUpdateDb`](#symbol-aec6cf8314c76e50)

Nastaví `commity` na 0.

<a id="symbol-5548c1448c56f041"></a>
#### `FakeUpdateDb.commit` (metoda)

**ID:** `SYMBOL-5548c1448c56f041` · **Umístění:** `303–304` · **Role:** pomocná definice · **Vlastník:** [`FakeUpdateDb`](#symbol-aec6cf8314c76e50)

Asynchronní; zvýší `commity` o 1.

<a id="symbol-a22edab9d7e08c74"></a>
#### `FakeUpdateDb.execute` (metoda)

**ID:** `SYMBOL-a22edab9d7e08c74` · **Umístění:** `306–307` · **Role:** pomocná definice · **Vlastník:** [`FakeUpdateDb`](#symbol-aec6cf8314c76e50)

Asynchronní; podle komentáře pro strop sacharidů s neexistujícím profilem vrátí výsledek, jehož `scalar_one_or_none` je lambda vracející `None`.

<a id="symbol-8cc856e999dae58f"></a>
#### `FakeServiceAudit`

**ID:** `SYMBOL-8cc856e999dae58f` · **Umístění:** `310–315` · **Role:** pomocná definice

Atrapa auditu služby se seznamem záznamů instance. Podle výskytu jména ve zdroji ho žádný z 20 případů modulu nevolá přímo; používá ho helper [`_sluzba`](#symbol-d0d43fa993e0c0cf).

<a id="symbol-6b4c445592abef22"></a>
#### `FakeServiceAudit.__init__` (metoda)

**ID:** `SYMBOL-6b4c445592abef22` · **Umístění:** `311–312` · **Role:** pomocná definice · **Vlastník:** [`FakeServiceAudit`](#symbol-8cc856e999dae58f)

Založí prázdný seznam `zaznamy`.

<a id="symbol-d1956e55ddb88aea"></a>
#### `FakeServiceAudit.log` (metoda)

**ID:** `SYMBOL-d1956e55ddb88aea` · **Umístění:** `314–315` · **Role:** pomocná definice · **Vlastník:** [`FakeServiceAudit`](#symbol-8cc856e999dae58f)

Asynchronní; jmenné argumenty připíše do `zaznamy`.

<a id="symbol-2fc8ab7a2bf8898a"></a>
#### `_jidlo`

**ID:** `SYMBOL-2fc8ab7a2bf8898a` · **Umístění:** `318–328` · **Role:** pomocná definice

Vstupy: `id` (výchozí 1) a jmenné vlastník (výchozí majitel), původ (výchozí `ai`) a aktivita (výchozí `True`). Vrátí jídlo `Snickers` s porcí 50 g, sacharidy 30, kcal 245, bílkovinami 4, tuky 12, vlákninou 1, neoblíbené a s časy 12. 10. 2026 v UTC. Podle výskytu jména ve zdroji ho používá 6 z 20 případů modulu (č. 10, 11, 12, 13, 14, 19).

<a id="symbol-d0d43fa993e0c0cf"></a>
#### `_sluzba`

**ID:** `SYMBOL-d0d43fa993e0c0cf` · **Umístění:** `331–336` · **Role:** pomocná definice

Vstupy: jídla. Založí [`FakeUpdateDb`](#symbol-aec6cf8314c76e50), instanci [`MealService`](../backend/katalog-sluzby.md#symbol-0583b418e0959a82) nad ní a do ní dosadí [`FakeMealRepo`](#symbol-de4a79445ab734ba) s jídly a [`FakeServiceAudit`](#symbol-8cc856e999dae58f); vrátí službu a databázi. Podle výskytu jména ve zdroji ho používá 6 z 20 případů modulu (č. 10, 11, 12, 13, 14, 15).

<a id="symbol-c7a30ce3e7419258"></a>
#### `_put`

**ID:** `SYMBOL-c7a30ce3e7419258` · **Umístění:** `339–342` · **Role:** pomocná definice

Vstupy: služba, `meal_id`, uživatel a tělo úpravy. Přes [`_run`](#symbol-a4372efe230f439d) zavolá router [`update_meal`](../backend/katalog-routery.md#symbol-75591f5bbde89144) se schématem [`MealUpdate`](../backend/katalog-format.md#symbol-2cebfd3eceb6fc89) z těla, atrapou uživatele a službou; vrátí výsledek. Podle výskytu jména ve zdroji ho používá 6 z 20 případů modulu (č. 10, 11, 12, 13, 14, 15).

## Modul 5: `test_u6_9_vykani_zbytek_2026_10_13.py`

**Zdroj:** `backend/tests/test_u6_9_vykani_zbytek_2026_10_13.py`

Serverový modul hlídá podle docstringu bod U6-9 z 13. 10. 2026: zbylé tykající texty nalezené v U6-6 mají vykat. Jde o tři zprávy katalogu `locales.cs.MESSAGES` (`bolus.portion_unresolved.reason.portion_over_catalog_multiple`, `alert.night_hypo_nudge.v1` a `alert.post_exercise_watch.v1`) a o konstantu `USDA_CARBS_NOTE` ze `services.food_lookup_service`. Podle docstringu se mění jen text; klíče, placeholdery, prahy, plánování upozornění ani výpočet dávky ne. Seznam `_TYKANI` má 25 tvarů a `_TYKANI_RE` je hledá jako celá slova bez ohledu na velikost písmen. Slovník `_PLACEHOLDERY_PRED_U6_9` přiřazuje třem klíčům prázdnou množinu placeholderů. Případ 3 čte i zdrojový text mobilní karty `mobile/lib/presentation/widgets/meal_insight_card.dart`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-f2082db107bd91d3"></a>
#### 1. Čtyři texty bez tykání

**ID:** `SYMBOL-f2082db107bd91d3` · **Funkce:** `61–64` · **Původní název:** `test_zbyle_texty_vykaji_2026_10_13`

**Příprava:** Čtyři texty z [`_texty`](#symbol-9c74cfb06fee1e6c).

**Požadovaný assert contract:** Slovník nálezů `_TYKANI_RE` je prázdný.

**Meze:** Hledá jen 25 tvarů ze seznamu. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-35801f1de35e6f2c"></a>
#### 2. Nové znění tří zpráv a shoda s konstantami upozornění

**ID:** `SYMBOL-35801f1de35e6f2c` · **Funkce:** `67–74` · **Původní název:** `test_nove_zneni_2026_10_13`

**Příprava:** Český katalog `MESSAGES` a konstanty `MSG_NIGHT_HYPO` a `MSG_POST_EXERCISE` ze `services.proactive_alerts_service`.

**Požadovaný assert contract:** Zpráva `bolus.portion_unresolved.reason.portion_over_catalog_multiple` obsahuje `mnohonásobkem vaší běžné porce`, `alert.night_hypo_nudge.v1` obsahuje `zvažte kontrolu glykémie` a `alert.post_exercise_watch.v1` obsahuje `Zvažte kontrolu glykémie`. Obě konstanty služby se rovnají příslušným zprávám katalogu.

**Meze:** Podle komentáře se konstanty služby počítají při importu; plánování upozornění test nevolá. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-a659eb2e7aab6e80"></a>
#### 3. Text USDA je stejný jako v mobilní kartě

**ID:** `SYMBOL-a659eb2e7aab6e80` · **Funkce:** `77–81` · **Původní název:** `test_usda_text_stejny_jako_v_mobilu_2026_10_13`

**Příprava:** Zdrojový text `meal_insight_card.dart` a regulární výraz pro `const String kUsdaVlakninaText = …;` v jednoduchých uvozovkách.

**Požadovaný assert contract:** Výraz se najde a jeho řetězec se přesně rovná `USDA_CARBS_NOTE`.

**Meze:** Čte mobilní zdroj jako text; zobrazení v aplikaci neověřuje. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-6b5f834079f72276"></a>
#### 4. Placeholdery tří zpráv se nezměnily

**ID:** `SYMBOL-6b5f834079f72276` · **Funkce:** `85–87` · **Dekorátor:** ř. 84 · **Původní název:** `test_placeholdery_beze_zmeny_2026_10_13`

**Příprava:** Parametr `klic` (seřazené tři klíče `_PLACEHOLDERY_PRED_U6_9`); placeholdery z [`_placeholdery`](#symbol-aec4b4ba54b5ff80) pro český a anglický katalog.

**Požadovaný assert contract:** V obou jazycích se množina placeholderů rovná očekávané, tedy prázdné množině.

**Meze:** Text `USDA_CARBS_NOTE` tento případ nekontroluje. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

<a id="symbol-dc2dc019f83ed834"></a>
#### 5. Obsah textů zůstal

**ID:** `SYMBOL-dc2dc019f83ed834` · **Funkce:** `90–97` · **Původní název:** `test_fakta_v_textech_beze_zmeny_2026_10_13`

**Příprava:** Český katalog `MESSAGES` a `USDA_CARBS_NOTE`.

**Požadovaný assert contract:** Zpráva `bolus.portion_unresolved.reason.portion_over_catalog_multiple` obsahuje `(přes 20×)`; noční zpráva obsahuje `malou svačinu` a `ne lékařská rada`; zpráva po cvičení obsahuje `po cvičení`; `USDA_CARBS_NOTE` začíná `Sacharidy včetně vlákniny (USDA)`.

**Meze:** Docstring jmenuje i orientační signál; test hledá jen uvedené části. Vazba: bez CALC karty (případ kontroluje text hlášky nebo oslovení, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u6-9-vykani-zbytek-2026-10-13"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u6_9_vykani_zbytek_2026_10_13.py` · **Umístění:** `1–97` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U6-9 (13. 10. 2026), tři změněné texty a co dnes padá. Importuje `re`, `string`, `Path`, `pytest`, katalogy `locales.cs` a `locales.en`, `services.food_lookup_service` jako `fls` a `services.proactive_alerts_service` jako `pas`. Konstanty `_KOREN`, `_KARTA`, `_P`, `_TYKANI`, `_TYKANI_RE` a `_PLACEHOLDERY_PRED_U6_9` nemají vlastní identitu.

<a id="symbol-aec4b4ba54b5ff80"></a>
#### `_placeholdery`

**ID:** `SYMBOL-aec4b4ba54b5ff80` · **Umístění:** `50–52` · **Role:** pomocná definice

Vstup: text. Rozloží ho přes `string.Formatter().parse` a vrátí množinu jmen polí, která nejsou `None`. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 4).

<a id="symbol-9c74cfb06fee1e6c"></a>
#### `_texty`

**ID:** `SYMBOL-9c74cfb06fee1e6c` · **Umístění:** `55–58` · **Role:** pomocná definice

Vrátí slovník tří českých zpráv podle klíčů `_PLACEHOLDERY_PRED_U6_9` a navíc `USDA_CARBS_NOTE`. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 1).

## Modul 6: `test_u7_dohled_potraviny_2026_10_15.py`

**Zdroj:** `backend/tests/test_u7_dohled_potraviny_2026_10_15.py`

Serverový modul hlídá podle docstringu bod U7-7 z 15. 10. 2026: cestu dohledu `GET /api/internal/admin-dashboard/v1/foods/not-found` ([`foods_not_found`](../dohled/router-a-obalka.md#symbol-f008c79f204c4a40)). Má stejnou bránu jako ostatní cesty dohledu (servisní klíč a `is_admin`, ne `STATUS_API_KEY`), uvnitř jen agregát [`nenalezeno_prehled`](../backend/potraviny-nenalezeno.md#symbol-a584c81a84352f50) bez uživatelů, obálku dohledu a `Cache-Control: no-store`; prázdná data jsou `ok`, chyba čtení `unknown` s `data` `None`. Před importem aplikace nastaví modul přes `os.environ.setdefault` testovací proměnné prostředí (adresa databáze, klíč JWT, účet správce, prostředí `test`); hodnoty stránka neopisuje. Konstanty `URL`, `KLIC` (testovací servisní klíč, neopisuje se) a `EAN_A` (syntetický EAN). Případy posílají požadavky přes `httpx.AsyncClient` s `ASGITransport` na aplikaci z helperu [`_app`](#symbol-3cc048b91050da1e) (router dohledu a falešný přihlášený uživatel); automatická fixture [`_cisty_stav`](#symbol-37950be67a1208f5) přesměruje měření nenalezených do dočasného souboru. Podle docstringu průchod skutečným přihlášením hlídá jiný modul s databází. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Docstring uvádí spuštění s volbou `--noconftest`; při běhu s conftestem by se uplatnila automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Pět asynchronních případů nemá značku `asyncio` a spoléhá na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-f883e35784ce5aef"></a>
#### 1. Brána: servisní klíč a správce, ne klíč statusu

**ID:** `SYMBOL-f883e35784ce5aef` · **Funkce:** `69–77` · **Původní název:** `test_brana_klic_admin_ne_status_api_key_2026_10_15`

**Příprava:** Aplikace z [`_app`](#symbol-3cc048b91050da1e) se správcem, klient z [`_klient`](#symbol-6359fd985f3c2b81): požadavek bez hlavičky, s `X-API-Key` rovnou testovacímu klíči statusu a se špatným servisním klíčem. Pak aplikace bez práv správce a požadavek s hlavičkou `X-Dashboard-Service-Key` se správným testovacím klíčem.

**Požadovaný assert contract:** Tři požadavky na aplikaci se správcem vrátí 401, požadavek na aplikaci bez práv správce vrátí 403.

**Meze:** Přihlášení je atrapa závislosti; skutečné ověření uživatele se neověřuje. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-d9850110c15dc84d"></a>
#### 2. Správce dostane obálku s nejčastějšími položkami

**ID:** `SYMBOL-d9850110c15dc84d` · **Funkce:** `80–100` · **Původní název:** `test_admin_dostane_obalku_s_top_2026_10_15`

**Příprava:** Dva záznamy skenu stejného EAN přes [`zaznamenej_sken`](../backend/potraviny-nenalezeno.md#symbol-1b1f8315bcc7bc66) (`nenalezeno` a `off_neodpovedel`) a jedno hledání `Knedlík Houskový` přes [`zaznamenej_hledani`](../backend/potraviny-nenalezeno.md#symbol-be417107a3be3c9a) s argumenty 0 a `odpovedel`; požadavek s `top` 20 a hlavičkou `X-Dashboard-Service-Key` se správným testovacím klíčem přes [`_klient`](#symbol-6359fd985f3c2b81) na aplikaci z [`_app`](#symbol-3cc048b91050da1e) se správcem.

**Požadovaný assert contract:** Stav 200, `cache-control` `no-store`, `schema_version` `admin-dashboard-api-v1`, `state` `ok`, `freshness` `fresh`. První sken má zadaný EAN, `pocet` 2 a `off_neodpovedel` 1; první hledání má dotaz převedený na malá písmena. Klíče položek skenu i hledání jsou podmnožinou sedmi povolených (`ean`, `dotaz`, `pocet`, `off_neodpovedel`, `pocet_off_odpovedel`, `prvni`, `posledni`) a text odpovědi nemá znak `@`.

**Meze:** Nepřítomnost identifikátoru osoby se kontroluje jen sadou klíčů a znakem `@`. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-4a763d5f0b5f7d56"></a>
#### 3. Prázdná data jsou `ok` bez poplachu

**ID:** `SYMBOL-4a763d5f0b5f7d56` · **Funkce:** `103–108` · **Původní název:** `test_prazdna_data_jsou_ok_bez_poplachu_2026_10_15`

**Příprava:** Bez záznamů; požadavek s hlavičkou `X-Dashboard-Service-Key` se správným testovacím klíčem přes [`_klient`](#symbol-6359fd985f3c2b81) na aplikaci z [`_app`](#symbol-3cc048b91050da1e) se správcem.

**Požadovaný assert contract:** `state` je `ok` a seznamy `sken` i `hledani` jsou prázdné.

**Meze:** Stavový kód test nečte. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-471949e67bf45bf0"></a>
#### 4. Chyba čtení je `unknown`, ne prázdno

**ID:** `SYMBOL-471949e67bf45bf0` · **Funkce:** `111–120` · **Původní název:** `test_chyba_cteni_je_unknown_ne_prazdno_2026_10_15`

**Příprava:** Monkeypatch nahradí [`nenalezeno_prehled`](../backend/potraviny-nenalezeno.md#symbol-a584c81a84352f50) vnořenou [`test_chyba_cteni_je_unknown_ne_prazdno_2026_10_15._spadne`](#symbol-d478caef9cb71d1b); požadavek s hlavičkou `X-Dashboard-Service-Key` se správným testovacím klíčem přes [`_klient`](#symbol-6359fd985f3c2b81) na aplikaci z [`_app`](#symbol-3cc048b91050da1e).

**Požadovaný assert contract:** Stav 200, `state` `unknown` a `data` `None`.

**Meze:** Simuluje se jen výjimka při čtení. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-64b071784474c5fb"></a>
#### 5. Parametr `top` má meze

**ID:** `SYMBOL-64b071784474c5fb` · **Funkce:** `123–127` · **Původní název:** `test_top_ma_meze_2026_10_15`

**Příprava:** Požadavky s `top` 0 a 101 a hlavičkou `X-Dashboard-Service-Key` se správným testovacím klíčem přes [`_klient`](#symbol-6359fd985f3c2b81) na aplikaci z [`_app`](#symbol-3cc048b91050da1e).

**Požadovaný assert contract:** Oba vrátí 422.

**Meze:** Jen hodnoty těsně mimo meze; přípustné krajní hodnoty test nezkouší. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u7-dohled-potraviny-2026-10-15"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u7_dohled_potraviny_2026_10_15.py` · **Umístění:** `1–127` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U7-7 (15. 10. 2026), chování cesty, stav před změnou („padá 5 z 5“) a příkaz ke spuštění s `--noconftest`. Importuje `os`, `SimpleNamespace`, `httpx`, `pytest`, `config.settings` a `services.food_lookup_service` jako `fls`; před importy nastaví testovací proměnné prostředí. Konstanty `URL`, `KLIC` a `EAN_A` nemají vlastní identitu.

<a id="symbol-37950be67a1208f5"></a>
#### `_cisty_stav`

**ID:** `SYMBOL-37950be67a1208f5` · **Umístění:** `44–50` · **Role:** pomocná definice

Automatická fixture (`autouse`); vstupy `monkeypatch` a `tmp_path`. Cestu souboru nenalezených nahradí lambdou do dočasného adresáře, měření vynuluje, nastaví testovací servisní klíč dohledu a klíč statusu v `settings`, předá řízení testu a po něm měření znovu vynuluje. Jménem ji nežádá žádný případ.

<a id="symbol-3cc048b91050da1e"></a>
#### `_app`

**ID:** `SYMBOL-3cc048b91050da1e` · **Umístění:** `53–62` · **Role:** pomocná definice

Vstup: příznak správce. Založí `FastAPI`, zaregistruje router `admin_dashboard` a závislost `get_current_user` nahradí lambdou s uživatelem `id` 1 a zadaným `is_admin`. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-6359fd985f3c2b81"></a>
#### `_klient`

**ID:** `SYMBOL-6359fd985f3c2b81` · **Umístění:** `65–66` · **Role:** pomocná definice

Vstup: aplikace. Vrátí `httpx.AsyncClient` s `ASGITransport` a základní adresou `http://t`. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-d478caef9cb71d1b"></a>
#### `test_chyba_cteni_je_unknown_ne_prazdno_2026_10_15._spadne` (vnořená funkce)

**ID:** `SYMBOL-d478caef9cb71d1b` · **Umístění:** `112–113` · **Role:** pomocná definice · **Vlastník:** [případ 6.4 `test_chyba_cteni_je_unknown_ne_prazdno_2026_10_15`](#symbol-471949e67bf45bf0)

Atrapa přehledu nenalezených s parametrem `top` (výchozí 50): vyvolá `RuntimeError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 115.

## Modul 7: `test_u7_logout_db_2026_10_15.py`

**Zdroj:** `backend/tests/test_u7_logout_db_2026_10_15.py`

Serverový modul hlídá podle docstringu bod U7-2 z 15. 10. 2026: odhlášení [`logout`](../backend/odhlaseni.md#symbol-9715d08639789cc2) s prošlým přístupovým tokenem přes skutečnou testovací databázi. Před změnou podle docstringu vracelo odhlášení s prošlým tokenem 401 a následné [`refresh`](../backend/platnost-prihlaseni.md#symbol-31fe1808688b20a7) se stejnou cookie 200; po opravě má odhlášení vrátit 200 a obnovení 401. Logiku bez databáze podle docstringu hlídá jiný modul (`test_u7_logout_prosly_token_2026_10_15.py`, zde nečten). Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Podle docstringu se modul ověří až na serveru (G5), protože lokálně celá sada s databází nejde. Vlastní pomocné definice modul nemá. Oba případy jsou asynchronní a mají značku `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-d075f08a78a43dac"></a>
#### 1. Odhlášení s prošlým tokenem zneplatní obnovovací token

**ID:** `SYMBOL-d075f08a78a43dac` · **Funkce:** `20–45` · **Dekorátor:** ř. 19 · **Původní název:** `test_logout_prosly_access_zneplatni_refresh_v_db_2026_10_15`

**Příprava:** Fixture `client` a `test_user`. Přihlášení přes `POST /api/v1/auth/login` testovacím účtem (e-mail a heslo se neopisují); prošlý přístupový token z `create_access_token` s klíčem a algoritmem z `settings` a platností −5 minut.

**Požadovaný assert contract:** Přihlášení vrátí 200. `POST /api/v1/auth/logout` s prošlým tokenem v hlavičce `Authorization` vrátí 200. Obnovovací token z cookie přihlášení existuje; po jeho ručním vrácení do cookie klienta vrátí `POST /api/v1/auth/refresh` 401.

**Meze:** Podle komentáře se token posílá ručně, protože odpověď odhlášení mohla cookie smazat. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Výsledek závisí na testovací databázi; zde se nespouštělo. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-759c69fecacc9601"></a>
#### 2. Odhlášení bez tokenu vrátí 200

**ID:** `SYMBOL-759c69fecacc9601` · **Funkce:** `49–51` · **Dekorátor:** ř. 48 · **Původní název:** `test_logout_bez_tokenu_je_200_2026_10_15`

**Příprava:** Fixture `client`; `POST /api/v1/auth/logout` bez hlavičky.

**Požadovaný assert contract:** Stav 200.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Obsah odpovědi test nečte. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u7-logout-db-2026-10-15"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u7_logout_db_2026_10_15.py` · **Umístění:** `1–51` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U7-2 (15. 10. 2026), potřeba testovací databáze a fixture z conftestu, stav před opravou a po ní. Importuje `pytest`, `AsyncClient`, `config.settings`, model `User` a `create_access_token`. Pomocné funkce ani konstanty modul nemá.

## Modul 8: `test_u7_omezovac_skenu_2026_10_15.py`

**Zdroj:** `backend/tests/test_u7_omezovac_skenu_2026_10_15.py`

Serverový modul hlídá podle docstringu bod U7-1 z 15. 10. 2026: vlastní omezovač čtení produktu z Open Food Facts (OFF) i pro sken EAN. Podle docstringu OFF povoluje 15 čtení produktu za minutu z jedné IP a celý server je pro OFF jedna IP. Při vyčerpaném limitu má server hned odpovědět 503 s kódem `off_rate_limited`, nikdy 404, a nepočítat sken do statistiky nenalezených. Doplněk U7-1b (komentář před případem 7): když OFF sám neodpoví (429 nebo timeout) a výrobek není v cache, vrátí server 503 s kódem `off_unavailable`. Případ 1 čte jen konstanty služby; případy 2–4 volají službu [`lookup_barcode_detail`](../backend/potraviny-hledani.md#symbol-f79704daaed9429d) s atrapou databáze [`_FakeDB`](#symbol-0d53156bab203001) a falešným OFF z helperu [`_off`](#symbol-e3730c179628bb41); případy 5 a 7 posílají požadavek na cestu skenu [`get_food_by_barcode`](../backend/potraviny-sken.md#symbol-21d6ecb2b5450735) v aplikaci z fixture [`_app`](#symbol-65259c70253d2c9d) s globálním obslužným handlerem [`http_exception_handler`](../backend/zivotni-cyklus.md#symbol-89498097899a41dc); případy 6 a 8 čtou zdrojový text backendu a mobilu. Před importem aplikace nastaví modul přes `os.environ.setdefault` testovací proměnné prostředí (hodnoty se neopisují). Konstanty: cesty `REPO`, `MOBIL_KLIENT`, `MOBIL_SKENER` a `MAIN`, skutečná třída `_PravyKlient` (původní `httpx.AsyncClient`) a syntetické EAN `EAN_A` a `EAN_B`. Automatická fixture [`_cisty_stav`](#symbol-c20a4432795bfc6e) před každým případem vyprázdní okna omezovače a měření nenalezených přesměruje do dočasného souboru. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Docstring uvádí spuštění s volbou `--noconftest`; při běhu s conftestem by se uplatnila automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Pět asynchronních případů nemá značku `asyncio` a spoléhá na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-749a971168b6948b"></a>
#### 1. Vlastní strop skenů je pod limitem OFF

**ID:** `SYMBOL-749a971168b6948b` · **Funkce:** `152–155` · **Původní název:** `test_limit_skenu_je_pod_limitem_off_2026_10_15`

**Příprava:** Konstanty `_OFF_PRODUCT_MAX_PER_MIN` a `OFF_RATE_LIMITED` služby.

**Požadovaný assert contract:** `_OFF_PRODUCT_MAX_PER_MIN` je větší než 0 a menší než 15; `OFF_RATE_LIMITED` je `off_rate_limited`.

**Meze:** Přesnou hodnotu stropu test neurčuje. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-5e0a4fa1f49d3f6c"></a>
#### 2. Plné okno: další sken do OFF nejde a vrátí limit

**ID:** `SYMBOL-5e0a4fa1f49d3f6c` · **Funkce:** `158–169` · **Původní název:** `test_plne_okno_off_nevola_vrati_limit_2026_10_15`

**Příprava:** Monkeypatch nahradí `httpx.AsyncClient` ve službě třídou z [`_off`](#symbol-e3730c179628bb41); `_OFF_PRODUCT_MAX_PER_MIN` skenů `EAN_A` přes [`lookup_barcode_detail`](../backend/potraviny-hledani.md#symbol-f79704daaed9429d) s atrapou [`_FakeDB`](#symbol-0d53156bab203001), pak jeden sken `EAN_B`.

**Požadovaný assert contract:** Každý ze skenů do stropu vrátí stav `nenalezeno` a počet volání OFF se rovná stropu. Další sken vrátí dvojici `(None, "limit")` a počet volání OFF se nezmění.

**Meze:** Zpráva assertu jmenuje 13. sken, test ale počítá se stropem z konstanty. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-3178860751abbdc2"></a>
#### 3. Okno se po minutě uvolní

**ID:** `SYMBOL-3178860751abbdc2` · **Funkce:** `172–178` · **Původní název:** `test_okno_se_po_minute_uvolni_2026_10_15`

**Příprava:** Falešný OFF z [`_off`](#symbol-e3730c179628bb41); okno omezovače naplněné `_OFF_PRODUCT_MAX_PER_MIN` časy o 61 s staršími než teď; sken `EAN_A` s atrapou [`_FakeDB`](#symbol-0d53156bab203001).

**Požadovaný assert contract:** Stav je `nenalezeno` a OFF se zavolal právě jednou.

**Meze:** Jen časy starší než minuta. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-f7e4b2b8440aa9fc"></a>
#### 4. Nález v cache omezovač neřeší

**ID:** `SYMBOL-f7e4b2b8440aa9fc` · **Funkce:** `181–196` · **Původní název:** `test_nalez_v_cache_omezovac_neresi_2026_10_15`

**Příprava:** Čerstvý řádek `PublicFood` pro `EAN_A` (zdroj `off`, sacharidy 55 g na 100 g, načtený teď); plné okno omezovače současnými časy; falešný OFF z [`_off`](#symbol-e3730c179628bb41); sken s atrapou [`_FakeDB`](#symbol-0d53156bab203001), která vrátí tento řádek.

**Požadovaný assert contract:** Stav je `cache`, výsledek má `barcode` rovný `EAN_A` a OFF se nezavolal.

**Meze:** Podle docstringu jde o pojistku; čerstvost řádku posuzuje služba, test ji nemění. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-54edeb5fe42cecb1"></a>
#### 5. Router při plném okně: 503, ne 404, a nepočítá se

**ID:** `SYMBOL-54edeb5fe42cecb1` · **Funkce:** `203–224` · **Původní název:** `test_router_plne_okno_503_ne_404_a_nepocita_se_2026_10_15`

**Příprava:** Fixture [`_app`](#symbol-65259c70253d2c9d); falešný OFF z [`_off`](#symbol-e3730c179628bb41); plné okno omezovače současnými časy; `GET /api/v1/foods/barcode/` s `EAN_A` přes klienta z [`_klient`](#symbol-ab7dd548cda8e78f).

**Požadovaný assert contract:** Stav 503; tělo má `error` `off_rate_limited`, `status_code` 503, `retry_after_s` 60 a zpráva obsahuje `přetížená` a `ručně`. OFF se nezavolal. Přehled [`nenalezeno_prehled`](../backend/potraviny-nenalezeno.md#symbol-a584c81a84352f50) má prázdný seznam `sken` a `celkem.sken` 0.

**Meze:** Kontroluje tvar odpovědi po globálním handleru; text zprávy jen dvěma slovy. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-a27e5ba1cd307c7e"></a>
#### 6. Kontrakt kódu chyby přetížení mezi backendem a mobilem

**ID:** `SYMBOL-a27e5ba1cd307c7e` · **Funkce:** `227–250` · **Původní název:** `test_kontrakt_kod_chyby_backend_i_mobil_2026_10_15`

**Příprava:** Zdrojový text `backend/routers/foods.py`, `backend/main.py`, mobilního klienta `food_api_client.dart` a stránky skeneru `barcode_scanner_page.dart`.

**Požadovaný assert contract:** Router obsahuje `"error"` s hodnotou `OFF_RATE_LIMITED` a `status_code=503`; `main.py` obsahuje `content = {**detail, "status_code": exc.status_code}`. Mobilní klient má konstantu `kKodPretizeniDatabazeVyrobku` rovnou `OFF_RATE_LIMITED` služby a obsahuje `statusCode != 503`, `_jeKodPretizeni(data['error'])` a `kod == kKodPretizeniDatabazeVyrobku`. Skener obsahuje `jePretizeniDatabazeVyrobku(e)` a `l10n.barcodeDatabaseBusy`.

**Meze:** Textová kontrola zdrojů obou stran; chování aplikace v telefonu neověřuje. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-aa770c04fed0d742"></a>
#### 7. OFF sám neodpověděl: 503 `off_unavailable`, ne 404

**ID:** `SYMBOL-aa770c04fed0d742` · **Funkce:** `283–301` · **Dekorátor:** ř. 282 · **Původní název:** `test_router_off_sam_neodpovedel_503_ne_404_2026_10_15`

**Příprava:** Fixture [`_app`](#symbol-65259c70253d2c9d); parametr `timeout` (`False` pro odpověď 429, `True` pro timeout); falešný OFF z [`_off_chyba`](#symbol-b00dac4c5e81aed1); `GET /api/v1/foods/barcode/` s `EAN_A` přes klienta z [`_klient`](#symbol-ab7dd548cda8e78f).

**Požadovaný assert contract:** Stav 503; tělo má `error` rovné `OFF_UNAVAILABLE` služby i `off_unavailable`, `status_code` 503 a zpráva obsahuje `přetížená` a `ručně`. OFF se zavolal právě jednou. Přehled [`nenalezeno_prehled`](../backend/potraviny-nenalezeno.md#symbol-a584c81a84352f50) má `celkem.sken` 1 a první sken má `off_neodpovedel` 1.

**Meze:** Podle docstringu se sken do měření počítá jako dosud; test kontroluje jen tyto dva čítače. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

<a id="symbol-9048725bfd9e2dc5"></a>
#### 8. Kontrakt kódu `off_unavailable` mezi backendem a mobilem

**ID:** `SYMBOL-9048725bfd9e2dc5` · **Funkce:** `304–312` · **Původní název:** `test_kontrakt_off_unavailable_backend_i_mobil_2026_10_15`

**Příprava:** Zdrojový text `backend/routers/foods.py` a mobilního klienta `food_api_client.dart`.

**Požadovaný assert contract:** Router obsahuje `"error"` s hodnotou `OFF_UNAVAILABLE`; mobilní klient má konstantu `kKodNedostupnostiDatabazeVyrobku` rovnou `OFF_UNAVAILABLE` služby a obsahuje `kod == kKodNedostupnostiDatabazeVyrobku`.

**Meze:** Textová kontrola; podle docstringu ji `jePretizeniDatabazeVyrobku` bere jako přetížení, test to v kódu skeneru nečte. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u7-omezovac-skenu-2026-10-15"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u7_omezovac_skenu_2026_10_15.py` · **Umístění:** `1–312` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U7-1 (15. 10. 2026), limit OFF, rozhodnutí majitele, věta mobilu, stav před změnou („padá 6 z 6“ při tehdejších šesti případech) a příkaz ke spuštění s `--noconftest`. Importuje `os`, `re`, `time`, `Path`, `httpx`, `pytest` a `services.food_lookup_service` jako `fls`; před importy nastaví testovací proměnné prostředí. Konstanty nemají vlastní identitu.

<a id="symbol-90feca314e36bb05"></a>
#### `_Vysledek`

**ID:** `SYMBOL-90feca314e36bb05` · **Umístění:** `56–67` · **Role:** pomocná definice

Atrapa výsledku dotazu s jedním uloženým řádkem. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nevolá přímo; používá ho helper [`_FakeDB`](#symbol-0d53156bab203001).

<a id="symbol-03fc67197c0ea1a3"></a>
#### `_Vysledek.__init__` (metoda)

**ID:** `SYMBOL-03fc67197c0ea1a3` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-90feca314e36bb05)

Vstup: řádek (výchozí `None`); uloží ho.

<a id="symbol-dbb5cb3111141ee7"></a>
#### `_Vysledek.scalars` (metoda)

**ID:** `SYMBOL-dbb5cb3111141ee7` · **Umístění:** `60–61` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-90feca314e36bb05)

Vrátí sám sebe.

<a id="symbol-a8d9cf9e1d6695d0"></a>
#### `_Vysledek.all` (metoda)

**ID:** `SYMBOL-a8d9cf9e1d6695d0` · **Umístění:** `63–64` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-90feca314e36bb05)

Vrátí prázdný seznam.

<a id="symbol-6b5a9d0f0bd5fa67"></a>
#### `_Vysledek.scalar` (metoda)

**ID:** `SYMBOL-6b5a9d0f0bd5fa67` · **Umístění:** `66–67` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-90feca314e36bb05)

Vrátí uložený řádek.

<a id="symbol-0d53156bab203001"></a>
#### `_FakeDB`

**ID:** `SYMBOL-0d53156bab203001` · **Umístění:** `70–81` · **Role:** pomocná definice

Atrapa databáze: dotaz vrátí [`_Vysledek`](#symbol-90feca314e36bb05) s řádkem zadaným při založení, přidání a commit nic nedělají. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 2, 3, 4); dále helper [`_app`](#symbol-65259c70253d2c9d).

<a id="symbol-c01f46b0aabab6c9"></a>
#### `_FakeDB.__init__` (metoda)

**ID:** `SYMBOL-c01f46b0aabab6c9` · **Umístění:** `71–72` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-0d53156bab203001)

Vstup: řádek (výchozí `None`); uloží ho.

<a id="symbol-1f827b466a0e6033"></a>
#### `_FakeDB.execute` (metoda)

**ID:** `SYMBOL-1f827b466a0e6033` · **Umístění:** `74–75` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-0d53156bab203001)

Asynchronní; s libovolnými argumenty vrátí nový [`_Vysledek`](#symbol-90feca314e36bb05) s uloženým řádkem.

<a id="symbol-9c99f79f172a9583"></a>
#### `_FakeDB.add` (metoda)

**ID:** `SYMBOL-9c99f79f172a9583` · **Umístění:** `77–78` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-0d53156bab203001)

Vstup: objekt; nic nedělá.

<a id="symbol-204bb4433e970ac3"></a>
#### `_FakeDB.commit` (metoda)

**ID:** `SYMBOL-204bb4433e970ac3` · **Umístění:** `80–81` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-0d53156bab203001)

Asynchronní; nic nedělá.

<a id="symbol-649e2527098f24f4"></a>
#### `_Odp`

**ID:** `SYMBOL-649e2527098f24f4` · **Umístění:** `84–90` · **Role:** pomocná definice

Atrapa odpovědi HTTP se stavovým kódem a tělem JSON. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nevolá přímo; používají ho helpery [`_off`](#symbol-e3730c179628bb41) a [`_off_chyba`](#symbol-b00dac4c5e81aed1).

<a id="symbol-11822a6ac13aa071"></a>
#### `_Odp.__init__` (metoda)

**ID:** `SYMBOL-11822a6ac13aa071` · **Umístění:** `85–87` · **Role:** pomocná definice · **Vlastník:** [`_Odp`](#symbol-649e2527098f24f4)

Vstupy: stavový kód a tělo; uloží je.

<a id="symbol-7afbfd34d7341ccd"></a>
#### `_Odp.json` (metoda)

**ID:** `SYMBOL-7afbfd34d7341ccd` · **Umístění:** `89–90` · **Role:** pomocná definice · **Vlastník:** [`_Odp`](#symbol-649e2527098f24f4)

Vrátí uložené tělo.

<a id="symbol-e3730c179628bb41"></a>
#### `_off`

**ID:** `SYMBOL-e3730c179628bb41` · **Umístění:** `93–110` · **Role:** pomocná definice

Vstup: seznam volání. Podle docstringu falešný OFF, kde sken vždy skončí 404 „product not found“: vrátí vnořenou třídu [`_off._K`](#symbol-430fc315f236fc3f). Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 2, 3, 4, 5).

<a id="symbol-430fc315f236fc3f"></a>
#### `_off._K` (vnořená třída)

**ID:** `SYMBOL-430fc315f236fc3f` · **Umístění:** `96–108` · **Role:** pomocná definice · **Vlastník:** [`_off`](#symbol-e3730c179628bb41)

Atrapa asynchronního klienta HTTP jako správce kontextu; metoda `get` připíše adresu do seznamu volání a vrátí [`_Odp`](#symbol-649e2527098f24f4) se stavem 404 a tělem se `status` 0 a `status_verbose` `product not found`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_off`) na ř. 110.

<a id="symbol-e2baa21005fbf737"></a>
#### `_off._K.__init__` (metoda)

**ID:** `SYMBOL-e2baa21005fbf737` · **Umístění:** `97–98` · **Role:** pomocná definice · **Vlastník:** [`_off._K`](#symbol-430fc315f236fc3f)

Přijme libovolné argumenty a nic neuloží.

<a id="symbol-b09bd54cf1b5b168"></a>
#### `_off._K.__aenter__` (metoda)

**ID:** `SYMBOL-b09bd54cf1b5b168` · **Umístění:** `100–101` · **Role:** pomocná definice · **Vlastník:** [`_off._K`](#symbol-430fc315f236fc3f)

Asynchronní; vrátí sám sebe.

<a id="symbol-569db74126ace735"></a>
#### `_off._K.__aexit__` (metoda)

**ID:** `SYMBOL-569db74126ace735` · **Umístění:** `103–104` · **Role:** pomocná definice · **Vlastník:** [`_off._K`](#symbol-430fc315f236fc3f)

Asynchronní; vrátí `False`.

<a id="symbol-6dfbcc59d6ab2e4a"></a>
#### `_off._K.get` (metoda)

**ID:** `SYMBOL-6dfbcc59d6ab2e4a` · **Umístění:** `106–108` · **Role:** pomocná definice · **Vlastník:** [`_off._K`](#symbol-430fc315f236fc3f)

Asynchronní; vstupy adresa, parametry a hlavičky. Adresu připíše do seznamu volání z vlastníka a vrátí odpověď 404 popsanou u třídy.

<a id="symbol-c20a4432795bfc6e"></a>
#### `_cisty_stav`

**ID:** `SYMBOL-c20a4432795bfc6e` · **Umístění:** `114–120` · **Role:** pomocná definice

Automatická fixture (`autouse`); vstupy `monkeypatch` a `tmp_path`. Nastaví prázdná okna `_off_product_times` (i když atribut chybí) a `_off_search_times`, cestu souboru nenalezených nahradí lambdou do dočasného adresáře, měření vynuluje, předá řízení testu a po něm měření znovu vynuluje. Jménem ji nežádá žádný případ.

<a id="symbol-65259c70253d2c9d"></a>
#### `_app`

**ID:** `SYMBOL-65259c70253d2c9d` · **Umístění:** `124–141` · **Role:** pomocná definice

Fixture (funkce); vstup `monkeypatch`. Podle docstringu aplikace se stejným globálním handlerem `HTTPException` jako `main.py`, bez databáze: založí `FastAPI`, přidá [`http_exception_handler`](../backend/zivotni-cyklus.md#symbol-89498097899a41dc), zaregistruje router potravin pod `/api/v1` a databázi nahradí vnořeným generátorem [`_app._db`](#symbol-1b5ea16fb0816f29). Jménem nebo přes `usefixtures` ji žádají 2 z 8 případů modulu (č. 5, 7).

<a id="symbol-1b5ea16fb0816f29"></a>
#### `_app._db` (vnořená funkce)

**ID:** `SYMBOL-1b5ea16fb0816f29` · **Umístění:** `137–138` · **Role:** pomocná definice · **Vlastník:** [`_app`](#symbol-65259c70253d2c9d)

Asynchronní generátor: vydá novou atrapu [`_FakeDB`](#symbol-0d53156bab203001) bez řádku. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_app`) na ř. 140.

<a id="symbol-ab7dd548cda8e78f"></a>
#### `_klient`

**ID:** `SYMBOL-ab7dd548cda8e78f` · **Umístění:** `144–145` · **Role:** pomocná definice

Vstup: aplikace. Vrátí instanci `_PravyKlient` (původní `httpx.AsyncClient`, uložený před náhradami) s `ASGITransport` a základní adresou `http://t`. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 5, 7).

<a id="symbol-b00dac4c5e81aed1"></a>
#### `_off_chyba`

**ID:** `SYMBOL-b00dac4c5e81aed1` · **Umístění:** `260–279` · **Role:** pomocná definice

Vstupy: seznam volání a jmenný příznak `timeout` (výchozí `False`). Podle docstringu falešný OFF, který sám neodpoví: vrátí vnořenou třídu [`_off_chyba._K`](#symbol-aac6728bf577c0aa). Podle výskytu jména ve zdroji ho používá 1 z 8 případů modulu (č. 7).

<a id="symbol-aac6728bf577c0aa"></a>
#### `_off_chyba._K` (vnořená třída)

**ID:** `SYMBOL-aac6728bf577c0aa` · **Umístění:** `263–277` · **Role:** pomocná definice · **Vlastník:** [`_off_chyba`](#symbol-b00dac4c5e81aed1)

Atrapa asynchronního klienta HTTP jako správce kontextu; metoda `get` připíše adresu do seznamu volání a podle příznaku vyvolá `httpx.ReadTimeout`, nebo vrátí [`_Odp`](#symbol-649e2527098f24f4) se stavem 429 a prázdným tělem. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_off_chyba`) na ř. 279.

<a id="symbol-023076f8a74fc3fd"></a>
#### `_off_chyba._K.__init__` (metoda)

**ID:** `SYMBOL-023076f8a74fc3fd` · **Umístění:** `264–265` · **Role:** pomocná definice · **Vlastník:** [`_off_chyba._K`](#symbol-aac6728bf577c0aa)

Přijme libovolné argumenty a nic neuloží.

<a id="symbol-4346d04a47d28f0a"></a>
#### `_off_chyba._K.__aenter__` (metoda)

**ID:** `SYMBOL-4346d04a47d28f0a` · **Umístění:** `267–268` · **Role:** pomocná definice · **Vlastník:** [`_off_chyba._K`](#symbol-aac6728bf577c0aa)

Asynchronní; vrátí sám sebe.

<a id="symbol-7607c75c443c3c3c"></a>
#### `_off_chyba._K.__aexit__` (metoda)

**ID:** `SYMBOL-7607c75c443c3c3c` · **Umístění:** `270–271` · **Role:** pomocná definice · **Vlastník:** [`_off_chyba._K`](#symbol-aac6728bf577c0aa)

Asynchronní; vrátí `False`.

<a id="symbol-8c3a5c0d3e25b9c0"></a>
#### `_off_chyba._K.get` (metoda)

**ID:** `SYMBOL-8c3a5c0d3e25b9c0` · **Umístění:** `273–277` · **Role:** pomocná definice · **Vlastník:** [`_off_chyba._K`](#symbol-aac6728bf577c0aa)

Asynchronní; vstupy adresa, parametry a hlavičky. Adresu připíše do seznamu volání; s příznakem `timeout` vyvolá `httpx.ReadTimeout`, jinak vrátí odpověď 429 s prázdným tělem.

## Modul 9: `test_u7_uklid_kos_neoveren_2026_10_15.py`

**Zdroj:** `backend/tests/test_u7_uklid_kos_neoveren_2026_10_15.py`

Serverový modul hlídá podle docstringu bod U7-5 z 15. 10. 2026: souhrnný informační řádek týdenního úklidu `cleanup.erasure_leftovers` z [`cleanup_erasure_leftovers`](../backend/uklid-dat.md#symbol-30d0266c3dfed830) má nést i hodnotu `kos_neoveren`, kterou vrací [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013) (podle docstringu nečitelný kořen koše dá 1). Před změnou řádek podle docstringu logoval jen `smazano` a `zbylo`. Případ běží bez databáze: falešná session [`_Session`](#symbol-0d1c738b9b1ac23d), falešný logger [`_Logger`](#symbol-f42028fa4e11fb58) a atrapy služeb ve vnořených funkcích. Před importem aplikace nastaví modul přes `os.environ.setdefault` testovací proměnné prostředí (hodnoty se neopisují). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Docstring uvádí spuštění s volbou `--noconftest`; při běhu s conftestem by se uplatnila automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Jediný asynchronní případ nemá značku `asyncio` a spoléhá na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-7d85f3e48a45b021"></a>
#### 1. Neověřený koš je v informačním řádku úklidu

**ID:** `SYMBOL-7d85f3e48a45b021` · **Funkce:** `55–78` · **Původní název:** `test_kos_neoveren_v_info_radku_uklidu_2026_10_15`

**Příprava:** Monkeypatch v `cleanup_tasks`: `AsyncSessionLocal` nahradí třída [`_Session`](#symbol-0d1c738b9b1ac23d) a `logger` instance [`_Logger`](#symbol-f42028fa4e11fb58); [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013) nahradí vnořená [`test_kos_neoveren_v_info_radku_uklidu_2026_10_15._kos`](#symbol-eafcd1302ff9c84b) a `opakuj_nedokonceny_vymaz` ze `services.training_suppression` vnořená [`test_kos_neoveren_v_info_radku_uklidu_2026_10_15._artefakty`](#symbol-23ae431915d8e213). Volá [`cleanup_erasure_leftovers`](../backend/uklid-dat.md#symbol-30d0266c3dfed830).

**Požadovaný assert contract:** Výsledek má `kos.kos_neoveren` 1. Logger zachytil právě jeden informační řádek `cleanup.erasure_leftovers`; ten má `kos_neoveren` 1 a obsahuje klíče `smazano`, `zbylo`, `purged` a `failed`.

**Meze:** Falešný logger při `exception` vyvolá chybu, takže neočekávaná výjimka v úklidu případ shodí; varování a chyby se zahodí. Jiné části úklidu se zde neověřují. Vazba: bez CALC karty (případ kontroluje odpověď cesty API, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u7-uklid-kos-neoveren-2026-10-15"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u7_uklid_kos_neoveren_2026_10_15.py` · **Umístění:** `1–78` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: U7-5 (15. 10. 2026), stav před změnou, odkazy na BACKLOG a `B8-BACKEND.md` (nečteno) a příkaz ke spuštění s `--noconftest`. Importuje jen `os` a před definicemi nastaví testovací proměnné prostředí; moduly aplikace importuje až případ.

<a id="symbol-0d1c738b9b1ac23d"></a>
#### `_Session`

**ID:** `SYMBOL-0d1c738b9b1ac23d` · **Umístění:** `28–36` · **Role:** pomocná definice

Atrapa databázové session jako asynchronní správce kontextu s prázdným commitem. Podle výskytu jména ve zdroji ho používá jediný případ modulu.

<a id="symbol-c74fc440ae6775f0"></a>
#### `_Session.__aenter__` (metoda)

**ID:** `SYMBOL-c74fc440ae6775f0` · **Umístění:** `29–30` · **Role:** pomocná definice · **Vlastník:** [`_Session`](#symbol-0d1c738b9b1ac23d)

Asynchronní; vrátí sám sebe.

<a id="symbol-db2afb83654383f2"></a>
#### `_Session.__aexit__` (metoda)

**ID:** `SYMBOL-db2afb83654383f2` · **Umístění:** `32–33` · **Role:** pomocná definice · **Vlastník:** [`_Session`](#symbol-0d1c738b9b1ac23d)

Asynchronní; vrátí `False`.

<a id="symbol-75569b21266537d9"></a>
#### `_Session.commit` (metoda)

**ID:** `SYMBOL-75569b21266537d9` · **Umístění:** `35–36` · **Role:** pomocná definice · **Vlastník:** [`_Session`](#symbol-0d1c738b9b1ac23d)

Asynchronní; nic nedělá.

<a id="symbol-f42028fa4e11fb58"></a>
#### `_Logger`

**ID:** `SYMBOL-f42028fa4e11fb58` · **Umístění:** `39–52` · **Role:** pomocná definice

Falešný logger: informační řádky ukládá, při výjimce vyvolá chybu, varování ignoruje; atribut třídy `error` je táž metoda jako `warning`. Podle výskytu jména ve zdroji ho používá jediný případ modulu.

<a id="symbol-604615c4919be96e"></a>
#### `_Logger.__init__` (metoda)

**ID:** `SYMBOL-604615c4919be96e` · **Umístění:** `40–41` · **Role:** pomocná definice · **Vlastník:** [`_Logger`](#symbol-f42028fa4e11fb58)

Založí prázdný seznam `info_radky`.

<a id="symbol-bf2e8f6bf73549e9"></a>
#### `_Logger.info` (metoda)

**ID:** `SYMBOL-bf2e8f6bf73549e9` · **Umístění:** `43–44` · **Role:** pomocná definice · **Vlastník:** [`_Logger`](#symbol-f42028fa4e11fb58)

Vstupy: událost a jmenné argumenty; dvojici připíše do `info_radky`.

<a id="symbol-7aee32e951364aa7"></a>
#### `_Logger.exception` (metoda)

**ID:** `SYMBOL-7aee32e951364aa7` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_Logger`](#symbol-f42028fa4e11fb58)

S libovolnými argumenty vyvolá `AssertionError` se zprávou o neočekávané výjimce v úklidu (komentář: nemá nastat).

<a id="symbol-f6fa36009ad644cb"></a>
#### `_Logger.warning` (metoda)

**ID:** `SYMBOL-f6fa36009ad644cb` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`_Logger`](#symbol-f42028fa4e11fb58)

S libovolnými argumenty nic nedělá.

<a id="symbol-eafcd1302ff9c84b"></a>
#### `test_kos_neoveren_v_info_radku_uklidu_2026_10_15._kos` (vnořená funkce)

**ID:** `SYMBOL-eafcd1302ff9c84b` · **Umístění:** `59–60` · **Role:** pomocná definice · **Vlastník:** [případ 9.1 `test_kos_neoveren_v_info_radku_uklidu_2026_10_15`](#symbol-7d85f3e48a45b021)

Asynchronní atrapa úklidu koše: vrátí `smazano` 0, `zbylo` 0 a `kos_neoveren` 1. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 68.

<a id="symbol-23ae431915d8e213"></a>
#### `test_kos_neoveren_v_info_radku_uklidu_2026_10_15._artefakty` (vnořená funkce)

**ID:** `SYMBOL-23ae431915d8e213` · **Umístění:** `62–63` · **Role:** pomocná definice · **Vlastník:** [případ 9.1 `test_kos_neoveren_v_info_radku_uklidu_2026_10_15`](#symbol-7d85f3e48a45b021)

Asynchronní atrapa opakování nedokončeného výmazu: vrátí `purged` 0 a `failed` 0. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 69.

## Modul 10: `test_url_secret_redaction_aud8_020.py`

**Zdroj:** `backend/tests/test_url_secret_redaction_aud8_020.py`

Serverový modul hlídá podle docstringu nálezy AUD8-020 a AUD8-014: tajemství v URL se nesmí dostat do logu. Odkaz na report pro lékaře je podle docstringu jednorázový 48hodinový přístup bez přihlášení a token je heslo; před opravou končil v access logu nginx, v access logu uvicornu a v tabulce `app_error_log`. Sekce A volá [`redact_url_path`](../backend/redakce-access-url.md), sekce B filtr [`AccessLogPathRedactionFilter`](../backend/redakce-access-url.md) a [`install_access_log_redaction`](../backend/redakce-access-url.md) nad záznamy z helperu [`_uvicorn_access_record`](#symbol-6f0ef32c97454b6d) (případy 5–7 a 10; případ 8 skládá záznamy `logging.LogRecord` sám, případ 9 jen instaluje filtr a případ 11 zapisuje přes logger `uvicorn.access`), sekce C [`normalize_endpoint`](../backend/diagnostika-prijem.md#symbol-f59d1d543f782f94), sekce D a E čtou zdrojový text `main.py`, každé konfigurace nginx z [`nginx_konfigurace`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-35083c3716ecf563), `routers/report_html.py` a `models/audit_log.py`, sekce F e-mail resetu hesla [`_send_reset_email`](../backend/autentizace.md#symbol-1d7dba0482fbe664), manifest a Gradle mobilu, CI, mount složky `public` v souborech Compose z [`compose_s_mountem`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-361c8ee05aaa38df) a stránku resetu z [`nginx_soubor`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-4eb000cd74342723). Dva případy nad souborem `assetlinks.json` jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Konstanty: syntetický token reportu `TOKEN` (podle komentáře smyšlený, 43 znaků base64url; hodnota se neopisuje) a syntetický token resetu hesla `RESET_TOKEN` (smyšlený; hodnota se neopisuje), cesty `_BACKEND` a `_REPO`. Podle docstringu sada nepotřebuje PostgreSQL ani běžící aplikaci; vlastní fixture [`setup_schema`](#symbol-2d5417a548e1c1a9) (session) nahrazuje stejnojmennou automatickou fixture z conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-3a327fae46b75583"></a>
#### 1. Tajemství v cestě a v dotazu se nahradí

**ID:** `SYMBOL-3a327fae46b75583` · **Funkce:** `77–78` · **Dekorátor:** ř. 64–76 · **Původní název:** `test_a_secrets_are_removed`

**Příprava:** Parametry `raw` a `expected`: devět dvojic. Pět tvarů cesty reportu s tokenem (samotná cesta, `/pdf`, `/status`, koncové lomítko, dotaz `lang`), reset hesla s tokenem resetu a s krátkým tokenem a parametrem `lang`, `access_token` a `refresh_token` v dotazu a parametr `TOKEN` velkými písmeny.

**Požadovaný assert contract:** [`redact_url_path`](../backend/redakce-access-url.md) vrátí přesně očekávanou cestu, kde je token nahrazen `[REDACTED]` a zbytek cesty i ostatní parametry zůstanou.

**Meze:** Jen těchto devět tvarů. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-bbee2719bf98693c"></a>
#### 2. Běžné cesty projdou beze změny

**ID:** `SYMBOL-bbee2719bf98693c` · **Funkce:** `94–95` · **Dekorátor:** ř. 81–93 · **Původní název:** `test_a_non_secrets_pass_through_unchanged`

**Příprava:** Parametr `raw`: osm cest (dva soubory `/report/_assets/`, tři cesty API, `/report/`, `/` a prázdný řetězec).

**Požadovaný assert contract:** [`redact_url_path`](../backend/redakce-access-url.md) vrátí vstup beze změny.

**Meze:** Podle komentáře se agregace v dohledu nesmí rozbít; test to dokládá jen těmito osmi cestami. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-f24071bf92e8994d"></a>
#### 3. Redakce je idempotentní a snese jiné typy

**ID:** `SYMBOL-f24071bf92e8994d` · **Funkce:** `98–102` · **Původní název:** `test_a_is_idempotent_and_typesafe`

**Příprava:** [`redact_url_path`](../backend/redakce-access-url.md) nad cestou reportu s tokenem, potom znovu nad výsledkem; dále s `None` a s číslem 123.

**Požadovaný assert contract:** Druhá redakce nic nezmění; `None` vrátí `None` a 123 vrátí 123.

**Meze:** Jen tyto vstupy. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-ee9d21efdf563b4c"></a>
#### 4. Token se ve výsledku nikdy neobjeví

**ID:** `SYMBOL-ee9d21efdf563b4c` · **Funkce:** `105–111` · **Původní název:** `test_a_token_string_never_survives`

**Příprava:** Čtyři vstupy: tři cesty reportu s tokenem (i s `/pdf` a `/status?x=1`) a reset hesla s tokenem resetu.

**Požadovaný assert contract:** Výsledek [`redact_url_path`](../backend/redakce-access-url.md) neobsahuje ani token reportu, ani token resetu.

**Meze:** Jen tyto čtyři vstupy a dva tokeny. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-c3c441baa6c2869c"></a>
#### 5. Filtr odstraní token ze záznamu access logu

**ID:** `SYMBOL-c3c441baa6c2869c` · **Funkce:** `133–142` · **Původní název:** `test_b_filter_strips_token_from_access_record`

**Příprava:** Záznam z [`_uvicorn_access_record`](#symbol-6f0ef32c97454b6d) pro cestu reportu s tokenem; [`AccessLogPathRedactionFilter`](../backend/redakce-access-url.md).

**Požadovaný assert contract:** Filtr vrátí `True`; vykreslená zpráva neobsahuje token, obsahuje `/report/[REDACTED]`, adresu klienta, `GET` a končí `200`.

**Meze:** Adresa klienta je syntetická a stránka ji neopisuje. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-8ad5f5ec5d82d1c9"></a>
#### 6. Filtr odstraní token resetu z dotazu

**ID:** `SYMBOL-8ad5f5ec5d82d1c9` · **Funkce:** `145–148` · **Původní název:** `test_b_filter_strips_reset_token_from_query`

**Příprava:** Záznam z [`_uvicorn_access_record`](#symbol-6f0ef32c97454b6d) pro reset hesla s tokenem resetu; [`AccessLogPathRedactionFilter`](../backend/redakce-access-url.md).

**Požadovaný assert contract:** Filtr vrátí `True` a zpráva neobsahuje token resetu.

**Meze:** Zbytek zprávy test nečte. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-9fd60c1cedf82f41"></a>
#### 7. Běžný požadavek zůstane bajtově stejný

**ID:** `SYMBOL-9fd60c1cedf82f41` · **Funkce:** `151–155` · **Původní název:** `test_b_filter_leaves_normal_requests_byte_identical`

**Příprava:** Záznam z [`_uvicorn_access_record`](#symbol-6f0ef32c97454b6d) pro `/api/v1/glucose/readings?since=2026-08-01`; [`AccessLogPathRedactionFilter`](../backend/redakce-access-url.md).

**Požadovaný assert contract:** Filtr vrátí `True` a zpráva je stejná jako před filtrem.

**Meze:** Jedna cesta. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-66f353bee3983565"></a>
#### 8. Neznámý tvar záznamu se zahodí

**ID:** `SYMBOL-66f353bee3983565` · **Funkce:** `158–170` · **Původní název:** `test_b_unknown_record_shape_fails_closed`

**Příprava:** Dva záznamy `uvicorn.access` v jiném tvaru (zpráva bez argumentů): jeden s cestou reportu a tokenem, druhý s `/api/health/live`.

**Požadovaný assert contract:** [`AccessLogPathRedactionFilter`](../backend/redakce-access-url.md) vrátí `False` pro záznam s tokenem a `True` pro neškodný záznam.

**Meze:** Podle docstringu raději zahodit než pustit token; test zkouší dva záznamy. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-a26dd79986a3baf0"></a>
#### 9. Instalace filtru je idempotentní a filtr opravdu připojí

**ID:** `SYMBOL-a26dd79986a3baf0` · **Funkce:** `173–179` · **Původní název:** `test_b_install_is_idempotent_and_actually_attaches`

**Příprava:** [`install_access_log_redaction`](../backend/redakce-access-url.md) třikrát po sobě; logger `uvicorn.access`.

**Požadovaný assert contract:** Logger má právě jeden filtr typu [`AccessLogPathRedactionFilter`](../backend/redakce-access-url.md).

**Meze:** Stav loggeru je sdílený v procesu; jiné testy, které filtr instalují, test nevylučuje. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-cbc2318ebbdc13fd"></a>
#### 10. Záznam projde skutečným formatterem uvicornu

**ID:** `SYMBOL-cbc2318ebbdc13fd` · **Funkce:** `182–206` · **Původní název:** `test_b_against_real_uvicorn_access_formatter`

**Příprava:** `pytest.importorskip("uvicorn")` (bez uvicornu se případ přeskočí); `AccessFormatter` s formátem adresa klienta, řádek požadavku a stav; záznamy z [`_uvicorn_access_record`](#symbol-6f0ef32c97454b6d) pro cestu reportu s tokenem.

**Požadovaný assert contract:** Bez filtru vykreslený záznam token obsahuje. Po [`AccessLogPathRedactionFilter`](../backend/redakce-access-url.md) (vrátí `True`) ho nový záznam neobsahuje, obsahuje `/report/[REDACTED]` a adresu klienta.

**Meze:** Podle docstringu by změna tvaru argumentů v uvicornu shodila tento případ; verzi uvicornu test neurčuje. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-431d4660270001f9"></a>
#### 11. Záznam projde celým potrubím logování

**ID:** `SYMBOL-431d4660270001f9` · **Funkce:** `209–223` · **Původní název:** `test_b_end_to_end_through_logging_pipeline`

**Příprava:** Vestavěná fixture `caplog`; [`install_access_log_redaction`](../backend/redakce-access-url.md); logger `uvicorn.access` dočasně s `propagate` `True`; zápis informační zprávy s cestou reportu s tokenem a `/pdf`; potom se `propagate` vrátí.

**Požadovaný assert contract:** Text zachycených zpráv neobsahuje token a obsahuje `/report/[REDACTED]/pdf`.

**Meze:** Jedna zpráva. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-f5a3c555fdec1f26"></a>
#### 12. Normalizace endpointu neuloží token reportu

**ID:** `SYMBOL-f5a3c555fdec1f26` · **Funkce:** `230–234` · **Původní název:** `test_c_normalize_endpoint_no_longer_stores_report_token`

**Příprava:** [`normalize_endpoint`](../backend/diagnostika-prijem.md#symbol-f59d1d543f782f94) nad cestou reportu s tokenem.

**Požadovaný assert contract:** Výsledek neobsahuje token a rovná se `/report/{id}`.

**Meze:** Podle docstringu regrese původního nálezu; jeden vstup. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-5fb279f860e449a1"></a>
#### 13. Normalizace endpointu zachová známé tvary

**ID:** `SYMBOL-5fb279f860e449a1` · **Funkce:** `237–244` · **Původní název:** `test_c_normalize_endpoint_keeps_known_shapes`

**Příprava:** [`normalize_endpoint`](../backend/diagnostika-prijem.md#symbol-f59d1d543f782f94) nad pěti cestami.

**Požadovaný assert contract:** `/api/v1/meal-events/8123` dá `/api/v1/meal-events/{id}`, `/report/deadbeefdeadbeefdeadbeef` dá `/report/{id}`, `/api/v1/bolus-suggestions` a `/api/v1/sensor-sessions` zůstanou a `/api/v1/glucose/readings/?since=2026-08-01` dá `/api/v1/glucose/readings/`.

**Meze:** Jen těchto pět cest. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-fb7231fa764e9bd8"></a>
#### 14. Zdroj `main.py` neloguje syrovou cestu

**ID:** `SYMBOL-fb7231fa764e9bd8` · **Funkce:** `251–259` · **Původní název:** `test_d_main_redacts_every_logged_request_path`

**Příprava:** Zdrojový text `backend/main.py`.

**Požadovaný assert contract:** Regulární výraz pro `path=` následované `str(request.url.path)` nic nenajde a text obsahuje `install_access_log_redaction()`.

**Meze:** Textová kontrola jednoho tvaru zápisu; název slibuje víc, než test ověřuje (jiný zápis syrové cesty nezachytí). Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-ee17e4c012012677"></a>
#### 15. Konfigurace nginx má redigovaný formát logu reportu

**ID:** `SYMBOL-ee17e4c012012677` · **Funkce:** `274–288` · **Dekorátor:** ř. 273 · **Původní název:** `test_d_nginx_report_location_has_redacted_access_log`

**Příprava:** Parametrizace `conf_cesta` (značka `_NGINXY`): zdrojový text každé konfigurace nginx z [`nginx_konfigurace`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-35083c3716ecf563).

**Požadovaný assert contract:** Text obsahuje `log_format glucobite_report_redacted` a `access_log /var/log/nginx/access.log glucobite_report_redacted;`. Bloky formátů `glucobite_report_redacted` a `glucobite_reset_redacted` (od názvu po první středník) neobsahují `$request_uri`, `$uri`, `$args`, `$http_referer` ani samostatnou proměnnou `$request`.

**Meze:** Textová kontrola konfigurace; běh nginx neověřuje. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-4332091cf4b00e49"></a>
#### 16. Redigovaný log je uvnitř bloku `location /report/`

**ID:** `SYMBOL-4332091cf4b00e49` · **Funkce:** `292–298` · **Dekorátor:** ř. 291 · **Původní název:** `test_d_report_location_is_the_one_that_got_the_redacted_log`

**Příprava:** Parametrizace `conf_cesta` (značka `_NGINXY`): zdrojový text každé konfigurace nginx; blok od `location /report/ {` po první řádek s osmi mezerami a `}`.

**Požadovaný assert contract:** Blok obsahuje `glucobite_report_redacted`.

**Meze:** Hranice bloku určuje odsazení textu. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-220dadbe12ee2f30"></a>
#### 17. Auditní stopa přístupu k reportu zůstává

**ID:** `SYMBOL-220dadbe12ee2f30` · **Funkce:** `305–318` · **Původní název:** `test_e_report_access_audit_trail_survives`

**Příprava:** Zdrojový text `backend/routers/report_html.py` a `backend/models/audit_log.py`.

**Požadovaný assert contract:** Router obsahuje `action="report.viewed"`, `_record_access`, `ip_address=`, `user_agent=`, `last_accessed_at` a `access_count`; model auditu obsahuje `report.viewed`.

**Meze:** Textová kontrola; zápis auditu se nespouští. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-8bb443b6e071da99"></a>
#### 18. E-mail resetu nabízí odkaz HTTPS i starou cestu

**ID:** `SYMBOL-8bb443b6e071da99` · **Funkce:** `325–354` · **Zmrazený rozsah (historie):** `312–337` · **Původní název:** `test_f_reset_email_offers_https_link_but_keeps_old_paths`

**Příprava:** Monkeypatch v `routers.password_reset`: syntetický host SMTP, veřejná adresa, uživatel a heslo (hodnoty se neopisují) a odeslání nahrazené vnořenou [`test_f_reset_email_offers_https_link_but_keeps_old_paths._fake_send`](#symbol-544cca0d2c8d6d4d). [`_send_reset_email`](../backend/autentizace.md#symbol-1d7dba0482fbe664) přes `asyncio.run` s adresou atrapy a syntetický token resetu hesla `RESET_TOKEN` (smyšlený; hodnota se neopisuje).

**Požadovaný assert contract:** Obsah zachycené zprávy obsahuje odkaz `PUBLIC_BASE_URL` s `/reset-password?token=` a tokenem, odkaz `glucobite://reset-password?token=` s tokenem, samotný token a slovo `manually`; první `https://` je před prvním `glucobite://`.

**Meze:** Podle komentáře nemají host ani veřejná adresa od 28. 10. 2026 výchozí hodnotu a test je nastaví. Skutečné odeslání se nevolá. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-843e011a610fdfba"></a>
#### 19. Adresa v e-mailu proti hostu App Linku

**ID:** `SYMBOL-843e011a610fdfba` · **Funkce:** `357–389` · **Zmrazený rozsah (historie):** `340–350` · **Původní název:** `test_f_reset_email_base_url_matches_app_link_host`

**Příprava:** Zdrojový text `AndroidManifest.xml` mobilu a regulární výraz pro `android:host` u cesty `/reset-password`; podle hostu případně `build.gradle.kts`.

**Požadovaný assert contract:** Manifest host má. Je-li host zástupný `${gbAppLinkHost}`, výchozí host v Gradle (`gbVychoziAppLinkHost`) existuje a rovná se `glucobite.example`, a je-li `PUBLIC_BASE_URL` nastavená, má tvar `https://` s hostem a volitelným portem bez cesty. Jinak, je-li `PUBLIC_BASE_URL` nastavená, rovná se `https://` a host. Host se nevyskytuje ve zdroji `routers/password_reset.py`.

**Meze:** Docstring říká, že se adresa musí shodovat s hostem v manifestu; podle komentářů to při zástupném hostu ověřit nejde a test pak kontroluje jen neutrální zálohu a tvar adresy. Současný manifest (ř. 119, nahlédnuto jen kvůli této větvi) má zástupný host. Výsledek závisí na `PUBLIC_BASE_URL` prostředí, ve kterém test běží. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-65468fef5e3b2aa7"></a>
#### 20. Přesunuto do soukromé části testu

**ID:** `SYMBOL-65468fef5e3b2aa7` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_f_assetlinks_is_hosted_and_wellformed`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_url_secret_redaction_aud8_020.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-c2b39f91e634036b"></a>
#### 21. Přesunuto do soukromé části testu

**ID:** `SYMBOL-c2b39f91e634036b` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_f_assetlinks_ma_SKUTECNY_otisk_ne_zastupny_text`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_url_secret_redaction_aud8_020.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-5503d7b052844bf6"></a>
#### 22. CI dál blokuje soubory soukromého klíče

**ID:** `SYMBOL-5503d7b052844bf6` · **Funkce:** `411–425` · **Zmrazený rozsah (historie):** `427–441` · **Původní název:** `test_f_v_repu_NENI_privatni_klic_k_tomu_otisku`

**Příprava:** Zdrojový text `.github/workflows/ci.yml`.

**Požadovaný assert contract:** Text obsahuje `PATTERN=` a vzory `\.jks$`, `key\.properties$`, `developer_key` a `\.der$`.

**Meze:** Název slibuje, že v repu není soukromý klíč; test ale čte jen text vzorů CI, soubory repa neprohledává. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="symbol-8f8f008bdcdf200e"></a>
#### 23. nginx servíruje `assetlinks.json` bez přesměrování

**ID:** `SYMBOL-8f8f008bdcdf200e` · **Funkce:** `429–438` · **Dekorátor:** ř. 428 · **Zmrazený rozsah (historie):** `444–456` · **Původní název:** `test_f_nginx_serves_assetlinks_without_redirect`

**Příprava:** Parametrizace `conf_cesta` (značka `_NGINXY`): zdrojový text každé konfigurace nginx (blok `location = /.well-known/assetlinks.json {` po první řádek s osmi mezerami a `}`).

**Požadovaný assert contract:** Blok obsahuje `alias /etc/nginx/public/assetlinks.json;` a `default_type application/json;` a neobsahuje `return ` ani `rewrite `. Mount složky `public` v Compose od commitu `700456a50` kontroluje samostatný test `test_f_compose_mountuje_nginx_public`.

**Meze:** Textová kontrola konfigurace. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="symbol-bc6454d94e5295df"></a>
#### 24. Záložní stránka resetu nemá skript ani token

**ID:** `SYMBOL-bc6454d94e5295df` · **Funkce:** `448–453` · **Zmrazený rozsah (historie):** `459–464` · **Původní název:** `test_f_reset_password_landing_has_no_script_and_no_token_echo`

**Příprava:** Soubor `public/reset-password.html` z [`nginx_soubor`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-4eb000cd74342723) (v úplném repozitáři ve složce `nginx/`, ve veřejném kódu vzor ve složce `deploy/nginx/`).

**Požadovaný assert contract:** Text malými písmeny neobsahuje `<script` a část za prvním `<body` neobsahuje `token`.

**Meze:** Textová kontrola jednoho souboru. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

<a id="novy-symbol-test-url-secret-redaction-aud8-020-test-g2-nginx-i-compose-v-repu-jsou-2026-11-19"></a>
#### Nový symbol mimo zmrazený inventář: Povinné konfigurace nginx a Compose v repozitáři nechybí

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `262–266` · **Původní název:** `test_g2_nginx_i_compose_v_repu_jsou_2026_11_19`

**Příprava:** Pomocné funkce [`povinne_chybi`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-ad46e49e426af1f9), [`nginx_konfigurace`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-35083c3716ecf563) a [`compose_s_mountem`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-361c8ee05aaa38df).

**Požadovaný assert contract:** `povinne_chybi()` vrátí prázdný seznam a seznam konfigurací nginx i seznam souborů Compose s mountem nejsou prázdné.

**Meze:** Podle docstringu měřidlo pro parametrizované případy sekcí D a F (nic povinného nechybí). Přidal ho commit `700456a50` (19. 11. 2026). Nový případ mimo zmrazený inventář, není klíčem C1. Vazba: bez CALC karty (případ čte zdrojový text souborů, ne výpočet).

<a id="novy-symbol-test-url-secret-redaction-aud8-020-test-f-compose-mountuje-nginx-public"></a>
#### Nový symbol mimo zmrazený inventář: Soubory Compose připojují složku `public` pro nginx

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `443–445` · **Dekorátor:** ř. 441–442 · **Původní název:** `test_f_compose_mountuje_nginx_public`

**Příprava:** Parametrizace `compose_cesta` a `mount` z [`compose_s_mountem`](backend-overeni-emailu-tlacitkem-limit-opakovani-a-obnova-hesla-spravcem.md#symbol-361c8ee05aaa38df): každý soubor Compose v repozitáři s očekávaným mountem složky `public`.

**Požadovaný assert contract:** Text souboru Compose obsahuje očekávaný mount.

**Meze:** Podle docstringu by bez mountu `alias /etc/nginx/public/assetlinks.json` vracel 404. Kontrolu dřív dělal případ 23 nad `docker/docker-compose.yml`; samostatně ji od commitu `700456a50` (19. 11. 2026) dělá tento případ. Nový případ mimo zmrazený inventář, není klíčem C1. Vazba: bez CALC karty (případ kontroluje redakci tajemství nebo konfiguraci, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-url-secret-redaction-aud8-020"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_url_secret_redaction_aud8_020.py` · **Umístění:** `1–453` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: AUD8-020 a AUD8-014, tři místa úniku tokenu před opravou a sekce A až F. Importuje `logging`, `re`, `Path`, `pytest`, `normalize_endpoint`, z `utils.access_log` filtr, instalaci a redakci a pomocný modul `tests._cesty_repa` (alias `cr`); import `json` commit `700456a50` odebral. Značka `_NGINXY` (ř. 269–270) parametrizuje případy přes konfigurace nginx. Konstanty `_BACKEND`, `_REPO`, `TOKEN` a `RESET_TOKEN` nemají vlastní identitu.

<a id="symbol-2d5417a548e1c1a9"></a>
#### `setup_schema`

**ID:** `SYMBOL-2d5417a548e1c1a9` · **Umístění:** `55–57` · **Role:** pomocná definice

Fixture se `scope="session"`; podle docstringu prázdná náhrada, protože sada nepotřebuje databázi. Jen předá řízení. Stejným jménem zastíní automatickou fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu; jménem ji nežádá žádný případ.

<a id="symbol-6f0ef32c97454b6d"></a>
#### `_uvicorn_access_record`

**ID:** `SYMBOL-6f0ef32c97454b6d` · **Umístění:** `118–130` · **Role:** pomocná definice

Vstupy: cesta a stav (výchozí 200). Podle docstringu přesně tvar záznamu, který uvicorn 0.27.1 posílá do `uvicorn.access`: vrátí `logging.LogRecord` loggeru `uvicorn.access` na úrovni INFO se zprávou ve tvaru adresa klienta, metoda, cesta, verze HTTP a stav a s pěticí argumentů (syntetická adresa klienta, `GET`, cesta, `1.1`, stav). Podle výskytu jména ve zdroji ho používají 4 z 24 případů modulu (č. 5, 6, 7, 10).

<a id="symbol-544cca0d2c8d6d4d"></a>
#### `test_f_reset_email_offers_https_link_but_keeps_old_paths._fake_send` (vnořená funkce)

**ID:** `SYMBOL-544cca0d2c8d6d4d` · **Umístění:** `331–332` · **Role:** pomocná definice · **Vlastník:** [případ 10.18 `test_f_reset_email_offers_https_link_but_keeps_old_paths`](#symbol-8bb443b6e071da99)

Asynchronní atrapa odeslání: zprávu uloží do slovníku `captured` pod klíčem `msg`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 18) na ř. 340.

<a id="novy-symbol-test-url-secret-redaction-aud8-020-test-f-app-link-host-na-produkci-2026-10-30"></a>
#### Nový symbol mimo zmrazený inventář: `test_f_app_link_host_na_produkci_2026_10_30`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `392–403` · **Původní název:** `test_f_app_link_host_na_produkci_2026_10_30`

Testový případ z 30. 10. 2026 (K-A3G5-1), přidaný po zmrazení inventáře; nemá ID ani číslo případu. Monkeypatch nastaví `PUBLIC_BASE_URL` v `routers.password_reset` na syntetickou adresu `https://provozovatel.example` a přímo zavolá případ 19 tohoto modulu, který má projít; potom adresu s cestou `/cesta` a od téhož případu očekává `AssertionError`. Podle docstringu dnes spadne a výsledek nezávisí na `.env` stroje.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce, vnořené třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce. Dvě lambdy modulu 2 leží v metodě vnořené třídy případu 2.7; jejich vlastníkem je tato metoda, tedy nejbližší helper, ne případ, a vedou se proto jako callback helperu (stejně jako v přijatých dávkách W1-01 a W2-16).

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-27b2afa8858cf9d6"></a>`SYMBOL-27b2afa8858cf9d6` · 243 | `test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil.execute.lambda#1`, metoda `scalar_one_or_none` výsledku prvního dotazu (profil) | [helper modulu 2 `test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil.execute`](#symbol-465c99aae1a6045f) | Vrátí `None`, tedy profil uživatele chybí. |
| <a id="symbol-18a8dfce0a36c233"></a>`SYMBOL-18a8dfce0a36c233` · 248–250 | `test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil.execute.lambda#2`, metoda `fetchone` výsledku druhého dotazu (katalog jídla) | [helper modulu 2 `test_router_chyba_pole_neshodi_navrh_2026_10_07._DbProfil.execute`](#symbol-465c99aae1a6045f) | Vrátí řádek jídla, jehož jednotka porce, velikost porce i sacharidy jsou `None`; jídlo je tedy nalezeno. |
| <a id="symbol-b16095b07823549a"></a>`SYMBOL-b16095b07823549a` · 84 | `import_klient.lambda#1`, náhrada `rate_limit._check` routeru přes `monkeypatch.setattr` | [helper modulu 4 `import_klient`](#symbol-c0dd084163e92629) | S libovolnými argumenty vrátí `None`, omezovač požadavků tedy nic neblokuje. |
| <a id="symbol-91e2ffa7405219b2"></a>`SYMBOL-91e2ffa7405219b2` · 93 | `import_klient.lambda#2`, přepis závislosti `get_current_user` | [helper modulu 4 `import_klient`](#symbol-c0dd084163e92629) | Vrátí uživatele s `id` majitele. |
| <a id="symbol-03e571b5ea3c3c5d"></a>`SYMBOL-03e571b5ea3c3c5d` · 212 | `import_sluzba.nastav.lambda#1`, náhrada `MealRepository` v `meal_catalog_io` přes `monkeypatch.setattr` | [helper modulu 4 `import_sluzba.nastav`](#symbol-6492d07ffdd106bd) | Pro libovolnou databázi vrátí repozitář [`FakeImportRepo`](#symbol-3ed4831c910e2d48) založený ve vlastníkovi. |
| <a id="symbol-2712157bae3ff90f"></a>`SYMBOL-2712157bae3ff90f` · 307 | `FakeUpdateDb.execute.lambda#1`, metoda `scalar_one_or_none` vráceného výsledku | [helper modulu 4 `FakeUpdateDb.execute`](#symbol-a22edab9d7e08c74) | Vrátí `None` (profil neexistuje). |
| <a id="symbol-da68f47bf04480c3"></a>`SYMBOL-da68f47bf04480c3` · 45 | `_cisty_stav.lambda#1`, náhrada `_nenalezeno_cesta` přes `monkeypatch.setattr` | [helper modulu 6 `_cisty_stav`](#symbol-37950be67a1208f5) | Vrátí cestu `food_not_found.json` v dočasném adresáři testu. |
| <a id="symbol-48075684e6369421"></a>`SYMBOL-48075684e6369421` · 61 | `_app.lambda#1`, přepis závislosti `get_current_user` | [helper modulu 6 `_app`](#symbol-3cc048b91050da1e) | Vrátí uživatele s `id` 1 a příznakem `is_admin` podle vstupu helperu. |
| <a id="symbol-e52efe7bc3a69e3b"></a>`SYMBOL-e52efe7bc3a69e3b` · 117 | `_cisty_stav.lambda#1`, náhrada `_nenalezeno_cesta` přes `monkeypatch.setattr` | [helper modulu 8 `_cisty_stav`](#symbol-c20a4432795bfc6e) | Vrátí cestu `food_not_found.json` v dočasném adresáři testu. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název nebo docstring. Názvy a docstringy jako „nikdy“, „every“ nebo „v repu není“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů hledá řetězce ve zdrojovém textu nebo v těle odpovědi; běh aplikace, nginx ani telefonu tím ověřen není. Odkazy na helpery téhož modulu build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle (včetně dekorátorů) opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 220 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi ani síť. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční moduly backendu (router kalkulačky, `services/historie_nabidky.py`, `routers/report_html.py`, `services/report_jobs.py`, routery a služby katalogu jídel, `routers/admin_dashboard.py`, `services/food_lookup_service.py`, `routers/foods.py`, `main.py`, `cleanup_tasks.py`, `utils/access_log.py`, `services/app_error_service.py`, `routers/password_reset.py`, katalogy `locales`), mobilní zdroje, konfigurace nginx a Dockeru, CI a cizí testové moduly (`test_bolus_golden.py`, `test_r1_sanity_renderu_2026_10_06.py`, `test_report_en_p3b_2026_09_28.py`, `test_u7_logout_prosly_token_2026_10_15.py`) se zde celé nečetly (u několika produkčních souborů jen jednotlivé řádky při hledání jmen symbolů); odkazy vedou na jejich přijaté reference, kde existují. Výjimka: z mobilního `AndroidManifest.xml` byl nahlédnut jen řádek hostu App Linku (případ 10.19). Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
