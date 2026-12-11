# Model A-v2: učení, kalibrace a rozhodnutí

[Přehled experimentu](model-a-wearable.md) · [Data a příznaky](model-a-wearable-data.md) · [Úplná reference](../reference/backend/model-a-wearable.md)

## Osoby v jednotlivých rolích

D1NAMO a PhysioCGM používají vnější leave-one-subject-out: každá osoba je jednou hodnocena modelem, při jehož učení se nepoužila. Racial používá nejvýše pět vnějších skupin. Pořadí osob je deterministické podle SHA verze experimentu, zdroje, role skupiny a ID osoby; vstupní pořadí ani duplicita ID seznamu ho nemění.

Z osob mimo vnější hodnocení se vybere pro kalibraci `max(1, ceil(0,20 × počet_osob_mimo_hodnocení))`. Výběr má vlastní hash podle vnější skupiny. Zbytek slouží učení modelů; musí zůstat alespoň dvě osoby. Osoby modelového učení, kalibrace a validace se neprolínají. Jedna osoba přitom může v jiné vnější skupině plnit jinou roli, jak je pro toto hodnocení očekáváno.

Specifikace popisuje původních devět D1NAMO a deset Physio osob, ale kód odvozuje počet skupin od skutečných vstupů; tyto počty nevynucuje. Původní syntetický tok úspěšně pracoval se čtyřmi osobami. Invariant `raw_cgm_ref_overlap_count: 0` je deklarace odvozená z rozdělení osob, nikoli samostatné porovnání seznamů všech surových referencí. Přítomnost téhož sample ID ve více výsledných skupinách se naopak přímo odmítá.

## Čtyři kandidáti a shodný CGM protějšek

Kombinují se dva kontextové panely a dvě konfigurace LightGBM. Pro každou vnější skupinu se naučí dva regresory: CGM-only a CGM+kontext. Mají shodné hyperparametry a stejné učící, kalibrační a validační osoby. CGM-only protějšek konfigurace shallow tedy není protějškem konfigurace standard.

| Parametr | `shallow` | `standard` |
|---|---:|---:|
| Počet stromů | 200 | 240 |
| Learning rate | 0,04 | 0,03 |
| Listy / maximální hloubka | 7 / 3 | 15 / 5 |
| Minimální počet vzorků listu | 100 | 50 |
| Podíl sloupců na strom | 1,0 | 0,85 |

Obě varianty používají `regression_l1`, L2 regularizaci 1,0, subsample 1,0, seed 20260722, jedno vlákno a deterministický režim s `force_col_wise`. Vstupní matice i cíle se převádějí na float32. Skript neprovádí další hledání parametrů mimo čtyři předem pojmenované kandidáty.

## Intervaly z oddělené kalibrace

Na vnitřních kalibračních osobách se pro každý model samostatně spočtou absolutní chyby. Pro hladiny 0,50, 0,80 a 0,90 funkce použije `numpy.quantile(chyby, hladina, method='higher')`. Poloviční šířku přičte a odečte od validační bodové predikce. Vznikají symetrické intervaly bez dalších pásmových úprav nebo adaptace.

Toto je přesný kvantilový předpis experimentu. Neobsahuje dodatečné pořadí `ceil((n+1)×hladina)` používané jiným společným conformal helperem v projektu. Například pro chyby 1 až 10 je zde 80% poloviční šířka 9. Pod označením „conformal“ v textu reportu proto nepřebíráme jiný kvantilový vzorec. Prázdná kalibrace nemá vlastní náhradní šířku a numerická funkce selže; běžná orchestrace před fitováním odmítá prázdné rozdělení.

Měří se pokrytí skutečné hodnoty včetně krajů intervalu a průměrná šířka. Panely jsou celek, rapid, budoucí CGM pod 3,9 a pod 3,0 mmol/l; poslední je podmnožina předchozího. Prázdný panel vrací pouze `n: 0`. Pokrytí je popisná metrika a není přidáno do rozhodovací brány.

## MAE a hierarchický bootstrap

MAE je průměr absolutního rozdílu predikce a skutečnosti v mmol/l. Bodové relativní zlepšení je `100 × (MAE_CGM − MAE_kontext) / MAE_CGM`. Souhrnný helper nejdříve zaokrouhlí obě MAE na šest míst a potom vypočte zlepšení. Při nulové CGM-only chybě vrátí `None`.

Intervaly nejistoty se počítají zvlášť pro celek a rapid. Každé okno má blok osoby a celé rozhodovací hodiny. V každém bootstrapovém opakování se:

