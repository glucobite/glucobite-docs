# Datový kontrakt UserRead

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Význam:** UserRead serializuje identitu aktuálního přihlášeného účtu. Pole email_verified je boolean s defaultem False; jeho chybění při validaci samo nepřepisuje uložený User. Podmínky přístupu a změny ověření popisuje konkrétní operace. [Význam a změna stavu](../../technika/overeni-emailu-a-vymaz-pozvanek.md).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `email` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `username` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `is_active` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `is_admin` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `email_verified` | ne | boolean; default `false`; nikoli nullable | Aktuální serverový příznak ověření e-mailu; sám nevynucuje zákaz přihlášení. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/auth/me`](../operace/auth.md#api-413f053051f94323)
