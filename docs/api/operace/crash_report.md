# API — hlášení pádu

[API rozcestník](../README.md) · [Technický průchod](../../technika/hlaseni-padu.md) · [Serverová reference](../../reference/backend/hlaseni-padu.md)

<a id="api-2623d3fa466125e4"></a>
## POST `/api/v1/crash-report`

**ID:** `API-2623d3fa466125e4` · **Implementace:** `backend/routers/crash_report.py::submit_crash_report`.

Endpoint má rate limit a volitelnou autentizaci. Přijímá šest řetězců s prázdným výchozím textem:

```json
{
  "app_version":"1.2.3",
  "platform":"android",
  "device":"synthetic-device",
  "error":"synthetic error",
  "stack_trace":"synthetic stack",
  "extra":"synthetic context"
}
```

### Souhlas a sanitace

Je-li uživatel přihlášený a `consent_enforced` zapnuté, server ověří účel `crash_reports`. Bez něj vrátí 200 s potlačením a payload dál neodesílá. Anonymní požadavek a vypnuté vynucování tuto účtovou kontrolu nemají. Chyba služby souhlasu vzniká před SMTP `try/catch` a může se propagovat.

Server pole ořízne na vlastní maximální délky a použije `bleach.clean`. Tato transformace čistí značky; **není obecnou anonymizací zdravotních údajů, kontaktů ani tajemství**.

### Odpověď a doručení

| Výsledek | Význam |
|---|---|
| 200, suppressed | Přihlášené hlášení bylo potlačeno kvůli chybějícímu souhlasu. |
| 200, no e-mail configured | Po dokončení původního helperu a nového omezeného/redigovaného warning logu vrátí fallback; nejde o doručení e-mailu. |
| 200, received | Server dokončil best-effort větev; může jít o návrat SMTP nebo zachycenou chybu. |
| 422 | Neplatné JSON tělo nebo typ pole. |
| jiná společná chyba | Může vzniknout v dependency nebo při kontrole souhlasu. |

Aktuální zdroj z 5. 11. 2026 v větvi bez nastaveného e-mailu nejprve čeká na dokončení původního pomocného volání a potom předává logger.warning verzi/platformu a redigovaný error/stack_trace s limity 500/2000 a telemetry=False. Tyto argumenty neprokazují směrování, retenci ani úplnou anonymizaci. Případná chyba předchozího await, redakce nebo loggeru může zabránit náhradní odpovědi; větev je mimo blok zachycení chyb nakonfigurovaného SMTP. V nakonfigurované větvi zůstává surový str(exc) v chybovém logu, žádná fronta, retry nebo potvrzení doručení. Toto je úzké zdrojové čtení, nikoli opakování starých handler testů či test skutečných dependencies/SMTP.

