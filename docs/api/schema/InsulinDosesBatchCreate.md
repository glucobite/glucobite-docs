# Datový kontrakt InsulinDosesBatchCreate

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Batch of insulin doses.

⭐ PA-P1 (O48, 27. 9. 2026): položky se tu ⛔ NEVALIDUJÍ — každá se
validuje ZVLÁŠŤ proti :class:`InsulinDoseItem` v
``InsulinService.prijmi_z_mobilu``; vadná dávka jde do ``rejected_items``
(``out_of_range`` / ``future_timestamp`` / ``invalid_item``) a OSTATNÍ se
uloží (vstup IOB). Dřív 422 na celý request ⇒ neuložila se ani platná
dávka. ⛔ Meze položky (0,1–300 U, GB-002 +2 min, typ, NaN) beze změny —
vadná dávka se neuloží. Tvar dávky (1–500 položek) dál 422.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `doses` | ano | pole: typ schématem neurčen; min. počet 1, max. počet 500 | Položky ve tvaru InsulinDoseItem; vadná položka se odmítne sama v rejected_items (PA-P1 / O48). |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/insulin/doses/`](../operace/insulin.md#api-16e04a4c8254a14d)
