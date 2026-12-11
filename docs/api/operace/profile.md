# API — profile

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-f13d36295183e8ba"></a>
## GET `/api/v1/profile`

**ID:** `API-f13d36295183e8ba`. **Účel podle kontraktu:** Get Profile.

**Implementace:** `routers.profile.get_profile` v `backend/routers/profile.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** GET /api/v1/profile — Returns current user profile or null if not yet filled.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [ProfileResponse](../schema/ProfileResponse.md) nebo null |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `_to_response`, `db.execute`, `result.scalar_one_or_none`, `select`, `select(UserProfile).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-c48586c1beda3b64"></a>
## PUT `/api/v1/profile`

**ID:** `API-c48586c1beda3b64`. **Účel podle kontraktu:** Update Profile.

**Implementace:** `routers.profile.update_profile` v `backend/routers/profile.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** PUT /api/v1/profile — Upsert / partial update. Only provided fields are updated.

**Tělo:** povinné.
- `application/json`: [ProfileUpdateRequest](../schema/ProfileUpdateRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [ProfileResponse](../schema/ProfileResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `profile is None`
- `'data_source_preferences' in update_data`

**Návaznosti:** `UserProfile`, `_merge_data_source_preferences`, `_to_response`, `body.model_dump`, `datetime.now`, `db.add`, `db.commit`, `db.execute`, `db.refresh`, `flag_modified`, `logger.info`, `result.scalar_one_or_none`, `select`, `select(UserProfile).where`, `update_data.items`, `update_data.keys`, `update_data.pop`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.


## Význam a souvislosti operací

[Profil a měření — lidský výklad smlouvy](../profil-a-mereni.md) doplňuje účinky, opakování, nullable pole a vztah k historii.
