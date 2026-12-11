# Reference migrací 0090–0094

[Reference](../README.md) · [Technický tok a příklady](../../technika/migrace-korekce-idempotence-a-kotvy.md) · [Start serveru](../../technika/start-serveru.md)

Pět celých migračních zdrojů má 17 existujících raw funkcí se 136 individuálními významovými osami. Dva helpery mají po dvou explicitních povinných parametrech. Ostatní funkce je nemají; používají implicitní Alembic bind, katalog a modulové deklarace. 29 schémových položek, 30 modulových deklarací, devět indexových/constraint položek a čtyři překryvné generátorové role nejsou nové funkce.

**Důkaz je zdrojový:** žádný import aplikace, parser, SQL, DB, test, síťový průchod ani průchod se zařízením. Zdroje a prototypy patří k uvedenému SHA, ne k tvrzenému migračnímu stavu libovolné instance. Příklady jsou NOT_EXECUTED, ne výsledky zkoušky databáze.

## Revize 0090

Zdroj `backend/migrations/versions/0090_isf_korekce.py`, celý 92 řádků, SHA256 `be1e74d2317a0258e3fefa02a5b556b88419613915c4dfb2a3ea6120a9a86829`.

<a id="symbol-a21b1911048062bc"></a>
### 0090 · `_table_exists`

ID `SYMBOL-a21b1911048062bc` · rozsah 47–48.

```python
def _table_exists() -> bool:
```

**Účel:** Zjistí existenci tabulky isf_korekce pro guard migrační větve.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní aktivní Alembic bind a TABLE="isf_korekce"; tento helper nepoužívá COLUMN ani indexový název.

**Výstup:** bool; True pouze podle přítomnosti pojmenovaného objektu, False při jeho absenci. U sloupce/indexu chybějící tabulka vede k False.

**Postup a větve:** Přímo sa.inspect(op.get_bind()).has_table(TABLE).

**Potenciální účinky:** Při volání může číst systémový katalog. Nemá vlastní schémový/datový zápis, nečte klinické řádky a nevykonává doménovou službu.

**Chyby a meze:** Inspekční či DB chyby se propagují. Jméno nedokládá správné typy/defaulty/obsah/constraints; u indexu neověřuje ani unique, pořadí nebo seznam sloupců. Při chybě není náhradní True/False.

**Volající a návaznosti:** Přímo jej volají upgrade a downgrade modulu 0090_isf_korekce. Sám používá op.get_bind, sa.inspect a Inspector.has_table; tyto knihovní funkce nejsou jeho volající.

**Čas a souběh:** Synchronní čtení viditelného katalogu, bez await/retry/commitu. Výsledek není atomický check-and-act zámek ani garance, že jiná správa do následného DDL schéma nezmění.

**Příklady a ověření:** MIG-CI-01, MIG-CI-02, MIG-CI-35, MIG-CI-36 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-09d7e04223bd2bde"></a>
### 0090 · `upgrade`

ID `SYMBOL-09d7e04223bd2bde` · rozsah 51–81.

```python
def upgrade() -> None:
```

**Účel:** Připraví samostatné úložiště každé jednotlivé odvozené ISF korekce podle insulin_dose_id, místo záměny s opakovanými denními snímky.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Existující users.id a insulin_doses.id, dosud chybějící cílová tabulka; potřebná DDL oprávnění.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** Pokud _table_exists vrátí True, návrat bez opravy. Jinak CREATE TABLE se 14 poli, PK, dvěma FK CASCADE a UNIQUE insulin_dose_id; nakonec index ix_isf_korekce_user_ts na user_id,dose_timestamp.

**Potenciální účinky:** Vytváří tabulku, constraints a index. Nečte dávky/jídla/CGM a nic nevypočítává ani nebackfilluje. calculated_at má DB now() až jako default pozdějšího INSERT.

**Chyby a meze:** Guard neověří správnost existující tabulky nebo indexu. UNIQUE identifikuje dávku, ale dvě samostatné FK samy neověřují, že user_id odpovídá vlastníkovi dávky. Nové Float nemají zde CHECK rozsahu/finitu. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0090 / down_revision 0089; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model ISFKorekce později používá isf_service.calculate_isf_from_corrections / odhad_isf; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronně tabulka → index. Nevytváří přepočtovou úlohu a nečeká na data za určité okno. Může narazit na souběžnou správu mezi has_table a CREATE. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-03, MIG-CI-04, MIG-CI-35, MIG-CI-36 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-866b4085825bffea"></a>
### 0090 · `downgrade`

ID `SYMBOL-866b4085825bffea` · rozsah 84–88.

```python
def downgrade() -> None:
```

**Účel:** Odstraní odvozené jednotlivé korekce a jejich index při návratu 0090.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Viditelná cílová tabulka a očekávaný index, pokud se větev vykoná.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** Při nepřítomné tabulce return. Jinak DROP pojmenovaného indexu a potom DROP TABLE isf_korekce.

**Potenciální účinky:** Ztratí všechny uložené odhady a jejich zdrojový kontext v této tabulce. Neodstraňuje tabulky dávek, jídel, CGM nebo isf_estimates a nic z nich znovu nepočítá.

**Chyby a meze:** Kontroluje tabulku, nikoli index: přítomná tabulka bez indexu může selhat před DROP TABLE. Odvozený charakter neznamená anonymitu ani jistou obnovu; původní vstupy mohou chybět nebo se změnit. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0090 / down_revision 0089; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model ISFKorekce později používá isf_service.calculate_isf_from_corrections / odhad_isf; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronně has_table → index → tabulka; žádný vlastní čekací/retry mechanismus nebo následná reagregace. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-05, MIG-CI-06, MIG-CI-35, MIG-CI-36 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

