# Reference hlavního webu dohledu

[Reference](../README.md) · [Průchod webem](../../technika/dohled-web.md) · [Ovládání](../../dohled/ovladani.md)

Vlastník: vývoj a provoz dohledu. Platnost podle [matice vydání](../../zmeny/vydani.md). Tato stránka popisuje 69 symbolů main.py; zbývající tři symboly nové stránky Potraviny jsou v [její referenci](potraviny-stranka.md). Společně pokrývají všech 72 vlastních symbolů modulu. Kartu `create_app.backend_auth_status` z commitu `562be10e6` (17. 11. 2026) izolované kontroly níže nepokrývají. 172 izolovaných kontrol ověřilo původní těla a skutečné ASGI routy s explicitně syntetickými závislostmi. Skutečné šablony, prohlížeč a server nejsou tímto během potvrzeny.

## Modul `admin-dashboard/app/main.py`

<a id="symbol-eb5f8d00f8dec4c9"></a>
### `SessionExpired`

**ID:** `SYMBOL-eb5f8d00f8dec4c9` · **Umístění:** `admin-dashboard/app/main.py:60`

```python
SessionExpired(Exception)
```

Označuje ztrátu použitelné backendové relace při obnově tokenu.

**Vstupy, výsledek, účinky a meze:** Podtřída Exception bez vlastní metody, parametrů a I/O. refresh_if_needed ji vyvolá při zachyceném ApiError nebo když úložiště nepřijme nový token. require_admin ji zachytí, odstraní místní relaci a vrátí přihlášení s expired=1. Nejde o obecnou obálku všech chyb backendu: například nečekaný RuntimeError se touto větví automaticky nepřevádí.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-91f466eb590df8ec"></a>
### `SecurityHeadersMiddleware`

**ID:** `SYMBOL-91f466eb590df8ec` · **Umístění:** `admin-dashboard/app/main.py:64`

```python
SecurityHeadersMiddleware(BaseHTTPMiddleware)
```

Připojuje společné bezpečnostní a necachovací hlavičky k odpovědím dohledu.

**Vstupy, výsledek, účinky a meze:** Třída dědí BaseHTTPMiddleware a je registrována při create_app. Její vlastní chování je dispatch; neprovádí přihlášení, autorizaci ani síťovou filtraci. Hlavičky se doplňují až k odpovědi call_next. Nevytváří TLS, proxy allowlist ani browserovou ochranu mimo to, co konkrétní hlavička skutečně určuje.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-1b02e70c4ea0ea42"></a>
### `SecurityHeadersMiddleware.dispatch`

**ID:** `SYMBOL-1b02e70c4ea0ea42` · **Umístění:** `admin-dashboard/app/main.py:65`

```python
dispatch(self, request: Request, call_next)
```

Doplní nebo přepíše sedm hlaviček vrácené HTTP odpovědi.

**Vstupy, výsledek, účinky a meze:** Přijme Request a asynchronní call_next; po await vrací tentýž response s Cache-Control:no-store, Pragma:no-cache, CSP, X-Content-Type-Options:nosniff, X-Frame-Options:DENY, Referrer-Policy:no-referrer a Permissions-Policy zakazující kameru, mikrofon a geolokaci. CSP povoluje skripty self a cdn.jsdelivr.net, styl self, obrázky self/data a blokuje objekty i vložení stránky do rámu. Výjimku call_next sama nechytá; neslibuje tyto hlavičky pro každou odpověď vytvořenou vnější vrstvou serveru.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-c382c6cc5f296f13"></a>
### `_render`

**ID:** `SYMBOL-c382c6cc5f296f13` · **Umístění:** `admin-dashboard/app/main.py:77`

```python
_render(template: str, *, status_code: int=200, **context) -> HTMLResponse
```

Vykreslí pojmenovanou Jinja šablonu do HTML odpovědi.

**Vstupy, výsledek, účinky a meze:** template:str, volitelně status_code=200 a libovolný kontext předá TEMPLATES.get_template(...).render; vrací HTMLResponse. Produkční prostředí používá FileSystemLoader v templates a autoescape html/xml. V main jsou zaregistrovány funkce času, verzí a policy i filtry poznámek; jejich význam patří samostatným modulům. Chyby nenalezené šablony a vykreslení propagují. Neověřuje samo relaci; chráněné routy musí předat kontext až po kontrole.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-e235c8e2d4bfa577"></a>
### `_urlencoded`

**ID:** `SYMBOL-e235c8e2d4bfa577` · **Umístění:** `admin-dashboard/app/main.py:81`

```python
_urlencoded(request: Request) -> dict[str, str]
```

Přečte jednoduchý přihlašovací nebo odhlašovací formulář z těla požadavku.

**Vstupy, výsledek, účinky a meze:** Po oddělení parametrů Content-Type a trim/lower přijímá jen application/x-www-form-urlencoded, jinak {}. Přečte celé tělo, dekóduje striktní UTF-8 a volá parse_qs s keep_blank_values=True a max_num_fields=8. UnicodeDecodeError či ValueError vrací {}; duplicitní klíče mají poslední hodnotu. Limit je na počet položek, nikoli bajty těla: i jediná velmi dlouhá hodnota se načte. Formulářové hodnoty nevaliduje jako přihlašovací údaje či CSRF; to provádějí login/logout.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-32b3653f67005efd"></a>
### `_now`

**ID:** `SYMBOL-32b3653f67005efd` · **Umístění:** `admin-dashboard/app/main.py:93`

```python
_now() -> str
```

Vytvoří textové časové razítko UTC pro audit a kontext stránky.

**Vstupy, výsledek, účinky a meze:** Bez argumentů volá datetime.now(timezone.utc).isoformat a nahradí +00:00 znakem Z. Vrací str, nemění úložiště. Používá systémový čas dohledu, nikoli backendové as_of ani čas prohlížeče. Kontext fetched_at je čas sestavení stránky po auditu, ne okamžik pořízení všech dat. Formát ponechává případné mikrosekundy.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-b5f42c21d660311b"></a>
### `_parse_iso`

**ID:** `SYMBOL-b5f42c21d660311b` · **Umístění:** `admin-dashboard/app/main.py:97`

```python
_parse_iso(value: str | None) -> datetime | None
```

Pokusí se převést text ISO času na datetime.

**Vstupy, výsledek, účinky a meze:** None, netext a prázdný řetězec vrací None. U textu nahradí Z za +00:00 a zavolá datetime.fromisoformat; ValueError vrací None. Přijímá také čas bez pásma, který zůstane naive. Není zde vynucení UTC ani explicitní normalizace pásem. Volá seconds_between; samotný úspěšný převod dvou hodnot ještě nezaručuje, že je lze navzájem odečíst.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-0558f318d1d10d26"></a>
### `seconds_between`

**ID:** `SYMBOL-0558f318d1d10d26` · **Umístění:** `admin-dashboard/app/main.py:106`

```python
seconds_between(target: str | None, reference: str | None) -> int | None
```

