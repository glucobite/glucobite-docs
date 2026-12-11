# API — garmin

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Všech deset operací je významově přezkoumáno podle současného routeru, služby a schémat. [Výklad souhrnů, cache a historie](../../technika/garmin-denni-souhrny.md) rozlišuje cloudovou kompatibilitu od běžného přenosu CIQ; existence cloudového kódu není doklad nového úspěšného přihlášení k poskytovateli.

<a id="api-d6c1e19a85678dcc"></a>
## POST `/api/v1/garmin/connect`

**ID:** `API-d6c1e19a85678dcc`. Převede výsledek cloudového přihlášení na API.

**Vstup a přístup:** Povinné JSON email/password. Přihlášený uživatel, brána third_party_integrations a konfigurace klíče.

**Výstup a chyby:** 200 connected/message;401 BAD_CREDENTIALS,409 již připojeno,503 cooldown s Retry-After,502 cloudové chyby. Neslibuje stažení historie.

**Chování, účinky a opakování:** Uživatelský JWT a brána souhlasu třetích stran. Úspěch 200 connected/message. ValueError podle podřetězce: ALREADY_CONNECTED409, BAD_CREDENTIALS401 (starý popis 400 není aktuální větev), RATE_LIMITED503 s Retry-After a detail.error/retry_after_seconds, GARMIN_UNAVAILABLE502, ostatní 502 GARMIN_ERROR. Čas opakování parsuje číslo za první dvojtečkou, jinak 86400. Jiné výjimky zde nemají obecný catch.

**Datový kontrakt:** [GarminConnectRequest](../schema/GarminConnectRequest.md) · [GarminConnectResponse](../schema/GarminConnectResponse.md)

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).

<a id="api-3b7697a997785e51"></a>
## DELETE `/api/v1/garmin/disconnect`

**ID:** `API-3b7697a997785e51`. Zpřístupní odpojení cloudu i bez souhlasové brány.

**Vstup a přístup:** Bez těla. Uživatelský JWT, konfigurace klíče; bez mutační souhlasové brány.

**Výstup a chyby:** 204 i při chybějícím spojení. Vymazán cloudový token, CIQ přístup a historie zůstávají.

**Chování, účinky a opakování:** Uživatelský JWT, service.disconnect, návratNone a deklarovaná 204. Ignoruje boolean služby, tedy bez připojení také 204. Není odpojením CIQ hodinek; konstrukce service stále vyžaduje klíč.

**Datový kontrakt:** Význam návratových polí a variant odpovědí je rozepsán v technickém výkladu níže.

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).

<a id="api-d8cf4e62b5b535bc"></a>
## GET `/api/v1/garmin/status`

**ID:** `API-d8cf4e62b5b535bc`. Vrátí uložený stav cloudového připojení a cooldown.

**Vstup a přístup:** Bez těla. Uživatelský JWT a konfigurace klíče.

**Výstup a chyby:** 200 se stavem uložené vazby, cooldownu a poslední synchronizace. Nevolá Garmin.

**Chování, účinky a opakování:** get_cached a get_rate_limit_until; Nonecache→connectedFalse, jinakTrue a email z dalšího čtení spojení. Last_sync je uložený čas, connected neověřuje živý login. API email poskytuje vlastnímu přihlášenému účtu, není maskovaný hint jako při párování.

**Datový kontrakt:** [GarminStatusResponse](../schema/GarminStatusResponse.md)

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).

<a id="api-06a49954a80b834b"></a>
## GET `/api/v1/garmin/today`

**ID:** `API-06a49954a80b834b`. Převede cache do vnořených skupin údajů.

**Vstup a přístup:** Bez těla. Uživatelský JWT a konfigurace klíče.

**Výstup a chyby:** 200 cache s dnešní obálkou date a skutečným last_sync;404 při neaktivní/chybějící cloudové vazbě. Není novým fetch.

**Chování, účinky a opakování:** Bez aktivní cache 404 No Garmin connection found. Vytváří BodyBattery/Stress/Sleep/Spo2/HeartRate z polí snapshotu, last_sync ponechá. Date pochází z get_cached, tedy dnešní obálka není důkaz dnešních čísel. V této operaci žádné stahování z Garminu neprobíhá.

**Datový kontrakt:** [GarminTodayResponse](../schema/GarminTodayResponse.md)

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).

<a id="api-311a09d59506553b"></a>
## POST `/api/v1/garmin/sync`

**ID:** `API-311a09d59506553b`. Vyvolá nové cloudové stažení snapshotu.

**Vstup a přístup:** Bez těla. Uživatelský JWT, brána third_party_integrations a konfigurace klíče.

**Výstup a chyby:** 200 synced/message při dokončení;404 bez vazby,503 cooldown,502 při selhání. Zapisuje snapshot, nikoli denní historii.

**Chování, účinky a opakování:** Uživatelský JWT a souhlasová brána. Úspěch 200 synced/message. NOT_CONNECTED404, RATE_LIMITED503 se stejným Retry-After, ostatní ValueError 502 s textem chyby. Jiné exception loguje a vrátí obecné 502. Neplní historickou tabulku a neagreguje CIQ.

**Datový kontrakt:** [GarminSyncResponse](../schema/GarminSyncResponse.md)

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).

<a id="api-f38458eb9e8b228d"></a>
## GET `/api/v1/garmin/backfill/status`

**ID:** `API-f38458eb9e8b228d`. Vrátí DB přehled pokrytí historie.

**Vstup a přístup:** Query days:int default 365, ořízne na 1–365. Uživatelský JWT a konfigurace klíče; bez volání poskytovatele.

