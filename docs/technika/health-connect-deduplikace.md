# Health Connect: mobilní deduplikace vzorků

Čistá knihovna `health_connect_dedup.dart` má 162 řádků a 12 individuálních definic. [Reference všech definic](../reference/mobile/health-connect-deduplikace.md) uvádí konkrétní osmipolové významy a tři stabilní callback role. Knihovna sama nečte Health Connect ani účet, neodesílá HTTP a nerozhoduje o oprávnění. Most a aplikační filtrování jsou v [čtecí službě](health-connect-sluzba.md), kadence přenosu v [synchronizaci na popředí](health-connect-popredi.md).

Je to **vlastní pravidlo aplikace pro slučování zdrojových vzorků**. Časový překryv se pro součtovou metriku považuje za duplicitní část; zbylé části se připočtou. To neověřuje, že jde fyzicky o stejný pohyb nebo že přednostní zdroj měří pravdivěji. U bodových metrik se vybírá jeden odhad stejné metriky ve stejném okamžiku. Pravidla neslouží jako klinické hodnocení.

## Vstupní vzorek a skutečné použití

`SourceSample` má `source`, `from`, `to`, `value`, `metric` a `tag`. Konstruktor vyžaduje jméno a dva časy; value defaultuje na 0, metric na prázdný text a tag na null. Neověřuje směr intervalu, hodnotu nebo jednotku. Final pole udržují odkazy, nejde o hluboké zmrazení objektu v tag.

Produkční `_toSamples` předává jméno zdroje z `HealthDataPoint.sourceName`, původní `dateFrom/dateTo`, numeric value převedenou na double nebo 0 pro jiný typ hodnoty, `type.toString()` jako metric a původní bod jako tag. `_bySourcePriority` a `_dedupInstantPoints` po výpočtu vracejí tag přetypovaný na původní HealthDataPoint. Cizí null nebo nesprávný tag by tuto projekci nesplnil; produkční most jej sám nastavuje.

`sumWithoutOverlap` se volá odděleně pro kroky a kalorie. Spánek nepoužívá součet value: čtecí parser má společné pokrytí pro DEEP/REM/LIGHT a jiné společné pokrytí pro celkový ASLEEP+fáze spánek. `dedupInstant` se použije na HR/RHR a SpO2 ještě před tvorbou timeline a průměrů. Pluginové odstranění bitově shodných bodů je jiný, předchozí krok; tato knihovna jej sama nevolá. Výsledné null/nula pravidlo a preference Garmin CIQ jsou až v parseru a nejsou invariantem této čisté knihovny.

## Priorita zdrojů je součet délek

`orderBySourcePriority` projde celou předanou sadu a pro každý **přesný** text source vypočte dvě čísla:

1. Součet `max(to.difference(from).inMilliseconds,0)` všech jeho záznamů.
2. Počet všech jeho záznamů, včetně nulových či obrácených intervalů.

Nejprve jde větší součet délek, potom větší počet, abecedně menší source, dřívější from a dřívější to. Text se netrimuje ani nesjednocuje podle velikosti písmen. Prázdné jméno je také samostatný zdroj. Délka kratší než milisekunda se v prvním skóre zkrátí. Nejde o celodenní historii zdroje, nýbrž jen o právě předanou sadu.

**První skóre není sjednocené pokrytí.** Dva překrývající se desetiminutové záznamy zdroje A dávají A dvacet minut skóre, i když pokrývají stejných deset minut. Jediný patnáctiminutový záznam B má skóre patnáct. A pak dostane přednost při přidělování překryvu. Počet záznamů zase nerozlišuje mezi skutečně hustým měřením a opakováním vstupů.

Funkce třídí novou kopii seznamu; původní pořadí seznamu nemění a objekty neklonuje. Při stejné source/from/to vrací komparátor 0 i pro různé value, metric nebo tag. **Hodnotový tie-break chybí** a stabilní pořadí při takové shodě není garantováno. Komentář o naprosté nezávislosti na vstupním pořadí je proto širší než skutečná definice. Běžné příklady s různými jmény zdrojů mohou být jednoznačné; neprokazují tím všechny konflikty téhož zdroje a času.

