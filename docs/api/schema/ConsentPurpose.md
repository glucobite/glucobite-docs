# Datový kontrakt ConsentPurpose

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Povolené účely souhlasu. `str` mixin → člen je zároveň svoje string hodnota
(Pydantic validace v routeru, přímé srovnání s DB stringem).

**Typ:** string; volby `"care_analytics"`, `"model_training"`, `"labs_docs_processing"`, `"third_party_integrations"`, `"crash_reports"`, `"analytics_diagnostics"`


Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/consents/{purpose}/revoke`](../operace/consents.md#api-8a7b91e7aba0718b)
