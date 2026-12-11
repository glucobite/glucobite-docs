# Datový kontrakt ConsentStatusResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `consents` | ano | pole: [ConsentItem](ConsentItem.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `lhuta` | ne | [LhutaInfo](LhutaInfo.md) | Popis není součástí schématu; význam určuje operace a modul. |
| `zastavene_ucely` | ne | pole: [ZastavenyUcel](ZastavenyUcel.md); výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/consents`](../operace/consents.md#api-b807348694192059)
