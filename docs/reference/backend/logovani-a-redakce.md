# Logování a redakce technického textu

[Reference](../README.md) · [Serverová telemetrie](../../technika/telemetrie-server.md) · [Provoz logů](../../provoz/logy-a-sber-chyb.md)

Úplné karty uvedených modulů. U 58 původních symbolů je zachováno 92 izolovaných kontrol; dvě nové karty ztlumení HTTP knihoven jsou doloženy pouze statickým čtením. DB/souhlasové session a souborový handler byly výslovné paměťové náhrady; strukturované i stdlib logování běželo přes skutečný structlog.

## Modul `backend/utils/logging.py`

<a id="symbol-261526cbe4cd2a49"></a>
### `_env_int`

**ID:** `SYMBOL-261526cbe4cd2a49` · **Umístění:** `backend/utils/logging.py:12`

```python
_env_int(name: str, default: int) -> int
```

Načte kladný celočíselný parametr rotace logu.

**Vstupy, výsledek, účinky a meze:** Chybějící/prázdná hodnota používá default, parsovatelné číslo má minimum 1, neplatné default. Na rozdíl od telemetrické varianty nemá horní mez.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-64c4bd8ad64d7fe9"></a>
### `_add_file_handler`

**ID:** `SYMBOL-64c4bd8ad64d7fe9` · **Umístění:** `backend/utils/logging.py:19`

```python
_add_file_handler(root: logging.Logger, formatter: logging.Formatter) -> None
```

Volitelně připojí rotující souborový log glucobite.log ke kořenovému loggeru.

**Vstupy, výsledek, účinky a meze:** LOG_TO_FILE 0/false/no/off větev vypne. Cílový adresář LOG_DIR default/app/logs vytvoří, výchozí 50MiB a5záloh. OSError při vytvoření adresáře/handleru zaloguje a nechá stdout; ostatní výjimky či chyby setFormatter/addHandler nemají tento catch. Výsledek není důkaz mountu nebo dlouhodobé dostupnosti disku.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-6f0fc053e10958db"></a>
### `_HLUCNE_HTTP_LOGGERY`

**ID:** `SYMBOL-6f0fc053e10958db` · **Umístění:** `backend/utils/logging.py:75` · pojmenovaná konstantní n-tice.

```python
_HLUCNE_HTTP_LOGGERY: tuple[str, ...] = ("httpx", "httpcore")
```

**Účel:** Vyjmenuje dva konkrétní loggery, jejichž běžné HTTP zprávy mají být ztlumeny, protože adresa požadavku může nést klíč objektu přijímací schránky.

**Vstupy a výsledek:** Pevná uspořádaná n-tice řetězců `httpx`, `httpcore`, bez uživatelského přepínače. Nejde o seznam všech loggerů ani o vzor pro přepis obsahu zpráv.

**Použití a meze:** Čte ji `ztlum_http_knihovny`. Sama nic nenastavuje, neodesílá a nerediguje. Je to skutečná pojmenovaná deklarace v modulu; zdejší karta byla vytvořena ručním statickým čtením bez parseru nebo běhu aplikace.

<a id="symbol-24d297e68e961263"></a>
### `ztlum_http_knihovny`

**ID:** `SYMBOL-24d297e68e961263` · **Umístění:** `backend/utils/logging.py:78–88`

```python
ztlum_http_knihovny() -> None
```

**Účel:** Omezí běžné HTTP výpisy dvou knihoven nastavením jejich pojmenovaných loggerů na úroveň `WARNING`.

**Vstupy:** Bez argumentů; čte `_HLUCNE_HTTP_LOGGERY` a procesní registr standardního `logging`.

**Výsledek a postup:** Vrací `None`. Pro `httpx` a potom `httpcore` zavolá `logging.getLogger(name).setLevel(logging.WARNING)`. Nastavení se tak vztahuje i na debug start serveru: `setup_logging` helper zavolá po nastavení root úrovně INFO/DEBUG a před připojením souborového handleru.

