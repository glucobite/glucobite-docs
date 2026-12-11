# Reference konfigurace a vlastního CI webu2

[Reference](../README.md) · [Sestavení](../../technika/web2-sestaveni.md)

Třináct logických jednotek jedenácti zdrojů; generovaný lock má výslovný skupinový záznam, vlastní CI a konfigurace samostatné jednotky. Signatury jsou jména dokumentačních jednotek, nikoli doslovný náhradní obsah konfigurace. Zdrojové a strukturální posouzení, bez nových kanonických případů nebo skutečného CI/nasazení. **Dokumentovaný stav** konfigurací převzetí, Workeru a hlaviček: kód repozitáře webu na revizi `8d61f7d` (25. 11. 2026); tři nové konfigurační soubory sady převzetí dokumentace mají karty bez ID za modulem `prevzeti.json`.

## Modul `Web-GlucoBite/web2/package.json`

<a id="symbol-05d84b3aa0b0dc6d"></a>
### `config.package_scripts`

**ID:** `SYMBOL-05d84b3aa0b0dc6d` · **Umístění:** `Web-GlucoBite/web2/package.json:1`

```json
# config.package_scripts (own source configuration or explicit generated-lock group)
```

Definuje vstupní příkazy a přímé závislosti samostatného webu2.

**Vstupy, výsledek, účinky a meze:** Projekt je privátní ESmodul. Dev spouští Astrodev; build je Astrobuild a potom vlastní kontrola-dist; build:produkce volá sestav.mjsprodukce; test Nodeglobdevíti*.test.js; deploy Wrangler. Tyto příkazy mohou zapisovat výstup nebo nasazovat, tento přezkum je nespouštěl. Deklarované Node>=22 je slabší než enginesAstro>=22.12 v locku; používanéCI uvádíNode24. Přímé verze sitemap 3.7.4/Starlight0.42.6/Astro7.3.5/Wrangler4.150.0 jsou požadavky souboru, ne kontrola aktuálnosti internetu. Build sám nevolá overPrevzeti. Konfigurace dále deklaruje v overrides klíč `undici@7.29.1` s hodnotou `7.30.1`; jde o přepis omezený verzí, nikoli o plošnou změnu všech hlavních verzí undici. [Současný místní CI postup](lokalni-ci.md). Příkazy a přímé závislosti se touto změnou nemění; jde o nastavení stromu nástrojů, nikoli ověření bezpečnosti verze nebo provedeného sestavení.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/web2/package-lock.json`

<a id="symbol-cc3fcceb65ee62fe"></a>
### `config.dependency_lock`

**ID:** `SYMBOL-cc3fcceb65ee62fe` · **Umístění:** `Web-GlucoBite/web2/package-lock.json:1`

```json
# config.dependency_lock (own source configuration or explicit generated-lock group)
```

Uzamyká konkrétní strom závislostí webu2 v generovaném formátu npm.

**Vstupy, výsledek, účinky a meze:** LockfileVersion3 obsahuje 412 záznamů packages včetně kořene, také development/optional/platformní balíčky. Není to 412 vlastních funkcí nebo nutně 412 načtených runtimeknihoven. Obsahuje verze,resolved,integrity a dostupná engines/license metadata; neprokazuje instalaci, bezvadnost, síťovou dostupnost nebo právní audit. Jako generovaný zámek třetích stran má skupinový záznam, vlastní skripty a konfigurace jsou oddělené. Celý JSON strukturálně přečtený, bez npmci/audit nebo změny locku. V současném locku je v node_modules/miniflare/node_modules/undici uzamčena verze 7.30.1 včetně resolved a integrity. Posouzená další změna se týká pouze metadat dev a libc; názvy, verze, resolved i integrity balíčků zůstaly shodné. Lock obsahuje 412 záznamů; přezkum verze závislostí je zdrojový.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/web2/prevzeti.json`

<a id="symbol-df1d25338220af83"></a>
### `config.import_allowlist`

