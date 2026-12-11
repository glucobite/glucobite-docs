# Reference korekcí, jídelních souhrnů a časových CGM bloků

[Reference](../README.md) · [Korekce a jídla](../../technika/report-korekce-a-jidla.md) · [Časové bloky](../../technika/report-cgm-casove-bloky.md)

Devět definic odlišuje ruční výjimku v hodnocení korekcí, senzorové epizody, coverage srovnání jídel, známé peakové jmenovatele a časově vážené místní bloky. Počet výskytů není čas CGM.

## Modul `backend/routers/export_report.py`

<a id="symbol-6fed01021b87f79d"></a>
### `glukometr_pro_korekce_clause`

**ID:** `SYMBOL-6fed01021b87f79d` · **Umístění:** `backend/routers/export_report.py:7284`

```python
glukometr_pro_korekce_clause()
```

Vrátí SQL podmínku jediné výslovné reportové výjimky pro ruční glukometr v hodnocení korekcí, odděleně od senzorové řady epizod.

**Vstupy, výsledek, účinky a meze:** Bez argumentů; čte modelové sloupce a konstantu GLUKOMETR_ZDROJ=manual. Výsledek and_(source==manual,is_deletedFalse), bez vlastního quality_flag či is_calibration filtru. Podmínku sestavuje, neprovádí query a negarantuje klinickou validitu měření. Hlavní builder ji OR spojí s původním CGM_SENSOR_ONLY v kontextu korekcí a podle source rozdělí řady. Bez IO, mutace, retry/souběhu; chybějící modelové sloupce propagují chybu. Vazba CALC-REPORT-CORRECTION-EVALUATION, skutečné PG sestavení a paměťové korekční případy v 72 společných kontrolách, nikoli DB filtrování.

**Souvislosti:** [Tři jídelní/korekční karty a nálezy](../../technika/report-korekce-a-jidla.md), [časové bloky](../../technika/report-cgm-casove-bloky.md), [původní AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).

<a id="symbol-15112efb1f0edab3"></a>
### `vyhodnot_korekce_b241`

**ID:** `SYMBOL-15112efb1f0edab3` · **Umístění:** `backend/routers/export_report.py:7300`

```python
vyhodnot_korekce_b241(korekce_ts: list, meal_times: list, senzor_rows: list, glukometr_rows: list) -> dict
```

Zhodnotí vybrané korekční timestampy podle posledního měření v následném okně a případné společné senzorové hypo epizody; potravinově ovlivněné korekce oddělí (CALC-REPORT-CORRECTION-EVALUATION).

**Vstupy, výsledek, účinky a meze:** Čisté vstupy: korekce_ts/meal_times datetime, senzor_rows a glukometr_rows s timestamp/value v mmol/L. Původní hypo jádro běží jen nad senzorem. Kombinované známé hodnoty řadí stabilně, senzor vložený před glukometrem; shodný poslední timestamp proto upřednostní glukometr. Jídlo v [dávka,dávka+3h] včetně korekci vyřadí. Konec je poslední bod v [+30min,+3h] včetně; žádný bod znamená bez vyhodnocení, ne úspěch/neúspěch. Hodnotitelná korekce má do_hypa, pokud pozorované nízké timestampy původní senzorové epizody zasáhnou okno; jinak úspěch při konci 3.9..10 včetně. Hypo definice je časově vážená, nelze ji nahradit univerzálním počtem bodů; jedno patnáctiminutové historické čtení může splnit původní váhu. Ruční nízký bod sám epizodu nevytvoří. Vrací čtyři celočíselné počty, nikoli procento; uspesne+do_hypa nemusí vyčerpat vyhodnocene. Tentýž bod/epizoda může hodnotit překryté korekce, nezávislost netestuje. Vstupy nemění, bez IO/log/cache/retry; neplatné časy/hodnoty propagují chyby. Main teprve počítá rate, bez jmenovatele má kompatibilní raw 0. Nových 72případy společně provedly původní těla/core a úzké navazující HTML, nikoli klinickou účinnost korekce.

