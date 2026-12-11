# Datový kontrakt UnusedSourcesWithDataResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** ⭐ Prázdný seznam = „není se na co ptát" ⇒ mobil ⛔ neukáže dialog.
Je to zároveň bezpečná odpověď při jakémkoli selhání (viz router).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `sources` | ne | pole: [UnusedSourceWithData](UnusedSourceWithData.md) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/export/unused-sources-with-data`](../operace/export_report.md#api-5401d272f0cf98de)
