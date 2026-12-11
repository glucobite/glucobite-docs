# Reference migrací wearables 0077–0085

[Rozcestník](../README.md) · [Technický průchod a neprovedené příklady](../../technika/migrace-wearables-a-reportu.md) · [Start serveru](../../technika/start-serveru.md)

Devět celých vlastních zdrojů má 23 již existujících inventurních identit. Každá zde má vlastní osmiosou kartu, přesný prototyp a otisk zdroje. Všechny funkce nemají explicitní parametry; implicitně používají Alembic kontext a aktuální schéma. Čtyři generátorové predikáty jsou vnitřní role helperů, nikoli další funkce. Následujících 59 schémových položek, 48 modulových deklarací a 13 indexových/constraint položek se k počtu funkcí nepřičítá.

**Druh důkazu:** současný zdroj a manuální rozbor; žádný nový import, parser, SQL, databáze nebo test. Staré raw identity a inventura stejného SHA jsou zachovány. Nejde o doklad aplikované migrace na konkrétní instanci. Pro provozní stav slouží [samostatná evidence vydání](../../zmeny/vydani.md).

## Revize 0077

Zdroj: `backend/migrations/versions/0077_garmin_pair_reverse.py` (141 řádků). SHA256: `5e473acd15b88c87cfa55b03d6550da30cbec8860a0f40fb658dfb5ac64e3e8b`.

<a id="symbol-75d9dad5a87f9387"></a>
### 0077 · `upgrade`

ID `SYMBOL-75d9dad5a87f9387` · zdrojový rozsah 80–122.

```python
def upgrade() -> None:
```

**Účel:** Připraví krátkodobé párovací kódy na vznik na hodinkách ještě před přiřazením uživatele.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Existující garmin_pair_codes z předchozího schématu; oprávnění DELETE/ALTER/CREATE INDEX. user_id má typ Integer a nové sloupce/index ještě neexistují.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Při dosažení konce těla jsou vystavené postupné schémové/datové operace.

**Postup a větve:** Provede nepodmíněný DELETE celé garmin_pair_codes. Přidá device_id, device_model, claimed_at; dovolí NULL v user_id a nakonec vytvoří ix_garmin_pair_codes_device_id. device_id má trvalý serverový default legacy-app.

**Potenciální účinky při volání:** Může smazat všechna rozdělaná párování včetně dosud platných kódů a měnit schéma tabulky. Nevydává zařízení token, neodpojuje existující device_tokens a neposílá síťovou zprávu hodinkám.

**Chyby a meze:** Nemá has_table/has_column ani IF EXISTS. Samostatné opětovné volání může po DELETE narazit na již přítomný sloupec. Poznámka o krátké platnosti není podmínkou DELETE. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Dynamicky Alembic revision 0077 (down_revision 0076); migrations/env.py::context.run_migrations. Aplikační start volá command.upgrade(head) přes executor. Změněné schéma později používá backend/services/garmin_pair_service.py::_insert_init_code; tato služba není přímým volajícím migrační funkce.

**Čas a souběh:** Synchronně DELETE → tři ADD COLUMN → nullable user_id → index. Nečeká na expiraci kódů; souběžné párování není chráněno místním aplikačním zámkem. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-01, MIG-EX-24, MIG-EX-25 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-c4452f2b7dc24186"></a>
### 0077 · `downgrade`

ID `SYMBOL-c4452f2b7dc24186` · zdrojový rozsah 125–141.

```python
def downgrade() -> None:
```

**Účel:** Vrátí tvar párovací tabulky k cestě s povinným uživatelem za cenu zahození současných kódů.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Tabulka ve tvaru po 0077 včetně nového indexu a tří sloupců; oprávnění pro DELETE a DDL.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Při dosažení konce těla jsou vystavené postupné schémové/datové operace.

**Postup a větve:** DELETE všech řádků předchází DROP INDEX, obnovení NOT NULL user_id a odstranění claimed_at, device_model, device_id v tomto pořadí.

**Potenciální účinky při volání:** Zničí aktuální párovací řádky a nové atributy. Nevrátí kódy smazané upgradem, nevrací jejich předchozí přiřazení a nerevokuje už vydané device tokeny.

**Chyby a meze:** Bez existence guardů. Změna tvaru není obnova obsahu; tabulka musí být pro ALTER dostupná. Případný nový INSERT z jiného procesu může závodit se změnou nullability. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Alembic při downgrade revize 0077 směrem na 0076, prostřednictvím migrations/env.py::context.run_migrations. Standardní startup volá pouze command.upgrade(..., "head"), tuto sestupnou funkci tedy jeho průchod nevybírá. Dnešní GarminPairCode a nová párovací služba vyžadují právě odebíraná pole; _insert_init_code není přímý caller a není po tomto kroku převeden na staré schéma.

**Čas a souběh:** Synchronně nejprve odstraní i řádky s NULL user_id, teprve potom vyžaduje NOT NULL. Žádná čekací lhůta, retry ani vlastní commit. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-02, MIG-EX-24, MIG-EX-25 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

## Revize 0078

Zdroj: `backend/migrations/versions/0078_wearable_daily_metrics.py` (166 řádků). SHA256: `3ea93929b392b17c2d6809ee91e0a3d28364ee25c433fb5d6860267942361b14`.

<a id="symbol-22574839408ada22"></a>
### 0078 · `upgrade`

ID `SYMBOL-22574839408ada22` · zdrojový rozsah 130–155.

```python
def upgrade() -> None:
```

**Účel:** Přidá úložiště sedmi denních Garmin metrik a index pro hledání nově přijatých CIQ vzorků.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Existující garmin_daily_data včetně calories a garmin_ciq_samples včetně user_id a created_at; sedm polí a cílový index dosud chybí.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Při dosažení konce těla jsou vystavené postupné schémové/datové operace.

**Postup a větve:** V pořadí _NEW_COLUMNS přidá sedm nullable polí s komentáři; změní COMMENT existujícího calories; vytvoří neunikátní ix_garmin_ciq_samples_user_created na user_id, created_at.

**Potenciální účinky při volání:** Provádí DDL a změnu komentáře, neagreguje ani nebackfilluje měření. Nezakládá novou tabulku a nemění uložené JWT či souhlasy.

**Chyby a meze:** Bez existence guardu. Nullable pole bez defaultu nejsou příslib okamžitého dokončení nebo absence zámků. Komentáře o klinické interpretaci nejsou validací metrik nebo modelu. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Dynamicky Alembic revision 0078 (down_revision 0077); migrations/env.py::context.run_migrations. Aplikační start volá command.upgrade(head) přes executor. Změněné schéma později používá backend/services/garmin_service.py::GarminService.aggregate_realtime_to_daily; tato služba není přímým volajícím migrační funkce. Současný agregátor vybírá lokální den podle user_profiles.timezone s fallback Europe/Prague; starší migrační komentář o pražském dni nevymezuje dnešní jedinou časovou zónu. Migrace agregátor nevolá.

**Čas a souběh:** Synchronní cyklus sedmi ADD COLUMN → COMMENT → běžný CREATE INDEX. V kódu není concurrently=True; délka závisí na DB a datech, žádný místní timeout či retry. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-03, MIG-EX-26, MIG-EX-27, MIG-PEER-43 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-016e27b0024691df"></a>
### 0078 · `downgrade`

ID `SYMBOL-016e27b0024691df` · zdrojový rozsah 158–166.

```python
def downgrade() -> None:
```

**Účel:** Odstraní sedm rozšířených denních polí a přírůstkový index, aniž by odstranil zdrojovou tabulku vzorků.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Index a sedm polí ve schématu po 0078; existující denní i CIQ tabulka.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Při dosažení konce těla jsou vystavené postupné schémové/datové operace.

**Postup a větve:** Nejdřív DROP ix_garmin_ciq_samples_user_created, pak DROP COLUMN pro sedm názvů v reversed(_NEW_COLUMNS). calories se nemaže a jeho změněný komentář se nevrací.

**Potenciální účinky při volání:** Ztratí hodnoty v odstraňovaných denních sloupcích. Zachová garmin_ciq_samples a ostatní denní pole; neprovádí novou agregaci ani obnovu dat.

