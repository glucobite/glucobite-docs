# Přístup k reportu, jazyk, čas a knihovny grafů

[Technická příručka](README.md) · [Celý report](reporty.md) · [Cache](report-cache.md) · [Reference 14 definic](../reference/backend/report-vstupy.md) · [Návod ke sdílení](../uzivatel/report-a-sdileni.md)

ID: MOD-REPORT-VSTUPY. Vlastník: backend reportů. Platnost: [aktuální vydání V1](../zmeny/vydani.md). Příjemce sdíleného odkazu nepotřebuje vlastní účet. Oprávněním je token v odkazu. Obsah, jeho dočasné uložení, jazyk a platnost odkazu jsou samostatné vrstvy: platný soubor cache ještě nezaručuje oprávnění k otevření.

## Co dělá kontrola odkazu

Server převede token z URL na SHA256 a hledá odpovídající záznam ReportToken. Současně musí být expires_at **po** aktuálním UTC čase a revoked_at musí být null. Přesně v okamžiku expirace už odkaz neplatí. Neznámý, prošlý a odvolaný odkaz končí stejným lokalizovaným 404; samotné čtení neprodlužuje platnost. Staré pole s plaintextovým tokenem se při ověřování nepoužívá.

Vrácený řádek určuje vlastníka dat a délku reportového období. Příjemce si přes tento helper nevybírá jiný účet. Není zde přihlášení uživatelským JWT ani zápis nového tokenu. Vydání a odvolání odkazu má vlastní API popsané v [přehledu reportů](../api/reporty.md). Chyba databáze není zaměněná za platný token; propaguje se k obálce požadavku.

## Veřejný report je česky

V aktuálním zdroji je `REPORT_EN_POVOLENO=False`. Celý veřejný report, čekací a chybové stránky, zprávy stavu přípravy i návod k tisku používají češtinu bez ohledu na profil vlastníka a Accept-Language prohlížeče. Důvodem projektového rozhodnutí je dosud neprovedená odborná revize anglických reportových textů. Přítomný anglický katalog není aktivní možnost přepnutí reportu.

Před ověřením tokenu volají všechny tři handlery `_jazyk_pred_overenim`: hlavičku sice přečte obecný resolver, ale `_jazyk_reportu` výsledek omezí na cs. Po ověření tokenu `_resolve_report_locale` vrátí cs okamžitě, bez načtení profilu z DB. Omezení se tak uplatní i u neplatného odkazu a timeoutu před validací. Řetězce stavů ready/working/failed zůstávají technickými klíči; uživatelské zprávy jsou české.

Příznak je konstanta v kódu; uživatel ji nezmění jazykem telefonu, prohlížeče ani profilem. Zdroj obsahuje neaktivní větev pro případ budoucího povolení: profil vlastníka, potom prohlížeč, potom čeština. Chyba profilového dotazu v této větvi se loguje a použije požadavek bez profilu, bez vlastního rollbacku. To je technický popis zachované větve, nikoli současný uživatelský postup. [Reference obou nových funkcí](../reference/backend/report-jazyk-omezeni.md).

Jazyk nemění vlastnictví dat, platnost tokenu ani časovou zónu. Pozdější dotaz na časovou zónu pro dosazení expirace zůstává samostatný.

## Tři odlišné časové údaje

| Údaj | Zdroj zóny a význam |
|---|---|
| Dny reportového období | UTC okamžiky převedené do společného kontextu reportu; konec je exkluzivní, poslední zahrnutý den má offset −1 |
| Vygenerováno a dnešní nezahrnutý den | Aktuální aware čas ve stejné zóně reportu |
| Platnost sdíleného odkazu | Expirace tokenu převedená do explicitně předané zóny při vydání, až po načtení artefaktu |

Zóna běžného sestavení pochází ze společného kontextu export_report. HTML modul nevytváří vlastní druhý kontext; importuje poskytovatele až při potřebě. Pokud získání zóny selže, použije Europe/Prague a zapíše varování. Zóna zahrnuje pravidla letního času.

Například okamžik 1. července 22:00 UTC znamená v Praze 2. července 00:00. Prosté oříznutí prvních deseti znaků UTC timestampu by ukázalo chybný kalendářní den. Funkce _local_day_iso nejprve převádí okamžik do místní zóny; teprve pak posune den a vytiskne datum. Naivní platný timestamp chápe jako UTC. Neparsovatelný řetězec vrátí zkrácený na deset znaků, ale jiný pravdivý datový typ může vyvolat TypeError. Jde o omezený fallback pro vadný formát, nikoli obecnou validaci libovolného vstupu.

Platnost odkazu má zónu předanou explicitně, protože při cache HIT nové sestavení nenastavilo kontext. Bez explicitní zóny se použije Prague fallback. Tím se odděluje stav konkrétního tokenu od společného uloženého HTML. Dva pevné placeholdery se nahradí ve všech výskytech; reportová data a cache se při dosazení nepřepočítávají.

Zbývající čas se počítá vůči UTC, záporný se omezí na nulu a zbytek pod celou minutou se nezobrazí. Je tedy možné ukázat 0 minut i těsně před koncem platnosti. Tento text není náhradou autorizačního dotazu. Současné překladové katalogy v této funkci používají obecné tvary, například „1 hodin, 0 minut“; dokumentace z toho nevytváří nové pravidlo skloňování.