## Revize 0091

Zdroj `backend/migrations/versions/0091_rescue_idempotency_key.py`, celý 94 řádků, SHA256 `a82808bb715154df95b5eec08e628a8207bcc8f37abc2ecd238574e63a769192`.

<a id="symbol-45d1913691814cbe"></a>
### 0091 · `_insp`

ID `SYMBOL-45d1913691814cbe` · rozsah 53–54.

```python
def _insp():
```

**Účel:** Získá SQLAlchemy inspektor nad aktuálním Alembic bindem pro oba helpery revize 0091.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní op.get_bind a knihovní protokol inspekce tohoto objektu.

**Výstup:** Objekt inspektoru pro daný bind; nikoli Boolean existence nebo načtené rescue události. Zdroj nemá explicitní návratovou anotaci.

**Postup a větve:** Vrátí přímo sa.inspect(op.get_bind()). Nemá vlastní has_table, get_columns nebo get_indexes.

**Potenciální účinky:** Přistupuje k aktivnímu bindu přes knihovnu; sám nevystavuje DDL/DML ani aplikační čtení událostí. Konkrétní reflexní čtení provádějí jeho volající.

**Chyby a meze:** Chyba získání bindu nebo nepodporované inspekce propaguje bez catch. Inspektor není validace celého schématu a nevytváří aplikační zámek.

**Volající a návaznosti:** Přímo jej volají _column_exists a _index_exists modulu 0091_rescue_idempotency_key. op.get_bind a sa.inspect jsou jeho callee, nikoli jeho volající. Nejde o API endpoint.

**Čas a souběh:** Synchronní vytvoření/získání inspektoru při každém volání helperu. Neukládá ho do modulové cache a neprovádí await, retry nebo commit; nevytváří rezervaci schémového názvu.

**Příklady a ověření:** MIG-CI-07, MIG-CI-08, MIG-CI-37, MIG-CI-38 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-61091d61e4ec80c7"></a>
### 0091 · `_column_exists`

ID `SYMBOL-61091d61e4ec80c7` · rozsah 57–61.

```python
def _column_exists() -> bool:
```

**Účel:** Zjistí existenci sloupce rescue_events.idempotency_key pro guard migrační větve.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitně _insp(), TABLE="rescue_events" a COLUMN="idempotency_key"; INDEX tento helper neporovnává.

**Výstup:** bool; True pouze podle přítomnosti pojmenovaného objektu, False při jeho absenci. U sloupce/indexu chybějící tabulka vede k False.

**Postup a větve:** _insp() získá inspektor. has_table, při True potom get_columns a any podle jména column/COLUMN. Při chybějící tabulce návrat před čtením jejího seznamu.

**Potenciální účinky:** Při volání může číst systémový katalog. Nemá vlastní schémový/datový zápis, nečte klinické řádky a nevykonává doménovou službu.

**Chyby a meze:** Inspekční či DB chyby se propagují. Jméno nedokládá správné typy/defaulty/obsah/constraints; u indexu neověřuje ani unique, pořadí nebo seznam sloupců. Při chybě není náhradní True/False.

**Volající a návaznosti:** Přímo jej volají upgrade a downgrade modulu 0091_rescue_idempotency_key. Sám používá _insp a metody inspektoru. Generátor porovnání s COLUMN je překryvná role tohoto helperu.

**Čas a souběh:** Synchronní čtení viditelného katalogu, bez await/retry/commitu. Výsledek není atomický check-and-act zámek ani garance, že jiná správa do následného DDL schéma nezmění.

**Příklady a ověření:** MIG-CI-09, MIG-CI-10, MIG-CI-37, MIG-CI-38 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-bf5a7d912e3a9b77"></a>
### 0091 · `_index_exists`

ID `SYMBOL-bf5a7d912e3a9b77` · rozsah 64–68.

```python
def _index_exists() -> bool:
```

**Účel:** Zjistí existenci indexu uq_rescue_events_user_idempotency_key pro guard migrační větve.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitně _insp(), TABLE="rescue_events" a INDEX="uq_rescue_events_user_idempotency_key"; COLUMN tento helper neporovnává.

**Výstup:** bool; True pouze podle přítomnosti pojmenovaného objektu, False při jeho absenci. U sloupce/indexu chybějící tabulka vede k False.

**Postup a větve:** _insp() získá inspektor. has_table, při True potom get_indexes a any podle INDEX. Při chybějící tabulce návrat před čtením jejího seznamu.

**Potenciální účinky:** Při volání může číst systémový katalog. Nemá vlastní schémový/datový zápis, nečte klinické řádky a nevykonává doménovou službu.

**Chyby a meze:** Inspekční či DB chyby se propagují. Jméno nedokládá správné typy/defaulty/obsah/constraints; u indexu neověřuje ani unique, pořadí nebo seznam sloupců. Při chybě není náhradní True/False.

**Volající a návaznosti:** Přímo jej volají upgrade a downgrade modulu 0091_rescue_idempotency_key. Sám používá _insp a metody inspektoru. Generátor porovnání s INDEX je překryvná role tohoto helperu.

**Čas a souběh:** Synchronní čtení viditelného katalogu, bez await/retry/commitu. Výsledek není atomický check-and-act zámek ani garance, že jiná správa do následného DDL schéma nezmění.

**Příklady a ověření:** MIG-CI-11, MIG-CI-12, MIG-CI-37, MIG-CI-38 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-928902db80aa4abf"></a>
### 0091 · `upgrade`

ID `SYMBOL-928902db80aa4abf` · rozsah 71–83.

```python
def upgrade() -> None:
```

