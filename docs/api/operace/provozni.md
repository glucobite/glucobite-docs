# API — provozni

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-d96e2f2c4b6a6629"></a>
## GET `/internal/openapi.json`

**ID:** `API-d96e2f2c4b6a6629`. **Účel podle kontraktu:** openapi.

**Implementace:** `fastapi.applications.FastAPI.setup.<locals>.openapi` v `backend/fastapi/applications/FastAPI/setup/<locals>.py`. **Ve schématu:** ne.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| — | Trasa není popsána odpověďmi OpenAPI | Kontrakt určit z handleru/frameworku |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-a65ed6ea75f135bc"></a>
## HEAD `/internal/openapi.json`

**ID:** `API-a65ed6ea75f135bc`. **Účel podle kontraktu:** openapi.

**Implementace:** `fastapi.applications.FastAPI.setup.<locals>.openapi` v `backend/fastapi/applications/FastAPI/setup/<locals>.py`. **Ve schématu:** ne.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| — | Trasa není popsána odpověďmi OpenAPI | Kontrakt určit z handleru/frameworku |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-efa48462f448f406"></a>
## GET `/internal/docs`

**ID:** `API-efa48462f448f406`. **Účel podle kontraktu:** swagger_ui_html.

**Implementace:** `fastapi.applications.FastAPI.setup.<locals>.swagger_ui_html` v `backend/fastapi/applications/FastAPI/setup/<locals>.py`. **Ve schématu:** ne.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| — | Trasa není popsána odpověďmi OpenAPI | Kontrakt určit z handleru/frameworku |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-4ba7ed02ae86a516"></a>
## HEAD `/internal/docs`

**ID:** `API-4ba7ed02ae86a516`. **Účel podle kontraktu:** swagger_ui_html.

**Implementace:** `fastapi.applications.FastAPI.setup.<locals>.swagger_ui_html` v `backend/fastapi/applications/FastAPI/setup/<locals>.py`. **Ve schématu:** ne.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| — | Trasa není popsána odpověďmi OpenAPI | Kontrakt určit z handleru/frameworku |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-9c633be8e39a10e6"></a>
## GET `/docs/oauth2-redirect`

**ID:** `API-9c633be8e39a10e6`. **Účel podle kontraktu:** swagger_ui_redirect.

**Implementace:** `fastapi.applications.FastAPI.setup.<locals>.swagger_ui_redirect` v `backend/fastapi/applications/FastAPI/setup/<locals>.py`. **Ve schématu:** ne.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| — | Trasa není popsána odpověďmi OpenAPI | Kontrakt určit z handleru/frameworku |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-dfa69a2ca0b4c73c"></a>
## HEAD `/docs/oauth2-redirect`

**ID:** `API-dfa69a2ca0b4c73c`. **Účel podle kontraktu:** swagger_ui_redirect.

**Implementace:** `fastapi.applications.FastAPI.setup.<locals>.swagger_ui_redirect` v `backend/fastapi/applications/FastAPI/setup/<locals>.py`. **Ve schématu:** ne.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| — | Trasa není popsána odpověďmi OpenAPI | Kontrakt určit z handleru/frameworku |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-8a06f985fa8444a9"></a>
## GET `/internal/redoc`

**ID:** `API-8a06f985fa8444a9`. **Účel podle kontraktu:** redoc_html.

**Implementace:** `fastapi.applications.FastAPI.setup.<locals>.redoc_html` v `backend/fastapi/applications/FastAPI/setup/<locals>.py`. **Ve schématu:** ne.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| — | Trasa není popsána odpověďmi OpenAPI | Kontrakt určit z handleru/frameworku |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-c89b0187caeec535"></a>
## HEAD `/internal/redoc`

**ID:** `API-c89b0187caeec535`. **Účel podle kontraktu:** redoc_html.

**Implementace:** `fastapi.applications.FastAPI.setup.<locals>.redoc_html` v `backend/fastapi/applications/FastAPI/setup/<locals>.py`. **Ve schématu:** ne.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| — | Trasa není popsána odpověďmi OpenAPI | Kontrakt určit z handleru/frameworku |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-f51699c08972762f"></a>
## GET `/api/health/live`

**ID:** `API-f51699c08972762f`. **Účel podle kontraktu:** Liveness probe.

**Implementace:** `main.liveness` v `backend/main.py`. **Ve schématu:** ano.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Deklarovaný popis:** Core liveness check — DB connectivity only. Used exclusively by deploy.sh: HTTP 503 triggers automatic rollback. Integration failures do NOT appear here and do NOT cause rollback.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Application is alive | `application/json`: typ schématem neurčen |
| 503 | DB unavailable — rollback triggered | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `JSONResponse`, `conn.execute`, `engine.connect`, `logger.error`, `text`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-1ddf9cfe5e3fa162"></a>
## GET `/api/health`

