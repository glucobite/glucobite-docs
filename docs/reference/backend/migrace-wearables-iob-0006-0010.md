# Migrace wearables a IOB 0006–0010 — úplná reference

[Reference](../README.md) · [Technický tok](../../technika/migrace-wearables-a-iob-0006-0010.md) · [První server](../../instalace/prvni-server.md)

Zachovaných 10 raw ID má vlastní kartu s osmi konkrétními osami. Všechna ověření jsou zdrojová, **NOT_EXECUTED**. Následuje úplný ruční katalog 59 sloupců, 18 oddělených omezení/indexů, 30 nefunkčních deklarací a 32 scénářů; tyto vedlejší počty nejsou další funkce.

<a id="symbol-4bdcafa7c8d78ba0"></a>

## 0006 · upgrade

`SYMBOL-4bdcafa7c8d78ba0` · `function / migration` · řádky 16–42

Zdroj: `backend/migrations/versions/0006_garmin_daily_data.py`  
SHA256: `82a7bed8f811501ff2260ae24c441929525ae0b1576feddc5bd62e07dd9b29f0`

```python
def upgrade():
```

**Účel:** Zavést schéma garmin_daily_data pro denní souhrny Garmin.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; předchozí řetězec musí poskytovat users.id a cílová tabulka nesmí kolidovat s již přítomným schématem.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Vytvoří garmin_daily_data s 20 sloupci, samostatnou PK id a FK user_id→users.id ON DELETE CASCADE. Samostatný UNIQUE uq_garmin_daily_user_date chrání kombinaci user_id,date. Samostatný create_index zde není.

**Potenciální účinky při volání:** V online kontextu může vytvořit schéma a indexy v databázi, v offline kontextu přispívá k výstupnímu SQL. Nevkládá měření, nesynchronizuje zařízení ani nepočítá doménové metriky.

**Chyby a meze:** Bez vlastního IF NOT EXISTS, inspect guardu, catch nebo backfillu. Chybějící users nebo kolize schématu mohou selhat podle kontextu; CHECK pro fyziologické meze není. Dnešní model má další denní metriky mimo původních 20 sloupců; 0006 je sama nepřidává.

