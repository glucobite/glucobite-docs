# Účty, relace a párování

[Datový model](README.md) · [Technická příručka](../README.md) · [API](../../api/README.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Role tabulek, význam polí a ORM deklarace byly přečteny; nebyla otevřena skutečná databáze. SQL schéma existující instalace závisí také na provedených migracích. Pole ve schématu samo nedokládá aktivní uživatelskou funkci; neaktivní, historické a výpočty nanečisto jsou označené v kontextu.

<a id="db-device-tokens"></a>
## Evidence zařízení a odvolání JWT — `device_tokens`

Unikátní jti identifikuje vydané zařízení JWT; nejde o token pro push notifikace. Řádek drží vlastníka, typ/model zařízení, exspiraci, odvolání, poslední kontakt a hlášenou verzi widgetu. Služba omezuje četnost některých aktualizací, takže last_seen_at není kompletní seznam požadavků. Veřejný osobní export tuto bezpečnostní tabulku nezahrnuje.

Zdroj: `backend/models/device_token.py::DeviceToken`. ID: `DB-device_tokens`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `jti` | VARCHAR(64); NULL ne | Unikátní identifikátor device JWT. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `device_id` | VARCHAR(64); NULL ano | Identita zařízení v dané integrační cestě; její kombinaci s účtem určuje unikátní klíč. | Bez deklarovaného defaultu/onupdate. |
| `device_model` | VARCHAR(64); NULL ano | Hlášený model zařízení; nemusí být přítomen u starších záznamů. | Bez deklarovaného defaultu/onupdate. |
| `device_type` | VARCHAR(32); NULL ne | Typ klientského zařízení, například garmin_ciq; není uživatelská role správce. | SQL: garmin_ciq |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `last_seen_at` | DATETIME (s pásmem); NULL ano | Omezeně aktualizovaný čas použití zařízení tokenu. | Bez deklarovaného defaultu/onupdate. |
| `revoked_at` | DATETIME (s pásmem); NULL ano | Čas odvolání; null znamená, že zde není odvolání zaznamenáno. | Bez deklarovaného defaultu/onupdate. |
| `expires_at` | DATETIME (s pásmem); NULL ano | Okamžik expirace. Přesnou nerovnost a možnost null určuje konkrétní služba a kontrakt. | Bez deklarovaného defaultu/onupdate. |
| `widget_version` | VARCHAR(32); NULL ano | Hlášená a validovaná verze widgetu. | Bez deklarovaného defaultu/onupdate. |
| `widget_version_at` | DATETIME (s pásmem); NULL ano | Čas záznamu verze, ne potvrzení instalace na všech hodinkách. | Bez deklarovaného defaultu/onupdate. |

### Omezení a vazby

- `Index('ix_device_tokens_jti', 'jti', unique=True)`.
- `Index('ix_device_tokens_user_id', 'user_id')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-garmin-pair-codes"></a>
## Párovací kód hodinek — `garmin_pair_codes`

Hash krátkodobého kódu propojuje device_id s účtem. user_id může být před přihlášením kódu null, claimed_at označuje převzetí a expires_at jeho časové omezení. Jednotlivé směry párování a vydání device tokenu popisuje příručka Garminu. Řádek není dlouhodobým přístupovým tokenem hodinek a samotný dotaz na stav ještě nemusí měnit vazbu.

Zdroj: `backend/models/garmin_pair_code.py::GarminPairCode`. ID: `DB-garmin_pair_codes`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `code_hash` | VARCHAR(64); NULL ne | Hash tajného pozvánkového/párovacího kódu; algoritmus určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ano | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `device_id` | VARCHAR(64); NULL ne | Identita zařízení v dané integrační cestě; její kombinaci s účtem určuje unikátní klíč. | SQL: legacy-app |
| `device_model` | VARCHAR(40); NULL ano | Hlášený model zařízení; nemusí být přítomen u starších záznamů. | Bez deklarovaného defaultu/onupdate. |
| `claimed_at` | DATETIME (s pásmem); NULL ano | Čas převzetí párovacího kódu přihlášeným uživatelem. | Bez deklarovaného defaultu/onupdate. |
| `expires_at` | DATETIME (s pásmem); NULL ne | Okamžik expirace. Přesnou nerovnost a možnost null určuje konkrétní služba a kontrakt. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `note` | VARCHAR(120); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |

### Omezení a vazby

- `Index('ix_garmin_pair_codes_code_hash', 'code_hash', unique=True)`.
- `Index('ix_garmin_pair_codes_expires_at', 'expires_at')`.
- `Index('ix_garmin_pair_codes_device_id', 'device_id')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-oauth-states"></a>
## Krátkodobý stav OAuth — `oauth_states`

Hash state propojuje návrat od poskytovatele s uživatelem a expirací. Jde o bezpečnostní stav autorizačního toku, nikoli OAuth přístupový token ani oprávnění získávat zdravotní data bez dalších podmínek. DB uložení přežije restart procesu; platnost a spotřebování řídí služba. Export jej vynechává, výmaz účtu odstraní.

Zdroj: `backend/models/oauth_state.py::OAuthState`. ID: `DB-oauth_states`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `state_hash` | VARCHAR(64); NULL ne | Hash hodnoty OAuth state pro kontrolu návratového autorizačního toku. | Bez deklarovaného defaultu/onupdate. |
| `provider` | VARCHAR(32); NULL ne | Název poskytovatele, ke kterému OAuth state patří. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `expires_at` | DATETIME (s pásmem); NULL ne | Okamžik expirace. Přesnou nerovnost a možnost null určuje konkrétní služba a kontrakt. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ix_oauth_states_state_hash', 'state_hash', unique=True)`.
- `Index('ix_oauth_states_expires_at', 'expires_at')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-password-reset-tokens"></a>
## Jednorázová obnova hesla — `password_reset_tokens`

Hash náhodného tokenu, expirace a used určují použitelnost resetu. Výchozí created_at vzniká Python callbackem, ne serverovým SQL defaultem. FK na users nemá ON DELETE CASCADE, proto se tokeny explicitně mažou před účtem. Existence řádku není potvrzením odeslaného e-mailu; request jej potvrzuje před voláním e-mailové cesty. Podrobné větve a souběh jsou v API autentizace.

Zdroj: `backend/models/password_reset_token.py::PasswordResetToken`. ID: `DB-password_reset_tokens`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `výchozí FK chování`. | Bez deklarovaného defaultu/onupdate. |
| `token` | VARCHAR(128); NULL ne | Hash resetovacího tokenu podle současné služby. | Bez deklarovaného defaultu/onupdate. |
| `expires_at` | DATETIME (s pásmem); NULL ne | Okamžik expirace. Přesnou nerovnost a možnost null určuje konkrétní služba a kontrakt. | Bez deklarovaného defaultu/onupdate. |
| `used` | BOOLEAN; NULL ne | Příznak spotřebování resetu. | Python: False |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | Python: callable |

### Omezení a vazby

Model nemá samostatný blok `__table_args__`. PK, FK a omezení deklarovaná přímo na sloupcích nadále platí.

Přímo na sloupcích: `token`: unique=True, index=True.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-refresh-tokens"></a>
## Obnovení přihlášení — `refresh_tokens`

Řádky více relací jednoho účtu. Přes název token ukládá současná zapisující cesta hash, zatímco klient drží tajemství v cookie. Exspirace a is_revoked řídí možnost získat nový access token. Odvolání neodvolává již vydaný access JWT. Osobní export tyto řádky vynechává, úplný výmaz je maže.

Zdroj: `backend/models/refresh_token.py::RefreshToken`. ID: `DB-refresh_tokens`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `token` | VARCHAR(512); NULL ne | Hash obnovovacího tokenu podle současné služby, nikoli tajemství vracené klientovi. | Bez deklarovaného defaultu/onupdate. |
| `expires_at` | DATETIME (s pásmem); NULL ne | Okamžik expirace. Přesnou nerovnost a možnost null určuje konkrétní služba a kontrakt. | Bez deklarovaného defaultu/onupdate. |
| `is_revoked` | BOOLEAN; NULL ne | Zda byl bezpečnostní token odvolán; má jiný účinek než expirace access JWT. | Python: False |
| `ip_address` | VARCHAR(45); NULL ano | Zaznamenaná síťová adresa požadavku podle serverové cesty a proxy. | Bez deklarovaného defaultu/onupdate. |
| `user_agent` | VARCHAR(500); NULL ano | Zaznamenaný klientský User-Agent, nikoli ověřená identita člověka. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |

### Omezení a vazby

- `Index('ix_refresh_tokens_user_id', 'user_id')`.
- `Index('ix_refresh_tokens_token', 'token')`.

Přímo na sloupcích: `token`: unique=True.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-study-invites"></a>
## Studijní pozvánky — `study_invites`

Globální zásoba hashů registračních kódů se stavem použití. created_by a used_by_user_id jsou obyčejná celá čísla bez FK; odstranění účtu je automaticky nenuluje. Null expires_at znamená kód bez časové expirace podle příslušné služby. Unikátní hash zabraňuje duplicitnímu řádku, sám však nezajišťuje atomické spotřebování kódu dvěma žádostmi.

Zdroj: `backend/models/study_invite.py::StudyInvite`. ID: `DB-study_invites`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `code_hash` | VARCHAR(64); NULL ne | Hash tajného pozvánkového/párovacího kódu; algoritmus určuje příslušná služba. | Bez deklarovaného defaultu/onupdate. |
| `note` | VARCHAR(120); NULL ano | Volitelná textová poznámka. Omezení délky je součástí struktury a příslušného API. | Bez deklarovaného defaultu/onupdate. |
| `created_by` | INTEGER; NULL ano | Číselná identita tvůrce/příjemce pozvánky; tato pole nemají FK na users. | Bez deklarovaného defaultu/onupdate. |
| `used_by_user_id` | INTEGER; NULL ano | Číselná identita tvůrce/příjemce pozvánky; tato pole nemají FK na users. | Bez deklarovaného defaultu/onupdate. |
| `used_at` | DATETIME (s pásmem); NULL ano | Okamžik spotřebování pozvánky. | Bez deklarovaného defaultu/onupdate. |
| `expires_at` | DATETIME (s pásmem); NULL ano | Okamžik expirace. Přesnou nerovnost a možnost null určuje konkrétní služba a kontrakt. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_study_invites_code_hash', 'code_hash', unique=True)`.

Odkazy na jiné tabulky: žádné deklarované FK.

Odkazují sem: žádné deklarované FK.

<a id="db-user-app-settings"></a>
## Záloha nastavení telefonu — `user_app_settings`

Jeden JSONB objekt nastavení na účet. Sloupce neurčují, které klíče lze přijmout: tuto smlouvu a slučování určuje API a mobil. Přítomnost zálohy neznamená, že Android již povolil systémová oprávnění nebo že všechny lokální přepínače jsou právě aktivní. Změna serverového objektu a obnovení do telefonu jsou různé kroky.

Zdroj: `backend/models/user_app_settings.py::UserAppSettings`. ID: `DB-user_app_settings`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `settings` | JSONB; NULL ne | JSONB povolených zálohovaných nastavení telefonu; klíče a slučování určuje API. | SQL: {} |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_user_app_settings_user_id', 'user_id', unique=True)`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-user-profiles"></a>
## Profil a osobní parametry — `user_profiles`

Nejvýše jeden profil na účet. Obsahuje tělesné a kontaktní údaje, osobní cíle, ruční ICR/ISF, pásmo a jazyk. Nejde o časovou řadu laboratorních a váhových měření. Databázové defaulty cílového pásma nejsou klinickým doporučením pro konkrétního člověka. Aktualizaci času musí zajistit zapisující cesta: updated_at zde nemá ORM onupdate. Výklad parametrů navazuje na uživatelský profil, ISF a statistiky.

Zdroj: `backend/models/user_profile.py::UserProfile`. ID: `DB-user_profiles`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `user_id` | INTEGER; NULL ne | Vlastník účtu podle uvedeného FK; povinnost a chování při výmazu uvádí struktura. Vazba: `users.id`; při DELETE `CASCADE`. | Bez deklarovaného defaultu/onupdate. |
| `weight_kg` | FLOAT; NULL ano | Aktuální hmotnost v kg a výška v cm v profilu; není časová řada všech měření. | Bez deklarovaného defaultu/onupdate. |
| `height_cm` | FLOAT; NULL ano | Aktuální hmotnost v kg a výška v cm v profilu; není časová řada všech měření. | Bez deklarovaného defaultu/onupdate. |
| `birth_date` | DATE; NULL ano | Datum narození a začátku diabetu podle zadání uživatele. | Bez deklarovaného defaultu/onupdate. |
| `diabetes_onset_date` | DATE; NULL ano | Datum narození a začátku diabetu podle zadání uživatele. | Bez deklarovaného defaultu/onupdate. |
| `target_low` | FLOAT; NULL ano | Osobní dolní/horní glykemický cíl v mmol/l; statistiky se mohou zároveň řídit standardním pásmem. | SQL: 3.9 |
| `target_high` | FLOAT; NULL ano | Osobní dolní/horní glykemický cíl v mmol/l; statistiky se mohou zároveň řídit standardním pásmem. | SQL: 10.0 |
| `lab_hba1c` | FLOAT; NULL ano | Profilová laboratorní hodnota HbA1c v %, odlišná od GMI ze senzoru. | Bez deklarovaného defaultu/onupdate. |
| `lab_hba1c_date` | DATE; NULL ano | Datum, ke kterému se vztahuje profilová hodnota HbA1c. | Bez deklarovaného defaultu/onupdate. |
| `icr` | FLOAT; NULL ano | Ruční poměr sacharidů v g na 1 U inzulinu. | Bez deklarovaného defaultu/onupdate. |
| `target_postmeal` | FLOAT; NULL ano | Korekční cíl v mmol/L s historickým názvem target_postmeal; používá se také mimo jídlo, nikoli pouze jako cíl po jídle. | Bez deklarovaného defaultu/onupdate. |
| `isf_manual` | FLOAT; NULL ano | Ruční citlivost v mmol/l/U; výběr proti odhadu určuje algoritmus ISF. | Bez deklarovaného defaultu/onupdate. |
| `eating_window_start` | FLOAT; NULL ano | Začátek/konec zadaného jídelního okna jako desetinná místní hodina 0–24. | Bez deklarovaného defaultu/onupdate. |
| `eating_window_end` | FLOAT; NULL ano | Začátek/konec zadaného jídelního okna jako desetinná místní hodina 0–24. | Bez deklarovaného defaultu/onupdate. |
| `post_meal_threshold` | FLOAT; NULL ano | Práh kontroly glykémie po jídle v mmol/l; není totožný se všemi obecnými alarmovými prahy. | SQL: 10.0 |
| `data_source_preferences` | JSONB; NULL ano | JSONB preference zdrojů pro jednotlivé údaje; není přihlašovací konfigurace poskytovatelů. | SQL: {} |
| `next_appointment_at` | DATETIME (s pásmem); NULL ano | Čas příští zadané kontroly u lékaře. | Bez deklarovaného defaultu/onupdate. |
| `timezone` | VARCHAR(64); NULL ano | IANA identifikátor časového pásma profilu, pokud je uložen; validaci/fallback určuje čtecí služba. | Bez deklarovaného defaultu/onupdate. |
| `locale` | VARCHAR(10); NULL ano | Kód jazyka/locale záznamu; odlište od časového pásma a skutečně zobrazeného jazyka shown_locale. | Bez deklarovaného defaultu/onupdate. |
| `first_name` | VARCHAR(100); NULL ano | Kontaktní údaje profilu. Nejsou veřejným identifikátorem uživatele. | Bez deklarovaného defaultu/onupdate. |
| `last_name` | VARCHAR(100); NULL ano | Kontaktní údaje profilu. Nejsou veřejným identifikátorem uživatele. | Bez deklarovaného defaultu/onupdate. |
| `address` | VARCHAR(255); NULL ano | Kontaktní údaje profilu. Nejsou veřejným identifikátorem uživatele. | Bez deklarovaného defaultu/onupdate. |
| `carbs_max_g` | INTEGER; NULL ano | Uživatelský horní limit sacharidů v g pro validaci příslušného zadání, nikoli doporučený denní příjem. | SQL: 500 |
| `sex` | VARCHAR(16); NULL ano | Dobrovolné pohlaví; vstup API dovoluje female/male/other/undisclosed, model sám nemá enum kontrolu. | Bez deklarovaného defaultu/onupdate. |
| `pregnancy_status` | VARCHAR(16); NULL ano | Dobrovolný stav těhotenství; API dovoluje pregnant/not_pregnant/undisclosed. Výzkumné předání má vlastní cycle bránu. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now() |

Doplnění sex/pregnancy_status je současná zdrojová deklarace migrace 0106, bez nově provedené DB migrace. [Vstupní validace a vztah k darování](../profil-demografie-a-validace.md) jsou samostatné vrstvy.

### Omezení a vazby

- `UniqueConstraint('user_id', name='uq_user_profiles_user_id')`.

Odkazy na jiné tabulky: [users](ucet.md#db-users).

Odkazují sem: žádné deklarované FK.

<a id="db-users"></a>
## Účet a role — `users`

Jeden účet určuje vlastníka osobních dat. E-mail a uživatelské jméno jsou samostatně unikátní; hash hesla slouží přihlášení, is_active dostupnosti účtu a is_admin správcovské roli. email_verified je evidenční příznak, nikoli zde doložená automatická brána všech endpointů. created_via zachycuje původ účtu. Vytvoření účtu doplňuje profil a výchozí nastavení; fyzický výmaz řídí služba dat subjektu, ne samotný model.

Zdroj: `backend/models/user.py::User`. ID: `DB-users`.

### Pole

| Pole | Typ; null | Význam | Default; změna |
|---|---|---|---|
| `id` | INTEGER; NULL ne; PK | Vnitřní primární identifikátor řádku. Není klientský idempotentní klíč. | Bez deklarovaného defaultu/onupdate. |
| `email` | VARCHAR(255); NULL ne | Přihlašovací e-mail a uživatelské jméno; každý je v users samostatně unikátní. | Bez deklarovaného defaultu/onupdate. |
| `username` | VARCHAR(100); NULL ne | Přihlašovací e-mail a uživatelské jméno; každý je v users samostatně unikátní. | Bez deklarovaného defaultu/onupdate. |
| `hashed_password` | VARCHAR(255); NULL ne | Jednosměrný hash hesla, nikoli heslo určené k obnovení/dešifrování. | Bez deklarovaného defaultu/onupdate. |
| `is_active` | BOOLEAN; NULL ne | Příznak aktivního záznamu; není potvrzením posledního úspěšného spojení či odborné platnosti. | Python: True |
| `is_admin` | BOOLEAN; NULL ne | Správcovská role účtu kontrolovaná příslušnými dependency. | Python: False |
| `email_verified` | BOOLEAN; NULL ne | Evidenční příznak ověření e-mailu; sám neprokazuje existenci aktivní ověřovací e-mailové cesty. | Python: False |
| `created_via` | VARCHAR(20); NULL ano | Původ vytvoření účtu, například seed/self_signup/admin podle volající cesty. | Bez deklarovaného defaultu/onupdate. |
| `created_at` | DATETIME (s pásmem); NULL ne | Čas vytvoření řádku podle uvedeného Python/SQL defaultu; není automaticky čas měření. | SQL: now() |
| `updated_at` | DATETIME (s pásmem); NULL ne | Čas změny. Automatické ORM onupdate je uvedeno zvlášť; samotný název sloupce jej nezaručuje. | SQL: now(); při změně: func.now() |

### Omezení a vazby

- `Index('ix_users_email', 'email')`.
- `Index('ix_users_username', 'username')`.

Přímo na sloupcích: `email`: unique=True; `username`: unique=True.

Odkazy na jiné tabulky: žádné deklarované FK.

Odkazují sem: [app_error_log](dohled.md#db-app-error-log), [app_event_log](dohled.md#db-app-event-log), [audit_logs](dohled.md#db-audit-logs), [blood_pressure_readings](udalosti.md#db-blood-pressure-readings), [bolus_suggestions](jidlo.md#db-bolus-suggestions), [device_monitor_heartbeats](dohled.md#db-device-monitor-heartbeats), [device_tokens](ucet.md#db-device-tokens), [dexcom_connections](integrace.md#db-dexcom-connections), [garmin_activities](integrace.md#db-garmin-activities), [garmin_ciq_agg_state](integrace.md#db-garmin-ciq-agg-state), [garmin_ciq_samples](integrace.md#db-garmin-ciq-samples), [garmin_connections](integrace.md#db-garmin-connections), [garmin_daily_data](integrace.md#db-garmin-daily-data), [garmin_pair_codes](ucet.md#db-garmin-pair-codes), [garmin_realtime_readings](integrace.md#db-garmin-realtime-readings), [glucose_readings](udalosti.md#db-glucose-readings), [hba1c_readings](udalosti.md#db-hba1c-readings), [health_connect_daily](integrace.md#db-health-connect-daily), [health_connect_hr_readings](integrace.md#db-health-connect-hr-readings), [insulin_doses](udalosti.md#db-insulin-doses), [insulin_pen_subtypes](parametry.md#db-insulin-pen-subtypes), [iob_nabeh_odhady](parametry.md#db-iob-nabeh-odhady), [iob_timeline](parametry.md#db-iob-timeline), [isf_estimates](parametry.md#db-isf-estimates), [isf_korekce](parametry.md#db-isf-korekce), [lab_results](dokumenty.md#db-lab-results), [libre_connections](integrace.md#db-libre-connections), [meal_categories](jidlo.md#db-meal-categories), [meal_events](jidlo.md#db-meal-events), [meal_protocols](jidlo.md#db-meal-protocols), [meal_responses](jidlo.md#db-meal-responses), [meals](jidlo.md#db-meals), [medical_documents](dokumenty.md#db-medical-documents), [missed_bolus_events](jidlo.md#db-missed-bolus-events), [model_a_shadow_predictions](souhlasy.md#db-model-a-shadow-predictions), [notification_log](udalosti.md#db-notification-log), [oauth_states](ucet.md#db-oauth-states), [oura_daily_readiness](integrace.md#db-oura-daily-readiness), [oura_daily_sleep](integrace.md#db-oura-daily-sleep), [oura_heartrate](integrace.md#db-oura-heartrate), [oura_tokens](integrace.md#db-oura-tokens), [password_reset_tokens](ucet.md#db-password-reset-tokens), [refresh_tokens](ucet.md#db-refresh-tokens), [report_snapshots](dokumenty.md#db-report-snapshots), [report_tokens](dokumenty.md#db-report-tokens), [rescue_events](udalosti.md#db-rescue-events), [sensor_sessions](pomucky.md#db-sensor-sessions), [user_app_settings](ucet.md#db-user-app-settings), [user_consents](souhlasy.md#db-user-consents), [user_data_sources](integrace.md#db-user-data-sources), [user_iob_settings](parametry.md#db-user-iob-settings), [user_pen_configs](pomucky.md#db-user-pen-configs), [user_profiles](ucet.md#db-user-profiles), [user_rescue_items](pomucky.md#db-user-rescue-items), [user_supplies](pomucky.md#db-user-supplies), [weight_readings](udalosti.md#db-weight-readings).

