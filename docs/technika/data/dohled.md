# Provozní a diagnostické záznamy

[Datový model](README.md) · [Technická příručka](../README.md) · [API](../../api/README.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Role tabulek, význam polí a ORM deklarace byly přečteny; nebyla otevřena skutečná databáze. SQL schéma existující instalace závisí také na provedených migracích. Pole ve schématu samo nedokládá aktivní uživatelskou funkci; neaktivní, historické a výpočty nanečisto jsou označené v kontextu.

<a id="db-app-error-log"></a>
## Diagnostická chyba — `app_error_log`

Drží původ, závažnost, typ/kód, případný HTTP kontext, verzi/platformu a fingerprint pro seskupování. occurrence_count může shrnovat více výskytů. user_id smí být null pro systémový záznam; zvláštní částečný unikátní index deduplikuje takové klíče. Uživatelské chyby podléhají výmazu účtu, systémové řádky nejsou automaticky jeho vlastnictvím.

Zdroj: `backend/models/app_error_log.py::AppErrorLog`. ID: `DB-app_error_log`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ano | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `occurred_at` | DATETIME (s pásmem); NULL ne | Čas výskytu chyby hlášený zdrojem. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(24); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `severity` | VARCHAR(10); NULL ne | Slovní závažnost podle pravidel daného typu události; diagnostika a vynechaný bolus nemají automaticky stejnou škálu. | Bez deklarovaného defaultu/onupdate. |
| `error_kind` | VARCHAR(80); NULL ne | Typ a volitelný podrobnější kód chyby. | Bez deklarovaného defaultu/onupdate. |
| `error_code` | VARCHAR(60); NULL ano | Typ a volitelný podrobnější kód chyby. | Bez deklarovaného defaultu/onupdate. |
| `http_status` | SMALLINT; NULL ano | HTTP kontext chyby: status, metoda a redigovaná cesta podle ingest smlouvy. | Bez deklarovaného defaultu/onupdate. |
| `http_method` | VARCHAR(8); NULL ano | HTTP kontext chyby: status, metoda a redigovaná cesta podle ingest smlouvy. | Bez deklarovaného defaultu/onupdate. |
| `endpoint` | VARCHAR(120); NULL ano | HTTP kontext chyby: status, metoda a redigovaná cesta podle ingest smlouvy. | Bez deklarovaného defaultu/onupdate. |
| `screen` | VARCHAR(60); NULL ano | Označení plochy aplikace, kde byla chyba zaznamenána. | Bez deklarovaného defaultu/onupdate. |
| `app_version` | VARCHAR(30); NULL ne | Verze aplikace hlášená zapisujícím klientem či procesem. | Bez deklarovaného defaultu/onupdate. |
| `platform` | VARCHAR(16); NULL ne | Hlášená platforma/operační systém klienta. | Bez deklarovaného defaultu/onupdate. |
| `os_version` | VARCHAR(60); NULL ano | Textová verze operačního systému. | Bez deklarovaného defaultu/onupdate. |
| `os_sdk` | SMALLINT; NULL ano | Číselná úroveň SDK systému klienta. | Bez deklarovaného defaultu/onupdate. |
| `device_manufacturer` | VARCHAR(40); NULL ano | Hlášený výrobce zařízení. | Bez deklarovaného defaultu/onupdate. |
| `device_model` | VARCHAR(60); NULL ano | Hlášený model zařízení; nemusí být přítomen u starších záznamů. | Bez deklarovaného defaultu/onupdate. |
| `fingerprint` | VARCHAR(64); NULL ne | Otisk normalizované chyby pro seskupování opakovaných výskytů. | Bez deklarovaného defaultu/onupdate. |
| `occurrence_count` | INTEGER; NULL ne | Počet výskytů zahrnutých do diagnostického záznamu; řádek nemusí znamenat jediný výskyt. | SQL: 1; Python: 1 |
| `detail` | JSONB; NULL ano | Strukturované podrobnosti výsledku nebo chyby; jejich schéma a případné šifrování určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(64); NULL ne | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'idempotency_key', name='uq_app_error_log_idem')`.
- `Index('ix_app_error_log_user_occurred', 'user_id', 'occurred_at')`.
- `Index('ix_app_error_log_created_at', 'created_at')`.
- `Index('ix_app_error_log_fingerprint', 'fingerprint', 'occurred_at')`.
- `Index('ix_app_error_log_source_occurred', 'source', 'occurred_at')`.
- `Index('uq_app_error_log_system_idem', 'idempotency_key', unique=True, postgresql_where=text('user_id IS NULL'))`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-app-event-log"></a>
## Události používání aplikace — `app_event_log`

Časově označený typ události a volitelný JSON payload, deduplikované po účtu a klíči. Oprávněný obsah payloadu určuje ingest a souhlasová brána; JSONB samo nic nerediguje. created_at označuje příjem, event_ts událost klienta. Není to účetní audit všech změn v DB.

Zdroj: `backend/models/app_event_log.py::AppEventLog`. ID: `DB-app_event_log`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `event_type` | VARCHAR(60); NULL ne | Typ události aplikace podle povolené ingest smlouvy. | Bez deklarovaného defaultu/onupdate. |
| `event_ts` | DATETIME (s pásmem); NULL ne | Čas události hlášený klientem. | Bez deklarovaného defaultu/onupdate. |
| `payload` | JSONB; NULL ano | Strukturovaná data události; povolené klíče a redakci určuje ingest, nikoli JSONB sloupec. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(64); NULL ne | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'idempotency_key', name='uq_app_event_log_idem')`.
- `Index('ix_app_event_log_user_ts', 'user_id', 'event_ts')`.
- `Index('ix_app_event_log_created_at', 'created_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-audit-logs"></a>
## Audit významných operací — `audit_logs`

Událost účtu, typu entity a staré/nové hodnoty s časem a síťovým kontextem. Na rozdíl od většiny osobních tabulek má uživatel FK SET NULL a hard-delete registr ji výslovně nemaže. To pouze odstraní přímou vazbu, nevymaže automaticky údaje uvnitř old_value/new_value ani IP. Výrok, že zachovaný audit je plně anonymní, by vyžadoval samostatný důkaz.

Zdroj: `backend/models/audit_log.py::AuditLog`. ID: `DB-audit_logs`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ano | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `action` | VARCHAR(100); NULL ne | Název auditované operace. | Bez deklarovaného defaultu/onupdate. |
| `entity_type` | VARCHAR(50); NULL ano | Typ a identifikátor dotčené entity v auditu, ne automaticky vynucená databázová vazba. | Bez deklarovaného defaultu/onupdate. |
| `entity_id` | INTEGER; NULL ano | Typ a identifikátor dotčené entity v auditu, ne automaticky vynucená databázová vazba. | Bez deklarovaného defaultu/onupdate. |
| `old_value` | JSON; NULL ano | JSON před/po operaci. SET NULL u user_id neodstraní automaticky identifikátory uvnitř těchto struktur. | Bez deklarovaného defaultu/onupdate. |
| `new_value` | JSON; NULL ano | JSON před/po operaci. SET NULL u user_id neodstraní automaticky identifikátory uvnitř těchto struktur. | Bez deklarovaného defaultu/onupdate. |
| `ip_address` | VARCHAR(45); NULL ano | Zaznamenaná síťová adresa požadavku podle serverové cesty a proxy. | Bez deklarovaného defaultu/onupdate. |
| `user_agent` | VARCHAR(500); NULL ano | Zaznamenaný klientský User-Agent, nikoli ověřená identita člověka. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ix_audit_logs_user_id', 'user_id')`.
- `Index('ix_audit_logs_action', 'action')`.
- `Index('ix_audit_logs_created_at', 'created_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-device-monitor-heartbeats"></a>
## Poslední provozní hlášení telefonu — `device_monitor_heartbeats`

Unikátní po účtu a zařízení. received_at je serverový příjem, sent_at čas tvrzený klientem. Stav monitoringu, cyklů, oprávnění a hlídače má mnoho nullable položek: neznámo není False. Tabulka neskladuje číselné měření CGM, ale může uvádět jeho čas a zdroj. Hlášení není důkaz, že telefon po přijetí zprávy dále běží nebo právě zvoní.

Zdroj: `backend/models/device_monitor_heartbeat.py::DeviceMonitorHeartbeat`. ID: `DB-device_monitor_heartbeats`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `device_id` | VARCHAR(64); NULL ne | Identita zařízení v dané integrační cestě; její kombinaci s účtem určuje unikátní klíč. | Bez deklarovaného defaultu/onupdate. |
| `received_at` | DATETIME (s pásmem); NULL ne | Čas přijetí hlášení na serveru. | SQL: now() |
| `sent_at` | DATETIME (s pásmem); NULL ano | Čas odeslání hlášený klientem, který může mít odlišně nastavené hodiny. | Bez deklarovaného defaultu/onupdate. |
| `app_version` | VARCHAR(32); NULL ano | Verze aplikace hlášená zapisujícím klientem či procesem. | Bez deklarovaného defaultu/onupdate. |
| `os_name` | VARCHAR(16); NULL ano | Hlášená platforma/operační systém klienta. | Bez deklarovaného defaultu/onupdate. |
| `os_sdk` | SMALLINT; NULL ano | Číselná úroveň SDK systému klienta. | Bez deklarovaného defaultu/onupdate. |
| `monitoring_enabled` | BOOLEAN; NULL ano | Hlášené povolení monitoringu uživatelem; samo nepotvrzuje jeho běh. | Bez deklarovaného defaultu/onupdate. |
| `fgs_running` | BOOLEAN; NULL ano | Hlášený stav foreground service telefonu. | Bez deklarovaného defaultu/onupdate. |
| `last_cycle_fgs_at` | DATETIME (s pásmem); NULL ano | Poslední cyklus hlášený foreground service, WorkManagerem nebo otevřenou aplikací podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `last_cycle_wm_at` | DATETIME (s pásmem); NULL ano | Poslední cyklus hlášený foreground service, WorkManagerem nebo otevřenou aplikací podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `last_cycle_fg_at` | DATETIME (s pásmem); NULL ano | Poslední cyklus hlášený foreground service, WorkManagerem nebo otevřenou aplikací podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `last_reading_measured_at` | DATETIME (s pásmem); NULL ano | Čas posledního měření známého monitoringu telefonu. | Bez deklarovaného defaultu/onupdate. |
| `last_reading_source` | VARCHAR(32); NULL ano | Zdroj posledního měření známého monitoringu. | Bez deklarovaného defaultu/onupdate. |
| `last_push_success_at` | DATETIME (s pásmem); NULL ano | Čas posledního hlášeného úspěšného odeslání dat. | Bez deklarovaného defaultu/onupdate. |
| `consecutive_failures` | SMALLINT; NULL ano | Počet po sobě jdoucích selhání hlášený monitoringem. | Bez deklarovaného defaultu/onupdate. |
| `last_error_code` | VARCHAR(48); NULL ano | Kód a čas poslední hlášené provozní chyby. | Bez deklarovaného defaultu/onupdate. |
| `last_error_at` | DATETIME (s pásmem); NULL ano | Kód a čas poslední hlášené provozní chyby. | Bez deklarovaného defaultu/onupdate. |
| `backend_token_fault_code` | VARCHAR(48); NULL ano | Kód problému přístupového tokenu hlášený telefonem. | Bez deklarovaného defaultu/onupdate. |
| `backend_token_unavailable_since` | DATETIME (s pásmem); NULL ano | Od kdy klient hlásí nedostupný použitelný backendový token. | Bez deklarovaného defaultu/onupdate. |
| `watchdog_armed_for` | DATETIME (s pásmem); NULL ano | Čas, na který je podle hlášení klienta připraven jeho hlídač. | Bez deklarovaného defaultu/onupdate. |
| `watchdog_last_fired_at` | DATETIME (s pásmem); NULL ano | Poslední spuštění a počet zásahů klientského hlídače. | Bez deklarovaného defaultu/onupdate. |
| `watchdog_fired_count` | SMALLINT; NULL ano | Poslední spuštění a počet zásahů klientského hlídače. | Bez deklarovaného defaultu/onupdate. |
| `perm_notifications` | BOOLEAN; NULL ano | Hlášené systémové oprávnění k notifikacím. | Bez deklarovaného defaultu/onupdate. |
| `perm_battery_unrestricted` | BOOLEAN; NULL ano | Hlášené odstranění systémového omezení baterie. | Bez deklarovaného defaultu/onupdate. |
| `perm_exact_alarms` | BOOLEAN; NULL ano | Hlášené oprávnění k přesným alarmům. | Bez deklarovaného defaultu/onupdate. |
| `perm_dnd_policy` | BOOLEAN; NULL ano | Hlášené oprávnění k politice režimu Nerušit. | Bez deklarovaného defaultu/onupdate. |
| `dnd_bypass_active` | BOOLEAN; NULL ano | Hlášená aktivita obcházení Nerušit pro příslušný alarmový kanál. | Bez deklarovaného defaultu/onupdate. |
| `hc_permissions_granted` | BOOLEAN; NULL ano | Hlášený souhrnný stav oprávnění Health Connectu; nevypovídá o každém jednotlivém typu dat. | Bez deklarovaného defaultu/onupdate. |
| `alarm_low_enabled` | BOOLEAN; NULL ano | Hlášené uživatelské zapnutí nízké/vysoké glykémie nebo ztráty signálu dle názvu. | Bez deklarovaného defaultu/onupdate. |
| `alarm_high_enabled` | BOOLEAN; NULL ano | Hlášené uživatelské zapnutí nízké/vysoké glykémie nebo ztráty signálu dle názvu. | Bez deklarovaného defaultu/onupdate. |
| `alarm_signal_loss_enabled` | BOOLEAN; NULL ano | Hlášené uživatelské zapnutí nízké/vysoké glykémie nebo ztráty signálu dle názvu. | Bez deklarovaného defaultu/onupdate. |
| `cgm_source` | VARCHAR(32); NULL ano | Označení vybraného zdroje CGM pro daný výsledek nebo monitoring. | Bez deklarovaného defaultu/onupdate. |
| `cgm_source_connected` | BOOLEAN; NULL ano | Hlášený stav připojení CGM zdroje; není důkazem čerstvosti každého měření. | Bez deklarovaného defaultu/onupdate. |

### Omezení a vazby

- `UniqueConstraint('user_id', 'device_id', name='uq_device_monitor_heartbeat_device')`.
- `Index('ix_device_monitor_heartbeats_user', 'user_id')`.
- `Index('ix_device_monitor_heartbeats_received', 'received_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

