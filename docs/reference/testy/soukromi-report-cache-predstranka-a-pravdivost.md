# Testy soukromí: cache reportu, předstránka a pravdivé texty reportu

**Vlastník oblasti:** vývoj / testy cache a předstránky veřejného reportu, fronty generování, anglické verze a pravdivosti textů reportu pro lékaře.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_report_cache_2026_08.py`, `test_report_en_p3b_2026_09_28.py`, `test_report_klidovy_tep_priorita_zdroju_2026_09_23.py`, `test_report_misc_2026_07.py` a `test_report_no_false_reassurance_2026_08.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_report_builder_parity_l05.py` | `454bf259ab3a586f403ffaa9ca8cd4199b4e37effb3e558f48c737d3005c8f53` | 241 |
| `backend/tests/test_report_cache_2026_08.py` | `c861f75144f882bb59e7fa5735928a96ab310e614e12b3a1af63e1cf8999f87b` | 1399 |
| `backend/tests/test_report_crash_guards_2026_08.py` | `dcfd288cc196f5b3d791c864b9a565f3c2b6fd1d5bc4d2168c3962418e683745` | 184 |
| `backend/tests/test_report_en_p3b_2026_09_28.py` | `91b13a0d524ce994e511f4e30cf35c4337f31c6ebb244a3eb2ae462d67eb2216` | 339 |
| `backend/tests/test_report_klidovy_tep_priorita_zdroju_2026_09_23.py` | `d1afc2d9f89ac371f8922666b2753096ca15d6c81762cc97447cb18290f8f834` | 390 |
| `backend/tests/test_report_misc_2026_07.py` | `39b52507b0b1233a44cf58d1a842dc973f49f44885a11f8dfbf048b3407d5c29` | 191 |
| `backend/tests/test_report_no_false_reassurance_2026_08.py` | `49afe46bb060770b366b6b59fe83e0ccd307523a8202af0f00e845dc476b502f` | 767 |
| `backend/tests/test_report_perf_aud8_015.py` | `67eab9a20e7dad8e52194eb67bd8ba5855d2f1b59fed94e76303edf73faa3cff` | 574 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Cache reportu](../backend/report-cache.md) · [Příprava reportu](../backend/report-priprava.md) · [Cache jádra a snímky](../backend/report-cache-snapshot.md) · [Fronta reportů](../backend/report-jobs.md) · [Jazyk reportu](../backend/jazyk-reportu.md) · [Priorita wearables](../backend/priorita-wearables.md) · [Sestavení reportu](../../technika/reporty.md)

Osm serverových testových modulů hlídá report pro lékaře: cache veřejného HTML reportu a sdíleného jádra dat, předstránku s hláškou o přípravě reportu a stav doptávání, frontu a přesun výpočtu mimo smyčku událostí, paritu dvou cest k datům reportu, odolnost proti malému počtu měření, anglickou verzi, klidový tep podle priority zdrojů, tři drobné opravy reportu a to, aby report netvrdil nic, co data nepodporují. Dávka je zařadila do domény soukromí. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o soukromí

Žádný z testů nedokládá ochranu soukromí obecně a izolaci dat mezi uživateli žádný případ výslovně neověřuje. S ochranou údajů souvisí jen několik konkrétních asercí, většinou nad atrapami okolí:

- [Modul 2, případ 8](#symbol-29fc1cc77c510ff5): klíč cache se liší pro jiného uživatele a začíná předponou uživatele; mazání podle GDPR se neověřuje.
- [Modul 2, případ 26](#symbol-cbc224c5246f5b33): smazání řádku uvnitř okna změní otisk dat; obsah ani šifrování cache se neověřuje.
- [Modul 2, případ 29](#symbol-e2b2fa79898f8884): po smazání řádku se report nevydá z cache, ale sestaví znovu (s atrapou builderu).
- [Modul 2, případ 32](#symbol-1bb35e2ab80ec2a1): předstránka nemá token v těle, titulku ani hlavičkách, má `no-referrer`, `no-store` a `noindex` a viditelný text bez „mmol“ a procent.
- [Modul 2, případ 33](#symbol-d101e2102a830b46): dva neplatné odkazy dostanou stejné tělo bez technických údajů; atrapa ověření tokenu je nerozlišuje.
- [Modul 2, případ 36](#symbol-970643a25c29ab61): stav doptávání nemá klíče `name`, `glucose`, `tir` ani `html`.
- [Modul 2, případ 37](#symbol-d30161fa00e4be6c): stav pro neplatný odkaz skončí 404 bez výpočtu.
- [Modul 2, případ 41](#symbol-189e2d37299fce99): limit samotného reportu zůstává po doptávání; sdílený limit podle IP se neověřuje.
- [Modul 2, případ 42](#symbol-3f15aa69d8bd1b53): stav cizí úlohy neobsahuje její období ani časy.
- [Modul 1, případ 1](#symbol-d96737f01719b296): cesta API neukládá snímek reportu, interní cesta ano.
- [Modul 8, případ 11](#symbol-2d40154ada3e8de0): stav obsazenosti nemá klíče `value` ani `glucose`.

Ostatní moduly soukromí neověřují; patří sem jen zařazením dávky. Testovací tokeny, e-mail atrapy uživatele, hodnoty proměnných prostředí a připojovací řetězec se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

V souborech je 320 evidovaných identit: 153 terminálních test cases, 103 vlastních pomocných definic (funkce, třídy a jejich metody), 8 registračních kořenů (každý modul jako celek) a 56 vnořených funkcí, tříd a lambd. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, TDD na kg v U/kg/den, tep v tepech za minutu, dech v dechech za minutu, sacharidy v gramech, čas v sekundách, minutách, hodinách nebo dnech podle testu, pokrytí, TIR, TBR, TAR a podíly v %. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md) — aktivita senzoru a pokrytí (moduly 1, 3 a 7).
- [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md) a [CALC-REPORT-COMPLETENESS](../../technika/report-souhrnne-ukazatele.md) — Wellness Score a kompletnost na malých datech (moduly 3 a 7).
- [CALC-CGM-EPISODES](../../medicina/epizody.md) — doba zotavení po hypoglykémii (modul 2).
- [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md) a [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md) — vzorce heatmapy a vysoké body v aktivních dnech (moduly 4 a 7).
- [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md), [CALC-REPORT-RESTING-RESPIRATION](../../technika/report-aktivita-dech-tep.md) a [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md) — klidový tep, dechová frekvence a výběr zdroje wearables (moduly 5 a 7).
- [CALC-REPORT-PROFILE-CONTEXT](../../technika/report-souhrnne-ukazatele.md) a [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md) — slovní pásmo TDD na kg a ranní okno (modul 6).
- [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md), [CALC-REPORT-RESCUE-REBOUND](../../technika/report-rescue.md) a [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md) — sekce léčby hypoglykémie a převod jednotek na gramy (modul 6).
- [CALC-REPORT-BLOKY](../../medicina/report-semafory.md), [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md), [CALC-REPORT-BB-BEFORE-HYPO](../../technika/report-spanek-bb.md), [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md), [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md) a [CALC-GRI](../../medicina/statistiky.md) — semafory, sport, Body Battery, souvislosti, rebound a GRI (modul 7).
- [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md), [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md), [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md), [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md) a [CALC-REPORT-MEAL-NIGHT](../../technika/report-jidlo-noc-stacking.md) — fantomová jídla, okna reboundu a TAR a okno jídel (modul 8).

Případy bez glykemických hodnot (cache, předstránka, fronta, texty a katalogy) vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_report_builder_parity_l05.py`

**Zdroj:** `backend/tests/test_report_builder_parity_l05.py`

