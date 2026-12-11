# Autentizace, relace a tokeny zařízení

[Ověření e-mailu a jeho HTML výsledek](overeni-emailu.md) popisují odkaz bez přihlášení. UserRead vydává stav ověření v odpovědi aktuálního účtu.

[Reference](../README.md) · [Přístup a ochrana dat](../../technika/bezpecnost.md) · [Kryptografie a limity](bezpecnost-zaklad.md) · [API přihlášení](../../api/autentizace.md)

Vlastník: správci backendu a klientů. Vydání: [snímek V1](../../zmeny/vydani.md). Významová reference všech vlastních symbolů devíti modulů. Kontrola základního balíku 7.10.; změna odhlášení U7 ověřena 15.10. Porovnání AST ostatních deklarací dotčených modulů neukázalo změnu; otisky a rozsah jsou v pracovní evidenci. Příklady běžného toku a chyb jsou v připojené API kapitole. Vybrané syntetické kontroly služby a bezpečnostních helperů jsou doložené; živá DB, skutečný login ani penetrační test provedeny nebyly.

Router odpovídá za HTTP kontrakt, služba za rozhodnutí a commit, repozitář za konkrétní dotaz. Výjimka z jedné vrstvy může být převedena globálním handlerem. Časy vznikají v UTC; jejich zobrazení klientem je další krok. Hodnoty hesla a tokenu v příkladech jsou výhradně syntetické.