Vrátí počet sekund mezi dvěma platnými časy vůči zadané referenci.

**Vstupy, výsledek, účinky a meze:** target a reference jsou text nebo None. Po _parse_iso při chybě kterékoli hodnoty vrací None, jinak int((target-reference).total_seconds()). Kladná hodnota znamená target po referenci, záporná před ní; zlomky se ořezávají směrem k nule. Jinja ji používá vůči časovému razítku snímku. Směs času bez pásma a s pásmem vyvolá TypeError, který helper nezachytí. Nejde o univerzální nikdy-nevyhazující převod všech syntakticky přijatých časů.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-c9b162cb5349f7f4"></a>
### `_build_default_client`

**ID:** `SYMBOL-c9b162cb5349f7f4` · **Umístění:** `admin-dashboard/app/main.py:176`

```python
_build_default_client(settings: DashboardSettings) -> DashboardApiClient | None
```

Sestaví klienta interního backendu, pokud je dostupný servisní klíč.

**Vstupy, výsledek, účinky a meze:** Přijme DashboardSettings, čte pouze read_runtime_secret(service-key); SecretUnavailable vrátí None. Jinak vytvoří DashboardApiClient s backend_origin, service_key, api_timeout_seconds a stale_after_seconds. Konstrukce není zdravotní kontrola backendu ani přihlášení správce. Jiné chyby čtení či konstrukce propagují. create_app volá továrnu, pokud nebyl předán pravdivý klient. Načtený klíč se drží v klientu; nejde o čtení secretu při každé stránce.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-bebf8cb741cdd5b4"></a>
### `_backup_files`

**ID:** `SYMBOL-bebf8cb741cdd5b4` · **Umístění:** `admin-dashboard/app/main.py:189`

```python
_backup_files(settings: DashboardSettings) -> dict[str, dict]
```

Získá společný snímek pěti oblastí provozních potvrzenek.

**Vstupy, výsledek, účinky a meze:** Přijme nastavení a synchronně vrátí backup_snapshot s osmi pojmenovanými cestami: hlavní záloha, NAS kopie, serverová záloha, certifikát, úklid a tři deníky selhání NAS/server/úklid. Žádnou cestu sama neotevírá, ale volaný snapshot soubory čte. Používá ji stránka Systém i callback hlídače. Noční testová brána je samostatný zdroj mimo tento snímek. Předání cesty není ověření obsahu či čerstvosti; pravidla patří backup_status. Volání v routě probíhá před render_section, nikoli v jeho pracovním vlákně.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-4a553f4e4fe6b6ad"></a>
### `_build_alert_watcher`

**ID:** `SYMBOL-4a553f4e4fe6b6ad` · **Umístění:** `admin-dashboard/app/main.py:234`

```python
_build_alert_watcher(settings: DashboardSettings, backend: DashboardApiClient | None) -> HAAlertWatcher | None
```

Pokusí se vytvořit provozního hlídače se společnými zdroji a kanály.

**Vstupy, výsledek, účinky a meze:** Při vypnutém alertingu nebo backend=None vrací None. Jinak čte povinné ha-webhook-url, admin-username, admin-password a vytváří HAAlertWatcher s klientem, URL dohledu, intervalem, opakováním, dvěma volitelnými secrety a callbackem potvrzenek. Od commitu `562be10e6` (je v nasazeném dohledu 1.18.0, revize `d47ce4be4`, nasazeno 18. 11. 2026; dřívější dohled 1.17.19 tuto změnu neměl) předává i announce_startup=True: hlídač po spuštění pošle jednu zprávu, že běží a vidí data (komponenta watcher_started; kdy a s jakým obsahem, popisují karty `HAAlertWatcher.__init__` a `HAAlertWatcher.run_cycle` v referenci hlídače). SecretUnavailable či ValueError vede k warning a None; ostatní výjimky propagují. Volitelné kanály mohou chybět jednotlivě. Konstruktor ještě nespouští smyčku a nepotvrzuje doručení; start zajišťuje lifespan.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-03a3c2a5f3307e19"></a>
### `_build_alert_watcher.lambda#1`

**ID:** `SYMBOL-03a3c2a5f3307e19` · **Umístění:** `admin-dashboard/app/main.py:259`

```python
lambda
```

Na vyžádání hlídače načte nový snímek provozních potvrzenek.

**Vstupy, výsledek, účinky a meze:** Callback bez parametrů uzavírá settings a vrací _backup_files(settings). Předán jako backup_reader do HAAlertWatcher. Není to při konstrukci předem uložený výsledek: každé skutečné vyvolání deleguje nové čtení. Neodesílá zprávu ani samo neurčuje interval. Chyby a konkrétní obsah přebírá z _backup_files/backup_status.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-f603c2438b2084fb"></a>
### `_optional_secret`

**ID:** `SYMBOL-f603c2438b2084fb` · **Umístění:** `admin-dashboard/app/main.py:270`

```python
_optional_secret(name: str) -> str | None
```

Převede očekávanou nedostupnost volitelného kanálu na None.

**Vstupy, výsledek, účinky a meze:** Přijme název a vrací read_runtime_secret(name). Pouze SecretUnavailable zachytí, zapíše informační log s názvem a vrátí None. Nedává náhradní URL ani nenahrazuje povinný hlavní webhook. Ověření jména a čtení souboru zůstává konfigurační čtečce; například UnicodeDecodeError se touto větví neodchytí. Volá továrna hlídače pro sekundární webhook a deadman ping.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-886c7ab944b3e9b5"></a>
### `create_app`

**ID:** `SYMBOL-886c7ab944b3e9b5` · **Umístění:** `admin-dashboard/app/main.py:279`

```python
create_app(*, settings: DashboardSettings | None=None, api_client: DashboardApiClient | None=None, alert_watcher: HAAlertWatcher | None=None) -> FastAPI
```

Sestaví samostatnou FastAPI aplikaci dohledu a její uzavřený stav.

**Vstupy, výsledek, účinky a meze:** Keyword-only settings, api_client a alert_watcher jsou volitelné. Operátor or použije továrnu i pro nepravdivý předaný objekt; None hlídače samo nevynutí vypnutí. Vytvoří nové InMemorySessionStore, lifespan, bezpečnostní middleware, mount /static a čtrnáct vlastních HTTP operací. docs/redoc/openapi jsou vypnuté. Vnitřní funkce sdílejí config/backend/watcher/sessions; vrací aplikaci. Běžný modul na konci create_app volá, a proto může číst skutečné secrety již při importu. Neprovádí migrace ani start backendu.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-7c0a0c1d93206890"></a>
### `create_app.lifespan`

**ID:** `SYMBOL-7c0a0c1d93206890` · **Umístění:** `admin-dashboard/app/main.py:291`

```python
lifespan(application: FastAPI)
```

Spustí a při ukončení zruší asynchronní úlohu hlídače.

