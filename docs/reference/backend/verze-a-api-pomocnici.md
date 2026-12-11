# Verze, diagnostická hlavička a společné API pomocníky — reference

Individuální zdrojová reference. Aplikace, HTTP, SQL ani export nebyly spuštěny. Přesné SHA a rozsahy jsou uchovány v neveřejné pracovní evidenci. [Kontext modulu](../../technika/verze-a-api-pomocnici.md) · [Hlavní reference](../README.md).

## PaginatedResponse

`SYMBOL-fd62f6a786268db4` · `backend/schemas/common.py:9–29` · SHA256 `016334fde80a2ef641e1d249ae66a31bc4311a87da276e52c6d7079fd098ed62`

Signatura: `PaginatedResponse(BaseModel, Generic[T])`

**Účel:** Generický odpovědní model pro již vybrané položky a souhrnná metadata stránkování seznamů jídel a jídelních událostí.

**Vstupy:** BaseModel,Generic[T]; fields items:list[T],total/page/page_size/pages:int,has_next/has_prev:bool. Žádné vlastní Field ge/le ani explicitní Config.

**Výstup:** Validovaný model těchto sedmi polí podle Pydantic a případné parametrizace T. Třída sama nevyhledá ani neomezí položky.

**Postup:** Deklarace polí plus vlastní classmethod build. Inherited Pydantic API a konstruktory nejsou zde vlastní nové definice.

**Vedlejší účinky:** Pouze modelová struktura; žádná DB/HTTP/persistenční stránka se samotnou instanciací neprovádí.

**Chyby a meze:** Pydantic může odmítnout nekompatibilní vstup. Samotná třída nemá kontrolu vzájemné konzistence total/items/pages ani kladnosti čísel.

**Skuteční volající:** meals.list_meals response_model=PaginatedResponse[MealRead] a meal_events.list_meal_events s MealEventRead; oba volají neparametrizované PaginatedResponse.build po model_validate položek.

**Čas a souběh:** Bez hodin a sdíleného kurzoru; jedno vytvoření obálky je oddělené od repository dotazů a jejich konzistence.

## PaginatedResponse.build

`SYMBOL-d122f8e8661f35e9` · `backend/schemas/common.py:19–29` · SHA256 `016334fde80a2ef641e1d249ae66a31bc4311a87da276e52c6d7079fd098ed62`

Signatura: `build(cls, items: list[T], total: int, page: int, page_size: int)`

**Účel:** Dopočítá počet stránek a směrové příznaky z celkového počtu pro již připravený seznam.

**Vstupy:** cls;items:list[T],total:int,page:int,page_size:int bez vlastní runtime prevalidace. Aktivní HTTP callery deklarují page>=1 a page_size1–100, default 1/20.

**Výstup:** Instance cls s předanými items,total,page,page_size a pages,has_next,has_prev. Nenormalizuje rozsah page; prázdný total a page>1 mohou mít has_prev=True.

**Postup:** pages=math.ceil(total/page_size) pokud page_size>0, jinak 0; has_next=page<pages;has_prev=page>1. Nepoužívá celočíselný ceil a neposouvá/slicuje data.

**Vedlejší účinky:** Jen aritmetika a konstrukce modelu; DB dotazy provedli callery/služby předem.

**Chyby a meze:** Dělení/porovnávání nekompatibilních hodnot či float overflow a modelová validace se propagují. Větev page_size<=0 se dělení vyhne, ale neodmítne záporný page_size; extrémní int/float přesnost nejsou vlastními pravidly řešeny.

**Skuteční volající:** meals.list_meals409–429 a meal_events.list_meal_events72–92; žádný další skutečný build caller nalezen v omezeném hledání.

**Čas a souběh:** Synchronní bez času/locku. Počet a items mohou vzniknout oddělenými dotazy; build nezajistí společný snapshot ani změny mezi stránkami.

## ErrorResponse

`SYMBOL-29c68b1c35371bbe` · `backend/schemas/common.py:32–35` · SHA256 `016334fde80a2ef641e1d249ae66a31bc4311a87da276e52c6d7079fd098ed62`

Signatura: `ErrorResponse(BaseModel)`

**Účel:** Uchovává nepoužitý obecný model error/message/detail; není současnou univerzální chybovou odpovědí aplikace.

