# Reference: Export jídel, reportová schémata a audit

Vlastník oblasti: backend. Zdrojový přezkum 24.10.2026;21 individuálních definic. [Modul a návaznosti](../../technika/export-audit-kontrakty.md) · [Index reference](../README.md). Byte rozsahy jsou UTF-8 nad původním CRLF textem, koncový offset výlučný. [Vybrané izolované RAM případy](overeni-tep-cas-export.md) doplňují zdrojový přezkum;SQL a celý modul se nevykonávaly.

<a id="SYMBOL-30f3e9dfc4430bb4"></a>
## `_service`

ID `SYMBOL-30f3e9dfc4430bb4`, druh `function`. Zdroj `backend/routers/export.py:16–17`, SHA256 `8610ef996e97f159da4853ecc236493f3670208bdd56b3136274e818c9792b2e`, byte rozsah `[471,566)`.

```python
def _service(db: AsyncSession = Depends(get_db)) -> ExportService:
```

**Účel.** Sestaví requestovou ExportService se sdílenou DB session.

**Vstupy a předpoklady.** db:AsyncSession z Depends(get_db).

**Výstup a návrat.** ExportService(db).

**Postup a pravidla.** Jeden konstruktor vytvoří meal repo a audit service, jejich konstrukce jen drží session.

**Vedlejší účinky.** Nové objekty v paměti; žádný export, audit ani SELECT při samotné konstrukci.

**Chyby a null.** Konstrukční/dependency chyby propagují; feature flag se zde nekontroluje.

**Skuteční volající.** FastAPI service dependency v export_meal_events.

**Čas a souběh.** Nese stejnou request session do čtení i auditu, nikoli samostatnou transakci auditu.

**Závislosti.** get_db; ExportService.__init__.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-8cf603330b976773"></a>
## `export_meal_events`

ID `SYMBOL-8cf603330b976773`, druh `async-function`. Zdroj `backend/routers/export.py:36–77`, SHA256 `8610ef996e97f159da4853ecc236493f3670208bdd56b3136274e818c9792b2e`, byte rozsah `[1132,2701)`.

```python
async def export_meal_events(
    format: ExportFormat = Query(default=ExportFormat.json, description="Formát exportu"),
    from_dt: AwareDatetime = Query(..., alias="from", description="Začátek rozsahu (ISO 8601 s timezone)"),
    to_dt: AwareDatetime = Query(..., alias="to", description="Konec rozsahu (ISO 8601 s timezone)"),
    current_user=Depends(get_current_user),
    service: ExportService = Depends(_service),
) -> Response:
```

Dekorátory: `router.get(
    "/meal-events",
    summary="Export meal eventů",
    description=(
        "Exportuje meal eventy ve zvoleném formátu (JSON nebo CSV). "
        "Maximální rozsah je 90 dní. "
        "Vyžaduje enable_export=true v konfiguraci."
    ),
    responses={
        200: {"description": "Export soubor"},
        400: {"description": "Neplatný rozsah dat"},
        401: {"description": "Neautorizováno"},
        403: {"description": "Export není povolen (enable_export=false)"},
        422: {"description": "Validační chyba"},
    },
)`.

**Účel.** Vrátí autentizovaný meal-event export ve zvoleném JSON/CSV formátu po kontrole feature flagu a časového rozsahu.

**Vstupy a předpoklady.** Query format:ExportFormat default json; from/to:AwareDatetime; current_user; ExportService dependency. Skutečné settings.enable_export nebylo čteno.

**Výstup a návrat.** FastAPI Response s obsahem, media_type a attachment filename glucobite_export_{from.date}_{to.date}.json/csv.

**Postup a pravidla.** Nejdříve enable_export false→403 insufficient_permissions. from>=to→400; to-from>timedelta(days=90)→400 export_range_too_large. Potom await service.export_meal_events(user_id, from, to, fmt), zvolí příponu a sestaví Response.

**Vedlejší účinky.** DB čtení a audit commit přes service; vlastní route nevytváří soubor na disku nebo streaming frontu.

**Chyby a null.** Query enum/aware validace před tělem; explicitní 403/400, jiné service/serializační chyby propagují. Max 90d limit zde není ExportRequest dependency, ale ruční kontrola.

**Skuteční volající.** GET /api/v1/export/meal-events, main registrace export_router. Aktivní vlastní mobilní caller této přesné cesty při hledání nenalezen; běžná export stránka používá jinou report generate cestu.

