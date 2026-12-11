# Reference obsahové vrstvy a hledání webu2

[Reference](../README.md) · [Obsah a šablony](../../technika/web2-starlight.md) · [Čtenářský postup](../../uzivatel/web2-navody-a-hledani.md)

20 aktuálních významových karet. Změněné položky mají přezkum zdrojů 0.35.0; nezměněné části zachovávají vlastní datované důkazy. Pořadí anonymního callbacku samo není jeho identita. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/content.config.ts`

<a id="symbol-8b4e5e99ecea27af"></a>
### `load`

**ID:** `SYMBOL-8b4e5e99ecea27af` · **Umístění:** `Web-GlucoBite/web2/src/content.config.ts:12`

```typescript
async (kontext: Parameters<typeof zakladni.load>[0]) =>
```

Doplní základní načtení Starlightu o vyřazení nehotového obsahu v produkci.

**Vstupy, výsledek, účinky a meze:** Parametr kontext předá a awaituje zakladni.load. V náhledu pak končí beze změn; v produkci projde store.entries a smaže položku, jejíž data.stav není přesné hotovo. Vlastní kopie souboru, přepis dat či síť tu nejsou. Chyba základního loaderu se propaguje a filtr po ní neběží. Používá kolekce docs, nikoli přístupová kontrola Workeru. V testu byl základní loader explicitní paměťový nosič a wrapper původní, ne skutečný Starlight build.

**Současný kód** (revize webu `9a19500`, změna z 1. 12. 2026): V produkci smaže položku, kterou funkce `zverejnitelny` ze `src/zverejneni.mjs` nepustí. Se zapnutým přepínačem `NAVRH_NA_WWW` zůstanou stavy hotovo i navrh a vyřadí se jen pripravuji. Všech 66 souborů kolekce má na této revizi stav navrh, takže v produkci zůstanou všechny.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

<a id="symbol-92832eb7044cbe4d"></a>
### `main.collection`

**ID:** `SYMBOL-92832eb7044cbe4d` · **Umístění:** `Web-GlucoBite/web2/src/content.config.ts:1`

```typescript
main.collection(props / content fields / source mode)
```

Definuje kolekci dokumentačního obsahu a její vlastní povinná pole.

**Vstupy, výsledek, účinky a meze:** Logická jednotka konfigurace. Použije docsLoader s výše obaleným load a docsSchema rozšířené skutečným z.object. Vlastní extend vyžaduje ucel string, stav z pripravuji/navrh/hotovo a nejméně jednu brana z hned/pravnik/repo; verze a zkontrolovano jsou optional string. Nevyžaduje neprázdný ucel, formát data, podpis, konkrétního odborného kontrolora ani unikátnost bran. Původní extend prošlo skutečným instalovaným Zod/v4; základní docsSchema provider měl jen recorder a jeho celá validace se tím neověřila.

**Současný kód** (HEAD webu `10d4cd9a9`): Schéma má navíc volitelná boolean pole `textova_verze` (kopírování návodu jako text a soubor `.txt`), `zkusebni_provoz` (štítek návodu ve zkušebním provozu) a `ilustracni_snimky` (popisek ilustračních snímků).

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/layouts/Zaklad.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `9fa72230b9ab5cb304c14ada89fb23d6627b8438a599040fa7e25c5c53588880`, 72 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-95613f681bac4307"></a>
### `main.layout`

**ID:** `SYMBOL-95613f681bac4307` · **Umístění:** `Web-GlucoBite/web2/src/layouts/Zaklad.astro:1`

```typescript
main.layout(props / content fields / source mode)
```

Složí vlastní stránku webu s metadaty, stavem, přilepenou hlavičkou a obsahem.

**Vstupy, výsledek, účinky a meze:** Používá metadata stránky a režim sestavení pro stávající brány, SEO a označení návrhu. Proužek stavu vloží před `header.gb-prilepena`; uvnitř použije `Lista prouzek={false}`, aby se proužek neopakoval a mohl odrolovat nad hlavičkou. Následuje přeskočení na obsah, drobečky, průvodce, vlastní obsah a patička. CSS žádá sticky polohu. Schválení stránky či právní/klinická platnost se samotným vykreslením nevytváří; skutečné rozložení nebylo v tomto přezkumu otevřené v prohlížeči.

**Současný kód** (HEAD webu `8d61f7d`): Při zapnutém `POMOCNIK_ZAPNUTY` vkládá skript `/pomocnik.js`; v produkci mu předá veřejný klíč Turnstile. Mimo produkci vkládá i `/pripominky.js`. Komponenta `Navrh` a větev stavu návrh v layoutu nejsou.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/components/sl/Hlava.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `f5b047238a8656bbe87a9ee48ce8aef0f3c52d4e7daa8d1bbe60965f496fe6ee`, 19 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-6dfb09b1e015dd60"></a>
### `main.hlava`

**ID:** `SYMBOL-6dfb09b1e015dd60` · **Umístění:** `Web-GlucoBite/web2/src/components/sl/Hlava.astro:1`

```typescript
main.hlava(props / content fields / source mode)
```

Doplní standardní Starlight head o stav a režim projektu.

**Vstupy, výsledek, účinky a meze:** Přijímá nepřímo Astro.locals.starlightRoute.entry.data. Vloží Default Head, v náhledu noindex a vždy gb-stav/gb-brana z obsahu. Při produkci a pravdivém ANALYTIKA_TOKEN přidává beacon s veřejným tokenem. Samostatně neposuzuje pravost metadat ani odborné schválení. Vlastní wrapper byl posouzen ze zdroje; skutečný Default Head, CSP a měření se neprováděly.

**Současný kód** (HEAD webu `8d61f7d`): Při zapnutém `POMOCNIK_ZAPNUTY` vkládá skript `/pomocnik.js` zkušebního AI pomocníka; v produkci mu předá veřejný klíč Turnstile. Mimo produkci navíc vkládá skript `/pripominky.js` (připomínky k webu na pracovním webu).

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/components/sl/Hlavicka.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `f13404ffca6dc2404361ad3383b129c9f6dd06bdcce06a7a00f9959385f76bc6`, 6 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-1aade28935ab3bc7"></a>
### `main.hlavicka`

**ID:** `SYMBOL-1aade28935ab3bc7` · **Umístění:** `Web-GlucoBite/web2/src/components/sl/Hlavicka.astro:1`

```typescript
main.hlavicka(props / content fields / source mode)
```

Předá do společné lišty Starlight hledací komponentu.

**Vstupy, výsledek, účinky a meze:** Adapter vloží vlastní Lista a do slotu hledani standardní Search. Jiná navigační data nevlastní. Vlastní stránky mají místo tohoto slotu výchozí odkaz na /hledat. Původní Search provider ani jeho dialog nebyly během dokumentování spuštěné; doložená je vazba komponent.

**Současný kód** (HEAD webu `8d61f7d`): Hlavička vkládá jen `Lista` bez slotu: i v návodech je obyčejný odkaz Hledat na `/hledat`, okno vyhledávání Starlightu se sem nevkládá.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/components/sl/TitulekStranky.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `77e875ffcc05a22a70e1d189063daad22a7722f3c33f0e30950db37bd9511c9d`, 41 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-1275179f1caba2fc"></a>
### `main.titulek`

**ID:** `SYMBOL-1275179f1caba2fc` · **Umístění:** `Web-GlucoBite/web2/src/components/sl/TitulekStranky.astro:1`

```typescript
main.titulek(props / content fields / source mode)
```

Složí titulek Starlight stránky s navigací, verzí a příslušnými stavovými rámečky.

**Vstupy, výsledek, účinky a meze:** Z route.id odstraní koncové /index či kořenové index a přidá počáteční lomítko. D. entry.data předá dalším částem. /navody a /jak-se-pocita včetně potomků dostanou verzi/kontrolu a mailto Nahlásit chybu v návodu; jen potomkové výpočetní karty také pevný BezpecnostniRamecek. Vloží drobečky, průvodce vúzkémobalu a Default PageTitle; navrh vybere Navrh, pripravuji vybere Pripravuji. Klasifikace a cesta byly vykonané s původním frontmatterem; vlastní JSX ani Default komponenta nikoli. Datum nemění na datum tohoto kódového přezkumu.

**Současný kód** (HEAD webu `8d61f7d`): Přibyl štítek „Návod ve zkušebním provozu“ (`zkusebni_provoz`) a skrytá značka ilustračních snímků (`ilustracni_snimky`). U návodů s `textova_verze` nahrazuje odkaz Nahlásit chybu komponenta `KopirovatNavod`; odkaz má vzhled tlačítka. Drobečky dostávají i `Astro.locals.gbDrobecky`. Na `/navody` přidává `MapaCesty` a všude skripty zvětšení obrázků, kopírování bloků a průvodce výběrem serveru (`pruvodce-serverem.js`). Komponenta `Navrh` ani větev stavu návrh v ní nejsou.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/components/sl/Paticka.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `c6f83617e859e791fe954bf01d760fd8b7b23748d368d913ae016d146aa88b29`, 7 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-97b76fdae73b13aa"></a>
### `main.paticka`

**ID:** `SYMBOL-97b76fdae73b13aa` · **Umístění:** `Web-GlucoBite/web2/src/components/sl/Paticka.astro:1`

```typescript
main.paticka(props / content fields / source mode)
```

Doplní Starlight stránku o spodní krok a společnou patičku.

**Vstupy, výsledek, účinky a meze:** Z Astro.locals.starlightRoute.id odvodí cestu stejným odstraněním index jako titulek. Předá ji Pruvodce s pozice=dole a vObalu=false a vloží Paticka. Není to vlastní historie návštěv ani jiné pole navigačních odkazů. Wrapper má source-only posouzení, společná navigace vlastní dřívější důkazy.

**Současný kód** (HEAD webu `8d61f7d`): Vkládá jen spodní krok `Pruvodce`; patičku webu vkládá `sl/Ramec.astro` za celým rámcem stránky.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/components/sl/Tema.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `8105df5d7773e75dacc19dd986b94f2bd939d0363d310b3d0cd563b26dbf19ff`, 4 řádky (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-29ad3fbeff017d48"></a>
### `main.tema`

**ID:** `SYMBOL-29ad3fbeff017d48` · **Umístění:** `Web-GlucoBite/web2/src/components/sl/Tema.astro:1`

```typescript
main.tema(props / content fields / source mode)
```

Nahradí poskytovatele tématu odkazem na místní skript pro světlý vzhled.

**Vstupy, výsledek, účinky a meze:** Vlastní adapter nevkládá inline tělo, jen script src /tema.js. Neposkytuje nabídku automatického/tmavého režimu a nečte volbu uživatele. Skutečný záznam dataset.theme provádí samostatný public/tema.js, který byl vykonán v paměťovém dokumentu. Vykreslení tohoto Astro adaptéru nebylo provedeno.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/components/sl/Prazdne.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `dcbc6c1cbd1c57ef8cada95a3c27287dce0868d6edac23a3bbe3f6f3d1a7c259`, 3 řádky (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-19fbd186816cec42"></a>
### `main.prazdne`

**ID:** `SYMBOL-19fbd186816cec42` · **Umístění:** `Web-GlucoBite/web2/src/components/sl/Prazdne.astro:1`

```typescript
main.prazdne(props / content fields / source mode)
```

Záměrně nevykreslí obsah nahrazeného voliče tématu.

**Vstupy, výsledek, účinky a meze:** Prázdný vlastní adapter má pouze frontmatter komentář a žádnou vlastní funkci, stav či viditelný prvek. Konfigurace jej používá jako ThemeSelect, protože projekt má světlý vzhled. Samostatná logická karta dokládá účel potlačení komponenty; není to chybějící implementace nebo generovaná skrytá funkce.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/pages/hledat.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `c72c909e04b98d8f7de1fb1e640c33c281cd84f7e189ee192a9ba5894aa5745f`, 16 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-5c867ed2f5e8b18b"></a>
### `main.hledat`

**ID:** `SYMBOL-5c867ed2f5e8b18b` · **Umístění:** `Web-GlucoBite/web2/src/pages/hledat.astro:1`

```typescript
main.hledat(props / content fields / source mode)
```

Připraví samostatnou stránku pro místní Pagefind UI.

**Vstupy, výsledek, účinky a meze:** Z mapy vezme /hledat a předá ji vlastnímu layoutu s neindexovat. Vloží místní CSS, kontejner hledani s Pagefind ignore a noscript text o potřebě JavaScriptu, pak místní pagefind-ui.js a hledat.js. Sám neprovádí dotaz, nevytváří index a nezpracovává zdravotní data. Přítomnost těchto cest byla zkontrolovaná ve zdroji, skutečné doručení aktiv a výsledky vyhledávání nikoli.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/pages/[...cesta].astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `05cec5e0a8e7f8e730aec0c485f63c8b217689ee23e03f47c8ceddf30c7bcd2c`, 24 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-c00042153fb9297f"></a>
### `getStaticPaths`

**ID:** `SYMBOL-c00042153fb9297f` · **Umístění:** `Web-GlucoBite/web2/src/pages/[...cesta].astro:9`

```typescript
function getStaticPaths()
```

Připraví statické náhradní stránky pro dosud nepopsané vlastní cesty náhledu.

**Vstupy, výsledek, účinky a meze:** Bez vstupních argumentů v produkci vrací okamžitě[]. V náhledu vezme jen STRANKY bez starlight a se stavem pripravuji a mapuje je na params/props. Aktuální skutečná mapa nemá takovou položku, takže nyní vrací[]i v náhledu; větev se ověřila také na syntetické mapě. Volá ji Astro při sestavení, ne HTTP router při každém požadavku.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

<a id="symbol-fd0723ccc08336ed"></a>
### `getStaticPaths.callback#1`