**Vstupy, výsledek, účinky a meze:** Async context manager přijme FastAPI aplikaci. Pokud watcher existuje, create_task(watcher.run(), name=ha-alert-watcher); stav alert_watcher_started nastaví podle existence vytvořené úlohy a pak yield. V finally úlohu cancel a await se suppress(CancelledError). Stavový příznak se nevrací na False a nesleduje task.done či výsledek. Předčasně dokončený hlídač proto může zůstat označen armed. Jiná výjimka úlohy se při await nepolyká. Bez watcher se úloha nevytvoří.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-7fb7d577f9e11d48"></a>
### `create_app.session_for`

**ID:** `SYMBOL-7fb7d577f9e11d48` · **Umístění:** `admin-dashboard/app/main.py:312`

```python
session_for(request: Request) -> SessionRecord | None
```

Najde místní relaci podle cookie přijatého požadavku.

**Vstupy, výsledek, účinky a meze:** Request.cookies čte klíčem config.session_cookie a deleguje sessions.get; vrací SessionRecord nebo None. Úložiště kontroluje idle/absolute expiraci a při úspěchu posouvá touched_at, takže i tato kontrola je aktivitou relace. Neobnovuje backendový token ani nekontroluje roli přes síť. Používají require_admin a logout. Chybějící či cizí cookie sama nepředstavuje záznam v úložišti.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-3c8780c5870cec4b"></a>
### `create_app.expired_response`

**ID:** `SYMBOL-3c8780c5870cec4b` · **Umístění:** `admin-dashboard/app/main.py:315`

```python
expired_response() -> RedirectResponse
```

Vrátí přesměrování po ztrátě backendového přihlášení.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vytvoří RedirectResponse /login?expired=1 se statusem 303 a výslovně smaže session cookie pro path=/. Samotný helper neodstraňuje položku úložiště; to musí předem provést require_admin či render_section. Přihlašovací stránka podle expired=1 zobrazí zprávu o vypršení. Rozlišuje se od obyčejné chybějící místní relace, která vede na /login bez tohoto parametru.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-593f971a1c1c1b3f"></a>
### `create_app.refresh_if_needed`

**ID:** `SYMBOL-593f971a1c1c1b3f` · **Umístění:** `admin-dashboard/app/main.py:323`

```python
refresh_if_needed(request: Request, record: SessionRecord) -> None
```

Před načítáním stránky obnoví dostatečně starý přístupový token.

**Vstupy, výsledek, účinky a meze:** Request a SessionRecord; při backend=None končí. Stáří now−validated_at pod access_refresh_after_seconds končí, rovnost již obnovuje. V asyncio.to_thread volá backend.refresh s uloženou refresh cookie. ApiError loguje a převádí na SessionExpired; jiná chyba propaguje. Poté sessions.rotate_access_token(cookie,token), jehož None také znamená SessionExpired. Úspěch vrací None a mění credentials/validated_at. Jedna stránka provede tento krok před souběhem zdrojů; více současných požadavků se tím globálně neserializuje.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-c31f13af7d9e92ca"></a>
### `create_app.require_admin`

**ID:** `SYMBOL-c31f13af7d9e92ca` · **Umístění:** `admin-dashboard/app/main.py:346`

```python
require_admin(request: Request) -> SessionRecord | RedirectResponse
```

Vyžádá použitelnou relaci pro chráněnou stránku.

**Vstupy, výsledek, účinky a meze:** Request předá session_for. None →303 /login, bez explicitního smazání cookie. Jinak await refresh_if_needed; při SessionExpired zruší místní záznam a vrátí expired_response. Úspěch vrací SessionRecord. Název neznamená samostatný lokální seznam rolí: platnost administrátorského přístupu dokládají backendové odpovědi a jejich kontrola po načtení. Jiné výjimky obnovy se nepřevádějí automaticky na přihlášení.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-31cea7837b5b51e1"></a>
### `create_app.session_still_authenticated`

**ID:** `SYMBOL-31cea7837b5b51e1` · **Umístění:** `admin-dashboard/app/main.py:357`

```python
session_still_authenticated(sources: dict[str, dict]) -> bool
```

Rozpozná odvolané přihlášení nebo administrátorské oprávnění v odpovědích zdrojů.

**Vstupy, výsledek, účinky a meze:** Přijme mapu zdrojových obálek. Vrací False, pokud jakákoli hodnota je dict s error_code unauthenticated nebo admin_required; jinak True. Stav state přitom není rozhodující. Timeout, jiný error_code i hodnota jiného typu samy nepředstavují odvolání relace. Neprovádí kryptografické ověření tokenu ani validaci struktury všech dat. Volá render_section před auditem zobrazení a vykreslením.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-36b106c663499efc"></a>
### `create_app.gather_sources`

**ID:** `SYMBOL-36b106c663499efc` · **Umístění:** `admin-dashboard/app/main.py:367`

```python
gather_sources(jobs: dict[str, Callable[[], dict]]) -> dict[str, dict]
```

Souběžně načte zdroje jedné stránky s místním omezením počtu prací.

**Vstupy, výsledek, účinky a meze:** Přijme dict názvů a synchronních callbacků. Pro každé volání vytvoří nový asyncio.Semaphore(max(1, fetch_concurrency)), spustí vnitřní run přes gather a vrátí dict zip původních klíčů a výsledků. Prázdná mapa dává {} a pořadí výsledků odpovídá pořadí klíčů. Limit platí pro tuto skupinu, nikoli všechny návštěvy dohledu. Nečekanou výjimku jobu neobaluje do unknown; přeruší úspěšný návrat celé stránky. Timeout jednotlivého transportu patří API klientovi.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-c813d123e135f986"></a>
### `create_app.gather_sources.run`

**ID:** `SYMBOL-c813d123e135f986` · **Umístění:** `admin-dashboard/app/main.py:377`

```python
run(job: Callable[[], dict]) -> dict
```

Spustí jeden blokující zdroj mimo obslužnou asynchronní smyčku.

**Vstupy, výsledek, účinky a meze:** Přijme Callable bez parametrů, pod async with semaphore await asyncio.to_thread(job), vrací jeho dict. Semafor je uzavřený z konkrétního gather_sources. Záměr je nezablokovat smyčku urllib voláním a držet počet aktivních prací; nenastavuje samostatný celkový timeout ani retry. Chyby callbacku propagují do gather. Semafor se uvolní i při chybě.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-5562c1a62b2d2984"></a>
### `create_app.unsafe_request_allowed`

**ID:** `SYMBOL-5562c1a62b2d2984` · **Umístění:** `admin-dashboard/app/main.py:385`

```python
unsafe_request_allowed(request: Request) -> bool
```

Kontroluje Host a případný Origin u přihlášení a odhlášení.