**Čas a souběh.** Přesně 90d projde; from==to ne. Filename používá kalendářní části původních query časů, žádnou explicitní UTC normalizaci. Vytvoření Response neprokazuje dokončené stažení klientem.

**Závislosti.** ExportFormat; AwareDatetime; settings.enable_export (jen zdrojový odkaz); ExportService; AppError; Response.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-d8167a4abab128dd"></a>
## `ExportService`

ID `SYMBOL-d8167a4abab128dd`, druh `class`. Zdroj `backend/services/export_service.py:28–114`, SHA256 `ecca9cc9dc016d0ef77549eb0ca9a923e743eb770a831bf075ea91c42c27177f`, byte rozsah `[694,3949)`.

```python
class ExportService:
```

**Účel.** Zapouzdřuje načtení jedné omezené stránky meal-eventů, audit požadavku a paměťové JSON/CSV renderování.

**Vstupy a předpoklady.** AsyncSession konstruktoru; veřejná export metoda user_id, from/to datetime a fmt.

**Výstup a návrat.** Instance s db, MealEventRepository a AuditService; export vrací tuple(content str, media_type str).

**Postup a pravidla.** Nemá vlastní feature flag, rozsahový validator, streamování nebo paginaci do úplnosti. Render helpery používají uložené snapshot hodnoty, ne novou katalogovou kalkulaci.

**Vedlejší účinky.** Podle metody SELECT, audit flush+commit, logger a tvorba řetězce v paměti.

**Chyby a null.** Žádná společná fail-soft obálka nebo rollback; datové/DB/render chyby propagují.

**Skuteční volající.** routers.export._service; veřejnou metodu volá export route. Přímí ostatní own callery service nebyli nalezeni.

**Čas a souběh.** Request session se sdílí mezi repo a auditem; jeho commit předchází serializaci. Nejde o doručovací nebo immutable audit systém.

**Závislosti.** MealEventRepository; AuditService; csv/io/json; _NUTRITION_EXPORT_COLUMNS.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-f5b67185b65e18e5"></a>
## `ExportService.__init__`

ID `SYMBOL-f5b67185b65e18e5`, druh `function`. Zdroj `backend/services/export_service.py:29–32`, SHA256 `ecca9cc9dc016d0ef77549eb0ca9a923e743eb770a831bf075ea91c42c27177f`, byte rozsah `[719,867)`.

```python
def __init__(self, db: AsyncSession) -> None:
```

**Účel.** Uloží session a vytvoří pomocné služby bez I/O.

**Vstupy a předpoklady.** AsyncSession db.

**Výstup a návrat.** None; nastaví self.db, self.repo, self.audit.

**Postup a pravidla.** MealEventRepository(db) a AuditService(db), který vytvoří AuditRepository se stejnou session.

**Vedlejší účinky.** Atributy a instance v paměti; bez SELECT/flush/commit.

**Chyby a null.** Neověřuje otevřenost session, oprávnění nebo config flag.

**Skuteční volající.** routers.export._service.

**Čas a souběh.** Žádný vlastní session context manager nebo cache života instance.

**Závislosti.** MealEventRepository.__init__; AuditService.__init__.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-e2fb3206967893ca"></a>
## `ExportService.export_meal_events`

ID `SYMBOL-e2fb3206967893ca`, druh `async-function`. Zdroj `backend/services/export_service.py:34–67`, SHA256 `ecca9cc9dc016d0ef77549eb0ca9a923e743eb770a831bf075ea91c42c27177f`, byte rozsah `[873,2021)`.

```python
async def export_meal_events(
        self,
        user_id: int,
        from_dt: datetime,
        to_dt: datetime,
        fmt: ExportFormat,
    ) -> tuple[str, str]:
```

**Účel.** Načte exportní stránku, zapíše audit požadavku a zvolí JSON nebo CSV serializer.

**Vstupy a předpoklady.** int user_id; datetime from_dt/to_dt; ExportFormat fmt. Přímé volání není samo omezené 90d nebo enable_export.

**Výstup a návrat.** JSON str/application/json pro fmt==json, jinak CSV str/text/csv.

**Postup a pravidla.** Repo.list_paginated(user, page 1, page_size 10000, from, to) vrátí events a total. Zapíše audit export.downloaded s format/count=total/from/to text, commitne a loguje count=total. Až poté _to_json nebo else _to_csv.

