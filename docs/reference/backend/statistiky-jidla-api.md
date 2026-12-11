# Odezvy jídel, časování bolusu a úplnost dat

[Reference](../README.md) · [Výklad statistik jídel](../../technika/statistiky-jidla-api.md) · [Statistiky v telefonu](../../uzivatel/statistiky.md)

Čtrnáct symbolů statistického routeru. 61 izolovaných kontrol původních vybraných definic, syntetického SQL a orchestrace přepočtu. [Platnost](../../zmeny/vydani.md).


**Platnost statistického routeru:** všech 48 současných definic má zachovanou identitu a přezkum celého zdroje z 23. října. Rozdíl obsahuje pouze dvě přídavná pole mezilehlých CGM pásem a jejich předání v obou odpovědích. Předchozí kontroly ostatních větví zůstaly zachované bez nového spuštění. [33 cílených kontrol a meze](../../vyvoj/overeni-dokumentace.md#overeni-statistiky-pasma-20261023). Přezkum nerozšiřuje platnost dalších zdrojů případně uvedených na této stránce.

## Modul `backend/routers/statistics.py`

<a id="symbol-5c148be392ef9d38"></a>
### `MealResponseData`

**ID:** `SYMBOL-5c148be392ef9d38` · **Umístění:** `backend/routers/statistics.py:582`

```python
MealResponseData(BaseModel)
```

Přenáší uloženou odezvu CGM na konkrétní záznam jídla.

**Vstupy, výsledek, účinky a meze:** meal_event_id propojuje zdrojové jídlo; baseline_cgm a peak_value jsou mmol/l, auc_value je mmol/l·min nad baseline, peak_time_min minuty od jídla, cgm_coverage_pct procenta a bolus_timing_min minuty dávka minus jídlo. Číselné údaje mohou být None. is_clean má default True, calculated_at je čas přepočtu. Pydantic from_attributes umí ORM řádek; není zde vlastní ověření klinické úplnosti ani výpočet AUC. Zdrojem hodnot je meal_auc_service, čte je get_meal_responses.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-bc804033c095ea82"></a>
### `MissedBolusData`

**ID:** `SYMBOL-bc804033c095ea82` · **Umístění:** `backend/routers/statistics.py:596`

```python
MissedBolusData(BaseModel)
```

Přenáší uložený nález možného chybějícího bolusu.

**Vstupy, výsledek, účinky a meze:** Identifikátor jídla, čas, vzestup CGM v mmol/l, text severity a confirmed s defaultem False. From_attributes dovoluje ORM. Severity je volný řetězec, nikoli uzavřený enum tohoto schématu. Nález je odvozený záznam; confirmed=False neprokazuje skutečné vynechání dávky. GET nic nepotvrzuje ani nemění.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-95ca1b232d87364c"></a>
### `get_meal_responses`

**ID:** `SYMBOL-95ca1b232d87364c` · **Umístění:** `backend/routers/statistics.py:608`

```python
get_meal_responses(days: int=Query(default=30, ge=7, le=90), clean_only: bool=Query(default=False), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Načte uložené odezvy jídel ve zvoleném období.

**Vstupy, výsledek, účinky a meze:** GET /statistics/meal-responses: days 30, HTTP7–90; clean_only=False. Účet filtruje na MealResponse.user_id, čas a nesmazání na spojeném MealEvent. Dolní mez now−days včetně, bez horní meze now. Řadí podle času jídla sestupně. clean_only přidá is_clean==True. calculated_at do období nevstupuje, takže nový přepočet starého jídla nezmění jeho zařazení. Vrací ORM seznam nebo []; HTTP pak aplikuje schéma. Důvěřuje vlastnictví propojeného jídla, nemá navíc MealEvent.user_id podmínku. Žádné zápisy, stránkování ani lokální zachycení SQL chyby.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-749364bb70ee0751"></a>
### `get_missed_bolus`

**ID:** `SYMBOL-749364bb70ee0751` · **Umístění:** `backend/routers/statistics.py:638`

```python
get_missed_bolus(days: int=Query(default=14, ge=7, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Načte uložené nálezy možného chybějícího bolusu.

**Vstupy, výsledek, účinky a meze:** GET /statistics/missed-bolus: days 14, HTTP7–90. Účet a timestamp>=since, pořadí sestupně. Neomezuje horní čas, nefiltruje confirmed a nespojuje jídlo kvůli kontrole jeho smazání. Vrací i potvrzené nálezy; čištění odvozených záznamů je odpovědnost zapisující služby. Prázdný seznam není důkaz bezchybného dávkování. Čtecí operace, SQL chyby propaguje.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-c2185a47ab870f89"></a>
### `recalculate_meals`

**ID:** `SYMBOL-c2185a47ab870f89` · **Umístění:** `backend/routers/statistics.py:656`

```python
recalculate_meals(background_tasks: BackgroundTasks, current_user=Depends(get_current_user))
```

Zařadí úplný historický přepočet jídel přihlášeného účtu.

**Vstupy, výsledek, účinky a meze:** POST /statistics/recalculate-meals, HTTP 202. BackgroundTasks.add_task(_bg_meal_recalc,user.id), odpověď status=started a text zprávy. Přímo neotevírá DB a nedokládá dokončení; odpověď nemá identifikátor úlohy ani stav jejího úspěchu. Opakovaný požadavek může vytvořit další úlohu; souběh řeší až worker zámkem. Syntetické ověření pouze zkontrolovalo frontu a bezpečné náhrady, žádný skutečný přepočet neběžel.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-8428ef66f407133a"></a>
### `_bg_meal_recalc`

**ID:** `SYMBOL-8428ef66f407133a` · **Umístění:** `backend/routers/statistics.py:664`

```python
_bg_meal_recalc(user_id: int)
```

Spustí historický přepočet pod zámkem konkrétního účtu.

**Vstupy, výsledek, účinky a meze:** Importuje session factory, run_full_historical a zámek ještě před try; před ním také loguje start. V try vstoupí do user_recalc_lock(user_id,LOCK_CLASS_MEAL_RECALC). Nezískaný zámek loguje a vrátí bez session. Po získání vytvoří samostatnou session, await služby vrací počty auc/missed a loguje hotovo. Výjimky uvnitř try zachytí, error zkrátí na 200 znaků a nepropaguje; importní chyby před try propadnou. Zámek je sdílen se sledovačem přepočtů. Handler nemá vlastní retry ani trvalou frontu. Skutečné zápisy dělá volaná služba; zde byly nahrazeny.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-1b777c355f23be9e"></a>
### `ISFEstimateData`

**ID:** `SYMBOL-1b777c355f23be9e` · **Umístění:** `backend/routers/statistics.py:687`

```python
ISFEstimateData(BaseModel)
```

Popíše uložený odhad citlivosti pro časový blok.

**Vstupy, výsledek, účinky a meze:** time_block, isf_value v mmol/l/U, confidence_score a sample_count jsou povinné. avg_cgm_drop v mmol/l, avg_dose v U a calculated_at jsou volitelné. From_attributes umožňuje ORM čtení. Schéma nevynucuje enum spolehlivosti nebo stáří, neukládá hodnotu do profilu. Výpočet a endpointy ISF mají samostatnou referenci.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-8eea01072c2da804"></a>
### `BolusTimingResponse`

**ID:** `SYMBOL-8eea01072c2da804` · **Umístění:** `backend/routers/statistics.py:699`

```python
BolusTimingResponse(BaseModel)
```

Nese počty a agregované časové odstupy z vyhodnocených jídel.

**Vstupy, výsledek, účinky a meze:** total_meals znamená počet MealResponse v období, nikoli všech MealEvent. Počty s/bez bolusu rozlišují známý offset, nula je známá hodnota. Průměr/medián v minutách mohou být None, tři klasifikační počty mají default 0. early/late/optimal nejsou navzájem disjunktní a úplné kategorie; viz výklad prahů. Schéma samo matematické součty nevynucuje.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-f03341342bf93d5a"></a>
### `DataQualityResponse`

**ID:** `SYMBOL-f03341342bf93d5a` · **Umístění:** `backend/routers/statistics.py:710`

```python
DataQualityResponse(BaseModel)
```

Vrací tři příznaky dostupnosti podkladů a jejich společné skóre.

**Vstupy, výsledek, účinky a meze:** isf_available, meal_data_complete a slow_insulin_recorded jsou boolean; každému přísluší volitelné varování. overall_completeness_pct je procentní počet splněných tří podmínek, nikoli procento úplnosti databáze nebo CGM. Schéma nehodnotí příčinu chybějících dat ani fyziologický stav.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-89911ce7c97493af"></a>
### `get_bolus_timing`

**ID:** `SYMBOL-89911ce7c97493af` · **Umístění:** `backend/routers/statistics.py:738`

```python
get_bolus_timing(days: int=Query(default=30, ge=7, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Agreguje uložené odstupy bolusu od jídla.

**Vstupy, výsledek, účinky a meze:** GET /statistics/bolus-timing: days 30, HTTP7–90. Stejný join a období podle jídla jako meal-responses, ale bez clean_only filtru. Zahrne i nečisté odezvy; total=len(responses), known=timing is not None. Mean/median na 1 místo nebo None. early:t<−5, late:t>15, optimal:−15<=t<=0. Interval−15 až pod−5 se překrývá; kladné 1 až 15 nespadá nikam. Není zde nové párování dávek ani horní mez now.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-2d0eea0aa928d9a5"></a>
### `get_data_quality`

**ID:** `SYMBOL-2d0eea0aa928d9a5` · **Umístění:** `backend/routers/statistics.py:775`

```python
get_data_quality(days: int=Query(default=14, ge=7, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Zkontroluje tři jednoduché podmínky pro přehled dostupnosti dat.

**Vstupy, výsledek, účinky a meze:** GET /statistics/data-quality: days 14, HTTP7–90. Existuje-li jakýkoli ISFEstimate účtu, příznak je True bez stáří/spolehlivosti. Jídel musí být alespoň days/2: účet, timestamp>=since, deleted_atNone. Dlouhých dávek stejně mnoho: účet, long, is_deletedFalse, is_primeFalse, timestamp>=since. Chybí horní čas. Skóre=round(100*(součet tří boolean)/3,1). Sedmidenní okno potřebuje alespoň 4 řádky, ne4 různé dny. Varování o nezaznamenaném bazálu může vzniknout i při 3 dávkách; není to přesný závěr o jejich absenci. Žádné zápisy ani diagnostika příčiny.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-bc4bdc99685bced5"></a>
### `MealDoseCategoryStat`

**ID:** `SYMBOL-bc4bdc99685bced5` · **Umístění:** `backend/routers/statistics.py:1301`

```python
MealDoseCategoryStat(BaseModel)
```

Přenáší souhrn navázaných rychlých dávek jedné kategorie.

**Vstupy, výsledek, účinky a meze:** category je zobrazovaný název, meal_count počet různých jídel. avg_dose/min_dose/max_dose jsou statistiky jednotlivých dávek v U; total_insulin jejich součet v U. Nejde o průměr součtů na jídlo. SQL skupiny s NULL, prázdným názvem a skutečným názvem Ostatní mohou být různé, i když se zobrazí shodně. Schéma není návrhem dávky a samo neomezuje číselné hodnoty.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-4de87c1f061f6edc"></a>
### `MealDoseStatsResponse`

**ID:** `SYMBOL-4de87c1f061f6edc` · **Umístění:** `backend/routers/statistics.py:1310`

```python
MealDoseStatsResponse(BaseModel)
```

Seskupuje kategorie dávek a celkové součty období.

**Vstupy, výsledek, účinky a meze:** period_days, categories, total_meals_with_dose a total_insulin_u. Prázdný výsledek má categories[] a oba součty 0. Celkové jednotky se sčítají před zaokrouhlením, takže nemusí přesně odpovídat součtu již zaokrouhlených skupin.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).

<a id="symbol-ef0680746f4b5423"></a>
### `meal_dose_stats`

**ID:** `SYMBOL-ef0680746f4b5423` · **Umístění:** `backend/routers/statistics.py:1329`

```python
meal_dose_stats(days: int=Query(default=30, ge=7, le=365), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> MealDoseStatsResponse
```

Spočítá skutečně navázané rychlé dávky podle dnešní kategorie jídla.

**Vstupy, výsledek, účinky a meze:** GET /statistics/meal-dose-stats: days 30, HTTP7–365. MealEvent účtu, nesmazaný a timestamp>=cutoff, join dávky na meal_event_id, rapid/ne-smazaná/ne-prime. Kategorie přes dnešní Meal.category_id→MealCategory.name, ne category_snapshot. Skupiny počítají DISTINCT jídla, avg/min/max/sum jednotlivých amount; order avg sestupně bez druhého klíče pro shodu. Není samostatný filtr dávka.user_id, jejího času ani horního času jídla; vztahy musí být konzistentní už při zápisu. NULL/prázdný název převádí až po GROUP BY na Ostatní. Čísla round1, sum celkem až po součtu syrových skupin. Bez stránkování, zápisů a lokálního catch SQL.

**Souvislosti:** [Výklad a mezní příklady](../../technika/statistiky-jidla-api.md), [výpočet odezvy](../../medicina/auc-odezva-jidla.md), [ISF](isf.md), [API](../../api/operace/statistics.md).
