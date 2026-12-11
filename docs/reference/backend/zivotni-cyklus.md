# Reference životního cyklu backendu

[Reference](../README.md) · [Architektura](../../technika/architektura.md) · [Start serveru](../../technika/start-serveru.md) · [Provozní kontroly](../../provoz/zdravi-serveru.md) · [Konfigurace](../../instalace/konfigurace-backendu.md)

Vlastník: správce backendu. Vydání: [snímek V1](../../zmeny/vydani.md). Stav: ruční významová kontrola všech symbolů níže uvedených devíti modulů včetně migračního callbacku. Nejde o provedený start, migraci, seed nebo zkoušku PostgreSQL zámků. Ověření produkční instalace z této reference nevyplývá. Doplněk z 13. 11. 2026 přidává čtyři modulové jednotky `config.py` (sůl, počet iterací, funkci otisku a množinu otisků známých slabých tajemství) a ve vlastním oddílu funkci `spravce_z_konfigurace` z `backend/services/donation/dokumenty.py`, která čte dvě pole `Settings`. U těchto karet se uvádějí jen jména, polohy a SHA souboru, ne hodnoty soli, počtu iterací nebo otisků.

Společný kontext: `main` sestavuje aplikaci, `config` vlastní nastavení, `database` pool a relace, `seed` počáteční data, `migrations/env` provedení migrací, `db_locks` souběh. `utils/tasks` vlastní živé asynchronní Task; `task_registry` vlastní pouze jejich hlášenou instrumentaci. `storage_health` je aktivní souborová sonda. Tyto poslední tři různé druhy stavu nelze zaměnit.

U každého symbolu následují skutečná signatura, význam parametrů/výsledku, chyby a účinky a volající kontext. Relativní modulové cesty se vztahují ke kořeni zdrojů; řádkové kotvy a SHA-256 jsou v pracovním registru. Databázové helpery předpokládají PostgreSQL a platné celočíselné identifikátory.


## Modul `backend/main.py`


<a id="symbol-713d47c67468276c"></a>

### `liveness`

Identita `SYMBOL-713d47c67468276c`.

```python
liveness()
```

Ověří dosažitelnost DB dotazem SELECT 1 bez vstupních parametrů. Vrací slovník ok/version, při výjimce odpověď HTTP 503 s db_unavailable.

**Účinky a chyby:** Otevírá spojení; selhání loguje. Žádný zápis dat ani test migrací či disku.

**Návaznosti:** FastAPI GET /api/health/live; kontejnerový healthcheck a nasazovací kontrola.


<a id="symbol-eba749f120cd84d0"></a>

### `readiness`

Identita `SYMBOL-eba749f120cd84d0`.

```python
readiness()
```

Vrátí DB a storage stavy, celkový ok jen při všech ok, jinak degraded, timestamp a dobu odpovědi v ms na dvě desetinná místa.

**Účinky a chyby:** Čte DB; může spustit zápisovou sondu úložiště. Zachytává dílčí chyby, běžně odpovídá HTTP 200 i při poruše.

**Návaznosti:** FastAPI GET /api/health; při chybě spuštění storage sondy čte poslední stav.


<a id="symbol-767f83a065f157c3"></a>

### `_alembic_script_heads`

Identita `SYMBOL-767f83a065f157c3`.

```python
_alembic_script_heads() -> set[str]
```

Z relativního alembic.ini načte ScriptDirectory a vrátí množinu hlav migračních skriptů.

**Účinky a chyby:** Čte konfiguraci a skripty, nepřipojuje DB. Chybějící pracovní adresář či vadná konfigurace vyvolá chybu.

**Návaznosti:** ops_status jej spouští v executor vlákně; pracovní adresář backendu je součást předpokladu.


<a id="symbol-8f7fd87bbaf9f19f"></a>

### `ops_status`

Identita `SYMBOL-8f7fd87bbaf9f19f`.

```python
ops_status(x_api_key: str | None=Header(None, alias='X-API-Key'))
```

Ověří neprázdný STATUS_API_KEY a konstantním porovnáním hlavičku; jinak 401. Vrací verze, migrace, registry úloh, disk a potvrzenku zálohy podle provozní karty.

**Účinky a chyby:** Čte DB a soubor; může zapisovat storage sondu. Zachycené dílčí chyby jsou unknown/check_failed, horní status zůstává ok. Budoucí datum potvrzenky neodmítá.

**Návaznosti:** FastAPI GET /api/health/ops; není rollback trigger ani ověření obnovy.


<a id="symbol-a3c9913ffc942ea8"></a>

### `last_meal`

**ID:** `SYMBOL-a3c9913ffc942ea8` · **Umístění:** `backend/main.py:522`

```python
last_meal(db: AsyncSession = Depends(get_db), x_api_key: str | None = Header(None, alias="X-API-Key"))
```

Vrátí servisnímu držiteli klíče poslední jídlo účtu z STATUS_USER_ID a rozliší nenastavený účet.

**Vstupy:** DB dependency a X-API-Key; uvnitř settings.status_api_key a nezávislé settings.status_user_id. HTTP požadavek zde nevybírá účet a JWT uživatele servisní klíč nenahrazuje.

**Výsledek:** Při chybějícím/obvyklé neshodě klíče 401. S klíčem a UID None vrátí 200 last_meal:null + reason:status_user_not_configured; bez nalezené události 200 last_meal:null bez tohoto reason. Jinak vrátí vybrané snapshot, porcové a časové údaje včetně poznámky.

**Postup:** Uvnitř handleru je nejprve neprázdný klíč a compare_digest. Poté vytvoří repo. Pouze při status_user_id is None vrátí konfigurační důvod před get_last_for_user; jinak vyhledá pro toto ID a složí odpověď s UTC a formátovaným časem.

**Účinky:** Konfigurovaná pracovní větev čte jídlo, nic nezapisuje. DB dependency/repo objekt mohou existovat i při časném návratu; tvrzení se omezuje na neprovedené vyhledání jídla v None větvi.

**Chyby a hranice:** Repo, formátování nebo neočekávaná chyba porovnání nejsou lokálně zachycené. Nenastavení není důkaz, že žádné jídlo neexistuje.0 není None a nepřepne se na účet 1. Endpoint vrací zdravotní obsah a není anonymní healthcheck.

**Volající a návaznosti:** GET /api/v1/status/last-meal pro servisní integraci; volba účtu je serverová konfigurace oddělená od MODEL_SHADOW_USER_ID.

**Čas a souběh:** Asynchronní čtení poslední události; settings je již vytvořený objekt. Uvnitř není automatická obnova env ani per-user token, který by sám nesl cílové ID.

**Rozsah doložení:** Aktuální kód přečten staticky. Konfigurace, SQL, model ani aplikace se při této kontrole nespouštěly; nejde o důkaz sběru, instalace nebo nasazení.

<a id="symbol-9595a30beedb6aa6"></a>

### `validation_error_handler`

Identita `SYMBOL-9595a30beedb6aa6`.

```python
validation_error_handler(request: Request, exc: RequestValidationError)
```

Převede RequestValidationError na 422: detail bez ctx, serializované input a vysvětlení field/constraint/value/limit/message.

**Účinky a chyby:** Do logu zapisuje redigovanou cestu, verzi a omezený popis. HTTP odpověď stále může obsahovat původní vstup; odstranění ctx není anonymizace celé odpovědi.

**Návaznosti:** FastAPI handler validace; používá jsonable, describe_validation_errors a redakci cesty.


<a id="symbol-89498097899a41dc"></a>

### `http_exception_handler`

Identita `SYMBOL-89498097899a41dc`.

```python
http_exception_handler(request: Request, exc: HTTPException)
```

Převádí HTTPException na JSON se status_code. Slovníkové detail s textovým error rozbalí; ostatní detail uloží do error.

**Účinky a chyby:** Vrací původní kód; nepřenáší exc.headers do JSONResponse. Nemění DB ani původní výjimku.

**Návaznosti:** Globální FastAPI handler, včetně chyb autorizace a služeb; případná vlastní hlavička výjimky zde zaniká.


<a id="symbol-aebb41740459725a"></a>

### `_RE_CONSTRAINT`

**ID:** `SYMBOL-aebb41740459725a` · **Zdroj:** `backend/main.py:650–650`.

```python
_RE_CONSTRAINT = re.compile(r'constraint "([A-Za-z0-9_]{1,63})"')
```

**Účel:** Vymezí záložní textové rozpoznání názvu databázového omezení.

**Vstupy:** Pevný vzor předaný re.compile při importu modulu.

**Výsledek:** Kompilovaný regulární výraz; zachycená skupina má 1–63 znaků ASCII písmen, číslic nebo podtržítka.

**Postup:** Hledá přesný malými písmeny zapsaný úsek constraint následovaný mezerou a názvem v dvojitých uvozovkách. Není nastaven case-insensitive režim.

**Účinky:** Inicializace v paměti; neprovádí SQL, nespravuje schéma a nic neloguje.

**Chyby a hranice:** Není sanitizátorem celé výjimky. Je použit pouze jako fallback po atributových kandidátech; na názvy přímo z constraint_name tento whitelist neplatí.

**Volající a návaznosti:** _nazev_constraintu používá search a group(1).

**Čas a souběh:** Stálý modulový vzor; limit je počtem znaků názvu, nikoli bajtů logového záznamu.

[Jak číst provozní výstupy](../../technika/diagnostika-neosetrenych-chyb.md).

<a id="symbol-ef187ca0bab3b5b7"></a>

