# Reference Garminu: sběr, fronta a kurzory

[Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md)

Všech 35 deklarací tří primárních souborů: tři moduly a 32 metod. Každá má samostatný výklad významu i mezí. Vyvážený lexer zachoval původní identifikátory; nejde o Monkey C compiler AST, typecheck nebo vykonaný nativní běh. Podpůrné vazby na background a server jsou čtené, nikoli zde znovu spuštěné.

## Soubor `GlucoBiteCursors.mc`

<a id="symbol-c865c7dc5bb41764"></a>
### `GlucoBiteCursors`

**ID:** `SYMBOL-c865c7dc5bb41764` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCursors.mc:49`

```text
module GlucoBiteCursors
```

Odděluje postup potvrzený serverem od místně nasbíraného postupu jednotlivých metrik.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Background modul má prefix cur_ pro serverový kurzor, lc_ pro lokální a pevný seznam jedenácti metrik. Nejvyšší číselná značka určuje další filtr sběru, ne úplnost všech vzorků. Max stáří 48 h a budoucí tolerance 300 s jsou místní pravidla readFrom, nikoli slib načtení celé historie. Nepracuje s tokenem, účtem nebo síťovým potvrzením sám.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-dc9b278806d7c4fe"></a>
### `GlucoBiteCursors.get`

**ID:** `SYMBOL-dc9b278806d7c4fe` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCursors.mc:105`

```text
function get(metric as Lang.String) as Lang.Number or Null
```

Přečte serverovou postupovou značku jedné metriky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Metric připojí k cur_, vrátí jen Lang.Number, při jiném typu nebo storage výjimce null. Neověřuje stáří, povolené jméno metriky, skutečnou existenci všech serverových řádků nebo zápis na server. Float nepřevádí.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-65fe904b3000f2c8"></a>
### `GlucoBiteCursors.getLocal`

**ID:** `SYMBOL-65fe904b3000f2c8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCursors.mc:115`

```text
function getLocal(metric as Lang.String) as Lang.Number or Null
```

Přečte místní značku již nasbíraného postupu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Stejné typové/catch pravidlo jako get, ale prefix lc_. Neznamená potvrzený přenos nebo záruku, že všechny dříve zpracované položky ještě jsou ve frontě. Čtení nic neopravuje.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-8149426beda4bf11"></a>
### `GlucoBiteCursors.sinceFor`

**ID:** `SYMBOL-8149426beda4bf11` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCursors.mc:132`

```text
function sinceFor(metric as Lang.String) as Lang.Number or Null
```

Vybere vyšší dostupný místní nebo serverový kurzor.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Obě Number značky→max, pouze jedna→ta, žádná→null. Neomezuje čas a neopravuje budoucí hodnotu. Používá jej history readFrom i denní throttling, který budoucí toleranci readFrom vůbec nevolá. Vysoká značka není důkaz souvislé historie.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-73d749e07ae9689c"></a>
### `GlucoBiteCursors.advance`

**ID:** `SYMBOL-73d749e07ae9689c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCursors.mc:145`

```text
function advance(metric as Lang.String, ts as Lang.Number or Null) as Void
```

Pokusí se monotonně zvýšit serverový kurzor metriky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijme pouze Number ts, ostatní ignoruje. V try/catch přečte get a při ts<=current nezapisuje, jinak set cur_. Nepovoluje posun zpět, nekontroluje povolený název, budoucnost nebo samotnou odpověď serveru; volající applyServerCursor je vazba na odpověď. Nemá readback nebo transakční Boolean.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-3ed0be3b1fba0384"></a>
### `GlucoBiteCursors.advanceLocal`

**ID:** `SYMBOL-3ed0be3b1fba0384` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCursors.mc:164`

```text
function advanceLocal(metric as Lang.String, ts as Lang.Number or Null) as Void
```

Pokusí se monotonně zvýšit lokální značku po uložení fronty.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Number ts srovná s getLocal, stejnou/nižší ignoruje, vyšší uloží pod lc_ v catch. Queue.enqueue jej volá až po návratu _save bez výjimky, avšak z maxima všech příchozích vzorků i když kapacitní ořez některé z nich vyřadil. Značka proto není potvrzení serveru nebo záruka zachování všech položek. Chyba zápisu není předaná callerovi.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-2ba967692ac22a5f"></a>
### `GlucoBiteCursors.applyServerCursor`

