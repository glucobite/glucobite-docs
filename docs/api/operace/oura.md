# API Oura: připojení, synchronizace a výsledky

[API rozcestník](../README.md) · [Připojení a klient](../../technika/oura-pripojeni-a-klient.md) · [Sběr](../../technika/oura-synchronizace.md) · [Návod](../../uzivatel/oura.md) · [Router](../../reference/backend/oura-router.md)

Všech jedenáct operací je přezkoumáno podle současného routeru a jeho registrace pod `/api/v1`. Starší kontraktový export zůstává dohledatelný; tato stránka doplňuje skutečné chování, které není vždy přesně vyjádřeno OpenAPI. Datové slovníky vrácené jako `dict` nemají pevný response model. Platnost určuje [snímek a vydání](../../zmeny/vydani.md).

## Společný přístup a význam odpovědí

Kromě callbacku potřebují operace identitu přes `get_current_user`; vlastníka dat určuje backend, nikoli parametr účtu v požadavku. Callback získá identitu výhradně z jednorázového OAuth state. Bránu souhlasu `THIRD_PARTY_INTEGRATIONS` deklarují `login-url`, `sync`, `sync-if-stale` a `sync/full`. Vynucení závisí na centrálním `CONSENT_ENFORCED`: výchozí konfigurace ve zdroji není důkazem běžícího prostředí. Čtení a odpojení nejsou touto bránou uzamčeny. Starší GET login ji nemá. [Podrobnosti souhlasů](../../technika/souhlasove-brany.md).

Připojovací a ruční synchronizační cesty navíc kontrolují serverovou konfiguraci Oury. Zdroj považuje integraci za nakonfigurovanou jen při současně neprázdném `OURA_CLIENT_ID` a `OURA_CLIENT_SECRET`; tato booleovská kontrola sama neověřuje registraci klienta, redirect URI ani dostupnost Oury. `login`, `login-url`, `sync` a `sync/full` bez ní vracejí HTTP 503 s `reason_code=oura_not_configured`. Status a odpojení zůstávají dostupné.

Autentizace, souhlas, validace a společný middleware mohou požadavek odmítnout před handlerem. Níže uvedený catch ve `sync-if-stale` proto negarantuje HTTP 200 pro všechny požadavky. Chybějící povinné query nebo nesprávný typ může vrátit validační HTTP 422; vynucovaný chybějící souhlas HTTP 403. Vlastní provozní limity společné vrstvy a transportní chyby se tímto routerem neruší.

Nejsou zde stránkované seznamy ani uživatelsky nastavované časové pásmo. Datum noci je kalendářní datum; časy připojení a dokončení jsou ISO texty, nikoli stáří měření. `null`, chybějící pole a nula mají níže uvedené různé významy. Příklady používají výhradně syntetická data.

<a id="api-9a4e6e31e724c2d3"></a>
## GET `/api/v1/oura/login`

**ID:** `API-9a4e6e31e724c2d3`. **Implementace:** `oura_login`. **Přístup:** přihlášený účet, DB a kontrola konfigurace; bez zdejší souhlasové dependency.

Bez těla a query vydá state svázaný s účtem a vrátí **302** s autorizační adresou v Location. Starší export OpenAPI uváděl implicitní 200/application/json; skutečné tělo vrací `RedirectResponse` 302. Nový state a případný úklid jsou vedlejší účinek i přes metodu GET. Opakování vydá další stav, nepokračuje automaticky v předchozím.

Prohlížeč musí získat odpovídající autentizaci této operace. Prosté otevření řetězce z mobilního `getLoginUrl` nepřenáší bearer hlavičku mobilu; současná mobilní cesta proto získává adresu přes následující POST. Selhání tvorby URL nemá vlastní catch handleru. Chybějící ID nebo secret odmítne dependency před vydáním state.

<a id="api-f2b090e34eeed591"></a>
## POST `/api/v1/oura/login-url`

**ID:** `API-f2b090e34eeed591`. **Implementace:** `oura_login_url`. **Přístup:** účet, DB, kontrola konfigurace a deklarovaná brána integrací.

