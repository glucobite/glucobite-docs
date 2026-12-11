# Fronta reportů: funkce a stav

[Sestavení reportu](../../technika/reporty.md) · [API reportů](../../api/reporty.md) · [Hlavní rozcestník](../../README.md)

Modul `backend/services/report_jobs.py` vlastní dočasný stav výpočtové kapacity jednoho procesu. Neuchovává pacientská data na disk a nevytváří tokeny. `report_html._get_or_build_report_artifact` si rezervuje místo přes `render_slot`; datové a HTML výpočty mohou přes `run_cpu` uvolnit hlavní asynchronní smyčku. Stav čtou odpovědi čekání a provozní diagnostika. Restart zahodí frontu, odhady i přehled běžících úloh.

## Konfigurace a invarianty

| Položka | Výchozí hodnota a meze | Použití |
|---|---|---|
| `REPORT_MAX_CONCURRENT_RENDERS` | 1, oříznutí na 1–8 | Počet míst semaforu při importu / resetu. |
| `REPORT_MAX_QUEUED_RENDERS` | 2, oříznutí na 0–16 | Nejvyšší počet žádostí čekajících na semafor. |
| `REPORT_QUEUE_WAIT_SECONDS` | 20 s, oříznutí na 0–120 s | Maximální čekání jedné žádosti; nula znamená nečekat. |
| `REPORT_CPU_OFFLOAD` | Zapnuto | Vypnutí vrátí CPU práci do volajícího vlákna. |
| `REPORT_TZ` | Europe/Prague, při chybě UTC | Pouze místní čas v diagnostice začátku práce, nikoli zóna pacientského reportového období. |

Hodnoty se načítají při importu. `_SEMAPHORE` se musí uvolnit právě jednou pro každé získané místo. `_QUEUE_DEPTH` počítá čekající, `_ACTIVE` počítá získané úlohy i ty, které po zrušení požadavku ještě drží CPU práci. Kontextová proměnná `_CURRENT_JOB` váže práci ve vláknu k příslušnému reportu. Zámky cache z modulu `report_html` a zdejší semafor plní rozdílné úkoly: první slučují stejný výsledek, druhý omezuje celkovou kapacitu.

## Konfigurace a model stavu — úplný výklad symbolů modulu

Každá signatura níže patří uvedenému souboru; `self` je stav konkrétní instance. Časové délky jsou v sekundách, `period_days` v kalendářních dnech. Interní vstupy `user_id`, `locale` a fáze nepřicházejí přímo z neověřené URL, ale od volajícího, který již vybral účet a jazyk.

### `_env_int(name: str, default: int, lo: int, hi: int) -> int`

**ID:** SYMBOL-bfd0957a5dfa5d28. Načte číselnou konfiguraci podle názvu proměnné. Chybějící nebo neparsovatelná hodnota vrací `default`; platné celé číslo ořízne na uzavřený interval `lo..hi`. Čte prostředí, nic nezapisuje. Volá ji inicializace limitů fronty; `TypeError` a `ValueError` zachytí. Nejde o kontrolu konfigurace za běhu jednotlivé žádosti.

### `_env_float(name: str, default: float, lo: float, hi: float) -> float`

**ID:** SYMBOL-19744bba1e49c3fd. Stejný účel pro desetinnou délku čekání. Vrací oříznutý výsledek `float`, při chybě převodu výchozí hodnotu. Volá inicializace `QUEUE_WAIT_SECONDS`. Nemá zvláštní validaci konečnosti před `min/max`; konfiguraci proto zadávejte jako běžné konečné číslo, nikoli NaN.

### `_env_flag(name: str, default: bool=True) -> bool`

**ID:** SYMBOL-2fc31e3ced860581. Chybějící proměnná vrátí výchozí hodnotu. Přítomný text ořízne a převede na malá písmena; `0`, `false`, `no`, `off` znamenají vypnuto. Každý jiný text, včetně prázdného, znamená zapnuto. Používá ji konfigurace CPU předávání. Nevytváří varování pro neznámý zápis.

### `ReportJob`

