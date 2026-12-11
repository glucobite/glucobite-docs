# API — labs

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-0f2461b108b4fb01"></a>
## GET `/api/v1/labs/catalog`

**ID:** `API-0f2461b108b4fb01`. **Účel podle kontraktu:** Katalog lab markerů.

**Implementace:** `routers.labs.get_catalog` v `backend/routers/labs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Kanonická sada markerů (kód, název, výchozí jednotka + referenční rozmezí, kategorie) pro formulář zadávání. Referenční rozmezí jsou VÝCHOZÍ — uživatel je u hodnoty může přepsat dle své laboratoře. Statická reference (žádné PHI) → bez consent-gate a auditu.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [LabMarkerOut](../schema/LabMarkerOut.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `LabMarkerOut`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-4e8cee643238df99"></a>
## GET `/api/v1/labs/results`

**ID:** `API-4e8cee643238df99`. **Účel podle kontraktu:** Seznam lab hodnot.

**Implementace:** `routers.labs.list_results` v `backend/routers/labs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Lab hodnoty current usera (nejnovější první), volitelně filtr `test_code`.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `test_code` | query | ne | string; max. délka 50 nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [LabResultResponse](../schema/LabResultResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `test_code`

**Návaznosti:** `LabResult.id.desc`, `LabResult.taken_at.desc`, `LabResultResponse.model_validate`, `_audit`, `db.commit`, `db.execute`, `res.scalars`, `res.scalars().all`, `select`, `select(LabResult).where`, `stmt.order_by`, `stmt.where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-feab524f638b37aa"></a>
## POST `/api/v1/labs/results`

**ID:** `API-feab524f638b37aa`. **Účel podle kontraktu:** Zadat lab hodnotu.

**Implementace:** `routers.labs.create_result` v `backend/routers/labs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** povinné.
- `application/json`: [LabResultCreate](../schema/LabResultCreate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Successful Response | `application/json`: [LabResultResponse](../schema/LabResultResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not is_known_code(body.test_code)`

**Návaznosti:** `LabResult`, `LabResultResponse.model_validate`, `_audit`, `db.add`, `db.commit`, `db.flush`, `db.refresh`, `is_known_code`, `logger.info`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-1f2962212c299bdd"></a>
## PATCH `/api/v1/labs/results/{result_id}`

**ID:** `API-1f2962212c299bdd`. **Účel podle kontraktu:** Upravit lab hodnotu.

**Implementace:** `routers.labs.update_result` v `backend/routers/labs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `result_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [LabResultUpdate](../schema/LabResultUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [LabResultResponse](../schema/LabResultResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `LabResultResponse.model_validate`, `_audit`, `_get_owned_result`, `body.model_dump`, `datetime.now`, `db.commit`, `db.refresh`, `logger.info`, `update_data.items`, `update_data.keys`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-2e029ac77625dec6"></a>
## DELETE `/api/v1/labs/results/{result_id}`

**ID:** `API-2e029ac77625dec6`. **Účel podle kontraktu:** Smazat lab hodnotu.

**Implementace:** `routers.labs.delete_result` v `backend/routers/labs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `result_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Successful Response | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `_audit`, `_get_owned_result`, `db.commit`, `db.delete`, `logger.info`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-ff6c617830da6efd"></a>
## POST `/api/v1/labs/documents`

**ID:** `API-ff6c617830da6efd`. **Účel podle kontraktu:** Nahrát dokument (PDF/foto).

**Implementace:** `routers.labs.upload_document` v `backend/routers/labs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** multipart/form-data: `file` (PDF/obrázek, max 15 MB) + volitelně `kind` (lab_report|discharge|imaging|other), `taken_at` (YYYY-MM-DD), `linked_lab_id`. Soubor se uloží ŠIFROVANĚ na disk (Fernet) — v DB je jen metadata + file_ref.

**Tělo:** povinné.
- `multipart/form-data`: [Body_upload_document_api_v1_labs_documents_post](../schema/Body_upload_document_api_v1_labs_documents_post.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Successful Response | `application/json`: [DocumentResponse](../schema/DocumentResponse.md) |
| 413 | Soubor je příliš velký (max 15 MB) | bez popsaného schématu těla |
| 415 | Nepodporovaný typ souboru | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `kind not in _DOC_KINDS`
- `ctype not in _ALLOWED_DOC_CONTENT_TYPES and ext not in _ALLOWED_DOC_EXTENSIONS`
- `linked_lab_id is not None`
- `len(raw) > _MAX_DOCUMENT_BYTES`
- `not raw`
- `detected_type is None`
- `expected_for_ext is not None and detected_type not in expected_for_ext`
- `normalized_declared and normalized_declared != 'application/octet-stream' and (normalized_declared != detected_type) and (not {normalized_declared, detected_type} <= {'image/heic', 'image/heif'})`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_413_REQUEST_ENTITY_TOO_LARGE, detail='file_too_large')`
- `HTTPException(status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, detail='empty_file')`
- `HTTPException(status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, detail='file_type_mismatch')`
- `HTTPException(status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, detail='invalid_file_content')`
- `HTTPException(status_code=status.HTTP_415_UNSUPPORTED_MEDIA_TYPE, detail='unsupported_file_type')`
- `HTTPException(status_code=status.HTTP_422_UNPROCESSABLE_ENTITY, detail=f'invalid_kind:{kind}')`

**Návaznosti:** `(file.content_type or '').lower`, `DocumentResponse.model_validate`, `MedicalDocument`, `_DECLARED_CONTENT_TYPE_ALIASES.get`, `_EXTENSION_CONTENT_TYPES.get`, `_audit`, `_detect_document_content_type`, `_get_owned_result`, `asyncio.to_thread`, `db.add`, `db.commit`, `db.flush`, `db.refresh`, `db.rollback`, `file.read`, `logger.info`, `original_name.rsplit`, `original_name.rsplit('.', 1)[-1].lower`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-395b0d8ca5eed6e5"></a>
## GET `/api/v1/labs/documents`

**ID:** `API-395b0d8ca5eed6e5`. **Účel podle kontraktu:** Seznam dokumentů.

**Implementace:** `routers.labs.list_documents` v `backend/routers/labs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Metadata dokumentů current usera (nejnovější první). Bez obsahu souboru.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [DocumentResponse](../schema/DocumentResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `DocumentResponse.model_validate`, `MedicalDocument.id.desc`, `MedicalDocument.uploaded_at.desc`, `_audit`, `db.commit`, `db.execute`, `res.scalars`, `res.scalars().all`, `select`, `select(MedicalDocument).where`, `select(MedicalDocument).where(MedicalDocument.user_id == current_user.id).order_by`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-f93cd1803da1028c"></a>
## GET `/api/v1/labs/documents/{document_id}/download`

**ID:** `API-f93cd1803da1028c`. **Účel podle kontraktu:** Stáhnout dokument.

**Implementace:** `routers.labs.download_document` v `backend/routers/labs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Dešifruje a vrátí obsah dokumentu (user-scoped). 404 když nepatří userovi.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `document_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Obsah dokumentu (dešifrovaný) | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail='document_file_missing')`

**Návaznosti:** `Response`, `_audit`, `_content_disposition_attachment`, `_detect_document_content_type`, `_get_owned_document`, `asyncio.to_thread`, `db.commit`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-47c1ee2f206de06b"></a>
## DELETE `/api/v1/labs/documents/{document_id}`

**ID:** `API-47c1ee2f206de06b`. **Účel podle kontraktu:** Smazat dokument.

**Implementace:** `routers.labs.delete_document` v `backend/routers/labs.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `document_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Successful Response | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_503_SERVICE_UNAVAILABLE, detail='document_delete_failed_retry')`

**Návaznosti:** `_audit`, `_get_owned_document`, `asyncio.to_thread`, `db.commit`, `db.delete`, `logger.error`, `logger.info`, `type`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.



Výklad aktuálních účinků, chyb a mobilních klientů: [laboratorní API](../laboratore.md). Popis NON-ENFORCING ve zdrojovém komentáři není dokladem aktuální hodnoty konfigurace.