**Vstupy, výsledek, účinky a meze:** Z Request.headers vezme host před prvním dvojtečkovým oddělovačem, převede na malá písmena a požaduje členství v allowed_hosts. Origin nepřítomný, prázdný či doslovné null dovolí; jinak vyžaduje přesné členství v allowed_origins. Vrací bool bez I/O. Toto dělení Host není plný parser IPv6. Helper není obecný middleware všech GET rout a nenahrazuje formulářové CSRF, TLS nebo proxy pravidla. Neplatný původ vede u obou POST rout k403 request_not_allowed.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-4fa4ff73b728b46c"></a>
### `create_app.fetch`

**ID:** `SYMBOL-4fa4ff73b728b46c` · **Umístění:** `admin-dashboard/app/main.py:399`

```python
fetch(record: SessionRecord, endpoint: str, *, window: str | None=None) -> dict
```

Předá běžné čtení administrátorského endpointu klientovi backendu.

**Vstupy, výsledek, účinky a meze:** SessionRecord, endpoint:str a keyword window=None; při chybějícím backendu vrátí DashboardApiClient._unknown_envelope(secret_unavailable). Jinak backend.get(endpoint,access_token,window=window). Sama neprovádí refresh ani filtrování struktury. Volá se přes callbacky stránek či přihlašovací sondu, obvykle v pracovním vlákně. Klient řeší očekávané chyby; nečekané chyby zde nejsou zachyceny.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-c56458086b9f2ff8"></a>
### `create_app.fetch_study_invites`

**ID:** `SYMBOL-c56458086b9f2ff8` · **Umístění:** `admin-dashboard/app/main.py:404`

```python
fetch_study_invites(record: SessionRecord) -> dict
```

Předá načtení metadat studijních pozvánek specializovanému klientovi.

**Vstupy, výsledek, účinky a meze:** Přijme relaci; bez backendu vrátí unknown secret_unavailable, jinak backend.get_study_invites s access tokenem. Výsledkem je klientská obálka, nikoli přímý seznam tokenů pozvánek. Používá study callback. Nemění pozvánky, neodesílá email a neobnovuje přihlášení. Kontroly povolených polí patří API klientovi.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-c545da2b03570c39"></a>
### `create_app.fetch_patient_ops`

**ID:** `SYMBOL-c545da2b03570c39` · **Umístění:** `admin-dashboard/app/main.py:409`

```python
fetch_patient_ops(record: SessionRecord) -> dict
```

Předá čtení provozního přehledu pacientů specializované kontrole odpovědi.

**Vstupy, výsledek, účinky a meze:** SessionRecord; bez klienta unknown secret_unavailable, jinak backend.get_patient_ops(access_token). Routa patients používá tuto cestu místo obecného fetch. Skutečný rozsah ochrany dat určuje API klient včetně popsané mezery pro stale obálky; samotný docstring helperu není důkaz úplné anonymizace. Nečte zdravotní databázi přímo a neprovádí aktualizaci pacienta.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-5551e54bd07469fa"></a>
### `create_app.fetch_study_summary`

**ID:** `SYMBOL-5551e54bd07469fa` · **Umístění:** `admin-dashboard/app/main.py:424`

```python
fetch_study_summary(record: SessionRecord) -> dict
```

Předá načtení souhrnu náboru a aktivity studie.

**Vstupy, výsledek, účinky a meze:** Relaci převádí na access_token pro backend.get_study_summary; při backend=None vrací jednotnou unknown obálku secret_unavailable. Bez dalších argumentů, výběru okna nebo lokálního přepočtu počtů. Používá study společně s pozvánkami. Která pole klient přijímá a jak backend počítá souhrn, popisují odpovídající vrstvy; tento obal sám jejich platnost nezvyšuje.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-89103231cd08285c"></a>
### `create_app.history_window`

**ID:** `SYMBOL-89103231cd08285c` · **Umístění:** `admin-dashboard/app/main.py:429`

```python
history_window(request: Request) -> str
```

Vybere podporované okno historie ze stránky.

**Vstupy, výsledek, účinky a meze:** Query parametr window smí být přesně 7d,30d,90d; absence nebo libovolný jiný text vrací 7d. Například 60d není platná volba uživatele, ačkoli některé routy samy načítají 60d pro srovnání. Bez I/O a změny relace. Výsledek používají Přehled, Systém, Účty a souhlasy a Chyby appky; nevztahuje se automaticky na všechny jejich aktuální či srovnávací zdroje.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-77c2a0e4cfe34c0d"></a>
### `create_app.audit`

**ID:** `SYMBOL-77c2a0e4cfe34c0d` · **Umístění:** `admin-dashboard/app/main.py:433`

```python
audit(record: SessionRecord, action: str, section: str) -> bool
```

Pokusí se odeslat auditní událost a rozliší nepotvrzené doručení.

**Vstupy, výsledek, účinky a meze:** SessionRecord, action a section; při existujícím backendu volá backend.audit(access_token,action,section,occurred_at=_now()). Bez něj delivered=False. Nepravdivý výsledek zapíše warning a vrátí jej; nevyvolává sám chybu ani nemá retry. Nečekaná výjimka backend.audit však propaguje. Volají login/logout a context přes to_thread. Neuchovává vlastní trvalou frontu a neprokazuje zápis v databázi samotným pokusem.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-9e7a6788cd6c7159"></a>
### `create_app.context`

**ID:** `SYMBOL-9e7a6788cd6c7159` · **Umístění:** `admin-dashboard/app/main.py:450–481`

```python
context(request: Request, record: SessionRecord, section: str, **sources: dict) -> dict
```

**Účel:** Sestaví společný kontext renderované stránky včetně provozních deklarací a volitelného veřejného hostu.

**Vstupy a předpoklady:** Request, relace, section a lokální kwargs sources; uzavřená config instance z create_app a existující audit/browser-policy pomocníci.

**Výstup:** Slovník s request, csrf_token, section, sources, fetched_at, history_window, study_target, dashboard_policy, provoz, server_ops, nas_copy_card a server_host. Poslední hodnota je config.public_server_host nebo None při falsey hodnotě.

**Postup a pravidla:** Pro audit přemapuje accounts-consents na accounts_consents a provenance na overview. Awaituje audit přes asyncio.to_thread; jeho bool výsledek nevyhodnocuje. Z lokální mapy vyjme history_window a study_target, doplní čas a browser_policy, config.provoz_context a veřejný host.

**Vedlejší účinky:** Existující audit může komunikovat s backendem a při neúspěchu logovat; pop mění lokální kwargs mapu. Samotné předání server_host veřejný server nekontaktuje.

**Chyby a meze:** Bez místního catch či vlastního timeoutu. Chyby pomocníků nebo neplatných přímých konfigurací mohou propagovat. Nepřítomný host je None, nepovinný whitespace string předaný přímo zůstává truthy; tento krok nic nenormalizuje ani neověřuje.

**Volající a návaznosti:** create_app.render_section po gather_sources a kontrole relace; _render předá výsledek šabloně. Veřejný host využívají study.html pro text příkazů a system.html jako zálohu jména v nápovědě.

**Čas a souběh:** Asynchronně čeká na audit ve vlákně; neprovádí nový fetch pro host. Config objekt zůstává zvolený při create_app, takže změna env jej sama neobnoví.