**Účel:** Doplní nullable klientský klíč události rescue a jedinečnost tohoto klíče v rámci uživatele.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Existující rescue_events s user_id. Viditelný katalog sloupce a indexu; pojmenované objekty mohou existovat nezávisle.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** První nezávislý guard: pokud sloupec chybí, ADD idempotency_key String(100) NULL s komentářem. Druhý guard: pokud index chybí, CREATE UNIQUE index na user_id,idempotency_key. Nejde o návrat celého těla při existujícím sloupci.

**Potenciální účinky:** Může měnit sloupec a/nebo index, neklíčuje zpětně staré události a nevykonává záznam léčby. Nevrací původní rescue záznam; replay je práce routeru.

**Chyby a meze:** Existující index stejného jména se nekontroluje na unique nebo sloupce. Chybějící tabulka vede k False a pokusu ADD, nikoli k CREATE TABLE. Index může selhat na nekompatibilním schématu či duplicitních již vyplněných klíčích; předem se neopravují. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0091 / down_revision 0090; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model RescueEvent později používá routers/rescue.py::log_rescue / _najit_podle_klice; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronně kontrola sloupce/případný ADD → nová kontrola indexu/případný CREATE. Částečné schéma umí doplnit jen v rozsahu těchto jmen; běžný CREATE není označen concurrent a nemá místní limit. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-13, MIG-CI-14, MIG-CI-37, MIG-CI-38 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-180ff7509c6eacd7"></a>
### 0091 · `downgrade`

ID `SYMBOL-180ff7509c6eacd7` · rozsah 86–90.

```python
def downgrade() -> None:
```

**Účel:** Odstraní jedinečnost a klientské klíče rescue při zachování samotných událostí.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Aktivní bind; index a sloupec mohou být oba přítomné, jen jeden, nebo oba chybět.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** Pokud _index_exists, DROP INDEX. Potom nezávisle pokud _column_exists, DROP COLUMN idempotency_key. V obou guardech se zvlášť získává inspektor.

**Potenciální účinky:** Ztrácí identitu opakovaných požadavků; rescue_events řádky a ostatní léčebné atributy tímto tělem nemaže. Nevrací chybějící klíče ani neřeší budoucí duplicity.

**Chyby a meze:** Jméno existujícího indexu stačí pro jeho odstranění, atributy se neověřují. Chyba prvního DROP zabrání dosažení druhého kroku. Návrat kompatibilního kódu/schématu neobnoví ztracené klientské identity. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0091 / down_revision 0090; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model RescueEvent později používá routers/rescue.py::log_rescue / _najit_podle_klice; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronně index před sloupcem, každý po samostatném guardu. Nečeká na klientské retry nebo doručení odpovědi a nepouští úklid událostí. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-15, MIG-CI-16, MIG-CI-37, MIG-CI-38 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

## Revize 0092

Zdroj `backend/migrations/versions/0092_supplies_idempotency_receipt.py`, celý 89 řádků, SHA256 `5e8632bd65ced480210e23e6b5be2b9d18322f03228cab64ff36ec2c539548b7`.

<a id="symbol-824dd6edc9f8da4f"></a>
### 0092 · `_table_exists`

ID `SYMBOL-824dd6edc9f8da4f` · rozsah 49–50.

```python
def _table_exists() -> bool:
```

**Účel:** Zjistí existenci tabulky supply_operation_receipts pro guard migrační větve.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní aktivní Alembic bind a TABLE="supply_operation_receipts"; tento modul nemá COLUMN/INDEX a helper nevyhodnocuje UNIQUE.

**Výstup:** bool; True pouze podle přítomnosti pojmenovaného objektu, False při jeho absenci. U sloupce/indexu chybějící tabulka vede k False.

**Postup a větve:** Přímo sa.inspect(op.get_bind()).has_table(TABLE).

**Potenciální účinky:** Při volání může číst systémový katalog. Nemá vlastní schémový/datový zápis, nečte klinické řádky a nevykonává doménovou službu.

**Chyby a meze:** Inspekční či DB chyby se propagují. Jméno nedokládá správné typy/defaulty/obsah/constraints; u indexu neověřuje ani unique, pořadí nebo seznam sloupců. Při chybě není náhradní True/False.

**Volající a návaznosti:** Přímo jej volají upgrade a downgrade modulu 0092_supplies_idempotency_receipt. Sám používá op.get_bind, sa.inspect a Inspector.has_table; tyto knihovní funkce nejsou jeho volající.

**Čas a souběh:** Synchronní čtení viditelného katalogu, bez await/retry/commitu. Výsledek není atomický check-and-act zámek ani garance, že jiná správa do následného DDL schéma nezmění.

**Příklady a ověření:** MIG-CI-17, MIG-CI-18, MIG-CI-39, MIG-CI-40 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-48d0d6ae3e138373"></a>
### 0092 · `upgrade`

ID `SYMBOL-48d0d6ae3e138373` · rozsah 53–80.

```python
def upgrade() -> None:
```

**Účel:** Vytvoří účtenkové úložiště operací zásob pro opakování požadavku se stejným klíčem.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Existující user_supplies.id a dosud nepřítomná supply_operation_receipts; aktivní bind a DDL oprávnění.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** Při existující tabulce návrat; jinak CREATE šest polí, PK id, FK supply_id na user_supplies s CASCADE a UNIQUE(supply_id,idempotency_key).

**Potenciální účinky:** Zakládá prázdnou tabulku a constraints. Neodečítá ani nedoplňuje quantity a žádné minulé účtenky nevyrábí. created_at má serverový default now().

