# Migrace 0067–0071: diagnostika, změnové kurzory a záchranné sacharidy

Těchto pět migrací rozšiřuje diagnostické záznamy, ukládací označení kvality glukózy, značky změn pro synchronizaci a gramáž starších záchranných záznamů. Kapitola popisuje všech dvanáct vlastních Python funkcí včetně dvou helperů pro jména. Jde o zdrojový stav přečtený 5. 11. 2026; SQL, databáze ani migrace se nespouštěly. Všechny příklady jsou **NOT_EXECUTED**.

[Technická souvislost a celé schéma](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md) · [Reference](../README.md)

Předpokladem je migrační řetězec od revize `0066`. Identita revize a směr `upgrade`/`downgrade` určují pořadí zdrojových kroků; neprokazují aktuální revizi konkrétního serveru. `downgrade` je samostatně napsaná změna schématu, která může ztratit data, a není automatickým archivem ani návratem ke všem původním hodnotám.

<a id="symbol-279c6c78a8012a40"></a>

## Přidání údajů o zařízení v chybovém záznamu

**Umístění:** `backend/migrations/versions/0067_app_error_device_context.py`, řádky 49–59. **Identita:** `SYMBOL-279c6c78a8012a40`.

**Signatura:** `upgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Přidá do app_error_log device_manufacturer jako nullable `String(40)` a os_sdk jako nullable `SmallInteger`; žádný default nebo doplnění dosavadních řádků.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def upgrade() -> None:
[WHOLE COMMENT LINE OMITTED]
    op.add_column(
        "app_error_log",
        sa.Column("device_manufacturer", sa.String(length=40), nullable=True),
    )
[WHOLE COMMENT LINE OMITTED]
    op.add_column(
        "app_error_log",
        sa.Column("os_sdk", sa.SmallInteger(), nullable=True),
    )
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Začne-li schéma bez obou sloupců, úspěšný deklarovaný průchod přidá oba nullable sloupce bez dosazení výrobce nebo SDK; skutečné zařízení se nezjišťuje.

<a id="symbol-9fc741c2530d0c9b"></a>

## Odebrání údajů o zařízení

**Umístění:** `backend/migrations/versions/0067_app_error_device_context.py`, řádky 62–65. **Identita:** `SYMBOL-9fc741c2530d0c9b`.

**Signatura:** `downgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Ruší os_sdk a poté device_manufacturer. Hodnoty v těchto sloupcích se nearchivují a pozdější upgrade je neobnoví.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def downgrade() -> None:
[WHOLE COMMENT LINE OMITTED]
    op.drop_column("app_error_log", "os_sdk")
    op.drop_column("app_error_log", "device_manufacturer")
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Ze schématu s oběma sloupci se nejprve odstraní SDK a poté výrobce; vlastní řádky app_error_log se tímto tělem nemažou.

<a id="symbol-45d92e4f2bb6e286"></a>

## Povolení systémových chybových řádků

**Umístění:** `backend/migrations/versions/0068_app_error_log_server_rows.py`, řádky 74–93. **Identita:** `SYMBOL-45d92e4f2bb6e286`.

**Signatura:** `upgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Změní app_error_log.user_id na nullable `Integer`. Unique index uq_app_error_log_system_idem zahrnuje idempotency_key pouze WHERE user_id IS NULL; ix_app_error_log_source_occurred má source,occurred_at a unique=False.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def upgrade() -> None:
    op.alter_column(
        "app_error_log",
        "user_id",
        existing_type=sa.Integer(),
        nullable=True,
    )
    op.create_index(
        "uq_app_error_log_system_idem",
        "app_error_log",
        ["idempotency_key"],
        unique=True,
        postgresql_where=sa.text("user_id IS NULL"),
    )
    op.create_index(
        "ix_app_error_log_source_occurred",
        "app_error_log",
        ["source", "occurred_at"],
        unique=False,
    )
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Dva stejné textové klíče řádků s user_id IS NULL spadají do deklarované unique podmínky; řádky s user_id odlišným od SQL NULL do tohoto partial indexu nespadají. Nejde o ověření důvěryhodnosti source.

<a id="symbol-a61a1076f80f8b17"></a>

## Návrat k povinnému vlastníku chyby

**Umístění:** `backend/migrations/versions/0068_app_error_log_server_rows.py`, řádky 96–106. **Identita:** `SYMBOL-a61a1076f80f8b17`.

**Signatura:** `downgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Zruší nejprve ix_app_error_log_source_occurred a uq_app_error_log_system_idem, pak DELETE všech řádků WHERE user_id IS NULL bez filtru source a nakonec user_id nastaví NOT NULL.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def downgrade() -> None:
    op.drop_index("ix_app_error_log_source_occurred", table_name="app_error_log")
    op.drop_index("uq_app_error_log_system_idem", table_name="app_error_log")
