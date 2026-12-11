# API — export_report

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace. Text za **Deklarovaný popis:** je doslovně převzatý popis trasy z kódu backendu. Symboly, datované poznámky a věty o dalším postupu v něm napsal autor kódu; nejsou to značky stavu této dokumentace.

<a id="api-5a1d8d545afbd271"></a>
## GET `/api/v1/export/report-data`

**ID:** `API-5a1d8d545afbd271`. **Účel podle kontraktu:** Complete data for PDF report (M150).

**Implementace:** `routers.export_report.get_report_data` v `backend/routers/export_report.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Returns all metrics needed for PDF report generation in Flutter.

L-05 (AUDIT-CODEX-3 2026-07): tenky wrapper — kompletni vypocet zije ve
sdilenem jadru build_report_data (drive zde ~1800 radku, ktere melo
get_report_data_internal zduplikovane a obe kopie se rozjizdely).
Chovani endpointu beze zmeny: zadny snapshot, zadny trend blok,
kooperativni cancellation pres request.is_disconnected().

2026-08-04: vysledek jde pres sdilenou cache jadra (viz
``build_report_data_cached``) — stejny nahled se uz nepocita dvakrat a
nasledne otevreni odkazu na HTML report si tuhle praci prevezme.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [ReportDataResponse](../schema/ReportDataResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `build_report_data_cached`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-567217becfa9a018"></a>
## GET `/api/v1/export/agp-data`

**ID:** `API-567217becfa9a018`. **Účel podle kontraktu:** AGP percentile data for chart (M150bc).

**Implementace:** `routers.export_report.get_agp_data` v `backend/routers/export_report.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Calculates AGP percentiles (5/25/50/75/95) for each 15-min block over 24h
(B21.4: time-weighted, slot only with data from >= 7 different days).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [AGPDataPoint](../schema/AGPDataPoint.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not readings`

**Návaznosti:** `AGPDataPoint`, `GlucoseReading.timestamp.asc`, `_agp_body`, `_apply_cgm_sources`, `_report_tz_var.set`, `datetime.now`, `db.execute`, `logger.info`, `resolve_user_timezone`, `result.fetchall`, `select`, `select(GlucoseReading.value, GlucoseReading.timestamp).where`, `select(GlucoseReading.value, GlucoseReading.timestamp).where(GlucoseReading.user_id == current_user.id, GlucoseReading.timestamp >= since, GlucoseReading.timestamp < _agp_now, *CGM_SENSOR_ONLY).order_by`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-5401d272f0cf98de"></a>
## GET `/api/v1/export/unused-sources-with-data`

**ID:** `API-5401d272f0cf98de`. **Účel podle kontraktu:** Přípravný dotaz exportu: nepoužívané zdroje, které mají data v období.

**Implementace:** `routers.export_report.get_unused_sources_with_data` v `backend/routers/export_report.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** ⭐ Mobil se před ``POST /export/generate`` ptá: „Jsou v období data ze
zařízení, která má uživatel nastavená jako nepoužívaná?"

Vrací zdroje, které jsou SOUČASNĚ:
  * s ``intent`` ``dont_use`` / ``pause`` — tj. ``is_watched(own)`` je
    False (⭐ helper registru, pravidlo se tu ⛔ neopisuje), a zároveň
  * mají v exportovaném období (``days`` zpět, STEJNÉ okno jako report —
    ``_export_period_bounds``) aspoň jeden den s daty
    (``days_with_data`` = přesný počet dnů, ``count_data_days`` registru).

⭐ Prázdný seznam = „není se na co ptát" ⇒ mobil ⛔ neukáže dialog.
🔴 FAIL-SAFE: selhání dotazu na jeden zdroj ⇒ ten zdroj se vynechá +
``logger.exception``; selhání okna/záměrů ⇒ prázdný seznam. ⛔ Nikdy 500
(mobil je stejně fail-open s timeoutem 6 s — proto je dotaz LEVNÝ: jen
záměry + pár ``count`` dotazů pro nehlídané zdroje, ⛔ žádný výpočet
reportu).

Kontrakt (opsaný z mobilu, ⛔ neměnit názvy):
``{"sources":[{"key":"garmin","label":"Hodinky Garmin","intent":"dont_use","days_with_data":12}]}``
``label`` = ``device_label`` registru — tímtéž jménem pak zpráva říká,
co bylo vynecháno.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [UnusedSourcesWithDataResponse](../schema/UnusedSourcesWithDataResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `_wsr_u.is_watched(own)`
- `n_days <= 0`

**Návaznosti:** `UnusedSourceWithData`, `UnusedSourcesWithDataResponse`, `_export_period_bounds`, `_wsr_u.all_sources`, `_wsr_u.device_label`, `_wsr_u.is_watched`, `_wsr_u.user_wearable_sources`, `db.rollback`, `logger.exception`, `out.append`, `ownership.get`, `spec.count_data_days`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-a1c1de9606e039af"></a>
## GET `/api/v1/export/period`

**ID:** `API-a1c1de9606e039af`. **Účel podle kontraktu:** Období reportu podle zóny profilu (dialog před exportem).

**Implementace:** `routers.export_report.get_export_period` v `backend/routers/export_report.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** ⭐ B31.4: dialog „Report pokryje období" dřív počítal dny z data
TELEFONU, server ze zóny v PROFILU ⇒ u jiné zóny telefonu (cesta) se
data lišila. Teď appka bere období odsud — tatáž funkce okna jako report
(``_export_period_bounds``). Levné: jen profil, žádný výpočet reportu.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `_export_period_bounds`, `export_period_payload`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-73f957b526eb0fb0"></a>
## POST `/api/v1/export/generate`

**ID:** `API-73f957b526eb0fb0`. **Účel podle kontraktu:** Generate report token (M150g).

**Implementace:** `routers.export_report.generate_report` v `backend/routers/export_report.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Vytvoří unikátní token pro přístup k HTML/PDF reportu (bez přihlášení).

D-05 + AUD7-005 (audit Codex #7, 2026-07): TTL je konfigurovatelné přes
settings.report_token_ttl_hours (env REPORT_TOKEN_TTL_HOURS). Default zkrácen
na 48 h (dřív 168 h / 7 dní) — bearer PHI odkaz žije kratší dobu. Token je
bearer PHI: do DB jde JEN jeho SHA-256 hash (plaintext se vrací klientovi jen
jednou zde v odpovědi), po revokaci (POST /export/tokens/{id}/revoke) vrací
public read 404 a každé otevření se audituje ('report.viewed').
Rate limit na /report/{token}: ✅ hotovo (S-02, ``middleware.rate_limit.
public_report_rate_limit`` — 60/min na IP + 30/min na token).

⭐ 2026-09-09 — volitelné tělo ``{"exclude_sources": ["garmin"]}`` (mobil
APK 1.2.0+4, dialog „Zahrnout / Vynechat"). ``days`` zůstává QUERY
parametr (⛔ ne v těle), přesně jako dosud.

🔴 PODMÍNKA BEZPEČNÉHO NASAZENÍ: chybějící tělo NEBO prázdný seznam =
PŘESNĚ dnešní chování (``excluded_sources`` na tokenu zůstane NULL a
report se staví beze změny). Starší APK tělo neposílá ⇒ ⛔ nic se mu
nemění; nové APK při „Zahrnout" tělo taky neposílá.

Neznámý klíč ⇒ 422 (⛔ ne tiché ignorování) a token se NEzaloží.

**18. 9. 2026 — ``sharing_acknowledged`` v těle.** Vydání odkazu už
⛔ není za souhlasem ``report_sharing`` (ten účel byl odebrán), ⭐ ale za
**potvrzením úkonu pokaždé znovu**. ``false`` ⇒ 422 a token ⛔ nevznikne;
``true`` ⇒ čas se zapíše na token; **chybí ⇒ nevíme, ⛔ NEBLOKUJE**
(APK ≤ 1.9.0+15 pole neposílá a ⛔ nesmí přijít o zprávu pro lékaře).
Podrobně: ``_potvrzeni_sdileni``.
🔎 **23. 9. 2026 — ``sharing_ack_client`` v těle** (verze APK, tentýž
řetězec jako ``app_version`` v heartbeatu): KDO potvrzení tvrdí ⇒ které
znění věty člověk viděl. Zapíše se jen spolu s potvrzením; **chybí ⇒
NULL = nevíme, ⛔ NEBLOKUJE, ⛔ žádný default**. Viz ``_kdo_potvrdil``.

⚠️ SERVER VOLBU ⛔ NEUKLÁDÁ jako preferenci — platí jen pro TENHLE JEDEN
export. Zapisuje se POUZE na token (``report_tokens.excluded_sources``),
protože report se staví až při otevření odkazu (``/report/{token}``), ne
tady. ⭐ Trvalá volba je ``intent`` v ``user_data_sources`` (PUT
/data-sources) a ⛔ nesmí vzniknout druhá pravda — proto se sem
``user_data_sources`` ani nečte, ani nepíše. Vynechání je pak ve zprávě
NAPSANÉ (věta v sekci „Zdroje dat", viz ``build_report_data``).

Značky z komentářů kódu jsou v citacích vynechané.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 7, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** nepovinné.
- `application/json`: [ExportGenerateBody](../schema/ExportGenerateBody.md) nebo null

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [GenerateReportResponse](../schema/GenerateReportResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `GenerateReportResponse`, `ReportToken`, `_kdo_potvrdil`, `_potvrzeni_sdileni`, `_validate_exclude_sources`, `base.replace`, `datetime.now`, `db.add`, `db.commit`, `db.execute`, `db.refresh`, `expires.isoformat`, `hashlib.sha256`, `hashlib.sha256(token.encode('utf-8')).hexdigest`, `sa_delete`, `sa_delete(ReportToken).where`, `secrets.token_urlsafe`, `str(request.base_url).rstrip`, `timedelta`, `token.encode`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-e5c595d0e9662a16"></a>
## GET `/api/v1/export/tokens`

**ID:** `API-e5c595d0e9662a16`. **Účel podle kontraktu:** Seznam vydaných odkazů na zprávu.

**Implementace:** `routers.export_report.list_report_tokens` v `backend/routers/export_report.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Odkazy, které tenhle uživatel vydal — ⭐ včetně těch mrtvých.

🔴 **PROČ TENHLE ENDPOINT VZNIKL (19. 9. 2026):** `POST
/export/tokens/{id}/revoke` existoval od července, ⛔ ale appka to `id`
⛔ neměla odkud vzít ⇒ **zneplatnit rozdaný odkaz nešlo**. A právě to
je podle právního rozboru *„nejcitlivější věta celého souhlasu"*:
odvolání souhlasu ⛔ samo nezneplatní odkazy, které už byly vydány —
na to je **samostatná akce**. Ta akce ⛔ neměla UI.

⭐ **Vrací i vypršelé a zneplatněné.** ⛔ Nefiltruje se to, protože
*„komu jsem co poslal"* je otázka na **historii**, ⛔ ne na aktuální
stav. ⚠️ Vypršelé se ale z DB samy uklízejí při každém `generate`
(`DELETE ... WHERE expires_at < now`) ⇒ seznam je krátký sám od sebe.

⛔ **Žádná zdravotní data**: čísla, časy a klíče zdrojů typu `garmin`.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [VydaneOdkazyResponse](../schema/VydaneOdkazyResponse.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `hodnota is None`
- `rt.revoked_at is not None`
- `vyprsi <= now`

**Návaznosti:** `(await db.execute(select(ReportToken).where(ReportToken.user_id == current_user.id).order_by(ReportToken.created_at.desc()).limit(100))).scalars`, `(await db.execute(select(ReportToken).where(ReportToken.user_id == current_user.id).order_by(ReportToken.created_at.desc()).limit(100))).scalars().all`, `(hodnota if hodnota.tzinfo else hodnota.replace(tzinfo=timezone.utc)).isoformat`, `ReportToken.created_at.desc`, `VydaneOdkazyResponse`, `VydanyOdkaz`, `_kdy`, `datetime.now`, `db.execute`, `hodnota.replace`, `out.append`, `rt.expires_at.replace`, `select`, `select(ReportToken).where`, `select(ReportToken).where(ReportToken.user_id == current_user.id).order_by`, `select(ReportToken).where(ReportToken.user_id == current_user.id).order_by(ReportToken.created_at.desc()).limit`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-907b8d4d7ee7015c"></a>
## POST `/api/v1/export/tokens/{token_id}/revoke`

**ID:** `API-907b8d4d7ee7015c`. **Účel podle kontraktu:** Revoke public report token (D-05).

**Implementace:** `routers.export_report.revoke_report_token` v `backend/routers/export_report.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** D-05 (AUDIT-CODEX 2026-07): zneplatní public report token (bearer PHI).

Auth = VLASTNÍK tokenu (token_id musí patřit current_user, jinak 404 —
neprozrazujeme cizí id). Po revokaci vrací public read (/report/{token}) 404.
Idempotentní: opětovná revokace nechá původní revoked_at a jen ho vrátí.
Revokace + audit 'report.revoked' jsou v JEDNÉ transakci (atomicky).

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `token_id` | path | ano | integer | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [RevokeReportTokenResponse](../schema/RevokeReportTokenResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not rt`
- `rt.revoked_at is None`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=404, detail='Token nenalezen')`

**Návaznosti:** `AuditService`, `AuditService(db).log`, `RevokeReportTokenResponse`, `datetime.now`, `db.commit`, `db.execute`, `invalidate_report_cache`, `request.headers.get`, `result.scalar`, `rt.revoked_at.isoformat`, `select`, `select(ReportToken).where`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-ecb3d0a4883354d9"></a>
## GET `/api/v1/export/csv/cgm`

**ID:** `API-ecb3d0a4883354d9`. **Účel podle kontraktu:** Export CGM data as CSV (M150r).

**Implementace:** `routers.export_report.export_cgm_csv` v `backend/routers/export_report.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Export CGM readings as CSV file.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 1, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `GlucoseReading.timestamp.asc`, `StreamingResponse`, `_report_tz_var.set`, `csv.writer`, `datetime.now`, `datetime.now().strftime`, `db.execute`, `io.StringIO`, `iter`, `output.getvalue`, `output.seek`, `r.timestamp.isoformat`, `resolve_user_timezone`, `result.scalars`, `result.scalars().all`, `round`, `select`, `select(GlucoseReading).where`, `select(GlucoseReading).where(GlucoseReading.user_id == current_user.id, GlucoseReading.timestamp >= since).order_by`, `timedelta`, `to_local`, `to_local(r.timestamp).strftime`, `writer.writerow`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-7cabcb2c5ff641d5"></a>
## GET `/api/v1/export/csv/insulin`

**ID:** `API-7cabcb2c5ff641d5`. **Účel podle kontraktu:** Export insulin doses as CSV (M150r).

**Implementace:** `routers.export_report.export_insulin_csv` v `backend/routers/export_report.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Export insulin doses as CSV file.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `days` | query | ne | integer; min 1, max 90, výchozí `14` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `InsulinDose.is_prime.is_`, `InsulinDose.timestamp.asc`, `StreamingResponse`, `_report_tz_var.set`, `csv.writer`, `d.timestamp.isoformat`, `datetime.now`, `datetime.now().strftime`, `db.execute`, `io.StringIO`, `iter`, `output.getvalue`, `output.seek`, `resolve_user_timezone`, `result.scalars`, `result.scalars().all`, `select`, `select(InsulinDose).where`, `select(InsulinDose).where(InsulinDose.user_id == current_user.id, InsulinDose.is_deleted == False, InsulinDose.is_prime.is_(False), InsulinDose.timestamp >= since).order_by`, `timedelta`, `to_local`, `to_local(d.timestamp).strftime`, `writer.writerow`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

[Sdílená exportní schémata a jejich skuteční callery](../../technika/export-audit-kontrakty.md) rozlišují raw meal GET,report preflight a tři stavy potvrzení. Prázdný seznam preflightu může vzniknout i při chybě.
