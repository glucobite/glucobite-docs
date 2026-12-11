# Datový kontrakt DataSourcesPut

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Tělo ``PUT /data-sources``.

⭐ ČÁSTEČNÝ zápis: zapíší se JEN poslané klíče. Chybějící klíč ⛔ NEZNAMENÁ
„smaž záměr" (viz komentář v routeru — 🪤 M3-003). Prázdný seznam je
validní no-op (vrátí aktuální stav).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `sources` | ne | pole: [DataSourceIntentIn](DataSourceIntentIn.md); max. počet 32 | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [PUT `/api/v1/data-sources`](../operace/data_sources.md#api-2bf469a1d1471b20)

## Ověřený význam

Obálka sources s nejvýše 32 vstupními položkami; chybějící seznam znamená prázdný seznam. Extra pole jsou zakázaná. Prázdný požadavek{} je přečtení aktuálního stavu bez commit, nikoli výmaz. Duplicitní klíče schéma samo neodmítá.

[Úplný API kontrakt](../operace/data_sources.md) · [Stavová pravidla](../../technika/stavy-zdroju-api.md) · [Reference](../../reference/backend/stavy-zdroju-api.md).
