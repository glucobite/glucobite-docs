# Reference serverového routeru dohledu a obálky potravin

[Reference](../README.md) · [Interní API](../../api/dohled.md) · [Potraviny v dohledu](../../dohled/potraviny.md)

Vlastník: backend / dohled. Platnost podle [matice vydání](../../zmeny/vydani.md). Všech 22 symbolů routeru a čtyři vybrané funkce služby; ostatní funkce rozsáhlé služby nejsou touto referencí označeny za dokončené. 129 izolovaných kontrol se skutečnou FastAPI/Pydantic validací a syntetickými závislostmi.

## Modul `backend/routers/admin_dashboard.py`

<a id="symbol-478769d95f367162"></a>
### `_client_ip`

**ID:** `SYMBOL-478769d95f367162` · **Umístění:** `backend/routers/admin_dashboard.py:74`

```python
_client_ip(request: Request) -> Optional[str]
```

Odvodí krátkou adresu zdroje pro auditní zápis.

**Vstupy, výsledek, účinky a meze:** Z Request vezme první položku X-Forwarded-For, strip a nejvýše 64 znaků; není-li truthy hlavička, request.client.host[:64], bez klienta None. Nekontroluje syntaxi IP ani důvěryhodnost proxy. Hlavička s pouhými mezerami může dát prázdný text. Bez I/O; volá audit_event.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-f18f70f00d943e19"></a>
### `require_service_and_admin`

**ID:** `SYMBOL-f18f70f00d943e19` · **Umístění:** `backend/routers/admin_dashboard.py:83`

```python
require_service_and_admin(x_service_key: Optional[str]=Header(None, alias='X-Dashboard-Service-Key'), current_user=Depends(get_current_user))
```

Vyžaduje servisní klíč i uživatele s administrátorským oprávněním.

**Vstupy, výsledek, účinky a meze:** Header alias X-Dashboard-Service-Key, current_user z Depends(get_current_user), očekávaný klíč ze settings. Prázdný serverový klíč nebo neshoda compare_digest→401 unauthenticated/no-store. Bez truthy is_admin→403 admin_required/no-store; jinak vrací uživatele. FastAPI nejprve řeší vnořenou závislost uživatele, takže kontrola servisního klíče není vnější hranou před JWT resolucí. Sama neověřuje podpis/expiraci JWT ani neprovádí rotaci klíče. Používají všechny zdejší operace.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-c560b6c21a4c3115"></a>
### `overview`

**ID:** `SYMBOL-c560b6c21a4c3115` · **Umístění:** `backend/routers/admin_dashboard.py:106`

