# Model C: relativní pořadí vůči vlastní historii

[Vývoj](README.md) · [Kalibrace M3-v2](model-c-m3-v2.md) · [Potvrzovací protokoly](model-c-nove-potvrzeni.md) · [Úplná reference](../reference/backend/model-c-relativni.md)

`nightly_model_c_relative_review.py` zkoumá, zda vyšší pořadí aktuálního skóre vůči dosavadní historii stejné osoby souvisí s vyšší následnou četností CGM labelu L2. Pracuje s již vytvořenými normalizovanými výstupy sedmi dříve použitých kohort. Nevytváří nové labely ani nové nezávislé externí potvrzení. Relativní pořadí není absolutní pravděpodobnost, kauzální účinek dávky nebo doporučení množství inzulinu. Popis odpovídá [dokumentovanému snímku](../zmeny/vydani.md).

## Povolené vstupy a režimy

Cílové NPZ jsou pevně vybrané pro CLVer, CTR, CTR3, MiniDose, PSO1, PSO3 a PSO4. IOBP2 zde není. Skript ověřuje SHA specifikace, rodičovské hypotézy a každé ze sedmi cache. Specifikace nesmí mít pravdivé `serving_approved`. Kontroluje také existenci členů NPZ se jmény `features`, `labels`, `subjects` a `decision_times_ns` podle seznamu souborů `.npy` uvnitř ZIP.

Tato předběžná kontrola neparsuje všechny matice a neověřuje jejich typy, tvary, jednotky, konečnost nebo klinický význam. Samotná přítomnost názvu člena archivu není ověření jeho číselného obsahu. Režim `preflight` po těchto kontrolách vypíše PASS a skončí.

Na rozdíl od potvrzovacích ingestů skript nemá ochranu historického labelu. Labely nepřestavuje, načítá jejich uloženou verzi z pevně určených cache. To však neznamená, že starý report automaticky dokládá výsledek současné implementace metrik a podpůrných podmínek. Je třeba rozlišovat neměnné vstupy, současný výpočet a skutečně doložené spuštění.

Primární větev načte také ověřené vývojové cache DCLP3, DCLP5, Flair a Loop pro rekonstrukci zdrojového logistického modelu a Plattova převodu. Model se učí pouze na zdrojových fit osobách, převod na oddělených kalibračních osobách s rovnou celkovou vahou studií. Cílové labely se nepoužijí pro model, příznaky ani cílovou rekalibraci.

## Od skóre k odvozené tabulce

Pro každou cílovou cache se porovnají délky čtyř základních polí a vyžaduje se dvourozměrná matice `features`. Šířka 51 se v této funkci nekontroluje samostatně; neslučitelný počet vstupů může odmítnout až model. Z modelu a zdrojového Plattova převodu vznikne skóre každého příkladu.

Výsledná odvozená tabulka obsahuje kohortu, osobu, čas, již existující label, zdrojové skóre, průběžný percentil a počet předchozích oken. Názvy kohort mají kapacitu 16 znaků, ID osob 128, labely jsou uint8, časy int64, skóre a percentily float64 a počty historie int32. Příznaková matice v této tabulce již není potřeba pro reprodukci hodnocení.

Souhrn cílových vstupů uvádí cesty, očekávané otisky a počty. `_build_surface` otisky znovu nepřepočítává; předpokládá předchozí ověření hlavním programem. To je rozdíl mezi pomocnou funkcí a celým řetězcem ověření.

## Průběžný percentil a rozběhová historie

Pořadí se počítá samostatně pro každou osobu. Řádky se řadí podle času a při shodě podle původního indexu. Prvních třicet oken vytvoří historii; jejich percentil je NaN. U dalšího okna se použije vzorec

`percentil = (0,5 + počet předchozích skóre nižších než aktuální + 0,5 × počet shodných skóre) / (počet předchozích oken + 1)`.

Aktuální skóre se přidá do historie až po výpočtu. Při třiceti nižších předchozích skóre je první hodnotitelný percentil 30,5/31, přibližně 0,984. Při shodě všech skóre je 0,5. Změna pozdějšího skóre nemění dřívější percentil. Labely se tohoto výpočtu neúčastní.

