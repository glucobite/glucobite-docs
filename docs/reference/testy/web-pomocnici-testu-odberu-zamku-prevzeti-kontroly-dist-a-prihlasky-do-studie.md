# Testy webu a studie: pomocníci odběru novinek, zámku náhledu, převzetí dokumentace, kontroly výstupu a přihlášky do studie

**Vlastník oblasti:** vývoj webu / testy webu a samostatné registrace studie: pomocné definice testů odběru novinek (živý web a web 2), kontroly výstupu, převzetí dokumentace a zámku náhledu webu 2 a test přihlášky do studie.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026: test přihlášky do studie z aplikačního repozitáře (revize `55b361347`), pět testů ze samostatného repozitáře webu `Web-GlucoBite` (větev `main` na `96031831c2f3`). Modul `prevzeti.test.js` je dorovnaný na HEAD repozitáře webu `8d61f7d` (25. 11. 2026: otisk, řádky, poloha a texty), moduly `odber.test.js` a `zamek.test.js` webu 2 jsou na `8d61f7d` bajtově beze změny a `kontrola-dist.test.js` je dorovnaný na `8d61f7d` (25. 11. 2026: otisk, řádky, počet případů a texty). Nejde o verzi APK, nasazení webu, runtime ověření ani testový PASS.

| Zdrojový soubor | Repozitář | SHA-256 celého přečteného souboru | Řádky |
|---|---|---|---:|
| `Landing page - studie/cloudflare-pages/test/signup.test.js` | aplikace | `c97813fdf7a6a18976285ef33ac37b4f033192a44349fa14e160f3c871fc8c5a` | 135 |
| `Web-GlucoBite/test/odber.test.js` | web | `668bcfe0bcdcc35c06e99a733bbd90820f4d06cb00b4fd8c07db5b9121261694` | 268 |
| `Web-GlucoBite/web2/test/kontrola-dist.test.js` | web | `d9ac2c7119aabdbb8f7b9db2c8a5e7eefa93ffcbb07d5f062819d88a10ef771b` | 446 |
| `Web-GlucoBite/web2/test/odber.test.js` | web | `7943b0a1878ef8be71eff63bfbec4fda54b80eaf4b59d71a93a735f6b14f55ad` | 269 |
| `Web-GlucoBite/web2/test/prevzeti.test.js` | web | `baae6124b2375cc085f0737ccc7c54ead19e4144adad349e09fdda2707fc4481` | 132 |
| `Web-GlucoBite/web2/test/zamek.test.js` | web | `9693391b69e888af14fca2424751ecf675f7ec337bfab724278ea523bbd8922d` | 171 |

[Reference](../README.md) · [Testy webu](../web/testy.md) · [Testovací pomocníci webu 2](../web/web2-testy.md) · [Samostatná registrace studie](../web/studie-samostatna-registrace.md) · [Worker webu 2](../web/web2-worker.md) · [Sestavení webu 2](../web/web2-sestaveni.md) · [Převzetí dokumentace](../web/prevzeti-dokumentace.md)

Šest testových modulů webu a samostatné registrace do studie z října 2026: přihláška do studie přes funkce Cloudflare Pages, odběr novinek živého webu a jeho kopie pro web 2, kontrola výstupu webu 2, převzetí veřejné dokumentace z tagu a zámek náhledu webu 2. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek případu je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Proč samostatná stránka

Dávka obsahuje šest identit z lexikálního výčtu `pracovni/registry/symboly-ostatni.json`, po jedné v každém modulu, a všechny jsou vlastní pomocné definice testů. Pět z nich (`fetchFn` dvakrát, `vystup`, `pripravit`, `platnyObsah`) popisují přijaté stránky [Testy webu](../web/testy.md) a [Testovací pomocníci webu 2](../web/web2-testy.md) pod jinými ID z jiných výčtů. Ty stránky mají vlastní řetěz důkazů a autor dávky nemá operace nad existujícími stránkami, proto se nemění. Tato stránka dává každému ze šesti ID vlastní kotvu a popis podle současného zdroje a odkazuje na kartu téže definice; odkaz není alias a kanonický alias se nezakládá. Šesté ID, helper `request` v testu přihlášky do studie, dokumentační místo nemá vůbec. Jeho modul nemá v žádném výčtu jinou identitu, proto stránka popisuje i jeho sedm případů jako nové symboly mimo zmrazený inventář; klíči C1 nejsou.

