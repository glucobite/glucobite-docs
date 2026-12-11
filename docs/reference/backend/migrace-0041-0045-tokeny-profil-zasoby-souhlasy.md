# Migrace 0041–0045: tokeny, profil, zásoby a souhlasy

Těchto pět revizí tvoří navazující úsek serverových migrací Alembic. Reference popisuje deset skutečných funkcí `upgrade() -> None` a `downgrade() -> None`, nikoli běh nad databází. [Technický průchod](../../technika/migrace-0041-0045-tokeny-profil-zasoby-souhlasy.md) vysvětluje pořadí a meze návratu.

Zdrojové soubory jsou pod `backend/migrations/versions/`; byly doslova přečteny 5. listopadu 2026 bez importu, SQL nebo DB připojení. Datum v hlavičce každého souboru je údaj autora zdroje, ne důkaz data nasazení. Existující runtime/modelové karty mají jiný rozsah a nezastupují jednotlivé migrační funkce.

## Pořadí revizí

| Revize | Předchůdce | Zdroj | Skutečná změna směrem nahoru |
|---|---|---|---|
| `0041` | `0040` | `backend/migrations/versions/0041_hash_auth_tokens_invalidate.py` | DELETE všech refresh a password-reset tokenových řádků; bez změny schématu. |
| `0042` | `0041` | `backend/migrations/versions/0042_encrypt_oura_tokens_reconnect.py` | DELETE všech Oura tokenových řádků; bez šifrování nebo změny schématu. |
| `0043` | `0042` | `backend/migrations/versions/0043_user_profile_next_appointment.py` | Nullable profilový sloupec `next_appointment_at`. |
| `0044` | `0043` | `backend/migrations/versions/0044_user_supplies.py` | Tabulka `user_supplies` a `user_id` index. |
| `0045` | `0044` | `backend/migrations/versions/0045_consent_tables.py` | Dvě souhlasové tabulky, indexy a nepodmíněné vložení pěti placeholder verzí. |

Všech pět deklarací má `branch_labels = None` a `depends_on = None`. Toto je pouze doložený lineární úsek revizí, nikoli nový audit všech migračních větví. Funkce bez explicitních parametrů používají Alembic `op` kontext; při normálním dokončení vracejí `None`. Nevydávají počet změněných řádků.

## Sloupce nových tabulek

Typy níže jsou skutečné SQLAlchemy deklarace. Serverový default určuje hodnotu při vynechání sloupce při vložení; není to nový výpočet aplikace nebo automatická změna při každém UPDATE. Primární ID mají `primary_key=True` a `autoincrement=True`; nullable příznak u nich není zvlášť napsán.

### `user_supplies`

| Sloupec | Typ | Omezení deklarovaná zde | Default deklarovaný zde |
|---|---|---|---|
| `id` | `Integer` | PK; autoincrement=True | `není uveden` |
| `user_id` | `Integer` | NOT NULL; FK users.id ON DELETE CASCADE | `není uveden` |
| `kind` | `String(20)` | NOT NULL; bez CHECK | `není uveden` |
| `label` | `String(100)` | nullable | `není uveden` |
| `quantity` | `Float` | NOT NULL; bez CHECK nezápornosti | `server_default="0"` |
| `units_per_item` | `Float` | nullable | `není uveden` |
| `days_per_item` | `Integer` | nullable | `není uveden` |
| `low_threshold` | `Float` | NOT NULL; bez CHECK | `server_default="2"` |
| `auto_track` | `Boolean` | NOT NULL | `server_default=text("true")` |
| `created_at` | `DateTime(timezone=True)` | NOT NULL | `server_default=text("now()")` |
| `updated_at` | `DateTime(timezone=True)` | NOT NULL; žádný on-update trigger této migrace | `server_default=text("now()")` |

### `consent_versions`

| Sloupec | Typ | Omezení deklarovaná zde | Default deklarovaný zde |
|---|---|---|---|
| `id` | `Integer` | PK; autoincrement=True | `není uveden` |
| `purpose` | `String(50)` | NOT NULL | `není uveden` |
| `version` | `Integer` | NOT NULL | `není uveden` |
| `text_hash` | `String(64)` | nullable | `není uveden` |
| `locale` | `String(10)` | NOT NULL | `server_default="cs"` |
| `is_active` | `Boolean` | NOT NULL | `server_default=text("true")` |
| `created_at` | `DateTime(timezone=True)` | NOT NULL | `server_default=text("now()")` |