**Skuteční volající a vazby:** Alembic context.run_migrations přes env.py::do_run_migrations nebo offline větev; startup main.py volá command.upgrade v executoru, který může vybrat upgrade podle stavu revizí.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-01](#case-mig0006-0010-01), [CASE-MIG0006-0010-02](#case-mig0006-0010-02), [CASE-MIG0006-0010-03](#case-mig0006-0010-03), [CASE-MIG0006-0010-21](#case-mig0006-0010-21), [CASE-MIG0006-0010-26](#case-mig0006-0010-26), [CASE-MIG0006-0010-31](#case-mig0006-0010-31). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="symbol-2627fe3048d47471"></a>

## 0006 · downgrade

`SYMBOL-2627fe3048d47471` · `function / migration` · řádky 45–46

Zdroj: `backend/migrations/versions/0006_garmin_daily_data.py`  
SHA256: `82a7bed8f811501ff2260ae24c441929525ae0b1576feddc5bd62e07dd9b29f0`

```python
def downgrade():
```

**Účel:** Vrátit strukturální krok 0006 odstraněním garmin_daily_data; neobnovuje dříve smazaná data.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; odstraňovaná tabulka se očekává přítomná. Nejde o API vstup nebo skutečný účet.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Odstraní tabulku garmin_daily_data včetně jejích dat a příslušných omezení.

**Potenciální účinky při volání:** V online kontextu může zrušit index a tabulku se všemi jejími řádky; offline emituje odpovídající DDL. Není to obnova dat ze zálohy.

**Chyby a meze:** Bez IF EXISTS, vlastního catch nebo rekonstrukce dat. Chybějící objekt nebo další závislost může operaci zablokovat; při průchodu z novějšího head je třeba respektovat pozdější revize v opačném řetězci.

**Skuteční volající a vazby:** Alembic context.run_migrations při požadovaném downgrade řetězce. Běžný startup command.upgrade nevolá tento downgrade; API writer GarminDailyData není přímý caller migrace.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-04](#case-mig0006-0010-04). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="symbol-e02e5e67872af813"></a>

## 0007 · upgrade

`SYMBOL-e02e5e67872af813` · `function / migration` · řádky 16–45

Zdroj: `backend/migrations/versions/0007_health_connect_daily.py`  
SHA256: `bdae33273836d27a1d09b629d46f64748a1283b03979eef0a85da8a1b43e56d3`

```python
def upgrade():
```

**Účel:** Zavést schéma health_connect_daily pro denní souhrny Health Connect.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; předchozí řetězec musí poskytovat users.id a cílová tabulka nesmí kolidovat s již přítomným schématem.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Vytvoří health_connect_daily s 16 sloupci, samostatnou PK id a FK user_id→users.id ON DELETE CASCADE. Samostatný UNIQUE uq_health_connect_daily_user_date chrání kombinaci user_id,date. Potom vytvoří index ix_health_connect_daily_user_date nad user_id,date.

**Potenciální účinky při volání:** V online kontextu může vytvořit schéma a indexy v databázi, v offline kontextu přispívá k výstupnímu SQL. Nevkládá měření, nesynchronizuje zařízení ani nepočítá doménové metriky.

**Chyby a meze:** Bez vlastního IF NOT EXISTS, inspect guardu, catch nebo backfillu. Chybějící users nebo kolize schématu mohou selhat podle kontextu; CHECK pro fyziologické meze není. Současný model výslovně obsahuje tentýž UNIQUE i index; ORM onupdate není trigger vytvořený touto migrací.

**Skuteční volající a vazby:** Alembic context.run_migrations přes env.py::do_run_migrations nebo offline větev; startup main.py volá command.upgrade v executoru, který může vybrat upgrade podle stavu revizí.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-05](#case-mig0006-0010-05), [CASE-MIG0006-0010-06](#case-mig0006-0010-06), [CASE-MIG0006-0010-07](#case-mig0006-0010-07), [CASE-MIG0006-0010-22](#case-mig0006-0010-22). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="symbol-17030e209926f435"></a>

## 0007 · downgrade

`SYMBOL-17030e209926f435` · `function / migration` · řádky 48–50

Zdroj: `backend/migrations/versions/0007_health_connect_daily.py`  
SHA256: `bdae33273836d27a1d09b629d46f64748a1283b03979eef0a85da8a1b43e56d3`

```python
def downgrade():
```

**Účel:** Vrátit strukturální krok 0007 odstraněním health_connect_daily; neobnovuje dříve smazaná data.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; odstraňovaná tabulka a pojmenovaný index se očekávají přítomné. Nejde o API vstup nebo skutečný účet.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Nejprve odstraní index ix_health_connect_daily_user_date, potom tabulku health_connect_daily.

**Potenciální účinky při volání:** V online kontextu může zrušit index a tabulku se všemi jejími řádky; offline emituje odpovídající DDL. Není to obnova dat ze zálohy.

**Chyby a meze:** Bez IF EXISTS, vlastního catch nebo rekonstrukce dat. Chybějící objekt nebo další závislost může operaci zablokovat; při průchodu z novějšího head je třeba respektovat pozdější revize v opačném řetězci.

**Skuteční volající a vazby:** Alembic context.run_migrations při požadovaném downgrade řetězce. Běžný startup command.upgrade nevolá tento downgrade; API writer HealthConnectDaily není přímý caller migrace.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-08](#case-mig0006-0010-08), [CASE-MIG0006-0010-27](#case-mig0006-0010-27). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="symbol-b6369caeba2d2f94"></a>

## 0008 · upgrade

`SYMBOL-b6369caeba2d2f94` · `function / migration` · řádky 16–29

Zdroj: `backend/migrations/versions/0008_hc_hr_readings.py`  
SHA256: `0b6f2392dd385c84e9ac3b7be0bbbcb69de4c5a3e8b9c3d291431d3317143df8`

```python
def upgrade():
```

**Účel:** Zavést schéma health_connect_hr_readings pro časové vzorky srdečního tepu HC.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; předchozí řetězec musí poskytovat users.id a cílová tabulka nesmí kolidovat s již přítomným schématem.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Vytvoří health_connect_hr_readings s 6 sloupci, samostatnou PK id a FK user_id→users.id ON DELETE CASCADE. Samostatný UNIQUE uq_hc_hr_user_timestamp chrání kombinaci user_id,timestamp. Potom vytvoří index ix_hc_hr_user_timestamp nad user_id,timestamp.

**Potenciální účinky při volání:** V online kontextu může vytvořit schéma a indexy v databázi, v offline kontextu přispívá k výstupnímu SQL. Nevkládá měření, nesynchronizuje zařízení ani nepočítá doménové metriky.

**Chyby a meze:** Bez vlastního IF NOT EXISTS, inspect guardu, catch nebo backfillu. Chybějící users nebo kolize schématu mohou selhat podle kontextu; CHECK pro fyziologické meze není. UNIQUE neobsahuje source. Samotné DateTime ani UNIQUE nezaokrouhluje čas na minuty; normalizace vstupu patří runtime schématu/helperům.

**Skuteční volající a vazby:** Alembic context.run_migrations přes env.py::do_run_migrations nebo offline větev; startup main.py volá command.upgrade v executoru, který může vybrat upgrade podle stavu revizí.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-09](#case-mig0006-0010-09), [CASE-MIG0006-0010-10](#case-mig0006-0010-10), [CASE-MIG0006-0010-11](#case-mig0006-0010-11), [CASE-MIG0006-0010-23](#case-mig0006-0010-23), [CASE-MIG0006-0010-28](#case-mig0006-0010-28). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="symbol-bc57c6cdc08847fd"></a>

## 0008 · downgrade

`SYMBOL-bc57c6cdc08847fd` · `function / migration` · řádky 32–34

Zdroj: `backend/migrations/versions/0008_hc_hr_readings.py`  
SHA256: `0b6f2392dd385c84e9ac3b7be0bbbcb69de4c5a3e8b9c3d291431d3317143df8`

```python
def downgrade():
```

**Účel:** Vrátit strukturální krok 0008 odstraněním health_connect_hr_readings; neobnovuje dříve smazaná data.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; odstraňovaná tabulka a pojmenovaný index se očekávají přítomné. Nejde o API vstup nebo skutečný účet.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Nejprve odstraní index ix_hc_hr_user_timestamp, potom tabulku health_connect_hr_readings.

**Potenciální účinky při volání:** V online kontextu může zrušit index a tabulku se všemi jejími řádky; offline emituje odpovídající DDL. Není to obnova dat ze zálohy.

**Chyby a meze:** Bez IF EXISTS, vlastního catch nebo rekonstrukce dat. Chybějící objekt nebo další závislost může operaci zablokovat; při průchodu z novějšího head je třeba respektovat pozdější revize v opačném řetězci.

**Skuteční volající a vazby:** Alembic context.run_migrations při požadovaném downgrade řetězce. Běžný startup command.upgrade nevolá tento downgrade; API writer HealthConnectHRReading není přímý caller migrace.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-12](#case-mig0006-0010-12). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="symbol-6aca6b970e65b953"></a>

## 0009 · upgrade

`SYMBOL-6aca6b970e65b953` · `function / migration` · řádky 16–31

Zdroj: `backend/migrations/versions/0009_garmin_realtime_readings.py`  
SHA256: `210cabd2b8fdb9c2a12f10eaa834d48fba20b3602fd318f5d0de270ebe2050a7`

```python
def upgrade():
```

**Účel:** Zavést schéma garmin_realtime_readings pro starší čtyři metriky vzorků Garmin CIQ.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; předchozí řetězec musí poskytovat users.id a cílová tabulka nesmí kolidovat s již přítomným schématem.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Vytvoří garmin_realtime_readings s 9 sloupci, samostatnou PK id a FK user_id→users.id ON DELETE CASCADE. Kombinace user_id/timestamp zde nemá deklarovaný UNIQUE; neplést s pozdější 0063. Potom vytvoří index ix_garmin_rt_user_timestamp nad user_id,timestamp.

**Potenciální účinky při volání:** V online kontextu může vytvořit schéma a indexy v databázi, v offline kontextu přispívá k výstupnímu SQL. Nevkládá měření, nesynchronizuje zařízení ani nepočítá doménové metriky.

**Chyby a meze:** Bez vlastního IF NOT EXISTS, inspect guardu, catch nebo backfillu. Chybějící users nebo kolize schématu mohou selhat podle kontextu; CHECK pro fyziologické meze není. Původní 0009 nedeklaruje UNIQUE user_id/timestamp. Pozdější 0063 provádí deduplikaci a nahrazuje tento index unikátním ux_garmin_rt_user_timestamp, přidává další dva indexy a watermark tabulku.

**Skuteční volající a vazby:** Alembic context.run_migrations přes env.py::do_run_migrations nebo offline větev; startup main.py volá command.upgrade v executoru, který může vybrat upgrade podle stavu revizí.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-13](#case-mig0006-0010-13), [CASE-MIG0006-0010-14](#case-mig0006-0010-14), [CASE-MIG0006-0010-15](#case-mig0006-0010-15), [CASE-MIG0006-0010-24](#case-mig0006-0010-24), [CASE-MIG0006-0010-29](#case-mig0006-0010-29). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="symbol-04eed1eb6f6f479e"></a>

## 0009 · downgrade

`SYMBOL-04eed1eb6f6f479e` · `function / migration` · řádky 34–36

Zdroj: `backend/migrations/versions/0009_garmin_realtime_readings.py`  
SHA256: `210cabd2b8fdb9c2a12f10eaa834d48fba20b3602fd318f5d0de270ebe2050a7`

```python
def downgrade():
```

**Účel:** Vrátit strukturální krok 0009 odstraněním garmin_realtime_readings; neobnovuje dříve smazaná data.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; odstraňovaná tabulka a pojmenovaný index se očekávají přítomné. Nejde o API vstup nebo skutečný účet.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Nejprve odstraní index ix_garmin_rt_user_timestamp, potom tabulku garmin_realtime_readings.

**Potenciální účinky při volání:** V online kontextu může zrušit index a tabulku se všemi jejími řádky; offline emituje odpovídající DDL. Není to obnova dat ze zálohy.

**Chyby a meze:** Bez IF EXISTS, vlastního catch nebo rekonstrukce dat. Chybějící objekt nebo další závislost může operaci zablokovat; při průchodu z novějšího head je třeba respektovat pozdější revize v opačném řetězci.

**Skuteční volající a vazby:** Alembic context.run_migrations při požadovaném downgrade řetězce. Běžný startup command.upgrade nevolá tento downgrade; API writer GarminRealtimeReading není přímý caller migrace.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-16](#case-mig0006-0010-16). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="symbol-f7ccf30cc53a3026"></a>

## 0010 · upgrade

`SYMBOL-f7ccf30cc53a3026` · `function / migration` · řádky 16–31

Zdroj: `backend/migrations/versions/0010_iob_timeline.py`  
SHA256: `177fd19f24c9c0b8e4dd82a3c5517e451ee596e62b763e0d0d835ceb93051411`

```python
def upgrade():
```

**Účel:** Zavést schéma iob_timeline pro uložené body výpočtu IOB.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; předchozí řetězec musí poskytovat users.id a cílová tabulka nesmí kolidovat s již přítomným schématem.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Vytvoří iob_timeline s 8 sloupci, samostatnou PK id a FK user_id→users.id ON DELETE CASCADE. Samostatný UNIQUE uq_iob_user_timestamp chrání kombinaci user_id,timestamp. Potom vytvoří index ix_iob_user_timestamp nad user_id,timestamp.

**Potenciální účinky při volání:** V online kontextu může vytvořit schéma a indexy v databázi, v offline kontextu přispívá k výstupnímu SQL. Nevkládá měření, nesynchronizuje zařízení ani nepočítá doménové metriky.

**Chyby a meze:** Bez vlastního IF NOT EXISTS, inspect guardu, catch nebo backfillu. Chybějící users nebo kolize schématu mohou selhat podle kontextu; CHECK pro fyziologické meze není. Současný model neuvádí __table_args__ s původním UNIQUE/indexem, ale jejich deklarace v 0010 zůstává. Samotné 0010 nepočítá IOB ani nevytváří body nebo párování CGM.

**Skuteční volající a vazby:** Alembic context.run_migrations přes env.py::do_run_migrations nebo offline větev; startup main.py volá command.upgrade v executoru, který může vybrat upgrade podle stavu revizí.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-17](#case-mig0006-0010-17), [CASE-MIG0006-0010-18](#case-mig0006-0010-18), [CASE-MIG0006-0010-19](#case-mig0006-0010-19), [CASE-MIG0006-0010-25](#case-mig0006-0010-25), [CASE-MIG0006-0010-30](#case-mig0006-0010-30). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="symbol-390412662b3608b2"></a>

## 0010 · downgrade

`SYMBOL-390412662b3608b2` · `function / migration` · řádky 34–36

Zdroj: `backend/migrations/versions/0010_iob_timeline.py`  
SHA256: `177fd19f24c9c0b8e4dd82a3c5517e451ee596e62b763e0d0d835ceb93051411`

```python
def downgrade():
```

**Účel:** Vrátit strukturální krok 0010 odstraněním iob_timeline; neobnovuje dříve smazaná data.

**Vstupy a kontext:** Žádné explicitní Python parametry. Alembic op kontext určuje spojení nebo offline generování; odstraňovaná tabulka a pojmenovaný index se očekávají přítomné. Nejde o API vstup nebo skutečný účet.

**Výstup:** Implicitní Python None při normálním návratu; žádné počty měření ani potvrzení nasazení. Případná chyba operace propaguje.

**Pořadí operací:** Nejprve odstraní index ix_iob_user_timestamp, potom tabulku iob_timeline.

**Potenciální účinky při volání:** V online kontextu může zrušit index a tabulku se všemi jejími řádky; offline emituje odpovídající DDL. Není to obnova dat ze zálohy.

**Chyby a meze:** Bez IF EXISTS, vlastního catch nebo rekonstrukce dat. Chybějící objekt nebo další závislost může operaci zablokovat; při průchodu z novějšího head je třeba respektovat pozdější revize v opačném řetězci.

**Skuteční volající a vazby:** Alembic context.run_migrations při požadovaném downgrade řetězce. Běžný startup command.upgrade nevolá tento downgrade; API writer IOBTimeline není přímý caller migrace.

**Čas a souběh:** Synchronní pořadí DDL bez await, vlastního zámku nebo retry. Vnější env.py má begin_transaction; aplikační startup používá startup_migration_lock na zvláštním PostgreSQL spojení. Samostatné ruční spuštění tento wrapper automaticky nepřebírá; délka ani rollback konkrétní DB nebyly zde měřeny.

**Parametry a role:** explicitní parametry 0; ambientní vstupy jsou Alembic op kontext a stav revizního řetězce. Vlastní callbacky/nested definice 0. Importované konstrukce sloupců a SQL now() nejsou nové vlastní funkce.

**Příklady:** [CASE-MIG0006-0010-20](#case-mig0006-0010-20), [CASE-MIG0006-0010-32](#case-mig0006-0010-32). Všechny NOT_EXECUTED.

**Důkaz:** přesný výše uvedený rozsah a pin, záznam statické kontroly zdroje, celé čtení souboru a tematického diffu; podrobný doklad je v interní evidenci dokumentace. Žádný běh SQL nebo aplikace.

<a id="katalog-schematu"></a>

## Katalog schématu

U server_default je výslovně rozlišena nepřítomnost, textový literál a SQL výraz. Samostatná PRIMARY KEY není vydávána za deklarovaný server_default sloupce. CHECK 0, backfill 0; jednotky a význam domény nejsou dalšími SQL omezeními.

### 0006 · garmin_daily_data

**Současný model a writer:** `GarminDailyData`. routers/garmin.py::push_garmin_data a services/garmin_service.py::GarminService._upsert_daily; denní agregace je další runtime tok.

**Rozdíl dnešního stavu:** Dnešní model má další denní metriky mimo původních 20 sloupců; 0006 je sama nepřidává.

| Sloupec; zdrojový řádek | Typ / NULL | Deklarovaný server default | Význam a jednotka |
|---|---|---|---|
| `id`; 19 | `Integer`; nullable=false | není deklarován | Identifikátor jednoho řádku. PRIMARY KEY je deklarována samostatně; Column zde nedává explicitní server_default ani autoincrement argument. SQLAlchemy Column má implicitní autoincrement=auto; u jediného Integer PK se bez jiného generátoru uplatňuje automatická generace podle dialektu. To není explicitně zapsaný server_default ani doklad konkrétní sekvence. Jednotka: identifikátor. NULL není přípustná uložená hodnota PK. Vynechání id se nesmí zaměnit za chybějící doménový default: implicitní autoincrement=auto dovoluje generování integer PK podle dialektu. Přesné SQL a konkrétní DB nebyly spuštěny. |
| `user_id`; 20 | `Integer`; nullable=false | není deklarován | Vlastník řádku, samostatná FK vede na users.id s ON DELETE CASCADE. To není samo API autentizace ani filtr dotazu. Jednotka: identifikátor účtu. |
| `date`; 21 | `Date`; nullable=false | není deklarován | Kalendářní den souhrnu; Date nemá čas dne ani timezone. Jedinečnost je svázaná s user_id, nikoli se source. Jednotka: kalendářní datum. |
| `steps`; 22 | `Integer`; nullable=true | není deklarován | Počet kroků dodaný zdrojem; NULL znamená chybějící hodnotu, ne automaticky 0. Původní DDL nemá kontrolu nezápornosti. Jednotka: počet kroků. |
| `step_goal`; 23 | `Integer`; nullable=true | není deklarován | Cíl kroků dodaný zdrojem; není odvozen touto migrací. Jednotka: počet kroků. |
| `body_battery_high`; 24 | `Integer`; nullable=true | není deklarován | Denní horní hodnota skóre Body Battery; DDL nenastavuje hodnotové meze. Jednotka: skóre zdroje. |
| `body_battery_low`; 25 | `Integer`; nullable=true | není deklarován | Denní dolní hodnota skóre Body Battery; DDL neověřuje vztah low/high. Jednotka: skóre zdroje. |
| `avg_stress`; 26 | `Integer`; nullable=true | není deklarován | Denní průměrné skóre stresu podle runtime zdroje; migrace je nepočítá. Jednotka: skóre zdroje. |
| `max_stress`; 27 | `Integer`; nullable=true | není deklarován | Denní maximální skóre stresu; DDL neověřuje vztah k průměru. Jednotka: skóre zdroje. |
| `sleep_duration_seconds`; 28 | `Integer`; nullable=true | není deklarován | Celková doba spánku; bez zdrojového údaje může zůstat NULL. Není automaticky součtem fází. Jednotka: sekundy. |
| `sleep_score`; 29 | `Integer`; nullable=true | není deklarován | Skóre spánku poskytnuté zdrojem, nikoli nová klinická metrika vypočtená migrací. Jednotka: skóre zdroje. |
| `deep_sleep_seconds`; 30 | `Integer`; nullable=true | není deklarován | Délka hlubokého spánku Garmin pojmenovaná deep_sleep_seconds. Jednotka: sekundy. |
| `light_sleep_seconds`; 31 | `Integer`; nullable=true | není deklarován | Délka lehkého spánku Garmin; nezaměňovat s jiným pořadím názvu HC. Jednotka: sekundy. |
| `rem_sleep_seconds`; 32 | `Integer`; nullable=true | není deklarován | Délka REM spánku Garmin. Jednotka: sekundy. |
| `resting_heart_rate`; 33 | `Integer`; nullable=true | není deklarován | Klidový srdeční tep podle daného zdroje/runtime agregace, nikoli zaručené minimum přijatých vzorků. Jednotka: tepů/min v doménovém významu; SQL jednotku nevynucuje. |
| `avg_spo2`; 34 | `Float`; nullable=true | není deklarován | Průměr saturace dle zdroje; NULL a 0 jsou rozdílné stavy a DDL nevynucuje fyziologické meze. Jednotka: procentní údaj v doménovém významu; Float sám jednotku neurčuje. |
| `calories`; 35 | `Integer`; nullable=true | není deklarován | Energetický údaj denního souhrnu; migrace nestanoví převod jednotek ani agregační vzorec. Jednotka: konkrétní jednotku DDL nevymezuje; nepřipisovat převod. |
| `source`; 36 | `String(50)`; nullable=false | text `flutter_direct` | Zdrojový štítek. Serverový textový default platí při vynechání; není ověření skutečného původu zařízení a není CHECK/enum. Jednotka: text. Při vynechání sloupce v SQL INSERT se deklaruje serverový default flutter_direct. Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |
| `created_at`; 37 | `DateTime(timezone=True)`; nullable=false | SQL výraz `now()` | Čas vytvoření řádku s výchozím SQL now() při insertu; není okamžik měření ani doložený čas přijetí v tomto běhu. Jednotka: časový okamžik. Při vynechání sloupce v SQL INSERT se deklaruje serverový default SQL now(). Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |
| `updated_at`; 38 | `DateTime(timezone=True)`; nullable=false | SQL výraz `now()` | Počáteční default now() při insertu. Migrace nevytváří trigger ani onupdate pro každý pozdější zápis; runtime jej může měnit výslovně. Jednotka: časový okamžik. Při vynechání sloupce v SQL INSERT se deklaruje serverový default SQL now(). Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |

| Druh | Jméno deklarované v kódu | Vlastní sloupce | Reference / vlastnost | Řádek |
|---|---|---|---|---|
| FOREIGN KEY | neuvedeno (bezejmenná deklarace) | `user_id` | `users.id`; ON DELETE CASCADE | 39 |
| PRIMARY KEY | neuvedeno (bezejmenná deklarace) | `id` | samostatné omezení | 40 |
| UNIQUE | `uq_garmin_daily_user_date` | `user_id,date` | samostatné omezení | 41 |

| Modulová deklarace | Hodnota | Význam | Řádek |
|---|---|---|---|
| `revision` (revision_metadata) | `0006` | ID této revize řetězce. | 10 |
| `down_revision` (revision_metadata) | `0005` | Bezprostřední předchůdce; nejde o příkaz okamžitého návratu. | 11 |
| `branch_labels` (revision_metadata) | `None` | None: modul nedeklaruje větev. | 12 |
| `depends_on` (revision_metadata) | `None` | None: modul nepřidává samostatnou závislost mimo down_revision. | 13 |
| `op` (import_namespace) | `from alembic import op` | Jmenný prostor Alembic operací přes jeho vnější kontext. | 7 |
| `sa` (import_namespace) | `import sqlalchemy as sa` | SQLAlchemy deklarace typů, sloupců a omezení; není vlastní nová funkce. | 8 |

### 0007 · health_connect_daily

**Současný model a writer:** `HealthConnectDaily`. routers/health_connect.py::save_daily; aktuálně PostgreSQL ON CONFLICT DO UPDATE nad user_id/date a COALESCE pro nullable metriky.

**Rozdíl dnešního stavu:** Současný model výslovně obsahuje tentýž UNIQUE i index; ORM onupdate není trigger vytvořený touto migrací.

| Sloupec; zdrojový řádek | Typ / NULL | Deklarovaný server default | Význam a jednotka |
|---|---|---|---|
| `id`; 19 | `Integer`; nullable=false | není deklarován | Identifikátor jednoho řádku. PRIMARY KEY je deklarována samostatně; Column zde nedává explicitní server_default ani autoincrement argument. SQLAlchemy Column má implicitní autoincrement=auto; u jediného Integer PK se bez jiného generátoru uplatňuje automatická generace podle dialektu. To není explicitně zapsaný server_default ani doklad konkrétní sekvence. Jednotka: identifikátor. NULL není přípustná uložená hodnota PK. Vynechání id se nesmí zaměnit za chybějící doménový default: implicitní autoincrement=auto dovoluje generování integer PK podle dialektu. Přesné SQL a konkrétní DB nebyly spuštěny. |
| `user_id`; 20 | `Integer`; nullable=false | není deklarován | Vlastník řádku, samostatná FK vede na users.id s ON DELETE CASCADE. To není samo API autentizace ani filtr dotazu. Jednotka: identifikátor účtu. |
| `date`; 21 | `Date`; nullable=false | není deklarován | Kalendářní den souhrnu; Date nemá čas dne ani timezone. Jedinečnost je svázaná s user_id, nikoli se source. Jednotka: kalendářní datum. |
| `steps`; 23 | `Integer`; nullable=true | není deklarován | Počet kroků dodaný zdrojem; NULL znamená chybějící hodnotu, ne automaticky 0. Původní DDL nemá kontrolu nezápornosti. Jednotka: počet kroků. |
| `sleep_duration_seconds`; 25 | `Integer`; nullable=true | není deklarován | Celková doba spánku; bez zdrojového údaje může zůstat NULL. Není automaticky součtem fází. Jednotka: sekundy. |
| `sleep_deep_seconds`; 26 | `Integer`; nullable=true | není deklarován | Délka hlubokého spánku HC; původní název se liší od deep_sleep_seconds Garmin. Jednotka: sekundy. |
| `sleep_rem_seconds`; 27 | `Integer`; nullable=true | není deklarován | Délka REM spánku HC. Jednotka: sekundy. |
| `sleep_light_seconds`; 28 | `Integer`; nullable=true | není deklarován | Délka lehkého spánku HC. Jednotka: sekundy. |
| `resting_heart_rate`; 30 | `Integer`; nullable=true | není deklarován | Klidový srdeční tep podle daného zdroje/runtime agregace, nikoli zaručené minimum přijatých vzorků. Jednotka: tepů/min v doménovém významu; SQL jednotku nevynucuje. |
| `avg_heart_rate`; 31 | `Integer`; nullable=true | není deklarován | Denní průměr srdečního tepu; migrace neprovádí agregaci. Jednotka: tepů/min v doménovém významu. |
| `avg_spo2`; 33 | `Float`; nullable=true | není deklarován | Průměr saturace dle zdroje; NULL a 0 jsou rozdílné stavy a DDL nevynucuje fyziologické meze. Jednotka: procentní údaj v doménovém významu; Float sám jednotku neurčuje. |
| `calories`; 35 | `Integer`; nullable=true | není deklarován | Energetický údaj denního souhrnu; migrace nestanoví převod jednotek ani agregační vzorec. Jednotka: konkrétní jednotku DDL nevymezuje; nepřipisovat převod. |
| `data_sources`; 37 | `String(500)`; nullable=true | není deklarován | Volitelný textový popis přispívajících zdrojů HC, nejvýše deklarovaných 500 znaků; nejde o FK nebo seznam autorizovaných zařízení. Jednotka: text. |
| `source`; 38 | `String(50)`; nullable=false | text `health_connect` | Zdrojový štítek. Serverový textový default platí při vynechání; není ověření skutečného původu zařízení a není CHECK/enum. Jednotka: text. Při vynechání sloupce v SQL INSERT se deklaruje serverový default health_connect. Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |
| `created_at`; 39 | `DateTime(timezone=True)`; nullable=false | SQL výraz `now()` | Čas vytvoření řádku s výchozím SQL now() při insertu; není okamžik měření ani doložený čas přijetí v tomto běhu. Jednotka: časový okamžik. Při vynechání sloupce v SQL INSERT se deklaruje serverový default SQL now(). Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |
| `updated_at`; 40 | `DateTime(timezone=True)`; nullable=false | SQL výraz `now()` | Počáteční default now() při insertu. Migrace nevytváří trigger ani onupdate pro každý pozdější zápis; runtime jej může měnit výslovně. Jednotka: časový okamžik. Při vynechání sloupce v SQL INSERT se deklaruje serverový default SQL now(). Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |

| Druh | Jméno deklarované v kódu | Vlastní sloupce | Reference / vlastnost | Řádek |
|---|---|---|---|---|
| FOREIGN KEY | neuvedeno (bezejmenná deklarace) | `user_id` | `users.id`; ON DELETE CASCADE | 41 |
| PRIMARY KEY | neuvedeno (bezejmenná deklarace) | `id` | samostatné omezení | 42 |
| UNIQUE | `uq_health_connect_daily_user_date` | `user_id,date` | samostatné omezení | 43 |
| INDEX | `ix_health_connect_daily_user_date` | `user_id,date` | unique argument není předán; zde není deklarován unikátní index | 45 |

| Modulová deklarace | Hodnota | Význam | Řádek |
|---|---|---|---|
| `revision` (revision_metadata) | `0007` | ID této revize řetězce. | 10 |
| `down_revision` (revision_metadata) | `0006` | Bezprostřední předchůdce; nejde o příkaz okamžitého návratu. | 11 |
| `branch_labels` (revision_metadata) | `None` | None: modul nedeklaruje větev. | 12 |
| `depends_on` (revision_metadata) | `None` | None: modul nepřidává samostatnou závislost mimo down_revision. | 13 |
| `op` (import_namespace) | `from alembic import op` | Jmenný prostor Alembic operací přes jeho vnější kontext. | 7 |
| `sa` (import_namespace) | `import sqlalchemy as sa` | SQLAlchemy deklarace typů, sloupců a omezení; není vlastní nová funkce. | 8 |

### 0008 · health_connect_hr_readings

**Současný model a writer:** `HealthConnectHRReading`. routers/health_connect.py::save_hr_batch používá dedup_hr_points a ON CONFLICT DO NOTHING pro user_id/timestamp.

**Rozdíl dnešního stavu:** UNIQUE neobsahuje source. Samotné DateTime ani UNIQUE nezaokrouhluje čas na minuty; normalizace vstupu patří runtime schématu/helperům.

| Sloupec; zdrojový řádek | Typ / NULL | Deklarovaný server default | Význam a jednotka |
|---|---|---|---|
| `id`; 19 | `Integer`; nullable=false | není deklarován | Identifikátor jednoho řádku. PRIMARY KEY je deklarována samostatně; Column zde nedává explicitní server_default ani autoincrement argument. SQLAlchemy Column má implicitní autoincrement=auto; u jediného Integer PK se bez jiného generátoru uplatňuje automatická generace podle dialektu. To není explicitně zapsaný server_default ani doklad konkrétní sekvence. Jednotka: identifikátor. NULL není přípustná uložená hodnota PK. Vynechání id se nesmí zaměnit za chybějící doménový default: implicitní autoincrement=auto dovoluje generování integer PK podle dialektu. Přesné SQL a konkrétní DB nebyly spuštěny. |
| `user_id`; 20 | `Integer`; nullable=false | není deklarován | Vlastník řádku, samostatná FK vede na users.id s ON DELETE CASCADE. To není samo API autentizace ani filtr dotazu. Jednotka: identifikátor účtu. |
| `timestamp`; 21 | `DateTime(timezone=True)`; nullable=false | není deklarován | Okamžik vzorku nebo výpočtového bodu jako DateTime(timezone=True). DDL neurčuje interval vzorkování ani zaokrouhlení. Jednotka: časový okamžik. |
| `heart_rate`; 22 | `Integer`; nullable=false | není deklarován | Srdeční tep jednoho časového vzorku; v HC je povinný, v Garmin RT může chybět. Jednotka: tepů/min v doménovém významu. |
| `source`; 23 | `String(100)`; nullable=true | není deklarován | Volitelný zdrojový štítek String(100), bez explicitního serverového defaultu. Vynechaný zdroj není doplněn textovým štítkem touto migrací; NULL je povolené. Není to ověření původu ani CHECK/enum. Jednotka: text. |
| `created_at`; 24 | `DateTime(timezone=True)`; nullable=false | SQL výraz `now()` | Čas vytvoření řádku s výchozím SQL now() při insertu; není okamžik měření ani doložený čas přijetí v tomto běhu. Jednotka: časový okamžik. Při vynechání sloupce v SQL INSERT se deklaruje serverový default SQL now(). Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |

| Druh | Jméno deklarované v kódu | Vlastní sloupce | Reference / vlastnost | Řádek |
|---|---|---|---|---|
| FOREIGN KEY | neuvedeno (bezejmenná deklarace) | `user_id` | `users.id`; ON DELETE CASCADE | 25 |
| PRIMARY KEY | neuvedeno (bezejmenná deklarace) | `id` | samostatné omezení | 26 |
| UNIQUE | `uq_hc_hr_user_timestamp` | `user_id,timestamp` | samostatné omezení | 27 |
| INDEX | `ix_hc_hr_user_timestamp` | `user_id,timestamp` | unique argument není předán; zde není deklarován unikátní index | 29 |

| Modulová deklarace | Hodnota | Význam | Řádek |
|---|---|---|---|
| `revision` (revision_metadata) | `0008` | ID této revize řetězce. | 10 |
| `down_revision` (revision_metadata) | `0007` | Bezprostřední předchůdce; nejde o příkaz okamžitého návratu. | 11 |
| `branch_labels` (revision_metadata) | `None` | None: modul nedeklaruje větev. | 12 |
| `depends_on` (revision_metadata) | `None` | None: modul nepřidává samostatnou závislost mimo down_revision. | 13 |
| `op` (import_namespace) | `from alembic import op` | Jmenný prostor Alembic operací přes jeho vnější kontext. | 7 |
| `sa` (import_namespace) | `import sqlalchemy as sa` | SQLAlchemy deklarace typů, sloupců a omezení; není vlastní nová funkce. | 8 |

### 0009 · garmin_realtime_readings

**Současný model a writer:** `GarminRealtimeReading`. routers/garmin_ciq.py::_upsert_realtime_rows dnes používá ON CONFLICT DO UPDATE user_id/timestamp a COALESCE čtyř metrik; _mirror_to_realtime tuto cestu sdílí.

**Rozdíl dnešního stavu:** Původní 0009 nedeklaruje UNIQUE user_id/timestamp. Pozdější 0063 provádí deduplikaci a nahrazuje tento index unikátním ux_garmin_rt_user_timestamp, přidává další dva indexy a watermark tabulku.

| Sloupec; zdrojový řádek | Typ / NULL | Deklarovaný server default | Význam a jednotka |
|---|---|---|---|
| `id`; 19 | `Integer`; nullable=false | není deklarován | Identifikátor jednoho řádku. PRIMARY KEY je deklarována samostatně; Column zde nedává explicitní server_default ani autoincrement argument. SQLAlchemy Column má implicitní autoincrement=auto; u jediného Integer PK se bez jiného generátoru uplatňuje automatická generace podle dialektu. To není explicitně zapsaný server_default ani doklad konkrétní sekvence. Jednotka: identifikátor. NULL není přípustná uložená hodnota PK. Vynechání id se nesmí zaměnit za chybějící doménový default: implicitní autoincrement=auto dovoluje generování integer PK podle dialektu. Přesné SQL a konkrétní DB nebyly spuštěny. |
| `user_id`; 20 | `Integer`; nullable=false | není deklarován | Vlastník řádku, samostatná FK vede na users.id s ON DELETE CASCADE. To není samo API autentizace ani filtr dotazu. Jednotka: identifikátor účtu. |
| `timestamp`; 21 | `DateTime(timezone=True)`; nullable=false | není deklarován | Okamžik vzorku nebo výpočtového bodu jako DateTime(timezone=True). DDL neurčuje interval vzorkování ani zaokrouhlení. Jednotka: časový okamžik. |
| `heart_rate`; 22 | `Integer`; nullable=true | není deklarován | Srdeční tep jednoho časového vzorku; v HC je povinný, v Garmin RT může chybět. Jednotka: tepů/min v doménovém významu. |
| `body_battery`; 23 | `Integer`; nullable=true | není deklarován | Okamžitá hodnota skóre Body Battery; není denní minimum ani maximum. Jednotka: skóre zdroje. |
| `stress`; 24 | `Integer`; nullable=true | není deklarován | Okamžitý stresový údaj vzorku; způsob agregace do dne je oddělený. Jednotka: skóre zdroje. |
| `steps`; 25 | `Integer`; nullable=true | není deklarován | Počet kroků dodaný zdrojem; NULL znamená chybějící hodnotu, ne automaticky 0. Původní DDL nemá kontrolu nezápornosti. Jednotka: počet kroků. |
| `source`; 26 | `String(length=50)`; nullable=false | text `garmin_ciq` | Zdrojový štítek. Serverový textový default platí při vynechání; není ověření skutečného původu zařízení a není CHECK/enum. Jednotka: text. Při vynechání sloupce v SQL INSERT se deklaruje serverový default garmin_ciq. Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |
| `created_at`; 27 | `DateTime(timezone=True)`; nullable=false | SQL výraz `now()` | Čas vytvoření řádku s výchozím SQL now() při insertu; není okamžik měření ani doložený čas přijetí v tomto běhu. Jednotka: časový okamžik. Při vynechání sloupce v SQL INSERT se deklaruje serverový default SQL now(). Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |

| Druh | Jméno deklarované v kódu | Vlastní sloupce | Reference / vlastnost | Řádek |
|---|---|---|---|---|
| FOREIGN KEY | neuvedeno (bezejmenná deklarace) | `user_id` | `users.id`; ON DELETE CASCADE | 28 |
| PRIMARY KEY | neuvedeno (bezejmenná deklarace) | `id` | samostatné omezení | 29 |
| INDEX | `ix_garmin_rt_user_timestamp` | `user_id,timestamp` | unique argument není předán; zde není deklarován unikátní index | 31 |

| Modulová deklarace | Hodnota | Význam | Řádek |
|---|---|---|---|
| `revision` (revision_metadata) | `0009` | ID této revize řetězce. | 10 |
| `down_revision` (revision_metadata) | `0008` | Bezprostřední předchůdce; nejde o příkaz okamžitého návratu. | 11 |
| `branch_labels` (revision_metadata) | `None` | None: modul nedeklaruje větev. | 12 |
| `depends_on` (revision_metadata) | `None` | None: modul nepřidává samostatnou závislost mimo down_revision. | 13 |
| `op` (import_namespace) | `from alembic import op` | Jmenný prostor Alembic operací přes jeho vnější kontext. | 7 |
| `sa` (import_namespace) | `import sqlalchemy as sa` | SQLAlchemy deklarace typů, sloupců a omezení; není vlastní nová funkce. | 8 |

### 0010 · iob_timeline

**Současný model a writer:** `IOBTimeline`. services/iob_service.py::recalculate_iob_timeline maže vybrané uživatelské okno, sestaví body a commitne je; routers/iob.py::get_iob_timeline čte podle uživatele a času.

**Rozdíl dnešního stavu:** Současný model neuvádí __table_args__ s původním UNIQUE/indexem, ale jejich deklarace v 0010 zůstává. Samotné 0010 nepočítá IOB ani nevytváří body nebo párování CGM.

| Sloupec; zdrojový řádek | Typ / NULL | Deklarovaný server default | Význam a jednotka |
|---|---|---|---|
| `id`; 19 | `Integer`; nullable=false | není deklarován | Identifikátor jednoho řádku. PRIMARY KEY je deklarována samostatně; Column zde nedává explicitní server_default ani autoincrement argument. SQLAlchemy Column má implicitní autoincrement=auto; u jediného Integer PK se bez jiného generátoru uplatňuje automatická generace podle dialektu. To není explicitně zapsaný server_default ani doklad konkrétní sekvence. Jednotka: identifikátor. NULL není přípustná uložená hodnota PK. Vynechání id se nesmí zaměnit za chybějící doménový default: implicitní autoincrement=auto dovoluje generování integer PK podle dialektu. Přesné SQL a konkrétní DB nebyly spuštěny. |
| `user_id`; 20 | `Integer`; nullable=false | není deklarován | Vlastník řádku, samostatná FK vede na users.id s ON DELETE CASCADE. To není samo API autentizace ani filtr dotazu. Jednotka: identifikátor účtu. |
| `timestamp`; 21 | `DateTime(timezone=True)`; nullable=false | není deklarován | Okamžik vzorku nebo výpočtového bodu jako DateTime(timezone=True). DDL neurčuje interval vzorkování ani zaokrouhlení. Jednotka: časový okamžik. |
| `iob_value`; 22 | `Float`; nullable=false | není deklarován | Uložený odhad aktivního inzulinu z odděleného runtime výpočtu. Povinný Float nemá zde CHECK nezápornosti ani klinické validace. Jednotka: U v doménovém kontextu IOB. |
| `cgm_value`; 23 | `Float`; nullable=true | není deklarován | Volitelná glykémie přiřazená runtime ke stejnému bodu. Aktuální writer přebírá GlucoseReading.value, jehož model uvádí mmol/L. Jednotka: mmol/L v současném writer kontextu. |
| `active_doses`; 24 | `Integer`; nullable=true | není deklarován | Volitelný počet aktivních dávek dodaný runtime výpočtem, nikoli jejich seznam nebo databázový COUNT této migrace. Jednotka: počet. |
| `calculation_basis`; 25 | `String(length=20)`; nullable=false | text `pen_scan` | Textový popis základu výpočtu s defaultem pen_scan; DDL má String(20), nikoli enum nebo trigger přepočtu po skenu. Jednotka: text. Při vynechání sloupce v SQL INSERT se deklaruje serverový default pen_scan. Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |
| `created_at`; 26 | `DateTime(timezone=True)`; nullable=false | SQL výraz `now()` | Čas vytvoření řádku s výchozím SQL now() při insertu; není okamžik měření ani doložený čas přijetí v tomto běhu. Jednotka: časový okamžik. Při vynechání sloupce v SQL INSERT se deklaruje serverový default SQL now(). Explicitní SQL NULL je odlišný vstup a tento sloupec má nullable=False; default není obecná náhrada každého aplikačního None. |

| Druh | Jméno deklarované v kódu | Vlastní sloupce | Reference / vlastnost | Řádek |
|---|---|---|---|---|
| FOREIGN KEY | neuvedeno (bezejmenná deklarace) | `user_id` | `users.id`; ON DELETE CASCADE | 27 |
| PRIMARY KEY | neuvedeno (bezejmenná deklarace) | `id` | samostatné omezení | 28 |
| UNIQUE | `uq_iob_user_timestamp` | `user_id,timestamp` | samostatné omezení | 29 |
| INDEX | `ix_iob_user_timestamp` | `user_id,timestamp` | unique argument není předán; zde není deklarován unikátní index | 31 |

| Modulová deklarace | Hodnota | Význam | Řádek |
|---|---|---|---|
| `revision` (revision_metadata) | `0010` | ID této revize řetězce. | 10 |
| `down_revision` (revision_metadata) | `0009` | Bezprostřední předchůdce; nejde o příkaz okamžitého návratu. | 11 |
| `branch_labels` (revision_metadata) | `None` | None: modul nedeklaruje větev. | 12 |
| `depends_on` (revision_metadata) | `None` | None: modul nepřidává samostatnou závislost mimo down_revision. | 13 |
| `op` (import_namespace) | `from alembic import op` | Jmenný prostor Alembic operací přes jeho vnější kontext. | 7 |
| `sa` (import_namespace) | `import sqlalchemy as sa` | SQLAlchemy deklarace typů, sloupců a omezení; není vlastní nová funkce. | 8 |

<a id="neprovedene-scenare"></a>

## Neprovedené scénáře

Všechny vstupy jsou syntetické a všechny výsledky jsou ruční očekávání **NOT_EXECUTED**. Popisují předpokládanou revizní fázi, ne skutečnou databázi.

### CASE-MIG0006-0010-01

**Vstup:** Platný Alembic kontext po 0005, users existuje a garmin_daily_data chybí.

**Očekávání:** Deklaruje tabulku 20 sloupců, FK/PK a UNIQUE(user_id,date); žádný samostatný create_index, žádné řádky měření.

**Vazba:** `SYMBOL-4bdcafa7c8d78ba0`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-02

**Vstup:** Dva validní řádky téhož uživatele a dne, jen jiný source; posuzuje se schéma právě po 0006.

**Očekávání:** uq_garmin_daily_user_date neobsahuje source a takovou shodu kombinace nepovoluje. Nejde o oddělený denní řádek podle každého zdroje.

**Vazba:** `SYMBOL-4bdcafa7c8d78ba0`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-03

**Vstup:** steps je NULL a v jiném syntetickém souhrnu 0.

**Očekávání:** Obě hodnoty může nullable Integer uchovat různě; migrace NULL nepřepočítá na 0 a nevyplní ostatní metriky.

**Vazba:** `SYMBOL-4bdcafa7c8d78ba0`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-04

**Vstup:** Tabulka obsahuje syntetické denní souhrny a downgrade této revize je vybrán ve správném řetězci.

**Očekávání:** drop_table odstraňuje celou tabulku, její řádky a omezení; opětovný upgrade ztracené souhrny sám nevrátí.

**Vazba:** `SYMBOL-2627fe3048d47471`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-05

**Vstup:** Prázdný cílový stav po 0006 a dostupná users.

**Očekávání:** Vytvoří 16 sloupců, PK/FK, UNIQUE uživatel/den a potom pojmenovaný index téhož páru; nejsou to dva různé požadavky jedinečnosti.

**Vazba:** `SYMBOL-e02e5e67872af813`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-06

**Vstup:** Explicitní SQL insert vynechá source a updated_at.

**Očekávání:** Deklarované server defaulty jsou health_connect a SQL now(); neznamená to nový pozdější onupdate trigger.

**Vazba:** `SYMBOL-e02e5e67872af813`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-07

**Vstup:** Současný writer posílá stejný den s nullable metrikou None.

**Očekávání:** Čtený save_daily má vlastní ON CONFLICT DO UPDATE a COALESCE; tato merge logika není tělem migrace 0007 ani DDL defaultem.

**Vazba:** `SYMBOL-e02e5e67872af813`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-08

**Vstup:** Pojmenovaný ix_health_connect_daily_user_date chybí, ale tabulka je přítomná.

**Očekávání:** Bez guardu může první drop_index selhat; metoda sama chybu nepolkne a nedokládá provedení následného drop_table.

**Vazba:** `SYMBOL-17030e209926f435`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-09

**Vstup:** Validní řádky se stejným user_id a timestamp, ale dvěma source.

**Očekávání:** uq_hc_hr_user_timestamp nepovolí dvě řádky shodné kombinace jen kvůli odlišnému source.

**Vazba:** `SYMBOL-b6369caeba2d2f94`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-10

**Vstup:** Časy 00:00:01 a 00:00:02 mají téhož uživatele.

**Očekávání:** DDL DateTime ani UNIQUE sám neprovádí zaokrouhlení na minutu. Konkrétní runtime normalizace může oba vstupy upravit dříve.

**Vazba:** `SYMBOL-b6369caeba2d2f94`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-11

**Vstup:** Explicitní SQL hodnota heart_rate=NULL, ostatní povinné údaje platné.

**Očekávání:** Původní sloupec heart_rate má nullable=False. Povolené chybění source neznamená povolené chybění tepu.

**Vazba:** `SYMBOL-b6369caeba2d2f94`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-12

**Vstup:** Tabulka tepu a její původní pojmenovaný index existují.

**Očekávání:** Pořadí je drop_index potom drop_table; neexistuje export nebo rekonstrukce jednotlivých tepových bodů.

**Vazba:** `SYMBOL-bc57c6cdc08847fd`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-13

**Vstup:** Posuzuje se jen původní schéma po 0009; dva řádky mají různá id a stejný user_id/timestamp.

**Očekávání:** Tato revize deklaruje běžný index, nikoli UNIQUE této dvojice. Pozdější unikátnost z 0063 se zpětně nepřipisuje 0009.

**Vazba:** `SYMBOL-6aca6b970e65b953`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-14

**Vstup:** Aktuální model a writer jsou spuštěny proti hypotetickému starému schématu pouze po 0009.

**Očekávání:** Dnešní ON CONFLICT user_id/timestamp potřebuje pozdější unikátní arbiter; existence původního neunikátního indexu není totéž. Neprovádí se zde pokus o SQL.

**Vazba:** `SYMBOL-6aca6b970e65b953`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-15

**Vstup:** heart_rate, body_battery, stress a steps chybí.

**Očekávání:** Všechny čtyři metriky mají nullable=True; samotná tabulka dovoluje chybění, ale neprokazuje smysluplný nebo přijatý API payload.

**Vazba:** `SYMBOL-6aca6b970e65b953`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-16

**Vstup:** Přímo se zkouší původní downgrade proti hypotetickému schématu po 0063 bez správného průchodu pozdějších revizí.

**Očekávání:** Původní název indexu byl později nahrazen. Tento soubor nemá inspect guard ani vlastní opravu cizího stavu; nelze jej vydávat za bezpečný samostatný reset.

**Vazba:** `SYMBOL-04eed1eb6f6f479e`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-17

**Vstup:** Validní kontext po 0009; iob_timeline dosud není.

**Očekávání:** Vytvoří 8 sloupců, PK/FK, UNIQUE uživatel/čas a index. Nevybere dávky, nevypočte IOB ani nevloží jediný bod.

**Vazba:** `SYMBOL-f7ccf30cc53a3026`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-18

**Vstup:** iob_value=0.0 a cgm_value=NULL v jinak platném syntetickém bodu.

**Očekávání:** Povinný IOB může uchovat nulu, volitelné CGM může chybět; NULL CGM se migrací nestane nulovou glykémií.

**Vazba:** `SYMBOL-f7ccf30cc53a3026`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-19

**Vstup:** Stejný user_id/timestamp má calculation_basis pen_scan nebo manual.

**Očekávání:** UNIQUE neobsahuje calculation_basis, proto druhý základ výpočtu nevymezuje druhý jedinečný řádek v témže čase. DDL String(20) není enum.

**Vazba:** `SYMBOL-f7ccf30cc53a3026`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-20

**Vstup:** Tabulka obsahuje vypočtenou historii, index iob existuje.

**Očekávání:** Index se odstraní před tabulkou; uložená historie se ztratí. Budoucí runtime přepočet je jiný postup a není automatickou obnovou tohoto downgrade.

**Vazba:** `SYMBOL-390412662b3608b2`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-21

**Vstup:** Explicitní SQL insert pošle source=NULL místo vynechání sloupce.

**Očekávání:** NOT NULL je jiná podmínka než server default při vynechání. Z toho se bez čtení vazby ORM/payload nedělá tvrzení, jak se každé API None zapíše.

**Vazba:** `SYMBOL-4bdcafa7c8d78ba0`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-22

**Vstup:** Po insertu se časem změní metrika a nikdo výslovně nepošle updated_at.

**Očekávání:** Migrace obsahuje jen insert default now(), nikoli trigger pro automatickou aktualizaci při každém UPDATE. Současný writer mění čas zvlášť.

**Vazba:** `SYMBOL-e02e5e67872af813`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-23

**Vstup:** Tep -5 je hypoteticky předán přímo do správně typovaného DDL s platnou FK.

**Očekávání:** V tomto souboru není fyziologický CHECK. Toto je mez samotné deklarace, nikoli lékařské schválení hodnoty nebo popis průchodu API validací.

**Vazba:** `SYMBOL-b6369caeba2d2f94`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-24

**Vstup:** Dvě přímá zavolání upgrade nad týmž existujícím schématem.

**Očekávání:** Soubor nemá IF NOT EXISTS ani vlastní idempotentní guard. To, že Alembic podle verze nemusí upgrade znovu vybrat, není vlastnost samotného těla.

**Vazba:** `SYMBOL-6aca6b970e65b953`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-25

**Vstup:** Aktuální ORM metadata IOBTimeline se čtou bez migrační historie.

**Očekávání:** Chybí v něm deklarace původního UNIQUE/indexu z 0010; nelze proto z modelu samotného bezpečně vyvodit všechny objekty migrované databáze.

**Vazba:** `SYMBOL-f7ccf30cc53a3026`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-26

**Vstup:** users.id není v cílovém schématu dostupné.

**Očekávání:** FK předpokládá cílovou tabulku/sloupec. Samotná 0006 users nezakládá a nemá fallback, který by referenci vynechal.

**Vazba:** `SYMBOL-4bdcafa7c8d78ba0`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-27

**Vstup:** Na tabulku byla v hypotetickém novějším schématu přidána další závislost.

**Očekávání:** Původní downgrade vlastní závislosti neprohlíží ani neřeší obecný CASCADE celého drop_table; výsledek závisí na cílovém schématu a vnějším řetězci.

**Vazba:** `SYMBOL-17030e209926f435`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-28

**Vstup:** Jde o Alembic offline generování.

**Očekávání:** op deklarace mohou emitovat DDL do generovaného SQL; implicitní None při návratu funkce není potvrzení, že se připojila DB nebo vznikla tabulka.

**Vazba:** `SYMBOL-b6369caeba2d2f94`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-29

**Vstup:** Dvě aplikace používají čtený startup wrapper.

**Očekávání:** Main drží startup_migration_lock na samostatném spojení a vykonává synchronní upgrade v executoru. Vlastní 0009 zámek nepřebírá do svého těla; ruční cesta je odlišná.

**Vazba:** `SYMBOL-6aca6b970e65b953`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-30

**Vstup:** Předmět historického commitu zmiňuje lineární IOB s 270 minutami.

**Očekávání:** Je to historická zpráva. Dnešní schema 0010 neimplementuje tento vzorec a současný writer má vlastní platné parametry a volané výpočty.

**Vazba:** `SYMBOL-f7ccf30cc53a3026`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-31

**Vstup:** Id je Integer a samostatný PRIMARY KEY, bez server_default v Column.

**Očekávání:** Katalog rozlišuje PK a nepřítomný explicitní server_default/autoincrement. Nezapisuje sem slovo autoincrement jako deklarovaný server default.

**Vazba:** `SYMBOL-4bdcafa7c8d78ba0`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.

### CASE-MIG0006-0010-32

**Vstup:** Pozdější operace selže po již vykonaném kroku v online běhu.

**Očekávání:** Vlastní funkce nemá catch/rollback. Skutečná transakční účinnost se určuje vnějším Alembic/DB kontextem; tento dokument negarantuje částečný commit ani úplný rollback.

**Vazba:** `SYMBOL-390412662b3608b2`. **Hranice:** Předpokládaný stav je syntetický; nedokládá migraci aplikovanou na skutečnou instanci. **NOT_EXECUTED**.
