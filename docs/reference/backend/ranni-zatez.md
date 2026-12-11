# Reference: ranní zátěž Oura

Čtyři individuální source-only kontrakty. Původní raw signatury a ID beze změny; nové AST spans a byte SHA jsou v pracovní evidenci. Klinické ani runtime ověření neproběhlo.

<a id="symbol-88b67ac82bbafb11"></a>

## _clamp

`SYMBOL-88b67ac82bbafb11` · `backend/services/morning_strain_service.py:76`–`77`

```python
_clamp(val: float, lo: float=0.0, hi: float=100.0) -> float
```

**Účel:** Omezí číselný příspěvek nebo výsledné skóre pomocí výslovného pořadí max(lo,min(hi,val)).

**Vstupy a jednotky:** val: float, lo=0.0, hi=100.0 podle anotací; funkce nepřetypuje ani nevaliduje typ, konečnost nebo lo<=hi. Složky jsou bezrozměrné body, nikoli CGM/IOB nebo léčebná dávka.

**Výstup:** Výsledek max/min v obvyklém rozsahu lo..hi pro kompatibilní konečné vstupy a uspořádané meze. Nejde o univerzální finite validátor; chování NaN vyplývá z pořadí operandů Python min/max.

**Postup a hranice:** Nejprve min(hi,val), potom max(lo,výsledek); default rozsah 0..100. Chybné pořadí mezí neopravuje.

**Vedlejší účinky:** Žádné IO, mutace, čtení hodin nebo sdíleného stavu.

**Chyby a limity:** Bez catch; nesrovnatelné typy nebo jejich porovnávací operace mohou propagovat výjimky. Neprokazuje validitu fyziologického vstupu a automaticky neodmítá NaN/inf.

**Volající:** calculate_morning_strain a strain_for_day_detail pro teplotu, HRV, spánek, RHR, readiness a celkový součet. Externí aktivní caller této privátní funkce nenalezen.

**Čas a souběh:** Synchronní stateless helper bez cache/zámku; sám neurčuje datum ani baseline.

<a id="symbol-bf6161a94bae889f"></a>

## calculate_morning_strain

`SYMBOL-bf6161a94bae889f` · `backend/services/morning_strain_service.py:80`–`283`

```python
calculate_morning_strain(db: AsyncSession, user_id: int) -> dict | None
```

**Účel:** Z uložených Oura nocí sestaví dnešní informativní interní skóre zátěže, jeho příspěvky a důvody nedostupnosti; není to klinicky ověřená pravděpodobnost ani návrh dávky.

**Vstupy a jednotky:** AsyncSession a user_id. Sám přes resolve_user_timezone/today_prague určí lokální dnešek. Čte OuraDailySleep datum, temperature_deviation (zdrojově °C odchylka), average_hrv, average_heart_rate a score, plus readiness.score stejného dne. HRV/RHR přebírá ve zdrojové jednotce beze změny, z nich tvoří bezrozměrné z/delta; nepoužívá lowest_heart_rate, registry priorit ani alternativní wearable zdroje.

**Výstup:** None při méně než 3 sleep řádcích nebo prázdné truthy HRV baseline; dict available=false/no_recent_night s last_date při noci starší než včera; false/too_many_unknown_components s date a seznamem při více než 1 None složce. Jinak available=true, celočíselné score, risk_level, date, unknown_components, components hodnoty/příspěvky, prediction label a tip. Výstupní prediction je zachovaný název pole, ne kalibrovaná pravděpodobnost.

