# Reference vlastních definic: veřejný report timeout

[Technický kontrakt](../../technika/verejny-report-timeout.md). Každá níže uvedená vlastní definice má samostatný význam. Popis vychází ze současného zdroje; nativní nebo provozní průchod se netvrdí.

<a id="symbol-8e489bed324e7dfa"></a>

## `_timeout_seconds`

`SYMBOL-8e489bed324e7dfa` · `backend/middleware/timeout.py:17`

```python
def _timeout_seconds() -> float:
```

**Účel:** Načte při inicializaci modulu nominální počet sekund pro veřejný report z procesní proměnné a vrátí výsledek převodu s mezemi.

**Vstupy:** Nemá argumenty. Zdroj čte pouze text REPORT_REQUEST_TIMEOUT_SECONDS přes os.getenv s řetězcovým výchozím 240; tato dokumentační práce skutečnou hodnotu prostředí nečetla.

**Výstup:** float: pro běžnou konečnou číselnou hodnotu interval 1 až 300 sekund, při TypeError/ValueError převodu výchozí 240.0. Není zde kontrola math.isfinite, proto tento mezní kontrakt nelze bez podmínky rozšířit na NaN.

**Postup:** Nejprve os.getenv mimo try. Poté float(raw); chyby TypeError a ValueError nahradí 240.0. Nakonec vrací min(max(value,1.0),300.0). Kód nečte objekt settings a neporovnává s reverse proxy nebo mobilním timeoutem.

**Vedlejší účinky:** Čtení jedné proměnné prostředí; samotný helper neukládá stav. Modul jeho výstup uloží do REPORT_REQUEST_TIMEOUT_SECONDS jedním top-level voláním při importu. Nečte se automaticky znovu pro každý request.

**Chyby a hranice:** Zachycuje pouze TypeError/ValueError z float uvnitř try. Chyba os.getenv nebo závěrečných operací se propaguje. Syntakticky přijatá nekonečná/NaN hodnota není odmítnuta vlastním finite guardem; kód neoznamuje fallback logem.

**Volající:** Jediné doložené vlastní volání je přiřazení modulové REPORT_REQUEST_TIMEOUT_SECONDS. Tu pak používají public_report_timeout a PublicReportTimeoutMiddleware.__init__, pokud jejich argument je None.

**Čas a souběh:** Jednotka sekundy; volání je synchronní a bez vlastních hodin či zámku. Výsledek je snímek nastavení při importu konkrétního procesu. Nejde o společný stav mezi workery ani důkaz aktuálního nasazení.

**Závislosti:** os.getenv; float; min/max; modulové přiřazení REPORT_REQUEST_TIMEOUT_SECONDS.

<a id="symbol-10a520032e9f506f"></a>

## `is_public_report_path`

`SYMBOL-10a520032e9f506f` · `backend/middleware/timeout.py:34`

```python
def is_public_report_path(path: str) -> bool:
```

**Účel:** Rozhodne, zda předaný text cesty odpovídá vlastnímu tvaru veřejného reportu nebo jeho potomku pdf a má dostat middleware pojistku.

**Vstupy:** path: str, ve skutečném middleware scope.get("path", ""). Funkce očekává cestu, ne celou URL; tokenový segment jen kontroluje na neprázdnost.

**Výstup:** bool. True pro dva segmenty report/token nebo tři report/token/pdf po odstranění všech okrajových lomítek; ostatní tvary False.

**Postup:** Použije path.strip("/").split("/"). Vyžaduje délku 2 nebo 3, první segment přesně report, druhý neprázdný; třetí, pokud existuje, musí být přesně pdf. Vyhodnocování short-circuit chrání přístupy do seznamu.

**Vedlejší účinky:** Žádné; vstup ani scope nemění. Neprovádí dekódování, normalizaci vnitřních lomítek, přepis URL, validaci tokenu ani čtení query.

**Chyby a hranice:** Bez catch; None nebo jiný objekt bez odpovídajících řetězcových metod může vyvolat AttributeError/TypeError. Nesoulad běžného řetězcového tvaru jen vrací False. Název report a pdf je case-sensitive.

**Volající:** PublicReportTimeoutMiddleware.__call__ po ověření scope.type=http a metody GET/HEAD. /report/token/status tak middleware chráněn není; jeho handler má samostatný přímý guard.

**Čas a souběh:** Bez hodin, stavu a zámků. Koncová i počáteční opakovaná lomítka strip odstraní, vnitřní prázdné segmenty zůstávají. Shoda cesty sama nepotvrzuje existující route, platnost tokenu ani oprávnění.

