# Benchmark sestavení dlouhého reportu

`backend/scripts/bench_report_90d.py` je samostatný benchmarkový řídicí skript: připravuje prostředí, znovu vytváří databázové schéma, ukládá syntetické vstupy a přímo volá několik reportových funkcí s časovým dohledem nad event loopem. Tento popis není pokyn ke spuštění, výsledek benchmarku ani potvrzení správnosti reportu. Označení v názvu souboru nezaručuje pevnou délku běhu; počet dnů je argument.

**Oblast odpovědnosti:** backend a výkonnostní diagnostika reportů; osobní garant není tímto textem určen. **Dokumentovaný stav:** úplná prostá četba dne 6. 11. 2026, 287 řádků, SHA-256 `2b04e2a8b67567cb666d37cbf50c72edbb0ead8fecd712893b45ce2e7cb3ca0f`. **Stav ověření:** source-only, ruční větve `NOT_EXECUTED`. Žádný benchmark, import aplikace, databázový nebo reportový běh nebyl proveden. Výchozí připojovací údaje, účty, klíče, tokenové literály a klinické fixture hodnoty zůstaly neprůhledné.

<a id="local-pymodule-backend-scripts-bench-report-90d-py"></a>

## Modul a pořadí hlavního toku

**Identita:** `LOCAL:PYMODULE:backend/scripts/bench_report_90d.py`, původ `moduly-python.json#/359`, současný rozsah 1–287. LOCAL je discovery klíč, nikoli nový kanonický symbol.

Top-level část importuje standardní knihovny, určí cestu backendu a vytvoří pevný seznam povolených databázových jmen. Importované implementace aplikace, databáze, modelů, bezpečnostních helperů a reportových routerů nebyly čteny. Pod `__main__` na řádcích 281–287 následují `_parse`, `_setup_env` a teprve potom blok `try/finally` kolem `asyncio.run(_main(...))`.

Po úspěšném `_setup_env` konečný blok odstraní dočasný upload adresář přes `shutil.rmtree(..., ignore_errors=True)`. Neobnovuje proměnné prostředí, `sys.path` ani databázi. Selhání už uvnitř `_setup_env` leží před tímto `try` a nemusí mít tuto úklidovou cestu. Schéma a vložená data nejsou po benchmarku automaticky vrácena do původního stavu.

<a id="symbol-49c4d6625ec78afc"></a>

## `_proc_neni_testovaci_db`

**Umístění / identita:** řádky 58–77, `SYMBOL-49c4d6625ec78afc`. Rozhraní: `_proc_neni_testovaci_db(db_url: str) -> str | None`.

Zpracuje URL přes `urlsplit`; při `ValueError` vrátí důvod odmítnutí. Vyžaduje prefix schématu `postgresql`, nepřítomnost query i fragmentu a po odstranění počátečních lomítek porovná databázové jméno s pevným seznamem. Jeho konkrétní hodnotu tato reference nezveřejňuje. Při splnění těchto textových podmínek vrátí `None`, jinak řetězec důvodu.

Nekontroluje hostitele, uživatele ani skutečné vlastnictví a obsah databáze. Neprovádí připojení. Přijatá URL tedy není sama důkazem, že je cílem bezpečná testovací databáze. Jiné chyby typů či zpracování nejsou vlastním handlerem pokryty. Volá ji `_setup_env`.

<a id="symbol-ef2a788d540e0266"></a>

## `_parse`

**Umístění / identita:** řádky 80–101, `SYMBOL-ef2a788d540e0266`. Rozhraní: `_parse(argv: list[str] | None = None) -> argparse.Namespace`.

Parser nabízí `--days` a `--cadence-min` s převodem `int` a `--db` s defaultem `None`. Číselné defaulty i připojovací default zůstávají skryté. Argument `argv` lze předat přímo, jinak jej zpracuje parser z procesního vstupu. Popis bere z prvního odstavce docstringu odděleného dvojicí konců řádků; jeho obsah nebyl čten.