**Chyby a meze:** Existující neúplná tabulka se neopraví. Operace String(20) a amount Float tu nemají doménový CHECK; vlastnictví a shodu opakované operace kontroluje router, nikoli tato funkce. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0092 / down_revision 0091; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model SupplyOperationReceipt později používá routers/supplies.py::_apply_supply_operation; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronně has_table → případně CREATE s constraints. Neukládá děj ztracené odpovědi, nečeká na opakovaný požadavek a nevytváří vlastní row lock zásoby. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-19, MIG-CI-20, MIG-CI-39, MIG-CI-40 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-848fd25909775e3b"></a>
### 0092 · `downgrade`

ID `SYMBOL-848fd25909775e3b` · rozsah 83–85.

```python
def downgrade() -> None:
```

**Účel:** Odstraní účtenky předchozích zásobových operací.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Aktivní bind a případná tabulka supply_operation_receipts.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** Pokud has_table vrátí True, op.drop_table(TABLE); jinak jen návrat. Constraints se odstraňují s tabulkou, není zvláštní DROP INDEX.

**Potenciální účinky:** Ztratí klíče, operace, amount a časy účtenek. Nemění quantity v user_supplies, nevrací dřívější odečet a nezruší již provedený pohyb zásob.

**Chyby a meze:** Předchozí stav skladu nelze rekonstruovat jen opětovným CREATE prázdné účtenkové tabulky. Bez zachovaných klíčů nemá pozdější retry stejný důkaz dřívější operace. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0092 / down_revision 0091; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model SupplyOperationReceipt později používá routers/supplies.py::_apply_supply_operation; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronně kontrola → jeden DROP TABLE. Nečeká na doběhnutí klientů a funkce neprovádí vnější zamčení zásob nebo náhradu jejich množství. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-21, MIG-CI-22, MIG-CI-39, MIG-CI-40 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

## Revize 0093

Zdroj `backend/migrations/versions/0093_o111_o112_zaloha_skore_a_senzor_neni.py`, celý 103 řádků, SHA256 `f9fd41fd33bf077b8fa587542955c7757b8f21561817bdbc7734a095b4866da0`.

<a id="symbol-5d2559e7319a17b6"></a>
### 0093 · `_column_exists`

ID `SYMBOL-5d2559e7319a17b6` · rozsah 80–84.

```python
def _column_exists(table: str, column: str) -> bool:
```

**Účel:** Zjistí existenci sloupce předaného parametry table/column pro guard migrační větve.

**Vstupy a předpoklady:** Povinné table: str a column: str; bez defaultů a bez runtime validace. Implicitní op.get_bind.

**Výstup:** bool; True pouze podle přítomnosti pojmenovaného objektu, False při jeho absenci. U sloupce/indexu chybějící tabulka vede k False.

**Postup a větve:** sa.inspect(op.get_bind()) získá inspektor. has_table, při True potom get_columns a any podle jména column/COLUMN. Při chybějící tabulce návrat před čtením jejího seznamu.

**Potenciální účinky:** Při volání může číst systémový katalog. Nemá vlastní schémový/datový zápis, nečte klinické řádky a nevykonává doménovou službu.

**Chyby a meze:** Inspekční či DB chyby se propagují. Jméno nedokládá správné typy/defaulty/obsah/constraints; u indexu neověřuje ani unique, pořadí nebo seznam sloupců. Při chybě není náhradní True/False.

**Volající a návaznosti:** Přímo jej volají upgrade a downgrade modulu 0093_o111_o112_zaloha_skore_a_senzor_neni pro dvě dvojice tabulka/sloupec v COLUMNS. Sám volá inspekční API; jeho generátor zachycuje parametr column.

**Čas a souběh:** Synchronní čtení viditelného katalogu, bez await/retry/commitu. Výsledek není atomický check-and-act zámek ani garance, že jiná správa do následného DDL schéma nezmění.

| Parametr | Typ a povinnost | Význam a validace | Příklad NOT_EXECUTED |
|---|---|---|---|
| `table` | `str`, povinný, bez defaultu, ne Optional | Název tabulky pro Inspector.has_table/get_columns; předává jej COLUMNS nebo TABLE. Samotný helper neověřuje typ, neprázdnost ani povolený seznam. Anotace není runtime validátor. Jednotka: SQL identifikátor, bez jednotky. | `oura_daily_sleep` |
| `column` | `str`, povinný, bez defaultu, ne Optional | Jméno hledané v reflektovaných sloupcích; předává jej konkrétní položka COLUMNS. Samotný helper neověřuje typ, neprázdnost ani povolený seznam. Anotace není runtime validátor. Jednotka: SQL identifikátor, bez jednotky. | `score_legacy_readiness` |

**Příklady a ověření:** MIG-CI-23, MIG-CI-24, MIG-CI-41, MIG-CI-42, MIG-CI-43 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-5899adc11764ae6c"></a>
### 0093 · `upgrade`

ID `SYMBOL-5899adc11764ae6c` · rozsah 87–93.

```python
def upgrade() -> None:
```

**Účel:** Přidá prostor pro zálohu původního skóre Oury a čas první známé nepřítomnosti Libre senzoru.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Dvě existující cílové tabulky a deklarovaný COLUMNS; každý helper dostane konkrétní str table a column.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** COLUMNS prochází dopředu: nejprve oura_daily_sleep.score_legacy_readiness Integer, potom libre_connections.sensor_absent_since DateTime(timezone=True). Pro každou dvojici table/column po vlastním guardu případně ADD nullable pole s komentářem.

**Potenciální účinky:** Může změnit dvě tabulky, bez defaultů a backfillu. Nekopíruje staré score, nevolá Oura API, neobnovuje skóre a nespouští Libre poller ani označování měření.

