# Jak web2 odděluje zamčený náhled a veřejný provoz

[Technická příručka](README.md) · [Samostatný informační web](informacni-web.md) · [Reference všech funkcí](../reference/web/web2-worker.md) · [Doložená vydání](../zmeny/vydani.md)

Web2 je samostatná připravovaná podoba informačního webu ve složce web2 vlastního webového repozitáře. Předkládá stránky návštěvníkům a případně zajišťuje odběr novinek. Není zdravotním serverem aplikace a nevytváří přihlášení k pacientským údajům. Zde je popsaný zdroj čtyř původních modulů Workeru (zámek, odpovědi, odběr a vstupní soubor). Od 11. 11. 2026 Worker obsluhuje také zkušebního AI pomocníka (`/api/bot`) a fórum (`/forum`); jejich průchod popisuje oddíl Pomocník a fórum ve Workeru níže. Připravená produkční větev není důkazem, že nahradila dosavadní veřejný web; platnost nasazení má samostatnou evidenci.

## Dvě nezávislé volby režimu

Při sestavení čte Astro proměnnou WEB2_REZIM. Ta mění výsledné stránky, canonical, sitemap a další sestavovací volby. Při příjmu požadavku čte Worker proměnnou REZIM. Jen přesná hodnota `produkce` vybere veřejnou větev. Chybějící hodnota, jiné psaní nebo mezera vedou do zamčeného náhledu. Obě konfigurace musí odpovídat zamýšlenému prostředí: sestavený produkční obsah sám zámek Workeru nevypne a veřejná větev Workeru sama nepřestaví HTML.

```mermaid
flowchart TD
  R[Požadavek návštěvníka] --> M{REZIM přesně produkce?}
  M -->|ne| T[Ověření Access JWT]
  T -->|neplatný nebo chybí| D[403, no-store, noindex]
  T -->|platný| P{Cesta náhledu}
  P -->|api/odber| O[503, vypnuto]
  P -->|api/bot| BN[obsluzBota]
  P -->|forum| FN[obsluzForum nebo šablona]
  P -->|jiné api| N[404 JSON]
  P -->|stránka nebo soubor| A[ASSETS a náhledové hlavičky]
  M -->|ano| H{Alternativní host?}
  H -->|ano| C[301 na hlavní HTTPS host]
  H -->|ne| V{Cesta veřejného webu}
  V -->|POST api/odber| B[Validace, Turnstile, Brevo DOI]
  V -->|api/bot s bindingem AI| BP[obsluzBota]
  V -->|forum| FP[obsluzForum]
  V -->|ostatní| S[Statická aktiva nebo chyba API]
```

Ve vstupním souboru je pouze výchozí export s metodou fetch. Cloudflare předává Request a objekt env s konfigurací a bindingem ASSETS. Metoda deleguje do jedné větve; neošetřuje samostatně chyby čtení aktiv. Zámek je před všemi náhledovými cestami včetně robots.txt a API. Nepovoluje zvláštní nezamčenou výjimku pro aktiva.

## Co ověřuje Access zámek

Worker vezme token z Cf-Access-Jwt-Assertion. Z běžného mobilního tokenu nebo z pouhé přítomnosti libovolné hlavičky se přístup neodvozuje. OverToken potřebuje týmový issuer a audience z konfigurace. Token rozdělí na tři části, dekóduje JSON hlavy a obsahu, vyžaduje RS256 a kid, načte odpovídající veřejný RSA klíč a WebCrypto ověří podpis původního zakódovaného vstupu.

Po ověření podpisu musí očekávané audience být ve skaláru nebo poli aud a issuer se přesně rovnat konfiguraci týmu. Exp musí být číslo. V sekundách platí `exp + 60 >= nyní`; u číselného nbf platí `nbf - 60 <= nyní`. Rovnost projde. Chybějící či nečíselné nbf se ignoruje, zatímco chybějící či řetězcové exp se odmítne. Iat, e-mail, role a účet GlucoBite se v této funkci samostatně neověřují. Tím není popsaná uživatelská politika služby Access mimo Worker.

Běžné chyby načtení, dekódování, JSON či kryptografie se uvnitř ověřování mění na false a náhled vrátí text 403 bez podrobnosti o konkrétním tokenu. Funkce očekává objekt voleb podle své signatury; libovolný neplatný argument není obecně validovaný vstup. Při platném tokenu odběr v náhledu přesto vždy vrátí 503/vypnuto. Náhled není zkušební sběr kontaktů.