**Vedlejší účinky a životní cyklus:** Mění úrovně těchto dvou loggerů v aktuálním procesu. Opakované volání znovu nastaví stejnou hodnotu; pozdější jiný zásah ji může změnit. Helper sám nepíše soubory, nečte databázi a neprovádí HTTP požadavek.

**Chyby a meze:** Získání a nastavení každého loggeru má vlastní `except Exception: pass`; po chybě prvního se pokračuje druhým. Neúspěch se zde nehlásí a příslušná úroveň se nemusí změnit. Jde o ztlumení úrovní, nikoli redakci nebo anonymizaci URL. Varování a chyby zůstávají nad prahem; helper nekontroluje jejich obsah, všechny potomky loggerů ani všechny možné handlery a nezaručuje, že se URL jinde nevypíše.

**Volající a návaznosti:** `backend/main.py` při startu volá `setup_logging(debug=settings.debug)`. Dále se helper výslovně volá na úrovni modulu při importu `services.donation_schranka`, i pro jiný vstup, který startupové nastavení nepoužil. Tento importní vedlejší účinek není síťové odeslání balíčku.

**Ověření:** Ruční statické čtení helperu, konstanty a obou volajících míst. Aplikace, testovací loggery, import modulu ani knihovní požadavky zde nebyly spuštěny. Starší izolované důkazy ostatních symbolů se na tuto novou kartu nepřenášejí.

<a id="symbol-990dee11eb369c66"></a>
### `setup_logging`

**ID:** `SYMBOL-990dee11eb369c66` · **Umístění:** `backend/utils/logging.py:91`

```python
setup_logging(debug: bool=False) -> None
```

Zapojí structlog i stdlib logy do jednotného formátování, stdout a volitelného souboru.

**Vstupy, výsledek, účinky a meze:** Procesory přidají kontext/logger/úroveň/čas/stack, převedou výjimku, odbočí do telemetrie a pak vykreslí JSON nebo debug konzoli. Vymaže seznam dosavadních root handlerů bez jejich výslovného close a nastaví INFO/DEBUG. Potom zavolá ztlum_http_knihovny, které nastavuje konkrétní loggery httpx/httpcore na WARNING; toto platí i při debug=True. Původní procesory a zapojení výstupů tím nejsou nově vykonaným testem ověřeny. Foreign_pre_chain běží pro každý handler, takže stdlib chyba při stdout+souboru přispěje dvakrát; původní structlog event jednou. Telemetrická redakce nemění původní stdout/souborový log.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-6da639a4d2f90459"></a>
### `get_logger`

**ID:** `SYMBOL-6da639a4d2f90459` · **Umístění:** `backend/utils/logging.py:148`

```python
get_logger(name: str=__name__) -> structlog.stdlib.BoundLogger
```

Vrátí structlog logger s předaným jménem.

**Vstupy, výsledek, účinky a meze:** Sám nenastavuje handlery ani neukládá událost. Jméno následně slouží jako modul v serverové telemetrii; strukturované klíče je třeba vykládat podle procesorového allowlistu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

## Modul `backend/utils/log_redaction.py`

<a id="symbol-29436cc47ee02062"></a>
### `mask_serial`

**ID:** `SYMBOL-29436cc47ee02062` · **Umístění:** `backend/utils/log_redaction.py:121`

```python
mask_serial(serial: Optional[str]) -> str
```

Převede sériový řetězec na stabilní krátký otisk pro porovnávání logů.

**Vstupy, výsledek, účinky a meze:** SHA-256 UTF-8 s errors=replace, prvních 8 hex znaků s předponou sn#; prázdný vstup sn#—. Bez soli a s krátkým výstupem nejde o kryptografickou anonymitu; shodu s mobilní verzí lze ověřit na stejném syntetickém vstupu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-42ad135aa580f95d"></a>
### `redact_technical`

**ID:** `SYMBOL-42ad135aa580f95d` · **Umístění:** `backend/utils/log_redaction.py:135`

```python
redact_technical(text: Optional[str]) -> Optional[str]
```

Postupně maskuje známé vzory tajemství, identifikátorů a zdravotních hodnot v technickém textu.