**Chyby a meze:** Chybějící tabulka je False a následný ADD může selhat. Stejnojmenný špatný typ se přeskočí. Výjimka u pozdější položky nastane až po vystavení dřívějších operací; jejich trvalost není bez vnější transakce určena. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0093 / down_revision 0092; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model OuraDailySleep / LibreConnection později používá oura_sync_service._zalohuj_historickou_pripravenost; opravný skript; LibreLinkUpPoller._with_absence; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronní pořadí Oura → Libre, nikoli paralelní operace. Žádná pauza mezi poli, žádný vlastní retry/commit; aktuální sensor_absent_since čas migrace nevyplňuje. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-25, MIG-CI-26, MIG-CI-41, MIG-CI-42, MIG-CI-43 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-1447a1e5e8e09336"></a>
### 0093 · `downgrade`

ID `SYMBOL-1447a1e5e8e09336` · rozsah 96–99.

```python
def downgrade() -> None:
```

**Účel:** Odstraní čas nepřítomnosti senzoru a uloženou záložní připravenost Oury.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Aktivní bind a deklarované dvě cílové dvojice; objekty mohou být přítomné nezávisle.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** Projde reversed(COLUMNS): nejdřív Libre sensor_absent_since, potom Oura score_legacy_readiness; každé pole odstraní jen při shodě jména.

**Potenciální účinky:** Ztratí oba uložené údaje, včetně případné jediné zálohy starého čísla. Neprovádí UPDATE score ze zálohy, nečte JSON zálohu a nemění fyzický senzor nebo již uložená CGM měření.

**Chyby a meze:** Návrat skóre není součástí těla. Odstraněním sensor_absent_since se samo neprovede nové označení historie; výsledek závisí na kompatibilním kódu. Žádná záruka obnovy hodnot po novém upgrade. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0093 / down_revision 0092; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model OuraDailySleep / LibreConnection později používá oura_sync_service._zalohuj_historickou_pripravenost; opravný skript; LibreLinkUpPoller._with_absence; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronně Libre → Oura. Chyba první operace může zabránit druhé; žádná místní kompenzace, přepočet nebo čekání na návrat senzoru. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-27, MIG-CI-28, MIG-CI-41, MIG-CI-42, MIG-CI-43 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

## Revize 0094

Zdroj `backend/migrations/versions/0094_model_shadow_anchor.py`, celý 76 řádků, SHA256 `0e34491d9382cf27bd55b3d05b12551c1ebd2a41ec2ed23cd811b16f93a4800c`.

<a id="symbol-fb94840eadae9ee0"></a>
### 0094 · `_column_exists`

ID `SYMBOL-fb94840eadae9ee0` · rozsah 53–57.

```python
def _column_exists(table: str, column: str) -> bool:
```

**Účel:** Zjistí existenci sloupce předaného parametry table/column pro guard migrační větve.

**Vstupy a předpoklady:** Povinné table: str a column: str; bez defaultů a bez runtime validace. Implicitní op.get_bind.

**Výstup:** bool; True pouze podle přítomnosti pojmenovaného objektu, False při jeho absenci. U sloupce/indexu chybějící tabulka vede k False.

**Postup a větve:** sa.inspect(op.get_bind()) získá inspektor. has_table, při True potom get_columns a any podle jména column/COLUMN. Při chybějící tabulce návrat před čtením jejího seznamu.

**Potenciální účinky:** Při volání může číst systémový katalog. Nemá vlastní schémový/datový zápis, nečte klinické řádky a nevykonává doménovou službu.

**Chyby a meze:** Inspekční či DB chyby se propagují. Jméno nedokládá správné typy/defaulty/obsah/constraints; u indexu neověřuje ani unique, pořadí nebo seznam sloupců. Při chybě není náhradní True/False.

**Volající a návaznosti:** Přímo jej volají upgrade a downgrade modulu 0094_model_shadow_anchor pro každé ze šesti jmen COLUMNS v TABLE=model_a_shadow_predictions. Sám volá inspekční API; jeho generátor zachycuje parametr column.

**Čas a souběh:** Synchronní čtení viditelného katalogu, bez await/retry/commitu. Výsledek není atomický check-and-act zámek ani garance, že jiná správa do následného DDL schéma nezmění.

| Parametr | Typ a povinnost | Význam a validace | Příklad NOT_EXECUTED |
|---|---|---|---|
| `table` | `str`, povinný, bez defaultu, ne Optional | Název tabulky pro Inspector.has_table/get_columns; předává jej COLUMNS nebo TABLE. Samotný helper neověřuje typ, neprázdnost ani povolený seznam. Anotace není runtime validátor. Jednotka: SQL identifikátor, bez jednotky. | `model_a_shadow_predictions` |
| `column` | `str`, povinný, bez defaultu, ne Optional | Jméno hledané v reflektovaných sloupcích; předává jej konkrétní položka COLUMNS. Samotný helper neověřuje typ, neprázdnost ani povolený seznam. Anotace není runtime validátor. Jednotka: SQL identifikátor, bez jednotky. | `anchor_decision` |

**Příklady a ověření:** MIG-CI-29, MIG-CI-30, MIG-CI-44 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-7103ee3f8cca78c9"></a>
### 0094 · `upgrade`

ID `SYMBOL-7103ee3f8cca78c9` · rozsah 60–66.

```python
def upgrade() -> None:
```

**Účel:** Připraví šest uložených kotevních atributů původu CGM rozhodnutí u shadow predikce.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Existující model_a_shadow_predictions, šest deklarací COLUMNS a aktivní Alembic bind.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** COLUMNS dopředu: anchor_decision, anchor_reading_id, anchor_source, anchor_timestamp, anchor_available_at, anchor_sensor_key_sha256. Pro každé pole samostatný helper(TABLE,column); chybějící přidá nullable s typem a komentářem.

