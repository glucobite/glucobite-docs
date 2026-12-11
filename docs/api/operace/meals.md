# API — meals

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-886812bce2c09b42"></a>
## GET `/api/v1/meals/favorites`

**ID:** `API-886812bce2c09b42`. **Účel podle kontraktu:** Oblíbená jídla.

**Implementace:** `routers.meals.get_favorites` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí všechna jídla označená jako oblíbená (is_favorite=True).

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | OK | `application/json`: pole: [MealRead](../schema/MealRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealRead.model_validate`, `service.get_favorites`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-d4d12288fad25b6c"></a>
## GET `/api/v1/meals/recent`

**ID:** `API-d4d12288fad25b6c`. **Účel podle kontraktu:** Naposledy použitá jídla.

**Implementace:** `routers.meals.get_recent` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí až 8 unikátních jídel použitých v posledních 30 dnech, seřazených od nejnovějšího.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | OK | `application/json`: pole: [MealRead](../schema/MealRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealRead.model_validate`, `service.get_recent`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-03b444de55abdbb6"></a>
## GET `/api/v1/meals/stats`

**ID:** `API-03b444de55abdbb6`. **Účel podle kontraktu:** M289: MIDI stats per meal (for catalog UI).

**Implementace:** `routers.meals.meal_stats` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Return occurrence count, MIDI confidence, success rate per meal.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: object |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not meals_list`
- `row.meal_id`
- `not row.meal_id`
- `boluses`
- `len(doses) >= 5`
- `len(doses) >= 3`
- `_declared is None`
- `_declared and _pizza_detected`

**Návaznosti:** `a.get`, `db.execute`, `func.count`, `func.count(MealProtocol.id).filter`, `func.count(MealProtocol.id).filter(MealProtocol.outcome_evaluated == True).label`, `func.count(MealProtocol.id).filter(MealProtocol.outcome_evaluated == True, MealProtocol.success == True).label`, `func.count(MealProtocol.id).filter(MealProtocol.success == True).label`, `func.count(MealProtocol.id).label`, `func.max`, `func.max(MealProtocol.created_at).label`, `meals_r.fetchall`, `midi_doses.get`, `midi_doses.setdefault`, `midi_doses.setdefault(row.meal_id, []).append`, `midi_r.fetchall`, `pizza_r.fetchall`, `proto_map.get`, `proto_r.fetchall`, `pystats.mean`, `result.append`, `round`, `row.last_eaten.date`, `row.last_eaten.date().isoformat`, `select`, `select(Meal.id, Meal.name, Meal.carbs_grams, Meal.second_rise_declared, Meal.second_rise_delay_min, Meal.second_rise_source).where`, `select(MealProtocol.meal_id).where`, `select(MealProtocol.meal_id, MealProtocol.actions).where`, `select(MealProtocol.meal_id, func.count(MealProtocol.id).label('total'), func.count(MealProtocol.id).filter(MealProtocol.success == True).label('successful'), func.count(MealProtocol.id).filter(MealProtocol.outcome_evaluated == True).label('evaluated'), func.count(MealProtocol.id).filter(MealProtocol.outcome_evaluated == True, MealProtocol.success == True).label('successful_evaluated'), func.max(MealProtocol.created_at).label('last_eaten')).where`, `select(MealProtocol.meal_id, func.count(MealProtocol.id).label('total'), func.count(MealProtocol.id).filter(MealProtocol.success == True).label('successful'), func.count(MealProtocol.id).filter(MealProtocol.outcome_evaluated == True).label('evaluated'), func.count(MealProtocol.id).filter(MealProtocol.outcome_evaluated == True, MealProtocol.success == True).label('successful_evaluated'), func.max(MealProtocol.created_at).label('last_eaten')).where(MealProtocol.user_id == current_user.id).group_by`, `stats.get`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-1b3316bc98bbb2bd"></a>
## GET `/api/v1/meals/search`

**ID:** `API-1b3316bc98bbb2bd`. **Účel podle kontraktu:** Hledat jídla.

**Implementace:** `routers.meals.search_meals` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vyhledá jídla podle jména nebo aliasu. Minimálně 2 znaky, diakritika ignorována.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `q` | query | ano | string; min. délka 2 | Hledaný výraz (min 2 znaky) |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Výsledky hledání | `application/json`: pole: [MealRead](../schema/MealRead.md) |
| 400 | Hledaný výraz je příliš krátký (min 2 znaky) | bez popsaného schématu těla |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealRead.model_validate`, `service.search`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-28fcba095228b942"></a>
## POST `/api/v1/meals/import`

**ID:** `API-28fcba095228b942`. **Účel podle kontraktu:** Import katalogu jídel z JSON (formát v1).

**Implementace:** `routers.meals.import_meal_catalog` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Tělo = soubor ve formátu `glucobite-meal-catalog` verze 1 (docs/tester1/FORMAT-KATALOG-JSON.md). Max 500 položek a 1 MiB. Výsledek PO POLOŽKÁCH: `created` / `skipped_duplicate` / `filled` / `rejected` + `reason_code` a český `reason`. Duplicity podle názvu (bez ohledu na velikost písmen) se přeskočí; `fill_empty=<index>` (opakovatelné) u vybraných duplicit doplní JEN prázdná pole, když sedí porce. `dry_run=true` nic nezapíše. Položky nesou `source='import'`, s `source=ai` (U5-1: návrh AI asistenta v telefonu) `source='ai'`; obálka formátu v1 je v obou případech stejná. Fotky se neimportují.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `dry_run` | query | ne | boolean; výchozí `false` | Jen vyhodnotit, nic nezapsat. |
| `fill_empty` | query | ne | pole: integer; výchozí `[]` | Indexy položek (od 0), u kterých se u duplicity doplní jen prázdná pole. |
| `source` | query | ne | string; `import` nebo `ai`; výchozí `import` | Původ pouze nových položek, U5-1. |

**Tělo:** povinné.
- `application/json`: object

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Zpracováno (výsledek po položkách) | `application/json`: [MealImportResponse](../schema/MealImportResponse.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 413 | Soubor je větší než 1 MiB | bez popsaného schématu těla |
| 422 | Soubor jako celek neodpovídá formátu (verze, obálka, > 500 položek) | bez popsaného schématu těla |
| 429 | Příliš mnoho importů za sebou | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `len(fill_empty) > catalog_rules.MAX_ITEMS`

**Přímo vyvolané výjimky:**
- `_import_error(status.HTTP_422_UNPROCESSABLE_ENTITY, 'json_invalid', 'Soubor není platný JSON (UTF-8).')`
- `_import_error(status.HTTP_422_UNPROCESSABLE_ENTITY, 'too_many_items', f'Parametr fill_empty smí mít nejvýš {catalog_rules.MAX_ITEMS} hodnot.')`
- `_import_error(status.HTTP_422_UNPROCESSABLE_ENTITY, e.code, e.message)`

**Návaznosti:** `_import_error`, `_read_body_capped`, `catalog_rules.validate_envelope`, `json.loads`, `meal_catalog_io.import_catalog`, `rate_limit._check`, `raw.decode`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.


**Aktualizace kontraktu U5-1:** doplněno z původní deklarace 11. října 2026; [význam a stav vydání](../../technika/zmeny-u5-katalog.md). Nejde o nové nasazení ani úplný opakovaný export serveru.

<a id="api-0cdffed7516be952"></a>
## GET `/api/v1/meals/export`

**ID:** `API-0cdffed7516be952`. **Účel podle kontraktu:** Export katalogu jídel do JSON (formát v1).

**Implementace:** `routers.meals.export_meal_catalog` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Všechna aktivní jídla ve stejném formátu jako import (`glucobite-meal-catalog` v1), bez fotek a interních id. Neznámé hodnoty = null.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | OK | `application/json`: [MealCatalogFileV1](../schema/MealCatalogFileV1.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealRepository`, `MealRepository(db).list_all_active`, `meal_catalog_io.build_export`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-452d5f0890c72aa9"></a>
## GET `/api/v1/meals/`

**ID:** `API-452d5f0890c72aa9`. **Účel podle kontraktu:** Seznam jídel.

**Implementace:** `routers.meals.list_meals` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Stránkovaný seznam aktivních jídel. Filtrovat lze dle category_id a is_favorite.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `page` | query | ne | integer; min 1, výchozí `1` | Neuveden samostatně ve schématu. |
| `page_size` | query | ne | integer; min 1, max 100, výchozí `20` | Neuveden samostatně ve schématu. |
| `category_id` | query | ne | integer; větší než 0 nebo null | Neuveden samostatně ve schématu. |
| `is_favorite` | query | ne | boolean nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | OK | `application/json`: [PaginatedResponse_MealRead_](../schema/PaginatedResponse_MealRead_.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealRead.model_validate`, `PaginatedResponse.build`, `service.list_active`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-248b0cc1853eff9e"></a>
## POST `/api/v1/meals/`

**ID:** `API-248b0cc1853eff9e`. **Účel podle kontraktu:** Vytvořit jídlo.

**Implementace:** `routers.meals.create_meal` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Přidá nové jídlo do katalogu. Klíč (key) musí být unikátní a ve formátu ^[a-z0-9_]+$.

**Tělo:** povinné.
- `application/json`: [MealCreate](../schema/MealCreate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Jídlo vytvořeno | `application/json`: [MealRead](../schema/MealRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 409 | Jídlo s tímto klíčem již existuje | bez popsaného schématu těla |
| 422 | Validační chyba | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealRead.model_validate`, `service.create`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-f56149904e8e335e"></a>
## GET `/api/v1/meals/{meal_id}`

**ID:** `API-f56149904e8e335e`. **Účel podle kontraktu:** Detail jídla.

**Implementace:** `routers.meals.get_meal` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí detail jednoho jídla podle ID.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `meal_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | OK | `application/json`: [MealRead](../schema/MealRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Jídlo nenalezeno | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealRead.model_validate`, `service.get_or_404`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-acd0a9cfb0aeff49"></a>
## PUT `/api/v1/meals/{meal_id}`

**ID:** `API-acd0a9cfb0aeff49`. **Účel podle kontraktu:** Upravit jídlo.

**Implementace:** `routers.meals.update_meal` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Aktualizuje název, kategorii, porci nebo poznámku jídla. U5-1: `source='manual'` = člověk vědomě potvrdil / upravil makroživiny položky navržené AI (`source='ai'` → `manual`, štítek AI zmizí); u jiného původu se nic nemění. Vynechané pole = beze změny.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `meal_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [MealUpdate](../schema/MealUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Jídlo aktualizováno | `application/json`: [MealRead](../schema/MealRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Jídlo nenalezeno | bez popsaného schématu těla |
| 422 | Validační chyba | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealRead.model_validate`, `service.update`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.


**Aktualizace kontraktu U5-1:** doplněno z původní deklarace 11. října 2026; [význam a stav vydání](../../technika/zmeny-u5-katalog.md). Nejde o nové nasazení ani úplný opakovaný export serveru.

<a id="api-2255a8c1cf49dd8a"></a>
## DELETE `/api/v1/meals/{meal_id}`

**ID:** `API-2255a8c1cf49dd8a`. **Účel podle kontraktu:** Smazat jídlo.

**Implementace:** `routers.meals.delete_meal` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Soft delete — nastaví is_active=False. Historické meal events nejsou ovlivněny.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `meal_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Smazáno | bez popsaného schématu těla |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Jídlo nenalezeno | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `service.delete`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-f88a5b21d0eea36d"></a>
## POST `/api/v1/meals/{meal_id}/photo`

**ID:** `API-f88a5b21d0eea36d`. **Účel podle kontraktu:** Nahrát fotku položky katalogu.

**Implementace:** `routers.meals.upload_catalog_photo` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Nahraje fotku k jídlu v katalogu (multipart/form-data, pole `file`). Server ověří magic bytes (JPEG/PNG/WebP), zmenší (max 1024 px), uloží jako šifrovaný WebP do upload_dir/{user_id}/meals/{meal_id}.webp a nastaví photo_path. Max 10 MB. Za flagem enable_photo_upload (jinak 503).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `meal_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `multipart/form-data`: [Body_upload_catalog_photo_api_v1_meals__meal_id__photo_post](../schema/Body_upload_catalog_photo_api_v1_meals__meal_id__photo_post.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Fotka uložena | `application/json`: [MealRead](../schema/MealRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Jídlo nenalezeno (nebo není tvoje) | bez popsaného schématu těla |
| 413 | Fotka je příliš velká (max 10 MB) | bez popsaného schématu těla |
| 415 | Nepodporovaný / poškozený obrázek | bez popsaného schématu těla |
| 503 | Nahrávání fotek je vypnuté / úložiště teď nejde (zkus znovu) | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `len(raw) > _MAX_PHOTO_BYTES`
- `not raw`
- `not is_photo_image(raw)`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_413_REQUEST_ENTITY_TOO_LARGE, detail='Fotka je příliš velká (max 10 MB).')`
- `HTTPException(status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, detail='Nepodporovaný nebo poškozený obrázek.')`
- `HTTPException(status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, detail='Nepodporovaný typ souboru (povoleno: JPEG, PNG, WebP).')`
- `HTTPException(status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, detail='Prázdný soubor.')`
- `HTTPException(status_code=status.HTTP_503_SERVICE_UNAVAILABLE, detail='Fotku se teď nepodařilo uložit, zkuste to později.')`

**Návaznosti:** `MealRead.model_validate`, `_require_photo_upload_enabled`, `asyncio.to_thread`, `file.read`, `is_photo_image`, `logger.error`, `logger.warning`, `service.get_or_404`, `service.set_photo_path`, `type`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-8e6105f286a30de6"></a>
## GET `/api/v1/meals/{meal_id}/photo`

**ID:** `API-8e6105f286a30de6`. **Účel podle kontraktu:** Stáhnout fotku položky katalogu.

**Implementace:** `routers.meals.get_catalog_photo` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí WebP fotku jídla z katalogu (user-scoped). 404 když fotka není nebo jídlo není tvoje. Za flagem enable_photo_upload (jinak 503).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `meal_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | WebP fotka | `application/json`: typ schématem neurčen; `image/webp`: typ schématem neurčen |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Fotka / jídlo nenalezeno | bez popsaného schématu těla |
| 503 | Nahrávání fotek je vypnuté | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not meal.photo_path`
- `not os.path.exists(abs_path)`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail='K tomuto jídlu není fotka.')`
- `HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail='Soubor fotky nenalezen.')`

**Návaznosti:** `Response`, `_require_photo_upload_enabled`, `asyncio.to_thread`, `os.path.exists`, `service.get_or_404`, `storage_service.get_catalog_photo_path`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-8d2335e8ae3c3499"></a>
## DELETE `/api/v1/meals/{meal_id}/photo`

**ID:** `API-8d2335e8ae3c3499`. **Účel podle kontraktu:** Odebrat fotku položky katalogu.

**Implementace:** `routers.meals.delete_catalog_photo` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Smaže fotku jídla z katalogu (soubor + photo_path=NULL). Idempotentní: jídlo bez fotky vrátí také 204. Jídlo samotné zůstává. Za flagem enable_photo_upload (jinak 503).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `meal_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Fotka odebrána (nebo už nebyla) | bez popsaného schématu těla |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Jídlo nenalezeno (nebo není tvoje) | bez popsaného schématu těla |
| 503 | Nahrávání fotek je vypnuté | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `_require_photo_upload_enabled`, `asyncio.to_thread`, `service.get_or_404`, `service.set_photo_path`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-5f6a0bf9ec3e6433"></a>
## GET `/api/v1/meals/{meal_id}/delayed-absorption`

**ID:** `API-5f6a0bf9ec3e6433`. **Účel podle kontraktu:** Pizza efekt u jídla — co appka naměřila + co řekl uživatel.

**Implementace:** `routers.meals.get_meal_delayed_absorption` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Sladěný pohled: výsledek (`detected`, `suggested_notification_delay_min`, `source`, `status`), samostatně `declared` a `measured`, a `transparency` s tím, kolik dat automatické detekci ještě chybí.

`portions` (volitelné, 2026-09-22) = KOLIK toho pacient snědl. Když se pošle, vrátí se `avg_second_dose` PŘEPOČTENÝ na tuhle porci a `second_dose_basis='scaled_to_portion'` — stejným výpočtem, jaký dělá `/bolus-calculator/suggest`. Bez něj se chová přesně jako dřív (`unscaled_no_portion_context`). Slouží připomínce pizza efektu, když uživatel po naplánování změní porci.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `meal_id` | path | ano | integer | Neuveden samostatně ve schématu. |
| `portions` | query | ne | number; max 2000.0, větší než 0.0 nebo null | Snědené množství v katalogové jednotce jídla. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | OK | `application/json`: object |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Jídlo nenalezeno | bez popsaného schématu těla |
| 422 | Porce mimo meze | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `_get_avg_tdd`, `_second_dose_portion_context`, `detect_delayed_absorption`, `pridej_tdd40`, `service.get_or_404`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-67c845b7f2f83dc7"></a>
## PUT `/api/v1/meals/{meal_id}/delayed-absorption`

**ID:** `API-67c845b7f2f83dc7`. **Účel podle kontraktu:** Ručně zadat/zrušit pizza efekt u jídla.

**Implementace:** `routers.meals.set_meal_delayed_absorption` v `backend/routers/meals.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** `has_second_rise=true` + `delay_min` = tohle jídlo má druhý vzestup. `false` = nemá ho (vědomé popření, ne prázdno). `null` = beru zpět, ať rozhoduje měření. `acknowledge_measurement=true` = viděl jsem, co appka naměřila, a zůstávám u svého — umlčí opakované hlášení rozporu, dokud se MĚŘENÍ nezmění. Vrací stejný pohled jako GET.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `meal_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [SecondRiseDeclarationUpdate](../schema/SecondRiseDeclarationUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Uloženo | `application/json`: object |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Jídlo nenalezeno | bez popsaného schématu těla |
| 422 | Zpoždění mimo meze 20–300 min | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `data.has_second_rise is None`
- `data.has_second_rise and delay is not None and measured.get('detected') and (measured_delay == delay)`
- `data.acknowledge_measurement`

**Návaznosti:** `_detect_from_protocols`, `da.DeclaredSecondRise`, `da.clamp_declared_delay`, `da.reconcile`, `da.review_key_for`, `datetime.now`, `db.commit`, `detect_delayed_absorption`, `logger.info`, `measured.get`, `service.get_or_404`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.
