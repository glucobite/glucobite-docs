# Zdrojová data a integrace

[Datový model](README.md) · [Technická příručka](../README.md) · [API](../../api/README.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Role tabulek, význam polí a ORM deklarace byly přečteny; nebyla otevřena skutečná databáze. SQL schéma existující instalace závisí také na provedených migracích. Pole ve schématu samo nedokládá aktivní uživatelskou funkci; neaktivní, historické a výpočty nanečisto jsou označené v kontextu.

<a id="db-dexcom-connections"></a>
## Serverové připojení Dexcom — `dexcom_connections`

Nejvýše jeden účet připojení na uživatele; šifrované přihlašovací údaje, region, aktivita a poslední synchronizace. Aktivní příznak není potvrzením úspěšného posledního přihlášení. Samotná CGM měření jsou v glucose_readings. Přenos vyžaduje dostupnost poskytovatele a příslušné brány souhlasu; export citlivé přístupy rediguje.

Zdroj: `backend/models/dexcom_connection.py::DexcomConnection`. ID: `DB-dexcom_connections`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `enc_username` | TEXT; NULL ne | Zašifrovaný přihlašovací údaj poskytovatele; šifrování zajišťuje zapisující služba. | Bez deklarovaného defaultu/onupdate. |
| `enc_password` | TEXT; NULL ne | Zašifrovaný přihlašovací údaj poskytovatele; šifrování zajišťuje zapisující služba. | Bez deklarovaného defaultu/onupdate. |
| `region` | VARCHAR(10); NULL ne | Region/cílový host podle kontraktu konkrétní integrace, ne libovolná společná jednotka. | SQL: ous |
| `is_active` | BOOLEAN; NULL ne | Příznak aktivního záznamu; není potvrzením posledního úspěšného spojení či odborné platnosti. | Python: True |
| `last_sync_at` | DATETIME (s pásmem); NULL ano | Poslední zaznamenaný okamžik synchronizace; není zárukou úplnosti všech dat. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_dexcom_connections_user_id', 'user_id', unique=True)`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-garmin-activities"></a>
## Dokončené sportovní aktivity — `garmin_activities`

Interval aktivity z konkrétního zařízení, číselný sport/sub_sport, trvání v sekundách a volitelná vzdálenost v metrech. Unikátní je uživatel, zařízení a začátek. Časový interval je vstup pro souvislosti s glykémií, ne automatický pokyn ke změně dávky. Model sám nemá CheckConstraint pořadí začátku a konce.

Zdroj: `backend/models/garmin_activity.py::GarminActivity`. ID: `DB-garmin_activities`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `device_id` | VARCHAR(64); NULL ne | Identita zařízení v dané integrační cestě; její kombinaci s účtem určuje unikátní klíč. | Bez deklarovaného defaultu/onupdate. |
| `started_at` | DATETIME (s pásmem); NULL ne | Začátek/konec relace či aktivity. Null konec znamená chybějící zaznamenané ukončení tam, kde jej model dovoluje. | Bez deklarovaného defaultu/onupdate. |
| `ended_at` | DATETIME (s pásmem); NULL ne | Začátek/konec relace či aktivity. Null konec znamená chybějící zaznamenané ukončení tam, kde jej model dovoluje. | Bez deklarovaného defaultu/onupdate. |
| `duration_s` | INTEGER; NULL ne | Délka aktivity v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `sport` | SMALLINT; NULL ne | Číselné označení sportu a jeho poddruhu podle Garmin kontraktu. | Bez deklarovaného defaultu/onupdate. |
| `sub_sport` | SMALLINT; NULL ano | Číselné označení sportu a jeho poddruhu podle Garmin kontraktu. | Bez deklarovaného defaultu/onupdate. |
| `distance_m` | INTEGER; NULL ano | Vzdálenost v metrech. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(24); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | SQL: ciq_widget |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now() |

### Omezení a vazby

- `Index('ux_garmin_activities_key', 'user_id', 'device_id', 'started_at', unique=True)`.
- `Index('ix_garmin_activities_user_started', 'user_id', 'started_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-garmin-ciq-agg-state"></a>
## Postup agregace CIQ — `garmin_ciq_agg_state`

Jeden řádek na účet, user_id je zároveň PK. aggregated_through označuje čas, po který prošla agregace; null znamená, že mez není doložena. Nejde o čas posledního připojení widgetu nebo důkaz úplnosti každé metriky. updated_at nemá ORM onupdate a aktualizuje jej příslušná cesta.

Zdroj: `backend/models/garmin_ciq_agg_state.py::GarminCiqAggState`. ID: `DB-garmin_ciq_agg_state`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `user_id` | INTEGER; NULL ne; PK | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `aggregated_through` | DATETIME (s pásmem); NULL ano | Watermark poslední zpracované části časové řady při agregaci. | Bez deklarovaného defaultu/onupdate. |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now() |

### Omezení a vazby

Model nemá samostatný blok `__table_args__`. PK, FK a omezení deklarovaná přímo na sloupcích nadále platí.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-garmin-ciq-samples"></a>
## Vzorky konkrétních metrik z hodinek — `garmin_ciq_samples`

Unikátní kombinace účtu, zařízení, metriky a času poskytuje deduplikaci dávkového ingestu. Jednotku value určuje metric; Float neznamená univerzální jednotku. Přijímač musí kontrolovat podporované metriky a hodnoty. Tabulka obsahuje vzorky, zatímco denní agregace a její watermark jsou oddělené.

Zdroj: `backend/models/garmin_ciq_sample.py::GarminCiqSample`. ID: `DB-garmin_ciq_samples`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `device_id` | VARCHAR(64); NULL ne | Identita zařízení v dané integrační cestě; její kombinaci s účtem určuje unikátní klíč. | Bez deklarovaného defaultu/onupdate. |
| `metric` | VARCHAR(24); NULL ne | Název metriky podle kontraktu ingestu. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `value` | FLOAT; NULL ne | Hodnota v jednotce metriky; nelze ji vyložit bez metric. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ux_garmin_ciq_samples_key', 'user_id', 'device_id', 'metric', 'timestamp', unique=True)`.
- `Index('ix_garmin_ciq_samples_timestamp', 'timestamp')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-garmin-connections"></a>
## Připojení Garmin a poslední souhrn — `garmin_connections`

Nejvýše jeden účet Garminu na uživatele s přihlašovacím e-mailem, uloženým tokenovým JSON a stavem synchronizace/rate limitu. Obsahuje i poslední souhrn aktivit a spánku; pro denní historii existuje jiná tabulka. Šifrování tokenu provádí služba, textový typ sloupce jej sám nezajistí. Nejde o autorizaci CIQ zařízení JWT.

Zdroj: `backend/models/garmin_connection.py::GarminConnection`. ID: `DB-garmin_connections`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `garmin_email` | VARCHAR(255); NULL ne | Přihlašovací e-mail Garmin účtu; citlivý identifikátor. | Bez deklarovaného defaultu/onupdate. |
| `garmin_token_json` | TEXT; NULL ne | Serializovaný tokenový stav, který současná služba šifruje. | Bez deklarovaného defaultu/onupdate. |
| `is_active` | BOOLEAN; NULL ne | Příznak aktivního záznamu; není potvrzením posledního úspěšného spojení či odborné platnosti. | Python: True |
| `last_sync_at` | DATETIME (s pásmem); NULL ano | Poslední zaznamenaný okamžik synchronizace; není zárukou úplnosti všech dat. | Bez deklarovaného defaultu/onupdate. |
| `rate_limited_until` | DATETIME (s pásmem); NULL ano | Do kdy je z důvodu rate limitu poskytovatele odloženo další připojení. | Bez deklarovaného defaultu/onupdate. |
| `steps` | INTEGER; NULL ano | Počet kroků. Zda je hodnota kumulativní nebo denní, určuje tabulka a její zdroj. | Bez deklarovaného defaultu/onupdate. |
| `step_goal` | INTEGER; NULL ano | Cíl denního počtu kroků převzatý od zdroje. | Bez deklarovaného defaultu/onupdate. |
| `body_battery_charged` | INTEGER; NULL ano | Přírůstek/úbytek Body Battery vykázaný poskytovatelem za období. | Bez deklarovaného defaultu/onupdate. |
| `body_battery_drained` | INTEGER; NULL ano | Přírůstek/úbytek Body Battery vykázaný poskytovatelem za období. | Bez deklarovaného defaultu/onupdate. |
| `avg_stress` | INTEGER; NULL ano | Průměr, maximum či bodové skóre stresu podle názvu a zdroje; není laboratorní měření nebo klinická diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `max_stress` | INTEGER; NULL ano | Průměr, maximum či bodové skóre stresu podle názvu a zdroje; není laboratorní měření nebo klinická diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `sleep_duration_seconds` | INTEGER; NULL ano | Délka spánku v sekundách podle dané integrační cesty. | Bez deklarovaného defaultu/onupdate. |
| `sleep_score` | INTEGER; NULL ano | Skóre spánku převzaté od poskytovatele. | Bez deklarovaného defaultu/onupdate. |
| `avg_spo2` | FLOAT; NULL ano | Saturace v procentech; průměr/minimum dle názvu, ne diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `avg_heart_rate` | INTEGER; NULL ano | Tepová frekvence v min⁻¹; průměr/minimum jen tam, kde jej uvádí název pole. | Bez deklarovaného defaultu/onupdate. |
| `resting_heart_rate` | INTEGER; NULL ano | Klidová tepová frekvence v min⁻¹; u Oura readiness je význam přepsán na contributor skóre. | Bez deklarovaného defaultu/onupdate. |
| `sleep_deep_seconds` | INTEGER; NULL ano | Délka hluboké fáze spánku v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `sleep_light_seconds` | INTEGER; NULL ano | Délka lehké fáze spánku v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `sleep_rem_seconds` | INTEGER; NULL ano | Délka REM fáze v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `sleep_awake_seconds` | INTEGER; NULL ano | Doba bdění ve spánkovém intervalu v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `body_battery_highest` | INTEGER; NULL ano | Hodnota nebo denní maximum/minimum Body Battery na škále poskytovatele; nejde o procento nabití baterie hodinek. | Bez deklarovaného defaultu/onupdate. |
| `body_battery_lowest` | INTEGER; NULL ano | Hodnota nebo denní maximum/minimum Body Battery na škále poskytovatele; nejde o procento nabití baterie hodinek. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_garmin_connections_user_id', 'user_id', unique=True)`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-garmin-daily-data"></a>
## Denní souhrn Garmin — `garmin_daily_data`

Jeden řádek po uživateli a dni s volitelnými kroky, stresem, Body Battery, spánkem, tepem, SpO2 a aktivitou. Zdroj určuje původ souhrnu. Null a nula jsou odlišné; celodenní hodnoty se nesmějí bez pravidel sečíst s jiným poskytovatelem. Délky spánku jsou v sekundách, vzdálenost v metrech a dechová frekvence má vlastní jednotku min⁻¹.

Zdroj: `backend/models/garmin_daily_data.py::GarminDailyData`. ID: `DB-garmin_daily_data`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `date` | DATE; NULL ne | Kalendářní den souhrnu. Časové pásmo a přiřazení dne určuje zdroj/zapisující cesta. | Bez deklarovaného defaultu/onupdate. |
| `steps` | INTEGER; NULL ano | Počet kroků. Zda je hodnota kumulativní nebo denní, určuje tabulka a její zdroj. | Bez deklarovaného defaultu/onupdate. |
| `step_goal` | INTEGER; NULL ano | Cíl denního počtu kroků převzatý od zdroje. | Bez deklarovaného defaultu/onupdate. |
| `body_battery_high` | INTEGER; NULL ano | Hodnota nebo denní maximum/minimum Body Battery na škále poskytovatele; nejde o procento nabití baterie hodinek. | Bez deklarovaného defaultu/onupdate. |
| `body_battery_low` | INTEGER; NULL ano | Hodnota nebo denní maximum/minimum Body Battery na škále poskytovatele; nejde o procento nabití baterie hodinek. | Bez deklarovaného defaultu/onupdate. |
| `avg_stress` | INTEGER; NULL ano | Průměr, maximum či bodové skóre stresu podle názvu a zdroje; není laboratorní měření nebo klinická diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `max_stress` | INTEGER; NULL ano | Průměr, maximum či bodové skóre stresu podle názvu a zdroje; není laboratorní měření nebo klinická diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `sleep_duration_seconds` | INTEGER; NULL ano | Délka spánku v sekundách podle dané integrační cesty. | Bez deklarovaného defaultu/onupdate. |
| `sleep_score` | INTEGER; NULL ano | Skóre spánku převzaté od poskytovatele. | Bez deklarovaného defaultu/onupdate. |
| `deep_sleep_seconds` | INTEGER; NULL ano | Délka hluboké fáze spánku v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `light_sleep_seconds` | INTEGER; NULL ano | Délka lehké fáze spánku v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `rem_sleep_seconds` | INTEGER; NULL ano | Délka REM fáze v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `resting_heart_rate` | INTEGER; NULL ano | Klidová tepová frekvence v min⁻¹; u Oura readiness je význam přepsán na contributor skóre. | Bez deklarovaného defaultu/onupdate. |
| `avg_spo2` | FLOAT; NULL ano | Saturace v procentech; průměr/minimum dle názvu, ne diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `calories` | INTEGER; NULL ano | Energie vykázaná zdrojem v kcal; zda jde o aktivní či celkovou energii určuje integrační smlouva. | Bez deklarovaného defaultu/onupdate. |
| `avg_respiration_rate` | FLOAT; NULL ano | Průměrná/minimální dechová frekvence v min⁻¹ podle zdroje. | Bez deklarovaného defaultu/onupdate. |
| `min_respiration_rate` | FLOAT; NULL ano | Průměrná/minimální dechová frekvence v min⁻¹ podle zdroje. | Bez deklarovaného defaultu/onupdate. |
| `min_spo2` | FLOAT; NULL ano | Saturace v procentech; průměr/minimum dle názvu, ne diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `spo2_measurements` | INTEGER; NULL ano | Počet měření použitý zdrojem pro souhrn saturace. | Bez deklarovaného defaultu/onupdate. |
| `floors_climbed` | INTEGER; NULL ano | Počet vystoupaných podlaží podle zdroje. | Bez deklarovaného defaultu/onupdate. |
| `active_minutes` | INTEGER; NULL ano | Počet minut aktivity v denním souhrnu. | Bez deklarovaného defaultu/onupdate. |
| `distance_meters` | INTEGER; NULL ano | Vzdálenost v metrech. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(50); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | SQL: flutter_direct |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'date', name='uq_garmin_daily_user_date')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-garmin-realtime-readings"></a>
## Časové body Garmin — `garmin_realtime_readings`

