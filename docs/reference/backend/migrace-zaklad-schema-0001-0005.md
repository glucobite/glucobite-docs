# Schéma prvních migrací: pole, vztahy a očekávání

[Reference funkcí](migrace-zaklad-0001-0005.md) · [Modulový výklad](../../technika/migrace-zaklad-0001-0005.md) · [Dnešní datový slovník](../../technika/data/README.md)

Toto je přesný katalog deklarací 0001–0005, nikoli úplný seznam současných polí po všech pozdějších revizích. NULL znamená dovolené chybění, sloupec default uvádí pouze **výslovný server_default** v těchto souborech. Symbol — znamená, že takový default nebo fyzikální jednotka nebyly pro danou položku uvedeny. Absence explicitního defaultu není tvrzení o všech možnostech generování PK SQL dialektem. Typ DateTime(timezone=True) je časový okamžik s podporou zóny, ne automaticky pacientův lokální den.

134 deklarací: 77 v 0001, 25 v 0002, 6 v 0003, 25 v 0004 a 1 add-column v 0005. Původní tabulky mají dohromady 133 create-table sloupců. Všechny níže uvedené PK jsou id; přesné FK/UNIQUE/CHECK a indexy následují pod katalogem. Žádná skutečná data se nečetla.

## Revize 0001

### `users`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Identifikátor účtu, primární klíč. |
| `email` | `String(255)` | ne | — | — | E-mailový identifikátor; samostatně jedinečný, tato migrace nevaliduje formát adresy. |
| `username` | `String(100)` | ne | — | — | Uživatelské jméno; samostatně jedinečné. |
| `hashed_password` | `String(255)` | ne | — | — | Pole pro hash hesla; DDL neprovádí hashování ani neověřuje jeho formát. |
| `is_active` | `Boolean` | ne | `true` | — | Databázový výchozí příznak aktivity, nikoli oprávnění konkrétního požadavku. |
| `is_admin` | `Boolean` | ne | `false` | — | Výchozí administrátorský příznak; autorizační pravidla patří službě. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Čas vytvoření, serverová výchozí hodnota při insertu. |
| `updated_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Výchozí čas při insertu; tato migrace nepřidává trigger změny při update. |

Zdroj `backend/migrations/versions/0001_initial_schema.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

### `refresh_tokens`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč záznamu obnovovacího tokenu. |
| `user_id` | `Integer` | ne | — | ID účtu | Vlastník; FK users.id s ON DELETE CASCADE. |
| `token` | `String(512)` | ne | — | — | Jedinečná uložená reprezentace tokenu; DDL neurčuje způsob generování nebo zpracování. |
| `expires_at` | `DateTime(timezone=True)` | ne | — | časový okamžik | Uložený konec platnosti; samotný sloupec nezajišťuje odmítnutí prošlého tokenu. |
| `is_revoked` | `Boolean` | ne | `false` | — | Výchozí neodvolaný příznak; změnu provádí aplikační logika. |
| `ip_address` | `String(45)` | ano | — | — | Volitelný síťový kontext vydání, bez CHECK formátu IP. |
| `user_agent` | `String(500)` | ano | — | — | Volitelný řetězec klienta; neověřená identita zařízení. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Serverový čas vytvoření. |

Zdroj `backend/migrations/versions/0001_initial_schema.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

### `meal_categories`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč kategorie jídel. |
| `user_id` | `Integer` | ne | — | ID účtu | Vlastník; FK users.id s ON DELETE CASCADE. |
| `name` | `String(100)` | ne | — | — | Zobrazovaný název kategorie. |
| `name_normalized` | `String(100)` | ne | — | — | Uložený normalizovaný název; jeho vytvoření není SQL funkcí této migrace. |
| `color` | `String(7)` | ano | — | — | Volitelný barevný řetězec, bez CHECK konkrétního formátu. |
| `icon` | `String(50)` | ano | — | — | Volitelný identifikátor ikony, bez FK na registr ikon. |
| `sort_order` | `Integer` | ne | `0` | pořadí | Výchozí pořadí nula; DDL nezakazuje záporná čísla. |
| `is_active` | `Boolean` | ne | `true` | — | Výchozí aktivní příznak; odlišný od fyzického smazání. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Čas vytvoření kategorie. |
| `updated_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Výchozí čas vložení, bez migračního update triggeru. |

Zdroj `backend/migrations/versions/0001_initial_schema.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

### `meals`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč katalogové předlohy jídla. |
| `user_id` | `Integer` | ne | — | ID účtu | Vlastník; FK users.id s ON DELETE CASCADE. |
| `category_id` | `Integer` | ano | — | ID kategorie | Volitelná vazba, FK meal_categories.id s ON DELETE SET NULL. |
| `category_snapshot` | `String(100)` | ano | — | — | Textový otisk kategorie, samostatný od FK. |
| `key` | `String(100)` | ne | — | — | Klíč předlohy; formát a jedinečnost v rámci účtu mají samostatná omezení. |
| `name` | `String(255)` | ne | — | — | Název, CHECK délky 2–255 znaků. |
| `name_normalized` | `String(255)` | ne | — | — | Normalizovaný vyhledávací název, DDL jej samo nenormalizuje. |
| `default_portion_unit` | `String(50)` | ne | `porce` | text jednotky porce | Výchozí pojmenování porce; ne gramový převod. |
| `default_portion_value` | `Float` | ne | `1.0` | počet uvedených porcí | Výchozí množství 1.0, CHECK 0.01–2000; nejde o sacharidy nebo dávku inzulinu. |
| `notes` | `String(1000)` | ano | — | — | Volitelná poznámka předlohy. |
| `is_favorite` | `Boolean` | ne | `false` | — | Výchozí příznak oblíbeného jídla. |
| `is_active` | `Boolean` | ne | `true` | — | Aktivita předlohy, nikoli potvrzení historické události. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Čas vytvoření předlohy. |
| `updated_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Výchozí čas při insertu; ORM onupdate je jiné pravidlo. |

