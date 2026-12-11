# Health Connect: mobilní intervalová a okamžitá deduplikace

Úplný source-only přezkum souboru: 12 individuálních významů, každý s osmi poli. [Technické souvislosti](../../technika/health-connect-deduplikace.md). Žádná aplikace, plugin, úložiště ani síť se tímto přezkumem nevykonávaly.

Původní inventurní ID, řádky, signatury a celé syntax spany jsou zachovány. Samostatná declaration metadata ukazují skutečnou deklaraci po úvodních komentářích/anotacích. Zobrazené prototypy používají čistou deklaraci; původní inventurní text se eviduje odděleně.

<a id="symbol-b392d8dee58d1b1c"></a>
## SourceSample

`SYMBOL-b392d8dee58d1b1c` · `class` · zdrojové řádky 25–46 · skutečná deklarace ř. 30

```dart
class SourceSample
```

**Účel:** Přenáší jeden zdrojový vzorek mezi mostem HealthConnectService a čistou intervalovou deduplikací.

**Vstupy:** Objekt obsahuje source, from, to, value, metric a nepovinný tag; jediný explicitní konstruktor je const SourceSample.

**Výstup:** Instance se šesti final poli; tag smí nést původní HealthDataPoint, jehož odkaz se později vrací volajícímu.

**Postup:** Neobsahuje výpočet ani vlastní rovnost. Intervalové funkce používají from/to a value; instant dedup navíc metric, priorita source. Původní objekty se kopírováním seznamu neklonují.

**Účinky:** Pouze data v paměti, bez pluginu, úložiště, JSON či sítě.

**Chyby a meze:** Nevynucuje kladnou délku, konečnou či kladnou value, jednotku, normalizované jméno zdroje ani metrickou homogenitu seznamu. Final tag nečiní cizí objekt hluboce neměnným.

**Skutečné vazby:** HealthConnectService._toSamples nastavuje sourceName, dateFrom/dateTo, numericValue nebo 0, type.toString a původní bod v tag. Používají orderBySourcePriority, sumWithoutOverlap a dedupInstant.

**Čas a souběh:** Časy zůstávají předanými DateTime. Intervalové pokrytí používá epoch milisekundy, instant klíč UTC mikrosekundy; model nemá účet, datum dne, TTL ani vlastní souběžnou ochranu.

<a id="symbol-30ae5c692f87ede1"></a>
## SourceSample.new

`SYMBOL-30ae5c692f87ede1` · `constructor` · zdrojové řádky 31–38 · skutečná deklarace ř. 31

```dart
const SourceSample({
    required this.source,
    required this.from,
    required this.to,
    this.value = 0,
    this.metric = '',
    this.tag,
  })
```

**Účel:** Sestaví explicitní vzorek s výchozí hodnotou a metrikou pro následné pomocné algoritmy.

**Vstupy:** Povinné source:String, from:DateTime a to:DateTime; value:double=0, metric:String prázdný řetězec, tag:Object?=null.

**Výstup:** Nový const-kompatibilní SourceSample, pole přesně z argumentů.

**Postup:** Field-formal parametry přiřadí všech šest polí bez transformace. Prázdná výchozí metric je skutečnou součástí instant klíče, nikoli aliasem libovolného typu.

**Účinky:** Alokace objektu či použití const instance; žádná IO operace.

**Chyby a meze:** Žádné asserty, validace délky nebo konečnosti. Dva vzorky se stejným časem, ale metric prázdnou a metric steps, tvoří v dedupInstant dva klíče.

**Skutečné vazby:** _toSamples předává všechna pole včetně type.toString; izolovaní volající mohou využít defaulty. Neprovádí přístup k Health Connect.

**Čas a souběh:** Ponechává zónu a přesnost argumentů. Nevytváří aktuální timestamp, pořadí ani účetní vazbu.

<a id="symbol-aa29da56bb2fe1e2"></a>
## IntervalCoverage

`SYMBOL-aa29da56bb2fe1e2` · `class` · zdrojové řádky 48–91 · skutečná deklarace ř. 49

```dart
class IntervalCoverage
```

**Účel:** Udržuje v jedné instanci sjednocení již zabraných intervalů pro odečítání překryvů.

**Vstupy:** Výchozí stav je prázdný soukromý seznam _merged; nové intervaly přicházejí přes claimMillis či claimSeconds.

**Výstup:** Stavový pomocník vracející dosud nepokryté části při jednotlivých claim voláních.

**Postup:** Každé platné zabrání přidá interval a slije seřazené překryvy i dotyky. Uložené intervaly jsou polootevřené a navzájem oddělené, takže součet průniků nezapočítává stejnou část dvakrát.

**Účinky:** Mění pouze vlastní seznam v paměti; nemá reset, serializaci ani externí sdílené úložiště.