Bod v čase s volitelným tepem, Body Battery, stresem a kumulativními kroky. Unikátní je uživatel a timestamp, nikoli zařízení. source určuje ingest cestu. Kumulativní kroky nelze přímo sčítat jako nezávislé přírůstky. Přijetí řádku a čas měření jsou dva různé sloupce.

Zdroj: `backend/models/garmin_realtime_reading.py::GarminRealtimeReading`. ID: `DB-garmin_realtime_readings`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `heart_rate` | INTEGER; NULL ano | Tepová frekvence v min⁻¹; průměr/minimum jen tam, kde jej uvádí název pole. | Bez deklarovaného defaultu/onupdate. |
| `body_battery` | INTEGER; NULL ano | Hodnota nebo denní maximum/minimum Body Battery na škále poskytovatele; nejde o procento nabití baterie hodinek. | Bez deklarovaného defaultu/onupdate. |
| `stress` | INTEGER; NULL ano | Průměr, maximum či bodové skóre stresu podle názvu a zdroje; není laboratorní měření nebo klinická diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `steps` | INTEGER; NULL ano | Počet kroků. Zda je hodnota kumulativní nebo denní, určuje tabulka a její zdroj. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(50); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | SQL: garmin_ciq |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ux_garmin_rt_user_timestamp', 'user_id', 'timestamp', unique=True)`.
- `Index('ix_garmin_rt_user_created', 'user_id', 'created_at')`.
- `Index('ix_garmin_rt_timestamp', 'timestamp')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-health-connect-daily"></a>
## Denní souhrn Health Connect — `health_connect_daily`

Jeden řádek po účtu a dni z mobilního čtení Health Connectu. Obsahuje známé kroky, spánek, tep, saturaci a kalorie a textový soupis zdrojů. Je nutné respektovat oprávnění a selhání jednotlivých skupin ještě před uložením: prázdné čtení nesmí samo vytvořit naměřenou nulu. Source řádku a data_sources mají odlišnou granularitu. V současném kódu repozitáře (N19, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) API řádek bez jediné měřené hodnoty nezaloží; starší takové řádky zůstávají a počty dní s daty je přeskakují ([výklad](../health-connect-ingest-cas.md#prazdny-den)).

Zdroj: `backend/models/health_connect_daily.py::HealthConnectDaily`. ID: `DB-health_connect_daily`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `date` | DATE; NULL ne | Kalendářní den souhrnu. Časové pásmo a přiřazení dne určuje zdroj/zapisující cesta. | Bez deklarovaného defaultu/onupdate. |
| `steps` | INTEGER; NULL ano | Počet kroků. Zda je hodnota kumulativní nebo denní, určuje tabulka a její zdroj. | Bez deklarovaného defaultu/onupdate. |
| `sleep_duration_seconds` | INTEGER; NULL ano | Délka spánku v sekundách podle dané integrační cesty. | Bez deklarovaného defaultu/onupdate. |
| `sleep_deep_seconds` | INTEGER; NULL ano | Délka hluboké fáze spánku v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `sleep_rem_seconds` | INTEGER; NULL ano | Délka REM fáze v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `sleep_light_seconds` | INTEGER; NULL ano | Délka lehké fáze spánku v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `resting_heart_rate` | INTEGER; NULL ano | Klidová tepová frekvence v min⁻¹; u Oura readiness je význam přepsán na contributor skóre. | Bez deklarovaného defaultu/onupdate. |
| `avg_heart_rate` | INTEGER; NULL ano | Tepová frekvence v min⁻¹; průměr/minimum jen tam, kde jej uvádí název pole. | Bez deklarovaného defaultu/onupdate. |
| `avg_spo2` | FLOAT; NULL ano | Saturace v procentech; průměr/minimum dle názvu, ne diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `calories` | INTEGER; NULL ano | Energie vykázaná zdrojem v kcal; zda jde o aktivní či celkovou energii určuje integrační smlouva. | Bez deklarovaného defaultu/onupdate. |
| `data_sources` | VARCHAR(500); NULL ano | Textový soupis původních zdrojů Health Connectu, nikoli token nebo časová řada. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(50); NULL ne | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | SQL: health_connect |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_health_connect_daily_user_date', 'user_id', 'date')`.
- `UniqueConstraint('user_id', 'date', name='uq_health_connect_daily_user_date')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-health-connect-hr-readings"></a>
## Tepová řada Health Connect — `health_connect_hr_readings`

Jeden kladný či jinak API validovaný tepový bod v čase; DB typ samotný neobsahuje kontrolu rozsahu. Unikátní je uživatel a timestamp, zdroj není část klíče. Slouží časovým souvislostem, nikoli jen dennímu průměru. Přijetí více zdrojů stejného času proto řídí zapisující služba.

Zdroj: `backend/models/health_connect_hr_reading.py::HealthConnectHRReading`. ID: `DB-health_connect_hr_readings`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `heart_rate` | INTEGER; NULL ne | Tepová frekvence v min⁻¹; průměr/minimum jen tam, kde jej uvádí název pole. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(100); NULL ano | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ix_hc_hr_user_timestamp', 'user_id', 'timestamp')`.
- `UniqueConstraint('user_id', 'timestamp', name='uq_hc_hr_user_timestamp')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-libre-connections"></a>
## Serverové připojení Libre — `libre_connections`

Nejvýše jedno připojení na účet, šifrovaný e-mail/heslo, region a identifikátor pacienta poskytovatele. Doplňková metadata senzoru určují hlášenou aktivaci, expiraci a nepřítomnost, ale nenahrazují časovou řadu CGM. is_active a last_sync_at mají odlišný význam. Region je řetězec cíle, ne omezený DB enum.

Zdroj: `backend/models/libre_connection.py::LibreConnection`. ID: `DB-libre_connections`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `enc_email` | TEXT; NULL ne | Zašifrovaný přihlašovací údaj poskytovatele; šifrování zajišťuje zapisující služba. | Bez deklarovaného defaultu/onupdate. |
| `enc_password` | TEXT; NULL ne | Zašifrovaný přihlašovací údaj poskytovatele; šifrování zajišťuje zapisující služba. | Bez deklarovaného defaultu/onupdate. |
| `region` | VARCHAR(255); NULL ne | Region/cílový host podle kontraktu konkrétní integrace, ne libovolná společná jednotka. | SQL: api-eu.libreview.io |
| `patient_id` | VARCHAR(100); NULL ano | Identifikátor pacienta v účtu poskytovatele, ne users.id. | Bez deklarovaného defaultu/onupdate. |
| `is_active` | BOOLEAN; NULL ne | Příznak aktivního záznamu; není potvrzením posledního úspěšného spojení či odborné platnosti. | Python: True |
| `last_sync_at` | DATETIME (s pásmem); NULL ano | Poslední zaznamenaný okamžik synchronizace; není zárukou úplnosti všech dat. | Bez deklarovaného defaultu/onupdate. |
| `sensor_serial` | VARCHAR(100); NULL ano | Sériové označení senzoru, pokud je známo. | Bez deklarovaného defaultu/onupdate. |
| `sensor_activated_at` | DATETIME (s pásmem); NULL ano | Čas aktivace a deklarované expirace senzoru získaný od poskytovatele. | Bez deklarovaného defaultu/onupdate. |
| `sensor_expires_at` | DATETIME (s pásmem); NULL ano | Čas aktivace a deklarované expirace senzoru získaný od poskytovatele. | Bez deklarovaného defaultu/onupdate. |
| `sensor_absent_since` | DATETIME (s pásmem); NULL ano | Od kdy je evidována nepřítomnost senzoru podle integrační logiky. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_libre_connections_user_id', 'user_id', unique=True)`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-oura-daily-readiness"></a>
## Denní připravenost Oura — `oura_daily_readiness`