### `user_consents`

| Sloupec | Typ | Omezení deklarovaná zde | Default deklarovaný zde |
|---|---|---|---|
| `id` | `Integer` | PK; autoincrement=True | `není uveden` |
| `user_id` | `Integer` | NOT NULL; FK users.id ON DELETE CASCADE | `není uveden` |
| `purpose` | `String(50)` | NOT NULL; bez FK na katalog | `není uveden` |
| `status` | `String(20)` | NOT NULL; bez CHECK hodnot | `není uveden` |
| `consent_version` | `Integer` | nullable; bez FK na `consent_versions` | `není uveden` |
| `locale` | `String(10)` | nullable | `není uveden` |
| `source` | `String(20)` | nullable | `není uveden` |
| `granted_at` | `DateTime(timezone=True)` | nullable | `není uveden` |
| `revoked_at` | `DateTime(timezone=True)` | nullable | `není uveden` |
| `created_at` | `DateTime(timezone=True)` | NOT NULL | `server_default=text("now()")` |
| `updated_at` | `DateTime(timezone=True)` | NOT NULL; žádný on-update trigger této migrace | `server_default=text("now()")` |

`user_supplies` má neunikátní `ix_user_supplies_user_id` nad `user_id`. `kind` není zdejší enum, kladnost množství či délky používání není v této migraci kontrolována. Není unikátní pár uživatel/druh. `auto_track=true` samo nespouští sledování zásob; `low_threshold=2` je deklarovaný default, nikoli klinický doporučený práh. Výpočty a oprávnění příslušných runtime vrstev jsou [samostatným kontextem modelů](modely.md).

`consent_versions` je globální katalog, bez `user_id`. Má `uq_consent_versions_purpose_version_locale` nad trojicí `purpose`, `version`, `locale` a neunikátní `ix_consent_versions_purpose` nad `purpose`. Unique nebrání více aktivním verzím, pokud se liší číslem verze.

`user_consents` má FK pouze pro `user_id`, ne pro `consent_version` do katalogu. Indexy `ix_user_consents_user_id` a `ix_user_consents_user_purpose` nejsou unique. Samotná migrace tedy neomezuje počet řádků uživatele pro jeden účel, nedefinuje CHECK hodnot statusu ani vzájemnou podmínku časů udělení a odvolání. FK a index nejsou přístupový filtr či RLS. `updated_at` default `now()` není automatický on-update trigger vytvořený touto migrací.

## Pět placeholder verzí v 0045

`_PURPOSES` obsahuje `care_analytics`, `model_training`, `labs_docs_processing`, `third_party_integrations` a `crash_reports`. Tyto konstanty jsou úmyslně přímo v migraci; neimportuje se kvůli nim aplikační enum. [Přijatý účelový model](darovani-udaje-a-ucely.md) je samostatný kontext.

Komentář mluví o „volitelném“ seedu, kód však volá `op.bulk_insert` bez podmínky. Každý z pěti katalogových řádků má `version=1`, `locale='cs'`, `is_active=True` a společnou hodnotu `datetime.now(timezone.utc)` vytvořenou při volání funkce. `text_hash` je SHA256 UTF-8 řetězce `placeholder:{purpose}:v1:cs`, nikoli hash skutečného znění dokumentu. Výpočet nebyl pro tuto dokumentaci spuštěn.

Nevzniká žádný řádek `user_consents`. Vložení globální placeholder verze samo neznamená udělení souhlasu, právní posouzení, schválení studie nebo nasazení. Skutečné [souhlasové runtime postupy](souhlasy-start.md) se tímto nevykonávají ani znovu neschvalují.

## Jednotlivé funkce

<a id="symbol-668ecb1e2c37286b"></a>

### 0041: `upgrade`