**Vedlejší účinky.** Dva repo SELECTy(count+page), AuditService.log→flush, DB commit, info log a paměťová serializace.

**Chyby a null.** Chyby query/auditu/commitu/renderu propagují. Audit může být commitnut i když pozdější render nebo HTTP přenos selže. fmt jiný než json při přímém nekontrolovaném volání spadne do CSV větve.

**Skuteční volající.** routers.export.export_meal_events; _to_json/_to_csv jsou vnitřní cíle.

**Čas a souběh.** Jen první stránka nejvýše 10000 nesmazaných eventů, pořadí timestamp DESC. Repo filtrování obou mezí je inclusive a count může být větší než exportované events. Audit count ani název downloaded neprokazují úplnost nebo doručení.

**Závislosti.** MealEventRepository.list_paginated; AuditService.log; db.commit; ExportFormat; _to_json/_to_csv; logger.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-e6abf016e60fd9db"></a>
## `ExportService._to_json`

ID `SYMBOL-e6abf016e60fd9db`, druh `function`. Zdroj `backend/services/export_service.py:70–86`, SHA256 `ecca9cc9dc016d0ef77549eb0ca9a923e743eb770a831bf075ea91c42c27177f`, byte rozsah `[2045,2793)`.

```python
def _to_json(events) -> str:
```

Dekorátory: `staticmethod`.

**Účel.** Vytvoří čitelný JSON seznam z předaných event snapshotů.

**Vstupy a předpoklady.** Iterovatelná events s id, timestamp, meal/category/portion/note/source a případnými nutričními snapshot atributy.

**Výstup a návrat.** str json.dumps(rows, ensure_ascii=False, indent=2); empty events→[].

**Postup a pravidla.** Pro každý event mapuje 8 základních klíčů a 6 nutrition sloupců přes getattr(defaultNone). Timestamp je přímo isoformat bez explicitní změny zóny. Null snapshot znamená None→JSON null, nikoli 0. Žádný výpočet výživy nebo join katalogu.

**Vedlejší účinky.** Celý list i JSON řetězec v paměti; bez DB nebo file zápisu.

**Chyby a null.** Chybějící povinný atribut nebo JSON nepřevoditelná hodnota může propagovat chybu. Serializer nemá vlastní finite guard, redakci note nebo speciální default převod.

**Skuteční volající.** ExportService.export_meal_events pro JSON větev.

**Čas a souběh.** Pořadí je přesně dodané repo pořadí. Snapshot se nereviduje podle současné katalogové receptury; starší carrier bez nutrition atributu dá null.

**Závislosti.** json.dumps; datetime.isoformat; _NUTRITION_EXPORT_COLUMNS; getattr.

Event role: žádná samostatná callback role. Zdrojový význam doplňuje 3 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-75ec639b927eb7bd"></a>
## `ExportService._to_csv`

ID `SYMBOL-75ec639b927eb7bd`, druh `function`. Zdroj `backend/services/export_service.py:89–114`, SHA256 `ecca9cc9dc016d0ef77549eb0ca9a923e743eb770a831bf075ea91c42c27177f`, byte rozsah `[2817,3949)`.

```python
def _to_csv(events) -> str:
```

Dekorátory: `staticmethod`.

**Účel.** Vytvoří CSV se stabilním pořadím základních a přidaných nutričních sloupců.

**Vstupy a předpoklady.** Iterovatelná events stejného tvaru jako JSON helper.

**Výstup a návrat.** str z io.StringIO; empty events stále vrátí hlavičku 14 sloupců.

**Postup a pravidla.** DictWriter s 8 základními a 6 nutrition fieldnames, extrasaction ignore. Writeheader, pro event řádek:timestamp isoformat, category/note falsey→empty, nutrition None nebo absent→empty, jinak původní hodnota. Getvalue vrátí celý obsah.

**Vedlejší účinky.** Buffer a řetězec v paměti; bez souboru/DB. Quote/delimiter řeší standardní csv writer, nikoli vlastní datová transformace.

**Chyby a null.** Getter, csv nebo buffer chyby propagují. Helper nemá zvláštní sanitizaci spreadsheet formula prefixů ve volném textu; z toho se zde nevyvozuje skutečně spuštěný spreadsheet nebo incident.

**Skuteční volající.** ExportService.export_meal_events pro všechny non-json fmt hodnoty.