**ID:** SYMBOL-2e1f504553af7a0c. Datová třída jednoho získaného výpočetního místa. Konstruktor generovaný `dataclass` přijímá povinně `user_id`, `period_days`, `locale`, dále výchozí monotónní a UTC čas, počáteční index fáze 0, případný odhad délky a vlastní prázdnou množinu `cpu_futures`. Vlastní měnitelný index fáze a seznam nedokončené CPU práce; neřídí přihlášení, SQL transakci ani trvalé uložení. Vytváří ji `render_slot`, čte `current_status` a mění stavba reportu. Instanci je třeba používat v rámci odpovídající asynchronní úlohy, nikoli jako globální stav všech reportů.

### `ReportJob.lambda#1` — výchozí hodnota `started_at`

**ID:** SYMBOL-7d331b1db1ce2240. Beze vstupů vrací `datetime.now(timezone.utc)` při konstrukci konkrétní úlohy. Je svázána s událostí vytvoření `ReportJob` a polem `started_at`, nikoli s číslem řádku. Díky `default_factory` se čas nefixuje při importu modulu. Nic dalšího neukládá; používá jej `status`.

### `ReportJob.set_phase(self, phase_key: str) -> None`

**ID:** SYMBOL-1129f357bb307a91. Posune `phase_index` na známou pozdější fázi; stejnou, starší nebo neznámou ignoruje. Volá ji rezervace místa (`data`) a sestavení (`agp`, `history`, `render`, `store`). Výstup je změna stavu, nikoli procento. Invariant: index v rámci úlohy neklesá. Ignorování neznámé fáze nehlásí chybu.

### `ReportJob.elapsed_s(self) -> float` — getter

**ID:** SYMBOL-516e30ed458cd013. Vrací nezáporný rozdíl monotónního času a `started_monotonic`. Čte jej odhad, stav, log čekání na CPU a záznam dokončené délky. Nepočítá čekání před vznikem úlohy a změna hodin operačního systému rozdíl přímo nemění. Návrat je v sekundách, bez zápisu stavu.

### `ReportJob.percent(self) -> int | None`

**ID:** SYMBOL-9b1a3c12ca6cafe2. Kombinuje minimální procento fáze (`queued=0`, `data=5`, `agp=70`, `history=80`, `render=85`, `store=95`) s odhadem `int(elapsed_s / estimate_s * 100)`. Při platném kladném odhadu vrací větší z obou čísel omezené na 0–97. Bez odhadu vrací minimum fáze, v počáteční fázi `None`. Používá jej `status`. Nejde o podíl zpracovaných řádků; při změně odhadu nebo dlouhém výpočtu není ukazatelem přesného zbývajícího času.

### `ReportJob.eta_s(self) -> int | None`

**ID:** SYMBOL-e020f6d071768f18. Pro kladný odhad vrací `max(0, int(round(estimate_s − elapsed_s)))`, jinak `None`. Nula znamená vyčerpaný časový odhad, nikoli dokončený report. Používá jej `status` a následně čekací odpověď pro odvození intervalu opakování. Python `round` používá při přesné polovině zaokrouhlení k sudému číslu.

### `ReportJob.status(self) -> dict`

**ID:** SYMBOL-d2d37bf0878690c5. Vytvoří nový slovník průběhu s obdobím, ISO časem, místním HH:MM, uplynulou dobou, typickou délkou, ETA, procentem, kódem a českým/anglickým názvem fáze a délkou fronty. `running` je zde vždy `True`; vlastnictví a `same_report` doplní až `current_status`. Při chybě převodu zóny použije původní čas. Uplynulou a typickou délku převádí na celé sekundy; neznámý odhad zůstává `None`. Nevrací `user_id`, ale stále obsahuje citlivý kontext období — nesmí být bez filtrace vydán cizímu účtu.

### `ReportBusyError` a `ReportBusyError.__init__(self, status: dict | None=None)`

**ID třídy:** SYMBOL-5219d95c463cacba. **ID konstruktoru:** SYMBOL-33a5c98b0f28993e. Výjimka signalizuje nedostupnou kapacitu, nikoli chybná pacientská data. Konstruktor nastaví pevnou textovou zprávu a uloží volitelný slovník stavu. Vyvolává ji `render_slot`; zachytává ji veřejný renderer a příprava na pozadí, které volí 503 nebo opakování. Sama nezapisuje log ani HTTP odpověď.