Jeden denní záznam s readiness score a přispívajícími skóre poskytovatele. body_temperature, resting_heart_rate a další contributors zde nejsou automaticky teplota ve °C či tep v min⁻¹; pocházejí z položek contributors. Teplotní odchylky mají samostatné sloupce. raw_json uchovává původní strukturu, takže zaslouží stejné zacházení jako ostatní osobní údaje.

Zdroj: `backend/models/oura_daily_readiness.py::OuraDailyReadiness`. ID: `DB-oura_daily_readiness`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `date` | DATE; NULL ne | Kalendářní den souhrnu. Časové pásmo a přiřazení dne určuje zdroj/zapisující cesta. | Bez deklarovaného defaultu/onupdate. |
| `oura_id` | VARCHAR(100); NULL ano | Identifikátor záznamu poskytovatele Oura. | Bez deklarovaného defaultu/onupdate. |
| `score` | INTEGER; NULL ano | Celkové readiness score poskytovatele. | Bez deklarovaného defaultu/onupdate. |
| `temperature_deviation` | FLOAT; NULL ano | Teplotní odchylka a její trend vůči osobnímu základu podle Oura; nejsou absolutní tělesnou teplotou. | Bez deklarovaného defaultu/onupdate. |
| `temperature_trend_deviation` | FLOAT; NULL ano | Teplotní odchylka a její trend vůči osobnímu základu podle Oura; nejsou absolutní tělesnou teplotou. | Bez deklarovaného defaultu/onupdate. |
| `activity_balance` | FLOAT; NULL ano | Číselný contributor skóre readiness převzatý z contributors; není automaticky fyzikální měření podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `body_temperature` | FLOAT; NULL ano | Číselný contributor skóre readiness převzatý z contributors; není automaticky fyzikální měření podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `hrv_balance` | FLOAT; NULL ano | Číselný contributor skóre readiness převzatý z contributors; není automaticky fyzikální měření podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `previous_day_activity` | FLOAT; NULL ano | Číselný contributor skóre readiness převzatý z contributors; není automaticky fyzikální měření podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `previous_night` | FLOAT; NULL ano | Číselný contributor skóre readiness převzatý z contributors; není automaticky fyzikální měření podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `recovery_index` | FLOAT; NULL ano | Číselný contributor skóre readiness převzatý z contributors; není automaticky fyzikální měření podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `resting_heart_rate` | FLOAT; NULL ano | Číselný contributor skóre readiness převzatý z contributors; není automaticky fyzikální měření podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `sleep_balance` | FLOAT; NULL ano | Číselný contributor skóre readiness převzatý z contributors; není automaticky fyzikální měření podle názvu. | Bez deklarovaného defaultu/onupdate. |
| `raw_json` | JSONB; NULL ano | Původní JSON poskytovatele. Není automaticky anonymní ani zbavený citlivých údajů. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'date', name='uq_oura_readiness_user_date')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-oura-daily-sleep"></a>
## Denní spánek Oura — `oura_daily_sleep`

