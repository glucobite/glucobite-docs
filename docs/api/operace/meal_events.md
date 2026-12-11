# API — meal_events

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Aktuální význam a hranice jednotlivých operací uvádí [záznamy jídel](../zaznamy-jidel.md). Zastaralé popisy integrací a časových mezí byly níže opraveny podle implementace. Původní nezměněný export registrace zůstává v pracovní evidenci.

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-411b93ae0fb98e7b"></a>
## POST `/api/v1/meal-events/`

**ID:** `API-411b93ae0fb98e7b`. **Účel podle kontraktu:** Zaznamenat jídlo ★.

**Implementace:** `routers.meal_events.create_meal_event` v `backend/routers/meal_events.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Současné chování:** Uloží historickou událost a nutriční snímek; navazují párování dávky a přestavby. Stejný klíč brání druhému řádku. Starý text registrace o zápisu do HA/Influx je neplatný; viz [ověřený význam](../zaznamy-jidel.md).

**Tělo:** povinné.
- `application/json`: [MealEventCreate](../schema/MealEventCreate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Úspěšně uloženo | `application/json`: [MealEventRead](../schema/MealEventRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 422 | Validační chyba (čas v budoucnosti, starší než 3660 dní, chybí meal_id i meal_name_override) | bez popsaného schématu těla |
| 429 | Rate limit — max 60/min | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealEventRead.model_validate`, `service.create`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-34a5fa0d0a500784"></a>
## GET `/api/v1/meal-events/`

**ID:** `API-34a5fa0d0a500784`. **Účel podle kontraktu:** Historie jídel.

**Implementace:** `routers.meal_events.list_meal_events` v `backend/routers/meal_events.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Stránkovaný seznam meal eventů. Filtrovat lze dle časového rozsahu.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `page` | query | ne | integer; min 1, výchozí `1` | Neuveden samostatně ve schématu. |
| `page_size` | query | ne | integer; min 1, max 100, výchozí `20` | Neuveden samostatně ve schématu. |
| `from` | query | ne | string (date-time) nebo null | Neuveden samostatně ve schématu. |
| `to` | query | ne | string (date-time) nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | OK | `application/json`: [PaginatedResponse_MealEventRead_](../schema/PaginatedResponse_MealEventRead_.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealEventRead.model_validate`, `PaginatedResponse.build`, `service.list_paginated`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-4a29b2bfb536aa1b"></a>
## GET `/api/v1/meal-events/search`

**ID:** `API-4a29b2bfb536aa1b`. **Účel podle kontraktu:** Hledat v historii jídel.

**Implementace:** `routers.meal_events.search_meal_events` v `backend/routers/meal_events.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** H2: Vyhledá meal eventy podle názvu jídla nebo poznámky (ILIKE, diakritika se NEignoruje). Min 2 znaky. Slouží k nalezení i starší historie, která ještě není stažená v lokální DB mobilu.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `q` | query | ano | string; min. délka 2 | Hledaný výraz (min 2 znaky) |
| `limit` | query | ne | integer; min 1, max 200, výchozí `50` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Výsledky hledání (newest first) | `application/json`: pole: [MealEventRead](../schema/MealEventRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 422 | Hledaný výraz je příliš krátký (min 2 znaky) | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealEventRead.model_validate`, `service.search`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-23b58d3228f3f5db"></a>
## GET `/api/v1/meal-events/{event_id}`

**ID:** `API-23b58d3228f3f5db`. **Účel podle kontraktu:** Detail záznamu.

