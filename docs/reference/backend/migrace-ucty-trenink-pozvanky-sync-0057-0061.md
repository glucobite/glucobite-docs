# Migrace 0057–0061: účty, tréninková evidence, pozvánky a synchronizace

[Reference implementace](../README.md) · [Schéma a souvislosti](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md)

Tato kapitola popisuje deset existujících funkcí pěti migračních souborů podle jejich bezpečně přečtených vykonatelných deklarací z 5. 11. 2026. Původní migrační soubory ani databáze se nespouštěly. Všechny příklady mají stav **NOT_EXECUTED**. Schéma a jeho výchozí hodnoty nejsou klinickým schválením algoritmu, dokladem ověřeného účtu, skutečnou pozvánkou ani výsledkem přenosu.

Obě funkce každého souboru mají plnou návratovou anotaci `-> None` a žádné parametry. Jejich implicitním vstupem je migrační kontext a existující schéma. Řetězec návaznosti je 0056→0057→0058→0059→0060→0061. Uvedení předchozí revize není novou recenzí jejího těla ani důkazem, že databáze tímto řetězcem prošla.

Komentáře a hlavičková próza zůstaly při bezpečném čtení konzervativně vynechané a připnuté jen otisky. Popis vychází z doslova přečtených nekomentářových příkazů. Z jejich názvů neodvozuje skutečné uživatelské identifikátory, souhlasy, běh služeb ani nasazení.

<a id="symbol-7c0a156898f75638"></a>

## 0057 — Přidání ověření e-mailu a původu účtu

**Identita:** `SYMBOL-7c0a156898f75638` · **Zdroj:** `backend/migrations/versions/0057_email_verified_created_via.py:22–38`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Existující tabulka users a migrační kontext; žádný formální parametr. Předchozí revize je 0056.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Nejdříve přidá email_verified `Boolean` s nullable=False a server_default=sa.false(). Následuje UPDATE users SET email_verified=true bez WHERE. Pak přidá nullable created_via `String(20)` a nastaví seed pouze tam, kde je vytvořený sloupec NULL.

**Výsledek a význam:** Dva nové sloupce a dvě datové aktualizace. Default false je deklarace pro chybějící hodnotu, zatímco samostatný backfill zapisuje existujícím řádkům true. Label seed je rozhodnutí tohoto migračního kroku, nikoli doklad skutečného původu každého účtu.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: u syntetického existujícího řádku je po prvním UPDATE požadováno email_verified=true; created_via=NULL splní podmínku druhého UPDATE a dostane seed. Deklarovaný default pro pozdější neuvedený email_verified zůstává false. Žádný účet nebyl čten ani aktualizován.

<a id="symbol-2a47f3b373f612ef"></a>

## 0057 — Odstranění údajů ověření a původu

**Identita:** `SYMBOL-2a47f3b373f612ef` · **Zdroj:** `backend/migrations/versions/0057_email_verified_created_via.py:41–43`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Tabulka users s oběma přidanými sloupci. Žádný formální parametr.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Nejdříve drop_column created_via, potom email_verified.

**Výsledek a význam:** Odstraní oba sloupce včetně uložených hodnot. Nevytváří zpětnou kopii předchozího stavu a neobnovuje původ účtů ani historii ověřování.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: ze schématu obsahujícího oba sloupce má po úspěšném průchodu zmizet nejprve created_via a poté email_verified. Původní hodnoty nejsou obnovitelným výsledkem této funkce.

<a id="symbol-0c86f0fc58e89e9f"></a>

## 0058 — Nullable příznak rychlé změny

**Identita:** `SYMBOL-0c86f0fc58e89e9f` · **Zdroj:** `backend/migrations/versions/0058_model_a_shadow_is_rapid_change.py:21–25`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Existující model_a_shadow_predictions; návaznost 0057. Žádný formální parametr.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Přidá is_rapid_change jako `Boolean` s nullable=True. Žádný server_default ani UPDATE se v této funkci nevyskytuje.

**Výsledek a význam:** Jeden nový volitelný sloupec. NULL není ve zdroji převáděn na false. Migrace neprovádí vyhodnocení rychlé změny ani nezapíná či klinicky neschvaluje algoritmus.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: deklarace připouští is_rapid_change=NULL; neexistuje zde příkaz, který by všechny dosavadní předpovědi přepsal na false nebo true. Jde o schéma, nikoli výsledek modelu.

