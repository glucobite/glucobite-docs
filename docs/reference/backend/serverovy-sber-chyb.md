# Serverový sběrač technických chyb

[Reference](../README.md) · [Serverová telemetrie](../../technika/telemetrie-server.md) · [Provoz logů](../../provoz/logy-a-sber-chyb.md)

Úplné karty uvedených modulů. Celé dokumentační ověření má 58symbolů a92izolovaných kontrol původních těl. DB/souhlasové session a souborový handler byly výslovné paměťové náhrady; strukturované i stdlib logování běželo přes skutečný structlog.

## Modul `backend/utils/logging_telemetry.py`

<a id="symbol-877fb93191c7c885"></a>
### `_load_noise_rules`

**ID:** `SYMBOL-877fb93191c7c885` · **Umístění:** `backend/utils/logging_telemetry.py:263`

```python
_load_noise_rules(path: str=_NOISE_RULES_PATH) -> tuple[tuple, Optional[str]]
```

Načte celý seznam pojmenovaných výjimek ze souboru JSON nebo vrátí prázdný seznam s chybou.

**Vstupy, výsledek, účinky a meze:** Každé pravidlo musí mít unikátní id [a-z0-9_]+, neprázdný logger bez mezery a prefix alespoň 10 znaků bez apostrofu a newline. Neověřuje reason/since. Jediná vadná položka zneplatní celý soubor. Výjimku zachytí do textu chyby; nevrací částečný filtr.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-015ca925e81d5733"></a>
### `_env_bool`

**ID:** `SYMBOL-015ca925e81d5733` · **Umístění:** `backend/utils/logging_telemetry.py:315`

```python
_env_bool(name: str, default: bool) -> bool
```

Vyloží procesní přepínač podle čtyř kladných textů.

**Vstupy, výsledek, účinky a meze:** Trimovaný lowercase 1/true/yes/on je True, jiná přítomná hodnota včetně prázdna je False. Jen chybějící proměnná používá default.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-2e314924028c4840"></a>
### `_env_int`

**ID:** `SYMBOL-2e314924028c4840` · **Umístění:** `backend/utils/logging_telemetry.py:322`

```python
_env_int(name: str, default: int, lo: int, hi: int) -> int
```

Přečte celé číslo z prostředí a omezí je na zadané minimum a maximum.

**Vstupy, výsledek, účinky a meze:** Neparsovatelný vstup vrátí default. Konfigurační konstanty volají tuto funkci při importu; pozdější změna prostředí je sama nepřepočítá.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-ce5718b1552705f6"></a>
### `_enabled`

**ID:** `SYMBOL-ce5718b1552705f6` · **Umístění:** `backend/utils/logging_telemetry.py:333`

```python
_enabled() -> bool
```

Přečte SERVER_ERROR_TELEMETRY_ENABLED, výchozí True.

**Vstupy, výsledek, účinky a meze:** Volá se při průchodu loggerového procesoru a při vykazování stavu. Přímý collector.capture/record_server_error ani flush_once tento přepínač samy nekontrolují.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-9fd357b00135247b"></a>
### `_capture_warnings`

**ID:** `SYMBOL-9fd357b00135247b` · **Umístění:** `backend/utils/logging_telemetry.py:337`

```python
_capture_warnings() -> bool
```

Přečte SERVER_ERROR_TELEMETRY_CAPTURE_WARNINGS, výchozí True.

**Vstupy, výsledek, účinky a meze:** Týká se větve warning/warn v procesoru. Ani True nesbírá warning bez přítomného chybového klíče; přímý sběr se touto bránou neřídí.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-699a264654c9afeb"></a>
### `_now`

**ID:** `SYMBOL-699a264654c9afeb` · **Umístění:** `backend/utils/logging_telemetry.py:358`

```python
_now() -> datetime
```

Vrátí současný timezone-aware UTC čas.

**Vstupy, výsledek, účinky a meze:** Společný zdroj časů sběru, flush a vyhodnocení stavu. Monotónní čas cache je odlišný a měří jej time.monotonic.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-6144b358a69bab62"></a>
### `_coerce_user_id`

