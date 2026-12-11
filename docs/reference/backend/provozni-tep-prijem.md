# Reference příjmu provozního tepu

Vlastník oblasti: backend a provozní kontrakty. Zdrojově a nezávisle přezkoumáno 24.10.2026. [Modul a návaznosti](../../technika/provozni-tep-prijem.md). Sedm původních ID,bez nového vykonaného aplikačního případu.

## Přesná pole payloadu

`device_id` je povinné; ostatní položky mají default `None`. `TechStr` znamená str s max_length 48; `_COUNTER_MAX = 9999`. Chybějící optional pole se při uložení mění na NULL, nejde o patch.

| Pole | Přesná deklarovaná anotace | Default |
| --- | --- | --- |
| `device_id` | `Annotated[str, Field(min_length=4, max_length=64, pattern=r"^[A-Za-z0-9_.\-]+$")]` | povinné |
| `sent_at` | `Optional[datetime]` | `None` |
| `app_version` | `Annotated[Optional[str], Field(max_length=32)]` | `None` |
| `os_name` | `Annotated[Optional[str], Field(max_length=16)]` | `None` |
| `os_sdk` | `Annotated[Optional[int], Field(ge=0, le=999)]` | `None` |
| `monitoring_enabled` | `Optional[bool]` | `None` |
| `fgs_running` | `Optional[bool]` | `None` |
| `last_cycle_fgs_at` | `Optional[datetime]` | `None` |
| `last_cycle_wm_at` | `Optional[datetime]` | `None` |
| `last_cycle_fg_at` | `Optional[datetime]` | `None` |
| `last_reading_measured_at` | `Optional[datetime]` | `None` |
| `last_reading_source` | `Annotated[Optional[str], Field(max_length=32)]` | `None` |
| `last_push_success_at` | `Optional[datetime]` | `None` |
| `consecutive_failures` | `Annotated[Optional[int], Field(ge=0, le=_COUNTER_MAX)]` | `None` |
| `last_error_code` | `Optional[TechStr]` | `None` |
| `last_error_at` | `Optional[datetime]` | `None` |
| `backend_token_fault_code` | `Optional[TechStr]` | `None` |
| `backend_token_unavailable_since` | `Optional[datetime]` | `None` |
| `watchdog_armed_for` | `Optional[datetime]` | `None` |
| `watchdog_last_fired_at` | `Optional[datetime]` | `None` |
| `watchdog_fired_count` | `Annotated[Optional[int], Field(ge=0, le=_COUNTER_MAX)]` | `None` |
| `perm_notifications` | `Optional[bool]` | `None` |
| `perm_battery_unrestricted` | `Optional[bool]` | `None` |
| `perm_exact_alarms` | `Optional[bool]` | `None` |
| `perm_dnd_policy` | `Optional[bool]` | `None` |
| `dnd_bypass_active` | `Optional[bool]` | `None` |
| `hc_permissions_granted` | `Optional[bool]` | `None` |
| `alarm_low_enabled` | `Optional[bool]` | `None` |
| `alarm_high_enabled` | `Optional[bool]` | `None` |
| `alarm_signal_loss_enabled` | `Optional[bool]` | `None` |
| `cgm_source` | `Annotated[Optional[str], Field(max_length=32)]` | `None` |
| `cgm_source_connected` | `Optional[bool]` | `None` |



<a id="SYMBOL-7e7d5912ea0bea7b"></a>

## `post_heartbeat`

`SYMBOL-7e7d5912ea0bea7b` · `backend/routers/monitor_heartbeat.py:36–47` · SHA256 `c1ade7c5e0f88d69aa20a62d14f36fa67ff55bfe27de65f121f4075370b4e35f`

```python

async def post_heartbeat(
    payload: MonitorHeartbeatIn,
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
) -> MonitorHeartbeatAck:

```

**Účel:** Přijme autentizovaný provozní snapshot instalace, uloží jej a vrátí serverový čas příjmu s doporučeným intervalem.

**Vstupy:** MonitorHeartbeatIn payload; current_user=Depends(get_current_user); db=Depends(get_db).

