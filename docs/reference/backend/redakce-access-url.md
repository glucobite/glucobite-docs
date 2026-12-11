# Reference redakce access URL

Vlastník oblasti: backend a provozní kontrakty. Historická úplná revize byla staticky ověřena 29. 10. 2026 proti celému souboru `backend/utils/access_log.py` na SHA-256 `9c4c5cb04ca75df468d30fdd58e0cb5d1504c8186d8d627680cf245091a46a41`. Jde o zdrojový přezkum, nikoli o spuštění aplikace, čtení skutečných logů nebo důkaz nasazení. [Modul a provozní hranice](../../technika/redakce-access-url.md). Aktuální doplnění z 5. 11. 2026 rozlišuje přesně převzatých sedm těl, změněný lookup kontext a šest nových deklarací pro `uvicorn.error`; nezastupuje nové posouzení celého nasazení.

Původní modul měl sedm přijatých symbolových ID. Současný zdroj navíc obsahuje šest samostatných deklarací nové error větve. Explicitní query sada má nyní 22 klíčů: vedle dřívějšího `state` přibyl `invite_code`. Přesná shoda původních těl neznamená nezměněný kontext jejich závislostí.

<a id="SYMBOL-7adbc73be0c778bd"></a>

## `_redact_path`

`SYMBOL-7adbc73be0c778bd` · `backend/utils/access_log.py:105–120` · SHA-256 souboru `9c4c5cb04ca75df468d30fdd58e0cb5d1504c8186d8d627680cf245091a46a41`

```python
def _redact_path(path: str) -> str:
```

**Účel:** Skryje tajný segment ve známé reportové cestě. Aktuální mapa určuje pro prefix `report` index 1, tedy například `/report/AbC-123/pdf` převede na `/report/[REDACTED]/pdf`.

**Vstupy:** `path: str` je část před query. První neprázdný segment se pro hledání prefixu převádí na lowercase. `_assets` a již vložená značka `[REDACTED]` jsou přesné, case-sensitive výjimky.

**Výstup:** Neznámá, neúplná, veřejná nebo už redigovaná cesta se vrací ve vstupním tvaru. Při skutečné redakci vznikne nový řetězec se zachovaným počátečním a koncovým lomítkem.

**Postup:** Bez lomítka vrátí vstup. Jinak si zapamatuje krajní lomítka, rozdělí cestu, zahodí prázdné segmenty, najde index podle prvního segmentu a po kontrolách nahradí cílový segment konstantou `REDACTED`.

**Vedlejší účinky:** Nemá I/O ani uložený stav. Pouze při skutečné redakci se cesta znovu skládá, takže vnitřní opakovaná lomítka v této větvi splynou.

**Chyby a meze:** Nemá vlastní `catch` a očekává řetězec. Neprovádí percent/URL decoding, nerozebírá absolutní URL a neověřuje platnost ani expiraci reportového tokenu.

**Volající:** Přímým aktuálním volajícím je `redact_url_path`, který předává část před prvním `?`.

**Životní cyklus:** Funkce je synchronní a bezstavová. Výsledek určuje pouze vstup a modulové konstanty.

<a id="SYMBOL-8253200000e5d146"></a>

## `_redact_query`

`SYMBOL-8253200000e5d146` · `backend/utils/access_log.py:123–132` · SHA-256 souboru `9c4c5cb04ca75df468d30fdd58e0cb5d1504c8186d8d627680cf245091a46a41`

```python
def _redact_query(query: str) -> str:
```

**Účel:** Nahradí hodnotu query parametru značkou `[REDACTED]`, pokud se jeho surový název nachází v explicitní sadě tajných klíčů.

**Vstupy:** `query: str` bez úvodního `?`. Aktuální sada obsahuje přesně 22 názvů: `token`, `access_token`, `refresh_token`, `id_token`, `reset_token`, `code`, `key`, `api_key`, `apikey`, `secret`, `client_secret`, `password`, `passwd`, `pwd`, `signature`, `sig`, `auth`, `authorization`, `session`, `sid`, `state` a `invite_code`.

**Výstup:** Zachová pořadí částí a původní zápis názvu. U známého klíče s rovnítkem nahradí celou hodnotu, včetně prázdné, značkou `[REDACTED]`. Neznámá část nebo část bez `=` zůstane beze změny.