**ID:** `SYMBOL-2ba967692ac22a5f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCursors.mc:176`

```text
function applyServerCursor(cursor as Lang.Dictionary or Null) as Void
```

Převezme známé metrikové značky z mapy serverové odpovědi.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Null nebo jiný typ než Dictionary ignoruje. Pro pevné METRICS a přítomné klíče volá advance; neznámé klíče včetně aktivity neřeší. Hodnoty ověří advance na Number, nižší nesníží stav. Není to obnova chybějících dat, čtení databáze nebo revize celé odpovědi.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-04b499393f9c5972"></a>
### `GlucoBiteCursors.readFrom`

**ID:** `SYMBOL-04b499393f9c5972` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteCursors.mc:199`

```text
function readFrom(metric as Lang.String, now as Lang.Number,
                      firstRunWindowS as Lang.Number) as Lang.Number
```

Určí spodní hranici filtru historie s omezením stáří a opravným startem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává metric, now epochové sekundy a firstRunWindowS interval. Floor=now−172800. Bez sinceFor vrátí max(now−firstRunWindowS,floor). Kurzor přísně nad now+300 použije stejný náhradní start; rovnost tolerance se ještě přijme. Ostatní max(cursor,floor). Značky ve storage nepřepisuje a neomezuje obecně horní hranici na now. Skutečný Samples iterátor má samostatné maximum dvě hodiny, takže 48h floor není příslib 48h načtení. Denní hodnoty tuto opravu budoucího kurzoru nepoužívají.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

## Soubor `GlucoBiteSamples.mc`

<a id="symbol-9bc8f89c00f2ae47"></a>
### `GlucoBiteSamples`

**ID:** `SYMBOL-9bc8f89c00f2ae47` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:26`

```text
module GlucoBiteSamples
```

Sestaví omezené metrikové dvojice z historie senzorů a právě dostupných denních údajů.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Background modul vrací mapu metric→[[timestamp,value]], bez prázdných metrik. Historie je omezena 30 přijatými položkami na metriku a nejvýše dvouhodinovým Duration oknem. Denní snapshot má vlastní 570s rozestup. Modul neposílá HTTP a sám neposouvá kurzory. Možnost has API není úspěšné měření ani záruka historie každého zařízení.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-f5497c93e4345bf2"></a>
### `GlucoBiteSamples.collect`

**ID:** `SYMBOL-f5497c93e4345bf2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:169`

```text
function collect(now as Lang.Number, firstRunWindowS as Lang.Number)
            as Lang.Dictionary
```

Izolovaně přečte čtyři historické řady a potom denní snapshot.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává now a firstRunWindowS. Pro heart_rate/stress/body_battery/spo2 ověří přítomnost příslušného API, vypočte samostatný Cursors.readFrom a vytvoří iterátor s _opts. Každé vytvoření je ve vlastním catch→_noteIterFail, ostatní metriky pokračují. _addDaily má další catch→daily. Interní _drain ale výjimky sám pohltí, proto je tento vnější čítač nevidí. Chybějící API se pouze vynechá, nepočítá se jako chyba otevření. Vrací mapu pro Queue.enqueue, ne důkaz zapsání či přenosu.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-82041bb0ab0b1649"></a>
### `GlucoBiteSamples._noteIterFail`

**ID:** `SYMBOL-82041bb0ab0b1649` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:315`

```text
function _noteIterFail(metric as Lang.String) as Void
```

Pokusí se zaznamenat chybu vnějšího sběru nebo otevření iterátoru.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Zvýší s_iter_n přes _bump a samostatně uloží jméno do s_iter_m v catch. Není to čítač všech chyb iterace: výjimku uvnitř _drain už caller nedostane, a jednotlivá denní pole mají vlastní tiché catch. Obě diagnostické stopy mohou selhat nezávisle a nejsou transakční.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-2cb90a30afe3fdb3"></a>
### `GlucoBiteSamples._opts`

**ID:** `SYMBOL-2cb90a30afe3fdb3` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:335`

```text
function _opts(now as Lang.Number, from as Lang.Number) as Lang.Dictionary
```

