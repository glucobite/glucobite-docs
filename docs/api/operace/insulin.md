# API — insulin

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-16e04a4c8254a14d"></a>
## POST `/api/v1/insulin/doses/`

**ID:** `API-16e04a4c8254a14d`. **Účel podle kontraktu:** Batch create insulin doses.

**Implementace:** `routers.insulin.create_doses_batch` v `backend/routers/insulin.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Accept batch of insulin doses with idempotency. Invalid doses are rejected one by one in rejected_items (code, permanent) — the valid ones are stored (PA-P1 / O48).

**Tělo:** povinné.
- `application/json`: [InsulinDosesBatchCreate](../schema/InsulinDosesBatchCreate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Successful Response | `application/json`: [InsulinDosesBatchResponse](../schema/InsulinDosesBatchResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `InsulinDosesBatchResponse`, `r.get`, `service.prijmi_z_mobilu`, `sum`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-0a58b1a1c42c656d"></a>
## GET `/api/v1/insulin/doses/`

**ID:** `API-0a58b1a1c42c656d`. **Účel podle kontraktu:** List insulin doses.

**Implementace:** `routers.insulin.list_doses` v `backend/routers/insulin.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Get insulin doses since timestamp.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `since` | query | ne | string (date-time) nebo null | ISO8601 timestamp |
| `limit` | query | ne | integer; min 1, max 1440, výchozí `500` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `InsulinDoseRead.model_validate`, `datetime.now`, `service.list_since`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-3dfcbb2553131016"></a>
## PATCH `/api/v1/insulin/doses/{dose_id}`

**ID:** `API-3dfcbb2553131016`. **Účel podle kontraktu:** M290b: Update an insulin dose.

**Implementace:** `routers.insulin.update_dose` v `backend/routers/insulin.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `dose_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [InsulinDoseUpdate](../schema/InsulinDoseUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [InsulinDoseRead](../schema/InsulinDoseRead.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `dose is None`
- `body.amount is not None`
- `body.timestamp is not None`
- `body.insulin_subtype is not None`
- `body.insulin_type is not None`
- `body.is_prime is not None`
- `dose.is_prime and (dose.meal_event_id is not None or dose.bolus_suggestion_id is not None)`
- `prime_changed`
- `await znovu_naparovat_po_prostriku(db, uid, uvolnena_jidla=(stary_meal_event_id,) if dose.is_prime else (), uvolnene_navrhy=(stary_navrh,), odznacene_davky=(dose,) if odznaceno else ())`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=404, detail='Dose not found')`

**Návaznosti:** `InsulinDoseRead.model_validate`, `asyncio.create_task`, `db.commit`, `db.execute`, `db.refresh`, `db.rollback`, `fire_and_forget`, `invalidate_after_dose_mutation`, `logger.info`, `logger.warning`, `odpoj_prostrik`, `prestav_po_zmene_davky`, `result.scalar`, `select`, `select(InsulinDose).where`, `znovu_naparovat_po_prostriku`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-80048ab3d6a6a660"></a>
## DELETE `/api/v1/insulin/doses/{dose_id}`

**ID:** `API-80048ab3d6a6a660`. **Účel podle kontraktu:** M290b: Soft-delete an insulin dose.

**Implementace:** `routers.insulin.delete_dose` v `backend/routers/insulin.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `dose_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Successful Response | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `dose is None`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=404, detail='Dose not found')`

**Návaznosti:** `asyncio.create_task`, `db.commit`, `db.execute`, `fire_and_forget`, `invalidate_after_dose_mutation`, `logger.info`, `prestav_po_zmene_davky`, `result.scalar`, `select`, `select(InsulinDose).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-e56d56c00662f99f"></a>
## GET `/api/v1/insulin/pizza-dotazy`

**ID:** `API-e56d56c00662f99f`. **Účel podle kontraktu:** B8.2: otevřené dotazy „Byla to pizza dávka?“.

**Implementace:** `routers.insulin.list_pizza_dotazy` v `backend/routers/insulin.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Neoznačené rychlé dávky posledních 6 h, které jsou > 30 min po jídle s první dávkou (a nejsou k jinému jídlu ani prostřik). Mobil je ukáže jako kartu. Jen informace — nic se samo neuloží.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: object |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `pizza_dotazy`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-0273c7a1c290b987"></a>
## GET `/api/v1/insulin/doses/{dose_id}/pizza-label`

**ID:** `API-0273c7a1c290b987`. **Účel podle kontraktu:** B8.2: odpověď „Byla to pizza dávka?“ u dávky.

**Implementace:** `routers.insulin.get_pizza_label` v `backend/routers/insulin.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `dose_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: object |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `_vlastni_davka`, `pizza_dotaz_k_davce`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-da8fdec567ecf43a"></a>
## PATCH `/api/v1/insulin/doses/{dose_id}/pizza-label`

**ID:** `API-da8fdec567ecf43a`. **Účel podle kontraktu:** B8.2: uložit / změnit odpověď „Byla to pizza dávka?“.

**Implementace:** `routers.insulin.update_pizza_label` v `backend/routers/insulin.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Uloží odpověď k dávce a přestaví protokoly jídel, v jejichž okně dávka leží (NOC-OTAZKY B23). `ne` ⇒ dávka se do pizza detekce ani velikosti druhé dávky nepočítá. Do IOB, TDD ani návrhu první dávky nevstupuje.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `dose_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [PizzaLabelUpdate](../schema/PizzaLabelUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: object |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `stary != body.pizza_label`

**Návaznosti:** `_vlastni_davka`, `db.commit`, `logger.info`, `prestav_po_zmene_davky`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-af7d02a950b4469a"></a>
## PATCH `/api/v1/insulin/doses/{dose_id}/link`

**ID:** `API-af7d02a950b4469a`. **Účel podle kontraktu:** Sprint 13: ručně přepárovat / odpárovat dávku.

**Implementace:** `routers.insulin.update_dose_link` v `backend/routers/insulin.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Set or clear insulin_doses.meal_event_id for a single dose. Passing meal_event_id=null unpairs the dose so the matched/free IOB split treats it as free (correction). Requires the dose AND the target meal_event to belong to the current user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `dose_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [DoseLinkUpdate](../schema/DoseLinkUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: object |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `dose is None`
- `new_meal_event_id is not None`
- `meal_event_obj is None`
- `old_meal_event_id != new_meal_event_id`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=404, detail='Dose not found')`
- `HTTPException(status_code=404, detail='meal_event_not_found')`

**Návaznosti:** `MealEvent.deleted_at.is_`, `asyncio.create_task`, `db.commit`, `db.execute`, `dose_r.scalar_one_or_none`, `fire_and_forget`, `invalidate_after_dose_mutation`, `logger.info`, `me_r.scalar_one_or_none`, `prestav_po_zmene_davky`, `select`, `select(InsulinDose).where`, `select(MealEvent).where`, `set_dose_meal_link`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.


[Úplný význam osmi operací](../insulin.md) doplňuje tento kontrakt o transakce, potvrzení opravy, meze PATCH a příjmu, klientské chování a návaznosti IOB/jídel.
