# API — garmin_ciq

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Všech dvanáct operací současného routeru má výklad přístupu, polí, účinků, opakování a chyb podle původního kódu. Párování má 114 a přenos/zobrazení 142 izolovaných kontrol s výslovně popsanými náhradami prostředí; nejde o test živého serveru nebo zařízení. [Párovací protokol](../../technika/garmin-parovani-server.md) · [Přenos a zobrazované údaje](../../technika/garmin-ciq-prenos.md).

<a id="api-fd665ecce722ae25"></a>
## POST `/api/v1/garmin-ciq/data` — Kompatibilní push čtyř metrik

**ID:** `API-fd665ecce722ae25`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; provozní verze podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** get_current_user_device; společná autentizace dovoluje device přístup.

**Vstup:** Povinné JSON tělo, jednotlivé metriky i timestamp volitelné. Nejsou zde limity rozsahů/stáří nového batch.

**Výstup:** 200 s objektem status=saved a timestamp v ISO UTC.

**Schémata:** [GarminCIQDataRequest](../schema/GarminCIQDataRequest.md)

**Účinky:** Upsert user_id/timestamp do kompatibilní tabulky, COALESCE nové/prázdné hodnoty, commit. Kladný timestamp se použije, ostatní se nahradí now.

**Chyby:** 422 při chybě typové validace; extrémní kladný timestamp může vyvolat neobslouženou výjimku. Společná autentizace může vrátit odmítnutí přístupu.

**Opakování:** Stejný účet/čas nevytvoří další řádek, ale nové neprázdné hodnoty mohou přepsat dřívější. Bez časového údaje opakování používá nový now.

**Klient:** Starší widget a kompatibilní fallback.

[Podrobný průchod, jednotky a čas](../../technika/garmin-ciq-prenos.md) · [Reference definic](../../reference/backend/garmin-ciq-prenos.md) · [Uživatelský widget](../../uzivatel/garmin-widget.md). 142 izolovaných kontrol používá původní definice a RAM SQLite; navazující autentizace, CGM/statistiky/IOB a tokenové operace mají výslovné náhrady. Nejde o živý HTTP/zařízení test.

<a id="api-ca78bc2ce29c4d6a"></a>
## GET `/api/v1/garmin-ciq/latest` — Poslední metriky účtu pro telefon

**ID:** `API-ca78bc2ce29c4d6a`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; provozní verze podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** Uživatelský JWT přes get_current_user.

**Vstup:** Bez těla a parametrů; účet pochází z ověřeného přístupu.

**Výstup:** 200 s timestamp/source, čtyřmi plochými hodnotami, metrics, dashboard_metrics a dashboard_metrics_as_of. Vlastní value/time/age/unit/kind jedenácti slotů jsou popsány v technickém výkladu.

**Schémata:** Odpověď skládá handler; význam polí vysvětluje níže propojený technický výklad.

**Účinky:** Čtení posledních neprázdných základních metrik v48h; plochá pole omezuje rozestup 60min, podrobná mají jednotlivé časy. Bez základních metrik použije jediný poslední starší řádek.

**Chyby:** 404 No Garmin CIQ data při úplné absenci kompatibilních řádků; může nastat i při čerstvé jiné metrice v raw samples. Null jednotlivého pole není nula.

**Opakování:** Bez vlastního zápisu či commitu; další dotaz může mít nové stáří a nově přijatá data.

**Klient:** Mobilní přehled Garminu a dashboard.

[Podrobný průchod, jednotky a čas](../../technika/garmin-ciq-prenos.md) · [Reference definic](../../reference/backend/garmin-ciq-prenos.md) · [Uživatelský widget](../../uzivatel/garmin-widget.md). 142 izolovaných kontrol používá původní definice a RAM SQLite; navazující autentizace, CGM/statistiky/IOB a tokenové operace mají výslovné náhrady. Nejde o živý HTTP/zařízení test.

<a id="api-33215443e13e51a8"></a>
## GET `/api/v1/garmin-ciq/history` — Historie kompatibilních metrik

**ID:** `API-33215443e13e51a8`. **Stav dokumentace:** aktuální handler ručně staticky přezkoumán 29. října 2026. Stav nasazení určuje [evidence vydání](../../zmeny/vydani.md).

