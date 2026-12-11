# Podmíněná synchronizace Oury

[API rozcestník](README.md) · [Všechny operace Oury](operace/oura.md) · [Průchod serverem a mobilem](../technika/oura-synchronizace.md) · [Návod](../uzivatel/oura.md)

**POST /api/v1/oura/sync-if-stale** je registrovaný v současném backendovém zdroji; jeho zavedení pochází z 1.41.0 a je i v backendu 1.56.0 (nasazen 18. 11. 2026) (revize `1dae80729`, od 18. 11. 2026; dříve mimo jiné v 1.55.1, `d240ba394`, nasazeném 12. 11. 2026, a v 1.55.0, `ca77f873d`, 10. a 11. 11.); podrobnosti rozlišuje [evidence vydání](../zmeny/vydani.md). Bez těla, query parametrů nebo ručně zvoleného účtu; identitu určuje get_current_user. Trasa používá get_db a stejnou deklarovanou souhlasovou dependency jako ruční sync. [Souhlasové brány](../technika/souhlasove-brany.md) vysvětlují její skutečný provozní režim. Následující chybové zacházení je uvnitř handleru; neplatné přihlášení nebo chyba middleware se tím nemění na HTTP 200.

## Odpověď a účinek

| Podmínka | Tělo úspěšného HTTP návratu | Účinek |
|---|---|---|
| Účet nemá řádek OuraToken | status=not_connected | Bez stažení |
| Existuje řádek a procesní poslední dokončení je mladší než 1200 s | status=fresh, last_sync_at v ISO formátu | Bez stažení |
| Žádná časová značka nebo stáří nejméně 1200 s | Výsledek původní služby, například completed/partial/error | sync_oura_data s days_back=2, force=True |
| Běžná výjimka uvnitř těla | status=error, reason=třída výjimky | Warning a pokus o rollback; jeho další chyba se potlačí |

Úvodní dotaz filtruje user_id, ale ne is_active a expiraci tokenu. Existence řádku proto není totéž co funkční připojení. Vynucené stažení dále používá vlastní tokenovou službu. Fresh je stáří posledního dokončeného pokusu v paměti procesu, nikoliv stáří spánku nebo tepu. Budoucí časová značka rovněž splní podmínku „mladší než 1200 s“.

Běžný výsledek stažení má status, počty sleep/readiness/heartrate/spo2, latest_measurement_at a při dílčích chybách errors. Chybový návrat může mít reason a message. Struktura není pevně vymezena response modelem. Nula v počtu není nulová fyziologická hodnota a completed s nulami neprokazuje nové měření. Mobilní model časová pole neuchovává.

## Opakování, souběh a chyby

Endpoint ukládá přes původní službu; nejde o čistě čtecí operaci. Parametr force obchází její automatickou brzdu, protože endpoint provedl vlastní kontrolu stáří. Kontrola a stažení nejsou chráněné jedním per-user zámkem. Dva současné stale požadavky mohou oba začít stažení.

Časová paměť je vlastní procesu; restart nebo jiný worker ji nesdílí. Completed i partial nastavují dokončení po commitu, také při nulových počtech. Rollback z chybového handleru nemůže vrátit dřívější úspěšný commit. Vnější CancelledError propaguje. Tvrzení „nikdy 500“ proto nelze rozšířit na všechny dependency a chyby celé HTTP cesty.

Starší backend trasu nemá. Mobilní syncIfStale při Dio 404 vrací null a jen debug záznam; ostatní chyby předá koordinátoru, který je zachytí. Ruční POST /sync zůstává samostatnou operací s days_back=3 a force=True.

## Ověření

Původní handler byl vykonán přímo s řízeným účtem a paměťovou session. Serverové dokumentační ověření má 107 kontrol včetně nepřipojení, přesné hranice stáří, chyb, rollbacku a dvou současných požadavků; mobilní ověření má 58 kontrol. Nevydáváme je za HTTP autentizační zkoušku, cloudový přenos nebo skutečné uložení v PostgreSQL.

**Vlastník:** backendová integrace Oura. **Stav dokumentace:** významový přezkum a izolované kontroly uvedené větve. **Produktový stav:** registrováno v současném zdroji a zahrnuto v doloženém vydání; nové živé měření cesty se neprovádělo. [Nasazení](../zmeny/vydani.md) a telefonní ověření jsou samostatné důkazy.
