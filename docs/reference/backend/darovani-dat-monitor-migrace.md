# Darování dat: monitor a migrace0105

[Reference](../README.md) · [Backend a hranice](../../technika/darovani-dat-backend.md) · [API](../../api/darovani-dat.md)

Každá níže uvedená jednotka má vlastní významový popis současného zdroje. Čtení a pasivní inventura nejsou spuštění aplikace, DB, migrace nebo kryptografie. Datové položky jsou doplňkové kontrakty, nezvyšují počet pojmenovaných funkcí.


<a id="symbol-8a71281e52d30716"></a>

## `jeden_tik`

**ID:** `SYMBOL-8a71281e52d30716` · **Zdroj:** `backend/tasks/donation_export_monitor.py:35–68`.

```python
async def jeden_tik(session_factory: Optional[Callable]=None) -> int:
```

**Účel:** Provede jeden plánovací pokus přípravy balíčků a navazujícího odesílání čekajících.

**Vstupy:** Nullable session_factory, globální enabled a časově způsobilí uživatelé; výchozí nejvýše tři kandidáti stavby.

**Výstup:** Počet staveb s výsledkem K.R_OK; při zachycené chybě 0. Není to počet odeslaných objektů.

**Postup a větve:** Zapíše tick. Při globálním vypnutí zapíše success 0 bez DB. Jinak zjistí due uživatele, sekvenčně je staví a při nastavené schránce zavolá odesli_cekajici; odeslaný počet jen loguje. Record_success používá počet staveb.

**Vedlejší účinky:** Registry úloh, logy, DB, stavby/soubory a přes vybranou odesílací službu také síťové pokusy. Tato dokumentace žádný z nich neprovedla.

**Chyby a meze:** Širší tělo má catch Exception. Record_tick a vypnutá fast path jsou před tímto try, takže absolutní slib nikdy výjimka neplatí pro libovolné selhání těchto helperů.

**Volající a souvislosti:** schedule_donation_export_monitor; výběr a sestavení služby sluzba, přenos Root20. Dva odesílací limity se nesměšují s limitem počtu stavěných uživatelů.

**Čas a souběh:** Čas způsobilosti stavby je next_due_at. Čekající upload má vlastní podmínky; žádný přesný čas doručení se z návratového int neodvozuje.


<a id="symbol-b6b6386798b50aee"></a>

## `schedule_donation_export_monitor`

**ID:** `SYMBOL-b6b6386798b50aee` · **Zdroj:** `backend/tasks/donation_export_monitor.py:71–91`.

```python
async def schedule_donation_export_monitor():
```

**Účel:** Řídí životní cyklus plánovače darování a jeho databázový zámek.

**Vstupy:** Globální enabled, scheduler_stopping, scheduler_sleep a registry jméno úlohy.

**Výstup:** Asynchronní smyčka do ukončení scheduleru, bez vlastního uživatelského výsledku.

**Postup a větve:** Po logu a tick čeká 20 minut. Každá další iterace při vypnutí volá dormant tick bez zámku; při zapnutí požádá scheduler_lock a jen při získání volá tick. Potom čeká 3600 sekund.

**Vedlejší účinky:** Logování a evidence úlohy; při zapnutí také DB lock a všechny účinky dosaženého ticku včetně přípustného odesílání.

**Chyby a meze:** Catch chrání zapnutou zámkovou větev, nikoli každou vstupní nebo spánkovou operaci. Získání False jen zaloguje přeskočení; zpoždění práce a zastavování mění skutečnou kadenci.

**Volající a souvislosti:** Registrace scheduleru v main/start_scheduler je existující návaznost; jeden_tik vlastní jednotlivé běhy.

**Čas a souběh:** Nejde o přesný běh každou hodinu podle nástěnných hodin: spánek následuje až po práci. Globálně vypnutá cesta nedělá ani DB dotaz zámku.


<a id="symbol-bff554ee8ccffe43"></a>

## `_has_table`

**ID:** `SYMBOL-bff554ee8ccffe43` · `backend/migrations/versions/0105_darovani_dat.py:36–37` · SHA-256 `59f066f8f4e86f4b54ebc163a9fe875cad64db7ffd14878daa279530c266a511`.

```python
def _has_table(name: str) -> bool:
```

**Účel:** Zjistí existenci tabulky přes migrační spojení.

**Vstupy:** name:str; aktuální Alembic bind.

**Výsledek:** Bool has_table.

**Postup:** sa.inspect(op.get_bind()).has_table(name).

**Vedlejší účinky:** Metadata dotaz DB, žádné vytváření.

**Chyby a meze:** Neověřuje sloupce, indexy či úplnost stejnojmenné tabulky; chyby spojení propagují.

**Návaznosti:** upgrade a downgrade 0105.

**Čas a souběh:** Kontrola není atomický zámek proti dalšímu DDL; migrace koordinuje vnější proces.


<a id="symbol-e4376efd3c243d9b"></a>

## `_ts`

**ID:** `SYMBOL-e4376efd3c243d9b` · `backend/migrations/versions/0105_darovani_dat.py:40–44` · SHA-256 `59f066f8f4e86f4b54ebc163a9fe875cad64db7ffd14878daa279530c266a511`.

