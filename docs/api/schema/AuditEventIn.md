# Datový kontrakt AuditEventIn

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** POST /audit-events (spec §4.7). ``extra=forbid`` → odmítne cokoli navíc
(entity ID, old/new value, query string, referrer…). user ID a IP si
backend odvodí sám, klient je NESMÍ zadat.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `action` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `section` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `occurred_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/internal/admin-dashboard/v1/audit-events`](../operace/admin_dashboard.md#api-6a985d8c7f8b618d)