**Čas a souběh.** Dodané pořadí řádků se zachová. Prázdná buňka nerozlišuje null od prázdného původního textu; nutriční 0 se naproti tomu uloží jako 0.

**Závislosti.** csv.DictWriter; io.StringIO; _NUTRITION_EXPORT_COLUMNS; datetime.isoformat.

Event role: žádná samostatná callback role. Zdrojový význam doplňuje 3 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-cd041fd7d088aeab"></a>
## `UnusedSourceWithData`

ID `SYMBOL-cd041fd7d088aeab`, druh `class`. Zdroj `backend/schemas/export.py:15–31`, SHA256 `4167f08eb05b0c69f6d773490161d13f053ed6e1199f73df82f4c383b5071bf8`, byte rozsah `[912,1770)`.

```python
class UnusedSourceWithData(BaseModel):
```

**Účel.** Vymezuje jednu položku reportového preflight seznamu nepoužívaných zdrojů s daty.

**Vstupy a předpoklady.** Povinné key, label, intent str a days_with_data:int.

**Výstup a návrat.** Pydantic položka v UnusedSourcesWithDataResponse.sources.

**Postup a pravidla.** Jen deklarace polí; neověřuje registry key, intent enum nebo days>0. Filtry a názvy doplní skutečný report router.

**Vedlejší účinky.** Pouze model/serializace.

**Chyby a null.** Obecné modelové chyby; neobsahuje vlastní label fallback jako tolerantní mobilní parser.

**Skuteční volající.** export_report.get_unused_sources_with_data vytváří model z wearable registry, count_data_days a device_label; mobilní export dialog čte stejná jména polí.

**Čas a souběh.** Days_with_data je počet dní ve zvoleném report období podle callera, ne počet měření nebo důkaz současného používání zařízení.

**Závislosti.** BaseModel; UnusedSourcesWithDataResponse; wearable_source_registry v calleru.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-5e058c7a9aaf889f"></a>
## `UnusedSourcesWithDataResponse`

ID `SYMBOL-5e058c7a9aaf889f`, druh `class`. Zdroj `backend/schemas/export.py:34–37`, SHA256 `4167f08eb05b0c69f6d773490161d13f053ed6e1199f73df82f4c383b5071bf8`, byte rozsah `[1773,2061)`.

```python
class UnusedSourcesWithDataResponse(BaseModel):
```

**Účel.** Obaluje reportový preflight seznam a umožní platnou prázdnou odpověď.

**Vstupy a předpoklady.** sources:list[UnusedSourceWithData] s default_factory=list.

**Výstup a návrat.** Pydantic objekt se sources, standardně[].

**Postup a pravidla.** Bez vlastní logiky dotazování nebo rozlišení chyby od absence; empty seznam je strukturálně stejný v obou případech callera.

**Vedlejší účinky.** Pouze model v paměti.

**Chyby a null.** Validace položek může selhat; model sám nezachytává provider/DB chyby. Report route má vlastní fail-soft větve.

**Skuteční volající.** get_unused_sources_with_data v normální i error větvi; mobilní parseUnusedSourcesResponse a rozhodnutí zda ukázat dialog.

**Čas a souběh.** Prázdno neprokazuje, že žádný zdroj nemá data:caller tak může vrátit i při selhání výpočtu okna/záměrů.

**Závislosti.** BaseModel/Field; UnusedSourceWithData; export_report preflight.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-ee575e034ee926e9"></a>
## `ExportGenerateBody`

ID `SYMBOL-ee575e034ee926e9`, druh `class`. Zdroj `backend/schemas/export.py:40–97`, SHA256 `4167f08eb05b0c69f6d773490161d13f053ed6e1199f73df82f4c383b5071bf8`, byte rozsah `[2064,5492)`.

```python
class ExportGenerateBody(BaseModel):
```

**Účel.** Vymezuje volitelné report generate tělo pro jednorázové vynechání zdrojů a klientské potvrzení sdílení.

**Vstupy a předpoklady.** exclude_sources:list[str] default[]; sharing_acknowledged:bool|None defaultNone; sharing_ack_client:str|None max 32; extra ignore.

**Výstup a návrat.** Pydantic model nebo u route optional None; nejde o input meal-event download endpointu.

