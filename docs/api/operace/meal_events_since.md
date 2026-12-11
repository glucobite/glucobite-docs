# API — meal_events_since

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-9984dcb128a93847"></a>
## GET `/api/v1/meal-events/since`

**ID:** `API-9984dcb128a93847`. **Účel podle kontraktu:** List meal events since timestamp.

**Implementace:** `routers.meal_events_since.list_since` v `backend/routers/meal_events_since.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Returns meal events created or updated after the given timestamp. Used by mobile sync engine for incremental pull.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `timestamp` | query | ano | string (date-time) | ISO8601 timestamp — returns events after this time |
| `limit` | query | ne | integer; min 1, max 2000, výchozí `500` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealEvent.updated_at.asc`, `datetime.now`, `datetime.now(timezone.utc).isoformat`, `db.execute`, `e.timestamp.isoformat`, `items.append`, `result.scalars`, `result.scalars().all`, `select`, `select(MealEvent).where`, `select(MealEvent).where(MealEvent.user_id == current_user.id, MealEvent.updated_at >= timestamp).order_by`, `select(MealEvent).where(MealEvent.user_id == current_user.id, MealEvent.updated_at >= timestamp).order_by(MealEvent.updated_at.asc()).limit`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