### `queue_depth() -> int`

**ID:** SYMBOL-daa793da91b1080d. Vrací aktuální počet čekajících na semafor. Používá jej `ReportJob.status` a diagnostika. Nula nevylučuje běžící report. Jde o okamžitý stav procesu bez zamykání a bez trvalého uložení.

### `active_jobs() -> list[ReportJob]`

**ID:** SYMBOL-bea63d6286449648. Vrací mělkou kopii seznamu aktivních úloh pro diagnostiku. Změna seznamu příjemcem nezmění `_ACTIVE`, ale obsažené instance jsou stejné a nadále měnitelné. Není to neměnný snapshot polí a funkce sama nefiltruje uživatele. Volající nesmí seznam vystavit běžnému klientovi jako jeho vlastní práci.

### `typical_duration_s(period_days: int) -> float | None`

**ID:** SYMBOL-d686b9b74033a0e3. Vyhledá časový odhad pro celočíselný klíč délky období. Vrací sekundy, nebo `None`, pokud ještě žádný úspěšný běh nezaložil odhad. Volá ji `render_slot` při vytvoření `ReportJob`. Nemění historii; chybný nepřevoditelný interní vstup se může projevit chybou `int`.

### `record_duration(period_days: int, seconds: float) -> None`

**ID:** SYMBOL-de18a3045e70e6c5. Po úspěšném doběhu zaznamená délku. Nekladný čas ignoruje, první kladný použije přímo, další průměruje `0,35 × nový + 0,65 × předchozí`. Mění `_DURATION_EMA`, ne soubory ani DB. Volá ji úspěšné opuštění `render_slot`; neúspěšné běhy odhad neaktualizují. Vstupy nejsou obecně sanitizovány pro NaN; odpovědnost nese interní volající.

### `current_status(user_id: int | None=None, period_days: int | None=None) -> dict | None`

**ID:** SYMBOL-3749a8f84b721eb1. Vrací stav první odpovídající aktivní úlohy se `same_report=True`; vynechaný filtr odpovídá všem. Pokud žádná neodpovídá, ale proces pracuje, vezme první aktivní stav, nastaví `same_report=False` a odstraní období, začátky, uplynulou a očekávanou dobu i procento. Bez aktivních úloh vrací `None`. Používají ji čekací a stavové odpovědi a výjimka kapacity. Proto veřejný volající musí dodat oba své filtry; `None` není anonymizace.

### `reset_state_for_tests() -> None`

**ID:** SYMBOL-d89015ebb20edcbd. Vytvoří nový semafor a vyprázdní počitadlo fronty, seznam aktivních úloh a odhady. Slouží testům pro izolaci případů. Není správnou cestou k rušení živé práce: neukončí její vlákna ani běžící původní kontexty. Nemá být volána z obsluhy produkčního požadavku.

## Získání kapacity a práce ve vlákně

### `render_slot(user_id: int, period_days: int, locale: str)` — asynchronní context manager

**ID:** SYMBOL-c233206b5c51e98a. Pokud je místo volné, získá je ihned. Jinak kontroluje maximální počet čekajících a povolenou dobu; při plné frontě nebo nulovém čekání vyvolá `ReportBusyError`. Při čekání zvýší `_QUEUE_DEPTH` a v `finally` ho sníží i při timeoutu či zrušení. Timeout se převádí na `ReportBusyError` s filtrovaným stavem.

Po získání vytvoří `ReportJob`, nastaví fázi `data`, přidá ji do `_ACTIVE`, nastaví kontext a předá ji tělu `async with`. Úspěšné dokončení těla zaznamená délku. Při libovolném odchodu obnoví kontext a zavolá `_uvolni_slot_az_dobehne`. Výjimka z těla se nezamaskuje jako úspěch. Hlavní volající je sestavování HTML; samotný `get_report_data` mobilního náhledu do tohoto context manageru přímo nevstupuje.

### `_odeber_job(job: ReportJob | None) -> None`