**ID:** `API-1ddf9cfe5e3fa162`. **Účel podle kontraktu:** Readiness probe.

**Implementace:** `main.readiness` v `backend/main.py`. **Ve schématu:** ano.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Deklarovaný popis:** Full readiness check — DB + storage. Returns status='degraded' when a sub-check is not ok, but always HTTP 200. Degraded status NEVER triggers rollback — rollback is driven solely by /api/health/live.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | ok or degraded — never triggers rollback | `application/json`: typ schématem neurčen |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `all`, `checks.values`, `conn.execute`, `datetime.now`, `datetime.now(timezone.utc).isoformat`, `engine.connect`, `logger.error`, `round`, `storage_health.check_upload_dir`, `storage_health.public_status`, `text`, `time.time`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-cbf9e514c531746f"></a>
## GET `/api/health/ops`

**ID:** `API-cbf9e514c531746f`. **Účel podle kontraktu:** Ops status — schedulery + stav migraci (chraneno API klicem).

**Implementace:** `main.ops_status` v `backend/main.py`. **Ve schématu:** ano.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Deklarovaný popis:** O-01: provozni observabilita. Vraci in-memory snapshot vsech background scheduler smycek (kdy naposledy tikly/uspely/selhaly, po sobe jdouci selhani, stale/missing/failing priznaky) + kontrolu, zda je DB na alembic head (migrations_ok). Chraneno X-API-Key (STATUS_API_KEY) STEJNE jako /status/last-meal — fail-closed: bez klice / pri neshode vraci 401. Neni to liveness a NIKDY netriggeruje rollback. Chyby jsou sanitizovane (jen trida vyjimky) — zadne PHI, tokeny ani DSN se nevraci (jdou jen do logu).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-API-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Ops snapshot (schedulery + stav migraci) | `application/json`: typ schématem neurčen |
| 401 | Chybejici/neplatny X-API-Key nebo STATUS_API_KEY nenastaven | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not settings.status_api_key or not (x_api_key and secrets.compare_digest(x_api_key, settings.status_api_key))`
- `not marker.is_file()`
- `backup['db_bytes'] <= 0 or backup['uploads_bytes'] <= 0`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=401, detail='invalid_api_key')`

**Návaznosti:** `(datetime.now(timezone.utc) - finished).total_seconds`, `_Path`, `_json.loads`, `_task_snapshot`, `asyncio.get_event_loop`, `conn.execute`, `data.get`, `datetime.fromisoformat`, `datetime.now`, `datetime.now(timezone.utc).isoformat`, `engine.connect`, `logger.error`, `loop.run_in_executor`, `marker.is_file`, `marker.read_text`, `res.fetchall`, `round`, `secrets.compare_digest`, `set`, `sorted`, `storage_health.check_upload_dir`, `storage_health.ops_status`, `str(data.get('finished_at', '')).replace`, `text`, `type`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-d0d9e3bd39f24302"></a>
## GET `/api/v1/status/last-meal`

**ID:** `API-d0d9e3bd39f24302`. **Účel podle kontraktu:** Poslední jídlo (chráněno API klíčem).

**Implementace:** `main.last_meal` v `backend/main.py`. **Ve schématu:** ano.

**Přístup:** Handler vyžaduje X-API-Key odpovídající neprázdnému STATUS_API_KEY; jinak 401. Uživatelský JWT jej nenahrazuje. Cíl STATUS_USER_ID vybírá server, nikoli požadavek.

**Deklarovaný popis:** Endpoint for Home Assistant polling. AUDIT-FIX 2026-06 v2: requires X-API-Key header matching the STATUS_API_KEY env var — the endpoint used to be fully public and leaked health data (meal/time/portion/note) to the internet. Returns 401 when STATUS_API_KEY is unset or the key does not match.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-API-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Last meal event or null | `application/json`: typ schématem neurčen |
| 401 | Missing/invalid X-API-Key or STATUS_API_KEY not configured | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not settings.status_api_key or not (x_api_key and secrets.compare_digest(x_api_key, settings.status_api_key))`
- `settings.status_user_id is None`
- `not event`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=401, detail='invalid_api_key')`

**Návaznosti:** `MealEventRepository`, `event.timestamp.isoformat`, `format_for_display`, `repo.get_last_for_user`, `secrets.compare_digest`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

**Současné rozlišení prázdna:** S platným klíčem a STATUS_USER_ID=None vrátí 200 last_meal:null a reason=status_user_not_configured před lookupem jídla. Nastavený účet bez události vrátí 200 last_meal:null bez tohoto reason. DB dependency/repo už mohou existovat; není zde záruka nulového DB provozu celého požadavku. [Konfigurace](../../instalace/konfigurace-backendu.md#cfg-be-status-user-id) · [Úplná karta](../../reference/backend/zivotni-cyklus.md#symbol-a3c9913ffc942ea8).

