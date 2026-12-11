# Testy soukromí: období, kvalita CGM, rebound, snímky a texty reportu

**Vlastník oblasti:** vývoj / testy reportu pro lékaře, které dávka W1-24 zařadila do domény soukromí (období a změna času, filtr kvality CGM, Post-hypo Rebound Rate, snímky metrik, texty a vykreslení reportu).  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_report_rebound_dve_meritka_2026_09_23.py`, `test_report_rebound_hodnotitelne_2026_09_23.py`, `test_report_snapshots.py`, `test_report_texty_2026_09_2x.py` a `test_report_v10_2026_09_27.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru (na disku) | Řádky |
|---|---|---:|
| `backend/tests/test_report_period_dst_2026_07.py` | `c85345f11bc0819e1905173ad2e4033d1e150785b61fcb2508eaf2b7f40ec3cf` | 123 |
| `backend/tests/test_report_quality_flag_2026_08.py` | `c3535f8e6d34235c7ef7d994d3c788e2dd34ef292684940669bb6b22b0a27b6f` | 550 |
| `backend/tests/test_report_rebound_dve_meritka_2026_09_23.py` | `7e69dad3d600a0f59a21b822c997444727326a4eb20afd6917b648c21e7173b5` | 310 |
| `backend/tests/test_report_rebound_hodnotitelne_2026_09_23.py` | `30f5ae03eb6cb520eb5ed6a84295aa824294b4b20758895f0345b385594bba07` | 251 |
| `backend/tests/test_report_snapshots.py` | `e36895d608012b2c451794d2352a864335c1b37c3f5f4a13e782054128b51b4f` | 164 |
| `backend/tests/test_report_snapshots_db.py` | `2de509f5c19877cd7a6c3793aa37d3273326d1d21a2f18919b6b5ef15b1232b8` | 128 |
| `backend/tests/test_report_texty_2026_09_2x.py` | `e5df1cbf103c8ab021ea087d54ede517ce2d5eec0b261431df880b2ae4ebc3c0` | 579 |
| `backend/tests/test_report_v10_2026_09_27.py` | `12279c5dfbf794bb585389d00635ac297611fd73c95aae4380e864fa77ed02fa` | 460 |

Všech osm souborů má na disku konce řádků LF.

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Skládání reportu](../backend/report-skladani.md) · [Výběr a pokrytí CGM v reportu](../backend/report-cgm-vyber-a-pokryti.md) · [Statistiky CGM](../backend/statistiky-cgm-api.md) · [Rebound v reportu](../backend/report-tar-rebound.md) · [Cache a snímky reportu](../backend/report-cache-snapshot.md) · [Prahy reportu](../backend/report-prahy.md) · [Glykemická knihovna](../backend/glykemicka-knihovna.md)

Osm serverových testových modulů reportu pro lékaře: začátek období při změně času (modul 1), vynechání hodnot označených ingestem v `quality_flag` a shoda reportu se `/statistics` (modul 2), Post-hypo Rebound Rate se dvěma měřítky a jmenovatelem z hodnotitelných příhod (moduly 3 a 4), snímky metrik a trend mezi reporty (moduly 5 a 6) a texty a vykreslení reportu (moduly 7 a 8). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

Dávka zařadila tyto moduly do domény soukromí, ale ochranu osobních údajů většina z nich netestuje. Soukromí se přímo týkají jen tři místa: dva podvržené názvy pera se v HTML reportu neobjeví ani escapované (modul 7, případ 7), podvržený název jídla je v HTML jen v escapované podobě (modul 7, případ 8) a metriky snímku se v testu čtou přes `decrypt_json` (modul 6, případ 1). Že je sloupec metrik v DB uložený šifrovaně, žádný z těchto testů neověřuje; endpoint trendu se volá jen s hlavičkami jednoho testovacího uživatele a oddělení dat mezi uživateli žádný případ neověřuje. Žádný z testů nedokládá ochranu soukromí obecně; kde název nebo komentář slibuje víc, uvádějí to meze.

V souborech je 179 evidovaných identit: 112 terminálních test cases, 52 vlastních pomocných definic, 8 registračních kořenů (každý modul jako celek) a 7 vnořených funkcí a lambd. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a jiné symboly soubory nemají.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/L, čas v minutách, hodinách nebo dnech podle testu, podíly v %, inzulin v jednotkách U. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-BANDS](../../medicina/statistiky.md), [CALC-MEAN-SD-CV](../../medicina/statistiky.md), [CALC-GMI](../../medicina/statistiky.md), [CALC-AGP](../../medicina/statistiky.md) a [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md) — pásma, průměr/SD/CV, GMI, AGP a serverový souhrn `/statistics` nad filtrovanými čteními (modul 2).
- [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md) a [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md) — Post-hypo Rebound Rate: okno, jmenovatel, dvě měřítka a popis v reportu (moduly 3 a 4).
- [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md) a [CALC-REPORT-SNIMKY](../../technika/report-snimky.md) — obsah snímku metrik a trend mezi reporty (moduly 5 a 6).
- [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md), [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md) a [CALC-CGM-EPISODES](../../medicina/epizody.md) — cíl TIR, srovnání s předchozím obdobím, Wellness za období a trvání hypo (modul 7).
- [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md), [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md), [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md) a [CALC-REPORT-ISF-BRIDGES](../../technika/report-isf-auc.md) — korelace, časté korekce, léčba hypa a ISF v reportu (moduly 7 a 8).
- [CALC-REPORT-BLOKY](../../medicina/report-semafory.md), [CALC-REPORT-AGP](../../technika/report-grafy.md), [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md), [CALC-REPORT-BVI](../../technika/report-souhrnne-panely.md), [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md) a [CALC-REPORT-ENGAGEMENT-COUNTS](../../technika/report-zaznamy-a-porovnani-inzulinu.md) — bloky dne, AGP v reportu, nalačno, BVI, žebříček jídel a záznamy zapojení (moduly 7 a 8).

Případy bez glykemického výpočtu (časové zóny, textové kontroly zdroje, katalogy textů, verze cache, escapování) vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář, docstring nebo název odporuje kódu, platí kód.

## Modul 1: `test_report_period_dst_2026_07.py`

**Zdroj:** `backend/tests/test_report_period_dst_2026_07.py`

Serverový modul AUDIT-FIX 2026-07 (kap. 2.7) hlídá, že začátek období reportu [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) padne na pražskou půlnoc i v týdnu se změnou času. Místní čas převádí [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de). Docstring uvádí data přechodů v roce 2026 (29. 3. a 25. 10.) a doporučuje běh s `--noconftest`; modul přepisuje fixture `setup_schema` prázdnou verzí. Případy nežádají argumentem žádnou fixture z `conftest.py`.

### Dohledatelné test cases

<a id="symbol-56ebad3458cbc90d"></a>
#### 1. Pražská zóna zná přechody času v roce 2026

**ID:** `SYMBOL-56ebad3458cbc90d` · **Funkce:** `39–45` · **Původní název:** `test_zoneinfo_dst_transitions_2026`

**Příprava:** Místní půlnoci 28. a 30. 3. a 24. a 26. 10. 2026 v `REPORT_TZ` (pomocník `_local_midnight`).

**Požadovaný assert contract:** Posun proti UTC je 28. 3. 1 h, 30. 3. 2 h, 24. 10. 2 h a 26. 10. 1 h.

**Meze:** Ověřuje jen databázi časových zón v prostředí běhu, ne kód reportu. Vazba: bez CALC karty.

<a id="symbol-9bf8bf5e2f5cb0b0"></a>
#### 2. Bez změny času dá začátek období totéž co odečtení N × 24 h

**ID:** `SYMBOL-9bf8bf5e2f5cb0b0` · **Funkce:** `49–57` · **Původní název:** `test_no_dst_week_equals_fixed_24h_arithmetic`

**Příprava:** Konec období je místní půlnoc 16. 7. 2026; délky 7, 14 a 30 dní.

**Požadovaný assert contract:** Pro každou délku je výsledek [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) roven konci v UTC minus `days` dní, padne na pražskou půlnoc (`_is_prague_midnight`) a jeho místní datum je konec minus `days` dní.

**Meze:** Jen letní čas bez přechodu v okně. Vazba: bez CALC karty.

<a id="symbol-3dda04661fe9da3c"></a>
#### 3. Jarní změna času: období za 7 dní začne o půlnoci 25. 3.

**ID:** `SYMBOL-3dda04661fe9da3c` · **Funkce:** `61–78` · **Původní název:** `test_spring_forward_march_2026`

**Příprava:** Konec 1. 4. 2026 0:00 letního času (posun 2 h), délka 7 dní.

**Požadovaný assert contract:** Konec má posun 2 h. Začátek je pražská půlnoc 25. 3. s posunem 1 h a období má v UTC 167 h. Pevné odečtení 7 × 24 h od konce v UTC na půlnoc nepadne a místně vyjde 23:00.

**Meze:** Jeden přechod a jedna délka období. Pevné odečtení počítá test sám; dřívější kód reportu se nespouští. Vazba: bez CALC karty.

<a id="symbol-86733e1fcc0d9c93"></a>
#### 4. Podzimní změna času: období za 7 dní začne o půlnoci 21. 10.

**ID:** `SYMBOL-86733e1fcc0d9c93` · **Funkce:** `82–98` · **Původní název:** `test_fall_back_october_2026`

**Příprava:** Konec 28. 10. 2026 0:00 zimního času (posun 1 h), délka 7 dní.

**Požadovaný assert contract:** Konec má posun 1 h. Začátek je pražská půlnoc 21. 10. s posunem 2 h a období má v UTC 169 h. Pevné odečtení 7 × 24 h na půlnoc nepadne a místně vyjde 1:00.

**Meze:** Jeden přechod a jedna délka období. Vazba: bez CALC karty.

<a id="symbol-eb47abdabd51c111"></a>
#### 5. Konec období mimo půlnoc se zarovná na půlnoc

**ID:** `SYMBOL-eb47abdabd51c111` · **Funkce:** `102–106` · **Původní název:** `test_non_midnight_input_is_normalized`

**Příprava:** Konec 31. 3. 2026 12:30:45 místního času, délka 3 dny.

**Požadovaný assert contract:** Začátek je pražská půlnoc s místním datem 28. 3.

**Meze:** Jeden vstup. Vazba: bez CALC karty.

<a id="symbol-1fb0ddad45bcc37d"></a>
#### 6. Počet kalendářních dní v období odpovídá délce

**ID:** `SYMBOL-1fb0ddad45bcc37d` · **Funkce:** `114–123` · **Původní název:** `test_local_day_count_matches_days`

**Příprava:** Parametrizace pěti kombinací konce a délky v roce 2026: 1. 4. a 7 dní, 2. 4. a 14, 28. 10. a 7, 30. 10. a 30, 16. 7. a 14.

**Požadovaný assert contract:** Krokování po jednom dni místního času od začátku z [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) ke konci dá přesně `days` kroků.

