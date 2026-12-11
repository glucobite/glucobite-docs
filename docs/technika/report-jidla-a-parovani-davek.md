# Jednotlivá jídla, přiřazené dávky a reportové časování

[Reporty](reporty.md) · [Souhrny skupin jídel a PPG](report-korekce-a-jidla.md) · [Záznamy a průzkumné porovnání](report-zaznamy-a-porovnani-inzulinu.md) · [Statistiky jídel API](statistiky-jidla-api.md) · [Reference](../reference/backend/report-jadro-davky-jidla.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-jadro-davky-jidla-20261023)

Report má vedle 90denních skupin jídel také seznam jednotlivých odezev ve vlastním reportovém období. Pořadí podle AUC není totéž co pořadí podle potřebné dávky a textový řetězec navázaných dávek není vždy stejným přiřazením jako číselná dávka v tomto seznamu.

## CALC-REPORT-MEAL-INSTANCE-RANKING — až deset jednotlivých odezev

Výběr používá MealResponse patřící účtu a nesmazané zdrojové jídlo v `[period_from,period_to)`, is_clean=True, známou AUC a sdílenou bránu známého CGM pokrytí ≥ 70 %. Řadí AUC sestupně a vezme nejvýše deset odezev. Datum je čas **jídla**, nikoli přepočtu odezvy. Na rozdíl od skupinového 90denního žebříčku nejde o průměr více výskytů téhož jídla a není tu minimum dvou výskytů.

### Číselná dávka podle blízkosti

Pro vybraná jídla se načtou nesmazané, neprostřikové dávky s insulin_type přesně rapid v celkovém pásmu od nejdřívějšího jídla−1h do nejpozdějšího+1h. Každá dávka se přiřadí k nejbližšímu **z vybraných jídel** v intervalu ± 60 min včetně. Při shodě vzdálenosti vyhraje dřívější jídlo. Dávka se v tomto číselném součtu nepoužije u dvou jídel.

Bolus_u je součet přiřazených dávek zaokrouhlený na jednu desetinu U; bolus_count jejich počet. Bez přiřazené dávky je bolus_u=None. Shared_bolus znamená, že nějaká vhodná dávka byla poblíž jídla, ale byla přiřazena jinému bližšímu či dřívějšímu jídlu. Není to pokyn rozdělit jednu dávku mezi dvě jídla.

`insulin_per_portion = round(bolus_u / portion_value,2)` vzniká jen při kladné dávce i porci. Pole effective_icr je alias téže hodnoty. Jednotka je **U na číselnou jednotku zapsané porce**, nikoli gramy na jednotku nebo U na 10 g. Například 8 U a portion_value 2 dávají 4 U na tuto jednotku porce. Srovnání různých jednotek porcí bez další normalizace není srovnáním stejné veličiny. [Současný limit označení ICR v tooltipu](report-grafy-javascript.md) je již veden jako FIND-D3-649.

Raw icr_quality používá AUC: pod 200 good, 200–500 včetně moderate, nad 500 poor, pokud existuje bolus_u a známá AUC. Tento strojový příznak neověřuje správnost konkrétní dávky ani vhodnost dalšího podání.

### Textový řetězec podle uloženého propojení

Samostatný dotaz načítá exactrapid dávky podle **meal_event_id** vybraných jídel, nesmazané a neprostřikové, řazené časově. Nemá vlastní časovou podmínku dávky: dávka za hranicí období může být v řetězci, pokud odkazuje na zahrnuté jídlo. Textový řetězec proto není novým přepočtem TDD reportového období.

`_format_dose_chain` zaokrouhlí časový rozdíl vůči jídlu na celé minuty **před volbou popisku**. Méně než −5 min je pre-bolus, −5 až +5 včetně „při jídle“, více než+5 „+Nmin“. Zaokrouhlených 5 min může tedy vzniknout i z raw 5,49 min. Dávka je na jednu desetinu U, neznámý subtype jako rapid, více položek se spojí+ v dodaném pořadí. Prázdný řetězec dávek znamená pomlčku.

Příklad: jídlo A v 10:00, jídlo B v 10:20, dávka v 10:15 s uloženou vazbou na A. **Číselně** ji blízkost přiřadí B, ale **textový řetězec** ji zobrazí u A. Jde o současnou souběžnou kompatibilitu dvou metod. Čtenář nemá automaticky předpokládat, že bolus_u a doses_text popisují přesně stejný soubor dávek.

