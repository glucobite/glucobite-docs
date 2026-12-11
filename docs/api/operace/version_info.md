# API — version_info

[API rozcestník](../README.md) · [Technický kontext](../../technika/verze-a-api-pomocnici.md) · [Zdrojová reference](../../reference/backend/verze-a-api-pomocnici.md)

<a id="api-5e4387c366902a8b"></a>
## GET `/api/v1/version-info`

**ID:** `API-5e4387c366902a8b` · **Implementace:** `routers.version_info.version_info` · **Přístup:** veřejný, bez uživatelské autentizace.

Endpoint vrací:

- `min_supported_version`, `latest_version`, `update_url` a `message` z nastavení;
- `api_contract_version` jako celé číslo;
- při úspěšném sestavení také objekt `modules` s bool příznaky schopností.

Mapa modulů obsahuje `registration`, `registration_invite_only`, `oura`, `garmin_ciq`, `garmin_cifernik_data`, `donation`, `password_reset_email`, `dexcom_server_poll`, `libre_server_poll`, `export`, `photo_upload`, `cgm_syai`, `crash_report_email` a `household_invites`. Část hodnot je odvozena z konfigurace a část pouze deklaruje přítomnost modulu. Nejde o autorizační rozhodnutí, release evidence ani síťový health check.

`password_reset_email` vyžaduje tři SMTP hodnoty. `crash_report_email` navíc vyžaduje příjemce a používá predicate bez testovacího guardu. Ani `true` nedokazuje, že SMTP server přijme zprávu nebo že bude doručena.

Sestavení `modules` je v `try/catch`. Při výjimce endpoint zachová verzovací pole a klíč `modules` úplně vynechá. Klient musí rozlišit chybějící mapu od explicitního `false`.

Struktura je popsána z aktuálního zdroje. Nebyl spuštěn import celé aplikace ani nový úplný OpenAPI export.

