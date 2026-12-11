# Jak se report připravuje a co vrací veřejný odkaz

[Technická příručka](README.md) · [Reporty](reporty.md) · [Přístup a čas](report-vstupy.md) · [Cache](report-cache.md) · [Reference 19 definic](../reference/backend/report-priprava.md) · [API](../api/operace/report_html.md)

ID: MOD-REPORT-PRIPRAVA. Vlastník: backend reportů. Platnost: [aktuální doložené vydání](../zmeny/vydani.md). Tato kapitola popisuje řízení přípravy, čekání a vydání odpovědi. Samotné medicínské metriky mají vlastní výpočtové karty. Úspěšné sestavení HTML neznamená, že každá jeho sekce má dostatečné podklady.

## První otevření a opakované otevření

Veřejný GET /report/{token} nejprve ověří token a určí jazyk. U běžné navigace prohlížeče, která posílá Accept s text/html, zkusí najít hotový artefakt. Nález se ihned vydá. Při nenalezení zkusí založit přípravu na pozadí a vrátí malou čekací stránku s HTTP 202. Ani 202 samo neprokazuje, že už běží výpočet: při naplněném limitu úloh může být založení odloženo do dalšího stavového dotazu.

Klient bez text/html, například mobil s wildcard Accept, čeká přímo na sestavení. Stejně se chová prohlížeč, když je příprava vypnutá přes REPORT_INTERSTITIAL=0. Při dřívějším zaznamenaném neúspěchu se další otevření prohlížeče pokusí sestavit report přímo, aby se čekací stránka nemusela stále vracet bez výsledku. Chybový marker se přitom odebere; jde o jednorázovou informaci pro daný cache klíč.

```mermaid
flowchart TD
    A[Ověření tokenu a jazyka] --> B{Hotový artefakt?}
    B -->|Ano| C[Dosazení platnosti odkazu]
    B -->|Ne, prohlížeč a příprava zapnutá| D{Uložená chyba přípravy?}
    D -->|Ne| E[Zkusit založit úlohu a vrátit 202]
    D -->|Ano| F[Přímé sestavení]
    B -->|Ne, přímý režim| F
    F --> C
    C --> G[Hlavičky a pokus o audit]
    G --> H{Shodný ETag?}
    H -->|Ano| I[304 bez těla]
    H -->|Ne| J[200 s HTML]
    E --> K[Stavové dotazy]
    K -->|Ready| A
```

Slib na čekací stránce, že se report počítá jen jednou, je nutné číst v rámci aktuálního cache klíče a procesu. Změna dne, dat, jazyka, období či vynechaných zdrojů může vytvořit nový klíč. Expirace, neúspěšný zápis cache nebo restart mohou vést k dalšímu sestavení. Stránka není trvale zmrazeným dokumentem.

## Jedna příprava stejného klíče

Koordinátor nejprve provede lookup. Při miss získá procesový asyncio.Lock pro daný klíč a uvnitř cache zkontroluje znovu. Tato druhá kontrola umožní čekajícímu požadavku převzít výsledek práce, která mezitím skončila. Pokud obsah stále chybí, získá místo v [report_jobs](../reference/backend/report-jobs.md), sestaví HTML a pokusí se je uložit.

Izolovaná zkouška spustila dvě skutečné korutiny pro stejný klíč. Jedna vrátila MISS, druhá HIT, builder se zavolal jednou. Cache a těžký builder byly v tomto případě nosiče; test nedokládá souběh několika produkčních procesů. Zámky i mapy přípravy jsou jen v paměti jednoho procesu.

Mapa zámků se po cold cestě může zmenšit: při počtu nad 1024 se odstraňují jiné právě nezamčené zámky, dokud nezůstane nejvýše 768 nebo nedojdou vhodní kandidáti. Aktuální a zamčené zámky se zachovají. Časná HIT odpověď se k tomuto úklidu nedostane. Nejde o pevnou globální mez paměti všech reportových map.

## Co uvnitř sestavení následuje po čem

| Fáze | Skutečná práce |
|---|---|
| data | Načtení a výpočet reportových dat pro vlastníka, období, jazyk a vynechané zdroje |
| agp | Denní profil glykémie se stejným period_from a period_to z výsledných dat |
| Doplnění ISF | Odhad k period_to v samostatném savepointu; jeho převod pro report |
| history | Posledních 12 uložených snapshotů stejného účtu a počtu dní |
| render | Vykreslení přes run_cpu s daty, AGP, historií a placeholdery expirace |
| store | Opětovná kontrola tokenu pro rozhodnutí o zápisu cache |

Snapshoty se nejprve vyberou sestupně podle generated_at, omezí na 12 a obrátí, aby renderer dostal nejstarší z vybraných jako první. Tento dotaz nemá samostatný filtr jazyka nebo excluded_sources. Podmínky srovnatelnosti metrik proto nelze dovodit jen z toho, že se snapshot objevil v této řadě; posuzuje je navazující renderer.