**Implementace:** `routers.meal_events.get_meal_event` v `backend/routers/meal_events.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí detail jednoho meal eventu.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `event_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | OK | `application/json`: [MealEventRead](../schema/MealEventRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Záznam nenalezen | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealEventRead.model_validate`, `service.get_or_404`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-377b1483c0c75904"></a>
## PUT `/api/v1/meal-events/{event_id}`

**ID:** `API-377b1483c0c75904`. **Účel podle kontraktu:** Upravit záznam.

**Implementace:** `routers.meal_events.update_meal_event` v `backend/routers/meal_events.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Aktualizuje čas, porci nebo poznámku záznamu. Při zadané změně času platí mez 3660 dní zpět a pět minut do budoucnosti.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `event_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [MealEventUpdate](../schema/MealEventUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Aktualizováno | `application/json`: [MealEventRead](../schema/MealEventRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Záznam nenalezen | bez popsaného schématu těla |
| 422 | Validační chyba | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealEventRead.model_validate`, `service.update`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-1d4c425aef7e75f5"></a>
## DELETE `/api/v1/meal-events/{event_id}`

**ID:** `API-1d4c425aef7e75f5`. **Účel podle kontraktu:** Smazat záznam.

**Implementace:** `routers.meal_events.delete_meal_event` v `backend/routers/meal_events.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Soft delete — nastaví deleted_at. Hard delete probíhá automaticky po 90 dnech.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `event_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Smazáno | bez popsaného schématu těla |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Záznam nenalezen | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `service.delete`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-8594e5e939dadf83"></a>
## POST `/api/v1/meal-events/{event_id}/duplicate`

**ID:** `API-8594e5e939dadf83`. **Účel podle kontraktu:** Zopakovat jídlo.

**Implementace:** `routers.meal_events.duplicate_meal_event` v `backend/routers/meal_events.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vytvoří kopii záznamu s aktuálním časem a novým idempotency_key. Použití: tlačítko 'Zopakovat poslední' v Quick Add.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `event_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Duplikát vytvořen | `application/json`: [MealEventRead](../schema/MealEventRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Zdrojový záznam nenalezen | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MealEventRead.model_validate`, `service.duplicate`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-8356c4361bc54585"></a>
## POST `/api/v1/meal-events/{event_id}/photo`

**ID:** `API-8356c4361bc54585`. **Účel podle kontraktu:** Nahrát fotku jídla.

**Implementace:** `routers.meal_events.upload_meal_photo` v `backend/routers/meal_events.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** F5: Nahraje fotku k meal eventu (multipart/form-data). Server ji zmenší (max 1024 px) a uloží jako WebP do upload_dir/{user_id}/{event_id}.webp, nastaví photo_path. Max 10 MB. Za flagem enable_photo_upload (jinak 503).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `event_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `multipart/form-data`: [Body_upload_meal_photo_api_v1_meal_events__event_id__photo_post](../schema/Body_upload_meal_photo_api_v1_meal_events__event_id__photo_post.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Fotka uložena | `application/json`: [MealEventRead](../schema/MealEventRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Záznam nenalezen | bez popsaného schématu těla |
| 413 | Fotka je příliš velká (max 10 MB) | bez popsaného schématu těla |
| 415 | Nepodporovaný / poškozený obrázek | bez popsaného schématu těla |
| 503 | Nahrávání fotek je vypnuté / dočasná chyba úložiště | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `len(raw) > _MAX_PHOTO_BYTES`
- `not raw`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_413_REQUEST_ENTITY_TOO_LARGE, detail='Fotka je příliš velká (max 10 MB).')`
- `HTTPException(status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, detail='Nepodporovaný nebo poškozený obrázek.')`
- `HTTPException(status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, detail='Prázdný soubor.')`
- `HTTPException(status_code=status.HTTP_503_SERVICE_UNAVAILABLE, detail='Fotku se teď nepodařilo uložit, zkuste to později.')`

**Návaznosti:** `MealEventRead.model_validate`, `_require_photo_upload_enabled`, `asyncio.to_thread`, `file.read`, `logger.error`, `logger.warning`, `service.get_or_404`, `service.set_photo_path`, `type`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-3114f0cf55a60d05"></a>
## GET `/api/v1/meal-events/{event_id}/photo`

**ID:** `API-3114f0cf55a60d05`. **Účel podle kontraktu:** Stáhnout fotku jídla.

**Implementace:** `routers.meal_events.get_meal_photo` v `backend/routers/meal_events.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** F5: Vrátí WebP fotku meal eventu (user-scoped). 404 když fotka není. Za flagem enable_photo_upload (jinak 503).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `event_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | WebP fotka | `application/json`: typ schématem neurčen; `image/webp`: typ schématem neurčen |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 404 | Fotka / záznam nenalezen | bez popsaného schématu těla |
| 503 | Nahrávání fotek je vypnuté | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not event.photo_path`
- `not os.path.exists(abs_path)`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail='K tomuto záznamu není fotka.')`
- `HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail='Soubor fotky nenalezen.')`

**Návaznosti:** `Response`, `_require_photo_upload_enabled`, `asyncio.to_thread`, `os.path.exists`, `service.get_or_404`, `storage_service.get_meal_photo_path`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.
