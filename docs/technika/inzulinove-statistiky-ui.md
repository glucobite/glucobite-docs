# Inzulinové statistiky: místní dávky, serverové sekce a skutečný význam grafů

Přehled na `/insulin-statistics` spojuje místní dávky se šesti serverovými sekcemi. Den ukazuje pouze výživu vybraného kalendářního dne. Týden, měsíc a tři měsíce používají různé datové proudy a meze; výběr stejného názvu období nezaručuje, že všechny karty čerpají totožné časové okno nebo společný serverový snímek.

[109 individuálních definic](../reference/mobile/inzulinove-statistiky-ui.md) · [Statistický klient a modely](../reference/mobile/statistiky-klient.md) · [CGM API](statistiky-cgm-api.md) · [Dávky podle kategorií](statistiky-jidla-api.md) · [Místní dávky DAO](inzulinove-davky-dao.md) · [Výživa dne](../reference/mobile/karta-vyzivy-dne.md)

## Vstup do stránky a životnost

AppRouter má v třetí StatefulShellBranch jedinou root trasu `/insulin-statistics` s const InsulinStatisticsPage. Shell ukazuje třetí lokalizovaný štítek `navStatistics`; jeho `_onTabTapped` deleguje do TabNavigace. Samotná route nepředává období, osobu, datum nebo dávku. Page nemá vlastní auth policy; platí centrální router a zvolená DI infrastruktura.

Nový state začíná `week`, dnešním lokálním `DateUtils.dateOnly(DateTime.now())`, prázdnými dávkami, loading=true a šesti StatsResult.empty. V initState se z GetIt ApiClient.dio vytvoří StatisticsService a začne `_nactiVse`. Při zachování shell větve se již vytvořený state může zachovat. Tento soubor nemá observer návratu do popředí, pravidelný timer, ruční refresh/retry ani dispose s rušením requestů. Text „zkuste to za chvíli znovu“ není tlačítko, které by zde request provedlo.

## Jedna generace, dva nezávislé načítací toky

Každé `_nactiVse` zvýší `_requestGen` a zachytí stejné gen pro lokální dávky i server. Guard `_platne(gen)` znamená `mounted && gen==_requestGen`. Starší výsledky tak nesmějí commitnout přes novější požadavek. Jde o ochranu místního zápisu, nikoli zrušení DB/HTTP nebo generační hranici účtu.

Při `day` se loading nastaví false a oba loadery se přeskočí. Nové gen zneplatní staré statistické odpovědi. Výživu dne si pak načítá NutritionDayCard sama; její didUpdateWidget reaguje na nový den a má vlastní gen. Nejde o volání šesti statistických endpointů pro kalendářní den.

U ostatních rozsahů se `_loadData(gen)` a `_loadStats(gen)` spustí bez await. Lokální větev ihned nastaví loading=true. Tento jediný bool řídí spinner celé obrazovky. Serverová větev jej nemění.

| Zdroj | Vstup a pořadí | Meze |
|---|---|---|
| Místní dávky | DAO getForStatistics od lokální dnešní půlnoci minus Duration(days), do zachyceného now | Obě meze inclusive; isDeleted=false, isPrime=false; timestamp desc |
| CGM přehled | GET `/api/v1/statistics/cgm-stats`, days | 7 / 30 / 90 |
| Denní TIR | GET `/api/v1/statistics/daily-tir`, days | 7 / 30 / 90 |
| IOB × CGM | GET `/api/v1/statistics/iob-cgm-overlay`, hours | min(days×24,168); nejvýš 7 dní |
| Stres × CGM | GET `/api/v1/statistics/stress-cgm`, days | min(days,30) |
| ISF | GET `/api/v1/statistics/isf-estimates` | Bez zvoleného range parametru |
| Dávky dle kategorií | GET `/api/v1/statistics/meal-dose-stats`, days | 7 / 30 / 90 |

Getter `_selectedDays` vrací day 1, week 7, month 30 a pro každý jiný řetězec 90. Měsíc zde není kalendářní měsíc. Běžný selector nabízí pouze čtyři známé možnosti; opětovný klik na aktivní možnost také zahájí nový load.

