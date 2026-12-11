# Reference skupin menu a klientského ovládání webu2

[Reference](../README.md) · [Navigace](../../technika/web2-navigace.md) · [Čtenářský postup](../../uzivatel/web2-pruvodce.md) · [Starší a související moduly](web2-navigace.md)

Základ menu přijatý 23. 10. 2026 popsal šestnáct vlastních událostí a vyřadil osm dřívějších filtrů, odkazů či helperů. Úzké zdrojové doplnění níže popisuje současnou přípravu a číslování viditelných kroků; ostatní tehdejší posudky zůstávají datované. Skutečný prohlížeč a nativní rozbalování mají samostatný rozsah ověření.

## Modul `Web-GlucoBite/web2/src/components/Lista.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `998c0b41023c19f72825c233ee0a0f1b6f7982f7d63254482c704ec258f7189c`, 72 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-83dcb47cbc704025"></a>
### `menu.groups.prepare`

**ID:** `SYMBOL-83dcb47cbc704025` · **Zdroj:** `Web-GlucoBite/web2/src/components/Lista.astro:17` až `20`.

```typescript
(sk) => ({
  ...sk,
  polozky: sk.polozky.filter(viditelnaPolozka).map((p) => ({ ...p, krok: p.krok ? cisloKroku(p.cesta) : undefined })),
})
```

**Strukturální kontrakt (samostatný ruční výklad, nikoli doslovně typovaná deklarace):**

```typescript
(sk: SkupinaMenu) => { id: string; text: string; cesta: string; polozky: Array<{ cesta: string; text: string; popis?: string; krok: number | undefined }> }
```

**Účel:** Připraví skupinu menu s viditelnými položkami a čísly odvozenými ze společného filtrovaného seznamu kroků.

**Vstupy:** Jediný parametr sk podle SkupinaMenu: id, text, cesta jsou string; polozky: PolozkaMenu[]. Zachytí viditelnaPolozka a cisloKroku přes vnitřní projekci.

**Výstup:** Nový mělký objekt skupiny a nové pole položek; každá přeživší položka je novým objektem s vlastní hodnotou krok: number | undefined. Prázdná skupina je v této fázi možná.

**Postup a větve:** Zachová ...sk, poté přepíše polozky výsledkem filter(viditelnaPolozka).map(menu.groups.itemWithStep). Teprve následný vnější filter menu.groups.nonEmpty odstraní skupiny s nulovou délkou. Toto je stále pojmenovaná role přípravy skupiny; historický ordinal není nové současné AST.

**Chyby a meze:** Bez catch a bez nového přístupového nebo instalačního rozhodnutí. Potřebuje strukturálně správné pole položek. Nezaručuje cílovou kotvu, existenci sestaveného souboru nebo dostupnost celé rodičovské stránky.

**Volající a návaznosti:** MENU.map při deklaraci SKUPINY na `Lista.astro:17–20`; výsledek společně používají stávající desktopová a mobilní šablona.

**Vedlejší účinky:** Nové objekty skupin a položek, původní MENU zůstává nedotčené. Žádný zápis uživatelského postupu, účtu, času, sítě nebo instalace.

**Čas a souběh:** Synchronní frontmatter. Obě varianty menu čtou stejné připravené pole v jednom vyhodnocení komponenty; nebyl ověřován skutečný render/prohlížeč ani konkrétní nasazená verze.

**Příklad a kontrola — LISTA5-05 (`NOT_EXECUTED`):** Hypotetická skupina s jednou skrytou a jednou viditelnou položkou se zkopíruje jen s tou viditelnou. Má-li pravdivý příznak kroku, ale přesná cesta není ve filtrovaném seznamu, její číslo bude `undefined`. Následný filtr skupinu ponechá, protože má položku; prázdnou skupinu by odstranil.

Stabilní pojmenovaná role zůstává zachovaná. Historický zdrojový alias `callback#1` platil pro předchozí otisk; tento rozbor neurčuje dnešní parserové pořadové číslo. Dřívější důkazy zůstávají datované, nová větev se zde nevykonávala.

<a id="symbol-19273c771b37f484"></a>
### `menu.groups.nonEmpty`

