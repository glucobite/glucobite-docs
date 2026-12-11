# Redakce citlivých částí access URL

Vlastník oblasti: backend a provozní kontrakty. Historický úplný stav je statický zdrojový přezkum z 29. 10. 2026. Celý `backend/utils/access_log.py` byl přečten na SHA-256 `9c4c5cb04ca75df468d30fdd58e0cb5d1504c8186d8d627680cf245091a46a41`; bounded přezkum zahrnul jeho registraci a přímé callery v `backend/main.py` a související repository konfiguraci `nginx/nginx.conf`. Nebyla spuštěna aplikace, logging filtr, test, proxy ani HTTP požadavek a nebyly čteny skutečné logy. Doplnění 5. 11. 2026 popisuje změněný query kontext a novou error větev; původní těla byla převzata přes jejich přesné regionové otisky, bez opakování starého algoritmického QA.

Main po `setup_logging(debug=settings.debug)` volá `install_access_log_redaction()`. Installer připojí sdílený filtr k loggerům `uvicorn.access`, `hypercorn.access`, `gunicorn.access` a k jejich právě existujícím handlerům. Stejný modulový helper `redact_url_path` používají validační a neošetřený exception handler pro hodnotu `path`. Cílem je odstranit známý tajný segment `/report/{token}` a hodnoty explicitně vyjmenovaných query parametrů před průchodem těmito logging cestami.

<a id="rozsah-řetězcových-pravidel"></a>

## Cesta reportu

`_redact_path` bere pouze část před query. První neprázdný segment porovnává přes `lower()` a pro prefix `report` rediguje druhý neprázdný segment. Přesné hodnoty `_assets` a `[REDACTED]` jsou výjimky. Neznámá cesta, neúplná reportová cesta a výjimky se vracejí ve vstupním tvaru. Při skutečné redakci se cesta znovu skládá; zachová se počáteční a koncové lomítko, ale vnitřní opakovaná lomítka splynou.

Toto je syntaktická transformace. Funkce neověřuje token, jeho vlastníka, jednorázovost ani expiraci a nedokládá, že se report otevřel. Neprovádí percent decoding ani parser absolutní URL.

<a id="query-21-explicitních-klíčů"></a>
<a id="query-21-explicitnich-klicu"></a>

## Query: 22 explicitních klíčů

`_redact_query` rozděluje surový text pouze podle `&` a první `=`. Pro členství v sadě používá `name.strip().lower()`, ale původní zápis názvu zachová. Aktuální sada má přesně 22 položek:

`token`, `access_token`, `refresh_token`, `id_token`, `reset_token`, `code`, `key`, `api_key`, `apikey`, `secret`, `client_secret`, `password`, `passwd`, `pwd`, `signature`, `sig`, `auth`, `authorization`, `session`, `sid`, `state`, `invite_code`.

Hodnota známého klíče se vždy nahradí `[REDACTED]`, i když byla prázdná. Opakované klíče se zpracují jednotlivě. Část bez `=` a neznámý název zůstanou beze změny. Klíč se před porovnáním nedekóduje: percent-encoded nebo jinak zakódovaný název proto nemusí být rozpoznán. Funkce není univerzální query parser ani obecný detektor tajemství.

`state` přibylo kvůli OAuth callbacku Oury. Toto tvrzení popisuje současný zdrojový kontrakt, nikoli konkrétní zachycený request nebo prokázaný únik. Novější `invite_code` rozšiřuje stejnou explicitní sadu; samotné tělo helperu se přitom nezměnilo.

<a id="dvě-větve-filtru"></a>

## Známá uvicorn pětice a fallback

`AccessLogPathRedactionFilter.filter` považuje za známý tvar `record.args` typu `tuple`, délky 5, s řetězcem na indexu 2. Tento index předá `redact_url_path`; při změně nahradí `record.args` novou pěticí se čtyřmi ostatními původními hodnotami a vrátí `True`. Nekontroluje název loggeru ani formát `msg` a v této známé větvi už nepoužije `_SUSPECT_RE`.