První čtyři serverové Future se vytvoří před prvním await, tedy běží souběžně. Potom se postupně vyzvednou jejich výsledky, teprve následně se awaituje ISF a nakonec mealDose. Všech šest fields se commitne najednou až po dokončení poslední větve a platném gen. Mezi jednotlivými await se gen nekontroluje; starý požadavek může pokračovat v navazujících GET i po zneplatnění. Nelze slibovat společný serverový čas nebo atomickou čtecí transakci.

StatisticsService zachytí Dio/parse chybu a vrátí failed konkrétní sekce. Vnější catch stránky je pro další chybu mimo tento kontrakt: loguje a při platném gen nastaví všech šest sekcí failed. Lokální DAO loader naproti tomu nemá try/catch/finally. Pokud jeho Future selže, nezíská se zde nový `_doses` a loading se touto větví nevrátí na false. Serverový catch spinner neopraví.

Staré serverové fields se při začátku nového load nemažou. Jakmile dokončí lokální DAO a schová spinner, mohou se pod nově zvoleným rozsahem krátce zobrazovat ještě dřívější serverové hodnoty, dokud se všech šest nových výsledků necommitne. Generation guard řeší pořadí pozdních odpovědí, ne tento mezistav.

## Stavy ok, empty a failed

CGM přehled se kreslí jen z `_cgmStats.isOk`. Empty CGM odpověď ale smí nést model prahů, a proto může její `data.tirRangeLabel` vysvětlit TIR trend i bez vykreslené souhrnné CGM karty. Pokud model úplně chybí, popisek přizná neznámé rozmezí; stránka zde nedosazuje vlastní 3.9–10.0 do tohoto trendového textu. Pokud model existuje, ale odpověď nemá `tir_low` nebo `tir_high`, stávající `CGMStats.fromJson` pro chybějící pole doplní 3.9 nebo 10.0. Zobrazený rozsah tak sám neprokazuje, že server poslal osobní cíl; tento fallback modelu se liší od náhradního textu při úplně chybějícím modelu.

| Sekce | Kdy se ukáže její obsah | Kdy vznikne řádek nedostatku při nefailed |
|---|---|---|
| CGM přehled | ok + nenull model | totalReadings==0 |
| Denní TIR | neprázdný seznam | počet==0 |
| IOB × CGM | nejméně 5 celkových bodů | počet<5 |
| Stres × CGM | nejméně 10 párů | počet<10 |
| ISF | neprázdné estimates | počet==0 |
| Dávky dle kategorií | nenull stats a neprázdné categories | počet kategorií==0 |

`chybejiciSekceStatistik` nejprve testuje, zda všech šest outcomes je failed. Pak vrátí jediný společný řádek „Statistiky ze serveru — nenačetly se…“. Jinak postupuje pevně CGM, TIR, IOB, stres, ISF, mealDose. Každá failed sekce dostane nenačtení přednostně bez použití count callbacků. Pouze nefailed větev testuje počet a vrací konkrétní text s pokrokem u IOB/stresu. Null řádky se odfiltrují.

Pomocník nevaliduje protichůdný vlastní vstup, například empty s nadprahovým počtem. Výraz „offline nebo chyba serveru“ je obecná UI kategorie; neprokazuje konkrétní stav sítě. `_ChybejiciSekce` už pouze kreslí dodané dvojice a při [] se skryje. Nevydává chybějící metriky za nulu.

## Den a kalendář mají vlastní kontrakt

Denní zobrazení má selector, dvě šipky, klikací datum, NutritionDayCard a poznámku, kde najít ostatní statistiky. Serverové CGM, ISF, zásoby a inzulínové grafy se v režimu Den neukazují. Změna dne neinkrementuje statistický requestGen, protože tyto loadery tu neběží; child výživa řeší svůj den sama.

