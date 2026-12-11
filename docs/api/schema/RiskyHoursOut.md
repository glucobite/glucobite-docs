# Datový kontrakt RiskyHoursOut

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `hours` | ano | pole: integer | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `total_lows` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Ověřený význam

Nese hodinová čísla, způsob jejich volby a počet nízkých bodů. Povinné hours seznamint, source string a total_lows int. Místní zóna účtu se číslům nepřipojuje samostatným polem. Total_lows je počet CGM řádků, ne epizod; model nemá vlastní validátor mezí 0–23.

[Pravidla a jednotky](../../medicina/proaktivni-signaly.md) · [Chování API](../operace/alerts.md) · [Reference modelu](../../reference/backend/proaktivni-signaly.md). Strukturální schéma zde není důkaz klinické validity ani doručení; význam byl ověřen v rámci 31karet a93kontrol služby/routeru.
