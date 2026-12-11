# Migrace 0052–0056: identita, reportové tokeny a modelové vstupy

Pět navazujících serverových revizí Alembic má deset funkcí `upgrade() -> None` a `downgrade() -> None`. [Technický průchod](../../technika/migrace-0052-0056-identita-tokeny-modely.md) vysvětluje jejich pořadí a vratnost. Nejde o spuštění migrací, připojení účtu nebo test modelu.

Zdrojové texty pod `backend/migrations/versions/` byly čteny 5. listopadu 2026. Pevný hostový default a účetně konkrétní komentáře se zde neopisují; struktura defaultu a všech sloupců je doložena zvlášť. Žádné skutečné tokeny, identity, senzory ani predikce nebyly načteny z provozu. Datum hlavičky není důkaz nasazení.

## Pořadí revizí

| Revize | Předchůdce | Zdroj |
|---|---|---|
| `0052` | `0051` | `backend/migrations/versions/0052_account_fields_carbs_limit.py` |
| `0053` | `0052` | `backend/migrations/versions/0053_report_token_hash.py` |
| `0054` | `0053` | `backend/migrations/versions/0054_libre_connection.py` |
| `0055` | `0054` | `backend/migrations/versions/0055_model_a_shadow.py` |
| `0056` | `0055` | `backend/migrations/versions/0056_dose_meal_carbs_snapshot.py` |

`branch_labels` a `depends_on` jsou u všech pěti `None`. Vstupem bezparametrických funkcí je nepřímý Alembic DB kontext; při normálním dokončení vracejí `None`, nikoli počet řádků nebo úspěšnost API.

## Přidané a změněné sloupce

| Revize | Tabulka/sloupec | Typ | Nullable | Serverový default |
|---|---|---|---|---|
| `0052` | `user_profiles.first_name` | `String(100)` | `True` | `není uveden` |
| `0052` | `user_profiles.last_name` | `String(100)` | `True` | `není uveden` |
| `0052` | `user_profiles.address` | `String(255)` | `True` | `není uveden` |
| `0052` | `user_profiles.carbs_max_g` | `Integer` | `True` | `500` |
| `0053` | `report_tokens.token_hash` | `String(64)` | `True` | `není uveden` |
| `0056` | `insulin_doses.meal_carbs_snapshot` | `Float` | `True` | `není uveden` |
| `0056` | `insulin_doses.meal_carbs_snapshot_at` | `DateTime(timezone=True)` | `True` | `není uveden` |

V 0052 jsou všechna čtyři pole nullable. `carbs_max_g` má default 500, ale není `NOT NULL` a nemá zdejší CHECK kladnosti nebo rozsahu. Default sám neimplementuje per-user validaci jídel a neznamená klinické schválení 500 g. Jméno a adresa se nevytahují ze žádného existujícího zdroje.

0056 nezapisuje konkrétní snapshot do nové dvojice sloupců a zpětně jej nedopočítává. Není zde CHECK vyžadující současnou přítomnost hodnoty a času, propojení s událostí jídla ani ochranný trigger. [Přijatý párovací kontext](parovani-davek.md) má vlastní smlouvy; tvrzení komentáře o všech linkovacích cestách se touto DDL migrací znovu nepotvrzuje.

## Skutečný backfill reportových tokenů v 0053

Po přidání nullable `token_hash` vzniká neunikátní `ix_report_tokens_token_hash`. Přes `op.get_bind()` se provede tento zdrojový výběr; pro dokumentaci spuštěn nebyl:

```sql
SELECT id, token FROM report_tokens WHERE token IS NOT NULL
```

`fetchall()` načte všechny odpovídající výsledky do paměti. Smyčka pro každý řádek použije `hashlib.sha256(_token.encode("utf-8")).hexdigest()` a parametrizovaný `UPDATE ... token_hash=:h WHERE id=:i`. Kód neanotuje ani dodatečně nekontroluje typ `_token`; vyžaduje použitelnou metodu `encode`. Výraz neobsahuje pepper ani salt. Nesimuluje se zde výpočet s žádným skutečným tokenem.