Spočítá omezené časové okno a pořadí historického iterátoru.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Span=now−from. S_trunc zvýší jen když původní span>7200 s; pak přidá 60 s rezervy a omezí do 60..7200 s. Vrací ORDER_OLDEST_FIRST a nový Time.Duration(span), tedy časový rozsah, nikoli Number počet vzorků. Přesná hranice původního 7200 čítač nezvýší, přesto se přidaná rezerva omezí. Strop 30 z _drain tento čítač sám nezvyšuje. Nezaručuje, že SDK tolik historie poskytne.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-d6e0fb178267de08"></a>
### `GlucoBiteSamples._drain`

**ID:** `SYMBOL-d6e0fb178267de08` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:353`

```text
function _drain(out as Lang.Dictionary, metric as Lang.String,
                    from as Lang.Number, iter) as Void
```

Vybere až 30 nejstarších dostupných použitelných položek nad filtrem kurzoru.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá out/metric/from/iter, null iterátor ignoruje. V try sbírá sample.when.value a sample.data.toNumber pouze při ts>from, rovnost neprojde. Nejvýše 30 znamená počet přidaných vzorků, nikoli počet prohlédnutých neplatných/starých položek. Po každém průchodu včetně třicáté přidané položky ještě volá next. Out přiřadí až po skončení smyčky, proto vyhozená iterace může zahodit celý dosavadní lokální seznam této metriky; catch nemění čítač a nic nepředá. Neprovádí rozsahovou validaci hodnot ani ořez budoucího timestampu.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-f490c275cdce5f22"></a>
### `GlucoBiteSamples._addDaily`

**ID:** `SYMBOL-f490c275cdce5f22` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:408`

```text
function _addDaily(out as Lang.Dictionary, now as Lang.Number) as Void
```

Přečte podmíněně dostupné denní čítače a dvě další okamžité/profilové hodnoty.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ActivityMonitor.getInfo má catch na null, každé pole samostatné has/null/catch. Steps/calories/floorsClimbed používá přímo, distance v centimetrech dělí 100 a převádí na Number metrů, activeMinutesDay.total používá jako aktivní minuty. RespirationRate je právě dostupná hodnota, nikoli nutně denní součet. Mimo info větev zkusí UserProfile.averageRestingHeartRate, historicky odvozený průměr, nikoli ručně nastavené restingHeartRate. Všechny dvojice mají now jako čas odečtu. Sám nedopočítává přírůstek nebo data chybějícího senzoru.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-b7edc8db3d8f6d03"></a>
### `GlucoBiteSamples._addSingle`

**ID:** `SYMBOL-b7edc8db3d8f6d03` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:510`

```text
function _addSingle(out as Lang.Dictionary, metric as Lang.String,
                        ts as Lang.Number, value as Lang.Number or Null) as Void
```

Přidá nenull aktuální hodnotu jen po dostatečném metrikovém odstupu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává out/metric/ts/value, value null ignoruje, nula je platná hodnota. Ze sinceFor bere max obou kurzorů a při ts−last<570 s nepřidá; přesná hranice 570 projde. Budoucí last dává záporný rozdíl a blokuje, protože zde není readFrom budoucí fallback. Přidá jedinou dvojici pod metric, neposune kurzor a neporovnává změnu hodnoty. Denní součet není přírůstek od předchozího odečtu.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-cab6e891e12a8f7c"></a>
### `GlucoBiteSamples._bump`

**ID:** `SYMBOL-cab6e891e12a8f7c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:529`

```text
function _bump(key as Lang.String, by as Lang.Number) as Void
```

Pokusí se zvýšit číselnou diagnostickou stopu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** V jednom catch getValue/setValue; Number v zvýší o by, jiný typ začne na by. Nevrací potvrzení persistence, neomezuje znaménko/overflow a nepředstavuje skutečný počet zaručeně doručených vzorků.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-91b0ee7376af7949"></a>
### `GlucoBiteSamples._sampleTime`

**ID:** `SYMBOL-91b0ee7376af7949` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:537`

```text
function _sampleTime(sample) as Lang.Number or Null
```

Zkusí převzít epochový čas sample.when.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pokud sample.when není null, vrátí jeho value(); výjimka nebo absence→null. Nemá vlastní kontrolu třídy, rozsahu, budoucnosti nebo korekci hodin. Caller pouze filtruje ts>from.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-08ef14b807860541"></a>
### `GlucoBiteSamples._sampleValue`

