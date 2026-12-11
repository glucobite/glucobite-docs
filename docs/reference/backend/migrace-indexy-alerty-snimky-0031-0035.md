# Reference migrací 0031–0035

[Technická kapitola](../../technika/migrace-indexu-alertu-a-snimku-0031-0035.md) · [Reference backendu](../README.md)

Stav: source-only reference. Žádný Alembic, SQL, DB, import backendu, task, HTTP, test aplikace, build, deploy ani klinická validace nebyly provedeny.

## Primární zdroje

| Revize | Soubor | SHA-256 | Řádky |
|---|---|---|---:|
| 0031 | `backend/migrations/versions/0031_insulin_dose_meal_event_idx.py` | `8d3c763291bb59ee72b8731eda1c4d0576468ddb99b5f26f502a3bcaad54b6b2` | 31 |
| 0032 | `backend/migrations/versions/0032_meal_events_post_meal_check.py` | `8f0b9fe6468d7c8ef7236855f7fc3c5dca5d1b88a84ff7c463c82af1e04eaeba` | 59 |
| 0033 | `backend/migrations/versions/0033_user_profile_post_meal_threshold.py` | `19fe104c50f9a29b966da15e0c3278c2f864faa3e15661d589426dfdadc4489f` | 35 |
| 0034 | `backend/migrations/versions/0034_notification_log.py` | `8781646afc4218348d834fd9fcea3214724b6268cf9c9a4a3492a2fc6a80ddb4` | 47 |
| 0035 | `backend/migrations/versions/0035_report_snapshots.py` | `24c7ec51f83a8c92b43ed2919a2bbae47f15bb9fddc0ab16f4162890370d5e1b` | 45 |

## Společné modulové deklarace

Každý soubor má šest rolí: `revision`, `down_revision`, `branch_labels`, `depends_on`, `upgrade()` a `downgrade()`. Celkem jde o 30 deklarací. `branch_labels` i `depends_on` jsou ve všech pěti souborech null.

| Revize | down_revision | Upgrade | Downgrade |
|---|---|---|---|
| 0031 | 0030 | index | drop index |
| 0032 | 0031 | tři pole + index | drop index + tři pole |
| 0033 | 0032 | jedno pole | drop pole |
| 0034 | 0033 | tabulka + index | drop index + tabulka |
| 0035 | 0034 | tabulka + index | drop index + tabulka |

## Migrace 0031

### `upgrade() -> None`

Vstupy nemá. Vydá přes `op.execute` jediný SQL příkaz CREATE INDEX. Index je neunikátní, složený `(user_id, meal_event_id)` a obsahuje jen řádky `meal_event_id IS NOT NULL`. `IF NOT EXISTS` je jediný upgrade guard v celém bloku.

Vedlejší účinek při skutečném provedení: změna schématu/indexů tabulky `insulin_doses`. Tato reference ji neprovedla.

### `downgrade() -> None`

Vydá `DROP INDEX IF EXISTS ix_insulin_doses_user_meal_event`. Pole, FK a samostatný index z 0030 ponechává.

### Poslední modelový a reader stav

`InsulinDose.meal_event_id` je nullable FK s `ON DELETE SET NULL`. Dnešní model nedeklaruje složený partial index 0031. Reader `_compute_matched_iob_with_detail` má existence probe s tenantem, non-null vazbou a časem a následný plný výběr s dalšími filtry. Zdrojem dnešního významu zůstává `CALC-IOB-SERVER-SELECTION`; migrační reference pouze dokládá indexový původ.

## Migrace 0032 a 0033

### 0032 `upgrade() -> None`

| Pořadí | Operace | Přesný cíl |
|---:|---|---|
| 1 | `op.add_column` | `meal_events.post_meal_notified Boolean NOT NULL DEFAULT false` |
| 2 | `op.add_column` | `meal_events.post_meal_alert_level String(16) NULL` |
| 3 | `op.add_column` | `meal_events.post_meal_cgm_at_check Float NULL` |
| 4 | `op.create_index` | `ix_meal_events_post_meal_pending(user_id, post_meal_notified)` |

Index nemá `WHERE`, není unique a nemá vlastní `if_not_exists`. Název „pending“ a komentář „Partial-ish“ nejsou další SQL podmínkou.

### 0032 `downgrade() -> None`

Nejprve drop index, potom pole v pořadí CGM, level, notified. Stavová data se odstraní.

### 0033 `upgrade() -> None`

Přidá `user_profiles.post_meal_threshold Float NULL DEFAULT 10.0`. Nemá CHECK constraint, backfill volání ani přepis existujících hodnot mimo chování server defaultu při DDL.

### 0033 `downgrade() -> None`

Odstraní `post_meal_threshold` a jeho data.

### Poslední modelový a writer stav

Pole 0032 jsou v aktuálním `MealEvent`; migrační index není v jeho `__table_args__`. Pole 0033 je v aktuálním `UserProfile`. `ProfileUpdateRequest` omezuje zapisovanou hodnotu na 5.0–15.0 a od 0104 je pole sledováno historií profilu. Současný task používá vlastní fallback a klasifikaci. Nic z toho nepřidává databázový CHECK do 0033.

