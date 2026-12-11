# API — auth

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-a9fe6cce1db098e1"></a>
## POST `/api/v1/auth/login`

**ID:** `API-a9fe6cce1db098e1`. Vlastník: backend / přihlášení. Platnost: [evidence vydání](../../zmeny/vydani.md). Kontrola 17. října 2026 původního handleru a služby; ASGI uvnitř procesu a RAM SQLite, bez živé instance.

Povinné JSON tělo [LoginRequest](../schema/LoginRequest.md): e-mail a heslo. Pydantic kontroluje strukturu a normalizuje e-mail; služba ověřuje heslo a aktivní účet. Úspěch zakládá novou relaci a commitne token i audit. Opakovaný login tvoří další relaci.

200 vrací [TokenResponse](../schema/TokenResponse.md) s access_token, token_type a refresh_expires_at. Cookie refresh_token má HttpOnly, Secure, SameSite=Strict, Path=/ a Max-Age podle skutečné vrácené platnosti. JSON neobsahuje obnovovací tajemství. Žádné stránkování ani obecný idempotency key.

401 označuje nepoužitelný přístup (v backendu 1.56.5 a starších i neaktivní účet); backend 1.56.6 (nasazený 25. 11. 2026) i dnes nasazený backend 1.56.11 (8. 12. 2026, Sestava 1.0.0) vrací neaktivnímu účtu se správným heslem 403 s kódem `account_deactivated` v poli `error`. 422 může vzniknout při strukturální validaci a 429 při limitu 5 požadavků za 60 s/IP. Chyby DB a okolních služeb mohou vést k serverové chybě; ochrana zápisu platí jen pro posun již ověřeného refresh. Konkrétní obecný chybový obal určuje middleware celé aplikace.

**Návaznosti:** routers.auth.login → AuthService.login → tokenový repozitář; cookie helper a iso_utc. [Úplný průchod, pole, opakování a souběh](../../technika/platnost-prihlaseni-server.md) · [Přesná symbolová reference](../../reference/backend/platnost-prihlaseni.md).

<a id="api-d814a93629a4afd0"></a>
## POST `/api/v1/auth/register`

**ID:** `API-d814a93629a4afd0`. **Účel:** Registrace prvního správce, účtu z pozvánky domácnosti nebo účtu ve veřejném či studijním režimu podle skutečného pořadí větví.

**Implementace:** `routers.auth.register` v `backend/routers/auth.py`. **Ve schématu:** ano.

**Přístup:** Veřejná operace bez předchozí Bearer identity, se společným registračním rate limiterem. O přijetí rozhoduje stav serveru, kód a konfigurační větve.