**Vstupy:** BaseModel fields error:str,message:str,detail:list|None=None. Bez vlastních metod, status_code a HTTP handleru.

**Výstup:** Modelový objekt; detail může být None nebo seznam, error/message povinné. Neurčuje obsah položek detail listu.

**Postup:** Deklaruje tři pole. Žádná tvorba HTTPException, překlad, logování nebo registrace.

**Vedlejší účinky:** Žádný vlastní I/O. V kontrolovaném produkčním zdroji nebylo nalezeno externí použití tohoto přesného jména.

**Chyby a meze:** Inherited modelová validace dle Pydantic; třída žádnou chybu nezachytává ani nebalí výjimky za běhu.

**Skuteční volající:** Žádný nalezený externí caller v backend routers/services/utils/main. Hlavní error handlers sestavují JSONResponse přímo a není správné jim tento model připsat.

**Čas a souběh:** Bez časových vstupů; zachovaná deklarativní pomocná struktura, nikoli background proces.

## parse_app_version

`SYMBOL-3abf50161790979c` · `backend/utils/app_version_header.py:74–88` · SHA256 `12ed5fb5ec2f859664da93cd140e04f680afe9098e52e9919579f86fc24097b7`

Signatura: `parse_app_version(raw: Any) -> Optional[str]`

**Účel:** Filtruje nedůvěryhodný diagnostický text verze z hlavičky na omezený tvar nebo None; nerozhoduje o kompatibilitě ani přístupu.

**Vstupy:** raw:Any; přijímá jen isinstance(str). Nejprve strip(), poté limit 40znaků upravené hodnoty. Regex:1–3skupiny po1–4číslicích, volitelně+1–7číslic a suffix -1–12ASCIIalnum.

**Výstup:** Neprázdný oříznutý str zachovávající přijaté znaky, nebo None. Vzor používá Unicode \d, a tedy není ASCII-only ani plný standard SemVer; přijme i jednosložkové verze.

**Postup:** Uvnitř try kontrola str→strip→prázdno/len>40→regex.match. Žádná konverze na číselnou verzi, porovnání nebo oprava nepovoleného textu.

**Vedlejší účinky:** Jen řetězec/regex; bez logování, DB a limitování požadavků. Max40se kontroluje až po strip, nikoli před zpracováním dlouhého raw.

**Chyby a meze:** Každé běžné Exception zachytí a vrátí None. To není zachycení BaseException ani záruka pro libovolnou extrémní paměťovou/zátěžovou situaci.

**Skuteční volající:** app_version_from_request; skutečné main 422/500handlery používají tuto outer funkci, nikoli parser pro rozhodnutí o updatu.

**Čas a souběh:** Synchronní bez cache. Náklad počátečního strip závisí na délce raw; limit 40 omezuje až regexovou část.

## app_version_from_request

`SYMBOL-8a52d527fceea2e2` · `backend/utils/app_version_header.py:91–104` · SHA256 `12ed5fb5ec2f859664da93cd140e04f680afe9098e52e9919579f86fc24097b7`

Signatura: `app_version_from_request(request: Any) -> Optional[str]`

**Účel:** Bezpečně odebere diagnostickou verzi z request.headers a předá ji filtru bez přerušení běžnou chybou.

**Vstupy:** request:Any; getattr(request,'headers',None), očekává objekt s get('x-app-version'). U běžného Starlette Headers je hledání case-insensitive; helper to sám pro libovolný dict neimplementuje.

**Výstup:** str nebo None z parse_app_version; None také při chybějícím headers a při zachycené Exception.

**Postup:** try:getattr headers; při None returnNone; jinak parse_app_version(headers.get(HEADER_NAME)). Nečte body,cookies ani Authorization.

**Vedlejší účinky:** Vlastní tělo nezapisuje; skuteční callery používají návratový údaj jako app_version do warning/error logu. To není vlastní DB zápis této funkce.

**Chyby a meze:** Běžné chyby property/get/parseru zachytí jako Exception a vrátí None; BaseException není zachycena. Neověřuje pravdivost klientova tvrzení.

**Skuteční volající:** main.validation_error_handler591 a main.unhandled_exception_handler646; registrované chybové handlery. Není volána jako univerzální middleware ani version gate.