**ID:** `SYMBOL-08ef14b807860541` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteSamples.mc:549`

```text
function _sampleValue(sample) as Lang.Number or Null
```

Zkusí převést dostupnou hodnotu vzorku na Number.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nenull sample.data předá toNumber, při absenci/chybě null. Číslo 0 nevynechává a zde nevaliduje fyziologické meze nebo senzorové sentinelové hodnoty. Desetinný podklad může převodem ztratit desetinnou část; server má vlastní přijímací validaci.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

## Soubor `GlucoBiteQueue.mc`

<a id="symbol-bdcd1ea14b86270c"></a>
### `GlucoBiteQueue`

**ID:** `SYMBOL-bdcd1ea14b86270c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:43`

```text
module GlucoBiteQueue
```

Spravuje omezenou místní frontu vzorků a adaptivní rozpočet síťové dávky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Background modul ukládá q_v2 jako pole [metric,ts,value] v pořadí vložení. Kapacita nejvýše 150, paměťový odhad ji může snížit; přenosový limit je samostatných 10..120, výchozí 40. Stage markery podporují obranu po přerušeném cyklu. Neposílá síť a neukládá spolehlivý archiv všech měření. Pořadí fronty není globální časové seřazení napříč metrikami.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-aec5d556de11a971"></a>
### `GlucoBiteQueue.actBudget`

**ID:** `SYMBOL-aec5d556de11a971` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:186`

```text
function actBudget() as Lang.Number
```

Odvodí maximální počet aktivit pro část váženého rozpočtu dávky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Celočíselně batchLimit/(2*6), nejméně1. Váha aktivity je 6 vzorkových jednotek; druhou část rozpočtu nechává senzorovým metrikám. Nejde o skutečné měření bajtů JSON nebo BLE, nevaliduje konkrétní délku aktivity a sám nic neodesílá.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-ebd9511bf59bfbf8"></a>
### `GlucoBiteQueue.enqueue`

**ID:** `SYMBOL-ebd9511bf59bfbf8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:219`

```text
function enqueue(collected as Lang.Dictionary) as Void
```

Pokusí se uložit nové dvojice do kapacitně a paměťově omezené fronty.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Null/prázdnou mapu ignoruje. Spočte velikosti Array hodnot, získá cap, zapíše STAGE_LOAD a změří freeMemory před _load. Při čitelné kladné paměti používá per 50, u n>=10 odhad(f0−freeAfterLoad)/n pouze v 20..200, room=(f0−1536)/(2*per), lim=min(cap,room) a nejméně 0. Předem zahodí prefix pro lim−add, pak přidá všechny [metric,ts,value] a znovu ořízne prefix na lim. Pořadí je pořadí klíčů/vzorků, ne seřazení timestampů. Zapíše stage=q.size a _save; po návratu bez výjimky posune lokální kurzory na maxima všech příchozích Number ts, včetně případně odříznutých vzorků. Neprovádí readback, plnou validaci vnitřních dvojic nebo transakční commit s kurzory/počítadlem. Celý catch je tichý a bez q_enq_err; stage čistí caller Background. Prázdný výsledek proto není potvrzení bezchybného sběru.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-5f9b4ba8714a62de"></a>
### `GlucoBiteQueue.batchLimit`