**ID:** `SYMBOL-fd0723ccc08336ed` · **Umístění:** `Web-GlucoBite/web2/src/pages/[...cesta].astro:11`

```typescript
(s) =>
```

Vybere připravovanou vlastní stránku do catch-all generování.

**Vstupy, výsledek, účinky a meze:** Parametr s musí mít nepravdivé starlight a přesné stav=pripravuji. Událost WEB2-FALLBACK-SELECT-PREPARED. Návrhové/hotové a Starlight cesty se tím nezduplikují; vlastní existenci souboru callback neprověřuje.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

<a id="symbol-eeb88c2a57136703"></a>
### `getStaticPaths.callback#2`

**ID:** `SYMBOL-eeb88c2a57136703` · **Umístění:** `Web-GlucoBite/web2/src/pages/[...cesta].astro:11`

```typescript
(s) =>
```

Předá jednu náhradní cestu a její metadata do Astro.

**Vstupy, výsledek, účinky a meze:** Parametr s vrací params.cesta jako undefined pro kořen /, jinak bez prvního lomítka, a props.stranka jako tentýž objekt s. Událost WEB2-FALLBACK-CREATE-PATH umožní náhradnímu layoutu zobrazit titulek/účel/brány. Tělo komponenty pak vloží Pripravuji; skutečný render se v této zkoušce nespouštěl.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/public/hledat.js`

<a id="symbol-efdfac361466d779"></a>
### `callback#1`