**Postup a pravidla.** Schema samo nevaliduje registry klíče a nemá potvrzovací validator. Caller _validate_exclude_sources odmítne neznámé klíče a normalizuje; _potvrzeni_sdileni false→422, true→servernow, None→neznámý doklad; _kdo_potvrdil uloží trim verzi jen s potvrzením.

**Vedlejší účinky.** Validace v paměti; samotný model nezaloží report token, neukládá preference ani neodesílá odkaz.

**Chyby a null.** Max32 a typové chyby před route. Neznámá pole se ignorují, což se liší od neznámých source keys kontrolovaných callerem. Klientská verze je tvrzení klienta, nikoli ověření binárního APK.

**Skuteční volající.** export_report.generate_report a tři helpery nad body; mobil buildGenerateBodyForDecision→export_page POST /export/generate.

**Čas a souběh.** False, None a True jsou tři různé větve callera. Vyloučení platí pro konkrétní report token, ne trvalou wearable preferenci. Pole nesouhlasí s dokončeným stažením/doručením.

**Závislosti.** BaseModel/Field; export_report._validate_exclude_sources/_potvrzeni_sdileni/_kdo_potvrdil; ReportToken caller context.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-8aec63c5d02f42f2"></a>
## `ExportFormat`

ID `SYMBOL-8aec63c5d02f42f2`, druh `class`. Zdroj `backend/schemas/export.py:100–102`, SHA256 `4167f08eb05b0c69f6d773490161d13f053ed6e1199f73df82f4c383b5071bf8`, byte rozsah `[5495,5559)`.

```python
class ExportFormat(str, Enum):
```

**Účel.** Vymezuje textový výběr JSON nebo CSV pro meal-event export.

**Vstupy a předpoklady.** str Enum se členy json=json a csv=csv.

**Výstup a návrat.** ExportFormat enum hodnota používaná query validací a service větví.

**Postup a pravidla.** Jen deklarace dvou hodnot; samotný enum nevytváří obsah nebo filename.

**Vedlejší účinky.** Bez I/O nebo stavu mimo enum definici.

**Chyby a null.** Neznámý query string framework odmítne; service při přímém volání jiné hodnoty vlastní enum validaci nemá.

**Skuteční volající.** router export_meal_events, ExportService.export_meal_events a nepoužitý ExportRequest.

**Čas a souběh.** Formát nevynucuje časové okno, úplnost nebo doručení; je samostatný vstup.

**Závislosti.** str; Enum; FastAPI Query; ExportService.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-51fa12ac99a0dc5d"></a>
## `ExportRequest`

ID `SYMBOL-51fa12ac99a0dc5d`, druh `class`. Zdroj `backend/schemas/export.py:105–118`, SHA256 `4167f08eb05b0c69f6d773490161d13f053ed6e1199f73df82f4c383b5071bf8`, byte rozsah `[5562,6110)`.

```python
class ExportRequest(BaseModel):
```

**Účel.** Deklaruje alternativní model meal-event exportu s aware from/to a společnou rozsahovou validací.

**Vstupy a předpoklady.** format default json; from_dt:AwareDatetime alias from; to_dt:AwareDatetime alias to; populate_by_name=True.

**Výstup a návrat.** Pydantic instance po after validate_range, nebo modelová chyba.

**Postup a pravidla.** Dovoluje aliasové i field názvy; po základní validaci volá vlastní range validator. Aktuální GET route tento model nepoužívá a kontroly provádí samostatně.

**Vedlejší účinky.** Pouze validace v paměti; bez exportu nebo audit zápisu.

**Chyby a null.** Naive datetime/enum/range validační chyby při konstrukci modelu. Není zde enable_export kontrola.

**Skuteční volající.** V aktivním vlastním backendu nebyl nalezen caller konstrukce/importu mimo deklaraci; router používá samostatné Query parametry.

**Čas a souběh.** Max 90d kontrakt této třídy nezavazuje přímou service; platí pouze při skutečné konstrukci modelu.

**Závislosti.** BaseModel/AwareDatetime; ExportFormat; model_validator; validate_range.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-700258ca80c011de"></a>
## `ExportRequest.validate_range`

ID `SYMBOL-700258ca80c011de`, druh `function`. Zdroj `backend/schemas/export.py:113–118`, SHA256 `4167f08eb05b0c69f6d773490161d13f053ed6e1199f73df82f4c383b5071bf8`, byte rozsah `[5820,6110)`.

```python
def validate_range(self) -> "ExportRequest":
```