### `_nazev_constraintu`

**ID:** `SYMBOL-ef187ca0bab3b5b7` · **Zdroj:** `backend/main.py:653–672`.

```python
_nazev_constraintu(exc: BaseException) -> str | None
```

**Účel:** Získá popisné jméno omezení pro zvláštní logovací větev SQLAlchemy IntegrityError.

**Vstupy:** Výjimka, její atribut orig a případné orig.__cause__. Nečte databázi ani schéma.

**Výsledek:** První neprázdný String constraint_name zkrácený na 63 znaků; jinak zachycený regex název nebo None.

**Postup:** Kandidáti jsou exc, exc.orig a příčina orig. V tomto pořadí zkusí constraint_name. Teprve pokud takový String nenajde, zkusí _RE_CONSTRAINT.search(str(exc)) a vrátí první skupinu. Neprochází obecně celý řetězec příčin.

**Účinky:** Přístupy k atributům a případné vytvoření textu výjimky; žádné vlastní I/O ani logování.

**Chyby a hranice:** Atributová větev názvy jen zkracuje: nekontroluje ASCII, formát, bílé znaky ani citlivost obsahu. Přístupy k orig/__cause__/constraint_name jsou mimo try a mohou propagovat. Pouze fallback str/search chrání catch Exception; BaseException není touto větví obecně potlačen.

**Volající a návaznosti:** _popis_neosetrene_chyby; v této cestě je volána jen pro isinstance SQLAlchemy IntegrityError.

**Čas a souběh:** Bez cache; atributy se čtou při každém volání. Nejde o důkaz, že nalezený název je bezpečný pro zveřejnění.

[Jak číst provozní výstupy](../../technika/diagnostika-neosetrenych-chyb.md).

<a id="symbol-eb856bf7c4416f74"></a>

### `_popis_neosetrene_chyby`

**ID:** `SYMBOL-eb856bf7c4416f74` · **Zdroj:** `backend/main.py:675–693`.

```python
_popis_neosetrene_chyby(exc: BaseException) -> dict
```

**Účel:** Sestaví pole jednoho strukturovaného logu neošetřené chyby a oddělí konkrétní SQLAlchemy integrity větev.

**Vstupy:** Předaná výjimka a její traceback; rozpoznává skutečný typ SAIntegrityError včetně podtříd, nikoli pouhou shodu názvu.

**Výsledek:** Pro SAIntegrityError dict error/error_type/constraint/exception bez vlastního exc_info. Ostatním vrací error=str(exc), error_type a exc_info=True.

**Postup:** Ve zvláštní větvi získá název omezení, formátuje traceback.format_tb a ponechá posledních 12 položek. error tvoří typ a constraint nebo unknown; exception obsahuje tyto rámce a typ s doslovným <hidden — R2-8>. Neformátuje do tohoto pole celý text výjimky ani její řetězec příčin. V obecné větvi zachová dosavadní text a plné exc_info.

**Účinky:** Vytvoří Stringy a dict, může číst zdrojové řádky při formátování rámců; sám neposílá log ani neprovádí SQL.

**Chyby a hranice:** Bez vlastního catch. Helper názvu může fallbackově volat str(exc), proto není pravda, že se str nikdy nevyvolá. Atributový název není whitelistovaný. Posledních 12 položek není 12 fyzických řádků ani textový limit; souborové cesty a zdrojové řádky mohou zůstat. Jiné výjimky a jiné logging cesty nejsou tímto zvláštním kontraktem vyčištěny.

**Volající a návaznosti:** unhandled_exception_handler rozbalí dict do logger.error. Startup jej nevolá.

**Čas a souběh:** Sestavuje se synchronně v době logování výjimky. Neprokazuje bezpečnost logu jiného serveru/frameworku ani doručení telemetrie.

[Jak číst provozní výstupy](../../technika/diagnostika-neosetrenych-chyb.md).

<a id="symbol-c9cc49a516e4c633"></a>

### `unhandled_exception_handler`

**ID:** `SYMBOL-c9cc49a516e4c633` · **Zdroj:** `backend/main.py:697–723`.

```python
unhandled_exception_handler(request: Request, exc: Exception)
```

**Účel:** Zaloguje neošetřenou aplikační chybu a vytvoří obecnou odpověď 500 bez vlastního vložení tracebacku klientovi.

**Vstupy:** Request a Exception předaná registrovanému FastAPI handleru. Metadata zahrnují request.url.path, metodu a verzi z existujícího header helperu.

**Výsledek:** Pokud příprava a logování proběhnou, JSONResponse 500 s error=AppError.INTERNAL_ERROR a message=Interní chyba serveru. Do této odpovědi neposílá popis omezení, SQL ani traceback.

**Postup:** Volá logger.error s eventem unhandled_exception, cestou přes redact_url_path, metodou, app_version, status_code 500 a poli _popis_neosetrene_chyby. Poté vytvoří obecný JSON. Rozdíl IntegrityError a ostatních typů je v samostatném helperu.

**Účinky:** Jeden vlastní strukturovaný log; společný logging processor může vložit samostatnou paměťovou telemetrii source=server_exception. Handler sám DB nezapisuje, neopravuje konflikt ani neprovádí rollback.

**Chyby a hranice:** Není tu vlastní catch okolo metadat, popisného helperu nebo loggeru. Vlastní obecná JSON odpověď proto není zárukou úspěchu po libovolné chybě v handleru. Redakce path není redakce error/exception. Telemetrická redakce nevrací upravený event zpět do původního logu a neprokazuje úplný výmaz všech citlivých textů.

**Volající a návaznosti:** Dekorátor app.exception_handler(Exception); používá dříve přijaté redact_url_path a app_version_from_request bez jejich nového celkového QA.

**Čas a souběh:** Asynchronní handler se synchronní přípravou textu. Paměťový sběr a pozdější flush mají vlastní životnost a filtry, takže log neprokazuje trvalý zápis do DB.

[Jak číst provozní výstupy](../../technika/diagnostika-neosetrenych-chyb.md).

<a id="symbol-7c5fd987fe46ff8c"></a>

### `startup`

**ID:** `SYMBOL-7c5fd987fe46ff8c` · **Zdroj:** `backend/main.py:717`.

```python
startup() -> None
```

**Účel:** Připraví databázi a plánované úlohy při startu FastAPI včetně nového darovacího monitoru.

**Vstupy:** FastAPI startup event a již sestavené singletony; žádné argumenty.

**Výsledek:** Awaitovaný None po průchodu přípravou; úlohy mohou dále běžet samostatně.

**Postup:** Původní kontroly, DB retry, migrační zámek, migrace/seed a verze souhlasů zůstaly stejné. Nyní je v těle 14 volání start_scheduler. Nová donation registrace importuje monitor/tag a spouští jej v samostatném try/except před serverovým flush logů.

**Vedlejší účinky:** Při skutečném startu přistupuje k disku a DB a vytváří úlohy; router donation je navíc připojený už na úrovni modulu s /api/v1 prefixem.

**Chyby a meze:** Nový běžný import/start failure monitoru se loguje typem výjimky a neukončí tento startup blok. Neověřuje vrácené None ze start_scheduler ani úspěch budoucího tiku; původní stopující chyby migrace/seed zůstávají.

**Návaznosti:** FastAPI a main modul; task_registry nově očekává donation_export_monitor.

**Čas a souběh:** Registrace není důkaz vykonaného monitoru nebo dostupnosti exporteru. Monitor má vlastní první dvacetiminutový spánek a jiné fáze než boot.

**Ověření:** Současný zdroj a změněné návaznosti byly staticky porovnány 25. října 2026. Původní vykonané kontroly mají vlastní otisk a rozsah; nový přírůstek nebyl spuštěn.

<a id="symbol-5a04de36c8235794"></a>

### `startup.lambda#1`

Identita `SYMBOL-5a04de36c8235794`.

```python
lambda 
```

Bez argumentů provede command.upgrade nad zachyceným alembic_cfg na head.

**Účinky a chyby:** Migrace mění DB; chyba se z executor Future přenese do startup. Konfiguraci nevytváří znovu.

**Návaznosti:** Callback startup.run_in_executor uvnitř drženého advisory zámku, jeho identita je událost migrace při startu.


<a id="symbol-cfb978a68066f520"></a>

### `shutdown`

Identita `SYMBOL-cfb978a68066f520`.

```python
shutdown() -> None
```

Požádá smyčky o zastavení, počká 2 s, odvodní krátké úlohy a schedulery, pokusí finální telemetry flush, dispose engine.

**Účinky a chyby:** Mění procesový stav, ruší úlohy a uzavírá pool. Flush chyba se polkne; timeout neprokazuje dokončení práce. Limity jednotlivých čekání jsou v technické kapitole.

**Návaznosti:** FastAPI shutdown event; nepřidává persistentní frontu pro zrušenou práci.


## Modul `backend/database.py`


<a id="symbol-a9f89997e42fcb3f"></a>

### `get_db`

Identita `SYMBOL-a9f89997e42fcb3f`.

```python
get_db() -> AsyncGenerator[AsyncSession, None]
```

Asynchronní generátor poskytne jednu AsyncSession závislému požadavku a po ukončení ji uzavře.

**Účinky a chyby:** Neprovádí automatický commit. Pool je sdílený engine, session má expire_on_commit=False a autoflush=False.

**Návaznosti:** FastAPI Depends(get_db) v routerech; transakce potvrzuje konkrétní cesta.


<a id="symbol-46eec1f9817c43e0"></a>

### `wait_for_db`

