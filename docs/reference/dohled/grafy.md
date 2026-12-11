# Reference grafů a exportů dohledu

[Reference](../README.md) · [Ovládání](../../dohled/ovladani.md) · [Technický výklad](../../technika/dohled-grafy.md)

Vlastník: vývoj dohledu. Celý charts.js:32 AST symbolů,95 izolovaných kontrol původního skriptu. Knihovna Chart byla nahrazena nosičem konfigurace; pixely PNG ani skutečný download nejsou tímto výsledkem ověřeny. [Verze](../../zmeny/vydani.md).

## Modul `admin-dashboard/app/static/charts.js`

<a id="symbol-6c5daada9fa88f48"></a>
### `initialize`

**ID:** `SYMBOL-6c5daada9fa88f48` · **Umístění:** `admin-dashboard/app/static/charts.js:3`

```javascript
() =>
```

Připraví osm druhů historických grafů a jejich místní exporty.

**Vstupy, výsledek, účinky a meze:** Bez parametrů, jednorázové IIFE po defer načtení Chart.js. Při typeof Chart===undefined okamžitě skončí; jinak nastaví globální barvy knihovny, český pražský formát dne, exportableCharts a helpery. Postupně zpracuje shadow,ingest,accounts,study a aggregate JSON z DOM, nakonec aktivuje CSV, pokud vznikl graf. Neprovádí HTTP, nečte tabulky stránky a neposílá údaje zpět serveru. Chyba konstruktoru Chart nebo nečekaného tvaru bodu není zachycena a přeruší zbytek tohoto skriptu.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-b4f82719d09878ba"></a>
### `safeFilename`

**ID:** `SYMBOL-b4f82719d09878ba` · **Umístění:** `admin-dashboard/app/static/charts.js:12`

```javascript
(value) =>
```

Převede název grafu na jednoduchý základ jména PNG souboru.

**Vstupy, výsledek, účinky a meze:** value:string → lowercase, Unicode NFKD, odstranění kombinujících značek U+0300–036F, náhrada ostatních úseků mimo a-z0-9 pomlčkou a ořez okrajové pomlčky. Může vrátit prázdný řetězec; nevytváří unikátní jméno ani nevkládá čas. Volá exportPNG, přípona.png se přidá později.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-fe661609f745e743"></a>
### `announce`

**ID:** `SYMBOL-fe661609f745e743` · **Umístění:** `admin-dashboard/app/static/charts.js:14`

```javascript
(message) =>
```

Oznámí připravený export v přístupnostním stavovém prvku.

**Vstupy, výsledek, účinky a meze:** message → zápis textContent do export-status, pokud element existuje. Žádná výjimka pro chybějící element, žádný toast ani odeslání. Text označuje připravení exportu, ne ověřené uložení na disk.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-6acad761a0068bbb"></a>
### `download`

**ID:** `SYMBOL-6acad761a0068bbb` · **Umístění:** `admin-dashboard/app/static/charts.js:18`

```javascript
(href, filename, revoke = false) =>
```

Požádá prohlížeč o stažení vytvořeného obsahu přes dočasný odkaz.

**Vstupy, výsledek, účinky a meze:** href,filename,revoke=false. Vytvoří skryté a, nastaví href/download, vloží do body, click a remove. Při revoke naplánuje URL.revokeObjectURL(href) po 0 ms. Nečeká na uživatelské potvrzení ani dokončení stahování, neřeší zamítnutí prohlížečem. Používají PNG a CSV; skutečný zápis souboru řídí prohlížeč.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-4cb258c5c6baef94"></a>
### `download.revoke`

**ID:** `SYMBOL-4cb258c5c6baef94` · **Umístění:** `admin-dashboard/app/static/charts.js:26`

```javascript
() =>
```

Uvolní dočasnou adresu vytvořeného CSV po vyvolání stahování.

**Vstupy, výsledek, účinky a meze:** Callback setTimeout s prodlevou 0 volá URL.revokeObjectURL uzavřeného href. Neodstraňuje případný stažený soubor a nekontroluje, zda se stáhl. PNG používá data URL a tuto větev nezapíná.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-edfda86f355a859a"></a>
### `csvCell`

**ID:** `SYMBOL-edfda86f355a859a` · **Umístění:** `admin-dashboard/app/static/charts.js:28`

```javascript
(value) =>
```

Zapíše jednu CSV buňku v uvozovkách se zdvojením vnitřních uvozovek.