**ID:** `SYMBOL-df1d25338220af83` · **Umístění:** `Web-GlucoBite/web2/prevzeti.json:1`

```json
# config.import_allowlist (own source configuration or explicit generated-lock group)
```

Vymezuje tři povolené zdrojové převody importeru a osm zakázaných jmen.

**Vstupy, výsledek, účinky a meze:** Povolene na revizi webu `8d61f7d` převádí `releases.json` a `compatibility.json` z kořene repa aplikace a `docs/matice-hodinek-garmin.json` do `src/data/` (`hodinky-garmin.json`). Dřívější převody `docs-public/navody/`, `docs-public/karty/` a `zname-problemy.json` jsou pryč; Známé problémy přebírá samostatná sada `prevzeti-dokumentace.json`. Zakazane má interní/právní/tester/záznamové a tajnépřípony/jména. Samotný JSON neprovede import, podpisref, právní schválení nebo kontrolu obsahu; skutečné vynucení řeší prevzit-dokumentaci.mjs. Cesty nejsou automaticky tato zakázková složka obsah/pracovni. Současné názvy jsou návrh kontraktu, nikoli existence publikovatelných zdrojů.

**Současný kód** (revize webu `8d61f7d`): Popis souboru vymezuje převzetí z tagu sestavy `sestava-X.Y.Z` (do prvního tagu i z konkrétního commitu), cesty podle odpovědi agenta aplikace z 20. 11. 2026 (VS-W2) a uvádí, že návody a snímky zatím připravují skripty `navod-aplikace.mjs` a `obrazky-server.mjs`. Převod matice hodinek přibyl 27. 10. 2026.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/web2/prevzeti-dokumentace.json`

Nový soubor (od 16. 11. 2026, revize webu `8d61f7d`, 14 řádků). Pravidla druhé sady převzetí `dokumentace` pro `prevzit-dokumentaci.mjs --sada dokumentace`.

<a id="novy-symbol-prevzeti-dokumentace-pravidla"></a>
### Nový symbol mimo zmrazený inventář: `config.document_set_import_allowlist`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/prevzeti-dokumentace.json:1`

```json
# config.document_set_import_allowlist (own source configuration)
```