**ID:** `SYMBOL-6144b358a69bab62` · **Umístění:** `backend/utils/logging_telemetry.py:377`

```python
_coerce_user_id(value: Any) -> Optional[int]
```

Převede kandidáta vlastníka na kladné int nebo None pro běžný neplatný vstup.

**Vstupy, výsledek, účinky a meze:** Bool vylučuje, řetězec 7 přijme a float2.9 zkrátí na 2. Zachytí TypeError/ValueError, nikoli OverflowError z infinity. Volající capture má širší catch, takže chyba tohoto helperu obvykle zahodí sběr místo pádu requestu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-3a113714785a5653"></a>
### `bind_request_user`

**ID:** `SYMBOL-3a113714785a5653` · **Umístění:** `backend/utils/logging_telemetry.py:388`

```python
bind_request_user(user_id: Any) -> None
```

Zapíše normalizovaného kandidáta do privátního ContextVar aktuálního kontextu.

**Vstupy, výsledek, účinky a meze:** Výjimky potlačí. AuthService jej volá po zjištění uživatele; nepřidává user_id do structlog contextu a nekontroluje souhlas. Asynchronní potomek může zdědit kontext podle pravidel ContextVar; není to globální singleton účtu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-06960dd141e3a214"></a>
### `current_request_user`

**ID:** `SYMBOL-06960dd141e3a214` · **Umístění:** `backend/utils/logging_telemetry.py:396`

```python
current_request_user() -> Optional[int]
```

Vrátí aktuálního kandidáta z ContextVar.

**Vstupy, výsledek, účinky a meze:** Výchozí hodnota i chyba jsou None. Čisté čtení paměti bez autentizace a databázového dotazu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-5987c2bc71d93081"></a>
### `invalidate_consent_cache`

**ID:** `SYMBOL-5987c2bc71d93081` · **Umístění:** `backend/utils/logging_telemetry.py:427`

```python
invalidate_consent_cache(user_id: Optional[int]=None) -> None
```

Zneplatní celou cache nebo jednoho uživatele a zvýší generaci invalidací.

**Vstupy, výsledek, účinky a meze:** Pod zámkem maže hodnotu a eviduje generaci uživatele nebo globálního clear. Při stropu 10000 záznamů invalidací vyprázdní jejich mapu a nastaví globální generační hranici; ostatní hodnoty consent cache tato jednotlivá větev fyzicky nemaže. Chyby potlačí.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-4cce78b2526986a7"></a>
### `_drop_invalidated_since`

**ID:** `SYMBOL-4cce78b2526986a7` · **Umístění:** `backend/utils/logging_telemetry.py:448`

```python
_drop_invalidated_since(user_ids: set[int], generation: int) -> set[int]
```

Z množiny povolených odstraní uživatele odvolané po předané generaci.

**Vstupy, výsledek, účinky a meze:** Novější globální clear vrací prázdnou množinu. Jednotlivá invalidace vyřadí pouze příslušné ID. Výjimka vrací prázdnou množinu, aby nejistota nemohla přidat vazbu na osobu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-46abea5fb5fcc498"></a>
### `_consent_generation`

**ID:** `SYMBOL-46abea5fb5fcc498` · **Umístění:** `backend/utils/logging_telemetry.py:462`

```python
_consent_generation() -> int
```

Pod zámkem přečte současnou generaci cache.

**Vstupy, výsledek, účinky a meze:** Nevykonává dotaz ani změnu. Vrácené číslo slouží k ověření, že během await nevznikla invalidace.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-dba216513e4c866b"></a>
### `_cached_consent`

**ID:** `SYMBOL-dba216513e4c866b` · **Umístění:** `backend/utils/logging_telemetry.py:467`

```python
_cached_consent(user_ids: set[int]) -> tuple[set[int], set[int]]
```

Rozdělí kandidáty na jistě povolené a neznámé podle monotónní expirace.

