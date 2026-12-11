# Datový kontrakt AccountDeleteRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `confirm` | ne | boolean; výchozí `false` | Musí být true — potvrzení nevratného smazání účtu a všech dat. |
| `password` | ano | string; min. délka 1 | Aktuální heslo uživatele — znovuověření před nevratným smazáním. Neukládá se ani neloguje. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [DELETE `/api/v1/account`](../operace/data_subject.md#api-91599e19c3cd15db)
