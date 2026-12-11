# Datový kontrakt DataSourcesResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Odpověď GET i PUT (stejný tvar — mobil nemusí dělat druhý dotaz).

⭐ Pořadí ``sources`` = pořadí registru (``all_sources()``). Mobil ⛔ NEMÁ
vlastní seznam zdrojů — tohle JE jeho registr.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `sources` | ano | pole: [DataSourceOut](DataSourceOut.md) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/data-sources`](../operace/data_sources.md#api-5f27d6219217ad34)
- [PUT `/api/v1/data-sources`](../operace/data_sources.md#api-2bf469a1d1471b20)

## Ověřený význam

Povinný seznam sources v pořadí serverového registru. Neobsahuje stránkování ani samostatné server_time. Jde o strukturu odpovědi GET i PUT; schéma samo neodvozuje stavy ani neopravuje rozpor údajů.

[Úplný API kontrakt](../operace/data_sources.md) · [Stavová pravidla](../../technika/stavy-zdroju-api.md) · [Reference](../../reference/backend/stavy-zdroju-api.md).