**Chyby a meze:** Instance neodděluje metriky nebo dny sama. Neplatný či nulový interval claimMillis nic nezabere. Časová přesnost je milisekundová.

**Skutečné vazby:** sumWithoutOverlap vytváří novou instanci pro každý součet. HealthConnectService.parseData vytváří zvlášť pokrytí fází a celkového spánku.

**Čas a souběh:** Volání jsou synchronní a pořadí rozhoduje o tom, kdo si překryv přivlastní. Stav přežívá mezi voláními pouze v téže instanci.

<a id="symbol-ce2b0471ec23e27a"></a>
## IntervalCoverage.claimMillis

`SYMBOL-ce2b0471ec23e27a` · `method` · zdrojové řádky 52–66 · skutečná deklarace ř. 54

```dart
int claimMillis(int from, int to)
```

**Účel:** Vrátí počet dosud nepokrytých milisekund vstupního intervalu a celý interval ihned zaznamená jako zabraný.

**Vstupy:** Celá čísla from a to v jedné časové soustavě; běžní volající používají millisecondsSinceEpoch.

**Výstup:** Nezáporný int; pro to<=from vždy 0, pro celý již zabraný interval 0.

**Postup:** Při kladné délce sečte kladné průniky se všemi již sloučenými intervaly, přidá [from,to], zavolá _mergeAll a vrátí max((to-from)-overlap,0). Dotyk hranic má průnik 0.

**Účinky:** Platný interval rozšíří _merged i tehdy, když je příspěvek 0. Neplatný interval seznam nemění.

**Chyby a meze:** Nemá validaci epochy, metriky, dne nebo záporných absolutních časů; záporná epocha je normální celé číslo. Nedělá převod na sekundy.

**Skutečné vazby:** claimSeconds převádí DateTime; sumWithoutOverlap předává běžný interval nebo umělý bod [from,from+1).

**Čas a souběh:** Synchronní změna instance. Každý další claim vychází z již slitého stavu; nesdílí globální pokrytí mezi samostatnými výpočty.

<a id="symbol-204a5cd1a809ccba"></a>
## IntervalCoverage.claimSeconds

`SYMBOL-204a5cd1a809ccba` · `method` · zdrojové řádky 68–73 · skutečná deklarace ř. 69

```dart
int claimSeconds(DateTime from, DateTime to)
```

**Účel:** Převede časový interval na nově zabrané celé sekundy pro spánkové součty.

**Vstupy:** from a to jako DateTime; obě hodnoty se převádějí na millisecondsSinceEpoch.

**Výstup:** int nepokrytých milisekund z claimMillis celočíselně dělený 1000.

**Postup:** Nejdříve claimMillis zabere celý milisekundový interval a teprve vrácený přírůstek se zkrátí pomocí ~/1000. Zkracuje se každé jednotlivé přidání, nikoli až celková sjednocená délka.

**Účinky:** Mění stejné _merged jako claimMillis; i přírůstek menší než sekunda rezervuje milisekundy, přestože vrátí 0 sekund.

**Chyby a meze:** Mikrosekundy se převodem na milisekundy neuchovají. Dva oddělené přírůstky po 600 ms dají 0+0 sekund, ačkoli dohromady mají 1200 ms. Neplatný směr vrací 0.

**Skutečné vazby:** HealthConnectService.parseData pro DEEP/REM/LIGHT a pro samostatný celkový ASLEEP+fáze union.

**Čas a souběh:** Pracuje se skutečnými epoch časy včetně jejich offsetu. Je synchronní; priorita dřívějších claim volání rozhoduje o přiřazení překryvu fázi.

<a id="symbol-a24a1283de568cd4"></a>
## IntervalCoverage._mergeAll

`SYMBOL-a24a1283de568cd4` · `method` · zdrojové řádky 75–90 · skutečná deklarace ř. 77

```dart
void _mergeAll()
```

**Účel:** Obnoví uspořádané nepřekrývající se pokrytí po přidání intervalu.

**Vstupy:** Aktuální soukromý seznam _merged, doplněný claimMillis o interval s kladnou délkou.

**Výstup:** void; _merged se přepíše novým sloučeným seznamem.

**Postup:** Sort podle počátečního int. První či od předchozího konce vzdálený interval přidá kopií; překryv nebo dotyk prodlouží poslední konec jen tehdy, když sahá dál. Nakonec clear a addAll(out).

**Účinky:** Mutace a nové dvouprvkové seznamy uvnitř instance; žádné IO.

**Chyby a meze:** Předpokládá vnitřní dvouprvkové intervaly vzniklé claimMillis. Rovné počátky nepotřebují stabilní sort, protože výsledná sjednocená oblast zůstává stejná.

**Skutečné vazby:** Výhradně claimMillis po přidání kladného intervalu; používá vlastní startComparator callback.