**Závislosti:** str.strip/split; len; bool. Žádná knihovna routeru ani tokenová služba.

<a id="symbol-8208cc1a53a41d61"></a>

## `ReportTimeoutError`

`SYMBOL-8208cc1a53a41d61` · `backend/middleware/timeout.py:42`

```python
class ReportTimeoutError(TimeoutError):
```

**Účel:** Pojmenovaný podtyp built-in TimeoutError pro přímou časovou pojistku, který mohou reportoví volající samostatně zachytit.

**Vstupy:** Nemá vlastní konstruktor ani pole. Případné argumenty a chování výjimky dědí z TimeoutError; vlastní guard ji v aktuálním kódu vyvolává bez argumentů a řetězí původní příčinu.

**Výstup:** Instance výjimky splňující i isinstance(..., TimeoutError). Tělo třídy obsahuje pouze docstring; nejde o payload odpovědi nebo vlastní měření času.

**Postup:** Deklarace class ReportTimeoutError(TimeoutError) bez dalších metod a bez rozlišení, kdo původní TimeoutError vyvolal.

**Vedlejší účinky:** Samotná deklarace nebo instance nic neodesílá a neloguje. HTTP mapování, pozadí a zaznamenání chyby provádějí volající.

**Chyby a hranice:** Třída nic nezachytává. Její zachycení dokládá konverzi TimeoutError přímým guardem, nikoli samo o sobě vypršení jeho vlastní deadline; stejnou cestou může projít TimeoutError z chráněného těla.

**Volající:** public_report_timeout ji vyvolává. report_html._prepare_report_in_background, get_html_report_status, get_html_report a get_pdf_report ji zachytávají různě. Nezachycenou instanci může middleware zachytit také pod obecnou TimeoutError.

**Čas a souběh:** Nenese deadline, skutečnou dobu běhu, request ID ani informaci o doručení. Chová se jako standardní výjimka v proudu korutiny, ne jako další timer nebo synchronizační objekt.

**Závislosti:** Built-in TimeoutError; řetězení raise ... from exc v public_report_timeout.

<a id="symbol-6228542d0827e2e3"></a>

## `public_report_timeout`

`SYMBOL-6228542d0827e2e3` · `backend/middleware/timeout.py:47`

```python
async def public_report_timeout(seconds: float | None = None):
```

**Účel:** Poskytne async context manager pro přímé omezení práce reportového volajícího a sjednotí zachycený TimeoutError na ReportTimeoutError.

**Vstupy:** seconds: float|None, výchozí None. None vybere importní REPORT_REQUEST_TIMEOUT_SECONDS. Explicitní hodnota je předána přímo asyncio.timeout bez float převodu, clampu nebo kontroly konečnosti v tomto helperu.

**Výstup:** Async context manager vytvořený dekorátorem asynccontextmanager; jeho vstup yield neposkytuje vlastní hodnotu. Při normálním průběhu nechá tělo dokončit, při zachyceném TimeoutError vyvolá ReportTimeoutError s původní cause.

**Postup:** V try otevře async with asyncio.timeout(zvolená hodnota), jednou yieldne do chráněného těla. Except TimeoutError je vně contextu a pokrývá jak vlastní timeout, tak TimeoutError vyvolaný uvnitř těla.

**Vedlejší účinky:** Zavede časovou pojistku běžící korutiny prostřednictvím asyncio. Nemá vlastní HTTP odpověď, log, audit, rollback nebo opakování. Neukončuje sám CPU vlákno, proces ani síťový provider.

**Chyby a hranice:** Jakýkoli TimeoutError v chráněné části nebo při práci contextu konvertuje na ReportTimeoutError. Jiné výjimky a vnější CancelledError běžně propagují; žádný široký catch není. Nelze z této třídy chyby určit, zda limit vypršel, nebo vnitřní závislost sama hlásila TimeoutError.

**Volající:** report_html._prepare_report_in_background(default) ukládá reason timeout; get_html_report_status(20.0 s) vrací working 200; get_html_report(default) mapuje browser/machine504; get_pdf_report(default) hlídá token/locale dotazy a mapuje HTTP 504. Přesné hranice bloků jsou v cteni-a-vazby.json.

**Čas a souběh:** Relativní sekundy v asyncio; nejde o lokální kalendářní čas ani pevný preemptivní konec CPU práce. Nezamyká souběh reportů. U nezrušitelné synchronní části nebo doběhu executor práce nelze slíbit uvolnění prostředků právě při limitu.

