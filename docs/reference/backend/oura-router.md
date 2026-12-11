# Reference celého serverového routeru Oura

[Reference](../README.md) · [Technický kontext](../../technika/oura-pripojeni-a-klient.md) · [API](../../api/operace/oura.md)

Všech 21 vlastních definic routeru má výklad podle statického čtení zdroje. Původní izolované kontroly 16 starších těl zůstávají historickým důkazem svého rozsahu; současné podepsané helpery, DB zápis spotřeby a konfigurační brána byly při této aktualizaci pouze staticky přečteny. Dekorátory, autentizační a souhlasové dependencies, PostgreSQL, nginx ani skutečný poskytovatel se nespouštěly.

## Modul `backend/routers/oura.py`

<a id="symbol-9690087dbd08ac3f"></a>
### `_state_klic`

**ID:** `SYMBOL-9690087dbd08ac3f` · **Umístění:** `backend/routers/oura.py:98–101`

```python
_state_klic() -> bytes
```

Odvodí binární HMAC klíč pro jediný účel podepisování záložního Oura state.

**Vstupy, výsledek, účinky a meze:** Čte `settings.jwt_secret_key`, zakóduje jej UTF-8 a použije jako klíč HMAC-SHA256 nad pevným kontextem `gb-oura-oauth-state:v1`. Vrací 32 bajtů digestu. Nevytváří nové tajemství, state ani token. Změna JWT tajemství zneplatní dříve vydané fallbacky.

**Volající a použití:** `_podpis`.

<a id="symbol-9d5d6379d487b7b6"></a>
### `_podpis`

**ID:** `SYMBOL-9d5d6379d487b7b6` · **Umístění:** `backend/routers/oura.py:104–106`

```python
_podpis(user_id: int, exp: int, nonce: str) -> str
```

Vytvoří autentizační značku přesných polí záložního state.

**Vstupy, výsledek, účinky a meze:** Sestaví UTF-8 zprávu `s1:user_id:exp:nonce` a vrátí 64 malých hex znaků HMAC-SHA256 s účelově odvozeným klíčem. Parametry samostatně nevaliduje; přijímaný formát kontroluje až ověřovací helper.

**Volající a použití:** `_create_state_signed` a `_pop_state_user_id_signed`.

<a id="symbol-37f046e4ff4ad9a8"></a>
<!-- Kompatibilní kotva staré reference; odstraněný helper ani jeho registrní kartu neobnovuje. -->
<a id="_create_state_in_memory"></a>

<a id="symbol-d3d3600043e1df4f"></a>
### `_create_state_signed`

**ID:** `SYMBOL-d3d3600043e1df4f` · **Umístění:** `backend/routers/oura.py:109–114`

```python
_create_state_signed(user_id: int, now: datetime | None = None) -> str
```

Vydá podepsaný fallback, který k ověření nepotřebuje procesovou mapu vydaných hodnot.

**Vstupy, výsledek, účinky a meze:** Výchozí čas je aktuální UTC. Expirace je celočíselný timestamp za deset minut. Nonce vzniká z `token_urlsafe(16)` a tečky případně nahradí podtržítkem. Výstup je `s1.<int user_id>.<exp>.<nonce>.<podpis>`. Funkce nic nezapisuje; jednorázovost vzniká až při spotřebování.

**Volající a použití:** `_create_state` po chybě primárního DB vydání.

<a id="symbol-50f33e0e5aa240df"></a>
<!-- Kompatibilní kotva staré reference; odstraněný helper ani jeho registrní kartu neobnovuje. -->
<a id="_pop_state_user_id_in_memory"></a>

<a id="symbol-1e816ad8f3b70c56"></a>
### `_pop_state_user_id_signed`

**ID:** `SYMBOL-1e816ad8f3b70c56` · **Umístění:** `backend/routers/oura.py:126–153`

```python
_pop_state_user_id_signed(state: str, now: datetime | None = None) -> int | None
```

Ověří tvar, podpis, čas a procesovou jednorázovost fallbacku.

