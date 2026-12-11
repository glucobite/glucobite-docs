# Reference API klienta dohledového centra

[Reference](../README.md) · [Komunikace dohledu](../../technika/dohled-api-klient.md) · [Dohled](../../dohled/README.md)

Vlastník: vývoj dohledu. Platnost podle [matice vydání](../../zmeny/vydani.md). Celý modul: 28 symbolů a 189 izolovaných kontrol původní implementace se syntetickým transportem.

## Modul `admin-dashboard/app/api_client.py`

<a id="symbol-8478e5eb276d8172"></a>
### `_assert_aggregate_anonymous`

**ID:** `SYMBOL-8478e5eb276d8172` · **Umístění:** `admin-dashboard/app/api_client.py:121`

```python
_assert_aggregate_anonymous(value: Any, depth: int=0) -> None
```

Odmítne v kontrolovaném agregátu vybrané identifikační klíče a texty podobné e-mailu.

**Vstupy, výsledek, účinky a meze:** Rekurzivně prochází hodnoty slovníků a seznamů; kořen má depth=0, depth>8 vyvolá aggregate_contract_mismatch i pro skalár. Názvy klíčů strip/lower porovnává s pevným seznamem, řetězcové hodnoty s e-mailovým regexem. Nález vyvolá aggregate_identifier_leak. Nekontroluje e-mailový tvar samotného názvu klíče, obecné identifikátory ani všechny myslitelné osobní údaje. Nemění vstup, neprovádí I/O. Volají get na šesti přesně určených cestách a specializované get_foods_not_found. Jde o strukturální filtr, nikoli důkaz anonymizace.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-133513d030d430bf"></a>
### `_assert_no_floats`

**ID:** `SYMBOL-133513d030d430bf` · **Umístění:** `admin-dashboard/app/api_client.py:142`

```python
_assert_no_floats(value: Any, depth: int=0) -> None
```

Odmítne desetinný typ v provozních datech pacientů.

**Vstupy, výsledek, účinky a meze:** Na depth>8 vyvolá patient_ops_contract_mismatch. Bool je výslovně povolen; float vyvolá patient_ops_health_data_leak bez ohledu na jméno pole. Prochází hodnoty dict a list. Celé číslo ani řetězec se neposuzují podle zdravotního významu; e-mail v jiném poli než štítku tato funkce neodmítne. Nemění vstup, bez I/O. Volá get_patient_ops až po kontrole struktury a pouze ve větvích, které do ní skutečně vstoupí.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-0faae466082f33fa"></a>
### `ApiError`

**ID:** `SYMBOL-0faae466082f33fa` · **Umístění:** `admin-dashboard/app/api_client.py:164`

```python
ApiError(Exception)
```

Nese krátký chybový kód pro rozhodování dohledu bez těla serverové chyby.

**Vstupy, výsledek, účinky a meze:** Vlastní stav tvoří code a volitelný http_status. Transport a validátory vytvářejí pevné kódy; běžné get je převádí na unknown, login/refresh je předávají volajícímu a audit na False. Samotná třída libovolný předaný řetězec nesanitizuje, proto bezpečnost popisu závisí na místě konstrukce.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-7f17b5520e79d885"></a>
### `ApiError.__init__`

**ID:** `SYMBOL-7f17b5520e79d885` · **Umístění:** `admin-dashboard/app/api_client.py:167`

```python
__init__(self, code: str, http_status: int | None=None) -> None
```

Uloží kód chyby a volitelný HTTP status.

**Vstupy, výsledek, účinky a meze:** code:str předá Exception, takže str(exc) obsahuje kód; http_status:int|None uloží samostatně. Bez další validace, bez odpovědního těla a bez I/O. Volají transport, _request a validační větve.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-5a8bc8f5f86a3655"></a>
### `TransportResponse`

**ID:** `SYMBOL-5a8bc8f5f86a3655` · **Umístění:** `admin-dashboard/app/api_client.py:174`

```python
TransportResponse()
```

