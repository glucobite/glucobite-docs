# Regenerace, aktivita a proaktivní signály

[Medicínská příručka](README.md) · [Alarmy](alarmy.md) · [Výklad předání telefonu](../technika/proaktivni-signaly.md) · [API](../api/operace/alerts.md) · [Reference](../reference/backend/proaktivni-signaly.md)

Služba vytváří šest skupin orientačních údajů: regeneraci, noční skóre, příznak vyšší aktivity, týdenní souběh HRV a variability, pokrytí hodinkových dat a historické rizikové hodiny. Výstupy používá API i pravidelný monitor. Nemění návrh množství inzulinu. Některé ale řídí dodatečná upozornění telefonu; podrobnou cestu popisuje [technická kapitola](../technika/proaktivni-signaly.md).

Vlastník: serverová analytika wearables a CGM. Stav: aktivní implementace, přezkoumaný celý modul a router; 93 izolovaných kontrol. PostgreSQL agregační dotazy byly sestaveny a přečteny, jejich výsledky v sadě nahrazeny explicitními syntetickými řádky. Výběr poslední dávky, pokrytí a API běžely skutečně nad SQLite v paměti. Ověření není klinickou validací; verzi určuje [snímek](../zmeny/vydani.md).

## Společný čas a denní řady

Agregátor použije předané pásmo, jinak je zjistí z profilu přes společný resolver. Jednotlivé dílčí funkce bez pásma používají Europe/Prague. Lokální půlnoc převádějí do UTC; v Praze je půlnoc 29.3.2026 rovna 28.3.23:00 UTC a půlnoc 25.10.2026 rovna 24.10.22:00 UTC. Den proto není obecně pevný počet hodin posunutý od UTC půlnoci.

Denní HRV, readiness a kroky se získávají přes `wearable_source_priority.resolve_daily`. Volání předává interval od místního dne minus days do dneška. Při days=14 jde o až 15 kalendářních dat včetně obou konců. Služba nepředává uživatelskou preferenci zdroje; používá výchozí rozhodování společného resolveru. U těchto řad jde o jinou politiku než u aktuální prioritní CGM. Po převodu hodnot na float vynechá TypeError/ValueError, zachová nulu a řadí vzestupně podle data.

Poslední dostupný den je current; všechny předchozí dostupné hodnoty tvoří baseline. Chybějící dny se nedoplňují nulami. Baseline používá aritmetický průměr a populační směrodatnou odchylku; jeden předchozí bod má odchylku 0. Current starší než dva místní kalendářní dny se změní na None. Přesně dva dny jsou přijatelné, baseline přitom zůstává. Helper s today=None nebo max_age_days=None stáří neomezuje. Budoucí datum proti tomuto jednostrannému testu stáří také neodmítne; běžný resolver je žádán jen do dneška.

## CALC-PROACTIVE-RECOVERY — regenerace

Vstupy jsou denní HRV v ms a readiness v bodové škále zdroje. Obě metriky mají vlastní poslední den a vlastní baseline; nemusejí pocházet ze stejného dne. HRV nelze klasifikovat bez current a kladné baseline. Při kladné směrodatné odchylce se počítá `z = (current − mean) / population_sd`: z nejvýše −0,75 znamená low, z alespoň +0,75 good, mezi nimi normal. Při nulové odchylce se místo toho použije poměr current/mean: nejvýše 0,85 low, alespoň 1,15 good.

Readiness má samostatné pořadí: chybějící current → neurčeno; current <70 → low; při známé baseline current <= baseline−5 → low; current >=85 → good; jinak normal. Výsledek 85 s baseline 90 je tedy low, protože poklesová větev předchází absolutnímu good. I jeden dostupný den readiness může být klasifikován bez baseline.

Readiness má přednost před HRV. Když je readiness good a HRV low, výsledný stav je good. Bez obou klasifikací je status normal, ale **available=False**. To neznamená normální stav člověka; jde o náhradní technický stav bez použitelného závěru. Hodnoty a baseline v odpovědi jsou zaokrouhleny na jedno desetinné místo, až po klasifikaci.

`as_of` je nejnovější datum mezi oběma řadami, nikoli nutně datum metriky rozhodující o status. `stale` porovnává právě toto nejnovější datum s dvoudenní mezí. Může existovat available=False a současně stale=False, například při dnešním jediném HRV bez baseline a staré readiness. Čtenář musí brát v úvahu obě pole.

Mobilní recovery banner se zobrazuje při available=True a status=low, pokud jej uživatel nezavřel. Jeho platný text již neobsahuje pokyn měnit směr dávky. Nevyvozuje se z něj velikost korekce, citlivost na inzulin ani diagnóza.

## CALC-PROACTIVE-NIGHT — noční bodové skóre

Výpočet přičítá následující body v uvedeném pořadí. Nejde o procenta pravděpodobnosti.