**Vstupy, výsledek, účinky a meze:** Platné false nepatří do žádné návratové množiny a znovu se nedotazuje. Expires<=now je unknown; přes komentář se prošlá položka v tomto helperu fyzicky nemaže. Nevztahuje se na verzi textu souhlasu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-a8f82735ef009a00"></a>
### `_store_consent`

**ID:** `SYMBOL-a8f82735ef009a00` · **Umístění:** `backend/utils/logging_telemetry.py:483`

```python
_store_consent(results: dict[int, bool], expected_gen: Optional[int]=None) -> bool
```

Uloží výsledek zjišťování souhlasu s TTL, pokud stále platí očekávaná generace.

**Vstupy, výsledek, účinky a meze:** Při neshodě expected_gen nic nevloží a vrátí False. Jinak vloží boolean hodnoty se společnou monotónní expirací a vrátí True. Bez expected_gen generační kontrolu vynechá.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-31cf1fb60ae3ea39"></a>
### `_diagnostics_purpose`

**ID:** `SYMBOL-31cf1fb60ae3ea39` · **Umístění:** `backend/utils/logging_telemetry.py:496`

```python
_diagnostics_purpose() -> str
```

Vrátí hodnotu enumu ANALYTICS_DIAGNOSTICS nebo literál analytics_diagnostics.

**Vstupy, výsledek, účinky a meze:** Lazy import omezuje cyklus logování/modelů. Nedostupný model neblokuje sběr, použije se známý název účelu; nejde o dotaz na udělení souhlasu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-3aeb79409b9ad5fb"></a>
### `_resolve_consented_users`

**ID:** `SYMBOL-3aeb79409b9ad5fb` · **Umístění:** `backend/utils/logging_telemetry.py:514`

```python
_resolve_consented_users(user_ids: set[int]) -> set[int]
```

Ve vlastní čtecí session doplní stav souhlasu neznámých kandidátů a vrátí povolené.

**Vstupy, výsledek, účinky a meze:** Řadí řádky podle ID vzestupně, takže nejvyšší ID daného uživatele přepíše předchozí status; jen přesné granted povolí vazbu. Chybějící řádek je false. Neplatná generace zahodí novou odpověď a po await znovu filtruje také dřívější cache hits. Chyba dotazu varuje a nové vazby nepovolí; sběr události tím není zakázán.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-b23ad62b89db9340"></a>
### `on_consent_revoked`

**ID:** `SYMBOL-b23ad62b89db9340` · **Umístění:** `backend/utils/logging_telemetry.py:589`

```python
on_consent_revoked(user_id: int) -> None
```

Zahodí místní souhlas a kandidáta vlastníka v již naplněném bufferu.

**Vstupy, výsledek, účinky a meze:** Neplatné běžné ID je bez účinku. Volá invalidate_consent_cache a collector.forget_user. Nemění již drénovanou dávku ani uloženou DB; ty chrání generační kontroly a navazující úklid souhlasu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-42126243fc9b037c"></a>
### `_norm_module`

**ID:** `SYMBOL-42126243fc9b037c` · **Umístění:** `backend/utils/logging_telemetry.py:612`

```python
_norm_module(raw: Optional[str]) -> Optional[str]
```

Převede jméno loggeru na krátký skupinový identifikátor serverového místa chyby.

**Vstupy, výsledek, účinky a meze:** Lowercase a–z/0–9/underscore/tečka/pomlčka, ostatní skupiny znaků na underscore, odstranění krajních _ a teček, limit 60. Ukládá se do screen, který na serveru není obrazovkou telefonu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-dadcfdf477641f9f"></a>
### `_exception_class`

**ID:** `SYMBOL-dadcfdf477641f9f` · **Umístění:** `backend/utils/logging_telemetry.py:624`

```python
_exception_class(text: Optional[str]) -> Optional[str]
```

Vyhledá první řádek textu začínající podporovaným názvem třídy výjimky.

**Vstupy, výsledek, účinky a meze:** Regex rozpoznává ASCII jméno s příponou Error/Exception/Warning/Exit/Interrupt, vrátí nejvýše 80 znaků; jinak None. Neimportuje ani nespouští pojmenovanou třídu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-6e694767a2daf1e7"></a>
### `_first_str`

