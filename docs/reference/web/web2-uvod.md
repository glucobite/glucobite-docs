# Reference úvodu, galerie a klientských skriptů webu 2

[Reference](../README.md) · [Technický kontext](../../technika/web2-uvod.md) · [Úvod a odběr pro čtenáře](../../uzivatel/web2-uvod-a-odber.md)

37 aktuálních významových karet. Dotčené položky zahrnují zdrojový obsah 0.38.0 nyní doložený také uloženým commitem; další změny závislostí a místního CI jsou uložené v navazujícím commitu a mají samostatný rozsah. Ostatní části zachovávají vlastní datované důkazy. Uložení commitu nepotvrzuje nasazení. Pořadí anonymního callbacku samo není jeho identita. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/scripts/odber.js`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `0411ed6bc350056cdff4afe83284524d68339c405180582a979b9c359a780918`, 104 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-1ece3c31e2c85929"></a>
### `ukaz`

**ID:** `SYMBOL-1ece3c31e2c85929` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odber.js:28`

```javascript
(druh, text) =>
```

Zviditelní stavový odstavec, nastaví druh a bezpečně vloží text přes textContent. Chybě dá role=alert, ostatním role=status.

**Vstupy, výsledek, účinky a meze:** Mění DOM, nevkládá HTML a nic neodesílá. Předpokládá existenci prvku odber-stav při nalezeném formuláři. Společné zobrazení klientské validace, výsledku API a neúspěchu ochrany; ověřeno náhradním DOM. Událost WEB 2-CLIENT-SHOW-STATE. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-081da544f4c1dbdf"></a>
### `pripravTurnstile`

**ID:** `SYMBOL-081da544f4c1dbdf` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odber.js:37`

```javascript
() =>
```

Čeká na window.turnstile, nejvýše 75 odložených opakování po 200 ms; po vyčerpání zobrazí chybu. Při dostupnosti vykreslí český světlý widget, compact při šířce pod 300 px, jinak normal.

**Vstupy, výsledek, účinky a meze:** Ukládá vrácené ID widgetu a připojí tři tokenové callbacky. Timer není tvrdou patnáctisekundovou zárukou v neaktivní kartě. Chybu render zde nechytá. Spouští se jednou po nalezení formuláře, poté se může sama naplánovat. Tlačítko se povoluje odděleně od získání platného tokenu. Událost WEB 2-CLIENT-PREPARE-TURNSTILE. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-9530f2c1c144c524"></a>
### `pripravTurnstile.callback`

**ID:** `SYMBOL-9530f2c1c144c524` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odber.js:50`

```javascript
(t) =>
```

Uloží ověřovací token předaný Turnstile do místní proměnné.

**Vstupy, výsledek, účinky a meze:** Nemění DOM ani server; token je dočasný a přijme ho až pozdější submit. Callback render, další platnost kontroluje serverová siteverify. Událost WEB 2-CLIENT-TOKEN-READY. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-8e488a83f3212793"></a>
### `pripravTurnstile.expired-callback`

**ID:** `SYMBOL-8e488a83f3212793` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odber.js:51`

```javascript
() =>
```

Vyprázdní místní token při oznámeném vypršení.

**Vstupy, výsledek, účinky a meze:** Neodesílá požadavek a neoznačí předchozí přihlášení za zrušené. Následující submit bez nového tokenu skončí místní hláškou ověření. Událost WEB 2-CLIENT-TOKEN-EXPIRED. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-8b4337c2d9b0b2db"></a>
### `pripravTurnstile.error-callback`

**ID:** `SYMBOL-8b4337c2d9b0b2db` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odber.js:52`

```javascript
() =>
```

Vyprázdní token při chybě Turnstile.

**Vstupy, výsledek, účinky a meze:** Samotný callback neukazuje vlastní větu ani neopakuje síťové odeslání. Submit následně rozpozná chybějící token; vlastní render a časové čekání jsou popsány zvlášť. Událost WEB 2-CLIENT-TOKEN-ERROR. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-c29f8f2d84abe599"></a>
### `callback#1`

**ID:** `SYMBOL-c29f8f2d84abe599` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odber.js:63`

```javascript
async (udalost) =>
```

Obsluha submit zabrání nativnímu odeslání, prověří neprázdný e-mail a checkValidity, souhlas on a token. Zablokuje tlačítko a pošle JSON na /api/odber s credentials same-origin. HTTP 202 zobrazí podmíněné přijetí a resetuje formulář; ostatní odpovědi mapuje podle kod.

**Vstupy, výsledek, účinky a meze:** Po 20 s signal přeruší fetch/čtení těla. Výjimka znamená nejistý výsledek. Finally vždy ruší timer, povolí tlačítko, obnoví popisek, smaže token a resetuje existující widget včetně ID 0. Bez automatického opakování; dokončení klienta neprokazuje stav Brevo. Událost formuláře odber; připojení handleru a HTML POST chrání před únikem e-mailu přes GET. Podrobné syntetické scénáře používají náhradní DOM a fetch. Událost WEB 2-CLIENT-SUBMIT. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Současný kód** (HEAD webu `8d61f7d`): Po skončení odeslání vrací tlačítku popisek Odebírat novinky; ostatní logika obsluhy se nezměnila.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-22d97d1da4364dee"></a>
### `callback#1.callback#1`