**ID:** `SYMBOL-19273c771b37f484` · **Umístění v posudku z 23. 10. 2026:** `Web-GlucoBite/web2/src/components/Lista.astro:14` · **Historický zápis AST:** `callback#2` (výslovná identita události) · **Současné umístění (HEAD webu `8d61f7d`):** `Web-GlucoBite/web2/src/components/Lista.astro:22`

```typescript
(sk) =>
```

Vynechá prázdnou skupinu po filtrování dostupnosti.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-MENU-KEEP-NONEMPTY-GROUP vrací délku `sk.polozky`; v `filter` se použije její pravdivost. Nulová délka skupinu skryje. Nevyhodnocuje rodičovskou `sk.cesta`, přístupové oprávnění ani schválení všech položek dohromady. Používají stejná připravená data desktop i mobil.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-db3417c98a0171c5"></a>
### `menu.desktop.group`

**ID:** `SYMBOL-db3417c98a0171c5` · **Umístění v posudku z 23. 10. 2026:** `Web-GlucoBite/web2/src/components/Lista.astro:23` · **Historický zápis AST:** `callback#3` (výslovná identita události) · **Současné umístění (HEAD webu `8d61f7d`):** `Web-GlucoBite/web2/src/components/Lista.astro:32–44`

```typescript
(sk) =>
```

Vytvoří jednu desktopovou rozbalovací skupinu menu.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-MENU-RENDER-DESKTOP-GROUP vytvoří z `sk` nativní `details.gb-suplik` s `name="gb-menu"`, titulkem skupiny a mapováním jejích položek. Nativní pojmenovaná skupina žádá vzájemné zavírání při otevření jiné; skutečné chování prohlížeče se zde nevykonalo. Shoda `ted === sk.id` zvýrazní název. Skupina není samotným odkazem; odkazy vznikají uvnitř. Nová identita odlišuje tento účel od dřívějšího samostatného hlavního odkazu.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-d77807bd1872c5d2"></a>
### `callback#3.callback#1`

**ID:** `SYMBOL-d77807bd1872c5d2` · **Umístění v posudku z 23. 10. 2026:** `Web-GlucoBite/web2/src/components/Lista.astro:27` · **Současné umístění (HEAD webu `8d61f7d`):** `Web-GlucoBite/web2/src/components/Lista.astro:36–41`

```typescript
(p) =>
```

Vykreslí jeden desktopový odkaz uvnitř skupiny.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-MENU-RENDER-DESKTOP-LINK vloží `p.cesta`, text a volitelný popis. Pravdivé `p.krok` zobrazí připravené číslo. Současná předchozí projekce je odvozuje z pořadí viditelných `KROKY_NAVODU`; tento renderer sám číslo nepřepočítává. Atribut `data-menu` povoluje kontroloru cizí fragment. Přesná shoda `p.cesta === cesta` přidá `aria-current=page`; cesta s fragmentem se neporovnává jen podle základní stránky. Šablona sama nenormalizuje href, neověřuje kotvu ani neprovádí navigaci.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-142dbaff22e4a5dc"></a>
### `menu.mobile.group`

**ID:** `SYMBOL-142dbaff22e4a5dc` · **Umístění v posudku z 23. 10. 2026:** `Web-GlucoBite/web2/src/components/Lista.astro:46` · **Historický zápis AST:** `callback#4` (výslovná identita události) · **Současné umístění (HEAD webu `8d61f7d`):** `Web-GlucoBite/web2/src/components/Lista.astro:56–63`

```typescript
(sk) =>
```

Vytvoří mobilní skupinu položek uvnitř hlavního Menu.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-MENU-RENDER-MOBILE-GROUP vytvoří `details.gb-menu-skupina`; aktuální skupina má počáteční `open={ted === sk.id}`. Tyto vnitřní skupiny nemají společné `name`, takže šablona nevynucuje, aby byla otevřená právě jedna. Skript zavírá vnější mobilní Menu, nikoli jednotlivé podskupiny. Nová pojmenovaná identita odlišuje skupinu od dřívějšího samostatného mobilního odkazu.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-1718ca95a1b1a6b7"></a>
### `callback#4.callback#1`

