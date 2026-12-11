# Datový kontrakt SyncRescueEventChange

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Léčba hypoglykémie. Od migrace 0071 nese GRAMY, ne jen pseudojednotku.

``unit_type`` je popisek („kostky", „tableta", „100 ml"), ``amount`` počet
kusů — ale spočítat se dá jen ``carbs_grams``. ``carbs_source`` říká, jak
gramáž vznikla ('declared' | 'catalog' | 'estimated'); cokoliv jiného než
'declared' je ODHAD a klient to tak musí zobrazit.

Pole jsou ADITIVNÍ a nullable → starší APK je ignoruje (JSON navíc)
a synchronizace se mu nerozbije.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `id` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |
| `timestamp` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `unit_type` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `amount` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `carbs_grams` | ne | number nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `carbs_source` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `carb_type` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `rescue_item_key` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `note` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `hypo_event_id` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `idempotency_key` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `is_deleted` | ne | boolean; výchozí `false` | Popis není součástí schématu; význam určuje operace a modul. |
| `updated_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

