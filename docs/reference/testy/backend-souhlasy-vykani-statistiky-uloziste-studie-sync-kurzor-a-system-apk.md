# Testy backendu: vykání v souhlasech, filtry statistik, úložiště, studijní režim, synchronizace a nejnovější APK

**Vlastník oblasti:** vývoj / serverové testy: vykání v textech souhlasů, filtry obrazovky Statistiky, zdraví úložiště nahrávek, studijní režim a souhrn studie pro dohled, základní synchronizace, kurzor change-feedu podle pořadí zápisu, čas serveru a obsah `/api/health`, klíč léčby hypa ve feedu v2 a nejnovější APK v `/system`.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_souhlasy_vykani_2026_09_10.py` | `05ec7d48aef057a5e23c6772a7f084bc417c5dc4e898a074546b935e556b94f3` | 144 |
| `backend/tests/test_statistiky_filtry_2026_09_2x.py` | `408bc324dc6a906e8220aa0f30c04a93f9a5dc2f83f8fa2e50a9b549e2a74ece` | 227 |
| `backend/tests/test_storage_health_2026_08.py` | `aa44396c0370800053208a1be722b2144f9e03c090df5463bcbb8006de1b5fef` | 205 |
| `backend/tests/test_study_mode.py` | `f6c7a3d8558f7288d2437d3cfa3151b2c38e1d6c90db51b85224f39e59b9f8b8` | 200 |
| `backend/tests/test_study_summary.py` | `6ab39a46c5c6b0d08829755bcd3b1e39e57755e58c5fc7748bce1b3cf5325407` | 220 |
| `backend/tests/test_sync.py` | `adf381fe4480f1af0692f0ec06880925a232a043aa3d0454f17a07281f091a81` | 180 |
| `backend/tests/test_sync_change_seq_cursor_2026_08.py` | `f74c6015c850704939c2d467fd48bf91da5a216b0d66a3521c98a2a697549c3c` | 445 |
| `backend/tests/test_sync_meta_2026_07.py` | `eda61477f55f645c22cf71c11b5a94d3fe6beb49f982036b51c6d809baf18725` | 79 |
| `backend/tests/test_sync_rescue_idempotency_v2_2026_09_26.py` | `8f40631cd10b7ee5ac673cf2825d62c46e0bb4acf6b093fed62b959be3bcdce5` | 93 |
| `backend/tests/test_system_hlasi_nejnovejsi_apk_2026_09_24.py` | `fbd89e9da40171a45723f2b19d0187bdd3ab74f8bfb42849e334f3f965ef9884` | 93 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Synchronizace](../backend/sync.md) · [Statistiky CGM](../backend/statistiky-cgm-api.md) · [Životní cyklus backendu](../backend/zivotni-cyklus.md) · [Autentizace](../backend/autentizace.md) · [Systém dohledu](../dohled/server-system.md)

Deset serverových testových modulů hlídá vykání a pádovou chybu v textech souhlasů, vyřazení smazaných, budoucích, testovacích a souběžných čtení ze statistik mobilu, hlasité a bezpečné hlášení nezapisovatelného úložiště, registraci ve studijním režimu jen se zvacím kódem, agregovaný souhrn studie bez identifikátorů osob, push a pull synchronizace, kurzor change-feedu, který neztratí řádky dlouhé transakce, čas serveru v UTC a obsah `/api/health`, klíč idempotence léčby hypa ve feedu v2 a hlášení nejnovější APK v `/system` dohledu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o souhlasech, statistikách, studii a synchronizaci

Testy nedokládají chování v provozu ani na skutečných datech pacienta. Dokládají konkrétní výstupy funkcí a endpointů nad testovací databází, dočasnými adresáři a atrapami; jeden modul čte jen soubor textů souhlasů. Příklady:

- [Modul 1, případ 2](#symbol-4237e7de04491274): texty souhlasů neobsahují vyjmenované tvary tykání.
- [Modul 2, případ 1](#symbol-4417dbcd2eaa3abc): smazané hodnoty se do serverového souhrnu a denního TIR nezapočtou.
- [Modul 3, případ 4](#symbol-6fcc61686252b19c): nezapisovatelný adresář nahrávek dá stav `error` bez výjimky.
- [Modul 4, případ 4](#symbol-147997609b6ba423): platný zvací kód projde jen jednou.
- [Modul 5, případ 6](#symbol-9c81996e911da072): souhrn studie pro dohled neobsahuje identifikátory osob.
- [Modul 7, případ 1](#symbol-072b762f6e934d3c): feed nevydá řádek krátké transakce dřív, než commitne starší dlouhá, a pak doručí oba.
- [Modul 9, případ 4](#symbol-02a414e3b0056300): opakovaný zápis léčby se stejným klíčem dá ve feedu v2 jeden řádek s klíčem.
- [Modul 10, případ 1](#symbol-0760442a58ebf995): dohled a telefon dostanou stejnou nejnovější verzi APK.

Případy volají služby a routery přímo nebo přes testovacího klienta; produkční soubory se zde nově nečetly a odkazy vedou na jejich přijaté reference. Čísla glykémií, dávek a sacharidů jsou syntetická testovací data.

V souborech je 117 evidovaných identit: 65 terminálních test cases, 37 vlastních pomocných definic (29 definic nejvyšší úrovně včetně fixture a 8 pojmenovaných vnořených funkcí uvnitř případů nebo helperů; metody tříd tu nejsou), 4 vnořené lambdy (3 v případech, 1 v helperu), 10 registračních kořenů (každý modul jako celek) a 1 místo čtení konfigurace. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Jeden současný symbol ve zmrazeném inventáři není: fixture `_server_uz_ma_ucet` v modulu 4. Má níže vlastní kotvu a popis, ale není klíčem C1.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, sacharidy v gramech, čas v minutách, hodinách a dnech; procenta TIR, TBR a TAR jsou podíly čtení. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md) — serverový souhrn, denní TIR, dvojice stresu s glykémií a meze dotazů (modul 2).

Případy textů souhlasů, úložiště, studijního režimu, souhrnu studie, synchronizace, kurzoru, metadat a `/system` výpočetní kartu nemají a uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_souhlasy_vykani_2026_09_10.py`

**Zdroj:** `backend/tests/test_souhlasy_vykani_2026_09_10.py`