**FIND-D3-605 — hranice naivní expirace:** zdroj obsahuje pojistku, která má čas bez zóny doplnit jako UTC. Odečtení od aware nyní ale proběhne dříve. Izolovaný naivní vstup proto vyvolá TypeError ještě před touto pojistkou. ORM deklaruje čas se zónou a test neprokazuje, že skutečný PostgreSQL takový naivní údaj běžně vrací. Je doložená mez helperu a rozdíl vůči zamýšlené pojistce, nikoli zjištěný výpadek sdílených odkazů.

## Co znamená počet otevření

_record_access se pokusí zvýšit access_count, nastavit last_accessed_at a zapsat audit report.viewed. Audit patří vlastníkovi tokenu, obsahuje jeho interní ID, délku období a nový počet. Ze syntaktických údajů požadavku může přidat client.host a nejvýše 500 znaků User-Agent. Nezapisuje zde samotný bearer token ani medicínský obsah reportu. Interpretace IP za proxy závisí na okolním serveru, tento helper pouze čte Request.

Po auditu následuje commit. Chyba vede k varování a pokusu o rollback; ani neúspěšný rollback se nepropaguje jako chyba vykreslení. Návrat None proto není potvrzení trvalého zápisu. Čítač se zvyšuje v Pythonu, nemá zde deduplikaci otevření ani atomický SQL inkrement. Souběžná produkční otevření nebyla při tvorbě dokumentace zkoušena.

V aktuálním HTML handleru se přístup zaznamenává po přípravě obsahu, **před** porovnáním ETag a případným vrácením 304. Čítač tedy není přesný počet přenosů celého HTML, unikátních lidí ani důkaz, že příjemce zprávu skutečně přečetl. Čekací stránka se vrací dříve a touto cestou audit nevolá. Samostatný stavový dotaz také není otevřením obsahu.

## Odkud prohlížeč získá grafy

Report potřebuje dvě knihovny: chart.umd.js a chartjs-plugin-annotation.min.js. Každou kontroluje zvlášť. Pokud příslušný soubor existuje v místním vendor adresáři, vloží odkaz na /report/_assets/<název>. Chybějící knihovna má záložní URL jsDelivr s pevně uvedenou verzí Chart.js 4.4.0 nebo pluginu 3.0.1. Jeden report tak může mít jednu knihovnu místní a druhou vzdálenou.

CDN značky obsahují crossorigin=anonymous a referrerpolicy=no-referrer, ale nemají integrity. Stav „soubor existuje“ nekontroluje jeho skutečný obsah, verzi ani hash. Kontrola missing_vendor_assets vrací pouze chybějící jména a startup ji může použít k diagnostice. V aktuálním repozitáři jsou obě vendorované knihovny zařazené do Git; jejich nepřítomnost už není očekávanou vlastností čistého klonu. Samotný helper nadále kontroluje jen existenci, nikoli obsahový otisk. Z toho, že report zobrazil graf, nelze poznat, kterou větev použil. Skutečný stav vendor souborů živého serveru zde nebyl čten ani měněn.

Veřejný asset endpoint dovolí přesně uvedená dvě jména. Neznámý název má 404, chybějící povolený soubor také 404 s jiným detailem. Úspěch vrací skutečné application/javascript, přestože obecný OpenAPI export odpověď neurčuje stejně přesně. Hlavička public, max-age=31536000, immutable dovoluje roční klientskou cache. Nejde o endpoint reportových dat a nepotřebuje sdílecí token. Chyba čtení souboru po kontrole existence se zde samostatně nezachytává. [Přesný kontrakt](../api/operace/report_html.md#api-7d318ce0914fec99).

## Escapování a časový popisek

_esc převádí None na prázdno a ostatní hodnoty escapuje pro text nebo uvozovaný atribut HTML. Escapuje i uvozovky; neslouží pro JavaScript či URL. Pro JSON v script existuje jiná funkce rendereru.

Popisek limitu párování dávek jen formátuje již zjištěné minuty: 360 minut jako 6 h, 270 jako 4 h 30 min, dvě celé rozdílné hodiny například jako 4-6 h. Kterákoli chybějící mez znamená ?. Neurčuje dávku, samotnou dobu působení ani způsobilost párování. Nepřidává validaci pořadí či kladnosti; desetinné minuty v pomocné větvi převádí na celé přes int.

## Důkazy a časová osa

63 kontrol vykonalo původní helpery, původní ReportToken ORM a tokenové SQL nad smyšlenými řádky v RAM SQLite. Překladové katalogy a safe_zoneinfo byly původní. Profil, poskytovatel reportového kontextu, auditní služba a hodiny měly výslovné nosiče. Asset handler četl pouze uměle vytvořený JavaScript v dokumentační složce. Nebyl načten skutečný token, účet, report, konfigurace ani pacientský údaj; nebyla použita CDN nebo živý server.

Zdroj report_html byl 20. října porovnán s revizí doloženého nasazení backendu 1.43.0 a shoduje se. Nové omezení jazyka má dalších 43 izolovaných kontrol; původní 63kontrolová sada z 18. října se tím nevydává za opakovaný běh. [Rozsah zdrojového důkazu](report-cache.md). Časová osa jednotlivých změn je uložená v pracovní evidenci. Navazující [ověření přípravy a veřejných odpovědí](report-priprava.md) vykonalo původní HTTP handlery v paměti. Přenos ContextVar přes plný medicínský renderer, JavaScript grafů a klinické převzetí zůstávají samostatným ověřením.
