# Testy backendu: metriky Garmin, makra katalogu, pošta v testech, text souhlasu, časové zóny, pásma TIR, obal chyby a U14

**Vlastník oblasti:** vývoj / serverové testy: metriky Garmin na dashboardu mobilu, makroživiny a import a export katalogu jídel, pojistka proti poště z testů, text souhlasu verze 5, časové zóny reportu a pacienta, rozklad pásem TIR, obal chyb mezi serverem a mobilem a zbytky U14.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_tir_bands_partition_2026_08.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_t1d_garmin_latest_dashboard_metrics_2026_09_29.py` | `484a609a50795b1109f5673389c5a4c5764704f439fed0fa968dc804f9e77dbe` | 257 |
| `backend/tests/test_t2b_makra_katalog_2026_09_29.py` | `0f2e89f6e4690e0a42b6092b7cb164830964f611cb7ebf16a844f7011ed8f96f` | 645 |
| `backend/tests/test_testy_neposilaji_postu_2026_09_21.py` | `ef3a2a27fb2de089fc85c850c101862673f70f9ed510f50e79cb4c6e2552972d` | 160 |
| `backend/tests/test_text_souhlasu_v5_2026_09_23.py` | `89acc901985f2f91e3f96c5d475264da51eba9f2fabe18559f12100c85793b89` | 260 |
| `backend/tests/test_timezone_audit_codex2_2026_07.py` | `54af2d0eaffd47b079506a00c74baf8c7da37f0194ef9ee651630869461b89eb` | 192 |
| `backend/tests/test_timezone_audit_codex2_db_2026_07.py` | `9d19061011b17e0be40795afca7a38048cb29c2719c16b8cd1ee164618bcc090` | 127 |
| `backend/tests/test_timezone_pacienta_2026_09_22.py` | `3c98685a02d63aecf7a382f55f6ad1d56f881a9b90598d5a10294ae71d16cb1f` | 296 |
| `backend/tests/test_tir_bands_partition_2026_08.py` | `cb68e08f8127405a44ce0422d8af15da56f225bbfad02d6b52172bad8aabacb9` | 333 |
| `backend/tests/test_tvar_chyby_po_dratu_2026_09_15.py` | `4b440ee1131c74587dada38f77b548ed16b5a65d687ea1f831d6ca2a0ff42cac` | 179 |
| `backend/tests/test_u14_backend_zbytky_2026_10_18.py` | `38c5f1871598eadbe3004dc6838e374c537fdd8559ea033f19739a8b05ea8573` | 441 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Garmin CIQ](../backend/garmin-ciq-prenos.md) · [Formát katalogu](../backend/katalog-format.md) · [Snímky výživy](../backend/vyziva-snimky.md) · [Hlášení pádu](../backend/hlaseni-padu.md) · [Lhůta souhlasu](../backend/souhlasy-lhuta.md) · [Čas reportu](../backend/report-cas-a-podane-davky.md) · [Glykemická knihovna](../backend/glykemicka-knihovna.md) · [Statistiky CGM](../backend/statistiky-cgm-api.md)

Deset serverových testových modulů hlídá blok 11 metrik Garmin v odpovědi `/garmin-ciq/latest`, makroživiny u jídel, snímek výživy, denní souhrn a import a export katalogu, to, že testy nepošlou skutečný e-mail, shodu textu souhlasu verze 5 s lhůtou pro nové potvrzení, časové zóny v reportu, u tepu a u dne pacienta, rozklad pásem TIR na 100 % a paritu hodinek a reportu, obal chyb `error` mezi serverem a mobilem a zbytky U14 (hledání OFF, adresa zprávy, knihovny grafů, text o gramech, nekumulativní pásma, kontakt, potvrzení soukromí, text nemoci). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o metrikách, katalogu, souhlasu, zónách a pásmech

Testy nedokládají chování v provozu ani na skutečných datech pacienta. Dokládají konkrétní výstupy funkcí a endpointů nad testovací databází, atrapami a syntetickými daty; část případů čte jen text zdrojových souborů. Příklady:

- [Modul 1, případ 1](#symbol-cc4a6d59ba8b5663): blok metrik Garmin má vždy 11 klíčů a chybějící hodnota je `null`, ne 0.
- [Modul 2, případ 10](#symbol-5e0360a546a3e575): návrh dávky je stejný s makry jídla i bez nich.
- [Modul 2, případ 25](#symbol-80b6f229f3ae9641): import katalogu vrátí stav každé položky a chybnou odmítne s kódem.
- [Modul 3, případ 5](#symbol-f63835ddf19b5191): pod pytestem se odesílač hlášení pádu ani nepokusí spojit.
- [Modul 4, případ 3](#symbol-d8189d388aa0ee44): text zastavitelného účelu obsahuje větu o lhůtě s počtem dnů z nastavení.
- [Modul 6, případ 4](#symbol-f4494d40cacdd9ee): CGM a dávka přesně na konci období se do reportu nezapočítají.
- [Modul 7, případ 1](#symbol-8051a0e3132bb46a): dnešek reportu je den pacienta, ne serveru v UTC.
- [Modul 8, případ 1](#symbol-aa289b14c986ab6b): pásma pod cílem, v cíli a nad cílem dají 100 % pro libovolný cíl.
- [Modul 9, případ 4](#symbol-9dd38d6a4c8e5347): rozbalovač chyb v mobilu čte klíč `error`, do kterého server balí chyby.
- [Modul 10, případ 10](#symbol-4e78ea4293f511c0): gramy v katalogu mění jen text odpovědi návrhu, ne čísla.
- [Modul 10, případ 14](#symbol-a88e83bf7192a5c9): `cgm-stats` přidává nekumulativní pásma 3,0–3,9 a nad cílem do 13,9.

Případy volají služby a routery přímo nebo přes testovacího klienta; produkční soubory se zde nově nečetly a odkazy vedou na jejich přijaté reference. Čísla dávek v modulech 2 a 10 jsou testovací vstupy, ne doporučení dávky.

V souborech je 212 evidovaných identit: 143 terminálních test cases, 56 vlastních pomocných definic (39 definic nejvyšší úrovně včetně fixture a tříd, 6 metod tříd a 11 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 3 vnořené lambdy (3 v případech, 0 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l; inzulin v jednotkách U, sacharidy, bílkoviny, tuk a vláknina v gramech, energie v kcal, tep v bpm, stáří metrik v sekundách, čas v minutách, hodinách a dnech, pásma v procentech. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md) a [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md) — snímek výživy u záznamu a denní souhrn (modul 2).
- [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md) — návrh dávky beze vlivu maker, text při chybějících gramech a větev MIDI (moduly 2 a 10).
- [CALC-RISK-INDICES](../../medicina/statistiky.md) — ADRR podle dnů v zóně pacienta (modul 7).
- [CALC-BANDS](../../medicina/statistiky.md) — pásma TIR a rozklad na 100 % (moduly 8 a 10).
- [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md) — přehled okna pro hodinky (modul 8).
- [CALC-REPORT-PRAHY](../../medicina/report-prahy.md) — nálepka standardního rozmezí a popisky pásem v reportu (modul 8).
- [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md) a [CALC-BANDS-INTERVALS-API](../../medicina/mezilehla-cgm-pasma.md) — pole `cgm-stats` a nekumulativní pásma (modul 10).
- [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md) — hranice revize soukromí z konfigurace (modul 10).

Případy metrik Garmin, migrace a validace katalogu, pošty, textu souhlasu, převodu času, stráží nad zdrojem, obalu chyb, adresy zprávy, knihoven reportu, kontaktu a textu nemoci kartu nemají a uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_t1d_garmin_latest_dashboard_metrics_2026_09_29.py`

**Zdroj:** `backend/tests/test_t1d_garmin_latest_dashboard_metrics_2026_09_29.py`

