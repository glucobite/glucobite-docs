# API — pens

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-62d56fdf885d961b"></a>
## GET `/api/v1/pens/subtypes`

**ID:** `API-62d56fdf885d961b`. **Účel podle kontraktu:** M236b: Seznam per-pero IOB subtype mapování.

**Implementace:** `routers.pens.get_pen_subtypes` v `backend/routers/pens.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí všechna mapování insulin_name → subtype pro aktuálního uživatele.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [PenSubtypeResponse](../schema/PenSubtypeResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `PenSubtypeResponse`, `db.execute`, `result.scalars`, `result.scalars().all`, `select`, `select(InsulinPenSubtype).where`, `select(InsulinPenSubtype).where(InsulinPenSubtype.user_id == current_user.id).order_by`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-9308584e8ed84e12"></a>
## PUT `/api/v1/pens/subtypes/{insulin_name}`

**ID:** `API-9308584e8ed84e12`. **Účel podle kontraktu:** M236b: Upsert per-pero IOB subtype.

**Implementace:** `routers.pens.upsert_pen_subtype` v `backend/routers/pens.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vytvoří nebo aktualizuje mapování insulin_name → subtype.
Normalizuje aliasy (aspart→novorapid, lispro→humalog, glulisine→apidra).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `insulin_name` | path | ano | string; max. délka 200 | Název pera z insulin_doses.insulin_name |

**Tělo:** povinné.
- `application/json`: [PenSubtypeRequest](../schema/PenSubtypeRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [PenSubtypeResponse](../schema/PenSubtypeResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `row is None`

**Návaznosti:** `InsulinPenSubtype`, `PenSubtypeResponse`, `_SUBTYPE_CANONICAL.get`, `datetime.now`, `db.add`, `db.commit`, `db.execute`, `db.refresh`, `existing_result.scalar_one_or_none`, `logger.info`, `select`, `select(InsulinPenSubtype).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-799853615a75d04f"></a>
## DELETE `/api/v1/pens/subtypes/{insulin_name}`

**ID:** `API-799853615a75d04f`. **Účel podle kontraktu:** M236b: Smazat per-pero IOB subtype mapování.

**Implementace:** `routers.pens.delete_pen_subtype` v `backend/routers/pens.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Smaže mapování insulin_name → subtype. IOB poté použije auto-detekci.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `insulin_name` | path | ano | string; max. délka 200 | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Successful Response | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `db.commit`, `db.execute`, `delete`, `delete(InsulinPenSubtype).where`, `logger.info`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