**ID:** `SYMBOL-1718ca95a1b1a6b7` · **Umístění v posudku z 23. 10. 2026:** `Web-GlucoBite/web2/src/components/Lista.astro:49` · **Současné umístění (HEAD webu `8d61f7d`):** `Web-GlucoBite/web2/src/components/Lista.astro:59–61`

```typescript
(p) =>
```

Vykreslí mobilní odkaz jedné skupiny.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-MENU-RENDER-MOBILE-LINK předá `p.cesta` a text, případně připravené číslo viditelného kroku. Číslo dodá společná předchozí projekce, nikoli vlastní výpočet tohoto rendereru. Vloží `data-menu`, ale ne desktopový popis ani vlastní `aria-current`. Výběr odkazu zpracuje globální skript zavřením vnějšího menu; skutečnou navigaci obstará prohlížeč. Callback sám nic neukládá ani neposílá.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="web2-menu-step-numbering"></a>
## Současné číslování viditelných kroků

Následující čtyři vlastní jednotky doplňují zdrojovou přípravu na řádcích 15–19. Typy `PolozkaMenu` a `SkupinaMenu` vycházejí z deklarací v `stranky.ts:151–152`; u netypovaných parametrů je oddělený strukturální kontrakt ručním výkladem, nikoli výstupem analyzéru. Všechny nové příklady jsou `NOT_EXECUTED`. Přípravný blok Astro (frontmatter) se vyhodnocuje jako součást komponenty; nejde o samostatně běžící skript v otevřeném prohlížeči.

<a id="symbol-a4adf47473c7d9c7"></a>
### `menu.steps.visible`

**ID:** `SYMBOL-a4adf47473c7d9c7` · **Zdroj:** `Web-GlucoBite/web2/src/components/Lista.astro:15` až `15`.

```typescript
(k) => viditelna(k.cesta)
```

**Strukturální kontrakt (samostatný ruční výklad, nikoli doslovně typovaná deklarace):**

```typescript
(k: { cesta: string; text: string }) => boolean
```

**Účel:** Vybere z definovaného pořadí kroků jen kroky, jejichž cesta právě projde pravidlem viditelna.

**Vstupy:** Callback má jediný zapsaný parametr k. Strukturální vstup je položka KROKY_NAVODU s cesta: string a text: string. Parametry index/původní pole, které filter může dodat, tělo nepoužívá. Zachytí importovanou viditelna.

**Výstup:** boolean vrácený viditelna(k.cesta); filter podle něj zachová nebo vynechá původní položku.

**Postup a větve:** Předá přesnou cestu beze změny do viditelna. Ta ve vymezeném kontextu znamená !PRODUKCE nebo nalezenou stránku ve stavu hotovo; na revizi webu `9a19500` se zapnutým přepínačem `NAVRH_NA_WWW` i ve stavu navrh. Nejde o účetní oprávnění, instalaci, splněný úkol ani odborné schválení.

**Chyby a meze:** Tělo nemá catch, vlastní typový či URL validátor. Očekává existující nenulovou zdrojovou položku. Skrytí samo není hlášení chyby ani zjištění nedokončené instalace.

**Volající a návaznosti:** Array.filter v deklaraci kroky na `Lista.astro:15`; výsledek předá bez řazení následujícímu map callbacku menu.steps.path.

**Vedlejší účinky:** Nevkládá data ani nemění položku. Pouze rozhodne o členství ve výsledku filtrování, bez sítě, úložiště a DOM.

**Čas a souběh:** Synchronní frontmatter při vyhodnocení komponenty. Režim/metadata jsou závislost sestavení, ne živé sledování uživatele. Bez hodin, čekání, cache nebo rušení.

**Příklad a kontrola — LISTA5-01 (`NOT_EXECUTED`):** Hypotetický krok `/ukazka-a` neprojde `viditelna`. Callback má vrátit `false` a filtr jej vynechá. Neznamená to zjištěné nesplnění instalačního kroku.

<a id="symbol-97cbe57381da97ed"></a>
### `menu.steps.path`

**ID:** `SYMBOL-97cbe57381da97ed` · **Zdroj:** `Web-GlucoBite/web2/src/components/Lista.astro:15` až `15`.

```typescript
(k) => k.cesta
```