**Výstup:** MonitorHeartbeatAck při HTTP 200, received_at z uloženého row nebo fallback nowUTC, next_after_seconds int config property nebo default 1800.

**Postup:** Await record_heartbeat(db, current_user.id, payload), pak konstruuje ACK. Interval je int(getattr(settings, patient_ops_heartbeat_interval_sec, 1800)), bez zdejšího clampu nebo positivity validace.

**Vedlejší účinky:** DB SELECT/insert/update/commit/refresh přes service. Vlastní route neprovádí provider request nebo odeslání notifikace.

**Chyby a meze:** Auth/payload chyby nastanou před tělem. Service/DB/config int/response chyby propagují. Neplatný interval může způsobit chybu až po již commitnutém tepu.

**Volající:** POST /api/v1/monitor-heartbeat, main.py registrace 222. Mobil MonitorHeartbeatReporter._odesliJeden dělá HTTP POST a po 2xx uloží klientský lastSent/otisk a čte next interval.

**Čas a souběh:** ACK potvrzuje zpracování příjmu podle této cesty, ne funkčnost alarmu nebo ověřené oprávnění telefonu. Route nemá vlastní serverový interval limiter ani consent dependency; aktuální skutečný config se nečetl.

**Závislosti:** record_heartbeat; MonitorHeartbeatIn/Ack; get_current_user/get_db; settings.patient_ops_heartbeat_interval_sec jen zdrojový odkaz; datetime.nowUTC.



<a id="SYMBOL-3e579b63e98cd923"></a>

## `_require_aware`

`SYMBOL-3e579b63e98cd923` · `backend/schemas/monitor_heartbeat.py:39–44` · SHA256 `b443cec53869539e37d1122d3943a8ea602c52b5868f6322340cadefa7c1030c`

```python

def _require_aware(value: Optional[datetime]) -> Optional[datetime]:

```

**Účel:** Odmítne naivní volitelný timestamp a ostatní převede do UTC.

**Vstupy:** Optional[datetime] value po základním parsingu payload pole.

**Výstup:** None nebo value.astimezone(timezone.utc); při tzinfoNone ValueError timestamp_must_be_timezone_aware.

**Postup:** None ponechá, pak kontroluje přímo tzinfo is None a případně vyhodí; aware převádí astimezoneUTC. Nemá textový parsing nebo odhad lokální zóny.

**Vedlejší účinky:** Pouze nový datetime v paměti.

**Chyby a meze:** Při validaci vstupu zabalí Pydantic ValueError do modelové chyby. Nesprávný přímý typ/tz může propagovat další chyby. Stáří nebo budoucnost času neověřuje.

**Volající:** MonitorHeartbeatIn._tz_aware pro deset timestamp polí.

**Čas a souběh:** UTC převod zachovává okamžik. None znamená neznámý údaj, ne aktuální čas. Received_at neprochází tímto helperem, protože je serverová hodnota service.

**Závislosti:** datetime.astimezone; timezone.utc; _tz_aware.



<a id="SYMBOL-ee09e2aa1613ef9a"></a>

## `MonitorHeartbeatIn`

`SYMBOL-ee09e2aa1613ef9a` · `backend/schemas/monitor_heartbeat.py:47–130` · SHA256 `b443cec53869539e37d1122d3943a8ea602c52b5868f6322340cadefa7c1030c`

```python

class MonitorHeartbeatIn(BaseModel):

```

**Účel:** Vymezuje allowlist 32 vstupních polí provozního snapshotu pro jednu klientskou instalaci.

**Vstupy:** Device_id jediný povinný str 4–64 s regexem A-Za-z0-9_.-; 31optional polí defaultNone. Přesné názvy/typy/defaulty v pole-kontraktu.json. Skupiny:client times, app/OS, monitoring/cykly, zdroj/poslednípush, error/counter, watchdog, oprávnění a přepínače alarmů.

**Výstup:** Pydantic payload model s extra forbid; nenese žádné deklarované float pole.