**Chyby a meze:** Nemá guard. Možnost budoucí reagregace je podmíněná zachovanými zdrojovými vzorky a kompatibilní službou; není vlastností downgrade. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Alembic při downgrade revize 0078 směrem na 0077, prostřednictvím migrations/env.py::context.run_migrations. Standardní startup volá pouze command.upgrade(..., "head"), tuto sestupnou funkci tedy jeho průchod nevybírá. Dnešní GarminDailyData i aggregate_realtime_to_daily používají odebíraná pole; agregátor není caller a není po tomto kroku automaticky použitelný.

**Čas a souběh:** Synchronně index před sloupci; sloupce mizí v opačném pořadí deklarace. Další pokus může selhat na již chybějícím objektu; souběžní čtenáři vyžadující pole mohou selhat. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-04, MIG-EX-26, MIG-EX-27 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

## Revize 0079

Zdroj: `backend/migrations/versions/0079_device_monitor_heartbeat.py` (172 řádků). SHA256: `36f2fbca120b532dd7413c6922435430715977e682e46b112191bc982cec2dcb`.

<a id="symbol-0b021a7faec09ff5"></a>
### 0079 · `upgrade`

ID `SYMBOL-0b021a7faec09ff5` · zdrojový rozsah 59–161.

```python
def upgrade() -> None:
```

**Účel:** Založí místo pro poslední provozní stav každé mobilní instalace.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Existující users.id a dosud nepřítomná tabulka. received_at bude mít server default, případné pozdější hodnoty supplied aplikací jsou mimo tuto funkci.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Při dosažení konce těla jsou vystavené postupné schémové/datové operace.

**Postup a větve:** CREATE TABLE device_monitor_heartbeats definuje primární id, user_id s FK CASCADE, device_id, received_at s now(), nullable provozní pole a UNIQUE(user_id,device_id). Poté vytvoří index na user_id a na received_at.

**Potenciální účinky při volání:** Vytváří prázdnou tabulku a dva indexy; nevkládá první tep, nevytváří plánovač a nezapíná alarmy telefonu.

**Chyby a meze:** CREATE není guardované. UNIQUE omezuje kombinaci účtu a instalace, nikoli počet instalací ani celkový objem tabulky. Absence Float sama není zárukou anonymizace. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Dynamicky Alembic revision 0079 (down_revision 0078); migrations/env.py::context.run_migrations. Aplikační start volá command.upgrade(head) přes executor. Změněné schéma později používá backend/services/monitor_heartbeat_service.py::record_heartbeat; tato služba není přímým volajícím migrační funkce.

**Čas a souběh:** Synchronně tabulka s constraints → index user → index received. Opakované zavolání mimo správu Alembicu není idempotentní. Žádná 30minutová perioda se zde nespouští. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-05, MIG-EX-28, MIG-PEER-44 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-738b17560480b11b"></a>
### 0079 · `downgrade`

ID `SYMBOL-738b17560480b11b` · zdrojový rozsah 164–167.

```python
def downgrade() -> None:
```

**Účel:** Odstraní úložiště posledního provozního tepu.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Existující tabulka a oba pojmenované indexy; pro delší downgrade musí dříve proběhnout vyšší revize včetně 0085 opačným směrem.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Při dosažení konce těla jsou vystavené postupné schémové/datové operace.

**Postup a větve:** Smaže index received_at, index user_id a nakonec celou device_monitor_heartbeats.

**Potenciální účinky při volání:** Ztratí všechny uložené tepy a jejich technická pole. Nedotýká se users nebo glucose_readings a neodebírá fyzická oprávnění v telefonu.

**Chyby a meze:** Bez guardů; další heartbeat nenapraví chybějící tabulku. Nový tep může znovu vytvořit pouze aktuální stav po obnovení schématu, ne historii smazaných řádků. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Alembic při downgrade revize 0079 směrem na 0078, prostřednictvím migrations/env.py::context.run_migrations. Standardní startup volá pouze command.upgrade(..., "head"), tuto sestupnou funkci tedy jeho průchod nevybírá. Dnešní DeviceMonitorHeartbeat a record_heartbeat očekávají tuto tabulku; služba není caller a sama tabulku znovu nevytvoří.

**Čas a souběh:** Synchronní DROP dvou indexů → DROP TABLE. Souběžný zapisovač se může střetnout s DDL; funkce nepozastavuje příjem ani scheduler. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-06, MIG-EX-28 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

## Revize 0080

Zdroj: `backend/migrations/versions/0080_device_token_widget_version.py` (103 řádků). SHA256: `508abd7fe91a699c34cb7ee4c08fedbdaebcd019a0d65885ff2309815d09e912`.

<a id="symbol-36ee72437a94de21"></a>
### 0080 · `upgrade`

ID `SYMBOL-36ee72437a94de21` · zdrojový rozsah 72–98.

```python
def upgrade() -> None:
```

**Účel:** Umožní uložit nahlášenou verzi widgetu společně se stářím této informace.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Existující device_tokens bez obou nových sloupců; oprávnění ALTER. Staré řádky nemají zpětně doplněnou konkrétní verzi.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Při dosažení konce těla jsou vystavené postupné schémové/datové operace.

**Postup a větve:** Přidá widget_version jako nullable String(32), poté widget_version_at jako nullable DateTime(timezone=True), obojí bez server defaultu.

**Potenciální účinky při volání:** Mění pouze tvar device_tokens. Nevkládá hlášenou verzi, neinstaluje widget, nevydává token a nemění expiraci JWT.

**Chyby a meze:** Bez existence guardů a bez SQL CHECK semver. Dnešní validaci provádí record_widget_version, ne migrace; model s novými poli potřebuje hotové schéma. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Dynamicky Alembic revision 0080 (down_revision 0079); migrations/env.py::context.run_migrations. Aplikační start volá command.upgrade(head) přes executor. Změněné schéma později používá backend/services/device_token_service.py::record_widget_version; tato služba není přímým volajícím migrační funkce.

**Čas a souběh:** Synchronně textové pole → časové pole. Žádný 24hodinový refresh ani pětiminutový cyklus se zde neprovádí; to je vlastnost aplikačního zapisovače. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-07, MIG-EX-29 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-436eede05ed3219f"></a>
### 0080 · `downgrade`

ID `SYMBOL-436eede05ed3219f` · zdrojový rozsah 101–103.

```python
def downgrade() -> None:
```

**Účel:** Odstraní evidenci verze widgetu, přičemž vlastní tokenová evidence zůstane.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Existující device_tokens s oběma sloupci.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Při dosažení konce těla jsou vystavené postupné schémové/datové operace.

**Postup a větve:** DROP COLUMN widget_version_at následovaný DROP COLUMN widget_version.

**Potenciální účinky při volání:** Zničí poslední nahlášenou verzi i její čas. Neodvolá token ani nezmění nainstalovaný software hodinek.

**Chyby a meze:** Bez guardu; návrat image nevrací odstraněné hodnoty. Další hlášení vyžaduje schéma znovu schopné obě pole uložit. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Alembic při downgrade revize 0080 směrem na 0079, prostřednictvím migrations/env.py::context.run_migrations. Standardní startup volá pouze command.upgrade(..., "head"), tuto sestupnou funkci tedy jeho průchod nevybírá. Dnešní DeviceToken a record_widget_version očekávají oba sloupce; služba není caller a její catch nedokládá úspěch navazujícího batch commitu nad chybějícím schématem.

**Čas a souběh:** Synchronní odstranění času před hodnotou. Nečeká na další cyklus a nepokouší se zachovat verzi mimo tabulku. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-08, MIG-EX-29 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

## Revize 0081

Zdroj: `backend/migrations/versions/0081_user_data_sources.py` (171 řádků). SHA256: `ff89c743a1f7b68fa8d0c73faa9d0d296b2777d103b9b2d321cc501ce23fe55c`.

<a id="symbol-66ed3775afe691d3"></a>
### 0081 · `_table_exists`

ID `SYMBOL-66ed3775afe691d3` · zdrojový rozsah 82–83.

```python
def _table_exists() -> bool:
```