Objekt s popisem, výchozím zdrojovým repem `repo` (relativní cesta od web2 ke složce exportu dokumentace pro GitHub, která má vlastní Git), polem `povolene` a polem `zakazane`. Povoluje šest kořenových souborů exportu (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE-DOCS.md`, `SECURITY.md`, `ZNAME-PROBLEMY.md`) do `dokumentace/` a celou složku `docs/` do `dokumentace/docs/`. Zakázaná jména jsou stejná jako v `prevzeti.json` (osm částí cesty: interní, právní, testerské a záznamové části a tajné přípony a jména). Popis uvádí převzetí z konkrétního commitu a následné `dokumentace-kontrola.mjs --zapis`; převzaté soubory jsou bajtově shodné se zdrojem. Samotný JSON nic nepřebírá; vynucení řeší `prevzit` a `overPrevzeti`. Jméno jednotky je dokumentační, ne obsah souboru.

**Souvislosti:** [převzetí dokumentace](prevzeti-dokumentace.md).

## Modul `Web-GlucoBite/web2/prevzato-dokumentace.json`

Nový soubor (generovaný, revize webu `8d61f7d`, 2 079 řádků). Manifest posledního převzetí sady `dokumentace`, který zapisuje `prevzit` a čtou `overPrevzeti`, `nactiSadu` a testy.

<a id="novy-symbol-prevzato-dokumentace-manifest"></a>
### Nový symbol mimo zmrazený inventář: `config.document_set_manifest`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/prevzato-dokumentace.json:1`

```json
# config.document_set_manifest (generated manifest)
```

Objekt `{ tag, commit, prevzato, soubory }`. Na revizi `8d61f7d` uvádí převzetí z commitu `23568f5` zdrojového repa exportu dokumentace (plný 40znakový commit), datum převzetí 25. 11. 2026 a v `soubory` 2 072 cílů pod `dokumentace/` s SHA-256 převzatých bajtů (z toho 23 příloh v `docs/media/`). Ruční úprava převzatého souboru neprojde `overPrevzeti`. Manifest neprokazuje podpis ani schválení obsahu a seznam se neopisuje. Na revizi webu `9a19500` je převzetí z commitu `78417ea` s datem 1. 12. 2026, opět 2 072 cílů (23 příloh).

**Souvislosti:** [převzetí dokumentace](prevzeti-dokumentace.md).

## Modul `Web-GlucoBite/web2/.gitattributes`

Nový soubor (od 16. 11. 2026, revize webu `8d61f7d`, 2 řádky).

<a id="novy-symbol-gitattributes-dokumentace"></a>
### Nový symbol mimo zmrazený inventář: `config.git_attributes`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/.gitattributes:1`

```text
# config.git_attributes (own source configuration)
```

Jediné pravidlo `dokumentace/** -text`: Git u převzaté dokumentace nemění konce řádků, aby soubory zůstaly bajtově shodné se zdrojem a jejich otisky v `prevzato-dokumentace.json` platily. Komentář na prvním řádku to vysvětluje. Na jiné soubory web2 se pravidlo nevztahuje.

**Souvislosti:** [převzetí dokumentace](prevzeti-dokumentace.md).

## Modul `Web-GlucoBite/web2/wrangler.jsonc`

<a id="symbol-cf0eb65f00a087d3"></a>
### `config.preview_worker`

**ID:** `SYMBOL-cf0eb65f00a087d3` · **Umístění:** `Web-GlucoBite/web2/wrangler.jsonc:1`

```jsonc
# config.preview_worker (own source configuration or explicit generated-lock group)
```

Deklaruje samostatný zamčený Worker náhledu webu2.

**Vstupy, výsledek, účinky a meze:** Pevné mainworker/index,jen previewcustomdomain,namejinýnežprodukce,workersdev/previewURLsfalse,assetsdist/bindingASSETS/runworkerfirst,404page/droptrailingslash,observabilityenabled. VarsREZIMnahled,SIGNUPfalse,BREVOsimulate a veřejnéidentifikátoryAccess. Není zdeBrevo/Turnstilesecret; existence souboru neověří vzdálenouAccessaplikaci/DNS/secretbindings. Původních 5configtestů jej nyní četlo, Worker43případů bylo dříve syntetických; žádné skutečné nasazení.

**Současný kód** (revize webu `8d61f7d`; soubor se od `10d4cd9a9` nezměnil): Náhled má binding Workers AI `AI` (W-39), databázi D1 `FORUM` se zkušebními daty fóra (W-40; ID databáze podle komentáře není tajné) a pole `ratelimits` s `BOT_LIMIT` (8 za 60 s) a `FORUM_LIMIT` (5 za 60 s).

**Současný kód** (revize webu `59ddbad`, 1. 12. 2026): Pole `ratelimits` má navíc `HLAS_LIMIT` (10 za 60 s, hlasování u nápadů; podle komentáře se IP neukládá). Databázi `FORUM` používá i hlasování (tabulka `napady_hlasy`).

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/web2/wrangler.produkce.jsonc`

<a id="symbol-1216ddaf31c6504f"></a>
### `config.prepared_production_worker`

**ID:** `SYMBOL-1216ddaf31c6504f` · **Umístění:** `Web-GlucoBite/web2/wrangler.produkce.jsonc:1`

```jsonc
# config.prepared_production_worker (own source configuration or explicit generated-lock group)
```

Připravuje alternativní produkční konfiguraci pro budoucí přesun webu.

**Vstupy, výsledek, účinky a meze:** Používá stejný produkčníname a čtyřidomény jako kořenovákonfigurace,ASSETSrunworkerfirst,ratebindingODBER_LIMIT5/60 a livevars odběru/consentverze. REZIMprodukce je nezávislé na WEB2_REZIMsestavení. Tajemství do souboru nepatří a nepřítomnost tajnýchhodnot není ověření vzdálenékonfigurace. Komentář výslovně vymezuje budoucí schválený DenW; dokumentace nic nepřepnula. Novýconfigtest porovnal odpovídajícífields s kořenovýmzdrojem, ne živýWorker nebo úspěšnýdeploy.

**Současný kód** (revize webu `8d61f7d`; soubor se od `10d4cd9a9` nezměnil): Pole `ratelimits` má vedle `ODBER_LIMIT` také `BOT_LIMIT` (8 požadavků za 60 s, AI pomocník, W-39) a `FORUM_LIMIT` (5 zápisů za 60 s, fórum, W-40). Přibyl binding Workers AI `AI` bez tajemství.

**Současný kód** (revize webu `59ddbad`, 1. 12. 2026): Pole `ratelimits` má navíc `HLAS_LIMIT` (10 za 60 s). Přibylo pole `d1_databases` s databází `FORUM`, která má stejný název i ID jako v náhledu (komentář: tutéž databázi fóra používá náhled i produkce, přepnutí 1:1). Komentář v záhlaví uvádí, že produkce má mít stejné funkce jako náhled (fórum, hlasování, pomocník) a že tajemství fóra vkládá majitel v Cloudflare, ne do souboru. Test `nastaveni.test.js` porovnává limity, `ai` a `d1_databases` produkce s náhledem. Nic se nenasazovalo ani neověřovalo vůči Cloudflare.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/public/_headers`

<a id="symbol-bf2892d47ac8e1c4"></a>
### `config.static_asset_headers`

**ID:** `SYMBOL-bf2892d47ac8e1c4` · **Umístění:** `Web-GlucoBite/public/_headers:1`

```text
# config.static_asset_headers (own source configuration or explicit generated-lock group)
```

Deklaruje hlavičkovou politiku statických assetů původního informačního webu.

**Vstupy, výsledek, účinky a meze:** Na HEAD pět skupin, z toho původní čtyři:globálníCSP/HSTS/nosniff/referrer/permissions/COOP;potvrzeno aodhlaseno noindex/no-store;_astrocachepublic1rokimmutable. Nevytváří potvrzení/odhlášení a sama neodlišuje neúspěšnýassetstatus. Skutečný vlastníWorker může odpověď a hlavičky upravit, zejména chybovécache; to má vlastní důkazy. Zdrojovýtext není živéHTTPnebo obecná záruka bezpečnosti. Soubor byl cíleně doplněný do manifestu po zjištění příponové mezery inventury.

**Současný kód** (revize webu `8d61f7d`; soubor se od `10d4cd9a9` nezměnil): Pátá skupina `/video/*` (W-27, 30. 10. 2026) nastavuje `Cache-Control: public, max-age=86400`.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/web2/public/_headers`

<a id="symbol-35d3311939134df7"></a>
### `config.static_asset_headers`

**ID:** `SYMBOL-35d3311939134df7` · **Umístění:** `Web-GlucoBite/web2/public/_headers:1`

```text
# config.static_asset_headers (own source configuration or explicit generated-lock group)
```

Deklaruje shodnou výchozí hlavičkovou politiku statických assetů webu2.

**Vstupy, výsledek, účinky a meze:** Celý soubor je bajtově shodný s kořenovýmpublic/_headers. ObsahujeCSPbezPagefindwasm/analytickýchrozšířeníWorkeru,techniképagenostore a dlouhou_astrocache. Finální hlavičky z vlastníWorkerobsluhy vycházejí z jejího režimu a kódu; tato deklarace není jejich skutečnéHTTPměření. Assetspravidla nejsou Accesszámek a neprokazují,žejeWorkerna každé cestě skutečně nasazený. Neproběhl build/hosting/deploy; tento vlastní zdroj není vyřazenýjenkvůlishodnékopii.

**Současný kód** (revize webu `8d61f7d`; soubor se od `10d4cd9a9` nezměnil): Pátá skupina `/video/*` (W-27, 30. 10. 2026) nastavuje `Cache-Control: public, max-age=86400`. Soubor zůstává bajtově shodný s kořenovým `public/_headers`.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/.github/workflows/ci.yml`

<a id="symbol-928781a95d74088b"></a>
### `ci.triggers_and_permissions`

**ID:** `SYMBOL-928781a95d74088b` · **Umístění:** `Web-GlucoBite/.github/workflows/ci.yml:1`

```yaml
# ci.triggers_and_permissions (own source configuration or explicit generated-lock group)
```

Vymezuje spouštěcí události a společné oprávnění CI repozitáře webu.

**Vstupy, výsledek, účinky a meze:** Pushmain a pullrequest spouští workflow,contentsread a checkoutbezpersistcredentials,akcepřipnuténaSHA,jobyubuntu/timeout15min/Node24 a vypnutáAstrotelemetrie. Zdroj není log skutečnéhoGithubběhu ani potvrzení oprávnění cloudového účtu. Instalační/audit/test/build kroky mají vedlejší účinky ve workflowcheckoutu; tady se workflow ani npmci nespouštěly.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

<a id="symbol-e2f3c0214257dc4a"></a>
### `ci.original_web_job`

**ID:** `SYMBOL-e2f3c0214257dc4a` · **Umístění:** `Web-GlucoBite/.github/workflows/ci.yml:1`

```yaml
# ci.original_web_job (own source configuration or explicit generated-lock group)
```

Popíše job původního informačního webu.

**Vstupy, výsledek, účinky a meze:** Rootworkingdir:checkout,Node24/npmcache,npmci,audithigh,test,build s formulářemvypnutým a zapnutým s veřejným testklíčem,Wranglerdeploydry-runoutdir.wrangler-dry. Dry-run není skutečnýdeploy; komentář odlišuje následnéCloudflareWorkersBuilds, jejichživýstav zde neověřený. Složkyvýstupu/instalace vCI nejsou výsledky dokumentačního běhu.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

<a id="symbol-48baef1bda745e63"></a>
### `ci.web2_job`

**ID:** `SYMBOL-48baef1bda745e63` · **Umístění:** `Web-GlucoBite/.github/workflows/ci.yml:1`

```yaml
# ci.web2_job (own source configuration or explicit generated-lock group)
```

Popíše samostatný CIjob webu2 a jeho očekávané negativní produkční kontroly.

**Vstupy, výsledek, účinky a meze:** Workingdirweb2,Node24/cachezlocku,npmci/audit/test,náhledovýbuild,2produkčníexpectedfailurekroky,dryrunWranglernáhledu. Shellif přijme jakýkoli neúspěšný návrat obou negativních příkazů, neověřuje přesný důvod selhání; zelenýkrok sám není důkaz výhradně správné obsahovébrány. Produkčníkontrola nad hotovýmnáhledovýmdist a samostatný produkčníbuild jsou různé operace. Workflowzdrojpřečtený, skutečnýCI/build/deploy neprovedené.

**Současný kód** (revize webu `9a19500`, změna z 1. 12. 2026): Job má jen jeden negativní krok: produkční kontrola-dist nad výstupem náhledu musí selhat (noindex, robots se zákazem celého webu). Krok, který žádal neúspěch `npm run build:produkce`, je pryč. Za dry-runem náhledu je nový krok „Produkční sestavení web2 musí projít“ s `npm run build:produkce`. Podle komentáře zastaví pojistka `chybaD1` jen sestavení na Cloudflare, v CI jen varuje. Workflow se nespouštělo.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/.github/dependabot.yml`

<a id="symbol-837aad376adcee35"></a>
### `config.dependency_update_requests`

**ID:** `SYMBOL-837aad376adcee35` · **Umístění:** `Web-GlucoBite/.github/dependabot.yml:1`

```yaml
# config.dependency_update_requests (own source configuration or explicit generated-lock group)
```

Deklaruje pravidelný návrh aktualizací balíčků a připnutých akcí.

**Vstupy, výsledek, účinky a meze:** Verze 2konfigurace má npmroot a /web2weekly s limitem 5otevřenýchPRprokaždýzáznam,githubactionsrootweekly. Není automatická instalace, merge, zpřístupněnírepa nebo důkaz provedených kontrol. Tato dokumentace nezaložila automatizaci ani PR a plán nemění. Údržba skutečného účtu a existujícíPR vyžadují jiný doklad.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/web2/src/data/vydani.zastupne.json`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `d135ba9727d451bc0a4230c1f12b547f02191771ba2dbf9e2588c0bb886dcd46`, 55 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-938cf7ee0d9333bb"></a>
### `config.placeholder_releases`

**ID:** `SYMBOL-938cf7ee0d9333bb` · **Umístění:** `Web-GlucoBite/web2/src/data/vydani.zastupne.json:1`

```json
# config.placeholder_releases (own source configuration or explicit generated-lock group)
```

Poskytne výslovně vymyšlené vydání a kompatibilitu pro návrhové stránky.

**Vstupy, výsledek, účinky a meze:** Schema1,zastupnetrue,2ukázkovávydání a kompatibilitnístavyok/starsi/zavada/nevime. Smyšlená čísla verzí (tvar X.Y.Z) a budoucídata jsou příklad, ne skutečné vydání nebo příslib termínu. Původní 2formatpřípady jižprošly; dalšíruntimeTSdatovýmodul volí tento fallback za přesných podmínek a nevaliduje obecnýimportJSON. Tento soubor neprovádí aktualizaci ani migraci.

**Současný kód** (HEAD webu `8d61f7d`): Zástupný soubor má schéma 2: objekty `releases` (sestavy s polem `tag` `sestava-X.Y.Z`, `nazev` a pěti částmi server, dohled, aplikace, widget, ciferník) a `compatibility`. Čísla verzí 9.x jsou vymyšlená a soubor do produkce nesmí. Stavy kompatibility jsou tři (ok, starší, známá závada); stav nevíme v datech není. Na revizi webu `9a19500` se zástupná data nepoužijí ani v náhledu: se zapnutým přepínačem `NAVRH_NA_WWW` stránky bez převzaté sestavy ukazují prázdný stav. Soubor slouží jen pro vypnutý přepínač a testy.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).

## Modul `Web-GlucoBite/web2/src/data/zname-problemy.zastupne.json`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `832b62aad636fdfd48138a689b2abdacc92f4c1947882987a67568a2f74b14f2`, 33 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-54fbc1260894c124"></a>
### `config.placeholder_issues`

**ID:** `SYMBOL-54fbc1260894c124` · **Umístění:** `Web-GlucoBite/web2/src/data/zname-problemy.zastupne.json:1`

```json
# config.placeholder_issues (own source configuration or explicit generated-lock group)
```

Poskytne vymyšlené otevřené a opravené problémy pro návrhovou stránku.

**Vstupy, výsledek, účinky a meze:** Schema1,zastupnetrue,2ukázkovézáznamy s oblastí,stavem,koho/co/obcházkou,verzemi a aktualizováno. UkázkovéZPidentifikátory a tvrzení nejsou nálezy tohoto běhu nebo potvrzené vady aplikace. Původní 2format/allowlistpřípady jižprošly, znovuse nepřičítají. Skutečnéřazení,otevřenost a opravnéverze řeší datovýmodul;bezúpravyreálnéhovydání.

**Souvislosti:** [Worker](../../technika/web2-worker.md), [převzetí](../../technika/web2-vydani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-konfigurace-20261023).