Filtr nerozlišuje expiraci nebo revokaci a nevynechává prázdný nenulový řetězec. Není tu chunking nebo vlastní catch. Vzniklé schéma nevyžaduje `NOT NULL` `token_hash` ani unique digest.

Potom `op.alter_column` pouze povolí `NULL` v původním `token`; `existing_type=String(64)` je informace o dosavadním typu, nikoli zde vyžádaná změna typu. Poslední příkaz je globální pro příslušnou tabulku:

```sql
UPDATE report_tokens SET token = NULL
```

Nejde o `DELETE` a nevzniká archiv plaintextu. Dosavadní token index a unique tato migrace explicitně neruší. Směr dolů zahodí digestový index a sloupec, ale neobnoví plaintext ani nevrátí `token` na `NOT NULL`. Hlavičkové očekávání zachování starých odkazů závisí také na runtime generátoru a validátoru; zde neproběhl HTTP test funkčních odkazů nebo nová kryptografická přejímka.

## Nové tabulky

Níže jsou skutečné SQLAlchemy deklarace. Primární ID mají `primary_key=True` a `autoincrement=True`; nullable není zvlášť uvedeno. `now()` default při vložení není automatická aktualizace při každém UPDATE.

### `libre_connections`

| Sloupec | Typ | Omezení zde | Default zde |
|---|---|---|---|
| `id` | `Integer` | PK; autoincrement=True | `není uveden` |
| `user_id` | `Integer` | NOT NULL; FK users.id ON DELETE CASCADE | `není uveden` |
| `enc_email` | `Text` | NOT NULL; bez zdejšího šifrovacího volání | `není uveden` |
| `enc_password` | `Text` | NOT NULL; bez zdejšího šifrovacího volání | `není uveden` |
| `region` | `String(255)` | NOT NULL | `pevný serverový host, hodnota zde neopisována` |
| `patient_id` | `String(100)` | nullable | `není uveden` |
| `is_active` | `Boolean` | NOT NULL | `server_default="true"` |
| `last_sync_at` | `DateTime(timezone=True)` | nullable | `není uveden` |
| `sensor_serial` | `String(100)` | nullable | `není uveden` |
| `sensor_activated_at` | `DateTime(timezone=True)` | nullable | `není uveden` |
| `sensor_expires_at` | `DateTime(timezone=True)` | nullable | `není uveden` |
| `created_at` | `DateTime(timezone=True)` | NOT NULL | `server_default=text("now()")` |
| `updated_at` | `DateTime(timezone=True)` | NOT NULL; bez zdejšího on-update triggeru | `server_default=text("now()")` |

### `model_a_shadow_predictions`

| Sloupec | Typ | Omezení zde | Default zde |
|---|---|---|---|
| `id` | `Integer` | PK; autoincrement=True | `není uveden` |
| `user_id` | `Integer` | NOT NULL; FK users.id ON DELETE CASCADE | `není uveden` |
| `model_id` | `String(100)` | nullable | `není uveden` |
| `contract_version` | `String(50)` | nullable | `není uveden` |
| `sensor_source` | `String(50)` | nullable | `není uveden` |
| `decision_at` | `DateTime(timezone=True)` | NOT NULL | `není uveden` |
| `target_at` | `DateTime(timezone=True)` | NOT NULL | `není uveden` |
| `predicted_value` | `Float` | nullable | `není uveden` |
| `interval_low` | `Float` | nullable | `není uveden` |
| `interval_high` | `Float` | nullable | `není uveden` |
| `status` | `String(20)` | NOT NULL; bez zdejšího enum/CHECK | `není uveden` |
| `reason` | `String(255)` | NOT NULL | `server_default=""` |
| `latency_ms` | `Float` | nullable | `není uveden` |
| `created_at` | `DateTime(timezone=True)` | NOT NULL | `server_default=text("now()")` |
| `actual_cgm` | `Float` | nullable | `není uveden` |
| `actual_filled_at` | `DateTime(timezone=True)` | nullable | `není uveden` |

