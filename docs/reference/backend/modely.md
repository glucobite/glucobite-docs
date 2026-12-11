# ORM modely, výchozí hodnoty a registrační callbacky

[Reference](../README.md) · [Datový slovník všech tabulek a polí](../../technika/data/README.md) · [Start a migrace](../../technika/start-serveru.md) · [Souhlasy](../../technika/souhlasy.md)

Vlastník: správce backendových dat. Platnost: [snímek V1](../../zmeny/vydani.md), statická kontrola 7. října 2026. Tato reference pokrývá každý vlastní symbol v backend/models včetně pomocných kompilátorů, callbacků a lambda defaultu. Nezahrnuje znovu implementaci SQLAlchemy, která je závislostí.

## Společná smlouva deklarativních tříd

Třídy bez vlastního __init__ dědí konstrukci od deklarativní báze: přijímají atributy modelu, vytvářejí Python objekt a samy neprovádějí commit ani síťové volání. Povinný SQL sloupec a jeho default nejsou důkazem, že konstruktor již ověřil zdravotní rozsah. Pydantic/API validace, transakční služba a databázové omezení jsou samostatné vrstvy. Načtení a změny objektu řídí SQLAlchemy session; získání dat, opakování a rollback patří do příslušné služby.

Slovník pro každou třídu uvádí pole, jednotky, nullable stavy, vlastnictví, unikátnost a výmaz. Typické příklady propojení jídlo–návrh–dávka jsou v jeho úvodu. Statické přečtení schématu není provedeným testem migrace, exportu nebo mazání skutečné databáze.

<a id="symbol-dbae11fcb6d862a1"></a>
## `AppErrorLog`

ID `SYMBOL-dbae11fcb6d862a1` · `backend/models/app_error_log.py`.

```python
AppErrorLog(Base)
```

Drží původ, závažnost, typ/kód, případný HTTP kontext, verzi/platformu a fingerprint pro seskupování. occurrence_count může shrnovat více výskytů. user_id smí být null pro systémový záznam; zvláštní částečný unikátní index deduplikuje takové klíče. Uživatelské chyby podléhají výmazu účtu, systémové řádky nejsou automaticky jeho vlastnictvím.

