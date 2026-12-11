# Testy alarmů a CGM: hlídání skupiny, úspěšnost, data, epizody a guard

**Vlastník oblasti:** vývoj / testy hlídání CGM, alarmové cesty, CGM dat a epizod na serveru a v dohledu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_cgm_epizody_b20_2026_10_02.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `admin-dashboard/tests/test_cgm_jako_skupina_2026_09_07.py` | `8187b4eedc856282cfaffe8ec8a73f10bb8ae5d6ecbeb6cdf9402308ce604b5e` | 481 |
| `admin-dashboard/tests/test_uspesnost_upozorneni_je_videt_2026_09_24b.py` | `6c673ebbd17b1b8c5629c51f8dcba1f5e06c7dc730d0576113facd286ddedb76` | 220 |
| `backend/tests/test_agp_cgm_sources_2026_07.py` | `cec5949233bf748fa18112f41bb75ca6e661c4de41058543b93133a535caaa74` | 254 |
| `backend/tests/test_alarmova_cesta_neni_za_zamkem_2026_09_14.py` | `2ea421228185f2c63a58b791fc7bdff7b5abeee04c430abdf95fb2160f5019ed` | 246 |
| `backend/tests/test_cgm_backtest.py` | `9ea1195e73360a75736007b704ca45653cfb28dc51cd2551ee766a87a5ff4663` | 180 |
| `backend/tests/test_cgm_data_contract.py` | `3e201b3e3051b9db5616b3f9319d6d8cf7aacd5d6d4dbb7e3bf30773ae6a72dd` | 356 |
| `backend/tests/test_cgm_epizody_b20_2026_10_02.py` | `d331655b931beb6d8aa6e61f66d6c1c71f2c9014fd3a3d516f335b300cc66b15` | 223 |
| `backend/tests/test_cgm_ingest_guard.py` | `4329576698733a87191c9752d3dedc42ed449c624493bd94c18ea2d0d1e5f1b8` | 254 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla alarmů](../../medicina/alarmy.md) · [Epizody](../../medicina/epizody.md) · [Vstupy, čas a pokrytí CGM](../../medicina/cgm-a-cas.md) · [Pravidla dohledu](../dohled/pravidla.md) · [Hlídač dohledu](../dohled/hlidac.md) · [CGM zdroje a guard](../backend/cgm-zdroje.md) · [Model A](../backend/model-a.md)

Osm testových modulů pokrývá hlídání CGM jako skupiny a úspěšnost upozornění v dohledu, arbitráž zdrojů v AGP, pojistku alarmové cesty proti zámku souhlasu, harness backtestu M1, datový kontrakt M0, funkci epizod a guard kvality CGM při ingestu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 149 evidovaných identit: 92 terminálních test cases, 45 vlastních pomocných definic, 8 registračních kořenů (každý modul jako celek) a 4 vnořené funkce. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Glykémie je v mmol/l, IOB v jednotkách inzulinu U, čas v minutách, hodinách nebo dnech podle testu, procenta úspěšnosti v %. Golden hodnota a práh v testu dokládají, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Alarmovou cestu stránka jen popisuje; prahy ani úplnost seznamů nehodnotí.

- [CALC-ALARM](../../medicina/alarmy.md) — pravidla alarmů; zde jen tematická vazba poplachů dohledu a výjimky nízké hodnoty v guardu, ne mobilní alarm.
- [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md) a [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md) — výsledek upozornění a jeho zobrazení v dohledu.
- [CALC-AGP](../../medicina/statistiky.md) — AGP percentily nad vybranými řádky.
- [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md) a [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md) — backtest M1 a datový kontrakt M0.
- [CALC-CGM-EPISODES](../../medicina/epizody.md) — epizody hypo a hyperglykémie.
- [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md) — vstupy CGM a příznaky kvality guardu.

Případy bez glykemických hodnot (texty a stavy dohledu, pravidlo skupiny, textová kontrola zámků, zápis souboru) vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře v testech uvádějí, z jakých situací očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

## Modul 1: `test_cgm_jako_skupina_2026_09_07.py`

**Zdroj:** `admin-dashboard/tests/test_cgm_jako_skupina_2026_09_07.py`

Modul dohledu zamyká pravidlo „CGM se hlídá jako skupina“: poplach ven o toku dat jen tehdy, když žádný CGM zdroj nemá čerstvá data; mlčí-li jen jeden ze dvou, je to ztráta zálohy viditelná na panelu. Hlídač `HAAlertWatcher` běží proti náhradnímu klientovi z helperu `_client_for`, odeslané zprávy zachytává `_watcher` do seznamu a čas dodávají hodiny `_Clock`. Pravidlo samo (`classify_ingest`), souhrn panelu a k-anonymizovanou kartu volají případy přímo. Tři případy (21–23) čtou stránku `/system` přes fixture `admin_client`. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor nepatří do této dávky a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Funkce `envelope` je importovaná ze stejného nečteného souboru.

### Dohledatelné test cases

<a id="symbol-ec3af636cbce2f73"></a>
#### 1. Ranní situace 7. 9.: Dexcom teče, Libre mlčí, ven nejde nic

**ID:** `SYMBOL-ec3af636cbce2f73` · **Funkce:** `155–169` · **Původní název:** `test_dnesni_rano_neposle_ven_nic`

**Příprava:** Hlídač z `_watcher` se seznamem `sent`, klient `_client_for(_sources(RANO_7_ZARI))`. Konstanta `RANO_7_ZARI` má pět toků: Dexcom `ok` 2 min, Libre `stale` 255,0 h, Garmin `ok` 2 min, Oura `ok` 33,1 h (`daily`) a Health Connect `stale` 149,8 h (`daily`). Jeden cyklus `run_cycle` přes `asyncio.run`; hodiny `_Clock` stojí na 7. 9. 2026 7:35 UTC.

**Požadovaný assert contract:** Mezi odeslanými zprávami není žádná s `component == "ingest_pipeline"` a `watcher._critical["ingest_pipeline"] is False` (cyklus komponentu vyhodnotil).

**Meze:** Jeden cyklus; zprávy ostatních komponent nekontroluje. Produkční [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) se zde nečetly. Vazba na CALC-ALARM je jen tematická: jde o poplach dohledu do Home Assistanta, ne o mobilní alarm glykémie. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-d450a7e16f1aee3e"></a>
#### 2. Ani připomínka po třech hodinách nedorazí

**ID:** `SYMBOL-d450a7e16f1aee3e` · **Funkce:** `172–186` · **Původní název:** `test_ani_pripominka_po_hodinach_nedorazi`

**Příprava:** Stejná data jako případ 1. Po prvním cyklu se hodiny posunou o 3 h 1 min (`clock.advance`) a proběhne druhý cyklus. `_watcher` nastavuje `reminder_hours=3`.

**Požadovaný assert contract:** Po obou cyklech není mezi odeslanými zprávami žádná s `component == "ingest_pipeline"`.

**Meze:** Stav `_critical` po druhém cyklu nekontroluje. Produkční [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) se zde nečetly. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-08fad58971d3c5b9"></a>
#### 3. Oba CGM zdroje mlčí: jeden kritický poplach se jménem obou

**ID:** `SYMBOL-08fad58971d3c5b9` · **Funkce:** `189–208` · **Původní název:** `test_oba_cgm_mlci_je_poplach_a_zprava_to_rekne_narovinu`

**Příprava:** Toky Dexcom `stale` 4 h, Libre `stale` 255,0 h a Garmin `ok` 120 s; jeden cyklus.

**Požadovaný assert contract:** Právě jedna zpráva `ingest_pipeline`, `severity == "critical"`, text obsahuje `NEPŘITÉKÁ GLYKÉMIE`, `Dexcom` i `Libre`.

**Meze:** Komentář v testu říká, že se oba zdroje hlídají díky západce (tekly ve 30denním okně). Test žádnou historii nenastavuje; k-anonymizovaná karta z `_sources` má u všech toků stav `suppressed`. Jak hlídač západku odvozuje, test nedokládá. Produkční [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) se zde nečetly. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-a897f195ea5f76df"></a>
#### 4. Při slepotě dorazí po třech hodinách i připomínka

**ID:** `SYMBOL-a897f195ea5f76df` · **Funkce:** `211–224` · **Původní název:** `test_pripominka_pri_slepote_uz_dorazi`

**Příprava:** Toky Dexcom `stale` 4 h a Libre `stale` 5 h; dva cykly s posunem hodin o 3 h 1 min.

**Požadovaný assert contract:** Závažnosti zpráv `ingest_pipeline` jsou přesně `["critical", "reminder"]` a druhá zpráva obsahuje `glykémie pořád nepřitéká`.

**Meze:** Jen jedna připomínka; další intervaly nekontroluje. Produkční [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) se zde nečetly. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-320643d446373a48"></a>
#### 5. Zpráva nemíchá CGM a ostatní zdroje do jedné závorky

**ID:** `SYMBOL-320643d446373a48` · **Funkce:** `227–242` · **Původní název:** `test_zprava_nemicha_cgm_a_ostatni_do_jedne_zavorky`

**Příprava:** Toky Dexcom `stale` 4 h, Libre `stale` 5 h a Oura `stale` 80 h (`daily`); jeden cyklus.

**Požadovaný assert contract:** První zpráva `ingest_pipeline` obsahuje `mlčí VŠECHNY CGM zdroje (Dexcom, Libre)` a zvlášť `mlčí i Oura`.

**Meze:** Počet zpráv nekontroluje; bez jakékoli zprávy by indexace `[0]` skončila výjimkou místo aserce. Produkční [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) se zde nečetly. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-f697cebd88d9acae"></a>
#### 6. Zdroj mimo CGM zůstává sám za sebe

**ID:** `SYMBOL-f697cebd88d9acae` · **Funkce:** `245–261` · **Původní název:** `test_nectgm_zdroj_zustava_sam_za_sebe`

**Příprava:** Toky Dexcom `ok` 120 s a Oura `stale` 80 h (`daily`); jeden cyklus.

**Požadovaný assert contract:** Právě jedna zpráva `ingest_pipeline`; obsahuje `Oura` a neobsahuje `NEPŘITÉKÁ GLYKÉMIE`. Navíc `garmin` ani `oura` nejsou v `CGM_INGEST_SOURCES`.

**Meze:** Úplný obsah `CGM_INGEST_SOURCES` nekontroluje. Produkční [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) se zde nečetly. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-20fc3c029d828011"></a>
#### 7. Samotný Health Connect nezvoní

**ID:** `SYMBOL-20fc3c029d828011` · **Funkce:** `268–276` · **Původní název:** `test_health_connect_sam_o_sobe_nezvoni`

**Příprava:** Toky Dexcom `ok` 120 s a Health Connect `stale` 149,8 h; `_flow` zde dostává výchozí druh `realtime`, ne `daily` jako v `RANO_7_ZARI`. Jeden cyklus.

**Požadovaný assert contract:** Mezi odeslanými zprávami není žádná s `component == "ingest_pipeline"`.

**Meze:** Neodliší, zda zprávu potlačila výjimka `INGEST_FRESHNESS_EXEMPT`, nebo čerstvý Dexcom. Produkční [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) se zde nečetly. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-c533be8e890cce5d"></a>
#### 8. Vyřazení z hlídání má zapsanou podmínku návratu

**ID:** `SYMBOL-c533be8e890cce5d` · **Funkce:** `279–290` · **Původní název:** `test_vyrazeni_ma_v_kodu_zapsanou_podminku_navratu`

**Příprava:** Bez přípravy; čte se konstanta `INGEST_FRESHNESS_EXEMPT`.

**Požadovaný assert contract:** Množina klíčů je přesně `{"health_connect"}` a každé zdůvodnění obsahuje `VRÁTIT` a má víc než 120 znaků.

**Meze:** Obsah věty kromě slova `VRÁTIT` a délky nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d84012b6ba4a1533"></a>
#### 9. Návrat Health Connect do hlídání stačí smazáním klíče

**ID:** `SYMBOL-d84012b6ba4a1533` · **Funkce:** `293–311` · **Původní název:** `test_vraceni_hc_do_hlidani_je_smazani_jednoho_radku`

**Příprava:** Kopie `INGEST_FRESHNESS_EXEMPT`, dočasné vyprázdnění slovníku a v `finally` obnovení původního obsahu (účinek na globální stav modulu `policy` během testu).

**Požadovaný assert contract:** S prázdnou výjimkou vrací [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48)`([("dexcom", "ok"), ("health_connect", "stale")]).alerting == ("health_connect",)`; po obnovení vrací stejné volání `alerting == ()`.

**Meze:** Ověřuje jen pravidlo, ne hlídač ani panel. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-8438300c5a9ef71d"></a>
#### 10. Jeden ze dvou CGM mlčí: ztracená záloha, ne poplach

**ID:** `SYMBOL-8438300c5a9ef71d` · **Funkce:** `318–323` · **Původní název:** `test_jeden_ze_dvou_je_ztracena_zaloha_ne_poplach`

**Příprava:** Volání pravidla s Dexcom `ok` a Libre `stale`.

**Požadovaný assert contract:** [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) vrací `alerting == ()`, `cgm_backup_lost == ("libre",)`, `cgm_flowing == ("dexcom",)` a `glucose_flowing is True`.

**Meze:** Bez parametru `watched`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-727d10cc39244803"></a>
#### 11. Stárnoucí glykémie pořád teče

**ID:** `SYMBOL-727d10cc39244803` · **Funkce:** `326–330` · **Původní název:** `test_stárnouci_glykemie_porad_tece`

**Příprava:** Volání pravidla s Dexcom `degraded` a Libre `stale`.

**Požadovaný assert contract:** [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) vrací `glucose_flowing is True` a `alerting == ()`.

**Meze:** Docstring vykládá `degraded` jako data stará 15–30 min; test předává jen řetězec stavu, žádné stáří. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d788d6b06adfd24f"></a>
#### 12. Nepoužívaný druhý senzor není výpadek

**ID:** `SYMBOL-d788d6b06adfd24f` · **Funkce:** `333–338` · **Původní název:** `test_nepouzivany_druhy_senzor_nedrzi_skupinu_v_porse`

**Příprava:** Volání pravidla s Dexcom `ok` a Libre `not_instrumented`.

**Požadovaný assert contract:** [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) vrací `glucose_flowing is True`, `alerting == ()` a `cgm_backup_lost == ()`.

**Meze:** Jen kombinace s čerstvým Dexcomem. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-df40eecd2acaa6e8"></a>
#### 13. Žádný instrumentovaný CGM zdroj: o glykémii netvrdí nic

**ID:** `SYMBOL-df40eecd2acaa6e8` · **Funkce:** `341–346` · **Původní název:** `test_zadny_cgm_zdroj_neni_nevime_ne_ne`