U explicitního `--db`, které není `None`, kontroluje `urlsplit(args.db).password`. Chybu rozdělení zde převede na `None`; pravdivé nalezené heslo vede k `sys.exit` s diagnostikou. Nejde o zákaz všech možných přihlašovacích cest. Pro chybějící explicitní URL použije samostatnou čtečku níže; ta touto větví kontroly hesla neprochází. Vlastní parser nevyžaduje kladné dny ani kladnou kadenci.

Nápovědu, konverzní chyby a ukončení deleguje na `argparse`; samotná funkce se nepřipojuje. Výsledek používá hlavní blok pro nastavení prostředí a `_main`.

<a id="cfg-43fa1ae944f4c147"></a>

### Čtečka `TEST_DATABASE_URL`

**Umístění / identita:** řádky 98–100, `CFG-43fa1ae944f4c147`, původ `konfigurace-prime-cteni.json#/21`. Je to konfigurace v namespace tohoto benchmarku, **nikoli funkce** nebo alias stejně pojmenované položky jiného modulu.

Pouze při `args.db is None` čte `os.getenv` s klíčem `TEST_DATABASE_URL` a zdrojovým fallbackem. Skutečná hodnota prostředí ani fallback URL nebyly zpřístupněny. Výsledek uloží do `args.db`; pak jej `_setup_env` podrobí textovým podmínkám a nastaví do `DATABASE_URL`. Čtečka sama nepřipojuje databázi a nepotvrzuje její bezpečnost. Explicitní URL, včetně prázdného řetězce, tuto čtečku obchází; další odmítnutí je věcí následujícího guardu.

<a id="symbol-9efaddc4f9e9d8d3"></a>

## `_setup_env`

**Umístění / identita:** řádky 104–120, `SYMBOL-9efaddc4f9e9d8d3`. Rozhraní: `_setup_env(db_url: str) -> str`.

Nejprve volá URL guard a jakýkoli výsledek odlišný od `None` převádí na `sys.exit`. Před touto branou vlastní změny prostředí neprovádí. Po průchodu přiřadí `DATABASE_URL`, nastaví interní `ENVIRONMENT`, připraví další klíče a vytvoří dočasný adresář. Konkrétní hodnoty nejsou součástí reference.

| Klíče / stav | Způsob práce |
|---|---|
| `DATABASE_URL` | Přímé přiřazení vstupu po textovém guardu. |
| `ENVIRONMENT` | Přímé přiřazení neprůhledné zdrojové hodnoty. |
| `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` | `setdefault`; případná existující hodnota zůstává. |
| `DATA_ENCRYPTION_KEY`, `CREDENTIALS_ENCRYPTION_KEY`, `LOG_TO_FILE` | Rovněž `setdefault`, bez čtení hodnot v této práci. |
| `UPLOAD_DIR` | Přímé přiřazení výsledku `tempfile.mkdtemp`. |
| `sys.path` | Přidání vypočtené cesty backendu na začátek. |

Vrací cestu dočasného adresáře. Nevytváří izolovaný snímek prostředí a neobnovuje původní stav. Dílčí selhání může zanechat už provedená přiřazení nebo adresář; vlastní rollback nemá. Přetrvávající externí hodnoty `setdefault` nelze vydávat za nově vytvořené bezpečné testovací nastavení. Volá ji hlavní blok před importy aplikace uvnitř `_main`.

<a id="symbol-b224cc8ddee81264"></a>

## `LoopWatch`

**Umístění / identita:** řádky 123–145, `SYMBOL-b224cc8ddee81264`. Třída poskytuje kooperativní pozorování prodlev event loopu pro `timed`; není hardwarovým měřidlem ani již provedeným výkonnostním testem. Stav obsahuje `max_gap`, `gaps_over_100ms`, `blocked_sum`, `stop` a událost `started`.

<a id="symbol-0f8fb7bbd7c45bc5"></a>

### `LoopWatch.__init__`

**Umístění / identita:** řádky 126–131, `SYMBOL-0f8fb7bbd7c45bc5`. Rozhraní: `__init__(self) -> None`.