**Platnost dotčených modulů:** `backend/routers/auth.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022).

## Modul `backend/routers/auth.py`


<a id="symbol-b39144ec722ede6c"></a>

### `_get_auth_service`

Identita `SYMBOL-b39144ec722ede6c`.

```python
_get_auth_service(db: AsyncSession=Depends(get_db)) -> AuthService
```

Z injektované AsyncSession vytvoří AuthService. Vrací službu se stejnou session; nepřipojuje nový účet ani nevykonává přihlášení.

**Účinky, čas a chyby:** Bez vlastního DB dotazu/commitu; dependency get_db spravuje životnost session.

**Návaznosti a použití:** FastAPI Depends v přihlašovacích operacích; konstruktor služby sestaví repozitáře.


<a id="symbol-69e54c9e47ab4a48"></a>

### `get_current_user`

Identita `SYMBOL-69e54c9e47ab4a48`.

```python
get_current_user(credentials: Optional[HTTPAuthorizationCredentials]=Depends(bearer_scheme), db: AsyncSession=Depends(get_db))
```

Přijme volitelné HTTP Bearer credentials. Chybějící odmítne 401, jinak vrátí aktivního uživatele přes AuthService.

**Účinky, čas a chyby:** Čte JWT a DB. Device token je v běžné cestě zakázán. Přidává WWW-Authenticate do výjimky, ale globální handler vlastní hlavičky nepřenáší.

**Návaznosti a použití:** Běžné autentizované API; nejde o ověření vlastnictví konkrétního jídla nebo jiného řádku.


<a id="symbol-4243a1d3ae5f3bec"></a>

### `get_current_user_optional`

Identita `SYMBOL-4243a1d3ae5f3bec`.

```python
get_current_user_optional(credentials: Optional[HTTPAuthorizationCredentials]=Depends(bearer_scheme), db: AsyncSession=Depends(get_db))
```

Bez credentials vrací None; s credentials zkusí běžnou autentizaci a při jakékoli Exception rovněž vrací None.

**Účinky, čas a chyby:** Neodlišuje neplatné přihlášení od běžné chyby DB či jiné interní chyby. Nemá vlastní zápis; zrušení úlohy není běžná Exception.

**Návaznosti a použití:** Volitelné přihlášení, například při reportových cestách. Volající musí samostatně určit, co smí anonymní návštěvník.


<a id="symbol-818328e92da5726b"></a>

### `get_current_user_device`

Identita `SYMBOL-818328e92da5726b`.

```python
get_current_user_device(credentials: Optional[HTTPAuthorizationCredentials]=Depends(bearer_scheme), db: AsyncSession=Depends(get_db))
```

Stejný vstup jako běžná dependency, ale službě předá allow_device_token=True.

**Účinky, čas a chyby:** Chybějící/neplatný přístup 401; device JWT podléhá kontrole odvolání. Běžný JWT tato varianta rovněž přijímá.

**Návaznosti a použití:** Výslovně zaregistrované cesty pro zařízení; samotný helper nerozhoduje, která cesta je zařízení zpřístupněna.


<a id="symbol-0c855080b780558c"></a>

### `require_admin`

Identita `SYMBOL-0c855080b780558c`.

```python
require_admin(current_user=Depends(get_current_user))
```

Z výsledku běžné autentizace vrátí stejného uživatele, jen pokud getattr is_admin je pravdivé; jinak 403.

**Účinky, čas a chyby:** Bez dalšího DB zápisu. Neaktivní či nepřihlášený účet odmítá předchozí dependency.

**Návaznosti a použití:** Studijní pozvánky a další správní operace přes Depends.


<a id="symbol-ec13ff3dc5a35d5e"></a>

### `login`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-ec13ff3dc5a35d5e) popisuje platnost relace, návratové hodnoty a chybové větve.

<a id="symbol-dcc0f100c12f9aef"></a>

### `register`

Identita `SYMBOL-dcc0f100c12f9aef`.

```python
register(body: RegisterRequest, request: Request, _rl: None=Depends(register_rate_limit), service: AuthService=Depends(_get_auth_service))
```

Rozdělí registraci v tomto pořadí: první správce na úplně prázdném serveru (vždy, s kódem i bez něj), pozvánka domácnosti při zadaném kódu, veřejná registrace při enable_registration, studijní při study_mode, nakonec 403 pro zadaný nepoužitelný kód nebo 404 bez kódu. Na prázdném serveru se v `invite_code` čeká jednorázový [instalační kód](instalacni-kod.md); server s účty se v první větvi hned vrátí a další větve běží jako dřív. Pořadí s instalačním kódem je současný kód v repozitáři (R3-8), nikoli doložené nasazení 1.52.0.

**Účinky, čas a chyby:** Limit 5 pokusů za minutu/IP. Žádný access token ani cookie. Služby rozlišují nový/duplicitní účet, politiku hesla, instalační kód, vyhrazenou adresu a pozvánku. Odmítnutí prvního správce (403) ani další chyby služby se v handleru nezachytávají. Tělo se validuje před voláním.

**Návaznosti a použití:** AuthService.register_first_admin, register_household, register a register_study. Registrační formulář telefonu. Přijetí není dokladem zaslání e-mailu.

**Současný text a význam:** Vyřízené větve vracejí obecnou zprávu „Registrace přijata. Pokud je e-mail volný, přihlaste se svým heslem.“ Bez vyřízené větve se vrací 403 nebo 404.

<a id="symbol-e0e8d9ee48e383d0"></a>

### `_require_study_mode`

Identita `SYMBOL-e0e8d9ee48e383d0`.

```python
_require_study_mode() -> None
```

Při vypnutém study_mode vyvolá 404, jinak None.

**Účinky, čas a chyby:** Čte procesová settings bez I/O. Neskrývá samotnou registraci tras z OpenAPI.

**Návaznosti a použití:** Vytvoření a výpis studijních pozvánek po administrátorské autentizaci.


<a id="symbol-72b2184c5ed80ae8"></a>

### `create_study_invite`

Identita `SYMBOL-72b2184c5ed80ae8`.

```python
create_study_invite(body: StudyInviteCreateRequest, admin=Depends(require_admin), db: AsyncSession=Depends(get_db)) -> StudyInviteCreateResponse
```

Přijme poznámku/ttl_days a správce, vyžaduje studijní režim, deleguje tvorbu pozvánky a vrátí kód, poznámku a expiraci.

**Účinky, čas a chyby:** Commituje DB. Plaintext kód se předává v odpovědi; další výpis jej nevrací. Vlastní náhodnost/uložení otisku řeší study_invite_service.

**Návaznosti a použití:** Správa studijních účtů. Opakování vytvoří další pozvánku; není zde idempotency key.


<a id="symbol-04cf0cfd35bbaa74"></a>

### `list_study_invites`

Identita `SYMBOL-04cf0cfd35bbaa74`.

```python
list_study_invites(admin=Depends(require_admin), db: AsyncSession=Depends(get_db)) -> list[StudyInviteItem]
```

Správci ve studijním režimu vrátí všechny pozvánky sestupně podle vytvoření jako StudyInviteItem.

**Účinky, čas a chyby:** Pouze DB SELECT; žádné stránkování ani horní limit v této funkci. Nevrací plaintext kód ani jeho hash.

**Návaznosti a použití:** Dohled pozvánky a API správce. Klientské omezení počtu není totéž jako serverové stránkování.


<a id="symbol-31fe1808688b20a7"></a>

### `refresh`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-31fe1808688b20a7) popisuje platnost relace, návratové hodnoty a chybové větve.

<a id="symbol-9715d08639789cc2"></a>

### `logout`

Přijímá volitelný Bearer a obnovovací token z cookie nebo těla; po úspěšném návratu služby maže cookie. Přesné větve a chyby jsou v [aktuální referenci odhlášení](odhlaseni.md).


<a id="symbol-146fb5c7f887769a"></a>

### `me`

Identita `SYMBOL-146fb5c7f887769a`.

```python
me(current_user=Depends(get_current_user)) -> UserRead
```

Převede ověřeného uživatele přes UserRead.model_validate a vrátí veřejné schéma účtu.

**Účinky, čas a chyby:** Bez vlastního DB dotazu/zápisu; chyby validace výsledku nejsou ručně potlačeny. Heslový hash schéma neobsahuje.

**Návaznosti a použití:** Načtení identity po přihlášení; smlouva polí v API schématu UserRead.


<a id="symbol-cbe477612ec90dd2"></a>

### `DeviceTokenRequest`

Identita `SYMBOL-cbe477612ec90dd2`.

```python
DeviceTokenRequest(_BaseModel)
```

Pydantic tělo s device_type výchozí garmin_ciq a volitelným device_name.

**Účinky, čas a chyby:** Není enumem podporovaných zařízení a samo neověřuje fyzickou identitu hodinek; nemá I/O.

**Návaznosti a použití:** create_device_token; device_name se používá jako popis/model vydávaného tokenu.


<a id="symbol-27fdf6ae580d8649"></a>

### `DeviceTokenResponse`

Identita `SYMBOL-27fdf6ae580d8649`.

```python
DeviceTokenResponse(_BaseModel)
```

Pydantic odpověď obsahuje device_token, expires_in_days a device_type.

**Účinky, čas a chyby:** Validace/serializace bez I/O; token je přístupové tajemství, nepřenášet do veřejných ukázek.

**Návaznosti a použití:** Kontrakt vydání dlouhodobého přístupu zařízení.


<a id="symbol-ceba7d09ab2a1396"></a>

### `create_device_token`

Identita `SYMBOL-ceba7d09ab2a1396`.

```python
create_device_token(request: DeviceTokenRequest, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Z aktuálního běžného uživatele, typu a názvu vytvoří JWT na 365 dní s device_type, device_name a novým jti. Vrátí token/počet dní platnosti/typ.

**Účinky, čas a chyby:** Registruje vydaný token v DB a commituje. Každé opakování vydává další token; žádné automatické nahrazení starého v této cestě. Kryptografické/DB chyby se propouštějí.

**Návaznosti a použití:** Starší přímé vydání zařízení; dnešní párovací tok používá také společnou device_token_service. Jméno bez údaje dostane fallback unknown.


<a id="symbol-1b9bfc1fbba3983e"></a>

### `DeviceTokenItem`

Identita `SYMBOL-1b9bfc1fbba3983e`.

```python
DeviceTokenItem(_BaseModel)
```

Pydantic položka seznamu: id, device_type, model/id zařízení a časy created/last_seen/revoked/expires.

**Účinky, čas a chyby:** Nevrací samotný JWT. None u času není nula ani důkaz aktivity. Bez vlastního I/O.

**Návaznosti a použití:** list_device_tokens; uživatel rozlišuje odvolání od expirace a posledního omezeně zapisovaného kontaktu.


<a id="symbol-b0cc34c834ec37c0"></a>

### `list_device_tokens`

Identita `SYMBOL-b0cc34c834ec37c0`.

```python
list_device_tokens(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> list[DeviceTokenItem]
```

Načte všechny záznamy zařízení patřící current_user a převede je na položky seznamu.

**Účinky, čas a chyby:** SELECT bez stránkování; zahrnuje i odvolané záznamy. Žádný commit, nezapisuje kontakt s hodinkami.

**Návaznosti a použití:** Správa připojených zařízení. Starý token bez jti nemusí mít řádek a v seznamu nebude.


<a id="symbol-4ea06c8ab461427f"></a>

### `revoke_device_token`

Identita `SYMBOL-4ea06c8ab461427f`.

```python
revoke_device_token(token_id: int, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Přijme číselné token_id, odvolá dosud neodvolaný záznam pouze téhož uživatele. Úspěch vrací status a ID.

**Účinky, čas a chyby:** Neexistující, cizí i již odvolaný záznam zde vede na 404. Úspěch commit. Neodebírá soukromou kopii JWT z hodinek, ale kontrola ji dále odmítá.

**Návaznosti a použití:** Správa zařízení. Druhé stejné DELETE má jinou HTTP odpověď, přesto stav zůstane odvolaný.


<a id="symbol-bbbfcf78f8a84785"></a>

### `ChangePasswordRequest`

Identita `SYMBOL-bbbfcf78f8a84785`.

```python
ChangePasswordRequest(_BaseModel)
```

Tělo s current_password délky alespoň 1 a new_password 8–128 znaků.

**Účinky, čas a chyby:** Pydantic kontroluje délky; blocklist a bcrypt jsou další oddělené vrstvy. Bez I/O.

**Návaznosti a použití:** change_password; délka v Unicode znacích sama nehlídá bcrypt limit bajtů.


<a id="symbol-dd0e6ee33d148ee8"></a>

### `change_password`

Identita `SYMBOL-dd0e6ee33d148ee8`.

```python
change_password(body: ChangePasswordRequest, current_user=Depends(get_current_user), service: AuthService=Depends(_get_auth_service))
```

Na novém hesle zavolá validate_password; její ValueError převádí na 422. Pak služba ověří staré heslo a provede změnu.

**Účinky, čas a chyby:** Služba commituje hash, odvolání všech refresh tokenů a audit. Chybné staré nebo stejné nové heslo 400. Žádný nový přístupový token v odpovědi.

**Návaznosti a použití:** Změna hesla přihlášeným uživatelem; není totožná s resetem přes e-mailový token.


## Modul `backend/services/auth_service.py`


<a id="symbol-7cb06e70d90d318b"></a>

### `AuthService`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-7cb06e70d90d318b) popisuje platnost relace, návratové hodnoty a chybové větve.

<a id="symbol-e2a0c24544001c7f"></a>

### `AuthService.__init__`

Identita `SYMBOL-e2a0c24544001c7f`.

```python
__init__(self, db: AsyncSession) -> None
```

Uloží db a vytvoří UserRepository, RefreshTokenRepository a AuditRepository se stejnou session.

**Účinky, čas a chyby:** Bez dotazu či zápisu při konstrukci. Sdílená session umožní společný commit změn.

**Návaznosti a použití:** _get_auth_service a jednotlivé auth dependencies.


<a id="symbol-578be9857b46581c"></a>

### `AuthService.login`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-578be9857b46581c) popisuje platnost relace, návratové hodnoty a chybové větve.

<a id="symbol-ff19f7793adc9154"></a>

### `AuthService.register`

Identita `SYMBOL-ff19f7793adc9154`.

```python
register(self, req, request: Optional[Request]=None) -> None
```

Validuje heslo. Obsazený e-mail provede dummy hash, audit a návrat bez nového účtu. Jinak hash, dočasné username, flush ID a výsledné username, profil timezone/locale, kategorie a IOB šablona.

**Účinky, čas a chyby:** Commit vzniklých dat/auditu. Nový účet created_via=self_signup, modelově aktivní, e-mail neověřený. Tato metoda neposílá ověřovací e-mail. Chyby politiky nebo DB se přes určené HTTP větve/propagaci vrací volajícímu.

**Návaznosti a použití:** Veřejná větev routeru register; konfigurace její dostupnost kontroluje samostatně. Dummy hash neslibuje přesnou časovou nerozlišitelnost.


<a id="symbol-12dbda9af51a2129"></a>

### `AuthService.register_study`

Identita `SYMBOL-12dbda9af51a2129`.

```python
register_study(self, req, request: Optional[Request]=None) -> None
```

Nejprve heslová policy a potom trim kódu. Chybějící, prázdný či pouze whitespace kód má nyní vlastní audit auth.register_study_missing_invite, commit a 403 se [ZPRAVA_BEZ_KODU](registracni-brany.md#symbol-e2e384b037a742af) ještě před get_usable. Neprázdný kód se trimnutý předá dosavadní kontrole; neplatný vede přes jiný audit/commit na 403.

**Účinky, čas a chyby:** Profil, kategorie, IOB šablona, označení pozvánky použité a audit se commitují. Kontrola pozvánky nemá SELECT FOR UPDATE ani atomické podmíněné spotřebování; jednorázovost za souběhu není touto cestou zaručena. Následné sekvenční použití spotřebovaného kódu se odmítne.

**Návaznosti a použití:** Studijní registrační větev. Potvrzení e-mailu znamená zde nastavený příznak, nikoli doklad doručení ověřovacího odkazu.


<a id="symbol-026a956217cae5c0"></a>

### `AuthService.refresh`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-026a956217cae5c0) popisuje platnost relace, návratové hodnoty a chybové větve.

<a id="symbol-4cade585a65db89a"></a>

### `AuthService.logout`

Rozhoduje podle nalezeného obnovovacího tokenu a případné známé identity; cizí token při známé identitě neodvolá. Přesné pořadí revokace, auditu a commitu uvádí [reference odhlášení](odhlaseni.md).


<a id="symbol-261cffc27779ad83"></a>

### `AuthService.change_password`

Identita `SYMBOL-261cffc27779ad83`.

```python
change_password(self, user: User, current_password: str, new_password: str) -> None
```

Ověří current_password proti uloženému hashi; neshoda 400. Jestli se nové také ověří jako původní, odmítne 400. Jinak uloží nový hash a odvolá všechny refresh tokeny vlastníka.

**Účinky, čas a chyby:** Audit a commit. Politiku textu provádí router předem; služba ji sama neopakuje. Kontrola stejnosti dědí bcrypt chování prvních 72 bajtů.

**Návaznosti a použití:** Router změny hesla; pro další přístup JWT stále platí expirace/aktivita účtu a pro zařízení oddělená evidence.


<a id="symbol-96d37e002888248a"></a>

### `AuthService.get_current_user_from_token`

Identita `SYMBOL-96d37e002888248a`.

```python
get_current_user_from_token(self, token: str, allow_device_token: bool=False) -> User
```

Ověří JWT; JWTError či chybějící sub odmítne 401. Device claim odmítne bez allow_device_token, jinak ověří odvolání. Převede sub na int, načte účet a vyžaduje aktivitu, poté vrátí User.

**Účinky, čas a chyby:** SELECT, případně SELECT device tokenu a vazba uživatele do telemetrie. Převod nečíselného sub nemá vlastní catch. Nekontroluje email_verified ani hodnotu type=access. DB chyby se kromě definované device větve propouštějí.

**Návaznosti a použití:** Všechny current_user dependencies. Výběr vlastníka konkrétních dat provádí až navazující router/služba.


## Modul `backend/services/device_token_service.py`


<a id="symbol-658202f4bc5ef000"></a>

### `DeviceTokenRevoked`

Identita `SYMBOL-658202f4bc5ef000`.

```python
DeviceTokenRevoked(Exception)
```

Vlastní Exception označuje odmítnutý device token.

**Účinky, čas a chyby:** Bez vlastních metod/stavu. Neznámé nebo odvolané jti i neověřitelná běžná DB chyba mohou vyústit v tuto výjimku.

**Návaznosti a použití:** AuthService převádí na HTTP 401; rozlišit od běžného JWTError podpisu.


<a id="symbol-8a8964e1d63f965a"></a>

### `DeviceIdentity`

Identita `SYMBOL-8a8964e1d63f965a`.

```python
DeviceIdentity()
```

Neměnná dataclass popisující user_id, volitelné jti/device_id/device_model a device_type s default garmin_ciq.

**Účinky, čas a chyby:** Datová obálka bez I/O a bez vlastní validace existence účtu. Změna polí frozen instance je zakázaná.

**Návaznosti a použití:** Přenos identity získané z tokenu; identita není odvozena pouhým důvěřováním tělu požadavku.


<a id="symbol-32f3cb108fd3643e"></a>

### `new_jti`

Identita `SYMBOL-32f3cb108fd3643e`.

```python
new_jti() -> str
```

Vrátí URL-safe náhodný text z 16 bajtů.

**Účinky, čas a chyby:** Náhodnost secrets, bez DB. Nezajišťuje samo unikátní vložení do databáze, to zajišťují pravidla úložiště.

**Návaznosti a použití:** Vydání/párování zařízení; jti je identifikátor odvolání a JWT je vlastní přístupové tajemství.


<a id="symbol-99873581de0c8283"></a>

### `register_issued_token`

Identita `SYMBOL-99873581de0c8283`.

```python
register_issued_token(db: AsyncSession, *, user_id: int, jti: str, device_id: Optional[str]=None, device_model: Optional[str]=None, device_type: str='garmin_ciq', expires_at: Optional[datetime]=None) -> DeviceToken
```

Z povinných user_id/jti a volitelných údajů/expirace vytvoří DeviceToken a vrátí ORM řádek.

**Účinky, čas a chyby:** add+flush, bez commitu. Neuchovává plaintext token ani jeho hash, jen metadata jti. Chyby DB se propouštějí.

**Návaznosti a použití:** Vydavatel JWT a párování musí commitnout společnou operaci; záznam odděleně neprokazuje doručení tokenu hodinkám.


<a id="symbol-c295d4fc7ef709ca"></a>

### `assert_not_revoked`

Identita `SYMBOL-c295d4fc7ef709ca`.

```python
assert_not_revoked(db: AsyncSession, payload: dict) -> None
```

Bez jti vrátí None při DEVICE_TOKEN_REQUIRE_JTI=False, jinak odmítne. S jti načte revoked_at: chybějící řádek nebo odvolání vyvolá DeviceTokenRevoked, platný řádek None.

**Účinky, čas a chyby:** SELECT bez commitu. Text chyby naznačující chybějící tabulku vede k varování a povolení; jiné běžné chyby k odmítnutí. Vlastní výjimku, zrušení a ukončení propouští. Neporovnává zde sub s user_id řádku ani jeho expiraci; JWT čas kontroluje jiná vrstva.

**Návaznosti a použití:** AuthService a Garmin autentizace. Aktuální výjimka pro chybějící tabulku je užší než starý úvodní komentář o obecné nedostupnosti DB.


<a id="symbol-556daa378e290371"></a>

### `touch_last_seen`

Identita `SYMBOL-556daa378e290371`.

```python
touch_last_seen(db: AsyncSession, jti: Optional[str]) -> None
```

Bez jti se vrátí; jinak UPDATE platného řádku, pokud last_seen chybí nebo je starší než UTC now minus 1 hodina.

**Účinky, čas a chyby:** Bez vlastního commitu. Běžnou chybu loguje/pohlcuje, neprovádí rollback session. Rovnost s časovou hranicí aktualizaci nepovolí.

**Návaznosti a použití:** Cesty zařízení po kontaktu; údaj je omezený heartbeat, ne přesný seznam všech požadavků.


<a id="symbol-256738755f3078e8"></a>

### `record_widget_version`

Identita `SYMBOL-256738755f3078e8`.

```python
record_widget_version(db: AsyncSession, jti: Optional[str], raw: object) -> None
```

Vyžaduje jti a raw typu str, strip a přesný formát tří částí po 1–3 číslicích oddělených tečkami. Zapíše při změně nebo chybějícím/starším než 24 hodin timestampu.

**Účinky, čas a chyby:** UPDATE jen neodvolaného řádku, bez commitu; běžnou chybu loguje. Vadný neprázdný text loguje zkráceně. Prázdný či neřetězcový vstup bez zápisu.

**Návaznosti a použití:** Garmin ingest nese verzi widgetu, dohled čte poslední zaznamenanou hodnotu. Bez kontaktu neexistuje automatické denní obnovení.


<a id="symbol-a870199dc2e35636"></a>

### `list_for_user`

Identita `SYMBOL-a870199dc2e35636`.

```python
list_for_user(db: AsyncSession, user_id: int) -> list[DeviceToken]
```

SELECT všech device tokenů daného user_id sestupně podle created_at, vrátí list.

**Účinky, čas a chyby:** Bez filtru revoked/expired a bez limitu. Žádné zápisy/commit; DB chyba se propouští.

**Návaznosti a použití:** Router seznamu zařízení a uživatelská správa přístupů.


<a id="symbol-c141b725df7d2738"></a>

### `revoke`

Identita `SYMBOL-c141b725df7d2738`.

```python
revoke(db: AsyncSession, *, user_id: int, token_id: int) -> bool
```

Pro user_id a token_id nastaví revoked_at=UTC now jen dosud neodvolanému vlastnímu řádku. Vrátí bool podle rowcount.

**Účinky, čas a chyby:** UPDATE bez commitu. False zahrnuje neexistující/cizí/již odvolaný stav. Souběžně omezeno SQL podmínkou na neodvolání.

**Návaznosti a použití:** DELETE zařízení převádí False na 404 a úspěch commitne.


<a id="symbol-5054ddc7396e1f1b"></a>

### `revoke_by_jti`

Identita `SYMBOL-5054ddc7396e1f1b`.

```python
revoke_by_jti(db: AsyncSession, *, user_id: int, jti: Optional[str]) -> bool
```

Chybějící jti vrací False; jinak stejné odvolání podle user_id a jti.

**Účinky, čas a chyby:** UPDATE bez commitu a bez odstraňování řádku. Vlastnictví se filtruje v SQL, opakování False.

**Návaznosti a použití:** Odpojení konkrétního zařízení podle identity z tokenu.


<a id="symbol-2bb21d21e0d8b0c7"></a>

### `revoke_superseded`

Identita `SYMBOL-2bb21d21e0d8b0c7`.

```python
revoke_superseded(db: AsyncSession, *, user_id: int, device_id: Optional[str], device_type: str='garmin_ciq', keep_jti: Optional[str]=None) -> int
```

Normalizuje device_id; prázdné vrací 0. Odvolá vlastní stejné zařízení a typ, dosud neodvolané a neexpirované (nebo s None expirací). keep_jti může vyjmout nově vydaný token.

**Účinky, čas a chyby:** UPDATE počet řádků a log, bez commitu. Historické již expirované řádky nemění. Opakování nemá další účinek na již odvolané řádky.

**Návaznosti a použití:** Úspěšné nové párování stejného zařízení; volající rozhoduje transakční hranici.


<a id="symbol-faa60a2cc3ce27f5"></a>

### `revoke_all_for_user`

Identita `SYMBOL-faa60a2cc3ce27f5`.

```python
revoke_all_for_user(db: AsyncSession, user_id: int) -> int
```

Odvolá všechny dosud neodvolané device tokeny daného uživatele a vrátí počet.

**Účinky, čas a chyby:** UPDATE bez commitu; nedělá filtr expirace a neodstraní legacy JWT bez jti. Chyby DB propouští.

**Návaznosti a použití:** Životní cyklus účtu a odvolání přístupů, kde je tato funkce výslovně zavolána; změna hesla ji sama nevolá.


## Modul `backend/repositories/refresh_token_repo.py`


<a id="symbol-0d21797e58c487ce"></a>

### `RefreshTokenRepository`

Identita `SYMBOL-0d21797e58c487ce`.

```python
RefreshTokenRepository()
```

Datová vrstva refresh tokenů nad jednou AsyncSession.

**Účinky, čas a chyby:** Všechny zápisy jsou flush bez commitu; transakci dokončuje AuthService či jiný volající. Token se vyhledává podle otisku, ne plaintextu.

**Návaznosti a použití:** Login, refresh, logout, změna/reset hesla a úklid.


<a id="symbol-62eb62a5a95ca23b"></a>

### `RefreshTokenRepository.__init__`

Identita `SYMBOL-62eb62a5a95ca23b`.

```python
__init__(self, db: AsyncSession) -> None
```

Uloží předanou session pro další metody.

**Účinky, čas a chyby:** Bez I/O a bez vytvoření nového spojení.

**Návaznosti a použití:** AuthService a provozní služby.


<a id="symbol-df2a6f1d272a5aec"></a>

### `RefreshTokenRepository.create`

Identita `SYMBOL-df2a6f1d272a5aec`.

```python
create(self, user_id: int, token: str, expires_at: datetime, ip_address: Optional[str]=None, user_agent: Optional[str]=None) -> RefreshToken
```

Přijme vlastníka, plaintext token, expiraci a volitelné IP/UA. Vytvoří RefreshToken s hash_token(token), flushne/refreshne a vrátí řádek.

**Účinky, čas a chyby:** add+flush+refresh, bez commitu. Žádná vlastní validace budoucí expirace; odpovídá volající. Náhodné tajemství do řádku neukládá.

**Návaznosti a použití:** AuthService.login; DB metadata IP/UA nejsou anonymizována tím, že token je hash.


<a id="symbol-c7b758004a886dab"></a>

### `RefreshTokenRepository.get_valid`

Identita `SYMBOL-c7b758004a886dab`.

```python
get_valid(self, token: str) -> Optional[RefreshToken]
```

Vrátí jeden řádek se shodným otiskem, is_revoked=False a expires_at přísně větším než UTC now; bez shody None.

**Účinky, čas a chyby:** SELECT bez zápisu. Na přesné hranici expirace je token již neplatný. Více shod by scalar_one_or_none odmítlo chybou.

**Návaznosti a použití:** AuthService.refresh; aktivita vlastníka se ověřuje následně.


<a id="symbol-8d4fff2aaaeb92fd"></a>

### `RefreshTokenRepository.revoke`

Identita `SYMBOL-8d4fff2aaaeb92fd`.

```python
revoke(self, token: str) -> None
```

Podle otisku vyhledá token, při nalezení nastaví is_revoked=True a flush; při chybění nemá účinek.

**Účinky, čas a chyby:** Bez filtru vlastníka a bez commitu. Opakované odvolání nemění význam stavu, ale může znovu flushnout.

**Návaznosti a použití:** Logout a další držitel tajemství; spojení s auditovaným uživatelem není v této metodě kontrolováno.


<a id="symbol-57ef5a8fe079c113"></a>

### `RefreshTokenRepository.revoke_all_for_user`

Identita `SYMBOL-57ef5a8fe079c113`.

```python
revoke_all_for_user(self, user_id: int) -> None
```

Načte všechny neodvolané řádky user_id, každý označí a flushne.

**Účinky, čas a chyby:** Bez commitu, filtru expirace a návratového počtu. Nevztahuje se na JWT zařízení ani krátký access JWT.

**Návaznosti a použití:** Změna/reset hesla, deaktivace a další účetní operace podle svých volajících.


<a id="symbol-21027229bf218192"></a>

### `RefreshTokenRepository.cleanup_expired`

Identita `SYMBOL-21027229bf218192`.

```python
cleanup_expired(self) -> int
```

Smaže řádky, jejichž expires_at<UTC now nebo is_revoked=True; vrátí rowcount.

**Účinky, čas a chyby:** DELETE+flush bez commitu. Přesná rovnost expirace ještě nesplní tuto mazací větev, ačkoli get_valid ji již odmítá. Ztrácí historii těchto řádků.

**Návaznosti a použití:** Plánovaný úklid; chybu/transakci řeší spouštěč úlohy.


## Modul `backend/routers/password_reset.py`

Reset má dvě veřejné operace. První vždy vrací obecnou odpověď, aby neprozradila existenci účtu. Druhá spotřebuje jednorázový token, změní heslo a odvolá refresh tokeny. E-mail je best-effort krok až po commitu tokenu; úspěšná odpověď první operace proto není důkazem odeslání.

<a id="symbol-5eb0bd70f8264392"></a>
### `_bez_emailu`

**ID:** `SYMBOL-5eb0bd70f8264392` · **Zdroj:** `backend/routers/password_reset.py`, řádky 53–56.

```python
_bez_emailu(text: str) -> str
```

**Účel:** Zmenší riziko úniku e-mailové adresy v diagnostickém textu resetu hesla před jeho zapsáním do logu.

**Vstupy:** Libovolný text; funkce hledá jen podřetězce odpovídající lokálnímu regulárnímu výrazu pro e-mail.

**Výsledek:** Text, v němž je každý nalezený e-mail nahrazen výsledkem mask_email; ostatní obsah zůstává beze změny.

**Postup:** Použije regex substitute a pro každý match zavolá jediný anonymní callback s celým nalezeným řetězcem.

**Vedlejší účinky:** Nemá záměrné vedlejší účinky; pracuje pouze s předaným řetězcem.

**Chyby a meze:** Není univerzální redakce tajemství: tokeny, hesla a adresy, které regex nerozpozná, mohou zůstat v textu.

**Volající a návaznosti:** Současný modul ji používá jen pro text SMTP výjimky v události password_reset.email_failed.

**Životní cyklus:** Soukromý helper modulu; platný pro současný commitovaný zdroj, bez samostatného veřejného API.

<a id="symbol-4a78b272e5f4c77f"></a>
### `_bez_emailu.lambda#1`

**ID:** `SYMBOL-4a78b272e5f4c77f` · **Zdroj:** `backend/routers/password_reset.py`, řádky 56–56.

```python
lambda m
```

**Účel:** Převádí jeden regulárním výrazem nalezený e-mail na maskovanou podobu.

**Vstupy:** Match objekt regulárního výrazu; používá celý match přes group(0).

**Výsledek:** Řetězec vrácený funkcí mask_email pro nalezenou adresu.

**Postup:** Vyjme group(0) a předá ji beze změny maskovacímu helperu.

**Vedlejší účinky:** Sám nic nezapisuje; je volán opakovaně podle počtu nalezených adres.

**Chyby a meze:** Jeho pokrytí je omezeno nadřazeným regexem; nevyslovuje záruku úplné redakce textu.

**Volající a návaznosti:** Existuje pouze jako callback jediného re.sub uvnitř _bez_emailu.

**Životní cyklus:** Anonymní callback pojmenovaný podle současné Python raw konvence jako lambda#1.

<a id="symbol-0c00bd58b503a572"></a>
### `smtp_nastaveno`

**ID:** `SYMBOL-0c00bd58b503a572` · **Zdroj:** `backend/routers/password_reset.py`, řádky 76–78.

```python
smtp_nastaveno() -> bool
```

**Účel:** Hlásí, zda modul resetu hesla považuje minimální SMTP konfiguraci za přítomnou.

**Vstupy:** Nemá parametry; čte SMTP_HOST oříznutý při importu a SMTP_USER se SMTP_PASSWORD načtené bez strip.

**Výsledek:** True při pravdivosti všech tří řetězců. Whitespace-only user nebo password jsou proto pravdivé, i když nemusí být použitelné přihlašovací údaje.

**Postup:** Spojí SMTP_HOST, SMTP_USER a SMTP_PASSWORD logickým and a výsledek převede na bool.

**Vedlejší účinky:** Nic neposílá a nekontroluje dosažitelnost serveru ani správnost přihlašovacích údajů.

**Chyby a meze:** True není důkaz správnosti hodnot ani úspěšného připojení. SMTP_FROM ani PUBLIC_BASE_URL nejsou podmínkou výsledku; user/password tento modul neořezává.

**Volající a návaznosti:** Používá jej e-mailový helper resetu a přes dynamický import také version_info._smtp_reset_nastaveno.

**Životní cyklus:** Procesní hodnoty jsou načtené při importu modulu; pozdější změna prostředí bez nového importu se zde neprojeví.

<a id="symbol-089dd31ab81e1e31"></a>
### `RequestResetRequest`

**ID:** `SYMBOL-089dd31ab81e1e31` · **Zdroj:** `backend/routers/password_reset.py`, řádky 81–82.

```python
RequestResetRequest(BaseModel)
```

**Účel:** Definuje tělo požadavku na zahájení resetu hesla.

**Vstupy:** Povinné pole email typu EmailStr.

**Výsledek:** Validovaný model předaný handleru request_reset.

**Postup:** Pydantic ověří tvar e-mailu před vstupem do handleru.

**Vedlejší účinky:** Model sám nemění databázi ani neposílá e-mail.

**Chyby a meze:** Neplatný nebo chybějící e-mail skončí validační chybou frameworku před handlerem.

**Volající a návaznosti:** Používá jej POST /api/v1/auth/request-reset.

**Životní cyklus:** Veřejný vstupní kontrakt aktuálního endpointu.

<a id="symbol-d8b43dd6302c6c67"></a>
### `RequestResetResponse`

**ID:** `SYMBOL-d8b43dd6302c6c67` · **Zdroj:** `backend/routers/password_reset.py`, řádky 85–86.

```python
RequestResetResponse(BaseModel)
```

**Účel:** Udržuje stejnou veřejnou odpověď bez ohledu na existenci účtu.

**Vstupy:** Jedno textové pole message sestavené serverem.

**Výsledek:** Odpověď s obecnou instrukcí zkontrolovat e-mail, pokud účet existuje.

**Postup:** Pouze datový model; anti-enumerace vzniká tím, že handler vrací stejný model ve všech tichých větvích.

**Vedlejší účinky:** Nemá vlastní vedlejší účinky.

**Chyby a meze:** Úspěšná odpověď nepotvrzuje existenci účtu, vytvoření tokenu, SMTP pokus ani doručení.

**Volající a návaznosti:** Vrací jej request_reset.

**Životní cyklus:** Veřejný výstupní kontrakt žádosti o reset.

<a id="symbol-48bc2c98d5d92de4"></a>
### `ResetPasswordRequest`

**ID:** `SYMBOL-48bc2c98d5d92de4` · **Zdroj:** `backend/routers/password_reset.py`, řádky 89–91.

```python
ResetPasswordRequest(BaseModel)
```

**Účel:** Definuje tělo dokončení resetu hesla.

**Vstupy:** Povinné řetězce token a new_password; tento Pydantic model sám nedeklaruje délkové limity.

**Výsledek:** Validovaný model pro reset_password.

**Postup:** Pydantic ověří přítomnost a řetězcové typy; pravidlo síly hesla se vyhodnotí až uvnitř reset_password.

**Vedlejší účinky:** Model sám heslo nemění.

**Chyby a meze:** Formálně platný model ještě nepotvrzuje, že token existuje, není použitý nebo nevypršel.

**Volající a návaznosti:** Používá jej POST /api/v1/auth/reset-password.

**Životní cyklus:** Veřejný vstupní kontrakt dokončení resetu.

<a id="symbol-7e9a899e073cf02c"></a>
### `ResetPasswordResponse`

**ID:** `SYMBOL-7e9a899e073cf02c` · **Zdroj:** `backend/routers/password_reset.py`, řádky 94–95.

```python
ResetPasswordResponse(BaseModel)
```

**Účel:** Potvrzuje úspěšné dokončení resetu po commitu změn.

**Vstupy:** Textové pole message vytvořené handlerem.

**Výsledek:** Jednoduchá potvrzovací odpověď.

**Postup:** Datový model bez vlastní logiky.

**Vedlejší účinky:** Nemá vlastní vedlejší účinky.

**Chyby a meze:** Nevrací se při neplatném, použitém nebo vypršeném tokenu ani při databázové chybě.

**Volající a návaznosti:** Vrací jej reset_password až po databázovém commitu.

**Životní cyklus:** Veřejný výstupní kontrakt úspěšného resetu.

<a id="symbol-3bf56c04c133943b"></a>
### `request_reset`

**ID:** `SYMBOL-3bf56c04c133943b` · **Zdroj:** `backend/routers/password_reset.py`, řádky 104–177.

```python
request_reset(body: RequestResetRequest, request: Request, _rl: None = Depends(password_reset_request_rate_limit), db: AsyncSession = Depends(get_db)) -> RequestResetResponse
```

**Účel:** Přijme žádost o reset tak, aby veřejná odpověď neprozradila existenci účtu.

**Vstupy:** Validovaný e-mail, HTTP request pro bezpečnostní kontext, rate-limit dependency a asynchronní databázová session.

**Výsledek:** Vždy obecný RequestResetResponse pro běžné větve, včetně neexistujícího či neaktivního účtu a nedávného tokenu.

**Postup:** Zaloguje přijetí s maskovaným e-mailem a vyhledá aktivního uživatele přesnou podmínkou User.email == body.email. Bez uživatele tiše skončí. Platný nepoužitý token vytvořený v posledních pěti minutách zabrání novému tokenu i e-mailu. Jinak vytvoří náhodný token, uloží jen hash a expiraci, commitne jej a teprve potom volá e-mailový helper.

**Vedlejší účinky:** Může vložit a commitnout PasswordResetToken, odeslat či přeskočit e-mail a zapsat bezpečnostní události. Událost email_sent vznikne jen tehdy, když helper vrátí True (R2-7, 29. 10. 2026); při chybějící SMTP konfiguraci vrátí False a email_sent se nezapíše.

**Chyby a meze:** Chyba po commitu token neruší; handler zachytí chybu odeslání, zaloguje maskovanou výjimku a stále vrátí obecnou odpověď. Bez zamykacího SELECTu mohou souběžné žádosti projít kontrolou před vzájemným commitem.

**Volající a návaznosti:** Veřejný endpoint POST /api/v1/auth/request-reset; rate limiter se vyhodnotí před tělem handleru.

**Životní cyklus:** PasswordResetToken má expires_at a bool used; pětiminutové okno pro nový pokus je samostatné od hodinové expirace. Zdroj nemá pole used_at.

<a id="symbol-9d1166440475cf5b"></a>
### `reset_password`

**ID:** `SYMBOL-9d1166440475cf5b` · **Zdroj:** `backend/routers/password_reset.py`, řádky 186–256.

```python
reset_password(body: ResetPasswordRequest, _rl: None = Depends(password_reset_rate_limit), db: AsyncSession = Depends(get_db)) -> ResetPasswordResponse
```

**Účel:** Ověří jednorázový resetovací token, nastaví nové heslo a odvolá existující obnovovací relace uživatele.

**Vstupy:** Token a nové heslo z ResetPasswordRequest, rate-limit dependency a databázová session.

**Výsledek:** ResetPasswordResponse po úspěšném commitu; neplatné stavy končí HTTP chybou.

**Postup:** Hashuje předaný token a hledá záznam s used=False. Pokud jej nenajde, vrátí 400. Nalezený token odmítne jako prošlý při expires_at < aktuální UTC čas, aplikuje password policy, načte uživatele, zahashuje nové heslo, nastaví PasswordResetToken.used=True a RefreshToken.is_revoked=True pro aktivní refresh tokeny, potom commitne.

**Vedlejší účinky:** Mění hashed_password, nastaví bool used na resetovacím tokenu, nastaví bool is_revoked na aktivních refresh tokenech a zapisuje dokončovací log bez surového tokenu.

**Chyby a meze:** Nenalezený nebo už použitý token vrací detail Invalid or expired reset token; zvlášť zjištěné vypršení vrací Reset token has expired; chybějící uživatel User not found a slabé heslo 422. Bez explicitního row locku může být souběžná spotřeba závodní.

**Volající a návaznosti:** Veřejný endpoint POST /api/v1/auth/reset-password.

**Životní cyklus:** Po úspěchu je resetovací záznam označen used=True a tehdy aktivní refresh záznamy is_revoked=True; modely zde nemají used_at ani revoked_at. Klient se musí znovu přihlásit.

<a id="symbol-1d7dba0482fbe664"></a>
### `_send_reset_email`

**ID:** `SYMBOL-1d7dba0482fbe664` · **Zdroj:** `backend/routers/password_reset.py`, řádky 259–344.

```python
_send_reset_email(user_email: str, token: str) -> bool
```

**Účel:** Sestaví instrukce resetu a při úplné minimální SMTP konfiguraci je odešle uživateli.

**Vstupy:** Cílový e-mail a surový jednorázový token; SMTP_HOST je při importu oříznutý, SMTP_USER a SMTP_PASSWORD nejsou oříznuté, SMTP_FROM je oříznutý a při prázdnu přebírá SMTP_USER. PUBLIC_BASE_URL je oříznutý a bez koncových lomítek.

**Výsledek:** True po úspěšném send, False po přeskočení kvůli neúplnému SMTP (R2-7, 29. 10. 2026); síťová či autentizační chyba se propaguje volajícímu.

**Postup:** Vždy připraví glucobite:// odkaz a ruční kód; webový odkaz přidá jen při neprázdném PUBLIC_BASE_URL. Bez pravdivých HOST+USER+PASSWORD zapíše varování a vrátí se. Jinak odešle EmailMessage přes aiosmtplib s use_tls=True, timeoutem 10 a SMTP_FROM fallbackem na SMTP_USER.

**Vedlejší účinky:** Může navázat SMTP spojení a odeslat zprávu. Surový token v logu nezapisuje.

**Chyby a meze:** Nemá frontu ani retry a návrat send nedokazuje doručení. Neprázdný PUBLIC_BASE_URL není validován ani nucen na HTTPS. Whitespace user/password projdou bool bránou. Varování o chybějícím veřejném základu vzniká až za SMTP bránou.

**Volající a návaznosti:** Volá jej request_reset až po databázovém commitu nového tokenu.

**Životní cyklus:** Odesílání je best-effort součást requestu; token může zůstat platný i po selhání nebo přeskočení e-mailu.


## Deklarace: `backend/routers/password_reset.py`

| Položka | Typ | Výchozí hodnota nebo vztah |
|---|---|---|
| `_EMAIL_V_TEXTU` | compiled regex | `e-mail-like substring pattern` |
| `SMTP_HOST` | str | `'' then strip` |
| `SMTP_PORT` | int | `465` |
| `SMTP_USER` | str | `''` |
| `SMTP_PASSWORD` | str | `''` |
| `SMTP_FROM` | str | `trimmed SMTP_FROM or SMTP_USER` |
| `PUBLIC_BASE_URL` | str | `'' then strip and rstrip('/')` |
| `RequestResetRequest.email` | EmailStr | `required` |
| `RequestResetResponse.message` | str | `required` |
| `ResetPasswordRequest.token` | str | `required` |
| `ResetPasswordRequest.new_password` | str | `required` |
| `ResetPasswordResponse.message` | str | `required` |

## Modul `backend/services/study_invite_service.py`


<a id="symbol-1ba1fd8b76ce6b8b"></a>

### `hash_code`

Identita `SYMBOL-1ba1fd8b76ce6b8b`.

```python
hash_code(code: str) -> str
```

SHA-256 UTF-8 kódu po strip, vrací hex text.

**Účinky, čas a chyby:** Čistá funkce bez klíče a bez I/O; velikost písmen je významná. Odstraní pouze krajní whitespace.

**Návaznosti a použití:** create_invite a get_usable. Není totožná s hash_token závislým na JWT klíči.


<a id="symbol-7619e6372a038c93"></a>

### `create_invite`

Identita `SYMBOL-7619e6372a038c93`.

```python
create_invite(db: AsyncSession, *, created_by: Optional[int], note: Optional[str]=None, ttl_days: Optional[int]=None) -> tuple[StudyInvite, str]
```

Vytvoří URL-safe kód z 12 náhodných bajtů, jeho otisk, autora/poznámku a expiraci now+ttl_days jen při kladné pravdivé hodnotě, jinak None. Vrátí ORM řádek a plaintext kód.

**Účinky, čas a chyby:** add+flush bez commitu. Prázdná poznámka přejde na None. Služba sama nemá horní limit dní; HTTP schéma má 1–365.

**Návaznosti a použití:** Správní router commitne a vrátí kód jednou. Každé volání vydává novou pozvánku.


<a id="symbol-f0e1412e9ac9aeee"></a>

### `get_usable`

Identita `SYMBOL-f0e1412e9ac9aeee`.

```python
get_usable(db: AsyncSession, code: str) -> Optional[StudyInvite]
```

Prázdný nebo whitespace kód vrátí None bez dotazu. Jinak SELECT podle otisku, odmítne chybějící, použitý nebo expirovaný expires_at<now; použitelný vrátí.

**Účinky, čas a chyby:** Pouze SELECT bez FOR UPDATE/commitu. None expirace znamená bez časového omezení, rovnost s now projde. Nechrání rezervaci pozvánky po dobu následného hashování.

**Návaznosti a použití:** AuthService.register_study pak tvoří účet a volá mark_used; souběhovou jednorázovost tato dvojice sama nezajišťuje.


<a id="symbol-83c5d9ed1c3842ab"></a>

### `mark_used`

Identita `SYMBOL-83c5d9ed1c3842ab`.

```python
mark_used(db: AsyncSession, invite: StudyInvite, user_id: int) -> None
```

Na předaném ORM řádku uloží used_by_user_id a used_at=UTC now.

**Účinky, čas a chyby:** Flush bez commitu a bez opětovné podmínky nepoužitosti. Přímo přepíše hodnotu, pokud volající předal již použitý řádek.

**Návaznosti a použití:** Studijní registrace po založení uživatele; potřebná transakční/souběhová ochrana není v tomto helperu.


## Modul `backend/models/password_reset_token.py`


<a id="symbol-d1d3df20c77e5e57"></a>

### `PasswordResetToken`

Identita `SYMBOL-d1d3df20c77e5e57`.

```python
PasswordResetToken(Base)
```

ORM tabulka password_reset_tokens: vlastní ID, povinný FK na users, unikátní indexovaný token do 128 znaků, expirace, used=False a created_at.

**Účinky, čas a chyby:** Tokenový sloupec obsahuje aplikačně otisk, samotný model ale libovolný text nehashuje. Žádné automatické odvolání jiných tokenů; účinky vznikají v routeru.

**Návaznosti a použití:** Žádost o reset, reset a databázový úklid. Unikátní otisk není unikátním aktivním tokenem na uživatele.


<a id="symbol-a4e0a8c3d62b132b"></a>

### `PasswordResetToken.lambda#1`

Identita `SYMBOL-a4e0a8c3d62b132b`.

```python
lambda 
```

Default created_at vyhodnotí aktuální UTC datetime při použití aplikačního defaultu INSERT.

**Účinky, čas a chyby:** Čte čas, bez dalšího I/O. Není pevný čas importu ani server_default databáze.

**Návaznosti a použití:** SQLAlchemy při vkládání řádku bez explicitního created_at; samostatný endpoint nemá.


<a id="symbol-9b308421cdba41ff"></a>

### `PasswordResetToken.generate_token`

Identita `SYMBOL-9b308421cdba41ff`.

```python
generate_token() -> str
```

Vrací secrets.token_urlsafe z 64 náhodných bajtů.

**Účinky, čas a chyby:** Bez DB; návrat nemá sám uloženou expiraci ani vlastníka.

**Návaznosti a použití:** request_reset následně hashuje před vložením.


<a id="symbol-304f53110f0f6b59"></a>

### `PasswordResetToken.expiry_time`

Identita `SYMBOL-304f53110f0f6b59`.

```python
expiry_time() -> datetime
```

Vrátí UTC now plus 1 hodina.

**Účinky, čas a chyby:** Čte čas bez I/O; fixní délka není pole v Settings.

**Návaznosti a použití:** request_reset při tvorbě řádku. Text e-mailu popisuje stejnou hodinovou dobu.


## Modul `backend/models/study_invite.py`


<a id="symbol-b3b12ce3ddea2f50"></a>

### `StudyInvite`

Identita `SYMBOL-b3b12ce3ddea2f50`.

```python
StudyInvite(Base)
```

**Deklarace modelu k 6. 11. 2026:** `StudyInvite` dědí z `Base` a deklaruje tabulku `study_invites`. Má devět mapovaných polí a jediný zde uvedený unikátní index `ix_study_invites_code_hash` na `code_hash`. Nemá vlastní metodu; nejde o nový přezkum zděděného ORM konstruktoru.

| Pole | Deklarovaný typ sloupce a volby |
|---|---|
| `id` | `Integer`, `primary_key=True`, `autoincrement=True`; argument `nullable` zde není uveden. |
| `code_hash` | `String(64)`, `nullable=False`. |
| `note` | `String(120)`, `nullable=True`. |
| `created_by`, `used_by_user_id` | `Integer`, `nullable=True`; v těchto deklaracích není `ForeignKey`. |
| `used_at`, `expires_at` | `DateTime(timezone=True)`, `nullable=True`. |
| `created_at` | `DateTime(timezone=True)`, `server_default=func.now()`, `nullable=False`. |
| `updated_at` | `DateTime(timezone=True)`, `server_default=func.now()`, `onupdate=func.now()`, `nullable=False`. |

**Účinky, čas a chyby:** Jde o deklarace ve zdroji, nikoli kontrolu skutečné databáze. Volby délky, unikátní index a časové defaulty zde nejsou spuštěným testem validace, DB triggeru ani kryptografické správnosti. Model neobsahuje vlastní kontrolu expirace, jednorázové spotřeby, existence účtu nebo oprávnění. Výjimky a účinky zděděného konstruktoru, ORM a databáze se touto revizí neposuzují.

**Návaznosti a meze:** Význam použitelnosti pozvánky určuje samostatná služba pozvánek a auth router. Jejich dosavadní popis se tímto přezkumem třídy neobnovuje. Nebyla čtena žádná skutečná instance ani spuštěna aplikace, ORM, SQL nebo databáze. Šest deklarativních hraničních příkladů zůstává **NOT_EXECUTED**.


## Modul `backend/schemas/auth.py`


<a id="symbol-0cf2b324a6f74dbc"></a>

### `LoginRequest`

Identita `SYMBOL-0cf2b324a6f74dbc`.

```python
LoginRequest(BaseModel)
```

Pydantic email min. 3 znaky a password min. 1; validator normalizuje e-mail.

**Účinky, čas a chyby:** Bez I/O a kontroly síly hesla. Formátová chyba 422 přes FastAPI, nesprávné existující heslo řeší služba 401.

**Návaznosti a použití:** Router login; podrobný JSON kontrakt v API schématech.


<a id="symbol-7f0fef399e43e5ca"></a>

### `LoginRequest.validate_email`

Identita `SYMBOL-7f0fef399e43e5ca`.

```python
validate_email(cls, v: str) -> str
```

Strip a lowercase vstupu, potom regex jednoduchého tvaru místníčást@doména.tečka; vrátí normalizovaný text, jinak ValueError.

**Účinky, čas a chyby:** Čistá transformace. Neověřuje DNS, doručení, vlastnictví ani kompletní standard e-mailových adres.

**Návaznosti a použití:** Pydantic LoginRequest před službou; e-mailová shoda v DB pracuje s tímto výsledkem.


<a id="symbol-2a9efb4330995815"></a>

### `RegisterRequest`

Identita `SYMBOL-2a9efb4330995815`.

```python
RegisterRequest(BaseModel)
```

Email min. 3, password 1–128; volitelný locale do 10, timezone do 64 a invite_code do 64 znaků.

**Účinky, čas a chyby:** Bez I/O. Heslovou politiku 8 znaků/blocklist doplňuje služba. Timezone není zde ověřena proti databázi časových pásem, invite není ověřen jen strukturou.

**Návaznosti a použití:** Register router; jazyk/pásmo slouží výchozímu profilu, ve veřejném režimu se pozvánka ignoruje.


<a id="symbol-4edf0132129a5542"></a>

### `RegisterRequest.validate_email`

Identita `SYMBOL-4edf0132129a5542`.

```python
validate_email(cls, v: str) -> str
```

Stejná strip/lowercase a jednoduchý regex jako LoginRequest; vrací normalizovanou adresu nebo ValueError.

**Účinky, čas a chyby:** Čistá funkce, bez potvrzení vlastnictví e-mailu.

**Návaznosti a použití:** Pydantic registrace před hledáním duplicity.


<a id="symbol-f05d322ad1898b47"></a>

### `StudyInviteCreateRequest`

Identita `SYMBOL-f05d322ad1898b47`.

```python
StudyInviteCreateRequest(BaseModel)
```

Volitelná poznámka max. 120 znaků a ttl_days buď None, nebo celé číslo 1–365.

**Účinky, čas a chyby:** Bez I/O; None ponechá službě větev bez expirace. Nula/negativní den není HTTP kontraktem přijat.

**Návaznosti a použití:** Správní tvorba pozvánky; příklad v API kapitole.


<a id="symbol-283be5e8a00ad196"></a>

### `StudyInviteCreateResponse`

Identita `SYMBOL-283be5e8a00ad196`.

```python
StudyInviteCreateResponse(BaseModel)
```

Vrací code a volitelné note/expires_at jako text nebo None.

**Účinky, čas a chyby:** Nevrací ID řádku. Kód je plaintext přístupový prostředek pro registraci; čas vytváří router isoformat.

**Návaznosti a použití:** Odpověď po commitu nové pozvánky, není součástí následného seznamu kódů.


<a id="symbol-6f62c74f2f91336b"></a>

### `StudyInviteItem`

Identita `SYMBOL-6f62c74f2f91336b`.

```python
StudyInviteItem(BaseModel)
```

ID, poznámka, bool used a volitelné textové časy použití/expirace/vzniku.

**Účinky, čas a chyby:** Bez kódu/otisku a bez vlastní kontroly expirace; used je odvozen z přítomnosti used_by_user_id v routeru.

**Návaznosti a použití:** Výpis pro správce; nepoužitá pozvánka může být současně expirovaná.


<a id="symbol-7c653b21833baa8c"></a>

### `TokenResponse`

[Úplná aktuální karta](platnost-prihlaseni.md#symbol-7c653b21833baa8c) popisuje platnost relace, návratové hodnoty a chybové větve.

<a id="symbol-83bae7884d58d9c2"></a>
## `UserRead`

**ID:** `SYMBOL-83bae7884d58d9c2` · **Zdroj:** `backend/schemas/auth.py:67–75`.

```python
class UserRead(BaseModel):
```

**Účel:** Serializuje veřejnou identitu aktuálního účtu včetně stavu ověření e-mailu.

**Vstupy:** id:int, email:str, username:str, is_active:bool, is_admin:bool a email_verified:bool=False; from_attributes=True umožní číst ORM vlastnosti.

**Výsledek:** UserRead se šesti poli; email_verified má default False, není deklarováno jako nullable.

**Postup:** Pydantic model s vyjmenovanými poli a nastavením from_attributes=True; vlastní DB dotaz neprovádí.

**Účinky:** Pouze validace/serializace dat, žádný vlastní audit, zápis či SMTP.

**Chyby a meze:** Chybějící povinná pole či neslučitelné typy řeší knihovní validace. Default není přepsáním uložené hodnoty existujícího User.

**Volající a návaznosti:** auth.me volá UserRead.model_validate(current_user); GET /api/v1/auth/me.

**Čas a životní cyklus:** Serverové pole samo nedokládá novou mobilní komponentu ani blokování přihlášení.



Nové [LogoutRequest a get_by_token](odhlaseni.md) doplňují úplný index autentizace; jejich význam není součástí staré kontroly 7.10.