**Příprava:** Volání pravidla s Libre i Dexcom ve stavu `not_instrumented`.

**Požadovaný assert contract:** [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) vrací `glucose_flowing is None` a `alerting == ()`.

**Meze:** Prázdný vstup netestuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a92e7104ed156926"></a>
#### 14. Selhaná sonda se počítá jako slepota

**ID:** `SYMBOL-a92e7104ed156926` · **Funkce:** `349–353` · **Původní název:** `test_selhana_sonda_je_taky_slepota`

**Příprava:** Volání pravidla s Dexcom `unknown` a Libre `stale`.

**Požadovaný assert contract:** [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) vrací `glucose_flowing is False` a množina `alerting` je `{"dexcom", "libre"}`.

**Meze:** Jen jedna kombinace se stavem `unknown`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ee94d1b92394f463"></a>
#### 15. Západka omezuje, které zdroje smějí zvonit

**ID:** `SYMBOL-ee94d1b92394f463` · **Funkce:** `356–362` · **Původní název:** `test_zapadka_omezuje_ktere_zdroje_smi_zvonit`

**Příprava:** Řádky Dexcom a Libre, oba `stale`; tři volání s různým `watched`.

**Požadovaný assert contract:** S `watched={"dexcom"}` je množina `alerting` `{"dexcom"}`; s `watched=set()` je `alerting == ()` a zároveň `glucose_flowing is False`.

**Meze:** Jak hlídač množinu `watched` plní, test nedokládá; volá jen [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-06578a040f76042b"></a>
#### 16. K-anonymizovaná karta hlídá CGM jako skupinu

**ID:** `SYMBOL-06578a040f76042b` · **Funkce:** `369–386` · **Původní název:** `test_kanon_karta_taky_hlida_cgm_jako_skupinu`

**Příprava:** Přímé volání `evaluate_sources` se třemi obálkami: prázdný přehled, prázdný systém a karta `ingest` se zdroji Dexcom `pipeline_state` `ok` a Libre `stale`.

**Požadovaný assert contract:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) vrací `result["ingest_pipeline"] is False`.

**Meze:** Docstring odkazuje na další testový soubor o sundaném prahu k-anonymity; ten se zde nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-9a377186dfca301a"></a>
#### 17. K-anonymizovaná karta zvoní, když mlčí oba

**ID:** `SYMBOL-9a377186dfca301a` · **Funkce:** `389–398` · **Původní název:** `test_kanon_karta_zvoni_kdyz_mlci_oba`

**Příprava:** Jako předchozí případ, oba zdroje `stale`.

**Požadovaný assert contract:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) vrací `result["ingest_pipeline"] is True`.

**Meze:** Text zprávy nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-043297c7263a48ea"></a>
#### 18. Řádek karty bez klíče zdroje se ohlásí

**ID:** `SYMBOL-043297c7263a48ea` · **Funkce:** `401–409` · **Původní název:** `test_kanon_radek_bez_klice_se_chova_jako_driv`

**Příprava:** Karta `ingest` s jediným řádkem bez `source_key` a s `pipeline_state` `stale`.

**Požadovaný assert contract:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) vrací `result["ingest_pipeline"] is True`.

**Meze:** Řádek bez klíče kombinovaný s čerstvým CGM zdrojem netestuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-22966c90268636d9"></a>
#### 19. Souhrn řekne, že glykémie teče a záloha mlčí

**ID:** `SYMBOL-22966c90268636d9` · **Funkce:** `416–422` · **Původní název:** `test_souhrn_rekne_ze_glykemie_tece_a_zaloha_mlci`

**Příprava:** Volání souhrnu panelu nad `RANO_7_ZARI`.