## Paměť klíčů, čas a opakování

Modul drží jednu paměť tým, čas načtení a seznam JWK. Pro stejný tým a rozdíl menší než 600000ms vrací uložené pole; při rovnosti obnovuje. Prázdné pole se může také uložit. Nenalezený kid vyvolá ještě jeden vynucený fetch mimo cache; druhá absence znamená odmítnutí. Špatný podpis již nalezeného klíče tuto obnovu sám nevyvolává.

Čas cache je Date.now v milisekundách; čas tokenu používá samostatnou závislost ted v sekundách. Testovací náhrada ted proto neřídí cache. Cache není trvalá, není zde zámek proti souběžnému načítání a samotný fetch klíčů nemá vlastní timeout. Záporný rozdíl po posunu hodin stále splňuje podmínku čerstvosti; nejde o nezávislé hodiny. Helper _vymazMezipamet slouží testům, nikoli odvolávání již vydaných tokenů.

## Veřejná větev a odpovědi

Tři alternativní hosty se přesměrují na hlavní HTTPS doménu se zachovanou cestou a query. Tato větev předchází API i kontrole metody. Worker sám není obecným filtrem všech ostatních názvů hostitele; skutečné připojené domény určuje konfigurace routes.

| Požadavek po výběru veřejné větve | Odpověď |
|---|---|
| /api/odber jinou metodou než POST | 405 JSON s kódem metoda |
| POST /api/odber | Handler odběru podle tabulky níže |
| /api/bot, když má Worker binding AI | Handler pomocníka obsluzBota; bez bindingu AI platí řádek Jiná cesta začínající /api/ |
| /forum-sablona a /forum-sablona.html | 404 JSON s kódem nenalezeno |
| /forum a /forum/… | Handler fóra obsluzForum a společné hlavičky; pro /forum/pravidla vrátí null a stránku vydají statická aktiva |
| Jiná cesta začínající /api/ | 404 JSON s kódem nenalezeno |
| Jiná cesta | ASSETS.fetch a společné hlavičky |

Úspěšná aktivní odpověď dostane bezpečnostní hlavičky režimu. Čtyři přesné varianty /potvrzeno, /potvrzeno.html, /odhlaseno a /odhlaseno.html mají noindex a no-store. Chyby se statusem 400 a vyšším vždy dostanou no-store, aby nepřevzaly dlouhé immutable cachování chybějícího souboru.

U úspěšného náhledu se private,no-cache přidává jen při chybějícím Cache-Control. Existující pravidlo se zachová i u HTML. Syntetická odpověď s public,max-age=600 proto zůstala public; není doloženo, že právě takové HTML vrací současné ASSETS v živém prostředí. Pro posouzení soukromí náhledu nelze z komentáře o necachování odvodit vynucené private pro každou úspěšnou odpověď. To je samostatně evidované omezení, nikoli provedená změna Workeru.

Produkční CSP připouští kromě vlastních skriptů a Turnstile také deklarované Cloudflare Analytics domény. Náhledová CSP je nepovoluje. Povolená doména v CSP sama neznamená vložený měřicí skript či uskutečněné měření; příslušné sestavení a nastavení stránek se posuzují zvlášť. Oba režimy dovolují wasm-unsafe-eval pro místní hledání, nepřidávají unsafe-inline. Hlavička noindex není autentizace; tu v náhledu zajišťuje předchozí tokenová brána.

## Jak probíhá odběr

Handler postupuje v tomto pořadí: zapnutí funkce → přesný Origin → content-type → konfigurace → volitelný limit pokusů → omezené čtení těla → JSON a povolená pole → robotí past → souhlas/adresa/token → Turnstile → simulace nebo Brevo. Posun některé kontroly v tomto seznamu mění význam výsledku; například robotí past je až po rate limiteru a parsování JSON, ale před požadavkem souhlasu.

Povolená pole jsou email, souhlas, web a turnstile. Tělo má limit 8192skutečně přečtených bajtů, přesná rovnost projde. Neplatné UTF-8 vrací neplatný požadavek. Adresa se ořízne a převede na malá písmena, zachová tečky a plusčást; její existence se tím neověřuje. Souhlas musí být boolean true a token řetězec délky10až2048. Samotný handler nekontroluje POST: tu kontroluje vstupní produkční větev.

