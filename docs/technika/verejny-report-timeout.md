# Veřejný report: časová pojistka a hranice odpovědi

Časová pojistka veřejného reportu má přímou i middleware vrstvu. Následující popis vysvětluje jejich odlišné hranice a výsledky.

## Dvě vrstvy ochrany

`main.py` skutečně registruje `PublicReportTimeoutMiddleware`. Pro HTTP GET/HEAD na cestách tvaru `/report/{token}` a `/report/{token}/pdf` obalí podkladovou ASGI app vlastním `asyncio.wait_for`. Kontrola cesty pouze porovnává segmenty; neověřuje token ani oprávnění. Odstraňuje všechna okrajová lomítka, ale vnitřní prázdné segmenty zachovává. `/report/{token}/status`, API cesty, jiné metody a jiné ASGI protokoly jdou middlewarem přímo bez jeho timeru.

Reportové funkce navíc otevírají `public_report_timeout`. Tento async context manager používá `asyncio.timeout` a převádí zachycenou `TimeoutError` na vlastní `ReportTimeoutError`. Stejnou konverzí projde také `TimeoutError`, kterou vyvolalo samotné chráněné tělo. Výjimka tedy sama nedokazuje, že vypršel právě rozpočet této vrstvy. Middleware catch obdobně nerozlišuje vypršení `wait_for` od `TimeoutError` z app nebo předávaného send.

## Skutečné intervaly

Modul má zdrojový výchozí limit **240 sekund**. `_timeout_seconds` přečte `REPORT_REQUEST_TIMEOUT_SECONDS` přímo přes `os.getenv`, převede jej na float a při TypeError/ValueError převodu použije 240.0. Běžnou konečnou hodnotu omezí na 1–300 s. Výsledek se uloží jednou při importu modulu, requesty nepřepočítávají env. Skutečná hodnota prostředí nebyla čtena. Komentář v `main.py` dosud uvádí default 30 a pole settings; aktivní registrace žádné settings nepředává.

`None` v guardu nebo konstruktoru znamená použití uloženého limitu. Explicitní argument guardu se předá přímo knihovně, explicitní argument middleware se pouze převede na float. Vlastní clamp ani finite/positive validace se na tyto override nevztahují. Ani env helper nemá explicitní `isfinite` kontrolu, takže obecný slib konečné platné deadline by byl silnější než zdroj.

## Co znamená začátek odpovědi

Každý chráněný request dostane vlastní `tracked_send` a počáteční `response_started=False`. Při zprávě `http.response.start` se příznak nastaví **před** await původního send. Jde o zaznamenaný pokus o start; při selhání odesílání se nevynuluje. Není to potvrzení transportu, prohlížeče nebo dokončení těla.

Při `TimeoutError` před tímto příznakem middleware vytvoří JSON 504 s anglickým detail a `Cache-Control:no-store`. Nemá vlastní lokalizaci, `Retry-After`, audit, retry ani log. Při příznaku True jen skončí: nepokouší se o druhou odpověď a sám neodesílá závěrečný body marker. Await fallback odpovědi je již mimo původní `wait_for`; další chybu fallbacku tento handler nezachytává.

## Konkrétní volající

| Volající v report_html.py | Přímý interval | Chování po ReportTimeoutError |
|---|---|---|
| `_prepare_report_in_background` | modulový | `reason=timeout`, poznámka o neúspěšném buildu; vnější CancelledError propaguje |
| `get_html_report_status` |20.0 s | běžná JSON odpověď `working`, HTTP 200 |
| `get_html_report` |modulový | pro browser lokalizovaná HTML 504 s Retry-After 60; pro stroj HTTPException 504 s přeloženým detail |
| `get_pdf_report` |modulový | HTTPException 504 při token/locale dotazech; následně vytvářený HTML návod je mimo přímý blok |

Cesta `/pdf` zde vrací HTML návod pro tisk v prohlížeči. Nejde o serverové vytvoření PDF. Middleware ji přesto rozpoznává jako veřejnou reportovou cestu. Přímá a ASGI pojistka se u HTML/PDF requestu mohou překrývat; tento modul nezaručuje, která hranice bude při souběhu zrušení viditelná jako první.

## Zrušení práce a další prostředky

`wait_for` může čekat na dokončení zrušení déle než nominální limit a asyncio úlohy plánují kooperativně. Tento kontrakt vychází z [oficiální dokumentace Python 3.12](https://docs.python.org/3.12/library/asyncio-task.html#asyncio.wait_for). Závěr pro aplikaci je omezený: pojistka neznamená okamžité preemptivní ukončení blokujícího CPU kódu nebo executor vlákna. Vlastní `report_jobs.run_cpu` v render slotu čeká přes shield a `_uvolni_slot_az_dobehne` drží slot do dokončení nedoběhlých futures. Po timeoutu proto nelze jen z odpovědi tvrdit, že všechna práce a prostředky skončily. Middleware neřídí render semaphore ani počet souběžných reportů.

Projekt deklaruje Python 3.12 v `docker/Dockerfile` a piny FastAPI 0.116.2, Starlette 0.47.2, Uvicorn 0.27.1. Jde o zdrojovou konfiguraci sestavení, nikoliv kontrolu běžícího nasazení. `asyncio.timeout` je v tomto modulu závislostí dané řady Pythonu.


## Stav ověření

[Individuální reference](../reference/backend/verejny-report-timeout.md). Celý vlastní zdroj a všechny jeho individuální významy prošly zdrojovým čtením a jeho nezávislou kontrolou 24.10.2026. Jde o zdrojový rozbor; v tomto bloku se nespouštěla aplikace, konfigurace, DB/SQL, HTTP ani testy. Dřívější výsledky zůstaly zachované. Skutečné nasazení, telefonní průchod a klinické schválení se tím nedokládají.