**Platnost:** aktuální statické čtení 30. 10. 2026; tato jednotka nebyla nově spuštěna. Kódový stav není důkaz nasazení ani dostupnosti adresy.

**Současný kód** (HEAD `b035f4456`; `nas_copy_card` je nasazené od dohledu 1.17.16 z 11. 11. 2026, `server_ops` nejpozději od dohledu 1.17.15 z 6. 11. 2026; obojí bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): `server_ops` je výsledek `config.server_ops_context()` (`project_dir`, `data_dir`, `ops_user`) a dosazuje cesty a uživatele do návodů stránky Systém. `nas_copy_card` je `bool(config.nas_copy_card)` a rozhoduje, zda Systém ukáže kartu Kopie záloh na NAS, nebo obecnou kartu Denní záloha. Obě hodnoty se čtou z konfigurace zvolené při `create_app`; nic nekontaktují.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-b2480487fff28b74"></a>
### `create_app.alerting_status`

**ID:** `SYMBOL-b2480487fff28b74` · **Umístění:** `admin-dashboard/app/main.py:483`

```python
alerting_status() -> str
```

Převede příznak založené úlohy a nastavení na stav hlídače.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrací armed, pokud dashboard.state.alert_watcher_started je pravdivé. Jinak off při vypnutí alertingu, nebo misconfigured při zapnutí. Nezkoumá dokončení úlohy, její poslední cyklus, platnost přihlášení či doručení webhooku. Příznak může po ukončení úlohy zůstat True. Stav se používá v health,ready a Systému; interpretace armed jako ověřeného běhu nebo doručování by byla silnější než tato implementace.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-77b0711214bc9f19"></a>
### `create_app.alerting_channels`

**ID:** `SYMBOL-77b0711214bc9f19` · **Umístění:** `admin-dashboard/app/main.py:503`

```python
alerting_channels() -> dict[str, bool]
```

Vrátí přítomnost nastavení dvou volitelných kanálů v hlídači.

**Vstupy, výsledek, účinky a meze:** Bez parametrů vrací dva bool klíče secondary_channel_configured a deadman_ping_configured. Vyhodnotí watcher is not None a jeho has_secondary_channel/has_deadman_ping. Bez hlídače oba False. Nečte přímo secrety, neprovede pokus o doručení ani neověří externí službu. Systém je vkládá spolu se stavem hlídače do sources.alerting; False nerozlišuje nezaložený soubor na hostu od nedostupného mountu v kontejneru.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-5bae3c61bb70a3fb"></a>
### `create_app.backend_auth_status`

**ID:** `SYMBOL-5bae3c61bb70a3fb` · **Umístění:** `admin-dashboard/app/main.py:533`

```python
backend_auth_status() -> str
```

Vrátí hodnotu pole `backend_auth` pro `/ready` a `/health`: vidí hlídač backend?

**Vstupy, výsledek, účinky a meze:** Bez parametrů; čte hlídače a příznak `alert_watcher_started` ze stavu aplikace. Výsledek: text `ok`, `unauthenticated`, `unreachable` nebo `unknown`. Bez hlídače nebo bez spuštěné úlohy hlídače vrátí `unknown`. Jinak přečte `watcher.backend_auth` (chybí-li, `unknown`) a propustí jen `ok`, `unauthenticated` a od commitu `2de86dc6b` (19. 11. 2026, verze dohledu 1.18.1) také `unreachable` (backend v posledním cyklu neodpověděl; dřív by z této hodnoty bylo `unknown`); cokoli jiného je `unknown`. Účinky: žádné; nevolá backend. Hodnota je jen informace: `status` zůstává `ready` a HTTP 200, protože skripty nasazení čtou `"status":"ready"` a `"alerting":"armed"`. Hodnota `armed` sama neříká, že backend přijímá servisní klíč. Volající: `create_app.health` a `create_app.ready`; čte ji `scripts/health-check.ps1` (řádek „dohled vidí backend“). Test: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md). Životní cyklus: vnořená funkce vzniká při `create_app`; vyhodnocuje se při každém požadavku. Kód od `562be10e6` (17. 11. 2026), verze dohledu 1.18.0, nasazené 18. 11. 2026 z revize `d47ce4be4`. Předchozí dohled 1.17.19 (`035b7b1a9`) ho neměl.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-76e377ee469342a9"></a>
### `create_app.health`

**ID:** `SYMBOL-76e377ee469342a9` · **Umístění:** `admin-dashboard/app/main.py:552`

```python
health()
```

Poskytne veřejný technický stav samotného adaptéru dohledu.

**Vstupy, výsledek, účinky a meze:** GET /health bez argumentu a bez require_admin vrací dict status ok při existujícím backend klientu, jinak degraded; mode api-adapter, alerting_status a od commitu `562be10e6` (verze dohledu 1.18.0, nasazená 18. 11. 2026 z revize `d47ce4be4`; dřívější dohled 1.17.19 z revize `035b7b1a9` tuto změnu neměl) i backend_auth: ok nebo unauthenticated podle posledního cyklu hlídače, od commitu `2de86dc6b` (19. 11. 2026, verze dohledu 1.18.1) také unreachable, když backend v posledním cyklu neodpověděl, jinak unknown (hlídač není, ještě nebyl spuštěn nebo cyklus neproběhl). Obě větve mají běžně HTTP 200. Nevolá backend ani kontrolu přihlášení; backend_auth je jen paměť posledního cyklu hlídače. Výsledek proto dokládá odpověď procesu a jeho sestavení, nikoli dostupnost databáze, dat či webhooku.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-65235649babde44d"></a>
### `create_app.ready`

**ID:** `SYMBOL-65235649babde44d` · **Umístění:** `admin-dashboard/app/main.py:561`

```python
ready()
```

Rozliší, zda byl sestaven klient backendu pro dohled.

**Vstupy, výsledek, účinky a meze:** GET /ready bez relace. Při backend=None vrací JSON HTMLResponse se statusem 503 a status not_ready/mode api-adapter. Jinak dict ready/mode/alerting s HTTP 200; od commitu `562be10e6` (verze dohledu 1.18.0, nasazená 18. 11. 2026 z revize `d47ce4be4`; dřívější dohled 1.17.19 z revize `035b7b1a9` tuto změnu neměl) navíc backend_auth (ok, unauthenticated, od commitu `2de86dc6b` z 19. 11. 2026, verze dohledu 1.18.1, také unreachable, nebo unknown z posledního cyklu hlídače), který stav ready ani HTTP 200 nemění. Off ani misconfigured hlídače nejsou důvodem 503. Bez živé sondy backendu, bez kontroly úspěšného loginu a bez ověření doručení. Obsah negativní větve nemá klíč alerting ani backend_auth.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-a81aaaecac1b1f0d"></a>
### `create_app.login_page`

**ID:** `SYMBOL-a81aaaecac1b1f0d` · **Umístění:** `admin-dashboard/app/main.py:578`