## Pokrytí intervalů

`IntervalCoverage` udržuje ve své instanci sloučené polootevřené milisekundové intervaly `[from,to)`. Každý `claimMillis` nejdříve odečte součet průniků se stavem, pak přidá **celý** nový interval a znovu jej slije. Dotýkající se intervaly se také spojí. Díky udržovanému sjednocení se následný průnik sečte jen jednou. Nové nepokryté milisekundy se vracejí nejméně jako 0. `to<=from` vrátí 0 bez změny stavu.

Příklad: `[0,1000)` vrátí 1000, následný `[500,1500)` vrátí 500, protože prvních 500 z tohoto druhého intervalu již leží v pokrytí. Opakování `[0,1000)` pak vrací 0. Načasování tu znamená epoch souřadnice, nikoli čtení aktuálních hodin.

`claimSeconds` převádí DateTime na epoch milisekundy, zavolá tento claim a výsledek **každého jednotlivého přidání** zkrátí `~/1000`. Současně rezervuje i přírůstek menší než sekunda. Dvě sousední nová pokrytí po 600 ms proto vrátí 0 a 0 sekund, ačkoli jejich unie má 1200 ms. Nelze zaměnit součet takto zkrácených přírůstků s jedním závěrečným zkrácením celkové sjednocené délky. Mikrosekundová přesnost DateTime se před claim ztrácí.

Každá instance má vlastní stav bez reset API nebo IO. Předání různých metrik do stejné instance je samo neoddělí. Pořadí claim volání určuje, komu připadne překryv; parser proto používá prioritní pořadí pro fáze a zvláštní coverage pro celkový spánek. Vlastní význam celkového spánku a jeho povolených typů patří již samostatné čtecí službě, nevzniká zde druhá konkurenční definice téhož aplikačního pravidla.

## Poměrný součet hodnot

`sumWithoutOverlap` začíná s novým prázdným coverage a double total. Prochází prioritně seřazené vzorky. Pro kladnou délku přidá:

`value × nově_nepokryté_milisekundy / délka_intervalu_v_milisekundách`

Tím předpokládá rovnoměrné rozložení hodnoty v jejím intervalu. Pokud dřívější vzorek pokryl celou oblast, příspěvek je 0; je-li nová polovina, přidá polovinu value. Teprve **celkový** total se vrací přes `round`, nikoli zaokrouhlením každého příspěvku.

Pro hodnotu 600 v minutách 0–10, další hodnotu 600 téhož zdroje v minutách 20–30 a nižší prioritu s hodnotou 200 v minutách 5–15 vyjde 600+600+100=1300. Nová část 10–15 se nezahodí. Je to ruční odvození z výrazu, ne důkaz skutečně uskutečněných 1300 kroků.

Zvláštní větev přijímá i `to<=from`: zabere umělý milisekundový bod `[from,from+1)` a při jeho novosti přidá **celou** value. Obrácený interval se tedy neodmítne jako chyba a může přispět podobně jako nulový. Dva různé mikrookamžiky v téže epoch milisekundě mohou v této větvi kolidovat. Nenulové intervaly mohou tentýž bod také pokrýt.

Funkce nemá finite, unit, physiological ani nonnegative validaci. Záporná value může snížit součet; NaN nebo Infinity se může projevit chybou při `round`. Stejnou coverage používá pro celý seznam bez ohledu na `metric`. Homogenní skupiny vytváří produkční caller, ale libovolný samostatný volající tuto podmínku automaticky nedostane. Negativní výsledek helperu a jeho pozdější převod na null či nulu v parseru jsou různé kroky.

## Okamžité metriky: přesný mikročas

`dedupInstant` prochází stejné prioritní pořadí, ale používá množinu klíčů:

`metric | from.toUtc().microsecondsSinceEpoch`

