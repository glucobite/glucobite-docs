# Datový kontrakt ZastavenyUcel

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** ⛔ Účel, který se přestal zpracovávat, protože uplynula lhůta.

⚠️ ⛔ NENÍ to totéž co `status: revoked` — uživatel souhlas ⛔ neodvolal,
⭐ jen se **nepotvrdil na nové znění** a uplynula lhůta. Rozdíl je
podstatný pro text, který appka ukáže: *„potvrďte nové znění"*,
⛔ ne *„zapněte si souhlas"*.

🪤 ⛔ Tuhle třídu ⛔ NEPŘESOUVAT pod `ConsentStatusResponse` — Pydantic
by při startu neuměl rozluštit dopřednou referenci a endpoint by padal
až za běhu, ⛔ ne při importu.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `purpose` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `duvod` | ano | string | Popis není součástí schématu; význam určuje operace a modul. |
| `dnu_po_lhute` | ne | integer nebo null | Popis není součástí schématu; význam určuje operace a modul. |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

