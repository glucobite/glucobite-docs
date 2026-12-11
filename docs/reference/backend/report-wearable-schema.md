# Reference aktivity, dechu, tepu a hlavních datových struktur

[Reference](../README.md) · [Výpočty a návaznosti](../../technika/report-aktivita-dech-tep.md) · [Všechna datová pole](../../technika/report-datove-struktury.md)

Devět vlastních definic: čtyři reportové helpery a pět Pydantic datových tříd. Nové karty nezapočítávají znovu původní priority, provenienci, interpretaci kroků či AGP výpočet. Model není medicínským validátorem ani databázovým záznamem.

## Modul `backend/routers/export_report.py`

<a id="symbol-203b392d8e2cd527"></a>
### `calculate_activity_cgm`

**ID:** `SYMBOL-203b392d8e2cd527` · **Umístění:** `backend/routers/export_report.py:3807`

```python
calculate_activity_cgm(user_id: int, db, since: datetime, user_prefs=None) -> dict
```

Porovná denní kroky s průměrnou glykémií stejných místních dnů. Vrací popisnou korelaci a původ kroků, nikoli účinek konkrétní sportovní události.

**Vstupy, výsledek, účinky a meze:** Async vstupy jsou user_id, db, since a user_prefs. Resolver dostane místní datum začátku a včerejší místní datum podle datetime.now(UTC) (R-2 a, 3. 11. 2026: jen uzavřené dny, dřív i dnešek); funkce nemá period_to. Známé kroky převede na int a zachová zdroj včetně skutečné nuly. Jen pokud chybí kroky za celé období, použije Garmin realtime MAX(steps) po místních dnech od since; SQL nemá horní časovou mez, dny po včerejšku ale vynechá až slovník kroků (R-2 a). Částečně přítomnou denní řadu touto cestou nedoplňuje.

Jedna CGM query pro data kroků počítá SQL bodový průměr podle místního dne s CGM_SENSOR_ONLY. Nemá vlastní podmínku 70 % pokrytí. Seřadí známé páry a glykémii v mmol/L zaokrouhlí na dvě desetinná místa. Nejméně pět párů umožní Pearsonovo r na tři místa; nulový rozptyl vrací dostupné r=0.0. Nedostatek vrací available=False, pairs a steps_source bez n. Druhá následná větev n<5 je pro stejný seznam nedosažitelná.

Dostupný výstup nese r, n, průměr kroků zaokrouhlený na celé kroky, páry s původem každého dne, celkový steps_source a text interpretace_kroky_d32. HTML navazuje intervalovým výkladem. Funkce nepopisuje účinek konkrétní sportovní události, nic neukládá, necommituje a nemá vlastní cache. Chyby služby, query a typů se šíří. Nové ověření použilo paměťové odpovědi; query se pouze kompilovaly.

**Souvislosti:** [Aktivita, dech, saturace a klidový tep](../../technika/report-aktivita-dech-tep.md), [datové struktury](../../technika/report-datove-struktury.md), [priorita](../../technika/priorita-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).

<a id="symbol-63c6eb7751f1c65a"></a>
### `_calc_breathing_block`

**ID:** `SYMBOL-63c6eb7751f1c65a` · **Umístění:** `backend/routers/export_report.py:3988`

```python
_calc_breathing_block(user_id: int, db, from_date, to_date, user_prefs=None) -> Optional[dict]
```

Složí popisnou část reportu pro dechovou frekvenci a saturaci s původem dat a dostupností. Obě podčásti mají jiné datové brány.

**Vstupy, výsledek, účinky a meze:** Async vstupy účet/session, from_date, to_date a user_prefs předá pěti resolverům: respiration_min, respiration_avg, spo2_avg, spo2_min a spo2_measurements. Při alespoň pěti denních minimech v deších/min vytvoří respiration. Resting_avg je prostý průměr těchto minim, resting_min jejich minimum, daily_avg samostatný průměr dostupných denních průměrů. Baseline tvoří všechny hodnoty před posledními třemi pozorováními. Jsou-li alespoň tři starší hodnoty, elevated_vs_baseline je raw rozdíl průměrů alespoň 2 dechy/min; jinak baseline, recent i příznak zůstanou None. Nejde nutně o sousední kalendářní dny. Hodnoty se zaokrouhlují na jednu desetinu až po porovnání.

