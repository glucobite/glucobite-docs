# Datový kontrakt DexcomConnectRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Mobil posílá po přihlášení k Dexcomu. Username = Dexcom účet (email/telefon
/uživatelské jméno), heslo = heslo k Dexcom účtu. Region 'ous' = EU/mimo USA.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `username` | ano | string; min. délka 1, max. délka 255 | Popis není součástí schématu; význam určuje operace a modul. |
| `password` | ano | string; min. délka 1, max. délka 255 | Popis není součástí schématu; význam určuje operace a modul. |
| `region` | ne | string; vzor ^(us\|ous\|jp)$, výchozí `"ous"` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/dexcom/connect`](../operace/dexcom.md#api-ddc76eb0e8d097b5)