Zdroj `backend/migrations/versions/0001_initial_schema.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

### `meal_aliases`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč alternativního názvu. |
| `meal_id` | `Integer` | ne | — | ID předlohy | FK meals.id s ON DELETE CASCADE; vlastník účtu je odvozen přes předlohu. |
| `alias` | `String(255)` | ne | — | — | Zobrazovaný alternativní název. |
| `alias_normalized` | `String(255)` | ne | — | — | Uložený normalizovaný název, v této migraci bez UNIQUE. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Čas vytvoření aliasu. |

Zdroj `backend/migrations/versions/0001_initial_schema.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

### `meal_events`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč zaznamenaného snědení jídla. |
| `user_id` | `Integer` | ne | — | ID účtu | Vlastník události, FK users.id s ON DELETE CASCADE. |
| `meal_id` | `Integer` | ano | — | ID předlohy | Volitelný odkaz na meals.id, ON DELETE SET NULL ponechá událost. |
| `meal_name_snapshot` | `String(255)` | ne | — | — | Uložený název při události, samostatný od pozdějšího názvu předlohy. |
| `category_snapshot` | `String(100)` | ano | — | — | Volitelný textový otisk kategorie v události. |
| `idempotency_key` | `String(36)` | ne | — | — | Klíč opakovaného příjmu, UNIQUE s user_id; DDL nevyžaduje syntaxi UUID. |
| `timestamp` | `DateTime(timezone=True)` | ne | — | časový okamžik | Čas události dodaný při vložení; odlišný od created_at. |
| `portion_value` | `Float` | ne | — | množství v portion_unit | Množství jídla s CHECK 0.01–2000; bez převodu na sacharidy v této migraci. |
| `portion_unit` | `String(50)` | ne | — | text jednotky porce | Jednotka množství uložená jako text; DDL nespojuje s katalogem jednotek. |
| `note` | `String(1000)` | ano | — | — | Poznámka s dodatečným CHECK délky nejvýše 1000; null zůstává dovolený. |
| `photo_path` | `String(500)` | ano | — | — | Volitelná cesta fotografie; historický komentář STUB neprokazuje dnešní dostupnost fotografování. |
| `source` | `String(50)` | ne | `web` | — | Výchozí zdroj web, bez SQL enum nebo CHECK uzavřeného seznamu. |
| `deleted_at` | `DateTime(timezone=True)` | ano | — | časový okamžik | Volitelný marker měkkého smazání; filtr je odpovědnost čtenáře. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Čas vložení události. |
| `updated_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Výchozí čas při insertu; bez triggeru automatické změny. |
| `estimated_carbs` | `Float` | ano | — | jednotka v DDL neurčena | Volitelné pole odhadu sacharidů; tato historická definice nemá výpočet nebo validaci jednotky. |
| `ai_confidence` | `Float` | ano | — | škála v DDL neurčena | Volitelná důvěra AI; není zde CHECK 0–1 ani hotová AI služba. |
| `photo_analysis_status` | `String(50)` | ano | — | — | Volitelný text stavu analýzy, bez vynuceného stavového automatu. |
| `pre_meal_glucose` | `Float` | ano | — | jednotka v této migraci neurčena | Volitelné odvozené pole předjídlem; přesnou dnešní jednotku určuje aktuální model a zapisovatel. |
| `post_meal_peak_glucose` | `Float` | ano | — | jednotka v této migraci neurčena | Volitelný vrchol po jídle; DDL neurčuje časové okno ani výpočet. |
| `glycemic_response_score` | `Float` | ano | — | škála v DDL neurčena | Volitelné skóre, bez vlastní SQL normalizace nebo klinické interpretace. |
| `linked_insulin_event_ids` | `JSON` | ano | — | — | Volitelný JSON odkazů; nemá skutečný SQL FK na dávky ani CHECK struktury seznamu. |

Zdroj `backend/migrations/versions/0001_initial_schema.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

### `audit_logs`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč auditního záznamu. |
| `user_id` | `Integer` | ano | — | ID účtu | Volitelný původce, FK users.id s ON DELETE SET NULL ponechá záznam. |
| `action` | `String(100)` | ne | — | — | Text akce; migrace jej nevytváří a nevynucuje katalog akcí. |
| `entity_type` | `String(50)` | ano | — | — | Volitelný text typu entity. |
| `entity_id` | `Integer` | ano | — | ID entity | Volitelný číselný odkaz bez konkrétního SQL FK na cílovou entitu. |
| `old_value` | `JSON` | ano | — | — | Volitelná předchozí hodnota; migrace neprovádí auditování nebo redakci obsahu. |
| `new_value` | `JSON` | ano | — | — | Volitelná nová hodnota; nejde o automatický snapshot všech změn. |
| `ip_address` | `String(45)` | ano | — | — | Volitelný síťový kontext. |
| `user_agent` | `String(500)` | ano | — | — | Volitelný popis klienta. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Serverový čas vložení auditního záznamu. |

