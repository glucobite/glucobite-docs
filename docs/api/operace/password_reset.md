<a id="api--password_reset"></a>

# API — reset hesla

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md) · [Zdrojová reference](../../reference/backend/autentizace.md)

Obě operace jsou veřejné a před tělem handleru používají vlastní rate-limit dependency. První chrání před zjišťováním existence účtu jednotnou odpovědí. Druhá ověřuje jednorázový token, mění heslo a odvolává refresh tokeny. Popis odpovídá statické kontrole zdroje; SMTP, HTTP ani databáze nebyly při této revizi spuštěny.

<a id="api-d5a626f490038744"></a>
## POST `/api/v1/auth/request-reset`

**ID:** `API-d5a626f490038744` · **Implementace:** `routers.password_reset.request_reset`.

### Vstup

Povinný JSON model `RequestResetRequest`:

```json
{"email":"user@example.invalid"}
```

`email` je `EmailStr`. Příklad používá úmyslně nefunkční doménu.

### Jednotná odpověď

```json
{"message":"If the email exists, a reset link has been sent."}
```

Stejná odpověď se vrací pro neexistující či neaktivní účet, pro nedávný token, po přeskočení SMTP i po zachycené chybě odeslání. Nelze ji použít jako potvrzení existence účtu, vzniku tokenu nebo doručení e-mailu.

### Postup a účinky

1. Endpoint zaloguje přijetí s maskovaným e-mailem a IP.
2. Vyhledá aktivního uživatele. Bez něj tiše skončí obecnou odpovědí.
3. Hledá nepoužitý a nevypršený token vytvořený v posledních pěti minutách. Nalezený token zastaví nový token **i nový e-mailový pokus**.
4. Jinak vygeneruje náhodný token, do DB uloží jen jeho hash a expiraci a commitne.
5. Až po commitu zavolá best-effort `_send_reset_email`.

Bez `SMTP_HOST`, `SMTP_USER` nebo `SMTP_PASSWORD` helper pouze zaloguje varování a vrátí se. Handler potom zapíše událost pojmenovanou `password_reset.email_sent`, protože helper nevyhodil výjimku; tento název není důkaz SMTP pokusu. Bez `PUBLIC_BASE_URL` obsahuje zpráva jen `glucobite://` odkaz a ruční kód. Zdroj nemá e-mailovou frontu ani retry.

Kontrola nedávného tokenu nemá explicitní zámek. Souběžné žádosti proto mohou obě projít kontrolou dříve, než druhá uvidí commit první.

<a id="api-5c9b3fceb815e56b"></a>
## POST `/api/v1/auth/reset-password`

**ID:** `API-5c9b3fceb815e56b` · **Implementace:** `routers.password_reset.reset_password`.

### Vstup

Povinný JSON model `ResetPasswordRequest`:

```json
{"token":"jednorazovy-retezec","new_password":"nove-heslo"}
```

Model vyžaduje dva řetězce. Pravidlo síly hesla se vyhodnotí v handleru společným `validate_password`, nikoli deklarací délky v modelu.

### Výsledky

| Výsledek | Význam |
|---|---|
| 200 | Heslo bylo změněno, token označen jako použitý a refresh tokeny odvolány; změny jsou commitnuté. |
| 400 | Token není nalezen/nepoužitý, vypršel nebo k němu chybí uživatel. |
| 422 | Nové heslo neprošlo společnou password policy nebo frameworkovou validací. |
| jiná chyba | Může vzniknout v DB, hashování nebo společných závislostech. |

Handler hash tokenu porovná s uloženým otiskem, zvlášť ověří expiraci, zahashuje heslo mimo hlavní event-loop práci, nastaví `used=True`, odvolá všechny refresh tokeny uživatele a commitne. Neobsahuje explicitní zámek proti dvěma souběžným spotřebám stejného tokenu; konkrétní výsledek kolize závisí také na transakčním a databázovém chování.

### Token vydaný správcem

Token může vystavit i skript `scripts/reset_heslo.py` na serveru. Tento endpoint ho přijme stejně jako token z e-mailu: platnost je výchozí 60 minut (5–120), starší nepoužité tokeny účtu jsou zneplatněné. Token mladší pěti minut zároveň zablokuje nový e-mailový token v `request-reset`. [Provozní postup](../../provoz/obnova-hesla-spravcem.md).