**Strukturální kontrakt (samostatný ruční výklad, nikoli doslovně typovaná deklarace):**

```typescript
(k: { cesta: string; text: string }) => string
```

**Účel:** Převede přeživší definice kroků na seznam přesných cest pro číselné hledání.

**Vstupy:** Jediný zapsaný parametr k, strukturálně { cesta: string; text: string }. Přichází ze stejného filtrovaného KROKY_NAVODU. Text ani další implicitní argumenty map se nečtou.

**Výstup:** string k.cesta; výsledkem okolního map je nové pole cest kroky v zachovaném pořadí.

**Postup a větve:** Vrátí samotnou cestu. Nepřidává titulek ani číslo, neodstraňuje fragment, query, koncové lomítko nebo příponu. Netřídí a neodstraňuje případné duplicitní cesty.

**Chyby a meze:** Nemá catch či náhradní hodnotu pro chybějící položku/cestu. Typový kontrakt popisuje vlastní zdrojová data, nikoli přijetí libovolného externího vstupu.

**Volající a návaznosti:** Array.map bezprostředně po filtru na `Lista.astro:15`. Lokální kroky potom zachytí cisloKroku na řádku 16.

**Vedlejší účinky:** Samotný callback pouze čte vlastnost. Okolní map vytváří nové pole; nepřepisuje zdrojový KROKY_NAVODU, nevytváří databázovou identitu ani uložený postup.

**Čas a souběh:** Synchronní jednorázová projekce v tomto vyhodnocení frontmatter. Bez časové platnosti, asynchronního předplatného či samostatné cache.

**Příklad a kontrola — LISTA5-02 (`NOT_EXECUTED`):** Hypotetická přeživší položka `{ cesta: "/ukazka-b", text: "B" }` se promítne na cestu `/ukazka-b`. Titulek se do pole cest nepřenáší.

<a id="symbol-6648f096d730c3b3"></a>
### `cisloKroku`

**ID:** `SYMBOL-6648f096d730c3b3` · **Zdroj:** `Web-GlucoBite/web2/src/components/Lista.astro:16` až `16`.

```typescript
const cisloKroku = (c: string) => (kroky.includes(c) ? kroky.indexOf(c) + 1 : undefined);
```

**Strukturální kontrakt (samostatný ruční výklad, nikoli doslovně typovaná deklarace):**

```typescript
(c: string) => number | undefined
```

**Účel:** Vrátí číslo při číslování od jedné přesně nalezené cesty ve filtrovaném seznamu kroků.

**Vstupy:** Výslovně typovaný c: string. Zachycené kroky: string[] vytvořené na řádku 15. Žádný default, účet, aktuální čas nebo původní pevná hodnota p.krok.

**Výstup:** number | undefined: při includes(c) první indexOf(c)+1, jinak undefined. Prázdný seznam či chybějící cesta nedávají nulu.

**Postup a větve:** Nejprve použije includes a pouze při nálezu indexOf+1. Porovnání cesty je přesné; případná duplicita vezme první index. Číslo je pořadí mezi viditelnými položkami, nikoli procento nebo uložený počet splněných kroků.

**Chyby a meze:** Žádný catch, normalizace URL, kontrola existence souboru ani validace schválení cíle mimo dodané kroky. Odkaz s fragmentem se automaticky nerovná základní cestě.

**Volající a návaznosti:** Pouze per-item projekce menu.groups.itemWithStep na `Lista.astro:19` při pravdivém původním p.krok.

**Vedlejší účinky:** Dvě čtecí operace nad zachyceným polem; žádné změny cest či uloženého postupu, DOM nebo sítě.

**Čas a souběh:** Synchronní výpočet nad lokálním polem stejného vyhodnocení komponenty. Neaktualizuje se samostatně na hotové stránce a nemá lock, timer nebo retry.

**Příklad a kontrola — LISTA5-03 (`NOT_EXECUTED`):** Pro hypotetické zachycené `kroky = ["/ukazka-b", "/ukazka-d"]` vrátí cesta `/ukazka-d` číslo `2`; neznámá cesta vrátí `undefined`. Případná duplicita by použila první index.

<a id="symbol-fe7b1aa60cb5d16c"></a>
### `menu.groups.itemWithStep`

