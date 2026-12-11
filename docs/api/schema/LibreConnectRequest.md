# Datový kontrakt LibreConnectRequest

[API](../README.md) · [Seznam datových kontraktů](README.md)

**Původ:** exportovaný OpenAPI kontrakt snímku V1. Tato stránka uvádí strukturální validaci; podmínky závislé na účtu, historii a databázi popisuje konkrétní operace.

**Deklarovaný význam:** Mobil (nebo seed skript) posílá po přihlášení k LibreLinkUp. Email+heslo =
LibreView/LibreLinkUp účet. Region = LLU API host (default EU); po loginu se
může změnit region redirectem — server si ho dorovná sám, klient nemusí řešit.

**Typ:** object

| Pole | Povinné | Typ a strukturální omezení | Deklarovaný význam |
|---|---|---|---|
| `email` | ano | string; min. délka 1, max. délka 255 | Popis není součástí schématu; význam určuje operace a modul. |
| `password` | ano | string; min. délka 1, max. délka 255 | Popis není součástí schématu; význam určuje operace a modul. |
| `region` | ne | string; max. délka 64, vzor ^api(-[a-z0-9]{1,8})?\.libreview\.io$, výchozí `"api-eu.libreview.io"` | LLU API host — jen api[-\<region>].libreview.io (anti-SSRF). |
| `patient_id` | ne | string; min. délka 1, max. délka 100, vzor ^[A-Za-z0-9-]{1,100}$ nebo null | LLU patientId zvoleného člověka (z 409 LLU_MULTIPLE_PATIENTS). |

Pole označené jako nepovinné nemusí být totéž co pole přijímající `null`. Rozhoduje vypsaný typ. Výchozí hodnota je hodnota schématu; nepřítomnost defaultu zde nevytváří nový default. Jednotka, čas a důsledek změny nejsou odvozovány pouze z názvu pole.

## Přímé použití

- [POST `/api/v1/libre/connect`](../operace/libre.md#api-5fda773d77c6e3c3)


## Význam a platnost polí Libre

| Pole | Výklad |
|---|---|
| `email` | String 1–255, účet poskytovatele; bez EmailStr a trim. |
| `password` | String 1–255; služba jej ověří a uloží šifrovaně. |
| `region` | Default api-eu.libreview.io, max 64, lowercase tvar api[-region].libreview.io, region 1–8 písmen/číslic. |
| `patient_id` | None nebo 1–100 znaků A–Z/a–z/0–9/pomlčka. Musí odpovídat nabídce LLU účtu. |

Vyloženo podle současné služby a původních schémat. [Serverový průchod](../../technika/libre-server.md) vysvětluje cache, chyby a časovou platnost.
