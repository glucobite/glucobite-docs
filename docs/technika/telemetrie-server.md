# Serverová telemetrie: od logu k přehledu chyb

[Technická příručka](README.md) · [Dohled nad chybami](../dohled/chyby.md) · [Provoz logů](../provoz/logy-a-sber-chyb.md) · [Úložiště a výmaz](diagnostika-vymaz.md)

Backend může zachytit vlastní provozní chybu a uložit ji do stejné tabulky app_error_log, do které přichází mobilní diagnostika. Obě cesty mají jiné zdroje, filtry a pravidla vlastnictví. Serverový sběr neprochází mobilním POST ani jeho rate limiterem. Samotný vznik serverové události není podmíněn uživatelským analytics_diagnostics; tento souhlas rozhoduje o případném připojení user_id.

Vlastník: provoz serveru a diagnostika. Stav: 60 karet tří modulů. Pro 58 původních symbolů je zachováno 92 izolovaných kontrol; dvě doplněné logovací deklarace mají statický zdrojový důkaz. Ověřila se původní těla včetně skutečného structlog/stdlib zapojení; DB, prostředí a souborový výstup měly paměťové náhrady. Provozní databáze, logy ani účty se nečetly. Platný snímek určuje [evidence vydání](../zmeny/vydani.md). Toto je popis chování programu, nikoli potvrzení právního základu zpracování.

## Zapojení a rozdíl dvou výstupů

Setup_logging je voláno při startu backendu. Přidá ke strukturovanému eventu kontext, jméno loggeru, úroveň a čas, převede stack a výjimku do textu a teprve potom jej předá telemetry_processor. Procesor případně vytvoří samostatný záznam v paměti a vrátí **původní event beze změny**. Renderer jej odešle jako JSON nebo debug konzolový text na stdout a případně do rotujícího souboru.

Redakce telemetrického záznamu tedy sama nerediguje běžný stdout nebo glucobite.log. Ty mohou obsahovat další původní klíče a texty. Pravidla sdílení a přístupu k provozním logům musí s tímto rozdílem počítat. Ani aplikované regexy nejsou obecným odstraňovačem všech osobních údajů v libovolné próze.