**Vstupy, výsledek, účinky a meze:** Fullmatch přijímá jen prefix `s1`, userId a exp po 1–12 ASCII číslicích, nonce 1–64 znaků `A–Z a–z 0–9 _ -` a 64 malých hex znaků. Podpis porovnává přes `hmac.compare_digest`. Odstraní procesové záznamy s expirací přísně menší než aktuální celé sekundy. Odmítá `exp < now` a `exp > now + 660 s`; rovnost nynějšímu timestampu ještě přijme. Platný podpis vloží do `_spotrebovane_podpisy` před návratem userId. Od commitu `ff281cb91` (verze backendu 1.56.0, nasazená 18. 11. 2026 z revize `1dae80729`; dřívější backend 1.55.3 z revize `035b7b1a9` tuto změnu neměl) hlídá strop `_MAX_SPOTREBOVANYCH` = 10 000: dokud je mapa plná, odebírá otisk s nejdřívější expirací; přihlášení tím neselže. Paměť drží jen již použité podpisy, ne vydané state.

**Chyby a souběh:** Špatný tvar vrátí None bez logu, špatný podpis či čas mají vlastní warning. Procesová mapa není sdílená mezi workery a restart ji smaže; otisk vyřazený kvůli stropu procesová kontrola znovu nepozná; globální jednorázovost doplňuje až DB helper volajícího.

**Volající a použití:** `_pop_state_user_id` po neúspěšné primární DB konzumaci.

<a id="symbol-848deb7a1bc4764b"></a>
### `_create_state`

**ID:** `SYMBOL-848deb7a1bc4764b` · **Umístění:** `backend/routers/oura.py:156–169`

```python
_create_state(db: AsyncSession, user_id: int) -> str
```

Upřednostní databázové vydání state a při libovolné chybě vydá podepsaný fallback.

**Vstupy, výsledek, účinky a meze:** Volá `oauth_state_service.create_state` s providerem `oura` a TTL deset minut. Při jakékoli Exception zaloguje fallback, zkusí rollback a jeho případnou chybu pouze zaloguje; potom vrátí `_create_state_signed`. Úspěšná primární větev fallback nevytváří.

**Volající a použití:** `oura_login` a `oura_login_url`.

<a id="symbol-fe33888498a58d8f"></a>
### `_pop_state_user_id`

**ID:** `SYMBOL-fe33888498a58d8f` · **Umístění:** `backend/routers/oura.py:172–196`

```python
_pop_state_user_id(db: AsyncSession, state: str) -> int | None
```

Spotřebuje nejprve primární DB state a potom ověří podepsaný fallback.

**Vstupy, výsledek, účinky a meze:** `consume_state(db,state,"oura")` má přednost. Jeho výjimka vede k logu a pokusu o rollback; ID odlišné od None se ihned vrátí. Jinak zavolá signed pop. None odmítne. Platný fallback je v tom okamžiku již označený v procesové paměti; poté musí `_zapis_spotrebu_podpisu_db` vrátit true. False callback odmítne. Neznámý state nikdy nenahrazuje identitou aktuálně přihlášeného účtu.

**Volající a použití:** `oura_callback` před výměnou kódu.

<a id="symbol-076813e7beaec364"></a>
### `_zapis_spotrebu_podpisu_db`

**ID:** `SYMBOL-076813e7beaec364` · **Umístění:** `backend/routers/oura.py:211–240`

```python
_zapis_spotrebu_podpisu_db(db: AsyncSession, state: str, user_id: int) -> bool
```

Zapíše otisk spotřebovaného podpisu do sdílené DB jednorázovosti.

**Vstupy, výsledek, účinky a meze:** Z již ověřeného tvaru vezme podpis a exp. Přidá `OAuthState` s providerem `oura_signed_used`, userId, expirací a `state_hash=SHA256("gb-oura-signed-used:v1:"+podpis)`; plaintext podpis ani celý state neukládá. Po commitu vrátí true.

**Chyby a souběh:** Současný interní volající předává již ověřený podepsaný state. Při přímém chybném vstupu ale regex nebo převod `exp` proběhne před `try` a může propagovat `AttributeError` či `ValueError`. U ověřeného vstupu libovolný `IntegrityError` — unikátní kolize i případný FK problém po smazání účtu — zaloguje replay, bezpečně rollbackne a vrátí false. Jiná DB výjimka po logu a rollbacku vrátí true: jde o výslovný fail-open při nedostupnosti DB, s jednorázovostí jen v paměti aktuálního procesu.

**Volající a použití:** `_pop_state_user_id`.

<a id="symbol-7f162350732cea21"></a>
### `_bezpecny_rollback`

