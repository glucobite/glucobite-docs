# Reference Garminu: diagnostika a sonda

[Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md)

Všech 47 deklarací dvou primárních souborů: dva moduly a 45 metod. Každá má individuální význam i chybové a časové meze. Zdrojový přezkum a vyvážený lexer nejsou compiler AST, typecheck nebo nativní běh. Resety, storage, sonda, síť ani skutečné hodinky se v tomto přezkumu neprováděly.

## Soubor `GlucoBiteDiagView.mc`

<a id="symbol-561c6e86da5a6f87"></a>
### `GlucoBiteDiag`

**ID:** `SYMBOL-561c6e86da5a6f87` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:109`

```text
module GlucoBiteDiag
```

Převádí lokální provozní stopy do diagnostických stránek a zprostředkuje jejich výslovné resety.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Modul kreslí spojení, časy, přenos, ztráty/chyby, senzory/aktivity, zařízení, zdraví vykreslení a měřiče. Čte známé storage klíče a přes vlastníky dat, většinou s Number/null fallbacky. Má RAM a uložené stopy posledního přesahu řádků/legendy. Diagnostika není audit všech událostí, důkaz úplné historie nebo zdravotního stavu člověka. Některé texty při prázdných stopách tvrdí více, než čtečky dokládají; je to samostatně evidovaná zdrojová mez.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-90edff01269ae790"></a>
### `GlucoBiteDiag.setPage`

**ID:** `SYMBOL-90edff01269ae790` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:340`

```text
function setPage(n as Lang.Number) as Void
```

Uloží číslo právě kreslené stránky pro diagnostiku přesahu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Number n přiřadí do _pageNo bez validace a bez storage. WidgetView předává index+1. Samo stránku neotevře a nekontroluje její obsah; číslo se použije při _noteOverflow/_noteWidthCut.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-a2353da82b2f4b3a"></a>
### `GlucoBiteDiag.rowCapacity`

**ID:** `SYMBOL-a2353da82b2f4b3a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:347`

```text
function rowCapacity(dc as Graphics.Dc, y as Lang.Number,
                         footerY as Lang.Number) as Lang.Number
```

Odhadne počet jednořádkových diagnostických položek nad patičkou.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Slot=getFontHeight(XTINY)+2, nejméně 1. Vrátí celočíselné (footerY−y)/slot, nejméně 0. Nezohledňuje víceřádkový výsledek labelValue, delší slovo nebo obecnou dostupnost celého obsahu. Je to lokální geometrický odhad, ne nový pixelový test.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-5b17397b0da01586"></a>
### `GlucoBiteDiag._loadOverflow`

**ID:** `SYMBOL-5b17397b0da01586` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:357`

```text
function _loadOverflow() as Void
```

Jednou v životnosti cache načte uložené stopy přesahu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Při _overLoaded nic, jinak jej nastaví true ještě před reads. Dvojice Number overPage/overRows přepíše RAM pouze při obou nenull; šířkovou stránku přijme samostatně. Num při chybě/null vrací null, takže RAM může zůstat výchozí až do resetu. Nečte všechny obrazovky a neověřuje jejich aktuální vejití.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-b93cd86732a0c16f"></a>
### `GlucoBiteDiag._noteWidthCut`

**ID:** `SYMBOL-b93cd86732a0c16f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:376`

```text
function _noteWidthCut() as Void
```

Pokusí se poznamenat poslední stránku se zkrácenou legendou.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Načte cache, stejnou stránku vynechá, jinak aktualizuje RAM před setValue v catch. Tuto metodu volá zdejší _legend při zkrácení, nikoli každé možné zkrácení titulku/popisu/hodnoty v celém DrawFg. Neúspěšný zápis může být v témže RAM stavu znovu potlačený.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-5680a32544e4c166"></a>
### `GlucoBiteDiag._noteOverflow`

**ID:** `SYMBOL-5680a32544e4c166` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:391`

```text
function _noteOverflow(rest as Lang.Number) as Void
```

Pokusí se zaznamenat počet chybějících logických řádků na poslední stránce.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Po load cache stejnou dvojici page/rest ignoruje. RAM přepíše před dvěma storage zápisy v jednom catch. Nejde o kumulativní počet všech překryvů ani atomický záznam; první chyba může přeskočit druhý klíč. Při pozdějším úspěšném kreslení se stará značka sama nemaže.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-935786a191b63c8e"></a>
### `GlucoBiteDiag.resetOverflow`