<a id="symbol-1675f494819efe1b"></a>

## 0058 — Odstranění příznaku rychlé změny

**Identita:** `SYMBOL-1675f494819efe1b` · **Zdroj:** `backend/migrations/versions/0058_model_a_shadow_is_rapid_change.py:28–29`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Existující is_rapid_change v model_a_shadow_predictions. Žádný formální parametr.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Zavolá drop_column pro tento jediný sloupec.

**Výsledek a význam:** Odstraní příznak a jeho hodnoty; žádná jiná pole předpovědí ani algoritmus se v tomto těle nemění.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: schéma s is_rapid_change má po deklarovaném kroku tento sloupec postrádat; žádné přepočítání předpovědí není součástí těla.

<a id="symbol-2e751cd0144cdb5d"></a>

## 0059 — Tabulky potlačení tréninku a datasetových artefaktů

**Identita:** `SYMBOL-2e751cd0144cdb5d` · **Zdroj:** `backend/migrations/versions/0059_training_suppression_dataset_artifact.py:26–77`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Migrační kontext a návaznost 0058. Žádný formální parametr ani skutečný subject či soubor.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Vytvoří training_suppressions se 7 sloupci, potom unique index nad subject_id bez partial podmínky. Dále vytvoří dataset_artifacts se 7 sloupci a partial index nad id s podmínkou deleted_at IS NULL.

**Výsledek a význam:** Dvě tabulky, čtrnáct sloupců a dva indexy. Unique subject_id nerozlišuje superseded. `JSONB` subject_ids nemá zde deklarované ověření struktury, vazby na účet nebo soubor. Path je pouze `String(1024)`. Row_count default 0 není CHECK nezápornosti. Časy now() nejsou automatický on-update mechanismus.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`, `sqlalchemy.dialects.postgresql`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: deklarovaný unique index nepřipouští dvě stejné subject_id ani při odlišném superseded. Pro datasetový řádek s deleted_at=NULL se deklaruje členství v partial indexu id; nic zde nemaže soubor na disku.

<a id="symbol-887fdf37e43533e7"></a>

## 0059 — Odstranění tabulek tréninkové evidence

**Identita:** `SYMBOL-887fdf37e43533e7` · **Zdroj:** `backend/migrations/versions/0059_training_suppression_dataset_artifact.py:80–86`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Existující oba indexy a obě tabulky z 0059. Žádný formální parametr.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Zruší ix_dataset_artifacts_live, potom dataset_artifacts, dále ix_training_suppressions_subject a nakonec training_suppressions.

**Výsledek a význam:** Odstraní obě tabulky i uloženou evidenci. Funkce nevypisuje ani neobnovuje obsah externích datasetových souborů; zrušení evidence není důkazem jejich smazání.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`, `sqlalchemy.dialects.postgresql`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: index artefaktů musí být rušen před jeho tabulkou a index potlačení před druhou tabulkou. Žádný krok neobsahuje souborový unlink ani obnovu tréninkových dat.

<a id="symbol-55795310ab6778ab"></a>

## 0060 — Schéma pozvánek do studie

**Identita:** `SYMBOL-55795310ab6778ab` · **Zdroj:** `backend/migrations/versions/0060_study_invites.py:19–41`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Migrační kontext a návaznost 0059. Žádný formální parametr ani konkrétní pozvánka.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Vytvoří study_invites s 9 sloupci a unique index nad code_hash. Nullable jsou note, created_by, used_by_user_id, used_at a expires_at. Created_at a updated_at mají now() serverdefault a jsou non-null.

**Výsledek a význam:** Jedna tabulka a jeden unique index. Code_hash `String(64)` je datový sloupec, nikoli výpočet nebo ověření hashe. `Integer` odkazy created_by/used_by_user_id nemají v tomto těle ForeignKey. Nullable čas expirace či použití sám nevynucuje expiraci, jednorázovost ani souhlas účastníka.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: dva stejné code_hash jsou v rozporu s deklarovaným unique indexem. Expires_at=NULL je podle deklarace přípustné; tato migrace sama neobsahuje časovou kontrolu použití pozvánky.

<a id="symbol-c36ed9c41325dfac"></a>

## 0060 — Odstranění evidence pozvánek

**Identita:** `SYMBOL-c36ed9c41325dfac` · **Zdroj:** `backend/migrations/versions/0060_study_invites.py:44–46`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Existující study_invites a její unique index. Žádný formální parametr.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Zruší ix_study_invites_code_hash a potom tabulku study_invites.