Identita: `SYMBOL-668ecb1e2c37286b`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0041_hash_auth_tokens_invalidate.py`, rozsah 33–36.

**Účel:** Zneplatní uložené refresh a password-reset tokeny vymazáním obou tabulek.

**Vstupy:** Bez explicitních parametrů. Alembic op používá nepřímý migrační DB kontext.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** Ve stanoveném pořadí předá `op.execute` SQL DELETE FROM `refresh_tokens` a DELETE FROM `password_reset_tokens`. Oba příkazy nemají WHERE ani `user_id` filtr. Nepřevádí tokeny na hash a nemění sloupce, indexy nebo constrainty.

**Vedlejší účinky a rozsah dat:** Odstranění všech řádků obou tabulek v tabulkovém prostoru zvoleném DB kontextem; žádné ukládání kopie či selekce pouze plaintext řádků. Zde se neodvolávají vzdálené tokeny a přímo se nevyhodnocují již vydané access tokeny.

**Chyby:** Žádný vlastní try/catch, if_exists nebo zajištění kompenzace; selhání op se propouští. Atomicita a rollback transakce závisí na Alembic/DB prostředí, nikoli na zde popsaném downgrade jako automatické obnově.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0041 ve směru upgrade; down_revision=0040. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** Hlavička vysvětluje zamýšlený bezpečnostní přechod a potřebu nových přihlášení/resetů. Samotné tělo nedokládá aktuální implementaci hash helperu, skutečný okamžik odhlášení každé relace ani provedené nasazení.

**Příklad M4145-01 — NOT_EXECUTED:** Dvě po sobě jdoucí DELETE bez WHERE odstraní všechny řádky `refresh_tokens` a `password_reset_tokens`; žádný token se nehashuje a schéma se nemění.

<a id="symbol-1ab8f61afea04ba2"></a>

### 0041: `downgrade`

Identita: `SYMBOL-1ab8f61afea04ba2`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0041_hash_auth_tokens_invalidate.py`, rozsah 39–41.

**Účel:** Ponechá nevratně smazané tokeny bez obnovy.

**Vstupy:** Bez parametrů; tělo nepoužívá op ani další vstup.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** Tělo obsahuje pouze pass. Nevolá SQL, nevytváří schéma a nečte zálohu.

**Vedlejší účinky a rozsah dat:** Žádná vlastní DB operace; předchozí obsah `refresh_tokens` a `password_reset_tokens` není z této funkce obnoven.

**Chyby:** Vlastní SQL nebo API chyby nejsou v no-op těle vyvolány, není zde catch ani recovery.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0041 ve směru downgrade; down_revision=0040. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** Jde o běžnou downgrade funkci s no-op tělem, nikoli o transakční rollback předchozí právě neúspěšné SQL operace.

**Příklad M4145-02 — NOT_EXECUTED:** Pass nevytvoří smazané řádky znovu. Downgrade po předchozím upgrade nedokáže obnovit refresh či reset tokeny.

<a id="symbol-08d026ade0129f4a"></a>

### 0042: `upgrade`

Identita: `SYMBOL-08d026ade0129f4a`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0042_encrypt_oura_tokens_reconnect.py`, rozsah 35–37.

**Účel:** Odstraní uložené Oura tokeny před zamýšleným novým propojením.

**Vstupy:** Bez explicitních parametrů. Alembic op používá nepřímý migrační DB kontext.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** Jediné `op.execute` předá DELETE FROM `oura_tokens` bez WHERE. Žádná schema změna ani průchod šifrovací službou není v těle.

**Vedlejší účinky a rozsah dat:** Vymazání všech tokenových řádků v tabulce včetně případných již zašifrovaných; žádné předchozí třídění podle formátu. Toto tělo nepřistupuje k historickým Oura měřením ani je nemaže.

**Chyby:** Žádný vlastní try/catch, if_exists nebo zajištění kompenzace; selhání op se propouští. Atomicita a rollback transakce závisí na Alembic/DB prostředí, nikoli na zde popsaném downgrade jako automatické obnově.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0042 ve směru upgrade; down_revision=0041. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** Komentář popisuje zavedení Fernet v jiné vrstvě. Migrace sama nic nešifruje, neprovádí OAuth autorizaci ani vzdálené odvolání oprávnění; nové propojení je samostatný runtime postup.

**Příklad M4145-03 — NOT_EXECUTED:** DELETE bez WHERE vyprázdní `oura_tokens` včetně jakéhokoli již zašifrovaného řádku; neprochází historie ani nezašifruje stará data.

<a id="symbol-e8f354f25ac31a54"></a>

### 0042: `downgrade`

Identita: `SYMBOL-e8f354f25ac31a54`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0042_encrypt_oura_tokens_reconnect.py`, rozsah 40–42.