**ID:** `SYMBOL-935786a191b63c8e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:415`

```text
function resetOverflow() as Void
```

Vynuluje RAM přesahů a zkusí smazat tři uložené klíče.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nastaví page/rows/widthPage 0 a loaded=true. Potom tři deleteValue v jednom catch bez readbacku; první výjimka může další mazání přeskočit. Nemění zdravotní data ani neověří po resetu všechny stránky. Volání nebylo zde provedeno.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-60e00683ccae068d"></a>
### `GlucoBiteDiag.drawStatus`

**ID:** `SYMBOL-60e00683ccae068d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:437`

```text
function drawStatus(dc as Graphics.Dc,
                        y as Lang.Number, footerY as Lang.Number) as Lang.Number
```

Vykreslí lokálně odvozený stav spojení a připojeného účtu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pending potvrzení má přednost. Jinak pairing=needs_pairing přesnětrue nebo chybějící neprázdnýStringJWT. LastContact=max(last_sync,lastBackgroundFetch), connected vyžaduje !pairing,lastContact>0 a now−lastContact<960 s; rovnost už ne a budoucí čas nemá vlastní odmítnutí. Stavy Potvrd ucet/Sparuj znovu/Nesparovano/Pripojeno/Zatim neodeslano/Cekam na spojeni mají ikonu a barvu. Pending/repair směřují na stránku 1; v běžné větvi zobrazí hint. Není to skutečný aktuální test sítě, čerstvosti CGM nebo doručení telefonu.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-19d0e171ca7c0358"></a>
### `GlucoBiteDiag.drawRecent`

**ID:** `SYMBOL-19d0e171ca7c0358` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:672`

```text
function drawRecent(dc as Graphics.Dc, y as Lang.Number,
                        footerY as Lang.Number) as Lang.Number
```

Oddělí čas batch odpovědi, začátku služby a uloženého current.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Při repair flagu nebo bez tokenu zobrazí pokyn k párování. Odeslano čte last_sync, Sluzba last_bg_run a Stazeno Info.lastFetch. Chybějící časy mají nikdy/nestazeno, číselné krátký interval. Pady z bg_oom_n jsou stopy přerušené fáze, oranžové jen při známém nezáporném stáří pod 1800 s, jinak tlumené/?. Fronta smaz. je kladné q_wiped. Názvy a časy nejsou nezávislá diagnóza OOM nebo potvrzení všech dokončených operací.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-ba22fbf2bebc361d"></a>
### `GlucoBiteDiag.drawTransfer`

**ID:** `SYMBOL-ba22fbf2bebc361d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:791`

```text
function drawTransfer(dc as Graphics.Dc, y as Lang.Number,
                          footerY as Lang.Number) as Lang.Number
```

Zobrazí velikost fronty, naučenou dávku a postup jen pro tep.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Floor marker přidá varování, že další zmenšení dávky nepomáhá. Pending přes InfoFg má fallback 0, cap přes Queue.cap fallback 150; barva při pending>=cap oranžová. Davka používá raw Number batch_limit, ne normalizovaný batchLimit s výchozí 40. Kurzor bere Cursors.sinceFor(heart_rate), tedy maximum lokální/serverové značky jediné metriky; future ukáže v budoucnu červeně. Není to server-only potvrzení nebo kompletní přehled jedenácti kurzorů.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-7571b9756d513ed0"></a>
### `GlucoBiteDiag.drawLosses`

**ID:** `SYMBOL-7571b9756d513ed0` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:900`

```text
function drawLosses(dc as Graphics.Dc, y as Lang.Number,
                        footerY as Lang.Number) as Lang.Number
```

Vykreslí dostupné kladné diagnostické čítače vyřazení a selhání.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přes _lossRow čte q_dropped/s_trunc/s_rejected/s_iter_n, navíc kladné batch_floor_n. Každá nula/null/chyba čtení se z řádků vynechá. Prázdný výsledek proto vede na absolutní UI text o žádné ztrátě od instalace, přestože podklad nepotvrzuje úplnost a některé čítače unpair vymaže. Nejde o zde pozorovanou skutečnou ztrátu; návod musí tento text vyložit jen jako žádné zobrazené kladné stopy. Neprázdný seznam má legendu vse od instalace s obdobnou mezí resetů.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-e36cca99bf4a999b"></a>
### `GlucoBiteDiag.drawErrors`