```python
def _ts(name: str, *, now: bool = False, nullable: bool = True) -> sa.Column:
```

**Účel:** Vytvoří časový Column descriptor pro migraci.

**Vstupy:** name,now=False,nullable=True.

**Výsledek:** sa.Column s DateTime(timezone=True).

**Postup:** nowTrue přidá server_default=func.now a vždy nullableFalse; jinak nullable podleparametru.

**Vedlejší účinky:** Konstruuje objekt, sama neprovede SQL.

**Chyby a meze:** nowTrue ignoruje dodané nullableTrue; nenastavuje onupdate nebo automatický převod starých dat.

**Návaznosti:** upgrade 0105 pro časové sloupce všech tří tabulek.

**Čas a souběh:** Serverové now je SQLdefault při vložení; neprokazuje skutečný čas budoucího buildu.


<a id="symbol-fedd60141bf14734"></a>

## `upgrade`

**ID:** `SYMBOL-fedd60141bf14734` · `backend/migrations/versions/0105_darovani_dat.py:47–125` · SHA-256 `59f066f8f4e86f4b54ebc163a9fe875cad64db7ffd14878daa279530c266a511`.

```python
def upgrade() -> None:
```

**Účel:** Přidá tři tabulky darování s jejich klíči a indexy.

**Vstupy:** Alembic spojení na revizi 0104; vlastní kontroly existence.

**Výsledek:** None po DDL směrem0105.

**Postup:** Každou tabulku vytváří jen pokud chybí; identity partialunique,settings userunique,packages UUIDunique a user_createdindex. Žádný backfill.

**Vedlejší účinky:** Provádí DDL pouze při skutečné migraci; v dokumentaci nebyla spuštěna.

**Chyby a meze:** Existující stejnojmennou tabulku ani chybějící index neopravuje. Komentář idempotentní není důkaz srovnání schématu; DDL chyby se zde nechytají.

**Návaznosti:** Alembic upgradehead/startup zámek.

**Čas a souběh:** Revize 0105 navazuje 0104; nemění sama léčebné výpočty, ale nevypovídá o dostupnosti feature flagu nebo příjemcích.


<a id="symbol-5e1fd42c90bd6373"></a>

## `downgrade`

**ID:** `SYMBOL-5e1fd42c90bd6373` · `backend/migrations/versions/0105_darovani_dat.py:128–136` · SHA-256 `59f066f8f4e86f4b54ebc163a9fe875cad64db7ffd14878daa279530c266a511`.

```python
def downgrade() -> None:
```

**Účel:** Odstraní databázové tabulky darování.

**Vstupy:** Alembic bind a existence tabulek.

**Výsledek:** None po destruktivním DDL směrem0104.

**Postup:** Pokud existují: packages index+table,settings table,identity index+table.

**Vedlejší účinky:** Odstraňuje jejich data; nemaže odchozí diskové soubory ani příjemcovy kopie.

**Chyby a meze:** Drop index používá konkrétní jméno bez zvláštního has_index; tabulka s chybějícím indexem může selhat. Nejde o reverzní obnovu identity a tajemství.

**Návaznosti:** Alembic downgrade; provozní záloha a obnova musí mít samostatný postup.

**Čas a souběh:** Pořadí respektuje FK packages→identity. Opakování po normálním odstranění není zárukou zotavení z částečného DDL nebo obnovy s jinou strukturou.


## Konstanty, indexové a validační vazby

| Zdroj a vlastník | Jméno | Význam |
|---|---|---|
| `backend/tasks/donation_export_monitor.py:27 / <module>` | `logger` | Logger monitoru; počty staveb a odeslání mají oddělené zprávy. |
| `backend/tasks/donation_export_monitor.py:29 / <module>` | `TASK_NAME` | Identita existující úlohy TASK_DONATION_EXPORT; nepřibývá nová samostatná úloha pro sender. |
| `backend/tasks/donation_export_monitor.py:30 / <module>` | `INTERVAL_SEC` | 3600 sekund spánku po iteraci. Délka práce se přidává; není přesný pevný wall-clock rozvrh. |
| `backend/tasks/donation_export_monitor.py:31 / <module>` | `PRVNI_BEH_PO_STARTU_SEC` | 20*60 sekund před prvním pokusem; skutečné ukončování spánku má scheduler helper. |
| `backend/tasks/donation_export_monitor.py:32 / <module>` | `MAX_BALICKU_ZA_TIK` | Výchozí nejvýše tři uživatelé způsobilí ke stavbě. Není společným limitem všech přenosů nebo DELETE schránky. |
| `backend/migrations/versions/0105_darovani_dat.py:30 / <module>` | `revision` | Alembic revize 0105 pro vytvoření tří darovacích tabulek. |
| `backend/migrations/versions/0105_darovani_dat.py:31 / <module>` | `down_revision` | Předchůdce0104 s historií parametrů; neurčuje sám skutečnou revizi nasazené DB. |
| `backend/migrations/versions/0105_darovani_dat.py:32 / <module>` | `branch_labels` | None: zde není vlastní pojmenovaná migrační větev. |
| `backend/migrations/versions/0105_darovani_dat.py:33 / <module>` | `depends_on` | None: zde není další výslovná závislost mimo down_revision. |