**Vstupy, výstupy a vazby:** [Úplná karta `app_error_log`](../../technika/data/dohled.md#db-app-error-log) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-d9eb8f1f5d512099"></a>
## `AppEventLog`

ID `SYMBOL-d9eb8f1f5d512099` · `backend/models/app_event_log.py`.

```python
AppEventLog(Base)
```

Časově označený typ události a volitelný JSON payload, deduplikované po účtu a klíči. Oprávněný obsah payloadu určuje ingest a souhlasová brána; JSONB samo nic nerediguje. created_at označuje příjem, event_ts událost klienta. Není to účetní audit všech změn v DB.

**Vstupy, výstupy a vazby:** [Úplná karta `app_event_log`](../../technika/data/dohled.md#db-app-event-log) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-452356fa47843a40"></a>
## `AuditLog`

ID `SYMBOL-452356fa47843a40` · `backend/models/audit_log.py`.

```python
AuditLog(Base)
```

Událost účtu, typu entity a staré/nové hodnoty s časem a síťovým kontextem. Na rozdíl od většiny osobních tabulek má uživatel FK SET NULL a hard-delete registr ji výslovně nemaže; jedinou výjimkou je krok 5c `hard_delete`, který se smazáním účtu maže záznamy akcí `glucose.manual_updated` a `glucose.manual_deleted` tohoto uživatele (R8-D2, 6. 11. 2026). To pouze odstraní přímou vazbu, nevymaže automaticky údaje uvnitř old_value/new_value ani IP. Výrok, že zachovaný audit je plně anonymní, by vyžadoval samostatný důkaz.

**Vstupy, výstupy a vazby:** [Úplná karta `audit_logs`](../../technika/data/dohled.md#db-audit-logs) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

**Akce auditu (B4, 11. 11. 2026):** modulový seznam `AUDIT_ACTIONS` obsahuje navíc `auth.password_reset_admin_code`. Zapisuje ji skript obnovy hesla správcem bez kódu i e-mailu ([reference](obnova-hesla-a-verze-serveru.md)). Seznam je jen přehled; `AuditRepository.create` akci proti němu neověřuje. Je v backendu 1.55.0 i v backendu 1.55.1, nasazeném 12. 11. 2026.

<a id="symbol-dba4bd8da736a296"></a>
## `Base`

ID `SYMBOL-dba4bd8da736a296` · `backend/models/base.py`.

```python
Base(DeclarativeBase)
```

Základ SQLAlchemy DeclarativeBase sdružuje metadata všech importovaných modelů. Sám nevytváří tabulky ani síťové spojení. Import modelu registruje jeho deklaraci; vytvoření/migraci provádí až samostatný volající. Používají všechny ORM třídy, databázové inicializace a migrační prostředí. Knihovní konstruktor/metody SQLAlchemy se zde znovu neimplementují.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-1aafe0e72cb01694"></a>
## `TimestampMixin`

ID `SYMBOL-1aafe0e72cb01694` · `backend/models/base.py`.

```python
TimestampMixin()
```

Poskytuje created_at a updated_at jako povinné DateTime s pásmem, SQL defaultem now a u updated_at ORM onupdate now. Třída nemá vlastní algoritmus ani I/O. Čas serverové transakce není sám bezpečné pořadí commitů. Použití mixinu není povinné pro všechny modely; řada tabulek deklaruje sloupce sama a má odlišné onupdate.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-14e61c2779317c80"></a>
## `BloodPressureReading`

ID `SYMBOL-14e61c2779317c80` · `backend/models/blood_pressure.py`.

```python
BloodPressureReading(ChangeSeqMixin, Base)
```

Jedna událost měření systolického/diastolického tlaku v mmHg, volitelně pulsu v min⁻¹, paže a polohy. Vlastnictví, idempotence a change feed se řídí účtem. V ORM není samostatný CheckConstraint fyziologického rozsahu; nelze z toho odvozovat chybějící validaci API, která je jinou vrstvou. Mazání události používá is_deleted.

**Vstupy, výstupy a vazby:** [Úplná karta `blood_pressure_readings`](../../technika/data/udalosti.md#db-blood-pressure-readings) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-8de3c4af04387ad0"></a>
## `BolusSuggestion`

ID `SYMBOL-8de3c4af04387ad0` · `backend/models/bolus_suggestion.py`.

```python
BolusSuggestion(Base)
```

Uchovává kontext a výsledek kalkulačky. suggested_dose je návrh, actual_dose přijatý plán, observed_dose samostatné pozdější pozorování. Ani název actual_dose nedělá z řádku měření podaného inzulinu: skutečný záznam má tabulku insulin_doses a vlastní vazbu. Null actual_dose a nula nejsou totéž. Hodnoty nanečisto a historické sloupce nejsou automaticky aktivními vstupy návrhu.

**Vstupy, výstupy a vazby:** [Úplná karta `bolus_suggestions`](../../technika/data/jidlo.md#db-bolus-suggestions) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-22ba26952ffd76f8"></a>
## `trigger_name`

ID `SYMBOL-22ba26952ffd76f8` · `backend/models/change_seq.py`.

```python
trigger_name(table: str) -> str
```

Pro důvěryhodný název tabulky vrátí trg_\<table>_change_stamp. Čisté spojení řetězců bez validace/SQL quotingu; vstup pochází z pevného seznamu, nikoli API parametru. Volají generátory CREATE/DROP triggeru. Návrat ještě nic nevytváří.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-93e4e7d8f61dadf9"></a>
## `create_trigger_sql`

ID `SYMBOL-93e4e7d8f61dadf9` · `backend/models/change_seq.py`.

```python
create_trigger_sql(table: str) -> str
```

Z názvu tabulky vytvoří SQL BEFORE INSERT OR UPDATE FOR EACH ROW EXECUTE FUNCTION sync_change_stamp(). Použije trigger_name. Vrací text bez vykonání; nemá IF NOT EXISTS, instalátor proto nejprve dropuje konkrétní trigger. Neescapuje uživatelský název a není vhodný pro nedůvěryhodný vstup.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-01f3e0790c1d7e0b"></a>
## `drop_trigger_sql`

ID `SYMBOL-01f3e0790c1d7e0b` · `backend/models/change_seq.py`.

```python
drop_trigger_sql(table: str) -> str
```

Vrátí DROP TRIGGER IF EXISTS pro konkrétní pevnou tabulku a její trigger. Je to pouze řetězec; účinek nastane až při connection.execute instalátoru. Neodstraňuje tabulku ani globální sekvenci.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-5696965804e05bbc"></a>
## `change_seq_index_name`

ID `SYMBOL-5696965804e05bbc` · `backend/models/change_seq.py`.

```python
change_seq_index_name(table: str) -> str
```

Vrátí ix_\<table>_user_change_seq. Čistý názvový helper používaný deklarací indexu a migračními/testovacími vazbami. Sám index neregistruje ani nevytváří.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-34f07e2315fdc08e"></a>
## `_ChangeTxidDefault`

ID `SYMBOL-34f07e2315fdc08e` · `backend/models/change_seq.py`.

```python
_ChangeTxidDefault(FunctionElement)
```

SQLAlchemy FunctionElement reprezentující výchozí transakční značku. name=change_txid_default a inherit_cache=True. Hodnotu určí registrovaný kompilátor pro dialekt, ne instance sama. Používá ChangeSeqMixin jako server_default.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-6df457287536e091"></a>
## `_ChangeSeqDefault`

ID `SYMBOL-6df457287536e091` · `backend/models/change_seq.py`.

```python
_ChangeSeqDefault(FunctionElement)
```

SQLAlchemy FunctionElement reprezentující výchozí pořadové číslo změny. name=change_seq_default a inherit_cache=True. Nemá vlastní přístup k DB; kompiluje se na výraz podle dialektu a je vložen jako server_default mixinu.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-84dffbd92fb4dc40"></a>
## `_change_txid_default`

ID `SYMBOL-84dffbd92fb4dc40` · `backend/models/change_seq.py`.

```python
_change_txid_default(element, compiler, **kw) -> str
```

Obecný kompilátor _ChangeTxidDefault vrací řetězec 0. Argumenty element/compiler/**kw nepoužívá; bez I/O. Tato kompatibilní hodnota pro jiné dialekty neimplementuje PostgreSQL feed a nesmí se vydávat za jeho skutečný transakční identifikátor.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-f82f4e12a204a8c0"></a>
## `_change_txid_default_pg`

ID `SYMBOL-f82f4e12a204a8c0` · `backend/models/change_seq.py`.

```python
_change_txid_default_pg(element, compiler, **kw) -> str
```

PostgreSQL kompilátor vrací pg_current_xact_id()::text::bigint. Bez dotazu a bez parametrů závislých na účtu. Skutečné vyhodnocení provede server při INSERT; následný trigger přiděluje značku i při UPDATE.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-d5b073a3cfd4bfca"></a>
## `_change_seq_default`

ID `SYMBOL-d5b073a3cfd4bfca` · `backend/models/change_seq.py`.

```python
_change_seq_default(element, compiler, **kw) -> str
```

Obecný kompilátor _ChangeSeqDefault vrací 0, bez I/O. Použije se při kompilaci mimo PostgreSQL, nikoli jako implementace globální sekvence v produkčním feedu.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-7d32a32f67a54067"></a>
## `_change_seq_default_pg`

ID `SYMBOL-7d32a32f67a54067` · `backend/models/change_seq.py`.

```python
_change_seq_default_pg(element, compiler, **kw) -> str
```

PostgreSQL kompilátor vrací nextval nad pevným SEQUENCE_NAME sync_change_seq. Funkce pouze sestaví SQL text; hodnotu ze sekvence bere až DB. Mezery způsobené rollbackem nejsou chybou požadované monotónnosti.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-be77339eebdf7cee"></a>
## `ChangeSeqMixin`

ID `SYMBOL-be77339eebdf7cee` · `backend/models/change_seq.py`.

```python
ChangeSeqMixin()
```

Deklaruje povinné BigInteger change_txid a change_seq s dialektovými defaulty. Neprovádí aplikační přidělování pořadí ani commit. Používá sedm událostních modelů uvedených v datové příručce. Dvojice spolu s vodítkem dokončených transakcí řeší kurzor, ne validitu zdravotního vstupu.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-8378e844189d51cb"></a>
## `_install_change_seq_prereqs`

ID `SYMBOL-8378e844189d51cb` · `backend/models/change_seq.py`.

```python
_install_change_seq_prereqs(target, connection, **kw) -> None
```

Callback before_create přijímá metadata target, connection a seznam vytvářených tables v kwargs. Mimo PostgreSQL nebo bez průniku s CHANGE_SEQ_TABLES ihned vrátí None. Jinak přes connection.execute vytvoří globální sekvenci IF NOT EXISTS ještě před CREATE TABLE, protože sloupcové defaulty ji potřebují. Chyby DB propouští, vlastní commit nedělá. Registrován event.listen na Base.metadata.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-0cb45e7b390b1886"></a>
## `_install_change_seq_triggers`

ID `SYMBOL-0cb45e7b390b1886` · `backend/models/change_seq.py`.

```python
_install_change_seq_triggers(target, connection, **kw) -> None
```

Callback after_create vybere právě vytvořené synchronizované tabulky. Mimo PostgreSQL či při prázdném průniku neprovádí nic. Jinak vytvoří/nahradí společnou PL/pgSQL funkci a pro každý relevantní název nejprve DROP TRIGGER IF EXISTS, pak CREATE TRIGGER. SQL chyby propouští; transakci řídí volající. Trigger přepisuje obě značky při každém INSERT/UPDATE. Callback není automatickou migrací existující databáze.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-4c03296a8e85d8c8"></a>

### `ConsentPurpose`

Úplný aktuální osmipolový popis se zachovaným ID je v [referenci údajů a účelů](darovani-udaje-a-ucely.md#symbol-4c03296a8e85d8c8).

<a id="symbol-834a38acfd5a1936"></a>

## `is_valid_purpose`

Úplný aktuální osmipolový popis se zachovaným ID je v [referenci údajů a účelů](darovani-udaje-a-ucely.md#symbol-834a38acfd5a1936).

<a id="symbol-f8a3505c6d7b6247"></a>
## `ConsentVersion`

ID `SYMBOL-f8a3505c6d7b6247` · `backend/models/consent_version.py`.

```python
ConsentVersion(Base)
```

Globální metadata účelu, verze, jazyka, hashe textu a aktivního stavu. Unikátní trojice neurčuje sama jedinou aktivní verzi; výběr řeší služba. V tabulce není plné znění souhlasu. Text_hash může být null, takže jeho přítomnost a shoda se musí posuzovat při publikaci konkrétního znění.

**Vstupy, výstupy a vazby:** [Úplná karta `consent_versions`](../../technika/data/souhlasy.md#db-consent-versions) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-08f38e72201a8daa"></a>
## `DatasetArtifact`

ID `SYMBOL-08f38e72201a8daa` · `backend/models/dataset_artifact.py`.

```python
DatasetArtifact(Base)
```

Registr souborových kopií s identitou, cestou, seznamem pseudonymních subjektů, počtem řádků a časem označeného výmazu. Nemá FK k účtu ani automatickou databázovou kaskádu na skutečné soubory. Purge musí dohledat dotčené artefakty a řešit úložiště. deleted_at v DB samo není ověřením fyzické nepřítomnosti všech kopií.

**Vstupy, výstupy a vazby:** [Úplná karta `dataset_artifacts`](../../technika/data/souhlasy.md#db-dataset-artifacts) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-aa90eb36cd5cb31e"></a>
## `DeviceMonitorHeartbeat`

ID `SYMBOL-aa90eb36cd5cb31e` · `backend/models/device_monitor_heartbeat.py`.

```python
DeviceMonitorHeartbeat(Base)
```

Unikátní po účtu a zařízení. received_at je serverový příjem, sent_at čas tvrzený klientem. Stav monitoringu, cyklů, oprávnění a hlídače má mnoho nullable položek: neznámo není False. Tabulka neskladuje číselné měření CGM, ale může uvádět jeho čas a zdroj. Hlášení není důkaz, že telefon po přijetí zprávy dále běží nebo právě zvoní.

**Vstupy, výstupy a vazby:** [Úplná karta `device_monitor_heartbeats`](../../technika/data/dohled.md#db-device-monitor-heartbeats) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-dee6c78fa7aa55dd"></a>
## `DeviceToken`

ID `SYMBOL-dee6c78fa7aa55dd` · `backend/models/device_token.py`.

```python
DeviceToken(Base)
```

Unikátní jti identifikuje vydané zařízení JWT; nejde o token pro push notifikace. Řádek drží vlastníka, typ/model zařízení, exspiraci, odvolání, poslední kontakt a hlášenou verzi widgetu. Služba omezuje četnost některých aktualizací, takže last_seen_at není kompletní seznam požadavků. Veřejný osobní export tuto bezpečnostní tabulku nezahrnuje.

**Vstupy, výstupy a vazby:** [Úplná karta `device_tokens`](../../technika/data/ucet.md#db-device-tokens) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-22f6806797d2cc1d"></a>
## `DexcomConnection`

ID `SYMBOL-22f6806797d2cc1d` · `backend/models/dexcom_connection.py`.

```python
DexcomConnection(Base)
```

Nejvýše jeden účet připojení na uživatele; šifrované přihlašovací údaje, region, aktivita a poslední synchronizace. Aktivní příznak není potvrzením úspěšného posledního přihlášení. Samotná CGM měření jsou v glucose_readings. Přenos vyžaduje dostupnost poskytovatele a příslušné brány souhlasu; export citlivé přístupy rediguje.

**Vstupy, výstupy a vazby:** [Úplná karta `dexcom_connections`](../../technika/data/integrace.md#db-dexcom-connections) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-fc3bb5804e821c05"></a>
## `GarminActivity`

ID `SYMBOL-fc3bb5804e821c05` · `backend/models/garmin_activity.py`.

```python
GarminActivity(Base)
```

Interval aktivity z konkrétního zařízení, číselný sport/sub_sport, trvání v sekundách a volitelná vzdálenost v metrech. Unikátní je uživatel, zařízení a začátek. Časový interval je vstup pro souvislosti s glykémií, ne automatický pokyn ke změně dávky. Model sám nemá CheckConstraint pořadí začátku a konce.

**Vstupy, výstupy a vazby:** [Úplná karta `garmin_activities`](../../technika/data/integrace.md#db-garmin-activities) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-ab3ec87734eb1b0e"></a>
## `GarminCiqAggState`

ID `SYMBOL-ab3ec87734eb1b0e` · `backend/models/garmin_ciq_agg_state.py`.

```python
GarminCiqAggState(Base)
```

Jeden řádek na účet, user_id je zároveň PK. aggregated_through označuje čas, po který prošla agregace; null znamená, že mez není doložena. Nejde o čas posledního připojení widgetu nebo důkaz úplnosti každé metriky. updated_at nemá ORM onupdate a aktualizuje jej příslušná cesta.

**Vstupy, výstupy a vazby:** [Úplná karta `garmin_ciq_agg_state`](../../technika/data/integrace.md#db-garmin-ciq-agg-state) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-284e79410df22d70"></a>
## `GarminCiqSample`

ID `SYMBOL-284e79410df22d70` · `backend/models/garmin_ciq_sample.py`.

```python
GarminCiqSample(Base)
```

Unikátní kombinace účtu, zařízení, metriky a času poskytuje deduplikaci dávkového ingestu. Jednotku value určuje metric; Float neznamená univerzální jednotku. Přijímač musí kontrolovat podporované metriky a hodnoty. Tabulka obsahuje vzorky, zatímco denní agregace a její watermark jsou oddělené.

**Vstupy, výstupy a vazby:** [Úplná karta `garmin_ciq_samples`](../../technika/data/integrace.md#db-garmin-ciq-samples) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-ef59b5c0c9880753"></a>
## `GarminConnection`

ID `SYMBOL-ef59b5c0c9880753` · `backend/models/garmin_connection.py`.

```python
GarminConnection(Base)
```

Nejvýše jeden účet Garminu na uživatele s přihlašovacím e-mailem, uloženým tokenovým JSON a stavem synchronizace/rate limitu. Obsahuje i poslední souhrn aktivit a spánku; pro denní historii existuje jiná tabulka. Šifrování tokenu provádí služba, textový typ sloupce jej sám nezajistí. Nejde o autorizaci CIQ zařízení JWT.

**Vstupy, výstupy a vazby:** [Úplná karta `garmin_connections`](../../technika/data/integrace.md#db-garmin-connections) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-b98563f55e3f1317"></a>
## `GarminDailyData`

ID `SYMBOL-b98563f55e3f1317` · `backend/models/garmin_daily_data.py`.

```python
GarminDailyData(Base)
```

Jeden řádek po uživateli a dni s volitelnými kroky, stresem, Body Battery, spánkem, tepem, SpO2 a aktivitou. Zdroj určuje původ souhrnu. Null a nula jsou odlišné; celodenní hodnoty se nesmějí bez pravidel sečíst s jiným poskytovatelem. Délky spánku jsou v sekundách, vzdálenost v metrech a dechová frekvence má vlastní jednotku min⁻¹.

**Vstupy, výstupy a vazby:** [Úplná karta `garmin_daily_data`](../../technika/data/integrace.md#db-garmin-daily-data) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-da49ca6d954bc636"></a>
## `GarminPairCode`

ID `SYMBOL-da49ca6d954bc636` · `backend/models/garmin_pair_code.py`.

```python
GarminPairCode(Base)
```

Hash krátkodobého kódu propojuje device_id s účtem. user_id může být před přihlášením kódu null, claimed_at označuje převzetí a expires_at jeho časové omezení. Jednotlivé směry párování a vydání device tokenu popisuje příručka Garminu. Řádek není dlouhodobým přístupovým tokenem hodinek a samotný dotaz na stav ještě nemusí měnit vazbu.

**Vstupy, výstupy a vazby:** [Úplná karta `garmin_pair_codes`](../../technika/data/ucet.md#db-garmin-pair-codes) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-985991085d5d3221"></a>
## `GarminRealtimeReading`

ID `SYMBOL-985991085d5d3221` · `backend/models/garmin_realtime_reading.py`.

```python
GarminRealtimeReading(Base)
```

Bod v čase s volitelným tepem, Body Battery, stresem a kumulativními kroky. Unikátní je uživatel a timestamp, nikoli zařízení. source určuje ingest cestu. Kumulativní kroky nelze přímo sčítat jako nezávislé přírůstky. Přijetí řádku a čas měření jsou dva různé sloupce.

**Vstupy, výstupy a vazby:** [Úplná karta `garmin_realtime_readings`](../../technika/data/integrace.md#db-garmin-realtime-readings) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-76121462a7e72b55"></a>
## `GlucoseReading`

ID `SYMBOL-76121462a7e72b55` · `backend/models/glucose_reading.py`.

```python
GlucoseReading(ChangeSeqMixin, Base)
```

Jedno měření v mmol/l s časem měření, zdrojem a případnou identitou senzoru. Kalibrace, quality_flag a tombstone se musí respektovat při výběru do statistik; řádek splňující DB rozsah není automaticky použitelný CGM bod. Idempotence je po uživateli a klíči, nikoli obecná unikátnost času a hodnoty. Dvojice změnových čísel slouží synchronizaci, nikoli fyziologickému pořadí měření.

**Vstupy, výstupy a vazby:** [Úplná karta `glucose_readings`](../../technika/data/udalosti.md#db-glucose-readings) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-400ad708c0176f51"></a>
## `HealthConnectDaily`

ID `SYMBOL-400ad708c0176f51` · `backend/models/health_connect_daily.py`.

```python
HealthConnectDaily(Base)
```

Jeden řádek po účtu a dni z mobilního čtení Health Connectu. Obsahuje známé kroky, spánek, tep, saturaci a kalorie a textový soupis zdrojů. Je nutné respektovat oprávnění a selhání jednotlivých skupin ještě před uložením: prázdné čtení nesmí samo vytvořit naměřenou nulu. Source řádku a data_sources mají odlišnou granularitu. V současném kódu repozitáře (N19) server řádek bez jediné měřené hodnoty nezakládá; měřené sloupce a SQL podmínku popisují [`HC_DAILY_METRIKY`](health-connect-ingest-cas.md#SYMBOL-15925859e3954f06) a [`hc_den_ma_hodnotu`](health-connect-ingest-cas.md#SYMBOL-afbd34e7ca0ca993).

**Vstupy, výstupy a vazby:** [Úplná karta `health_connect_daily`](../../technika/data/integrace.md#db-health-connect-daily) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-92f9a6dd51b9ac12"></a>
## `HealthConnectHRReading`

ID `SYMBOL-92f9a6dd51b9ac12` · `backend/models/health_connect_hr_reading.py`.

```python
HealthConnectHRReading(Base)
```

Jeden kladný či jinak API validovaný tepový bod v čase; DB typ samotný neobsahuje kontrolu rozsahu. Unikátní je uživatel a timestamp, zdroj není část klíče. Slouží časovým souvislostem, nikoli jen dennímu průměru. Přijetí více zdrojů stejného času proto řídí zapisující služba.

**Vstupy, výstupy a vazby:** [Úplná karta `health_connect_hr_readings`](../../technika/data/integrace.md#db-health-connect-hr-readings) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-353de8046f3b8898"></a>
## `Hba1cReading`

ID `SYMBOL-353de8046f3b8898` · `backend/models/health_readings.py`.

```python
Hba1cReading(ChangeSeqMixin, Base)
```

Samostatná časová řada hodnot HbA1c uložených v procentech; measured_at je čas měření, ne přijetí serverem. DB přijímá 3–20 včetně, ale jednotkové převody a význam výsledku patří do zdravotní příručky. Nejde o výpočet GMI ze senzoru ani o obecnou tabulku všech laboratorních vyšetření. Používá idempotenci a synchronizovaný tombstone.

**Vstupy, výstupy a vazby:** [Úplná karta `hba1c_readings`](../../technika/data/udalosti.md#db-hba1c-readings) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-79aae966beb5dcc3"></a>
## `WeightReading`

ID `SYMBOL-79aae966beb5dcc3` · `backend/models/health_readings.py`.

```python
WeightReading(ChangeSeqMixin, Base)
```

Časová řada hmotnosti v kg s rozsahem DB 20–300 včetně, poznámkou a idempotencí. Je oddělena od aktuálního weight_kg v profilu. Z časového bodu se odvozují zobrazení a případné souvislosti; uložená hmotnost sama není BMI bez výšky. Mazání je označené a přenášené change feedem.

**Vstupy, výstupy a vazby:** [Úplná karta `weight_readings`](../../technika/data/udalosti.md#db-weight-readings) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-2827e324fbefd7e7"></a>
## `InsulinDose`

ID `SYMBOL-2827e324fbefd7e7` · `backend/models/insulin_dose.py`.

```python
InsulinDose(ChangeSeqMixin, Base)
```

Zapsaná dávka v U má vlastní čas, typ, název, zdroj a případně pero. Vazby na jídlo a návrh jsou volitelné; jejich fyzické smazání nastaví FK na null a nesmaže dávku. is_prime označuje prostřik, který se vyřazuje z terapeutických výpočtů, ale může spotřebovat náplň. is_deleted je synchronizovaný tombstone. Podtyp uložený na dávce chrání její význam při změně náplně pera. `tz_pacienta` není sloupec ani migrace: je to `query_expression`, které naplní jen dotaz `_get_tdd_stats` pásmem z `user_profiles.timezone`. Mimo tento dotaz má hodnotu None; žádné schéma API, export ani synchronizace na něj v revizi z 31. října 2026 neodkazuje.

**Vstupy, výstupy a vazby:** [Úplná karta `insulin_doses`](../../technika/data/udalosti.md#db-insulin-doses) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-d99993bbf0dddf14"></a>
## `InsulinPenSubtype`

ID `SYMBOL-d99993bbf0dddf14` · `backend/models/insulin_pen_subtype.py`.

```python
InsulinPenSubtype(Base)
```

Osobní mapování názvu inzulinu na podtyp používaný ve výpočtech; unikátní po uživateli a názvu. Liší se od konfigurace konkrétního pera i od podtypu zachyceného na jedné dávce. updated_at má SQL default, nikoli ORM onupdate. Změna mapování nemusí znamenat zpětné přepsání všech historických dávek.

**Vstupy, výstupy a vazby:** [Úplná karta `insulin_pen_subtypes`](../../technika/data/parametry.md#db-insulin-pen-subtypes) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-b330e2a13e85eed2"></a>
## `IobParameterSet`

ID `SYMBOL-b330e2a13e85eed2` · `backend/models/iob_parametry.py`.

```python
IobParameterSet(Base)
```

Sdílené šablony bez user_id, unikátní kombinace verze a podtypu. DIA a peak jsou v minutách; valid_from určuje časovou účinnost pro výběr implementovaný službou. source_note a approved_by jsou evidenční texty, jejich vyplnění samo nedokazuje odborné schválení. Nejde o uživatelovu historii vlastních změn.

**Vstupy, výstupy a vazby:** [Úplná karta `iob_parameter_sets`](../../technika/data/parametry.md#db-iob-parameter-sets) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-e330d93c33d1a3b4"></a>
## `UserIobSetting`

ID `SYMBOL-e330d93c33d1a3b4` · `backend/models/iob_parametry.py`.

```python
UserIobSetting(Base)
```

Více záznamů po uživateli a podtypu zachycuje DIA/peak, původ, autora změny, čas vytvoření a odvolání. Není zde unikátní omezení na jediný aktivní řádek; výběr účinného nastavení řídí služba. changed_by_user_id má SET NULL, zatímco vlastník má CASCADE. Časová historie je důležitá při zpětném výpočtu IOB.

**Vstupy, výstupy a vazby:** [Úplná karta `user_iob_settings`](../../technika/data/parametry.md#db-user-iob-settings) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-e7ab7a6d13743ce3"></a>
## `IobNabehOdhad`

ID `SYMBOL-e7ab7a6d13743ce3` · `backend/models/iob_parametry.py`.

```python
IobNabehOdhad(Base)
```

Uchovává pokus odhadu z korekcí včetně stavu/odmítnutí, počtu korekcí a dnů, fitu, intervalu, bootstrapu, chyby SSE, křivky, detailu a verze výpočtu. Zápis s navrh_min není automatickou změnou user_iob_settings. Null u výsledku může doprovázet konkrétní důvod odmítnutí; ten je součástí výsledku, nikoli chyba při serializaci.

**Vstupy, výstupy a vazby:** [Úplná karta `iob_nabeh_odhady`](../../technika/data/parametry.md#db-iob-nabeh-odhady) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-363d672b025da487"></a>
## `IOBTimeline`

ID `SYMBOL-363d672b025da487` · `backend/models/iob_timeline.py`.

```python
IOBTimeline(Base)
```

Záznam vypočteného aktivního inzulinu v čase, případně CGM a počtu aktivních dávek. calculation_basis označuje základ výpočtu. Není to nový záznam aplikace inzulinu ani záruka současné úplnosti per; skutečný výpočet a nedostupnost bazálu vysvětluje karta IOB. Model nemá unikátní omezení po čase uživatele.

**Vstupy, výstupy a vazby:** [Úplná karta `iob_timeline`](../../technika/data/parametry.md#db-iob-timeline) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-b3a3353096d8d14e"></a>
## `ISFEstimate`

ID `SYMBOL-b3a3353096d8d14e` · `backend/models/isf_estimate.py`.

```python
ISFEstimate(Base)
```

Unikátní po účtu, místním dni a bloku. Ukládá hodnotu, počet vzorků, slovní confidence a pomocné průměry. Aktivní výběr ISF může pracovat přímo s kvalifikovanými korekcemi; tato tabulka není jediným zdrojem pravdy kalkulačky. confidence_score je kategorie implementace, nikoli kalibrovaná pravděpodobnost.

**Vstupy, výstupy a vazby:** [Úplná karta `isf_estimates`](../../technika/data/parametry.md#db-isf-estimates) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-716f58bedc715450"></a>
## `ISFKorekce`

ID `SYMBOL-716f58bedc715450` · `backend/models/isf_estimate.py`.

```python
ISFKorekce(Base)
```

Nejvýše jeden odvozený vzorek na insulin_dose_id. Obsahuje ISF v mmol/l/U, pokles CGM, modelovaný účinek v U, původní dávku, krajní hodnoty CGM, podíl pokrytí a zvolený zdroj. Fyzické smazání dávky jej odstraní; logický tombstone se musí filtrovat. Není to obecný seznam všech korekčních dávek, ale jen korekcí přijatých algoritmem.

**Vstupy, výstupy a vazby:** [Úplná karta `isf_korekce`](../../technika/data/parametry.md#db-isf-korekce) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-c8d3ce5e526de3d7"></a>
## `LabResult`

ID `SYMBOL-c8d3ce5e526de3d7` · `backend/models/lab_result.py`.

```python
LabResult(Base)
```

Jeden typ vyšetření, číselná hodnota, explicitní jednotka, čas odběru a volitelné referenční meze. Meze nejsou univerzální zdravotní cíle a hodnota null neznamená patologii. Laboratorní hodnota je oddělena od uloženého dokumentu; více dokumentů se může vztahovat ke stejnému výsledku. Zápis je dotazovatelná zdravotní informace.

**Vstupy, výstupy a vazby:** [Úplná karta `lab_results`](../../technika/data/dokumenty.md#db-lab-results) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-1a40ceb710190c80"></a>
## `LibreConnection`

ID `SYMBOL-1a40ceb710190c80` · `backend/models/libre_connection.py`.

```python
LibreConnection(Base)
```

Nejvýše jedno připojení na účet, šifrovaný e-mail/heslo, region a identifikátor pacienta poskytovatele. Doplňková metadata senzoru určují hlášenou aktivaci, expiraci a nepřítomnost, ale nenahrazují časovou řadu CGM. is_active a last_sync_at mají odlišný význam. Region je řetězec cíle, ne omezený DB enum.

**Vstupy, výstupy a vazby:** [Úplná karta `libre_connections`](../../technika/data/integrace.md#db-libre-connections) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-8cb1c162ed08001e"></a>
## `Meal`

ID `SYMBOL-8cb1c162ed08001e` · `backend/models/meal.py`.

```python
Meal(Base)
```

Znovupoužitelná položka, nikoli konkrétní snědená událost. Obsahuje výchozí porci, výživu pro tuto porci, fotografii, oblíbenost a nastavení pozdního vzestupu. Změna katalogu není automatickým přepisem již uloženého výživového snímku události. Klíč je unikátní po uživateli, má omezený znakový tvar a liší se od zobrazovaného názvu. Kategorie je volitelná.

**Vstupy, výstupy a vazby:** [Úplná karta `meals`](../../technika/data/jidlo.md#db-meals) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-824f35b75a3ace66"></a>
## `MealAlias`

ID `SYMBOL-824f35b75a3ace66` · `backend/models/meal_alias.py`.

```python
MealAlias(Base)
```

Pomáhá vyhledat jednu katalogovou položku více jmény. Vlastníka dědí přes meal_id; vlastní user_id nemá. Fyzický výmaz rodiče smaže aliasy kaskádou. Index normalizovaného aliasu není unikátní omezení a model sám nezakazuje stejný alias u více jídel.

**Vstupy, výstupy a vazby:** [Úplná karta `meal_aliases`](../../technika/data/jidlo.md#db-meal-aliases) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-1279091962297a15"></a>
## `MealCategory`

ID `SYMBOL-1279091962297a15` · `backend/models/meal_category.py`.

```python
MealCategory(Base)
```

Osobní klasifikace jídel s normalizovaným názvem, barvou, ikonou a pořadím. Unikátnost je po účtu a normalizovaném názvu. is_active umožňuje stav neaktivní položky; fyzické odstranění kategorie nastaví vazbu položek katalogu na null. Uchovaný category_snapshot má jiný účel než živá vazba.

**Vstupy, výstupy a vazby:** [Úplná karta `meal_categories`](../../technika/data/jidlo.md#db-meal-categories) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-438ec91ae7db6b92"></a>
## `MealEvent`

ID `SYMBOL-438ec91ae7db6b92` · `backend/models/meal_event.py`.

```python
MealEvent(ChangeSeqMixin, Base)
```

Záznam snědené porce s časem, snapshotem názvu a volitelným odkazem na katalog. deleted_at je čas logického smazání, nikoli booleovský is_deleted. Výživový snímek nutrition_* je za zaznamenanou porci. Přítomnost rezervních AI sloupců v ORM neznamená dostupnou analýzu fotografie. CheckConstraint výživy chrání nezápornost známých hodnot, nikoli úplnost všech živin.

**Vstupy, výstupy a vazby:** [Úplná karta `meal_events`](../../technika/data/jidlo.md#db-meal-events) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-afe5bcc1e6b946ec"></a>
## `MealProtocol`

ID `SYMBOL-afe5bcc1e6b946ec` · `backend/models/meal_protocol.py`.

```python
MealProtocol(Base)
```

Propojuje kontext před jídlem, seznam akcí a následný výsledek s katalogem a událostí. Všechna čísla nemusí být známá při vytvoření. outcome_evaluated a success rozlišují vyhodnocení a hodnocení; null není neúspěch. Rozdělení meal/correction/IOB/trend v U pomáhá interpretovat historii, JSONB kontext aktivity doplňuje okolnosti. Model neomezuje meal_event_id na jediný protokol.

**Vstupy, výstupy a vazby:** [Úplná karta `meal_protocols`](../../technika/data/jidlo.md#db-meal-protocols) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-91155cd80802d62c"></a>
## `MealResponse`

ID `SYMBOL-91155cd80802d62c` · `backend/models/meal_response.py`.

```python
MealResponse(Base)
```

Nejvýše jeden souhrn po uživateli a meal_event_id. Uchovává baseline, vrchol, čas vrcholu, AUC, pokrytí, čistotu epizody a časování bolusu. Vzniká z následných měření, není uživatelským zadáním ani predikcí před jídlem. Fyzické odstranění události jej smaže kaskádou; logické smazání vyžaduje respektovat stav události v dotazech a přepočtech.

**Vstupy, výstupy a vazby:** [Úplná karta `meal_responses`](../../technika/data/jidlo.md#db-meal-responses) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-545874564b992bb0"></a>
## `MedicalDocument`

ID `SYMBOL-545874564b992bb0` · `backend/models/medical_document.py`.

```python
MedicalDocument(Base)
```

Popis souboru, jeho vnitřní reference, původní jméno, typ, velikost a volitelné datum/druh/vazba na laboratorní výsledek. Obsah souboru není uložen přímo v této tabulce. Fyzické smazání laboratorního výsledku nastaví linked_lab_id na null; nepředstavuje smazání dokumentu. Oprávnění, šifrování a úklid souboru řeší služba.

**Vstupy, výstupy a vazby:** [Úplná karta `medical_documents`](../../technika/data/dokumenty.md#db-medical-documents) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-3d35f91ac6cf2e00"></a>
## `MissedBolusEvent`

ID `SYMBOL-3d35f91ac6cf2e00` · `backend/models/missed_bolus_event.py`.

```python
MissedBolusEvent(Base)
```

Odvozený záznam po jídle s časem, vzestupem CGM, závažností a příznakem potvrzení. Unikátnost je po účtu a jídle; odstranění jídla jej fyzicky smaže kaskádou. Jde o výsledek detekce z dostupných záznamů, nikoli přímý důkaz, že člověk inzulin nepodal. Chybějící synchronizace může změnit interpretaci.

**Vstupy, výstupy a vazby:** [Úplná karta `missed_bolus_events`](../../technika/data/jidlo.md#db-missed-bolus-events) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-8aa61433c9043b15"></a>
## `ModelAShadowPrediction`

ID `SYMBOL-8aa61433c9043b15` · `backend/models/model_shadow_prediction.py`.

```python
ModelAShadowPrediction(Base)
```

Jeden výsledek po účtu, okamžiku rozhodnutí a senzorovém zdroji. Zachycuje identitu modelu/kontraktu, cíl, predikci a interval, stav/odmítnutí i latenci. Následná skutečná CGM hodnota se doplňuje odděleně. Anchor pole umožňují zkoumat dostupnost vstupu v okamžiku rozhodnutí. Přítomnost řádku není důkaz, že model ovlivnil dávku nebo alarm.

**Vstupy, výstupy a vazby:** [Úplná karta `model_a_shadow_predictions`](../../technika/data/souhlasy.md#db-model-a-shadow-predictions) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-6d8277884d59f75c"></a>
## `NotificationLog`

ID `SYMBOL-6d8277884d59f75c` · `backend/models/notification_log.py`.

```python
NotificationLog(Base)
```

Ukládá vyvolané upozornění, jeho čas, případné hodnoty rozhodnutí, text, kanál a následné vyhodnocení. Řádek nedokazuje, že uživatel zvuk slyšel nebo text přečetl. Volitelný idempotency_key má unikátnost jen pro nenulové klíče po účtu. Zdravotní hodnoty a text mohou být citlivé; pravidla redakce a souhlasu patří ke konkrétní ingest/export cestě.

**Vstupy, výstupy a vazby:** [Úplná karta `notification_log`](../../technika/data/udalosti.md#db-notification-log) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-46265aaf6d710764"></a>
## `OAuthState`

ID `SYMBOL-46265aaf6d710764` · `backend/models/oauth_state.py`.

```python
OAuthState(Base)
```

Hash state propojuje návrat od poskytovatele s uživatelem a expirací. Jde o bezpečnostní stav autorizačního toku, nikoli OAuth přístupový token ani oprávnění získávat zdravotní data bez dalších podmínek. DB uložení přežije restart procesu; platnost a spotřebování řídí služba. Export jej vynechává, výmaz účtu odstraní.

**Vstupy, výstupy a vazby:** [Úplná karta `oauth_states`](../../technika/data/ucet.md#db-oauth-states) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-6c7472ca4af428b1"></a>
## `OuraDailyReadiness`

ID `SYMBOL-6c7472ca4af428b1` · `backend/models/oura_daily_readiness.py`.

```python
OuraDailyReadiness(Base)
```

Jeden denní záznam s readiness score a přispívajícími skóre poskytovatele. body_temperature, resting_heart_rate a další contributors zde nejsou automaticky teplota ve °C či tep v min⁻¹; pocházejí z položek contributors. Teplotní odchylky mají samostatné sloupce. raw_json uchovává původní strukturu, takže zaslouží stejné zacházení jako ostatní osobní údaje.

**Vstupy, výstupy a vazby:** [Úplná karta `oura_daily_readiness`](../../technika/data/integrace.md#db-oura-daily-readiness) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-9ffe8b196db982be"></a>
## `OuraDailySleep`

ID `SYMBOL-9ffe8b196db982be` · `backend/models/oura_daily_sleep.py`.

```python
OuraDailySleep(Base)
```

Jeden záznam po účtu a dni se sleep score, fázemi v sekundách, intervalem spánku, skutečným tepem, HRV a dalšími hodnotami. score_legacy_readiness je vyhrazené historické pole, nepoužívá se jako současné skóre spánku. Odlišujte raw_json, hodnoty měření a skóre přispěvatelů v tabulce readiness. Není zde obecný updated_at sloupec.

**Vstupy, výstupy a vazby:** [Úplná karta `oura_daily_sleep`](../../technika/data/integrace.md#db-oura-daily-sleep) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-1bbcf705d7565499"></a>
## `OuraHeartrate`

ID `SYMBOL-1bbcf705d7565499` · `backend/models/oura_heartrate.py`.

```python
OuraHeartrate(Base)
```

Unikátní po uživateli a timestamp. bpm je tep v min⁻¹, source jeho označení od poskytovatele. Tabulka nemá created_at, proto nelze z tohoto schématu zjistit přesný čas přijetí každého bodu. Jde o časovou řadu, ne výsledek průměrování za noc.

**Vstupy, výstupy a vazby:** [Úplná karta `oura_heartrate`](../../technika/data/integrace.md#db-oura-heartrate) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-88f8e0ce12c899fe"></a>
## `OuraToken`

ID `SYMBOL-88f8e0ce12c899fe` · `backend/models/oura_token.py`.

```python
OuraToken(Base)
```

Nejvýše jeden OAuth záznam na účet. Drží přístupový a obnovovací token, typ, expiraci, scopes a aktivitu. Šifrování a obnova jsou chováním služby, nikoli vlastností SQL Text. Není to token pro přihlášení do GlucoBite. Osobní export přístupy rediguje; odvolání integračního souhlasu má vlastní postup odpojení.

**Vstupy, výstupy a vazby:** [Úplná karta `oura_tokens`](../../technika/data/integrace.md#db-oura-tokens) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-d1d3df20c77e5e57"></a>
## `PasswordResetToken`

ID `SYMBOL-d1d3df20c77e5e57` · `backend/models/password_reset_token.py`.

```python
PasswordResetToken(Base)
```

Hash náhodného tokenu, expirace a used určují použitelnost resetu. Výchozí created_at vzniká Python callbackem, ne serverovým SQL defaultem. FK na users nemá ON DELETE CASCADE, proto se tokeny explicitně mažou před účtem. Existence řádku není potvrzením odeslaného e-mailu; request jej potvrzuje před voláním e-mailové cesty. Podrobné větve a souběh jsou v API autentizace.

**Vstupy, výstupy a vazby:** [Úplná karta `password_reset_tokens`](../../technika/data/ucet.md#db-password-reset-tokens) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-a4e0a8c3d62b132b"></a>
## `PasswordResetToken.lambda#1`

ID `SYMBOL-a4e0a8c3d62b132b` · `backend/models/password_reset_token.py`.

```python
lambda 
```

Callback Python defaultu created_at vrátí aktuální timezone-aware UTC datetime při použití defaultu ORM. Nemá vlastní I/O ani argumenty a nevytváří token. Není server_default, tedy přímý SQL INSERT jej sám nespustí.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-9b308421cdba41ff"></a>
## `PasswordResetToken.generate_token`

ID `SYMBOL-9b308421cdba41ff` · `backend/models/password_reset_token.py`.

```python
generate_token() -> str
```

Statická metoda vrátí secrets.token_urlsafe(64), tedy náhodné přístupové tajemství pro reset. Použije systémový zdroj náhody, neuloží DB řádek ani neodešle e-mail. Volající request_reset ukládá hash a tajemství předá e-mailové cestě; neuvádí se do dokumentačních příkladů skutečného účtu.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-304f53110f0f6b59"></a>
## `PasswordResetToken.expiry_time`

ID `SYMBOL-304f53110f0f6b59` · `backend/models/password_reset_token.py`.

```python
expiry_time() -> datetime
```

Statická metoda vezme now UTC a přičte jednu hodinu. Vrátí okamžik expirace bez DB zápisu; způsob porovnání přesné hrany při resetu určuje router. Volá request_reset při vytvoření resetovacího řádku.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-6f83780430ce849d"></a>
## `PublicFood`

ID `SYMBOL-6f83780430ce849d` · `backend/models/public_food.py`.

```python
PublicFood(Base)
```

Katalog bez osobního user_id; hodnoty jsou na 100 g, zatímco serving_size_g popisuje případnou porci. Zdroj, jeho identifikátor, čas stažení a confidence slouží původu dat. Nejde o osobní jídelníček. Metoda to_dict vrací katalogové hodnoty a původ, vynechává časová metadata; nedopočítává sacharidy ani neprovádí síťový dotaz.

**Vstupy, výstupy a vazby:** [Úplná karta `public_foods`](../../technika/data/jidlo.md#db-public-foods) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-1bf4b1457c1dec41"></a>
## `PublicFood.to_dict`

ID `SYMBOL-1bf4b1457c1dec41` · `backend/models/public_food.py`.

```python
to_dict(self) -> dict
```

Z instance vytvoří nový dict se 17 katalogovými údaji: identitou, barcode, názvy/značkou, šesti výživovými a dvěma porcovými údaji, zdrojem, jeho ID, confidence a kategorií. Přesný soupis obsahuje tělo a datová tabulka; časové sloupce last_fetched_at/created_at/updated_at vynechá. Zachová None, neprovádí přepočet porce ani validaci. Volá food_lookup_service.food_to_dict, který přidává příznaky původu/vlákniny/čerstvosti. Přístup k atributům u načtené instance je běžná serializace; případné ORM lazy/expired načtení závisí na stavu session.

**Ověření:** tělo funkce a registrace/citovaný volající byly staticky přečteny. Zde není vykázán nový databázový ani nativní integrační běh.

<a id="symbol-05e5435971bfa7dd"></a>
## `RefreshToken`

ID `SYMBOL-05e5435971bfa7dd` · `backend/models/refresh_token.py`.

```python
RefreshToken(Base)
```

Řádky více relací jednoho účtu. Přes název token ukládá současná zapisující cesta hash, zatímco klient drží tajemství v cookie. Exspirace a is_revoked řídí možnost získat nový access token. Odvolání neodvolává již vydaný access JWT. Osobní export tyto řádky vynechává, úplný výmaz je maže.

**Vstupy, výstupy a vazby:** [Úplná karta `refresh_tokens`](../../technika/data/ucet.md#db-refresh-tokens) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-4d38b140b9544299"></a>
## `ReportSnapshot`

ID `SYMBOL-4d38b140b9544299` · `backend/models/report_snapshot.py`.

```python
ReportSnapshot(Base)
```

Jeden JSONB souhrn po uživateli, datu vytvoření a délce období. generated_at je DATE, nikoli přesný okamžik; ten poskytuje created_at. metrics není uložené PDF ani přístupový token. Srovnání snímků musí respektovat stejné definice metrik a dokumentovanou verzi výpočtu.

**Vstupy, výstupy a vazby:** [Úplná karta `report_snapshots`](../../technika/data/dokumenty.md#db-report-snapshots) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-33a288f23ecf0a69"></a>
## `ReportToken`

ID `SYMBOL-33a288f23ecf0a69` · `backend/models/report_token.py`.

```python
ReportToken(Base)
```

Propojuje držitele odkazu s účtem, obdobím, exspirací a stavem odvolání. Současné vydávání používá token_hash; legacy token slouží kompatibilitě. Eviduje přístupy, vyloučené zdroje a potvrzení sdílení. pdf_cached je metadata příznak, nikoli důkaz existence a aktuálnosti celé cache. Cache a jobs mají i stav mimo tuto tabulku.

**Vstupy, výstupy a vazby:** [Úplná karta `report_tokens`](../../technika/data/dokumenty.md#db-report-tokens) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-c128d19142ad66f0"></a>
## `RescueEvent`

ID `SYMBOL-c128d19142ad66f0` · `backend/models/rescue_event.py`.

```python
RescueEvent(ChangeSeqMixin, Base)
```

Událost má čas, volitelné množství v jednotkách i sacharidy v g a jejich původ. Není to doporučené množství z kalkulačky. rescue_item_key je textový odkaz na katalog, hypo_event_id je celé číslo bez FK; model nedokládá existenci samostatné tabulky hypo epizod. Idempotency_key je zde nullable a má jinou délku než u běžných měření. Rozlišujte neznámé gramy a skutečnou nulu.

**Vstupy, výstupy a vazby:** [Úplná karta `rescue_events`](../../technika/data/udalosti.md#db-rescue-events) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-0f3043065b4dfc00"></a>
## `UserRescueItem`

ID `SYMBOL-0f3043065b4dfc00` · `backend/models/rescue_item.py`.

```python
UserRescueItem(Base)
```

Položka popisuje název, jednotku, gramy na jednotku, typ sacharidu a ověření gramáže. Nejde o událost příjmu. item_key je unikátní po uživateli; is_default, pořadí a tombstone ovlivňují nabídku. Chybějící grams_per_unit neznamená nulové sacharidy. Změna katalogové gramáže nemá být zaměněna za doložení již zaznamenaného příjmu.

**Vstupy, výstupy a vazby:** [Úplná karta `user_rescue_items`](../../technika/data/pomucky.md#db-user-rescue-items) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-db35ed847b0245a9"></a>
## `SensorSession`

ID `SYMBOL-db35ed847b0245a9` · `backend/models/sensor_session.py`.

```python
SensorSession(Base)
```

Senzorová relace má klientský identifikátor unikátní po účtu, začátek, očekávané trvání, případný konec, typ/sérii a stav odpočtu zásoby. Očekávaná životnost není zaručená dostupnost měření. supply_deducted chrání návaznost na zásoby; is_deleted odlišuje odstraněný záznam. Aktuální přenos CGM se ověřuje jinde než existencí relace.

**Vstupy, výstupy a vazby:** [Úplná karta `sensor_sessions`](../../technika/data/pomucky.md#db-sensor-sessions) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-b3b12ce3ddea2f50"></a>
## `StudyInvite`

ID `SYMBOL-b3b12ce3ddea2f50` · `backend/models/study_invite.py`.

```python
StudyInvite(Base)
```

Globální zásoba hashů registračních kódů se stavem použití. created_by a used_by_user_id jsou obyčejná celá čísla bez FK; odstranění účtu je automaticky nenuluje. Null expires_at znamená kód bez časové expirace podle příslušné služby. Unikátní hash zabraňuje duplicitnímu řádku, sám však nezajišťuje atomické spotřebování kódu dvěma žádostmi.

**Vstupy, výstupy a vazby:** [Úplná karta `study_invites`](../../technika/data/ucet.md#db-study-invites) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-131986705840ef5c"></a>
## `SupplyOperationReceipt`

ID `SYMBOL-131986705840ef5c` · `backend/models/supply_operation_receipt.py`.

```python
SupplyOperationReceipt(Base)
```

Dítě konkrétní zásoby bez vlastního user_id. Unikátní dvojice supply_id a klíč dovoluje rozpoznat opakovaný odpočet/doplnění. Uchovává druh a velikost operace, nikoli kompletní historii každého stavu quantity. Při výmazu rodiče mizí kaskádou; pro export/vlastnictví se dohledává uživatel přes zásobu.

**Vstupy, výstupy a vazby:** [Úplná karta `supply_operation_receipts`](../../technika/data/pomucky.md#db-supply-operation-receipts) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-d0da16f2b2a6f9da"></a>
## `TrainingSuppression`

ID `SYMBOL-d0da16f2b2a6f9da` · `backend/models/training_suppression.py`.

```python
TrainingSuppression(Base)
```

Globální evidence pseudonymního subject_id bez FK users, záměrně může přežít účet. Unikátní subjekt má důvod, příznak nahrazení a jeho čas. Pseudonym není důkaz nevratné anonymizace. Stav se musí respektovat při tvorbě dat a navazuje na samostatný deník potlačení používaný při obnově.

**Vstupy, výstupy a vazby:** [Úplná karta `training_suppressions`](../../technika/data/souhlasy.md#db-training-suppressions) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-20f7aec47ec384c1"></a>
## `User`

ID `SYMBOL-20f7aec47ec384c1` · `backend/models/user.py`.

```python
User(Base)
```

Jeden účet určuje vlastníka osobních dat. E-mail a uživatelské jméno jsou samostatně unikátní; hash hesla slouží přihlášení, is_active dostupnosti účtu a is_admin správcovské roli. email_verified je evidenční příznak, nikoli zde doložená automatická brána všech endpointů. created_via zachycuje původ účtu. Vytvoření účtu doplňuje profil a výchozí nastavení; fyzický výmaz řídí služba dat subjektu, ne samotný model.

**Vstupy, výstupy a vazby:** [Úplná karta `users`](../../technika/data/ucet.md#db-users) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-d03cd72b45ff8123"></a>
## `UserAppSettings`

ID `SYMBOL-d03cd72b45ff8123` · `backend/models/user_app_settings.py`.

```python
UserAppSettings(Base)
```

Jeden JSONB objekt nastavení na účet. Sloupce neurčují, které klíče lze přijmout: tuto smlouvu a slučování určuje API a mobil. Přítomnost zálohy neznamená, že Android již povolil systémová oprávnění nebo že všechny lokální přepínače jsou právě aktivní. Změna serverového objektu a obnovení do telefonu jsou různé kroky.

**Vstupy, výstupy a vazby:** [Úplná karta `user_app_settings`](../../technika/data/ucet.md#db-user-app-settings) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-1d8cc630abb662c0"></a>
## `UserConsent`

ID `SYMBOL-1d8cc630abb662c0` · `backend/models/user_consent.py`.

```python
UserConsent(Base)
```

Řádky účtu a účelu obsahují status, verzi, požadovaný i zobrazený jazyk, původ a časy udělení/odvolání. Model nemá unikátní omezení uživatel–účel; aktuální stav musí vybrat služba. Jediný záznam souhlasu nelze vykládat jako oprávnění ke všem účelům ani jako systémové oprávnění Androidu.

**Vstupy, výstupy a vazby:** [Úplná karta `user_consents`](../../technika/data/souhlasy.md#db-user-consents) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-8f8d62b3c3e4e210"></a>
## `UserDataSource`

ID `SYMBOL-8f8d62b3c3e4e210` · `backend/models/user_data_source.py`.

```python
UserDataSource(Base)
```

Jedna volba po účtu a source_key. Povolené intent jsou use/dont_use/pause; původ nastavení set_by je user/wizard/system. Je to uživatelský záměr, nikoli důkaz připojení, čerstvosti, uděleného souhlasu nebo fyzického nošení. Výběr a kvalita dat se musí posuzovat odděleně.

**Vstupy, výstupy a vazby:** [Úplná karta `user_data_sources`](../../technika/data/integrace.md#db-user-data-sources) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-3476bd4bec1dccfc"></a>
## `UserPenConfig`

ID `SYMBOL-3476bd4bec1dccfc` · `backend/models/user_pen_config.py`.

```python
UserPenConfig(Base)
```

Unikátní po účtu a pen_id. Obsahuje vzhled a typ/podtyp inzulinu, náplň, prahy, sledování jehly a krok dávky. Množství náplně je evidence aplikace, ne přímé měření obsahu pera. Řádek se zálohuje/synchronizuje samostatně od dávkových událostí. is_deleted umožňuje označené odstranění konfigurace.

**Vstupy, výstupy a vazby:** [Úplná karta `user_pen_configs`](../../technika/data/pomucky.md#db-user-pen-configs) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

<a id="symbol-79408ccad4866405"></a>

### `UserProfile`

**ID:** `SYMBOL-79408ccad4866405` · **Zdroj:** `backend/models/user_profile.py:28–118`.

```python
class UserProfile(Base):
```

**Účel:** Uchovává jediný současný pacientský profil účtu, nově také dobrovolné pohlaví a stav těhotenství.

**Vstupy:** ORM mapované sloupce tabulky user_profiles; user_id odkazuje na users.id, osobní hodnoty mohou být null. Přesná deklarace a význam každého pole jsou samostatné.

**Výstup:** ORM třída s primárním id, unikátním vlastníkem, 28 sloupci a dvěma tabulkovými metadaty. Generované konstrukční metody nejsou vlastní zdrojové funkce.

**Postup a větve:** Deklaruje nullable hodnoty a konkrétní serverové defaulty. Nová sex/pregnancy_status jsou String(16), bez ORM enum nebo zdejšího CheckConstraint. Aktuální typ inzulinu pro konkrétní pero zde nemá vlastní profilový sloupec.

**Vedlejší účinky:** Samotná deklarace nevytvoří DB tabulku ani neuloží profil. Konstrukce instance připraví stav pro pozdější flush; výzkumné odeslání tím nevzniká.

**Chyby a meze:** Jedinečnost a FK jsou deklarované databázové invarianty, jejich skutečné nasazení se zde neověřovalo. Úvod o nullable všech sloupců neplatí pro id, user_id a timestamps. Model sám nevynucuje vstupní rozsahy API, anamnestickou správnost nebo klinickou vhodnost.

**Volající a souvislosti:** Profilový GET/PUT vybírá celé ORM UserProfile a _to_response čte 26 odpovědních atributů. AuthService při registraci zakládá řádek i bez osobních údajů; health_readings jej může založit a zrcadlit váhu/HbA1c. K9 sleduje jen 11 vyjmenovaných profilových polí. Donation čte konkrétní demografické sloupce, _vyber_korekce cíle/ISF/preference. Každý čtenář tedy nemusí vybírat jen omezené sloupce; nejde o historii všech údajů.

**Čas a souběh:** created_at a updated_at mají serverový now při vložení; updated_at zde nemá ORM onupdate. Zapisující cesta určuje okamžik změny. FK CASCADE a unique vlastníka nejsou zámek souběžného založení nebo změny.

**Pole a ověření:** [Přesná pole a validační rozdíly](profil-pole-a-validace.md). Současný stav je staticky přečtený; starší provedené kontroly mají vlastní původní SHA a rozsah. Nové demografické položky nebyly tímto během vykonány.

[Databázová karta profilu](../../technika/data/ucet.md#db-user-profiles) zachovává tabulkové vazby. Model sám nespouští migrační SQL ani zdravotní výpočet.

<a id="symbol-967b7b48d58e9dbb"></a>
## `UserSupply`

ID `SYMBOL-967b7b48d58e9dbb` · `backend/models/user_supplies.py`.

```python
UserSupply(Base)
```

Samostatná zásoba daného druhu s množstvím, jednotkami na kus, délkou použití a prahem. quantity nemá jeden univerzální fyzikální význam pro všechny kind; interpretace vychází z druhu zásoby. auto_track řídí automatický odpočet, ne doručování nového materiálu. Model nevyžaduje unikátní kombinaci uživatele a druhu, takže může existovat více položek.

**Vstupy, výstupy a vazby:** [Úplná karta `user_supplies`](../../technika/data/pomucky.md#db-user-supplies) uvádí všechna pole a omezení. Použití v API/services odpovídá scénáři této tabulky; obecné konstrukční účinky a chyby jsou popsány výše. Tato třída sama nemá vlastní aplikační metodu kromě případů rozvedených samostatně níže.

U modelu ModelAShadowPrediction jsou od schématu 0103 přidané dvě nullable 90% meze; [aktuální význam a migrace](../../technika/model-a-interval-90.md) doplňují jeho kartu i úplný datový slovník.

Aktuální zdrojové snímky přezkoumané 25. října 2026: `backend/models/consent_purpose.py` SHA-256 `6909c026b51d4761315c81f2a60b316299cf16d8531fc578e9e0281f8253a053`. Původní vykonané důkazy si zachovávají vlastní otisk a časový rozsah.
