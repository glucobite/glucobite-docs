# API — monitor_heartbeat

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Stav `contract-exported` potvrzuje export, nikoli dokončení scénářových testů operace.

<a id="api-71944a8927eedb4e"></a>
## POST `/api/v1/monitor-heartbeat`

**ID:** `API-71944a8927eedb4e`. **Účel podle kontraktu:** Provozní tep sledování na pozadí (bez zdravotních dat).

**Implementace:** `routers.monitor_heartbeat.post_heartbeat` v `backend/routers/monitor_heartbeat.py`. **Ve schématu:** ano.

**Přístup:** get_current_user.

**Tělo:** povinné.
- `application/json`: [MonitorHeartbeatIn](../schema/MonitorHeartbeatIn.md)

| Deklarovaná odpověď | Význam | Obsah |
|---|---|---|
| 200 | Successful Response | `application/json`: [MonitorHeartbeatAck](../schema/MonitorHeartbeatAck.md) |
| 422 | Validation Error | `application/json`: [HTTPValidationError](../schema/HTTPValidationError.md) |

Úspěšná HTTP odpověď může obsahovat nedostupný výsledek, varování nebo `null`. Nulu lze interpretovat jako výsledek jen ve významu konkrétního pole. Mimo uvedené kódy mohou zasáhnout společná autentizace, limitování provozu a validace.

**Návaznosti:** `MonitorHeartbeatAck`, `datetime.now`, `record_heartbeat`.

**Opakování, transakce a souběh:** není automaticky zaručeno názvem HTTP metody ani přítomností ve schématu. U mutace vyžaduje přezkum handleru, volané služby a jedinečných klíčů; zvláštní potvrzovací průchod je popsán v [kalkulačce](../kalkulacka.md). Tato kontraktová stránka sama neprohlašuje obecnou idempotenci.