**Vstupy, výsledek, účinky a meze:** value → String(value??prázdný) a replaceAll dvojité uvozovky dvojicí, poté vnější uvozovky. Zachová středníky i nové řádky uvnitř citované buňky. Null/undefined jsou prázdné. Není to anonymizace ani neutralizace tabulkových vzorců; začátek= se nemění. Běžné názvy grafů/řad jsou definované aplikací, ingest používá source_key.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-a86471b6340b489e"></a>
### `registerChart`

**ID:** `SYMBOL-a86471b6340b489e` · **Umístění:** `admin-dashboard/app/static/charts.js:29`

```javascript
(canvas, config, exportName) =>
```

Vytvoří graf na existujícím plátně a připojí export PNG.

**Vstupy, výsledek, účinky a meze:** canvas,config,exportName → null při chybějícím canvas, jinak new Chart a instance uložená s názvem v exportableCharts. Vytvoří button s českým textem a aria-label, připojí click a vloží jej do parentElement, pokud existuje. Vrací chart. Konstruktor i další chyby se šíří; nedělá destroy/dedup, protože běžná inicializace je jednorázová. Existence grafu aktivuje společný CSV export až na konci skriptu.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-8d88a62cbfa5ddad"></a>
### `registerChart.exportPNG`

**ID:** `SYMBOL-8d88a62cbfa5ddad` · **Umístění:** `admin-dashboard/app/static/charts.js:38`

```javascript
() =>
```

Převede aktuální graf na PNG a nabídne jej ke stažení.

**Vstupy, výsledek, účinky a meze:** Click callback volá chart.toBase64Image(image/png,1), download s normalizovaným názvem.png a announce. Parametr 1 se předává knihovně; není to dodatečná klinická kvalita ani důkaz vizuální správnosti. Výjimka z canvas není zachycena, takže zpráva o připravení v takovém případě nevznikne. PNG představuje graf, nikoli celou stránku či data všech účtů.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-6d67ab2607d1dcef"></a>
### `enableCsvExport`

**ID:** `SYMBOL-6d67ab2607d1dcef` · **Umístění:** `admin-dashboard/app/static/charts.js:45`

```javascript
() =>
```

Aktivuje společné tlačítko jen tehdy, když existuje alespoň jeden registrovaný graf.

**Vstupy, výsledek, účinky a meze:** Bez parametrů, uzavírá exportableCharts. Při chybějícím export-view-csv nebo prázdném seznamu se vrátí; jinak disabled=false a přidá click listener. Neověřuje, zda graf obsahuje alespoň jednu konečnou číselnou hodnotu. Běžný volající initialize jej volá jednou po vytvoření grafů.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-1a48b5f80290a80e"></a>
### `enableCsvExport.click`

**ID:** `SYMBOL-1a48b5f80290a80e` · **Umístění:** `admin-dashboard/app/static/charts.js:49`

```javascript
() =>
```

Sestaví CSV všech registrovaných grafových řad a vyvolá stažení.

**Vstupy, výsledek, účinky a meze:** Vytvoří hlavičku graf,datum,řada,hodnota, projde grafy/řady/popisky a přidá pouze konečná čísla. Všechny buňky csvCell, středník, CRLF a počáteční BOM. Blob text/csv;charset=utf-8 převede na object URL, download s názvem glucobite-dashboard-UTCdatum.csv a revoke=true; potom announce. Nepočítá viditelnost řady v legendě, neexportuje běžné HTML tabulky/karty a nekontroluje úplnost serverových dat. Chyby Blob/URL/download nejsou ošetřeny.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-2a66b92745d2f6a0"></a>
### `csv.visitChart`

**ID:** `SYMBOL-2a66b92745d2f6a0` · **Umístění:** `admin-dashboard/app/static/charts.js:51`

```javascript
({ chart, name }) =>
```

Předá všechny řady jednoho registrovaného grafu do CSV.

**Vstupy, výsledek, účinky a meze:** forEach nad {chart,name} v exportableCharts. Využívá aktuální chart.data při kliknutí a zachovává registrační pořadí. Nemá filtr grafu podle viditelnosti nebo složení panelu.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-0face02793bc424f"></a>
### `csv.visitDataset`

**ID:** `SYMBOL-0face02793bc424f` · **Umístění:** `admin-dashboard/app/static/charts.js:52`

```javascript
(dataset) =>
```