Bez těla a query vytvoří state a vrátí HTTP 200 s `authorize_url: string`. Tuto adresu lze otevřít v externím prohlížeči; obsahuje vazbu OAuth průchodu, nejde o trvale veřejný odkaz. Opakování vytváří další state. Ani vydaná URL neznamená dokončené připojení.

```json
{"authorize_url":"https://oauth.example.invalid/authorize?state=SYNTHETIC-NONFUNCTIONAL-STATE"}
```

State se spotřebuje v callbacku. Primární větev ukládá do DB jen hash s providerem `oura` a desetiminutovou expirací. Při libovolné chybě vydání v DB se po pokusu o rollback vrátí podepsaný fallback `s1.userId.exp.nonce.hmac`, který lze ověřit po restartu i na jiném workeru. Jednorázovost fallbacku je nejprve procesová a následně se její hash zapisuje do DB pod providerem `oura_signed_used`; při jiné než integritní chybě tohoto zápisu je ochrana výslovně jen procesová. Mobil čte výsledek jako striktní String, bez vlastní validace URL. [Přesný formát a poruchové větve](../../technika/oura-provider-auth.md#state-identita-callbacku-a-jednorazove-pouziti).

<a id="api-ecd4747c52014fec"></a>
## GET `/api/v1/oura/callback`

**ID:** `API-ecd4747c52014fec`. **Implementace:** `oura_callback`. **Přístup:** bez bearer tokenu, povinný jednorázový state pro získání identity.

| Query | Povinnost a význam |
|---|---|
| `code` | Povinný string autorizačního kódu; chybějící odmítne validace před tělem. |
| `state` | String s výchozím prázdným textem; bez platné vydané hodnoty se výměna neprovede. |

Bez těla. Pokud Oura není na serveru nakonfigurovaná, callback vrátí HTML **503** a state před návratem nespotřebuje. Jinak neplatný, použitý nebo prošlý state vrátí HTML **400**. Platný state se nejprve spotřebuje, poté `exchange_code` spojí autorizaci s určeným účtem. Úspěch vrátí HTML **200**, výjimka výměny pevnou chybovou stránku **400**. Spotřebovaný state se při neúspěchu neobnoví; opakování stejného callbacku proto není idempotentní pokračování a nový pokus začíná v mobilu.

Stránka sama neotevírá mobil ani nezajišťuje první úspěšný sync. Text „Data se začnou synchronizovat“ je informací průchodu, nikoli naměřeným výsledkem přenosu. Pomocná šablona vkládá message bez escapování; nynější volající předávají pevné vnitřní texty. Kód ani state nepatří do veřejných příkladů ze skutečného účtu. Aplikační filtr je rediguje ve známém pěticovém tvaru uvicorn access záznamu, pokud název query klíče odpovídá surovému rozpoznávanému tvaru; `_redact_query` název pouze ořízne a převede na malá písmena, bez URL decoding. Neznámý tvar navíc nemá `state` v podezřelém regexu a nginx nemá zvláštní Oura log format; univerzální skrytí ve všech proxy, kódováních názvu a logovacích tvarech není doloženo.

<a id="api-d30bd056c2482062"></a>
## GET `/api/v1/oura/status`

**ID:** `API-d30bd056c2482062`. **Implementace:** `oura_status`. **Přístup:** účet, DB; bez brány integrací. Bez těla a query; běžná odpověď HTTP 200.

Bez tokenového řádku vrátí `connected=false` a vždy také `configured`; při `configured=false` doplní `reason_code=oura_not_configured`. S řádkem odpověď zahrnuje:

| Pole | Význam |
|---|---|
| `connected: true` | Integrace je v DB nastavená, nikoli potvrzení funkčního stažení. |
| `configured` | Oba řetězce client ID a client secret jsou pravdivé; nejde o síťovou ani poskytovatelskou zkoušku. |
| `reason_code` | Jen při `configured=false`: `oura_not_configured`. |
| `expires_at`, `updated_at` | ISO časy z tokenového řádku; nejsou datem poslední noci. |
| `scopes` | Uložený nullable řetězec udělených oprávnění. |
| `granted_scopes` | Seznam ze split podle mezer; při chybějícím scopes prázdný. |
| `spo2_authorized` | Bool podle podřetězce spo2 v oprávnění, bez ohledu na velikost písmen. |
| `needs_reconnect` | Bool od autentizační služby. |
| `connection_state` | `needs_reconnect` nebo `ok`, odvozeno ze stejného výsledku. |

Access ani refresh token se nevracejí. Samotný GET neprovádí sync ani obnovení tokenu. Při opakování znovu čte DB; mobilní `getStatus` zde nemá cache. Současný `OuraStatus.fromJson` nepřebírá serverová pole `configured` ani `reason_code`; karta proto z této odpovědi nezobrazí jejich přesnou větu. `createLoginUrl` transportní chybu pouze propustí a widget ji zachytí jako obecnou chybu. Ostatní chybějící podporovaná pole zůstávají neznámá podle [kompatibilních pravidel](../../technika/oura-pripojeni-a-klient.md).

<a id="api-ca3b25a3e08c475c"></a>
## POST `/api/v1/oura/disconnect`

**ID:** `API-ca3b25a3e08c475c`. **Implementace:** `oura_disconnect`. **Přístup:** účet a DB, bez souhlasové brány pro cestu ven.

Bez těla a query. Čeká na `oura_auth_service.disconnect` pro vlastní účet; úspěšná odpověď je **204 bez těla**. Handler sám nemaže historická zdravotní měření. Rozsah uložení a odpojení vlastní služba; router nepřidává univerzální záruku idempotence. Výjimka služby zde není zachycena. Po opakovaném pokusu je pro uživatele rozhodující nově načtený status, nikoli samotné klepnutí.

Mobilní metoda neparsuje tělo, sama nečistí cache tří odznaků a chybu předává. Volba Nepoužívám v jiné části aplikace není touto operací.

<a id="api-07ab48955395a2e9"></a>
## POST `/api/v1/oura/sync`

**ID:** `API-07ab48955395a2e9`. **Implementace:** `oura_sync`. **Přístup:** účet, DB, deklarovaná brána integrací. Bez těla a query.

Nejprve v těle vynutí serverovou konfiguraci a při jejím chybění vrátí 503. Potom volá `sync_oura_data(days_back=3, force=True)` a beze změny vrací výsledek služby. Běžný návrat má HTTP 200, ale musí se číst status a dílčí errors. Vynucení obchází běžnou časovou brzdu služby; neznamená obejití autorizace ani limitů poskytovatele. Handler nemá vlastní catch.

Opakování znovu vyvolá službu a její zápisy. Její deduplikace a commit jsou popsány v [synchronizaci](../../technika/oura-synchronizace.md); router neposkytuje transakci přes celý cloudový průchod ani společný zámek pro souběžné HTTP požadavky. `days_back` určuje posun začátku data vůči koncovému místnímu dni, nikoli prostý počet přesně zahrnutých půlnocí poskytovatele.

<a id="api-a53eac17943422c2"></a>
## POST `/api/v1/oura/sync-if-stale`

**ID:** `API-a53eac17943422c2`. **Implementace:** `oura_sync_if_stale`. **Přístup:** účet, DB, deklarovaná brána integrací. Bez těla a query. [Podrobná samostatná reference](../oura-synchronizace.md).

Bez tokenového řádku vrací `status=not_connected` bez kontroly konfigurace. S tokenovým řádkem a chybějící Oura konfigurací vrací HTTP 200 s `status=error, reason=oura_not_configured` a cloud nevolá. Jinak je-li procesová značka dokončení mladší než 1200 sekund, vrací `status=fresh` a ISO `last_sync_at`, bez stažení. Přesně dvacet minut už připouští `sync_oura_data(days_back=2, force=True)`. Budoucí značka je rovněž fresh. Značka se týká dokončeného pokusu, nikoli stáří spánku, a není společná všem workerům ani trvalá přes restart.

Běžná výjimka uvnitř handleru vyvolá warning, pokus o rollback a odpověď `status=error, reason=<jméno typu výjimky>`. Tělo proto může vrátit HTTP 200 s neúspěchem; nechrání však chyby před jeho vstupem. Rollback nevrací už dříve dokončený commit služby. Kontrola stáří a následný sync nejsou jediná uzamčená operace; souběžné požadavky mohou oba začít.

Mobil se starším backendem při HTTP 404 vrací null a ladicí zprávu. Ostatní chyby vyhodí volajícímu; není to obecný fallback pro libovolné selhání.

<a id="api-c36e3dce83e31f62"></a>
## POST `/api/v1/oura/sync/full`

**ID:** `API-c36e3dce83e31f62`. **Implementace:** `oura_sync_full`. **Přístup:** účet, DB, deklarovaná brána integrací.

Bez těla. Po úspěšné kontrole konfigurace router přijme query `days: int` s výchozí hodnotou 90 a předá `days_back=min(days,365), force=True`. Horní mez je 365; **spodní mez zde není**. Nulu nebo záporné číslo předá službě, což není potvrzení smysluplného ani poskytovatelem přijímaného okna. Nečíselný vstup odmítá validace.

Výsledek a výjimky služby nepřekládá; běžný HTTP návrat používá stejný slovník jako ruční sync. Opakování vyvolá další vynucený backfill. Ukládání a případné částečné výsledky určuje původní služba, nikoli samostatná transakce routeru.

## Společný slovník výsledku synchronizace

| Pole / stav | Význam a kompatibilita |
|---|---|
| `status=completed` | Služba nevrátila dílčí chyby; samotný stav nezaručuje nový záznam. |
| `status=partial`, `errors` | Kategorie se zpracovaly jen částečně; mapa nese jejich chyby. Také při všech nulových počtech může být dokončení zaznamenáno. |
| `status=skipped`, `reason` | Běh byl přeskočen, nepovažovat za čerstvé měření. |
| `status=error`, `reason` / `message` | Neúspěch ve validní datové odpovědi, odlišný od HTTP/transportní chyby. |
| `sleep`, `readiness`, `heartrate`, `spo2` | Int počty zpracovaných řádků; nula není nulová hodnota zdraví. Mobil chybějící int doplní nulou. |
| `latest_measurement_at` | Nullable čas nejnovějšího měření podle služby. Mobilní OuraSyncResult jej neuchovává. |
| `last_sync_at` | ISO čas procesového dokončení v odpovědi fresh, nikoli datum noci. Mobil jej neuchovává. |

```json
{"status":"partial","sleep":1,"readiness":0,"heartrate":0,"spo2":0,"errors":{"spo2":"synthetic_unavailable"},"latest_measurement_at":null}
```

Mobil má `isFullSuccess` pouze pro completed s prázdnou errors. `isPartial` je true také při neprázdné errors nezávisle na statusu. `stahlNovaData` je true pro completed/partial i při nulách; slouží k obnově zobrazení. Zpráva preferuje reason před message. Neznámé nové statusy se samy nepovažují za úspěch.

<a id="api-7ab02e88fc0c957c"></a>
## GET `/api/v1/oura/latest`

**ID:** `API-7ab02e88fc0c957c`. **Implementace:** `oura_latest`. **Přístup:** účet, DB; bez brány integrací. Bez těla a query, běžný HTTP 200.

Dva samostatné dotazy vyberou poslední vlastní spánek a readiness podle data sestupně. Bez obou vrátí `available=false`, jinak:

| Pole | Typ, jednotka a neznámo |
|---|---|
| `available` | True při existenci aspoň jednoho řádku; nepotvrzuje všechny metriky ani čerstvost. |
| `sleep_score`, `readiness_score` | Nullable bezrozměrné skóre příslušného řádku. |
| `temperature_deviation` | Nullable odchylka; GlucoBite používá °C, zaokrouhlí na dvě místa a zachová nulu. |
| `average_hrv` | Nullable noční HRV v ms, zaokrouhlená na jedno místo; přesnou nulu tato route změní na null. |
| `last_date` | ISO datum spánku, pokud existuje, jinak readiness. Není společným datem všech hodnot. |

Údaje mohou pocházet z různých nocí a není zde limit stáří. GET sám nic nestahuje ani nezapisuje. Mobil odpověď cachuje 90 sekund; nová odpověď stále může nést starou noc. [Příklad a původ jednotek](../../medicina/oura-hodnoty-a-stari.md).

<a id="api-77270bf21b0b4c97"></a>
## GET `/api/v1/oura/sick-day-check`

**ID:** `API-77270bf21b0b4c97`. **Implementace:** `oura_sick_day_check`. **Přístup:** účet, DB; bez brány integrací. Bez těla a query, běžný HTTP 200.

Deleguje `check_sick_day_indicators`. None převede na `detected=false`; tato jednoduchá odpověď nerozliší nedostatek dat od nezjištěných známek. Ostatní slovník předá beze změny. Obsahuje případně detected, severity, temp_deviation v °C, hrv_drop_pct/rhr_rise_pct v procentech, sleep_score/readiness_score, nadpis, text a kompatibilní recommended_actions. Nullable údaj není nula. Router neurčuje vlastní práh, baseline ani stáří vstupů.

Mobil upřednostní neprázdný oříznutý text a nadpis ze serveru. Bez textu použije současnou záložní větu; starší recommended_actions nesestavuje do odstavce. Samotný getter nadpisu nekontroluje detected. Čtení může být na mobilu 90 sekund cachované. Opakované čtení není nové měření ani nový sync a závěr není diagnóza. [Význam a omezení](../../medicina/oura-hodnoty-a-stari.md).

<a id="api-0b2db93373ec0985"></a>
## GET `/api/v1/oura/morning-strain`

**ID:** `API-0b2db93373ec0985`. **Implementace:** `oura_morning_strain`. **Přístup:** účet, DB; bez brány integrací. Bez těla a query, běžný HTTP 200.

Deleguje `calculate_morning_strain`. None převede na `available=false, reason=insufficient_data`; ostatní slovník zachová celý. Nedostupnost se proto může vrátit jako platný HTTP výsledek s reason `no_recent_night`, `insufficient_data` nebo `too_many_unknown_components`, případně s `last_date`, `date` a `unknown_components`.

Dostupný výsledek nese bezrozměrné score, risk_level, prediction, tip a components. Mobil zaokrouhlí číselné score na int, ale neověří rozsah 0–100. Z components vybere číselné value; chybějící nebo nečíselné zachová jako null. Jednotky jednotlivých složek se čtou podle jejich jmen a výpočetní služby, nepřevádějí se zde plošně na procenta. Datum noci se může lišit od dneška a jeho mobilní klasifikace je samostatné [kalendářní pravidlo](../../medicina/oura-hodnoty-a-stari.md#calc-oura-mobile-freshness).

GET sám nespustí cloudový sync a neurčuje nové množství inzulinu. Mobil jej může 90 sekund sdílet z cache. Textový komentář API o predikci není důkazem kalibrované pravděpodobnosti horší kompenzace.

## Ověření a návaznosti

Starší sada 52 kontrol se vztahuje k 16 tehdejším tělům routeru a nesmí být vydávána za nový běh současných 21 definic. Nové testové soubory staticky deklarují případy podpisu, ASCII formátu, TTL, konfigurace, redakce známého access tvaru a DB záznamu spotřeby; v této dokumentační práci se nespustily. Dekorátory, skutečné přihlášení, vynucení souhlasu, ASGI validace, cloud, nginx ani PostgreSQL nebyly nově vykonány.

[Podrobná reference funkcí](../../reference/backend/oura-router.md) · [Mobilní převody](../../reference/mobile/oura-klient.md) · [Evidence](../../vyvoj/overeni-dokumentace.md#overeni-oura-klient-router). Vlastník: backend / Oura. Dokumentace má významový přezkum a uvedené izolované kontroly; skutečné nasazení a telefonní průchod mají vlastní stav.