[WHOLE COMMENT LINE OMITTED]
    op.execute(sa.text("DELETE FROM app_error_log WHERE user_id IS NULL"))
    op.alter_column(
        "app_error_log",
        "user_id",
        existing_type=sa.Integer(),
        nullable=False,
    )
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický řádek s user_id=NULL je určen ke smazání bez ohledu na source; řádek s user_id odlišným od SQL NULL neodpovídá DELETE. Vlastní archivace ani náhradní účet se nevytváří.

<a id="symbol-c62b445b6b204a3d"></a>

## Uložitelné označení kvality glukózy

**Umístění:** `backend/migrations/versions/0069_glucose_quality_flag.py`, řádky 45–49. **Identita:** `SYMBOL-c62b445b6b204a3d`.

**Signatura:** `upgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Přidá glucose_readings.quality_flag jako nullable `String(32)`, bez defaultu, backfillu, CHECK nebo enum hodnot.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def upgrade() -> None:
    op.add_column(
        "glucose_readings",
        sa.Column("quality_flag", sa.String(length=32), nullable=True),
    )
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Starší řádek nedostává tímto tělem automatickou kvalitu; NULL zůstává přípustné. Textový sloupec sám nerozhoduje o klinické validitě glukózy.

<a id="symbol-b7faa4110632ac63"></a>

## Odstranění označení kvality

**Umístění:** `backend/migrations/versions/0069_glucose_quality_flag.py`, řádky 52–53. **Identita:** `SYMBOL-b7faa4110632ac63`.

**Signatura:** `downgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Ruší pouze glucose_readings.quality_flag; glukózové řádky ani další sloupce tímto tělem nepřepočítává.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def downgrade() -> None:
    op.drop_column("glucose_readings", "quality_flag")
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Po úspěšném drop_column není quality_flag k dispozici; jeho staré hodnoty nelze získat zpět pouhým opakovaným upgrade.

<a id="symbol-623a22863f668491"></a>

## Sestavení jména triggeru

**Umístění:** `backend/migrations/versions/0070_change_seq_cursor.py`, řádky 114–115. **Identita:** `SYMBOL-623a22863f668491`.

**Signatura:** `_trigger(table: str) -> str`.

**Vstupy:** table: `str`; interní název z TABLES.

**Výstup:** `str` sestaveného jména, bez DB účinku.

**Postup a význam:** Pro předaný `str` vrátí přesně f"trg_{table}_change_stamp". Vstup nevaliduje a SQL identifikátor necituje; zde jej volá pouze vlastní TABLES smyčka.

**Chyby:** Vlastní catch, validace ani retry nejsou deklarovány. Selhání formátování nebo předané nevhodné hodnoty není upraveno vlastním chybovým převodem.

**Účinky:** Pouze vrácený řetězec.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** upgrade/downgrade migračního souboru0070, volání v TABLES smyčce. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def _trigger(table: str) -> str:
    return f"trg_{table}_change_stamp"
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Symbolický název tabulky T se vloží do šablony trg_T_change_stamp. Helper sám nevytvoří trigger ani neprovede SQL.

<a id="symbol-cbbb38a31e5a3c01"></a>

## Sestavení jména indexu

**Umístění:** `backend/migrations/versions/0070_change_seq_cursor.py`, řádky 118–119. **Identita:** `SYMBOL-cbbb38a31e5a3c01`.

**Signatura:** `_index(table: str) -> str`.

**Vstupy:** table: `str`; interní název z TABLES.

**Výstup:** `str` sestaveného jména, bez DB účinku.

**Postup a význam:** Pro předaný `str` vrátí přesně f"ix_{table}_user_change_seq". Vstup nevaliduje a SQL identifikátor necituje; nejde o bezpečný obecný API převod libovolného vstupu.

**Chyby:** Vlastní catch, validace ani retry nejsou deklarovány. Selhání formátování nebo předané nevhodné hodnoty není upraveno vlastním chybovým převodem.

**Účinky:** Pouze vrácený řetězec.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** upgrade/downgrade migračního souboru0070, volání v TABLES smyčce. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def _index(table: str) -> str:
    return f"ix_{table}_user_change_seq"
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Symbolický název T vytvoří řetězec ix_T_user_change_seq; helper sám nesahá do databáze.

<a id="symbol-9bf8d2e761c72fc8"></a>

## Změnové značky šesti synchronizovaných tabulek