```python
overview(response: Response, db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí základní shrnutí pro první pohled dohledu.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_overview(db). GET /overview, bez query. Služba čte více provozních zdrojů a může provádět zápisovou sondu úložiště; router sám nezmění pacientské hodnoty.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-f2e9a8e8d69b0859"></a>
### `system`

**ID:** `SYMBOL-f2e9a8e8d69b0859` · **Umístění:** `backend/routers/admin_dashboard.py:116`

```python
system(response: Response, db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí souhrn stavu backendu, úložiště a příjmu dat.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_system(db). GET /system, bez query; vnitřní dílčí stavy a stáří dat nesmí být nahrazeny pouhým HTTP 200.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-f58bc417f6c0d86b"></a>
### `system_ingest_health`

**ID:** `SYMBOL-f58bc417f6c0d86b` · **Umístění:** `backend/routers/admin_dashboard.py:131`

```python
system_ingest_health(response: Response, db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí agregované zdraví příjmu po zdrojích.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_ingest_health(db). GET /system/ingest-health; pravidla připojených a čerstvých účtů určuje služba, ne HTTP wrapper.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-b7ddb86518ef85df"></a>
### `model_a_status`

**ID:** `SYMBOL-b7ddb86518ef85df` · **Umístění:** `backend/routers/admin_dashboard.py:141`

```python
model_a_status(response: Response, db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí runtime stav a původ Modelu A.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_model_a_status(db). GET /model-a/status, bez query; přítomnost výsledku neprokazuje schválení modelu pro uživatele.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-74298689bd2c9a21"></a>
### `model_a_shadow`

**ID:** `SYMBOL-74298689bd2c9a21` · **Umístění:** `backend/routers/admin_dashboard.py:151`

```python
model_a_shadow(response: Response, window: Literal['24h', '7d', '30d']='24h', db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí metriky stínové predikce vybraného účtu pro zadané okno.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_model_a_shadow(db, window). GET /model-a/shadow; window Literal24h/7d/30d, default 24h. Jiná query hodnota→422 před službou. Výběr účtu a výpočty jsou ve službě.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-2cb3efb31b0e9505"></a>
### `model_a_shadow_aggregate`

**ID:** `SYMBOL-2cb3efb31b0e9505` · **Umístění:** `backend/routers/admin_dashboard.py:162`

```python
model_a_shadow_aggregate(response: Response, window: Literal['24h', '7d', '30d']='7d', db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí skupinový souhrn stínových predikcí.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_shadow_aggregate(db, window). GET /model-a/shadow-aggregate; window 24h/7d/30d, default 7d. Jiné okno→422. O případném potlačení malé skupiny rozhoduje aktuální služba, ne název endpointu.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-cb46c5bcf6aa259e"></a>
### `models`

**ID:** `SYMBOL-cb46c5bcf6aa259e` · **Umístění:** `backend/routers/admin_dashboard.py:173`

```python
models(response: Response, db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí karty výzkumných modelů A, B a C.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_models(db). GET /models, bez query. Ověření artefaktů a původ evidence leží ve službě; handler model netrénuje ani neaktivuje.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-19abb4c0322fdb23"></a>
### `accounts_consents`

**ID:** `SYMBOL-19abb4c0322fdb23` · **Umístění:** `backend/routers/admin_dashboard.py:183`

```python
accounts_consents(response: Response, db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí souhrn účtů a doložených souhlasů.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_accounts_consents(db). GET /accounts-consents, bez query. Nejde o editor souhlasů, individuální výpis ani potvrzení úplnosti z pouhého statusu 200.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-0241b66db8330c39"></a>
### `study_summary`

**ID:** `SYMBOL-0241b66db8330c39` · **Umístění:** `backend/routers/admin_dashboard.py:193`

```python
study_summary(response: Response, db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí provozní souhrn náboru přes studijní pozvánky.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_study_summary(db). GET /study/summary, bez query. Tento handler neověřuje studijní přepínač používaný jinou cestou seznamu pozvánek. Obě operace nelze zaměňovat.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-3649831f6cd0476c"></a>
### `patients_ops`

**ID:** `SYMBOL-3649831f6cd0476c` · **Umístění:** `backend/routers/admin_dashboard.py:209`

```python
patients_ops(response: Response, db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí pseudonymní provozní stav vybraných pacientských účtů.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_patient_ops(db). GET /patients/ops, bez query. Stav obálky může být degraded i při vnitřním critical; rozhoduje smlouva dat. Z toho, že endpoint vrací provozní signály, neplyne důkaz skutečně slyšeného alarmu.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-6d38c28c8b0a124d"></a>
### `errors_top`

**ID:** `SYMBOL-6d38c28c8b0a124d` · **Umístění:** `backend/routers/admin_dashboard.py:239`

```python
errors_top(response: Response, window: Literal['7d', '30d', '60d', '90d']='7d', db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí nejčastější technické chyby aplikace v období.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_app_errors(db, window). GET /errors/top; window 7d/30d/60d/90d, default 7d. Povinné oprávnění se vztahuje i na prázdné výsledky. Agregace a limity počtu skupin patří službě.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-f008c79f204c4a40"></a>
### `foods_not_found`

**ID:** `SYMBOL-f008c79f204c4a40` · **Umístění:** `backend/routers/admin_dashboard.py:255`

```python
foods_not_found(response: Response, top: int=Query(default=20, ge=1, le=100, description='Kolik položek na druh'), _admin=Depends(require_service_and_admin))
```

Zpřístupní přehled nenalezených potravin pod administrátorskou branou.

**Vstupy, výsledek, účinky a meze:** GET /foods/not-found, top:int Query default 20 ge1 le100 a require_service_and_admin. Nezávisí na get_db. Nastaví no-store a synchronně zavolá get_foods_not_found(top); skutečný přehled může při prvním použití číst svůj soubor. HTTP parametr mimo rozsah/type→422 před službou. Handler sám výjimky nepřekládá a nevrací přímý formát provozního STATUS_API_KEY endpointu: služba přidá stavovou obálku. Volá specializovaný klient stránky Potraviny.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-312d91936d7d86d0"></a>
### `history_model_a_shadow`

**ID:** `SYMBOL-312d91936d7d86d0` · **Umístění:** `backend/routers/admin_dashboard.py:274`

```python
history_model_a_shadow(response: Response, window: Literal['7d', '30d', '60d', '90d']='7d', bucket: Literal['day']='day', db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí denní řadu stínových metrik vybraného účtu.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_history_model_a_shadow(db, window, bucket). GET /history/model-a-shadow; window 7d/30d/60d/90d default 7d, bucket pouze day defaultday. Každá neplatná Literal hodnota→422.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-242c220bf08786fa"></a>
### `history_ingest`

**ID:** `SYMBOL-242c220bf08786fa` · **Umístění:** `backend/routers/admin_dashboard.py:286`

```python
history_ingest(response: Response, window: Literal['7d', '30d', '60d', '90d']='7d', db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí denní tok přijatých dat po zdrojích.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_history_ingest(db, window). GET /history/ingest; window 7d/30d/60d/90d default 7d. Služba určuje, jaký čas a které záznamy jednotlivých zdrojů počítá.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-1439527ae800b486"></a>
### `history_accounts`

**ID:** `SYMBOL-1439527ae800b486` · **Umístění:** `backend/routers/admin_dashboard.py:297`

```python
history_accounts(response: Response, window: Literal['7d', '30d', '60d', '90d']='30d', db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí rekonstruovanou řadu počtů účtů a souhlasů.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_history_accounts(db, window). GET /history/accounts; window 7d/30d/60d/90d default 30d. Výsledek je současnou rekonstrukcí, nikoli neměnným auditním záznamem historického stavu.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-dab983f63edc2f1e"></a>
### `history_model_a_shadow_aggregate`

**ID:** `SYMBOL-dab983f63edc2f1e` · **Umístění:** `backend/routers/admin_dashboard.py:311`

```python
history_model_a_shadow_aggregate(response: Response, window: Literal['7d', '30d', '60d', '90d']='7d', bucket: Literal['day']='day', db: AsyncSession=Depends(get_db), _admin=Depends(require_service_and_admin))
```

Vrátí denní skupinové metriky stínových predikcí.

**Vstupy, výsledek, účinky a meze:** FastAPI před vstupem řeší get_db a require_service_and_admin. Handler nastaví Cache-Control:no-store, zavolá uvedenou async službu a vrátí její výsledek beze změny. Nemá vlastní catch, cache, stránkování, retry ani kontrolu úplného datového schématu; výjimka služby propaguje. Přímé volání Python funkce samo nevykoná FastAPI Depends. Deleguje na get_history_shadow_aggregate(db, window, bucket). GET /history/model-a-shadow-aggregate; window 7d/30d/60d/90d default 7d, bucket jen day. Časové kotvy a statistiky mohou být jiné než v jednouživatelské historii; stejné slovo historie je nesjednocuje.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-20872299c84ad74a"></a>
### `AuditEventIn`

**ID:** `SYMBOL-20872299c84ad74a` · **Umístění:** `backend/routers/admin_dashboard.py:322`

```python
AuditEventIn(BaseModel)
```

Vymezuje dovolené vstupy zápisu návštěvy dohledu.

**Vstupy, výsledek, účinky a meze:** Pydantic BaseModel s extra=forbid: action:str, section:str a occurred_at:str|None výchozíNone. Validátory omezují první dvě pole pevnými seznamy. occurred_at nemá ISO validaci, délkový limit ani časovou účinnost v handleru. Nadbytečné user_id, hodnoty nebo jiná pole se odmítnou. Při HTTP chybě validace FastAPI vrací 422; přímá konstrukce ValidationError. Používá audit_event.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-86eaf7247b82edfd"></a>
### `AuditEventIn._v_action`

**ID:** `SYMBOL-86eaf7247b82edfd` · **Umístění:** `backend/routers/admin_dashboard.py:334`

```python
_v_action(cls, v: str) -> str
```

Pustí do auditu pouze jednu z pěti pojmenovaných akcí dohledu.

**Vstupy, výsledek, účinky a meze:** Field validator vrátí beze změny přesný text admin_dashboard.login/login_failed/logout/view/access_denied. Jiný text→ValueError action not allowed, Pydantic jej zahrne do ValidationError. Neodstraňuje whitespace ani nemění velikost písmen, bez I/O.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-709637529682f27c"></a>
### `AuditEventIn._v_section`

**ID:** `SYMBOL-709637529682f27c` · **Umístění:** `backend/routers/admin_dashboard.py:341`

```python
_v_section(cls, v: str) -> str
```

Omezí audit na devět podporovaných sekcí.

**Vstupy, výsledek, účinky a meze:** Povolí overview,system,models,model_a,shadow,accounts_consents,errors,patients,foods. Jinak ValueError section not allowed. Study zde není povoleno; klient naopak study obsahuje a errors ne. Přesná shoda bez normalizace, bez I/O.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-033322fc24e1fdb2"></a>
### `audit_event`

**ID:** `SYMBOL-033322fc24e1fdb2` · **Umístění:** `backend/routers/admin_dashboard.py:348`

```python
audit_event(payload: AuditEventIn, request: Request, db: AsyncSession=Depends(get_db), current_user=Depends(require_service_and_admin))
```

Zapíše povolenou událost správce a potvrdí dokončený commit.

**Vstupy, výsledek, účinky a meze:** POST /audit-events: payload, Request, DB a správce z dvojí brány. User-agent zkrátí na 200 znaků, IP určí _client_ip; AuditService.log dostane akci, ID správce, entity_type admin_dashboard_section, entity_id/old_value None a new_value jen section. occurred_at ignoruje. Logování se provede před try, pak commit; chyba commitu→rollback a503 source_unavailable/no-store. Selhání logování nebo samotného rollbacku tato větev nepřemapuje. Úspěch 204 bez těla/no-store. Bez idempotency key, opakování může vytvořit další událost.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

## Modul `backend/services/admin_dashboard_service.py`

<a id="symbol-0b1ebede54e5befa"></a>
### `_utcnow`

**ID:** `SYMBOL-0b1ebede54e5befa` · **Umístění:** `backend/services/admin_dashboard_service.py:320`

```python
_utcnow() -> datetime
```

Dodá současný UTC čas pro obálky a časová pravidla služby.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrací datetime.now(timezone.utc), tedy aware čas. Bez DB a souborů; volají build_envelope a další souhrny. Hodiny jsou nezávislé na časovém pásmu prohlížeče. V izolaci nahrazen pouze poskytovatel času.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-a43c69202bcf55a5"></a>
### `_iso`

**ID:** `SYMBOL-a43c69202bcf55a5` · **Umístění:** `backend/services/admin_dashboard_service.py:324`

```python
_iso(dt: Optional[datetime]) -> Optional[str]
```

Převede volitelný datetime do jednotného UTC textu.

**Vstupy, výsledek, účinky a meze:** None→None. Naivní datetime označí UTC bez posunu, aware převede přes astimezone UTC a isoformat, tedy s +00:00. Nevaliduje libovolný text. Bez I/O, volají obálky a ostatní časová pole. Naivní vstup je předpokládán jako UTC, nikoli místní čas.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-9f94ff8069ad2cae"></a>
### `build_envelope`

**ID:** `SYMBOL-9f94ff8069ad2cae` · **Umístění:** `backend/services/admin_dashboard_service.py:340`

```python
build_envelope(data: Any, *, state: str, source_kind: str, freshness: str, as_of: Optional[datetime]=None) -> dict
```

Zabalí výsledek služby do společné datové obálky dohledu.

**Vstupy, výsledek, účinky a meze:** Přijímá libovolné data a explicitní state/source_kind/freshness, volitelné as_of. generated_at je _utcnow; as_of podle vstupu nebo tentýž nynější čas. Přidá SCHEMA_VERSION, časy přes _iso a původní data objekt bez kopie. Nevaliduje stav, povolená pole, soukromí ani numerické hodnoty. Bez I/O. Volají serverové souhrny, klient následně kontroluje obálku samostatně.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).

<a id="symbol-979cd10a0f2b4607"></a>
### `get_foods_not_found`

**ID:** `SYMBOL-979cd10a0f2b4607` · **Umístění:** `backend/services/admin_dashboard_service.py:2775`

```python
get_foods_not_found(top: int=20) -> dict
```

Přidá stavovou obálku k přehledu nenalezených potravin pro dohled.

**Vstupy, výsledek, účinky a meze:** top default 20; líný import nenalezeno_prehled, _utcnow a max(1,min(int(top),100)) ještě před try. Při přímém volání připouští převod textu, bool a ořez float; neplatný převod či import může propagovat. V try volá přehled s top. Uniklá Exception→log exception a unknown/dataNone/freshnessunknown s runtime zdrojem. Úspěch včetně prázdna→ok/fresh s časem sestavení obálky. Nezávisí na DB, ale přehled má vlastní souborovou/paměťovou evidenci. Vnitřně potlačená chyba čtení přehledu se sem jako výjimka nedostane, takže může vzniknout ok nad prázdným či částečným stavem. Neprovádí poplach, změnu katalogu ani vlastní filtr osobních údajů.

**Souvislosti:** [Význam operací](../../api/dohled.md), [API klient](../../technika/dohled-api-klient.md), [provozní metrika potravin](../../provoz/potraviny-nenalezeno.md).