**Meze:** Docstring říká „vždy“; test ověřuje pět kombinací. Krok podle komentáře posouvá hodiny na stěně, ne pevných 24 h. Vazba: bez CALC karty.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-period-dst-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_period_dst_2026_07.py` · **Umístění:** `1–123` · **Role:** registrační kořen

Registrační kořen modulu. Importuje z `routers.export_report` `REPORT_TZ`, `prague_period_start` a `to_local`, přepisuje fixture `setup_schema` (rozsah `session`) a definuje pomocníky `_local_midnight` a `_is_prague_midnight`. Případy jsou synchronní, jeden je parametrizovaný (pět sad). `pytestmark` modul nemá.

<a id="symbol-950be5b740ef146b"></a>
#### `setup_schema`

**ID:** `SYMBOL-950be5b740ef146b` · **Umístění:** `24–26` · **Role:** pomocná definice

Fixture s rozsahem `session`: prázdné přepsání stejnojmenné fixture z `conftest.py` (nečteno); podle docstringu modul nepotřebuje DB. Žádný případ ji nežádá argumentem.

<a id="symbol-d3b80b9b7f08098b"></a>
#### `_local_midnight`

**ID:** `SYMBOL-d3b80b9b7f08098b` · **Umístění:** `29–30` · **Role:** pomocná definice

Vrátí půlnoc zadaného dne v zóně `REPORT_TZ`. Podle výskytu jména ve zdroji ho používá 5 z 6 případů modulu (č. 1, 2, 3, 4, 6).

<a id="symbol-1b7dc03f84c14c08"></a>
#### `_is_prague_midnight`

**ID:** `SYMBOL-1b7dc03f84c14c08` · **Umístění:** `33–35` · **Role:** pomocná definice

Převede čas přes [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de) a vrátí, zda jsou hodina, minuta, sekunda i mikrosekunda nulové. Podle výskytu jména ve zdroji ho používá 4 z 6 případů modulu (č. 2, 3, 4, 5).

## Modul 2: `test_report_quality_flag_2026_08.py`

**Zdroj:** `backend/tests/test_report_quality_flag_2026_08.py`

Serverový modul CGM GUARD v reportu (26. 8. 2026) hlídá, že report pro lékaře vynechává hodnoty, které ingest označil v `quality_flag`, a že report a `/statistics` dávají nad stejnými daty stejná čísla. Report vybírá čtení přes `er.CGM_SENSOR_ONLY` s podmínkou [`cgm_quality_clause`](../backend/report-cgm-vyber-a-pokryti.md#symbol-1381820a61cc77bb) (ta podle testu odpovídá [`stats_exclusion_clause`](../backend/cgm-zdroje.md#symbol-eff74ded64d987f0)), křivku přes `er.CGM_SENSOR_WITH_SUSPECT` a [`cgm_reading_is_suspect`](../backend/report-cgm-vyber-a-pokryti.md#symbol-03603a43f2075294). Statistiky volá test přímo: [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a) a [`get_daily_tir`](../backend/statistiky-cgm-api.md#symbol-992e69a666b810b2); AGP [`get_agp_data`](../backend/report-trend-agp.md#symbol-0a6612b42156b6fe). Reportovou stranu přepočítává test sám funkcemi [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6), [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780), [`mean_sd_cv`](../backend/glykemicka-knihovna.md#symbol-a9a2f2ce36c7950d) a [`gmi_percent`](../backend/glykemicka-knihovna.md#symbol-a94bdb4ef96290f6). Ingest guard zastupují [`get_guard_by_id`](../backend/cgm-zdroje.md#symbol-1da455ca3ecd7ff6) a [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489). SQL dotazy jdou proti in-memory SQLite s tabulkou `glucose_readings` z modelu a ručně založenou tabulkou `user_profiles`; harness je podle komentáře převzatý z `test_agp_cgm_sources_2026_07.py` (nečteno). Okna dat se počítají od hodin běhu (`datetime.now`). Docstring doporučuje běh s `--noconftest`; modul přepisuje `setup_schema` a má automatickou fixture `_clean_cgm_context`. Případy nežádají argumentem žádnou fixture z `conftest.py`.

### Dohledatelné test cases

<a id="symbol-4c113d23c2211bfd"></a>
#### 1. Po vyloučení označeného vysokého úseku vyjde TIR výběru reportu 100 %

**ID:** `SYMBOL-4c113d23c2211bfd` · **Funkce:** `236–253` · **Původní název:** `test_flagged_readings_change_report_tir`

**Příprava:** Parametrizace podle `sorted(cgm_guard.STATS_EXCLUDED_FLAGS)`. Data `_dataset` jednou bez příznaku a jednou s příznakem `flag` na posledních 3 h (15,0 mmol/L). Hodnoty vybírá `_report_values` přes `er.CGM_SENSOR_ONLY`, TIR počítá [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) s výchozím pásmem.

**Požadovaný assert contract:** TIR bez příznaku je pod 100, s příznakem právě 100,0 a obě hodnoty se liší.

**Meze:** Výběr dělá test sám SQL dotazem s produkční podmínkou, nevolá builder reportu. Pásmo TIR je výchozí, ne cíl pacienta. Obsah množiny příznaků se zde nečetl. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-0d74c302b3e912a8"></a>
#### 2. Příznak `trend_unreliable` hodnotu z výběru reportu nevyřadí

**ID:** `SYMBOL-0d74c302b3e912a8` · **Funkce:** `256–264` · **Původní název:** `test_trend_unreliable_is_deliberately_kept`

**Příprava:** Data `_dataset` s příznakem `cgm_guard.FLAG_TREND_UNRELIABLE` na vysokém úseku a stejná data bez příznaku.

**Požadovaný assert contract:** Seznam hodnot z `_report_values` je v obou případech stejný.

**Meze:** Docstring tvrdí, že příznak není ve `STATS_EXCLUDED_FLAGS`; test to přímo neověřuje, jen shodu výběru. Vazba: bez CALC karty.

<a id="symbol-73746b70f5fb7da2"></a>
#### 3. Řádky bez příznaku (`NULL`) výběr reportu ponechá všechny

**ID:** `SYMBOL-73746b70f5fb7da2` · **Funkce:** `267–271` · **Původní název:** `test_historical_null_quality_flag_passes`

**Příprava:** Data `_dataset(None)`.

**Požadovaný assert contract:** Počet hodnot z `_report_values` se rovná počtu vložených řádků.

**Meze:** Syntetická data v SQLite, žádná skutečná historie. Vazba: bez CALC karty.

<a id="symbol-848bd993c108c7b9"></a>
#### 4. Přepočet reportu a `/statistics/cgm-stats` dají nad stejnými řádky stejná čísla

**ID:** `SYMBOL-848bd993c108c7b9` · **Funkce:** `278–327` · **Původní název:** `test_report_and_statistics_agree_on_tir`

**Příprava:** Parametrizace: bez příznaku a každý příznak z `sorted(cgm_guard.ALL_FLAGS)`. Dvě stejné SQLite DB z `_dataset(flag)` s profilem 4,0–9,0. [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a) se volá přímo pro 14 dní. Reportová strana vybere řádky `_report_rows` od `now` − 14 dní do `now` + 1 den a spočítá váhy [`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780) (okno do `now`), průměr, SD a CV [`mean_sd_cv`](../backend/glykemicka-knihovna.md#symbol-a9a2f2ce36c7950d) a pásma [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) za cílem 4,0–9,0.

**Požadovaný assert contract:** Odpověď statistik nese meze 4,0 a 9,0. Počet čtení se rovná počtu hodnot reportu. TIR, TBR1 a TAR1 se rovnají pásmům zaokrouhleným na 0,1, průměr a SD hodnotám zaokrouhleným na 0,01, CV na 0,1 a GMI z [`gmi_percent`](../backend/glykemicka-knihovna.md#symbol-a94bdb4ef96290f6) na 0,1.

**Meze:** Reportová strana je přepočet v testu nad produkční podmínkou výběru, ne výstup builderu reportu. Docstring popisuje dřívější falešně zelený stav testu; je to tvrzení autora testu. Obsah množiny příznaků se nečetl. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-MEAN-SD-CV](../../medicina/statistiky.md), [CALC-GMI](../../medicina/statistiky.md), [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-9efd0b4835985dd0"></a>
#### 5. `/statistics/cgm-stats` počítá TIR z cíle pacienta, bez profilu z 3,9–10,0

**ID:** `SYMBOL-9efd0b4835985dd0` · **Funkce:** `330–365` · **Původní název:** `test_patient_target_range_really_moves_statistics_tir`

**Příprava:** Data za 12 h: prvních 6 h 5,0 mmol/L, dalších 6 h 9,5. Profil 4,0–9,0 a podruhé bez profilu (`target_low=None`); [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a) pro 1 den.

**Požadovaný assert contract:** S profilem je TIR i TAR1 50 ± 0,3 % a TBR1 i TAR2 0,0. Bez profilu jsou meze 3,9 a 10,0 a TIR je 100,0.

**Meze:** Komentář vysvětluje odchylku od 50 % vážením časem; test ji připouští tolerancí. Vazba: [CALC-BANDS](../../medicina/statistiky.md), [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-64f0ed26c8955ee0"></a>
#### 6. Denní TIR v `/statistics/daily-tir` používá cíl pacienta

**ID:** `SYMBOL-64f0ed26c8955ee0` · **Funkce:** `368–391` · **Původní název:** `test_daily_tir_uses_patient_target_range`

**Příprava:** Stejná data jako v předchozím případu s profilem 4,0–9,0; [`get_daily_tir`](../backend/statistiky-cgm-api.md#symbol-992e69a666b810b2) pro 7 dní.

**Požadovaný assert contract:** Odpověď není prázdná. Podíl v cíli přepočtený přes počty čtení všech dnů je po zaokrouhlení na 0,1 roven 50 ± 0,5 %.

**Meze:** Jednotlivé dny se podle komentáře neověřují, protože okno může padnout do jednoho nebo dvou místních dnů. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-a6d12cb38b6b7b78"></a>
#### 7. Podmínka kvality reportu dá stejný SQL text jako podmínka ingest guardu

**ID:** `SYMBOL-a6d12cb38b6b7b78` · **Funkce:** `394–405` · **Původní název:** `test_report_and_statistics_use_the_same_shared_clause`

**Příprava:** Kompilace [`cgm_quality_clause`](../backend/report-cgm-vyber-a-pokryti.md#symbol-1381820a61cc77bb) a [`stats_exclusion_clause`](../backend/cgm-zdroje.md#symbol-eff74ded64d987f0) nad `GlucoseReading.quality_flag` s doslovnými hodnotami.

**Požadovaný assert contract:** Oba SQL texty jsou shodné.

**Meze:** Shoda textu nedokazuje volání téže funkce; docstring sám uvádí, že rozkopírování by tento test nechytil. Vazba: bez CALC karty.

<a id="symbol-4ef1ccbe8dfe1faa"></a>
#### 8. Guard `dexcom_share` neoznačí dvanáct hodnot 3,2 mmol/L

**ID:** `SYMBOL-4ef1ccbe8dfe1faa` · **Funkce:** `411–424` · **Původní název:** `test_hypo_is_never_flagged_at_ingest`

**Příprava:** Dvanáct stejných položek s hodnotou 3,2 mmol/L, časem `now` a `raw_value` 58; guard z [`get_guard_by_id`](../backend/cgm-zdroje.md#symbol-1da455ca3ecd7ff6) pro `dexcom_share` a [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489).

**Požadovaný assert contract:** `cgm_guard.HYPO_FAIL_OPEN_MMOL` je aspoň 3,9 a žádný příznak ve výsledku není nastavený.

**Meze:** Název říká „nikdy“; test ověřuje jeden guard a jednu řadu shodných hodnot. Jiné guardy a průběhy hodnot se nezkouší. Vazba: bez CALC karty.

<a id="symbol-c891599be4264fc8"></a>
#### 9. Označené řádky 3,2 mmol/L výběr reportu vyřadí

**ID:** `SYMBOL-c891599be4264fc8` · **Funkce:** `427–437` · **Původní název:** `test_flagged_hypo_row_would_still_be_counted_if_it_ever_existed`

**Příprava:** Data za 2 h s hodnotou 3,2 mmol/L a příznakem `cgm_guard.FLAG_FROZEN`.

**Požadovaný assert contract:** `_report_values` vrátí prázdný seznam.

**Meze:** Název říká, že by se takový řádek pořád počítal; kód požaduje opak, tedy prázdný výběr, a docstring to potvrzuje („VYHODÍ“). Platí kód. Test podle docstringu zaznamenává, že ochrana hypo hodnot stojí na guardu, ne na filtru. Vazba: bez CALC karty.

<a id="symbol-508f11fb5df2f8cf"></a>
#### 10. Výběr pro křivku podezřelé řádky ponechá, výběr pro metriky je vyřadí

**ID:** `SYMBOL-508f11fb5df2f8cf` · **Funkce:** `443–461` · **Původní název:** `test_curve_variant_keeps_suspect_rows_metrics_variant_does_not`

**Příprava:** Data `_dataset` s příznakem `cgm_guard.FLAG_SENSOR_INACTIVE`; výběr křivky SQL dotazem s `er.CGM_SENSOR_WITH_SUSPECT`, výběr metrik `_report_values`.

**Požadovaný assert contract:** Výběr křivky má víc řádků než výběr metrik, obsahuje 15,0 a výběr metrik 15,0 neobsahuje.

**Meze:** Vykreslení mezery (`y: None`) v grafu test neověřuje; popisuje ho jen docstring. Vazba: bez CALC karty.

<a id="symbol-5ab5a7eb1eddd20a"></a>
#### 11. `cgm_reading_is_suspect` odpovídá množině vyloučených příznaků

**ID:** `SYMBOL-5ab5a7eb1eddd20a` · **Funkce:** `464–470` · **Původní název:** `test_python_predicate_matches_sql_predicate`

**Příprava:** Každý příznak z `cgm_guard.ALL_FLAGS` a hodnota `None`.

**Požadovaný assert contract:** [`cgm_reading_is_suspect`](../backend/report-cgm-vyber-a-pokryti.md#symbol-03603a43f2075294) vrátí `True` právě pro příznaky ve `STATS_EXCLUDED_FLAGS` a pro `None` vrátí `False`.

**Meze:** Porovnává se s množinou příznaků, ne se zkompilovaným SQL. Vazba: bez CALC karty.

<a id="symbol-4c42bb96b6efd731"></a>
#### 12. Medián AGP nezahrne souběžnou řadu 20,0 s příznakem zamrzlé řady

**ID:** `SYMBOL-4c42bb96b6efd731` · **Funkce:** `476–488` · **Původní název:** `test_agp_percentiles_ignore_flagged_readings`

**Příprava:** Od `now` − 13 dní řada 6,0 mmol/L bez příznaku a souběžná řada 20,0 s `cgm_guard.FLAG_FROZEN`, obě po 5 min; [`get_agp_data`](../backend/report-trend-agp.md#symbol-0a6612b42156b6fe) pro 14 dní (časovou zónu nahrazuje fixture `_clean_cgm_context`).

**Požadovaný assert contract:** Výsledek není prázdný a množina mediánů `p50` obsahuje jen 6,0.

**Meze:** Ověřuje jen medián, ne ostatní percentily. Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-4733e1a58e3fbcd4"></a>
#### 13. Výběr reportu i `/statistics/cgm-stats` vynechají řádek `mock` i smazaný řádek

**ID:** `SYMBOL-4733e1a58e3fbcd4` · **Funkce:** `494–550` · **Původní název:** `test_known_remaining_divergences_report_vs_statistics`

**Příprava:** Den dat 5,0 mmol/L ze zdroje `dexcom_g7`, navíc řádek 20,0 se zdrojem `mock` a smazaný řádek 20,0. Podruhé samotná řada `mock` 20,0. [`get_cgm_stats`](../backend/statistiky-cgm-api.md#symbol-18c77bd223d1b51a) pro 14 dní a `_report_values`.

**Požadovaný assert contract:** Výběr reportu má o 2 řádky méně než data, `total_readings` statistik je stejné a průměr statistik je 5,0 ± 0,05. Pro samotný `mock` je výběr reportu prázdný a statistiky mají 0 čtení.

**Meze:** Název případu a nadpis sekce v komentáři (ř. 492) mluví o „známých zbylých rozdílech“; kód požaduje shodu obou stran a docstring uvádí, že dluh je splacen a test je pozitivní parita. Platí kód. Arbitráž zdrojů se podle docstringu hlídá jinde. Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-quality-flag-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_quality_flag_2026_08.py` · **Umístění:** `1–550` · **Role:** registrační kořen

Registrační kořen modulu. Importuje model `GlucoseReading`, `routers.export_report` jako `er`, `routers.statistics` jako `st`, `services.cgm_ingest_guard` jako `cgm_guard` a `services.glucose_stats` jako `gs`. Definuje cíl testovacího profilu `TEST_TARGET_LOW = 4.0` a `TEST_TARGET_HIGH = 9.0` (komentář vysvětluje, proč záměrně není 3,9–10,0), třídy harnessu a pomocníky. Případy jsou synchronní; asynchronní endpointy spouští `_run` přes `asyncio.run`. Dva případy jsou parametrizované podle množin příznaků `cgm_guard.STATS_EXCLUDED_FLAGS` a `cgm_guard.ALL_FLAGS`; jejich obsah se zde nečetl. Automatická fixture `_clean_cgm_context` se zařadí k případům modulu.

<a id="symbol-ed29f341bc6c40be"></a>
#### `setup_schema`

**ID:** `SYMBOL-ed29f341bc6c40be` · **Umístění:** `50–52` · **Role:** pomocná definice

Fixture s rozsahem `session`: prázdné přepsání stejnojmenné fixture z `conftest.py` (nečteno); podle docstringu modul nepotřebuje DB. Žádný případ ji nežádá argumentem.

<a id="symbol-b76f506e461c0ab2"></a>
#### `_Result`

**ID:** `SYMBOL-b76f506e461c0ab2` · **Umístění:** `56–75` · **Role:** pomocná definice

Výsledek atrapy DB nad seznamem řádků s metodami `fetchall`, `all`, `first` a `scalar_one_or_none`. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používají ho helpery [`SqliteDb`](#symbol-e6386be60da2d48d).

<a id="symbol-ff1e1cc1e86a33ad"></a>
#### `_Result.__init__`

**ID:** `SYMBOL-ff1e1cc1e86a33ad` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-b76f506e461c0ab2)

Uloží řádky.

<a id="symbol-33ead5ea11acad16"></a>
#### `_Result.fetchall`

**ID:** `SYMBOL-33ead5ea11acad16` · **Umístění:** `60–61` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-b76f506e461c0ab2)

Vrátí řádky jako nový seznam.

<a id="symbol-40bf9085bd2576e1"></a>
#### `_Result.all`

**ID:** `SYMBOL-40bf9085bd2576e1` · **Umístění:** `63–64` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-b76f506e461c0ab2)

Vrátí řádky jako nový seznam.

<a id="symbol-4934edfe85eced91"></a>
#### `_Result.first`

**ID:** `SYMBOL-4934edfe85eced91` · **Umístění:** `66–70` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-b76f506e461c0ab2)

Vrátí první řádek nebo `None`. Docstring uvádí, že metodu potřebuje čtení cíle pacienta ve `/statistics`.

<a id="symbol-6701e6b87ae69652"></a>
#### `_Result.scalar_one_or_none`

**ID:** `SYMBOL-6701e6b87ae69652` · **Umístění:** `72–75` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-b76f506e461c0ab2)

Vrátí první sloupec prvního řádku nebo `None`; docstring uvádí čtení časové zóny pro `/statistics/daily-tir`.

<a id="symbol-cb2ffe1adff57f45"></a>
#### `_aware`

**ID:** `SYMBOL-cb2ffe1adff57f45` · **Umístění:** `78–90` · **Role:** pomocná definice

Řádkům ze SQLite doplní u časů bez zóny `timezone.utc` a vrátí je jako pojmenované n-tice se stejnými poli; prázdný vstup vrátí jako prázdný seznam. Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 10); dále helpery [`SqliteDb`](#symbol-e6386be60da2d48d), [`_report_rows`](#symbol-d4b33baa882db6cc), [`_report_values`](#symbol-1cd5f9020207719b).

<a id="symbol-e6386be60da2d48d"></a>
#### `SqliteDb`

**ID:** `SYMBOL-e6386be60da2d48d` · **Umístění:** `93–101` · **Role:** pomocná definice

Asynchronní atrapa DB nad synchronním spojením SQLite. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používají ho helpery [`_make_db`](#symbol-cef333d2c6dbdb38).

<a id="symbol-ff2880c3e0966e4d"></a>
#### `SqliteDb.__init__`

**ID:** `SYMBOL-ff2880c3e0966e4d` · **Umístění:** `94–96` · **Role:** pomocná definice · **Vlastník:** [`SqliteDb`](#symbol-e6386be60da2d48d)

Uloží spojení a založí prázdný seznam volání `calls`.

<a id="symbol-553f3c772e79eeea"></a>
#### `SqliteDb.execute`

**ID:** `SYMBOL-553f3c772e79eeea` · **Umístění:** `98–101` · **Role:** pomocná definice · **Vlastník:** [`SqliteDb`](#symbol-e6386be60da2d48d)

Provede dotaz synchronně, řádky upraví `_aware`, uloží dotaz s řádky do `calls` a vrátí `_Result`.

<a id="symbol-bf3748c410afc4ae"></a>
#### `_User`

**ID:** `SYMBOL-bf3748c410afc4ae` · **Umístění:** `104–106` · **Role:** pomocná definice

Atrapa uživatele s atributem `id`. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 4, 5, 6, 12, 13).

<a id="symbol-1d76da3c9fab4b0c"></a>
#### `_User.__init__`

**ID:** `SYMBOL-1d76da3c9fab4b0c` · **Umístění:** `105–106` · **Role:** pomocná definice · **Vlastník:** [`_User`](#symbol-bf3748c410afc4ae)

Nastaví `id` (výchozí 1).

<a id="symbol-cef333d2c6dbdb38"></a>
#### `_make_db`

**ID:** `SYMBOL-cef333d2c6dbdb38` · **Umístění:** `123–162` · **Role:** pomocná definice

Založí in-memory SQLite, vytvoří tabulku `glucose_readings` z modelu a ručně tabulku `user_profiles` se sloupci `user_id`, `target_low`, `target_high` a `timezone`. Když `target_low` není `None`, vloží profil uživatele 1 s cílem (výchozí 4,0–9,0). Vloží zadané řádky CGM uživatele 1 a vrátí `SqliteDb`. Podle výskytu jména ve zdroji ho používá 10 z 13 případů modulu (č. 1, 2, 3, 4, 5, 6, 9, 10, 12, 13).

<a id="symbol-1946415c09a5b6ad"></a>
#### `_series`

**ID:** `SYMBOL-1946415c09a5b6ad` · **Umístění:** `165–170` · **Role:** pomocná definice

Vytvoří řádky se stejnou hodnotou a zdrojem od `start` do `end` (bez `end`) s krokem `step_min` (výchozí 5 min) a volitelným `quality_flag`; kalibrace i smazání jsou `False`. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 5, 6, 9, 12, 13); dále helpery [`_dataset`](#symbol-db846296f0b33832).

<a id="symbol-90eedeba676e03ce"></a>
#### `_clean_cgm_context`

**ID:** `SYMBOL-90eedeba676e03ce` · **Umístění:** `174–187` · **Role:** pomocná definice

Automatická fixture (`autouse=True`). Nahradí `er.resolve_user_timezone` vnořenou funkcí `_tz` a před i po případu vynuluje kontextové proměnné `er._cgm_primary_var` a `er._cgm_segments_var`. Podle dekorátoru se zařadí ke 13 z 13 případů modulu; argumentem ji žádný případ nežádá. Docstring uvádí, že bez segmentů a primárního zdroje odpovídá výběr reportu podmínce `/statistics/cgm-stats`; to se zde nečetlo.

<a id="symbol-6dcde725062766ea"></a>
#### `_run`

**ID:** `SYMBOL-6dcde725062766ea` · **Umístění:** `190–191` · **Role:** pomocná definice

Spustí korutinu přes `asyncio.run`. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 4, 5, 6, 12, 13).

<a id="symbol-1cd5f9020207719b"></a>
#### `_report_values`

**ID:** `SYMBOL-1cd5f9020207719b` · **Umístění:** `194–202` · **Role:** pomocná definice

SQL výběr hodnot uživatele 1 v okně `since` až `until` (bez `until`) s podmínkami `er.CGM_SENSOR_ONLY`; vrátí seznam hodnot. Podle výskytu jména ve zdroji ho používá 6 z 13 případů modulu (č. 1, 2, 3, 9, 10, 13).

<a id="symbol-d4b33baa882db6cc"></a>
#### `_report_rows`

**ID:** `SYMBOL-d4b33baa882db6cc` · **Umístění:** `205–214` · **Role:** pomocná definice

Stejný výběr jako `_report_values`, ale vrátí řádky s hodnotou a časem seřazené vzestupně podle času. Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 4).

<a id="symbol-db846296f0b33832"></a>
#### `_dataset`

**ID:** `SYMBOL-db846296f0b33832` · **Umístění:** `217–229` · **Role:** pomocná definice

Vrátí řádky zdroje `dexcom_g7`: 5,0 mmol/L od `now` − 13 dní do `now` − 3 h a 15,0 v posledních 3 h s příznakem `flag`; vrací i začátek a `now`. Docstring uvádí „14 dní“; data začínají 13 dní před `now`, takže zasahují do 14 kalendářních dnů. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 1, 2, 3, 4, 10).

## Modul 3: `test_report_rebound_dve_meritka_2026_09_23.py`

**Zdroj:** `backend/tests/test_report_rebound_dve_meritka_2026_09_23.py`

Serverový modul `GB-REP-REBOUND` (23. 9. 2026) hlídá dvě měřítka ukazatele Post-hypo Rebound Rate: hlavní číslo za mezinárodním prahem nad 10,0 mmol/L a vedlejší za horní mezí pacienta se stejným jmenovatelem. Výpočet dělá [`_calc_rebound_rate`](../backend/report-tar-rebound.md#symbol-95cf2244c79b3163), report [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) a poznámku [`build_rebound_scale_note`](../backend/report-souvislosti.md#symbol-aa263dfd2c8f9bbc). Jeden případ čte zdroj [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f) přes `inspect.getsource`, jeden čte jako text soubor `routers/report_html.py`; ten se v tomto balíku nečetl. Docstring doporučuje běh bez DB s `--noconftest` a uvádí ukázkový příkaz s proměnnými prostředí (hodnoty připojovacích řetězců se na této stránce neopisují). Import `routers.report_html` je v bloku `try`: při `SyntaxError` (podle komentáře Python 3.10) se případy se značkou `_rh` přeskočí. Docstring modulu a dva názvy případů mluví o verdiktu rizika; pozdější komentáře v případech (D6-4 z 5. 10. 2026, R-1.6 z 6. 10. 2026) uvádějí, že verdikt byl z reportu odstraněn, a aserce to požadují. Případy nežádají argumentem žádnou fixture z `conftest.py`. České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou a aserce nad HTML je tak hledají; přesné podřetězce s HTML značkami a entitami jsou na stránce popsané slovy.

### Dohledatelné test cases

<a id="symbol-ad297a226bf5e704"></a>
#### 1. S mezí pacienta 7,8 vrátí výpočet hlavní i vedlejší číslo

**ID:** `SYMBOL-ad297a226bf5e704` · **Funkce:** `80–91` · **Původní název:** `test_pacient_s_prahem_7_8_dostane_obe_cisla`

**Příprava:** Data `_HYPOS` a `_PTS`; [`_calc_rebound_rate`](../backend/report-tar-rebound.md#symbol-95cf2244c79b3163) s `patient_threshold=7.8`.

**Požadovaný assert contract:** Hlavní: `rebound_count` 1, `rebound_evaluable` 4, `rebound_rate_pct` 25,0 a `threshold_mmol` 10,0. Vedlejší: `patient_threshold_mmol` 7,8, `patient_threshold_is_intl` `False`, `rebound_count_patient` 3 a `rebound_rate_patient_pct` 75,0.

**Meze:** Jedna sada čtyř hypo. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-20a6de3e98bc21b6"></a>
#### 2. Bez meze pacienta je vedlejší číslo `None`

**ID:** `SYMBOL-20a6de3e98bc21b6` · **Funkce:** `94–104` · **Původní název:** `test_pacient_bez_vlastniho_prahu_ma_druhe_cislo_nevime`

**Příprava:** Táž data bez `patient_threshold` a podruhé s `patient_threshold=None`.

**Požadovaný assert contract:** `rebound_rate_pct` je 25,0; `patient_threshold_mmol`, `patient_threshold_is_intl`, `rebound_count_patient` a `rebound_rate_patient_pct` jsou `None`. Oba výsledky jsou shodné.

**Meze:** Jen výpočet; čtení profilu pacienta se tu nezkouší. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-64f2bf011b5add46"></a>
#### 3. Mez pacienta 10,0 se označí jako shodná s mezinárodním prahem

**ID:** `SYMBOL-64f2bf011b5add46` · **Funkce:** `107–112` · **Původní název:** `test_pacient_s_prahem_presne_10_je_oznacen_jako_shodny`

**Příprava:** Táž data s `patient_threshold=10.0`.

**Požadovaný assert contract:** `patient_threshold_is_intl` je `True`, vedlejší i hlavní procento je 25,0 a vedlejší i hlavní počet je 1.

**Meze:** Komentář uvádí, že šablona číslo nepíše dvakrát; to ověřuje případ `test_report_pacient_s_prahem_10_neukazuje_dvakrat_totez`. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-3d622c2562875258"></a>
#### 4. Čtení rovné mezi pacienta 7,8 se jako rebound nepočítá, 7,9 ano

**ID:** `SYMBOL-3d622c2562875258` · **Funkce:** `115–119` · **Původní název:** `test_hranice_prahu_pacienta_je_ostra_stejne_jako_mezinarodni`

**Příprava:** Jedna hypo `_hypo(0)` a jedno čtení ve 30. min; mez pacienta 7,8.

**Požadovaný assert contract:** Při 7,8 je `rebound_count_patient` 0, při 7,9 je 1.

**Meze:** Docstring zmiňuje i hranici 10,0; ta se v tomto případu neověřuje. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-d0a54cbacb8a7b52"></a>
#### 5. Vedlejší číslo má stejný jmenovatel jen z hodnotitelných příhod

**ID:** `SYMBOL-d0a54cbacb8a7b52` · **Funkce:** `122–129` · **Původní název:** `test_vedlejsi_cislo_ma_tyz_jmenovatel_nehodnotitelne_nevstupuji`

**Příprava:** Tři hypo; čtení 9,0 po první, 7,0 po druhé a 6,0 až ve 2 000. min, takže třetí nemá data v okně. Mez 7,8.

**Požadovaný assert contract:** `rebound_evaluable` 2, `rebound_unevaluable` 1, hlavní procento 0,0 a vedlejší 50,0.

**Meze:** Jedna sada tří hypo. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-4a5aa079de18ffdd"></a>
#### 6. Bez hodnotitelné příhody jsou obě procenta `None`

**ID:** `SYMBOL-4a5aa079de18ffdd` · **Funkce:** `132–136` · **Původní název:** `test_zadna_hodnotitelna_je_none_i_pro_pacienta`

**Příprava:** Jedna hypo a jediné čtení ve 2 000. min; mez 7,8.

**Požadovaný assert contract:** Hlavní i vedlejší procento je `None` a `patient_threshold_mmol` je 7,8.

**Meze:** Jedna hypo. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-d5f7f58e86e3f6c2"></a>
#### 7. Mez pacienta nemění klíče hlavního čísla

**ID:** `SYMBOL-d5f7f58e86e3f6c2` · **Funkce:** `156–164` · **Původní název:** `test_hlavni_cislo_je_bit_identicke_s_dneskem`

**Příprava:** Dvě parametrizace: pět scénářů (čtyři hypo s vrcholy, jedna nehodnotitelná ze tří, žádná hodnotitelná, bez hypo, pět hypo s čteními 10,1, 10,0, 13,9, 3,5 a 7,8) krát pět mezí (`None`, 7,8, 10,0, 8,9 a 11,5). Výsledek bez meze se porovná s výsledkem s mezí.

**Požadovaný assert contract:** Všech sedm klíčů `_HLAVNI_KLICE` je v obou výsledcích stejných a `er._REBOUND_THRESHOLD_MMOL` je 10,0.

**Meze:** „Bit-identické s dneškem“ znamená v testu shodu dvou volání téže funkce v jednom běhu, ne srovnání s dřívější verzí kódu. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-38c83fd2e9dbdc1c"></a>
#### 8. Jádro reportu předává do výpočtu reboundu mez z profilu, při chybějící `None`

**ID:** `SYMBOL-38c83fd2e9dbdc1c` · **Funkce:** `167–177` · **Původní název:** `test_endpoint_posila_surovou_mez_z_profilu_ne_fallback_10`

**Příprava:** Zdroj [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f) přes `inspect.getsource`; úsek 600 znaků před a 200 znaků za prvním výskytem `_calc_rebound_rate(`.

**Požadovaný assert contract:** Úsek obsahuje `patient_threshold=_rebound_patient_high`, podmínku `_up_rd.target_high is not None` a `else None`. V celém zdroji jádra není `patient_threshold` přiřazený z `_tir_high`.

**Meze:** Jen textová kontrola zdroje, jádro se s DB nespouští. Vazba: bez CALC karty.

<a id="symbol-d063e192a2369d0e"></a>
#### 9. Řádek ukazatele nese obě popsaná čísla a nemá verdikt rizika

**ID:** `SYMBOL-d063e192a2369d0e` · **Funkce:** `214–231` · **Původní název:** `test_report_pacient_7_8_obe_cisla_obe_popsana_verdikt_z_10`

**Příprava:** Výsledek výpočtu s mezí 7,8 vykreslený `_render` s horní mezí 7,8; řádek vyřízne `_radek_ukazatele`. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** Řádek obsahuje hlavní „25% (1 z 4 hodnotitelných příhod)“, vedlejší číslo za horní mezí pacienta nad 7,8 mmol/L s 75 % (3 z 4), věty „ze stejných dat, ale za jiný práh“ a „nejde o rozpor“, popis „následoval po 1 z 4 hypo epizod (25 %).“ a větu, že popis ve sloupci Co měří je jen z hlavního čísla (mezinárodní práh 10,0). Řádek neobsahuje „riziko rebound hyperglykemie“ ani „Popis vpravo“.

**Meze:** Název mluví o verdiktu z 10,0; kód požaduje, aby verdikt rizika v řádku nebyl (komentář D6-4 z 5. 10. 2026). Platí kód. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-5590e8435b01e3b0"></a>
#### 10. Při vedlejším čísle 100 % nese řádek popis z hlavního čísla a slovo „riziko“ v něm není

**ID:** `SYMBOL-5590e8435b01e3b0` · **Funkce:** `235–246` · **Původní název:** `test_report_verdikt_nizke_riziko_plati_i_kdyz_pacientske_cislo_je_vysoke`

**Příprava:** Šest hypo, po každé čtení 9,5 mmol/L; mez 7,8. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** Výpočet dá hlavní 0,0 a vedlejší 100,0 %. Řádek obsahuje „0% (0 z 6 hodnotitelných příhod)“, vedlejší 100 % (6 z 6) a popis „následoval po 0 z 6 hypo epizod (0 %).“ a neobsahuje slovo „riziko“.

**Meze:** Název mluví o verdiktu „nízké riziko“; kód požaduje, aby slovo „riziko“ v řádku nebylo. Platí kód. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-17a044bb271075a8"></a>
#### 11. Bez meze pacienta řádek ukáže jen hlavní číslo

**ID:** `SYMBOL-17a044bb271075a8` · **Funkce:** `250–259` · **Původní název:** `test_report_pacient_bez_prahu_jen_hlavni_druhe_nedosazene`

**Příprava:** Výpočet bez meze; `_render` s `target_high=None`. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** Řádek obsahuje hlavní číslo a větu, že pacient nemá v profilu vlastní horní mez a druhé číslo nelze spočítat. Text „hodnotitelných příhod“ je v řádku jednou; „za horní mezí pacienta“ ani „se shoduje“ v něm nejsou.

**Meze:** Profil v renderu má i tak horní mez 10,0, protože `_render` hodnotu `None` nahradí 10,0; o druhém čísle rozhoduje jen slovník výpočtu. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-aa93783319c071b2"></a>
#### 12. S mezí pacienta 10,0 řádek nepíše totéž číslo dvakrát

**ID:** `SYMBOL-aa93783319c071b2` · **Funkce:** `263–269` · **Původní název:** `test_report_pacient_s_prahem_10_neukazuje_dvakrat_totez`

**Příprava:** Výpočet a render s mezí 10,0. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** Řádek obsahuje hlavní číslo a větu, že horní mez pacienta 10,0 mmol/L se shoduje s mezinárodním prahem a obě čísla jsou proto stejná. Text „hodnotitelných příhod“ je v řádku jednou a tučný nadpis „Vedlejší“ v něm není.

**Meze:** Jedno nastavení. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-8fe7326c50e48d36"></a>
#### 13. Slovník bez klíčů vedlejšího měřítka ukáže jen hlavní číslo

**ID:** `SYMBOL-8fe7326c50e48d36` · **Funkce:** `273–279` · **Původní název:** `test_stary_snapshot_bez_klicu_druheho_meritka_se_kresli_jako_dnes`

**Příprava:** Slovník jen s klíči hlavního čísla (1 z 4, 25,0 %), bez `patient_threshold_mmol`; `_render` s výchozí mezí. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** Řádek obsahuje hlavní číslo a neobsahuje „Vedlejší“, „shoduje“ ani „nemá v profilu“.

**Meze:** Skutečný uložený snímek se nečte; slovník je zadaný v testu. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-4109b551bf29ad78"></a>
#### 14. `build_rebound_scale_note` ve čtyřech stavech

**ID:** `SYMBOL-4109b551bf29ad78` · **Funkce:** `283–292` · **Původní název:** `test_helper_note_sam_o_sobe_ctyri_stavy`

**Příprava:** Přímé volání [`build_rebound_scale_note`](../backend/report-souvislosti.md#symbol-aa263dfd2c8f9bbc) se čtyřmi slovníky. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** Bez klíče meze vrátí prázdný řetězec. S mezí `None` text obsahuje „nelze spočítat“. S mezí 10,0 a `patient_threshold_is_intl` `True` obsahuje „se shoduje“. S odlišnou mezí 7,8 a vedlejším procentem `None` vrátí prázdný řetězec.

**Meze:** Jen čtyři zadané slovníky. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-0353ae92ec553a5f"></a>
#### 15. Popisek ukazatele v šabloně jmenuje obě měřítka a nemá text o verdiktu

**ID:** `SYMBOL-0353ae92ec553a5f` · **Funkce:** `295–310` · **Původní název:** `test_popisek_v_sablone_vysvetluje_obe_meritka`

**Příprava:** Text souboru `routers/report_html.py` (nečteno); regulární výraz od „Post-hypo Rebound Rate = %“ po konec řádku tabulky. Běží i bez `rh`.

**Požadovaný assert contract:** Popisek existuje a obsahuje, že se ukazatel uvádí ve dvou měřítkách, že hlavní je mezinárodní práh nad 10,0 mmol/L, že vedlejší je horní mez pacienta z jeho profilu a že se nedosazuje 10,0. Neobsahuje „z něj je verdikt riziko“. V celém souboru regulární výraz nenajde přiřazení `_rebound_interp` se slovem `patient` a soubor neobsahuje text `rebound_rate_patient_pct") > 50`.

**Meze:** Docstring případu říká, že popisek vysvětluje, „že verdikt je z 10,0“; kód požaduje, aby text o verdiktu v popisku nebyl (komentář D6-4). Platí kód. Jen textová kontrola šablony. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-rebound-dve-meritka-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_rebound_dve_meritka_2026_09_23.py` · **Umístění:** `1–310` · **Role:** registrační kořen

Registrační kořen modulu. Importuje `routers.export_report` jako `er` a v bloku `try` `routers.report_html` jako `rh` (při `SyntaxError` je `rh` `None` a důvod je v `_RH_DUVOD`). Definuje `_BACKEND`, počátek `_T0` (1. 9. 2026 12:00 UTC), data `_HYPOS` (čtyři hypo po 600 min) a `_PTS` (vrcholy 12,0, 8,5, 7,0 a 10,0 mmol/L vždy 40 min po začátku hypo), n-tici sedmi klíčů `_HLAVNI_KLICE` a značku `_rh` (`pytest.mark.skipif` při `rh is None`). Případy jsou synchronní; šest má značku `_rh` a jeden dvě parametrizace (5 × 5 kombinací).

<a id="symbol-a7a04ed8fbaf84a4"></a>
#### `_hypo`

**ID:** `SYMBOL-a7a04ed8fbaf84a4` · **Umístění:** `57–59` · **Role:** pomocná definice

Vrátí slovník hypo se začátkem `_T0` plus `start_min` minut (text ISO) a trváním `duration_min` (výchozí 20). Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 4, 5, 6, 7, 10); dále deklarace modulu na ř. 72.

<a id="symbol-b8349fd656fea02e"></a>
#### `_rows`

**ID:** `SYMBOL-b8349fd656fea02e` · **Umístění:** `62–66` · **Role:** pomocná definice

Z dvojic (minuta od `_T0`, hodnota) vytvoří řádky `SimpleNamespace` s `timestamp` a `value` seřazené podle času. Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 4, 5, 6, 7, 10); dále deklarace modulu na ř. 73.

<a id="symbol-6c5ede703265e34a"></a>
#### `_render`

**ID:** `SYMBOL-6c5ede703265e34a` · **Umístění:** `184–201` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) pro 14 dní (TIR 75, TBR1 1, TAR1 24, 4 000 čtení, průměr 6,5, senzor 95 %) s `advanced`: profil 3,9 až `target_high` (při `None` 10,0), `tir_std_pct` 75, `modd` 2,0 a zadaný slovník `rebound_rate`. Vykreslí ho [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v češtině bez AGP a snímků. Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 9, 10, 11, 12, 13).

<a id="symbol-7f58375ad44f5316"></a>
#### `_radek_ukazatele`

**ID:** `SYMBOL-7f58375ad44f5316` · **Umístění:** `207–210` · **Role:** pomocná definice

Vrátí úsek HTML od textu „Post-hypo Rebound Rate“ s koncem tučného písma po nejbližší následující řádek tabulky třídy `dr`; když text chybí, `str.index` vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 9, 10, 11, 12, 13).

## Modul 4: `test_report_rebound_hodnotitelne_2026_09_23.py`

**Zdroj:** `backend/tests/test_report_rebound_hodnotitelne_2026_09_23.py`

Serverový modul `GB-REP-REBOUND`, část „jmenovatel“ (23. 9. 2026), hlídá, že Post-hypo Rebound Rate dělí jen hodnotitelnými příhodami, tedy těmi, po kterých CGM v okně 120 min po konci příhody měřil, a že report ukazuje, kolik příhod zůstalo bez dat. Výpočet dělá [`_calc_rebound_rate`](../backend/report-tar-rebound.md#symbol-95cf2244c79b3163), sekci léčby hypa [`_build_rescue_section`](../backend/report-rescue.md#symbol-f1643edb906c6a91) a report [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Dva případy čtou jako text soubory `routers/export_report.py` a `routers/report_html.py`; ty se v tomto balíku nečetly. Docstring doporučuje běh bez DB s `--noconftest` a uvádí ukázkový příkaz s proměnnými prostředí (hodnoty připojovacích řetězců se na této stránce neopisují). Import `routers.report_html` je v bloku `try` jako v modulu 3. Případy nežádají argumentem žádnou fixture z `conftest.py`. České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou a aserce nad HTML je tak hledají; přesné podřetězce s HTML značkami a entitami jsou na stránce popsané slovy.

### Dohledatelné test cases

<a id="symbol-f3aa5309ceb3baf2"></a>
#### 1. Hypo bez CGM v okně se do jmenovatele nepočítá

**ID:** `SYMBOL-f3aa5309ceb3baf2` · **Funkce:** `73–91` · **Původní název:** `test_priboda_bez_cgm_v_okne_je_nehodnotitelna_ne_bez_reboundu`

**Příprava:** Tři hypo po 600 min; po první čtení 12,5 (rebound), po druhé 7,0 a 8,0, po třetí nic a další čtení až v 1 500. min.

**Požadovaný assert contract:** `rebound_count` 1, `total_hypos` 3, `rebound_evaluable` 2, `rebound_unevaluable` 1 a `rebound_rate_pct` 50,0, ne přibližně 33,3.

**Meze:** Jedna sada tří hypo. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-ae2da4c5651cd862"></a>
#### 2. Bez hodnotitelné příhody je procento `None`, ne 0

**ID:** `SYMBOL-ae2da4c5651cd862` · **Funkce:** `94–100` · **Původní název:** `test_zadna_hodnotitelna_je_nevime_ne_nula_procent`

**Příprava:** Dvě hypo a jediné čtení ve 2 000. min.

**Požadovaný assert contract:** `rebound_rate_pct` je `None`, hodnotitelné 0, nehodnotitelné 2 a `total_hypos` 2.

**Meze:** Jedna sada. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-6f358a90f61b715f"></a>
#### 3. Bez hypo jsou počty nulové a procento `None`

**ID:** `SYMBOL-6f358a90f61b715f` · **Funkce:** `103–107` · **Původní název:** `test_bez_hypo_je_none_a_nuly`

**Příprava:** Prázdný seznam hypo a jedno čtení.

**Požadovaný assert contract:** Výsledek má `rebound_count`, `total_hypos`, `rebound_evaluable` a `rebound_unevaluable` 0 a `rebound_rate_pct` `None`; další klíče aserce nevylučuje.

**Meze:** Jeden vstup. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-82a4ab61f7e97275"></a>
#### 4. Když má každá hypo data v okně, procento je podíl reboundů ze všech hypo

**ID:** `SYMBOL-82a4ab61f7e97275` · **Funkce:** `111–120` · **Původní název:** `test_plna_data_daji_bit_identicky_vysledek`

**Příprava:** Parametrizace (1, 0), (4, 1), (8, 5) a (10, 10); po každé hypo čtení 40 min po začátku: 12,0 u prvních `n_rebound`, jinak 7,0.

**Požadovaný assert contract:** `rebound_rate_pct` je `round(n_rebound / n_hypo * 100, 1)`, hodnotitelné `n_hypo` a nehodnotitelné 0.

**Meze:** Starý vzorec je přepočet v testu, ne volání dřívějšího kódu. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-06f735775399ca49"></a>
#### 5. Okno reboundu končí 120 min po konci příhody včetně hrany

**ID:** `SYMBOL-06f735775399ca49` · **Funkce:** `123–132` · **Původní název:** `test_okno_je_inkluzivni_od_konce_prihody_120_min`

**Příprava:** Hypo od 0. min s trváním 20 min; jedno čtení 11,0 ve 140., 141. nebo 10. minutě.

**Požadovaný assert contract:** Čtení ve 140. min dá `rebound_count` 1. Ve 141. min dá 0 a hodnotitelných 0. V 10. min, tedy před koncem příhody, je hodnotitelných 0.

**Meze:** Jedna příhoda. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-1e69eae31262bc00"></a>
#### 6. Práh 10,0 je ostrý a zdroj sekce léčby hypa jmenuje konstantu prahu

**ID:** `SYMBOL-1e69eae31262bc00` · **Funkce:** `135–146` · **Původní název:** `test_prah_je_sdilena_konstanta_a_neni_cil_pacienta`

**Příprava:** Jedna hypo a čtení 10,0 nebo 10,1 ve 30. min; zdroj [`_build_rescue_section`](../backend/report-rescue.md#symbol-f1643edb906c6a91) přes `inspect.getsource`.

**Požadovaný assert contract:** 10,0 dá `rebound_count` 0 a 10,1 dá 1; `er._REBOUND_THRESHOLD_MMOL` je 10,0. Zdroj sekce obsahuje `_REBOUND_THRESHOLD_MMOL` a za docstringem neobsahuje text `> 10.0`.

**Meze:** Že práh není cíl pacienta, říká název, ale test to přímo neověřuje. Textová kontrola zdroje nedokládá, jak sekce konstantu ve výpočtu použije. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md).

<a id="symbol-8254d4d7ada73777"></a>
#### 7. Zdroj reportu přiřazuje `rebound_rate` voláním `_calc_rebound_rate`

**ID:** `SYMBOL-8254d4d7ada73777` · **Funkce:** `149–157` · **Původní název:** `test_endpoint_vola_helper_a_nema_vlastni_smycku`

**Příprava:** Text souboru `routers/export_report.py` (nečteno).

**Požadovaný assert contract:** Regulární výraz najde přiřazení `advanced["rebound_rate"] = _calc_rebound_rate(` s prvními argumenty `hypo_ev, cgm_rows`; zdroj neobsahuje `_total_hypos_rb`.

**Meze:** Jen textová kontrola, endpoint se nespouští. Vazba: bez CALC karty.

<a id="symbol-f97e58801c41393a"></a>
#### 8. Report píše počet hodnotitelných příhod a příhod bez dat

**ID:** `SYMBOL-f97e58801c41393a` · **Funkce:** `189–194` · **Původní název:** `test_report_pise_hodnotitelne_a_kolik_bylo_bez_dat`

**Příprava:** Slovník 1 z 2 hodnotitelných, 1 nehodnotitelná, 3 hypo a 50,0 %; `_render`. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** HTML obsahuje „50% (1 z 2 hodnotitelných příhod“ a „1 bez CGM dat v okně (nehodnoceno)“ a neobsahuje „(1 z 3 příhod)“.

**Meze:** Slovník je zadaný v testu, výpočet se nevolá. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-b724febfb6163176"></a>
#### 9. Bez výpadku report o příhodách bez dat nepíše

**ID:** `SYMBOL-b724febfb6163176` · **Funkce:** `198–202` · **Původní název:** `test_report_bez_vypadku_nepise_nic_o_nehodnocenych`

**Příprava:** Slovník 2 z 8 hodnotitelných, 0 nehodnotitelných, 25,0 %. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** HTML obsahuje „25% (2 z 8 hodnotitelných příhod)“ a neobsahuje „bez CGM dat v okně“.

**Meze:** Jeden slovník. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-47cd3e406c861e17"></a>
#### 10. Při 3 hodnotitelných z 8 hypo píše report popis dat bez verdiktu

**ID:** `SYMBOL-47cd3e406c861e17` · **Funkce:** `206–214` · **Původní název:** `test_report_nizke_riziko_vyzaduje_5_hodnotitelnych_ne_5_hypo`

**Příprava:** Slovník 0 z 3 hodnotitelných, 5 nehodnotitelných, 8 hypo a 0,0 %. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** HTML neobsahuje „Nízké riziko rebound hyperglykemie“ ani „Příliš málo příhod pro závěr“ a obsahuje popis „následoval po 0 z 3 hypo epizod (0 %).“

**Meze:** Název mluví o pravidle, že nízké riziko vyžaduje 5 hodnotitelných příhod; kód požaduje, aby v HTML žádný verdikt nebyl (komentář D6-4 z 5. 10. 2026), a hranici 5 nezkouší. Platí kód. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-088308e3ea310e90"></a>
#### 11. Když jsou všechny příhody bez dat, report řekne proč a v řádku nepíše 0 %

**ID:** `SYMBOL-088308e3ea310e90` · **Funkce:** `218–226` · **Původní název:** `test_report_vsechny_nehodnotitelne_rekne_proc_a_nedava_nulu`

**Příprava:** Slovník se 4 hypo, 0 hodnotitelnými, 4 nehodnotitelnými a procentem `None`. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** HTML obsahuje „4 příhod, žádná s CGM daty v okně“ a „Nedostatek dat“. V řádku ukazatele (vyříznutém od „Post-hypo Rebound Rate“ po další řádek třídy `dr`) není `0% (`.

**Meze:** Komentář uvádí, že text „0%“ jinde v reportu je legitimní; kontroluje se jen řádek ukazatele. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-5cacadb7d750454d"></a>
#### 12. Slovník bez `rebound_evaluable` použije jmenovatel `total_hypos`

**ID:** `SYMBOL-5cacadb7d750454d` · **Funkce:** `230–238` · **Původní název:** `test_stary_snapshot_bez_evaluable_se_kresli_jako_driv`

**Příprava:** Slovník 1 z 8 hypo, 12,5 %, bez `rebound_evaluable` a `threshold_mmol`. Značka `_rh` (přeskočení bez `routers.report_html`).

**Požadovaný assert contract:** HTML obsahuje „12% (1 z 8 hodnotitelných příhod)“ nebo totéž s 13 %, neobsahuje „Nízké riziko rebound hyperglykemie“ a obsahuje „Vzestup nad 10,0 mmol/L následoval po 1 z 8 hypo epizod“ (číslice tučně).

**Meze:** Zaokrouhlení 12,5 test připouští oběma směry. Skutečný uložený snímek se nečte. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-9bbcee910c13a764"></a>
#### 13. Popisek ukazatele v šabloně vysvětluje jmenovatel a práh a nese datum změny

**ID:** `SYMBOL-9bbcee910c13a764` · **Funkce:** `241–251` · **Původní název:** `test_popisek_v_sablone_vysvetluje_jmenovatel_i_prah`

**Příprava:** Text souboru `routers/report_html.py` (nečteno), regulární výraz od „Post-hypo Rebound Rate = %“ po první otevírací závorku značky. Běží i bez `rh`.

**Požadovaný assert contract:** Popisek existuje a obsahuje „Jmenovatel = jen příhody, po kterých CGM v tom okně měřil“, „nehodnotitelná“, „mezinárodní práh“ a „23. 9. 2026“.

**Meze:** Jen textová kontrola šablony. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-rebound-hodnotitelne-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_rebound_hodnotitelne_2026_09_23.py` · **Umístění:** `1–251` · **Role:** registrační kořen

Registrační kořen modulu. Importuje `routers.export_report` jako `er` a v bloku `try` `routers.report_html` jako `rh`. Definuje `_BACKEND`, `_T0` (1. 9. 2026 12:00 UTC) a značku `_rh` (`pytest.mark.skipif` při `rh is None`). Případy jsou synchronní; pět má značku `_rh` a jeden je parametrizovaný (čtyři sady).

<a id="symbol-d46e2d439bee51b9"></a>
#### `_hypo`

**ID:** `SYMBOL-d46e2d439bee51b9` · **Umístění:** `56–58` · **Role:** pomocná definice

Vrátí slovník hypo se začátkem `_T0` plus `start_min` minut (text ISO) a trváním `duration_min` (výchozí 20). Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 1, 2, 4, 5, 6).

<a id="symbol-cb81fb52a2bc067c"></a>
#### `_rows`

**ID:** `SYMBOL-cb81fb52a2bc067c` · **Umístění:** `61–66` · **Role:** pomocná definice

Z dvojic (minuta od `_T0`, hodnota) vytvoří řádky `SimpleNamespace` s `timestamp` a `value` seřazené podle času. Podle výskytu jména ve zdroji ho používá 6 z 13 případů modulu (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-c55ea27a5a5a4b2f"></a>
#### `_render`

**ID:** `SYMBOL-c55ea27a5a5a4b2f` · **Umístění:** `164–182` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) pro 14 dní (TIR 75, TBR1 1, TAR1 24, 4 000 čtení, průměr 6,5, senzor 95 %) s `advanced`: profil 3,9–10,0, `tir_std_pct` 75, `modd` 2,0 a zadaný slovník `rebound_rate`. Vykreslí ho [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v češtině bez AGP a snímků. Komentář uvádí, že tabulku pokročilých metrik zapíná `modd`. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 8, 9, 10, 11, 12).

## Modul 5: `test_report_snapshots.py`

**Zdroj:** `backend/tests/test_report_snapshots.py`

Serverový modul M320 (úloha 5.2) hlídá logiku snímků metrik reportu bez DB: co uloží [`snapshot_metrics_payload`](../backend/report-cache-snapshot.md#symbol-1f9326623eb2e0bd), šipky vývoje [`_snap_arrow`](../backend/report-prahy.md#symbol-ee16664b156861bc) a sekci trendu mezi reporty [`_build_snapshot_trend_section`](../backend/report-prahy.md#symbol-57677b9574cef9b3). Docstring uvádí, že část s DB je v `test_report_snapshots_db.py` (modul 6). Modul přepisuje `setup_schema` prázdnou verzí, pracuje jen s atrapami `SimpleNamespace` a nic neukládá. Případy nežádají argumentem žádnou fixture z `conftest.py`.

### Dohledatelné test cases

<a id="symbol-9933e6dfbff5205a"></a>
#### 1. Snímek s úplnými vstupy má přesně 15 očekávaných klíčů

**ID:** `SYMBOL-9933e6dfbff5205a` · **Funkce:** `51–60` · **Původní název:** `test_payload_all_metrics_present`

**Příprava:** Atrapa CGM `_fake_cgm`, inzulin `_fake_insulin` (TDD 38,5) a `advanced` s ADRR 21,7 a `tdd_per_kg` 0,55 v profilu; [`snapshot_metrics_payload`](../backend/report-cache-snapshot.md#symbol-1f9326623eb2e0bd).

**Požadovaný assert contract:** Výsledek se rovná slovníku 14 metrik (procenta TIR, TITR, TBR1, TBR2, TAR1, TAR2, GMI a CV, průměr 8,12, GRI 32,4, ADRR 21,7, TDD 38,5, TDD na kg 0,55 a senzor 96,0) a `metodika` 2.

**Meze:** Rovnost celého slovníku vylučuje jiné klíče; počet čtení `total_readings` tedy ve snímku není. Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

<a id="symbol-f2eb037761cce109"></a>
#### 2. ADRR 0,0 se do snímku neuloží

**ID:** `SYMBOL-f2eb037761cce109` · **Funkce:** `63–67` · **Původní název:** `test_payload_adrr_zero_sentinel_omitted`

**Příprava:** Stejné atrapy a `advanced` s ADRR 0,0.

**Požadovaný assert contract:** Klíč `adrr` ve výsledku není.

**Meze:** Docstring vysvětluje 0,0 jako náhradu za nespočtenou hodnotu; to se zde nečetlo. Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

<a id="symbol-b20de9a2dc7eaa54"></a>
#### 3. Bez TDD, profilu a ADRR chybí volitelné klíče a CGM metriky zůstanou

**ID:** `SYMBOL-b20de9a2dc7eaa54` · **Funkce:** `70–78` · **Původní název:** `test_payload_missing_optional_metrics_omitted`

**Příprava:** TDD 0 a prázdné `advanced`.

**Požadovaný assert contract:** Klíče `tdd`, `tdd_per_kg` a `adrr` chybí; `tir_pct` je 68,2 a `sensor_active_pct` 96,0.

**Meze:** Jedna kombinace chybějících vstupů. Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

<a id="symbol-4e6a32ffe9702bfc"></a>
#### 4. `advanced` `None` výpočet snímku nezastaví

**ID:** `SYMBOL-4e6a32ffe9702bfc` · **Funkce:** `81–84` · **Původní název:** `test_payload_advanced_none_safe`

**Příprava:** `advanced` je `None`.

**Požadovaný assert contract:** `tir_pct` je 68,2 a `adrr` chybí.

**Meze:** Jen dvě pole výsledku. Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

<a id="symbol-e5dc2b67524f385f"></a>
#### 5. Bez jedné z hodnot je šipka prázdná

**ID:** `SYMBOL-e5dc2b67524f385f` · **Funkce:** `91–93` · **Původní název:** `test_arrow_no_previous_empty`

**Příprava:** [`_snap_arrow`](../backend/report-prahy.md#symbol-ee16664b156861bc) s předchozí nebo aktuální hodnotou `None`.

**Požadovaný assert contract:** Obě volání vrátí prázdný řetězec.

**Meze:** Jen hodnota `None`. Vazba: bez CALC karty.

<a id="symbol-669d569f9d28f96d"></a>
#### 6. Změna pod prahem dá vodorovnou šipku

**ID:** `SYMBOL-669d569f9d28f96d` · **Funkce:** `96–99` · **Původní název:** `test_arrow_below_threshold_right_arrow`

**Příprava:** Hodnota 70,2 proti 70,0, práh 0,5, vyšší je lepší.

**Požadovaný assert contract:** HTML obsahuje `&#8594;` a neobsahuje `&#8593;`.

**Meze:** Jedna dvojice hodnot. Vazba: bez CALC karty.

<a id="symbol-b6698c28bccb8b19"></a>
#### 7. Zlepšení dá zelenou šipku podle směru metriky

**ID:** `SYMBOL-b6698c28bccb8b19` · **Funkce:** `102–111` · **Původní název:** `test_arrow_improvement_green`

**Příprava:** TIR 72,0 proti 68,0 (vyšší je lepší) a GMI 6,8 proti 7,2 (nižší je lepší, práh 0,1).

**Požadovaný assert contract:** U TIR HTML obsahuje `&#8593;`, `#2E7D32` a `+4,0`. U GMI obsahuje `&#8595;` a `#2E7D32`.

**Meze:** Volá přímo funkci šipky; jak ji sekce trendu použije u TIR za cílem pacienta, ukazuje případ `test_section_two_snapshots_table_and_arrow`. Vazba: bez CALC karty.

<a id="symbol-675e1a760179d06c"></a>
#### 8. Zhoršení dá červenou šipku dolů

**ID:** `SYMBOL-675e1a760179d06c` · **Funkce:** `114–117` · **Původní název:** `test_arrow_worsening_red`

**Příprava:** Hodnota 60,0 proti 68,0, vyšší je lepší.

**Požadovaný assert contract:** HTML obsahuje `&#8595;` a `#C62828`.

**Meze:** Jedna dvojice hodnot. Vazba: bez CALC karty.

<a id="symbol-19cb32ece6d3c700"></a>
#### 9. Pod dvěma snímky je sekce trendu prázdná

**ID:** `SYMBOL-19cb32ece6d3c700` · **Funkce:** `124–127` · **Původní název:** `test_section_hidden_below_two_snapshots`

**Příprava:** Žádný snímek a jeden snímek s TIR 65,0.

**Požadovaný assert contract:** [`_build_snapshot_trend_section`](../backend/report-prahy.md#symbol-57677b9574cef9b3) vrátí v obou případech prázdný řetězec.

**Meze:** Jen počet snímků. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-b5f84b1e34985666"></a>
#### 10. Dva snímky bez uložených mezí: tabulka s „nelze hodnotit“ a bez zlepšení +6,5 u TIR

**ID:** `SYMBOL-b5f84b1e34985666` · **Funkce:** `130–154` · **Původní název:** `test_section_two_snapshots_table_and_arrow`

**Příprava:** Dva snímky 1. 6. a 1. 7. 2026 (14 dní) se sedmi metrikami, TIR 62,0 a 68,5, bez uložených mezí cíle a bez `tir_std_pct`.

**Požadovaný assert contract:** HTML není prázdné a obsahuje nadpis „Trend metrik mezi reporty“, data 01.06.2026 a 01.07.2026, hodnoty 62,0 a 68,5 s čárkou a „nelze hodnotit“. Neobsahuje `+6,5` ani červeně tučné 62,0. Počet `<tr><td>` je 2 a obsahuje „(období 14 dní, posledních 2 snapshotu)“.

**Meze:** Název slibuje šipku; komentář (B31.3 z 2. 10. 2026) uvádí, že u TIR za cílem pacienta se místo šipky ukáže pomlčka, a aserce požaduje, aby zlepšení `+6,5` v HTML nebylo. Platí kód. Pomlčku místo šipky test neověřuje. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-a28e5560dc113e50"></a>
#### 11. Chybějící metrika snímku se ukáže jako pomlčka

**ID:** `SYMBOL-a28e5560dc113e50` · **Funkce:** `157–164` · **Původní název:** `test_section_missing_metric_dash`

**Příprava:** Dva snímky jen s TIR 62,0 a 68,5.

**Požadovaný assert contract:** HTML obsahuje „—“ a „68,5“.

**Meze:** Které buňky pomlčku mají, test neurčuje; pomlčka může pocházet i z jiného místa sekce. Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-snapshots"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_snapshots.py` · **Umístění:** `1–164` · **Role:** registrační kořen

Registrační kořen modulu. Importuje `snapshot_metrics_payload` z `routers.export_report` a `_build_snapshot_trend_section` a `_snap_arrow` z `routers.report_html`, přepisuje fixture `setup_schema` a definuje atrapy `_fake_cgm`, `_fake_insulin` a `_snap`. Případy jsou synchronní a nemají značky.

<a id="symbol-d2fbbc0ad2e0827b"></a>
#### `setup_schema`

**ID:** `SYMBOL-d2fbbc0ad2e0827b` · **Umístění:** `23–25` · **Role:** pomocná definice

Fixture s rozsahem `session`: prázdné přepsání stejnojmenné fixture z `conftest.py` (nečteno); podle docstringu modul nepotřebuje DB. Žádný případ ji nežádá argumentem.

<a id="symbol-48452c1b1ddb58ef"></a>
#### `_fake_cgm`

**ID:** `SYMBOL-48452c1b1ddb58ef` · **Umístění:** `29–36` · **Role:** pomocná definice

Vrátí `SimpleNamespace` s 12 poli CGM (TIR 68,2, TITR 41,0, TBR1 2,1, TBR2 0,4, TAR1 24,3, TAR2 5,0, GMI 6,9, CV 34,5, průměr 8,12, GRI 32,4, senzor 96,0 %, 4 000 čtení); pojmenované argumenty hodnoty přepíší. Podle výskytu jména ve zdroji ho používá 4 z 11 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-8b4242e77fb5f97d"></a>
#### `_fake_insulin`

**ID:** `SYMBOL-8b4242e77fb5f97d` · **Umístění:** `39–40` · **Role:** pomocná definice

Vrátí `SimpleNamespace` s `avg_tdd` (výchozí 38,5). Podle výskytu jména ve zdroji ho používá 4 z 11 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-0045fe4efeb681d0"></a>
#### `_snap`

**ID:** `SYMBOL-0045fe4efeb681d0` · **Umístění:** `43–44` · **Role:** pomocná definice

Vrátí atrapu snímku s `generated_at`, `metrics` a `period_days` (výchozí 14). Podle výskytu jména ve zdroji ho používá 3 z 11 případů modulu (č. 9, 10, 11).

## Modul 6: `test_report_snapshots_db.py`

**Zdroj:** `backend/tests/test_report_snapshots_db.py`

Serverový modul M320 (úloha 5.2), část závislá na PostgreSQL: zápis snímku [`_save_report_snapshot`](../backend/report-cache-snapshot.md#symbol-b7162c6c135968c4) (jeden řádek na uživatele, den a délku období) a endpoint `GET /api/v1/statistics/metric-trend` ([`get_metric_trend`](../backend/statistiky-signaly-trendy.md#symbol-7bd9b01fd53f0ce9)). Celý modul má `pytestmark = pytest.mark.db`. Docstring popisuje spuštění proti testovací DB v Dockeru (hodnoty připojovacích řetězců se na této stránce neopisují). Případy jsou asynchronní bez dekorátoru `asyncio`. Případy s argumenty `db`, `client`, `test_user` a `auth_headers` závisí na fixture z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Komentář v prvním případu uvádí, že sloupec `metrics` je od D-02 uložený šifrovaně; test ho čte přes [`decrypt_json`](../backend/bezpecnost-zaklad.md#symbol-d3f897b287c6d45a), ale šifrování uložené hodnoty neověřuje. Endpoint se volá s hlavičkami `auth_headers`; snímky jiného uživatele v DB test nezakládá, takže oddělení dat mezi účty neověřuje.

### Dohledatelné test cases

<a id="symbol-929e282223ab2f22"></a>
#### 1. Dva zápisy téhož dne a období dají jeden řádek s metrikami druhého zápisu

**ID:** `SYMBOL-929e282223ab2f22` · **Funkce:** `55–70` · **Původní název:** `test_upsert_same_day_same_period_no_duplicate`

**Příprava:** Dva zápisy [`_save_report_snapshot`](../backend/report-cache-snapshot.md#symbol-b7162c6c135968c4) pro testovacího uživatele a 14 dní: TIR 62,0 s ADRR 21,7, pak TIR 68,5 s ADRR 19,2. Řádky čte `_rows_for`.

**Požadovaný assert contract:** Uživatel má jeden řádek s `period_days` 14; metriky přečtené přes [`decrypt_json`](../backend/bezpecnost-zaklad.md#symbol-d3f897b287c6d45a) mají `tir_pct` 68,5 a `adrr` 19,2.

**Meze:** Komentář uvádí šifrování sloupce `metrics`; test neověřuje, že uložená hodnota je šifrovaná, jen že ji `decrypt_json` přečte. Fixture `db` a `test_user` z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

<a id="symbol-aa532e1a9fa41d38"></a>
#### 2. Týž den s obdobím 14 a 30 dní dá dva řádky

**ID:** `SYMBOL-aa532e1a9fa41d38` · **Funkce:** `73–79` · **Původní název:** `test_upsert_different_period_days_separate_rows`

**Příprava:** Dva zápisy téhož dne pro 14 a 30 dní.

**Požadovaný assert contract:** Uživatel má dva řádky s `period_days` 14 a 30.

**Meze:** Fixture `db` a `test_user` z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

<a id="symbol-32a17677d29b02b3"></a>
#### 3. Bez čtení CGM se snímek neuloží

**ID:** `SYMBOL-32a17677d29b02b3` · **Funkce:** `82–87` · **Původní název:** `test_no_snapshot_without_cgm_data`

**Příprava:** Zápis s `total_readings` 0.

**Požadovaný assert contract:** Uživatel nemá žádný řádek.

**Meze:** Docstring uvádí hranici „méně než 2“; test zkouší jen 0. Fixture `db` a `test_user` z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md).

<a id="symbol-d9b82dbcfc785d1e"></a>
#### 4. Endpoint trendu metriky vrátí body zvoleného období vzestupně podle data

**ID:** `SYMBOL-d9b82dbcfc785d1e` · **Funkce:** `94–122` · **Původní název:** `test_metric_trend_endpoint`

**Příprava:** Tři snímky uživatele vložené přes ORM: před 40 dny (14 dní, TIR 62,0 a GMI 7,2), před 10 dny (14 dní, jen TIR 68,5) a před 10 dny (30 dní, TIR 55,0). Dotazy `metric=tir&months=12&period_days=14` a `metric=gmi&period_days=14` s `auth_headers`.

**Požadovaný assert contract:** Kód 200; `metric` je `tir_pct`, `period_days` 14, hodnoty bodů 62,0 a 68,5 a datum prvního bodu je datum staršího snímku. Pro GMI kód 200 a jediný bod 7,2.

**Meze:** Zda model při zápisu přes ORM slovník `metrics` šifruje, se zde nečetlo. Snímky jiného uživatele test nezakládá, takže filtr podle účtu neověřuje. Fixture `db`, `client`, `test_user` a `auth_headers` z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-SNIMKY](../../technika/report-snimky.md).

<a id="symbol-0c0a049fe588a6aa"></a>
#### 5. Neznámá metrika vrátí 400

**ID:** `SYMBOL-0c0a049fe588a6aa` · **Funkce:** `125–128` · **Původní název:** `test_metric_trend_unknown_metric_400`

**Příprava:** Dotaz `metric=nesmysl` s `auth_headers`.

**Požadovaný assert contract:** Kód odpovědi je 400.

**Meze:** Fixture `client` a `auth_headers` z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-snapshots-db"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_snapshots_db.py` · **Umístění:** `1–128` · **Role:** registrační kořen

Registrační kořen modulu. Importuje model `ReportSnapshot`, `_save_report_snapshot` z `routers.export_report` a `decrypt_json` z `utils.field_crypto`, nastavuje `pytestmark = pytest.mark.db` a definuje atrapy `_fake_cgm`, `_fake_insulin` a asynchronní `_rows_for`. Pět případů je asynchronních bez dekorátoru `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Vlastní značky ani parametrizaci případy nemají.

<a id="symbol-e516d06b25f6ddfa"></a>
#### `_fake_cgm`

**ID:** `SYMBOL-e516d06b25f6ddfa` · **Umístění:** `31–37` · **Role:** pomocná definice

Vrátí `SimpleNamespace` s 12 poli CGM; TIR (výchozí 68,2) a `total_readings` (výchozí 4 000) jsou argumenty, ostatní hodnoty jsou pevné. Podle výskytu jména ve zdroji ho používá 3 z 5 případů modulu (č. 1, 2, 3).

<a id="symbol-4ac24684e4368973"></a>
#### `_fake_insulin`

**ID:** `SYMBOL-4ac24684e4368973` · **Umístění:** `40–41` · **Role:** pomocná definice

Vrátí `SimpleNamespace` s `avg_tdd` (výchozí 38,5). Podle výskytu jména ve zdroji ho používá 3 z 5 případů modulu (č. 1, 2, 3).

<a id="symbol-6e55e157e0710b9c"></a>
#### `_rows_for`

**ID:** `SYMBOL-6e55e157e0710b9c` · **Umístění:** `44–48` · **Role:** pomocná definice

Asynchronně vybere snímky `ReportSnapshot` zadaného uživatele seřazené podle `generated_at` a `period_days` a vrátí je jako seznam. Podle výskytu jména ve zdroji ho používá 3 z 5 případů modulu (č. 1, 2, 3).

## Modul 7: `test_report_texty_2026_09_2x.py`

**Zdroj:** `backend/tests/test_report_texty_2026_09_2x.py`

Serverový modul vlny V3-B (audit 23. 9. 2026) hlídá texty a vykreslení reportu pro lékaře: popis dat místo terapeutických rad (R14, R16, R19, R20), texty z appky v HTML (R15, V2b-11), inzulinový asistent (R17, R18, V2a-3), odstranění burnoutu a „optima“ (R05, R07, R21), cíl TIR a srovnání období (R09, R10, R22), BVI a srovnání jídel (R11, R12, C13), korelace (R13), Wellness a denní kartu (R03), hypo do konce dat (C11), ISF z odhadu (V2c-7) a AGP z období reportu (R08). Většina případů vykresluje report přes `_render` a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0); dále se volají [`build_tir_scale_note`](../backend/report-prahy.md#symbol-d7d66fe786673994), [`is_standard_tir_range`](../backend/report-prahy.md#symbol-43890c1ef1ad88db), [`correlation_strength_label`](../backend/report-souvislosti.md#symbol-b6a39828f334c262), [`correlation_direction_label`](../backend/report-souvislosti.md#symbol-bba2fbe75de23b01), [`hypo_duration_label`](../backend/report-popisky.md#symbol-efc72c1feee9698e), [`_build_report_artifact`](../backend/report-priprava.md#symbol-300367151a4297ba) a [`odhad_isf`](../backend/isf.md#symbol-8451f94727b6eb87). Docstring uvádí, že každý test byl puštěn proti kódu před opravou (záznam `V3-B.md`, nečteno); je to tvrzení autora testu, ne doklad této reference. Případy s argumenty `db` a `test_user` závisí na fixture z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou a aserce nad HTML je tak hledají; přesné podřetězce s HTML značkami a entitami jsou na stránce popsané slovy. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-53267470b3ce6e2e"></a>
#### 1. Epizody nad cílem s menší dávkou: bez rady „navýšení ICR“

**ID:** `SYMBOL-53267470b3ce6e2e` · **Funkce:** `84–93` · **Původní název:** `test_r16_podprumerna_davka_bez_smeru_zmeny_icr`

**Příprava:** Čtyři epizody `_tar_ep` s příčinou „Mensi davka nez obvykle“.

**Požadovaný assert contract:** HTML neobsahuje „navyseni ICR“ a obsahuje „poměr sacharidy/inzulin (g/U)“.

**Meze:** Název a docstring mluví o „podprůměrné dávce“; komentář (B20.5 z 3. 10. 2026) uvádí, že tato kategorie už nevzniká, a test proto používá novou příčinu. Ověřuje se nepřítomnost jedné rady. Vazba: bez CALC karty.

<a id="symbol-907c233b50ec23f5"></a>
#### 2. Epizody po hypu: bez rady „neopakovat“, s kontrolou za 15 min

**ID:** `SYMBOL-907c233b50ec23f5` · **Funkce:** `96–105` · **Původní název:** `test_r19_rebound_bez_neopakovat`

**Příprava:** Čtyři epizody `_tar_ep` s příčinou „Po hypu“ (komentář B20.5).

**Požadovaný assert contract:** HTML neobsahuje „neopakovat“ a obsahuje „kontrola za 15 min“ a „opakovat při trvající nízké hodnotě“.

**Meze:** Jedna příčina, čtyři epizody. Vazba: bez CALC karty.

<a id="symbol-02e03b8a32b01ce2"></a>
#### 3. Ranní blok pod cílem bez procentní rady o bolusu

**ID:** `SYMBOL-02e03b8a32b01ce2` · **Funkce:** `108–121` · **Původní název:** `test_r14_ranni_tbr_bez_procentni_rady_o_bolusu`

**Příprava:** Profil s oknem jídla 12–20 h a blok rizika „Ráno“ 06–12 s TBR 12,5 %, 600 čteními, rizikem `high` a 4 hypo.

**Požadovaný assert contract:** HTML neobsahuje „snížení rannich bolusu“, „10–20 %“ ani „Probrat s lékařem ranní dávkování“ a obsahuje „Tuto část dne probrat s lékařem.“

**Meze:** Komentář u aserce je ve zdroji zapsaný escapovanými sekvencemi; jde jen o komentář. Jeden blok. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-8d211a2f31b2f19d"></a>
#### 4. Medián nalačno 3,2: bez slova „adekvátní“

**ID:** `SYMBOL-8d211a2f31b2f19d` · **Funkce:** `134–137` · **Původní název:** `test_r20_nocni_3_2_zadny_bazal_adekvatni`

**Příprava:** `_r20_adv(3.2, 12.0)`: medián nalačno 3,2 a noční TBR 12 %.

**Požadovaný assert contract:** HTML neobsahuje „adekvatni“.

**Meze:** Docstring zmiňuje i souhrn pro lékaře; test hledá v celém HTML. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-aad384ceb4d9c107"></a>
#### 5. Nalačno 5,5 s nočním TBR 8 %: bez „adekvátní“, s noční hypo

**ID:** `SYMBOL-aad384ceb4d9c107` · **Funkce:** `140–144` · **Původní název:** `test_r20_fasting_v_norme_ale_nocni_hypo_zadny_bazal_adekvatni`

**Příprava:** `_r20_adv(5.5, 8.0)`.

**Požadovaný assert contract:** HTML neobsahuje „adekvatni“ a obsahuje „noční hypoglykemie probrat s lékařem“.

**Meze:** Jedna kombinace. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-ab3cbc72950d9bcc"></a>
#### 6. Nalačno 5,5 s nočním TBR 1 %: popis dat bez hodnocení

**ID:** `SYMBOL-ab3cbc72950d9bcc` · **Funkce:** `147–156` · **Původní název:** `test_r20_fasting_v_norme_a_noc_bez_hypo_neutralni_popis`

**Příprava:** `_r20_adv(5.5, 1.0)`.

**Požadovaný assert contract:** HTML neobsahuje „adekvatni“, „dávkování bazálu probrat s lékařem“ ani fajfku s „Ranní glykemie nalačno“ a obsahuje „Noční TBR 1,0 %. Popis dat — probrat s lékařem.“ (pomlčka jako entita).

**Meze:** Jedna kombinace. Vazba: [CALC-REPORT-FASTING-GLUCOSE](../../technika/report-nalacno.md).

<a id="symbol-15501f63cafc4a1e"></a>
#### 7. Dva podvržené názvy pera se v HTML neobjeví syrové ani escapované

**ID:** `SYMBOL-15501f63cafc4a1e` · **Funkce:** `163–176` · **Původní název:** `test_r15_nazev_pera_je_escapovan`

**Příprava:** Profil s `pen_subtypes`: název se značkou obrázku s atributem `onerror` (typ Fiasp) a název se značkou skriptu (typ NovoRapid); 24 hodinových průměrů IOB.

**Požadovaný assert contract:** HTML neobsahuje oba názvy v syrové podobě, značku skriptu z druhého názvu ani escapované podoby obou názvů. Obsahuje „Fiasp: DIA=“ a „NovoRapid: DIA=“.

**Meze:** Název případu a docstring modulu (ř. 12) mluví o escapování názvu pera; kód požaduje, aby název v HTML nebyl ani escapovaný (komentář R-1.6 z 6. 10. 2026). Platí kód. Ověřují se jen tyto dva řetězce; netvrdí se, že report netiskne žádný jiný údaj z appky. Vazba: bez CALC karty.

<a id="symbol-5f33fab94df0e034"></a>
#### 8. Název jídla se značkou konce skriptu je v HTML jen v escapované podobě

**ID:** `SYMBOL-5f33fab94df0e034` · **Funkce:** `179–185` · **Původní název:** `test_v2b11_nazev_jidla_neukonci_script`

**Příprava:** Tři jídla v `meal_auc_ranking` se stejným podvrženým názvem, který začíná koncem značky skriptu a pokračuje značkou obrázku.

**Požadovaný assert contract:** HTML neobsahuje syrový název a obsahuje podobu se sekvencí `\u003c` místo otevírací závorky (`\u003c/script>\u003cimg`).

**Meze:** Jedna podvržená hodnota. Že jde o JSON uvnitř značky skriptu, říká jen nadpis sekce v komentáři. Vazba: bez CALC karty.

<a id="symbol-13b78c619e15fe6c"></a>
#### 9. Úspěšnost asistenta `None`: report se vykreslí se „zatím nevyhodnoceno“

**ID:** `SYMBOL-13b78c619e15fe6c` · **Funkce:** `192–200` · **Původní název:** `test_r17_nevyhodnoceno_report_se_vykresli_sede`

**Příprava:** Asistent s 1 návrhem, 0 potvrzenými, `success_rate_pct` a `meal_success_rate_pct` `None` a 2 jídly bez možnosti hodnocení.

**Požadovaný assert contract:** HTML obsahuje „zatím nevyhodnoceno“ a „Úspěšnost vyhodnocených jídel v období“.

**Meze:** Název slibuje šedé vykreslení; barvu test neověřuje. Dřívější `TypeError` popisuje jen docstring. Vazba: bez CALC karty.

<a id="symbol-ab573743e521ae54"></a>
#### 10. Úspěšnost jídel 67 % je nadepsaná bez vazby na návrhy asistenta

**ID:** `SYMBOL-ab573743e521ae54` · **Funkce:** `203–214` · **Původní název:** `test_r18_nazev_bez_vazby_na_asistenta`

**Příprava:** Asistent s 5 návrhy, 4 potvrzenými, úspěšností jídel 66,7 % (2 ze 3).

**Požadovaný assert contract:** HTML neobsahuje „navržené asistentem“ a obsahuje „Úspěšnost vyhodnocených jídel v období“, „67%“ a větu, že číslo není vázáno na návrhy asistenta (zapsanou HTML entitami).

**Meze:** Jedna sada čísel. Vazba: bez CALC karty.

<a id="symbol-2dc7e757f3d029d3"></a>
#### 11. Přijatá a podaná dávka a počet návrhů bez známého podání

**ID:** `SYMBOL-2dc7e757f3d029d3` · **Funkce:** `217–228` · **Původní název:** `test_v2a3_prijato_vs_podano_a_nevime`

**Příprava:** Asistent se 3 potvrzenými návrhy, 1 pozorovaným podáním, 2 bez pozorování, 1 rozdílem, průměrným rozdílem 2,0 U a jednou položkou s textem o přijetí 6 U a podání 8 U.

**Požadovaný assert contract:** HTML obsahuje text položky, „+2,0 U“ a větu, že u 2 přijatých návrhů nevíme, co bylo skutečně podáno.

**Meze:** Text položky je zadaný v datech testu; report ho jen přepisuje. Vazba: bez CALC karty.

<a id="symbol-76609b78920f0ec7"></a>
#### 12. Statistiky zapojení bez burnoutu a bez NFC skenů

**ID:** `SYMBOL-76609b78920f0ec7` · **Funkce:** `235–245` · **Původní název:** `test_r07_bez_burnoutu_a_bez_prazdneho_cerveneho_boxu`

**Příprava:** `engagement_stats` s průměrem 4,2 dávky z pera za den, 12 dny s dávkou a 2 bez ní, NFC 4,2 za den, `burnout_risk` `None` a dalšími poli.

**Požadovaný assert contract:** HTML převedené na malá písmena neobsahuje „burnout“, HTML neobsahuje „NFC scany/den“ a obsahuje „dny se zaznamenanou dávkou z pera“ a „Dny se zaznamenanou dávkou z pera: 12 z 14“ (číslo tučně).

**Meze:** Název zmiňuje prázdný červený box; ten test přímo neověřuje. Vazba: [CALC-REPORT-ENGAGEMENT-COUNTS](../../technika/report-zaznamy-a-porovnani-inzulinu.md).

<a id="symbol-93fb179ed5f85eb1"></a>
#### 13. Účinnost léčby hypa bez „nejlepšího zotavení“ a „optimální dávky“

**ID:** `SYMBOL-93fb179ed5f85eb1` · **Funkce:** `248–262` · **Původní název:** `test_r05_bez_nejlepsiho_zotaveni_a_optimalni_davky`

**Příprava:** Jedna uzavřená hypo `_hypo_ev`, tři body léčby (1, 2 a 3 kostky; zotavení 20, 25 a 25 min), optimum `None`, 2 léčby vyřazené po zotavení a průměry skupin.

**Požadovaný assert contract:** HTML neobsahuje „Nejlepší zotavení“ ani „Optimální dávka“ a obsahuje „2 léčb podaných až po zotavení“ a průměry skupin „1 ks: 20 min“ a „2-3 ks: 25 min“ oddělené svislou čarou.

**Meze:** Jedna sada dat. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md).

<a id="symbol-723280157206fac4"></a>
#### 14. Léčba 5 z 5 hypo bez srovnávací skupiny

**ID:** `SYMBOL-723280157206fac4` · **Funkce:** `265–274` · **Původní název:** `test_r21_leceno_5_z_5_bez_srovnavaci_skupiny`

**Příprava:** 5 hypo, 5 léčeb spárovaných s hypo, průměr zotavení s léčbou 18 min, bez léčby `None`.

**Požadovaný assert contract:** HTML neobsahuje „Léčba hypo: 0/5“ a obsahuje „Léčba hypo: 5/5 příhod zaznamenáno“ a „chybí srovnávací skupina“.

**Meze:** Jedna sada dat. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md).

<a id="symbol-bb3d969aaa3c20ac"></a>
#### 15. Věk 70 a TIR 60 %: řádek TIR zvýrazněný s cílem 70 %

**ID:** `SYMBOL-bb3d969aaa3c20ac` · **Funkce:** `281–294` · **Původní název:** `test_r10_senior_tir_60_zvyraznen_bez_upraveno_pro_vek`

**Příprava:** TIR 60 %, profil 3,9–10,0, věk 70, `tir_goal` 50, cíl TBR pod 1 % a skupina `senior`.

**Požadovaný assert contract:** Řádek TIR (3,9–10,0) má třídu `tgtmiss`, ne `hl`, a cíl v buňce je `>= 70%`. HTML neobsahuje „upraveny pro věk“ (s entitou), cíl TIR 50 % v zápisech `TIR &ge;50%` a `≥50%` a obsahuje `TBR &lt;1%`.

**Meze:** Jedno nastavení věku a dat. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-4a6afe9348f6ffef"></a>
#### 16. Cíl 3,9–13,0 se nepovažuje za standardní

**ID:** `SYMBOL-4a6afe9348f6ffef` · **Funkce:** `297–304` · **Původní název:** `test_r22_cil_3_9_az_13_neni_standardni`

**Příprava:** [`build_tir_scale_note`](../backend/report-prahy.md#symbol-d7d66fe786673994) s TIR 100, mezemi 3,9–13,0, mezinárodním TIR 50 a 4 čteními; render s týmž cílem a TIR 100 %.

**Požadovaný assert contract:** Poznámka neobsahuje „obě čísla jsou proto stejná“. HTML neobsahuje „3,9–13,0 · Cíl: ≥ 70%“ a obsahuje „3,9–13,0 · vlastní cíl“.

**Meze:** Jeden nestandardní cíl. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-9a63e5d7c7f5807d"></a>
#### 17. Standardní cíl 3,9–10,0 má poznámku o shodných číslech

**ID:** `SYMBOL-9a63e5d7c7f5807d` · **Funkce:** `307–313` · **Původní název:** `test_r22_standardni_cil_beze_zmeny`

**Příprava:** [`build_tir_scale_note`](../backend/report-prahy.md#symbol-d7d66fe786673994) s TIR 80 a 80 pro 3,9–10,0 a [`is_standard_tir_range`](../backend/report-prahy.md#symbol-43890c1ef1ad88db) pro tři rozmezí.

**Požadovaný assert contract:** Poznámka obsahuje „obě čísla jsou proto stejná“; `is_standard_tir_range` vrátí `True` pro 3,9–10,0 a `False` pro 3,9–13,0 a 3,5–10,0.

**Meze:** Tři rozmezí. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-8b810fc4c49f5ead"></a>
#### 18. Předchozí období bez měřítka se od jiného cíle neodečítá

**ID:** `SYMBOL-8b810fc4c49f5ead` · **Funkce:** `316–325` · **Původní název:** `test_r09_stara_data_bez_meritka_se_neodecitaji`

**Příprava:** TIR 60 %, TBR1 4 %, cíl 3,8–7,8; `prev_period_diff` bez `tir_scale` s TIR 80 %, TBR1 1 %, GMI 6,5 a dalšími poli.

**Požadovaný assert contract:** HTML obsahuje „jiné měřítko, nelze srovnat“ a neobsahuje šipku `&#11015; -20.0%`.

**Meze:** Jedna kombinace měřítek. Vazba: [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md).

<a id="symbol-2b372f967596405f"></a>
#### 19. Souměřitelné předchozí období: „beze změny“ s měřítkem u TIR

**ID:** `SYMBOL-2b372f967596405f` · **Funkce:** `328–338` · **Původní název:** `test_r09_souměritelna_data_beze_zmeny_s_meritkem`

**Příprava:** Stejné hodnoty v obou obdobích, cíl 3,8–7,8, `tir_scale` 3,8–7,8 typu `personal` a `tbr1_definition` `lt_3_9_cumulative`.

**Požadovaný assert contract:** HTML obsahuje řádek TIR (3,8–7,8) se šedou šipkou a „beze změny“ (přesný podřetězec s entitami) a neobsahuje „jiné měřítko“.

**Meze:** Jedna kombinace. Vazba: [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md).

<a id="symbol-0adddb973d0e50b5"></a>
#### 20. BVI bez hodnotících vět a bez hypotézy o velikosti porce

**ID:** `SYMBOL-0adddb973d0e50b5` · **Funkce:** `345–355` · **Původní název:** `test_r11_bvi_bez_improvizovane_a_kalibrace_icr`

**Příprava:** Tři jídla „Kase“ s AUC 100, vrcholem 8,0 a bolusem i porcí 1, 2 a 4.

**Požadovaný assert contract:** HTML neobsahuje „improvizovane“, „kalibraci ICR“, „konzistentní bolus strategii“ ani „může být dán velikostí porce“ a obsahuje „nezohledňuje velikost porce, sacharidy, aktivní inzulin“.

**Meze:** Jedna sada jídel. Vazba: [CALC-REPORT-BVI](../../technika/report-souhrnne-panely.md).

<a id="symbol-1058d605230f23fe"></a>
#### 21. Srovnání jídel uvádí práh pokrytí 70 %

**ID:** `SYMBOL-1058d605230f23fe` · **Funkce:** `358–362` · **Původní název:** `test_c13_srovnani_jidel_rika_prah_pokryti`

**Příprava:** Jedno jídlo „Kase“ v `meal_auc_ranking`.

**Požadovaný assert contract:** HTML obsahuje větu, že senzor pokryl aspoň 70 % času (s entitami `&#8805;` a `&#160;`).

**Meze:** Docstring uvádí, že filtrování dělá vlna V3-A; test ověřuje jen text. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md).

<a id="symbol-ae1d5d1c30f9904e"></a>
#### 22. Žebříček jídel bez slova „kompenzovatelné“

**ID:** `SYMBOL-ae1d5d1c30f9904e` · **Funkce:** `365–370` · **Původní název:** `test_r12_zadne_kompenzovatelne`

**Příprava:** Tři jídla A (AUC 900, 1 U na porci) a tři jídla B (AUC 10, 5 U na porci).

**Požadovaný assert contract:** HTML neobsahuje „kompenzovateln“ a obsahuje „Nejméně inzulinu na porci“.

**Meze:** Jedna sada jídel. Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md).

<a id="symbol-5c9be4adbb44a05c"></a>
#### 23. Korelace Oura r 0,4 ze 7 nocí je „zatím nejistá“

**ID:** `SYMBOL-5c9be4adbb44a05c` · **Funkce:** `373–380` · **Původní název:** `test_r13_oura_korelace_bez_statisticky_vyznamna`

**Příprava:** Oura dostupná, 10 dní, korelace spánku r 0,4 z 7 nocí.

**Požadovaný assert contract:** HTML neobsahuje „Statisticky vyznamna“ a obsahuje „(kladná, zatím nejisté“.

**Meze:** Komentář (B25.2) vysvětluje sílu podle 95% intervalu; výpočet intervalu test neověřuje. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-f7a05e56f7954135"></a>
#### 24. Záporná korelace okna jídla nepíše „vyšší noční glykémii“

**ID:** `SYMBOL-f7a05e56f7954135` · **Funkce:** `383–399` · **Zmrazený rozsah (historie):** `383–390` · **Původní název:** `test_r13_zaporne_r_nepise_vyssi_nocni_glykemii`

**Příprava:** Okno jídla s r −0,4 ze 7 dní a podruhé r −0,8 ze 30 dní.

**Požadovaný assert contract:** Při r −0,4 HTML neobsahuje „vyšší noční glykemii“, „Statisticky vyznamna korelace“ ani „Záporná souvislost“ a obsahuje „Zatím nejisté — 95% interval prochází nulou“ (pomlčka jako entita). Při r −0,8 neobsahuje „vyšší noční glykemii“ a obsahuje „Záporná souvislost (střední)“.

**Meze:** Dvě hodnoty r; interval uvádí jen komentář. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-9c2e07de16a1b023"></a>
#### 25. Slovní síla a směr korelace

**ID:** `SYMBOL-9c2e07de16a1b023` · **Funkce:** `402–409` · **Zmrazený rozsah (historie):** `393–400` · **Původní název:** `test_r13_popis_sily`

**Příprava:** Přímá volání [`correlation_strength_label`](../backend/report-souvislosti.md#symbol-b6a39828f334c262) a [`correlation_direction_label`](../backend/report-souvislosti.md#symbol-bba2fbe75de23b01).

**Požadovaný assert contract:** Síla je „velmi slabá“ pro 0,05 a −0,3, „slabá“ pro 0,4, „střední“ pro −0,6 a „silná“ pro 0,8; směr pro −0,4 je „záporná“.

**Meze:** Komentář odkazuje na pásma `CLINICAL-CALCULATIONS §17.1`; ta se nečetla. Hranice pásem se nezkouší. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-04855346609262e6"></a>
#### 26. Wellness „nevyhodnoceno“ s důvodem pokrytí

**ID:** `SYMBOL-04855346609262e6` · **Funkce:** `416–425` · **Zmrazený rozsah (historie):** `407–416` · **Původní název:** `test_r03_wellness_nevyhodnoceno_se_ukaze_sede_s_duvodem`

**Příprava:** 7 dní; Wellness skóre 0, `unavailable` `True` s důvodem `low_coverage`, pokrytí 40 % (minimum 70 %) a změřené 3 ze 7 dnů (minimum 5).

**Požadovaný assert contract:** HTML obsahuje „GlucoBite Wellness Score: nevyhodnoceno“, „senzor pokryl 40 % období“, „změřeno 3 z 7 dnů (potřeba ≥ 5)“ (s entitou) a „Wellness: nevyhodnoceno“.

**Meze:** Název slibuje šedé vykreslení; barvu test neověřuje. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-f44ed4a4d6e5d7cd"></a>
#### 27. Denní karta bez dat píše „neúplná data“

**ID:** `SYMBOL-f44ed4a4d6e5d7cd` · **Funkce:** `428–430` · **Zmrazený rozsah (historie):** `419–421` · **Původní název:** `test_r03_denni_karta_neuplna_data_misto_bez_hypo`

**Příprava:** Prázdné `advanced` (jen výchozí profil a `tir_std_pct`).

**Požadovaný assert contract:** HTML obsahuje „neúplná data — hypo nelze vyloučit“ (pomlčka jako entita).

**Meze:** Název mluví o náhradě textu „bez hypo“; jeho nepřítomnost test neověřuje. Vazba: bez CALC karty.

<a id="symbol-9c2264db50e55f8a"></a>
#### 28. Hypo trvající do konce dat má trvání jako dolní mez

**ID:** `SYMBOL-9c2264db50e55f8a` · **Funkce:** `437–440` · **Zmrazený rozsah (historie):** `428–431` · **Původní název:** `test_c11_hypo_do_konce_dat_ma_dolni_mez`

**Příprava:** Jedna hypo `_hypo_ev` s trváním 20 min a `ongoing_at_data_end` `True`.

**Požadovaný assert contract:** HTML obsahuje „≥ 20 min (konec mimo data)“ zapsané entitami.

**Meze:** Jedna příhoda. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-18806efde406203c"></a>
#### 29. Uzavřená epizoda má trvání beze změny

**ID:** `SYMBOL-18806efde406203c` · **Funkce:** `443–445` · **Zmrazený rozsah (historie):** `434–436` · **Původní název:** `test_c11_uzavrena_epizoda_beze_zmeny`

**Příprava:** [`hypo_duration_label`](../backend/report-popisky.md#symbol-efc72c1feee9698e) pro hypo s trváním 25 min.

**Požadovaný assert contract:** Vrátí „25m“ pro `ongoing_at_data_end` `False` i bez tohoto klíče.

**Meze:** Jen popisek trvání. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-98268e519f678767"></a>
#### 30. Sekce ISF ukazuje odhad pro návrh dávky, ne starý snímek

**ID:** `SYMBOL-98268e519f678767` · **Funkce:** `465–482` · **Zmrazený rozsah (historie):** `456–473` · **Původní název:** `test_v2c7_isf_sekce_z_odhadu_ne_ze_snimku`

**Příprava:** `isf_odhad` z `_isf_odhad_dict` (večer 1,7 z 22 korekcí, ráno 1,2 ze 3, den 1,6 z 25) a starý snímek `isf_estimates` s večerním ISF 3,0 ze 40 vzorků.

**Požadovaný assert contract:** HTML obsahuje větu o stejných datech a pravidlech, ze kterých počítá návrh dávky, řádek „Večer (18-24h)“ s 1,70, buňku 22, „ne — málo korekcí (3 z 5)“ a tučné „Celý den“. Neobsahuje „Historie: starší denní snímky ISF“, „3.00“ ani „3,00“.

**Meze:** Komentář (B24.3) uvádí, že report snímky ISF nečte vůbec; test ověřuje jen nepřítomnost hodnoty 3,00. Vazba: [CALC-REPORT-ISF-BRIDGES](../../technika/report-isf-auc.md).

<a id="symbol-8724e7f6d9c55431"></a>
#### 31. Builder artefaktu předá rendereru odhad ISF shodný s `odhad_isf`

**ID:** `SYMBOL-8724e7f6d9c55431` · **Funkce:** `485–522` · **Zmrazený rozsah (historie):** `476–513` · **Původní název:** `test_v2c7_artefakt_nese_odhad_isf`

**Příprava:** V DB pět dávek NovoRapid 2 U zhruba před 5 dny a pět korekcí ISF bloku večer s hodnotami 1,0 až 3,0. Renderer je nahrazený `_fake_build_html`, který data a AGP zachytí. [`_build_report_artifact`](../backend/report-priprava.md#symbol-300367151a4297ba) pro 7 dní v češtině.

**Požadovaný assert contract:** Builder vrátí „ok“ a data mají `isf_odhad`. Blok večer má ISF 2,0 shodné s [`odhad_isf`](../backend/isf.md#symbol-8451f94727b6eb87) k okamžiku konce období, 5 korekcí a je použitelný; celý den má 5 korekcí a použitelný není.

**Meze:** Docstring mluví o mediánu a počtu různých korekcí; test ověřuje jen uvedené hodnoty. Fixture `db` a `test_user` z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-ISF-BRIDGES](../../technika/report-isf-auc.md).

<a id="symbol-e6ad1870cacdc608"></a>
#### 32. AGP v reportu za 7 dní nezahrne dnešní hodnoty

**ID:** `SYMBOL-e6ad1870cacdc608` · **Funkce:** `558–579` · **Zmrazený rozsah (historie):** `549–570` · **Původní název:** `test_r08_agp_v_reportu_neobsahuje_dnesek`

**Příprava:** Fixture `_cisty_kontext_cgm`. V DB CGM 6,0 mmol/L po 5 min přes období z `_period(7)` a 15,0 od konce období do `now` (těsně po půlnoci aspoň 30 min). Renderer je nahrazený `_fake_build_html`; [`_build_report_artifact`](../backend/report-priprava.md#symbol-300367151a4297ba) pro 7 dní.

**Požadovaný assert contract:** Builder vrátí „ok“, AGP není prázdné a maximum `p95` je 6,0.

**Meze:** Ověřuje jen horní percentil. Fixture `db` a `test_user` z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-AGP](../../technika/report-grafy.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-texty-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_texty_2026_09_2x.py` · **Umístění:** `1–579` · **Role:** registrační kořen

Registrační kořen modulu. Importuje `insert` ze SQLAlchemy, modely `GlucoseReading`, `InsulinDose` a `ISFKorekce`, `routers.export_report` jako `er` a `routers.report_html` jako `rh` a definuje `UTC`. Vlastní fixture je `_cisty_kontext_cgm`. Dva případy jsou asynchronní bez dekorátoru `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Značky ani parametrizace modul nemá.

<a id="symbol-bfd1d9a846ddf20e"></a>
#### `_render`

**ID:** `SYMBOL-bfd1d9a846ddf20e` · **Umístění:** `40–61` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) pro `period_days` (výchozí 14): TIR, TBR1, TAR1 a podíl aktivního senzoru podle argumentů, `below_target_percent` rovné TBR1, průměr 6,5, `total_readings` (výchozí 4 000) a `isf_estimates` podle argumentu. `advanced` začíná profilem 3,9–10,0 a `tir_std_pct` rovným TIR a doplní se zadaným slovníkem. Vykreslí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v češtině bez AGP a snímků. Docstring odkazuje na vzor v `test_report_no_false_reassurance_2026_08` (nečteno). Podle výskytu jména ve zdroji ho používá 27 z 32 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 18, 19, 20, 21, 22, 23, 24, 26, 27, 28, 30).

<a id="symbol-5bfd48fd198d5920"></a>
#### `_tar_ep`

**ID:** `SYMBOL-5bfd48fd198d5920` · **Umístění:** `64–68` · **Role:** pomocná definice

Vrátí epizodu nad cílem se začátkem 1. 9. 2026 12:00 UTC plus `i` dní, trváním 60 min, místním časem 14:00, vrcholem 14,0, úrovní `TAR1`, mimo noc a s příčinou `cause`. Podle výskytu jména ve zdroji ho používá 2 z 32 případů modulu (č. 1, 2).

<a id="symbol-af489df9af3082e2"></a>
#### `_hypo_ev`

**ID:** `SYMBOL-af489df9af3082e2` · **Umístění:** `71–77` · **Role:** pomocná definice

Vrátí noční hypo 10. 9. 2026 ve 23:40 místního času s nadirem 3,2, úrovní 1, trváním `dur` (výchozí 20), neznámým zotavením a příčinou „Nezjistena“; klíč `ongoing_at_data_end` přidá, jen když `ongoing` není `None`. Podle výskytu jména ve zdroji ho používá 3 z 32 případů modulu (č. 13, 28, 29).

<a id="symbol-08f9b8ca084eea56"></a>
#### `_r20_adv`

**ID:** `SYMBOL-08f9b8ca084eea56` · **Umístění:** `124–131` · **Role:** pomocná definice

Vrátí `advanced` s bazálem 20 % a bolusem 80 % a nocí (TIR 80 %, 800 čtení, medián nalačno `fasting`, stabilní, 10 dní); `tbr1_percent` noci doplní, jen když `night_tbr` není `None`. Podle výskytu jména ve zdroji ho používá 3 z 32 případů modulu (č. 4, 5, 6).

<a id="symbol-b71c3768d74e3572"></a>
#### `_isf_odhad_dict`

**ID:** `SYMBOL-b71c3768d74e3572` · **Umístění:** `452–462` · **Zmrazený rozsah (historie):** `443–453` · **Role:** pomocná definice

Vrátí slovník odhadu ISF k 26. 9. 2026 22:00 UTC s oknem 90 dní a minimem 5 korekcí na blok a 10 na den: noc a odpoledne bez hodnoty, ráno 1,2 ze 3 korekcí (rozsah 1,0–1,4), večer 1,7 z 22 (1,1–2,4) a den 1,6 z 25 (1,0–2,4). Položky skládá vnořená funkce `u`. Podle výskytu jména ve zdroji ho používá 1 z 32 případů modulu (č. 30).

<a id="symbol-78f71958ea4d7e3b"></a>
#### `_period`

**ID:** `SYMBOL-78f71958ea4d7e3b` · **Umístění:** `529–531` · **Zmrazený rozsah (historie):** `520–522` · **Role:** pomocná definice

Vrátí začátek období z [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) od dnešní místní půlnoci v `er.REPORT_TZ` a tuto půlnoc v UTC. Podle výskytu jména ve zdroji ho používá 1 z 32 případů modulu (č. 32).

<a id="symbol-08c4ad8a7a9095b9"></a>
#### `_add_cgm`

**ID:** `SYMBOL-08c4ad8a7a9095b9` · **Umístění:** `534–545` · **Zmrazený rozsah (historie):** `525–536` · **Role:** pomocná definice

Asynchronně vloží do `glucose_readings` řádky uživatele se zadanou hodnotou po 5 min od `start` do `end` (bez `end`), se zdrojem `dexcom_share` a klíči s předponou `v3b-`; provede `flush` a vrátí počet řádků. Podle výskytu jména ve zdroji ho používá 1 z 32 případů modulu (č. 32).

<a id="symbol-57c5488c898f8395"></a>
#### `_cisty_kontext_cgm`

**ID:** `SYMBOL-57c5488c898f8395` · **Umístění:** `549–555` · **Zmrazený rozsah (historie):** `540–546` · **Role:** pomocná definice

Fixture bez `autouse`: před případem vynuluje `er._cgm_primary_var` a `er._cgm_segments_var` a nastaví `er._report_tz_var` na `er.REPORT_TZ`; po případu vynuluje jen první dvě proměnné. Podle argumentů ve zdroji ho jako fixture žádá 1 z 32 případů modulu (č. 32).

## Modul 8: `test_report_v10_2026_09_27.py`

**Zdroj:** `backend/tests/test_report_v10_2026_09_27.py`

Serverový modul balíku P4 (27. 9. 2026) hlídá report pro lékaře v10: zbylé terapeutické rady nahrazené popisem dat a větou „probrat s lékařem“ (V5-9), ISF pro příčinu hypa „blok, jinak den“ (O132), odstranění odhadu gramů léčby `estimated_rescue_g` (O133), odstranění starých aliasů dat (V3-6) a verzi cache reportu. Volané funkce: [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0), [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075), [`_isf_report_pro_udalost`](../backend/report-phantom-isf-auc.md#symbol-4da50607196d0a6d), [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) a [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65). Dva případy čtou jako text soubory `routers/report_html.py` a `routers/export_report.py`; ty se v tomto balíku nečetly. Docstring uvádí, že testy byly puštěny proti kódu před P4 (záznam `PA-P4.md`, nečteno); je to tvrzení autora testu. Případy s argumenty `db` a `test_user` závisí na fixture z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. České texty zprávy jsou od commitu `98361b77b` (backend 1.56.3) s diakritikou a aserce nad HTML je tak hledají; přesné podřetězce s HTML značkami a entitami jsou na stránce popsané slovy. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-ddb08a6563913496"></a>
#### 1. Verze schématu cache reportu je `gb024-v26`

**ID:** `SYMBOL-ddb08a6563913496` · **Funkce:** `74–90` · **Původní název:** `test_cache_reportu_v10`

**Příprava:** Konstanta `rh._REPORT_CACHE_SCHEMA_VERSION`.

**Požadovaný assert contract:** Hodnota je `gb024-v26`.

**Meze:** Název případu a docstring modulu (ř. 18) mluví o `gb024-v10` a docstring případu končí verzí v15; aserce požaduje `gb024-v26` (komentář „diakritika 20. 11. 2026: v25 → v26“). Platí kód. Ověřuje se jen řetězec konstanty, ne zneplatnění cache. Vazba: bez CALC karty.

<a id="symbol-f51d10cc2e48df34"></a>
#### 2. Šablona reportu neobsahuje 41 vyjmenovaných vět

**ID:** `SYMBOL-f51d10cc2e48df34` · **Funkce:** `148–153` · **Původní název:** `test_v5_9_sablona_reportu_bez_terapeutickych_rad`

**Příprava:** Text souboru `routers/report_html.py` (nečteno) a seznam `_ZAKAZANE_RADY`.

**Požadovaný assert contract:** Žádná věta ze seznamu není v textu souboru jako podřetězec.

**Meze:** Seznam je výčet konkrétních znění; jiné formulace rad test nezachytí. Dvě položky jsou zapsané escapovanými sekvencemi, protože šablona je podle komentáře místy psaná escapy. Vazba: bez CALC karty.

<a id="symbol-6097d0a32271343b"></a>
#### 3. Bloky nad cílem: čísla s cíli a „probrat s lékařem“, bez rad k dávce

**ID:** `SYMBOL-6097d0a32271343b` · **Funkce:** `162–182` · **Původní název:** `test_v5_9_tar_bloky_popis_a_lekar`

**Příprava:** Čtyři bloky `_blok` (Noc, Ráno, Odpoledne, Večer) s 30 % nad 10,0, 6 % nad 13,9, 3 epizodami a rizikem `high`.

**Požadovaný assert contract:** HTML neobsahuje čtyři rady (například „Zvazit dávkování k večeři“) ani dvě dřívější věty o dávkování k večeři a o obědovém bolusu. Obsahuje tučné řádky Večer a Odpoledne s hodnotami nad 13,9 (6,0 %, cíl pod 5 %) a nad 10,0 (30,0 %, cíl pod 25 %) a aspoň čtyřikrát „Tuto část dne probrat s lékařem.“

**Meze:** Jedna sada bloků. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-cc17434fca116e8e"></a>
#### 4. Bloky s 16 % nad 10,0 jsou „v cíli“, bez „středního rizika“

**ID:** `SYMBOL-cc17434fca116e8e` · **Funkce:** `185–199` · **Původní název:** `test_v5_9_tar_bloky_stredni_riziko`

**Příprava:** Čtyři bloky s 16 % nad 10,0, 0 % nad 13,9 a rizikem `medium`.

**Požadovaný assert contract:** HTML neobsahuje čtyři rady ke kontrole bolusu ani „střední riziko“ a obsahuje „Večer: v cíli (nad 10,0: 16,0 %, nad 13,9: 0,0 %)“.

**Meze:** Název popisuje vstup s rizikem `medium`; komentář B20.7 uvádí, že mezistupeň byl zrušen. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-8de67252d1305d9c"></a>
#### 5. Bloky pod cílem: čísla s cíli a noc bez údaje pod 3,0

**ID:** `SYMBOL-8de67252d1305d9c` · **Funkce:** `202–218` · **Původní název:** `test_v5_9_tbr_bloky_rano_odpoledne_noc`

**Příprava:** Bloky rizika hypo Noc (TBR 3 %, `medium`), Ráno (6 %, `medium`) a Odpoledne (7 %, `high`), každý se 2 hypo.

**Požadovaný assert contract:** HTML neobsahuje tři rady k bolusu ani „Zvýšené noční riziko“. Obsahuje tučné řádky Odpoledne pod 3,9: 7,0 % a Ráno pod 3,9: 6,0 %, oba s cílem pod 4 %, a „chybí údaj pod 3,0 / nad 13,9“.

**Meze:** Komentář říká, že noc bez údaje pod 3,0 vyjde „nelze hodnotit“; tento text test neověřuje. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-14d98bdc9063e29e"></a>
#### 6. Pravidla pro TBR 7 % a časté korekce bez rad, se jmenovatelem dávek

**ID:** `SYMBOL-14d98bdc9063e29e` · **Funkce:** `221–246` · **Původní název:** `test_v5_9_pravidla_tbr_stacking_m189`

**Příprava:** TBR1 7 %; `stacking_stats` s 30 % dávek při vysokém IOB, prahem 1,5, 6 událostmi, 20 dávkami se známým IOB a 0 neznámými; `hypo_recovery_stats` s průměrem 70 min a 6 pomalými zotaveními.

**Požadovaný assert contract:** HTML neobsahuje „méně agresivni dávkování“, „min. 2-3h“, „Pravidlo 15-15 —“ ani „dzus, glukozove tablety, cola“. Obsahuje „Čas pod 3,9 mmol/L je 7,0%“, „Časté korekce při vysokém IOB (30% dávek)“ a větu se jmenovatelem „6 z 20 dávek se známým aktivním inzulinem (u 0 dávek neznámý).“ Pravidlo o průměrné době zotavení (M189) ani „Postup léčby hypa probrat s lékařem“ v HTML nejsou.

**Meze:** Komentáře (D2-2 a D1-1 z 3. 10. 2026) uvádějí, že pravidlo časté korekce vyžaduje aspoň 20 dávek se známým IOB a že M189 bylo odstraněno; hranici 20 test nezkouší. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-a395625b47cfba60"></a>
#### 7. Dvě závažná hypo: „Probrat s lékařem“ bez rady k dávkování

**ID:** `SYMBOL-a395625b47cfba60` · **Funkce:** `256–267` · **Původní název:** `test_v5_9_insight_zavazne_hypo_a_stacking`

**Příprava:** `hypo_level2` 2 a tři hypo `_hypo_ev` s příčinou `Stacking`.

**Požadovaný assert contract:** HTML neobsahuje „zkontrolujte dávkování a načasování inzulinu“, „min 2-3h“ ani „dávkování a načasování inzulinu probrat s lékařem“ a obsahuje „2x pod 3,0 mmol/L. Probrat s lékařem.“

**Meze:** Jedna sada dat. Vazba: bez CALC karty.

<a id="symbol-1b7c7ea493d6f6d8"></a>
#### 8. Karta zaznamenané léčby bez gramů a pravidla 15-15

**ID:** `SYMBOL-1b7c7ea493d6f6d8` · **Funkce:** `270–279` · **Původní název:** `test_v5_9_m233_bez_gramu_lecby`

**Příprava:** 5 hypo, 5 léčeb, 3 spárované s hypo, průměrná doba zotavení 20 min s léčbou a 50 min bez ní.

**Požadovaný assert contract:** HTML neobsahuje „15g sacharidů okamzite“ ani „Pravidlo 15-15“ a obsahuje „Zaznamenaná léčba: 3/5 příhod“.

**Meze:** Docstring jmenuje kartu v hlavním reportu i v lékařském souhrnu; test hledá v celém HTML. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md).

<a id="symbol-b4518b75f003f742"></a>
#### 9. Bazál 65 % TDD: jedno znění podílu s rozmezím ADA, bez hodnocení

**ID:** `SYMBOL-b4518b75f003f742` · **Funkce:** `282–294` · **Původní název:** `test_v5_9_pravidlo_vysoky_bazal_a_nalacno`

**Příprava:** Bazál 65 %, bolus 35 %, stav `high`; noc s TIR 70 %, 800 čteními, minimem 4,2 a mediánem nalačno 8,2.

**Požadovaný assert contract:** HTML neobsahuje „o úpravě bazální nebo bolusove dávky“, „nedostatecnost bazálu“, „nedostatečný bazální inzulin“ ani „(nad 60%)“ a obsahuje „Bazální inzulin: 65 % celkové denní dávky (ADA 2026 uvádí 30–50 %)“ (pomlčka jako entita).

**Meze:** Komentář uvádí, že práh nad 60 % se nemění; test ho nezkouší. Vazba: bez CALC karty.

<a id="symbol-fbf216efce77394d"></a>
#### 10. Údaj `ir_modifier`: číslo jen s počty dní obou skupin

**ID:** `SYMBOL-fbf216efce77394d` · **Funkce:** `297–307` · **Původní název:** `test_v5_9_wellness_insight_bez_potrebujete`

**Příprava:** `ir_modifier_data` s hodnotou 25,0, metodou `tdd_per_meal_auc`, 6 dobrými a 5 špatnými dny; podruhé jen `ir_modifier` 25,0.

**Požadovaný assert contract:** První HTML neobsahuje „potrebujete o 25.0% více inzulinu“ a obsahuje „o 25 % vyšší“. Druhé neobsahuje „25 %“ a obsahuje „Málo dat“.

**Meze:** Komentář (B24.5) uvádí hranici 5 dní v každé skupině; test zkouší jen 6 a 5 dní a chybějící počty. Vazba: bez CALC karty.

<a id="symbol-afa8229e83f59372"></a>
#### 11. Vzorce v datech bez rad, s větou „probrat s lékařem“

**ID:** `SYMBOL-afa8229e83f59372` · **Funkce:** `326–334` · **Původní název:** `test_v5_9_vzorce_v_datech_bez_rad`

**Příprava:** `_vzorce()`: [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) nad daty se 4 překorigováními, 6 hypo (4 noční), úsvitem se vzestupem 2,0, hodinami hypo a korelacemi HRV a kroků (r −0,4 a 0,4 z 20).

**Požadovaný assert contract:** Spojené texty vzorců neobsahují šest starých rad (například „Zvaž menší korekční dávky“) a obsahují „probrat s lékařem“ aspoň pětkrát.

**Meze:** Jedna sada dat. Vazba: bez CALC karty.

<a id="symbol-0acdd39a52083d2d"></a>
#### 12. Anglický katalog bez klíče a textu staré rady o korekcích

**ID:** `SYMBOL-0acdd39a52083d2d` · **Funkce:** `337–346` · **Zmrazený rozsah (historie):** `337–341` · **Původní název:** `test_v5_9_vzorce_en_neobsahuje_starou_radu`

**Příprava:** [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) pro `en` a katalog `locales.en.MESSAGES`.

**Požadovaný assert contract:** Klíč `report.pattern.overcorrection.text` v katalogu není, žádná hodnota neobsahuje „smaller correction doses“ a text `report.pattern.steps.text` s r 0,4 a 20 dny neobsahuje „smaller evening“.

**Meze:** Docstring mluví o překladu v balíku P3; test kontroluje jen nepřítomnost. Vazba: bez CALC karty.

<a id="symbol-5411c748db6419f9"></a>
#### 13. ISF pro příčinu hypa: použitelný blok, jinak celý den

**ID:** `SYMBOL-5411c748db6419f9` · **Funkce:** `366–379` · **Zmrazený rozsah (historie):** `361–374` · **Původní název:** `test_o132_b_isf_blok_jinak_den`

**Příprava:** Odhad `_odhad` s celodenním ISF 2,4 z 12 korekcí; hypo 10. 9. 2026 7:00 UTC (9:00 v Praze, blok ráno); [`_isf_report_pro_udalost`](../backend/report-phantom-isf-auc.md#symbol-4da50607196d0a6d).

**Požadovaný assert contract:** S ranním blokem 1,6 ze 6 korekcí vrátí 1,6. S ranním blokem ze 2 korekcí vrátí 2,4. S celodenním odhadem jen ze 3 korekcí a bez bloků vrátí `None`.

**Meze:** Minima korekcí jsou `isv.MIN_KOREKCI_BLOK` a `isv.MIN_KOREKCI_DEN`; jejich hodnoty se zde nečetly. Docstring popisuje jednu modelovou situaci. Vazba: [CALC-REPORT-ISF-BRIDGES](../../technika/report-isf-auc.md).

<a id="symbol-68815978e8bebd2a"></a>
#### 14. Hypo příhody v datech reportu nenesou `estimated_rescue_g`

**ID:** `SYMBOL-68815978e8bebd2a` · **Funkce:** `390–410` · **Zmrazený rozsah (historie):** `385–405` · **Původní název:** `test_o133_hypo_bez_estimated_rescue_g`

**Příprava:** V DB 3 h CGM po 5 min končící 12 h před dnešní místní půlnocí, prostředních 60 min 3,2 mmol/L, jinak 6,5; [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) pro 7 dní.

**Požadovaný assert contract:** Data mají aspoň jednu hypo příhodu, žádná nemá klíč `estimated_rescue_g` a `advanced` nemá `isf_rescue_available`.

**Meze:** Jedna příhoda. Fixture `db` a `test_user` z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty.

<a id="symbol-769b2ecdf886c723"></a>
#### 15. Data reportu bez starých aliasů zapojení a asistenta

**ID:** `SYMBOL-769b2ecdf886c723` · **Funkce:** `413–439` · **Zmrazený rozsah (historie):** `408–434` · **Původní název:** `test_v3_6_aliasy_pryc`

**Příprava:** V DB 36 čtení CGM 6,0 po 5 min, jedna dávka Fiasp 4 U, jeden návrh 3 U a dva vyhodnocené protokoly jídla (úspěch a neúspěch); [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) pro 7 dní.

**Požadovaný assert contract:** `engagement_stats` nemá `avg_nfc_scans_per_day`, `days_with_zero_nfc` ani `burnout_risk` a má `days_with_recorded_pen_dose` 1. `bolus_assistant` nemá `protocols_evaluated`, `protocols_successful` ani `success_rate_pct` a `meal_success_rate_pct` je 50,0.

**Meze:** Jedna sada dat. Fixture `db` a `test_user` z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-ENGAGEMENT-COUNTS](../../technika/report-zaznamy-a-porovnani-inzulinu.md).

<a id="symbol-5f5ec8d356dd2abb"></a>
#### 16. Renderer nepoužije starý alias `success_rate_pct`

**ID:** `SYMBOL-5f5ec8d356dd2abb` · **Funkce:** `442–450` · **Zmrazený rozsah (historie):** `437–445` · **Původní název:** `test_v3_6_renderer_necte_alias`

**Příprava:** Asistent se 2 návrhy, 1 potvrzeným, `success_rate_pct` 66,7 a starými klíči protokolů, bez `meal_success_rate_pct`.

**Požadovaný assert contract:** HTML neobsahuje „67%“ a obsahuje „zatím nevyhodnoceno“.

**Meze:** Jedna sada dat. Vazba: bez CALC karty.

<a id="symbol-9109492c67561af8"></a>
#### 17. Zdroj `export_report.py` nezapisuje staré aliasy ani odhad gramů léčby

**ID:** `SYMBOL-9109492c67561af8` · **Funkce:** `453–460` · **Zmrazený rozsah (historie):** `448–455` · **Původní název:** `test_v3_6_zdroj_bez_aliasu`

**Příprava:** Text souboru `routers/export_report.py` (nečteno).

**Požadovaný assert contract:** Zdroj neobsahuje pět aliasů v uvozovkách a regulární výrazy nenajdou přiřazení klíče `estimated_rescue_g` ani `isf_rescue_available`.

**Meze:** Jen textová kontrola; zmínka v komentáři je podle komentáře testu dovolená. Vazba: bez CALC karty.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-v10-2026-09-27"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_v10_2026_09_27.py` · **Umístění:** `1–460` · **Role:** registrační kořen

Registrační kořen modulu. Importuje `insert` ze SQLAlchemy, modely `BolusSuggestion`, `GlucoseReading`, `InsulinDose` a `MealProtocol`, `routers.export_report` jako `er`, `routers.report_html` jako `rh` a `translator` z `utils.i18n`. Definuje `UTC`, `_BACKEND` a seznam 41 zakázaných vět `_ZAKAZANE_RADY`. Dva případy jsou asynchronní bez dekorátoru `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Značky ani parametrizace modul nemá.

<a id="symbol-df57d64fd3529f3d"></a>
#### `_render`

**ID:** `SYMBOL-df57d64fd3529f3d` · **Umístění:** `44–63` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) pro `period_days` (výchozí 14): TIR a TBR1 podle argumentů, TAR1 jako doplněk do 100 (nejméně 0), 4 000 čtení, průměr 6,5, senzor 95 % a prázdné `isf_estimates`. `advanced` začíná profilem 3,9–10,0 a `tir_std_pct` rovným TIR a doplní se zadaným slovníkem. Vykreslí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v češtině bez AGP a snímků. Podle výskytu jména ve zdroji ho používá 9 z 17 případů modulu (č. 3, 4, 5, 6, 7, 8, 9, 10, 16).

<a id="symbol-9ebab14866ba1d8f"></a>
#### `_zdroj`

**ID:** `SYMBOL-9ebab14866ba1d8f` · **Umístění:** `66–67` · **Role:** pomocná definice

Přečte jako text zadaný soubor ze složky `routers` backendu. Podle výskytu jména ve zdroji ho používá 2 z 17 případů modulu (č. 2, 17).

<a id="symbol-1ef1bb33ab3c58df"></a>
#### `_blok`

**ID:** `SYMBOL-1ef1bb33ab3c58df` · **Umístění:** `156–159` · **Role:** pomocná definice

Vrátí slovník bloku dne s popiskem, hodinami `x`, 600 čteními a rizikem `high`; pojmenované argumenty hodnoty doplní nebo přepíší. Podle výskytu jména ve zdroji ho používá 3 z 17 případů modulu (č. 3, 4, 5).

<a id="symbol-1fbe34d51c084c16"></a>
#### `_hypo_ev`

**ID:** `SYMBOL-1fbe34d51c084c16` · **Umístění:** `249–253` · **Role:** pomocná definice

Vrátí hypo se začátkem 1. 9. 2026 12:00 UTC plus `i` dní, místně 14:00, trváním 25 min, nadirem 3,3, úrovní 1, hodinou 14 a příčinou `Stacking`. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 7).

<a id="symbol-944d4b0020016595"></a>
#### `_vzorce`

**ID:** `SYMBOL-944d4b0020016595` · **Umístění:** `312–323` · **Role:** pomocná definice

Sestaví `advanced` se 4 překorigováními, 6 hypo (4 noční), úsvitem, hodinami hypo a korelacemi HRV a kroků a vrátí výsledek [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075). Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 11).

<a id="symbol-a57df3e381b341a5"></a>
#### `_odhad`

**ID:** `SYMBOL-a57df3e381b341a5` · **Umístění:** `353–363` · **Zmrazený rozsah (historie):** `348–358` · **Role:** pomocná definice

Sestaví `IsfOdhad` ze `services.isf_service`: bloky `isv.BLOKY` bez hodnoty, zadané bloky s ISF a počtem korekcí (minimum bloku), celý den s ISF a počtem (minimum dne), okamžik `now` a okno 90 dní. Úrovně skládá vnořená funkce `_u`. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 13).

<a id="symbol-cc95522cfc4880b1"></a>
#### `_today_local_midnight`

**ID:** `SYMBOL-cc95522cfc4880b1` · **Umístění:** `386–387` · **Zmrazený rozsah (historie):** `381–382` · **Role:** pomocná definice

Vrátí dnešní místní půlnoc v `er.REPORT_TZ`. Podle výskytu jména ve zdroji ho používá 2 z 17 případů modulu (č. 14, 15).

## Dohledatelnost vnořených funkcí

Vnořené funkce a lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-b7d444ddd1cfd605"></a>`SYMBOL-b7d444ddd1cfd605` · 179–180 | `_clean_cgm_context._tz`, náhrada `er.resolve_user_timezone` | [helper `_clean_cgm_context`](#symbol-90eedeba676e03ce) | Asynchronně vrátí `er.REPORT_TZ` bez ohledu na DB a uživatele. |
| <a id="symbol-2744da0b14b19521"></a>`SYMBOL-2744da0b14b19521` · 65 | `_rows.lambda#1`, klíč řazení `sorted` | [helper `_rows`](#symbol-b8349fd656fea02e) | Vrátí `timestamp` řádku. |
| <a id="symbol-257e402c74b0515e"></a>`SYMBOL-257e402c74b0515e` · 65 | `_rows.lambda#1`, klíč řazení `sorted` | [helper `_rows`](#symbol-cb81fb52a2bc067c) | Vrátí `timestamp` řádku. |
| <a id="symbol-0c650fbcb80ded8e"></a>`SYMBOL-0c650fbcb80ded8e` · 453–455 (zmrazeno 444–446) | `_isf_odhad_dict.u`, skladba úrovně odhadu | [helper `_isf_odhad_dict`](#symbol-b71c3768d74e3572) | Vrátí slovník s ISF, počtem korekcí, minimem, rozsahem a `pouzitelny` (počet aspoň minimum). |
| <a id="symbol-31affdfa82e32f80"></a>`SYMBOL-31affdfa82e32f80` · 505–508 (zmrazeno 496–499) | `test_v2c7_artefakt_nese_odhad_isf._fake_build_html`, náhrada `rh._build_html` | [případ 7.31 `test_v2c7_artefakt_nese_odhad_isf`](#symbol-8724e7f6d9c55431) | Uloží data a AGP do slovníku `captured` a vrátí „ok“. |
| <a id="symbol-edd74baa0ce525d1"></a>`SYMBOL-edd74baa0ce525d1` · 569–572 (zmrazeno 560–563) | `test_r08_agp_v_reportu_neobsahuje_dnesek._fake_build_html`, náhrada `rh._build_html` | [případ 7.32 `test_r08_agp_v_reportu_neobsahuje_dnesek`](#symbol-e6ad1870cacdc608) | Uloží data a AGP do slovníku `captured` a vrátí „ok“. |
| <a id="symbol-3bd58f92f300fb0e"></a>`SYMBOL-3bd58f92f300fb0e` · 356–358 (zmrazeno 351–353) | `_odhad._u`, skladba úrovně `IsfUroven` | [helper `_odhad`](#symbol-a57df3e381b341a5) | Vrátí `IsfUroven` s ISF, počtem a minimem; `pouzitelny` je pravda, když ISF není `None` a počet je aspoň minimum. |

## Rozsah důkazu

Název ani docstring testu nedokládá víc než jeho aserce. Názvy a komentáře jako „nikdy“, „vždy“, „bit-identické“, „DNES SPADNE“ nebo „escapován“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Tvrzení o produkčním chování (obsah množin příznaků, minima korekcí, šifrování sloupců, výběr zdrojů, fixture) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`; u souborů, kde se od zmrazeného inventáře posunuly, je zmrazený rozsah uveden jako historie. Přiřazení všech 179 existujících identit k případům, pomocným definicím, registraci a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Připojovací řetězce z docstringů modulů 3, 4 a 6 se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta ani zařízení. Fixture `backend/tests/conftest.py`, testy `tests/test_agp_cgm_sources_2026_07.py`, `tests/test_report_no_false_reassurance_2026_08.py` a další testy zmíněné v komentářích, auditní záznamy `V3-B.md` a `PA-P4.md` a soubory čtené testy jako text (`routers/report_html.py`, `routers/export_report.py`) se nečetly. Produkční moduly routerů, služeb a katalogů textů a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