Serverový modul O3 A (29. 9. 2026) hlídá blok `dashboard_metrics` v odpovědi `GET /garmin-ciq/latest`: pevný seznam 11 metrik, chybějící hodnota `null` místo 0, naměřená 0 zůstává 0, vlastní čas měření, stáří, jednotka a druh u každé metriky, nejnovější vzorek napříč zařízeními, oddělení uživatelů, okno 48 h a beze změny starý tvar odpovědi pro vydanou APK. Případy volají [`get_latest_ciq`](../backend/garmin-ciq-prenos.md#symbol-57219d489f4a3b51) přímo přes [`_latest`](#symbol-c3a016a313263c87) nad vlastní SQLite v paměti z fixture [`db`](#symbol-9a173c6dbd518fbf) (dvě tabulky: vzorky CIQ a zrcadlené realtime řádky). Před importem aplikace nastaví přes `os.environ.setdefault` testovací proměnné prostředí (hodnoty se zde neopisují). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-cc4a6d59ba8b5663"></a>
#### 1. Blok má vždy 11 klíčů a chybějící hodnota je null

**ID:** `SYMBOL-cc4a6d59ba8b5663` · **Funkce:** `103–116` · **Původní název:** `test_vsech_11_klicu_vzdy_a_chybejici_je_null_ne_nula`

**Příprava:** Jediný realtime řádek s tepem 71 před 3 minutami.

**Požadovaný assert contract:** Klíče `dashboard_metrics` jsou přesně 11 očekávaných metrik; tep má hodnotu 71; u zbylých deseti je `value`, `measured_at` i `age_seconds` `None`, `unit` je neprázdná a `kind` je `sample`, `day_total` nebo `avg_7d`.

**Meze:** Čas se počítá proti skutečnému `datetime.now()` (viz [`_ago`](#symbol-53117323903a6f3b)); SQLite v paměti, ne PostgreSQL. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-74eaf1cda79eff1c"></a>
#### 2. Naměřená nula zůstává nulou

**ID:** `SYMBOL-74eaf1cda79eff1c` · **Funkce:** `119–128` · **Původní název:** `test_namerena_nula_zustava_nula`

**Příprava:** Realtime tep 71 a dva vzorky CIQ s hodnotou 0,0 (`floors`, `active_minutes`) před minutou.

**Požadovaný assert contract:** `floors` má hodnotu 0 a neprázdný `measured_at`; `active_minutes` má hodnotu 0.

**Meze:** Čas se počítá proti skutečnému `datetime.now()` (viz [`_ago`](#symbol-53117323903a6f3b)); SQLite v paměti, ne PostgreSQL. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-63a3d087f3e1e574"></a>
#### 3. Nové metriky ze vzorků mají vlastní čas

**ID:** `SYMBOL-63a3d087f3e1e574` · **Funkce:** `133–178` · **Původní název:** `test_nove_metriky_ze_vzorku_s_vlastnim_casem`

**Příprava:** Tři realtime řádky (tep 64 a kroky 8123 před 2 min, Body Battery 55 před 30 min, stres 22 před 12 min) a sedm vzorků CIQ (klidový tep 52 před 5 h, kalorie, patra, aktivní minuty, dech 14,5 a vzdálenost před 2 min, SpO₂ 96 před 9 h).

**Požadovaný assert contract:** Hodnoty sedmi nových metrik odpovídají vzorkům; čtyři původní metriky dají (64, 55, 22, 8123); hodnoty kromě dechu jsou `int` (ne `bool`); jednotky `m`, `kcal`, `%`; druhy `avg_7d` (klidový tep), `day_total` (kroky), `sample` (tep); čas SpO₂ je dřívější než čas kalorií; stáří SpO₂ je 9 h a Body Battery 30 min, obojí s tolerancí 120 s; stáří SpO₂ je `int`; `dashboard_metrics_as_of` je čitelný čas ISO (přes [`_iso_dt`](#symbol-a9ca58eb1f4b01e3)).

**Meze:** Čas se počítá proti skutečnému `datetime.now()` (viz [`_ago`](#symbol-53117323903a6f3b)); SQLite v paměti, ne PostgreSQL. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-be2be952920ecce1"></a>
#### 4. Nejnovější vzorek napříč zařízeními

**ID:** `SYMBOL-be2be952920ecce1` · **Funkce:** `181–188` · **Původní název:** `test_nejnovejsi_vzorek_napric_zarizenimi`

**Příprava:** Realtime tep 64; kalorie 900 ze „starých hodinek“ před 40 min a 1200 z „nových hodinek“ před 3 min.

**Požadovaný assert contract:** Kalorie v bloku mají hodnotu 1200.

**Meze:** Čas se počítá proti skutečnému `datetime.now()` (viz [`_ago`](#symbol-53117323903a6f3b)); SQLite v paměti, ne PostgreSQL. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-c579078576b56fa9"></a>
#### 5. Vzorek cizího uživatele neprosákne

**ID:** `SYMBOL-c579078576b56fa9` · **Funkce:** `191–195` · **Původní název:** `test_cizi_uzivatel_neprosakne`

**Příprava:** Realtime tep 64 uživatele 1; kalorie 5555 uživatele 2.

**Požadovaný assert contract:** Kalorie uživatele 1 jsou `None`.

**Meze:** Čas se počítá proti skutečnému `datetime.now()` (viz [`_ago`](#symbol-53117323903a6f3b)); SQLite v paměti, ne PostgreSQL. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-9aed054957fff927"></a>
#### 6. Vzorek mimo okno je null

**ID:** `SYMBOL-9aed054957fff927` · **Funkce:** `198–202` · **Původní název:** `test_vzorek_mimo_okno_je_null`

**Příprava:** Realtime tep 64; SpO₂ 97 před 60 hodinami.

**Požadovaný assert contract:** SpO₂ v bloku je `None`.

**Meze:** Čas se počítá proti skutečnému `datetime.now()` (viz [`_ago`](#symbol-53117323903a6f3b)); SQLite v paměti, ne PostgreSQL. Okno 48 h uvádí docstring modulu; test volí 60 h a hranici okna neověřuje. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-fa52daac679244dd"></a>
#### 7. Dech z budoucnosti má stáří nula

**ID:** `SYMBOL-fa52daac679244dd` · **Funkce:** `205–210` · **Původní název:** `test_dech_z_budoucnosti_ma_stari_nula_ne_zaporne`

**Příprava:** Realtime tep 64; vzorek dechu 15,0 s časem 5 minut v budoucnosti.

**Požadovaný assert contract:** `age_seconds` dechu je 0.

**Meze:** Čas se počítá proti skutečnému `datetime.now()` (viz [`_ago`](#symbol-53117323903a6f3b)); SQLite v paměti, ne PostgreSQL. Toleranci 10 minut dopředu uvádí docstring; test ji neověřuje na hranici. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-97e0b8b48a5bac46"></a>
#### 8. Starý tvar odpovědi beze změny

**ID:** `SYMBOL-97e0b8b48a5bac46` · **Funkce:** `215–232` · **Původní název:** `test_stary_tvar_beze_zmeny`

**Příprava:** Realtime tep 64 před 20 min a kroky 8123 před minutou; vzorky kalorií a klidového tepu.

**Požadovaný assert contract:** Klíče nejvyšší úrovně jsou přesně starý tvar (`timestamp`, čtyři ploché metriky, `source`, `metrics`) plus `dashboard_metrics` a `dashboard_metrics_as_of`; `metrics` má jen klíče `heart_rate` a `steps`, tep v něm má `value` a `timestamp`; plochý `steps` je 8123, plochý `heart_rate` 64; `stress` a `body_battery` jsou `None`.

**Meze:** Čas se počítá proti skutečnému `datetime.now()` (viz [`_ago`](#symbol-53117323903a6f3b)); SQLite v paměti, ne PostgreSQL. Okno 60 minut plochých klíčů uvádí jen komentář. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-8f1b30f253716331"></a>
#### 9. Spící uživatel má blok také

**ID:** `SYMBOL-8f1b30f253716331` · **Funkce:** `235–247` · **Původní název:** `test_spici_uzivatel_ma_blok_taky`

**Příprava:** Jediný realtime řádek před 6 dny (tep 70, kroky 4000).

**Požadovaný assert contract:** Plochý `heart_rate` je 70; blok má 11 klíčů; tep 70 a kroky 4000; stáří tepu je aspoň 6 dnů bez minuty; kalorie `None`.

**Meze:** Čas se počítá proti skutečnému `datetime.now()` (viz [`_ago`](#symbol-53117323903a6f3b)); SQLite v paměti, ne PostgreSQL. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-19c0c305ddb751db"></a>
#### 10. Seznam metrik odpovídá tomu, co server přijímá

**ID:** `SYMBOL-19c0c305ddb751db` · **Funkce:** `250–252` · **Původní název:** `test_seznam_metrik_odpovida_tomu_co_server_prijima`

**Příprava:** Bez DB; jen konstanty modulu [`routers/garmin_ciq.py`](../backend/garmin-ciq-prenos.md).

**Požadovaný assert contract:** Množina `DASHBOARD_METRICS` se rovná množině `BATCH_METRICS` i očekávaným 11 klíčům.

**Meze:** Synchronní případ; ověřuje jen konstanty, ne odpověď endpointu. Vazba: bez CALC karty (případ kontroluje tvar a hodnoty odpovědi `/garmin-ciq/latest`, ne výpočet nad glykémií nebo dávkou).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-t1d-garmin-latest-dashboard-metrics-2026-09-29"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_t1d_garmin_latest_dashboard_metrics_2026_09_29.py` · **Umístění:** `1–257` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález (`/latest` vracel jen 4 z 11 metrik), kontrakt v dokumentaci testera a pět zamykaných pravidel. Před importem aplikace nastaví přes `os.environ.setdefault` testovací proměnné prostředí (hodnoty se zde neopisují). Importuje modely vzorků CIQ a realtime řádků a router `garmin_ciq`; definuje konstanty `EXPECTED_KEYS` (11 metrik) a `LEGACY_TOP_KEYS` (starý tvar).

<a id="symbol-07dafc25341fc63f"></a>
#### `setup_schema`

**ID:** `SYMBOL-07dafc25341fc63f` · **Umístění:** `53–55` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-9a173c6dbd518fbf"></a>
#### `db`

**ID:** `SYMBOL-9a173c6dbd518fbf` · **Umístění:** `59–71` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`). Vytvoří engine SQLite v paměti, založí jen tabulky vzorků CIQ a realtime řádků, vrátí (`yield`) session a po testu ji zavře a engine uvolní. Přepisuje stejnojmennou fixture z conftestu. Jménem nebo přes `usefixtures` ji žádá 9 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9).

<a id="symbol-236bd7639f4314c7"></a>
#### `_User`

**ID:** `SYMBOL-236bd7639f4314c7` · **Umístění:** `74–76` · **Role:** pomocná definice

Minimální náhrada přihlášeného uživatele s atributem `id`. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používá ho helper [`_latest`](#symbol-c3a016a313263c87).

<a id="symbol-dfd0362636aba424"></a>
#### `_User.__init__` (metoda)

**ID:** `SYMBOL-dfd0362636aba424` · **Umístění:** `75–76` · **Role:** pomocná definice · **Vlastník:** [`_User`](#symbol-236bd7639f4314c7)

Konstruktor; vstup `user_id` (výchozí 1), uloží ho do `id`.

<a id="symbol-53117323903a6f3b"></a>
#### `_ago`

**ID:** `SYMBOL-53117323903a6f3b` · **Umístění:** `79–81` · **Role:** pomocná definice

Vstup: klíčové argumenty `timedelta`. Vrátí skutečný aktuální čas UTC minus zadaný posun (komentář: `/latest` počítá okno proti `datetime.now()`). Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9).

<a id="symbol-01c3762b2dd7f81b"></a>
#### `_rt`

**ID:** `SYMBOL-01c3762b2dd7f81b` · **Umístění:** `84–85` · **Role:** pomocná definice

Vstupy čas, `user_id` (výchozí 1) a hodnoty metrik. Vrátí nový realtime řádek se zdrojem `garmin_ciq`, bez zápisu do DB. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9).

<a id="symbol-1bb2dc2ed863fc55"></a>
#### `_s`

**ID:** `SYMBOL-1bb2dc2ed863fc55` · **Umístění:** `88–89` · **Role:** pomocná definice

Vstupy metrika, čas, hodnota, `user_id` (výchozí 1) a zařízení (výchozí `dev-a`). Vrátí nový vzorek CIQ bez zápisu do DB. Podle výskytu jména ve zdroji ho používá 7 z 10 případů modulu (č. 2, 3, 4, 5, 6, 7, 8).

<a id="symbol-c3a016a313263c87"></a>
#### `_latest`

**ID:** `SYMBOL-c3a016a313263c87` · **Umístění:** `92–93` · **Role:** pomocná definice

Asynchronní; vstupy session a `user_id`. Zavolá [`get_latest_ciq`](../backend/garmin-ciq-prenos.md#symbol-57219d489f4a3b51) s uživatelem [`_User`](#symbol-236bd7639f4314c7) a session a vrátí odpověď. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9).

<a id="symbol-a9ca58eb1f4b01e3"></a>
#### `_iso_dt`

**ID:** `SYMBOL-a9ca58eb1f4b01e3` · **Umístění:** `96–98` · **Role:** pomocná definice

Vstup text ISO. Nahradí koncové `Z` za `+00:00`, převede na `datetime` a naivní čas doplní o UTC. Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 3).

## Modul 2: `test_t2b_makra_katalog_2026_09_29.py`

**Zdroj:** `backend/tests/test_t2b_makra_katalog_2026_09_29.py`

Serverový modul T2-B (29. 9. 2026) hlídá makroživiny u jídel katalogu, snímek výživy u zapsaného jídla, denní souhrn výživy a [`import a export katalogu`](../backend/katalog-import.md) (formát podle [`validate_item`](../backend/katalog-format.md#symbol-748135b05f68f4dc) a [`validate_envelope`](../backend/katalog-format.md#symbol-215a5475874f38cb)). Docstring uvádí čtyři hlavní pravidla: neznámá hodnota není 0 (DK11), staré APK bez nových polí funguje beze změny, makra nevstupují do návrhu dávky a import je přísný a nic neztrácí potichu. Oddíl A čte soubor [`migrace 0095`](../backend/migrace-jidla-bolus-0095-0100.md) přes [`_migrace_0095`](#symbol-90c4d6e0564dd2db); oddíly B až G volají endpointy katalogu, záznamů jídel, synchronizace, denního souhrnu a návrhu dávky přes testovacího klienta ([`_create_meal`](#symbol-d8df1e2ec3ee3ea1), [`_event`](#symbol-2f96e6002222fe51), [`_import`](#symbol-c8fba0970ed353a1)). Tři případy nad vzorovým souborem katalogu (import, export se zpětným importem a validace vzoru) jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f), [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab), [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

### Dohledatelné test cases

<a id="symbol-532c0b589794dd89"></a>
#### 1. Migrace 0095 navazuje na 0094

**ID:** `SYMBOL-532c0b589794dd89` · **Funkce:** `83–85` · **Původní název:** `test_migrace_0095_navazuje_na_0094`

**Příprava:** Načte modul migrace přes [`_migrace_0095`](#symbol-90c4d6e0564dd2db).

**Požadovaný assert contract:** `revision` je `0095` a `down_revision` `0094`.

**Meze:** Synchronní; načítá soubor migrace jako modul, nespouští ho proti DB. Vazba: bez CALC karty (případ kontroluje migraci a schéma, ne výpočet).

<a id="symbol-b5b25fc292dda289"></a>
#### 2. Migrace 0095 přidává jen nullable sloupce bez výchozí hodnoty

**ID:** `SYMBOL-b5b25fc292dda289` · **Funkce:** `88–96` · **Původní název:** `test_migrace_0095_jen_nullable_bez_defaultu`

**Příprava:** Načte modul migrace přes [`_migrace_0095`](#symbol-90c4d6e0564dd2db) a projde jeho seznam `COLUMNS`.

**Požadovaný assert contract:** `COLUMNS` má 13 položek; každý uvedený sloupec v modelu jídla nebo záznamu jídla je nullable a nemá `server_default` ani `default`.

**Meze:** Synchronní; kontroluje sloupce modelu podle seznamu migrace (jedním směrem: sloupce z migrace musí existovat v modelu). Vazba: bez CALC karty (případ kontroluje migraci a schéma, ne výpočet).

<a id="symbol-2d136e28a8018ccf"></a>
#### 3. Migrace 0095: downgrade a upgrade dvakrát

**ID:** `SYMBOL-2d136e28a8018ccf` · **Funkce:** `99–149` · **Původní název:** `test_migrace_0095_upgrade_downgrade_idempotentni`

**Příprava:** Fixture `db`, `test_user` a `test_meal`; záznam jídla „Pizza“ (2 porce) uložený přes `flush`; `SET LOCAL lock_timeout = '5s'`; vnořené funkce [`test_migrace_0095_upgrade_downgrade_idempotentni._beh`](#symbol-13d6d8b62aee2493) a [`test_migrace_0095_upgrade_downgrade_idempotentni._stav`](#symbol-963c2a2e3c5db145) běží přes `run_sync`.

**Požadovaný assert contract:** Po dvojím `downgrade` nemá tabulka jídel sloupce `kcal`, `protein_g`, `fat_g`, `fiber_g`, `portion_grams`, `source`, záznamy jídel žádný sloupec `nutrition_…` a chybí omezení `ck_meals_kcal_nonneg`; po dvojím `upgrade` uvedené sloupce a omezení jsou; jídlo testu má dál název „Testovací Pizza“, porci 1,0 a `kcal` `None`; záznam má porci 2,0 a `nutrition_kcal` `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. DDL běží v transakci testu. Vazba: bez CALC karty (případ kontroluje migraci a schéma, ne výpočet).

<a id="symbol-78baa77ec8a9b0f9"></a>
#### 4. Makra: POST a GET vrátí totéž, neposlané je null

**ID:** `SYMBOL-78baa77ec8a9b0f9` · **Funkce:** `156–166` · **Původní název:** `test_makra_post_get_vrati_totez_prazdne_null`

**Příprava:** Jídlo přes [`_create_meal`](#symbol-d8df1e2ec3ee3ea1) se sacharidy 28, kcal 130, bílkovinami 2,7, tukem 0 a `portion_grams` `None`.

**Požadovaný assert contract:** Detail jídla vrátí (28, 130, 2,7, 0); `fiber_g`, `portion_grams` a `source` jsou `None`; v seznamu (`page_size` 100) má jídlo kcal 130 a vlákninu `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-9104fc3834f0bf69"></a>
#### 5. Staré APK: založení bez nových polí

**ID:** `SYMBOL-9104fc3834f0bf69` · **Funkce:** `169–179` · **Původní název:** `test_stare_apk_create_bez_novych_poli`

**Příprava:** POST jídla „Chleba“ s tělem bez nových polí (podle docstringu jako mobil).

**Požadovaný assert contract:** Status 201; sacharidy 15,0; `kcal`, `protein_g`, `fat_g`, `fiber_g`, `portion_grams` a `source` jsou `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Shodu s kódem mobilu uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-497ad57eed48d6be"></a>
#### 6. PUT bez maker nic nesmaže, výslovné null ano

**ID:** `SYMBOL-497ad57eed48d6be` · **Funkce:** `182–192` · **Původní název:** `test_put_bez_maker_nic_nesmaze_vyslovne_null_ano`

**Příprava:** Jídlo s kcal 300, tukem 10 a vlákninou 2; první PUT jen název a sacharidy; druhý PUT `kcal: null` a tuk 12.

**Požadovaný assert contract:** První PUT vrátí 200 a makra (300, 10, 2); druhý vrátí (`None`, 12, 2).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-fad42e585827c674"></a>
#### 7. Makra mimo meze vrátí 422

**ID:** `SYMBOL-fad42e585827c674` · **Funkce:** `199–203` · **Dekorátor:** ř. 195–198 · **Původní název:** `test_makra_mimo_meze_422`

**Příprava:** Parametrizace sedmi dvojic pole a hodnoty (např. kcal −1 a 5001, tuk 2001, `portion_grams` 0, `source` „hacker“); POST jídla s touto hodnotou.

**Požadovaný assert contract:** Status 422 pro každou dvojici.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-a6753aec55b8cf98"></a>
#### 8. Makra s NaN vrátí 422

**ID:** `SYMBOL-a6753aec55b8cf98` · **Funkce:** `206–211` · **Původní název:** `test_makra_nan_422`

**Příprava:** POST jídla se surovým tělem JSON obsahujícím `NaN` v `kcal`.

**Požadovaný assert contract:** Status 422.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-8f873beed10643b3"></a>
#### 9. Běžná cesta se zdrojem import má přísná pravidla

**ID:** `SYMBOL-8f873beed10643b3` · **Funkce:** `214–240` · **Původní název:** `test_bezna_cesta_source_import_ma_prisna_pravidla`

**Příprava:** Čtyři zlá jídla se `source: import` (značka HTML v názvu, adresa webu v názvu, 150 g sacharidů na 100 g, jednotka `kg`); pak totéž jídlo se 150 g bez `source`; pak platný rohlík se `source: import`.

**Požadovaný assert contract:** Zlá jídla vrátí 422; jídlo se 150 g bez `source` vrátí 201; rohlík vrátí 201 a `source` je `import`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-5e0360a546a3e575"></a>
#### 10. Návrh dávky je stejný s makry i bez nich

**ID:** `SYMBOL-5e0360a546a3e575` · **Funkce:** `258–278` · **Původní název:** `test_navrh_davky_stejny_s_makry_i_bez`

**Příprava:** Profil uživatele s ICR 10 a ručním ISF 2,0 přes `db`; jídlo „Těstoviny“ 100 g se 60 g sacharidů; tělo návrhu (150 g, 90 g sacharidů, CGM 7,2, IOB 0, čerstvé CGM); návrh, pak PUT maker na extrémní hodnoty, pak stejný návrh.

**Požadovaný assert contract:** Oba návrhy vrátí 200 a po odstranění proměnlivých klíčů přes [`_bez_volatilnich`](#symbol-8aa5f944f2ff0001) jsou odpovědi shodné.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Čísla jsou testovací vstupy, ne doporučení dávky. Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md).

<a id="symbol-5afbeab7585aba65"></a>
#### 11. Kód dávky makra nečte

**ID:** `SYMBOL-5afbeab7585aba65` · **Funkce:** `281–290` · **Původní název:** `test_bolus_kod_makra_necte`

**Příprava:** Importuje `routers.bolus_calculator` a `services.bolus_calculator_service` a čte jejich zdroj přes `inspect.getsource`.

**Požadovaný assert contract:** Ani jeden zdroj neobsahuje řetězce `kcal`, `protein_g`, `fat_g`, `fiber_g`, `portion_grams` ani `nutrition_`.

**Meze:** Synchronní; jen textová kontrola dvou modulů. Sloupec `source` v seznamu zakázaných řetězců není. Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md).

<a id="symbol-fcb08a0e30e78bab"></a>
#### 12. Snímek ze starého APK: neznámá hodnota zůstane null

**ID:** `SYMBOL-fcb08a0e30e78bab` · **Funkce:** `310–317` · **Původní název:** `test_snimek_stare_apk_z_katalogu_neznama_zustane_null`

**Příprava:** Jídlo 100 g se 60 g sacharidů, 350 kcal a tukem 0; záznam 150 g přes [`_event`](#symbol-2f96e6002222fe51).

**Požadovaný assert contract:** `nutrition_source` je `catalog`; sacharidy 90 a kcal 525; tuk 0; bílkoviny `None`; čas snímku je vyplněný.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-e5bde1829f3529d6"></a>
#### 13. Snímek od klienta má přednost

**ID:** `SYMBOL-e5bde1829f3529d6` · **Funkce:** `320–325` · **Původní název:** `test_snimek_od_klienta_ma_prednost`

**Příprava:** Jídlo se 60 g a 350 kcal; záznam se snímkem od klienta (sacharidy 80, kcal `None`).

**Požadovaný assert contract:** `nutrition_source` je `client`, sacharidy 80 a kcal `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-32b82ddfb2358409"></a>
#### 14. Nesedí jednotka, nic se nehádá

**ID:** `SYMBOL-32b82ddfb2358409` · **Funkce:** `328–332` · **Původní název:** `test_snimek_nesedi_jednotka_nic_se_nehada`

**Příprava:** Jídlo v kusech (1 ks, 25 g sacharidů, 120 kcal); záznam 150 g.

**Požadovaný assert contract:** `nutrition_source` je `None` a všechny sloupce snímku podle `EVENT_NUTRITION_COLUMNS` jsou `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-960215f7980111a1"></a>
#### 15. Oprava katalogu nepřepíše historii

**ID:** `SYMBOL-960215f7980111a1` · **Funkce:** `335–340` · **Původní název:** `test_snimek_oprava_katalogu_historii_neprepise`

**Příprava:** Jídlo se 350 kcal; záznam 100 g; PUT jídla na 999 kcal; GET záznamu.

**Požadovaný assert contract:** `nutrition_kcal` záznamu zůstane 350.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-f4c5d340ff2305bd"></a>
#### 16. Úprava porce přeškáluje snímek

**ID:** `SYMBOL-f4c5d340ff2305bd` · **Funkce:** `343–351` · **Původní název:** `test_snimek_uprava_porce_preskaluje`

**Příprava:** Jídlo se 60 g a 350 kcal; záznam 100 g; PUT jídla na 999 kcal; PUT záznamu na porci 200.

**Požadovaný assert contract:** Status 200; kcal 700 a sacharidy 120 (škáluje se snímek, ne dnešní katalog).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-1fbe1788ad0fab99"></a>
#### 17. Sync push ze starého i nového APK

**ID:** `SYMBOL-1fbe1788ad0fab99` · **Funkce:** `354–370` · **Původní název:** `test_sync_push_stare_apk_a_nove_apk`

**Příprava:** Jídlo se 60 g a 350 kcal; dva záznamy 50 g přes `/sync/push/`, starý bez snímku a nový se snímkem (31 g, 170 kcal); pak `/sync/pull/v2`.

**Požadovaný assert contract:** Push vrátí 200 a přijme 2; starý záznam má (`catalog`, 30, 175), nový (`client`, 31, 170) a tuk `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-368ae06beb1a6951"></a>
#### 18. Sync push se záporným snímkem vrátí 422

**ID:** `SYMBOL-368ae06beb1a6951` · **Funkce:** `373–379` · **Původní název:** `test_sync_push_zaporny_snimek_422`

**Příprava:** Jeden záznam bez jídla katalogu se snímkem kcal −5.

**Požadovaný assert contract:** Status 422.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje validaci vstupu synchronizace).

<a id="symbol-4f9b664be030f582"></a>
#### 19. Denní souhrn: neznámé není nula

**ID:** `SYMBOL-4f9b664be030f582` · **Funkce:** `386–415` · **Původní název:** `test_denni_souhrn_nezname_neni_nula`

**Příprava:** Jídla „S kcal“ (50 g, 400 kcal) a „Bez kcal“ (20 g); záznamy 28. 9. 2026 v 10:00 a 12:00 UTC, záznam 27. 9. ve 21:30 UTC (podle komentáře 23:30 místního času předchozího dne) a záznam bez katalogu 27. 9. ve 22:30 UTC (0:30 místního 28. 9.); GET denního souhrnu pro 28. 9.

**Požadovaný assert contract:** Status 200; zóna `Europe/Prague`; 3 jídla a `is_complete` `False`; kcal (400, 1 známá, 2 neznámé, neúplné); sacharidy (70, 2, 1); součet bílkovin `None`; `fully_known_count` 0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Zónu profilu bez nastavení uvádí komentář. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-8a150b52fffc9da1"></a>
#### 20. Prázdný den a špatné datum

**ID:** `SYMBOL-8a150b52fffc9da1` · **Funkce:** `418–425` · **Původní název:** `test_denni_souhrn_prazdny_den_a_zle_datum`

**Příprava:** Souhrn pro 1. 1. 2020; pak tři chybné tvary data.

**Požadovaný assert contract:** Prázdný den vrátí 200, 0 jídel a součet kcal `None`; chybná data vrátí 422.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-dd672357681ca3b0"></a>
#### 21. Čistá funkce denního souhrnu

**ID:** `SYMBOL-dd672357681ca3b0` · **Funkce:** `428–438` · **Původní název:** `test_summarize_day_ciste`

**Příprava:** Dva jmenné objekty se snímky (kcal `None` a 50; bílkoviny 0 a 1).

**Požadovaný assert contract:**  [`summarize_day`](../backend/vyziva-snimky.md#symbol-bfbfbc18bc4b53bd) vrátí kcal `{sum: 50, known_count: 1, unknown_count: 1, is_complete: False}`, součet bílkovin 1 a `fully_known_count` 1.

**Meze:** Synchronní; bez DB. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-1c4b09d3a3a9e1a6"></a>
#### 22. Přesunuto do soukromé části testu

**ID:** `SYMBOL-1c4b09d3a3a9e1a6` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_import_vzoroveho_souboru`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_t2b_makra_katalog_2026_09_29.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-bf8399fb6d57d827"></a>
#### 23. Validace položky odmítne chybné tvary

**ID:** `SYMBOL-bf8399fb6d57d827` · **Funkce:** `478–480` · **Dekorátor:** ř. 446–477 · **Původní název:** `test_validate_item_odmitne`

**Příprava:** Parametrizace 28 dvojic položky a očekávaného kódu (délka a zakázané znaky názvu včetně skrytých znaků, chybějící pole, neplatná jednotka, neznámé pole, neplatné číslo, mimo rozsah, sacharidy nad gramy porce, makra nad porci, nesoulad gramů porce, položka není objekt).

**Požadovaný assert contract:**  [`validate_item`](../backend/katalog-format.md#symbol-748135b05f68f4dc) vrátí `None` a chybu s očekávaným kódem.

**Meze:** Synchronní; bez DB. Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-2d867908fe72e126"></a>
#### 24. Validace položky projde a ořízne mezery

**ID:** `SYMBOL-2d867908fe72e126` · **Funkce:** `483–490` · **Původní název:** `test_validate_item_projde_a_orizne`

**Příprava:** Položka s mezerami v názvu a jednotce `PORCE`, sacharidy 0 a kcal `None`; pak med 100 ml se 116 g sacharidů.

**Požadovaný assert contract:** První položka projde jako („Kuře s rýží“, `porce`, 0,0, `None`); med projde bez chyby.

**Meze:** Synchronní; mez hustoty pro ml uvádí jen komentář. Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-80b6f229f3ae9641"></a>
#### 25. Import po položkách: nic nezmizí

**ID:** `SYMBOL-80b6f229f3ae9641` · **Funkce:** `493–504` · **Původní název:** `test_import_po_polozkach_nic_nezmizi`

**Příprava:** Pět položek přes [`_file`](#symbol-8bc1f7e16659b9ac) a [`_item`](#symbol-101078d774abe1f6): dobrá, se značkou HTML, ne objekt, se zápornými kcal, dobrá s kcal 100.

**Požadovaný assert contract:** Status 200; indexy 0 až 4; stavy vytvořeno, odmítnuto, odmítnuto, odmítnuto, vytvořeno; druhá má kód `name_forbidden_chars` a důvod; čtvrtá pole `kcal`; souhrn 2 vytvořené a 3 odmítnuté.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-d0478a39d474b815"></a>
#### 26. NaN a Infinity v souboru odmítnou položku

**ID:** `SYMBOL-d0478a39d474b815` · **Funkce:** `507–512` · **Původní název:** `test_import_nan_v_souboru_odmitne_polozku`

**Příprava:** Surové tělo importu se dvěma položkami (`NaN` v kcal, `Infinity` v porci).

**Požadovaný assert contract:** Obě položky mají kód `number_invalid`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-694c38139500ac0b"></a>
#### 27. Špatná obálka importu vrátí 422

**ID:** `SYMBOL-694c38139500ac0b` · **Funkce:** `525–528` · **Dekorátor:** ř. 515–524 · **Původní název:** `test_import_zla_obalka_422`

**Příprava:** Parametrizace osmi obálek (jiný formát, nepodporovaná verze včetně textu a `True`, chybějící nebo špatné `items`, neznámé pole, seznam místo objektu).

**Požadovaný assert contract:** Status 422, `error` má očekávaný kód a `message` je neprázdná.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-6852de95f0447bb4"></a>
#### 28. Limity importu

**ID:** `SYMBOL-6852de95f0447bb4` · **Funkce:** `531–543` · **Původní název:** `test_import_limity`

**Příprava:** Import 501 položek; neplatný JSON; neplatné bajty; vnoření 200 000 závorek; soubor větší než `MAX_BYTES`.

**Požadovaný assert contract:** 501 položek vrátí 422 `too_many_items`; oba neplatné vstupy 422 `json_invalid`; vnoření 422; velký soubor 413 `payload_too_large`; katalog je pak prázdný (`total` 0).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-131fd393eaa1c1ea"></a>
#### 29. Duplicity: přeskočit a doplnit

**ID:** `SYMBOL-131fd393eaa1c1ea` · **Funkce:** `546–577` · **Původní název:** `test_import_duplicity_preskocit_a_doplnit`

**Příprava:** Jídla „Rohlík“ (1 ks, 24 g, kcal `None`) a „Pizza“ (1 porce); import pěti položek (rohlík velkými písmeny s kcal 125, rohlík s mezerami, pizza 2 porce, „Nové“, „Ryze“); pak import prvních tří s `fill_empty=[0, 2]`; pak znovu první s `fill_empty=[0]`.

**Požadovaný assert contract:** První import: duplicita existující, duplicita v souboru, duplicita existující, vytvořeno, vytvořeno; první položka ukazuje na rohlík. Doplnění: položka 0 `filled` jen s polem `kcal`, položka 2 odmítnuta `fill_portion_mismatch`; rohlík má sacharidy 24 a kcal 125, pizza kcal `None`. Třetí import: `nothing_to_fill`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Komentář u položky „Ryze“ zmiňuje diakritiku; jídlo „Rýže“ případ nezakládá, takže porovnání s diakritikou tu neprobíhá. Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-8695a8290d5ecb04"></a>
#### 30. Zkušební import nic nezapíše

**ID:** `SYMBOL-8695a8290d5ecb04` · **Funkce:** `580–586` · **Původní název:** `test_import_dry_run_nic_nezapise`

**Příprava:** Import dvou položek (dobrá, se značkou) s `dry_run=true`.

**Požadovaný assert contract:** `dry_run` je `True`; stavy vytvořeno a odmítnuto; první `meal_id` je `None`; katalog je prázdný.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-ca8370f29606ab34"></a>
#### 31. Import respektuje strop sacharidů uživatele

**ID:** `SYMBOL-ca8370f29606ab34` · **Funkce:** `589–594` · **Původní název:** `test_import_strop_sacharidu_uzivatele`

**Příprava:** Profil se `carbs_max_g` 100 přes `db`; import položky se 150 g sacharidů.

**Požadovaný assert contract:** Položka má kód `carbs_over_user_limit`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-bf479c83143a28a7"></a>
#### 32. Klíč koliduje se smazaným jídlem

**ID:** `SYMBOL-bf479c83143a28a7` · **Funkce:** `597–604` · **Původní název:** `test_import_klic_koliduje_se_smazanym`

**Příprava:** Jídlo „Guláš“ s klíčem `gulas`; jeho smazání; import téhož názvu.

**Požadovaný assert contract:** Položka je vytvořená a nové jídlo má klíč `gulas_2`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-304dd4846b397830"></a>
#### 33. Omezovač četnosti importu

**ID:** `SYMBOL-304dd4846b397830` · **Funkce:** `608–613` · **Dekorátor:** ř. 607 · **Původní název:** `test_import_rate_limit`

**Příprava:** Marker `rate_limit_on` (podle `backend/pytest.ini` conftest pro tento test omezovač nechá zapnutý); 10 importů prázdného souboru, pak jedenáctý.

**Požadovaný assert contract:** Prvních 10 vrátí 200, jedenáctý 429.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-069dd120ef27060d"></a>
#### 34. Jídlo cizího uživatele není duplicita

**ID:** `SYMBOL-069dd120ef27060d` · **Funkce:** `616–628` · **Původní název:** `test_import_cizi_uzivatel_neni_duplicita`

**Příprava:** Přes `db` cizí uživatel a jeho jídlo „Tajné jídlo“; import téhož názvu.

**Požadovaný assert contract:** Položka je vytvořená.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Testovací e-mail cizího uživatele se neopisuje. Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-8bfce0e4cfd8a811"></a>
#### 35. Přesunuto do soukromé části testu

**ID:** `SYMBOL-8bfce0e4cfd8a811` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_export_round_trip`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_t2b_makra_katalog_2026_09_29.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-d4b1583f54cb1af6"></a>
#### 36. Export věrně i nestandardní jednotku

**ID:** `SYMBOL-d4b1583f54cb1af6` · **Funkce:** `636–643` · **Původní název:** `test_export_verne_i_nestandardni_jednotku`

**Příprava:** Jídlo „Plátek sýra“ s jednotkou `plátek`; export; import exportovaných položek.

**Požadovaný assert contract:** Export má jednotku `plátek`; import ji odmítne s kódem `unit_invalid`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, validaci nebo import a export katalogu, ne výpočet).

<a id="symbol-9afb42242366b210"></a>
#### 37. Přesunuto do soukromé části testu

**ID:** `SYMBOL-9afb42242366b210` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_vzor_ma_5_polozek_vsechny_jednotky_a_projde`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_t2b_makra_katalog_2026_09_29.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-t2b-makra-katalog-2026-09-29"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_t2b_makra_katalog_2026_09_29.py` · **Umístění:** `1–645` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje plán T2-B (body T1-09, T1-10, T1-34, rozhodnutí O4a, O4b, O5) a tvrzení, že testy modulu před T2-B spadnou (historické tvrzení). Importuje modely jídla, záznamu jídla a profilu, pravidla formátu katalogu a službu `meal_nutrition`; definuje kořen repozitáře `ROOT` a adresy endpointů; cestu ke vzorovému souboru commit `700456a50` odebral spolu se třemi případy nad ním. Modul je rozdělen do oddílů A až G.

<a id="symbol-8bc1f7e16659b9ac"></a>
#### `_file`

**ID:** `SYMBOL-8bc1f7e16659b9ac` · **Umístění:** `39–40` · **Role:** pomocná definice

Vstupy seznam položek a další klíče. Vrátí obálku importu s formátem `FORMAT_ID`, verzí 1 a položkami. Podle výskytu jména ve zdroji ho používá 9 z 37 případů modulu (č. 25, 28, 29, 30, 31, 32, 33, 34, 36).

<a id="symbol-101078d774abe1f6"></a>
#### `_item`

**ID:** `SYMBOL-101078d774abe1f6` · **Umístění:** `43–46` · **Role:** pomocná definice

Vstupy název (výchozí „Test jídlo“) a další pole. Vrátí položku 100 g doplněnou o zadaná pole. Podle výskytu jména ve zdroji ho používají 4 z 37 případů modulu (č. 25, 28, 30, 31).

<a id="symbol-c8fba0970ed353a1"></a>
#### `_import`

**ID:** `SYMBOL-c8fba0970ed353a1` · **Umístění:** `49–54` · **Role:** pomocná definice

Asynchronní; vstupy klient, hlavičky, dokument a parametry dotazu. Bajty nebo text pošle beze změny, jinak serializuje JSON; pošle POST na adresu importu s hlavičkou `Content-Type: application/json` a vrátí odpověď bez aserce. Podle výskytu jména ve zdroji ho používá 13 z 37 případů modulu (č. 22, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36).

<a id="symbol-d8df1e2ec3ee3ea1"></a>
#### `_create_meal`

**ID:** `SYMBOL-d8df1e2ec3ee3ea1` · **Umístění:** `57–67` · **Role:** pomocná definice

Asynchronní; vstupy klient, hlavičky a pole jídla. Složí jídlo (náhodný klíč `t2b_…`, název „Rýže“, 100 g), pošle POST, aserce vyžaduje 201 a vrátí JSON odpovědi. Podle výskytu jména ve zdroji ho používá 13 z 37 případů modulu (č. 4, 6, 10, 12, 13, 14, 15, 16, 17, 19, 29, 32, 36).

<a id="symbol-90c4d6e0564dd2db"></a>
#### `_migrace_0095`

**ID:** `SYMBOL-90c4d6e0564dd2db` · **Umístění:** `74–80` · **Role:** pomocná definice

Bez vstupu. Načte soubor `migrations/versions/0095_makra_jidel_a_snimek.py` přes `importlib` jako modul a vrátí ho (spustí jen kód nejvyšší úrovně souboru). Podle výskytu jména ve zdroji ho používají 3 z 37 případů modulu (č. 1, 2, 3).

<a id="symbol-13d6d8b62aee2493"></a>
#### `test_migrace_0095_upgrade_downgrade_idempotentni._beh` (vnořená funkce)

**ID:** `SYMBOL-13d6d8b62aee2493` · **Umístění:** `118–122` · **Role:** pomocná definice · **Vlastník:** [případ 2.3 `test_migrace_0095_upgrade_downgrade_idempotentni`](#symbol-2d136e28a8018ccf)

Synchronní vnořená funkce; vstupy synchronní spojení a seznam kroků. V kontextu Alembic `Operations` zavolá na modulu migrace postupně funkce podle jmen kroků. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 132, 137.

<a id="symbol-963c2a2e3c5db145"></a>
#### `test_migrace_0095_upgrade_downgrade_idempotentni._stav` (vnořená funkce)

**ID:** `SYMBOL-963c2a2e3c5db145` · **Umístění:** `124–130` · **Role:** pomocná definice · **Vlastník:** [případ 2.3 `test_migrace_0095_upgrade_downgrade_idempotentni`](#symbol-2d136e28a8018ccf)

Synchronní vnořená funkce; vstup synchronní spojení. Přes `sa.inspect` vrátí trojici: jména sloupců jídel, jména sloupců záznamů jídel a jména kontrolních omezení jídel. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 133, 138.

<a id="symbol-8aa5f944f2ff0001"></a>
#### `_bez_volatilnich`

**ID:** `SYMBOL-8aa5f944f2ff0001` · **Umístění:** `250–255` · **Role:** pomocná definice

Vstup libovolná hodnota. Rekurzivně odstraní ze slovníků klíče z `_VOLATILE` (ID návrhu, časy vzniku a vypršení, `id`, `created_at`) a projde seznamy; jiné hodnoty vrátí beze změny. Podle výskytu jména ve zdroji ho používá 1 z 37 případů modulu (č. 10).

<a id="symbol-2f96e6002222fe51"></a>
#### `_event`

**ID:** `SYMBOL-2f96e6002222fe51` · **Umístění:** `297–307` · **Role:** pomocná definice

Asynchronní; vstupy klient, hlavičky a pole záznamu. Složí záznam jídla (aktuální čas, 150 g, nový klíč idempotence), pošle POST na `/api/v1/meal-events/`, aserce vyžaduje 201 a vrátí JSON. Podle výskytu jména ve zdroji ho používá 6 z 37 případů modulu (č. 12, 13, 14, 15, 16, 19).

## Modul 3: `test_testy_neposilaji_postu_2026_09_21.py`

**Zdroj:** `backend/tests/test_testy_neposilaji_postu_2026_09_21.py`

Serverový modul z 21. 9. 2026 hlídá, že testy nepošlou skutečný e-mail. Docstring popisuje incident: brána K2 běžela uvnitř produkčního kontejneru se skutečným `.env`, test hlášení pádu zavolal `/api/v1/crash-report` a nový odesílač přes `aiosmtplib` poštu odeslal. Měří dvě vrstvy: conftest maže proměnné `SMTP_*` z prostředí (případy 1 a 2) a router hlášení pádu sám odmítne odesílat pod pytestem ([`bezi_testy`](../backend/hlaseni-padu.md#symbol-0ff1a26216943793), [`smtp_configured`](../backend/hlaseni-padu.md#symbol-ef0dec153de8e032), [`_send_crash_email`](../backend/hlaseni-padu.md#symbol-42b9ffded7f51cf3); případy 3 až 5); případy 6 a 7 simulují běh mimo pytest. Testovací adresy a heslo nastavené přes `monkeypatch` se neopisují. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Jediný asynchronní případ má dekorátor `pytest.mark.asyncio`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-f293ed16d4eaf525"></a>
#### 1. Conftest vymazal poštovní proměnné z prostředí

**ID:** `SYMBOL-f293ed16d4eaf525` · **Funkce:** `46–53` · **Dekorátor:** ř. 43–45 · **Původní název:** `test_conftest_vymazal_smtp_z_prostredi`

**Příprava:** Parametrizace čtyř jmen: `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_HOST`, `CRASH_REPORT_EMAIL_TO`.

**Požadovaný assert contract:** `os.environ.get(jméno, "")` je prázdný řetězec.

**Meze:** Výsledek závisí na conftestu, který modul jménem nežádá; podle docstringu modulu je to hlavní pojistka. Conftest se zde nečetl. Vazba: bez CALC karty (případ kontroluje, že testy neodesílají poštu, ne výpočet).

<a id="symbol-e9cb1f40d5fc2e95"></a>
#### 2. Conftest maže natvrdo, ne přes setdefault

**ID:** `SYMBOL-e9cb1f40d5fc2e95` · **Funkce:** `56–74` · **Původní název:** `test_conftest_maze_natvrdo_a_ne_setdefault`

**Příprava:** Přečte text `backend/tests/conftest.py`.

**Požadovaný assert contract:** Text obsahuje přiřazení prázdného řetězce `os.environ[_promenna] = ""` a neobsahuje `os.environ.setdefault(_promenna`.

**Meze:** Jen textová kontrola conftestu (podle komentáře nahradila dřívější falešně červenou kontrolu okolí). Conftest se zde nečetl. Vazba: bez CALC karty (případ kontroluje, že testy neodesílají poštu, ne výpočet).

<a id="symbol-86fdf069a09fa10b"></a>
#### 3. Kód pozná běh pod pytestem

**ID:** `SYMBOL-86fdf069a09fa10b` · **Funkce:** `82–83` · **Původní název:** `test_kod_pozna_ze_bezi_pod_pytestem`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:**  [`bezi_testy`](../backend/hlaseni-padu.md#symbol-0ff1a26216943793) vrátí `True`.

**Meze:** Výsledek závisí na proměnných prostředí, které pytest nastavuje; zde se nespouštělo. Vazba: bez CALC karty (případ kontroluje, že testy neodesílají poštu, ne výpočet).

<a id="symbol-a51c3a6ef3a5bfd6"></a>
#### 4. Pod pytestem není pošta nastavená ani s vyplněnými údaji

**ID:** `SYMBOL-a51c3a6ef3a5bfd6` · **Funkce:** `86–97` · **Původní název:** `test_smtp_configured_je_pod_pytestem_vzdy_false`

**Příprava:** Přes `monkeypatch` nastaví v routeru testovací uživatele SMTP, heslo a příjemce hlášení (tři atributy); `SMTP_HOST` nenastavuje.

**Požadovaný assert contract:**  [`smtp_configured`](../backend/hlaseni-padu.md#symbol-ef0dec153de8e032) vrátí `False`.

**Meze:** Docstring tvrdí, že nastaví SMTP tak, jak ho vidí produkční kontejner. Kód ale nenastaví `SMTP_HOST`, který podle komentáře u případu 6 (VV-S1) patří k plné konfiguraci a případ 6 ho nastavuje; výsledek `False` tak může vzniknout i chybějícím hostitelem. Platí kód (FIND-D3-1830). Vazba: bez CALC karty (případ kontroluje, že testy neodesílají poštu, ne výpočet).

<a id="symbol-f63835ddf19b5191"></a>
#### 5. Odeslání se pod pytestem ani nepokusí

**ID:** `SYMBOL-f63835ddf19b5191` · **Funkce:** `101–125` · **Dekorátor:** ř. 100 · **Původní název:** `test_odeslani_se_pod_pytestem_ani_nepokusi`

**Příprava:** Stejné tři atributy jako případ 4; `aiosmtplib.send` nahradí vnořená funkce [`test_odeslani_se_pod_pytestem_ani_nepokusi._spion`](#symbol-0808ffdd3ce53445), která zapisuje argumenty do seznamu `pokusy`; zpráva hlášení pádu s chybou „boom“ a verzí 1.0.

**Požadovaný assert contract:** Po `await` [`_send_crash_email`](../backend/hlaseni-padu.md#symbol-42b9ffded7f51cf3) je seznam `pokusy` prázdný.

**Meze:** Asynchronní s `pytest.mark.asyncio`. Ani zde se `SMTP_HOST` nenastavuje. Vazba: bez CALC karty (případ kontroluje, že testy neodesílají poštu, ne výpočet).

<a id="symbol-3cfd09cba95a7971"></a>
#### 6. Mimo pytest se plná konfigurace respektuje

**ID:** `SYMBOL-3cfd09cba95a7971` · **Funkce:** `133–151` · **Zmrazený rozsah (historie):** `133–148` · **Původní název:** `test_mimo_pytest_se_konfigurace_pořád_respektuje`

**Příprava:** Odstraní `PYTEST_CURRENT_TEST` a `PYTEST_VERSION`; nastaví v routeru hostitele, uživatele, heslo a příjemce (čtyři atributy).

**Požadovaný assert contract:**  [`bezi_testy`](../backend/hlaseni-padu.md#symbol-0ff1a26216943793) vrátí `False` a [`smtp_configured`](../backend/hlaseni-padu.md#symbol-ef0dec153de8e032) `True`.

**Meze:** Simulace bez pytestu jen přes proměnné prostředí; nic se neodesílá. Vazba: bez CALC karty (případ kontroluje, že testy neodesílají poštu, ne výpočet).

<a id="symbol-628fc9f4b4c1afce"></a>
#### 7. Mimo pytest bez konfigurace se neposílá

**ID:** `SYMBOL-628fc9f4b4c1afce` · **Funkce:** `154–160` · **Zmrazený rozsah (historie):** `151–157` · **Původní název:** `test_mimo_pytest_bez_konfigurace_porad_neposila`

**Příprava:** Odstraní obě proměnné pytestu; uživatele a heslo SMTP nastaví na prázdné řetězce.

**Požadovaný assert contract:**  [`smtp_configured`](../backend/hlaseni-padu.md#symbol-ef0dec153de8e032) vrátí `False`.

**Meze:** Docstring zmiňuje i oznámení důvodu; test kontroluje jen návratovou hodnotu. Vazba: bez CALC karty (případ kontroluje, že testy neodesílají poštu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-testy-neposilaji-postu-2026-09-21"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_testy_neposilaji_postu_2026_09_21.py` · **Umístění:** `1–160` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje incident z 21. 9. 2026 (čtyři e-maily z testů), poučení a dvě vrstvy ochrany. Importuje router `crash_report`. Oddíly: vrstva 1 (conftest), vrstva 2 (kód), provoz se nesmí rozbít.

<a id="symbol-0808ffdd3ce53445"></a>
#### `test_odeslani_se_pod_pytestem_ani_nepokusi._spion` (vnořená funkce)

**ID:** `SYMBOL-0808ffdd3ce53445` · **Umístění:** `113–114` · **Role:** pomocná definice · **Vlastník:** [případ 3.5 `test_odeslani_se_pod_pytestem_ani_nepokusi`](#symbol-f63835ddf19b5191)

Asynchronní vnořená funkce s libovolnými argumenty; připojí poziční argumenty do seznamu `pokusy` případu a vrátí `None`. Nahrazuje `aiosmtplib.send`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 116.

## Modul 4: `test_text_souhlasu_v5_2026_09_23.py`

**Zdroj:** `backend/tests/test_text_souhlasu_v5_2026_09_23.py`

Serverový modul z 23. 9. 2026 hlídá, že texty souhlasu ve verzi 5 říkají, co kód dělá se lhůtou pro nové potvrzení (varianta C3). Čte soubor `backend/consent_texts.json` přes [`_katalog`](#symbol-a8038cd800ae4032) a [`_telo`](#symbol-004dd66acc21d1a5) (jen jazyk `cs`) a seznamy účelů `ZASTAVITELNE_PO_LHUTE` a `NIKDY_NEZASTAVOVAT` z [`reconsent_policy`](../backend/souhlasy-lhuta.md). Docstring výslovně uvádí, že test neposuzuje právní správnost textu, jen shodu textu s chováním kódu. Konstanty modulu: očekávaná verze 5, šablona věty o lhůtě s dosazeným počtem dnů, nadpis odstavce o lhůtě a sedm zakázaných tvrzení o mazání. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-89f486b9f55cf0a0"></a>
#### 1. Verze katalogu textů je 5

**ID:** `SYMBOL-89f486b9f55cf0a0` · **Funkce:** `109–118` · **Původní název:** `test_verze_katalogu_je_5`

**Příprava:** Načte katalog přes [`_katalog`](#symbol-a8038cd800ae4032).

**Požadovaný assert contract:** Klíč `version` se rovná 5.

**Meze:** Čte `backend/consent_texts.json` za běhu (zde nečteno); počet účelů tedy ze zdroje testu neplyne. Vazba: bez CALC karty (případ kontroluje shodu textu souhlasu s nastavením a seznamy účelů, ne výpočet).

<a id="symbol-624fde8715e3b664"></a>
#### 2. Texty existují pro účely z obou seznamů

**ID:** `SYMBOL-624fde8715e3b664` · **Funkce:** `121–129` · **Původní název:** `test_texty_existuji_pro_vsechny_ucely_z_obou_seznamu`

**Příprava:** Načte české texty a oba seznamy účelů.

**Požadovaný assert contract:** Žádný účel z obou seznamů v českých textech nechybí.

**Meze:** Čte `backend/consent_texts.json` za běhu (zde nečteno); počet účelů tedy ze zdroje testu neplyne. Vazba: bez CALC karty (případ kontroluje shodu textu souhlasu s nastavením a seznamy účelů, ne výpočet).

<a id="symbol-d8189d388aa0ee44"></a>
#### 3. Zastavitelný účel říká, co se po lhůtě stane

**ID:** `SYMBOL-d8189d388aa0ee44` · **Funkce:** `134–148` · **Dekorátor:** ř. 133 · **Původní název:** `test_zastavitelny_ucel_rika_co_se_po_lhute_stane`

**Příprava:** Parametrizace přes účely ze seznamu `ZASTAVITELNE_PO_LHUTE` v [`reconsent_policy`](../backend/souhlasy-lhuta.md) (seřazené). Lhůta se čte z `settings.reconsent_lhuta_dnu` přes [`_lhuta_dnu`](#symbol-6dae243879049883); při `None` se případ přeskočí.

**Požadovaný assert contract:** Tělo textu obsahuje větu o lhůtě s dosazeným počtem dnů a nadpis odstavce o lhůtě.

**Meze:** Čte `backend/consent_texts.json` za běhu (zde nečteno); počet účelů tedy ze zdroje testu neplyne. Vazba: bez CALC karty (případ kontroluje shodu textu souhlasu s nastavením a seznamy účelů, ne výpočet).

<a id="symbol-db0d299cac0efa6c"></a>
#### 4. V textu není jiné číslo lhůty než v nastavení

**ID:** `SYMBOL-db0d299cac0efa6c` · **Funkce:** `152–161` · **Dekorátor:** ř. 151 · **Původní název:** `test_v_textu_neni_jine_cislo_lhuty_nez_v_configu`

**Příprava:** Parametrizace přes účely ze seznamu `ZASTAVITELNE_PO_LHUTE` v [`reconsent_policy`](../backend/souhlasy-lhuta.md) (seřazené). Lhůta se čte z `settings.reconsent_lhuta_dnu` přes [`_lhuta_dnu`](#symbol-6dae243879049883); při `None` se případ přeskočí.

**Požadovaný assert contract:** Množina čísel nalezených výrazem `do (\d+) dn` v těle je přesně `{dnu}`.

**Meze:** Čte `backend/consent_texts.json` za běhu (zde nečteno); počet účelů tedy ze zdroje testu neplyne. Vazba: bez CALC karty (případ kontroluje shodu textu souhlasu s nastavením a seznamy účelů, ne výpočet).

<a id="symbol-20e295ca14b59ac5"></a>
#### 5. Odstavec o lhůtě netvrdí, že se data smažou

**ID:** `SYMBOL-20e295ca14b59ac5` · **Funkce:** `165–181` · **Dekorátor:** ř. 164 · **Původní název:** `test_odstavec_o_lhute_netvrdi_ze_se_data_smazou`

**Příprava:** Parametrizace přes účely ze seznamu `ZASTAVITELNE_PO_LHUTE` v [`reconsent_policy`](../backend/souhlasy-lhuta.md) (seřazené). Z těla vyřízne část za nadpisem odstavce o lhůtě (malými písmeny).

**Požadovaný assert contract:** Odstavec neobsahuje žádné ze sedmi zakázaných tvrzení o mazání a obsahuje „nic se nesmaže“.

**Meze:** Čte `backend/consent_texts.json` za běhu (zde nečteno); počet účelů tedy ze zdroje testu neplyne. Lhůtu případ nečte. Vazba: bez CALC karty (případ kontroluje shodu textu souhlasu s nastavením a seznamy účelů, ne výpočet).

<a id="symbol-80e4535f4aec0411"></a>
#### 6. Nezastavitelný účel větu o lhůtě nemá

**ID:** `SYMBOL-80e4535f4aec0411` · **Funkce:** `186–207` · **Dekorátor:** ř. 185 · **Původní název:** `test_nezastavitelny_ucel_vetu_o_lhute_nema`

**Příprava:** Parametrizace přes účely ze seznamu `NIKDY_NEZASTAVOVAT` (seřazené). Lhůta se čte z `settings.reconsent_lhuta_dnu` přes [`_lhuta_dnu`](#symbol-6dae243879049883); při `None` se případ přeskočí.

**Požadovaný assert contract:** Tělo neobsahuje větu o lhůtě, nadpis odstavce o lhůtě ani text „do N dn“ s číslem lhůty.

**Meze:** Čte `backend/consent_texts.json` za běhu (zde nečteno); počet účelů tedy ze zdroje testu neplyne. Jména účelů v docstringu jsou tvrzení autora; seznam se zde nečetl. Vazba: bez CALC karty (případ kontroluje shodu textu souhlasu s nastavením a seznamy účelů, ne výpočet).

<a id="symbol-31481d0c109aecf5"></a>
#### 7. Text říká, že alarmy na mlčení nezávisí

**ID:** `SYMBOL-31481d0c109aecf5` · **Funkce:** `215–231` · **Dekorátor:** ř. 211–214 · **Původní název:** `test_text_rika_ze_alarmy_na_mlceni_nezavisi`

**Příprava:** Parametrizace přes sjednocení obou seznamů účelů (seřazené); tělo malými písmeny.

**Požadovaný assert contract:** Tělo obsahuje podřetězce „alarm“ a „nezastav“.

**Meze:** Čte `backend/consent_texts.json` za běhu (zde nečteno); počet účelů tedy ze zdroje testu neplyne. Kontrola dvou podřetězců je užší než tvrzení docstringu o obsahu věty. Vazba: bez CALC karty (případ kontroluje shodu textu souhlasu s nastavením a seznamy účelů, ne výpočet).

<a id="symbol-711d9d2520f71ff5"></a>
#### 8. Otázky pro právníka jsou v souboru zapsané

**ID:** `SYMBOL-711d9d2520f71ff5` · **Funkce:** `234–244` · **Původní název:** `test_otazky_na_pravnika_jsou_v_souboru_zapsane`

**Příprava:** Načte `_meta` katalogu.

**Požadovaný assert contract:** Klíč `k_overeni_pravnikem_2026_09_23` je neprázdný seznam.

**Meze:** Čte `backend/consent_texts.json` za běhu (zde nečteno); počet účelů tedy ze zdroje testu neplyne. Obsah otázek se nehodnotí. Vazba: bez CALC karty (případ kontroluje shodu textu souhlasu s nastavením a seznamy účelů, ne výpočet).

<a id="symbol-0119efe80724ce68"></a>
#### 9. Texty zatím existují jen česky

**ID:** `SYMBOL-0119efe80724ce68` · **Funkce:** `247–256` · **Původní název:** `test_texty_zatim_existuji_jen_cesky`

**Příprava:** Načte klíče `locales` katalogu.

**Požadovaný assert contract:** Množina jazyků je přesně `{"cs"}`.

**Meze:** Čte `backend/consent_texts.json` za běhu (zde nečteno); počet účelů tedy ze zdroje testu neplyne. Vazba: bez CALC karty (případ kontroluje shodu textu souhlasu s nastavením a seznamy účelů, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-text-souhlasu-v5-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_text_souhlasu_v5_2026_09_23.py` · **Umístění:** `1–260` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález (texty verze 4 o lhůtě varianty C3 mlčely) a pět hlídaných pravidel. Importuje `settings` a službu `reconsent_policy`; definuje cestu k `consent_texts.json` v kořeni `backend/`, očekávanou verzi 5, jazyk `cs`, šablonu věty, nadpis odstavce a n-tici zakázaných tvrzení o mazání.

<a id="symbol-a8038cd800ae4032"></a>
#### `_katalog`

**ID:** `SYMBOL-a8038cd800ae4032` · **Umístění:** `83–84` · **Role:** pomocná definice

Bez vstupu. Načte a vrátí `consent_texts.json` jako slovník. Podle výskytu jména ve zdroji ho používají 4 z 9 případů modulu (č. 1, 2, 8, 9); dále helper [`_telo`](#symbol-004dd66acc21d1a5).

<a id="symbol-004dd66acc21d1a5"></a>
#### `_telo`

**ID:** `SYMBOL-004dd66acc21d1a5` · **Umístění:** `87–89` · **Role:** pomocná definice

Vstup jméno účelu. Vrátí `body` položky účelu v jazyce `cs`. Podle výskytu jména ve zdroji ho používá 5 z 9 případů modulu (č. 3, 4, 5, 6, 7).

<a id="symbol-6dae243879049883"></a>
#### `_lhuta_dnu`

**ID:** `SYMBOL-6dae243879049883` · **Umístění:** `92–105` · **Role:** pomocná definice

Bez vstupu. Přečte `settings.reconsent_lhuta_dnu`; při `None` zavolá `pytest.skip` (případ se přeskočí), jinak vrátí celé číslo. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 3, 4, 6).

## Modul 5: `test_timezone_audit_codex2_2026_07.py`

**Zdroj:** `backend/tests/test_timezone_audit_codex2_2026_07.py`

Serverový modul AUDIT-CODEX-2 (červenec 2026, část D) hlídá časové zóny bez DB: odmítnutí naivního času tepu ve schématu `HRPoint` a převod na UTC (D1), polootevřené okno reportu (D2), pražský den převedený na hranice UTC (D3), datum začátku období pro Oura (D4) a dnešní pražský den (D5). Volá [`ensure_utc`](../backend/health-connect-ingest-cas.md), [`prague_date_range_to_utc`](../backend/health-connect-ingest-cas.md), [`today_prague`](../backend/health-connect-ingest-cas.md), [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de) a [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6). Pomocná funkce [`_utc`](#symbol-b1b640a561ea7a85) skládá časy v UTC. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-e7e46edfb4e9489c"></a>
#### 1. HRPoint odmítne naivní čas

**ID:** `SYMBOL-e7e46edfb4e9489c` · **Funkce:** `45–48` · **Původní název:** `test_d1_hrpoint_rejects_naive_timestamp`

**Příprava:** Bod tepu s časem bez zóny `2026-07-09T06:00:00`.

**Požadovaný assert contract:** Konstrukce `HRPoint` vyhodí `ValidationError`.

**Meze:** Že API vrátí 422, uvádí jen docstring; endpoint se zde nevolá. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-c2648446a3f8b943"></a>
#### 2. HRPoint přijme čas se Z

**ID:** `SYMBOL-c2648446a3f8b943` · **Funkce:** `51–54` · **Původní název:** `test_d1_hrpoint_accepts_utc_z`

**Příprava:** Bod s časem `2026-07-09T06:00:00Z`.

**Požadovaný assert contract:** Čas má zónu a po [`ensure_utc`](../backend/health-connect-ingest-cas.md) se rovná 9. 7. 2026 6:00 UTC.

**Meze:** Jen schéma a převod. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-cf02036281e15df0"></a>
#### 3. Čas 6:00 UTC v létě patří do 8:00 v Praze

**ID:** `SYMBOL-cf02036281e15df0` · **Funkce:** `57–62` · **Původní název:** `test_d1_utc_reading_buckets_to_0800_prague_summer`

**Příprava:** Bod s časem 6:00 UTC 9. 7. 2026; [`ensure_utc`](../backend/health-connect-ingest-cas.md) a [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de).

**Požadovaný assert contract:** Místní čas je `08:00` a datum `2026-07-09`.

**Meze:** Jen převod času; report se nesestavuje. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-1bac7a017401f757"></a>
#### 4. Čas s posunem +02:00 se převede na UTC

**ID:** `SYMBOL-1bac7a017401f757` · **Funkce:** `65–70` · **Původní název:** `test_d1_offset_timestamp_normalizes_to_utc_then_buckets`

**Příprava:** Bod s časem `2026-07-09T08:00:00+02:00`.

**Požadovaný assert contract:** Po [`ensure_utc`](../backend/health-connect-ingest-cas.md) je čas 6:00 UTC a místní čas `08:00`.

**Meze:** Jen převod času. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-7a33eb520321b131"></a>
#### 5. Čas 6:00 UTC v zimě patří do 7:00 v Praze

**ID:** `SYMBOL-7a33eb520321b131` · **Funkce:** `73–76` · **Původní název:** `test_d1_utc_reading_buckets_to_0700_prague_winter`

**Příprava:** Bod s časem 6:00 UTC 9. 1. 2026.

**Požadovaný assert contract:** Místní čas je `07:00`.

**Meze:** Jen převod času. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-ea81c1261b60d542"></a>
#### 6. Konec období je pražská půlnoc

**ID:** `SYMBOL-ea81c1261b60d542` · **Funkce:** `83–87` · **Původní název:** `test_d2_period_to_is_prague_midnight`

**Příprava:** Půlnoc 16. 7. 2026 v zóně `REPORT_TZ` převedená na UTC.

**Požadovaný assert contract:** Po [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de) je čas `00:00` a datum 16. 7. 2026.

**Meze:** Okno reportu se nesestavuje. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-d92a801541df7de4"></a>
#### 7. Záznam přesně na konci období je vně

**ID:** `SYMBOL-d92a801541df7de4` · **Funkce:** `90–101` · **Původní název:** `test_d2_reading_exactly_at_period_to_excluded`

**Příprava:** Konec období jako v případě 6; záznam přesně v něm a záznam o 5 minut dřív.

**Požadovaný assert contract:** Záznam na konci období nesplní `<` vůči konci, záznam o 5 minut dřív ano; záznam na konci splní `<=` (komentář: původní chyba).

**Meze:** Případ produkční funkci nevolá; porovnává jen hodnoty `datetime` sestavené v testu. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-d5eb6f19f97f73df"></a>
#### 8. Zimní hranice půlnoci

**ID:** `SYMBOL-d5eb6f19f97f73df` · **Funkce:** `104–108` · **Původní název:** `test_d2_winter_midnight_boundary`

**Příprava:** Půlnoc 16. 1. 2026 v zóně `REPORT_TZ` převedená na UTC.

**Požadovaný assert contract:** Místní čas je `00:00` a čas není menší sám než sebe.

**Meze:** Druhá aserce porovnává hodnotu sama se sebou. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-d178e48092ab798a"></a>
#### 9. Pražský rozsah dnů v létě

**ID:** `SYMBOL-d178e48092ab798a` · **Funkce:** `115–119` · **Původní název:** `test_d3_prague_range_summer_cest`

**Příprava:**  [`prague_date_range_to_utc`](../backend/health-connect-ingest-cas.md) pro 6. až 9. 7. 2026.

**Požadovaný assert contract:** Začátek je 5. 7. 22:00 UTC a konec 9. 7. 21:59:59 UTC.

**Meze:** Jen převod hranic. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-f19256f4897fd3e7"></a>
#### 10. Pražský rozsah dnů v zimě

**ID:** `SYMBOL-f19256f4897fd3e7` · **Funkce:** `122–126` · **Původní název:** `test_d3_prague_range_winter_cet`

**Příprava:**  [`prague_date_range_to_utc`](../backend/health-connect-ingest-cas.md) pro 6. až 9. 1. 2026.

**Požadovaný assert contract:** Začátek je 5. 1. 23:00 UTC a konec 9. 1. 22:59:59 UTC.

**Meze:** Jen převod hranic. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-7a2e1c6fa92ebde2"></a>
#### 11. Pražský den se liší od dne UTC

**ID:** `SYMBOL-7a2e1c6fa92ebde2` · **Funkce:** `129–135` · **Původní název:** `test_d3_prague_range_differs_from_naive_utc_day_window`

**Příprava:** Začátek rozsahu z případu 9 a půlnoc 6. 7. 2026 v UTC.

**Požadovaný assert contract:** Hodnoty se liší a rozdíl je 2 hodiny.

**Meze:** Původní okno Oura uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-f40cfc4717f9c5ae"></a>
#### 12. Začátek období pro Oura v létě podle pražského dne

**ID:** `SYMBOL-f40cfc4717f9c5ae` · **Funkce:** `142–152` · **Původní název:** `test_d4_oura_from_date_prague_not_utc_summer`

**Příprava:** Dnešek 16. 7. 2026 v `REPORT_TZ` a [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) se 14 dny.

**Požadovaný assert contract:** Datum UTC začátku je 1. 7. 2026, místní datum přes [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de) 2. 7. 2026; dnešek má datum 16. 7.

**Meze:** Volání Oura se zde neprovádí; jde o datum začátku období. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-12453bd0b37b61e5"></a>
#### 13. Začátek období pro Oura v zimě

**ID:** `SYMBOL-12453bd0b37b61e5` · **Funkce:** `155–161` · **Původní název:** `test_d4_oura_from_date_winter_no_shift`

**Příprava:** Dnešek 16. 1. 2026 a [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) se 14 dny.

**Požadovaný assert contract:** Datum UTC začátku je 1. 1. 2026 a místní datum 2. 1. 2026.

**Meze:** Jméno případu říká „no_shift“, docstring i aserce ale dokládají posun data UTC o den; popis se řídí asercemi. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-69ae6100ef8b5c0f"></a>
#### 14. Princip pražského dne v létě

**ID:** `SYMBOL-69ae6100ef8b5c0f` · **Funkce:** `168–170` · **Původní název:** `test_d5_prague_date_principle_summer`

**Příprava:** Čas 8. 7. 2026 22:30 UTC převedený do `PRAGUE_TZ`.

**Požadovaný assert contract:** Datum je 9. 7. 2026.

**Meze:** Kontroluje jen převod knihovnou `zoneinfo`; produkční funkci nevolá. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-1a6e102ac7ace0ed"></a>
#### 15. Princip pražského dne v zimě

**ID:** `SYMBOL-1a6e102ac7ace0ed` · **Funkce:** `173–175` · **Původní název:** `test_d5_prague_date_principle_winter`

**Příprava:** Čas 8. 1. 2026 23:30 UTC převedený do `PRAGUE_TZ`.

**Požadovaný assert contract:** Datum je 9. 1. 2026.

**Meze:** Kontroluje jen převod knihovnou `zoneinfo`; produkční funkci nevolá. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-f69d69b747b61150"></a>
#### 16. today_prague vrací pražský den, ne den serveru

**ID:** `SYMBOL-f69d69b747b61150` · **Funkce:** `178–188` · **Původní název:** `test_d5_today_prague_uses_prague_day_not_server_utc`

**Příprava:** Vnořená třída [`test_d5_today_prague_uses_prague_day_not_server_utc._FrozenDatetime`](#symbol-5dd6d24b3ad1e8b9) se zamrzlým `now()` (8. 7. 2026 22:30 UTC) nahradí přes `monkeypatch` `datetime` v modulu `utils.time_utils`.

**Požadovaný assert contract:**  [`today_prague`](../backend/health-connect-ingest-cas.md) vrátí 9. 7. 2026.

**Meze:** Zamrzlý je jen `datetime.now`. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

<a id="symbol-be5055ff1088a414"></a>
#### 17. today_prague vrací datum

**ID:** `SYMBOL-be5055ff1088a414` · **Funkce:** `191–192` · **Původní název:** `test_d5_today_prague_is_a_date`

**Příprava:** Bez přípravy; skutečné hodiny.

**Požadovaný assert contract:** Výsledek [`today_prague`](../backend/health-connect-ingest-cas.md) je instance `date`.

**Meze:** Konkrétní datum se nekontroluje. Vazba: bez CALC karty (případ kontroluje převod času a hranice dne, ne výpočet nad glykémií nebo dávkou).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-timezone-audit-codex2-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_timezone_audit_codex2_2026_07.py` · **Umístění:** `1–192` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje rozsah D1 až D5 bez PostgreSQL, odkazuje na sesterský modul s DB (modul 6) a uvádí letní a zimní posun Prahy. Importuje `utils.time_utils`, z routeru reportu `REPORT_TZ`, `prague_period_start` a `to_local` a schéma `HRPoint`.

<a id="symbol-96c670956511eb58"></a>
#### `setup_schema`

**ID:** `SYMBOL-96c670956511eb58` · **Umístění:** `32–34` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-b1b640a561ea7a85"></a>
#### `_utc`

**ID:** `SYMBOL-b1b640a561ea7a85` · **Umístění:** `37–38` · **Role:** pomocná definice

Vstupy rok, měsíc, den, hodina a volitelně minuty a sekundy. Vrátí `datetime` v UTC. Podle výskytu jména ve zdroji ho používá 8 ze 17 případů modulu (č. 2, 4, 9, 10, 11, 14, 15, 16).

<a id="symbol-5dd6d24b3ad1e8b9"></a>
#### `test_d5_today_prague_uses_prague_day_not_server_utc._FrozenDatetime` (vnořená třída)

**ID:** `SYMBOL-5dd6d24b3ad1e8b9` · **Umístění:** `181–185` · **Role:** pomocná definice · **Vlastník:** [případ 5.16 `test_d5_today_prague_uses_prague_day_not_server_utc`](#symbol-f69d69b747b61150)

Vnořená podtřída `datetime` se zamrzlou metodou `now`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 16) na ř. 187.

<a id="symbol-15c2fb7e9f51e305"></a>
#### `test_d5_today_prague_uses_prague_day_not_server_utc._FrozenDatetime.now` (metoda)

**ID:** `SYMBOL-15c2fb7e9f51e305` · **Umístění:** `183–185` · **Role:** pomocná definice · **Vlastník:** [`test_d5_today_prague_uses_prague_day_not_server_utc._FrozenDatetime`](#symbol-5dd6d24b3ad1e8b9)

Metoda třídy; vstup volitelná zóna. Vrátí 8. 7. 2026 22:30 UTC převedené do zadané zóny, bez zóny v UTC.

## Modul 6: `test_timezone_audit_codex2_db_2026_07.py`

**Zdroj:** `backend/tests/test_timezone_audit_codex2_db_2026_07.py`

Serverový modul AUDIT-CODEX-2 (červenec 2026, část D) s DB: endpoint `POST /api/v1/health-connect/heart-rate-batch` ([`příjem tepu z Health Connect`](../backend/health-connect-ingest-cas.md)) odmítne naivní čas a uloží čas se Z nebo posunem jako okamžik UTC (D1); report přes [`get_report_data_internal`](../backend/report-cache-snapshot.md#symbol-e0b59d847441e317) nezapočítá CGM ani dávku přesně na konci období (D2). `pytestmark = pytest.mark.db` označí všechny případy markerem `db`. Docstring uvádí příkaz se spuštěním PostgreSQL a zástupným heslem (neopisuje se). Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-32c14bc1e16c9183"></a>
#### 1. Dávka tepu s naivním časem vrátí 422

**ID:** `SYMBOL-32c14bc1e16c9183` · **Funkce:** `43–50` · **Původní název:** `test_d1_hr_batch_naive_timestamp_returns_422`

**Příprava:** POST na endpoint dávky tepu s datem 9. 7. 2026 a jedním bodem s časem bez zóny (tep 70).

**Požadovaný assert contract:** Status 422.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ žádá `test_user`, ale ne `db`. Vazba: bez CALC karty (případ kontroluje uložení a převod času tepu, ne výpočet).

<a id="symbol-6935d5a1f5ff0d09"></a>
#### 2. Čas se Z se uloží a v Praze patří do 8:00

**ID:** `SYMBOL-6935d5a1f5ff0d09` · **Funkce:** `53–69` · **Původní název:** `test_d1_hr_batch_utc_stored_and_buckets_to_0800_prague`

**Příprava:** POST bodu s časem 6:00 UTC 9. 7. 2026 (tep 70); pak dotaz na uložené body tepu uživatele.

**Požadovaný assert contract:** Status 200 a `saved` 1; uložený je jeden řádek a jeho čas po [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de) je `08:00` 9. 7. 2026.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje uložení a převod času tepu, ne výpočet).

<a id="symbol-3deb5ffd91e9d0e6"></a>
#### 3. Čas s posunem se uloží jako UTC

**ID:** `SYMBOL-3deb5ffd91e9d0e6` · **Funkce:** `72–85` · **Původní název:** `test_d1_hr_batch_offset_normalized_to_utc`

**Příprava:** POST bodu s časem `2026-07-09T08:00:00+02:00` (tep 72); pak právě jeden uložený řádek.

**Požadovaný assert contract:** Status 200; čas řádku převedený na UTC je `2026-07-09T06:00:00+00:00`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Vazba: bez CALC karty (případ kontroluje uložení a převod času tepu, ne výpočet).

<a id="symbol-f4494d40cacdd9ee"></a>
#### 4. CGM a dávka na konci období jsou mimo report

**ID:** `SYMBOL-f4494d40cacdd9ee` · **Funkce:** `92–127` · **Původní název:** `test_d2_cgm_and_dose_at_period_to_excluded_from_report`

**Příprava:** Konec období přes [`_period_to_now_utc`](#symbol-94b53b1ad1cce03f) podle skutečného času; 5 hodnot CGM 6,0 po 5 minutách před koncem a 3 rychlé dávky 5 U po 30 minutách před koncem; jedna hodnota CGM a jedna dávka přesně na konci; pak report za 14 dní.

**Požadovaný assert contract:** `cgm.total_readings` je 5 a `insulin.total_rapid_doses` 3.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Případ potřebuje testovací PostgreSQL přes fixture `db`. Shodu výpočtu konce období s reportem uvádí jen docstring helperu. Dávky jsou testovací vstupy. Vazba: bez CALC karty (případ kontroluje hranici okna reportu, ne vzorec ukazatele).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-timezone-audit-codex2-db-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_timezone_audit_codex2_db_2026_07.py` · **Umístění:** `1–127` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring uvádí potřebu skutečné PostgreSQL, způsob přeskočení (`-m "not db"`) a pokrytí D1 a D2. Importuje modely glykémie, tepu z Health Connect a dávky a z routeru reportu `REPORT_TZ`, `get_report_data_internal` a `to_local`; má `pytestmark = pytest.mark.db`.

<a id="symbol-94b53b1ad1cce03f"></a>
#### `_period_to_now_utc`

**ID:** `SYMBOL-94b53b1ad1cce03f` · **Umístění:** `32–36` · **Role:** pomocná definice

Bez vstupu. Vezme aktuální čas v `REPORT_TZ`, nastaví ho na půlnoc a vrátí ji v UTC. Docstring tvrdí shodu s výpočtem reportu; produkční kód se zde nečetl. Podle výskytu jména ve zdroji ho používá 1 ze 4 případů modulu (č. 4).

## Modul 7: `test_timezone_pacienta_2026_09_22.py`

**Zdroj:** `backend/tests/test_timezone_pacienta_2026_09_22.py`

Serverový modul TZ-PACIENT (rozhodnutí majitele 22. 9. 2026) hlídá zónu pacienta místo zóny serveru: dnešní den reportu přes [`_local_today_report`](../backend/report-cas-a-podane-davky.md#symbol-ff973f80470e4fcf) (AUD8-037), počet dnů a hodnotu ADRR přes [`adrr`](../backend/glykemicka-knihovna.md#symbol-05b5f1736720444a), funkce [`today_prague`](../backend/health-connect-ingest-cas.md), [`safe_zoneinfo`](../backend/health-connect-ingest-cas.md) a [`prague_date_range_to_utc`](../backend/health-connect-ingest-cas.md) a strukturální stráž nad zdrojem šesti routerů a služeb a routeru reportu. Případy 1 až 4 žádají vlastní fixture [`er`](#symbol-129f0ba50ec8a3ef), která v routeru reportu zamrazí čas ([`_FrozenDatetime`](#symbol-54a1faf93ff246c3)) a podstrčí datum serveru ([`_ServerDate`](#symbol-642c7aa6e5ddc456)). Zóny Tokio, Auckland a New York jsou konstanty modulu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-8051a0e3132bb46a"></a>
#### 1. Dnešek reportu je den pacienta, ne serveru

**ID:** `SYMBOL-8051a0e3132bb46a` · **Funkce:** `91–98` · **Původní název:** `test_aud8_037_dnesek_reportu_je_den_pacienta_ne_serveru`

**Příprava:** Fixture [`er`](#symbol-129f0ba50ec8a3ef) (zamrzlý čas 14. 7. 2026 22:30 UTC).

**Požadovaný assert contract:** Datum serveru z [`_ServerDate`](#symbol-642c7aa6e5ddc456) je `2026-07-14` (kontrola fixture) a [`_local_today_report`](../backend/report-cas-a-podane-davky.md#symbol-ff973f80470e4fcf) vrátí `2026-07-15`.

**Meze:** Zamrzlý čas a datum jsou podstrčené jen v routeru reportu. Vazba: bez CALC karty (případ kontroluje dnešní den nebo zónu pacienta, ne výpočet ukazatele).

<a id="symbol-2b7e1f8925da73cd"></a>
#### 2. Věk na hranici narozenin

**ID:** `SYMBOL-2b7e1f8925da73cd` · **Funkce:** `101–113` · **Původní název:** `test_aud8_037_vek_na_hranici_narozenin`

**Příprava:** Fixture [`er`](#symbol-129f0ba50ec8a3ef); vnořená funkce [`test_aud8_037_vek_na_hranici_narozenin._age`](#symbol-ccecc683e4e38c7c); narozeniny 15. 7. 1990.

**Požadovaný assert contract:** Věk podle [`_local_today_report`](../backend/report-cas-a-podane-davky.md#symbol-ff973f80470e4fcf) je 36, podle data serveru 35.

**Meze:** Vzorec věku replikuje sám test (podle docstringu podle reportu); produkční výpočet věku nevolá. Vazba: bez CALC karty (případ kontroluje dnešní den nebo zónu pacienta, ne výpočet ukazatele).

<a id="symbol-c9d9e36e08200d1c"></a>
#### 3. Dnešek reportu respektuje zónu pacienta

**ID:** `SYMBOL-c9d9e36e08200d1c` · **Funkce:** `116–122` · **Původní název:** `test_dnesek_reportu_respektuje_zonu_pacienta`

**Příprava:** Fixture [`er`](#symbol-129f0ba50ec8a3ef); pro čtyři zóny nastaví kontextovou proměnnou zóny reportu.

**Požadovaný assert contract:**  [`_local_today_report`](../backend/report-cas-a-podane-davky.md#symbol-ff973f80470e4fcf) vrátí 15. 7. pro Prahu, Tokio a Auckland a 14. 7. pro New York.

**Meze:** Proměnnou po smyčce vrací do původního stavu až fixture. Vazba: bez CALC karty (případ kontroluje dnešní den nebo zónu pacienta, ne výpočet ukazatele).

<a id="symbol-b2cca832b6256483"></a>
#### 4. Dnešek reportu: pojistka bez nastavené zóny

**ID:** `SYMBOL-b2cca832b6256483` · **Funkce:** `125–132` · **Původní název:** `test_dnesek_reportu_fail_safe_bez_nastavene_zony`

**Příprava:** Fixture [`er`](#symbol-129f0ba50ec8a3ef), která na ř. 86 nastaví kontextovou proměnnou zóny reportu na `REPORT_TZ`.

**Požadovaný assert contract:** Proměnná vrací `REPORT_TZ` a [`_local_today_report`](../backend/report-cas-a-podane-davky.md#symbol-ff973f80470e4fcf) vrátí zamrzlý čas převedený do Prahy (15. 7.).

**Meze:** Docstring popisuje výchozí stav kontextové proměnné bez nastavení (Europe/Prague). Fixture `er` ji ale na ř. 86 předem nastaví na `REPORT_TZ`, takže první aserce ověřuje jen předem nastavenou hodnotu; výchozí stav bez nastavení případ neověřuje. Jde o mez testu, ne o rozpor docstringu s kódem. Vazba: bez CALC karty (případ kontroluje dnešní den nebo zónu pacienta, ne výpočet ukazatele).

<a id="symbol-4daea58aa412128a"></a>
#### 5. Hranice dne určuje počet dnů ADRR

**ID:** `SYMBOL-4daea58aa412128a` · **Funkce:** `158–162` · **Původní název:** `test_adrr_hranice_dne_urcuje_pocet_dnu`

**Příprava:** Dvanáct čtení z [`_two_group_rows`](#symbol-6b63cf14a0205aa5).

**Požadovaný assert contract:**  [`adrr`](../backend/glykemicka-knihovna.md#symbol-05b5f1736720444a) dá `n_days` 1 pro Prahu a 2 pro Tokio.

**Meze:** Syntetická čtení; hodnoty se klinicky nehodnotí. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-d835e6bf5645830d"></a>
#### 6. Zóna mění i hodnotu ADRR

**ID:** `SYMBOL-d835e6bf5645830d` · **Funkce:** `165–171` · **Původní název:** `test_adrr_zona_meni_i_samotne_cislo`

**Příprava:** Stejná čtení pro Prahu a Tokio.

**Požadovaný assert contract:** Obě hodnoty `adrr` nejsou `None` a liší se.

**Meze:** Konkrétní hodnoty se nekontrolují. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-59913d2f26003fdf"></a>
#### 7. ADRR bez zóny se rovná Praze

**ID:** `SYMBOL-59913d2f26003fdf` · **Funkce:** `174–181` · **Původní název:** `test_adrr_fail_safe_bez_zony_je_praha`

**Příprava:** Stejná čtení.

**Požadovaný assert contract:** Výsledek bez `tz` se rovná výsledku s `PRAGUE_TZ`.

**Meze:** Syntetická čtení. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-1e17fe7c43bba961"></a>
#### 8. ADRR s naivním časem jako UTC

**ID:** `SYMBOL-1e17fe7c43bba961` · **Funkce:** `184–188` · **Původní název:** `test_adrr_nezavisi_na_naivnim_timestampu`

**Příprava:** Stejná čtení a jejich kopie bez zóny přes [`_Reading`](#symbol-459bf536479d5868).

**Požadovaný assert contract:** Výsledek pro Tokio je pro obě sady shodný.

**Meze:** Syntetická čtení. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-fc56b0d859bb063c"></a>
#### 9. today_prague bez zóny je Praha

**ID:** `SYMBOL-fc56b0d859bb063c` · **Funkce:** `196–198` · **Původní název:** `test_today_prague_fail_safe_bez_zony`

**Příprava:** Skutečné hodiny.

**Požadovaný assert contract:**  [`today_prague`](../backend/health-connect-ingest-cas.md) bez argumentu se rovná volání s `PRAGUE_TZ`.

**Meze:** Teoreticky citlivé na přechod půlnoci mezi dvěma voláními. Vazba: bez CALC karty (případ kontroluje dnešní den nebo zónu pacienta, ne výpočet ukazatele).

<a id="symbol-021eb2966067efb1"></a>
#### 10. today_prague respektuje zónu

**ID:** `SYMBOL-021eb2966067efb1` · **Funkce:** `201–205` · **Původní název:** `test_today_prague_respektuje_zonu`

**Příprava:** Skutečné hodiny; data pro Prahu a Auckland.

**Požadovaný assert contract:** Rozdíl data Aucklandu a Prahy je 0 nebo 1 den.

**Meze:** Aserce připouští obě možnosti; neověřuje konkrétní posun. Vazba: bez CALC karty (případ kontroluje dnešní den nebo zónu pacienta, ne výpočet ukazatele).

<a id="symbol-c9361d2395f8baa8"></a>
#### 11. safe_zoneinfo nevyhodí výjimku

**ID:** `SYMBOL-c9361d2395f8baa8` · **Funkce:** `208–212` · **Původní název:** `test_safe_zoneinfo_nikdy_nevyhodi_vyjimku`

**Příprava:** Šest neplatných vstupů (`None`, prázdný text, mezery, neexistující a překlepnutá zóna, číslo) a `Asia/Tokyo`.

**Požadovaný assert contract:** Neplatné vstupy vrátí přímo objekt `PRAGUE_TZ`; Tokio vrátí zónu rovnou konstantě Tokia.

**Meze:** Jen funkce [`safe_zoneinfo`](../backend/health-connect-ingest-cas.md). Vazba: bez CALC karty (případ kontroluje dnešní den nebo zónu pacienta, ne výpočet ukazatele).

<a id="symbol-c99ca0eb8e614fad"></a>
#### 12. Rozsah dne respektuje zónu

**ID:** `SYMBOL-c99ca0eb8e614fad` · **Funkce:** `215–223` · **Původní název:** `test_prague_date_range_to_utc_respektuje_zonu`

**Příprava:**  [`prague_date_range_to_utc`](../backend/health-connect-ingest-cas.md) pro 14. 7. 2026 bez zóny a s Tokiem.

**Požadovaný assert contract:** Začátek pro Prahu je 13. 7. 22:00 UTC a pro Tokio 13. 7. 15:00 UTC.

**Meze:** Kontroluje jen začátek rozsahu. Vazba: bez CALC karty (případ kontroluje dnešní den nebo zónu pacienta, ne výpočet ukazatele).

<a id="symbol-1a422f7bb98df8ba"></a>
#### 13. Žádné today_prague bez zóny ve vybraných souborech

**ID:** `SYMBOL-1a422f7bb98df8ba` · **Funkce:** `266–272` · **Dekorátor:** ř. 265 · **Původní název:** `test_zadne_today_prague_bez_zony`

**Příprava:** Parametrizace přes šest souborů (`routers/health_connect.py`, `routers/wearables.py` a čtyři služby); řádky kódu přes [`_code_lines`](#symbol-843c4445d1118af8).

**Požadovaný assert contract:** Žádný řádek kódu neobsahuje `today_prague()` bez argumentu.

**Meze:** Jen textová stráž nad zdrojem; soubory se zde nečetly. Vazba: bez CALC karty (případ čte jen text zdroje).

<a id="symbol-9f3faf97a48518ff"></a>
#### 14. Zóna se bere ze sdíleného helperu

**ID:** `SYMBOL-9f3faf97a48518ff` · **Funkce:** `276–284` · **Dekorátor:** ř. 275 · **Původní název:** `test_zona_se_bere_ze_sdileneho_helperu`

**Příprava:** Stejná parametrizace; celý text souboru.

**Požadovaný assert contract:** Text obsahuje `resolve_user_timezone` a neobsahuje `ZoneInfo("Europe/Prague")`.

**Meze:** Jen výskyt řetězců v celém textu včetně komentářů. Vazba: bez CALC karty (případ čte jen text zdroje).

<a id="symbol-2324c77d7d40a1fd"></a>
#### 15. Router reportu už nevolá date.today()

**ID:** `SYMBOL-2324c77d7d40a1fd` · **Funkce:** `287–296` · **Původní název:** `test_export_report_uz_nevola_date_today`

**Příprava:** Řádky kódu `routers/export_report.py` přes [`_code_lines`](#symbol-843c4445d1118af8).

**Požadovaný assert contract:** Žádný řádek kódu neobsahuje `date.today()`.

**Meze:** Jen textová stráž; soubor se zde nečetl. Vazba: bez CALC karty (případ čte jen text zdroje).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-timezone-pacienta-2026-09-22"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_timezone_pacienta_2026_09_22.py` · **Umístění:** `1–296` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje rozhodnutí o zóně pacienta, běh bez DB a letní a zimní posun Prahy. Importuje `services.glucose_stats` a z `utils.time_utils` `PRAGUE_TZ`, `safe_zoneinfo` a `today_prague`; definuje kořen `backend/`, zóny Tokio, Auckland a New York, zamrzlý čas `_FROZEN_UTC` (14. 7. 2026 22:30 UTC) a seznam šesti souborů pro stráž.

<a id="symbol-c1cc32df32ec6c93"></a>
#### `setup_schema`

**ID:** `SYMBOL-c1cc32df32ec6c93` · **Umístění:** `31–33` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-459bf536479d5868"></a>
#### `_Reading`

**ID:** `SYMBOL-459bf536479d5868` · **Umístění:** `36–43` · **Role:** pomocná definice

Minimální náhrada řádku čtení se `__slots__` `timestamp` a `value` (mmol/l). Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 8); dále helper [`_two_group_rows`](#symbol-6b63cf14a0205aa5).

<a id="symbol-7ffef869a2c4e2fa"></a>
#### `_Reading.__init__` (metoda)

**ID:** `SYMBOL-7ffef869a2c4e2fa` · **Umístění:** `41–43` · **Role:** pomocná definice · **Vlastník:** [`_Reading`](#symbol-459bf536479d5868)

Konstruktor; vstupy čas a hodnota, uloží je do atributů.

<a id="symbol-dc166b640d15d9c3"></a>
#### `_utc`

**ID:** `SYMBOL-dc166b640d15d9c3` · **Umístění:** `46–47` · **Role:** pomocná definice

Vstupy rok, měsíc, den, hodina a minuty. Vrátí `datetime` v UTC. Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 12); dále helper [`_two_group_rows`](#symbol-6b63cf14a0205aa5), deklarace modulu na ř. 60.

<a id="symbol-54a1faf93ff246c3"></a>
#### `_FrozenDatetime`

**ID:** `SYMBOL-54a1faf93ff246c3` · **Umístění:** `63–68` · **Role:** pomocná definice

Podtřída `datetime` se zamrzlou metodou `now`. Podle výskytu jména ve zdroji ho žádný z 15 případů modulu nevolá přímo; používá ho helper [`er`](#symbol-129f0ba50ec8a3ef).

<a id="symbol-593fc54c410f6e3e"></a>
#### `_FrozenDatetime.now` (metoda)

**ID:** `SYMBOL-593fc54c410f6e3e` · **Umístění:** `67–68` · **Role:** pomocná definice · **Vlastník:** [`_FrozenDatetime`](#symbol-54a1faf93ff246c3)

Metoda třídy; vstup volitelná zóna. Vrátí `_FROZEN_UTC`, se zónou převedený do ní.

<a id="symbol-642c7aa6e5ddc456"></a>
#### `_ServerDate`

**ID:** `SYMBOL-642c7aa6e5ddc456` · **Umístění:** `71–76` · **Role:** pomocná definice

Náhrada `date` se statickou metodou `today` podle zóny serveru (UTC). Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 1, 2); dále helper [`er`](#symbol-129f0ba50ec8a3ef).

<a id="symbol-b66a4afde4272ec6"></a>
#### `_ServerDate.today` (metoda)

**ID:** `SYMBOL-b66a4afde4272ec6` · **Umístění:** `75–76` · **Role:** pomocná definice · **Vlastník:** [`_ServerDate`](#symbol-642c7aa6e5ddc456)

Statická metoda bez vstupu; vrátí datum `_FROZEN_UTC` (14. 7. 2026).

<a id="symbol-129f0ba50ec8a3ef"></a>
#### `er`

**ID:** `SYMBOL-129f0ba50ec8a3ef` · **Umístění:** `80–88` · **Role:** pomocná definice

Fixture (`pytest.fixture`), žádá `monkeypatch`. Importuje router reportu, nahradí v něm `datetime` třídou [`_FrozenDatetime`](#symbol-54a1faf93ff246c3) a `date` třídou [`_ServerDate`](#symbol-642c7aa6e5ddc456), nastaví kontextovou proměnnou zóny reportu na `REPORT_TZ`, vrátí (`yield`) modul a po testu proměnnou vrátí přes token. Jménem nebo přes `usefixtures` ji žádá 4 z 15 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-ccecc683e4e38c7c"></a>
#### `test_aud8_037_vek_na_hranici_narozenin._age` (vnořená funkce)

**ID:** `SYMBOL-ccecc683e4e38c7c` · **Umístění:** `107–109` · **Role:** pomocná definice · **Vlastník:** [případ 7.2 `test_aud8_037_vek_na_hranici_narozenin`](#symbol-2b7e1f8925da73cd)

Vnořená funkce; vstupy dnešek a datum narození. Vrátí rozdíl let zmenšený o 1, pokud (měsíc, den) dneška předchází narozeninám. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 112, 113.

<a id="symbol-6b63cf14a0205aa5"></a>
#### `_two_group_rows`

**ID:** `SYMBOL-6b63cf14a0205aa5` · **Umístění:** `143–155` · **Role:** pomocná definice

Bez vstupu. Vrátí 12 objektů [`_Reading`](#symbol-459bf536479d5868) 14. 7. 2026: šest od 12:00 UTC a šest od 21:00 UTC po 5 minutách, hodnoty střídavě nízké a vysoké. Podle výskytu jména ve zdroji ho používají 4 z 15 případů modulu (č. 5, 6, 7, 8).

<a id="symbol-843c4445d1118af8"></a>
#### `_code_lines`

**ID:** `SYMBOL-843c4445d1118af8` · **Umístění:** `245–262` · **Role:** pomocná definice

Vstup relativní cesta v `backend/`. Přečte soubor, rozloží ho modulem `tokenize`, vynechá tokeny komentářů, řetězců (`STRING`), konců řádků a odsazení a vrátí seznam dvojic (číslo řádku, spojené tokeny). Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 13, 15).

## Modul 8: `test_tir_bands_partition_2026_08.py`

**Zdroj:** `backend/tests/test_tir_bands_partition_2026_08.py`

Serverový modul z 27. 8. 2026 hlídá regresi „105 %“: klinické `tbr1` (pod 3,9) a `tir` od dolní meze pacienta se překrývaly. Sdílená funkce [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) vrací i pásmo `below_target`; trojice `below_target`, `tir` a `tar1` je rozklad na 100 %. Případy volají [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6), [`_summarize`](../backend/hodinkove-statistiky.md#symbol-939196ec5a72768a) (hodinky), [`is_standard_tir_range`](../backend/report-prahy.md#symbol-43890c1ef1ad88db) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) a čtou text `routers/report_html.py` a pole [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb). Před importem aplikace nastaví přes `os.environ.setdefault` testovací proměnné prostředí (hodnoty se zde neopisují). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-aa289b14c986ab6b"></a>
#### 1. Rozklad dá 100 % pro libovolný cíl pacienta

**ID:** `SYMBOL-aa289b14c986ab6b` · **Funkce:** `84–90` · **Dekorátor:** ř. 83 · **Původní název:** `test_partition_sums_to_100_for_any_patient_target`

**Příprava:** Parametrizace sedmi dvojic mezí z `TARGETS`; hodnoty `TRICKY`.

**Požadovaný assert contract:** Součet `below_target + tir + tar1` je 100 (`pytest.approx`).

**Meze:** Hodnoty `TRICKY` jsou syntetické (20 hodnot přes hranice 3,0, 3,9, 10,0 a 13,9). Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-bd4b2c5266a89db6"></a>
#### 2. Rozklad drží i na náhodných datech

**ID:** `SYMBOL-bd4b2c5266a89db6` · **Funkce:** `93–101` · **Původní název:** `test_partition_survives_random_data`

**Příprava:** Generátor `random.Random(20260827)`; 200 opakování s 1 až 80 hodnotami 1,5 až 22,0 a náhodnými mezemi.

**Požadovaný assert contract:** Součet rozkladu je pokaždé 100 (`pytest.approx`).

**Meze:** Pevné semínko; data jsou syntetická. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-47443cea359d492e"></a>
#### 3. Klinické TBR rozklad netvoří

**ID:** `SYMBOL-47443cea359d492e` · **Funkce:** `104–114` · **Původní název:** `test_clinical_tbr_is_not_a_partition_and_that_is_expected`

**Příprava:** Hodnoty `TRICKY` s cílem 3,5–10,0 a 4,5–9,0.

**Požadovaný assert contract:** Součet `tbr1 + tir + tar1` je u prvního cíle větší než 100 a u druhého menší než 100.

**Meze:** Hodnoty `TRICKY` jsou syntetické (20 hodnot přes hranice 3,0, 3,9, 10,0 a 13,9). Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-42b8fc793a07bb2a"></a>
#### 4. Pod cílem se rovná klinickému TBR jen při 3,9

**ID:** `SYMBOL-42b8fc793a07bb2a` · **Funkce:** `118–123` · **Dekorátor:** ř. 117 · **Původní název:** `test_below_target_equals_clinical_tbr_only_at_39`

**Příprava:** Parametrizace dolní meze 3,5, 3,9 a 4,5 s horní 10,0.

**Požadovaný assert contract:** Při 3,9 se `below_target` rovná `tbr1`, jinak ne.

**Meze:** Hodnoty `TRICKY` jsou syntetické (20 hodnot přes hranice 3,0, 3,9, 10,0 a 13,9). Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-3e493946524c6a3f"></a>
#### 5. Hodinky a report ukazují stejná čísla

**ID:** `SYMBOL-3e493946524c6a3f` · **Funkce:** `131–155` · **Dekorátor:** ř. 130 · **Původní název:** `test_watch_and_report_show_the_same_numbers`

**Příprava:** Parametrizace dvojic z `TARGETS`; řádky [`_Row`](#symbol-f1f0410f78694f97) z `TRICKY`; [`_summarize`](../backend/hodinkove-statistiky.md#symbol-939196ec5a72768a) s oknem 24 h a minimem 1 čtení; na druhé straně pásma zaokrouhlená v testu na 1 desetinu.

**Požadovaný assert contract:** `tir`, `tbr`, `tar` a `below` hodinek se rovnají zaokrouhleným pásmům; `bands_sum_to_100` je `True`; součet zaokrouhleného rozkladu je 100 s tolerancí 0,1.

**Meze:** Stranu reportu replikuje test (podle docstringu jako `build_report_data`); report se nesestavuje. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-CGM-WATCH-WINDOW](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-a477ebe12c38dec4"></a>
#### 6. Rekonstrukce obrazovky se 105 %

**ID:** `SYMBOL-a477ebe12c38dec4` · **Funkce:** `158–164` · **Původní název:** `test_the_exact_105_percent_screen`

**Příprava:** Tři hodnoty 3,1, jedna 3,7 a šestnáct 6,0; cíl 3,5–10,0.

**Požadovaný assert contract:** Starý součet `tbr1 + tir + tar1` je větší než 100, rozklad dá 100.

**Meze:** Syntetická data. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-0fa0e7bd27338b60"></a>
#### 7. Pruhy reportu kreslí rozklad

**ID:** `SYMBOL-0fa0e7bd27338b60` · **Funkce:** `182–189` · **Původní název:** `test_report_bars_use_the_partition_not_the_clinical_tbr`

**Příprava:** Text zdroje přes [`_report_html_source`](#symbol-c841682fb251e66b).

**Požadovaný assert contract:** Text obsahuje `round(below_t)` právě třikrát a neobsahuje `round(tbr1)`.

**Meze:** Jen textová stráž; soubor se zde nečetl. Vazba: bez CALC karty (případ čte jen text zdroje nebo pole modelu).

<a id="symbol-183eb5081bcfa538"></a>
#### 8. Report ukazuje klinické hypo vedle pruhu

**ID:** `SYMBOL-183eb5081bcfa538` · **Funkce:** `192–198` · **Původní název:** `test_report_shows_clinical_hypo_next_to_the_bar`

**Příprava:** Text zdroje přes [`_report_html_source`](#symbol-c841682fb251e66b).

**Požadovaný assert contract:** Text obsahuje `_bands_hypo_note`, „klinická hypo“ a podmínku `abs(_tir_low_html - 3.9) < 0.05`.

**Meze:** Jen textová stráž. Vazba: bez CALC karty (případ čte jen text zdroje nebo pole modelu).

<a id="symbol-6dbd1582e5904f1e"></a>
#### 9. Model dat reportu nese pásmo rozkladu

**ID:** `SYMBOL-6dbd1582e5904f1e` · **Funkce:** `201–207` · **Původní název:** `test_report_data_model_carries_the_partition_band`

**Příprava:** Pole modelu [`ReportCGMData`](../backend/report-wearable-schema.md#symbol-46113926f821b1cb).

**Požadovaný assert contract:** `model_fields` obsahuje `below_target_percent` i `tbr1_percent`.

**Meze:** Jen přítomnost polí. Vazba: bez CALC karty (případ čte jen text zdroje nebo pole modelu).

<a id="symbol-6798326d4724294a"></a>
#### 10. Vykreslený pruh dá 100 % při cíli pod 3,9

**ID:** `SYMBOL-6798326d4724294a` · **Funkce:** `240–266` · **Původní název:** `test_rendered_report_bar_adds_up_to_100_for_a_target_under_39`

**Příprava:** Render přes [`_render`](#symbol-ffe27cce949c7c3f) s cílem 3,5–10,0 a čísly pod cílem 15, v cíli 85, nad cílem 0 a klinickým TBR 25.

**Požadovaný assert contract:** Výstup obsahuje popisky pod cílem 15,0 % a v cíli 85,0 % (jedna ze dvou forem pomlčky), samostatnou větu o klinické hypo 25,0 % s `TBR1`, neobsahuje „z toho klinická hypo“ ani dva staré tvary popisku nízkého pásma, obsahuje „vlastní cíl“, „dvou měřítkách“, „mezinárodní“ a „70,0 %“.

**Meze:** Kontroluje podřetězce výstupu se zadanými čísly; čísla pásem se nepočítají. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-f3bae3d07bd3844a"></a>
#### 11. Vykreslený report při výchozím cíli

**ID:** `SYMBOL-f3bae3d07bd3844a` · **Funkce:** `269–283` · **Původní název:** `test_rendered_report_is_unchanged_for_the_default_target`

**Příprava:** Render přes [`_render`](#symbol-ffe27cce949c7c3f) s cílem 3,9–10,0, pod cílem 6, v cíli 74, nad cílem 20 a TBR 6.

**Požadovaný assert contract:** Výstup obsahuje popisek pod cílem 6,0 %, neobsahuje „klinická hypo“, obsahuje nálepku cíle 70 %, „dvou měřítkách“ a „shoduje“.

**Meze:** Kontroluje podřetězce výstupu. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-b9e581863723496e"></a>
#### 12. Nálepka standardního rozmezí kontroluje obě meze

**ID:** `SYMBOL-b9e581863723496e` · **Funkce:** `286–333` · **Původní název:** `test_standard_tir_label_checks_both_bounds`

**Příprava:** Pět volání [`is_standard_tir_range`](../backend/report-prahy.md#symbol-43890c1ef1ad88db); vnořená funkce [`test_standard_tir_label_checks_both_bounds._render`](#symbol-cf320961ba2015c9) vykreslí report s pevnými čísly pro zadané meze.

**Požadovaný assert contract:** Standardní je jen 3,9–10,0; render 3,9–10,0 má nálepku cíle 70 %; rozsahy 3,5–10,0 a 3,9–13,0 ji nemají a mají „vlastní cíl“.

**Meze:** Docstring popisuje přepis ze zdrojového testu na behaviorální. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-tir-bands-partition-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_tir_bands_partition_2026_08.py` · **Umístění:** `1–333` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález (105 % na hodinkách i v reportu), opravu přes pásmo `below_target` a nutnost parity hodinek a reportu (AUD8-004). Před importem aplikace nastaví přes `os.environ.setdefault` testovací proměnné prostředí (hodnoty se zde neopisují). Importuje `cgm_window_stats` a `glucose_stats`; definuje syntetické hodnoty `TRICKY` a sedm dvojic mezí `TARGETS`.

<a id="symbol-9fd3c41c4a08f8e6"></a>
#### `setup_schema`

**ID:** `SYMBOL-9fd3c41c4a08f8e6` · **Umístění:** `53–55` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-f1f0410f78694f97"></a>
#### `_Row`

**ID:** `SYMBOL-f1f0410f78694f97` · **Umístění:** `58–64` · **Role:** pomocná definice

Minimální náhrada řádku glykémie pro [`_summarize`](../backend/hodinkove-statistiky.md#symbol-939196ec5a72768a). Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 5).

<a id="symbol-8e1a89396110bf08"></a>
#### `_Row.__init__` (metoda)

**ID:** `SYMBOL-8e1a89396110bf08` · **Umístění:** `61–64` · **Role:** pomocná definice · **Vlastník:** [`_Row`](#symbol-f1f0410f78694f97)

Konstruktor; vstupy hodnota a zdroj (výchozí `libre_api`); `timestamp` nastaví na `None`.

<a id="symbol-c841682fb251e66b"></a>
#### `_report_html_source`

**ID:** `SYMBOL-c841682fb251e66b` · **Umístění:** `176–179` · **Role:** pomocná definice

Bez vstupu. Importuje `routers.report_html` a vrátí text jeho souboru. Podle výskytu jména ve zdroji ho používají 2 z 12 případů modulu (č. 7, 8).

<a id="symbol-ffe27cce949c7c3f"></a>
#### `_render`

**ID:** `SYMBOL-ffe27cce949c7c3f` · **Umístění:** `210–237` · **Role:** pomocná definice

Vstupy meze cíle a klíčové argumenty pod cílem, v cíli, nad cílem a TBR1. Složí `ReportDataResponse` (14 dní, aktuální čas, 1000 čtení, průměr 6,5, aktivita senzoru 95 %, profil s mezemi, mezinárodní TIR 70,0) a vrátí výstup [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v jazyce `cs`. Podle výskytu jména ve zdroji ho používají 2 z 12 případů modulu (č. 10, 11).

<a id="symbol-cf320961ba2015c9"></a>
#### `test_standard_tir_label_checks_both_bounds._render` (vnořená funkce)

**ID:** `SYMBOL-cf320961ba2015c9` · **Umístění:** `309–325` · **Role:** pomocná definice · **Vlastník:** [případ 8.12 `test_standard_tir_label_checks_both_bounds`](#symbol-b9e581863723496e)

Vnořená funkce; vstupy dolní a horní mez. Složí report s pevnými čísly (TIR 80, TBR1 1, TAR1 19, pod cílem 1, 4000 čtení, prázdné odhady ISF, mezinárodní TIR 80,0) a vrátí výstup [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Stíní stejnojmenný helper modulu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 12) na ř. 327, 328, 331.

## Modul 9: `test_tvar_chyby_po_dratu_2026_09_15.py`

**Zdroj:** `backend/tests/test_tvar_chyby_po_dratu_2026_09_15.py`

Serverový modul z 15. 9. 2026 hlídá kontrakt obalu chyb mezi serverem a mobilem. Docstring popisuje nález: globální obsluha v `backend/main.py` přebalí každou `HTTPException` do klíče `error`, mobil hledal `detail`, a proto se při [`odvolání souhlasu v mobilu`](../mobile/souhlasy-odvolani.md) neukázal varovný dialog. Případy jen čtou text souborů `backend/main.py`, `backend/routers/consents.py`, obrazovky odvolání v mobilu a společného rozbalovače chyb mobilu ([`chybové hlášky mobilu`](../mobile/odhlaseni-a-chybove-hlasky.md)) přes [`_rozbalovac`](#symbol-94482a4e55f77e00). Docstring uvádí, že měřidlo je záměrně textové. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-1d5e5a91c9e57130"></a>
#### 1. Soubory serveru a obrazovky existují

**ID:** `SYMBOL-1d5e5a91c9e57130` · **Funkce:** `67–73` · **Původní název:** `test_soubory_existuji`

**Příprava:** Cesty k `backend/main.py` a k obrazovce odvolání souhlasu v mobilu.

**Požadovaný assert contract:** Oba soubory existují.

**Meze:** Pozitivní kontrola existence. Vazba: bez CALC karty (případ čte jen text zdrojových souborů serveru a mobilu).

<a id="symbol-1c3bff1ded77f729"></a>
#### 2. Server pořád balí do error

**ID:** `SYMBOL-1c3bff1ded77f729` · **Funkce:** `76–84` · **Původní název:** `test_backend_porad_bali_do_error`

**Příprava:** Text `backend/main.py`.

**Požadovaný assert contract:** Text obsahuje přesný řetězec obalu `{"error": detail, "status_code": exc.status_code}`.

**Meze:** Jen textová kontrola; soubor se zde nečetl. Hláška aserce ještě uvádí, že mobil hledá klíč v obrazovce odvolání; rozbalování podle komentáře modulu od 22. 9. žije ve společném rozbalovači. Vazba: bez CALC karty (případ čte jen text zdrojových souborů serveru a mobilu).

<a id="symbol-36aeca2cd7410d70"></a>
#### 3. Rozbalovač existuje

**ID:** `SYMBOL-36aeca2cd7410d70` · **Funkce:** `105–107` · **Původní název:** `test_rozbalovac_existuje`

**Příprava:** Cesta ke společnému rozbalovači chyb mobilu.

**Požadovaný assert contract:** Soubor existuje.

**Meze:** Pozitivní kontrola existence. Vazba: bez CALC karty (případ čte jen text zdrojových souborů serveru a mobilu).

<a id="symbol-9dd38d6a4c8e5347"></a>
#### 4. Mobil čte obal, který server posílá

**ID:** `SYMBOL-9dd38d6a4c8e5347` · **Funkce:** `110–116` · **Původní název:** `test_mobil_cte_ten_obal_ktery_server_posila`

**Příprava:** Text rozbalovače přes [`_rozbalovac`](#symbol-94482a4e55f77e00).

**Požadovaný assert contract:** Text obsahuje `data['error']`.

**Meze:** Jen textová kontrola; soubor se zde nečetl. Vazba: bez CALC karty (případ čte jen text zdrojových souborů serveru a mobilu).

<a id="symbol-5c07d43950fb44f2"></a>
#### 5. Mobil zvládne i holý tvar FastAPI

**ID:** `SYMBOL-5c07d43950fb44f2` · **Funkce:** `119–133` · **Původní název:** `test_mobil_zvlada_i_holy_fastapi_tvar`

**Příprava:** Text rozbalovače.

**Požadovaný assert contract:** Text obsahuje `data['detail']`.

**Meze:** Jen textová kontrola; soubor se zde nečetl. Docstring popisuje dřívější falešně zelený stav (historické tvrzení). Vazba: bez CALC karty (případ čte jen text zdrojových souborů serveru a mobilu).

<a id="symbol-3eb53d1ebb102607"></a>
#### 6. Mobil rozhoduje podle kódu, ne podle obalu

**ID:** `SYMBOL-3eb53d1ebb102607` · **Funkce:** `136–141` · **Původní název:** `test_mobil_rozhoduje_podle_kodu_ne_podle_obalu`

**Příprava:** Text rozbalovače.

**Požadovaný assert contract:** Text obsahuje `kandidat['code'] is String`.

**Meze:** Jen textová kontrola; soubor se zde nečetl. Vazba: bez CALC karty (případ čte jen text zdrojových souborů serveru a mobilu).

<a id="symbol-8309736824c8b486"></a>
#### 7. Obrazovka odvolání deleguje na rozbalovač

**ID:** `SYMBOL-8309736824c8b486` · **Funkce:** `144–157` · **Původní název:** `test_obrazovka_odvolani_na_rozbalovac_OPRAVDU_ukazuje`

**Příprava:** Text obrazovky odvolání souhlasu.

**Požadovaný assert contract:** Text obsahuje `konfliktniTelo(e)`.

**Meze:** Jen textová kontrola; soubor se zde nečetl. Nepřítomnost vlastní kopie rozbalování se nekontroluje. Vazba: bez CALC karty (případ čte jen text zdrojových souborů serveru a mobilu).

<a id="symbol-27e8b891472d860e"></a>
#### 8. Kód odmítnutí je na obou stranách stejný

**ID:** `SYMBOL-27e8b891472d860e` · **Funkce:** `160–169` · **Původní název:** `test_kod_odmitnuti_je_na_obou_stranach_stejny`

**Příprava:** Text `backend/routers/consents.py` a obrazovky odvolání.

**Požadovaný assert contract:** Oba texty obsahují `revoke_stops_data_collection`.

**Meze:** Jen textová kontrola; soubor se zde nečetl. Vazba: bez CALC karty (případ čte jen text zdrojových souborů serveru a mobilu).

<a id="symbol-c8ef3b61c83625fb"></a>
#### 9. Měřidlo umí zčervenat

**ID:** `SYMBOL-c8ef3b61c83625fb` · **Funkce:** `172–175` · **Původní název:** `test_mericko_umi_zcervenat`

**Příprava:** Text `backend/main.py`.

**Požadovaný assert contract:** Text neobsahuje řetězec `tenhle_retezec_tam_urcite_neni_12345`.

**Meze:** Negativní kontrola operátoru `in`. Vazba: bez CALC karty (případ čte jen text zdrojových souborů serveru a mobilu).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-tvar-chyby-po-dratu-2026-09-15"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_tvar_chyby_po_dratu_2026_09_15.py` · **Umístění:** `1–179` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález z 15. 9. 2026, pravidla o testech proti vymyšlenému tvaru a tři hlídané body. Definuje cesty `REPO`, `MAIN`, `MOBIL` (obrazovka odvolání), `ROZBALOVAC` (společný rozbalovač, komentář: od 22. 9. 2026) a klíč obalu `OBAL` = `error`.

<a id="symbol-94482a4e55f77e00"></a>
#### `_rozbalovac`

**ID:** `SYMBOL-94482a4e55f77e00` · **Umístění:** `87–102` · **Role:** pomocná definice

Bez vstupu. Vrátí text souboru společného rozbalovače chyb mobilu. Docstring vysvětluje přesun logiky z obrazovky odvolání 22. 9. 2026. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 4, 5, 6).

## Modul 10: `test_u14_backend_zbytky_2026_10_18.py`

**Zdroj:** `backend/tests/test_u14_backend_zbytky_2026_10_18.py`

Serverový modul U14 (18. 10. 2026) uzavírá zbytky ze Zkušebny: B3 (důvod při vlastním omezovači hledání OFF), F4 (adresa odkazu na zprávu z konfigurace), F6 (knihovny grafů reportu v repozitáři s pevným SHA-256), F7 (text o chybějících gramech jen bez gramů v katalogu, čísla beze změny), F10 (přídavná nekumulativní pásma `cgm-stats`), E6 (kontakt z konfigurace), F9 (potvrzení soukromí dohledu z konfigurace) a E1 (text nemoci vyká). Před importem aplikace nastaví přes `os.environ.setdefault` testovací proměnné prostředí (hodnoty se zde neopisují). Z `tests/test_bolus_golden.py` importuje [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_proto`](davka-bolus-golden.md#symbol-161448da39195723), [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) a fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) (komentář: `autouse` z golden sady). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-00c2065ad529d0a8"></a>
#### 1. Omezovač OFF s výsledky z katalogu hlásí důvod

**ID:** `SYMBOL-00c2065ad529d0a8` · **Funkce:** `78–94` · **Původní název:** `test_b3_omezovac_s_vysledky_z_katalogu_hlasi_duvod_2026_10_18`

**Příprava:** Vnořené funkce [`test_b3_omezovac_s_vysledky_z_katalogu_hlasi_duvod_2026_10_18._detail`](#symbol-89baa17194f78e1e) (jedna položka z cache a stav `limit`) a [`test_b3_omezovac_s_vysledky_z_katalogu_hlasi_duvod_2026_10_18._usda`](#symbol-4d49d954c474a7ce) (prázdný seznam) nahradí [`search_foods_detail`](../backend/potraviny-hledani.md#symbol-db6023c73e40f0fe) a hledání USDA v routeru; záznam hledání nahradí lambda; volá [`search_food`](../backend/potraviny-hledani.md#symbol-d190b935240064c6) pro „rohlík“.

**Požadovaný assert contract:** Výsledky jsou ta jedna položka a `total` 1; `source_unavailable` je `True`; `reason` se rovná `OFF_RATE_LIMITED` i řetězci `off_rate_limited`.

**Meze:** Atrapy přes `monkeypatch`; bez DB. Vazba: bez CALC karty (případ kontroluje tvar odpovědi hledání potravin).

<a id="symbol-21446f9337e6689e"></a>
#### 2. OFF nevolán, tvar odpovědi beze změny

**ID:** `SYMBOL-21446f9337e6689e` · **Funkce:** `97–105` · **Původní název:** `test_b3_off_nevolano_tvar_beze_zmeny_2026_10_18`

**Příprava:** Vnořená funkce [`test_b3_off_nevolano_tvar_beze_zmeny_2026_10_18._detail`](#symbol-1bfd3dcf41e7c109) vrátí tři položky a stav `nevolano`; záznam hledání nahradí lambda.

**Požadovaný assert contract:** Klíče odpovědi jsou přesně `results`, `total`, `sources`.

**Meze:** Atrapy přes `monkeypatch`; bez DB. Vazba: bez CALC karty (případ kontroluje tvar odpovědi hledání potravin).

<a id="symbol-c057b9bb3695cdb8"></a>
#### 3. Adresa odkazu bez konfigurace

**ID:** `SYMBOL-c057b9bb3695cdb8` · **Funkce:** `116–126` · **Zmrazený rozsah (historie):** `116–124` · **Původní název:** `test_f4_default_presne_jako_dosud_2026_10_18`

**Příprava:** Prázdné `public_base_url`; požadavky s adresou `http` a `https` přes [`_pozadavek`](#symbol-ae85f9f74e8568f0) (vymyšlená doména).

**Požadovaný assert contract:** Výchozí hodnota pole nastavení je prázdná; obě adresy dají `https` bez koncového lomítka; bez požadavku vrátí [`_verejna_adresa_reportu`](../backend/kontakt-a-adresy.md#symbol-78967d1a544efa4c) prázdný řetězec (komentář: vědomá změna VV-S2).

**Meze:** Atrapy přes `monkeypatch`; bez DB. Vazba: bez CALC karty (případ kontroluje adresu odkazu na zprávu).

<a id="symbol-07c7ea10a82d5716"></a>
#### 4. Nastavená adresa http zůstane http

**ID:** `SYMBOL-07c7ea10a82d5716` · **Funkce:** `129–135` · **Zmrazený rozsah (historie):** `127–133` · **Původní název:** `test_f4_nastavena_http_adresa_zustane_http_2026_10_18`

**Příprava:** `public_base_url` s mezerami a lomítkem na adrese `http` emulátoru.

**Požadovaný assert contract:** S požadavkem i bez něj vrátí [`_verejna_adresa_reportu`](../backend/kontakt-a-adresy.md#symbol-78967d1a544efa4c) oříznutou adresu `http` bez lomítka.

**Meze:** Atrapy přes `monkeypatch`; bez DB. Vazba: bez CALC karty (případ kontroluje adresu odkazu na zprávu).

<a id="symbol-ea1ce747919dc712"></a>
#### 5. Generování reportu bere adresu z helperu

**ID:** `SYMBOL-ea1ce747919dc712` · **Funkce:** `138–143` · **Zmrazený rozsah (historie):** `136–141` · **Původní název:** `test_f4_generate_report_bere_adresu_z_helperu_2026_10_18`

**Příprava:** Text `routers/export_report.py`.

**Požadovaný assert contract:** Text neobsahuje přiřazení náhrady `http` za `https` do `base`, obsahuje právě jeden návrat s touto náhradou a obsahuje přiřazení `base = _verejna_adresa_reportu(request)`.

**Meze:** Jen textová stráž; soubor se zde nečetl. Vazba: bez CALC karty (případ kontroluje adresu odkazu na zprávu).

<a id="symbol-e95a09329aa1b426"></a>
#### 6. Knihovny reportu jsou v repozitáři s pevným otiskem

**ID:** `SYMBOL-e95a09329aa1b426` · **Funkce:** `158–166` · **Zmrazený rozsah (historie):** `156–164` · **Původní název:** `test_f6_vendor_soubory_jsou_v_repu_s_pinnutym_hashem_2026_10_18`

**Příprava:** Slovník `_VENDOR_SHA256` (dva soubory) a `_CHART_LIBS`, `_VENDOR_DIR` a [`missing_vendor_assets`](../backend/report-vstupy.md#symbol-80dc7d51fad1a781) z routeru reportu.

**Požadovaný assert contract:** Jména v `_CHART_LIBS` se rovnají klíčům slovníku; SHA-256 každého souboru se rovná pevné hodnotě; soubory neobsahují CRLF; [`missing_vendor_assets`](../backend/report-vstupy.md#symbol-80dc7d51fad1a781) vrátí prázdný seznam.

**Meze:** Komentář uvádí, že 18. 10. 2026 byla ověřena velikost a SHA-384 proti deploy logu backendu 1.12.2 z 10. 9. 2026; test kontroluje SHA-256. Vazba: bez CALC karty (případ kontroluje soubory knihoven reportu a jejich otisky).

<a id="symbol-983707bf72334684"></a>
#### 7. Gitignore už neignoruje knihovny reportu

**ID:** `SYMBOL-983707bf72334684` · **Funkce:** `169–172` · **Zmrazený rozsah (historie):** `167–170` · **Původní název:** `test_f6_gitignore_uz_vendor_js_neignoruje_2026_10_18`

**Příprava:** Aktivní řádky `.gitignore` v kořeni repozitáře (bez komentářů a prázdných).

**Požadovaný assert contract:** Mezi nimi není `backend/static/vendor/*.js`.

**Meze:** Jen text souboru. Vazba: bez CALC karty (případ kontroluje soubory knihoven reportu a jejich otisky).

<a id="symbol-6cedd730203ffe23"></a>
#### 8. Skript ověřuje stejné otisky

**ID:** `SYMBOL-6cedd730203ffe23` · **Funkce:** `175–180` · **Zmrazený rozsah (historie):** `173–178` · **Původní název:** `test_f6_skript_overuje_stejne_hashe_2026_10_18`

**Příprava:** Text `backend/scripts/vendor_report_assets.sh`.

**Požadovaný assert contract:** Pro každý soubor skript obsahuje vzor `jméno) echo "otisk"`; obsahuje „nestahuji“ a „ABORT“.

**Meze:** Jen text skriptu; skript se nespouští. Vazba: bez CALC karty (případ kontroluje soubory knihoven reportu a jejich otisky).

<a id="symbol-4a0c7e3a3e0cfd58"></a>
#### 9. Katalog má gramy, text netvrdí, že chybí

**ID:** `SYMBOL-4a0c7e3a3e0cfd58` · **Funkce:** `210–216` · **Zmrazený rozsah (historie):** `208–214` · **Původní název:** `test_f7_katalog_ma_gramy_text_netvrdi_ze_chybi_2026_10_18`

**Příprava:** Serverový IOB 0 přes [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60); [`_g7`](#symbol-6d5cca15c24a8cd2) se 159 g v katalogu (porce 300 g, dva protokoly).

**Požadovaný assert contract:** Text odpovědi se rovná překladu `bolus.insufficient_history.carbs_not_sent` s počtem 7, neobsahuje „nemám ani gramy“ a obsahuje „v katalogu“.

**Meze:** Výsledek závisí na pomůckách přijaté stránky golden sady; čísla jsou testovací vstupy, ne doporučení dávky. Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md).

<a id="symbol-4e78ea4293f511c0"></a>
#### 10. Čísla beze změny s katalogem i bez něj

**ID:** `SYMBOL-4e78ea4293f511c0` · **Funkce:** `219–231` · **Zmrazený rozsah (historie):** `217–229` · **Původní název:** `test_f7_cisla_beze_zmeny_s_katalogem_i_bez_2026_10_18`

**Příprava:** Serverový IOB 0; [`_g7`](#symbol-6d5cca15c24a8cd2) se 159 g a bez gramů v katalogu.

**Požadovaný assert contract:** Bez katalogu je text `bolus.insufficient_history` s počtem 7; po odstranění textu a ID návrhu jsou odpovědi shodné; `suggested_dose` je `None`, uplatněná pojistka `G7_insufficient_data`, chybějící vstupy `carbs` a `meal_history`.

**Meze:** Výsledek závisí na pomůckách přijaté stránky golden sady; čísla jsou testovací vstupy, ne doporučení dávky. Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md).

<a id="symbol-9ab8a745136f0caa"></a>
#### 11. Větev MIDI dá číslo jako golden sada

**ID:** `SYMBOL-9ab8a745136f0caa` · **Funkce:** `234–256` · **Zmrazený rozsah (historie):** `232–254` · **Původní název:** `test_f7_midi_vetev_cislo_shodne_s_golden_2026_10_18`

**Příprava:** Pizza efekt vypnut přes [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6); IOB 0; [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se sedmi výsledky (5 protokolů po 6,0 U, řádek profilu); [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) bez gramů v požadavku a se 159 g v katalogu.

**Požadovaný assert contract:** `suggested_dose` je 7,0 U, `primary_source` `midi`, text `None` a atrapa DB je vyčerpaná.

**Meze:** Výsledek závisí na pomůckách přijaté stránky golden sady; čísla jsou testovací vstupy, ne doporučení dávky. Shodu s golden sadou uvádí docstring. Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md).

<a id="symbol-f84c358d340d6300"></a>
#### 12. Výběr textu a překlady

**ID:** `SYMBOL-f84c358d340d6300` · **Funkce:** `259–267` · **Zmrazený rozsah (historie):** `257–265` · **Původní název:** `test_f7_vyber_textu_a_preklady_2026_10_18`

**Příprava:** Čtyři volání [`_text_bez_sacharidu`](../backend/bolus-navrh-jidla.md#symbol-68eeff73375c8648); dva klíče textu ve dvou jazycích.

**Požadovaný assert contract:** Bez gramů, s 0 a s NaN zůstane klíč beze změny; se 40 g dostane klíč příponu `.carbs_not_sent`; překlady `cs` a `en` jsou neprázdné, nezačínají `bolus.` a obsahují 3.

**Meze:** Bez DB. Vazba: bez CALC karty (případ kontroluje výběr textu a překlady, ne čísla).

<a id="symbol-ae342dc3d6680cbe"></a>
#### 13. Staré hodnoty cgm-stats beze změny

**ID:** `SYMBOL-ae342dc3d6680cbe` · **Funkce:** `300–310` · **Zmrazený rozsah (historie):** `298–308` · **Původní název:** `test_f10_stare_hodnoty_beze_zmeny_2026_10_18`

**Příprava:** [`_cgm_stats`](#symbol-6573e2fae6ee950a) s horní mezí 10,0.

**Požadovaný assert contract:** Pět polí (`tbr1`, `tbr2`, `tar1`, `tar2`, `tir`) se rovná zaokrouhleným pásmům z [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6); `tbr1` je aspoň `tbr2` a ta je kladná; totéž pro `tar1` a `tar2`.

**Meze:** Pásma pro porovnání počítá test stejnou knihovnou s vahami [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780). Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-a88e83bf7192a5c9"></a>
#### 14. Přídavná nekumulativní pásma

**ID:** `SYMBOL-a88e83bf7192a5c9` · **Funkce:** `313–320` · **Zmrazený rozsah (historie):** `311–318` · **Původní název:** `test_f10_pridavna_nekumulativni_pasma_2026_10_18`

**Příprava:** [`_cgm_stats`](#symbol-6573e2fae6ee950a) s horní mezí 10,0.

**Požadovaný assert contract:** `tbr_3_0_3_9_percent` je zaokrouhlený rozdíl `tbr1 − tbr2` a `tar_nad_cilem_do_13_9_percent` rozdíl `tar1 − tar2`; součet pěti nekumulativních částí je 100 s tolerancí 1e-6.

**Meze:** Součet se počítá z hodnot knihovny, ne z odpovědi. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md), [CALC-BANDS-INTERVALS-API](../../medicina/mezilehla-cgm-pasma.md).

<a id="symbol-adcf53fc346882b8"></a>
#### 15. Horní mez nad 13,9 nemá pásmo nad cílem

**ID:** `SYMBOL-adcf53fc346882b8` · **Funkce:** `323–327` · **Zmrazený rozsah (historie):** `321–325` · **Původní název:** `test_f10_horni_mez_nad_13_9_bez_pasma_nad_cilem_2026_10_18`

**Příprava:** [`_cgm_stats`](#symbol-6573e2fae6ee950a) s horní mezí 14,5.

**Požadovaný assert contract:** `tar_nad_cilem_do_13_9_percent` je `None` a `tbr_3_0_3_9_percent` není `None`.

**Meze:** Atrapy přes `monkeypatch`; bez DB. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md), [CALC-BANDS-INTERVALS-API](../../medicina/mezilehla-cgm-pasma.md).

<a id="symbol-05ffac7e48a2920a"></a>
#### 16. Nová pole jsou nepovinná

**ID:** `SYMBOL-05ffac7e48a2920a` · **Funkce:** `330–335` · **Zmrazený rozsah (historie):** `328–333` · **Původní název:** `test_f10_pole_jsou_pridavna_2026_10_18`

**Příprava:** Pole modelu [`CGMStatsResponse`](../backend/statistiky-cgm-api.md#symbol-3fd549deefb8d6a4).

**Požadovaný assert contract:** Obě nová pole existují a nejsou povinná.

**Meze:** Jen schéma. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-a1bfb4df8c762b38"></a>
#### 17. Kontakt z konfigurace

**ID:** `SYMBOL-a1bfb4df8c762b38` · **Funkce:** `342–347` · **Zmrazený rozsah (historie):** `340–345` · **Původní název:** `test_e6_kontakt_z_konfigurace_2026_10_18`

**Příprava:** Kontakt podpory s mezerami na testovací adrese (neopisuje se); volá [`app_kontakt`](../backend/kontakt-a-adresy.md#symbol-c296282867bec0f6).

**Požadovaný assert contract:** `model_dump` je oříznutá adresa a `reason` i `message` `None`.

**Meze:** Atrapy přes `monkeypatch`; bez DB. Vazba: bez CALC karty (případ kontroluje kontakt z konfigurace).

<a id="symbol-9ad76566ecf7e9cd"></a>
#### 18. Prázdný kontakt je null

**ID:** `SYMBOL-9ad76566ecf7e9cd` · **Funkce:** `350–361` · **Zmrazený rozsah (historie):** `348–354` · **Původní název:** `test_e6_prazdny_kontakt_je_null_2026_10_18`

**Příprava:** Kontakt podpory jen z mezer.

**Požadovaný assert contract:** `model_dump` je `email` `None`, `reason` `not_configured` a `message` „Správce serveru nenastavil kontakt.“.

**Meze:** Atrapy přes `monkeypatch`; bez DB. Vazba: bez CALC karty (případ kontroluje kontakt z konfigurace).

<a id="symbol-f957112cdfc5a409"></a>
#### 19. Výchozí kontakt je prázdný a endpoint chce přihlášení

**ID:** `SYMBOL-f957112cdfc5a409` · **Funkce:** `364–378` · **Zmrazený rozsah (historie):** `357–370` · **Původní název:** `test_e6_default_zachova_produkci_a_endpoint_chce_prihlaseni_2026_10_18`

**Příprava:** Výchozí hodnota pole nastavení, routy routeru `app_kontakt`, závislosti a text `backend/main.py`.

**Požadovaný assert contract:** Výchozí kontakt je prázdný; router má jedinou routu `/app/kontakt` s metodou GET; mezi závislostmi je `get_current_user`; `main.py` obsahuje zapojení routeru s prefixem `/api/v1`.

**Meze:** Bez DB; `main.py` jen jako text. Vazba: bez CALC karty (případ kontroluje kontakt z konfigurace).

<a id="symbol-7af5c1bc84d731d5"></a>
#### 20. Potvrzení soukromí s hodnotami majitele

**ID:** `SYMBOL-7af5c1bc84d731d5` · **Funkce:** `385–400` · **Zmrazený rozsah (historie):** `377–389` · **Původní název:** `test_f9_default_presne_jako_dosud_2026_10_18`

**Příprava:** Nastavení potvrzení pro 2 pacienty z 29. 9. 2026 s odkazem na plán vln (O14 A).

**Požadovaný assert contract:**  [`privacy_review_fields`](../dohled/server-jadro.md#symbol-2ba91109792edf8e) pro 2 vrátí `not_required`, limit 2, potvrzení pro 2, datum a odkaz obsahující `PLAN-VLN.md` a `O14`; [`privacy_review_state`](../dohled/server-jadro.md#symbol-9310a30a875b17dc) pro 3 vrátí `required`.

**Meze:** Atrapy přes `monkeypatch`; bez DB. Výchozí hodnotu kódu uvádí docstring (0, viz další případ). Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-7a1e427cabf6bbaa"></a>
#### 21. Čistý vlastní server potvrzení vypne

**ID:** `SYMBOL-7a1e427cabf6bbaa` · **Funkce:** `403–416` · **Zmrazený rozsah (historie):** `392–403` · **Původní název:** `test_f9_cisty_self_host_vypne_potvrzeni_2026_10_18`

**Příprava:** Výchozí hodnota `privacy_review_confirmed_for`; nastavení na 0.

**Požadovaný assert contract:** Výchozí hodnota je 0; pro 2 pacienty `required` a limit 1; tři pole potvrzení `None`; stav pro 1 `not_required`, pro 2 `required`.

**Meze:** Atrapy přes `monkeypatch`; bez DB. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-51dc01168d871225"></a>
#### 22. Jiné potvrzení z konfigurace

**ID:** `SYMBOL-51dc01168d871225` · **Funkce:** `419–428` · **Zmrazený rozsah (historie):** `406–415` · **Původní název:** `test_f9_jine_potvrzeni_z_konfigurace_2026_10_18`

**Příprava:** Potvrzení pro 3 pacienty z 1. 11. 2026 s odkazem `docs/x.md`.

**Požadovaný assert contract:** Pro 3 pacienty `not_required`, limit 3 a pole (3, `2026-11-01`, `docs/x.md`).

**Meze:** Atrapy přes `monkeypatch`; bez DB. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-0f0b170d04ff30ea"></a>
#### 23. Text nemoci vyká

**ID:** `SYMBOL-0f0b170d04ff30ea` · **Funkce:** `435–441` · **Zmrazený rozsah (historie):** `422–428` · **Původní název:** `test_e1_text_nemoci_vyka_2026_10_18`

**Příprava:**  [`sestav_text_nemoci`](../backend/ukazatele-mozne-nemoci.md#symbol-b558c5276166b3f7) pro úroveň `alert` s teplotní odchylkou 0,6; šablona `SICK_DAY_TEXT_SABLONA`.

**Požadovaný assert contract:** Text obsahuje „nevysazujte“ a „Měřte častěji“, neobsahuje tykající tvary; šablona obsahuje „11,1 mmol/l“; text malými písmeny neobsahuje „dávk“.

**Meze:** Bez DB. Vazba: bez CALC karty (případ kontroluje formu oslovení v textu).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u14-backend-zbytky-2026-10-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u14_backend_zbytky_2026_10_18.py` · **Umístění:** `1–441` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring odkazuje na zprávy Zkušebny U11-A a U11-B a rozhodnutí majitele E1 až E7; uvádí, které případy na HEAD 11bd9467 padaly a které jsou pojistky (historické tvrzení). Před importem aplikace nastaví přes `os.environ.setdefault` testovací proměnné prostředí (hodnoty se zde neopisují). Importuje služby a routery jednotlivých bodů a pomůcky golden sady.

<a id="symbol-6a834cecfa4c516c"></a>
#### `setup_schema`

**ID:** `SYMBOL-6a834cecfa4c516c` · **Umístění:** `69–71` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-89baa17194f78e1e"></a>
#### `test_b3_omezovac_s_vysledky_z_katalogu_hlasi_duvod_2026_10_18._detail` (vnořená funkce)

**ID:** `SYMBOL-89baa17194f78e1e` · **Umístění:** `82–83` · **Role:** pomocná definice · **Vlastník:** [případ 10.1 `test_b3_omezovac_s_vysledky_z_katalogu_hlasi_duvod_2026_10_18`](#symbol-00c2065ad529d0a8)

Asynchronní vnořená funkce; vstupy session, dotaz a limit. Vrátí dvojici (odpověď s jednou položkou rohlíku z cache, stav `limit`). Nahrazuje [`search_foods_detail`](../backend/potraviny-hledani.md#symbol-db6023c73e40f0fe). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 88.

<a id="symbol-4d49d954c474a7ce"></a>
#### `test_b3_omezovac_s_vysledky_z_katalogu_hlasi_duvod_2026_10_18._usda` (vnořená funkce)

**ID:** `SYMBOL-4d49d954c474a7ce` · **Umístění:** `85–86` · **Role:** pomocná definice · **Vlastník:** [případ 10.1 `test_b3_omezovac_s_vysledky_z_katalogu_hlasi_duvod_2026_10_18`](#symbol-00c2065ad529d0a8)

Asynchronní vnořená funkce s libovolnými argumenty; vrátí prázdný seznam. Nahrazuje hledání USDA. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 89.

<a id="symbol-1bfd3dcf41e7c109"></a>
#### `test_b3_off_nevolano_tvar_beze_zmeny_2026_10_18._detail` (vnořená funkce)

**ID:** `SYMBOL-1bfd3dcf41e7c109` · **Umístění:** `99–100` · **Role:** pomocná definice · **Vlastník:** [případ 10.2 `test_b3_off_nevolano_tvar_beze_zmeny_2026_10_18`](#symbol-21446f9337e6689e)

Asynchronní vnořená funkce; vstupy session, dotaz a limit. Vrátí dvojici (tři položky z cache, stav `nevolano`). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 102.

<a id="symbol-ae85f9f74e8568f0"></a>
#### `_pozadavek`

**ID:** `SYMBOL-ae85f9f74e8568f0` · **Umístění:** `112–113` · **Role:** pomocná definice

Vstup základní adresa. Vrátí jmenný objekt s atributem `base_url` jako náhradu požadavku. Podle výskytu jména ve zdroji ho používají 2 z 23 případů modulu (č. 3, 4).

<a id="symbol-833105b24a39a9ac"></a>
#### `_g7_db`

**ID:** `SYMBOL-833105b24a39a9ac` · **Umístění:** `187–193` · **Zmrazený rozsah (historie):** `185–191` · **Role:** pomocná definice

Bez vstupu. Vrátí [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se čtyřmi výsledky: smíšený inzulin 0, dvakrát dva protokoly po 6,0 U (podle komentářů bucket a záloha přes buckety) a celkový počet výskytů 7. Podle výskytu jména ve zdroji ho žádný z 23 případů modulu nevolá přímo; používá ho helper [`_g7`](#symbol-6d5cca15c24a8cd2).

<a id="symbol-6d5cca15c24a8cd2"></a>
#### `_g7`

**ID:** `SYMBOL-6d5cca15c24a8cd2` · **Umístění:** `196–207` · **Zmrazený rozsah (historie):** `194–205` · **Role:** pomocná definice

Asynchronní; vstup gramy sacharidů v katalogu. Zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) (CGM 8,0, IOB 0, stabilní trend, čerstvé CGM, katalog 300 g) nad [`_g7_db`](#symbol-833105b24a39a9ac), aserce vyžaduje vyčerpanou atrapu a vrátí odpověď. Podle výskytu jména ve zdroji ho používají 2 z 23 případů modulu (č. 9, 10).

<a id="symbol-6573e2fae6ee950a"></a>
#### `_cgm_stats`

**ID:** `SYMBOL-6573e2fae6ee950a` · **Umístění:** `278–297` · **Zmrazený rozsah (historie):** `276–295` · **Role:** pomocná definice

Asynchronní; vstupy `monkeypatch` a horní mez (výchozí 10,0). Složí 20 řádků z `_HODNOTY` po 5 minutách před aktuálním časem, nahradí cíle uživatele a načtení řádků v routeru statistik vnořenými funkcemi, zavolá [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a) za 1 den a vrátí dvojici (odpověď, pásma [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) s vahami [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780) pro okno 1 dne a dolní mez 3,9). Podle výskytu jména ve zdroji ho používají 3 z 23 případů modulu (č. 13, 14, 15).

<a id="symbol-6bad68627803f08b"></a>
#### `_cgm_stats._cile` (vnořená funkce)

**ID:** `SYMBOL-6bad68627803f08b` · **Umístění:** `285–286` · **Zmrazený rozsah (historie):** `283–284` · **Role:** pomocná definice · **Vlastník:** [`_cgm_stats`](#symbol-6573e2fae6ee950a)

Asynchronní vnořená funkce; vstupy session a ID uživatele; vrátí dvojici (3,9, horní mez z vlastníka). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_cgm_stats`) na ř. 291.

<a id="symbol-31bb6e37d748099e"></a>
#### `_cgm_stats._radky` (vnořená funkce)

**ID:** `SYMBOL-31bb6e37d748099e` · **Umístění:** `288–289` · **Zmrazený rozsah (historie):** `286–287` · **Role:** pomocná definice · **Vlastník:** [`_cgm_stats`](#symbol-6573e2fae6ee950a)

Asynchronní vnořená funkce; vstupy session, ID uživatele, začátek, konec a dny; vrátí dvojici (řádky vlastníka, `None`). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_cgm_stats`) na ř. 292.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce, vnořené třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-e894fe6b1ded9433"></a>`SYMBOL-e894fe6b1ded9433` · 657 | `test_export_round_trip.lambda#1`, přesunuto mimo veřejný kód | [případ 2.35 `test_export_round_trip`](#symbol-8bfce0e4cfd8a811) | Patří ke kontrole, která je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. |
| <a id="symbol-f8ee4aebd82811d4"></a>`SYMBOL-f8ee4aebd82811d4` · 90 | `test_b3_omezovac_s_vysledky_z_katalogu_hlasi_duvod_2026_10_18.lambda#1`, náhrada `zaznamenej_hledani` přes `monkeypatch` | [případ 10.1 `test_b3_omezovac_s_vysledky_z_katalogu_hlasi_duvod_2026_10_18`](#symbol-00c2065ad529d0a8) | Přijme libovolné argumenty a vrátí `None`; záznam hledání se v testu nevykoná. |
| <a id="symbol-587530fc6886eda2"></a>`SYMBOL-587530fc6886eda2` · 103 | `test_b3_off_nevolano_tvar_beze_zmeny_2026_10_18.lambda#1`, náhrada `zaznamenej_hledani` přes `monkeypatch` | [případ 10.2 `test_b3_off_nevolano_tvar_beze_zmeny_2026_10_18`](#symbol-21446f9337e6689e) | Přijme libovolné argumenty a vrátí `None`; záznam hledání se v testu nevykoná. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název nebo docstring. Docstringy jako „dnes spadne“ jsou historická tvrzení autora testu, zde se nespouštělo. Rozpory komentáře a kódu jsou uvedené u dotčeného případu s odkazem na FIND. Moduly 2, 3, 7, 8, 9 a 10 obsahují případy, které čtou jen text zdrojových souborů serveru (v modulu 2 kód dávky, v modulu 3 `conftest.py`), mobilu, `.gitignore` nebo skriptu, ne jejich běh; meze to uvádějí. Tvrzení o produkčním chování se zde nově nečetla a vedou na přijaté reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 212 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, síť ani podproces. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01 a pomůcky z `tests/test_bolus_golden.py` přes její přijatou stránku. Produkční služby, routery, migrace, `backend/consent_texts.json`, vzorový soubor katalogu, soubory mobilu, `backend/main.py`, `.gitignore` ani skript knihoven reportu se zde nově nečetly. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