**Potenciální účinky:** Rozšiřuje model_a_shadow_predictions, bez defaultů/backfillu a bez nových indexů/FK. Nevybírá reading, nepočítá hash/max času, nevykonává inference nebo doplnění reality.

**Chyby a meze:** String reading_id není FK; hash a čas jsou deklarovaná pole, ne DB generated expression nebo kryptografické ověření. Při chybějící tabulce první ADD může selhat; stejné jméno špatného typu se přeskočí. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0094 / down_revision 0093; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model ModelAShadowPrediction později používá model_shadow_service._anchor_columns / run_shadow_cycle / run_actual_fill; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronní smyčka v uvedeném pořadí; nečeká na +30 minut nebo příchod reality. Dřívější vystavené ADD před chybou jsou závislé na vnějším transakčním stavu; vlastní commit není. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-31, MIG-CI-32, MIG-CI-44 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

<a id="symbol-567208e535f9c68a"></a>
### 0094 · `downgrade`

ID `SYMBOL-567208e535f9c68a` · rozsah 69–72.

```python
def downgrade() -> None:
```

**Účel:** Odstraní původní kotevní fakta z uchovaných shadow řádků.

**Vstupy a předpoklady:** Žádné explicitní parametry; Alembic bind, viditelný katalog a deklarace tohoto modulu. Aktivní bind a šest deklarovaných názvů; schéma může obsahovat jen podmnožinu.

**Výstup:** None; případný guard může vést k návratu bez DDL. Nevrací naplněná data, výpočet nebo doklad bezeztrátové obnovy.

**Postup a větve:** reversed(COLUMNS): hash senzoru, available_at, timestamp, source, reading_id a decision; každé jen pokud je jméno nalezeno.

**Potenciální účinky:** Ztratí šest atributů, ale celé predikční řádky nebo původní CGM tabulku tímto tělem nemaže. Nevymýšlí nový původ a nespouští náhradní výběr zdroje.

**Chyby a meze:** Znovupřidání nullable polí nevrátí původní rozhodovací kontext. Současná služba očekávající pole potřebuje kompatibilní schéma; None/absence kotvy nejsou falešná naměřená realita. Další chyby inspektoru/op/driveru propagují bez místního catch nebo kompenzace.

**Volající a návaznosti:** Alembic podle revision 0094 / down_revision 0093; migrations/env.py::do_run_migrations / run_migrations_offline → alembic.context.run_migrations(), standardní startup pouze command.upgrade(head). Změněný model ModelAShadowPrediction později používá model_shadow_service._anchor_columns / run_shadow_cycle / run_actual_fill; služba není přímým callerem migrační funkce.

**Čas a souběh:** Synchronní obrácené pořadí, bez vlastní retry/kompenzace nebo čekání na actual-fill. Odstranění schématu a běh doplňovací úlohy jsou odlišné časové události. Vlastní funkce nemá await, commit nebo startup advisory lock. Vnější transakční obal a standardní aplikační zámek jsou samostatná doložená vrstva; libovolnou ruční správu automaticky nekoordinují.