**Souvislosti:** [Tři jídelní/korekční karty a nálezy](../../technika/report-korekce-a-jidla.md), [časové bloky](../../technika/report-cgm-casove-bloky.md), [původní AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).

<a id="symbol-18d05ae198a55b82"></a>
### `vyhodnot_korekce_b241.lambda#1`

**ID:** `SYMBOL-18d05ae198a55b82` · **Umístění:** `backend/routers/export_report.py:7321`

```python
lambda x
```

Vybere timestamp jako klíč pro stabilní řazení společné senzorové a ruční řady korekčního hodnocení.

**Vstupy, výsledek, účinky a meze:** Vstup dvojice (timestamp,value), návrat x[0]. Sorted tvoří nový seznam, původní řádky nemění. Při shodě času zachová pořadí vstupů a ruční řada vložená po senzoru se proto stane posledním koncem. Bez IO/validace/stavu/retry, chybný tvar/naive-aware může způsobit IndexError/TypeError. Ověřeno v původním outeru v 72 společných případech; žádný samostatný fyziologický výpočet.

**Souvislosti:** [Tři jídelní/korekční karty a nálezy](../../technika/report-korekce-a-jidla.md), [časové bloky](../../technika/report-cgm-casove-bloky.md), [původní AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).

<a id="symbol-7e65d2b231252bd1"></a>
### `_meal_coverage_ok`

**ID:** `SYMBOL-7e65d2b231252bd1` · **Umístění:** `backend/routers/export_report.py:7342`

```python
_meal_coverage_ok() -> tuple
```

Sestaví sdílenou SQL bránu dostatečného známého pokrytí CGM pro srovnání jídel.

**Vstupy, výsledek, účinky a meze:** Bez argumentů, návrat dvojice podmínek MealResponse.cgm_coverage_pct NOTNULL a >=MEAL_RANKING_MIN_COVERAGE_PCT. Konstanta 70.0 se přebírá z původního meal_auc_service.MIN_POKRYTI_SROVNANI_PCT, nevytváří se nová kopie pravidla. Jednotka procenta, ne podíl 0..1. Samotný helper neměří pokrytí a neprovádí query, IO ani mutaci, může propagovat chybějící SQL sloupce. Používá agregace CALC-REPORT-MEAL-RANKING, nikoli automaticky celý PPG souhrn. Query kontrakt skutečně PG kompilovaný v 72 společných kontrolách, ne skutečné DB filtrování.

**Souvislosti:** [Tři jídelní/korekční karty a nálezy](../../technika/report-korekce-a-jidla.md), [časové bloky](../../technika/report-cgm-casove-bloky.md), [původní AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).

<a id="symbol-2461aa0891425e90"></a>
### `_pocet_jidel_pod_pokrytim`

**ID:** `SYMBOL-2461aa0891425e90` · **Umístění:** `backend/routers/export_report.py:7348`

```python
_pocet_jidel_pod_pokrytim(db, user_id: int, od, do) -> int
```

Spočítá jinak způsobilé odezvy jídel, které v daném období nevstoupí do srovnání kvůli malému či neznámému pokrytí, aby report mohl vynechání přiznat.

**Vstupy, výsledek, účinky a meze:** Async db/user_id/od/do, querycount MealResponse.id přes join MealEvent: čisté, AUC non-None, pokrytí NULL nebo<70, účet, nesmazané jídlo a jeho čas [od,do). Nezahrnuje všechna nečistá jídla či chybějící odezvy bez AUC. Vrací int(scalar or 0), None odpověď kompatibilně 0. Jde o čtecí query bez DB zápisu či vlastní retry/catch/snapshotu; chyby DB/typu se propagují. Main předává stejné 90d období jako agregaci a uloží sourozenecký excluded count. Vazba CALC-REPORT-MEAL-RANKING, PGcompile a RAMscalar v 72 případech, ne živý count DB.

**Souvislosti:** [Tři jídelní/korekční karty a nálezy](../../technika/report-korekce-a-jidla.md), [časové bloky](../../technika/report-cgm-casove-bloky.md), [původní AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).

