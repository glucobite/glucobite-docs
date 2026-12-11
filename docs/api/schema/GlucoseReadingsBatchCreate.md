# Datový kontrakt GlucoseReadingsBatchCreate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Batch of glucose readings (max 1440 per request).

⭐ PA-P1 (O138 B, 27. 9. 2026): položky se tu ⛔ NEVALIDUJÍ — každá se
validuje ZVLÁŠŤ proti :class:`GlucoseReadingIngestItem` v
``GlucoseService.prijmi_z_mobilu`` a vadná jde do ``rejected_items``
(``out_of_range`` / ``future_timestamp`` / ``invalid_item``) místo 422 na
celou dávku. Meze položky platí beze změny. Tvar dávky (1–1440) dál 422.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `readings` | ano | pole: typ schématem neurčen; min. počet 1, max. počet 1440 | Položky ve tvaru GlucoseReadingIngestItem; vadná položka se odmítne sama v rejected_items (PA-P1 / O138 B). |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/glucose/readings/`](../operace/glucose.md#api-f93800cd98a42bb2)