Nastaví nulové statistiky, `stop=False` a nový `asyncio.Event`. Sám nespouští úlohu a neprovádí I/O. Konstruktor používá `timed`, pokud volající nedodal watcher. Není tu reset již použité instance ani záchyt chyby při vytvoření události.

<a id="symbol-b35b74f4befba907"></a>

### `LoopWatch.run`

**Umístění / identita:** řádky 133–145, `SYMBOL-b35b74f4befba907`. Rozhraní: `async run(self) -> None`.

Zachytí `perf_counter`, nastaví `started` a do `stop` opakovaně čeká `asyncio.sleep(0.01)`. Prodlevu počítá jako skutečný rozdíl časů minus očekávaných 0,01 sekundy. Maximum aktualizuje pouze směrem vzhůru. Překročení **0,1 sekundy** striktním `>` zvýší počet a přidá celý takto vypočtený gap do `blocked_sum`. Nejde o součet všech intervalů čekání ani o klinickou hranici.

`stop` kontroluje před čekáním; po jeho nastavení může ještě zpracovat již zahájené probuzení. Neprovádí vlastní timeout, reset nebo handler. Stav řízení a chyb používá `timed`.

<a id="symbol-df26033d9333f7b5"></a>

## `timed`

**Umístění / identita:** řádky 148–170, `SYMBOL-df26033d9333f7b5`. Rozhraní: `async timed(label: str, coro, watch: LoopWatch | None = None)`; vrací neanotovaný výsledek čekané korutiny.

Použije předaný watcher nebo novou instanci, založí úlohu jeho `run`, počká na `started` a zachytí začátek měření. V `try` čeká na `coro`; ve `finally` nastaví `stop=True` a čeká na monitorovací úlohu. Teprve po úspěchu této cesty určí celkový čas, vytiskne diagnostiku s `flush=True` a vrátí výsledek.

Celkový čas zahrnuje i následné čekání na ukončení watcheru, ne pouze vlastní korutinu. Chyba korutiny se po úklidové větvi propaguje; chyba watcheru ji může nahradit. Příprava a čekání na `started` jsou před `try`, bez obecného ochranného timeoutu nebo vlastního cancel wrapperu. Opětovné použití již zastaveného watcheru nevymaže událost ani statistiky a nenastaví `stop` zpět.

Volá ji `_main`. Funkce neobsahuje limit pro úspěch testu ani aserci rychlosti, výsledků či cache. Tisk štítku není sám důkazem změřeného výsledku v této dokumentaci.

<a id="symbol-c208ea730dde149b"></a>

## `_seed`

**Umístění / identita:** řádky 173–228, `SYMBOL-c208ea730dde149b`. Rozhraní: `async _seed(session, days: int, cadence_min: int)`; neanotovaná návratová čtveřice je uživatel, počet CGM položek, počet jídel a počet dávek.

Uvnitř importuje modely a `hash_password`, vytvoří syntetického uživatele, přidá jej a čeká na flush pro získání ID. Účet, heslový literál i implementace hashování zůstaly neprůhledné. Zachytí současný čas UTC zaokrouhlený na minutu a počátek určí o `days + 30` dnů dříve; jde o rozsah generované zátěže, nikoli klinické doporučení.

Včetně obou hranic prochází čas od začátku do nyní v krocích `cadence_min`, sestavuje syntetické hodnoty, přidává je po dávkách 2000 položek a provádí flush, potom zpracuje zbytek. Používá místní generátor náhodných čísel, ale i současný čas a UUID4; samotný pevný seed tedy nezaručuje celý totožný dataset.

V denní smyčce vytváří jídla a dávky s typovými enumy `rapid` a `long`, potom zvyšuje den o jeden. Zdrojové číselné hodnoty, rozdělení, limity, názvy a množství těchto fixture nebyly zde zveřejněny ani vyhodnocovány jako medicínský příklad. Nakonec přidá seznamy, čeká na commit a vrátí čtveřici. Nevaliduje kladnost kadence ani rozsah dnů; nulová či záporná kadence nepostupuje k ukončovací časové hranici. Chyby konstruktorů, hashování, flush a commitu se propagují bez vlastního rollback handleru. Volá ji `_main`.