Identita `SYMBOL-46eec1f9817c43e0`.

```python
wait_for_db(max_attempts: int=10) -> None
```

Zkusí SELECT 1 max_attempts krát, default 10. Úspěch vrací None; čekání min(2**attempt,30) sekund, po poslední chybě RuntimeError s příčinou. max_attempts<=0 neprovede žádný pokus.

**Účinky a chyby:** Čte DB, čeká a loguje. Nemá vlastní limit trvání SQL ani poolu nad konfiguraci engine.

**Návaznosti:** main.startup a ruční seed.main; poslední selhání brání pokračování volajícího.


## Modul `backend/config.py`


<a id="symbol-93c0a49a38dbe8a0"></a>

### `_normalize_secret`

**ID:** `SYMBOL-93c0a49a38dbe8a0` · **Zdroj:** `backend/config.py:29` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
def _normalize_secret(value: str) -> str:
```

**Účel:** Sjednotí text pro porovnání se známými slabými tajemstvími.

**Vstupy:** value: str, původní porovnávaný text.

**Výsledek:** Nový str s ořezanými okraji, malými písmeny, bez pomlček, podtržítek a ASCII mezer.

**Postup:** V pořadí strip(), lower(), replace pomlčky, podtržítka a běžné mezery prázdným textem. Vnitřní tabulátory tím nemizí.

**Vedlejší účinky:** Bez I/O a změny vstupu; nevytváří hash, šifru ani tajemství.

**Chyby a meze:** Anotace nevynucuje runtime typ; objekt bez řetězcových metod může selhat. Není obecnou Unicode normalizací.

**Návaznosti:** _weak_secret_reason: normalizovanou hodnotu porovná se zakázanými vzory a přes [`_secret_fingerprint`](#symbol-6745c5b9ec340ba7) s množinou otisků [`_KNOWN_DEFAULT_SECRET_HASHES`](#symbol-dfaba7b668cf1ed3). Modulový seznam `_KNOWN_DEFAULT_SECRETS` v současném kódu není (F0 skupina E, 3. 11. 2026).

**Čas a souběh:** Synchronní; používá se i při inicializaci modulu.

**Ověření:** Statické čtení celého současného modulu a historie; žádná nová konstrukce Settings, import konfigurace nebo čtení skutečného .env. Původní běhové doklady zachovávají otisk a rozsah. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-95c7ea780447d77d"></a>

### `_KNOWN_DEFAULT_SECRET_SALT`

**ID:** `SYMBOL-95c7ea780447d77d` · **Zdroj:** `backend/config.py:43` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
_KNOWN_DEFAULT_SECRET_SALT = b"…"  # pevná sůl; hodnota se v dokumentaci neuvádí
```

**Účel:** Pevná sůl (bytes) pro otisky známých slabých tajemství.

**Vstupy:** Žádné; bajtový literál v kódu modulu. Hodnota se v dokumentaci záměrně neuvádí.

**Výsledek:** Modulová konstanta typu bytes, kterou _secret_fingerprint předává jako sůl do hashlib.pbkdf2_hmac.

**Postup:** Přiřazení při importu modulu. Sůl je společná pro všechny otisky, takže stejná normalizovaná hodnota dá vždy stejný otisk.

**Vedlejší účinky:** Bez I/O; nečte prostředí ani .env.

**Chyby a meze:** Sůl není tajemství ani náhodná hodnota pro každý otisk. Po její změně by žádný uložený otisk nesouhlasil a strážce by známé hodnoty přestal rozpoznávat. Konfigurací ji změnit nelze.

**Návaznosti:** _secret_fingerprint; nepřímo _weak_secret_reason a Settings._guard_weak_secrets.

**Čas a souběh:** Inicializace při importu config; dál se nemění.

**Ověření:** Statické čtení celého současného modulu `config.py` a testu F0; hodnota soli, počet iterací, otisky ani dřívější doslovné hodnoty se do dokumentace nepřepisují. Žádná konstrukce Settings, import konfigurace nebo čtení skutečného .env. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-09b4a4cf553a0b84"></a>

### `_KNOWN_DEFAULT_SECRET_ITERATIONS`

**ID:** `SYMBOL-09b4a4cf553a0b84` · **Zdroj:** `backend/config.py:44` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
_KNOWN_DEFAULT_SECRET_ITERATIONS = …  # počet iterací; hodnota se v dokumentaci neuvádí
```

**Účel:** Počet iterací PBKDF2 pro otisky známých slabých tajemství.

**Vstupy:** Žádné; celočíselný literál v kódu modulu.

**Výsledek:** int (počet iterací; hodnota se v dokumentaci neuvádí), který _secret_fingerprint předává do hashlib.pbkdf2_hmac.

**Postup:** Přiřazení při importu modulu.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Změna počtu by zneplatnila všechny uložené otisky stejně jako změna soli. Vyšší počet zpomaluje první výpočet otisku každé hodnoty; opakování zkracuje lru_cache funkce _secret_fingerprint.

**Návaznosti:** _secret_fingerprint.

**Čas a souběh:** Inicializace při importu config; dál se nemění.

**Ověření:** Statické čtení celého současného modulu `config.py` a testu F0; hodnota soli, počet iterací, otisky ani dřívější doslovné hodnoty se do dokumentace nepřepisují. Žádná konstrukce Settings, import konfigurace nebo čtení skutečného .env. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-6745c5b9ec340ba7"></a>

### `_secret_fingerprint`

**ID:** `SYMBOL-6745c5b9ec340ba7` · **Zdroj:** `backend/config.py:48–55` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
@lru_cache(maxsize=512)
def _secret_fingerprint(normalized: str) -> str:
```

**Účel:** Vypočte otisk normalizované hodnoty tajemství, aby se dala porovnat se známými slabými hodnotami bez jejich uložení v kódu.

**Vstupy:** normalized: str, výstup _normalize_secret.

**Výsledek:** str: hexadecimální zápis výsledku hashlib.pbkdf2_hmac se SHA-256 a výchozí délkou klíče, tedy 64 malých hex znaků.

**Postup:** Zakóduje normalized do UTF-8 a zavolá pbkdf2_hmac('sha256', …) se solí _KNOWN_DEFAULT_SECRET_SALT a s _KNOWN_DEFAULT_SECRET_ITERATIONS iteracemi; vrátí .hex(). Dekorátor lru_cache(maxsize=512) na ř. 47 pamatuje výsledky podle argumentu.

**Vedlejší účinky:** Bez I/O a logování; podle docstringu hodnotu nikam neloguje ani nevrací. Mezipaměť lru_cache ale drží v paměti procesu až 512 posledních normalizovaných vstupů i s jejich otisky.

**Chyby a meze:** Argument musí být hashovatelný str s metodou encode; jiný typ může selhat. Shoda rozpozná jen přesně tutéž normalizovanou hodnotu; nejde o měření entropie.

**Návaznosti:** _weak_secret_reason (ř. 77) porovná výsledek s _KNOWN_DEFAULT_SECRET_HASHES; testy F0 funkci volají přímo.

**Čas a souběh:** Synchronní; volá se při validaci Settings, typicky při startu procesu.

**Ověření:** Statické čtení celého současného modulu `config.py` a testu F0; hodnota soli, počet iterací, otisky ani dřívější doslovné hodnoty se do dokumentace nepřepisují. Žádná konstrukce Settings, import konfigurace nebo čtení skutečného .env. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-dfaba7b668cf1ed3"></a>

### `_KNOWN_DEFAULT_SECRET_HASHES`

**ID:** `SYMBOL-dfaba7b668cf1ed3` · **Zdroj:** `backend/config.py:58–66` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
_KNOWN_DEFAULT_SECRET_HASHES: frozenset[str] = frozenset({…})  # 7 otisků; hodnoty se v dokumentaci neuvádějí
```

**Účel:** Neměnná množina otisků známých slabých nebo testovacích hodnot, které zakázané vzory nezachytí.

**Vstupy:** Sedm pevných hexadecimálních řetězců v kódu; hodnoty se neuvádějí.

**Výsledek:** frozenset[str] se 7 prvky po 64 hex znacích.

**Postup:** Přiřazení při importu. Komentář v kódu (ř. 34–42) uvádí, že jde o otisky týchž hodnot, které dřív stály doslova v _KNOWN_DEFAULT_SECRETS (F0 skupina E, 3. 11. 2026). Novou slabou hodnotu podle něj přidá vývojář jako lokálně spočtený otisk, nikdy jako hodnotu.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Rozpozná jen přesnou shodu po normalizaci; jiné slabé hodnoty zachytí jen zakázané vzory a délka. Že otisky odpovídají dřívějším hodnotám, dokládá kódový komentář a projektový test, ne tento přezkum.

**Návaznosti:** _weak_secret_reason (ř. 77, test členství). Projektový test [test_f0_otisky_slabych_tajemstvi_2026_11_03.py](../testy/backend-pojistka-bezpecnostnich-funkci-otisky-tajemstvi-a-stin-modelu-a.md) porovnává množinu s očekávanými otisky a ověřuje, že atribut _KNOWN_DEFAULT_SECRETS neexistuje; zde se nespouštěl.

**Čas a souběh:** Inicializace při importu config; dál se nemění.

**Ověření:** Statické čtení celého současného modulu `config.py` a testu F0; hodnota soli, počet iterací, otisky ani dřívější doslovné hodnoty se do dokumentace nepřepisují. Žádná konstrukce Settings, import konfigurace nebo čtení skutečného .env. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-fece6132abacf517"></a>

### `_weak_secret_reason`

**ID:** `SYMBOL-fece6132abacf517` · **Zdroj:** `backend/config.py:69` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
def _weak_secret_reason(value: str, *, min_length: int | None = None) -> str | None:
```