Repozitář pinuje Uvicorn 0.27.1 a starší revize dokumentace doložila upstream pětici pro jeho h11 a httptools implementaci. Pin repozitáře však není důkaz skutečně běžící verze nebo deploymentu. Hypercorn a Gunicorn jsou mezi výchozími jmény installeru, ale tato skutečnost sama nepotvrzuje jejich konkrétní formát záznamu.

U jiného tvaru `_safe_message` nejprve volá `record.getMessage()`. Při jeho `Exception` sestaví text z `repr(record.msg)` a `repr(record.args)`. Výsledek se nerediguje, pouze prohledá `_SUSPECT_RE`. Regex rozpoznává určitý reportový segment a query názvy `token`, `access_token`, `refresh_token`, `code`, `secret`, `password`, `sig`, `signature` a `key`.

Fallback regex je záměrně jiný a užší než explicitní sada 22 query klíčů. Zejména neobsahuje `state` ani `invite_code`. Neznámý formát záznamu obsahujícího jen některý z těchto klíčů proto může projít. Absence regexové shody není důkazem absence všech tajemství. Pokud vlastní kód filtru vyhodí `Exception`, vrací `False` a záznam v dané filtrovací cestě zahodí; `BaseException` se nechytá.

<a id="instalace-a-provozní-hranice"></a>

## Instalace a její hranice

Installer pro každé jméno získá logger přes `logging.getLogger`, přes `isinstance` zkontroluje stávající filtry a chybějící singleton přidá. Totéž udělá nad kopií seznamu handlerů, které existují právě v okamžiku průchodu. Vrátí pouze jména, kde něco přibylo. Nemění level, formatter, `propagate`, cílový soubor ani nevytváří handler.

Sekvenční opakování je idempotentní, ale kolem check/add není zámek. Installer nemá vlastní `catch` ani rollback; chyba může přerušit průchod po částečném připojení. Nový handler vytvořený až později filtr automaticky nedostane. Statické nalezení volání v main není runtime potvrzení, že instalace v konkrétním procesu uspěla.

Známá větev může měnit `record.args`; zbytek záznamu — `msg`, jiná `extra` pole, `exc_info` nebo dříve vytvořený `message` — neprochází obecnou redakcí. Helper tedy nesmí být popisován jako plošný sanitizátor všech logů.

## Main a telemetrie

`backend/main.py` importuje installer a helper, po `setup_logging` volá installer a helper používá ve dvou exception handlerech:

- validační handler předává `str(request.url.path)`, případně `None`, není-li request;
- handler neošetřené výjimky předává `str(request.url.path)`.

`request.url.path` neobsahuje query, takže nová query redakce `state` se v těchto dvou přímých callerech neuplatní. Je relevantní hlavně pro známý access-log argument, kde může být cesta s query. Neošetřený handler vedle path připravuje chybová pole samostatně: u SQLAlchemy IntegrityError sestaví omezený typ/název omezení a rámce, u ostatních výjimek zachovává error=str(exc) a exc_info=True. URL helper tato pole neupravuje. [Přesný rozdíl textu, rámců a logovacích kanálů](diagnostika-neosetrenych-chyb.md). Samostatná normalizace endpointu v telemetrii je jiná vrstva a nelze ji zaměnit za redakci URL.

## Nginx je oddělené opatření

Pythonový filtr neřídí access log nginxu. `nginx/nginx.conf` používá pro `/report/` a `/reset-password` vlastní `log_format`, který úmyslně nevkládá `$request`, `$request_uri`, `$uri`, `$args` ani `$http_referer`; místo původní URL zapisuje pevný redigovaný tvar. To je samostatná repository konfigurace, nikoli účinek `redact_url_path`.

