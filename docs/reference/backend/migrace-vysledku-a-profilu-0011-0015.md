# Reference migrací výsledků a profilu 0011–0015

[Technický tok](../../technika/migrace-reakci-jidel-reportu-lecby-a-profilu-0011-0015.md) · [Rozcestník referencí](../README.md)

Tato reference popisuje všech deset vlastních funkcí. Parametry jsou uvedeny i tam, kde nejsou žádné. Pole schématu, importované namespace a revizní metadata se nepočítají jako nové funkce. Veškeré níže uvedené scénáře jsou **NOT_EXECUTED**. Nebyla otevřena skutečná DB, spuštěn upgrade/downgrade ani aplikace.

## Zdrojové otisky

| Soubor | Řádků | SHA-256 |
|---|---:|---|
| `backend/migrations/versions/0011_meal_responses.py` | 57 | `5ac1c2c7001c485e75c633ffd86a5fdc23cbdd3c08bf691268c4d191c5aff0a0` |
| `backend/migrations/versions/0012_isf_estimates.py` | 37 | `ceddcff2b1c674a3831312c0b9fafb26704510b2e1c83e86253c89b3a1bd4404` |
| `backend/migrations/versions/0013_report_tokens.py` | 34 | `457236eb9bddc719bb7fc899dba799a7cdac6df2c25664e8c02d895ccfb15c88` |
| `backend/migrations/versions/0014_rescue_events.py` | 44 | `3b8fa54ece2aa9a6e7cbe52095d1223c0a5427acc10d32cc7b069898f4378563` |
| `backend/migrations/versions/0015_user_profiles.py` | 45 | `b0f586060767f0dbeaa7998d6daa0584e3be2c934f0c82ab41ee47dbaa4ec536` |

Úplné primární zdroje mají 217 řádků. Současný podpůrný model je od původní migrace oddělený; ne všechny dnešní sloupce vytvořil tento řetězec. Původní raw ID a jejich rozsahy jsou zachované.

<a id="symbol-2bce5db01a30ab87"></a>
## 0011 — upgrade: Reakce CGM na jídlo a podezření na chybějící bolus

**ID:** `SYMBOL-2bce5db01a30ab87` · **Soubor:** `backend/migrations/versions/0011_meal_responses.py` · **Rozsah:** 16–52 · **SHA-256:** `5ac1c2c7001c485e75c633ffd86a5fdc23cbdd3c08bf691268c4d191c5aff0a0`

```python
def upgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Zavede dvě úložiště odvozených výsledků: reakci CGM na konkrétní jídlo a podezření na chybějící bolus. Nevyhodnocuje jídla ani nepodává inzulin.

### Vstupy a jejich význam

Bez formálních parametrů. Alembic předá aktivní op kontext a cílové schéma po 0010; potřebné jsou users.id a meal_events.id. Hodnoty CGM ani dávky se do této funkce nepředávají.

### Výstup

Při úspěchu implicitně None; výsledkem online provedení jsou meal_responses a missed_bolus_events se dvěma indexy a omezeními. Offline kontext může jen vytvořit SQL.

### Algoritmus a větve

Nejprve create_table meal_responses s 11 sloupci, FK na uživatele a jídlo, PK a UNIQUE(user_id,meal_event_id), potom index těchto dvou sloupců. Stejně založí missed_bolus_events s 8 sloupci, samostatným UNIQUE a indexem user_id,timestamp. Neobsahuje podmínky, SELECT ani backfill.

### Možné účinky při volání

Při online volání může měnit databázové schéma a získat DDL zámky; pouze deklaruje budoucí CASCADE vazby. Defaulty is_clean=true, confirmed=false a calculated_at=now() se uplatňují při budoucích insertech bez hodnoty, nejsou právě spočítaným výsledkem.

### Chyby a meze

Existující tabulka/index, chybějící závislá tabulka nebo oprávnění mohou skončit výjimkou z Alembic/DB; bez místního catch nebo opravné větve. UNIQUE neodděluje uživatele autorizací a samostatné FK nezajišťují shodu vlastníka jídla. Žádný CHECK pro závažnost či rozsah CGM. True u is_clean není potvrzení klinické kvality.

### Skuteční volající a souvislosti

Alembic context.run_migrations vybere tuto revizi mezi 0010 a 0012. Dnešní run_daily_meal_calculations používá pg_insert obou modelů s ON CONFLICT na stejných dvojicích klíčů; aktualizace missed bolus nepřepisuje confirmed. Statistiky spouštějí přepočet přes background task; nejde o přímé volání upgrade.

### Čas a souběh

Synchronní čtyři op kroky v pořadí zdroje, žádný await, vlastní zámek, guard opakování nebo retry. Transakční kontext patří Alembic env; startup lock chrání jen spolupracující starty serveru. UNIQUE je podklad pro dnešní upsert, nikoli obecná idempotence opakovaného DDL.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

<a id="symbol-f309499807a6ecf0"></a>
## 0011 — downgrade: Reakce CGM na jídlo a podezření na chybějící bolus

**ID:** `SYMBOL-f309499807a6ecf0` · **Soubor:** `backend/migrations/versions/0011_meal_responses.py` · **Rozsah:** 55–57 · **SHA-256:** `5ac1c2c7001c485e75c633ffd86a5fdc23cbdd3c08bf691268c4d191c5aff0a0`

```python
def downgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Vrátí schématickou změnu revize 0011 směrem dolů. Odstraní nejprve missed_bolus_events, potom meal_responses.

### Vstupy a jejich význam

Žádné formální parametry; implicitně Alembic op kontext. Schéma revize 0011 po případném návratu pozdějších revizí; obě tabulky musí být v očekávaném stavu.

### Výstup

Při dokončení implicitně None; online výsledkem může být odstranění DDL objektů. Offline může pouze emitovat příkazy. Nevrací obnovená data.

### Algoritmus a větve

Odstraní nejprve missed_bolus_events, potom meal_responses. Ve zdroji nejsou další větve, existence guard, archivace nebo čtení řádků.

### Možné účinky při volání

Obě tabulky včetně uložených odvozených výsledků a uživatelského confirmed mohou zmizet. Může získat DDL zámky; žádné aplikační requesty, notifikace ani skutečné léčení neprovádí.

### Chyby a meze

Neobsahuje explicitní drop_index; zánik indexů a omezení souvisejících s tabulkou zajišťuje cílové DDL. Ani nový přepočet není záruka obnovy původního potvrzení. Chyby DB/Alembic se bez místního catch propagují. Návrat struktury a obnova obsahu jsou různé operace.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0011; žádný přímý router nebo writer tuto downgrade funkci běžně nevolá. Současné ORM objekty nad odstraněnou tabulkou by bez koordinované verze přestaly fungovat.

### Čas a souběh

Synchronní pořadí op kroků přesně podle zdroje; bez await, místního zámku, retry nebo idempotence. Cizí závislosti a pořadí revizí musí řešit migrační prostředí; úspěch a rollback závisejí na cílové transakci/dialektu. Data odstraněná úspěšným drop nejsou obnovena dalším upgrade.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

<a id="symbol-4d1180cef3f3b97b"></a>
## 0012 — upgrade: Denní snímky ISF