Projde datové body jedné řady bez ohledu na její skrytí v legendě.

**Vstupy, výsledek, účinky a meze:** forEach nad chart.data.datasets; pro každý index popisku předá hodnotu callbacku visitPoint. Řada s hidden=true se nevynechá. Pořadí řad je stejné jako v konfiguraci grafu.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-ba5a83123fa45c83"></a>
### `csv.visitPoint`

**ID:** `SYMBOL-ba5a83123fa45c83` · **Umístění:** `admin-dashboard/app/static/charts.js:53`

```javascript
(label, index) =>
```

Přidá jednu číselnou hodnotu do exportované tabulky.

**Vstupy, výsledek, účinky a meze:** label,index → value=dataset.data[index]; jen typeof number a Number.isFinite přidá [name,label,dataset.label,value]. Null,undefined,text,bool,NaN a Infinity se vynechají; nula i záporné číslo zůstanou. Chybějící den nevytváří prázdný CSV řádek. Hodnota se nezaokrouhluje nad rámec String.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-db9e4ebf147aa4e3"></a>
### `csv.encodeRow`

**ID:** `SYMBOL-db9e4ebf147aa4e3` · **Umístění:** `admin-dashboard/app/static/charts.js:61`

```javascript
(row) =>
```

Zakóduje čtyři pole CSV řádku a spojí je středníkem.

**Vstupy, výsledek, účinky a meze:** Map nad rows vrací row.map(csvCell).join(;). Následující join používá CRLF a před výsledkem BOM. Neurčuje význam ani jednotky jednotlivé řady; ty jsou součástí jejího názvu či příručky.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-9d7d2dd8df816031"></a>
### `read`

**ID:** `SYMBOL-9d7d2dd8df816031` · **Umístění:** `admin-dashboard/app/static/charts.js:68`

```javascript
(id) =>
```

Načte JSON vložený serverovou šablonou do dokumentu.

**Vstupy, výsledek, účinky a meze:** id → výsledek JSON.parse(node.textContent), nebo null při chybějícím elementu a syntaktické chybě. Tvar bodů nevaliduje; initialize kontroluje hlavně Array.isArray a neprázdnost. Načtení je čistě místní bez fetch.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-65cb4f58c98933ea"></a>
### `days`

**ID:** `SYMBOL-65cb4f58c98933ea` · **Umístění:** `admin-dashboard/app/static/charts.js:74`

```javascript
(series) =>
```

Vytvoří souvislý seznam kalendářních dní od prvního do posledního textového data.

**Vstupy, výsledek, účinky a meze:** series musí být pole objektů; vybere as_of, odstraní falsy, lexikálně seřadí celé řetězce, z prvního/posledního vezme prvních 10 znaků a UTC půlnoc. Po jednom UTC dni vypíše ISO datum, hranice včetně. Bez truthy data prázdné pole; neplatné krajní datum může vytvořit prázdný rozsah i při existenci jiných validních bodů. Null bod může vyhodit TypeError. Neověřuje jednotný formát, maximum délky okna ani skutečnou časovou zónu původních řetězců.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-0c6e11ec06763b4a"></a>
### `days.readDate`

**ID:** `SYMBOL-0c6e11ec06763b4a` · **Umístění:** `admin-dashboard/app/static/charts.js:75`

```javascript
(p) =>
```

Vybere as_of z jednoho bodu před vytvořením rozsahu dní.

**Vstupy, výsledek, účinky a meze:** Callback map přímo čte p.as_of; nehlídá p=null. Následující filter(Boolean) vyřadí prázdné hodnoty, nikoli obecně neplatné neprázdné datum.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-1d398d29442f371b"></a>
### `values`

**ID:** `SYMBOL-1d398d29442f371b` · **Umístění:** `admin-dashboard/app/static/charts.js:87`

```javascript
(points, labels, key) =>
```

Zarovná obyčejnou datovou řadu na denní popisky grafu.

**Vstupy, výsledek, účinky a meze:** points,labels,key → Map den→p[key], poté pole hodnot podle labels; chybějící den null. Více bodů stejného textového data přepíše poslední vstup, nikoli nutně nejpozdější čas. Nepřevádí ani nefiltruje hodnoty: číslo,text,bool nebo undefined se předají knihovně. Nezkoumá stav bodu. Používá objem/kvalita Modelu A, ingest, účty a studie; aggregate má přísnější sliceValues.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-07999fd7d1f666dd"></a>
### `values.indexDay`