```python
login_page(request: Request)
```

Zobrazí přihlašovací formulář s novým odděleným CSRF tokenem.

**Vstupy, výsledek, účinky a meze:** GET /login přijme Request, vygeneruje token_urlsafe(32) a předá login.html request,error a login_csrf_token. Pouze query expired=1 nastaví zprávu o vypršení. Do odpovědi vloží cookie login_csrf_cookie: Secure,HttpOnly,SameSite=strict,path=/login,max_age=login_csrf_seconds. Neověřuje stávající relaci a nečte účet. Nové načtení formuláře nahradí token cookie; již otevřený starší formulář se tak může neshodovat.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-38968020a36f8234"></a>
### `create_app.login`

**ID:** `SYMBOL-38968020a36f8234` · **Umístění:** `admin-dashboard/app/main.py:601`

```python
login(request: Request)
```

Ověří přihlašovací formulář, zavolá backend a založí místní relaci.

**Vstupy, výsledek, účinky a meze:** POST /login: nejdříve Host/Origin, poté _urlencoded a neprázdné shodné CSRF cookie/form. Odmítnutí je 403 request_not_allowed nebo csrf_invalid. Chybějící email/password či klient vrací obecnou chybu formuláře s200. backend.login běží v to_thread; ApiError admin_required vrací 403, ostatní obecnou chybu 200. Po credentials vytvoří relaci, přes /overview sondou odmítne pouze unauthenticated/admin_required a relaci smaže. Jiný unknown výsledek přihlášení neblokuje. Po auditu vrací 303 /, nastaví Secure/HttpOnly/Strict session cookie path=/ na absolute limit a maže login CSRF cookie. Nečekané výjimky propagují.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-5c942da0fa4f652b"></a>
### `create_app.logout`

**ID:** `SYMBOL-5c942da0fa4f652b` · **Umístění:** `admin-dashboard/app/main.py:651`

```python
logout(request: Request)
```

Zruší relaci dohledu po ověření původu a formulářového tokenu.

**Vstupy, výsledek, účinky a meze:** POST /logout nejprve session_for. Bez relace 303 /login, bez explicitního smazání cookie a dalších kontrol. Jinak Host/Origin musí projít, CSRF formuláře se porovná s record.csrf_token; chyby 403 ponechají relaci. Následuje audit, sessions.destroy a303 /login se smazáním cookie path=/. Audit False neblokuje, ale nečekaná vyhozená výjimka zabrání následnému destroy. Backendový endpoint pro odvolání tokenu se nevolá. Obnova tokenu se před odhlášením neprovádí.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-f4b7e454feb7473d"></a>
### `create_app.render_section`

**ID:** `SYMBOL-f4b7e454feb7473d` · **Umístění:** `admin-dashboard/app/main.py:666`

```python
render_section(request: Request, record: SessionRecord, template: str, section: str, jobs: dict[str, Callable[[], dict]], **extras: object) -> HTMLResponse | RedirectResponse
```

Spojí souběžné načtení, kontrolu oprávnění a vykreslení jedné stránky.

**Vstupy, výsledek, účinky a meze:** Přijme request,record,template,section,jobs a extras. Await gather_sources; při autentizačním error_code ve zdrojích zničí relaci podle cookie, zaloguje sekci a vrátí expired_response bez renderu. Jinak vytvoří context se zdroji a extras a zavolá _render. Neautentizační unknown odpovědi předá šabloně, místo aby předstíral úspěšná data. Nečekanou chybu jobu, auditu či renderu nepolyká. Extras už byly vyhodnoceny volající routou.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-027b1e5a85c0f5d7"></a>
### `create_app.overview`

**ID:** `SYMBOL-027b1e5a85c0f5d7` · **Umístění:** `admin-dashboard/app/main.py:687`

```python
overview(request: Request)
```

Zobrazí chráněnou stránku Přehled.

**Vstupy, výsledek, účinky a meze:** GET / přijme Request, await require_admin a jeho RedirectResponse okamžitě vrátí. Při relaci připraví 7 callbacků: overview → /overview, models → /models, shadow → /model-a/shadow [7d], shadow_aggregate → /model-a/shadow-aggregate [7d], shadow_history → /history/model-a-shadow [window], shadow_aggregate_history → /history/model-a-shadow-aggregate [window], shadow_comparison → /history/model-a-shadow [60d]. Volá render_section s overview.html a sekcí overview. Volitelná historie používá history_window a kontext stejného jména. Aktuální stínové řezy mají vždy 7d a srovnání 60d; přepnutí okna tedy nemění všechny zdroje. Návratem je HTMLResponse nebo přesměrování; data ani nastavení aplikace tato routa nemění, audit zobrazení je samostatný provozní zápis.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-9b5fb8825352bd55"></a>
### `create_app.overview.lambda#1`

**ID:** `SYMBOL-9b5fb8825352bd55` · **Umístění:** `admin-dashboard/app/main.py:698`

```python
lambda
```

Načte základní provozní souhrn pro stránku Přehled.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /overview, window=None). Výsledek patří do sources.overview. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-6b07df697dd98487"></a>
### `create_app.overview.lambda#2`

**ID:** `SYMBOL-6b07df697dd98487` · **Umístění:** `admin-dashboard/app/main.py:699`

```python
lambda
```

Načte souhrn modelů pro stránku Přehled.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /models, window=None). Výsledek patří do sources.models. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-ff716a3c2b0fc44a"></a>
### `create_app.overview.lambda#3`

**ID:** `SYMBOL-ff716a3c2b0fc44a` · **Umístění:** `admin-dashboard/app/main.py:700`

```python
lambda
```

Načte detail stínového Modelu A pro stránku Přehled.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /model-a/shadow, window=7d). Výsledek patří do sources.shadow. Pevné okno 7d se volbou historie nemění. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-d475514c8b5268fe"></a>
### `create_app.overview.lambda#4`

**ID:** `SYMBOL-d475514c8b5268fe` · **Umístění:** `admin-dashboard/app/main.py:701`

```python
lambda
```

Načte agregovaný stínový výpočet pro stránku Přehled.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /model-a/shadow-aggregate, window=7d). Výsledek patří do sources.shadow_aggregate. Pevné okno 7d se volbou historie nemění. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-be3611be94794455"></a>
### `create_app.overview.lambda#5`

**ID:** `SYMBOL-be3611be94794455` · **Umístění:** `admin-dashboard/app/main.py:704`

```python
lambda
```

Načte historii detailního stínu pro stránku Přehled.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record a vybrané window; po vyvolání vrací fetch(record, /history/model-a-shadow, window=window). Výsledek patří do sources.shadow_history. Okno určuje history_window, tedy 7d/30d/90d. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-7a952773f48580bc"></a>
### `create_app.overview.lambda#6`

**ID:** `SYMBOL-7a952773f48580bc` · **Umístění:** `admin-dashboard/app/main.py:707`

```python
lambda
```

