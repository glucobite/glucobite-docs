# API domácnosti a registrace pozvaného účtu

[API rozcestník](README.md) · [Schéma pozvánky](schema/HouseholdInvite.md) · [Technický průchod](../technika/domacnost-pozvanky-a-prvni-spravce.md)

Všechny household operace mají prefix `/api/v1/household`, vyžadují běžný Bearer token aktivního uživatele a navíc `is_admin=true`. Nejsou za zámkem souhlasu. Server považuje všechny správce instance za správce jedné sady pozvánek.

## `POST /api/v1/household/invites`

Vytvoří pozvánku a vrátí plaintext kód právě v této odpovědi.

Požadavek:

```json
{"note":"člen rodiny"}
```

`note` je nepovinné, nejvýše 120 znaků; prázdný či whitespace text se ukládá jako `null`.

Odpověď 201 obsahuje `id`, `code`, `invite_link`, `note`, `expires_at` a případné `created_at`. Kód má čtyři skupiny po čtyřech znacích a v DB se neukládá. Deep link může obsahovat URL serveru z `PUBLIC_BASE_URL`.

Chyby: 401 bez platné identity, 403 pro neadmina, 409 při sekvenčně zjištěných 20 aktivních pozvánkách a 422 při neplatném těle. Limit 20 není pod zámkem a není tvrdým DB constraintem; souběžné create požadavky jej mohou překročit. Neošetřená DB chyba před commitem není převedena na vlastní household reason code.

## `GET /api/v1/household/invites`

Vrátí všechny pozvánky společné serverové domácnosti v pořadí `created_at DESC, id DESC`. Položka obsahuje `id`, `note`, `status`, `expires_at`, `created_at`, `used_at` a `revoked_at`; neobsahuje plaintext kód ani `code_hash`.

`status` je jeden z `used`, `revoked`, `expired`, `active` v tomto pořadí priority. Výpočet probíhá při každém čtení proti jednomu UTC `now`. Endpoint nemá stránkování. Used nyní znamená vyplněné used_by_user_id nebo used_at, takže odstranění uživatelské vazby při výmazu účtu použitý kód neobnoví. [Úklid vazeb](../technika/overeni-emailu-a-vymaz-pozvanek.md#jak-souvisi-vymaz-uctu-s-pozvankami).

## `DELETE /api/v1/household/invites/{invite_id}`

Zamkne řádek pozvánky. První odvolání nastaví `revoked_at` a `revoked_by`, commitne a vrátí 204. Opakování již odvolané pozvánky je idempotentní 204 bez nového commitu. Neexistující ID vrátí 404; již použitá pozvánka vrátí 409.

Operace nemaže účet vytvořený dřívějším použitím. Router nemá endpoint pro změnu role, úpravu člena, odpojení účtu ani sdílení dat.

## `POST /api/v1/auth/register`

Stejný endpoint obsluhuje čtyři rozdílné cesty. Společné tělo:

```json
{
  "email":"novy@example.invalid",
  "password":"<silne-heslo>",
  "locale":"cs",
  "timezone":"Europe/Prague",
  "invite_code":"ABCD-EFGH-JKMP-QRST"
}
```

`password` má strukturální délku 1–128 a služba navíc uplatní společnou password policy. `locale` má nejvýše 10, `timezone` 64 a `invite_code` 64 znaků. E-mail se trimuje, převádí na lower-case a kontroluje jednoduchým tvarem.

Na úplně prázdném serveru se nejprve zkouší první správce. V současném kódu repozitáře (R3-8) vznikne jen s jednorázovým [instalačním kódem](../reference/backend/instalacni-kod.md) z logu serveru v `invite_code`; doložený backend 1.52.0 jej zakládá bez kódu. Na serveru s účty se s kódem nejprve zkusí household pozvánka. Validní kód vytvoří neadminní účet i při vypnuté veřejné a studijní registraci. Potom se případně pokračuje veřejnou nebo studijní větví. Neprázdné FIRST_ADMIN_EMAIL omezuje tuto první-admin větev navíc na shodu trim/lower; neshoda je po auditu a commitu 403 a nepokračuje dál. [Konkrétní podmínky a chyby](../provoz/prvni-spravce-a-pozvanky.md#vyhrazeny-prvni-spravce).

Household registrace vrací 202 jak pro nový, tak existující e-mail. Při duplicitě se kód nespotřebuje. Neplatný household kód vrátí přímo 403 jen když jsou veřejná i studijní registrace vypnuté; jinak jej následující větev může ignorovat nebo posoudit jako studijní kód. Endpoint neautologinuje. Nový household účet má email_verified=False a až po commitu plánuje ověřovací zprávu. Duplicitní adresa ji neposílá. [Webové ověření](autentizace.md#overeni-emailu) je jiný token než jednorázový registrační kód.

## Vydání

Tento kontrakt vychází z aktuálního zdroje a migrace 0107. Přesné doložené verze, buildy a nasazení sleduje [matice vydání](../zmeny/vydani.md). Zdrojový kontrakt ani capability údaj samy nedokládají, že je konkrétní server již provozně zpřístupnil; to platí také pro ověřovací tok e-mailu.