**Účel:** Neobnovuje odstraněné Oura tokeny.

**Vstupy:** Bez parametrů; tělo nepoužívá op ani další vstup.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** Jediným příkazem těla je pass; žádné volání DB nebo API.

**Vedlejší účinky a rozsah dat:** Žádná vlastní operace a žádná rekonstrukce tokenu.

**Chyby:** Vlastní SQL nebo API chyby nejsou v no-op těle vyvolány, není zde catch ani recovery.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0042 ve směru downgrade; down_revision=0041. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** Downgrade není znovupropojení s poskytovatelem ani obnovení smazaného řádku ze zálohy.

**Příklad M4145-04 — NOT_EXECUTED:** Pass neobnoví Oura token ani neprovádí vzdálenou OAuth operaci.

<a id="symbol-d901789495451565"></a>

### 0043: `upgrade`

Identita: `SYMBOL-d901789495451565`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0043_user_profile_next_appointment.py`, rozsah 23–27.

**Účel:** Doplní do profilu nullable datum a čas příští kontroly.

**Vstupy:** Bez explicitních parametrů. Alembic op používá nepřímý migrační DB kontext.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** `op.add_column` přidá `user_profiles.next_appointment_at` jako `DateTime(timezone=True)`, nullable=True. Bez server defaultu, datového UPDATE nebo kopírování z jiné tabulky.

**Vedlejší účinky a rozsah dat:** Schema změna profilové tabulky všech uživatelů; nevyplní žádný konkrétní termín a nenaplánuje notifikaci. Deklarovaný timezone flag nepřidává zvláštní sloupec názvu IANA zóny.

**Chyby:** Žádný vlastní try/catch, if_exists nebo zajištění kompenzace; selhání op se propouští. Atomicita a rollback transakce závisí na Alembic/DB prostředí, nikoli na zde popsaném downgrade jako automatické obnově.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0043 ve směru upgrade; down_revision=0042. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** Hlavičkový účel odpočtu a připomínek není implementace těchto funkcí. Typ se popisuje jako skutečná SQLAlchemy deklarace; žádný DB introspection nebo ověření aplikovaného schématu neproběhlo.

**Příklad M4145-05 — NOT_EXECUTED:** Přidá nullable `DateTime(timezone=True)` `next_appointment_at` bez defaultu či backfillu; nestanoví žádný uživatelův termín ani připomínku.

<a id="symbol-27b4e51569e9a011"></a>

### 0043: `downgrade`

Identita: `SYMBOL-27b4e51569e9a011`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0043_user_profile_next_appointment.py`, rozsah 30–31.

**Účel:** Odstraní profilový sloupec termínu kontroly.

**Vstupy:** Bez explicitních parametrů. Alembic op používá nepřímý migrační DB kontext.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** `op.drop_column` pro `user_profiles` a `next_appointment_at`; bez if_exists nebo předchozí archivace.

**Vedlejší účinky a rozsah dat:** Odstranění sloupce i případných hodnot uložených od jeho vzniku pro všechny profily.

**Chyby:** Žádný vlastní try/catch, if_exists nebo zajištění kompenzace; selhání op se propouští. Atomicita a rollback transakce závisí na Alembic/DB prostředí, nikoli na zde popsaném downgrade jako automatické obnově.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0043 ve směru downgrade; down_revision=0042. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** Tělo nevrací termíny do mobilního lokálního nastavení, nemigruje časové zóny a neruší či neplánuje mobilní notifikace.

**Příklad M4145-06 — NOT_EXECUTED:** Odstraní sloupec včetně jeho případných uložených termínů; žádná kopie do jiné tabulky není v těle.

<a id="symbol-aaa54667e700c582"></a>

