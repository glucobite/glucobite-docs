# API — report_html

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Všechny čtyři veřejné operace tohoto routeru mají lidský kontrakt. Dřívější průchod tří reportových cest přes lokální ASGI a assetu nad smyšleným souborem pochází z 18. října. Změnu společného jazyka 20. října ověřilo dalších 43 cílených kontrol původních těl a helperů s výslovnými RAM náhradami; ASGI ani SQL se v této nové sadě neopakovaly. Veřejný report, zprávy přípravy a návod k tisku jsou nyní česky.

<a id="api-7d318ce0914fec99"></a>
## GET `/report/_assets/{filename}`

**ID:** API-7d318ce0914fec99. Veřejné poskytnutí jedné místní knihovny grafů; žádný reportový token ani přihlášení. Implementace get_report_asset v backend/routers/report_html.py. Jde o statický JavaScript bez údajů konkrétního účtu.

**Vstup:** povinné jméno souboru v cestě. Povolena jsou pouze chart.umd.js a chartjs-plugin-annotation.min.js. Tělo, výběr vlastníka a stránkování se nepoužívají. Whitelist se uplatní před sestavením cesty k souboru.

| Odpověď | Přesný význam |
|---|---|
| 200 | Bytes povoleného souboru, skutečný Content-Type application/javascript, Cache-Control public, max-age=31536000, immutable |
| 404, unknown asset | Jméno není v povolené dvojici |
| 404, asset not vendored… | Jméno je povolené, ale soubor v vendor adresáři chybí |
| Nezachycená souborová chyba | Čtení souboru po kontrole existence zde nemá lokální ochranu |

Obecný OpenAPI export úspěšnou odpověď uváděl jako application/json s neurčeným schématem. Skutečný handler vrací JavaScript přes Response; konzument se má řídit tímto ověřeným kontraktem. Požadavek nemění data účtu. Opakování čte stejnou cestu, prohlížeč může použít roční cache. Funkce soubor nestahuje z internetu ani neověřuje jeho hash/verzi.

**Klient a návaznosti:** renderer vytváří pro každou knihovnu místní script URL jen při existujícím souboru, jinak použije CDN. Tento endpoint sám nepřesměrovává na CDN. Kontrola missing_vendor_assets diagnostikuje chybějící soubory při startupu. [Vysvětlení místní a záložní větve](../../technika/report-vstupy.md).