Jeden záznam po účtu a dni se sleep score, fázemi v sekundách, intervalem spánku, skutečným tepem, HRV a dalšími hodnotami. score_legacy_readiness je vyhrazené historické pole, nepoužívá se jako současné skóre spánku. Odlišujte raw_json, hodnoty měření a skóre přispěvatelů v tabulce readiness. Není zde obecný updated_at sloupec.

Zdroj: `backend/models/oura_daily_sleep.py::OuraDailySleep`. ID: `DB-oura_daily_sleep`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `date` | DATE; NULL ne | Kalendářní den souhrnu. Časové pásmo a přiřazení dne určuje zdroj/zapisující cesta. | Bez deklarovaného defaultu/onupdate. |
| `oura_id` | VARCHAR(100); NULL ano | Identifikátor záznamu poskytovatele Oura. | Bez deklarovaného defaultu/onupdate. |
| `score` | INTEGER; NULL ano | Skóre spánku z denního spánkového zdroje. | Bez deklarovaného defaultu/onupdate. |
| `score_legacy_readiness` | INTEGER; NULL ano | Historicky oddělená hodnota, není současné sleep score. | Bez deklarovaného defaultu/onupdate. |
| `total_sleep_seconds` | INTEGER; NULL ano | Délka spánku v sekundách podle dané integrační cesty. | Bez deklarovaného defaultu/onupdate. |
| `deep_sleep_seconds` | INTEGER; NULL ano | Délka hluboké fáze spánku v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `rem_sleep_seconds` | INTEGER; NULL ano | Délka REM fáze v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `light_sleep_seconds` | INTEGER; NULL ano | Délka lehké fáze spánku v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `awake_seconds` | INTEGER; NULL ano | Doba bdění ve spánkovém intervalu v sekundách. | Bez deklarovaného defaultu/onupdate. |
| `bedtime_start` | DATETIME (s pásmem); NULL ano | Začátek a konec spánkového intervalu s časovým pásmem. | Bez deklarovaného defaultu/onupdate. |
| `bedtime_end` | DATETIME (s pásmem); NULL ano | Začátek a konec spánkového intervalu s časovým pásmem. | Bez deklarovaného defaultu/onupdate. |
| `average_heart_rate` | FLOAT; NULL ano | Tepová frekvence v min⁻¹; průměr/minimum jen tam, kde jej uvádí název pole. | Bez deklarovaného defaultu/onupdate. |
| `lowest_heart_rate` | INTEGER; NULL ano | Tepová frekvence v min⁻¹; průměr/minimum jen tam, kde jej uvádí název pole. | Bez deklarovaného defaultu/onupdate. |
| `average_hrv` | FLOAT; NULL ano | Průměrná HRV převzatá z Oura, v ms podle smlouvy zdroje. | Bez deklarovaného defaultu/onupdate. |
| `temperature_deviation` | FLOAT; NULL ano | Teplotní odchylka a její trend vůči osobnímu základu podle Oura; nejsou absolutní tělesnou teplotou. | Bez deklarovaného defaultu/onupdate. |
| `temperature_trend_deviation` | FLOAT; NULL ano | Teplotní odchylka a její trend vůči osobnímu základu podle Oura; nejsou absolutní tělesnou teplotou. | Bez deklarovaného defaultu/onupdate. |
| `spo2_average` | FLOAT; NULL ano | Saturace v procentech; průměr/minimum dle názvu, ne diagnóza. | Bez deklarovaného defaultu/onupdate. |
| `raw_json` | JSONB; NULL ano | Původní JSON poskytovatele. Není automaticky anonymní ani zbavený citlivých údajů. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'date', name='uq_oura_sleep_user_date')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-oura-heartrate"></a>
## Tepové body Oura — `oura_heartrate`

