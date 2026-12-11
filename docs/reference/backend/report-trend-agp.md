# Reference AGP a historických reportových oken

[Reference](../README.md) · [AGP okna](../../technika/report-agp-okna.md) · [Historická období](../../technika/report-historicka-obdobi.md)

Jedenáct definic propojuje místní kalendář, senzorový kontext, AGP a měsíční i předchozí hodnoty. Každý datový výběr má vlastní okno a dostupnost. Původní řízení a čisté výpočty se ověřovaly s výslovnými paměťovými hranicemi.

## Modul `backend/routers/export_report.py`

<a id="symbol-0a6612b42156b6fe"></a>
### `get_agp_data`

**ID:** `SYMBOL-0a6612b42156b6fe` · **Umístění:** `backend/routers/export_report.py:10677`

```python
get_agp_data(days: int=Query(default=14, ge=7, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Připraví pro mobil pouze vyplněné čtvrthodinové body AGP nad vlastním klouzavým senzorovým oknem.

**Vstupy, výsledek, účinky a meze:** Async days Query14ge7le90, current_user a db jsou endpointové závislosti. Tělo nejprve nastaví zónu účtu, vezme jedno UTC now a since=now−(days+1), aplikuje zdrojovou arbitráž pro toto okno, načte účetní senzorová CGM řazení timestampASC a půlotevřené meze. Prázdno→[]. Jinak původní _agp_body(s_mezerami=False) a PydanticAGPDataPointfloat, log počtů. Nevytváří 96nullslotů jako report, neobnovuje předchozí CGM kontext ani nemá vlastní catch/retry. Přímé původní tělo/DTO/agpbody/SQLcompile vykonány s RAModpověďmi a pevnými hodinami; Query/Depends jen metadata, žádné HTTP/autentizace/rozsahová validace v tomto testu. Starý komentář bez horní meze není aktuální dotaz: kód timestamp<now má.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-51052510697b8ad7"></a>
### `_calendar_month_windows`

**ID:** `SYMBOL-51052510697b8ad7` · **Umístění:** `backend/routers/export_report.py:10725`

```python
_calendar_month_windows(period_to: datetime, months_back: int=12, tz=None) -> list
```

Rozdělí historický trend na skutečné místní kalendářní měsíce včetně oříznutého posledního měsíce.

**Vstupy, výsledek, účinky a meze:** Vstup period_to awareinstant,months_back12,tzNone→_report_tz. Převod do místní zóny,period_to−1µs určí poslední měsíc; pro měsíce od nejstaršího vytvoří začátek1.den00:00,nextmonth00:00 a min(next,end). Vrací(startUTC,endUTC,calendarDays,year,month). Days je nezáporný rozdíl místních date, ne délkaUTC/24; částečný den nepřidá celý den. Nulový počet vrací[]; nadřazený get_historical_trend jej sám nevaliduje a při přímém 0volání indexujeprázdno. Bez IO/mutace, datetimeschyby propaguje. Původní helper ověřil přestupný únor, konec1.března, zónuTokio, rok/částečný měsíc a743/745hodinové31denní měsíce.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-283eeaf489492a01"></a>
### `_cgm_sources_for_window`

**ID:** `SYMBOL-283eeaf489492a01` · **Umístění:** `backend/routers/export_report.py:10763`

```python
_cgm_sources_for_window()
```

Dočasně nastaví senzorovou arbitráž pro jiné analytické okno a po jeho použití obnoví kontext hlavního reportu.

**Vstupy, výsledek, účinky a meze:** Async contextmanager vlastní uložené args(db,user_id,from,to),where prolog a dvojiciContextVarToken. Enter vyžádá_load_cgm_sources; běžná výjimka jenloguje a vrátíselfbez změny. Při úspěchu nastavíCGMprimary/segments,nikoliv zónu. Exit obaresetuje tokeny a vracíFalse, takže chyby těla nepohlcuje. Bez vlastního DBzápisu/cache, samotné načítání zdrojů deleguje; není to nová authhranice. Původní třída/metody vykonány s RAM providerem arbitráže; normal/error/cancel/loadfailure/nesting návrat původních hodnot ověřen.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-c88cfbf77da9b174"></a>
### `_cgm_sources_for_window.__init__`

**ID:** `SYMBOL-c88cfbf77da9b174` · **Umístění:** `backend/routers/export_report.py:10779`

```python
__init__(self, db, user_id: int, window_from: datetime, window_to: datetime, where: str)
```

Uloží parametry vlastního senzorového okna a připraví prázdný stav obnovy.

**Vstupy, výsledek, účinky a meze:** Vstup db,user_id,window_from,window_to,where. Jen uloží tupleargs/where a _tokens=None, bez IO/validace/změny kontextu. Stav vlastní konkrétní instance contextmanageru; enterjej použije k načtení zdrojů a exit k obnově. Konstruktor vykonán v51společných kontrolách.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-a88cf08664d115c5"></a>
### `_cgm_sources_for_window.__aenter__`

**ID:** `SYMBOL-a88cf08664d115c5` · **Umístění:** `backend/routers/export_report.py:10785`

```python
__aenter__(self)
```

Načte arbitráž pro zadané okno a zachová tokeny pro návrat hlavního kontextu.

**Vstupy, výsledek, účinky a meze:** Bez dalších vstupů, používá uloženéargs. Await_load_cgm_sources vrátí(primary,segments); setterTokeny zachová. Při Exception pouzelog a vrátíself se stávajícím kontextem. CancelledError jako BaseException do tohoto catch nespadá. Nemění reportovouzónu, nespouští vlastní statistiku. Původní tělo prověřeno úspěchem a explicitníRAMchybou; vlastní loadalgoritmus má starší samostatný důkaz.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-23a88ac47730a224"></a>
### `_cgm_sources_for_window.__aexit__`

**ID:** `SYMBOL-23a88ac47730a224` · **Umístění:** `backend/routers/export_report.py:10795`

```python
__aexit__(self, *exc)
```

Vrátí primární CGM a segmenty předchozího kontextu a propustí výjimku volajícího.

**Vstupy, výsledek, účinky a meze:** Přijímá standardníexcargumenty; pokud existují_tokens,resetprimary aresetsegments ve stejném taskkontextu. VracíFalse; nepřekládá RuntimeErroraniCancelledErrornaúspěch. Bez IO/retry; správné vnoření tokenů je předpoklad. Originalexit skutečně zachovalMAINpo success/error/cancel i nested INNER→outer→MAIN.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-6943c47fd6fc01d2"></a>
### `get_historical_trend`

**ID:** `SYMBOL-6943c47fd6fc01d2` · **Umístění:** `backend/routers/export_report.py:10806`

```python
get_historical_trend(user_id: int, db: AsyncSession, period_to: datetime, months_back: int=12) -> dict
```

Načte dlouhé CGM okno po dávkách, vybere zdroje mimo hlavní reportové období a předá data měsíčnímu producentovi.

**Vstupy, výsledek, účinky a meze:** Async user_id/db/period_to/months_back12. Kalendářní měsíce určují celkový rozsah. Rychlá cesta db.streamSELECT(source,value,timestamp,quality_flag), účet/nonmanual/nonmock/notcalibration/notdeleted/halfopen/ASC, partitions10000. CPU původní_trend_cgm_from_one_query vybereprimary/segments/rows. Chyba rychlé cesty vede k původní dvoudotazové cestě uvnitř ownwindowcontext. Úspěch dočasně nastaví výslednou arbitráž a vtry/finally volá_historical_trend_rows(_cgm_all=selected),finallyobnoví. Chyby collectoru a zrušení se propagují po obnově. Nezapisuje DB; stream je I/O přes předanou relaci, CPUmimo hlavníloop, bez vlastních retriespo fallback. Direct0monthsIndexError není ošetřen. Původní celé řízení/původníonequerypurehelper provedeny s RAMstreamem a markercollectorem; původnícollector má další číselné případy. Žádný půlmilionový výkonový/produkční/multiprocess test.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-4f6c96f691e2eeae"></a>
### `_historical_trend_rows`

**ID:** `SYMBOL-4f6c96f691e2eeae` · **Umístění:** `backend/routers/export_report.py:10874`

```python
_historical_trend_rows(user_id: int, db: AsyncSession, _months: list, _range_start: datetime, _range_end: datetime, *, _cgm_all: list | None=None) -> dict
```

Sestaví jednu řadu měsíčních glykemických a dávkových hodnot se standardním TIR a oddělenou dostupností GMI.

**Vstupy, výsledek, účinky a meze:** Async user_id/db/monthwindows/rangeStart/rangeEnd a _cgm_all=None. Předané sortedrows použije přímo, přiNone načteCGM účet/halfopen/sensor/ASC. Jedním dotazem načteTDD účet/notdeleted/notprime/halfopen/ASC. Bisect_left naoboumezích vydělí měsíce bez překryvu. <100CGM májenhas_dataFalse/coverage/missing;>=100původníčasovéváhy/mean sampleSDCV/STD3.9..10bands/GMI, denníTDD přesdny se záznamem, původníhypodetektor/coverage/day70helper. GMI=None při<10pokrytýchdnech;lowcoverageflag<70alehasDataTruejižod100. Round TIR/TBR/CV/TDD/GMI1,mean2. has_historical jeanyhas_data vevšechkroměposledního, nepočetměsíců. Výstup nese internationaltir_scale. Žádný catch/zápis, spoléhá na časověseřazené jižvybranéřádky a aktuálníokenníarbitráž. Originaltělo/GS/coverage/TDD/episode adaptér vykonány na umělýchřádcích; noSQLWHEREexecution aSciPy3+prebodynezasaženy.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-d5f58a6548279e34"></a>
### `_compute_prev_period_diff`

**ID:** `SYMBOL-d5f58a6548279e34` · **Umístění:** `backend/routers/export_report.py:11000`

```python
_compute_prev_period_diff(user_id: int, db: AsyncSession, period_from: datetime, days: int, tir_low: float=STD_TIR_LOW, tir_high: float=STD_TIR_HIGH) -> dict
```

Vypočítá hodnoty předchozího stejně dlouhého kalendářního období ve stejném osobním glykemickém měřítku pro pozdější odečtení rendererem.

**Vstupy, výsledek, účinky a meze:** Async user_id/db/period_from/days/tir_low3.9/tir_high10. Prevto=currentfrom,prevfrom=prague_period_start(to_local(prevto),days)DSTcalendar. Vlastní CGMcontext pro SELECT/coverage,po něm návrat hlavního. Počet<100→insufficient_data dříve nežcoverage<70→low_coverage. Jinak časověváženémean/SDCV a osobníTIR/původnípevnékumulativníTBR<3.9včetně<3.0. Scale labelinternationalpři abs(low−3.9)<.05aabs(high−10)<.05,elsepersonal. GMIonly10pokrytýchdnů;hypodetektor/TDDknownDays/halfopen/notprime. Vracípreviousvalues+meze/coverage/definition,nedeltu. Bez vlastního catch, chyby propagují;TDDqueryje ažpo CGMbranách. Originaltělo/GS/coverage/TDD/episode provedeno;přesná 69.9/70hranice má explicitcoverageprovider prowiring,ostatnícoveragepůvodní. Nejde oklinickou validaci srovnatelnosti.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-071368135e221d39"></a>
### `get_agp_data_internal`

**ID:** `SYMBOL-071368135e221d39` · **Umístění:** `backend/routers/export_report.py:11589`

```python
get_agp_data_internal(user_id: int, days: int, db: AsyncSession, *, period_from: datetime | None=None, period_to: datetime | None=None) -> list
```

Vytvoří AGP pro reportové hranice s mezerami; starší volání bez obou hranic ponechá vlastní klouzavé okno.

**Vstupy, výsledek, účinky a meze:** Async user_id/days/db,keywordperiod_from=None/period_to=None. Nejprve nastavízónu;exactjednamez→ValueError. Oběmeze→ownwindowCGMcontext a účet/sensor/halfopen/ASCquery,potérestoreCGM. Bezmezí since=UTCnow−days−1,applyownCGM a querysaktuálníhornímezí;fallbackCGMcontextneobnovuje. Emptyrows→[]. Jinak CPUbezargumentoválambda→_agp_body(readings,window,s_mezeramiTrue),96slotyNonepři nějakémplatnémslotu,jinak[]. AktuálníHTMLcallerposíláoběhranicezDTO,tedynejdeaktivněopouhélegacyokno. Noauth/noDBwrite/vlastnícatch. Původníbody+lambda+agphelper vykonány spodloženýmipaměťovýmiřádky/hodinami,SQLjenPGcompile.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

<a id="symbol-b9c56d52591211de"></a>
### `get_agp_data_internal.lambda#1`

**ID:** `SYMBOL-b9c56d52591211de` · **Umístění:** `backend/routers/export_report.py:11653`

```python
lambda
```

Předá vybraná CGM a přesné AGP okno původnímu výpočtu v režimu reportových mezer.

**Vstupy, výsledek, účinky a meze:** Bezargumentový closure nad readings/_okno_agp, volá_agp_body(...,s_mezerami=True). Vrací jehoseznam, sámnefiltruje/nepočítápercentily/neměníkontext, výjimkypropaguje doCPUcalleru. Volající `_cpu` předává kontext do vlákna. Původnícallbackskutečněvykonán přes asyncio.to_threadadaptérspůvodnímagpbody,nikoli pouze markerovýmvýstupem; aplikačníexecutor/tisk/HTMLrenderer se nověneověřoval.

**Souvislosti:** [AGP a prázdné sloty](../../technika/report-agp-okna.md) · [Měsíční a předchozí hodnoty](../../technika/report-historicka-obdobi.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-trend-agp-20261023).