### 0044: `upgrade`

Identita: `SYMBOL-aaa54667e700c582`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0044_user_supplies.py`, rozsah 21–54.

**Účel:** Vytvoří serverovou tabulku uživatelských zásob a její `user_id` index.

**Vstupy:** Bez explicitních parametrů. Alembic op používá nepřímý migrační DB kontext.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** `op.create_table` `user_supplies` deklaruje 11 sloupců uvedených ve schématu. Následuje `op.create_index` ix_user_supplies_user_id nad `user_id`, bez unique=True. Žádný seed, backfill, SELECT či UPDATE existujících dat.

**Vedlejší účinky a rozsah dat:** Nová tabulka s FK users.id ON DELETE CASCADE, primárním autoincrement ID a serverovými defaulty `quantity`=0, `low_threshold`=2, `auto_track`=true a časy now(). Default času při vložení není automatický trigger aktualizace `updated_at`.

**Chyby:** Žádný vlastní try/catch, if_exists nebo zajištění kompenzace; selhání op se propouští. Atomicita a rollback transakce závisí na Alembic/DB prostředí, nikoli na zde popsaném downgrade jako automatické obnově.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0044 ve směru upgrade; down_revision=0043. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** V této migraci není enum/CHECK pro kind, rozsah množství nebo days_per_item, unique user/kind ani výpočet zbývajících dní/TDD. `user_id` FK a index nejsou přístupový filtr nebo RLS. Číselný default prahu není klinické doporučení.

**Příklad M4145-07 — NOT_EXECUTED:** Vytvoří prázdnou `user_supplies` s 11 sloupci a nonunique `user_id` indexem. Deklarovaný server default `quantity`=0, `low_threshold`=2, `auto_track`=true není CHECK ani výpočet zásob.

<a id="symbol-ed925dc1cafa2c8b"></a>

### 0044: `downgrade`

Identita: `SYMBOL-ed925dc1cafa2c8b`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0044_user_supplies.py`, rozsah 57–59.

**Účel:** Zruší tabulku zásob včetně všech záznamů.

**Vstupy:** Bez explicitních parametrů. Alembic op používá nepřímý migrační DB kontext.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** Nejprve `op.drop_index` ix_user_supplies_user_id s table_name=`user_supplies`, potom `op.drop_table` `user_supplies`.

**Vedlejší účinky a rozsah dat:** Odstraní index a celou tabulku všech uživatelů; žádné uložení zásob do alternativní tabulky.

**Chyby:** Žádný vlastní try/catch, if_exists nebo zajištění kompenzace; selhání op se propouští. Atomicita a rollback transakce závisí na Alembic/DB prostředí, nikoli na zde popsaném downgrade jako automatické obnově.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0044 ve směru downgrade; down_revision=0043. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** Pořadí je výslovné, ale tělo nemá if_exists a samo neprokazuje transakční garanci či bezpečnost opakovaného ručního běhu.

**Příklad M4145-08 — NOT_EXECUTED:** Nejprve zruší `user_id` index, pak celou `user_supplies` se všemi daty všech uživatelů.

<a id="symbol-e93175a4c1d8169a"></a>

### 0045: `upgrade`

