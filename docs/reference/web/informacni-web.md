# Informační web: úplná reference šesti JavaScriptových modulů

[Reference](../README.md) · [Návod pro návštěvníka](../../uzivatel/informacni-web.md) · [API odběru](../../api/web-odber.md) · [Technické souvislosti](../../technika/informacni-web.md)

32 karet pokrývá celkem sedm JavaScriptových modulů: celé čtyři moduly Workeru a tři klientské skripty. Změněný Worker0.18.1 má novou kontrolu zdrojů,25 původních testů a10 cílených kontrol cache. Dřívější 54 kontrol zahrnovalo serverové i klientské větve s explicitními náhradami DOM, sítě, observeru a časovačů. Nejde o nový živý odběr, skutečný prohlížeč, nasazení ani důkaz doručení e-mailu. Nadpis stránky zůstává kvůli stabilní kotvě; jeho „šest modulů“ je starší počet a platí sedm modulů uvedených zde. Další klientský skript webu, `src/scripts/menu.js`, popisuje [reference nabídky Obsah](obsah-podcast-jidlo.md).

## `Web-GlucoBite/worker/odpovedi.js` — celý modul

<a id="symbol-d204d965b8749bbe"></a>

### `json`

Identita `SYMBOL-d204d965b8749bbe`.

```javascript
(telo, status = 200, navic = {}) =>
```

Sestaví Response ze serializovaného těla, HTTP statusu (výchozí 200) a volitelných přídavných hlaviček. Základ tvoří společné JSON bezpečnostní hlavičky.

**Účinky, chyby a čas:** Bez sítě a úložiště. Přídavná mapa může přepsat základní hlavičky; neplatný status nebo neserializovatelné tělo může vyvolat výjimku.

**Návaznosti a ověření:** Používají jej prijato a chyba. Výsledné odpovědi vykonány v původních i dokumentačních zkouškách.

<a id="symbol-cab93428b344ad93"></a>

### `prijato`

Identita `SYMBOL-cab93428b344ad93`.

```javascript
() =>
```

Vrátí jednotnou HTTP 202 odpověď s {ok:true}.

**Účinky, chyby a čas:** Nevytváří kontakt ani nedokládá doručení. Stejný výsledek slouží pro předání, duplicitu, past na roboty i simulaci.

**Návaznosti a ověření:** Obslužná funkce ji volá po odpovídající větvi; jednotný tvar neprozrazuje členství adresy v seznamu.

<a id="symbol-ccb6493dd0233c7a"></a>

### `chyba`

Identita `SYMBOL-ccb6493dd0233c7a`.

```javascript
(kod, status) =>
```

Vrátí JSON {ok:false,kod} s předaným HTTP statusem.

**Účinky, chyby a čas:** Nemění data a nepřekládá kód do uživatelské věty. Kód sám neověřuje proti výčtu.

**Návaznosti a ověření:** Používá router i odběr; větu vybírá klientský HLASKY podle kod.

## `Web-GlucoBite/worker/index.js` — celý modul

<a id="symbol-840926170b236c8a"></a>
### `sHlavickami`

Identita `SYMBOL-840926170b236c8a`; zdroj `Web-GlucoBite/worker/index.js:18`.

```javascript
(odpoved, cesta) =>
```

Z původní Response vytvoří obal a doplní chybějící bezpečnostní hlavičky. Přesné potvrzovací/odhlašovací cesty dostanou no-store a noindex,nofollow; každá vrácená odpověď aktiv se statusem alespoň 400 dostane no-store.

**Účinky, chyby a čas:** Původní CSP zachová; chybě přepíše i již existující immutable Cache-Control. Úspěch nebo přesměrování mimo zvláštní cesty si vlastní cache ponechá. Nekontroluje typ aktiva, nečte HTML a nemaže dříve uložené chyby v prohlížeči. Výjimku ASSETS tato funkce vůbec nedostane jako Response.

**Návaznosti a ověření:** Volá větev ASSETS ve fetch. Původní nová regrese a10 cílených kontrol ověřily 200/302/304/399 proti 400/404/429/500, zachování hlaviček a propagaci výjimky. Cloudflare/prohlížeč nebyly spuštěny.

<a id="symbol-4dbbbd24cc787724"></a>
### `fetch`