SpO2 avg je prostý průměr denních průměrů v %, lowest minimum samostatné řady minim, days počet průměrů a low_days počet raw hodnot pod 95. Součet počtů měření se bere z jiné mapy. Průměr se vydá při počtu alespoň 30 nebo při zcela prázdné mapě počtů; výjimka testuje mapu, nikoli identitu Oury. Jednotlivé mapy nemusí mít stejné dny či zdroje a neprovádí se jejich průnik ani vážení počtem měření. Při známém nedostatečném počtu vzniká spo2_insufficient.

Available=True znamená alespoň jednu vydanou podčást. Pouhá nedostatečná saturace vrátí available=False s metadaty; žádný výstup vrátí None. Helper neukládá, necommituje, nemá vlastní filtr čerstvosti a výjimky nechytá. Rodičovský try při chybě vytvoří breathing=None a zapíše degradaci. Současná HTML větev při dostupném dechu vynechá upozornění na nedostatečnou saturaci, FIND-D3-659. Ověřil se úzký původní prezentační blok, nikoli celý HTML report.

**Souvislosti:** [Aktivita, dech, saturace a klidový tep](../../technika/report-aktivita-dech-tep.md), [datové struktury](../../technika/report-datove-struktury.md), [priorita](../../technika/priorita-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).

<a id="symbol-6af6150ca22dcddf"></a>
### `_calc_resting_hr_block`

**ID:** `SYMBOL-6af6150ca22dcddf` · **Umístění:** `backend/routers/export_report.py:4112`

```python
_calc_resting_hr_block(user_id: int, db, from_date, to_date, user_prefs=None, wearable_overview: Optional[dict]=None) -> dict
```

Vytvoří klidový tep s rozlišením zdroje, dostupnosti a změny metody. Hlavní číslo patří jednomu převažujícímu zdroji, ostatní údaje se uchovají odděleně.

**Vstupy, výsledek, účinky a meze:** Async přijímá účet/session, kalendářní from_date/to_date, user_prefs a wearable_overview. Získá prioritu a vyřešené denní body resting_hr. Základní pole nesou metriku, prioritu, agregaci, počet všech dnů a počty zdrojů. Bez hodnot rozliší podle přítomnosti zdroje expected_no_data, not_collected nebo unknown; avg/source/label jsou None. Expected_sources obsahuje používané či připojené zdroje v pořadí priority. Přítomnostní služba byla v nové sadě výslovný paměťový poskytovatel.

Při datech zvolí primary_source podle nejvíce dnů, při shodě podle pevného SOURCE_IDS. Hlavní avg/min/max jsou pouze z tohoto zdroje v tepech/min, zaokrouhlené na jednu desetinu. Source_days je jeho počet, days počet všech vyřešených dnů. Per_source zachová ostatní souhrny. Segmenty popisují střídání zdrojů; mezera mezi dny stejného zdroje segment nerozdělí. Mixed znamená více zdrojů a switches je počet přechodů mezi segmenty. Denní řada zachovává původ.

Garminovy dny do 27. 8. 2026 včetně patří před zlom metody; pozdější za něj. Garmin_method_change se přidá už při alespoň jednom starším dni, i bez novějších. Helper nevrací None, nic neukládá a chyby nechytá. Původní rodičovský try při selhání vytvoří state=fallback s dostupným Oura avg_rhr nebo None a zaznamená degradaci. Jde o přiznanou nouzovou cestu, nikoli směsný průměr zdrojů či vstup do dávkování.

**Souvislosti:** [Aktivita, dech, saturace a klidový tep](../../technika/report-aktivita-dech-tep.md), [datové struktury](../../technika/report-datove-struktury.md), [priorita](../../technika/priorita-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).

<a id="symbol-0091e946832a6315"></a>
### `_record_degraded`

**ID:** `SYMBOL-0091e946832a6315` · **Umístění:** `backend/routers/export_report.py:4207`

```python
_record_degraded(degraded: List[str], section: str, exc: BaseException) -> None
```

Připíše do sběrače informaci, že nepovinná část reportu selhala výjimkou. Odlišuje technické selhání od běžně chybějících dat.

**Vstupy, výsledek, účinky a meze:** Vstupy jsou seznam degraded, důvěryhodný identifikátor section a objekt exc. Připíše pouze „section: název třídy výjimky“ a loguje report.section_degraded s section/error_class. Zprávu výjimky, traceback ani její hodnoty neexportuje. Samotné jméno sekce nesanitizuje; běžní volající předávají pevná interní jména.