Načte historii agregovaného stínu pro stránku Přehled.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record a vybrané window; po vyvolání vrací fetch(record, /history/model-a-shadow-aggregate, window=window). Výsledek patří do sources.shadow_aggregate_history. Okno určuje history_window, tedy 7d/30d/90d. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-ca8d62eb6c6a8c8e"></a>
### `create_app.overview.lambda#7`

**ID:** `SYMBOL-ca8d62eb6c6a8c8e` · **Umístění:** `admin-dashboard/app/main.py:710`

```python
lambda
```

Načte pevný srovnávací podklad pro stránku Přehled.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /history/model-a-shadow, window=60d). Výsledek patří do sources.shadow_comparison. Pevné okno 60d se volbou historie nemění. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-ba775c21a3c28444"></a>
### `create_app.system`

**ID:** `SYMBOL-ba775c21a3c28444` · **Umístění:** `admin-dashboard/app/main.py:718`

```python
system(request: Request)
```

Zobrazí chráněnou stránku Systém.

**Vstupy, výsledek, účinky a meze:** GET /system přijme Request, await require_admin a jeho RedirectResponse okamžitě vrátí. Při relaci připraví 4 callbacků: system → /system, ingest_health → /system/ingest-health, ingest_history → /history/ingest [window], ingest_comparison → /history/ingest [60d]. Volá render_section s system.html a sekcí system. Přidává history_window a sources.alerting,backup,test_gate,versions. Lokální čtení _backup_files, read_test_gate_status a version_context se provede synchronně při sestavení argumentů před render_section; není součástí omezeného souběhu čtyř HTTP zdrojů. Testová brána není automaticky zdrojem hlídače. Návratem je HTMLResponse nebo přesměrování; data ani nastavení aplikace tato routa nemění, audit zobrazení je samostatný provozní zápis.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-06b8960346b582df"></a>
### `create_app.system.lambda#1`

**ID:** `SYMBOL-06b8960346b582df` · **Umístění:** `admin-dashboard/app/main.py:729`

```python
lambda
```

Načte stav systému pro stránku Systém.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /system, window=None). Výsledek patří do sources.system. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-1d0f84e96b3c5a90"></a>
### `create_app.system.lambda#2`

**ID:** `SYMBOL-1d0f84e96b3c5a90` · **Umístění:** `admin-dashboard/app/main.py:730`

```python
lambda
```

Načte aktuální zdraví toku dat pro stránku Systém.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /system/ingest-health, window=None). Výsledek patří do sources.ingest_health. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-5cee7b1c047b4a38"></a>
### `create_app.system.lambda#3`

**ID:** `SYMBOL-5cee7b1c047b4a38` · **Umístění:** `admin-dashboard/app/main.py:731`

```python
lambda
```

Načte historii příjmu pro stránku Systém.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record a vybrané window; po vyvolání vrací fetch(record, /history/ingest, window=window). Výsledek patří do sources.ingest_history. Okno určuje history_window, tedy 7d/30d/90d. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-d57f41acec4762e6"></a>
### `create_app.system.lambda#4`

**ID:** `SYMBOL-d57f41acec4762e6` · **Umístění:** `admin-dashboard/app/main.py:734`

```python
lambda
```

Načte pevné srovnání příjmu pro stránku Systém.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /history/ingest, window=60d). Výsledek patří do sources.ingest_comparison. Pevné okno 60d se volbou historie nemění. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-d0ea2e65dad6e527"></a>
### `create_app.models`

**ID:** `SYMBOL-d0ea2e65dad6e527` · **Umístění:** `admin-dashboard/app/main.py:763`

```python
models(request: Request)
```

Zobrazí chráněnou stránku Modely.

**Vstupy, výsledek, účinky a meze:** GET /models přijme Request, await require_admin a jeho RedirectResponse okamžitě vrátí. Při relaci připraví 2 callbacků: models → /models, model_a → /model-a/status. Volá render_section s models.html a sekcí models. Nenabízí zde zapnutí modelu ani změnu registru. Oba řezy nemají parametr historie; žádný výsledek sám neznamená klinické schválení. Návratem je HTMLResponse nebo přesměrování; data ani nastavení aplikace tato routa nemění, audit zobrazení je samostatný provozní zápis.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-56fca78289347518"></a>
### `create_app.models.lambda#1`

**ID:** `SYMBOL-56fca78289347518` · **Umístění:** `admin-dashboard/app/main.py:773`

```python
lambda
```

Načte souhrn modelových bran pro stránku Modely.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /models, window=None). Výsledek patří do sources.models. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-443e2acfac19de16"></a>
### `create_app.models.lambda#2`

**ID:** `SYMBOL-443e2acfac19de16` · **Umístění:** `admin-dashboard/app/main.py:774`

```python
lambda
```

Načte stav Modelu A pro stránku Modely.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /model-a/status, window=None). Výsledek patří do sources.model_a. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-e2cb384edbce48a6"></a>
### `create_app.accounts_consents`

**ID:** `SYMBOL-e2cb384edbce48a6` · **Umístění:** `admin-dashboard/app/main.py:779`

```python
accounts_consents(request: Request)
```

Zobrazí chráněnou stránku Účty a souhlasy.

**Vstupy, výsledek, účinky a meze:** GET /accounts-consents přijme Request, await require_admin a jeho RedirectResponse okamžitě vrátí. Při relaci připraví 3 callbacků: accounts → /accounts-consents, accounts_history → /history/accounts [window], accounts_comparison → /history/accounts [60d]. Volá render_section s accounts_consents.html a sekcí accounts-consents. Předává zvolené history_window. Auditní sekce se v context mapuje na accounts_consents. Routa neposkytuje editaci souhlasů ani jednotlivých účtů. Návratem je HTMLResponse nebo přesměrování; data ani nastavení aplikace tato routa nemění, audit zobrazení je samostatný provozní zápis.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-39ebe33667d36c11"></a>
### `create_app.accounts_consents.lambda#1`

**ID:** `SYMBOL-39ebe33667d36c11` · **Umístění:** `admin-dashboard/app/main.py:790`

```python
lambda
```

Načte aktuální souhrn účtů a souhlasů pro stránku Účty a souhlasy.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /accounts-consents, window=None). Výsledek patří do sources.accounts. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-b837b4e74d086991"></a>
### `create_app.accounts_consents.lambda#2`

**ID:** `SYMBOL-b837b4e74d086991` · **Umístění:** `admin-dashboard/app/main.py:791`

```python
lambda
```

Načte historii účtů pro stránku Účty a souhlasy.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record a vybrané window; po vyvolání vrací fetch(record, /history/accounts, window=window). Výsledek patří do sources.accounts_history. Okno určuje history_window, tedy 7d/30d/90d. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-c1cf5c042d67f455"></a>
### `create_app.accounts_consents.lambda#3`

**ID:** `SYMBOL-c1cf5c042d67f455` · **Umístění:** `admin-dashboard/app/main.py:794`

```python
lambda
```

