# Epizody hypo a hyperglykémie

[Matematická příručka](README.md) · [Časové váhy](cgm-a-cas.md) · [Statistiky](statistiky.md)

**ID:** `CALC-CGM-EPISODES`. `services/cgm_epizody.py` určuje epizody z uspořádaných hodnot s časem a glykémií. Záznam epizody je výsledek algoritmu nad dostupnými daty, nikoli potvrzení symptomů nebo závažnosti vyžadující pomoc jiné osoby.

[Stanovisko IHSG](https://link.springer.com/article/10.1007/s00125-016-4146-6) je určeno pro reporting studií. Odlišuje hranici pod 3,0 mmol/l od příhody vyžadující pomoc; diskuse CGM zmiňuje nejméně 20 minut. Zdejší vážené časování je odlišný implementační krok.

## Začátek, pokračování a konec

Výchozí hypo je přísně pod 3,9 mmol/L a vyšší stupeň pod 3,0. Hyper je přísně nad 10,0 a vyšší stupeň nad 13,9. Po seřazení se spočítají [časové váhy](cgm-a-cas.md). Kandidát musí shromáždit alespoň 15 vážených minut za hranicí. Začátek se vztáhne k prvnímu bodu kandidáta, nikoli až k bodu potvrzení.

Po potvrzení epizody každý další bod za hranicí posune její konec a vynuluje počítadlo návratu. Body uvnitř přijatelné oblasti sbírají dobu návratu; nejméně 15 vážených minut epizodu uzavře jako pozorovaný konec. Krátký návrat mezi dvěma odchylkami proto nemusí rozdělit epizodu. Trvání se počítá součtem vah od začátku po poslední bod za hranicí, a zahrne tak i vložené krátké návraty.

Mezera **větší než 16 minut** uzavře probíhající epizodu jako nepozorovaný konec a zruší rozpracovaného kandidáta. Stejně se zachází s koncem dostupné řady bez dostatečně dlouhého doloženého návratu. `konec` je čas posledního zahrnutého bodu; nelze ho číst jako přesný okamžik fyziologického zotavení.

## Úrovně a prodloužené epizody

Úroveň 2 vyžaduje samostatný alespoň 15minutový běh za přísnější hranicí uvnitř epizody. Jediný krátký bod pod 3,0 automaticky nezmění celou epizodu na úroveň 2 tohoto algoritmu.

Prodloužené hypo má celkové vážené trvání **více než 120 minut**, nikoli alespoň 120. Do tohoto součtu vstupují také krátké návraty mezi nízkými úseky. Není to pouze součet vah bodů pod 3,9. Prodloužené hyper se hledá jako alespoň 90 vážených minut nad 13,9 v klouzavém úseku kratším než 120 minut uvnitř epizody. Tyto projektově implementované definice je nutné odlišit od běžného slovního dojmu „dlouho mimo cíl“ a od klinické závažnosti příhody.

## Výstupní pole

| Pole | Význam |
|---|---|
| `typ`, `uroven` | Hypo/hyper a algoritmicky určená úroveň |
| `zacatek`, `konec` | Časy prvního a posledního bodu zahrnutého běhu |
| `trvani_min` | Součet vah na jedno desetinné místo |
| `nejnizsi`, `nejvyssi` | Minimum a maximum zahrnutých hodnot v mmol/L |
| `konec_pozorovan` | Zda data doložila dostatečný návrat, nikoli pouze přestala přicházet |
| `data_skoncila_v_epizode` | U běhu uzavřeného koncem řady má počítadlo návratu nulovou váhu; nulově vážený normální bod sám tento příznak nevypne. U ukončení mezerou je výchozí False. |
| `prodlouzena` | Výsledek konkrétního prodlouženého pravidla výše |

## Hraniční příklady

- Hodnota přesně 3,9 není hypo a přesně 10,0 není hyper podle výchozích hranic.
- Body pod hranicí, jejichž váhy dohromady nedají 15 minut, ještě nevytvoří epizodu.
- Mezera 16 minut sama větev výpadku nespustí; mezera 16 minut a jedna sekunda už ano.
- Prázdná řada vrací prázdný seznam. Bez údaje o pokrytí to není důkaz, že se v reálném životě žádná epizoda nevyskytla.
- Izolovaný bod bez oříznutého okna získává z obou stran po 7,5 minutách, a proto sám může splnit nízkoúrovňovou 15minutovou bránu. Vyšší kontrola pokrytí a doloženosti je zásadní; samotný seznam epizod není validátorem dostatku dat.
- Epizoda začínající 23:50 je v denních blocích označena jako pozdní večer, i když pokračuje po půlnoci. Přesah se eviduje samostatně.

Kód používá časové zastoupení bodů včetně krajních vah. Není proto správné odvozovat trvání jen odečtením dvou zobrazených časů. Odborné posouzení definic a použitelnosti má vlastní stav; v této práci je doložen zdrojový rozbor, nikoli klinická validace.

## Předvýběr a duplicitní časy

Jádro samo odstraňuje jen chybějící čas nebo hodnotu. Kvalitu, zdroj senzoru, smazání, fyziologický rozsah a období musí zajistit volající. Řadí stabilně, ale duplicitní časy nemaže. Časová knihovna přidělí druhé duplicitě váhu nula; stavový automat přesto její hodnotu zpracuje.

To je důležité při rozporných hodnotách téhož okamžiku. Syntetické body 12:00=3,0; další 12:00=5,0; 12:05=3,0 nevytvoří epizodu, protože prostřední normální bod resetuje kandidáta i s nulovou vahou. Bez něj tytéž dva nízké body epizodu vytvoří. Z opačné strany poslední normální duplicita s nulovou vahou nemusí vypnout příznak data_skoncila_v_epizode. Jde o doložené chování na rozporném vstupu, nikoli o zjištění u skutečného člověka.

## Příklady prodloužení a úrovně

Dvacet dva nízkých bodů po pěti minutách bez ořezu krajů má celkové vážené trvání 120 minut a ještě není prodloužené hypo. Dvacet tři bodů má 125 minut. Pokud je jeden vnitřní bod normální a krátký návrat epizodu neuzavře, zbývá 120 vážených minut nízkých bodů, ale celá epizoda stále trvá 125 minut a označí se jako prodloužená. Tato přesnost je nutná při srovnávání definice v odborném textu s implementací.

U hyper pravidla se pro každé možné počáteční vyšší měření přičítají celé váhy bodů nad 13,9, jejichž časy jsou vzdálené méně než 120 minut. Podpora krajních bodů se na toto pomocné okno znovu neořezává. Součet 90 minut stačí; bod přesně na pravém kraji 120 minut se vynechá. Programové přepsání hranice_l2 může změnit úroveň obecné hyper epizody, ale prodloužení stále používá pevnou hranici 13,9. Jiný hlavní práh se používá pro doplněk nad osobním cílem, nikoli pro předefinování standardního hyper údaje.

Vnitřní bod pod 3,0 s vahou pět minut sám úroveň 2 nezaloží. Izolovaný krajní bod však může dostat váhu 15 minut a založit i úroveň 2. Vysvětlení „jeden bod nikdy nestačí“ proto bez podmínky jeho časové podpory není přesné. Samostatné události pod 3,0 nejsou totéž co počet obecných epizod označených L2: jedna delší obecná epizoda jich může obsahovat více.

## Návaznost na report a aktuální důkaz

Reportový detect_hypo_events převádí pole na zobrazované názvy, přidává místní datum, denní blok, rychlost předchozího poklesu a samostatně vypočítané zotavení. Detect_hypo_events_uroven2 vytváří seznam událostí pod 3,0. _detect_tar_episodes používá totéž hyper jádro zvlášť pro standardní a případnou osobní hranici. Parametry min_dur, min_dur_min a correction_bolus_ts v těchto obalech zůstaly kvůli kompatibilitě, ale současnou definici začátku již nemění. Časové indexy se vždy vztahují k serazena_cteni, ne k původnímu pořadí řádků.

Platná konstanta jádra pro výpadek je 16 minut a vyžaduje její přísné překročení. Denní blok začátku určuje samostatná knihovna v časové zóně reportu. Žádný helper zde sám neurčuje příčinu epizody ani nepotvrzuje, že se k člověku dostal alarm.

[Úplná reference jádra](../reference/backend/cgm-epizody.md) pokrývá všech 16 symbolů. Původní modul i časové váhy byly 16. 10. 2026 ověřeny v 59 syntetických kontrolách, včetně odděleného stavového automatu s explicitními vahami. [Navazující reportové převody](../technika/report-epizody-zotaveni-frekvence.md) mají dalších 64 syntetických kontrol nad původním jádrem: pole epizod, samostatné L2, zotavení, denní příznaky a frekvence. Větev rychlosti vyžadující SciPy lokálně vykonaná nebyla. Historie doložila vznik a následné úpravy 2. 10.; komentářové datum 3. 10. u R5 se neztotožňuje s nasazením. Odborný původ a jeho rozsah zůstávají oddělené v [bibliografii, L4-03](zdroje.md).

[Zobrazení epizod v tabulkách reportu](../technika/report-tabulky-prihod.md) má vlastní pravidla dostupnosti, délky a souvislostí. Prezentační helper přebírá kategorii od producenta; neutrální text nevytváří důkaz příčiny.


## Současné reportové souhrny

Zotaveni_min měří od začátku epizody do prvního bodu pozorovaného návratu; jádro musí návrat předem potvrdit. Události bez konce jsou zvlášť a nenahrazují se nulou. Průměr, maximum a rozložení čtou tuto jedinou definici označenou b206. Starší recovery_time_min od nadiru ke druhému ze dvou návratových bodů zůstává kompatibilním datovým polem a tento souhrn ho nepřebírá.

Frekvence počítá samostatně obecné hypo epizody a L2 události vůči časovému pokrytí přepočtenému na týden měření. Potřebuje nejméně 72 h měření a 20% pokrytí, pod 70 % má orientační příznak. To jsou implementační datové brány, nikoli cíle počtu událostí. Podrobné vzorce, zaokrouhlení, neznámé hodnoty a rozdíly jmenovatelů jsou v [technickém průchodu](../technika/report-epizody-zotaveni-frekvence.md).


## Přiřazení do nočních reportových karet

[Noční producent](../technika/report-jidlo-noc-stacking.md) dostává rodičovské a nezávislé L2 události již spočtené a přiřazuje je podle hodiny začátku. Noc 00–06 a pozdní večer 22–24 jsou oddělené; přesah přes půlnoc nepřesune epizodu do obou karet. Neznámé minimum bez CGM není potvrzení absence příhod. Předchozí epizodové důkazy se tím nezapočítávají znovu.