**Postup:** Validuje délky(technicalstr48, appver32, OS16, source32), SDK0–999, counters 0–9999, optional bool/datetime. Deset časů validuje _tz_aware, os_name normalizuje _os. Ostatní krátká str pole nejsou uzavřené enumy ani obsahový filtr.

**Vedlejší účinky:** Validace v paměti; nečte skutečná oprávnění zařízení a nevyhodnocuje klinický alarm.

**Chyby a meze:** Neznámé fieldy nebo nevyhovující deklarované typy/meze odmítnou celý request. No-float+extra forbid neprokazuje obsah všech povolených textových/celočíselných polí ani pravdivost self-reportu. Nepřidává schema defaultTrue/False.

**Volající:** post_heartbeat a record_heartbeat. Mobil buildPayload má vlastní explicitní allowlist a None hodnoty vynechává.

**Čas a souběh:** Client timestampy mohou být budoucí/staré, pokud jsou aware; neudává se pořadí mezi nimi. Server pak i vynechané optional hodnoty vezme z modelovýchNone a přepíše jimi dřívější stav.

**Závislosti:** BaseModel/ConfigDict extra forbid; Annotated/Field; TechStr; _tz_aware/_os; pole-kontraktu.json.



<a id="SYMBOL-730e8da686635c44"></a>

## `MonitorHeartbeatIn._tz_aware`

`SYMBOL-730e8da686635c44` · `backend/schemas/monitor_heartbeat.py:121–122` · SHA256 `b443cec53869539e37d1122d3943a8ea602c52b5868f6322340cadefa7c1030c`

```python

def _tz_aware(cls, value: Optional[datetime]) -> Optional[datetime]:

```

**Účel:** Zprostředkuje stejnou timezone kontrolu pro deset klientských časových polí.

**Vstupy:** Optional[datetime] value a cls; field_validator pro sent_at, FGS/WM/FG cykly, last_reading_measured_at, last_push_success_at, last_error_at, backend_token_unavailable_since, watchdog_armed_for/watchdog_last_fired_at.

**Výstup:** Přímo návrat _require_aware(value).

**Postup:** Jediné delegování; žádné porovnání více polí nebo now.

**Vedlejší účinky:** Pouze normalizovaná hodnota modelu.

**Chyby a meze:** Propaguje ValueError a další chyby _require_aware do validačního procesu; None je povolené.

**Volající:** Pydantic after field_validator MonitorHeartbeatIn pro uvedená pole.

**Čas a souběh:** Všech deset klientských časů se srovná do UTC; server received_at se sem neposílá. Nevaliduje clock skew ani čerstvost.

**Závislosti:** field_validator; classmethod; _require_aware.



<a id="SYMBOL-50af2462e062e400"></a>

## `MonitorHeartbeatIn._os`

`SYMBOL-50af2462e062e400` · `backend/schemas/monitor_heartbeat.py:126–130` · SHA256 `b443cec53869539e37d1122d3943a8ea602c52b5868f6322340cadefa7c1030c`

```python

def _os(cls, value: Optional[str]) -> Optional[str]:

```

**Účel:** Normalizuje jediný uzavřenější OS label na android, ios, other nebo None.

**Vstupy:** Optional[str] value po základní délkové validaci pole os_name(max 16).

**Výstup:** None při None, jinak trim/lower hodnotu android/ios nebo other.

**Postup:** PřiNone vrátíNone, ostatní strip/lower a membership v _ALLOWED_OS. Prázdný nebo neznámý text→other, nikoliNone.

**Vedlejší účinky:** Jen modelové pole v paměti.

**Chyby a meze:** Základní typ/délka může selhat ještě před after validátorem. Přímé neřetězcové volání může selhat na strip. Neověřuje skutečnou platformu requestu.

**Volající:** Pydantic field_validator(os_name) na MonitorHeartbeatIn.

**Čas a souběh:** OS label není identity device nebo zdravotní stav. Normalizace nemění ostatní technical stringy.