## Migrace 0034

### Původní tabulka `notification_log`

| Pole | Typ | Null/default/klíč |
|---|---|---|
| `id` | Integer | PK, autoincrement |
| `user_id` | Integer | NOT NULL, FK `users.id`, CASCADE |
| `type` | String(40) | NOT NULL |
| `fired_at` | DateTime(tz) | NOT NULL |
| `cgm_value` | Float | NULL |
| `trend` | Float | NULL |
| `predicted_value` | Float | NULL |
| `threshold` | Float | NULL |
| `extra` | PostgreSQL JSONB | NULL |
| `outcome` | String(20) | NULL |
| `evaluated_at` | DateTime(tz) | NULL |
| `created_at` | DateTime(tz) | NOT NULL, server `now()` |

Po vytvoření tabulky vzniká neunikátní `ix_notification_log_user_fired(user_id, fired_at)`.

### `downgrade() -> None`

Drop index, potom drop tabulky. Není zde archivace ani data-preserving fallback.

### Pozdější 0063 a dnešní model

0063 přidala šest nullable polí (`title`, `body`, `channel_id`, `client_notification_id`, `is_actionable`, `idempotency_key`), partial UNIQUE `ux_notification_log_user_idem` a `ix_notification_log_created_at`. Dnešní model tyto deklarace obsahuje. Dnešní writer šifruje texty na aplikační vrstvě a řeší idempotenci; 0034 sama tyto vlastnosti nemá.

## Migrace 0035

### Tabulka `report_snapshots`

| Pole | Typ | Null/default/klíč |
|---|---|---|
| `id` | Integer | PK, autoincrement |
| `user_id` | Integer | NOT NULL, FK `users.id`, CASCADE |
| `generated_at` | Date | NOT NULL |
| `period_days` | Integer | NOT NULL |
| `metrics` | PostgreSQL JSONB | NOT NULL |
| `created_at` | DateTime(tz) | NOT NULL, server `now()` |

Constraint `uq_report_snapshots_user_date_period` je UNIQUE nad `user_id`, `generated_at`, `period_days`. Neunikátní index `ix_report_snapshots_user_generated` pokrývá `user_id`, `generated_at`.

### `downgrade() -> None`

Drop index, potom drop tabulky. Všechna snapshot data se odstraní.

### Dnešní writer a reader

`snapshot_metrics_payload` vybírá dostupné metriky; `_save_report_snapshot` vyžaduje alespoň dvě CGM čtení, šifruje payload aplikačním helperem a používá PostgreSQL UPSERT. Reader statistiky dešifruje JSON a vrací číselné body. Tyto dnešní podmínky nejsou součástí DDL 0035.

## Souhrn constraints a indexů

| Druh | Počet | Objekty |
|---|---:|---|
| PK | 2 | `notification_log.id`, `report_snapshots.id` |
| FK | 2 | oba `user_id → users.id ON DELETE CASCADE` |
| UNIQUE | 1 | `uq_report_snapshots_user_date_period` |
| CHECK | 0 | žádný |
| Index | 4 | partial dávky; pending jídla; user/fired; user/generated |

Celkem devět constraints/indexů. FK, PK a UNIQUE uvnitř `create_table` se nepočítají jako samostatné top-level Alembic volání, ale jsou samostatnými schématovými významy.

## Top-level operace

| Revize | Upgrade | Downgrade |
|---|---:|---:|
| 0031 | 1 | 1 |
| 0032 | 4 | 4 |
| 0033 | 1 | 1 |
| 0034 | 2 | 2 |
| 0035 | 2 | 2 |
| Celkem | 10 | 10 |

Raw SQL volání jsou právě dvě a obě patří 0031. Datový INSERT/UPDATE/DELETE ani backfill v bloku není.

## Registry a deduplikace

Tato reference nepřidává novou FEATURE, GUIDE, CALC, SOURCE, FIND, UI ani MEDIA identitu. Váže se na existující `CALC-IOB-SERVER-SELECTION`, `CALC-POSTMEAL-SERVER-CHECK`, `CALC-PROACTIVE-SCHEDULE-WINDOWS`, `CALC-NOTIFICATION-OUTCOME`, `CALC-REPORT-SNAPSHOT-PAYLOAD` a `FEATURE-NOTIFICATION-SERVER-ARCHIVE`. Registry fragmenty přidávají pouze keyed pole migračního původu.

## Důkazní hranice

Přesná zdrojová SHA potvrzuje text souboru, ne provedení. Git datum potvrzuje commit v historii, ne datum aplikace. ORM deklarace potvrzuje současný kód, ne živé schéma. Komentář o výkonu není EXPLAIN. Serverový řádek notifikace není doručení. Snapshot není původní report ani klinický důkaz. Všechny runtime, DB, SQL a klinické stavy jsou `NOT_EXECUTED`.