<a id="symbol-f3d6f2003886d452"></a>

## `_main`

**Umístění / identita:** řádky 231–278, `SYMBOL-f3d6f2003886d452`. Rozhraní: `async _main(args: argparse.Namespace, upload_dir: str) -> None`.

Importuje engine/session, `main.app`, modely a oba reportové routery. Účinky těchto importů nebyly posouzeny. Vytvoří async engine s `NullPool` a session factory s `expire_on_commit=False`. V bloku `engine.begin()` předá přes `run_sync` nejprve `Base.metadata.drop_all` a potom `create_all`. To je destruktivní zdrojová cesta, ne operace provedená v této práci ani záruka testovacího cíle.

V první session čeká na `_seed` a tiskne jeho počty a čas. Seed už obsahuje vlastní commit. Ve druhé session znovu načte uživatele a následuje šest volání přes `timed`:

1. Po odstranění upload adresáře `build_report_data` s `request=None`, `save_snapshot=False`, `include_trend=False`.
2. Po dalším odstranění adresáře `build_report_data_cached`, označené jako MISS.
3. Stejná cached funkce znovu, označená jako HIT, bez dalšího odstranění.
4. Po vytvoření neuloženého objektu `ReportToken` a odstranění adresáře `_build_report_artifact` s lokalizací `cs`, označené jako MISS.
5. Znovu artefakt s `cs`, označený jako HIT; potom tisk `len` vráceného objektu dělené 1024 s popiskem `kB`. Typ výsledku, skutečný počet bajtů ani obsah HTML nebyly v tomto zdrojovém rozsahu ověřeny.
6. `get_agp_data_internal` pro uživatele a požadovaný počet dnů.

Objekt tokenu zde vlastní kód nepřidává do session; jeho syntetický literál a expirace zůstaly skryté. MISS/HIT jsou názvy měřicích etap, nikoli aserce skutečného zásahu cache. Implementace volaných funkcí, HTML, cache a AGP se tímto znovu neposuzují.

Po dokončení session čeká na `engine.dispose()`. Tato poslední operace není v lokálním `finally`; předchozí chyba ji může obejít. Schéma, už vložená data a případné souborové účinky nejsou vlastní cestou obnoveny. Vnější `finally` odstraňuje jen dočasný adresář. Přímá volání routerových funkcí nejsou HTTP průchodem ani dokladem nasazení.

<a id="symbol-81c7a9ac2502b99e"></a>

### `_main._clear_cache`

**Umístění / identita:** řádky 254–255, `SYMBOL-81c7a9ac2502b99e`. Rozhraní: `_clear_cache() -> None`; bez argumentů, uzavírá `upload_dir` z [`_main`](#symbol-f3d6f2003886d452).

Volá `shutil.rmtree(upload_dir, ignore_errors=True)` nad celým předaným adresářem. Samo jej znovu nevytváří, neověřuje výsledek a nemaže tím nutně všechny paměťové cache. Vlastní volající jsou tři místa na řádcích 259, 263 a 270. Mezi páry MISS/HIT ani před posledním AGP voláním se znovu nevolá. Případné obnovování adresáře patří nepřečteným implementacím navazujících funkcí.

## Ruční očekávání — NOT_EXECUTED

URL může splnit textový guard a přesto není doložen skutečný testovací server. Režim čtečky prostředí je jinou větví než explicitní kontrola hesla URL. Chyba přípravy může předcházet vnějšímu úklidu, chyba reportu může následovat až po commitu syntetických dat a monitor může přidat čas k době vlastní korutiny. Žádný z těchto případů nebyl vykonán; nejsou tu skutečné rychlosti, nové PASS ani medicínský oracle.

Současný fyzický hash souhlasí s historickým descriptorem, nikoli automaticky s per-ID rawcapture nebo novým schválením starých signatur, AST, source_doc či runtime důkazů. Existující CFG, symboly i LOCAL mají samostatné role; tento návrh nezakládá nové identity ani automatický C1 zápočet.