**ID:** `SYMBOL-6e694767a2daf1e7` · **Umístění:** `backend/utils/logging_telemetry.py:634`

```python
_first_str(event_dict: dict, *keys: str) -> Optional[str]
```

Vybere první neprázdný text z vyjmenovaných klíčů logu.

**Vstupy, výsledek, účinky a meze:** String vrací v původním tvaru po kontrole trimu. Jednoduchou nenulovou hodnotu převádí str(); dict/list/tuple/set přeskočí. Redakce a limit přijdou až dále.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-372c67f62ff9d6d3"></a>
### `_first_int`

**ID:** `SYMBOL-372c67f62ff9d6d3` · **Umístění:** `backend/utils/logging_telemetry.py:646`

```python
_first_int(event_dict: dict, *keys: str) -> Optional[int]
```

Vybere první hodnotu převoditelnou na HTTP status 100–599.

**Vstupy, výsledek, účinky a meze:** Bool přeskočí. Int() může zkrátit desetinné číslo; TypeError/ValueError přeskočí, OverflowError nemá vlastní catch. Používá se při převodu obecného logového eventu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-ff305e96c65196d7"></a>
### `_normalize_endpoint`

**ID:** `SYMBOL-ff305e96c65196d7` · **Umístění:** `backend/utils/logging_telemetry.py:662`

```python
_normalize_endpoint(raw: Optional[str]) -> Optional[str]
```

Lazy zavolá společnou normalizaci endpointu ze služby app-errors.

**Vstupy, výsledek, účinky a meze:** Prázdno nebo chyba importu/normalizace vrací None. Při nedostupnosti služby neponechá syrovou URL s tokenem jako náhradní hodnotu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-d4680c9e5906080c"></a>
### `ServerErrorCollector`

**ID:** `SYMBOL-d4680c9e5906080c` · **Umístění:** `backend/utils/logging_telemetry.py:680`

```python
ServerErrorCollector()
```

Drží omezený paměťový buffer serverových chyb a provozní počitadla v jednom procesu.

**Vstupy, výsledek, účinky a meze:** Klíč obsahuje source,severity,kind,code,status,endpoint,module; účet ani HTTP metoda nejsou součástí klíče. Threading.Lock chrání operace bufferu. Nemá trvalé úložiště a není společný pro více workerů; některé flush čítače se aktualizují mimo tento zámek.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-d3a3a7894cbc1903"></a>
### `ServerErrorCollector.__init__`

**ID:** `SYMBOL-d3a3a7894cbc1903` · **Umístění:** `backend/utils/logging_telemetry.py:690`

```python
__init__(self, max_keys: int=MAX_KEYS) -> None
```

Inicializuje zámek, prázdný buffer, kapacitu a nulové statistiky.

**Vstupy, výsledek, účinky a meze:** Default kapacita pochází z importní konfigurace. Konstruktor vlastní parametr max_keys dodatečně neořezává; nevytváří DB session ani soubor.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-fe02f9c90e065aca"></a>
### `ServerErrorCollector.capture`

**ID:** `SYMBOL-fe02f9c90e065aca` · **Umístění:** `backend/utils/logging_telemetry.py:714`

```python
capture(self, *, source: str, severity: str, error_kind: str, error_code: Optional[str]=None, module: Optional[str]=None, endpoint: Optional[str]=None, http_method: Optional[str]=None, http_status: Optional[int]=None, message: Optional[str]=None, stack: Optional[str]=None, context: Optional[str]=None, occurred_at: Optional[datetime]=None, count: int=1, user_id: Any=None) -> bool
```

Normalizuje novou chybu a synchronně ji přidá nebo přičte ve vlastním bufferu.

**Vstupy, výsledek, účinky a meze:** Běžné chyby potlačí a zvýší dropped. Captured i last_capture se mění před kontrolou plné kapacity. Opakování drží první detail/metodu/first_at a zvýší count; rozdílní kandidáti vlastníka vedou k trvalému None pro tuto položku. Nový klíč nadkapacity se zahodí. Endpoint očekává již normalizovaný od wrapperu; přímé volání jej znovu nečistí. Přepínač enabled zde není.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-cd8d7411ab9eb7f1"></a>
### `ServerErrorCollector.note_noise_filtered`