**Postup:** Rozdělí text pouze podle `&`, každou část rozdělí `partition("=")` na prvním rovnítku a pro test členství použije `name.strip().lower()`. Části znovu spojí znakem `&`.

**Vedlejší účinky:** Jen vytvoří nový řetězec. Nic neloguje a nemění předaný objekt mimo návratovou hodnotu.

**Chyby a meze:** Nemá vlastní `catch` ani délkový limit. Neprovádí URL/percent decoding ani form decoding, takže například zakódovaný název klíče se před porovnáním nedekóduje. Neznámé aliasy a tajemství v jiné struktuře neodstraňuje.

**Volající:** `redact_url_path` ji volá pouze tehdy, když ve vstupu nalezl první `?`.

**Životní cyklus:** Je bezstavová; opakované známé klíče posuzuje jednotlivě. Znovuzpracování už redigované hodnoty vrátí stejnou značku.

<a id="SYMBOL-4e5eb7962c002575"></a>

## `redact_url_path`

`SYMBOL-4e5eb7962c002575` · `backend/utils/access_log.py:135–148` · SHA-256 souboru `9c4c5cb04ca75df468d30fdd58e0cb5d1504c8186d8d627680cf245091a46a41`

```python
def redact_url_path(raw: object) -> object:
```

**Účel:** Spojí redakci známého reportového segmentu a explicitních query hodnot pro jednu cestu předanou logging cestě.

**Vstupy:** Libovolný objekt. Neprázdný `str` může obsahovat cestu a query oddělenou prvním `?`; `None`, jiný typ a prázdný řetězec jsou výslovně průchozí.

**Výstup:** Neřetězcový nebo prázdný vstup beze změny. Řetězec bez `?` vrací po `_redact_path`; s `?` vrací redigovanou cestu, původní oddělovač a výsledek `_redact_query`.

**Postup:** Ověří typ a neprázdnost, provede `partition("?")`, vždy zpracuje cestu a podle přítomnosti oddělovače případně zpracuje query.

**Vedlejší účinky:** Sám nemění `LogRecord`. Přepis `record.args` dělá až metoda filtru.

**Chyby a meze:** Nemá vlastní `catch`; případná chyba helperu se přímému volajícímu propaguje. Nechrání další atributy logu, text výjimky, nginx ani jinou proxy vrstvu. Neprovádí URL decoding.

**Volající:** `AccessLogPathRedactionFilter.filter` pro `record.args[2]`; dále `main.validation_error_handler` a `main.unhandled_exception_handler` pro `str(request.url.path)`. Main předává jen path bez query, zatímco známý access-log argument může obsahovat query.

**Životní cyklus:** Bezstavová synchronní transformace. Main instaluje filtr jednou po `setup_logging`; helper samotný však není instalace.

<a id="SYMBOL-682887f84c8ab123"></a>

## `_safe_message`

`SYMBOL-682887f84c8ab123` · `backend/utils/access_log.py:151–155` · SHA-256 souboru `9c4c5cb04ca75df468d30fdd58e0cb5d1504c8186d8d627680cf245091a46a41`

```python
def _safe_message(record: logging.LogRecord) -> str:
```

**Účel:** Získá text záznamu pro omezenou access fallback kontrolu i pro náhradní zprávu nové vybrané error větve.

**Vstupy:** `logging.LogRecord` s běžně dostupnými `msg`, `args` a `getMessage()`.

**Výstup:** Výsledek `record.getMessage()`. Pokud toto formátování vyhodí `Exception`, vrátí reprezentace `record.msg` a `record.args` oddělené mezerou.

**Postup:** Jediný `try` obaluje `getMessage`; `except Exception` sestaví fallback přes `!r`.

**Vedlejší účinky:** Záznam nemění a nic samostatně neloguje. Vrácený text používá access `_SUSPECT_RE` a nově také `UvicornErrorIntegrityRedactionFilter.filter` jako část přepsaného `msg`.

**Chyby a meze:** Fallback není sanitizátor a může stále obsahovat tajemství. Chyba přístupu k atributu nebo `repr` ve fallbacku se propaguje do vnějšího `filter` catch. `BaseException` se nechytá.

**Volající:** Neznámá větev `AccessLogPathRedactionFilter.filter` a citlivá větev `UvicornErrorIntegrityRedactionFilter.filter`.