V souborech je pro tuto dávku 6 evidovaných identit, všechny s rolí pomocná definice: 4 definice nejvyšší úrovně (`request`, `vystup`, `pripravit`, `platnyObsah`) a 2 pojmenované vnořené funkce `fetchFn` s vlastníkem helper `falesnaSit`. Terminální případy, registrační kořeny, vnořené anonymní callbacky ani místa čtení konfigurace mezi identitami dávky nejsou. Všechny zmrazené identity na současném zdroji existují, žádné jméno není nejednoznačné.

## Jednotky a vazba na výpočetní karty

Hodnoty glykémie ani inzulinu tyto testy nepoužívají; syntetická karta `iob.md` v helperu `pripravit` je jen text. Čísla jsou stavové kódy HTTP, počty volání náhrad sítě a časy tokenu v sekundách od epochy (`exp` hodinu po `iat`). Výpočet dávky, IOB ani alarmů aplikace tato stránka nemění ani nehodnotí.

Žádný z helperů ani žádný volaný produkční symbol (`onRequestGet`, `onRequestPost`, `obsluzOdber`, `normalizujEmail`, `zkontroluj`, `prevzit`, `overPrevzeti`, `_vymazMezipamet`) není v `symbol_names` výpočetních karet ve `vypocty-vyznam.json`; build to ověřuje strojově. Identity proto uvádějí důvod bez karty. Komentáře a názvy testů uvádějí záměr autora testu, ne výsledek této reference; u identit dávky jsem rozpor komentáře nebo názvu s kódem nenašel. Zastaralý komentář v případu téhož modulu mimo identity dávky uvádí modul 5 (FIND-D3-2170).

<a id="jsmodule-landing-page-studie-cloudflare-pages-test-signup-test"></a>
## Modul 1: přihláška do studie (`signup.test.js`)

**Zdroj:** `Landing page - studie/cloudflare-pages/test/signup.test.js`

Testy funkcí Cloudflare Pages samostatné registrace do studie (jejich reference: [Samostatná registrace studie](../web/studie-samostatna-registrace.md)). Běží pod `node:test` s `node:assert/strict`; importují `onRequestGet` z `../functions/api/config.js` jako `getConfig` a `onRequestPost` z `../functions/api/signup.js` jako `signup`. Konstanty modulu: `ORIGIN` (adresa webu, neopisuje se), `env` se sedmi klíči (veřejný klíč Turnstile, dvě syntetické testovací tajné hodnoty, očekávaný hostname, odesílatel a adresát e-mailu; hodnoty se neopisují) a `valid` se sedmi poli syntetické platné přihlášky (`email`, `eligibility_confirmed`, `participation_confirmed`, `consent`, `wearables` s hodnotou `libre`, prázdná past na roboty `website` a `turnstile_token`). Konstanty nemají vlastní identitu. Pět případů dočasně nahrazuje `globalThis.fetch` vlastní asynchronní funkcí a v `finally` vrací původní; tyto náhrady nemají v žádném výčtu identitu a jsou popsány u svých případů. Soubor končí třemi řádky komentáře, podle prvního z nich jako výplň pro integritu souboru na OneDrive. Ze souboru má zmrazený inventář jen helper `request`; jeho sedm případů v žádném výčtu není, proto jsou níže popsány jako nové symboly mimo zmrazený inventář (nejsou klíči C1).

### Identita z lexikálního výčtu v modulu 1

<a id="symbol-581f7509963b3a40"></a>
#### `request`

**ID:** `SYMBOL-581f7509963b3a40` · **Umístění:** `27–31` · **Role:** pomocná definice · **Vlastník:** sám sebe (definice nejvyšší úrovně)

**Signatura:** `const request = (body, origin = ORIGIN) =>`

Vstupy: tělo přihlášky `body` a volitelný `origin` (výchozí `ORIGIN`). Vrátí nový objekt `Request` s metodou `POST` na cestu `/api/signup` webu `ORIGIN`, s hlavičkou `Content-Type: application/json` a hlavičkou `Origin` rovnou parametru `origin`; tělo je `JSON.stringify(body)`. Nic neodesílá, jen sestaví požadavek v paměti. Na rozdíl od helperu `pozadavek` v testech odběru webu nelze hlavičku `Origin` vynechat, změnit typ obsahu ani podvrhnout syrové tělo. Podle volání ve zdroji ho používá 5 z 7 případů modulu (č. 2–6, číslováno podle pořadí v souboru); případy č. 1 a 7 ho nevolají. Případ 4 jím skládá všech pět vstupů své tabulky, z toho jeden s cizím `origin`. Bez CALC: helper nepracuje s medicínskou hodnotou ani výpočtem a volaný produkční kód (`onRequestPost`) není v `symbol_names` výpočetních karet. Jiná karta tuto definici nepopisuje; toto ID je jediná evidovaná identita modulu. Zmrazený rozsah 27–31 se shoduje se současným.

