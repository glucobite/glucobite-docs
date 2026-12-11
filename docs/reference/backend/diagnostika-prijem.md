# Příjem diagnostiky: normalizace, API a schémata

[Reference](../README.md) · [Příjem diagnostiky a kontext zařízení](../../technika/diagnostika-prijem.md)

Úplné karty uvedených modulů. Celé dokumentační ověření: 41 symbolů, 37 kontrol DeviceContext, 67 kontrol serverových schémat/služby/routeru a 4 kontroly předání serverové odpovědi mobilní frontě. Závislosti na skutečném telefonu, databázi, účtu a síti byly výslovně nahrazeny.

## Modul `backend/services/app_error_service.py`

<a id="symbol-21570e81a36e3fc6"></a>
### `_norm_enum`

**ID:** `SYMBOL-21570e81a36e3fc6` · **Umístění:** `backend/services/app_error_service.py:108`

```python
_norm_enum(value: Optional[str], allowed: set[str], fallback: str) -> str
```

Převede text na trimovaný lowercase a dovolí pouze členy předané množiny.

**Vstupy, výsledek, účinky a meze:** Prázdný či nepovolený vstup vrací fallback. Používá source, severity a platform; fallback se znovu nevaliduje.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-ea6ba50dbc120b3a"></a>
### `_first_text`

**ID:** `SYMBOL-ea6ba50dbc120b3a` · **Umístění:** `backend/services/app_error_service.py:115`

```python
_first_text(*candidates: Optional[str], max_len: int) -> Optional[str]
```

Vybere první neprázdný sanitizovaný text, který není unknown.

**Vstupy, výsledek, účinky a meze:** Pořadí kandidátů určuje prioritu položky proti kontextu dávky. Nejprve rediguje, zkracuje a slučuje whitespace, až potom porovná unknown. Při umělém limitu menším než 7 proto může projít zkrácené unkno; současné volající mají 30, 40 nebo 60.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-f59d1d543f782f94"></a>
### `normalize_endpoint`

**ID:** `SYMBOL-f59d1d543f782f94` · **Umístění:** `backend/services/app_error_service.py:128`

```python
normalize_endpoint(raw: Optional[str]) -> Optional[str]
```

Převede URL na omezenou šablonu cesty pro agregaci chyb.

**Vstupy, výsledek, účinky a meze:** Odstraní schéma/host, query a fragment, doplní lomítko. Číselné segmenty, UUID, 16+ hex a 20+ base64url segmenty obsahující písmeno i číslici nahradí {id}. Ostatní znaky propustí jen z ASCII allowlistu a řeže na 120. Prázdno je None; nejde o obecný dekodér URL nebo záruku odstranění každého tajemství.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-b96af7bf3c7a64fa"></a>
### `normalize_screen`

**ID:** `SYMBOL-b96af7bf3c7a64fa` · **Umístění:** `backend/services/app_error_service.py:165`

```python
normalize_screen(raw: Optional[str]) -> Optional[str]
```

Převede označení obrazovky na lowercase slug dlouhý nejvýše 60 znaků.

**Vstupy, výsledek, účinky a meze:** Povolené jsou a–z, čísla, podtržítko a pomlčka; souvislý zbytek nahradí podtržítkem a krajní podtržítka odstraní. Na rozdíl od endpointu samostatně nemaskuje číselné identifikátory.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-ab2514296c3e2a22"></a>
### `sanitize_detail`

**ID:** `SYMBOL-ab2514296c3e2a22` · **Umístění:** `backend/services/app_error_service.py:172`

```python
sanitize_detail(raw: Optional[dict[str, Any]]) -> Optional[dict[str, str]]
```

Z volného detailu ponechá pouze čtyři známá textová pole a rediguje jejich hodnoty.

**Vstupy, výsledek, účinky a meze:** Message 600, stack 4000, response_excerpt 600, context 300 znaků, v tomto pořadí; celkový rozpočet 6000. Součet současných stropů je 5500, takže rozpočet sám další řez nevynutí. None/prázdno/ne-dict vrací None. Přímý servisní vstup převádí hodnoty str(), veřejné schéma předtím vyžaduje řetězce.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-d264e4cc7ad0d946"></a>
### `compute_fingerprint`

**ID:** `SYMBOL-d264e4cc7ad0d946` · **Umístění:** `backend/services/app_error_service.py:195`

```python
compute_fingerprint(error_kind: str, error_code: Optional[str], http_status: Optional[int], endpoint: Optional[str], screen: Optional[str], *, scope: str='') -> str
```

Vypočítá stabilní serverový skupinový otisk technické chyby.