**Čas a souběh:** Synchronní bez času. Zaznamenává hodnotu vztahující se k konkrétnímu chybnému requestu; nikoli zjištěnou verzi zařízení nebo heartbeat.

## list_since

`SYMBOL-6a6cf46887bf9810` · `backend/routers/meal_events_since.py:31–74` · SHA256 `b95bba9a06c2f304ad396bb3efa2651a53ac5a5c4ee5d64b7bb8ec7f8ba2f085`

Signatura: `list_since(timestamp: datetime=Query(..., description='ISO8601 timestamp — returns events after this time'), limit: int=Query(500, ge=1, le=2000), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))`

**Účel:** Registrovaný autentizovaný GET vrací omezenou dávku jídelních událostí změněných od včetně zadaného času, také s příznakem smazání.

**Vstupy:** timestamp:datetime povinné Query; limit default 500,HTTPge1le2000;current_user přes auth;AsyncSession přes get_db. Typ datetime sám nevynucuje aware, na rozdíl od AwareDatetime jiného routeru.

**Výstup:** dict items,count,server_time. Item:id,user_id,meal_id,meal_name_snapshot,category_snapshot,portion_value float,portion_unit,event_time iso/None,note,is_deleted. Nevrací updated_at nebo next cursor.

**Postup:** SELECT uživatel.id AND updated_at>=timestamp,ORDER BY updated_at ASC,LIMIT limit; načte scalars.all a převede pole. Nefiltruje deleted_at; is_deleted je deleted_at is notNone.

**Vedlejší účinky:** DB SELECT a materializace výsledků; žádný vlastní zápis, ACK ani posun serverového sync kurzoru. Logger se v těle nepoužívá.

**Chyby a meze:** Bez catch; DB/float/iso chyby se propagují. FastAPI ověřuje Query při HTTP volání, nikoli při přímé invokaci. Není zde validace budoucího či naivního času ani překlad chyby DB.

**Skuteční volající:** main 28/172 registruje před meal_events_router173 s dynamickým /{event_id}. Přímý mobilní literal meal-events/since nebyl nalezen; text dekorátoru o mobilním engine není důkaz skutečného použití.

**Čas a souběh:** server_time=datetime.now(UTC).isoformat vzniká po query a je aware; není transakční watermark. Inclusive >= dovoluje opakování. Bez id tie-break,has_more a nextcursor může limit rozdělit shodné updated_at; tento route netvrdí úplnost ani bezpečné přeskočení na server_time.

## `version-info` a mapa modulů

<a id="symbol-6f3515208ed8faea"></a>
### `_smtp_reset_nastaveno`

**ID:** `SYMBOL-6f3515208ed8faea` · **Zdroj:** `backend/routers/version_info.py`, řádky 71–76.

```python
_smtp_reset_nastaveno() -> bool
```

**Účel:** Bezpečně převede aktuální SMTP readiness resetu hesla do mapy serverových modulů.

**Vstupy:** Dynamicky importovaný modul password_reset.

**Výsledek:** Výsledek password_reset.smtp_nastaveno.

**Postup:** Importuje modul uvnitř funkce a přímo vrátí výsledek predicate; vlastní try/except zde není.

**Vedlejší účinky:** Import může inicializovat modulové konfigurační konstanty; nic neposílá.

**Chyby a meze:** Výjimka z importu nebo predicate se propaguje do server_modules a zachytí ji až version_info, který potom celý klíč modules vynechá; true neověřuje SMTP síť.

**Volající a návaznosti:** Volá jej server_modules.

**Životní cyklus:** Pomocný read-only příznak pro veřejné version-info.

<a id="symbol-6177789762207114"></a>
### `_crash_email_nastaveno`

**ID:** `SYMBOL-6177789762207114` · **Zdroj:** `backend/routers/version_info.py`, řádky 79–83.

```python
_crash_email_nastaveno() -> bool
```

**Účel:** Bezpečně převede konfigurační stav crash e-mailu do mapy modulů.

**Vstupy:** Dynamicky importovaný modul crash_report.

**Výsledek:** Výsledek crash_report.email_nastaven.

