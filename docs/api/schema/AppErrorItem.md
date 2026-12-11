# Datový kontrakt AppErrorItem

<!-- diagnostika-prijem-vyznam -->
## Význam a meze

Jeden vstupní řádek technické diagnostiky. occurred_at musí mít pásmo, occurrence_count 1–10000 počítá opakované výskyty, idempotency_key 1–64 znaků identifikuje opakovaný přenos v rámci účtu. Source a kind jsou povinné neprázdné řetězce. Default severity je error, app_version/platform unknown. Detail je dict[str,str]; allowlist jeho klíčů a řezy textů 600/4000/600/300 uplatní až služba. Čas více než dvě hodiny v budoucnosti posune na nyní, starý čas neomezuje. Neznámý source se normalizuje na manual. Schema-valid whitespace kind může být odmítnut až službou.

**Vlastník:** serverová diagnostika. **Ověření:** původní Pydantic modely v izolované ASGI sadě; viz [operace](../operace/app_errors.md) a [technický průchod](../../technika/diagnostika-prijem.md). Platnost určuje [evidence vydání](../../zmeny/vydani.md).

<!-- /diagnostika-prijem-vyznam -->

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Jedna chyba v dávce.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `occurred_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ano | string; min. délka 1, max. délka 24 | Popis není součástí schématu; význam určuje operace a modul. |
| `severity` | ne | string; max. délka 10, výchozí `"error"` | Popis není součástí schématu; význam určuje operace a modul. |
| `error_kind` | ano | string; min. délka 1, max. délka 200 | Popis není součástí schématu; význam určuje operace a modul. |
| `error_code` | ne | string; max. délka 60 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `http_status` | ne | integer; min 100.0, max 599.0 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `http_method` | ne | string; max. délka 8 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `endpoint` | ne | string; max. délka 300 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `screen` | ne | string; max. délka 60 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `app_version` | ne | string; max. délka 30, výchozí `"unknown"` | Popis není součástí schématu; význam určuje operace a modul. |
| `platform` | ne | string; max. délka 16, výchozí `"unknown"` | Popis není součástí schématu; význam určuje operace a modul. |
| `os_version` | ne | string; max. délka 60 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `device_model` | ne | string; max. délka 60 nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `occurrence_count` | ne | integer; min 1.0, max 10000.0, výchozí `1` | Popis není součástí schématu; význam určuje operace a modul. |
| `detail` | ne | object nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ano | string; min. délka 1, max. délka 64 | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