Zdroj `backend/migrations/versions/0001_initial_schema.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

## Revize 0002

### `glucose_readings`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč měření. |
| `user_id` | `Integer` | ne | — | ID účtu | Vlastník, FK users.id s ON DELETE CASCADE. |
| `value` | `Float` | ne | — | mmol/L | Hodnota glykémie, CHECK 0.5–40.0; tato DDL mez není osobní cíl ani dávkovací rada. |
| `timestamp` | `DateTime(timezone=True)` | ne | — | časový okamžik | Čas měření dodaný při vložení. |
| `source` | `String(50)` | ne | — | — | Identifikátor zdroje; seznam v komentáři není SQL enum nebo dostupnost všech senzorů. |
| `sensor_serial` | `String(100)` | ano | — | — | Volitelný identifikátor senzoru. |
| `raw_value` | `Integer` | ano | — | jednotka v DDL neurčena | Původní celočíselná hodnota; nemá se automaticky číst jako canonical mmol/L. |
| `is_calibration` | `Boolean` | ne | `false` | — | Výchozí marker kalibračního záznamu; sám senzor nekalibruje. |
| `idempotency_key` | `String(36)` | ne | — | — | UNIQUE s user_id; DDL nevaliduje UUID a neprovádí aplikační upsert. |
| `is_deleted` | `Boolean` | ne | `false` | — | Výchozí marker měkkého smazání; čtenář musí provést filtr. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Čas vložení měření. |
| `updated_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Výchozí čas vložení, bez migračního update triggeru. |

Zdroj `backend/migrations/versions/0002_glucose_insulin_tables.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

### `insulin_doses`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč dávky. |
| `user_id` | `Integer` | ne | — | ID účtu | Vlastník, FK users.id s ON DELETE CASCADE. |
| `amount` | `Float` | ne | — | U (IU) | Množství inzulinu s DDL CHECK 0.1–300; nejde o doporučenou nebo bezpečnou osobní dávku. |
| `insulin_type` | `String(50)` | ne | — | — | Text typu inzulinu; komentář rapid/long/mixed není vynucený SQL enum. |
| `insulin_name` | `String(100)` | ne | — | — | Uložený název inzulinu. |
| `timestamp` | `DateTime(timezone=True)` | ne | — | časový okamžik | Čas dávky dodaný při vložení, ne čas přijetí serverem. |
| `source` | `String(50)` | ne | — | — | Text zdroje, bez SQL enum nebo potvrzení skutečného připojení pera. |
| `pen_serial` | `String(100)` | ano | — | — | Volitelný identifikátor pera. |
| `idempotency_key` | `String(36)` | ne | — | — | Jedinečný v kombinaci s user_id; aplikační opakování má vlastní pravidla. |
| `note` | `String(1000)` | ano | — | — | Volitelná poznámka s CHECK délky nejvýše 1000. |
| `is_deleted` | `Boolean` | ne | `false` | — | Výchozí marker měkkého smazání, nikoli fyzický výmaz řádku. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Čas vložení dávky do této tabulky. |
| `updated_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Výchozí čas při insertu, bez DDL update triggeru. |

Zdroj `backend/migrations/versions/0002_glucose_insulin_tables.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

## Revize 0003

### `password_reset_tokens`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč záznamu obnovy hesla. |
| `user_id` | `Integer` | ne | — | ID účtu | Vlastník, FK users.id s ON DELETE CASCADE. |
| `token` | `String(255)` | ne | — | — | Jedinečná uložená reprezentace; tato migrace token nevygeneruje ani neodešle e-mail. |
| `expires_at` | `DateTime(timezone=True)` | ne | — | časový okamžik | Uložený konec platnosti bez SQL CHECK vůči aktuálnímu času. |
| `used` | `Boolean` | ne | `false` | — | Výchozí nepoužitý příznak; jednorázové uplatnění je odpovědnost služby. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Serverová výchozí hodnota sa.text('now()'). |

Zdroj `backend/migrations/versions/0003_password_reset_tokens.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

## Revize 0004