**ID:** `SYMBOL-22d97d1da4364dee` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odber.js:77`

```javascript
() =>
```

Po 20 s čekání zavolá abort ovladače konkrétního odeslání.

**Vstupy, výsledek, účinky a meze:** Jde o požadavek přerušení v prohlížeči; již přijatý provider request může dál doběhnout. Callback setTimeout uvnitř submit; jeho důsledek klient popisuje jako nejistý. Událost WEB 2-CLIENT-ABORT-WAIT. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-562d2a980c4e3d13"></a>
### `callback#1.callback#2`

**ID:** `SYMBOL-562d2a980c4e3d13` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odber.js:90`

```javascript
() => (
```

Při nečitelném JSON neúspěšné HTTP odpovědi vrátí prázdný objekt.

**Vstupy, výsledek, účinky a meze:** Ztrácí konkrétní kod, takže se zobrazí obecná chyba místo výjimky parsování. Promise.catch uvnitř neúspěšné HTTP větve submit; síťové selhání má vlastní catch. Událost WEB 2-CLIENT-BAD-ERROR-JSON. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/scripts/odhaleni.js`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `515fcd775474e315f4a11f67c8356fcafc281fba228313d8ee7d0106557964ee`, 21 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-5a1a2e57a0d5229c"></a>
### `callback#1`

**ID:** `SYMBOL-5a1a2e57a0d5229c` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odhaleni.js:7`

```javascript
(prvek) =>
```

Vybere jen prvky data-odhalit, jejichž horní okraj je při spuštění pod výškou okna.

**Vstupy, výsledek, účinky a meze:** Čte geometrii DOM, bez skrytí prvků nad nebo na hranici okna. Hranice je striktní >. Filtr úvodního seznamu v režimu bez reduced motion a s dostupným observerem. Událost WEB 2-CLIENT-FILTER-BELOW-VIEW. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-f7794c3d8b48e538"></a>
### `ukaz`

**ID:** `SYMBOL-f7794c3d8b48e538` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odhaleni.js:8`

```javascript
(prvek) =>
```

Přidá třídě prvku stav videt.

**Vstupy, výsledek, účinky a meze:** Mění CSS třídy, bez načítání dat. Opakované přidání stejné třídy je neškodné. Sdílený helper observeru a záložního časovače; CSS vrátí opacity 1 a zruší posun. Událost WEB 2-CLIENT-SHOW. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-03efb22c273156ed"></a>
### `callback#2`

**ID:** `SYMBOL-03efb22c273156ed` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odhaleni.js:9`

```javascript
(polozky) =>
```

Pro oznámené položky observeru přeskočí neprotínající; ostatní zobrazí a přestane je sledovat.

**Vstupy, výsledek, účinky a meze:** Jednorázové zobrazení, bez opětovného skrytí při odchodu. Observer má threshold 0.05 a spodní rootMargin−6%. Callback IntersectionObserver; záložní dvousekundový průchod zpřístupní i zbytek. Událost WEB 2-CLIENT-OBSERVE-INTERSECTION. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-cbeaa455f2de1a24"></a>
### `callback#3`

**ID:** `SYMBOL-cbeaa455f2de1a24` · **Umístění:** `Web-GlucoBite/web2/src/scripts/odhaleni.js:20`

```javascript
() =>
```

Po 2000 ms zobrazí všechny původně odložené prvky a odpojí observer.

**Vstupy, výsledek, účinky a meze:** Nezaručuje přesné 2 s v pozastavené kartě. Neprovádí síť; reduced-motion větev žádný tento timer nevytváří. Pojistka proti ztracenému obsahu; bez JavaScriptu či observeru jsou prvky výchozím CSS viditelné. Událost WEB 2-CLIENT-SHOW-FALLBACK. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/scripts/galerie.js`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `1a009fb8e53e40b75223c52e27a6f2eb32e5640ac1e632214a1510e2ff683a9e`, 59 řádků (dávka U-26b; dřív revize `10d4cd9a9`). Na revizi `acd4e90` (1. 12. 2026) má soubor 76 řádků. Dosavadní kód je beze změny a na konec přibyla smyčka: před každý pás `.galerie` vloží ovládání se dvěma tlačítky ‹ a › (přístupné názvy „Předchozí ukázky“ a „Další ukázky“). Klepnutí plynule posune pás o 65 % jeho šířky. Šipky jsou viditelné jen do 760 px (`zivy.css`). Callback tlačítka vlastní kartu nemá.

<a id="symbol-60c8cf8143f4e94a"></a>
### `callback#1`

**ID:** `SYMBOL-60c8cf8143f4e94a` · **Umístění:** `Web-GlucoBite/web2/src/scripts/galerie.js:56`

```javascript
() =>
```

Po klepnutí na prvek data-dialog otevře přidružený dialog metodou showModal.

**Vstupy, výsledek, účinky a meze:** Mění modální stav prohlížeče. Registrace se přeskočí, když dialog nebo showModal chybí; handler již další výjimky nechytá. V tomto webu používá galerie obrázků. Syntetický DOM ověřuje zavolání; skutečný focus/Escape vyžaduje prohlížeč. Událost WEB 2-CLIENT-OPEN-DIALOG. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Současný kód** (HEAD webu `8d61f7d`): Callback na ř. 56 volá pomocnou funkci `otevri(dialog)`; ta po otevření přidá dialogu šipky na sousední snímky, klávesy a posun prstem.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-56a111f6f2530afc"></a>
### `callback#2`

**ID:** `SYMBOL-56a111f6f2530afc` · **Umístění:** `Web-GlucoBite/web2/src/scripts/galerie.js:57`

```javascript
() =>
```

Tlačítko .galerie-zavrit zavře přidružený dialog metodou close.

**Vstupy, výsledek, účinky a meze:** Pouze UI; posluchač se přidá jen při nalezení křížku. Obsluha tlačítek galerie; textová vysvětlení webu 2 používají vlastní details. Událost WEB 2-CLIENT-CLOSE-BUTTON. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-15bd08f67128dd04"></a>
### `callback#3`

**ID:** `SYMBOL-15bd08f67128dd04` · **Umístění:** `Web-GlucoBite/web2/src/scripts/galerie.js:58`

```javascript
(udalost) =>
```

Po klepnutí zavře dialog pouze tehdy, když event.target je přímo dialog.

**Vstupy, výsledek, účinky a meze:** Klik na obrázek či vnitřní obsah nezavírá. Escape není vlastní obsluha tohoto kódu, jde o nativní vlastnost prohlížeče. Posluchač click na dialogu; ověřena shoda a neshoda cíle v izolovaném DOM. Událost WEB 2-CLIENT-CLOSE-BACKDROP. Dosavadní vykonání kopírovaného modulu je doloženo přesnou bajtovou shodou všech zdrojů s dřívějším RAM protokolem; případy se znovu nepřičítají, nové prohlížečové zapojení není tímto potvrzené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/components/zivy/Galerie.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `f569e4280c3194acce7d396d22d9eceb16c82252859180974cc828c320e8386b`, 122 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-522458bff095bd9f"></a>
### `najdi`

**ID:** `SYMBOL-522458bff095bd9f` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Galerie.astro:18`

```typescript
(nazev: string) =>
```

Najde první globovaný obrázek podle přesného názvu souboru bez poslední přípony.

**Vstupy, výsledek, účinky a meze:** Vstup nazev je ID ukázky. Object.entries prochází eager glob; každý kandidát rozdělí lomítkem, vezme poslední část a odstraní poslední příponu. Vrátí default první shody nebo undefined. Neupřednostní png/jpg/webp a neověří ImageMetadata; při více příponách rozhoduje pořadí objektu. Volají mapování šesti obecných a tří jídelních ukázek. Původní helper vykonaný se syntetickými metadaty, žádné skutečné obrazové soubory nečtené.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-9821bf0f4aeca500"></a>
### `najdi.callback#1`

**ID:** `SYMBOL-9821bf0f4aeca500` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Galerie.astro:19`

```typescript
([cesta]) =>
```

Porovná jméno kandidátního obrázku s požadovaným ID.

**Vstupy, výsledek, účinky a meze:** Z dvojice [cesta] použije jen klíč. Vrací poslední segment bez přípony===nazev, s přesnou velikostí písmen. Událost WEB 2-GALLERY-FIND-BASENAME. První shodu vybírá find; callback nic nesortuje ani nenačítá. Vykonaný spolu s původním helperem nad paměťovým globem.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-1745d39462645c40"></a>
### `callback#1`

**ID:** `SYMBOL-1745d39462645c40` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Galerie.astro:37`

```typescript
(u) =>
```

Doplní definici šesti obecných ukázek o vyhledaný obrázek.

**Vstupy, výsledek, účinky a meze:** Vstup u je statický objekt id/nazev/popisu a případně typ. Vrátí nový objekt {...u,obrazek:najdi(u.id)}; původní definici nemění. Událost WEB 2-GALLERY-GENERAL-ATTACH-IMAGE. Chybějící obrázek zůstane undefined do následujícího filtru. Vykonáno se syntetickým globem, ne se skutečnými zdravotními snímky.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-5f6a4ef13594919b"></a>
### `callback#2`

**ID:** `SYMBOL-5f6a4ef13594919b` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Galerie.astro:37`

```typescript
(u) =>
```

Vynechá obecných ukázky bez pravdivého obrázku.

**Vstupy, výsledek, účinky a meze:** Vstup u z předchozí map vrací u.obrazek jako pravdivostní predikát. Událost WEB 2-GALLERY-GENERAL-FILTER-IMAGE. Zachová pořadí dostupných záznamů; neprověřuje dekódovatelnost, obsah nebo souhlas se zveřejněním. Vykonáno s původním frontmatterem a syntetickými metadaty.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-8198ac9d426670b0"></a>
### `callback#3`

**ID:** `SYMBOL-8198ac9d426670b0` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Galerie.astro:55`

```typescript
(u) =>
```

Doplní definici tří jídelních ukázek o vyhledaný obrázek.

**Vstupy, výsledek, účinky a meze:** Vstup u je statický objekt id/nazev/popisu a případně typ. Vrátí nový objekt {...u,obrazek:najdi(u.id)}; původní definici nemění. Událost WEB 2-GALLERY-MEAL-ATTACH-IMAGE. Chybějící obrázek zůstane undefined do následujícího filtru. Vykonáno se syntetickým globem, ne se skutečnými zdravotními snímky.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-67ca28d6174cc077"></a>
### `callback#4`

**ID:** `SYMBOL-67ca28d6174cc077` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Galerie.astro:55`

```typescript
(u) =>
```

Vynechá jídelních ukázky bez pravdivého obrázku.

**Vstupy, výsledek, účinky a meze:** Vstup u z předchozí map vrací u.obrazek jako pravdivostní predikát. Událost WEB 2-GALLERY-MEAL-FILTER-IMAGE. Zachová pořadí dostupných záznamů; neprověřuje dekódovatelnost, obsah nebo souhlas se zveřejněním. Vykonáno s původním frontmatterem a syntetickými metadaty.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-cb8f7058666c9550"></a>
### `callback#5`

**ID:** `SYMBOL-cb8f7058666c9550` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Galerie.astro:72`

```typescript
(u) =>
```

Složí jednu jídelní ukázku, náhled a nativní zvětšovací dialog.

**Vstupy, výsledek, účinky a meze:** Parametr u ze souvislosti určí popis a ID dlg-u.id pro tlačítko i dialog. Image dostane syntakticky nastavené šířky náhledu a zvětšení; druhý obraz má lazy loading. Událost WEB 2-GALLERY-RENDER-MEAL. Kliknutí řeší externí vlastní galerie.js, nikoli tento callback. Obal vyžaduje neprázdné ukazky a pak cast!=ukazky a neprázdné souvislosti; pouze jídelní obrázky bez obecných se proto nevykreslí. JSX/Image se nevykonávaly, podmínky jsou zdrojový důkaz.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-36475f18c52d4305"></a>
### `callback#6`

**ID:** `SYMBOL-36475f18c52d4305` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Galerie.astro:104`

```typescript
(u) =>
```

Složí jednu obecnou ukázku aplikace s popisem a dialogem.

**Vstupy, výsledek, účinky a meze:** Parametr u z ukazky používá typ pro CSS a id pro dlg-u.id. Obsahuje náhledové tlačítko, caption, zavírací křížek a zvětšený Image. Událost WEB 2-GALLERY-RENDER-GENERAL. Větev se vkládá jen pokud cast!=souvislosti, details je otevřený při !sbalit. Při cast=souvislosti zůstává vnější aria-labelledby=ukazky-h, ale tento nadpis je uvnitř vyloučené větve; jde o podmíněný zdrojový nález, ne prohlížečový test. JSX zdrojově, bez skutečných obrázků.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/components/zivy/Podcast.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `58d420c28d4e175c42bcd1e75ce8854dd1c6e32fa8df3735194ea255c22ed47e`, 48 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-c48b0f6c1f664dbf"></a>
### `callback#1`

**ID:** `SYMBOL-c48b0f6c1f664dbf` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Podcast.astro:32`

```typescript
(_, i) =>
```

Vytvoří jeden dekorativní sloupek podcastové vlny.

**Vstupy, výsledek, účinky a meze:** Array.from vytváří 28 položek; první argument je nepoužitý, i vrací span s třídou v(i%7). Událost WEB 2-PODCAST-WAVE. Celý dekorativní obal má aria-hidden. Nenačítá zvuk, video ani statistiky a není přehrávačem. Celá sekce je podmíněna PODCAST_URL; případná fotka a videoodkaz mají vlastní podmínky. Jen zdrojové JSX, bez přehrání nebo ověření vnější URL.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/components/zivy/Vyvoj.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `b53b35c67849bb1756c8a26f48bc46b9e252438e31fe5c4e0c8c84f04d087d9b`, 104 řádků (dávka U-26b; dřív revize `10d4cd9a9`). Na revizi webu `9a19500` má soubor dál 104 řádků a řádky tří callbacků (45, 53 a 62) se nezměnily. Změnil se seznam v rozbalovacím oddílu „Jak to šlo“ (commit `ed23aa4`): třída `casova-osa`, deset měsíců s rokem v prvcích `time` (Březen 2026 až Prosinec 2026) a poslední položka s třídou `osa-ted` místo dřívějšího „Den spuštění“.

<a id="symbol-4ecd643ce3f707ec"></a>
### `callback#1`

**ID:** `SYMBOL-4ecd643ce3f707ec` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Vyvoj.astro:45`

```typescript
(r) =>
```

Vypíše jednu pevně popsanou roli při vývoji.

**Vstupy, výsledek, účinky a meze:** Parametr r z role vkládá ikonu, kdo a co. Událost WEB 2-PROJECT-ROLE. Jde o redakční popis AI/autora/testů, nikoli běžící pracovní proces či odbornou validaci. JSX jen zdrojově přezkoumané; čísla se nepřebírají do součtu nových ověření dokumentace.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-d8d6a53e0651da87"></a>
### `callback#2`

**ID:** `SYMBOL-d8d6a53e0651da87` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Vyvoj.astro:53`

```typescript
(c) =>
```

Vypíše jeden historický údaj v desktopové sadě čísel.

**Vstupy, výsledek, účinky a meze:** Parametr c z cisla vloží hodnota/popisu. Událost WEB 2-PROJECT-NUMBER-DESKTOP. Hodnoty jsou pevný text s poznámkou k 16.říjnu; callback nečte Git, testovací registry ani aktuální běh. JSX jen zdrojově přezkoumané; čísla se nepřebírají do součtu nových ověření dokumentace.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

<a id="symbol-0ce31ce796de64f5"></a>
### `callback#3`

**ID:** `SYMBOL-0ce31ce796de64f5` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Vyvoj.astro:62`

```typescript
(c) =>
```

Vypíše stejný historický údaj v rozbalovací sadě pro užší zobrazení.

**Vstupy, výsledek, účinky a meze:** Parametr c z téhož cisla vytváří shodnou textovou položku jako desktop. Událost WEB 2-PROJECT-NUMBER-MOBILE. Dvojí šablona neznamená další testy nebo další měření; skutečný CSS breakpoint a rozbalení se v této sadě nevykonaly. JSX jen zdrojově přezkoumané; čísla se nepřebírají do součtu nových ověření dokumentace.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/components/Vydani.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `a9d6d2b2901ff0fb73e1a0d7328552f6f73c4f219ad83c5601d9b33bb712a3d6`, 10 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-81e8b9df7a95094d"></a>
### `callback#1`

**ID:** `SYMBOL-81e8b9df7a95094d` · **Umístění:** `Web-GlucoBite/web2/src/components/Vydani.astro:8`

```typescript
(s) =>
```

Převede štítek posledního vydání na čtenářský popisek.

**Vstupy, výsledek, účinky a meze:** Parametr s z POSLEDNI.stitky vrací STITKY[s], následné join spojí čárkou. Událost WEB 2-RELEASE-SUMMARY-LABEL. Nemá fallback pro neznámý klíč ani validátor verze; POSLEDNI dodává již popsaný datový modul jako první položku vstupního seznamu, nikoli nezávisle nalezenou nejnovější verzi. Komponenta označuje ZASTUPNE a při absenci POSLEDNI vypíše zatím žádné vydání. Jen zdrojový JSX. V nynějších prohlédnutých vlastních šablonách nebyl nalezen import nebo vložení této komponenty; jde o připravený dosud nezapojený souhrn, nikoli doloženě viditelný banner.

**Současný kód** (HEAD webu `8d61f7d`): Řádek s callbackem je jen jinak odsazený; výraz `STITKY[s]` se spojením čárkou se nezměnil. Komponentu na HEAD nevkládá žádná stránka (importy `Vydani` na stránkách jsou datový modul `data/vydani`). Na revizi webu `9a19500` má komponenta 13 řádků a celý blok obaluje podmínka `POSLEDNI`: dokud nevyšla žádná sestava, nevykreslí nic. Ani na této revizi ji žádná stránka nevkládá.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/pages/index.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `009eaab469bc5ef927363ce6a4d15c0900f16fbcb251f715aeec1cbcae2673b0`, 181 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-216aff3f7df40379"></a>
### `main.home`

**ID:** `SYMBOL-216aff3f7df40379` · **Umístění:** `Web-GlucoBite/web2/src/pages/index.astro:1`

```text
main.home (own data/markup logical unit)
```

Složí úvod návrhového webu a nabídne čtenáři další cestu podle jeho situace.

**Vstupy, výsledek, účinky, volající a meze:** Na revizi `10d4cd9a9`: Hero odkazuje na vlastní #je-to-pro-me, nikoli pryč na rozhodovací stránku. Následuje místní odpověď, krátký příběh, galerie souvislostí, šest stručných schopností, cesta/cena a dva čtenářské vstupy uvnitř téže Sekce cesta. Dřívější duplicitní dvojice tlačítek pod milníky je odstraněná; jediné dveře směřují /je-to-pro-me a /pouzivam, další role mají vlastní odkazy. Text částečné podpory výslovně rozlišuje pumpu a DM 2 bez inzulínu. Konec zachovává odběr/otázky a dosavadní mode-dependent odkaz; produkční bránu a datový katalog tato úprava nemění. Strukturu ověřuje AST, ne nový SSR nebo mobilní průchod.

**Současný kód** (HEAD webu `8d61f7d`): Úvod je od 18. 11. 2026 přestavěný: hero s odkazy na `/co-to-je`, `/co-umi` a video a se třemi štítky stavu (aplikace ve vývoji, zdrojový kód zdarma, sestavení na vlastní odpovědnost), galerie souvislostí, Je to pro vás? ve 30 vteřinách (hodí se, nehodí se, částečně, co to není), video `VideoDen` vedle šesti karet, ukázky, Cesta a cena (`Milniky` s `kratce`, odkaz na licenci), krátký příběh, Chcete pomoct s vývojem (darování dat `/ai-modely#darovani`) a Novinky e-mailem. Věta, že kód zatím není veřejný, v kódu stránky není. Na revizi webu `59ddbad` (1. 12. 2026, commity `aaa837e` a `59ddbad`) má stránka 183 řádků a na konci načítá skript `/stare-kotvy.js`. Ten převádí 13 kotev úvodní stránky dosavadního webu na nová místa, například `#otazky` na `/pomoc#otazky`, `#napady` na `/o-projektu#napady`, `#vyvoj-projektu` na `/o-projektu#vyvoj` a `#narovinu` na `/#je-to-pro-vas`. Přesměruje jen tehdy, když prvek s takovým id na stránce není.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).