**Postup:** Importuje modul a přímo volá predicate bez testovacího guardu; vlastní try/except zde není.

**Vedlejší účinky:** Může importovat modul, ale nic neodesílá.

**Chyby a meze:** Výjimka se propaguje do server_modules a zachytí ji až version_info. True neznamená, že submit handler v testovacím procesu odešle e-mail; ten používá přísnější smtp_configured.

**Volající a návaznosti:** Volá jej server_modules.

**Životní cyklus:** Read-only indikátor deklarované konfigurace pro version-info.

<a id="symbol-7a56137412250c0f"></a>
### `server_modules`

**ID:** `SYMBOL-7a56137412250c0f` · **Zdroj:** `backend/routers/version_info.py`, řádky 86–105.

```python
server_modules() -> dict[str, bool]
```

**Účel:** Sestaví deklarativní mapu serverových schopností a dvou konfiguračně odvozených e-mailových příznaků.

**Vstupy:** Nemá parametry; čte registrační, Oura, Garmin, donation, encryption, export a photo settings a volá dva e-mailové predicate wrappery.

**Výsledek:** Mapa 14 bool klíčů: registration, registration_invite_only, oura, garmin_ciq, garmin_cifernik_data, donation, password_reset_email, dexcom_server_poll, libre_server_poll, export, photo_upload, cgm_syai, crash_report_email a household_invites.

**Postup:** Registraci, Oura a další flags odvozuje z odpovídajících settings; oba serverové pollery z téhož cred_encryption_key; e-mailové klíče z helperů; garmin_ciq, cgm_syai a household_invites jsou v současném zdroji literál True.

**Vedlejší účinky:** Může vyvolat dynamické importy e-mailových modulů; neposílá e-mail.

**Chyby a meze:** Bool hodnoty jsou deklarace konfigurace nebo přítomnosti kódu, nikoli autorizace, přesný health check, důkaz nasazení či funkčního průchodu. Výjimka z kteréhokoli helperu se propaguje volajícímu version_info.

**Volající a návaznosti:** Volá jej version_info.

**Životní cyklus:** Mapa se sestavuje pro každý požadavek; její schema je aditivní veřejná informace, nikoli autorizační zdroj.

<a id="symbol-a851c5950b52d8d1"></a>
### `version_info`

**ID:** `SYMBOL-a851c5950b52d8d1` · **Zdroj:** `backend/routers/version_info.py`, řádky 109–124.

```python
version_info() -> dict
```

**Účel:** Vrátí veřejné informace o verzi API a dostupných serverových modulech.

**Vstupy:** Nemá request model ani autentizaci; čte verze aplikace a API kontraktu a skládá server_modules.

**Výsledek:** Slovník základních verzovacích polí a při úspěchu také klíč modules.

**Postup:** Sestaví base dict včetně api_contract_version, potom se v odděleném try bloku pokusí přidat mapu modules.

**Vedlejší účinky:** Pouze nepřímé dynamické importy při sestavování modulů.

**Chyby a meze:** Při výjimce server_modules endpoint neselže; klíč modules úplně chybí, není nahrazen mapou false. Klient musí rozlišit absentní klíč od explicitního false.

**Volající a návaznosti:** Veřejný GET /api/v1/version-info bez uživatelské autentizace.

**Životní cyklus:** Veřejný diagnostický kontrakt; nenahrazuje release evidence ani ověření běžícího nasazení.


## Deklarace: `backend/routers/version_info.py`

| Položka | Typ | Výchozí hodnota nebo vztah |
|---|---|---|
| `API_CONTRACT_VERSION` | int | `1` |
| `server_modules keys` | dict[str, bool] | `['registration', 'registration_invite_only', 'oura', 'garmin_ciq', 'garmin_cifernik_data', 'donation', 'password_reset_email', 'dexcom_server_poll', 'libre_server_poll', 'export', 'photo_upload', 'cgm_syai', 'crash_report_email', 'household_invites']` |

<a id="symbol-97c23143e9788657"></a>

### `AppError`

**ID:** `SYMBOL-97c23143e9788657` · **Zdroj:** `backend/utils/errors.py:1–60` · SHA-256 `b890b6e96531d5d76409aee79e8116136d7425810087054c9cbe286a0b407b54`.