Serverový modul z 10. 9. 2026 podle docstringu vznikl z nálezu, že text souhlasu `crash_reports` (verze 4) míchal tykání a vykání v jednom odstavci a obsahoval pádovou chybu „po vám“. Případy čtou přímo soubor `backend/consent_texts.json` (konstanta `_JSON`, ř. 41: o úroveň výš než `backend/tests/`) přes helper [`_texty`](#symbol-26ac2c6cbe94bbf9); aplikaci, databázi ani router nevolají. Podle docstringu se texty servírují přímo z tohoto JSON (viz přijaté reference [`get_consent_texts`](../backend/souhlasy-router.md#symbol-9dbb0be0ac891bb5) a [`nacti_katalog`](../backend/souhlasy-katalog.md#symbol-85734451829f9571)) a v DB leží jen verze a `text_hash`, takže změna textu vyžaduje nový seed hashů. Žádný případ jménem nežádá fixture z `backend/tests/conftest.py` (přijatá reference W2-01). Případy jsou synchronní. Docstring výslovně uvádí, že modul nekontroluje pravopis obecně, jen vykání a jmenovité tvary, které se do textu už dostaly.

### Dohledatelné test cases

<a id="symbol-496af300a3a883da"></a>
#### 1. JSON textů souhlasů je platný a není prázdný

**ID:** `SYMBOL-496af300a3a883da` · **Funkce:** `70–79` · **Původní název:** `test_json_je_platny_a_neco_v_nem_je`

**Příprava:** Helper [`_texty`](#symbol-26ac2c6cbe94bbf9) načte všechny řetězce mimo `_meta`.

**Požadovaný assert contract:** Řetězců je aspoň 10 a aspoň jeden je delší než 200 znaků.

**Meze:** Pojistka pod ostatními případy (docstring: jinak by prošly nad ničím). Obsah textů nekontroluje. Vazba: bez CALC karty (případ kontroluje znění textů souhlasů v JSON, ne výpočet).

<a id="symbol-4237e7de04491274"></a>
#### 2. Texty souhlasů nikde netykají

**ID:** `SYMBOL-4237e7de04491274` · **Funkce:** `95–109` · **Dekorátor:** ř. 94 · **Původní název:** `test_texty_souhlasu_nikde_netykaji`

**Příprava:** Parametrizace `tvar` přes n-tici `_TYKANI` (17 tvarů, např. `zapneš`, `můžeš`, `tvůj`); regulární výraz s hranicí slova na obou stranách a bez ohledu na velikost písmen; řetězce z helperu [`_texty`](#symbol-26ac2c6cbe94bbf9).

**Požadovaný assert contract:** Žádný řetězec textů souhlasů tvar neobsahuje.

**Meze:** Hlídá jen vyjmenované tvary (komentář: ne seznam veškerého tykání). Text `_meta` se vynechává. Hash v DB se nekontroluje. Vazba: bez CALC karty (případ kontroluje znění textů souhlasů v JSON, ne výpočet).

<a id="symbol-fd6520591e2ea6d8"></a>
#### 3. V textech není „po vám“

**ID:** `SYMBOL-fd6520591e2ea6d8` · **Funkce:** `112–124` · **Původní název:** `test_po_vas_ne_po_vam`

**Příprava:** Řetězce z helperu [`_texty`](#symbol-26ac2c6cbe94bbf9); hledá se `po vám` s hranicí slova (s ohledem na velikost písmen).

**Požadovaný assert contract:** Žádný řetězec spojení neobsahuje.

**Meze:** Jen tento jeden tvar pádové chyby. Vazba: bez CALC karty (případ kontroluje znění textů souhlasů v JSON, ne výpočet).

<a id="symbol-6f46e724caa0d413"></a>
#### 4. V JSON zůstal návod na nový seed hashů

**ID:** `SYMBOL-6f46e724caa0d413` · **Funkce:** `127–144` · **Původní název:** `test_kdyz_se_text_zmenil_musi_se_preseedovat_hash`

**Příprava:** Načte JSON přímo přes `_JSON` (bez helperu) a vezme `_meta.how_to_change` jako text.

**Požadovaný assert contract:** Text návodu obsahuje `seed_consent_versions`.

**Meze:** Docstring: test nesahá do produkční DB a hlídá jen přítomnost návodu, ne shodu `text_hash`. Vazba: bez CALC karty (případ kontroluje znění textů souhlasů v JSON, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-souhlasy-vykani-2026-09-10"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_souhlasy_vykani_2026_09_10.py` · **Umístění:** `1–144` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring s nálezem z 10. 9. 2026 a popisem pasti s `text_hash`. Importuje `json`, `re`, `Path` a `pytest`; konstanta `_JSON` (cesta k `consent_texts.json`) a n-tice `_TYKANI` (17 tvarů) jsou na úrovni modulu.

<a id="symbol-26ac2c6cbe94bbf9"></a>
#### `_texty`

**ID:** `SYMBOL-26ac2c6cbe94bbf9` · **Umístění:** `44–67` · **Role:** pomocná definice

Bez vstupu. Načte `_JSON` jako UTF-8 JSON a přes vnořenou funkci [`_texty.sbirej`](#symbol-00ae6883a3f48f5f) posbírá řetězce do slovníku {cesta: text}; klíč `_meta` na nejvyšší úrovni vynechá (docstring: poznámka pro vývojáře, ne text pro pacienta). Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 1, 2, 3).

<a id="symbol-00ae6883a3f48f5f"></a>
#### `_texty.sbirej` (vnořená funkce)

**ID:** `SYMBOL-00ae6883a3f48f5f` · **Umístění:** `54–64` · **Role:** pomocná definice · **Vlastník:** [`_texty`](#symbol-26ac2c6cbe94bbf9)

Vnořená rekurzivní funkce: slovník prochází po klíčích (na kořeni přeskočí `_meta`), seznam po indexech a řetězec zapíše pod tečkovou cestu s indexy do slovníku vlastníka. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_texty`) na ř. 66.

## Modul 2: `test_statistiky_filtry_2026_09_2x.py`

**Zdroj:** `backend/tests/test_statistiky_filtry_2026_09_2x.py`

Serverový modul V3-C (audit 23. 9., realizace 26. 9. 2026) hlídá obrazovku Statistiky v mobilu: endpointy [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a) (`/api/v1/statistics/cgm-stats`) a [`get_daily_tir`](../backend/statistiky-cgm-api.md#symbol-992e69a666b810b2) (`/api/v1/statistics/daily-tir`) podle docstringu dřív do TIR, GMI, CV a průměru braly smazané hodnoty, body z budoucnosti, zdroj `mock` a oba senzory naráz. Případy vkládají řádky `GlucoseReading` hromadným `insert` přes helpery [`_radky`](#symbol-45b68ad3bd83334d) a [`_vloz`](#symbol-d68412ca5bfa9832) a volají endpointy přes testovacího klienta; dva případy hlídají [`get_stress_cgm`](../backend/statistiky-cgm-api.md#symbol-693f19f61fd9c316) a meze, na které spoléhá mobil (M31, i [`get_iob_cgm_overlay`](../backend/statistiky-cgm-api.md#symbol-f6cb9da4d6b5cb60)). Modul má `pytestmark = pytest.mark.db`. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Docstring označuje ⭐ případy, které na kódu před opravou spadly; to je historické tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-4417dbcd2eaa3abc"></a>
#### 1. Smazaná hodnota nesnižuje TIR

**ID:** `SYMBOL-4417dbcd2eaa3abc` · **Funkce:** `73–97` · **Původní název:** `test_smazana_hodnota_nesnizuje_tir`

**Příprava:** Helper [`_okno_12h`](#symbol-2ab5dd52bfda8521) dá 12h okno končící minutu před „teď“; přes [`_radky`](#symbol-45b68ad3bd83334d) a [`_vloz`](#symbol-d68412ca5bfa9832) se vloží 144 čtení Dexcomu 6,0 po 5 min a 20 smazaných (`is_deleted`) hodnot 2,0.

**Požadovaný assert contract:** Souhrn za 1 den vrátí HTTP 200, `total_readings` 144, `tbr1_percent` 0,0 a `tir_percent` 100,0; denní TIR za 7 dní vrátí 200 a součet `reading_count` 144.

**Meze:** Docstring uvádí hodnoty před opravou (TBR1 asi 12 %, TIR asi 88 %); zde se nespouštělo. GMI a CV se nekontrolují. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-48e78e64c0e91da7"></a>
#### 2. Bod z budoucnosti se nezapočte

**ID:** `SYMBOL-48e78e64c0e91da7` · **Funkce:** `104–120` · **Původní název:** `test_budouci_bod_se_nezapocte`

**Příprava:** Helper [`_okno_12h`](#symbol-2ab5dd52bfda8521) dá 12h okno končící minutu před „teď“; 144 čtení Dexcomu 6,0 a dále hodnoty 2,5 od +2 h do +3 h po „teď“.

**Požadovaný assert contract:** `total_readings` je 144 a `tbr1_percent` 0,0; součet `reading_count` denního TIR je 144.

**Meze:** Stavový kód se nekontroluje (čte se rovnou JSON). Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-069194248f79d52f"></a>
#### 3. Zdroj `mock` se nezapočte

**ID:** `SYMBOL-069194248f79d52f` · **Funkce:** `123–134` · **Původní název:** `test_mock_se_nezapocte`

**Příprava:** Helper [`_okno_12h`](#symbol-2ab5dd52bfda8521) dá 12h okno končící minutu před „teď“; 144 čtení Dexcomu 6,0 a 10 čtení zdroje `mock` s hodnotou 20,0.

**Požadovaný assert contract:** `total_readings` je 144 a `tar2_percent` 0,0.

**Meze:** Denní TIR se zde nekontroluje. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-7adcf6d7fd5767ae"></a>
#### 4. Souběh Libre a Dexcomu dá jeden zdroj

**ID:** `SYMBOL-7adcf6d7fd5767ae` · **Funkce:** `141–164` · **Původní název:** `test_soubeh_libre_a_dexcom_jeden_zdroj`

**Příprava:** Helper [`_okno_12h`](#symbol-2ab5dd52bfda8521) dá 12h okno končící minutu před „teď“; 12 h souběžně Dexcom 6,0 po 5 min a Libre 12,0 po 1 min (`krok_min=1`).

**Požadovaný assert contract:** `total_readings` je 144 nebo 720, `tir_percent` 0,0 nebo 100,0 a součet `reading_count` denního TIR se rovná `total_readings`.

**Meze:** Docstring: který senzor vyhraje, rozhoduje arbitráž reportu; test tvrdí jen, že čísla patří jednomu senzoru. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-c08e352ee3cad238"></a>
#### 5. Výměna senzoru bez souběhu nic neztratí

**ID:** `SYMBOL-c08e352ee3cad238` · **Funkce:** `167–182` · **Původní název:** `test_vymena_senzoru_bez_soubehu_nic_neztrati`

**Příprava:** Bez helperu okna: Libre 5,0 po 1 min od −24 h do −12 h a Dexcom 8,0 po 5 min od −12 h do minuty před „teď“.

**Požadovaný assert contract:** Souhrn za 2 dny má `total_readings` 864 (720 + 144).

**Meze:** Docstring: pojistka arbitráže, která podle autora už před opravou procházela. Ostatní metriky se nekontrolují. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-ca715d423e9cfc50"></a>
#### 6. Stres se nepáruje se smazanou ani budoucí glykémií

**ID:** `SYMBOL-ca715d423e9cfc50` · **Funkce:** `185–209` · **Původní název:** `test_stres_nepari_se_smazanou_ani_budouci_glykemii`

**Příprava:** Dva řádky `GarminRealtimeReading` (stres 80 v −2 h, stres 90 v +2 h, `db.add_all`) a přes [`_vloz`](#symbol-d68412ca5bfa9832) smazaná glykémie 2,0 ve stejném čase −2 h a nesmazaná 2,2 v +2 h.

**Požadovaný assert contract:** `/api/v1/statistics/stress-cgm?days=1` vrátí HTTP 200 a prázdný seznam.

**Meze:** Kontroluje jen prázdný výsledek, ne párování platných bodů. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-13710ce3b2d6abed"></a>
#### 7. Meze, které drží mobil

**ID:** `SYMBOL-13710ce3b2d6abed` · **Funkce:** `220–226` · **Dekorátor:** ř. 216–219 · **Původní název:** `test_meze_ktere_drzi_mobil`

**Příprava:** Parametrizace `url`, `ok`, `prilis`: překryv IOB a CGM (`hours=` 168 a 169) a stres (`days=` 30 a 31).

**Požadovaný assert contract:** Na hodnotě `ok` vrátí endpoint HTTP 200, na `prilis` 422.

**Meze:** Kontrakt mezí pro mobil (docstring: `StatisticsService.maxIobCgmHours` 168, `maxStressDays` 30); obsah odpovědi se nekontroluje. Fixture `test_user` ani `db` nežádá. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-statistiky-filtry-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_statistiky_filtry_2026_09_2x.py` · **Umístění:** `1–227` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring V3-C s popisem čtyř chyb statistik (C15) a kontraktu mezí M31. Importuje `insert` ze SQLAlchemy a model `GlucoseReading`; konstanty `_STATS` a `_DAILY` jsou cesty endpointů. `pytestmark = pytest.mark.db` na ř. 35.

<a id="symbol-45b68ad3bd83334d"></a>
#### `_radky`

**ID:** `SYMBOL-45b68ad3bd83334d` · **Umístění:** `41–52` · **Role:** pomocná definice

Vstupy `user_id`, `source`, `value`, `start`, `end` a klíčové `krok_min` (výchozí 5), `klic` (výchozí „r“), `is_deleted` (výchozí `False`). Vrátí seznam slovníků čtení od `start` (včetně) do `end` (bez) s krokem `krok_min` minut, `is_calibration` `False` a klíčem idempotence `{klic}-{source}-{i}`. Podle výskytu jména ve zdroji ho používá 5 ze 7 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-d68412ca5bfa9832"></a>
#### `_vloz`

**ID:** `SYMBOL-d68412ca5bfa9832` · **Umístění:** `55–58` · **Role:** pomocná definice

Asynchronní; vstupy `db` a `radky`. Neprázdný seznam vloží jedním `insert(GlucoseReading)` a pak vždy zavolá `flush`. Podle výskytu jména ve zdroji ho používá 6 ze 7 případů modulu (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-2ab5dd52bfda8521"></a>
#### `_okno_12h`

**ID:** `SYMBOL-2ab5dd52bfda8521` · **Umístění:** `61–66` · **Role:** pomocná definice

Bez vstupu. Vrátí dvojici (začátek, konec) 12h okna; konec je minutu před aktuálním časem UTC (komentář: aby se poslední čtení nedostalo za „teď“ endpointu). Podle výskytu jména ve zdroji ho používají 4 ze 7 případů modulu (č. 1, 2, 3, 4).

## Modul 3: `test_storage_health_2026_08.py`

**Zdroj:** `backend/tests/test_storage_health_2026_08.py`

Serverový modul ze 4. 8. 2026 podle docstringu vznikl z provozní události, kdy adresář `/app/data` nebyl zapisovatelný a nikdo se to nedozvěděl (cache reportu se neukládala, nešly by nahrát lékařské dokumenty). Případy volají modul `utils.storage_health` (alias `sh`): [`check_upload_dir`](../backend/zivotni-cyklus.md#symbol-06efc324717e9695), [`probe_upload_dir_sync`](../backend/zivotni-cyklus.md#symbol-1248fbb08be4db1e), [`public_status`](../backend/zivotni-cyklus.md#symbol-15e62a8dc0cf4956), [`ops_status`](../backend/zivotni-cyklus.md#symbol-5315494bf993e78d) a [`last_result`](../backend/zivotni-cyklus.md#symbol-ec40f29c350a6d90); cestu nahrávání přesměrují helperem [`_point_upload_dir`](#symbol-4fc990b3189eddf8) do dočasného adresáře `tmp_path`. Automatická fixture [`_clean_state`](#symbol-414a620f349fe6f8) volá před a po případu [`reset_for_tests`](../backend/zivotni-cyklus.md#symbol-d7ff8eeaf104a8d0). Žádný případ jménem nežádá fixture z `backend/tests/conftest.py` (přijatá reference W2-01). Asynchronní případy mají dekorátor `pytest.mark.asyncio`. Databázi ani HTTP klienta případy nepoužívají.

### Dohledatelné test cases

<a id="symbol-a32e9d4b90343a1c"></a>
#### 1. Zapisovatelný adresář hlásí `ok` a nic po sobě nenechá

**ID:** `SYMBOL-a32e9d4b90343a1c` · **Funkce:** `52–62` · **Dekorátor:** ř. 51 · **Původní název:** `test_writable_dir_reports_ok_and_leaves_nothing_behind`

**Příprava:** Helper [`_point_upload_dir`](#symbol-4fc990b3189eddf8) nastaví `settings.upload_dir` na `tmp_path/uploads`; `check_upload_dir(force=True, at_startup=True)`.

**Požadovaný assert contract:** `state` je `STATE_OK`, `writable` `True`, `checked_at` vyplněné, `error_type` `None`; adresář existuje a je prázdný (zkušební soubor se uklidil).

**Meze:** Neověřuje obsah zkušebního zápisu. Vazba: bez CALC karty (případ kontroluje stav zapisovatelnosti úložiště a jeho projekce, ne výpočet).

<a id="symbol-91e1967cd4421d50"></a>
#### 2. Sonda opravdu otevírá soubor, nejen kontroluje práva

**ID:** `SYMBOL-91e1967cd4421d50` · **Funkce:** `66–87` · **Dekorátor:** ř. 65 · **Původní název:** `test_probe_is_a_real_write_not_just_an_os_access_check`

**Příprava:** Helper [`_point_upload_dir`](#symbol-4fc990b3189eddf8) nastaví `settings.upload_dir` na `tmp_path/uploads`; `os.open` nahradí vnořená funkce [`test_probe_is_a_real_write_not_just_an_os_access_check.spy_open`](#symbol-9ccf32851c4ac835), která zaznamená cesty s prefixem `sh._PROBE_PREFIX` a volání předá skutečnému `os.open`; `check_upload_dir(force=True)`.

**Požadovaný assert contract:** `state` je `STATE_OK` a seznam zaznamenaných cest není prázdný (aspoň jedno `os.open` zkušebního souboru).

**Meze:** Docstring tvrdí, že test hlídá vytvoření souboru i zpětné přečtení obsahu; kód sleduje jen volání `os.open` s prefixem sondy a celkový stav `ok`; zpětné čtení obsahu samo nesleduje (pokrývá ho nanejvýš nepřímo výsledný stav `ok` celé sondy). Platí kód (FIND-D3-1820). Vazba: bez CALC karty (případ kontroluje stav zapisovatelnosti úložiště a jeho projekce, ne výpočet).

<a id="symbol-3d0ac4a7a5bc409e"></a>
#### 3. Nesouhlas zpětně přečtených dat je chyba

**ID:** `SYMBOL-3d0ac4a7a5bc409e` · **Funkce:** `90–99` · **Původní název:** `test_readback_mismatch_is_treated_as_failure`

**Příprava:** Helper [`_point_upload_dir`](#symbol-4fc990b3189eddf8) nastaví `settings.upload_dir` na `tmp_path/uploads`; `Path.read_bytes` nahradí lambda vracející jiné bajty; synchronní `probe_upload_dir_sync()`.

**Požadovaný assert contract:** `state` je `STATE_ERROR` a `stage` `verify`.

**Meze:** Synchronní případ; ostatní pole výsledku se nekontrolují. Vazba: bez CALC karty (případ kontroluje stav zapisovatelnosti úložiště a jeho projekce, ne výpočet).

<a id="symbol-6fcc61686252b19c"></a>
#### 4. Nezapisovatelný adresář hlásí chybu, ale nevyhodí výjimku

**ID:** `SYMBOL-6fcc61686252b19c` · **Funkce:** `106–119` · **Dekorátor:** ř. 105 · **Původní název:** `test_unwritable_dir_reports_error_but_never_raises`

**Příprava:** V `tmp_path` vznikne soubor `not-a-dir` a [`_point_upload_dir`](#symbol-4fc990b3189eddf8) nasměruje nahrávání do `not-a-dir/uploads` (adresář nejde vytvořit); `check_upload_dir(force=True, at_startup=True)`.

**Požadovaný assert contract:** Volání nevyhodí; `state` je `STATE_ERROR`, `writable` `False`, `stage` `mkdir` a `error_type` je vyplněný.

**Meze:** Docstring: přesně incident ze 4. 8. 2026, fail-loud, ne fail-stop. Start aplikace se zde nespouští. Vazba: bez CALC karty (případ kontroluje stav zapisovatelnosti úložiště a jeho projekce, ne výpočet).

<a id="symbol-d512096075d2e148"></a>
#### 5. Rozbité úložiště je vidět v projekcích zdraví

**ID:** `SYMBOL-d512096075d2e148` · **Funkce:** `123–138` · **Dekorátor:** ř. 122 · **Původní název:** `test_broken_storage_is_visible_in_health_projections`

**Příprava:** V `tmp_path` vznikne soubor `not-a-dir` a [`_point_upload_dir`](#symbol-4fc990b3189eddf8) nasměruje nahrávání do `not-a-dir/uploads` (adresář nejde vytvořit); `check_upload_dir(force=True)`.

**Požadovaný assert contract:** `public_status()` je přesně `{"status": STATE_ERROR}`; `ops_status()` má `state` `STATE_ERROR`, `writable` `False` a přesně klíče `state`, `writable`, `checked_at`, `stage`, `error_type`; jeho `repr` neobsahuje cestu `tmp_path` ani `not-a-dir`.

**Meze:** Projekce volá přímo, ne přes endpoint `/api/health` (komentáře ho jen zmiňují). Vazba: bez CALC karty (případ kontroluje stav zapisovatelnosti úložiště a jeho projekce, ne výpočet).

<a id="symbol-c0dbf00f6eb5f804"></a>
#### 6. Pád sondy dá `unknown` a nepropaguje se

**ID:** `SYMBOL-c0dbf00f6eb5f804` · **Funkce:** `142–152` · **Dekorátor:** ř. 141 · **Původní název:** `test_probe_crash_degrades_to_unknown_and_does_not_propagate`

**Příprava:** `sh.probe_upload_dir_sync` nahradí vnořená funkce [`test_probe_crash_degrades_to_unknown_and_does_not_propagate.boom`](#symbol-74a16f811ffc299e) (vyhodí `RuntimeError`); `check_upload_dir(force=True)`.

**Požadovaný assert contract:** Volání nevyhodí a `state` je `STATE_UNKNOWN`.

**Meze:** Cesta nahrávání se nemění (helper nevolá). Vazba: bez CALC karty (případ kontroluje stav zapisovatelnosti úložiště a jeho projekce, ne výpočet).

<a id="symbol-a9f18d38c512cba6"></a>
#### 7. Chyba se loguje na úrovni ERROR s návodem

**ID:** `SYMBOL-a9f18d38c512cba6` · **Funkce:** `156–173` · **Dekorátor:** ř. 155 · **Původní název:** `test_error_is_logged_loudly_with_remediation`

**Příprava:** V `tmp_path` vznikne soubor `not-a-dir` a [`_point_upload_dir`](#symbol-4fc990b3189eddf8) nasměruje nahrávání do `not-a-dir/uploads` (adresář nejde vytvořit); `sh.logger.error` nahradí lambda, která volání ukládá do seznamu, `sh.logger.info` lambda bez účinku; `check_upload_dir(force=True, at_startup=True)`.

**Požadovaný assert contract:** Aspoň jedno volání `error`; první má událost `storage.upload_dir.not_writable` a pole `path`, `remediation` a `impact` neprázdná a `at_startup` `True`.

**Meze:** Docstring: ERROR úroveň z něj přes telemetrii udělá řádek v `app_error_log`; to se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje stav zapisovatelnosti úložiště a jeho projekce, ne výpočet).

<a id="symbol-d1c7d58c8edabfd2"></a>
#### 8. Výsledek se mezi kontrolami cachuje, `force` měří vždy

**ID:** `SYMBOL-d1c7d58c8edabfd2` · **Funkce:** `180–198` · **Dekorátor:** ř. 179 · **Původní název:** `test_result_is_cached_between_checks_but_force_always_measures`

**Příprava:** Helper [`_point_upload_dir`](#symbol-4fc990b3189eddf8) nastaví `settings.upload_dir` na `tmp_path/uploads`; `sh.probe_upload_dir_sync` obalí vnořená funkce [`test_result_is_cached_between_checks_but_force_always_measures.counting`](#symbol-40cc6c17d63a072d), která počítá volání a předá skutečné sondě; čtyři volání `check_upload_dir`: s `force=True`, bez argumentu, s `max_age_seconds=0` a znovu s `force=True`.

**Požadovaný assert contract:** Sonda proběhla přesně třikrát (druhé volání vzalo výsledek z cache).

**Meze:** Délku platnosti cache v sekundách nekontroluje. Vazba: bez CALC karty (případ kontroluje stav zapisovatelnosti úložiště a jeho projekce, ne výpočet).

<a id="symbol-cd9717c594537dbe"></a>
#### 9. Poslední výsledek před první kontrolou je `unknown`

**ID:** `SYMBOL-cd9717c594537dbe` · **Funkce:** `201–205` · **Původní název:** `test_last_result_does_no_io_before_any_check`

**Příprava:** Bez vlastní přípravy; stav předem vynuluje automatická fixture modulu `_clean_state`. Synchronní.

**Požadovaný assert contract:** `last_result()["state"]` je `STATE_UNKNOWN` a `public_status()` je `{"status": STATE_UNKNOWN}`.

**Meze:** Že se při tom nedělá I/O (název), se nesleduje. Vazba: bez CALC karty (případ kontroluje stav zapisovatelnosti úložiště a jeho projekce, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-storage-health-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_storage_health_2026_08.py` · **Umístění:** `1–205` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (bez diakritiky) s popisem události ze 4. 8. 2026 a s návodem ke spuštění s `--noconftest`. Importuje `os`, `Path`, `pytest`, `settings` z `config` a `utils.storage_health` jako `sh`.

<a id="symbol-414a620f349fe6f8"></a>
#### `_clean_state`

**ID:** `SYMBOL-414a620f349fe6f8` · **Umístění:** `38–41` · **Role:** pomocná definice

Fixture s `autouse=True` (běží automaticky kolem případů modulu, jménem ji žádný případ nežádá): před `yield` i po něm zavolá [`reset_for_tests`](../backend/zivotni-cyklus.md#symbol-d7ff8eeaf104a8d0).

<a id="symbol-4fc990b3189eddf8"></a>
#### `_point_upload_dir`

**ID:** `SYMBOL-4fc990b3189eddf8` · **Umístění:** `44–45` · **Role:** pomocná definice

Vstupy `monkeypatch` a `path`. Přes `monkeypatch.setattr` nastaví `settings.upload_dir` na textovou podobu `path` (`raising=False`). Podle výskytu jména ve zdroji ho používá 7 z 9 případů modulu (č. 1, 2, 3, 4, 5, 7, 8).

<a id="symbol-9ccf32851c4ac835"></a>
#### `test_probe_is_a_real_write_not_just_an_os_access_check.spy_open` (vnořená funkce)

**ID:** `SYMBOL-9ccf32851c4ac835` · **Umístění:** `78–81` · **Role:** pomocná definice · **Vlastník:** [případ 3.2 `test_probe_is_a_real_write_not_just_an_os_access_check`](#symbol-91e1967cd4421d50)

Vnořená funkce případu: náhrada `os.open`; když cesta obsahuje `sh._PROBE_PREFIX`, přidá ji do seznamu `seen`, a vždy zavolá původní `os.open` se stejnými argumenty. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 83.

<a id="symbol-74a16f811ffc299e"></a>
#### `test_probe_crash_degrades_to_unknown_and_does_not_propagate.boom` (vnořená funkce)

**ID:** `SYMBOL-74a16f811ffc299e` · **Umístění:** `145–146` · **Role:** pomocná definice · **Vlastník:** [případ 3.6 `test_probe_crash_degrades_to_unknown_and_does_not_propagate`](#symbol-c0dbf00f6eb5f804)

Vnořená funkce případu: bez vstupu vyhodí `RuntimeError` („rozbity probe“). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 148.

<a id="symbol-40cc6c17d63a072d"></a>
#### `test_result_is_cached_between_checks_but_force_always_measures.counting` (vnořená funkce)

**ID:** `SYMBOL-40cc6c17d63a072d` · **Umístění:** `187–189` · **Role:** pomocná definice · **Vlastník:** [případ 3.8 `test_result_is_cached_between_checks_but_force_always_measures`](#symbol-d1c7d58c8edabfd2)

Vnořená funkce případu: zvýší čítač `probes["n"]` a vrátí výsledek původní sondy `real()`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 8) na ř. 191.

## Modul 4: `test_study_mode.py`

**Zdroj:** `backend/tests/test_study_mode.py`

Serverový modul studijního režimu (registrace jen se zvacím kódem) podle docstringu ověřuje zavřenou veřejnou registraci (404), registraci ve studijním režimu jen s platným jednorázovým kódem (403 bez kódu, se špatným a s použitým), tvorbu kódů jen správcem, konfigurační pojistku a izolaci studijních účtů; `consent_enforced` u studie zůstává vypnuté. Případy volají [`register`](../backend/autentizace.md#symbol-dcc0f100c12f9aef) (`/api/v1/auth/register`), [`create_study_invite`](../backend/autentizace.md#symbol-72b2184c5ed80ae8) (`/api/v1/auth/study/invite`), [`login`](../backend/autentizace.md#symbol-ec13ff3dc5a35d5e) a [`me`](../backend/autentizace.md#symbol-146fb5c7f887769a) přes testovacího klienta, službu [`create_invite`](../backend/autentizace.md#symbol-7619e6372a038c93) přímo a konstruktor [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e) (pojistka [`Settings._guard_registration_requires_consent`](../backend/zivotni-cyklus.md#symbol-6a8df9256ad52aab)). Přepínače `study_mode` a `enable_registration` mění `monkeypatch` na `settings`. Testovací heslo je konstanta `_PW` na úrovni modulu (hodnota se neopisuje). Automatická fixture [`_reset_rate_limit`](#symbol-26953baca331e035) čistí paměť omezení četnosti. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `pytest.mark.asyncio`. Fixture [`_server_uz_ma_ucet`](#novy-symbol-test-study-mode-server-uz-ma-ucet) (od VV-R1 B, 28. 10. 2026) není ve zmrazeném inventáři; má níže popis bez ID. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-d0d62f2850ed540e"></a>
#### 1. Studijní režim a veřejná registrace se vylučují

**ID:** `SYMBOL-d0d62f2850ed540e` · **Funkce:** `67–79` · **Zmrazený rozsah (historie):** `52–64` · **Původní název:** `test_config_guard_study_public_mutually_exclusive`

**Příprava:** Synchronní; přímé konstrukce `Settings(environment="development", …)` bez aplikace.

**Požadovaný assert contract:** Kombinace `study_mode=True`, `enable_registration=True`, `consent_enforced=True` vyhodí výjimku; `study_mode=True` s `consent_enforced=False` projde; `enable_registration=True` s `consent_enforced=False` vyhodí výjimku.

**Meze:** Typ výjimky se nezužuje (`pytest.raises(Exception)`). Ostatní pole konfigurace přebírají výchozí hodnoty a prostředí. Vazba: bez CALC karty (případ kontroluje registraci se zvacím kódem a oprávnění, ne výpočet).

<a id="symbol-ae115d23b4068886"></a>
#### 2. Obě cesty vypnuté vrátí 404

**ID:** `SYMBOL-ae115d23b4068886` · **Funkce:** `85–95` · **Dekorátor:** ř. 84 · **Zmrazený rozsah (historie):** `70–80` · **Původní název:** `test_register_404_when_all_off`

**Příprava:** Fixture [`_server_uz_ma_ucet`](#novy-symbol-test-study-mode-server-uz-ma-ucet) založí existující účet; `enable_registration` i `study_mode` na `False`; registrace s e-mailem z helperu [`_email`](#symbol-7c163943a8ea3c78) a heslem `_PW`.

**Požadovaný assert contract:** HTTP 404.

**Meze:** Docstring: příznaky se pinují, protože produkční kontejner běží se `STUDY_MODE=true`. Že účet nevznikl, se nekontroluje. Vazba: bez CALC karty (případ kontroluje registraci se zvacím kódem a oprávnění, ne výpočet).

<a id="symbol-a7c986da715218a6"></a>
#### 3. Studijní registrace bez platného kódu vrátí 403

**ID:** `SYMBOL-a7c986da715218a6` · **Funkce:** `101–112` · **Dekorátor:** ř. 100 · **Zmrazený rozsah (historie):** `86–97` · **Původní název:** `test_study_register_requires_valid_invite`

**Příprava:** Fixture [`_server_uz_ma_ucet`](#novy-symbol-test-study-mode-server-uz-ma-ucet); `study_mode` na `True`; dvě registrace s e-mailem z [`_email`](#symbol-7c163943a8ea3c78): bez kódu a s neplatným kódem.

**Požadovaný assert contract:** Obě odpovědi HTTP 403.

**Meze:** Docstring uvádí „žádný účet“; počet účtů se nekontroluje. Vazba: bez CALC karty (případ kontroluje registraci se zvacím kódem a oprávnění, ne výpočet).

<a id="symbol-147997609b6ba423"></a>
#### 4. Platný kód projde jednou

**ID:** `SYMBOL-147997609b6ba423` · **Funkce:** `116–141` · **Dekorátor:** ř. 115 · **Zmrazený rozsah (historie):** `101–126` · **Původní název:** `test_study_register_with_valid_invite_single_use`

**Příprava:** `study_mode` na `True`; [`create_invite`](../backend/autentizace.md#symbol-7619e6372a038c93) vytvoří kód s poznámkou `P01` (`created_by=None`), `flush`; registrace s e-mailem z [`_email`](#symbol-7c163943a8ea3c78) a kódem; druhá registrace jiným e-mailem se stejným kódem.

**Požadovaný assert contract:** První odpověď HTTP 202; účet podle e-mailu existuje, není správce a má `created_via` `study_invite`; druhé použití kódu HTTP 403.

**Meze:** Fixture `_server_uz_ma_ucet` nežádá. Vazba: bez CALC karty (případ kontroluje registraci se zvacím kódem a oprávnění, ne výpočet).

<a id="symbol-8f74fa31978972ea"></a>
#### 5. Kódy tvoří jen správce a jen ve studijním režimu

**ID:** `SYMBOL-8f74fa31978972ea` · **Funkce:** `147–162` · **Dekorátor:** ř. 146 · **Zmrazený rozsah (historie):** `132–147` · **Původní název:** `test_study_invite_admin_only`

**Příprava:** Fixture [`admin_user`](#symbol-b78ffef6617636b9) a [`user_a_nonadmin`](#symbol-e0c1ba6b6bc1907b); `study_mode` na `True`; přihlášení obou přes helper [`_login`](#symbol-1d702ff9af27d7be).

**Požadovaný assert contract:** Běžný uživatel dostane HTTP 403; správce HTTP 200 a v JSON neprázdný `code`; po vypnutí `study_mode` dostane i správce HTTP 404.

**Meze:** Formát a jednorázovost kódu se zde nekontrolují. Vazba: bez CALC karty (případ kontroluje registraci se zvacím kódem a oprávnění, ne výpočet).

<a id="symbol-ebea0f52c9a7bbd4"></a>
#### 6. Studijní účty se navzájem nevidí

**ID:** `SYMBOL-ebea0f52c9a7bbd4` · **Funkce:** `179–200` · **Dekorátor:** ř. 178 · **Zmrazený rozsah (historie):** `164–185` · **Původní název:** `test_study_accounts_isolated`

**Příprava:** `study_mode` na `True`; pro dva e-maily z [`_email`](#symbol-7c163943a8ea3c78) vytvoří [`create_invite`](../backend/autentizace.md#symbol-7619e6372a038c93) po jednom kódu a proběhne registrace; oba se přihlásí přes [`_login`](#symbol-1d702ff9af27d7be) a zavolají `/api/v1/auth/me`.

**Požadovaný assert contract:** Obě registrace HTTP 202; `/me` vrátí každému jeho vlastní e-mail a `id` se liší.

**Meze:** Izolace se ověřuje jen přes `/me`, ne přes data jiných endpointů. Vazba: bez CALC karty (případ kontroluje registraci se zvacím kódem a oprávnění, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-study-mode"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_study_mode.py` · **Umístění:** `1–200` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring s pěti body ověření. Importuje `uuid`, `pytest`, `pytest_asyncio`, `settings`, model `User` a `hash_password`; na ř. 18 je konstanta testovacího hesla `_PW` (komentář: projde pravidly hesla).

<a id="symbol-26953baca331e035"></a>
#### `_reset_rate_limit`

**ID:** `SYMBOL-26953baca331e035` · **Umístění:** `22–26` · **Role:** pomocná definice

Fixture s `autouse=True` (jménem ji žádný případ nežádá): importuje `middleware.rate_limit` a před `yield` i po něm vyprázdní `_buckets`.

<a id="symbol-b78ffef6617636b9"></a>
#### `admin_user`

**ID:** `SYMBOL-b78ffef6617636b9` · **Umístění:** `45–52` · **Zmrazený rozsah (historie):** `30–37` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`), žádá [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Přidá aktivního správce s testovacím e-mailem, jménem `study_admin` a otiskem hesla `_PW`, provede `flush` a vrátí ho. Jménem nebo přes `usefixtures` ji žádá 1 ze 6 případů modulu (č. 5).

<a id="symbol-1d702ff9af27d7be"></a>
#### `_login`

**ID:** `SYMBOL-1d702ff9af27d7be` · **Umístění:** `55–58` · **Zmrazený rozsah (historie):** `40–43` · **Role:** pomocná definice

Asynchronní; vstupy `client` a `email`. Pošle přihlášení s heslem `_PW`, ověří HTTP 200 a vrátí hlavičku `Authorization` s nosičem `access_token`. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 5, 6).

<a id="symbol-7c163943a8ea3c78"></a>
#### `_email`

**ID:** `SYMBOL-7c163943a8ea3c78` · **Umístění:** `61–62` · **Zmrazený rozsah (historie):** `46–47` · **Role:** pomocná definice

Bez vstupu; vrátí náhodný testovací e-mail s předponou `p_` a deseti hexadecimálními znaky z `uuid4`. Podle výskytu jména ve zdroji ho používají 4 ze 6 případů modulu (č. 2, 3, 4, 6).

<a id="symbol-e0c1ba6b6bc1907b"></a>
#### `user_a_nonadmin`

**ID:** `SYMBOL-e0c1ba6b6bc1907b` · **Umístění:** `166–173` · **Zmrazený rozsah (historie):** `151–158` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`), žádá [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), definovaná až za případem, který ji žádá. Přidá aktivního uživatele bez práv správce (jméno `study_nonadmin`, heslo `_PW`), provede `flush` a vrátí ho. Jménem nebo přes `usefixtures` ji žádá 1 ze 6 případů modulu (č. 5).

<a id="novy-symbol-test-study-mode-server-uz-ma-ucet"></a>
#### Nový symbol mimo zmrazený inventář: `_server_uz_ma_ucet`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `30–41` · **Původní název:** `_server_uz_ma_ucet`

Asynchronní fixture (`pytest_asyncio.fixture`, dekorátor na ř. 29) od VV-R1 B (28. 10. 2026), žádá [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Docstring: na prázdném serveru je první účet správce (rozhodnutí majitele), proto testy registrace na serveru, kde účet už je, předem založí jeden existující účet. Přidá aktivního správce s testovacím e-mailem, jménem `existujici_ucet` a otiskem jiného testovacího hesla (hodnoty se neopisují) a provede `flush`. Jménem ji žádají případy 2 a 3 (strojově z argumentů). Symbol není ve zmrazeném inventáři a na této stránce má jen popis.

## Modul 5: `test_study_summary.py`

**Zdroj:** `backend/tests/test_study_summary.py`

Serverový modul s osmi akceptačními testy dohledového endpointu `GET /api/internal/admin-dashboard/v1/study/summary` (router [`study_summary`](../dohled/router-a-obalka.md#symbol-0241b66db8330c39), služba [`get_study_summary`](../dohled/server-souhlasy-studie.md#symbol-560a54a7d2d806ae)) podle kontraktu `docs/admin/KONTRAKT-POZADAVEK-STUDIE-SUMMARY` (dokument se zde nečetl). Podle docstringu se počítají jen účty s `created_via` `study_invite`; ostatní účty do agregátů nevstupují. Případy se přihlásí helperem [`_login`](#symbol-793decdf4e9cd77b) a volají endpoint přes testovacího klienta s hlavičkou servisního klíče z helperu [`_svc`](#symbol-f30d6c1f8b3910e2). Automatické fixture [`_set_service_key`](#symbol-225506dc1fbadf0d) a [`_reset_rate_limit`](#symbol-abfcb2b60811a5d7) nastaví známý servisní klíč (konstanta `_SVC_KEY`, hodnota se neopisuje) a čistí omezení četnosti. Množiny povolených klíčů jsou konstanty `_ENVELOPE_KEYS`, `_ACCOUNT_KEYS` a `_POINT_KEYS`. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-bcd5ffbcdb552804"></a>
#### 1. Běžný uživatel dostane 403

**ID:** `SYMBOL-bcd5ffbcdb552804` · **Funkce:** `120–123` · **Dekorátor:** ř. 119 · **Původní název:** `test_1_non_admin_forbidden`

**Příprava:** Fixture [`nonadmin_user`](#symbol-a0bf79c30eac1d29); přihlášení přes [`_login`](#symbol-793decdf4e9cd77b) a `GET` s platným servisním klíčem z [`_svc`](#symbol-f30d6c1f8b3910e2).

**Požadovaný assert contract:** HTTP 403.

**Meze:** Obsah odpovědi se nekontroluje. Vazba: bez CALC karty (případ kontroluje přístup, tvar a soukromí agregátu účtů studie, ne výpočet).

<a id="symbol-0ed4c22fa56c9db2"></a>
#### 2. Chybějící nebo špatný servisní klíč

**ID:** `SYMBOL-0ed4c22fa56c9db2` · **Funkce:** `128–133` · **Dekorátor:** ř. 127 · **Původní název:** `test_2_missing_or_bad_service_key`

**Příprava:** Fixture [`admin_user`](#symbol-174ae46b77fd99dc); přihlášení přes [`_login`](#symbol-793decdf4e9cd77b); `GET` bez servisního klíče a se špatným klíčem.

**Požadovaný assert contract:** Obě odpovědi HTTP 401 nebo 403.

**Meze:** Nerozlišuje 401 a 403. Vazba: bez CALC karty (případ kontroluje přístup, tvar a soukromí agregátu účtů studie, ne výpočet).

<a id="symbol-50a983af9568d5ae"></a>
#### 3. Jen povolená pole

**ID:** `SYMBOL-50a983af9568d5ae` · **Funkce:** `138–151` · **Dekorátor:** ř. 137 · **Původní název:** `test_3_only_allowed_fields`

**Příprava:** Fixture [`admin_user`](#symbol-174ae46b77fd99dc) a [`study_users`](#symbol-a44157ae6d62917f); přihlášení správce přes [`_login`](#symbol-793decdf4e9cd77b) a `GET` s hlavičkami z [`_svc`](#symbol-f30d6c1f8b3910e2).

**Požadovaný assert contract:** HTTP 200; klíče obálky jsou přesně `_ENVELOPE_KEYS`, `schema_version` `admin-dashboard-api-v1`, `state` `ok`, `source_kind` `runtime`; `data` má přesně `accounts` a `registrations_series`, účty přesně `_ACCOUNT_KEYS` a body řady přesně `_POINT_KEYS`.

**Meze:** Hodnoty polí kontrolují další případy. Vazba: bez CALC karty (případ kontroluje přístup, tvar a soukromí agregátu účtů studie, ne výpočet).

<a id="symbol-6c39cdc7c39223bd"></a>
#### 4. Aktivní a neaktivní dají celkem

**ID:** `SYMBOL-6c39cdc7c39223bd` · **Funkce:** `156–164` · **Dekorátor:** ř. 155 · **Původní název:** `test_4_active_inactive_sum`

**Příprava:** Fixture [`admin_user`](#symbol-174ae46b77fd99dc) a [`study_users`](#symbol-a44157ae6d62917f); přihlášení správce přes [`_login`](#symbol-793decdf4e9cd77b) a `GET` s hlavičkami z [`_svc`](#symbol-f30d6c1f8b3910e2).

**Požadovaný assert contract:** `total`, `active` a `inactive` odpovídají slovníku z fixture (5, 4, 1), `active + inactive == total` a `active_last_7d` je `None`.

**Meze:** Stavový kód se nekontroluje. Ne-studijní účet z fixture se nezapočte jen tím, že `total` je 5. Vazba: bez CALC karty (případ kontroluje přístup, tvar a soukromí agregátu účtů studie, ne výpočet).

<a id="symbol-38e84b511081d5e4"></a>
#### 5. Řada je kumulativní a vzestupná

**ID:** `SYMBOL-38e84b511081d5e4` · **Funkce:** `169–183` · **Dekorátor:** ř. 168 · **Původní název:** `test_5_series_cumulative_and_ascending`

**Příprava:** Fixture [`admin_user`](#symbol-174ae46b77fd99dc) a [`study_users`](#symbol-a44157ae6d62917f); přihlášení správce přes [`_login`](#symbol-793decdf4e9cd77b) a `GET` s hlavičkami z [`_svc`](#symbol-f30d6c1f8b3910e2).

**Požadovaný assert contract:** Řada není prázdná, data `as_of` jsou vzestupná, kumulativní počty neklesají, poslední se rovná `total` a součet `registered_count` je `total`; body jsou přesně 23. 7. 2026 (2, 2) a 24. 7. 2026 (3, 5).

**Meze:** Stavový kód se nekontroluje. Vazba: bez CALC karty (případ kontroluje přístup, tvar a soukromí agregátu účtů studie, ne výpočet).

<a id="symbol-9c81996e911da072"></a>
#### 6. Žádný identifikátor osoby

**ID:** `SYMBOL-9c81996e911da072` · **Funkce:** `188–196` · **Dekorátor:** ř. 187 · **Původní název:** `test_6_no_person_identifiers`

**Příprava:** Fixture [`admin_user`](#symbol-174ae46b77fd99dc) a [`study_users`](#symbol-a44157ae6d62917f); přihlášení správce přes [`_login`](#symbol-793decdf4e9cd77b) a `GET` s hlavičkami z [`_svc`](#symbol-f30d6c1f8b3910e2).

**Požadovaný assert contract:** Výpis JSON malými písmeny neobsahuje znak zavináče ani řetězce `email`, `username`, `user_id`, `used_by`, `invite`, `note`, `hash`, `password` a testovací domény e-mailů z fixture.

**Meze:** Kontrola podřetězců v celé odpovědi; jiné tvary identifikátorů se nehledají. Vazba: bez CALC karty (případ kontroluje přístup, tvar a soukromí agregátu účtů studie, ne výpočet).

<a id="symbol-c3915a97e3f980e4"></a>
#### 7. Odpověď má `Cache-Control: no-store`

**ID:** `SYMBOL-c3915a97e3f980e4` · **Funkce:** `201–204` · **Dekorátor:** ř. 200 · **Původní název:** `test_7_no_store`

**Příprava:** Fixture [`admin_user`](#symbol-174ae46b77fd99dc) a [`study_users`](#symbol-a44157ae6d62917f); přihlášení správce přes [`_login`](#symbol-793decdf4e9cd77b) a `GET` s hlavičkami z [`_svc`](#symbol-f30d6c1f8b3910e2).

**Požadovaný assert contract:** Hlavička `Cache-Control` je přesně `no-store`.

**Meze:** Stavový kód se nekontroluje. Vazba: bez CALC karty (případ kontroluje přístup, tvar a soukromí agregátu účtů studie, ne výpočet).

<a id="symbol-8e3eb243e1ac8cd5"></a>
#### 8. Endpoint nic v DB nemění

**ID:** `SYMBOL-8e3eb243e1ac8cd5` · **Funkce:** `209–220` · **Dekorátor:** ř. 208 · **Původní název:** `test_8_read_only_no_mutation`

**Příprava:** Fixture [`admin_user`](#symbol-174ae46b77fd99dc) a [`study_users`](#symbol-a44157ae6d62917f); přihlášení správce přes [`_login`](#symbol-793decdf4e9cd77b) a `GET` s hlavičkami z [`_svc`](#symbol-f30d6c1f8b3910e2); přihlášení proběhne před měřením (komentář: izoluje `GET`); před a po volání se v [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) spočítají řádky `User` a `AuditLog`.

**Požadovaný assert contract:** HTTP 200 a dvojice počtů (uživatelé, audit) je před i po stejná.

**Meze:** Měří jen počty řádků dvou tabulek, ne změny obsahu. Případ potřebuje testovací PostgreSQL přes fixture `db` nebo `client`. Vazba: bez CALC karty (případ kontroluje přístup, tvar a soukromí agregátu účtů studie, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-study-summary"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_study_summary.py` · **Umístění:** `1–220` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring s osmi body kontraktu. Importuje `json`, `uuid`, `datetime`, `pytest`, `pytest_asyncio`, `settings`, model `User` a `hash_password`; konstanty `_PW`, `_SVC_KEY` (hodnoty se neopisují), `_URL` a tři množiny povolených klíčů.

<a id="symbol-225506dc1fbadf0d"></a>
#### `_set_service_key`

**ID:** `SYMBOL-225506dc1fbadf0d` · **Umístění:** `38–41` · **Role:** pomocná definice

Fixture s `autouse=True` (jménem ji žádný případ nežádá), vstup `monkeypatch`: nastaví `settings.admin_dashboard_service_key` na `_SVC_KEY`. Docstring: bez klíče je endpoint 401 a závislost `require_service_and_admin` ho čte za běhu.

<a id="symbol-abfcb2b60811a5d7"></a>
#### `_reset_rate_limit`

**ID:** `SYMBOL-abfcb2b60811a5d7` · **Umístění:** `45–49` · **Role:** pomocná definice

Fixture s `autouse=True` (jménem ji žádný případ nežádá): importuje `middleware.rate_limit` a před `yield` i po něm vyprázdní `_buckets`.

<a id="symbol-f30d6c1f8b3910e2"></a>
#### `_svc`

**ID:** `SYMBOL-f30d6c1f8b3910e2` · **Umístění:** `52–53` · **Role:** pomocná definice

Vstup slovník hlaviček; vrátí jeho kopii doplněnou o `X-Dashboard-Service-Key` s hodnotou `_SVC_KEY`. Podle výskytu jména ve zdroji ho používá 7 z 8 případů modulu (č. 1, 3, 4, 5, 6, 7, 8).

<a id="symbol-793decdf4e9cd77b"></a>
#### `_login`

**ID:** `SYMBOL-793decdf4e9cd77b` · **Umístění:** `56–59` · **Role:** pomocná definice

Asynchronní; vstupy `client` a `email`. Pošle přihlášení s heslem `_PW`, ověří HTTP 200 a vrátí hlavičku `Authorization` s nosičem `access_token`. Podle výskytu jména ve zdroji ho používá všech 8 případů modulu.

<a id="symbol-9db88ca97255a54d"></a>
#### `_mk_user`

**ID:** `SYMBOL-9db88ca97255a54d` · **Umístění:** `62–71` · **Role:** pomocná definice

Jen klíčové vstupy `email`, `admin`, `active`, `created_via`, `created_at`. Vrátí neuložený objekt `User` s náhodným jménem `u_…`, otiskem hesla `_PW` a zadanými příznaky; `created_at` předá jen tehdy, když není `None`. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nevolá přímo; používají ho helpery [`admin_user`](#symbol-174ae46b77fd99dc), [`nonadmin_user`](#symbol-a0bf79c30eac1d29), [`study_users`](#symbol-a44157ae6d62917f).

<a id="symbol-174ae46b77fd99dc"></a>
#### `admin_user`

**ID:** `SYMBOL-174ae46b77fd99dc` · **Umístění:** `75–79` · **Role:** pomocná definice

Asynchronní fixture, žádá [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Přes [`_mk_user`](#symbol-9db88ca97255a54d) přidá správce s testovacím e-mailem, provede `flush` a vrátí ho. Jménem nebo přes `usefixtures` ji žádá 7 z 8 případů modulu (č. 2, 3, 4, 5, 6, 7, 8).

<a id="symbol-a0bf79c30eac1d29"></a>
#### `nonadmin_user`

**ID:** `SYMBOL-a0bf79c30eac1d29` · **Umístění:** `83–87` · **Role:** pomocná definice

Asynchronní fixture, žádá [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Přes [`_mk_user`](#symbol-9db88ca97255a54d) přidá uživatele bez práv správce, provede `flush` a vrátí ho. Jménem nebo přes `usefixtures` ji žádá 1 z 8 případů modulu (č. 1).

<a id="symbol-a44157ae6d62917f"></a>
#### `study_users`

**ID:** `SYMBOL-a44157ae6d62917f` · **Umístění:** `91–115` · **Role:** pomocná definice

Asynchronní fixture, žádá [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Přes [`_mk_user`](#symbol-9db88ca97255a54d) přidá pět účtů `study_invite` (dva 23. 7. 2026 aktivní, tři 24. 7. 2026, z nich jeden neaktivní) a jeden aktivní účet `self_register` 24. 7. 2026, provede `flush` a vrátí slovník `total` 5, `active` 4, `inactive` 1. Jménem nebo přes `usefixtures` ji žádá 6 z 8 případů modulu (č. 3, 4, 5, 6, 7, 8).

## Modul 6: `test_sync.py`

**Zdroj:** `backend/tests/test_sync.py`

Serverový modul základní synchronizace (docstring „M11“) volá přes testovacího klienta [`sync_push`](../backend/sync.md#symbol-2d1a2bec60b2748c) (`POST /api/v1/sync/push/`) a [`sync_pull`](../backend/sync.md#symbol-1fd5184a3bddd307) (`GET /api/v1/sync/pull/`). Těla záznamů skládají helpery [`_glucose`](#symbol-d584612638020e2c), [`_insulin`](#symbol-61caf18323436c23) a [`_meal_event`](#symbol-6fa189dc080d7212) s aktuálním časem UTC a náhodným klíčem idempotence. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-5ee633833f19645c"></a>
#### 1. Push jídla, glykémií a inzulinu v jednom požadavku

**ID:** `SYMBOL-5ee633833f19645c` · **Funkce:** `50–66` · **Dekorátor:** ř. 49 · **Původní název:** `test_sync_push_all_entities`

**Příprava:** Odeslání na `/api/v1/sync/push/` s hlavičkami [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072): jedna událost jídla z [`_meal_event`](#symbol-6fa189dc080d7212), dvě glykémie z [`_glucose`](#symbol-d584612638020e2c) a jedna dávka z [`_insulin`](#symbol-61caf18323436c23).

**Požadovaný assert contract:** HTTP 200; `accepted` je 1 u jídel, 2 u glykémií a 1 u dávek a odpověď obsahuje `server_time`.

**Meze:** Uložené řádky se nečtou zpět. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-905d210c65872b6f"></a>
#### 2. Prázdný push je platný

**ID:** `SYMBOL-905d210c65872b6f` · **Funkce:** `70–81` · **Dekorátor:** ř. 69 · **Původní název:** `test_sync_push_empty`

**Příprava:** Odeslání na `/api/v1/sync/push/` s hlavičkami [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) a třemi prázdnými seznamy.

**Požadovaný assert contract:** HTTP 200 a `accepted` je 0 u všech tří typů.

**Meze:** Jen počty přijatých. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-53990c91ce0b05b6"></a>
#### 3. Opakovaný klíč idempotence je duplikát

**ID:** `SYMBOL-53990c91ce0b05b6` · **Funkce:** `85–103` · **Dekorátor:** ř. 84 · **Původní název:** `test_sync_push_idempotency`

**Příprava:** Glykémie z [`_glucose`](#symbol-d584612638020e2c) s pevným klíčem se odešle dvakrát.

**Požadovaný assert contract:** První odpověď má `accepted` 1; druhá `duplicates` 1 a `accepted` 0.

**Meze:** Stavové kódy se nekontrolují. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-4e09443e74ae64df"></a>
#### 4. Push bez přihlášení je odmítnut

**ID:** `SYMBOL-4e09443e74ae64df` · **Funkce:** `107–112` · **Dekorátor:** ř. 106 · **Původní název:** `test_sync_push_requires_auth`

**Příprava:** Prázdný push bez hlaviček.

**Požadovaný assert contract:** HTTP 401 nebo 403.

**Meze:** Nerozlišuje 401 a 403. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-00e8ee17a91845f5"></a>
#### 5. Událost jídla jen s názvem se přijme

**ID:** `SYMBOL-00e8ee17a91845f5` · **Funkce:** `116–128` · **Dekorátor:** ř. 115 · **Původní název:** `test_sync_push_meal_event_with_name_override`

**Příprava:** Odeslání na `/api/v1/sync/push/` s hlavičkami [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072): jedna událost z [`_meal_event`](#symbol-6fa189dc080d7212) s `meal_name_override` „Banana“ (bez `meal_id`).

**Požadovaný assert contract:** HTTP 200 a `accepted` u jídel 1.

**Meze:** Uložený název se nečte zpět. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-90e76f735199b9b0"></a>
#### 6. Pull vrátí všechny typy

**ID:** `SYMBOL-90e76f735199b9b0` · **Funkce:** `134–159` · **Dekorátor:** ř. 133 · **Původní název:** `test_sync_pull`

**Příprava:** Nejdřív push jedné události z [`_meal_event`](#symbol-6fa189dc080d7212), glykémie z [`_glucose`](#symbol-d584612638020e2c) a dávky z [`_insulin`](#symbol-61caf18323436c23) (výsledek pushe se nekontroluje), pak `GET /api/v1/sync/pull/`.

**Požadovaný assert contract:** HTTP 200; odpověď má `meal_events`, `glucose_readings`, `insulin_doses` a `server_time` a každý ze tří seznamů má aspoň jednu položku.

**Meze:** Obsah položek ani shodu s odeslanými daty nekontroluje. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-a889c63aba24d628"></a>
#### 7. Pull od budoucího času je prázdný

**ID:** `SYMBOL-a889c63aba24d628` · **Funkce:** `163–174` · **Dekorátor:** ř. 162 · **Původní název:** `test_sync_pull_since_future`

**Příprava:** `GET /api/v1/sync/pull/` s `since` 2099-01-01T00:00:00Z.

**Požadovaný assert contract:** HTTP 200 a tři prázdné seznamy.

**Meze:** Bez předchozích dat. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-a392cb1968c8c9e8"></a>
#### 8. Pull bez přihlášení je odmítnut

**ID:** `SYMBOL-a392cb1968c8c9e8` · **Funkce:** `178–180` · **Dekorátor:** ř. 177 · **Původní název:** `test_sync_pull_requires_auth`

**Příprava:** `GET /api/v1/sync/pull/` bez hlaviček.

**Požadovaný assert contract:** HTTP 401 nebo 403.

**Meze:** Nerozlišuje 401 a 403. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-sync"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_sync.py` · **Umístění:** `1–180` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Krátký anglický docstring „Tests for sync endpoints — M11.“. Importuje `uuid`, `datetime`, `timezone`, `pytest` a `AsyncClient` (jen pro anotace).

<a id="symbol-d584612638020e2c"></a>
#### `_glucose`

**ID:** `SYMBOL-d584612638020e2c` · **Umístění:** `11–20` · **Role:** pomocná definice

Vstup `value` (výchozí 6,5) a klíčové `source`, `idempotency_key`. Vrátí slovník glykémie s aktuálním časem UTC (ISO), zdrojem (výchozí `mock`), klíčem (výchozí náhodné `uuid4`), `sensor_serial` a `raw_value` `None` a `is_calibration` `False`. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 1, 3, 6).

<a id="symbol-61caf18323436c23"></a>
#### `_insulin`

**ID:** `SYMBOL-61caf18323436c23` · **Umístění:** `23–33` · **Role:** pomocná definice

Vstup `amount` (výchozí 3,0) a klíčové `source`, `idempotency_key`. Vrátí slovník dávky typu `rapid` s názvem `NovoRapid`, aktuálním časem UTC, zdrojem (výchozí `mock`), klíčem (výchozí náhodné `uuid4`) a prázdnými `pen_serial` a `note`. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 1, 6).

<a id="symbol-6fa189dc080d7212"></a>
#### `_meal_event`

**ID:** `SYMBOL-6fa189dc080d7212` · **Umístění:** `36–44` · **Role:** pomocná definice

Jen klíčové vstupy. Vrátí slovník události jídla s `meal_name_override` (výchozí „Sync Test Meal“), klíčem idempotence, aktuálním časem UTC, porcí 1,0 `porce` a zdrojem `mobile`. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 1, 5, 6).

## Modul 7: `test_sync_change_seq_cursor_2026_08.py`

**Zdroj:** `backend/tests/test_sync_change_seq_cursor_2026_08.py`

Serverový modul z 5. 8. 2026 hlídá kurzor v2 change-feedu na pořadí zápisu (migrace 0070). Podle docstringu se feed dřív řadil podle `updated_at` (razítko začátku transakce), takže klient mohl posunout kurzor za řádek krátké transakce a řádky dlouhé transakce už nikdy nedostat. Čtyři asynchronní případy otevírají vlastní spojení `create_async_engine` (`NullPool`) na testovací PostgreSQL a volají [`SyncService.pull_change_feed`](../backend/sync.md#symbol-61eb724bd30a3c75); osm synchronních případů volá jen [`SyncService._encode_change_cursor`](../backend/sync.md#symbol-78ffa164c6b588ab), [`SyncService._decode_change_cursor`](../backend/sync.md#symbol-c1c7bfdff568ea8b), [`clamp_position_to_watermark`](../backend/sync.md#symbol-a49f5e81b8c713d0) s [`ChangeWatermark`](../backend/sync.md#symbol-effffda7846518d0) a čte `_WATERMARK_SQL` z modulu [`change_feed_keyset`](../backend/sync.md). Uživatele zapsaného skutečným commitem dodává fixture [`committed_user`](#symbol-ecb11df27cd0e97b), která žádá [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z `backend/tests/conftest.py` (přijatá reference W2-01). Žádný případ jménem nežádá fixture z `backend/tests/conftest.py` (přijatá reference W2-01). Asynchronní případy mají dekorátor `pytest.mark.asyncio`. Adresa testovací databáze se čte na úrovni modulu z proměnné `TEST_DATABASE_URL` (místo čtení konfigurace níže).

### Dohledatelné test cases

<a id="symbol-072b762f6e934d3c"></a>
#### 1. Dlouhá transakce neztratí ani řádek

**ID:** `SYMBOL-072b762f6e934d3c` · **Funkce:** `102–171` · **Dekorátor:** ř. 101 · **Původní název:** `test_dlouha_transakce_neztrati_ani_radek`

**Příprava:** Fixture [`committed_user`](#symbol-ecb11df27cd0e97b); vlastní engine a sessions; řádky glykémie z helperu [`_glucose`](#symbol-f78f17ddce6c32bb). Dlouhá session zapíše řádek se starším `updated_at` (−5 min) a necommitne; krátká zapíše novější řádek a commitne; čtecí session zavolá feed bez kurzoru (limit 500), pak dlouhá commitne a feed se volá s vydaným kurzorem a potřetí s dalším.

**Požadovaný assert contract:** V prvním pullu chybí řádek krátké transakce; druhý pull vrátí přesně oba řádky v pořadí [dlouhý, krátký]; třetí pull je prázdný.

**Meze:** Docstring: hlavní test souboru. Že první pull nevydá vůbec nic, kód netvrdí; kontroluje jen nepřítomnost krátkého řádku. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-5d57e1898af24670"></a>
#### 2. Editace staršího řádku ho vrátí na konec feedu

**ID:** `SYMBOL-5d57e1898af24670` · **Funkce:** `175–215` · **Dekorátor:** ř. 174 · **Původní název:** `test_editace_starsiho_radku_ho_vrati_na_konec_feedu`

**Příprava:** Fixture [`committed_user`](#symbol-ecb11df27cd0e97b); vlastní engine a sessions; řádky glykémie z helperu [`_glucose`](#symbol-f78f17ddce6c32bb). Řádek se zapíše a commitne, první pull ho vrátí a dá kurzor; pak se v nové session změní `value` na 9,9 a commitne; druhý pull s kurzorem.

**Požadovaný assert contract:** První pull obsahuje řádek; druhý pull vrátí přesně tento jeden řádek.

**Meze:** Docstring: hlídá, že trigger razítkuje i UPDATE. Hodnota v odpovědi se nekontroluje. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-cecfc08ef57b074d"></a>
#### 3. Přechod ze starého kurzoru neztratí data

**ID:** `SYMBOL-cecfc08ef57b074d` · **Funkce:** `221–281` · **Dekorátor:** ř. 220 · **Původní název:** `test_prechod_ze_stareho_kurzoru_neztrati_data`

**Příprava:** Fixture [`committed_user`](#symbol-ecb11df27cd0e97b); vlastní engine a sessions; řádky glykémie z helperu [`_glucose`](#symbol-f78f17ddce6c32bb). Starší řádek (−1 h) a novější (+30 min) se zapíšou; [`SyncService._encode_change_cursor`](../backend/sync.md#symbol-78ffa164c6b588ab) sestaví kurzor v časovém tvaru (glykémie: čas staršího řádku a jeho id, ostatní streamy prázdné) a helper [`_decode`](#symbol-0ee3c926cc1eeba9) ověří, že pozice je text.

**Požadovaný assert contract:** Pull se starým kurzorem obsahuje novější řádek a vydaný kurzor má u glykémií číselnou (sekvenční) pozici; další pull s ním je prázdný.

**Meze:** Zda feed vrátí i starší řádek, se nekontroluje. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-a68b5c5059e047c0"></a>
#### 4. Přechod nesmí stáhnout celou historii

**ID:** `SYMBOL-a68b5c5059e047c0` · **Funkce:** `285–339` · **Dekorátor:** ř. 284 · **Původní název:** `test_prechod_nesmi_stahnout_celou_historii`

**Příprava:** Fixture [`committed_user`](#symbol-ecb11df27cd0e97b); vlastní engine a sessions; řádky glykémie z helperu [`_glucose`](#symbol-f78f17ddce6c32bb). Pět řádků starých 30 dní a dva čerstvé (−5 min); časový kurzor ukazuje na poslední čerstvý řádek.

**Požadovaný assert contract:** Pull nevrátí žádný 30 dní starý řádek a vrácené id jsou podmnožinou čerstvých.

**Meze:** Docstring zmiňuje překryv ohraničený 48 hodinami; tuto hranici test neměří. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-62ec7a5e0889d008"></a>
#### 5. Sekvenční kurzor přežije kódování a dekódování

**ID:** `SYMBOL-62ec7a5e0889d008` · **Funkce:** `344–361` · **Původní název:** `test_sekvencni_kurzor_prezije_round_trip`

**Příprava:** Synchronní; pozice sedmi streamů (sekvenční čísla, prázdné a jedna časová pozice u léčby hypa).

**Požadovaný assert contract:** `_decode_change_cursor(_encode_change_cursor(pozice))` vrátí shodné pozice.

**Meze:** Bez DB. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-4c17e0b177e9da65"></a>
#### 6. Server vydává kurzor verze 2

**ID:** `SYMBOL-4c17e0b177e9da65` · **Funkce:** `364–369` · **Původní název:** `test_server_vydava_kurzor_verze_2`

**Příprava:** Synchronní; [`SyncService._encode_change_cursor`](../backend/sync.md#symbol-78ffa164c6b588ab) se dvěma streamy; obsah přečte helper [`_decode`](#symbol-0ee3c926cc1eeba9).

**Požadovaný assert contract:** Pole `v` je rovno `SyncService.CURSOR_VERSION` a to je 2.

**Meze:** Bez DB. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-984172b65496cf78"></a>
#### 7. Starý kurzor v1 projde

**ID:** `SYMBOL-984172b65496cf78` · **Funkce:** `372–387` · **Původní název:** `test_stary_v1_kurzor_projde`

**Příprava:** Synchronní; ručně sestavený JSON `v` 1 s glykémií [čas, 5] zakódovaný base64 bez výplně.

**Požadovaný assert contract:** Dekódovaná glykémie je dvojice (datum 1. 8. 2026 6:00 UTC, 5) a chybějící stream dávek je `(None, 0)`.

**Meze:** Bez DB. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-7073ac4d9d1f5cef"></a>
#### 8. Nesmyslná pozice v kurzoru je odmítnuta

**ID:** `SYMBOL-7073ac4d9d1f5cef` · **Funkce:** `391–400` · **Dekorátor:** ř. 390 · **Původní název:** `test_nesmyslna_pozice_v_kurzoru_je_odmitnuta`

**Příprava:** Synchronní; parametrizace `bad_head` (`True`, `False`, `None`, prázdný slovník, seznam); kurzor `v` 2 s glykémií [`bad_head`, 5].

**Požadovaný assert contract:** `_decode_change_cursor` vyhodí `ValueError`.

**Meze:** Docstring: `True` je v Pythonu podtyp `int` a bez kontroly by z něj byla pozice 1. Že router vrátí 400, se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-f51be6146de7b65d"></a>
#### 9. Neznámá verze kurzoru je odmítnuta

**ID:** `SYMBOL-f51be6146de7b65d` · **Funkce:** `403–408` · **Původní název:** `test_neznama_verze_kurzoru_je_odmitnuta`

**Příprava:** Synchronní; kurzor s `v` 3.

**Požadovaný assert contract:** `_decode_change_cursor` vyhodí `ValueError`.

**Meze:** Odpověď routeru se nekontroluje. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-0ce0964403a041a2"></a>
#### 10. Ořez na vodoznak nepustí kurzor před běžící transakci

**ID:** `SYMBOL-0ce0964403a041a2` · **Funkce:** `411–426` · **Původní název:** `test_orez_na_vodoznak_nepusti_kurzor_pred_bezici_transakci`

**Příprava:** Synchronní; vodoznak `ChangeWatermark(xmin=1000, own_txid=None)`.

**Požadovaný assert contract:** Pozice (999, 5) zůstane; (1000, 5) i (5000, 5) se oříznou na (999, `MAX_BIGINT`); bez vodoznaku a s vodoznakem `(None, None)` zůstane (5000, 5).

**Meze:** Čistá funkce bez DB. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-c09d74f05b87f383"></a>
#### 11. Ořez pustí vlastní transakci

**ID:** `SYMBOL-c09d74f05b87f383` · **Funkce:** `429–432` · **Původní název:** `test_orez_pusti_vlastni_transakci`

**Příprava:** Synchronní; vodoznak s `xmin` 1000 a `own_txid` 1500.

**Požadovaný assert contract:** Pozice (1500, 9) zůstane beze změny.

**Meze:** Jen jedna pozice. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-88ea78468ed712d7"></a>
#### 12. SQL vodoznaku je na jednom místě

**ID:** `SYMBOL-88ea78468ed712d7` · **Funkce:** `435–445` · **Původní název:** `test_watermark_sql_je_na_jednom_miste`

**Příprava:** Synchronní; import modulu `repositories.change_feed_keyset` a text `_WATERMARK_SQL`.

**Požadovaný assert contract:** Text obsahuje `pg_snapshot_xmin(pg_current_snapshot())` a `pg_current_xact_id_if_assigned()`.

**Meze:** Kontroluje jen text dotazu, ne jeho běh. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-sync-change-seq-cursor-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_sync_change_seq_cursor_2026_08.py` · **Umístění:** `1–445` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring z 5. 8. 2026 s popisem tiché ztráty a rozdělením testů (asynchronní s vlastními spojeními potřebují PostgreSQL, čistě funkční část běží i s `--noconftest`). Importuje `base64`, `json`, `os`, `uuid`, SQLAlchemy (`delete`, `AsyncSession`, `create_async_engine`, `NullPool`), modely `GlucoseReading` a `User`, `MAX_BIGINT`, `ChangeWatermark`, `clamp_position_to_watermark`, `SyncService` a `hash_password`. Na ř. 46–49 je konstanta `_TEST_DB`.

<a id="symbol-0ee3c926cc1eeba9"></a>
#### `_decode`

**ID:** `SYMBOL-0ee3c926cc1eeba9` · **Umístění:** `52–54` · **Role:** pomocná definice

Vstup řetězec kurzoru; doplní výplň `=` na násobek čtyř, dekóduje URL-safe base64 a vrátí JSON jako slovník. Podle výskytu jména ve zdroji ho používají 2 z 12 případů modulu (č. 3, 6).

<a id="symbol-f78f17ddce6c32bb"></a>
#### `_glucose`

**ID:** `SYMBOL-f78f17ddce6c32bb` · **Umístění:** `57–65` · **Role:** pomocná definice

Vstup `user_id` a klíčové `updated`. Vrátí neuložený `GlucoseReading` s hodnotou 6,1, časem i `updated_at` rovným `updated`, zdrojem `mock` a náhodným klíčem idempotence. Podle výskytu jména ve zdroji ho používají 4 z 12 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-ecb11df27cd0e97b"></a>
#### `committed_user`

**ID:** `SYMBOL-ecb11df27cd0e97b` · **Umístění:** `71–98` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`), žádá [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367). Na vlastním engine (`_TEST_DB`, `NullPool`) založí a commitne aktivního uživatele s náhodným e-mailem a jménem `seq-…` a otiskem testovacího hesla (hodnota se neopisuje) a vydá jeho id. Po případu smaže jeho glykémie i účet a engine zavře. Docstring: testy souběhu potřebují víc nezávislých spojení, proto ne savepoint sdílené fixture `db`. Jménem nebo přes `usefixtures` ji žádají 4 z 12 případů modulu (č. 1, 2, 3, 4).

### Místo čtení konfigurace

<a id="cfg-5c57e03cd3715026"></a>
#### Proměnná prostředí `TEST_DATABASE_URL`

**ID:** `CFG-5c57e03cd3715026` · **Čtení:** ř. 46–49 · **Role:** místo čtení konfigurace · **Vlastník:** [modul 7 jako celek](#pymodule-backend-tests-test-sync-change-seq-cursor-2026-08)

Původní ID místa čtení konfigurace z inventáře přímých čtení (klíč `TEST_DATABASE_URL`, mechanismus `os.getenv`, ř. 46). Ve zdroji je to přiřazení konstanty `_TEST_DB` na úrovni modulu: volání `os.getenv` začíná na ř. 46, klíč je na ř. 47, výchozí hodnota na ř. 48 a volání končí na ř. 49. Výchozí hodnota je adresa testovací databáze s přihlašovacími údaji; neopisuje se (v `SOURCE-FIRST.json` je jen SHA-256 a kontrola nepřítomnosti). Skutečná hodnota proměnné se při dokumentaci nezjišťovala. `_TEST_DB` používají fixture [`committed_user`](#symbol-ecb11df27cd0e97b) a čtyři asynchronní případy modulu pro vlastní engine. Nejde o funkci ani o samostatný test; volání neleží v žádné funkci, takže vlastníkem je modul jako registrační kořen.

## Modul 8: `test_sync_meta_2026_07.py`

**Zdroj:** `backend/tests/test_sync_meta_2026_07.py`

Serverový modul AUDIT-FIX 2026-07 (kap. 4.1) hlídá dvě opravy: `server_time` v `/api/v1/meal-events/since` (přijatá reference [`list_since`](../backend/verze-a-api-pomocnici.md)) je časové razítko s UTC offsetem a neautentizovaný `/api/health` ([`readiness`](../backend/zivotni-cyklus.md#symbol-eba749f120cd84d0)) nevrací `environment` ani text výjimek, jen stavy; poslední případ volá `/api/health/live` ([`liveness`](../backend/zivotni-cyklus.md#symbol-713d47c67468276c)). Automatická fixture [`_always_fresh_pool`](#symbol-7a899a7d589fd9d7) žádá [`fresh_engine_pool`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-c57f71c0f4905cd1). Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-4c42a6fcedb94e0f"></a>
#### 1. `server_time` je v UTC s offsetem

**ID:** `SYMBOL-4c42a6fcedb94e0f` · **Funkce:** `38–48` · **Původní název:** `test_meal_events_since_server_time_is_utc_aware`

**Příprava:** `GET /api/v1/meal-events/since` s `timestamp` 2020-01-01T00:00:00+00:00 a hlavičkami [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072).

**Požadovaný assert contract:** HTTP 200; `server_time` se dá přečíst `datetime.fromisoformat`, má časovou zónu a posun 0.

**Meze:** Seznam událostí se nekontroluje. Vazba: bez CALC karty (případ kontroluje formát času a obsah odpovědi stavu služby, ne výpočet).

<a id="symbol-49dac4926118a915"></a>
#### 2. `/api/health` neprozradí prostředí

**ID:** `SYMBOL-49dac4926118a915` · **Funkce:** `55–59` · **Původní název:** `test_api_health_does_not_leak_environment`

**Příprava:** `GET /api/health` bez přihlášení.

**Požadovaný assert contract:** HTTP 200 a v těle není klíč `environment`.

**Meze:** Jiné klíče nekontroluje. Vazba: bez CALC karty (případ kontroluje formát času a obsah odpovědi stavu služby, ne výpočet).

<a id="symbol-609dc896276dfa44"></a>
#### 3. Kontroly v `/api/health` nesou jen `status`

**ID:** `SYMBOL-609dc896276dfa44` · **Funkce:** `62–72` · **Původní název:** `test_api_health_checks_contain_only_status`

**Příprava:** `GET /api/health` bez přihlášení.

**Požadovaný assert contract:** HTTP 200; tělo má `checks` a každá kontrola má přesně jediný klíč `status`.

**Meze:** Hodnoty stavů nekontroluje. Vazba: bez CALC karty (případ kontroluje formát času a obsah odpovědi stavu služby, ne výpočet).

<a id="symbol-4a24c8020eeaabbd"></a>
#### 4. `/api/health/live` dál funguje

**ID:** `SYMBOL-4a24c8020eeaabbd` · **Funkce:** `75–79` · **Původní název:** `test_api_health_liveness_still_works`

**Příprava:** `GET /api/health/live`.

**Požadovaný assert contract:** HTTP 200 a `status` `ok`.

**Meze:** Docstring: na tom závisí rollback deploye. Bez automatické fixture modulu `_always_fresh_pool` by podle jejího docstringu v celé sadě mohl vracet 503; to se zde neověřuje. Vazba: bez CALC karty (případ kontroluje formát času a obsah odpovědi stavu služby, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-sync-meta-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_sync_meta_2026_07.py` · **Umístění:** `1–79` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring bez diakritiky s body (a) a (b) a poznámkou, že modul vyžaduje testovací PostgreSQL. Importuje `datetime`, `timedelta` a `pytest`. Nadpisy sekcí čísluje 2.2 a 2.3.

<a id="symbol-7a899a7d589fd9d7"></a>
#### `_always_fresh_pool`

**ID:** `SYMBOL-7a899a7d589fd9d7` · **Umístění:** `15–31` · **Role:** pomocná definice

Fixture s `autouse=True` (jménem ji žádný případ nežádá) se vstupem [`fresh_engine_pool`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-c57f71c0f4905cd1) a tělem jen z docstringu: liveness sahá na aplikační engine s poolem a mezi smyčkami událostí jednotlivých testů by si vypůjčil spojení z cizí smyčky (503); vysvětlení i léčba jsou u fixture v `conftest.py`.

## Modul 9: `test_sync_rescue_idempotency_v2_2026_09_26.py`

**Zdroj:** `backend/tests/test_sync_rescue_idempotency_v2_2026_09_26.py`

Serverový modul V4-Z (předat V4-F1) hlídá, že feed v2 (`GET /api/v1/sync/pull/v2`, [`sync_pull_v2`](../backend/sync.md#symbol-6e6199e34f469ede)) nese `idempotency_key` léčby hypa, podle kterého mobil páruje serverový řádek se svým lokálním. Podle docstringu klíč dřív nesl jen `/rescue/list` a schéma [`SyncRescueEventChange`](../backend/sync.md#symbol-72c1d97f096e6947) pole nemělo. Případy zapisují léčbu přes `POST /api/v1/rescue/log` ([`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637)) s tělem z helperu [`_telo`](#symbol-75463cbfc639ee24) a čtou stream `rescue_events` helperem [`_feed_rescue`](#symbol-89ffc57dced48b33); konstanty `V2` (cesta feedu) a `KLIC` (syntetický klíč) jsou na úrovni modulu. Podle docstringu je pole aditivní a nullable, takže stará APK (1.15.0) ho ignoruje. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. První případ je synchronní a čte jen schéma.

### Dohledatelné test cases

<a id="symbol-4d776489e8630498"></a>
#### 1. Klíč je ve schématu volitelný

**ID:** `SYMBOL-4d776489e8630498` · **Funkce:** `48–54` · **Původní název:** `test_schema_klic_je_volitelny_a_aditivni`

**Příprava:** Synchronní; `SyncRescueEventChange.model_fields`.

**Požadovaný assert contract:** Pole `idempotency_key` existuje, není povinné a jeho výchozí hodnota je `None`.

**Meze:** Docstring zmiňuje validaci ORM řádku bez klíče; ta se zde nevolá, kontroluje se jen definice pole. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-d2a59a37ff1c0dcf"></a>
#### 2. Feed v2 nese klíč pro párování v mobilu

**ID:** `SYMBOL-d2a59a37ff1c0dcf` · **Funkce:** `57–65` · **Původní název:** `test_v2_feed_nese_klic_pro_parovani_v_mobilu`

**Příprava:** Zápis léčby s tělem z [`_telo`](#symbol-75463cbfc639ee24) a klíčem `KLIC`; čtení streamu přes [`_feed_rescue`](#symbol-89ffc57dced48b33).

**Požadovaný assert contract:** Zápis vrátí HTTP 200 nebo 201; seznam klíčů položek feedu je přesně [`KLIC`].

**Meze:** Docstring „dnes by spadl“ je historické tvrzení autora testu. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-910c0f3736ba7023"></a>
#### 3. Zápis bez klíče má ve feedu `null`

**ID:** `SYMBOL-910c0f3736ba7023` · **Funkce:** `68–81` · **Původní název:** `test_v2_feed_bez_klice_je_null_jako_stara_apk`

**Příprava:** Zápis léčby s tělem z [`_telo`](#symbol-75463cbfc639ee24) bez klíče; čtení přes [`_feed_rescue`](#symbol-89ffc57dced48b33).

**Požadovaný assert contract:** Zápis vrátí HTTP 200 nebo 201; feed má jednu položku, ta má klíč `idempotency_key` s hodnotou `None`, `carbs_grams` 15 a `is_deleted` `False`.

**Meze:** Docstring zmiňuje i nezměněné `id`; to se nekontroluje. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

<a id="symbol-02a414e3b0056300"></a>
#### 4. Opakovaný zápis se stejným klíčem dá jeden řádek

**ID:** `SYMBOL-02a414e3b0056300` · **Funkce:** `84–93` · **Původní název:** `test_v2_feed_opakovany_post_je_jeden_radek_s_klicem`

**Příprava:** Dvakrát zápis léčby s tělem z [`_telo`](#symbol-75463cbfc639ee24) a klíčem `KLIC`; čtení přes [`_feed_rescue`](#symbol-89ffc57dced48b33).

**Požadovaný assert contract:** Oba zápisy HTTP 200 nebo 201; seznam klíčů feedu je přesně [`KLIC`] (jeden řádek).

**Meze:** Počet řádků v DB se mimo feed nekontroluje. Vazba: bez CALC karty (případ kontroluje přenos a stránkování záznamů synchronizace, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-sync-rescue-idempotency-v2-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_sync_rescue_idempotency_v2_2026_09_26.py` · **Umístění:** `1–93` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring V4-Z s modelovou situací (léčba hypa 15 g, ztracená odpověď) a návodem ke spuštění v sandboxu. Importuje jen `SyncRescueEventChange` ze `schemas.sync`; konstanty `V2` a `KLIC`.

<a id="symbol-75463cbfc639ee24"></a>
#### `_telo`

**ID:** `SYMBOL-75463cbfc639ee24` · **Umístění:** `29–39` · **Role:** pomocná definice

Jen klíčové vstupy `navic`. Vrátí tělo léčby (čas 26. 9. 2026 3:10 UTC, `unit_type` `tableta`, množství 3, 15 g sacharidů typu `glucose`, poznámka „noc“) doplněné o `navic`. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 2, 3, 4).

<a id="symbol-89ffc57dced48b33"></a>
#### `_feed_rescue`

**ID:** `SYMBOL-89ffc57dced48b33` · **Umístění:** `42–45` · **Role:** pomocná definice

Asynchronní; vstupy `client` a `headers`. Zavolá `V2` s `streams=rescue_events`, ověří HTTP 200 a vrátí seznam `rescue_events`. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 2, 3, 4).

## Modul 10: `test_system_hlasi_nejnovejsi_apk_2026_09_24.py`

**Zdroj:** `backend/tests/test_system_hlasi_nejnovejsi_apk_2026_09_24.py`

Serverový modul z 24. 9. 2026 podle docstringu hlídá, že `/system` pro dohled hlásí nejnovější APK stejně jako `/api/v1/version-info` pro telefon (obojí ze `settings.latest_app_version`), že odkaz na aktualizaci se do obálky nedostane (jen ano/ne) a že pole jsou aditivní. Případy volají přímo [`get_system`](../dohled/server-system.md#symbol-810cfb6939e5e94b) (`ads.get_system(None)`) a [`version_info`](../backend/verze-a-api-pomocnici.md#symbol-a851c5950b52d8d1); databázi nahrazuje helper [`_bez_db`](#symbol-79d088565647ddab). Modul před importy nastaví přes `os.environ.setdefault` proměnné `DATABASE_URL` a `JWT_SECRET_KEY` na testovací hodnoty (neopisují se). Žádný případ jménem nežádá fixture z `backend/tests/conftest.py` (přijatá reference W2-01). Asynchronní případy mají dekorátor `pytest.mark.asyncio`. Soubor končí komentářem „EOF buffer for OneDrive integrity“. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-0760442a58ebf995"></a>
#### 1. Dohled a telefon slyší stejnou nejnovější verzi

**ID:** `SYMBOL-0760442a58ebf995` · **Funkce:** `57–68` · **Dekorátor:** ř. 56 · **Původní název:** `test_system_rika_dohledu_totez_co_telefonu`

**Příprava:** Helper [`_bez_db`](#symbol-79d088565647ddab); `settings.latest_app_version` na „9.8.7“ a `app_update_url` prázdný.

**Požadovaný assert contract:** `backend.version` je `BACKEND_VERSION`, `latest_app_version` je „9.8.7“ a rovná se `latest_version` z `version_info()`; `app_update_url_set` je `False`.

**Meze:** Komentáře odkazují na body A a C docstringu. Vazba: bez CALC karty (případ kontroluje obsah obálky `/system` dohledu, ne výpočet).

<a id="symbol-7c13f23a58a323e8"></a>
#### 2. Odkaz se neposílá, jen fakt, že existuje

**ID:** `SYMBOL-7c13f23a58a323e8` · **Funkce:** `72–81` · **Dekorátor:** ř. 71 · **Původní název:** `test_odkaz_se_neposila_jen_fakt_ze_existuje`

**Příprava:** Helper [`_bez_db`](#symbol-79d088565647ddab); `settings.app_update_url` na testovací adresu na doméně, která se neopisuje.

**Požadovaný assert contract:** `app_update_url_set` je `True`, `repr` bloku `backend` neobsahuje doménu odkazu a klíče bloku jsou přesně `version`, `latest_app_version`, `app_update_url_set` a `update_check`.

**Meze:** Komentář P3 RUN9b (10. 11. 2026) vysvětluje `update_check` (stav kontroly veřejného seznamu vydání); jeho obsah se nekontroluje. Vazba: bez CALC karty (případ kontroluje obsah obálky `/system` dohledu, ne výpočet).

<a id="symbol-f818b24a7b4e624c"></a>
#### 3. Odkaz jen z mezer je nenastavený

**ID:** `SYMBOL-f818b24a7b4e624c` · **Funkce:** `85–88` · **Dekorátor:** ř. 84 · **Zmrazený rozsah (historie):** `83–86` · **Původní název:** `test_prazdny_odkaz_z_mezer_je_nenastaveny`

**Příprava:** Helper [`_bez_db`](#symbol-79d088565647ddab); `settings.app_update_url` na tři mezery.

**Požadovaný assert contract:** `app_update_url_set` je `False`.

**Meze:** Jen tento příznak. Vazba: bez CALC karty (případ kontroluje obsah obálky `/system` dohledu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-system-hlasi-nejnovejsi-apk-2026-09-24"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_system_hlasi_nejnovejsi_apk_2026_09_24.py` · **Umístění:** `1–93` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring z 24. 9. 2026 s citací požadavku majitele a body A až C. Na ř. 23–25 nastaví testovací proměnné prostředí, pak importuje `pytest`, `BACKEND_VERSION`, `settings`, `version_info` a `admin_dashboard_service` jako `ads`.

<a id="symbol-79d088565647ddab"></a>
#### `_bez_db`

**ID:** `SYMBOL-79d088565647ddab` · **Umístění:** `35–53` · **Role:** pomocná definice

Vstup `monkeypatch`. Docstring: `/system` bez databáze, stejný trik jako v testu wearables (D-03). Na `ads` nahradí `_database_state`, `_migrations_state`, `_storage_state` a `_ingest_freshness` vnořenými funkcemi a `_scheduler_summary` lambdou. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-15b244a2bf97c2a9"></a>
#### `_bez_db._db_state` (vnořená funkce)

**ID:** `SYMBOL-15b244a2bf97c2a9` · **Umístění:** `37–38` · **Role:** pomocná definice · **Vlastník:** [`_bez_db`](#symbol-79d088565647ddab)

Vnořená asynchronní funkce: vrátí stav DB `("ok", 1)`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_bez_db`) na ř. 49.

<a id="symbol-44b86a858fc1c135"></a>
#### `_bez_db._mig_state` (vnořená funkce)

**ID:** `SYMBOL-44b86a858fc1c135` · **Umístění:** `40–41` · **Role:** pomocná definice · **Vlastník:** [`_bez_db`](#symbol-79d088565647ddab)

Vnořená asynchronní funkce: vrátí `"ok"` a migrace `current` i `head` „0088“ se shodou `True`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_bez_db`) na ř. 50.

<a id="symbol-6166c6fd02fa95a0"></a>
#### `_bez_db._storage` (vnořená funkce)

**ID:** `SYMBOL-6166c6fd02fa95a0` · **Umístění:** `43–44` · **Role:** pomocná definice · **Vlastník:** [`_bez_db`](#symbol-79d088565647ddab)

Vnořená asynchronní funkce bez vstupu: vrátí `("ok", {})`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_bez_db`) na ř. 51.

<a id="symbol-59906ba1773cc870"></a>
#### `_bez_db._ingest` (vnořená funkce)

**ID:** `SYMBOL-59906ba1773cc870` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_bez_db`](#symbol-79d088565647ddab)

Vnořená asynchronní funkce: vrátí prázdný seznam čerstvosti příjmu dat. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_bez_db`) na ř. 53.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-b968120ccde1ec15"></a>`SYMBOL-b968120ccde1ec15` · 95 | `test_readback_mismatch_is_treated_as_failure.lambda#1`, náhrada `Path.read_bytes` | [případ 3.3 `test_readback_mismatch_is_treated_as_failure`](#symbol-3d0ac4a7a5bc409e) | Vrací pevné bajty jiné, než sonda zapsala, aby zpětné čtení nesouhlasilo. |
| <a id="symbol-699f4ac2bc42b5ce"></a>`SYMBOL-699f4ac2bc42b5ce` · 163 | `test_error_is_logged_loudly_with_remediation.lambda#1`, náhrada `sh.logger.error` | [případ 3.7 `test_error_is_logged_loudly_with_remediation`](#symbol-a9f18d38c512cba6) | Uloží dvojici (událost, pole) do seznamu `calls`. |
| <a id="symbol-a8f6813f309d969e"></a>`SYMBOL-a8f6813f309d969e` · 164 | `test_error_is_logged_loudly_with_remediation.lambda#2`, náhrada `sh.logger.info` | [případ 3.7 `test_error_is_logged_loudly_with_remediation`](#symbol-a9f18d38c512cba6) | Zahodí informační log (vrací `None`). |
| <a id="symbol-38f07df0a683fc86"></a>`SYMBOL-38f07df0a683fc86` · 52 | `_bez_db.lambda#1`, náhrada `ads._scheduler_summary` | [helper modulu 10 `_bez_db`](#symbol-79d088565647ddab) | Pro libovolný snímek vrátí `("ok", {}, [])` (plánovač v pořádku, bez úloh). |

## Rozsah důkazu

Assert contract případu může být užší než jeho název nebo docstring; meze to uvádějí. Docstringy typu „dnes by spadl“ nebo „na kódu před opravou spadl“ jsou historická tvrzení autora testu, zde se nespouštělo. Rozpor komentáře a kódu je uvedený u dotčeného případu s odkazem na FIND. Modul 1 čte jen soubor textů souhlasů a případ 7.12 jen text SQL dotazu, ne jejich použití za běhu. Tvrzení o produkčním chování se zde nově nečetla a vedou na přijaté reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 117 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, síť ani podproces. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční routery, služby, `backend/consent_texts.json`, `utils/storage_health.py`, `repositories/change_feed_keyset.py` ani kontrakt `docs/admin/KONTRAKT-POZADAVEK-STUDIE-SUMMARY` se zde nově nečetly. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
