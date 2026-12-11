# Obnova a platnost serverového přihlášení

[Reference](../README.md) · [Celá autentizace](autentizace.md) · [Technický průchod](../../technika/platnost-prihlaseni-server.md) · [API](../../api/autentizace.md)

Vlastník: správci backendu. Platnost: [centrální přehled vydání](../../zmeny/vydani.md). Deset symbolů U9 včetně změněné třídy a schématu. Ověření 17. října 2026: 137 izolovaných kontrol; původní AST, Pydantic, FastAPI ASGI a syntetická SQL databáze v paměti. Celá aplikace, živý účet ani PostgreSQL souběh nebyly spuštěny.


**Platnost dotčených modulů:** `backend/routers/auth.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022).

## Modul `backend/services/auth_service.py`

<a id="symbol-135b5a5acf74b484"></a>
### `_jako_utc`

**ID:** `SYMBOL-135b5a5acf74b484` · **Umístění:** `backend/services/auth_service.py:146`

```python
_jako_utc(dt: datetime) -> datetime
```

Doplní UTC pásmo na datum, které pásmo nemá, aby se časy platnosti daly porovnat.

**Vstupy, výsledek, účinky a meze:** Naivní datetime vrátí přes replace(tzinfo=UTC), aware objekt vrátí beze změny. Neprovádí kontrolu budoucnosti ani převod aware data do UTC. Bez I/O; používá iso_utc, výpočet posunu a AuthService.refresh.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).

<a id="symbol-e1cd4cc5ed1fb768"></a>
### `iso_utc`

**ID:** `SYMBOL-e1cd4cc5ed1fb768` · **Umístění:** `backend/services/auth_service.py:151`

```python
iso_utc(dt: datetime) -> str
```

Převede datum platnosti na jednotný text ISO 8601 v UTC.

**Vstupy, výsledek, účinky a meze:** Použije _jako_utc, potom astimezone(UTC).isoformat(); vrací string s +00:00, případně mikrosekundami. Neplatný typ chybu propustí. Používají login/refresh router a log služby.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).

<a id="symbol-15833be4e261e3a5"></a>
### `posunuta_platnost_refresh_tokenu`

**ID:** `SYMBOL-15833be4e261e3a5` · **Umístění:** `backend/services/auth_service.py:156`

```python
posunuta_platnost_refresh_tokenu(*, soucasna: datetime, vytvoren: datetime, ted: datetime, platnost_dni: int, strop_dni: int) -> datetime
```

Vypočítá posuvný konec platnosti relace a zachová její dosavadní pozdější konec.

**Vstupy, výsledek, účinky a meze:** Pojmenované vstupy soucasna, vytvoren, ted jsou datetime; platnost_dni a strop_dni počty dní. Kandidát je minimum ted+platnost_dni a vytvoren+strop_dni. Návrat je maximum kandidáta a současného konce po doplnění UTC. Dosavadní hodnota za stropem se nezkrátí. Funkce sama neověřuje, zda token platí, ani meze nastavení; extrémní hodnoty mohou vyvolat OverflowError. Čistá funkce pro AuthService.refresh, bez I/O.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).

<a id="symbol-7cb06e70d90d318b"></a>
### `AuthService`

**ID:** `SYMBOL-7cb06e70d90d318b` · **Umístění:** `backend/services/auth_service.py:181`

```python
AuthService()
```

Řídí serverovou identitu a životní cyklus přihlášení nad jednou předanou databázovou session.

**Vstupy, výsledek, účinky a meze:** Vlastní db, UserRepository, RefreshTokenRepository a AuditRepository. Login vytváří novou relaci, refresh ověřuje a případně prodlužuje tutéž; registrace tvoří účet a profil, logout odvolává předloženou relaci, změna hesla odvolává refresh relace účtu. Neprovádí obecné odvolání access JWT ani všech Garmin zařízení. Jednotlivé metody mají odlišné transakce a chyby; ochrana neúspěšného prodloužení neplatí automaticky pro ostatní zápisy. Používá auth router a autentizační dependencies.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).

<a id="symbol-578be9857b46581c"></a>
### `AuthService.login`

**ID:** `SYMBOL-578be9857b46581c` · **Umístění:** `backend/services/auth_service.py:188`

```python
login(self, credentials: LoginRequest, request: Optional[Request]=None) -> tuple[str, str, datetime]
```

Ověří e-mail a heslo aktivního účtu, založí novou obnovovací relaci a vrátí oba tokeny i její konec platnosti.

**Vstupy, výsledek, účinky a meze:** Vstup LoginRequest a případně Request pro IP/UA. Neexistující účet či špatné heslo: audit neúspěchu, commit, log s maskovaným e-mailem (`mask_email`, ZK-5) a IP, 401 invalid_credentials; neaktivní účet: 401. Úspěch: vytvoří access JWT, náhodný refresh a expiry=now+refresh_token_expire_days, uloží token přes repository a audit, commitne a vrátí trojici (access, refresh, datetime). Roční strop se při loginu neuplatňuje. Úspěšný log nese user_id, ne e-mail; pole email_verified neblokuje přihlášení. Chyby zápisu/ověřování propouští; opakovaný úspěch tvoří další relaci. Používá router login.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).

<a id="symbol-026a956217cae5c0"></a>
### `AuthService.refresh`

**ID:** `SYMBOL-026a956217cae5c0` · **Umístění:** `backend/services/auth_service.py:600`

```python
refresh(self, refresh_token: str) -> tuple[str, datetime]
```

Vydá nový přístupový token pro platnou relaci a pokusí se posunout konec platnosti stejného obnovovacího tokenu.

**Vstupy, výsledek, účinky a meze:** Vstup plaintext refresh; get_valid vyhledá jeho neodvolaný neexpirovaný otisk, jinak 401 token_invalid. Chybějící/neaktivní vlastník: 401 invalid_credentials. Zapamatuje ID, vytvoří access JWT, spočítá nové datum (chybějící created_at nahradí now). Jen přísné prodloužení zapisuje a commituje. Chybu změny/commitu zachytí, pokusí se o rollback a vrátí staré datum; selhání rollbacku pohltí. Po rollbacku už nečte ORM objekty. Návrat (access, datetime); log má ID, příznak posunu a datum, varování pouze typ chyby. Chyby lookup/JWT/výpočtu se propouštějí. Bez rotace, nového řádku, row locku nebo garantovaného pořadí souběžných zápisů. Používá router refresh.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).

## Modul `backend/routers/auth.py`

<a id="symbol-4edf55b42200f09b"></a>
### `_nastav_refresh_cookie`

**ID:** `SYMBOL-4edf55b42200f09b` · **Umístění:** `backend/routers/auth.py:45`

```python
_nastav_refresh_cookie(response: Response, hodnota: str, vyprsi) -> None
```

Nastaví obnovovací cookie s délkou podle vráceného konce platnosti.

**Vstupy, výsledek, účinky a meze:** Response, hodnota tokenu a datetime vyprsi; návrat None. Max-Age=max(int((vyprsi-now).total_seconds()),0). Chyba výpočtu použije COOKIE_MAX_AGE=30 dní; samotné set_cookie není uvnitř try. HttpOnly, Secure, SameSite=strict a výchozí Path=/. Login předává nové tajemství, refresh stejnou vstupní cookie. Bez DB; chybné/naivní datum se může dostat do záložní větve.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).

<a id="symbol-ec13ff3dc5a35d5e"></a>
### `login`

**ID:** `SYMBOL-ec13ff3dc5a35d5e` · **Umístění:** `backend/routers/auth.py:163`

```python
login(credentials: LoginRequest, request: Request, response: Response, _rl: None=Depends(login_rate_limit), service: AuthService=Depends(_get_auth_service)) -> TokenResponse
```

Převede přihlašovací požadavek na JSON s přístupem a datem platnosti plus obnovovací cookie.

**Vstupy, výsledek, účinky a meze:** LoginRequest, Request, Response, služba a limiter 5/60 s/IP. Rozbalí trojici služby; přes _nastav_refresh_cookie nastaví tajemství a vrátí TokenResponse(access_token, refresh_expires_at=iso_utc(expiry)). Služba provedla commit před návratem. Pydantic může odmítnout vstup 422, služba přístup 401, limiter 429. JSON neobsahuje obnovovací token. Volají mobilní AuthApi a klient dohledu.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).

<a id="symbol-31fe1808688b20a7"></a>
### `refresh`

**ID:** `SYMBOL-31fe1808688b20a7` · **Umístění:** `backend/routers/auth.py:511`

```python
refresh(response: Response, refresh_token: Optional[str]=Cookie(None, alias=REFRESH_COOKIE), _rl: None=Depends(refresh_rate_limit), service: AuthService=Depends(_get_auth_service)) -> TokenResponse
```

Z cookie obnoví přístup a vrátí klientovi skutečné datum platnosti relace.

**Vstupy, výsledek, účinky a meze:** Response, volitelná cookie refresh_token, limiter 30/60 s/IP a AuthService. Chybějící/prázdná cookie: 401 token_invalid. Žádné čtení JSON tokenu ani použití Bearer. Rozbalí (access, expiry), nastaví stejnou cookie podle expiry a vrátí TokenResponse s UTC textem. Při neúspěšném prodloužení může být 200 se starým datem. Chyba služby předchází nastavení cookie. Volají mobilní AuthApi, pozadí a dohled; opakování může prodloužit platnost, nerotuje tajemství.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).

## Modul `backend/schemas/auth.py`

<a id="symbol-7c653b21833baa8c"></a>
### `TokenResponse`

**ID:** `SYMBOL-7c653b21833baa8c` · **Umístění:** `backend/schemas/auth.py:59`

```python
TokenResponse(BaseModel)
```

Popisuje JSON odpověď přihlášení a obnovy včetně volitelného konce obnovovací relace.

**Vstupy, výsledek, účinky a meze:** Povinný access_token:string; token_type:string default bearer; refresh_expires_at:string nebo null default null. Nevynucuje formát ISO, budoucnost ani souvislost s exp uvnitř JWT; UTC formát vytváří router. Neobsahuje obnovovací tajemství, to je v cookie. Bez I/O. Chybějící datum umožňuje kompatibilitu klienta, neznamená neomezenou platnost.

**Souvislosti:** [Vztah tokenů, pravidlo posunu, chyby a konfigurace](../../technika/platnost-prihlaseni-server.md); [ostatní metody autentizace](autentizace.md) a [odhlášení](odhlaseni.md).