```python
class AppError:
```

**Účel:** Soustředí 33 řetězcových kódů chyb pro služby a odpovědi API.

**Vstupy:** Třída bez vlastních metod nebo konstruktoru, 33 pojmenovaných String atributů; devět atributů DONATION_*.

**Výsledek:** Obyčejné řetězce dostupné přes AppError.X; třída není Exception ani Enum.

**Postup:** Deklaruje kódy pro přihlášení, jídla a události, soubory, export, synchronizaci, účet, darování a obecné chyby. Nový DONATION_SEND_FAILED má hodnotu donation_send_failed.

**Vedlejší účinky:** Deklarace sama nevykonává raise/catch, logování, DB ani HTTP. Atributy třídy nejsou technicky neměnné.

**Chyby a meze:** Nevolí status nebo lidskou zprávu a nekontroluje konzistenci callerů. consent_missing a adult_and_own_data_required se liší od názvů konstant. Tentýž odesílací kód má konkrétnější reason_code podle větve.

**Návaznosti:** Původní handlery/služby a donation router. send_package/send_revocation jej použijí u OdeslaniChyba i u obecné chyby; obecná větev po rollbacku připraví 502 a neznámý důvod. Vlastnictví/rate limit před try tento kód automaticky nepřebírají.

**Čas a souběh:** Nemá vlastní retry, časové okno ani souběhovou ochranu; ty případně přidává konkrétní volající.

| Název | Hodnota v odpovědi |
|---|---|
| `INVALID_CREDENTIALS` | `invalid_credentials` |
| `TOKEN_EXPIRED` | `token_expired` |
| `TOKEN_INVALID` | `token_invalid` |
| `INSUFFICIENT_PERMISSIONS` | `insufficient_permissions` |
| `REGISTRATION_DISABLED` | `registration_disabled` |
| `MEAL_NOT_FOUND` | `meal_not_found` |
| `MEAL_KEY_DUPLICATE` | `meal_key_duplicate` |
| `EVENT_NOT_FOUND` | `event_not_found` |
| `TIMESTAMP_IN_FUTURE` | `timestamp_in_future` |
| `TIMESTAMP_TOO_OLD` | `timestamp_too_old` |
| `IDEMPOTENCY_HIT` | `idempotency_hit` |
| `CATEGORY_NOT_FOUND` | `category_not_found` |
| `CATEGORY_NAME_DUPLICATE` | `category_name_duplicate` |
| `FILE_TOO_LARGE` | `file_too_large` |
| `FILE_TYPE_NOT_ALLOWED` | `file_type_not_allowed` |
| `EXPORT_RANGE_TOO_LARGE` | `export_range_too_large` |
| `GLUCOSE_BATCH_EMPTY` | `glucose_batch_empty` |
| `INSULIN_BATCH_EMPTY` | `insulin_batch_empty` |
| `SYNC_PUSH_FAILED` | `sync_push_failed` |
| `CONFIRMATION_REQUIRED` | `confirmation_required` |
| `DONATION_UNAVAILABLE` | `donation_unavailable` |
| `DONATION_CONSENT_MISSING` | `consent_missing` |
| `DONATION_ALREADY_BUILDING` | `donation_already_building` |
| `DONATION_PACKAGE_NOT_FOUND` | `donation_package_not_found` |
| `DONATION_PACKAGE_GONE` | `donation_package_gone` |
| `DONATION_UNKNOWN_CATEGORY` | `donation_unknown_category` |
| `DONATION_ADULT_REQUIRED` | `adult_and_own_data_required` |
| `DONATION_CORE_CATEGORY_REQUIRED` | `donation_core_category_required` |
| `DONATION_SEND_FAILED` | `donation_send_failed` |
| `RATE_LIMIT_EXCEEDED` | `rate_limit_exceeded` |
| `VALIDATION_ERROR` | `validation_error` |
| `INTERNAL_ERROR` | `internal_error` |
| `NOT_FOUND` | `not_found` |

**Platnost a ověření:** Současný zdroj a souvislosti byly přečteny; tento přezkum funkci, test ani aplikaci nespustil. [Doložená vydání](../../zmeny/vydani.md) odlišují zdroj od sestavení, nasazení a hlášení instalace.