**ID:** `SYMBOL-7f162350732cea21` · **Umístění:** `backend/routers/oura.py:243–247`

```python
_bezpecny_rollback(db: AsyncSession) -> None
```

Best-effort obnoví session po chybě DB zápisu spotřeby.

**Vstupy, výsledek, účinky a meze:** Čeká na `db.rollback()`. Jeho výjimku pouze zaloguje s tracebackem a vrací None; neprohlašuje session za znovu použitelnou.

**Volající a použití:** Obě chybové větve `_zapis_spotrebu_podpisu_db`.

<a id="symbol-5c815443723adbf0"></a>
### `_vyzaduj_konfiguraci`

**ID:** `SYMBOL-5c815443723adbf0` · **Umístění:** `backend/routers/oura.py:264–270`

```python
_vyzaduj_konfiguraci() -> None
```

Zastaví připojení nebo ruční sync, pokud server nemá ID i secret Oura klienta.

**Vstupy, výsledek, účinky a meze:** Při true z `oura_auth_service.je_nakonfigurovana` vrátí None. Jinak vyhodí HTTP 503 s objektem detailu obsahujícím `reason_code=oura_not_configured` a pevnou českou zprávu. Neověřuje redirect URI, síť, poskytovatele ani šifrovací klíč.

**Volající a použití:** Dependency pro `oura_login` a `oura_login_url`; tělo `oura_sync` a `oura_sync_full`.

<a id="symbol-4e17a60a98a87ac9"></a>
### `oura_login`

**ID:** `SYMBOL-4e17a60a98a87ac9` · **Umístění:** `backend/routers/oura.py:282–290`

```python
oura_login(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> RedirectResponse
```

Vrátí přesměrování na Oura autorizaci pro přihlášený účet.

**Vstupy, výsledek, účinky a meze:** GET /login vyžaduje get_current_user, DB a konfigurační dependency. Bez současně pravdivého Oura client ID a secret vrátí 503 ještě před vydáním state. Jinak od commitu `ff281cb91` (verze backendu 1.56.0, nasazená 18. 11. 2026 z revize `1dae80729`; dřívější backend 1.55.3 z revize `035b7b1a9` tuto změnu neměl) nejprve započítá pokus do limitu `rate_limit.oura_oauth_start_user_limit`: nejvýš 20 vydaných state za 10 minut na účet, společně s `oura_login_url`; další pokus v okně skončí HTTP 429 ještě před vydáním state. Limit drží paměť procesu a v prostředí `test` se nepočítá. Potom vydá state, vytvoří autorizační URL, zaloguje ID účtu a vrátí RedirectResponse 302. Tato starší GET registrace nemá deklarovanou souhlasovou dependency. Prostá URL z mobilního getLoginUrl sama nepřenáší bearer hlavičku do cizího prohlížeče.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-cf9089edffdc7d66"></a>
### `oura_login_url`

**ID:** `SYMBOL-cf9089edffdc7d66` · **Umístění:** `backend/routers/oura.py:299–307`

```python
oura_login_url(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> dict[str, str]
```

Vydá autorizační URL pro otevření samostatným prohlížečem.

**Vstupy, výsledek, účinky a meze:** POST /login-url má účet, DB, konfigurační dependency a souhlas THIRD_PARTY_INTEGRATIONS. Chybějící Oura ID/secret vrací 503 před vydáním state. Jinak od commitu `ff281cb91` (verze backendu 1.56.0, nasazená 18. 11. 2026 z revize `1dae80729`; dřívější backend 1.55.3 z revize `035b7b1a9` tuto změnu neměl) nejprve započítá pokus do limitu `rate_limit.oura_oauth_start_user_limit` (nejvýš 20 vydaných state za 10 minut na účet, společně s `oura_login`; další pokus v okně HTTP 429 před vydáním state), potom vytvoří state, předá jej autorizační službě a vrátí authorize_url. Log obsahuje ID účtu, nikoli state. Vynucení souhlasu určuje centrální require_consent.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-a515d100bd7854d0"></a>
### `_oura_result_html`

**ID:** `SYMBOL-a515d100bd7854d0` · **Umístění:** `backend/routers/oura.py:310–347`

```python
_oura_result_html(success: bool, message: str) -> str
```

Vytvoří českou návratovou stránku úspěchu nebo chyby připojení.