**ID:** `SYMBOL-efdfac361466d779` · **Umístění:** `Web-GlucoBite/web2/public/hledat.js:2`

```javascript
() =>
```

Po dokončení načítání dokumentu vytvoří Pagefind UI, pokud je dostupná jeho knihovna.

**Vstupy, výsledek, účinky a meze:** Listener je registrovaný na DOMContentLoaded. Při chybějícím window.PagefindUI ihned return, vlastní chybovou zprávu nevloží. Jinak new PagefindUI cílí na #hledani, zapíná subresults, vypíná obrázky a předává český placeholder a zprávu pro nulový výsledek. Událost WEB2-SEARCH-DOM-READY neimplementuje vlastní síťový dotaz, sledování či indexování; to má knihovna a sestavení. Byl vykonán celý původní skript s RAMwindow a constructor recorderem, nikoli skutečný vyhledávač.

**Současný kód** (revize webu `acd4e90`, 1. 12. 2026): Soubor má 56 řádků a callback je na ř. 22 (poloha karty se nepřepinovala). Nad ním je pole `DOPORUCENI` s 16 trojicemi (výraz klíčových slov, adresa návodu, název). Pagefind UI dostane navíc texty počtu výsledků bez skloňování `Výsledky pro „[SEARCH_TERM]“: 1` a `Výsledky pro „[SEARCH_TERM]“: [COUNT]`. Callback pak před kontejner `#hledani` vloží skrytý blok `gb-hledat-doporuceni`. Při každém psaní do vyhledávacího pole vybere nejvýš tři první shody z `DOPORUCENI` a ukáže je jako odkazy pod nadpisem „Doporučené návody:“; při prázdném dotazu nebo bez shody blok skryje. Vlastní hledání Pagefind tím nemění. Nespouštělo se.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/public/tema.js`

<a id="symbol-6f921023c21b8dd8"></a>
### `main.theme_script`

**ID:** `SYMBOL-6f921023c21b8dd8` · **Umístění:** `Web-GlucoBite/web2/public/tema.js:1`

```javascript
main.theme_script(props / content fields / source mode)
```

Nastaví v dokumentu světlé téma podle pevné volby projektu.

**Vstupy, výsledek, účinky a meze:** Hlavní tělo bez vlastní funkce při vykonání zapíše document.documentElement.dataset.theme=light. Přepíše i předchozí hodnotu dark; nečte localStorage, operační preference ani účet. V testu se změnil jen paměťový objekt document, skutečný prohlížeč a jeho úložiště nebyly použité. Volá odkaz sl/Tema.astro.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/components/RamecekVerze.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `978869077a2e54057a657f0bff39c156ff4d7fa88e763751522dbf17fb36e530`, 9 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-620a7d76f28ecca6"></a>
### `main.ramecek_verze`

**ID:** `SYMBOL-620a7d76f28ecca6` · **Umístění:** `Web-GlucoBite/web2/src/components/RamecekVerze.astro:1`

```typescript
main.ramecek_verze(props / content fields / source mode)
```

Vypíše verzi platnosti a text kontroly návodu či karty.

**Vstupy, výsledek, účinky a meze:** Props verze a zkontrolovano jsou optional string; při undefined použije zatím žádné vydání a zatím ne. Předané hodnoty bez další validace vloží do data atributů i lidského textu. Prázdný řetězec není undefined a tímto defaultem se nenahradí. Význam odborné kontroly určuje zdrojový kontrakt, komponenta ji sama neprovede ani nezaručí formát data. Vložení atributu není důkaz skutečného přezkoumání obsahu. Frontmatter defaulty/forwarding byly vykonané, JSX nikoli.

**Současný kód** (HEAD webu `8d61f7d`): Rámeček vypisuje jen řádek Platí pro verze; text Zkontrolováno v něm není. Prop `zkontrolovano` dál přijímá a vkládá jen do atributu `data-zkontrolovano`.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/components/BezpecnostniRamecek.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `e228bc20edabb5acc8742b35896987f5f76cce3407189ebc51b15883faab44b1`, 9 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-0aa5fe96a77c54db"></a>
### `main.bezpecnostni_ramecek`

**ID:** `SYMBOL-0aa5fe96a77c54db` · **Umístění:** `Web-GlucoBite/web2/src/components/BezpecnostniRamecek.astro:1`

```typescript
main.bezpecnostni_ramecek(props / content fields / source mode)
```

Vloží pevný vysvětlující bezpečnostní blok na výpočetní kartu.

**Vstupy, výsledek, účinky a meze:** Statická komponenta bez props a vlastních funkcí má data-bezpecnost a rolenote. Zdrojový text odděluje vysvětlení výpočtu od doporučení a obsahuje výslovnou poznámku o konečném znění po kontrole. Titulková šablona jej přidává pro potomkové karty automaticky, nezávisle na těle Markdownu. Přítomnost tohoto textu ani atributu není jeho právní nebo klinické schválení. Text byl přečten, nikoli odborně potvrzen či vykreslen.

**Současný kód** (HEAD webu `8d61f7d`): Text uvádí, že GlucoBite je experimentální aplikace ve vývoji, kterou si čtenář sestavuje na vlastní odpovědnost, a že funkce nejsou klinicky ověřené. Při potížích odkazuje na lékaře, v nouzi na 155 (v EU 112). Poznámka o konečném znění po kontrole právníkem je pryč (komentář: 20. 11. 2026, web jako v den spuštění).

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/components/Pripravuji.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `75c3210b33e9ef451034633db4794fddec88706a856b704d8f0807079b5437e3`, 14 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-531153fc8b5f3360"></a>
### `callback#1`

