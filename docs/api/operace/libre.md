# API Libre: připojení, odpojení a stav

[API rozcestník](../README.md) · [Serverový průchod](../../technika/libre-server.md) · [Reference](../../reference/backend/libre-server.md)

Všechny tři operace jsou registrované pod /api/v1/libre, používají aktuálního uživatele a nemají stránkování. Původní handlery byly vykonány přímo se syntetickými závislostmi; celé HTTP middleware, skutečné JWT a souhlasové vynucení nebyly spuštěny.

<a id="api-5fda773d77c6e3c3"></a>

## POST `/api/v1/libre/connect`

**ID:** API-5fda773d77c6e3c3. Připojí serverovou cestu pod aktuálním uživatelem.

**Vstup:** povinný JSON [LibreConnectRequest](../schema/LibreConnectRequest.md), uživatelská autentizace, šifrovací klíč a souhlasová brána third_party_integrations podle společné konfigurace. Bez query parametrů.

**Výsledek:** 200 [LibreConnectResponse](../schema/LibreConnectResponse.md). 409 LLU_MULTIPLE_PATIENTS / 422 LLU_PATIENT_NOT_FOUND mají error/message/patients s patient_id a initials; volba se neuloží. 401 BAD_CREDENTIALS, 502 LIBRE_UNAVAILABLE pro mapovaný ValueError, 500 při chybějícím klíči. Neplatné schéma má frameworkovou 422, odlišnou od neplatné volby. Další DB chyby handler sám nemapuje.

**Opakování:** úspěch přepisuje vazbu a může změnit osobu. Login/seznam předchází šifrování a commitu; cache vzniká po commitu. Staré metadata a last_sync zůstávají. Souběh není atomický upsert.

**Klient:** mobilní LibreLinkUpService, podle operace _pushCredentialsToServer, _deleteCredentialsFromServer a fetchServerPatientStatus. 144 serverových kontrol dokumentačního ověření není 144 živých API volání.

<a id="api-5843930485873f96"></a>

## DELETE `/api/v1/libre/disconnect`

**ID:** API-5843930485873f96. Odpojí serverovou cestu bez souhlasové brány.

**Vstup:** bez těla a parametrů, autentizace a šifrovací dependency, bez souhlasové brány.

**Výsledek:** 204 bez těla, i při neexistujícím řádku. Bez klíče 500; DB výjimky handler nezachytává.

**Účinky:** is_active=False, vyprázdnění šifrovaných údajů, patient_id=None, commit, potom vymazání cache/stavu. Historie, region a sensor_* zůstanou. Opakování zachová odpojení a může změnit updated_at. Nevypíná telefon ani nezruší již rozpracovaný serverový síťový pokus.

**Klient:** mobilní LibreLinkUpService, podle operace _pushCredentialsToServer, _deleteCredentialsFromServer a fetchServerPatientStatus. 144 serverových kontrol dokumentačního ověření není 144 živých API volání.

<a id="api-19a1684d6559aad5"></a>

## GET `/api/v1/libre/status`

**ID:** API-19a1684d6559aad5. Čte stav přímo z DB bez šifrovacího klíče.

**Vstup:** bez těla a parametrů, autentizace. Nevyžaduje šifrovací klíč ani souhlasovou bránu.

**Výsledek:** 200 [LibreStatusResponse](../schema/LibreStatusResponse.md). Nepřipojení je connected=False, nikoli 404, a ostatní pole None. Aktivní řádek vrací DB metadata a procesní stav bez volání poskytovatele.

**Účinky a čas:** pouze čtení. Connected není čerstvost, last_sync není čas měření a patient_status nemusí reflektovat poslední síťovou chybu. Po restartu je stav osoby neznámý do nové aktualizace; checked_at se neposílá.

**Klient:** mobilní LibreLinkUpService, podle operace _pushCredentialsToServer, _deleteCredentialsFromServer a fetchServerPatientStatus. 144 serverových kontrol dokumentačního ověření není 144 živých API volání.

## Syntetický příklad volby

Po 409 klient zobrazí například patient-a / A. N. a patient-b / B. N.; vybranou hodnotu pošle znovu jako patient_id. Jde o smyšlenou nabídku. Connected=True potom potvrzuje uložení spojení, nové měření se kontroluje zvlášť.

LibrePatientOption je vlastní model zdroje, ale HTTPException sestavuje dict bez tohoto response_model. Nemá proto stránku komponenty OpenAPI, je však součástí [úplné reference](../../reference/backend/libre-server.md).
