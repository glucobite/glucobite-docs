# Měření, dávky a upozornění

[Datový model](README.md) · [Technická příručka](../README.md) · [API](../../api/README.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Role tabulek, význam polí a ORM deklarace byly přečteny; nebyla otevřena skutečná databáze. SQL schéma existující instalace závisí také na provedených migracích. Pole ve schématu samo nedokládá aktivní uživatelskou funkci; neaktivní, historické a výpočty nanečisto jsou označené v kontextu.

<a id="db-blood-pressure-readings"></a>
## Krevní tlak — `blood_pressure_readings`

Jedna událost měření systolického/diastolického tlaku v mmHg, volitelně pulsu v min⁻¹, paže a polohy. Vlastnictví, idempotence a change feed se řídí účtem. V ORM není samostatný CheckConstraint fyziologického rozsahu; nelze z toho odvozovat chybějící validaci API, která je jinou vrstvou. Mazání události používá is_deleted.

Zdroj: `backend/models/blood_pressure.py::BloodPressureReading`. ID: `DB-blood_pressure_readings`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `systolic` | INTEGER; NULL ne | Systolický tlak v mmHg. | Bez deklarovaného defaultu/onupdate. |
| `diastolic` | INTEGER; NULL ne | Diastolický tlak v mmHg. | Bez deklarovaného defaultu/onupdate. |
| `pulse` | INTEGER; NULL ano | Tepová frekvence v min⁻¹; průměr/minimum jen tam, kde jej uvádí název pole. | Bez deklarovaného defaultu/onupdate. |
| `arm` | VARCHAR(10); NULL ano | Paže zaznamenaná při měření. | Bez deklarovaného defaultu/onupdate. |
| `position` | VARCHAR(20); NULL ano | Poloha zaznamenaná při měření. | Bez deklarovaného defaultu/onupdate. |
| `note` | VARCHAR(500); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(36); NULL ne | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `is_deleted` | BOOLEAN; NULL ne | Logický tombstone. Řádek fyzicky existuje, čtecí a výpočtové cesty musí stav respektovat. | SQL: false |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |
| `change_txid` | BIGINT; NULL ne | 64bitové pořadí transakce zápisu pro change feed, plněné PostgreSQL triggerem. | PostgreSQL: pg_current_xact_id()::text::bigint; jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |
| `change_seq` | BIGINT; NULL ne | Pořadí zápisu z globální sekvence; společně s change_txid slouží kurzoru, ne času měření. | PostgreSQL: nextval('sync_change_seq'); jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |

### Omezení a vazby

- `UniqueConstraint('user_id', 'idempotency_key', name='uq_bp_user_ikey')`.
- `Index('ix_bp_readings_user_updated', 'user_id', 'updated_at', 'id')`.
- `Index('ix_blood_pressure_readings_user_change_seq', 'user_id', 'change_txid', 'change_seq')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-glucose-readings"></a>
## Glykémie — `glucose_readings`

Jedno měření v mmol/l s časem měření, zdrojem a případnou identitou senzoru. Kalibrace, quality_flag a tombstone se musí respektovat při výběru do statistik; řádek splňující DB rozsah není automaticky použitelný CGM bod. Idempotence je po uživateli a klíči, nikoli obecná unikátnost času a hodnoty. Dvojice změnových čísel slouží synchronizaci, nikoli fyziologickému pořadí měření.

Zdroj: `backend/models/glucose_reading.py::GlucoseReading`. ID: `DB-glucose_readings`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `value` | FLOAT; NULL ne | Glykémie v mmol/l; DB dovolí 0,5–40 včetně. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(50); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `sensor_serial` | VARCHAR(100); NULL ano | Sériové označení senzoru, pokud je známo. | Bez deklarovaného defaultu/onupdate. |
| `raw_value` | INTEGER; NULL ano | Volitelná surová celočíselná hodnota zdroje; nezaměňovat s normalizovanou value. | Bez deklarovaného defaultu/onupdate. |
| `is_calibration` | BOOLEAN; NULL ne | Označení kalibračního bodu, který se může vyloučit z CGM statistik. | SQL: false |
| `idempotency_key` | VARCHAR(36); NULL ne | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `quality_flag` | VARCHAR(32); NULL ano | Výsledek označení kvality; filtry výpočtu musí zvolit přijímané stavy. | Bez deklarovaného defaultu/onupdate. |
| `is_deleted` | BOOLEAN; NULL ne | Logický tombstone. Řádek fyzicky existuje, čtecí a výpočtové cesty musí stav respektovat. | SQL: false |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |
| `change_txid` | BIGINT; NULL ne | 64bitové pořadí transakce zápisu pro change feed, plněné PostgreSQL triggerem. | PostgreSQL: pg_current_xact_id()::text::bigint; jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |
| `change_seq` | BIGINT; NULL ne | Pořadí zápisu z globální sekvence; společně s change_txid slouží kurzoru, ne času měření. | PostgreSQL: nextval('sync_change_seq'); jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |

### Omezení a vazby

- `Index('ix_glucose_readings_user_id', 'user_id')`.
- `Index('ix_glucose_readings_timestamp', 'timestamp')`.
- `Index('ix_glucose_readings_user_timestamp', 'user_id', 'timestamp')`.
- `UniqueConstraint('user_id', 'idempotency_key', name='uq_glucose_readings_idempotency')`.
- `CheckConstraint('value >= 0.5 AND value <= 40.0', name='ck_glucose_value_range')`.
- `Index('ix_glucose_readings_user_change_seq', 'user_id', 'change_txid', 'change_seq')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-hba1c-readings"></a>
## Historie HbA1c — `hba1c_readings`

Samostatná časová řada hodnot HbA1c uložených v procentech; measured_at je čas měření, ne přijetí serverem. DB přijímá 3–20 včetně, ale jednotkové převody a význam výsledku patří do zdravotní příručky. Nejde o výpočet GMI ze senzoru ani o obecnou tabulku všech laboratorních vyšetření. Používá idempotenci a synchronizovaný tombstone.

Zdroj: `backend/models/health_readings.py::Hba1cReading`. ID: `DB-hba1c_readings`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `measured_at` | DATETIME (s pásmem); NULL ne | Čas měření zdravotní hodnoty. | Bez deklarovaného defaultu/onupdate. |
| `value` | FLOAT; NULL ne | HbA1c v %, DB rozsah 3–20 včetně. | Bez deklarovaného defaultu/onupdate. |
| `note` | VARCHAR(500); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(36); NULL ne | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `is_deleted` | BOOLEAN; NULL ne | Logický tombstone. Řádek fyzicky existuje, čtecí a výpočtové cesty musí stav respektovat. | SQL: false |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |
| `change_txid` | BIGINT; NULL ne | 64bitové pořadí transakce zápisu pro change feed, plněné PostgreSQL triggerem. | PostgreSQL: pg_current_xact_id()::text::bigint; jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |
| `change_seq` | BIGINT; NULL ne | Pořadí zápisu z globální sekvence; společně s change_txid slouží kurzoru, ne času měření. | PostgreSQL: nextval('sync_change_seq'); jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |

### Omezení a vazby

- `CheckConstraint('value >= 3.0 AND value <= 20.0', name='ck_hba1c_value_range')`.
- `UniqueConstraint('user_id', 'idempotency_key', name='uq_hba1c_user_ikey')`.
- `Index('ix_hba1c_user_measured', 'user_id', 'measured_at')`.
- `Index('ix_hba1c_user_updated', 'user_id', 'updated_at', 'id')`.
- `Index('ix_hba1c_readings_user_change_seq', 'user_id', 'change_txid', 'change_seq')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-insulin-doses"></a>
## Záznam inzulinu — `insulin_doses`

Zapsaná dávka v U má vlastní čas, typ, název, zdroj a případně pero. Vazby na jídlo a návrh jsou volitelné; jejich fyzické smazání nastaví FK na null a nesmaže dávku. is_prime označuje prostřik, který se vyřazuje z terapeutických výpočtů, ale může spotřebovat náplň. is_deleted je synchronizovaný tombstone. Podtyp uložený na dávce chrání její význam při změně náplně pera.

Zdroj: `backend/models/insulin_dose.py::InsulinDose`. ID: `DB-insulin_doses`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `amount` | FLOAT; NULL ne | Zaznamenané množství inzulinu v U; DB 0,1–300. | Bez deklarovaného defaultu/onupdate. |
| `insulin_type` | VARCHAR(50); NULL ne | Skupina inzulinu pro daný záznam; není totéž co přesnější podtyp křivky. | Bez deklarovaného defaultu/onupdate. |
| `insulin_name` | VARCHAR(100); NULL ne | Název inzulinu uváděný zdrojem nebo konfigurací. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(50); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `pen_serial` | VARCHAR(100); NULL ano | Sériová identita pera u dávky. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(36); NULL ne | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `note` | VARCHAR(1000); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `insulin_subtype` | VARCHAR(50); NULL ano | Přesnější podtyp inzulinu používaný při výběru parametrů účinku. | Bez deklarovaného defaultu/onupdate. |
| `meal_event_id` | INTEGER; NULL ano | Vazba na konkrétní událost jídla v deníku. Vazba: `meal_events.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `meal_carbs_snapshot` | FLOAT; NULL ano | Sacharidy v g zmrazené při navázání dávky z katalogu přepočteného na porci; není to současná hodnota katalogu ani nutrition snapshot události. | Bez deklarovaného defaultu/onupdate. |
| `meal_carbs_snapshot_at` | DATETIME (s pásmem); NULL ano | Okamžik pořízení sacharidového snímku při vazbě. | Bez deklarovaného defaultu/onupdate. |
| `bolus_suggestion_id` | INTEGER; NULL ano | Vazba záznamu dávky na konkrétní návrh; SET NULL při fyzickém výmazu návrhu. Vazba: `bolus_suggestions.id`; při DELETE `SET NULL`. | Bez deklarovaného defaultu/onupdate. |
| `is_prime` | BOOLEAN; NULL ne | Prostřik pera; vyřazuje z terapeutického IOB/TDD/párování, spotřeba náplně se řeší odděleně. | SQL: false |
| `is_deleted` | BOOLEAN; NULL ne | Logický tombstone. Řádek fyzicky existuje, čtecí a výpočtové cesty musí stav respektovat. | SQL: false |
| `pizza_label` | VARCHAR(4); NULL ano | Uživatelské označení druhé dávky ano/ne/null. Ne je výluka při výběru druhých pizza dávek, nikoli výluka z IOB/TDD. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |
| `change_txid` | BIGINT; NULL ne | 64bitové pořadí transakce zápisu pro change feed, plněné PostgreSQL triggerem. | PostgreSQL: pg_current_xact_id()::text::bigint; jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |
| `change_seq` | BIGINT; NULL ne | Pořadí zápisu z globální sekvence; společně s change_txid slouží kurzoru, ne času měření. | PostgreSQL: nextval('sync_change_seq'); jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |

### Omezení a vazby

- `Index('ix_insulin_doses_user_id', 'user_id')`.
- `Index('ix_insulin_doses_timestamp', 'timestamp')`.
- `Index('ix_insulin_doses_user_timestamp', 'user_id', 'timestamp')`.
- `Index('ix_insulin_doses_user_change_seq', 'user_id', 'change_txid', 'change_seq')`.
- `UniqueConstraint('user_id', 'idempotency_key', name='uq_insulin_doses_idempotency')`.
- `CheckConstraint('amount >= 0.1 AND amount <= 300', name='ck_insulin_amount_range')`.
- `CheckConstraint('char_length(note) <= 1000', name='ck_insulin_note_max')`.

Odkazy na jiné tabulky: [bolus_suggestions](jidlo.md#db-bolus-suggestions), [meal_events](jidlo.md#db-meal-events), [users](ucet.md#db-users).

Odkazují sem: [isf_korekce](parametry.md#db-isf-korekce).

<a id="db-notification-log"></a>
## Záznam upozornění — `notification_log`

Ukládá vyvolané upozornění, jeho čas, případné hodnoty rozhodnutí, text, kanál a následné vyhodnocení. Řádek nedokazuje, že uživatel zvuk slyšel nebo text přečetl. Volitelný idempotency_key má unikátnost jen pro nenulové klíče po účtu. Zdravotní hodnoty a text mohou být citlivé; pravidla redakce a souhlasu patří ke konkrétní ingest/export cestě.

Zdroj: `backend/models/notification_log.py::NotificationLog`. ID: `DB-notification_log`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `type` | VARCHAR(40); NULL ne | Typ notifikace podle klientské smlouvy. | Bez deklarovaného defaultu/onupdate. |
| `fired_at` | DATETIME (s pásmem); NULL ne | Klientem hlášený čas vyvolání notifikace, nikoli přečtení člověkem. | Bez deklarovaného defaultu/onupdate. |
| `cgm_value` | FLOAT; NULL ano | Glykémie v mmol/l v roli popsané názvem; odvození a časové okno určuje příslušný výpočet. | Bez deklarovaného defaultu/onupdate. |
| `trend` | FLOAT; NULL ano | Číselná rychlost trendu v mmol/l/min, pokud ji daný typ notifikace přikládá. | Bez deklarovaného defaultu/onupdate. |
| `predicted_value` | FLOAT; NULL ano | Predikovaná glykémie v mmol/l použitá danou notifikací. | Bez deklarovaného defaultu/onupdate. |
| `threshold` | FLOAT; NULL ano | Práh daného typu upozornění; interpretace a jednotka závisí na type. | Bez deklarovaného defaultu/onupdate. |
| `extra` | JSONB; NULL ano | Doplňkový JSONB kontext podle typu notifikace. | Bez deklarovaného defaultu/onupdate. |
| `title` | TEXT; NULL ano | Skutečný odeslaný titulek a text podle klientského záznamu; mohou obsahovat osobní údaje. | Bez deklarovaného defaultu/onupdate. |
| `body` | TEXT; NULL ano | Skutečný odeslaný titulek a text podle klientského záznamu; mohou obsahovat osobní údaje. | Bez deklarovaného defaultu/onupdate. |
| `channel_id` | VARCHAR(60); NULL ano | Klientský kanál a identifikátor notifikace pro dohledání na telefonu. | Bez deklarovaného defaultu/onupdate. |
| `client_notification_id` | VARCHAR(64); NULL ano | Klientský kanál a identifikátor notifikace pro dohledání na telefonu. | Bez deklarovaného defaultu/onupdate. |
| `is_actionable` | BOOLEAN; NULL ano | Zda klient označil notifikaci jako obsahující akci; není potvrzením jejího vykonání. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(64); NULL ano | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `outcome` | VARCHAR(20); NULL ano | Výsledek následného vyhodnocení notifikace a jeho čas. | Bez deklarovaného defaultu/onupdate. |
| `evaluated_at` | DATETIME (s pásmem); NULL ano | Výsledek následného vyhodnocení notifikace a jeho čas. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ix_notification_log_user_fired', 'user_id', 'fired_at')`.
- `Index('ux_notification_log_user_idem', 'user_id', 'idempotency_key', unique=True, postgresql_where=text('idempotency_key IS NOT NULL'))`.
- `Index('ix_notification_log_created_at', 'created_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-rescue-events"></a>
## Skutečný příjem při rescue — `rescue_events`

Událost má čas, volitelné množství v jednotkách i sacharidy v g a jejich původ. Není to doporučené množství z kalkulačky. rescue_item_key je textový odkaz na katalog, hypo_event_id je celé číslo bez FK; model nedokládá existenci samostatné tabulky hypo epizod. Idempotency_key je zde nullable a má jinou délku než u běžných měření. Rozlišujte neznámé gramy a skutečnou nulu.

Zdroj: `backend/models/rescue_event.py::RescueEvent`. ID: `DB-rescue_events`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `unit_type` | VARCHAR(20); NULL ano | Jednotka počtu rescue příjmu, odlišná od samostatné hodnoty carbs_grams. | Bez deklarovaného defaultu/onupdate. |
| `amount` | NUMERIC(4, 1); NULL ano | Počet rescue jednotek, Numeric(4,1); jednotku určuje unit_type. | Bez deklarovaného defaultu/onupdate. |
| `carbs_grams` | NUMERIC(5, 1); NULL ano | Sacharidy skutečně zaznamenané události v g, Numeric(5,1), může být neznámé. | Bez deklarovaného defaultu/onupdate. |
| `carbs_source` | VARCHAR(12); NULL ano | Původ známé gramáže rescue události podle její zapisující cesty. | Bez deklarovaného defaultu/onupdate. |
| `carb_type` | VARCHAR(12); NULL ano | Typ sacharidu rescue položky/události, nikoli automatická rychlost účinku u konkrétního člověka. | Bez deklarovaného defaultu/onupdate. |
| `rescue_item_key` | VARCHAR(64); NULL ano | Klíč osobního katalogu rescue, bez databázového FK. | Bez deklarovaného defaultu/onupdate. |
| `note` | VARCHAR(200); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(100); NULL ano | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `hypo_event_id` | INTEGER; NULL ano | Volitelný číselný odkaz bez FK; není dokladem vazby na existující DB tabulku. | Bez deklarovaného defaultu/onupdate. |
| `is_deleted` | BOOLEAN; NULL ne | Logický tombstone. Řádek fyzicky existuje, čtecí a výpočtové cesty musí stav respektovat. | SQL: false; Python: False |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |
| `change_txid` | BIGINT; NULL ne | 64bitové pořadí transakce zápisu pro change feed, plněné PostgreSQL triggerem. | PostgreSQL: pg_current_xact_id()::text::bigint; jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |
| `change_seq` | BIGINT; NULL ne | Pořadí zápisu z globální sekvence; společně s change_txid slouží kurzoru, ne času měření. | PostgreSQL: nextval('sync_change_seq'); jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |

### Omezení a vazby

- `Index('ix_rescue_events_user_updated', 'user_id', 'updated_at', 'id')`.
- `Index(change_seq_index_name('rescue_events'), 'user_id', 'change_txid', 'change_seq')`.
- `Index('uq_rescue_events_user_idempotency_key', 'user_id', 'idempotency_key', unique=True)`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-weight-readings"></a>
## Historie hmotnosti — `weight_readings`

Časová řada hmotnosti v kg s rozsahem DB 20–300 včetně, poznámkou a idempotencí. Je oddělena od aktuálního weight_kg v profilu. Z časového bodu se odvozují zobrazení a případné souvislosti; uložená hmotnost sama není BMI bez výšky. Mazání je označené a přenášené change feedem.

Zdroj: `backend/models/health_readings.py::WeightReading`. ID: `DB-weight_readings`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `measured_at` | DATETIME (s pásmem); NULL ne | Čas měření zdravotní hodnoty. | Bez deklarovaného defaultu/onupdate. |
| `value` | FLOAT; NULL ne | Hmotnost v kg, DB rozsah 20–300 včetně. | Bez deklarovaného defaultu/onupdate. |
| `note` | VARCHAR(500); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `idempotency_key` | VARCHAR(36); NULL ne | Klientský identifikátor opakované operace. Rozsah unikátnosti určuje konkrétní index/omezení. | Bez deklarovaného defaultu/onupdate. |
| `is_deleted` | BOOLEAN; NULL ne | Logický tombstone. Řádek fyzicky existuje, čtecí a výpočtové cesty musí stav respektovat. | SQL: false |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |
| `change_txid` | BIGINT; NULL ne | 64bitové pořadí transakce zápisu pro change feed, plněné PostgreSQL triggerem. | PostgreSQL: pg_current_xact_id()::text::bigint; jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |
| `change_seq` | BIGINT; NULL ne | Pořadí zápisu z globální sekvence; společně s change_txid slouží kurzoru, ne času měření. | PostgreSQL: nextval('sync_change_seq'); jiný dialekt: 0; při změně: PostgreSQL BEFORE INSERT/UPDATE trigger |

### Omezení a vazby

- `CheckConstraint('value >= 20 AND value <= 300', name='ck_weight_value_range')`.
- `UniqueConstraint('user_id', 'idempotency_key', name='uq_weight_user_ikey')`.
- `Index('ix_weight_user_measured', 'user_id', 'measured_at')`.
- `Index('ix_weight_user_updated', 'user_id', 'updated_at', 'id')`.
- `Index('ix_weight_readings_user_change_seq', 'user_id', 'change_txid', 'change_seq')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

