# Datový kontrakt LibreConnectResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `connected` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `message` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/libre/connect`](../operace/libre.md#api-5fda773d77c6e3c3)


## Význam a platnost polí Libre

| Pole | Výklad |
|---|---|
| `connected` | True po commitu spojení, bez důkazu nového měření. |
| `message` | Pevné sdělení LibreLinkUp připojen. |

Vyloženo podle současné služby a původních schémat. [Serverový průchod](../../technika/libre-server.md) vysvětluje cache, chyby a časovou platnost.