Načte srovnání účtů pro stránku Účty a souhlasy.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /history/accounts, window=60d). Výsledek patří do sources.accounts_comparison. Pevné okno 60d se volbou historie nemění. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-0a8f31665757f699"></a>
### `create_app.patients`

**ID:** `SYMBOL-0a8f31665757f699` · **Umístění:** `admin-dashboard/app/main.py:802`

```python
patients(request: Request)
```

Zobrazí chráněnou stránku Pacienti.

**Vstupy, výsledek, účinky a meze:** GET /patients přijme Request, await require_admin a jeho RedirectResponse okamžitě vrátí. Při relaci připraví 2 callbacků: patients → fetch_patient_ops, system → /system. Volá render_section s patients.html a sekcí patients. K sources přidá version_context jako versions. /system slouží i ke srovnání dostupné APK s hlášenou verzí pacienta. Výklad jednotlivých verzí nastává až při renderu; dostupnost routy sama nedokládá anonymizaci každé odpovědi. Návratem je HTMLResponse nebo přesměrování; data ani nastavení aplikace tato routa nemění, audit zobrazení je samostatný provozní zápis.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-0246244bda5b63b7"></a>
### `create_app.patients.lambda#1`

**ID:** `SYMBOL-0246244bda5b63b7` · **Umístění:** `admin-dashboard/app/main.py:822`

```python
lambda
```

Načte specializovaný provozní přehled pacientů pro stránku Pacienti.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch_patient_ops(record). Výsledek patří do sources.patients. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-4decdb60772df399"></a>
### `create_app.patients.lambda#2`

**ID:** `SYMBOL-4decdb60772df399` · **Umístění:** `admin-dashboard/app/main.py:827`

```python
lambda
```

Načte nejnovější serverem hlášenou APK pro stránku Pacienti.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /system, window=None). Výsledek patří do sources.system. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-fe58b1b170b26f14"></a>
### `create_app.study`

**ID:** `SYMBOL-fe58b1b170b26f14` · **Umístění:** `admin-dashboard/app/main.py:836`

```python
study(request: Request)
```

Zobrazí chráněnou stránku Studie.

**Vstupy, výsledek, účinky a meze:** GET /study přijme Request, await require_admin a jeho RedirectResponse okamžitě vrátí. Při relaci připraví 2 callbacků: study_invites → fetch_study_invites, study_summary → fetch_study_summary. Volá render_section s study.html a sekcí study. Do context předá study_target z konfigurace. Routa sama nevytváří pozvánku ani neposílá zprávy; příznak cíle je vstup zobrazení, nikoli nově vypočtená podmínka přístupu. Návratem je HTMLResponse nebo přesměrování; data ani nastavení aplikace tato routa nemění, audit zobrazení je samostatný provozní zápis.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-a537bf0e15b7c13e"></a>
### `create_app.study.lambda#1`

**ID:** `SYMBOL-a537bf0e15b7c13e` · **Umístění:** `admin-dashboard/app/main.py:846`

```python
lambda
```

Načte metadata pozvánek pro stránku Studie.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch_study_invites(record). Výsledek patří do sources.study_invites. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-6c970fc898f281f6"></a>
### `create_app.study.lambda#2`

**ID:** `SYMBOL-6c970fc898f281f6` · **Umístění:** `admin-dashboard/app/main.py:847`

```python
lambda
```

Načte souhrn náboru pro stránku Studie.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch_study_summary(record). Výsledek patří do sources.study_summary. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-d610d40a9cbc737e"></a>
### `create_app.errors`

**ID:** `SYMBOL-d610d40a9cbc737e` · **Umístění:** `admin-dashboard/app/main.py:853`

```python
errors(request: Request)
```

Zobrazí chráněnou stránku Chyby appky.

**Vstupy, výsledek, účinky a meze:** GET /errors přijme Request, await require_admin a jeho RedirectResponse okamžitě vrátí. Při relaci připraví 1 callbacků: errors → /errors/top [window]. Volá render_section s errors.html a sekcí errors. Předává history_window. Prázdná data, stav sběru a chyby transportu se odlišují v obálce a šabloně. Main sám nečte volné texty chyb ani neprovádí jejich anonymizaci. Návratem je HTMLResponse nebo přesměrování; data ani nastavení aplikace tato routa nemění, audit zobrazení je samostatný provozní zápis.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-5987f36254b46b62"></a>
### `create_app.errors.lambda#1`

**ID:** `SYMBOL-5987f36254b46b62` · **Umístění:** `admin-dashboard/app/main.py:870`

```python
lambda
```

Načte agregované nejčastější chyby pro stránku Chyby appky.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record a vybrané window; po vyvolání vrací fetch(record, /errors/top, window=window). Výsledek patří do sources.errors. Okno určuje history_window, tedy 7d/30d/90d. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-2985cbc3fb0c71e9"></a>
### `create_app.provenance`

**ID:** `SYMBOL-2985cbc3fb0c71e9` · **Umístění:** `admin-dashboard/app/main.py:896`

```python
provenance(request: Request)
```

Zobrazí chráněnou stránku Provenance.

**Vstupy, výsledek, účinky a meze:** GET /provenance přijme Request, await require_admin a jeho RedirectResponse okamžitě vrátí. Při relaci připraví 1 callbacků: overview → /overview. Volá render_section s provenance.html a sekcí provenance. Auditní section se mapuje na overview. Jde o jinou šablonu nad stejným endpointem přehledu, nikoli samostatné API /provenance. Návratem je HTMLResponse nebo přesměrování; data ani nastavení aplikace tato routa nemění, audit zobrazení je samostatný provozní zápis.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

<a id="symbol-725300c4bc1155b1"></a>
### `create_app.provenance.lambda#1`

**ID:** `SYMBOL-725300c4bc1155b1` · **Umístění:** `admin-dashboard/app/main.py:905`

```python
lambda
```

Načte obálku se zdrojovými metadaty přehledu pro stránku Provenance.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů uzavírá record; po vyvolání vrací fetch(record, /overview, window=None). Výsledek patří do sources.overview. Nepředává parametr historie. Routa callback pouze sestaví; vlastní spuštění zajistí gather_sources.run v pracovním vlákně pod místním semaforem. Očekávané chyby převádí klient na obálky, nečekaná výjimka může zrušit návrat celé stránky. Callback sám nemění relaci ani neposílá audit.

**Souvislosti:** [Webový průchod](../../technika/dohled-web.md), [provozní diagnostika](../../provoz/dohled-pristup-a-pripravenost.md), [relace](relace-a-konfigurace.md), [API klient](api-klient.md), [Potraviny](potraviny-stranka.md).

**Doplněný přezkum 22. října:** změny celého souboru porovnány s přesnou starší revizí. Nových 30 kontrol ověřuje původní předání provozních deklarací a skutečné Jinja HTML; ostatní původní doklady zůstávají oddělené. [Rozsah a příprava nosiče](../../vyvoj/overeni-dokumentace.md#overeni-dohled-provozni-deklarace).