**Závislosti:** _ALLOWED_OS={android, ios}; field_validator; classmethod; str.strip/lower.



<a id="SYMBOL-a9447a9c343f9969"></a>

## `MonitorHeartbeatAck`

`SYMBOL-a9447a9c343f9969` · `backend/schemas/monitor_heartbeat.py:133–142` · SHA256 `b443cec53869539e37d1122d3943a8ea602c52b5868f6322340cadefa7c1030c`

```python

class MonitorHeartbeatAck(BaseModel):

```

**Účel:** Vymezuje příjmový ACK a serverem navržený interval pro další běžný tep.

**Vstupy:** received_at:datetime a next_after_seconds:int, obě povinné.

**Výstup:** Pydantic response model; neobsahuje stav alarmu nebo outcome klinického rozhodnutí.

**Postup:** Deklarativní dvě pole, bez timezone-aware/positive/minmax vlastního validatoru. Route dodává serverový row timestamp a int config.

**Vedlejší účinky:** Pouze serializace odpovědi.

**Chyby a meze:** Obecné Pydantic response chyby; neověřuje správnost nebo bezpečné meze config čísla. ACK může být vytvořen až po commitu.

**Volající:** post_heartbeat jako response_model i konstruktor. Mobil _applyServerInterval čte jen next_after_seconds jako int, při nečitelném body nechá starý interval.

**Čas a souběh:** Mobil uložený interval pro běžný stav následně clampuje 300–86400s; změna stavu může poslat po 300 s a force přebije obě brzdy. ACK není tvrdá globální dolní mez všech POSTů a server received_at mobilní interval parser nepoužívá.

**Závislosti:** BaseModel; post_heartbeat; MonitorHeartbeatReporter._applyServerInterval/_odesliJeden/shouldSendNow.



<a id="SYMBOL-ad8d947bfe8ce81d"></a>

## `record_heartbeat`

`SYMBOL-ad8d947bfe8ce81d` · `backend/services/monitor_heartbeat_service.py:72–101` · SHA256 `3593ff785a84f8c2f68caf27988e07835ba71b29a451adab17eb1a032d77c6e8`

```python

async def record_heartbeat(
    db: AsyncSession,
    user_id: int,
    payload: MonitorHeartbeatIn,
    *,
    now: datetime | None = None,
) -> DeviceMonitorHeartbeat:

```

**Účel:** Přepíše poslední známý snapshot pro explicitní user+device_id a vrátí uložený row.

**Vstupy:** AsyncSession db, int user_id, MonitorHeartbeatIn payload; optional keyword now:datetime|None. _MAPPED_FIELDS explicitní tuple 31 optional polí.

**Výstup:** DeviceMonitorHeartbeat po commit+refresh.

**Postup:** Stamp=now or nowUTC. SELECT user_id+payload.device_id, scalar_one_or_none. Nenalezený row vytvoří/add; received_at=stamp, pak každé pole allowlistu setattr z payload včetně None. Commit, refresh, return. Nejde o PostgreSQL ON CONFLICT statement.

**Vedlejší účinky:** DB SELECT a insert/update, commit a refresh sdílené caller session. Neuchovává předchozí snapshoty a nic neplánuje/neodesílá.

**Chyby a meze:** Bez catch/rollback/savepoint. Souběžné SELECT-none první requesty mohou narazit na unique constraint. Config ACK chyby jsou až mimo tuto funkci. Ručně předané now se zde timezone/future nekontroluje.

**Volající:** post_heartbeat; další aktivní vlastní serverový caller record_heartbeat nenalezen. PatientOps data čte samostatně z modelu.

**Čas a souběh:** Autoritou příjmu je serverový received_at, payload.sent_at jej neurčuje. Každý request přepíše i omitted→modelNone; nejde o patch merge nebo pořadí podle client sent_at. Jeden row na pár, user může mít více deviceID a nová ID přidávají rows.

**Závislosti:** DeviceMonitorHeartbeat; SQLAlchemy select; _MAPPED_FIELDS; getattr/setattr; datetime.nowUTC; db.commit/refresh.