**Účel:** Zjistí přítomnost user_data_sources.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní op.get_bind(), jeho dostupný katalog a konstanty TABLE=user_data_sources.

**Výstup:** bool; True znamená pouze přítomnost pojmenované tabulky.

**Postup a větve:** sa.inspect(op.get_bind()).has_table(TABLE).

**Potenciální účinky při volání:** Může číst systémový katalog přes aktivní databázové spojení; žádné vlastní DDL/DML, zápis ani změna měření. V tomto dokumentačním běhu tato introspekce nebyla vykonána.

**Chyby a meze:** Chyby získání bindu, nepodporované inspekce nebo databázového přístupu propaguje bez catch/fallbacku. Neověřuje typ, nullability, defaulty, constraints, data nebo oprávnění telefonu. Nepřítomnost tabulky není oprava tabulky.

**Volající a návaznosti:** Lokální upgrade a downgrade revize 0081; sa.inspect/op.get_bind a Inspector.has_table.

**Čas a souběh:** Synchronní dotaz na aktuálně viditelný katalog. Výsledek není rezervace názvu ani atomický check-and-act zámek; další DDL může mezi dotazem a použitím změnit schéma. Nevytváří await, úlohu, retry ani commit.

**Příklady a ověření:** MIG-EX-09, MIG-EX-30, MIG-EX-31, MIG-EX-32 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-ec60b2a6e047b2f8"></a>
### 0081 · `upgrade`

ID `SYMBOL-ec60b2a6e047b2f8` · zdrojový rozsah 86–159.

```python
def upgrade() -> None:
```

**Účel:** Vytvoří samostatný prostor pro uživatelův záměr používat jednotlivé zdroje.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Implicitní katalog aktuálního bindu a users.id. Pokud tabulka chybí, potřebuje DDL oprávnění; pokud existuje, obsah ani strukturu neověřuje.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při již existujícím objektu.

**Postup a větve:** Při _table_exists()==True ihned vrátí None. Jinak CREATE TABLE se sedmi sloupci, FK na users, UNIQUE(user_id,source_key), CHECK intent a CHECK set_by; potom index user_id.

**Potenciální účinky při volání:** Vytvoří prázdnou tabulku a index. Neodhaduje vůli z tokenů, nepřidává výchozí řádky a nemění připojení Oury nebo Garminu.

**Chyby a meze:** Guard kontroluje jen existenci tabulky. Již přítomná neúplná tabulka se nedoplní o index/constraint/sloupce. updated_at má insert default, nemá zde update trigger. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Dynamicky Alembic revision 0081 (down_revision 0080); migrations/env.py::context.run_migrations. Aplikační start volá command.upgrade(head) přes executor. Změněné schéma později používá backend/routers/data_sources.py::put_data_sources; tato služba není přímým volajícím migrační funkce.

**Čas a souběh:** Synchronně introspekce → případný návrat, nebo CREATE a index. Mezi kontrolou a vytvořením není vlastní zámek; dvě nezávislá volání mohou obě vidět absenci. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-10, MIG-EX-30, MIG-EX-31, MIG-EX-32, MIG-PEER-44 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-8f1a3d6e86029731"></a>
### 0081 · `downgrade`

ID `SYMBOL-8f1a3d6e86029731` · zdrojový rozsah 162–166.

```python
def downgrade() -> None:
```

**Účel:** Odstraní uložené záměry zdrojů včetně jejich původu a časů.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Implicitní katalog a případně tabulka s očekávaným indexem.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při chybějícím objektu.

**Postup a větve:** Pokud tabulka chybí, ihned vrátí None. Pokud existuje, odstraní index ix_user_data_sources_user a tabulku.

**Potenciální účinky při volání:** Zničí všechny intent, set_by a časové údaje. Nemění zdrojová měření ani tokeny, ale ztrácí uživatelem vyjádřenou volbu.

**Chyby a meze:** Přítomná tabulka bez očekávaného indexu může selhat při DROP INDEX. Samotné připojení neprokazuje ztracený záměr, takže jej downgrade neumí obnovit. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Alembic při downgrade revize 0081 směrem na 0080, prostřednictvím migrations/env.py::context.run_migrations. Standardní startup volá pouze command.upgrade(..., "head"), tuto sestupnou funkci tedy jeho průchod nevybírá. Dnešní UserDataSource, PUT data-sources a set_source_intent očekávají tabulku; nejsou callery downgrade a neobnoví smazané záměry.

**Čas a souběh:** Synchronní kontrola existence → index → tabulka. Kontrola není zamknutý snapshot; žádné čekání na aplikační potvrzení nebo automatická rekonstrukce. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-11, MIG-EX-30, MIG-EX-31, MIG-EX-32 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

## Revize 0082

Zdroj: `backend/migrations/versions/0082_report_token_excluded_sources.py` (103 řádků). SHA256: `fdf614fd48514ae578aa05bf0917a676eaa0a43d682cbb16146aa1936533b848`.

<a id="symbol-637d76df857e970b"></a>
### 0082 · `_column_exists`

ID `SYMBOL-637d76df857e970b` · zdrojový rozsah 69–73.

```python
def _column_exists() -> bool:
```

**Účel:** Zjistí přítomnost report_tokens.excluded_sources podle katalogu, aby upgrade/downgrade mohl přeskočit již dosaženou existenci.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní op.get_bind(), jeho dostupný katalog a konstanty TABLE=report_tokens, COLUMN=excluded_sources.

**Výstup:** bool; False při chybějící tabulce nebo chybějícím pojmenovaném sloupci, True pouze při shodě jména.

**Postup a větve:** Vytvoří Inspector; has_table(TABLE)==False vrátí False bez get_columns. Jinak any(c["name"]==COLUMN for c in insp.get_columns(TABLE)); první shoda ukončí hledání.

**Potenciální účinky při volání:** Může číst systémový katalog přes aktivní databázové spojení; žádné vlastní DDL/DML, zápis ani změna měření. V tomto dokumentačním běhu tato introspekce nebyla vykonána.

**Chyby a meze:** Chyby získání bindu, nepodporované inspekce nebo databázového přístupu propaguje bez catch/fallbacku. Neověřuje typ, nullability, defaulty, constraints, data nebo oprávnění telefonu. Nepřítomnost tabulky není oprava tabulky.

**Volající a návaznosti:** Lokální upgrade a downgrade revize 0082; sa.inspect/op.get_bind a Inspector.has_table/get_columns; generátor c je vnitřní role, ne nová raw funkce.

**Čas a souběh:** Synchronní dotaz na aktuálně viditelný katalog. Výsledek není rezervace názvu ani atomický check-and-act zámek; další DDL může mezi dotazem a použitím změnit schéma. Nevytváří await, úlohu, retry ani commit.

**Příklady a ověření:** MIG-EX-12, MIG-EX-33, MIG-EX-37 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-15f640ec456b8703"></a>
### 0082 · `upgrade`

ID `SYMBOL-15f640ec456b8703` · zdrojový rozsah 76–92.

```python
def upgrade() -> None:
```

**Účel:** Umožní přenést jednorázové vynechání zdrojů s konkrétním reportovým tokenem.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Report_tokens má existovat; guard vidí jen název. Hodnoty pole následně zapisuje exportní router.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při již existujícím objektu.

**Postup a větve:** Pokud _column_exists() vrátí True, návrat. Jinak ADD COLUMN excluded_sources JSONB NULL s komentářem; bez defaultu, constraintu nebo backfillu.

**Potenciální účinky při volání:** Přidává schémové pole. Nevytváří token, negeneruje report, nemaže měření a nezapisuje trvalou source intent volbu.

**Chyby a meze:** Pokud tabulka chybí, helper vrátí False a ADD COLUMN se přesto zkusí; tabulka se zde nevytvoří. Existující pole chybného typu je přeskočeno. JSONB samo nekontroluje klíče zdrojů. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Dynamicky Alembic revision 0082 (down_revision 0081); migrations/env.py::context.run_migrations. Aplikační start volá command.upgrade(head) přes executor. Změněné schéma později používá backend/routers/export_report.py::_validate_exclude_sources + generate_report; tato služba není přímým volajícím migrační funkce.