**ID:** `SYMBOL-e36cca99bf4a999b` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1040`

```text
function drawErrors(dc as Graphics.Dc, fetcher as GlucoBiteFetcher,
                        y as Lang.Number, footerY as Lang.Number) as Lang.Number
```

Vykreslí aktuálně nepřekonané chybové stopy a případný odkaz na dřívější.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z _gatherErrors dostane rows/past. Při rows prázdném kreslí Zadne chyby, pak při past nenull/neprázdném odkaz na další stránku, jinak text, že poslední odeslání/stahování/párování proběhly bez chyby. Podklad ale samostatně nepotvrzuje provedení všech tří operací nebo čitelnost všech stop. Nejde o nové ověření sítě/telefonu a message párování může být informativní stav, ne vždy skutečný error.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-e09d9be0275ece49"></a>
### `GlucoBiteDiag.drawPastErrors`

**ID:** `SYMBOL-e09d9be0275ece49` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1096`

```text
function drawPastErrors(dc as Graphics.Dc, fetcher as GlucoBiteFetcher,
                            y as Lang.Number,
                            footerY as Lang.Number) as Lang.Number
```

Vykreslí nedávno překonané chyby nebo vysvětlení prázdného seznamu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Stejné _gatherErrors. Při prázdném past a současných rows vede na předchozí stránku, jinak tvrdí bezchybných posledních 6 h. Samotná absence stop ale není důkaz souvislého šestihodinového dohledu. Neprázdné past přes drawRows a legendu uz neplati; nic ze storage nemaže a neopakuje request.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-af1ff64aff92e30c"></a>
### `GlucoBiteDiag._gatherErrors`

**ID:** `SYMBOL-af1ff64aff92e30c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1135`

```text
function _gatherErrors(fetcher as GlucoBiteFetcher, now as Lang.Number,
                           rows as Lang.Array, past as Lang.Array) as Void
```

Roztřídí uložené přenosové a current chyby podle času úspěchu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Send chyba potřebuje Number code+at. Je aktuální bez sendOk nebo při errAt>sendOk; jinak do past pouze při now−errAt<=21600 s. Rovnost času chyby/úspěchu už není aktuální. Current používá Info.lastError, jinak InfoFg.lastErrorAny/At s obdobným 6 h limitem pro past. Budoucí timestampy nemají spodní intervalový guard. Viditelný pairMsg přidá jako párovací řádek; samostatná minulá historie párování zde není. Neprovádí audit chybějících operací ani úplnosti logů.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-109a58d9187d3e2d"></a>
### `GlucoBiteDiag._pastText`

**ID:** `SYMBOL-109a58d9187d3e2d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1202`

```text
function _pastText(fetcher as GlucoBiteFetcher, code as Lang.Number or Null,
                       ageS as Lang.Number) as Lang.String
```

Složí text dřívější chyby s krátkým stářím.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Záporný ageS omezí na 0 a spojí pred + fmtAgoShort(age) + errorText(code). Nepřepočítává platnost stopy, nezjišťuje příčinu chyby a code může být null podle signatury. Výstup je text, ne nový diagnostický test.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-5297a0b35a8b236a"></a>
### `GlucoBiteDiag.drawMetrics`

**ID:** `SYMBOL-5297a0b35a8b236a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1256`

```text
function drawMetrics(dc as Graphics.Dc, metrics as Lang.Array or Null,
                         group as Lang.String,
                         y as Lang.Number, footerY as Lang.Number) as Lang.Number
```

Porovná cached sondu a serverový kurzor pro vybranou skupinu metrik.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Null/prázdná sonda→Sondu se nepodarilo spustit, bez řádku skupiny→Zadna metrika teto skupiny. Pro shodnou group upřednostní Number cursor se stářím<=172800 s a zobrazí zelený čas, i pokud api=false. Jinak stejně mladý sampleAt→neodeslano, pak !api→nepodporovano, jinak nemeri se. Future timestamps projdou touto horní hranicí bez spodního guardu. Cursor je serverový z doby sondy, ne Transfer sinceFor; sampleAt pro denní hodnotu může být jen čas odečtu. Sonda je cached ve WidgetView do vyžádaného obnovení nebo jiného vynulování, není to průběžné měření pokaždé při kreslení.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-a4b54ff7f36cf287"></a>
### `GlucoBiteDiag.drawActivities`

**ID:** `SYMBOL-a4b54ff7f36cf287` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1400`

```text
function drawActivities(dc as Graphics.Dc, y as Lang.Number,
                            footerY as Lang.Number) as Lang.Number
