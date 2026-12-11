# Datový kontrakt VydanyOdkaz

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Jeden vydaný odkaz na zprávu — ⭐ **stav**, ⛔ ne samotný odkaz.

🔒 ⛔ URL tady ⛔ NENÍ a být ⛔ NEMŮŽE. Plaintext token jde ven ⭐ JEN
jednou, při vytvoření (`GenerateReportResponse.token`); v databázi je
od migrace 0053 uložený ⛔ pouze jako **SHA-256 otisk**
(`token_hash`, sloupec `token` je vždy `NULL`).

⭐ Je to **záměr, ⛔ ne nedodělek**: únik databáze tím ⛔ nedá použitelné
veřejné odkazy na zdravotní data. ⇒ Kdo odkaz ztratil, ⛔ nedostane ho
zpátky od serveru — ⭐ ale **zneplatnit ho může**, a to je to důležité.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `period_days` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `expires_at` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `revoked_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `access_count` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |
| `last_accessed_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `excluded_sources` | ne | pole: string; výchozí `[]` | Popis není součástí schématu; význam určuje operace a modul. |
| `stav` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