Zápis do seznamu a logování jsou vedlejší účinky. Celý blok chytá Exception. Pokud logger selže po append, položka zůstane; při chybě sběrače se už logování neprovede. Není zaručen úspěšný zápis ani zachycení BaseException mimo Exception. Neodstraňuje duplicity, nic necommituje a nevrací výsledek. Sběrač se dále objeví v quality.degraded_sections. Prázdný seznam neprokazuje kompletní sběr všech dat.

**Souvislosti:** [Aktivita, dech, saturace a klidový tep](../../technika/report-aktivita-dech-tep.md), [datové struktury](../../technika/report-datove-struktury.md), [priorita](../../technika/priorita-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).

<a id="symbol-46113926f821b1cb"></a>
### `ReportCGMData`

**ID:** `SYMBOL-46113926f821b1cb` · **Umístění:** `backend/routers/export_report.py:4224`

```python
ReportCGMData(BaseModel)
```

Definuje strukturu hlavních CGM čísel a denních položek reportu. Pydantic model je datový nosič; vlastní metriky vypočítávají producenti.

**Vstupy, výsledek, účinky a meze:** Pydantic BaseModel bez vlastních metod či validátorů. Nese glukózu a SD v mmol/L, CV a glykemické podíly v %, GMI v % i mmol/mol, GRI a jeho zónu, počty čtení, očekávanou kadenci, časové pokrytí, chybějící hodiny/dny, řídký čas a denní seznam. Přesný seznam polí a defaultů má datová kapitola.

Většina čísel má default 0, gri_zone „green“, kadence 288. Tar_std_percent, tar_std_l1_percent a sparse_time_percent mají None jako nespočteno. Default není naměřený stav ani důkaz dostupnosti. TBR1 a TAR1 jsou kumulativní; rozdělení celku tvoří below_target + tir + tar1, nikoli součet vnořených pásem. Daily_tir je pouze List[dict], bez validace vnitřních klíčů.

Pydantic odděluje seznamový default mezi instancemi. Model má běžnou typovou konverzi a ignorování neznámých polí; nemá vlastní rozsahové validátory a například TIR 150 přijme. Je datovým nosičem hlavního builderu a ReportDataResponse, ne výpočtem, klinickým validátorem ani DB modelem. Nemá vlastní IO, commit nebo cache.

**Souvislosti:** [Aktivita, dech, saturace a klidový tep](../../technika/report-aktivita-dech-tep.md), [datové struktury](../../technika/report-datove-struktury.md), [priorita](../../technika/priorita-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).

<a id="symbol-f93a8d3e7920a603"></a>
### `ReportInsulinData`

**ID:** `SYMBOL-f93a8d3e7920a603` · **Umístění:** `backend/routers/export_report.py:4269`

```python
ReportInsulinData(BaseModel)
```

Definuje souhrnná inzulinová data a navazující denní/ISF seznamy reportu. Není kalkulátorem dávky ani modelem databázové události.

**Vstupy, výsledek, účinky a meze:** Pydantic BaseModel nese avg_tdd, avg_rapid_daily a avg_slow_daily v U/den, total_rapid_doses a total_slow_doses jako počty, daily_tdd jako List[dict], volitelný avg_bolus_timing_min v minutách, počty jídel s/bez bolusu a isf_estimates jako List[dict]. Číselné defaulty jsou 0, časový průměr None a seznamy prázdné.

Výběr záznamů, jmenovatele, znaménko časového rozdílu i vnitřní kontrakt ISF položek určují producenti. Tento model obsah slovníků po klíčích dále nevaliduje. Seznamové defaulty jsou mezi instancemi oddělené. Hlavní builder jej vkládá do ReportDataResponse. Nemá vlastní matematiku, DB, zápisy, commit ani cache; neplatné typové struktury mohou vyvolat Pydantic ValidationError.

**Souvislosti:** [Aktivita, dech, saturace a klidový tep](../../technika/report-aktivita-dech-tep.md), [datové struktury](../../technika/report-datove-struktury.md), [priorita](../../technika/priorita-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).

<a id="symbol-6936fc07e48eeb0c"></a>
### `ReportDataQuality`

**ID:** `SYMBOL-6936fc07e48eeb0c` · **Umístění:** `backend/routers/export_report.py:4282`

```python
ReportDataQuality(BaseModel)
```

Nese popis dostupnosti, časového rozsahu a technických selhání reportu. Různé počty dnů zachovává voddělených polích.