**ID:** `SYMBOL-fe7b1aa60cb5d16c` · **Zdroj:** `Web-GlucoBite/web2/src/components/Lista.astro:19` až `19`.

```typescript
(p) => ({ ...p, krok: p.krok ? cisloKroku(p.cesta) : undefined })
```

**Strukturální kontrakt (samostatný ruční výklad, nikoli doslovně typovaná deklarace):**

```typescript
(p: PolozkaMenu) => { cesta: string; text: string; popis?: string; krok: number | undefined }
```

**Účel:** Připraví kopii viditelné položky menu s aktuálním číslem kroku nebo undefined.

**Vstupy:** Jediný parametr p podle PolozkaMenu: cesta: string, text: string, popis?: string, krok?: number. Přichází až po filtru viditelnaPolozka. Zachytí cisloKroku a přes něj kroky.

**Výstup:** Nový mělký objekt s vlastnostmi ...p a vlastní vlastností krok: number | undefined. Původní číselný obsah p.krok se nepřenáší jako výsledné číslo.

**Postup a větve:** p.krok slouží jen jako podmínka pravdivosti. Při pravdivé hodnotě volá cisloKroku(p.cesta), jinak použije undefined. 0 nebo chybějící příznak se tedy nečíslují; pravdivý příznak s cestou mimo kroky také skončí undefined. Původní vlastnost přepíše až po spread.

**Chyby a meze:** Nemá vlastní catch či normalizaci. Viditelnost položky ošetřil předchozí filtr základní cesty, ale lookup čísla používá původní přesnou cestu včetně fragmentu/query; příznak proto nezaručuje nalezené číslo.

**Volající a návaznosti:** map nad sk.polozky.filter(viditelnaPolozka) uvnitř menu.groups.prepare. Stejné připravené položky pak čtou desktopový i mobilní render linků.

**Vedlejší účinky:** Vytvoří nový objekt, původní položku ani MENU nepřepisuje. Ostatní vlastnosti přebírá mělkým spread; nejde o hlubokou kopii obecných vnořených struktur.

**Čas a souběh:** Synchronní v přípravě skupiny. Číslování není stav průchodu uživatele a nic neukládá mezi vyhodnoceními.

**Příklad a kontrola — LISTA5-04 (`NOT_EXECUTED`):** Hypotetická položka s cestou `/ukazka-d` a původním `krok: 9` dostane při seznamu z předchozího příkladu nové číslo `2`. Původní položka zůstává beze změny. `krok: 0` nebo chybějící příznak vede k vlastní vlastnosti `krok: undefined`.

## Modul `Web-GlucoBite/web2/src/scripts/lista.js`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `6e8bbcb69d5eb085ac06ff47dbddfc1e3a82b3acfba6c152b0d92832a59663f8`, 16 řádků (dávka U-26b; dřív revize `10d4cd9a9`). Na revizi `acd4e90` (1. 12. 2026) má soubor 19 řádků: prvních 16 je beze změny. Na konci přibyl příkaz, který tlačítku nabídky návodů Starlightu (`.sl-menu-button`) nastaví přístupný název „Kapitoly návodu“; vlastní funkci nemá.

<a id="symbol-26c82677b337f512"></a>
### `supliky`

**ID:** `SYMBOL-26c82677b337f512` · **Umístění:** `Web-GlucoBite/web2/src/scripts/lista.js:3`

```javascript
() =>
```

Vyhledá právě otevřené desktopové a vnější mobilní menu.

**Vstupy, výsledek, účinky a meze:** Při každém volání žádá `document.querySelectorAll(".gb-suplik[open], .gb-menu[open]")`. Výsledkem je současný seznam odpovídajících prvků; vnitřní `.gb-menu-skupina` sem nepatří. Používají oba globální listenery. Funkce sama menu neotevírá, nezavírá ani neposílá data.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-f2a0e40c0b485c12"></a>
### `callback#1`

**ID:** `SYMBOL-f2a0e40c0b485c12` · **Umístění:** `Web-GlucoBite/web2/src/scripts/lista.js:5`

```javascript
(e) =>
```