**Požadovaný assert contract:** [`ingest_group_summary`](../dohled/pravidla.md#symbol-1d91a9a636a34c26) vrací text obsahující `Glykémie teče`, `Dexcom`, `ZÁLOHA MLČÍ` a `Libre`, `glucose_flowing is True` a seznam klíčů `exempt` přesně `["health_connect"]`.

**Meze:** Pole `state` nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-130a3f347139a926"></a>
#### 20. Souhrn při slepotě mluví narovinu

**ID:** `SYMBOL-130a3f347139a926` · **Funkce:** `425–429` · **Původní název:** `test_souhrn_pri_slepote_mluvi_narovinu`

**Příprava:** Souhrn nad toky Dexcom `stale` 4 h a Libre `stale` 255 h.

**Požadovaný assert contract:** [`ingest_group_summary`](../dohled/pravidla.md#symbol-1d91a9a636a34c26) vrací text obsahující `NEVÍME, KOLIK JE CUKRU` a `glucose_flowing is False`.

**Meze:** Celý text ani pole `state` nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b12518baf7fb01b7"></a>
#### 21. Souhrn přežije rozbitý vstup a stránka nespadne

**ID:** `SYMBOL-b12518baf7fb01b7` · **Funkce:** `432–439` · **Původní název:** `test_souhrn_neni_urazlivy_kdyz_neni_z_ceho`

**Příprava:** Fixture `admin_client`. Souhrn se volá se vstupy `None`, `[]`, `"nesmysl"` a `[None, 42, {"key": None}]`.

**Požadovaný assert contract:** [`ingest_group_summary`](../dohled/pravidla.md#symbol-1d91a9a636a34c26) vrací pro každý vstup `glucose_flowing is None` a `state is None`; `GET /system` vrací stavový kód 200.

**Meze:** Požadavek na `/system` jde s výchozí odpovědí fixture, ne s rozbitým vstupem. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-9d66bbe6e9d82fd5"></a>
#### 22. Panel ukazuje skupinový verdikt i mlčící Libre

**ID:** `SYMBOL-9d66bbe6e9d82fd5` · **Funkce:** `442–457` · **Původní název:** `test_panel_ukazuje_skupinovy_verdikt_i_mlcici_libre`

**Příprava:** Fixture `admin_client` a `fake_api`; odpověď `/system` dostane `data` s `ingest` = `RANO_7_ZARI`.

**Požadovaný assert contract:** Text `GET /system` obsahuje `🩸 Glykémie (CGM jako skupina)`, `ZÁLOHA MLČÍ`, `system.ingest[libre]`, `naposledy před 255.0 h`, `system.ingest[health_connect]`, `Dočasně bez hlídání čerstvosti` a `VRÁTIT DO HLÍDÁNÍ`.

**Meze:** Kontroluje výskyt řetězců, ne jejich umístění v řádcích. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-5524d2eee5d06522"></a>
#### 23. Skupinový řádek nebarví stav platformy

**ID:** `SYMBOL-5524d2eee5d06522` · **Funkce:** `460–476` · **Původní název:** `test_skupinovy_radek_nebarvi_platformu`

**Příprava:** Stejná příprava jako předchozí případ. Výřez textu začíná prvním výskytem `ingest.cgm_group` a končí před dalším `<div class="metric-row`, pokud existuje.

**Požadovaný assert contract:** Výřez neobsahuje `status-badge`.

**Meze:** Hranice řádku je textová; když další `metric-row` chybí, výřez sahá do konce stránky. Docstring o výpočtu stavu v `dashboard.js` je tvrzení autora testu. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-admin-dashboard-tests-test-cgm-jako-skupina-2026-09-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_cgm_jako_skupina_2026_09_07.py` · **Umístění:** `1–481` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje ráno 7. 9. 2026: hlídač `ingest_flow` poslal do Home Assistanta zprávy o nepřitékajících datech Libre a Health Connect, zatímco Dexcom tekl; podle docstringu by takový poplach zvonil napořád. Odtud dvě úrovně: poplach ven jen tehdy, když žádný CGM zdroj nemá čerstvá data, a tichá poznámka na panelu, když mlčí jen jeden. Health Connect je dočasně vyňat s podmínkou návratu v `policy.INGEST_FRESHNESS_EXEMPT`. Importuje `HAAlertWatcher` a `evaluate_sources` z `app.alerting`, `BackendCredentials` z `app.api_client`, `CGM_INGEST_SOURCES`, `INGEST_FRESHNESS_EXEMPT`, `classify_ingest` a `ingest_group_summary` z `app.policy` a `envelope` z `tests.conftest`. Modulová konstanta `RANO_7_ZARI` je pět toků z případu 1. Nemá `pytestmark` ani asynchronní testy; cyklus hlídače spouští `asyncio.run`. Konec souboru tvoří tři komentářové řádky bez kódu. Příkaz spuštění v docstringu je projektový pokyn, ne zde provedený běh.

<a id="symbol-d235c671429e7739"></a>
#### `_flow`

**ID:** `SYMBOL-d235c671429e7739` · **Umístění:** `58–63` · **Role:** pomocná definice

Vstupy `key`, `state`, `age_seconds` (s) a `kind` (výchozí `realtime`). Vrátí slovník toku: klíč, druh, stav, stáří, `freshness` rovné stavu a `last_ingest_at`, které je `None` jen při `age_seconds is None`, jinak pevný řetězec 7. 9. 2026 05:00 UTC nezávislý na stáří. Bez účinků. Podle výskytu jména ve zdroji ho používá 6 z 23 případů modulu (č. 3, 4, 5, 6, 7, 20); dále modulové konstanty, v modulu 2 případ č. 15.

<a id="symbol-d90f60713d0bf79f"></a>
#### `_sources`

**ID:** `SYMBOL-d90f60713d0bf79f` · **Umístění:** `77–94` · **Role:** pomocná definice

Vstupy: seznam toků a volitelné `kanon`. Vrátí osm odpovědí backendu zabalených přes `envelope`: přehled s prázdným systémem, systém s `ingest` = toky, modely, k-anonymizovanou kartu `ingest`, Model A, shadow, chyby a pacienty (`patient-ops-v1`, žádní pacienti, `worst_state` `ok`). Bez `kanon` má karta pro každý tok řádek `suppressed` s důvodem `cohort_below_k` a `k_threshold` 5. Argument `kanon` žádné volání v souborech této stránky nepředává. Bez účinků. Podle výskytu jména ve zdroji ho používá 7 z 23 případů modulu (č. 1, 2, 3, 4, 5, 6, 7); dále v modulu 2 případ č. 15.

<a id="symbol-0a6ea125dc3daca2"></a>
#### `_Clock`

**ID:** `SYMBOL-0a6ea125dc3daca2` · **Umístění:** `97–105` · **Role:** pomocná definice

Nastavitelné hodiny pro hlídač: hodnota, volání vrací hodnotu a metoda posunu. Používají ji `_watcher` a případy 2 a 4, které hodiny posouvají.

<a id="symbol-2ad9f2945ba344b1"></a>
#### `_Clock.__init__`

**ID:** `SYMBOL-2ad9f2945ba344b1` · **Umístění:** `98–99` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-0a6ea125dc3daca2)

Bez argumentů nastaví čas na 7. 9. 2026 7:35 UTC.

<a id="symbol-1bcc9fafb809bddd"></a>
#### `_Clock.__call__`

**ID:** `SYMBOL-1bcc9fafb809bddd` · **Umístění:** `101–102` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-0a6ea125dc3daca2)

Bez argumentů vrátí aktuální nastavený čas; hlídač ho volá jako `now`.

<a id="symbol-920b6054c85f2e59"></a>
#### `_Clock.advance`

**ID:** `SYMBOL-920b6054c85f2e59` · **Umístění:** `104–105` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-0a6ea125dc3daca2)

Klíčová slova předá do `timedelta` a čas o ně posune. Mění stav hodin.

<a id="symbol-94e7233f44162f59"></a>
#### `_watcher`

**ID:** `SYMBOL-94e7233f44162f59` · **Umístění:** `108–122` · **Role:** pomocná definice

Vstupy: seznam `sent` a volitelné hodiny. Vytvoří `HAAlertWatcher` bez klienta, s testovacím jménem a heslem správce, testovací adresou webhooku a testovací adresou dohledu (hodnoty se neopisují), `interval_seconds=1`, `reminder_hours=3`, odesílačem `sender` a hodinami `clock` nebo novými `_Clock`. Klienta dosadí až volající do `_client`. Nic neodesílá po síti. Podle výskytu jména ve zdroji ho používá 7 z 23 případů modulu (č. 1, 2, 3, 4, 5, 6, 7); dále v modulu 2 případ č. 15.

<a id="symbol-39e98a180b86ce20"></a>
#### `_client_for`

**ID:** `SYMBOL-39e98a180b86ce20` · **Umístění:** `125–148` · **Role:** pomocná definice

Vstup: slovník odpovědí z `_sources`. Vrátí instanci lokální třídy `_Client`, která napodobuje API klienta dohledu. Podle výskytu jména ve zdroji ho používá 7 z 23 případů modulu (č. 1, 2, 3, 4, 5, 6, 7); dále v modulu 2 případ č. 15.

<a id="symbol-4f273fc753d9c657"></a>
#### `_client_for._Client`

**ID:** `SYMBOL-4f273fc753d9c657` · **Umístění:** `126–146` · **Role:** pomocná definice · **Vlastník:** [`_client_for`](#symbol-39e98a180b86ce20)

Lokální třída ve funkci `_client_for` se třemi metodami: přihlášení, čtení koncových bodů a čtení pacientů. Odpovědi bere z uzávěru `payloads`.

<a id="symbol-48cccc7fada4a8de"></a>
#### `_client_for._Client.login`

**ID:** `SYMBOL-48cccc7fada4a8de` · **Umístění:** `127–128` · **Role:** pomocná definice · **Vlastník:** [`_client_for._Client`](#symbol-4f273fc753d9c657)

Argumenty ignoruje a vrátí `BackendCredentials` se dvěma testovacími tokenovými řetězci (hodnoty se neopisují).

<a id="symbol-a4ee996f5f528e66"></a>
#### `_client_for._Client.get`

**ID:** `SYMBOL-a4ee996f5f528e66` · **Umístění:** `130–143` · **Role:** pomocná definice · **Vlastník:** [`_client_for._Client`](#symbol-4f273fc753d9c657)

Vstupy `endpoint`, `token` a klíčové `window`; token a okno ignoruje. Pro sedm cest (`/overview`, `/system`, `/models`, `/system/ingest-health`, `/model-a/status`, `/model-a/shadow`, `/errors/top`) vrátí připravenou odpověď, pro `/accounts-consents` pevně stav `ok` s prázdnými daty. Komentář: bez pole `sber_bez_souhlasu` jde o starší backend a poplach o souhlasech se nevyhlásí. Neznámá cesta skončí výjimkou `KeyError`.

<a id="symbol-afaa74f5a1af3328"></a>
#### `_client_for._Client.get_patient_ops`

**ID:** `SYMBOL-afaa74f5a1af3328` · **Umístění:** `145–146` · **Role:** pomocná definice · **Vlastník:** [`_client_for._Client`](#symbol-4f273fc753d9c657)

Token ignoruje a vrátí připravenou odpověď `patients`.

## Modul 2: `test_uspesnost_upozorneni_je_videt_2026_09_24b.py`

**Zdroj:** `admin-dashboard/tests/test_uspesnost_upozorneni_je_videt_2026_09_24b.py`

Modul dohledu hlídá, že souhrn výsledků upozornění (trefná, planá, „nevíme“) je na stránce `/system` vidět, procento se počítá jen z rozhodnutých a z výsledků nevzniká žádný poplach. Data smyček skládají helpery `_smycka` a `_vysledek`; poslední případ používá helpery `_watcher`, `_sources`, `_flow` a `_client_for` z modulu 1 této stránky. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor nepatří do této dávky a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-80bda749bedacb84"></a>
#### 1. Tři stavy mají popisek a „nevíme“ není „v pořádku“ ani nula

**ID:** `SYMBOL-80bda749bedacb84` · **Funkce:** `73–82` · **Původní název:** `test_tri_stavy_maji_popisek_a_nevime_neni_ok_ani_nula`

**Příprava:** Bez přípravy; čte se `OUTCOME_STATE_LABELS` a konstanty stavů.

**Požadovaný assert contract:** Klíče jsou přesně `OUTCOME_MEASURED`, `OUTCOME_UNKNOWN` a `OUTCOME_NOT_MEASURED`. Pro `OUTCOME_UNKNOWN` je ikona otazník, krátký text obsahuje `nevíme` a neobsahuje `v pořádku`, nápověda obsahuje `0 %` a (bez ohledu na velikost písmen) `nevíme`. Ikona měřeného stavu je `🎯`, neměřeného `⚪`, a nápověda měřeného stavu obsahuje `nepípá`.

**Meze:** Celé znění popisků nekontroluje. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-1a3ece6069093b31"></a>
#### 2. Měřící smyčka má český popisek

**ID:** `SYMBOL-1a3ece6069093b31` · **Funkce:** `85–90` · **Původní název:** `test_merici_smycka_ma_cesky_popisek`

**Příprava:** Bez přípravy; čte se `OUTCOME_TASK_LABELS`.

**Požadovaný assert contract:** `notification_outcome_monitor` je mezi klíči a každý popisek je neprázdný a liší se od svého klíče.

**Meze:** Docstring říká, že seznam je opsaný z backendového `task_registry.OUTCOME_TASKS`; test ho s backendem neporovnává (dohled je samostatný balík). Že jde o češtinu, test nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-3c9cdd6de9176df1"></a>
#### 3. Úspěšnost se počítá bez „nevíme“

**ID:** `SYMBOL-3c9cdd6de9176df1` · **Funkce:** `95–103` · **Původní název:** `test_souhrn_pocita_uspesnost_bez_nevime`

**Příprava:** Souhrn nad `MA_DATA`: `notification_outcome_monitor` s 7 trefnými, 3 planými a 5 „nevíme“; `outcome_monitor` a `dexcom_sync` jako neměřící.

**Požadovaný assert contract:** [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3) vrací `present is True`, jediný řádek `notification_outcome_monitor` ve stavu `OUTCOME_MEASURED` s ikonou `🎯`, čtveřici (trefné, plané, nevíme, celkem) `(7, 3, 5, 15)`, `hit_rate_pct == 70.0` (procenta, 7 z 7 + 3) a popisek začínající `🔔`.

**Meze:** Jen jedna měřící smyčka. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md), [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-820676437c1b0159"></a>
#### 4. Bez dat je stav „nevíme“, ne nula

**ID:** `SYMBOL-820676437c1b0159` · **Funkce:** `106–112` · **Původní název:** `test_souhrn_bez_dat_je_nevime_a_ne_nula`

**Příprava:** Souhrn nad `ZATIM_NEVIME` (měřící smyčka s nulovými počty a jedna neměřící).

**Požadovaný assert contract:** [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3) vrací `present is True`; první řádek má stav `OUTCOME_UNKNOWN`, `hit_rate_pct is None` a `total == 0`.

**Meze:** Počet řádků nekontroluje. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-dbc971566e801fa7"></a>
#### 5. Samé „nevíme“ nedá nula procent

**ID:** `SYMBOL-dbc971566e801fa7` · **Funkce:** `115–119` · **Původní název:** `test_jen_nevime_neni_nula_procent`

**Příprava:** Jediná měřící smyčka s 9 výsledky „nevíme“ a žádným rozhodnutým.

**Požadovaný assert contract:** [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3) vrací řádek ve stavu `OUTCOME_MEASURED` s `hit_rate_pct is None`.

**Meze:** Docstring uvádí výpadek CGM jako příklad; test žádná CGM data nemodeluje. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-e2395dc1890961c4"></a>
#### 6. Procento se přepočítá ze součtů, ne z čísla backendu

**ID:** `SYMBOL-e2395dc1890961c4` · **Funkce:** `122–128` · **Původní název:** `test_procento_se_pocita_ze_souctu_ne_z_backendu`

**Příprava:** Výsledek s 1 trefným a 3 planými, kterému test přepíše `hit_rate_pct` na `99.0`.

**Požadovaný assert contract:** [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3) vrací `hit_rate_pct == 25.0`.

**Meze:** Zaokrouhlení u neceločíselného podílu nekontroluje. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-a2d11a8ad48f5929"></a>
#### 7. Neměřící smyčky se nevypisují, součet u nich se ukáže jako neměřený

**ID:** `SYMBOL-a2d11a8ad48f5929` · **Funkce:** `131–136` · **Původní název:** `test_nemerici_smycky_se_nevypisuji_ale_soucet_u_nich_je_nalez`

**Příprava:** Souhrn nad `MA_DATA`; pak samostatně smyčka `outcome_monitor` s `measured=False` a 2 trefnými.

**Požadovaný assert contract:** V souhrnu `MA_DATA` není řádek `outcome_monitor`. Ve druhém souhrnu [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3) vrací první řádek ve stavu `OUTCOME_NOT_MEASURED`.

**Meze:** Druhá část ukazuje, že neměřící smyčka s nenulovým součtem v řádcích je; komentář to nazývá nálezem, test ale jinou signalizaci než stav nekontroluje. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-73676b691d7f2178"></a>
#### 8. Starší backend bez pole výsledků

**ID:** `SYMBOL-73676b691d7f2178` · **Funkce:** `139–141` · **Původní název:** `test_starsi_backend_bez_pole_neni_present`

**Příprava:** Souhrn nad `STARSI_BACKEND` (dvě smyčky bez pole `outcome`).

**Požadovaný assert contract:** [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3) vrací `present is False` a `rows == []`.

**Meze:** Jen chybějící pole, ne pole s hodnotou `None`. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-23b96a5a84a9f6f8"></a>
#### 9. Souhrn přežije nesmyslný vstup

**ID:** `SYMBOL-23b96a5a84a9f6f8` · **Funkce:** `144–151` · **Původní název:** `test_souhrn_prezije_nesmysl`

**Příprava:** Vstupy `None`, `3`, `"x"` a seznam se `None`, číslem, řádkem s číselným jménem a řádkem s výsledkem nesprávných typů (`"ano"`, `True`, `"2"`, `None`).

**Požadovaný assert contract:** [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3) vrací vždy seznam `rows` a každý řádek má `total == 0` a `hit_rate_pct is None`.

**Meze:** Počet řádků ani `present` nekontroluje. Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-8c69d0a37041f842"></a>
#### 10. Stránka /system vypíše trefné, plané, „nevíme“ a úspěšnost

**ID:** `SYMBOL-8c69d0a37041f842` · **Funkce:** `156–164` · **Původní název:** `test_system_vypise_trefne_plane_a_nevime`

**Příprava:** Fixture `admin_client` a `fake_api`; `schedulers.items` = `MA_DATA`.

**Požadovaný assert contract:** Text `GET /system` obsahuje `🎯 Úspěšnost upozornění`, `system.schedulers[notification_outcome_monitor].outcome` a `trefných 7 · planých 3 · nevíme 5 · úspěšnost 70.0 %` (před „nevíme“ s ikonou otazníku); neobsahuje řádky `system.schedulers[outcome_monitor].outcome` ani `system.schedulers[dexcom_sync].outcome`.

**Meze:** Procento je v textu s desetinnou tečkou. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-d5267774b7ea35cc"></a>
#### 11. Stránka bez dat řekne „zatím nevíme“, ne nulu

**ID:** `SYMBOL-d5267774b7ea35cc` · **Funkce:** `167–172` · **Původní název:** `test_system_bez_dat_rekne_zatim_nevime_a_ne_nulu`

**Příprava:** Fixture `admin_client` a `fake_api`; `schedulers.items` = `ZATIM_NEVIME`.

**Požadovaný assert contract:** Text obsahuje kód řádku `notification_outcome_monitor` a `zatím nevíme — zatím 0 vyhodnocených`; neobsahuje `úspěšnost 0.0 %` ani `úspěšnost 0 %`.

**Meze:** Jiné zápisy nuly nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-95589780808458d2"></a>
#### 12. Starší backend: stránka netvrdí nic

**ID:** `SYMBOL-95589780808458d2` · **Funkce:** `175–180` · **Původní název:** `test_system_starsi_backend_netvrdi_nic`

**Příprava:** Fixture `admin_client` a `fake_api`; `schedulers.items` = `STARSI_BACKEND`.

**Požadovaný assert contract:** Text obsahuje `data-code="system.schedulers.outcome"` a `netvrdíme nic`, neobsahuje `trefných`.

**Meze:** Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-fb6f87b1136ce0c1"></a>
#### 13. Bez jediné smyčky stránka řekne „nevíme“

**ID:** `SYMBOL-fb6f87b1136ce0c1` · **Funkce:** `183–187` · **Původní název:** `test_system_bez_smycek_vubec_rekne_nevime`

**Příprava:** Fixture beze změny; podle docstringu má výchozí odpověď `items: []`.

**Požadovaný assert contract:** Text obsahuje `data-code="system.schedulers.outcome"` a `netvrdíme nic`.

**Meze:** Výchozí obsah fixture se zde nečetl. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-dfef7bc573498deb"></a>
#### 14. Řádek úspěšnosti není odznak stavu

**ID:** `SYMBOL-dfef7bc573498deb` · **Funkce:** `190–200` · **Původní název:** `test_system_radek_neni_status_badge`

**Příprava:** Fixture `admin_client` a `fake_api`; `schedulers.items` = `MA_DATA`. Výřez řádku začíná posledním `<div class="metric-row` před kódem řádku `notification_outcome_monitor` a končí prvním `</div>` s koncem řádku hledaným až 200 znaků za kódem (nebo koncem textu).

**Požadovaný assert contract:** Výřez neobsahuje `status-badge` ani `data-alert-state`.

**Meze:** Hranice řádku je textová heuristika. Podmínka testuje výskyt `</div>` s koncem řádku od kódu řádku, hledání ale začíná o 200 znaků dál; leží-li jediný výskyt v těchto 200 znacích, skončí `index` výjimkou. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz modul). Vazba: [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-276ec8084cc1cf01"></a>
#### 15. Samé plané poplachy nevyvolají žádný poplach

**ID:** `SYMBOL-276ec8084cc1cf01` · **Funkce:** `205–220` · **Původní název:** `test_same_plane_poplachy_neposlou_zadny_poplach`

**Příprava:** Hlídač z `_watcher` modulu 1; zdroje `_sources([_flow("dexcom", "ok", 120)])`, v nichž test nahradí `schedulers` jedinou smyčkou `notification_outcome_monitor` s 0 trefnými a 10 planými. Klient `_client_for(zdroje)`, jeden cyklus.

**Požadovaný assert contract:** Seznam odeslaných zpráv je prázdný (žádná komponenta) a `watcher._critical["ingest_pipeline"] is False`.

**Meze:** Příprava stojí na helperech modulu 1 této stránky. Produkční [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) se zde nečetly. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-admin-dashboard-tests-test-uspesnost-upozorneni-je-videt-2026-09-24b"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_uspesnost_upozorneni_je_videt_2026_09_24b.py` · **Umístění:** `1–220` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: backend od 24. 9. sčítá, jak dopadla upozornění (`task_registry.record_outcome`, podle docstringu asi 90 min po doručení), a posílá to v `/system` v `schedulers.items[].outcome`; modul zamyká popisky tří stavů, výpočet souhrnu, zobrazení na `/system` a to, že z výsledků nevzniká poplach. Importuje šest jmen z `app.policy` a helpery `_client_for`, `_flow`, `_sources` a `_watcher` z `tests.test_cgm_jako_skupina_2026_09_07` (modul 1 této stránky). Modulové konstanty: `MA_DATA` (měřící smyčka se 7/3/5 a dvě neměřící), `ZATIM_NEVIME` (měřící smyčka s nulami a jedna neměřící) a `STARSI_BACKEND` (dvě smyčky bez pole `outcome`). Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-feaec85e9e754dd4"></a>
#### `_smycka`

**ID:** `SYMBOL-feaec85e9e754dd4` · **Umístění:** `40–47` · **Role:** pomocná definice

Vstupy `name`, volitelný `outcome` a `state` (výchozí `ok`). Vrátí řádek plánovače s pevným časem posledního úspěchu 24. 9. 2026 07:59 UTC, nulou po sobě jdoucích selhání, 3 zpracovanými položkami a intervalem 1800 s; pole `outcome` přidá jen při zadaném výsledku. Bez účinků. Podle výskytu jména ve zdroji ho používá 4 z 15 případů modulu (č. 5, 6, 7, 15); dále modulové konstanty.

<a id="symbol-2e1ff472c6986171"></a>
#### `_vysledek`

**ID:** `SYMBOL-2e1ff472c6986171` · **Umístění:** `50–56` · **Role:** pomocná definice

Vstupy: počty trefných, planých a „nevíme“ a příznak `measured` (výchozí pravda). Vrátí slovník s počty, součtem a `hit_rate_pct` = trefné / (trefné + plané) × 100 zaokrouhlené na 1 desetinné místo, nebo `None` při nulovém jmenovateli. Bez účinků. Podle výskytu jména ve zdroji ho používá 4 z 15 případů modulu (č. 5, 6, 7, 15); dále modulové konstanty.

## Modul 3: `test_agp_cgm_sources_2026_07.py`

**Zdroj:** `backend/tests/test_agp_cgm_sources_2026_07.py`

Serverový modul ověřuje, že AGP endpoint při souběhu dvou CGM zdrojů nesčítá body obou senzorů. Statement sestavený endpointem se provede nad in-memory SQLite s tabulkou `GlucoseReading.__table__`; aserce tedy kontrolují skutečně vybrané řádky z poslední zachycené dotazové odpovědi, ne text SQL. Hodnoty glykémie jsou v mmol/l, čas v minutách a dnech od skutečného aktuálního času UTC. Modul přepisuje fixture `setup_schema` na prázdnou a autouse fixture `_no_profile_tz` nahrazuje časovou zónu profilu. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné další fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-677d02c1a49e1aec"></a>
#### 1. Souběh dvou zdrojů se nezdvojí

**ID:** `SYMBOL-677d02c1a49e1aec` · **Funkce:** `152–176` · **Původní název:** `test_overlapping_sources_are_not_double_counted`

**Příprava:** Řady `libre_api` 5,0 mmol/l a `dexcom_g7` 10,0 mmol/l ve stejných časech po 5 min za posledních 14 dní od aktuálního času UTC.

**Požadovaný assert contract:** [`get_agp_data`](../backend/report-trend-agp.md#symbol-0a6612b42156b6fe)`(days=14, …)` vrátí neprázdné body; množina mediánů `p50` je podmnožinou `{5.0, 10.0}` a neobsahuje 7,5. Poslední zachycený dotaz vrátil právě polovinu řádků a jen jednu hodnotu.

**Meze:** Který zdroj vyhraje, test neurčuje. Ostatní percentily nekontroluje. Pořadí dotazů (arbitráž [`_load_cgm_sources`](../backend/report-cgm-vyber-a-pokryti.md#symbol-5dafd3473561228f) jako první, data AGP jako poslední) je předpoklad helperu `_agp_rows`. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-d9391a135e342a4a"></a>
#### 2. Jediný zdroj dává stejný výsledek jako bez arbitráže

**ID:** `SYMBOL-d9391a135e342a4a` · **Funkce:** `180–209` · **Původní název:** `test_single_source_behaviour_is_unchanged`

**Příprava:** Řada `libre_api` 6,2 mmol/l za 14 dní a čtyři rušivé řádky 9,9 mmol/l (+3 h `manual`, +4 h `mock`, +5 h kalibrace, +6 h smazaný). Nejdřív běh s arbitráží, pak s [`_apply_cgm_sources`](../backend/report-cgm-vyber-a-pokryti.md#symbol-d4a85544d8a4e85a) nahrazeným vnořeným `_noop` nad novou databází.

**Požadovaný assert contract:** Seřazené dvojice (hodnota, čas) z posledního dotazu se v obou bězích rovnají, `model_dump()` všech bodů se rovná a jediná vybraná hodnota je 6,2.

**Meze:** Stav „před opravou“ jen napodobuje vypnutím arbitráže, jak uvádí docstring; dřívější kód nespouští. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-bf2672c028f8a8fa"></a>
#### 3. Předání zdroje neztratí žádný úsek

**ID:** `SYMBOL-bf2672c028f8a8fa` · **Funkce:** `213–230` · **Původní název:** `test_handover_keeps_data_from_both_periods`

**Příprava:** `libre_api` 5,0 mmol/l prvních 7 dní a `dexcom_g7` 10,0 mmol/l dalších 7 dní, bez souběhu.

**Požadovaný assert contract:** Po [`get_agp_data`](../backend/report-trend-agp.md#symbol-0a6612b42156b6fe) vrátil poslední dotaz všechny řádky a hodnoty `{5.0, 10.0}`.

**Meze:** Vrácené body AGP nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-722aa85c3213f861"></a>
#### 4. Interní AGP reportu také arbitruje zdroje

**ID:** `SYMBOL-722aa85c3213f861` · **Funkce:** `234–246` · **Původní název:** `test_internal_agp_also_arbitrates_sources`

**Příprava:** Stejná data jako případ 1.

**Požadovaný assert contract:** [`get_agp_data_internal`](../backend/report-trend-agp.md#symbol-071368135e221d39)`(user_id=1, days=14, …)` vrátí neprázdné body; mediány (klíč `p50`) jsou podmnožinou `{5.0, 10.0}` bez 7,5 a poslední dotaz vrátil polovinu řádků.

**Meze:** Počet distinktních hodnot nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-a5e314a99edabaca"></a>
#### 5. Bez senzorových dat prázdný výsledek

**ID:** `SYMBOL-a5e314a99edabaca` · **Funkce:** `250–254` · **Původní název:** `test_no_sensor_data_is_safe`

**Příprava:** Jediný ruční řádek 9,9 mmol/l před hodinou.

**Požadovaný assert contract:** [`get_agp_data`](../backend/report-trend-agp.md#symbol-0a6612b42156b6fe) vrátí `[]`.

**Meze:** Úplně prázdnou tabulku netestuje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-AGP](../../medicina/statistiky.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-agp-cgm-sources-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_agp_cgm_sources_2026_07.py` · **Umístění:** `1–254` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (NALEZ-4, 31. 7. 2026, P2): veřejný `/export/agp-data` a jeho interní dvojče pro HTML/PDF report nedělaly arbitráž CGM zdrojů, takže při souběhu Libre a Dexcom padaly body obou senzorů do stejného pětiminutového bloku AGP. Importuje `GlucoseReading`, router `export_report` jako `er` a `create_engine`. Nemá `pytestmark` ani asynchronní testy; koroutiny endpointu spouští `_run`. Přepisuje fixture `setup_schema` a definuje autouse fixture `_no_profile_tz`. Příkaz s `--noconftest` v docstringu je projektový pokyn, ne zde provedený běh.

<a id="symbol-39ed121752f5e6db"></a>
#### `setup_schema`

**ID:** `SYMBOL-39ed121752f5e6db` · **Umístění:** `30–32` · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 29), která jen vrátí řízení. Přepisuje stejnojmennou fixture z nečteného `conftest.py`, aby modul nepotřeboval PostgreSQL. Pytest ji použije podle jména; žádný případ ji nevolá.

<a id="symbol-658b2c2b2fcebdfc"></a>
#### `_Result`

**ID:** `SYMBOL-658b2c2b2fcebdfc` · **Umístění:** `36–52` · **Role:** pomocná definice

Výsledek dotazu nad připravenými řádky. Docstring: SQLite při bindu zahazuje časovou zónu, hodnoty jsou ale UTC, takže porovnání v SQL platí; zónu vrací `_aware` při čtení. Vytváří ji `SqliteDb.execute`.

<a id="symbol-296fe161c29d05c7"></a>
#### `_Result.__init__`

**ID:** `SYMBOL-296fe161c29d05c7` · **Umístění:** `45–46` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-658b2c2b2fcebdfc)

Uloží řádky beze změny.

<a id="symbol-2f34563e10acc92a"></a>
#### `_Result.fetchall`

**ID:** `SYMBOL-2f34563e10acc92a` · **Umístění:** `48–49` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-658b2c2b2fcebdfc)

Vrátí nový seznam uložených řádků.

<a id="symbol-1da47c4756fc56f8"></a>
#### `_Result.all`

**ID:** `SYMBOL-1da47c4756fc56f8` · **Umístění:** `51–52` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-658b2c2b2fcebdfc)

Vrátí nový seznam uložených řádků (stejně jako `fetchall`).

<a id="symbol-30d3080297dbb347"></a>
#### `_aware`

**ID:** `SYMBOL-30d3080297dbb347` · **Umístění:** `55–67` · **Role:** pomocná definice

Vstup: řádky SQLAlchemy. Prázdný vstup vrátí `[]`. Jinak vytvoří `namedtuple` se jmény polí prvního řádku a každému času bez zóny doplní UTC; ostatní hodnoty nechá. Bez účinků. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nevolá přímo; používají ho helpery [`SqliteDb`](#symbol-5f01492f75e0efef).

<a id="symbol-5f01492f75e0efef"></a>
#### `SqliteDb`

**ID:** `SYMBOL-5f01492f75e0efef` · **Umístění:** `70–84` · **Role:** pomocná definice

Asynchronní fasáda nad synchronním spojením SQLite. Zaznamenává dvojice (statement, řádky) každého dotazu do `calls`, aby test viděl, co endpoint z databáze vytáhl. Vytváří ji jen [`_make_db`](#symbol-b9f1f08d7023e912); seznam `calls` čte [`_agp_rows`](#symbol-24f666382bc66f04). Případy ji přímo nejmenují.

<a id="symbol-c912ab860bcd14fc"></a>
#### `SqliteDb.__init__`

**ID:** `SYMBOL-c912ab860bcd14fc` · **Umístění:** `77–79` · **Role:** pomocná definice · **Vlastník:** [`SqliteDb`](#symbol-5f01492f75e0efef)

Uloží spojení a založí prázdný seznam `calls`.

<a id="symbol-3e24544a13cc32ba"></a>
#### `SqliteDb.execute`

**ID:** `SYMBOL-3e24544a13cc32ba` · **Umístění:** `81–84` · **Role:** pomocná definice · **Vlastník:** [`SqliteDb`](#symbol-5f01492f75e0efef)

Asynchronní metoda: provede statement synchronně, řádky převede přes `_aware`, připíše dvojici do `calls` a vrátí `_Result`. Účinek: dotaz do in-memory databáze a záznam do `calls`.

<a id="symbol-4c9489f35b237174"></a>
#### `_User`

**ID:** `SYMBOL-4c9489f35b237174` · **Umístění:** `87–89` · **Role:** pomocná definice

Náhrada přihlášeného uživatele s jediným atributem `id`. Používají ho 4 z 5 případů modulu (č. 1, 2, 3, 5) jako `current_user` pro `get_agp_data`; případ 4 předává interní funkci přímo `user_id=1`.

<a id="symbol-7db6f22d31081448"></a>
#### `_User.__init__`

**ID:** `SYMBOL-7db6f22d31081448` · **Umístění:** `88–89` · **Role:** pomocná definice · **Vlastník:** [`_User`](#symbol-4c9489f35b237174)

Nastaví `id` (výchozí 1).

<a id="symbol-b9f1f08d7023e912"></a>
#### `_make_db`

**ID:** `SYMBOL-b9f1f08d7023e912` · **Umístění:** `92–110` · **Role:** pomocná definice

Vstup: pětice (hodnota, čas, zdroj, kalibrace, smazáno). Vytvoří in-memory SQLite, založí tabulku `GlucoseReading.__table__` a vloží řádky s `id` od 1, uživatelem 1, bez sériového čísla a surové hodnoty, idempotenčním klíčem `k<pořadí>` a časy vzniku a změny = aktuální čas UTC. Vrátí `SqliteDb`. Účinek: jen dočasná databáze v paměti. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-6a9bf4a90dfd4fc2"></a>
#### `_series`

**ID:** `SYMBOL-6a9bf4a90dfd4fc2` · **Umístění:** `113–119` · **Role:** pomocná definice

Vstupy: zdroj, hodnota (mmol/l), začátek, konec a krok (výchozí 5 min). Vrátí pětice pro `_make_db` v intervalu [začátek, konec) bez kalibrace a smazání. Bez účinků. Podle výskytu jména ve zdroji ho používá 4 z 5 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-6249055406764ab0"></a>
#### `_no_profile_tz`

**ID:** `SYMBOL-6249055406764ab0` · **Umístění:** `123–136` · **Role:** pomocná definice

Autouse fixture (dekorátor na ř. 122) pro všech 5 případů. Přes `monkeypatch` nahradí `er.resolve_user_timezone` vnořenou `_tz` a před i po testu nastaví kontextové proměnné `er._cgm_primary_var` a `er._cgm_segments_var` na `None`. Komentář: bez resetu by test viděl segmenty předchozího testu. Účinek: dočasná změna modulu routeru.

<a id="symbol-8043822418a3675a"></a>
#### `_run`

**ID:** `SYMBOL-8043822418a3675a` · **Umístění:** `139–140` · **Role:** pomocná definice

Spustí koroutinu přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-24f666382bc66f04"></a>
#### `_agp_rows`

**ID:** `SYMBOL-24f666382bc66f04` · **Umístění:** `143–148` · **Role:** pomocná definice

Vrátí řádky posledního zachyceného dotazu `db.calls[-1][1]`. Docstring: první dotaz je arbitráž zdrojů, poslední data pro percentily; to je předpoklad autora testu, produkční pořadí dotazů se zde nečetlo. Podle výskytu jména ve zdroji ho používá 4 z 5 případů modulu (č. 1, 2, 3, 4).

## Modul 4: `test_alarmova_cesta_neni_za_zamkem_2026_09_14.py`

**Zdroj:** `backend/tests/test_alarmova_cesta_neni_za_zamkem_2026_09_14.py`

Serverový modul je pojistka, že vyjmenované endpointy alarmové cesty glykémie a cesty ven nemají v dekorátoru zámek souhlasu. Kontrola je textová: helpery čtou zdrojový text routerů, odstraní komentáře a hledají v nejbližším bloku nad definicí funkce řetězec `require_consent` nebo `_CONSENT_GATE`. Routery samotné se v tomto balíku nečetly; modul neimportuje aplikaci kromě `models.consent_purpose` v posledním případu. Alarmovou cestu tato stránka jen popisuje; zda je seznam úplný, nehodnotí. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné další fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-ac44762b2279aa9a"></a>
#### 1. Vyjmenované endpointy alarmové cesty nemají zámek souhlasu

**ID:** `SYMBOL-ac44762b2279aa9a` · **Funkce:** `149–166` · **Zmrazený rozsah (historie):** `148–165` · **Původní název:** `test_alarmova_cesta_nema_zamek_souhlasu`

**Příprava:** Parametrizace `soubor, funkce, duvod` z `_ALARMOVA_CESTA`, tedy 5 instancí s ID `<jméno souboru bez cesty>::<funkce>` (např. `glucose.py::list_readings`): `routers/glucose.py` [`list_readings`](../backend/glucose-ingest.md#symbol-cd94dc81ba56e814), `routers/garmin_ciq.py` `get_current`, `routers/consents.py` `revoke_consent`, `routers/report_html.py` `get_html_report` a `get_pdf_report`. Dekorátor `@pytest.mark.parametrize` je na řádcích 144–148, definice funkce na 149.

**Požadovaný assert contract:** Pro každou instanci soubor pod `backend/` existuje, `_existuje_funkce` je pravda a `_ma_zamek` je nepravda; zprávy aserce obsahují důvod ze seznamu.

**Meze:** Kontrola je textová a čte jen nejbližší blok nad definicí (viz `_blok_dekoratoru`). Zámek jinou cestou (závislost celého routeru, middleware, kontrola v těle funkce) by nezachytila. Routery se zde nečetly. Úplnost seznamu tato stránka nehodnotí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e77b2d2c15406db3"></a>
#### 2. Každá položka seznamu má důvod

**ID:** `SYMBOL-e77b2d2c15406db3` · **Funkce:** `169–175` · **Zmrazený rozsah (historie):** `168–174` · **Původní název:** `test_seznam_ma_u_kazde_polozky_duvod`

**Příprava:** Bez přípravy; prochází `_ALARMOVA_CESTA`.

**Požadovaný assert contract:** Každý důvod má víc než 40 znaků.

**Meze:** Obsah důvodu nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-9f6bf17b649dc471"></a>
#### 3. Měřidlo zámku opravdu zámek najde

**ID:** `SYMBOL-9f6bf17b649dc471` · **Funkce:** `178–196` · **Zmrazený rozsah (historie):** `177–195` · **Původní název:** `test_pojistka_opravdu_umi_zamek_najit`

**Příprava:** Soubor `routers/glucose.py`.

**Požadovaný assert contract:** [`create_readings_batch`](../backend/glucose-ingest.md#symbol-9efcd3332d249446) existuje a `_ma_zamek` u ní vrací pravdu; u [`list_readings`](../backend/glucose-ingest.md#symbol-cd94dc81ba56e814) vrací nepravdu.

**Meze:** Docstring uvádí, že zámek na `POST /glucose/readings/` je od D-01 (care_analytics); test hledá jen řetězce `require_consent` nebo `_CONSENT_GATE`, účel souhlasu neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-69dd6591223c59e7"></a>
#### 4. Sdílení ven je za vlastní branou, už ne za souhlasem

**ID:** `SYMBOL-69dd6591223c59e7` · **Funkce:** `199–246` · **Zmrazený rozsah (historie):** `198–245` · **Původní název:** `test_sdileni_ven_je_za_branou_byt_uz_ne_za_souhlasem`

**Příprava:** Import `CONSENT_PURPOSE_SET` a `ConsentPurpose` z `models.consent_purpose`; textové čtení `routers/export_report.py`.

**Požadovaný assert contract:** `ConsentPurpose` nemá atribut `REPORT_SHARING`, `report_sharing` není v `CONSENT_PURPOSE_SET`, [`generate_report`](../backend/report-export-tokeny-csv.md#symbol-cb100ebd8738962c) existuje a nemá zámek souhlasu a text souboru obsahuje `_potvrzeni_sdileni` i `sharing_acknowledged`.

**Meze:** Poslední dvě aserce hledají jen výskyt řetězců kdekoli v souboru; že [`generate_report`](../backend/report-export-tokeny-csv.md#symbol-cb100ebd8738962c) bránu [`_potvrzeni_sdileni`](../backend/report-export-tokeny-csv.md#symbol-6fa136bf79071cd8) opravdu volá, test nedokládá. Docstring popisuje změnu testu z 18. 9. 2026 (účel odebrán, sdílení se potvrzuje pokaždé). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-alarmova-cesta-neni-za-zamkem-2026-09-14"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_alarmova_cesta_neni_za_zamkem_2026_09_14.py` · **Umístění:** `1–246` · **Role:** registrační kořen

Pytest modul jako kořen sběru (řádek 1 je deklarace kódování). Docstring (AUD-07 část 2, 14. 9. 2026): audit navrhl doplnit `require_consent` na deset routerů; dva z endpointů ale leží na cestě, po které se vyhodnocují hypo alarmy, a podle citovaného komentáře mobilu je `GET /glucose/readings/` pro uživatele jen s Dexcomem jediným zdrojem nočních alarmů. Pravidlo: bezpečnostní cestu zavírá jen výslovné rozhodnutí člověka. Docstring výslovně netvrdí, že ostatní zámky jsou špatně. Modulové konstanty: `_BACKEND` (adresář `backend/`) a `_ALARMOVA_CESTA` s pěti trojicemi (soubor, funkce, důvod). Komentář vysvětluje, proč se čte text a ne `ast.parse` (podle komentáře `routers/report_html.py` používá syntaxi Pythonu 3.12). Kromě `from __future__ import annotations` importuje jen `Path` a `pytest`. Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-8bf28678df6e011f"></a>
#### `_bez_komentaru`

**ID:** `SYMBOL-8bf28678df6e011f` · **Umístění:** `104–105` · **Zmrazený rozsah (historie):** `103–104` · **Role:** pomocná definice

Vrátí část řádku před prvním znakem `#`. Odřízne tak i `#` uvnitř řetězce. Bez účinků. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nevolá přímo; používají ho helpery [`_blok_dekoratoru`](#symbol-b48f3f341a4aa01f).

<a id="symbol-b48f3f341a4aa01f"></a>
#### `_blok_dekoratoru`

**ID:** `SYMBOL-b48f3f341a4aa01f` · **Umístění:** `108–129` · **Zmrazený rozsah (historie):** `107–128` · **Role:** pomocná definice

Vstupy: cesta a jméno funkce. Přečte soubor jako UTF-8 a najde první řádek, jehož text bez komentáře obsahuje `def <funkce>(`. Od řádku nad ním sbírá směrem nahoru řádky bez komentáře; skončí prázdným řádkem (ten nezahrne), nebo po zahrnutí prvního řádku začínajícího `@`. Vrátí sebrané řádky v původním pořadí, bez nalezené definice `None`. Docstring mluví o dekorátorech nad `async def`; kód ale najde každý řádek s `def <funkce>(`, tedy i synchronní funkci, a ze složených dekorátorů zachytí jen nejbližší. Platí kód. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nevolá přímo; používají ho helpery [`_existuje_funkce`](#symbol-6e455db525f3f011), [`_ma_zamek`](#symbol-eaecfb21ae7a3f6b).

<a id="symbol-eaecfb21ae7a3f6b"></a>
#### `_ma_zamek`

**ID:** `SYMBOL-eaecfb21ae7a3f6b` · **Umístění:** `132–137` · **Zmrazený rozsah (historie):** `131–136` · **Role:** pomocná definice

Pro nenalezenou funkci vyvolá `AssertionError` se jménem funkce a souboru. Jinak vrátí pravdu, když blok z `_blok_dekoratoru` obsahuje `require_consent` nebo `_CONSENT_GATE`. Podle výskytu jména ve zdroji ho používá 3 z 4 případů modulu (č. 1, 3, 4).

<a id="symbol-6e455db525f3f011"></a>
#### `_existuje_funkce`

**ID:** `SYMBOL-6e455db525f3f011` · **Umístění:** `140–141` · **Zmrazený rozsah (historie):** `139–140` · **Role:** pomocná definice

Vrátí, zda `_blok_dekoratoru` funkci našel. Podle výskytu jména ve zdroji ho používá 3 z 4 případů modulu (č. 1, 3, 4).

## Modul 5: `test_cgm_backtest.py`

**Zdroj:** `backend/tests/test_cgm_backtest.py`

Serverový modul testuje harness M1 backtestu: kauzální tvorbu vzorků, rozdělení na foldy s uzavřeným holdoutem, hodnocení bez holdoutu, zachovaný rozdíl starých predikcí M278, zóny Clarkovy mřížky a ověřený atomický zápis. Data jsou syntetická (helpery `_synthetic_readings` a `_falling_sample`), glykémie v mmol/l. Databázi nepoužívá, fixture `setup_schema` přepisuje na prázdnou. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné další fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-ef29f351ce595dfc"></a>
#### 1. Vzorky jsou kauzální a historie je jen ze stejné relace

**ID:** `SYMBOL-ef29f351ce595dfc` · **Funkce:** `55–83` · **Původní název:** `test_sample_builder_is_causal_and_uses_only_same_session_history`

**Příprava:** `_synthetic_readings()` a navíc měření `delayed` 20,0 mmol/l změřené 1. 1. 2026 00:07 UTC, dostupné až 2. 1. 2026 00:00 UTC.

**Požadovaný assert contract:** [`build_samples`](../backend/model-a-vyzkum.md#symbol-44bec7795c22c01a) vrátí diagnostiku s `valid_samples == len(samples)`; u každého vzorku má každý bod historie čas měření i dostupnosti nejpozději v čase rozhodnutí a stejnou relaci. Vzorky s rozhodnutím před 2. 1. 2026 nemají v historii `delayed`.

**Meze:** Že nějaké vzorky vzniknou, nevyžaduje (aserce `all` nad prázdnou množinou je pravdivá). Bod 00:07 leží mimo pětiminutovou mřížku řady. Vazba: [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md), [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-0a16b326aadcaef7"></a>
#### 2. Foldy jsou disjunktní podle relací a bodů, holdout zapečetěný

**ID:** `SYMBOL-0a16b326aadcaef7` · **Funkce:** `86–105` · **Původní název:** `test_split_manifest_has_session_and_raw_point_disjoint_folds_and_sealed_holdout`

**Příprava:** Vzorky z [`build_samples`](../backend/model-a-vyzkum.md#symbol-44bec7795c22c01a) nad `_synthetic_readings()`; [`build_split_manifest`](../backend/model-a-vyzkum.md#symbol-b266d728afadb68c) s `dataset_fingerprint="sha256:test"`.

**Požadovaný assert contract:** Aspoň 2 foldy; holdout má `status == "SEALED"`, není otevřený a nemá spočítané metriky. V každém foldu jsou relace i surové body tréninku a validace disjunktní a validační ID nejsou v holdoutu.

**Meze:** Průnik tréninku s holdoutem nekontroluje. Vazba: [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md).

<a id="symbol-eca5465b149759b7"></a>
#### 3. Hodnocení nevrací predikci pro holdout

**ID:** `SYMBOL-eca5465b149759b7` · **Funkce:** `108–119` · **Původní název:** `test_evaluator_never_returns_a_holdout_prediction`

**Příprava:** Vzorky a manifest jako v předchozím případu; [`evaluate_folds`](../backend/model-a-vyzkum.md#symbol-f4a4e1c08a677791).

**Požadovaný assert contract:** Predikce `persistence` nejsou prázdné a žádná predikce žádného modelu nepatří vzorku z holdoutu.

**Meze:** Hodnoty predikcí ani metriky nekontroluje. Vazba: [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md).

<a id="symbol-10368e4a9749af9f"></a>
#### 4. Zachovaný rozdíl starých predikcí M278 při chybějícím IOB

**ID:** `SYMBOL-10368e4a9749af9f` · **Funkce:** `155–161` · **Původní název:** `test_legacy_m278_missing_iob_difference_is_preserved`

**Příprava:** Vzorek z `_falling_sample()` (6,0 / 5,5 / 5,0 mmol/l, sklon −0,1 mmol/l za minutu).

**Požadovaný assert contract:** [`server_m278_prediction`](../backend/model-a-vyzkum.md#symbol-ea6439cdb1c3252c) s `point_in_time_iob=None` vrací `None`, s `1.0` U vrací `approx(2.0)` mmol/l. [`mobile_m278_prediction`](../backend/model-a-vyzkum.md#symbol-df8c242adf6771f1) s `None` vrací `approx(2.0)` a s `0.5` U vrací `None`.

**Meze:** Test rozdíl obou starých větví jen fixuje; proč se liší, neuvádí a stránka to nehodnotí. Vazba: [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md).

<a id="symbol-d65469f7034c1afb"></a>
#### 5. Pět známých příkladů pokryje zóny A až E

**ID:** `SYMBOL-d65469f7034c1afb` · **Funkce:** `164–169` · **Původní název:** `test_clarke_error_grid_known_examples_cover_all_zones`

**Příprava:** Přímá volání se dvěma čísly.

**Požadovaný assert contract:** [`_clarke_zone`](../backend/model-a-vyzkum.md#symbol-108626b3ec0e15de) vrací pro `(5.0, 5.5)` „A“, `(10.0, 13.0)` „B“, `(5.0, 12.0)` „C“, `(14.0, 8.0)` „D“ a `(10.0, 3.0)` „E“.

**Meze:** Jeden bod na zónu; který argument je reference a jakou mají jednotku, test neuvádí. Vazba: [CALC-MODEL-A-BACKTEST](../../medicina/model-a-vyzkum.md).

<a id="symbol-33a7cb0ac612c460"></a>
#### 6. Ověřený atomický zápis zanechá úplný obsah s LF

**ID:** `SYMBOL-33a7cb0ac612c460` · **Funkce:** `172–180` · **Původní název:** `test_verified_atomic_write_reads_back_complete_lf_payload`

**Příprava:** Fixture `tmp_path`, soubor `report.md`, obsah dvou řádků s LF; `_verified_atomic_write` ze skriptu `scripts.m1_baseline_backtest` (skript M1 baseline) se zavolá dvakrát.

**Požadovaný assert contract:** Bajty souboru se rovnají obsahu a v adresáři nezůstal žádný soubor `*.codex-tmp`.

**Meze:** Účinek jen v dočasném adresáři pytest. Selhání zápisu netestuje. Produkční skript se zde nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-cgm-backtest"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_cgm_backtest.py` · **Umístění:** `1–180` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čisté testy harnessu M1 bez databáze, servírovací cesty a hodnocení holdoutu. Importuje `_verified_atomic_write` ze `scripts.m1_baseline_backtest`, sedm jmen ze `services.cgm_backtest` (`CgmSample`, `_clarke_zone`, `build_samples`, `build_split_manifest`, `evaluate_folds`, `mobile_m278_prediction`, `server_m278_prediction`) a `ContractReading`, `RawCgmReading` ze `services.cgm_data_contract`. Konstanta `UTC`. Nemá `pytestmark` ani asynchronní testy; přepisuje fixture `setup_schema`.

<a id="symbol-5a77d099f4562d20"></a>
#### `setup_schema`

**ID:** `SYMBOL-5a77d099f4562d20` · **Umístění:** `26–27` · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 25), která jen vrátí řízení; přepisuje stejnojmennou fixture z nečteného `conftest.py`. Žádný případ ji nevolá.

<a id="symbol-2cc04980f8df4ad8"></a>
#### `_synthetic_readings`

**ID:** `SYMBOL-2cc04980f8df4ad8` · **Umístění:** `30–52` · **Role:** pomocná definice

Bez vstupů vrátí 1 560 syntetických `RawCgmReading`: 10 relací začínajících 1. 1. 2026 UTC po 10 dnech (poslední začíná 91. den), v každé 156 bodů po 5 min (13 h). Hodnota je 5,5 + 0,02 × (index mod 20) + 0,05 × číslo relace mmol/l, dostupnost 30 s po měření, zdroj `libre_api` a jedno sériové číslo pro všechny body. Docstring mluví o rozprostření do 100 dní. Bez účinků. Podle výskytu jména ve zdroji ho používá 3 z 6 případů modulu (č. 1, 2, 3).

<a id="symbol-4e09fd2d28cf5cf1"></a>
#### `_falling_sample`

**ID:** `SYMBOL-4e09fd2d28cf5cf1` · **Umístění:** `122–152` · **Role:** pomocná definice

Bez vstupů vrátí `CgmSample`: tři body 6,0 / 5,5 / 5,0 mmol/l v 0, 5 a 10 min od 1. 1. 2026 UTC (zdroj `libre_api`, rodina `libre`, jedna relace), štítek jako kopie posledního bodu s hodnotou 2,0 mmol/l ve 40 min, rozhodnutí v 10 min, cíl ve 40 min a sklon −0,1 mmol/l za minutu. Bez účinků. Podle výskytu jména ve zdroji ho používá 1 z 6 případů modulu (č. 4).

## Modul 6: `test_cgm_data_contract.py`

**Zdroj:** `backend/tests/test_cgm_data_contract.py`

Serverový modul testuje datový kontrakt M0 nad syntetickými měřeními: tvrdé výluky, rozdělení na relace, duplicity, kauzální výběr zdroje v čase rozhodnutí, konstrukci štítku za 30 min, normalizaci letního času a zdrojově závislou mezeru cesty štítku pro Libre. Měření vytváří helper `reading` od 1. 1. 2026 00:00 UTC; minuty jsou od tohoto počátku, glykémie v mmol/l. Databázi nepoužívá, fixture `setup_schema` přepisuje na prázdnou. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné další fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-e5028116ca861102"></a>
#### 1. Tvrdé výluky: smazané, ruční, mock a kalibrace

**ID:** `SYMBOL-e5028116ca861102` · **Funkce:** `56–74` · **Původní název:** `test_hard_exclusions_remove_deleted_manual_mock_and_calibration`

**Příprava:** Pět měření: `real` (0 min), `deleted` (5), `manual` se zdrojem `manual` (10), `mock` (15) a `cal` s kalibrací (20).

**Požadovaný assert contract:** [`prepare_readings`](../backend/model-a.md#symbol-8f2d1e422e81ff3c) ponechá jen `real`; důvody výluk jsou `cal` → `calibration`, `deleted` → `deleted`, `manual` → `manual`, `mock` → `mock`.

**Meze:** Každý důvod jedním měřením. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-8e63cf2a63e5787f"></a>
#### 2. Relace podle zdroje, sériového čísla a ostře větší mezery

**ID:** `SYMBOL-8e63cf2a63e5787f` · **Funkce:** `77–92` · **Původní název:** `test_sessionization_uses_source_serial_and_strictly_greater_gap`

**Příprava:** Měření 1 (0 min), 2 (30), 3 (61), 4 (62, sériové číslo `sensor-b`) a 5 (63, zdroj `dexcom_g7`, sériové číslo `sensor-a`).

**Požadovaný assert contract:** Po [`prepare_readings`](../backend/model-a.md#symbol-8f2d1e422e81ff3c) mají 1 a 2 stejnou relaci, 2 a 3 různou, 3 a 4 různou a 3 a 5 různou.

**Meze:** Komentáře „přesně 30 min zůstává“ a „31 min začíná novou“ odpovídají časům v kódu. Mezeru mezi 30 a 31 min netestuje. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-c3760298565b6507"></a>
#### 3. Shodná duplicita se sloučí, rozporná se vyloučí celá

**ID:** `SYMBOL-c3760298565b6507` · **Funkce:** `95–115` · **Původní název:** `test_equivalent_duplicate_is_deduplicated_and_conflict_is_fully_excluded`

**Příprava:** `a` a `b` v 0 min s 6,0 mmol/l; `c` 6,1 a `d` 7,2 mmol/l v 5 min.

**Požadovaný assert contract:** [`prepare_readings`](../backend/model-a.md#symbol-8f2d1e422e81ff3c) ponechá jen `a`; skupiny duplicit mají důvody `["duplicate_exact", "duplicate_conflict"]`; vyloučené jsou `b` (`duplicate_exact`), `c` a `d` (`duplicate_conflict`).

**Meze:** Hranici rozdílu mezi shodou a rozporem test nedokládá (rozdíl 0,1 i 1,2 mmol/l je zde rozpor). Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-25d506be37956088"></a>
#### 4. Výběr zdroje jen z dat dostupných v čase rozhodnutí

**ID:** `SYMBOL-25d506be37956088` · **Funkce:** `118–152` · **Původní název:** `test_source_selection_is_point_in_time_and_ignores_future_availability`

**Příprava:** [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4) se záznamníkem rozhodnutí `decision_sink=decisions.append`: `libre-now` 6,0 v 0 min; `dexcom-delayed` 9,0 změřené ve 4 min, dostupné ve 20 min; 11 budoucích měření Dexcom 9,0 v 10–60 min.

**Požadovaný assert contract:** [`CgmDataContract.select_source`](../backend/model-a.md#symbol-b08eff6e478edbc9) pro 00:05 vybere `libre-now` s důvodem `single_causal_candidate` a záznamník obsahuje právě toto rozhodnutí.

**Meze:** Jeden čas rozhodnutí. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-3ac0708aa8dc7521"></a>
#### 5. Rozpor souběžných senzorů vede ke zdržení, shoda k nejčerstvějšímu

**ID:** `SYMBOL-3ac0708aa8dc7521` · **Funkce:** `155–175` · **Původní název:** `test_concurrent_disagreement_abstains_and_agreement_chooses_freshest`

**Příprava:** Čas 00:05. Rozpor: Libre 5,0 mmol/l ve 4 min a Dexcom 6,2 v 5 min. Shoda: Libre 5,8 ve 4 min a Dexcom 6,2 v 5 min.

**Požadovaný assert contract:** [`CgmDataContract.select_source`](../backend/model-a.md#symbol-b08eff6e478edbc9) se při rozporu zdrží (`abstained`, důvod `concurrent_sensor_conflict`); při shodě se nezdrží, vybere `dexcom` s důvodem `concurrent_sensors_agree_freshest_causal`.

**Meze:** Mez shody (zde rozdíl 0,4 mmol/l shoda, 1,2 mmol/l rozpor) test neuvádí; stránka ji nehodnotí. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-a185c705a802a4f7"></a>
#### 6. Štítek je přímé pozorování v toleranci a ve stejné relaci

**ID:** `SYMBOL-a185c705a802a4f7` · **Funkce:** `178–207` · **Původní název:** `test_label_is_direct_observation_with_tolerance_and_same_session`

**Příprava:** Osm měření po 5 min s hodnotou 6 + index/10 mmol/l; rozhodnutí v 00:00. Druhá smlouva: kotva v 0 min a měření `late` 7,0 mmol/l v 00:32:31.

**Požadovaný assert contract:** [`CgmDataContract.construct_label`](../backend/model-a.md#symbol-0a1acaa083e90fde) vrátí důvod `observed_same_session`, měření v 00:30 a hodnotu `approx(6.6)`. Ve druhé smlouvě je `reading` `None` s důvodem `missing_target_in_session`.

**Meze:** Komentář uvádí toleranci ±2:30 kolem cíle; test ji ověřuje jen bodem těsně za ní, ne bodem těsně uvnitř. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-8dd6e38acee2eb0f"></a>
#### 7. Štítek nepřekročí mezeru ani výměnu senzoru

**ID:** `SYMBOL-8dd6e38acee2eb0f` · **Funkce:** `210–236` · **Původní název:** `test_label_never_crosses_gap_or_sensor_transition`

**Příprava:** Mezera: `anchor` 0, `p1` 5, `p2` 27 a `label` 30 min (díra 22 min). Výměna: `anchor` a `old-5` se sériovým číslem `old`, `new-label` ve 30 min se `new`.

**Požadovaný assert contract:** [`CgmDataContract.construct_label`](../backend/model-a.md#symbol-0a1acaa083e90fde) vrátí u mezery `None` s důvodem `label_path_crosses_gap`, u výměny `None` s důvodem `missing_target_in_session`.

**Meze:** Jen Libre zdroj. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-36f34f5194421fc4"></a>
#### 8. Normalizace na UTC je bezpečná při změně času na jaře i na podzim

**ID:** `SYMBOL-36f34f5194421fc4` · **Funkce:** `239–282` · **Původní název:** `test_utc_normalization_is_dst_safe_for_spring_and_fall_transitions`

**Příprava:** Zóna `Europe/Prague`. Jaro: 29. 3. 2026 01:55 a 03:00 místního času. Podzim: 25. 10. 2026 02:55 s `fold=0` a 02:00 s `fold=1`.

**Požadovaný assert contract:** [`prepare_readings`](../backend/model-a.md#symbol-8f2d1e422e81ff3c) dá v obou případech rozdíl 5 min a stejnou relaci.

**Meze:** Neexistující místní čas jarní mezery netestuje. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-1da86319cea562f0"></a>
#### 9. Čas bez zóny se odmítne

**ID:** `SYMBOL-1da86319cea562f0` · **Funkce:** `285–297` · **Původní název:** `test_naive_timestamp_is_rejected`

**Příprava:** Jedno měření s časem 1. 1. 2026 bez časové zóny.

**Požadovaný assert contract:** [`prepare_readings`](../backend/model-a.md#symbol-8f2d1e422e81ff3c) vrátí prázdné `readings` a první vyloučení má důvod `invalid_timestamp`.

**Meze:** Jen jedno měření. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-1d816d9100a286ed"></a>
#### 10. Mezera v2 podle zdroje vrací štítky Libre řadě po 15 min

**ID:** `SYMBOL-1d816d9100a286ed` · **Funkce:** `300–322` · **Původní název:** `test_v2_source_aware_gap_recovers_libre_15min_series`

**Příprava:** Devět měření Libre po 15 min s hodnotou 6,0 + index/10 mmol/l. Výchozí [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4) a přísná varianta s [`ContractConfig`](../backend/model-a.md#symbol-2ffd983aed19e169)`(max_label_path_gap_libre=timedelta(minutes=10))`.

**Požadovaný assert contract:** Součet štítků přes [`CgmDataContract.decision_times`](../backend/model-a.md#symbol-4caa8e1e630c5c2a) je ve výchozí konfiguraci 7 a v přísné 0.

**Meze:** Komentář na ř. 304 uvádí mezeru Libre v2 20 min, komentář na ř. 308 (a ř. 349 v dalším případu) 16 min. Kód výchozí hodnotu nenastavuje ani nečte, nastavuje jen přísných 10 min; platí kód. Výchozí hodnota konfigurace se zde nečetla. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-f1eb1adee5641962"></a>
#### 11. Mezera v2 nemění řadu Dexcom

**ID:** `SYMBOL-f1eb1adee5641962` · **Funkce:** `325–344` · **Původní název:** `test_v2_source_aware_gap_leaves_dexcom_unchanged`

**Příprava:** 13 měření `dexcom_share` po 5 min, sériové číslo `dex-1`, hodnota 6,0 + index/20 mmol/l.

**Požadovaný assert contract:** Vnořená funkce `labels` dá s výchozí konfigurací stejný počet štítků jako s přísnou mezerou Libre 10 min.

**Meze:** Absolutní počet štítků nekontroluje. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-480ab8794c3514d1"></a>
#### 12. Skutečný výpadek dál přeruší cestu štítku Libre

**ID:** `SYMBOL-480ab8794c3514d1` · **Funkce:** `347–356` · **Původní název:** `test_v2_real_outage_still_breaks_libre_label_path`

**Příprava:** Libre `g0` 0, `g1` 22 a `g2` 30 min.

**Požadovaný assert contract:** [`CgmDataContract.construct_label`](../backend/model-a.md#symbol-0a1acaa083e90fde) pro rozhodnutí v 00:00 vrátí `None` s důvodem `label_path_crosses_gap`.

**Meze:** Komentář vztahuje výsledek k mezeře Libre 16 min a k mezeře relace; obě hodnoty test nenastavuje. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-cgm-data-contract"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_cgm_data_contract.py` · **Umístění:** `1–356` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: testy kontraktu M0, záměrně čisté a nezávislé na databázi. Importuje `CgmDataContract`, `ContractConfig`, `RawCgmReading` a `prepare_readings` ze `services.cgm_data_contract` a `ZoneInfo`. Konstanta `UTC`. Nemá `pytestmark` ani asynchronní testy; přepisuje fixture `setup_schema`.

<a id="symbol-93912d4a1845a7a3"></a>
#### `setup_schema`

**ID:** `SYMBOL-93912d4a1845a7a3` · **Umístění:** `20–23` · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 19); docstring: přepis celosadové fixture PostgreSQL pro tento čistý modul. Jen vrátí řízení. Žádný případ ji nevolá.

<a id="symbol-78bc881650b3fe3c"></a>
#### `reading`

**ID:** `SYMBOL-78bc881650b3fe3c` · **Umístění:** `26–53` · **Role:** pomocná definice

Vstupy: ID, minuta od 1. 1. 2026 00:00 UTC, hodnota (výchozí 6,0 mmol/l) a klíčová `source` (výchozí `libre_api`), `serial` (výchozí `sensor-a`), `available_minute`, `deleted` a `calibration`. Vrátí `RawCgmReading`; dostupnost je zadaná minuta, jinak čas měření. Bez účinků. Podle výskytu jména ve zdroji ho používá 10 z 12 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 10, 11, 12).

## Modul 7: `test_cgm_epizody_b20_2026_10_02.py`

**Zdroj:** `backend/tests/test_cgm_epizody_b20_2026_10_02.py`

Serverový modul porovnává jedinou funkci epizod `cgm_epizody` s reportovou funkcí `detect_hypo_events` nad modelovými řadami. Řady skládají helpery `_r` a `_rada` od pevného času `T0` = 30. 9. 2026 10:00 UTC; minuty jsou od `T0`, glykémie v mmol/l, délky epizod v minutách. Prahy (3,9, 3,0, 10,0, 13,9 a 7,8 mmol/l, 15, 90 a 120 min) stránka uvádí jen tak, jak je test předpokládá, a nehodnotí je. Databázi nepoužívá, fixture `setup_schema` přepisuje na prázdnou. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné další fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

<a id="symbol-cf1aeaa5839972a0"></a>
#### 1. Tři čtení Dexcom pod hranicí dají epizodu 15 min

**ID:** `SYMBOL-cf1aeaa5839972a0` · **Funkce:** `35–46` · **Původní název:** `test_epizoda_dexcom_tri_cteni_je_15_min_2026_09_30`

**Příprava:** Šest čtení 6,0 od −30 min, pak 3,7 / 3,6 / 3,7 v 0, 5 a 10 min a pět čtení 4,2 až 5,8 od 15 min (krok 5 min).

**Požadovaný assert contract:** [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) vrátí 1 epizodu s `trvani_min == 15.0`, úrovní 1 a `konec_pozorovan is True`; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) vrátí 1 událost s `duration_min == 15`.

**Meze:** Docstring popisuje dřívější chování (0 epizod) jako historii; test ho nespouští. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-e9845dfff87ccd7c"></a>
#### 2. Šumové 3,9 neukončí epizodu

**ID:** `SYMBOL-e9845dfff87ccd7c` · **Funkce:** `49–60` · **Původní název:** `test_sumove_3_9_neukonci_epizodu_2026_09_30`

**Příprava:** Čtení po 1 min: 20× 6,0 od −20 min, 40× 3,6 od 0 min s hodnotou 3,9 na indexech 20 a 30, pak 20× 5,0 od 40 min.

**Požadovaný assert contract:** [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) vrátí 1 epizodu 40,0 min; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) vrátí 1 událost.

**Meze:** Délku z reportové funkce nekontroluje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-86fbc264727bfa85"></a>
#### 3. Úroveň 2 až po 15 min pod 3,0

**ID:** `SYMBOL-86fbc264727bfa85` · **Funkce:** `63–79` · **Původní název:** `test_uroven2_jen_po_15_min_pod_3_0_2026_09_30`

**Příprava:** Řada `jedno`: 3,8 / 3,4 / 2,9 / 3,5 / 3,6 / 3,8 od 0 min. Řada `dvacet`: 3,5 / 2,9 / 2,8 / 2,7 / 2,8 / 3,5 od 0 min. Obě s předběhem 6,0 a doběhem 5,0.

**Požadovaný assert contract:** U `jedno` vrátí [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) 1 epizodu úrovně 1 s nejnižší hodnotou 2,9, [`epizody_hypo_uroven2`](../backend/cgm-epizody.md#symbol-055ced898c0de70b) prázdný seznam a [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) úroveň 1. U `dvacet` je 1 epizoda úrovně 2 a [`epizody_hypo_uroven2`](../backend/cgm-epizody.md#symbol-055ced898c0de70b) vrátí 1 epizodu 20,0 min.

**Meze:** Délku 20 min pod 3,0 dávají čtyři čtení po 5 min; jinou délku netestuje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-29704b2094c82622"></a>
#### 4. Výpadek dat: konec epizody nepozorován

**ID:** `SYMBOL-29704b2094c82622` · **Funkce:** `82–96` · **Původní název:** `test_vypadek_dat_konec_nepozorovan_2026_09_30`

**Příprava:** Předběh 6,0, pět čtení 3,6 v 0–20 min, pak 40 min bez dat a pět čtení 5,0 od 60 min.

**Požadovaný assert contract:** [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) vrátí 1 epizodu s `konec_pozorovan is False` a `trvani_min == 25.0`; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) má `konec_pozorovan is False`.

**Meze:** Komentář R5 (OPR-2, 3. 10. 2026) popisuje změnu očekávání z 30,0 na 25,0 min jako změnu existujícího testu k potvrzení; výpočet 4 × 5 + (2,5 + 2,5) v komentáři odpovídá aserci. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-78d7d9d4c50eb148"></a>
#### 5. Výpadek nespojí dvě epizody

**ID:** `SYMBOL-78d7d9d4c50eb148` · **Funkce:** `99–106` · **Původní název:** `test_vypadek_nespojuje_dve_epizody_2026_10_02`

**Příprava:** Předběh 6,0; čtyři čtení 3,6 v 0–15 min; čtyři čtení 3,6 v 45–60 min; pět čtení 5,5 od 65 min.

**Požadovaný assert contract:** [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) vrátí 2 epizody; první má `konec_pozorovan is False`, druhá `True`.

**Meze:** Délky epizod nekontroluje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-24388ffd75a7ee01"></a>
#### 6. Jedno čtení Libre historie po 15 min zastupuje 15 min

**ID:** `SYMBOL-24388ffd75a7ee01` · **Funkce:** `109–115` · **Původní název:** `test_libre_historie_15_min_jedno_cteni_je_15_min_2026_09_30`

**Příprava:** Čtení po 15 min: 6,0 / 5,5 / 4,8 od −45 min, 3,5 v 0 min, 4,5 / 5,0 / 5,5 od 15 min.

**Požadovaný assert contract:** [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) vrátí 1 epizodu 15,0 min s pozorovaným koncem.

**Meze:** Reportovou funkci zde nevolá. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-f94d26960183fab5"></a>
#### 7. Hyper úrovně 1 a 2 a doplněk nad cílem

**ID:** `SYMBOL-f94d26960183fab5` · **Funkce:** `118–130` · **Původní název:** `test_hyper_uroven1_a_2_podle_10_0_a_13_9_2026_09_30`

**Příprava:** Řada po 5 min: 6× 7,0; 6× 10,5 od 0 min; 6× 7,0; 5× 14,5 od 60 min; 6× 7,0; 8× 8,5 od 115 min; 4× 7,0.

**Požadovaný assert contract:** [`epizody_hyper`](../backend/cgm-epizody.md#symbol-0a3a602c842465e5) vrátí úrovně `[1, 2]` a žádná epizoda není prodloužená; s `hranice=7.8` vrátí 3 epizody.

**Meze:** Docstring nazývá 8,5 mmol/l po 40 min „mezinárodně ne epizodou“; to je výklad autora testu. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-8fe5407668059346"></a>
#### 8. Prodloužená hyper a hypo epizoda

**ID:** `SYMBOL-8fe5407668059346` · **Funkce:** `133–140` · **Původní název:** `test_prodlouzene_hyper_90_ze_120_a_hypo_nad_120_2026_10_02`

**Příprava:** 19× 15,0 mmol/l od 0 min (komentář 95 min); 16× 15,0 (80 min); hypo 26× 3,5 (130 min); vše s předběhem a doběhem.

**Požadovaný assert contract:** [`epizody_hyper`](../backend/cgm-epizody.md#symbol-0a3a602c842465e5) dá u 19 čtení 1 epizodu s `prodlouzena is True`, u 16 čtení první epizodu s `False`; [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) dá u 26 čtení první epizodu s `prodlouzena is True`.

**Meze:** Hranice 90 a 120 min jsou v názvu testu; test je přesně netrefuje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-e5afd3926a3cd94d"></a>
#### 9. Report a funkce epizod počítají tytéž epizody

**ID:** `SYMBOL-e5afd3926a3cd94d` · **Funkce:** `143–155` · **Původní název:** `test_report_a_kvalita_alarmu_pocitaji_stejne_epizody_2026_09_30`

**Příprava:** Řada se dvěma hypo epizodami: 3,7 / 3,6 / 3,7 v 0–10 min a 3,5 / 2,9 / 2,8 / 2,7 / 2,8 / 3,5 v 60–85 min, mezi nimi 5,0.

**Požadovaný assert contract:** [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) i [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) vrátí po 2 záznamech; v každé dvojici je `start` reportu rovný ISO zápisu `zacatek`, `duration_min == round(trvani_min)` a `level == uroven`.

**Meze:** Docstring uvádí, že měsíční kvalita alarmů (B16.5) v serveru zatím není; název testu tedy žádný kód kvality alarmů neověřuje, jen shodu reportu s funkcí epizod. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md), [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-17fcc4687b40c487"></a>
#### 10. Neseřazená čtení a prázdný vstup

**ID:** `SYMBOL-17fcc4687b40c487` · **Funkce:** `158–162` · **Původní název:** `test_neserazena_cteni_a_prazdny_vstup_2026_10_02`

**Příprava:** Řada s jednou krátkou hypo epizodou v obráceném pořadí; prázdné seznamy.

**Požadovaný assert contract:** [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) nad obrácenou řadou vrátí 1 epizodu; [`epizody_hypo`](../backend/cgm-epizody.md#symbol-200cae3c37c80276) i [`epizody_hyper`](../backend/cgm-epizody.md#symbol-0a3a602c842465e5) nad `[]` vrátí `[]`.

**Meze:** Vlastnosti epizody z obrácené řady nekontroluje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-6ae5da32f16c4630"></a>
#### 11. Hypo za týden měření dělí změřeným časem

**ID:** `SYMBOL-6ae5da32f16c4630` · **Funkce:** `169–182` · **Původní název:** `test_hypo_za_tyden_mereni_deli_zmerenym_casem_2026_10_02`

**Příprava:** Přímá volání s argumenty, které docstring vykládá jako 2 hypa, 0 nebo 1 úrovně 2, 14 dní a pokrytí senzorem v %.

**Požadovaný assert contract:** [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)`(2, 0, 14, 50.0)` vrací `rate_per_week == 2.0`, `orientacni is True` a nemá klíče `rate_target` ani `l2_rate_target`. `(2, 1, 14, 100.0)` vrací 1,0 a `l2_rate_per_week == 0.5` s `orientacni is False`. `(0, 0, 14, 0.0)` vrací `rate_per_week is None`.

**Meze:** Mez mezi orientační a neorientační hodnotou test neuvádí. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-ea89545bff0bcff4"></a>
#### 12. Report uvádí frekvenci hypo bez cíle ADA

**ID:** `SYMBOL-ea89545bff0bcff4` · **Funkce:** `215–223` · **Původní název:** `test_report_frekvence_bez_cile_ada_2026_10_02`

**Příprava:** HTML reportu z `_report_s_hypy` pro jazyk `cs` a `en`.

**Požadovaný assert contract:** Česká verze obsahuje `2,0 za týden měření (pokrytí senzorem 50 %) &#8212; orientační` a neobsahuje `cíl ADA 2026`, `&lt;1/tyden`, `&lt;0,1/tyden` ani `Frekvence hypoglykemií:</strong>`. Anglická verze obsahuje `per week of sensor wear (sensor coverage 50 %) &#8212; indicative` a neobsahuje `za týden měření` ani `pokrytí senzorem`.

**Meze:** Kontrolují se jen výskyty řetězců v HTML; renderer [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) se zde nečetl. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-cgm-epizody-b20-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_cgm_epizody_b20_2026_10_02.py` · **Umístění:** `1–223` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (B20.1, M-106, 2. 10. 2026): jedna funkce epizod podle Battelino 2023, tab. 4, nad modelovými situacemi z runbooku; věta „dnes spadne, po opravě projde“ popisuje stav při vzniku testu, ne zde provedený běh. Importuje `detect_hypo_events` z `routers.export_report` a modul `cgm_epizody`; uvnitř funkcí ještě `hypo_frekvence_za_tyden_mereni`, router `export_report` a `routers.report_html`. Konstanta `T0` = 30. 9. 2026 10:00 UTC. Nemá `pytestmark` ani asynchronní testy; přepisuje fixture `setup_schema`.

<a id="symbol-35c57b3469c3ee4a"></a>
#### `setup_schema`

**ID:** `SYMBOL-35c57b3469c3ee4a` · **Umístění:** `19–21` · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 18), která jen vrátí řízení; přepisuje stejnojmennou fixture z nečteného `conftest.py`. Žádný případ ji nevolá.

<a id="symbol-d630825168c84dd3"></a>
#### `_r`

**ID:** `SYMBOL-d630825168c84dd3` · **Umístění:** `27–28` · **Role:** pomocná definice

Vstupy: minuta od `T0` a hodnota (mmol/l). Vrátí `SimpleNamespace` s časem a hodnotou. Bez účinků. Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 6); dále helpery [`_rada`](#symbol-677a7208e8e9c784).

<a id="symbol-677a7208e8e9c784"></a>
#### `_rada`

**ID:** `SYMBOL-677a7208e8e9c784` · **Umístění:** `31–32` · **Role:** pomocná definice

Vstupy: počáteční minuta, seznam hodnot (mmol/l) a krok (výchozí 5 min). Vrátí body z `_r` po kroku. Bez účinků. Podle výskytu jména ve zdroji ho používá 10 z 12 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10); dále helpery [`_report_s_hypy`](#symbol-6e31a152fc481843).

<a id="symbol-6e31a152fc481843"></a>
#### `_report_s_hypy`

**ID:** `SYMBOL-6e31a152fc481843` · **Umístění:** `185–212` · **Role:** pomocná definice

Vstup: jazyk. Uvnitř importuje router `export_report` a `routers.report_html`. Nad řadou se dvěma hypo epizodami (jako případ 9) zavolá [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) a [`_add_recovery_times`](../backend/report-epizody-zotaveni-frekvence.md#symbol-d3d589d35f83e7f3) (doplní časy zotavení do událostí). Sestaví `ReportDataResponse` za 14 dní s CGM souhrnem (TIR 75 %, TBR1 3 %, TAR1 22 %, 2 016 čtení, průměr 8,0 mmol/l, SD 2,5, CV 31 %, aktivní senzor 50 %, GMI 6,8 % a 51 mmol/mol, TITR 48 %), cílem 3,9–10,0 mmol/l, 2 událostmi, 1 úrovně 2 a statistikou [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)`(2, 1, 14, 50.0)`. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Čísla souhrnu jsou vstup testu, ne výsledek výpočtu. Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 12).

## Modul 8: `test_cgm_ingest_guard.py`

**Zdroj:** `backend/tests/test_cgm_ingest_guard.py`

Serverový modul testuje guard kvality CGM při ingestu: podezřelé měření se označí příznakem a nikdy se nezahodí, nízká hodnota projde bez příznaku, nový zdroj se přidá registrací adaptéru a Libre stav senzoru se po přesunu do sdílené vrstvy nezměnil. Měření jsou instance dataclass `R` kolem pevného `NOW` = 5. 8. 2026 12:00 UTC, glykémie v mmol/l, `raw_value` celé číslo bez jednotky uvedené v testu. Modul fixture `setup_schema` nepřepisuje; docstring doporučuje běh s `--noconftest`. Bez tohoto přepínače by pytest načetl `backend/tests/conftest.py`, který se zde nečetl (odložený kolizní modul N2/N4).

### Dohledatelné test cases

<a id="symbol-1b3c5469946ee29a"></a>
#### 1. Libre bez senzoru označí měření až od prvního zjištění a nic nezahodí

**ID:** `SYMBOL-1b3c5469946ee29a` · **Funkce:** `42–65` · **Původní název:** `test_libre_bez_senzoru_oznaci_od_prvniho_neni_ale_nic_nezahodi`

**Příprava:** Guard `libre_linkup`, šest měření 8,0 mmol/l po 15 min od `NOW` − 4 h (`raw_value` 144). [`libre_sensor_state`](../backend/cgm-zdroje.md#symbol-16a93f79c0a432ae)`({}, NOW)` bez objektu senzoru; pak týž stav s `absent_since` = čas 3. měření (`dataclasses.replace`).

**Požadovaný assert contract:** Stav má `present is False`. Bez `absent_since` vrátí [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) 6 příznaků a `flagged == 0`. S `absent_since` vrátí 6 příznaků `[None, None]` + 4× `FLAG_SENSOR_INACTIVE` a `flagged == 4`.

**Meze:** Docstring popisuje vědomou úpravu testu (V4-20, rozhodnutí majitele O112 → B z 26. 9. 2026): „senzor není“ se značí jen od prvního zjištění. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-b3735c27ec503501"></a>
#### 2. Libre po expiraci označí měření jako expirovaná

**ID:** `SYMBOL-b3735c27ec503501` · **Funkce:** `68–77` · **Původní název:** `test_libre_po_expiraci_oznaci_sensor_expired`

**Příprava:** Senzor s aktivací 20 dní před `NOW`; šest měření 8,0 mmol/l po 15 min.

**Požadovaný assert contract:** [`libre_sensor_state`](../backend/cgm-zdroje.md#symbol-16a93f79c0a432ae) vrací `present is True` a `expired is True`; [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) dá všem měřením `FLAG_SENSOR_EXPIRED`.

**Meze:** Komentář uvádí životnost 15 dní; test ji jako hodnotu nečte. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-1aa4391b8049a85c"></a>
#### 3. Měření v zahřívání se označí, po něm ne

**ID:** `SYMBOL-1aa4391b8049a85c` · **Funkce:** `80–91` · **Původní název:** `test_warmup_se_oznaci_platny_senzor_ne`

**Příprava:** Aktivace 30 min před `NOW` (komentář: zahřívání 60 min); měření 9,0 mmol/l 10 min a 90 min po aktivaci.

**Požadovaný assert contract:** [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) dá prvnímu `FLAG_WARMUP` a druhému `None`.

**Meze:** Druhé měření leží 60 min po `NOW`; test to nekomentuje. Délku zahřívání test nečte. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-4ba1c82e5c815584"></a>
#### 4. Zamrzlá řada se označí, krátká plochá glykémie ne

**ID:** `SYMBOL-4ba1c82e5c815584` · **Funkce:** `94–103` · **Původní název:** `test_zamrzla_rada_se_oznaci_kratka_plocha_glykemie_ne`

**Příprava:** Guard `dexcom_share` (komentář: kadence 5 min, práh 90 min / 8 bodů); 24 měření 7,2 mmol/l po 5 min, pak 7 měření.

**Požadovaný assert contract:** [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) dá u 24 měření všem `FLAG_FROZEN`, u 7 měření žádný příznak.

**Meze:** Práh z komentáře test nečte; mezi 7 a 24 body netestuje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-6b5f8ca523158749"></a>
#### 5. Nevypočitatelný trend Dexcom je slabý signál

**ID:** `SYMBOL-6b5f8ca523158749` · **Funkce:** `106–117` · **Původní název:** `test_dexcom_trend_notcomputable_se_oznaci_jako_slaby_signal`

**Příprava:** Dvě měření 8,1 a 9,4 mmol/l s doplňky trendu `NotComputable` a `Flat`.

**Požadovaný assert contract:** [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) vrací `[FLAG_TREND_UNRELIABLE, None]` a `FLAG_TREND_UNRELIABLE` není v `STATS_EXCLUDED_FLAGS`.

**Meze:** Jiné hodnoty trendu netestuje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-05401a2c72d9e848"></a>
#### 6. Dexcom Share bez stavu senzoru a bez signálu nic neoznačí

**ID:** `SYMBOL-05401a2c72d9e848` · **Funkce:** `120–130` · **Původní název:** `test_dexcom_share_o_senzoru_nic_nevi_a_bez_signalu_nic_neoznaci`

**Příprava:** Guard `dexcom_share`; 10 měření 6,0 až 8,7 mmol/l po 5 min končících 5 min před `NOW`.

**Požadovaný assert contract:** Guard má `provider_reports_sensor_state is False` a [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) nedá žádný příznak.

**Meze:** Bez stavu senzoru a bez doplňků. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-2133a206317faf02"></a>
#### 7. Nízká hodnota se neoznačí ani při nepřítomném senzoru

**ID:** `SYMBOL-2133a206317faf02` · **Funkce:** `136–145` · **Původní název:** `test_hypo_hodnota_se_neoznaci_ani_pri_neaktivnim_senzoru`

**Příprava:** Parametrizace 4 instancí: 3,9; 3,2; 2,1 a 4,0 mmol/l (dekorátor na ř. 135). Guard `libre_linkup`, stav [`libre_sensor_state`](../backend/cgm-zdroje.md#symbol-16a93f79c0a432ae)`({}, NOW)`, jedno měření 1 min před `NOW` s `raw_value` = `int(hypo * 18)`, tedy celá část součinu hodnoty a 18.

**Požadovaný assert contract:** [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) vrací `[None]` a `flagged == 0`.

**Meze:** Případ 1 ukazuje, že stejný stav bez `absent_since` neoznačil ani měření 8,0 mmol/l starší než `NOW`; tento případ proto sám nedokládá, že označení brání právě nízká hodnota. Hodnoty parametrů stránka nehodnotí. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md), [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-fa6a4bc0e95801d2"></a>
#### 8. Nízká hodnota přebije i zamrzlou řadu

**ID:** `SYMBOL-fa6a4bc0e95801d2` · **Funkce:** `148–152` · **Původní název:** `test_hypo_prebije_i_zamrzlou_radu`

**Příprava:** Guard `dexcom_share`, 24 měření 3,4 mmol/l po 5 min (`raw_value` 61).

**Požadovaný assert contract:** [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) nedá žádný příznak.

**Meze:** Stejná délka řady jako u případu 4 s hodnotou 7,2 mmol/l, kde všechna měření dostala `FLAG_FROZEN`; liší se jen hodnota a jí odpovídající `raw_value` (61 místo 130). Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md), [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-b553771acaab1c1b"></a>
#### 9. Guard nikdy nezahazuje data

**ID:** `SYMBOL-b553771acaab1c1b` · **Funkce:** `155–162` · **Původní název:** `test_guard_nikdy_nezahazuje_data`

**Příprava:** Stav bez senzoru; řady 0, 1, 5 a 50 měření 12,0 mmol/l po 15 min.

**Požadovaný assert contract:** `POLICY_DROP_SUSPECT is False` a [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) vrací vždy tolik příznaků, kolik bylo měření.

**Meze:** Kontroluje délku výstupu, ne hodnoty příznaků. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-9b0489e5bfc0ff49"></a>
#### 10. Nový zdroj stačí zaregistrovat

**ID:** `SYMBOL-9b0489e5bfc0ff49` · **Funkce:** `167–196` · **Původní název:** `test_pridani_noveho_zdroje_nevyzaduje_zasah_do_jadra`

**Příprava:** [`CgmSourceGuard`](../backend/cgm-zdroje.md#symbol-9ae34715d01bce9c) `test_nightscout` se zdrojem `nightscout_test`, hlášením stavu senzoru, zahříváním 120 min a zamrznutím 60 min / 5 bodů; [`register_guard`](../backend/cgm-zdroje.md#symbol-c17ee866b7b1e1b0)`(…, replace=True)`. [`SensorState`](../backend/cgm-zdroje.md#symbol-eb58ae9a6f0447f8) známý a přítomný s aktivací 30 min před `NOW`. V `finally` se záznam odebere z `guard._REGISTRY` (účinek na globální registr během testu).

**Požadovaný assert contract:** [`get_guard_for_source`](../backend/cgm-zdroje.md#symbol-0296708b697874c3)`("nightscout_test")` je tentýž objekt; měření 11,0 mmol/l dostane `[FLAG_WARMUP]`, měření 3,1 mmol/l `[None]`.

**Meze:** Že se `evaluate` opravdu neměnila, test dokládá jen tím, že funguje s novou konfigurací. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-d3ded3085825d218"></a>
#### 11. Registr pokrývá oba dnešní zdroje

**ID:** `SYMBOL-d3ded3085825d218` · **Funkce:** `199–204` · **Původní název:** `test_registr_pokryva_oba_dnesni_zdroje`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** ID z [`known_guards`](../backend/cgm-zdroje.md#symbol-81fa93b071296e73) obsahují `libre_linkup` a `dexcom_share`; [`get_guard_for_source`](../backend/cgm-zdroje.md#symbol-0296708b697874c3) vrací pro `libre_api` guard `libre_linkup`, pro `dexcom_share` guard `dexcom_share` a pro `manual` `None`.

**Meze:** Další zdroje nekontroluje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-ad1ce67370aceb8e"></a>
#### 12. Neznámý stav senzoru nic neoznačí

**ID:** `SYMBOL-ad1ce67370aceb8e` · **Funkce:** `207–212` · **Původní název:** `test_neznamy_stav_senzoru_nic_neoznaci`

**Příprava:** Guard `libre_linkup`, `SensorState.unknown()`, 4 měření 8,0 mmol/l po 15 min.

**Požadovaný assert contract:** [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) nedá žádný příznak.

**Meze:** Jen Libre guard. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-96266db9479e5c19"></a>
#### 13. Senzor Libre bez času aktivace se považuje za platný

**ID:** `SYMBOL-96266db9479e5c19` · **Funkce:** `217–226` · **Původní název:** `test_libre_senzor_bez_pole_a_je_povazovan_za_platny`

**Příprava:** Objekt senzoru jen se sériovým číslem `XYZ`, bez pole `a`; 4 měření 8,0 mmol/l.

**Požadovaný assert contract:** [`libre_sensor_state`](../backend/cgm-zdroje.md#symbol-16a93f79c0a432ae) vrací `present is True`, `expired is None` a `serial == "XYZ"`; [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) nedá žádný příznak.

**Meze:** Zahřívání bez času aktivace netestuje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-1d4797fdcbce45ee"></a>
#### 14. Obálka pollera Libre vrací stejnou sémantiku jako dřív

**ID:** `SYMBOL-1d4797fdcbce45ee` · **Funkce:** `229–239` · **Původní název:** `test_libre_poller_wrapper_vraci_stejnou_semantiku_jako_driv`

**Příprava:** Import `LibreLinkUpPoller` uvnitř testu; senzory s aktivací 3 dny a 30 dní před `NOW` a prázdný objekt.

**Požadovaný assert contract:** [`LibreLinkUpPoller._sensor_active`](../backend/libre-server.md#symbol-14504b5806815d3d) vrací v první položce `True`, `False` a `False`; u aktivního senzoru má druhá položka `serial == "A"`.

**Meze:** Docstring uvádí uživatele obálky (`scripts/seed_libre_connection.py`); ten se zde nečetl. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-95750da439506d04"></a>
#### 15. Výluka ze statistik pustí NULL i slabý příznak

**ID:** `SYMBOL-95750da439506d04` · **Funkce:** `242–254` · **Původní název:** `test_stats_exclusion_clause_pousti_null_i_slaby_priznak`

**Příprava:** [`stats_exclusion_clause`](../backend/cgm-zdroje.md#symbol-eff74ded64d987f0) nad `GlucoseReading.quality_flag`, zkompilované s `literal_binds`.

**Požadovaný assert contract:** Text SQL obsahuje `IS NULL` a každý příznak z `STATS_EXCLUDED_FLAGS`, ale ne `FLAG_TREND_UNRELIABLE`.

**Meze:** Kontroluje výskyt podřetězců v textu SQL, ne vybrané řádky. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-cgm-ingest-guard"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_cgm_ingest_guard.py` · **Umístění:** `1–254` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čisté jednotkové testy bez databáze, sítě a `conftest`, spustitelné s `--noconftest`; hlídají označení podezřelé hodnoty bez zahození (A), průchod nízké hodnoty bez příznaku (B), přidání zdroje bez zásahu do jádra (C) a nezměněnou sémantiku Libre (D). Importuje `services.cgm_ingest_guard` jako `guard`; uvnitř funkcí ještě `dataclasses.replace`, `LibreLinkUpPoller` a `GlucoseReading`. Konstanta `NOW` = 5. 8. 2026 12:00 UTC. Nemá `pytestmark` ani asynchronní testy a fixture `setup_schema` nepřepisuje.

<a id="symbol-27114b4185d722e3"></a>
#### `R`

**ID:** `SYMBOL-27114b4185d722e3` · **Umístění:** `24–29` · **Role:** pomocná definice

Dataclass (dekorátor na ř. 23) minimálního měření: `value` (mmol/l), `timestamp` a volitelné `raw_value`. Docstring: guard čte jen tato tři pole. Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 3, 5, 6, 7, 10); dále helpery [`_series`](#symbol-e8d8efc84649d7b7).

<a id="symbol-e8d8efc84649d7b7"></a>
#### `_series`

**ID:** `SYMBOL-e8d8efc84649d7b7` · **Umístění:** `32–37` · **Role:** pomocná definice

Vstupy: počet, hodnota (mmol/l), krok (výchozí 5 min), `raw` a začátek (výchozí `NOW` − 4 h). Vrátí seznam `R` po kroku. Bez účinků. Podle výskytu jména ve zdroji ho používá 7 z 15 případů modulu (č. 1, 2, 4, 8, 9, 12, 13).

## Dohledatelnost vnořených funkcí

Vnořené funkce nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-32d764bae827222f"></a>`SYMBOL-32d764bae827222f` · 109–110 | `_watcher.sender`, odesílač `sender` hlídače | [helper `_watcher`](#symbol-94e7233f44162f59) | Asynchronní funkce: adresu ignoruje a payload připíše do seznamu `sent`. Nahrazuje odeslání webhooku; nic nejde po síti. |
| <a id="symbol-941b9c638a159d05"></a>`SYMBOL-941b9c638a159d05` · 126–127 | `_no_profile_tz._tz`, náhrada `resolve_user_timezone` | [helper `_no_profile_tz`](#symbol-6249055406764ab0) | Asynchronní funkce: argumenty ignoruje a vrátí `er.REPORT_TZ` (podle docstringu fixture výchozí zóna reportu Praha). |
| <a id="symbol-cb8e0efbd5c278f5"></a>`SYMBOL-cb8e0efbd5c278f5` · 199–200 | `test_single_source_behaviour_is_unchanged._noop`, náhrada `_apply_cgm_sources` | [případ 3.2 `test_single_source_behaviour_is_unchanged`](#symbol-d9391a135e342a4a) | Asynchronní funkce: libovolné argumenty ignoruje a vrátí `(None, None)`. Vypne tak arbitráž pro druhý běh případu. |
| <a id="symbol-cafe2eeca5cfa6a8"></a>`SYMBOL-cafe2eeca5cfa6a8` · 334–339 | `test_v2_source_aware_gap_leaves_dexcom_unchanged.labels`, počet štítků pro konfiguraci | [případ 6.11 `test_v2_source_aware_gap_leaves_dexcom_unchanged`](#symbol-f1eb1adee5641962) | Vstup: konfigurace nebo `None`. Vytvoří kontrakt nad řadou Dexcom (s konfigurací jen při pravdivé hodnotě) a vrátí počet časů rozhodnutí, pro které vznikl štítek s měřením. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy jako „kvalita alarmů“ nebo „nikdy nezahazuje“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele a dřívějším stavu kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. U modulu `test_alarmova_cesta_neni_za_zamkem_2026_09_14.py` se zmrazené rozsahy registru o řádek liší; jsou uvedené jen jako historie, identita stojí na souboru, jménu a druhu. Přiřazení všech 149 existujících identit k případům, pomocným definicím, registraci a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, fixture `conftest.py` (serverový ani dohledový) ani zařízení. Produkční moduly dohledu, routery, služby `cgm_epizody`, `cgm_data_contract`, `cgm_backtest` a `cgm_ingest_guard` i hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