| Faktor | Přesná podmínka | Body |
|---|---|---:|
| Nižší regenerace | recovery.status je low; tato funkce dodanému stavu věří a znovu netestuje available | 30 |
| Vyšší aktivita | current kroky existují, baseline >0 a current >=1,4×baseline | 25 |
| Vyšší denní dávka | dnešní TDD existuje, baseline >0 a dnešek >=1,2×baseline | 20 |
| Večerní dávka | poslední vybraná rapid dávka má místní hodinu 18–23 včetně a množství >=3,0 U | 25 |

Skóre alespoň 50 dává elevated, jinak normal. Součet aktivity a TDD je 45 a sám elevated nevytvoří; aktivita a večerní dávka dají přesně 50. Maximum čtyř faktorů je 100. Chybějící vstup obvykle nepřidá body, ale odpověď nemá samostatný příznak celkové měřitelnosti skóre. Nula se proto nesmí vydávat za doloženou nepřítomnost rizika při chybějících datech.

Kroky používají popsanou dvoudenní toleranci posledního dne; výraz dnešní může ve skutečnosti znamenat včerejší nebo předevčírem. TDD seskupuje vlastní nesmazané dávky s is_prime přesně False podle lokálních dnů od půlnoci dne minus 14. Zahrnuje všechny typy inzulinu, nikoli jen rapid, a nevyžaduje kladné amount. Dnešní chybějící součet je None, ne nula. Baseline je průměr pouze dnů s řádky, bez dneška. **Dotaz nemá horní časovou mez**, takže budoucí den může přispět do baseline.

Poslední bolus vybírá vlastní rapid, nesmazanou a neprime dávku od dnešní lokální půlnoci, řadí sestupně a vezme jeden řádek. Také nemá horní mez: ověřený syntetický budoucí řádek byl vybrán. Použije jeho místní hodinu a množství, ne jeho IOB. Dnešní TDD je průběžný součet, zatímco historické dny mohou být celé; výpočet to časově nenormalizuje.

Služba skóre počítá kdykoli je zavolána. Večerní okno 20–23 a omezení opakování zavádí až [monitor](../technika/alerty-server.md). Formulace přibližně dva faktory není přesná specifikace: rozhoduje součet vah. Tato kombinace vah a bran nemá v tomto běhu doloženou kalibraci, senzitivitu, specificitu ani cílovou populaci.

## CALC-PROACTIVE-EXERCISE — vyšší aktivita

Příznak detected je True, pokud dostupné current kroky dosáhnou alespoň 1,5×kladné baseline **nebo** alespoň 12 000 kroků. Absolutní větev funguje i bez baseline či s nulovou baseline. Starší current než dva dny je None a detected=False. To není důkaz, že cvičení neproběhlo; služba zpracovává kroky a nemá zde detekci konkrétního sportu, intenzity či délky aktivity.

Porovnání používá nezaokrouhlené hodnoty, odpověď steps_today a steps_baseline je převádí přes int, tedy ořezáním desetinné části. Note je při detekci český kompatibilní text načtený při importu, jinak None. Na rozdíl od lokalizovaných faktorů nočního skóre tato funkce nepřijímá locale.

## CALC-PROACTIVE-WEEKLY — variabilita a HRV

CGM větev bere klouzavých sedm dní od nyní v UTC. SQL průměr, **výběrová** směrodatná odchylka stddev_samp a počet se počítají přes vlastní nemanuální, nekalibrační a nesmazané řádky. Zdroj není prioritizován, čas není deduplikován, body nejsou váženy délkou trvání a chybí horní mez vůči budoucnosti i test pokrytí. Potřebuje alespoň 20 řádků. CV = 100×sd/mean.

Současná implementace vrací None také při **sd=0**, ačkoli číselně by konstantní kladná řada měla CV 0. Test s agregační odpovědí mean=10, sd=0, n=20 to doložil. Nulová variabilita se v tomto helperu neodlišuje od nedostupného výsledku. Jde o omezení implementace, nikoli obecnou definici CV.

HRV větev načte denní řadu od dne minus 28 do dneška. Celkově vyžaduje alespoň čtyři body. Týden tvoří dny **po** datu dnes minus 7, baseline dny nejvýše toto datum. Potřebuje alespoň jeden týdenní bod a dva baseline body. Počítá `(week_mean − base_mean) / population_sd_baseline`. Nulová odchylka znamená neznámé z. Tato větev nevolá dvoudenní current guard a nevyžaduje úplný týden.

Flag je True jen při nezaokrouhleném CV >36 a z <−0,5. Přesně 36 nebo −0,5 nestačí. Odpověď CV a průměry zaokrouhluje na jedno, z na dvě místa. Může tedy vrátit flag=True spolu s viditelnými 36,0 a −0,50, pokud původně vyšly 36,001 a −0,5001. Nejde o předpověď příčiny kolísání nebo samostatné doporučení léčby.

## CALC-PROACTIVE-COVERAGE — dostupné dny dat

