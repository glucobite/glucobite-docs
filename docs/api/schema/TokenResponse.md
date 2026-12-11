# Datový kontrakt TokenResponse

[API](../README.md) · [Seznam kontraktů](README.md) · [Přihlášení](../autentizace.md) · [Platnost relace](../../technika/platnost-prihlaseni-server.md)

Vlastník: backend a klienti. Platnost: [snímek V1](../../zmeny/vydani.md). Původ: skutečné Pydantic schéma a izolovaný export původních login/refresh tras, 17. října 2026. Zbytek OpenAPI tím nebyl znovu spuštěn.

| Pole | Povinné | Typ a výchozí hodnota | Význam |
|---|---|---|---|
| `access_token` | ano | string | Nový přístupový JWT; samostatná expirace uvnitř tokenu. |
| `token_type` | ne | string, default `bearer` | Druh přístupu; schéma ho neomezuje enumem. |
| `refresh_expires_at` | ne | string nebo null, default null | Konec obnovovací relace; router vrací ISO 8601 UTC s +00:00. |

Obnovovací tajemství v JSON není; je v cookie. `refresh_expires_at` nemá strukturální validaci data: schéma přijme i jiný řetězec. Při selhání prodloužení server vrátí starou platnost. Chybějící pole u staršího serveru nelze vyložit jako neomezenou relaci.

## Přímé použití

- [POST /api/v1/auth/login](../operace/auth.md#api-a9fe6cce1db098e1)
- [POST /api/v1/auth/refresh](../operace/auth.md#api-43d75ccae7f5e721)