**ID:** `SYMBOL-5f9b4ba8714a62de` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:323`

```text
function batchLimit() as Lang.Number
```

Přečte platný naučený limit síťové dávky nebo výchozí 40.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Number batch_limit v uzavřeném 10..120 vrátí, ostatní typ nebo storage chyba→40. Nejde o kapacitu uložené fronty nebo počet aktivit. Nenastavuje nový stav.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-3ce438f4e8f763c9"></a>
### `GlucoBiteQueue.shrink`

**ID:** `SYMBOL-3ce438f4e8f763c9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:349`

```text
function shrink() as Void
```

Zmenší naučenou dávku nebo označí další selhání už na minimu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** V try čte batchLimit. Při cur<=10 uloží čas batch_floor_hit a zvýší batch_floor_n, limit nemění. Jinak půlí Number dělením, nejméně 10 a uloží. Samotný první přechod 20→10 ještě floorHit nevytvoří. Zápisy mohou selhat bez výsledku; neprokazují příčinu chyby nebo velikost skutečného přenosu.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-d27a71b58257027f"></a>
### `GlucoBiteQueue.floorHit`

**ID:** `SYMBOL-d27a71b58257027f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:376`

```text
function floorHit() as Lang.Boolean
```

Rozpozná přítomnost markeru selhání na nejmenší dávce.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue batch_floor_hit!=null, při chybě false. Nepožaduje Number nebo stáří markeru. Background při true odloží aktivity, aby malý přenos nezůstával blokovaný jejich vahou; skutečné aktivity se zde nemažou.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-c7ab50446aef427a"></a>
### `GlucoBiteQueue.grow`

**ID:** `SYMBOL-c7ab50446aef427a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:390`

```text
function grow() as Void
```

Pokusí se po úspěšné dávce zvednout limit o 8 a vyčistit řídicí stopy.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejprve smaže floor_hit a SEND_X v jednom try; pak čte batchLimit, při>=120 vrací, jinak přičte 8 a omezí na 120. Stopy se tedy čistí i při již maximálním limitu, ale první chyba může další kroky přeskočit. Floor_count nemaže. Neměří skutečný počet bajtů a sama nepotvrzuje serverový commit.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-9700dc7ee71db0ee"></a>
### `GlucoBiteQueue.snapshot`

**ID:** `SYMBOL-9700dc7ee71db0ee` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:418`

```text
function snapshot(actCount as Lang.Number) as Lang.Dictionary or Null
```

Sestaví neodebírající prefix vzorkové dávky s rozpočtem pro aktivity.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává actCount, načte frontu a při prázdné/chybě null. Limit=max(1,batchLimit−6*actCount), take=min(q.size,limit). Z prvních take seskupí podle metric na dvojice [ts,value], vrátí metrics a count. Nemaže frontu, neřadí podle času ani znovu nevaliduje strukturu. Caller má předat skutečný nezáporný počet vybraných aktivit; helper ho sám rozsahově neomezuje. Null může znamenat i chybu, nikoli jistou prázdnotu.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-ca5251ed01919061"></a>
### `GlucoBiteQueue.clearSent`

**ID:** `SYMBOL-ca5251ed01919061` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:447`

```text
function clearSent(count as Lang.Number) as Void
```

Pokusí se odebrat potvrzovanou délku prefixu fronty.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Count<=0 ignoruje. Znovu načte frontu; při count>=size smaže celý klíč, jinak uloží slice(count,size). Má catch bez úspěchového výsledku a neporovnává jednotlivé identifikátory nebo přijaté řádky. Background jej volá pro uložené pending_count při HTTP 200/201, i když tělo obsahuje rejected nebo není mapou. Tato metoda sama neověřuje commit, souběh změn fronty nebo úplnou historii.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-47adc1e6afbbcb4b"></a>
### `GlucoBiteQueue.cap`

**ID:** `SYMBOL-47adc1e6afbbcb4b` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:469`

```text
function cap() as Lang.Number
```

Vrátí naučenou kapacitu místní fronty nebo horních 150.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Number q_cap v30..149 použije, ostatní→150. Na rozdíl od mnoha getterů nemá vlastní catch storage čtení; outer enqueue jej chrání. Hodnota150 tedy není vždy skutečná kapacita při paměťovém omezení a recovery může mít jiný uložený stav.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-909bb75e7c092e24"></a>
### `GlucoBiteQueue.crashCheck`