**ID:** SYMBOL-c692e9db3fd52c4e. Odstraní danou úlohu z aktivního seznamu; `None` a již odstraněnou úlohu toleruje. Volá jej uvolnění místa hned nebo po posledním CPU dokončení. Neuvolňuje semafor a nemění kontext — tyto účinky vlastní volající.

### `_uvolni_slot_az_dobehne(sem: asyncio.Semaphore, job: ReportJob | None) -> None`

**ID:** SYMBOL-5e84d5df4dae6131. Zkontroluje nedokončené futures dané úlohy. Pokud žádné nejsou, odstraní úlohu a uvolní přesně jedno místo. Jinak zaloguje čekání, vytvoří počitadlo nedokončených prací a připojí k nim callback. Tím dovolí zrušit HTTP čekání, aniž by semafor předčasně připustil další CPU zátěž. Nečeká synchronně a vlákna nezabíjí. Volá ji výhradně úklid `render_slot` po skutečném získání místa.

### `_uvolni_slot_az_dobehne._hotovo(_f) -> None` — událost dokončení čekané CPU práce

**ID:** SYMBOL-22be033077b7b040. Callback ignoruje samotnou návratovou hodnotu future, sníží sdílené počitadlo a po posledním dokončení odstraní úlohu a uvolní semafor. Vstup `_f` je dokončená future přidaná nadřazenou funkcí; uzávěr vlastní počitadlo, úlohu a semafor. Funkce neřeší chybu výpočtu, ta má samostatný callback níže.

### `run_cpu(func, *args, **kwargs)` — asynchronní obal

**ID:** SYMBOL-549b2b1cb2a28833. Přijímá synchronní výpočet a jeho argumenty, vrací jeho výsledek nebo propaguje jeho výjimku. Při vypnutém předávání zavolá `func` přímo a blokuje volající vlákno. Bez aktuální reportové úlohy použije `asyncio.to_thread`. S aktuální úlohou kopíruje kontext, spustí funkci v executor vláknu, future zaregistruje do `cpu_futures`, připojí úklid a čeká přes `asyncio.shield`.

Ochrana `shield` zachová CPU future i po zrušení čekání; slot proto uvolňuje až předchozí mechanismus. Kopie kontextu přenese zejména zónu a další kontext výpočtu. Funkce není určena pro asynchronní coroutine místo `func`; volající dodává synchronní výpočet bez práce s asynchronní DB session. Volají ji renderer `_build_html` a reportové CPU obaly.

### `_uklid_cpu_future(job: ReportJob)`

**ID:** SYMBOL-885de867a8b72de0. Vytvoří callback vázaný na konkrétní `ReportJob` a vrátí ho `run_cpu`. Sama ještě nic neodebírá. Její účel je zachovat vazbu na správnou množinu futures po návratu volající funkce.

### `_uklid_cpu_future._cb(f) -> None` — událost dokončení registrované future

**ID:** SYMBOL-f9f5956cdb99c62d. Odebere `f` z množiny úlohy pomocí tolerantního `discard`. Pokud nebyla zrušena, přečte `f.exception()`, aby nezůstala nevyzvednutá výjimka po odchodu původního čekatele. Toto přečtení nezamění chybný výpočet za platný výsledek a samo neposílá uživateli odpověď. Slot případně uvolní samostatný `_hotovo`.

## Ověření a vazby

Reference zahrnuje všech 25 AST položek modulu v inventáři, včetně vnořených callbacků a výchozí lambda funkce. Generovaný konstruktor datové třídy je vysvětlen u jejího stavu. Význam byl porovnán s těly funkcí. Synteticky byly ověřeny odhady, filtrace cizího stavu, volný slot, odmítnutí při plné frontě / zakázaném čekání, úklid kontextu a uvolnění po posledním modelovém CPU dokončení. Skutečný souběh vláken, časový timeout čekajícího slotu a víceprocesová zátěž touto kontrolou ověřeny nebyly.

**ID modulu:** MOD-REPORT-JOBS. **Vlastník:** backend / provoz reportů. **Stav:** úplná významová statická revize tohoto modulu; integrační zátěžová zkouška není tímto potvrzena. **Vydání:** [evidence](../../zmeny/vydani.md).