`posunDne` používá `DateTime(year,month,day+o)`, nikoli ±24h Duration. Výsledek horně clampuje na dateOnly explicitního dnes. **Levá šipka nemá spodní dvouletou mez.** Dvouleté omezení patří date pickeru: start je DateTime(dnes.year−2,dnes.month,dnes.day), end je dnes. Nejde o 730×24h a neexistující datum v přestupném roce se normalizuje Dart konstruktérem.

Picker před otevřením clampuje initialDate, po await vrátí při null/!mounted a jinak clampuje vybraný den stejným zachyceným rozsahem. Nemá vlastní busy nebo pořadový guard mezi více dialogy. Dnes se neobnoví timerem o půlnoci a closure šipek používají dnes z posledního build. `popisDne` vrací lokalizované Dnes/Včera; jiné datum skládá ručně jako d. m. rok bez locale formátu.

## Místní dávky: součet, jmenovatel a sloupce

State.build vybere pro dvě karty přesně `insulinType=='rapid'` a `insulinType=='long'`; jiné typy nepatří automaticky do rapid. DAO už odstranilo smazané a prostřiky. Child `_InsulinTypeSection` ale sám tyto příznaky ani dolní mez znovu neověřuje.

Při vlastním build child znovu vezme DateTime.now a dnešní lokální půlnoc. Z dodaných řádků ponechá jen timestamp striktně před ní; dnešní dávky tak v součtu nejsou, i když DAO načetl okno do now. Rows se seskupí podle DateTime(timestamp.year,timestamp.month,timestamp.day), částky se sečtou bez průběžného rounding. První datový den je minimum klíčů.

Průměr je `totalUnits / todayMidnight.difference(firstDayWithData).inDays`, pokud je jmenovatel>0, jinak 0. Nejde o počet dnů s dávkou. Součet se zobrazuje fixed 0 U, průměr fixed1 U/den. Z tohoto čísla se nenavrhuje podání nebo korekce dávky.

Graf vezme další vlastní now. Start vypočte jako lokální půlnoc minus Duration(days), pak přičítá `Duration(days:i)` pro i<days a teprve složkami year/month/day vytvoří mapový dayKey. Chybějící klíč má 0. Šířka sloupců je 24/6/2 pro <=7/<=30/delší okno. Maximum začne fold mapových hodnot se seed 0, nejméně 5; horní osa je ceil(maxY×1.2). Spodní denní popisky jsou zapnuté jen pro <=7, levá osa má interval 10 při maxY>20 jinak 5. Nenulový tooltip ukazuje fixed1 U; nulový sloupec tooltip nemá.

Komentář mluví o kalendářních dnech a invariantu avg≤max. Skutečný jmenovatel `.difference.inDays` je počet celých 24h úseků a graf používá Duration přes lokální půlnoci. Přes změnu letního času nebo s nestandardním vstupem se z komentáře nesmí odvodit obecná garance jednoho sloupce na každý kalendářní den ani uvedený invariant. Tento zdrojový rozdíl nebyl v dokumentačním běhu vykonán jako test, ani se z něj neodvozuje nová pozorovaná pacientská chyba.

## CGM přehled a TIR pruh

CGM card formátuje průměr a SD na jedno desetinné místo, CV na celé procento. CV<=36 používá gluIn a vyšší hodnoty gluHigh; aktivita>=70 používá gluIn, nižší gluHigh. GMI používá již popsané modelové gmiText/gmiPoznamka a nemá zde explicitní valueColor. Na stav malo_dat reaguje model pomlčkou; stránka sama nepočítá počet dní s daty.

Barva průměru je zvláštní kontrakt: `glucoseColor(stats.avgGlucose)` nepředává osobní tirLow/tirHigh. Použije theme default 3.9/10.0, zatímco TIR trendový popisek vychází z serverového osobního cíle. Není správné tyto dvě věci sloučit do tvrzení, že každá barva na stránce používá osobní cílové rozmezí.

TIR pruh skládá stávající `tirBarStatistik`: v cíli, pod osobním cílem a nad cílem. Samostatný `textZTohoPod39` bere fixní tbr1Percent pod 3.9. Nullable TITR je ze serveru a TirBar jej může ukázat neutrálně; místní CGM DB se tu pro TITR už nenačítá. Vlastní TirBar dělá segmentové flexy a legendu; stránka hodnoty znovu neváží ani nevaliduje klinický cíl.

