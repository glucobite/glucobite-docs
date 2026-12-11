# API — události používání aplikace

[API](../README.md) · [Celý datový tok](../../technika/udalosti-aplikace.md) · [Souhlasy](../../technika/souhlasy-server.md)

Vlastník: analytika péče a serverová datová vrstva. Obě operace vyžadují Bearer přístup přihlášeného účtu. User_id se odvozuje z autentizace. Ověření:37izolovaných serverových kontrol, skutečná ASGI validace a paměťové SQL čtení; bezpečnostní závislosti a šifrování byly náhrady. Konkrétní stav určuje [evidence vydání](../../zmeny/vydani.md).

<a id="api-d63b5c2ca5977483"></a>
## POST `/api/v1/app-events`

**ID:** API-d63b5c2ca5977483. Implementace create_events_batch v backend/routers/app_events.py. Zapisuje doplňkové události, které mohou obsahovat zdravotní kontext, nikoli pouze technické chyby.

Povinné JSON tělo [AppEventsBatchCreate](../schema/AppEventsBatchCreate.md) má 1–500 položek. [AppEventItem](../schema/AppEventItem.md) vyžaduje event_type1–60, timezone-aware event_ts a idempotency_key1–64; payload je null nebo objekt bez obecné redakce klinických polí. Nadbytečné neznámé vrchní klíče běžný model ignoruje. Idempotence je dvojice účtu a přenosového klíče; první stejné ID v dávce vyhrává, SQL konflikt nepřepíše dřívější obsah.

Brána je care_analytics podle společného require_consent a konfigurace vynucování. Není to nezávislá vždy uzavřená brána analytics_diagnostics. Na tomto handleru není samostatný app-errors rate limiter; mohou platit širší middleware a provozní omezení.

| Odpověď | Význam |
|---|---|
|201 [AppEventsBatchResponse](../schema/AppEventsBatchResponse.md) | Počet přijatých řádků, duplicit a odmítnuté indexy. Může být accepted 0 a samé odmítnuté. |
|422 | Neplatné celé tělo nebo některá položka; služba ještě nezpracovala dávku. |
|403 při vynucené bráně | Chybějící příslušný souhlas podle společné závislosti. |
| Chyba autentizace, transakce či společné infrastruktury | Nemusí vzniknout běžná dávková odpověď. |

Repository zašifruje payloady před execute, služba commitne přijaté řádky. Zachycená chyba insertu se vrací po rollbacku jako rejected_items s původním indexem od nuly a **celým textem výjimky**. Odpověď 201 tedy sama neprokazuje uložení. Mobilní app-event přenos počty vyhodnocuje a odmítnuté nechává pending; nesoulad počtů ponechá všechny pending. Tento kontrakt se nesmí zaměnit s jiným chováním technické ErrorTelemetry.

Syntetická ukázka bez skutečného účtu nebo zdravotních hodnot:

```json
{
  "events": [{
    "event_type": "settings_changed",
    "event_ts": "2026-01-20T12:00:00Z",
    "payload": {"key": "theme", "value": "dark"},
    "idempotency_key": "documentation-example-event-01"
  }]
}
```

<a id="api-a24322f7ad26e8ed"></a>
## GET `/api/v1/app-events`

**ID:** API-a24322f7ad26e8ed. Implementace list_events. Čte pouze vlastní řádky; nově udělený ingest souhlas zde není samostatnou podmínkou.

| Query | Význam |
|---|---|
| since | Volitelný ISO8601 čas, výběr event_ts **striktně větší**. Předávejte čas s pásmem; typ query sám přijme i naive datetime. |
| limit | Celé 1–1440, výchozí 500. Počet řádků, nikoli počet různých typů. |

Odpověď 200 [AppEventsCursorResponse](../schema/AppEventsCursorResponse.md) má items, server_time a **next_cursor vždy null**. Řadí se event_ts vzestupně bez dalšího klíče. Při plném limitu a více událostech se stejným posledním časem může pokračování přes since některé přeskočit. Null kurzor proto není důkazem úplného exportu. Bez since dotaz začíná od nejstaršího dostupného řádku.

Payload v [AppEventRead](../schema/AppEventRead.md) se dešifruje na odpovědním modelu bez zápisu do ORM; null znamená chybějící payload. Jedna chyba dešifrování může ukončit celý výpis. Server_time označuje sestavení odpovědi, created_at vložení na server a event_ts klientskou událost. Výstup obsahuje idempotency_key, nikoli vlastníka. Neplatný limit/čas vede k422; další chyby mohou pocházet ze závislostí nebo DB.

Čtení je bez mutace; opakovaný dotaz může vlivem nových dat nebo retence vrátit jiný výběr. Podrobný rozdíl místní 14denní a serverové 90denní retence je v [technické kapitole](../../technika/udalosti-aplikace.md).
