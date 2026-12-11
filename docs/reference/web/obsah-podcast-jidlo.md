# Web: nabídka Obsah, podcast a současné karty

[Reference](../README.md) · [Technický kontext](../../technika/web-obsah-podcast-jidlo.md) · [Návod návštěvníka](../../uzivatel/informacni-web.md)

15 současných významových karet pěti modulů. Menu má 23 izolovaných kontrol událostí; dalších 13 kontrol se týká původních datových výrazů a zdrojových vazeb. Astro šablony nebyly vykresleny.

## Modul `Web-GlucoBite/src/components/Lista.astro`

<a id="symbol-f2d0b555fd4b63de"></a>
### `callback#1`

**ID:** `SYMBOL-f2d0b555fd4b63de` · **Umístění:** `Web-GlucoBite/src/components/Lista.astro:42`

```javascript
(o) =>
```

Vytvoří jeden odkaz v plovoucí nabídce Obsah.

**Vstupy, výsledek, účinky a meze:** Při sestavení přebírá položku pole obsah a vloží její href a text do odkazu. Pole obsahuje podmíněný podcast podle PODCAST_URL a trvalý odkaz #napady mezi novinkami projektu a pomocí. Celý details i skript se vkládají jen při kotvy=true; samotný callback nemění stav menu.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

## Modul `Web-GlucoBite/src/components/Podcast.astro`

<a id="symbol-2c19fb90c1ed5996"></a>
### `callback#1`

**ID:** `SYMBOL-2c19fb90c1ed5996` · **Umístění:** `Web-GlucoBite/src/components/Podcast.astro:31`

```javascript
(_, i) =>
```

Vytvoří jeden dekorativní sloupek vlny podcastu.

**Vstupy, výsledek, účinky a meze:** Array.from délky 28 předává index i; třída v0 až v6 se opakuje podle i % 7. Výška pochází z CSS, rodič má aria-hidden=true. Nejde o analýzu zvuku, přehrávač ani průběžné načítání.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

## Modul `Web-GlucoBite/src/components/Vyvoj.astro`

<a id="symbol-f9cfdd861678e6cb"></a>
### `callback#1`

**ID:** `SYMBOL-f9cfdd861678e6cb` · **Umístění:** `Web-GlucoBite/src/components/Vyvoj.astro:39`

```javascript
(r) =>
```

Vytvoří jeden řádek vysvětlení rolí při vývoji.

**Vstupy, výsledek, účinky a meze:** Vstup r z pevného pole role: ikona, kdo a co. Výsledkem je li s dekorativní ikonou a textem. Nespouští AI ani automatické testy; prezentuje redakční popis odpovědnosti.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-a7920aff48faa585"></a>
### `callback#2`

**ID:** `SYMBOL-a7920aff48faa585` · **Umístění:** `Web-GlucoBite/src/components/Vyvoj.astro:47`

```javascript
(c) =>
```

Vykreslí jednu pevnou statistiku vývoje pro větší displej.

**Vstupy, výsledek, účinky a meze:** Vstup c z cisla, b pro hodnota a span pro popis. Pole obsahuje počty deklarované k 16. říjnu, nikoli živý dotaz na Git nebo testy. Platnost vysvětluje společná poznamka.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-5acaf3eb6e8b5ade"></a>
### `callback#3`

**ID:** `SYMBOL-5acaf3eb6e8b5ade` · **Umístění:** `Web-GlucoBite/src/components/Vyvoj.astro:56`

```javascript
(c) =>
```

Vykreslí stejnou statistiku uvnitř rozbalovacího bloku.

**Vstupy, výsledek, účinky a meze:** Stejné cisla a poznamka jako u většího displeje. Volbu viditelné varianty řídí CSS; nejde o další nezávislé měření nebo součet.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

## Modul `Web-GlucoBite/src/pages/index.astro`

<a id="symbol-4153d63f2f30bf5a"></a>
### `callback#1`

**ID:** `SYMBOL-4153d63f2f30bf5a` · **Umístění:** `Web-GlucoBite/src/pages/index.astro:125`

```javascript
(rada) =>
```

Sestaví řádek základních nebo volitelných zařízení.

**Vstupy, výsledek, účinky a meze:** Mapuje dvě místní deklarace potreba nutne/volitelne, popisek a vysvětlení. Vnořený filtr vybere odpovídající skupiny. Výsledek vzniká při sestavení webu, nerozpoznává skutečný telefon návštěvníka.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-ef1727ec76a52612"></a>
### `callback#1.callback#1`

**ID:** `SYMBOL-ef1727ec76a52612` · **Umístění:** `Web-GlucoBite/src/pages/index.astro:129`

```javascript
(s) =>
```

Vybere skupiny zařízení se shodnou potřebností.

**Vstupy, výsledek, účinky a meze:** Přesné s.potreba === rada.potreba. Současná data mají tři nutné a dvě volitelné skupiny; neznámá hodnota se v těchto dvou řádcích neobjeví. Bez vedlejších účinků.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-d70b08f5fcc2ebf1"></a>
### `callback#1.callback#2`

