# API — statistics

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-15ddc265a1e27407"></a>
## GET `/api/v1/statistics/cgm-stats`

**ID:** `API-15ddc265a1e27407`. **Účel podle kontraktu:** CGM summary statistics.

**Implementace:** `routers.statistics.get_cgm_stats` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 1, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [CGMStatsResponse](../schema/CGMStatsResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `n == 0`
- `_segments`

**Návaznosti:** `CGMStatsResponse`, `_calculate_cgm_coverage`, `_cgm_radky_pro_statistiky`, `_resolve_user_targets`, `datetime.now`, `gs.dny_s_daty_okna`, `gs.glucose_band_percentages`, `gs.gmi_stav`, `gs.gmi_zaokrouhlene`, `gs.mean_sd_cv`, `gs.vahy_casem`, `round`, `timedelta`.

**Význam odpovědi:** podíly a průměr používají časové váhy nad společně vybranými senzorovými daty. Osobní tir_low/tir_high se vracejí spolu s čísly. TBR1 znamená celé pásmo<3,9 včetně TBR2<3,0. TAR1 znamená nad osobním horním cílem, TAR2 nad 13,9. Nová nullable pole tbr_3_0_3_9_percent a tar_nad_cilem_do_13_9_percent jsou mezilehlé podíly podle [přesné karty](../../medicina/mezilehla-cgm-pasma.md), odčtené před zaokrouhlením. Při tir_high>13,9 má druhé z nich null, i když ostatní podíly jsou číselné.

**Bez dat:** total_readings=0, gmi_stav=malo_dat, osobní meze zachované a většina čísel 0. Nové dolní pole 0, horní 0 při tir_high≤13,9, jinak null. Toto není příznivý výsledek glykémie. Starší tělo bez nových polí nedoplňujte nulou.

**Účinky, opakování a chyby:** čtecí operace bez vlastního zápisu, transakční mutace či cache odpovědi. Opakovaný dotaz může vrátit novější data. Vnitřní chyby výběru nebo výpočtu se automaticky nepřekládají na prázdno. Tato sada nevykonávala autentizaci ani HTTP server; [33 nových kontrol](../../vyvoj/overeni-dokumentace.md#overeni-statistiky-pasma-20261023) ověřilo původní model, celý souhrnný handler s výslovnými nosiči a nezměněný zbytek routeru. Celkový export OpenAPI se neobnovoval.

<a id="api-cfcb04e228bfd1ab"></a>
## GET `/api/v1/statistics/daily-tir`

**ID:** `API-cfcb04e228bfd1ab`. **Účel podle kontraktu:** Daily TIR percentages.

**Implementace:** `routers.statistics.get_daily_tir` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [DailyTIRResponse](../schema/DailyTIRResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `DailyTIRResponse`, `_cgm_radky_pro_statistiky`, `_prague_day_str`, `_resolve_user_targets`, `daily.items`, `daily.setdefault`, `daily.setdefault(day_str, []).append`, `daily_w.setdefault`, `daily_w.setdefault(day_str, []).append`, `datetime.now`, `gs.glucose_band_percentages`, `gs.mean_sd_cv`, `gs.vahy_casem`, `resolve_user_timezone`, `round`, `sorted`, `timedelta`, `zip`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-95a911641046719b"></a>
## GET `/api/v1/statistics/iob-cgm-overlay`

**ID:** `API-95a911641046719b`. **Účel podle kontraktu:** IOB + CGM paired data for overlay chart.

**Implementace:** `routers.statistics.get_iob_cgm_overlay` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `hours` | query | ne | integer; min 1, max 168, výchozí `24` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [IOBCGMPointResponse](../schema/IOBCGMPointResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `IOBCGMPointResponse`, `IOBTimeline.timestamp.asc`, `datetime.now`, `db.execute`, `p.timestamp.isoformat`, `result.scalars`, `result.scalars().all`, `round`, `select`, `select(IOBTimeline).where`, `select(IOBTimeline).where(IOBTimeline.user_id == current_user.id, IOBTimeline.timestamp >= since, IOBTimeline.iob_value > 0).order_by`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-ced147e4767fd8c6"></a>
## GET `/api/v1/statistics/stress-cgm`

**ID:** `API-ced147e4767fd8c6`. **Účel podle kontraktu:** Stress × CGM scatter data.

**Implementace:** `routers.statistics.get_stress_cgm` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 1, max 30, výchozí `7` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [StressCGMPointResponse](../schema/StressCGMPointResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not garmin`
- `not cgm_list`

**Návaznosti:** `GarminRealtimeReading.stress.isnot`, `GarminRealtimeReading.timestamp.asc`, `StressCGMPointResponse`, `_cgm_radky_pro_statistiky`, `datetime.now`, `db.execute`, `garmin_result.scalars`, `garmin_result.scalars().all`, `pair_stress_with_cgm`, `select`, `select(GarminRealtimeReading).where`, `select(GarminRealtimeReading).where(GarminRealtimeReading.user_id == current_user.id, GarminRealtimeReading.timestamp >= since, GarminRealtimeReading.timestamp <= now, GarminRealtimeReading.stress.isnot(None)).order_by`, `timedelta`, `ts.isoformat`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-f3bfd57c8d5b5e92"></a>
## GET `/api/v1/statistics/meal-responses`

**ID:** `API-f3bfd57c8d5b5e92`. **Účel podle kontraktu:** Meal AUC responses (M151).

**Implementace:** `routers.statistics.get_meal_responses` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `30` | Neuveden samostatně ve schématu. |
| `clean_only` | query | ne | boolean; výchozí `false` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [MealResponseData](../schema/MealResponseData.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `clean_only`

**Návaznosti:** `MealEvent.deleted_at.is_`, `MealEvent.timestamp.desc`, `datetime.now`, `db.execute`, `query.order_by`, `query.where`, `result.scalars`, `result.scalars().all`, `select`, `select(MealResponse).join`, `select(MealResponse).join(MealEvent, MealResponse.meal_event_id == MealEvent.id).where`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Uložené odezvy účtu podle času zdrojového nesmazaného jídla, od nejnovějšího. days je délka posuvného období, clean_only ponechá pouze is_clean=True. Dolní mez včetně, horní now chybí. calculated_at neřídí období. Bez řádků[]. Čtení nic nezapisuje a neprovádí nový výpočet. [Výklad a příklady](../../technika/statistiky-jidla-api.md).


<a id="api-7eecd2038971fa4d"></a>
## GET `/api/v1/statistics/missed-bolus`

**ID:** `API-7eecd2038971fa4d`. **Účel podle kontraktu:** Missed bolus events (M151).

**Implementace:** `routers.statistics.get_missed_bolus` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [MissedBolusData](../schema/MissedBolusData.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MissedBolusEvent.timestamp.desc`, `datetime.now`, `db.execute`, `result.scalars`, `result.scalars().all`, `select`, `select(MissedBolusEvent).where`, `select(MissedBolusEvent).where(MissedBolusEvent.user_id == current_user.id, MissedBolusEvent.timestamp >= since).order_by`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Uložené nálezy účtu od now−days včetně, sestupně podle vlastního timestampu. Vrací i confirmed=True, nekontroluje zde smazání zdrojového jídla a nemá horní now. Bez řádků[]. GET nepotvrzuje nález ani neprovádí nový výpočet. [Výklad a příklady](../../technika/statistiky-jidla-api.md).


<a id="api-5c79be3152416b1d"></a>
## POST `/api/v1/statistics/recalculate-meals`

**ID:** `API-5c79be3152416b1d`. **Účel podle kontraktu:** Full historical meal calculation (M151).

**Implementace:** `routers.statistics.recalculate_meals` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 202 | Successful Response | `application/json`: typ schématem neurčen |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `background_tasks.add_task`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Bez těla a bez výběru období. Zařadí BackgroundTasks pro úplný historický přepočet účtu;202 se status=started není potvrzení dokončení. Zámek účtu přeskočí souběžný běh, ale nebrání novému přepočtu po dokončení. Chybu worker loguje; odpověď neobsahuje trvalý job ID ani výsledek. [Výklad a příklady](../../technika/statistiky-jidla-api.md).


<a id="api-1a1d9ec5c5ecd4fb"></a>
## GET `/api/v1/statistics/isf-estimates`

**ID:** `API-1a1d9ec5c5ecd4fb`. **Účel podle kontraktu:** ISF estimates per time block (M152).

**Implementace:** `routers.statistics.get_isf_estimates` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [ISFEstimateData](../schema/ISFEstimateData.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `ISFEstimate.calculated_at.desc`, `db.execute`, `result.scalars`, `result.scalars().all`, `select`, `select(ISFEstimate).where`, `select(ISFEstimate).where(ISFEstimate.user_id == current_user.id).order_by`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-ecd10f5f71b7abcc"></a>
## GET `/api/v1/statistics/bolus-timing`

**ID:** `API-ecd10f5f71b7abcc`. **Účel podle kontraktu:** Bolus timing aggregation (M152).

**Implementace:** `routers.statistics.get_bolus_timing` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `30` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [BolusTimingResponse](../schema/BolusTimingResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `BolusTimingResponse`, `MealEvent.deleted_at.is_`, `datetime.now`, `db.execute`, `pystats.mean`, `pystats.median`, `result.scalars`, `result.scalars().all`, `round`, `select`, `select(MealResponse).join`, `select(MealResponse).join(MealEvent, MealResponse.meal_event_id == MealEvent.id).where`, `sum`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Souhrn uložených odezev nesmazaných jídel účtu od now−days, bez horní now a bez omezení is_clean. total_meals není počet všech jídel; známá 0 znamená bolus ve stejném čase, null neznámý odstup. Průměr/medián jsou minuty na 1 místo nebo null. early:t<−5, late:t>15, optimal:−15<=t<=0; kategorie se překrývají a netvoří úplný rozklad. [Výklad a příklady](../../technika/statistiky-jidla-api.md).


<a id="api-96b0154d3c287b23"></a>
## GET `/api/v1/statistics/data-quality`

**ID:** `API-96b0154d3c287b23`. **Účel podle kontraktu:** Data quality warnings for export (M152).

**Implementace:** `routers.statistics.get_data_quality` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [DataQualityResponse](../schema/DataQualityResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `DataQualityResponse`, `InsulinDose.is_prime.is_`, `MealEvent.deleted_at.is_`, `datetime.now`, `db.execute`, `func.count`, `isf_result.scalar`, `meal_result.scalar`, `round`, `select`, `select(ISFEstimate).where`, `select(ISFEstimate).where(ISFEstimate.user_id == current_user.id).limit`, `select(func.count(InsulinDose.id)).where`, `select(func.count(MealEvent.id)).where`, `slow_result.scalar`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Tři podmínky: jakýkoli ISF bez kontroly stáří, počet nesmazaných jídel>=days/2, počet dlouhých dávek bez smazaných/prostřiků>=days/2. Čas od now−days, bez horní now. Výsledek round 100*(počet splněných podmínek)/3 na 1 místo. Varování o nezaznamenaném bazálu může nastat i při nenulovém počtu pod prahem. Čtení neprovádí klinické posouzení ani zápis. [Výklad a příklady](../../technika/statistiky-jidla-api.md).


<a id="api-9915f0cdeaae48e4"></a>
## POST `/api/v1/statistics/recalculate-isf`

**ID:** `API-9915f0cdeaae48e4`. **Účel podle kontraktu:** Background ISF calculation (M152).

**Implementace:** `routers.statistics.recalculate_isf` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 202 | Successful Response | `application/json`: typ schématem neurčen |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `background_tasks.add_task`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-47b4c605501772c7"></a>
## GET `/api/v1/statistics/hypo-risk`

**ID:** `API-47b4c605501772c7`. **Účel podle kontraktu:** Current Hypo Risk Score (M153).

**Implementace:** `routers.statistics.get_hypo_risk` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [HypoRiskScoreResponse](../schema/HypoRiskScoreResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `calculate_risk_score`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Bez parametrů období; vlastní skóre 0–100 a úrovně 30/50/70. CGM maximálně 60 řádků od−20min, vlastní priority a filtry viz výklad. IOB od−10min, legacy Garmin od−15min. Časy těchto dotazů nemají horní now. Prázdné podklady dávají 0/low a neznámé vstupy, nikoli důkaz nepřítomnosti rizika. GET nic neodesílá ani nezapisuje. [Souvislosti a meze](../../technika/statistiky-signaly-trendy.md).


<a id="api-b342bdfa7e89c01b"></a>
## GET `/api/v1/statistics/source-freshness`

**ID:** `API-b342bdfa7e89c01b`. **Účel podle kontraktu:** N4: čerstvost dat per zdroj (Garmin/Oura/… — rozšiřitelné).

**Implementace:** `routers.statistics.get_source_freshness` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [SourceFreshnessResponse](../schema/SourceFreshnessResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `fr is None`
- `not _wsr.is_watched(own)`
- `not _wsr.is_configured(connected, ever)`
- `key == 'oura' and stale and await _oura_token_dead(db, current_user.id)`

**Návaznosti:** `(now - last).total_seconds`, `SourceFreshness`, `SourceFreshnessResponse`, `_as_utc`, `_oura_token_dead`, `_wsr.all_sources`, `_wsr.is_configured`, `_wsr.is_watched`, `_wsr.user_wearable_sources`, `datetime.now`, `fr.anchor`, `last.isoformat`, `now.isoformat`, `out.append`, `ownership.get`, `round`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Registry a ownership určují vrácené zdroje. watchFalse se přeskočí před kotvou; configured až po ní. Health Connect zde bez čerstvostního pravidla. Garmin stale až nad 90min, Oura nad 48h, před round1; budoucí kotva má záporné stáří. Stavy ok/stale/never_arrived, configuredTrue. Oura reconnect hint závisí také na expiraci tokenu nad 6h. Chyba jedné kotvy není lokálně izolovaná. [Souvislosti a meze](../../technika/statistiky-signaly-trendy.md).


<a id="api-5e5c7f3323d6c516"></a>
## GET `/api/v1/statistics/night-hypo-pattern`

**ID:** `API-5e5c7f3323d6c516`. **Účel podle kontraktu:** Night hypo pattern (M249): večerní bolus → noční hypo, 14 dní.

**Implementace:** `routers.statistics.get_night_hypo_pattern` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** 14denní korelace: večerní rapid bolus (18–22h lokálně) → noční hypo
(<3.9 mmol/L, 22h–06h) do 3 h od bolusu. should_alert = počet dní
s tímto vzorcem >= 2. Priming dávky se filtrují přes amount >= 1.0
(backend nemá is_prime flag).

P-04 (2026-07): večerní/noční okna jedou v zóně UŽIVATELE z profilu
(fallback Europe/Prague) — pro pražského uživatele beze změny.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [NightHypoPatternResponse](../schema/NightHypoPatternResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not day_rapid`
- `not night_lows`
- `0 < diff_min <= 180`
- `matched`
- `matched`

**Návaznosti:** `(low_t - dose_t).total_seconds`, `(now_local - timedelta(days=15)).astimezone`, `InsulinDose.is_prime.is_`, `NightHypoPatternResponse`, `cgm_res.all`, `datetime.now`, `day.replace`, `db.execute`, `doses_res.all`, `now_local.astimezone`, `now_local.isoformat`, `nxt.replace`, `range`, `resolve_user_timezone`, `select`, `select(GlucoseReading.timestamp, GlucoseReading.value).where`, `select(InsulinDose.timestamp).where`, `t.astimezone`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Čtrnáct minulých večerů v pásmu profilu, rapid dávka>=1U bez smazání/prostřiku mezi 18–22, CGM<3.9 mezi 22–06 a0<odstup<=180min. Každý večer nejvýše jednou; should_alert od 2. Jediný nízký bod stačí, nejde o15minutovou epizodu. Bez podkladů 0/false. Čtení nic neodesílá. [Souvislosti a meze](../../technika/statistiky-signaly-trendy.md).


<a id="api-360d8b39d67cd52d"></a>
## GET `/api/v1/statistics/meal-dose-stats`

**ID:** `API-360d8b39d67cd52d`. **Účel podle kontraktu:** Sprint 12: průměrné dávkování per kategorie jídla.

**Implementace:** `routers.statistics.meal_dose_stats` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Aggreguje rapid insulin doses spárované s meal_events (Sprint 10 meal_event_id) v posledních ``days`` dnech a groupuje podle kategorie jídla z meals.category_id → meal_categories.name. Vrací avg/min/max dávku a počet jídel per kategorie.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 365, výchozí `30` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [MealDoseStatsResponse](../schema/MealDoseStatsResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `InsulinDose.is_prime.is_`, `MealCategory.name.label`, `MealDoseCategoryStat`, `MealDoseStatsResponse`, `MealEvent.deleted_at.is_`, `categories.append`, `datetime.now`, `db.execute`, `func.avg`, `func.avg(InsulinDose.amount).desc`, `func.avg(InsulinDose.amount).label`, `func.count`, `func.count(func.distinct(MealEvent.id)).label`, `func.distinct`, `func.max`, `func.max(InsulinDose.amount).label`, `func.min`, `func.min(InsulinDose.amount).label`, `func.sum`, `func.sum(InsulinDose.amount).label`, `round`, `rows_r.fetchall`, `select`, `select(MealCategory.name.label('category'), func.count(func.distinct(MealEvent.id)).label('meal_count'), func.avg(InsulinDose.amount).label('avg_dose'), func.min(InsulinDose.amount).label('min_dose'), func.max(InsulinDose.amount).label('max_dose'), func.sum(InsulinDose.amount).label('total_insulin')).select_from`, `select(MealCategory.name.label('category'), func.count(func.distinct(MealEvent.id)).label('meal_count'), func.avg(InsulinDose.amount).label('avg_dose'), func.min(InsulinDose.amount).label('min_dose'), func.max(InsulinDose.amount).label('max_dose'), func.sum(InsulinDose.amount).label('total_insulin')).select_from(MealEvent).join`, `select(MealCategory.name.label('category'), func.count(func.distinct(MealEvent.id)).label('meal_count'), func.avg(InsulinDose.amount).label('avg_dose'), func.min(InsulinDose.amount).label('min_dose'), func.max(InsulinDose.amount).label('max_dose'), func.sum(InsulinDose.amount).label('total_insulin')).select_from(MealEvent).join(InsulinDose, InsulinDose.meal_event_id == MealEvent.id).outerjoin`, `select(MealCategory.name.label('category'), func.count(func.distinct(MealEvent.id)).label('meal_count'), func.avg(InsulinDose.amount).label('avg_dose'), func.min(InsulinDose.amount).label('min_dose'), func.max(InsulinDose.amount).label('max_dose'), func.sum(InsulinDose.amount).label('total_insulin')).select_from(MealEvent).join(InsulinDose, InsulinDose.meal_event_id == MealEvent.id).outerjoin(Meal, MealEvent.meal_id == Meal.id).outerjoin`, `select(MealCategory.name.label('category'), func.count(func.distinct(MealEvent.id)).label('meal_count'), func.avg(InsulinDose.amount).label('avg_dose'), func.min(InsulinDose.amount).label('min_dose'), func.max(InsulinDose.amount).label('max_dose'), func.sum(InsulinDose.amount).label('total_insulin')).select_from(MealEvent).join(InsulinDose, InsulinDose.meal_event_id == MealEvent.id).outerjoin(Meal, MealEvent.meal_id == Meal.id).outerjoin(MealCategory, Meal.category_id == MealCategory.id).where`, `select(MealCategory.name.label('category'), func.count(func.distinct(MealEvent.id)).label('meal_count'), func.avg(InsulinDose.amount).label('avg_dose'), func.min(InsulinDose.amount).label('min_dose'), func.max(InsulinDose.amount).label('max_dose'), func.sum(InsulinDose.amount).label('total_insulin')).select_from(MealEvent).join(InsulinDose, InsulinDose.meal_event_id == MealEvent.id).outerjoin(Meal, MealEvent.meal_id == Meal.id).outerjoin(MealCategory, Meal.category_id == MealCategory.id).where(MealEvent.user_id == current_user.id, MealEvent.deleted_at.is_(None), MealEvent.timestamp >= cutoff, InsulinDose.insulin_type == 'rapid', InsulinDose.is_deleted == False, InsulinDose.is_prime.is_(False)).group_by`, `select(MealCategory.name.label('category'), func.count(func.distinct(MealEvent.id)).label('meal_count'), func.avg(InsulinDose.amount).label('avg_dose'), func.min(InsulinDose.amount).label('min_dose'), func.max(InsulinDose.amount).label('max_dose'), func.sum(InsulinDose.amount).label('total_insulin')).select_from(MealEvent).join(InsulinDose, InsulinDose.meal_event_id == MealEvent.id).outerjoin(Meal, MealEvent.meal_id == Meal.id).outerjoin(MealCategory, Meal.category_id == MealCategory.id).where(MealEvent.user_id == current_user.id, MealEvent.deleted_at.is_(None), MealEvent.timestamp >= cutoff, InsulinDose.insulin_type == 'rapid', InsulinDose.is_deleted == False, InsulinDose.is_prime.is_(False)).group_by(MealCategory.name).order_by`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Rychlé nesmazané dávky bez prostřiků výslovně navázané na nesmazaná jídla účtu od now−days. Období dle času jídla, bez horní now a bez samostatného času/vlastníka dávky. Kategorie z dnešního katalogu, nikoli snapshot. Počet různých jídel; avg/min/max přes jednotlivé dávky. NULL/prázdné názvy se přeloží až po GROUP BY na Ostatní, mohou se opakovat. Čísla na 1 místo, celkový součet zaokrouhlen po součtu. Prázdný seznam kategorií a nuly při absenci. [Výklad a příklady](../../technika/statistiky-jidla-api.md).


<a id="api-f0fe06763b65d17c"></a>
## GET `/api/v1/statistics/metric-trend`

**ID:** `API-f0fe06763b65d17c`. **Účel podle kontraktu:** M320: Dlouhodoby trend metriky z report snapshotu.

**Implementace:** `routers.statistics.get_metric_trend` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrati casovou radu jedne metriky z ulozenych report snapshotu (tabulka report_snapshots, plni se pri kazdem vygenerovani reportu, max 1 snapshot/den pro dane obdobi). `metric` prijima kratke nazvy (tir, titr, tbr1, tbr2, tar1, tar2, gmi, cv, mean, gri, adrr, tdd, tdd_kg, sensor) i prime JSONB klice (tir_pct...). Snapshoty bez dane metriky se preskakuji.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `metric` | query | ne | string; max. délka 30, výchozí `"tir"` | Neuveden samostatně ve schématu. |
| `months` | query | ne | integer; min 1, max 36, výchozí `12` | Neuveden samostatně ve schématu. |
| `period_days` | query | ne | integer; min 7, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [MetricTrendResponse](../schema/MetricTrendResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `key not in _METRIC_TREND_KEYS.values()`
- `isinstance(_val, (int, float))`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=400, detail=f"Neznama metrika '{metric}'. Povolene: {sorted(_METRIC_TREND_KEYS)}")`

**Návaznosti:** `(datetime.now(_user_tz) - timedelta(days=months * 30)).date`, `MetricTrendPoint`, `MetricTrendResponse`, `ReportSnapshot.generated_at.asc`, `_METRIC_TREND_KEYS.get`, `_METRIC_TREND_KEYS.values`, `_metodika_snimku`, `_metrics.get`, `datetime.now`, `db.execute`, `decrypt_json`, `metric.strip`, `metric.strip().lower`, `points.append`, `resolve_user_timezone`, `result.fetchall`, `select`, `select(ReportSnapshot.generated_at, ReportSnapshot.metrics).where`, `select(ReportSnapshot.generated_at, ReportSnapshot.metrics).where(ReportSnapshot.user_id == current_user.id, ReportSnapshot.period_days == period_days, ReportSnapshot.generated_at >= since).order_by`, `sorted`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Ověřený význam:** Normalizace 14 aliasů či přímých známých klíčů; neznámá metrika 400. Čte uložené reportové snímky účtu se shodným period_days od místního data now−months*30, bez horního data. Prázdná/chybějící metrika nevytváří bod, číselný text se nepřevádí, boolean projde jako 1/0. Metodika jednotlivého bodu a zlom 2026-10-02 vysvětlují nesrovnatelnost některých procent. GET snímky nepřepočítává. [Souvislosti a meze](../../technika/statistiky-signaly-trendy.md).


<a id="api-3c49f2c89abd184a"></a>
## GET `/api/v1/statistics/nutrition/day`

**ID:** `API-3c49f2c89abd184a`. **Účel podle kontraktu:** T2-B: denní souhrn výživy (rozsah Den).

**Implementace:** `routers.statistics.get_nutrition_day` v `backend/routers/statistics.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Součty kcal/sacharidů/bílkovin/tuků/vlákniny za kalendářní den v zóně pacienta ze snímků u zapsaných jídel. Neznámé ≠ 0: `known_count`, `unknown_count`, `is_complete`; `sum` jen ze známých (null když není známé nic).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `date` | query | ano | string; vzor ^\d{4}-\d{2}-\d{2}$ | Kalendářní den YYYY-MM-DD (zóna pacienta). |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [NutritionDayResponse](../schema/NutritionDayResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=422, detail='Neplatné datum (YYYY-MM-DD).')`

**Návaznosti:** `MealEvent.deleted_at.is_`, `NutrientDayTotal`, `NutritionDayResponse`, `_date.fromisoformat`, `datetime`, `day.isoformat`, `db.execute`, `end_local.astimezone`, `resolve_user_timezone`, `result.scalars`, `result.scalars().all`, `select`, `select(MealEvent).where`, `start_local.astimezone`, `summarize_day`, `summary['nutrients'].items`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.
