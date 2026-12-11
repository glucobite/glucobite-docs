# Reference plánovaného sběru: Dexcom, Libre, Oura a Garmin

[Reference](../README.md) · [Úplný průchod sběru](../../technika/sber-planovane-ulohy.md) · [Zdraví serveru](../../provoz/zdravi-serveru.md)

Vlastník: backendové integrace a provoz. Sedm karet Dexcom/Libre a odkazy na samostatnou úplnou referenci wearable plánovače. Původních 112 izolovaných kontrol zůstává dokladem svého snímku; změny U 12 mají dalších 107 serverových kontrol. Výběr účtů používá skutečný SQL v paměti; externí služby, souhlas, zámek a čekání byly výslovné náhrady. [Evidence vydání](../../zmeny/vydani.md) vymezuje snímek.

## Modul `backend/tasks/dexcom_sync.py`

<a id="symbol-a7772d2c74725e9a"></a>
### `_sync_user`

**ID:** `SYMBOL-a7772d2c74725e9a` · **Umístění:** `backend/tasks/dexcom_sync.py:131`

```python
_sync_user(user_id: int, key: str) -> None
```

Zkusí pro jediný účet synchronizovat Dexcom Share a zaznamená konec pokusu.

**Vstupy, výsledek, účinky a meze:** Vstupy jsou ID účtu a předaný šifrovací klíč. Vytvoří vlastní relaci a DexcomShareService, awaituje sync_from_db a loguje status/accepted. Běžnou chybu služby nebo kontextu zachytí a vypíše pouze její typ; samotné importy jsou před try. Potom zapisuje _last_run[user_id] současným UTC časem také po zachycené chybě, tedy čas pokusu. Tato mapa v modulu nemá čtení, které by zakazovalo další synchronizaci. Vrací None; počet přijatých dat nevrací volajícímu. Původní tělo je AST shodné, nové společné smyčkové scénáře provádějí jeho skutečné tělo s výslovnou RAM službou, nikoli dešifrování/cloud.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-538dcd5140194708"></a>
### `sync_all_dexcom`

**ID:** `SYMBOL-538dcd5140194708` · **Umístění:** `backend/tasks/dexcom_sync.py:147`

```python
sync_all_dexcom() -> int
```

Vybere účty způsobilé pro serverový sběr a zpracuje je postupně.

**Vstupy, výsledek, účinky a meze:** Bez settings.cred_encryption_key vrací 0 ještě před vlastní výběrovou databází. Jinak JOIN vyžaduje aktivní DexcomConnection i User. Pro všechna vybraná ID předem awaituje kontrolu souhlasu; její návratový bool nepoužívá k zastavení. Výběrovou relaci zavře před sekvenčními _sync_user pokusy. Vrací počet vybraných ID, také když uživatelská služba chybu zachytila nebo nepřijala žádné měření. Nejde o počet nových CGM hodnot. Tělo se nezměnilo; nové časování je v nadřazené smyčce. Nový pomocný dotaz pro časování má jiný filtr účtu a běží i po návratu 0 z této funkce.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).

<a id="symbol-6f3bd9caf824c85c"></a>
### `schedule_dexcom_sync`

**ID:** `SYMBOL-6f3bd9caf824c85c` · **Umístění:** `backend/tasks/dexcom_sync.py:199`

```python
schedule_dexcom_sync() -> None
```

Provádí hlavní serverové průchody a po nich vypočítá příští prodlevu.

**Vstupy, výsledek, účinky a meze:** Bez počátečního čekání kontroluje stop, zapisuje record_tick s nominálními 300 s a zkouší scheduler_lock. Při získání zámku awaituje sync_all_dexcom, při obsazení processed 0; po uvolnění zámku zaznamená success, vnější běžnou chybu jako error. Pak mimo tento zámek otevře pomocný dotaz na poslední čtení a s UTC časem po návratu dotazu a modulovým počítadlem `_extra_polls` (K-F9D-1) volá next_sleep_seconds. Výjimka pomocné větve vypíše align_failed s typem chyby a použije 300 s; už zaznamenaný výsledek hlavního tiku nepřepíše. Awaituje přerušitelné scheduler_sleep. Pomocný dotaz se tedy může provést po chybě, obsazeném zámku nebo vypnutém klíči; stop vzniklý uvnitř tiku jej také sám nepřeskočí. Doba práce/dotazu se přidává k požadované prodlevě. Funkce sama negarantuje příchod cloudových dat nebo dobu probuzení a nezavádí vlastní časový limit pomocného dotazu. CancelledError se běžným Exception blokem nepohltí.

**Souvislosti:** [Časování, výběr účtů a rozsah 29 případů](../../technika/dexcom-zarovnani.md) · [ostatní plánované úlohy](../../technika/sber-planovane-ulohy.md) · [souhlasové brány](../../technika/souhlasove-brany.md).


## Modul `backend/tasks/libre_sync.py`

<a id="symbol-f69ac7b6ff16ff94"></a>
### `_check_ingest_health`

**ID:** `SYMBOL-f69ac7b6ff16ff94` · **Umístění:** `backend/tasks/libre_sync.py:64`

```python
_check_ingest_health(user_id: int, res: dict, now: datetime) -> None
```

Sleduje výsledek Libre pokusů a omezuje opakování provozních chybových hlášení.

**Vstupy, výsledek, účinky a meze:** User_id, odpověď služby a now s pásmem. Status ok nastaví _last_ok bez kontroly accepted či času měření a smaže throttle. Disabled smaže _last_ok, ale throttle ponechá. Patient_missing/selection_required hlásí ihned s opakováním po >=30 min. Jiná první chyba založí 20 minutové okno. Po >=20 min explicitní sensor_present=False obnoví výchozí čas bez chyby; chybějící/None informace o senzoru chybu nepotlačí. Throttle sdílí obě chybové větve. Paměť není trvalá a restart začíná znovu.