Dekorátory: `model_validator(mode="after")`.

**Účel.** Zkontroluje vzestupný a nejvýše 90denní interval již validovaného ExportRequest.

**Vstupy a předpoklady.** self.from_dt/self.to_dt aware datetime.

**Výstup a návrat.** self při úspěchu; ValueError při from>=to nebo rozdílu>timedelta(days=90).

**Postup a pravidla.** Nejdříve kontroluje pořadí, potom délku; rovných 90d povolí. Nemění časy, zóny nebo formát.

**Vedlejší účinky.** Bez vedlejších účinků mimo modelovou validaci.

**Chyby a null.** ValueError s konkrétními texty; framework je při modelové konstrukci zabalí do ValidationError. Datetime arithmetic chyby mimo běžně validované hodnoty propagují.

**Skuteční volající.** Pydantic after model_validator ExportRequest; samostatná meal route jej nevolá.

**Čas a souběh.** Používá přímo Python datetime porovnání a odečtení, bez explicitní normalizace UTC nebo kalendářního resolveru.

**Závislosti.** timedelta; ExportRequest; model_validator(mode=after).

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-33237260cdd8b653"></a>
## `AuditService`

ID `SYMBOL-33237260cdd8b653`, druh `class`. Zdroj `backend/services/audit_service.py:8–37`, SHA256 `779f50d45917a9e01511f0599a626d465b580fe0308a131a02b30c96e491d6b5`, byte rozsah `[132,1051)`.

```python
class AuditService:
```

**Účel.** Představuje tenký delegující obal zápisu auditu pro aplikační služby.

**Vstupy a předpoklady.** Konstruktor AsyncSession; log přijímá action a nullable user/entity/old/new/IP/UA metadata.

**Výstup a návrat.** Instance s repo; log vrací None.

**Postup a pravidla.** Nemá vlastní výběr povinných akcí, maskování, retenci, autorizaci nebo transaction boundary. Log předá pole AuditRepository.create.

**Vedlejší účinky.** Audit create přes repo provede add+flush ve stejné caller session.

**Chyby a null.** Všechny repo/DB chyby propagují; neexistuje obecný fail-soft catch nebo nezávislý commit.

**Skuteční volající.** Export, glucose, meal/meal_event, insulin, sync, consent, data-subject služby a další konkrétní source callsites; některé routery používají AuditService(db).log přímo.

**Čas a souběh.** Durabilitu určuje caller commit/rollback. Existence log metody není DB-enforced immutable trail nebo důkaz, že všechny povinné akce jsou pokryty.

**Závislosti.** AuditRepository; AsyncSession; AuditLog model.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-9e9b141c24a7e29f"></a>
## `AuditService.__init__`

ID `SYMBOL-9e9b141c24a7e29f`, druh `function`. Zdroj `backend/services/audit_service.py:14–15`, SHA256 `779f50d45917a9e01511f0599a626d465b580fe0308a131a02b30c96e491d6b5`, byte rozsah `[301,386)`.

```python
def __init__(self, db: AsyncSession) -> None:
```

**Účel.** Vytvoří AuditRepository nad předanou session.

**Vstupy a předpoklady.** AsyncSession db.

**Výstup a návrat.** None; nastaví self.repo.

**Postup a pravidla.** Jeden konstruktor AuditRepository(db), který jen uloží db.

**Vedlejší účinky.** Objekt v paměti, bez dotazu/zápisu.

**Chyby a null.** Neověřuje session, uživatele nebo oprávnění; žádný vlastní catch.

**Skuteční volající.** ExportService a další AuditService callery ze source hledání.

**Čas a souběh.** Nevytváří samostatnou session, task nebo commit context.

**Závislosti.** AuditRepository.__init__.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-6b5e2d6220c9c097"></a>
## `AuditService.log`

ID `SYMBOL-6b5e2d6220c9c097`, druh `async-function`. Zdroj `backend/services/audit_service.py:17–37`, SHA256 `779f50d45917a9e01511f0599a626d465b580fe0308a131a02b30c96e491d6b5`, byte rozsah `[392,1051)`.

```python
async def log(
        self,
        action: str,
        user_id: Optional[int] = None,
        entity_type: Optional[str] = None,
        entity_id: Optional[int] = None,
        old_value: Optional[dict] = None,
        new_value: Optional[dict] = None,
        ip_address: Optional[str] = None,
        user_agent: Optional[str] = None,
    ) -> None:
```