**Výsledek a význam:** Odstraní uloženou evidenci pozvánek. Neodvolává sám již předané kódy, neposílá zprávy a nenahrazuje aplikační správu účasti.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: po úspěšném provedení deklarovaného pořadí chybí index i tabulka; v těle není e-mail, síťové volání ani zachování původních řádků.

<a id="symbol-bfe46e4cc6f49549"></a>

## 0061 — Synchronizační pole a řazené indexy zdravotních měření

**Identita:** `SYMBOL-bfe46e4cc6f49549` · **Zdroj:** `backend/migrations/versions/0061_rescue_event_sync_fields.py:30–76`

```python
def upgrade() -> None:
```

**Parametry a vstupy:** Existující rescue_events, blood_pressure_readings, hba1c_readings a weight_readings s požadovanými dřívějšími sloupci; návaznost 0060. Žádný formální parametr.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Přidá rescue_events.updated_at jako timezone `DateTime` non-null s now() a is_deleted jako `Boolean` non-null s false. Poté přepíše updated_at hodnotou created_at pouze u řádků s created_at IS NOT NULL. Vytvoří čtyři indexy v pořadí rescue_events, blood_pressure_readings, hba1c_readings, weight_readings; každý má sloupce user_id,updated_at,id v tomto pořadí.

**Výsledek a význam:** Dva nové sloupce, jeden backfill a čtyři indexy. U NULL created_at tento UPDATE hodnotu nepřepisuje. Indexy samy nejsou účetní filtr, přenos dat ani měření délky dotazu. False default není vykonané odstranění či obnova záznamu.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: syntetický rescue řádek s created_at=T splní WHERE a dostane updated_at=T; řádek s created_at=NULL podmínku nesplní. Všechny čtyři indexy mají shodné pořadí klíčů user_id,updated_at,id. Dotaz ani přenos se nespouští.

<a id="symbol-acd4e6ae8e733c38"></a>

## 0061 — Odstranění synchronizačních indexů a dvou polí

**Identita:** `SYMBOL-acd4e6ae8e733c38` · **Zdroj:** `backend/migrations/versions/0061_rescue_event_sync_fields.py:79–85`

```python
def downgrade() -> None:
```

**Parametry a vstupy:** Čtyři existující indexy a dva rescue_events sloupce z 0061. Žádný formální parametr.

**Návrat:** `None` podle plné anotace; při chybě závislosti se úspěšný konec nemusí dosáhnout. Žádný vytvořený záznam funkce nevrací.

**Postup:** Zruší indexy v pořadí weight, hba1c, blood_pressure, rescue. Potom odstraní rescue_events.is_deleted a rescue_events.updated_at.

**Výsledek a význam:** Odstraní indexy a oba pomocné sloupce rescue_events. Tabulky měření se v tomto těle neruší; odstraněné synchronizační hodnoty se nezálohují ani nedopočítávají.

**Vedlejší účinky:** Při skutečném spuštění by volání Alembic op měnila schéma/indexy a podle těla také řádky. Tato dokumentace žádný takový krok nevykonala.

**Vazby:** Migrační vrstva používající revision/down_revision; skutečný běh a aplikovaná DB revize NOT_EXECUTED. Závislosti: `alembic.op`, `sqlalchemy`. Přesné sloupce a indexy jsou v [technické kapitole](../../technika/migrace-uctu-treninku-pozvanek-a-sync-0057-0061.md#schema-a-vychozi-hodnoty).

**Chyby a opakování:** Žádný vlastní try/catch, retry, guard IF EXISTS nebo recovery. Selhání DDL/DML či předpokladů existujícího schématu se může propagovat. Úspěšné opakované spuštění se nedokládá.

**Transakce:** Tělo neotevírá vlastní explicitní transakci; efektivní Alembic env, atomicita a skutečný rollback nebyly v této dávce prověřeny.

**Čas:** `DateTime(timezone=True)` a serverové now() pouze tam, kde je zdroj deklaruje; čas zařízení ani skutečné timestamps se nečetly. Žádné vlastní čekání, timeout nebo cache.

**Příklad / kontrola — NOT_EXECUTED:** Ruční scénář: tabulky weight_readings, hba1c_readings a blood_pressure_readings po těchto deklarovaných drop_index zůstávají. Dva drop_column míří pouze do rescue_events; neexistuje zde drop_table.
