# Datový kontrakt MonitorHeartbeatAck

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Odpověď: co si server o tepu myslí.

``next_after_seconds`` je jediná páka, kterou lze frekvenci tepu měnit BEZ
nového APK — telefon ji respektuje jako dolní mez. Kdyby se ukázalo, že tep
stojí baterii, zvedne se tady, ne v obchodě s aplikacemi.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `received_at` | ano | string (date-time) | Popis není součástí schématu; význam určuje operace a modul. |
| `next_after_seconds` | ano | integer | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/monitor-heartbeat`](../operace/monitor_heartbeat.md#api-71944a8927eedb4e)