```

Zobrazí registraci completion událostí, activity kurzor a poslední statistiky skenu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Number act_reg_ok znamená sleduje se, nikoli nové ověření registrace API. Posledni akt. používá cur_activity=startový serverový kurzor, ne čas nahrání tréninku. Frontu čte přes InfoFg s fallback 0. Prohledano rozlišuje null/negativní/0/kladné a může připojit oldN hotovo. Nove/prijato je act_new_n/act_ok_n z validace posledního skenu, ne serverové accepted. Pokud new>0/ok0 a short>=new, připojí tlumené kratke, jinak červená. Podrobné významy počtů patří Activities.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-f776c4b3a87463f2"></a>
### `GlucoBiteDiag.drawActivityLosses`

**ID:** `SYMBOL-f776c4b3a87463f2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1555`

```text
function drawActivityLosses(dc as Graphics.Dc, y as Lang.Number,
                                footerY as Lang.Number) as Lang.Number
```

Ukáže vložení a vyřazení aktivit podle chybějícího času nebo délky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Zarazeno čte seen_count, null jako 0; je to počet vložení, ne čistý růst fronty nebo serverový součet. Bez casu je kladný kumulativní skip_start s případným současným act_st_n, Bez trvani další čítač a Trvani mimo doplní poslední špatnou délku v sekundách. Legenda vse od instalace nesmí zakrýt, že výslovné úklidy některé čítače mažou. Neprovádí novou validaci aktivit.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-0cb46e07c8c9f4f6"></a>
### `GlucoBiteDiag.drawActivityQueue`

**ID:** `SYMBOL-0cb46e07c8c9f4f6` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1661`

```text
function drawActivityQueue(dc as Graphics.Dc, y as Lang.Number,
                               footerY as Lang.Number) as Lang.Number
```

Vykreslí čítače fallback sportu, vynechané vzdálenosti a odložení fronty.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pozitivní act_sport0/act_dist_drop/act_q_defer/act_q_drop přes _lossRow. Null/0/readerror řádky nevytvoří; pak text, že se nic neodkládalo ani nezahazovalo. Bez vzdal. počítá konkrétní ochranné odmítnutí vzdálenosti, ne každou chybějící vzdálenost. Odlozeno nemusí znamenat trvale ztracenou aktivitu a q_drop marker nemusí být aktuálně zapisován každou cestou. Není to výčet všech skutečně dostupných tréninků.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-e37030ef64be9647"></a>
### `GlucoBiteDiag._lossRow`

**ID:** `SYMBOL-e37030ef64be9647` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1704`

```text
function _lossRow(rows as Lang.Array, label as Lang.String,
                      key as Lang.String, color as Lang.Number) as Void
```

Přidá diagnostický řádek pouze pro kladné Number počítadlo.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z num(key) null nebo<=0 ignoruje, jinak label/v.toString/color. Neodliší chybějící klíč, chybu čtení a nulu, nevynucuje období od instalace ani potvrzení změn fronty. Tato sloučená absence je důvod opatrného výkladu prázdných obrazovek.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-4f63ba5481f7fdea"></a>
### `GlucoBiteDiag._legend`

**ID:** `SYMBOL-4f63ba5481f7fdea` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1719`

```text
function _legend(dc as Graphics.Dc, y as Lang.Number,
                     footerY as Lang.Number, text as Lang.String) as Lang.Number
```

Vykreslí spodní vysvětlení, jen pokud zbývá výška řádku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Při y+XTINYheight>footerY vrátí y. Jinak spočte inset a fitText, při zkrácení poznamená _noteWidthCut, kreslí doprostřed tlumeně a vrátí y+výška. Nevejití legendy z výškového důvodu zde samostatně nezapisuje. Detekce šířky nepokrývá všechny jiné helpery.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-7b0a5a3e112a07b8"></a>
### `GlucoBiteDiag.drawDevice`

**ID:** `SYMBOL-7b0a5a3e112a07b8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1760`

```text
function drawDevice(dc as Graphics.Dc, y as Lang.Number,
                        footerY as Lang.Number) as Lang.Number
```

Složí technickou identitu widgetu a vlastnosti právě předaného dc.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Verze aliasuje Current.WIDGET_VERSION, model přes Pairing.deviceModel, rozměry/shape přes displayInfo, způsob vstupu přes inputInfo a nenulový text ConnectIQ verze. Nečte podpis PRG nebo datum skutečné instalace; partNumber není zaručeně obchodní název. Nenahrazuje vlastní zkoušku fyzického hardwaru.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-1607418f51ace2ff"></a>
### `GlucoBiteDiag.drawHealth`