### Případy mimo zmrazený inventář

Sedm registrací `test(...)` tohoto modulu není v žádném výčtu dokumentace. Jsou to nové symboly mimo zmrazený inventář: mají vlastní kotvu a popis, ale nejsou klíči C1 a do C1 se nepočítají (`ROOT-UPRESNENI-C08-IDENTITA.json`). Číslováno podle pořadí v souboru.

<a id="novy-symbol-landing-page-studie-signup-test-1"></a>
#### Případ 1: Konfigurace zveřejní jen veřejný klíč Turnstile a nesmí se ukládat do mezipaměti

**Nový symbol:** `test::config publishes only the public Turnstile site key and is no-store` · **Umístění:** `33–39` · není klíčem C1

**Původní název:** `config publishes only the public Turnstile site key and is no-store`

**Příprava:** Zavolá `getConfig({ env })`. Bez náhrady `fetch`.

**Assert contract:** Stav 200; tělo JSON je přesně objekt s jediným klíčem `turnstileSiteKey` a veřejným klíčem z `env`; `Cache-Control` obsahuje `no-store`; `X-Robots-Tag` obsahuje `noindex`.

**Meze:** „Jen“ plyne z přesného porovnání těla; ostatní hlavičky test nekontroluje. Bez CALC: případ nepracuje s medicínskou hodnotou ani výpočtem.

<a id="novy-symbol-landing-page-studie-signup-test-2"></a>
#### Případ 2: Platná přihláška ověří Turnstile a pošle krátký čistě textový e-mail přes Resend

**Nový symbol:** `test::valid signup verifies Turnstile and sends a minimal text-only Resend email` · **Umístění:** `41–62` · není klíčem C1

**Původní název:** `valid signup verifies Turnstile and sends a minimal text-only Resend email`

**Příprava:** Náhrada `globalThis.fetch` zapisuje `{ url, options }`; URL s podřetězcem `siteverify` dostane úspěch Turnstile s hostname webu a akcí `study_signup`, každé jiné URL odpověď JSON s polem `id`. Volá `signup` s požadavkem z `request(valid)`.

**Assert contract:** Stav 200 a tělo `{ ok: true }`; právě dvě volání `fetch`. Tělo druhého volání je JSON zprávy: `reply_to` je e-mail z přihlášky, `to[0]` je adresát z `env.SIGNUP_TO_EMAIL`, `text` je řetězec, pole `html` chybí, `text` bez ohledu na velikost písmen neobsahuje `turnstile`, `token`, `diagnoz` ani `diagnóz`, `glyk` a `inzulin`, a celá zpráva neobsahuje dvě testové tajné hodnoty z `env` (neopisují se).

**Meze:** URL ani hlavičky volání služby Resend se nekontrolují; pořadí volání se nekontroluje, jen že druhé nese tělo zprávy. Náhrada rozlišuje cíl jen podřetězcem URL. Původní `fetch` se vrací v `finally`. Bez CALC: případ nepracuje s medicínskou hodnotou ani výpočtem.

<a id="novy-symbol-landing-page-studie-signup-test-3"></a>
#### Případ 3: Vyplněná past na roboty vrátí obecný úspěch bez volání Turnstile a e-mailu

**Nový symbol:** `test::honeypot returns the generic success without Turnstile or email calls` · **Umístění:** `64–74` · není klíčem C1

**Původní název:** `honeypot returns the generic success without Turnstile or email calls`

**Příprava:** Náhrada `fetch` počítá volání a vyhodí chybu; požadavek z `request` má v poli `website` vyplněnou hodnotu.

**Assert contract:** Stav 200, tělo `{ ok: true }` a 0 volání `fetch`.

**Meze:** Že se nevolá ani Turnstile, ani e-mail, dokládá jen nulový počet volání náhrady. Bez CALC: případ nepracuje s medicínskou hodnotou ani výpočtem.