### `garmin_connections`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | ne | — | ID | Primární klíč připojení Garmin Connect, nikoli zařízení widgetu. |
| `user_id` | `Integer` | ne | — | ID účtu | FK users.id s ON DELETE CASCADE; unique index nejvýše jeden řádek na účet. |
| `garmin_email` | `String(255)` | ne | — | — | Přihlašovací identifikátor Garmin, nikoli automaticky e-mail GlucoBite. |
| `garmin_token_json` | `Text` | ne | — | — | Textové úložiště; současný vybraný zapisovatel ukládá Fernet ciphertext, migrace sama nešifruje. |
| `is_active` | `Boolean` | ne | `true` | — | Výchozí příznak aktivity, ne ověření platné externí session. |
| `last_sync_at` | `DateTime(timezone=True)` | ano | — | časový okamžik | Volitelný čas poslední synchronizace; vznik řádku ho nenastaví. |
| `steps` | `Integer` | ano | — | počet kroků | Volitelná souhrnná metrika bez DDL rozsahu nebo určení aktuálního dne. |
| `step_goal` | `Integer` | ano | — | počet kroků | Volitelný cíl kroků z externího zdroje, nikoli zde počítané doporučení. |
| `body_battery_charged` | `Integer` | ano | — | škála zdroje Garmin | Volitelné nabití Body Battery; migrační DDL nedefinuje fyziologický výklad. |
| `body_battery_drained` | `Integer` | ano | — | škála zdroje Garmin | Volitelné vyčerpání Body Battery, bez DDL CHECK nebo algoritmu. |
| `body_battery_highest` | `Integer` | ano | — | škála zdroje Garmin | Volitelné maximum externí metriky; není výpočtem této migrace. |
| `body_battery_lowest` | `Integer` | ano | — | škála zdroje Garmin | Volitelné minimum externí metriky. |
| `avg_stress` | `Integer` | ano | — | škála zdroje Garmin | Volitelný průměr stresové metriky, bez definice okna nebo algoritmu v DDL. |
| `max_stress` | `Integer` | ano | — | škála zdroje Garmin | Volitelné maximum stresové metriky, nikoli diagnóza. |
| `sleep_duration_seconds` | `Integer` | ano | — | s | Volitelná délka spánku; název pole vyjadřuje sekundy. |
| `sleep_score` | `Integer` | ano | — | škála zdroje Garmin | Volitelné skóre spánku, bez zde stanoveného rozsahu nebo terapeutického výkladu. |
| `sleep_deep_seconds` | `Integer` | ano | — | s | Volitelná délka hluboké fáze převzatá od poskytovatele. |
| `sleep_light_seconds` | `Integer` | ano | — | s | Volitelná délka lehké fáze. |
| `sleep_rem_seconds` | `Integer` | ano | — | s | Volitelná délka REM fáze. |
| `sleep_awake_seconds` | `Integer` | ano | — | s | Volitelná doba bdění v souhrnu spánku. |
| `avg_spo2` | `Float` | ano | — | jednotka a měřítko v DDL neurčeny | Volitelná externí SpO₂; samotný Float neurčuje procentní škálu ani klinickou přesnost. |
| `avg_heart_rate` | `Integer` | ano | — | jednotka v DDL neurčena | Volitelný průměr tepu; tato historická deklarace neobsahuje měřicí kontrakt. |
| `resting_heart_rate` | `Integer` | ano | — | jednotka v DDL neurčena | Volitelný klidový tep; přesný výklad patří aktuálnímu kontraktu zdroje. |
| `created_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Serverový čas vzniku řádku. |
| `updated_at` | `DateTime(timezone=True)` | ne | `now()` | časový okamžik | Serverový default při insertu, ne zde vytvořený update trigger. |

Zdroj `backend/migrations/versions/0004_garmin.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

## Revize 0005

### `garmin_connections`

| Pole | Typ | NULL | Explicitní default | Jednotka | Význam |
| --- | --- | --- | --- | --- | --- |
| `rate_limited_until` | `DateTime(timezone=True)` | ano | — | časový okamžik | 0005 přidá volitelný deadline; délku a kontrolu omezení provádí současná služba, ne DDL. |

Zdroj `backend/migrations/versions/0005_garmin_rate_limit.py`; plný pin a přesné funkční rozsahy jsou v [kartách operací](migrace-zaklad-0001-0005.md).

## Indexy

Následuje všech 26 explicitních indexů. Databází implicitně vytvořené indexy primárních a jedinečných omezení nejsou vydávány za další op.create_index. Neunikátní index sám nevynucuje jedinečnost nebo výkonnostní záruku.

| Revize | Tabulka | Index | Sloupce | Unique |
| --- | --- | --- | --- | --- |
| 0001 | `users` | `ix_users_email` | `email` | ne |
| 0001 | `users` | `ix_users_username` | `username` | ne |
| 0001 | `refresh_tokens` | `ix_refresh_tokens_user_id` | `user_id` | ne |
| 0001 | `refresh_tokens` | `ix_refresh_tokens_token` | `token` | ne |
| 0001 | `meal_categories` | `ix_meal_categories_user_id` | `user_id` | ne |
| 0001 | `meals` | `ix_meals_user_id` | `user_id` | ne |
| 0001 | `meals` | `ix_meals_name_normalized` | `name_normalized` | ne |
| 0001 | `meals` | `ix_meals_category_id` | `category_id` | ne |
| 0001 | `meal_aliases` | `ix_meal_aliases_meal_id` | `meal_id` | ne |
| 0001 | `meal_aliases` | `ix_meal_aliases_normalized` | `alias_normalized` | ne |
| 0001 | `meal_events` | `ix_meal_events_user_id` | `user_id` | ne |
| 0001 | `meal_events` | `ix_meal_events_timestamp` | `timestamp` | ne |
| 0001 | `meal_events` | `ix_meal_events_user_timestamp` | `user_id`, `timestamp` | ne |
| 0001 | `meal_events` | `ix_meal_events_deleted_at` | `deleted_at` | ne |
| 0001 | `meal_events` | `ix_meal_events_meal_id` | `meal_id` | ne |
| 0001 | `audit_logs` | `ix_audit_logs_user_id` | `user_id` | ne |
| 0001 | `audit_logs` | `ix_audit_logs_action` | `action` | ne |
| 0001 | `audit_logs` | `ix_audit_logs_created_at` | `created_at` | ne |
| 0002 | `glucose_readings` | `ix_glucose_readings_user_id` | `user_id` | ne |
| 0002 | `glucose_readings` | `ix_glucose_readings_timestamp` | `timestamp` | ne |
| 0002 | `glucose_readings` | `ix_glucose_readings_user_timestamp` | `user_id`, `timestamp` | ne |
| 0002 | `insulin_doses` | `ix_insulin_doses_user_id` | `user_id` | ne |
| 0002 | `insulin_doses` | `ix_insulin_doses_timestamp` | `timestamp` | ne |
| 0002 | `insulin_doses` | `ix_insulin_doses_user_timestamp` | `user_id`, `timestamp` | ne |
| 0003 | `password_reset_tokens` | `ix_password_reset_tokens_token` | `token` | ne |
| 0004 | `garmin_connections` | `ix_garmin_connections_user_id` | `user_id` | ano |