## Modul `Web-GlucoBite/web2/src/pages/o-projektu.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `af2a2f46198faad0482dd97a7cae38cf56bfae362b4153de0c7702970165df3d`, 51 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-5036f155e660cb2d"></a>
### `main.project`

**ID:** `SYMBOL-5036f155e660cb2d` · **Umístění:** `Web-GlucoBite/web2/src/pages/o-projektu.astro:1`

```typescript
main.project (own data/markup logical unit)
```

Složí příběh, vývoj, budoucí témata, spolupráci a právní poznámky.

**Vstupy, výsledek, účinky a meze:** Najdi(/o-projektu) dává navrh; VKostce propojí sedm místních kapitol. Vkládá plný Pribeh, Vyvoj, Napady, Podcast, CoJeNoveho, Pomoct a licenční část. Lokální tři stavové karty se sem už nevkládají; na revizi `10d4cd9a9` je měla Je to pro mě, na revizi `8d61f7d` je nevkládá žádná stránka. Na revizi webu `10d4cd9a9` ukázala neprázdná LICENCE licenci se štítkem o čekání na právníka a odkazy na repozitáře se štítkem o budoucím zveřejnění; prázdná by ukázala data-zastupne. Záznam známky se nedotazuje. Stránka je mimo hlavní pětici menu; nepřevádí plán rodinné verze na hotový přístup.