1. Vybere s opakováním stejný počet osob, jako je v daném panelu.
2. Pro každou vybranou osobu se z jejích hodinových bloků vybere s opakováním původní počet bloků.
3. Sečtou počty oken a absolutní chyby obou modelů. Ze spojených součtů se vypočtou MAE, jejich rozdíl a při nenulové baseline relativní zlepšení.

Není to prostý průměr osobních MAE: blok s více okny přispívá více měřeními. Vnější výběr přesto zachovává úroveň osoby. Vývoj používá 2 000 opakování, potvrzení 5 000. Generátor je `random.Random`, jeho seed vychází z SHA pevného seedu, role panelu a počtu opakování. Stejný vstup a role dávají stejný výsledek; různé role mají jinou sekvenci.

95% interval tvoří zaokrouhlené kvantily 2,5 % a 97,5 %. Není-li co převzorkovat, vrátí se `None`. Při nulové baseline může být interval rozdílu MAE platný, zatímco relativní interval je `None`. Položka `replicates` počítá jen použitá relativní zlepšení, takže může být nula i při vypočteném intervalu rozdílu. Nejde o počet všech provedených smyček.

## Výběr na D1NAMO a Racial

Zdroje se nezpoolují do jedné matice; nejprve se dokončí Racial a uvolní paměť, potom D1NAMO. Každý kandidát musí pro preferovaný výběr na **každém** zdroji splnit bodové `MAE_kontext − MAE_CGM <= 0,05 mmol/l`. Z těchto kandidátů vyhraje nejvyšší horší ze dvou rapid zlepšení, potom nejvyšší jejich aritmetický průměr. Při další shodě má přednost panel deployable, shallow a nakonec ID.

Pokud bezpečnostní podmínku nesplní nikdo, zvolí se kandidát s nejmenším nejhorším celkovým zhoršením; zbývající pořadí je stejné. Tento fallback dovoluje vybrat kandidáta pro potvrzení, nevyhlašuje jeho úspěch. Vývojový výběr používá bodové hodnoty, nikoli zde již vypočtené bootstrapové intervaly.

Výběr předpokládá vypočtené rapid metriky obou zdrojů. Prázdný rapid panel nemá klíč relativního zlepšení a vede ke `KeyError`; dostupné pole s `None` může skončit `TypeError`. Neexistuje automatický alternativní výběr pro zdroj bez rychlých změn. První příprava dokumentačního datasetu tuto hranici odhalila; finální ověření používá vymyšlený průběh s rychlými změnami.

## Potvrzovací brána

| Podmínka | Přesné pravidlo |
|---|---|
| Primární zlepšení | Rapid relativní 95% CI existuje a jeho dolní mez je nejméně 10 %, současně přísně nad nulou. |
| Celkové nezhoršení | 95% CI rozdílu `MAE_kontext − MAE_CGM` existuje a horní mez je nejvýše +0,05 mmol/l. |
| `FAIL` | Celkové nezhoršení neprošlo, včetně chybějícího intervalu. |
| `PASS` | Obě podmínky prošly. |
| `INCONCLUSIVE` | Celkové nezhoršení prošlo, primární důkaz nestačí. |

Porovnávají se již zaokrouhlené meze. Přesná rovnost 10 % a +0,05 mmol/l vyhoví. Práh +10 % automaticky splňuje dodatečný požadavek kladnosti, ale implementace výslovně kontroluje obojí. Pokud chybí celková nejistota, větev je FAIL, nikoli INCONCLUSIVE.

## Cache a reportování

CSV predikcí obsahuje 26 polí: zdroj, osobu, sample ID, dva časy, pozorování, kotvu, rapid/L1/L2, hodinový blok, fold, dvě bodové predikce a dvanáct mezí tří intervalů pro dva modely. Čísla se zapisují s 12 významnými místy, LF a bez indexu DataFrame. Kontextové příznaky ani modelové váhy do této cache nejdou. Čtení zachovává identifikační sloupce jako text; vlastní kontrola schématu, jedinečnosti a otisku před převzetím zde není.

Report znovu spočítá souhrn právě z této CSV reprezentace; výsledek proto odpovídá uloženým zaokrouhleným predikcím. JSON obsahuje oba protějšky, intervaly, vývojové souhrny, kauzalitu, současné otisky a guardrails. Markdown vybírá hlavní MAE, intervaly nejistoty a pokrytí kontextového modelu. Některé jeho věty o nulovém ladění, licencích nebo dostupnosti jsou pevný text, ne další nezávislá kontrola. Přesné meze reprodukce popisuje [přehled fází](model-a-wearable.md).