**Účel:** Vrátí první rozpoznaný důvod slabosti tajemství bez vracení jeho hodnoty.

**Vstupy:** value: str a pouze pojmenovaný min_length: int | None, default None.

**Výsledek:** Str s prvním důvodem, nebo None, pokud žádná ze zdejších heuristik neuspěla.

**Postup:** Pořadí: prázdný/ořezaný prázdný vstup; zakázaný substring normalizované hodnoty; shoda otisku `_secret_fingerprint` normalizované hodnoty (PBKDF2-SHA256, pevná sůl a pevný počet iterací) s množinou `_KNOWN_DEFAULT_SECRET_HASHES` (F0 skupina E, 3. 11. 2026; hodnoty už v kódu nejsou, podle komentáře kódu jde o tytéž hodnoty jako dřív); len(value.strip()) < min_length.

**Vedlejší účinky:** Bez I/O, logování vstupu a změny konfigurace.

**Chyby a meze:** Délka je počet znaků původního ořezaného textu, ne bajtů. None nedokládá entropii ani platnost Fernet klíče; nesprávný typ může selhat.

**Návaznosti:** Settings._guard_weak_secrets pro vyjmenované klíče a DB heslo; používá _normalize_secret a modulové seznamy.

**Čas a souběh:** Synchronně při konstrukční validaci; první důvod ukončí další heuristiky.

**Ověření:** Statické čtení celého současného modulu a historie; žádná nová konstrukce Settings, import konfigurace nebo čtení skutečného .env. Původní běhové doklady zachovávají otisk a rozsah. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-bf3ef6d128e404a4"></a>

### `_db_password_from_url`

**ID:** `SYMBOL-bf3ef6d128e404a4` · **Zdroj:** `backend/config.py:84` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
def _db_password_from_url(database_url: str) -> str | None:
```

**Účel:** Vybere heslo ze zápisu databázové URL pro následnou heuristiku.

**Vstupy:** database_url: str; samostatnou DB_PASSWORD nečte.

**Výsledek:** urlsplit(database_url).password jako str, nebo None při absenci hesla či zachyceném ValueError.

**Postup:** Standardním urlsplit rozdělí URL a vybere password; ValueError převádí na None.

**Vedlejší účinky:** Bez databázového spojení, síťového provozu a čtení prostředí.

**Chyby a meze:** Neprovádí explicitní unquote percent-encodingu ani autentizaci. Zachytí jen ValueError. None nepotvrzuje zabezpečení DB.

**Návaznosti:** Settings._guard_weak_secrets; každý výsledek odlišný od None se dále hodnotí, včetně prázdného str.

**Čas a souběh:** Synchronní krok konstrukčního guardu.

**Ověření:** Statické čtení celého současného modulu a historie; žádná nová konstrukce Settings, import konfigurace nebo čtení skutečného .env. Původní běhové doklady zachovávají otisk a rozsah. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-5bbae51ccda0a80e"></a>

### `Settings`

**ID:** `SYMBOL-5bbae51ccda0a80e` · **Zdroj:** `backend/config.py:92` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
class Settings(BaseSettings):
```

**Účel:** Typovaná konfigurace backendového procesu s 87 nastavovacími poli, dvěma odvozenými property, dvěma konstrukčními validátory a jedním validátorem polí `status_user_id`/`model_shadow_user_id` (prázdný text = nenastaveno).

**Vstupy:** Povinné database_url a jwt_secret_key, ostatní defaulty; konstrukční argumenty, OS prostředí, případný dotenv a konfigurované soubory tajemství.

**Výsledek:** Instance Settings po typových převodech a after validacích; 15 donation polí obsahuje tři pole schránky a nově `donation_controller_name` a `donation_controller_email`.

**Postup:** Pydantic-settings 2.2.1 používá prioritu init > OS env > dotenv > soubory tajemství > defaulty. Model určuje .env/UTF8/case-insensitive/extra-ignore; pro nová donation čísla nemá vlastní ge/le.

**Vedlejší účinky:** Skutečná konstrukce může číst konfigurační zdroje a logovat; sama nesestavuje balíčky, neposílá data a neověřuje schránku síťově.

**Chyby a meze:** Chybějící povinné pole, typová chyba či modelový ValueError konstrukci zastaví. Komentář není validator; default není skutečná hodnota prostředí ani důkaz nasazení.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Oproti revizi pinu (80 polí) přibyla `db_password` a `postgres_password` (čtou se jen pro strážce slabých tajemství), `first_admin_email`, `update_check_enabled` (výchozí True) a `update_check_repo` (výchozí `glucobite/glucobite`), `model_shadow_user_id`, `donation_controller_name` a `donation_controller_email`; `entitlements_enforced` zmizelo (D11). `patient_ops_service_accounts` a `support_contact_email` mají výchozí prázdný text. `model_config` nastavuje `hide_input_in_errors=True`, takže chyba validace nevypíše načtené hodnoty.

**Návaznosti:** get_settings a modulový settings; konzumenti database/main/routery/služby/task monitory. Nová pole čtou donation.konfigurace.adresa_schranky, donation_schranka._klient a donation_schranka.odesli_balicek.

**Čas a souběh:** Hodnoty načte při konstrukci. Editace .env existující objekt neobnoví; validate_assignment není zapnuté, takže přímé pozdější změny atributů automaticky nespouštějí guardy.

**Ověření:** Statické čtení celého současného modulu a historie; žádná nová konstrukce Settings, import konfigurace nebo čtení skutečného .env. Původní běhové doklady zachovávají otisk a rozsah. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-1b0aba1f150cb9bb"></a>

### `Settings._prazdne_je_nenastaveno_vv_s3`

**ID:** `SYMBOL-1b0aba1f150cb9bb` · **Umístění:** `backend/config.py:312`

```python
_prazdne_je_nenastaveno_vv_s3(cls, v)
```

Převede prázdný text cílového účtu na explicitní nenastavení.

**Vstupy:** Původní hodnota pole status_user_id nebo model_shadow_user_id; dekorátor field_validator pracuje v mode before a metoda je classmethod.

**Výsledek:** None pro String, jehož strip je prázdný; jinak tatáž vstupní hodnota.

**Postup:** Ověří isinstance(v,str) a not v.strip(). Pouze tuto větev nahradí None, všechno ostatní vrátí následné frameworkové validaci Optional[int].

**Účinky:** Žádné SQL, lookup uživatele, log ani změna ostatních polí.

**Chyby a hranice:** Netrimuje a sám nekonvertuje neprázdný řetězec. Není kontrolou kladnosti, existence ani oprávnění; případné odmítnutí jiného typu řeší další validace konfigurace.

**Volající a návaznosti:** Pydantic při tvorbě Settings pro přesně dvě uvedená pole; jejich dvě výchozí hodnoty jsou None.

**Čas a souběh:** Běží při validaci hodnot, nikoli jako pravidelný refresh settings nebo při každém scheduler tiku.

**Rozsah doložení:** Aktuální kód přečten staticky. Konfigurace, SQL, model ani aplikace se při této kontrole nespouštěly; nejde o důkaz sběru, instalace nebo nasazení.



<a id="symbol-d981004042bdd5ad"></a>

### `Settings.cred_encryption_key`

**ID:** `SYMBOL-d981004042bdd5ad` · **Zdroj:** `backend/config.py:559` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
def cred_encryption_key(self) -> str:
```

**Účel:** Vybere společný šifrovací klíč připojení s historickým fallbackem.

**Vstupy:** self.credentials_encryption_key a self.garmin_encryption_key, deklarované str.

**Výsledek:** První truthy hodnota credentials_encryption_key or garmin_encryption_key; oba prázdné mohou dát prázdný str.

**Postup:** Python or upřednostní generický klíč; žádný strip ani ověřování Fernet. Whitespace je truthy a může zastínit fallback.

**Vedlejší účinky:** Pouze čtení, žádné přešifrování DB a rotace klíčů.

**Chyby a meze:** Výběr nedokládá použitelnost klíče. Změna může znepřístupnit stará šifrovaná data, pokud původní klíč chybí.

**Návaznosti:** Garmin/Dexcom/Libre/Oura routery, jejich služby a pollery; fallback Settings.data_encryption_key.

**Čas a souběh:** Property se vyhodnocuje při každém přístupu; nejde o nové načtení prostředí.

**Ověření:** Statické čtení celého současného modulu a historie; žádná nová konstrukce Settings, import konfigurace nebo čtení skutečného .env. Původní běhové doklady zachovávají otisk a rozsah. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-9aa500b6a824e70c"></a>

### `Settings.data_encryption_key`

**ID:** `SYMBOL-9aa500b6a824e70c` · **Zdroj:** `backend/config.py:566` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
def data_encryption_key(self) -> str:
```

**Účel:** Vybere explicitní datový klíč nebo kompatibilní klíč připojení.

**Vstupy:** self.data_encryption_key_setting přes alias DATA_ENCRYPTION_KEY a fallback self.cred_encryption_key.

**Výsledek:** data_encryption_key_setting or cred_encryption_key jako str.

**Postup:** Truthiness bez strip; fallback pokračuje na generický a starší Garmin klíč. Getter není druhé nastavitelné ENV pole.

**Vedlejší účinky:** Pouze čtení; žádná migrace, přešifrování či zápis konfigurace.