**Účel.** Předá auditovanou událost do repo a vrátí se po flush bez vlastního commitu.

**Vstupy a předpoklady.** action:str; optional user_id/entity_type/entity_id/old_value/new_value/ip_address/user_agent.

**Výstup a návrat.** None; vrácený AuditLog z repo.create zahodí.

**Postup a pravidla.** await self.repo.create se všemi argumenty bez normalizace nebo validace action listu.

**Vedlejší účinky.** Add a flush přes repo; žádný logger v této funkci ani automatické encrypt/commit.

**Chyby a null.** Chyby DB/serializace JSON nebo typu propagují. Neshoduje action proti modelovému AUDIT_ACTIONS seznamu.

**Skuteční volající.** ExportService.export_meal_events explicitně; další named AuditService.log a self.audit.log callsites v audit-callsite evidence.

**Čas a souběh.** Caller může později rollbacknout flushnutý řádek. Ve sdílené session není izolovaný auditový snapshot.

**Závislosti.** AuditRepository.create; AsyncSession caller transaction.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-30e9b4aa7c07bfa8"></a>
## `AuditRepository`

ID `SYMBOL-30e9b4aa7c07bfa8`, druh `class`. Zdroj `backend/repositories/audit_repo.py:9–68`, SHA256 `195695b1fb0ec51b8dfeef245822d04f0a985f9d8a2de99087061d5fb089f6b4`, byte rozsah `[148,1892)`.

```python
class AuditRepository:
```

**Účel.** Zapouzdřuje SQL create a dva omezené výpisy AuditLog.

**Vstupy a předpoklady.** AsyncSession db v konstruktoru.

**Výstup a návrat.** Instance; create vrací ORM AuditLog, list metody list[AuditLog].

**Postup a pravidla.** Přímé mapování polí do modelu a jednoduché SELECTy. Nemá delete/update metodu, ale tím neprokazuje DB zákaz změn nebo centrální řízení přístupů.

**Vedlejší účinky.** Podle metody add/flush nebo SELECT, bez vlastního commitu.

**Chyby a null.** Žádný vlastní catch/rollback; DB a typové chyby propagují.

**Skuteční volající.** AuditService; auth_service má self.audit_repo; iob_parametry používá AuditRepository(db).create přímo.

**Čas a souběh.** Všechny operace jsou v caller session/transakci. User scoping závisí na zvolené metodě a argumentech, ne implicitním current_user.

**Závislosti.** AuditLog; SQLAlchemy select; AsyncSession.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-7853065d6f0a64bf"></a>
## `AuditRepository.__init__`

ID `SYMBOL-7853065d6f0a64bf`, druh `function`. Zdroj `backend/repositories/audit_repo.py:12–13`, SHA256 `195695b1fb0ec51b8dfeef245822d04f0a985f9d8a2de99087061d5fb089f6b4`, byte rozsah `[239,305)`.

```python
def __init__(self, db: AsyncSession) -> None:
```

**Účel.** Uloží DB session pro audit operace.

**Vstupy a předpoklady.** AsyncSession db.

**Výstup a návrat.** None; self.db=db.

**Postup a pravidla.** Jediné přiřazení bez I/O.

**Vedlejší účinky.** Jen stav instance.

**Chyby a null.** Nevaliduje životnost session nebo tenant oprávnění.

**Skuteční volající.** AuditService.__init__, auth_service a přímý IOB audit caller.

**Čas a souběh.** Bez otevření/uzavření transakce nebo samostatného engine.

**Závislosti.** AsyncSession.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-a43b7e8b8f381f13"></a>
## `AuditRepository.create`

ID `SYMBOL-a43b7e8b8f381f13`, druh `async-function`. Zdroj `backend/repositories/audit_repo.py:15–38`, SHA256 `195695b1fb0ec51b8dfeef245822d04f0a985f9d8a2de99087061d5fb089f6b4`, byte rozsah `[311,1049)`.

```python
async def create(
        self,
        action: str,
        user_id: Optional[int] = None,
        entity_type: Optional[str] = None,
        entity_id: Optional[int] = None,
        old_value: Optional[dict] = None,
        new_value: Optional[dict] = None,
        ip_address: Optional[str] = None,
        user_agent: Optional[str] = None,
    ) -> AuditLog:
```

**Účel.** Vytvoří audit row a flushne caller session, aniž by commitoval.