**Souvislosti:** [Společná kapitola](../../technika/sber-planovane-ulohy.md) vysvětluje výběr účtů, pořadí, časování a tři různé pozorovatele. [Souhlasové brány](../../technika/souhlasove-brany.md) rozlišují pozorování a skutečné odpojení; [start serveru](../../technika/start-serveru.md) registruje a ukončuje smyčky.

<a id="symbol-de491464d4e454d8"></a>
### `_sync_user`

**ID:** `SYMBOL-de491464d4e454d8` · **Umístění:** `backend/tasks/libre_sync.py:130`

```python
_sync_user(user_id: int, key: str) -> None
```

Zkusí jednu Libre synchronizaci a následně vyhodnotí zdraví jejího výsledku.

**Vstupy, výsledek, účinky a meze:** Vlastní session, LibreLinkUpPoller(db,key).sync_from_db(user_id). Exception převede na status exception s názvem třídy; vrácený status error sám loguje jako info. Pozorovatel se volá i po chybě, jeho výjimka se beze zprávy potlačí. _last_run se pak nastaví jako čas pokusu. Importy jsou před try; zrušení úlohy se nepohlcuje. Bez vlastního commitu.

**Souvislosti:** [Společná kapitola](../../technika/sber-planovane-ulohy.md) vysvětluje výběr účtů, pořadí, časování a tři různé pozorovatele. [Souhlasové brány](../../technika/souhlasove-brany.md) rozlišují pozorování a skutečné odpojení; [start serveru](../../technika/start-serveru.md) registruje a ukončuje smyčky.

<a id="symbol-0390b14a43f68912"></a>
### `sync_all_libre`

**ID:** `SYMBOL-0390b14a43f68912` · **Umístění:** `backend/tasks/libre_sync.py:153`

```python
sync_all_libre() -> int
```

Vybere aktivní Libre spojení aktivních účtů a postupně vyvolá jejich sync.

**Vstupy, výsledek, účinky a meze:** Bez obecného šifrovacího klíče vrací 0 bez DB. Souhlas se zjišťuje před zpracováním celé skupiny; bool se ignoruje. Vrací počet vybraných uživatelů i při zachycených chybách nebo nulovém příjmu. SQL výběr není společnou transakcí s pozdějšími synchronizacemi. Odpojení a deaktivaci provádějí jiné služby.

**Souvislosti:** [Společná kapitola](../../technika/sber-planovane-ulohy.md) vysvětluje výběr účtů, pořadí, časování a tři různé pozorovatele. [Souhlasové brány](../../technika/souhlasove-brany.md) rozlišují pozorování a skutečné odpojení; [start serveru](../../technika/start-serveru.md) registruje a ukončuje smyčky.

<a id="symbol-244ee9ed0925022d"></a>
### `schedule_libre_sync`

**ID:** `SYMBOL-244ee9ed0925022d` · **Umístění:** `backend/tasks/libre_sync.py:200`

```python
schedule_libre_sync() -> None
```

Opakuje serverový Libre průchod s 60 sekundovým čekáním po každém běhu.

**Vstupy, výsledek, účinky a meze:** Tick vzniká před zámkem. Obsazený zámek znamená success 0; chyba celé dávky record_error, zachycené chyby jednotlivých uživatelů však nemusí. První pokus je ihned po startu smyčky, efektivní perioda je práce plus čekání. Přerušitelné scheduler_sleep a signál stop spolupracují s ukončením serveru; zrušení se šíří.

**Souvislosti:** [Společná kapitola](../../technika/sber-planovane-ulohy.md) vysvětluje výběr účtů, pořadí, časování a tři různé pozorovatele. [Souhlasové brány](../../technika/souhlasove-brany.md) rozlišují pozorování a skutečné odpojení; [start serveru](../../technika/start-serveru.md) registruje a ukončuje smyčky.

## Modul `backend/tasks/wearables_sync.py`

Současná úplná reference plánovače je v [Oura: plánovač a synchronizace](oura-sber.md). Níže zůstávají stabilní vstupy dřívějších odkazů.

<a id="symbol-f874c3a65ce713ef"></a>

[_oura_rows_written](oura-sber.md#symbol-f874c3a65ce713ef)

<a id="symbol-bc343c041f74df81"></a>

[_parse_watermark](oura-sber.md#symbol-bc343c041f74df81)

<a id="symbol-f450c625d711aa4d"></a>

[_oura_made_progress](oura-sber.md#symbol-f450c625d711aa4d)

<a id="symbol-b36a9fbb8af24e3f"></a>

[_check_oura_ingest_health](oura-sber.md#symbol-b36a9fbb8af24e3f)

<a id="symbol-33dfbf67e706cb37"></a>

[classify_garmin_ingest](oura-sber.md#symbol-33dfbf67e706cb37)

<a id="symbol-b69fa571679fccb6"></a>

[_check_garmin_ingest_health](oura-sber.md#symbol-b69fa571679fccb6)

<a id="symbol-ce588b2a01df4aff"></a>

[_sync_user_wearables](oura-sber.md#symbol-ce588b2a01df4aff)

<a id="symbol-190fef9ad83bf937"></a>

[sync_all_wearables](oura-sber.md#symbol-190fef9ad83bf937)

<a id="symbol-8ff6807c640a0de0"></a>

[schedule_wearables_sync](oura-sber.md#symbol-8ff6807c640a0de0)
