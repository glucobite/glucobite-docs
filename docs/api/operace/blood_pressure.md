# API — blood_pressure

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-6a9967c6ba043657"></a>
## POST `/api/v1/blood-pressure/`

**ID:** `API-6a9967c6ba043657`. **Účel podle kontraktu:** Create Bp.

**Implementace:** `routers.blood_pressure.create_bp` v `backend/routers/blood_pressure.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** povinné.
- `application/json`: [BPCreate](../schema/BPCreate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Successful Response | `application/json`: [BPRead](../schema/BPRead.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `existing_row`

**Návaznosti:** `BloodPressureReading`, `_to_read`, `db.add`, `db.commit`, `db.execute`, `db.refresh`, `existing.scalar`, `logger.info`, `select`, `select(BloodPressureReading).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-b55bd8fdd540c869"></a>
## GET `/api/v1/blood-pressure/`

**ID:** `API-b55bd8fdd540c869`. **Účel podle kontraktu:** List Bp.

**Implementace:** `routers.blood_pressure.list_bp` v `backend/routers/blood_pressure.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `from_date` | query | ne | string (date-time) nebo null | Neuveden samostatně ve schématu. |
| `to_date` | query | ne | string (date-time) nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [BPRead](../schema/BPRead.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `from_date`
- `to_date`

**Návaznosti:** `BloodPressureReading.timestamp.desc`, `_to_read`, `db.execute`, `q.order_by`, `q.order_by(BloodPressureReading.timestamp.desc()).limit`, `q.where`, `result.scalars`, `select`, `select(BloodPressureReading).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-c24fadc988e5bb1c"></a>
## PATCH `/api/v1/blood-pressure/{bp_id}`

**ID:** `API-c24fadc988e5bb1c`. **Účel podle kontraktu:** Update Bp.

**Implementace:** `routers.blood_pressure.update_bp` v `backend/routers/blood_pressure.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `bp_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [BPUpdate](../schema/BPUpdate.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [BPRead](../schema/BPRead.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not r`
- `new_dia >= new_sys`
- `body.systolic is not None`
- `body.diastolic is not None`
- `body.pulse is not None`
- `body.timestamp is not None`
- `body.note is not None`

**Přímo vyvolané výjimky:**
- `HTTPException(404)`
- `HTTPException(status_code=status.HTTP_422_UNPROCESSABLE_ENTITY, detail='Diastolicky musi byt nizsi nez systolicky')`

**Návaznosti:** `_to_read`, `datetime.now`, `db.commit`, `db.execute`, `db.refresh`, `result.scalar`, `select`, `select(BloodPressureReading).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-a70412493cba6402"></a>
## DELETE `/api/v1/blood-pressure/{bp_id}`

**ID:** `API-a70412493cba6402`. **Účel podle kontraktu:** Delete Bp.

**Implementace:** `routers.blood_pressure.delete_bp` v `backend/routers/blood_pressure.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `bp_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Successful Response | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not r`

**Přímo vyvolané výjimky:**
- `HTTPException(404)`

**Návaznosti:** `datetime.now`, `db.commit`, `db.execute`, `result.scalar`, `select`, `select(BloodPressureReading).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.


## Význam a souvislosti operací

[Profil a měření — lidský výklad smlouvy](../profil-a-mereni.md) doplňuje účinky, opakování, nullable pole a vztah k historii.