Turnstile ověřuje pevný siteverify endpoint a přesnou kombinaci success=true, hostname a action. Simulace vypíná pouze předání do Brevo, nikoli toto ověření. V režimu live se předává normalizovaná adresa, číselná ID seznamu a šablony, redirect a případně dvojice atribut/verze souhlasu. Vlastní databáze kontaktů v těchto modulech není. Odběr je potvrzen až navazujícím double-opt-in krokem u poskytovatele; stejná 202 odpověď může označit simulaci, robotí past i duplicitní kontakt.

| Výsledek | HTTP a kód |
|---|---|
| Funkce není zapnutá přesným true | 503/vypnuto |
| Chybí očekávaný Origin nebo se neshoduje | 403/odmitnuto |
| Content-type nezačíná application/json | 415/neplatny_pozadavek |
| Neúplná konfigurace | 503/nedostupne |
| Volitelný limiter odmítl | 429/prilis_casto |
| Překročený počet bajtů | 413/prilis_velke |
| Neplatné čtení/UTF-8/JSON/objekt/cizí pole | 400/neplatny_pozadavek |
| Chybí boolean souhlas nebo platný tvar adresy | 400/souhlas nebo email |
| Neplatný token nebo neúspěšné Turnstile | 400/overeni |
| Přijaté předání, duplicita, simulace nebo robotí past | 202/{ok:true} |
| Poskytovatel výslovně vrátil not_enough_credits | 503/limit_dne |
| Výjimka přenosu do Brevo | 504/nejiste |
| Jiná neúspěšná odpověď Brevo | 502/doruceni |

Po výjimce se Brevo automaticky neopakuje, protože původní požadavek už mohl být přijat. Timeout helper pouze požádá AbortController o přerušení kompatibilního fetch a ve finally zruší timer; libovolná náhrada fetch nemusí signál respektovat. Nečekaná chyba limiteru či ASSETS nemá vnější jednotný překlad v tomto vstupním souboru. Logovací místa používají pouze pevné kódy výsledku, ne adresu, token nebo celé tělo.

## Pomocník a fórum ve Workeru

Od W-39 a W-40 (11. 11. 2026) vstupní soubor Workeru směruje v obou režimech v tomto pořadí: odběr → `/api/bot` → šablona fóra → fórum → ostatní `/api/` → statická aktiva. Náhled pustí všechny tyto cesty až po ověření tokenu Access. Popis odpovídá HEAD repozitáře webu `3426e5f63` (13. 11. 2026).

| Cesta | Náhled | Produkce |
|---|---|---|
| `/api/bot` | vždy `obsluzBota` | `obsluzBota`, jen když Worker má binding `AI`; jinak 404 JSON jako jiné API |
| `/forum-sablona`, `/forum-sablona.html` | 404 JSON | 404 JSON |
| `/forum` a `/forum/…` | `obsluzForum`, hlavičky náhledu | `obsluzForum`, hlavičky produkce |
| `/forum/pravidla` | `obsluzForum` vrátí null, stránku vydají statická aktiva | totéž |
| `/api/hlasy` (revize `59ddbad`, hned za `/api/bot`) | vždy `obsluzHlasovani`; bez databáze `FORUM` vrátí 404 `vypnuto` | `obsluzHlasovani`, jen když Worker má databázi `FORUM`; jinak 404 JSON jako jiné API |

Konfigurace na revizi webu `acd4e90`: náhled (`wrangler.jsonc`) má binding `AI`, databázi D1 `FORUM` a limity `BOT_LIMIT` (8 požadavků za minutu z jedné adresy) a `FORUM_LIMIT` (5 zápisů za minutu na účet). Produkční konfigurace (`wrangler.produkce.jsonc`, připravená pro Den W) má `AI` a oba limity, ale databázi `FORUM` nemá. Fórum by tam proto ukázalo jen šablonu s tehdejším výchozím textem, oznámením, že se fórum teprve chystá (200 pro `/forum`, 404 pro podstránky). Zda a kdy se něco z toho nasadí, rozhoduje vlastník webu; tato stránka nasazení neověřuje. Na revizi webu `59ddbad` (1. 12. 2026) mají obě konfigurace navíc limit `HLAS_LIMIT` (10 kliknutí za minutu z jedné adresy, hlasování o nápadech). Produkční konfigurace už připojuje databázi `FORUM`, a to tutéž databázi fóra jako náhled (stejný název i ID). Fórum i hlasování by tedy po nasazení produkce sdílely data s náhledem; podle komentáře se zkušební účty náhledu mají před přepnutím jednorázově smazat. Produkční sestavení na Cloudflare zastaví pojistka `chybaD1` ve `scripts/sestav.mjs`, když databáze `FORUM` v produkční konfiguraci chybí nebo nemá platné ID. Nasazení se neověřovalo.