<a id="novy-symbol-landing-page-studie-signup-test-4"></a>
#### Případ 4: Kontrola požadavku odmítne přihlášku dřív, než zavolá cokoli venku

**Nový symbol:** `test::request validation is fail-closed before external calls` · **Umístění:** `76–95` · není klíčem C1

**Původní název:** `request validation is fail-closed before external calls`

**Příprava:** Tabulka pěti vstupů z `request`: cizí `origin` → 403; `consent: false` → 400; neplatný e-mail → 400; `wearables` s volným textem → 400; navíc pole `diagnosis` → 400. Náhrada `fetch` počítá volání a vyhodí chybu.

**Assert contract:** Každý vstup dostane stav podle tabulky a pole `ok` v těle odpovědi není definované (`undefined`); po všech pěti vstupech je počet volání `fetch` 0.

**Meze:** Požaduje, aby chybová odpověď pole `ok` neměla vůbec; obsah chybové odpovědi jinak nekontroluje. Bez CALC: případ nepracuje s medicínskou hodnotou ani výpočtem.

<a id="novy-symbol-landing-page-studie-signup-test-5"></a>
#### Případ 5: Neúspěšné ověření Turnstile nikdy nevolá Resend

**Nový symbol:** `test::failed Turnstile never calls Resend` · **Umístění:** `97–106` · není klíčem C1

**Původní název:** `failed Turnstile never calls Resend`

**Příprava:** Náhrada `fetch` na každé volání vrátí JSON `{ success: false }` se stavem 200 a počítá volání; požadavek `request(valid)`.

**Assert contract:** Stav 400 a právě jedno volání `fetch`.

**Meze:** Kam to jediné volání vedlo, test nekontroluje (URL se nezapisuje). Bez CALC: případ nepracuje s medicínskou hodnotou ani výpočtem.

<a id="novy-symbol-landing-page-studie-signup-test-6"></a>
#### Případ 6: Jiný hostname nebo akce v odpovědi Turnstile skončí odmítnutím

**Nový symbol:** `test::Turnstile hostname or action mismatch fails closed` · **Umístění:** `108–120` · není klíčem C1

**Původní název:** `Turnstile hostname or action mismatch fails closed`

**Příprava:** Náhrada `fetch` vrátí úspěch Turnstile s cizím hostname a současně jinou akcí; požadavek `request(valid)`.

**Assert contract:** Stav 400 a právě jedno volání `fetch`.

**Meze:** Název mluví o hostname nebo akci; test mění obě hodnoty současně, každou zvlášť nezkouší (mez testu, ne rozpor s kódem). Bez CALC: případ nepracuje s medicínskou hodnotou ani výpočtem.

<a id="novy-symbol-landing-page-studie-signup-test-7"></a>
#### Případ 7: Zveřejněné HTML nemá zbytky návrhového nástroje a drží zástupné texty soukromí

**Nový symbol:** `test::published HTML has no design-tool artifacts and keeps privacy placeholders` · **Umístění:** `122–131` · není klíčem C1

**Původní název:** `published HTML has no design-tool artifacts and keeps privacy placeholders`

**Příprava:** Přečte `../public/index.html` (vůči souboru testu) jako text UTF-8; HTML se zde nečetlo.

**Assert contract:** Text neobsahuje `{{`, `}}`, `sc-camel`, `<sc-`, `<x-dc` ani `</x-dc`, `support.js` a `text/x-dc`; obsahuje `noindex,nofollow`, zástupné texty `[DOPLNIT: správce / zadavatel studie]` a `[DOPLNIT: zásady ochrany osobních údajů studie]`, `věk 18 let a více` a `je mi 18 let a více`; neobsahuje pole `name="name"`, `name="c-dm1"` ani `name="c-cgm"`.

**Meze:** Hledá řetězce kdekoli v souboru, stránku nevykresluje; nezkoumá, kde zástupné texty stojí. Bez CALC: případ nepracuje s medicínskou hodnotou ani výpočtem.

<a id="jsmodule-web-glucobite-test-odber-test"></a>
## Modul 2: odběr novinek živého webu (`test/odber.test.js`)

**Zdroj:** `Web-GlucoBite/test/odber.test.js`

