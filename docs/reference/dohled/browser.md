# Reference ovládání a trendů v prohlížeči

[Reference](../README.md) · [Ovládání dohledu](../../dohled/ovladani.md) · [Technický výklad](../../technika/dohled-prohlizec.md)

Vlastník: vývoj dohledu. Platnost podle [vydání](../../zmeny/vydani.md). Celý dashboard.js:34 symbolů včetně událostí a callbacků;97 izolovaných kontrol. Nejde o vizuální ani přihlášený průchod skutečným prohlížečem.

## Modul `admin-dashboard/app/static/dashboard.js`

<a id="symbol-b1bf1fc637c387eb"></a>
### `initialize`

**ID:** `SYMBOL-b1bf1fc637c387eb` · **Umístění:** `admin-dashboard/app/static/dashboard.js:3`

```javascript
() =>
```

Propojí ovládání, časy, trendy a stav horního pruhu po načtení dokumentu.

**Vstupy, výsledek, účinky a meze:** Bez parametrů; jednorázové IIFE čte DOM a JSON dashboard-policy vložený base.html z policy.browser_policy. Chybějící element nebo syntakticky vadný JSON znamená návrat bez dalších kroků; tvar úspěšně parsovaného JSON se nevaliduje. Zkopíruje pět polí do Object.freeze (množiny nejsou hluboce zmrazené); healthyStates nevyužije, shadowStallCycles převezme, ale nepoužije. Postupně upraví absolutní a relativní čas, nastaví obnovu, schránku, trendy a souhrn platformy. Neprovádí fetch ani HTTP vyhodnocení backendu. Chyba místního úložiště nebo pozdější neošetřená chyba přeruší zbytek inicializace; již založený časovač může zůstat.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-004924410ec44a58"></a>
### `pragueTime.formatNode`

**ID:** `SYMBOL-004924410ec44a58` · **Umístění:** `admin-dashboard/app/static/dashboard.js:22`

```javascript
(node) =>
```

Převede jeden absolutní čas na český čas v Praze.

**Vstupy, výsledek, účinky a meze:** Callback forEach nad .js-prague-time mimo .js-relative-time. Vstup node.dateTime parsuje Date; platný okamžik zapisuje textContent přes Intl.DateTimeFormat cs-CZ/Europe/Prague s medium dateStyle i timeStyle, neplatný ponechá původní text. Neupravuje datetime ani title, ignoruje data-time-style. Letní a zimní posun jsou vlastností Intl databáze; bez offsetu závisí vstupní interpretace Date na prostředí.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-f2a66dc6f3e6934a"></a>
### `timezone.findAbbreviation`

**ID:** `SYMBOL-f2a66dc6f3e6934a` · **Umístění:** `admin-dashboard/app/static/dashboard.js:31`

```javascript
(part) =>
```

Najde zkratku současné pražské časové zóny.

**Vstupy, výsledek, účinky a meze:** Predikát find nad Intl.formatToParts aktuálního času. Vrací true pouze pro type=timeZoneName; inicializace použije value prvního nálezu, jinak Europe/Prague. Zkratka v liště odpovídá okamžiku otevření stránky, nikoli datu každého historického bodu.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-c719be1bcec6df53"></a>
### `timezone.writeLabel`

**ID:** `SYMBOL-c719be1bcec6df53` · **Umístění:** `admin-dashboard/app/static/dashboard.js:35`

```javascript
(node) =>
```

Zapíše společný popisek časové zóny do lišty a patičky.

**Vstupy, výsledek, účinky a meze:** forEach nad dvojicí timezone-label/footer-timezone po filter(Boolean). Zapisuje textContent vytvořený jednou při inicializaci; chybějící element je vynechán. Nemění časová data ani nezakládá aktualizační časovač zkratky.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-ebc13b38f79f257b"></a>
### `updateRelative`

**ID:** `SYMBOL-ebc13b38f79f257b` · **Umístění:** `admin-dashboard/app/static/dashboard.js:38`

