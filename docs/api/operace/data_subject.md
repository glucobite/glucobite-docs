# API — data_subject

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-327343e8bd7d0865"></a>
## GET `/api/v1/data/export`

**ID:** `API-327343e8bd7d0865`. **Účel podle kontraktu:** Export všech mých dat (GDPR).

**Implementace:** `routers.data_subject.export_my_data` v `backend/routers/data_subject.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Sestaví a stáhne KOMPLETNÍ export dat přihlášeného uživatele přes centrální registr `OWNED_TABLES`. Obsahuje manifest (verze schématu, čas, seznam tabulek + počty řádků, redigované sloupce) a account sekci. Formát `zip` (default) přikládá i fotky jídel; `json` je jeden dokument bez binárek. Tajné sloupce (tokeny, šifrované cizí přihlašovací údaje, hash hesla) jsou redigované. Auditně logováno jako `data.export`.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `format` | query | ne | [DataExportFormat](../schema/DataExportFormat.md) | Formát exportu: 'zip' (vč. fotek) nebo 'json'. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Export soubor (application/zip nebo application/json) | `application/json`: typ schématem neurčen |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `fmt == DataExportFormat.zip`

**Návaznosti:** `BackgroundTask`, `FileResponse`, `_client_context`, `service.export_all_json`, `service.export_all_zip`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-1262e6b7e66d12f3"></a>
## POST `/api/v1/account/deactivate`

**ID:** `API-1262e6b7e66d12f3`. **Účel podle kontraktu:** Deaktivovat můj účet (vratné).

**Implementace:** `routers.data_subject.deactivate_my_account` v `backend/routers/data_subject.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Měkká, VRATNÁ deaktivace účtu: nastaví `is_active=False` a revokuje všechny refresh tokeny. Zastaví login i budoucí sync (auth kontroluje `is_active`). Data zůstávají — účet lze znovu aktivovat. Auditně logováno jako `account.deactivated`.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Účet deaktivován | `application/json`: [DeactivateResponse](../schema/DeactivateResponse.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `DeactivateResponse`, `_client_context`, `service.deactivate`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-91599e19c3cd15db"></a>
## DELETE `/api/v1/account`

**ID:** `API-91599e19c3cd15db`. **Účel podle kontraktu:** Smazat můj účet a všechna data (NEVRATNÉ).

**Implementace:** `routers.data_subject.delete_my_account` v `backend/routers/data_subject.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** NEVRATNÉ, kaskádové fyzické smazání účtu a VŠECH user-owned dat přes registr `OWNED_TABLES` (FK-bezpečné pořadí) + smazání souborů uživatele + revokace/smazání tokenů. Audit `account.deleted` se zapíše PŘED smazáním (stopa přežije — `audit_logs.user_id` se vynuluje SET NULL). Operuje VÝHRADNĚ nad current_userem. VYŽADUJE potvrzení i STEP-UP znovuověření v body (`{"confirm": true, "password": "…"}`) — bez potvrzení 400, se špatným heslem 401; v obou případech se nic nesmaže. Vratnou alternativou je `POST /account/deactivate`.

**Tělo:** povinné.
- `application/json`: [AccountDeleteRequest](../schema/AccountDeleteRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Účet a data nevratně smazány | `application/json`: [AccountDeleteResponse](../schema/AccountDeleteResponse.md) |
| 400 | Chybí potvrzení (confirm != true) | bez popsaného schématu těla |
| 401 | Neautorizováno / špatné heslo (step-up) | bez popsaného schématu těla |
| 429 | Příliš mnoho pokusů | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not body.confirm`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail=AppError.CONFIRMATION_REQUIRED)`

**Návaznosti:** `AccountDeleteResponse`, `_client_context`, `counts.values`, `result.get`, `service.hard_delete`, `service.require_password_reauth`, `sum`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