## Cizí klíče a fyzické mazání

| Revize | Tabulka a pole | Cíl | ON DELETE |
| --- | --- | --- | --- |
| 0001 | `refresh_tokens.user_id` | `users.id` | `CASCADE` |
| 0001 | `meal_categories.user_id` | `users.id` | `CASCADE` |
| 0001 | `meals.category_id` | `meal_categories.id` | `SET NULL` |
| 0001 | `meals.user_id` | `users.id` | `CASCADE` |
| 0001 | `meal_aliases.meal_id` | `meals.id` | `CASCADE` |
| 0001 | `meal_events.meal_id` | `meals.id` | `SET NULL` |
| 0001 | `meal_events.user_id` | `users.id` | `CASCADE` |
| 0001 | `audit_logs.user_id` | `users.id` | `SET NULL` |
| 0002 | `glucose_readings.user_id` | `users.id` | `CASCADE` |
| 0002 | `insulin_doses.user_id` | `users.id` | `CASCADE` |
| 0003 | `password_reset_tokens.user_id` | `users.id` | `CASCADE` |
| 0004 | `garmin_connections.user_id` | `users.id` | `CASCADE` |

Tyto referenční účinky nepopisují celý dnešní výmaz účtu nebo retenční politiku. Snapshot text není živým FK; JSON linked_insulin_event_ids také nemá deklarované SQL FK na každou položku.

## Jedinečnost a primární klíče

| Revize | Tabulka | Jméno omezení | Sloupce |
| --- | --- | --- | --- |
| 0001 | `users` | v migračním zdroji nepojmenováno | `email` |
| 0001 | `users` | v migračním zdroji nepojmenováno | `username` |
| 0001 | `refresh_tokens` | v migračním zdroji nepojmenováno | `token` |
| 0001 | `meal_categories` | `uq_categories_user_name` | `user_id`, `name_normalized` |
| 0001 | `meals` | `uq_meals_user_key` | `user_id`, `key` |
| 0001 | `meal_events` | `uq_meal_events_idempotency` | `user_id`, `idempotency_key` |
| 0002 | `glucose_readings` | `uq_glucose_readings_idempotency` | `user_id`, `idempotency_key` |
| 0002 | `insulin_doses` | `uq_insulin_doses_idempotency` | `user_id`, `idempotency_key` |
| 0003 | `password_reset_tokens` | v migračním zdroji nepojmenováno | `token` |

Navíc je jedinečný výše uvedený index garmin_connections.user_id. Každá z 11 vytvořených tabulek má primární klíč id: `users`, `refresh_tokens`, `meal_categories`, `meals`, `meal_aliases`, `meal_events`, `audit_logs`, `glucose_readings`, `insulin_doses`, `password_reset_tokens`, `garmin_connections`.

## CHECK: přesné výrazy

| Revize | Tabulka | Omezení | Výraz | Jednotka |
| --- | --- | --- | --- | --- |
| 0001 | `meals` | `ck_meals_name_min` | `char_length(name) >= 2` | znaky |
| 0001 | `meals` | `ck_meals_name_max` | `char_length(name) <= 255` | znaky |
| 0001 | `meals` | `ck_meals_key_format` | `key ~ '^[a-z0-9_]+$'` | — |
| 0001 | `meals` | `ck_meals_portion_range` | `default_portion_value >= 0.01 AND default_portion_value <= 2000` | jednotky default_portion_unit |
| 0001 | `meal_events` | `ck_events_portion_range` | `portion_value >= 0.01 AND portion_value <= 2000` | jednotky portion_unit |
| 0001 | `meal_events` | `ck_events_note_max` | `char_length(note) <= 1000` | znaky |
| 0002 | `glucose_readings` | `ck_glucose_value_range` | `value >= 0.5 AND value <= 40.0` | mmol/L |
| 0002 | `insulin_doses` | `ck_insulin_amount_range` | `amount >= 0.1 AND amount <= 300` | U (IU) |
| 0002 | `insulin_doses` | `ck_insulin_note_max` | `char_length(note) <= 1000` | znaky |