```javascript
() =>
```

Obnoví text stáří všech dříve nalezených relativních časů.

**Vstupy, výsledek, účinky a meze:** Bez parametrů uzavírá pole relativeNodes pořízené při startu. Volá formátovací callback pro každý element hned a poté každou sekundu přes setInterval. Nenačítá nové podklady ani znovu nehledá dodatečně přidané elementy; vykonává se jen v otevřeném dokumentu.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-29edfeec76224a2f"></a>
### `updateRelative.formatNode`

**ID:** `SYMBOL-29edfeec76224a2f` · **Umístění:** `admin-dashboard/app/static/dashboard.js:38`

```javascript
(node) =>
```

Převede rozdíl času stažení a nynějška na sekundy, minuty nebo hodiny.

**Vstupy, výsledek, účinky a meze:** Vstup node.dateTime; seconds=max(0,floor((Date.now−Date(value))/1000)). Pod 60 vypíše sekundy, pod 3600 celé minuty, jinak celé hodiny, bez přechodu na dny. Budoucí datum dává nulu. Neplatné datum není zachyceno: výsledný text je před NaN h. Mění pouze textContent.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-3744e00c5da1618d"></a>
### `configure`

**ID:** `SYMBOL-3744e00c5da1618d` · **Umístění:** `admin-dashboard/app/static/dashboard.js:52`

```javascript
() =>
```

Zapne nebo zruší pravidelné obnovení celé stránky a uloží volbu.

**Vstupy, výsledek, účinky a meze:** Uzavírá checkbox, refreshTimer a místní klíč glucobite-dashboard-auto-refresh. Nejprve ruší existující interval, při checked vytvoří nový s policy.autoRefreshMs, jinak nastaví null; nakonec ukládá on/off. Volá se při inicializaci i změně checkboxu. Počáteční čtení uznává výhradně text on. Chyby getItem/setItem se neodchytávají. Uložení je pro daný origin/profil prohlížeče, ne serverový účet.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-79be0036f7f20fc8"></a>
### `configure.reload`

**ID:** `SYMBOL-79be0036f7f20fc8` · **Umístění:** `admin-dashboard/app/static/dashboard.js:54`

```javascript
() =>
```

Po intervalu požádá prohlížeč o obnovení aktuální adresy.

**Vstupy, výsledek, účinky a meze:** Bez parametrů; callback setInterval volá window.location.reload(). Zachovává aktuální URL včetně query. Jde o celé načtení stránky a nový požadavek serverové relace, nikoli o lokální přepočet nebo serverový alarm. Uspávání karty může časování omezit.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-9838644d1c4561df"></a>
### `copyCommand.bind`

**ID:** `SYMBOL-9838644d1c4561df` · **Umístění:** `admin-dashboard/app/static/dashboard.js:61`

```javascript
(button) =>
```

Připojí obsluhu kopírování k jednomu označenému tlačítku.

**Vstupy, výsledek, účinky a meze:** forEach nad .copy-command[data-copy-target] přidá asynchronní click listener, který uzavírá button. Kopírování nezačne při pouhém vykreslení; skript nepřipojuje delegovaný listener pro později přidaná tlačítka.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-0c3b59cb4637afcd"></a>
### `copyCommand.click`

**ID:** `SYMBOL-0c3b59cb4637afcd` · **Umístění:** `admin-dashboard/app/static/dashboard.js:62`

```javascript
async () =>
```

Zkopíruje text označeného příkazu do schránky bez jeho spuštění.

**Vstupy, výsledek, účinky a meze:** Po kliknutí vyhledá id z button.dataset.copyTarget. Chybějící cíl nebo navigator.clipboard → Označ text ručně a okamžitý návrat bez resetu popisku. Jinak await writeText(target.textContent): úspěch Zkopírováno, výjimka Označ text ručně. V obou těchto větvích nastaví reset po 2500 ms. Každé kliknutí má vlastní pokus/timeout, bez zámku či vypnutí tlačítka; nespouští shell ani síť.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-0d6836c7e6e264e1"></a>
### `copyCommand.resetLabel`