Implementace má dvě podstatné hranice. **Při shodném čase zahrne druhý řádek již první řádek téhož času.** Text „strictly earlier“ proto není přesným popisem filtru časů menších než aktuální timestamp; jde o předchozí řádky v určeném pořadí. Běžný builder nezávislých oken takové situace omezuje, ale samotný helper tuto podmínku nevynucuje.

Dále se neověřuje konečnost vstupního skóre. Aktuální NaN nemusí vést k nehodnotitelnému percentilu: všechna porovnání jsou nepravdivá a po třiceti předchozích oknech může vzniknout konečných 0,5/31. NaN v historii se také započte do jmenovatele. Samotný následný filtr konečného percentilu není úplnou kontrolou konečnosti původního skóre.

## Způsobilost osoby a kohorty

Do hodnoticí množiny patří jen konečný percentil s alespoň třiceti předchozími okny. Potom se zvlášť posuzuje podpora každé osoby:

| Úroveň | Požadavek |
|---|---|
| Osoba po rozběhové historii | Nejméně 30 oken, alespoň 3 pozitivní a 20 negativních labelů. |
| Kohorta ze způsobilých osob | Nejméně 8 osob, 240 jejich oken a 20 pozitivních labelů. |
| Horní a dolní srovnávací skupina | Nejméně 100 oken v každé a dohromady alespoň 20 pozitivních labelů z těchto dvou skupin. |

Osoby nesplňující první řádek jsou popsány v souhrnu, ale nevstupují do formálních panelů. Počty všech oken po rozběhové historii proto nejsou totožné s počty způsobilých oken. Nedostatečná základní podpora kohorty vrací `insufficient_support` a oba metrické panely `None`.

Samotných osm způsobilých osob již kvůli osobnímu minimu znamená alespoň 24 pozitivních labelů. Samostatná kohortní podmínka 20 zůstává v implementaci a reportu, ale nemění tento aritmetický důsledek současných osobních podmínek.

## Primární panel: stejná váha osob

Každé způsobilé osobě se spočítá AUROC z jejích percentilů a labelů. Hodnota se nejprve zaokrouhlí na osm desetinných míst. Kohortní metrika je nevážený průměr těchto osobních AUROC, nikoli jedno AUROC ze všech smíchaných řádků. Osoba s větším množstvím oken tím v tomto průměru nedostává větší váhu.

Bootstrap čtyřtisíckrát vybírá s opakováním stejný počet celých osob a v každém výběru zprůměruje jejich AUROC. Deterministický seed vychází z verze skriptu, SHA specifikace, kohorty a role `macro_auroc`. Interval je tvořen kvantily 2,5 % a 97,5 %, rovněž zaokrouhlenými na osm míst. Průchod vyžaduje **dolní hranici přísně větší než 0,60**. Přesná rovnost 0,60 neprojde.

## Sekundární panel: horní skupina proti dolní

Používají se jen způsobilé osoby a jejich hodnotitelná okna. Horní skupina má percentil alespoň 0,80 a dolní referenční skupina nejvýše 0,50. Prostřední pásmo se do poměru četností ani jeho podpory pozitivních labelů nezahrnuje.

Poměr je vyhlazený výpočet

`RR = ((pozitivní_horní + 0,5) / (okna_horní + 1)) / ((pozitivní_dolní + 0,5) / (okna_dolní + 1))`.

Čítače se sčítají ze všech oken vybraných osob. Tento panel tedy není průměrem osobních poměrů se stejnou vahou každého člověka. Bootstrap znovu vybírá celé osoby, ale spojuje jejich horní a dolní okna do společných skupin a vypočte tentýž poměr; opakuje to 4 000krát s odděleným seedem role `rate_ratio`.

Po splnění podpory obou skupin musí bodový poměr být alespoň 1,50 a dolní hranice 95% intervalu **přísně větší než 1,00**. Report uvádí `support_metric_version=compared-groups-only-v2`: dvacet pozitivních příkladů pro tento panel se počítá pouze z porovnávaných skupin. Například 24 pozitivních labelů výhradně ve prostředním pásmu tento požadavek nesplňuje.

