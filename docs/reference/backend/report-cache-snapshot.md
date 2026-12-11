# Reference datové cache, snímku metrik a interní cesty reportu

[Reference](../README.md) · [Datová cache a snímek](../../technika/report-datova-cache-a-snapshot.md) · [Disková cache](../../technika/report-cache.md)

Devět definic spojuje společná reportová data s obnovou kontextu, procesovým zámkem a denním snímkem. Důkazy výslovně odlišují původní řízení od paměťových náhrad IO, šifrování a těžkých výpočtů.

## Modul `backend/routers/export_report.py`

<a id="symbol-1f9326623eb2e0bd"></a>
### `snapshot_metrics_payload`

**ID:** `SYMBOL-1f9326623eb2e0bd` · **Umístění:** `backend/routers/export_report.py:11225`

```python
snapshot_metrics_payload(cgm, insulin, advanced: dict, days_with_data: int | None=None) -> dict
```

Vybere dostupné hotové metriky do JSONB podkladu denního reportového snímku a potlačí vybrané neplatné či nedostatečně podložené hodnoty.

**Vstupy, výsledek, účinky a meze:** Vstup cgm/insulin datové objekty, advanced dict a days_with_data=None. Vrací nový slovník bez hodnot None: osobní a standardní TIR, meze profilu, TITR/TBR/TAR, GMI/CV/mean/GRI/ADRR/TDD/TDDkg/pokrytí/metodika2. ADRR0 je sentinel a vynechá se; TDD<=0 se vynechá, ostatní známé nuly zůstávají. Původní gs.gmi_stav při méně než 10pokrytých dnech potlačí GMI; neznámé None ponechá kompatibilní chování. Čistá funkce bez IO, nemutuje zdrojové DTO; spotřebovává ji _save_report_snapshot. Pořadí a eligibility je karta CALC-REPORT-SNAPSHOT-PAYLOAD; hotová čísla znovu nepřepočítává. Původní tělo provedeno v58společných kontrolách s původním GS a Pydantic DTO, nikoli klinickou validací metrik.

**Souvislosti:** [Tok cache a uložení](../../technika/report-datova-cache-a-snapshot.md) · [Srovnání uložených metrik](../../technika/report-snimky.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).

<a id="symbol-b7162c6c135968c4"></a>
### `_save_report_snapshot`

**ID:** `SYMBOL-b7162c6c135968c4` · **Umístění:** `backend/routers/export_report.py:11278`

```python
_save_report_snapshot(db: AsyncSession, user_id: int, days: int, cgm, insulin, advanced: dict, days_with_data: int | None=None) -> None
```

Uloží vybrané metriky jako jediný snímek účtu, místního dne sestavení a délky období, při opakování nahradí metrics.

**Vstupy, výsledek, účinky a meze:** Async vstup db,user_id,days,cgm,insulin,advanced,days_with_data=None. Při méně než 2CGM čteních vrací bez encrypt/execute/commit. Jinak původní payload, encrypt_json, reportlocaltoday a PostgreSQL INSERT ON CONFLICT(user_id,generated_at,period_days) UPDATE pouze metrics; nakonec commit. Vlastní catch/retry/rollback nemá, zajišťuje volající core explicitTrue nebo interní wrapper. Nejde o archiv HTML ani uloženou verzi každého otevření. Původní helper se vykonal s výslovným RAM modelem/Table, encrypt markerem a RAM execute/commit; SQL se pouze kompilovalo. Žádné skutečné šifrování, DB nebo úložiště. Chybový průchod dokládá propagaci, následné zachycení v interním wrapperu je samostatná kontrola.

**Souvislosti:** [Tok cache a uložení](../../technika/report-datova-cache-a-snapshot.md) · [Srovnání uložených metrik](../../technika/report-snimky.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).

<a id="symbol-cfd2d744b71ec67f"></a>
### `_core_cache_dump`

**ID:** `SYMBOL-cfd2d744b71ec67f` · **Umístění:** `backend/routers/export_report.py:11343`

```python
_core_cache_dump(data: 'ReportDataResponse') -> str
```

Zabalí datový objekt reportu a jeho časový a senzorový kontext do verzovaného JSON řetězce pro sdílenou cache.

**Vstupy, výsledek, účinky a meze:** Vstup ReportDataResponse, implicitně contextvars reportzone/locale/CGMprimary/segments. Obálka v1 obsahuje tz.key, locale, primary, segmenty[startISO/endISO/source/points/expectedPerDay] a data.model_dump(mode=json). None meze segmentů zachová. Kompaktní json.dumps vrátí text; sám nešifruje ani neukládá. Chybný objekt/serializace propaguje výjimku do nadřazené writecatch. Caller build_report_data_cached jej posílá přes _cpu; kontext se do vlákna kopíruje. Původní tělo provedeno s actualDTO/contextvars, CPU adaptér asyncio.to_thread; disková vrstva má jiný důkaz.

