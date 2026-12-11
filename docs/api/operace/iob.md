# API — iob

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-525b0c5fd0de6e0d"></a>
## POST `/api/v1/iob/recalculate`

**ID:** `API-525b0c5fd0de6e0d`. **Účel podle kontraktu:** Retroactively calculate IOB timeline (background).

**Implementace:** `routers.iob.recalculate_iob` v `backend/routers/iob.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Starts IOB calculation in the background. Returns 202 immediately. Triggered after NFC pen scan when new insulin doses are available.

**Tělo:** povinné.
- `application/json`: [RecalculateRequest](../schema/RecalculateRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 202 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `user_id in _running_recalculations`
- `request.new_dose_timestamps`
- `request.from_timestamp`
- `request.to_timestamp`

**Návaznosti:** `_queue_while_running`, `background_tasks.add_task`, `datetime.now`, `request.from_timestamp.isoformat`, `request.to_timestamp.isoformat`, `t.isoformat`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-192661f785fa6e80"></a>
## POST `/api/v1/iob/recalculate-full`

**ID:** `API-192661f785fa6e80`. **Účel podle kontraktu:** Full retroactive IOB calculation (background).

**Implementace:** `routers.iob.recalculate_iob_full_endpoint` v `backend/routers/iob.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Calculates IOB from the oldest dose to now in the background. Used when adding a pen for the first time. May cover months.

**Tělo:** povinné.
- `application/json`: [FullRecalculateRequest](../schema/FullRecalculateRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 202 | Successful Response | `application/json`: typ schématem neurčen |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `user_id in _running_recalculations`

**Návaznosti:** `_queue_while_running`, `background_tasks.add_task`, `request.from_timestamp.isoformat`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-60f2530f80de4521"></a>
## GET `/api/v1/iob/timeline`

**ID:** `API-60f2530f80de4521`. **Účel podle kontraktu:** Get IOB timeline for charts.

**Implementace:** `routers.iob.get_iob_timeline` v `backend/routers/iob.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Returns IOB values with paired CGM readings for the last N hours.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `hours` | query | ne | integer; min 1, max 168, výchozí `24` | Neuveden samostatně ve schématu. |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: pole: [IOBPointResponse](../schema/IOBPointResponse.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `IOBTimeline.timestamp.asc`, `datetime.now`, `db.execute`, `result.scalars`, `result.scalars().all`, `select`, `select(IOBTimeline).where`, `select(IOBTimeline).where(IOBTimeline.user_id == current_user.id, IOBTimeline.timestamp >= since).order_by`, `timedelta`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-b6e77ecfbff2e711"></a>
## GET `/api/v1/iob/nastaveni`

**ID:** `API-b6e77ecfbff2e711`. **Účel podle kontraktu:** B7: Parametry aktivního inzulinu uživatele.

**Implementace:** `routers.iob.get_iob_nastaveni` v `backend/routers/iob.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Efektivní DIA / vrchol účinku pro každý typ rychlého inzulinu, předvolba (loop / aaps / vlastni / prevzato), zdroj, meze a historie. Zdroj pravdy pro mobil (cache s `verze`).

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: object |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `efektivni_iob_parametry`, `popis_nastaveni`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-50e24613c1367ce5"></a>
## GET `/api/v1/iob/nabeh-nanecisto`

**ID:** `API-50e24613c1367ce5`. **Účel podle kontraktu:** B30.2 f1: odhad náběhu inzulinu z vlastních dat (🔬 nanečisto).

**Implementace:** `routers.iob.get_iob_nabeh_nanecisto` v `backend/routers/iob.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Nejnovější odhad doby náběhu (vrcholu účinku) pro každý typ rychlého inzulinu z čistých korekcí uživatele (ruční přepočet skriptem). Jen pro informaci — výpočet dávky ani aktivního inzulinu se nemění.

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: object |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `(await db.execute(select(IobNabehOdhad).where(IobNabehOdhad.user_id == current_user.id).order_by(IobNabehOdhad.created_at.desc(), IobNabehOdhad.id.desc()).limit(60))).scalars`, `(await db.execute(select(IobNabehOdhad).where(IobNabehOdhad.user_id == current_user.id).order_by(IobNabehOdhad.created_at.desc(), IobNabehOdhad.id.desc()).limit(60))).scalars().all`, `IobNabehOdhad.created_at.desc`, `IobNabehOdhad.id.desc`, `db.execute`, `db.rollback`, `logger.warning`, `nejnovejsi.setdefault`, `nejnovejsi.values`, `popis_radku`, `select`, `select(IobNabehOdhad).where`, `select(IobNabehOdhad).where(IobNabehOdhad.user_id == current_user.id).order_by`, `select(IobNabehOdhad).where(IobNabehOdhad.user_id == current_user.id).order_by(IobNabehOdhad.created_at.desc(), IobNabehOdhad.id.desc()).limit`, `type`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

<a id="api-72c90e6ce2ef76c8"></a>
## PUT `/api/v1/iob/nastaveni`

**ID:** `API-72c90e6ce2ef76c8`. **Účel podle kontraktu:** B7: Změna parametrů aktivního inzulinu.

**Implementace:** `routers.iob.put_iob_nastaveni` v `backend/routers/iob.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Meze: DIA 240–540 min po 15, vrchol Fiasp/Lyumjev 35–100 a ostatní 50–120 min po 5, vrchol ≤ DIA/2 − 5. DIA pod 300 min se uloží s varováním. Nové hodnoty platí od okamžiku uložení; starší výpočty se nepřepisují.

**Tělo:** povinné.
- `application/json`: [IobNastaveniRequest](../schema/IobNastaveniRequest.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: object |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not polozky and body.predvolba == 'vychozi'`
- `body.predvolba in ('loop', 'aaps')`
- `not polozky`
- `not polozky`
- `zmeny`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=422, detail={'kod': 'iob_parametry_neplatne', 'zprava': 'Chybí, co se má změnit.' if locale.startswith(('cs', 'sk')) else 'Nothing to change.', 'chyby': []})`
- `HTTPException(status_code=422, detail={'kod': 'iob_parametry_neplatne', 'zprava': chyby[0]['zprava'] if chyby else '', 'chyby': chyby})`

**Návaznosti:** `_locale_uzivatele`, `background_tasks.add_task`, `datetime.now`, `db.commit`, `db.rollback`, `ip.efektivni_iob_parametry`, `ip.popis_nastaveni`, `ip.text_kodu`, `ip.uloz_nastaveni`, `locale.startswith`, `logger.info`, `p.insulin_subtype.strip`, `p.insulin_subtype.strip().lower`, `predvolba.get`, `predvolba.get(s, {}).get`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.


Lidský výklad: [výpočet a přestavba časové osy](../../technika/iob-timeline.md), [osobní parametry](../../technika/iob-parametry.md), [odhad náběhu nanečisto](../../technika/iob-nabeh.md). Kontrakt 202 potvrzuje přijetí úlohy, nikoli její úspěšné dokončení.

[Význam všech šesti operací a jejich chybových stavů](../iob.md) doplňuje tento strojový kontrakt.