**Chování:** Nejprve se vždy zkusí první správce na úplně prázdném serveru. V současném kódu repozitáře (R3-8) vznikne jen s jednorázovým instalačním kódem z logu serveru v `invite_code`. Bez platného kódu vrátí 403 s vysvětlením, pokud jsou veřejná i studijní registrace vypnuté; jinak žádost pokračuje běžnou cestou a správce nevznikne. Server s účty první větev hned opustí. Se zadaným kódem následuje pozvánka domácnosti, potom veřejná registrace, studijní registrace, odmítnutí nepoužitelného kódu 403 nebo bezkódové zavřené registrace 404. První dvě větve nejsou podmíněné veřejným ani studijním flagem. Neplatný household kód může při zapnuté veřejné registraci pokračovat self-signupem. Úspěšné vyřízení vrací obecnou 202 bez automatického přihlášení. Backend 1.52.0 (nasazený 30. října 2026) instalační kód ještě nevyžadoval; kontrolu přinesl backend 1.53.0, nasazený 1. listopadu 2026 ([stav vydání](../../zmeny/vydani.md#run5-nenasazeno)). [Průchod domácnosti a souběh](../domacnost.md) · [Instalační kód](../../reference/backend/instalacni-kod.md).

**Rozsah kontraktu:** Popisek operace zaregistrovaný ve zdroji nevyjadřuje celé pořadí handleru. Tento výklad popisuje aktuální implementaci; nejde o nový runtime export celé aplikace.

**Tělo:** povinné.
- `application/json`: [RegisterRequest](../schema/RegisterRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 202 | Registrace přijata | `application/json`: typ schématem neurčen |
| 403 | Zadaný kód nevyřídila domácnost, veřejná ani studijní větev; případně neplatný studijní kód. Na prázdném serveru v současném kódu také chybějící, špatný nebo neaktivní instalační kód či jiná než vyhrazená adresa (deklarace dekorátoru tyto důvody neuvádí) | chybový detail v `error` |
| 404 | Server není prázdný, registrace je zavřená a nebyl zadán kód | chybový detail |
| 422 | Slabé heslo nebo neplatný e-mail | bez popsaného schématu těla |
| 429 | Příliš mnoho pokusů — zkuste za minutu | bez popsaného schématu těla |

202 je neenumerující přijetí žádosti, nikoli potvrzení nového účtu. Chyby validace, rate limiteru, DB nebo navazujících služeb mají vlastní hranice; obecná 202 se neposílá místo každé výjimky.

**Rozhodovací místa handleru:**
- Výsledek `register_first_admin`, volaný s kódem i bez něj; prázdnost se ve službě znovu kontroluje pod transakčním zámkem a instalační kód ověřuje `setup_token_service.over`.
- Zadaný kód a výsledek `register_household`.
- `settings.enable_registration`, potom `settings.study_mode`, nakonec rozdíl mezi nepoužitelným kódem a žádostí bez kódu.

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail='Neplatná, prošlá, použitá nebo zrušená pozvánka.')`
- `HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail='Not found')`

**Návaznosti:** `service.register_first_admin`, `service.register_household`, `service.register` a `service.register_study`.

**Opakování, transakce a souběh:** Účetní zápisy a spotřebu kódu commituje zvolená služba. Duplicitní e-mail nevytváří další účet a v pozvánkových větvích nespálí kód, ale může vytvořit další audit. Household a studijní pozvánka mají odlišné zámkové podmínky; samotná 202 neprokazuje obecnou idempotenci ani stejné chování při souběhu. Podmínky jsou v [technickém průchodu](../../technika/domacnost-pozvanky-a-prvni-spravce.md).

<a id="api-87076110ab88d767"></a>
## POST `/api/v1/auth/study/invite`

**ID:** `API-87076110ab88d767`. **Účel podle kontraktu:** Studijní režim: vytvoř zvací kód (admin).

**Implementace:** `routers.auth.create_study_invite` v `backend/routers/auth.py`. **Ve schématu:** ano.

**Přístup:** get_current_user; require_admin.

**Deklarovaný popis:** Vytvoří jednorázový zvací kód pro studijního účastníka. Plaintext kód se vrací JEDNOU — admin ho bezpečně předá. V DB je jen SHA-256 hash. Jen STUDY_MODE=true + admin.

**Tělo:** povinné.
- `application/json`: [StudyInviteCreateRequest](../schema/StudyInviteCreateRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Kód vytvořen (plaintext jednou) | `application/json`: [StudyInviteCreateResponse](../schema/StudyInviteCreateResponse.md) |
| 403 | Není admin | bez popsaného schématu těla |
| 404 | Studijní režim není zapnutý | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `StudyInviteCreateResponse`, `_require_study_mode`, `create_invite`, `db.commit`, `invite.expires_at.isoformat`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-0bb71d3e3a2ef9df"></a>
## GET `/api/v1/auth/study/invites`

**ID:** `API-0bb71d3e3a2ef9df`. **Účel podle kontraktu:** Studijní režim: seznam zvacích kódů (admin, BEZ plaintextu).

**Implementace:** `routers.auth.list_study_invites` v `backend/routers/auth.py`. **Ve schématu:** ano.

**Přístup:** get_current_user; require_admin.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Seznam kódů (metadata, bez kódů) | `application/json`: pole: [StudyInviteItem](../schema/StudyInviteItem.md) |
| 403 | Není admin | bez popsaného schématu těla |
| 404 | Studijní režim není zapnutý | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `(await db.execute(select(StudyInvite).order_by(StudyInvite.created_at.desc()))).scalars`, `(await db.execute(select(StudyInvite).order_by(StudyInvite.created_at.desc()))).scalars().all`, `StudyInvite.created_at.desc`, `StudyInviteItem`, `_require_study_mode`, `db.execute`, `r.created_at.isoformat`, `r.expires_at.isoformat`, `r.used_at.isoformat`, `select`, `select(StudyInvite).order_by`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-43d75ccae7f5e721"></a>
## POST `/api/v1/auth/refresh`

**ID:** `API-43d75ccae7f5e721`. Vlastník: backend / přihlášení. Platnost: [evidence vydání](../../zmeny/vydani.md). Kontrola 17. října 2026 původního handleru a služby; ASGI uvnitř procesu a RAM SQLite, bez živé instance.

Vstup je cookie refresh_token. Bearer ani JSON token ji nenahrazuje. Server hledá neodvolaný otisk s expirací přísně po nynějším čase a aktivního vlastníka. Vydá nový access a může prodloužit stejnou relaci; případnou chybu prodloužení ošetří rollbackem a vrátí staré datum. Neotáčí tajemství.

200 vrací [TokenResponse](../schema/TokenResponse.md) s access_token, token_type a refresh_expires_at. Cookie refresh_token má HttpOnly, Secure, SameSite=Strict, Path=/ a Max-Age podle skutečné vrácené platnosti. JSON neobsahuje obnovovací tajemství. Žádné stránkování ani obecný idempotency key.

401 označuje nepoužitelný přístup; 422 může vzniknout při strukturální validaci a 429 při limitu 30 požadavků za 60 s/IP. Chyby DB a okolních služeb mohou vést k serverové chybě; ochrana zápisu platí jen pro posun již ověřeného refresh. Konkrétní obecný chybový obal určuje middleware celé aplikace.

**Návaznosti:** routers.auth.refresh → AuthService.refresh → tokenový repozitář; cookie helper a iso_utc. [Úplný průchod, pole, opakování a souběh](../../technika/platnost-prihlaseni-server.md) · [Přesná symbolová reference](../../reference/backend/platnost-prihlaseni.md).

<a id="api-66ebac9459f05830"></a>
## POST /api/v1/auth/logout

Identita API-66ebac9459f05830, implementace routers.auth.logout. [Úplný aktuální kontrakt odhlášení](../odhlaseni.md) uvádí vlastnictví, cookie/tělo, chyby, opakování, verzi a ověření. Změna U7 patří k pracovnímu backendu 1.39.0; nasazení se dokládá zvlášť.

Bearer je volitelný; neprázdná cookie refresh_token předchází tělu [LogoutRequest](../schema/LogoutRequest.md). Běžné dokončení vrací 200 message, neplatné tělo 422. Další chyby mohou zabránit i smazání cookie. OpenAPI security samotné nedokládá povinný Bearer; auto_error=False je ověřeno průchodem.

<a id="api-413f053051f94323"></a>
## GET `/api/v1/auth/me`

**ID:** `API-413f053051f94323`. **Účel podle kontraktu:** Aktuální uživatel.

**Implementace:** `routers.auth.me` v `backend/routers/auth.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vrátí profil přihlášeného uživatele.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Profil uživatele | `application/json`: [UserRead](../schema/UserRead.md) |
| 401 | Neautorizováno | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `UserRead.model_validate`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-dfc27327fffbea21"></a>
## POST `/api/v1/auth/device-token`

**ID:** `API-dfc27327fffbea21`. **Účel podle kontraktu:** Generate long-lived device token.

**Implementace:** `routers.auth.create_device_token` v `backend/routers/auth.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Creates a 365-day JWT for IoT devices (Garmin widget). Requires valid access token (logged-in user).

**Tělo:** povinné.
- `application/json`: [DeviceTokenRequest](../schema/DeviceTokenRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [DeviceTokenResponse](../schema/DeviceTokenResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `DeviceTokenResponse`, `create_access_token`, `datetime.now`, `db.commit`, `device_token_service.new_jti`, `device_token_service.register_issued_token`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-a0a2cc7c212d6754"></a>
## GET `/api/v1/auth/device-tokens`

**ID:** `API-a0a2cc7c212d6754`. **Účel podle kontraktu:** Moje spárovaná zařízení.

**Implementace:** `routers.auth.list_device_tokens` v `backend/routers/auth.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Seznam vydaných device tokenů (hodinky). Obsahuje i odvolané, ať je vidět historie. ⚠️ Tokeny vydané před zavedením evidence (bez `jti`) tady NEJSOU a odvolat je nelze — poznají se právě tím, že chybí.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [DeviceTokenItem](../schema/DeviceTokenItem.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `DeviceTokenItem.model_validate`, `device_token_service.list_for_user`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-3857ccb3a0f01ad1"></a>
## DELETE `/api/v1/auth/device-tokens/{token_id}`

**ID:** `API-3857ccb3a0f01ad1`. **Účel podle kontraktu:** Odpojit zařízení.

**Implementace:** `routers.auth.revoke_device_token` v `backend/routers/auth.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Odvolá device token. Hodinky pak dostanou 401 a vyzvou k novému spárování.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `token_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 404 | Zařízení neexistuje nebo nepatří tomuto účtu | bez popsaného schématu těla |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not revoked`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=404, detail=AppError.NOT_FOUND)`

**Návaznosti:** `db.commit`, `device_token_service.revoke`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-5fd9e6fcccc4dd30"></a>
## POST `/api/v1/auth/change-password`

**ID:** `API-5fd9e6fcccc4dd30`. **Účel podle kontraktu:** Změna hesla.

**Implementace:** `routers.auth.change_password` v `backend/routers/auth.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Ověří současné heslo a nastaví nové (bcrypt). Vyžaduje přihlášení. Hesla se nikde nelogují.

**Tělo:** povinné.
- `application/json`: [ChangePasswordRequest](../schema/ChangePasswordRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Heslo bylo změněno | `application/json`: typ schématem neurčen |
| 400 | Současné heslo není správné nebo je nové stejné | bez popsaného schématu těla |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 422 | Nové heslo je příliš krátké (min 8 znaků) | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=422, detail=str(_pw_err))`

**Návaznosti:** `service.change_password`, `validate_password`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.
