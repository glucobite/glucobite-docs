# Datový kontrakt RevokeBody

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Volitelné tělo odvolání.

🔴 AUD-07/2: ``potvrzuji_vypnuti_sberu`` je jediný způsob, jak odvolat
``third_party_integrations``, když má člověk aktivní integraci.
⭐ Stará appka tenhle příznak **neposílá** ⇒ dostane 409 s vysvětlením,
⛔ místo aby jí potichu zmizely noční alarmy.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `potvrzuji_vypnuti_sberu` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/consents/{purpose}/revoke`](../operace/consents.md#api-8a7b91e7aba0718b)
