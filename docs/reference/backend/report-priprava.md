# Příprava, fronta a veřejné odpovědi reportu — reference

[Reference](../README.md) · [Průchod reportu](../../technika/report-priprava.md)

19 vybraných definic včetně dvou lokálních pomocníků. Původní koordinace má 125 izolovaných Python kontrol s lokálním ASGI a dalších 31 kontrol původního polling JavaScriptu ve VM. Medicínský datový builder a těžký renderer jsou výslovné nosiče, nikoli zde znovu ověřená matematika.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/routers/report_html.py`

<a id="symbol-300367151a4297ba"></a>
### `_build_report_artifact`

**ID:** `SYMBOL-300367151a4297ba` · **Umístění:** `backend/routers/report_html.py:967`

```python
_build_report_artifact(rt: ReportToken, locale: str, db: AsyncSession, job: 'report_jobs.ReportJob | None'=None) -> str
```

Zkoordinuje data, AGP, odhad ISF, historii a vykreslení jednoho HTML artefaktu.

**Vstupy, výsledek, účinky a meze:** Přijímá tokenový záznam, jazyk, DB a volitelný job. Data získá pro vlastníka/období včetně excluded_sources; AGP dostane stejné period_from/period_to parsované jako ISO. Odhad ISF k period_to běží v begin_nested a při slovníkovém advanced se vloží převedený isf_odhad; běžná chyba se loguje a původní advanced zůstává. Historie načte posledních 12 ReportSnapshot stejného vlastníka a počtu dní, pořadí od nejnovějšího obrátí do vzestupného. Filtr historie nemá jazyk/excluded_sources. Chyba tohoto dotazu se loguje a sekce dostane prázdný seznam. Přes run_cpu zavolá _build_html s tokenově nezávislými placeholdery a locale. Neověřuje zde token a sám nepersistuje HTML; upstream datový builder může ukládat snapshot. Datový/AGP/HTML výpočet jsou v tomto testu nosiče, původní koordinátor a SQL skutečné.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-27fec1c84805ab05"></a>
### `_build_report_artifact._phase`

**ID:** `SYMBOL-27fec1c84805ab05` · **Umístění:** `backend/routers/report_html.py:973`

```python
_phase(name: str) -> None
```

Předá jméno právě zahajované fáze reportovému jobu.

**Vstupy, výsledek, účinky a meze:** Lokální uzávěr nad volitelným job. Při job is not None volá set_phase, jinak nic. Builder hlásí data, agp, history a render; store nastavuje až cache koordinátor. Neměří přesné procento dokončené práce a nezachytává výjimku samotného jobu. Význam pořadí a odhadu spravuje report_jobs.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-082aed2d0d74561b"></a>
### `_lookup_cached_report`

**ID:** `SYMBOL-082aed2d0d74561b` · **Umístění:** `backend/routers/report_html.py:1047`

```python
_lookup_cached_report(rt: ReportToken, locale: str, db: AsyncSession, *, purge: bool=True, log_miss: bool=True) -> tuple[str, str, str | None]
```

Spočítá současnou identitu reportu a zkusí přečíst jeho artefakt.

**Vstupy, výsledek, účinky a meze:** Ve výchozím režimu nejprve přes asyncio.to_thread spustí purge. Pak spočítá revizi dat, místní den okna a cache_key pro účet/období/jazyk/excluded_sources. Čte cache. Nález zaznamená diagnostickou revizi, nenález volitelně zaloguje podle log_miss. Vrací trojici klíč, revize, text nebo None. Volba purge=False a log_miss=False používá status polling. Žádný render ani samostatná validace tokenu; výjimky závislostí se šíří. Prázdný řetězec je formálně nález, protože se porovnává s None.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-efb161e3805ce4de"></a>
### `_get_or_build_report_artifact`

**ID:** `SYMBOL-efb161e3805ce4de` · **Umístění:** `backend/routers/report_html.py:1082`

```python
_get_or_build_report_artifact(rt: ReportToken, locale: str, db: AsyncSession) -> tuple[str, str]
```

Vrátí existující HTML nebo sloučí současné sestavení stejného cache klíče.

**Vstupy, výsledek, účinky a meze:** První nález vrátí text/HIT. Při miss získá asyncio.Lock v procesové mapě podle klíče a uvnitř znovu čte cache, aby práce jiného požadavku nebyla zbytečně opakována. Další miss rezervuje render_slot, sestaví artefakt a SQL znovu kontroluje ID/vlastníka/expiraci/odvolání tokenu. Druhá kontrola podmiňuje pouze zápis cache a diagnostické revize. Artefakt/MISS se vrací i při mezitím neplatném tokenu (FIND09). Po cold cestě při více než 1024 zámcích maže neaktivní jiné zámky až k 768, pokud je dost vhodných. Časné HIT návraty úklid neprovádějí. Zámky nejsou distribuované. Původní koordinátor prokázal dvě současné korutiny se stejným klíčem a jediným sestavením; celý render a produkční víceprocesový souběh neprovedeny.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-906b8c8222356ed4"></a>
### `_note_prepare_error`

**ID:** `SYMBOL-906b8c8222356ed4` · **Umístění:** `backend/routers/report_html.py:1142`

```python
_note_prepare_error(cache_key: str, reason: str) -> None
```

Uloží jednorázový důvod neúspěšné přípravy pro další načtení.

**Vstupy, výsledek, účinky a meze:** Mutuje procesovou mapu cache_key → reason. Pokud má před zápisem více než 256 položek, celou ji vymaže; při přesných 256 ještě může vzniknout položka 257. Nepoužívá TTL a nezapisuje na disk. Volající ukládá busy/timeout/failed; helper sám hodnoty nevaliduje. Status i hlavní HTML cestou se hodnota čte destruktivně přes pop, proto ji neuvidí nutně všichni souběžní příjemci.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-9b7ac9293ae20c49"></a>
### `_prepare_report_in_background`

**ID:** `SYMBOL-9b7ac9293ae20c49` · **Umístění:** `backend/routers/report_html.py:1149`

```python
_prepare_report_in_background(token_id: int, locale: str, cache_key: str) -> None
```

Provede pokus o přípravu mimo původní HTTP požadavek s vlastní DB session.

**Vstupy, výsledek, účinky a meze:** Lazy otevře AsyncSessionLocal uvnitř public_report_timeout. Načte ReportToken podle interního ID a odmítne chybějící, odvolaný, bez expirace nebo již prošlý záznam. Neověřuje bearer hash, protože ID předává dříve ověřený handler. _get_or_build_report_artifact může zkusit nejvýše třikrát; pouze ReportBusyError se opakuje s třísekundovou prodlevou mezi pokusy. Úspěch ihned končí, poslední busy uloží busy. Timeout uloží timeout, ostatní běžné chyby failed; CancelledError se znovu vyvolá bez markeru. Marker se zapisuje pod předaný cache_key, kdežto vnitřní builder identitu znovu počítá. Skutečná prodleva byla ve fixture zkrácena, počet pokusů zůstal původní.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-8ee8e4d18e79dc48"></a>
### `_schedule_report_build`

**ID:** `SYMBOL-8ee8e4d18e79dc48` · **Umístění:** `backend/routers/report_html.py:1201`

```python
_schedule_report_build(token_id: int, locale: str, cache_key: str) -> bool
```

Založí přípravnou úlohu nebo připojí další token k již běžícímu klíči.

**Vstupy, výsledek, účinky a meze:** Při existující nedokončené úloze aktualizuje token_id → cache_key a vrátí False bez nové práce. Jinak spočítá běžící úlohy; při čtyřech nebo chybějící běžící event loop vrátí False. Povoleno vytvoří task původního background helperu, uloží jej do mapy klíčů, uloží tokenové mapování a callback, vrátí True. False tedy neznamená jednotně selhání; může znamenat deduplikaci nebo odklad kapacity. Hlídá se jen počet procesových přípravných úloh, vlastní CPU kapacitu spravuje render_slot. U sdíleného klíče callback neodstraňuje pozdější aliasy jiných tokenů (FIND607).

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-3bad79f03c5915c6"></a>
### `_schedule_report_build._cleanup`

**ID:** `SYMBOL-3bad79f03c5915c6` · **Umístění:** `backend/routers/report_html.py:1228`

```python
_cleanup(done: asyncio.Task, key: str=cache_key, tid: int=token_id) -> None
```

Po dokončení úlohy odstraní její procesové záznamy, pokud nebyly nahrazeny.

**Vstupy, výsledek, účinky a meze:** Uzávěr zachycuje cache_key a token_id původního zakladatele. Mapu úloh maže jen pokud je v ní právě dokončený objekt; tokenové mapování jen pokud stále ukazuje na původní klíč. Tím neodstraní novější úlohu nebo přesměrovaný token. Aliasové mapování jiných tokenů přidaných deduplikací neprochází, může zůstat. Nečte výjimku task.result a nemá diskové účinky. Skutečný callback byl vykonán s původním i nahrazeným záznamem.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-f6f8364b0faf0c00"></a>
### `_running_prepare_task`

**ID:** `SYMBOL-f6f8364b0faf0c00` · **Umístění:** `backend/routers/report_html.py:1239`

```python
_running_prepare_task(token_id: int) -> asyncio.Task | None
```

Zjistí, zda poslední klíč tokenu stále označuje běžící přípravnou úlohu.

**Vstupy, výsledek, účinky a meze:** Dva lookupy: token_id v _REPORT_PREPARE_KEYS, poté klíč v _REPORT_PREPARE_TASKS. Chybějící klíč, chybějící úloha nebo done vrátí None; jinak Task. Funkce nečistí stale mapování, neověřuje token a sama nečte DB/cache. Status ji používá až po platné autorizaci jako rychlou cestu bez nového agregovaného otisku.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-a537c682ae6bb202"></a>
### `_prepare_phase_message`

**ID:** `SYMBOL-a537c682ae6bb202` · **Umístění:** `backend/routers/report_html.py:1278`

```python
_prepare_phase_message(status: dict | None, czech: bool) -> str
```

Vytvoří slovní stav přípravy bez tvrzení o průběhu cizího reportu.

**Vstupy, výsledek, účinky a meze:** Bez statusu vrátí neutrální český/anglický fallback. same_report=False vždy znamená čekání na kapacitu, i když nosič obsahuje cizí phase. Jinak podle phase vybere slovník queued/data/agp/history/render/store; neznámé nebo prázdné jméno znamená fallback. Chybějící same_report se chápe jako True. Nevypočítává procenta nebo ETA; používají pending a status odpovědi.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-a92d6fd1252e061d"></a>
### `_report_busy_response`

**ID:** `SYMBOL-a92d6fd1252e061d` · **Umístění:** `backend/routers/report_html.py:1363`

```python
_report_busy_response(request: Request, locale: str, status: dict | None) -> Response
```

Vrátí odpověď 503 s časem dalšího pokusu a stavem vytížení.

**Vstupy, výsledek, účinky a meze:** Cizí status nahradí redukovaným waiting stavem bez času/procent. Retry-After má default 10 s; kladné celočíselné eta_s omezí na 5 až 30 s. Vlastní status může vypsat fázi, začátek, dobu, odhad a procento; bez statusu neutrální busy. Cache-Control no-store. JSON payload má detail/status. HTML používá meta refresh, escapované texty a procentní bar. Vybere HTML při přesném text/html nebo */* v Accept bez převodu na malá písmena. Tato volba se liší od _wants_html_page: wildcard zde dává HTML, velké TEXT/HTML JSON (FIND606). Není to nová přípravná úloha ani potvrzení dokončení.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-5215bb9e11c9b1a6"></a>
### `_shell_page`

**ID:** `SYMBOL-5215bb9e11c9b1a6` · **Umístění:** `backend/routers/report_html.py:1524`

```python
_shell_page(*, locale: str, title: str, head_extra: str='', body: str, footer_left: str, footer_right: str, body_extra: str='') -> str
```

Složí společný rámec čekací a chybové stránky.

**Vstupy, výsledek, účinky a meze:** Escapuje locale, title a oba patičkové texty; body, head_extra a body_extra vkládá jako důvěryhodné interní HTML. Vrací kompletní dokument s inline CSS, viewport, robots noindex/nofollow/noarchive, referrer no-referrer, světlým schématem a REPORT_VERSION. Není obecný sanitizer libovolného body a sám nevytváří HTTP Response. Neutrální title dodává volající; helper neodstraňuje token z libovolného textu automaticky.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-00a2c94d832874b5"></a>
### `_report_pending_response`

**ID:** `SYMBOL-00a2c94d832874b5` · **Umístění:** `backend/routers/report_html.py:1583`

```python
_report_pending_response(request: Request, locale: str, status: dict | None) -> Response
```

Vrátí čekací HTML 202, které se samo doptává na připravenost.

**Vstupy, výsledek, účinky a meze:** Locale určí češtinu/angličtinu, stav přes _prepare_phase_message a elapsed pouze pro vlastní report, jinak nulu. Sestaví spinner, neurčitý bar, slovní fázi, čítač a skrytý chybový panel. Inline _PREPARE_JS polluje lokální /status; noscript má meta refresh 7 s. Vrací 202, Retry-After 5, no-store, nosniff, noindex/nofollow a Content-Language. Sama úlohu nezakládá a nekontroluje token. 202 může přijít i při odloženém založení kvůli plné kapacitě. JavaScript používá textContent, omit credentials/no-referrer/no-store, opakování a limit přes šest minut; samostatných 31 VM kontrol vykonalo původní text skriptu.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-07ac27cd7c5aad89"></a>
### `_report_error_response`

**ID:** `SYMBOL-07ac27cd7c5aad89` · **Umístění:** `backend/routers/report_html.py:1729`

```python
_report_error_response(locale: str, kind: str, status_code: int, retry_after: int | None=None) -> Response
```

Vrátí lidskou stránku neplatného odkazu, selhání nebo timeoutu.

**Vstupy, výsledek, účinky a meze:** Podle locale vybere cs/en tabulku; neznámý kind používá failed. Not_found má zámek, ostatní varovnou ikonu. Title/headline escapuje shell/helper, tělo bere z pevné interní tabulky. HTTP status předává volající, při pravdivém retry_after přidá Retry-After. Vždy no-store, nosniff, noindex/nofollow a Content-Language. Neprovádí vlastní kontrolu integrity dat ani toho, zda výpočet po timeoutu ještě pokračuje; obecné ujištění v textu není takový důkaz.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-154cabba1548b947"></a>
### `_wants_html_page`

**ID:** `SYMBOL-154cabba1548b947` · **Umístění:** `backend/routers/report_html.py:1765`

```python
_wants_html_page(request: Request) -> bool
```

Rozliší navigaci prohlížeče pro čekací a hlavní chybovou stránku.

**Vstupy, výsledek, účinky a meze:** Vrátí přítomnost text/html v lower() hlavičky Accept. Wildcard ani chybějící Accept nestačí, TEXT/HTML ano. Není to parser kvalit q; i text/html;q=0 vyhodnotí True. Neposuzuje User-Agent nebo přihlášení. Volá hlavní HTML endpoint. Busy helper má jinou, nesjednocenou podmínku (FIND606).

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-9c7b52206a53f26a"></a>
### `_report_status_working`

**ID:** `SYMBOL-9c7b52206a53f26a` · **Umístění:** `backend/routers/report_html.py:1785`

```python
_report_status_working(status: dict | None, locale: str) -> JSONResponse
```

Vytvoří malou JSON odpověď o pokračující nebo odložené práci.

**Vstupy, výsledek, účinky a meze:** Vždy state=working a lokalizovaná message. Pokud status existuje a same_report není False, přidá phase a elapsed_s převzaté ze statusu; jinak je vynechá. HTTP je výchozí 200 a hlavičky _STATUS_HEADERS včetně no-store/nosniff/noindex/nofollow. Nevrací HTML, klinické metriky, procenta nebo samotný token. Working nemusí znamenat, že již běží konkrétní CPU výpočet.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-abdc3f0a008419a6"></a>
### `get_html_report_status`

**ID:** `SYMBOL-abdc3f0a008419a6` · **Umístění:** `backend/routers/report_html.py:1805`

```python
get_html_report_status(token: str, request: Request, db: AsyncSession=Depends(get_db), _rl: None=Depends(public_report_status_rate_limit))
```

Obslouží polling připravenosti platného sdíleného odkazu.

**Vstupy, výsledek, účinky a meze:** Před ověřením tokenu volá _jazyk_pred_overenim a po něm _resolve_report_locale; při současném omezení obě cesty vrací cs. Nová jazyková kontrola je přímým během těla s RAM náhradami, nikoli opakováním celé dřívější ASGI sady. GET /report/{token}/status má samostatnou rate-limit dependency a přímý timeout 20 s. Nejprve ověří bearer a jazyk. Běžící tokenová úloha vrátí working bez nového otisku. Jinak lookup bez purge/logování: nález → ready, jednorázově odebraný failed/timeout → failed s návodem, busy/neznámý marker → další plánování, pokud je enabled, a working. Timeout je 200 working, nikoli 504. Neplatný token se propaguje jako JSON 404. Ostatní chyby se nezachytávají. Endpoint neaudituje otevření obsahu; může vytvořit background task, tedy není zcela bez účinků. Při vypnuté přípravě a prázdné cache zůstane working bez založení úlohy.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-e17a1623c1ed5743"></a>
### `get_html_report`

**ID:** `SYMBOL-e17a1623c1ed5743` · **Umístění:** `backend/routers/report_html.py:1880`

```python
get_html_report(token: str, request: Request, db: AsyncSession=Depends(get_db), _rl: None=Depends(public_report_rate_limit))
```

Vydá hotový HTML report, čekací stránku nebo odpovídající chybovou odpověď.

**Vstupy, výsledek, účinky a meze:** Před ověřením tokenu volá _jazyk_pred_overenim a po něm _resolve_report_locale; při současném omezení obě cesty vrací cs. Nová jazyková kontrola je přímým během těla s RAM náhradami, nikoli opakováním celé dřívější ASGI sady. Po původní rate dependency pracuje pod public_report_timeout včetně autorizace, jazyka, cache, dosazení a auditu. Pro browser+enabled při miss jednorázový chybový marker vede k inline retry; jinak zkusí schedule a vrátí 202. HIT jde přímo. Ostatní klienti nebo vypnutá příprava čekají na _get_or_build_report_artifact. Zónu pro expiraci načte explicitně, při běžné chybě None fallback. Dosadí tokenové texty, vytvoří hlavičky a provede best-effort audit ještě před ETag. Shoda pak 304 bez těla, jinak HTML 200. Browser 404 má lidskou stránku; busy 503 používá samostatný formatter, timeout 504 je HTML/JSON podle klienta, obecná chyba pro browser 503 a pro stroj se šíří. Není zde závěrečná nová autorizace před odesláním, viz FIND09.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

<a id="symbol-322e4e82fc604c35"></a>
### `get_pdf_report`

**ID:** `SYMBOL-322e4e82fc604c35` · **Umístění:** `backend/routers/report_html.py:1976`

```python
get_pdf_report(token: str, request: Request, db: AsyncSession=Depends(get_db), _rl: None=Depends(public_report_rate_limit))
```

Poskytne návod k tisku HTML reportu místo serverového PDF souboru.

**Vstupy, výsledek, účinky a meze:** Před ověřením tokenu volá _jazyk_pred_overenim a po něm _resolve_report_locale; při současném omezení obě cesty vrací cs. Nová jazyková kontrola je přímým během těla s RAM náhradami, nikoli opakováním celé dřívější ASGI sady. GET /report/{token}/pdf má původní veřejnou rate dependency. V přímém timeoutu ověří token a jazyk, potom vrátí HTML instrukce Ctrl+P/Command+P a uložení přes tiskárnu do PDF. Úspěch je 200 text/html s private/no-cache/max-age=0/must-revalidate, Vary Accept-Language, Content-Language a nosniff. Žádný WeasyPrint ani PDF byte stream, sestavení obsahu, cache nebo audit otevření. Timeout převádí na lokalizované JSON 504; neplatný token zůstává JSON 404 i při browser Accept. Potvrzuje FIND08. Samotný tisk prohlížeče tímto testem proveden nebyl.

**Souvislosti:** [Příprava a odpovědi](../../technika/report-priprava.md), [přístup](../../technika/report-vstupy.md), [cache](../../technika/report-cache.md), [report_jobs](report-jobs.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-priprava).
