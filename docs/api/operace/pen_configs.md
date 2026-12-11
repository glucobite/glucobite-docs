# API — pen_configs

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-1040e8c370dece84"></a>
## GET `/api/v1/pens/configs`

**ID:** `API-1040e8c370dece84`. **Účel podle kontraktu:** M3-003: záloha konfigurace per — seznam (pro obnovu na novém telefonu).

**Implementace:** `routers.pen_configs.list_pen_configs` v `backend/routers/pen_configs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí poslední nahlášený stav per current usera (bez soft-smazaných).

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [PenConfigResponse](../schema/PenConfigResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `UserPenConfig.is_deleted.is_`, `_to_response`, `db.execute`, `result.scalars`, `result.scalars().all`, `select`, `select(UserPenConfig).where`, `select(UserPenConfig).where(UserPenConfig.user_id == current_user.id, UserPenConfig.is_deleted.is_(False)).order_by`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-40986835fa958f20"></a>
## PUT `/api/v1/pens/configs`

**ID:** `API-40986835fa958f20`. **Účel podle kontraktu:** M3-003: záloha konfigurace per — upsert sady (idempotentně dle pen_id).

**Implementace:** `routers.pen_configs.upsert_pen_configs` v `backend/routers/pen_configs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Upsert per z mobilu. Mobil = zdroj pravdy → přepisujeme svůj řádek.

Idempotentní: opakovaný PUT se stejným tělem nic nezmění (kromě updated_at).
Pero, které v těle CHYBÍ, se nemaže (viz docstring modulu).

**Tělo:** povinné.
- `application/json`: [PenConfigsPut](../schema/PenConfigsPut.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [PenConfigResponse](../schema/PenConfigResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not body.pens`
- `row is None`
- `'dose_step_u' in p.model_fields_set`

**Návaznosti:** `(await db.execute(select(UserPenConfig).where(UserPenConfig.user_id == current_user.id))).scalars`, `(await db.execute(select(UserPenConfig).where(UserPenConfig.user_id == current_user.id))).scalars().all`, `UserPenConfig`, `_as_utc`, `_to_response`, `by_pen_id.get`, `datetime.now`, `db.add`, `db.commit`, `db.execute`, `db.refresh`, `logger.info`, `select`, `select(UserPenConfig).where`, `touched.append`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-52eefe45f41fb9ce"></a>
## DELETE `/api/v1/pens/configs/{pen_id}`

**ID:** `API-52eefe45f41fb9ce`. **Účel podle kontraktu:** M3-003: záloha konfigurace per — soft delete (tombstone).

**Implementace:** `routers.pen_configs.delete_pen_config` v `backend/routers/pen_configs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Soft delete. Cizí/neexistující pen_id = no-op (204) — tenant izolace
přes user_id v predikátu, žádné prozrazení existence cizího pera.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `pen_id` | path | ano | string; min. délka 1, max. délka 100 | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Successful Response | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `row is None or row.is_deleted`

**Návaznosti:** `(await db.execute(select(UserPenConfig).where(UserPenConfig.user_id == current_user.id, UserPenConfig.pen_id == pen_id))).scalar_one_or_none`, `datetime.now`, `db.commit`, `db.execute`, `logger.info`, `select`, `select(UserPenConfig).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