**Vstupy a předpoklady.** action a nullable user/entity/JSON snapshots/IP/UA argumenty; bez vlastních délek nebo action enum validace.

**Výstup a návrat.** Nový ORM AuditLog entry po flush.

**Postup a pravidla.** Zkonstruuje AuditLog přesně ze vstupních polí, přidá do session, await db.flush a vrátí entry. Created_at řeší model/server default.

**Vedlejší účinky.** DB INSERT v aktuální transakci; flush je operace celé session, nikoli izolovaný exportní commit.

**Chyby a null.** Chyby JSON bindu, DB constraintů nebo session propagují; bez rollback/savepoint nebo fail-soft cesty. Volné snapshoty se zde nešifrují/redigují.

**Skuteční volající.** AuditService.log; auth_service.audit_repo.create; iob_parametry přímé create.

**Čas a souběh.** Flushnuté ID/row není záruka trvalého commitu. Audit user_id je nullable a model FK používá SET NULL; metoda z argumentu nedovozuje autentizaci.

**Závislosti.** AuditLog; db.add/flush; caller commit/rollback.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-03f25a050fea39af"></a>
## `AuditRepository.list_by_entity`

ID `SYMBOL-03f25a050fea39af`, druh `async-function`. Zdroj `backend/repositories/audit_repo.py:40–55`, SHA256 `195695b1fb0ec51b8dfeef245822d04f0a985f9d8a2de99087061d5fb089f6b4`, byte rozsah `[1055,1529)`.

```python
async def list_by_entity(
        self,
        entity_type: str,
        entity_id: int,
        limit: int = 50,
    ) -> list[AuditLog]:
```

**Účel.** Načte omezený audit pro danou entitu bez dalšího uživatelského filtru.

**Vstupy a předpoklady.** entity_type:str, entity_id:int; limit:int default 50; self.db.

**Výstup a návrat.** list[AuditLog], včetně[].

**Postup a pravidla.** SELECT entity_type==arg a entity_id==arg, ORDER created_at DESC, LIMIT. Neomezuje action ani user_id.

**Vedlejší účinky.** Jedno DB čtení bez commitu.

**Chyby a null.** DB/limit/typové chyby propagují; neověřuje oprávnění callera nebo bezpečné meze limitu.

**Skuteční volající.** Aktivní vlastní type-resolved caller této metody nebyl ve hledání AuditRepository použití nalezen; je to existující interní rozhraní, ne HTTP route.

**Čas a souběh.** Bez stránkovacího cursoru nebo ID tiebreakeru při shodných created_at. Caller musí dodat případnou tenant autorizaci.

**Závislosti.** AuditLog; select; created_at.desc; limit.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.

<a id="SYMBOL-f5e67a57ba80e5f5"></a>
## `AuditRepository.list_by_user`

ID `SYMBOL-f5e67a57ba80e5f5`, druh `async-function`. Zdroj `backend/repositories/audit_repo.py:57–68`, SHA256 `195695b1fb0ec51b8dfeef245822d04f0a985f9d8a2de99087061d5fb089f6b4`, byte rozsah `[1535,1892)`.

```python
async def list_by_user(
        self,
        user_id: int,
        limit: int = 100,
    ) -> list[AuditLog]:
```

**Účel.** Načte omezený auditový výpis explicitně zadaného uživatele.

**Vstupy a předpoklady.** user_id:int; limit:int default 100; self.db.

**Výstup a návrat.** list[AuditLog], včetně[].

**Postup a pravidla.** SELECT user_id==arg, ORDER created_at DESC, LIMIT. Nemá action/entity/date filtr.

**Vedlejší účinky.** Jedno DB čtení bez commitu.

**Chyby a null.** DB/limit/typové chyby propagují; metoda neověřuje, že user_id patří autentizovanému callerovi.

**Skuteční volající.** Ve zjištěných type-resolved AuditRepository callerech nenalezen aktivní přímý caller této list metody; stejně pojmenované metody jiných repos nejsou důkazem použití.

**Čas a souběh.** Bez cursoru a ID tiebreakeru. Nullable modelový user_id znamená, že některé audit rows nejsou přiřaditelné konkrétnímu aktuálnímu user_id.

**Závislosti.** AuditLog; select; created_at.desc; limit.

Event role: žádná samostatná callback role. Evidence je statická, bez spuštění této definice nebo práce se skutečnými daty.
