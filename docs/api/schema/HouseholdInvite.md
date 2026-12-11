# `HouseholdInvite`

[Schémata](README.md) · [API domácnosti](../domacnost.md) · [Technický průchod](../../technika/domacnost-pozvanky-a-prvni-spravce.md)

ORM model a migrace 0107 používají tabulku `household_invites`.

| Pole | Databázový typ | Null | Význam |
|---|---|---:|---|
| `id` | integer, autoincrement PK | ne | Identita pozvánky. |
| `code_hash` | varchar(64) | ne | SHA-256 hex normalizovaného kódu s `jwt_secret_key` pepperem; unikátní index. |
| `note` | varchar(120) | ano | Správcova poznámka; router trimuje a prázdno ukládá jako null. |
| `created_by` | integer | ano | ID autora; bez foreign key. |
| `used_by_user_id` | integer | ano | ID účtu, který kód spotřeboval; bez foreign key. |
| `used_at` | timestamptz | ano | UTC čas spotřeby. |
| `expires_at` | timestamptz | ne | Konec platnosti; rovnost s `now` už znamená expired. |
| `revoked_at` | timestamptz | ano | UTC čas odvolání. |
| `revoked_by` | integer | ano | ID správce, který odvolal; bez foreign key. |
| `created_at` | timestamptz | ne | Serverový default `now()`. |
| `updated_at` | timestamptz | ne | Serverový default `now()`; ORM model má `onupdate=func.now()`, migrace nemá DB trigger ani server-on-update. |

## Stavový výpočet

Stav není uložený sloupec. Funkce vrací první odpovídající hodnotu:

1. `used`, pokud `used_by_user_id` není null,
2. `revoked`, pokud `revoked_at` není null,
3. `expired`, pokud `expires_at <= now`,
4. jinak `active`.

Tato priorita znamená, že ručně nekonzistentní řádek s `used_by_user_id` i `revoked_at` se zobrazí jako used. Schéma nemá check constraint, který by vzájemnou kombinaci časů a ID vynucoval.

## Vztahy a mazání

Pole `created_by`, `used_by_user_id` a `revoked_by` nejsou cizí klíče. Neexistuje cascade delete ani `ON DELETE` pravidlo. Smazání účtu proto invitation řádky samo neodstraní; registrace navíc ověřuje, že autor stále existuje, je aktivní a správce.

Downgrade 0107 odstraní unikátní index a celou tabulku, tedy všechny kódy, stavy i auditní časy pozvánek. Upgrade při existující tabulce nic nekontroluje ani nedoplňuje.

## API tvary

Create response přidává plaintext `code` a `invite_link`, které nejsou sloupci. List item naopak nevrací kód ani hash a přidává odvozený `status`. Datetimes serializuje `_iso`; naivní hodnotu označí jako UTC a aware hodnotu ponechá v jejím offsetu.

## Důkaz

Popis modelu vychází z uvedeného staticky přezkoumaného zdroje. Migrace 0107 přišla s backendem **1.50.0**, který projekt hlásí jako nasazený 29. října 2026 v 15:21 s `alembic current` 0107 (head). Model ani migrace se v pozdějších vydáních nezměnily. Nasazení 1.51.0 až 1.54.0 (mezi nimi backend **1.52.0** od 30. října ve 20:35, dříve uváděný jako poslední doložený provoz) proběhla bez migrace a evidence u nich uvádí schéma 0107. Backend **1.54.2** (6. listopadu 2026) přešel na schéma 0109; migrace 0109 navazuje přímo na 0107 a mění jen výchozí interval darování v `donation_settings`, tabulku `household_invites` nemění. Backend **1.55.1** byl nasazen 12. listopadu 2026 v 07:31 (revize `d240ba394`, schéma 0109; `docs/changelog/EVIDENCE-NASAZENI-SERVER.md`, řádek 96). Naposledy je doložen backend **1.56.0** od 18. listopadu 2026 v 09:33 (revize `1dae80729`, stále schéma 0109; tamtéž, řádek 99). Dokumentátor migraci ani databázi nespouštěl a doklad nasazení není úplnou inspekcí všech sloupců a indexů. [Evidence vydání](../../zmeny/vydani.md) uvádí okolnosti jednotlivých nasazení včetně přerušeného PC spojení u 1.50.0.