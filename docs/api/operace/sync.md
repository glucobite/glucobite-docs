# API — sync

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-f2afb17840530979"></a>
## POST `/api/v1/sync/push/`

**ID:** `API-f2afb17840530979`. **Účel podle kontraktu:** Bulk sync push.

**Implementace:** `routers.sync.sync_push` v `backend/routers/sync.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Push meal events, glucose readings, and insulin doses from mobile app. Idempotent — duplicates are counted but not rejected.

**Tělo:** povinné.
- `application/json`: [SyncPushRequest](../schema/SyncPushRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [SyncPushResponse](../schema/SyncPushResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `SyncPushResponse`, `service.push`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-c291a272f0b8b0e9"></a>
## POST `/api/v1/sync/admin/link-doses`

**ID:** `API-c291a272f0b8b0e9`. **Účel podle kontraktu:** Sprint 9 FIX-1: backfill insulin_doses.meal_event_id.

**Implementace:** `routers.sync.admin_link_doses` v `backend/routers/sync.py`. **Ve schématu:** ano.

**Přístup:** get_current_user; require_admin.

**Deklarovaný popis:** Retroactively pair existing rapid insulin doses with the closest unpaired meal_event (±30 min). Safe to run repeatedly — already-linked doses are skipped. Returns counters.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `limit` | query | ne | integer; min 1, max 5000, výchozí `500` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: object |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `service.backfill_dose_meal_links`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-04efb656254e1f60"></a>
## GET `/api/v1/sync/pull/`

**ID:** `API-04efb656254e1f60`. **Účel podle kontraktu:** Aggregated sync pull.

**Implementace:** `routers.sync.sync_pull` v `backend/routers/sync.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Pull all entity changes since timestamp. Returns meal events, glucose readings, insulin doses.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `since` | query | ne | string (date-time) nebo null | ISO8601 timestamp |
| `limit` | query | ne | integer; min 1, max 2000, výchozí `500` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [SyncPullResponse](../schema/SyncPullResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `GlucoseReadingRead.model_validate`, `InsulinDoseRead.model_validate`, `MealEventRead.model_validate`, `SyncPullResponse`, `service.pull`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-008f57539faee90e"></a>
## GET `/api/v1/sync/pull/v2`

**ID:** `API-008f57539faee90e`. **Účel podle kontraktu:** GB-012 change feed pull (v2).

**Implementace:** `routers.sync.sync_pull_v2` v `backend/routers/sync.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Change-time pull ordered by (updated_at, id), INCLUDING tombstones (is_deleted / deleted_at). Omit `cursor` for the first pull; then pass back the last `next_cursor`. Keep pulling while `has_more` is true. Persist `next_cursor` only after a page is fully processed — pages are idempotent. Guarantees 'new phone = same data' (edits/deletes/late offline all propagate). The legacy /pull/ endpoint is unchanged. M3-003: opt-in `streams` (comma-separated) adds blood_pressure, hba1c_readings, weight_readings and rescue_events. Streams that are NOT requested are neither served nor advanced in the cursor, so an older client can never 'consume' history a newer build still needs.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `cursor` | query | ne | string nebo null | Opaque base64url cursor from prior pull |
| `limit` | query | ne | integer; min 1, max 2000, výchozí `500` | Per-stream page size |
| `streams` | query | ne | string nebo null | Opt-in extra streams, comma-separated: blood_pressure, hba1c_readings, weight_readings, rescue_events. The 3 core streams (meal_events, glucose_readings, insulin_doses) are always included. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [SyncChangeFeedResponse](../schema/SyncChangeFeedResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail=str(exc))`

**Návaznosti:** `GlucoseReadingRead.model_validate`, `InsulinDoseRead.model_validate`, `MealEventRead.model_validate`, `SyncBloodPressureChange.model_validate`, `SyncChangeFeedResponse`, `SyncHealthReadingChange.model_validate`, `SyncRescueEventChange.model_validate`, `SyncService.parse_change_streams`, `result.get`, `service.pull_change_feed`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.


[Význam všech čtyř operací](../sync.md) doplňuje exportovaný kontrakt a opravuje historické popisky řazení: dnešní V2 používá transakční pozici a pořadí zápisu. Exportovaný popis sám není autoritou pro algoritmus.