**Chyby a meze:** Nekontroluje formát. Fallback může sdílet klíč různých účelů; nová hodnota sama neobnoví staré ciphertexty.

**Návaznosti:** utils.field_crypto a utils.pseudonym; explicitní raw setting kontroluje také weak guard.

**Čas a souběh:** Při každém přístupu nad již vytvořeným Settings.

**Ověření:** Statické čtení celého současného modulu a historie; žádná nová konstrukce Settings, import konfigurace nebo čtení skutečného .env. Původní běhové doklady zachovávají otisk a rozsah. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-4d752772612b9a59"></a>

### `Settings._guard_weak_secrets`

**ID:** `SYMBOL-4d752772612b9a59` · **Zdroj:** `backend/config.py:584` · SHA-256 `5f5a783b166ae1d98db4e692aba42eb72c070b488038a767cd50f816b5c3b6fd`.

```python
def _guard_weak_secrets(self) -> "Settings":
```

**Účel:** Při konstrukci odmítne vybraná slabá tajemství v produkci, mimo produkci na ně upozorní.

**Vstupy:** self po typové validaci; JWT, admin heslo, vyjmenované optional klíče a heslo parsované z DATABASE_URL.

**Výsledek:** self, pokud nejsou problémy či jde o neprodukční varování; při problému v normalizovaném production/prod ValueError.

**Postup:** JWT min_length 32 se kontroluje vždy. ADMIN_PASSWORD bez vlastního minima je společně se STATUS/GARMIN/CREDENTIALS/DATA a nově DB_PASSWORD, POSTGRES_PASSWORD a ADMIN_DASHBOARD_SERVICE_KEY (RUN7-ROT, RUN8 A15) volitelný: kontroluje se jen při value and value.strip(). Shromáždí důvody a samostatně posoudí DB password, není-li None.

**Vedlejší účinky:** Neprodukční logger.warning obsahuje prostředí, názvy a důvody, nikoli samotné kontrolované hodnoty.

**Chyby a meze:** Oura client secret zde není. Optional whitespace se přeskočí; formát Fernet, URL ani entropie se neověřují. Typová chyba může selhat už před guardem.

**Současný kód** (HEAD `828e9871a`): Hláška `ValueError` při odmítnutém startu v production je obecná pro každou instalaci. Vyzve k výměně slabých sekretů v `.env`, který backend čte (novou hodnotu vyrobí `openssl rand -hex 32`), a k novému spuštění backendu. Od commitu `7b0b6e029` (17. 11. 2026) odkazuje na veřejný návod správce `docs/self-host/NAVOD-SPRAVCE-NASTAVENI-SERVERU.md`, část 4, a jmenovitě uvede, že šifrovací klíče `CREDENTIALS_ENCRYPTION_KEY`, `GARMIN_ENCRYPTION_KEY` a `DATA_ENCRYPTION_KEY` se nikdy nemění, protože data by pak nešla přečíst. Na stejný návod (část 4) odkazuje i neprodukční varování. Pokyn „ve složce docker“ s příkazem `docker compose` a odkaz na soukromý postup výměny přístupových klíčů v hlášce nejsou od commitu `b1fae5e01` (13. 11. 2026, RUN10 B / VR-7). Seznam kontrolovaných klíčů a větvení production/varování se nemění. Nasazený backend 1.56.0 (revize `1dae80729`, 18. 11. 2026) obsahuje obě změny, `b1fae5e01` i `7b0b6e029`. Dřívější backend 1.55.3 (revize `035b7b1a9`, 17. 11. 2026) měl jen `b1fae5e01`: jeho hláška i varování odkazovaly na `docs/SECURITY-ROTATE-SECRETS.md`.

**Návaznosti:** Pydantic model_validator(mode="after"); volá _weak_secret_reason a _db_password_from_url.

**Čas a souběh:** Konstrukční kontrola; běžné pozdější přímé přiřazení ji automaticky nespouští.

**Ověření:** Statické čtení celého současného modulu a historie; žádná nová konstrukce Settings, import konfigurace nebo čtení skutečného .env. Původní běhové doklady zachovávají otisk a rozsah. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-6a8df9256ad52aab"></a>

### `Settings._guard_registration_requires_consent`