**Čas a souběh:** Synchronní operace nad milisekundovými celými čísly. Spojení dotýkajících se intervalů nepřidává dobu mezi nimi.

<a id="symbol-c30432ebc2b7b042"></a>
## IntervalCoverage._mergeAll.@sort:1

`SYMBOL-c30432ebc2b7b042` · `callback` · zdrojové řádky 78–78 · skutečná deklarace ř. 78

```dart
(a, b)
```

Stabilní role: `hc.coverage.interval.startComparator`.

**Účel:** Určuje vzestupné pořadí počátků interních intervalů před slučováním.

**Vstupy:** a a b jsou interní dvojice int [from,to].

**Výstup:** Znaménko výsledku a[0].compareTo(b[0]); 0 při shodném počátku.

**Postup:** Porovná pouze první prvek, konec ani délku nebere jako další kritérium.

**Účinky:** Callback sám nic nemění; okolní List.sort přeuspořádá _merged.

**Chyby a meze:** Nemá kontrolu délky seznamů, protože vstupy vytváří claimMillis. Shoda počátků nepředepisuje pořadí konců.

**Skutečné vazby:** IntervalCoverage._mergeAll; stabilní role hc.coverage.interval.startComparator.

**Čas a souběh:** Synchronní číselné porovnání epoch milisekund bez čtení hodin nebo účtu.

<a id="symbol-8b289633e79a8a9f"></a>
## orderBySourcePriority

`SYMBOL-8b289633e79a8a9f` · `function` · zdrojové řádky 93–123 · skutečná deklarace ř. 98

```dart
List<SourceSample> orderBySourcePriority(List<SourceSample> samples)
```

**Účel:** Připraví pořadí vzorků, v němž další dedup funkce přidělují překryvy a vybírají vítěze.

**Vstupy:** Seznam SourceSample; funkce přijme i prázdná či různě psaná jména source a libovolné metriky.

**Výstup:** Nový seřazený List\<SourceSample> se stejnými původními objekty; vstupní seznam nepřerovnává.

**Postup:** Pro každý přesný source sečte kladné inMilliseconds délky jednotlivých záznamů a spočte všechny záznamy včetně nulových či obrácených. Kopii seřadí podle součtu délek sestupně, počtu sestupně, source vzestupně, from vzestupně a to vzestupně.

**Účinky:** Lokální dvě mapy a seřazená kopie; bez IO a změny polí vzorků.

**Chyby a meze:** Součet délek není sjednocené pokrytí: duplicitní či překrývající se záznamy jednoho zdroje jeho skóre zvýší. Nejde o ověřenou kvalitu zařízení. Při shodě source/from/to chybí value, metric a tag jako další kritéria; úplnou nezávislost na pořadí nelze tvrdit.

**Skutečné vazby:** sumWithoutOverlap, dedupInstant a HealthConnectService._bySourcePriority pro spánkové intervaly. Pluginové bitové odstranění duplicit je samostatný předchozí krok.

**Čas a souběh:** Časové délky se počítají z rozdílu DateTime v celých milisekundách, ne z kalendářního dne. Bez TTL, účtu či globální historie zdroje; priorita je jen z právě předané sady.

<a id="symbol-92a40dcafc6a7791"></a>
## orderBySourcePriority.@sort:1

`SYMBOL-92a40dcafc6a7791` · `callback` · zdrojové řádky 109–121 · skutečná deklarace ř. 109

```dart
(a, b)
```

Stabilní role: `hc.dedup.sourcePriority.comparator`.

**Účel:** Porovnává dvě položky podle předem spočtené priority zdroje a jejich časů.

**Vstupy:** a,b:SourceSample a uzavřené mapy durationBySource/countBySource pro celý vstupní seznam.

**Výstup:** int komparátor; záporný dává přednost a.

**Postup:** Nejprve durB.compareTo(durA), při shodě cntB.compareTo(cntA), pak a.source.compareTo(b.source), a.from.compareTo(b.from), nakonec a.to.compareTo(b.to).

**Účinky:** Pouze čte mapy a pole; okolní sort mění novou kopii seznamu.

**Chyby a meze:** Vrátí 0 pro stejné source/from/to i při rozdílné value či metric. Neobsahuje hodnotový rozhodovač ani příslib stabilního řazení shod.

**Skutečné vazby:** orderBySourcePriority; stabilní role hc.dedup.sourcePriority.comparator.

**Čas a souběh:** Porovnává časy jako DateTime okamžiky; nepotřebuje aktuální hodiny. Skóre je zachyceno pro jediný synchronní běh funkce.

<a id="symbol-4ce71a3371b3c49c"></a>
## sumWithoutOverlap

`SYMBOL-4ce71a3371b3c49c` · `function` · zdrojové řádky 125–146 · skutečná deklarace ř. 130