**Vstupy, výsledek, účinky a meze:** Spojí kind, code, HTTP status, endpoint a screen přes |, volitelně scope; SHA-256 UTF-8 výsledku zkrátí na 32 hex znaků. Chybějící hodnoty jsou prázdné. Neobsahuje source, severity, text, účet ani verzi; nejde o idempotentní klíč ani o stejný algoritmus jako slučování mobilní fronty.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-e905dc4b2e7ceaef"></a>
### `AppErrorService`

**ID:** `SYMBOL-e905dc4b2e7ceaef` · **Umístění:** `backend/services/app_error_service.py:225`

```python
AppErrorService()
```

Spojuje normalizaci mobilních chyb, dávkový zápis a uživatelské souhrny.

**Vstupy, výsledek, účinky a meze:** Vlastní odkaz na session a repository. Oprávnění a souhlas kontroluje route/dependency, služba sama důvěřuje předanému user_id. SQL šifrování a konflikty řeší repository; zde se rozhoduje o commitu a počtech výsledku.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-9ecdb6736b126b54"></a>
### `AppErrorService.__init__`

**ID:** `SYMBOL-9ecdb6736b126b54` · **Umístění:** `backend/services/app_error_service.py:228`

```python
__init__(self, db: AsyncSession) -> None
```

Naváže repository na předanou databázovou session.

**Vstupy, výsledek, účinky a meze:** Konstruktor neprovádí dotaz, neověřuje účet ani neotevírá novou session. Životní cyklus session řídí závislost get_db.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-5507bafe14a22bea"></a>
### `AppErrorService.build_row`

**ID:** `SYMBOL-5507bafe14a22bea` · **Umístění:** `backend/services/app_error_service.py:233`

```python
build_row(self, item: AppErrorItem, user_id: int, device: Optional[AppErrorDeviceContext]=None) -> Optional[dict]
```

Přestaví jednu validovanou položku na normalizovaný slovník pro uložení.

**Vstupy, výsledek, účinky a meze:** Prázdný kind vrací None. Druh/kód normalizuje, odstraněný text připojí do detailu; klient nesmí tvrdit serverový source. Budoucnost nad 2 hodiny posune na teď, stáří neomezuje. Text položky má přednost před device s výjimkou unknown; platform unknown je platný enum a dávkový android nepřevezme. Výrobce/SDK jsou jen z device. Vytvoří fingerprint, počty omezí 1–10000, klíč 64; žádné SQL ani šifrování zde.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-3479031fd4886670"></a>
### `AppErrorService.create_batch`

**ID:** `SYMBOL-3479031fd4886670` · **Umístění:** `backend/services/app_error_service.py:354`

```python
create_batch(self, items: list[AppErrorItem], user_id: int, device: Optional[AppErrorDeviceContext]=None) -> tuple[int, int, list[RejectedItem]]
```

Normalizuje dávku, odliší opakované klíče a vrátí accepted, duplicate a odmítnuté indexy.

**Vstupy, výsledek, účinky a meze:** Seen key přidá až po použitelné položce; stejný další klíč se počítá jako duplicita. Repository vloží pending jedním hromadným krokem. Chyba insertu vede k rollbacku a rejected s názvem třídy výjimky; úspěšný rollback vede k běžnému návratu, tedy route 201. Commit se volá jen pro accepted>0 a jeho chyba je mimo catch. Chyba rollbacku se také šíří. Komentář o automatickém retry klienta neodpovídá současnému ErrorTelemetry.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-deb4e5efaa65ee5d"></a>
### `AppErrorService.summary`

**ID:** `SYMBOL-deb4e5efaa65ee5d` · **Umístění:** `backend/services/app_error_service.py:416`

```python
summary(self, *, days: int, group_by: str, user_id: Optional[int], limit: int=25) -> dict
```

Sestaví omezený přehled nejčastějších chyb z agregací repository.

**Vstupy, výsledek, účinky a meze:** Neznámá skupina v přímém volání spadne na kind a days omezí 1–90; veřejná route neplatný vstup odmítá 422. S vlastníkem vyloučí tři serverové sources, s user_id=None zahrne celou platformu. Celkové počty dotazuje nezávisle na limitovaných skupinách. Null skupinu zobrazuje jako —, časy a jednotlivé vzorky přebírá z SQL; nejde o atomický snapshot dvou dotazů.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

## Modul `backend/routers/app_errors.py`

<a id="symbol-076d0aef0d4e37d7"></a>
### `_service`

**ID:** `SYMBOL-076d0aef0d4e37d7` · **Umístění:** `backend/routers/app_errors.py:58`