**Současný kód** (HEAD webu `8d61f7d`): Stránka nemá V kostce ani `CoJeNoveho`; začíná ilustrací autora a příběhem. Oddíl Licence vypíše `LICENCE` a odkazy na repozitáře `glucobite` a `glucobite-garmin` bez štítků o budoucím zveřejnění a o čekání na právníka. Na revizi webu `9a19500` má zástupná větev pro prázdnou `LICENCE` text „viz repozitáře na GitHubu.“; `LICENCE` je vyplněná, takže se nevykresluje. Kontakt k názvu je `lukas@glucobite.app`.

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/components/zivy/Telefon.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `14b4ffbed7cdfbe41a4aa0cb2077cf1b588f5dd3c1cfc9586583345da619756c`, 60 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-a1f59d60bda7d8db"></a>
### `main.phone_preview`

**ID:** `SYMBOL-a1f59d60bda7d8db` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Telefon.astro:1`

```typescript
main.phone_preview (own data/markup logical unit)
```

Vybere úvodní obraz nebo pevný ilustrační náhled telefonu.

**Vstupy, výsledek, účinky a meze:** Eager glob cíleného hlavni vezme Object.values()[0]?.default. Při absenci je šablona pevná ilustrace se zástupnými čísly a popiskem; při přítomnosti Image se skutečným popiskem. Žádný preferovaný formát, kontrola souhlasu nebo anonymizace se zde neprovádí. Frontmatter s prázdným/syntetickým globem vykonaný, skutečný obrázek nečtený, Image/CSS/render neprovedené. Doplnění z úplného přezkumu CSS: global při max 600 px skrývá telefon-popis v hero; označení ilustrace/skutečného snímku proto není v této podmínce viditelné. Jen zdrojové propojení, nikoli browserová reprodukce.

**Současný kód** (HEAD webu `8d61f7d`): Vedle telefonu ukazuje až tři snímky hodinek (ciferník, widget, rychlý náhled), když jsou v `src/assets/snimky/hodinky*`. Popisek je Snímky z aplikace v telefonu a z hodinek, nebo Snímek z aplikace v telefonu; ilustrační varianta zůstává.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/components/zivy/OdberFormular.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `bfd6634b2f25c4804ea06ec92239d9affc178cb60ea37a74c58609bfb1db9fce`, 59 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-15e4d8f20599c1c2"></a>
### `main.signup_form`

**ID:** `SYMBOL-15e4d8f20599c1c2` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/OdberFormular.astro:1`