**Ověření:** původní handler a pomocné funkce vykonány přímo nad syntetickým vendor souborem uvnitř dokumentace. Povolené, neznámé a chybějící jméno i hlavičky ověřeny. Celý HTTP middleware, skutečné grafové knihovny, CDN a aktuální server nebyly vykonány. [Rozsah 63 kontrol](../../vyvoj/overeni-dokumentace.md#overeni-report-vstupy).

<a id="api-1a4927c1cad776bc"></a>
## GET `/report/{token}/status`

**ID:** API-1a4927c1cad776bc. Stav přípravy reportu pro čekací stránku. Povinný bearer token v cestě; nepoužívá přihlášení příjemce ani tělo požadavku. Každé volání znovu ověří hash, expiraci a odvolání, potom uplatní společné omezení na češtinu. Samostatná public_report_status_rate_limit a přímý timeout 20 s. Limitování může odpovědět před handlerem; dokumentační kontroly ověřily volání dependency, nikoli skutečný provozní limit.

**200 JSON:** state je ready, working nebo failed. Ready znamená nalezený artefakt, nevrací jeho obsah. Working obsahuje message a případně phase/elapsed_s vlastního běhu. Failed obsahuje message s návodem po jednorázovém odebrání markeru failed/timeout. Žádné pacientské metriky, HTML ani token v těle. Hlavičky no-store, nosniff a noindex/nofollow. Přímý timeout také vrací 200 working, nikoli 504.

**404 JSON:** neznámý, odvolaný nebo prošlý token. Ostatní nezachycené chyby mohou být serverovou chybou. Běžící přípravná úloha dovolí přeskočit nový agregovaný otisk, ale ne autorizační kontrolu. Jinak lookup nemá purge ani miss logování.

**Účinky/opakování:** neaudituje otevření obsahu. Může založit přípravu, pokud cache chybí a příprava je zapnutá. Chybový marker čte přes pop, takže další dotaz již může vidět jiný stav. Busy marker vede k opakovanému plánování, nikoli failed. Při vypnuté přípravě a prázdné cache vrací working bez sestavení. Není to trvalý jobový registr ani záruka, že už běží CPU práce.

**Klient a důkaz:** polling vložený do čekací HTML stránky. Původní handler přes ASGI s původním tokenovým SQL v RAM; těžké části a throttling mají nosiče. [Pravidla, chyby a 156 kontrol celého dokumentačního ověření](../../technika/report-priprava.md).

<a id="api-0252483e9e84744c"></a>
## GET `/report/{token}`

**ID:** API-0252483e9e84744c. Otevření sdíleného reportu. Povinný bearer token v cestě určuje vlastníka, období a vynechané zdroje; příjemce nepotřebuje vlastní účet. Tělo se nepoužívá. Hashová validace vyžaduje budoucí expiraci a neodvolaný záznam. Jazyk je vždy cs bez ohledu na profil a Accept-Language; omezení platí i pro zprávu při neplatném tokenu. Hlavička Accept rozhoduje o čekací cestě, If-None-Match o případném 304.

| Odpověď | Obsah a význam |
|---|---|
| 200 HTML | Hotový report s dosazenou platností konkrétního tokenu |
| 304 bez těla | Shoda ETag; autorizace i pokus o audit již proběhly |
| 202 HTML | Prohlížeč čeká na přípravu; no-store, Retry-After 5; úloha může být teprve odložená pro plnou kapacitu |
| 404 | Neplatný token: lidské HTML pro browser, lokalizovaný JSON pro ostatní |
| 503 busy | HTML nebo JSON podle busy helperu; no-store, Retry-After 5–30 s podle celočíselného ETA, jinak 10 s |
| 504 | Přímý timeout: HTML pro browser, JSON pro ostatní |
| Obecná chyba | Browser dostane lidské HTML 503 s Retry-After 60; u strojového klienta se chyba šíří |

Hotové HTML/304 má private, no-cache, max-age=0, must-revalidate, ETag, Vary Accept-Language, Content-Language, nosniff a X-Report-Cache HIT/MISS. Tyto hlavičky nejsou no-store ani odvolání již uložené kopie. Úspěch nemusí znamenat úplné podklady pro každou medicínskou sekci.

**Chování klientů:** text/html po převodu na malá písmena znamená browser; při zapnuté přípravě a miss dostane 202. Bez text/html nebo při REPORT_INTERSTITIAL=0 probíhá přímé sestavení. Předchozí marker chyby pro stejný klíč vyvolá jednorázový přímý retry. FIND606: busy helper má odlišnou podmínku, */* tam vrací HTML a velké TEXT/HTML JSON. q=0 se v hlavním rozlišení neparsuje. Rozhodujte podle skutečného Content-Type.

**Účinky/opakování:** může spustit datové výpočty, uložit snapshot/cache a zvýšit čítač/audit přístupu. Audit je best effort a probíhá i před 304. Stejný klíč sdílí procesový zámek a background task, není to distribuovaný idempotentní klíč. Nová revize dat či místní den může obsah změnit. FIND09: odvolání během sestavení blokuje zápis cache, ale rozpracovaná odpověď může ještě vrátit 200; nový požadavek se znovu ověřuje.

**Ověření:** původní FastAPI ASGI handler, ORM/SQL RAM SQLite, skutečná asyncio koordinace; cache/revize, výpočty, renderer, audit a limitery mají explicitní nosiče. Nejde o produkční proxy, autentizační incident nebo úplné medicínské převzetí. [Průchod a rozsah](../../technika/report-priprava.md), [přesná cache](../../technika/report-cache.md), [token/jazyk/čas](../../technika/report-vstupy.md).

<a id="api-309110c5d83af8e5"></a>
## GET `/report/{token}/pdf`

**ID:** API-309110c5d83af8e5. Poskytuje **HTML návod k tisku**, nikoli PDF soubor. Povinný bearer token v cestě se ověřuje stejně jako u reportu; jazyk odpovědi zůstává česky před ověřením i po něm. Není potřeba účet příjemce a není vstupní tělo. Používá public_report_rate_limit a přímý public_report_timeout pro validaci a jazyk.

**200 text/html:** instrukce otevřít HTML report a použít Ctrl+P nebo Command+P, potom uložit do PDF přes tisk prohlížeče. Hlavičky private, no-cache, max-age=0, must-revalidate, Vary Accept-Language, Content-Language a nosniff. Není content typu application/pdf, PDF stream, nová serverová PDF cache ani volání WeasyPrint. Úvodní komentář i docstring aktuálního zdroje už výslovně popisují HTML návod; dřívější komentářový rozpor FIND08 je odstraněn.

**404 JSON:** token chybí, vypršel nebo byl odvolán; i pro browser Accept zůstává JSON. Přímý timeout dává lokalizovaný JSON 504. Další nezachycené chyby se šíří. Endpoint sám nesestavuje reportová data a nezvyšuje čítač otevření obsahu. Opakování vrací instrukce, platnost tokenu vždy kontroluje znovu.

**Ověření:** původní route přes ASGI a původní hashové SQL nad syntetickým tokenem. Skutečný tisk do PDF ani jeho vizuální převzetí provedeny nebyly. [Návod uživatele](../../uzivatel/report-a-sdileni.md), [průchod a meze](../../technika/report-priprava.md).
