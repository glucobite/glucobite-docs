# API — dexcom

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-ddc76eb0e8d097b5"></a>
## POST `/api/v1/dexcom/connect`

**ID:** `API-ddc76eb0e8d097b5`. **Účel podle kontraktu:** Connect Dexcom Share account.

**Implementace:** `routers.dexcom.connect` v `backend/routers/dexcom.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Uloží Dexcom Share přihlašovací údaje (Fernet-šifrované). Ověří je testovacím fetchem. Heslo se NIKDY neloguje ani neukládá v plaintextu.

**Tělo:** povinné.
- `application/json`: [DexcomConnectRequest](../schema/DexcomConnectRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [DexcomConnectResponse](../schema/DexcomConnectResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `'BAD_CREDENTIALS' in str(e)`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail='BAD_CREDENTIALS')`
- `HTTPException(status_code=status.HTTP_502_BAD_GATEWAY, detail='DEXCOM_UNAVAILABLE')`

**Návaznosti:** `DexcomConnectResponse`, `service.connect`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-86231f3633e096c4"></a>
## DELETE `/api/v1/dexcom/disconnect`

**ID:** `API-86231f3633e096c4`. **Účel podle kontraktu:** Disconnect Dexcom Share account.

**Implementace:** `routers.dexcom.disconnect` v `backend/routers/dexcom.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 204 | Successful Response | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `service.disconnect`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-cb77c1036db5419e"></a>
## GET `/api/v1/dexcom/status`

**ID:** `API-cb77c1036db5419e`. **Účel podle kontraktu:** Dexcom Share connection status.

**Implementace:** `routers.dexcom.get_status` v `backend/routers/dexcom.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [DexcomStatusResponse](../schema/DexcomStatusResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not conn or not conn.is_active`

**Návaznosti:** `DexcomStatusResponse`, `conn.last_sync_at.isoformat`, `db.execute`, `res.scalar_one_or_none`, `select`, `select(DexcomConnection).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

[Přezkoumaná implementace provideru a handlerů](../../technika/dexcom-share-provider.md) upřesňuje i souhlasovou dependency POST, nutnost klíče pro DELETE a přímé čtení GET bez klíče. connected označuje lokální aktivní propojení; není to ověření čerstvého měření.
