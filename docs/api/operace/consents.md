# API — consents

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace. Text za **Deklarovaný popis:** je doslovně převzatý popis trasy z kódu backendu. Symboly, datované poznámky a věty o dalším postupu v něm napsal autor kódu; nejsou to značky stavu této dokumentace. Výjimkou je věta o stavu textů souhlasů v popisu aktuálních textů: je upravená ke stavu vydání Sestavy 1.0.0 (texty jsou vydané).

<a id="api-b807348694192059"></a>
## GET `/api/v1/consents`

**ID:** `API-b807348694192059`. **Účel podle kontraktu:** Get Consents.

**Implementace:** `routers.consents.get_consents` v `backend/routers/consents.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** GET /api/v1/consents — stav souhlasu per účel pro current_usera.

**18. 9. 2026 — VARIANTA C3.** K seznamu přibylo `zastavene_ucely`:
účely, u kterých uplynula lhůta na potvrzení nového znění a zpracování
se proto **zastavilo**. 🔴 Bez toho by se zastavilo **potichu** a člověk
by viděl jen to, že mu něco přestalo fungovat.
⏸️ Dokud je `RECONSENT_ZASTAVIT_PO_LHUTE` vypnuté, je ten seznam
⭐ **vždycky prázdný**.
⭐ Alarmové účely se v něm ⛔ objevit **nemohou** — nejsou v
`ZASTAVITELNE_PO_LHUTE` a hlídá to samostatná pojistka.

Značky z komentářů kódu jsou v citacích vynechané.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [ConsentStatusResponse](../schema/ConsentStatusResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `(lh.zbyva_dnu or {}).items`, `ConsentItem`, `ConsentStatusResponse`, `LhutaInfo`, `ZastavenyUcel`, `lhuta_prehled`, `service.get_status`, `sorted`, `status_map.items`, `zastavene.items`, `zastavene_ucely`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-e0b839181d82399e"></a>
## GET `/api/v1/consents/texts`

**ID:** `API-e0b839181d82399e`. **Účel podle kontraktu:** Veřejné texty souhlasů (D-01) — pro registraci/wizard.

**Implementace:** `routers.consents.get_consent_texts` v `backend/routers/consents.py`. **Ve schématu:** ano.

**Přístup:** Bez rozpoznané společné uživatelské dependency; ověřit token/ochranu v handleru nebo frameworku..

**Deklarovaný popis:** Aktuální texty souhlasů pro daný jazyk + verze + hash každého textu.

**Veřejné** (texty nejsou citlivé) — jdou zobrazit i před registrací. Zdroj =
``backend/data/consent_texts.json`` (K0 severka: swappable, NE hardcoded v appce).
Klient si uloží ``version`` + ``text_hash``, na které kýval, a pošle je do
``POST /consents``. Texty jsou **v provozu od 23. 9. 2026** rozhodnutím
majitele (do té doby tu stálo „DRAFT k právní verifikaci"); texty
jsou vydané tak, jak jsou.

**18. 9. 2026 — ⭐ POZITIVNÍ DETEKCE + HLASITÝ STAV.**
🔴 Nález 17. 9.: účel ``report_sharing`` existuje ve výčtu, ⛔ ale text
pro něj ⛔ **nikdo nenapsal**. Dřív o tom tenhle endpoint **mlčel** —
prostě ten klíč v ``purposes`` nebyl a nikdo se nedozvěděl proč.

⇒ Nově:
* ⭐ ``purposes`` obsahuje ⛔ **jen účely s prokazatelným textem**
  (⛔ ne „co je náhodou v JSON") — zástupné „TBD" ⛔ neprojde;
* ``ucely_bez_textu`` říká **nahlas**, co chybí a proč;
* ⭐ ``uplny`` je ta zelená, na kterou se dá spolehnout.

⛔ **Nevymýšlí se tu žádné znění.** Chybějící text může doplnit ⛔ jen
člověk do ``backend/consent_texts.json`` (+ ``seed_consent_versions.py``).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `locale` | query | ne | string; max. délka 10, výchozí `"cs"` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `data is None`
- `not ma_text(purpose, pouzity)`

**Návaznosti:** `chosen.items`, `data.get`, `entry.get`, `f'{title}\n\n{body}'.strip`, `f'{title}\n\n{body}'.strip().encode`, `hashlib.sha256`, `hashlib.sha256(f'{title}\n\n{body}'.strip().encode('utf-8')).hexdigest`, `locales.get`, `ma_text`, `nacti_katalog`, `ucely_bez_textu`, `verze_ucelu`, `vybrany_locale`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-668ada60ffd1a6a4"></a>
## POST `/api/v1/consents`

**ID:** `API-668ada60ffd1a6a4`. **Účel podle kontraktu:** Grant Consent.

**Implementace:** `routers.consents.grant_consent` v `backend/routers/consents.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** POST /api/v1/consents — udělí souhlas current_usera pro daný účel.

**Tělo:** povinné.
- `application/json`: [ConsentGrantRequest](../schema/ConsentGrantRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [ConsentItem](../schema/ConsentItem.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=409, detail=f'consent_version_invalid:{e}')`
- `HTTPException(status_code=409, detail={'code': 'consent_text_missing', 'purpose': e.purpose, 'duvod': e.duvod, 'zprava': 'Pro tenhle účel zatím není znění souhlasu. Dokud ho nemáme, aplikace ho nesmí nabízet ani uložit — souhlas s textem, který jste neviděl(a), by nebyl platný.'})`

**Návaznosti:** `_row_to_item`, `service.grant`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-8a7b91e7aba0718b"></a>
## POST `/api/v1/consents/{purpose}/revoke`

**ID:** `API-8a7b91e7aba0718b`. **Účel podle kontraktu:** Revoke Consent.

**Implementace:** `routers.consents.revoke_consent` v `backend/routers/consents.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** POST /api/v1/consents/{purpose}/revoke — odvolá souhlas pro daný účel.

🔴 U ``third_party_integrations`` s aktivní integrací vrací **409**
``revoke_stops_data_collection`` i se seznamem toho, co se vypne.
Klient musí poslat ``{"potvrzuji_vypnuti_sberu": true}``.

⚠️ ⛔ Tenhle endpoint sám ⛔ NEMÁ ``require_consent`` — *cestu VEN
nikdy nezamykej.* Odvolat souhlas musí jít vždycky.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `purpose` | path | ano | [ConsentPurpose](../schema/ConsentPurpose.md) | Neuveden samostatně ve schématu. |

**Tělo:** nepovinné.
- `application/json`: [RevokeBody](../schema/RevokeBody.md) nebo null

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [ConsentItem](../schema/ConsentItem.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=409, detail={'code': 'revoke_stops_data_collection', 'aktivni_integrace': e.aktivni_integrace, 'zastavi_se': dopad['zastavi_se'], 'nejiste': dopad['nejiste'], 'zprava': 'Odvoláním souhlasu se zastaví sběr dat z připojených zdrojů. Pokud je to váš jediný zdroj glykémie, přestanou se vyhodnocovat i noční alarmy. Potvrďte opakováním požadavku s {"potvrzuji_vypnuti_sberu": true}.'})`

**Návaznosti:** `_row_to_item`, `popis_dopadu`, `service.revoke`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