**Životní cyklus:** Vzniká a zaniká v rámci zpracování jediného logového záznamu; neukládá stav.

<a id="SYMBOL-bfbfcaaa2167dd2d"></a>

## `AccessLogPathRedactionFilter`

`SYMBOL-bfbfcaaa2167dd2d` · `backend/utils/access_log.py:158–185` · SHA-256 souboru `9c4c5cb04ca75df468d30fdd58e0cb5d1504c8186d8d627680cf245091a46a41`

```python
class AccessLogPathRedactionFilter(logging.Filter):
```

**Účel:** Definuje standardní logging filtr pro známou pětici argumentů access záznamu a omezenou fail-closed pojistku pro neznámý tvar.

**Vstupy:** Třída nemá vlastní konstruktor; používá zděděnou inicializaci. Chování realizuje `filter(record)` nad jedním `LogRecord`.

**Výstup:** Instance použitelná v logging pipeline. Modul vytváří jeden singleton `_FILTER`.

**Postup:** Metoda u známé pětice rediguje index 2. U neznámého tvaru zkontroluje text užším `_SUSPECT_RE`; vlastní `Exception` při filtrování vede k odmítnutí záznamu.

**Vedlejší účinky:** Metoda může změnit `record.args` nebo záznam vyřadit. Připojení instance k loggerům a handlerům provádí `install_access_log_redaction`.

**Chyby a meze:** Nejde o obecný filtr všech atributů, loggerů nebo tajemství. Explicitní query sada obsahuje `state` a `invite_code`, ale fallback `_SUSPECT_RE` pro neznámý tvar `state` ani `invite_code` neobsahuje; neznámý záznam s pouze jedním z těchto klíčů proto může projít.

**Volající:** Modulový `_FILTER`, installer a následně standardní logging mechanismus loggerů/handlerů, na něž byl filtr připojen.

**Životní cyklus:** Singleton je sdílený mezi více logging místy a neudržuje requestový stav. Jeho existence nedokládá, že instalace proběhla v konkrétním nasazení.

<a id="SYMBOL-cce11beee436a621"></a>

## `AccessLogPathRedactionFilter.filter`

`SYMBOL-cce11beee436a621` · `backend/utils/access_log.py:173–185` · SHA-256 souboru `9c4c5cb04ca75df468d30fdd58e0cb5d1504c8186d8d627680cf245091a46a41`

```python
def filter(self, record: logging.LogRecord) -> bool:
```

**Účel:** U známého access-log formátu odstraní citlivou část z `args[2]`; u jiného formátu rozhodne omezeným regexem, zda záznam pustit.

**Vstupy:** `record: logging.LogRecord`. Známý tvar je `tuple` délky 5 se `str` na indexu 2. Metoda uvnitř netestuje název loggeru ani formát `msg`.

**Výstup:** Pro známou pětici vždy `True` po případné redakci. Pro jiný tvar `True`, pokud `_SUSPECT_RE` nic nenajde; při vlastní `Exception` `False`.

**Postup:** V `try` přečte `record.args`. U známého tvaru zavolá `redact_url_path`, při změně vytvoří novou pětici a ihned vrátí `True`. Jinak prohledá `_safe_message(record)`. Vnější `except Exception` vrací `False`.

**Vedlejší účinky:** Může přepsat `record.args`. Návrat `False` odstraní záznam z konkrétní filtrovací cesty. Nemění `msg`, ostatní argumenty, `extra`, `exc_info` ani dříve vytvořený atribut `message`.

**Chyby a meze:** Známá pětice zpracuje `code`, `state` i `invite_code` přes explicitní sadu. Fallback regex ale hledá jen reportový segment a query názvy `token`, `access_token`, `refresh_token`, `code`, `secret`, `password`, `sig`, `signature` a `key`; `state` ani `invite_code` v něm nejsou. Absence shody proto není důkaz absence tajemství. `BaseException` se nechytá.

**Volající:** Standardní logging pro filtry připojené na `uvicorn.access`, `hypercorn.access`, `gunicorn.access` a jejich handlery existující při instalaci. Repozitář pinuje Uvicorn 0.27.1; to není důkaz verze běžícího nasazení.