`libre_connections` má unique index `ix_libre_connections_user_id`. Povoluje tak nejvýše jeden řádek na uživatele; FK uživatele má `ON DELETE CASCADE`. Názvy `enc_email` a `enc_password` neprovádějí šifrování a `is_active=true` samo neznamená přihlášení nebo běžící úlohu. Migrace nevytváří senzorovou relaci, nespouští poller a nedokládá nepřetržité či bezvýpadkové získávání hodnot. Konkrétní pevný host se neopisuje, jeho serverový default a `nullable=False` jsou doložené strukturální vlastnosti.

Shadow tabulka má unique constraint `uq_model_a_shadow_user_decision` nad `user_id` a `decision_at`. Jiné `model_id` či `contract_version` nejsou součástí této jedinečnosti. Constraint sám neprovádí `INSERT ... ON CONFLICT DO NOTHING`, jehož záměr zmiňuje komentář.

Index `ix_model_a_shadow_fill` je neunikátní PostgreSQL partial index nad `user_id`, `target_at`, s deklarovanou podmínkou `actual_filled_at IS NULL`. Tato podmínka se neptá, zda `actual_cgm` je prázdné; nejde o obecnou kontrolu obou polí.

Komentářový záměr omezeného shadow provozu není SQL omezení konkrétního vlastníka. Není zde CHECK horizontu mezi `decision_at` a `target_at`, klinického rozsahu hodnot, pořadí intervalů, slovníku statusů nebo párové přítomnosti skutečné hodnoty a času. Tato migrace nevkládá predikci, nespouští [Model A](model-a-interval-90.md) a nepředstavuje nové schválení jeho výsledku.

## Jednotlivé funkce

<a id="symbol-81fef4579e3a137a"></a>

### 0052: `upgrade`

Identita: `SYMBOL-81fef4579e3a137a`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0052_account_fields_carbs_limit.py`, rozsah 36–57.

**Účel:** Přidá volitelnou identitu účtu a nullable sacharidový limit do profilu.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Čtyři `op.add_column` v pořadí first_name:`String(100)`, last_name:`String(100)`, address:`String(255)`, `carbs_max_g`:`Integer`. Všechny nullable=True; pouze `carbs_max_g` má server_default="500". Žádný index, CHECK nebo datový UPDATE.

**Vedlejší účinky:** Rozšíření profilové tabulky; serverový default není explicitní vyplnění skutečného jména/adresy a NULL je dovolen i pro `carbs_max_g`.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL chyba se propouští; atomické dokončení a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0052 ve směru upgrade; down_revision=0051. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Hlavička popisuje per-user bezpečnostní strop, ale migrace nezavádí validátor jídel, clamp, kladnost nebo klinické schválení hodnoty 500 g.

**Příklad M5256-01 — NOT_EXECUTED:** Přidá čtyři nullable profilové sloupce. I `carbs_max_g` dovoluje NULL navzdory server defaultu 500; neprovádí se CHECK ani validátor jídla.

<a id="symbol-ae16f54ec1a4cecc"></a>

### 0052: `downgrade`

Identita: `SYMBOL-ae16f54ec1a4cecc`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0052_account_fields_carbs_limit.py`, rozsah 60–64.

**Účel:** Odstraní čtyři přidané profilové sloupce.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Pořadí drop_column: `carbs_max_g`, address, last_name, first_name. Bez archivace či přesunu do users.

**Vedlejší účinky:** Odstranění případných hodnot profilu všech uživatelů; samotné users řádky cíleně nemaže.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL chyba se propouští; atomické dokončení a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0052 ve směru downgrade; down_revision=0051. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Návrat neobnovuje jiný validátor a nevrací identity nebo limity do mobilních lokálních nastavení.