Přenáší odpověď síťové vrstvy k dekódování klientem.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass má status:int, headers:email.message.Message a body:bytes. Zabraňuje běžnému přepsání atributů; vnořený objekt headers tím není hluboce neměnný. Typové anotace samy při konstrukci nekontrolují hodnoty. Vytváří transport, čtou _request a _json_request; žádné vlastní načítání.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-aa67b7ebb7c6d695"></a>
### `Transport`

**ID:** `SYMBOL-aa67b7ebb7c6d695` · **Umístění:** `admin-dashboard/app/api_client.py:180`

```python
Transport(Protocol)
```

Vymezuje zaměnitelné rozhraní synchronního HTTP přenosu.

**Vstupy, výsledek, účinky a meze:** Protocol požaduje request s metodou, URL, hlavičkami, tělem a timeoutem; výsledek TransportResponse. Sám síť nevolá a nezaručuje konkrétní výjimky nebo automatickou typovou kontrolu za běhu. Umožňuje izolovanou náhradu v ověření.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-daf428711ee432e8"></a>
### `Transport.request`

**ID:** `SYMBOL-daf428711ee432e8` · **Umístění:** `admin-dashboard/app/api_client.py:181`

```python
request(self, method: str, url: str, *, headers: dict[str, str], body: bytes | None, timeout: float) -> TransportResponse
```

Deklaruje operaci, kterou musí poskytovat použitý transport.

**Vstupy, výsledek, účinky a meze:** method a url jsou text; headers dict, body bytes|None a timeout float jsou pojmenované argumenty. Tělo protokolu je pouze deklarace. Skutečné účinky a chyby dodává implementace UrllibTransport nebo explicitní náhrada. Volá DashboardApiClient._request.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-7a5e28458d63d500"></a>
### `UrllibTransport`

**ID:** `SYMBOL-7a5e28458d63d500` · **Umístění:** `admin-dashboard/app/api_client.py:186`

```python
UrllibTransport()
```

Provádí synchronní přenos přes standardní urllib.

**Vstupy, výsledek, účinky a meze:** Nemá vlastní relaci, retry, cache nebo stav přihlašování. Jedinou operaci request používá výchozí DashboardApiClient. Přesměrování a nižší síťové chování přebírá z urllib; tato dokumentační kontrola neověřovala přenos přes síť ani pravidla přesměrování.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-4ec391ed38668484"></a>
### `UrllibTransport.request`

**ID:** `SYMBOL-4ec391ed38668484` · **Umístění:** `admin-dashboard/app/api_client.py:187`

```python
request(self, method: str, url: str, *, headers: dict[str, str], body: bytes | None, timeout: float) -> TransportResponse
```

Sestaví HTTP požadavek a převede vybraná síťová selhání na krátké kódy.

**Vstupy, výsledek, účinky a meze:** Request vzniká před try blokem, urlopen dostane timeout a v kontextovém správci se přečte celé tělo. Není zde explicitní limit bajtů. HTTPError se mapuje přes _http_code a zachová status, ale tělo a hlavičky se vynechají. TimeoutError/socket.timeout→timeout; URLError/OSError→source_unavailable; jiné výjimky propagují. Používá síť v běžné aplikaci; v ověření byl urlopen vždy nahrazen.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-92ec41cf71a954bf"></a>
### `_http_code`

**ID:** `SYMBOL-92ec41cf71a954bf` · **Umístění:** `admin-dashboard/app/api_client.py:203`

```python
_http_code(status: int) -> str
```

Převede vybrané HTTP statusy na slovník chyb klienta.

**Vstupy, výsledek, účinky a meze:** 401→unauthenticated, 403→admin_required, 422→contract_rejected, 429→rate_limited, 503→source_unavailable; všechno ostatní upstream_error. Bez I/O a bez interpretace těla. Volají UrllibTransport.request i _request náhradních transportů.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-8f4e75f4b2648346"></a>
### `BackendCredentials`

**ID:** `SYMBOL-8f4e75f4b2648346` · **Umístění:** `admin-dashboard/app/api_client.py:214`

```python
BackendCredentials()
```

