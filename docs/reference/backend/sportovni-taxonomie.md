# Sportovní názvy a hrubá taxonomie zátěže — reference

Individuální zdrojová reference. Aplikace, HTTP, SQL ani export nebyly spuštěny. Přesné SHA a rozsahy jsou uchovány v neveřejné pracovní evidenci. [Kontext modulu](../../technika/sportovni-taxonomie.md) · [Hlavní reference](../README.md).

## sport_label

`SYMBOL-454a8c6d728b2153` · `backend/services/sport_taxonomy.py:242–268` · SHA256 `bd01ef68335d9876f0305acd31a9a0d14f63053d4799b37b8a03407aececafec`

Signatura: `sport_label(sport: Optional[int], sub_sport: Optional[int]=None) -> str`

**Účel:** Přeloží vlastní mapovaný sport a volitelný subsport do českého názvu reportové aktivity a zachová číslo neznámého hlavního sportu v textu.

**Vstupy:** sport:Optional[int],sub_sport:Optional[int]=None. Tělo konvertuje int(), tedy přijímá i některé řetězce,float/bool podle Pythonu; není to striktní validátor enumu.

**Výstup:** Neznámá aktivita při sportNone nebo zachycené TypeError/ValueError; jinak známý název nebo Aktivita(kód n). Rozpoznaný subsport mimo 0/255 přidá pomlčku a detail; neznámý detail se vynechá.

**Postup:** Při sportNone okamžitý návrat; int sport v try; SPORT_LABELS.get nebo fallback; int sub a SUB_SPORT_LABELS.get v dalším try; pokud detail a opakované int sub není 0/255, spojí base — detail.

**Vedlejší účinky:** Žádné I/O nebo úprava vstupu; čte vlastní slovníky. Není měřením aktivity ani léčebným rozhodnutím.

**Chyby a meze:** Zachycuje jen TypeError/ValueError obou první konverzí. OverflowError pro nekonečný float a jiné cizí __int__ chyby se propagují; druhé int(sub_sport) v podmínce je mimo try. Docstring nikdy nevyhazuje tedy nelze zobecnit na Any.

**Skuteční volající:** activity_glucose_service._build_item630 a reexport přes __all__. Mapa je aktuální vlastní obsah; její deklarovaná úplnost vůči externím Garmin verzím nebyla zde ověřována.

**Čas a souběh:** Synchronní lookup/konverze bez času,délky,tepu či zóny. sportNone ignoruje i známý sub_sport, což se liší od load_type.

## load_type

`SYMBOL-cd51fb32b3620458` · `backend/services/sport_taxonomy.py:445–467` · SHA256 `bd01ef68335d9876f0305acd31a9a0d14f63053d4799b37b8a03407aececafec`

Signatura: `load_type(sport: Optional[int], sub_sport: Optional[int]=None) -> str`

**Účel:** Přiřadí jednu z pěti vlastních hrubých kategorií zátěže pro třídění aktivit podle kódu, s předností vybraného subsportu.

**Vstupy:** sport a sub_sport optionalint, přes int převod; čte SUB_SPORT_LOAD a SPORT_LOAD. Nečte skutečný tep,intenzitu,délku,glykémii nebo dávku.

**Výstup:** aerobic/anaerobic/mixed/rest/unknown podle vlastních map; neznámý kód a zachycená TypeError/ValueError typicky unknown. Známý override může vrátit kategorii i při sportNone.

**Postup:** Nejprve zkusí převést sub_sport a načíst override; truthy override okamžitě vrátí. Pak sportNone→unknown, jinak SPORT_LOAD.get(int(sport),unknown) se zachycením TypeError/ValueError.

**Vedlejší účinky:** Žádné I/O ani změna dávky. Kódy určují interní heuristický štítek a nejsou individuálně predikovaným směrem glykémie.

**Chyby a meze:** OverflowError/jiné __int__ chyby nejsou zachyceny. Univerzální docstring nikdy nevyhazuje se nevztahuje na libovolné runtime objekty; slovníky jsou modulové mutable dict.

**Skuteční volající:** activity_glucose_service._build_item616; výsledky se používají k reportovým skupinám. Vazba na stávající CALC-ACTIVITY-GLUCOSE je pouze doplňující source context, starý důkaz se nemění.

**Čas a souběh:** Synchronní bez hodin; shodné kódy dávají shodný štítek nezávisle na průběhu aktivity. Subsport20/70a další override má prioritu i nad neodpovídajícím hlavním sportem.

## load_label

`SYMBOL-2213400952e476fd` · `backend/services/sport_taxonomy.py:470–472` · SHA256 `bd01ef68335d9876f0305acd31a9a0d14f63053d4799b37b8a03407aececafec`

Signatura: `load_label(load: Optional[str]) -> str`

**Účel:** Přeloží interní kategorii zátěže na český krátký popisek pro řádek a souhrn reportu.

**Vstupy:** load:Optional[str]; lookup LOAD_LABELS nad load or prázdný řetězec. Čte i LOAD_LABELS[LOAD_UNKNOWN] pro výchozí hodnotu.

**Výstup:** aerobní,anaerobní,smíšená,klidová,neurčeno. None/prázdný či neznámý hashovatelný klíč standardně neurčeno.

**Postup:** Vrátí LOAD_LABELS.get(load or '',LOAD_LABELS[LOAD_UNKNOWN]); bez konverze str a bez porovnávání skutečné glykémie.

**Vedlejší účinky:** Žádné I/O nebo mutace, jen čtení společné mapy.

**Chyby a meze:** Bez try; truthy nehashovatelný objekt může vyvolat TypeError, změněná mapa bez unknown KeyError. Anotace nevaliduje vstup.

**Skuteční volající:** activity_glucose_service._summarize260 a _build_item635, také reexport __all__; jde o popisek již určené kategorie.

**Čas a souběh:** Synchronní konstantní lookup bez času. Nemá souběžnou ochranu proti případné externí mutaci mapy.