**Souvislosti:** [Tok cache a uložení](../../technika/report-datova-cache-a-snapshot.md) · [Srovnání uložených metrik](../../technika/report-snimky.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).

<a id="symbol-3901a089ae1c74f6"></a>
### `_core_cache_parse`

**ID:** `SYMBOL-3901a089ae1c74f6` · **Umístění:** `backend/routers/export_report.py:11361`

```python
_core_cache_parse(raw: str)
```

Čistě rozparsuje obálku a ověří datový objekt reportu, aniž mění kontext volajícího.

**Vstupy, výsledek, účinky a meze:** Vstup rawJSONstr. json.loads, kontrola v!=1→None, jinak dvojice(envelope,ReportDataResponse.model_validate(envelope[data])). Chybný JSON/typ/chybějící data/DTO mohou vyvolat výjimku; vlastní catch nemá. None je nepoužitelná verze, ne prázdný platný report. Žádné DB/filesystem/contextvar zápisy, proto lze ve vlákně. Obnovení kontextu dělá apply ve volající korutině. OriginalDTO parse i chybné vstupy/nezměněný callercontext skutečně provedeny včetně asyncio.to_thread.

**Souvislosti:** [Tok cache a uložení](../../technika/report-datova-cache-a-snapshot.md) · [Srovnání uložených metrik](../../technika/report-snimky.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).

<a id="symbol-ee34a86db4e7e7f7"></a>
### `_core_cache_apply_context`

**ID:** `SYMBOL-ee34a86db4e7e7f7` · **Umístění:** `backend/routers/export_report.py:11373`

```python
_core_cache_apply_context(envelope: dict) -> None
```

Dosadí časový a CGM kontext cache do aktuální volající korutiny, aby navazující části používaly stejné podklady jako jádro.

**Vstupy, výsledek, účinky a meze:** Vstup envelope: timezone přes originalsafe_zoneinfo s Praguefallback, locale nebo cs, primary a seznam segmentů převáděný přes datetime.fromisoformat do původní _CgmSegment. Vrací None, mění 4contextvars; žádná vlastní IO/šifrování/DB/cachewrite. Musí běžet u volajícího, nikoli jen uvnitř CPU vlákna, jehož změny se nevracejí. Nevalidní segment může vyvolat chybu po předchozí změně tz/locale/primary; helper nemá atomický rollback kontextu. Caller cached wrapper chybu zachytává a přechází na přímý builder. Původní setter i chybový částečný účinek provedeny v RAM contextvars, nikoli multiworker prostředí.

**Souvislosti:** [Tok cache a uložení](../../technika/report-datova-cache-a-snapshot.md) · [Srovnání uložených metrik](../../technika/report-snimky.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).

<a id="symbol-dae403294c0d9423"></a>
### `_core_cache_load`

**ID:** `SYMBOL-dae403294c0d9423` · **Umístění:** `backend/routers/export_report.py:11398`

```python
_core_cache_load(raw: str)
```

Spojí čisté parsování a dosazení kontextu do synchronní obnovy dat reportu.

**Vstupy, výsledek, účinky a meze:** Vstup rawJSON. Deleguje parse, při None vrací None bez změny contextvars; jinak apply(envelope) a vrátí samotné DTO. Žádná vlastní cachečtecí operace ani IO, catch/retry nemá a chyby obou helperů se propagují. Produkční async cached wrapper používá oddělený parse ve vlákně a apply u calleru, tento helper je synchronní složení. Původní tělo/profilsegment/unsupportedversion skutečně ověřeny.

**Souvislosti:** [Tok cache a uložení](../../technika/report-datova-cache-a-snapshot.md) · [Srovnání uložených metrik](../../technika/report-snimky.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).

<a id="symbol-275a383800507b4a"></a>
### `_ucet_existuje`

**ID:** `SYMBOL-275a383800507b4a` · **Umístění:** `backend/routers/export_report.py:11408`

```python
_ucet_existuje(db: AsyncSession, user_id: int) -> bool
```

Těsně před zápisem datové cache ověří, zda ještě existuje řádek uživatele.