**Výstup a chyby:** 200 connected/window_days/days_covered/days_missing/oldest_day/newest_day/rate_limited_until/max_fetch_per_call. Pokrytí znamená alespoň jednu metriku dne.

**Chování, účinky a opakování:** Days query default 365, explicitnímin/max ořízne 1–365 (mimo meze se nevrací 422 rozsahu). Uživatelský JWT, bez souhlasové brány mutace. Předává do service, síť nevolá; konstrukce vyžaduje šifrovací klíč.

**Datový kontrakt:** Význam návratových polí a variant odpovědí je rozepsán v technickém výkladu níže.

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).

<a id="api-10210974a5afb70f"></a>
## POST `/api/v1/garmin/backfill`

**ID:** `API-10210974a5afb70f`. Zprostředkuje omezené historické cloudové doplnění.

**Vstup a přístup:** Query days:int default 90, ořízne na 1–365. Uživatelský JWT, brána third_party_integrations a konfigurace klíče.

**Výstup a chyby:** 200 obsahuje fetched/skipped/attempts/failed_days/rate_limited/auth_failed/truncated/days_requested/max_fetch_per_call. Význam všech polí je v technickém výkladu. Dílčí 200 není kompletní import; předběžné odmítnutí 404/503, další 502.

**Chování, účinky a opakování:** Days default 90, ořez 1–365, Uživatelský JWT a souhlas. Vracíservice slovník i při dílčím rate_limited/auth_failed; HTTP 200 tak nemusí znamenat úplný import. Předběžný NOT_CONNECTED404 nebo cooldown 503; jiné ValueError 502 s textem, další výjimka vede k obecnému 502.

**Datový kontrakt:** Význam návratových polí a variant odpovědí je rozepsán v technickém výkladu níže.

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).

<a id="api-77cf85e6a233baee"></a>
## POST `/api/v1/garmin/aggregate-daily`

**ID:** `API-77cf85e6a233baee`. Spustí SQL přepočet denních souhrnů CIQ.

**Vstup a přístup:** Query days:int nepovinné, full:bool defaultfalse; bez rozsahového omezení days a bez zákazu současných parametrů. Uživatelský JWT, souhlasová brána a konfigurace klíče.

**Výstup a chyby:** 200 days_written/scope a obvykle tz/tz_source; při žádných nových datech zóny chybí. Výjimka 500 s textem Aggregate failed. Kombinace days+full není plný přepočet.

**Chování, účinky a opakování:** Days volitelné int bez rozsahových mezí a full defaultFalse; předá oba současně bez zákazu kombinace. Uživatelský JWT a souhlas, klíč potřebuje konstruktor služby. Výjimku překládá 500 s Aggregate failed a textem výjimky. Návrat obsahuje scope/days_written a obvykle tz/tz_source, bez nových dat zóny chybí.

**Datový kontrakt:** Význam návratových polí a variant odpovědí je rozepsán v technickém výkladu níže.

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).

<a id="api-43a28b1c4c44414f"></a>
## POST `/api/v1/garmin/push-data`

**ID:** `API-43a28b1c4c44414f`. Sloučí denní údaje poslané přímo klientem.

**Vstup a přístup:** Povinný JSON denního podkladu. Uživatelský JWT a souhlasová brána; service šifrovací klíč tato cesta nevyžaduje.

**Výstup a chyby:** 200 status=saved a vstupní date. Typová/finite chyba 422; vadný text date může propagovat ValueError mimo validaci modelu. Budoucí datum a zápornéint metriky zde nemají vlastní zákaz.

**Chování, účinky a opakování:** Uživatelský JWT a souhlas, přímá DB. date.fromisoformat až v handleru; modelové date je prostýstring, vadné datum proto může vyvolat neobslouženou ValueError. Časovou minulost ani rozsahy int metrik nehlídá. Existující den přepíše jen non-null pole, ale výchozí source flutter_direct se odesílá také a může změnit starší source. Nový řádek obsahuje všechna pole, potom commit a status=saved/vstupní date. Stejné datum je cílový řádek, select+insert není atomický při souběhu.

**Datový kontrakt:** [GarminPushDataRequest](../schema/GarminPushDataRequest.md)

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).

<a id="api-7810d0e78b0bcca2"></a>
## GET `/api/v1/garmin/daily-data`

**ID:** `API-7810d0e78b0bcca2`. Vrátí den s nejvyšším datem v denní historii účtu.

**Vstup a přístup:** Bez těla a query. Uživatelský JWT; nevyžaduje aktivní cloudovou vazbu ani service klíč.

**Výstup a chyby:** 200 nejvyšší datum v denní historii;404 při žádném řádku. Nevybírá automaticky dnešní den.

**Chování, účinky a opakování:** SELECT user/dateDESC limit 1, bez omezení na dnes a bez podmínky cloudového připojení. Chybění 404; jinak mapuje denní metriky/source/updated_at. Budoucí vloženýden může vyhrát. Chybějící hodnota zůstáváNone; čtení nic nesynchronizuje.

**Datový kontrakt:** [GarminDailyDataResponse](../schema/GarminDailyDataResponse.md)

[Celý datový průchod a transakce](../../technika/garmin-denni-souhrny.md) · [Reference implementace](../../reference/backend/garmin-denni-souhrny.md). Přezkoumáno 18. října 2026 podle zdroje;94 izolovaných kontrol dokumentačního ověření se syntetickým cloudovým klientem, Fernet a RAMSQLite. PostgreSQL agregační SQL bylo zachyceno, ne vykonáno; autentizace/souhlasová brána ani živý poskytovatel nebyly zkoušeny. [Platnost vydání](../../zmeny/vydani.md).