Sdružuje přístupový token a obnovovací cookie v procesu dohledu.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass má access_token:str a refresh_cookie:str|None. Sama neověřuje podpis, expiraci, roli ani skutečnou platnost; nešifruje a nic neukládá. Vytváří login, spotřebovává úložiště relací a hlídač. Prohlížečová cookie je jiná vrstva.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-91a7fceaf1f1edc6"></a>
### `DashboardApiClient`

**ID:** `SYMBOL-91a7fceaf1f1edc6` · **Umístění:** `admin-dashboard/app/api_client.py:219`

```python
DashboardApiClient()
```

Zprostředkuje serverové přihlášení, čtení a audit mezi dohledem a backendem.

**Vstupy, výsledek, účinky a meze:** Vlastní základ URL, servisní klíč, transport, timeout a práh stáří. Token předává volající při každém použití; klient sám neuchovává session ani odpovědní cache. Metody jsou synchronní; web je přesouvá do vláken, provozní hlídač má vlastní pořadí. Obecná obálka a specializované validátory mají rozdílný rozsah.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-4cbf3d53d498b8f3"></a>
### `DashboardApiClient.__init__`

**ID:** `SYMBOL-4cbf3d53d498b8f3` · **Umístění:** `admin-dashboard/app/api_client.py:220`

```python
__init__(self, *, base_url: str, service_key: str, transport: Transport | None=None, timeout_seconds: float=4.0, stale_after_seconds: int=900) -> None
```

Připraví neměněnou konfiguraci jednotlivých požadavků klienta.

**Vstupy, výsledek, účinky a meze:** Pojmenované vstupy base_url, service_key, volitelný transport, timeout_seconds=4.0 a stale_after_seconds=900. Odstraní koncová lomítka base_url, použije transport or UrllibTransport a uloží hodnoty. Sám nekontroluje URL, neprázdnost klíče nebo kladnost limitů a neprovádí I/O. Skutečné hodnoty dodává konfigurace aplikace.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-35d248c9eba5a4f7"></a>
### `DashboardApiClient.login`

**ID:** `SYMBOL-35d248c9eba5a4f7` · **Umístění:** `admin-dashboard/app/api_client.py:235`

```python
login(self, email: str, password: str) -> BackendCredentials
```

Přihlásí správce běžným autentizačním endpointem a převezme dvojici přístupových údajů.

**Vstupy, výsledek, účinky a meze:** POST /api/v1/auth/login s JSON email/password, Accept a Content-Type; bez servisního klíče. Vyžaduje neprázdný access_token a přesné token_type=bearer. Zpracuje všechny Set-Cookie přes SimpleCookie, vezme první název obsahující refresh bez ohledu na velikost písmen a vyžaduje neprázdnou hodnotu. Nevyžaduje přesné jméno refresh_token. Chybný kontrakt→login_contract_mismatch, síťové ApiError propagují. Vrací BackendCredentials; vlastní roli neověřuje, relaci zakládá main.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-dd6ec37f0adfa32e"></a>
### `DashboardApiClient.refresh`

**ID:** `SYMBOL-dd6ec37f0adfa32e` · **Umístění:** `admin-dashboard/app/api_client.py:258`

```python
refresh(self, refresh_cookie: str | None) -> str
```

Vymění předanou obnovovací cookie za nový přístupový token.

**Vstupy, výsledek, účinky a meze:** Prázdná cookie→refresh_unavailable bez transportu. POST /api/v1/auth/refresh s Cookie refresh_token=\<hodnota> a Accept, bez těla, beareru a servisního klíče. Vyžaduje neprázdný text access_token a přesné bearer, jinak refresh_contract_mismatch. Vrací pouze token; nečte novou Set-Cookie a sama nerotuje serverovou relaci. Chyba se předá main nebo hlídači; následné zrušení relace patří volajícímu.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-79cb7aff4bba0a98"></a>
### `DashboardApiClient.get`

**ID:** `SYMBOL-79cb7aff4bba0a98` · **Umístění:** `admin-dashboard/app/api_client.py:285`

```python
get(self, endpoint: str, access_token: str, *, window: str | None=None) -> dict[str, Any]
```