**ID:** `SYMBOL-cd8d7411ab9eb7f1` · **Umístění:** `backend/utils/logging_telemetry.py:830`

```python
note_noise_filtered(self, rule_id: str) -> int
```

Pod zámkem zvýší celkový a pojmenovaný počet potlačeného šumu.

**Vstupy, výsledek, účinky a meze:** Vrací nový počet daného pravidla. Tento čítač je odlišný od captured/dropped a záznam nevloží do bufferu.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-d1baae0a1a6a1326"></a>
### `ServerErrorCollector.drain`

**ID:** `SYMBOL-d1baae0a1a6a1326` · **Umístění:** `backend/utils/logging_telemetry.py:842`

```python
drain(self) -> list[dict]
```

Pod zámkem vybere všechny položky a ihned vyprázdní buffer.

**Vstupy, výsledek, účinky a meze:** Vrací seznam slovníků s key a uloženými hodnotami; detail se hluboce nekopíruje. Odpovědnost za zápis přechází na flush. Žádný automatický návrat při pozdější chybě DB.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-0299cad5e8d1e424"></a>
### `ServerErrorCollector.pending`

**ID:** `SYMBOL-0299cad5e8d1e424` · **Umístění:** `backend/utils/logging_telemetry.py:851`

```python
pending(self) -> int
```

Vrátí počet různých čekajících klíčů pod zámkem.

**Vstupy, výsledek, účinky a meze:** Není to součet výskytů a nezahrnuje již vybranou dávku čekající na commit.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-2204d44e1c87853d"></a>
### `ServerErrorCollector.forget_user`

**ID:** `SYMBOL-2204d44e1c87853d` · **Umístění:** `backend/utils/logging_telemetry.py:855`

```python
forget_user(self, user_id: int) -> int
```

Vynuluje shodné kandidáty účtu v bufferu a vrátí počet dotčených položek.

**Vstupy, výsledek, účinky a meze:** Události ani jejich count nemaže. Nevztahuje se na dříve vybrané položky, cache souhlasu ani databázi; to obsluhují jiné kroky.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-c7a82fe66b807f22"></a>
### `ServerErrorCollector.status`

**ID:** `SYMBOL-c7a82fe66b807f22` · **Umístění:** `backend/utils/logging_telemetry.py:869`

```python
status(self) -> dict
```

Vrátí snapshot provozních počtů, časů a konfiguračních přepínačů.

**Vstupy, výsledek, účinky a meze:** Pending jsou klíče, captured výskyty, written výsledky upsertu, attributed řádky připravené s vlastníkem při úspěšném flush. Vrací kopii mapy noise pravidel. Last_flush je čas pokusu včetně prázdna nebo chyby; samotný status ještě neodvozuje state.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-d285e0d9d0a616df"></a>
### `ServerErrorCollector.reset`

**ID:** `SYMBOL-d285e0d9d0a616df` · **Umístění:** `backend/utils/logging_telemetry.py:901`

```python
reset(self) -> None
```

Vyprázdní testovací stav sběrače a zneplatní cache souhlasu.

**Vstupy, výsledek, účinky a meze:** Nuluje časy a všechny čítače, nemění max_keys, procesní prostředí ani ContextVar kandidáta. Nemá účinek na DB nebo jiné workery.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-8240a7507b75d320"></a>
### `telemetry_processor`

**ID:** `SYMBOL-8240a7507b75d320` · **Umístění:** `backend/utils/logging_telemetry.py:924`

```python
telemetry_processor(logger: Any, method_name: str, event_dict: dict) -> dict
```

Z logového eventu případně odbočí do telemetrie a vrátí týž event beze změny.