Identita: `SYMBOL-e93175a4c1d8169a`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0045_consent_tables.py`, rozsah 40–123.

**Účel:** Založí globální katalog verzí textů a uživatelské stavy souhlasu s placeholder seedem.

**Vstupy:** Bez explicitních parametrů. Alembic op používá nepřímý migrační DB kontext.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** Nejprve `consent_versions` se 7 sloupci, unique(purpose,version,locale) a purpose indexem. Potom `user_consents` s 11 sloupci, FK users.id ON DELETE CASCADE a dvěma nonunique indexy. Následuje nepodmíněný bulk_insert pěti katalogových řádků z _PURPOSES; konkrétní seed parametry a omezení jsou popsány zvlášť.

**Vedlejší účinky a rozsah dat:** Vytváří obě tabulky a jejich indexy. Seed má společný `datetime.now(timezone.utc)`, verzi 1, locale cs, is_active=True a SHA256 UTF8 placeholder:{purpose}:v1:cs. Nevytváří žádný `user_consents` a nekopíruje skutečné právní texty či starší souhlasy.

**Chyby:** Žádný vlastní try/catch, if_exists nebo zajištění kompenzace; selhání op se propouští. Atomicita a rollback transakce závisí na Alembic/DB prostředí, nikoli na zde popsaném downgrade jako automatické obnově.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0045 ve směru upgrade; down_revision=0044. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** Komentář volitelný seed není doplněn podmínkou. Unique katalogu neomezuje počet aktivních verzí napříč čísly verze; user/purpose index není unique. Není FK `consent_version` na katalog, status CHECK ani podmínka časů granted/revoked. Seed není skutečný souhlas, právní posouzení či schválení studie.

**Příklad M4145-09 — NOT_EXECUTED:** Vytvoří globální katalog a per-user stavovou tabulku plus indexy a nepodmíněně seedne pět globálních placeholder verzí; nevloží `user_consents` a nezíská skutečný uživatelský souhlas.

<a id="symbol-a4e3df91bc827626"></a>

### 0045: `downgrade`

Identita: `SYMBOL-a4e3df91bc827626`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0045_consent_tables.py`, rozsah 126–131.

**Účel:** Odstraní obě souhlasové tabulky a všechny jejich záznamy.

**Vstupy:** Bez explicitních parametrů. Alembic op používá nepřímý migrační DB kontext.

**Výstup:** Po normálním dokončení `None`; žádný počet řádků nebo návratový objekt se nevrací.

**Pořadí a větve:** Pořadí: drop ix_user_consents_user_purpose; drop ix_user_consents_user_id; drop `user_consents`; drop ix_consent_versions_purpose; drop `consent_versions`. Unique katalogu zaniká s tabulkou, není zde další samostatný drop constraint.

**Vedlejší účinky a rozsah dat:** Ztráta uživatelských stavů a globálních verzí včetně pěti seedů a všech následně vložených verzí; bez zálohy či převodu do jiné evidence.

**Chyby:** Žádný vlastní try/catch, if_exists nebo zajištění kompenzace; selhání op se propouští. Atomicita a rollback transakce závisí na Alembic/DB prostředí, nikoli na zde popsaném downgrade jako automatické obnově.

**Čas a životnost:** Synchronní jednorázová migrační funkce bez async/await, zámku či retry. Pořadí příkazů je pořadí těla; žádný doložený běh DB, měření nebo per-user runtime úloha.

**Volající a revize:** Alembic při přechodu revize 0045 ve směru downgrade; down_revision=0044. Tento zdroj nedokládá, kdy nebo na kterém serveru byl přechod proveden.

**Meze komentářů a kontextu:** Tělo neodesílá žádost o odvolání jiným službám a neprovádí právní či auditní vyhodnocení smazání. Transakční rollback běhu je samostatná věc; tato downgrade funkce data nearchivuje.

**Příklad M4145-10 — NOT_EXECUTED:** Ve stanoveném pořadí zruší dva `user_consents` indexy, celou `user_consents`, globální purpose index a `consent_versions` včetně seedů a dalších dat.

## Společné meze návratu a bezpečnosti

`DELETE` v 0041 a 0042 je globální ve smyslu všech řádků příslušné tabulky vybrané migračním DB kontextem; nejde o pokyn ke všem databázím nebo schématům systému. Není zde filtr přihlášeného uživatele ani podmínka „jen plaintext“. Samotné smazání není hashování, šifrování či vzdálené odvolání oprávnění. Podrobnosti autentizace mají [vlastní kontrakty](autentizace.md).

Downgrade se liší od rollbacku neúspěšné běžící transakce. No-op downgrade tokeny neobnoví; drop sloupce/tabulky může odstranit hodnoty všech uživatelů. Těla nemají vlastní kompenzační archiv nebo catch. Atomicita skutečného běhu se řídí prostředím Alembic a DB a nebyla spuštěním ověřena.

Žádné skutečné tokeny, pacientská data, DB nebo env se kvůli této referenci nečtou. Dokumentace není provedená migrace, ověření serverového stavu, kryptografická bezpečnostní přejímka nebo klinické či právní schválení.