Načte interní endpoint, ověří společnou obálku a rozliší známý výsledek od chyby.

**Vstupy, výsledek, účinky a meze:** endpoint je suffix interního prefixu, access_token poskytuje relace. U sedmi explicitních cest vyžaduje window z příslušné množiny; historie a errors 7d/30d/60d/90d, shadow 24h/7d/30d. Modelová historie přidá bucket=day. Jinde window nesmí být zadáno. Chyba okna vzniká před try a propaguje jako ApiError. Uvnitř try provede GET, JSON, _validate_envelope a pro šest přesných původních cest agregátní filtr data. ApiError→nová unknown obálka; jiné výjimky propagují. Cesta s ručně připojeným query už není totožná s přesným seznamem agregátů. Bez automatické obnovy tokenu, retry či cache.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-e5a8e5a659d2deb6"></a>
### `DashboardApiClient.get_study_invites`

**ID:** `SYMBOL-e5a8e5a659d2deb6` · **Umístění:** `admin-dashboard/app/api_client.py:318`

```python
get_study_invites(self, access_token: str) -> dict[str, Any]
```

Převede seznam metadat pozvánek na přehled stavů a počtů pro stránku Studie.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/auth/study/invites s bearerem, bez servisního klíče. JSON musí být list nejvýše 500 dictů s povolenými poli; code/code_hash se zvlášť odmítnou. id vyžaduje int (bool tím projde), used bool, note None nebo text do 120 znaků. Časy None nebo parsovatelné ISO s pásmem. Použití má přednost před expirací; nepoužitá expirace<=nyní je expired. Výstup zahodí id, ponechá note/časy/status a spočítá issued/used/unused/expired. Vytvoří čerstvou runtime obálku v čase klienta. Poznámka nemá e-mailový filtr. ApiError→unknown; skutečné kódy nevydává.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-933ae14c129542d9"></a>
### `DashboardApiClient.get_study_summary`

**ID:** `SYMBOL-933ae14c129542d9` · **Umístění:** `admin-dashboard/app/api_client.py:389`

```python
get_study_summary(self, access_token: str) -> dict[str, Any]
```

Zkontroluje početní a časovou strukturu náborového souhrnu v úspěšné čerstvé větvi.

**Vstupy, výsledek, účinky a meze:** Nejprve get /study/summary; jakýkoliv stav jiný než ok vrací bez této kontroly. U ok přijímá pouze accounts a registrations_series; počty total/active/inactive jsou nezáporné int bez bool, součet dílů musí být total, volitelná active_last_7d<=total. Řada nejvýše 200 bodů má přesná tři pole, parsovatelné datum, nezáporné počty, lexikálně rostoucí data a neklesající kumulaci. Poslední kumulace=total; prázdná řada jen pro total 0. Nekontroluje shodu denního přírůstku s rozdílem kumulací. Normalizuje account pole včetně None pro chybějící recent. Chyba→study_summary_contract_mismatch/unknown. Starý či degraded obsah projde pouze společnou obálkou.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-918d99c5fa6cc085"></a>
### `DashboardApiClient.get_foods_not_found`

**ID:** `SYMBOL-918d99c5fa6cc085` · **Umístění:** `admin-dashboard/app/api_client.py:459`

```python
get_foods_not_found(self, access_token: str, top: int=FOODS_NOT_FOUND_TOP) -> dict[str, Any]
```

Načte dvě tabulky nenalezených potravin a ověří jejich základní strukturu.

**Vstupy, výsledek, účinky a meze:** top má být int bez bool v1..100, výchozí 20; neplatné→unknown invalid_top bez sítě. Volá get /foods/not-found?top=N. Kontroluje data pouze pro ok/stale a ne-None. Povolí určená vrchní a řádková pole; vyžaduje sken/hledani list do 100, neprázdný klíč do 60 znaků, EAN regex 8–14 číslic, povinné nezáporné celočíselné pocet/off_neodpovedel bez bool a textové první/poslední datum odpovídající tvaru. Nepočítá EAN checksum, neparsuje kalendářní datum, nevynucuje délku seznamu<=top ani vztahy počtů. Metadata a volitelné pocet_off_odpovedel nejsou typově úplně validované. Nakonec agregátní filtr; chyba→unknown. Vrací původní data bez normalizace. Foods šablona jiné stavy nevykreslí.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-f68ff45fa1c34942"></a>
### `DashboardApiClient.get_patient_ops`

