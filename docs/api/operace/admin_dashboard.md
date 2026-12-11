# API — admin_dashboard

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-92f5bf1673d324ec"></a>
## GET `/api/internal/admin-dashboard/v1/overview`

**ID:** `API-92f5bf1673d324ec`. **Účel podle kontraktu:** Dohledové centrum: lehké shrnutí pro první render.

**Implementace:** `routers.admin_dashboard.overview` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_overview`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-96c7ce6417214b0a"></a>
## GET `/api/internal/admin-dashboard/v1/system`

**ID:** `API-96c7ce6417214b0a`. **Účel podle kontraktu:** Dohledové centrum: sanitizovaný ops + ingest freshness.

**Implementace:** `routers.admin_dashboard.system` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_system`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-4cd76131c029200d"></a>
## GET `/api/internal/admin-dashboard/v1/system/ingest-health`

**ID:** `API-4cd76131c029200d`. **Účel podle kontraktu:** Dohled: agregát zdraví ingestu per zdroj (anonymizovaný).

**Implementace:** `routers.admin_dashboard.system_ingest_health` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_ingest_health`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-38a894a34fff9c3c"></a>
## GET `/api/internal/admin-dashboard/v1/model-a/status`

**ID:** `API-38a894a34fff9c3c`. **Účel podle kontraktu:** Dohledové centrum: Model A runtime stav (model-a-status-v1).

**Implementace:** `routers.admin_dashboard.model_a_status` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_model_a_status`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-c1fe32eb4a3d6692"></a>
## GET `/api/internal/admin-dashboard/v1/model-a/shadow`

**ID:** `API-c1fe32eb4a3d6692`. **Účel podle kontraktu:** Dohledové centrum: Model A shadow agregáty (bez raw řádků).

**Implementace:** `routers.admin_dashboard.model_a_shadow` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `window` | query | ne | string; volby `"24h"`, `"7d"`, `"30d"`; výchozí `"24h"` | Neuveden samostatně ve schématu. |
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_model_a_shadow`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-fce061a3fb4a771e"></a>
## GET `/api/internal/admin-dashboard/v1/model-a/shadow-aggregate`

**ID:** `API-fce061a3fb4a771e`. **Účel podle kontraktu:** Dohled: Model A shadow agregát přes uživatele (anonymizovaný).

**Implementace:** `routers.admin_dashboard.model_a_shadow_aggregate` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `window` | query | ne | string; volby `"24h"`, `"7d"`, `"30d"`; výchozí `"7d"` | Neuveden samostatně ve schématu. |
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_shadow_aggregate`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-a24bb30ff76a7edf"></a>
## GET `/api/internal/admin-dashboard/v1/models`

**ID:** `API-a24bb30ff76a7edf`. **Účel podle kontraktu:** Dohledové centrum: karty A/B/C (manifest hash-allowlist).

**Implementace:** `routers.admin_dashboard.models` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_models`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-0856acc427d67c60"></a>
## GET `/api/internal/admin-dashboard/v1/accounts-consents`

**ID:** `API-0856acc427d67c60`. **Účel podle kontraktu:** Dohledové centrum: účty + consenty (anonymizované).

**Implementace:** `routers.admin_dashboard.accounts_consents` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_accounts_consents`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-0cbb0dce75dda2ba"></a>
## GET `/api/internal/admin-dashboard/v1/study/summary`

**ID:** `API-0cbb0dce75dda2ba`. **Účel podle kontraktu:** Dohled: provozní agregát studie (jen study_invite účty).

**Implementace:** `routers.admin_dashboard.study_summary` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Provozní přehled STUDIJNÍCH účtů (`created_via='study_invite'`): počty +
denní řada náboru. JEN agregáty — žádné identifikátory osob, žádná zdravotní
data. Kontrakt: docs/admin/KONTRAKT-POZADAVEK-STUDIE-SUMMARY. Read-only.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_study_summary`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-4a255896177ac889"></a>
## GET `/api/internal/admin-dashboard/v1/patients/ops`

**ID:** `API-4a255896177ac889`. **Účel podle kontraktu:** Dohled: per-pacientský PROVOZNÍ stav (běží mu alarmy?) — bez PHI.

**Implementace:** `routers.admin_dashboard.patients_ops` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** ⭐ Jediná obrazovka, ze které se ráno pozná, jestli testerovi v noci
fungovaly alarmy.

Vrací per pacienta: kdy dorazila poslední CGM hodnota, **jak velká byla
v noci největší díra**, jestli mu běží sledování na pozadí, jestli má
oprávnění (notifikace / baterie / přesné budíky / přebití Nerušit),
jestli vystřelila pojistka mrtvého muže, kdy naposledy dal telefon o sobě
vědět a jakou má verzi APK.

⛔ ŽÁDNÁ ZDRAVOTNÍ DATA: jen časová razítka, délky děr v sekundách, počty
a boolean příznaky. Ani jedna glykémie — ze zdravotních tabulek se čte
výhradně sloupec ``glucose_readings.timestamp``.

⚠️ k≥5 se zde VĚDOMĚ neuplatňuje (viz docstring ``get_patient_ops``):
otázka „funguje TOMUHLE člověku hypo alarm?" je z definice individuální.
Osoba je zastoupena stabilním štítkem (``P-3f9a7c``), ne e-mailem ani ID.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_patient_ops`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-50ecfb4a5e2dfc81"></a>
## GET `/api/internal/admin-dashboard/v1/errors/top`