**Čas a souběh:** Synchronní inspekce a nejvýš jeden ADD. Nečeká na render reportu, neprochází živé tokeny a nemá místní ochranu check-and-add souběhu. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-13, MIG-EX-33, MIG-EX-37 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-570effbc9601fd77"></a>
### 0082 · `downgrade`

ID `SYMBOL-570effbc9601fd77` · zdrojový rozsah 95–98.

```python
def downgrade() -> None:
```

**Účel:** Odstraní uloženou volbu vynechání z reportových tokenů.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Katalog bindu a případný sloupec excluded_sources.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při chybějícím objektu.

**Postup a větve:** Pokud pole/tabulka chybí podle helperu, návrat; jinak DROP COLUMN excluded_sources.

**Potenciální účinky při volání:** Ztrácí výjimky konkrétních exportů. Samotné tokeny, záměry a původní metriky zůstávají; žádný odkaz se zde nerevokuje.

**Chyby a meze:** Po ztrátě sloupce nelze dřívější exportní volbu rekonstruovat z jeho NULL. Současný ORM bez sloupce může selhat, starší render může zdroje opět zahrnout; migrační funkce to neřeší. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Alembic při downgrade revize 0082 směrem na 0081, prostřednictvím migrations/env.py::context.run_migrations. Standardní startup volá pouze command.upgrade(..., "head"), tuto sestupnou funkci tedy jeho průchod nevybírá. Dnešní ReportToken, generate_report a report reader používají excluded_sources; nejsou callery downgrade. Kompatibilní aplikační kód je samostatný předpoklad.

**Čas a souběh:** Synchronní kontrola → případný DROP. Nečeká na vypršení tokenů; jejich TTL se zde nečte ani nevynucuje. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-14, MIG-EX-33, MIG-EX-37 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

## Revize 0083

Zdroj: `backend/migrations/versions/0083_oura_tokens_is_active.py` (117 řádků). SHA256: `e13c0fb311f157da1f607af8347328b2890180e99948d50a1f708ee2ecc108b3`.

<a id="symbol-c980de51cebc0017"></a>
### 0083 · `_column_exists`

ID `SYMBOL-c980de51cebc0017` · zdrojový rozsah 82–86.

```python
def _column_exists() -> bool:
```

**Účel:** Zjistí přítomnost oura_tokens.is_active podle katalogu, aby upgrade/downgrade mohl přeskočit již dosaženou existenci.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní op.get_bind(), jeho dostupný katalog a konstanty TABLE=oura_tokens, COLUMN=is_active.

**Výstup:** bool; False při chybějící tabulce nebo chybějícím pojmenovaném sloupci, True pouze při shodě jména.

**Postup a větve:** Vytvoří Inspector; has_table(TABLE)==False vrátí False bez get_columns. Jinak any(c["name"]==COLUMN for c in insp.get_columns(TABLE)); první shoda ukončí hledání.

**Potenciální účinky při volání:** Může číst systémový katalog přes aktivní databázové spojení; žádné vlastní DDL/DML, zápis ani změna měření. V tomto dokumentačním běhu tato introspekce nebyla vykonána.

**Chyby a meze:** Chyby získání bindu, nepodporované inspekce nebo databázového přístupu propaguje bez catch/fallbacku. Neověřuje typ, nullability, defaulty, constraints, data nebo oprávnění telefonu. Nepřítomnost tabulky není oprava tabulky.

**Volající a návaznosti:** Lokální upgrade a downgrade revize 0083; sa.inspect/op.get_bind a Inspector.has_table/get_columns; generátor c je vnitřní role, ne nová raw funkce.

**Čas a souběh:** Synchronní dotaz na aktuálně viditelný katalog. Výsledek není rezervace názvu ani atomický check-and-act zámek; další DDL může mezi dotazem a použitím změnit schéma. Nevytváří await, úlohu, retry ani commit.

**Příklady a ověření:** MIG-EX-15, MIG-EX-34, MIG-EX-38 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-047971c3e576fc84"></a>
### 0083 · `upgrade`

ID `SYMBOL-047971c3e576fc84` · zdrojový rozsah 89–106.

```python
def upgrade() -> None:
```

**Účel:** Zavede stavový vypínač sběru Oury při zachování uložených OAuth údajů.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Existující oura_tokens bez is_active; implicitní katalog a DDL oprávnění. Konstantní TRUE je deklarovaný DB default, nikoli pozorovaný stav skutečných účtů.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při již existujícím objektu.

**Postup a větve:** Pokud sloupec existuje podle jména, návrat; jinak přidá Boolean is_active NOT NULL se serverovým defaultem sa.true().

**Potenciální účinky při volání:** Rozšiřuje schéma s výchozím aktivním významem. Sama nepřepíná existující spojení na False, neodvolává souhlas, nedekóduje token a nevolá Oura API.

**Chyby a meze:** Při chybějící tabulce následuje neúspěšný pokus ADD. Při přítomném poli s jiným typem/defaultem nedělá opravu. Bez interpretace backendové brány se význam vypnutí nedá odvodit jen ze sloupce. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Dynamicky Alembic revision 0083 (down_revision 0082); migrations/env.py::context.run_migrations. Aplikační start volá command.upgrade(head) přes executor. Změněné schéma později používá backend/services/oura_auth_service.py::get_valid_token; tato služba není přímým volajícím migrační funkce.

**Čas a souběh:** Synchronní check → nejvýš jeden ADD s defaultem. Neukládá čas deaktivace ani nespouští pravidelný sync; souběžné schema operace nemá místně serializované. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-16, MIG-EX-34, MIG-EX-38, MIG-PEER-41 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-abab3714c44e173f"></a>
### 0083 · `downgrade`

ID `SYMBOL-abab3714c44e173f` · zdrojový rozsah 109–112.

```python
def downgrade() -> None:
```

**Účel:** Odstraní stavový vypínač Oury i uloženou informaci o deaktivaci.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Katalog bindu a případné oura_tokens.is_active.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při chybějícím objektu.

**Postup a větve:** Při nenalezeném sloupci návrat; jinak DROP COLUMN is_active.

**Potenciální účinky při volání:** Ztrácí aktivní/neaktivní rozlišení, zachovává tabulku OAuth údajů. Sám nedělá OAuth reconnect ani nemění fyzický prsten.

**Chyby a meze:** Starší služba bez vypínače může znovu použít existující token; současná služba očekávající sloupec může selhat. Downgrade sám neslibuje bezpečné obnovení sběru či původní vůle. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze. Po opětovném přidání is_active s defaultem True nemá tato migrace informaci, které dřívější řádky měly False; původní vypnutí se samo neobnoví.

**Volající a návaznosti:** Alembic při downgrade revize 0083 směrem na 0082, prostřednictvím migrations/env.py::context.run_migrations. Standardní startup volá pouze command.upgrade(..., "head"), tuto sestupnou funkci tedy jeho průchod nevybírá. Dnešní OuraToken a get_valid_token očekávají is_active; nejsou callery downgrade. Samotný drop není OAuth reconnect nebo řízené obnovení sběru.

**Čas a souběh:** Synchronní kontrola → DROP. Nečeká na dokončení probíhajícího sběru a neodvolává již předané přihlašovací údaje v běžící úloze. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-17, MIG-EX-34, MIG-EX-38, MIG-PEER-41 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

## Revize 0084

Zdroj: `backend/migrations/versions/0084_report_token_sharing_ack.py` (113 řádků). SHA256: `0bdbd50566f2df86bd58bc0b737a71575c3ef32ba93a8dae81e88f23967fe2cf`.

<a id="symbol-7e14ed1ef3257a10"></a>
### 0084 · `_column_exists`

ID `SYMBOL-7e14ed1ef3257a10` · zdrojový rozsah 79–83.

```python
def _column_exists() -> bool:
```

**Účel:** Zjistí přítomnost report_tokens.sharing_acknowledged_at podle katalogu, aby upgrade/downgrade mohl přeskočit již dosaženou existenci.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní op.get_bind(), jeho dostupný katalog a konstanty TABLE=report_tokens, COLUMN=sharing_acknowledged_at.

**Výstup:** bool; False při chybějící tabulce nebo chybějícím pojmenovaném sloupci, True pouze při shodě jména.