**ID:** `SYMBOL-4d1180cef3f3b97b` · **Soubor:** `backend/migrations/versions/0012_isf_estimates.py` · **Rozsah:** 16–33 · **SHA-256:** `ceddcff2b1c674a3831312c0b9fafb26704510b2e1c83e86253c89b3a1bd4404`

```python
def upgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Založí isf_estimates pro snímky odhadu citlivosti na inzulin podle uživatele, data a bloku dne. Sama citlivost nepočítá ani nedoporučuje dávku.

### Vstupy a jejich význam

Bez formálních parametrů; implicitní vstup je Alembic op kontext po 0011, existující users.id a právo vytvořit tabulku/index. Žádné korekce, pacientské časy ani jednotky se nepředávají argumentem.

### Výstup

Implicitně None při úspěchu; online vznikne tabulka o 10 sloupcích a index user_id,date. Offline emitování SQL není záznam skutečně provedené migrace.

### Algoritmus a větve

Vytvoří isf_estimates s povinným datum/blok/hodnota/confidence/sample_count, dvěma nullable průměry a calculated_at=now(). Přidá FK users CASCADE, PK id a UNIQUE(user_id,date,time_block), potom index user_id,date. Žádná smyčka, validace klinických vstupů ani plnění historických hodnot.

### Možné účinky při volání

Online DDL může změnit schéma a blokovat jiné operace. Vzniknou pravidla pro budoucí řádky, nikoli aktuální odhady. Default now() se týká budoucího času výpočtu, ne timestampu nyní měřeného pacienta.

### Chyby a meze

Chyba DDL se propaguje; chybí existence guard a catch. String(20)/String(10) nepředepisují povolené bloky ani confidence enum; Integer sample_count nemá CHECK nezápornosti. Float neprokazuje přesnost, použitelnost ani osobní léčebnou hodnotu. Denní snímky nelze bez dalšího sčítat.

### Skuteční volající a souvislosti

Alembic z řetězce 0011→0012→0013. Dnešní calculate_isf_from_corrections upsertuje ISFEstimate podle user/date/block a obnovuje calculated_at; čte samostatné ISFKorekce zavedené až 0090. Model výslovně odděluje snímky pro historii/report od jedinečných korekcí.

### Čas a souběh

Synchronní create_table a až poté create_index; bez místního await, časovače, reentry ochrany nebo retry. Datový den dnes vzniká ve writeru v místní zóně, ale migrace ukládá pouze Date a tuto zónu nezjišťuje. Online transakce závisí na env/dialektu.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

<a id="symbol-f4e7991f7c72ea13"></a>
## 0012 — downgrade: Denní snímky ISF

**ID:** `SYMBOL-f4e7991f7c72ea13` · **Soubor:** `backend/migrations/versions/0012_isf_estimates.py` · **Rozsah:** 36–37 · **SHA-256:** `ceddcff2b1c674a3831312c0b9fafb26704510b2e1c83e86253c89b3a1bd4404`

```python
def downgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Vrátí schématickou změnu revize 0012 směrem dolů. Odstraní tabulku isf_estimates jediným drop_table.

### Vstupy a jejich význam

Žádné formální parametry; implicitně Alembic op kontext. Očekávané schéma revize 0012 po návratu novějších revizí; existující tabulka isf_estimates.

### Výstup

Při dokončení implicitně None; online výsledkem může být odstranění DDL objektů. Offline může pouze emitovat příkazy. Nevrací obnovená data.

### Algoritmus a větve

Odstraní tabulku isf_estimates jediným drop_table. Ve zdroji nejsou další větve, existence guard, archivace nebo čtení řádků.

### Možné účinky při volání

Zaniknout mohou všechny historické snímky ISF v tabulce. Může získat DDL zámky; žádné aplikační requesty, notifikace ani skutečné léčení neprovádí.

### Chyby a meze

Neodstraňuje jednotlivě ix_isf_user_date a nic nearchivuje. Nejde o obnovu starých snímků ani o zrušení dnešní samostatné klinické logiky ISFKorekce. Chyby DB/Alembic se bez místního catch propagují. Návrat struktury a obnova obsahu jsou různé operace.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0012; žádný přímý router nebo writer tuto downgrade funkci běžně nevolá. Současné ORM objekty nad odstraněnou tabulkou by bez koordinované verze přestaly fungovat.

### Čas a souběh

Synchronní pořadí op kroků přesně podle zdroje; bez await, místního zámku, retry nebo idempotence. Cizí závislosti a pořadí revizí musí řešit migrační prostředí; úspěch a rollback závisejí na cílové transakci/dialektu. Data odstraněná úspěšným drop nejsou obnovena dalším upgrade.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

<a id="symbol-deb365ff19f2f73c"></a>
## 0013 — upgrade: Původní tokeny zpráv

**ID:** `SYMBOL-deb365ff19f2f73c` · **Soubor:** `backend/migrations/versions/0013_report_tokens.py` · **Rozsah:** 16–30 · **SHA-256:** `457236eb9bddc719bb7fc899dba799a7cdac6df2c25664e8c02d895ccfb15c88`

```python
def upgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Připraví původní úložiště dočasných odkazů na zprávu pro lékaře. DDL nevydává token, nestaví PDF a neotevírá veřejný report.

### Vstupy a jejich význam

Bez formálních parametrů; op kontext pro revizi po 0012, existující users.id a vhodné cílové schéma. Skutečné tokeny, hesla či URL nejsou vstupem migrace.

### Výstup

Implicitně None; online tabulka report_tokens se 7 sloupci a dvěma výslovně vytvořenými indexy. Výstup neobsahuje bearer token ani PDF.

### Algoritmus a větve

Vytvoří id, původní povinný a inline unique token String(64), user_id, period_days, expires_at, created_at s now() a pdf_cached s false. Deklaruje FK CASCADE a PK, potom zvlášť index token a index expires_at. Expires_at nemá serverový default ani výpočet TTL.

### Možné účinky při volání

Online vytvoření tabulky, UNIQUE a indexů může získat DDL zámky a změnit cílové schéma. False je jen výchozí příznak budoucího řádku; nemění soubory PDF a nic nemaže podle expirace.

### Chyby a meze

Existence objektů či nepovolené DDL mohou vyvolat nezachycenou chybu. Inline UNIQUE nemá deklarované jméno a je jiným objektem než výslovný ix_report_tokens_token. Nejde o kontrolu časové platnosti nebo oprávnění. Současný model po pozdějších migracích drží hash a nullable legacy token, proto nelze tuto historickou tabulku zaměnit za dnešní úplné schéma.

### Skuteční volající a souvislosti

Alembic mezi 0012 a 0014. Dnešní export_report.generate_report vytváří secrets token, ukládá token_hash a expires podle settings TTL a po commitu vrací odkaz. report_html._validate_token hledá hash, expires_at>now a revoked_at IS NULL. Tato aplikační pravidla nejsou obsahem 0013.

### Čas a souběh

Synchronní create_table, index token, index expires_at v tomto pořadí. Bez await, souborového cleanup, periodického úklidu a místního retry. Dnešní expiraci posuzuje request podle hodin serveru; migrace neposouvá ani sama nevyhodnocuje čas.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

<a id="symbol-c83b25b2ca56ef03"></a>
## 0013 — downgrade: Původní tokeny zpráv

**ID:** `SYMBOL-c83b25b2ca56ef03` · **Soubor:** `backend/migrations/versions/0013_report_tokens.py` · **Rozsah:** 33–34 · **SHA-256:** `457236eb9bddc719bb7fc899dba799a7cdac6df2c25664e8c02d895ccfb15c88`

```python
def downgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Vrátí schématickou změnu revize 0013 směrem dolů. Odstraní report_tokens jediným drop_table.