**ID:** `SYMBOL-f68ff45fa1c34942` · **Umístění:** `admin-dashboard/app/api_client.py:498`

```python
get_patient_ops(self, access_token: str) -> dict[str, Any]
```

Ověří základní provozní smlouvu pacientů pro vybrané stavy obálky.

**Vstupy, výsledek, účinky a meze:** Volá get /patients/ops. Jen ok/degraded/not_instrumented pokračují validací; stale, suppressed, conflict nebo unknown se vrátí přímo. Vyžaduje povolené top klíče, contract=patient-ops-v1, seznam do 50 řádků, povolené klíče řádku, známý stav, štítek regex P-šest malých hex znaků a seznam textových důvodů do 48 znaků. Potom _assert_no_floats přes celý data objekt. Vnořené struktury nejsou úplným schématem, celé zdravotní číslo či identifikátor v jiném textu se obecně neodhalí. Chyba→unknown, identifier/health_data_leak rozlišují důvod. Izolovaně doloženo, že zestárnutí už v get může tuto kontrolu přeskočit. Používají web Pacienti i hlídač; žádná změna backendu.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-0e3e400c7f592016"></a>
### `DashboardApiClient.audit`

**ID:** `SYMBOL-0e3e400c7f592016` · **Umístění:** `admin-dashboard/app/api_client.py:537`

```python
audit(self, access_token: str, *, action: str, section: str, occurred_at: str) -> bool
```

Pokusí se uložit povolenou událost do interního auditu.

**Vstupy, výsledek, účinky a meze:** Přijímá access_token, action, section, occurred_at. Akce/sekce mimo lokální allowlist→False bez sítě; errors v něm chybí, study a foods jsou přítomny. Jinak POST /audit-events s oběma přístupovými hlavičkami a kompaktním JSON. occurred_at klient neparsuje. Jen status 204→True, jiný status nebo ApiError→False; jiné výjimky propagují. Neprovádí retry ani deduplikaci. Zápis je na backendu, volající main při False varuje a může pokračovat ve zobrazení.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-652a1527e62aba9f"></a>
### `DashboardApiClient._auth_headers`

**ID:** `SYMBOL-652a1527e62aba9f` · **Umístění:** `admin-dashboard/app/api_client.py:552`

```python
_auth_headers(self, access_token: str) -> dict[str, str]
```

Vytvoří hlavičky interního čtecího či auditního požadavku.

**Vstupy, výsledek, účinky a meze:** Vrací nový dict Accept:application/json, Authorization:Bearer <access_token> a X-Dashboard-Service-Key z instance. Neověřuje token ani klíč. Volají get a audit; login, refresh a study invites mají vlastní sadu. Bez I/O samotného helperu.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-738117fa7bf3b6ef"></a>
### `DashboardApiClient._api_path`

**ID:** `SYMBOL-738117fa7bf3b6ef` · **Umístění:** `admin-dashboard/app/api_client.py:559`

```python
_api_path(self, endpoint: str) -> str
```

Připojí suffix k verzi interního rozhraní dohledu.

**Vstupy, výsledek, účinky a meze:** Vrací /api/internal/admin-dashboard/v1 + endpoint prostou konkatenací. Nevaliduje cestu ani nepřidává query escaping; řízené dotazy sestavuje get pomocí urlencode. Volají get a audit. Bez I/O.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-b9078eac495385de"></a>
### `DashboardApiClient._request`

**ID:** `SYMBOL-b9078eac495385de` · **Umístění:** `admin-dashboard/app/api_client.py:562`

```python
_request(self, method: str, path: str, *, headers: dict[str, str], body: bytes | None) -> TransportResponse
```

Předá sestavený požadavek transportu a normalizuje chybový status odpovědi.