```dart
int sumWithoutOverlap(List<SourceSample> samples)
```

**Účel:** Sečte hodnoty intervalových měření s poměrným odečtem již pokrytého času.

**Vstupy:** Seznam SourceSample pro jednu součtovou metriku; produkčně kroky nebo kalorie z _toSamples.

**Výstup:** int vzniklý total.round(); prázdný seznam dává 0.

**Postup:** V pořadí orderBySourcePriority vytváří společné IntervalCoverage. Kladný milisekundový interval přidá value×uncovered/(to-from). Při to<=from místo intervalu zabere bod [from,from+1) a při nepokrytí přidá celou value. Závěrem zaokrouhlí až součet double.

**Účinky:** Nová lokální coverage a mezisoučet; vstup a zdrojové objekty beze změny.

**Chyby a meze:** Předpoklad rovnoměrného rozložení hodnoty v intervalu je vlastní pravidlo aplikace. Obrácený interval se zpracuje jako bod, ne odmítne. Není finite, unit ani negative kontrola; NaN/Infinity může selhat při round a záporné hodnoty mohou snížit výsledek. metric se zde neodděluje, takže cizí směs metrik sdílí pokrytí.

**Skutečné vazby:** HealthConnectService._sumWithoutOverlap z parseData zvlášť pro steps a total calories; spánek používá claimSeconds jiným postupem.

**Čas a souběh:** Intervaly a bodová náhrada mají milisekundovou přesnost, takže blízké submilisekundové body mohou kolidovat. Výpočet je synchronní a každé volání má nové prázdné pokrytí.

<a id="symbol-e2273fd577bf840d"></a>
## dedupInstant

`SYMBOL-e2273fd577bf840d` · `function` · zdrojové řádky 148–162 · skutečná deklarace ř. 153

```dart
List<SourceSample> dedupInstant(List<SourceSample> samples)
```

**Účel:** Z více odhadů jedné metriky v přesně stejný okamžik vybere první podle priority zdroje.

**Vstupy:** Seznam SourceSample, jejichž metric a from určují identitu. Produkční most předává typ měření jako metric a původní HealthDataPoint v tag.

**Výstup:** Nový seznam vybraných původních vzorků seřazený vzestupně podle from; prázdný vstup dává prázdný seznam.

**Postup:** Projde orderBySourcePriority a přidá vzorek jen při novém klíči metric|from.toUtc().microsecondsSinceEpoch. Poté výsledný seznam seřadí časově. Různá metric zachová i dva vzorky ve stejném okamžiku.

**Účinky:** Pouze lokální množina klíčů a seznam, žádná změna vstupu, IO ani ukládání konfliktů.

**Chyby a meze:** Nejde o minutové buckety ani toleranci jedné sekundy. value a to nejsou součástí dedup klíče; při úplné shodě komparátoru není hodnotový tie-break. Nevrací počet zahozených konfliktů a nevaliduje rozsah hodnot.

**Skutečné vazby:** HealthConnectService._dedupInstantPoints pro HR/RHR a SpO2 před stavbou timeline a průměrů. Backend dedup_hr_points je oddělený algoritmus s jinými prioritami.

**Čas a souběh:** Klíč používá přesný UTC mikročas, stejné okamžiky z různých zón kolidují. Koncový sort pouze podle from neurčuje vzájemné pořadí různých metrik se stejným časem.

<a id="symbol-91febbe683a0197e"></a>
## dedupInstant.@sort:1

`SYMBOL-91febbe683a0197e` · `callback` · zdrojové řádky 160–160 · skutečná deklarace ř. 160

```dart
(a, b)
```

Stabilní role: `hc.instant.timelineComparator`.

**Účel:** Obnoví časové pořadí vybraných okamžitých vzorků po prioritním výběru.

**Vstupy:** a,b:SourceSample z již deduplikovaného výsledku.

**Výstup:** a.from.compareTo(b.from), tedy vzestupný čas a 0 při stejném okamžiku.

**Postup:** Čte pouze from. Nerozhoduje znovu o vítězi stejného dedup klíče a nepřidává source či metric jako druhé řazení.

**Účinky:** Sám bez mutace; okolní sort přeuspořádá výsledný seznam.

**Chyby a meze:** Při různých metrikách ve stejný čas se nezaručuje jejich vzájemné pořadí. Žádná validace nebo zaokrouhlení času.

**Skutečné vazby:** dedupInstant; stabilní role hc.instant.timelineComparator.

**Čas a souběh:** Synchronní porovnání skutečných okamžiků; nečte DateTime.now a nesdílí stav.

[Vykonané vybrané případy a jejich meze](health-connect-overeni-dedup.md) doplňují zdrojový význam; nejde o měření úplného pokrytí všech větví.
