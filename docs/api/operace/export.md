# API — export

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-6e4934e597ae67db"></a>
## GET `/api/v1/export/meal-events`

**ID:** `API-6e4934e597ae67db`. **Účel podle kontraktu:** Export meal eventů.

**Implementace:** `routers.export.export_meal_events` v `backend/routers/export.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Deklarovaný popis:** Exportuje meal eventy ve zvoleném formátu (JSON nebo CSV). Maximální rozsah je 90 dní. Vyžaduje enable_export=true v konfiguraci.

| Parametr | Umístění | Povinný | Typ / validace | Význam |
|---|---|---|---|---|
| `format` | query | ne | [ExportFormat](../schema/ExportFormat.md) | Formát exportu |
| `from` | query | ano | string (date-time) | Začátek rozsahu (ISO 8601 s timezone) |
| `to` | query | ano | string (date-time) | Konec rozsahu (ISO 8601 s timezone) |

**Tělo:** OpenAPI nedeklaruje tělo požadavku. To samo nevylučuje ruční čtení `Request` v handleru.

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Export soubor | `application/json`: typ schématem neurčen |
| 400 | Neplatný rozsah dat | bez popsaného schématu těla |
| 401 | Neautorizováno | bez popsaného schématu těla |
| 403 | Export není povolen (enable_export=false) | bez popsaného schématu těla |
| 422 | Validační chyba | bez popsaného schématu těla |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Rozhodovací místa handleru:**
- `not settings.enable_export`
- `from_dt >= to_dt`
- `to_dt - from_dt > timedelta(days=90)`

**Přímo vyvolané výjimky:**
- `HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail="'from' must be before 'to'")`
- `HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail=AppError.EXPORT_RANGE_TOO_LARGE)`
- `HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail=AppError.INSUFFICIENT_PERMISSIONS)`

**Návaznosti:** `Response`, `from_dt.date`, `service.export_meal_events`, `timedelta`, `to_dt.date`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

[Zdrojově přezkoumaný export a audit](../../technika/export-audit-kontrakty.md) vymezuje jednu stránku nejvýše 10000 řádků a auditovaný total. Zápis export.downloaded předchází serializaci a nepotvrzuje dokončené stažení.