**Postup a hranice:** SELECT sleep user/date od today−8 do today včetně, date DESC; při méně než 3 řádcích None. Latest je první, baseline všechny zbývající řádky. Nejprve recent gate odmítne latest starší než včera. Potom baseline HRV/RHR obsahuje jen truthy hodnoty; bez HRV hodnot None. HRV mean a sample stdev při >=3 HRV baseline hodnotách, jinak mean*0.15; RHR mean nebo None. Poté čte readiness stejného latest.date. Unknown počítá přes is None v pořadí temperature,hrv,sleep,rhr,readiness a více než 1 None odmítne bez skóre. Příspěvky: kladná teplota clamp(temp/1*100)*0.30, jinak 0; HRV při truthy latest a sd>0 clamp(−z/2*100)*0.25, jinak 0; sleep clamp(100−score)*0.25 nebo 50*0.25; kladná relativní RHR odchylka clamp(delta/0.20*100)*0.15, jinak 0; readiness clamp(100−score)*0.05 nebo 50*0.05. Každý příspěvek samostatně Python round, pak clamp součtu a round. První prah risku od 75/50/25/0 vybere high/elevated/mild/low a pevný label/tip.

**Vedlejší účinky:** Profilový timezone read a1 sleep SELECT, případně 1 readiness SELECT; při úspěchu logger.info s user_id,score,risk_level. Bez vlastního HTTP fetch, DB add/update/commit/rollback nebo persistence skóre. Předaná session může mít vlastní kontext, který se zde nespouštěl.

**Chyby a limity:** Bez catch; DB/profile-zone, statistics, chybné řádkové typy, číselné/round/attribute chyby i logger mohou propagovat. Nepřítomnost i konečnost nejsou totéž: unknown je jen None, baseline filtr je truthy, nula HRV/RHR se odfiltruje, ale není unknown a ve výstupu latest.value se změní na None. Chybějící teplota/HRV/RHR přispějí 0, sleep/readiness neutrální 50 před vahou; váhy se nepřepočítají. Neověřuje připojení Oura, skutečný sync čas, původ starého score ani fyziologické meze všech sloupců.

**Volající:** backend/routers/oura.py:oura_morning_strain pod GET /api/v1/oura/morning-strain, current_user.id. Route None převede na available=false/reason insufficient_data, ostatní slovníky předá beze změny a nemá vlastní catch v této funkci. Mobilní OuraApiClient/Dashboard jsou následní spotřebitelé; report používá jiný čistý helper.

**Čas a souběh:** Dnešek = kalendářní den zóny profilu, fallback settings.tz přes safe_zoneinfo a Prague, nikoli prostě UTC datum. Okno today−8..today má až 9 kalendářních dnů; označení 7d v proměnných není přesné datumové omezení. MIN_BASELINE_DAYS=3 počítá všechny sleep řádky včetně latest, takže mohou zbýt jen 2 baseline řádky. Recent gate dovolí latest dnes nebo včera, readiness musí mít stejné datum. Jednotlivé DB kroky nemají vlastní atomický snapshot, lock ani cache.

<a id="symbol-77582955dc35601f"></a>

## strain_for_day_detail

`SYMBOL-77582955dc35601f` · `backend/services/morning_strain_service.py:286`–`350`

```python
strain_for_day_detail(sleep_row, baseline_hrv_avg: float, baseline_hrv_sd: float, baseline_rhr_avg: float | None, readiness_score: int | None=None) -> dict
```

**Účel:** Pro jeden předaný sleep řádek spočte historické skóre zátěže se stejnou komponentovou aritmetikou a seznamem None složek, bez API podmínek dostupnosti.

**Vstupy a jednotky:** sleep_row s temperature_deviation, average_hrv, average_heart_rate, score; externě dodané baseline_hrv_avg, baseline_hrv_sd, baseline_rhr_avg nebo None a readiness_score nebo None. Datum a DB session nevstupují. Teplota používá škálu+1°C, HRV z a RHR relativní odchylku, scores bezrozměrnou škálu zdrojových polí.

**Výstup:** Dict pouze score:int a unknown_components:list[str]. Nevrací available/reason/date, risk_level, tip, prediction nebo komponentový detail. Vypočte skóre i při více než 1 chybějící složce.