**Vstupy, výsledek, účinky a meze:** Bool success vybere ikonu, nadpis a barvu. Pevné CSS a HTML doplní pomocí replace včetně message; zprávu neescapuje. Současné callbacky předávají pevné vnitřní texty. Stránka neprovádí nové stažení dat ani přesměrování do mobilu, pouze vysvětluje návrat. Spodní poznámka od commitu `ff281cb91` (verze backendu 1.56.0, nasazená 18. 11. 2026 z revize `1dae80729`; dřívější backend 1.55.3 z revize `035b7b1a9` tuto změnu neměl) vyká a má diakritiku: „Tuto záložku můžete zavřít a vrátit se do aplikace GlucoBite.“

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** Čtyři výsledkové větve `oura_callback`: chybějící konfigurace, neplatný state, úspěch a chyba výměny.


<a id="symbol-6a80af83ac44326f"></a>
### `oura_callback`

**ID:** `SYMBOL-6a80af83ac44326f` · **Umístění:** `backend/routers/oura.py:357–402`

```python
oura_callback(code: str, state: str='', db: AsyncSession=Depends(get_db)) -> HTMLResponse
```

Spotřebuje OAuth state a vymění kód za připojení určeného účtu.

**Vstupy, výsledek, účinky a meze:** GET /callback má povinný code, state s výchozím prázdným textem a DB. Nepotřebuje bearer token. Od commitu `ff281cb91` (je v nasazeném backendu 1.56.0, revize `1dae80729`, nasazeno 18. 11. 2026; dřívější backend 1.55.3 tuto změnu neměl) má registrace v dekorátoru dependency `rate_limit.oura_callback_rate_limit`: nejvýš 30 požadavků za minutu z jedné IP adresy klienta; další požadavek v okně skončí HTTP 429 dřív, než se tělo funkce spustí, takže state nespotřebuje. Limit drží paměť procesu a v prostředí `test` se nepočítá. Pokud server není nakonfigurovaný, vrátí pevnou HTML 503 a state nespotřebuje. Jinak identitu získá výhradně přes spotřebování state; None vrátí HTML 400 bez exchange_code. Při platném ID čeká na výměnu kódu a vrátí HTML 200; při Exception loguje neredigovaný `str(e)` a vrací pevnou chybu s HTML 400. Spotřebovaný state se při chybě výměny neobnoví.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-0bc95d10382034e3"></a>
### `oura_status`

**ID:** `SYMBOL-0bc95d10382034e3` · **Umístění:** `backend/routers/oura.py:409–456`

