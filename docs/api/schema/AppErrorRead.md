# Datový kontrakt AppErrorRead

<!-- diagnostika-prijem-vyznam -->
## Význam a meze

Výstup jednoho uloženého technického řádku. Occurred_at je čas události, created_at čas vložení; oba mají pásmo. Fingerprint je skupinový otisk, occurrence_count počet výskytů. Detail je null nebo dešifrovaný slovník; router jej mění až na odpovědním modelu mimo ORM. User_id ani idempotency_key se nevystavují. Šifrovací chyba nepředstírá null detail, ale může přerušit celý výpis.

**Vlastník:** serverová diagnostika. **Ověření:** původní Pydantic modely v izolované ASGI sadě; viz [operace](../operace/app_errors.md) a [technický průchod](../../technika/diagnostika-prijem.md). Platnost určuje [evidence vydání](../../zmeny/vydani.md).

<!-- /diagnostika-prijem-vyznam -->

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Jeden řádek pro ruční čtení (detail dešifrovaný až v routeru).

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `occurred_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `source` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `severity` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `error_kind` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `error_code` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `http_status` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `http_method` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `endpoint` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `screen` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `app_version` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `platform` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `os_version` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `os_sdk` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `device_manufacturer` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `device_model` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `fingerprint` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `occurrence_count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `detail` | ne | object nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `created_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