```typescript
main.signup_form (own data/markup logical unit)
```

Rozhodne při sestavení, zda má místo odkazu zobrazit formulář odběru.

**Vstupy, výsledek, účinky a meze:** Přesný PUBLIC_SIGNUP_ENABLED=true/false přepíše ODBER_ZAPNUTY, jiný text používá základ. Public klíč bere z neprázdného env nebo TURNSTILE_SITE_KEY; aktivní je zapnuto&&length>0, nikoli validita u poskytovatele. Aktivní HTML má pevný POST/api/odber, novalidate, emailmax 254, honeypot, souhlas, kontejner ochrany a výchozí disabled tlačítko. Vlastní skript teprve připojí obsluhu, ostatní větev nabízí kontakt. Frontmatter vykonaný pouze v RAM; žádný přepínač či e-mail nebyl změněný a skutečný formulář nevykreslený.

**Současný kód** (HEAD webu `8d61f7d`): Tlačítko formuláře má popisek Odebírat novinky. Logika přepínače, klíče ochrany a formuláře se nezměnila.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/components/zivy/Pribeh.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `7d96959ae185a8fad7359c5bf57b5af2e33a27c57c0c0867402c625bc47412d5`, 96 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-06cb3a69b620051c"></a>
### `main.author_story`

**ID:** `SYMBOL-06cb3a69b620051c` · **Umístění:** `Web-GlucoBite/web2/src/components/zivy/Pribeh.astro:1`