**ID:** `SYMBOL-0d6836c7e6e264e1` · **Umístění:** `admin-dashboard/app/static/dashboard.js:74`

```javascript
() =>
```

Vrátí běžný text tlačítka po pokusu o zápis do schránky.

**Vstupy, výsledek, účinky a meze:** Callback setTimeout po 2500 ms zapisuje Kopírovat. Nemění schránku ani výsledek kopírování; více rychlých kliknutí může mít více nezávislých resetů.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-c65cc0ce7165b2d8"></a>
### `readJson`

**ID:** `SYMBOL-c65cc0ce7165b2d8` · **Umístění:** `admin-dashboard/app/static/dashboard.js:78`

```javascript
(id) =>
```

Přečte vloženou datovou řadu, pokud existuje a obsahuje platný JSON.

**Vstupy, výsledek, účinky a meze:** id:string → výsledek JSON.parse nebo null při chybějícím elementu/syntaktické chybě. Tvar ani typ neověřuje: platný scalar se vrátí stejně jako pole. Volá se pro shadow-comparison-data a accounts-comparison-data; další spotřebitelé teprve používají Array.isArray. Žádná síť ani modifikace DOM.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-5257dfdb17048254"></a>
### `dated`

**ID:** `SYMBOL-5257dfdb17048254` · **Umístění:** `admin-dashboard/app/static/dashboard.js:84`

```javascript
(points) =>
```

Vytvoří časově seřazené kopie bodů pro srovnání období.

**Vstupy, výsledek, účinky a meze:** points musí být pole. Filtruje falsy body a falsy as_of, z prvních deseti znaků as_of vytvoří poledne UTC, vyřadí neplatný Date a seřadí vzestupně. Čas a offset původního as_of při tomto denním zařazení ignoruje; duplicitní dny neslučuje, nevyplňuje mezery. Truthy neřetězcové as_of může vyhodit TypeError v slice. Vstupní objekty nemění; nové kopie získají _date. Používá splitWindows.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-b4f6da8b105774a0"></a>
### `dated.hasDay`

**ID:** `SYMBOL-b4f6da8b105774a0` · **Umístění:** `admin-dashboard/app/static/dashboard.js:85`

```javascript
(point) =>
```

Vyřadí prázdné body a body bez neprázdného as_of.

**Vstupy, výsledek, účinky a meze:** Predikát filter vrací point && point.as_of. Není to validace typu řetězce ani kalendářního data; číselné truthy as_of tím projde do následujícího kroku.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-c7e98590792fd9e4"></a>
### `dated.makeDate`

**ID:** `SYMBOL-c7e98590792fd9e4` · **Umístění:** `admin-dashboard/app/static/dashboard.js:86`

```javascript
(point) => (
```

Připojí k bodu denní okamžik v poledne UTC.

**Vstupy, výsledek, účinky a meze:** Map vrací nový objekt {...point,_date:new Date(first10+T12:00:00Z)}. Z původní časové značky bere textové datum, nepřepočítává jeho offset do UTC/Prahy. Pole zdrojového bodu zachová; neřetězcové as_of selže.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-8a52fae715cc56b3"></a>
### `dated.validDate`

**ID:** `SYMBOL-8a52fae715cc56b3` · **Umístění:** `admin-dashboard/app/static/dashboard.js:87`

```javascript
(point) =>
```

Ponechá pouze body s parsovatelným pomocným datem.

**Vstupy, výsledek, účinky a meze:** Filter neguje Number.isNaN(point._date.getTime()). Nekontroluje původní délku, úplnost ISO ani jedinečnost dne; používá již vytvořený Date.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-7c8c22a9569d1e72"></a>
### `dated.sort`