**Příklad M5256-02 — NOT_EXECUTED:** Postupně zanikne `carbs_max_g`, address, last_name a first_name včetně případných hodnot.

<a id="symbol-4ee942e11eeee715"></a>

### 0053: `upgrade`

Identita: `SYMBOL-4ee942e11eeee715`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0053_report_token_hash.py`, rozsah 39–72.

**Účel:** Převede uložené reportové bearer tokeny na digest a odstraní jejich plaintext hodnoty.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma. U 0053 se navíc čtou řádky z DB pouze při skutečném spuštění migrace.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Nejprve přidá nullable `String(64)` `token_hash` a neunikátní index. Přes `op.get_bind` načte `fetchall` výsledky SELECT id,token WHERE token IS NOT NULL. Pro každý řádek spočítá hashlib.sha256(_token.encode("utf-8")).hexdigest() a parametrizovaný UPDATE `token_hash`=:h WHERE id=:i. Potom alter_column token s existing_type=`String(64)` pouze povolí NULL a poslední UPDATE nastaví token=NULL bez WHERE.

**Vedlejší účinky:** Skutečný backfill se zpracovává po řádcích v Pythonu; původní bearer řetězce by se při spuštění načetly do paměti, ale dokumentace žádné nenačetla. Tělo neprovádí DELETE reportových řádků, cíleně nuluje plaintext celé tabulky. Stávající token index/unique tato migrace explicitně neruší.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL a případná chyba encode/hash z 0053 se propouští; atomické dokončení a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0053 ve směru upgrade; down_revision=0052. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Není filtr expirace nebo revokace, není chunking a není validace tokenového formátu. IS NOT NULL nevynechá prázdný řetězec. Hash výraz nemá pepper ani salt. Hlavičkové tvrzení o funkčních starých odkazech vyžaduje odpovídající runtime validátor; tímto source čtením neproběhl HTTP či kryptografický bezpečnostní test.

**Příklad M5256-03 — NOT_EXECUTED:** Pouze nenulové tokenové hodnoty vstoupí do `fetchall`/backfillu; prázdná nenulová hodnota není filtrem vynechána. Po běžném dokončení poslední UPDATE nastaví původní token na NULL všem řádkům. Žádný token nebo hash se zde skutečně nevypočítal.

<a id="symbol-5b456b7310b08618"></a>

### 0053: `downgrade`

Identita: `SYMBOL-5b456b7310b08618`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0053_report_token_hash.py`, rozsah 75–80.

**Účel:** Odstraní digestový sloupec a index, bez obnovy plaintext tokenů.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma. Tento směr neprovádí tokenový SELECT ani hashování.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Drop ix_report_tokens_token_hash, potom drop `report_tokens`.`token_hash`. Není další alter_column pro token.

**Vedlejší účinky:** Zahodí uložené digests a token zůstává nullable; předchozí globálně NULLované hodnoty nejsou obnoveny.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL chyba se propouští; tento směr nevolá encode/hash. Atomicita a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0053 ve směru downgrade; down_revision=0052. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Nejde o symetrickou obnovu schématu a dat. Tělo neumí regenerovat původní bearer hodnotu ani potvrdit funkčnost starého odkazu po návratu.

**Příklad M5256-04 — NOT_EXECUTED:** Zanikne hashový index a sloupec. Původní token zůstane nullable a jeho plaintext se neobnoví.

<a id="symbol-661ef69fae652be0"></a>

### 0054: `upgrade`