**ID:** `SYMBOL-07999fd7d1f666dd` · **Umístění:** `admin-dashboard/app/static/charts.js:88`

```javascript
(p) =>
```

Vytvoří dvojici dne a hodnoty pro mapu obyčejné řady.

**Vstupy, výsledek, účinky a meze:** Map callback vrací [p.as_of.slice(0,10),p[key]]. Čas/offset ignoruje a typ as_of před slice neověřuje. Map konstruktor drží poslední hodnotu pro stejný klíč.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-b01af5cd15fe29f1"></a>
### `values.readDay`

**ID:** `SYMBOL-b01af5cd15fe29f1` · **Umístění:** `admin-dashboard/app/static/charts.js:89`

```javascript
(day) =>
```

Vrátí hodnotu pro jeden popisek dne, nebo výslovnou mezeru.

**Vstupy, výsledek, účinky a meze:** label/day → byDay.get(day), pokud Map.has, jinak null. Existující klíč s undefined se tím nezmění na null. Jde o zarovnání, nikoli dopočet či interpolaci.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-27ff5adcbbb76632"></a>
### `nested`

**ID:** `SYMBOL-27ff5adcbbb76632` · **Umístění:** `admin-dashboard/app/static/charts.js:92`

```javascript
(value, path) =>
```

Projde cestu do vnořené statistiky agregované řady.

**Vstupy, výsledek, účinky a meze:** value,path:list klíčů/indexů → reduce po struktuře. Při null/undefined na průchodu pokračuje s null; chybějící poslední klíč může vrátit undefined. Prázdná cesta vrátí původní value. Typ výsledku validuje až sliceValues.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-e65c8c806874251f"></a>
### `nested.step`

**ID:** `SYMBOL-e65c8c806874251f` · **Umístění:** `admin-dashboard/app/static/charts.js:92`

```javascript
(current, key) =>
```

Posune čtení vnořené statistiky o jeden klíč.

**Vstupy, výsledek, účinky a meze:** current,key → null, pokud current==null, jinak current[key]. Volná shoda null záměrně zahrnuje undefined. Neprovádí převod na číslo ani ověření schématu.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-c5f024a049ed6685"></a>
### `sliceValues`

**ID:** `SYMBOL-c5f024a049ed6685` · **Umístění:** `admin-dashboard/app/static/charts.js:105`

```javascript
(points, labels, slice, path) =>
```

Vybere pouze konečné číselné hodnoty agregovaného řezu se stavem ok.

**Vstupy, výsledek, účinky a meze:** points,labels,slice,path → denní Map bodů a pole hodnot. Chybějící bod/řez, state odlišné od ok nebo nekonečné/nečíselné nested hodnoty znamenají null. Duplicitní den vyhraje posledním vstupním bodem, i pokud právě ten má suppressed. Neváží/nespočítává medián či IQR; pouze čte hotový výsledek backendu.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-bf094cb3b9c1d163"></a>
### `sliceValues.indexDay`

**ID:** `SYMBOL-bf094cb3b9c1d163` · **Umístění:** `admin-dashboard/app/static/charts.js:106`

```javascript
(point) =>
```

Přiřadí celý agregovaný bod jeho textovému dni.

**Vstupy, výsledek, účinky a meze:** Map callback [point.as_of.slice(0,10),point]. Den se odvozuje stejně jako u obyčejných řad; zachovává celou strukturu overall/rapid_change, přepis duplicit řídí Map.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-309bc377105ca975"></a>
### `sliceValues.readDay`

**ID:** `SYMBOL-309bc377105ca975` · **Umístění:** `admin-dashboard/app/static/charts.js:107`

```javascript
(day) =>
```

Vykreslí hodnotu jednoho platného agregovaného řezu nebo mezeru.

**Vstupy, výsledek, účinky a meze:** Callback map nad labels. Nejprve vyžaduje bod, existenci point[slice] a přesně state=ok; pak nested(path) a typeof number/Number.isFinite. Stav stale i suppressed je mezera, nikoli nula.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-f437dc936289076d"></a>
### `baseOptions.formatTick`

**ID:** `SYMBOL-f437dc936289076d` · **Umístění:** `admin-dashboard/app/static/charts.js:121`

```javascript
callback(_value, index)
```

Zkrátí popisek osy dne do českého formátu v Praze.