Nginx konfigurace zároveň výslovně uvádí zbytkové riziko: jeho `error_log` může u upstream chyby obsahovat původní request a výchozí potlačení pod úroveň `crit` není zapnuté. Tato revize konfiguraci nespouštěla, nečetla skutečné proxy logy a nepotvrzuje, že je právě tato verze nasazena.

<a id="platnost-a-druh-důkazu"></a>

## Auditní stopa a druh důkazu

Redakce access řádku není auditní ACK. Oddělený reportový kód může best-effort zvýšit `report_tokens.access_count` a zapsat `report.viewed`, ale úspěch této větve se z existence redakčního filtru nedá odvodit. Stejně tak access záznam nevypovídá o úplném přijetí response klientem.

Poslední platný závěr je proto omezený: aktuální commitnutý zdroj obsahuje redakci známého reportového segmentu, 22 explicitních query klíčů včetně `state` a `invite_code`, známou uvicorn pětici a užší fallback regex bez `state` a `invite_code`. Nejde o důkaz skutečného úniku, bezpečnosti všech logging vrstev ani nasazení. [Přesná reference původní access větve](../reference/backend/redakce-access-url.md).

<a id="uvicorn-error-integrity"></a>

## Nová větev pro vybrané integrity chyby

`install_uvicorn_error_redaction` rozšiřuje logging vrstvu o jiný filtr než access URL redakce. Výchozí cíl je pouze `uvicorn.error`, nikoli všechny servery a všechny výstupy. V aktuálním `main.py` je volání na 128 po `setup_logging` na 116 a access instalaci na 125. To dokládá registrující kód; není to doklad provedeného importu, úspěšného startupu ani konkrétního nasazení. Těla dalších main handlerů tato doplňující revize znovu neposuzovala.