**ID:** `SYMBOL-1607418f51ace2ff` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:1808`

```text
function drawHealth(dc as Graphics.Dc, y as Lang.Number,
                        footerY as Lang.Number) as Lang.Number
```

Ukáže diagnostiku náhledu, jeho sítě, časové registrace a zaznamenaného přesahu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejde o zdravotní stav člověka. Glance bez stopy NIKDY; jinak age=max0 a oranžová až>24h, drawOkfalse červená. Síť: null nezkousela,0bezodpovedi,−1neodeslano,200/204ok, jinakrawkód; čas je čas pokusu. Timer čte normalized secondsOf API, nullNEPLANOVAN,300→5min, jinéjinyplan, zvlášť čas pokusu registrace. Fit stav upřednostní sticky overRows, pak widthPage, jinak ano+rowCapacity této stránky. Není to úplná pixelová QA všech stránek ani důkaz čerstvých zdravotních dat.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-ffd81c5ce698121a"></a>
### `GlucoBiteDiag.drawBattery`

**ID:** `SYMBOL-ffd81c5ce698121a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2085`

```text
function drawBattery(dc as Graphics.Dc, y as Lang.Number,
                         footerY as Lang.Number) as Lang.Number
```

Zobrazí referenční měřič baterie a četnost síťových operací.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez Number meterSince čekací text. Elapsed=max(0,now−since); dostupné nowPct kreslí celé procento. Denní projekci přidá jen při refPctNumber,elapsed>=3600 a kladném ref−now: Number výraz drop*86400/elapsed. Neodděluje spotřebu aplikace od celých hodinek. Chybějící tx/rx/ui/wake/skip počty nahradí 0, radio součet tx+rx+ui a probuzení s případnými úsporami. Attached se do celkového počtu rádia zde nepřičítá. Nejde o nové měření energie.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-28a3ca4ee9f21c66"></a>
### `GlucoBiteDiag.drawRadio`

**ID:** `SYMBOL-28a3ca4ee9f21c66` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2180`

```text
function drawRadio(dc as Graphics.Dc, y as Lang.Number,
                       footerY as Lang.Number) as Lang.Number
```

Rozepíše měřič operací na odeslání, stažení, glance a přiložený current.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vyžaduje Number meterSince, jinak čekání; elapsed=max0. Neznámé čítače→0. Tx/rx vždy, glance pouze při ui>0, attached vždy a zeleně při>0; každý přes _perHour. Attached není samostatný HTTP request, proto se nezaměňuje se součtem radio. Legenda za dobu mereni je od reference, nikoli od instalace.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-2a1761ae029402d2"></a>
### `GlucoBiteDiag._meterWaiting`

**ID:** `SYMBOL-2a1761ae029402d2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2246`

```text
function _meterWaiting(dc as Graphics.Dc, y as Lang.Number) as Lang.Number
```

Vykreslí pokyn k vyčkání na první dostupnou měřicí referenci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Kreslí centrovaný text o prvním background cyklu a vrátí y+2×XTINYheight bez ohledu na skutečný počet zabalených řádků. Nezaloží timer, měřič nebo síť. Je to vysvětlení chybějícího meterSince, ne odhad přesné doby do úspěchu.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-e5be9fd92476add3"></a>
### `GlucoBiteDiag._perHour`

**ID:** `SYMBOL-e5be9fd92476add3` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2258`

```text
function _perHour(count as Lang.Number, elapsed as Lang.Number) as Lang.String
```

Doplní k čítači projekci operací na hodinu až po hodině pozorování.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Elapsed<3600→jen raw count. Od přesné hodiny count + count*3600/elapsed jako /h, s Number aritmetikou. Není to energie, přesná intenzita v každé jednotlivé hodině nebo korekce neúplného počítání; znaménko/overflow/count rozsah zde nevaliduje.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-360f252aed038c90"></a>
### `GlucoBiteDiag.resetMeters`

**ID:** `SYMBOL-360f252aed038c90` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2267`

```text
function resetMeters() as Void
```

Pokusí se založit novou měřicí referenci podle dostupného procenta baterie.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Default pct 0, SystemStats battery přijme Float/Number/Double, jinak 0 zůstane. V celém catch předá Current.resetMeters(pct,Time.now). Chyba nemusí dát potvrzení nebo výsledek; actual reset se zde nevykonal. Neobnoví ztracené přenosy a nepředstavuje zkoušku výdrže.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-8ea48b923b0a1a26"></a>
### `GlucoBiteDiag.displayInfo`