**Závislosti:** contextlib.asynccontextmanager; asyncio.timeout; REPORT_REQUEST_TIMEOUT_SECONDS; ReportTimeoutError; explicitní await/yield hranice volajících.

<a id="symbol-d514054726e74be0"></a>

## `PublicReportTimeoutMiddleware`

`SYMBOL-d514054726e74be0` · `backend/middleware/timeout.py:58`

```python
class PublicReportTimeoutMiddleware:
```

**Účel:** Obal ASGI aplikace s časovou pojistkou pro HTTP GET/HEAD cesty rozpoznané vlastním matcherem veřejných reportů.

**Vstupy:** Při konstrukci podkladová ASGI app a volitelný timeout_seconds; při vyvolání ASGI scope/receive/send. Pro jiné protokoly, metody nebo cesty se používá přímý průchod.

**Výstup:** ASGI callable s metodou __call__. Normální odpověď vytváří podkladová app; při zachyceném TimeoutError před zaznamenaným response.start vytvoří anglický JSON 504 s Cache-Control:no-store.

**Postup:** Konstruktor uloží app a interval. Každý chráněný request dostane samostatnou closure tracked_send a příznak response_started. wait_for obalí podkladovou app. Jestli timeout dorazí po pokusu o response.start, middleware jen skončí a nepokouší se o další start.

**Vedlejší účinky:** Předává původní receive a sledovaný send, může zrušit čekanou úlohu a odeslat fallback odpověď. Nemá vlastní globální stav, autentizaci, rate limit, audit ani logování.

**Chyby a hranice:** Zachytává pouze TimeoutError v chráněném try; takto může zachytit i chybu samotné app nebo send. Ostatní výjimky propagují. Fallback není obalen dalším catch/timerem. Příznak znamená pokus o start, nikoli potvrzené doručení.

**Volající:** Aktivní import a app.add_middleware(PublicReportTimeoutMiddleware) jsou v backend/main.py. Python jména ReportTimeoutMiddleware a TimeoutMiddleware jsou dvě přiřazení téže třídě, nikoli další vlastní definice nebo nové semantické karty.

**Čas a souběh:** Interval se uloží při konstrukci instance. response_started je lokální konkrétnímu volání; nepřenáší se mezi requesty. Pojistka neomezuje počet souběžných renderů; to řeší odděleně report_jobs.render_slot. /status je mimo matcher.

**Závislosti:** Vlastní __init__/__call__/tracked_send a is_public_report_path; asyncio.wait_for; Starlette JSONResponse; registrace FastAPI/Starlette v main.py.

<a id="symbol-5c200915229e8bc2"></a>

## `PublicReportTimeoutMiddleware.__init__`

`SYMBOL-5c200915229e8bc2` · `backend/middleware/timeout.py:61`

```python
def __init__(self, app, timeout_seconds: float | None = None):
```

**Účel:** Uloží podkladovou ASGI aplikaci a jeden interval, který bude instance používat pro chráněné requesty.

**Vstupy:** app jako ASGI callable, timeout_seconds: float|None. None vybere modulovou REPORT_REQUEST_TIMEOUT_SECONDS; explicitní hodnota projde float(timeout_seconds).

**Výstup:** None; nastaví atributy self.app a self.timeout_seconds. Nemá vlastní return hodnotu ani asynchronní fázi.

**Postup:** Nejprve přiřadí self.app. Poté podmíněně zvolí importní hodnotu nebo float explicitního argumentu a přiřadí self.timeout_seconds.

**Vedlejší účinky:** Mění pouze dva atributy instance. Nečte prostředí znovu, nespouští app, timer, task, zámek, DB ani síťové volání.

**Chyby a hranice:** Chyby float explicitní hodnoty, zejména TypeError/ValueError, nejsou zachyceny; konstrukce pak může mít již přiřazenou app. Explicitní override se neclampuje na 1–300 a nemá finite/positive kontrolu. Skutečný kontrakt app callable se zde neověřuje.

**Volající:** Konstrukci vyvolá middleware stack po app.add_middleware v main.py; v aktuální registraci nejsou předány žádné timeout argumenty, proto se používá importní hodnota.

**Čas a souběh:** Sekundy uložené v instanci pro budoucí volání; None znamená volbu modulu, nikoli vypnutí limitu. Vlastní timer se v konstruktoru nezakládá a nekontroluje souběh requestů.

**Závislosti:** REPORT_REQUEST_TIMEOUT_SECONDS; float; instance atributy app/timeout_seconds.

<a id="symbol-ce2758b435bce98e"></a>

## `PublicReportTimeoutMiddleware.__call__`