Číselné CHECK vyjadřují hranici tohoto schémového kroku; nepředstavují cíle nebo doporučenou dávku. NULL v nullable note není prázdný řetězec; samotná podmínka délky nečiní note povinnou.

## Dvacet deklarací řetězce

| Soubor | Deklarace | Hodnota v kódu | Význam |
| --- | --- | --- | --- |
| `0001_initial_schema.py` | `revision` | `0001` | Identita uzlu řetězce, nikoli důkaz aktuální revize skutečné DB. |
| `0001_initial_schema.py` | `down_revision` | `None` | Předchozí uzel řetězce; None u 0001 značí kořen. |
| `0001_initial_schema.py` | `branch_labels` | `None` | Žádné vlastní větvové označení. |
| `0001_initial_schema.py` | `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. |
| `0002_glucose_insulin_tables.py` | `revision` | `0002` | Identita uzlu řetězce, nikoli důkaz aktuální revize skutečné DB. |
| `0002_glucose_insulin_tables.py` | `down_revision` | `0001` | Předchozí uzel řetězce; None u 0001 značí kořen. |
| `0002_glucose_insulin_tables.py` | `branch_labels` | `None` | Žádné vlastní větvové označení. |
| `0002_glucose_insulin_tables.py` | `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. |
| `0003_password_reset_tokens.py` | `revision` | `0003` | Identita uzlu řetězce, nikoli důkaz aktuální revize skutečné DB. |
| `0003_password_reset_tokens.py` | `down_revision` | `0002` | Předchozí uzel řetězce; None u 0001 značí kořen. |
| `0003_password_reset_tokens.py` | `branch_labels` | `None` | Žádné vlastní větvové označení. |
| `0003_password_reset_tokens.py` | `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. |
| `0004_garmin.py` | `revision` | `0004` | Identita uzlu řetězce, nikoli důkaz aktuální revize skutečné DB. |
| `0004_garmin.py` | `down_revision` | `0003` | Předchozí uzel řetězce; None u 0001 značí kořen. |
| `0004_garmin.py` | `branch_labels` | `None` | Žádné vlastní větvové označení. |
| `0004_garmin.py` | `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. |
| `0005_garmin_rate_limit.py` | `revision` | `0005` | Identita uzlu řetězce, nikoli důkaz aktuální revize skutečné DB. |
| `0005_garmin_rate_limit.py` | `down_revision` | `0004` | Předchozí uzel řetězce; None u 0001 značí kořen. |
| `0005_garmin_rate_limit.py` | `branch_labels` | `None` | Žádné vlastní větvové označení. |
| `0005_garmin_rate_limit.py` | `depends_on` | `None` | Žádná další explicitní závislost mimo down_revision. |

0001 a 0002 mají explicitní Python anotace revision:str, down_revision:str\|None a branch_labels/depends_on:str\|Sequence[str]\|None. 0003–0005 tyto deklarace neanotují. Jde o revizní metadata, nikoli další vykonatelné funkce nebo důkaz současné revize skutečné DB.

<a id="migrace-zaklad-priklady"></a>

## Neprovedené příklady

Všech 34 příkladů je syntetické zdrojové očekávání se stavem **NOT_EXECUTED**. actual a tolerance jsou null; nebyl proveden INSERT, DDL, přihlášení, skutečný token nebo běh aplikace. Číselné hranice izolují jediný uvedený CHECK a neprohlašují kompletní vložení za úspěšné.

### BASE10-NOT-01 · Postup v očekávaném předchozím schématu

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický vázaný kontext po předchozí revizi; cílové objekty users, refresh_tokens, meal_categories, meals, meal_aliases, meal_events a audit_logs dosud nepřítomné.

**Očekávání:** Tělo deklaruje právě popsané DDL a vrátí None, pokud vnější executor uspěje. Žádný skutečný DB výsledek zde není doložen.

### BASE10-NOT-02 · Výslovný návrat přes tuto revizi

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický kontext po vrácení novějších závislostí; objekty users, refresh_tokens, meal_categories, meals, meal_aliases, meal_events a audit_logs přítomné.

**Očekávání:** Provede popsané drop pořadí; údaje v odstraněném objektu nezachovává. 0005 odstraní jen sloupec; 0003/0004 nejprve explicitní index.

### BASE10-NOT-03 · Postup v očekávaném předchozím schématu

**Revize/rozsah:** 0002; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický vázaný kontext po předchozí revizi; cílové objekty glucose_readings a insulin_doses dosud nepřítomné.

**Očekávání:** Tělo deklaruje právě popsané DDL a vrátí None, pokud vnější executor uspěje. Žádný skutečný DB výsledek zde není doložen.

### BASE10-NOT-04 · Výslovný návrat přes tuto revizi

**Revize/rozsah:** 0002; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický kontext po vrácení novějších závislostí; objekty glucose_readings a insulin_doses přítomné.

**Očekávání:** Provede popsané drop pořadí; údaje v odstraněném objektu nezachovává. 0005 odstraní jen sloupec; 0003/0004 nejprve explicitní index.

### BASE10-NOT-05 · Postup v očekávaném předchozím schématu

**Revize/rozsah:** 0003; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický vázaný kontext po předchozí revizi; cílové objekt password_reset_tokens dosud nepřítomné.