**Vstupy, výsledek, účinky a meze:** Respektuje enabled a přesné telemetry=False. Error/critical/exception/fatal sbírá, warning/warn jen se zapnutým přepínačem a přítomným chybovým klíčem, i když hodnota klíče je None. Přeskočí vlastní loggerové prefixy a pojmenované výjimky. Catch chrání původní log; nerediguje tím stdout/souborový event.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-e7e8c1e76a861ce0"></a>
### `_noise_filter_rule`

**ID:** `SYMBOL-e7e8c1e76a861ce0` · **Umístění:** `backend/utils/logging_telemetry.py:978`

```python
_noise_filter_rule(logger_name: Any, event: Any) -> Optional[str]
```

Najde první přesnou shodu jména loggeru a začátku zprávy v načtených pravidlech.

**Vstupy, výsledek, účinky a meze:** Oba vstupy musí být String. Shoda není podle třídy výjimky, podřetězce loggeru ani regexu. Vrací id pravidla nebo None.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-4ad56711bc021c1d"></a>
### `_note_noise_filtered`

**ID:** `SYMBOL-4ad56711bc021c1d` · **Umístění:** `backend/utils/logging_telemetry.py:993`

```python
_note_noise_filtered(rule_id: str) -> None
```

Započte zásah filtru a příležitostně jej připomene INFO logem.

**Vstupy, výsledek, účinky a meze:** Při mod 100 rovném0 nebo 1 zapisuje oznámení:1,100,101,200,201 atd. Komentář pouze každý stý není úplný. Výjimky potlačí; INFO se zpět do chybové telemetrie nesbírá.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-fcddc418b74b33a8"></a>
### `_capture_event_dict`

**ID:** `SYMBOL-fcddc418b74b33a8` · **Umístění:** `backend/utils/logging_telemetry.py:1011`

```python
_capture_event_dict(level: str, module: Any, event_dict: dict) -> None
```

Vybere technické údaje obecného logu a předá je sběrači.

**Vstupy, výsledek, účinky a meze:** Priorita kind: explicitní třída, třída ve stacku, event, unknown_error. Kontext projde allowlistem a dostane jen počet vyřazených klíčů. tasks logger nebo task/task_name určí server_task, event unhandled_exception má přednost server_exception. Ostatní server_log. Kandidát účtu se předá zvlášť mimo textový kontext.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-cb1b8c20900ce870"></a>
### `record_server_error`

**ID:** `SYMBOL-cb1b8c20900ce870` · **Umístění:** `backend/utils/logging_telemetry.py:1067`

```python
record_server_error(*, error_kind: str, error_code: Optional[str]=None, source: str=SOURCE_SERVER_LOG, severity: str='error', module: Optional[str]=None, endpoint: Optional[str]=None, http_method: Optional[str]=None, http_status: Optional[int]=None, message: Optional[str]=None, stack: Optional[str]=None, context: Optional[str]=None, user_id: Any=None) -> bool
```

Nabízí explicitní vstup do sběrače mimo běžné logování.

**Vstupy, výsledek, účinky a meze:** Normalizuje endpoint a předá ostatní parametry collector.capture. Nepoužívá procesorové filtry enabled, warnings, telemetry=False ani seznam šumu. Vrací boolean paměťového přijetí, nikoli uložení do DB.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-203ad157c6606369"></a>
### `_bucket`

**ID:** `SYMBOL-203ad157c6606369` · **Umístění:** `backend/utils/logging_telemetry.py:1105`

```python
_bucket(moment: datetime, minutes: int=BUCKET_MINUTES) -> datetime
```

Zaokrouhlí minutu předaného času dolů v rámci jeho hodiny.

**Vstupy, výsledek, účinky a meze:** Výchozí délka 5 minut, sekundy a mikrosekundy nuluje. Konfigurační délka, která nedělí 60, vytváří na hranici hodiny kratší poslední interval; nejde o globální epoch floor libovolného počtu minut.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-fa6728f57e6e0f27"></a>
### `build_rows`

**ID:** `SYMBOL-fa6728f57e6e0f27` · **Umístění:** `backend/utils/logging_telemetry.py:1110`