**Přístup:** Uživatelský JWT přes `get_current_user`; účet se bere z ověřeného přihlášení. Požadavek nevybírá jiný účet ani konkrétní hodinky.

**Vstup:** Bez JSON těla. `hours` je celé číslo 1–168 včetně, výchozí 24. Nepovinné `metric` přijímá přesně `heart_rate`, `body_battery`, `stress` nebo `steps`. Vynechání `metric` zachovává nefiltrovanou historii dosavadního klienta. Prázdný řetězec ani text `null` nejsou vynecháním parametru.

**Výstup:** HTTP 200 se seznamem [GarminCIQReadingResponse](../schema/GarminCIQReadingResponse.md); prázdný seznam je platný výsledek. Časy jsou vzestupně, při stejném čase není další pořadí předepsáno. `metric` filtruje řádky, nikoli pole odpovědi: i s `metric=stress` odpověď obsahuje timestamp a všechny čtyři kompatibilní metriky. Jiné metriky řádku mohou být `null`.

**Účinky:** SELECT podle přihlášeného účtu a `timestamp >= nyní UTC − hours`, dolní hranice včetně. Při `metric` se přidá pouze odpovídající sloupec `IS NOT NULL`; číselná nula zůstává. Žádný vlastní zápis, commit, agregace nebo dopočet chybějící hodnoty. Dotaz nemá horní mez času, stránkování ani limit počtu řádků; nevrací všech jedenáct raw metrik.

**Chyby:** FastAPI vrací 422 při neplatném typu či rozsahu `hours` a při jiné hodnotě `metric`, včetně odlišných velkých písmen, prázdné hodnoty a textu `null`. Uplatní se společná autentizace a případné chyby DB. Přímé volání Python handleru není HTTP validace; oba Query parametry je třeba předat jako hodnoty, pro nefiltrovanou větev `metric=None`.

**Opakování a klient:** Čtení nemění uložené hodnoty. Posuvné okno a mezitím přijatá data mohou změnit odpověď. Mobilní `GarminDashboardPage._fetchGarminHistory` nyní zasílá jen `hours`, takže tento nový filtr automaticky nepoužívá. Kompatibilní historie může slučovat metriky více instalací stejného účtu ve stejném čase.

**Syntetický příklad:** `GET /api/v1/garmin-ciq/history?hours=6&metric=stress` ponechá řádek se stresem 0 a vyřadí řádek se stresem`null`, i když má tep 72. Nejde o filtrování podle zdravotního prahu.