Unikátní po uživateli a timestamp. bpm je tep v min⁻¹, source jeho označení od poskytovatele. Tabulka nemá created_at, proto nelze z tohoto schématu zjistit přesný čas přijetí každého bodu. Jde o časovou řadu, ne výsledek průměrování za noc.

Zdroj: `backend/models/oura_heartrate.py::OuraHeartrate`. ID: `DB-oura_heartrate`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `timestamp` | DATETIME (s pásmem); NULL ne | Čas události nebo měření, nikoli automaticky čas přijetí serverem. | Bez deklarovaného defaultu/onupdate. |
| `bpm` | INTEGER; NULL ne | Tepová frekvence v min⁻¹; průměr/minimum jen tam, kde jej uvádí název pole. | Bez deklarovaného defaultu/onupdate. |
| `source` | VARCHAR(50); NULL ano | Označení původu dat nebo operace; konkrétní hodnoty a jejich prioritu určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |

### Omezení a vazby

- `UniqueConstraint('user_id', 'timestamp', name='uq_oura_hr_user_ts')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-oura-tokens"></a>
## OAuth přístup Oura — `oura_tokens`

Nejvýše jeden OAuth záznam na účet. Drží přístupový a obnovovací token, typ, expiraci, scopes a aktivitu. Šifrování a obnova jsou chováním služby, nikoli vlastností SQL Text. Není to token pro přihlášení do GlucoBite. Osobní export přístupy rediguje; odvolání integračního souhlasu má vlastní postup odpojení.

Zdroj: `backend/models/oura_token.py::OuraToken`. ID: `DB-oura_tokens`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `access_token` | TEXT; NULL ne | Přístupové/obnovovací tajemství externího OAuth spojení; ukládání a redakci zajišťuje integrační služba. | Bez deklarovaného defaultu/onupdate. |
| `refresh_token` | TEXT; NULL ne | Přístupové/obnovovací tajemství externího OAuth spojení; ukládání a redakci zajišťuje integrační služba. | Bez deklarovaného defaultu/onupdate. |
| `token_type` | VARCHAR(50); NULL ano | Typ OAuth tokenu dle poskytovatele, výchozí bearer. | SQL: bearer |
| `expires_at` | DATETIME (s pásmem); NULL ne | Okamžik expirace. Přesnou nerovnost a možnost null určuje konkrétní služba a kontrakt. | Bez deklarovaného defaultu/onupdate. |
| `scopes` | TEXT; NULL ano | Rozsahy přístupu vrácené poskytovatelem OAuth. | Bez deklarovaného defaultu/onupdate. |
| `is_active` | BOOLEAN; NULL ne | Příznak aktivního záznamu; není potvrzením posledního úspěšného spojení či odborné platnosti. | SQL: true; Python: True |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now() |

### Omezení a vazby

- `UniqueConstraint('user_id', name='uq_oura_tokens_user')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-user-data-sources"></a>
## Záměr používat zdroj — `user_data_sources`