**ID:** `SYMBOL-8ea48b923b0a1a26` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2300`

```text
function displayInfo(dc as Graphics.Dc) as Lang.String
```

Složí text rozměrů dc a projektového tvaru obrazovky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetWidth×getHeight a shapeName s hranatým fallbackem při shape výjimce. Rozměry patří předanému kreslicímu prostoru, ne nezávislému měření fyzického displeje. Neprovádí kontrolu vykreslení a samotné rozměrové API není chráněné stejným catch.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-8a8df4dd222fc021"></a>
### `GlucoBiteDiag.inputInfo`

**ID:** `SYMBOL-8a8df4dd222fc021` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2323`

```text
function inputInfo() as Lang.String
```

Převede dostupné vstupní vlastnosti na krátký popisek ovládání.

**Vstupy, výsledek, účinky, chyby a návaznosti:** DeviceSettings has isTouchScreen/inputButtons. Touch nenull se srovná s true; inputButtons pouze Number a počítá nastavené bity nízkých 24 pozic. SDK maska popisuje podporované typy tlačítkových vstupů, součet bitů není nezávislý počet fyzických tlačítek. Touch zahrnuje i aktivní nastavení. Podle kombinace vrací ?,Ntl,?tl,dotyk+Ntl,jen dotyk,jen Ntl nebo bez dotyku. Čtecí výjimka→?. Nejde o skutečné stisky nebo hardwarový test.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-4b63283e7e237200"></a>
### `GlucoBiteDiag.connectIqVersion`

**ID:** `SYMBOL-4b63283e7e237200` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2376`

```text
function connectIqVersion() as Lang.String
```

Zformátuje tři části podporované verze Connect IQ z DeviceSettings.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z monkeyVersion Array velikosti alespoň 3 složí první tři as Number do major.minor.micro. Chyba, absence nebo nesprávná struktura→prázdný String, takže caller řádek vynechá. Není to verze widgetu, Face nebo binární firmware a neověřuje schopnost všech API na zařízení.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-d3f6aa72a507165c"></a>
### `GlucoBiteDiag.unpair`

**ID:** `SYMBOL-d3f6aa72a507165c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2422`

```text
function unpair() as Void
```

Oddělí místní přístup a data a potom zkusí odvolat předem zachycený token.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejdřív best-effort bumpGeneration, potom čte starý JWT do lokální proměnné. DeleteKeys maže po jednom přístup, identitu, kód/pending/repair/hint a vybrané provozní stopy včetně q_dropped/s_trunc/s_iter; není to výmaz libovolných všech klíčů, například s_rejected není v přímém seznamu. Vynuluje RAM overflow, čtyři samostatně chráněné InfoFg resety queue/cursors/activities/current, a nakonec předá nenulový String starého tokenu revokeToken v catch. Pair_gen a naučené batch/floor vlastnosti se tímto seznamem záměrně nemažou. Neatomické mazání ani síťový pokus nejsou důkaz kompletního úklidu nebo odvolání na serveru. Nic zde nebylo skutečně provedeno.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-b2718025fd46e2ca"></a>
### `GlucoBiteDiag.deleteKeys`

**ID:** `SYMBOL-b2718025fd46e2ca` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2580`

```text
function deleteKeys(keys as Lang.Array) as Void
```

Zkusí odstranit každý klíč nezávisle na selhání jiného.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Projde předané Array, každý prvek as String v samostatném deleteValue try/catch. Na rozdíl od resetů s jedním catch první chyba nepřeskočí celou zbylou sadu. Nevrací seznam úspěchů, nemá readback a neprovádí celkový rollback.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-7d667f44a45dcbdb"></a>
### `GlucoBiteDiag.drawRows`

**ID:** `SYMBOL-7d667f44a45dcbdb` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2611`

```text
function drawRows(dc as Graphics.Dc, y as Lang.Number,
                      footerY as Lang.Number, rows as Lang.Array) as Lang.Number