**Vstupy, výsledek, účinky a meze:** Chart tick callback(_value,index) ignoruje první argument, this.getLabelForValue(index) parsuje jako UTC půlnoc a vrací Intl dd.mm pro Europe/Prague. Neplatné datum ponechá jako původní raw. Je metodou kontextu osy dodané knihovnou; při dokumentační kontrole byl tento kontext explicitně syntetický.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-0ccd99e7f6158922"></a>
### `shadow.line`

**ID:** `SYMBOL-0ccd99e7f6158922` · **Umístění:** `admin-dashboard/app/static/charts.js:127`

```javascript
(label, key, color, axis = "y") => (
```

Připraví jednu časovou řadu objemu nebo kvality Modelu A.

**Vstupy, výsledek, účinky a meze:** label,key,color,axis=y → config s daty values(shadow,labels,key), stejnou barvou čáry/pozadí,yAxisID,tension0.25,spanGaps=false. Objem má pokusy/způsobilé/spárované; kvalita dostupnost/pokrytí na y a MAE/p95 na společné y1. Žádná jednotková normalizace se neprovádí.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-323216881b53fb37"></a>
### `ingest.flatten`

**ID:** `SYMBOL-323216881b53fb37` · **Umístění:** `admin-dashboard/app/static/charts.js:134`

```javascript
(s) =>
```

Shromáždí body všech validních ingest řad pro společný rozsah dní.

**Vstupy, výsledek, účinky a meze:** flatMap vstupní položka → s.points, pokud Array.isArray, jinak[]. Null s není ošetřeno. Samotný výběr nehodnotí zdraví zdroje; používá se pouze pro společné labels.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-bb198e578f2496cc"></a>
### `ingest.validSeries`

**ID:** `SYMBOL-bb198e578f2496cc` · **Umístění:** `admin-dashboard/app/static/charts.js:136`

```javascript
(s) =>
```

Rozhodne, zda má ingest položka pole bodů pro vykreslení.

**Vstupy, výsledek, účinky a meze:** Predikát filter kontroluje Array.isArray(s.points), nikoli stav či neprázdnost. Prázdná řada může vzniknout jako celá mezera v rozsahu určeném jinými zdroji.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-7db840d353e6ee07"></a>
### `ingest.dataset`

**ID:** `SYMBOL-7db840d353e6ee07` · **Umístění:** `admin-dashboard/app/static/charts.js:136`

```javascript
(s, i) => (
```

Vytvoří čáru denního počtu měření jednoho zdroje.

**Vstupy, výsledek, účinky a meze:** s,i → label=source_key,data=values(points,labels,reading_count), cyklická barva z palety šesti,tension0.2,spanGaps=false. Typ čísel ani pole state se zde nevalidují. Zpracuje všechny položky prošlé filtrem pole.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-aba12f7c8d2c0ba7"></a>
### `accounts.dataset`

**ID:** `SYMBOL-aba12f7c8d2c0ba7` · **Umístění:** `admin-dashboard/app/static/charts.js:143`

```javascript
(label, key, color) => (
```

Vytvoří řadu počtu účtů či souhlasů podle dne.

**Vstupy, výsledek, účinky a meze:** label,key,color → hodnoty z accounts,stejné barvy,tension0.2,spanGaps=false. Volá se pro total,active,consents_granted. Neinterpretuje active jako nedávnou skutečnou činnost a nepočítá delty; ty má samostatný dashboard.js.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-8f01fea184a44f2c"></a>
### `aggregate.dataset`

**ID:** `SYMBOL-8f01fea184a44f2c` · **Umístění:** `admin-dashboard/app/static/charts.js:164`

```javascript
(label, slice, path, color, dash = []) => (
```

Vytvoří mediánovou, kvartilovou nebo latencovou řadu řezu overall/rapid_change.

**Vstupy, výsledek, účinky a meze:** label,slice,path,color,dash=[] → sliceValues,barvy,borderDash,pointRadius1 při neprázdném dash jinak 3,tension0.22,spanGaps=false. U MAE dvě hlavní a čtyři přerušované IQR řady, u pokrytí/latence dvě hlavní. Žádná výplň pásma, statistický přepočet ani klinická kategorizace.

**Souvislosti:** [Grafy, mezery a export](../../technika/dohled-grafy.md), [modelové metriky](../../dohled/metriky-modelu.md), [trendy](browser.md), [společné šablony](spolecne-sablony.md).