**Postup a větve:** Vytvoří Inspector; has_table(TABLE)==False vrátí False bez get_columns. Jinak any(c["name"]==COLUMN for c in insp.get_columns(TABLE)); první shoda ukončí hledání.

**Potenciální účinky při volání:** Může číst systémový katalog přes aktivní databázové spojení; žádné vlastní DDL/DML, zápis ani změna měření. V tomto dokumentačním běhu tato introspekce nebyla vykonána.

**Chyby a meze:** Chyby získání bindu, nepodporované inspekce nebo databázového přístupu propaguje bez catch/fallbacku. Neověřuje typ, nullability, defaulty, constraints, data nebo oprávnění telefonu. Nepřítomnost tabulky není oprava tabulky.

**Volající a návaznosti:** Lokální upgrade a downgrade revize 0084; sa.inspect/op.get_bind a Inspector.has_table/get_columns; generátor c je vnitřní role, ne nová raw funkce.

**Čas a souběh:** Synchronní dotaz na aktuálně viditelný katalog. Výsledek není rezervace názvu ani atomický check-and-act zámek; další DDL může mezi dotazem a použitím změnit schéma. Nevytváří await, úlohu, retry ani commit.

**Příklady a ověření:** MIG-EX-18, MIG-EX-35, MIG-EX-39 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-4dfa5869f60203ee"></a>
### 0084 · `upgrade`

ID `SYMBOL-4dfa5869f60203ee` · zdrojový rozsah 86–102.

```python
def upgrade() -> None:
```

**Účel:** Přidá místo pro časové doložení potvrzení jednoho sdílecího úkonu.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Existující report_tokens, katalog bindu a případné DDL oprávnění.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při již existujícím objektu.

**Postup a větve:** Existující sharing_acknowledged_at přeskočí; jinak přidá nullable DateTime(timezone=True) bez defaultu/backfillu.

**Potenciální účinky při volání:** Přidává jen schémové pole. Neuděluje globální souhlas, nevydává odkaz a nedosazuje historickým tokenům domnělé potvrzení.

**Chyby a meze:** Guard neověřuje typ ani skutečné potvrzení. Chybějící tabulka není vytvořena. NULL znamená nedoloženou informaci, ne automaticky odmítnutí; False odmítá aplikační router. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Dynamicky Alembic revision 0084 (down_revision 0083); migrations/env.py::context.run_migrations. Aplikační start volá command.upgrade(head) přes executor. Změněné schéma později používá backend/routers/export_report.py::_potvrzeni_sdileni + generate_report; tato služba není přímým volajícím migrační funkce.

**Čas a souběh:** Synchronní check → nejvýš jeden ADD. Datový čas nevzniká migrací, zapisuje jej pozdější router při True; žádná TTL nebo čekací lhůta. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-19, MIG-EX-35, MIG-EX-39 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-ca069cdf2908e483"></a>
### 0084 · `downgrade`

ID `SYMBOL-ca069cdf2908e483` · zdrojový rozsah 105–108.

```python
def downgrade() -> None:
```

**Účel:** Odstraní časový doklad sdílení z existujících reportových tokenů.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Katalog bindu a případný timestamp sloupec.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při chybějícím objektu.

**Postup a větve:** Nenalezené pole/tabulka => návrat; jinak DROP COLUMN sharing_acknowledged_at.

**Potenciální účinky při volání:** Ztrácí časové doklady potvrzení. Tělo nedělá DELETE report tokenů, explicitní revokaci ani generování či přepis obsahu reportu. Obsah se v dnešní aplikaci sestavuje při otevření; použitelnost odkazu po změně schématu závisí i na kompatibilním ORM a čtenáři.

**Chyby a meze:** Zpětné přidání nullable sloupce nedokáže vrátit smazané časy. Chování veřejné cesty po rollbacku závisí na kompatibilním kódu, nikoli pouze na DDL. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Alembic při downgrade revize 0084 směrem na 0083, prostřednictvím migrations/env.py::context.run_migrations. Standardní startup volá pouze command.upgrade(..., "head"), tuto sestupnou funkci tedy jeho průchod nevybírá. Dnešní ReportToken a generate_report očekávají sharing_acknowledged_at; nejsou callery downgrade. Samotné DDL nezajišťuje funkční veřejnou cestu nad nekompatibilním modelem.

**Čas a souběh:** Synchronní check → DROP, bez čekání na doběhnutí sdílených odkazů. Neobsahuje revokační volání ani místní zámek vůči vydávání nových tokenů. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-20, MIG-EX-35, MIG-EX-39 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

## Revize 0085

Zdroj: `backend/migrations/versions/0085_device_monitor_heartbeat_hc_permissions.py` (105 řádků). SHA256: `4b20237884403690f2b3e742431f31cd4c7c38bfdfd208b6cd06dd2d6b3afb07`.

<a id="symbol-7c979109294ac814"></a>
### 0085 · `_column_exists`

ID `SYMBOL-7c979109294ac814` · zdrojový rozsah 72–76.

```python
def _column_exists() -> bool:
```

**Účel:** Zjistí přítomnost device_monitor_heartbeats.hc_permissions_granted podle katalogu, aby upgrade/downgrade mohl přeskočit již dosaženou existenci.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní op.get_bind(), jeho dostupný katalog a konstanty TABLE=device_monitor_heartbeats, COLUMN=hc_permissions_granted.

**Výstup:** bool; False při chybějící tabulce nebo chybějícím pojmenovaném sloupci, True pouze při shodě jména.

**Postup a větve:** Vytvoří Inspector; has_table(TABLE)==False vrátí False bez get_columns. Jinak any(c["name"]==COLUMN for c in insp.get_columns(TABLE)); první shoda ukončí hledání.

**Potenciální účinky při volání:** Může číst systémový katalog přes aktivní databázové spojení; žádné vlastní DDL/DML, zápis ani změna měření. V tomto dokumentačním běhu tato introspekce nebyla vykonána.

**Chyby a meze:** Chyby získání bindu, nepodporované inspekce nebo databázového přístupu propaguje bez catch/fallbacku. Neověřuje typ, nullability, defaulty, constraints, data nebo oprávnění telefonu. Nepřítomnost tabulky není oprava tabulky.

**Volající a návaznosti:** Lokální upgrade a downgrade revize 0085; sa.inspect/op.get_bind a Inspector.has_table/get_columns; generátor c je vnitřní role, ne nová raw funkce.

**Čas a souběh:** Synchronní dotaz na aktuálně viditelný katalog. Výsledek není rezervace názvu ani atomický check-and-act zámek; další DDL může mezi dotazem a použitím změnit schéma. Nevytváří await, úlohu, retry ani commit.

**Příklady a ověření:** MIG-EX-21, MIG-EX-36, MIG-EX-40 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-1d37dad12116e0eb"></a>
### 0085 · `upgrade`

ID `SYMBOL-1d37dad12116e0eb` · zdrojový rozsah 79–94.

```python
def upgrade() -> None:
```

**Účel:** Rozšíří poslední heartbeat o tříhodnotové hlášení oprávnění Health Connectu.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Existující device_monitor_heartbeats po 0079; katalog bindu a DDL oprávnění.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při již existujícím objektu.

**Postup a větve:** Přítomný sloupec podle jména přeskočí; jinak přidá hc_permissions_granted Boolean NULL bez defaultu/backfillu.

**Potenciální účinky při volání:** Přidává místo pro budoucí hlášení True/False/NULL. Nemění systémová oprávnění Androidu, nezískává zdravotní data a nevytváří nový tep.

**Chyby a meze:** Existence není ověření typu. Chybějící tabulka není vytvořena. Historické NULL nelze vyložit jako False; True/False jsou nahlášené stavy, nikoli zde měřené fyzické oprávnění. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Dynamicky Alembic revision 0085 (down_revision 0084); migrations/env.py::context.run_migrations. Aplikační start volá command.upgrade(head) přes executor. Změněné schéma později používá backend/services/monitor_heartbeat_service.py::record_heartbeat; tato služba není přímým volajícím migrační funkce. Dnešní MonitorHeartbeatIn dovoluje None a record_heartbeat pole v allowlistu nastaví i na None, když údaj v payloadu chybí; dříve uložené True proto nemusí zůstat zachováno. Patient ops odlišuje False/None při hc_expected=True a bere v úvahu schopnost verze klienta.