[Podrobný průchod, jednotky a čas](../../technika/garmin-ciq-prenos.md) · [Reference handleru](../../reference/backend/garmin-ciq-prenos.md#symbol-f9b2a6ad524a36cb) · [Uživatelský widget](../../uzivatel/garmin-widget.md). Současný filtr byl ověřen pouze statickým čtením. Dřívějších 142 izolovaných kontrol má vlastní starší zdrojový rozsah a není novým důkazem běhu této změny; test1967 byl přečten, nikoli spuštěn.

<a id="api-f3e43b45cbec049b"></a>
## POST `/api/v1/garmin-ciq/pair-code` — Vydání kódu starší cesty

**ID:** `API-f3e43b45cbec049b`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; nasazení podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** Uživatelský JWT; 10 vydání za minutu na IP. Limity jsou v paměti procesu, nikoli automaticky společné mezi workery.

**Vstup:** Bez těla požadavku.

**Výstup:** [PairCodeResponse](../schema/PairCodeResponse.md). Standardní úspěch 200.

**Význam a změna stavu:** Služba odstraní prošlé řádky a nepotvrzené kódy tohoto účtu, uloží nový legacy kód a commitne. Výchozí platnost 600 sekund.

**Chyby:** Chybějící/neplatné přihlášení řeší společná autentizace, limit 429. Tato cesta nemá vlastní retry integrity chyby. Společná autentizace a transport mohou přidat další chyby.

**Opakování a zotavení:** Každé úspěšné opakování ruší předchozí nepotvrzený kód účtu; není idempotentní.

**Klient:** Starší widget/kompatibilní klient.

**Důkaz a souvislosti:** [Celý protokol, časové hranice a 114 izolovaných kontrol](../../technika/garmin-parovani-server.md), [reference původních definic](../../reference/backend/garmin-parovani.md), [návod](../../uzivatel/garmin-parovani.md). Kontroly používají RAM SQLite a výslovné náhrady tokenů/autentizace; nepotvrzují živou integraci. Starší create_pair_code a pair_device byly při tvorbě dokumentace přezkoumány staticky, jejich podpůrné služby také izolovaně vykonány.

<a id="api-d556b1e0deec7c0f"></a>
## POST `/api/v1/garmin-ciq/pair` — Výměna staršího kódu za přístup

**ID:** `API-d556b1e0deec7c0f`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; nasazení podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** Bez uživatelského JWT; 5 pokusů za 15 minut na IP. Limity jsou v paměti procesu, nikoli automaticky společné mezi workery.

**Vstup:** [PairRequest](../schema/PairRequest.md); povinné JSON tělo.

**Výstup:** [PairResponse](../schema/PairResponse.md). Standardní úspěch 200.

**Význam a změna stavu:** Spotřebuje legacy kód a získá jeho účet. Poté ověří aktivitu účtu, odvolá předchozí tokeny stejné instalace a vydá nový přístup. Kód je smazaný v předchozí transakci.

**Chyby:** Neplatný, prošlý či spotřebovaný kód nebo neaktivní účet: 400 invalid_code. Neplatné tělo 422; limit 429. Výjimka při vydání tokenu se touto větví nevrací na nový párovací kód. Společná autentizace a transport mohou přidat další chyby.

**Opakování a zotavení:** Druhá spotřeba stejného kódu neuspěje. Při ztrátě odpovědi či následné chybě je potřeba nový kód.

**Klient:** Starší widget/kompatibilní klient.

**Důkaz a souvislosti:** [Celý protokol, časové hranice a 114 izolovaných kontrol](../../technika/garmin-parovani-server.md), [reference původních definic](../../reference/backend/garmin-parovani.md), [návod](../../uzivatel/garmin-parovani.md). Kontroly používají RAM SQLite a výslovné náhrady tokenů/autentizace; nepotvrzují živou integraci. Starší create_pair_code a pair_device byly při tvorbě dokumentace přezkoumány staticky, jejich podpůrné služby také izolovaně vykonány.

<a id="api-6ef03a7edd78ae18"></a>
## POST `/api/v1/garmin-ciq/pair-init` — Vydání kódu na hodinkách

**ID:** `API-6ef03a7edd78ae18`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; nasazení podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** Bez uživatelského JWT; 6 vydání za 10 minut na IP. Limity jsou v paměti procesu, nikoli automaticky společné mezi workery.

**Vstup:** [PairInitRequest](../schema/PairInitRequest.md); povinné JSON tělo.

**Výstup:** [PairInitResponse](../schema/PairInitResponse.md). Standardní úspěch 200.

**Význam a změna stavu:** Odstraní prošlé a nepotvrzené řádky téhož zařízení; vytvoří nový řádek bez účtu a potvrzení. Platnost 300 sekund. Při IntegrityError nejvýše dva pokusy s rollbackem.

**Chyby:** Neplatné tělo, příliš dlouhé/prázdné device_id nebo legacy-app: 422. Limit 429. Druhá integrity chyba propaguje. Společná autentizace a transport mohou přidat další chyby.

**Opakování a zotavení:** Opakování nahradí nepotvrzený kód; potvrzený čekající řádek může zůstat. Není idempotentní.

**Klient:** Nepřipojený současný widget.

**Důkaz a souvislosti:** [Celý protokol, časové hranice a 114 izolovaných kontrol](../../technika/garmin-parovani-server.md), [reference původních definic](../../reference/backend/garmin-parovani.md), [návod](../../uzivatel/garmin-parovani.md). Kontroly používají RAM SQLite a výslovné náhrady tokenů/autentizace; nepotvrzují živou integraci. Starší create_pair_code a pair_device byly při tvorbě dokumentace přezkoumány staticky, jejich podpůrné služby také izolovaně vykonány.

<a id="api-35a24388eb87a438"></a>
## POST `/api/v1/garmin-ciq/pair-lookup` — Náhled zařízení před potvrzením

**ID:** `API-35a24388eb87a438`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; nasazení podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** Uživatelský JWT; 5 pokusů za 15 minut na IP a společně s confirm 10 za 15 minut na účet. Limity jsou v paměti procesu, nikoli automaticky společné mezi workery.

**Vstup:** [PairLookupRequest](../schema/PairLookupRequest.md); povinné JSON tělo.

**Výstup:** [PairLookupResponse](../schema/PairLookupResponse.md). Standardní úspěch 200.

**Význam a změna stavu:** Čte pouze dosud nepotvrzený nelegacy kód, vrací model, celé zbývající sekundy a HMAC pairing_id. Nepřiřazuje účet ani nemaže kód. Limiter mění počitadlo.

**Chyby:** Nenalezený, potvrzený, prošlý či kratší než jedna celá zbývající sekunda: 400 invalid_code. Neplatné tělo 422, limit 429. Společná autentizace a transport mohou přidat další chyby.

**Opakování a zotavení:** Opakované čtení samo nepřipojí hodinky, ale spotřebuje limit a vrátí kratší zbývající čas.

**Klient:** GarminPairApiClient / potvrzovací dialog telefonu.

**Důkaz a souvislosti:** [Celý protokol, časové hranice a 114 izolovaných kontrol](../../technika/garmin-parovani-server.md), [reference původních definic](../../reference/backend/garmin-parovani.md), [návod](../../uzivatel/garmin-parovani.md). Kontroly používají RAM SQLite a výslovné náhrady tokenů/autentizace; nepotvrzují živou integraci. Starší create_pair_code a pair_device byly při tvorbě dokumentace přezkoumány staticky, jejich podpůrné služby také izolovaně vykonány.

<a id="api-3b58522b881b6122"></a>
## POST `/api/v1/garmin-ciq/pair-confirm` — Potvrzení připojení k účtu

**ID:** `API-3b58522b881b6122`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; nasazení podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** Uživatelský JWT; 5 pokusů za 15 minut na IP a společně s lookup 10 za 15 minut na účet. Limity jsou v paměti procesu, nikoli automaticky společné mezi workery.

**Vstup:** [PairConfirmRequest](../schema/PairConfirmRequest.md); povinné JSON tělo.

**Výstup:** [PairConfirmResponse](../schema/PairConfirmResponse.md). Standardní úspěch 200.

**Význam a změna stavu:** Ověří pairing_id a podmíněným UPDATE přiřadí kódu přihlášeného uživatele/čas potvrzení. Po commitu ověří expiraci a prošlý řádek odstraní. Device token se v této operaci nevydává.

**Chyby:** Nesedící ASCII pairing_id nebo neplatný kód: 400 invalid_code; chybějící pole či délka mimo meze: 422; limit 429. Ne-ASCII pairing_id validací projde a vyvolá neobslouženou TypeError — přímo doloženo bez HTTP serveru. Společná autentizace a transport mohou přidat další chyby.

**Opakování a zotavení:** Druhé potvrzení neuspěje a nepřepíše vlastníka. Null model v úspěchu je legitimní.

**Klient:** Telefon po výslovném souhlasu uživatele.

**Důkaz a souvislosti:** [Celý protokol, časové hranice a 114 izolovaných kontrol](../../technika/garmin-parovani-server.md), [reference původních definic](../../reference/backend/garmin-parovani.md), [návod](../../uzivatel/garmin-parovani.md). Kontroly používají RAM SQLite a výslovné náhrady tokenů/autentizace; nepotvrzují živou integraci. Starší create_pair_code a pair_device byly při tvorbě dokumentace přezkoumány staticky, jejich podpůrné služby také izolovaně vykonány.

<a id="api-173ed455659d4bd9"></a>
## POST `/api/v1/garmin-ciq/pair-poll` — Vyzvednutí potvrzeného přístupu hodinkami

**ID:** `API-173ed455659d4bd9`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; nasazení podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** Bez uživatelského JWT; 90 dotazů za 5 minut na IP. Limity jsou v paměti procesu, nikoli automaticky společné mezi workery.

**Vstup:** [PairPollRequest](../schema/PairPollRequest.md); povinné JSON tělo.

**Výstup:** [PairResponse](../schema/PairResponse.md). Navíc 202 s JSON objektem status=pending; tato odpověď neobsahuje device_token.

**Význam a změna stavu:** Nepotvrzený platný kód stejného zařízení vrátí 202 a status pending. Potvrzený řádek smaže/commitne, potom vydá a registruje token pro aktivní účet; 200 obsahuje PairResponse.

**Chyby:** Jiná instalace, neplatný, prošlý nebo již vyzvednutý kód: 400 invalid_code. Neplatné tělo 422, limit 429. Chyba tokenové fáze neobnoví smazaný kód. Společná autentizace a transport mohou přidat další chyby.

**Opakování a zotavení:** Pending lze opakovat v mezích kvóty. Úspěšné vyzvednutí je jednorázové, ztracenou odpověď nelze získat opakováním stejného kódu.

**Klient:** Současný widget čekající na potvrzení.

**Důkaz a souvislosti:** [Celý protokol, časové hranice a 114 izolovaných kontrol](../../technika/garmin-parovani-server.md), [reference původních definic](../../reference/backend/garmin-parovani.md), [návod](../../uzivatel/garmin-parovani.md). Kontroly používají RAM SQLite a výslovné náhrady tokenů/autentizace; nepotvrzují živou integraci. Starší create_pair_code a pair_device byly při tvorbě dokumentace přezkoumány staticky, jejich podpůrné služby také izolovaně vykonány.

<a id="api-78515a204f28fab9"></a>
## POST `/api/v1/garmin-ciq/unpair` — Odvolání vlastního tokenu hodinek

**ID:** `API-78515a204f28fab9`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; provozní verze podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** get_device_context;10 pokusů za 15 minut/IP v paměti procesu.

**Vstup:** Bez těla s identitou k odvolání; user_id a jti pocházejí z ověřeného kontextu.

**Výstup:** 200 unpaired/revoked; revoked=false může znamenat chybějící evidovaný token.

**Schémata:** [UnpairResponse](../schema/UnpairResponse.md)

**Účinky:** revoke_by_jti pro vlastního uživatele a jti, potom commit. Nosič ověřil předání argumentů a commit s náhradou tokenové služby.

**Chyby:** 401 při neplatném nebo již odvolaném tokenu,429 při limitu. Síťové selhání nedokládá dokončenou revokaci.

**Opakování:** Cílový stav je odvolaný přístup. Další požadavek může být odmítnut 401 ještě před handlerem; nejde o záruku opakované 200.

**Klient:** Widget při odpojení před místním výmazem.

[Podrobný průchod, jednotky a čas](../../technika/garmin-ciq-prenos.md) · [Reference definic](../../reference/backend/garmin-ciq-prenos.md) · [Uživatelský widget](../../uzivatel/garmin-widget.md). 142 izolovaných kontrol používá původní definice a RAM SQLite; navazující autentizace, CGM/statistiky/IOB a tokenové operace mají výslovné náhrady. Nejde o živý HTTP/zařízení test.

<a id="api-165299570317da4e"></a>
## POST `/api/v1/garmin-ciq/batch` — Přenos vzorků a aktivit s potvrzenými kurzory

**ID:** `API-165299570317da4e`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; provozní verze podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** get_device_context; identita claimu má přednost před tělem.

**Vstup:** Povinné JSON tělo. metrics default{}, activities/widget_version volitelné; nejvýše 200 vzorků a20 aktivit podle handleru. Prázdná dávka povolená.

**Výstup:** 200 s accepted/duplicates/cursor/rejected, samostatnými počty aktivit a current včetně případného null.

**Schémata:** [BatchRequest](../schema/BatchRequest.md) [BatchResponse](../schema/BatchResponse.md)

**Účinky:** Raw INSERT DO NOTHING, zrcadlení čtyř metrik, aktivity v savepointu, kontakt/verze tokenu a commit; pak kurzory a doplňkové current. Chyba current už nevrátí commit vzorků.

**Chyby:** 400 batch_too_large nebo too_many_activities,422 při neplatném vnějším modelu. Běžná vadná položka jde do rejected. Overflow pomocníků aktivit může propagovat jako výjimka celého handleru.

**Opakování:** Unikátní klíče brání duplicitním řádkům. Odlišný opakovaný raw vzorek přesto může změnit kompatibilní kopii; aktivity se mohou obohatit/přepsat. Po ztracené odpovědi mohou být data už uložená.

**Klient:** Současný Connect IQ widget.

[Podrobný průchod, jednotky a čas](../../technika/garmin-ciq-prenos.md) · [Reference definic](../../reference/backend/garmin-ciq-prenos.md) · [Uživatelský widget](../../uzivatel/garmin-widget.md). 142 izolovaných kontrol používá původní definice a RAM SQLite; navazující autentizace, CGM/statistiky/IOB a tokenové operace mají výslovné náhrady. Nejde o živý HTTP/zařízení test.

<a id="api-04a2ca06b56b23a9"></a>
## GET `/api/v1/garmin-ciq/current` — Aktuální stav pro displej hodinek

**ID:** `API-04a2ca06b56b23a9`. **Stav dokumentace:** významově přezkoumáno 18. října 2026; provozní verze podle [evidence vydání](../../zmeny/vydani.md).

**Přístup:** get_device_context; pravidla skutečného podpisu a revokace jsou ve společné službě.

**Vstup:** Bez těla a query; všechny podklady z ověřeného účtu.

**Výstup:** 200 CurrentResponse, nebo 204 bez těla při chybějícím vybraném CGM. Jednotné jednotky pro glucose/cíle/průměr; null IOB/statistik neznamená 0.

**Schémata:** [CurrentResponse](../schema/CurrentResponse.md)

**Účinky:** Společný builder CGM/IOB/statistik. Při jti následně touch_last_seen a commit, i pro 204. Nespouští alarm a nepočítá doporučenou dávku.

**Chyby:** Společná autentizace a DB/transportní chyby. Část výpočtových výjimek vede k null doplňku, ale chyba touch/commit není obsloužena; obecná záruka degradované 200 není doložená.

**Opakování:** Čte aktuální podklady a může aktualizovat kontakt zařízení. Výsledek není pevný snapshot; statistiky mají vlastní krátkou cache.

**Klient:** Widget, pokud nemá použitelný current z odpovědi dávky.

[Podrobný průchod, jednotky a čas](../../technika/garmin-ciq-prenos.md) · [Reference definic](../../reference/backend/garmin-ciq-prenos.md) · [Uživatelský widget](../../uzivatel/garmin-widget.md). 142 izolovaných kontrol používá původní definice a RAM SQLite; navazující autentizace, CGM/statistiky/IOB a tokenové operace mají výslovné náhrady. Nejde o živý HTTP/zařízení test.

## Doplňky current: delta a series

GET `/api/v1/garmin-ciq/current` i přiložené current v POST `/api/v1/garmin-ciq/batch` používají rozšířený [CurrentResponse](../schema/CurrentResponse.md). Nové nullable delta/series mají výchozí None. Vypnutý GARMIN_CIFERNIK_DATA neprovádí grafový dotaz; při zapnutí vzniká delta z hlavního vybraného bodu a [36 oken série](../schema/CurrentSeries.md) z tříhodinového dotazu. Úplná absence hlavního CGM výběru stále vede k None/204 podle obalu.

[Samostatná specifikace](../../technika/garmin-cifernik-server.md) uvádí reference delty 3–7 minut, pořadí výpočtu a zaokrouhlení, null/0, kvalitu, společný limit 200 řádků i zachycené chyby. Nových 64 izolovaných případů a odvození dvou schémat nepotvrzují živý HTTP požadavek, autentizaci nebo nové nasazení. Původních 142 kontrol se do nich nepřičítá podruhé.

## Čas bolusu v current

GET current i BatchResponse.current mají aditivní volitelné `last_bolus_ago_s`, integer/null v sekundách. [Přesný výběr dávky a chybové větve](../../technika/garmin-posledni-bolus.md) rozlišují rychlý inzulín, neznámý bolus, platnou nulu, stáří podkladů IOB a chybějící CGM. Nemění se oprávnění, registrace nebo transakční hranice endpointů. Nevzniká nový endpoint a změna sama nepřepíná rozhraní hodinek.
