# Testy soukromí: export vlastních dat, odhlášení, izolace uploadů a výpočty reportu

**Vlastník oblasti:** vývoj / testy exportu vlastních dat, odhlášení, izolace uploadů, revize soukromí na dohledu, escapování a jazyka reportu, vendorovaných knihoven reportu a výpočtů reportu pro lékaře.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_report_vypocty_2026_09_2x.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_report_vendor_assets_2026_08_25.py` | `de8689145489a8663cb0f7e179351a0d535ff31ad687fba9acd4c2bc8336bf70` | 123 |
| `backend/tests/test_report_vypocty_2026_09_2x.py` | `88bc7e8dfa84d8c67dd6fb74db98985f73e7f0900c9f189db91f943a891ba0d5` | 613 |
| `backend/tests/test_report_xss_2026_07.py` | `1661eb1a60feb4dd00d5b52686cbca30ad3745042151e81dce223aadc419520d` | 96 |
| `backend/tests/test_t1d_soukromi_potvrzeno_2026_09_29.py` | `53bbffe81979bd02925c08e404278822d963c48928373f92f0533b61349682d0` | 93 |
| `backend/tests/test_u15_export_neoverene_soubory_2026_10_19.py` | `94bd9230777093863f4b03e00118fef8a6f19aa784ab7e1eab2620bf53fb4367` | 248 |
| `backend/tests/test_u15_report_vzdy_cesky_2026_10_19.py` | `b41c1e9d4ee632e601a51264ac114f85fab156bebe9033cafad17894d056f07f` | 120 |
| `backend/tests/test_u7_logout_prosly_token_2026_10_15.py` | `4bdfd9be6e2406f3e34db7740797bb3527afe8008eba9d9af9331a75354f73bd` | 193 |
| `backend/tests/test_upload_dir_izolace_2026_09_25.py` | `301c2f742a1955e976d1ac909a8d83b8c54210ae88fc307f7528f116ca9f08c0` | 88 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Vlastní data](../backend/vlastni-data.md) · [Odhlášení](../backend/odhlaseni.md) · [Vstupy reportu](../backend/report-vstupy.md) · [Omezení jazyka reportu](../backend/report-jazyk-omezeni.md) · [Logování a redakce](../backend/logovani-a-redakce.md) · [Dohled: jádro serveru](../dohled/server-jadro.md) · [Sestavení reportu](../../technika/reporty.md)

Osm serverových testových modulů hlídá vendorované knihovny grafů a redakci poplachu v logu, výpočty reportu pro lékaře, escapování uživatelských textů ve veřejném reportu, hranici revize soukromí na dohledu, export vlastních dat s nečitelnými soubory, český jazyk reportu, odhlášení s prošlým access tokenem a oddělení testů od ostrého adresáře uploadů. Dávka je zařadila do domény soukromí. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o soukromí

Žádný z testů nedokládá ochranu soukromí obecně. S ochranou údajů a oddělením dat souvisí jen několik konkrétních asercí, většinou nad atrapami okolí:

- [Modul 1, případ 6](#symbol-6bf1c995cd2e30b0): kontext poplachu s povolenými klíči a řetězcovou hodnotou projde redakcí logu bez zahozených klíčů; maskování citlivých údajů se neověřuje.
- [Modul 1, případ 7](#symbol-ab0ba3e8ef67f857): seznam v povoleném klíči redakce zahodí; test hlídá toto chování jako důvod posílat řetězec.
- [Modul 3, případ 1](#symbol-66ee61905aa233dc): escapovaná uvozovka neukončí atribut `title`; ověřeno nad `_esc` a f-řetězcem v testu, ne nad celým reportem.
- [Modul 3, případ 6](#symbol-a26b253ab4e728ae): zdroj routeru vkládá vyjmenovaná jména jídel a kategorií přes `_esc`; jde o textovou kontrolu zdroje.
- [Modul 4, případ 3](#symbol-15ef2a3852d53b05): 3 a 17 skutečných pacientů dají stav revize soukromí `required`, 3 i s potvrzením pro 2; jiné počty test nezkouší.
- [Modul 4, případ 7](#symbol-12b84f12aed80005): pole přehledu revize pro 2 pacienty nemají klíče `user_id`, `email`, `label`, `name` ani `users`; jiné identifikátory ani hodnoty polí se nekontrolují.
- [Modul 5, případ 2](#symbol-73de8d4f7160a394): export vlastních dat uvede nečitelnou podsložku v manifestu, souhrnu, auditu a logu místo tichého vynechání.
- [Modul 5, případ 7](#symbol-2f3992b4732564fa): soubor, který nejde otevřít, export neshodí a je uvedený jako neověřený.
- [Modul 7, případ 1](#symbol-1fc0ab0f836d3b9c): odhlášení s prošlým access tokenem předá refresh token z cookie falešné službě ke zneplatnění a smaže cookie.
- [Modul 7, případ 6](#symbol-ebdb5888efbc1d1f): služba nezneplatní refresh token uživatele 42, když ho pošle přihlášený uživatel 7.
- [Modul 8, případ 1](#symbol-88cfe178b6adc7d5): adresář uploadů během testů nezačíná `/app/data` a leží pod dočasným adresářem.
- [Modul 8, případ 2](#symbol-09a0bed6594e940d): výmaz účtu v testu nesmaže soubor v adresáři s číslem o 100 000 vyšším.

Modul výpočtů reportu (2) a modul jazyka reportu (6) soukromí neověřují; patří sem jen zařazením dávky. Testovací tokeny, hesla, e-maily atrap, hodnoty proměnných prostředí a připojovací řetězec se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

V souborech je 151 evidovaných identit: 69 terminálních test cases, 57 vlastních pomocných definic (funkce, třídy a jejich metody), 8 registračních kořenů (každý modul jako celek), 16 vnořených funkcí a lambd a 1 místo čtení konfigurace. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, sacharidy v gramech, čas v sekundách, minutách, hodinách nebo dnech podle testu, pokrytí, TIR, TBR a podíly v %. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-GRI](../../medicina/statistiky.md) a [CALC-BANDS](../../medicina/statistiky.md) — GRI a TIR v osobních mezích (modul 2, případy 1 a 15).
- [CALC-CGM-EPISODES](../../medicina/epizody.md) a [CALC-REPORT-BLOKY](../../medicina/report-semafory.md) — hypoglykemické epizody, bloky denní doby a zotavení (modul 2).
- [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md) a [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md) — spánek a kroky vůči glykémii (modul 2).
- [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md), [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md) a [CALC-REPORT-AGP](../../technika/report-grafy.md) — měsíční trend, předchozí období a AGP (modul 2).
- [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md) a [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md) — cíle podle věku, Wellness skóre a pokrytí (modul 2).
- [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md), [CALC-REPORT-ENGAGEMENT-COUNTS](../../technika/report-zaznamy-a-porovnani-inzulinu.md), [CALC-REPORT-ASSISTANT-SUMMARY](../../technika/report-asistent-a-zdroje-vyzivy.md) a [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md) — léčba hypoglykémie, zapojení, úspěšnost a srovnání jídel (modul 2).
- [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md) — hranice revize soukromí na dohledu (modul 4).

Případy bez glykemických hodnot (knihovny, redakce logu, escapování, export, jazyk, odhlášení a uploady) vlastní CALC vazbu nemají; u každého je důvod uvedený. Odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_report_vendor_assets_2026_08_25.py`

**Zdroj:** `backend/tests/test_report_vendor_assets_2026_08_25.py`

Serverový modul #192 / OPS vlna 0 (25. 8. 2026) hlídá vendorované knihovny grafů reportu: shodu seznamu `_CHART_LIBS` se skriptem `backend/scripts/vendor_report_assets.sh`, hlášení chybějících souborů přes [`missing_vendor_assets`](../backend/report-vstupy.md#symbol-80dc7d51fad1a781), script tagy podle stavu vendorování ([`_chart_lib_script_tags`](../backend/report-vstupy.md#symbol-37f5cc57a0c79a87)) a průchod poplachu redakcí logu ([`redact_log_context`](../backend/logovani-a-redakce.md#symbol-00506a2d4f98c61e), `LOG_CONTEXT_ALLOWLIST`). Podle docstringu se report bez vendorovaných souborů vykreslí přes cizí CDN a od U14 jsou soubory v gitu; to modul neověřuje. Případy jsou synchronní a jménem žádají jen vestavěné fixture `tmp_path` a `monkeypatch`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Soukromí se týká jen redakce logu: modul ověřuje allowlist tří klíčů poplachu a zahození seznamu; maskování citlivých údajů neověřuje.

### Dohledatelné test cases

<a id="symbol-a619c1e6a12edb0e"></a>
#### 1. Seznam knihoven není prázdný, URL obsahují „@“ a skript vendorování má stejné dvojice jméno a URL

**ID:** `SYMBOL-a619c1e6a12edb0e` · **Funkce:** `39–55` · **Původní název:** `test_vsechny_knihovny_maji_pinnutou_verzi_a_shodne_jmeno_se_skriptem`

**Příprava:** Načte text `backend/scripts/vendor_report_assets.sh` (cesta odvozená od umístění testu).

**Požadovaný assert contract:** `_CHART_LIBS` není prázdný. Pro každou dvojici (jméno, URL) URL obsahuje `@` a text skriptu obsahuje řetězec `"jméno|URL"` včetně uvozovek.

**Meze:** Znak `@` je jen tvarová kontrola pinnuté verze; konkrétní verzi ani otisk souboru test neověřuje. Skript se nespouští. Vazba: bez CALC karty (případ kontroluje seznam knihoven, skript tagy nebo redakci logu, ne glykemické hodnoty).

<a id="symbol-d0a95dce7cc71120"></a>
#### 2. Prázdný adresář vendorování hlásí jako chybějící všechna jména ze seznamu

**ID:** `SYMBOL-d0a95dce7cc71120` · **Funkce:** `58–61` · **Původní název:** `test_missing_vendor_assets_hlasi_chybejici`

**Příprava:** `routers.report_html._VENDOR_DIR` přesměrován na prázdný `tmp_path`.