**Životní cyklus:** Zpracování je synchronní a bez I/O. Stejný záznam může projít filtrem loggeru i handleru; známá redakce je pro značku `[REDACTED]` opakovatelná. Výsledek není auditní potvrzení ani důkaz dokončení HTTP response.

<a id="SYMBOL-0604fef8c7a99863"></a>

## `install_access_log_redaction`

`SYMBOL-0604fef8c7a99863` · `backend/utils/access_log.py:196–224` · SHA-256 souboru `9c4c5cb04ca75df468d30fdd58e0cb5d1504c8186d8d627680cf245091a46a41`

```python
def install_access_log_redaction(
    logger_names: tuple[str, ...] = _ACCESS_LOGGER_NAMES,
) -> list[str]:
```

**Účel:** Připojí sdílený filtr ke zvoleným access loggerům a k jejich právě existujícím handlerům.

**Vstupy:** `logger_names` má výchozí trojici `uvicorn.access`, `hypercorn.access`, `gunicorn.access`. Funkce sama neověřuje, který server je skutečně spuštěný.

**Výstup:** Seznam jmen, u nichž při tomto průchodu přibylo alespoň jedno připojení. Prázdný seznam znamená pouze „nic se nezměnilo“, nikoli audit úplnosti ochrany.

**Postup:** Pro každé jméno použije `logging.getLogger`, přes `isinstance` zkontroluje filtry loggeru, potom snapshot `list(target.handlers)` a filtry každého handleru. Chybějící singleton přidá; změněné jméno vloží do `touched`.

**Vedlejší účinky:** Mění globální logging objekty přidáním filtru. Nepřidává handler a nemění level, formatter, `propagate` ani cílový soubor.

**Chyby a meze:** Nemá `catch`, rollback ani zámek kolem check/add. Chyba může přerušit částečně provedenou instalaci. Později vzniklý handler se automaticky nedoplní. Sekvenční opakování je idempotentní podle `isinstance`.

**Volající:** Aktuální `backend/main.py` ji volá na řádku 125 po `setup_logging` na 116; na 128 následuje samostatný error installer. Jde o omezený registrující kontext, nikoli nový úplný posudek main nebo doklad běžícího procesu.

**Životní cyklus:** Jde o jednorázovou konfiguraci aktuálních loggerů a handlerů při import/start cestě main. Tento statický přezkum funkci nespouštěl a nedokládá konkrétní deployment.


<a id="uvicorn-error-integrity"></a>

## Doplnění: vybrané integrity chyby v uvicorn.error

