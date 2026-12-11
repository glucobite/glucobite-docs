# Reference přehledu funkcí webu2

[Reference](../README.md) · [Technický kontext](../../technika/web2-funkce.md) · [Čtení přehledu](../../uzivatel/web2-prehled-funkci.md)

16 aktuálních významových karet. Změněné položky mají přezkum zdrojů 0.34.0; nezměněné helpery zachovávají své datované důkazy. Nové anonymní pořadí se nepovažuje za novou identitu události. Skutečný render, telefon a veřejné nasazení tím nejsou potvrzené. [Aktuální rozsah](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/data/skupiny-funkci.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `fb4d45ffdf171a48176aaa2df5898d567075d5d0d4819df70fc64260fd134e2a`, 52 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-9e84476df80f6cc3"></a>
### `vyber`

**ID:** `SYMBOL-9e84476df80f6cc3` · **Umístění:** `Web-GlucoBite/web2/src/data/skupiny-funkci.ts:18`

```typescript
(...nazvy: string[]) =>
```

Vybere kanonické dlaždice v pořadí požadovaných názvů.

**Vstupy, výsledek, účinky a meze:** Vstup je libovolný počet přesných názvů. Pro každý použije první shodu v původním vse a vrátí původní objekt, nikoli kopii. Neexistující název vyhodí Error při sestavovacím načtení modulu. Prázdný vstup vrací []; opakované jméno lokálně dovolí. Statická deklarace SKUPINY tím skládá osm oblastí; globální jedinečnost kontroluje až závěrečná pojistka modulu. Nemění zdrojové pole a nic nenačítá ze sítě.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

<a id="symbol-7fc49467c76553d2"></a>
### `vyber.callback#1`

**ID:** `SYMBOL-7fc49467c76553d2` · **Umístění:** `Web-GlucoBite/web2/src/data/skupiny-funkci.ts:18`

```typescript
(n) =>
```

Převede jeden požadovaný název na existující objekt dlaždice.

**Vstupy, výsledek, účinky a meze:** Parametr n z rest argumentů helperu vyber použije ve vse.find. Událost WEB2-FEATURE-SELECT-TITLE. Při absenci vyhodí vysvětlující Error obsahující název, jinak vrátí tentýž objekt. Chyba ukončí mapování i načtení deklarace, žádný náhradní text nevytvoří.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

<a id="symbol-0f57b19c09d42869"></a>
### `vyber.callback#1.callback#1`

**ID:** `SYMBOL-0f57b19c09d42869` · **Umístění:** `Web-GlucoBite/web2/src/data/skupiny-funkci.ts:19`

```typescript
(x) =>
```

Porovná název kandidáta s přesným požadovaným názvem.

**Vstupy, výsledek, účinky a meze:** Vstup x je jedna dlaždice z vse. Vrací x.nadpis===n, bez změny velikosti písmen, diakritiky nebo normalizace. Událost WEB2-FEATURE-MATCH-TITLE. find ukončí hledání na první shodě; samotný callback nemá vedlejší účinky.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

<a id="symbol-dc2ae17e6288f49e"></a>
### `callback#1`

**ID:** `SYMBOL-dc2ae17e6288f49e` · **Umístění:** `Web-GlucoBite/web2/src/data/skupiny-funkci.ts:49`

```typescript
(s) =>
```

Rozbalí jednu oblast na seznam použitých názvů pro kontrolu úplnosti.

**Vstupy, výsledek, účinky a meze:** Parametr s je záznam SKUPINY, výsledek s.dlazdice.map tvoří vstup flatMap. Událost WEB2-FEATURE-COVERAGE-GROUP. Všechna jména se následně porovnají délkou a Set s délkou vse. Pojistka se vykonává při importu; nedokládá funkčnost zařízení ani dostupnost na nasazeném webu.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

<a id="symbol-bc13d8c3b954d1dc"></a>
### `callback#1.callback#1`

**ID:** `SYMBOL-bc13d8c3b954d1dc` · **Umístění:** `Web-GlucoBite/web2/src/data/skupiny-funkci.ts:49`

```typescript
(d) =>
```

Získá název jedné zařazené dlaždice pro součet a množinu.

**Vstupy, výsledek, účinky a meze:** Parametr d z pole s.dlazdice vrátí d.nadpis. Událost WEB2-FEATURE-COVERAGE-TITLE. Nesrovnává obsah textů ani odkazy, nepřevádí názvy na ID a neopravuje duplicity; rozhodnutí o chybě je mimo callback v závěru modulu.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

## Modul `Web-GlucoBite/web2/src/components/Dlazdice.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `83e05e1d55e15262df8bd55593b1ef769e0218ce07754a27bf838375b342999f`, 40 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-46e7de6e4d1f6c08"></a>
### `callback#1`

**ID:** `SYMBOL-46e7de6e4d1f6c08` · **Umístění:** `Web-GlucoBite/web2/src/components/Dlazdice.astro:7`

```typescript
(d) =>
```

Vybere dlaždice s neprázdnou pravdivou barvou do velké skupiny.

**Vstupy, výsledek, účinky a meze:** Parametr d vrátí d.barva jako predikát filter. Událost WEB2-TILE-FILTER-LARGE. Neověřuje povolený název CSS barvy ani html; běžná JavaScript pravdivost rozhoduje. Pole je povinné, chybějící dlazdice vyhodí při filter chybu. Velké a malé skupiny se vykreslí odděleně; pořadí uvnitř skupiny je zachované.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

<a id="symbol-a01f1e4546825c31"></a>
### `callback#2`

**ID:** `SYMBOL-a01f1e4546825c31` · **Umístění:** `Web-GlucoBite/web2/src/components/Dlazdice.astro:8`

```typescript
(d) =>
```

Vybere dlaždice bez pravdivé barvy do malé skupiny.

**Vstupy, výsledek, účinky a meze:** Parametr d vrací !d.barva. Událost WEB2-TILE-FILTER-SMALL. Prázdný string, null či chybějící barva patří sem; není to kontrola velikosti textu. Původní frontmatter se vykonal se současnými daty i syntetickými okraji. Samotné JSX malé karty zůstalo zdrojově ověřené.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

<a id="symbol-407f19c6237f73dd"></a>
### `callback#3`

**ID:** `SYMBOL-407f19c6237f73dd` · **Umístění:** `Web-GlucoBite/web2/src/components/Dlazdice.astro:13`

```typescript
(d) =>
```

Vloží velkou kartu s ikonou, titulkem a volitelně HTML textem.

**Vstupy, výsledek, účinky a meze:** Parametr d z velke určí barva-* třídu, štítek a ikonu. Při d.html předá lokální d.text do set:html, jinak do textového výrazu. V této větvi se nevkládá d.info odkaz. Událost WEB2-TILE-RENDER-LARGE. Není zde sanitizer; současný vstup je vlastní statický zdroj. Nelze sem bez dalšího přenést nedůvěryhodný uživatelský obsah. Skutečný render ani bezpečnost pro jiný zdroj nebyly vykonané.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

<a id="symbol-8b3873b47d8abfc5"></a>
### `callback#4`

**ID:** `SYMBOL-8b3873b47d8abfc5` · **Umístění:** `Web-GlucoBite/web2/src/components/Dlazdice.astro:29`

```typescript
(d) =>
```

Vloží malou textovou kartu s volitelným odkazem na podrobnosti.

**Vstupy, výsledek, účinky a meze:** Parametr d z male vloží ikonu, případný štítek, titulek a text vždy textovým výrazem, i kdyby html bylo true. Při d.info použije INFO_ODKAZ[d.info.dialog]; neznámý klíč nemá vlastní náhradní cíl ani chybu. Událost WEB2-TILE-RENDER-SMALL. Původní JSX byl přezkoumán jen ve zdroji, bez otevření prohlížeče.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

## Modul `Web-GlucoBite/web2/src/data/funkce.ts`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `af8bf4d3c96c9552aad2017a8185c7c2db6375be0205d00a9df82cc091df0b94`, 29 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-9d17fab83555f0a9"></a>
### `main.feature_data`

**ID:** `SYMBOL-9d17fab83555f0a9` · **Umístění:** `Web-GlucoBite/web2/src/data/funkce.ts:1`

```typescript
main.feature_data (source data/markup logical unit)
```

Sdílí redakční zařízení, malé dlaždice a směrování vysvětlujících odkazů.

**Vstupy, výsledek, účinky a meze:** Na revizi `10d4cd9a9` tvořilo pět skupin zařízení a 13 malých dlaždic pevná data bez detekce zařízení a INFO_ODKAZ mapoval šest starších dlg klíčů: senzory/inzulin/nositelné/server/iPhone do místních # kapitol na /je-to-pro-me, AI do /co-to-je#vic-ai. Odkaz obsahuje kanonickou cestu a fragment, nikoli jen samotný fragment. Správnost umístění proto závisí na kontextu volající stránky; žádný validátor neověří cílové ID. Typy nejsou runtime validátory. Garmin dlaždice se nyní jmenuje Mini-aplikace a ciferník pro Garmin a má štítek Nově ciferník. Stejný přesný název používá výběr hodinkové skupiny; zůstává třináct malých dlaždic. Popis výslovně ponechává upozornění v telefonu.

**Současný kód** (HEAD webu `8d61f7d`): Karty zařízení `skupinyZarizeni` jsou zrušené (zařízení jsou jen na `/podporovana-zarizeni`). `INFO_ODKAZ` má jediný klíč `dlg-ai` → `/co-to-je#vic-ai`. Malé dlaždice mají upravené texty (prostřik pera a doplnění dávky bez množství; upozornění, hodinky a tělo).

**Souvislosti:** [Současná struktura a dostupnost](../../technika/web2-navigace.md), [postup čtenáře](../../uzivatel/web2-pruvodce.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-web2-struktura-034-20261023).

## Modul `Web-GlucoBite/web2/src/components/SyntetickySnimek.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `1bcf4bf5421c81888c63250ab08e780ec0e25450cbe5a367d6f60e17c60ccf1a`, 11 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-31664046ab14ba0f"></a>
### `main.placeholder`

**ID:** `SYMBOL-31664046ab14ba0f` · **Umístění:** `Web-GlucoBite/web2/src/components/SyntetickySnimek.astro:1`

```typescript
main.placeholder (source data/markup logical unit)
```

Vloží výslovně označené místo pro budoucí syntetický snímek.

**Vstupy, výsledek, účinky a meze:** Volitelný co pouze rozšíří popisek, při nepravdivé hodnotě se dovětek vynechá. Výstup je figure s ikonou a data-snimek=pripravuji, bez img, souboru fotografie či dat pacienta. /funkce jej používá jednou po první oblasti s obecným popiskem. Nejde o hotový snímek a samostatný render nebyl vykonaný.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

## Modul `Web-GlucoBite/web2/src/components/UvodStranky.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `24a74baf170ac8ff9139cf9f74827e1728f2d8ee47c3dc6c08153bf0edbfe17d`, 12 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-a928de2d9973e5ec"></a>
### `main.intro`

**ID:** `SYMBOL-a928de2d9973e5ec` · **Umístění:** `Web-GlucoBite/web2/src/components/UvodStranky.astro:1`

```typescript
main.intro (source data/markup logical unit)
```

Vytvoří společné záhlaví vlastní stránky s jedním hlavním nadpisem.

**Vstupy, výsledek, účinky a meze:** Povinný titulek se vloží do h1; volitelný pravdivý nadpisek do odstavce. Textový úvod obalí odstavcem jen pokud Astro.slots.has(default). Používá stránka Funkce i ostatní vlastní stránky. Nevymýšlí metadata stranka, neověřuje vydání ani obsah slotu; jde o zdrojově posouzenou šablonu bez skutečného vykreslení.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/InfoAi.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `f287c08b1b46f879e78a22ae8d77182cb1070685aad7ccf7d21c7673fb1ee49e`, 58 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-09602eefaec8b908"></a>
### `main.info_ai`

**ID:** `SYMBOL-09602eefaec8b908` · **Umístění:** `Web-GlucoBite/web2/src/components/sekce/InfoAi.astro:1`

```typescript
main.info_ai (source data/markup logical unit)
```

Vypíše rozšířený redakční popis Jídla s AI a jeho hranic.

**Vstupy, výsledek, účinky a meze:** Bez props, formuláře či skriptu, pevný section info-ai a nadpis dlg-ai-h. Stránka Funkce jej vkládá do rozbalení vic-ai. Popisuje přihlášení, katalog před AI, odhad, lidské potvrzení, oddělení návrhu dávky a příklady odesílaných dat. Text neprovádí přihlášení, výživovou validaci ani omezení dotazů. Převzetí této šablony neověřuje aktuální obchodní podmínky poskytovatele, tvrzení o všech zdravotních údajích ani úplnost obnovy; konkrétní chování aplikace vysvětlují ověřené návody asistenta a Jídla s AI. Jen statické posouzení.

**Současný kód** (HEAD webu `8d61f7d`): Přibyl odstavec, že odhad dělá ChatGPT od OpenAI, ne model GlucoBite, a že vlastní modely GlucoBite se teprve vyvíjejí a v aplikaci nejsou (odkaz na `/ai-modely`). Žádná stránka na HEAD komponentu nevkládá.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/InfoInzulin.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `b70bd29d2017ff8cbf34ae9ab24544ff3a042d9f373d426a7bcd90c71788c874`, 30 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-abfd8c2e47c86368"></a>
### `main.info_pen`

**ID:** `SYMBOL-abfd8c2e47c86368` · **Umístění:** `Web-GlucoBite/web2/src/components/sekce/InfoInzulin.astro:1`

```typescript
main.info_pen (source data/markup logical unit)
```

Vysvětlí v informačním webu rozdíl mezi načtením pera a ručním zápisem.

**Vstupy, výsledek, účinky a meze:** Bez props a vykonávaného připojení. Pevný section info-inzulin a dlg-inzulin-h; /funkce jej vkládá do vic-inzulin. Text jmenuje NovoPen 6/Echo Plus, ruční zápis jiných per a absenci importu pumpy. Kontaktní mailto je odkaz, neposílá zprávu ani nevyjednává testování. Šablona sama nečte NFC či data pumpy; skutečný postup má samostatnou příručku. Jen zdrojová kontrola textu a vazeb.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/InfoNositelne.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `492c47dbc446c6c969040299eeafd37c22aafec4eac3709690cbf304f7fe44b5`, 28 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-8cdb4e4c6a6dde30"></a>
### `main.info_wearable`

**ID:** `SYMBOL-8cdb4e4c6a6dde30` · **Umístění:** `Web-GlucoBite/web2/src/components/sekce/InfoNositelne.astro:1`

```typescript
main.info_wearable (source data/markup logical unit)
```

Vysvětlí tři redakčně uvedené cesty nositelných zařízení.

**Vstupy, výsledek, účinky a meze:** Pevný text bez props či přímého API volání, section info-nositelne/dlg-nositelne-h, vložený ve vic-nositelne. Rozlišuje Health Connect od přímých Garmin/Oura cest a uvádí volitelnost. Dostupnost dat z konkrétní cizí aplikace, udělená oprávnění nebo aktuální čerstvost se zde nezjišťují. Odkaz na e-mail nic automaticky neodesílá. Pro podporované datové typy a chyby slouží příručky daných integrací. Jen zdrojové ověření. Doplněný Garmin odstavec nyní uvádí i ciferník s grafem, který čerpá z mini-aplikace pro hodinky; tento text sám neprovádí párování ani nový přenos dat.

**Současný kód** (HEAD webu `8d61f7d`): Garmin odstavec uvádí widget a ciferník pro většinu novějších hodinek Garmin (69 modelů), všechny vyzkoušené v simulátoru a dva modely na skutečných hodinkách, a odkazuje na `/podporovana-zarizeni/hodinky`. Komponentu vkládá `/podporovana-zarizeni` v rozbalení `#vic-nositelne`.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

## Modul `Web-GlucoBite/web2/src/components/sekce/InfoSenzory.astro`

**Dokumentovaný stav:** polohy a otisk karet podle kódu webu na revizi `8d61f7d` (25. 11. 2026): SHA-256 `ccc0487d883fed265f59d058f3212a928d203fe62424a4ea72dbd5993338ae14`, 36 řádků (dávka U-26b; dřív revize `10d4cd9a9`).

<a id="symbol-def920560946bc76"></a>
### `main.info_sensor`

**ID:** `SYMBOL-def920560946bc76` · **Umístění:** `Web-GlucoBite/web2/src/components/sekce/InfoSenzory.astro:1`

```typescript
main.info_sensor (source data/markup logical unit)
```

Vysvětlí v informačním webu rozsah senzorů a možnost domluvy dalšího testování.

**Vstupy, výsledek, účinky a meze:** Bez props, section info-senzory/dlg-senzory-h uvnitř vic-senzory. Pevný redakční text uvádí Dexcom, Libre a Syai (Syai přes oficiální aplikaci Syai ve stejném telefonu, vyzkoušený po celou dobu nošení jednoho senzoru) a připravenost zkoumat další zařízení. Není to registrace ovladače, spojení se senzorem ani potvrzení podpory jiného modelu. Odkaz mailto vyžaduje samostatné odeslání v poštovním klientu. Skutečná konfigurace a datová cesta patří do ověřených senzorových návodů; tento blok byl jen zdrojově posouzen.

**Souvislosti:** [Datový tok a hranice](../../technika/web2-funkce.md), [čtenářský postup](../../uzivatel/web2-prehled-funkci.md), [důkazy](../../vyvoj/overeni-dokumentace.md#overeni-web2-funkce-20261023).

## Nové symboly mimo zmrazený inventář (HEAD webu `8d61f7d`)

Soubory nemají identitu ve zmrazeném inventáři ani záznam v registrech symbolů; většina přibyla po revizi `10d4cd9a9` (dávka U-26b, 25. 11. 2026). Karty jen popisují kód na HEAD webu `8d61f7d`.

<a id="novy-symbol-web2-src-pages-co-umi-astro"></a>
### Nový symbol mimo zmrazený inventář: `co-umi.astro`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/pages/co-umi.astro:1–46` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `30677670d51699f2be47146bff5be673301f1b836807a9df577c836b2995e8e1`

Stránka `/co-umi` (18. 11. 2026, stav návrh) nese úplný seznam funkcí, který dřív natahoval `/co-to-je`. Vkládá `StromFunkci` s daty `vsechny-funkce.mjs`, uvádí počet funkcí a typů upozornění a datum a verzi ověření proti kódu z dat. Kotvy oblastí `#vse-…` platí jen v rámci stránky.

<a id="novy-symbol-web2-src-components-stromfunkci-astro"></a>
### Nový symbol mimo zmrazený inventář: `StromFunkci.astro`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/components/StromFunkci.astro:1–108` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `0cdd89ce7d1d160a711737a82e74fa1d6cb89c7fa5c166d4183475383b9adfb9`

Rozbalovací strom úplného seznamu funkcí z nativních `details`/`summary`: funguje bez JavaScriptu i z klávesnice. Tlačítka Rozbalit vše a Sbalit vše odkryje až skript `strom-funkci.js`. Kategorie mají ikonu, shrnutí, počet funkcí, podkategorie, seznam toho, co aplikace neumí, a u upozornění tabulku typů a kanálů oznámení. Styly `.gb-strom-…` v `global.css`.

<a id="novy-symbol-web2-src-data-vsechny-funkce-mjs"></a>
### Nový symbol mimo zmrazený inventář: `vsechny-funkce.mjs a vsechny-funkce/*.mjs`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/data/vsechny-funkce.mjs:1–40` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `10d6f4e6647331a5c307a69fafab11cf045be0dabca6711c7e696f2a068d17ad`

Data úplného seznamu funkcí: jedenáct kategorií ze šesti modulů složky `vsechny-funkce/` (glykémie, inzulin a návrh dávky, jídlo, upozornění, nositelná zařízení a tělo, statistiky, deník, účet a server). Exportuje `KATEGORIE`, `OVERENO` (17. 11. 2026, aplikace 1.46.1), počty funkcí, typů a kanálů oznámení a pomocné `pocetFunkci` a `slovoFunkce`. Podle komentáře je každá položka dohledaná v kódu aplikace; ověřený je kód, ne chování na telefonu. Na revizi `acd4e90` (1. 12. 2026) se změnily texty čtyř položek ve třech modulech, `OVERENO` zůstává. Alarm nízké glykémie popisuje přepínač „Alarm nízké glykémie hraje dokola“: výchozí je vypnutý, funguje jen se zapnutým „Hypo alarm přebije režim Nerušit“ a zvuk se opakuje nejdéle 5 minut. Štítek poslední synchronizace otevírá panel Synchronizace s tlačítkem „Zkusit odeslat znovu“. Dočasná deaktivace účtu uvádí, že data zůstanou, že účet znovu zpřístupní správce serveru, a cituje hlášku aplikace při přihlášení. Záložní čtení na serveru platí jen, dokud hodnoty do cloudu posílá zapnuté zařízení s aplikací senzoru.

<a id="novy-symbol-web2-src-components-znackapro-astro"></a>
### Nový symbol mimo zmrazený inventář: `ZnackaPro.astro`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `Web-GlucoBite/web2/src/components/ZnackaPro.astro:1–18` (HEAD webu `8d61f7d`) · **SHA-256 souboru:** `34ea5cb81f0c3321e829aedefa5684eded12e50f3dcf0eff0bccaa871164249e`

Kulatá dekorativní značka (`aria-hidden`) s čárovou ikonou SVG podle propu `druh` (ano, částečně, ne, telefon, senzor, server, volitelné, není); barvy dávají třídy `gb-zn-…` v `global.css`. Na HEAD webu `8d61f7d` ji žádná stránka nevkládá.


## Odkazy na vyřazené identifikátory

<a id="symbol-b6daea48f8a9f082"></a>
<a id="symbol-ba23b3b029376d8f"></a>

Tyto identifikátory už nejsou součástí aktuální implementace. Současné stránky a události mají [novou referenci](web2-struktura.md) a [společný navigační kontext](../../technika/web2-navigace.md). Staré postupy a jejich důkazy zůstávají pouze v interní historii.