**Čas a souběh:** Synchronní check → ADD. Účinek informace nastane až při kompatibilním novém heartbeatu; migrace nezavádí časovač, čekání ani retry. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-22, MIG-EX-36, MIG-EX-40, MIG-PEER-42 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

<a id="symbol-e672c64a5b69ec32"></a>
### 0085 · `downgrade`

ID `SYMBOL-e672c64a5b69ec32` · zdrojový rozsah 97–100.

```python
def downgrade() -> None:
```

**Účel:** Odstraní poslední hlášené oprávnění HC z heartbeat schématu.

**Vstupy a předpoklady:** Žádné explicitní parametry. Implicitní Alembic Operations a bind, deklarace tohoto migračního modulu a tento předpoklad: Katalog bindu a případný HC příznak.

**Výstup:** None; návrat neobsahuje report o počtu řádků nebo úspěšné obnově. Předčasný návrat při chybějícím objektu.

**Postup a větve:** Při nepřítomném sloupci/tabulce návrat, jinak DROP COLUMN hc_permissions_granted.

**Potenciální účinky při volání:** Ztratí uložený příznak; ostatní heartbeat pole zůstávají. Neodebírá oprávnění telefonu a nemaže HC měření.

**Chyby a meze:** Další tep pole nezachrání, dokud není schéma znovu rozšířené a klient/server kompatibilní. Starý stav v okamžiku před downgrade tím rekonstruován není. Výjimky op/driveru propaguje; nemá catch, vlastní retry ani kompenzační obnovu. Trvalost a rollback řeší okolní migrační kontext a databáze.

**Volající a návaznosti:** Alembic při downgrade revize 0085 směrem na 0084, prostřednictvím migrations/env.py::context.run_migrations. Standardní startup volá pouze command.upgrade(..., "head"), tuto sestupnou funkci tedy jeho průchod nevybírá. Dnešní DeviceMonitorHeartbeat a record_heartbeat očekávají hc_permissions_granted; nejsou callery downgrade a nový payload chybějící sloupec nevytvoří.

**Čas a souběh:** Synchronní check → DROP. Žádná automatická fronta obnovy ani čekání na telefon; současný ORM může po odstranění očekávaného pole selhávat. Vlastní funkce nezískává startup advisory lock; standardní main.py jej drží vně upgradu. Ruční paralelní správce tím automaticky chráněn není. Vnější env.py má begin_transaction; nelze tím bez znalosti konkrétní DB běhu slíbit dokončenou nebo bezeztrátovou obnovu.