```python
_service(db: AsyncSession=Depends(get_db)) -> AppErrorService
```

Dodá routeru AppErrorService nad session od get_db.

**Vstupy, výsledek, účinky a meze:** FastAPI dependency bez dotazu či commitu. Requestové závislosti zajišťují životní cyklus session a přihlášení.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-6063bf5dd698690b"></a>
### `create_errors_batch`

**ID:** `SYMBOL-6063bf5dd698690b` · **Umístění:** `backend/routers/app_errors.py:74`

```python
create_errors_batch(data: AppErrorsBatchCreate, _rl: None=Depends(app_errors_rate_limit), current_user=Depends(get_current_user), service: AppErrorService=Depends(_service)) -> AppErrorsBatchResponse
```

Přijme vlastní dávku diagnostických chyb a přeloží servisní počty do odpovědi 201.

**Vstupy, výsledek, účinky a meze:** Povinné JSON AppErrorsBatchCreate, přihlášený uživatel, diagnostický souhlas a rate limiter. Předá user_id, errors i device službě. Nevyhodnocuje podíl odmítnutých položek při volbě statusu; i samé rejected jsou 201. Neplatné schéma odmítá požadavek jako celek před tímto handlerem.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-046209418341ad3d"></a>
### `errors_summary`

**ID:** `SYMBOL-046209418341ad3d` · **Umístění:** `backend/routers/app_errors.py:98`

```python
errors_summary(days: int=Query(default=7, ge=1, le=90), group_by: str=Query(default='kind', pattern='^(kind|endpoint|screen|version|fingerprint|source|status|device|manufacturer|os|os_sdk|platform)$'), limit: int=Query(default=25, ge=1, le=100), current_user=Depends(get_current_user), service: AppErrorService=Depends(_service)) -> AppErrorsSummaryResponse
```

Vrátí skupiny a celkové počty mobilních chyb přihlášeného účtu.

**Vstupy, výsledek, účinky a meze:** Days 1–90 výchozí 7, group_by z 12 možností výchozí kind, limit 1–100 výchozí 25. Nevyžaduje nový diagnostický souhlas pro čtení vlastních dat. Služba vyloučí serverové sources; limit se vztahuje na skupiny, ne události.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-42d984fbc8b8a35a"></a>
### `errors_recent`

**ID:** `SYMBOL-42d984fbc8b8a35a` · **Umístění:** `backend/routers/app_errors.py:125`

```python
errors_recent(days: int=Query(default=7, ge=1, le=90), limit: int=Query(default=100, ge=1, le=500), current_user=Depends(get_current_user), service: AppErrorService=Depends(_service)) -> AppErrorsListResponse
```

Načte poslední vlastní mobilní řádky a dešifruje detail jen do odpovědního modelu.

**Vstupy, výsledek, účinky a meze:** Days 1–90 výchozí 7, limit 1–500 výchozí 100. Repository filtruje zdroje a řadí čas. AppErrorRead.model_validate oddělí odpověď od ORM; změna detail nevytváří write-back. Selhání dešifrování jedné položky není zachyceno a přeruší celou odpověď. Bez kurzoru/offsetu.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-14e8f01014d132f6"></a>
### `delete_my_errors`

**ID:** `SYMBOL-14e8f01014d132f6` · **Umístění:** `backend/routers/app_errors.py:153`

```python
delete_my_errors(request: Request, current_user=Depends(get_current_user), service: AppErrorService=Depends(_service)) -> None
```

Smaže vlastní mobilní diagnostiku a samostatně zkusí odpojit vlastníka serverových řádků.

**Vstupy, výsledek, účinky a meze:** První delete může vyhodit chybu; unlink je ve vnořeném savepointu a při chybě varuje, pak commitne mobilní výmaz. Commit je mimo catch. Počty uloží pouze do request.state; úspěch je 204 bez těla. Neodvolá souhlas a neinvaliduje cache sběrače, takže nové chyby mohou přibýt.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

## Modul `backend/schemas/app_error.py`

<a id="symbol-4c3cd428c79f4fc3"></a>
### `AppErrorDeviceContext`

**ID:** `SYMBOL-4c3cd428c79f4fc3` · **Umístění:** `backend/schemas/app_error.py:23`

```python
AppErrorDeviceContext(BaseModel)
```

Definuje šest volitelných kategorií společných celé dávce.

**Vstupy, výsledek, účinky a meze:** App version 30, platform 16, OS 60, výrobce 40, model 60 znaků; SDK 1–999. Neznámá pole ignoruje. Kategorie nejsou unikátní ID; libovolný text se však filtruje až ve službě. Null znamená nezjištěno, nikoli nulu nebo potvrzenou absenci zařízení.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-968a62dca37d2a15"></a>
### `AppErrorItem`