```

Vykreslí dostupný počet logických řádků a případně značku chybějících.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Slot=XTINYheight+2 a capacity=(footerY−y)/slot. Při capacity<1 zaznamená všechny nedostupné řádky. Při nadbytku rezervuje jednu pozici na upozornění a kreslí nejvýše capacity−1; před každým řádkem testuje jednu výšku, ale labelValue může vrátit více řádků a překročit předpoklad. Počet drawn je počet logických položek, ne fyzických textových řádků. Rest=rows−drawn zapisuje sticky overflow a při místě vykreslí ! chybi N radku. Není záruka zachycení každého pixelového přesahu, zejména po víceřádkovém posledním prvku.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-10b7d255c8c83342"></a>
### `GlucoBiteDiag.num`

**ID:** `SYMBOL-10b7d255c8c83342` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2686`

```text
function num(key as Lang.String) as Lang.Number or Null
```

Přečte pouze Number diagnostického klíče.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue v catch, Number vrátí, jiný typ včetně Float a chyba→null. Null je tedy sloučená absence i nečitelnost, nikoli potvrzená nula. Nic nezapisuje nebo neopravuje.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-b1266bfe7dc72342"></a>
### `GlucoBiteDiag.str`

**ID:** `SYMBOL-b1266bfe7dc72342` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2693`

```text
function str(key as Lang.String) as Lang.String or Null
```

Přečte neprázdný String diagnostického klíče.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue v catch; String nerovný prázdnému vrátí, ostatní/null/chyba→null. Neprovádí trim, kontrolu identity nebo formátu. Není shodný s Info._str přijímajícím prázdný text.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-a1855ebf173664b1"></a>
### `GlucoBiteDiag.isSet`

**ID:** `SYMBOL-a1855ebf173664b1` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2702`

```text
function isSet(key as Lang.String) as Lang.Boolean
```

Zjistí přítomnost libovolné nenull uložené značky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Storage chyba→false, jinak v!=null, tedy i boolfalse je přítomný stav. Neověřuje Number timestamp nebo jeho stáří. Používá například floor marker, ne kryptografické vlastnictví přístupu.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-92c9f4da6a60bce3"></a>
### `GlucoBiteDiag.flag`

**ID:** `SYMBOL-92c9f4da6a60bce3` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2708`

```text
function flag(key as Lang.String) as Lang.Boolean
```

Zjistí přesnou booltrue hodnotu klíče.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Storage chyba→false, jinak v!=null a v==true. Není stejná predikce jako isSet nebo širší Pairing.needsPairing. Nevyhodnocuje typově jiný nenull marker a nic nemaže.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-9a659361fc557b95"></a>
### `GlucoBiteDiag.hasToken`

**ID:** `SYMBOL-9a659361fc557b95` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2716`

```text
function hasToken() as Lang.Boolean
```

Zjistí existenci neprázdného String JWT v místní storage.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue jwt_token v catch, příslušný String→true, jiné/absence/chyba→false. Nekontroluje podpis, expiraci, revokaci nebo účet. Používá lokální textové stavy, ne skutečný síťový test.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-58e7a79662ee1da5"></a>
### `GlucoBiteDiag.pairHint`

**ID:** `SYMBOL-58e7a79662ee1da5` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2724`

```text
function pairHint() as Lang.String or Null
```

Zkusí získat neprázdný hint aktivního párování pro diagnostiku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Volá Info.pairStatus v catch a z hint přijme neprázdný String, jinak null. Nezískává raw token ani neověřuje skutečného vlastníka. Chyba kterékoli podpůrné části může skrýt hint stejně jako jeho absence.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-08974abfb8ff6f97"></a>
### `GlucoBiteDiag.pairMsg`

**ID:** `SYMBOL-08974abfb8ff6f97` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteDiagView.mc:2736`

```text
function pairMsg() as Lang.String or Null
```

Zkusí získat právě viditelnou párovací zprávu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Volá Info.pairStatus a přijme neprázdný msg, jinak null; catch pohltí i podpůrné chyby. Viditelnost času řeší Info včetně 1800 s hranice, tady se znovu nepočítá. Zpráva může být čekání/pokyn, ne jen chyba; absence nedokládá úspěšné párování.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

## Soubor `GlucoBiteProbe.mc`

<a id="symbol-4a6fea03106f9437"></a>
### `GlucoBiteProbe`

**ID:** `SYMBOL-4a6fea03106f9437` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteProbe.mc:53`

```text
module GlucoBiteProbe
```

Připravuje malou foreground sondu dostupnosti API, nenull vzorku a serverového postupu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vrací mapové řádky pro tři diagnostické skupiny sensor/daily/daily2. Neposílá data nebo neposouvá kurzor, má však skutečná SDK čtení při běhu aplikace; agent je zde nevykonává. Výsledek cached ve WidgetView není čerstvý při každém překreslení. Has znamená existenci symbolu, ne zaručené úspěšné čtení.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-66fcd1b26eb60e05"></a>
### `GlucoBiteProbe.run`

**ID:** `SYMBOL-66fcd1b26eb60e05` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteProbe.mc:103`

