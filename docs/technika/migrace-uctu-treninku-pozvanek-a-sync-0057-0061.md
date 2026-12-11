# Změny účtů, tréninkové evidence, pozvánek a delta indexů 0057–0061

[Technická příručka](README.md) · [Deset migračních funkcí](../reference/backend/migrace-ucty-trenink-pozvanky-sync-0057-0061.md)

Rozsah z 5. 11. 2026 zahrnuje pět doslova bezpečně přečtených migračních zdrojů, deset funkcí a 289 fyzických řádků. Jde o popis deklarovaných příkazů. Žádná aplikace, migrace, databáze, SQL, import nebo test se nevykonal. Komentářová a hlavičková próza je konzervativně vynechaná; její případné osobní údaje nebo tvrzení se nepřepisují do dokumentace.

## Návaznost a účel

| Revize | Navazuje na | Změna deklarovaná zdrojem |
|---|---|---|
|0057|0056|Dva sloupce users a dva backfilly.|
|0058|0057|Volitelný příznak rychlé změny v model_a_shadow_predictions.|
|0059|0058|Evidence potlačení tréninku a datasetových artefaktů.|
|0060|0059|Tabulka pozvánek do studie a unique index hashe.|
|0061|0060|Dva sloupce rescue_events, backfill času a čtyři řazené indexy.|

Návaznost revizí sama neprokazuje provedené nasazení. Každý `upgrade` a `downgrade` má vlastní [referenční kartu](../reference/backend/migrace-ucty-trenink-pozvanky-sync-0057-0061.md) s přesným postupem, vstupy, výstupy a neprovedeným příkladem. Nejsou zde nové produktové algoritmy.

<a id="schema-a-vychozi-hodnoty"></a>

## Schéma a výchozí hodnoty

Celkem jde o 23 sloupců ve třech nových tabulkách a 5 přidaných sloupců ve stávajících tabulkách. Následující tabulky odlišují explicitně předaný argument `nullable` od primárního klíče. U tří sloupců `id` je ve zdroji výslovně `primary_key=True, autoincrement=True`, ale argument `nullable` není napsán. Označení „nezadáno (PK)“ popisuje tento zdrojový zápis a nepředstírá novou kontrolu výsledného DB schématu. „Bez defaultu v těle“ znamená, že migrace parametr `server_default` nepředává; není to vložený SQL příkaz nastavující hodnotu NULL.

### `users`

| Sloupec | Typ ve zdroji | Nullable argument | Server default ve zdroji | Poznámka |
|---|---|---|---|---|
| `email_verified` | `Boolean` | False | `sa.false()` | add0057 |
| `created_via` | `String(20)` | True | bez defaultu v těle | add0057 |

### `model_a_shadow_predictions`

| Sloupec | Typ ve zdroji | Nullable argument | Server default ve zdroji | Poznámka |
|---|---|---|---|---|
| `is_rapid_change` | `Boolean` | True | bez defaultu v těle | add0058 |

### `training_suppressions`

| Sloupec | Typ ve zdroji | Nullable argument | Server default ve zdroji | Poznámka |
|---|---|---|---|---|
| `id` | `Integer` | nezadáno (PK) | bez defaultu v těle | PK autoincrement |
| `subject_id` | `String(64)` | False | bez defaultu v těle | — |
| `reason` | `String(50)` | False | `consent_revoked` | — |
| `superseded` | `Boolean` | False | `false` | — |
| `superseded_at` | `DateTime(timezone=True)` | True | bez defaultu v těle | — |
| `created_at` | `DateTime(timezone=True)` | False | `now()` | — |
| `updated_at` | `DateTime(timezone=True)` | False | `now()` | — |

### `dataset_artifacts`