## Denní TIR: pořadí, barvy a mez čáry 70

Graf přebírá response seznam beze sortu. X je index položky, Y její tirPercent. Při chybějících kalendářních dnech tedy osa nevkládá prázdný kalendářní sloupec. Barvy jsou >=70 gluIn, >=50 gluHigh, jinak gluLow. Každý třetí index dostane d.month text bez roku. OsaY má 0..100; raw procenta se zde neclampují.

Nápověda slibuje přerušovanou cílovou čáru 70. Kód nastaví `horizontalInterval:25` a callback vrátí speciální styl jen pro `val==70`; samostatnou ExtraHorizontalLine nevkládá. Přečtená místní fl_chart 0.69.2 má baseline 0 a painter volá styling jen pro iterované grid pozice. Pro min 0/max 100 s vyloučenými konci a krokem 25 jsou to 25/50/75, nikoli 70. Samotná existence větve `val==70` proto neprokazuje čáru 70 na aktuálním grafu. Je to přesný statický nález pro root, bez grafového/Flutter render testu a bez opravy aplikace.

## IOB a stres: grafické adaptéry nejsou zdravotní závěr

IOB overlay vyžaduje 5 celkových bodů, nikoli 5 nenull CGM hodnot. Start je timestamp prvního bodu. X obou řad tvoří celé minuty difference(start); podminutové zbytky se zahodí. CGM řada filtruje pouze null a ponechá mmol/L. IOB řada má y=iobValue×2 a legenda výslovně říká U,×2. Je to grafická škála, nikoli dvojnásobná skutečná dávka nebo nový výpočet aktivního inzulínu. Widget nesortuje ani nesynchronizuje body. IOBCGMPoint parse mění timestamp na toLocal.

Stresový scatter vyžaduje 10 párů; kreslí stress na X a cgmValue na Y s osami 0..100 a 2..15. Timestamp nepoužívá pro osu ani zde neprovádí matching ±7.5min. Nepočítá Pearson r. `_sc` dává <=25 gluIn, <=50 gluHigh, <=75 také gluHigh a >75 gluLow. Aktuální theme gluHigh je žlutá; starší slova oranžový nebo čtyřstupňová legenda nejsou čtyři různé skutečné tokeny.

Nápovědy o inzulínové rezistenci/velkém jídle, IOB před jídlem/nocí, stresu/kortizolu, korelačních prazích nebo obvyklém ISF jsou zachycené jako **vlastní současná tvrzení aplikace**. Renderer je nedokazuje a tato dokumentace je nepotvrzuje jako příčinu, klinické doporučení nebo osobní cíl. Autority pro serverový pairing, statistiky a klinické podklady se zachovávají samostatně.

## ISF a dávky podle kategorií

ISFCard vždy mapuje pevné bloky rano, odpoledne, vecer, noc. Z estimates vezme první shodu time_block; duplicitní blok nevybírá podle nejnovějšího času a neznámé bloky se nezobrazí. Prázdný blok dostane null ISF/conf a lokalizované málo dat, nikoli 0. U nalezené mapy se provádí `isf_value as num?` a `confidence_score as String?`; chybný dynamic typ může hodit při build, žádný vlastní catch tu není.

ISF se formátuje fixed2 mmol/L/U. Confidence high/medium/low mění token a text přes starý helper; neznámá nenull confidence vytvoří textový widget s prázdným label, nikoli automatické skrytí celé hodnoty. Nejde o nově ověřenou přesnost, freshness nebo automatický zápis osobního ISF.

MealDose card přebírá serverové categories v jejich pořadí. Ukazuje mealCount×, avgDose fixed1 U, min/max fixed1 a footer totalMealsWithDose, periodDays, totalInsulinU fixed1. Nic z toho zde z jednotlivých rows nepřepočítává. Místní `_doses` proto nelze zaměňovat za vstup této tabulky. Stávající serverové pravidlo odlišuje průměr jednotlivých dávek od počtu distinct jídel; tato stránka nepřidává nový matching nebo agregát.