```python
build_rows(items: list[dict], *, now: Optional[datetime]=None, consented_users: Optional[Iterable[int]]=None) -> list[dict]
```

Převede vybraný buffer na normalizované serverové řádky pro upsert.

**Vstupy, výsledek, účinky a meze:** Vlastníka ponechá jen v consented_users, jinak None. Platform i app_version jsou server; údaj neidentifikuje konkrétní verzi backendu. Fingerprint přidá source:severity, klíč srv:otisk:bucket_timestamp[:uID] řeže 64. Bucket vychází z času flush, occurred_at z prvního výskytu omezeného nejvýše nyní. Nový řádek count řeže 1–1000000; slučování shodných klíčů další horní strop neuplatní. Detail znovu sanitizuje.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-cef5dd7282be6a49"></a>
### `flush_once`

**ID:** `SYMBOL-cef5dd7282be6a49` · **Umístění:** `backend/utils/logging_telemetry.py:1191`

```python
flush_once(now: Optional[datetime]=None) -> int
```

Vybere buffer a v samostatné session provede upsert a commit normalizovaných chyb.

**Vstupy, výsledek, účinky a meze:** Před zápisem zjistí souhlas ve vlastní čtecí session a po otevření zapisovací session filtruje invalidace. Selhání zápisu/commitu zkusí rollback, zaznamená třídu chyby a vrátí 0; dávku nevrací ani nepřičítá do dropped. Prázdný flush posune čas/počet, ale starou last_flush_error nemaže. Drain a prázdná větev jsou před catch. CancelledError není běžná Exception a neplatí pro něj slib potlačení všech výjimek.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-92a8c762d3b3d417"></a>
### `schedule_server_error_flush`

**ID:** `SYMBOL-92a8c762d3b3d417` · **Umístění:** `backend/utils/logging_telemetry.py:1262`

```python
schedule_server_error_flush() -> None
```

Spouští opakovaný flush, zapisuje běh úlohy a čeká s podporou zastavení schedulerů.

**Vstupy, výsledek, účinky a meze:** Nejprve tick, potom flush a record_success(processed=written), nakonec scheduler_sleep. Zachycená DB chyba ve flush vrátí 0, takže registry úloh může vykázat úspěšný průchod při degraded telemetrii. Importy jsou před smyčkovým catch; interval je čekání po dokončení, nikoli přesný kalendářní rozvrh.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-0acf26f6c13779d9"></a>
### `final_flush`

**ID:** `SYMBOL-0acf26f6c13779d9` · **Umístění:** `backend/utils/logging_telemetry.py:1288`

```python
final_flush(timeout: float=3.0) -> int
```

Při ukončení omezí poslední flush pomocí asyncio.wait_for.

**Vstupy, výsledek, účinky a meze:** Výchozí timeout 3s; běžná chyba či timeout vrací 0. Timeout může zrušit již vybranou dávku, která se nevrací. Nezaručuje doručení všech chyb před vypnutím; externí CancelledError není zachycen běžným Exception.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

<a id="symbol-863f7ec5a06421be"></a>
### `pipeline_status`

**ID:** `SYMBOL-863f7ec5a06421be` · **Umístění:** `backend/utils/logging_telemetry.py:1302`

```python
pipeline_status() -> dict
```

Odvodí čitelný provozní stav sběrače a doplní stav načtení filtrů.

**Vstupy, výsledek, účinky a meze:** Priorita disabled; bez last_flush starting/not_started podle started_at; příliš starý flush stalled; poslední chyba degraded; jinak alive. Stáří musí být větší než max(3×interval,180s), rovnost ještě projde. Budoucí last_flush není považován za starý. Výjimka vrací state unknown. Alive neprokazuje uloženou neprázdnou dávku ani funkční alarmy.

**Souvislosti:** [Serverový sběrač](../../technika/telemetrie-server.md) popisuje filtry, buffer, souhlas, zápis a provozní počty. Navazuje na [SQL úložiště](../../technika/diagnostika-vymaz.md), [mobilní příjem](../../technika/diagnostika-prijem.md) a [postup správce](../../provoz/logy-a-sber-chyb.md).