### Vstupy a jejich význam

Žádné formální parametry; implicitně Alembic op kontext. Očekávané schéma revize 0013 po návratu pozdějších úprav; existující report_tokens.

### Výstup

Při dokončení implicitně None; online výsledkem může být odstranění DDL objektů. Offline může pouze emitovat příkazy. Nevrací obnovená data.

### Algoritmus a větve

Odstraní report_tokens jediným drop_table. Ve zdroji nejsou další větve, existence guard, archivace nebo čtení řádků.

### Možné účinky při volání

Odstranit se mohou údaje tokenů, nikoli již stažené kopie zpráv nebo soubory na jiných systémech. Může získat DDL zámky; žádné aplikační requesty, notifikace ani skutečné léčení neprovádí.

### Chyby a meze

Neobsahuje samostatný filesystem cleanup nebo individuální revokaci. Neopravuje dnešní hashové sloupce, které při správném downgrade pořadí řeší následnické revize. Chyby DB/Alembic se bez místního catch propagují. Návrat struktury a obnova obsahu jsou různé operace.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0013; žádný přímý router nebo writer tuto downgrade funkci běžně nevolá. Současné ORM objekty nad odstraněnou tabulkou by bez koordinované verze přestaly fungovat.

### Čas a souběh

Synchronní pořadí op kroků přesně podle zdroje; bez await, místního zámku, retry nebo idempotence. Cizí závislosti a pořadí revizí musí řešit migrační prostředí; úspěch a rollback závisejí na cílové transakci/dialektu. Data odstraněná úspěšným drop nejsou obnovena dalším upgrade.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

<a id="symbol-18f651c5a6420c59"></a>
## 0014 — upgrade: Původní evidence léčby hypoglykémie

**ID:** `SYMBOL-18f651c5a6420c59` · **Soubor:** `backend/migrations/versions/0014_rescue_events.py` · **Rozsah:** 20–39 · **SHA-256:** `3b8fa54ece2aa9a6e7cbe52095d1223c0a5427acc10d32cc7b069898f4378563`

```python
def upgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Založí prvotní evidenci zapsané léčby hypoglykémie v rescue_events. Záznam množství a logického párování není automatické potvrzení skutečně provedené nebo vhodné léčby.

### Vstupy a jejich význam

Žádné formální parametry. Implicitní op kontext po 0013 a existující users.id. Pseudojednotka, množství, poznámka ani pacientský soubor se do funkce nevkládají.

### Výstup

Implicitně None; online tabulka rescue_events s 8 sloupci a indexem user_id,timestamp. Nevznikne žádný léčebný záznam nebo převod na gramy.

### Algoritmus a větve

Vytvoří povinné id,user_id,timestamp a created_at s now(), nullable unit_type String(20), amount Numeric(4,1), note String(200), hypo_event_id Integer. Přidá FK jen na users a PK id. Poté založí ix_rescue_events_user_timestamp. Žádný backfill, lookup hypo ani výpočet sacharidů.

### Možné účinky při volání

Online DDL může změnit schéma a uzamknout jeho objekty. CASCADE na users upravuje budoucí referenční chování; hypo_event_id zůstává logické číslo bez FK. Funkce nepíše poznámky ani nevyvolává notifikace.

### Chyby a meze

DDL chyby se propagují, bez existence guard. Numeric(4,1) omezuje deklarovanou přesnost, nikoli pozitivitu nebo bezpečné množství; žádný CHECK ani enum pro jednotku. Text hlavičky nikdy gramy je historický: dnešní model a writer po 0071 používají i carbs_grams a zdroj gramáže. Logický hypo ID může vyžadovat aplikační přepárování.

### Skuteční volající a souvislosti

Alembic mezi 0013 a 0015. Dnešní rescue.log_rescue načte katalog, určí gramový snapshot, zapíše RescueEvent a po commitu naplánuje návaznost. Dnešní model má další sync/idempotency/gramové sloupce. Původní 0014 je nevytváří.

### Čas a souběh

Synchronní create_table a následné create_index. Bez await, threadu, hodinového triggeru a zámku vlastního modulu. DateTime(timezone=True) je typ ukládání, ne zdroj aktuálního času události; ten dodává dnešní router. Opakovaný upgrade nemá vlastní idempotentní guard.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

<a id="symbol-da42cb94f69c307c"></a>
## 0014 — downgrade: Původní evidence léčby hypoglykémie

**ID:** `SYMBOL-da42cb94f69c307c` · **Soubor:** `backend/migrations/versions/0014_rescue_events.py` · **Rozsah:** 42–44 · **SHA-256:** `3b8fa54ece2aa9a6e7cbe52095d1223c0a5427acc10d32cc7b069898f4378563`

```python
def downgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Vrátí schématickou změnu revize 0014 směrem dolů. Nejdřív odstraní ix_rescue_events_user_timestamp s table_name=rescue_events, pak rescue_events.

### Vstupy a jejich význam

Žádné formální parametry; implicitně Alembic op kontext. Očekávaná tabulka a pojmenovaný index po návratu revizí nad 0014.

### Výstup

Při dokončení implicitně None; online výsledkem může být odstranění DDL objektů. Offline může pouze emitovat příkazy. Nevrací obnovená data.

### Algoritmus a větve

Nejdřív odstraní ix_rescue_events_user_timestamp s table_name=rescue_events, pak rescue_events. Ve zdroji nejsou další větve, existence guard, archivace nebo čtení řádků.

### Možné účinky při volání

Online může zaniknout index i celá historie léčby v rescue_events. Může získat DDL zámky; žádné aplikační requesty, notifikace ani skutečné léčení neprovádí.

### Chyby a meze

Nenavazuje žádný export, záloha ani přepočet historie. Chybějící index může přerušit běh ještě před drop_table. Opětovné vytvoření prázdné tabulky neobnoví léčebné záznamy. Chyby DB/Alembic se bez místního catch propagují. Návrat struktury a obnova obsahu jsou různé operace.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0014; žádný přímý router nebo writer tuto downgrade funkci běžně nevolá. Současné ORM objekty nad odstraněnou tabulkou by bez koordinované verze přestaly fungovat.

### Čas a souběh

Synchronní pořadí op kroků přesně podle zdroje; bez await, místního zámku, retry nebo idempotence. Cizí závislosti a pořadí revizí musí řešit migrační prostředí; úspěch a rollback závisejí na cílové transakci/dialektu. Data odstraněná úspěšným drop nejsou obnovena dalším upgrade.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

<a id="symbol-27072976466ecf5b"></a>
## 0015 — upgrade: Původní profil uživatele

**ID:** `SYMBOL-27072976466ecf5b` · **Soubor:** `backend/migrations/versions/0015_user_profiles.py` · **Rozsah:** 20–41 · **SHA-256:** `b0f586060767f0dbeaa7998d6daa0584e3be2c934f0c82ab41ee47dbaa4ec536`

