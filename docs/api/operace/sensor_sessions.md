# API — sensor_sessions

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-5ec9502c0d57354f"></a>
## GET `/api/v1/sensors/sessions`

**ID:** `API-5ec9502c0d57354f`. **Účel podle kontraktu:** Životnost senzoru — seznam sessions (nejnovější první).

**Implementace:** `routers.sensor_sessions.list_sensor_sessions` v `backend/routers/sensor_sessions.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Sessions current usera (bez soft-smazaných), nejnovější první.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `limit` | query | ne | integer; min 1, max 100, výchozí `20` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [SensorSessionResponse](../schema/SensorSessionResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `SensorSession.id.desc`, `SensorSession.is_deleted.is_`, `SensorSession.started_at.desc`, `_to_response`, `db.execute`, `result.scalars`, `result.scalars().all`, `select`, `select(SensorSession).where`, `select(SensorSession).where(SensorSession.user_id == current_user.id, SensorSession.is_deleted.is_(False)).order_by`, `select(SensorSession).where(SensorSession.user_id == current_user.id, SensorSession.is_deleted.is_(False)).order_by(SensorSession.started_at.desc(), SensorSession.id.desc()).limit`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-74d11a442e50ac56"></a>
## GET `/api/v1/sensors/sessions/detected`

**ID:** `API-74d11a442e50ac56`. **Účel podle kontraktu:** Životnost senzoru — NÁVRH z LibreLinkUp (nic nezakládá).

**Implementace:** `routers.sensor_sessions.detected_sensor` v `backend/routers/sensor_sessions.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Co o senzoru ví LibreLinkUp — jako NÁVRH k potvrzení, ne jako fakt.

Zdroj: ``libre_connections.sensor_serial`` / ``sensor_activated_at``, které
plní LLU poller z ``/llu/connections`` (pole ``sensor.sn`` / ``sensor.a``).
Tenhle endpoint **jen čte DB** — žádné volání Abbott API, žádný zápis.

Dexcom přes Share tohle nemá (Share vrací pouze glukózu), takže pro Dexcom
zůstává ruční zadání vždy — proto se tu Dexcom vůbec neřeší.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [DetectedSensorResponse](../schema/DetectedSensorResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `conn is None`
- `activated is None`
- `conn.sensor_serial and row.sensor_serial == conn.sensor_serial`
- `row_family is not None and row_family != 'libre'`
- `started is not None and abs(started - activated) <= _DETECT_MATCH_WINDOW`

**Návaznosti:** `(await db.execute(select(LibreConnection).where(LibreConnection.user_id == current_user.id))).scalar_one_or_none`, `(await db.execute(select(SensorSession).where(SensorSession.user_id == current_user.id, SensorSession.is_deleted.is_(False)))).scalars`, `(await db.execute(select(SensorSession).where(SensorSession.user_id == current_user.id, SensorSession.is_deleted.is_(False)))).scalars().all`, `DetectedSensorResponse`, `SensorSession.is_deleted.is_`, `_as_utc`, `abs`, `db.execute`, `default_duration_days`, `family_of`, `select`, `select(LibreConnection).where`, `select(SensorSession).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-8bcf09fe024a783d"></a>
## PUT `/api/v1/sensors/sessions`

**ID:** `API-8bcf09fe024a783d`. **Účel podle kontraktu:** Životnost senzoru — upsert sady (idempotentně dle client_session_id).

**Implementace:** `routers.sensor_sessions.upsert_sensor_sessions` v `backend/routers/sensor_sessions.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Upsert sessions z mobilu. Mobil = zdroj pravdy → přepisujeme svůj řádek.

Idempotentní: opakovaný PUT se stejným tělem nic nezmění (kromě updated_at).
Session, která v těle CHYBÍ, se nemaže (viz docstring modulu).

**Tělo:** povinné.
- `application/json`: [SensorSessionsPut](../schema/SensorSessionsPut.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [SensorSessionResponse](../schema/SensorSessionResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not body.sessions`
- `row is None`
- `started is not None`

**Návaznosti:** `(await db.execute(select(SensorSession).where(SensorSession.user_id == current_user.id))).scalars`, `(await db.execute(select(SensorSession).where(SensorSession.user_id == current_user.id))).scalars().all`, `SensorSession`, `_as_utc`, `_to_response`, `by_client_id.get`, `clamp_duration_days`, `datetime.now`, `db.add`, `db.commit`, `db.execute`, `db.refresh`, `logger.info`, `select`, `select(SensorSession).where`, `touched.append`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-750992f1040538c6"></a>
## DELETE `/api/v1/sensors/sessions/{client_session_id}`

**ID:** `API-750992f1040538c6`. **Účel podle kontraktu:** Životnost senzoru — soft delete (tombstone).

**Implementace:** `routers.sensor_sessions.delete_sensor_session` v `backend/routers/sensor_sessions.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Soft delete. Cizí/neexistující id = no-op (204) — tenant izolace přes
``user_id`` v predikátu, žádné prozrazení existence cizí session.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `client_session_id` | path | ano | string; min. délka 1, max. délka 64 | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Successful Response | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `row is None or row.is_deleted`

**Návaznosti:** `(await db.execute(select(SensorSession).where(SensorSession.user_id == current_user.id, SensorSession.client_session_id == client_session_id))).scalar_one_or_none`, `datetime.now`, `db.commit`, `db.execute`, `logger.info`, `select`, `select(SensorSession).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

[Přezkoumaná implementace relací a odpočtu](../../technika/senzorove-relace-zivotnost.md) rozlišuje upsert bez mazání chybějících řádků, návrh z uložených metadat Libre a očekávaný konec. PUT může obnovit dříve smazanou identitu; detekční návrh nic nezakládá a není ověřením fyzického senzoru.