**ID:** `SYMBOL-6a8df9256ad52aab` · **Zdroj:** `backend/config.py:651` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
def _guard_registration_requires_consent(self) -> "Settings":
```

**Účel:** Odmítne rozpornou konfiguraci veřejné registrace.

**Vstupy:** enable_registration, consent_enforced, study_mode a email_verification_enabled na self.

**Výsledek:** self, nebo ValueError první nevyhovující podmínky.

**Postup:** Postupně registration bez consent_enforced; study_mode spolu s registration; registration bez email_verification_enabled.

**Vedlejší účinky:** Bez I/O, neuděluje souhlas ani neodesílá ověřovací e-mail.

**Chyby a meze:** ValueError platí ve všech prostředích. Neověřuje SMTP, doručitelnost, text souhlasu a právní či klinickou vhodnost provozu.

**Návaznosti:** Druhý Pydantic model_validator(mode="after") při vytváření Settings.

**Čas a souběh:** Synchronní konstrukční kontrola, nikoli průběžné sledování měněných atributů.

**Ověření:** Statické čtení celého současného modulu a historie; žádná nová konstrukce Settings, import konfigurace nebo čtení skutečného .env. Původní běhové doklady zachovávají otisk a rozsah. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


<a id="symbol-e963abaa6b6fd87c"></a>

### `get_settings`

**ID:** `SYMBOL-e963abaa6b6fd87c` · **Zdroj:** `backend/config.py:688` · SHA-256 `d7fa79250dcf59c352474faec601d512a8e441f8d499b92bacf52e2c48ef7fb8`.

```python
def get_settings() -> Settings:
```

**Účel:** Zpřístupní konfiguraci přes procesovou cache.

**Vstupy:** Bez argumentů; skutečné vstupy načte konstruktor Settings.

**Výsledek:** Vytvořený Settings; při dalších běžných voláních stejný cached objekt.

**Postup:** Dekorátor lru_cache obaluje return Settings(). Modul níže okamžitě volá settings=get_settings().

**Vedlejší účinky:** První konstrukce může číst konfigurační zdroje a spustit validace/logování; tato dokumentace ji nespustila.

**Chyby a meze:** Konfigurační chyby propagují. Editace .env ani cache_clear samy nepřepíší již držený modulový settings a jiné reference.

**Návaznosti:** Přímo modulová inicializace; ostatní aplikační moduly obvykle importují hotový settings.

**Čas a souběh:** Cache v paměti jednoho procesu; nesdílí se mezi procesy. Nové načtení vyžaduje odpovídající vytvoření nové instance/procesu.

**Ověření:** Statické čtení celého současného modulu a historie; žádná nová konstrukce Settings, import konfigurace nebo čtení skutečného .env. Původní běhové doklady zachovávají otisk a rozsah. [Pole nastavení](../../instalace/konfigurace-backendu.md) · [Priorita a provozní postup](../../technika/konfigurace-backendu-priorita.md).


## Doplněk: správce darovaných dat z konfigurace (`backend/services/donation/dokumenty.py`)


<a id="symbol-4411d2d601614b40"></a>

### `spravce_z_konfigurace`

**ID:** `SYMBOL-4411d2d601614b40` · **Zdroj:** `backend/services/donation/dokumenty.py:71–78` · SHA-256 `3fa0666c15cae37185de94ec08e25bc2bf385648ba892ee2a19b95b9bc4c62c6`.

```python
def spravce_z_konfigurace(jazyk: str) -> tuple[str, str]:
```

**Účel:** Vrátí jméno a kontakt správce darovaných dat z konfigurace serveru pro dosazení do dokumentů darování.

**Vstupy:** jazyk: str, kód jazyka dokumentu (cs, en, sk); globální settings.donation_controller_name a settings.donation_controller_email (pole Settings, výchozí prázdný řetězec, proměnné DONATION_CONTROLLER_NAME a DONATION_CONTROLLER_EMAIL).

**Výsledek:** `tuple[str, str]` (jméno, e-mail): oříznuté nastavené hodnoty, jinak náhradní věty z NENASTAVENO pro daný jazyk.

**Postup:** Až při volání importuje settings z config a obě pole ořízne (None nahradí prázdným textem). Náhradní dvojici vybere NENASTAVENO.get(jazyk) s fallbackem na češtinu. Každou složku nahrazuje zvlášť, takže může vrátit nastavené jméno a větu o nenastaveném kontaktu.

**Vedlejší účinky:** Jen čtení již vytvořené instance Settings; bez souboru, DB, sítě a logování. Skutečné hodnoty správce se v dokumentaci neuvádějí.

**Chyby a meze:** Jazyk sama nenormalizuje; neznámý kód dostane české náhradní věty. Neověřuje tvar e-mailu ani to, že jde o skutečného správce. Změna proměnných se projeví až v nové instanci Settings.

**Návaznosti:** _dosad (dokumenty.py:82) pro každý načtený jazykový soubor dokumentů.

**Čas a souběh:** Synchronní, při každém volání dokumenty.

**Ověření:** Statické čtení celého současného `dokumenty.py` po RUN10 (`f3c66a4dc`) a pole `Settings`; skutečné hodnoty správce ani .env se nečetly. Ostatní jednotky modulu popisuje [Odeslání do schránky a dokumentové podklady](darovani-schranka-a-dokumenty.md#symbol-c870f8a4e701e1e7).


## Modul `backend/seed.py`


<a id="symbol-899c6b7a4d8653d3"></a>

### `validate_seed_data`

Identita `SYMBOL-899c6b7a4d8653d3`.

```python
validate_seed_data(data: dict) -> None
```

Vyžaduje klíče categories/meals a povinné klíče každé kategorie/jídla. Bez návratové hodnoty.

**Účinky a chyby:** ValueError při chybě klíče; není úplná typová ani referenční kontrola. Neošetřený nesprávný typ může selhat jinou výjimkou.

**Návaznosti:** _seed před první mutací databáze.


<a id="symbol-f28ce95d8011f7c4"></a>

### `run_seed_if_empty`

Identita `SYMBOL-f28ce95d8011f7c4`.

```python
run_seed_if_empty() -> None
```

Otevře relaci a ověří existenci libovolného User. Při existenci zaloguje `seed.skipped` a vrátí se; instalační kód tehdy nevzniká. Jinak deleguje _seed a po uzavření relace, je-li `admin_seed_vypnut()` pravdivé, zavolá [`vypis_instalacni_kod`](instalacni-kod.md#symbol-f98217f6154b0886). Ten vytvoří nový jednorázový instalační kód prvního správce a jednou ho zapíše do logu. Výpis kódu je současný kód v repozitáři (R3-8), nikoli doložené nasazení 1.52.0.

**Účinky a chyby:** SELECT a případné vložení seed dat; při prázdném ADMIN_PASSWORD navíc nový otisk kódu v paměti procesu a jeden řádek logu `seed.first_admin_setup_token`. Nemá vlastní zámek; ten přidává startup volající. Každý start na stále prázdném serveru vytvoří nový kód a starý zneplatní.

**Návaznosti:** main.startup po migraci pod společným zámkem.


<a id="symbol-169448cad43cff63"></a>

### `_seed`

Identita `SYMBOL-169448cad43cff63`.

```python
_seed(db) -> None
```

Při neprázdném ADMIN_PASSWORD ze seed_data.json vytvoří administrátora s hashovaným heslem, kategorie, jídla a normalizované aliasy. Mapuje kategorii názvem, neznámá vazba může být None. Při prázdné/whitespace hodnotě se naopak vrátí před čtením seed_data, add a commitem po logu seed.admin_skipped; jeho vysvětlení od R3-8 uvádí, že první účet vznikne jen s jednorázovým instalačním kódem z logu. Při prázdném FIRST_ADMIN_EMAIL přidá warning seed.first_admin_unprotected: e-mail prvního správce není omezený, kód se ale stále vyžaduje. Samotný kód nevytváří; to dělá až run_seed_if_empty. [První správce a rezervace adresy](../../provoz/prvni-spravce-a-pozvanky.md#vyhrazeny-prvni-spravce).

**Účinky a chyby:** Ve větvi s neprázdným ADMIN_PASSWORD čte soubor, flushuje ID a na konci commituje; duplicitní spuštění může narazit na omezení. Neprovádí upsert ani obnovu částečně naplněné databáze.

**Návaznosti:** run_seed_if_empty a ruční main. Správní e-mail je zapsán do logu, souborový obsah není veřejný pacientský export.


<a id="symbol-b9874f4af3a20db5"></a>

### `main`

Identita `SYMBOL-b9874f4af3a20db5`.

```python
main() -> None
```

Nastaví debug logování, počká na DB a přímo spustí _seed v nové relaci.

**Účinky a chyby:** Mutující ruční cesta bez kontroly prázdnosti a startup zámku; chyby se propouštějí.

**Návaznosti:** Pouze __main__ přes asyncio.run, není postup pro rutinní restart.


## Modul `backend/migrations/env.py`


<a id="symbol-c078e04462615a44"></a>

### `get_url`

Identita `SYMBOL-c078e04462615a44`.

```python
get_url() -> str
```

Vrátí settings.database_url jako spojovací adresu Alembicu.

**Účinky a chyby:** Import konfigurace může načíst .env a vyvolat validaci; samotná funkce se nepřipojuje.

**Návaznosti:** Offline i online migrace.


<a id="symbol-f6e14935d146009e"></a>

### `run_migrations_offline`

Identita `SYMBOL-f6e14935d146009e`.

```python
run_migrations_offline() -> None
```

Nastaví migrační kontext s URL, metadata, literal_binds a compare_type, potom spustí migrace v transakčním kontextu.

**Účinky a chyby:** Vytváří SQL výstup bez DB připojení tohoto env. Jednotlivý vlastní migrační skript může mít další požadavky; nejde o obecný sandbox.

**Návaznosti:** Větev context.is_offline_mode při importu Alembic env.


<a id="symbol-b2566cadfb3936ad"></a>

### `do_run_migrations`

Identita `SYMBOL-b2566cadfb3936ad`.

```python
do_run_migrations(connection)
```

Připojí dodané synchronní spojení a modelová metadata ke kontextu s compare_type a provede migrace.

**Účinky a chyby:** Mění schéma/data podle migrací uvnitř context.begin_transaction; chyby nepohlcuje.

**Návaznosti:** run_migrations_online přes AsyncConnection.run_sync.


<a id="symbol-2f4109b69143f413"></a>

### `run_migrations_online`

Identita `SYMBOL-2f4109b69143f413`.

```python
run_migrations_online() -> None
```

Převezme Alembic sekci, přepíše sqlalchemy.url skutečným nastavením, vytvoří async engine s NullPool, provede synchronní callback a dispose.

**Účinky a chyby:** Připojení a DB mutace; výjimka se propouští. dispose je až za úspěšným blokem, ne v explicitním finally.

**Návaznosti:** Online větev asyncio.run při běhu Alembicu; startup ji pouští mimo vlastní event loop.


## Modul `backend/utils/db_locks.py`


<a id="symbol-b3848fb7d6d49eb6"></a>

### `user_recalc_lock`

Identita `SYMBOL-b3848fb7d6d49eb6`.

```python
user_recalc_lock(user_id: int, lock_class: int) -> AsyncIterator[bool]
```

Async context manager pro dvojici lock_class/user_id. Nečekajícím pokusem vrátí bool získání session advisory zámku.

**Účinky a chyby:** Vyhradí vlastní spojení; commituje příkazy zámku, nikoli transakci výpočtu. Při získání uvolní v finally; SQL chyba se propouští.

**Návaznosti:** Statistiky, recalc_monitor a recalc_invalidation pro oddělení přepočtu jídla/ISF.


<a id="symbol-0bab48e4eeec85c4"></a>

### `try_dose_meal_link_lock`

Identita `SYMBOL-0bab48e4eeec85c4`.

```python
try_dose_meal_link_lock(db: AsyncSession, meal_event_id: int) -> bool
```

Z dodané relace a meal_event_id se pokusí získat transakční zámek třídy vazby dávka–jídlo. Vrací bool.

**Účinky a chyby:** Nečeká; uvolnění až transakcí volajícího, bez vlastního commit. PostgreSQL chyby se propouštějí.

**Návaznosti:** dose_enrichment při výběru a spojení kandidátního jídla.


<a id="symbol-18bc9e8f26131bff"></a>

### `try_dose_suggestion_link_lock`

Identita `SYMBOL-18bc9e8f26131bff`.

```python
try_dose_suggestion_link_lock(db: AsyncSession, suggestion_id: int) -> bool
```

Pro suggestion_id a relaci získává nečekající transakční zámek vazby dávky na návrh; vrátí bool.

**Účinky a chyby:** Bez vlastního commit či čekání na obsazení, životnost transakce. Selhání SQL není False, ale výjimka.

**Návaznosti:** dose_enrichment při připojení skutečně pozorované dávky k návrhu.


<a id="symbol-f25d1a2276286cbc"></a>

### `meal_protocol_build_lock`

Identita `SYMBOL-f25d1a2276286cbc`.

```python
meal_protocol_build_lock(db: AsyncSession, meal_event_id: int) -> None
```

Pro meal_event_id v dodané relaci získá blokující transakční advisory zámek a vrátí None.

**Účinky a chyby:** Čeká na uvolnění; bez vlastního časového limitu, commit/rollback provádí volající.

**Návaznosti:** meal_protocol_service a meal_protocol_rebuild před sestavením stejného protokolu.


<a id="symbol-d16691681ab28078"></a>

### `scheduler_lock`

Identita `SYMBOL-d16691681ab28078`.

```python
scheduler_lock(name: str) -> AsyncIterator[bool]
```

Jméno převede podle pevné mapy na ID a získá nečekající session zámek; async with dostane bool.

**Účinky a chyby:** Neznámé jméno ValueError před připojením. Vlastní spojení a uvolnění v finally, SQL chyby propouští.

**Návaznosti:** Třináct registrovaných pracovních schedulerů včetně donation_export_monitor; telemetrický flush tento zámek v mapě nemá.


<a id="symbol-04f1c4f99d95abf5"></a>

### `startup_migration_lock`

Identita `SYMBOL-04f1c4f99d95abf5`.

```python
startup_migration_lock() -> AsyncIterator[None]
```

Získá blokující session zámek pro jednu migraci+seed napříč instancemi; yield None.

**Účinky a chyby:** Vlastní spojení drží zámek přes migraci provedenou jiným spojením. finally odemkne, i při chybě těla; bez aplikačního timeoutu.

**Návaznosti:** main.startup po wait_for_db.


## Modul `backend/utils/tasks.py`


<a id="symbol-2227847c33a3fd93"></a>

### `fire_and_forget`

Identita `SYMBOL-2227847c33a3fd93`.

```python
fire_and_forget(coro: Coroutine[Any, Any, Any], name: str='task') -> None
```

Obalí dodanou coroutine a eviduje aktuální Task do jejího dokončení. name slouží pro log; vrací None.

**Účinky a chyby:** Sama nezakládá nový Task. Běžnou Exception zaloguje a potlačí; cancellation propouští, finally odstraní evidenci.

**Návaznosti:** Volající create_task pro kratší asynchronní práce; shutdown_background_tasks čte tuto množinu.


<a id="symbol-ea7edcab5350a61f"></a>

### `shutdown_background_tasks`

Identita `SYMBOL-ea7edcab5350a61f`.

```python
shutdown_background_tasks(timeout: float=5.0, cancel_timeout: float=5.0) -> int
```

Vybere nedokončené úlohy aktuálního event loopu, čeká timeout, zbylé zruší a čeká cancel_timeout. Vrací počet původně zbývajících, ne počet skutečně dokončených.

**Účinky a chyby:** Ruší úlohy; čekání je omezené. Nově přidané úlohy po výběru tento snímek nezahrnuje.

**Návaznosti:** main.shutdown s 5 s a výchozími dalšími 5 s.


<a id="symbol-5760f4ce03b4968b"></a>

### `scheduler_stopping`

Identita `SYMBOL-5760f4ce03b4968b`.

```python
scheduler_stopping() -> bool
```

Vrátí globální bool požadavku na zastavení.

**Účinky a chyby:** Bez I/O; neměří, zda už všechny úlohy skončily.

**Návaznosti:** Podmínky while jednotlivých schedulerů a jejich přerušitelné čekání.


<a id="symbol-da2a8e5b41c410bf"></a>

### `_stop_event`

Identita `SYMBOL-da2a8e5b41c410bf`.

```python
_stop_event() -> asyncio.Event
```

Pro aktuální event loop vrátí nebo vytvoří asyncio.Event; při globálním stop jej hned nastaví.

**Účinky a chyby:** Mutuje WeakKeyDictionary; potřebuje běžící loop. Oddělení událostí brání vazbě Event na jinou smyčku.

**Návaznosti:** scheduler_sleep; reset odstraní evidované události.


<a id="symbol-144624b9140bbb5c"></a>

### `scheduler_sleep`

Identita `SYMBOL-144624b9140bbb5c`.

```python
scheduler_sleep(seconds: float) -> None
```

Čeká nejvýše seconds na stop event, při již požadovaném stop vrací okamžitě.

**Účinky a chyby:** TimeoutError běžného vypršení potlačí, cancellation ne. Jednotka sekundy.

**Návaznosti:** Plánované smyčky místo nepřerušitelného sleep mezi cykly.


<a id="symbol-43085a5d04821a0b"></a>

### `request_scheduler_stop`

Identita `SYMBOL-43085a5d04821a0b`.

```python
request_scheduler_stop() -> None
```

Nastaví globální stop a všechny existující Event objekty.

**Účinky a chyby:** Mutuje paměť, při chybě jednoho set loguje a pokračuje. Neruší přímo běžící těla.

**Návaznosti:** main.shutdown a shutdown_scheduler_tasks.


<a id="symbol-f88a904e1544cf64"></a>

### `reset_scheduler_stop`

Identita `SYMBOL-f88a904e1544cf64`.

```python
reset_scheduler_stop() -> None
```

Vynuluje příznak a vymaže mapu eventů.

**Účinky a chyby:** Pouze paměť; neukončuje běžící Task a jejich staré eventy. Je určen pro testový životní cyklus.

**Návaznosti:** Testy opakovaného startu, ne běžná provozní oprava.


<a id="symbol-ba7c93d817a65538"></a>

### `_on_scheduler_done`

Identita `SYMBOL-ba7c93d817a65538`.

```python
_on_scheduler_done(task: 'asyncio.Task') -> None
```

Odstraní dokončený Task z evidence. Zrušení loguje jako info, výjimku jako crash, normální konec bez stop jako unexpected exit.

**Účinky a chyby:** Čte task.exception až po kontrole cancelled; žádný automatický restart.

**Návaznosti:** Done callback připojený start_scheduler.


<a id="symbol-a6cf7e31268d9524"></a>

### `start_scheduler`

Identita `SYMBOL-a6cf7e31268d9524`.

```python
start_scheduler(coro: Coroutine[Any, Any, Any], name: str)
```

Z coroutine a jména vytvoří asyncio Task, eviduje jej a připojí callback. Vrátí Task, při chybě create_task None.

**Účinky a chyby:** Při chybě loguje a zavře coroutine. Nehlídá duplicitu jména, nevolá record_tick registru.

**Návaznosti:** main.startup pro všechny smyčky; registr běhu doplňují až samotné schedulery.


<a id="symbol-8ac41519329e6440"></a>

### `shutdown_scheduler_tasks`

Identita `SYMBOL-8ac41519329e6440`.

```python
shutdown_scheduler_tasks(grace: float=1.0, cancel_timeout: float=1.0) -> int
```

Požádá stop, vezme nedokončené evidované schedulery, čeká grace a poté cancel_timeout po zrušení. Vrací počet zrušených pokusů.

**Účinky a chyby:** Na rozdíl od krátkých úloh zde nefiltruje aktuální event loop. Po druhém čekání nemusí být všechny Task dokončené.

**Návaznosti:** main.shutdown, standardně 1+1 s; nové úlohy mimo vybraný snímek nezahrnuje.


## Modul `backend/utils/storage_health.py`


<a id="symbol-2f8ac991f856de14"></a>

### `_snapshot`

Identita `SYMBOL-2f8ac991f856de14`.

```python
_snapshot() -> dict[str, Any]
```

Vrátí mělkou kopii interního slovníku posledního výsledku.

**Účinky a chyby:** Bez I/O; neprovádí novou kontrolu disku.

**Návaznosti:** last_result, _store a cache/fallback check_upload_dir.


<a id="symbol-ec40f29c350a6d90"></a>

### `last_result`

Identita `SYMBOL-ec40f29c350a6d90`.

```python
last_result() -> dict[str, Any]
```

Vrátí snapshot paměťového stavu sondy bez jejího spuštění.

**Účinky a chyby:** Bez zápisu nebo kontroly stáří; počáteční unknown s writable=None.

**Návaznosti:** Další provozní konzumenti, kteří potřebují pouze existující výsledek.


<a id="symbol-1248fbb08be4db1e"></a>

### `probe_upload_dir_sync`

Identita `SYMBOL-1248fbb08be4db1e`.

```python
probe_upload_dir_sync() -> dict[str, Any]
```

V upload_dir vytvoří adresář a dočasný soubor, zapíše pevný payload, flush+fsync, přečte přesné bajty a smaže. Vrátí stav a checked_at.

**Účinky a chyby:** Skutečné souborové zápisy! Zachytí chybu a nejlepší pokus úklidu, vrátí fázi mkdir/write/read/verify/delete, třídu a privátní cestu/text chyby. Nemění přímo globální cache.

**Návaznosti:** check_upload_dir přes pracovní vlákno; při dokumentování se nesmí volat nad skutečným upload adresářem.


<a id="symbol-d89e6ee118ff2e59"></a>

### `_store`

Identita `SYMBOL-d89e6ee118ff2e59`.

```python
_store(result: dict[str, Any]) -> dict[str, Any]
```

Převezme veřejná pole výsledku sondy do _STATE a nastaví monotónní čas kontroly; vrátí snapshot.

**Účinky a chyby:** Mutuje paměť. Privátní _path/_error neukládá do odpovědi; chybějící povinný klíč výsledku vyvolá KeyError.

**Návaznosti:** check_upload_dir po úspěšném návratu sondy, i když výsledek říká error.


<a id="symbol-dd6028a84eebda52"></a>

### `_log`

Identita `SYMBOL-dd6028a84eebda52`.

```python
_log(result: dict[str, Any], *, at_startup: bool) -> None
```

Podle state zaznamená úspěch nebo podrobnost poruchy, fázi a dopad; at_startup odlišuje místo kontroly.

**Účinky a chyby:** Loguje skutečnou cestu a text chyby. Vložená doporučená číselná oprávnění nejsou měřením UID/GID aktuální sestavy.

**Návaznosti:** check_upload_dir po _store; neřeší práva ani nezachraňuje soubory.


<a id="symbol-06efc324717e9695"></a>

### `check_upload_dir`

Identita `SYMBOL-06efc324717e9695`.

```python
check_upload_dir(*, force: bool=False, max_age_seconds: int=_DEFAULT_MAX_AGE_SECONDS, at_startup: bool=False) -> dict[str, Any]
```

Pokud není force a stáří cache je menší než max_age_seconds, vrátí snapshot. Jinak spustí sondu vláknem, uloží a loguje výsledek.

**Účinky a chyby:** Výchozí cache 300 s; hranice rovnosti spouští nový pokus. Chyba spuštění sondy vrátí starý snapshot bez změny času, souběžné volání nemá mutex.

**Návaznosti:** startup(force), readiness, ops a služba dohledu. at_startup ovlivní log, nikoli přísnost výsledku.


<a id="symbol-15e62a8dc0cf4956"></a>

### `public_status`

Identita `SYMBOL-15e62a8dc0cf4956`.

```python
public_status() -> dict[str, Any]
```

Vrátí pouze status podle _STATE.state.

**Účinky a chyby:** Bez I/O, bez cesty a chybového textu, bez nového hodnocení stáří.

**Návaznosti:** Veřejný GET /api/health po check_upload_dir.


<a id="symbol-5315494bf993e78d"></a>

### `ops_status`

Identita `SYMBOL-5315494bf993e78d`.

```python
ops_status() -> dict[str, Any]
```

Vrátí state/writable/checked_at/stage/error_type z paměti.

**Účinky a chyby:** Bez nového testu a bez privátní cesty/textu; None není kladné ověření.

**Návaznosti:** Chráněný GET /api/health/ops a provozní pohled.


<a id="symbol-d7ff8eeaf104a8d0"></a>

### `reset_for_tests`

Identita `SYMBOL-d7ff8eeaf104a8d0`.

```python
reset_for_tests() -> None
```

Nastaví počáteční unknown, prázdné časy a chyby, monotónní čas None.

**Účinky a chyby:** Pouze procesová paměť; neuklízí uploady ani nemění oprávnění.

**Návaznosti:** Izolované testy sondy.


## Modul `backend/tasks/task_registry.py`


<a id="symbol-a9b7d35770d310e9"></a>

### `_outcomes_enabled`

Identita `SYMBOL-a9b7d35770d310e9`.

```python
_outcomes_enabled() -> bool
```

Přečte příznak task_outcome_recording_enabled přes import settings; při jakékoli běžné chybě False.

**Účinky a chyby:** Bez zápisu, selhání konfigurace nepropouští.

**Návaznosti:** record_outcome před čítači; brána instrumentace, ne rozhodnutí o alarmu.


<a id="symbol-02c80e106544e95c"></a>

### `_now`

Identita `SYMBOL-02c80e106544e95c`.

```python
_now() -> datetime
```

Vrátí aktuální datetime v UTC s pásmem.

**Účinky a chyby:** Čte hodiny procesu, bez zaokrouhlení.

**Návaznosti:** Časy všech záznamů a snapshot; v syntetických kontrolách lze nahradit pevným časem.


<a id="symbol-43df312751830023"></a>

### `_sanitize_error`

Identita `SYMBOL-43df312751830023`.

```python
_sanitize_error(err: object) -> str
```

Z objektu chyby vrátí název jeho typu, při nečekaném selhání UnknownError.

**Účinky a chyby:** Nezahrnuje zprávu, cestu nebo traceback.

**Návaznosti:** record_error; textový argument bude typ str, nikoli obsah řetězce.


<a id="symbol-3bb59b88767d11b0"></a>

### `_get_or_create`

Identita `SYMBOL-3bb59b88767d11b0`.

```python
_get_or_create(name: str) -> dict
```

Pro jméno vrátí existující záznam nebo vytvoří výchozí čítače, started_at a prázdné výsledkové časy.

**Účinky a chyby:** Mění globální _tasks; vlastní lock nemá a spoléhá na uzamčení volajících.

**Návaznosti:** record_tick/success/error/outcome uvnitř threading.Lock.


<a id="symbol-ff94c2145c52d34d"></a>

### `record_tick`

Identita `SYMBOL-ff94c2145c52d34d`.

```python
record_tick(name: str, interval_sec: Optional[float]=None) -> None
```

Založí záznam, nastaví last_tick_at a zvýší tick_count. Volitelný interval převede float; chybný převod ponechá předchozí.

**Účinky a chyby:** Mutuje pod lockem, všechny běžné chyby potlačí. Neoznačuje úspěch ani nezmenšuje consecutive_failures.

**Návaznosti:** Scheduler při průchodu smyčkou.


<a id="symbol-8da23aa701358d95"></a>

### `record_success`

Identita `SYMBOL-8da23aa701358d95`.

```python
record_success(name: str, processed: int=0) -> None
```

Nastaví čas úspěchu, zvýší success_count, vynuluje consecutive_failures a přičte int(processed or 0).

**Účinky a chyby:** Pod lockem; vadný processed ignoruje. Dřívější last_error zůstane. Nevaliduje nezápornost počtu.

**Návaznosti:** Jednotlivé schedulery po úspěšném cyklu; jednotka processed je specifická pro volajícího.


<a id="symbol-18c122fb0a379b91"></a>

### `record_error`

Identita `SYMBOL-18c122fb0a379b91`.

```python
record_error(name: str, err: object) -> None
```

Nastaví čas a třídu chyby, zvýší error_count a consecutive_failures.

**Účinky a chyby:** Pod lockem, obecné chyby evidence potlačí. Neresetuje čas předchozího úspěchu.

**Návaznosti:** Scheduler catch blok; není centrální řešení chyby služby.


<a id="symbol-82cccaf6b1bb2ea4"></a>

### `record_outcome`

Identita `SYMBOL-82cccaf6b1bb2ea4`.

```python
record_outcome(name: str, outcome: str, key: Optional[str]=None) -> None
```

Při zapnuté evidenci zvýší hit/miss/unknown; neznámý text mapuje na unknown. Volitelný key se deduplikuje v FIFO nejvýše 20000 klíčů.

**Účinky a chyby:** Klíče jsou společné pro všechna jména, ne dvojice name/key. Restart deduplikaci ztratí; po vyřazení starý klíč může projít. Chyby evidence polyká.

**Návaznosti:** notification_outcome_monitor po vyhodnocení; libovolný caller technicky může zapsat jiné jméno.


<a id="symbol-9e0806391be36365"></a>

### `_outcome_view`

Identita `SYMBOL-9e0806391be36365`.

```python
_outcome_view(rec: dict, name: Optional[str]=None) -> dict
```

Z rec vypočte total a hit_rate_pct=100*hit/(hit+miss), zaokrouhleno na 1 desetinné místo; bez rozhodnutých None. outcome_measured dle členství name v OUTCOME_TASKS.

**Účinky a chyby:** Čistý výpočet nad slovníkem; unknown patří do total, nikoli jmenovatele úspěšnosti.

**Návaznosti:** snapshot pro existující i chybějící úlohy; označení měření má pouze notification_outcome_monitor.


<a id="symbol-b9b582b350a4daf3"></a>

### `reset_for_tests`

Identita `SYMBOL-b9b582b350a4daf3`.

```python
reset_for_tests() -> None
```

Pod lockem vymaže úlohy i deduplikační klíče.

**Účinky a chyby:** Procesová mutace bez zásahu do DB či běžících Task.

**Návaznosti:** Testy evidence, ne reset skutečných výsledků v databázi.


<a id="symbol-b088e61be36a5e27"></a>

### `_is_stale`

Identita `SYMBOL-b088e61be36a5e27`.

```python
_is_stale(rec: dict, secs_success: Optional[float], secs_tick: Optional[float]) -> bool
```

Použije secs_success, pokud není None, jinak secs_tick. Bez referenčního věku či kladného intervalu False; jinak ref>max(interval*2.5,interval+120).

**Účinky a chyby:** Čistý výpočet. Přesná rovnost není stale, současný tick nepřepíše starý úspěch.

**Návaznosti:** snapshot; jednotka všech hodnot sekundy.


<a id="symbol-52da7c08e90989a4"></a>

### `_iso`

Identita `SYMBOL-52da7c08e90989a4`.

```python
_iso(dt: Optional[datetime]) -> Optional[str]
```

Volitelný datetime převede isoformat, chybějící na None.

**Účinky a chyby:** Bez I/O, zachová původní pásmo hodnoty.

**Návaznosti:** snapshot; běžné záznamy vznikají přes UTC _now.


<a id="symbol-d515f5582b99d5cc"></a>

### `snapshot`

Identita `SYMBOL-d515f5582b99d5cc`.

```python
snapshot() -> dict
```

V jednom locku spojí očekávaná i zaznamenaná jména, vytvoří stavy a čítače, missing/stale/failing a all_ok bez těchto tří skupin. Chybějící mají ever_ran=False.

**Účinky a chyby:** Bez DB. running_task_count je počet záznamů, nikoli kontrola živých Task. Neočekávaná chyba vrátí error=snapshot_failed a prázdné tasks.

**Návaznosti:** ops_status a admin_dashboard_service. Restart paměť resetuje; více procesů nemá společný snapshot.

[Příprava verzí souhlasů při startu](../../provoz/souhlasy-pri-startu.md) vysvětluje novou větev zdrojového backendu 1.41.0. Přezkum změny zahrnul statické pořadí a 55 izolovaných kontrol pomocných funkcí; celý startup nebyl vykonán.

**Přezkum konfigurace a registrace 22. října:** Settings má 66 polí; nových pět řídí kontakt, rozsah potvrzení soukromí a základ reportového odkazu. Přesný AST rozdíl konfigurace a main byl porovnán, předchozí identity zachované. Nový kontaktní router je registrovaný, bez provedeného startu aplikace. [Aktuální souvislosti a důkazy](../../technika/kontakt-a-provozni-nastaveni.md).

Aktuální zdrojové snímky přezkoumané 25. října 2026: `backend/config.py` SHA-256 `f5d2cf9a1a7494b8a9e0cd6db766ae233593f842504801650d6ce51bb9378eae`; `backend/main.py` SHA-256 `370ff992b33114924fc380c72895a73637a19c7476e3b8083666da20ce86c7f5`; `backend/tasks/task_registry.py` SHA-256 `891fc406fcbdd05791b64ec32c8ab9f1b29c06134b32c4add87f6986d5a87b92`; `backend/utils/db_locks.py` SHA-256 `e99e748d6123ff83643360c5b8b8956823adbdd0c686ff86be079a9485789b27`. Původní vykonané důkazy si zachovávají vlastní otisk a časový rozsah.
