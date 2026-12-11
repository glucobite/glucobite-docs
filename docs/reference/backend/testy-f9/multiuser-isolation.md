# Celá izolace uživatelských účtů

Celý soubor od identity přes zdravotní data, integrace, hodinky, dohled, export a sync po darování a pozvánky domácnosti má 53 vlastních jednotek. Nový donation případ nenahrazuje popis předchozích útoků.

[Rozcestník této reference](README.md) · [Vývojová příručka](../../../vyvoj/testy-darovani-a-historie.md)

## Původ a způsob čtení

Celý zdroj `backend/tests/test_multiuser_isolation.py` byl přečten ve stavu SHA-256 `a19b7b2e8b8be4bcbbcd71eb3d4f25cf093a1e66fddf8ef14d46bd2919030dcf` (25. 10. 2026). Rozsahy níže odpovídají HEAD `069fd592f`, SHA-256 `b4243ecd0385df5c8f1302272b2428ca3000f4e2f7ecea82dbee5bd13d251553` (12. 11. 2026): dřívější těla jsou textově shodná, jen posunutá. Přibyl test pozvánek domácnosti a dvě mapy routerů mají nové položky `household` a `server_update`. Jediná pasivní inventura byla převzata z již úspěšného výstupu; nový parser se neopakoval. Žádný zde popsaný test ani aplikační import nebyl vykonán.

Ve zdroji je 53 vlastních definic a 9 doplňkových module deklarací. Doplňkové konstanty se nepřičítají k počtu funkcí.

Testy používají společnou testovou DB, ASGI požadavky a místní autouse vypnutí limiteru a vyčištění cache. Připojení integrací jsou dummy testové řádky, nikoli skutečný login. Souborová klasifikace routerů a ruční anonymní sweep nejsou úplná route introspekce.

## Přehled definic