| Sloupec | Typ ve zdroji | Nullable argument | Server default ve zdroji | Poznámka |
|---|---|---|---|---|
| `id` | `Integer` | nezadáno (PK) | bez defaultu v těle | PK autoincrement |
| `artifact_id` | `String(64)` | False | bez defaultu v těle | — |
| `path` | `String(1024)` | False | bez defaultu v těle | — |
| `subject_ids` | `PostgreSQL JSONB(astext_type=Text)` | False | bez defaultu v těle | — |
| `row_count` | `Integer` | False | `0` | — |
| `created_at` | `DateTime(timezone=True)` | False | `now()` | — |
| `deleted_at` | `DateTime(timezone=True)` | True | bez defaultu v těle | — |

### `study_invites`

| Sloupec | Typ ve zdroji | Nullable argument | Server default ve zdroji | Poznámka |
|---|---|---|---|---|
| `id` | `Integer` | nezadáno (PK) | bez defaultu v těle | PK autoincrement |
| `code_hash` | `String(64)` | False | bez defaultu v těle | — |
| `note` | `String(120)` | True | bez defaultu v těle | — |
| `created_by` | `Integer` | True | bez defaultu v těle | — |
| `used_by_user_id` | `Integer` | True | bez defaultu v těle | — |
| `used_at` | `DateTime(timezone=True)` | True | bez defaultu v těle | — |
| `expires_at` | `DateTime(timezone=True)` | True | bez defaultu v těle | — |
| `created_at` | `DateTime(timezone=True)` | False | `now()` | — |
| `updated_at` | `DateTime(timezone=True)` | False | `now()` | — |

### `rescue_events`

| Sloupec | Typ ve zdroji | Nullable argument | Server default ve zdroji | Poznámka |
|---|---|---|---|---|
| `updated_at` | `DateTime(timezone=True)` | False | `now()` | add0061 |
| `is_deleted` | `Boolean` | False | `false` | add0061 |

`email_verified` má deklarovaný false default a samostatný neomezený UPDATE stávajících users na true. Nejde o zpětné prokázání kliknutí každého uživatele na ověřovací odkaz. Druhý UPDATE doplní `created_via='seed'` jen pro NULL; tento label není samostatným důkazem skutečného původu všech účtů. Oba sloupce downgrade odstraní i s hodnotami.

`is_rapid_change` v 0058 je nullable a nemá deklarovaný default nebo backfill. NULL se v této migraci nepřekládá na false. Samotný sloupec nic nevypočítává a nevydává doporučení k léčbě.

Tabulka `training_suppressions` má unique index přes celý `subject_id`, nikoli jen pro `superseded=False`. Sloupec `reason` má deklarovaný label `consent_revoked`; to není doklad skutečně obdrženého odvolání souhlasu. `superseded_at` je volitelný čas. `updated_at` má jen vložený server default `now()`; v tomto těle není automatické aktualizování při pozdějším UPDATE.

`dataset_artifacts.path` je text a migrace nečte ani nemaže soubor. `subject_ids` je non-null `JSONB`, ale zde není deklarováno ověření vnitřního tvaru, vlastníka nebo existence subjektů. `artifact_id` nemá v tomto těle unique index. `row_count` má default 0, nikoli zde deklarovaný CHECK nezápornosti. `deleted_at` je volitelné pole evidence; jeho přítomnost sama nepotvrzuje skutečné odstranění artefaktu.

`study_invites.code_hash` je `String(64)` a má unique index. Tento krok hash nevypočítává, neověřuje jeho algoritmus ani negeneruje pozvánku. `created_by` a `used_by_user_id` jsou volitelné `Integer` sloupce bez zde deklarovaného ForeignKey. Volitelné `used_at` a `expires_at` samy nevynucují jednorázovost, dobu platnosti, oprávnění ani účast ve studii. Kontroly aplikace jsou odlišný rozsah.

U `rescue_events` v 0061 se nejprve deklarují non-null `updated_at` s `now()` a `is_deleted` s false. Backfill potom nastaví `updated_at=created_at` pouze tam, kde `created_at IS NOT NULL`. Řádky s NULL touto konkrétní aktualizací neprocházejí; skutečné výsledné hodnoty a DB stav se zde nečetly.