**Vstupy, výsledek, účinky a meze:** None zachová; jiný vstup převede str(). Pořadí: klíče/tokeny, identifikátory, klinické klíče/blízká čísla/jednotky, dlouhá čísla. Neznámá volná próza může zůstat. Catch vrací \<redaction-failed>, nikoli původní nepročištěný text.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-70f519035318dcbe"></a>
### `redact_technical.lambda#1`

**ID:** `SYMBOL-70f519035318dcbe` · **Umístění:** `backend/utils/log_redaction.py:149`

```python
lambda m
```

V náhradě PRAGMA key/rekey zachová název příkazu a nahradí hodnotu.

**Vstupy, výsledek, účinky a meze:** Regex match vstup, výsledný String s \<redacted>. Neprovádí SQL ani načtení skutečného klíče.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-00218f5feb592471"></a>
### `redact_technical.lambda#2`

**ID:** `SYMBOL-00218f5feb592471` · **Umístění:** `backend/utils/log_redaction.py:152`

```python
lambda m
```

Zachová název rozpoznaného tajného klíče a skryje jeho hodnotu.

**Vstupy, výsledek, účinky a meze:** Výstup key=\<redacted>, včetně hodnot rozpoznaných za uvozovkou před dvojtečkou. Nejde o strukturovaný JSON parser a nemusí zachovat původní syntaxi.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-9a58304243477b61"></a>
### `redact_technical.lambda#3`

**ID:** `SYMBOL-9a58304243477b61` · **Umístění:** `backend/utils/log_redaction.py:153`

```python
lambda m
```

V rozpoznaném URL parametru zachová jeho prefix a skryje hodnotu.

**Vstupy, výsledek, účinky a meze:** Náhrada používá první skupinu regexu a \<redacted>. Další URL text podléhá pouze ostatním pravidlům.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-43a84f0e2ef138a0"></a>
### `redact_technical.lambda#4`

**ID:** `SYMBOL-43a84f0e2ef138a0` · **Umístění:** `backend/utils/log_redaction.py:158`

```python
lambda m
```

Nahradí rozpoznanou sériovou hodnotu stabilním otiskem mask_serial.

**Vstupy, výsledek, účinky a meze:** Zachovává rozpoznaný název pole; nejde o odstranění vazby mezi dvěma shodnými sériemi.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-2e8fc4ce6cd18cbb"></a>
### `redact_technical.lambda#5`

**ID:** `SYMBOL-2e8fc4ce6cd18cbb` · **Umístění:** `backend/utils/log_redaction.py:164`

```python
lambda m
```

Nahradí hodnotu rozpoznaného klinického klíče markerem \<phi>.

**Vstupy, výsledek, účinky a meze:** Ponechá název pole a znak =. Regex může z více slov hodnoty zachytit pouze odpovídající část; není úplnou redakcí přirozeného textu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-4579b06107ed2235"></a>
### `redact_technical.lambda#6`

**ID:** `SYMBOL-4579b06107ed2235` · **Umístění:** `backend/utils/log_redaction.py:166`

```python
lambda m
```

Nahradí číselnou hodnotu v povolené blízkosti klinického slova.

**Vstupy, výsledek, účinky a meze:** Zachová první dvě skupiny: klinické slovo a oddělující text. Pravidlo záměrně nepřekračuje tečku, dvojtečku, lomítko nebo newline, aby ponechalo řádky stack trace.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-d28de9375b9e3b7f"></a>
### `sanitize_technical_text`

**ID:** `SYMBOL-d28de9375b9e3b7f` · **Umístění:** `backend/utils/log_redaction.py:181`

```python
sanitize_technical_text(text: Optional[str], max_len: int, *, collapse_ws: bool=False) -> Optional[str]
```

Provede redakci, trim a pevný řez délky, volitelně sloučí bílé znaky.

**Vstupy, výsledek, účinky a meze:** Prázdný/None výsledek je None; collapse_ws převede souvislý whitespace na jednu mezeru. Řez přichází až po redakci. Funkce sama neověřuje kladnost max_len, současné volající předávají délkové stropy.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-755cfa0040a06e02"></a>
### `normalize_error_kind`