Chyba nepovinného ISF doplnění se loguje. Protože běží v begin_nested, má vlastní savepoint. Při úspěchu se isf_odhad vloží jen pokud advanced je slovník. Chyba načtení historie se také loguje a renderer dostane prázdnou historii. Tato druhá část však vlastní savepoint nepoužívá. Samotné zachycení výjimky v Pythonu nelze vydávat za důkaz obnovy libovolně porušené PostgreSQL transakce.

Původní koordinátor, skutečné tokenové a snapshotové SQL i savepoint v RAM SQLite byly vykonány. Výpočet dat, AGP, ISF, plný HTML renderer a řízení CPU slotu byly explicitní náhrady. Touto zkouškou se proto neprokazuje medicínská správnost jejich výstupů ani čas výpočtu reálného devadesátidenního reportu.

## Platnost během rozpracovaného požadavku

**FIND-D3-09:** druhá kontrola po sestavení vyžaduje stejné ID a vlastníka, budoucí expiraci a neodvolaný token. Neplatný token zabrání zápisu artefaktu do cache. Koordinátor však už hotový text vrátí jako MISS a hlavní handler před odesláním neprovádí další autorizační odmítnutí.

Tento dřívější statický nález je nyní doplněn reprodukcí přes původní ASGI handler: v kontrolovaném bodě smyšleného buildu byl token v RAM DB odvolán. Rozpracovaný požadavek vrátil HTML 200, cache zůstala prázdná a další požadavek dostal 404. Jde o deterministický model pořadí operací, nikoli souběžnou transakční zkoušku skutečného PostgreSQL. Návod proto neslibuje okamžité zastavení odpovědi ověřené před odvoláním.

## Kapacita, opakování a úklid přípravy

Vedle vlastního limitu render_jobs má background příprava limit čtyř současných úloh v procesu. Stejný cache klíč sdílí existující úlohu; další token se k ní může připojit. Návrat False ze scheduleru může znamenat tuto deduplikaci, plnou kapacitu nebo nepřítomnost běžící event loop. Volající se nesmí spoléhat, že False vždy znamená chybu.

Background úloha otevře vlastní session a na začátku zkontroluje token podle interního ID. Chybějící, odvolaný, prošlý nebo bez expirace znamená tiché ukončení bez chybového markeru. Poté nejvýše třikrát zkusí koordinátor. Pouze vytížení se opakuje, mezi pokusy se čeká tři sekundy. Po posledním vytížení vznikne marker busy; timeout uloží timeout, ostatní běžná chyba failed. Zrušení korutiny se propaguje a marker nevytvoří. Celou cestu včetně session a čekání omezuje přímý timeout.

Mapa chyb má při zápisu práh více než 256. Při přesných 256 ještě přijme položku 257; další zápis ji nejprve celou vyprázdní. Nejde o frontu s trvalým uložením nebo doručováním každé chyby všem otevřeným záložkám. Hlavní GET i status hodnotu odebírají přes pop.

**FIND-D3-607:** callback po dokončení odstraní vlastní úlohu a mapování tokenu, který ji založil. Mapování dalších tokenů připojených ke stejnému klíči zůstávají. _running_prepare_task správně vrací None, pokud už žádná úloha neběží, ale stale alias neuklidí. Pět syntetických připojených tokenů zanechalo pět položek. Je doložené ponechání procesových metadat, nikoli únik reportu nebo udržení přístupového oprávnění. V této mapě není samostatný velikostní limit ani TTL.

Callback zároveň porovnává identitu úlohy a současný klíč tokenu. Pokud byly během jejího života nahrazené, nesmaže novější záznam. To bylo samostatně ověřeno skutečným done callbackem.

## Stavový dotaz

GET /report/{token}/status znovu ověřuje token a jazyk při každém volání. Běžící přípravná úloha daného tokenu dovolí rychle vrátit working bez nového agregovaného otisku. Bez ní se provede cache lookup, ale bez purge a bez miss logování.

| Stav JSON | Význam |
|---|---|
| ready | Aktuální lookup našel artefakt; prohlížeč má znovu otevřít hlavní URL |
| working | Příprava běží, čeká, byla odložena nebo stavový dotaz dosáhl svého timeoutu |
| failed | Předchozí příprava zanechala marker failed/timeout, který tento dotaz právě odebral |

Všechny tři jsou HTTP 200 s no-store. Ready neposílá obsah reportu. Working může navíc obsahovat phase a elapsed_s pouze pro stav označený jako vlastní; cizí stav má neutrální čekání na kapacitu. Stavový dotaz má přímý limit 20 sekund, jeho timeout se převádí na working. Neplatný token dává JSON 404 a jiné chyby mohou skončit serverovou chybou.

Status nezvyšuje počet otevření obsahu, může však založit background task. Při vypnuté přípravě a prázdné cache sám nic nesestaví a vrací working. Chybový marker busy se spotřebuje, ale nevede k failed; pokusí se o nové plánování.

