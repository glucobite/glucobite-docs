# Datový kontrakt DataExportFormat

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Formát exportu. ZIP obsahuje i binární fotky jídel (files/), JSON je
jeden dokument bez binárek.

**Typ:** string; volby `"zip"`, `"json"`


Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [GET `/api/v1/data/export`](../operace/data_subject.md#api-327343e8bd7d0865)