**ID:** `SYMBOL-7c8c22a9569d1e72` · **Umístění:** `admin-dashboard/app/static/dashboard.js:88`

```javascript
(a, b) =>
```

Seřadí nové body od nejstaršího dne k nejnovějšímu.

**Vstupy, výsledek, účinky a meze:** Komparátor sort odečte a._date−b._date; shodné datum vrací nulu. Neprovádí deduplikaci ani výběr poslední revize. Řadí nové pole vzniklé map/filter.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-ac09cf050fe03df6"></a>
### `splitWindows`

**ID:** `SYMBOL-ac09cf050fe03df6` · **Umístění:** `admin-dashboard/app/static/dashboard.js:90`

```javascript
(points, days) =>
```

Rozdělí body do dvou sousedních kalendářních oken končících posledním dostupným dnem.

**Vstupy, výsledek, účinky a meze:** points,days:int≥1 → {current,previous}, jinak null pro neplatné days nebo žádný platný bod. Po dated je end poslední den; currentStart=end−(days−1), previousEnd=currentStart−1, previousStart=previousEnd−(days−1), vše pomocí UTC data. Obě hranice každého okna jsou včetně. Starší body vypadnou; budoucí vůči dnešku nejsou vyloučeny. Nevyžaduje plný počet dnů a nevztahuje end k hodinám počítače. Používá metricDelta i lokální detektor párování.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-da28b838783c4f17"></a>
### `splitWindows.current`

**ID:** `SYMBOL-da28b838783c4f17` · **Umístění:** `admin-dashboard/app/static/dashboard.js:98`

```javascript
(p) =>
```

Vybere body uvnitř současného srovnávacího okna.

**Vstupy, výsledek, účinky a meze:** Predikát filter používá _date>=currentStart && _date<=end. Hranice jsou včetně, mezery se nedoplňují a více bodů stejného dne zůstane.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-6d5df771c2dd346e"></a>
### `splitWindows.previous`

**ID:** `SYMBOL-6d5df771c2dd346e` · **Umístění:** `admin-dashboard/app/static/dashboard.js:99`

```javascript
(p) =>
```

Vybere body do bezprostředně předcházejícího okna stejné délky.

**Vstupy, výsledek, účinky a meze:** Predikát filter používá _date>=previousStart && _date<=previousEnd, obě hranice včetně. S aktuálním oknem se nepřekrývá; nevyžaduje shodné množství pozorování.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-5142fd5d3d304581"></a>
### `finiteValues`

**ID:** `SYMBOL-5142fd5d3d304581` · **Umístění:** `admin-dashboard/app/static/dashboard.js:107`

```javascript
(rows, key) =>
```

Vybere výhradně konečné číselné hodnoty požadované metriky.

**Vstupy, výsledek, účinky a meze:** rows a key → pole number. Mapuje row[key], poté přijímá jen typeof number a Number.isFinite. Null, undefined, bool, číselné řetězce, NaN a Infinity nejsou nuly; záporná čísla i nula projdou. Neověřuje klinický rozsah, jednotku nebo úplnost dnů. Volají metricDelta a součty párování.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-5db2dd82a7bfc69c"></a>
### `finiteValues.readField`

**ID:** `SYMBOL-5db2dd82a7bfc69c` · **Umístění:** `admin-dashboard/app/static/dashboard.js:108`

```javascript
(row) =>
```

Vybere požadované pole z jednoho datového bodu.

**Vstupy, výsledek, účinky a meze:** Callback map vrátí row[key] bez převodu typu. Očekává objekt; chybějící klíč je undefined, které další filtr odmítne.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-7653b7decb46a18e"></a>
### `finiteValues.isFiniteNumber`

**ID:** `SYMBOL-7653b7decb46a18e` · **Umístění:** `admin-dashboard/app/static/dashboard.js:109`

```javascript
(value) =>
```

Odliší skutečné konečné číslo od chybějící či textové hodnoty.