## Automatické čekání v prohlížeči

Čekací stránka neobsahuje medicínské hodnoty. Má neurčitý ukazatel a text skutečné fáze; vlastní čítač sekund nesmí přebírat běh cizího reportu. Procenta, pokud se objeví na samostatné busy stránce, jsou odhadem report_jobs, nikoli zárukou dokončení.

Původní inline JavaScript sestaví stavovou URL z location.pathname bez koncových lomítek a přidá /status. Fetch používá credentials=omit, cache=no-store a referrerPolicy=no-referrer. Text stavu se zapisuje pomocí textContent. První dotaz je po 900 ms. Po úspěšné odpovědi se interval zvětšuje z původních 1200 ms o 900 ms až na pět sekund. Ready znovu načte hlavní stránku, failed zobrazí tlačítko Zkusit znovu.

HTTP 429 vede k dalšímu pokusu za 20 sekund. Jiná HTTP chyba, chyba JSON nebo síťová chyba zdvojnásobí aktuální interval nejvýše na 15 sekund. Ani 404 se v tomto skriptu ihned nepřekládá jako neplatný odkaz; opakuje se stejným mechanismem. Při době **delší než šest minut** se další dotaz již nepošle a zobrazí se výzva k ručnímu obnovení. Přesných šest minut ještě kontrolou projde. Pokud je JavaScript vypnutý, noscript použije obnovení stránky po sedmi sekundách.

Těchto 31 kontrol vykonalo původní text JavaScriptu v Node VM s řízenými hodinami, DOM, fetch a frontou timerů. Žádný dotaz neodešel na síť. Nejde o vizuální převzetí všech prohlížečů nebo test skutečné doby generování.

## Odpovědi, formát a tisk

Hotový report má 200 HTML, případně 304 bez těla podle ETag. Pokus o audit se provádí před tímto rozhodnutím. Čekací stránka má 202, no-store a Retry-After 5. Busy odpověď má 503, no-store a Retry-After 10, případně kladné celočíselné ETA omezené na 5–30 sekund. Browser timeout dostane HTML 504, stroj lokalizovaný JSON 504. Obecná chyba sestavení se pro browser překládá na lidské HTML 503, pro stroj se původní chyba šíří.

**FIND-D3-606:** podmínka výběru HTML není všude stejná. Hlavní handler převádí Accept na malá písmena a vyžaduje text/html; busy helper porovnává původní řetězec a přijímá i */*. Klient s wildcard tedy může běžně dostat hotový report přímou cestou, ale při vytížení HTML čekací stránku místo očekávaného JSON. Naopak TEXT/HTML hlavní handler chápe jako browser a busy helper vrátí JSON. Kvalitní váhy q nejsou plně parsované; text/html;q=0 hlavní handler přijme jako HTML. Klient má zpracovat skutečný Content-Type a kód odpovědi.

GET /report/{token}/pdf vrací po ověření tokenu HTML návod k tisku, nikoli PDF byte stream. Obsahuje postup Ctrl+P nebo Command+P a uložení přes tiskárnu prohlížeče. Neprovádí nový výpočet ani audit otevření reportového obsahu. Neplatný token zde zůstává JSON 404 i pro prohlížeč. To potvrzuje dosavadní FIND-D3-08; vlastní tisk a vzhled PDF nebyly provedeny.

## Rozsah ověření

125 kontrol původních Python funkcí využilo skutečné asynchronní úlohy, zámky, callbacky, to_thread, přímý timeout a FastAPI/httpx ASGI v paměti. Původní ReportToken/ReportSnapshot a dotazy běžely v RAM SQLite. Dalších 31 kontrol ověřilo původní polling skript. Všechny očekávané výsledky prošly.

Datové výpočty, těžký renderer, disková cache/revize, report_jobs slot/status, auditní služba a rate-limit dependencies byly výslovné nosiče. Prodleva busy byla zkrácena ze tří sekund na jednu milisekundu; počet pokusů se nezměnil. Jeden skutečný timeout měl zkušební mez pět milisekund. Nevznikla ani se nečetla reálná data účtu, token, klíč nebo report. Zkouška nenahrazuje provozní throttling, proxy, PostgreSQL, víceprocesový souběh, vizuální průchod nebo klinické převzetí. [Souhrn důkazů](../vyvoj/overeni-dokumentace.md#overeni-report-priprava).

Současné veřejné handlery používají češtinu už před ověřením tokenu a potom i pro přípravu, cache, čekací stránku, chybu a návod k tisku. Profil se kvůli volbě jazyka nečte. [Přesná jazyková brána](report-vstupy.md). Původní sada 156 kontrol z 18. října zůstává historickým důkazem; změnu jazyka 20. října pokrývá dalších 43 cílených kontrol s původními těly handlerů a výslovnými RAM náhradami. Nejde o opakování celé ASGI sady.