**Vstupy, výsledek, účinky a meze:** Async vstup db,user_id. Originalselect User.id/byID přes db.scalar; libovolná nenulová nebo nulová NONNone hodnota znamená True, None False. Zachytává konkrétně AttributeError→True pro kompatibilitu relace bez scalar. Ostatní DB výjimky sám nezachytává; nadřazený cached writecatch je zaloguje a vrátí vypočtený report bez cachewrite. Nejde o autentizaci ani transakční uzamčení účtu, okno mezi SELECT a zápisem zůstává. Původní dotaz kompilován na syntetickém User nosiči; odpovědi/AttributeError/RuntimeError výslovně RAM. Žádná skutečná kontrola účtu.

**Souvislosti:** [Tok cache a uložení](../../technika/report-datova-cache-a-snapshot.md) · [Srovnání uložených metrik](../../technika/report-snimky.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).

<a id="symbol-12d807abff542678"></a>
### `build_report_data_cached`

**ID:** `SYMBOL-12d807abff542678` · **Umístění:** `backend/routers/export_report.py:11422`

```python
build_report_data_cached(user, days: int, db: AsyncSession, *, request: Request | None=None, locale: str | None=None, excluded_sources=None) -> 'ReportDataResponse'
```

Sdílí výpočet základních dat reportu přes verzovanou cache a procesový zámek pro tentýž klíč, se záložním přímým sestavením při chybách cache.

**Vstupy, výsledek, účinky a meze:** Async vstup user,days,db,request=None,locale=None,excluded_sources=None. Normalizuje vynechání, před klíčem určí locale z profilu, načte revizi a okno, vytvoří data klíč a zkusí čtení. HIT: parse přes CPU, apply u calleru,vrátitDTO. Při setup/read/parse chybě v prvním try zruší cache_key a deleguje přímo build_report_data(save_snapshot=False,include_trend=False). Platný miss získá asyncio.Lock ze sharedprocessmap, pod ním zopakuje read/parse/apply; při dalším miss zavolá builder. Chyba builderu není chyboucachecatch a propaguje se. Zápis do cache je samostatný try: accountguard, dump přesCPU, write; výjimka log a hotová data se vrátí. Po úspěšné misscestě při mapě>256 odstraní ostatní odemčené klíče; HIT návraty tento úklid obcházejí. Zámek je jen v jednom procesu; agregovaná revize není hash veškerého obsahu ani atomická invalidace. Po normalizaci jsou vynechání součástí key/buildcalls. Whole original body skutečně vykonáno s explicitními RAM cíli profile/revision/window/key/read/write/core/account a actualasyncio.Lock/to_thread. Samekey2korutiny jedenbuild;differentkeys mohou běžet současně; nejde o actualdisk/encryption/wholecore/DB/HTTP/multiprocess test. Samostatné původní helpery mají přesněji vymezené důkazy.

**Souvislosti:** [Tok cache a uložení](../../technika/report-datova-cache-a-snapshot.md) · [Srovnání uložených metrik](../../technika/report-snimky.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).

<a id="symbol-e0b59d847441e317"></a>
### `get_report_data_internal`

**ID:** `SYMBOL-e0b59d847441e317` · **Umístění:** `backend/routers/export_report.py:11519`

```python
get_report_data_internal(user_id: int, days: int, db: AsyncSession, locale: str | None=None, excluded_sources=None)
```

Připojí k základním cachovaným datům reportu aktuální dlouhodobý trend, předchozí období a pokus o denní snímek pro interní HTML cestu.

**Vstupy, výsledek, účinky a meze:** Async vstup user_id,days,db,locale=None,excluded_sources=None; bez vlastní autentizace, přístup musí zajistit nadřazená tokenová cesta. Načte User scalar_one, volá build_report_data_cached(request=None), parsuje hranice z DTO, trend 12 měsíců a předchozí rozdíl s osobními cíli z advanceduser_profile nebo STDfallback. Mutuje data.advanced; tyto delegace nemají vlastní catch a chyba ukončí funkci před snapshotem. Snapshot je vtry/except, days_with_data=getattrqualitydefaultNone; chyba přidá degraded a zkusírollback, i chybu rollbacku jenloguje. Vrací stejné DTO, při cachehit stále počítá trend/diff/snapshot. Původní celé tělo se vykonalo s RAM User SELECT odpovědí a explicitními cíli cached/trend/diff/save; neproběhl skutečný trend ani zápis. Snapshothelper a cachedwrapper mají samostatné syntetické důkazy. Bez Request záměrně neposuzuje odpojení HTTPklienta.

**Souvislosti:** [Tok cache a uložení](../../technika/report-datova-cache-a-snapshot.md) · [Srovnání uložených metrik](../../technika/report-snimky.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-cache-snapshot-20261023).