**Vstupy, výsledek, účinky a meze:** Predikát typeof value===number && Number.isFinite(value). Nepoužívá Number(value), a proto null, false ani text 0 nepropustí jako měření.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-b8157d741a30c2a8"></a>
### `mean`

**ID:** `SYMBOL-b8157d741a30c2a8` · **Umístění:** `admin-dashboard/app/static/dashboard.js:110`

```javascript
(values) =>
```

Spočítá nevážený aritmetický průměr dodaných čísel.

**Vstupy, výsledek, účinky a meze:** values:number[] → součet/length; prázdné pole → null. Samostatně nefiltruje typy ani nechrání přetečení, běžný volající metricDelta předává finiteValues. Každý bod má stejnou váhu, nikoli váhu podle počtu pokusů či účastníků.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-28b032f7fc5c8ca0"></a>
### `mean.sum`

**ID:** `SYMBOL-28b032f7fc5c8ca0` · **Umístění:** `admin-dashboard/app/static/dashboard.js:110`

```javascript
(a, b) =>
```

Sčítá hodnoty při výpočtu průměru.

**Vstupy, výsledek, účinky a meze:** Reduce s počáteční nulou vrací a+b. Číselnou platnost zajišťuje předchozí filtr v běžné cestě; žádné zaokrouhlení nebo omezení.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-71dc107122ef057e"></a>
### `metricDelta`

**ID:** `SYMBOL-71dc107122ef057e` · **Umístění:** `admin-dashboard/app/static/dashboard.js:111`

```javascript
(points, key, mode = "mean", days = 7) =>
```

Porovná dvě sousední období absolutním rozdílem a relativní změnou.

**Vstupy, výsledek, účinky a meze:** points,key,mode=mean,days=7. Po splitWindows vybere finiteValues v obou oknech; bez alespoň jedné hodnoty v každém vrací null. mode===last vybírá poslední konečnou hodnotu, všechny jiné režimy průměr. Vrací current,previous,absolute=current−previous,percent=100×absolute/abs(previous), při previous===0 percent=null. Nulu neudává jako nulovou procentní změnu. Neváží denní hodnoty počtem vzorků, neprovádí test významnosti. Používá trend.renderItem a detektor nulového párování; přesná karta je v technickém kontextu.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-218a01ad80a1f504"></a>
### `trend.renderItem`

**ID:** `SYMBOL-218a01ad80a1f504` · **Umístění:** `admin-dashboard/app/static/dashboard.js:127`

```javascript
(item) =>
```

Zapíše směr, změnu a provozní barvu jedné trendové metriky.

**Vstupy, výsledek, účinky a meze:** forEach .delta-item; vyžaduje rodičovský .delta-panel s days číselně 7 nebo 30 a pole v trendSources podle dataset. Pro accounts použije last, jinak mean; neúplný výsledek nechá původní text. Zlepšení je růst právě při trendBetter=higher, jinak pokles; nula neutrální. Šipky ▲/▼/→, rozdíl toFixed(2), procento toFixed(1), u nulového základu procento nevypíše. Zapisuje textContent a přidá trend-good/warn/neutral. Chybějící .trend-result není ošetřeno a může přerušit následné vyhodnocení platformy. Barva je směr metriky, ne klinický verdikt.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-d8a3f49edf10f29f"></a>
### `alerts.readAttribute`

**ID:** `SYMBOL-d8a3f49edf10f29f` · **Umístění:** `admin-dashboard/app/static/dashboard.js:146`

```javascript
(node) => (
```

Převede explicitní stavový příznak prvku na podklad horního pruhu.

**Vstupy, výsledek, účinky a meze:** Map nad [data-alert-state] vrací state z dataset a label z alertLabel, nebo komponenta při falsy. Nevkládá další validaci; první výběrové pole je v pořadí DOM. Hodnoty neznámé policy mohou být ignorovány.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-d2b84db1eacf38b9"></a>
### `alerts.readBadge`