**Požadovaný assert contract:** [`missing_vendor_assets`](../backend/report-vstupy.md#symbol-80dc7d51fad1a781) vrátí jména z `_CHART_LIBS` ve stejném pořadí.

**Meze:** Jen prázdný adresář; částečně vendorovaný adresář test nezkouší. Vazba: bez CALC karty (případ kontroluje seznam knihoven, skript tagy nebo redakci logu, ne glykemické hodnoty).

<a id="symbol-f82d90a8edef05ef"></a>
#### 3. Se všemi soubory v adresáři vrátí kontrola prázdný seznam

**ID:** `SYMBOL-f82d90a8edef05ef` · **Funkce:** `64–69` · **Původní název:** `test_missing_vendor_assets_mlci_kdyz_je_vse_stazene`

**Příprava:** Pro každé jméno ze `_CHART_LIBS` zapíše do `tmp_path` soubor s obsahem `// stub`; `_VENDOR_DIR` přesměrován na `tmp_path`.

**Požadovaný assert contract:** `missing_vendor_assets() == []`.

**Meze:** Obsah souborů je zástupný; platnost ani otisk knihovny se neověřuje. Vazba: bez CALC karty (případ kontroluje seznam knihoven, skript tagy nebo redakci logu, ne glykemické hodnoty).

<a id="symbol-d2e89ace05449ee1"></a>
#### 4. Bez vendorování odkazují script tagy na `cdn.jsdelivr.net`, po vendorování na `/report/_assets/`

**ID:** `SYMBOL-d2e89ace05449ee1` · **Funkce:** `72–82` · **Původní název:** `test_script_tagy_odpovidaji_stavu_vendorovani`

**Příprava:** Nejdřív prázdný `tmp_path` jako `_VENDOR_DIR`, potom zástupné soubory pro všechna jména; dvakrát [`_chart_lib_script_tags`](../backend/report-vstupy.md#symbol-37f5cc57a0c79a87).

**Požadovaný assert contract:** Při prázdném adresáři výstup obsahuje `cdn.jsdelivr.net`. Po zapsání souborů ho neobsahuje a pro každé jméno obsahuje `/report/_assets/{fname}`.

**Meze:** Docstring mluví o žádném odkazu na CDN; test kontroluje jen doménu `cdn.jsdelivr.net`, ne jiné CDN. Kontroluje řetězec script tagů, ne celé HTML reportu. Vazba: bez CALC karty (případ kontroluje seznam knihoven, skript tagy nebo redakci logu, ne glykemické hodnoty).

<a id="symbol-9c798bd67e8df457"></a>
#### 5. Klíče `missing`, `missing_count` a `hint` jsou na allowlistu kontextu logu

**ID:** `SYMBOL-9c798bd67e8df457` · **Funkce:** `86–88` · **Dekorátor:** ř. 85 · **Původní název:** `test_klice_poplachu_jsou_na_allowlistu`

**Příprava:** Parametrizace `klic` se třemi hodnotami `missing`, `missing_count` a `hint` (tři instance).

**Požadovaný assert contract:** `klic in LOG_CONTEXT_ALLOWLIST`.

**Meze:** Kontroluje jen členství v množině; samotnou redakci ne. Vazba: bez CALC karty (případ kontroluje seznam knihoven, skript tagy nebo redakci logu, ne glykemické hodnoty).

<a id="symbol-6bf1c995cd2e30b0"></a>
#### 6. Kontext poplachu s řetězcovým `missing` projde redakcí bez zahozených klíčů

**ID:** `SYMBOL-6bf1c995cd2e30b0` · **Funkce:** `91–111` · **Původní název:** `test_poplach_prezije_redakci_logu`

**Příprava:** [`redact_log_context`](../backend/logovani-a-redakce.md#symbol-00506a2d4f98c61e) se slovníkem: `event` `report.vendor_assets_missing`, `missing` jako jeden řetězec dvou jmen souborů oddělených čárkou, `missing_count` 2 a `hint` s pokynem ke skriptu.

**Požadovaný assert contract:** Výsledek se rozbalí na (kontext, zahozeno). Kontext není `None` a obsahuje `chart.umd.js`, `missing_count=2` a `vendor_report_assets.sh`; `zahozeno == 0`.

**Meze:** Docstring mluví o doručení do telemetrie; test kontroluje jen řetězec vrácený redakcí. Podle docstringu funkce vrací dvojici; test to dokládá rozbalením. Vazba: bez CALC karty (případ kontroluje seznam knihoven, skript tagy nebo redakci logu, ne glykemické hodnoty).

<a id="symbol-ab0ba3e8ef67f857"></a>
#### 7. Seznam v klíči `missing` redakce zahodí a započte jako jeden zahozený klíč

**ID:** `SYMBOL-ab0ba3e8ef67f857` · **Funkce:** `114–123` · **Původní název:** `test_list_v_kontextu_se_zahodi_proto_posilame_string`

**Příprava:** Redakce slovníku s `event` `x` a `missing` jako seznamem s jedním jménem souboru.

**Požadovaný assert contract:** `chart.umd.js` není v kontextu (při `None` v prázdném řetězci) a `zahozeno == 1`.

**Meze:** Hlídá současné chování redakce jako důvod, proč se `missing` posílá řetězcem; zda je zahození seznamu žádoucí, test nehodnotí. Vazba: bez CALC karty (případ kontroluje seznam knihoven, skript tagy nebo redakci logu, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-vendor-assets-2026-08-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_vendor_assets_2026_08_25.py` · **Umístění:** `1–123` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje, proč test vznikl: soubory knihoven grafů dřív stahoval skript na serveru před sestavením image a jejich chybění se navenek neprojevilo. Uvádí dvě dřívější chyby (jiné jméno a verze knihovny v runbooku; poplach `libre.ingest_stale` přišel o kontext, protože klíče nebyly na allowlistu). Importuje z `routers.report_html` `_CHART_LIBS`, `_chart_lib_script_tags` a `missing_vendor_assets` a z `utils.log_redaction` `LOG_CONTEXT_ALLOWLIST` a `redact_log_context`. Nemá `pytestmark` ani asynchronní případy; jeden případ má parametrizaci (3 instance).

## Modul 2: `test_report_vypocty_2026_09_2x.py`

**Zdroj:** `backend/tests/test_report_vypocty_2026_09_2x.py`

Serverový modul vlny V3-A (realizace auditu, září 2026) hlídá výpočty reportu pro lékaře v `routers/export_report.py`: GRI z pevných pásem (C07), hypoglykémii do konce dat (C11), epizody v blocích denní doby (C12), výběr CGM zdroje pro trend a předchozí období (R01), kalendářní měsíce trendu (R02), bránu pokrytí Wellness skóre (R03), párování spánku a kroků s místním dnem (R04), dobu od podání rescue k zotavení (R05), typický čas bazálu (R06), klíče zapojení (R07), AGP z období reportu (R08), meze předchozího období (R09), cíle podle věku (R10), úspěšnost vyhodnocených jídel (R18) a srovnání jídel s pokrytím (C13). Přijaté reference: [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5), [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a), [`_calc_hypo_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-a5507ad675fdd408), [`get_historical_trend`](../backend/report-trend-agp.md#symbol-6943c47fd6fc01d2), [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b) a další u jednotlivých případů. Glykémie je v mmol/l. Docstring uvádí, že report popisuje data a výpočet dávky ani alarmů se nemění. Příprava závisí na fixture `db` a `test_user` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Vlastní autouse fixture [`_cisty_kontext_cgm`](#symbol-410d937f2d0707af) nuluje kontextové proměnné výběru CGM. Soukromí modul neověřuje; patří sem jen zařazením dávky.

### Dohledatelné test cases

<a id="symbol-755fd1a13edae248"></a>
#### 1. GRI je 80 při osobním horním cíli 13,0 i 10,0 mmol/l

**ID:** `SYMBOL-755fd1a13edae248` · **Funkce:** `97–116` · **Původní název:** `test_c07_gri_nezavisi_na_osobnim_hornim_cili`

**Příprava:** 150 měření 12,0 mmol/l po 5 min od včerejší místní půlnoci (12,5 h) přes [`_add_cgm`](#symbol-acc2021e39819f7f) a [`_series`](#symbol-6f7c4c3793a0b0a2); profil s cílem 3,9–13,0 mmol/l; [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 14 dní; potom horní cíl 10,0 mmol/l a druhé sestavení.

**Požadovaný assert contract:** `d10.cgm.gri == 80.0` a GRI obou sestavení se rovná. `tir_percent` je 100,0 % při cíli do 13,0 a 0,0 % při cíli do 10,0 mmol/l.

**Meze:** Docstring odvozuje 80 z pásma „high“ 10–13,9 mmol/l a váhy 0,8; test ověřuje jen výsledek. Jedna hodnota a jedno období. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-GRI](../../medicina/statistiky.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-bcf1b3f8f2e2cb84"></a>
#### 2. Hypoglykémie trvající do konce dat je jedna epizoda 30 min s příznakem, že konec nebyl pozorován

**ID:** `SYMBOL-bcf1b3f8f2e2cb84` · **Funkce:** `123–134` · **Původní název:** `test_c11_hypo_do_konce_dat_je_epizoda_s_priznakem`

**Příprava:** Řádky [`_r`](#symbol-e868a2baec972a50): 6 měření 6,0 mmol/l po 5 min od 20. 9. 2026 21:00 UTC a 5 měření 3,2 mmol/l po 5 min od +30 min; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a).

**Požadovaný assert contract:** Jedna epizoda, `duration_min == 30`, `ongoing_at_data_end` je `True` a `konec_pozorovan` je `False`.

**Meze:** Komentář (B20.1, 2. 10. 2026) odvozuje 30 min z vah času (2,5 + 3 × 5 + 10); dřívějších 20 min se nevyžaduje. Pravidla epizody popisuje přijatá reference [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a); test dokládá jen tuto řadu. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-e51c9f1cac62b6a1"></a>
#### 3. Jedno měření 5,0 mmol/l epizodu neukončí, čtyři měření 5,0 mmol/l ano

**ID:** `SYMBOL-e51c9f1cac62b6a1` · **Funkce:** `137–155` · **Původní název:** `test_c11_uzavrena_epizoda_ma_priznak_false_a_kratky_konec_neni_epizoda`

**Příprava:** Řada 1: 5 měření 3,4 mmol/l po 5 min, v +25 min 5,0 a v +30 min 3,5 mmol/l. Řada 2: 5 měření 3,4 a od +25 min 4 měření 5,0 mmol/l po 5 min.

**Požadovaný assert contract:** Řada 1: jedna epizoda, `ongoing_at_data_end` `True`, `konec_pozorovan` `False`. Řada 2: jedna epizoda, `ongoing_at_data_end` `False`, `konec_pozorovan` `True`.

**Meze:** Název mluví o „krátkém konci“, který není epizodou; test ověřuje, že řada 1 dá jedinou epizodu, ne samostatnou druhou. Komentář B20.1 uvádí konec až po 15 min souvisle nejméně 3,9 mmol/l; test ho dokládá jen dvěma řadami. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-21140db78f583f6d"></a>
#### 4. Tři osamocené hodnoty 3,2 mmol/l v 7:00 ze tří dnů nedají v bloku Ráno žádnou epizodu

**ID:** `SYMBOL-21140db78f583f6d` · **Funkce:** `168–183` · **Původní název:** `test_c12_tri_osamocene_nizke_hodnoty_ze_tri_dnu_nejsou_epizoda`

**Příprava:** Pro 10.–12. 9. 2026 jedno měření 3,2 mmol/l v 7:00 místního času a [`_den_bez_rana`](#symbol-66357f0f9bc78c83) (6,0 mmol/l); řádky seřazené podle času vnořenou lambdou; [`_calc_hypo_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-a5507ad675fdd408) s `days=3`.

**Požadovaný assert contract:** Blok `Ráno` má `hypo_count == 0` a `n == 3`.

**Meze:** Komentář uvádí historii: B20.1 dávala 3 epizody, R5 (OPR-2, 3. 10. 2026) 0; docstring uvádí dřívější 1. Test ověřuje jen blok `Ráno`. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md), [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-ecba813954b7c74d"></a>
#### 5. Pět měření 3,3 mmol/l od 7:00 dá jednu epizodu v bloku Ráno a žádnou v bloku Noc

**ID:** `SYMBOL-ecba813954b7c74d` · **Funkce:** `186–194` · **Původní název:** `test_c12_skutecna_ranni_hypo_se_pocita_v_bloku_zacatku`

**Příprava:** 10. 9. 2026 pět měření 3,3 mmol/l po 5 min od 7:00 místního času, v 7:25 5,5 mmol/l a [`_den_bez_rana`](#symbol-66357f0f9bc78c83); [`_calc_hypo_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-a5507ad675fdd408) s `days=1`.

**Požadovaný assert contract:** `Ráno.hypo_count == 1` a `Noc.hypo_count == 0`.

**Meze:** Název mluví o bloku začátku epizody; test ověřuje jen počty ve dvou blocích, ne přiřazení epizod přes hranici bloků. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md), [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-b3cff82255d4bb0b"></a>
#### 6. Šest osamocených hodnot 14,0 mmol/l v 7:00 ze šesti dnů nedá v bloku Ráno žádnou epizodu TAR

**ID:** `SYMBOL-b3cff82255d4bb0b` · **Funkce:** `197–206` · **Původní název:** `test_c12_tar_vysoke_hodnoty_z_ruznych_dnu_se_neslepi`

**Příprava:** Pro 10.–15. 9. 2026 jedno měření 14,0 mmol/l v 7:00 a [`_den_bez_rana`](#symbol-66357f0f9bc78c83); [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e) s `tir_high=10.0`.

**Požadovaný assert contract:** `Ráno.tar_episode_count == 0`.

**Meze:** Docstring uvádí dřívější hodnotu 1. Ostatní bloky a pole se nekontrolují. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-c9a8a4f7b06a9e84"></a>
#### 7. Deset dávek bazálu střídavě ve 23:55 a 0:05 má typickou hodinu 0 a rozptyl nejvýše 0,2 h

**ID:** `SYMBOL-c9a8a4f7b06a9e84` · **Funkce:** `222–229` · **Původní název:** `test_r06_bazal_kolem_pulnoci_je_typicky_ve_00`

**Příprava:** [`_bazal`](#symbol-b1c1ca02886f50f0) s deseti časy střídavě 23:55 a 0:05; [`_basal_nocturnal_insight`](../backend/report-vzorce-a-stres.md#symbol-b5d308f67e91e182) s prázdným druhým seznamem a [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de).

**Požadovaný assert contract:** `has_basal` je `True`, `med_hour == 0` a `spread_h <= 0.2`.

**Meze:** Docstring uvádí dřívější lineární medián „ve 12:00“; test tuto variantu nespouští. Vazba: bez CALC karty (přijatá reference vzorců CALC kartu nemá; případ pracuje s časy dávek bazálu, ne s měřeními glykémie).

<a id="symbol-76974eca262f4ced"></a>
#### 8. Dávky střídavě v 8:00 a 20:00 nemají typický čas a karta vzorců vyjmenuje oba časy

**ID:** `SYMBOL-76974eca262f4ced` · **Funkce:** `232–242` · **Původní název:** `test_r06_dve_skupiny_08_a_20_nemaji_typicky_cas`

**Příprava:** [`_bazal`](#symbol-b1c1ca02886f50f0) s časy 8:00 a 20:00; potom [`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075) se slovníkem `basal_nocturnal` = výsledek a `noc_tbr` 6,0 (%).

**Požadovaný assert contract:** `med_hour` je `None`, `typical_time` je `False` a `time_clusters == [8, 20]`. Spojený text karet obsahuje `08:00 / 20:00` a neobsahuje `14:00` ani `02:00`.

**Meze:** Hodnota `noc_tbr` je zadaná ručně; jiné karty a jejich podmínky test neověřuje. Vazba: bez CALC karty (přijatá reference vzorců CALC kartu nemá; případ pracuje s časy dávek bazálu, ne s měřeními glykémie).

<a id="symbol-83913782be0e4530"></a>
#### 9. Spánek noci končící dnem D se páruje s ranní glykémií téhož dne

**ID:** `SYMBOL-83913782be0e4530` · **Funkce:** `249–273` · **Původní název:** `test_r04_spanek_se_paruje_s_ranem_dne_probuzeni`

**Příprava:** [`_resolved_sleep_by_date`](../backend/report-spanek-bb.md#symbol-d5299271308e4f51) nahrazena vnořenou [`test_r04_spanek_se_paruje_s_ranem_dne_probuzeni._fake`](#symbol-25e04f752d3b83a2) s délkami 5, 9, 5, 9, 5, 9 a 5 h pro 5.–11. 9. 2026. Ranní měření 6× po 5 min od 7:00 místního času s hodnotou rovnou délce spánku v hodinách (5,0 nebo 9,0 mmol/l), 12. 9. 7,0 mmol/l; [`calc_sleep_cgm_corr`](../backend/report-spanek-bb.md#symbol-3637d8030124d2a9) od 5. 9. do 12. 9. 2026.

**Požadovaný assert contract:** `available` je `True`, `r > 0.9`, první pár má datum `2026-09-05` a `morning_cgm == 5.0`.

**Meze:** Hodnoty glykémie jsou zvolené tak, aby kopírovaly délku spánku; jde o párování dnů, ne o klinickou souvislost. Docstring uvádí dřívější r ≈ −1. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md).

<a id="symbol-325499be18c7b12a"></a>
#### 10. Kroky se párují s průměrem CGM místního dne bez ručního měření 25,0 mmol/l

**ID:** `SYMBOL-325499be18c7b12a` · **Funkce:** `276–299` · **Původní název:** `test_r04_kroky_se_paruji_s_cgm_lokalniho_dne`

**Příprava:** `resolve_daily` služby priorit nahrazena vnořenou [`test_r04_kroky_se_paruji_s_cgm_lokalniho_dne._fake_resolve`](#symbol-55c5209e60b3f883) (kroky 1 000–5 000 ze zdroje `garmin` pro 10.–14. 9. 2026) a `primary_source` lambdou vracející `garmin`. Pro každý den měření v 0:30 místního času (10,0 + k mmol/l) a ve 12:00 (6,0 mmol/l) a ruční měření 25,0 mmol/l ve 13:00 se zdrojem `manual`; [`calculate_activity_cgm`](../backend/report-wearable-schema.md#symbol-203b392d8e2cd527) od 10. 9.

**Požadovaný assert contract:** Pro každý den `avg_cgm == round((10.0 + k + 6.0) / 2, 2)`.

**Meze:** Docstring: 0:30 místního času je v létě 22:30 UTC předchozího dne. Test nepřímo dokládá, že ruční měření do průměru nevstoupilo; konstanta `CGM_SENSOR_ONLY` z docstringu se zde nečetla. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-STEPS-CGM](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-7667b42c09e7fac8"></a>
#### 11. Dvanáct oken trendu jsou různé navazující kalendářní měsíce s očekávaným posledním měsícem

**ID:** `SYMBOL-7667b42c09e7fac8` · **Funkce:** `313–324` · **Dekorátor:** ř. 306–312 · **Původní název:** `test_r02_dvanact_ruznych_kalendarnich_mesicu`

**Příprava:** Parametrizace pěti dvojic (konec období v místní půlnoci, poslední měsíc): 1. 3. 2026 → únor 2026, 31. 1. 2026 → leden 2026, 1. 3. 2028 → únor 2028 (přestupný rok), 30. 3. 2026 → březen 2026 (po přechodu na letní čas) a 26. 10. 2026 → říjen 2026 (po přechodu na zimní čas); [`_calendar_month_windows`](../backend/report-trend-agp.md#symbol-51052510697b8ad7) s 12 okny.

**Požadovaný assert contract:** 12 různých dvojic (rok, měsíc), poslední je očekávaná. Konec okna je začátkem dalšího. Začátek okna je 1. den měsíce v 0:00 v zóně `REPORT_TZ`. Konec posledního okna nepřekročí konec období.

**Meze:** Třetí prvek okna (počet dní) test nekontroluje. Hodnota `REPORT_TZ` se zde nečetla. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-526459b0d66ce927"></a>
#### 12. Trend ke konci období 1. 3. 2026 má měsíce 2025-03 až 2026-02 bez opakování

**ID:** `SYMBOL-526459b0d66ce927` · **Funkce:** `327–335` · **Původní název:** `test_r02_trend_nema_mesic_dvakrat_ani_nevynecha`

**Příprava:** [`get_historical_trend`](../backend/report-trend-agp.md#symbol-6943c47fd6fc01d2) bez vložených měření, konec 1. 3. 2026 0:00 místního času.

**Požadovaný assert contract:** Měsíce v `monthly` jsou přesně `2025-03` až `2026-02` v tomto pořadí; poslední je `2026-02` s popiskem `2/26`.

**Meze:** Bez měření; hodnoty jednotlivých měsíců se nekontrolují. Docstring uvádí dřívější zdvojený prosinec a chybějící únor. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-922b011b306f01be"></a>
#### 13. Trend vidí staré měsíce ze zdroje Libre, i když hlavní okno má jen Dexcom

**ID:** `SYMBOL-922b011b306f01be` · **Funkce:** `342–364` · **Původní název:** `test_r01_trend_po_prechodu_libre_dexcom_vidi_stare_libre_mesice`

**Příprava:** Libre (`libre_api`) celé dny 120 a 90 dní zpět, 6,0 mmol/l po 5 min; Dexcom (`dexcom_share`) posledních 10 dní 7,0 mmol/l. [`_apply_cgm_sources`](../backend/report-cgm-vyber-a-pokryti.md#symbol-d4a85544d8a4e85a) pro hlavní okno 14 dní, potom [`get_historical_trend`](../backend/report-trend-agp.md#symbol-6943c47fd6fc01d2).

**Požadovaný assert contract:** Oba měsíce s daty Libre mají `has_data` `True`. Kontextová proměnná segmentů je po trendu tentýž objekt jako před ním.

**Meze:** Výběr zdroje v okně trendu dokládá jen příznak `has_data`; hodnoty měsíců se nekontrolují. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-7798eba5cb09016d"></a>
#### 14. Předchozí období jen s daty Libre je dostupné s průměrem 6,0 mmol/l

**ID:** `SYMBOL-7798eba5cb09016d` · **Funkce:** `367–377` · **Původní název:** `test_r01_predchozi_obdobi_z_libre_je_dostupne`

**Příprava:** Období 7 dní: předchozí období 6,0 mmol/l ze zdroje Libre, aktuální 7,0 mmol/l z Dexcomu; [`_apply_cgm_sources`](../backend/report-cgm-vyber-a-pokryti.md#symbol-d4a85544d8a4e85a) a [`_compute_prev_period_diff`](../backend/report-trend-agp.md#symbol-d5f58a6548279e34).

**Požadovaný assert contract:** `available` je `True` a `avg_cgm == 6.0`.

**Meze:** Další pole předchozího období se nekontrolují. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md).

<a id="symbol-251b40f8b11037ec"></a>
#### 15. Stejná řada v obou obdobích dá stejné TIR i `tbr1` a předchozí období má osobní škálu TIR

**ID:** `SYMBOL-251b40f8b11037ec` · **Funkce:** `384–401` · **Původní název:** `test_r09_stejna_data_v_obou_obdobich_davaji_stejna_cisla`

**Příprava:** Vzor deseti hodnot 2,8; 5,0; 6,0; 7,0; 8,5; 9,0; 11,0; 6,5; 5,5 a 4,0 mmol/l opakovaný po 5 min v předchozím i aktuálním 7denním období (vnořené lambdy); profil s cílem 3,8–7,8 mmol/l; [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 7 dní s trendem.

**Požadovaný assert contract:** `prev_period_diff.available` je `True`, `tir_pct` = `cgm.tir_percent`, `tbr1_pct` = `cgm.tbr1_percent` a `tir_scale.kind == "personal"`.

**Meze:** Konkrétní procenta test neuvádí, jen rovnost. Docstring uvádí dřívější rozdílné meze a 10 % hodnot pod 3,0 mmol/l; aserce porovnává `tbr1`, což je podle [reference předchozího období](../../technika/report-historicka-obdobi.md) kumulativní podíl pod 3,9 mmol/l (v této řadě je pod 3,9 i pod 3,0 mmol/l táž jediná hodnota 2,8 mmol/l z deseti). Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-5b4cf610d69aefa3"></a>
#### 16. AGP s předaným obdobím má nejvyšší p95 6,0 mmol/l a bez konce období vyhodí ValueError

**ID:** `SYMBOL-5b4cf610d69aefa3` · **Funkce:** `408–420` · **Původní název:** `test_r08_agp_s_obdobim_reportu_neobsahuje_dnesek`

**Příprava:** Období 7 dní s 6,0 mmol/l; dnešek (od konce období do teď) a den před obdobím s 15,0 mmol/l; [`get_agp_data_internal`](../backend/report-trend-agp.md#symbol-071368135e221d39) s `period_from` a `period_to`.

**Požadovaný assert contract:** Výsledek není prázdný a maximum `p95` je 6,0. Volání jen s `period_from` vyvolá `ValueError`.

**Meze:** Těsně po místní půlnoci je dnešní řada krátká nebo prázdná; test na to vlastní kontrolu nemá. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-AGP](../../technika/report-grafy.md).

<a id="symbol-31410122a366441f"></a>
#### 17. Profil věku 67 let má cíl TIR 70, cíl TBR `<1%` a skupinu `senior`

**ID:** `SYMBOL-31410122a366441f` · **Funkce:** `427–436` · **Původní název:** `test_r10_senior_67_let_cil_tir_70_hypo_pod_1`

**Příprava:** Profil s datem narození 1. 1. před 67 lety, bez měření; [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 14 dní.

**Požadovaný assert contract:** `user_profile.tir_goal == 70`, `tbr_goal == "<1%"` a `age_group == "senior"`.

**Meze:** Jedno datum narození; hranici 65 let test nezkouší. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-f4678480b68d19b5"></a>
#### 18. Wellness skóre za 7 dní s pokrytím 40 % se nevydá

**ID:** `SYMBOL-f4678480b68d19b5` · **Funkce:** `451–456` · **Původní název:** `test_r03_sedmidenni_report_s_pokrytim_40_je_unavailable`

**Příprava:** [`_wellness`](#symbol-377580743bc4999b) s `coverage_pct=40.0`.

**Požadovaný assert contract:** `unavailable` je `True`, `score == 0`, `unavailable_reason == "low_coverage"`, `coverage.min_coverage_pct == 70.0` a `coverage.min_measured_days == 5`.

**Meze:** Vstupy jsou parametry funkce, ne měření; TIR 90 % je zadané ručně. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-14f8c6934cb61b1e"></a>
#### 19. Pokrytí 95 % nemění skóre a minimum změřených dnů je 10 pro 14 dní a 21 pro 30 dní

**ID:** `SYMBOL-14f8c6934cb61b1e` · **Funkce:** `459–467` · **Původní název:** `test_r03_pokryti_95_beze_zmeny_a_bez_pokryti_jako_23_9`

**Příprava:** [`_wellness`](#symbol-377580743bc4999b) bez pokrytí a s `coverage_pct=95.0`; [`wellness_min_measured_days`](../backend/report-wellness.md#symbol-95502e008aa2727d) pro 14 a 30 dní; [`_wellness`](#symbol-377580743bc4999b) pro 30 dní s 20 změřenými dny.

**Požadovaný assert contract:** Skóre s 95 % se rovná skóre bez pokrytí a je kladné; `unavailable` není pravdivé. Minimum je 10 (14 dní) a 21 (30 dní). 30 dní s 20 změřenými dny při 95 % je `unavailable`.

**Meze:** Komentář: volání bez pokrytí odpovídá chování k 23. 9.; test to dokládá jen rovností skóre. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-26d4b36620c87f0d"></a>
#### 20. Report se 14 měřeními za 14 dní Wellness skóre nevydá

**ID:** `SYMBOL-26d4b36620c87f0d` · **Funkce:** `470–479` · **Původní název:** `test_r03_report_14_cteni_za_14_dni_nevyda_skore`

**Příprava:** Jedno měření 6,0 mmol/l denně v poledne místního času 1–14 dní zpět; [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 14 dní.

**Požadovaný assert contract:** `gbite_wellness.unavailable` je `True`, `score == 0` a důvod `low_coverage`.

**Meze:** Docstring uvádí pokrytí asi 0,3 % a dřívější výsledek 100/100; test hodnotu pokrytí nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-9bf26334321979f5"></a>
#### 21. Doba od podání k zotavení je 20, 25 a 25 min, podání po zotavení se vyřadí a optimum chybí

**ID:** `SYMBOL-9bf26334321979f5` · **Funkce:** `499–512` · **Původní název:** `test_r05_od_podani_k_zotaveni_spolecna_kotva_a_bez_optima`

**Příprava:** [`_compute_rescue_efficacy`](../backend/report-rescue.md#symbol-0de77c3f746c175d) se čtyřmi epizodami z [`_hypo_rescue`](#symbol-38ac8d5d65f2ba7c): podání +25, +10, +5 a +30 min; zotavení od nadiru 25, 30, 20 a 10 min; nadir +20, +5, +10 a +10 min; 15, 10, 20 a 5 g.

**Požadovaný assert contract:** `recovery_from_rescue_min` v bodech `scatter` jsou 20, 25 a 25; `excluded_after_recovery == 1`; `optimal_recovery` i `optimal_amount` jsou `None`; `recovery_basis == "rescue_to_recovery"`.

**Meze:** Docstring odvozuje 20 min jako 45 − 25 a uvádí dřívějších 0 min. Nadir 3,1 mmol/l je v helperu pevný a výsledek ho nepoužívá v aserci. Vazba: [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md).

<a id="symbol-239e029b3974ff48"></a>
#### 22. Epizoda dostane posun nadiru 10 min a dobu zotavení 20 min

**ID:** `SYMBOL-239e029b3974ff48` · **Funkce:** `515–522` · **Původní název:** `test_r05_recovery_times_nesou_offset_nadiru`

**Příprava:** 7 měření po 5 min od 20. 9. 2026 10:00 UTC: 3,6; 3,4; 3,1; 3,3; 3,7; 4,2 a 4,5 mmol/l; epizoda se začátkem v 10:00 a trváním 20 min; [`_add_recovery_times`](../backend/report-epizody-zotaveni-frekvence.md#symbol-d3d589d35f83e7f3).

**Požadovaný assert contract:** `nadir_offset_min == 10.0` a `recovery_time_min == 20`.

**Meze:** Jedna epizoda; test dokládá jen dvě čísla, ne pravidlo zotavení obecně. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-855394f8ff933921"></a>
#### 23. Statistika zapojení nemá `burnout_risk` ani staré aliasy a jedna dávka z pera dá 1 den s dávkou ze 7

**ID:** `SYMBOL-855394f8ff933921` · **Funkce:** `529–547` · **Původní název:** `test_r07_bez_burnoutu_nove_klice_alias_a_lokalni_dny`

**Příprava:** Jedna dávka 4,0 U (rychlý inzulin, zdroj `novopen6`) 30 min po začátku 7denního období; [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 7 dní.

**Požadovaný assert contract:** V `engagement_stats` chybí `burnout_risk`, `days_with_zero_nfc` a `avg_nfc_scans_per_day`. `days_with_recorded_pen_dose == 1`, `days_without_recorded_pen_dose == 6` a součet je 7.

**Meze:** Název mluví o aliasech a místních dnech; test ověřuje nepřítomnost aliasů (komentář: odstraněny po B2) a jen to, že dávka v 0:30 dá jeden den, ne který. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-ENGAGEMENT-COUNTS](../../technika/report-zaznamy-a-porovnani-inzulinu.md).

<a id="symbol-af94b4e234c40948"></a>
#### 24. Jen jídla „nelze posoudit“ dají úspěšnost `None`, ne 0

**ID:** `SYMBOL-af94b4e234c40948` · **Funkce:** `559–572` · **Původní název:** `test_r18_jen_nelze_posoudit_je_nevyhodnoceno_ne_0`

**Příprava:** 3 h měření 6,0 mmol/l končící 12 h před koncem 14denního období, návrh bolusu 3,0 U a tři protokoly jídla s `success=None` ([`_protokol`](#symbol-c8bfaa73b1585daf)); [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 14 dní.

**Požadovaný assert contract:** V `bolus_assistant` chybí `success_rate_pct`; `meal_success_rate_pct` je `None`; `meals_not_assessable == 3` a `meals_evaluated == 0`.

**Meze:** Jeden návrh bolusu; ostatní pole sekce se nekontrolují. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-ASSISTANT-SUMMARY](../../technika/report-asistent-a-zdroje-vyzivy.md).

<a id="symbol-cce53e7dc3354ea1"></a>
#### 25. Úspěšnost jídel je 66,7 % z vyhodnocených jídel v období

**ID:** `SYMBOL-cce53e7dc3354ea1` · **Funkce:** `575–589` · **Původní název:** `test_r18_jmenovatel_jen_vyhodnocena_a_jen_obdobi`

**Příprava:** V období protokoly 2 úspěchy, 1 neúspěch a 2× `None` ([`_protokol`](#symbol-c8bfaa73b1585daf)); jeden úspěch 10 min po konci období; [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 14 dní.

**Požadovaný assert contract:** `meal_success_rate_pct == 66.7`, `meal_success_scope == "evaluated_meals_in_period"` a (vyhodnocená, úspěšná, nelze posoudit) = (3, 2, 2).

**Meze:** Docstring uvádí dřívějších 50 %. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-ASSISTANT-SUMMARY](../../technika/report-asistent-a-zdroje-vyzivy.md).

<a id="symbol-ab7cbd1cfd062386"></a>
#### 26. Do srovnání jídel vstoupí jen jídlo s pokrytím CGM 95 %, ne 30 %

**ID:** `SYMBOL-ab7cbd1cfd062386` · **Funkce:** `596–613` · **Původní název:** `test_c13_srovnani_jidel_jen_s_pokrytim`

**Příprava:** Po dvou jídlech `Kaše` (pokrytí 95 %, AUC 300) a `Pizza` (pokrytí 30 %, AUC 50) 2–3 dny a 5 h před dnešní místní půlnocí, každé s `MealResponse` (vrchol 9,0 mmol/l, čistá odezva); [`_calc_meal_aggregates`](../backend/report-korekce-jidla-bloky.md#symbol-a7921d678727ce7d).

**Požadovaný assert contract:** Jména agregátů jsou jen `["Kaše"]`.

**Meze:** Komentář uvádí práh pokrytí 70 %; test zkouší jen 95 a 30 %. Jednotka AUC se zde nečetla. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-MEAL-RANKING](../../technika/report-korekce-a-jidla.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-vypocty-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_vypocty_2026_09_2x.py` · **Umístění:** `1–613` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring jmenuje nálezy C07, C11, C12, R01–R10, R17/R18 a C13 a uvádí, že testy byly ověřené během proti původnímu `routers/export_report.py`; je to tvrzení autora testu, ne zde provedený běh. Vlastní případ k R17 modul nemá. Importuje modely `BolusSuggestion`, `GlucoseReading`, `InsulinDose`, `MealEvent`, `MealProtocol`, `MealResponse` a `UserProfile` a `routers.export_report` jako `er`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark`; Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Jeden případ má parametrizaci (5 instancí).

<a id="symbol-e868a2baec972a50"></a>
#### `_r`

**ID:** `SYMBOL-e868a2baec972a50` · **Umístění:** `42–43` · **Role:** pomocná definice

Vstupy: čas a hodnota (mmol/l). Vrátí `SimpleNamespace` s `timestamp` a `value`. Podle výskytu jména ve zdroji ho používá 6 z 26 případů modulu (č. 2, 3, 4, 5, 6, 22); dále helpery [`_den_bez_rana`](#symbol-66357f0f9bc78c83).

<a id="symbol-dbab2d6d93469ba7"></a>
#### `_local`

**ID:** `SYMBOL-dbab2d6d93469ba7` · **Umístění:** `46–48` · **Role:** pomocná definice

Vstupy: rok, měsíc, den, hodina a minuta (výchozí 0). Vrátí čas se zónou `er.REPORT_TZ`; docstring: pražský místní čas. Podle výskytu jména ve zdroji ho používá 6 z 26 případů modulu (č. 4, 5, 6, 9, 10, 12); dále helpery [`_bazal`](#symbol-b1c1ca02886f50f0), [`_den_bez_rana`](#symbol-66357f0f9bc78c83), parametrizace případu č. 11 (dekorátor, ř. 307–311).

<a id="symbol-575d6b08fcd0b270"></a>
#### `_today_local_midnight`

**ID:** `SYMBOL-575d6b08fcd0b270` · **Umístění:** `51–52` · **Role:** pomocná definice

Bez vstupu. Vrátí dnešní půlnoc v zóně `er.REPORT_TZ`. Podle výskytu jména ve zdroji ho používá 4 z 26 případů modulu (č. 1, 13, 20, 26); dále helpery [`_period`](#symbol-318c920879835c08).

<a id="symbol-318c920879835c08"></a>
#### `_period`

**ID:** `SYMBOL-318c920879835c08` · **Umístění:** `55–58` · **Role:** pomocná definice

Vstup: počet dní. Vrátí začátek období z [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) pro dnešní místní půlnoc a tutéž půlnoc v UTC; docstring: přesně jako jádro reportu. Podle výskytu jména ve zdroji ho používá 7 z 26 případů modulu (č. 13, 14, 15, 16, 23, 24, 25).

<a id="symbol-acc2021e39819f7f"></a>
#### `_add_cgm`

**ID:** `SYMBOL-acc2021e39819f7f` · **Umístění:** `61–69` · **Role:** pomocná definice

Vstupy: `db`, id uživatele, dvojice (čas, hodnota v mmol/l), zdroj (výchozí `dexcom_share`) a předpona klíče. Hromadně vloží `GlucoseReading` bez kalibrace a nesmazané s klíčem idempotence `v3a-…` a provede `flush`; při prázdném seznamu jen `flush`. Podle výskytu jména ve zdroji ho používá 10 z 26 případů modulu (č. 1, 9, 10, 13, 14, 15, 16, 20, 24, 25).

<a id="symbol-6f7c4c3793a0b0a2"></a>
#### `_series`

**ID:** `SYMBOL-6f7c4c3793a0b0a2` · **Umístění:** `72–79` · **Role:** pomocná definice

Vstupy: začátek, konec, hodnota a krok v minutách (výchozí 5). Vrátí dvojice (čas, hodnota) v polouzavřeném intervalu od začátku do konce; hodnota je číslo, nebo funkce pořadí. Podle výskytu jména ve zdroji ho používá 7 z 26 případů modulu (č. 1, 13, 14, 15, 16, 24, 25); dále helpery [`_den_bez_rana`](#symbol-66357f0f9bc78c83).

<a id="symbol-410d937f2d0707af"></a>
#### `_cisty_kontext_cgm`

**ID:** `SYMBOL-410d937f2d0707af` · **Umístění:** `83–90` · **Role:** pomocná definice

Fixture s `autouse=True` (dekorátor ř. 82): před testem nastaví `_cgm_primary_var` a `_cgm_segments_var` na `None` a `_report_tz_var` na `REPORT_TZ`, po testu první dvě znovu na `None`. Docstring: kontextové proměnné výběru CGM jsou modulové. Případy ji jménem nežádají; jako autouse fixture modulu platí pro testy celého souboru.

<a id="symbol-66357f0f9bc78c83"></a>
#### `_den_bez_rana`

**ID:** `SYMBOL-66357f0f9bc78c83` · **Umístění:** `162–165` · **Role:** pomocná definice

Vstupy: datum a hodnota (výchozí 6,0 mmol/l). Vrátí řádky [`_r`](#symbol-e868a2baec972a50) po 5 min od 12:00 místního času na 18 h, tedy do 6:00 dalšího dne; blok Ráno 6–12 h vynechá. Podle výskytu jména ve zdroji ho používá 3 z 26 případů modulu (č. 4, 5, 6).

<a id="symbol-b1c1ca02886f50f0"></a>
#### `_bazal`

**ID:** `SYMBOL-b1c1ca02886f50f0` · **Umístění:** `213–219` · **Role:** pomocná definice

Vstup: dvojice (hodina, minuta). Pro k-tou dvojici vytvoří dávku 10,0 U v daný místní čas dne 1. 9. 2026 + k dní, převedenou do UTC. Podle výskytu jména ve zdroji ho používá 2 z 26 případů modulu (č. 7, 8).

<a id="symbol-377580743bc4999b"></a>
#### `_wellness`

**ID:** `SYMBOL-377580743bc4999b` · **Umístění:** `443–448` · **Role:** pomocná definice

Vstupy: přepisy parametrů. Zavolá [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b) s výchozími hodnotami TIR 90 %, 7 dní, bez hypoglykemických epizod, bez údajů Oura (`oura_state` `not_used`), 500 měření a 7 změřených dnů. Podle výskytu jména ve zdroji ho používá 2 z 26 případů modulu (č. 18, 19).

<a id="symbol-38ac8d5d65f2ba7c"></a>
#### `_hypo_rescue`

**ID:** `SYMBOL-38ac8d5d65f2ba7c` · **Umístění:** `486–496` · **Role:** pomocná definice

Vstupy: posun podání, zotavení od nadiru a posun nadiru (min) a gramy. Vrátí slovník epizody s rescue: `zotaveni_min` = posun nadiru + zotavení od nadiru, `recovery_time_min` = zotavení od nadiru, `rescue_amount_raw` = gramy / 5 v kostkách, sacharóza a nadir 3,1 mmol/l. Komentář (D1-1, 3. 10. 2026): R05 čte jen `zotaveni_min`. Podle výskytu jména ve zdroji ho používá 1 z 26 případů modulu (č. 21).

<a id="symbol-c8bfaa73b1585daf"></a>
#### `_protokol`

**ID:** `SYMBOL-c8bfaa73b1585daf` · **Umístění:** `554–556` · **Role:** pomocná definice

Vstupy: id uživatele, čas a výsledek. Vrátí `MealProtocol` s `outcome_evaluated=True`, zadaným `success` a časem vytvoření i změny. Podle výskytu jména ve zdroji ho používá 2 z 26 případů modulu (č. 24, 25).

## Modul 3: `test_report_xss_2026_07.py`

**Zdroj:** `backend/tests/test_report_xss_2026_07.py`

Serverový modul B8 (AUDIT-CODEX-2, 2026-07) hlídá escapování uživatelských textů ve veřejném HTML reportu: funkci [`_esc`](../backend/report-vstupy.md#symbol-57dac1454d37803a) s payloadem s uvozovkou a textovou přítomnost escapovaných interpolací v souboru `routers/report_html.py`. Podle docstringu se poznámka k rescue dříve vkládala do atributu `title` jen se strháním značek, bez escapování uvozovek. Plný render [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) modul nespouští. Modul přepisuje fixture [`setup_schema`](#symbol-c2e8c671413a50fc). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní. Soukromí se týká jen escapování textů veřejného reportu; přístup k reportu modul neověřuje.

### Dohledatelné test cases

<a id="symbol-66ee61905aa233dc"></a>
#### 1. Po `_esc` nemá text syrovou uvozovku a v atributu `title` složeném testem nepřidá `onmouseover`

**ID:** `SYMBOL-66ee61905aa233dc` · **Funkce:** `41–53` · **Původní název:** `test_esc_double_quote_cannot_break_out_of_title`

**Příprava:** Payload s uvozovkou a atributem `onmouseover` (zdroj ř. 43); [`_esc`](../backend/report-vstupy.md#symbol-57dac1454d37803a).

**Požadovaný assert contract:** Výstup nemá syrovou uvozovku a obsahuje `&quot;`. V řetězci `<span title="…">` s výstupem není `onmouseover="alert(1)"` a jsou v něm právě 2 uvozovky.

**Meze:** Atribut skládá test f-řetězcem, ne renderer reportu. Vazba: bez CALC karty (případ kontroluje escapování textu, ne glykemické hodnoty).

<a id="symbol-d3104bdb54c8e85f"></a>
#### 2. `_esc` převede značky, ampersand a apostrof na entity

**ID:** `SYMBOL-d3104bdb54c8e85f` · **Funkce:** `56–59` · **Původní název:** `test_esc_escapes_tags_ampersand_and_apostrophe`

**Příprava:** Tři pevné vstupy.

**Požadovaný assert contract:** `<script>alert(1)</script>` → `&lt;script&gt;alert(1)&lt;/script&gt;`, `Rice & Chicken` → `Rice &amp; Chicken` a `O'Brien` → `O&#x27;Brien`.

**Meze:** Jen tři vstupy. Vazba: bez CALC karty (případ kontroluje escapování textu, ne glykemické hodnoty).

<a id="symbol-d3abf1f45638c469"></a>
#### 3. `_esc(None)` vrátí prázdný řetězec

**ID:** `SYMBOL-d3abf1f45638c469` · **Funkce:** `62–63` · **Původní název:** `test_esc_none_is_empty_string`

**Příprava:** Vstup `None`.

**Požadovaný assert contract:** `_esc(None) == ""`.

**Meze:** Jiné typy vstupu se nezkoušejí. Vazba: bez CALC karty (případ kontroluje escapování textu, ne glykemické hodnoty).

<a id="symbol-5efa0772a17ac2a8"></a>
#### 4. Zdroj routeru vkládá poznámku do `title` přes `_esc` a syrovou variantu nemá

**ID:** `SYMBOL-5efa0772a17ac2a8` · **Funkce:** `68–73` · **Původní název:** `test_rescue_note_title_routes_through_esc`

**Příprava:** Text souboru `routers/report_html.py` z [`_source`](#symbol-aec80384988f34f9).

**Požadovaný assert contract:** Text neobsahuje `title="{note[:80]}"` a obsahuje `title="{_esc(note[:80])}"`.

**Meze:** Textová kontrola zdroje, ne běh rendereru; jiné místo vložení poznámky by test nezachytil. Vazba: bez CALC karty (případ kontroluje escapování textu, ne glykemické hodnoty).

<a id="symbol-9d2dcda4057dde03"></a>
#### 5. Zdroj routeru obsahuje `import html`

**ID:** `SYMBOL-9d2dcda4057dde03` · **Funkce:** `76–77` · **Původní název:** `test_import_html_present`

**Příprava:** Text z [`_source`](#symbol-aec80384988f34f9).

**Požadovaný assert contract:** `"import html" in _source()`.

**Meze:** Přítomnost řetězce; použití modulu `html` v `_esc` test nedokládá. Vazba: bez CALC karty (případ kontroluje escapování textu, ne glykemické hodnoty).

<a id="symbol-a26b253ab4e728ae"></a>
#### 6. Zdroj routeru nemá čtyři syrové interpolace jmen jídel a má osm escapovaných výrazů

**ID:** `SYMBOL-a26b253ab4e728ae` · **Funkce:** `80–96` · **Původní název:** `test_meal_and_category_names_are_escaped`

**Příprava:** Text z [`_source`](#symbol-aec80384988f34f9).

**Požadovaný assert contract:** Neobsahuje `{e["meal_name"]}`, `{a["meal_name"]}`, `{m["meal_name"]}` ani `{b["meal"]}`. Obsahuje `{_esc(e["meal_name"])}`, `{_esc(a["meal_name"])}`, `{_esc(m["meal_name"])}`, `{_esc(b["meal"])}`, `{_esc(_best_icr["meal_name"])}`, `{_esc(_worst_icr["meal_name"])}`, `_esc(_top_tar_contributor["meal_name"])` a `_esc(c.get("category"`.

**Meze:** Textová kontrola zdroje. Docstring modulu mluví o escapování všech uživatelských textů; test kontroluje jen vyjmenované výrazy. Vazba: bez CALC karty (případ kontroluje escapování textu, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-xss-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_xss_2026_07.py` · **Umístění:** `1–96` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje stored-XSS přes poznámku k rescue ve veřejném HTML reportu, opravu přes `_esc()` (`html.escape` s `quote=True`) a dvě části modulu: render `_esc()` a zdrojový guard. Doporučuje běh bez PostgreSQL s `--noconftest`; je to projektový pokyn. Importuje `routers.report_html` jako modul a z něj `_esc`. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-c2e8c671413a50fc"></a>
#### `setup_schema`

**ID:** `SYMBOL-c2e8c671413a50fc` · **Umístění:** `30–32` · **Role:** pomocná definice

Fixture se `scope="session"` (dekorátor ř. 29), jen `yield`. Podle komentáře a docstringu přepisuje stejnojmennou fixture z `conftest.py`, aby modul nepotřeboval DB; `conftest.py` se nečetl. Případy ji jménem nežádají.

<a id="symbol-aec80384988f34f9"></a>
#### `_source`

**ID:** `SYMBOL-aec80384988f34f9` · **Umístění:** `35–36` · **Role:** pomocná definice

Bez vstupu. Vrátí text souboru modulu `routers.report_html` v UTF-8. Podle výskytu jména ve zdroji ho používá 3 z 6 případů modulu (č. 4, 5, 6).

## Modul 4: `test_t1d_soukromi_potvrzeno_2026_09_29.py`

**Zdroj:** `backend/tests/test_t1d_soukromi_potvrzeno_2026_09_29.py`

Serverový modul T1-29 / O14 A (29. 9. 2026) hlídá stav revize soukromí na dohledu podle počtu skutečných pacientů: [`privacy_review_state`](../dohled/server-jadro.md#symbol-9310a30a875b17dc) a [`privacy_review_fields`](../dohled/server-jadro.md#symbol-2ba91109792edf8e) ze služby `admin_dashboard_service`. Při importu nastaví přes `os.environ.setdefault` testovací `DATABASE_URL` a `JWT_SECRET_KEY` (jen pokud v prostředí chybí); hodnoty se neopisují. Případy jsou synchronní a jménem žádají jen vestavěnou fixture `monkeypatch`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Soukromí se týká hranice, od které dohled žádá revizi soukromí, a toho, že pole přehledu nemají pět vyjmenovaných identifikačních klíčů. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-026a202fcfd0f3fc"></a>
#### 1. Výchozí potvrzení revize soukromí v kódu je prázdné

**ID:** `SYMBOL-026a202fcfd0f3fc` · **Funkce:** `28–34` · **Zmrazený rozsah (historie):** `28–32` · **Původní název:** `test_potvrzeni_majitele_je_v_kodu_s_datem_a_odkazem`

**Příprava:** Konstanty `PRIVACY_REVIEW_CONFIRMED_FOR`, `PRIVACY_REVIEW_CONFIRMED_ON` a `PRIVACY_REVIEW_CONFIRMED_REF` služby.

**Požadovaný assert contract:** `PRIVACY_REVIEW_CONFIRMED_FOR == 0` a obě další konstanty jsou prázdné řetězce.

**Meze:** Platí kód: název případu a docstring modulu (ř. 5) mluví o potvrzení zapsaném v kódu; docstring případu (VV-S4, 29. 10. 2026) i aserce vyžadují prázdné výchozí hodnoty a potvrzení má přijít z konfigurace. Konfigurace se zde nečetla. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-c1e3b5ce2047e631"></a>
#### 2. 2 pacienti s potvrzením pro 2 dají `not_required`

**ID:** `SYMBOL-c1e3b5ce2047e631` · **Funkce:** `37–39` · **Zmrazený rozsah (historie):** `35–38` · **Původní název:** `test_dva_pacienti_s_potvrzenim_nejsou_required`

**Příprava:** [`privacy_review_state`](../dohled/server-jadro.md#symbol-9310a30a875b17dc) s počtem 2 a `confirmed_for=2`.

**Požadovaný assert contract:** Výsledek `not_required`.

**Meze:** Docstring uvádí dřívější `required`. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-15ef2a3852d53b05"></a>
#### 3. 3 a 17 pacientů dají `required`, 3 i s potvrzením pro 2

**ID:** `SYMBOL-15ef2a3852d53b05` · **Funkce:** `42–45` · **Zmrazený rozsah (historie):** `41–44` · **Původní název:** `test_treti_pacient_banner_vrati`

**Příprava:** Tři volání [`privacy_review_state`](../dohled/server-jadro.md#symbol-9310a30a875b17dc).

**Požadovaný assert contract:** (3) → `required`, (3, `confirmed_for=2`) → `required` a (17) → `required`.

**Meze:** Banner samotný se neověřuje, jen návratová hodnota. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-1de9cf62f5420890"></a>
#### 4. Bez potvrzení dá 1 pacient `not_required` a 2 pacienti `required`

**ID:** `SYMBOL-1de9cf62f5420890` · **Funkce:** `48–50` · **Zmrazený rozsah (historie):** `47–49` · **Původní název:** `test_bez_potvrzeni_plati_puvodni_hranice_jeden_pacient`

**Příprava:** `confirmed_for=None`.

**Požadovaný assert contract:** (1) → `not_required` a (2) → `required`.

**Meze:** Jen dva počty. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-4a42efc182c22528"></a>
#### 5. Potvrzení pro 0 pacientů ponechá hranici 1 pacienta

**ID:** `SYMBOL-4a42efc182c22528` · **Funkce:** `53–57` · **Zmrazený rozsah (historie):** `52–56` · **Původní název:** `test_potvrzeni_nemuze_hranici_snizit`

**Příprava:** `confirmed_for=0`.

**Požadovaný assert contract:** (1, 0) → `not_required` a (2, 0) → `required`.

**Meze:** Docstring mluví obecně o potvrzení pro méně pacientů; test zkouší jen hodnotu 0. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-d8ad086f247fbc9c"></a>
#### 6. Neznámý počet pacientů dá `unknown`

**ID:** `SYMBOL-d8ad086f247fbc9c` · **Funkce:** `60–61` · **Zmrazený rozsah (historie):** `59–60` · **Původní název:** `test_neznamy_pocet_zustava_unknown`

**Příprava:** Počet `None`.

**Požadovaný assert contract:** Výsledek `unknown`.

**Meze:** Jen vstup `None`. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

<a id="symbol-12b84f12aed80005"></a>
#### 7. Pole přehledu nesou potvrzení z nastavení a nemají pět vyjmenovaných identifikačních klíčů

**ID:** `SYMBOL-12b84f12aed80005` · **Funkce:** `64–88` · **Zmrazený rozsah (historie):** `63–80` · **Původní název:** `test_overview_pole_jsou_aditivni_a_nesou_potvrzeni`

**Příprava:** `monkeypatch` nastaví v `config.settings` potvrzení pro 2 pacienty, datum `2026-09-29` a text odkazu se značkou `O14`; [`privacy_review_fields`](../dohled/server-jadro.md#symbol-2ba91109792edf8e) pro 2, 3 a `None`.

**Požadovaný assert contract:** Pro 2: `review` `not_required`, `real_patients` 2, `review_limit` 2, `review_confirmed_for` 2, `review_confirmed_on` `2026-09-29` a `review_confirmed_ref` obsahuje `O14`; žádný klíč není `user_id`, `email`, `label`, `name` ani `users`. Pro 3: `required` a 3 pacienti. Pro `None`: `unknown` a `real_patients` `None`.

**Meze:** Název mluví o aditivních polích; úplnou množinu klíčů ani dřívější klíče test nekontroluje. Kontrola identifikátorů platí jen pro pět jmen klíčů a jen pro vstup 2, ne pro hodnoty. Vazba: [CALC-DASHBOARD-SERVER-PRIVACY](../../technika/dohled-server-jadro.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-t1d-soukromi-potvrzeno-2026-09-29"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_t1d_soukromi_potvrzeno_2026_09_29.py` · **Umístění:** `1–93` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje rozhodnutí majitele z 29. 9. 2026 (O14 A), pět zamykaných bodů a příkaz pro běh se sandboxovou PostgreSQL; je to projektový pokyn. Rozpor docstringu a případu 1 je popsaný u případu 1. Přímou citaci z docstringu stránka neopakuje. Při importu nastaví `DATABASE_URL` a `JWT_SECRET_KEY` přes `os.environ.setdefault` (ř. 21–23, hodnoty se neopisují) a importuje `services.admin_dashboard_service` jako `ads`. Nemá `pytestmark` ani asynchronní případy.

## Modul 5: `test_u15_export_neoverene_soubory_2026_10_19.py`

**Zdroj:** `backend/tests/test_u15_export_neoverene_soubory_2026_10_19.py`

Serverový modul U15 (19. 10. 2026) hlídá export vlastních dat (GDPR) ve službě [`DataSubjectService`](../backend/vlastni-data.md#symbol-9a29688e8ad8a79c): nečitelná složka, nečitelný kořen ani soubor, který nejde ověřit nebo otevřít, nesmí z exportu zmizet bez záznamu. Volá [`export_all_zip`](../backend/vlastni-data.md#symbol-d20b2121761d7da7) a [`export_all_json`](../backend/vlastni-data.md#symbol-34c1316fcd46aca8) nad dočasným adresářem s jednou fotkou a jedním dokumentem v podsložce `medical_docs`; zápis tabulek a auditu nahrazuje helper [`_sluzba`](#symbol-6ce406433494c555). Souborovou část exportu popisují přijaté reference [`_list_user_files_s_neoverenymi`](../backend/vlastni-data.md#symbol-6105e81b35229324) a [`_add_user_files_s_neoverenymi`](../backend/vlastni-data.md#symbol-e4ff0e1a60453825). Chyby práv simuluje náhradou `os.scandir`, `os.stat` a `open`, ne skutečnými právy souborů. Jménem žádá vlastní fixture [`up`](#symbol-8686da2d91e4bc91) a [`spion`](#symbol-60b1eccfa5172690) a vestavěné `tmp_path` a `monkeypatch`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní; asynchronní export spouštějí helpery přes `asyncio.run`. Atrapa uživatele má syntetický e-mail; hodnota se neopisuje. Soukromí: modul dokládá, že export uvede nečitelné části v manifestu, souhrnu a v některých případech v auditu a logu; obsah exportovaných tabulek ani oprávnění k exportu neověřuje.

### Dohledatelné test cases

<a id="symbol-0ee72b0fc550bc66"></a>
#### 1. Čitelný export ZIP obsahuje oba soubory a hlásí se jako kompletní

**ID:** `SYMBOL-0ee72b0fc550bc66` · **Funkce:** `154–163` · **Původní název:** `test_u15_kompletni_export_hlasi_kompletni_2026_10_19`

**Příprava:** [`up`](#symbol-8686da2d91e4bc91), [`spion`](#symbol-60b1eccfa5172690) a [`_export_zip`](#symbol-841e99a6db3a3e5c) nad [`_sluzba`](#symbol-6ce406433494c555).

**Požadovaný assert contract:** Jména v ZIP obsahují `files/foto.jpg` a `files/medical_docs/zprava.pdf`. Manifest: `files_complete` `True`, `files_unverifiable == []` a `notes` bez `POZOR`. Souhrn: `files == 2` a `files_unverifiable == 0`. První audit: `files_unverifiable == 0`. Špión nemá událost `data.export_files_unverifiable`.

**Meze:** Tabulky jsou prázdné atrapy; obsah souborů v ZIP se nekontroluje. Vazba: bez CALC karty (případ kontroluje manifest a soubory exportu, ne glykemické hodnoty).

<a id="symbol-73de8d4f7160a394"></a>
#### 2. Nečitelná podsložka `medical_docs` je v manifestu ZIP, souhrnu, auditu i logu

**ID:** `SYMBOL-73de8d4f7160a394` · **Funkce:** `168–181` · **Původní název:** `test_u15_zip_necitelna_slozka_neni_ticho_2026_10_19`

**Příprava:** [`_nectena_slozka`](#symbol-d599e7040028f7ad) pro `medical_docs`; [`_export_zip`](#symbol-841e99a6db3a3e5c).

**Požadovaný assert contract:** `files/foto.jpg` je v ZIP. `files_complete` je `False`, `files_unverifiable == [{"path": "files/medical_docs", "error": "PermissionError"}]` a `notes` obsahuje `POZOR`. Souhrn i první audit mají `files_unverifiable == 1` a špión má událost `data.export_files_unverifiable`.

**Meze:** Chyba je simulovaná náhradou `os.scandir`; skutečná práva souborů se nezkoušejí. Vazba: bez CALC karty (případ kontroluje manifest a soubory exportu, ne glykemické hodnoty).

<a id="symbol-7a0b0a65edf7fce4"></a>
#### 3. Nečitelná podsložka je i v manifestu exportu JSON

**ID:** `SYMBOL-7a0b0a65edf7fce4` · **Funkce:** `184–191` · **Původní název:** `test_u15_json_necitelna_slozka_neni_ticho_2026_10_19`

**Příprava:** [`_nectena_slozka`](#symbol-d599e7040028f7ad) pro `medical_docs`; [`_export_json`](#symbol-aa5080b9e41a90e3).

**Požadovaný assert contract:** Cesty v `manifest.files` jsou jen `files/foto.jpg`; `files_complete` je `False`; první položka `files_unverifiable` má cestu `files/medical_docs`; souhrn `files_unverifiable == 1`.

**Meze:** Audit ani log se v tomto případu nekontrolují. Vazba: bez CALC karty (případ kontroluje manifest a soubory exportu, ne glykemické hodnoty).

<a id="symbol-a0a95a24c6e57dce"></a>
#### 4. Soubor s nečitelným `stat` chybí v ZIP a je v seznamu neověřených

**ID:** `SYMBOL-a0a95a24c6e57dce` · **Funkce:** `196–205` · **Původní název:** `test_u15_neovereny_soubor_neni_ticho_2026_10_19`

**Příprava:** [`_necteny_stat`](#symbol-03129cae5809e075) pro `foto.jpg`; [`_export_zip`](#symbol-841e99a6db3a3e5c).

**Požadovaný assert contract:** `files/foto.jpg` není v ZIP a `files/medical_docs/zprava.pdf` je. `files_unverifiable == [{"path": "files/foto.jpg", "error": "PermissionError"}]`.

**Meze:** `files_complete`, souhrn ani audit se zde nekontrolují. Vazba: bez CALC karty (případ kontroluje manifest a soubory exportu, ne glykemické hodnoty).

<a id="symbol-6a4fa050b6931af5"></a>
#### 5. Nečitelný kořen uživatele dá v JSON prázdný seznam souborů a neověřený kořen `files/`

**ID:** `SYMBOL-6a4fa050b6931af5` · **Funkce:** `210–219` · **Původní název:** `test_u15_neovereny_koren_neni_prazdny_export_2026_10_19`

**Příprava:** [`_necteny_stat`](#symbol-03129cae5809e075) pro adresář uživatele 4343; [`_export_json`](#symbol-aa5080b9e41a90e3).

**Požadovaný assert contract:** `files == []`, `files_complete` je `False`, `files_unverifiable == [{"path": "files/", "error": "PermissionError"}]` a souhrn `files_unverifiable == 1`.

**Meze:** Jen formát JSON. Vazba: bez CALC karty (případ kontroluje manifest a soubory exportu, ne glykemické hodnoty).

<a id="symbol-2a32148cbd399cdf"></a>
#### 6. Neexistující adresář uploadů dá kompletní export JSON bez souborů

**ID:** `SYMBOL-2a32148cbd399cdf` · **Funkce:** `222–226` · **Původní název:** `test_u15_chybejici_adresar_je_kompletni_2026_10_19`

**Příprava:** `dss.settings.upload_dir` nastaven na neexistující podadresář `tmp_path`; fixture [`up`](#symbol-8686da2d91e4bc91) se nepoužije; [`_export_json`](#symbol-aa5080b9e41a90e3).

**Požadovaný assert contract:** `files == []` a `files_complete` je `True`.

**Meze:** Přesměrování `tempfile` z fixture [`up`](#symbol-8686da2d91e4bc91) tu chybí; kam se zapíše dočasný soubor exportu, test neřeší (helper ho po čtení smaže). Souhrn se nekontroluje. Vazba: bez CALC karty (případ kontroluje manifest a soubory exportu, ne glykemické hodnoty).

<a id="symbol-2f3992b4732564fa"></a>
#### 7. Soubor, který nejde otevřít, ZIP export neshodí a je v seznamu neověřených

**ID:** `SYMBOL-2f3992b4732564fa` · **Funkce:** `231–248` · **Původní název:** `test_u15_neotevritelny_soubor_neshodi_export_2026_10_19`

**Příprava:** Vnořená [`test_u15_neotevritelny_soubor_neshodi_export_2026_10_19._open`](#symbol-eb49dfa0a5def8ac) nahradí `open` v modulu služby (`raising=False`) a pro `zprava.pdf` vyhodí `PermissionError`; [`_export_zip`](#symbol-841e99a6db3a3e5c).

**Požadovaný assert contract:** `files/foto.jpg` je v ZIP; `files_unverifiable == [{"path": "files/medical_docs/zprava.pdf", "error": "PermissionError"}]`; souhrn `files == 1` a `files_unverifiable == 1`.

**Meze:** Nahrazuje se jen jméno `open` v modulu služby; otevření jinou cestou by test nezachytil. Vazba: bez CALC karty (případ kontroluje manifest a soubory exportu, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u15-export-neoverene-soubory-2026-10-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u15_export_neoverene_soubory_2026_10_19.py` · **Umístění:** `1–248` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje stav před 19. 10. 2026 (čtyři tiché výpadky A–D), opravu po vzoru výmazu účtu ([`_stav_cesty`](../backend/vlastni-data.md#symbol-e32a09aebebe4420)) a tvar manifestu: `files_complete`, `files_unverifiable`, poznámka, počet v souhrnu a v auditu a chyba `data.export_files_unverifiable` v logu. Importuje `services.data_subject_service` jako `dss`. Konstanta `UID` (4343) nemá vlastní identitu. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-4b0ec38553a3bb35"></a>
#### `_SpionLogu`

**ID:** `SYMBOL-4b0ec38553a3bb35` · **Umístění:** `36–53` · **Role:** pomocná definice

Atrapa loggeru: volání `error` a `exception` sbírá jako dvojice (událost, kontext), `warning` a `info` ignoruje. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`spion`](#symbol-60b1eccfa5172690).

<a id="symbol-1d5be15c1039da2a"></a>
#### `_SpionLogu.__init__`

**ID:** `SYMBOL-1d5be15c1039da2a` · **Umístění:** `37–38` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-4b0ec38553a3bb35)

Založí prázdný seznam `errory`.

<a id="symbol-a33508a45f625a6e"></a>
#### `_SpionLogu.error`

**ID:** `SYMBOL-a33508a45f625a6e` · **Umístění:** `40–41` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-4b0ec38553a3bb35)

Vstupy: událost a klíčové argumenty. Přidá dvojici do `errory`.

<a id="symbol-c1281a3aa02e74af"></a>
#### `_SpionLogu.exception`

**ID:** `SYMBOL-c1281a3aa02e74af` · **Umístění:** `43–44` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-4b0ec38553a3bb35)

Stejně jako `error` přidá dvojici do `errory`.

<a id="symbol-42b8c925b6ecee47"></a>
#### `_SpionLogu.warning`

**ID:** `SYMBOL-42b8c925b6ecee47` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-4b0ec38553a3bb35)

Ignoruje argumenty a vrátí `None`.

<a id="symbol-71a2f280d64f57ab"></a>
#### `_SpionLogu.info`

**ID:** `SYMBOL-71a2f280d64f57ab` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-4b0ec38553a3bb35)

Ignoruje argumenty a vrátí `None`.

<a id="symbol-d35c56a8dc4d50ff"></a>
#### `_SpionLogu.udalosti`

**ID:** `SYMBOL-d35c56a8dc4d50ff` · **Umístění:** `52–53` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-4b0ec38553a3bb35)

Vrátí seznam jmen zachycených událostí.

<a id="symbol-8686da2d91e4bc91"></a>
#### `up`

**ID:** `SYMBOL-8686da2d91e4bc91` · **Umístění:** `57–65` · **Role:** pomocná definice

Fixture (dekorátor ř. 56) se vstupy `tmp_path` a `monkeypatch`: vytvoří `uploads/4343/foto.jpg` a `uploads/4343/medical_docs/zprava.pdf`, nastaví `dss.settings.upload_dir` na `uploads` a `dss.tempfile.tempdir` na `tmp_path` (komentář: export ZIP jde do dočasného adresáře testu). Vrátí cestu `uploads`. Jménem ji žádají případy 1–5 a 7.

<a id="symbol-60b1eccfa5172690"></a>
#### `spion`

**ID:** `SYMBOL-60b1eccfa5172690` · **Umístění:** `69–72` · **Role:** pomocná definice

Fixture (dekorátor ř. 68) se vstupem `monkeypatch`: nahradí `dss.logger` novým [`_SpionLogu`](#symbol-4b0ec38553a3bb35) a vrátí ho. Jménem ji žádají případy 1–7.

<a id="symbol-6ce406433494c555"></a>
#### `_sluzba`

**ID:** `SYMBOL-6ce406433494c555` · **Umístění:** `75–94` · **Role:** pomocná definice

Vstup: seznam auditů. Docstring: služba bez DB, tabulky prázdné. Vytvoří `DataSubjectService` bez konstruktoru a na instanci naváže tři vnořené náhrady za [`_write_table_entry`](../backend/vlastni-data.md#symbol-d5302325f78641ac), [`_write_table_rows`](../backend/vlastni-data.md#symbol-d542021d91e30e89) a [`_log_export`](../backend/vlastni-data.md#symbol-02bf30f230c8265c). Vrátí službu. Podle výskytu jména ve zdroji ho používá všech 7 případů modulu.

<a id="symbol-7793d3a04f62f385"></a>
#### `_uzivatel`

**ID:** `SYMBOL-7793d3a04f62f385` · **Umístění:** `97–101` · **Role:** pomocná definice

Bez vstupu. Vrátí `SimpleNamespace` uživatele 4343 se syntetickým e-mailem (hodnota se neopisuje) a uživatelským jménem; aktivní, ne administrátor, bez časů. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`_export_json`](#symbol-aa5080b9e41a90e3), [`_export_zip`](#symbol-841e99a6db3a3e5c).

<a id="symbol-841e99a6db3a3e5c"></a>
#### `_export_zip`

**ID:** `SYMBOL-841e99a6db3a3e5c` · **Umístění:** `104–112` · **Role:** pomocná definice

Vstup: služba. Přes `asyncio.run` zavolá `export_all_zip` s [`_uzivatel`](#symbol-7793d3a04f62f385), z vráceného ZIP přečte `manifest.json` a množinu jmen a soubor smaže. Vrátí manifest, jména a souhrn. Podle výskytu jména ve zdroji ho používá 4 z 7 případů modulu (č. 1, 2, 4, 7).

<a id="symbol-aa5080b9e41a90e3"></a>
#### `_export_json`

**ID:** `SYMBOL-aa5080b9e41a90e3` · **Umístění:** `115–122` · **Role:** pomocná definice

Vstup: služba. Přes `asyncio.run` zavolá `export_all_json` s [`_uzivatel`](#symbol-7793d3a04f62f385), načte JSON, soubor smaže a vrátí `manifest` a souhrn. Podle výskytu jména ve zdroji ho používá 3 z 7 případů modulu (č. 3, 5, 6).

<a id="symbol-d599e7040028f7ad"></a>
#### `_nectena_slozka`

**ID:** `SYMBOL-d599e7040028f7ad` · **Umístění:** `125–136` · **Role:** pomocná definice

Vstupy: `monkeypatch` a cesta složky. Nahradí `os.scandir` vnořenou funkcí, která pro tuto složku (normalizovaná absolutní cesta) vyhodí `PermissionError` 13 a jinak volá původní funkci. Docstring: `os.walk` ji tak projde přes `onerror`, nebo ji bez něj tiše přeskočí. Podle výskytu jména ve zdroji ho používá 2 z 7 případů modulu (č. 2, 3).

<a id="symbol-03129cae5809e075"></a>
#### `_necteny_stat`

**ID:** `SYMBOL-03129cae5809e075` · **Umístění:** `139–149` · **Role:** pomocná definice

Vstupy: `monkeypatch` a cesta. Nahradí `os.stat` vnořenou funkcí, která pro tuto cestu vyhodí `PermissionError` 13 a jinak volá původní funkci. Podle výskytu jména ve zdroji ho používá 2 z 7 případů modulu (č. 4, 5).

## Modul 6: `test_u15_report_vzdy_cesky_2026_10_19.py`

**Zdroj:** `backend/tests/test_u15_report_vzdy_cesky_2026_10_19.py`

Serverový modul U15 / B3 B (19. 10. 2026) hlídá, že report pro lékaře je do odborné revize anglických textů vždy česky: přepínač `REPORT_EN_POVOLENO`, [`_resolve_report_locale`](../backend/report-vstupy.md#symbol-911dd69d0cce815c), [`_jazyk_pred_overenim`](../backend/report-jazyk-omezeni.md#symbol-c9f20bdd6a88a1a5) a [`get_pdf_report`](../backend/report-priprava.md#symbol-322e4e82fc604c35) a textově to, že [`get_html_report_status`](../backend/report-priprava.md#symbol-abdc3f0a008419a6), [`get_html_report`](../backend/report-priprava.md#symbol-e17a1623c1ed5743) a `get_pdf_report` volají přepínač. Pracuje bez DB s atrapami [`_Db`](#symbol-c8e4958f089e933a) a [`_Res`](#symbol-36e009b33c1bc856) a požadavkem z [`_request`](#symbol-0a4f0086c69843a8); modul `routers.report_html` načítá helper [`_rh`](#symbol-e356cff89c6fbc2f). Jménem žádá jen vestavěnou fixture `monkeypatch`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní; asynchronní funkce spouštějí přes `asyncio.run`. Syntetický token v cestě a adresa klienta se neopisují. Soukromí modul neověřuje.

### Dohledatelné test cases

<a id="symbol-17cad16e1bb61195"></a>
#### 1. Prohlížeč s angličtinou a profil bez jazyka dají `cs`

**ID:** `SYMBOL-17cad16e1bb61195` · **Funkce:** `63–68` · **Původní název:** `test_anglicky_prohlizec_dostane_cesky_report_2026_10_19`

**Příprava:** [`_rh`](#symbol-e356cff89c6fbc2f); [`_resolve_report_locale`](../backend/report-vstupy.md#symbol-911dd69d0cce815c) s `_RT`, požadavkem z [`_request`](#symbol-0a4f0086c69843a8) (výchozí `Accept-Language` s angličtinou) a [`_Db`](#symbol-c8e4958f089e933a) bez jazyka.

**Požadovaný assert contract:** `REPORT_EN_POVOLENO is False` a výsledek `cs`.

**Meze:** Docstring uvádí dřívější `en`. Vazba: bez CALC karty (případ kontroluje volbu jazyka, ne glykemické hodnoty).

<a id="symbol-de3f92d0d4d62359"></a>
#### 2. Profil s jazykem `en` dá `cs`

**ID:** `SYMBOL-de3f92d0d4d62359` · **Funkce:** `71–75` · **Původní název:** `test_profil_en_dostane_cesky_report_2026_10_19`

**Příprava:** Požadavek s `Accept-Language` `cs` a [`_Db`](#symbol-c8e4958f089e933a) s jazykem `en`.

**Požadovaný assert contract:** Výsledek `cs`.

**Meze:** Hodnota přepínače se zde znovu nekontroluje. Vazba: bez CALC karty (případ kontroluje volbu jazyka, ne glykemické hodnoty).

<a id="symbol-0d492b91d1aba9bb"></a>
#### 3. Jazyk před ověřením tokenu je pro anglický prohlížeč `cs`

**ID:** `SYMBOL-0d492b91d1aba9bb` · **Funkce:** `78–80` · **Původní název:** `test_chybove_stranky_pred_overenim_cesky_2026_10_19`

**Příprava:** [`_jazyk_pred_overenim`](../backend/report-jazyk-omezeni.md#symbol-c9f20bdd6a88a1a5) s požadavkem z [`_request`](#symbol-0a4f0086c69843a8).

**Požadovaný assert contract:** Výsledek `cs`.

**Meze:** Samotné chybové stránky se nevykreslují. Vazba: bez CALC karty (případ kontroluje volbu jazyka, ne glykemické hodnoty).

<a id="symbol-72ed8b3766a5349b"></a>
#### 4. Stránka PDF má stav 200, `Content-Language: cs` a `<html lang="cs">`

**ID:** `SYMBOL-72ed8b3766a5349b` · **Funkce:** `83–94` · **Původní název:** `test_pdf_stranka_je_cesky_2026_10_19`

**Příprava:** [`_validate_token`](../backend/report-vstupy.md#symbol-e4c0f2930c0dcc9d) nahrazena vnořenou [`test_pdf_stranka_je_cesky_2026_10_19._platny`](#symbol-a27871b1d19bfccb); [`get_pdf_report`](../backend/report-priprava.md#symbol-322e4e82fc604c35) se syntetickým tokenem, požadavkem z [`_request`](#symbol-0a4f0086c69843a8) a [`_Db`](#symbol-c8e4958f089e933a) bez jazyka.

**Požadovaný assert contract:** `status_code == 200`, hlavička `content-language` je `cs` a tělo obsahuje `<html lang="cs">`.

**Meze:** Ověření tokenu je atrapa; obsah stránky kromě značky jazyka se nekontroluje. Vazba: bez CALC karty (případ kontroluje volbu jazyka, ne glykemické hodnoty).

<a id="symbol-3dd4c3bee81e9355"></a>
#### 5. Zdroj tří endpointů volá obě funkce volby jazyka a nemá přímé `resolve_locale(request=request)`

**ID:** `SYMBOL-3dd4c3bee81e9355` · **Funkce:** `97–105` · **Původní název:** `test_vsechny_tri_endpointy_jdou_pres_prepinac_2026_10_19`

**Příprava:** `inspect.getsource` funkcí `get_html_report_status`, `get_html_report` a `get_pdf_report`.

**Požadovaný assert contract:** Každý zdroj obsahuje `_jazyk_pred_overenim(request)` a `await _resolve_report_locale(rt, request, db)` a nemá shodu s výrazem `locale = resolve_locale\(request=request\)`.

**Meze:** Textová kontrola zdroje funkcí, ne běh. Vazba: bez CALC karty (případ kontroluje volbu jazyka, ne glykemické hodnoty).

<a id="symbol-3ac26194ba62a0cc"></a>
#### 6. Při `REPORT_EN_POVOLENO = True` rozhodne jazyk profilu, jinak prohlížeč

**ID:** `SYMBOL-3ac26194ba62a0cc` · **Funkce:** `108–114` · **Původní název:** `test_prepinac_true_vrati_dosavadni_poradi_2026_10_19`

**Příprava:** `monkeypatch` nastaví `REPORT_EN_POVOLENO` na `True`.

**Požadovaný assert contract:** Profil bez jazyka a anglický prohlížeč → `en`; profil `cs` a anglický prohlížeč → `cs`; [`_jazyk_pred_overenim`](../backend/report-jazyk-omezeni.md#symbol-c9f20bdd6a88a1a5) → `en`.

**Meze:** Přepínač se mění jen v paměti; hodnotu v souboru ověřuje případ 1. Vazba: bez CALC karty (případ kontroluje volbu jazyka, ne glykemické hodnoty).

<a id="symbol-0dbb4a7def0f90e8"></a>
#### 7. `MEDICAL_TEXT_VERSION` je v obou katalozích `2026-07-p05.v1`

**ID:** `SYMBOL-0dbb4a7def0f90e8` · **Funkce:** `117–120` · **Původní název:** `test_medical_text_version_beze_zmeny_2026_10_19`

**Příprava:** Import `locales.cs` a `locales.en`.

**Požadovaný assert contract:** `cs.MEDICAL_TEXT_VERSION == en.MEDICAL_TEXT_VERSION == "2026-07-p05.v1"`.

**Meze:** Obsah katalogů se jinak nečetl. Vazba: bez CALC karty (případ kontroluje volbu jazyka, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u15-report-vzdy-cesky-2026-10-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u15_report_vzdy_cesky_2026_10_19.py` · **Umístění:** `1–120` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje rozhodnutí majitele z 19. 10. 2026 (B3 B, O-P4-3), dřívější volbu jazyka (profil, `Accept-Language`, `cs`) a opravu jedním řádkem `REPORT_EN_POVOLENO = False`; `MEDICAL_TEXT_VERSION` beze změny. Importuje `Request` ze Starlette. Konstanta `_RT` (ř. 60: id 1, uživatel 7, 14 dní) nemá vlastní identitu. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-e356cff89c6fbc2f"></a>
#### `_rh`

**ID:** `SYMBOL-e356cff89c6fbc2f` · **Umístění:** `23–28` · **Role:** pomocná definice

Bez vstupu. Importuje `routers.report_html`; při `SyntaxError` zavolá `pytest.skip` se zprávou, že modul vyžaduje Python 3.12. Vrátí modul. Podle výskytu jména ve zdroji ho používá 6 z 7 případů modulu (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-0a4f0086c69843a8"></a>
#### `_request`

**ID:** `SYMBOL-0a4f0086c69843a8` · **Umístění:** `31–39` · **Role:** pomocná definice

Vstup: hodnota `Accept-Language` v bajtech (výchozí angličtina `en-US,en;q=0.9`). Vrátí Starlette `Request` GET na cestu PDF reportu se syntetickým tokenem a syntetickou adresou klienta (hodnoty se neopisují), schématem `https` a hlavičkami `accept`, `host` a `accept-language`. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 1, 2, 3, 4, 6).

<a id="symbol-36e009b33c1bc856"></a>
#### `_Res`

**ID:** `SYMBOL-36e009b33c1bc856` · **Umístění:** `42–47` · **Role:** pomocná definice

Atrapa výsledku dotazu na profil. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`_Db`](#symbol-c8e4958f089e933a).

<a id="symbol-5480116d86f0e452"></a>
#### `_Res.__init__`

**ID:** `SYMBOL-5480116d86f0e452` · **Umístění:** `43–44` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-36e009b33c1bc856)

Uloží profil.

<a id="symbol-e4fb2d9744b5971a"></a>
#### `_Res.scalar_one_or_none`

**ID:** `SYMBOL-e4fb2d9744b5971a` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-36e009b33c1bc856)

Vrátí uložený profil.

<a id="symbol-c8e4958f089e933a"></a>
#### `_Db`

**ID:** `SYMBOL-c8e4958f089e933a` · **Umístění:** `50–57` · **Role:** pomocná definice

Atrapa session; docstring: profil pacienta s `locale` podle parametru, `None` znamená nevyplněno. Podle výskytu jména ve zdroji ho používá 4 z 7 případů modulu (č. 1, 2, 4, 6).

<a id="symbol-51175c2b051588d2"></a>
#### `_Db.__init__`

**ID:** `SYMBOL-51175c2b051588d2` · **Umístění:** `53–54` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-c8e4958f089e933a)

Vstup: jazyk (výchozí `None`). Jako profil uloží `SimpleNamespace` s tímto `locale`.

<a id="symbol-6484964672603a43"></a>
#### `_Db.execute`

**ID:** `SYMBOL-6484964672603a43` · **Umístění:** `56–57` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-c8e4958f089e933a)

Ignoruje argumenty a vrátí [`_Res`](#symbol-36e009b33c1bc856) s profilem.

## Modul 7: `test_u7_logout_prosly_token_2026_10_15.py`

**Zdroj:** `backend/tests/test_u7_logout_prosly_token_2026_10_15.py`

Serverový modul U7-2 (15. 10. 2026) hlídá odhlášení `/auth/logout` s prošlým nebo chybějícím access tokenem: router [`logout`](../backend/odhlaseni.md#symbol-9715d08639789cc2) nad falešnou službou a službu [`AuthService.logout`](../backend/odhlaseni.md#symbol-4cade585a65db89a) nad falešnými repozitáři. Při importu nastaví přes `os.environ.setdefault` testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen pokud v prostředí chybí); hodnoty se neopisují. Konstanty `PROSLY` a `PLATNY` jsou syntetické access tokeny a případy používají syntetické refresh tokeny; hodnoty se neopisují. Router volá přes `httpx.ASGITransport` bez sítě a jménem žádá jen vlastní fixture [`_app`](#symbol-ea029680e70c7477). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Soukromí a bezpečnost: modul dokládá, že odhlášení předá refresh token ke zneplatnění i s prošlým access tokenem a že služba nezneplatní token jiného uživatele; skutečnou DB ani cookie v prohlížeči neověřuje.

### Dohledatelné test cases

<a id="symbol-1fc0ab0f836d3b9c"></a>
#### 1. S prošlým access tokenem vrátí odhlášení 200, předá refresh token z cookie bez uživatele a smaže cookie

**ID:** `SYMBOL-1fc0ab0f836d3b9c` · **Funkce:** `93–100` · **Původní název:** `test_router_prosly_access_zneplatni_refresh_2026_10_15`

**Příprava:** [`_klient`](#symbol-32ea9afc9ed85d52) se syntetickým refresh tokenem v cookie; POST `/api/v1/auth/logout` s hlavičkou `Authorization` a tokenem `PROSLY`.

**Požadovaný assert contract:** Stav 200. Falešná služba zaznamenala jedno odhlášení: refresh token z cookie a uživatel `None`. [`_smazana_cookie`](#symbol-f8f5788dbfe676ba) je pravdivé.

**Meze:** Falešná služba odmítne každý token kromě `PLATNY` stejnou chybou 401, takže prošlý token se od neplatného neliší. Revokaci v DB test neověřuje; podle docstringu ji má modul `test_u7_logout_db_2026_10_15.py` (nečten). Vazba: bez CALC karty (případ kontroluje odhlášení a refresh tokeny, ne glykemické hodnoty).

<a id="symbol-b9af4196959d18f7"></a>
#### 2. Bez access i refresh tokenu vrátí odhlášení 200, nic neodhlásí a smaže cookie

**ID:** `SYMBOL-b9af4196959d18f7` · **Funkce:** `103–109` · **Původní název:** `test_router_bez_ceho_koli_je_200_idempotentni_2026_10_15`

**Příprava:** [`_klient`](#symbol-32ea9afc9ed85d52) bez cookie; POST bez hlaviček a těla.

**Požadovaný assert contract:** Stav 200, `odhlaseni == []` a [`_smazana_cookie`](#symbol-f8f5788dbfe676ba) je pravdivé.

**Meze:** Název mluví o idempotenci; opakované volání test nezkouší. Vazba: bez CALC karty (případ kontroluje odhlášení a refresh tokeny, ne glykemické hodnoty).

<a id="symbol-ef24f02f268262d3"></a>
#### 3. Bez cookie vezme odhlášení refresh token z těla JSON

**ID:** `SYMBOL-ef24f02f268262d3` · **Funkce:** `112–116` · **Původní název:** `test_router_refresh_z_tela_kdyz_neni_cookie_2026_10_15`

**Příprava:** [`_klient`](#symbol-32ea9afc9ed85d52) bez cookie; POST s tělem JSON se syntetickým refresh tokenem.

**Požadovaný assert contract:** Stav 200 a jedno odhlášení s tokenem z těla a uživatelem `None`.

**Meze:** Mazání cookie se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje odhlášení a refresh tokeny, ne glykemické hodnoty).

<a id="symbol-1428d4e34c9f1d75"></a>
#### 4. S platným access tokenem předá odhlášení refresh token a id uživatele 7

**ID:** `SYMBOL-1428d4e34c9f1d75` · **Funkce:** `119–125` · **Původní název:** `test_router_platny_access_jako_dnes_2026_10_15`

**Příprava:** [`_klient`](#symbol-32ea9afc9ed85d52) se syntetickým refresh tokenem v cookie; hlavička `Authorization` s tokenem `PLATNY`.

**Požadovaný assert contract:** Stav 200 a odhlášení (refresh token z cookie, 7).

**Meze:** Audit se v routeru nekontroluje; je ve službě. Vazba: bez CALC karty (případ kontroluje odhlášení a refresh tokeny, ne glykemické hodnoty).

<a id="symbol-be236071af3fa0de"></a>
#### 5. Služba bez přihlášeného uživatele zneplatní známý token a zapíše audit vlastníka 42

**ID:** `SYMBOL-be236071af3fa0de` · **Funkce:** `172–178` · **Původní název:** `test_sluzba_bez_access_revokuje_a_audituje_vlastnika_2026_10_15`

**Příprava:** [`_sluzba`](#symbol-e6143e0c138c1abd) s jedním syntetickým tokenem uživatele 42; `logout(token, None)`.

**Požadovaný assert contract:** `is_revoked` je `True`, audit `[{"action": "auth.logout", "user_id": 42}]` a jeden commit.

**Meze:** Falešné repozitáře; skutečná DB se neověřuje. Vazba: bez CALC karty (případ kontroluje odhlášení a refresh tokeny, ne glykemické hodnoty).

<a id="symbol-ebdb5888efbc1d1f"></a>
#### 6. Token uživatele 42 poslaný přihlášeným uživatelem 7 se nezneplatní

**ID:** `SYMBOL-ebdb5888efbc1d1f` · **Funkce:** `181–187` · **Původní název:** `test_sluzba_cizi_token_nerevokuje_nikoho_jineho_2026_10_15`

**Příprava:** [`_sluzba`](#symbol-e6143e0c138c1abd) s tokenem uživatele 42; `logout(token, 7)`.

**Požadovaný assert contract:** `is_revoked` je `False`, audit je prázdný a commitů je 0.

**Meze:** Jedna dvojice uživatelů; docstring formuluje pravidlo obecně. Vazba: bez CALC karty (případ kontroluje odhlášení a refresh tokeny, ne glykemické hodnoty).

<a id="symbol-563f92713892f264"></a>
#### 7. Neznámý refresh token bez přihlášení nic nezapíše

**ID:** `SYMBOL-563f92713892f264` · **Funkce:** `190–193` · **Původní název:** `test_sluzba_neznamy_token_bez_access_nic_2026_10_15`

**Příprava:** [`_sluzba`](#symbol-e6143e0c138c1abd) s prázdným slovníkem; `logout` se syntetickým neznámým tokenem a uživatelem `None`.

**Požadovaný assert contract:** Audit je prázdný a commitů je 0.

**Meze:** Návratová hodnota se nekontroluje. Vazba: bez CALC karty (případ kontroluje odhlášení a refresh tokeny, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-u7-logout-prosly-token-2026-10-15"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u7_logout_prosly_token_2026_10_15.py` · **Umístění:** `1–193` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje dřívější chování (401 a refresh token platný dál až 30 dní), rozhodnutí majitele z 15. 10. 2026 se třemi pravidly a tvrzení, že proti kódu před U7-2 padalo 7 ze 7 případů; je to tvrzení autora testu. Ukazuje příkaz s `--noconftest`; je to projektový pokyn. Při importu nastaví pět proměnných prostředí (ř. 33–39, hodnoty se neopisují) a importuje `httpx`, `HTTPException` a `AuthService`. Konstanty `PROSLY` a `PLATNY` (ř. 47–48) nemají vlastní identitu. Nemá `pytestmark`; Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-6c9cebe33af774a9"></a>
#### `_FalesnaSluzba`

**ID:** `SYMBOL-6c9cebe33af774a9` · **Umístění:** `55–65` · **Role:** pomocná definice

Falešná služba autentizace pro router. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`_app`](#symbol-ea029680e70c7477).

<a id="symbol-b31b66ca113153c5"></a>
#### `_FalesnaSluzba.__init__`

**ID:** `SYMBOL-b31b66ca113153c5` · **Umístění:** `56–57` · **Role:** pomocná definice · **Vlastník:** [`_FalesnaSluzba`](#symbol-6c9cebe33af774a9)

Založí prázdný seznam `odhlaseni`.

<a id="symbol-8986933a79a58c44"></a>
#### `_FalesnaSluzba.get_current_user_from_token`

**ID:** `SYMBOL-8986933a79a58c44` · **Umístění:** `59–62` · **Role:** pomocná definice · **Vlastník:** [`_FalesnaSluzba`](#symbol-6c9cebe33af774a9)

Vstupy: token a příznak tokenu zařízení. Pro `PLATNY` vrátí uživatele s id 7, jinak vyhodí `HTTPException` 401 s `token_invalid`.

<a id="symbol-d33c59e569e1f289"></a>
#### `_FalesnaSluzba.logout`

**ID:** `SYMBOL-d33c59e569e1f289` · **Umístění:** `64–65` · **Role:** pomocná definice · **Vlastník:** [`_FalesnaSluzba`](#symbol-6c9cebe33af774a9)

Vstupy: refresh token a id uživatele. Přidá dvojici do `odhlaseni`.

<a id="symbol-ea029680e70c7477"></a>
#### `_app`

**ID:** `SYMBOL-ea029680e70c7477` · **Umístění:** `69–79` · **Role:** pomocná definice

Fixture (dekorátor ř. 68): sestaví `FastAPI` s routerem `routers.auth` pod `/api/v1`, závislost [`_get_auth_service`](../backend/autentizace.md#symbol-b39144ec722ede6c) nahradí vnořenou lambdou vracející tutéž instanci [`_FalesnaSluzba`](#symbol-6c9cebe33af774a9) a službu uloží do `app.state.sluzba`. Jménem ji žádají případy 1–4.

<a id="symbol-32ea9afc9ed85d52"></a>
#### `_klient`

**ID:** `SYMBOL-32ea9afc9ed85d52` · **Umístění:** `82–85` · **Role:** pomocná definice

Vstupy: aplikace a volitelná hodnota cookie. Vrátí `httpx.AsyncClient` nad `ASGITransport` se základní adresou `http://t` a případně s cookie `refresh_token`. Podle výskytu jména ve zdroji ho používá 4 z 7 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-f8f5788dbfe676ba"></a>
#### `_smazana_cookie`

**ID:** `SYMBOL-f8f5788dbfe676ba` · **Umístění:** `88–90` · **Role:** pomocná definice

Vstup: odpověď. Vrátí pravdu, pokud některá hlavička `set-cookie` začíná `refresh_token=` a obsahuje `Max-Age=0`. Podle výskytu jména ve zdroji ho používá 2 z 7 případů modulu (č. 1, 2).

<a id="symbol-ba54c2fd39f30ad8"></a>
#### `_Repo`

**ID:** `SYMBOL-ba54c2fd39f30ad8` · **Umístění:** `132–142` · **Role:** pomocná definice

Falešný repozitář refresh tokenů nad slovníkem. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`_sluzba`](#symbol-e6143e0c138c1abd).

<a id="symbol-32c539dc299bfd6c"></a>
#### `_Repo.__init__`

**ID:** `SYMBOL-32c539dc299bfd6c` · **Umístění:** `133–134` · **Role:** pomocná definice · **Vlastník:** [`_Repo`](#symbol-ba54c2fd39f30ad8)

Uloží slovník token → záznam.

<a id="symbol-b1fe03144b1d5647"></a>
#### `_Repo.get_by_token`

**ID:** `SYMBOL-b1fe03144b1d5647` · **Umístění:** `136–137` · **Role:** pomocná definice · **Vlastník:** [`_Repo`](#symbol-ba54c2fd39f30ad8)

Vrátí záznam tokenu, nebo `None`.

<a id="symbol-a440b79f1243fb1b"></a>
#### `_Repo.revoke`

**ID:** `SYMBOL-a440b79f1243fb1b` · **Umístění:** `139–142` · **Role:** pomocná definice · **Vlastník:** [`_Repo`](#symbol-ba54c2fd39f30ad8)

Najde záznam a nastaví `is_revoked = True`; neznámý token ignoruje.

<a id="symbol-37f417e5522b9f16"></a>
#### `_Audit`

**ID:** `SYMBOL-37f417e5522b9f16` · **Umístění:** `145–150` · **Role:** pomocná definice

Falešný repozitář auditu. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`_sluzba`](#symbol-e6143e0c138c1abd).

<a id="symbol-4c8a3774c31a4171"></a>
#### `_Audit.__init__`

**ID:** `SYMBOL-4c8a3774c31a4171` · **Umístění:** `146–147` · **Role:** pomocná definice · **Vlastník:** [`_Audit`](#symbol-37f417e5522b9f16)

Založí prázdný seznam `zaznamy`.

<a id="symbol-d5054b88277f1418"></a>
#### `_Audit.create`

**ID:** `SYMBOL-d5054b88277f1418` · **Umístění:** `149–150` · **Role:** pomocná definice · **Vlastník:** [`_Audit`](#symbol-37f417e5522b9f16)

Přidá klíčové argumenty do `zaznamy`.

<a id="symbol-654ee2747a134280"></a>
#### `_DB`

**ID:** `SYMBOL-654ee2747a134280` · **Umístění:** `153–161` · **Role:** pomocná definice

Falešná session s počítadlem commitů. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`_sluzba`](#symbol-e6143e0c138c1abd).

<a id="symbol-069817a8c4eeb80a"></a>
#### `_DB.__init__`

**ID:** `SYMBOL-069817a8c4eeb80a` · **Umístění:** `154–155` · **Role:** pomocná definice · **Vlastník:** [`_DB`](#symbol-654ee2747a134280)

Nastaví `commitu` na 0.

<a id="symbol-059ae646a72399f3"></a>
#### `_DB.flush`

**ID:** `SYMBOL-059ae646a72399f3` · **Umístění:** `157–158` · **Role:** pomocná definice · **Vlastník:** [`_DB`](#symbol-654ee2747a134280)

Nic nedělá.

<a id="symbol-2f5b9fbed0b09565"></a>
#### `_DB.commit`

**ID:** `SYMBOL-2f5b9fbed0b09565` · **Umístění:** `160–161` · **Role:** pomocná definice · **Vlastník:** [`_DB`](#symbol-654ee2747a134280)

Zvýší `commitu` o 1.

<a id="symbol-e6143e0c138c1abd"></a>
#### `_sluzba`

**ID:** `SYMBOL-e6143e0c138c1abd` · **Umístění:** `164–169` · **Role:** pomocná definice

Vstup: slovník tokenů. Vytvoří `AuthService` bez konstruktoru a nastaví mu [`_DB`](#symbol-654ee2747a134280), [`_Repo`](#symbol-ba54c2fd39f30ad8) se slovníkem a [`_Audit`](#symbol-37f417e5522b9f16). Podle výskytu jména ve zdroji ho používá 3 z 7 případů modulu (č. 5, 6, 7).

## Modul 8: `test_upload_dir_izolace_2026_09_25.py`

**Zdroj:** `backend/tests/test_upload_dir_izolace_2026_09_25.py`

Serverový modul SECOPS08 (audit 25. 9. 2026) hlídá, že testy nesahají na ostrý adresář uploadů: `settings.upload_dir` během testů nesmí začínat `/app/data` a má ležet pod dočasným adresářem systému a [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) smí v testu smazat jen adresář testovacího uživatele. Podle docstringu nastavuje `UPLOAD_DIR` na dočasný adresář `tests/conftest.py` před importem aplikace; případ 1 proto dokládá jen výsledné nastavení. Příprava závisí na fixture `db` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Asynchronní případ má dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 1 z 1). Testovací uživatel má syntetický e-mail a testovací heslo; hodnoty se neopisují. Soukromí: modul dokládá oddělení testů od ostrých uploadů a to, že výmaz nesáhne na adresář s jiným číslem; produkční adresář ani noční bránu neověřuje.

### Dohledatelné test cases

<a id="symbol-88cfe178b6adc7d5"></a>
#### 1. `settings.upload_dir` během testů nezačíná `/app/data`, leží pod dočasným adresářem a shoduje se s `UPLOAD_DIR`

**ID:** `SYMBOL-88cfe178b6adc7d5` · **Funkce:** `41–52` · **Původní název:** `test_upload_dir_behem_testu_neukazuje_do_ostrych_dat`

**Příprava:** Bez vlastní přípravy; čte `settings.upload_dir` a proměnnou prostředí `UPLOAD_DIR`.

**Požadovaný assert contract:** `upload_dir` nezačíná `/app/data`; [`_pod_tempem`](#symbol-3a1d55a60376c834) je pravdivé; `os.environ.get("UPLOAD_DIR") == settings.upload_dir` ([místo čtení konfigurace](#cfg-84f01e6968960335)).

**Meze:** Výsledek závisí na nastavení z nečteného `conftest.py` a na prostředí běhu; test sám adresář nenastavuje. Vazba: bez CALC karty (případ kontroluje cesty k souborům uploadů, ne glykemické hodnoty).

<a id="symbol-09a0bed6594e940d"></a>
#### 2. Výmaz účtu smaže adresář testovacího uživatele a nechá soubor v adresáři s číslem o 100 000 vyšším

**ID:** `SYMBOL-09a0bed6594e940d` · **Funkce:** `56–88` · **Dekorátor:** ř. 55 · **Původní název:** `test_hard_delete_v_testu_maze_jen_docasny_adresar`

**Příprava:** Ověří předpoklad, že `upload_dir` nezačíná `/app/data`. Uloží uživatele (`db`) se syntetickým e-mailem a otiskem testovacího hesla z [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082). V `upload_dir` vytvoří `{uid}/x` a `{uid + 100000}/y`; zavolá `DataSubjectService(db).hard_delete(user)`.

**Požadovaný assert contract:** Adresář uživatele neexistuje, soubor souseda `y` existuje a cesta uživatele leží pod dočasným adresářem ([`_pod_tempem`](#symbol-3a1d55a60376c834)).

**Meze:** Jeden soused; jiná čísla ani souběh se nezkoušejí. Účinky [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) v DB se nekontrolují. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje cesty k souborům uploadů, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-upload-dir-izolace-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_upload_dir_izolace_2026_09_25.py` · **Umístění:** `1–88` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje riziko: noční brána pouští sadu uvnitř produkčního kontejneru, výchozí `upload_dir` `/app/data/uploads` je adresář produkčních dat a test výmazu účtu s nízkým id mohl smazat skutečné fotky jídel a lékařské dokumenty. Opravu podle docstringu provádí `tests/conftest.py`. Importuje `settings` z `config`, model `User` a `hash_password`. Konstanta `OSTRA_DATA` (`/app/data`) nemá vlastní identitu. Nemá `pytestmark`; asynchronní případ má `@pytest.mark.asyncio`.

<a id="symbol-3a1d55a60376c834"></a>
#### `_pod_tempem`

**ID:** `SYMBOL-3a1d55a60376c834` · **Umístění:** `32–38` · **Role:** pomocná definice

Vstup: cesta. Vrátí pravdu, pokud rozřešená cesta leží pod rozřešeným `tempfile.gettempdir()`, jinak nepravdu. Podle výskytu jména ve zdroji ho používá všech 2 případů modulu.

### Místo čtení konfigurace

<a id="cfg-84f01e6968960335"></a>
#### Proměnná prostředí `UPLOAD_DIR`

**ID:** `CFG-84f01e6968960335` · **Čtení:** ř. 52 · **Role:** místo čtení konfigurace · **Vlastník:** [případ 8.1 `test_upload_dir_behem_testu_neukazuje_do_ostrych_dat`](#symbol-88cfe178b6adc7d5)

Původní ID místa čtení konfigurace z inventáře přímých čtení (klíč `UPLOAD_DIR`, mechanismus `os.environ.get`, ř. 52). Ve zdroji je čtení součástí poslední aserce případu 1: `os.environ.get("UPLOAD_DIR")` se porovná se `settings.upload_dir`. Výchozí hodnota není; chybějící proměnná dá `None` a aserce pak neprojde. Skutečná hodnota se při dokumentaci nezjišťovala. Nejde o funkci ani samostatný test; vlastníkem je obalující případ 1.

## Dohledatelnost vnořených funkcí

Vnořené funkce a lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-a0ea7316eaa58753"></a>`SYMBOL-a0ea7316eaa58753` · 176 | `test_c12_tri_osamocene_nizke_hodnoty_ze_tri_dnu_nejsou_epizoda.lambda#1`, klíč `sort` | [případ 2.4 `test_c12_tri_osamocene_nizke_hodnoty_ze_tri_dnu_nejsou_epizoda`](#symbol-21140db78f583f6d) | Vrátí čas měření. |
| <a id="symbol-9e9273817e5bb9c8"></a>`SYMBOL-9e9273817e5bb9c8` · 191 | `test_c12_skutecna_ranni_hypo_se_pocita_v_bloku_zacatku.lambda#1`, klíč `sort` | [případ 2.5 `test_c12_skutecna_ranni_hypo_se_pocita_v_bloku_zacatku`](#symbol-ecba813954b7c74d) | Vrátí čas měření. |
| <a id="symbol-97ae2d69b1b20e4a"></a>`SYMBOL-97ae2d69b1b20e4a` · 204 | `test_c12_tar_vysoke_hodnoty_z_ruznych_dnu_se_neslepi.lambda#1`, klíč `sort` | [případ 2.6 `test_c12_tar_vysoke_hodnoty_z_ruznych_dnu_se_neslepi`](#symbol-b3cff82255d4bb0b) | Vrátí čas měření. |
| <a id="symbol-25e04f752d3b83a2"></a>`SYMBOL-25e04f752d3b83a2` · 257–258 | `test_r04_spanek_se_paruje_s_ranem_dne_probuzeni._fake`, náhrada `_resolved_sleep_by_date` | [případ 2.9 `test_r04_spanek_se_paruje_s_ranem_dne_probuzeni`](#symbol-83913782be0e4530) | Ignoruje argumenty a vrátí připravený slovník den → délka spánku v sekundách. |
| <a id="symbol-55c5209e60b3f883"></a>`SYMBOL-55c5209e60b3f883` · 283–284 | `test_r04_kroky_se_paruji_s_cgm_lokalniho_dne._fake_resolve`, náhrada `resolve_daily` | [případ 2.10 `test_r04_kroky_se_paruji_s_cgm_lokalniho_dne`](#symbol-325499be18c7b12a) | Ignoruje argumenty a vrátí slovník den → kroky ze zdroje `garmin`. |
| <a id="symbol-a107bc2507ec14b0"></a>`SYMBOL-a107bc2507ec14b0` · 287 | `test_r04_kroky_se_paruji_s_cgm_lokalniho_dne.lambda#1`, náhrada `primary_source` | [případ 2.10 `test_r04_kroky_se_paruji_s_cgm_lokalniho_dne`](#symbol-325499be18c7b12a) | Vrátí `garmin`. |
| <a id="symbol-39ce21c4631f85ec"></a>`SYMBOL-39ce21c4631f85ec` · 391 | `test_r09_stejna_data_v_obou_obdobich_davaji_stejna_cisla.lambda#1`, hodnota řady předchozího období | [případ 2.15 `test_r09_stejna_data_v_obou_obdobich_davaji_stejna_cisla`](#symbol-251b40f8b11037ec) | Vrátí prvek vzoru podle pořadí modulo 10. |
| <a id="symbol-9909ee348ea36ab5"></a>`SYMBOL-9909ee348ea36ab5` · 393 | `test_r09_stejna_data_v_obou_obdobich_davaji_stejna_cisla.lambda#2`, hodnota řady aktuálního období | [případ 2.15 `test_r09_stejna_data_v_obou_obdobich_davaji_stejna_cisla`](#symbol-251b40f8b11037ec) | Vrátí prvek vzoru podle pořadí modulo 10. |
| <a id="symbol-d228277301b00206"></a>`SYMBOL-d228277301b00206` · 79–82 | `_sluzba._tabulka_zip`, náhrada `_write_table_entry` | [helper `_sluzba`](#symbol-6ce406433494c555) | Do ZIP zapíše `tables/{entry.key}.json` s obsahem `[]` a vrátí 0. |
| <a id="symbol-99c2dd51cbf82acf"></a>`SYMBOL-99c2dd51cbf82acf` · 84–86 | `_sluzba._tabulka_json`, náhrada `_write_table_rows` | [helper `_sluzba`](#symbol-6ce406433494c555) | Zapíše `[]` a vrátí 0. |
| <a id="symbol-eaf55879acab735d"></a>`SYMBOL-eaf55879acab735d` · 88–89 | `_sluzba._log`, náhrada `_log_export` | [helper `_sluzba`](#symbol-6ce406433494c555) | Přidá klíčové argumenty auditu do předaného seznamu. |
| <a id="symbol-1f165b754eb1428c"></a>`SYMBOL-1f165b754eb1428c` · 131–134 | `_nectena_slozka._scandir`, náhrada `os.scandir` | [helper `_nectena_slozka`](#symbol-d599e7040028f7ad) | Pro cílovou složku vyhodí `PermissionError`, jinak volá původní `os.scandir`. |
| <a id="symbol-a829ef020ebc5c35"></a>`SYMBOL-a829ef020ebc5c35` · 143–147 | `_necteny_stat._stat`, náhrada `os.stat` | [helper `_necteny_stat`](#symbol-03129cae5809e075) | Pro řetězec, bajty nebo `PathLike` shodné s cílem vyhodí `PermissionError`, jinak volá původní `os.stat`. |
| <a id="symbol-eb49dfa0a5def8ac"></a>`SYMBOL-eb49dfa0a5def8ac` · 237–240 | `test_u15_neotevritelny_soubor_neshodi_export_2026_10_19._open`, náhrada `open` v modulu služby | [případ 5.7 `test_u15_neotevritelny_soubor_neshodi_export_2026_10_19`](#symbol-2f3992b4732564fa) | Pro `zprava.pdf` vyhodí `PermissionError`, jinak volá původní `open`. |
| <a id="symbol-a27871b1d19bfccb"></a>`SYMBOL-a27871b1d19bfccb` · 87–88 | `test_pdf_stranka_je_cesky_2026_10_19._platny`, náhrada `_validate_token` | [případ 6.4 `test_pdf_stranka_je_cesky_2026_10_19`](#symbol-72ed8b3766a5349b) | Bez ověření vrátí `_RT`. |
| <a id="symbol-79aef0f2ee6e0c7a"></a>`SYMBOL-79aef0f2ee6e0c7a` · 77 | `_app.lambda#1`, náhrada závislosti `_get_auth_service` | [helper `_app`](#symbol-ea029680e70c7477) | Vrátí falešnou službu vytvořenou ve fixture. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy a docstringy jako „nesmí“, „VŠECHNY“, „idempotentní“ nebo „neukazuje do ostrých dat“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností výrazu ve zdroji routeru nebo funkce, ne jeho během; meze to uvádějí. Chyby práv souborů, ověření tokenu, služby a repozitáře jsou v řadě případů atrapy. Tvrzení o produkčním chování (prahy, konstanty, pořadí volby jazyka, obsah katalogů, fixture) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 151 existujících identit k případům, pomocným definicím, registraci, vnořeným funkcím a místu čtení konfigurace zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, fixture `backend/tests/conftest.py`, skript vendorování, proměnné prostředí ani zařízení. Produkční moduly routerů, služeb, konfigurace a katalogů textů a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