**ID:** `SYMBOL-909bb75e7c092e24` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:489`

```text
function crashCheck(now as Lang.Number) as Lang.Number
```

Vyhodnotí zbylý stage marker a vybere omezení dalšího cyklu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez Number stage→0. Jinak jej smaže. První zbylý SEND bez SEND_X pouze uloží SEND_X=1 a vrátí 0 bez OOM počítadla. Další případy zvýší bg_oom_n a zkusí čas; ACT→2 (přeskočit aktivity), další SEND smaže SEND_X, zkusí shrink a vrátí 0. Ostatní zkusí recover(stage) a vrátí 1 (přeskočit tento sběr). Návraty mají význam až u Background._collectIntoQueue. Některé storage operace nemají catch; caller má vlastní ochranu. Název počítadla není diagnóza, že příčinou každé stopy byla skutečně paměť.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-3b8bbec0b34d28f2"></a>
### `GlucoBiteQueue.recover`

**ID:** `SYMBOL-3b8bbec0b34d28f2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:522`

```text
function recover(stage as Lang.Number) as Void
```

Sníží frontu nebo ji vymaže podle fáze přerušené práce.

**Vstupy, výsledek, účinky, chyby a návaznosti:** STAGE_FIX nebo STAGE_LOAD smaže q_v2 a zvýší q_wiped. Pro ostatní Number stage počítá c=max(30,stage*2/3), uloží q_cap, nastaví stage FIX, načte frontu a případně ořízne na c/2, potom marker smaže. Ořez je prefix v pořadí vložení, ne nejstarší timestamp globálně. Neověřuje výsledek storage a nemá celkový rollback; při dalším přerušení FIX vede příště k výmazu. Není automatická obnova ztraceného archivu.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-e50aadcad8a6097a"></a>
### `GlucoBiteQueue._load`

**ID:** `SYMBOL-e50aadcad8a6097a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:548`

```text
function _load() as Lang.Array
```

Vrátí uložené Array fronty nebo prázdné pole pro jiný typ.

**Vstupy, výsledek, účinky, chyby a návaznosti:** GetValue q_v2 nemá vlastní catch; pokud není Array, vrátí[]. Položky a jejich pořadí dále nevaliduje. Chybný typ a prázdná fronta se tedy v úspěšné větvi sloučí, storage výjimku zachytávají jen vybraní volající.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-53e1c94128e2a7cc"></a>
### `GlucoBiteQueue._save`

**ID:** `SYMBOL-53e1c94128e2a7cc` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:554`

```text
function _save(q as Lang.Array) as Void
```

Předá celé pole fronty k zápisu do storage.

**Vstupy, výsledek, účinky, chyby a návaznosti:** SetValue q_v2=q bez catch/readbacku/návratového potvrzení. Enqueue ji obaluje globálním catch a další lokální kurzory zapisuje až po nevyhozeném návratu. Není to transakce s počítadly, stage nebo serverem.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-25b8be5a2734913c"></a>
### `GlucoBiteQueue._free`

**ID:** `SYMBOL-25b8be5a2734913c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:559`

```text
function _free() as Lang.Number
```

Vrátí dostupnou paměť nebo sentinel při chybě měření.

**Vstupy, výsledek, účinky, chyby a návaznosti:** System.getSystemStats().freeMemory v bytech podle Garmin API, výjimka→−1. Kladný výsledek používá enqueue pro odhad room, nula nebo sentinel tento odhad vypne. Nejde o volné místo databáze, disk nebo změřenou spotřebu každého vzorku.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-9948dbe2f2aa5732"></a>
### `GlucoBiteQueue._bump`

**ID:** `SYMBOL-9948dbe2f2aa5732` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:563`

```text
function _bump(key as Lang.String, by as Lang.Number) as Void
```

Pokusí se zvýšit lokální diagnostické počítadlo.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Get/set v catch, Number zvýší o by, jiný typ začne na by. Nemá readback ani vazbu na úspěšný následný zápis fronty. Proto samotný čítač ořezu není transakční důkaz, že následná změna q_v2 vždy uspěla.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

<a id="symbol-14e88c6c8cec5335"></a>
### `GlucoBiteQueue._cut`

**ID:** `SYMBOL-14e88c6c8cec5335` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteQueue.mc:586`

```text
function _cut(q as Lang.Array, drop as Lang.Number) as Lang.Array
```

Zaznamená zamýšlené odebrání prefixu a vrátí jeho zbytek.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Zvýší q_dropped o drop přes best-effort _bump a vrátí q.slice(drop,q.size). Sám nový zbytek neukládá, nevaliduje rozsah drop ani neporovnává časové známky. Při pozdějším selhání _save může počítadlo přesto zůstat zvýšené; callers připravují rozumný kladný počet. Nejde o potvrzené odeslání nebo serverové rejected.

**Ověření:** Individuální čtení původního těla a konkrétních vazeb. Bez nového vykonaného Monkey C, skutečné historie senzorů, storage, sítě, zařízení nebo klinického ověření.

**Souvislosti:** [Tok sběru a přenosu](../../technika/garmin-sber-fronta-kurzory.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Serverový příjem](../../technika/garmin-ciq-prenos.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-sber-fronta-kurzory-20261024).