**Vstupy, výsledek, účinky a meze:** Spojí uložené base a path, předá method/headers/body a timeout. Status>=400 vyvolá ApiError s _http_code a statusem, jinak vrací TransportResponse; explicitně tedy neodmítá 3xx z vlastního transportu. Výjimky transportu nezachytává. Bez retry; používají JSON, invites a audit.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-8ebfee9b0d4874ac"></a>
### `DashboardApiClient._json_request`

**ID:** `SYMBOL-8ebfee9b0d4874ac` · **Umístění:** `admin-dashboard/app/api_client.py:570`

```python
_json_request(self, method: str, path: str, *, headers: dict[str, str], payload: dict[str, Any] | None=None, authenticated: bool) -> dict[str, Any]
```

Zakóduje volitelné JSON tělo a vyžádá slovníkovou odpověď.

**Vstupy, výsledek, účinky a meze:** Payload None znamená chybějící tělo, jinak kompaktní json.dumps v UTF-8. Parametr authenticated je pouze deklarace místa použití a hned se zahodí; nepřidává hlavičku ani kontrolu role. Po _request dekóduje UTF-8 a JSON; chyba→invalid_json, neslovníkový kořen→invalid_json_shape. Vrátí dict json/headers. Vlastní limit velikosti a přísný zákaz nestandardních numerických literálů zde nejsou.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-47af88056e3337a4"></a>
### `DashboardApiClient._validate_envelope`

**ID:** `SYMBOL-47af88056e3337a4` · **Umístění:** `admin-dashboard/app/api_client.py:590`

```python
_validate_envelope(self, value: dict[str, Any]) -> dict[str, Any]
```

Ověří základní společná pole a promítne stáří do kopie obálky.

**Vstupy, výsledek, účinky a meze:** Vyžaduje schema_version přesně admin-dashboard-api-v1, state a freshness z allowlistů, textové generated_at/as_of/source_kind, data chybějící/None nebo dict. Nadbytečná pole ponechá; generated_at a source_kind kromě typu nevaliduje. Udělá mělkou kopii, při _is_stale přepíše state na stale kromě suppressed, freshness vždy stale. Vnořená data zůstávají sdílená. Chybné pole→ApiError; samostatné obsahové kontroly volají jiné metody.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-38114ddeea49ba0a"></a>
### `DashboardApiClient._is_stale`

**ID:** `SYMBOL-38114ddeea49ba0a` · **Umístění:** `admin-dashboard/app/api_client.py:615`

```python
_is_stale(self, envelope: dict[str, Any]) -> bool
```

Rozhodne, zda je obálka označená nebo časově vyhodnocená jako zastaralá.

**Vstupy, výsledek, účinky a meze:** Již stale freshness nebo state vrací True. Jinak parsuje as_of s náhradou Z za+00:00 a porovnává UTC nyní minus as_of > stale_after sekund; rovnost 900 při defaultu je ještě čerstvá. Neplatný či naivní čas→True při TypeError/ValueError. Budoucí čas není tímto pravidlem odmítnut. Bez I/O; _validate_envelope mění až svoji kopii.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

<a id="symbol-fca3072978e96777"></a>
### `DashboardApiClient._unknown_envelope`

**ID:** `SYMBOL-fca3072978e96777` · **Umístění:** `admin-dashboard/app/api_client.py:625`

```python
_unknown_envelope(error_code: str) -> dict[str, Any]
```

Vytvoří nedostupný výsledek s krátkým důvodem místo nulových hodnot.

**Vstupy, výsledek, účinky a meze:** Statická metoda použije nynější UTC s koncovým Z pro generated_at i as_of, schema v1, state/freshness unknown, source_kind not_instrumented, data None a error_code. Nemá cache ani I/O. Používají zachycené ApiError i main při chybějící konfiguraci; čerstvý čas vzniku této obálky neznamená dostupná data.

**Souvislosti:** [Tok požadavků a validace](../../technika/dohled-api-klient.md), [interní API](../../api/dohled.md), [Pacienti](../../dohled/pacienti.md), [Studie](../../dohled/studie.md).

