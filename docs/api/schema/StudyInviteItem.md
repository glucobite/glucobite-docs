# Datový kontrakt StudyInviteItem

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `used` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `used_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `expires_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/auth/study/invites`](../operace/auth.md#api-0bb71d3e3a2ef9df)
