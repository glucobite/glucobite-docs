# API — health_connect

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-5900a6d58860b30c"></a>
## POST `/api/v1/health-connect/daily`

**ID:** `API-5900a6d58860b30c`. **Účel podle kontraktu:** Save daily Health Connect summary.

**Implementace:** `routers.health_connect.save_daily` v `backend/routers/health_connect.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Upsert daily HC data for the given date. Called by Flutter after HC fetch.

**Tělo:** povinné.
- `application/json`: [HealthConnectDailyCreate](../schema/HealthConnectDailyCreate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not any(payload.get(pole) is not None for pole in HC_DAILY_METRIKY)` → 200 `{"status": "empty", "date": …}` bez zápisu; současný kód repozitáře (N19), [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md). [Výklad](../../technika/health-connect-ingest-cas.md#prazdny-den).
- jinak upsert a 200 `{"status": "saved", "date": …}`.

**Návaznosti:** `data.model_dump`, `date_type.fromisoformat`, `datetime.now`, `db.commit`, `db.execute`, `func.coalesce`, `pg_insert`, `pg_insert(HealthConnectDaily).values`, `stmt.on_conflict_do_update`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-d815ec48b161975f"></a>
## GET `/api/v1/health-connect/daily/{date}`

**ID:** `API-d815ec48b161975f`. **Účel podle kontraktu:** Get HC data for a specific date.

**Implementace:** `routers.health_connect.get_daily` v `backend/routers/health_connect.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `date` | path | ano | string | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [HealthConnectDailyResponse](../schema/HealthConnectDailyResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not record`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=404, detail='No HC data for this date')`

**Návaznosti:** `HealthConnectDailyResponse`, `date_type.fromisoformat`, `db.execute`, `record.date.isoformat`, `record.updated_at.isoformat`, `result.scalar_one_or_none`, `select`, `select(HealthConnectDaily).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-c8563ebcc6c242bc"></a>
## GET `/api/v1/health-connect/daily`

**ID:** `API-c8563ebcc6c242bc`. **Účel podle kontraktu:** Get HC history (last N days).

**Implementace:** `routers.health_connect.get_daily_history` v `backend/routers/health_connect.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 1, max 365, výchozí `30` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [HealthConnectDailyResponse](../schema/HealthConnectDailyResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `HealthConnectDaily.date.desc`, `HealthConnectDailyResponse`, `db.execute`, `r.date.isoformat`, `r.updated_at.isoformat`, `resolve_user_timezone`, `result.scalars`, `result.scalars().all`, `select`, `select(HealthConnectDaily).where`, `select(HealthConnectDaily).where(HealthConnectDaily.user_id == current_user.id, HealthConnectDaily.date >= since).order_by`, `timedelta`, `today_prague`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-a0f1fe56432e31a3"></a>
## POST `/api/v1/health-connect/heart-rate-batch`

**ID:** `API-a0f1fe56432e31a3`. **Účel podle kontraktu:** Save HR timeline points from Health Connect.

**Implementace:** `routers.health_connect.save_hr_batch` v `backend/routers/health_connect.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** povinné.
- `application/json`: [HRBatchCreate](../schema/HRBatchCreate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `total == 0`
- `dedup_stats.conflicts`

**Návaznosti:** `db.commit`, `db.execute`, `dedup_hr_points`, `dedup_stats.as_dict`, `logger.warning`, `pg_insert`, `pg_insert(HealthConnectHRReading).values`, `pg_insert(HealthConnectHRReading).values(rows).on_conflict_do_nothing`, `pg_insert(HealthConnectHRReading).values(rows).on_conflict_do_nothing(index_elements=['user_id', 'timestamp']).returning`, `result.fetchall`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-eebb4b26dff2657e"></a>
## GET `/api/v1/health-connect/heart-rate`

**ID:** `API-eebb4b26dff2657e`. **Účel podle kontraktu:** Get HR timeline (last N hours).

**Implementace:** `routers.health_connect.get_hr_timeline` v `backend/routers/health_connect.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `hours` | query | ne | integer; min 1, max 168, výchozí `24` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [HRPointResponse](../schema/HRPointResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `HRPointResponse`, `HealthConnectHRReading.timestamp.asc`, `datetime.now`, `db.execute`, `r.timestamp.isoformat`, `result.scalars`, `result.scalars().all`, `select`, `select(HealthConnectHRReading).where`, `select(HealthConnectHRReading).where(HealthConnectHRReading.user_id == current_user.id, HealthConnectHRReading.timestamp >= since).order_by`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

[Přesný ingest kontrakt](../../technika/health-connect-ingest-cas.md) vysvětluje COALESCE null, přesný timestamp, in-batch prioritu a DB DO NOTHING. Počet řádků není důkaz pravidelné minutové kadence.