```text
main.author_story (own data/markup logical unit)
```

Vykreslí krátkou nebo úplnou variantu autorizovaného osobního příběhu autora.

**Vstupy, výsledek, účinky, volající a meze:** Props kratky má výchozí false. Krátká větev nově staví fotografickou/počáteční figuru vedle pribeh-text s nadpisem, třemi větami a odkazem /o-projektu; úplná větev zachovává časovou osu. Citáty už nepoužívají klouzavé víc než půl roku, nejsou tedy výpočtem délky vývoje. Původní import.meta.glob a výběr první fotky, LEKARKA fallback a ostatní prop logika zůstaly shodné. Tento přezkum je neprovedl a žádnou fotografii nenačetl. Volá ji úvod s kratky a stránka projektu pro úplnou variantu. Autorský příběh není klinická studie účinnosti.

**Současný kód** (HEAD webu `8d61f7d`): Krátká varianta doplňuje, že autor nenašel aplikaci, která by to dělala, a vyvíjí si ji sám; odkaz Celý příběh má vzhled tlačítka. Na časové ose je Následně místo Potom. Vkládají ji `/` (krátká) a `/o-projektu`.

**Souvislosti:** [Aktuální obsah a hranice tvrzení](../../technika/web2-obsah037.md) · [Postup čtenáře](../../uzivatel/web2-pruvodce.md) · [Přesný druh ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-obsah037-20261023).