## Jazyk textů a ověření

Rámcové popisky používají české, anglické a slovenské překlady; některé nadpisy, nápovědy, období a tabulka kategorií zůstávají pevně česky. Ruční data nejsou formátovaná podle locale.

Celá stránka a všechny její individuální významy prošly zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Samostatné starší helpery,serverové výpočty a důkazy zůstaly zachované. Nové spuštění aplikace,grafu,Flutteru,DB/HTTP,telefonu nebo klinické schválení tím nevzniklo.

<a id="calc-statistics-local-dose-view"></a>
## Místní dávkové součty a jmenovatel

**ID `CALC-STATISTICS-LOCAL-DOSE-VIEW`.** Místní dávky v U a časové značky; zvolených 7, 30 nebo 90 dní, nyní a lokální půlnoc.

DAO načte obě časové meze včetně, vyřadí smazané dávky a prostřiky. Stránka vybere přesné typy rapid a long. Součty vyloučí dnešek. Průměr dělí nezaokrouhlený součet počtem celých 24hodinových úseků od prvního datového dne do dnešní půlnoci, pokud je tento počet kladný. Graf postupuje pomocí Duration a chybějící mapový klíč doplní nulou.

Dnešní dávka do tohoto součtu nepatří. Průměr není dělení počtem dnů s dávkou. Přes změnu letního času nelze z komentáře zaručit samostatný sloupec pro každý kalendářní den. Staticky odvozeno; nový případ se nevykonal.

Jde o agregaci a zobrazení, nikoli doporučení dávky. Nový případ přes změnu času ani Flutter test se neprovedl. Bez nového nativního, SQL, HTTP nebo klinického převzetí.

<a id="calc-statistics-section-state"></a>
## Nedostatek dat a neúspěšné serverové sekce

**ID `CALC-STATISTICS-SECTION-STATE`.** Šest samostatných StatsResult a jejich počty; IOB potřebuje nejméně 5 bodů celkem, stres 10 párů, ostatní sekce příslušný nenulový obsah.

Pokud všech šest výsledků selhalo, vznikne jeden společný řádek. Jinak se sekce posuzují v pevném pořadí; selhání má přednost před čtením počtu. Nové výsledky se zapíší společně po všech šesti odpovědích a kontrole platné místní generace.

Empty není nulová hodnota měřené metriky. Pět bodů IOB neznamená pět bodů se známou CGM. Po místním načtení může pod novým obdobím ještě zůstat starší serverový model. Staticky odvozeno; nový případ se nevykonal.

Generační kontrola neruší požadavek a nezaručuje izolaci účtu nebo společný serverový snímek. Text o offline stavu není diagnóza konkrétní sítě. Bez nového nativního, SQL, HTTP nebo klinického převzetí.

<a id="calc-statistics-graph-adapters"></a>
## TIR, IOB a stres jako grafické adaptéry

**ID `CALC-STATISTICS-GRAPH-ADAPTERS`.** Serverové pořadí denního TIR, časové body IOB/CGM a stresové páry; procenta, U, mmol/l a celé minuty.

TIR používá na ose X index bez třídění nebo doplnění dnů. Barvy rozlišuje při TIR nejméně 70 %, nejméně 50 % a pod 50 %. Mřížka od 0 do 100 s krokem 25 v použité knihovně poskytne vnitřní čáry 25, 50 a 75, nikoli 70. IOB má souřadnici Y vynásobenou dvěma a X v celých minutách od prvního bodu. Obě prostřední stresové větve používají stejný token gluHigh.

Vynásobení IOB dvěma je grafické měřítko a nemění skutečné U. Větev stylu val==70 sama nevytváří čáru na 70. Staticky odvozeno; nový případ se nevykonal.

Zobrazení nepřepočítává serverové párování, korelaci, TIR, TITR, ISF ani GMI. Statický rozbor knihovny není grafový test nebo důkaz klinické příčiny. Bez nového nativního, SQL, HTTP nebo klinického převzetí.