`SYMBOL-ce2758b435bce98e` · `backend/middleware/timeout.py:68`

```python
async def __call__(self, scope, receive, send):
```

**Účel:** Provede jeden ASGI request pod časovou pojistkou jen při shodě protokolu, metody a veřejné reportové cesty a podmíněně vytvoří fallback 504.

**Vstupy:** self s app/timeout_seconds; ASGI scope, receive, send. Scope se čte přes get; chráněný request vyžaduje type přesně http, method GET nebo HEAD a is_public_report_path(path).

**Výstup:** None po await podkladové app nebo fallback response. Před zaznamenaným startem zachycená TimeoutError vede na JSON {detail: Report generation timed out. Please try again.}, status 504 a Cache-Control:no-store. Po startu jen návrat bez druhé odpovědi.

**Postup:** Neshody ihned await self.app(scope,receive,send) a return, tedy mimo try/timer. Shoda založí response_started=False a tracked_send. V try await asyncio.wait_for(self.app(...tracked_send),timeout). Except TimeoutError při response_started vrátí; jinak vytvoří JSONResponse a awaitne ji s původním send.

**Vedlejší účinky:** Spustí nebo awaitne podkladovou ASGI práci, u shodného requestu obalí send a může vytvořit fallback odpověď. Vlastní kód nerediguje token, nemění scope, neprovádí audit/rollback/retry a nepřidává Retry-After. Fallback je anglický bez volby locale.

**Chyby a hranice:** Ve shodném try konvertuje na fallback i TimeoutError vyvolanou podkladovou app nebo send, nejde o důkaz vlastního překročení limitu. Neshodná cesta žádný catch nemá. Jiné chyby v app, matcheru, scope, JSONResponse nebo fallback send propagují. CancelledError zde nemá vlastní catch. Po startu kód sám nedosílá závěrečný body marker.

**Volající:** ASGI middleware stack instance registrované v backend/main.py. Podkladová app potom zahrnuje reportové handlery s vlastními přímými guardy; oba limity se mohou překrývat a tento modul neurčuje vítěze jejich závodu.

**Čas a souběh:** wait_for používá interval instance; čekání a cleanup mohou přesáhnout nominální limit. Per-request closure omezuje sdílení response_started. Nespouští nový vlastní thread ani nepřebírá render semaphore; pokračování executor práce řeší report_jobs. Odeslání fallbacku už není uvnitř stejného wait_for.

**Závislosti:** is_public_report_path; asyncio.wait_for; tracked_send; self.app; Starlette JSONResponse; built-in TimeoutError.

<a id="symbol-fb20185851d44557"></a>

## `PublicReportTimeoutMiddleware.__call__.tracked_send`

`SYMBOL-fb20185851d44557` · `backend/middleware/timeout.py:79`

```python
async def tracked_send(message):
```

**Účel:** Sleduje pokus podkladové app zahájit ASGI HTTP odpověď, aby nadřazený handler po TimeoutError nevytvářel druhý response.start.

**Vstupy:** ASGI message jako objekt s get("type"), uzavřený původní send a nonlocal response_started konkrétního __call__.

**Výstup:** None po await původního send(message). Žádnou zprávu nevytváří ani nemění; každá zpráva se předá dál.

**Postup:** Jestli message.get("type") je přesně http.response.start, nastaví response_started=True. Potom teprve await send(message); žádné zpětné vynulování při selhání send není.

**Vedlejší účinky:** Mění jediný per-request nonlocal příznak a provádí asynchronní předání zprávy. Příznak je nastaven před dokončením send, takže zahrnuje i neúspěšný nebo zrušený pokus.

**Chyby a hranice:** Nemá catch. Chyby message.get, původního send nebo vnější zrušení propagují. Pokud send po nastavení příznaku vyvolá TimeoutError, obal ji může zachytit a vrátit bez 504, i když doručení startu není doloženo.

**Volající:** Vnořenou funkci dostane self.app jako send pouze pro chráněný request; lifecycle a skutečné pořadí zpráv řídí podkladová ASGI aplikace.

**Čas a souběh:** Jeden closure stav pro jedno volání __call__. Příznak není klientské ACK, potvrzení transportu, dokončení těla ani důkaz, že se zpráva dostala do prohlížeče. Vlastní kód pořadí souběžných volání send nesynchronizuje.

**Závislosti:** nonlocal response_started; původní send; ASGI zpráva http.response.start.

**Role callbacku:** `PublicReportTimeoutMiddleware.__call__.mark_response_start_before_forwarding`.