Nedostatečná skupinová podpora znamená `insufficient_support`, i když už primární panel a bootstrap poměru byly vypočteny. Pokud skupina nemá žádná okna, vyhlazení může stále vytvořit konečný poměr, ale nevážená pozorovaná četnost prázdné skupiny může být NaN. Konečný vyhlazený poměr sám nedokládá dostatek dat ani úspěch.

## Celkový výsledek a plán sběru

Kohorta projde pouze tehdy, pokud současně projde primární i sekundární panel. Nejméně dvě úspěšné kohorty dávají `PUBLIC_RELATIVE_SIGNAL_SUPPORTED_FOR_FUTURE_MODEL_DESIGN`; jinak výsledek zní `WAIT_FOR_NORTH_STAR`. Počet podporovaných kohort zahrnuje ty, které nemají status `insufficient_support`; není totožný s počtem všech sedmi vstupů.

Kladný výsledek připouští návrh budoucí samostatné validace. Neoznačuje již použité kohorty za nové externí potvrzení. Výstup zachovává `serving_approved=false`, `m4_started=false` a zákaz absolutního číselného výkladu rizika. Samotný počet různých názvů kohort není dodatečným auditem jejich vzájemné klinické nezávislosti.

Pomocná plánovací tabulka odvozuje pro dvě oddělené skupiny aritmetické minimum 16 způsobilých osob a 48 pozitivních labelů po rozběhové historii: 2 × 8 × 3. Uvádí rezervu 20 osob a 60 pozitivních labelů. To je plánovací konvence protokolu, nikoli statistický výpočet potřebné síly studie ani záruka splnění skupinového obohacení. Deficity jednotlivých kohort dopočítává jen pro osoby, okna a pozitivní labely; nezaručuje jejich vhodné rozdělení mezi horní a dolní skupinu.

## Uložené soubory a reprodukce

Primární větev po kontrole neexistence zapíše ledger s pevným datem, specifikací a SHA skriptu. Kontrola existence a následný atomický zápis není výhradní vytvoření chráněné proti souběhu. Pak se učí zdrojový model, vytvoří odvozená tabulka NPZ a metadata s jejím hashem, cílovými vstupy, zdrojovými počty, kalibrátorem a proveniencí. Následují report JSON, Markdown a manifest pěti artefaktů: specifikace, obou reportů, odvozené tabulky a metadat.

Reprodukce znovu provede úvodní SHA kontrolu sedmi normalizovaných cílových cache a kontrolu jejich ZIP seznamu. Potom vyžaduje stejné bajty ledgeru včetně skriptu, uloženou odvozenou tabulku a metadata a shodu SHA tabulky s metadaty. Zdrojový model se v tomto režimu **znovu neučí** a cílové příznakové matice se z původních cache znovu nenačítají do modelu. Hodnotí se uložené skóre, percentily a labely.

Oba reporty se bajtově porovnají s nově vytvořeným výsledkem, poté se porovná manifest. Jakákoli neshoda vyvolá chybu. Teprve souhlas všech tří porovnání vytvoří reprodukční souhrn s `all_pass=true`. Metadata nemají nezávislý podpis a jednotlivé souborové zápisy netvoří jednu transakci. Je třeba odlišovat kontrolu konzistence souborů od důkazu jejich původního vědeckého návrhu.

## Co bylo skutečně ověřeno

Prošlo 48 kontrol průběžných percentilů, přesných hranic podpory, původních bootstrapů se 4 000 opakováními, všech sedmi výsledkových větví a reportu. Test s pozitivními labely pouze ve prostředním pásmu ověřil aktuální pravidlo podpory porovnávaných skupin.

Celý původní `preflight`, `primary` a `reproduce` proběhl nad novými dokumentačními soubory, se skutečným malým zdrojovým učením a skutečným porovnáním artefaktů. Výslovně byly nahrazeny konfigurace cílových cache, výsledky dvou hashů specifikace/rodiče a loader vývojových vstupů vymyšlenými podklady. Reprodukce byla ověřena i s loaderem, který by při pokusu o nové učení vyvolal chybu, a se změněným Markdown, který byl správně odmítnut. Žádná původní výzkumná cache, syrová kohorta, pacientský export nebo produkční soubor se nepoužil.