**Postup a hranice:** Unknown přes is None v pevném pořadí pěti složek. Teplota jen kladná ->clamp(temp*100), jinak 0. HRV truthy a sd>0 ->clamp(−((hrv−avg)/sd)/2*100), jinak 0. Sleep inverse clamp(100−score), při None50. RHR truthy a kladná truthy baseline ->jen kladný delta/baseline růst škálovaný0.20 na 100, jinak 0. Readiness inverse nebo 50. Váhy 30/25/25/15/5%, samostatné Python round všech příspěvků a nakonec round(clamp(součet)). Baseline nepřepočítává a nevylučuje dnešní řádek sám.

**Vedlejší účinky:** Čisté čtení atributů a tvorba nového dict/list; žádné vlastní DB/HTTP, log, mutace nebo hodiny.

**Chyby a limity:** Bez catch/finite/type/range validace vstupů; chybějící atributy, nesrovnatelné/nespočitatelné baseline nebo hodnoty propagují chyby. Zero HRV/RHR se chová jako false v aritmetice, ale není None v unknown seznamu. Komentář stejná pravidla znamená jen vzorec, ne recent/unknown/baseline gate API. Sleep score je přímo sleep_row.score, score_legacy_readiness se nečte ani neopravuje.

**Volající:** Aktivně backend/routers/export_report.py morning_strain blok, pokud Oura dostupná a alespoň 4 _oura_sleep řádky. Caller si sestaví mean/stdev HRV a mean RHR přes celé načtené report období včetně hodnoceného dne; readiness map obsahuje jen truthy r.score. Ukládá daily score+unknown a počet dnů s chybějící složkou; catch celého bloku nastaví morning_strain=None a degraded. Interně také calculate_strain_for_day.

**Čas a souběh:** Bez date/recent/časové zóny/počtu-baseline kontroly. Kalendářní okno a přiřazení readiness dodá caller. Report baseline není klouzavých 7 minulých dnů a může zahrnout následující dny hodnocené historické noci. Žádný sdílený stav ani zámek.

<a id="symbol-891776f0a9dbada2"></a>

## calculate_strain_for_day

`SYMBOL-891776f0a9dbada2` · `backend/services/morning_strain_service.py:353`–`368`

```python
calculate_strain_for_day(sleep_row, baseline_hrv_avg: float, baseline_hrv_sd: float, baseline_rhr_avg: float | None, readiness_score: int | None=None) -> int
```

**Účel:** Kompatibilní skalární obálka nad strain_for_day_detail: ponechá jen skóre jednoho dne.

**Vstupy a jednotky:** Stejný sleep_row, HRV mean/sd, volitelný RHR mean a readiness_score jako detail helper; v této obálce se nic nově nevaliduje ani nepřevádí.

**Výstup:** Jen integer pod klíčem score z nového výsledku detail helperu. Unknown seznam je zahozen; nepřidává available nebo důvod.

**Postup a hranice:** Předá čtyři poziční vstupy a readiness_score keyword do strain_for_day_detail a indexuje [score]. Žádná kopie vlastní výpočetní formule.

**Vedlejší účinky:** Žádné vlastní IO/log/DB/clock/mutace; pouze volání čistého detail helperu.

**Chyby a limity:** Propaguje chyby detail helperu a případnou chybu přístupu ke score; nemá catch nebo dodatečný availability/finite guard. Vrácené číslo samo nepotvrzuje dostatečná nebo aktuální data.

**Volající:** V aktivních produkčních backend modulech nebyl nalezen externí caller; současný report přímo importuje strain_for_day_detail. Docstring Used by report je historické tvrzení, nikoli současná invokace této obálky.

**Čas a souběh:** Bez vlastních časových podmínek, baseline okna nebo cache; přebírá jen výpočet detail helperu pro dodané řádky.

[Technický tok, baseline a dostupnost](../../technika/ranni-zatez.md).