Tato nová vrstva je oddělená od access URL filtru. Šest deklarací níže bylo ručně přečteno v aktuálním zdroji 5. listopadu 2026; žádný filtr, výjimka, logger, aplikace nebo skutečný log se pro dokumentaci nespouštěl. Sedm původních těl má přesnou regionovou shodu s přijatým stavem, ale rozšíření modulové sady klíčů a nové volání helperu mění jejich kontext. Nejde o plošné potvrzení anonymizace nebo zabezpečení. [Tok a omezení](../../technika/redakce-access-url.md#uvicorn-error-integrity).

<a id="SYMBOL-37087bc264ad2d15"></a>

### `_retez_vyjimek`

Identita `SYMBOL-37087bc264ad2d15`; současné zdrojové řádky 243–251.

```python
def _retez_vyjimek(exc: BaseException | None) -> list[BaseException]:
```

Získá omezený seznam navazujících výjimek pro dvě rozhodovací větve filtru.

| Parametr | Typ / smlouva | Výchozí hodnota a význam |
|---|---|---|
| `exc` | `BaseException \| None` | Povinný parametr: Počáteční výjimka; None je prázdný řetěz. |

**Výstup:** `list[BaseException]` v pořadí průchodu, nejvýše deset prvků.

**Postup a větve:** Dokud exc není None, seznam má méně než deset prvků a exc není již v seznamu, připojí jej. Preferuje atribut orig, pokud je BaseException a dosud není v seznamu. Jinak vezme exc.__cause__ or exc.__context__. Příští podmínka smyčky zastaví opakování nebo None. Membership používá běžnou Python rovnost; není to vlastní identity-set ani obecný prohledávač všech větví. Když existují orig i cause, první větev může zbytek cause větve přeskočit.

**Vedlejší účinky:** Buduje nový seznam. Nezapisuje do výjimek, logu ani souborů; může číst jejich atributy.

**Chyby a meze:** Bez vlastního catch. Neobvyklý objekt, přístup k atributům nebo vlastní porovnávání může vyhodit chybu. Limit deset je počet položek, nikoli časový limit. Typová anotace nevaliduje skutečný objekt.

**Volající a návaznosti:** _je_citliva_integrity a _constraint_z_retezu. Ten jej vyvolává pro své dvě fáze zvlášť.

**Čas a životní cyklus:** Synchronní jednorázový průchod bez cache a bez souběžných úloh. Čte aktuální atributy; neprovádí stabilní snapshot měnitelného řetězu.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický cyklus cause A→B→A ručně skončí seznamem A,B. Větev orig má přednost před cause/context, pokud je způsobilá. Žádná výjimka ani helper nebyl pro příklad vykonán.

<a id="SYMBOL-4c4c6bd8df94e6ff"></a>

### `_je_citliva_integrity`

Identita `SYMBOL-4c4c6bd8df94e6ff`; současné zdrojové řádky 254–264.

```python
def _je_citliva_integrity(exc: BaseException) -> bool:
```

Rozhodne, zda sledovaný řetěz odpovídá vymezenému integrity-error vzoru.

| Parametr | Typ / smlouva | Výchozí hodnota a význam |
|---|---|---|
| `exc` | `BaseException` | Povinný parametr: Výjimka předaná filtrem, nikoli skutečný DB záznam v této dokumentaci. |

**Výstup:** `bool`: True při některém definovaném zásahu nebo chybě str v kontrolované větvi, jinak False.

**Postup a větve:** Pro každý článek _retez_vyjimek vytvoří množinu __name__ všech tříd jeho MRO. Přesná jména IntegrityError nebo IntegrityConstraintViolationError stačí pro True; neověřuje se modul původu. Jinak hledá v str(e) přesný regex _KEY_DETAIL_RE odpovídající Key (...)=. Když převod na str vyhodí Exception, vrací také True. Po průchodu bez zásahu vrací False.

**Vedlejší účinky:** Bez zápisu do záznamu nebo I/O. Volání str může vyvolat uživatelské chování typu výjimky; zde se samotná aplikace nevyvolávala.

**Chyby a meze:** Chybu str chytá pouze except Exception a považuje ji za citlivou. Chybu získání řetězu nebo MRO tato funkce samostatně nechytá. False neznamená, že ve zbytku logu není soukromý obsah. Nejde o potvrzení typu konkrétní DB knihovny.

**Volající a návaznosti:** UvicornErrorIntegrityRedactionFilter.filter před přepsáním záznamu; _retez_vyjimek jako podpora.

**Čas a životní cyklus:** Synchronní posouzení nejvýše deseti článků, žádné čtení DB, logu, requestu nebo timeout.

**Příklad / kontrola — NOT_EXECUTED:** U syntetické výjimky s třídou pojmenovanou IntegrityError se ručně očekává True i bez importu SQLAlchemy. U jiného názvu a bez Key vzoru False. Žádné skutečné texty chyb se nečetly.

<a id="SYMBOL-a1d9f9d34f8639fb"></a>

### `_constraint_z_retezu`

Identita `SYMBOL-a1d9f9d34f8639fb`; současné zdrojové řádky 267–279.

```python
def _constraint_z_retezu(exc: BaseException) -> str | None:
```

Vybere omezený text názvu databázového constraintu pro náhradní chybové hlášení.

| Parametr | Typ / smlouva | Výchozí hodnota a význam |
|---|---|---|
| `exc` | `BaseException` | Povinný parametr: Začátek řetězu; hodnota není skutečná chyba této dokumentační práce. |

**Výstup:** `str | None`. První vhodný atribut nebo regexová skupina; při nenalezení None.

**Postup a větve:** V prvním průchodu řetězem hledá constraint_name typu str, který je truthy, a vrací jeho prvních 63 znaků. Atribut nemá whitelist znaků. Pokud jej nikde nenajde, znovu sestaví řetěz a v str(e) hledá case-sensitive constraint v dvojitých uvozovkách s 1–63 znaky A–Z, a–z, 0–9 nebo podtržítkem. Chyba str v této druhé fázi znamená přeskočení daného článku, nikoli automatický název.

**Vedlejší účinky:** Nevykonává DB dotaz a nemění výjimku. Dvakrát čte řetěz a podle potřeby převádí výjimky na text.

**Chyby a meze:** Přístup k constraint_name nebo získání řetězu nemá vlastní catch. Prázdný řetězec je odmítnut, ale neprázdná whitespace hodnota ne. Omezení délky atributu není jeho anonymizace a atributní větev nemá stejný znakový filtr jako regexová. None nahradí až caller slovem unknown.

**Volající a návaznosti:** UvicornErrorIntegrityRedactionFilter.filter po kladné citlivosti; _retez_vyjimek pro obě fáze.

**Čas a životní cyklus:** Synchronní, bez cache, vlastního času nebo zámku; mezi dvěma průchody může jiný kód změnit objekty.

**Příklad / kontrola — NOT_EXECUTED:** Ručně atribut s více než 63 syntetickými znaky vrátí prvních 63; pokud nejsou vhodné atributy ani regex, výstup je None. Příklad nevytvářel skutečnou DB chybu ani její jméno.

<a id="SYMBOL-dad021c77b367cc5"></a>

### `UvicornErrorIntegrityRedactionFilter`

Identita `SYMBOL-dad021c77b367cc5`; současné zdrojové řádky 282–304.

```python
class UvicornErrorIntegrityRedactionFilter(logging.Filter):
```

Vymezuje novou logging podtřídu pro nahrazení vybraných integrity tracebacků.

Bez vlastních formálních konstruktorových parametrů. Jde o deklaraci třídy se zděděnou inicializací; není tu další vlastní `__init__`.

**Výstup:** Typ použitelný jako logging.Filter. Modul vytváří sdílenou instanci _ERROR_FILTER bez vlastního konstruktoru této třídy.

**Postup a větve:** Dědí z logging.Filter; jediným vlastním členem je filter(record). Nemá vlastní __init__, requestový zásobník, interval ani callback na pozadí. Installer připojuje již vytvořený singleton k vymezeným loggerům a handlerům.

**Vedlejší účinky:** Samotná deklarace záznam nepřepisuje. Přepis provádí metoda filter a konfiguraci loggerů installer. Modulové vytvoření instance by nastalo při skutečném importu; dokumentace nic neimportovala.

**Chyby a meze:** Třída není globální ochrana všech logging výstupů. Dosažitelnost je source-only; existence singletonu není důkaz instalace nebo nasazení. Zděděná inicializace není další vlastní implementovaná jednotka.

**Volající a návaznosti:** _ERROR_FILTER při vyhodnocení modulu; install_uvicorn_error_redaction a standardní logging cesta vyvolávající filter.

**Čas a životní cyklus:** Sdílená instance neudržuje vlastní per-request stav. Bez vlastních časovačů, čtení souborů nebo asynchronního běhu.

**Příklad / kontrola — NOT_EXECUTED:** Ručně samotná existence této třídy a singletonu neříká, že byl filtr připojen k libovolnému loggeru. V tomto příkladu nevznikla instance ani logger.

<a id="SYMBOL-5e2fd22b2b3d5373"></a>

### `UvicornErrorIntegrityRedactionFilter.filter`

Identita `SYMBOL-5e2fd22b2b3d5373`; současné zdrojové řádky 285–304.

```python
    def filter(self, record: logging.LogRecord) -> bool:
```

Přepíše citlivou integrity větev záznamu a odstraní její tracebackové atributy.

| Parametr | Typ / smlouva | Výchozí hodnota a význam |
|---|---|---|
| `self` | `UvicornErrorIntegrityRedactionFilter` | Instance: Sdílený nebo jiný filtr této třídy. |
| `record` | `logging.LogRecord` | Povinný parametr: Čte exc_info a text; při zásahu mění msg, args, exc_info a exc_text. |

**Výstup:** `bool`: True pro průchozí i úspěšně přepsaný záznam; False při vlastní Exception. True samo neznamená plošnou anonymizaci ani skutečné doručení logu.

**Postup a větve:** Z record.exc_info převezme přímo BaseException nebo prvek 1 tuple délky 3. Tato tuple větev samostatně neověřuje typ prvku1. Když exc je None nebo _je_citliva_integrity vrátí False, ponechá záznam a vrací True. Jinak získá constraint přes helper, falsey náhradu unknown, a původní zprávu přes _safe_message. Nové msg obsahuje tuto zprávu, typ výjimky, constraint a pevný hidden marker. Potom nastaví args=(), exc_info=None, exc_text=None a vrátí True. Vnější except Exception vrací False.

**Vedlejší účinky:** Přepisuje tentýž LogRecord sdílený v logging pipeline. Ruší původní argumenty a tracebackové atributy; neprovádí I/O. False odmítne záznam v právě použité filtrovací cestě. Při neobvyklé chybě uprostřed přepisu nemá rollback.

**Chyby a meze:** Původní safe_message není obecný sanitizátor: text msg/getMessage i constraint atribut mohou nést další obsah. Jiná extra pole, stack_info či již vzniklé message pole tělo plošně nečistí. Neznámé formáty exc_info mohou projít bez změny nebo selhat do False podle větve. Catch nepokrývá BaseException. Nejde o důkaz odstranění všech identifikátorů nebo bezpečnosti nasazení.

**Volající a návaznosti:** Standardní logging po instalaci na uvicorn.error a jeho tehdejší handlery. Deleguje _je_citliva_integrity, _constraint_z_retezu a přijatý nezměněný _safe_message.

**Čas a životní cyklus:** Synchronní práce s jedním objektem; bez retry, vlastního zámku nebo potvrzovací události. Tentýž záznam může zpracovat více filtrů; vyčištění exc_info v první úspěšné cestě mění následně pozorovaný vstup.

**Příklad / kontrola — NOT_EXECUTED:** Ručně exc_info=None vrátí True a nic nemění. U citlivého syntetického řetězu přepisuje čtyři uvedená pole; přítomnost vlastního textu v původní zprávě tím není automaticky vyvrácena. LogRecord ani helper se nevykonával.

<a id="SYMBOL-87985597a291acd5"></a>

### `install_uvicorn_error_redaction`

Identita `SYMBOL-87985597a291acd5`; současné zdrojové řádky 310–329.

```python
def install_uvicorn_error_redaction(
    logger_names: tuple[str, ...] = _ERROR_LOGGER_NAMES,
) -> list[str]:
```

Připojí nový sdílený error filtr k vybraným loggerům a jejich právě existujícím handlerům.

| Parametr | Typ / smlouva | Výchozí hodnota a význam |
|---|---|---|
| `logger_names` | `tuple[str, ...]` | _ERROR_LOGGER_NAMES = ("uvicorn.error",): Vymezené logger názvy; zdroj neprovádí vlastní typovou validaci argumentu. |

**Výstup:** `list[str]` obsahující jen jména, u nichž se při tomto průchodu skutečně přidal alespoň jeden filtr.

**Postup a větve:** Pro každé jméno získá logging.getLogger, přes isinstance hledá UvicornErrorIntegrityRedactionFilter na loggeru. Při absenci připojí _ERROR_FILTER. Totéž provede na list(target.handlers), tedy snapshotu právě existujících handlerů. Při některém přidání uloží jméno do touched, které vrátí. Nesrovnává totožnost instance nebo libovolný obsah filtrů.

**Vedlejší účinky:** Mění globální logging objekty přidáváním filtru. Nevytváří handler, nemění formatter, level, propagate nebo výstupní soubor. Tato dokumentace logger nekonfigurovala.

**Chyby a meze:** Bez vlastního catch, rollbacku nebo zámku kolem check/add. Chyba může ponechat dřívější připojení a přerušit zbytek. Pozdější handler se sám nedoplní; prázdný návrat není důkaz úplnosti ochrany. Výchozí jeden logger neznamená všechny logging kanály.

**Volající a návaznosti:** backend/main.py: import na řádku 96 a top-level volání na 128 po setup_logging na 116 a access installer na 125. Jde o omezený registrující kontext, ne nový úplný posudek main nebo důkaz úspěšného startupu.

**Čas a životní cyklus:** Synchronní jednorázová konfigurace. Sekvenční opakování podle isinstance nepřidá stejný typ znovu; souběžné check/add není tímto tělem zamčené.

**Příklad / kontrola — NOT_EXECUTED:** Ručně může první průchod vrátit [uvicorn.error] a druhý prázdný seznam. Handler přidaný až potom tato konkrétní instalace nezachytila. Žádný logger, instalace ani test neběžely.