**Příklady a ověření:** MIG-CI-33, MIG-CI-34, MIG-CI-44 v [tabulce neprovedených očekávání](../../technika/migrace-korekce-idempotence-a-kotvy.md#migrace-ci-priklady). Žádný zdejší SQL nebo aplikační běh se neprovedl.

## Schémová pole

Default „žádný“ znamená žádný deklarovaný server default; přípustnost NULL je uvedena zvlášť. U id je autoincrement=True samostatný příznak generování PK, nikoli explicitní argument server_default; konkrétní DB mechanismus zde nebyl zkoušen. U nových tabulek nejsou historické řádky seedované. Ostatní přidané sloupce nemají backfill. Číselná jednotka je význam zapisovače, SQL Float sám fyzikální jednotku nebo prahové pravidlo nevynucuje.

| Revize / tabulka.pole | Typ / NULL | Deklarovaný default / generování | Jednotka a význam | Rozsah | Příklad NOT_EXECUTED |
|---|---|---|---|---|---|
| 0090 / `isf_korekce.id` | `BigInteger`; NULL ne | `žádný; autoincrement=True` | identita řádku. Primární identita odvozené korekce. | 56–56 | `1` |
| 0090 / `isf_korekce.user_id` | `Integer`; NULL ne | `žádný` | ID účtu. Vlastník; FK users.id CASCADE. | 57–58 | `123` |
| 0090 / `isf_korekce.insulin_dose_id` | `Integer`; NULL ne | `žádný` | ID dávky. FK insulin_doses.id CASCADE, UNIQUE pro jednu odvozenou korekci na dávku. | 59–62 | `456` |
| 0090 / `isf_korekce.dose_timestamp` | `DateTime(timezone=True)`; NULL ne | `žádný` | čas s pásmem. Čas zdrojové dávky. | 63–63 | `"2026-01-01T12:00:00Z"` |
| 0090 / `isf_korekce.time_block` | `String(20)`; NULL ne | `žádný` | název časového bloku. Blok místního dne podle zapisovače; DDL nemá ENUM/CHECK jeho hodnot. | 64–65 | `"synthetic-block"` |
| 0090 / `isf_korekce.isf_value` | `Float`; NULL ne | `žádný` | mmol/l na U; význam zapisovače. Odvozená citlivost, nikoli ručně nastavený ISF nebo migrací spočtená hodnota. | 66–67 | `2.0` |
| 0090 / `isf_korekce.cgm_drop` | `Float`; NULL ne | `žádný` | mmol/l. Uložený rozdíl CGM v hodnoticím okně. | 68–68 | `1.0` |
| 0090 / `isf_korekce.insulin_acted` | `Float`; NULL ne | `žádný` | U. Uložené modelované množství účinku inzulinu v U: IOB(start) + zaznamenané rychlé dávky v (start,end] − IOB(end). Nejde o přímo naměřený fyziologický účinek ani prosté množství jediné dávky; migrace tento model nepočítá. | 69–70 | `0.5` |
| 0090 / `isf_korekce.dose_amount` | `Float`; NULL ne | `žádný` | U. Množství zdrojové dávky. | 71–71 | `1.0` |
| 0090 / `isf_korekce.baseline_cgm` | `Float`; NULL ne | `žádný` | mmol/l. Výchozí hodnota CGM hodnoticího okna. | 72–72 | `8.0` |
| 0090 / `isf_korekce.end_cgm` | `Float`; NULL ne | `žádný` | mmol/l. Koncová hodnota CGM hodnoticího okna. | 73–73 | `7.0` |
| 0090 / `isf_korekce.cgm_coverage` | `Float`; NULL ne | `žádný` | podíl času 0–1; DDL rozsah nekontroluje. Uložené pokrytí okna; prahová pravidla nejsou DB CHECK této migrace. | 74–75 | `0.9` |
| 0090 / `isf_korekce.cgm_source` | `String(50)`; NULL ano | `žádný` | klíč zdroje. Označení zdroje uloženého výpočtu. | 76–76 | `null` |
| 0090 / `isf_korekce.calculated_at` | `DateTime(timezone=True)`; NULL ne | `"now()"` | DB časový údaj. Serverový INSERT default; migrace netvrdí uskutečnění výpočtu. | 77–78 | `"2026-01-01T15:00:00Z"` |
| 0091 / `rescue_events.idempotency_key` | `String(100)`; NULL ano | `žádný` | klientská identita události. Nullable stabilní klíč od klienta, jedinečnost je v indexu společně s user_id. | 73–81 | `"synthetic-rescue-key"` |
| 0092 / `supply_operation_receipts.id` | `Integer`; NULL ne | `žádný; autoincrement=True` | ID účtenky. Primární identita účtenky. | 58–58 | `1` |
| 0092 / `supply_operation_receipts.supply_id` | `Integer`; NULL ne | `žádný` | ID zásoby. FK user_supplies.id CASCADE; vlastnictví ověřuje služba přes zásobu. | 59–64 | `123` |
| 0092 / `supply_operation_receipts.idempotency_key` | `String(100)`; NULL ne | `žádný` | klientský klíč operace. Povinný klíč, UNIQUE spolu se supply_id. | 65–70 | `"synthetic-supply-key"` |
| 0092 / `supply_operation_receipts.operation` | `String(20)`; NULL ne | `žádný` | druh operace. Aplikace používá consume/restock; DDL nemá CHECK výčtu. | 71–71 | `"consume"` |
| 0092 / `supply_operation_receipts.amount` | `Float`; NULL ne | `žádný` | stejná jednotka jako quantity příslušné zásoby; DDL ji nekóduje. Požadované množství operace na účtence. Caller může změnu zásoby omezit clampem na 0 nebo 10000, proto amount není nutně skutečný rozdíl zásoby ani její konečné quantity. | 72–72 | `1.0` |
| 0092 / `supply_operation_receipts.created_at` | `DateTime(timezone=True)`; NULL ne | `"now()"` | DB časový údaj. Serverový INSERT default pro účtenku. | 73–78 | `"2026-01-01T12:00:00Z"` |
| 0093 / `oura_daily_sleep.score_legacy_readiness` | `Integer`; NULL ano | `žádný` | původní skóre připravenosti, index bez fyzikální jednotky. Místo pro staré číslo před opravou; migrace jej nekopíruje. Současný sync i opravný skript mohou zálohu vyplnit podle svých podmínek. | 65–70 | `83` |
| 0093 / `libre_connections.sensor_absent_since` | `DateTime(timezone=True)`; NULL ano | `žádný` | čas s pásmem. Kdy server poprvé poznal nepřítomný senzor. NULL může znamenat přítomen nebo neznámo; migrace stav nezjišťuje. | 71–76 | `null` |
| 0094 / `model_a_shadow_predictions.anchor_decision` | `String(64)`; NULL ano | `žádný` | důvod rozhodnutí. Důvod výběru/abstence v okamžiku predikce; None neprokazuje současný výběr. | 38–39 | `null` |
| 0094 / `model_a_shadow_predictions.anchor_reading_id` | `String(64)`; NULL ano | `žádný` | textové ID CGM bodu. Textový odkaz na zvolený bod, bez FK deklarace v této migraci. | 40–41 | `null` |
| 0094 / `model_a_shadow_predictions.anchor_source` | `String(50)`; NULL ano | `žádný` | klíč zdroje. Zdroj původního zvoleného bodu. | 42–43 | `null` |
| 0094 / `model_a_shadow_predictions.anchor_timestamp` | `DateTime(timezone=True)`; NULL ano | `žádný` | čas měření s pásmem. Čas původního bodu; není to čas příjmu. | 44–45 | `null` |
| 0094 / `model_a_shadow_predictions.anchor_available_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | čas dostupnosti s pásmem. Zapisovač odvozuje max(timestamp,created_at); DDL není generated výraz. | 46–47 | `null` |
| 0094 / `model_a_shadow_predictions.anchor_sensor_key_sha256` | `String(64)`; NULL ano | `žádný` | textový SHA-256 otisk. Otisk klíče senzoru vypočtený službou; DDL hash nepočítá a nemá HEX/length=64 CHECK. | 48–49 | `null` |

## Indexy a constraints

| Revize | Druh / jméno | Sloupce | Význam | Rozsah |
|---|---|---|---|---|
| 0090 | PK / `id` | `id` | BigInteger autoincrement. | 56–56 |
| 0090 | FK / `users.id` | `user_id` | ON DELETE CASCADE. | 57–58 |
| 0090 | FK / `insulin_doses.id` | `insulin_dose_id` | ON DELETE CASCADE. | 59–62 |
| 0090 | UNIQUE / `uq_isf_korekce_dose` | `insulin_dose_id` | Jedna uložená korekce na dávku; ne validace klinických pravidel. | 79–79 |
| 0090 | INDEX / `ix_isf_korekce_user_ts` | `user_id, dose_timestamp` | Neunikátní index času korekcí vlastníka. | 81–81 |
| 0091 | UNIQUE INDEX / `uq_rescue_events_user_idempotency_key` | `user_id, idempotency_key` | Klíč události v rámci vlastníka; nullable klíč nepovinného klienta. | 83–83 |
| 0092 | PK / `id` | `id` | Integer autoincrement. | 58–58 |
| 0092 | FK / `user_supplies.id` | `supply_id` | ON DELETE CASCADE do účtenek po smazání zásoby. | 59–64 |
| 0092 | UNIQUE / `uq_supply_operation_receipts_supply_key` | `supply_id, idempotency_key` | Klíč v rámci jedné zásoby. | 79–79 |

0093 a 0094 nepřidávají nové indexy nebo CHECK. 0091 kontroluje existenci indexu podle jména, nikoli podle obsahu sloupců/unique. Po ztrátě dat v odstraňovaných sloupcích/tabulkách se hodnoty prostým přidáním schématu nevracejí.

## Modulové deklarace

| Revize | Deklarace | Hodnota | Význam |
|---|---|---|---|
| 0090 | `revision` | `"0090"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0090 | `down_revision` | `"0089"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0090 | `branch_labels` | `null` | Žádná explicitní další větev/závislost. |
| 0090 | `depends_on` | `null` | Žádná explicitní další větev/závislost. |
| 0090 | `TABLE` | `"isf_korekce"` | Pevný SQL název používaný tělem. |
| 0090 | `INDEX` | `"ix_isf_korekce_user_ts"` | Pevný SQL název používaný tělem. |
| 0091 | `revision` | `"0091"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0091 | `down_revision` | `"0090"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0091 | `branch_labels` | `null` | Žádná explicitní další větev/závislost. |
| 0091 | `depends_on` | `null` | Žádná explicitní další větev/závislost. |
| 0091 | `TABLE` | `"rescue_events"` | Pevný SQL název používaný tělem. |
| 0091 | `COLUMN` | `"idempotency_key"` | Pevný SQL název používaný tělem. |
| 0091 | `INDEX` | `"uq_rescue_events_user_idempotency_key"` | Pevný SQL název používaný tělem. |
| 0092 | `revision` | `"0092"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0092 | `down_revision` | `"0091"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0092 | `branch_labels` | `null` | Žádná explicitní další větev/závislost. |
| 0092 | `depends_on` | `null` | Žádná explicitní další větev/závislost. |
| 0092 | `TABLE` | `"supply_operation_receipts"` | Pevný SQL název používaný tělem. |
| 0092 | `UNIQUE` | `"uq_supply_operation_receipts_supply_key"` | Pevný SQL název používaný tělem. |
| 0093 | `revision` | `"0093"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0093 | `down_revision` | `"0092"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0093 | `branch_labels` | `null` | Žádná explicitní další větev/závislost. |
| 0093 | `depends_on` | `null` | Žádná explicitní další větev/závislost. |
| 0093 | `COLUMNS` | `[{"table": "oura_daily_sleep", "column": "score_legacy_readiness", "type": "Integer"}, {"table": "libre_connections", "column": "sensor_absent_since", "type": "DateTime(timezone=True)"}]` | Seřazené deklarace pole/typ/komentář; upgrade dopředu, downgrade obráceně. Nejde o další funkce. |
| 0094 | `revision` | `"0094"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0094 | `down_revision` | `"0093"` | Identita a přímá návaznost Alembicu, nikoli zjištěný stav DB. |
| 0094 | `branch_labels` | `null` | Žádná explicitní další větev/závislost. |
| 0094 | `depends_on` | `null` | Žádná explicitní další větev/závislost. |
| 0094 | `TABLE` | `"model_a_shadow_predictions"` | Pevný SQL název používaný tělem. |
| 0094 | `COLUMNS` | `[{"column": "anchor_decision", "type": "String(64)"}, {"column": "anchor_reading_id", "type": "String(64)"}, {"column": "anchor_source", "type": "String(50)"}, {"column": "anchor_timestamp", "type": "DateTime(timezone=True)"}, {"column": "anchor_available_at", "type": "DateTime(timezone=True)"}, {"column": "anchor_sensor_key_sha256", "type": "String(64)"}]` | Seřazené deklarace pole/typ/komentář; upgrade dopředu, downgrade obráceně. Nejde o další funkce. |

## Vnitřní role

0091 má dva lazy generátory pro `any`: první postupně vyhodnocuje `c["name"] == COLUMN` nad `get_columns(TABLE)` s `COLUMN="idempotency_key"`, druhý `i["name"] == INDEX` nad `get_indexes(TABLE)` s `INDEX="uq_rescue_events_user_idempotency_key"`. V 0093 a 0094 se `c["name"] == column` vyhodnocuje nad `get_columns(table)` a zachycuje parametr `column` konkrétního volání. Generátor postupně vydává Booleany; první True ukončí spotřebu v `any`. DDL neprovádí, katalogové I/O obstará inspektor. Jde o čtyři překryvné role helperů, nikoli další raw funkce nebo async callbacky.