## Modul `Web-GlucoBite/web2/src/components/sekce/CoJeNoveho.astro`

**Dokumentovaný stav:** na revizi webu `8d61f7d` (25. 11. 2026) soubor není, odebral ho commit `cdb8245`. Karty jsou vyřazené jednotky s poslední polohou na revizi `10d4cd9a9`.

<a id="symbol-f892a129e477b907"></a>
### `main.project_news` (vyřazená jednotka)

**ID:** `SYMBOL-f892a129e477b907` · **Poslední poloha:** `Web-GlucoBite/web2/src/components/sekce/CoJeNoveho.astro:1` (revize webu `10d4cd9a9`) · **Jméno:** `main.project_news`

Sekci commit `cdb8245` (19. 11. 2026, web 0.128.1) odebral; O projektu ji nevkládá. Na HEAD webu `8d61f7d` identita neexistuje; zůstává kvůli stabilním odkazům a poloha platí pro revizi `10d4cd9a9`.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/Napady.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `a316572a398b670535ef596f6a0b2dcb938b0d79105d5315a77df29a1dd4b0d5`, 28 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-75a304696a9e1cb6"></a>
### `main.future_ideas`

**ID:** `SYMBOL-75a304696a9e1cb6` · **Umístění:** `Web-GlucoBite/web2/src/components/sekce/Napady.astro:1`

```typescript
main.future_ideas (own data/markup logical unit)
```

Vloží osm výslovně budoucích nápadů a kontaktní odkaz.