[Individuální reference šesti nových deklarací](../reference/backend/redakce-access-url.md#uvicorn-error-integrity) rozlišuje tři pomocné funkce, typ filtru, jeho metodu a installer. Žádný nový vlastní konstruktor nevzniká. Typ `LogRecord` zůstává sdíleným objektem logging pipeline, nikoli samostatnou kopií pro každý filtr.

### Vstupy a modulové deklarace

| Položka | Skutečné použití a mez |
|---|---|
| `_KEY_DETAIL_RE` | Regex `Key \([^)]*\)=` pro text vybraného článku řetězu. Je to zdrojové syntaktické pravidlo, ne prokázaný DB incident. |
| `_CONSTRAINT_RE` | Hledá case-sensitive `constraint` s dvojitě uvozenou skupinou 1–63 znaků ASCII písmeno/číslice/podtržítko. Není shodný s volnější atributní větví. |
| `_ERROR_LOGGER_NAMES` | Tuple s jediným výchozím názvem `uvicorn.error`. |
| `_ERROR_FILTER` | Sdílená instance nové podtřídy `logging.Filter`, kterou připojuje installer. |
| `record.exc_info` | Zdroj bere přímo `BaseException` nebo druhý prvek tuple délky 3. Prvek tuple není sám znovu typově ověřen. Jiný tvar ponechá `exc=None`. |
| `orig`, `__cause__`, `__context__` | Určují jedinou trasu omezeného průchodu, ne úplný graf všech výjimek. |
| `constraint_name` | Použije se jen neprázdný `str`, oříznutý na 63; tato větev nemá znakový whitelist regexu. |
| `msg`, `args`, `exc_text` | Zdroj původního textu a cíle přepisu. Další atributy nejsou obecně čištěny. |

### Průchod výjimkami a rozhodnutí

`_retez_vyjimek` sbírá nejvýše deset položek. Preferuje způsobilý `orig`, jinak `__cause__ or __context__`. Zastaví None nebo již navštívený prvek podle běžné membership/rovnosti. Nezaručuje průchod oběma alternativními větvemi ani časový deadline. Chyba při získávání atributů se v tomto helperu neobnovuje.

`_je_citliva_integrity` kontroluje přesná jména tříd v MRO. Výskyt `IntegrityError` nebo `IntegrityConstraintViolationError` stačí bez ověření modulu, ze kterého třída pochází. Druhou možností je regexový zásah `Key (...)=` v textu. Pokud při této textové kontrole vyhodí `str(e)` běžnou `Exception`, helper také vrátí True. To neznamená detekci všech citlivých polí nebo všech druhů výjimek.

`_constraint_z_retezu` má dvě fáze. První vhodný atribut `constraint_name` vrátí zkrácený, i když obsahuje jiné znaky než regex nebo jen neprázdnou whitespace hodnotu. Teprve pokud takový atribut nikde nenajde, znovu projde řetěz a hledá přísnější textový vzor. Textovou chybu ve druhé fázi přeskočí; při nenalezení vrátí None. Náhradu `unknown` provádí až metoda filtru. Omezená délka není anonymizace obsahu atributu.

### Přepis a průchozí větve

| Situace | Výsledek vlastního filtru |
|---|---|
| `exc_info` nevede k výjimce nebo ji helper neoznačí za citlivou | `True`, bez tohoto přepisu záznamu. |
| Citlivá větev projde bez chyby | Nové `msg` zahrne původní `_safe_message`, typ a constraint s pevným hidden markerem; `args=()`, `exc_info=None`, `exc_text=None`; potom `True`. |
| Vlastní `Exception` při průchodu, čtení nebo přepisu | `False`; záznam se v dané filtrovací cestě odmítne, případný dílčí přepis nemá rollback. |
| Vlastní `BaseException`, která není `Exception` | Není pokryta tímto except. |

Původní zpráva se zachovává jako součást nového textu. Přijatý `_safe_message` může vracet `getMessage()` nebo fallback `repr(msg)` a `repr(args)`; sám nic obecně nesanitizuje. Text již vložený do původní zprávy ani libovolný obsah atributu constraint proto tento mechanismus automaticky neodstraní. Další `extra`, `stack_info` nebo již připravené `message` pole tělo nečistí. Závěr je omezený na popsaný přepis a vyřazení dvou tracebackových atributů, nikoli obecné potvrzení absence identifikátorů.

### Instalace, souběh a neúspěch

Installer použije `logging.getLogger`, zkontroluje `isinstance` a připojí sdílený filtr k loggeru i snapshotu jeho současných handlerů. Vrací jen jména, kde něco přibylo. Prázdný seznam není auditní potvrzení. Nezmění level, formatter, propagate ani výstupní soubor a nevytvoří nový handler.

Sekvenční opakování je podle typu idempotentní; check/add není v těle zamčené. Pozdější handler instalace automaticky nezachytí. Bez catch/rollback může neúspěch přerušit částečně provedenou konfiguraci. Připojení na logger i handler může týž objekt zpracovat vícekrát; první úspěšný přepis `exc_info` ovlivní následující pozorovaný vstup.

**Ručně odvozené příklady — NOT_EXECUTED:** cyklus dvou výjimek skončí při opakování; chybějící constraint vede v calleru k `unknown`; neprázdný atribut se jen zkracuje. Záznam bez použitelného `exc_info` zůstane průchozí. Uvedené varianty se nevyvolávaly nad skutečnými výjimkami ani syntetickým `LogRecord` a žádná logging konfigurace nebo filtr se pro dokumentaci nespouštěly.

### Časová platnost tohoto doplnění

Přijatých sedm původních těl se shoduje s jejich přesnými regionovými otisky z 29. 10.; neproběhl nový algoritmický test těchto těl. Přesto nový `invite_code` mění jejich lookup kontext a nový error filtr přidává caller `_safe_message`. Tyto skutečné nové souvislosti jsou popsány odděleně od starého review, jeho wholehash a runtime evidence. Nová šestice byla ručně přečtena jako aktuální zdroj. Nginx, jiné logovací vrstvy, nasazení, skutečné logy, ochrana všech osobních údajů ani právní nebo bezpečnostní schválení se tím znovu neposuzují.