Identita: `SYMBOL-661ef69fae652be0`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0054_libre_connection.py`, rozsah 26–58.

**Účel:** Vytvoří serverovou evidenci jednoho Libre připojení na uživatele.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Vytvoří `libre_connections` se 13 sloupci a následně unique index ix_libre_connections_user_id. FK user_id→users.id má ON DELETE CASCADE. Region má pevný serverový host default a nullable=False; konkrétní literal se do balíku nekopíruje.

**Vedlejší účinky:** Vznik tabulky a indexu; enc_email/enc_password jsou SQL `Text`, is_active má default true, created_at/updated_at now(). Žádný seed nebo datový backfill.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL chyba se propouští; atomické dokončení a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0054 ve směru upgrade; down_revision=0053. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Samotný název enc_* není šifrování a default is_active není přihlášení ani běžící poller. Hlavička o nepřetržité dostupnosti a bezvýpadkových datech není schema garance; API ani zařízení se nespustily.

**Příklad M5256-05 — NOT_EXECUTED:** Vznikne 13sloupcová tabulka a unique user_id index; samotné `Text` enc_* a is_active=true neprovedou šifrování nebo přihlášení.

<a id="symbol-72329d4936231c5b"></a>

### 0054: `downgrade`

Identita: `SYMBOL-72329d4936231c5b`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0054_libre_connection.py`, rozsah 61–63.

**Účel:** Zruší evidenci Libre připojení.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Nejprve drop unique user_id indexu, potom drop `libre_connections`.

**Vedlejší účinky:** Ztráta uložených řádků této tabulky bez archivace; nejsou zde další DELETE jiných tabulek.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL chyba se propouští; atomické dokončení a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0054 ve směru downgrade; down_revision=0053. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Tělo neprovádí logout, vzdálené odvolání přihlášení nebo zastavení úlohy; runtime služby mají vlastní smlouvy.

**Příklad M5256-06 — NOT_EXECUTED:** Nejprve zanikne unique index a poté celá tabulka připojení; vzdálená služba se tímto tělem nevolá.

<a id="symbol-c870740f24af1059"></a>

### 0055: `upgrade`

Identita: `SYMBOL-c870740f24af1059`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0055_model_a_shadow.py`, rozsah 23–61.

**Účel:** Založí tabulku pro shadow predikce a jejich pozdější skutečné hodnoty.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Vytvoří `model_a_shadow_predictions` se 16 sloupci, user_id FK CASCADE a unique(user_id,decision_at). Potom vytvoří neunikátní PostgreSQL partial index (user_id,target_at) s podmínkou actual_filled_at IS NULL. Žádný INSERT ani modelový výpočet.

**Vedlejší účinky:** Schema pro evidenci predikcí. Reason má default prázdný řetězec a created_at now(); ostatní nullable hodnoty nejsou automaticky doplněny. Unique neobsahuje model_id ani contract_version.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL chyba se propouští; atomické dokončení a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0055 ve směru upgrade; down_revision=0054. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Komentářový záměr omezeného shadow provozu není SQL CHECK omezující konkrétního vlastníka. Není CHECK časového horizontu, pořadí intervalů, status slovníku nebo shody actual_cgm/actual_filled_at. Unique samo neprovádí ON CONFLICT DO NOTHING; to je volba budoucího INSERTu.

**Příklad M5256-07 — NOT_EXECUTED:** Unique(user_id,decision_at) neumožňuje druhý stejnočasový řádek téhož uživatele jen díky jinému model_id. Partial index se řídí actual_filled_at IS NULL nezávisle na actual_cgm.

<a id="symbol-ba4cd448c1e218a8"></a>

### 0055: `downgrade`

Identita: `SYMBOL-ba4cd448c1e218a8`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0055_model_a_shadow.py`, rozsah 64–66.

**Účel:** Odstraní tabulku shadow predikcí a partial index.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Drop ix_model_a_shadow_fill, potom drop `model_a_shadow_predictions`. Unique constraint zaniká s tabulkou.

**Vedlejší účinky:** Odstraní celou evidenci včetně později doplněných skutečných hodnot, bez přesunu nebo archivace.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL chyba se propouští; atomické dokončení a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0055 ve směru downgrade; down_revision=0054. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Nevypíná modelový runtime přepínač a nespouští či nezastavuje výpočet. Nejde o klinické vyhodnocení uložených predikcí.

**Příklad M5256-08 — NOT_EXECUTED:** Zanikne partial index i celá tabulka včetně predikcí a později doplněných skutečností; žádný modelový výpočet neproběhne.

