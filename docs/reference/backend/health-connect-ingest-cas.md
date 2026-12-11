# Reference: Health Connect: příjem, deduplikace a časové kontrakty

Vlastník oblasti: backend. Zdrojový přezkum 24.10.2026;26 individuálních definic. 31.10.2026 doplněna změna N19 (den bez jediné hodnoty, současný kód repozitáře, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v pozdějších nasazeních až po backend 1.56.0 (18. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)) a dvě definice modelu; celkem 28. [Modul a návaznosti](../../technika/health-connect-ingest-cas.md) · [Index reference](../README.md). Byte rozsahy jsou UTF-8 nad původním CRLF textem, koncový offset výlučný. [Vybrané izolované RAM případy](overeni-tep-cas-export.md) doplňují zdrojový přezkum;SQL a celý modul se nevykonávaly.

<a id="SYMBOL-54518f00831d5266"></a>
## `save_daily`

ID `SYMBOL-54518f00831d5266`; druh `async-function`. Zdroj `backend/routers/health_connect.py:60–117`, SHA256 `1c72dd05dd32c57a0cbd46112b55f92a8fc47af0446a36d20dc44f45868f3f75`, byte rozsah `[2287,5042)`.

```python
async def save_daily(
    data: HealthConnectDailyCreate,
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

Dekorátory: `router.post(
    "/daily",
    summary="Save daily Health Connect summary",
    description="Upsert daily HC data for the given date. Called by Flutter after HC fetch.",
    dependencies=[_CONSENT_GATE],
)`.

**Účel.** Sloučí klientský denní souhrn Health Connect do jedné identity uživatel+datum.

**Vstupy a předpoklady.** HealthConnectDailyCreate data;current_user auth;AsyncSession db;route consent THIRD_PARTY_INTEGRATIONS podle enforcement flagu.

**Výstup a návrat.** Dict status=saved a původní date string po commitu. Bez zápisu a commitu vrací `{"status": "empty", "date": …}`, když žádné z devíti polí [`HC_DAILY_METRIKY`](#SYMBOL-15925859e3954f06) nemá jinou hodnotu než null (N19, současný kód repozitáře). Obě varianty mají HTTP 200; route nemá deklarovaný response model.

**Postup a pravidla.** date_type.fromisoformat(data.date), model_dump mimo date včetně defaults/None. N19 (současný kód repozitáře): jsou-li všechna měřená pole None, vrátí status=empty; source, data_sources a časy se do podmínky nepočítají a nula je hodnota. Jinak PostgreSQL insert user/date/updated_at+payload, ON CONFLICT(user,date) update: každé nullable pole COALESCE(excluded,old), source vždy excluded.source a updated_at nový now UTC. Execute a commit.

**Vedlejší účinky.** DB upsert/commit, u prázdného dne žádný DB příkaz; žádné čtení HC na zařízení nebo request do externího provideru.

**Chyby a null.** Nevalidní date se projeví ValueError v těle ještě před kontrolou prázdného dne, nikoli vlastním schema date validátorem. DB/commit chyby propagují. Source/data_sources nemají schema length limit odpovídající DB 50/500.

**Skuteční volající.** POST /api/v1/health-connect/daily; mobil HealthConnectService.syncDailyToServer, také volaný z Garmin dashboardu. Foreground sync upload callbacky jsou také výslovně napojeny v injection.dart:581–588. Mobil od commitu `1d4fc0e2` (poprvé vydané APK 1.42.0+56, dále vydaná APK 1.44.0+58 a 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i současný kód repozitáře) den bez hodnoty neposílá; vydané APK 1.41.0+55 ano při synchronizaci dneška a přímém volání syncDailyToServer, doplňování starších dnů je vynechávalo už dříve.

**Čas a souběh.** Null nepřepíše staré pole, nula či prázdný text ano. Nelze tímto API explicitním null vymazat hodnotu. Chybějící source má default health_connect a může přepsat starý source. updated_at je čas příjmu, nikoli datum měření. Prázdný požadavek existující řádek nezmění vůbec, ani source, ne-null data_sources (i prázdný řetězec) a updated_at. Řádky se samými null uložené před N19 (změna nasazená s backendem 1.53.0) zůstávají; [výklad](../../technika/health-connect-ingest-cas.md#prazdny-den).

**Závislosti.** HealthConnectDaily;HC_DAILY_METRIKY;pg_insert/func.coalesce;HealthConnectDailyCreate;get_current_user/get_db;consent gate.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-f95a11299680a9eb"></a>
## `get_daily`

ID `SYMBOL-f95a11299680a9eb`; druh `async-function`. Zdroj `backend/routers/health_connect.py:125–154`, SHA256 `1c72dd05dd32c57a0cbd46112b55f92a8fc47af0446a36d20dc44f45868f3f75`, byte rozsah `[5175,6341)`.

```python
async def get_daily(
    date: str,
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

Dekorátory: `router.get(
    "/daily/{date}",
    response_model=HealthConnectDailyResponse,
    summary="Get HC data for a specific date",
)`.

**Účel.** Vrátí denní souhrn pro přesné datum přihlášeného uživatele.

**Vstupy a předpoklady.** Path date:str;current_user;db.

**Výstup a návrat.** HealthConnectDailyResponse nebo HTTP 404 s No HC data for this date.

**Postup a pravidla.** Parse date.fromisoformat;SELECT user_id+date,scalar_one_or_none; chybí row→404, jinak explicitně mapuje všechna denní pole a ISO updated_at.

**Vedlejší účinky.** DB SELECT a konstrukce odpovědi, bez provider volání.

**Chyby a null.** Parse/DB/response chyby mimo explicitní 404 propagují. Kód sám nedefinuje fallback pro chybný datumový text. Řádek se samými null uložený před N19 (změna nasazená s backendem 1.53.0) vrátí 200 se všemi metrikami null, nikoli 404.

**Skuteční volající.** GET /api/v1/health-connect/daily/{date}; aktivní vlastní mobilní GET caller nebyl při hledání této cesty prokázán.

**Čas a souběh.** Jde o uložený snapshot dne, ne nový fetch nebo záruku kompletního dne. Žádná horní/dolní datumová mez kromě přesné rovnosti.

**Závislosti.** HealthConnectDaily;HealthConnectDailyResponse;date_type.fromisoformat;select.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-817ce83e049f5528"></a>
## `get_daily_history`

ID `SYMBOL-817ce83e049f5528`; druh `async-function`. Zdroj `backend/routers/health_connect.py:162–200`, SHA256 `1c72dd05dd32c57a0cbd46112b55f92a8fc47af0446a36d20dc44f45868f3f75`, byte rozsah `[6470,8167)`.

```python
async def get_daily_history(
    days: int = Query(default=30, ge=1, le=365),
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

Dekorátory: `router.get(
    "/daily",
    response_model=List[HealthConnectDailyResponse],
    summary="Get HC history (last N days)",
)`.

**Účel.** Vrátí denní řádky od kalendářní dolní meze v uživatelově zóně.

**Vstupy a předpoklady.** days Query default 30, ge1, le365;current_user;db.

**Výstup a návrat.** List[HealthConnectDailyResponse], může být prázdný. Starší řádky se samými null se nefiltrují a vrací se jako položky bez hodnot.

**Postup a pravidla.** Získá resolve_user_timezone a today_prague(tz), odečte days kalendářních dní. SELECT user_id a date>=since,ORDER date DESC; explicitně mapuje pole.

**Vedlejší účinky.** DB profilový SELECT pro zónu a SELECT historie, bez commitu.

**Chyby a null.** Chyby timezone DB/config resolution a historie/response propagují; žádný per-row catch.

**Skuteční volající.** GET /api/v1/health-connect/daily; nejsou doložené nové HC klientské GET požadavky, mobilní aktivní synchronizace posílá POST.

**Čas a souběh.** Mez je včetně since a bez date<=today či LIMIT. Název last N days tedy není přesně N řádků/dní: zahrnuje hranici today-days a může zahrnout budoucí řádky. Today bere lokální zónu z resolveru, nikoli bezpodmínečně Prahu.

**Závislosti.** resolve_user_timezone;today_prague;timedelta;HealthConnectDaily/Response.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-96c02459f1a41b7c"></a>
## `save_hr_batch`

ID `SYMBOL-96c02459f1a41b7c`; druh `async-function`. Zdroj `backend/routers/health_connect.py:210–279`, SHA256 `1c72dd05dd32c57a0cbd46112b55f92a8fc47af0446a36d20dc44f45868f3f75`, byte rozsah `[8458,11381)`.

```python
async def save_hr_batch(
    data: HRBatchCreate,
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

Dekorátory: `router.post(
    "/heart-rate-batch",
    summary="Save HR timeline points from Health Connect",
    dependencies=[_CONSENT_GATE],
)`.

**Účel.** Normalizuje a deduplikuje tepovou dávku v paměti a uloží pouze dosud chybějící timestampy uživatele.

**Vstupy a předpoklady.** HRBatchCreate data s nejvýše 2000 HRPoint;current_user;db;consent gate. Pole data.date se v těle nepoužije.

**Výstup a návrat.** Dict status=saved,saved,skipped,in_batch_duplicates,in_batch_conflicts. Empty points vrací všechny počty 0 bez DB operace.

**Postup a pravidla.** Pro neprázdné points volá dedup_hr_points; konflikty loguje. Bulk pg_insert user/timestamp/HR/source,ON CONFLICT(user,timestamp) DO NOTHING,RETURNING id. saved je počet returned řádků,commit;skipped=total-saved; in-batch počty z helperu.

**Vedlejší účinky.** Paměťová normalizace, warning konfliktů, jeden bulk DB insert a commit.

**Chyby a null.** Validace bodu je před route, chyby helperu/DB/commit propagují jako celek; žádné per-item SQL savepoint/rejects. Konflikty s DB se neporovnají na jinou HR hodnotu.

**Skuteční volající.** POST /api/v1/health-connect/heart-rate-batch; mobil syncHRTimelineToServer přes HRDataPoint.toJson. Foreground sync upload callbacky jsou také výslovně napojeny v injection.dart:581–588.

**Čas a souběh.** Dedup klíč je přesný UTC okamžik, ne bucket minuty. Během dávky vítěze určuje četnost zdroje/název/index; již uložený row se při další dávce nepřepíše ani novým preferovaným zdrojem. Bez budoucí/kalendářní meze bodů nebo vztahu k data.date.

**Závislosti.** HRBatchCreate;dedup_hr_points/HRDedupStats;HealthConnectHRReading;pg_insert returning;db.commit.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-a7955b6565131ffa"></a>
## `get_hr_timeline`

ID `SYMBOL-a7955b6565131ffa`; druh `async-function`. Zdroj `backend/routers/health_connect.py:287–308`, SHA256 `1c72dd05dd32c57a0cbd46112b55f92a8fc47af0446a36d20dc44f45868f3f75`, byte rozsah `[11506,12218)`.

```python
async def get_hr_timeline(
    hours: int = Query(default=24, ge=1, le=168),
    current_user=Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
```

Dekorátory: `router.get(
    "/heart-rate",
    response_model=List[HRPointResponse],
    summary="Get HR timeline (last N hours)",
)`.

**Účel.** Vrátí uloženou tepovou časovou řadu od relativní UTC dolní meze.

**Vstupy a předpoklady.** hours Query default 24, ge1, le168;current_user;db.

**Výstup a návrat.** List[HRPointResponse] vzestupně podle timestamp, případně[].

**Postup a pravidla.** since=nowUTC-timedelta(hours). SELECT user_id a timestamp>=since,ORDER timestamp ASC;mapuje ISO time,HR a source.

**Vedlejší účinky.** DB SELECT bez commitu/provider volání.

**Chyby a null.** DB/response chyby propagují; query/auth validation před route. Neověřuje skutečné časové mezery nebo zdroj preference.

**Skuteční volající.** GET /api/v1/health-connect/heart-rate; aktivní vlastní mobilní GET caller této cesty nebyl nalezen v prohledaném synchronizačním toku.

**Čas a souběh.** Pouze spodní mez; budoucí uložené body nejsou vyloučeny. Bez page/limit, takže hours není strop počtu bodů.

**Závislosti.** datetime.nowUTC;timedelta;HealthConnectHRReading/HRPointResponse;select.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-a6280ffedd90af2e"></a>
## `HealthConnectDailyCreate`

ID `SYMBOL-a6280ffedd90af2e`; druh `class`. Zdroj `backend/schemas/health_connect.py:10–23`, SHA256 `26bacf934bc5252c976896451b20b9cc9ea832b2570735e31df777c5ffc46e5c`, byte rozsah `[248,821)`.

```python
class HealthConnectDailyCreate(FiniteFloatModel):
```

**Účel.** Vymezuje denní souhrn přijatý od mobilního HC agregátoru.

**Vstupy a předpoklady.** date povinnýstr; nullable steps,sleep total/deep/rem/light seconds,resting/avgHR,calories int;avg_spo2 float;data_sources optionalstr;source str default health_connect.

**Výstup a návrat.** Pydantic model pro save_daily.

**Postup a pravidla.** FiniteFloatModel zakáže nefinitní deklarovaný float avg_spo2. Ostatní pole jsou deklarativní bez kladných mezí, procentního rozsahu, spánkové konzistence nebo délkových limitů source/data_sources. Date zůstává text.

**Vedlejší účinky.** Validace v paměti bez provider/disk/DB akce.

**Chyby a null.** Modelové typové/finite chyby před route; samotný nesmyslný datumový text není v tomto modelu parsován. Nula, záporné int a neznámý source nemají vlastní business validator.

**Skuteční volající.** save_daily; mobil syncDailyToServer mapuje kroky,sekundy,bpm,SpO2,kalorie a CSV zdroje.

**Čas a souběh.** Souhrn je pro deklarované datum, které nemusí odpovídat dnešku. None se v aktualizačním SQL chová jako ponechat staré, ne vymazat.

**Závislosti.** FiniteFloatModel;Pydantic;HealthConnectDaily.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-22e0263e51abd1ac"></a>
## `HealthConnectDailyResponse`

ID `SYMBOL-22e0263e51abd1ac`; druh `class`. Zdroj `backend/schemas/health_connect.py:26–40`, SHA256 `26bacf934bc5252c976896451b20b9cc9ea832b2570735e31df777c5ffc46e5c`, byte rozsah `[824,1404)`.

```python
class HealthConnectDailyResponse(BaseModel):
```

**Účel.** Vymezuje uložený denní souhrn vracený GETy.

**Vstupy a předpoklady.** date:str; stejné nullable metriky jako vstup;source default health_connect;updated_at optionalstr.

**Výstup a návrat.** Pydantic response pro přesný den a historii.

**Postup a pravidla.** Pouze deklaruje pole; route mapuje ISO datum a updated_at. Neobsahuje created_at,record ID nebo status úplnosti dne.

**Vedlejší účinky.** Model/serializace v paměti.

**Chyby a null.** Obecná modelová validace, bez vlastního finite/range/date validatoru. Null neznamená skutečnou nulu nebo splněnou metodu měření.

**Skuteční volající.** get_daily a get_daily_history.

**Čas a souběh.** Updated_at označuje poslední serverový upsert;date je kalendářní label. Response neměří čerstvost a nevybírá preferovaný wearable zdroj.

**Závislosti.** BaseModel;GET route mapování;HealthConnectDaily.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-15925859e3954f06"></a>
## `HC_DAILY_METRIKY`

ID `SYMBOL-15925859e3954f06`; druh `constant`. Zdroj `backend/models/health_connect_daily.py:75–85`, SHA256 `25440343e2cfdf403b7ed416a0c537828e2dc9ccbb4ec211b837a96164746f39`, byte rozsah `[2893,3133)`.

```python
HC_DAILY_METRIKY: tuple[str, ...] = (
```

**Účel.** Jmenovitě určuje sloupce denního souhrnu Health Connect, které nesou naměřenou hodnotu. Patří ke změně N19 v současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v pozdějších nasazeních až po backend 1.56.0 (18. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)).

**Vstupy a předpoklady.** Pevná n-tice devíti názvů v tomto pořadí: steps, sleep_duration_seconds, sleep_deep_seconds, sleep_rem_seconds, sleep_light_seconds, resting_heart_rate, avg_heart_rate, avg_spo2, calories. Komentář nad konstantou (řádky 72–74) označuje data_sources, source a časová razítka za metadata.

**Výstup a návrat.** `tuple[str, ...]`; nejde o funkci.

**Postup a pravidla.** Názvy odpovídají měřeným polím HealthConnectDailyCreate i nullable sloupcům modelu HealthConnectDaily. Projektový test `test_hc_metriky_odpovidaji_schematu_2026_10_31` porovnává množinu se schématem bez date, data_sources a source; dokumentace jej nespouštěla.

**Vedlejší účinky.** Žádné; deklarace při importu modulu.

**Chyby a null.** Metrika přidaná jen do schématu by bez úpravy konstanty nebyla pro rozhodnutí o prázdném dni vidět; hlídá to pouze uvedený projektový test. Konstanta sama hodnoty neověřuje.

**Skuteční volající.** save_daily (rozhodnutí status=empty) a hc_den_ma_hodnotu (SQL podmínka).

**Čas a souběh.** Neměnná n-tice bez stavu.

**Závislosti.** Názvy atributů HealthConnectDaily.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-afbd34e7ca0ca993"></a>
## `hc_den_ma_hodnotu`

ID `SYMBOL-afbd34e7ca0ca993`; druh `function`. Zdroj `backend/models/health_connect_daily.py:88–91`, SHA256 `25440343e2cfdf403b7ed416a0c537828e2dc9ccbb4ec211b837a96164746f39`, byte rozsah `[3136,3351)`.

```python
def hc_den_ma_hodnotu():
```

**Účel.** Sestaví SQL podmínku „denní řádek Health Connect má aspoň jednu naměřenou hodnotu“ (N19, současný kód repozitáře).

**Vstupy a předpoklady.** Bez argumentů; čte HC_DAILY_METRIKY a atributy HealthConnectDaily.

**Výstup a návrat.** Při každém volání nový SQLAlchemy výraz `or_(steps IS NOT NULL, …, calories IS NOT NULL)` přes všech devět polí.

**Postup a pravidla.** Pro každé pole vytvoří `isnot(None)` a spojí je přes OR. Hodnota 0 podmínku splní, jediná vyplněná metrika stačí.

**Vedlejší účinky.** Žádné; sama dotaz neprovádí.

**Chyby a null.** Chybný název v konstantě by selhal AttributeError už při sestavení výrazu. Podmínka neověřuje věrohodnost ani úplnost dne.

**Skuteční volající.** wearable_source_registry: _days_health_connect přes _distinct_dates, _volume_health_connect přes _presence_per_date a záznam REGISTRY pro Health Connect jako coverage_daily_filter, který čte compute_wearables_coverage. Dále patient_sources_service._hc_anchor. GET endpointy této stránky, dohledový čas příjmu podle created_at, export a výběr zdroje metrik ji nepoužívají.

**Čas a souběh.** Výraz vzniká při každém dotazu, bez cache.

**Závislosti.** sqlalchemy.or_; HC_DAILY_METRIKY; HealthConnectDaily.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-7f72c7ea7db884b2"></a>
## `HRPoint`

ID `SYMBOL-7f72c7ea7db884b2`; druh `class`. Zdroj `backend/schemas/health_connect.py:44–55`, SHA256 `26bacf934bc5252c976896451b20b9cc9ea832b2570735e31df777c5ffc46e5c`, byte rozsah `[1435,2218)`.

```python
class HRPoint(BaseModel):
```

**Účel.** Vymezuje jeden timezone-aware bod tepu v dávce.

**Vstupy a předpoklady.** timestamp:AwareDatetime;heart_rate:int ge20/le300;source:str defaultempty,max 100.

**Výstup a návrat.** Pydantic HRPoint použitý v HRBatchCreate.

**Postup a pravidla.** Validuje přítomnost časového pásma a deklarované mantinely 20–300 bpm. Source není enum ani normalizovaný string;trim/None až helper.

**Vedlejší účinky.** Validace v paměti.

**Chyby a null.** Naivní timestamp/range/source délka selžou před route. Neověřuje budoucnost, vazbu na batch date nebo fyziologickou pravdivost čísla.

**Skuteční volající.** HRBatchCreate a save_hr_batch;dedup_hr_points čte atributy.

**Čas a souběh.** AwareDatetime s různými offsety se sjednotí v ensure_utc až v helperu; schema nezaokrouhluje na minutu a nemění kadenci.

**Závislosti.** Pydantic AwareDatetime/Field;dedup_hr_points;ensure_utc.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-65634608352d51fd"></a>
## `HRBatchCreate`

ID `SYMBOL-65634608352d51fd`; druh `class`. Zdroj `backend/schemas/health_connect.py:58–63`, SHA256 `26bacf934bc5252c976896451b20b9cc9ea832b2570735e31df777c5ffc46e5c`, byte rozsah `[2221,2581)`.

```python
class HRBatchCreate(BaseModel):
```

**Účel.** Obaluje omezenou dávku tepových bodů s nevyužitým datumovým labelem.

**Vstupy a předpoklady.** date:str povinný;points List[HRPoint] povinné,max_length 2000; bez min_length.

**Výstup a návrat.** Pydantic request pro save_hr_batch.

**Postup a pravidla.** Validuje délku a každý bod;date nemá vlastní parsing a route jej vůbec nečte. Prázdné points jsou platné.

**Vedlejší účinky.** Pouze validace v paměti.

**Chyby a null.** Chyba jedné položky může odmítnout celý request;nejde o per-item částečné přijetí.

**Skuteční volající.** save_hr_batch;mobil syncHRTimelineToServer posílá dnešní lokální date label a seznam points.

**Čas a souběh.** Body mohou patřit různým dnům a netestuje se shoda date/timestamp. Strop 2000 není počet po dedupu.

**Závislosti.** BaseModel/Field;HRPoint;save_hr_batch.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-83efd4e73fbd8b72"></a>
## `HRPointResponse`

ID `SYMBOL-83efd4e73fbd8b72`; druh `class`. Zdroj `backend/schemas/health_connect.py:66–69`, SHA256 `26bacf934bc5252c976896451b20b9cc9ea832b2570735e31df777c5ffc46e5c`, byte rozsah `[2584,2689)`.

```python
class HRPointResponse(BaseModel):
```

**Účel.** Vymezuje výstup jednoho uloženého bodu tepu.

**Vstupy a předpoklady.** timestamp:str,heart_rate:int;source Optional[str]=None.

**Výstup a návrat.** Pydantic response element timeline.

**Postup a pravidla.** Pouze deklaruje pole;route dodá timestamp.isoformat a HR/source z DB.

**Vedlejší účinky.** Serializace v paměti.

**Chyby a null.** Nemá vlastní aware/range validator jako vstupní HRPoint;DB či modelová nekonzistence není zde napravována.

**Skuteční volající.** get_hr_timeline.

**Čas a souběh.** Text nese offset z uloženého datetime;response nevyjadřuje pravidelnou minutovou kadenci nebo výsledek dedup konfliktu.

**Závislosti.** BaseModel;HealthConnectHRReading;get_hr_timeline.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-836d241f4e9603f4"></a>
## `DedupedHRPoint`

ID `SYMBOL-836d241f4e9603f4`; druh `class`. Zdroj `backend/utils/health_connect_dedup.py:62–67`, SHA256 `c5672bc4f93a7b4646df570496aa2606c9f97c5ef86a00bc6c5c304a5aefc1b5`, byte rozsah `[2711,2880)`.

```python
class DedupedHRPoint(NamedTuple):
```

**Účel.** Nese vybraný normalizovaný bod jedné UTC identity.

**Vstupy a předpoklady.** NamedTuple timestamp:datetime,heart_rate:int,source:str|None.

**Výstup a návrat.** Immutable tuple s pojmenovanými poli;generovaný konstruktor není další vlastní definice.

**Postup a pravidla.** Žádná vlastní validace;dedup_hr_points jej vytváří z ensure_utc/int/normalized_source.

**Vedlejší účinky.** Objekt v paměti.

**Chyby a null.** Přímá konstrukce nekontroluje timezone nebo HR meze;tyto předpoklady vytváří caller.

**Skuteční volající.** dedup_hr_points vítězné větve a save_hr_batch při tvorbě rows.

**Čas a souběh.** Jeden tuple je pro přesný datetime, nikoli explicitní minutový bucket.

**Závislosti.** typing.NamedTuple;dedup_hr_points;ensure_utc.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 11 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-ae07015071ce94b0"></a>
## `HRDedupStats`

ID `SYMBOL-ae07015071ce94b0`; druh `class`. Zdroj `backend/utils/health_connect_dedup.py:70–84`, SHA256 `c5672bc4f93a7b4646df570496aa2606c9f97c5ef86a00bc6c5c304a5aefc1b5`, byte rozsah `[2883,3390)`.

```python
class HRDedupStats(NamedTuple):
```

**Účel.** Nese rozpad událostí pouze v aktuální paměťové dávce.

**Vstupy a předpoklady.** NamedTuple total,kept,exact_duplicates,conflicts int.

**Výstup a návrat.** Immutable tuple;as_dict vrací stejná čtyři čísla.

**Postup a pravidla.** Jen field deklarace;helper naplní počty vůči vítězi každého timestampu. Nemá DB saved počet.

**Vedlejší účinky.** Objekt v paměti.

**Chyby a null.** Přímý konstruktor neověřuje součet nebo nezápornost;výrobce helper je počítá.

**Skuteční volající.** dedup_hr_points vytváří;save_hr_batch loguje a vrací duplicate/conflict komponenty.

**Čas a souběh.** Statistika neporovnává s DB,neuchovává mezi requesty a neznamená míru fyzických duplicit zařízení.

**Závislosti.** NamedTuple;HRDedupStats.as_dict.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 12 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-629b4061a72c7b29"></a>
## `HRDedupStats.as_dict`

ID `SYMBOL-629b4061a72c7b29`; druh `function`. Zdroj `backend/utils/health_connect_dedup.py:78–84`, SHA256 `c5672bc4f93a7b4646df570496aa2606c9f97c5ef86a00bc6c5c304a5aefc1b5`, byte rozsah `[3167,3390)`.

```python
def as_dict(self) -> dict[str, int]:
```

**Účel.** Převede in-batch statistiku na pojmenovaný logovací slovník.

**Vstupy a předpoklady.** self total/kept/exact_duplicates/conflicts.

**Výstup a návrat.** dict[str,int] se čtyřmi shodnými hodnotami.

**Postup a pravidla.** Vrací nový dict bez výpočtů nebo filtrování.

**Vedlejší účinky.** Pouze paměť;žádný log sama nevytváří.

**Chyby a null.** Chybný ručně sestavený tuple nepřepočítá ani nevaliduje.

**Skuteční volající.** save_hr_batch rozbalí výsledek do warning logu,jen když conflicts>0.

**Čas a souběh.** Snapshot jedné dávky,nikoli kumulativní counter.

**Závislosti.** HRDedupStats;Python dict.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 12 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-f7c9f7e22962a3d0"></a>
## `_normalized_source`

ID `SYMBOL-f7c9f7e22962a3d0`; druh `function`. Zdroj `backend/utils/health_connect_dedup.py:87–92`, SHA256 `c5672bc4f93a7b4646df570496aa2606c9f97c5ef86a00bc6c5c304a5aefc1b5`, byte rozsah `[3393,3607)`.

```python
def _normalized_source(raw: Any) -> str | None:
```

**Účel.** Sjednotí absent/blank zdroj a zachová textovou identitu pro prioritní pořadí.

**Vstupy a předpoklady.** Any raw;None nebo libovolný převoditelný objekt.

**Výstup a návrat.** None nebo str(raw).strip(),bez lower.

**Postup a pravidla.** None ihned;ostatní str/strip a prázdný→None.

**Vedlejší účinky.** Pouze text v paměti.

**Chyby a null.** Nestandardní __str__ chyba může propagovat;normalizace neověřuje zařízení nebo povolený zdroj.

**Skuteční volající.** dedup_hr_points pro každý point.source,getattr defaultNone.

**Čas a souběh.** Case a přesný text se zachovají a ovlivňují četnost i lexikografické rozlišení.

**Závislosti.** str;strip;dedup_hr_points.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 12 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-f462285091417fb5"></a>
## `dedup_hr_points`

ID `SYMBOL-f462285091417fb5`; druh `function`. Zdroj `backend/utils/health_connect_dedup.py:95–151`, SHA256 `c5672bc4f93a7b4646df570496aa2606c9f97c5ef86a00bc6c5c304a5aefc1b5`, byte rozsah `[3610,5970)`.

```python
def dedup_hr_points(points: Iterable[Any]) -> tuple[list[DedupedHRPoint], HRDedupStats]:
```

**Účel.** Vybere po jednom bodu pro každý přesný UTC timestamp a vrátí viditelný rozpad zahození uvnitř dávky.

**Vstupy a předpoklady.** Iterable objektů s timestamp/heart_rate/source;API dává validované HRPoint,helper sám není Pydantic.

**Výstup a návrat.** Chronologický list[DedupedHRPoint] a HRDedupStats.

**Postup a pravidla.** Enumeruje body,ensure_utc času,int(HR),normalized_source;počítá všechny výskyty každého neprázdného source v celé dávce. Sorted podle priority(-source_count,source text,index);první na timestamp se stane vítězem. Další se stejným HR jako vítěz exact_duplicates++,s jiným HR conflicts++. Nakonec winners sort timestamp a stats total/kept.

**Vedlejší účinky.** Paměťové seznamy/mapy a řazení;bez DB/sítě/logu.

**Chyby a null.** Naivní čas→ValueError z ensure_utc;chybějící atribut/int/převod/řazení chyby propagují. Empty input vrací[] a nulové stats. „Exact“ znamená stejný čas+HR, nikoli shodný source/celý objekt.

**Skuteční volající.** save_hr_batch před bulk SQL;helper priority a lambda jsou vlastní poddefinice.

**Čas a souběh.** Žádné floor/minutové zaokrouhlení. Při stejném source a různém HR na stejný čas vítězí původní index,tedy pořadí může výsledek změnit. Počty source zahrnují i opakované body;změna složení batch může změnit prioritu. DB existující identity řeší až route.

**Závislosti.** ensure_utc;_normalized_source;DedupedHRPoint;HRDedupStats;priority;sort callback.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 14 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-2df3e3156eb33ea1"></a>
## `dedup_hr_points.priority`

ID `SYMBOL-2df3e3156eb33ea1`; druh `function`. Zdroj `backend/utils/health_connect_dedup.py:123–127`, SHA256 `c5672bc4f93a7b4646df570496aa2606c9f97c5ef86a00bc6c5c304a5aefc1b5`, byte rozsah `[4958,5271)`.

```python
def priority(entry: tuple[int, datetime, int, str | None]) -> tuple[int, str, int]:
```

**Účel.** Vytvoří klíč pořadí kandidáta podle četnosti zdroje, názvu a původního indexu.

**Vstupy a předpoklady.** entry(idx,tsUTC,HR,source);uzávěra source_counts z právě sestavené dávky.

**Výstup a návrat.** tuple[int,str,int]=(-count,source or empty,idx).

**Postup a pravidla.** Named source získá jeho počet;None získá count=-1,tedy první složku+1 a řadí se za named zdroje. Shodné count rozliší text source a potom původní index. Čas/HR se do klíče nedávají.

**Vedlejší účinky.** Bez změny closure nebo logu;voláno sorted.

**Chyby a null.** Očekává 4prvkovou entry a mapu;chybné ruční vstupy mohou vyhodit typ/index/unpack chyby.

**Skuteční volající.** dedup_hr_points v sorted(indexed,key=priority).

**Čas a souběh.** Počty nejsou globální preference uživatele. Stejný source má index tiebreaker;nejde o plnou nezávislost na permutaci.

**Závislosti.** source_counts;sorted;lokální indexed tuple.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 11 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-350d37741a1161c8"></a>
## `dedup_hr_points.lambda#1`

ID `SYMBOL-350d37741a1161c8`; druh `callback`. Zdroj `backend/utils/health_connect_dedup.py:144–144`, SHA256 `c5672bc4f93a7b4646df570496aa2606c9f97c5ef86a00bc6c5c304a5aefc1b5`, byte rozsah `[5769,5790)`.

```python
lambda p: p.timestamp
```

**Účel.** Vrátí UTC čas vítězného bodu jako klíč konečného chronologického řazení.

**Vstupy a předpoklady.** DedupedHRPoint p z kept.values().

**Výstup a návrat.** p.timestamp datetime.

**Postup a pravidla.** Jediný přístup k atributu;vzestupné sorted podle okamžiku.

**Vedlejší účinky.** Žádný vlastní zápis nebo log.

**Chyby a null.** Chyba atributu by propagovala,ale vlastní producer dává NamedTuple se správným polem.

**Skuteční volající.** dedup_hr_points v rows=sorted(kept.values(),key=...).

**Čas a souběh.** Nečte nyní,nezaokrouhluje a nerozhoduje vítěze konfliktu;ten byl vybrán dříve.

**Závislosti.** DedupedHRPoint.timestamp;sorted;stable role sort_utc_instants.

Stabilní role: `dedup_hr_points.sort_utc_instants`, po výběru vítězů. Zdrojový význam doplňuje 11 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-539cbd7f0cefe05a"></a>
## `now_utc`

ID `SYMBOL-539cbd7f0cefe05a`; druh `function`. Zdroj `backend/utils/time_utils.py:8–10`, SHA256 `2563072e68a60a847ebbdd0f94a13a8d9bc9a014cc038505272442c01ff1287b`, byte rozsah `[145,302)`.

```python
def now_utc() -> datetime:
```

**Účel.** Vrátí aktuální systémový čas jako aware UTC.

**Vstupy a předpoklady.** Bez argumentů.

**Výstup a návrat.** datetime.now(timezone.utc).

**Postup a pravidla.** Jedno čtení systémových hodin bez vlastní korekce nebo persistence.

**Vedlejší účinky.** Pouze čtení hodin.

**Chyby a null.** Nemá vlastní catch; neprokazuje synchronizaci systémových hodin nebo monotónnost času.

**Skuteční volající.** auth_service pro refresh expiry a časové kontroly; routers.auth pro zbývající čas; meal_event_service pro nový čas kopie jídla.

**Čas a souběh.** Každé volání je samostatný wall-clock snapshot, nikoli monotonic counter.

**Závislosti.** datetime.now; timezone.utc.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 1 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-630bfdfdaab0ab4a"></a>
## `safe_zoneinfo`

ID `SYMBOL-630bfdfdaab0ab4a`; druh `function`. Zdroj `backend/utils/time_utils.py:13–26`, SHA256 `2563072e68a60a847ebbdd0f94a13a8d9bc9a014cc038505272442c01ff1287b`, byte rozsah `[305,1074)`.

```python
def safe_zoneinfo(tz_name, default: Optional[ZoneInfo] = None) -> ZoneInfo:
```

**Účel.** Převede jméno pásma na ZoneInfo a při nevalidní hodnotě zvolí fallback.

**Vstupy a předpoklady.** tz_name bez anotace; default:Optional[ZoneInfo]=None.

**Výstup a návrat.** ZoneInfo z textu nebo dodaný default či PRAGUE_TZ.

**Postup a pravidla.** Truthy input zkusí ZoneInfo(str(tz_name).strip()); jakoukoliv Exception uvnitř tohoto bloku pohltí. Jinak vrátí default, pokud není None, nebo modulovou konstantu Europe/Prague.

**Vedlejší účinky.** Bez DB nebo logu; ZoneInfo používá dostupný katalog časových pásem.

**Chyby a null.** Nevalidní jméno znamená fallback bez varování. Vrácený default se zde znovu typově neověřuje. Funkce nevrací příznak použití fallbacku.

**Skuteční volající.** resolve_user_timezone; export_report/report_html; patient_ops_service; garmin_ciq; upozorneni_korekce podle zdrojových importů a callsite hledání.

**Čas a souběh.** Nevybírá offset pro konkrétní datum a nemění vstupní záznam; vrací objekt pásma s jeho pravidly.

**Závislosti.** zoneinfo.ZoneInfo; PRAGUE_TZ; str.strip.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 3 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-7f2ba91e0c618b5d"></a>
## `resolve_user_timezone`

ID `SYMBOL-7f2ba91e0c618b5d`; druh `async-function`. Zdroj `backend/utils/time_utils.py:29–47`, SHA256 `2563072e68a60a847ebbdd0f94a13a8d9bc9a014cc038505272442c01ff1287b`, byte rozsah `[1077,2014)`.

```python
async def resolve_user_timezone(db, user_id: int) -> ZoneInfo:
```

**Účel.** Načte timezone uživatelského profilu a vrátí rozpoznané pásmo nebo fallback.

**Vstupy a předpoklady.** db, user_id; UserProfile.timezone a settings.tz importované líně uvnitř funkce.

**Výstup a návrat.** ZoneInfo přes safe_zoneinfo(profile_name,default=safe_zoneinfo(settings.tz)).

**Postup a pravidla.** SELECT UserProfile.timezone podle user_id, scalar_one_or_none, potom dvě safe_zoneinfo. Výraz pro config fallback argument se vyhodnotí i při platném profilu; výslednou prioritu má platný profil.

**Vedlejší účinky.** DB SELECT a produkční čtení config property; revize žádný config import ani hodnotu nespouštěla.

**Chyby a null.** Chyby DB, importu nebo config property propagují. Safe_zoneinfo řeší pouze samotná jména; tvrzení vždy validní není catch všech provozních selhání.

**Skuteční volající.** HC historie; Garmin/Oura sync; wearables/statistics; proactive monitory a služby; isf, sick_day, morning_strain; report export podle nalezených callsite.

**Čas a souběh.** Profil → settings.tz → Europe/Prague. Bez cache a locku; request po změně profilu může získat jiné pásmo.

**Závislosti.** SQLAlchemy select; UserProfile; zdrojový odkaz settings.tz; safe_zoneinfo.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Evidence je statická, bez spuštění této definice.

<a id="SYMBOL-175359dbd0255ea0"></a>
## `today_prague`

ID `SYMBOL-175359dbd0255ea0`; druh `function`. Zdroj `backend/utils/time_utils.py:50–62`, SHA256 `2563072e68a60a847ebbdd0f94a13a8d9bc9a014cc038505272442c01ff1287b`, byte rozsah `[2017,2814)`.

```python
def today_prague(tz: Optional[ZoneInfo] = None) -> date:
```

**Účel.** Vrátí dnešní kalendářní datum v dodaném pásmu nebo výchozí Praze.

**Vstupy a předpoklady.** Optional[ZoneInfo] tz=None.

**Výstup a návrat.** datetime.now(chosen_tz).date().

**Postup a pravidla.** Explicitní tz má přednost; pouze None zvolí PRAGUE_TZ. Název funkce proto neznamená pevnou Prahu při všech voláních.

**Vedlejší účinky.** Čtení systémových hodin a vytvoření date, bez DB.

**Chyby a null.** Chybný ručně předaný tz může způsobit propagovanou datetime chybu; zde není catch.

**Skuteční volající.** HC get_daily_history; Garmin sync; wearables; sick_day a morning_strain podle zdrojových importů.

**Čas a souběh.** Jde o kalendářní den, nikoli UTC date nebo posledních 24 hodin. Now se čte při volání samostatně od jiných časových helperů.

**Závislosti.** datetime.now; PRAGUE_TZ; ZoneInfo.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 2 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-1e0da3e5a8c52861"></a>
## `prague_date_range_to_utc`

ID `SYMBOL-1e0da3e5a8c52861`; druh `function`. Zdroj `backend/utils/time_utils.py:65–89`, SHA256 `2563072e68a60a847ebbdd0f94a13a8d9bc9a014cc038505272442c01ff1287b`, byte rozsah `[2817,4115)`.

```python
def prague_date_range_to_utc(
    start_date: date, end_date: date, tz: Optional[ZoneInfo] = None
) -> tuple[datetime, datetime]:
```

**Účel.** Sestaví UTC hraniční okamžiky lokálního datumového intervalu.

**Vstupy a předpoklady.** start_date a end_date:date; tz:Optional[ZoneInfo]=None.

**Výstup a návrat.** Tuple(startUTC,endUTC), oba aware; end je lokálních 23:59:59 převedených do UTC.

**Postup a pravidla.** Zvolí explicitní tz nebo Prahu. Vytvoří lokální datetime pro začátek 00:00:00 a konec 23:59:59 s danou ZoneInfo a převede astimezone UTC. Nemá vlastní kontrolu pořadí dat nebo neexistující či dvojznačné půlnoci.

**Vedlejší účinky.** Pouze výpočet bez DB a sítě.

**Chyby a null.** Typové, rozsahové a tz chyby propagují. End nezahrnuje mikrosekundy po 23:59:59; není to následující půlnoc.

**Skuteční volající.** oura_sync_service._resolve_patient_window; další aktivní přímý caller mimo definici v hledání nalezen nebyl.

**Čas a souběh.** Lokální kalendářní hranice mohou mít odlišný UTC offset při DST, takže interval nemusí být N×24h. Výchozí PRAGUE_TZ není dynamicky načtené settings.tz.

**Závislosti.** datetime konstruktor; astimezone; timezone.utc; PRAGUE_TZ.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 5 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-edb72d24a9b1315e"></a>
## `ensure_utc`

ID `SYMBOL-edb72d24a9b1315e`; druh `function`. Zdroj `backend/utils/time_utils.py:92–96`, SHA256 `2563072e68a60a847ebbdd0f94a13a8d9bc9a014cc038505272442c01ff1287b`, byte rozsah `[4118,4357)`.

```python
def ensure_utc(dt: datetime) -> datetime:
```

**Účel.** Odmítne datetime bez tzinfo a převede ostatní na UTC.

**Vstupy a předpoklady.** datetime dt.

**Výstup a návrat.** dt.astimezone(timezone.utc), nebo ValueError při tzinfo is None.

**Postup a pravidla.** Přímo testuje atribut tzinfo; při None vyhodí český ValueError, jinak zavolá astimezone UTC. Neparsuje řetězec.

**Vedlejší účinky.** Bez DB, sítě nebo zápisu.

**Chyby a null.** Chybný typ nebo nestandardní tzinfo mohou způsobit další propagované chyby. Nekontroluje stáří data ani jeho vztah k batch date.

**Skuteční volající.** health_connect_dedup pro každý bod; to_prague pro formátování.

**Čas a souběh.** Naivním hodinám zde UTC nepřipojuje; to se liší od helperů sensor_lifetime. Čas nezaokrouhluje.

**Závislosti.** datetime.astimezone; timezone.utc.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 21 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-83f247ec7f57eba4"></a>
## `to_prague`

ID `SYMBOL-83f247ec7f57eba4`; druh `function`. Zdroj `backend/utils/time_utils.py:99–104`, SHA256 `2563072e68a60a847ebbdd0f94a13a8d9bc9a014cc038505272442c01ff1287b`, byte rozsah `[4360,4677)`.

```python
def to_prague(dt: datetime, tz: Optional[ZoneInfo] = None) -> datetime:
```

**Účel.** Převede povinný aware čas do dodané zóny nebo Prahy.

**Vstupy a předpoklady.** datetime dt; tz:Optional[ZoneInfo]=None.

**Výstup a návrat.** ensure_utc(dt).astimezone(chosen_tz).

**Postup a pravidla.** Nejprve ensure_utc odmítne naive a sjednotí UTC, potom převede do cílového pásma. Explicitní tz má přednost před PRAGUE_TZ.

**Vedlejší účinky.** Pouze nový datetime v paměti.

**Chyby a null.** ValueError pro naive a další datetime či tz chyby propagují.

**Skuteční volající.** format_for_ha a format_for_display; další přímý aktivní vlastní backend caller v hledání nalezen nebyl.

**Čas a souběh.** Převádí stejný okamžik; nepřeznačuje lokální hodiny přes replace. Přes název Prague dovoluje jiné pásmo.

**Závislosti.** ensure_utc; PRAGUE_TZ; datetime.astimezone.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 6 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-9911e73b4d0d4321"></a>
## `format_for_ha`

ID `SYMBOL-9911e73b4d0d4321`; druh `function`. Zdroj `backend/utils/time_utils.py:107–111`, SHA256 `2563072e68a60a847ebbdd0f94a13a8d9bc9a014cc038505272442c01ff1287b`, byte rozsah `[4680,4952)`.

```python
def format_for_ha(dt: datetime, tz: Optional[ZoneInfo] = None) -> str:
```

**Účel.** Vytvoří lokální časový text pro HA-like atributy.

**Vstupy a předpoklady.** Aware datetime dt a optional tz.

**Výstup a návrat.** Str s formátem %Y-%m-%d %H:%M:%S.

**Postup a pravidla.** to_prague(dt,tz) a strftime. Výstup nenese offset, název pásma nebo zlomky sekund.

**Vedlejší účinky.** Pouze řetězec v paměti.

**Chyby a null.** Chyby ensure_utc, tz nebo strftime propagují; nejde o fail-soft parser.

**Skuteční volající.** Aktivní přímý vlastní backend caller mimo deklaraci nebyl nalezen. Název sám není důkaz použití Home Assistant integrací.

**Čas a souběh.** Lokální formát může být při DST nejednoznačný bez offsetu; nejde o canonical UTC wire timestamp.

**Závislosti.** to_prague; datetime.strftime.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 1 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.

<a id="SYMBOL-271ac479e260079e"></a>
## `format_for_display`

ID `SYMBOL-271ac479e260079e`; druh `function`. Zdroj `backend/utils/time_utils.py:114–118`, SHA256 `2563072e68a60a847ebbdd0f94a13a8d9bc9a014cc038505272442c01ff1287b`, byte rozsah `[4955,5208)`.

```python
def format_for_display(dt: datetime, tz: Optional[ZoneInfo] = None) -> str:
```

**Účel.** Vytvoří lokální text data a času pro zobrazení.

**Vstupy a předpoklady.** Aware datetime dt a optional tz.

**Výstup a návrat.** Str s formátem %d.%m.%Y %H:%M.

**Postup a pravidla.** to_prague(dt,tz) a strftime, bez offsetu, názvu pásma nebo sekund.

**Vedlejší účinky.** Pouze řetězec v paměti.

**Chyby a null.** ValueError pro naive a další datetime či tz chyby propagují.

**Skuteční volající.** main.last_meal pro timestamp_display, bez explicitní zóny pacienta; tím volí výchozí Prahu.

**Čas a souběh.** Text nenese pásmo nebo offset a zkracuje zobrazení na minuty. Není náhradou přesného timestamp_utc v téže odpovědi.

**Závislosti.** to_prague; datetime.strftime; main.last_meal.

Event role: žádná samostatná anonymní callback role; vlastní identity je původní SYMBOL ID. Zdrojový význam doplňuje 2 přiřazených [izolovaných RAM případů](overeni-tep-cas-export.md). Vazba zahrnuje přímé/navazující použití,není měřením všech větví nebo důkazem celé aplikace.