První vzorek daného klíče zůstane. Jiná metrika ve stejný okamžik zůstane také; jiný mikročas téže metriky je další klíč. Nejde o minutový bucket, jednu sekundu tolerance ani milisekundové pokrytí. Dva zápisy téhož okamžiku s různými UTC offsety mají stejný klíč. `to` a value nejsou v klíči. Nakonec se výsledek seřadí podle from; pořadí různých metrik v úplně stejný čas není tímto posledním komparátorem určeno.

Defaultní prázdná metric není zástupný symbol. Vzorek s metric prázdnou a druhý s metric `steps` ve stejný okamžik musí zůstat oba. Pro samostatný důkaz mikročasové hranice mají mít oba vzorky stejný source i metric a lišit se jen časem. Tyto předpoklady rozlišují ruční příklady a [izolovaný případ 037](health-connect-overeni-dedup.md).

Knihovna nezaznamenává počet zahozených konfliktů a nerozlišuje shodnou a rozdílnou value. Pro stejné source/from/to a konfliktní value nadále platí mez chybějícího tie-breaku. Algoritmus dokládá výběr podle vlastních kritérií, nikoli fyzickou duplicitu nebo přednost správnějšího zdravotního měření.

## Mobil a server mají jiné algoritmy

| Vrstva | Identita překryvu / priority | Co neslibuje |
| --- | --- | --- |
| Mobilní součet | Milisekundové coverage; priorita součet kladných délek, počet, source, from, to. | Neoddělí smíchané metric a nevaliduje hodnoty. |
| Mobilní instant dedup | metric + přesný UTC mikročas; stejné source pořadí. | Nedělá minutové buckety a nemá value tie-break. |
| Server `dedup_hr_points` | Přesný normalizovaný timestamp; počet zdroje v jedné dávce, normalizovaný source text, původní index. | Nepřebírá mobilní délkové skóre a nerozděluje různé HR metriky stejným mobilním klíčem. |
| Databázový insert HR | Unikátní uživatel + timestamp, konflikt se přeskočí. | Nový konfliktní tep proti již existujícímu DB řádku nemusí být aktualizován. |

Serverovou prioritu dávky, počty saved/skipped a vstupní hranice popisují [samostatné serverové kontrakty](health-connect-ingest-cas.md). Stránkování po defaultních 2000 bodech je kontrakt foreground uploaderu s existující serverovou hranicí; po rozdělení může server počítat prioritu z každé jiné dávky. Klientský bool přenosu nevypovídá o per-item výsledku. Denní COALESCE je další odlišné serverové pravidlo.

Vybrané větve mají [37 přijatých izolovaných případů](health-connect-overeni-dedup.md). Čísla i meze jednotlivých případů odlišují čistý pomocník od čtení platformy, celého parseru, synchronizace nebo klinického ověření.

<a id="calc-hc-mobile-interval-weight"></a>
## Mobilní priorita zdrojů a poměrné intervalové součty — karta pravidla

**CALC-HC-MOBILE-INTERVAL-WEIGHT.** Vstupem jsou pojmenované vzorky s časy a hodnotou v původní jednotce. Výstup a přesné pořadí výpočtu uvádějí předchozí oddíly této kapitoly. Pro tento kontrakt je přiřazeno 30 [izolovaných případů](health-connect-overeni-dedup.md); přiřazení není instrumentovaným měřením všech větví. Prázdný vstup a neplatné hodnoty mají chování uvedené výše, žádná klinická validace se nedoplňuje.

<a id="calc-hc-mobile-instant-selection"></a>
## Mobilní výběr okamžitého vzorku podle metriky a UTC mikročasu — karta pravidla

**CALC-HC-MOBILE-INSTANT-SELECTION.** Vstupem jsou pojmenované vzorky s časy a hodnotou v původní jednotce. Výstup a přesné pořadí výpočtu uvádějí předchozí oddíly této kapitoly. Pro tento kontrakt je přiřazeno 7 [izolovaných případů](health-connect-overeni-dedup.md); přiřazení není instrumentovaným měřením všech větví. Prázdný vstup a neplatné hodnoty mají chování uvedené výše, žádná klinická validace se nedoplňuje.