```python
def upgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Založí původní tabulku jednoho profilu na uživatele pro tělesné údaje, cílové rozmezí a laboratorní hodnoty. Neprovádí dávkovací výpočet ani nevyžaduje vyplnění všech dobrovolných údajů.

### Vstupy a jejich význam

Bez formálních parametrů. Alembic op kontext po 0014 a users.id; hmotnost, datum narození ani vlastní cíle nejsou argumenty funkce.

### Výstup

Implicitně None. Online vznikne user_profiles se 13 sloupci a UNIQUE(user_id); migrace nevrací profil ani nevytváří řádek pro všechny uživatele.

### Algoritmus a větve

Jediné create_table deklaruje povinné id,user_id,created_at,updated_at a 9 nullable klinických/kontextových polí. target_low a target_high dostanou serverové literály 3.9 a 10.0 při vynechané hodnotě, časová razítka now(). Přidá FK users CASCADE, PK id a uq_user_profiles_user_id. Žádný samostatný index, backfill nebo CHECK.

### Možné účinky při volání

Online DDL mění schéma; řádky a jejich defaulty vzniknou až při následném insertu. Nullable explicitní SQL NULL není totéž co vynechaný sloupec s defaultem. updated_at má jen insert default, tento modul nevytváří on-update trigger.

### Chyby a meze

Chyby cílového DDL se nezachytávají. Hlavička všechny krom user_id nullable nesedí pro id a časová razítka; platí deklarace. DDL nekontroluje target_low<target_high, kladnou hmotnost ani data. Čísla 3.9/10.0 jsou programové glykemické defaulty v mmol/l podle současného profilu, nikoli osobní léčebné doporučení. Pozdější 0016 odstraní insulin_type.

### Skuteční volající a souvislosti

Alembic mezi 0014 a 0016. Dnešní profile.update_profile provádí partial update exclude_unset, případně vytvoří UserProfile, upraví updated_at a commitne. Dnešní model obsahuje další pole a už ne insulin_type; 0016.upgrade drop_column je zvlášť doložený následník.

### Čas a souběh

Synchronní jediné op.create_table, žádný await, mutex nebo vlastní opakovací guard. UNIQUE brání druhému profilu stejného user_id v DB, nikoli závodu dvou aplikačních upsertů bez odpovídající obsluhy. Čas now() určuje DB při budoucím insertu, opravy profilu dnes časují aplikační hodiny.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

<a id="symbol-d8ec4c5b32610802"></a>
## 0015 — downgrade: Původní profil uživatele

**ID:** `SYMBOL-d8ec4c5b32610802` · **Soubor:** `backend/migrations/versions/0015_user_profiles.py` · **Rozsah:** 44–45 · **SHA-256:** `b0f586060767f0dbeaa7998d6daa0584e3be2c934f0c82ab41ee47dbaa4ec536`

```python
def downgrade():
```

### Parametry a implicitní kontext

Formálních parametrů: **0**. Importované `op` určuje Alembic kontext, cílové spojení nebo offline emitování. Volající musí zvolit správnou revizní cestu a cílové schéma; nejde o argument s pacientskými daty. Návratový typ není anotován; při normálním konci je výsledkem Python `None`.

### Účel

Vrátí schématickou změnu revize 0015 směrem dolů. Odstraní user_profiles jediným drop_table.

### Vstupy a jejich význam

Žádné formální parametry; implicitně Alembic op kontext. Očekávané schéma revize 0015; v korektním řetězci už musí být vrácena 0016 a novější revize.

### Výstup

Při dokončení implicitně None; online výsledkem může být odstranění DDL objektů. Offline může pouze emitovat příkazy. Nevrací obnovená data.

### Algoritmus a větve

Odstraní user_profiles jediným drop_table. Ve zdroji nejsou další větve, existence guard, archivace nebo čtení řádků.

### Možné účinky při volání

Odstranit se mohou všechny profilové údaje v této tabulce. Může získat DDL zámky; žádné aplikační requesty, notifikace ani skutečné léčení neprovádí.

### Chyby a meze

Zpětné přidání insulin_type v 0016.downgrade vytvoří nullable sloupec, ne obnovu jeho dřívějších hodnot; downgrade 0015 poté tabulku celou zahodí. Neprovádí zálohu ani kontrolu pacientského souhlasu. Chyby DB/Alembic se bez místního catch propagují. Návrat struktury a obnova obsahu jsou různé operace.

### Skuteční volající a souvislosti

Alembic context.run_migrations při řízeném návratu přes 0015; žádný přímý router nebo writer tuto downgrade funkci běžně nevolá. Současné ORM objekty nad odstraněnou tabulkou by bez koordinované verze přestaly fungovat.

### Čas a souběh

Synchronní pořadí op kroků přesně podle zdroje; bez await, místního zámku, retry nebo idempotence. Cizí závislosti a pořadí revizí musí řešit migrační prostředí; úspěch a rollback závisejí na cílové transakci/dialektu. Data odstraněná úspěšným drop nejsou obnovena dalším upgrade.

**Hranice důkazu:** zdrojově ověřeno; runtime, SQL a DB **NOT_EXECUTED**. Související [ručně odvozené příklady](#neprovedene-priklady) nejsou provedenými testy.

## Úplný katalog 57 sloupců

`server_default` je oddělený od PK a případného automatického generování ID. V žádné níže uvedené deklaraci není explicitní argument `autoincrement`. Sloupec `id` má samostatný PrimaryKeyConstraint; to se nevydává za serverový default. `now()` je SQL výraz. Textové/číselné/bool defaulty jsou deklarované serverové literály. Explicitní SQL NULL není vynechaný sloupec.

### 0011 — meal_responses

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita uloženého odvozeného výsledku; samostatný PK. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. Nepředaný id se tím nesmí zaměnit za povinné ruční zadání: SQLAlchemy Column implicitně používá autoincrement=auto a tento jediný Integer PK může být generován podle dialektu. Nejde o explicitně deklarovaný server_default nebo ověřenou konkrétní DB sekvenci. | 19–19 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník výsledku; FK users.id. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. | 20–20 |
| `meal_event_id` / `Integer` | zakázáno / `žádný` | Jídlo, jehož reakci řádek popisuje; FK meal_events.id. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. | 21–21 |
| `baseline_cgm` / `Float` | povoleno / `žádný` | Výchozí CGM; dnešní writer ukládá minimum ve svém baseline okně. Jednotka: mmol/l. NULL je povolená absence; neznamená nulu ani ne. | 22–22 |
| `auc_value` / `Float` | povoleno / `žádný` | Plocha CGM nad baseline; dnešní writer integruje kladné rozdíly přes skutečné minuty a přerušuje velké mezery. Jednotka: mmol/l × min. NULL je povolená absence; neznamená nulu ani ne. | 23–23 |
| `peak_value` / `Float` | povoleno / `žádný` | Nejvyšší CGM v hodnoceném okně podle writeru. Jednotka: mmol/l. NULL je povolená absence; neznamená nulu ani ne. | 24–24 |
| `peak_time_min` / `Integer` | povoleno / `žádný` | Minuty mezi jídlem a prvním bodem vybraného maxima. Jednotka: min. NULL je povolená absence; neznamená nulu ani ne. | 25–25 |
| `cgm_coverage_pct` / `Float` | povoleno / `žádný` | Dnešní časové pokrytí okna; není automaticky poměr počtu bodů. Jednotka: % času. NULL je povolená absence; neznamená nulu ani ne. | 26–26 |
| `is_clean` / `Boolean` | zakázáno / `true (literal)` | Writerem vyhodnocená oddělenost jídelních relací; default je programová hodnota, ne garance správných dat. Jednotka: boolean. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 27–27 |
| `bolus_timing_min` / `Integer` | povoleno / `žádný` | Rozdíl času navázané rychlé dávky a jídla; záporné před jídlem, kladné po něm. Jednotka: min. NULL je povolená absence; neznamená nulu ani ne. | 28–28 |
| `calculated_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas vytvoření, při dnešním upsertu výslovně obnovovaný čas výpočtu. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 29–29 |