**Očekávání:** Tělo deklaruje právě popsané DDL a vrátí None, pokud vnější executor uspěje. Žádný skutečný DB výsledek zde není doložen.

### BASE10-NOT-06 · Výslovný návrat přes tuto revizi

**Revize/rozsah:** 0003; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický kontext po vrácení novějších závislostí; objekt password_reset_tokens přítomné.

**Očekávání:** Provede popsané drop pořadí; údaje v odstraněném objektu nezachovává. 0005 odstraní jen sloupec; 0003/0004 nejprve explicitní index.

### BASE10-NOT-07 · Postup v očekávaném předchozím schématu

**Revize/rozsah:** 0004; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický vázaný kontext po předchozí revizi; cílové objekt garmin_connections dosud nepřítomné.

**Očekávání:** Tělo deklaruje právě popsané DDL a vrátí None, pokud vnější executor uspěje. Žádný skutečný DB výsledek zde není doložen.

### BASE10-NOT-08 · Výslovný návrat přes tuto revizi

**Revize/rozsah:** 0004; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický kontext po vrácení novějších závislostí; objekt garmin_connections přítomné.

**Očekávání:** Provede popsané drop pořadí; údaje v odstraněném objektu nezachovává. 0005 odstraní jen sloupec; 0003/0004 nejprve explicitní index.

### BASE10-NOT-09 · Postup v očekávaném předchozím schématu

**Revize/rozsah:** 0005; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický vázaný kontext po předchozí revizi; cílové objekt garmin_connections.rate_limited_until dosud nepřítomné.

**Očekávání:** Tělo deklaruje právě popsané DDL a vrátí None, pokud vnější executor uspěje. Žádný skutečný DB výsledek zde není doložen.

### BASE10-NOT-10 · Výslovný návrat přes tuto revizi

**Revize/rozsah:** 0005; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický kontext po vrácení novějších závislostí; objekt garmin_connections.rate_limited_until přítomné.

**Očekávání:** Provede popsané drop pořadí; údaje v odstraněném objektu nezachovává. 0005 odstraní jen sloupec; 0003/0004 nejprve explicitní index.

### BASE10-NOT-11 · Stejný e-mail a jiný účet

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Dvě hypotetické users položky se stejným email.

**Očekávání:** UNIQUE(email) má konflikt; index email sám nemá unique=True. Hesla/identity se tím neověřují.

### BASE10-NOT-12 · Normalizovaná kategorie ve dvou účtech

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Stejný name_normalized, jednou stejný a jednou jiný user_id.

**Očekávání:** UNIQUE(user_id, name_normalized) omezuje dvojici; nevynucuje globální jedinečnost názvu.

### BASE10-NOT-13 · Dva aliasy stejného normalizovaného názvu

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Dva hypotetické meal_aliases se stejným alias_normalized a jinými id.

**Očekávání:** V této migraci není UNIQUE na alias_normalized; index není doklad deduplikačního pravidla služby.

### BASE10-NOT-14 · Fyzické odstranění kategorie

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Kategorie se souvisejícím meals.category_id a textovým category_snapshot.

**Očekávání:** FK SET NULL se týká category_id; snapshot nemá tento FK. Není to důkaz celého dnešního API mazání.

### BASE10-NOT-15 · Fyzické odstranění předlohy

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Předloha s aliasem a meal_events.meal_id.

**Očekávání:** Alias má CASCADE; meal_events vazba SET NULL dovolí zachovat událost a její snapshot. Nejde o prakticky provedenou DB zkoušku.

### BASE10-NOT-16 · Fyzické odstranění účtu v původním schématu

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Uživatelské závislosti a audit_logs.user_id.

**Očekávání:** Uvedené vlastnické FK mají CASCADE; auditní FK SET NULL. Kompletní dnešní výmaz zahrnuje také pozdější tabulky a služby a není tímto příkladem potvrzen.

### BASE10-NOT-17 · Meze porce pro jednotlivý CHECK

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** portion_value=0.01, 2000, 0.009, 2000.1; ostatní omezení posuzována samostatně.

**Očekávání:** Výraz inkluzivní 0.01–2000 přijme první dvě a odmítá poslední dvě hodnoty jen z hlediska tohoto CHECK. Není doložen INSERT nebo konverze na sacharidy.

**Jednotka:** portion_unit.

### BASE10-NOT-18 · Chybějící update trigger

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Hypotetický pozdější UPDATE users po insertu.

**Očekávání:** server_default now() nastavuje výchozí insert hodnotu; tato migrace sama nedefinuje trigger automatické změny updated_at.

### BASE10-NOT-19 · Historické AI/photo pole bez služby

**Revize/rozsah:** 0001; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Pouhá existence nullable estimated_carbs, ai_confidence a photo_path.

**Očekávání:** Nevyplývá aktivní AI/photo funkce, jednotka nebo validovaný výstup. Historické komentáře nejsou dnešní produktové ověření.

### BASE10-NOT-20 · Glykémie na obou mezích a za mezemi

**Revize/rozsah:** 0002; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** value=0.5, 40.0, 0.49, 40.01; ostatní sloupce oddělené.

**Očekávání:** Pouze CHECK value přijme první dvě a odmítá poslední dvě; jde o DDL mez, ne osobní cílové rozmezí.