Po kliknutí mimo menu nebo na odkaz zavře otevřený kontejner.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-MENU-DOCUMENT-CLICK pro každý právě otevřený prvek testuje, zda obsahuje `e.target`, nebo zda `e.target.closest("a")` našel odkaz. Mimo prvek jej zavře; uvnitř zavře při odkazu a jinak ponechá. Nemá `preventDefault`, navigaci odkazu tedy sama neruší. Předpokládá cíl s metodou `closest`; nemá celkový catch. Skutečné nativní přepnutí details a výchozí akce prohlížeče nebyly modelovými prvky ověřené.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-83583ac9f4a1a4b5"></a>
### `callback#2`

**ID:** `SYMBOL-83583ac9f4a1a4b5` · **Umístění:** `Web-GlucoBite/web2/src/scripts/lista.js:10`

```javascript
(e) =>
```

Klávesou Escape zavře otevřená menu a zkusí vrátit fokus na summary.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-MENU-DOCUMENT-KEYDOWN ostatní klávesy ignoruje. Pro každý otevřený kontejner nastaví `open=false` a vyhledanému prvnímu `summary` zavolá `focus`, pokud existuje. Při více otevřených prvcích se fokus požádá postupně; modelový průchod končí posledním. Skript nevytváří past fokusu ani vlastní klávesnicovou navigaci šipkami. Jde o doplnění nativního HTML, skutečný prohlížečový fokus zůstává neověřený.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Modul `Web-GlucoBite/web2/src/stranky.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `64ea5779c11c300bdcfcf008de9ef54c4db75cb7c5f813cc9cf28f281e91fea9`, 301 řádků (dávka U-26b; dřív revize `10d4cd9a9`). Na revizi `acd4e90` (1. 12. 2026) má soubor 306 řádků; `bezKotvy` je na ř. 263 a `skupinaStranky` na ř. 265 (polohy karet se nepřepinovaly).

<a id="symbol-33c9b24aa95d212f"></a>
### `bezKotvy`

**ID:** `SYMBOL-33c9b24aa95d212f` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:260`

```typescript
(c: string) =>
```

Vrátí část cesty před prvním znakem fragmentu.

**Vstupy, výsledek, účinky a meze:** Přebírá řetězec a vrací `c.split("#")[0]`. Neodstraňuje query, koncové lomítko, příponu `.html` ani nekontroluje mapu. Používá se pro přiřazení položky skupině a pro posouzení její viditelnosti; původní href se tím nemění.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-4c8a571f5d375cd2"></a>
### `skupinaStranky`

**ID:** `SYMBOL-4c8a571f5d375cd2` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:262`

```typescript
(cesta: string): string | undefined =>
```

Určí skupinu menu pro zvýraznění aktuální stránky.

**Vstupy, výsledek, účinky a meze:** Přesné `/pomoc` a `/slovnicek` vrací `kontakt`; prefix `/jak-se-pocita` s lomítkem nebo koncem vrací `aplikace`; přesné `/navody` vrací `novy`. Jinak vybere první skupinu s položkou, jejíž cesta bez fragmentu přesně odpovídá vstupu; když žádná neodpovídá, vrací pro cestu začínající `/navody/aplikace/` skupinu `stavajici` a jinak `undefined`. Proto sdílená `/je-to-pro-me` patřila na revizi `10d4cd9a9` nejprve do O aplikaci, nikoli do Nový uživatel; na revizi `8d61f7d` totéž platí pro `/co-to-je`, na jehož `#cesta` tehdy odkazoval i Nový uživatel. Na revizi `0930da5` (25. 11. 2026) Nový uživatel položku `/co-to-je#cesta` nemá a `/co-to-je` (i s kotvami `#naklady` a `#verit`) je jen v O aplikaci. Návody `/navody/server/kontrola-serveru`, `/navody/server/vypadek-a-restart` a `/navody/server/udrzba` jsou na `0930da5` položkami Stávajícího uživatele, takže zvýrazní tuto skupinu; na `8d61f7d` v menu nebyly a nezvýrazňovaly žádnou. Na revizi `acd4e90` (1. 12. 2026) vrací funkce před hledáním v `MENU` skupinu `stavajici` výslovně pro sedm cest: `/navody/server/kontrola-serveru`, `/navody/server/vypadek-a-restart`, `/navody/server/aktualizace`, `/navody/server/udrzba`, `/navody/server/bezpecnost`, `/navody/server/stehovani` a `/navody/reseni-potizi`. Řešení potíží tak zvýrazní Stávajícího uživatele, i když bylo dřív i v Nový uživatel; tam ho na `acd4e90` nahradila položka `/navody/predani`. Neobsluhuje libovolné potomky ani sama nenormalizuje `.html` a lomítko. Volající `Lista` tyto dvě úpravy dělá předem. Jde o zvýraznění, nikoli autorizaci.