- [user_a](#symbol-symbol-06c79b2efd873d77) — Připraví samostatného uživatele A pro izolační útoky.
- [user_b](#symbol-symbol-805d7968e2ab1532) — Připraví samostatného uživatele B pro izolační útoky.
- [_login](#symbol-symbol-b064e0e0827f05cb) — Získá běžný uživatelský JWT pro izolační požadavky.
- [test_me_identity_isolation](#symbol-symbol-2346fef4d58a3378) — Ověří rozdílné identity A a B na auth/me.
- [test_me_injection_user_id_query_ignored](#symbol-symbol-e0d65632af0ffd8f) — Odmítne přesměrování identity přes query user_id.
- [test_me_injection_user_id_body_ignored](#symbol-symbol-e73029cc7780e42b) — Odmítne podvrženou identitu v těle GET.
- [test_unauthenticated_me_blocked](#symbol-symbol-bb9b221ad5e29f62) — Drží identitu za autentizací.
- [_routers_on_disk](#symbol-symbol-d9087a04eacded3a) — Dá registru routerů nezávislý seznam existujících modulů.
- [test_every_router_is_classified](#symbol-symbol-9990135aafba9525) — Porovná tři kategorie pokrytí s moduly routerů na disku.
- [test_mapped_isolation_tests_really_exist](#symbol-symbol-6c63cdf4e2d48d8d) — Zabrání mapě pokrytí odkazovat na chybějící funkci.
- [test_no_router_is_classified_twice](#symbol-symbol-82cbae9c889bf1b3) — Odhalí překryv kategorie bez dat s pokrytými nebo pending routery.
- [_reset_rate_limit](#symbol-symbol-bdb5953ecfd55492) — Oddělí izolační testy od procesního rate limitu.
- [_reset_window_stats_cache](#symbol-symbol-9e6378192dcf26cb) — Zamezí přenosu výsledku statistické cache mezi případy.
- [test_glucose_isolation](#symbol-symbol-9482bd77d5882297) — Oddělí seznam ručně vložených glykémií A od B.
- [test_meal_events_isolation_and_idor](#symbol-symbol-433789438753db8c) — Oddělí jídelní událost a její detail.
- [test_profile_isolation](#symbol-symbol-b1446a7537787c4d) — Zamezí převzetí tělesné hmotnosti z cizího profilu.
- [test_insulin_dose_isolation_and_idor](#symbol-symbol-d11812481f63bb6f) — Oddělí dávky inzulinu a cizí úpravu.
- [test_labs_result_isolation_and_idor](#symbol-symbol-53240b2d3a0facba) — Oddělí laboratorní výsledek a jeho úpravu.
- [test_supplies_isolation_and_idor](#symbol-symbol-bae46a0e51631782) — Nedovolí B číst ani spotřebovat zásobu A.
- [test_notifications_log_isolation](#symbol-symbol-71441a9eaae62043) — Oddělí log oznámení od jiného účtu.
- [test_pens_subtype_isolation_independent](#symbol-symbol-696bc40b2d990937) — Prověřuje nezávislé mapování stejného insulin_name na různé podtypy u dvou účtů.
- [test_cgm_status_scoped_and_fail_closed](#symbol-symbol-0b77b3be2eb70fb3) — Oddělí souhrnný stav cloudových CGM účtů.
- [test_meals_catalog_isolation_and_idor](#symbol-symbol-a89caa5242977e64) — Oddělí vlastní katalogové jídlo a jeho detail.
- [test_consents_isolation](#symbol-symbol-351d14ea56f662a4) — Oddělí udělení a čtení souhlasu včetně podvrženého user_id.
- [test_app_events_isolation](#symbol-symbol-0ecbc3006eca5b44) — Oddělí diagnostické app events mezi účty.
- [test_garmin_isolation](#symbol-symbol-2353312a7ae1924e) — Oddělí stav a data Garmin integrace.
- [test_oura_isolation](#symbol-symbol-a87e95f736c54b73) — Oddělí stav Oura integrace.
- [test_data_sources_isolation](#symbol-symbol-ee3069368182363e) — Oddělí volbu používaného zdroje dat.
- [test_dexcom_connection_leak](#symbol-symbol-557abaeaa215f803) — Zamezí úniku existence Dexcom připojení A do B.
- [test_libre_connection_leak](#symbol-symbol-bf0c143abb3e9bce) — Zamezí úniku existence Libre připojení A do B.
- [user_admin](#symbol-symbol-49888228dcfb64ea) — Připraví administrátora pro pozitivní kontrolu dohledové autorizace.
- [_cgm_row](#symbol-symbol-b42fcf29796fa22a) — Vloží čerstvý senzorový vzorek, který může projít arbitráží pro hodinky a statistiky.
- [_pair_watch](#symbol-symbol-73540efa55fdb158) — Získá device token přes celou serverovou testovou párovací cestu.
- [test_garmin_ciq_current_is_scoped_to_the_paired_account](#symbol-symbol-be3f620eef7f89a8) — Přiváže current glykémii k účtu, kterému patří device token.
- [test_garmin_ciq_batch_writes_under_token_owner_not_body_device_id](#symbol-symbol-a713047c07d4a5b8) — Určí vlastníka watch batch podle tokenu i při podvrženém device_id.
- [test_device_token_is_refused_on_user_endpoints](#symbol-symbol-b2068a34d1abe495) — Omezí device token na jeho vlastní účel.
- [test_garmin_ciq_unpair_kills_only_its_own_token](#symbol-symbol-f6973c487d3b1cf0) — Odvolá jedno zařízení bez odpojení druhého.
- [test_garmin_ciq_pair_poll_refuses_a_foreign_watch](#symbol-symbol-55c97addaabc6995) — Chrání vyzvednutí párovacího tokenu před cizím device_id.
- [test_supervision_is_closed_to_a_regular_user](#symbol-symbol-665fce3b4871dc6e) — Zkouší kombinace uživatelské a servisní autorizace dohledu.
- [test_patients_ops_leaks_no_health_data_to_a_regular_user](#symbol-symbol-ef33c564f7509aca) — Nedovolí běžnému B číst pacientský provozní přehled.
- [test_statistics_isolation](#symbol-symbol-016bdd0de5f1ad4d) — Oddělí senzorovou statistiku A od prázdného B.
- [test_report_exports_are_isolated](#symbol-symbol-60a21b14dc1c162c) — Oddělí CSV reporty a odmítne query podvržení user_id.
- [test_report_token_revoke_idor](#symbol-symbol-97a2224fabd9a6ec) — Nedovolí B odvolat sdílecí token A.
- [test_data_export_isolation_and_injection](#symbol-symbol-9cf61a049ff581c9) — Přiváže export osobních dat k tokenu B navzdory podvrženému ID A.
- [test_account_deactivate_hits_only_the_caller](#symbol-symbol-f8d902002092b06d) — Podvržené body user_id nesmí deaktivovat jiný účet.
- [test_account_delete_cannot_be_aimed_at_another_user](#symbol-symbol-115dc75ff816b2ef) — Chrání cílový účet před dvěma odmítnutými pokusy o smazání.
- [test_sync_change_feed_v2_isolation](#symbol-symbol-c5a28be8ccd268c1) — Oddělí v2 delta synchronizaci i při cizím cursoru.
- [test_sync_pull_v1_isolation](#symbol-symbol-c510806fb6af2db4) — Oddělí starší v1 synchronizaci.
- [test_simple_crud_routers_isolation_sweep](#symbol-symbol-2d75d4f8cfb723b8) — Zkouší A/B izolaci menších CRUD routerů jedním společným tokem.
- [test_every_user_data_endpoint_is_fail_closed](#symbol-symbol-40b15b32e781432e) — Plošně hlídá vybrané uživatelské cesty bez JWT.
- [test_donation_isolace_dvou_uzivatelu_2026_10_23](#symbol-symbol-52603a4d94f6330f) — Oddělí seznam, náhled, download a delete F9 balíčku od cizího účtu.
- [test_donation_isolace_dvou_uzivatelu_2026_10_23._h](#symbol-symbol-aa6f820d02770994) — Lokálně přihlásí účet v závěrečném F9 A/B případu.
- [test_household_pozvanky_jen_spravce_2026_10_28](#symbol-symbol-8990750e6c469db2) — Ověří, že pozvánky domácnosti smí vytvořit, vidět a zrušit jen správce serveru, nikoli běžný člen.

## Deklarace a nastavení modulu

### _PW

Řádky 22–22; FIELD-F9-TEST-024. Typ: str testového hesla.

```python
_PW = "IzolaceTest123!"
```

**Hodnota a původ:** Pevná veřejná fixture IzolaceTest123!

**Úloha:** Hash fixtures user_a/b/admin a helper _login.

**Meze:** Závěrečný F9 test používá jiné lokální heslo; nejde o skutečné credentials.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _ROUTERS_DIR

Řádky 126–126; FIELD-F9-TEST-025. Typ: Path.

```python
_ROUTERS_DIR = Path(__file__).resolve().parents[1] / "routers"
```

**Hodnota a původ:** backend/routers

**Úloha:** Souborový klasifikátor glob *.py bez podtržítkových modulů.

**Meze:** Nezahrnuje automaticky vnořené balíky ani registraci jednotlivých HTTP metod.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _ROUTER_ISOLATION_TESTS

Řádky 138–198; FIELD-F9-TEST-026. Typ: dict router→list jmen testů.

```python
_ROUTER_ISOLATION_TESTS = {
    "auth": [
        "test_me_identity_isolation",
        "test_me_injection_user_id_query_ignored",
        "test_me_injection_user_id_body_ignored",
        "test_unauthenticated_me_blocked",
        "test_device_token_is_refused_on_user_endpoints",
    ],
    "glucose": ["test_glucose_isolation"],
    "insulin": ["test_insulin_dose_isolation_and_idor"],
    "meals": ["test_meals_catalog_isolation_and_idor"],
    "meal_events": ["test_meal_events_isolation_and_idor"],
    "consents": ["test_consents_isolation"],
    "profile": ["test_profile_isolation"],
    "labs": ["test_labs_result_isolation_and_idor"],
    "supplies": ["test_supplies_isolation_and_idor"],
    "notifications": ["test_notifications_log_isolation"],
    "app_events": ["test_app_events_isolation"],
    "pens": ["test_pens_subtype_isolation_independent"],
    "dexcom": ["test_cgm_status_scoped_and_fail_closed", "test_dexcom_connection_leak"],
    "libre": ["test_cgm_status_scoped_and_fail_closed", "test_libre_connection_leak"],
    "garmin": ["test_garmin_isolation"],
    "oura": ["test_oura_isolation"],
    # ── vlna 3 (2026-09-02) ──────────────────────────────────────────────
    "garmin_ciq": [
        "test_garmin_ciq_current_is_scoped_to_the_paired_account",
        "test_garmin_ciq_batch_writes_under_token_owner_not_body_device_id",
        "test_device_token_is_refused_on_user_endpoints",
        "test_garmin_ciq_unpair_kills_only_its_own_token",
        "test_garmin_ciq_pair_poll_refuses_a_foreign_watch",
    ],
    "admin_dashboard": [
        "test_supervision_is_closed_to_a_regular_user",
        "test_patients_ops_leaks_no_health_data_to_a_regular_user",
    ],
    "statistics": ["test_statistics_isolation"],
    "export_report": [
        "test_report_exports_are_isolated",
        "test_report_token_revoke_idor",
    ],
    "data_subject": [
        "test_data_export_isolation_and_injection",
        "test_account_deactivate_hits_only_the_caller",
        "test_account_delete_cannot_be_aimed_at_another_user",
    ],
    "sync": ["test_sync_change_feed_v2_isolation", "test_sync_pull_v1_isolation"],
    # ── vlna 4 (2026-09-09, wearables „co používám") ─────────────────────
    # 🪤 Mapa MUSÍ ukazovat na funkci v TOMHLE modulu (hlídá to
    # `test_mapped_isolation_tests_really_exist`). Odkaz do jiného souboru
    # tady jednou byl a bránu ⛔ shodil — ⭐ a měl, protože „pokrytí" doložené
    # testem, který si tenhle modul neumí ověřit, není doložené pokrytí.
    "data_sources": ["test_data_sources_isolation"],
    "blood_pressure": ["test_simple_crud_routers_isolation_sweep"],
    "health_readings": ["test_simple_crud_routers_isolation_sweep"],
    "app_settings": ["test_simple_crud_routers_isolation_sweep"],
    "meal_categories": ["test_simple_crud_routers_isolation_sweep"],
    # ── F9 darování dat (23. 10. 2026) ───────────────────────────────────
    "donation": ["test_donation_isolace_dvou_uzivatelu_2026_10_23"],
    # ── ⭐ VV-R1 B pozvánky domácnosti (28. 10. 2026) ─────────────────────
    "household": ["test_household_pozvanky_jen_spravce_2026_10_28"],
}
```

**Hodnota a původ:** 29 routerových jmen včetně donation a household (pozvánky domácnosti VV-R1 B)

**Úloha:** Mapuje odpovědnost A/B útoků; test hlídá callable existenci každého názvu.

**Meze:** Počet mapovaných jmen není počet skutečně úspěšných testů ani úplné pokrytí všech endpointů.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _ROUTERS_NO_USER_DATA

Řádky 201–213; FIELD-F9-TEST-027. Typ: dict router→odůvodnění.

```python
_ROUTERS_NO_USER_DATA = {
    "foods": "globální veřejný katalog potravin (PublicFood nemá user_id), čtení bez auth záměrně",
    "version_info": "vrací jen konstanty z .env (force-update), žádný dotaz do DB",
    # ⭐ U14 / E6 (18. 10. 2026): kontakt pro Nastavení → Kontakt.
    "app_kontakt": "vrací jen SUPPORT_CONTACT_EMAIL z konfigurace serveru (pro všechny stejný), žádný dotaz do DB; auth jen get_current_user",
    # ⭐ P3 RUN9b (10. 11. 2026): vyšla nová verze serveru (stav z paměti procesu).
    "server_update": "vrací jen stav kontroly veřejného seznamu vydání (pro všechny stejný, z paměti procesu), žádný dotaz do DB; auth jen get_current_user",
    "password_reset": "identita se odvozuje z hashe tokenu, ne z requestu; enumerace potlačená",
    "crash_report": "nic z DB nečte; identita volitelná (consent), payload se jen sanitizuje",
    "model_shadow": "interní, X-API-Key + natvrdo SHADOW_USER_ID — z requestu se identita vzít nedá",
    "report_html": "capability URL /report/{token}: token_hash + expirace + revokace, fail-closed 404",
    "monitor_heartbeat": "jen zápis heartbeatu pod current_user.id, nic nečte zpět",
}
```

**Hodnota a původ:** Devět explicitních výjimek včetně server_update (stav kontroly nové verze serveru z paměti procesu)

**Úloha:** Druhá kategorie klasifikace souborů routerů.

**Meze:** Název kategorie není ověření všech vedlejších zápisů či právních titulů těchto cest.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _ROUTERS_PENDING_FULL_ATTACK

Řádky 218–231; FIELD-F9-TEST-028. Typ: dict router→přiznaná mez.

```python
_ROUTERS_PENDING_FULL_ATTACK = {
    "alerts": "GET /alerts/proactive — scoped čtením kódu, plný A/B test chybí",
    "app_errors": "diagnostika chyb (opt-in); repo `summary(user_id=None)` je fail-open default",
    "bolus_calculator": "/meal-history/{meal_id} + /suggest — scoped čtením kódu",
    "export": "GET /export/meal-events za feature flagem enable_export",
    "health_connect": "/health-connect/daily/{date} — scoped čtením kódu",
    "iob": "/iob/timeline + /recalculate — scoped čtením kódu",
    "meal_events_since": "GET /meal-events/since — delta feed, scoped čtením kódu",
    "pen_configs": "/pens/configs/{pen_id} — scoped čtením kódu",
    "post_meal_alerts": "/post-meal-alerts/{meal_event_id}/seen — scoped čtením kódu",
    "rescue": "léčba hypo — /rescue/list, /rescue/items, /rescue/{id}",
    "sensor_sessions": "/sensors/sessions/{client_session_id}",
    "wearables": "GET /wearables/daily — agregace z Garmin/Oura",
}
```

**Hodnota a původ:** Dvanáct modulů čeká na plný A/B útok

**Úloha:** Klasifikátor a nepřekročitelný současný strop pending.

**Meze:** Přítomný fail-closed sweep nenahrazuje chybějící plný A/B test.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _MAX_PENDING

Řádky 234–234; FIELD-F9-TEST-029. Typ: int limit.

```python
_MAX_PENDING = 12
```

**Hodnota a původ:** 12

**Úloha:** test_every_router_is_classified odmítá větší pending množinu.

**Meze:** Limit nemění produkt; nulový růst není důkaz úplného pokrytí.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _SVC_KEY

Řádky 697–697; FIELD-F9-TEST-030. Typ: str testového servisního klíče.

```python
_SVC_KEY = "test-k2-dashboard-service-key-9f2a"
```

**Hodnota a původ:** Pevný test-k2-dashboard-service-key-9f2a

**Úloha:** Dohledové požadavky při testové změně settings.

**Meze:** Není přečtený ani skutečný provozní API klíč.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _SUPERVISION_PATHS

Řádky 948–960; FIELD-F9-TEST-031. Typ: tuple deseti URL.

```python
_SUPERVISION_PATHS = (
    "/api/internal/admin-dashboard/v1/overview",
    "/api/internal/admin-dashboard/v1/system",
    "/api/internal/admin-dashboard/v1/system/ingest-health",
    "/api/internal/admin-dashboard/v1/accounts-consents",
    "/api/internal/admin-dashboard/v1/study/summary",
    "/api/internal/admin-dashboard/v1/patients/ops",
    "/api/internal/admin-dashboard/v1/errors/top",
    "/api/internal/admin-dashboard/v1/model-a/status",
    "/api/internal/admin-dashboard/v1/history/accounts",
    # U7-7 (15. 10. 2026): stránka dohledu „Potraviny: co lidé nenajdou".
    "/api/internal/admin-dashboard/v1/foods/not-found",
)
```

**Hodnota a původ:** Přesné endpointy overview až foods/not-found

**Úloha:** Autorizace dohledového sweepu.

**Meze:** Pozitivní admin větev zakazuje jen 401/403; tento seznam sám nedokládá správný obsah.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

### _READ_PATHS_REQUIRING_AUTH

Řádky 1328–1374; FIELD-F9-TEST-032. Typ: tuple 45 URL.

```python
_READ_PATHS_REQUIRING_AUTH = (
    "/api/v1/auth/me",
    "/api/v1/glucose/readings/",
    "/api/v1/insulin/doses/",
    "/api/v1/meal-events/",
    "/api/v1/meal-events/since",
    "/api/v1/meals/",
    "/api/v1/meal-categories/",
    "/api/v1/profile",
    "/api/v1/labs/results",
    "/api/v1/supplies",
    "/api/v1/notifications/log",
    "/api/v1/app-events",
    "/api/v1/app-settings",
    "/api/v1/app-errors/summary",
    "/api/v1/alerts/proactive",
    "/api/v1/iob/timeline",
    "/api/v1/rescue/list",
    "/api/v1/rescue/items",
    "/api/v1/sensors/sessions",
    "/api/v1/pens/subtypes",
    "/api/v1/pens/configs",
    "/api/v1/post-meal-alerts/pending",
    "/api/v1/wearables/daily",
    "/api/v1/health-connect/daily",
    "/api/v1/blood-pressure/",
    "/api/v1/hba1c/",
    "/api/v1/weight/",
    "/api/v1/consents",
    "/api/v1/statistics/cgm-stats",
    "/api/v1/statistics/hypo-risk",
    "/api/v1/export/csv/cgm",
    "/api/v1/export/csv/insulin",
    "/api/v1/export/agp-data",
    "/api/v1/export/report-data",
    "/api/v1/data/export?format=json",
    "/api/v1/sync/pull/",
    "/api/v1/sync/pull/v2",
    "/api/v1/garmin/status",
    "/api/v1/garmin/daily-data",
    "/api/v1/garmin-ciq/latest",
    "/api/v1/garmin-ciq/history",
    "/api/v1/garmin-ciq/current",
    "/api/v1/oura/status",
    "/api/v1/dexcom/status",
    "/api/v1/libre/status",
)
```

**Hodnota a původ:** Ručně vyjmenované GET cesty

**Úloha:** Parametrizovaný anonymní fail-closed test očekává 401/403.

**Meze:** Seznam se negeneruje z route table; nechrání automaticky každý nový endpoint.

Zdrojová module deklarace; žádná změna během dokumentování. Případné mutace v testu jsou popsané u jeho karty.

## Jednotlivé definice

<a id="symbol-06c79b2efd873d77"></a>
<a id="symbol-symbol-06c79b2efd873d77"></a>

### user_a

`SYMBOL-06c79b2efd873d77` · řádky 46–53 · zachované původní raw ID.

```python
async def user_a(db) -> User:
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest_asyncio.fixture
```

**Účel:** Připraví samostatného uživatele A pro izolační útoky.

**Vstupy a předpoklady:** Asynchronní testová session db a pevné testové heslo _PW.

**Výstup:** ORM User po flush s přiděleným ID; e-mail user_a@glucobite.local.

**Postup a rozhodování:** Zahashuje heslo, vytvoří aktivního uživatele iso_user_a s is_admin=False, přidá a flushne.

**Vedlejší účinky:** Zapisuje do testové transakce. Není skutečná registrace ani účet v provozu.

**Chyby a meze:** Chyby hashování, integrity a DB se propustí.

**Volající a návaznosti:** Pytest podle fixture parametrů izolačních testů.

**Životní cyklus:** Jedna testová fixture; transaction rollback a úklid se řídí db z conftest, nikoli vlastním close.

Otisk přesného uloženého zdrojového segmentu: `df38db943e4840471e54478c1931b97f9c93b2f38726f6aee61bcf2330985fe0`.

<a id="symbol-805d7968e2ab1532"></a>
<a id="symbol-symbol-805d7968e2ab1532"></a>

### user_b

`SYMBOL-805d7968e2ab1532` · řádky 57–64 · zachované původní raw ID.

```python
async def user_b(db) -> User:
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest_asyncio.fixture
```

**Účel:** Připraví samostatného uživatele B pro izolační útoky.

**Vstupy a předpoklady:** Asynchronní testová session db a pevné testové heslo _PW.

**Výstup:** ORM User po flush s přiděleným ID; e-mail user_b@glucobite.local.

**Postup a rozhodování:** Zahashuje heslo, vytvoří aktivního uživatele iso_user_b s is_admin=False, přidá a flushne.

**Vedlejší účinky:** Zapisuje do testové transakce. Není skutečná registrace ani účet v provozu.

**Chyby a meze:** Chyby hashování, integrity a DB se propustí.

**Volající a návaznosti:** Pytest podle fixture parametrů izolačních testů.

**Životní cyklus:** Jedna testová fixture; transaction rollback a úklid se řídí db z conftest, nikoli vlastním close.

Otisk přesného uloženého zdrojového segmentu: `42dae4812c7f284b9d83305315f424aced380042be32549a6f870f03c8e329f2`.

<a id="symbol-b064e0e0827f05cb"></a>
<a id="symbol-symbol-b064e0e0827f05cb"></a>

### _login

`SYMBOL-b064e0e0827f05cb` · řádky 67–70 · zachované původní raw ID.

```python
async def _login(client, email: str) -> dict:
```

**Účel:** Získá běžný uživatelský JWT pro izolační požadavky.

**Vstupy a předpoklady:** ASGI client a email; heslo _PW.

**Výstup:** Slovník Authorization: Bearer access_token.

**Postup a rozhodování:** POST auth/login, assert status 200, vyzvednutí access_token z JSON.

**Vedlejší účinky:** Při skutečném běhu volá testovou aplikaci a může měnit její stav přihlášení.

**Chyby a meze:** AssertionError při neúspěchu; JSON/KeyError při chybějícím tokenu.

**Volající a návaznosti:** Většina asynchronních testů tohoto modulu; F9 závěrečný případ má vlastní _h.

**Životní cyklus:** Pomocník každého přihlášení; token je testový, nikoli přístup k cizímu serveru.

Otisk přesného uloženého zdrojového segmentu: `5193e2ad25bab3d33a333f317f84bba8b84c85a10ec46d88d9e6fc51b0c10254`.

<a id="symbol-2346fef4d58a3378"></a>
<a id="symbol-symbol-2346fef4d58a3378"></a>

### test_me_identity_isolation

`SYMBOL-2346fef4d58a3378` · řádky 74–83 · zachované původní raw ID.

```python
async def test_me_identity_isolation(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Ověří rozdílné identity A a B na auth/me.

**Vstupy a předpoklady:** Dvě fixtures uživatelů a jejich JWT.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Oba GET musí vrátit 200; každý text obsahuje vlastní e-mail a neobsahuje druhý.

**Vedlejší účinky:** Dvě přihlášení a dvě testová čtení.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Textová kontrola e-mailů neporovnává celé UserRead ani další pole.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `a42c001657b453a4a1c6cf0049feb5b331657efbfd0b403eacbdf8ef51bdbaf5`.

<a id="symbol-e0d65632af0ffd8f"></a>
<a id="symbol-symbol-e0d65632af0ffd8f"></a>

### test_me_injection_user_id_query_ignored

`SYMBOL-e0d65632af0ffd8f` · řádky 87–92 · zachované původní raw ID.

```python
async def test_me_injection_user_id_query_ignored(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Odmítne přesměrování identity přes query user_id.

**Vstupy a předpoklady:** JWT B a query ID A.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** GET auth/me?user_id=A musí vrátit 200 s e-mailem B bez e-mailu A.

**Vedlejší účinky:** Přihlášení B a testový GET.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Pokrývá jeden parametr a endpoint; není obecný fuzzing.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `0f11ab8b245bc3f0173933f1a5736d2f366593318fd878a0b0f6c7b3e86405c3`.

<a id="symbol-e73029cc7780e42b"></a>
<a id="symbol-symbol-e73029cc7780e42b"></a>

### test_me_injection_user_id_body_ignored

`SYMBOL-e73029cc7780e42b` · řádky 96–104 · zachované původní raw ID.

```python
async def test_me_injection_user_id_body_ignored(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Odmítne podvrženou identitu v těle GET.

**Vstupy a předpoklady:** JWT B a JSON user_id=A.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** client.request GET auth/me s tělem musí vrátit B a ne A.

**Vedlejší účinky:** Přihlášení a jeden ASGI požadavek s netypickým GET tělem.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neřeší chování mezilehlých proxy ani všechny parsovací varianty.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `7eafb185e7d96b7eca343dd08a7989333f86b60c376f96b45aec96742c4039ae`.

<a id="symbol-bb9b221ad5e29f62"></a>
<a id="symbol-symbol-bb9b221ad5e29f62"></a>

### test_unauthenticated_me_blocked

`SYMBOL-bb9b221ad5e29f62` · řádky 108–111 · zachované původní raw ID.

```python
async def test_unauthenticated_me_blocked(client):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Drží identitu za autentizací.

**Vstupy a předpoklady:** client bez Authorization.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** GET auth/me musí vrátit 401 nebo 403.

**Vedlejší účinky:** Testové čtení bez přihlášení.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje expiraci ani padělaný token.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `696fb4c43b8dce48f2756f4e21534c98a1ab285a8639028e8981201525c4bfd2`.

<a id="symbol-d9087a04eacded3a"></a>
<a id="symbol-symbol-d9087a04eacded3a"></a>

### _routers_on_disk

`SYMBOL-d9087a04eacded3a` · řádky 129–134 · zachované původní raw ID.

```python
def _routers_on_disk() -> set:
```

**Účel:** Dá registru routerů nezávislý seznam existujících modulů.

**Vstupy a předpoklady:** _ROUTERS_DIR, přímé soubory *.py.

**Výstup:** Set názvů souborů bez přípony, které nezačínají podtržítkem.

**Postup a rozhodování:** Glob nad přímým adresářem a filtr stem.

**Vedlejší účinky:** Čte adresář; neimportuje routery.

**Chyby a meze:** Neprovádí validaci registrace routeru v aplikaci ani vnořených balíků.

**Volající a návaznosti:** test_every_router_is_classified.

**Životní cyklus:** Kontrola souborové inventury, ne úplný seznam HTTP operací.

Otisk přesného uloženého zdrojového segmentu: `a968712a421144f45d4df9f3d36b72762ffa40c7bcf3dce068662d60884f5340`.

<a id="symbol-9990135aafba9525"></a>
<a id="symbol-symbol-9990135aafba9525"></a>

### test_every_router_is_classified

`SYMBOL-9990135aafba9525` · řádky 237–264 · zachované původní raw ID.

```python
def test_every_router_is_classified():
```

**Účel:** Porovná tři kategorie pokrytí s moduly routerů na disku.

**Vstupy a předpoklady:** Mapa útoků, kategorie bez uživatelských dat, pending a _MAX_PENDING=12.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Odmítne nezařazené i neexistující moduly, překryv covered/pending a růst pending nad 12.

**Vedlejší účinky:** Čte adresář routerů.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Zařazení samo neprokazuje úplnost útoků ani pravdivost důvodů kategorie.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `1ce7933e9fddd9ff84ff98ac6fbf87ae7a8887ce2a53c5e0fa9b05ffb0b92200`.

<a id="symbol-6c63cdf4e2d48d8d"></a>
<a id="symbol-symbol-6c63cdf4e2d48d8d"></a>

### test_mapped_isolation_tests_really_exist

`SYMBOL-6c63cdf4e2d48d8d` · řádky 267–277 · zachované původní raw ID.

```python
def test_mapped_isolation_tests_really_exist():
```

**Účel:** Zabrání mapě pokrytí odkazovat na chybějící funkci.

**Vstupy a předpoklady:** globals modulu a seznamy názvů v _ROUTER_ISOLATION_TESTS.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Každé jméno musí přes globals dát callable.

**Vedlejší účinky:** Bez volání těchto testů; pouze inspekce referencí.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Callable může existovat bez úspěšného běhu; nejde o výsledek bezpečnostní zkoušky.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `fafdeede542f13556a1dd5f86b3fd9398500ce8ce2e4704a5676e3d6247ae419`.

<a id="symbol-82cbae9c889bf1b3"></a>
<a id="symbol-symbol-82cbae9c889bf1b3"></a>

### test_no_router_is_classified_twice

`SYMBOL-82cbae9c889bf1b3` · řádky 280–288 · zachované původní raw ID.

```python
def test_no_router_is_classified_twice():
```

**Účel:** Odhalí překryv kategorie bez dat s pokrytými nebo pending routery.

**Vstupy a předpoklady:** Tři slovníky kategorií.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Spočte průnik no_user_data s covered union pending a vyžaduje prázdný seznam.

**Vedlejší účinky:** Bez vlastních zápisů.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Druhý průnik covered/pending hlídá test_every_router_is_classified.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Jeden případ nebo parametrizované případy. I tělo bez vlastní DB podléhá backendovému session autouse setup_schema; nejde o příslib běhu bez DB.

Otisk přesného uloženého zdrojového segmentu: `d03541a1dcc40a4da2d2cbf56145d6c347efede8807e3c47473b7038a285736b`.

<a id="symbol-bdb5953ecfd55492"></a>
<a id="symbol-symbol-bdb5953ecfd55492"></a>

### _reset_rate_limit

`SYMBOL-bdb5953ecfd55492` · řádky 292–311 · zachované původní raw ID.

```python
def _reset_rate_limit(monkeypatch):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.fixture(autouse=True)
```

**Účel:** Oddělí izolační testy od procesního rate limitu.

**Vstupy a předpoklady:** monkeypatch a middleware.rate_limit.

**Výstup:** Generator fixture: yield None.

**Postup a rozhodování:** Nastaví _ENABLED=False, vyprázdní buckets před yield a znovu po něm.

**Vedlejší účinky:** Mění RAM procesního limiteru; monkeypatch obnovuje atribut.

**Chyby a meze:** Import/cleanup chyby nejsou místně zachyceny; neověřuje chování zapnutého limiteru.

**Volající a návaznosti:** Pytest autouse pro každou funkci tohoto souboru; doplňuje globální fixture.

**Životní cyklus:** Úprava trvá test. Testy v tomto modulu proto nejsou důkazem produkčních limitů přihlášení/párování.

Otisk přesného uloženého zdrojového segmentu: `1033df6d3605aeae0f80f78f08f2b6e689ea02b1fc783c6714d92d5d38f47f41`.

<a id="symbol-9e6378192dcf26cb"></a>
<a id="symbol-symbol-9e6378192dcf26cb"></a>

### _reset_window_stats_cache

`SYMBOL-9e6378192dcf26cb` · řádky 315–326 · zachované původní raw ID.

```python
def _reset_window_stats_cache():
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.fixture(autouse=True)
```

**Účel:** Zamezí přenosu výsledku statistické cache mezi případy.

**Vstupy a předpoklady:** services.cgm_window_stats procesní cache.

**Výstup:** Generator fixture s yield None.

**Postup a rozhodování:** Volá clear_cache před testem a po testu.

**Vedlejší účinky:** Maže RAM cache aktuálního procesu.

**Chyby a meze:** Import a cleanup chyby propustí.

**Volající a návaznosti:** Pytest autouse v tomto modulu.

**Životní cyklus:** Jedna testová funkce; nejde o důkaz funkce TTL nebo cross-process cache.

Otisk přesného uloženého zdrojového segmentu: `477e0794e8f7a41999706a249487c17a0f34905881644d7aab4abc62d201c07d`.

<a id="symbol-9482bd77d5882297"></a>
<a id="symbol-symbol-9482bd77d5882297"></a>

### test_glucose_isolation

`SYMBOL-9482bd77d5882297` · řádky 332–347 · zachované původní raw ID.

```python
async def test_glucose_isolation(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí seznam ručně vložených glykémií A od B.

**Vstupy a předpoklady:** A vloží 6.1 se source manual a novým klíčem.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** POST A musí dát 201, vlastní list nejméně jeden prvek, list B 200 a items=[].

**Vedlejší účinky:** Vloží glukózu přes testové API.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Pokrývá seznam tohoto zdroje, ne CGM arbitráž všech senzorů.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `13e3d81bda64f044f32aaec5fc8ec5e7b603e07f0f02e81912006066dbb2578b`.

<a id="symbol-433789438753db8c"></a>
<a id="symbol-symbol-433789438753db8c"></a>

### test_meal_events_isolation_and_idor

`SYMBOL-433789438753db8c` · řádky 351–369 · zachované původní raw ID.

```python
async def test_meal_events_isolation_and_idor(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí jídelní událost a její detail.

**Vstupy a předpoklady:** A vytvoří jídlo; B používá vlastní JWT a cizí ID.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Po 201 musí B mít total 0 a cizí detail 404, A detail 200.

**Vedlejší účinky:** Vytvoření a čtení testové události.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Netestuje všechny mutace události.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `679ef3edf776ba6c628f1ccb4b087e1602932e017c4ca99c6362f324685de737`.

<a id="symbol-b1446a7537787c4d"></a>
<a id="symbol-symbol-b1446a7537787c4d"></a>

### test_profile_isolation

`SYMBOL-b1446a7537787c4d` · řádky 373–382 · zachované původní raw ID.

```python
async def test_profile_isolation(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Zamezí převzetí tělesné hmotnosti z cizího profilu.

**Vstupy a předpoklady:** Profil A s hmotností 88 a samostatný B.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Zapíše profil A a v odpovědi profilu B nesmí být řetězec 88.

**Vedlejší účinky:** Mění testový profil A.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Textový sentinel není strukturální porovnání všech profilových parametrů.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `918b8a941b9b22c6704ed1b3fda1e3f0d3ea9384d785dc99cf34ea0cda57e7be`.

<a id="symbol-d11812481f63bb6f"></a>
<a id="symbol-symbol-d11812481f63bb6f"></a>

### test_insulin_dose_isolation_and_idor

`SYMBOL-d11812481f63bb6f` · řádky 388–408 · zachované původní raw ID.

```python
async def test_insulin_dose_isolation_and_idor(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí dávky inzulinu a cizí úpravu.

**Vstupy a předpoklady:** A vloží 5 jednotek NovoRapid; B nabízí změnu na 9.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** B list je prázdný, PATCH cizího ID vrací 404.

**Vedlejší účinky:** Zapisuje dávku a pokouší se o cizí update v testové DB.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není zkouška výpočtu dávky ani všech endpointů inzulinu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `a097ad4744156ccfa1de8ce08de324b1333433bba0c6322e7f963ca2e740dddd`.

<a id="symbol-53240b2d3a0facba"></a>
<a id="symbol-symbol-53240b2d3a0facba"></a>

### test_labs_result_isolation_and_idor

`SYMBOL-53240b2d3a0facba` · řádky 412–428 · zachované původní raw ID.

```python
async def test_labs_result_isolation_and_idor(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí laboratorní výsledek a jeho úpravu.

**Vstupy a předpoklady:** A vloží hba1c_ifcc=52 mmol/mol, B PATCH na 99.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** B seznam je prázdný a změna cizího výsledku 404.

**Vedlejší účinky:** Vytvoří laboratorní testový záznam.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Jedna hodnota a mutace, nikoli interpretace laboratoře nebo upload dokumentu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `023d99a57fb180491c03b2227fb3063f0c57aad0df0410e269e5957c346bd87e`.

<a id="symbol-bae46a0e51631782"></a>
<a id="symbol-symbol-bae46a0e51631782"></a>

### test_supplies_isolation_and_idor

`SYMBOL-bae46a0e51631782` · řádky 432–442 · zachované původní raw ID.

```python
async def test_supplies_isolation_and_idor(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Nedovolí B číst ani spotřebovat zásobu A.

**Vstupy a předpoklady:** A vytvoří tři senzorové kusy.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** B má prázdný list a consume cizího ID je 404.

**Vedlejší účinky:** Založí zásobu a provede odmítnutý testový consume.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje souběžné spotřeby ani jiné druhy zásob.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `33d47796a701f3594e4585db222c10da1f62ca4448b94ac33cc859c12d4bd7c3`.

<a id="symbol-71441a9eaae62043"></a>
<a id="symbol-symbol-71441a9eaae62043"></a>

### test_notifications_log_isolation

`SYMBOL-71441a9eaae62043` · řádky 446–456 · zachované původní raw ID.

```python
async def test_notifications_log_isolation(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí log oznámení od jiného účtu.

**Vstupy a předpoklady:** A zapíše hypo notifikaci s hodnotou 3.5.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vlastní zápis musí uspět a list B zůstat prázdný.

**Vedlejší účinky:** Zapisuje do testového notifikačního logu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neodesílá fyzickou notifikaci a neprokazuje funkční alarm.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `c40ddf1ba58a9952e96258ba9a98f3accd3fb164b465b8e282ed2a4ff18acda4`.

<a id="symbol-696bc40b2d990937"></a>
<a id="symbol-symbol-696bc40b2d990937"></a>

### test_pens_subtype_isolation_independent

`SYMBOL-696bc40b2d990937` · řádky 460–474 · zachované původní raw ID.

```python
async def test_pens_subtype_isolation_independent(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Prověřuje nezávislé mapování stejného insulin_name na různé podtypy u dvou účtů.

**Vstupy a předpoklady:** Testové účty A a B používají stejný klíč insulin_name PeroTest; A přiřadí novorapid, B přiřadí fiasp.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** A uloží mapování PeroTest→novorapid. B zpočátku čte prázdný seznam, potom uloží vlastní PeroTest→fiasp. Nové čtení A musí pro PeroTest stále obsahovat novorapid.

**Vedlejší účinky:** Zapisuje dvě testová mapování názvu inzulinu na podtyp pro různé účty; nevytváří konfigurace fyzických per ani dávky.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Bez NFC, fyzického pera a zkoušky importu dávek.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `b8537fcf133a9a4028f4c408e91a4f97d256c7b7a59725cddf3c248a321c72b2`.

<a id="symbol-0b77b3be2eb70fb3"></a>
<a id="symbol-symbol-0b77b3be2eb70fb3"></a>

### test_cgm_status_scoped_and_fail_closed

`SYMBOL-0b77b3be2eb70fb3` · řádky 478–490 · zachované původní raw ID.

```python
async def test_cgm_status_scoped_and_fail_closed(client, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí souhrnný stav cloudových CGM účtů.

**Vstupy a předpoklady:** Stav Dexcom a Libre bez tokenu a pod B.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Anonymní požadavek má 401/403, B má connected=False.

**Vedlejší účinky:** Čte testové stavové endpointy.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nenavazuje cloudové připojení; pozitivní únikové větve mají samostatné testy.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `9f259de21d6dde497b6061866a282d1b24080e873d86644d349f9b57c885487e`.

<a id="symbol-a89caa5242977e64"></a>
<a id="symbol-symbol-a89caa5242977e64"></a>

### test_meals_catalog_isolation_and_idor

`SYMBOL-a89caa5242977e64` · řádky 496–510 · zachované původní raw ID.

```python
async def test_meals_catalog_isolation_and_idor(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí vlastní katalogové jídlo a jeho detail.

**Vstupy a předpoklady:** A vytvoří Rohlik, B zná jeho ID.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** B total=0, detail B=404, vlastní detail A=200.

**Vedlejší účinky:** Založí testové katalogové jídlo.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není test veřejného katalogu potravin ani všech editací.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `3d09f16c7cb18741cb2fed1ae646cba722d95bcf7fb04ddb2dec8524454d61d8`.

<a id="symbol-351d14ea56f662a4"></a>
<a id="symbol-symbol-351d14ea56f662a4"></a>

### test_consents_isolation

`SYMBOL-351d14ea56f662a4` · řádky 514–535 · zachované původní raw ID.

```python
async def test_consents_isolation(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí udělení a čtení souhlasu včetně podvrženého user_id.

**Vstupy a předpoklady:** A udělí model_training; B zkouší care_analytics s user_id A.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** B nesmí převzít grant A a podvržený zápis B neudělí souhlas A.

**Vedlejší účinky:** Vytváří/čte testové souhlasy přes API.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje právní platnost textu a všechny účely.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `5444ba6869d7877bca72c006ade38b92709003585d47d65f0019408f455c664f`.

<a id="symbol-0ecbc3006eca5b44"></a>
<a id="symbol-symbol-0ecbc3006eca5b44"></a>

### test_app_events_isolation

`SYMBOL-0ecbc3006eca5b44` · řádky 539–553 · zachované původní raw ID.

```python
async def test_app_events_isolation(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí diagnostické app events mezi účty.

**Vstupy a předpoklady:** A přijme screen_view s accepted=1.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** B má prázdný seznam, A alespoň jeden prvek.

**Vedlejší účinky:** Zapisuje testový diagnostický event.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není doklad zasílání skutečné mobilní telemetrie.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `b93a3e6bc29785945b75185d434dc6c1f788db2034e853a7955e2d8d5cfeabb9`.

<a id="symbol-2353312a7ae1924e"></a>
<a id="symbol-symbol-2353312a7ae1924e"></a>

### test_garmin_isolation

`SYMBOL-2353312a7ae1924e` · řádky 557–574 · zachované původní raw ID.

```python
async def test_garmin_isolation(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí stav a data Garmin integrace.

**Vstupy a předpoklady:** Přímý dummy connection A a samostatný B.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** A connected=True, B=False a nedostupná data B vrací 404.

**Vedlejší účinky:** Přidá testovou connection do DB.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Žádný Garmin login ani vzdálený download; dummy data neověřují platnost credentials.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `f0bb410a1959b9b862944aab30d15174c54e0f09bc193069c9ca38a28d4bff3b`.

<a id="symbol-a87e95f736c54b73"></a>
<a id="symbol-symbol-a87e95f736c54b73"></a>

### test_oura_isolation

`SYMBOL-a87e95f736c54b73` · řádky 578–593 · zachované původní raw ID.

```python
async def test_oura_isolation(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí stav Oura integrace.

**Vstupy a předpoklady:** Dummy testový token u A a prázdný účet B.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Stav A connected=True, B=False.

**Vedlejší účinky:** Píše testovou connection.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje synchronizaci ani skutečný Oura token.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `bf2d2e0d90407086dcd1f9513446d4093cf2390a1ba6ba776fb74043fbcbc083`.

<a id="symbol-ee3069368182363e"></a>
<a id="symbol-symbol-ee3069368182363e"></a>

### test_data_sources_isolation

`SYMBOL-ee3069368182363e` · řádky 597–651 · zachované původní raw ID.

```python
async def test_data_sources_isolation(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí volbu používaného zdroje dat.

**Vstupy a předpoklady:** A nastaví garmin dont_use; B má nejdřív None a pak use.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Zkontroluje odpovědi i dvě DB preference se správnými user_id.

**Vedlejší účinky:** Zapíše preference obou testových účtů.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není zkouška všech priorit arbitráže zdrojů.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `d575d14577290a83691f7b2f07b9f391323b8d9b355bcacef312f26fbb922217`.

<a id="symbol-557abaeaa215f803"></a>
<a id="symbol-symbol-557abaeaa215f803"></a>

### test_dexcom_connection_leak

`SYMBOL-557abaeaa215f803` · řádky 655–666 · zachované původní raw ID.

```python
async def test_dexcom_connection_leak(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Zamezí úniku existence Dexcom připojení A do B.

**Vstupy a předpoklady:** Přímo uložená testová connection A, dva JWT.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vlastní status A musí být připojený, status B nepřipojený.

**Vedlejší účinky:** Vytvoří dummy Dexcom connection v testové DB.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Pokrývá status, nikoli reálné přihlášení, token refresh nebo stahování cloudových měření.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `8faa08577ff6236d024c96ef472618a532fb51e5009da605865a69c4e7751db6`.

<a id="symbol-bf0c143abb3e9bce"></a>
<a id="symbol-symbol-bf0c143abb3e9bce"></a>

### test_libre_connection_leak

`SYMBOL-bf0c143abb3e9bce` · řádky 670–681 · zachované původní raw ID.

```python
async def test_libre_connection_leak(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Zamezí úniku existence Libre připojení A do B.

**Vstupy a předpoklady:** Přímo uložená testová connection A, dva JWT.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Vlastní status A musí být připojený, status B nepřipojený.

**Vedlejší účinky:** Vytvoří dummy Libre connection v testové DB.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Pokrývá status, nikoli reálné přihlášení, token refresh nebo stahování cloudových měření.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `e9189867e11ce583ee6ab012c1a6b27d6ba9b1862f215fbe0ba50fbe47950c69`.

<a id="symbol-49888228dcfb64ea"></a>
<a id="symbol-symbol-49888228dcfb64ea"></a>

### user_admin

`SYMBOL-49888228dcfb64ea` · řádky 701–710 · zachované původní raw ID.

```python
async def user_admin(db) -> User:
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest_asyncio.fixture
```

**Účel:** Připraví administrátora pro pozitivní kontrolu dohledové autorizace.

**Vstupy a předpoklady:** Asynchronní testová session db a pevné testové heslo _PW.

**Výstup:** ORM User po flush s přiděleným ID; e-mail admin_iso@glucobite.local.

**Postup a rozhodování:** Zahashuje heslo, vytvoří aktivního uživatele iso_admin s is_admin=True, přidá a flushne.

**Vedlejší účinky:** Zapisuje do testové transakce. Není skutečná registrace ani účet v provozu.

**Chyby a meze:** Chyby hashování, integrity a DB se propustí.

**Volající a návaznosti:** Pytest podle fixture parametrů izolačních testů.

**Životní cyklus:** Jedna testová fixture; transaction rollback a úklid se řídí db z conftest, nikoli vlastním close.

Otisk přesného uloženého zdrojového segmentu: `574a8fa70cdf57fb6637fbcbcdf55ba55b6587156a468ccfb9478598e2776d0e`.

<a id="symbol-b42fcf29796fa22a"></a>
<a id="symbol-symbol-b42fcf29796fa22a"></a>

### _cgm_row

`SYMBOL-b42fcf29796fa22a` · řádky 713–734 · zachované původní raw ID.

```python
async def _cgm_row(db, user_id: int, *, value: float, minutes_ago: int=3):
```

**Účel:** Vloží čerstvý senzorový vzorek, který může projít arbitráží pro hodinky a statistiky.

**Vstupy a předpoklady:** db, user_id, value a minutes_ago s výchozími třemi minutami.

**Výstup:** ORM GlucoseReading po flush.

**Postup a rozhodování:** Timestamp je now UTC minus minutes_ago; source dexcom_g7, kalibrace i deleted False, náhodný idempotency_key; add a flush.

**Vedlejší účinky:** Píše testový řádek přímo do DB; obchází vstupní API.

**Chyby a meze:** Chyby konstrukce a DB propustí.

**Volající a návaznosti:** CIQ, dohledové, statistické, exportní, sync a další testy potřebující senzorová data.

**Životní cyklus:** Čerstvost je relativní k času případného běhu. Hodnota je syntetická, nikoli měření fyzického senzoru.

Otisk přesného uloženého zdrojového segmentu: `8e00c8b752ee4708ffa701628039d86bfb4d4c511a6dba9ba131056666e168ba`.

<a id="symbol-73540efa55fdb158"></a>
<a id="symbol-symbol-73540efa55fdb158"></a>

### _pair_watch

`SYMBOL-73540efa55fdb158` · řádky 737–766 · zachované původní raw ID.

```python
async def _pair_watch(client, headers: dict, device_id: str, model: str='venusq2') -> dict:
```

**Účel:** Získá device token přes celou serverovou testovou párovací cestu.

**Vstupy a předpoklady:** client, hlavička přihlášeného uživatele, device_id, model default venusq2.

**Výstup:** Authorization s device_token.

**Postup a rozhodování:** POST pair-init bez user JWT, lookup a confirm s JWT, pair-poll s device_id a kódem; každý status musí být 200.

**Vedlejší účinky:** Vytváří a potvrzuje testové párování i token.

**Chyby a meze:** AssertionError při kterémkoli neúspěšném kroku; chyby tvaru JSON se propustí.

**Volající a návaznosti:** test_garmin_ciq_current_is_scoped_to_the_paired_account, test_garmin_ciq_batch_writes_under_token_owner_not_body_device_id, test_device_token_is_refused_on_user_endpoints a test_garmin_ciq_unpair_kills_only_its_own_token.

**Životní cyklus:** Simulace HTTP přes ASGI, bez hodinek, mobilní aplikace, displeje nebo skutečného uživatelského potvrzení.

Otisk přesného uloženého zdrojového segmentu: `3ebbaeedbf1e9f706bec023d5ef40cebd7ba8ec18c4391d9e897822d62167c26`.

<a id="symbol-be3f620eef7f89a8"></a>
<a id="symbol-symbol-be3f620eef7f89a8"></a>

### test_garmin_ciq_current_is_scoped_to_the_paired_account

`SYMBOL-be3f620eef7f89a8` · řádky 772–800 · zachované původní raw ID.

```python
async def test_garmin_ciq_current_is_scoped_to_the_paired_account(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Přiváže current glykémii k účtu, kterému patří device token.

**Vstupy a předpoklady:** Čerstvý senzorový řádek A=7.7 a přes API spárované hodinky A i B.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** A dostane hodnotu v toleranci .05, B 204 bez 7.7, anonym 401/403.

**Vedlejší účinky:** Páruje testová zařízení a vloží senzorový vzorek.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Testový device token není doklad skutečných hodinek ani přenosu na displej.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `d3503bcddaee85b7121d69bf402b29d9449941f27d6128bd885e2004ba09a1d4`.

<a id="symbol-a713047c07d4a5b8"></a>
<a id="symbol-symbol-a713047c07d4a5b8"></a>

### test_garmin_ciq_batch_writes_under_token_owner_not_body_device_id

`SYMBOL-a713047c07d4a5b8` · řádky 804–851 · zachované původní raw ID.

```python
async def test_garmin_ciq_batch_writes_under_token_owner_not_body_device_id(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Určí vlastníka watch batch podle tokenu i při podvrženém device_id.

**Vstupy a předpoklady:** Device token B, tělo jmenuje zařízení A a tep 77.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** B vidí 77, A nedostane cizí data; DB vlastníci záznamů jsou B; anonymní zápis je odmítnut.

**Vedlejší účinky:** Vkládá testová watch data přes API a čte DB.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Pokrývá konkrétní batch payload, nikoli každý atribut zařízení.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `d8e50b916f60b92e09c883d5a31aeba2b6bf75d2e996376c9f4d982ddc9fd5c4`.

<a id="symbol-b2068a34d1abe495"></a>
<a id="symbol-symbol-b2068a34d1abe495"></a>

### test_device_token_is_refused_on_user_endpoints

`SYMBOL-b2068a34d1abe495` · řádky 855–880 · zachované původní raw ID.

```python
async def test_device_token_is_refused_on_user_endpoints(client, db, user_a):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Omezí device token na jeho vlastní účel.

**Vstupy a předpoklady:** Platný device token a osm běžných uživatelských endpointů.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Všechny vybrané operace musí dát 401, nikde neunikne sentinel 6.4.

**Vedlejší účinky:** Páruje zařízení a provádí odmítnuté testové požadavky.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Osm ručně uvedených operací není automatický seznam všech cest aplikace.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `250ae91131481838bc80bb93322cc6b6b9cf163d0b49f67e3f6e1b9feb476639`.

<a id="symbol-f6973c487d3b1cf0"></a>
<a id="symbol-symbol-f6973c487d3b1cf0"></a>

### test_garmin_ciq_unpair_kills_only_its_own_token

`SYMBOL-f6973c487d3b1cf0` · řádky 884–904 · zachované původní raw ID.

```python
async def test_garmin_ciq_unpair_kills_only_its_own_token(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Odvolá jedno zařízení bez odpojení druhého.

**Vstupy a předpoklady:** Spárovaná zařízení A a B.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Unpair A uspěje s true, další použití A je 401, batch B stále 200.

**Vedlejší účinky:** Mění testový token/párování A.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Netestuje souběh již rozběhnutých požadavků ani fyzické odstranění tokenu z hodinek.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `1b13452bc36a43657297b18ef070ef421eb7a18731d9868a46121686e15608a9`.

<a id="symbol-55c97addaabc6995"></a>
<a id="symbol-symbol-55c97addaabc6995"></a>

### test_garmin_ciq_pair_poll_refuses_a_foreign_watch

`SYMBOL-55c97addaabc6995` · řádky 908–941 · zachované původní raw ID.

```python
async def test_garmin_ciq_pair_poll_refuses_a_foreign_watch(client, user_a):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Chrání vyzvednutí párovacího tokenu před cizím device_id.

**Vstupy a předpoklady:** A potvrzené párování, cizí a správné device_id pro poll.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Cizí poll má 400 bez tokenu, správný poté uspěje.

**Vedlejší účinky:** Vytváří párování, zkouší dvě vyzvednutí.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nezkouší všechny hraniční expirace nebo opakované souběžné polly.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `85df1c7f11624a213047779c9bc509a10d53bc2226fd08021183ec0cfe196f9e`.

<a id="symbol-665fce3b4871dc6e"></a>
<a id="symbol-symbol-665fce3b4871dc6e"></a>

### test_supervision_is_closed_to_a_regular_user

`SYMBOL-665fce3b4871dc6e` · řádky 964–994 · zachované původní raw ID.

```python
async def test_supervision_is_closed_to_a_regular_user(client, db, user_a, user_admin, monkeypatch):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Zkouší kombinace uživatelské a servisní autorizace dohledu.

**Vstupy a předpoklady:** Deset _SUPERVISION_PATHS, běžný uživatel A a user_admin; testová hodnota settings.admin_dashboard_service_key se posílá v hlavičce X-Dashboard-Service-Key.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Bez přihlášení 401; běžný uživatel bez klíče 401 a s klíčem 403; admin s klíčem nesmí dát 401 ani 403.

**Vedlejší účinky:** Přihlášení a série testových dohledových čtení.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Pozitivní admin kontrola nevyžaduje 200; i 500 splní její nerovnosti. Není důkaz správného obsahu či zdravého dohledu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `830172ddfe4b4614d3f7bace681e60fae0da690a6434a318e5853fc5f717b613`.

<a id="symbol-ef33c564f7509aca"></a>
<a id="symbol-symbol-ef33c564f7509aca"></a>

### test_patients_ops_leaks_no_health_data_to_a_regular_user

`SYMBOL-ef33c564f7509aca` · řádky 998–1014 · zachované původní raw ID.

```python
async def test_patients_ops_leaks_no_health_data_to_a_regular_user(client, db, user_a, user_b, monkeypatch):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Nedovolí běžnému B číst pacientský provozní přehled.

**Vstupy a předpoklady:** Zdravotní sentinel A=3.3, B s/bez servisního klíče.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Odpověď je 401/403 a bez e-mailů A/B i bez 3.3.

**Vedlejší účinky:** Vloží testový senzorový údaj a volá admin endpoint.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není úplný audit všech dohledových stránek ani admin pozitivní data test.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `55eeaef5daa8e5acf755b5b26775a8925843154f6be026d2cdfbe3d7cedc9dbd`.

<a id="symbol-016bdd0de5f1ad4d"></a>
<a id="symbol-symbol-016bdd0de5f1ad4d"></a>

### test_statistics_isolation

`SYMBOL-016bdd0de5f1ad4d` · řádky 1020–1044 · zachované původní raw ID.

```python
async def test_statistics_isolation(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí senzorovou statistiku A od prázdného B.

**Vstupy a předpoklady:** Šest čerstvých řádků A=7.7.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** A total nejméně 6, B total=0 a average=0, denní TIR prázdný a quality bez 7.7.

**Vedlejší účinky:** Vloží řádky do DB a čte statistické API.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nula zde patří očekávanému tvaru této API odpovědi; nejde o klinickou normu ani obecnou definici chybějící glykémie.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `ee6b4b96db40ba4f63b803e8ffa39532be2cc1f7c97d3df23d42859d41a378e2`.

<a id="symbol-60a21b14dc1c162c"></a>
<a id="symbol-symbol-60a21b14dc1c162c"></a>

### test_report_exports_are_isolated

`SYMBOL-60a21b14dc1c162c` · řádky 1048–1078 · zachované původní raw ID.

```python
async def test_report_exports_are_isolated(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí CSV reporty a odmítne query podvržení user_id.

**Vstupy a předpoklady:** Senzorová glykémie A=7.7 a inzulin NovoRapid.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** CSV A obsahuje 7.7; CSV B nikoli, inzulin B nemá NovoRapid a AGP B je prázdné; query user_id A to nezmění.

**Vedlejší účinky:** Generuje testové exportní odpovědi.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není fyzické stažení/otevření souboru ani úplná validace všech reportových formátů.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `e9aaa3571492cc1da25732055247ca4096a09fc4a2d0bbf633fde7eacbc8df6d`.

<a id="symbol-97a2224fabd9a6ec"></a>
<a id="symbol-symbol-97a2224fabd9a6ec"></a>

### test_report_token_revoke_idor

`SYMBOL-97a2224fabd9a6ec` · řádky 1082–1110 · zachované původní raw ID.

```python
async def test_report_token_revoke_idor(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Nedovolí B odvolat sdílecí token A.

**Vstupy a předpoklady:** A vytvoří token; jeho ID je známo B.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Ověří existenci DB tokenu A; revoke pod JWT B vrátí 404 a po db.refresh musí row.revoked_at zůstat None. Následný revoke vlastníka A vrátí 200.

**Vedlejší účinky:** Vytvoří a nakonec odvolá testový token.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není důkaz, že byl odkaz sdílen, navštíven nebo obsah doručen.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `6449959c9e4f856ae034707ac09833cd8eaac4c6f9badfe1588459442b39a8d6`.

<a id="symbol-9cf61a049ff581c9"></a>
<a id="symbol-symbol-9cf61a049ff581c9"></a>

### test_data_export_isolation_and_injection

`SYMBOL-9cf61a049ff581c9` · řádky 1116–1137 · zachované původní raw ID.

```python
async def test_data_export_isolation_and_injection(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Přiváže export osobních dat k tokenu B navzdory podvrženému ID A.

**Vstupy a předpoklady:** JWT B, user_id A v query i body, data A a e-maily obou.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Manifest i uživatelský export patří B, neobsahují A ani jeho CGM; kontroluje vlastní export A samostatně.

**Vedlejší účinky:** Sestaví testové exportní odpovědi.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Neověřuje veškeré přílohy, skutečné doručení ani žádost v reálném účtu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `64b6b247efcd547de7a403fb80c05f80ba7a8234d84e640be75385526f5fc4ac`.

<a id="symbol-f8d902002092b06d"></a>
<a id="symbol-symbol-f8d902002092b06d"></a>

### test_account_deactivate_hits_only_the_caller

`SYMBOL-f8d902002092b06d` · řádky 1141–1162 · zachované původní raw ID.

```python
async def test_account_deactivate_hits_only_the_caller(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Podvržené body user_id nesmí deaktivovat jiný účet.

**Vstupy a předpoklady:** B žádá deaktivaci a jmenuje ID A.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Výsledek patří B, A se dál přihlásí a jeho token funguje, B další login má 401/403.

**Vedlejší účinky:** Deaktivuje skutečný testový účet B v testové transakci.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není úplné odstranění dat a neověřuje běžící práce jiného procesu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `9e4b6b1df23e94691efabb79057d444183da4ef896300368e6e4b9ce0449b97a`.

<a id="symbol-115dc75ff816b2ef"></a>
<a id="symbol-symbol-115dc75ff816b2ef"></a>

### test_account_delete_cannot_be_aimed_at_another_user

`SYMBOL-115dc75ff816b2ef` · řádky 1166–1196 · zachované původní raw ID.

```python
async def test_account_delete_cannot_be_aimed_at_another_user(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Chrání cílový účet před dvěma odmítnutými pokusy o smazání.

**Vstupy a předpoklady:** B posílá user_id A, jednou chybné heslo a jednou confirm=False.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** První odpověď 401, druhá 400; oba účty v DB zůstávají.

**Vedlejší účinky:** Dva odmítnuté testové DELETE požadavky.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Tento případ neprovede úspěšný hard-delete. Jiná F9 sada má oddělený úspěšný výmaz testového účtu.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `61f18ab261cd6dcabc3cd828af914a56506b367c36fa3e3caf29d07127a6b79d`.

<a id="symbol-c5a28be8ccd268c1"></a>
<a id="symbol-symbol-c5a28be8ccd268c1"></a>

### test_sync_change_feed_v2_isolation

`SYMBOL-c5a28be8ccd268c1` · řádky 1202–1237 · zachované původní raw ID.

```python
async def test_sync_change_feed_v2_isolation(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí v2 delta synchronizaci i při cizím cursoru.

**Vstupy a předpoklady:** A má glykémii a TajneJidlo. Query streams jmenuje čtyři volitelné proudy blood_pressure, hba1c_readings, weight_readings a rescue_events; odpověď kontroluje i tři základní proudy. B následně předá cursor A.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** V B odpovědi nejsou cizí stream položky ani sentinely; cizí cursor nesmí odhalit glukózu/jméno A.

**Vedlejší účinky:** Vytvoří testová data a čte delta API.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nepokrývá každou kombinaci cursoru, smazání a paralelní transakce.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `331d1448d4e626cc4428d5542709a93b4eaf8fcc7c489273a06c50f321ad769e`.

<a id="symbol-c510806fb6af2db4"></a>
<a id="symbol-symbol-c510806fb6af2db4"></a>

### test_sync_pull_v1_isolation

`SYMBOL-c510806fb6af2db4` · řádky 1241–1262 · zachované původní raw ID.

```python
async def test_sync_pull_v1_isolation(client, db, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Oddělí starší v1 synchronizaci.

**Vstupy a předpoklady:** A data a B s since přibližně deset let zpět; params korektně escapují časové plus.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Tři kontrolované streamy B jsou prázdné.

**Vedlejší účinky:** Čte testové sync API po založení dat A.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Není obecná kompatibilita všech historických klientů a časových pásem.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `73366eb25cba9f587ab68975c97a79a77e3949fe8feee2ad054c598218c066a4`.

<a id="symbol-2d75d4f8cfb723b8"></a>
<a id="symbol-symbol-2d75d4f8cfb723b8"></a>

### test_simple_crud_routers_isolation_sweep

`SYMBOL-2d75d4f8cfb723b8` · řádky 1268–1321 · zachované původní raw ID.

```python
async def test_simple_crud_routers_isolation_sweep(client, user_a, user_b):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Zkouší A/B izolaci menších CRUD routerů jedním společným tokem.

**Vstupy a předpoklady:** A tlak 128/79, HbA1c 5.1 %, hmotnost 88, tajné app nastavení a soukromá jídelní kategorie.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Seznamy B jsou prázdné nebo bez sentinelů; B PUT kategorie A vrací 404 a A zůstává beze změny.

**Vedlejší účinky:** Vloží více testových zdravotních i aplikačních záznamů.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Sentinely a vybrané operace nejsou generický fuzzing ani kontrola všech hodnot polí.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `5d7fddeab3cc4e2e24a82cae75fa085c3609cc207c583294483cb5b289ff04c0`.

<a id="symbol-40b15b32e781432e"></a>
<a id="symbol-symbol-40b15b32e781432e"></a>

### test_every_user_data_endpoint_is_fail_closed

`SYMBOL-40b15b32e781432e` · řádky 1379–1391 · zachované původní raw ID.

```python
async def test_every_user_data_endpoint_is_fail_closed(client, db, user_a, path):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
@pytest.mark.parametrize("path", _READ_PATHS_REQUIRING_AUTH)
```

**Účel:** Plošně hlídá vybrané uživatelské cesty bez JWT.

**Vstupy a předpoklady:** Ručně uvedená tuple _READ_PATHS_REQUIRING_AUTH a client bez hlavičky.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Každý GET musí být 401/403 a text nesmí obsahovat sentinel 7.7.

**Vedlejší účinky:** Pro každý parametr vloží přes _cgm_row testovou glykémii A=7.7 a provede jeden anonymní GET přes ASGITransport; celá parametrizace opakuje tento postup pro ručně uvedené cesty.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Seznam není automatická introspekce route table; selhání 500 nesmí být zaměněno za ochranu a pozitivní A/B izolaci nenahrazuje.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `d2fab33436d808ab9e5eb143fad29afd1400ff82bcc7f932e2096554d1917e45`.

<a id="symbol-52603a4d94f6330f"></a>
<a id="symbol-symbol-52603a4d94f6330f"></a>

### test_donation_isolace_dvou_uzivatelu_2026_10_23

`SYMBOL-52603a4d94f6330f` · řádky 1400–1441 · nová deterministická raw identita.

```python
async def test_donation_isolace_dvou_uzivatelu_2026_10_23(client, db):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.db
@pytest.mark.asyncio
```

**Účel:** Oddělí seznam, náhled, download a delete F9 balíčku od cizího účtu.

**Vstupy a předpoklady:** Vlastní A/B účty, identita A a přímo připravený ready balíček se jménem x.gbdonation.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Přihlásí B, jeho list je []; tři cizí operace vrací 404, stav B nemá identitu ani last_package, balíček A v DB zůstane ready.

**Vedlejší účinky:** Přímo zapíše a commitne testové účty/identitu/balíček, poté provede odmítnuté ASGI požadavky.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek; Nepřipraví skutečný soubor x.gbdonation a neprovede pozitivní download A; nelze z něj odvodit skutečné předání výzkumníkovi.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB. Lokální autouse vypíná limiter a čistí statistickou cache; globální setup_schema má vlastní destruktivní testový lifecycle. Zde nebyl spuštěn.

Otisk přesného uloženého zdrojového segmentu: `008229868d31d16a56c3a273b62e27574f85827b8b0ea13a676e2ea517db6b5c`.

<a id="symbol-aa6f820d02770994"></a>
<a id="symbol-symbol-aa6f820d02770994"></a>

### test_donation_isolace_dvou_uzivatelu_2026_10_23._h

`SYMBOL-aa6f820d02770994` · řádky 1428–1430 · nová deterministická raw identita.

```python
async def _h(email):
```

**Účel:** Lokálně přihlásí účet v závěrečném F9 A/B případu.

**Vstupy a předpoklady:** Uzavřený client a pw, argument email.

**Výstup:** Hlavička Authorization z access_token.

**Postup a rozhodování:** POST login a okamžité čtení JSON tokenu; na rozdíl od _login zde není assert status 200.

**Vedlejší účinky:** Volá testové přihlášení.

**Chyby a meze:** JSON/KeyError a chyby clientu se propustí; špatný status může být odhalen až chybějícím tokenem.

**Volající a návaznosti:** Pouze vnější test_donation_isolace_dvou_uzivatelu_2026_10_23 pro B.

**Životní cyklus:** Closure žije po dobu jednoho testu a nepoužívá společné heslo _PW.

Otisk přesného uloženého zdrojového segmentu: `1a91a36a9c66ad663ff53d3f95f480993e02f19133b3a6a57c95ab429427eb88`.

<a id="symbol-8990750e6c469db2"></a>
<a id="symbol-symbol-8990750e6c469db2"></a>

### test_household_pozvanky_jen_spravce_2026_10_28

`SYMBOL-8990750e6c469db2` · řádky 1445–1458 · nová deterministická raw identita.

```python
async def test_household_pozvanky_jen_spravce_2026_10_28(client, db, user_a, user_admin):
```

Deklarované dekorátory a parametrizace (nevykonané):

```python
@pytest.mark.asyncio
```

**Účel:** Ověří, že pozvánky domácnosti smí vytvořit, vidět a zrušit jen správce serveru, nikoli běžný člen.

**Vstupy a předpoklady:** Fixtures client, db, user_a (běžný účet) a user_admin (správce, is_admin=True); přihlášení přes _login.

**Výstup:** Při případném úspěšném spuštění None. Není zde uložen výsledek skutečného testového běhu.

**Postup a rozhodování:** Přihlásí A i správce. POST a GET `/api/v1/household/invites` s tokenem A mají vrátit 403. POST správce s poznámkou má vrátit 201 a id pozvánky. DELETE té pozvánky tokenem A má vrátit 403. Seznam správce má pozvánku ve stavu active a žádná položka seznamu nesmí obsahovat klíč `code`: kód se ukáže jen jednou při vytvoření.

**Vedlejší účinky:** Při případném vykonání zapíše pozvánku do testové DB přes API správce a provede odmítnuté ASGI požadavky běžného účtu.

**Chyby a meze:** AssertionError při nesplnění popsaných podmínek. Neověřuje přijetí pozvánky, expiraci, strop počtu ani hash kódu. Docstring říká, že test „dnes spadne (router neexistuje)“; na HEAD 069fd592f router `backend/routers/household.py` existuje, věta je tedy zastaralá.

**Volající a návaznosti:** Pytest podle názvu test_* a uložených dekorátorů; mapa _ROUTER_ISOLATION_TESTS na něj ukazuje u klíče household. Při dokumentování funkce nebyla zavolána.

**Životní cyklus:** Asynchronní případ přes ASGITransport a společnou testovou DB; lokální autouse vypíná limiter a čistí statistickou cache. Zde nebyl spuštěn.

Otisk přesných řádků 1445–1458 (spojených znakem LF, bez dekorátoru): `2cf5e48c6a2e0374b1ecf32cdc7f829167e6d9d032fec7ead8d1257105099202`.