**ID:** `SYMBOL-d70b08f5fcc2ebf1` · **Umístění:** `Web-GlucoBite/src/pages/index.astro:129`

```javascript
(skupina) =>
```

Sestaví kartu skupiny zařízení s vysvětlujícím tlačítkem.

**Vstupy, výsledek, účinky a meze:** Ikona, nadpis, seznam položek a případná poznámka/info. Info vytvoří data-dialog odkaz na lokální dialog; obsluhu poskytuje galerie.js. Samotné vykreslení nepotvrzuje připojení zařízení.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-31107f1884676da0"></a>
### `callback#1.callback#2.callback#1`

**ID:** `SYMBOL-31107f1884676da0` · **Umístění:** `Web-GlucoBite/src/pages/index.astro:133`

```javascript
(polozka) =>
```

Zobrazí text a značku jednoho zařízení.

**Vstupy, výsledek, účinky a meze:** CSS třída je polozka.stav; znak je křížek pouze pro přesné ne, jinak zaškrtnutí včetně info. Ikona má aria-hidden. Jde o redakční stav podpory, nikoli kontrolu kompatibility za běhu.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-490c6e99760e7df4"></a>
### `callback#2`

**ID:** `SYMBOL-490c6e99760e7df4` · **Umístění:** `Web-GlucoBite/src/pages/index.astro:201`

```javascript
(d) =>
```

Sestaví jednu ze čtyř přímo viditelných menších oblastí.

**Vstupy, výsledek, účinky a meze:** Mapuje maleDlazdice.slice(0,4): ikona, optional stitek, nadpis, text a optional info tlačítko. Třetí současná karta je Jídlo s AI s odkazem na dlg-ai. Textové vysvětlení neodesílá požadavek do AI.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-fbf6ceca0df602c1"></a>
### `callback#3`

**ID:** `SYMBOL-fbf6ceca0df602c1` · **Umístění:** `Web-GlucoBite/src/pages/index.astro:214`

```javascript
(d) =>
```

Sestaví jednu z dalších devíti oblastí pod rozbalením.

**Vstupy, výsledek, účinky a meze:** Mapuje maleDlazdice.slice(4) stejnými pravidly štítku a info jako úvodní část. Rozbalování poskytuje details; mapování nic nezapisuje ani nevyhodnocuje zdravotní údaje. V nynějších datech mezi těmito devíti kartami je Mini-aplikace a ciferník pro Garmin se štítkem Nově ciferník. Vlastní mapovací tělo se nezměnilo; odlišný obsah pochází ze změněné deklarace maleDlazdice.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

## Modul `Web-GlucoBite/src/scripts/menu.js`

<a id="symbol-b27af83ae4a4c11a"></a>
### `zavrit`

**ID:** `SYMBOL-b27af83ae4a4c11a` · **Umístění:** `Web-GlucoBite/src/scripts/menu.js:5`

```javascript
() =>
```

Zavře plovoucí nabídku odstraněním atributu open.

**Vstupy, výsledek, účinky a meze:** Bez parametrů; uzavírá menu zachycené při prvním querySelector. Nezabrání výchozí navigaci odkazu a samo nevrací focus. Používají jej všechny tři skupiny událostí.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-6e9a3c3b45653e5e"></a>
### `callback#1`

**ID:** `SYMBOL-6e9a3c3b45653e5e` · **Umístění:** `Web-GlucoBite/src/scripts/menu.js:6`

```javascript
(odkaz) =>
```

Připojí zavření k existujícímu odkazu nabídky.

**Vstupy, výsledek, účinky a meze:** QuerySelectorAll a při inicializaci vrací aktuální seznam. Callback přidá click listener zavrit. Později vložený odkaz není automaticky obsloužen; skript není dynamický správce obsahu.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-17b1c95a05e63b97"></a>
### `callback#2`

**ID:** `SYMBOL-17b1c95a05e63b97` · **Umístění:** `Web-GlucoBite/src/scripts/menu.js:7`

```javascript
(udalost) =>
```

Zavře otevřenou nabídku klávesou Escape a vrátí focus na její summary.

**Vstupy, výsledek, účinky a meze:** Document keydown; podmínka přesné Escape a menu.open. Zavře a optional summary.focus. Chybějící summary nezpůsobí chybu. Zavřená nabídka a ostatní klávesy jsou bez účinku; default klávesy se nepotlačuje.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).

<a id="symbol-526b7692ee4271a5"></a>
### `callback#3`

**ID:** `SYMBOL-526b7692ee4271a5` · **Umístění:** `Web-GlucoBite/src/scripts/menu.js:13`

```javascript
(udalost) =>
```

Zavře otevřenou nabídku při kliknutí mimo její DOM podstrom.

**Vstupy, výsledek, účinky a meze:** Document click; !menu.contains(udalost.target). Kliknutí uvnitř samo menu nezavře, jednotlivé odkazy mají vlastní listener. Vnější kliknutí nevynucuje focus. Listener nemá vlastní odpojení; inicializace očekává statickou stránku.

**Souvislosti:** [Kompozice, nastavení a hranice veřejného popisu](../../technika/web-obsah-podcast-jidlo.md), [celá webová architektura](../../technika/informacni-web.md).