**Jednotka:** mmol/L.

### BASE10-NOT-21 · Dávka na obou mezích a za mezemi

**Revize/rozsah:** 0002; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** amount=0.1, 300, 0.09, 300.01; ostatní sloupce oddělené.

**Očekávání:** Pouze CHECK amount přijme první dvě a odmítá poslední dvě. Nejde o doporučené nebo bezpečné dávky pro člověka.

**Jednotka:** U (IU).

### BASE10-NOT-22 · Opakovaný klíč v rámci účtu

**Revize/rozsah:** 0002; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Shodné (user_id, idempotency_key), jiná id.

**Očekávání:** UNIQUE omezuje dvojici, ale sama nevytvoří idempotentní HTTP odpověď nebo upsert.

### BASE10-NOT-23 · Historická hlavička versus povinná data

**Revize/rozsah:** 0002; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Přehled všech 25 sloupců, např. value a amount jsou NOT NULL bez explicitního defaultu.

**Očekávání:** Popis všechny nové sloupce nullable/default nelze vydávat za skutečný katalog; nově vytvořená tabulka také není doklad dnešní prázdné produkce.

### BASE10-NOT-24 · Uložený prošlý token

**Revize/rozsah:** 0003; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** expires_at starší než syntetické now; used=false.

**Očekávání:** DDL nemá CHECK aktuálního času; validace použití a změna hesla jsou v jiné vrstvě. Žádný skutečný token nebyl vytvořen.

### BASE10-NOT-25 · Chybějící index při návratu

**Revize/rozsah:** 0003; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Synteticky chybí ix_password_reset_tokens_token, tabulka existuje.

**Očekávání:** Bez IF EXISTS/catch může drop_index vyhodit a další Python krok není dosažen. Stav transakce určuje vnější DB/Alembic, žádný průchod nebyl proveden.

### BASE10-NOT-26 · Souhrnná metrika nepřítomná

**Revize/rozsah:** 0004; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** steps=null a sleep_duration_seconds=null.

**Očekávání:** Nullable uložiště připouští chybění; null se nedokládá jako 0 kroků nebo 0 sekund spánku.

**Jednotka:** kroky / s.

### BASE10-NOT-27 · Dvě spojení téhož účtu

**Revize/rozsah:** 0004; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Dva řádky se stejným user_id a různými id.

**Očekávání:** Jedinečný ix_garmin_connections_user_id omezuje počet řádků; nevytváří hotové rodinné sdílení nebo více zařízení.

### BASE10-NOT-28 · Textový token versus skutečný zapisovatel

**Revize/rozsah:** 0004; selected_current_service_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Typ Text v DDL a vybrané současné _encrypt_token/connect.

**Očekávání:** DDL samo nedělá šifrování; konkrétní současný writer serializuje JSON a Fernet šifruje. Nebyl čten reálný klíč/ciphertext a nebyla ověřena instalace.

### BASE10-NOT-29 · Deadline přesně na hranici

**Revize/rozsah:** 0005; selected_current_service_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetické now==rate_limited_until, pak now<deadline.

**Očekávání:** Současná kontrola používá ostré <: při rovnosti už nehlásí aktivní limit; budoucí deadline jej hlásí. DDL nemá vlastní časovač.

**Jednotka:** časový okamžik.

### BASE10-NOT-30 · Setter bez existujícího spojení

**Revize/rozsah:** 0005; selected_current_service_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** _get_connection vrátí None; hypotetické hours 24.

**Očekávání:** Vybraný _set_rate_limit nemá row k úpravě a neprovede svůj commit. 0005 nevytváří spojení ani 24 hodin čekání.

### BASE10-NOT-31 · Zrušení limitu versus odstranění sloupce

**Revize/rozsah:** 0005; selected_current_service_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Jednou se v existujícím conn změní hodnota rate_limited_until na None přes _clear_rate_limit, podruhé se provede hypotetický downgrade 0005.

**Očekávání:** Setter mění hodnotu na None bez vlastního commitu; downgrade odstraní celé pole a jeho hodnoty. Nejsou to zaměnitelné uživatelské kroky.

### BASE10-NOT-32 · Přímé opakování DDL těla

**Revize/rozsah:** 0001–0005; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Cílová tabulka/sloupec už existuje nebo drop objekt chybí.

**Očekávání:** Jednotlivá těla nemají idempotentní existence guard. Výběr již aplikovaných revizí řeší Alembic version tracking, ne opakování každého create.

### BASE10-NOT-33 · Chyba uprostřed posloupnosti

**Revize/rozsah:** 0001–0005; migration_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Syntetický DDL executor vyhodí v druhém op kroku.

**Očekávání:** Další Python kroky se neprovedou, výjimka není lokálně zachycena. Žádná vlastní kompenzace; skutečný rollback vnější transakce zde nebyl zkoušen.

### BASE10-NOT-34 · Více současných startů

**Revize/rozsah:** 0001–0005; selected_current_startup_source. **Stav:** NOT_EXECUTED.

**Syntetický vstup:** Dvě hypotetické instance v aktuální startup cestě.

**Očekávání:** Kód drží blocking advisory session lock 4205/0 okolo executor upgrade a seed. Kontext se netýká automaticky ručního downgrade mimo tento caller.
