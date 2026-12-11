# API — glucose

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-f93800cd98a42bb2"></a>
## POST `/api/v1/glucose/readings/`

**ID:** `API-f93800cd98a42bb2`. **Účel podle kontraktu:** Batch create glucose readings.

**Implementace:** `routers.glucose.create_readings_batch` v `backend/routers/glucose.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Accept batch of glucose readings with idempotency. Max 1440 per request. Invalid items are rejected one by one in rejected_items (code, permanent) — the rest of the batch is stored (PA-P1 / O138 B).

**Tělo:** povinné.
- `application/json`: [GlucoseReadingsBatchCreate](../schema/GlucoseReadingsBatchCreate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Successful Response | `application/json`: [GlucoseReadingsBatchResponse](../schema/GlucoseReadingsBatchResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `GlucoseReadingsBatchResponse`, `service.prijmi_z_mobilu`, `sum`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-d61a55eada92b8bf"></a>
## GET `/api/v1/glucose/readings/`

**ID:** `API-d61a55eada92b8bf`. **Účel podle kontraktu:** List glucose readings.

**Implementace:** `routers.glucose.list_readings` v `backend/routers/glucose.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Get glucose readings since timestamp. Cursor-based pagination.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `since` | query | ne | string (date-time) nebo null | ISO8601 timestamp |
| `limit` | query | ne | integer; min 1, max 1440, výchozí `1440` | Neuveden samostatně ve schématu. |
| `newest_first` | query | ne | boolean; výchozí `false` | AUDIT-FIX 2026-06: vrátí NEJNOVĚJŠÍCH `limit` záznamů (DESC). Pro dashboard graf, ať appka dostane recent data, ne nejstarší. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [CursorResponse](../schema/CursorResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `CursorResponse`, `GlucoseReadingRead.model_validate`, `datetime.now`, `service.list_since`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.


[Úplný význam obou operací](../glucose.md) doplňuje tento exportovaný kontrakt: dílčí odmítnutí, idempotenci, transakce, klientské použití a skutečnost, že `next_cursor` je vždy `null`.

## Ruční mutace doložené ze zdroje

Následující dvě registrace byly přečteny přímo v routeru i jeho montáži. Nejde o nový generovaný export OpenAPI ani o vykonaný HTTP test.

<a id="api-d0b4d2e1b76b8d46"></a>
### PATCH `/api/v1/glucose/readings/manual/{klic}`

**ID:** `API-d0b4d2e1b76b8d46`. Handler `update_manual_reading` používá `get_current_user` a `GlucoseService`. Povinný klíč má délku 1–36 a vyhledává se společně s účtem.

Tělo `ManualGlucoseUpdate` může změnit hodnotu a čas. Úspěch vrací 200 s `GlucoseReadingRead`; výslovné větve jsou 404 `reading_not_found`, 403 `not_manual` a 409 `reading_deleted`.

[Úplný výklad validace, auditu a opakování](../../technika/rucni-glykemie-server.md) · [Funkční reference](../../reference/backend/rucni-glykemie-uprava-smazani.md).

<a id="api-a72e258bbe11e2b5"></a>
### DELETE `/api/v1/glucose/readings/manual/{klic}`

**ID:** `API-a72e258bbe11e2b5`. Handler `delete_manual_reading` používá `get_current_user` a `GlucoseService`. Povinný klíč má délku 1–36 a vyhledává se společně s účtem.

Úspěch vrací 204 bez JSON, včetně již smazaného ručního řádku. Výslovné chybové větve jsou 404 `reading_not_found` a 403 `not_manual`; služba provádí soft delete.

[Úplný výklad validace, auditu a opakování](../../technika/rucni-glykemie-server.md) · [Funkční reference](../../reference/backend/rucni-glykemie-uprava-smazani.md).


