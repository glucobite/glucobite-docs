# API — app_settings

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-ed16bbef4d5f97a5"></a>
## PUT `/api/v1/app-settings`

**ID:** `API-ed16bbef4d5f97a5`. **Účel podle kontraktu:** Upsert app settings.

**Implementace:** `routers.app_settings.put_app_settings` v `backend/routers/app_settings.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Uloží (upsert) celý lokální cluster nastavení pro current usera.

**Tělo:** povinné.
- `application/json`: [AppSettingsUpdate](../schema/AppSettingsUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [AppSettingsRead](../schema/AppSettingsRead.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `AppSettingsRead`, `UserAppSettingsRepository`, `db.commit`, `db.refresh`, `logger.info`, `repo.upsert`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-e3c96b937bc4d2a3"></a>
## GET `/api/v1/app-settings`

**ID:** `API-e3c96b937bc4d2a3`. **Účel podle kontraktu:** Get app settings.

**Implementace:** `routers.app_settings.get_app_settings` v `backend/routers/app_settings.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí aktuální uložený cluster nastavení pro current usera.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [AppSettingsRead](../schema/AppSettingsRead.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `row is None`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail='app_settings_not_found')`

**Návaznosti:** `AppSettingsRead`, `UserAppSettingsRepository`, `repo.get_by_user`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