Výchozí okno má přesně 14 místních dat od dnes minus 13 do dneška. Zdroje se berou z centrálního registru, jen pokud mají denní tabulku. Nejprve se uplatní uživatelský záměr hlídat: pozastavený nebo nepoužívaný zdroj se vynechá ještě před dotazem do jeho tabulky. Poté se podle registru a dostupné historie posoudí, zda jej uživatel má připojený. Odpojený zdroj může být vynechán i s uchovanou historií.

Pokrytí = 100×počet **různých dat s řádkem** / days, zaokrouhlené na jedno místo. Neprověřuje se vyplnění jednotlivých metrik, počet hodin nošení nebo úplnost každého dne. Výjimkou je Health Connect v současném kódu repozitáře (N19, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../zmeny/vydani.md)): jeho řádek se počítá, jen když má aspoň jednu naměřenou hodnotu, a to i pro poslední datum a pro rozhodnutí, zda zdroj uživatel má. Sedm dat ze 14 dává 50,0 %, duplicitní řádky téhož dne procento nezvýší. Poslední datum se zjišťuje z celé historie bez horní meze; budoucí datum může vytvořit záporné gap_days, přesto se do denního okna nezapočítá.

| Situace připojeného a sledovaného zdroje | State | needs_attention |
|---|---|---|
| Dříve nějaký řádek existoval; coverage <50 nebo gap_days >3 | gap | True kromě Health Connect |
| Dříve řádek existoval a obě meze jsou v pořádku | ok | False |
| Nikdy žádná data; od připojení více než 7 celých dnů | never_arrived | True kromě Health Connect |
| Nikdy žádná data; kratší nebo neznámá historie připojení | pending | False |

Přesně 50 % a přesně 3 dny nejsou samy gap. Stáří připojení používá celé uplynulé UTC dny oříznuté nejméně na 0; never_arrived tak začíná při since_days=8, nikoli již po 7 dnech a jedné hodině. Health Connect má needs_attention vždyFalse i při gap/never_arrived, protože existence denních řádků není v této cestě spolehlivým měřením dostupnosti zdroje.

Odpověď uvádí source, label, days_present, coverage_pct, last_date, gap_days, ever, needs_attention, configured=True, state a connected_since. Vynechaný zdroj není položka s nulovým procentem. Služba nevaliduje obecný parametr days proti nule; běžný agregátor používá výchozích 14. Pravidla vlastnictví mají dopad na tuto skupinu, nikoli automaticky na ostatních pět signálů.

## CALC-PROACTIVE-RISKY-HOURS — hodiny s historicky nízkými body

Za klouzavých 60 dní se počítají vlastní nemanuální, nekalibrační a nesmazané **řádky CGM pod 3,9**, seskupené podle hodiny v pásmu účtu. Není to počet samostatných hypo epizod. Kadence, více zdrojů a duplicity mohou počet ovlivnit. Chybí horní hranice času, jmenovatel všech čtení v hodině, pokrytí i přímá pravděpodobnost budoucího poklesu.

Je-li součet menší než 15 nebo nejsou žádné skupiny, vrací hodiny [0,1,12], source=default a skutečný počet nízkých řádků. Jinak se vyberou hodiny s počtem alespoň `max(3, 0,4×nejvyšší_hodinový_počet)`. Hodiny se seřadí číselně a vezme se prvních šest. Nejde o šest nejvyšších četností. Při osmi shodných hodinách 0–7 se vrátí 0–5. Nenajde-li se ani jedna vhodná hodina, opět se použije default.

Hodina označuje místní hodinový blok. Mobil seznam ukládá a může při klesání glykémie přidat časné upozornění. Default je pevné pravidlo aplikace, nikoli individuálně doložená riziková charakteristika.

## Odborná interpretace a ověření

Prahy, váhy, dostupnost a časová pravidla jsou zde výslovně **vlastní heuristiky aplikace**. Komentář zdrojového souboru zmiňující konkrétní sílu výzkumné souvislosti není sám bibliografickým důkazem a do příručky se jako ověřený výsledek nepřebírá. Bez samostatné validační studie se skóre nesmí označovat za kalibrovanou pravděpodobnost ani výstup odvozovat jako kauzální účinek HRV nebo aktivity.

93 kontrol prověřilo hraniční hodnoty, precedence, chybějící a stará data, populační/výběrové odchylky, zaokrouhlení, lokální půlnoci při DST, agregaci, časová okna API a skutečné SQL některých výběrů. Závislosti resolveru, vlastnictví, překladu a profilu byly explicitní náhrady; jejich vlastní úplné ověření nesmí být připsáno této sadě. Skutečné PostgreSQL agregace a fyzické zobrazení telefonu zůstávají mimo tento důkaz.

Denní vstupy mají samostatně ověřený [resolver wearables](../technika/priorita-wearables.md):73 kontrol původního výběru a API. Proaktivní služba používá výchozí metrické pořadí bez profilové preference. Původních 93 kontrol proaktivní služby přesto zůstává důkazem s náhradou tohoto resolveru; nejde o nově vykonaný celý řetězec.
