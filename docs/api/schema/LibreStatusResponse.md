# Datový kontrakt LibreStatusResponse

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `connected` | ano | boolean | Popis není součástí schématu; význam určuje operace a modul. |
| `region` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `last_sync` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_serial` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_activated_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `sensor_expires_at` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `patient_id` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `patient_status` | ne | string nebo null | Popis není součástí schématu; význam určuje operace a modul. |
| `patients_count` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/libre/status`](../operace/libre.md#api-19a1684d6559aad5)


## Význam a platnost polí Libre

| Pole | Výklad |
|---|---|
| `connected` | Aktivní řádek, nikoli živý test hesla či čerstvosti. |
| `region` | Uložený host; při nepřipojení None. |
| `last_sync` | ISO čas úspěšné větve, také při prázdném grafu; ne čas glykémie. |
| `sensor_serial` | Poslední sériové číslo; při přepojení může do aktualizace zůstat staré. |
| `sensor_activated_at` | ISO uložené aktivace nebo None; bez živého dotazu. |
| `sensor_expires_at` | ISO uložené expirace nebo None; není aktuálním ověřením fyzického senzoru. |
| `patient_id` | Uložená volba; sync ji automaticky nepřepíše jinou osobou. |
| `patient_status` | Procesní ok/patient_missing/patient_selection_required nebo None. Schéma je volný string; API nevrací checked_at a stav nemá TTL. |
| `patients_count` | Procesní počet položek s ID nebo None; nula není neznámo a počet není deduplikovaný. |

Vyloženo podle současné služby a původních schémat. [Serverový průchod](../../technika/libre-server.md) vysvětluje cache, chyby a časovou platnost.
