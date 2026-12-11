# Datový kontrakt AppErrorGroup

<!-- diagnostika-prijem-vyznam -->
## Význam a meze

Count označuje počet řádků, events součet jejich výskytů. First_seen/last_seen jsou krajní occurred_at v dané skupině s časovým pásmem. Null skupinový klíč služba nahradí znakem —. Sample_* jsou jednotlivá minima SQL sloupců; jejich kombinace nemusí existovat v jednom záznamu. Device_variants je počet odlišných známých modelů telefonu, ne počet uživatelů nebo fyzických kusů. Null sample znamená chybějící kategorii, nikoli nulu.

**Vlastník:** serverová diagnostika. **Ověření:** původní Pydantic modely v izolované ASGI sadě; viz [operace](../operace/app_errors.md) a [technický průchod](../../technika/diagnostika-prijem.md). Platnost určuje [evidence vydání](../../zmeny/vydani.md).

<!-- /diagnostika-prijem-vyznam -->

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Jedna skupina v agregaci „co se nejčastěji rozbíjí".

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `key` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `count` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `events` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `first_seen` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `last_seen` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `sample_kind` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sample_endpoint` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sample_http_status` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sample_screen` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sample_device_model` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sample_app_version` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `device_variants` | ne | integer; výchozí `0` | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