**Příklady a ověření:** MIG-EX-23, MIG-EX-36, MIG-EX-40 v [tabulce neprovedených očekávání](../../technika/migrace-wearables-a-reportu.md#migrace-wearables-priklady). Nejsou náhradou běhu migrace nebo odborného posouzení metrik.

## Schémová pole a význam hodnot

Default `žádný` zde znamená, že daná migrační deklarace nepřidává serverový default; neznamená automaticky oprávnění NULL. Vstupní validace routeru a fyzický typ DB jsou různé vrstvy. U 0077 `user_id` mění pouze nullability a u 0078 `calories` jen komentář. Další řádky vznikají jako nové sloupce či součást nové tabulky.

| Revize / pole | Typ a NULL | Serverový default | Význam / jednotka | Rozsah | Příklad NOT_EXECUTED |
|---|---|---|---|---|---|
| 0077 / `user_id` | `Integer`; NULL ano | `žádný` | Majitel až po potvrzení; FK CASCADE ponechán. Jednotka: bez jednotky. | 110–115 | `null` |
| 0077 / `device_id` | `String(64)`; NULL ne | `"legacy-app"` | ID instalace hodinek, fallback pro starou cestu; ne sériové číslo. Jednotka: bez jednotky. | 87–97 | `"synthetic-watch"` |
| 0077 / `device_model` | `String(40)`; NULL ano | `žádný` | Model zobrazitelný před potvrzením; sám neověřuje identitu. Jednotka: bez jednotky. | 98–101 | `"synthetic-model"` |
| 0077 / `claimed_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Čas pozdějšího potvrzení; migrace jej nevyplní. Jednotka: čas s pásmem. | 102–105 | `null` |
| 0078 / `avg_respiration_rate` | `Float`; NULL ano | `žádný` | Prostor pro průměr dechů za minutu, agregaci provádí služba. Jednotka: dech/min. | 85–89 | `14.2` |
| 0078 / `min_respiration_rate` | `Float`; NULL ano | `žádný` | Prostor pro minimum dechů za minutu; žádná diagnóza z migrace. Jednotka: dech/min. | 91–97 | `10.0` |
| 0078 / `min_spo2` | `Float`; NULL ano | `žádný` | Prostor pro nejnižší vzorek saturace; klinická vhodnost zde nehodnocena. Jednotka: %. | 99–102 | `94.0` |
| 0078 / `spo2_measurements` | `Integer`; NULL ano | `žádný` | Počet vzorků jako kontext hodnot saturace. Jednotka: počet. | 104–109 | `3` |
| 0078 / `floors_climbed` | `Integer`; NULL ano | `žádný` | Prostor pro denní stav čítače pater. Jednotka: počet. | 111–115 | `8` |
| 0078 / `active_minutes` | `Integer`; NULL ano | `žádný` | Prostor pro denní stav čítače aktivních minut; žádný dopočet. Jednotka: minuta. | 117–121 | `30` |
| 0078 / `distance_meters` | `Integer`; NULL ano | `žádný` | Prostor pro denní stav vzdálenosti v metrech. Jednotka: metr. | 123–126 | `2000` |
| 0078 / `calories` | `existing Integer`; NULL ano | `žádný` | Mění se pouze DB komentář na denní maximum kumulativního čítače. Jednotka: původní sloupec; jednotka v této migraci neuvedena. | 141–145 | `null` |
| 0079 / `id` | `Integer`; NULL ne | `žádný` | Primární identita řádku s autoincrement=True; nejde o server_default. Jednotka: bez jednotky. | 62–62 | `1` |
| 0079 / `user_id` | `Integer`; NULL ne | `žádný` | Vlastník, FK users.id s ON DELETE CASCADE. Jednotka: bez jednotky. | 63–68 | `123` |
| 0079 / `device_id` | `String(64)`; NULL ne | `žádný` | ID instalace telefonu, složka UNIQUE. Jednotka: bez jednotky. | 69–78 | `"synthetic-install"` |
| 0079 / `received_at` | `DateTime(timezone=True)`; NULL ne | `"now()"` | Serverový čas přijetí; default při INSERT, ne update trigger. Jednotka: čas s pásmem. | 79–88 | `"2026-01-01T12:00:00Z"` |
| 0079 / `sent_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Čas nahlášený telefonem, nikoli autorita přijetí. Jednotka: čas s pásmem. | 89–93 | `null` |
| 0079 / `app_version` | `String(32)`; NULL ano | `žádný` | Hlášená verze aplikace. Jednotka: bez jednotky. | 95–95 | `"0.0.0+0"` |
| 0079 / `os_name` | `String(16)`; NULL ano | `žádný` | Nahlášený operační systém. Jednotka: bez jednotky. | 96–96 | `"synthetic"` |
| 0079 / `os_sdk` | `SmallInteger`; NULL ano | `žádný` | Nahlášená úroveň SDK. Jednotka: bez jednotky. | 97–97 | `null` |
| 0079 / `monitoring_enabled` | `Boolean`; NULL ano | `žádný` | Nahlášený přepínač monitoringu. Jednotka: bez jednotky. | 99–99 | `null` |
| 0079 / `fgs_running` | `Boolean`; NULL ano | `žádný` | Nahlášený běh služby na popředí. Jednotka: bez jednotky. | 100–100 | `null` |
| 0079 / `last_cycle_fgs_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Poslední cyklus FGS podle klienta. Jednotka: čas s pásmem. | 101–101 | `null` |
| 0079 / `last_cycle_wm_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Poslední WorkManager cyklus podle klienta. Jednotka: čas s pásmem. | 102–102 | `null` |
| 0079 / `last_cycle_fg_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Poslední cyklus v popředí. Jednotka: čas s pásmem. | 103–103 | `null` |
| 0079 / `last_reading_measured_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Čas měření posledního bodu; není to hodnota glukózy. Jednotka: čas s pásmem. | 104–111 | `null` |
| 0079 / `last_reading_source` | `String(32)`; NULL ano | `žádný` | Technický název zdroje posledního bodu. Jednotka: bez jednotky. | 112–112 | `null` |
| 0079 / `last_push_success_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Nahlášený poslední úspěšný push. Jednotka: čas s pásmem. | 113–113 | `null` |
| 0079 / `consecutive_failures` | `SmallInteger`; NULL ano | `žádný` | Nahlášený čítač neúspěchů. Jednotka: počet. | 115–115 | `0` |
| 0079 / `last_error_code` | `String(48)`; NULL ano | `žádný` | Technický kód poslední chyby, ne volná poznámka. Jednotka: bez jednotky. | 116–116 | `null` |
| 0079 / `last_error_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Čas hlášené chyby. Jednotka: čas s pásmem. | 117–117 | `null` |
| 0079 / `backend_token_fault_code` | `String(48)`; NULL ano | `žádný` | Technický stav nedostupného backend tokenu; ne samotný token. Jednotka: bez jednotky. | 118–125 | `null` |
| 0079 / `backend_token_unavailable_since` | `DateTime(timezone=True)`; NULL ano | `žádný` | Od kdy klient hlásí potíž s tokenem. Jednotka: čas s pásmem. | 126–126 | `null` |
| 0079 / `watchdog_armed_for` | `DateTime(timezone=True)`; NULL ano | `žádný` | Nahlášený čas nasazené pojistky. Jednotka: čas s pásmem. | 128–128 | `null` |
| 0079 / `watchdog_last_fired_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Poslední nahlášené spuštění pojistky. Jednotka: čas s pásmem. | 129–129 | `null` |
| 0079 / `watchdog_fired_count` | `SmallInteger`; NULL ano | `žádný` | Nahlášený čítač spuštění pojistky. Jednotka: počet. | 130–130 | `0` |
| 0079 / `perm_notifications` | `Boolean`; NULL ano | `žádný` | Nahlášené oprávnění notifikací. Jednotka: bez jednotky. | 132–132 | `null` |
| 0079 / `perm_battery_unrestricted` | `Boolean`; NULL ano | `žádný` | Nahlášená výjimka úspory baterie. Jednotka: bez jednotky. | 133–133 | `null` |
| 0079 / `perm_exact_alarms` | `Boolean`; NULL ano | `žádný` | Nahlášené oprávnění přesných budíků. Jednotka: bez jednotky. | 134–134 | `null` |
| 0079 / `perm_dnd_policy` | `Boolean`; NULL ano | `žádný` | Nahlášený přístup k politice Nerušit. Jednotka: bez jednotky. | 135–135 | `null` |
| 0079 / `dnd_bypass_active` | `Boolean`; NULL ano | `žádný` | Nahlášený aktivní bypass Nerušit. Jednotka: bez jednotky. | 136–143 | `null` |
| 0079 / `alarm_low_enabled` | `Boolean`; NULL ano | `žádný` | Přepínač nízkého alarmu; ne práh. Jednotka: bez jednotky. | 145–145 | `null` |
| 0079 / `alarm_high_enabled` | `Boolean`; NULL ano | `žádný` | Přepínač vysokého alarmu; ne práh. Jednotka: bez jednotky. | 146–146 | `null` |
| 0079 / `alarm_signal_loss_enabled` | `Boolean`; NULL ano | `žádný` | Přepínač výpadku signálu; ne lhůta. Jednotka: bez jednotky. | 147–147 | `null` |
| 0079 / `cgm_source` | `String(32)`; NULL ano | `žádný` | Nahlášený technický zdroj CGM. Jednotka: bez jednotky. | 149–149 | `null` |
| 0079 / `cgm_source_connected` | `Boolean`; NULL ano | `žádný` | Nahlášené připojení CGM. Jednotka: bez jednotky. | 150–150 | `null` |
| 0080 / `widget_version` | `String(32)`; NULL ano | `žádný` | Nahlášená verze widgetu; SQL neobsahuje CHECK semver. Jednotka: bez jednotky. | 73–85 | `"0.0.0"` |
| 0080 / `widget_version_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Serverový čas pozdějšího hlášení, nikoli doklad instalace. Jednotka: čas s pásmem. | 86–98 | `null` |
| 0081 / `id` | `BigInteger`; NULL ne | `žádný` | Primární identita řádku s autoincrement=True; nejde o server_default. Jednotka: bez jednotky. | 91–91 | `1` |
| 0081 / `user_id` | `Integer`; NULL ne | `žádný` | Vlastník, FK users.id CASCADE. Jednotka: bez jednotky. | 92–97 | `123` |
| 0081 / `source_key` | `String(32)`; NULL ne | `žádný` | Klíč zdroje; v DB bez výčtového CHECK. Jednotka: bez jednotky. | 98–108 | `"oura"` |
| 0081 / `intent` | `String(16)`; NULL ne | `žádný` | use/dont_use/pause, omezené CHECK. Jednotka: bez jednotky. | 109–118 | `"pause"` |
| 0081 / `set_by` | `String(16)`; NULL ne | `žádný` | user/wizard/system, omezené CHECK; router klientovi system nepovoluje. Jednotka: bez jednotky. | 119–127 | `"user"` |
| 0081 / `created_at` | `DateTime(timezone=True)`; NULL ne | `"now()"` | Čas vytvoření řádku. Jednotka: čas s pásmem. | 128–133 | `"2026-01-01T12:00:00Z"` |
| 0081 / `updated_at` | `DateTime(timezone=True)`; NULL ne | `"now()"` | Insert default; migrace nedává DB trigger pro další UPDATE. Jednotka: čas s pásmem. | 134–140 | `"2026-01-01T12:00:00Z"` |
| 0082 / `excluded_sources` | `JSONB`; NULL ano | `žádný` | Jednorázové klíče vynechané z tohoto reportu, ne trvalý záměr. Jednotka: bez jednotky. | 79–92 | `["garmin"]` |
| 0083 / `is_active` | `Boolean`; NULL ne | `true` | Vypínač použití uloženého Oura tokenu; sama migrace jej nedává na False. Jednotka: bez jednotky. | 92–106 | `true` |
| 0084 / `sharing_acknowledged_at` | `DateTime(timezone=True)`; NULL ano | `žádný` | Čas doložení potvrzení jednoho sdílecího úkonu. NULL je neznalost. Jednotka: čas s pásmem. | 89–102 | `null` |
| 0085 / `hc_permissions_granted` | `Boolean`; NULL ano | `žádný` | Poslední nahlášená HC oprávnění True/False/NULL; migrace je neměří. Jednotka: bez jednotky. | 82–94 | `null` |

Hodnoty v odstraňovaných sloupcích se downgrade ztrácejí. U návratu 0077 se navíc nejdřív odstraní celé párovací řádky. U 0078 calories zůstane i se změněným komentářem. Přesný důsledek a podmínky možné budoucí obnovy uvádí [technický průchod](../../technika/migrace-wearables-a-reportu.md).

## Indexy a constraints

| Revize | Druh / jméno | Pole | Význam | Zdrojový rozsah |
|---|---|---|---|---|
| 0077 | index / `ix_garmin_pair_codes_device_id` | `device_id` | Neunikátní index pro cílení na instalaci. | 120–122 |
| 0078 | index / `ix_garmin_ciq_samples_user_created` | `user_id, created_at` | Neunikátní index přírůstkových dotazů, bez concurrently. | 151–155 |
| 0079 | primary_key / bez explicitního jména (sloupec `id`) | `id` | Autoincrement PK. | 62–62 |
| 0079 | foreign_key / bez explicitního jména (cíl `users.id`) | `user_id` | ON DELETE CASCADE z účtu do tepů. | 63–68 |
| 0079 | unique / `uq_device_monitor_heartbeat_device` | `user_id, device_id` | Nejvýše jeden řádek pro stejnou dvojici; ne globální limit instalací. | 151–153 |
| 0079 | index / `ix_device_monitor_heartbeats_user` | `user_id` | Vyhledání vlastníka. | 160–160 |
| 0079 | index / `ix_device_monitor_heartbeats_received` | `received_at` | Vyhledání podle přijetí. | 161–161 |
| 0081 | primary_key / bez explicitního jména (sloupec `id`) | `id` | BigInteger autoincrement PK. | 91–91 |
| 0081 | foreign_key / bez explicitního jména (cíl `users.id`) | `user_id` | ON DELETE CASCADE z účtu do záměrů. | 92–97 |
| 0081 | unique / `uq_user_data_sources_user_source` | `user_id, source_key` | Jeden záměr na účet a zdroj. | 141–143 |
| 0081 | check / `ck_user_data_sources_intent` | `intent` | intent IN ('use','dont_use','pause') | 144–147 |
| 0081 | check / `ck_user_data_sources_set_by` | `set_by` | set_by IN ('user','wizard','system') | 148–151 |
| 0081 | index / `ix_user_data_sources_user` | `user_id` | Vyhledání záměrů vlastníka. | 159–159 |

0077 mění nullable na existujícím user_id, jeho FK/CASCADE nově nezakládá. 0082 nemá kontrolu povolených klíčů JSONB v DB; 0080 nemá CHECK semver. Guard 0081 neprověřuje, zda existující tabulka tyto constraints a index skutečně má.

## Modulové deklarace a vnitřní role

| Revize | Deklarace | Hodnota | Význam |
|---|---|---|---|
| 0077 | `revision` | `"0077"` | Identita migračního uzlu, nikoli verze aplikace nebo pozorovaný stav DB. |
| 0077 | `down_revision` | `"0076"` | Přímý předchůdce pro pořadí upgradu a opačného downgrade. |
| 0077 | `branch_labels` | `null` | Tento modul nepřidává explicitní jmenovanou větev. |
| 0077 | `depends_on` | `null` | Žádná dodatečná explicitní Alembic závislost. |
| 0078 | `revision` | `"0078"` | Identita migračního uzlu, nikoli verze aplikace nebo pozorovaný stav DB. |
| 0078 | `down_revision` | `"0077"` | Přímý předchůdce pro pořadí upgradu a opačného downgrade. |
| 0078 | `branch_labels` | `null` | Tento modul nepřidává explicitní jmenovanou větev. |
| 0078 | `depends_on` | `null` | Žádná dodatečná explicitní Alembic závislost. |
| 0079 | `revision` | `"0079"` | Identita migračního uzlu, nikoli verze aplikace nebo pozorovaný stav DB. |
| 0079 | `down_revision` | `"0078"` | Přímý předchůdce pro pořadí upgradu a opačného downgrade. |
| 0079 | `branch_labels` | `null` | Tento modul nepřidává explicitní jmenovanou větev. |
| 0079 | `depends_on` | `null` | Žádná dodatečná explicitní Alembic závislost. |
| 0079 | `TABLE` | `"device_monitor_heartbeats"` | Pevný cílový SQL název; ne uživatelský parametr. |
| 0080 | `revision` | `"0080"` | Identita migračního uzlu, nikoli verze aplikace nebo pozorovaný stav DB. |
| 0080 | `down_revision` | `"0079"` | Přímý předchůdce pro pořadí upgradu a opačného downgrade. |
| 0080 | `branch_labels` | `null` | Tento modul nepřidává explicitní jmenovanou větev. |
| 0080 | `depends_on` | `null` | Žádná dodatečná explicitní Alembic závislost. |
| 0080 | `TABLE` | `"device_tokens"` | Pevný cílový SQL název; ne uživatelský parametr. |
| 0081 | `revision` | `"0081"` | Identita migračního uzlu, nikoli verze aplikace nebo pozorovaný stav DB. |
| 0081 | `down_revision` | `"0080"` | Přímý předchůdce pro pořadí upgradu a opačného downgrade. |
| 0081 | `branch_labels` | `null` | Tento modul nepřidává explicitní jmenovanou větev. |
| 0081 | `depends_on` | `null` | Žádná dodatečná explicitní Alembic závislost. |
| 0081 | `TABLE` | `"user_data_sources"` | Pevný cílový SQL název; ne uživatelský parametr. |
| 0082 | `revision` | `"0082"` | Identita migračního uzlu, nikoli verze aplikace nebo pozorovaný stav DB. |
| 0082 | `down_revision` | `"0081"` | Přímý předchůdce pro pořadí upgradu a opačného downgrade. |
| 0082 | `branch_labels` | `null` | Tento modul nepřidává explicitní jmenovanou větev. |
| 0082 | `depends_on` | `null` | Žádná dodatečná explicitní Alembic závislost. |
| 0082 | `TABLE` | `"report_tokens"` | Pevný cílový SQL název; ne uživatelský parametr. |
| 0082 | `COLUMN` | `"excluded_sources"` | Pevný cílový sloupec pro introspekci, přidání a odstranění. |
| 0083 | `revision` | `"0083"` | Identita migračního uzlu, nikoli verze aplikace nebo pozorovaný stav DB. |
| 0083 | `down_revision` | `"0082"` | Přímý předchůdce pro pořadí upgradu a opačného downgrade. |
| 0083 | `branch_labels` | `null` | Tento modul nepřidává explicitní jmenovanou větev. |
| 0083 | `depends_on` | `null` | Žádná dodatečná explicitní Alembic závislost. |
| 0083 | `TABLE` | `"oura_tokens"` | Pevný cílový SQL název; ne uživatelský parametr. |
| 0083 | `COLUMN` | `"is_active"` | Pevný cílový sloupec pro introspekci, přidání a odstranění. |
| 0084 | `revision` | `"0084"` | Identita migračního uzlu, nikoli verze aplikace nebo pozorovaný stav DB. |
| 0084 | `down_revision` | `"0083"` | Přímý předchůdce pro pořadí upgradu a opačného downgrade. |
| 0084 | `branch_labels` | `null` | Tento modul nepřidává explicitní jmenovanou větev. |
| 0084 | `depends_on` | `null` | Žádná dodatečná explicitní Alembic závislost. |
| 0084 | `TABLE` | `"report_tokens"` | Pevný cílový SQL název; ne uživatelský parametr. |
| 0084 | `COLUMN` | `"sharing_acknowledged_at"` | Pevný cílový sloupec pro introspekci, přidání a odstranění. |
| 0085 | `revision` | `"0085"` | Identita migračního uzlu, nikoli verze aplikace nebo pozorovaný stav DB. |
| 0085 | `down_revision` | `"0084"` | Přímý předchůdce pro pořadí upgradu a opačného downgrade. |
| 0085 | `branch_labels` | `null` | Tento modul nepřidává explicitní jmenovanou větev. |
| 0085 | `depends_on` | `null` | Žádná dodatečná explicitní Alembic závislost. |
| 0085 | `TABLE` | `"device_monitor_heartbeats"` | Pevný cílový SQL název; ne uživatelský parametr. |
| 0085 | `COLUMN` | `"hc_permissions_granted"` | Pevný cílový sloupec pro introspekci, přidání a odstranění. |
| 0078 | `_NEW_COLUMNS` | `["avg_respiration_rate", "min_respiration_rate", "min_spo2", "spo2_measurements", "floors_climbed", "active_minutes", "distance_meters"]` | Sedm trojic název/SQLAlchemy typ/DB komentář. Upgrade čte dopředu, downgrade reversed; nejde o další funkce. |

Čtyři `_column_exists` v 0082–0085 mají vnitřní generátor `c["name"] == COLUMN` nad `Inspector.get_columns(TABLE)`. Vstup `c` je jedna reflektovaná položka, výstup je Boolean pro `any`; první shoda ukončí průchod. Predikát nemění DB, katalogové čtení je činnost inspektoru. Chybějící tabulka vrací False ještě před tímto průchodem. Není zde async callback, další samostatná raw funkce nebo vlastní retry.