**Současný kód** (HEAD webu `8d61f7d`): Před pravidlem pro `/jak-se-pocita` vrací přesné `/forum` a cesty `/forum/` skupinu `forum` a cesty `/dokumentace/` a přesné `/ai-modely` skupinu `projekt`. Za ním vrací `aplikace` pro podstránky `/podporovana-zarizeni/` a přesné `/navody/rodice`. Kapitoly návodu k aplikaci mimo menu patří ke Stávajícímu uživateli.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-230bb904587e8579"></a>
### `skupinaStranky.callback#1`

**ID:** `SYMBOL-230bb904587e8579` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:271`

```typescript
(sk) =>
```

Najde první skupinu obsahující aktuální základní cestu.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-MENU-FIND-GROUP používá `sk.polozky.some(...)` nad pořadím `MENU`. První shoda ukončí vnější `find`. Nevylučuje skupiny podle produkční viditelnosti; přiřazuje téma, zatímco zobrazení řeší jiné funkce.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-964b6e4c7d315902"></a>
### `skupinaStranky.callback#1.callback#1`

**ID:** `SYMBOL-964b6e4c7d315902` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:271`

```typescript
(p) =>
```

Porovná základní cestu jedné položky s aktuální stránkou.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-MENU-MATCH-GROUP-LINK vrací `bezKotvy(p.cesta) === cesta`. Odstraňuje fragment pouze z položky, nikoli ze vstupní cesty. Query ani rodičovské prefixy tím neřeší. Používá ji vnitřní `some` hledání skupiny.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-cd3bc634d72d9fe3"></a>
### `viditelnaPolozka`

**ID:** `SYMBOL-cd3bc634d72d9fe3` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:275`

```typescript
(p: PolozkaMenu) =>
```

Rozhodne o zobrazení položky menu podle její cílové stránky.

**Vstupy, výsledek, účinky a meze:** Přebírá položku, odstraní fragment z její cesty a zavolá `viditelna`. Náhled tedy přijme i neznámý základ; produkce pouze mapovanou stránku se stavem `hotovo` (na revizi webu `9a19500` se zapnutým přepínačem `NAVRH_NA_WWW` i `navrh`). Vlastní existence fragmentu ani `brana` se nekontroluje. Cesta s query se nenormalizuje a nemusí odpovídat schválené mapě. Používá příprava skupin v `Lista`.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-623e0c4f59fb40a5"></a>
### `callback#1`

**ID:** `SYMBOL-623e0c4f59fb40a5` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:297`

```typescript
(sk) => (
```

Převede skupinu menu na sloupec společné patičky.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-FOOTER-FROM-MENU-GROUP vrací objekt s nadpisem `sk.text` a seznamem dvojic cesta/text. Katalog `PATICKA` obsahuje čtyři takto vytvořené sloupce a pátý Kontakt a právní. Žádná dostupnost se zde nefiltruje; to provádí komponenta patičky.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

<a id="symbol-2a53851aae3cd247"></a>
### `callback#1.callback#1`

**ID:** `SYMBOL-2a53851aae3cd247` · **Umístění:** `Web-GlucoBite/web2/src/stranky.ts:297`

```typescript
(p) =>
```

Převede položku menu na dvojici odkazu patičky.

**Vstupy, výsledek, účinky a meze:** Událost WEB2-FOOTER-FROM-MENU-LINK vrací `[p.cesta,p.text]`. Popis a číslo kroku nepřebírá; původní fragment zachová. Neprovádí navigaci, filtrování ani kontrolu cílové kotvy.

**Souvislosti:** [Současná navigace a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).