**Vstupy, výsledek, účinky a meze:** Pevná sekce napady/napady-h, bez props a funkcí. Osm témat tvoří COB, souvislosti tuků a bílkovin, ketony, pohyb a sport, další zařízení, dobrovolné darování dat pro výzkum, rodičovská verze a iPhone. Ciferník Garmin je nyní popsán mezi současnými schopnostmi a novinkami, ne v tomto budoucím seznamu; samotná redakční změna nepotvrzuje veřejnou dostupnost instalace. Mailto má předmět a nic samo neodesílá. Přítomnost názvu COB/modelu/sdílení tu nemění skutečný algoritmus ani aktivaci integrace. Pouze zdrojové posouzení.

**Současný kód** (HEAD webu `8d61f7d`): Nápad o darování dat je pryč (komentář: karta darování je jednou na `/o-projektu` v Chcete pomoct?). Rodičovská verze odkazuje na `/pro-rodice`. Výzva Máte nápad? už neobsahuje větu o ověření před výpočtem dávky.

**Současný kód** (revize webu `59ddbad`, 1. 12. 2026): Sekce je od commitu `d8ac494` přestavěná a má 100 řádků (polohy a otisk karty se v této dávce nepřepinovaly). Obsah bere z nového datového modulu `src/data/napady.mjs`. `HLAVNI` má tři velké karty: GlucoBite Lite se štítkem „Prověřuji možnosti“, Webové rozhraní na počítači a Přesnější aktivní inzulin (IOB) podle velikosti dávky. `DALSI` má sedmnáct menších karet a `VSECHNA_ID` jejich dvacet identifikátorů v pořadí stránky. Ke kartě Lite patří srovnávací tabulka (`LITE_SLOUPCE`, `LITE_IKONY` a osm řádků `LITE_RADKY`) s titulkem „Jak by to mohlo vypadat (návrh, nic z toho zatím neplatí)“ a rozbalovací seznam „Na co si dát pozor, kdyby Lite vznikl“ (`LITE_POZOR`, čtyři body). Ke kartě webového rozhraní se vkládá ilustrace `IlustraceWebRozhrani.astro` (SVG s vymyšlenými čísly; podle komentáře nejde o snímek skutečné aplikace). Pevný rámeček „Darování dat zůstává prioritou.“ uvádí, že se o něm nehlasuje. Každá karta má skryté tlačítko „Chci to dřív“ (`data-hlas` s identifikátorem nápadu) a sekce načítá skript `/hlasovani.js`. Bez skriptu nebo bez odpovědi služby zůstane vidět „Hlasování připravuji.“ s odkazem na sekci Nápady na fóru (`/forum/k/napady`); na tuto sekci fóra nově odkazuje i výzva Máte nápad?. Hlasování a to, co se při něm ukládá, popisuje [technický výklad Workeru](../../technika/web2-worker.md).

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/nastaveni.ts`

<a id="symbol-1e1d601d4058682c"></a>
### `main.public_content_settings`

**ID:** `SYMBOL-1e1d601d4058682c` · **Umístění:** `Web-GlucoBite/web2/src/nastaveni.ts:1`

```typescript
main.public_content_settings (own data/markup logical unit)
```

Poskytne společné veřejné hodnoty příběhu, podcastu, kontaktu a odběru.

**Vstupy, výsledek, účinky a meze:** Exportuje pevné texty a veřejný Turnstile site key, ODBER_ZAPNUTY=true a prázdnou LEKARKA. Není úložiště tajného serverového klíče. Používají OdberFormular,Podcast,Pribeh a další šablony. ODBER je pouze sestavovací základ, nezapíná serverový Worker; nezaměnit s GITHUB_URL/LICENCE/ANALYTIKA_TOKEN z jiného modulu spusteni. Původní deklarace vykonané bez sítě; existence odkazů není potvrzení jejich aktuální dostupnosti nebo oprávnění k publikaci.

**Současný kód** (HEAD webu `10d4cd9a9`): Přibyl export `POMOCNIK_ZAPNUTY = true` (W-39). Zapíná bublinu AI pomocníka „Zeptejte se“; hodnota false bublinu skryje. V produkci pomocníka chrání Turnstile a limit požadavků.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).

## Modul `Web-GlucoBite/web2/src/rezim.ts`

<a id="symbol-90a2eac87f620b18"></a>
### `main.build_mode`

**ID:** `SYMBOL-90a2eac87f620b18` · **Umístění:** `Web-GlucoBite/web2/src/rezim.ts:1`

```typescript
main.build_mode (own data/markup logical unit)
```

Odvodí produkční boolean z přesného sestavovacího prostředí.

**Vstupy, výsledek, účinky a meze:** Vrací export PRODUKCE=process.env.WEB 2_REZIM===produkce. Chybějící, nahled nebo jiné psaní znamená false. Čtou konfigurace a vlastní šablony; nemění se tím nezávislý Worker env.REZIM. Původní deklarace vykonaná s paměťovým process.env, skutečné prostředí a zdroje nezměněné. Režim se odvozuje při sestavení, nikoli od uživatelského účtu při požadavku.

**Souvislosti:** [Datové vazby, formulář a meze](../../technika/web2-uvod.md), [čtenářský postup](../../uzivatel/web2-uvod-a-odber.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023).