**ID:** `SYMBOL-968a62dca37d2a15` · **Umístění:** `backend/schemas/app_error.py:69`

```python
AppErrorItem(BaseModel)
```

Validuje tvar jednoho mobilního záznamu před servisní normalizací.

**Vstupy, výsledek, účinky a meze:** Vyžaduje čas s pásmem, source 1–24, kind 1–200, klíč 1–64. Severity error, verze/platform unknown, occurrence_count 1 jsou defaulty. Status 100–599, počet 1–10000; nepovinné code 60/method8/endpoint300/screen60/OS60/model60. Detail je dict[str,str], zatím bez délek hodnot a allowlistu klíčů. Whitespace kind může projít délkou a být odmítnut až službou.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-928aa40232490d97"></a>
### `AppErrorsBatchCreate`

**ID:** `SYMBOL-928aa40232490d97` · **Umístění:** `backend/schemas/app_error.py:97`

```python
AppErrorsBatchCreate(BaseModel)
```

Obaluje 1–200 validovaných položek a volitelný kontext zařízení.

**Vstupy, výsledek, účinky a meze:** Errors je povinný neprázdný seznam, device může chybět nebo být null kvůli starším klientům. Jediná chyba schématu uvnitř seznamu odmítá celé tělo; není totéž co servisní rejected_items.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-1cdc1dd690d2bff7"></a>
### `AppErrorsBatchResponse`

**ID:** `SYMBOL-1cdc1dd690d2bff7` · **Umístění:** `backend/schemas/app_error.py:107`

```python
AppErrorsBatchResponse(BaseModel)
```

Rozlišuje nově vložené řádky, duplicity a konkrétní odmítnuté indexy dávky.

**Vstupy, výsledek, účinky a meze:** Accepted_count a duplicate_count jsou počty řádků, nikoli součet occurrence_count. Rejected_items obsahuje index od nuly a důvod. Výchozí seznam odmítnutí je prázdný. Samotný status 201 neříká, že accepted_count je kladný.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-2882465b2a930c8f"></a>
### `AppErrorGroup`

**ID:** `SYMBOL-2882465b2a930c8f` · **Umístění:** `backend/schemas/app_error.py:113`

```python
AppErrorGroup(BaseModel)
```

Předává jednu agregovanou skupinu včetně počtu řádků a výskytů.

**Vstupy, výsledek, účinky a meze:** Count jsou řádky, events jejich výskyty; first_seen/last_seen mají pásmo. Sample_* mohou být null a pocházejí z oddělených MIN, ne z jedné události. Device_variants výchozí 0 počítá různé známé modely, nikoli osoby nebo konkrétní přístroje.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-769666edc9db854c"></a>
### `AppErrorsSummaryResponse`

**ID:** `SYMBOL-769666edc9db854c` · **Umístění:** `backend/schemas/app_error.py:134`

```python
AppErrorsSummaryResponse(BaseModel)
```

Obaluje časové okno, skupiny a celkové počty souhrnu.

**Vstupy, výsledek, účinky a meze:** Days a group_by popisují dotaz, total_rows/events celý výběr, groups jen limitované skupiny. Generated_at je čas vytvoření odpovědi s pásmem; není poslední událost ani garantovaný společný snapshot všech dotazů.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-7d140688ae9b9d7c"></a>
### `AppErrorRead`

**ID:** `SYMBOL-7d140688ae9b9d7c` · **Umístění:** `backend/schemas/app_error.py:143`

```python
AppErrorRead(BaseModel)
```

Přenáší jeden uložený řádek z ORM do oddělené odpovědi.

**Vstupy, výsledek, účinky a meze:** Obsahuje technické kategorie, fingerprint, počet a časy události/vložení. User_id ani idempotency_key do výstupu nepřidává. Detail je volitelný dict; router jej po model_validate dešifruje. From_attributes umožňuje ORM vstup, není oprávněním k jeho čtení.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-5df5808e4e94e8b9"></a>
### `AppErrorsListResponse`

**ID:** `SYMBOL-5df5808e4e94e8b9` · **Umístění:** `backend/schemas/app_error.py:170`

```python
AppErrorsListResponse(BaseModel)
```

Obaluje seznam posledních řádků a serverový čas.

**Vstupy, výsledek, účinky a meze:** Items může být prázdný; server_time je timezone-aware čas odpovědi, ne čas nejnovější chyby. Neobsahuje next cursor, total ani důkaz, že mimo limit nejsou další záznamy.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