**Umístění:** `backend/migrations/versions/0070_change_seq_cursor.py`, řádky 122–176. **Identita:** `SYMBOL-9bf8d2e761c72fc8`.

**Signatura:** `upgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Vytvoří sdílenou sekvenci, přidá change_txid a change_seq do šesti tabulek a doplní je pomocí txid=0 a row_number ORDER BY updated_at,id pro řádky s NULL change_seq. Nastaví defaulty a NOT NULL, sdílenou triggerovou funkci, šest BEFORE INSERT OR UPDATE triggerů a šest neunique indexů.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def upgrade() -> None:
    op.execute(f"CREATE SEQUENCE IF NOT EXISTS {SEQUENCE_NAME}")

    for table in TABLES:
[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
        op.add_column(table, sa.Column("change_txid", sa.BigInteger(), nullable=True))
        op.add_column(table, sa.Column("change_seq", sa.BigInteger(), nullable=True))

[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
        op.execute(
            f"""
            UPDATE {table} AS t
               SET change_txid = 0,
                   change_seq = s.rn
              FROM (
                    SELECT id, row_number() OVER (ORDER BY updated_at, id) AS rn
                      FROM {table}
                   ) AS s
             WHERE t.id = s.id
               AND t.change_seq IS NULL
            """
        )

[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
        op.execute(
            f"ALTER TABLE {table} ALTER COLUMN change_txid "
            f"SET DEFAULT pg_current_xact_id()::text::bigint"
        )
        op.execute(
            f"ALTER TABLE {table} ALTER COLUMN change_seq "
            f"SET DEFAULT nextval('{SEQUENCE_NAME}')"
        )

[WHOLE COMMENT LINE OMITTED]
        op.execute(f"ALTER TABLE {table} ALTER COLUMN change_txid SET NOT NULL")
        op.execute(f"ALTER TABLE {table} ALTER COLUMN change_seq SET NOT NULL")

[WHOLE COMMENT LINE OMITTED]
    op.execute(CREATE_FUNCTION_SQL)
    for table in TABLES:
        op.execute(f"DROP TRIGGER IF EXISTS {_trigger(table)} ON {table}")
        op.execute(
            f"CREATE TRIGGER {_trigger(table)} "
            f"BEFORE INSERT OR UPDATE ON {table} "
            f"FOR EACH ROW EXECUTE FUNCTION {FUNCTION_NAME}()"
        )

[WHOLE COMMENT LINE OMITTED]
    for table in TABLES:
        op.create_index(
            _index(table), table, ["user_id", "change_txid", "change_seq"]
        )
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** U starší tabulky se pořadová čísla odvozují napříč tabulkou podle updated_at,id, nikoli zvlášť pro každý účet. Zdroj neobsahuje setval vůči maximu backfillu; nelze slíbit, že první nová sekvence překročí všechna stará čísla.

<a id="symbol-a617100f68bd9a1a"></a>

## Odebrání změnových značek šesti tabulek

**Umístění:** `backend/migrations/versions/0070_change_seq_cursor.py`, řádky 179–187. **Identita:** `SYMBOL-a617100f68bd9a1a`.

**Signatura:** `downgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Pro každou TABLES zruší index a trigger, pak sdílenou funkci, v tabulkách change_seq a change_txid a nakonec sdílenou sekvenci. Žádný ztracený kurzor ani jeho historii nearchivuje.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def downgrade() -> None:
    for table in TABLES:
        op.drop_index(_index(table), table_name=table)
        op.execute(f"DROP TRIGGER IF EXISTS {_trigger(table)} ON {table}")
    op.execute(f"DROP FUNCTION IF EXISTS {FUNCTION_NAME}()")
    for table in TABLES:
        op.drop_column(table, "change_seq")
        op.drop_column(table, "change_txid")
    op.execute(f"DROP SEQUENCE IF EXISTS {SEQUENCE_NAME}")
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Po odstranění triggerů lze podle pořadí zrušit sdílenou funkci; původní tabulky zůstávají, ale hodnoty dvou změnových sloupců se neobnovují.

<a id="symbol-b21b6cdbdefb6a47"></a>

## Gramáž záchranného záznamu a vlastní katalog položek

**Umístění:** `backend/migrations/versions/0071_rescue_carbs_grams.py`, řádky 94–235. **Identita:** `SYMBOL-b21b6cdbdefb6a47`.