### 0011 — missed_bolus_events

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita odvozeného podezření; PK. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. Nepředaný id se tím nesmí zaměnit za povinné ruční zadání: SQLAlchemy Column implicitně používá autoincrement=auto a tento jediný Integer PK může být generován podle dialektu. Nejde o explicitně deklarovaný server_default nebo ověřenou konkrétní DB sekvenci. | 39–39 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník podezření; FK users.id. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. | 40–40 |
| `meal_event_id` / `Integer` | zakázáno / `žádný` | Odkaz na jídlo; FK meal_events.id. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. | 41–41 |
| `timestamp` / `DateTime(timezone=True)` | zakázáno / `žádný` | Čas jídla, který dnešní writer při podezření kopíruje do události. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. | 42–42 |
| `cgm_rise_mmol` / `Float` | zakázáno / `žádný` | Vzestup CGM vyhodnocený writerem; nerozhoduje sám DDL. Jednotka: mmol/l. SQL NULL není povolen podle této deklarace. | 43–43 |
| `severity` / `String(10)` | zakázáno / `žádný` | Slovní závažnost podle aplikace; délka řetězce nenahrazuje enum. Jednotka: kategorie bez DDL enum. SQL NULL není povolen podle této deklarace. | 44–44 |
| `confirmed` / `Boolean` | zakázáno / `false (literal)` | Příznak potvrzení; dnešní konfliktní update ho nepřepisuje. Jednotka: boolean. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 45–45 |
| `calculated_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas vložení nebo výslovně obnoveného výpočtu. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 46–46 |

### 0012 — isf_estimates

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita denního snímku ISF; PK. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. Nepředaný id se tím nesmí zaměnit za povinné ruční zadání: SQLAlchemy Column implicitně používá autoincrement=auto a tento jediný Integer PK může být generován podle dialektu. Nejde o explicitně deklarovaný server_default nebo ověřenou konkrétní DB sekvenci. | 19–19 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník snímku; FK users.id. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. | 20–20 |
| `date` / `Date` | zakázáno / `žádný` | Den snímku; dnešní writer bere datum now v uživatelské zóně. Jednotka: kalendářní den. SQL NULL není povolen podle této deklarace. | 21–21 |
| `time_block` / `String(20)` | zakázáno / `žádný` | Blok dne používaný writerem; délka není DDL seznam povolených hodnot. Jednotka: textový blok dne. SQL NULL není povolen podle této deklarace. | 22–22 |
| `isf_value` / `Float` | zakázáno / `žádný` | Dnešní medián odhadu v bloku; migrace neurčuje algoritmus ani jeho použitelnost. Jednotka: mmol/l na U podle domény ISF. SQL NULL není povolen podle této deklarace. | 23–23 |
| `confidence_score` / `String(10)` | zakázáno / `žádný` | Kategorický štítek jistoty od writeru, nikoli číselné skóre jen podle názvu. Jednotka: textová kategorie. SQL NULL není povolen podle této deklarace. | 24–24 |
| `sample_count` / `Integer` | zakázáno / `žádný` | Dnes počet různých čistých korekcí ve snímku, nikoli počet denních snímků. Jednotka: počet korekcí. SQL NULL není povolen podle této deklarace. | 25–25 |
| `avg_cgm_drop` / `Float` | povoleno / `žádný` | Průměr poklesů použitých korekcí v dnešním writeru. Jednotka: mmol/l. NULL je povolená absence; neznamená nulu ani ne. | 26–26 |
| `avg_dose` / `Float` | povoleno / `žádný` | Průměr původních dávek korekcí v dnešním writeru; není automaticky zapůsobený inzulin. Jednotka: U. NULL je povolená absence; neznamená nulu ani ne. | 27–27 |
| `calculated_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas vložení, při dnešním upsertu obnovovaný. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 28–28 |

### 0013 — report_tokens

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita řádku tokenu; PK. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. Nepředaný id se tím nesmí zaměnit za povinné ruční zadání: SQLAlchemy Column implicitně používá autoincrement=auto a tento jediný Integer PK může být generován podle dialektu. Nejde o explicitně deklarovaný server_default nebo ověřenou konkrétní DB sekvenci. | 19–19 |
| `token` / `String(64)` | zakázáno / `žádný` | Původní povinný jedinečný bearer řetězec; současný model má legacy token nullable a zapisuje hash jinam. Jednotka: neprůhledný textový token. SQL NULL není povolen podle této deklarace. Skutečnou hodnotu bearer tokenu nezveřejňovat v dokumentaci. | 20–20 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník zprávy; FK users.id. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. | 21–21 |
| `period_days` / `Integer` | zakázáno / `žádný` | Počet dní obsahu zprávy; není TTL tokenu. Jednotka: den. SQL NULL není povolen podle této deklarace. | 22–22 |
| `expires_at` / `DateTime(timezone=True)` | zakázáno / `žádný` | Okamžik expirace dodaný aplikací; DDL ho nevypočte. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. | 23–23 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas založení tokenového řádku. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 24–24 |
| `pdf_cached` / `Boolean` | zakázáno / `false (literal)` | Výchozí příznak cache; sám nedokládá existující ani stažený soubor. Jednotka: boolean. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 25–25 |

### 0014 — rescue_events

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita záznamu léčby; PK. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. Nepředaný id se tím nesmí zaměnit za povinné ruční zadání: SQLAlchemy Column implicitně používá autoincrement=auto a tento jediný Integer PK může být generován podle dialektu. Nejde o explicitně deklarovaný server_default nebo ověřenou konkrétní DB sekvenci. | 23–23 |
| `user_id` / `Integer` | zakázáno / `žádný` | Vlastník záznamu; FK users.id. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. | 24–24 |
| `timestamp` / `DateTime(timezone=True)` | zakázáno / `žádný` | Čas události dodaný zapisovačem; není totožný s created_at. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. | 25–25 |
| `unit_type` / `String(20)` | povoleno / `žádný` | Původní pseudojednotka; dnešní popisek snapshotu, nikoli výpočetní gramáž. Jednotka: textový popisek jednotky. NULL je povolená absence; neznamená nulu ani ne. | 26–26 |
| `amount` / `Numeric(4,1)` | povoleno / `žádný` | Počet jednotek/kusů; Numeric omezuje přesnost, ne pozitivitu. Jednotka: počet zvolených jednotek. NULL je povolená absence; neznamená nulu ani ne. | 27–27 |
| `note` / `String(200)` | povoleno / `žádný` | Volitelný text poznámky ve schématu; tato migrace neřeší sanitizaci či šifrování. Jednotka: text. NULL je povolená absence; neznamená nulu ani ne. | 28–28 |
| `hypo_event_id` / `Integer` | povoleno / `žádný` | Logické párování na výsledek detekce hypo, bez deklarované FK. Jednotka: logické ID. NULL je povolená absence; neznamená nulu ani ne. | 29–29 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas založení záznamu při insertu bez vlastní hodnoty. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 30–31 |