Testy API odběru novinek živého webu (komentář ř. 1: bez sítě, `fetch` je nahrazený, názvy česky s datem). Importují výchozí `worker` z `../worker/index.js` a `MAX_TELO`, `normalizujEmail` a `obsluzOdber` z `../worker/odber.js`. Případy modulu a helpery `pozadavek` a `falesnaSit` popisuje přijatá stránka [Testy webu](../web/testy.md) pod vlastními ID; zde je jen identita vnořené funkce `fetchFn` z lexikálního výčtu.

### Identita z lexikálního výčtu v modulu 2

<a id="symbol-1f89af6e44c03092"></a>
#### `fetchFn` v testech odběru živého webu

**ID:** `SYMBOL-1f89af6e44c03092` · **Umístění:** `35–39` · **Role:** pomocná definice · **Vlastník:** helper [`falesnaSit`](../web/testy.md#symbol-3211ac357e456f25) (`SYMBOL-3211ac357e456f25`)

**Signatura:** `const fetchFn = async (url, volby) =>`

Pojmenovaná vnořená asynchronní funkce: náhrada `fetch`, kterou vytvoří každé volání helperu [`falesnaSit`](../web/testy.md#symbol-3211ac357e456f25) (ř. 33–41) nad vlastním polem `volani`. Vstupy `url` a `volby`. Do `volani` přidá záznam `{ url: String(url), volby }` (volby bez kopie). URL s podřetězcem `turnstile` dostane `Response` se stavem 200 a tělem `JSON.stringify(turnstile)` z parametru `falesnaSit`; jakékoli jiné URL dostane výsledek `brevo()` (výchozí odpověď 201 bez těla, případy dodávají vlastní, i vyhazující výjimku). Výjimka z `brevo()` se projeví jako odmítnutý slib. Žádná síť. Vlastník ji vrací v objektu `{ volani, fetchFn }`. Helper `falesnaSit`, a s ním tuto funkci, podle volání ve zdroji používá 16 z 18 případů modulu (č. 1–16, číslováno podle pořadí v souboru); bez ní jsou případy č. 17 a 18. Případy č. 7, 11, 12 a 14 volají `falesnaSit` v cyklu, tedy s novou instancí pro každou položku své tabulky, a případ č. 12 navíc ještě jednou mimo cyklus pro `jine`; každá instance má vlastní pole `volani`. Případy ji předávají `obsluzOdber` jako třetí argument. Stejnou definici popisuje přijatá karta [`falesnaSit.fetchFn`](../web/testy.md#symbol-2fe21e044ed7b472) (`SYMBOL-2fe21e044ed7b472`, jiný výčet); toto ID je záznam lexikálního výčtu `symboly-ostatni.json` a alias se nezakládá. Bez CALC. Zmrazený rozsah 35–39 se shoduje se současným.

<a id="jsmodule-web-glucobite-web2-test-kontrola-dist-test"></a>
## Modul 3: kontrola výstupu webu 2 (`kontrola-dist.test.js`)

**Zdroj:** `Web-GlucoBite/web2/test/kontrola-dist.test.js`

Testy skriptu kontroly výstupu webu 2 (komentář ř. 1: dva režimy a pravidla z kap. 8, W1, 19. 10. 2026, na malých vymyšlených výstupech v dočasném adresáři). Importují `zkontroluj` z `../scripts/kontrola-dist.mjs`. Případy a helpery `stranka` a `over` popisuje přijatá stránka [Testovací pomocníci webu 2](../web/web2-testy.md); zde je jen identita helperu `vystup` z lexikálního výčtu. Na HEAD repozitáře webu `8d61f7d` má soubor 446 řádků a 35 případů (zmrazený pin 250 řádků, stav `10d4cd9a9` 344 řádků a 29 případů); šest nových případů ze 17. a 20. 11. 2026 popisuje přijatá stránka jako nové symboly mimo zmrazený inventář. Otisk je SHA-256 obsahu v LF podle revize HEAD.

### Identita z lexikálního výčtu v modulu 3

<a id="symbol-620bf90010995770"></a>
#### `vystup`

**ID:** `SYMBOL-620bf90010995770` · **Umístění:** `16–23` · **Role:** pomocná definice · **Vlastník:** sám sebe (definice nejvyšší úrovně)

**Signatura:** `async function vystup(soubory, robots = …)`

Vstupy: objekt `soubory` (relativní cesta → obsah) a volitelný text `robots`, výchozí `User-agent: *` a `Disallow: /` (zákaz celého webu). Vytvoří nový dočasný adresář (`mkdtemp` s předponou `gb-web2-` v `tmpdir()`), pro každou dvojici z `{ "robots.txt": robots, ...soubory }` založí rodičovské adresáře a zapíše soubor v UTF-8; vrátí cestu adresáře. Klíč `robots.txt` v `soubory` výchozí obsah přepíše. Sám nic nemaže; úklid dělá volající helper [`over`](../web/web2-testy.md#symbol-09f47ecf5675d3f7) v `finally`. Ve zdroji ho volá jen helper `over` (jediné volání mimo vlastní definici, ř. 25); případy ho přímo nevolají. Helper `over` podle volání ve zdroji volají všechny případy modulu (na HEAD webu `8d61f7d` 35 z 35). Stejnou definici popisuje přijatá karta [`vystup`](../web/web2-testy.md#symbol-0a0a4618c1ba2c2b) (`SYMBOL-0a0a4618c1ba2c2b`); toto ID je záznam lexikálního výčtu `symboly-ostatni.json` se jménem `=.vystup` (předpona `=.` je artefakt výčtu, ve zdroji je jediná definice `vystup`) a alias se nezakládá. Bez CALC. Zmrazený rozsah 15–23 pochází ze starší verze souboru (jiný pin); současná definice je na ř. 16–23.

<a id="jsmodule-web-glucobite-web2-test-odber-test"></a>
## Modul 4: odběr novinek webu 2 (`web2/test/odber.test.js`)

**Zdroj:** `Web-GlucoBite/web2/test/odber.test.js`

Kopie testů odběru živého webu pro web 2. Podle komentáře na ř. 5 (19. 10. 2026) běží Worker webu 2 v režimu „produkce“ přes `./produkce-worker.js`; proti `Web-GlucoBite/test/odber.test.js` se soubor liší jen tímto komentářem a importem `worker`, takže všechny řádky od ř. 6 jsou o jeden posunuté. Případy a helpery `pozadavek` a `falesnaSit` popisuje přijatá stránka [Testovací pomocníci webu 2](../web/web2-testy.md); zde je jen identita vnořené funkce `fetchFn` z lexikálního výčtu.

### Identita z lexikálního výčtu v modulu 4

<a id="symbol-036f8e7d907055a9"></a>
#### `fetchFn` v testech odběru webu 2

**ID:** `SYMBOL-036f8e7d907055a9` · **Umístění:** `36–40` · **Role:** pomocná definice · **Vlastník:** helper [`falesnaSit`](../web/web2-testy.md#symbol-31198389f438a5ca) (`SYMBOL-31198389f438a5ca`)

**Signatura:** `const fetchFn = async (url, volby) =>`

Pojmenovaná vnořená asynchronní funkce v helperu [`falesnaSit`](../web/web2-testy.md#symbol-31198389f438a5ca) (ř. 34–42), kód shodný s `fetchFn` v testech odběru živého webu: zapíše `{ url: String(url), volby }` do pole `volani` vlastníka, URL s podřetězcem `turnstile` dostane `Response` 200 s tělem `JSON.stringify(turnstile)`, jinak vrátí `brevo()`. Žádná síť; výjimka z `brevo()` se projeví jako odmítnutý slib. Helper `falesnaSit`, a s ním tuto funkci, podle volání ve zdroji používá 16 z 18 případů modulu (č. 1–16, číslováno podle pořadí v souboru); bez ní jsou případy č. 17 a 18. Případy č. 7, 11, 12 a 14 volají `falesnaSit` v cyklu, tedy s novou instancí pro každou položku své tabulky, a případ č. 12 navíc ještě jednou mimo cyklus pro `jine`; každá instance má vlastní pole `volani`. Případy ji předávají `obsluzOdber` jako třetí argument. Stejnou definici popisuje přijatá karta [`falesnaSit.fetchFn`](../web/web2-testy.md#symbol-42419ecb9475ac33) (`SYMBOL-42419ecb9475ac33`); toto ID je záznam lexikálního výčtu `symboly-ostatni.json` a alias se nezakládá. Bez CALC. Zmrazený rozsah 36–40 se shoduje se současným.

<a id="jsmodule-web-glucobite-web2-test-prevzeti-test"></a>
## Modul 5: převzetí dokumentace (`prevzeti.test.js`)

**Zdroj:** `Web-GlucoBite/web2/test/prevzeti.test.js`

Testy převzetí dat z tagu do webu 2 (komentář ř. 1: varianta C, W3 krok 5, 20. 10. 2026, na vymyšleném repozitáři v dočasném adresáři, ne na repozitáři aplikace; komentář ř. 2: od VS-W2 20. 11. 2026 pravidla `prevzeti.json` míří na skutečné cesty repozitáře aplikace a vymyšlené repo je kopíruje). Importují `prevzit` a `overPrevzeti` z `../scripts/prevzit-dokumentaci.mjs` (reference: [Převzetí dokumentace](../web/prevzeti-dokumentace.md)). Konstanta `WEB2` je kořen webu 2 a `REPO_APLIKACE` adresář o dvě úrovně výš (repozitář aplikace); helper `git` (ř. 14) by při běhu spouštěl `git -C <repo>` přes `execFileSync` s `gc.auto=0` a testovací identitou autora. Případy, nové pomocné definice a helper `git` popisuje přijatá stránka [Testovací pomocníci webu 2](../web/web2-testy.md); zde je jen identita helperu `pripravit` z lexikálního výčtu. Na HEAD repozitáře webu `8d61f7d` má soubor 132 řádků a osm případů: pět původních a tři nové z commitu `e514ef6` (20. 11. 2026). Komentář případu č. 5 (ř. 106) od téhož commitu zní „Skutečný web2: když existuje prevzato.json, musí sedět.“; dřívější zastaralé tvrzení, že manifest webu 2 zatím neexistuje, z testu zmizelo (FIND-D3-2170). Případ volá `overPrevzeti` nad skutečným webem 2 a s existujícím manifestem požaduje, aby jeho kontrola tagu, commitu a otisků převzatých souborů nevrátila žádnou chybu. Nic se nespouštělo.

### Identita z lexikálního výčtu v modulu 5

<a id="symbol-bde471d90c092cc7"></a>
#### `pripravit`

**ID:** `SYMBOL-bde471d90c092cc7` · **Umístění:** `17–40` · **Role:** pomocná definice · **Vlastník:** sám sebe (definice nejvyšší úrovně)

**Signatura:** `async function pripravit()`

Bez argumentů. Vytvoří dočasný kořen (`mkdtemp` s předponou `gb-prevzeti-`) a v něm cesty `repo` a `web`. Do `repo` zapíše šest umělých souborů podle skutečných cest repozitáře aplikace (commit `e514ef6`, VS-W2, 20. 11. 2026): `releases.json` (konstanta `RELEASES`, schéma 2 a prázdný seznam vydání), `compatibility.json` (schéma 2), `docs/matice-hodinek-garmin.json`, návod `docs/navody/aplikace/01.md` (podle jeho textu ho bere `navod-aplikace.mjs`, ne převzetí), soubor `docs/pravni/x.md`, který nesmí ven, a `zname-problemy.json`. Potom přes helper `git` provede `init`, `add .`, `commit` se zprávou `v1` a tag `sestava-1.0.0`; vytvoří adresář `web` a zkopíruje do něj skutečný soubor `prevzeti.json` z kořene webu 2 (`WEB2`). Vrátí `{ koren, repo, web }`. Úklid kořene dělají volající případy v `finally`; selhání uvnitř `pripravit` nic neuklidí. Při běhu by spouštěl Git, zde nic spuštěno nebylo. Podle volání ve zdroji ho používá 5 z 8 případů modulu (č. 1–4 a nový případ se složkovým pravidlem); případ č. 5 a dva nové případy VS-W2 čtou skutečný web 2 a `pripravit` nevolají. Stejnou definici popisuje přijatá karta [`pripravit`](../web/web2-testy.md#symbol-f10beb4dc0abda93) (`SYMBOL-f10beb4dc0abda93`); toto ID je záznam lexikálního výčtu `symboly-ostatni.json` se jménem `=.pripravit` (předpona `=.` je artefakt výčtu) a alias se nezakládá. Bez CALC. Na HEAD repozitáře webu `8d61f7d` je definice na ř. 17–40; zmrazený rozsah 13–36 (historie) začínal o řádek dřív, na prázdném řádku 13 revize `10d4cd9a9`.

<a id="jsmodule-web-glucobite-web2-test-zamek-test"></a>
## Modul 6: zámek náhledu webu 2 (`zamek.test.js`)

**Zdroj:** `Web-GlucoBite/web2/test/zamek.test.js`

Testy zámku náhledu webu 2 (komentář ř. 1: W1, 19. 10. 2026, bez platného tokenu Cloudflare Access odpověď 403). Importují výchozí `worker` z `../worker/index.js`, `STRANKA_HLAVICKY_NAHLED` z `../worker/odpovedi.js` a `_vymazMezipamet` z `../worker/zamek.js`. Při načtení modulu se přes WebCrypto vytvoří dva páry klíčů RSA (`klic`, `cizi`) a veřejný klíč ve tvaru JWK; globální náhrada `fetch` vrací sadu klíčů a ověřuje, že se volá jen cesta certifikátů týmu (adresa týmu se neopisuje); `beforeEach` maže mezipaměť klíčů. Případy a helpery `b64url`, `podepis`, `ted` a `pozadavek` popisuje přijatá stránka [Testovací pomocníci webu 2](../web/web2-testy.md); zde je jen identita helperu `platnyObsah` z lexikálního výčtu.

### Identita z lexikálního výčtu v modulu 6

<a id="symbol-cd211d53fbc5745c"></a>
#### `platnyObsah`

**ID:** `SYMBOL-cd211d53fbc5745c` · **Umístění:** `24` · **Role:** pomocná definice · **Vlastník:** sám sebe (definice nejvyšší úrovně)

**Signatura:** `const platnyObsah = () =>`

Bez vstupů vrátí nový objekt nároků tokenu: `aud` jako pole s jediným prvkem `AUD`, `iss` rovný týmu `TYM`, `exp` = `ted() + 3600` (hodina od teď), `iat` = `ted()` a syntetický e-mail (neopisuje se). Časy jsou v sekundách od epochy z helperu [`ted`](../web/web2-testy.md#symbol-f23b5261c59fac6b) (`Math.floor(Date.now() / 1000)`, hodiny procesu), volaného dvakrát. Objekt nepodepisuje; podpis dělá volající přes [`podepis`](../web/web2-testy.md#symbol-1ee613691cdcdf12). Podle volání ve zdroji ho používá 12 z 18 případů modulu (č. 2–7, 9, 10 a 15–18, číslováno podle pořadí v souboru); bez něj jsou případy č. 1, 8 a 11–14. Několik případů pole přepisuje (`aud`, `exp`, `iss`, `email`). Stejnou definici popisuje přijatá karta [`platnyObsah`](../web/web2-testy.md#symbol-0a97d0d3d7f22ca3) (`SYMBOL-0a97d0d3d7f22ca3`); toto ID je záznam lexikálního výčtu `symboly-ostatni.json` se jménem `=.platnyObsah` (předpona `=.` je artefakt výčtu) a alias se nezakládá. Bez CALC. Zmrazený rozsah ř. 24 se shoduje se současným.

## Dohledatelnost vlastníků

Vlastníkem pojmenované vnořené funkce je nejbližší obalující pojmenovaná definice, nikdy anonymní callback ani jiná closure (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`); build to ověřuje podle rozsahů řádků v aktuálním zdroji. U obou funkcí `fetchFn` je to helper `falesnaSit`, jehož ID ze stejného výčtu (`symboly-ostatni.json`) má přijatou kotvu na stránce [Testy webu](../web/testy.md#symbol-3211ac357e456f25), respektive [Testovací pomocníci webu 2](../web/web2-testy.md#symbol-31198389f438a5ca). Ostatní čtyři identity jsou definice nejvyšší úrovně a vlastní samy sebe.

## Rozsah důkazu

Rozsahy řádků jsou čerstvé z pracovního stromu. Soubor studie patří aplikačnímu repozitáři (revize `55b361347`), pět souborů webu samostatnému repozitáři `Web-GlucoBite`, který aplikační repozitář ignoruje. Git jsem nespouštěl; u všech šesti souborů jsem binární index příslušného repozitáře přečetl jako data a obsah na disku je po normalizaci konců řádků shodný s jeho záznamem. Ověření proti HEAD dělá koordinátor. Zmrazený pin se liší jen u `kontrola-dist.test.js`; jeho zmrazený rozsah je u identity uveden jako historie.

Četba neobsahovala běh `node --test`, import testovaných modulů, prohlížeč ani síť. Produkční funkce studie (`functions/api/config.js`, `functions/api/signup.js`), zveřejněné HTML studie, Workery webu a webu 2, skripty `kontrola-dist.mjs` a `prevzit-dokumentaci.mjs`, obsah `prevzeti.json` ani `produkce-worker.js` se zde nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejným revizím a prostředí.