**Signatura:** `upgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Přidá čtyři nullable rescue sloupce. Jen známé staré jednotky s amount odlišným od SQL NULL a dosud NULL carbs_grams přepočte SQL ROUND(amount*5.0,1), zdroj estimated a mapu kostky→sucrose/lzicky→mixed. Vytvoří katalog se 14 sloupci, FK users CASCADE, unique user/item key a indexem uživatele. Pro rescue pak přidá dvě změnové značky, backfill/defaulty/NOT NULL a trigger/index sdíleného protokolu.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def upgrade() -> None:
[WHOLE COMMENT LINE OMITTED]
    op.add_column(TABLE, sa.Column("carbs_grams", sa.Numeric(5, 1), nullable=True))
    op.add_column(TABLE, sa.Column("carbs_source", sa.String(length=12), nullable=True))
    op.add_column(TABLE, sa.Column("carb_type", sa.String(length=12), nullable=True))
    op.add_column(
        TABLE, sa.Column("rescue_item_key", sa.String(length=64), nullable=True)
    )

[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
    op.execute(
        f"""
        UPDATE {TABLE}
           SET carbs_grams = ROUND(amount * {LEGACY_GRAMS_PER_UNIT}, 1),
               carbs_source = 'estimated',
               carb_type = CASE unit_type
                               WHEN 'kostky' THEN 'sucrose'
                               WHEN 'lzicky' THEN 'mixed'
                           END
         WHERE carbs_grams IS NULL
           AND amount IS NOT NULL
           AND unit_type IN ('kostky', 'lzicky')
        """
    )

[WHOLE COMMENT LINE OMITTED]
    op.create_table(
        "user_rescue_items",
        sa.Column("id", sa.Integer(), primary_key=True, autoincrement=True),
        sa.Column(
            "user_id",
            sa.Integer(),
            sa.ForeignKey("users.id", ondelete="CASCADE"),
            nullable=False,
        ),
[WHOLE COMMENT LINE OMITTED]
        sa.Column("item_key", sa.String(length=64), nullable=False),
        sa.Column("name", sa.String(length=80), nullable=False, server_default=""),
        sa.Column(
            "unit_label", sa.String(length=20), nullable=False, server_default="ks"
        ),
[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
        sa.Column("grams_per_unit", sa.Float(), nullable=True),
        sa.Column(
            "carb_type", sa.String(length=12), nullable=False, server_default="other"
        ),
[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
        sa.Column(
            "grams_verified", sa.Boolean(), nullable=False, server_default=sa.text("false")
        ),
        sa.Column(
            "is_default", sa.Boolean(), nullable=False, server_default=sa.text("false")
        ),
        sa.Column("sort_order", sa.Integer(), nullable=False, server_default="0"),
        sa.Column("note", sa.String(length=200), nullable=True),
        sa.Column(
            "is_deleted", sa.Boolean(), nullable=False, server_default=sa.text("false")
        ),
        sa.Column(
            "created_at",
            sa.DateTime(timezone=True),
            server_default=sa.text("now()"),
            nullable=False,
        ),
        sa.Column(
            "updated_at",
            sa.DateTime(timezone=True),
            server_default=sa.text("now()"),
            nullable=False,
        ),
    )
    op.create_unique_constraint(
        "uq_user_rescue_items_user_key", "user_rescue_items", ["user_id", "item_key"]
    )
    op.create_index("ix_user_rescue_items_user_id", "user_rescue_items", ["user_id"])

[WHOLE COMMENT LINE OMITTED]
    op.execute(f"CREATE SEQUENCE IF NOT EXISTS {SEQUENCE_NAME}")

[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
    op.add_column(TABLE, sa.Column("change_txid", sa.BigInteger(), nullable=True))
    op.add_column(TABLE, sa.Column("change_seq", sa.BigInteger(), nullable=True))

[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
    op.execute(
        f"""
        UPDATE {TABLE} AS t
           SET change_txid = 0,
               change_seq = s.rn
          FROM (
                SELECT id, row_number() OVER (ORDER BY updated_at, id) AS rn
                  FROM {TABLE}
               ) AS s
         WHERE t.id = s.id
           AND t.change_seq IS NULL
        """
    )

[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
    op.execute(
        f"ALTER TABLE {TABLE} ALTER COLUMN change_txid "
        f"SET DEFAULT pg_current_xact_id()::text::bigint"
    )
    op.execute(
        f"ALTER TABLE {TABLE} ALTER COLUMN change_seq "
        f"SET DEFAULT nextval('{SEQUENCE_NAME}')"
    )

[WHOLE COMMENT LINE OMITTED]
    op.execute(f"ALTER TABLE {TABLE} ALTER COLUMN change_txid SET NOT NULL")
    op.execute(f"ALTER TABLE {TABLE} ALTER COLUMN change_seq SET NOT NULL")

[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
    op.execute(
        f"""
        CREATE OR REPLACE FUNCTION {FUNCTION_NAME}() RETURNS trigger AS $$
        BEGIN
            NEW.change_txid := pg_current_xact_id()::text::bigint;
            NEW.change_seq := nextval('{SEQUENCE_NAME}');
            RETURN NEW;
        END;
        $$ LANGUAGE plpgsql
        """
    )
    op.execute(f"DROP TRIGGER IF EXISTS {TRIGGER_NAME} ON {TABLE}")
    op.execute(
        f"CREATE TRIGGER {TRIGGER_NAME} "
        f"BEFORE INSERT OR UPDATE ON {TABLE} "
        f"FOR EACH ROW EXECUTE FUNCTION {FUNCTION_NAME}()"
    )

[WHOLE COMMENT LINE OMITTED]
    op.create_index(
        CHANGE_SEQ_INDEX, TABLE, ["user_id", "change_txid", "change_seq"]
    )
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické amount=0 s jednotkou kostky podmínku splní a dá odvozenou nulu; záporné amount toto tělo rovněž nefiltruje. Neznámá jednotka nebo již vyplněné carbs_grams (včetně 0) backfillu nepodléhají. Není to doporučení léčebné dávky.

<a id="symbol-dfd806c56f32f96c"></a>

## Odebrání katalogu, gramáže a rescue kurzoru

**Umístění:** `backend/migrations/versions/0071_rescue_carbs_grams.py`, řádky 238–259. **Identita:** `SYMBOL-dfd806c56f32f96c`.

**Signatura:** `downgrade() -> None`.

**Vstupy:** Bez argumentů; Alembic op a aktuální schéma jsou vnější migrační kontext.

**Výstup:** `None` podle anotace; při selhání nemusí dosáhnout normálního konce.

**Postup a význam:** Ruší rescue změnový index a trigger, change_seq/change_txid, katalogový index a unique constraint, tabulku user_rescue_items a čtyři rescue sloupce v opačném pořadí. Sdílenou funkci ani sekvenci z migrace0070 neruší.

**Chyby:** Vlastní catch/retry/kompenzace nejsou v těle. Chyby Alembic/SQLAlchemy/DB a nevyhovující schéma či data mohou průchod přerušit. Transakční atomicita závisí na vnější migraci a DB, z těla se negarantuje.

**Účinky:** Změna schématu a případně dat přes deklarované op/SQL. Žádné HTTP, přihlášení, měření, klinické schválení ani důkaz provedené migrace.

**Čas a souběh:** Synchronní tělo bez await, timeoutu, zámku a vlastní cache; pořadí příkazů je zdrojové pořadí, ne doložený souběžný provoz. Timestamp default now() a trigger xactid nejsou důkaz okamžiku uživatelské události.

**Volající a souvislosti:** Alembic migrační řetězec podle revision/down_revision; skutečné nasazení ani aplikovaná DB verze se neověřovaly. Schéma a meze jsou v [technické kapitole](../../technika/migrace-0067-0071-diagnostika-kurzory-rescue.md#schema-a-navratnost).

**Doslovný vykonatelný zápis se označenými vynechanými komentáři:**

```python
def downgrade() -> None:
[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
    op.drop_index(CHANGE_SEQ_INDEX, table_name=TABLE)
    op.execute(f"DROP TRIGGER IF EXISTS {TRIGGER_NAME} ON {TABLE}")
    op.drop_column(TABLE, "change_seq")
    op.drop_column(TABLE, "change_txid")

[WHOLE COMMENT LINE OMITTED]
    op.drop_index("ix_user_rescue_items_user_id", table_name="user_rescue_items")
    op.drop_constraint(
        "uq_user_rescue_items_user_key", "user_rescue_items", type_="unique"
    )
    op.drop_table("user_rescue_items")

[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
[WHOLE COMMENT LINE OMITTED]
    op.drop_column(TABLE, "rescue_item_key")
    op.drop_column(TABLE, "carb_type")
    op.drop_column(TABLE, "carbs_source")
    op.drop_column(TABLE, "carbs_grams")
```

Zástupný řádek `[WHOLE COMMENT LINE OMITTED]` není Python příkaz. Otisk regionu zahrnuje původní řádky, ale čistopis je nekopíruje; komentáře se nevydávají za plně zkontrolovaný text.

**Příklad / kontrola — NOT_EXECUTED:** Katalogové řádky i čtyři rescue hodnoty se ztratí; sdílená sekvence/funkce zůstane pro ostatní tabulky0070. V těle není archiv, seed katalogu ani obnova původní gramáže.