**ID:** `SYMBOL-d2b84db1eacf38b9` · **Umístění:** `admin-dashboard/app/static/dashboard.js:150`

```javascript
(node) =>
```

Přidá do hodnocení platformy stav sdíleného odznaku.

**Vstupy, výsledek, účinky a meze:** forEach .status-badge hledá první CSS třídu začínající state-. Pokud existuje, odebere prefix a přidá label z aria-label nebo komponenta. Odznaky doplňuje až po všech explicitních data-alert-state, nikoli do jediného společného pořadí DOM. patient-flag verze sem nepatří. Duplicitní signály se neslučují.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-77401b9ce258865e"></a>
### `alerts.findStateClass`

**ID:** `SYMBOL-77401b9ce258865e` · **Umístění:** `admin-dashboard/app/static/dashboard.js:151`

```javascript
(name) =>
```

Vybere první stavovou CSS třídu odznaku.

**Vstupy, výsledek, účinky a meze:** Predikát find pouze testuje startsWith(state-). Neověřuje známý stav ani prioritu při více state- třídách; rozhoduje pořadí classList.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-ca4f0372202a56d8"></a>
### `shadow.sumCurrent`

**ID:** `SYMBOL-ca4f0372202a56d8` · **Umístění:** `admin-dashboard/app/static/dashboard.js:158`

```javascript
(a, b) =>
```

Sečte známé počty párů v aktuálním sedmidenním okně.

**Vstupy, výsledek, účinky a meze:** Reduce s počáteční 0 nad finiteValues(windows.current,paired_count) vrací a+b. Společná větev vyžaduje také nenull metricDelta, takže prázdné okno samo poruchu nespustí; neúplné okno s jedinou nulou ale stačí.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-0497f47f2f6f13b2"></a>
### `shadow.sumPrevious`

**ID:** `SYMBOL-0497f47f2f6f13b2` · **Umístění:** `admin-dashboard/app/static/dashboard.js:159`

```javascript
(a, b) =>
```

Sečte známé počty párů v předchozím sedmidenním okně.

**Vstupy, výsledek, účinky a meze:** Reduce s počáteční 0 nad konečnými paired_count. Po obou součtech přidá hlavní IIFE failed/Model A přestal párovat, pokud existuje delta, current≤pairedWindowCriticalMax (0) a previous>0. Nečeká shadowStallCycles, nepoužívá serverovou poměrovou hysterezi a nic neodesílá.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-9579c2419e774c05"></a>
### `platform.findCritical`

**ID:** `SYMBOL-9579c2419e774c05` · **Umístění:** `admin-dashboard/app/static/dashboard.js:165`

```javascript
(signal) =>
```

Najde první signál patřící do kritické množiny policy.

**Vstupy, výsledek, účinky a meze:** Predikát find testuje criticalStates.has(signal.state). Pořadí: explicitní atributy, odznaky, případný signál nulového párování. IIFE upřednostní tento nález před jakýmkoliv varováním a přes textContent vytvoří červený pruh s jeho label.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).

<a id="symbol-443813f1e9f7a589"></a>
### `platform.findWarning`

**ID:** `SYMBOL-443813f1e9f7a589` · **Umístění:** `admin-dashboard/app/static/dashboard.js:166`

```javascript
(signal) =>
```

Najde první varovný signál jako záložní výsledek souhrnu stránky.

**Vstupy, výsledek, účinky a meze:** Predikát find testuje warningStates.has(signal.state). Pokud není kritický, IIFE vykreslí state-degraded a tento label; pokud není ani varovný, state-ok a text Žádný kritický ani varovný stav. Chybějící platform element pouze přeskočí výstup. Samotné nenalezení známého signálu není pozitivní měření celé platformy.

**Souvislosti:** [Časy, trendy a souhrnný stav](../../technika/dohled-prohlizec.md), [společná pravidla](pravidla.md), [správní ovládání](../../dohled/ovladani.md), [samostatný serverový hlídač](hlidac.md).