**ID:** `SYMBOL-531153fc8b5f3360` · **Umístění:** `Web-GlucoBite/web2/src/components/Pripravuji.astro:10`

```typescript
(b) =>
```

Vypíše jeden lidský štítek brány připravovaného obsahu.

**Vstupy, výsledek, účinky a meze:** Z b z props.brana vytvoří span s třídou a data-brana a textem STITEK_BRANY[b]. Událost WEB2-PREPARED-RENDER-GATE není autorizační kontrola. Okolí vypisuje účel a stavový blok pripravuji; callback je source-only JSX a nebyl skutečně vykreslen.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/components/Navrh.astro`

**Dokumentovaný stav:** na revizi webu `8d61f7d` (25. 11. 2026) soubor není, odebral ho commit `38be5d8`. Karty jsou vyřazené jednotky s poslední polohou na revizi `10d4cd9a9`.

<a id="symbol-b4a5d7ad198a3715"></a>
### `main.navrh` (vyřazená jednotka)

**ID:** `SYMBOL-b4a5d7ad198a3715` · **Poslední poloha:** `Web-GlucoBite/web2/src/components/Navrh.astro:1` (revize webu `10d4cd9a9`) · **Jméno:** `main.navrh`

Komponentu commit `38be5d8` (18. 11. 2026, web 0.116.0) odebral i s pruhem Návrh textu; layout a titulková šablona ji nevkládají. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Loader, rámečky a meze](../../technika/web2-starlight.md), [návody a hledání](../../uzivatel/web2-navody-a-hledani.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-starlight-20261023).

## Modul `Web-GlucoBite/web2/src/content/docs/pro-vyvojare/index.md`

**Dokumentovaný stav:** poloha a otisk karty podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `e3698e01152473dce1e1fa96986114d065191df2584a1fe69fdc5cdcc9207e59`, 132 řádků (dávka U-27a; dřív revize `10d4cd9a9`).

<a id="symbol-8962245a85197aba"></a>
### `main.dev_intro`

**ID:** `SYMBOL-8962245a85197aba` · **Umístění:** `Web-GlucoBite/web2/src/content/docs/pro-vyvojare/index.md:1`

```markdown
main.dev_intro(props / content fields / source mode)
```

Poskytne návrhový vstup vývojáři do architektury a chráněných oblastí.

**Vstupy, výsledek, účinky a meze:** Vlastní Markdown nemá běhovou funkci: Starlight jej načte podle obsahových bran. Odkazy na obecné vysvětlení vedou na /co-to-je; odkaz na zrušenou /je-to-pro-me v textu už není. Text nepovoluje zásahy do výpočtů/produkce a nepotvrzuje vyhotovení veřejných kontraktů.

**Současný kód** (HEAD webu `8d61f7d`): Stránka uvádí, že kód je veřejně na GitHubu ve dvou repozitářích (`glucobite/glucobite` a `glucobite/glucobite-garmin`, bez štítku o zveřejnění). Následuje tabulka částí se složkami včetně dohledového centra a instalace serveru, tabulka toků dat s rozdělením odpovědnosti a licence: kód AGPL-3.0-or-later, hodinky GPL-3.0-or-later, návody a snímky CC BY-SA 4.0, popisy rozhraní CC0 1.0 a technická dokumentace CC BY-SA 4.0 (od revize webu `c17d616`, 8. 12. 2026; dříve CC BY 4.0), bez poznámky o advokátovi. Dál je kde si projekt vyzkoušet se syntetickými daty, chráněné oblasti a přispívání: `CONTRIBUTING.md`, Discussions, podpis DCO bez CLA, autor člověk, pravidla `AGENTS.md` a automatické testy. Bezpečnostní chybu stránka odkazuje na `/pomoc`. Na revizi `10d4cd9a9` měla stránka u repozitářů štítek o zveřejnění a licence čekaly na potvrzení advokátem.

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).