Serverový modul L-05 porovnává dvě cesty k číslům reportu: endpoint `GET /api/v1/export/report-data` a funkci [`get_report_data_internal`](../backend/report-cache-snapshot.md#symbol-e0b59d847441e317) (veřejný HTML report); podle docstringu obě stojí na jádru [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5). `pytestmark = pytest.mark.db` označuje celý modul jako test se skutečnou PostgreSQL databází. Příprava závisí na fixture `client`, `auth_headers`, `test_user` a `db` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Docstring obsahuje ukázkový příkaz se šablonou připojovacího řetězce; ta se zde neopisuje. Soukromí modul přímo neověřuje; dotýká se ho jen aserce, že cesta API neukládá snímek reportu.

### Dohledatelné test cases

<a id="symbol-d96737f01719b296"></a>
#### 1. JSON z API a interní model reportu se po odečtení dokumentovaných rozdílů rovnají

**ID:** `SYMBOL-d96737f01719b296` · **Funkce:** `121–163` · **Původní název:** `test_l05_api_json_equals_internal_model`

**Příprava:** [`_seed_rich_dataset`](#symbol-74c89cf458c7857e) pro testovacího uživatele; `GET /api/v1/export/report-data?days=14` s hlavičkami přihlášení; potom [`get_report_data_internal`](../backend/report-cache-snapshot.md#symbol-e0b59d847441e317) za 14 dní a jeho `model_dump_json`.

**Požadovaný assert contract:** Stav `200`. Po volání API je počet snímků uživatele (`ReportSnapshot`) 0, po interní cestě 1. Interní výstup má v `advanced` klíče `trend` a `prev_period_diff`, výstup API je nemá. Oba mají `hypo_nadir` a `meal_dose_by_category`, `heatmap_data.window_days == 14` a stejné klíče `user_profile`. Po odstranění `generated_at` (i v `quality`) a obou klíčů trendu se celé dokumenty rovnají.

**Meze:** Jeden deterministický datový soubor a jedno období 14 dní. Shoda nedokládá správnost jednotlivých čísel, jen to, že obě cesty dávají totéž. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ porovnává dva celé výstupy nad týmiž CGM daty v mmol/l, ne jednotlivý vzorec).

<a id="symbol-b6316550cc110527"></a>
#### 2. Zdroj s krokem 1 min má očekávaných 1 440 čtení za den a v prázdném období zlomek procenta aktivity

**ID:** `SYMBOL-b6316550cc110527` · **Funkce:** `189–214` · **Původní název:** `test_l05_sensor_active_1min_source_uses_1440_denominator`

**Příprava:** 31 měření 6,0 mmol/l po 60 s přes [`_add_cgm`](#symbol-d517067dacb7aef8), první 35 min před dnešní pražskou půlnocí (`period_to`); potom [`get_report_data_internal`](../backend/report-cache-snapshot.md#symbol-e0b59d847441e317) za 14 dní a [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) s `request=None`, `save_snapshot=False` a `include_trend=False`.

**Požadovaný assert contract:** U obou výsledků `cgm.expected_readings_per_day == 1440` a `cgm.sensor_active_percent == approx(0.2)` (%); CGM sekce obou cest se celá rovná.

**Meze:** Docstring odvozuje 0,2 % jako 31 / 20 160 (14 dní × 1 440); test jmenovatel samostatně neověřuje, jen výsledek. Komentář nad případy (ř. 170–186) popisuje zrušení dřívějšího fallbacku; dřívější hodnoty 51,7 a 91,7 % test už nevyžaduje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-346af88fe2ba902e"></a>
#### 3. Zdroj s krokem 5 min má očekávaných 288 čtení za den

**ID:** `SYMBOL-346af88fe2ba902e` · **Funkce:** `217–241` · **Původní název:** `test_l05_sensor_active_5min_source_uses_288_denominator`

**Příprava:** 11 měření 6,0 mmol/l po 300 s od 55 min před `period_to`; obě cesty jako v předchozím případu.

**Požadovaný assert contract:** U obou výsledků `expected_readings_per_day == 288` a `sensor_active_percent == approx(0.3)` (%); CGM sekce se rovnají.

**Meze:** Docstring uvádí 11 / 4 032 = 0,27 % a že jednotná kadence 1 440 by dala 0,1 %; tuto alternativu test nespouští. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-builder-parity-l05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_builder_parity_l05.py` · **Umístění:** `1–241` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje paritu L-05 (AUDIT-CODEX-3, 2026-07) a dvě skupiny testů, ukazuje příkaz pro běh s PostgreSQL a připomíná, že dřívější chyba `hypo_ev` při nejvýše 10 čteních byla opravena 28. 8. 2026 a má pokrytí v modulu 3 této stránky. Platí kód: docstring (ř. 12–15) jmenuje testy `test_l05_sensor_active_fallback_*` a popisuje větev fallbacku, kdežto modul má případy `test_l05_sensor_active_1min_source_uses_1440_denominator` a `test_l05_sensor_active_5min_source_uses_288_denominator` a komentář ř. 170–186 uvádí, že fallback byl zrušen. Importuje modely `GlucoseReading`, `InsulinDose`, `MealEvent` a `ReportSnapshot` a z `routers.export_report` konstantu `REPORT_TZ`, `build_report_data` a `get_report_data_internal`. `pytestmark = pytest.mark.db` (ř. 50); konstanta `_REPORT_URL` (ř. 52) nemá vlastní identitu. Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-e83e86e4c2af37df"></a>
#### `_prague_midnight_utc`

**ID:** `SYMBOL-e83e86e4c2af37df` · **Umístění:** `55–60` · **Role:** pomocná definice

Vstup: počet dní zpět (výchozí 0). Vezme dnešní půlnoc v zóně `REPORT_TZ`, odečte dny v místním čase a vrátí okamžik v UTC. Hodnota `REPORT_TZ` se zde nečetla; docstring helperu mluví o pražské půlnoci. Podle výskytu jména ve zdroji ho používá 2 z 3 případů modulu (č. 2, 3); dále helpery [`_seed_rich_dataset`](#symbol-74c89cf458c7857e).

<a id="symbol-d517067dacb7aef8"></a>
#### `_add_cgm`

**ID:** `SYMBOL-d517067dacb7aef8` · **Umístění:** `63–67` · **Role:** pomocná definice

Vstupy: `db`, id uživatele, čas, hodnota (mmol/l) a klíč idempotence. Přidá do session `GlucoseReading` se zdrojem `libre_api`, bez kalibrace a nesmazané; `flush` dělá volající. Podle výskytu jména ve zdroji ho používá 2 z 3 případů modulu (č. 2, 3); dále helpery [`_seed_rich_dataset`](#symbol-74c89cf458c7857e).

<a id="symbol-32b1d8e3eff8e031"></a>
#### `_snapshot_count`

**ID:** `SYMBOL-32b1d8e3eff8e031` · **Umístění:** `70–73` · **Role:** pomocná definice

Vstupy: `db` a id uživatele. Vrátí počet řádků `ReportSnapshot` uživatele, při `None` 0. Podle výskytu jména ve zdroji ho používá 1 z 3 případů modulu (č. 1).

<a id="symbol-74c89cf458c7857e"></a>
#### `_seed_rich_dataset`

**ID:** `SYMBOL-74c89cf458c7857e` · **Umístění:** `76–114` · **Role:** pomocná definice

Vstupy: `db` a id uživatele. Pro dny 2 a 3 zpět vloží 288 měření po 5 min od pražské půlnoci: indexy 150–164 mají 12,4 mmol/l, ve dni 2 indexy 60–65 3,4 mmol/l, ostatní 6,5 mmol/l, +0,8 u indexu dělitelného 7 a −0,6 u indexu dělitelného 11. Dále jedno jídlo 12 h po půlnoci dne 2 (2 porce), rychlý inzulin 6,0 U 10 min před jídlem s vazbou na jídlo, korekci 2,0 U v 16 h a dlouhý inzulin 18,0 U v 7 h. Dvakrát provede `flush`. Podle výskytu jména ve zdroji ho používá 1 z 3 případů modulu (č. 1).

## Modul 2: `test_report_cache_2026_08.py`

**Zdroj:** `backend/tests/test_report_cache_2026_08.py`

Serverový modul hlídá cache veřejného HTML reportu a sdíleného jádra dat (incident 4. 8. 2026: tentýž report se počítal třikrát), otisk dat a jeho horizont, předstránku s hláškou o přípravě reportu (GB-REP-PRELOAD), stav doptávání a strop úloh na pozadí. Testované produkční funkce mají přijaté reference: [`_get_or_build_report_artifact`](../backend/report-priprava.md#symbol-efb161e3805ce4de), [`_report_cache_key`](../backend/report-cache.md#symbol-60ee24e11ed2b781), [`_report_data_revision`](../backend/report-cache.md#symbol-8fe8c6964746c926), [`_revision_horizon`](../backend/report-cache.md#symbol-7351b30261849d68), [`_revision_time_filter`](../backend/report-cache.md#symbol-a3ac1b4fc4de981f), [`build_report_data_cached`](../backend/report-cache-snapshot.md#symbol-12d807abff542678), [`_core_cache_dump`](../backend/report-cache-snapshot.md#symbol-cfd2d744b71ec67f), [`_core_cache_load`](../backend/report-cache-snapshot.md#symbol-dae403294c0d9423), [`get_html_report`](../backend/report-priprava.md#symbol-e17a1623c1ed5743), [`get_html_report_status`](../backend/report-priprava.md#symbol-abdc3f0a008419a6) a [`_prepare_phase_message`](../backend/report-priprava.md#symbol-a537c682ae6bb202). Většina případů nahrazuje cache, builder, otisk dat a session atrapami přes `monkeypatch`; v pěti případech se otisk dat počítá skutečně nad dočasnou SQLite tabulkou tvaru `glucose_readings`. Žádný případ nepoužívá PostgreSQL ani HTTP klienta; jménem žádá jen vestavěnou fixture `monkeypatch`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Docstring doporučuje běh s `--noconftest`; případ o limitu doptávání ale potřebuje značku `rate_limit_on`, kterou podle svého docstringu vyhodnocuje nečtený `conftest.py`. Asynchronní případy mají dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 28 z 28). Konstanty `_GOOD_TOKEN` a `_BAD_TOKEN` jsou syntetické tokeny a atrapa uživatele má syntetický e-mail; hodnoty se na této stránce neopisují.

### Dohledatelné test cases

<a id="symbol-9c25094506b10257"></a>
#### 1. Druhé otevření téhož odkazu nespustí druhý výpočet

**ID:** `SYMBOL-9c25094506b10257` · **Funkce:** `125–135` · **Dekorátor:** ř. 124 · **Původní název:** `test_same_link_opened_twice_builds_once`

**Příprava:** [`_CacheHarness`](#symbol-050c0b3353c95e00) s výchozí revizí a oknem; jeden token z [`_token`](#symbol-a9d73d9996aec2d8); dvakrát `get`.

**Požadovaný assert contract:** Builder proběhl jednou (`builds == 1`) a stavy jsou `("MISS", "HIT")`.

**Meze:** Cache, builder, otisk dat a okno jsou atrapy; skutečné úložiště ani šifrování cache se neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-5ad195f427fce404"></a>
#### 2. Nový token pro stejná data dostane hotový artefakt

**ID:** `SYMBOL-5ad195f427fce404` · **Funkce:** `139–155` · **Dekorátor:** ř. 138 · **Původní název:** `test_new_token_same_data_reuses_cached_artifact`

**Příprava:** Dva tokeny (id 1 a 2, druhý o minutu později) se stejným uživatelem a obdobím.

**Požadovaný assert contract:** `builds == 1` a stavy `MISS`, `HIT`.

**Meze:** Docstring uvádí, že platnost odkazu se dosazuje až po vytažení z cache; to test neověřuje. Atrapy jako v prvním případu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-4d3cc96462052ce3"></a>
#### 3. Čtyři souběžné žádosti o tentýž report se sestaví jednou

**ID:** `SYMBOL-4d3cc96462052ce3` · **Funkce:** `159–174` · **Dekorátor:** ř. 158 · **Původní název:** `test_concurrent_requests_still_build_once`

**Příprava:** Builder nahrazen vnořenou [`test_concurrent_requests_still_build_once.slow_build`](#symbol-9881eff670b0fbdc) (čeká 0,1 s); čtyři souběžná `get` přes `asyncio.gather`.

**Požadovaný assert contract:** `builds == 1` a mezi výsledky jsou právě tři `HIT`.

**Meze:** Jeden proces a jedna smyčka událostí; zámky mezi procesy se neověřují. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b715867be52d367c"></a>
#### 4. Změna otisku dat vynutí nový výpočet a nový obsah

**ID:** `SYMBOL-b715867be52d367c` · **Funkce:** `181–194` · **Dekorátor:** ř. 180 · **Původní název:** `test_data_change_invalidates_cache`

**Příprava:** Po prvním `get` se revize změní na `rev-2` a atrapa builderu vrací nový obsah.

**Požadovaný assert contract:** `builds == 2`, druhý stav `MISS`, artefakty se liší a druhý obsahuje „v2“.

**Meze:** Revize je zadaná ručně; skutečný výpočet otisku ověřují případy nad SQLite níže. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-cfbc0adea7aa4e73"></a>
#### 5. Po místní půlnoci je to jiné okno a cache se nepoužije

**ID:** `SYMBOL-cfbc0adea7aa4e73` · **Funkce:** `198–212` · **Dekorátor:** ř. 197 · **Původní název:** `test_midnight_rollover_invalidates_cache`

**Příprava:** Po prvním `get` se klíč okna změní z `2026-08-04` na `2026-08-05`.

**Požadovaný assert contract:** `builds == 2` a druhý stav `MISS`.

**Meze:** Okno je zadané ručně; produkční [`_report_window_key`](../backend/report-cache.md#symbol-0d41d0476a4585ef) se zde nespouští. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-1f6d276349e508cf"></a>
#### 6. Česká a anglická verze reportu nesdílejí záznam cache

**ID:** `SYMBOL-1f6d276349e508cf` · **Funkce:** `216–225` · **Dekorátor:** ř. 215 · **Původní název:** `test_locale_is_not_shared`

**Příprava:** Stejný token, `get` s jazykem `cs` a potom `en`.

**Požadovaný assert contract:** `builds == 2` a druhý stav `MISS`.

**Meze:** Atrapy jako v prvním případu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-685061f26c4ad27d"></a>
#### 7. Report za 14 a za 90 dní nesdílí záznam cache

**ID:** `SYMBOL-685061f26c4ad27d` · **Funkce:** `229–238` · **Dekorátor:** ř. 228 · **Původní název:** `test_different_period_is_not_shared`

**Příprava:** Tokeny s obdobím 14 a 90 dní (id 1 a 2).

**Požadovaný assert contract:** `builds == 2` a druhý stav `MISS`.

**Meze:** Atrapy jako v prvním případu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-29fc1cc77c510ff5"></a>
#### 8. Klíč cache závisí na uživateli, období, jazyce, datech a okně, ne na tokenu

**ID:** `SYMBOL-29fc1cc77c510ff5` · **Funkce:** `241–257` · **Původní název:** `test_cache_key_ignores_token_but_not_data`

**Příprava:** Přímé volání [`_report_cache_key`](../backend/report-cache.md#symbol-60ee24e11ed2b781) s uživatelem 1, 14 dny, jazykem `cs`, revizí `rev-1` a oknem `2026-08-04`.

**Požadovaný assert contract:** Klíč je deterministický. Liší se při změně revize, okna, jazyka, období na 90, uživatele na 2 i s `kind="data"`. Začíná `u1-`.

**Meze:** Komentář uvádí, že na klíči vázaném na uživatele stojí invalidace i mazání podle GDPR; test ověřuje jen předponu `u1-`, mazání ne. Token mezi argumenty funkce není, takže „nezávisí na tokenu“ test dokládá tvarem volání, ne porovnáním dvou tokenů. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d05836f1f9041f09"></a>
#### 9. Z otisku dat jsou vyloučené jen tabulky připojení a výstupní metadata, klinická data ne

**ID:** `SYMBOL-d05836f1f9041f09` · **Funkce:** `263–283` · **Původní název:** `test_sync_bookkeeping_is_out_of_revision_but_clinical_data_is_in`

**Příprava:** Množina `_REVISION_EXCLUDED_TABLES` z `report_html`.

**Požadovaný assert contract:** Obsahuje `dexcom_connections`, `libre_connections`, `garmin_connections`, `oura_tokens`, `garmin_ciq_agg_state`, `report_tokens`, `report_snapshots` a `audit_logs`. Neobsahuje 13 tabulek klinických dat: `glucose_readings`, `insulin_doses`, `meal_events`, `meals`, `user_profiles`, `rescue_events`, `lab_results`, `hba1c_readings`, `weight_readings`, `blood_pressure_readings`, `sensor_sessions`, `garmin_daily_data` a `health_connect_daily`.

**Meze:** Kontroluje jen vyjmenované tabulky; další položky množiny se neposuzují. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ecadf7d4fd92de0d"></a>
#### 10. Report nečte modely vyloučených tabulek připojení

**ID:** `SYMBOL-ecadf7d4fd92de0d` · **Funkce:** `286–296` · **Původní název:** `test_excluded_bookkeeping_tables_are_really_unused_by_the_report`

**Příprava:** Text souborů `routers/export_report.py` a `routers/report_html.py`.

**Požadovaný assert contract:** Text neobsahuje jména `DexcomConnection`, `LibreConnection`, `GarminConnection`, `OuraToken` ani `GarminCiqAggState`.

**Meze:** Textová kontrola jména v jednom souboru routeru a v šabloně; nepřímé čtení tabulek jiným modulem nevylučuje. Tabulky `report_tokens`, `report_snapshots` a `audit_logs` se zde nekontrolují. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-dc344f7f1b864c72"></a>
#### 11. Náhled v aplikaci a HTML report sdílejí jeden výpočet jádra

**ID:** `SYMBOL-dc344f7f1b864c72` · **Funkce:** `348–358` · **Dekorátor:** ř. 347 · **Původní název:** `test_preview_and_html_report_share_one_core_build`

**Příprava:** [`_CoreHarness`](#symbol-b17f8afcced5092f) (atrapa jádra, otisku, okna a úložiště); atrapa uživatele s id 1 a syntetickým e-mailem; třikrát [`build_report_data_cached`](../backend/report-cache-snapshot.md#symbol-12d807abff542678) za 14 dní, jazyk `cs`, s [`_ProfileDb`](#symbol-62fce7500b78b2cc).

**Požadovaný assert contract:** Atrapa jádra proběhla jednou (`calls == 1`).

**Meze:** Tři volání jdou touž funkcí; skutečný endpoint náhledu ani HTML report se nevolá. Dump a parse obálky jsou atrapy. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b7a099da197eb46d"></a>
#### 12. Sdílené jádro se po změně dat spočítá znovu

**ID:** `SYMBOL-b7a099da197eb46d` · **Funkce:** `362–372` · **Dekorátor:** ř. 361 · **Původní název:** `test_core_cache_recomputes_after_data_change`

**Příprava:** Dvě volání [`build_report_data_cached`](../backend/report-cache-snapshot.md#symbol-12d807abff542678), mezi nimi revize `rev-2`.

**Požadovaný assert contract:** `calls == 2`.

**Meze:** Revize je zadaná ručně. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-851d5d48d5eadb2d"></a>
#### 13. Chyba čtení cache nezpůsobí chybějící report

**ID:** `SYMBOL-851d5d48d5eadb2d` · **Funkce:** `376–388` · **Dekorátor:** ř. 375 · **Původní název:** `test_core_cache_failure_never_hides_the_report`

**Příprava:** Čtení cache nahrazeno vnořenou [`test_core_cache_failure_never_hides_the_report.boom`](#symbol-679d6f030d95ffb9), která vyhodí `OSError` „disk plný“.

**Požadovaný assert contract:** Volání vrátí data s `marker == "core"` a jádro proběhlo jednou.

**Meze:** Ověřuje jen chybu čtení, ne chybu zápisu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2069ad7e15b55e2c"></a>
#### 14. Tři souběžná volání jádra se spočítají jednou

**ID:** `SYMBOL-2069ad7e15b55e2c` · **Funkce:** `392–408` · **Dekorátor:** ř. 391 · **Původní název:** `test_concurrent_core_requests_build_once`

**Příprava:** Jádro nahrazeno [`test_concurrent_core_requests_build_once.slow_core`](#symbol-c2c7c3a1512190ef) (čeká 0,1 s); tři souběžná volání [`build_report_data_cached`](../backend/report-cache-snapshot.md#symbol-12d807abff542678).

**Požadovaný assert contract:** `calls == 1`.

**Meze:** Jeden proces a jedna smyčka událostí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-cd8126dd60c834b9"></a>
#### 15. Zásah cache jádra obnoví kontext buildu i u volajícího

**ID:** `SYMBOL-cd8126dd60c834b9` · **Funkce:** `412–475` · **Dekorátor:** ř. 411 · **Původní název:** `test_core_cache_hit_restores_context_for_the_caller`

**Příprava:** Atrapa jádra [`test_core_cache_hit_restores_context_for_the_caller.fake_core`](#symbol-dbec05c78d4fa067) nastaví kontext buildu: zónu Europe/Prague, jazyk `cs`, primární CGM `dexcom_g7` a dva segmenty [`_CgmSegment`](../backend/report-cgm-vyber-a-pokryti.md#symbol-4af39845410c0ba4) (`libre_ble` do 20. 7. 2026 s 1 440 čteními za den, `dexcom_g7` od něj s 288). Vrátí [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s `advanced={"ok": True}`. Úložiště je slovník přes dvě lambdy; skutečná obálka (dump, parse a dosazení kontextu) se nepodvrhuje. Po prvním volání se kontext vrátí na výchozí hodnoty.

**Požadovaný assert contract:** Jádro proběhlo jednou; `advanced == {"ok": True}`; primární CGM je `dexcom_g7`; zdroje segmentů `["libre_ble", "dexcom_g7"]` a začátek druhého je hranice; zóna má klíč `Europe/Prague`.

**Meze:** Obnovení jazyka se po zásahu nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-53ff573becdcdf88"></a>
#### 16. Obálka cache jádra vrátí data i kontext buildu

**ID:** `SYMBOL-53ff573becdcdf88` · **Funkce:** `478–530` · **Původní název:** `test_core_cache_envelope_roundtrip_keeps_report_context`

**Příprava:** Nastaví kontext (zóna Europe/Prague, jazyk `en`, primární `dexcom_g7`, segmenty `libre_ble` a `dexcom_g7` s 1 440 a 288 očekávanými čteními za den) a [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s `advanced={"x": 1}`; [`_core_cache_dump`](../backend/report-cache-snapshot.md#symbol-cfd2d744b71ec67f), reset kontextu a [`_core_cache_load`](../backend/report-cache-snapshot.md#symbol-dae403294c0d9423).

**Požadovaný assert contract:** Obnovená data mají `advanced == {"x": 1}` a 14 dní; zóna `Europe/Prague`, jazyk `en`, primární `dexcom_g7`, zdroje segmentů v pořadí, první segment bez začátku s koncem na hranici, druhý s 288 čteními za den. Obálka s verzí `"v":999` místo `"v":1` vrátí `None`.

**Meze:** Komentář (ř. 518–523) vysvětluje úklid kontextu na konci testu (jazyk zpět na `cs`), protože dřív ovlivnil `test_report_misc_2026_07.py` (modul 6); úklid je kód testu, ne aserce. Formát obálky se mimo verzi nečte. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-517de6f54eba1cea"></a>
#### 17. Událost jídla nemá sloupec sacharidů, katalog jídel ano

**ID:** `SYMBOL-517de6f54eba1cea` · **Funkce:** `536–549` · **Původní název:** `test_meal_event_has_no_carbs_column`

**Příprava:** Modely `Meal` a `MealEvent`.

**Požadovaný assert contract:** `MealEvent` nemá atribut `carbs_grams`; `Meal` má `carbs_grams`, `default_portion_value` a `default_portion_unit`.

**Meze:** Docstring tvrdí, že `estimated_carbs` je v DB vždy prázdný a sacharidy přepočítává `services/dose_enrichment.resolve_meal_carbs`; to test neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-782af4eb75c384fd"></a>
#### 18. Builder reportu odkazuje jen na existující atributy čtyř modelů

**ID:** `SYMBOL-782af4eb75c384fd` · **Funkce:** `552–573` · **Původní název:** `test_report_never_touches_a_nonexistent_model_attribute`

**Příprava:** Text `routers/export_report.py`; regulární výraz `Model.atribut` pro `MealEvent`, `Meal`, `GlucoseReading` a `InsulinDose`.

**Požadovaný assert contract:** Seznam chybějících atributů je prázdný.

**Meze:** Jen čtyři modely a jen zápis jméno modelu, tečka, atribut s malým počátečním písmenem; přístup přes instanci nebo `getattr` se nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e338046f4d50298d"></a>
#### 19. Selhaná sekce je v HTML reportu vidět

**ID:** `SYMBOL-e338046f4d50298d` · **Funkce:** `576–600` · **Původní název:** `test_degraded_section_is_visible_in_the_html_report`

**Příprava:** [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s `quality.degraded_sections=["nutrition: AttributeError"]`; [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) česky; potom totéž s prázdným seznamem.

**Požadovaný assert contract:** První HTML obsahuje „nutrition: AttributeError“ a „nepodařilo spočítat“; druhé „nepodařilo spočítat“ neobsahuje.

**Meze:** Jedna sekce a jen čeština. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a6f1aff13e06b745"></a>
#### 20. Vývojové debug logy reportu jsou ve výchozím stavu vypnuté

**ID:** `SYMBOL-a6f1aff13e06b745` · **Funkce:** `606–615` · **Původní název:** `test_debug_logs_are_off_by_default`

**Příprava:** Konstanta `_REPORT_DEBUG_LOGS` a text `routers/export_report.py`.

**Požadovaný assert contract:** `_REPORT_DEBUG_LOGS is False` a žádný řádek se značkou `MEAL_DEBUG` nebo `EATING_WINDOW_DEBUG` zároveň neobsahuje `logger.`.

**Meze:** Podle zprávy aserce se logy zapínají proměnnou `REPORT_DEBUG_LOGS`; test prostředí nenastavuje, takže výsledek závisí na prostředí běhu. Kontrola je po řádcích textu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-112499971d0d7954"></a>
#### 21. Zrychlený výpočet doby zotavení dává stejné výsledky jako původní

**ID:** `SYMBOL-112499971d0d7954` · **Funkce:** `658–687` · **Původní název:** `test_add_recovery_times_is_identical_to_the_original`

**Příprava:** Řada 6 000 měření po 1 min od 1. 5. 2026 (náhodná procházka se semínkem 20260804, krok N(0; 0,45), meze 2,2–15,0 mmol/l, zaokrouhleno na 0,1), k tomu duplicitní časy každého 97. měření a 10 měření 3,5 mmol/l v minutách 1 000–1 009. Události z [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) nad seřazenou řadou; kopie projdou referenční [`_reference_add_recovery_times`](#symbol-8f5222a9f1664468) a produkční [`_add_recovery_times`](../backend/report-epizody-zotaveni-frekvence.md#symbol-d3d589d35f83e7f3).

**Požadovaný assert contract:** Aspoň jedna hypo událost existuje a seznamy `recovery_time_min` obou výpočtů se rovnají. Prázdné vstupy (bez událostí, bez měření) nevyhodí výjimku.

**Meze:** Docstring uvádí zrychlení z 9,4 s na 0,13 s; čas test neměří. Jedna řada; jde o shodu s referencí opsanou v testu, ne o klinickou správnost doby zotavení. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-e868c302df483139"></a>
#### 22. „Jídlo v posledních 2 h“ přes bisect odpovídá původní smyčce

**ID:** `SYMBOL-e868c302df483139` · **Funkce:** `690–710` · **Původní název:** `test_within_last_2h_matches_the_original_any_loop`

**Příprava:** 200 seřazených časů jídel a 2 000 vzorků v rozsahu 20 000 min od 1. 6. 2026 (semínko 7); ke každému jídlu hraniční vzorky: čas jídla, +1 s, +2 h, +2 h 1 s a −1 s.

**Požadovaný assert contract:** Pro každý vzorek t se `any(0 < t − jídlo ≤ 7200 s)` rovná porovnání dvou `bisect_left`, tedy jídlu v intervalu [t − 2 h, t).

**Meze:** Případ nevolá produkční funkci; porovnává dva výrazy zapsané přímo v testu, takže nedokládá, že produkce používá právě tento výraz. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-319e36e21a5338d4"></a>
#### 23. Kvantum horizontu otisku je delší než perioda CGM pollu

**ID:** `SYMBOL-319e36e21a5338d4` · **Funkce:** `778–791` · **Původní název:** `test_revision_horizon_is_quantized_above_the_cgm_period`

**Příprava:** Konstanta `_REVISION_HORIZON_QUANTUM_SECONDS` a [`_revision_horizon`](../backend/report-cache.md#symbol-7351b30261849d68) pro 4. 8. 2026 10:00 UTC.

**Požadovaný assert contract:** Kvantum je větší než 300 s. Horizont pro výchozí čas a pro výchozí čas + (kvantum − 1 s) je stejný, pro výchozí čas + kvantum větší a horizont není pozdější než vstup.

**Meze:** Hodnota kvanta se zde nečetla; test ověřuje jen nerovnosti. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b57122ae64521e45"></a>
#### 24. Tabulka bez `created_at` se v otisku časově nefiltruje

**ID:** `SYMBOL-b57122ae64521e45` · **Funkce:** `794–801` · **Původní název:** `test_table_without_created_at_is_never_time_filtered`

**Příprava:** Tabulka `weird` jen se sloupci `user_id` a `updated_at`.

**Požadovaný assert contract:** [`_revision_time_filter`](../backend/report-cache.md#symbol-a3ac1b4fc4de981f) vrátí `None`.

**Meze:** Docstring tvrdí, že se taková tabulka počítá celá; test ověřuje jen návrat `None`, ne použití v otisku. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-843e26f911f5e49d"></a>
#### 25. Nové měření za horizontem otisk nezmění

**ID:** `SYMBOL-843e26f911f5e49d` · **Funkce:** `805–821` · **Dekorátor:** ř. 804 · **Původní název:** `test_new_cgm_reading_after_horizon_keeps_the_revision`

**Příprava:** [`_revision_fixture`](#symbol-b25b07f8b54b8838) (SQLite v paměti); `Base` v `report_html` nahrazeno metadaty s touto tabulkou; [`_seed_history`](#symbol-d034724f87937779) a [`_SqlDb`](#symbol-9f02f91593918a60); otisk [`_report_data_revision`](../backend/report-cache.md#symbol-8fe8c6964746c926) pro uživatele 1, vložení řádku s `created_at`, `updated_at` i `timestamp` = teď a nový otisk.

**Požadovaný assert contract:** Otisky se rovnají.

**Meze:** Jedna tabulka a SQLite místo PostgreSQL; ostatní tabulky produkčních metadat se nepočítají. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-cbc224c5246f5b33"></a>
#### 26. Smazání řádku uvnitř okna otisk změní

**ID:** `SYMBOL-cbc224c5246f5b33` · **Funkce:** `825–841` · **Dekorátor:** ř. 824 · **Původní název:** `test_hard_delete_inside_window_still_changes_the_revision`

**Příprava:** Jako v předchozím případu; místo vložení se smaže řádek s `id == 5`.

**Požadovaný assert contract:** Otisky se liší.

**Meze:** Docstring a komentář spojují případ s AUD7-014 (šifrovaná cache nesmí dál vydávat smazaná zdravotní data); test ověřuje jen změnu otisku, ne obsah ani šifrování cache. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-aa2a8a801cf1de83"></a>
#### 27. Úprava řádku uvnitř okna otisk změní

**ID:** `SYMBOL-aa2a8a801cf1de83` · **Funkce:** `845–859` · **Dekorátor:** ř. 844 · **Původní název:** `test_update_inside_window_still_changes_the_revision`

**Příprava:** Jako výše; řádku `id == 5` se nastaví `updated_at` = teď.

**Požadovaný assert contract:** Otisky se liší.

**Meze:** Jedna tabulka a SQLite. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-aa04659447a69637"></a>
#### 28. Zpětně doplněná historie otisk změní hned

**ID:** `SYMBOL-aa04659447a69637` · **Funkce:** `863–880` · **Dekorátor:** ř. 862 · **Původní název:** `test_backfilled_history_invalidates_immediately`

**Příprava:** Jako výše; vloží se řádek s `created_at` = teď a `timestamp` o 3 dny dříve.

**Požadovaný assert contract:** Otisky se liší.

**Meze:** Jedna tabulka a SQLite. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e2b2fa79898f8884"></a>
#### 29. Celá cesta cache: nové měření je zásah, smazání vynutí přepočet

**ID:** `SYMBOL-e2b2fa79898f8884` · **Funkce:** `918–942` · **Dekorátor:** ř. 917 · **Původní název:** `test_end_to_end_hit_after_new_reading_miss_after_delete`

**Příprava:** [`_RealRevisionHarness`](#symbol-7700ca11faf6f211) (skutečný otisk nad SQLite, atrapy builderu, okna a úložiště); historie, token a [`_SqlDb`](#symbol-9f02f91593918a60).

**Požadovaný assert contract:** První `get` je `MISS` s jedním buildem. Po vložení měření „teď“ je `HIT` a stále jeden build. Po smazání řádku `id == 5` je `MISS` a `builds == 2`.

**Meze:** Builder a úložiště jsou atrapy; šifrování cache se neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-f20fd7d13653dbd1"></a>
#### 30. Report v cache se zobrazí rovnou bez předstránky

**ID:** `SYMBOL-f20fd7d13653dbd1` · **Funkce:** `1110–1123` · **Dekorátor:** ř. 1109 · **Původní název:** `test_cached_report_never_shows_the_interstitial`

**Příprava:** [`_Preload`](#symbol-5a505cd5a5c15587) bez zpoždění; `prime` uloží artefakt do cache; `open` s HTML hlavičkou Accept.

**Požadovaný assert contract:** Stav `200`; tělo obsahuje „REPORT-BODY“ a neobsahuje hlášku předstránky o přípravě reportu (test hledá její první slovo); `builds == 1` a záznam přístupu proběhl jednou (`accesses == 1`).

**Meze:** Ověření tokenu, jazyk, DB a záznam přístupu ([`_record_access`](../backend/report-vstupy.md#symbol-b74bec27e1bd15d5)) jsou atrapy; skutečný audit se nezapisuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-22bbdbfc1de91fd2"></a>
#### 31. Studený start odpoví hned předstránkou

**ID:** `SYMBOL-22bbdbfc1de91fd2` · **Funkce:** `1127–1149` · **Dekorátor:** ř. 1126 · **Původní název:** `test_cold_start_answers_immediately_with_the_interstitial`

**Příprava:** [`_Preload`](#symbol-5a505cd5a5c15587) se zpožděním builderu 2,0 s; měření času `open`.

**Požadovaný assert contract:** Stav `202`, odpověď za méně než 1,0 s, tělo obsahuje nadpis předstránky, který oznamuje, že se váš report připravuje, a „GlucoBite“ a neobsahuje „REPORT-BODY“; záznam přístupu 0×. Po `drain` je `builds == 1` a další `open` vrátí `200` s obsahem reportu.

**Meze:** Mez 1,0 s závisí na stroji; jen jeden jazyk (`cs` z atrapy). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-1bb35e2ab80ec2a1"></a>
#### 32. Předstránka nemá token v těle, titulku ani hlavičkách a viditelný text nemá „mmol“ ani procenta

**ID:** `SYMBOL-1bb35e2ab80ec2a1` · **Funkce:** `1153–1175` · **Dekorátor:** ř. 1152 · **Původní název:** `test_interstitial_leaks_neither_token_nor_phi`

**Příprava:** Předstránka studeného startu (zpoždění 2,0 s); potom `drain`.

**Požadovaný assert contract:** Hodnota `_GOOD_TOKEN` není v těle ani v hlavičkách odpovědi; titulek ji neobsahuje ani slovo „token“. Tělo má `meta` `referrer` s hodnotou `no-referrer` a skript `_PREPARE_JS` obsahuje „no-referrer“. Viditelný text podle [`_visible_text`](#symbol-a8b0fc39c9366e10) neobsahuje „mmol“, „REPORT-BODY“, číslo s procentem ani „Hotovo z“. Hlavička `cache-control` je `no-store` a `x-robots-tag` obsahuje `noindex`.

**Meze:** Token je jen v cestě požadavku; jiné cesty úniku (například logy) se neověřují. Viditelný text nezahrnuje obsah `noscript`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d101e2102a830b46"></a>
#### 33. Dva neplatné odkazy dostanou stejnou lidskou větu

**ID:** `SYMBOL-d101e2102a830b46` · **Funkce:** `1179–1196` · **Dekorátor:** ř. 1178 · **Původní název:** `test_invalid_and_revoked_links_get_one_human_sentence`

**Příprava:** `open` s `_BAD_TOKEN` a s dalším neplatným řetězcem; atrapa ověření tokenu vyhodí `HTTPException` 404 pro cokoli kromě `_GOOD_TOKEN`.

**Požadovaný assert contract:** Oba stavy `404` a těla se rovnají. Tělo obsahuje „Odkaz na report už není platný“ a „vygeneroval nový odkaz“ a neobsahuje „Traceback“, „HTTPException“, „report.not_found“, hodnotu `_BAD_TOKEN`, „500“ ani „404“. Builder se nespustil.

**Meze:** Atrapa ověření nerozlišuje vypršený a odvolaný token, takže stejné tělo dokládá jen pro dva neplatné vstupy téže třídy; rozlišení v produkčním [`_validate_token`](../backend/report-vstupy.md#symbol-e4c0f2930c0dcc9d) se zde nespouští. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-48c1b2b9b65ceab2"></a>
#### 34. Strojový klient dostane report synchronně jako dřív

**ID:** `SYMBOL-48c1b2b9b65ceab2` · **Funkce:** `1200–1213` · **Dekorátor:** ř. 1199 · **Původní název:** `test_machine_clients_keep_the_original_synchronous_behaviour`

**Příprava:** `open` s `Accept: */*`; potom s `_BAD_TOKEN` a `Accept: application/json`.

**Požadovaný assert contract:** Stav `200`, tělo s obsahem reportu a `builds == 1`; u neplatného tokenu výjimka `HTTPException` s kódem `404`.

**Meze:** Jen dvě hodnoty hlavičky Accept. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-631660033632a682"></a>
#### 35. Deset otevřených záložek spustí jeden výpočet

**ID:** `SYMBOL-631660033632a682` · **Funkce:** `1217–1228` · **Dekorátor:** ř. 1216 · **Původní název:** `test_ten_open_tabs_start_exactly_one_build`

**Příprava:** Zpoždění builderu 1,0 s; desetkrát `open`, potom `drain`.

**Požadovaný assert contract:** Každá odpověď má stav `202`; `builds == 1`.

**Meze:** Jeden proces. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-970643a25c29ab61"></a>
#### 36. Stav doptávání je „ready“ až s hotovým artefaktem

**ID:** `SYMBOL-970643a25c29ab61` · **Funkce:** `1232–1247` · **Dekorátor:** ř. 1231 · **Původní název:** `test_status_endpoint_says_ready_only_when_it_really_is`

**Příprava:** Studený start (zpoždění 1,0 s), `status` před a po `drain`.

**Požadovaný assert contract:** Před: `state == "working"`, neprázdné `message` a chybí `percent`, `name`, `glucose`, `tir` i `html`. Po: odpověď je přesně `{"state": "ready"}`.

**Meze:** Kontroluje jen vyjmenované klíče. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d30161fa00e4be6c"></a>
#### 37. Stav doptávání odmítne neplatný odkaz dřív, než cokoli spočítá

**ID:** `SYMBOL-d30161fa00e4be6c` · **Funkce:** `1251–1262` · **Dekorátor:** ř. 1250 · **Původní název:** `test_status_endpoint_honours_revocation`

**Příprava:** `status` s `_BAD_TOKEN`.

**Požadovaný assert contract:** `HTTPException` s kódem `404`, builder se nespustil a `_REPORT_PREPARE_TASKS` je prázdné.

**Meze:** Odvolání je atrapa (404 pro cokoli kromě `_GOOD_TOKEN`). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-eafd5756ca3c3681"></a>
#### 38. Opakované selhání na pozadí skončí srozumitelnou chybovou stránkou

**ID:** `SYMBOL-eafd5756ca3c3681` · **Funkce:** `1266–1281` · **Dekorátor:** ř. 1265 · **Původní název:** `test_repeated_background_failure_ends_with_a_human_error_page`

**Příprava:** Builder vyhodí `RuntimeError` „rozbity build“; první `open`, `drain`, druhé `open`.

**Požadovaný assert contract:** První odpověď `202`, druhá `503`; tělo obsahuje „Report se teď nepodařilo připravit“ a „zkuste prosím načíst stránku“ a neobsahuje text výjimky ani „RuntimeError“.

**Meze:** Docstring uvádí, že druhý pokus jde synchronně; test to dokládá jen výsledným stavem. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-16ee3e319a763f3c"></a>
#### 39. Předstránka funguje i bez JavaScriptu

**ID:** `SYMBOL-16ee3e319a763f3c` · **Funkce:** `1285–1296` · **Dekorátor:** ř. 1284 · **Původní název:** `test_page_works_without_javascript`

**Příprava:** Předstránka studeného startu (zpoždění 1,0 s).

**Požadovaný assert contract:** Tělo obsahuje `noscript` s `meta http-equiv="refresh"`; před prvním `noscript` žádný takový `meta` není; tělo obsahuje „načtěte ji prosím ručně“.

**Meze:** Skutečný prohlížeč se nespouští. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-849311c6bb05b4be"></a>
#### 40. Každá fáze builderu má českou i anglickou větu

**ID:** `SYMBOL-849311c6bb05b4be` · **Funkce:** `1299–1318` · **Původní název:** `test_every_real_build_phase_has_a_truthful_sentence`

**Příprava:** `report_jobs.PHASES` a [`_prepare_phase_message`](../backend/report-priprava.md#symbol-a537c682ae6bb202).

**Požadovaný assert contract:** Každý klíč fáze je v `_PREPARE_PHASE_TEXT_CS` i `_PREPARE_PHASE_TEXT_EN`. Bez stavu i s prázdným stavem funkce vrátí `_PREPARE_PHASE_FALLBACK_CS`; cizí report ve fázi `data` vrátí větu fáze `queued`; neznámá fáze vrátí záložní větu.

**Meze:** Pravdivost vět vůči skutečnému běhu se neověřuje, jen existence klíčů a výběr věty. Druhý argument funkce je vždy `True`; jeho význam se zde nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-189e2d37299fce99"></a>
#### 41. Doptávání nespotřebuje limit samotného reportu

**ID:** `SYMBOL-189e2d37299fce99` · **Funkce:** `1322–1350` · **Dekorátor:** ř. 1321 · **Původní název:** `test_status_polling_does_not_eat_the_reports_own_rate_limit`

**Příprava:** Značka `@pytest.mark.rate_limit_on`; vyčištěné kbelíky limiteru; 40× [`public_report_status_rate_limit`](../backend/bezpecnost-zaklad.md#symbol-327402cbc80d32d9) a potom 1× [`public_report_rate_limit`](../backend/bezpecnost-zaklad.md#symbol-72498803743cc3ce); po vyčištění 31× limit reportu.

**Požadovaný assert contract:** Po 40 doptáních se report otevře bez výjimky. Nejpozději při 31. volání limitu reportu vznikne `HTTPException` s kódem `429`.

**Meze:** Docstring uvádí stejný kbelík podle IP adresy; test to neověřuje. Bez zapnutého limiteru (`rl._ENABLED`) se případ přeskočí. Hodnota 30 za minutu je z komentáře. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-3f15aa69d8bd1b53"></a>
#### 42. Stav cizí úlohy nemá její období ani časy a počítadlo předstránky začíná na nule

**ID:** `SYMBOL-3f15aa69d8bd1b53` · **Funkce:** `1353–1373` · **Původní název:** `test_foreign_job_never_leaks_its_timings_into_our_page`

**Příprava:** Do `report_jobs._ACTIVE` se přidá `ReportJob` uživatele 99 (90 dní, `cs`); `current_status` pro uživatele 1 a 14 dní; [`_report_pending_response`](../backend/report-priprava.md#symbol-00a2c94d832874b5) s tímto stavem. Úloha se v `finally` odebere.

**Požadovaný assert contract:** Stav existuje, `same_report` je `False` a chybí `period_days`, `started_at`, `started_hhmm`, `elapsed_s`, `eta_s`, `percent` i `typical_s`. Stránka obsahuje `data-elapsed="0"` a „Čekáme na volnou kapacitu serveru“.

**Meze:** Ověřuje jen vyjmenované klíče a jednu cizí úlohu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2743ac0a544adf7d"></a>
#### 43. Počet úloh přípravy na pozadí má strop

**ID:** `SYMBOL-2743ac0a544adf7d` · **Funkce:** `1376–1380` · **Původní název:** `test_background_prepare_tasks_are_capped`

**Příprava:** Konstanta `_REPORT_PREPARE_MAX_TASKS`.

**Požadovaný assert contract:** `1 <= _REPORT_PREPARE_MAX_TASKS <= 8`.

**Meze:** Docstring zdůvodňuje strop spojením do DB na úlohu; test ověřuje jen rozsah hodnoty. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2e591c5e14d46ff1"></a>
#### 44. Při plném stropu se úloha odloží, ne zahodí

**ID:** `SYMBOL-2e591c5e14d46ff1` · **Funkce:** `1384–1399` · **Dekorátor:** ř. 1383 · **Původní název:** `test_capacity_cap_defers_instead_of_dropping`

**Příprava:** Zpoždění 0,4 s a strop nastavený na 0; `open`; potom strop 4, `status` a `drain`.

**Požadovaný assert contract:** První odpověď `202` bez úlohy a bez buildu. Po zvýšení stropu `status` vrátí `working` a po `drain` je `builds == 1`.

**Meze:** Strop je měněn přes `monkeypatch`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-cache-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_cache_2026_08.py` · **Umístění:** `1–1399` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje incident 4. 8. 2026 (report za 90 dní se počítal třikrát po 17 s), tři příčiny a pravidlo, že cache nesmí vrátit report starší než poslední změna dat. Doporučuje běh z adresáře `backend/` s `--noconftest` a proměnnými prostředí, jejichž hodnoty jsou v docstringu vynechané; je to projektový pokyn, ne zde provedený běh. Importuje `export_report` jako `er`; další importy jsou uprostřed souboru (`sqlalchemy` na ř. 726–729, `json`, `time`, `HTTPException` a `Request` na ř. 962–966). Konstanty `_GOOD_TOKEN` a `_BAD_TOKEN` (ř. 969–970, syntetické tokeny; komentář uvádí, že první záměrně vypadá jako skutečný bearer token) nemají vlastní identitu. Číslování oddílů v komentářích se opakuje (5 a 6 dvakrát); na kód to nemá vliv. Nemá `pytestmark`; asynchronní případy mají `@pytest.mark.asyncio` a jeden synchronní případ `@pytest.mark.rate_limit_on`.

<a id="symbol-3a737584da705e1e"></a>
#### `_import_report_html`

**ID:** `SYMBOL-3a737584da705e1e` · **Umístění:** `49–56` · **Role:** pomocná definice

Bez vstupu. Importuje `routers.report_html`; při `SyntaxError` (podle docstringu Python starší než 3.12) zavolá `pytest.skip`. Vrátí modul. Podle výskytu jména ve zdroji ho používá 37 z 44 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 19, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 42, 43, 44).

<a id="symbol-4235631b6de60ab5"></a>
#### `_FakeDb`

**ID:** `SYMBOL-4235631b6de60ab5` · **Umístění:** `59–67` · **Role:** pomocná definice

Atrapa session s jedinou metodou `scalar`; docstring: token je stále platný a zóna pražská. Podle výskytu jména ve zdroji ho žádný z 44 případů modulu nevolá přímo; používají ho helpery [`_CacheHarness`](#symbol-050c0b3353c95e00), [`_Preload`](#symbol-5a505cd5a5c15587).

<a id="symbol-0323e88e213c6659"></a>
#### `_FakeDb.__init__`

**ID:** `SYMBOL-0323e88e213c6659` · **Umístění:** `62–63` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-4235631b6de60ab5)

Nastaví počítadlo `scalars_returned` na 0.

<a id="symbol-54ec45d4bd8b868f"></a>
#### `_FakeDb.scalar`

**ID:** `SYMBOL-54ec45d4bd8b868f` · **Umístění:** `65–67` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-4235631b6de60ab5)

Ignoruje argumenty, zvýší počítadlo a vrátí řetězec `Europe/Prague`.

<a id="symbol-a9d73d9996aec2d8"></a>
#### `_token`

**ID:** `SYMBOL-a9d73d9996aec2d8` · **Umístění:** `70–74` · **Role:** pomocná definice

Vstupy: čas založení a pojmenované `token_id` (1), `user_id` (1) a `period_days` (14). Vrátí `SimpleNamespace` záznamu tokenu s `expires_at` o 2 dny později; hodnotu tokenu nenese. Podle výskytu jména ve zdroji ho používá 8 z 44 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 29); dále helpery [`_Preload`](#symbol-5a505cd5a5c15587).

<a id="symbol-050c0b3353c95e00"></a>
#### `_CacheHarness`

**ID:** `SYMBOL-050c0b3353c95e00` · **Umístění:** `77–118` · **Role:** pomocná definice

Harness kolem produkční [`_get_or_build_report_artifact`](../backend/report-priprava.md#symbol-efb161e3805ce4de): podvržená cache a builder; počítá skutečná volání builderu. Podle výskytu jména ve zdroji ho používá 7 z 44 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-fc476554bb1e53ec"></a>
#### `_CacheHarness.__init__`

**ID:** `SYMBOL-fc476554bb1e53ec` · **Umístění:** `84–115` · **Role:** pomocná definice · **Vlastník:** [`_CacheHarness`](#symbol-050c0b3353c95e00)

Vstupy: modul `report_html`, `monkeypatch`, revize (`rev-1`) a okno (`2026-08-04`). Uloží počítadlo `builds`, slovník `store` a obsah `payload`. Přes `monkeypatch` nahradí `_build_report_artifact`, `_report_data_revision`, `_report_window_key`, `_read_cached_artifact` a `_write_cached_artifact` vnořenými funkcemi a `_purge_expired_report_cache_sync` lambdou; vyprázdní `_REPORT_CACHE_LOCKS` a `_LAST_SEEN_REVISION`.

<a id="symbol-227bc8112c8a6aa4"></a>
#### `_CacheHarness.get`

**ID:** `SYMBOL-227bc8112c8a6aa4` · **Umístění:** `117–118` · **Role:** pomocná definice · **Vlastník:** [`_CacheHarness`](#symbol-050c0b3353c95e00)

Vstupy: token a jazyk (`cs`). Zavolá produkční `_get_or_build_report_artifact` s novou [`_FakeDb`](#symbol-4235631b6de60ab5) a vrátí její výsledek; případy ho rozbalují na artefakt a stav `HIT` nebo `MISS`.

<a id="symbol-b17f8afcced5092f"></a>
#### `_CoreHarness`

**ID:** `SYMBOL-b17f8afcced5092f` · **Umístění:** `302–337` · **Role:** pomocná definice

Harness kolem [`build_report_data_cached`](../backend/report-cache-snapshot.md#symbol-12d807abff542678): podvržené jádro a úložiště; počítá volání `build_report_data`. Podle výskytu jména ve zdroji ho používá 4 z 44 případů modulu (č. 11, 12, 13, 14).

<a id="symbol-156287f310ad8bd0"></a>
#### `_CoreHarness.__init__`

**ID:** `SYMBOL-156287f310ad8bd0` · **Umístění:** `305–337` · **Role:** pomocná definice · **Vlastník:** [`_CoreHarness`](#symbol-b17f8afcced5092f)

Vstupy: `report_html`, `monkeypatch` a revize (`rev-1`). Uloží `calls`, `store`, `revision` a `dumped` (`{}`). Nahradí `export_report.build_report_data` a v `report_html` otisk, okno, čtení a zápis cache vnořenými funkcemi a `_core_cache_dump` a `_core_cache_parse` lambdami; vyprázdní `_CORE_CACHE_LOCKS`.

<a id="symbol-62fce7500b78b2cc"></a>
#### `_ProfileDb`

**ID:** `SYMBOL-62fce7500b78b2cc` · **Umístění:** `340–344` · **Role:** pomocná definice

Atrapa session, která umí jen `execute` pro dotaz na profil uživatele. Podle výskytu jména ve zdroji ho používá 5 z 44 případů modulu (č. 11, 12, 13, 14, 15).

<a id="symbol-df1b35516100f71c"></a>
#### `_ProfileDb.execute`

**ID:** `SYMBOL-df1b35516100f71c` · **Umístění:** `343–344` · **Role:** pomocná definice · **Vlastník:** [`_ProfileDb`](#symbol-62fce7500b78b2cc)

Ignoruje argumenty a vrátí objekt, jehož `scalar_one_or_none` (lambda) vrací `None`.

<a id="symbol-2e9ff9e5497dd8c1"></a>
#### `_R`

**ID:** `SYMBOL-2e9ff9e5497dd8c1` · **Umístění:** `621–626` · **Role:** pomocná definice

Minimální řádek měření se sloty `timestamp` a `value`. Podle výskytu jména ve zdroji ho používá 1 z 44 případů modulu (č. 21).

<a id="symbol-2743b20b0f835f7c"></a>
#### `_R.__init__`

**ID:** `SYMBOL-2743b20b0f835f7c` · **Umístění:** `624–626` · **Role:** pomocná definice · **Vlastník:** [`_R`](#symbol-2e9ff9e5497dd8c1)

Uloží čas a hodnotu.

<a id="symbol-8f5222a9f1664468"></a>
#### `_reference_add_recovery_times`

**ID:** `SYMBOL-8f5222a9f1664468` · **Umístění:** `629–655` · **Role:** pomocná definice

Docstring: původní kvadratická implementace jako referenční chování. Vstupy: události a měření. Události nastaví `recovery_time_min = None`; při prázdném vstupu skončí. Měření seřadí podle času. Pro událost vezme okno od `start` do `start + duration_min + 10 min`, v něm měření pod 3,9 mmol/l a jejich minimum (nadir). Po nadiru hledá dvě po sobě jdoucí měření aspoň 4,0 mmol/l a u druhého z nich zapíše zaokrouhlené minuty od nadiru. Mění předané události. Podle výskytu jména ve zdroji ho používá 1 z 44 případů modulu (č. 21).

<a id="symbol-b25b07f8b54b8838"></a>
#### `_revision_fixture`

**ID:** `SYMBOL-b25b07f8b54b8838` · **Umístění:** `732–749` · **Role:** pomocná definice

Bez vstupu. Vytvoří `MetaData` s tabulkou `glucose_readings` (sloupce `id`, `user_id`, `created_at`, `updated_at`, `timestamp`), SQLite engine v paměti a tabulku v něm. Vrátí metadata, tabulku a engine. Docstring: podvrhnou se jen metadata, počítá produkční kód. Podle výskytu jména ve zdroji ho používá 5 z 44 případů modulu (č. 25, 26, 27, 28, 29).

<a id="symbol-9f02f91593918a60"></a>
#### `_SqlDb`

**ID:** `SYMBOL-9f02f91593918a60` · **Umístění:** `752–762` · **Role:** pomocná definice

Adaptér asynchronního rozhraní session nad synchronním SQLite spojením. Podle výskytu jména ve zdroji ho používá 5 z 44 případů modulu (č. 25, 26, 27, 28, 29).

<a id="symbol-adb611a565e7a0ed"></a>
#### `_SqlDb.__init__`

**ID:** `SYMBOL-adb611a565e7a0ed` · **Umístění:** `755–756` · **Role:** pomocná definice · **Vlastník:** [`_SqlDb`](#symbol-9f02f91593918a60)

Uloží spojení.

<a id="symbol-469b2ccac036696a"></a>
#### `_SqlDb.execute`

**ID:** `SYMBOL-469b2ccac036696a` · **Umístění:** `758–759` · **Role:** pomocná definice · **Vlastník:** [`_SqlDb`](#symbol-9f02f91593918a60)

Provede příkaz na spojení a vrátí výsledek.

<a id="symbol-427b7cbe6a84129f"></a>
#### `_SqlDb.scalar`

**ID:** `SYMBOL-427b7cbe6a84129f` · **Umístění:** `761–762` · **Role:** pomocná definice · **Vlastník:** [`_SqlDb`](#symbol-9f02f91593918a60)

Vrátí 1 (komentář: token je stále platný).

<a id="symbol-d034724f87937779"></a>
#### `_seed_history`

**ID:** `SYMBOL-d034724f87937779` · **Umístění:** `765–775` · **Role:** pomocná definice

Vstupy: spojení, tabulka a „teď“. Vloží 30 řádků uživatele 1 s `created_at`, `updated_at` i `timestamp` rovnými „teď“ − 2 h − 5·i min. Podle výskytu jména ve zdroji ho používá 5 z 44 případů modulu (č. 25, 26, 27, 28, 29).

<a id="symbol-7700ca11faf6f211"></a>
#### `_RealRevisionHarness`

**ID:** `SYMBOL-7700ca11faf6f211` · **Umístění:** `883–914` · **Role:** pomocná definice

Jako [`_CacheHarness`](#symbol-050c0b3353c95e00), ale otisk dat se počítá skutečně nad podvrženými metadaty. Podle výskytu jména ve zdroji ho používá 1 z 44 případů modulu (č. 29).

<a id="symbol-12758c00448c3f6c"></a>
#### `_RealRevisionHarness.__init__`

**ID:** `SYMBOL-12758c00448c3f6c` · **Umístění:** `886–911` · **Role:** pomocná definice · **Vlastník:** [`_RealRevisionHarness`](#symbol-7700ca11faf6f211)

Vstupy: `report_html`, `monkeypatch` a metadata. Nahradí `Base` objektem s těmito metadaty, builder, okno, čtení a zápis cache vnořenými funkcemi a mazání expirované cache lambdou; vyprázdní zámky a `_LAST_SEEN_REVISION`. Otisk dat nenahrazuje.

<a id="symbol-a220b188c26a6ae6"></a>
#### `_RealRevisionHarness.get`

**ID:** `SYMBOL-a220b188c26a6ae6` · **Umístění:** `913–914` · **Role:** pomocná definice · **Vlastník:** [`_RealRevisionHarness`](#symbol-7700ca11faf6f211)

Vstupy: token a session; zavolá produkční `_get_or_build_report_artifact` s jazykem `cs`.

<a id="symbol-7bf1691308f6be87"></a>
#### `_request`

**ID:** `SYMBOL-7bf1691308f6be87` · **Umístění:** `973–982` · **Role:** pomocná definice

Vstupy: hlavička Accept (výchozí hodnota prohlížeče) a volitelná cesta. Vrátí Starlette `Request` metody GET přes HTTPS na hostitele `gluco.test` s cestou `/report/` a `_GOOD_TOKEN` (není-li zadaná jiná), syntetickou adresou klienta a hlavičkami `accept`, `host` a `accept-language` (`cs-CZ`). Podle výskytu jména ve zdroji ho používá 2 z 44 případů modulu (č. 41, 42); dále helpery [`_Preload`](#symbol-5a505cd5a5c15587).

<a id="symbol-a8b0fc39c9366e10"></a>
#### `_visible_text`

**ID:** `SYMBOL-a8b0fc39c9366e10` · **Umístění:** `985–990` · **Role:** pomocná definice

Vstup: HTML. Odstraní bloky `script`, `style` a `noscript` i ostatní značky a vrátí zbylý text. Podle výskytu jména ve zdroji ho používá 1 z 44 případů modulu (č. 32).

<a id="symbol-e8f4e971a448996d"></a>
#### `_FakeSession`

**ID:** `SYMBOL-e8f4e971a448996d` · **Umístění:** `993–1012` · **Role:** pomocná definice

Session pro úlohu na pozadí: token je platný, ostatní dotazy zaslepené. Podle výskytu jména ve zdroji ho žádný z 44 případů modulu nevolá přímo; používají ho helpery [`_Preload`](#symbol-5a505cd5a5c15587).

<a id="symbol-9f78457f6c5c3a9b"></a>
#### `_FakeSession.__init__`

**ID:** `SYMBOL-9f78457f6c5c3a9b` · **Umístění:** `996–997` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-e8f4e971a448996d)

Uloží token.

<a id="symbol-04dddbb3db618f82"></a>
#### `_FakeSession.get`

**ID:** `SYMBOL-04dddbb3db618f82` · **Umístění:** `999–1000` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-e8f4e971a448996d)

Vrátí uložený token pro jakýkoli model a klíč.

<a id="symbol-5ef43e5409490663"></a>
#### `_FakeSession.scalar`

**ID:** `SYMBOL-5ef43e5409490663` · **Umístění:** `1002–1003` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-e8f4e971a448996d)

Vrátí 1.

<a id="symbol-6a4ba6248f62d165"></a>
#### `_FakeSession.execute`

**ID:** `SYMBOL-6a4ba6248f62d165` · **Umístění:** `1005–1006` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-e8f4e971a448996d)

Vyhodí `AssertionError` se zprávou, že úloha na pozadí nesmí sahat na neodstíněné dotazy; označeno `pragma: no cover`.

<a id="symbol-be653ed5024cc365"></a>
#### `_FakeSession.__aenter__`

**ID:** `SYMBOL-be653ed5024cc365` · **Umístění:** `1008–1009` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-e8f4e971a448996d)

Vrátí sebe.

<a id="symbol-9b864dcdf69c67d0"></a>
#### `_FakeSession.__aexit__`

**ID:** `SYMBOL-9b864dcdf69c67d0` · **Umístění:** `1011–1012` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-e8f4e971a448996d)

Vrátí `False`, výjimky tedy nepotlačí.

<a id="symbol-5a505cd5a5c15587"></a>
#### `_Preload`

**ID:** `SYMBOL-5a505cd5a5c15587` · **Umístění:** `1015–1106` · **Role:** pomocná definice

Harness kolem produkčních endpointů [`get_html_report`](../backend/report-priprava.md#symbol-e17a1623c1ed5743) a [`get_html_report_status`](../backend/report-priprava.md#symbol-abdc3f0a008419a6); odstíněné je jen okolí (DB, šifrovaná cache, builder), rozhodování a texty počítá produkční kód. Podle výskytu jména ve zdroji ho používá 11 z 44 případů modulu (č. 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 44).

<a id="symbol-c22262add9fa27c9"></a>
#### `_Preload.__init__`

**ID:** `SYMBOL-c22262add9fa27c9` · **Umístění:** `1023–1082` · **Role:** pomocná definice · **Vlastník:** [`_Preload`](#symbol-5a505cd5a5c15587)

Vstupy: `report_html`, `monkeypatch`, zpoždění builderu (0,0 s) a chyba builderu (žádná). Založí token z [`_token`](#symbol-a9d73d9996aec2d8) s `revoked_at = None`, počítadla `builds` a `accesses` a `store`. Nahradí `database.AsyncSessionLocal` lambdou vracející [`_FakeSession`](#symbol-e8f4e971a448996d), dále `_validate_token`, `_resolve_report_locale`, builder, otisk, okno, čtení a zápis cache a `_record_access` vnořenými funkcemi a mazání expirované cache lambdou. Vyprázdní zámky, `_LAST_SEEN_REVISION`, `_REPORT_PREPARE_TASKS`, `_REPORT_PREPARE_KEYS` a `_REPORT_PREPARE_ERRORS`.

<a id="symbol-57dcb2864959baf5"></a>
#### `_Preload.open`

**ID:** `SYMBOL-57dcb2864959baf5` · **Umístění:** `1084–1086` · **Role:** pomocná definice · **Vlastník:** [`_Preload`](#symbol-5a505cd5a5c15587)

Vstupy: token (`_GOOD_TOKEN`) a volitelná hlavička Accept. Zavolá produkční `get_html_report` s požadavkem z [`_request`](#symbol-7bf1691308f6be87) a [`_FakeDb`](#symbol-4235631b6de60ab5).

<a id="symbol-ec07685beeff078e"></a>
#### `_Preload.status`

**ID:** `SYMBOL-ec07685beeff078e` · **Umístění:** `1088–1090` · **Role:** pomocná definice · **Vlastník:** [`_Preload`](#symbol-5a505cd5a5c15587)

Vstup: token (`_GOOD_TOKEN`). Zavolá produkční `get_html_report_status` s Accept `application/json`.

<a id="symbol-18460bda715dbc7f"></a>
#### `_Preload.prime`

**ID:** `SYMBOL-18460bda715dbc7f` · **Umístění:** `1092–1094` · **Role:** pomocná definice · **Vlastník:** [`_Preload`](#symbol-5a505cd5a5c15587)

Postaví artefakt přes produkční `_get_or_build_report_artifact` s jazykem `cs`, aby byl v cache.

<a id="symbol-5cfd6c7100b3fdff"></a>
#### `_Preload.drain`

**ID:** `SYMBOL-5cfd6c7100b3fdff` · **Umístění:** `1096–1106` · **Role:** pomocná definice · **Vlastník:** [`_Preload`](#symbol-5a505cd5a5c15587)

Vstup: časový limit (10,0 s). Čeká, dokud v `_REPORT_PREPARE_TASKS` zbývá nedokončená úloha; po vypršení vyhodí `AssertionError`.

## Modul 3: `test_report_crash_guards_2026_08.py`

**Zdroj:** `backend/tests/test_report_crash_guards_2026_08.py`

Serverový modul (28. 8. 2026) hlídá, že report nespadne na malém počtu měření (dřívější `UnboundLocalError` u `hypo_ev` při nejvýše 10 čteních) a že procento aktivity senzoru má jednu definici pro report i obrazovku statistik. Volá [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5), [`get_report_data_internal`](../backend/report-cache-snapshot.md#symbol-e0b59d847441e317), endpoint `GET /api/v1/export/report-data` a `GET /api/v1/statistics/cgm-stats`; výpočet pokrytí popisuje přijatá reference [`_calculate_cgm_coverage`](../backend/report-cgm-vyber-a-pokryti.md#symbol-04e897102e82e95f). `pytestmark = pytest.mark.db`. Příprava závisí na fixture `db`, `test_user`, `client` a `auth_headers` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Soukromí modul neověřuje.

### Dohledatelné test cases

<a id="symbol-a3473c6910a8c908"></a>
#### 1. Report se sestaví i s 0, 1 nebo 10 měřeními

**ID:** `SYMBOL-a3473c6910a8c908` · **Funkce:** `64–90` · **Dekorátor:** ř. 63 · **Původní název:** `test_report_survives_few_or_no_cgm_readings`

**Příprava:** Parametr `n_readings` 0, 1 a 10; tolik měření 6,2 mmol/l po 5 min od včerejší pražské půlnoci přes [`_add_cgm`](#symbol-31b173cebc989528); [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 14 dní bez snímku a trendu.

**Požadovaný assert contract:** Builder doběhne; `cgm.total_readings == n_readings`; blok `advanced["gbite_wellness"]` existuje. Při 0 je `unavailable` pravda a `score == 0`, jinak `components.hypo_free.days` není `None`. `quality.completeness_pct <= 50` (%).

**Meze:** Docstring uvádí produkční hranici `len(values) > 10`; ta se zde nečetla. Tři hodnoty počtu a jedna hodnota glykémie. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md), [CALC-REPORT-COMPLETENESS](../../technika/report-souhrnne-ukazatele.md).

<a id="symbol-4251b91680b8da47"></a>
#### 2. Endpoint dat reportu bez měření vrátí 200

**ID:** `SYMBOL-4251b91680b8da47` · **Funkce:** `93–97` · **Původní název:** `test_report_endpoint_200_with_no_cgm_data`

**Příprava:** `GET /api/v1/export/report-data?days=14` s hlavičkami přihlášení, bez vložených měření.

**Požadovaný assert contract:** Stav `200` a `cgm.total_readings == 0`.

**Meze:** Že je DB uživatele prázdná, zajišťuje nečtená fixture. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-f848db0389bbdd01"></a>
#### 3. Interní builder dat HTML reportu bez měření nespadne

**ID:** `SYMBOL-f848db0389bbdd01` · **Funkce:** `100–108` · **Původní název:** `test_html_report_builder_survives_no_cgm_data`

**Příprava:** [`get_report_data_internal`](../backend/report-cache-snapshot.md#symbol-e0b59d847441e317) za 14 dní bez měření.

**Požadovaný assert contract:** `cgm.total_readings == 0` a blok `gbite_wellness` existuje.

**Meze:** Volá datovou cestu, ne skládání HTML. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ddbf7cbb797f0a9b"></a>
#### 4. Aktivita senzoru v reportu a ve statistikách aplikace se shoduje

**ID:** `SYMBOL-ddbf7cbb797f0a9b` · **Funkce:** `115–160` · **Původní název:** `test_sensor_active_percent_parity_report_vs_statistics`

**Příprava:** Souvislá řada 6,4 mmol/l po 5 min od pražské půlnoci před 2 dny do „teď“; `GET /api/v1/statistics/cgm-stats?days=2`; [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 7 a za 2 dny.

**Požadovaný assert contract:** Statistiky: stav `200` a `sensor_active_percent > 95`. Report za 2 dny: `> 95` a rozdíl od statistik `< 5,0` procentního bodu. Report za 7 dní: `expected_readings_per_day == 288` a nižší procento než za 2 dny.

**Meze:** Docstring uvádí, že endpoint používá stejnou funkci jako report; test to dokládá jen shodou do 5 bodů, ne voláním. Okna obou cest se podle komentáře liší (kalendářní a posuvné). Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-077b3ced39053bf8"></a>
#### 5. Pár měření ve 14denním okně nedá vysoké procento aktivity senzoru

**ID:** `SYMBOL-077b3ced39053bf8` · **Funkce:** `163–184` · **Původní název:** `test_sensor_active_percent_no_green_over_thin_data`

**Příprava:** 11 měření 6,0 mmol/l po 300 s od 55 min před dnešní pražskou půlnocí; [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) za 14 dní.

**Požadovaný assert contract:** `sensor_active_percent < 1.0` a `< 70`.

**Meze:** Docstring popisuje dřívější fallback (91,7 %) a bránu kvality 70 %; test bránu nevolá, jen porovná číslo. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-crash-guards-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_crash_guards_2026_08.py` · **Umístění:** `1–184` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje, proč report nesmí spadnout na málo datech, popisuje dřívější chybu `hypo_ev`, odkazuje na modul parity (modul 1 této stránky) a upozorňuje, že modul záměrně používá malé datové sady. Importuje `GlucoseReading` a z `routers.export_report` `REPORT_TZ`, `build_report_data` a `get_report_data_internal`. `pytestmark = pytest.mark.db` (ř. 40); konstanty `_REPORT_URL` a `_STATS_URL` (ř. 42–43) nemají vlastní identitu. První případ má parametrizaci `n_readings` (0, 1, 10). Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-6cbea08af9574ae1"></a>
#### `_prague_midnight_utc`

**ID:** `SYMBOL-6cbea08af9574ae1` · **Umístění:** `46–49` · **Role:** pomocná definice

Vstup: počet dní zpět (výchozí 0). Vezme dnešní půlnoc v zóně `REPORT_TZ`, odečte dny v místním čase a vrátí okamžik v UTC; stejná logika jako stejnojmenný helper modulu 1. Podle výskytu jména ve zdroji ho používá 3 z 5 případů modulu (č. 1, 4, 5).

<a id="symbol-31b173cebc989528"></a>
#### `_add_cgm`

**ID:** `SYMBOL-31b173cebc989528` · **Umístění:** `52–56` · **Role:** pomocná definice

Vstupy: `db`, id uživatele, čas, hodnota (mmol/l) a klíč idempotence. Přidá `GlucoseReading` se zdrojem `dexcom_share`, bez kalibrace a nesmazané; `flush` dělá volající. Podle výskytu jména ve zdroji ho používá 3 z 5 případů modulu (č. 1, 4, 5).

## Modul 4: `test_report_en_p3b_2026_09_28.py`

**Zdroj:** `backend/tests/test_report_en_p3b_2026_09_28.py`

Serverový modul balíku P3b (28. 9. 2026) hlídá anglický report pro lékaře: paritu katalogů `locales/cs.py` a `locales/en.py` (`MESSAGES`, `REPORT_TEXTS`), češtinu v anglických hodnotách, placeholdery a uvozovky, sémantiku náhrady fragmentů, render bez českých textů a rychlost lokalizace. Přijaté reference: [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b), [`_replace_fragment`](../backend/jazyk-reportu.md#symbol-f303120b6a652ceb), [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65), [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) a [`_build_report_artifact`](../backend/report-priprava.md#symbol-300367151a4297ba). Obsah katalogů se zde nečetl; konkrétní klíče a texty v asercích jsou převzaté z testu. Příprava závisí na fixture `db` a `test_user` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Žádá je jediný případ s DB (`@pytest.mark.db`); ostatní případy jsou synchronní a bez DB. Asynchronní případ nemá dekorátor `asyncio`; sběr ho spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Soukromí modul neověřuje. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-c9429b789454abd0"></a>
#### 1. Český a anglický katalog mají stejné klíče

**ID:** `SYMBOL-c9429b789454abd0` · **Funkce:** `117–119` · **Zmrazený rozsah (historie):** `110–112` · **Původní název:** `test_parita_klicu_cs_en`

**Příprava:** Katalogy `cs` a `en`.

**Požadovaný assert contract:** Množiny klíčů `MESSAGES` i `REPORT_TEXTS` se rovnají.

**Meze:** Jen klíče, ne hodnoty. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ea44fcbc262e4e93"></a>
#### 2. Anglický katalog nemá značky TODO

**ID:** `SYMBOL-ea44fcbc262e4e93` · **Funkce:** `122–126` · **Zmrazený rozsah (historie):** `115–119` · **Původní název:** `test_en_katalog_nema_todo`

**Příprava:** Text `locales/en.py` a `en.REPORT_TEXTS`.

**Požadovaný assert contract:** Text neobsahuje „TODO EN“ a žádná hodnota `REPORT_TEXTS` neobsahuje „TODO“.

**Meze:** Hodnoty `MESSAGES` se kontrolují jen nepřímo přes text souboru na „TODO EN“. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-fcb1f2186744692d"></a>
#### 3. Anglické hodnoty neobsahují českou diakritiku ani typická česká slova

**ID:** `SYMBOL-fcb1f2186744692d` · **Funkce:** `129–133` · **Zmrazený rozsah (historie):** `122–126` · **Původní název:** `test_en_hodnoty_bez_cestiny`

**Příprava:** Hodnoty `en.MESSAGES` a `en.REPORT_TEXTS`; regulární výrazy `_CZ_DIACRITICS` a `_CZ_MARKERS` (po dekódování entit).

**Požadovaný assert contract:** Slovník nalezených hodnot je prázdný.

**Meze:** Česká slova mimo seznam `_CZ_MARKERS` test nezachytí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-11f9f628e4e2d94c"></a>
#### 4. Shodné české a anglické texty mají jen šest mezinárodních klíčů

**ID:** `SYMBOL-11f9f628e4e2d94c` · **Funkce:** `136–142` · **Zmrazený rozsah (historie):** `129–135` · **Původní název:** `test_en_neni_jen_zkopirovana_cestina`

**Příprava:** Porovnání `cs.REPORT_TEXTS` a `en.REPORT_TEXTS` po klíčích.

**Požadovaný assert contract:** Seřazený seznam klíčů se shodnou hodnotou je přesně `report.bolus_timing`, `report.data_label`, `report.disclaimer.label`, `report.table.status`, `report.title` a `report.trend`.

**Meze:** Jen `REPORT_TEXTS`, ne `MESSAGES`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b1b6244245d918fa"></a>
#### 5. Placeholdery v české a anglické hodnotě jsou stejné

**ID:** `SYMBOL-b1b6244245d918fa` · **Funkce:** `149–154` · **Zmrazený rozsah (historie):** `142–147` · **Původní název:** `test_placeholdery_shodne`

**Příprava:** `MESSAGES` přes [`_placeholders`](#symbol-2402436190442db5) (`string.Formatter`), `REPORT_TEXTS` přes regulární výraz složených závorek.

**Požadovaný assert contract:** Pro každý klíč se množiny rovnají.

**Meze:** Pořadí a počet výskytů se neporovnává. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-564d4f8cd9684900"></a>
#### 6. Uvozovky, ostré závorky a zpětné apostrofy mají v obou jazycích stejný počet

**ID:** `SYMBOL-564d4f8cd9684900` · **Funkce:** `157–164` · **Zmrazený rozsah (historie):** `150–157` · **Původní název:** `test_uvozovky_a_tagy_shodne`

**Příprava:** Klíče `REPORT_TEXTS`.

**Požadovaný assert contract:** Pro každý klíč se rovná počet apostrofů, uvozovek, znaků menší a větší než a zpětných apostrofů; anglická hodnota neobsahuje zpětné lomítko.

**Meze:** Docstring zdůvodňuje kontrolu náhradou uvnitř JS řetězců a atributů; skutečné rozbití skriptu se netestuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-364791c576b16c11"></a>
#### 7. Český fragment se nenajde uvnitř anglického překladu jiného fragmentu

**ID:** `SYMBOL-364791c576b16c11` · **Funkce:** `167–182` · **Zmrazený rozsah (historie):** `160–175` · **Původní název:** `test_zadne_dvojite_nahrazeni`

**Příprava:** Páry s rozdílnou hodnotou; pro každý český zdroj a každý anglický cíl [`_replace_fragment`](../backend/jazyk-reportu.md#symbol-f303120b6a652ceb) s náhradou za nulový znak, hranicemi podle krajních znaků a `letters_only` pro víceslovné zdroje.

**Požadovaný assert contract:** Seznam nálezů je prázdný.

**Meze:** Docstring uvádí pořadí nahrazování od nejdelšího fragmentu; to se zde nečetlo. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-fd50943d8d6b00cf"></a>
#### 8. Osiřelé klíče V3-3 jsou z obou katalogů pryč

**ID:** `SYMBOL-fd50943d8d6b00cf` · **Funkce:** `185–190` · **Zmrazený rozsah (historie):** `178–183` · **Původní název:** `test_osirele_klice_v3_3_smazany`

**Příprava:** Čtyři pevné klíče.

**Požadovaný assert contract:** `report.sections.adherence`, `report.burnout_risk`, `report.meal_best` ani `report.meal_worst` nejsou v `cs.REPORT_TEXTS` ani v `en.REPORT_TEXTS`.

**Meze:** Že report tyto texty už nevypisuje, test neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ccd608b452937d76"></a>
#### 9. Krátký fragment nepřepíše vnitřek slova

**ID:** `SYMBOL-ccd608b452937d76` · **Funkce:** `197–200` · **Zmrazený rozsah (historie):** `190–193` · **Původní název:** `test_kratky_fragment_neprepise_vnitrek_slova`

**Příprava:** [`_replace_fragment`](../backend/jazyk-reportu.md#symbol-f303120b6a652ceb) na „poslednich 5 dni“ s náhradou „dni“ za „days“ a oběma hranicemi.

**Požadovaný assert contract:** Výsledek je „poslednich 5 days“.

**Meze:** Jeden vstup. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-364ee317a8509a7e"></a>
#### 10. Víceslovný fragment těsně za číslem se přeloží

**ID:** `SYMBOL-364ee317a8509a7e` · **Funkce:** `203–210` · **Zmrazený rozsah (historie):** `196–203` · **Původní název:** `test_viceslovny_fragment_hned_za_cislem`

**Příprava:** [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) na pevný český úsek o závažných hypoglykémiích s „19x pod 3,0 mmol/L“ do `en`.

**Požadovaný assert contract:** Výstup je přesně anglická věta se „Severe hypoglycaemia“, „19x below 3.0 mmol/L“ a „discuss insulin dosing and timing with the clinician“.

**Meze:** Jeden pevný úsek a obsah aktuálního katalogu; obsah věty v reportu se zde nehodnotí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-62ecd2440d2b70fd"></a>
#### 11. Víceslovný fragment nepřepíše začátek delšího slova

**ID:** `SYMBOL-62ecd2440d2b70fd` · **Funkce:** `213–216` · **Zmrazený rozsah (historie):** `206–209` · **Původní název:** `test_viceslovny_fragment_neprepise_zacatek_delsiho_slova`

**Příprava:** [`_replace_fragment`](../backend/jazyk-reportu.md#symbol-f303120b6a652ceb) na „bez hypoglykemie; bez hypo 5“ s „bez hypo“ za „no hypo“ a `letters_only`.

**Požadovaný assert contract:** Výsledek je „bez hypoglykemie; no hypo 5“.

**Meze:** Jeden vstup. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-483801aa300bb4fa"></a>
#### 12. Spojení „N z M“ se přeloží na „N of M“ jen v angličtině

**ID:** `SYMBOL-483801aa300bb4fa` · **Funkce:** `219–223` · **Zmrazený rozsah (historie):** `212–216` · **Původní název:** `test_cislo_z_cislo`

**Příprava:** [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) na tři krátké vstupy.

**Požadovaný assert contract:** „(4 z 20 x)“ dá „(4 of 20 x)“; nula ve značce `b` před „z 30“ dá „of 30“ se zachovanou značkou; v češtině zůstane „4 z 20“.

**Meze:** Tři vstupy. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-36730e80a36d3e38"></a>
#### 13. Náhrada je doslovná, bez zpětných odkazů regulárního výrazu

**ID:** `SYMBOL-36730e80a36d3e38` · **Funkce:** `226–228` · **Zmrazený rozsah (historie):** `219–221` · **Původní název:** `test_nahrada_je_doslovna`

**Příprava:** [`_replace_fragment`](../backend/jazyk-reportu.md#symbol-f303120b6a652ceb) na „a X b“ s náhradou zpětné lomítko a číslice 1.

**Požadovaný assert contract:** Výsledek je doslovně `a \1 b`.

**Meze:** Jeden vstup. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-89302e32bc16ed0b"></a>
#### 14. Česká lokalizace vrátí tentýž objekt beze změny

**ID:** `SYMBOL-89302e32bc16ed0b` · **Funkce:** `231–233` · **Zmrazený rozsah (historie):** `224–226` · **Původní název:** `test_cesky_render_fast_path`

**Příprava:** HTML z [`_render`](#symbol-4f4db820cc550abd) česky.

**Požadovaný assert contract:** [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) s `cs` vrátí tentýž objekt (`is`).

**Meze:** Jeden render. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-8721e5f4e611d681"></a>
#### 15. Anglický render reportu nemá české texty

**ID:** `SYMBOL-8721e5f4e611d681` · **Funkce:** `241–246` · **Dekorátor:** ř. 240 · **Zmrazený rozsah (historie):** `234–239` · **Původní název:** `test_en_render_bez_ceskych_vet`

**Příprava:** Parametrizace `(tir, tbr1)`: (70,0; 3,0), (45,0; 9,0) a (92,0; 0,5) %; HTML z [`_render`](#symbol-4f4db820cc550abd) anglicky.

**Požadovaný assert contract:** HTML obsahuje `html lang="en"` a [`_czech_hits`](#symbol-6af482342fef9b13) vrátí prázdný seznam.

**Meze:** Syntetická data s prázdnými odhady ISF a bez wearables; česká slova mimo seznam se nezachytí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-0c2ccc30f2914f7a"></a>
#### 16. Zkratky dnů v týdnu jsou podle jazyka

**ID:** `SYMBOL-0c2ccc30f2914f7a` · **Funkce:** `249–251` · **Zmrazený rozsah (historie):** `242–244` · **Původní název:** `test_en_render_popisky_dnu_anglicky`

**Příprava:** [`translator_days`](#symbol-150dddaccb032e9b) pro `en` a `cs`.

**Požadovaný assert contract:** Anglicky `Mon` až `Sun`, česky `Po`, `Út`, `St`, `Čt`, `Pá`, `So` a `Ne`.

**Meze:** Helper je definovaný až za případem; jméno se v Pythonu hledá až při volání. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a244ec382f7e9f04"></a>
#### 17. České popisy vzorců heatmapy mají desetinnou čárku

**ID:** `SYMBOL-a244ec382f7e9f04` · **Funkce:** `258–269` · **Zmrazený rozsah (historie):** `251–260` · **Původní název:** `test_popisy_vzorcu_heatmapy_cs_beze_zmeny`

**Příprava:** `i18n.translator("cs")` ([`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65)) pro tři klíče `report.hm_pattern.*`.

**Požadovaný assert contract:** „Hypo cluster: Po, Út v 3h (průměr 3,5 mmol/L)“ pro průměr 3,456; „Stabilně mimo cíl: 5h (průměr 12,0 mmol/L, vysoká)“; „Nejstabilnější glykemie: 2-3h (průměrná SD 0,46 mmol/L)“ pro SD 0,456.

**Meze:** Ověřuje formát textu a zaokrouhlení na 1 a 2 desetinná místa, ne výpočet vzorců. Vazba: [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md).

<a id="symbol-ce9ea06f9901889a"></a>
#### 18. Anglická lokalizace velkého reportu trvá méně než 4 s

**ID:** `SYMBOL-ce9ea06f9901889a` · **Funkce:** `272–278` · **Zmrazený rozsah (historie):** `263–269` · **Původní název:** `test_en_lokalizace_je_rychla`

**Příprava:** Šestkrát zřetězené české HTML z [`_render`](#symbol-4f4db820cc550abd); měření `perf_counter`.

**Požadovaný assert contract:** [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) do `en` trvá méně než 4,0 s.

**Meze:** Mez závisí na stroji; výstup lokalizace se nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-3cbc6ca45f9febf6"></a>
#### 19. Anglický report z dat v DB nemá české texty

**ID:** `SYMBOL-3cbc6ca45f9febf6` · **Funkce:** `327–339` · **Dekorátor:** ř. 326 · **Zmrazený rozsah (historie):** `318–330` · **Původní název:** `test_en_report_z_db_bez_ceskych_vet`

**Příprava:** [`_seed`](#symbol-a1cb3116c8119f6e) na 21 dní; `ReportToken` uživatele na 21 dní se syntetickým tokenem a platností 1 den (v testu se do session nepřidává); [`_build_report_artifact`](../backend/report-priprava.md#symbol-300367151a4297ba) do `en` s `db`.

**Požadovaný assert contract:** [`_czech_hits`](#symbol-6af482342fef9b13) vrátí prázdný seznam; HTML neobsahuje `"day_name": "Po"` a obsahuje `"day_name"` s anglickou zkratkou dne.

**Meze:** Docstring uvádí dřívějších asi 380 českých uzlů; počet se neověřuje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-en-p3b-2026-09-28"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_en_p3b_2026_09_28.py` · **Umístění:** `1–339` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje balík P3b, uvádí, že 17 z 21 testů podle záznamu `docs/audit-realizace-2026-09-25/vlny/zaznamy/PA-P3b.md` (nečten) před opravou spadlo, popisuje vznik EN reportu (šablona píše česky, `localize_report_html` nahradí známé fragmenty) a hlídané body; uvádí také, že P3b nemění výpočet, dávku ani alarm. Je to tvrzení autora testu, ne zde provedený běh. Importuje `cs`, `en`, `export_report` jako `er`, `report_html` jako `rh` a `utils.i18n`. Konstanty `UTC` (ř. 47), `_BACKEND` (ř. 48), `_CZ_DIACRITICS` (ř. 49) a `_CZ_MARKERS` (ř. 52–66; typická česká slova bez diakritiky, „noc“ a „noci“ mimo zástupné symboly a samostatné „z“) nemají vlastní identitu. Nemá `pytestmark`; jeden případ má `@pytest.mark.db`, jeden parametrizaci. Soubor se od zmrazeného pinu prodloužil z 330 na 339 řádků; rozsahy identit jsou čerstvé z revize `472c9978d`.

<a id="symbol-255bcabb7cfd7ef5"></a>
#### `_visible_text`

**ID:** `SYMBOL-255bcabb7cfd7ef5` · **Umístění:** `69–83` · **Zmrazený rozsah (historie):** `62–76` · **Role:** pomocná definice

Vstup: HTML. Odstraní `style`, z bloků `script` vybere řetězce v apostrofech (aspoň 3 znaky), které obsahují mezeru a nevypadají jako kód, a bloky odstraní; přidá hodnoty atributů `title`. Vrátí text bez značek po dekódování entit. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používají ho helpery [`_czech_hits`](#symbol-6af482342fef9b13).

<a id="symbol-6af482342fef9b13"></a>
#### `_czech_hits`

**ID:** `SYMBOL-6af482342fef9b13` · **Umístění:** `86–90` · **Zmrazený rozsah (historie):** `79–83` · **Role:** pomocná definice

Vstup: HTML. Z textu [`_visible_text`](#symbol-255bcabb7cfd7ef5) vrátí seřazená česká slova podle `_CZ_MARKERS` a za nimi seřazené znaky diakritiky. Podle přijaté stránky [Testy dávky: korekce a reportové kontrakty](davka-korekce-a-reportove-kontrakty.md) ho importují i jiné testové moduly. Podle výskytu jména ve zdroji ho používá 2 z 19 případů modulu (č. 15, 19).

<a id="symbol-4f4db820cc550abd"></a>
#### `_render`

**ID:** `SYMBOL-4f4db820cc550abd` · **Umístění:** `93–110` · **Zmrazený rozsah (historie):** `86–103` · **Role:** pomocná definice

Vstupy: jazyk, TIR (70,0 %) a TBR1 (3,0 %). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s časy „teď“, CGM s TIR, TBR1, TAR1 = max(0, 100 − TIR − TBR1), pod cílem = TBR1, 4 000 čteními, průměrem 8,5 mmol/l a senzorem aktivním 95 %, inzulinem s prázdnými odhady ISF, prázdnou kvalitou a `advanced` s cílovým pásmem 3,9–10,0 mmol/l a `tir_std_pct` = TIR. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s pevnými `expires_str="e"` a `remaining_str="r"` a bez snímků. Podle výskytu jména ve zdroji ho používá 3 z 19 případů modulu (č. 14, 15, 18).

<a id="symbol-2402436190442db5"></a>
#### `_placeholders`

**ID:** `SYMBOL-2402436190442db5` · **Umístění:** `145–146` · **Zmrazený rozsah (historie):** `138–139` · **Role:** pomocná definice

Vstup: řetězec. Vrátí množinu jmen polí formátu podle `string.Formatter().parse`. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 5).

<a id="symbol-150dddaccb032e9b"></a>
#### `translator_days`

**ID:** `SYMBOL-150dddaccb032e9b` · **Umístění:** `254–255` · **Zmrazený rozsah (historie):** `247–248` · **Role:** pomocná definice

Vstup: jazyk. Vrátí hodnotu klíče `report.weekdays_short` z [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) rozdělenou podle čárky. Jméno nezačíná podtržítkem, ale nezačíná ani `test_`, takže ho pytest nesbírá. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 16).

<a id="symbol-a1cb3116c8119f6e"></a>
#### `_seed`

**ID:** `SYMBOL-a1cb3116c8119f6e` · **Umístění:** `285–323` · **Zmrazený rozsah (historie):** `276–314` · **Role:** pomocná definice

Vstupy: `db`, id uživatele a počet dní. Od (dní + 5) dní před „teď“ (zaokrouhleno na minutu) vloží měření po 5 min: 7,5 + 2,5·sin(2π·(hodina − 6)/24) mmol/l, ve dnech dělitelných 3 mezi 2. a 3. hodinou 3,0 mmol/l, ve dnech dělitelných 4 mezi 13. a 16. hodinou 14,5 mmol/l, plus šum N(0; 1,0) se semínkem 7, omezeno na 2,2–22,0 mmol/l a zaokrouhleno na 0,1; zdroj `dexcom`. Každý den tři jídla (7, 12 a 18 h, náhodná minuta, odhad sacharidů 20–80 g) s rychlým inzulinem 3–10 U v čase 20 min před až 10 min po jídle a dlouhý inzulin 18,0 U ve 22:00. Hodiny jsou v UTC. Na konci `flush`. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 19).

## Modul 5: `test_report_klidovy_tep_priorita_zdroju_2026_09_23.py`

**Zdroj:** `backend/tests/test_report_klidovy_tep_priorita_zdroju_2026_09_23.py`

Serverový modul (23. 9. 2026) hlídá klidový tep v reportu pro lékaře podle priority zdrojů a jejich přítomnosti: bez Oury s Garminem, obě zařízení, volba uživatele, žádný zdroj, chybějící přehled zdrojů, připojený zdroj bez dat, přepnutí zdroje uprostřed období, nezměněná sekce Oura, zlom Garminovy metody 27. 8. 2026 a záložní stav. Volá [`_calc_resting_hr_block`](../backend/report-wearable-schema.md#symbol-6af6150ca22dcddf) nad atrapou DB a skládá HTML přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0); pořadí a segmenty bere ze služby priorit ([`priority_for`](../backend/priorita-wearables.md#symbol-d4fbfe3a72a132f8), [`source_segments`](../backend/priorita-wearables.md#symbol-f8b626b4aa9f8c91)), přehled zdrojů z [`build_overview`](../backend/registr-wearables.md#symbol-9970e62c5b95ae46). Tep je v tepech za minutu. Modul přepisuje fixture `setup_schema`, aby běžel bez PostgreSQL. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní; asynchronní funkci spouští [`_run`](#symbol-4342892f5fb7276a) přes `asyncio.run`. Při importu nastaví přes `os.environ.setdefault` testovací `DATABASE_URL`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD` (jen pokud v prostředí chybí); hodnoty se neopisují. Soukromí modul neověřuje.

### Dohledatelné test cases

<a id="symbol-db19254ed49b7519"></a>
#### 1. Bez Oury s Garminem report ukáže Garminův tep a řekne, odkud je

**ID:** `SYMBOL-db19254ed49b7519` · **Funkce:** `139–155` · **Původní název:** `test_bez_oury_s_garminem_kresli_garmin_a_rekne_to`

**Příprava:** Přehled [`_overview`](#symbol-ff8c363b26c286eb): Oura nepřipojená, Garmin připojený s 10 dny; blok [`_rhr_block`](#symbol-361868166e377660) s Garminem 52, 54, 53, 51 a 55 tepů/min od 1. 9. 2026; sekce [`_rhr_section`](#symbol-a05a7803625b7902) z [`_render`](#symbol-974201bbaeba3c8b).

**Požadovaný assert contract:** Blok: `state == "data"`, zdroj `garmin`, popisek podle `wsr.label_for`, průměr 53,0, `sources == {"garmin": 5}` a `mixed` nepravda. Sekce existuje a obsahuje `zdroj: <b>Garmin</b>`, `>53<`, „Zdroj: Garmin (5 dní)“ a „SEDMIDENN“; část před „Způsob:“ nezmiňuje Ouru.

**Meze:** Jedna řada pěti dnů. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md), [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-2231fd85302fd536"></a>
#### 2. S Ourou i Garminem vyhraje zdroj s vyšší prioritou v registru

**ID:** `SYMBOL-2231fd85302fd536` · **Funkce:** `161–172` · **Původní název:** `test_oura_i_garmin_vyhraje_prioritnejsi_dle_registru`

**Příprava:** Výchozí priorita [`default_priority`](../backend/priorita-wearables.md#symbol-0ee2f3aaa95b22e3) pro `resting_hr`; obě zařízení připojená s 5 dny; Oura 48, 49, 47, 48 a 50 a Garmin 55, 56, 54, 55 a 57 tepů/min ve stejných dnech.

**Požadovaný assert contract:** Výchozí priorita začíná `oura`. Blok: zdroj `oura`, průměr 48,4, `sources == {"oura": 5}` a `mixed` nepravda. Sekce obsahuje `zdroj: <b>Oura Ring</b>` a neobsahuje větu o změně zdroje v období.

**Meze:** Garmin má data ve stejných dnech jako Oura, takže případ nerozliší, zda by Garmin doplnil dny bez Oury. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md), [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-9623ceb2a5735133"></a>
#### 3. Volba uživatele posune Garmin dopředu

**ID:** `SYMBOL-9623ceb2a5735133` · **Funkce:** `175–185` · **Původní název:** `test_volba_uzivatele_posune_garmin_dopredu_a_rekne_to`

**Příprava:** Volba `{"hr": "garmin_ciq"}` pro [`priority_for`](../backend/priorita-wearables.md#symbol-d4fbfe3a72a132f8); Oura 48, 49 a 47 a Garmin 55, 56 a 54 tepů/min.

**Požadovaný assert contract:** Priorita s volbou začíná `garmin`; blok má zdroj `garmin` a `priority[0] == "garmin"`; sekce obsahuje `zdroj: <b>Garmin</b>`.

**Meze:** Jedna volba. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md), [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-e985ad3e574783e2"></a>
#### 4. Bez obou zařízení report řekne, že data pacient nesbírá, a neukáže nulu

**ID:** `SYMBOL-e985ad3e574783e2` · **Funkce:** `191–201` · **Původní název:** `test_bez_oboji_rekne_zdroj_neni_ne_prazdno_ne_nula`

**Příprava:** Oura i Garmin nepřipojené, bez dat.

**Požadovaný assert contract:** Blok: `state == "not_collected"`, průměr a zdroj `None`, `days == 0`. Sekce existuje, obsahuje „Tato data pacient nesbírá“ a neobsahuje jednotku tepů za minutu (entita) ani `class="mv"`.

**Meze:** Jeden přehled zdrojů. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-d9f839e2bcc43df0"></a>
#### 5. Bez přehledu zdrojů report řekne „nevíme“

**ID:** `SYMBOL-d9f839e2bcc43df0` · **Funkce:** `204–211` · **Původní název:** `test_bez_prehledu_zdroju_rekne_nevime`

**Příprava:** Blok bez přehledu (`overview=None`); render bez `wearable_sources`.

**Požadovaný assert contract:** `state == "unknown"`; sekce obsahuje „zdroj nelze určit“ a „Nevíme, zda pacient zařízení má“ a neobsahuje „nesbira“.

**Meze:** Jeden vstup. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-b132df541131d012"></a>
#### 6. Připojený Garmin bez dnů tepu je třetí stav „data chybí“

**ID:** `SYMBOL-b132df541131d012` · **Funkce:** `214–223` · **Původní název:** `test_zdroj_ma_ale_mlci_je_treti_stav`

**Příprava:** Garmin připojený s 0 dny, bez dat.

**Požadovaný assert contract:** `state == "expected_no_data"` a `expected_sources == ["Garmin"]`; sekce obsahuje „Data za toto období chybí“ a „(Garmin)“ a neobsahuje „nesbira“.

**Meze:** Jeden zdroj. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-d272028a6355311b"></a>
#### 7. Přepnutí zdroje uprostřed období report přizná

**ID:** `SYMBOL-d272028a6355311b` · **Funkce:** `229–253` · **Původní název:** `test_prepnuti_zdroje_uprostred_obdobi_je_priznane`

**Příprava:** Obě zařízení (Oura 6 dní, Garmin 4 dny); Oura 1.–6. 9. 2026 (48, 49, 47, 48, 50, 49) a Garmin 7.–10. 9. (56, 55, 57, 56) tepů/min.

**Požadovaný assert contract:** Blok: `mixed` pravda, `switches == 1`, segmenty `oura` 2026-09-01 až 2026-09-06 a `garmin` 2026-09-07 až 2026-09-10; hlavní zdroj `oura`, průměr 48,5, Garmin zvlášť 56,0 a `sources == {"oura": 6, "garmin": 4}`. Sekce obsahuje větu o změně zdroje, „1× přepnutí“, oba segmenty s počty dní, „Hlavní číslo výše je JEN z: Oura Ring“, „Garmin 56/min (4 dní)“, „hodnoty nelze srovnávat mezi sebou“ a „Zdroj: Garmin (4 dní) + Oura Ring (6 dní)“.

**Meze:** Jedno přepnutí. Hlavní zdroj je zde zároveň zdroj s více dny, takže případ nerozliší výběr podle priority od výběru podle počtu dní. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md), [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-40c858e2baa3ff49"></a>
#### 8. Segmenty zdrojů počítá služba priorit, ne kopie v reportu

**ID:** `SYMBOL-40c858e2baa3ff49` · **Funkce:** `256–269` · **Původní název:** `test_source_segments_je_ve_sluzbe_priorit_ne_kopie_v_reportu`

**Příprava:** [`source_segments`](../backend/priorita-wearables.md#symbol-f8b626b4aa9f8c91) nad čtyřmi body [`ResolvedPoint`](../backend/priorita-wearables.md#symbol-a88331d272d5cb9b) (1. a 2. 9. Oura, 4. 9. Garmin, 5. 9. Oura; 3. 9. chybí) a text `routers/export_report.py`.

**Požadovaný assert contract:** Segmenty `(oura, 2)`, `(garmin, 1)` a `(oura, 1)`; první končí 2. 9. 2026. Text obsahuje `_wear_prio.source_segments(`, `_wear_prio.priority_for(` a `_wear_prio.resolve_daily(`.

**Meze:** Textová kontrola dokládá přítomnost volání, ne nepřítomnost jiné kopie pravidla. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-1f37e57f445e3158"></a>
#### 9. Jen s Ourou je sekce Oura beze změny a nový blok řekne, že tep je z Oury

**ID:** `SYMBOL-1f37e57f445e3158` · **Funkce:** `296–315` · **Původní název:** `test_jen_oura_sekce_oura_je_byte_identicka_a_novy_blok_rika_oura`

**Příprava:** [`_adv_oura_only`](#symbol-d4e466ff6dc64ec6) (starý JSON bez bloku tepu) a render; potom blok z Oury 48, 49, 47, 48, 50, 49 a 48 přidaný do kopie a nový render; výřez [`_oura_section`](#symbol-9bd5d99cad0950e1).

**Požadovaný assert contract:** Starý render nemá sekci klidového tepu. Blok: zdroj `oura`, `state == "data"` a `mixed` nepravda. Výřez sekce Oura je v obou HTML stejný a blok `oura` v datech beze změny. Nová sekce obsahuje `zdroj: <b>Oura Ring</b>` a „Oura = nejni“ a neobsahuje větu o změně zdroje.

**Meze:** „Byte-identicky“ v názvu dokládá jen rovnost výřezu sekce po `rstrip`, ne celého HTML. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-a43425d35eca6863"></a>
#### 10. Dosavadní výpočet průměrného tepu Oury v kódu zůstal

**ID:** `SYMBOL-a43425d35eca6863` · **Funkce:** `318–323` · **Původní název:** `test_dnesni_cesta_avg_rhr_z_oury_zustava_netknuta`

**Příprava:** Text `routers/export_report.py`.

**Požadovaný assert contract:** Text obsahuje dva přesné řádky: průměr `_os_rhrs` zaokrouhlený na jedno desetinné místo (jinak `None`) a sestavení `_os_rhrs` z `average_heart_rate` spánků Oury.

**Meze:** Jen textová přítomnost; výpočet se nespouští. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d4c3cff2a4392c93"></a>
#### 11. Zlom Garminovy metody 27. 8. 2026 je jedna konstanta a report ho přizná

**ID:** `SYMBOL-d4c3cff2a4392c93` · **Funkce:** `329–341` · **Původní název:** `test_zlom_garmin_27_8_2026_je_jedna_konstanta_a_report_ho_priznava`

**Příprava:** Konstanta `RESTING_HR_GARMIN_METHOD_CHANGE`; Garmin připojený s 6 dny, data 25.–30. 8. 2026 (40, 39, 41, 55, 56, 55 tepů/min); [`_calc_resting_hr_block`](../backend/report-wearable-schema.md#symbol-6af6150ca22dcddf) přímo s obdobím 25.–30. 8.

**Požadovaný assert contract:** Konstanta je 27. 8. 2026. `garmin_method_change == {"date": "2026-08-27", "days_before": 3, "days_after": 3}`. Sekce obsahuje „27. 8. 2026“, „denní minimum tepu“ a „sedmidenní klouzavý průměr“. Text `routers/export_report.py` neobsahuje „2026, 8, 27“.

**Meze:** Kontrola zápisu data natvrdo hledá jen jeden tvar. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-4afd63ab9bb0f3b3"></a>
#### 12. Bez Garminových dnů před zlomem se zlom nezmiňuje

**ID:** `SYMBOL-4afd63ab9bb0f3b3` · **Funkce:** `344–349` · **Původní název:** `test_bez_garminovych_dnu_pred_zlomem_se_zlom_nezminuje`

**Příprava:** Garmin s daty od 1. 9. 2026 (55, 56, 55 tepů/min).

**Požadovaný assert contract:** `garmin_method_change is None` a sekce neobsahuje „27. 8. 2026“.

**Meze:** Jedna řada. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-04dbf72c3fae82c7"></a>
#### 13. Záložní stav report přizná a ukáže údaj Oury

**ID:** `SYMBOL-04dbf72c3fae82c7` · **Funkce:** `355–366` · **Původní název:** `test_fallback_se_prizna_a_ukaze_ourin_udaj_jako_drive`

**Příprava:** Ručně sestavený blok `state == "fallback"` (důvod `RuntimeError`, zdroj Oura, průměr 50,0, 7 dní); potom jeho kopie bez zdroje a průměru s 0 dny.

**Požadovaný assert contract:** První sekce obsahuje „nepodařilo určit“, `<b>50 tepu/min</b>` a „zdroj: Oura Ring“. Druhá obsahuje „nepodařilo určit“ a „Žádný údaj z prstenu Oura“ a neobsahuje „tepu/min“.

**Meze:** Blok je sestavený ručně; že ho produkce při selhání vytvoří, dokládá jen textově následující případ. Vazba: [CALC-REPORT-RESTING-HR](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-9ee18ae4cdf08ca2"></a>
#### 14. Volající má záchyt chyby a blok nesahá na alarmy ani dávku

**ID:** `SYMBOL-9ee18ae4cdf08ca2` · **Funkce:** `369–380` · **Původní název:** `test_volajici_ma_fail_safe_a_nesaha_na_alarmy_ani_davku`

**Příprava:** Text `routers/export_report.py`: 2 500 znaků od volání `_calc_resting_hr_block` a tělo funkce až po `def _record_degraded(`.

**Požadovaný assert contract:** Úsek obsahuje `"state": "fallback"` a zápis degradované sekce `resting_hr`. Tělo funkce (malými písmeny) neobsahuje `bolus`, `alarm`, `alert`, `iob`, `worst_case_per_source` ani `cgm_source_priority`.

**Meze:** Textová kontrola v pevném okně; nepřímá volání přes jiné funkce nevylučuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b49f649e25ea7d7c"></a>
#### 15. Šablona reportu nemá vlastní seznam zdrojů tepu

**ID:** `SYMBOL-b49f649e25ea7d7c` · **Funkce:** `383–390` · **Původní název:** `test_sablona_nema_vlastni_seznam_zdroju`

**Příprava:** Text `routers/report_html.py` od `_rhr = adv.get("resting_hr")` po komentář `# ── M297 helpers`.

**Požadovaný assert contract:** Úsek neobsahuje seznam ani n-tici `oura`, `garmin`, `health_connect`, ani `primary_source(` či `resolve_daily(`.

**Meze:** Textová kontrola; jiné zápisy pořadí nezachytí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-klidovy-tep-priorita-zdroju-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_klidovy_tep_priorita_zdroju_2026_09_23.py` · **Umístění:** `1–390` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí majitele z 23. 9. 2026, popisuje stav před opravou (tep jen z Oury) a sedm hlídaných bodů; uvádí běh bez databáze s falešnou session a že `report_html` vyžaduje Python 3.12. Před importy nastaví `os.environ.setdefault` pro `DATABASE_URL`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD` s testovacími hodnotami (neopisují se). Importuje `export_report` jako `er`, `report_html` jako `rh`, `wearable_source_priority` jako `wsp` a `wearable_source_registry` jako `wsr`. Konstanty `D_FROM` (1. 9. 2026) a `D_TO` (14. 9. 2026) nemají vlastní identitu. Nemá `pytestmark`; případy jsou synchronní.

<a id="symbol-020457d2eae6a1f0"></a>
#### `setup_schema`

**ID:** `SYMBOL-020457d2eae6a1f0` · **Umístění:** `54–56` · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 53), která jen předá řízení (`yield`). Přepisuje stejnojmennou fixture z nečteného `conftest.py`, aby modul nepotřeboval PostgreSQL. Žádný případ ji nežádá jménem (strojově ověřeno podle argumentů).

<a id="symbol-4342892f5fb7276a"></a>
#### `_run`

**ID:** `SYMBOL-4342892f5fb7276a` · **Umístění:** `59–60` · **Role:** pomocná definice

Vstup: korutina; spustí ji přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 11); dále helpery [`_rhr_block`](#symbol-361868166e377660).

<a id="symbol-f9cb3d9728a567bb"></a>
#### `_FakeResult`

**ID:** `SYMBOL-f9cb3d9728a567bb` · **Umístění:** `64–69` · **Role:** pomocná definice

Atrapa výsledku dotazu s metodou `all`. Podle výskytu jména ve zdroji ho žádný z 15 případů modulu nevolá přímo; používají ho helpery [`_FakeDB`](#symbol-52019c51061d3a53).

<a id="symbol-fcfae53b24fee275"></a>
#### `_FakeResult.__init__`

**ID:** `SYMBOL-fcfae53b24fee275` · **Umístění:** `65–66` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-f9cb3d9728a567bb)

Uloží řádky.

<a id="symbol-4a8fbc4f983e915a"></a>
#### `_FakeResult.all`

**ID:** `SYMBOL-4a8fbc4f983e915a` · **Umístění:** `68–69` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-f9cb3d9728a567bb)

Vrátí uložené řádky (tentýž seznam).

<a id="symbol-52019c51061d3a53"></a>
#### `_FakeDB`

**ID:** `SYMBOL-52019c51061d3a53` · **Umístění:** `72–79` · **Role:** pomocná definice

Atrapa asynchronní session: vrací připravené dávky řádků v pořadí volání a obsah dotazu nečte; komentář oddílu uvádí, že pořadí dávek je pořadí priority. Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 11); dále helpery [`_rhr_block`](#symbol-361868166e377660).

<a id="symbol-f3fc6d9eb2535a11"></a>
#### `_FakeDB.__init__`

**ID:** `SYMBOL-f3fc6d9eb2535a11` · **Umístění:** `73–75` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-52019c51061d3a53)

Uloží dávky jako seznam a počítadlo `calls` 0.

<a id="symbol-ed365a800b02eea8"></a>
#### `_FakeDB.execute`

**ID:** `SYMBOL-ed365a800b02eea8` · **Umístění:** `77–79` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-52019c51061d3a53)

Zvýší `calls` a vrátí [`_FakeResult`](#symbol-f9cb3d9728a567bb) s první zbývající dávkou, po vyčerpání s prázdným seznamem.

<a id="symbol-0a8992a2fe6112a3"></a>
#### `_own`

**ID:** `SYMBOL-0a8992a2fe6112a3` · **Umístění:** `82–84` · **Role:** pomocná definice

Vstup: pojmenované příznaky připojení. Vrátí slovník `wsr.SourceOwnership` s popiskem z `wsr.label_for` pro zadané klíče. Podle výskytu jména ve zdroji ho žádný z 15 případů modulu nevolá přímo; používají ho helpery [`_overview`](#symbol-ff8c363b26c286eb).

<a id="symbol-ff8c363b26c286eb"></a>
#### `_overview`

**ID:** `SYMBOL-ff8c363b26c286eb` · **Umístění:** `87–88` · **Role:** pomocná definice

Vstupy: příznaky `oura`, `garmin` a `hc` a slovník dní. Vrátí [`build_overview`](../backend/registr-wearables.md#symbol-9970e62c5b95ae46) nad [`_own`](#symbol-0a8992a2fe6112a3) pro `oura`, `garmin` a `health_connect`. Podle výskytu jména ve zdroji ho používá 8 z 15 případů modulu (č. 1, 2, 3, 4, 6, 7, 11, 12); dále helpery [`_adv_oura_only`](#symbol-d4e466ff6dc64ec6).

<a id="symbol-977308867ca7e15e"></a>
#### `_days`

**ID:** `SYMBOL-977308867ca7e15e` · **Umístění:** `95–96` · **Role:** pomocná definice

Vstupy: počáteční datum a hodnoty. Vrátí dvojice (datum, hodnota) po dnech; den skládá jako `date(rok, měsíc, den + i)`, takže řada nesmí přesáhnout konec měsíce. Podle výskytu jména ve zdroji ho používá 7 z 15 případů modulu (č. 1, 2, 3, 7, 9, 11, 12).

<a id="symbol-361868166e377660"></a>
#### `_rhr_block`

**ID:** `SYMBOL-361868166e377660` · **Umístění:** `99–108` · **Role:** pomocná definice

Vstupy: řady Oura, Garmin a HC, přehled zdrojů a volby. Pořadí dávek pro [`_FakeDB`](#symbol-52019c51061d3a53) skládá podle [`priority_for`](../backend/priorita-wearables.md#symbol-d4fbfe3a72a132f8) pro `resting_hr` a přes [`_run`](#symbol-4342892f5fb7276a) zavolá [`_calc_resting_hr_block`](../backend/report-wearable-schema.md#symbol-6af6150ca22dcddf) pro uživatele 7 a období `D_FROM` až `D_TO`. Podle výskytu jména ve zdroji ho používá 9 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 9, 12).

<a id="symbol-974201bbaeba3c8b"></a>
#### `_render`

**ID:** `SYMBOL-974201bbaeba3c8b` · **Umístění:** `111–126` · **Role:** pomocná definice

Vstup: slovník `advanced`. Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (časy „teď“; TIR 80 %, TBR1 1 %, TAR1 19 %, pod cílem 1 %, 4 000 čtení, průměr 6,5 mmol/l, senzor 95 %; kvalita bez dat Garmin) s `advanced` = cílové pásmo 3,9–10,0 mmol/l a `tir_std_pct` 80,0 doplněné o vstup. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) česky. Podle výskytu jména ve zdroji ho používá 11 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 9, 11, 12, 13).

<a id="symbol-a05a7803625b7902"></a>
#### `_rhr_section`

**ID:** `SYMBOL-a05a7803625b7902` · **Umístění:** `129–133` · **Role:** pomocná definice

Vstup: HTML. Regulárním výrazem vyřízne sekci „Klidový tep“ od nadpisu po další blok `sec`; bez nálezu vrátí prázdný řetězec. Podle výskytu jména ve zdroji ho používá 11 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 9, 11, 12, 13).

<a id="symbol-d4e466ff6dc64ec6"></a>
#### `_adv_oura_only`

**ID:** `SYMBOL-d4e466ff6dc64ec6` · **Umístění:** `275–284` · **Role:** pomocná definice

Bez vstupu. Vrátí `advanced` se 7 dny Oury 1.–7. 9. 2026 (spánek 80, HRV 40,0, tep 50,0, odchylka teploty 0,1, SpO2 96,0 %, hluboký spánek 20 %), souhrnem Oury a přehledem zdrojů jen s Ourou (7 dní). Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 9).

<a id="symbol-9bd5d99cad0950e1"></a>
#### `_oura_section`

**ID:** `SYMBOL-9bd5d99cad0950e1` · **Umístění:** `287–293` · **Role:** pomocná definice

Vstup: HTML. Vyřízne sekci Oura po další blok `sec`, uvnitř asertuje, že existuje, a vrátí ji bez koncových mezer (`rstrip`). Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 9).

## Modul 6: `test_report_misc_2026_07.py`

**Zdroj:** `backend/tests/test_report_misc_2026_07.py`

Serverový modul AUDIT-FIX 2026-07 hlídá tři drobné opravy reportu: slovní pásmo TDD na kg ([`tdd_kg_interp`](../backend/report-cas-a-podane-davky.md#symbol-d0180574e148ee4b)), ranní okno 06–10 h v pražském čase ([`_sleep_morning_window`](../backend/report-spanek-bb.md#symbol-51ce928a72ca5e6d)) a samostatnou sekci léčby hypoglykémie ([`_build_rescue_section`](../backend/report-rescue.md#symbol-f1643edb906c6a91)). Podle přijaté reference [času a podaných dávek](../backend/report-cas-a-podane-davky.md) současný HTML renderer slovní pásmo TDD na kg nečte. Modul přepisuje fixture `setup_schema` (bez PostgreSQL). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní; asynchronní funkci spouští [`_run`](#symbol-e6562c30fe3e1efe). Soukromí modul neověřuje.

### Dohledatelné test cases

<a id="symbol-b011665aa049295f"></a>
#### 1. Slovní pásmo TDD na kg: pod 0,5 nízká, 0,5–0,7 norma, nad 0,7 vysoká

**ID:** `SYMBOL-b011665aa049295f` · **Funkce:** `50–51` · **Dekorátor:** ř. 41–49 · **Původní název:** `test_tdd_kg_interp_band`

**Příprava:** Parametrizace sedmi hodnot v U/kg/den: 0,30, 0,49, 0,50, 0,60, 0,70, 0,71 a 1,10.

**Požadovaný assert contract:** [`tdd_kg_interp`](../backend/report-cas-a-podane-davky.md#symbol-d0180574e148ee4b) vrátí `nizka` pro 0,30 a 0,49, `norma` pro 0,50, 0,60 a 0,70 a `vysoká` pro 0,71 a 1,10.

**Meze:** Sedm bodů; komentář u 0,49 uvádí záměrnou změnu (dřív „norma“). Pásmo je pravidlo aplikace; jeho klinická vhodnost se zde nehodnotí. Vazba: [CALC-REPORT-PROFILE-CONTEXT](../../technika/report-souhrnne-ukazatele.md).

<a id="symbol-679ce0a4944f7cc0"></a>
#### 2. Ranní okno v létě je 06:00–10:00 pražského času

**ID:** `SYMBOL-679ce0a4944f7cc0` · **Funkce:** `58–66` · **Původní název:** `test_sleep_morning_window_summer_cest`

**Příprava:** [`_sleep_morning_window`](../backend/report-spanek-bb.md#symbol-51ce928a72ca5e6d) pro 16. 7. 2026; převod [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de).

**Požadovaný assert contract:** Začátek místně 6:00 a konec 10:00; v UTC hodina 4 a 8; délka 4 h.

**Meze:** Jeden letní den. Vazba: [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md).

<a id="symbol-82a3e7938e120c67"></a>
#### 3. Ranní okno v zimě je 06:00–10:00 pražského času

**ID:** `SYMBOL-82a3e7938e120c67` · **Funkce:** `69–75` · **Původní název:** `test_sleep_morning_window_winter_cet`

**Příprava:** [`_sleep_morning_window`](../backend/report-spanek-bb.md#symbol-51ce928a72ca5e6d) pro 15. 1. 2026.

**Požadovaný assert contract:** Začátek místně 6:00; v UTC hodina 5 a 9; délka 4 h.

**Meze:** Místní konec se nekontroluje, jen UTC. Vazba: [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md).

<a id="symbol-aae08ba3b81b11f9"></a>
#### 4. Bez události léčby hypa je sekce prázdná a dotaz na jídla se nespustí

**ID:** `SYMBOL-aae08ba3b81b11f9` · **Funkce:** `123–127` · **Původní název:** `test_rescue_section_empty_hides`

**Příprava:** [`FakeDb`](#symbol-fc80fbda70828011) s jedním prázdným výsledkem; [`_build_rescue_section`](../backend/report-rescue.md#symbol-f1643edb906c6a91) pro uživatele 1 za 14 dní od `BASE` bez CGM.

**Požadovaný assert contract:** Výsledek je `{"count": 0}` a proběhl jeden dotaz.

**Meze:** Atrapa DB nečte obsah dotazu. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md).

<a id="symbol-f346bfd560fed560"></a>
#### 5. Plný scénář sekce léčby hypa: množství, gramy, části dne, CGM před a rebound

**ID:** `SYMBOL-f346bfd560fed560` · **Funkce:** `130–169` · **Původní název:** `test_rescue_section_full_scenario`

**Příprava:** Dvě události: A v 01:00 UTC (03:00 Praha) 2,0 „kostky“, B ve 12:00 UTC (14:00 Praha) 1,5 „lžičky“; jídlo ve 13:00 UTC; CGM 3,4 mmol/l 5 min před A, 12,0 30 min po A, 5,0 30 min před B a 8,0 30 min po B. [`FakeDb`](#symbol-fc80fbda70828011) vrací události a potom jídla.

**Požadovaný assert contract:** `count` 2, `n_with_amount` 2, `total_units` 3,5, `total_g_est` 17,5 g, `avg_g_est` 8,8 g, části dne noc 1 a odpoledne 1 (ráno a večer 0), `rebound_count` 1 z hodnotitelných 2 a `rebound_rate_pct` 50,0 %. A: CGM před 3,4 mmol/l, ne po jídle, rebound, 10,0 g. B: CGM před `None`, po jídle, bez reboundu, 7,5 g. Místní čas A končí „03:00“; proběhly dva dotazy.

**Meze:** Komentáře uvádějí převod 5 g na jednotku a okno 20 min pro CGM před; test je dokládá jen výsledky tohoto scénáře, prahy reboundu ani okna se zde nečetly. Jídlo je 60 min po události B a výsledek je přesto „po jídle“; podle komentáře jde o okno ±2 h, jiné polohy jídla test nezkouší. Převody a okna jsou pravidla aplikace. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md), [CALC-REPORT-RESCUE-REBOUND](../../technika/report-rescue.md), [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-8fe667e4bd27c82c"></a>
#### 6. Událost bez CGM v následujících 2 h nevstupuje do podílu reboundů

**ID:** `SYMBOL-8fe667e4bd27c82c` · **Funkce:** `172–180` · **Původní název:** `test_rescue_section_no_post_cgm_not_evaluable`

**Příprava:** Jedna událost 1,0 „kostky“ v 01:00 UTC, bez jídel, jediné CGM 3,4 mmol/l 5 min před.

**Požadovaný assert contract:** `rebound_evaluable == 0`, `rebound_rate_pct is None` a `rebound` události je `None`.

**Meze:** Jedna událost. Vazba: [CALC-REPORT-RESCUE-REBOUND](../../technika/report-rescue.md).

<a id="symbol-a8cf4942833889a4"></a>
#### 7. Událost bez množství se do součtů nepočítá

**ID:** `SYMBOL-a8cf4942833889a4` · **Funkce:** `183–191` · **Původní název:** `test_rescue_section_amount_none_excluded_from_totals`

**Příprava:** Dvě události: bez množství a jednotky a 2,0 „kostky“; bez jídel a CGM.

**Požadovaný assert contract:** `count` 2, `n_with_amount` 1, `total_g_est` 10,0 g, `avg_g_est` 10,0 g a `grams_est` první události `None`.

**Meze:** Průměr 10,0 g odpovídá dělení jen událostí se známým množstvím; jiný případ se nezkouší. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md), [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-misc-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_misc_2026_07.py` · **Umístění:** `1–191` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring jmenuje tři opravy: kap. 4.3 pásmo TDD na kg 0,5–0,7 U/kg/den (dříve 0,4–0,7), kap. 2.8 ranní okno 06–10 v pražském čase (dříve UTC) a kap. 5.1 samostatnou sekci léčby hypoglykémie; doporučuje běh bez PostgreSQL s `--noconftest`. Importuje z `routers.export_report` funkce `_build_rescue_section`, `_sleep_morning_window`, `tdd_kg_interp` a `to_local`. Konstanta `BASE` (ř. 107, 10. 7. 2026 00:00 UTC; komentář: 02:00 Praha) nemá vlastní identitu. Nemá `pytestmark`; jeden případ má parametrizaci.

<a id="symbol-89ad569027d73510"></a>
#### `setup_schema`

**ID:** `SYMBOL-89ad569027d73510` · **Umístění:** `28–30` · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 27), která jen předá řízení (`yield`). Přepisuje stejnojmennou fixture z nečteného `conftest.py`; docstring: testy modulu nepotřebují DB. Žádný případ ji nežádá jménem (strojově ověřeno podle argumentů).

<a id="symbol-e6562c30fe3e1efe"></a>
#### `_run`

**ID:** `SYMBOL-e6562c30fe3e1efe` · **Umístění:** `33–34` · **Role:** pomocná definice

Vstup: korutina; spustí ji přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 4 z 7 případů modulu (č. 4, 5, 6, 7).

<a id="symbol-da562391e8bedef1"></a>
#### `ScalarsResult`

**ID:** `SYMBOL-da562391e8bedef1` · **Umístění:** `82–93` · **Role:** pomocná definice

Atrapa výsledku dotazu: `scalars` vrací sebe, `all` i `fetchall` kopii položek. Jméno nezačíná `Test`, takže ho pytest nesbírá jako testovou třídu. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`FakeDb`](#symbol-fc80fbda70828011).

<a id="symbol-646a22c0911d969a"></a>
#### `ScalarsResult.__init__`

**ID:** `SYMBOL-646a22c0911d969a` · **Umístění:** `83–84` · **Role:** pomocná definice · **Vlastník:** [`ScalarsResult`](#symbol-da562391e8bedef1)

Uloží položky.

<a id="symbol-0be267d9a2010b58"></a>
#### `ScalarsResult.scalars`

**ID:** `SYMBOL-0be267d9a2010b58` · **Umístění:** `86–87` · **Role:** pomocná definice · **Vlastník:** [`ScalarsResult`](#symbol-da562391e8bedef1)

Vrátí sebe.

<a id="symbol-308b9b1d79805cbf"></a>
#### `ScalarsResult.all`

**ID:** `SYMBOL-308b9b1d79805cbf` · **Umístění:** `89–90` · **Role:** pomocná definice · **Vlastník:** [`ScalarsResult`](#symbol-da562391e8bedef1)

Vrátí položky jako nový seznam.

<a id="symbol-53e95e73fe6ef737"></a>
#### `ScalarsResult.fetchall`

**ID:** `SYMBOL-53e95e73fe6ef737` · **Umístění:** `92–93` · **Role:** pomocná definice · **Vlastník:** [`ScalarsResult`](#symbol-da562391e8bedef1)

Vrátí položky jako nový seznam.

<a id="symbol-fc80fbda70828011"></a>
#### `FakeDb`

**ID:** `SYMBOL-fc80fbda70828011` · **Umístění:** `96–104` · **Role:** pomocná definice

Atrapa asynchronní session; komentář oddílu uvádí pořadí dotazů: nejdřív události léčby, potom jídla. Podle výskytu jména ve zdroji ho používá 4 z 7 případů modulu (č. 4, 5, 6, 7).

<a id="symbol-b9f66758fc5f959e"></a>
#### `FakeDb.__init__`

**ID:** `SYMBOL-b9f66758fc5f959e` · **Umístění:** `97–99` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-fc80fbda70828011)

Uloží kopii seznamu výsledků a počítadlo `calls` 0.

<a id="symbol-37c105b5e6e0033a"></a>
#### `FakeDb.execute`

**ID:** `SYMBOL-37c105b5e6e0033a` · **Umístění:** `101–104` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-fc80fbda70828011)

Asertuje, že nějaký výsledek zbývá (zpráva „Test nepripravil dost výsledku“), zvýší `calls` a vrátí [`ScalarsResult`](#symbol-da562391e8bedef1) s prvním výsledkem.

<a id="symbol-f7c84c281beb54ab"></a>
#### `_t`

**ID:** `SYMBOL-f7c84c281beb54ab` · **Umístění:** `110–111` · **Role:** pomocná definice

Vstup: minuty. Vrátí `BASE` posunuté o tyto minuty. Podle výskytu jména ve zdroji ho používá 4 z 7 případů modulu (č. 4, 5, 6, 7); dále helpery [`_cgm`](#symbol-83cbbd44b8b9607c), [`_rescue`](#symbol-e14336e233ae8cd7).

<a id="symbol-83cbbd44b8b9607c"></a>
#### `_cgm`

**ID:** `SYMBOL-83cbbd44b8b9607c` · **Umístění:** `114–115` · **Role:** pomocná definice

Vstupy: minuty a hodnota (mmol/l). Vrátí `SimpleNamespace` s časem z [`_t`](#symbol-f7c84c281beb54ab) a hodnotou. Podle výskytu jména ve zdroji ho používá 2 z 7 případů modulu (č. 5, 6).

<a id="symbol-e14336e233ae8cd7"></a>
#### `_rescue`

**ID:** `SYMBOL-e14336e233ae8cd7` · **Umístění:** `118–120` · **Role:** pomocná definice

Vstupy: minuty, množství, typ jednotky a poznámka (výchozí žádná). Vrátí `SimpleNamespace` události léčby s časem z [`_t`](#symbol-f7c84c281beb54ab). Podle výskytu jména ve zdroji ho používá 3 z 7 případů modulu (č. 5, 6, 7).

## Modul 7: `test_report_no_false_reassurance_2026_08.py`

**Zdroj:** `backend/tests/test_report_no_false_reassurance_2026_08.py`

Serverový modul (27. 8. 2026) hlídá, že report pro lékařku netvrdí nic, co data nepodporují: zelená barva a fajfka patří jen potvrzeným nálezům, nad chybějícími daty má být šedé „nelze hodnotit“. Pokrývá semafory podle denní doby ([`_calc_hypo_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-a5507ad675fdd408), [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e)), post-cvičební TAR ([`_detect_exercise_tar`](../backend/report-heatmap-aktivita.md#symbol-7c12ee2e407da998)), heatmapu ([`_calc_heatmap`](../backend/report-semafory.md#symbol-071350c80edc8b3f)), sport ([`_summarize`](../backend/aktivita-glykemie.md#symbol-72d0158a2bc80516)), Body Battery, dechovou frekvenci ([`_calc_breathing_block`](../backend/report-wearable-schema.md#symbol-63c6eb7751f1c65a)), KPI při nízkém pokrytí, stres, rebound, render celého reportu pro čtyři profily, GRI a Wellness Score ([`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b)). HTML skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) přes helper [`_render`](#symbol-89ee82d6f2209f5e). Docstring uvádí běh bez DB s `--noconftest`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní; asynchronní funkce spouští přes `asyncio.run`. Texty v HTML jsou ve zdroji od commitu `98361b77b` s diakritikou, místy jako HTML entity; stránka je uvádí tak, jak je test hledá (entity přepsané na znaky). Soukromí modul neověřuje. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-4a1cfcbc696f2229"></a>
#### 1. Hypo semafor bez jediného měření není „low“

**ID:** `SYMBOL-4a1cfcbc696f2229` · **Funkce:** `99–113` · **Původní název:** `test_hypo_risk_block_without_readings_is_not_low_risk`

**Příprava:** [`_calc_hypo_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-a5507ad675fdd408) s prázdným seznamem a 14 dny.

**Požadovaný assert contract:** Vrátí 5 bloků, každý s `risk == "nodata"` a `n == 0`.

**Meze:** Komentář B20.2 uvádí změnu ze 4 na 5 bloků (Noc 00–06 a Pozdní večer 22–24 z `denni_okna.BLOKY_DNE`); hranice bloků se zde nečetly. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-f70c4d30500bc4ee"></a>
#### 2. TAR semafor bez měření není „low“

**ID:** `SYMBOL-f70c4d30500bc4ee` · **Funkce:** `116–120` · **Původní název:** `test_tar_risk_block_without_readings_is_not_low_risk`

**Příprava:** [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e) s prázdným seznamem a horní mezí 10,0 mmol/l.

**Požadovaný assert contract:** Každý vrácený blok má `risk == "nodata"` a `n == 0`.

**Meze:** Počet bloků se nekontroluje; prázdný výsledek by aserci také splnil. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-19f824ecd4d91d63"></a>
#### 3. Blok s počtem měření těsně pod prahem zůstane „nodata“

**ID:** `SYMBOL-19f824ecd4d91d63` · **Funkce:** `123–130` · **Původní název:** `test_risk_block_just_below_the_threshold_is_still_nodata`

**Příprava:** `RISK_BLOCK_MIN_READINGS` − 1 měření 6,0 mmol/l po 1 min od 1. 8. 2026 14:00 UTC; hypo bloky za 1 den.

**Požadovaný assert contract:** Blok „Odpoledne“ má `risk == "nodata"` a `n` rovné počtu měření.

**Meze:** Hodnota prahu se zde nečetla; komentář u následujícího případu uvádí, že od B20.7 rozhoduje podíl času se senzorem. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-007163e76de286d9"></a>
#### 4. Blok měřený po celých 6 h se znovu hodnotí

**ID:** `SYMBOL-007163e76de286d9` · **Funkce:** `133–147` · **Původní název:** `test_risk_block_with_enough_readings_is_evaluated_again`

**Příprava:** 72 měření 6,0 mmol/l po 5 min od 1. 8. 2026 10:00 UTC (12:00–17:55 pražského letního času); hypo bloky za 1 den.

**Požadovaný assert contract:** Blok „Odpoledne“ má `risk == "low"` a `n == 72`.

**Meze:** Platí kód: docstring (ř. 136–137) stále uvádí začátek 11:00 UTC = 13:00 místního času, kód (ř. 143–144) začíná v 10:00 UTC se 72 měřeními; změnu vysvětluje komentář B20.7 (ř. 139–142). Hranice bloku 12–18 h je z docstringu. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-33a0bfb50ec2b13d"></a>
#### 5. Report bez dat netvrdí, že noční ani jiný profil je v normě

**ID:** `SYMBOL-33a0bfb50ec2b13d` · **Funkce:** `150–162` · **Původní název:** `test_report_does_not_claim_night_profile_is_normal_without_data`

**Příprava:** Render s hypo a TAR bloky z prázdných dat.

**Požadovaný assert contract:** HTML neobsahuje „Noční profil v normě“, „Ranní profil přijatelný“, „Odpolední profil v normě“, „Večerní profil v normě“ ani „TBR 0.0%“ a obsahuje „Nelze hodnotit“.

**Meze:** Jiné uklidňující formulace než vyjmenované se nehledají. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-760bcd6be4c67570"></a>
#### 6. Se souvislými daty se semafory vykreslí s čísly

**ID:** `SYMBOL-760bcd6be4c67570` · **Funkce:** `165–177` · **Původní název:** `test_report_renders_traffic_lights_when_data_exist`

**Příprava:** Souvislá řada 6,0 mmol/l po 5 min za 3 dny od 1. 8. 2026; bloky za 3 dny.

**Požadovaný assert contract:** HTML obsahuje „Noc: v cíli (pod 3,9: 0,0 %, pod 3,0: 0,0 %)“.

**Meze:** Ověřuje jen noční blok. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-e8b2ca2ac9589558"></a>
#### 7. Aktivní dny bez CGM v okně nejsou hodnotitelné

**ID:** `SYMBOL-e8b2ca2ac9589558` · **Funkce:** `189–202` · **Původní název:** `test_active_days_without_cgm_are_not_evaluable`

**Příprava:** Pět dní 1.–5. 8. 2026 s 12 000 kroky, bez CGM; [`_exercise_tar`](#symbol-fd42ac072567e980).

**Požadovaný assert contract:** `available` pravda, `exercise_day_count` 5, `exercise_evaluable_days` 0 a `exercise_tar_count` 0.

**Meze:** Jeden scénář. Vazba: [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md).

<a id="symbol-cb91a3cb24bfaca2"></a>
#### 8. Aktivní den s CGM v okně je hodnotitelný

**ID:** `SYMBOL-cb91a3cb24bfaca2` · **Funkce:** `205–211` · **Původní název:** `test_active_day_with_cgm_in_the_window_is_evaluable`

**Příprava:** Den 3. 8. 2026 s 12 000 kroky a jedno měření 6,0 mmol/l ve 14:00 UTC (podle komentáře 16:00 Praha, okno 14–22 h).

**Požadovaný assert contract:** `exercise_evaluable_days` 1 a `exercise_tar_count` 0.

**Meze:** Hranice okna je z komentáře; stačí jediné měření. Vazba: [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md).

<a id="symbol-5a336bb819c4a921"></a>
#### 9. Bez CGM po aktivitě report nedá post-cvičebnímu TAR zelenou fajfku

**ID:** `SYMBOL-5a336bb819c4a921` · **Funkce:** `238–244` · **Původní název:** `test_report_does_not_greenlight_exercise_tar_without_cgm`

**Příprava:** Render s TAR pěti aktivních dní bez CGM a hustou heatmapou [`_dense_heatmap`](#symbol-994f07a66468e20d).

**Požadovaný assert contract:** HTML neobsahuje „Žádná post-cvičení hyperglykemie detekována“ a obsahuje „neměřilo CGM“.

**Meze:** Barva se nekontroluje, jen text. Vazba: [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md).

<a id="symbol-dc2cff6bd4c02ceb"></a>
#### 10. S měřením zůstane potvrzený negativní nález

**ID:** `SYMBOL-dc2cff6bd4c02ceb` · **Funkce:** `247–254` · **Původní název:** `test_report_still_greenlights_exercise_tar_when_measured`

**Příprava:** Den 3. 8. s 12 000 kroky a 12 měřeními 6,0 mmol/l po 5 min od 14:00 UTC; hustá heatmapa.

**Požadovaný assert contract:** HTML obsahuje „Žádná post-cvičení hyperglykemie detekována“.

**Meze:** Barva a fajfka se nekontrolují, jen věta. Vazba: [CALC-REPORT-ACTIVE-DAY-TAR](../../technika/report-heatmap-aktivita.md).

<a id="symbol-62005e2ba423a6d5"></a>
#### 11. Heatmapa uvádí počet hodnotitelných buněk

**ID:** `SYMBOL-62005e2ba423a6d5` · **Funkce:** `261–265` · **Původní název:** `test_heatmap_reports_how_many_cells_were_evaluable`

**Příprava:** [`_calc_heatmap`](../backend/report-semafory.md#symbol-071350c80edc8b3f) nad 2 dny po 6 měřeních.

**Požadovaný assert contract:** Výsledek má `cells_with_data` a `cells_total`; `cells_total == 168` a `cells_with_data <= 168`.

**Meze:** Přesný počet buněk s daty se nekontroluje. Vazba: [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md).

<a id="symbol-ed8cee31bb12bd14"></a>
#### 12. Prázdný výsledek detektoru vzorců nad řídkou mřížkou není negativní nález

**ID:** `SYMBOL-ed8cee31bb12bd14` · **Funkce:** `268–279` · **Původní název:** `test_patterns_section_does_not_go_green_over_an_empty_grid`

**Příprava:** Render s řídkou heatmapou [`_sparse_but_shown_heatmap`](#symbol-d05c78f5a00519ec) a prázdnými vzorci a shluky.

**Požadovaný assert contract:** HTML neobsahuje „Žádné významné opakované vzorce nebyly detekovány“ ani „Žádné opakující se vzorce hyperglykemie detekovány“ a obsahuje „nebylo kde“.

**Meze:** Jedna řídká mřížka. Vazba: [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md).

<a id="symbol-9dd8b0dc265abffd"></a>
#### 13. S plnou mřížkou zůstane negativní nález vzorců

**ID:** `SYMBOL-9dd8b0dc265abffd` · **Funkce:** `282–287` · **Původní název:** `test_patterns_section_stays_green_with_a_full_grid`

**Příprava:** Hustá heatmapa [`_dense_heatmap`](#symbol-994f07a66468e20d), prázdné vzorce a shluky.

**Požadovaný assert contract:** `cells_with_data >= 24` a HTML obsahuje „Žádné významné opakované vzorce nebyly detekovány“.

**Meze:** Barva se nekontroluje. Vazba: [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md).

<a id="symbol-7b04340aa42688e7"></a>
#### 14. Souhrn sportu počítá hodnotitelné aktivity zvlášť pro každé okno

**ID:** `SYMBOL-7b04340aa42688e7` · **Funkce:** `309–317` · **Původní název:** `test_summary_counts_evaluable_activities_per_window`

**Příprava:** Tři položky [`_activity_item`](#symbol-dd29205d058f7ac1) bez bodů CGM; [`_summarize`](../backend/aktivita-glykemie.md#symbol-72d0158a2bc80516).

**Požadovaný assert contract:** `during_evaluable_count`, `after_evaluable_count`, `late_evaluable_count` i `hypo_during_count` jsou 0.

**Meze:** Komentář: nula hypo zde znamená „nezměřeno“; test to rozlišuje jen nulovými počty hodnotitelných aktivit. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-a92ff4062b9a2d91"></a>
#### 15. Karty sportu bez měření nejsou zelené

**ID:** `SYMBOL-a92ff4062b9a2d91` · **Funkce:** `320–334` · **Původní název:** `test_sport_cards_are_grey_when_nothing_was_measured`

**Příprava:** Blok `activity_glucose` se třemi aktivitami bez bodů, okny z konstant `activity_glucose_service` a prahem 3,9 mmol/l; render.

**Požadovaný assert contract:** HTML obsahuje „CGM neměřilo ani u 1 z 3 aktivit“ a „v poznim okně neměřilo CGM“ a neobsahuje zelenou nulu (barva `#2E7D32` před „0×“).

**Meze:** Jedna barva se hledá v jednom zápisu. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-a0ff0ad878c5b93b"></a>
#### 16. Se změřenými aktivitami karta ukáže nulu

**ID:** `SYMBOL-a0ff0ad878c5b93b` · **Funkce:** `337–346` · **Původní název:** `test_sport_cards_show_the_zero_when_it_was_measured`

**Příprava:** Tři aktivity s 20 body v každém okně.

**Požadovaný assert contract:** HTML obsahuje „z 3 hodnotitelných aktivit“.

**Meze:** Barva nuly se nekontroluje. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-ad26e3940dd2f3a1"></a>
#### 17. Z jedné hypoglykémie report nedělá závěr o Body Battery

**ID:** `SYMBOL-ad26e3940dd2f3a1` · **Funkce:** `353–360` · **Původní název:** `test_no_conclusion_about_body_battery_from_a_single_hypo`

**Příprava:** Blok `bb_hypo` s jednou příhodou (nadir 3,4 mmol/l, Body Battery 61 před ní).

**Požadovaný assert contract:** HTML neobsahuje „nepredikuje hypo příhody“ a obsahuje „Závěr nelze udělat“.

**Meze:** Jedna příhoda. Vazba: [CALC-REPORT-BB-BEFORE-HYPO](../../technika/report-spanek-bb.md).

<a id="symbol-53097c7a01fcfc6a"></a>
#### 18. Report nenavrhuje snížit dávku inzulinu kvůli Body Battery

**ID:** `SYMBOL-53097c7a01fcfc6a` · **Funkce:** `363–370` · **Původní název:** `test_report_never_suggests_lowering_the_insulin_dose_from_body_battery`

**Příprava:** Text `routers/report_html.py` přes [`_source`](#symbol-2c7aa9d28491b82f).

**Požadovaný assert contract:** Text neobsahuje „nizsi davka inzulinu“.

**Meze:** Docstring uvádí, že report nesmí navrhovat dávku; test hledá jen jednu formulaci v šabloně. Výpočet dávky se zde nehodnotí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-846e00e41ceb7721"></a>
#### 19. S deseti příhodami report řekne pozorování se základní mírou

**ID:** `SYMBOL-846e00e41ceb7721` · **Funkce:** `373–378` · **Původní název:** `test_body_battery_conclusion_needs_enough_events`

**Příprava:** Blok `bb_hypo`: 10 příhod, 6 s nízkou Body Battery, 60 %.

**Požadovaný assert contract:** HTML obsahuje „Pozorování, ne predikce“ a „základní mírou“.

**Meze:** Jeden vstup. Vazba: [CALC-REPORT-BB-BEFORE-HYPO](../../technika/report-spanek-bb.md).

<a id="symbol-62d4dcef5a7700f1"></a>
#### 20. Baseline dechu neobsahuje dny, se kterými se porovnává

**ID:** `SYMBOL-62d4dcef5a7700f1` · **Funkce:** `411–424` · **Původní název:** `test_breath_baseline_never_contains_the_days_it_is_compared_with`

**Příprava:** [`_breathing`](#symbol-86b5665c570b8ef8) s pěti dny 12,0, 12,0, 15,0, 15,0 a 15,0 dechů/min.

**Požadovaný assert contract:** Výsledek existuje; `respiration.elevated_vs_baseline` i `baseline` jsou `None` a `baseline_days == 2`.

**Meze:** Komentář uvádí, že baseline potřebuje aspoň 3 dny mimo poslední tři; test dokládá jen případ 2 dnů. Vazba: [CALC-REPORT-RESTING-RESPIRATION](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-88a52d2d6b0cb2cf"></a>
#### 21. S čistou baseline se vzestup dechu rozpozná

**ID:** `SYMBOL-88a52d2d6b0cb2cf` · **Funkce:** `427–433` · **Původní název:** `test_breath_elevation_is_detected_once_the_baseline_is_clean`

**Příprava:** Sedm dní: čtyřikrát 12,0 a třikrát 15,0 dechů/min.

**Požadovaný assert contract:** `baseline_days` 4, `baseline` 12,0, `recent_3d` 15,0 a `elevated_vs_baseline` pravda.

**Meze:** Práh 2,0 dechu/min je z docstringu předchozího případu; zde se nečetl. Vazba: [CALC-REPORT-RESTING-RESPIRATION](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-bc636fce9697cf86"></a>
#### 22. Nerozhodnutelný stav dechu se nevykreslí jako v pořádku

**ID:** `SYMBOL-bc636fce9697cf86` · **Funkce:** `436–440` · **Původní název:** `test_breath_unknown_is_not_rendered_as_fine`

**Příprava:** Blok z pěti dní jako v prvním případu dechu; render.

**Požadovaný assert contract:** HTML obsahuje „Porovnání s vlastní baseline zatím nelze udělat“.

**Meze:** Jeden vstup. Vazba: [CALC-REPORT-RESTING-RESPIRATION](../../technika/report-aktivita-dech-tep.md).

<a id="symbol-ac78dc28fa5608d0"></a>
#### 23. Při pokrytí 8 % zmizí fajfka „splňuje cíl“

**ID:** `SYMBOL-ac78dc28fa5608d0` · **Funkce:** `447–456` · **Původní název:** `test_kpi_checkmarks_disappear_under_low_sensor_coverage`

**Příprava:** Render: senzor aktivní 8 %, 90 čtení, TIR 80 %, TBR1 0 %, TAR1 20 % a pod cílem 0 %.

**Požadovaný assert contract:** HTML neobsahuje „Splňuje cíl“ a obsahuje „nehodnotitelné (pokrytí 8%)“.

**Meze:** Docstring opírá práh o konsenzus ATTD (Battelino 2019, aspoň 70 % pokrytí ze 14 dní); hodnota prahu v kódu se zde nečetla. Jedna hodnota pokrytí. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-2b78e572f8febf33"></a>
#### 24. Při pokrytí 95 % fajfka zůstane

**ID:** `SYMBOL-2b78e572f8febf33` · **Funkce:** `459–461` · **Původní název:** `test_kpi_checkmarks_stay_for_a_normal_report`

**Příprava:** Render se senzorem 95 % a TIR 80 %.

**Požadovaný assert contract:** HTML obsahuje fajfku (entita `&#10003;`) a „Splňuje cíl“.

**Meze:** Jedna hodnota pokrytí. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-fa513fa84835ba3c"></a>
#### 25. Nula hypoglykémií při nízkém pokrytí znamená „nelze vyloučit“

**ID:** `SYMBOL-fa513fa84835ba3c` · **Funkce:** `464–467` · **Původní název:** `test_zero_hypo_events_under_low_coverage_says_cannot_rule_out`

**Příprava:** Senzor 8 %, 90 čtení a TBR1 0 %.

**Požadovaný assert contract:** HTML obsahuje „nelze vyloučit“.

**Meze:** Jedna hodnota pokrytí. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-a884ba79bc86649c"></a>
#### 26. Nula hypoglykémií při dobrém pokrytí zůstane pozitivním výsledkem

**ID:** `SYMBOL-a884ba79bc86649c` · **Funkce:** `470–473` · **Původní název:** `test_zero_hypo_events_with_good_coverage_is_still_a_positive_result`

**Příprava:** Senzor 95 % a TBR1 0 %.

**Požadovaný assert contract:** HTML obsahuje „Žádné hypoglykemické příhody v tomto období“.

**Meze:** Jedna hodnota pokrytí. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-e2fbfb1e633a9107"></a>
#### 27. Nepřítomnost korelace stresu a glykémie se nevydává za pozitivní zjištění

**ID:** `SYMBOL-e2fbfb1e633a9107` · **Funkce:** `480–493` · **Původní název:** `test_absence_of_correlation_is_not_sold_as_a_positive_finding`

**Příprava:** Text šablony přes [`_source`](#symbol-2c7aa9d28491b82f); render se `stress_cgm` (r 0,05, n 1 200, „Bez korelace“, 10 párů).

**Požadovaný assert contract:** Šablona neobsahuje „To je pozitivni zjištění“; HTML obsahuje „To NEznamená, že vztah není“ a „nejsou nezávislá pozorování“.

**Meze:** Jeden vstup. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-3d17350f14e677cb"></a>
#### 28. Z jedné hypo epizody report neříká „nízké riziko reboundu“

**ID:** `SYMBOL-3d17350f14e677cb` · **Funkce:** `509–514` · **Původní název:** `test_rebound_rate_needs_enough_events_before_calling_it_low_risk`

**Příprava:** Render s [`_rebound_adv`](#symbol-2e4c7061873f904c) (1 epizoda, 0 %).

**Požadovaný assert contract:** HTML neobsahuje „Nízké riziko rebound hyperglykemie“ a obsahuje popis „následoval po 0 z 1 hypo epizod (0 %).“ s tučnými čísly.

**Meze:** Komentář D6-4 (5. 10. 2026) uvádí, že verdikt byl zrušen úplně; název případu tak popisuje starší stav. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-c48ae0f0c2cbda73"></a>
#### 29. Při osmi epizodách se rebound ukáže jako popis dat bez verdiktu

**ID:** `SYMBOL-c48ae0f0c2cbda73` · **Funkce:** `517–522` · **Původní název:** `test_rebound_rate_is_reported_when_there_are_enough_events`

**Příprava:** Render s [`_rebound_adv`](#symbol-2e4c7061873f904c) (8 epizod, 0 %).

**Požadovaný assert contract:** HTML neobsahuje „Nízké riziko rebound hyperglykemie“ a obsahuje „následoval po 0 z 8 hypo epizod (0 %).“ s tučnými čísly.

**Meze:** Jeden vstup. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md).

<a id="symbol-1771e6478a750e16"></a>
#### 30. Report uživatele bez wearables a bez aktivit se vykreslí

**ID:** `SYMBOL-1771e6478a750e16` · **Funkce:** `570–575` · **Původní název:** `test_render_user_without_wearables_and_without_activities`

**Příprava:** Render s aktivitou nedostupnou (bez hodinek), bez dechu a bez Body Battery.

**Požadovaný assert contract:** HTML obsahuje začátek značky `html` (bez ohledu na velikost písmen).

**Meze:** Ověřuje jen, že render nespadne. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e175c3606259518f"></a>
#### 31. S hodinkami bez aktivity report řekne, že aktivita nedorazila

**ID:** `SYMBOL-e175c3606259518f` · **Funkce:** `578–582` · **Původní název:** `test_render_user_with_watch_but_no_activities_gets_one_honest_line`

**Příprava:** Aktivita nedostupná a `watch_active` pravda.

**Požadovaný assert contract:** HTML obsahuje „nedorazila žádná dokončená aktivita“.

**Meze:** Jeden vstup. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-7ea079d72363fa0c"></a>
#### 32. Report téměř bez CGM nic neuklidňuje

**ID:** `SYMBOL-7ea079d72363fa0c` · **Funkce:** `585–592` · **Původní název:** `test_render_user_with_almost_no_cgm_shows_nothing_reassuring`

**Příprava:** Render s [`_blind_advanced`](#symbol-4e70e75d1cc758b0), senzor 3 %, 4 čtení, TIR 100 % a TBR1, TAR1 i pod cílem 0 %.

**Požadovaný assert contract:** HTML existuje a neobsahuje žádnou z deseti vět `_FORBIDDEN_WHEN_BLIND` (ř. 532–543).

**Meze:** Jen vyjmenované věty. Vazba: bez CALC karty (semafory, heatmapa a TAR se nad 4 měřeními v mmol/l spočítají, test ale kontroluje jen nepřítomnost vět, ne čísla).

<a id="symbol-9c32813b1ee812e8"></a>
#### 33. Report s plnými daty zachová nálezy

**ID:** `SYMBOL-9c32813b1ee812e8` · **Funkce:** `595–617` · **Původní název:** `test_render_full_data_user_keeps_all_the_findings`

**Příprava:** Semafory ze souvislé řady 14 dní po 5 min, heatmapa z [`_cgm_series`](#symbol-540ddeb74126fb39) (14 dní, 72 za den), TAR sedmi aktivních dní, rebound 1 z 8 (12,5 %); senzor 96 % a 4 000 čtení.

**Požadovaný assert contract:** HTML obsahuje fajfku a „Splňuje cíl“, „Noc: v cíli (pod 3,9: 0,0 %, pod 3,0: 0,0 %)“ a „Žádné významné opakované vzorce nebyly detekovány“.

**Meze:** Název mluví o všech nálezech; test kontroluje tři věty. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md), [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md).

<a id="symbol-949fc5a1f6dab6eb"></a>
#### 34. Render nespadne v celém zkoušeném rozsahu pokrytí

**ID:** `SYMBOL-949fc5a1f6dab6eb` · **Funkce:** `621–624` · **Dekorátor:** ř. 620 · **Původní název:** `test_render_never_crashes_across_the_coverage_range`

**Příprava:** Parametrizace pokrytí 0,0, 3,0, 49,9, 50,0 a 100,0 %; [`_blind_advanced`](#symbol-4e70e75d1cc758b0).

**Požadovaný assert contract:** HTML má víc než 5 000 znaků.

**Meze:** Pět hodnot pokrytí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-671343c1c071d1c1"></a>
#### 35. Noční hypoglykémie po zátěži je signál vysoké priority

**ID:** `SYMBOL-671343c1c071d1c1` · **Funkce:** `643–651` · **Původní název:** `test_nocturnal_hypo_after_exercise_becomes_a_high_priority_signal`

**Příprava:** [`_ag_with_late_nocturnal`](#symbol-b7697f1a87366571) se 3 nočními hypy a 6 hodnotitelnými aktivitami.

**Požadovaný assert contract:** HTML obsahuje „Noční hypoglykemie po fyzické zátěži“ a „Vysoká priorita“ a (malými písmeny) neobsahuje „snizte bazál“.

**Meze:** Docstring cituje Riddell 2017; odborný původ se zde nehodnotí. Kontrola, že report nenavrhuje konkrétní dávku, hledá jen jednu formulaci. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-3ab360dc16be509d"></a>
#### 36. Bez hodnotitelné aktivity pravidlo mlčí

**ID:** `SYMBOL-3ab360dc16be509d` · **Funkce:** `654–659` · **Původní název:** `test_the_new_rule_stays_silent_when_nothing_was_evaluable`

**Příprava:** [`_ag_with_late_nocturnal`](#symbol-b7697f1a87366571) se 2 nočními hypy a 0 hodnotitelnými aktivitami.

**Požadovaný assert contract:** HTML neobsahuje „Noční hypoglykemie po fyzické zátěži“.

**Meze:** Jeden vstup. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-cec691470b33eefa"></a>
#### 37. Aktivní den podle tepu vyžaduje i rozpětí času

**ID:** `SYMBOL-cec691470b33eefa` · **Funkce:** `666–676` · **Původní název:** `test_hr_active_day_requires_elapsed_time_not_just_sample_count`

**Příprava:** Text `routers/export_report.py` přes [`_source`](#symbol-2c7aa9d28491b82f).

**Požadovaný assert contract:** Text obsahuje `func.min(_HCHR.timestamp)` a `_span_min >= 15.0`.

**Meze:** Jen textová přítomnost dvou výrazů; podmínka se nespouští. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-c8f9c180ede0148c"></a>
#### 38. Data stresu bez Wellness Score report neshodí

**ID:** `SYMBOL-c8f9c180ede0148c` · **Funkce:** `683–692` · **Původní název:** `test_stress_data_without_wellness_scores_does_not_crash_the_report`

**Příprava:** Render se `stress_cgm` (r 0,05, n 40) a prázdným `wellness_scores`.

**Požadovaný assert contract:** HTML obsahuje „Průměrné score:“ s tučnou pomlčkou (entita).

**Meze:** Jeden vstup. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-91baba01a00a5715"></a>
#### 39. Kód semaforů nese počet čtení a stav „nodata“

**ID:** `SYMBOL-91baba01a00a5715` · **Funkce:** `699–703` · **Původní název:** `test_risk_blocks_carry_the_reading_count_out`

**Příprava:** Text `routers/export_report.py`.

**Požadovaný assert contract:** Text obsahuje `RISK_BLOCK_MIN_READINGS` a `"nodata"`.

**Meze:** Jen textová přítomnost. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-c5a5a7759203ff71"></a>
#### 40. Konfigurace semaforů v šabloně zná šedý stav

**ID:** `SYMBOL-c5a5a7759203ff71` · **Funkce:** `706–709` · **Původní název:** `test_traffic_light_config_knows_the_grey_state`

**Příprava:** Text `routers/report_html.py`.

**Požadovaný assert contract:** Zápis klíče `"nodata"` s bílým kruhem (entita) je v textu právě dvakrát.

**Meze:** Jen textová kontrola. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-c9b8e4df15d081e7"></a>
#### 41. Při pokrytí 2 % GRI nedostane zelenou nálepku

**ID:** `SYMBOL-c9b8e4df15d081e7` · **Funkce:** `716–726` · **Původní název:** `test_gri_zone_is_not_green_when_the_sensor_barely_ran`

**Příprava:** Senzor 2 %, 30 čtení a TIR, TBR1, TAR1 i pod cílem 0 %.

**Požadovaný assert contract:** HTML neobsahuje „Výborná“ a obsahuje „nehodnotitelné (pokrytí 2%)“.

**Meze:** Podle komentáře u dalšího případu se slovní zóna „Vyborna“ od D6-5 nahradila „zona A“; záporná kontrola na „Výborná“ tak sama nic nedokládá. Rozhoduje druhá aserce. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-083c9d463ed2aceb"></a>
#### 42. Při plném pokrytí nálepka GRI zůstane

**ID:** `SYMBOL-083c9d463ed2aceb` · **Funkce:** `729–734` · **Původní název:** `test_gri_zone_label_survives_good_coverage`

**Příprava:** Senzor 96 %, 4 000 čtení, TIR 80 % a TAR1 20 %.

**Požadovaný assert contract:** HTML obsahuje `>zóna A<sup`.

**Meze:** Jedna hodnota pokrytí. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-945fc5dc8903ae9b"></a>
#### 43. Bez jediného CGM měření se Wellness Score nepočítá

**ID:** `SYMBOL-945fc5dc8903ae9b` · **Funkce:** `737–756` · **Původní název:** `test_wellness_score_is_unavailable_without_any_cgm_reading`

**Příprava:** [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b) s TIR 0, 14 dny, bez hypo a údajů Oury a s 0 čteními; render bez dat s tímto blokem.

**Požadovaný assert contract:** Skóre 0, `unavailable` pravda a `components.hypo_free.days` je `None`; HTML neobsahuje „GlucoBite Wellness Score“.

**Meze:** Docstring uvádí dřívějších 62/100; komentář uvádí podmínku šablony „skóre větší než 0“, ta se zde nečetla. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-93a6c429b1512ba0"></a>
#### 44. S CGM daty se Wellness Score počítá

**ID:** `SYMBOL-93a6c429b1512ba0` · **Funkce:** `759–767` · **Původní název:** `test_wellness_score_still_computed_when_cgm_data_exists`

**Příprava:** [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b) s TIR 75 %, 14 dny, bez hypo a s 4 000 čteními.

**Požadovaný assert contract:** Skóre je větší než 0, klíč `unavailable` chybí a `hypo_free.days == 14`.

**Meze:** „Beze změny“ z docstringu test nedokládá; hodnota skóre se neověřuje. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-no-false-reassurance-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_no_false_reassurance_2026_08.py` · **Umístění:** `1–767` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje tři nálezy z 27. 8. 2026 (natvrdo dostupný detektor post-cvičebního TAR, překrývající se pásma TIR a klidový tep jako minimum tepu) a pravidlo, že zelená a fajfka patří jen potvrzeným nálezům. Doporučuje běh bez DB s `--noconftest` a Pythonem 3.12; je to projektový pokyn, ne zde provedený běh. Importuje `export_report` jako `er` a `report_html` jako `rh`. Konstanta `_FORBIDDEN_WHEN_BLIND` (ř. 532–543, deset vět) nemá vlastní identitu. Nemá `pytestmark`; jeden případ má parametrizaci. Soubor se od zmrazeného pinu změnil beze změny rozsahů identit.

<a id="symbol-c4ac9e174f98c8e9"></a>
#### `_row`

**ID:** `SYMBOL-c4ac9e174f98c8e9` · **Umístění:** `46–48` · **Role:** pomocná definice

Vstupy: čas a hodnota (mmol/l). Vrátí `SimpleNamespace` jako minimální náhradu měření. Podle výskytu jména ve zdroji ho používá 6 z 44 případů modulu (č. 3, 4, 6, 8, 10, 33); dále helpery [`_cgm_series`](#symbol-540ddeb74126fb39), [`_sparse_but_shown_heatmap`](#symbol-d05c78f5a00519ec).

<a id="symbol-540ddeb74126fb39"></a>
#### `_cgm_series`

**ID:** `SYMBOL-540ddeb74126fb39` · **Umístění:** `51–61` · **Role:** pomocná definice

Vstupy: dny, počet měření za den, hodnota (6,0 mmol/l) a hodiny (0–23). Od 1. 8. 2026 UTC vytvoří pro den `per_day` měření v hodině `hours[i mod počet hodin]` a minutě `(5·i) mod 60` a vrátí je seřazené podle času. S výchozími 24 hodinami určuje čas jen `i mod 24`, takže při víc než 24 měřeních za den se časy opakují (72 za den dá 24 různých časů po třech měřeních). Podle výskytu jména ve zdroji ho používá 2 z 44 případů modulu (č. 11, 33); dále helpery [`_blind_advanced`](#symbol-4e70e75d1cc758b0), [`_dense_heatmap`](#symbol-994f07a66468e20d).

<a id="symbol-89ee82d6f2209f5e"></a>
#### `_render`

**ID:** `SYMBOL-89ee82d6f2209f5e` · **Umístění:** `64–88` · **Role:** pomocná definice

Vstupy (pojmenované): `advanced`, pokrytí senzoru (95 %), počet čtení (4 000), TIR (80 %), TBR1 (1 %), TAR1 (19 %), pod cílem (1 %) a období (14 dní). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s časy „teď“, průměrem 6,5 mmol/l, prázdným inzulinem a kvalitou a `advanced` = cílové pásmo 3,9–10,0 mmol/l a `tir_std_pct` = TIR doplněné o vstup; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) česky. Podle výskytu jména ve zdroji ho používá 29 z 44 případů modulu (č. 5, 6, 9, 10, 12, 13, 15, 16, 17, 19, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 38, 41, 42, 43).

<a id="symbol-2c7aa9d28491b82f"></a>
#### `_source`

**ID:** `SYMBOL-2c7aa9d28491b82f` · **Umístění:** `91–92` · **Role:** pomocná definice

Vstup: modul; vrátí text jeho souboru. Podle výskytu jména ve zdroji ho používá 5 z 44 případů modulu (č. 18, 27, 37, 39, 40).

<a id="symbol-fd42ac072567e980"></a>
#### `_exercise_tar`

**ID:** `SYMBOL-fd42ac072567e980` · **Umístění:** `184–186` · **Role:** pomocná definice

Vstupy: dny s kroky a měření CGM. Přes `asyncio.run` spustí [`_detect_exercise_tar`](../backend/report-heatmap-aktivita.md#symbol-7c12ee2e407da998) s horní mezí 10,0 mmol/l, 14 dny a `db=None`. Podle výskytu jména ve zdroji ho používá 5 z 44 případů modulu (č. 7, 8, 9, 10, 33); dále helpery [`_blind_advanced`](#symbol-4e70e75d1cc758b0).

<a id="symbol-994f07a66468e20d"></a>
#### `_dense_heatmap`

**ID:** `SYMBOL-994f07a66468e20d` · **Umístění:** `217–218` · **Role:** pomocná definice

Bez vstupu. Vrátí [`_calc_heatmap`](../backend/report-semafory.md#symbol-071350c80edc8b3f) nad [`_cgm_series`](#symbol-540ddeb74126fb39) se 14 dny po 72 měřeních a horní mezí 10,0 mmol/l. Komentář: podsekce TAR a detektor vzorců se vykreslí jen při aspoň 50 obsazených buňkách. Podle výskytu jména ve zdroji ho používá 3 z 44 případů modulu (č. 9, 10, 13).

<a id="symbol-d05c78f5a00519ec"></a>
#### `_sparse_but_shown_heatmap`

**ID:** `SYMBOL-d05c78f5a00519ec` · **Umístění:** `221–235` · **Role:** pomocná definice

Bez vstupu. Od 1. 8. 2026 vytvoří 60 hodin po dvou měřeních (6,0 a 6,1 mmol/l, 5 min od sebe) a vrátí heatmapu. Uvnitř asertuje `cells_with_data == 0` a aspoň 50 buněk s měřením. Podle výskytu jména ve zdroji ho používá 1 z 44 případů modulu (č. 12); dále helpery [`_blind_advanced`](#symbol-4e70e75d1cc758b0).

<a id="symbol-dd29205d058f7ac1"></a>
#### `_activity_item`

**ID:** `SYMBOL-dd29205d058f7ac1` · **Umístění:** `294–306` · **Role:** pomocná definice

Vstupy: počty bodů CGM během, po a pozdě po aktivitě. Vrátí položku aerobní aktivity bez hypo a bez léčby; příznaky hodnotitelnosti oken porovnávají počty s `MIN_HYPO_POINTS` a nízkou důvěru s `LOW_CONFIDENCE_POINTS` z `activity_glucose_service` (hodnoty se zde nečetly). Podle výskytu jména ve zdroji ho používá 3 z 44 případů modulu (č. 14, 15, 16).

<a id="symbol-62c383d89e9645b6"></a>
#### `_FakePoint`

**ID:** `SYMBOL-62c383d89e9645b6` · **Umístění:** `385–388` · **Role:** pomocná definice

Atrapa denního bodu s hodnotou a zdrojem (výchozí `garmin`). Podle výskytu jména ve zdroji ho žádný z 44 případů modulu nevolá přímo; používají ho helpery [`_breathing`](#symbol-86b5665c570b8ef8).

<a id="symbol-689136bf5fc882a4"></a>
#### `_FakePoint.__init__`

**ID:** `SYMBOL-689136bf5fc882a4` · **Umístění:** `386–388` · **Role:** pomocná definice · **Vlastník:** [`_FakePoint`](#symbol-62c383d89e9645b6)

Uloží hodnotu a zdroj.

<a id="symbol-86b5665c570b8ef8"></a>
#### `_breathing`

**ID:** `SYMBOL-86b5665c570b8ef8` · **Umístění:** `391–408` · **Role:** pomocná definice

Vstup: denní hodnoty minimální dechové frekvence. Přímým přiřazením dočasně nahradí `er._wear_prio.resolve_daily` vnořenou `_fake` a přes `asyncio.run` zavolá [`_calc_breathing_block`](../backend/report-wearable-schema.md#symbol-63c6eb7751f1c65a) pro uživatele 1, bez session, za 1.–20. 8. 2026; v `finally` vrátí původní funkci. Podle výskytu jména ve zdroji ho používá 3 z 44 případů modulu (č. 20, 21, 22).

<a id="symbol-2e4c7061873f904c"></a>
#### `_rebound_adv`

**ID:** `SYMBOL-2e4c7061873f904c` · **Umístění:** `503–506` · **Role:** pomocná definice

Vstupy: počet hypo epizod a podíl (%). Vrátí `advanced` s `modd` 2,0 (komentář: zapíná tabulku pokročilých metrik) a `rebound_rate` s 0 reboundy. Podle výskytu jména ve zdroji ho používá 2 z 44 případů modulu (č. 28, 29).

<a id="symbol-4e70e75d1cc758b0"></a>
#### `_blind_advanced`

**ID:** `SYMBOL-4e70e75d1cc758b0` · **Umístění:** `546–567` · **Role:** pomocná definice

Bez vstupu. Docstring: uživatel bez wearables a aktivit s pár měřeními. Vrátí semafory ze 4 měření za 1 den ([`_cgm_series`](#symbol-540ddeb74126fb39)), řídkou heatmapu, prázdné vzorce a shluky, TAR jednoho aktivního dne bez CGM, aktivitu nedostupnou bez hodinek, Body Battery bez hypo, bez dechu a rebound 0 z 1. Podle výskytu jména ve zdroji ho používá 2 z 44 případů modulu (č. 32, 34).

<a id="symbol-b7697f1a87366571"></a>
#### `_ag_with_late_nocturnal`

**ID:** `SYMBOL-b7697f1a87366571` · **Umístění:** `631–640` · **Role:** pomocná definice

Vstupy: počet nočních pozdních hypo a počet hodnotitelných aktivit. Vrátí blok `activity_glucose` se 6 aktivitami, pozdními hypo = max(noční, 1), hodnotitelnými okny podle vstupu, aerobní zátěží 4 aktivit, okny 15, 360, 240 a 720 min, prahem 3,9 mmol/l a aktivními hodinkami. Podle výskytu jména ve zdroji ho používá 2 z 44 případů modulu (č. 35, 36).

## Modul 8: `test_report_perf_aud8_015.py`

**Zdroj:** `backend/tests/test_report_perf_aud8_015.py`

Serverový modul AUD8-015 (incident 3. 8. 2026: report zablokoval server) hlídá ekvivalenci zrychlených funkcí reportu s původními kvadratickými implementacemi opsanými v testu ([`_detect_phantom_meals`](../backend/report-phantom-isf-auc.md#symbol-83811cfcddda5352), [`_rc_slice_incl`](../backend/report-tar-rebound.md#symbol-76ad49d3cacb6cec), [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6)), výkonové stropy, přesun CPU práce mimo smyčku událostí, frontu se stavem generování a jeden build pro souběžné žádosti. Služba `report_jobs` má přijatou referenci [Fronta reportů: funkce a stav](../backend/report-jobs.md) (bez kotev jednotlivých funkcí); dále [`_get_or_build_report_artifact`](../backend/report-priprava.md#symbol-efb161e3805ce4de) a [`_report_busy_response`](../backend/report-priprava.md#symbol-a92d6fd1252e061d). Jménem žádá jen vestavěnou fixture `monkeypatch`; vlastní autouse fixture [`_clean_jobs_state`](#symbol-9b49cd3377896e27) platí pro testy celého modulu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Docstring doporučuje `--noconftest`. Asynchronní případy mají `@pytest.mark.asyncio` (strojově ověřeno u 11 z 11). Soukromí se týká jen aserce, že stav fronty neobsahuje klíče `value` ani `glucose` (komentář: stav se odesílá neautentizovanou cestou).

### Dohledatelné test cases

<a id="symbol-9263e38d90a1f640"></a>
#### 1. Zrychlená detekce fantomových jídel dává stejný výsledek jako původní

**ID:** `SYMBOL-9263e38d90a1f640` · **Funkce:** `190–207` · **Dekorátor:** ř. 188–189 · **Původní název:** `test_phantom_meals_identical_to_reference`

**Příprava:** Parametrizace duplicit a mezer (4 kombinace); pro semínka 0–5 řada [`_cgm`](#symbol-f050e2160f5e7850) 7 dní po 5 min a 60 dávek 1,0–14,0 U v náhodném čase, asi 30 % s vazbou na jídlo, seřazených lambdou podle času.

**Požadovaný assert contract:** [`_detect_phantom_meals`](../backend/report-phantom-isf-auc.md#symbol-83811cfcddda5352) s prázdnými časy jídel se rovná [`_ref_detect_phantom_meals`](#symbol-aa98657f147d6b19).

**Meze:** Shoda s referencí opsanou v testu, ne klinická správnost detekce. Časy jídel jsou vždy prázdné. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-94afa538b283be06"></a>
#### 2. Řez přes bisect odpovídá lineárnímu filtru včetně hranic

**ID:** `SYMBOL-94afa538b283be06` · **Funkce:** `210–224` · **Původní název:** `test_rc_slice_incl_matches_linear_filter`

**Příprava:** Řada 3 dny po 5 min s mezerami (semínko 11); 200 oken s posunem 0, 25, −30 nebo 7 min od náhodného měření a délkou 10, 15, 120 nebo 0 min.

**Požadovaný assert contract:** Hodnoty z [`_rc_slice_incl`](../backend/report-tar-rebound.md#symbol-76ad49d3cacb6cec) se rovnají [`_ref_window_values`](#symbol-2199db1a9b1ccda7).

**Meze:** Bez duplicitních časů. Vazba: [CALC-REPORT-REBOUND-EPISODES](../../technika/report-tar-rebound.md), [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md).

<a id="symbol-2ae6401f3e152d11"></a>
#### 3. Noční okno 22:00–06:00 přes bisect odpovídá původnímu skenu

**ID:** `SYMBOL-2ae6401f3e152d11` · **Funkce:** `228–261` · **Dekorátor:** ř. 227 · **Původní název:** `test_eating_window_night_slice_identical`

**Příprava:** Parametrizace mezer; řada 14 dní po 5 min (semínko 3), časy v zóně `REPORT_TZ`; pro 14 dní noční okno 22:00–06:00 místního času. Potom [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6) s 56 jídly a 56 dávkami 6,0 U po 300 min.

**Požadovaný assert contract:** Pro každý den se seznam hodnot z řezu přes bisect rovná lineárnímu skenu. Sekce má `days_with_data > 0` a klíč `night_cgm_correlation_n`.

**Meze:** Obě varianty řezu jsou zapsané přímo v testu (komentář: stejná logika jako v produkčním kódu); produkční funkci se týkají jen poslední dvě aserce, které hodnoty nekontrolují. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md), [CALC-REPORT-MEAL-NIGHT](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-c02735731068e0aa"></a>
#### 4. Detekce fantomových jídel na 90 dnech trvá méně než 1 s

**ID:** `SYMBOL-c02735731068e0aa` · **Funkce:** `267–279` · **Původní název:** `test_phantom_meals_is_not_quadratic_anymore`

**Příprava:** Řada 90 dní po 5 min (25 920 čtení) a 360 dávek 5,5–11,5 U po 300 min.

**Požadovaný assert contract:** Běh trvá méně než 1,0 s.

**Meze:** Mez závisí na stroji; výsledek se nekontroluje. Docstring uvádí původních 9,4 s. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-1706886b25eefa9b"></a>
#### 5. Okno jídel na 90 dnech trvá méně než 1 s

**ID:** `SYMBOL-1706886b25eefa9b` · **Funkce:** `282–289` · **Původní název:** `test_eating_window_is_not_quadratic_anymore`

**Příprava:** Řada 90 dní, 360 jídel a 360 dávek 6,0 U.

**Požadovaný assert contract:** Běh trvá méně než 1,0 s.

**Meze:** Mez závisí na stroji; výsledek se nekontroluje. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-9c5608d664adbe80"></a>
#### 6. `run_cpu` spustí práci v jiném vlákně

**ID:** `SYMBOL-9c5608d664adbe80` · **Funkce:** `296–299` · **Dekorátor:** ř. 295 · **Původní název:** `test_run_cpu_executes_in_worker_thread`

**Příprava:** `report_jobs.run_cpu(threading.get_ident)`.

**Požadovaný assert contract:** Vrácený identifikátor vlákna se liší od hlavního.

**Meze:** Předpokládá zapnutý offload; výchozí hodnota `CPU_OFFLOAD_ENABLED` se zde nečetla. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2b8cc8febe7f792b"></a>
#### 7. `run_cpu` přenese kontextové proměnné do vlákna

**ID:** `SYMBOL-2b8cc8febe7f792b` · **Funkce:** `306–310` · **Dekorátor:** ř. 305 · **Původní název:** `test_run_cpu_propagates_contextvars`

**Příprava:** Kontextová proměnná `_probe_var` (ř. 302) nastavená na `Europe/Prague`.

**Požadovaný assert contract:** `run_cpu(_probe_var.get)` vrátí `Europe/Prague`.

**Meze:** Testuje vlastní proměnnou modulu, ne `_report_tz_var` ani `_report_locale_var` z docstringu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-9d5bff30877122f0"></a>
#### 8. Vypnutý offload spustí práci ve stejném vlákně

**ID:** `SYMBOL-9d5bff30877122f0` · **Funkce:** `314–317` · **Dekorátor:** ř. 313 · **Původní název:** `test_run_cpu_can_be_disabled`

**Příprava:** `CPU_OFFLOAD_ENABLED = False` přes `monkeypatch`.

**Požadovaný assert contract:** Vrácený identifikátor vlákna je identifikátor hlavního vlákna.

**Meze:** Docstring uvádí proměnnou prostředí `REPORT_CPU_OFFLOAD=0`; test nastavuje přímo konstantu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e7d9965502968ddc"></a>
#### 9. Smyčka událostí během offloadu dál tiká

**ID:** `SYMBOL-e7d9965502968ddc` · **Funkce:** `321–350` · **Dekorátor:** ř. 320 · **Původní název:** `test_event_loop_stays_responsive_during_offloaded_cpu`

**Příprava:** Úloha [`test_event_loop_stays_responsive_during_offloaded_cpu.heartbeat`](#symbol-e2f94030d4cab5c2) po 10 ms zvyšuje počítadlo; [`test_event_loop_stays_responsive_during_offloaded_cpu.burn`](#symbol-8b29de5d5edbdcd7) počítá 0,4 s přes `run_cpu`.

**Požadovaný assert contract:** Aspoň 5 tiků.

**Meze:** Docstring očekává desítky tiků; aserce požaduje 5. Závisí na stroji a přepínání vláken. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-bf23ff2f1801ee8d"></a>
#### 10. Druhá žádost počká ve frontě místo okamžitého 503

**ID:** `SYMBOL-bf23ff2f1801ee8d` · **Funkce:** `364–381` · **Dekorátor:** ř. 363 · **Původní název:** `test_second_render_waits_in_queue_instead_of_instant_503`

**Příprava:** Fronta 2 a čekání 5,0 s; dvě úlohy [`test_second_render_waits_in_queue_instead_of_instant_503.build`](#symbol-979f87adacba3aac) (A drží slot 0,15 s, B 0,01 s) pro uživatele 1, 14 dní a `cs`; B startuje o 0,02 s později.

**Požadovaný assert contract:** Pořadí je `start:A`, `end:A`, `start:B`, `end:B`.

**Meze:** Časování závisí na smyčce událostí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2d40154ada3e8de0"></a>
#### 11. Plná fronta vrátí chybu obsazenosti se stavem bez klíčů `value` a `glucose`

**ID:** `SYMBOL-2d40154ada3e8de0` · **Funkce:** `385–417` · **Dekorátor:** ř. 384 · **Původní název:** `test_queue_is_bounded_and_busy_carries_status`

**Příprava:** Fronta 0; úloha [`test_queue_is_bounded_and_busy_carries_status.long_build`](#symbol-b00b8e1ff1bf01c1) drží slot uživatele 42 (90 dní); druhá žádost o slot.

**Požadovaný assert contract:** `ReportBusyError` se stavem: `running` a `same_report` pravda, `period_days` 90, `started_hhmm` o 5 znacích, `elapsed_s >= 0` a neprázdné `phase_cs`; klíče `value` ani `glucose` chybí. Úloha se pak uvolní.

**Meze:** Z hlediska soukromí kontroluje jen nepřítomnost dvou klíčů; ostatní obsah stavu (časy, období) se nehodnotí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-f20aad31211e4efe"></a>
#### 12. Čekání ve frontě je omezené a skončí stavem

**ID:** `SYMBOL-f20aad31211e4efe` · **Funkce:** `421–444` · **Dekorátor:** ř. 420 · **Původní název:** `test_queue_wait_timeout_returns_status_not_hang`

**Příprava:** Fronta 2 a čekání 0,05 s; slot drží [`test_queue_wait_timeout_returns_status_not_hang.long_build`](#symbol-d935f6033c1c391e) uživatele 7 (30 dní).

**Požadovaný assert contract:** `ReportBusyError` po 0,04–2,0 s se stavem, který není `None`.

**Meze:** Časová mez závisí na stroji. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-3b3cdc97f6a923c0"></a>
#### 13. Odhad trvání se objeví po prvním běhu

**ID:** `SYMBOL-3b3cdc97f6a923c0` · **Funkce:** `448–463` · **Dekorátor:** ř. 447 · **Původní název:** `test_progress_estimate_appears_after_first_run`

**Příprava:** Fronta 0; první slot (uživatel 1, 14 dní, `cs`) trvá 0,05 s, druhý 0,01 s.

**Požadovaný assert contract:** Před během `typical_duration_s(14)` je `None`, po něm kladný. Stav druhého běhu má `typical_s`, celočíselné `percent` a `eta_s`.

**Meze:** Docstring uvádí učení z předchozích běhů (EMA); vzorec se zde nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-9c7cc336534cfdd2"></a>
#### 14. Slot se uvolní i po chybě buildu

**ID:** `SYMBOL-9c7cc336534cfdd2` · **Funkce:** `467–477` · **Dekorátor:** ř. 466 · **Původní název:** `test_slot_is_released_even_when_build_fails`

**Příprava:** Fronta 0; uvnitř slotu se vyhodí `RuntimeError`; potom další slot.

**Požadovaný assert contract:** Výjimka projde ven, další slot se získá a `active_jobs()` je prázdný.

**Meze:** Jeden typ výjimky. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a6583f2f59353397"></a>
#### 15. Čtyři souběžné žádosti o tentýž report se postaví jednou

**ID:** `SYMBOL-a6583f2f59353397` · **Funkce:** `484–535` · **Dekorátor:** ř. 483 · **Původní název:** `test_concurrent_requests_for_same_report_build_once`

**Příprava:** [`_import_report_html`](#symbol-0df71be0377f700c); builder, otisk, čtení a zápis cache a mazání expirované cache nahrazené vnořenými funkcemi a lambdou; token uživatele 1 na 14 dní; vnořená atrapa session; čtyři souběžná volání [`_get_or_build_report_artifact`](../backend/report-priprava.md#symbol-efb161e3805ce4de).

**Požadovaný assert contract:** `builds == 1`, jeden `MISS`, tři `HIT` a všechny artefakty stejné.

**Meze:** Platí kód: docstring (ř. 488–491) uvádí, že se test přeskakuje přes `importorskip`; kód volá [`_import_report_html`](#symbol-0df71be0377f700c), který při `SyntaxError` volá `pytest.skip`, a jeho docstring říká, že `importorskip` by nestačil. Okno cache (`_report_window_key`) se zde nenahrazuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-39324561bca0525f"></a>
#### 16. Odpověď obsazenosti řekne uživateli, co se děje, česky i anglicky

**ID:** `SYMBOL-39324561bca0525f` · **Funkce:** `539–574` · **Dekorátor:** ř. 538 · **Původní název:** `test_busy_response_tells_the_user_what_is_happening`

**Příprava:** Ručně sestavený stav (90 dní, start 21:00, 12 s, obvykle 45 s, ETA 33 s, 27 %, fáze `data` s českou a anglickou větou, ve frontě 1); [`_report_busy_response`](../backend/report-priprava.md#symbol-a92d6fd1252e061d) s Accept `text/html`, s `application/json` a se stavem `None`.

**Požadovaný assert contract:** HTML: stav `503`, `Retry-After` 30 a tělo obsahuje „21:00“, „27“, „45“ a „Načítám a počítám vaše data“ a neobsahuje „tvá data“ ani „nemusíš“. JSON: `503` a klíč `percent`. Anglicky „Loading and computing data“. Se stavem `None` `503`.

**Meze:** Aserce na „27“ a „45“ hledají jen podřetězec. Komentář F1-4 (7. 10. 2026) uvádí přechod na vykání. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-report-perf-aud8-015"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_report_perf_aud8_015.py` · **Umístění:** `1–574` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje incident 3. 8. 2026 (report vracel 503 a server přestal odpovídat; příčinou byly kvadratické smyčky v `routers/export_report.py` na smyčce událostí) a čtyři hlídané oblasti: ekvivalenci, výkon, frontu se stavem a offload. Doporučuje běh s `--noconftest`; je to projektový pokyn. Importuje `export_report` jako `er` a `services.report_jobs`. Kontextová proměnná `_probe_var` (ř. 302) nemá vlastní identitu. Nemá `pytestmark`; dva případy mají parametrizaci a asynchronní případy `@pytest.mark.asyncio`.

<a id="symbol-0df71be0377f700c"></a>
#### `_import_report_html`

**ID:** `SYMBOL-0df71be0377f700c` · **Umístění:** `51–60` · **Role:** pomocná definice

Bez vstupu. Importuje `routers.report_html`; při `SyntaxError` zavolá `pytest.skip`. Docstring vysvětluje, proč `pytest.importorskip` nestačí (jde o `SyntaxError`, ne `ImportError`). Vrátí modul. Podle výskytu jména ve zdroji ho používá 2 z 16 případů modulu (č. 15, 16).

<a id="symbol-1f740064056078a5"></a>
#### `_Reading`

**ID:** `SYMBOL-1f740064056078a5` · **Umístění:** `63–70` · **Role:** pomocná definice

Minimální náhrada řádku SQLAlchemy se sloty `timestamp` a `value`. Podle výskytu jména ve zdroji ho žádný z 16 případů modulu nevolá přímo; používají ho helpery [`_cgm`](#symbol-f050e2160f5e7850).

<a id="symbol-cffaa2cfd3873015"></a>
#### `_Reading.__init__`

**ID:** `SYMBOL-cffaa2cfd3873015` · **Umístění:** `68–70` · **Role:** pomocná definice · **Vlastník:** [`_Reading`](#symbol-1f740064056078a5)

Uloží čas a hodnotu.

<a id="symbol-e7ed1142763d48f5"></a>
#### `_Dose`

**ID:** `SYMBOL-e7ed1142763d48f5` · **Umístění:** `73–85` · **Role:** pomocná definice

Atrapa dávky se sloty čas, množství (U), typ `rapid`, název `Novorapid`, vazba na jídlo, `id` 0, poznámka `None` a `is_prime` nepravda. Podle výskytu jména ve zdroji ho používá 4 z 16 případů modulu (č. 1, 3, 4, 5).

<a id="symbol-3fba1c41563c1a1c"></a>
#### `_Dose.__init__`

**ID:** `SYMBOL-3fba1c41563c1a1c` · **Umístění:** `77–85` · **Role:** pomocná definice · **Vlastník:** [`_Dose`](#symbol-e7ed1142763d48f5)

Vstupy: čas, množství a volitelná vazba na jídlo; ostatní pole nastaví pevně.

<a id="symbol-f050e2160f5e7850"></a>
#### `_cgm`

**ID:** `SYMBOL-f050e2160f5e7850` · **Umístění:** `88–110` · **Role:** pomocná definice

Vstupy: dny, krok v minutách, semínko (7) a příznaky duplicit a mezer. Konec je dnešní půlnoc UTC, začátek o zadané dny dříve. Hodnota je 7,0 + 3,0·sin(i/37) + N(0; 0,6) + 0,4·(předchozí − 7,0), omezená na 2,2–21,0 mmol/l a zaokrouhlená na 0,01. S mezerami vynechá asi 8 % bodů, s duplicitami přidá asi u 3 % bodů druhé měření se stejným časem a jinou hodnotou. Vrátí začátek, konec a řádky [`_Reading`](#symbol-1f740064056078a5). Podle výskytu jména ve zdroji ho používá 5 z 16 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-aa98657f147d6b19"></a>
#### `_ref_detect_phantom_meals`

**ID:** `SYMBOL-aa98657f147d6b19` · **Umístění:** `116–180` · **Role:** pomocná definice

Docstring: původní `_detect_phantom_meals`, jediný rozdíl je lineární hledání nejbližšího měření. Vstupy: rychlé dávky, měření a časy jídel (v těle nepoužité). Přeskočí dávky s vazbou na jídlo a dávky bez měření do 450 s. U dávky nad 5,0 U: vzestup CGM k času dávky nad 2,5 mmol/l za 45 min = `high`, jinak nad 1,5 za 60 min = `medium`, jinak nad 1,0 za 90 min = `low`; jinak při vzestupu nejvýše 1,0 za 30 min před dávkou a maximu měření v +90, +135 a +180 min aspoň o 1,5 mmol/l výš = `low-delayed`. Vrátí počet, počty podle důvěry a seznam (čas, U na 1 desetinné místo, vzestup, důvěra). Podle výskytu jména ve zdroji ho používá 1 z 16 případů modulu (č. 1).

<a id="symbol-2199db1a9b1ccda7"></a>
#### `_ref_window_values`

**ID:** `SYMBOL-2199db1a9b1ccda7` · **Umístění:** `183–185` · **Role:** pomocná definice

Vstupy: řádky a meze. Vrátí hodnoty měření s časem v uzavřeném intervalu [lo, hi] (docstring: původní filtr pro rebound M203 a pravidlo TAR 10). Podle výskytu jména ve zdroji ho používá 1 z 16 případů modulu (č. 2).

<a id="symbol-9b49cd3377896e27"></a>
#### `_clean_jobs_state`

**ID:** `SYMBOL-9b49cd3377896e27` · **Umístění:** `357–360` · **Role:** pomocná definice

Fixture s `autouse=True` (dekorátor na ř. 356): před a po testu zavolá `report_jobs.reset_state_for_tests()`. Případy ji jménem nežádají; jako autouse fixture modulu se použije u testů celého souboru, i u těch nad ní.

## Dohledatelnost vnořených funkcí

Vnořené funkce, lokální třídy a lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-6da068d4b9b76b14"></a>`SYMBOL-6da068d4b9b76b14` · 92–94 | `_CacheHarness.__init__.fake_build`, náhrada `_build_report_artifact` | [helper `_CacheHarness.__init__`](#symbol-fc476554bb1e53ec) | Zvýší `builds` a vrátí aktuální `payload`. |
| <a id="symbol-2a0f88d4f9b3a47c"></a>`SYMBOL-2a0f88d4f9b3a47c` · 96–97 | `_CacheHarness.__init__.fake_revision`, náhrada `_report_data_revision` | [helper `_CacheHarness.__init__`](#symbol-fc476554bb1e53ec) | Vrátí aktuální `revision`. |
| <a id="symbol-09c4fe9dac971a84"></a>`SYMBOL-09c4fe9dac971a84` · 99–100 | `_CacheHarness.__init__.fake_window`, náhrada `_report_window_key` | [helper `_CacheHarness.__init__`](#symbol-fc476554bb1e53ec) | Vrátí aktuální `window`. |
| <a id="symbol-c528050020826187"></a>`SYMBOL-c528050020826187` · 102–103 | `_CacheHarness.__init__.fake_read`, náhrada `_read_cached_artifact` | [helper `_CacheHarness.__init__`](#symbol-fc476554bb1e53ec) | Vrátí položku `store` podle klíče, jinak `None`. |
| <a id="symbol-e43df18c438375aa"></a>`SYMBOL-e43df18c438375aa` · 105–106 | `_CacheHarness.__init__.fake_write`, náhrada `_write_cached_artifact` | [helper `_CacheHarness.__init__`](#symbol-fc476554bb1e53ec) | Uloží artefakt do `store` pod klíč. |
| <a id="symbol-21ccdb18b45f5739"></a>`SYMBOL-21ccdb18b45f5739` · 113 | `_CacheHarness.__init__.lambda#1`, náhrada `_purge_expired_report_cache_sync` | [helper `_CacheHarness.__init__`](#symbol-fc476554bb1e53ec) | Vrátí `None`; nic nemaže. |
| <a id="symbol-9881eff670b0fbdc"></a>`SYMBOL-9881eff670b0fbdc` · 164–167 | `test_concurrent_requests_still_build_once.slow_build`, náhrada `_build_report_artifact` | [případ 2.3 `test_concurrent_requests_still_build_once`](#symbol-4d3cc96462052ce3) | Zvýší `builds` harnessu, počká 0,1 s a vrátí `payload`. |
| <a id="symbol-519769ad48548173"></a>`SYMBOL-519769ad48548173` · 311–313 | `_CoreHarness.__init__.fake_core`, náhrada `build_report_data` | [helper `_CoreHarness.__init__`](#symbol-156287f310ad8bd0) | Zvýší `calls` a vrátí `SimpleNamespace(marker="core")`. |
| <a id="symbol-104c93e562c38c2a"></a>`SYMBOL-104c93e562c38c2a` · 315–316 | `_CoreHarness.__init__.fake_revision`, náhrada `_report_data_revision` | [helper `_CoreHarness.__init__`](#symbol-156287f310ad8bd0) | Vrátí aktuální `revision`. |
| <a id="symbol-6d91a051c9134648"></a>`SYMBOL-6d91a051c9134648` · 318–319 | `_CoreHarness.__init__.fake_window`, náhrada `_report_window_key` | [helper `_CoreHarness.__init__`](#symbol-156287f310ad8bd0) | Vrátí `2026-08-04`. |
| <a id="symbol-94a637e12ea315f9"></a>`SYMBOL-94a637e12ea315f9` · 321–322 | `_CoreHarness.__init__.fake_read`, náhrada `_read_cached_artifact` | [helper `_CoreHarness.__init__`](#symbol-156287f310ad8bd0) | Vrátí položku `store` podle klíče, jinak `None`. |
| <a id="symbol-754bedf6661fa2cb"></a>`SYMBOL-754bedf6661fa2cb` · 324–325 | `_CoreHarness.__init__.fake_write`, náhrada `_write_cached_artifact` | [helper `_CoreHarness.__init__`](#symbol-156287f310ad8bd0) | Uloží artefakt do `store`. |
| <a id="symbol-158c7e423bf9cf9b"></a>`SYMBOL-158c7e423bf9cf9b` · 332 | `_CoreHarness.__init__.lambda#1`, náhrada `_core_cache_dump` | [helper `_CoreHarness.__init__`](#symbol-156287f310ad8bd0) | Vrátí uložený řetězec `dumped`. |
| <a id="symbol-ddba964d5a30820b"></a>`SYMBOL-ddba964d5a30820b` · 333–336 | `_CoreHarness.__init__.lambda#2`, náhrada `_core_cache_parse` | [helper `_CoreHarness.__init__`](#symbol-156287f310ad8bd0) | Vrátí dvojici: kontext (zóna `Europe/Prague`, jazyk `cs`, bez primárního CGM a segmentů) a `SimpleNamespace(marker="core")`. |
| <a id="symbol-5795af67593ce16d"></a>`SYMBOL-5795af67593ce16d` · 344 | `_ProfileDb.execute.lambda#1`, atribut `scalar_one_or_none` | [helper `_ProfileDb.execute`](#symbol-df1b35516100f71c) | Vrátí `None`: profil uživatele neexistuje. |
| <a id="symbol-679d6f030d95ffb9"></a>`SYMBOL-679d6f030d95ffb9` · 381–382 | `test_core_cache_failure_never_hides_the_report.boom`, náhrada `_read_cached_artifact` | [případ 2.13 `test_core_cache_failure_never_hides_the_report`](#symbol-851d5d48d5eadb2d) | Asynchronně vyhodí `OSError` „disk plný“. |
| <a id="symbol-c2c7c3a1512190ef"></a>`SYMBOL-c2c7c3a1512190ef` · 397–400 | `test_concurrent_core_requests_build_once.slow_core`, náhrada `build_report_data` | [případ 2.14 `test_concurrent_core_requests_build_once`](#symbol-2069ad7e15b55e2c) | Zvýší `calls`, počká 0,1 s a vrátí `SimpleNamespace(marker="core")`. |
| <a id="symbol-dbec05c78d4fa067"></a>`SYMBOL-dbec05c78d4fa067` · 429–442 | `test_core_cache_hit_restores_context_for_the_caller.fake_core`, náhrada `build_report_data` | [případ 2.15 `test_core_cache_hit_restores_context_for_the_caller`](#symbol-cd8126dd60c834b9) | Zvýší počítadlo, nastaví čtyři kontextové proměnné buildu (zóna, jazyk, primární CGM, segmenty) a vrátí `ReportDataResponse` s `advanced={"ok": True}`. |
| <a id="symbol-27eb8157d497d18d"></a>`SYMBOL-27eb8157d497d18d` · 444–445 | `test_core_cache_hit_restores_context_for_the_caller.fake_revision`, náhrada `_report_data_revision` | [případ 2.15 `test_core_cache_hit_restores_context_for_the_caller`](#symbol-cd8126dd60c834b9) | Vrátí `rev-1`. |
| <a id="symbol-457c49e8e28c78da"></a>`SYMBOL-457c49e8e28c78da` · 447–448 | `test_core_cache_hit_restores_context_for_the_caller.fake_window`, náhrada `_report_window_key` | [případ 2.15 `test_core_cache_hit_restores_context_for_the_caller`](#symbol-cd8126dd60c834b9) | Vrátí `2026-08-04`. |
| <a id="symbol-7b97e694de295f2c"></a>`SYMBOL-7b97e694de295f2c` · 454 | `test_core_cache_hit_restores_context_for_the_caller.lambda#1`, náhrada `_read_cached_artifact` | [případ 2.15 `test_core_cache_hit_restores_context_for_the_caller`](#symbol-cd8126dd60c834b9) | Přes `asyncio.sleep(0, …)` vrátí položku lokálního slovníku podle klíče. |
| <a id="symbol-7e923f0f83d03d44"></a>`SYMBOL-7e923f0f83d03d44` · 456 | `test_core_cache_hit_restores_context_for_the_caller.lambda#2`, náhrada `_write_cached_artifact` | [případ 2.15 `test_core_cache_hit_restores_context_for_the_caller`](#symbol-cd8126dd60c834b9) | Přes `asyncio.sleep(0, …)` uloží artefakt do lokálního slovníku. |
| <a id="symbol-4e15118b16c7c2f2"></a>`SYMBOL-4e15118b16c7c2f2` · 635 | `_reference_add_recovery_times.lambda#1`, klíč `sorted` | [helper `_reference_add_recovery_times`](#symbol-8f5222a9f1664468) | Vrátí čas měření. |
| <a id="symbol-03803ba2d9ba8e73"></a>`SYMBOL-03803ba2d9ba8e73` · 642 | `_reference_add_recovery_times.lambda#2`, klíč `min` | [helper `_reference_add_recovery_times`](#symbol-8f5222a9f1664468) | Vrátí hodnotu měření. |
| <a id="symbol-929ed2f835b81e8d"></a>`SYMBOL-929ed2f835b81e8d` · 674 | `test_add_recovery_times_is_identical_to_the_original.lambda#1`, klíč `sorted` | [případ 2.21 `test_add_recovery_times_is_identical_to_the_original`](#symbol-112499971d0d7954) | Vrátí čas měření. |
| <a id="symbol-54f8f3d74ab0bbfc"></a>`SYMBOL-54f8f3d74ab0bbfc` · 891–893 | `_RealRevisionHarness.__init__.fake_build`, náhrada `_build_report_artifact` | [helper `_RealRevisionHarness.__init__`](#symbol-12758c00448c3f6c) | Zvýší `builds` a vrátí pevné krátké HTML. |
| <a id="symbol-e4ef616eb9301814"></a>`SYMBOL-e4ef616eb9301814` · 895–896 | `_RealRevisionHarness.__init__.fake_window`, náhrada `_report_window_key` | [helper `_RealRevisionHarness.__init__`](#symbol-12758c00448c3f6c) | Vrátí `2026-08-04`. |
| <a id="symbol-fbee077c299fea55"></a>`SYMBOL-fbee077c299fea55` · 898–899 | `_RealRevisionHarness.__init__.fake_read`, náhrada `_read_cached_artifact` | [helper `_RealRevisionHarness.__init__`](#symbol-12758c00448c3f6c) | Vrátí položku `store` podle klíče, jinak `None`. |
| <a id="symbol-997c299cb9b2de67"></a>`SYMBOL-997c299cb9b2de67` · 901–902 | `_RealRevisionHarness.__init__.fake_write`, náhrada `_write_cached_artifact` | [helper `_RealRevisionHarness.__init__`](#symbol-12758c00448c3f6c) | Uloží artefakt do `store`. |
| <a id="symbol-9b8d0cf527ffcd7c"></a>`SYMBOL-9b8d0cf527ffcd7c` · 909 | `_RealRevisionHarness.__init__.lambda#1`, náhrada `_purge_expired_report_cache_sync` | [helper `_RealRevisionHarness.__init__`](#symbol-12758c00448c3f6c) | Vrátí `None`; nic nemaže. |
| <a id="symbol-53641f218ddb4c73"></a>`SYMBOL-53641f218ddb4c73` · 1035–1038 | `_Preload.__init__.fake_validate`, náhrada `_validate_token` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Pro jiný token než `_GOOD_TOKEN` vyhodí `HTTPException` 404 s `report.not_found`, jinak vrátí token harnessu. |
| <a id="symbol-2d2305809c776a8b"></a>`SYMBOL-2d2305809c776a8b` · 1040–1041 | `_Preload.__init__.fake_locale`, náhrada `_resolve_report_locale` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Vrátí `cs`. |
| <a id="symbol-f5812640a82d3dc0"></a>`SYMBOL-f5812640a82d3dc0` · 1043–1049 | `_Preload.__init__.fake_build`, náhrada `_build_report_artifact` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Zvýší `builds`, případně počká zadané zpoždění, případně vyhodí zadanou chybu a vrátí pevné HTML s „REPORT-BODY 7,2 mmol/L“. |
| <a id="symbol-a4a6f99470680014"></a>`SYMBOL-a4a6f99470680014` · 1051–1052 | `_Preload.__init__.fake_revision`, náhrada `_report_data_revision` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Vrátí `rev-preload`. |
| <a id="symbol-87cf1ba0a744e4c6"></a>`SYMBOL-87cf1ba0a744e4c6` · 1054–1055 | `_Preload.__init__.fake_window`, náhrada `_report_window_key` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Vrátí `2026-08-04`. |
| <a id="symbol-a80ef8e33e4774e5"></a>`SYMBOL-a80ef8e33e4774e5` · 1057–1058 | `_Preload.__init__.fake_read`, náhrada `_read_cached_artifact` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Vrátí položku `store` podle klíče, jinak `None`. |
| <a id="symbol-7eb9352e4ea28fa7"></a>`SYMBOL-7eb9352e4ea28fa7` · 1060–1061 | `_Preload.__init__.fake_write`, náhrada `_write_cached_artifact` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Uloží artefakt do `store`. |
| <a id="symbol-d529c40aa74bbd6a"></a>`SYMBOL-d529c40aa74bbd6a` · 1063–1064 | `_Preload.__init__.fake_access`, náhrada `_record_access` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Zvýší `accesses`; nic nezapisuje. |
| <a id="symbol-19ae3cb20fcfec88"></a>`SYMBOL-19ae3cb20fcfec88` · 1068 | `_Preload.__init__.lambda#1`, náhrada `database.AsyncSessionLocal` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Vrátí novou [`_FakeSession`](#symbol-e8f4e971a448996d) s tokenem harnessu. |
| <a id="symbol-f5ec08cad0e15d89"></a>`SYMBOL-f5ec08cad0e15d89` · 1076 | `_Preload.__init__.lambda#2`, náhrada `_purge_expired_report_cache_sync` | [helper `_Preload.__init__`](#symbol-c22262add9fa27c9) | Vrátí `None`; nic nemaže. |
| <a id="symbol-7ab0e347f1e6ca68"></a>`SYMBOL-7ab0e347f1e6ca68` · 61 | `_cgm_series.lambda#1`, klíč `sorted` | [helper `_cgm_series`](#symbol-540ddeb74126fb39) | Vrátí čas měření. |
| <a id="symbol-25e519181a16cdec"></a>`SYMBOL-25e519181a16cdec` · 397–401 | `_breathing._fake`, náhrada `resolve_daily` | [helper `_breathing`](#symbol-86b5665c570b8ef8) | Pro metriku `respiration_min` vrátí slovník den → [`_FakePoint`](#symbol-62c383d89e9645b6) od 1. 8. 2026, pro jiné metriky prázdný slovník. |
| <a id="symbol-b262e1447e2f7450"></a>`SYMBOL-b262e1447e2f7450` · 119–126 | `_ref_detect_phantom_meals._nearest_cgm`, lokální funkce | [helper `_ref_detect_phantom_meals`](#symbol-aa98657f147d6b19) | Lineárně projde měření a vrátí nejbližší do 450 s od cíle; při shodné vzdálenosti ponechá první nalezené. |
| <a id="symbol-c0b27283f8154a79"></a>`SYMBOL-c0b27283f8154a79` · 205 | `test_phantom_meals_identical_to_reference.lambda#1`, klíč `sorted` | [případ 8.1 `test_phantom_meals_identical_to_reference`](#symbol-9263e38d90a1f640) | Vrátí čas dávky. |
| <a id="symbol-e2f94030d4cab5c2"></a>`SYMBOL-e2f94030d4cab5c2` · 332–336 | `test_event_loop_stays_responsive_during_offloaded_cpu.heartbeat`, souběžná úloha | [případ 8.9 `test_event_loop_stays_responsive_during_offloaded_cpu`](#symbol-e7d9965502968ddc) | Dokud není nastavené `stop`, spí 10 ms a zvyšuje `ticks`. |
| <a id="symbol-8b29de5d5edbdcd7"></a>`SYMBOL-8b29de5d5edbdcd7` · 338–343 | `test_event_loop_stays_responsive_during_offloaded_cpu.burn`, práce pro `run_cpu` | [případ 8.9 `test_event_loop_stays_responsive_during_offloaded_cpu`](#symbol-e7d9965502968ddc) | Po dobu 0,4 s opakovaně sčítá čtverce 0–999 a vrátí součet. |
| <a id="symbol-979f87adacba3aac"></a>`SYMBOL-979f87adacba3aac` · 370–374 | `test_second_render_waits_in_queue_instead_of_instant_503.build`, úloha ve slotu | [případ 8.10 `test_second_render_waits_in_queue_instead_of_instant_503`](#symbol-bf23ff2f1801ee8d) | Vstupy: značka a doba. Ve slotu `render_slot(1, 14, "cs")` zapíše `start:` se značkou, počká a zapíše `end:` se značkou. |
| <a id="symbol-b00b8e1ff1bf01c1"></a>`SYMBOL-b00b8e1ff1bf01c1` · 393–396 | `test_queue_is_bounded_and_busy_carries_status.long_build`, úloha ve slotu | [případ 8.11 `test_queue_is_bounded_and_busy_carries_status`](#symbol-2d40154ada3e8de0) | Ve slotu uživatele 42 na 90 dní nastaví `started` a čeká na `release`. |
| <a id="symbol-d935f6033c1c391e"></a>`SYMBOL-d935f6033c1c391e` · 429–432 | `test_queue_wait_timeout_returns_status_not_hang.long_build`, úloha ve slotu | [případ 8.12 `test_queue_wait_timeout_returns_status_not_hang`](#symbol-f20aad31211e4efe) | Ve slotu uživatele 7 na 30 dní nastaví `started` a čeká na `release`. |
| <a id="symbol-2a563f6853faeeb4"></a>`SYMBOL-2a563f6853faeeb4` · 497–501 | `test_concurrent_requests_for_same_report_build_once.fake_build`, náhrada `_build_report_artifact` | [případ 8.15 `test_concurrent_requests_for_same_report_build_once`](#symbol-a6583f2f59353397) | Zvýší `builds`, počká 0,15 s a vrátí pevné krátké HTML. |
| <a id="symbol-a1acbf690c9545ab"></a>`SYMBOL-a1acbf690c9545ab` · 503–504 | `test_concurrent_requests_for_same_report_build_once.fake_revision`, náhrada `_report_data_revision` | [případ 8.15 `test_concurrent_requests_for_same_report_build_once`](#symbol-a6583f2f59353397) | Vrátí `rev-1`. |
| <a id="symbol-5bb905f2847b88f8"></a>`SYMBOL-5bb905f2847b88f8` · 506–507 | `test_concurrent_requests_for_same_report_build_once.fake_read`, náhrada `_read_cached_artifact` | [případ 8.15 `test_concurrent_requests_for_same_report_build_once`](#symbol-a6583f2f59353397) | Vrátí položku lokálního slovníku podle klíče, jinak `None`. |
| <a id="symbol-51f86986f4d18474"></a>`SYMBOL-51f86986f4d18474` · 509–510 | `test_concurrent_requests_for_same_report_build_once.fake_write`, náhrada `_write_cached_artifact` | [případ 8.15 `test_concurrent_requests_for_same_report_build_once`](#symbol-a6583f2f59353397) | Uloží artefakt do lokálního slovníku. |
| <a id="symbol-51a691b25a7cfe90"></a>`SYMBOL-51a691b25a7cfe90` · 516 | `test_concurrent_requests_for_same_report_build_once.lambda#1`, náhrada `_purge_expired_report_cache_sync` | [případ 8.15 `test_concurrent_requests_for_same_report_build_once`](#symbol-a6583f2f59353397) | Vrátí `None`; nic nemaže. |
| <a id="symbol-3b4498a21e39586b"></a>`SYMBOL-3b4498a21e39586b` · 523–525 | `test_concurrent_requests_for_same_report_build_once._FakeDb`, lokální třída atrapy session | [případ 8.15 `test_concurrent_requests_for_same_report_build_once`](#symbol-a6583f2f59353397) | Atrapa session s jedinou metodou `scalar`. |
| <a id="symbol-28ba1086cc98a88a"></a>`SYMBOL-28ba1086cc98a88a` · 524–525 | `test_concurrent_requests_for_same_report_build_once._FakeDb.scalar`, metoda lokální atrapy | [lokální třída `test_concurrent_requests_for_same_report_build_once._FakeDb`](#symbol-3b4498a21e39586b) | Asynchronně vrátí 1 (komentář: token je stále platný). |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy a docstringy jako „never“, „byte-identická“, „truthful“, „all the findings“ nebo „nesmí“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů ověřuje produkční kód jen textovou přítomností výrazu v souboru routeru nebo šablony, ne jeho během; meze to uvádějí. Tvrzení o produkčním chování (pořadí dotazů, prahy, konstanty, obsah katalogů, fixture) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 320 existujících identit k případům, pomocným definicím, registraci a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, SQLite, HTTP klienta, prohlížeč, fixture `backend/tests/conftest.py` ani zařízení. Produkční moduly routerů, služeb a katalogů textů a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
