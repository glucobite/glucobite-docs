# API — meal_categories

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-06dfee5a5126907f"></a>
## GET `/api/v1/meal-categories/`

**ID:** `API-06dfee5a5126907f`. **Účel podle kontraktu:** Seznam kategorií.

**Implementace:** `routers.meal_categories.list_categories` v `backend/routers/meal_categories.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí všechny aktivní kategorie přihlášeného uživatele, seřazené dle sort_order.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | OK | `application/json`: pole: [MealCategoryRead](../schema/MealCategoryRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealCategoryRead.model_validate`, `service.list_active`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-2968dac43b003fe4"></a>
## POST `/api/v1/meal-categories/`

**ID:** `API-2968dac43b003fe4`. **Účel podle kontraktu:** Vytvořit kategorii.

**Implementace:** `routers.meal_categories.create_category` v `backend/routers/meal_categories.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vytvoří novou kategorii jídel. Jméno musí být unikátní pro daného uživatele.

**Tělo:** povinné.
- `application/json`: [MealCategoryCreate](../schema/MealCategoryCreate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Kategorie vytvořena | `application/json`: [MealCategoryRead](../schema/MealCategoryRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 409 | Kategorie s tímto jménem již existuje | bez popsaného schématu těla |
| 422 | Validační chyba | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealCategoryRead.model_validate`, `service.create`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-f990986153289f8e"></a>
## PUT `/api/v1/meal-categories/{category_id}`

**ID:** `API-f990986153289f8e`. **Účel podle kontraktu:** Upravit kategorii.

**Implementace:** `routers.meal_categories.update_category` v `backend/routers/meal_categories.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Aktualizuje jméno, barvu, ikonu nebo pořadí kategorie.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `category_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [MealCategoryUpdate](../schema/MealCategoryUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Kategorie aktualizována | `application/json`: [MealCategoryRead](../schema/MealCategoryRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Kategorie nenalezena | bez popsaného schématu těla |
| 409 | Jméno již existuje | bez popsaného schématu těla |
| 422 | Validační chyba | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealCategoryRead.model_validate`, `service.update`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-b487bed4422a5f49"></a>
## DELETE `/api/v1/meal-categories/{category_id}`

**ID:** `API-b487bed4422a5f49`. **Účel podle kontraktu:** Smazat kategorii.

**Implementace:** `routers.meal_categories.delete_category` v `backend/routers/meal_categories.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Soft delete — nastaví is_active=False. Jídla v kategorii nejsou smazána.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `category_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Smazáno | bez popsaného schématu těla |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Kategorie nenalezena | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `service.delete`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