```text
function run() as Lang.Array
```

Sestaví čtyři senzorové a sedm denních/profilových diagnostických řádků.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pro SensorHistory opts period=Number1/ORDER_NEWEST_FIRST, tedy jeden záznam, ne Duration času. Has jednotlivých API vede na ternární vytvoření iterátoru před vstupem _probe; tato čtyři otevření zde nemají vlastní catch a výjimka může ukončit celou sondu. WidgetView._ensureMetrics ji chytí a nastaví null. ActivityMonitor.getInfo má catch, potom všechny dostupné field reads jsou v jednom dalším try; chyba dřívějšího může přeskočit pozdější pole. Daily distance se tu nepřevádí na metry, protože se nepřenáší hodnota, jen její nenull dostupnost. RHR profile je v samostatném catch. Výsledek neobsahuje číselné hodnoty měření a není přenosová dávka.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-a87e3ce3dfa120a1"></a>
### `GlucoBiteProbe._at`

**ID:** `SYMBOL-a87e3ce3dfa120a1` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteProbe.mc:241`

```text
function _at(val, now as Lang.Number) as Lang.Number or Null
```

Označí právě dostupnou nenull hodnotu časem odečtu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pro libovolný val!=null vrátí předané now, jinak null. Nula je dostupná, ale také jiný nenull typ; nevaliduje rozsah nebo čerstvost vlastního podkladu. Nejde o původní timestamp měření dnešní sumy nebo historického profilového průměru.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-4cccfc288a50c9e2"></a>
### `GlucoBiteProbe._add`

**ID:** `SYMBOL-4cccfc288a50c9e2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteProbe.mc:248`

```text
function _add(out as Lang.Array, group as Lang.String, key as Lang.String,
                  label as Lang.String, api as Lang.Boolean,
                  sampleAt as Lang.Number or Null) as Void
```

Přidá popisný řádek sondy a serverový kurzor do výstupního pole.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Mapové klíče group/label/api/sample/sampleAt/cursor, sample znamená sampleAt!=null. Předaný key slouží jen _cursor, do výsledné mapy se jako key neukládá. Není to zdravotní hodnota nebo potvrzení nového přenosu; cursor je čtený v okamžiku sondy.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-0e276c4b6350a4a7"></a>
### `GlucoBiteProbe._cursor`

**ID:** `SYMBOL-0e276c4b6350a4a7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteProbe.mc:269`

```text
function _cursor(key as Lang.String) as Lang.Number or Null
```

Zkusí přečíst pouze serverový kurzor metriky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** V catch deleguje Cursors.get(key), ne sinceFor. Proto se liší od řádku Kurzor na stránce Přenos. Null může být nepřítomnost nebo čtecí chyba; neprovádí síťový dotaz nebo posun lokálního postupu.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

<a id="symbol-0b0eebae76871c2c"></a>
### `GlucoBiteProbe._probe`

**ID:** `SYMBOL-0b0eebae76871c2c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteProbe.mc:286`

```text
function _probe(iter) as Lang.Number or Null
```

Zkusí najít timestamp nenull dat v několika položkách již vytvořeného iterátoru.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Celý vnitřek v catch. Null iterátor→null, jinak nejvýše pět prohlédnutých položek; data!=null stačí, bez numerické/range validace. Při dostupném when vrátí value, bez něj Time.now, takže timestamp může být pouze fallback okamžiku sondy. V každém neúspěšném průchodu ještě next před zvýšením guard, včetně posledního. Period1 obvykle poskytne nejvýše jednu požadovanou položku. Tento catch nechrání chybu při vytvoření argumentového iterátoru před zavoláním helperu.

**Ověření:** Individuální čtení původního těla a konkrétních volajících/závislostí. Zdrojový důkaz, nikoli nové vykonání Monkey C, sondy, úložiště, resetu, sítě, zařízení nebo klinického testu.

**Souvislosti:** [Technický výklad](../../technika/garmin-diagnostika-sonda.md) · [Jak číst diagnostiku](../../uzivatel/garmin-diagnostika.md) · [Plán nepořízených snímků](../../media/garmin-diagnostika.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-diagnostika-sonda-20261024).