## Indexy

| Revize | Název | Tabulka | Pořadí klíčů | Výslovné unique=True | Partial podmínka |
|---|---|---|---|---|---|
|0059| `ix_training_suppressions_subject` | `training_suppressions` | `subject_id` | ano | žádná v těle |
|0059| `ix_dataset_artifacts_live` | `dataset_artifacts` | `id` | nezadáno | `deleted_at IS NULL` |
|0060| `ix_study_invites_code_hash` | `study_invites` | `code_hash` | ano | žádná v těle |
|0061| `ix_rescue_events_user_updated` | `rescue_events` | `user_id`, `updated_at`, `id` | nezadáno | žádná v těle |
|0061| `ix_bp_readings_user_updated` | `blood_pressure_readings` | `user_id`, `updated_at`, `id` | nezadáno | žádná v těle |
|0061| `ix_hba1c_user_updated` | `hba1c_readings` | `user_id`, `updated_at`, `id` | nezadáno | žádná v těle |
|0061| `ix_weight_user_updated` | `weight_readings` | `user_id`, `updated_at`, `id` | nezadáno | žádná v těle |

Partial index artefaktů zahrnuje klíč `id` jen při `deleted_at IS NULL`. Unique index subjektu naopak partial podmínku nemá. Čtyři indexy 0061 zachovávají pořadí `user_id, updated_at, id` a nevynucují samy účetní filtr, správnou synchronizaci, převod času ani určitou dobu dotazu. Výkon se neměřil. Žádné sloupce ani indexy samy neposuzují klinickou správnost zaznamenané hodnoty.

## Datové kroky a návrat zpět

Jsou zde přesně tři příkazy UPDATE: 0057 nastaví všem users `email_verified=true`, potom NULL `created_via` doplní label seed; 0061 přepíše čas záchranné události podle `created_at` pouze při `created_at IS NOT NULL`. Žádný z těchto kroků není příkaz DELETE. Podmínka NULL u jednoho kroku není zárukou idempotence celého upgrade: vytváření existujících sloupců, tabulek či indexů nemá vlastní `IF EXISTS` nebo `IF NOT EXISTS` guard.

Downgrade 0059 zruší index artefaktů, tabulku artefaktů, index potlačení a tabulku potlačení. Downgrade 0060 odstraní index a tabulku pozvánek. Tyto kroky mažou uložené řádky spolu s tabulkami, ale neprovádějí souborový úklid nebo obnovení externích dat. Downgrade 0061 zruší čtyři indexy v opačném pořadí a potom dva sloupce rescue_events; samotné tabulky krevního tlaku, HbA1c a hmotnosti nemaže. Odstraněné hodnoty pomocných sloupců se nearchivují.

## Chyby, transakce a hranice důkazů

Všechny funkce jsou bez parametrů a deklarují návrat `None`. Nemají vlastní zachytávání chyb, opakování, explicitní otevření transakce nebo kompenzační postup. Vyžadují implicitní Alembic kontext a očekávané předchozí schéma. Selhání DDL/DML nebo chybějící objekt může propagovat. Transakční chování skutečného prostředí, atomicita a obnovitelnost celé dávky nebyly touto recenzí prověřeny; nevydává se zde doporučení migrace spouštět.

V této dávce nevzniká nový léčebný výpočet ani nový CALC za ukládací sloupec. Žádný schématový default není potvrzením správnosti dat v databázi. Uvedené konkrétní příklady v [referenci](../reference/backend/migrace-ucty-trenink-pozvanky-sync-0057-0061.md) jsou **NOT_EXECUTED**; nedokládají vytvoření účtu, pozvánku, trénink, odvolání souhlasu, přenos ani nasazení. Staré AST údaje a inventární operace zůstávají datovanou historií a nepřegenerovaly se.