```python
oura_status(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Vrátí stav nastavené Oury a oprávnění bez vydání tokenů.

**Vstupy, výsledek, účinky a meze:** Vyhledá OuraToken podle current_user.id a zvlášť vyhodnotí serverovou konfiguraci. Bez řádku vrátí connected=false a configured; při false i reason_code=oura_not_configured. S řádkem vrací connected=true, ISO časy expires_at/updated_at, scopes a jejich rozpad podle mezer, oprávnění SpO2 podle podřetězce, potřebu reconnectu, connection_state a stejné konfigurační položky. Connected vyjadřuje existenci tokenového řádku, configured jen pravdivost ID+secret; žádné z nich nepotvrzuje úspěšné stažení.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-40033b3b2bdb8a1d"></a>
### `oura_disconnect`

**ID:** `SYMBOL-40033b3b2bdb8a1d` · **Umístění:** `backend/routers/oura.py:464–468`

```python
oura_disconnect(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> None
```

Odpojí Oura integraci vlastního účtu.

**Vstupy, výsledek, účinky a meze:** POST /disconnect čeká na oura_auth_service.disconnect(db, user_id), deklarovaná odpověď je 204 bez těla. Vyžaduje účet, nemá souhlasovou bránu pro cestu ven. Rozsah odstranění tokenů vlastní služba; toto tělo samo nemaže historická zdravotní měření.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-e9678561020c981c"></a>
### `oura_sync`

**ID:** `SYMBOL-e9678561020c981c` · **Umístění:** `backend/routers/oura.py:476–483`

```python
oura_sync(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Spustí vynucené stažení posledních tří dní.

**Vstupy, výsledek, účinky a meze:** POST /sync má účet a souhlasovou dependency. V těle nejprve vyžaduje Oura ID i secret; bez nich vyhodí 503. Potom předá days_back=3 a force=True do sync_oura_data a vrátí celý její výsledek, včetně partial, skipped či error. Vlastní catch zde není.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-2ab3f80116553202"></a>
### `oura_sync_if_stale`

**ID:** `SYMBOL-2ab3f80116553202` · **Umístění:** `backend/routers/oura.py:505–539`

```python
oura_sync_if_stale(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Při návratu mobilu stáhne dva dny pouze při nezjištěné čerstvosti.

**Vstupy, výsledek, účinky a meze:** V chráněném těle ověří existenci tokenu, jinak not_connected. S tokenem a chybějícím ID/secret vrátí status=error a reason=oura_not_configured bez cloudového volání. Jinak čte procesovou _last_sync_ts podle účtu; rozdíl menší než 1200 sekund vrací jako fresh s ISO časem, jinak spustí dva dny s force=True. Budoucí čas rovněž projde jako fresh. Exception zaloguje jen jménem typu, zkusí rollback a vrátí status=error s reason. Catch těla nezachytává autentizaci, souhlas ani validaci před vstupem.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-389cbb86d21bb5dc"></a>
### `oura_sync_full`

**ID:** `SYMBOL-389cbb86d21bb5dc` · **Umístění:** `backend/routers/oura.py:547–553`

```python
oura_sync_full(days: int=90, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Spustí vynucený backfill s horní mezí 365 dní.

**Vstupy, výsledek, účinky a meze:** POST /sync/full přijímá days jako int query s výchozí hodnotou 90. V těle nejprve vyžaduje Oura ID i secret; pak předá min(days, 365) a force=True. Parametr nemá spodní mez; nula a záporné číslo se předají službě. Účet a souhlas se ověřují dependencies. Výsledek ani výjimku služby tato funkce nepřekládá.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-4631b11b42f3b1a0"></a>
### `oura_latest`

**ID:** `SYMBOL-4631b11b42f3b1a0` · **Umístění:** `backend/routers/oura.py:560–589`

```python
oura_latest(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Složí poslední spánek a poslední readiness pro odznak.

**Vstupy, výsledek, účinky a meze:** Pro účet provede dva samostatné dotazy podle date DESC s limitem jedna. Bez obou řádků available=false. Jinak vrací existující skóre a nullable hodnoty: teplotní odchylku zaokrouhlí na dvě místa i při nule; HRV na jedno místo jen při nenulové pravdivé hodnotě. Last_date vezme ze spánku, pokud existuje, jinak z readiness. Výsledek proto může spojit dvě různé noci a nemá zde vlastní limit stáří.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-5b89081f91d1c580"></a>
### `oura_sick_day_check`

**ID:** `SYMBOL-5b89081f91d1c580` · **Umístění:** `backend/routers/oura.py:597–611`

```python
oura_sick_day_check(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Předá serverové známky nemoci či zátěže bez dalšího výpočtu.

**Vstupy, výsledek, účinky a meze:** Autentizovaný GET volá check_sick_day_indicators(db, user_id). None převede na detected=false, ostatní výsledek předá beze změny. False samo nerozlišuje nepřítomnost známek a nedostatek dat. Tato čtecí route nemá přidanou souhlasovou dependency. Vhodnost interpretace hodnot musí posoudit karta vlastní služby.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


<a id="symbol-2aa87a1d8fc128c6"></a>
### `oura_morning_strain`

**ID:** `SYMBOL-2aa87a1d8fc128c6` · **Umístění:** `backend/routers/oura.py:619–641`

```python
oura_morning_strain(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> dict
```

Předá ranní skóre nebo důvod jeho nedostupnosti.

**Vstupy, výsledek, účinky a meze:** Autentizovaný GET volá calculate_morning_strain(db, user_id). None vrací jako available=false a reason=insufficient_data, jinak předá celý dict včetně data a neznámých komponent. Zde se nedoplňují nuly ani nemění skóre či návrh dávky. Podmínky použitelnosti noci vlastní výpočetní služba.

**Souvislosti:** [Připojení, stav a cache](../../technika/oura-pripojeni-a-klient.md) · [API všech operací](../../api/operace/oura.md) · [Jednotky a neznámo](../../medicina/oura-hodnoty-a-stari.md) · [Sběr a popředí](../../technika/oura-synchronizace.md).

**Volající a použití:** FastAPI router /oura, registrovaný v backend/main.py pod /api/v1; konkrétní metoda a klient jsou v API referenci.