### 0015 — user_profiles

| Pole / typ | NULL / serverový default | Význam, jednotka a meze | Řádky |
|---|---|---|---|
| `id` / `Integer` | zakázáno / `žádný` | Identita profilu; PK, není nullable přes obecný komentář. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. Nepředaný id se tím nesmí zaměnit za povinné ruční zadání: SQLAlchemy Column implicitně používá autoincrement=auto a tento jediný Integer PK může být generován podle dialektu. Nejde o explicitně deklarovaný server_default nebo ověřenou konkrétní DB sekvenci. | 23–23 |
| `user_id` / `Integer` | zakázáno / `žádný` | Uživatel profilu; FK a samostatná UNIQUE pro nejvýš jeden řádek. Jednotka: bezrozměrné ID. SQL NULL není povolen podle této deklarace. | 24–24 |
| `weight_kg` / `Float` | povoleno / `žádný` | Dobrovolně zadaná hmotnost; žádná kladnost nebo rozsah v tomto DDL. Jednotka: kg. NULL je povolená absence; neznamená nulu ani ne. | 25–25 |
| `height_cm` / `Float` | povoleno / `žádný` | Dobrovolně zadaná výška. Jednotka: cm. NULL je povolená absence; neznamená nulu ani ne. | 26–26 |
| `birth_date` / `Date` | povoleno / `žádný` | Datum narození, nikoli již spočítaný věk. Jednotka: kalendářní den. NULL je povolená absence; neznamená nulu ani ne. | 27–27 |
| `diabetes_onset_date` / `Date` | povoleno / `žádný` | Zadané datum počátku diabetu. Jednotka: kalendářní den. NULL je povolená absence; neznamená nulu ani ne. | 28–28 |
| `insulin_type` / `String(50)` | povoleno / `žádný` | Původní společný typ inzulinu; odstraní jej už následující 0016. Jednotka: textová historická volba. NULL je povolená absence; neznamená nulu ani ne. | 29–29 |
| `target_low` / `Float` | povoleno / `3.9 (literal)` | Programový výchozí dolní cíl při vynechání; explicitní NULL zůstává jiný vstup. Ne osobní léčebný pokyn. Jednotka: mmol/l. NULL je povolená absence; neznamená nulu ani ne. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 30–30 |
| `target_high` / `Float` | povoleno / `10.0 (literal)` | Programový výchozí horní cíl při vynechání; DDL neověřuje pořadí vůči dolnímu. Ne osobní léčebný pokyn. Jednotka: mmol/l. NULL je povolená absence; neznamená nulu ani ne. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 31–31 |
| `lab_hba1c` / `Float` | povoleno / `žádný` | Ručně zadaná laboratorní HbA1c; DDL neukládá označení jednotky ani konverzi. Jednotka: DDL jednotku výslovně neurčuje. NULL je povolená absence; neznamená nulu ani ne. | 32–32 |
| `lab_hba1c_date` / `Date` | povoleno / `žádný` | Datum odpovídající laboratorní hodnotě. Jednotka: kalendářní den. NULL je povolená absence; neznamená nulu ani ne. | 33–33 |
| `created_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Čas vytvoření profilu; povinný s insert defaultem. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 34–35 |
| `updated_at` / `DateTime(timezone=True)` | zakázáno / `now() (SQL expression)` | Počáteční čas aktualizace; migrace nevytváří automatický on-update trigger. Jednotka: časový okamžik. SQL NULL není povolen podle této deklarace. Serverový default platí při vynechání hodnoty; explicitní SQL NULL se nenahrazuje tímto defaultem. | 36–37 |

## Constraints a indexy: 25 samostatných deklarací

Bezejmenné PK/FK a inline UNIQUE tokenu zůstávají bez deklarovaného jména. Název sloupce nebo odkazovaný cíl se nepoužívá jako náhražka názvu constraintu. Výslovné indexy nemají předaný argument `unique`; jedinečnost poskytují samostatná UNIQUE omezení. CHECK v těchto pěti modulech není.

| Revize / tabulka | Druh / deklarované jméno | Sloupce | FK cíl a mazání | Řádky |
|---|---|---|---|---|
| 0011 / `meal_responses` | FK / `bez jména` | `user_id` | users.id; ON DELETE CASCADE | 30–30 |
| 0011 / `meal_responses` | FK / `bez jména` | `meal_event_id` | meal_events.id; ON DELETE CASCADE | 31–31 |
| 0011 / `meal_responses` | PK / `bez jména` | `id` | — | 32–32 |
| 0011 / `meal_responses` | UNIQUE / `uq_meal_response` | `user_id, meal_event_id` | — | 33–33 |
| 0011 / `meal_responses` | INDEX / `ix_meal_responses_user` | `user_id, meal_event_id` | — | 35–35 |
| 0011 / `missed_bolus_events` | FK / `bez jména` | `user_id` | users.id; ON DELETE CASCADE | 47–47 |
| 0011 / `missed_bolus_events` | FK / `bez jména` | `meal_event_id` | meal_events.id; ON DELETE CASCADE | 48–48 |
| 0011 / `missed_bolus_events` | PK / `bez jména` | `id` | — | 49–49 |
| 0011 / `missed_bolus_events` | UNIQUE / `uq_missed_bolus` | `user_id, meal_event_id` | — | 50–50 |
| 0011 / `missed_bolus_events` | INDEX / `ix_missed_bolus_user` | `user_id, timestamp` | — | 52–52 |
| 0012 / `isf_estimates` | FK / `bez jména` | `user_id` | users.id; ON DELETE CASCADE | 29–29 |
| 0012 / `isf_estimates` | PK / `bez jména` | `id` | — | 30–30 |
| 0013 / `report_tokens` | FK / `bez jména` | `user_id` | users.id; ON DELETE CASCADE | 26–26 |
| 0013 / `report_tokens` | PK / `bez jména` | `id` | — | 27–27 |
| 0014 / `rescue_events` | FK / `bez jména` | `user_id` | users.id; ON DELETE CASCADE | 32–32 |
| 0014 / `rescue_events` | PK / `bez jména` | `id` | — | 33–33 |
| 0015 / `user_profiles` | FK / `bez jména` | `user_id` | users.id; ON DELETE CASCADE | 38–38 |
| 0015 / `user_profiles` | PK / `bez jména` | `id` | — | 39–39 |
| 0012 / `isf_estimates` | UNIQUE / `uq_isf_user_date_block` | `user_id, date, time_block` | — | 31–31 |
| 0012 / `isf_estimates` | INDEX / `ix_isf_user_date` | `user_id, date` | — | 33–33 |
| 0013 / `report_tokens` | UNIQUE / `bez jména` | `token` | — | 20–20 |
| 0013 / `report_tokens` | INDEX / `ix_report_tokens_token` | `token` | — | 29–29 |
| 0013 / `report_tokens` | INDEX / `ix_report_tokens_expires` | `expires_at` | — | 30–30 |
| 0014 / `rescue_events` | INDEX / `ix_rescue_events_user_timestamp` | `user_id, timestamp` | — | 35–39 |
| 0015 / `user_profiles` | UNIQUE / `uq_user_profiles_user_id` | `user_id` | — | 40–40 |

FK ošetřuje referenci, nikoli autorizaci účtu. Dvě nezávislé FK uživatel/jídlo samy neověřují shodného vlastníka jídla. Vytvoření struktury neověří fyziologickou platnost vložených čísel ani měřicí zařízení.

## Modulové deklarace: 20 revizních hodnot a 10 importovaných namespace

| Revize / jméno | Hodnota | Význam | Řádek |
|---|---|---|---|
| 0011 / `revision` | `0011` | Identita uzlu Alembic, ne verze celé aplikace. | 10 |
| 0011 / `down_revision` | `0010` | Přímý předchůdce pro pořadí upgrade; není provozní čas nasazení. | 11 |
| 0011 / `branch_labels` | `None` | Žádné větvové označení není touto deklarací zadáno. | 12 |
| 0011 / `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. | 13 |
| 0011 / `op` | `alembic.op` | Importovaná Alembic operační fasáda; není lokální funkce. | 7 |
| 0011 / `sa` | `sqlalchemy` | Importovaný namespace typů a constraint konstruktorů SQLAlchemy; není lokální funkce. | 8 |
| 0012 / `revision` | `0012` | Identita uzlu Alembic, ne verze celé aplikace. | 10 |
| 0012 / `down_revision` | `0011` | Přímý předchůdce pro pořadí upgrade; není provozní čas nasazení. | 11 |
| 0012 / `branch_labels` | `None` | Žádné větvové označení není touto deklarací zadáno. | 12 |
| 0012 / `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. | 13 |
| 0012 / `op` | `alembic.op` | Importovaná Alembic operační fasáda; není lokální funkce. | 7 |
| 0012 / `sa` | `sqlalchemy` | Importovaný namespace typů a constraint konstruktorů SQLAlchemy; není lokální funkce. | 8 |
| 0013 / `revision` | `0013` | Identita uzlu Alembic, ne verze celé aplikace. | 10 |
| 0013 / `down_revision` | `0012` | Přímý předchůdce pro pořadí upgrade; není provozní čas nasazení. | 11 |
| 0013 / `branch_labels` | `None` | Žádné větvové označení není touto deklarací zadáno. | 12 |
| 0013 / `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. | 13 |
| 0013 / `op` | `alembic.op` | Importovaná Alembic operační fasáda; není lokální funkce. | 7 |
| 0013 / `sa` | `sqlalchemy` | Importovaný namespace typů a constraint konstruktorů SQLAlchemy; není lokální funkce. | 8 |
| 0014 / `revision` | `0014` | Identita uzlu Alembic, ne verze celé aplikace. | 14 |
| 0014 / `down_revision` | `0013` | Přímý předchůdce pro pořadí upgrade; není provozní čas nasazení. | 15 |
| 0014 / `branch_labels` | `None` | Žádné větvové označení není touto deklarací zadáno. | 16 |
| 0014 / `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. | 17 |
| 0014 / `op` | `alembic.op` | Importovaná Alembic operační fasáda; není lokální funkce. | 11 |
| 0014 / `sa` | `sqlalchemy` | Importovaný namespace typů a constraint konstruktorů SQLAlchemy; není lokální funkce. | 12 |
| 0015 / `revision` | `0015` | Identita uzlu Alembic, ne verze celé aplikace. | 14 |
| 0015 / `down_revision` | `0014` | Přímý předchůdce pro pořadí upgrade; není provozní čas nasazení. | 15 |
| 0015 / `branch_labels` | `None` | Žádné větvové označení není touto deklarací zadáno. | 16 |
| 0015 / `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. | 17 |
| 0015 / `op` | `alembic.op` | Importovaná Alembic operační fasáda; není lokální funkce. | 11 |
| 0015 / `sa` | `sqlalchemy` | Importovaný namespace typů a constraint konstruktorů SQLAlchemy; není lokální funkce. | 12 |