Identita `SYMBOL-4dbbbd24cc787724`; zdroj `Web-GlucoBite/worker/index.js:34`.

```javascript
async fetch(request, env)
```

Vstupní metoda Workeru přijme Request a prostředí. Tři alternativní hostitele přesměruje 301 na hlavní HTTPS doménu se stejnou cestou a query; přesný /api/odber obslouží jen pro POST. Jiné /api/ cesty vrátí 404; zbytek předá ASSETS a jejich odpověď projde nejdřív `sRozsahem` a potom `sHlavickami`.

**Účinky, chyby a čas:** Pořadí doména→API→aktiva je závazné. Jiná metoda odběru vrací 405 bez Allow. Holé /api jde do aktiv. Nejde o univerzální kontrolu každého cizího hostitele či HTTP schématu. Selhání ASSETS může propagovat.

**Současný kód** (HEAD repozitáře webu `10d4cd9a9`): Od verze webu 0.40.0 (30. 10. 2026) větev aktiv volá `sRozsahem(request, odpoved, cesta)` z `Web-GlucoBite/worker/rozsah.js`. Ten mění jen úspěšné odpovědi (200) na cestách `/video/*`. Bez hlavičky `Range` nebo u jiné metody než GET/HEAD přidá `Accept-Ranges: bytes`. Na jednoduchý rozsah `bytes=A-B` vrátí 206 s `Content-Range` a výřezem souboru (u HEAD bez těla), na rozsah mimo soubor 416 s `Cache-Control: no-store`. Víc rozsahů nebo nečitelnou hlavičku nechá jako celý soubor 200. Teprve výsledek dostane `sHlavickami`. Helper popisuje karta [`sRozsahem`](#symbol-4b5d7e28f7ff020e).

**Návaznosti a ověření:** Cloudflare volá default.fetch díky main ve wrangler.jsonc a run_worker_first. API nekomunikuje se zdravotním backendem.

## `Web-GlucoBite/worker/rozsah.js` — celý modul

<a id="symbol-4b5d7e28f7ff020e"></a>
### `sRozsahem`

Identita `SYMBOL-4b5d7e28f7ff020e`; zdroj `Web-GlucoBite/worker/rozsah.js:9`.

```javascript
async function sRozsahem(request, odpoved, cesta)
```

Pro cesty `/video/*` vyřídí rozsahové požadavky HTTP (W-27, web 0.40.0, 30. 10. 2026), protože Static Assets na `Range` vrací celý soubor a Safari na iPhonu pak video často nepřehraje.

**Účinky, chyby a čas:** Jiné cesty a jiný status než 200 vrátí beze změny. Bez hlavičky `Range` nebo u jiné metody než GET/HEAD vrátí celý soubor s `Accept-Ranges: bytes`. Přijme jen jeden rozsah tvaru `bytes=A-B`, otevřený `bytes=A-` (do konce) a sufix `bytes=-N` (posledních N bajtů). Víc rozsahů, nečitelnou hlavičku nebo `bytes=-` vrátí jako původní odpověď 200 beze změny (`Accept-Ranges` nedoplní). Konec rozsahu ořízne na velikost souboru. Začátek za koncem souboru nebo obrácený rozsah vrátí 416 bez těla s `Content-Range: bytes */velikost` a `Cache-Control: no-store`. Jinak vrátí 206 s původními hlavičkami, `Accept-Ranges`, `Content-Range` a `Content-Length` a výřezem (u HEAD bez těla). Při rozsahu načte celé tělo do paměti; kód počítá se soubory do zhruba 25 MiB.

**Návaznosti a ověření:** Volá ho větev aktiv ve `fetch` před `sHlavickami`; ta doplní bezpečnostní hlavičky i odpovědi 416. Soubor je až na komentář shodný s `Web-GlucoBite/web2/worker/rozsah.js`. Popis vychází z ručního čtení zdroje na HEAD repozitáře webu `8dfcf8799`; Worker, prohlížeč ani testy se nespouštěly a nasazení se neověřovalo.

## `Web-GlucoBite/worker/odber.js` — celý modul

<a id="symbol-1de878fe976394d2"></a>

### `zaznam`

Identita `SYMBOL-1de878fe976394d2`.

```javascript
(vysledek) =>
```

Zapíše JSON událost odber s předaným výsledkovým kódem do console.log.

**Účinky, chyby a čas:** Volající předávají pouze pevné výsledkové kódy; funkce sama argument nerediguje. Žádný e-mail, token ani tělo požadavku v těchto voláních není.

**Návaznosti a ověření:** Provozní diagnostika konfigurace, limitu, pasti, ověření a předání. Nevypovídá o nezávislém logování poskytovatele.

<a id="symbol-35ee40797642b95f"></a>

### `prectiTelo`

Identita `SYMBOL-35ee40797642b95f`.

```javascript
async (request, limit = MAX_TELO) =>
```

Načte proud request.body do UTF-8 řetězce, po dílech sčítá skutečné bajty. Výchozí limit 8192 je včetně rovnosti; překročení zruší čtenáře a vrátí null. Bez těla vrací prázdný řetězec.

**Účinky, chyby a čas:** Ukládá nejvýše povolené načtené části před odmítnutím; právě získaný nadlimitní blok už mohl být větší. Nevěří Content-Length. Fatal dekodér odmítne vadné UTF-8; chyby čtení/cancel/decoding propagují.

**Návaznosti a ověření:** Obslužná funkce překládá null na 413 a výjimku na 400. Ověřeny bajty versus znaky i přesná hrana.

<a id="symbol-22e50e9439ef94b1"></a>

### `normalizujEmail`

Identita `SYMBOL-22e50e9439ef94b1`.

```javascript
(hodnota) =>
```

Pro String odstraní okrajové mezery, převede na malá písmena a prověří délku 6–254, řídicí znaky a jednoduchý tvar místníčást@doména.tečka. Vrátí normalizovaný text nebo null.

**Účinky, chyby a čas:** Čistá funkce. Zachovává plusovou část a tečky; neověřuje DNS, existenci schránky ani doručitelnost. I některé nesmyslné domény mohou projít.

**Návaznosti a ověření:** Používá ji obsluzOdber až po souhlasu. Nativní validace input v prohlížeči je jiná, server má vlastní bránu.

<a id="symbol-7ad285ad7af98fe1"></a>

### `sTimeoutem`

Identita `SYMBOL-7ad285ad7af98fe1`.

```javascript
async (fetchFn, url, volby, ms = TIMEOUT_MS) =>
```

Zavolá dodané fetchFn s novým AbortSignal a nastaví časovač přerušení; výchozí 5000ms. Vrátí výsledek fetch nebo propustí výjimku.

**Účinky, chyby a čas:** V finally vždy zruší časovač. Dodaný signal ve volbách přepíše. Časovač chrání await fetch, nikoli následné parsování těla, které probíhá u volajícího.

**Návaznosti a ověření:** Sdílený obal Turnstile a Brevo. Izolované časovače ověřily abort i úklid, nejde o skutečné síťové měření.

<a id="symbol-115f57ddac5d34de"></a>

### `sTimeoutem.callback#1`

Identita `SYMBOL-115f57ddac5d34de`.

```javascript
() =>
```

Po vypršení časovače zavolá abort na zachyceném ovladači.

**Účinky, chyby a čas:** Požádá fetch o přerušení; nevrací síťovou odpověď a nezaručuje odvolání již přijatého požadavku na serveru.

**Návaznosti a ověření:** Callback setTimeout; časovač ruší finally sTimeoutem.

<a id="symbol-6c86f605088195b8"></a>

### `konfiguraceOk`

Identita `SYMBOL-6c86f605088195b8`.

```javascript
(env) =>
```

Vrátí bool dostupnosti základní čtveřice hodnot Turnstile/origin. Režim simulate pak přijme; live navíc vyžaduje klíč a redirect Brevo a kladná celočíselná číselně převoditelná ID seznamu a šablony. Jiný režim odmítne.

**Účinky, chyby a čas:** Čistá kontrola truthiness a převodu Number. Neověřuje skutečnou platnost tajemství, URL či existenci seznamu; simulate stále potřebuje Turnstile konfiguraci.

**Návaznosti a ověření:** Volá obsluzOdber před rate limitem a tělem. Ověřeny chybějící hodnoty, simulace a desetinná ID.

<a id="symbol-231d0faa08b96f80"></a>

### `overTurnstile`

Identita `SYMBOL-231d0faa08b96f80`.

```javascript
async (token, request, env, fetchFn) =>
```

Pošle secret a response token ve FormData na pevný siteverify endpoint; připojí CF-Connecting-IP, je-li dostupná. Úspěch vyžaduje HTTPok, JSON success===true a přesnou shodu hostname i action.

**Účinky, chyby a čas:** Jedno síťové volání přes sTimeoutem; žádné opakování. Chyby JSON/sítě propouští; neúspěšný HTTP vrací false.

**Návaznosti a ověření:** Obslužná funkce výjimku i false sjednotí na 400 overeni. Simulace tuto kontrolu neobchází.

<a id="symbol-0709c08313d34fc3"></a>

### `posliDoBrevo`

Identita `SYMBOL-0709c08313d34fc3`.

```javascript
async (email, env, fetchFn) =>
```

Sestaví double-opt-in požadavek z normalizovaného e-mailu, ID seznamu/šablony a redirectu. Atribut verze souhlasu přidá jen při vyplnění názvu atributu i hodnoty. Vrací ok, limit nebo chyba.

**Účinky, chyby a čas:** Pošle jednu JSON žádost s tajným api-key. Libovolná HTTPok nebo 400 duplicate_parameter dává ok; neúspěch s not_enough_credits dává limit. Ostatní neúspěchy dávají chyba; síťová výjimka propaguje. Neprovádí automatický retry.

**Návaznosti a ověření:** Používá jen live větev. Přijetí poskytovatelem ani duplicita nejsou dokladem nového potvrzeného odběru.

<a id="symbol-a1cb823c365c2f56"></a>

### `posliDoBrevo.callback#1`

Identita `SYMBOL-a1cb823c365c2f56`.

```javascript
() =>
```

Při chybě parsování neúspěšné Brevo odpovědi vrátí null.

**Účinky, chyby a čas:** Potlačí pouze chybu odpoved.json; další rozhodnutí pak nemá provider code a běžně vrátí chyba.

**Návaznosti a ověření:** Promise.catch v posliDoBrevo; nechrání samotný fetch.

<a id="symbol-b516c3e7b53a7a01"></a>

### `obsluzOdber`

Identita `SYMBOL-b516c3e7b53a7a01`.

```javascript
async (request, env, fetchFn = globalThis.fetch) =>
```

Provede brány v pořadí zapnutí→Origin→Content-Type→konfigurace→volitelný rate limit→omezené tělo→JSON objekt/povolené klíče→past→souhlas→e-mail→token→Turnstile→simulate/live. Vrátí odpověď odpovídající první neúspěšné bráně.

**Účinky, chyby a čas:** Používá řetězec SIGNUP_ENABLED==='true', Origin po odstranění jediného koncového lomítka konfigurace a Content-Type prefix application/json. Nepíše vlastní kontaktní DB. Výjimka rate limit bindingu leží mimo ochranný catch. Brevo timeout převádí na nejisté 504, limit 503, ostatní odmítnutí 502; vlastní kódy loguje.

**Návaznosti a ověření:** POST /api/odber v default.fetch. Detail polí, statusů a interpretace 202 je v API kapitole; syntetické testy nahrazují veškerou externí síť.

<a id="symbol-f0cd413f3ffec417"></a>

### `obsluzOdber.callback#1`

Identita `SYMBOL-f0cd413f3ffec417`.

```javascript
(klic) =>
```

Pro jeden klíč přijatého JSON vrátí, zda není v povolené čtveřici email,souhlas,web,turnstile.

**Účinky, chyby a čas:** Čistý predikát some; jakýkoli neznámý klíč odmítne celý objekt ještě před pastí na roboty.

**Návaznosti a ověření:** Součást kontroly datového kontraktu po JSON.parse a ověření objektu.

## `Web-GlucoBite/src/scripts/odber.js` — celý modul

<a id="symbol-2f6f53f99f4a4307"></a>

### `ukaz`

Identita `SYMBOL-2f6f53f99f4a4307`.

```javascript
(druh, text) =>
```

Zviditelní stavový odstavec, nastaví druh a bezpečně vloží text přes textContent. Chybě dá role=alert, ostatním role=status.

**Účinky, chyby a čas:** Mění DOM, nevkládá HTML a nic neodesílá. Předpokládá existenci prvku odber-stav při nalezeném formuláři.

**Návaznosti a ověření:** Společné zobrazení klientské validace, výsledku API a neúspěchu ochrany; ověřeno náhradním DOM.

<a id="symbol-d84fc775d8fe0389"></a>

### `pripravTurnstile`

Identita `SYMBOL-d84fc775d8fe0389`.

```javascript
() =>
```

Čeká na window.turnstile, nejvýše 75 odložených opakování po 200ms; po vyčerpání zobrazí chybu. Při dostupnosti vykreslí český světlý widget, compact při šířce pod 300px, jinak normal.

**Účinky, chyby a čas:** Ukládá vrácené ID widgetu a připojí tři tokenové callbacky. Timer není tvrdou patnáctisekundovou zárukou v neaktivní kartě. Chybu render zde nechytá.

**Návaznosti a ověření:** Spouští se jednou po nalezení formuláře, poté se může sama naplánovat. Tlačítko se povoluje odděleně od získání platného tokenu.

<a id="symbol-efa4c5675dbc81f7"></a>

### `pripravTurnstile.callback`

Identita `SYMBOL-efa4c5675dbc81f7`.

```javascript
(t) =>
```

Uloží ověřovací token předaný Turnstile do místní proměnné.

**Účinky, chyby a čas:** Nemění DOM ani server; token je dočasný a přijme ho až pozdější submit.

**Návaznosti a ověření:** Callback render, další platnost kontroluje serverová siteverify.

<a id="symbol-a4527acd9e67dbfc"></a>

### `pripravTurnstile.expired-callback`

Identita `SYMBOL-a4527acd9e67dbfc`.

```javascript
() =>
```

Vyprázdní místní token při oznámeném vypršení.

**Účinky, chyby a čas:** Neodesílá požadavek a neoznačí předchozí přihlášení za zrušené.

**Návaznosti a ověření:** Následující submit bez nového tokenu skončí místní hláškou ověření.

<a id="symbol-c708d88b822c05f0"></a>

### `pripravTurnstile.error-callback`

Identita `SYMBOL-c708d88b822c05f0`.

```javascript
() =>
```

Vyprázdní token při chybě Turnstile.

**Účinky, chyby a čas:** Samotný callback neukazuje vlastní větu ani neopakuje síťové odeslání.

**Návaznosti a ověření:** Submit následně rozpozná chybějící token; vlastní render a časové čekání jsou popsány zvlášť.

<a id="symbol-e68a32f6f945741e"></a>

### `callback#1`

Identita `SYMBOL-e68a32f6f945741e`.

```javascript
async (udalost) =>
```

Obsluha submit zabrání nativnímu odeslání, prověří neprázdný e-mail a checkValidity, souhlas on a token. Zablokuje tlačítko a pošle JSON na /api/odber s credentials same-origin. HTTP 202 zobrazí podmíněné přijetí a resetuje formulář; ostatní odpovědi mapuje podle kod.

**Účinky, chyby a čas:** Po 20s signal přeruší fetch/čtení těla. Výjimka znamená nejistý výsledek. Finally vždy ruší timer, povolí tlačítko, obnoví popisek, smaže token a resetuje existující widget včetně ID0. Bez automatického opakování; dokončení klienta neprokazuje stav Brevo.

**Návaznosti a ověření:** Událost formuláře odber; připojení handleru a HTML POST chrání před únikem e-mailu přes GET. Podrobné syntetické scénáře používají náhradní DOM a fetch.

<a id="symbol-a05978f008acb25f"></a>

### `callback#1.callback#1`

Identita `SYMBOL-a05978f008acb25f`.

```javascript
() =>
```

Po 20s čekání zavolá abort ovladače konkrétního odeslání.

**Účinky, chyby a čas:** Jde o požadavek přerušení v prohlížeči; již přijatý provider request může dál doběhnout.

**Návaznosti a ověření:** Callback setTimeout uvnitř submit; jeho důsledek klient popisuje jako nejistý.

<a id="symbol-fb3295f2b6757b67"></a>

### `callback#1.callback#2`

Identita `SYMBOL-fb3295f2b6757b67`.

```javascript
() => (
```

Při nečitelném JSON neúspěšné HTTP odpovědi vrátí prázdný objekt.

**Účinky, chyby a čas:** Ztrácí konkrétní kod, takže se zobrazí obecná chyba místo výjimky parsování.

**Návaznosti a ověření:** Promise.catch uvnitř neúspěšné HTTP větve submit; síťové selhání má vlastní catch.

## `Web-GlucoBite/src/scripts/odhaleni.js` — celý modul

<a id="symbol-b25fae6b693cf9a4"></a>

### `callback#1`

Identita `SYMBOL-b25fae6b693cf9a4`.

```javascript
(prvek) =>
```

Vybere jen prvky data-odhalit, jejichž horní okraj je při spuštění pod výškou okna.

**Účinky, chyby a čas:** Čte geometrii DOM, bez skrytí prvků nad nebo na hranici okna. Hranice je striktní >.

**Návaznosti a ověření:** Filtr úvodního seznamu v režimu bez reduced motion a s dostupným observerem.

<a id="symbol-50d37e2036f73aaa"></a>

### `ukaz`

Identita `SYMBOL-50d37e2036f73aaa`.

```javascript
(prvek) =>
```

Přidá třídě prvku stav videt.

**Účinky, chyby a čas:** Mění CSS třídy, bez načítání dat. Opakované přidání stejné třídy je neškodné.

**Návaznosti a ověření:** Sdílený helper observeru a záložního časovače; CSS vrátí opacity 1 a zruší posun.

<a id="symbol-07bde16bb643d2ab"></a>

### `callback#2`

Identita `SYMBOL-07bde16bb643d2ab`.

```javascript
(polozky) =>
```

Pro oznámené položky observeru přeskočí neprotínající; ostatní zobrazí a přestane je sledovat.

**Účinky, chyby a čas:** Jednorázové zobrazení, bez opětovného skrytí při odchodu. Observer má threshold 0.05 a spodní rootMargin−6%.

**Návaznosti a ověření:** Callback IntersectionObserver; záložní dvousekundový průchod zpřístupní i zbytek.

<a id="symbol-0ccda4c99244caad"></a>

### `callback#3`

Identita `SYMBOL-0ccda4c99244caad`.

```javascript
() =>
```

Po 2000ms zobrazí všechny původně odložené prvky a odpojí observer.

**Účinky, chyby a čas:** Nezaručuje přesné 2s v pozastavené kartě. Neprovádí síť; reduced-motion větev žádný tento timer nevytváří.

**Návaznosti a ověření:** Pojistka proti ztracenému obsahu; bez JavaScriptu či observeru jsou prvky výchozím CSS viditelné.

## `Web-GlucoBite/src/scripts/galerie.js` — celý modul

<a id="symbol-1461076d73ef1cd6"></a>

### `callback#1`

Identita `SYMBOL-1461076d73ef1cd6`.

```javascript
() =>
```

Po klepnutí na prvek data-dialog otevře přidružený dialog metodou showModal.

**Účinky, chyby a čas:** Mění modální stav prohlížeče. Registrace se přeskočí, když dialog nebo showModal chybí; handler již další výjimky nechytá.

**Návaznosti a ověření:** Společné pro obrázky i textová vysvětlení. Syntetický DOM ověřuje zavolání; skutečný focus/Escape vyžaduje prohlížeč.

<a id="symbol-e5cf1ab79cf17487"></a>

### `callback#2`

Identita `SYMBOL-e5cf1ab79cf17487`.

```javascript
() =>
```

Tlačítko .galerie-zavrit zavře přidružený dialog metodou close.

**Účinky, chyby a čas:** Pouze UI; posluchač se přidá jen při nalezení křížku.

**Návaznosti a ověření:** Sdílená obsluha galerijních a informačních dialogů.

<a id="symbol-cecc2b3b8c2333b0"></a>

### `callback#3`

Identita `SYMBOL-cecc2b3b8c2333b0`.

```javascript
(udalost) =>
```

Po klepnutí zavře dialog pouze tehdy, když event.target je přímo dialog.

**Účinky, chyby a čas:** Klik na obrázek či vnitřní obsah nezavírá. Escape není vlastní obsluha tohoto kódu, jde o nativní vlastnost prohlížeče.

**Návaznosti a ověření:** Posluchač click na dialogu; ověřena shoda a neshoda cíle v izolovaném DOM.