**ID:** `SYMBOL-755cfa0040a06e02` · **Umístění:** `backend/utils/log_redaction.py:276`

```python
normalize_error_kind(raw: Optional[str], *, max_len: int=80, fallback: Optional[str]='unstructured_log') -> Optional[str]
```

Převede neprázdný text na krátký klíč pro skupinové počítání.

**Vstupy, výsledek, účinky a meze:** Po redakci prvního řádku přijme token, jinak třídu výjimky, jinak nejvýše 3 počáteční ASCII slova do překážky či klinického stopslova; jinak fallback. Prázdný text vrací None i při fallbacku. Stopslova se uplatní až ve větvení slovní věty: samostatný token glucose projde první větví. Výjimka vrací fallback.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-d21b99fce1d6c478"></a>
### `merge_dropped_text`

**ID:** `SYMBOL-d21b99fce1d6c478` · **Umístění:** `backend/utils/log_redaction.py:331`

```python
merge_dropped_text(message: Optional[str], *pairs: 'tuple[Optional[str], Optional[str]]') -> Optional[str]
```

Předřadí do zprávy texty, které se liší od normalizovaného klíče a dosud ve zprávě nejsou.

**Vstupy, výsledek, účinky a meze:** Dvojice raw/normalized a původní message; nové části spojí |. Vynechá totožný text, substring původní zprávy a stejné nové části. Sama nic nerediguje ani neomezuje, to provádí následný sanitize_detail.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-00506a2d4f98c61e"></a>
### `redact_log_context`

**ID:** `SYMBOL-00506a2d4f98c61e` · **Umístění:** `backend/utils/log_redaction.py:456`

```python
redact_log_context(event_dict: dict, *, skip_keys: 'frozenset[str] | set[str] | None'=None) -> 'tuple[Optional[str], int]'
```

Z povolených jednoduchých položek sestaví stabilně seřazený technický kontext a počet odmítnutí.

**Vstupy, výsledek, účinky a meze:** Neznámé/_klíče a None či strukturované/bytes hodnoty se počítají jako dropped; explicitní skip se nepočítá. Hodnoty sanitizuje s limitem 120 a collapse_ws, celý výsledek dále omezuje volající. Názvy odmítnutých klíčů nevrací. Smíšené typy klíčů mohou selhat už v sorted a vrátit \<redaction-failed>.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

## backend/tests/test_logging_not_silenced_by_alembic_2026_09_04.py