Jedna volba po účtu a source_key. Povolené intent jsou use/dont_use/pause; původ nastavení set_by je user/wizard/system. Je to uživatelský záměr, nikoli důkaz připojení, čerstvosti, uděleného souhlasu nebo fyzického nošení. Výběr a kvalita dat se musí posuzovat odděleně.

Zdroj: `backend/models/user_data_source.py::UserDataSource`. ID: `DB-user_data_sources`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | BIGINT; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `source_key` | VARCHAR(32); NULL ne | Klíč datového zdroje, ke kterému uživatel nastavil záměr. | Bez deklarovaného defaultu/onupdate. |
| `intent` | VARCHAR(16); NULL ne | Záměr use/dont_use/pause; není dokladem spojení nebo uděleného právního souhlasu. | Bez deklarovaného defaultu/onupdate. |
| `set_by` | VARCHAR(16); NULL ne | Původ nastavení záměru: user/wizard/system. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `UniqueConstraint('user_id', 'source_key', name='uq_user_data_sources_user_source')`.
- `CheckConstraint("intent IN ('use', 'dont_use', 'pause')", name='ck_user_data_sources_intent')`.
- `CheckConstraint("set_by IN ('user', 'wizard', 'system')", name='ck_user_data_sources_set_by')`.
- `Index('ix_user_data_sources_user', 'user_id')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

[Denní Garmin data v souvislostech](../garmin-denni-souhrny.md) vysvětlují rozdíl cloudového snapshotu, historického řádku a CIQ agregace včetně platnosti starších komentářů.

[Serverový průchod Libre](../libre-server.md) vysvětluje rozdělení DB a procesní paměti, včetně zachování metadat při přepojení.