## Kategorie dávek — stejná veličina jako v API, jiné okno

Reportová meal_dose_by_category agreguje dávky navázané na jídla reportového období podle současné kategorie katalogového jídla. Použije přesně rapid, nesmazané/neprostřikové dávky. Počet jídel je COUNT DISTINCT MealEvent.id, ale průměr/min/max se počítají z **jednotlivých dávek**, nikoli z denních či jídelních součtů.

Tuto veličinu definuje společná [karta kategorií CALC-MEAL-DOSE-GROUP-API](statistiky-jidla-api.md#report-category-source). Reportový producent má navíc uzavřenou horní hranici reportového období podle jídla. Vlastní čas dávky samostatně neomezuje. Prázdný/NULL název se přepíše na Ostatní až po SQL seskupení, takže tím automaticky nesloučí různé skupiny do jedné.

Vzorec se nepřejmenovává na „průměr inzulinu na jídlo“. Například dávky 1 a 3 U k jednomu jídlu a 8 U k druhému mají průměr jednotlivé dávky 4 U a dvě jídla; průměr součtů na jídlo by byl 6 U. Report předává hodnoty na jednu desetinu a nemá v tomto inline bloku další celkovou agregaci přes kategorie.

## CALC-REPORT-BOLUS-TIMING-HISTOGRAM — šest časových košů

Report vybírá známé bolus_timing_min podle nesmazaného jídla v reportovém období. Tento konkrétní dotaz nepřidává is_clean ani coverage bránu jídelního žebříčku. Čte hotové odstupy; nově nepáruje dávku a jídlo.

| Zachovaný datový klíč | Interval minut |
|---|---|
| very_early | t<−30 |
| early | −30≤t<−15 |
| optimal | −15≤t<0 |
| with_meal | 0≤t<10 |
| late | 10≤t<30 |
| very_late | t≥30 |

Jde o šest vzájemně se nepřekrývajících časových košů. Historický klíč optimal zůstává v JSON jako název koše; report tím nepočítá nový podíl klinicky „ideálních“ podání. Pred_jidlem_pct je pouze podíl známých odstupů **striktně pod 0** ze všech vybraných známých odstupů, na jednu desetinu. Nula je při jídle, ne před ním. Průměr avg_min je také z těchto známých hodnot na jednu desetinu. Bez známých hodnot se klíč bolus_timing do advanced vůbec nepřidá.

[Statistické API časování](statistiky-jidla-api.md#report-timing-api-counts) má jiné tři překrývající se počty a jiné meze. Jeho early/optimal/late proto nelze dosadit do šesti reportových košů jen podle podobného názvu.

## ISF pro jednotlivou událost

Vnořený `_isf_rc` z event.start načte ISOčas a předá jej se společným odhadem a reportovou zónou do [původního ISF výběru](report-isf-auc.md). Chybný nebo chybějící čas vrací None. Neprovádí nový DB odhad ani vlastní průměr. Při tvorbě dokumentace se ověřilo pouze původní předání marker provideru; vlastní ISF algoritmus je doložen dřívějším samostatným ověřením a nepřičítá se znovu.

## Ověření

45 společných kontrol spolu se [záznamy a průzkumným porovnáním](report-zaznamy-a-porovnani-inzulinu.md) provedlo původní vnořené helpery a přesné okolní bloky. Ranking případy ověřují oba kraje 60 min, jedno přiřazení dávky, časovou shodu/dřívější jídlo, číselnou porci, dvě odlišná propojení a jejich SQL kontrakty. Kategorie a histogram prověřují význam jmenovatelů a přesné časové meze.

SQL se skutečně sestavilo a kompilovalo pro PostgreSQL. Odpovědi byly předvybrané paměťové seznamy a neprováděly skutečné WHERE/ORDERBY/JOIN. Žádné skutečné dávky, párovací služba, DB, účet, celý core/report, telefon, síť, cache/souběh, nasazení ani klinické převzetí se nespouštěly. Dokládá se současný program a jednotky jeho výstupů, nikoli doporučení pro další dávku.