**Jak putuje otázka pomocníkovi:**

1. Při sestavení integrace `botZnalosti` rozseká všechny návody (`src/content/docs/navody`) a časté otázky (`src/data/otazky.ts`) na kousky podle nadpisů. Zapíše je do `bot/znalosti.txt` (celý seznam) a do `bot/k/<číslo>.txt` (každý kousek zvlášť).
2. Stránky vkládají skript `/pomocnik.js`, dokud je v `src/nastaveni.ts` zapnutý přepínač `POMOCNIK_ZAPNUTY` (na HEAD zapnutý). V produkčním sestavení skript dostane klíč Turnstile, v náhledu ne.
3. Po odeslání otázky prohlížeč pošle první požadavek na `/api/bot` s krokem `slova`. Workers AI vrátí slova, jakými návody téma popisují. Když tento krok selže kvůli síti nebo AI, hledá se jen se slovy otázky. Na revizi webu `acd4e90` (1. 12. 2026) prohlížeč ještě před prvním požadavkem porovná otázku s výrazem pro akutní stav (stejný jako `AKUTNI_RE` ve `worker/rychle.js`). Při shodě rovnou ukáže pevnou odpověď začínající „Volejte ihned 155.“ a nic neposílá. Worker po ochraně nejdřív zkusí pevné odpovědi `RYCHLE`. Při shodě vrátí hotový text už v tomto kroku, AI se nevolá a prohlížeč pod odpověď připíše „Připravená odpověď z návodů.“ Na revizi `9a19500` (1. 12. 2026) má `RYCHLE` 26 pravidel místo 18. U navazující otázky (začíná třeba „a co“ nebo má nejvýš čtyři slova) prohlížeč pošle v tomto kroku i předchozí otázku, aby slova pro hledání mířila na stejné téma; pevné odpovědi se řídí jen samotnou otázkou.
4. Prohlížeč stáhne `znalosti.txt` (jednou za načtení stránky), spočítá BM25 a vybere nejvýš 7 kousků. Hledání běží v prohlížeči, protože Worker má na bezplatném tarifu jen asi 10 ms výpočtu.
5. Druhý požadavek nese otázku, čísla kousků a nejvýš tři předchozí otázky. Worker čísla ověří (celá čísla 0 až 4 999, bez opakování, nejvýš 7), kousky načte ze statických aktiv a nechá Workers AI odpovědět jen z nich. Vrátí text, nejvýš čtyři zdroje a název modelu. Na revizi `acd4e90` Worker v textu i ve zdrojích převede absolutní adresy webu na relativní. Vypsané pokyny modelu nahradí pevným odmítnutím. Na revizi `9a19500` pojistka zachytí víc podob vypsaného zadání a model dostane připomínku, aby odpovídal jen na poslední otázku. Odpověď „nenacházím“ nahradí nejvýš třemi návody podle témat otázky. U citlivých témat (výpadek serveru, neodeslané záznamy, obnova, soubor `.env`, ztracená flashka, nový telefon) připojí za text pevné upozornění.
6. Prohlížeč odpověď escapuje a vykreslí jen jednoduché formátování. Pod ní ukáže nejvýš tři zdroje s adresou `https://`; u odmítnutí nebo odpovědi „nenacházím“ je vynechá. Na revizi `acd4e90` přijímá i relativní adresy webu (`/cesta`) a hlášky chyb vykresluje stejným formátováním jako odpovědi, takže odkaz na Kde hledat pomoc v nich je klikací.

Ochrana: v obou režimech platí volitelný limit `BOT_LIMIT` podle IP. Jen v produkci Worker navíc žádá token Turnstile (akce `pomocnik`) a po úspěchu vydá vstupenku na 30 minut podepsanou HMAC z tajemství Turnstile. Prohlížeč na kód `overeni` jednou získá token a požadavek zopakuje. První otázka na nové stránce tak v produkci stojí tři požadavky, další dva. Náhled chrání Access. Pomocník nic neukládá a nemá spojení na aplikaci ani na zdravotní data.