Aktuální změna AppError je doložena výše uvedeným otiskem. Historická ověření se vztahují ke svým původním zdrojovým snímkům.

<a id="route-shadowing-testy-modul"></a>
## Testy pořadí API rout a odpovědi `meal-events/since`

Tento oddíl vysvětluje, co kontroluje `backend/tests/test_route_shadowing_2026_09.py`. Parametrická cesta, například cesta s `{event_id}`, může podle pořadí registrace zachytit požadavek určený pevné cestě `since`. Soubor obsahuje dvě pomocné funkce, dva běžné testy a jeden asynchronní test. Šest evidovaných jednotek tedy zahrnuje i kontext modulu.

**Platnost:** ruční čtení celého současného zdroje 8. 11. 2026, řádky 1–106, SHA-256 `a4ecbe6dc84a3503154f4767b2284566251dff1546d83d79d470fe4b0c5c6b32`. Autorův zdrojový přezkum neimportoval aplikaci, nespustil testy ani neposlal HTTP požadavek. Níže uvedené výsledky popisují zamýšlené kontroly; aktuální výsledek běhu není doložen.

Souvislosti popisuje karta `list_since` výše, [technický přehled](../../technika/verze-a-api-pomocnici.md) a [kontrakt operace GET `/api/v1/meal-events/since`](../../api/operace/meal_events_since.md#api-9984dcb128a93847). Jejich vlastní zdrojové snímky zůstávají samostatnými doklady. Čtení tohoto testu neobnovuje ověření produkčního handleru ani jeho závislostí.

### Kontext modulu a jeho spuštění

**Vstup a vazby:** soubor importuje `APIRoute` z FastAPI a `app` z `main`. Pomocné funkce pracují s routami této aplikace. Asynchronní test navíc očekává předané `client` a `auth_headers`; jejich vytvoření a úklid zajišťuje prostředí mimo tento soubor.

**Výstup:** načtený modul zpřístupní pět deklarovaných funkcí. Na nejvyšší úrovni sám nevolá testy, nevytváří klienta a nenabízí příkazovou obsluhu. Neobsahuje vlastní fixture, setup ani teardown.

**Účinky a selhání:** skutečný import `main` by mohl inicializovat aplikaci a další závislosti. Jejich těla, konfigurace, přístup k databázi a registrace rout zde nebyly čteny ani spuštěny. Importní chyba může zabránit dokončení načtení modulu. Ze statického popisu nelze dovodit izolaci testů, bezpečnost autentizace ani nepřítomnost síťových či databázových účinků.

### Mapa jednotlivých kontrol

| Jednotka | Úloha | Vlastní současný rozsah |
| --- | --- | --- |
| [`_api_routes`](#symbol-44fbbff2c19b7243) | Vybere routy typu `APIRoute` v jejich pořadí. | 39–41 |
| [`_shadowed`](#symbol-c52648e05348001a) | Hledá určité podezřelé dvojice dřívější a pozdější routy. | 44–66 |
| [Obecný test překrytí](#symbol-cfa735c683f1b704) | Vyžaduje prázdný seznam nálezů pomocné funkce. | 69–72 |
| [Pořadí `since` a `{event_id}`](#symbol-af947e1b22dc70d1) | Porovná první výskyty dvou konkrétních cest. | 75–92 |
| [Odpověď endpointu](#symbol-2c5f5e0eee95687d) | Po předaném klientovi požaduje GET a kontroluje HTTP stav. | 95–106 |

<a id="symbol-44fbbff2c19b7243"></a>
### `_api_routes()`

**Účel a vstupy:** funkce nemá parametr; čte `app.routes` a třídu `APIRoute` dostupné z importů.

**Postup a výstup:** vytvoří nový seznam všech položek, pro něž platí `isinstance(r, APIRoute)`. Zachová jejich vzájemné pořadí a původní objekty. Zahrne i instance podtříd. Objekty jiných typů, například samostatné mounty nebo websocketové routy, tento výběr nepokrývá.

**Účinky a chyby:** vlastní tělo neprovádí HTTP požadavek ani nemění registraci rout. Chybějící atribut, problém s iterací nebo jiná chyba při čtení se šíří volajícímu; náhradní seznam ani zachycení výjimky zde nejsou.

**Mez výkladu:** nový seznam není hlubokou kopií rout. Jejich atributy mohou zůstat proměnlivé a soubor neobsahuje zámek ani záruku neměnného snímku. Výběr sám nezkouší skutečný směrovací algoritmus.

<a id="symbol-c52648e05348001a"></a>
### `_shadowed()`

**Účel a vstupy:** funkce bez parametrů převezme jeden seznam z `_api_routes()`. U jednotlivých rout čte `path`, `methods` a `path_regex`.

**Postup:** v pořadí seznamu vybírá dřívější routy, jejichž cesta obsahuje znak `{`. Ke každé porovnává pouze pozdější položky. Dvojici se shodným řetězcem cesty přeskočí; přeskočí také dvojici, jejíž uložené množiny HTTP metod nemají průnik. U zbývajících dvojic vyhodnotí `dynamic.path_regex.fullmatch(literal.path)`.

Pokud úplná shoda uspěje, přidá diagnostický řetězec se seřazenými metodami, cestami a indexy obou rout. Po průchodu vrátí seznam všech takto vzniklých řetězců; může být prázdný. Diagnostický text se zde necituje a žádné skutečné hodnoty rout při dokumentaci nebyly načítány z běžící aplikace.

**Důležitá hranice:** proměnná pojmenovaná `literal` zahrnuje každého pozdějšího kandidáta po uvedených filtrech. Kód u ní nevylučuje `{`, takže může jít i o další parametrickou šablonu. Kontrola pracuje s uloženým řetězcem této cesty, nikoli se skutečnou adresou požadavku. Shodné řetězce cest se přeskočí úplně, a proto tento postup neodhaluje jejich přesné duplicity.

**Výstup a účinky:** vlastní tělo vytváří místní seznam a diagnostiku; routy neregistruje ani na ně neposílá požadavky. Prázdný seznam znamená absenci dvojic splňujících právě tato pravidla. Nepotvrzuje obecnou nepřekryvnost všech rout, správnost převodníků parametrů, hostů, automatických metod, autentizace, závislostí ani směrování konkrétního požadavku.

**Chyby a částečný průběh:** chyba atributu, práce s množinou metod, regulárního výrazu, řazení nebo sestavení diagnostiky se nezachytává. Při výjimce se dosud naplněný místní seznam nevrátí. Neexistuje opakování ani vlastní úklid.

**Čas:** v nejhorším případě roste počet porovnávaných dvojic kvadraticky s počtem rout; další čas spotřebují regulární výrazy a diagnostika. Soubor nestanovuje vlastní časový limit a počet výsledných řetězců může růst s počtem dvojic.

<a id="symbol-cfa735c683f1b704"></a>
### `test_no_route_is_shadowed_by_an_earlier_path_parameter()`

**Vstup a postup:** test nemá parametry. Jednou zavolá `_shadowed()`, uloží vrácené problémy a vyžaduje, aby seznam byl prázdný.

**Výsledek a selhání:** po běžném dokončení vrací implicitní `None`. Neprázdný seznam vyvolá při zapnutých asercích `AssertionError`; zpráva spojí diagnostiku nalezených dvojic. Chyby pomocných funkcí nebo sestavení zprávy se šíří dál. Test nevytváří vlastní soubor výsledků a neprovádí úklid stavu aplikace.

**Vazba a mez:** platí všechny filtry a omezení `_shadowed()`. Vlastní tělo nevolá HTTP klienta. Při Pythonu s optimalizací `-O` se aserce i její zpráva odstraní, ale přiřazení z `_shadowed()` zůstane a pomocná funkce včetně sestavování svých nálezů se stále může vykonat. Samotné dokončení takového běhu by nedokládalo vynucení této kontroly.

<a id="symbol-af947e1b22dc70d1"></a>
### `test_meal_events_since_is_not_shadowed_by_event_id()`

**Účel a vstupy:** test bez parametrů ověřuje zamýšlené pořadí dvou cest. Z nového výběru `_api_routes()` vytvoří seznam jejich řetězců.

**Postup:** nejprve asercí požaduje přítomnost `/api/v1/meal-events/since`. Potom pomocí `list.index` získá první index této cesty a první index `/api/v1/meal-events/{event_id}`. Další asercí vyžaduje, aby index `since` byl menší.

**Výsledek a chyby:** při běžném dokončení vrací implicitní `None`. Chybějící `since` zastaví test při první aserci. Pro přítomnost cesty s `{event_id}` není samostatná aserce; její nepřítomnost proto vede k `ValueError` při hledání indexu. Nevyhovující pořadí vede k další `AssertionError`. Diagnostická zmínka `{event_id}` je obyčejným textem zprávy, nikoli výrazem vyhodnocujícím stejnojmennou proměnnou.

**Mez kontroly:** použijí se jen první výskyty obou cest. Test nefiltruje HTTP metody a nezkoumá všechny ostatní dřívější parametrické routy. Duplicity cest mohou ovlivnit porovnávané indexy. Správné pořadí této dvojice samo nedokládá skutečné vyřízení požadavku ani obecnou správnost registrace.

**Účinky a optimalizace:** vlastní tělo čte seznam cest a vytváří indexy; nevolá klienta. Při `-O` se obě aserce odstraní, ale výběr rout i obě hledání indexů zůstanou a nadále mohou vyvolat `ValueError` nebo jinou chybu čtení. Test nemá vlastní zachycení výjimek či úklid.

<a id="symbol-2c5f5e0eee95687d"></a>
### `test_meal_events_since_really_answers(client, auth_headers)`

**Účel a vstupy:** jde o asynchronní test. Přebírá klienta a autentizační hlavičky z okolního testovacího prostředí. Jejich typ, nastavení, oprávnění, životní cyklus a izolace nejsou doloženy čtením tohoto souboru.

**Postup:** čeká na `client.get` pro `/api/v1/meal-events/since`, s jedním dotazovým klíčem `timestamp` a s předanými `auth_headers`. Konkrétní testovací hodnota dotazu i obsah hlaviček zůstávají v dokumentaci skryté. Test pak nejprve požaduje HTTP stav odlišný od `422` a poté stav rovný `200`.

**Výsledek a chyby:** normální dokončení vrací implicitní `None`, nikoli odpověď klienta. Stav `422` selže na první aserci; při tvorbě její diagnostiky se čte `response.text`. Jiný stav než `200` může projít první kontrolou a selhat na druhé. Chyba klienta, čekání, atributu odpovědi či čtení diagnostického textu se šíří dál. Například chyba při čtení `response.text` může nahradit očekávanou chybu aserce.

**Účinky, čas a úklid:** případné spuštění skutečně zavolá předaného klienta. Z tohoto těla nelze určit, zda a jak klient používá síť, aplikaci, databázi nebo jejich inicializaci. Test sám klienta nevytváří ani nezavírá, nenastavuje časový limit, neopakuje požadavek a nemá místní obnovu či úklid při selhání. Při `-O` se stavové aserce odstraní, ale čekání na požadavek zůstane.

**Co stav neprokazuje:** soubor u úspěšné větve neověřuje JSON, obsah odpovědi, vrácené záznamy, jejich počet ani obsluhu správným handlerem. Jediný stav `200` s jedním testovacím dotazem takový důkaz neposkytuje. Zde není doložen ani skutečný stav `200`, ani úspěch testu.

### Rozsah současného doložení

Vlastní zdrojový přezkum pokryl celý uvedený soubor, šest současných kontraktů a 46 ručně popsaných případů. Všechny případy mají stav **NEPROVEDENO** a skutečný výsledek zůstává nevyplněný. Přezkum nespouštěl ani sběr testů.

Importované `main`, routery, schémata, konfigurace, fixture a prostředí klienta zůstávají mimo toto zdrojové čtení. Tři testy nenahrazují jejich ověření. Soubor nemá vlastní řízení času, pořadí běhu ostatních testů ani záruku úklidu po částečném selhání.

Historické identity pěti symbolů a souborový kontext modulu zůstávají zachovány bez nových aliasů. Při čtení bylo před dokončením vlastních kontraktů upřesněno rozlišení obyčejného textu `{event_id}` od výrazů ve formátovaných zprávách; původní čtenářské označení i oprava jsou zachovány v pracovních dokladech. Toto upřesnění není opravou aplikace ani výsledkem spuštěného testu.