Tento oddíl popisuje celý testový modul ve zdrojovém stavu 8. listopadu 2026. Navazuje na [nastavení logování](#symbol-990dee11eb369c66), [start serveru](../../technika/start-serveru.md) a [životní cyklus a migrace](zivotni-cyklus.md). Výše uvedené produkční karty i jejich starší důkazy si zachovávají vlastní zdrojový stav.

Testy zde nebyly spuštěny ani importovány. Popis zachycuje jejich zamýšlené textové kontroly; nepotvrzuje skutečný běh migrace, výslednou konfiguraci loggerů, dostupnost logu nebo správné chování aplikace. Obsah produkčních souborů, nastavení ani provozních logů se při tomto zdrojovém čtení neotevíral.

<a id="logging-alembic-testy-modul"></a>
### Testový modul a jeho napojení

Historický kontext `LOCAL:PYMODULE:backend/tests/test_logging_not_silenced_by_alembic_2026_09_04.py` je vazba na soubor bez nového symbolového ID. Modul obsahuje pomocnou funkci `_read` a čtyři testové funkce. Šest evidovaných jednotek tedy znamená modul a pět deklarací, nikoli šest testů.

Při případném načtení modulu se importuje standardní `Path`, určí se `BACKEND` z vyřešené cesty tohoto testového souboru přes `parents[1]` a deklarují se funkce. V obvyklém umístění souboru je základem adresář `backend`. Modul sám testy na nejvyšší úrovni nevolá, nemá vlastní příkazovou řádku ani deklarované fixture, setup nebo teardown. Vnější testovací infrastruktura zde znovu prověřena nebyla.

Vlastní testy neimportují ani nevykonávají `main.py`, migrační `env.py` nebo Alembic. Pomocí `_read` čtou jejich text, případně text `alembic.ini`, a hledají přesné řetězce. Každá testová funkce čte soubor znovu; nevyužívá sdílenou mezipaměť ani společný konzistentní snímek všech souborů. Stav souborů se mezi čteními může změnit.

Tato kontrola nerozumí syntaxi Pythonu ani oddílům INI. Hledaný text může být v komentáři, řetězci nebo nesouvisející větvi; naopak jiný zápis ekvivalentního kódu může kontrolou neprojít. Přítomnost řetězce se proto nezaměňuje za vykonané volání, účinné nastavení nebo zachovaný logový výstup.

<a id="symbol-bcfe02f7df2e469f"></a>
### _read

Identita `SYMBOL-bcfe02f7df2e469f`, současná deklarace na řádcích 42–45.

```python
_read(relative: str) -> str
```

**Účel a vstupy:** Pomocník načte text souboru. Argument spojí s globálním `BACKEND`; anotace `str` sama neprovádí kontrolu typu. Současné testy předávají pevné softwarové cesty `migrations/env.py`, `main.py` a `alembic.ini`.

**Postup a výstup:** Nejprve přes `assert path.is_file()` ověří, že cíl je soubor, a potom vrátí celý výsledek `read_text(encoding="utf-8")`. Neparsuje soubor, nestreamuje jej a nemá vlastní limit velikosti.

**Účinky a chyby:** Při vykonání kontroluje souborový systém a čte soubor. Nepravdivá kontrola přítomnosti vyvolá při zapnutých asercích `AssertionError`. Chyby přístupu, čtení nebo dekódování UTF-8 se místně nezachycují. Soubor může mezi kontrolou a čtením zmizet nebo se změnit; pomocník nemá opakování ani náhradní výsledek.

**Meze:** Spojení cesty samo nezaručuje uzavření do adresáře backendu. Pomocník neodmítá absolutní cestu, rodičovské segmenty ani cíl přes symbolický odkaz; není obecnou bezpečnostní validací cest. Při optimalizaci Pythonu `-O` může zmizet aserce včetně volání `is_file`, vlastní `read_text` však zůstává. Tento oddíl nezkoušel žádný takový vstup ani neotevíral cílové produkční soubory.

<a id="symbol-9e58b026fb9b9177"></a>
### test_env_py_nevypina_existujici_loggery

Identita `SYMBOL-9e58b026fb9b9177`, současná deklarace na řádcích 48–59.

```python
test_env_py_nevypina_existujici_loggery() -> None
```

**Účel a vstupy:** Bez parametrů načte přes `_read` text `migrations/env.py`. Jde o zamýšlenou regresní kontrolu zachování existujících loggerů při konfiguraci migrací.

**Postup a výstup:** Nejprve vyžaduje podřetězec `fileConfig(` a potom samostatně `disable_existing_loggers=False`. Obě hledání rozlišují velikost písmen a používají přesný zápis. Po dokončení bez výjimky funkce implicitně vrátí `None`; nevrací potvrzení skutečného stavu loggerů.

**Chyby, účinky a meze:** Jedno načtení souboru předchází oběma asercím. První neúspěšná aserce nebo chyba čtení ukončí funkci; místní zachycení, obnova nebo úklid zde nejsou. Dvě nalezené části nemusí patřit ke stejnému volání. Výskyt v komentáři nebo neaktivní části textu může stačit, jiná mezera před závorkou či kolem přiřazení může naopak vést k nesouladu. Test nepozoruje handlery, události ani skutečný výpis logu.

<a id="symbol-68882df34f261091"></a>
### test_env_py_respektuje_configure_logger

Identita `SYMBOL-68882df34f261091`, současná deklarace na řádcích 62–71.

```python
test_env_py_respektuje_configure_logger() -> None
```

**Účel a vstupy:** Bez parametrů znovu načte `migrations/env.py`. Ověřuje přítomnost softwarových znaků zamýšlené volby `configure_logger` v textu migračního prostředí.

**Postup a výstup:** Jedna aserce spojuje operátorem `and` hledání `attributes.get(` a tokenu `"configure_logger"` v témže textu. Je-li první podmínka nepravdivá, druhé hledání se v této aserci nevyhodnotí. Bez chyby má funkce implicitní návrat `None`.

**Chyby, účinky a meze:** Čte přes pomocníka jeden soubor a případnou chybu nebo `AssertionError` propouští. Samostatné výskyty obou částí nedokládají, že je konkrétní klíč čten právě tímto voláním, jaká je jeho výchozí hodnota nebo zda podmínka skutečně chrání konfiguraci logování. Jiný typ uvozovek může přesné textové očekávání porušit, i když program používá stejný klíč.

<a id="symbol-5adef95cc46a3417"></a>
### test_main_py_vypina_alembicu_konfiguraci_logovani

Identita `SYMBOL-5adef95cc46a3417`, současná deklarace na řádcích 74–81.

```python
test_main_py_vypina_alembicu_konfiguraci_logovani() -> None
```

**Účel a vstupy:** Bez parametrů načte text `main.py`. Směřuje k předání volby, aby migrační konfigurace nepřevzala logování aplikace.

**Postup a výstup:** Vyžaduje přesný podřetězec `alembic_cfg.attributes["configure_logger"] = False`. Samotný test tuto hodnotu nenastavuje a aplikaci nespouští. Po úspěšném dokončení těla implicitně vrátí `None`.

**Chyby, účinky a meze:** Chyba čtení nebo nesplněná aserce se šíří bez místní obnovy. Přítomnost přiřazení v textu neprokazuje jeho vykonání před migrací, identitu objektu konfigurace ani použití právě této konfigurace. Výskyt v komentáři nebo neaktivním kódu může projít; změna mezer či uvozovek může přesnou kontrolu zneplatnit. Skutečný [startup callback migrace](zivotni-cyklus.md#symbol-5a04de36c8235794) má vlastní popis a zdrojový stav.

<a id="symbol-0a71095354749668"></a>
### test_alembic_ini_ma_porad_root_na_warn

Identita `SYMBOL-0a71095354749668`, současná deklarace na řádcích 84–98.

```python
test_alembic_ini_ma_porad_root_na_warn() -> None
```

**Účel a vstupy:** Bez parametrů načte přes `_read` text `alembic.ini`. Název vyjadřuje zamýšlenou regresní kontrolu úrovně kořenového loggeru.

**Postup a výstup:** Aserce vyžaduje doslovný podřetězec `level = WARN` kdekoli v načteném textu. Funkce neparsuje INI, nevybírá oddíl loggeru a nezjišťuje jeho skutečnou úroveň. Pokud tělo skončí bez výjimky, implicitně vrátí `None`.

**Chyby, účinky a meze:** Chyby čtení a asercí se nezachycují. Shoda v jiném oddílu nebo komentáři může stačit; jiná velikost písmen či mezery mohou kontrolu porušit. Test sám konfiguraci Alembicu nenačítá a nezaručuje efektivní úroveň kořenového loggeru ani to, že je logování povolené.

### Společné hranice ověření

Čtyři funkce před asercemi vždy volají `_read`. Při vypnutí asercí pomocí `-O` mohou zmizet vlastní textové kontroly, načítání přiřazených textů však zůstává. Pouhé dokončení takového běhu tedy není důkazem ověření jejich podmínek. Následky selhání jednoho testu pro další testy závisejí na vnějším běhovém prostředí, které zde nebylo spuštěno ani znovu prověřeno.

Vlastní těla těchto testů nic nezapisují, neprovádějí SQL nebo migraci a neposílají HTTP požadavek. Při skutečném vykonání však pracují se souborovým systémem. Nemají vlastní časový limit, opakování nebo společnou transakci. Tento oddíl je výklad testových očekávání; původní důkazy produkčního logování, souborových handlerů, redakce, telemetrie a migrací se na něj nepřenášejí a opačně se čtením tohoto testu neobnovují.