**Jak Worker obsluhuje fórum:** Pro každou stránku načte z aktiv šablonu `/forum-sablona`, kterou staví Astro, a obsah mezi značkami `GB-FORUM` nahradí stránkou fóra, takže fórum má vzhled webu. Bez databáze `FORUM` vrátí šablonu s výchozím textem. S databází založí chybějící tabulky, načte přihlášeného uživatele z cookie relace a odvodí token CSRF. Požadavky GET vracejí stránky. Každý POST nejdřív odmítne formulář z cizí stránky podle hlaviček `Sec-Fetch-Site` a `Origin`, pak ověří token CSRF a přihlášení. Odhlášení, přezdívka, upozornění a smazání účtu jsou hned za touto kontrolou. Téma, odpověď a další zápisy navíc vyžadují neblokovaný účet s přezdívkou a projdou limitem `FORUM_LIMIT`. Akce správce jsou až za kontrolou role. Po úspěchu většinou následuje přesměrování (303). Stránku se zprávou místo něj vrátí nahlášení příspěvku, potvrzené smazání tématu a kroky, které se teprve ptají (potvrzení smazání, připomenutí upozornění u přezdívky). Výjimkou je odkaz na vypnutí upozornění z e-mailu: místo přihlášení ověřuje podpis v adrese.

Funkce popisují [reference Workeru](../reference/web/web2-worker.md) (modul `bot.js`), [reference fóra](../reference/web/web2-forum.md) a [reference prohlížečového pomocníka, znalostí a testů fóra](../reference/web/web2-pomocnik-a-testy-fora.md). Testy `bot.test.js` a `forum.test.js` volají handlery přímo, takže zámek Access a hlavičky vstupního souboru nepokrývají. Popis vznikl ručním čtením zdroje; Worker, testy ani sestavení se nespouštěly.

**Jak Worker obsluhuje hlasování o nápadech** (revize webu `59ddbad`, 1. 12. 2026): Sekce Nápady na `/o-projektu` má u každého z dvaceti nápadů tlačítko „Chci to dřív“. Prohlížeč (`public/hlasovani.js`) načte počty přes `GET /api/hlasy` a hlas pošle jako `POST` s identifikátorem nápadu a akcí `pridat` nebo `odebrat`. Worker (`worker/hlasovani.js`) ukládá do tabulky `napady_hlasy` v databázi fóra `FORUM` jen dvojici identifikátor nápadu a počet. Adresu IP použije jen jako klíč limitu `HLAS_LIMIT` a nikam ji nezapisuje; cookie ani účet nečte. Cizí `Origin` odmítne (403), neznámý nápad nebo akci také (400), překročený limit vrátí 429 a počet nikdy neklesne pod nulu. Výběr nejvýš tří nápadů drží jen prohlížeč v `localStorage` (klíč `gb-napady-hlasy`). Server počet hlasů jednoho návštěvníka nehlídá; komentář kódu to označuje za orientační anketu, která se dá obejít. Bez databáze nebo bez JavaScriptu stránka ukáže „Hlasování připravuji“ a odkaz na sekci Nápady na fóru. Testy `hlasovani.test.js` volají handler přímo s náhradou databáze; nic se nespouštělo.

## Rozsah ověření

Všech 29 vlastních funkcí a callbacků čtyř modulů má samostatný výklad. Prošlo 43 původních Node testů nad těmito moduly a18 doplňkových kontrol časových hranic, JWKS cache, chyb a směrování. Kryptografie pracovala se syntetickými klíči pouze v paměti, síť i ASSETS měly explicitní náhrady. Nebyla kontaktována služba Access, Turnstile, Brevo ani skutečný web. Celé Astro, obsah stránek, build, prohlížeč, Cloudflare a nasazení tím převzaté nejsou. [Přesný soupis důkazů](../vyvoj/overeni-dokumentace.md#overeni-web2-worker-20261023). Toto ověření z 23. 10. 2026 se týká jen čtyř původních modulů. Pomocník, fórum a jejich testy popisuje pozdější ruční čtení zdroje bez spuštění (oddíl Pomocník a fórum ve Workeru).


Dokumentace a údaje o verzích do webu2 vstupují samostatným [převzetím vybraného zdroje](web2-vydani.md). Výsledky Worker testů nedokládají integritu tohoto importu.


[Komunikační a následné stránky](web2-komunikace.md) popisují pevné texty po očekávané operaci poskytovatele; samotné Potvrzeno či Odhlášeno nekontroluje jeho stav.


[Klientský formulář a přepínače úvodu](web2-uvod.md) jsou nezávislé na Worker REZIM; HTTP 202 v klientu není dokončené potvrzení adresy.


[Testovací helpery webu2](../vyvoj/testy-web2.md) odlišují vynucenou produkční větev od skutečného Access prostředí a popisují náhrady sítě.