<a id="symbol-a7921d678727ce7d"></a>
### `_calc_meal_aggregates`

**ID:** `SYMBOL-a7921d678727ce7d` · **Umístění:** `backend/routers/export_report.py:7367`

```python
_calc_meal_aggregates(user_id: int, db, reference_dt, tir_high: float=10.0) -> list
```

Vytvoří srovnávací souhrny jídel s dostatečným pokrytím a vrátí až deset skupin s nejvyšší průměrnou AUC, s počty známých vrcholů a vlastními trendovými pravidly (CALC-REPORT-MEAL-RANKING).

**Vstupy, výsledek, účinky a meze:** Async user/session/reference_dt a horní osobní mez v mmol/L. Jedna query vybere čisté známé AUC s dostatečným známým pokrytím, nesmazané jídlo účtu v [reference−90dnů,reference), podle času jídla, ne calculated_at. V paměti seskupí přesně podle (meal_id,name_snapshot), nikoli jen ID; legacy bez ID podle (None,name), prázdný název Neuvedeno. Skupina má alespoň dva výskyty; AUC mean/median na jednu desetinu v mmol/L·min, mean peak jen ze známých na jednu, last_seen přímo strftime bez nového lokálního převodu. Od tří výskytů srovná průměr první a poslední třetiny, velikost max(1,n//3), rozdíl/(max(firstAvg,1))×100; ≤−10 improving, ≥10 worsening, jinak stable. Aktuální HTML popisuje jen směr AUC. Success je peak≤tir_high, TAR peak>tir_high, oba jmenovatele tvoří pouze známé peaky, procenta na jednu desetinu nebo None. Po seřazení avg_auc sestupně ponechá top10 a až z jejich tar_count vypočte příspěvky; nejde o čas ani všechny skupiny. Bez TAR součtu příspěvek 0. FIND-D3-669: původní tooltip a box přesto tvrdí celkový čas. Nový výstup nemění vstupní řádky; bez DB zápisu, s čtecí query/await, bez catch/retry/snapshotu. Chyby dat/DB propaguje. Neobsahuje přepočet na porci či gramy. Původní agregace/řazení a úzký HTML řádek/topbox se vykonaly v 72 společných případech, SQL jen kompilované s paměťovými tuple odpověďmi, nikoli skutečné DB joiny nebo celý report.

**Souvislosti:** [Tři jídelní/korekční karty a nálezy](../../technika/report-korekce-a-jidla.md), [časové bloky](../../technika/report-cgm-casove-bloky.md), [původní AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).

<a id="symbol-9643905542d639dd"></a>
### `_calc_meal_aggregates.lambda#1`

**ID:** `SYMBOL-9643905542d639dd` · **Umístění:** `backend/routers/export_report.py:7455`

```python
lambda x
```

Vybere průměrnou AUC jako řadicí klíč pořadí jídelních skupin před omezením na deset položek.

**Vstupy, výsledek, účinky a meze:** Vstup skupinový dict, výstup x[avg_auc] v mmol/L·min, okolní sort reverse=True. Řadí nový výstupní seznam sestavený outerem, nevstupní jídla. Při shodě je sort stabilní a ponechá pořadí skupin. Chybějící klíč vyvolá KeyError, neporovnatelné hodnoty TypeError; žádný IO, validace, cache/retry nebo klinické hodnocení. Vazba CALC-REPORT-MEAL-RANKING, původní callback se vykonal v 72 společných případech.

**Souvislosti:** [Tři jídelní/korekční karty a nálezy](../../technika/report-korekce-a-jidla.md), [časové bloky](../../technika/report-cgm-casove-bloky.md), [původní AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).

<a id="symbol-96b97d2226b30968"></a>
### `_calc_ppg_stats`

**ID:** `SYMBOL-96b97d2226b30968` · **Umístění:** `backend/routers/export_report.py:7467`

```python
_calc_ppg_stats(meal_responses: list) -> dict
```

Shrne známé vrcholy čistých MealResponse v období, včetně počtů pod/při hranici 10 a času vrcholu. Kompatibilní názvy 2h nezkracují původní tříhodinové odezvy (CALC-REPORT-PPG-SUMMARY).

**Vstupy, výsledek, účinky a meze:** Vstup jsou objekty is_clean/peak_value/peak_time_min, vybere čisté se známým peakem bez vlastní brány pokrytí. Prázdný výběr vrací numerické 0 a count 0; hlavní HTML má minimum tří. Jinak mean peak na jednu desetinu, striktně pod 10 versus klíč above10 při ≥10, procenta na jednu desetinu ze všech známých čistých peaků, bez osobního prahu. Průměr času je jen ze známých peak_time_min, na celé minuty; bez známého času vrací 0 místo None. FIND-D3-670: přebírá peaky původního 0–180min okna, ale karta píše do 2h. FIND-D3-671: tři známé peaky s neznámými časy dají zobrazených 0min; modelová nullable hodnota byla přečtena, neukládána přes API. Vrací nový slovník, bez IO/mutace/retry/catch, vadná data propagují chybu. Nevytváří novou křivku, čistotu ani pokrytí. Původní helper, úzké původní producer window/peak assignments a current HTML consumer/formats/card byly vykonané v72 společných případech, nikoli celý AUC service, DB, save či celý report/klinika.

**Souvislosti:** [Tři jídelní/korekční karty a nálezy](../../technika/report-korekce-a-jidla.md), [časové bloky](../../technika/report-cgm-casove-bloky.md), [původní AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).

<a id="symbol-d5ab22db28e17d1a"></a>
### `_calc_block_stats`

**ID:** `SYMBOL-d5ab22db28e17d1a` · **Umístění:** `backend/routers/export_report.py:7490`

```python
_calc_block_stats(cgm_rows, hour_start: int, hour_end: int, tir_low: float=3.9, tir_high: float=10.0, vahy: list | None=None) -> dict
```

Spočítá časově vážené glykemické pásmo a průměr pro vybrané místní hodiny, odděleně od počtu či trvání epizod (CALC-REPORT-CGM-TIME-BLOCK).

**Vstupy, výsledek, účinky a meze:** Vstup CGM timestamp/value v mmol/L, hour_start/end, osobní tir_low/high a volitelné váhy stejné délky v minutách. None skutečně dopočítá původní gs.vahy_casem nad CELOU řadou, ne jen vybranými body. Výběr podle místní timestamp.hour: [start,end) při start<end, jinak wrap h>=start OR h<end; start==end proto znamená celý den. Sám nevaliduje hodinové rozsahy. Váhy vybere podle hodin bodu, neořezává časový přesah váhy přes hranici bloku. Početreading_count je počet vybraných řádků, ne součet minut ani počet různých časů. Původní gs.glucose_band_percentages/mean_sd_cv řeší matematiku: TIR osobně včetně krajů, below_target osobně pod low, TAR>osobní high, TBR1<3.9/TBR2<3.0 fixně. ProcentaROUND1/meanROUND2; prázdný blok všechna 0 / count 0. TBR1 není zaměnitelný s below_target pro rozklad 100 %. Nonpositiveweights mohou vést ke starému GSbodovému fallbacku, kratší seznampřipropárovánípropagujeValueError, delšíextraszipodřízne. Žádný IO/mutace/qualityfilter/periodfilter/retry/catch; neplatné časy/dataváhy propagují chyby. Main používá společné denní/noční/pozdněvečerní okna a fullperiodweights, nikoli staré komentářové 22–6 jako jedinou noc. Nových 72společnýchpřípadů použilo skutečnou celou pureGS knihovnu s whitelistedimports, dependencycardsnepřičtené, ne celýreport nebo klinickouvaliditu.

**Souvislosti:** [Tři jídelní/korekční karty a nálezy](../../technika/report-korekce-a-jidla.md), [časové bloky](../../technika/report-cgm-casove-bloky.md), [původní AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-korekce-jidla-bloky-20261023).