Importované `sa.Column`, `sa.text` a constraint konstruktory jsou externí callee. Vlastní anonymní funkce, buildery nebo zachycené callbacky v tomto rozsahu nejsou. Parametrických vlastníků je deset a každý má nula formálních parametrů.

<a id="neprovedene-priklady"></a>
## Neprovedené příklady

Všech 32 řádků je **NOT_EXECUTED**: synteticky zvolený vstup a očekávání odvozené ze zdroje. Nejde o příkazy k provedení na pacientských datech ani o měření.

| ID / revize | Syntetický vstup nebo stav | Očekávaný význam | Stav |
|---|---|---|---|
| <a id="mig0011-0015-not-01"></a>`MIG0011-0015-NOT-01` / 0011 | Prázdné schéma po 0010; upgrade 0011 | DDL vyžádá dvě tabulky a dva indexy ve zdrojovém pořadí; nevytvoří žádnou reakci na jídlo. | NOT_EXECUTED |
| <a id="mig0011-0015-not-02"></a>`MIG0011-0015-NOT-02` / 0011 | Nový meal_response bez is_clean | Serverový default je true, nikoli důkaz, že proběhl výpočet čistoty. | NOT_EXECUTED |
| <a id="mig0011-0015-not-03"></a>`MIG0011-0015-NOT-03` / 0011 | Nové podezření bez confirmed | Serverový default false; dnešní ON CONFLICT update potvrzení nepřepisuje. | NOT_EXECUTED |
| <a id="mig0011-0015-not-04"></a>`MIG0011-0015-NOT-04` / 0011 | Dvojice stejného user_id a meal_event_id ve stejné tabulce | UNIQUE je podklad pro upsert; samotný DDL upgrade neprovádí konfliktní update. | NOT_EXECUTED |
| <a id="mig0011-0015-not-05"></a>`MIG0011-0015-NOT-05` / 0011 | NULL baseline_cgm proti baseline_cgm=0 | NULL povolen jako absence; nula je odlišná číselná hodnota. | NOT_EXECUTED |
| <a id="mig0011-0015-not-06"></a>`MIG0011-0015-NOT-06` / 0011 | Řízený downgrade 0011 s uloženým confirmed=true | Nejprve drop missed_bolus_events a potom meal_responses; potvrzení se nearchivuje. | NOT_EXECUTED |
| <a id="mig0011-0015-not-07"></a>`MIG0011-0015-NOT-07` / 0012 | Upgrade 0012 bez řádků ISF | Vznikne schéma, nikoli vypočtený odhad nebo pacientská dávka. | NOT_EXECUTED |
| <a id="mig0011-0015-not-08"></a>`MIG0011-0015-NOT-08` / 0012 | Dvojice snímků stejného user/date/block | UNIQUE zakazuje duplikaci klíče; dnešní writer může využít ON CONFLICT. | NOT_EXECUTED |
| <a id="mig0011-0015-not-09"></a>`MIG0011-0015-NOT-09` / 0012 | sample_count=-1 nebo neznámý text confidence | DDL nemá CHECK/enum, proto samotné deklarace tyto hodnoty logicky nevylučují; aplikační větev je samostatná. | NOT_EXECUTED |
| <a id="mig0011-0015-not-10"></a>`MIG0011-0015-NOT-10` / 0012 | NULL avg_dose, platný isf_value | Průměr může chybět; NULL není nula ani důkaz nulové dávky. | NOT_EXECUTED |
| <a id="mig0011-0015-not-11"></a>`MIG0011-0015-NOT-11` / 0012 | Dva po sobě jdoucí denní snímky | Dnešní model má překrývající se korekce; sample_count se nemá prostě sčítat přes snímky. | NOT_EXECUTED |
| <a id="mig0011-0015-not-12"></a>`MIG0011-0015-NOT-12` / 0012 | Downgrade 0012 se starými snímky | Drop tabulky nearchivuje denní historii a nový upgrade ji neobnoví. | NOT_EXECUTED |
| <a id="mig0011-0015-not-13"></a>`MIG0011-0015-NOT-13` / 0013 | Upgrade 0013 a tokenová tabulka bez řádků | Nevygeneruje bearer token ani PDF. | NOT_EXECUTED |
| <a id="mig0011-0015-not-14"></a>`MIG0011-0015-NOT-14` / 0013 | Původní token A vložen dvakrát | Inline unique=True řeší jedinečnost; ix_report_tokens_token je výslovný samostatný index. | NOT_EXECUTED |
| <a id="mig0011-0015-not-15"></a>`MIG0011-0015-NOT-15` / 0013 | Vynechaný expires_at | Povinné pole nemá v 0013 default; DDL neodvodí 48 hodin z created_at. | NOT_EXECUTED |
| <a id="mig0011-0015-not-16"></a>`MIG0011-0015-NOT-16` / 0013 | period_days=14 a expires_at za 2 hodiny | Rozsah obsahu a čas platnosti jsou různé veličiny; DDL je nesvazuje. | NOT_EXECUTED |
| <a id="mig0011-0015-not-17"></a>`MIG0011-0015-NOT-17` / 0013 | Původní pdf_cached=false | Samotný příznak neprokazuje existenci souboru ani jeho stažení. | NOT_EXECUTED |
| <a id="mig0011-0015-not-18"></a>`MIG0011-0015-NOT-18` / 0013 | Současný generate_report po všech novějších migracích | Writer uloží hash a dynamickou expiraci z settings; nelze na něj použít pouze původní povinný plaintext token. | NOT_EXECUTED |
| <a id="mig0011-0015-not-19"></a>`MIG0011-0015-NOT-19` / 0014 | Nové rescue_events po upgrade 0014 | Jen osm původních sloupců; grams/sync/idempotency se přidávají jinde. | NOT_EXECUTED |
| <a id="mig0011-0015-not-20"></a>`MIG0011-0015-NOT-20` / 0014 | hypo_event_id=123 bez odpovídající detekce | V 0014 není FK pro hypo_event_id; databázová referenční kontrola se na něj touto migrací nevytváří. | NOT_EXECUTED |
| <a id="mig0011-0015-not-21"></a>`MIG0011-0015-NOT-21` / 0014 | amount=0 a unit_type=NULL | DDL nemá kladnost ani vazbu množství na jednotku; nejde o doporučené léčebné množství. | NOT_EXECUTED |
| <a id="mig0011-0015-not-22"></a>`MIG0011-0015-NOT-22` / 0014 | NULL amount oproti amount=0 | Absence a zadaná nula jsou rozdílné stavy. | NOT_EXECUTED |
| <a id="mig0011-0015-not-23"></a>`MIG0011-0015-NOT-23` / 0014 | Dnešní _resolve_carbs s explicit_grams=0 | Větev kontroluje is not None, proto explicitní nulu nezamění s absencí; gramáž nedomýšlí migrace. | NOT_EXECUTED |
| <a id="mig0011-0015-not-24"></a>`MIG0011-0015-NOT-24` / 0014 | Downgrade 0014 s chybějícím indexem | První drop_index může chybovat ještě před drop_table; místní catch neexistuje. | NOT_EXECUTED |
| <a id="mig0011-0015-not-25"></a>`MIG0011-0015-NOT-25` / 0015 | Nový insert profilu bez target_low/high | Deklarované serverové literály jsou 3.9 a 10.0; jde o programové hodnoty, ne osobní léčebný pokyn. | NOT_EXECUTED |
| <a id="mig0011-0015-not-26"></a>`MIG0011-0015-NOT-26` / 0015 | Explicitní SQL NULL pro target_low | Nullable dovoluje NULL; serverový default nevypovídá o explicitním NULL. | NOT_EXECUTED |
| <a id="mig0011-0015-not-27"></a>`MIG0011-0015-NOT-27` / 0015 | Druhý profil stejného user_id | uq_user_profiles_user_id brání druhému řádku; nevybírá automaticky vítěze aplikačního souběhu. | NOT_EXECUTED |
| <a id="mig0011-0015-not-28"></a>`MIG0011-0015-NOT-28` / 0015 | Update profilu bez změny updated_at v samotném SQL | Insert default now() není automatický on-update trigger; dnešní router čas nastavuje výslovně. | NOT_EXECUTED |
| <a id="mig0011-0015-not-29"></a>`MIG0011-0015-NOT-29` / 0015 | Přechod 0015→0016→0015 | Drop insulin_type zahodí obsah; jeho zpětné nullable přidání nevytvoří původní hodnoty. | NOT_EXECUTED |
| <a id="mig0011-0015-not-30"></a>`MIG0011-0015-NOT-30` / 0015 | Hlavička dobrovolného profilu proti id a timestampům | Rozhoduje nullable=False v deklaracích; id/created_at/updated_at nejsou volitelná pole schématu. | NOT_EXECUTED |
| <a id="mig0011-0015-not-31"></a>`MIG0011-0015-NOT-31` / chain | Dva nezávislé manuální migrační procesy | Moduly nemají vlastní zámek; startup advisory lock chrání pouze procesy, které stejný wrapper skutečně použijí. | NOT_EXECUTED |
| <a id="mig0011-0015-not-32"></a>`MIG0011-0015-NOT-32` / chain | Offline Alembic kontext | Op může emitovat SQL bez provedení změn; existence zdrojů či SQL výpisu neprokazuje applied/deployed stav. | NOT_EXECUTED |

## Souvislosti současných zapisovačů

Vazby na dnešní writer jsou vybrané podpůrné kontrakty, nikoli další nově dokumentované funkce této reference. `run_daily_meal_calculations` zapisuje oba odvozené výsledky přes pg_insert; `calculate_isf_from_corrections` zapisuje denní snímek; `generate_report` ukládá hash a expiraci; `_validate_token` kontroluje čas a revokaci; `log_rescue` ukládá gramový snapshot; `update_profile` provádí partial update a časuje aktualizaci. Jejich skutečné trasy jsou připojené přes `main.py`, zatímco migrační funkce vybírá Alembic.

Podrobné výpočty a uživatelské volby zůstávají v existujících [AUC](../../medicina/auc-odezva-jidla.md), [ISF](../../medicina/isf.md), [reportu](../../technika/reporty.md), [léčbě hypo](../../uzivatel/lecba-hypo.md) a [profilu](../../uzivatel/profil-a-mereni.md). Medicínsky působící názvy sloupců ani programové defaulty samy nejsou klinickým doporučením.