**Vstupy, výsledek, účinky a meze:** Pydantic BaseModel zachovává period_days a valid_days s defaultem 0 a days_with_data s defaultem None. Valid_days je počet denních CGM položek; days_with_data jsou dny s alespoň 70 % časového pokrytí. Completeness_pct a cgm_coverage_pct jsou dvě různá procenta, obě s defaultem 0.

Has_insulin_data, has_slow_insulin, has_meal_data, has_iob_data a has_garmin_data defaultují na False. Popisují datovou dostupnost, nikoli obecné vlastnictví zařízení. Warnings jsou datová upozornění, degraded_sections třídy technických selhání nepovinných sekcí; oba seznamy se vytvářejí odděleně pro instance. Data_from, data_to a generated_at jsou řetězce s prázdným defaultem, bez datetime validátoru.

Model tyto podíly a stavy nepočítá. Nemá vlastní rozsahové validátory, IO, commit ani cache. Význam neznámé hodnoty, nuly a výchozího objektu musí zachovat producenti a spotřebitelé.

**Souvislosti:** [Aktivita, dech, saturace a klidový tep](../../technika/report-aktivita-dech-tep.md), [datové struktury](../../technika/report-datove-struktury.md), [priorita](../../technika/priorita-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).

<a id="symbol-b00f6356750c0f8a"></a>
### `ReportDataResponse`

**ID:** `SYMBOL-b00f6356750c0f8a` · **Umístění:** `backend/routers/export_report.py:4316`

```python
ReportDataResponse(BaseModel)
```

Složí povinné hlavní části datového reportu a rozšiřitelný slovník advanced. Sdílí se mezi API, renderováním a dalšími reportovými kroky.

**Vstupy, výsledek, účinky a meze:** Povinná pole jsou period_days, period_from, period_to, generated_at, cgm, insulin a quality. Patient_name má default „Pacient“, advanced prázdný dict. Cgm, insulin a quality jsou uvedené vnořené Pydantic modely a vytvoří se i z odpovídajících slovníků.

Časová pole jsou pouze str, počet dnů nemá vlastní kladnou mez. Schema nepotvrzuje časovou zónu, správnost kalendářního intervalu ani vydatelnost čísel. Advanced nemá podrobné vnitřní schema; každý producent vyžaduje vlastní popis a kontrolu. Běžná konverze například převede řetězec „14“ na int 14. Advanced je oddělené mezi instancemi.

Třída nemá vlastní IO, DB, zápisy nebo cache. Chybějící povinné části a neplatné struktury vyvolají ValidationError. Slouží jako datový obal API, renderování a dalších reportových kroků, nikoli klinické potvrzení libovolného vnořeného slovníku.

**Souvislosti:** [Aktivita, dech, saturace a klidový tep](../../technika/report-aktivita-dech-tep.md), [datové struktury](../../technika/report-datove-struktury.md), [priorita](../../technika/priorita-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).

<a id="symbol-6a9880f93797c0d4"></a>
### `AGPDataPoint`

**ID:** `SYMBOL-6a9880f93797c0d4` · **Umístění:** `backend/routers/export_report.py:4328`

```python
AGPDataPoint(BaseModel)
```

Definuje jeden vydávaný bod API pro ambulantní glykemický profil. Odděluje číselné API body od reportového slovníku s možnými mezerami.

**Vstupy, výsledek, účinky a meze:** Povinná float pole jsou hour_minute a p5/p25/p50/p75/p95. Hour_minute je desetinná hodina místního slotu: 6.25 znamená 06:15, nikoli 06:25. Percentily jsou glykémie v mmol/L. Model neověřuje jejich vzájemné pořadí ani rozsah času a nepočítá vážené kvantily.

None v percentilu vyvolá ValidationError. API get_agp_data vytváří tyto instance z _agp_body s_mezerami=False, kde neznámé sloty vypadnou. Reportová varianta s_mezerami=True používá obyčejné slovníky s None a nevytváří API instance pro prázdné body. Vlastní AGP výpočet a jeho brány mají dřívější kartu; nezapočítávají se znovu. Třída nemá mutable defaulty, IO, commit ani cache.

**Souvislosti:** [Aktivita, dech, saturace a klidový tep](../../technika/report-aktivita-dech-tep.md), [datové struktury](../../technika/report-datove-struktury.md), [priorita](../../technika/priorita-wearables.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).

