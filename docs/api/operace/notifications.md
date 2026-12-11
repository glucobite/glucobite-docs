# API — notifications

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-62df9fdeb73bcd02"></a>
## POST `/api/v1/notifications/log`

**ID:** `API-62df9fdeb73bcd02`. **Účel podle kontraktu:** N5: zaloguj vyvolanou notifikaci.

**Implementace:** `routers.notifications.log_notification` v `backend/routers/notifications.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** povinné.
- `application/json`: [NotificationLogIn](../schema/NotificationLogIn.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 201 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `body.fired_at`
- `idem`
- `found is not None`
- `not idem`
- `found is None`

**Návaznosti:** `(body.idempotency_key or '').strip`, `NotificationLog`, `_clip`, `_encrypt_text`, `datetime.fromisoformat`, `datetime.now`, `db.add`, `db.commit`, `db.execute`, `db.refresh`, `db.rollback`, `existing.scalar_one_or_none`, `select`, `select(NotificationLog.id).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-a07b891408799142"></a>
## GET `/api/v1/notifications/log`

**ID:** `API-a07b891408799142`. **Účel podle kontraktu:** N5: poslední notifikace (pro zpětné vyhodnocení).

**Implementace:** `routers.notifications.list_notifications` v `backend/routers/notifications.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `limit` | query | ne | integer; min 1, max 500, výchozí `100` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [NotificationLogOut](../schema/NotificationLogOut.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `NotificationLog.fired_at.desc`, `NotificationLogOut`, `db.execute`, `r.fired_at.isoformat`, `res.scalars`, `res.scalars().all`, `select`, `select(NotificationLog).where`, `select(NotificationLog).where(NotificationLog.user_id == current_user.id).order_by`, `select(NotificationLog).where(NotificationLog.user_id == current_user.id).order_by(NotificationLog.fired_at.desc()).limit`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-b55a73d16971cef3"></a>
## GET `/api/v1/notifications/history`

**ID:** `API-b55a73d16971cef3`. **Účel podle kontraktu:** 0063: stránkovaná historie notifikací (vč. textu).

**Implementace:** `routers.notifications.notification_history` v `backend/routers/notifications.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Serverová archivace notifikací — obnovitelná na novém telefonu (lokální historie v SharedPreferences se nepřenáší). Vrací POUZE notifikace přihlášeného uživatele. Text je v DB šifrovaný a dešifruje se až tady.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `limit` | query | ne | integer; min 1, max 200, výchozí `50` | Neuveden samostatně ve schématu. |
| `offset` | query | ne | integer; min 0, výchozí `0` | Neuveden samostatně ve schématu. |
| `since` | query | ne | string nebo null | ISO 8601 — jen notifikace s fired_at >= since |
| `type` | query | ne | string; max. délka 40 nebo null | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [NotificationHistoryPage](../schema/NotificationHistoryPage.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `since`
- `type`

**Návaznosti:** `NotificationHistoryItem`, `NotificationHistoryPage`, `NotificationLog.fired_at.desc`, `NotificationLog.id.desc`, `datetime.fromisoformat`, `db.execute`, `decrypt_str`, `filters.append`, `func.count`, `r.created_at.isoformat`, `r.evaluated_at.isoformat`, `r.fired_at.isoformat`, `res.scalars`, `res.scalars().all`, `select`, `select(NotificationLog).where`, `select(NotificationLog).where(*filters).order_by`, `select(NotificationLog).where(*filters).order_by(NotificationLog.fired_at.desc(), NotificationLog.id.desc()).limit`, `select(NotificationLog).where(*filters).order_by(NotificationLog.fired_at.desc(), NotificationLog.id.desc()).limit(limit).offset`, `select(func.count()).select_from`, `select(func.count()).select_from(NotificationLog).where`, `total_res.scalar_one`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

[Přezkoumaná implementace archivu](../../technika/notifikace-archiv-historie.md) upřesňuje idempotentní 201, zkrácení a šifrování textu, ignorování nevalidního since a omezení offsetového čtení. Zalogování není odeslání, doručení, přečtení ani potvrzení uživatelské akce.