**ID:** `API-50ecfb4a5e2dfc81`. **Účel podle kontraktu:** Dohled: co se v appce nejčastěji rozbíjí (agregát, bez PHI).

**Implementace:** `routers.admin_dashboard.errors_top` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Technický agregát z ``app_error_log`` (0065). Bez volného textu, bez
user ID, bez kohortních veličin — viz docstring ``get_app_errors``.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `window` | query | ne | string; volby `"7d"`, `"30d"`, `"60d"`, `"90d"`; výchozí `"7d"` | Neuveden samostatně ve schématu. |
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_app_errors`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-a96a2aabbcd554d6"></a>
## GET `/api/internal/admin-dashboard/v1/history/model-a-shadow`

**ID:** `API-a96a2aabbcd554d6`. **Účel podle kontraktu:** Dohledové centrum: denní trend Model A shadow.

**Implementace:** `routers.admin_dashboard.history_model_a_shadow` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `window` | query | ne | string; volby `"7d"`, `"30d"`, `"60d"`, `"90d"`; výchozí `"7d"` | Neuveden samostatně ve schématu. |
| `bucket` | query | ne | object; konstanta `day`; výchozí `"day"` | Neuveden samostatně ve schématu. |
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_history_model_a_shadow`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-149288914c5f1439"></a>
## GET `/api/internal/admin-dashboard/v1/history/ingest`

**ID:** `API-149288914c5f1439`. **Účel podle kontraktu:** Dohledové centrum: per-source denní flow ingestu.

**Implementace:** `routers.admin_dashboard.history_ingest` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `window` | query | ne | string; volby `"7d"`, `"30d"`, `"60d"`, `"90d"`; výchozí `"7d"` | Neuveden samostatně ve schématu. |
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_history_ingest`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-3da9069e775dfb4c"></a>
## GET `/api/internal/admin-dashboard/v1/history/accounts`

**ID:** `API-3da9069e775dfb4c`. **Účel podle kontraktu:** Dohledové centrum: růst účtů/consentů (anonymizovaný).

**Implementace:** `routers.admin_dashboard.history_accounts` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `window` | query | ne | string; volby `"7d"`, `"30d"`, `"60d"`, `"90d"`; výchozí `"30d"` | Neuveden samostatně ve schématu. |
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_history_accounts`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-589dd7f490ff2dd8"></a>
## GET `/api/internal/admin-dashboard/v1/history/model-a-shadow-aggregate`

**ID:** `API-589dd7f490ff2dd8`. **Účel podle kontraktu:** Dohled: denní Model A shadow AGREGÁT přes uživatele + rapid řez (anonymizovaný).

**Implementace:** `routers.admin_dashboard.history_model_a_shadow_aggregate` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `window` | query | ne | string; volby `"7d"`, `"30d"`, `"60d"`, `"90d"`; výchozí `"7d"` | Neuveden samostatně ve schématu. |
| `bucket` | query | ne | object; konstanta `day`; výchozí `"day"` | Neuveden samostatně ve schématu. |
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `get_history_shadow_aggregate`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-6a985d8c7f8b618d"></a>
## POST `/api/internal/admin-dashboard/v1/audit-events`

**ID:** `API-6a985d8c7f8b618d`. **Účel podle kontraktu:** Dohledové centrum: audit (jediný write).

**Implementace:** `routers.admin_dashboard.audit_event` v `backend/routers/admin_dashboard.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Jediný povolený write side-effect. Ukládá jen: user ID (je-li známé),
action, entity_type=admin_dashboard_section, allowlist section, IP,
zkrácený user-agent. ŽÁDNÉ query parametry, metriky, PHI, tokeny, cookies
ani service credential (spec §5).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `X-Dashboard-Service-Key` | header | ne | string nebo null | Neuveden samostatně ve schématu. |

**Tělo:** povinné.
- `application/json`: [AuditEventIn](../schema/AuditEventIn.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Successful Response | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=503, detail='source_unavailable', headers=_NO_STORE)`

**Návaznosti:** `AuditService`, `AuditService(db).log`, `Response`, `_client_ip`, `db.commit`, `db.rollback`, `request.headers.get`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-5699deb9cee8f20e"></a>
## GET `/api/internal/admin-dashboard/v1/foods/not-found`

**ID:** `API-5699deb9cee8f20e`. Aktuální router obsahuje novou operaci, ověřenou v izolovaném FastAPI. Starší celkový export aplikace se tím nevydává za nově provedený.

Vyžaduje bearer správce a servisní klíč. Query top je celé číslo 1–100 s výchozí 20. Úspěch 200 vrací admin-dashboard-api-v1 obálku; prázdný přehled může být ok, uniklá chyba přehledu unknown/data null. Chybné query 422, chybějící klíč 401, neadmin 403. Samotný handler nemá DB závislost, neprovádí změnu katalogu a nepřidává vlastní stránkování či retry. No-store se nastavuje uvnitř úspěšného handleru; obecná 422 větev mu předchází.

[Návod](../../dohled/potraviny.md) · [Význam čísel](../../provoz/potraviny-nenalezeno.md) · [Reference](../../reference/dohled/router-a-obalka.md)