Samostatné `ztlum_http_knihovny` nastavuje dva konkrétní loggery `httpx` a `httpcore` na `WARNING`, aby potlačilo jejich běžné výpisy požadavků s možnou citlivou adresou. Volá se ze `setup_logging` i při importu odesílacího modulu darování. Neprovádí redakci textu a neověřuje všechny potomky či handlery; varování a chyby zůstávají nad nastaveným prahem. Každá chyba získání nebo nastavení loggeru je zachycena samostatně a nehlásí se, takže jde o best-effort nastavení. [Přesná karta](../reference/backend/logovani-a-redakce.md#symbol-24d297e68e961263) vymezuje vstupy, účinky a důkaz.

Stejný procesorový seznam se používá pro cizí stdlib logger ve foreign_pre_chain formátovače. Tento průchod nastává pro každý handler. **Při aktivním stdout i souborovém handleru bylo původním zapojením ověřeno dvojí započtení jedné stdlib chyby.** Původní structlog event byl započten jednou. Četnost proto nemusí přesně odpovídat počtu skutečných selhání a může záviset na cestě loggeru a počtu handlerů.

[Reference logování a redakce](../reference/backend/logovani-a-redakce.md) obsahuje šest logovacích deklarací včetně pojmenované n-tice a helperu ztlumení HTTP knihoven a dvanáct redakčních symbolů. [Reference sběrače](../reference/backend/serverovy-sber-chyb.md) pokrývá jeho 42 symbolů.

## Neošetřená chyba databázového omezení

Událost unhandled_exception má pro skutečný SQLAlchemy IntegrityError zvláštní popis: typ, získaný název omezení a posledních 12 formátovaných položek tracebacku s nahrazenou závěrečnou zprávou. Ostatní typy dál předávají str(exc) a exc_info=True. Engine se zároveň vytváří s hide_parameters=True. Jde o odlišné vrstvy: vynechání výpisu SQL parametrů není vyčištění celého objektu výjimky, původního logu ani jiných loggerů.

Telemetrický processor vrací původní event beze změny. Volný text se upravuje pro samostatnou paměťovou/DB kopii; neznámý context klíč constraint se na současném allowlistu nezachová, název však může zůstat v poli error podléhajícím redakci textu. [Popis a meze jednotlivých polí](diagnostika-neosetrenych-chyb.md) oddělují tuto větev od úplného tracebacku a provozního výstupu.

## Které eventy se sbírají

| Vstup | Rozhodnutí procesoru |
|---|---|
| error, critical, exception, fatal | Kandidát na sběr; dále se uplatní přepínače a filtry. |
| warning nebo warn | Jen při zapnutém capture_warnings a přítomnosti alespoň jednoho chybového klíče. |
| info/debug a ostatní úrovně | Do této telemetrie nejdou. |
| telemetry přesně False | Procesor sběr přeskočí; původní log zachová. |
| Vypnutý SERVER_ERROR_TELEMETRY_ENABLED | Procesor sběr přeskočí. |
| Logger začínající utils.logging_telemetry nebo repositories.app_error_log_repo | Vynechá se, aby porucha zapisování nevytvářela další telemetrii o sobě. |
| Shoda pojmenovaného pravidla šumu | Zvyšuje oddělený počet filtrovaných eventů; do bufferu nevloží událost. |

Chybové klíče warning jsou error, errors, error_type, error_class, exception, exception_type, exc_type a exc_info. Rozhoduje přítomnost názvu, nikoli pravdivost jeho hodnoty; errors=None tedy podmínku splní. Žádné z těchto pravidel nezaručuje zachycení každé možné poruchy aplikace.

Explicitní record_server_error obchází procesorové filtry a volá collector přímo. Samotný collector ani flush přepínač enabled nekontroluje. Disabled ve stavovém panelu proto není všeobecnou zárukou, že žádná explicitně vložená serverová událost nemůže být zapsána.

## Pojmenované potlačení známého šumu

Pravidla se jednorázově načtou z backend/utils/log_noise_rules.json. Každé má id, přesné jméno loggeru a začátek zprávy. Současný seznam obsahuje passlib_bcrypt_version pro logger passlib.handlers.bcrypt a prefix `(trapped) error reading bcrypt version`. Popis důvodu v souboru je podklad autora projektu; tato dokumentace tím neprohlašuje nezávisle ověřenou bezpečnost libovolné kombinace autentizačních knihoven.

Backend vyžaduje současně přesný logger a startswith zprávy. Žádný obecný filtr celé třídy AttributeError neexistuje. První, stý, sto první, dvoustý atd. zásah vyvolá INFO připomenutí, protože podmínka kontroluje zbytek po dělení 100 rovný 0 nebo 1. Všechny zásahy zvyšují noise_filtered i mapu počtů pravidel.

Chybějící nebo vadný soubor zneplatní celý seznam: nesbírá se méně chyb, ale zmizí tato výjimka a noise_rules_error uvede důvod. Validace id/logger/prefix nevyžaduje pole reason nebo since. Provozní health-check čte stejný datový soubor, ale používá prefix jako pevný podřetězec řádku; jeho selekce není totožná s backendovou dvojicí logger+prefix. Shodný zdroj pravidel sám nezaručuje totožný počet.

## Jak vznikne jedna paměťová položka

Výjimka ze zvláštního eventu unhandled_exception má source server_exception. Event s task/task_name nebo modulem začínajícím tasks. je server_task. Ostatní jsou server_log. Critical/fatal se přeloží na fatal, běžné error/exception na error, warning/warn na warning.

Druh chyby se hledá v explicitní třídě, potom ve stacku, potom v eventu, nakonec jako unknown_error. Normalizace a zachování odstraněného textu používají stejnou redakční vrstvu jako mobilní příjem. Endpoint se převádí na šablonu. Jméno loggeru se ukládá do screen; u serverové chyby tento sloupec znamená místo v kódu, nikoli telefonní obrazovku.

Klíč bufferu obsahuje source, severity, kind, code, HTTP status, endpoint a modul. Neobsahuje vlastníka, HTTP metodu ani detail. Opakování přičte count, posune last_at a zachová první detail, metodu a first_at. Pokud se kandidát vlastníka liší, user_id se změní na None a pozdější výskyty jej již neobnoví. To brání připsání společné chyby prvnímu z více uživatelů, za cenu ztráty individuálního rozlišení.

Default kapacity je 500 různých klíčů na proces. Další výskyt existujícího klíče se přičte i při plné kapacitě; nový klíč se zahodí. Captured roste před kontrolou kapacity, takže zahrnuje i takto odmítnutý výskyt. Pending je počet klíčů, nikoli součet výskytů. Buffer není trvalý a nesdílí se mezi více workery.

Capture nečeká na síť ani DB; synchronně však provádí normalizaci, redakci a práci pod zámkem. Není správné vykládat komentář „čistě paměťové“ jako nulové časové náklady či důkaz nepřerušitelného běhu alarmové cesty.

## Kandidát vlastníka a souhlas

AuthService uloží zjištěného uživatele do privátního ContextVar. Log může předat user_id přímo; není-li použitelný, collector sáhne do tohoto kontextu. Jde pouze o kandidáta, nikoli o udělení souhlasu. User_id se nedostává do textového kontextu přes allowlist.

Při flush se neznámí kandidáti ověří v samostatné čtecí session. U každého se používá nejvyšší ID záznamu účelu analytics_diagnostics; přesný status granted dovolí vazbu. Chybějící řádek nebo chyba dotazu ji nepovolí. Událost se přesto může uložit bez vlastníka. Používá se cache kladných i záporných výsledků, default 300 sekund podle monotónního času. Cache zde neposuzuje poslední verzi textu souhlasu.

Invalidace zvyšuje generaci. Výsledek dotazu se nepoužije, pokud se generace mezitím změnila. Po await se znovu vyřadí i uživatel dříve povolený z cache. Další kontrola následuje po otevření zapisovací session. Odvolání současně odstraní kandidáta z dosud nedrénovaného bufferu.

Tyto ochrany nepokrývají samy každý okamžik již běžícího upsertu. Kontrolované proložení odvolání uvnitř upsertu ponechalo vlastníka v již sestavených řádcích. Proto je nutný také [úklid po commitu odvolání](diagnostika-vymaz.md), který znovu odpojí případnou souběžnou vazbu. Ověření bylo deterministické s callbacky; nepředstavuje zátěžový důkaz všech časování PostgreSQL a více workerů. Invalidace paměti je místní pro proces.

## Dávka, čas a opakování v DB

Drain atomicky vybere celý buffer a vyprázdní ho ještě před prací s DB. Nové události mohou mezitím plnit novou dávku. Fingerprint zahrne serverový source a severity, aby různé větve nekolidovaly. Idempotentní klíč má tvar srv:otisk:časový_interval a pro vlastníka suffix :uID; celý klíč má limit 64 znaků. Při odvolání se uložené klíče přepisují na anon:<ID řádku>, viz repository.

Časový interval se odvozuje z **okamžiku flush**, výchozí pětiminutový úsek v aktuální hodině. Není to interval každého jednotlivého výskytu. Occurred_at je první výskyt, nejvýše čas nyní; last_at se jako samostatný sloupec nepřenáší. U neobvyklé konfigurační délky, která nedělí 60, poslední úsek hodiny vyjde kratší.

Nový připravovaný řádek omezuje count na 1–1000000, ale při sloučení stejných výsledných klíčů se přičítá další count bez společné horní meze. Platform a app_version jsou doslova server; tento sloupec nezachycuje skutečné číslo nasazené verze backendu. Hardwarová pole jsou null. Detail znovu projde allowlistem a repository jej šifruje před upsertem.

Úspěšný upsert s commitem zvyšuje written o počet vložených/aktualizovaných řádků, nikoli o počet chybových výskytů. Attributed roste o počet sestavených řádků s vlastníkem v takovém flush. Opakovaný upsert stejného DB řádku proto může zvyšovat provozní čítač, aniž by rostl počet řádků tabulky.

Při chybě upsertu nebo commitu se zkusí rollback, uloží se třída chyby a vrátí 0. **Vybraná dávka se nevrátí do bufferu a tato ztráta nezvyšuje dropped.** Chyba rollbacku může nahradit původní třídu chyby. Normální prázdný flush posune čas a počet průchodů, ale starou last_flush_error nemaže. K jejímu vyčištění je potřeba úspěšný neprázdný flush, reset nebo nový proces.

## Životní cyklus a ukazatele

Startup spouští schedule_server_error_flush přes registr schedulerů. Smyčka nejprve zapíše tick, provede flush a zaznamená success s processed počtem, potom čeká výchozích 60 sekund. Interval je prodleva po práci. Běžná chyba zápisu se uvnitř flush změní na návrat 0; registr úlohy proto může vykazovat úspěšný průchod, zatímco telemetrie hlásí degraded. Je nutné číst oba významy společně.

Shutdown nejprve zastavuje a vyprazdňuje ostatní úlohy; před dispose DB enginu zkusí final_flush s limitem 3 sekundy. Timeout vrací 0 a může zrušit již drénovanou dávku. Není to potvrzení trvalého uložení všech chyb před restartem.

| State | Přesná podmínka a význam |
|---|---|
| disabled | Procesorový přepínač je false. Přímý explicitní sběr se tím automaticky nevypíná. |
| not_started | Ještě není last_flush ani started_at. |
| starting | Started_at existuje, last_flush zatím ne. |
| stalled | Poslední průchod je starší než max(3×interval,180sekund). Má přednost před chybou posledního zápisu. |
| degraded | Průchod je dostatečně čerstvý, ale last_flush_error není prázdná. |
| alive | Průchod je čerstvý a chyba posledního neprázdného zápisu není nastavena. Může jít pouze o prázdné průchody. |
| unknown | Nepodařilo se stav sestavit. |

Přesná rovnost hranici stáří ještě není stalled. Budoucí last_flush není tímto výpočtem označen jako starý. Tyto stavy se týkají sběrače aktuálního procesu; samy neprokazují funkčnost telefonu, senzorového příjmu nebo upozornění.

## Meze redakce

Serverová redakce maskuje známé klíče/tokeny, e-maily, některé identifikátory, klinické klíče a hodnoty s jednotkami. Obecná čísla řádků stacku se záměrně zachovávají. Serial se nahrazuje krátkým nesoleným SHA-256 otiskem sn#xxxxxxxx, který umožňuje spojit stejné vstupy; nejde o záruku nepropojitelnosti.

Kontext povoluje jen známé názvy s jednoduchými hodnotami a každou hodnotu řeže 120 znaky. Neznámé, podtržítkové nebo strukturované hodnoty vrací jen jako počet dropped_keys; explicitně přeskočené klíče se do tohoto počtu nepřidají. Prázdná povolená hodnota se nevypíše. Chyba redakce používá marker \<redaction-failed>.

Normalizace kind přijme platný samostatný ASCII token dříve, než přistoupí k zastavovacím klinickým slovům pro větu. Například samostatný token glucose tedy může zůstat druhem chyby, zatímco glucose value spadne do náhradní skupiny. Zachování odstraněného textu je rovněž omezeno následným stropem zprávy; nejde o bezeztrátový archiv původního logu.