<a id="symbol-3ca8fbe0f9dfbbef"></a>

### 0056: `upgrade`

Identita: `SYMBOL-3ca8fbe0f9dfbbef`. Signatura: `upgrade() -> None`. Zdroj: `backend/migrations/versions/0056_dose_meal_carbs_snapshot.py`, rozsah 23–33.

**Účel:** Přidá místa pro bodový snapshot sacharidů na inzulínové dávce.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Přidá insulin_doses.`meal_carbs_snapshot` jako nullable `Float` a `meal_carbs_snapshot_at` jako nullable `DateTime(timezone=True)`, obojí bez defaultu, backfillu a indexu.

**Vedlejší účinky:** Pouze přidané sloupce; žádný skutečný obsah jídla se zde nečte ani nekopíruje. Není CHECK párové přítomnosti hodnoty a času.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL chyba se propouští; atomické dokončení a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0056 ve směru upgrade; down_revision=0055. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Hlavička o naplňování všech linkovacích cest patří runtime set_dose_meal_link, nikoli této migraci. Tato funkce nevytváří validovaný point-in-time modelový vstup ani neobnovuje historii.

**Příklad M5256-09 — NOT_EXECUTED:** Oba nové snapshot sloupce jsou nullable bez defaultu a backfillu; není CHECK vynucující současnou přítomnost hodnoty a času.

<a id="symbol-10b33c6197b87b11"></a>

### 0056: `downgrade`

Identita: `SYMBOL-10b33c6197b87b11`. Signatura: `downgrade() -> None`. Zdroj: `backend/migrations/versions/0056_dose_meal_carbs_snapshot.py`, rozsah 36–38.

**Účel:** Odstraní hodnotu a čas snapshotu z dávky.

**Vstupy:** Bez explicitních parametrů; Alembic op používá nepřímý DB kontext a požadované předchozí schéma.

**Výstup:** Po normálním dokončení `None`; funkce nevrací počet řádků, API odpověď nebo modelovou predikci.

**Pořadí a větve:** Nejprve drop `meal_carbs_snapshot_at`, potom drop `meal_carbs_snapshot`.

**Vedlejší účinky:** Ztráta případných snapshotů bez archivace; dávkové nebo meal_events řádky tělo cíleně nemaže.

**Chyby:** Bez vlastního try/catch, retry, if_exists nebo kompenzačního archivu. DB/DDL chyba se propouští; atomické dokončení a rollback závisí na Alembic/DB prostředí, které se zde nespouštělo.

**Čas a návrat:** Synchronní jednorázová funkce bez async/await. Příkazy mají pořadí těla; směr downgrade není automatický transakční rollback ani záruka obnovy odstraněných dat.

**Volající a revize:** Alembic při přechodu revize 0056 ve směru downgrade; down_revision=0055. Zdrojové datum neprokazuje skutečný serverový běh.

**Meze komentářů a jiných vrstev:** Neprovádí zpětné propojení s jídlem nebo rekonstrukci historicky známých sacharidů.

**Příklad M5256-10 — NOT_EXECUTED:** Nejprve zanikne čas snapshotu a pak hodnota. Tělo neobnoví historické sacharidy a přímo nemaže řádky dávek nebo jídel.

## Rozsah a vratnost

Každý add/drop či datový UPDATE se týká tabulky zvolené migračním DB kontextem; nejde o mobilní lokální schema nebo pokyn všem databázím systému. Funkce nemají vlastní if-exists brány, retry nebo archiv. Skutečný transakční rollback běžícího DB kontextu je jiné téma než těla `downgrade`.

Všech deset příkladů je `NOT_EXECUTED`. Žádný SQL příkaz, DB, šifrování, tokenový digest, aplikace, import, test, parser/AST, zařízení nebo Git se nespouštěly. Aktuální runtime [modely](modely.md) byly pouze svázány přijatými zdrojovými otisky bez opakování jejich body QA.
