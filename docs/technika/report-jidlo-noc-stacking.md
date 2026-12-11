# Jídelní okna, noční souhrny a souběh dávek

[Technický přehled](README.md) · [Reporty](reporty.md) · [Souvislosti a zobrazení stackingu](../medicina/report-souvislosti.md) · [Reference šesti definic](../reference/backend/report-jidlo-noc-stacking.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-jidlo-noc-stacking-20261023)

Tato část reportu používá několik různých významů „noci“. Podíl po pozdním jídle, korelace času jídla a epizodové karty mají vlastní okna a jmenovatele. Nelze je sloučit podle podobného názvu. Jde o souhrny zaznamenaných událostí a modelovaného IOB, nikoli o potvrzení úplného jídelního režimu, příčiny noční glykémie nebo bezpečí nezměřeného času.

| Výpočet | Místní okno | Co se počítá |
|---|---|---|
| Podíl vysokých nocí po pozdním jídle | [22:00, 04:00 následujícího dne) | Jen pozdní jídelní dny s alespoň třemi nočními body |
| Korelace posledního jídla a nočního průměru | [22:00, 06:00 následujícího dne] | Nejméně tři body na noc a pět spárovaných nocí |
| Karta noci | [00:00, 06:00) | Minimum bodů a epizody podle místní hodiny začátku |
| Karta pozdního večera | [22:00, 24:00) | Stejná pravidla při jiném startovním okně |

Hranaté závorky značí zahrnutý kraj, kulatá závorka vyloučený. Délka nočního intervalu se při změně času může lišit; tato tabulka popisuje místní hodiny, nikoli univerzální počet hodin v UTC.

## CALC-REPORT-EATING-WINDOW — čas zaznamenaného prvního a posledního jídla

**Implementace a vstupy:** `_calc_eating_window` přijímá seznam časů jídel, CGM a volitelné rapid dávky. Hlavní builder předává tyto podklady z právě sestavovaného reportu. Časy převádí do zóny reportu a z hodin/minut vytvoří desetinnou hodinu. Naivní čas pro první seskupení chápe jako UTC. Bez jídel vrátí pouze `days_with_data=0`; nevytvoří plný objekt s nulovými průměry.

Pro každý místní den má první a poslední zaznamenaný čas. Při souhrnu používá rozdílné množiny:

- Průměr prvního času zahrne jen první jídla před 12:00.
- Průměr posledního času zahrne jen poslední jídla po 11:00.
- Průměr délky okna zahrne jen dny splňující obě podmínky.
- Pracovní/víkendový průměr posledního času zahrne všechny zaznamenané dny, bez tohoto vyřazení.

Tyto filtry jsou heuristiky záznamu, nikoli důkaz, že člověk nesnídal či skutečně nejedl. `Excluded_days_first/last` popisuje počet vyřazených dnů pro konkrétní průměr. Nejde o vyloučení celého dne ze všech dalších ukazatelů.

**Příklady:** samotná snídaně v 08:00 dává známý první čas a neznámý průměr posledního či délky. Samotná večeře ve 20:00 opačně. Jediné jídlo v 11:30 splní oba filtry a vytvoří okno délky 0; nulové vypočtené okno tedy neprokazuje úplný režim jediného jídla denně. Středa pouze v 08:00 a čtvrtek v 08:00/20:00 dávají filtrovaný poslední průměr 20:00, ale pracovní průměr všech posledních časů 14:00.

Souhrnné první/poslední časy jsou zaokrouhlené na dvě desetinná místa hodiny, délka na jedno. Jde o desetinné hodiny, nikoli zápis HH.MM. Původní funkce dále počítá pozdní dny při posledním jídle **po 19:00** a early dny při posledním **do 17:00 včetně**. Aktuální renderer ale early počet nepoužívá jako osobní cíl; cílové stravovací okno bere z profilu a má vlastní pravidla indikace. Historický docstring „target 17:00“ se nepřebírá jako současné doporučení.

Není zde kontrola úplnosti jídel, minimálního odstupu dvou jídel nebo skutečné abstinence mezi nimi. Případná interpretace krátkého okna je projektová heuristika, nikoli doložená diagnóza či skutečné provozování přerušovaného půstu.

## CALC-REPORT-MEAL-NIGHT — pozdní jídlo a noční CGM

### Podíl nocí po pozdním jídle

Do této části vstupují jen dny s posledním jídlem po 19:00. Noční hodnoty jsou od 22:00 včetně do 04:00 následujícího dne bez pravého kraje. Je třeba alespoň tří bodů; podíl je počet kvalifikovaných nocí s nálezem / počet všech takto kvalifikovaných pozdních nocí, zaokrouhlený na jednu desetinu.

**Aktuální pole pro HTML** `late_meal_night_hyper_pct_d86` označí noc při bodovém průměru nad 10,0 mmol/L nebo maximu nad 11,0. Staré datové pole s průměrem nad 9,0 zůstává pro kompatibilitu a nemá se vydávat za současný práh boxu. Při chybějícím novém poli renderer nebere staré procento pod novým popiskem.

Tři hodnoty 9/9/10,5 mají průměr 9,5 a maximum 10,5: staré pole by dalo nález, aktuální nikoli. Přesně průměr 10 či maximum 11 podmínku nesplní. Body ve 04:00 už do tohoto podílu nepatří. Dvě hodnoty nestačí bez ohledu na jejich výši. Nejde o potvrzenou epizodu s určitou délkou ani o časově vážený noční podíl.

Aktuální neutrální box dále vyžaduje alespoň jeden pozdní den a nové procento striktně nad 50 %. Čas 19:00, maximum 11, minimum bodů a hranice podílu jsou vlastní pravidla aplikace, nikoli zde nově potvrzený klinický konsenzus. Počet všech pozdních dnů není automaticky počet nocí ve jmenovateli procenta.

### Korelace posledního času jídla s nočním průměrem

Tato analýza používá [22:00, 06:00] **včetně obou okrajů** a poslední jídlo po 11:00. Noční průměr je bodový a potřebuje tři body. Při seřazeném CGM helper řeže interval pomocí bisect; při neseřazeném vstupu použije původní lineární průchod. Výsledek má zachovat stejné body.

Rapid dávku v místní hodině od 22:00 nebo před 06:00 označí za noční korekci, pokud nemá jídlo v ±30 minutách včetně krajů. Jde o časovou heuristiku, nikoli explicitní potvrzení důvodu dávky. Vyloučení zahrnuje interval **od dávky do dávky+2 hodin včetně obou krajů**; nejde o celý individuální profil účinku inzulinu.

Pro každý den vznikají dvě varianty nočního průměru: všechny body a body mimo vyloučení. Každá varianta potřebuje tři body. **Vyčištěné páry se použijí jen při alespoň pěti takových nocích; jinak helper použije všechny původní páry.** Zvolený podklad není ve výstupu označený samostatným polem.

Pearsonovo r vyžaduje pět párů a nenulový rozptyl obou veličin; jinak je neznámé. Výsledek zaokrouhlí na dvě místa a nevrací samostatný interval nejistoty. Čas posledního jídla je před tím zaokrouhlený na dvě desetinná místa hodiny. Vedlejší noční průměry pro jídla před 18:00 a od 18:00 potřebují po dvou párech a vycházejí ze stejné vybrané varianty. To je jiná hranice než klasifikace pozdního jídla po 19:00.

### FIND-D3-661 — text o vyloučených korekcích při použití původních dat

Pět nocí, každá se třemi body, a jedna korekce odstraňující všechny tři body jedné noci vytvoří pět původních, ale jen čtyři vyčištěné páry. Funkce se proto vrátí k pěti původním párům. Modelový výsledek měl n=5, r=1 a `night_correction_count=1`.

Současný původní výraz HTML při tomto stavu přesto vypíše „2h okno po korekci vyloučeno z průměru“. Rozhoduje jen počet korekcí, nikoli skutečně použitá varianta. Stejná reprodukce s šesti původními a pěti vyčištěnými nocemi už vyčištěný podklad použila. Text není pravdivý obecně pro oba případy. Aplikace se neměnila; důkaz je úzký původní korelační box s označeným nosičem popisné věty, nikoli celý report nebo skutečná osoba.

Korelace sama není důkazem příčiny ani doporučením časování či dávky. Aktuální renderer výslovně rozlišuje znaménko r a popis dat proti příčině. Pozdní a časná jídla se zde neporovnávají jako kontrolovaná studie.

## CALC-REPORT-NIGHT-WINDOW — epizodový souhrn noci a pozdního večera

`_calc_night_safety` zpracuje dodané CGM, rapid dávky, konkrétní denní okno a případné předem spočtené rodičovské a nezávislé L2 události. Hlavní builder je spočte jednou a předává je oběma oknům. [Vlastní epizodové jádro a L2](report-epizody-zotaveni-frekvence.md).

Karta noci bere místní hodiny 00–06 bez pravého kraje, karta pozdního večera 22–24. Minimum CGM pochází z bodů v tomto okně a zaokrouhlí se na jednu desetinu. Epizoda se přiřazuje podle **startovní hodiny**, nikoli podle každého časového překryvu. Událost začínající před půlnocí proto zůstane v pozdním večeru i při přesahu do noci.

`hypo_clusters` je počet rodičovských epizod, `hypo_l2` počet nezávislých L2 událostí. Nejde o počet rodičovských epizod, které někdy uvnitř klesly pod 3,0. `Hypo_pres_pulnoc` počítá přesahy startovně přiřazených rodičovských událostí a maximální délka je z těchto událostí. Nad 240 minut helper přidá diagnostické varování, ale hodnotu tím automaticky neodřízne.

Pokud v okně není žádný CGM bod, helper vrátí neznámé minimum a nulové počty, i kdyby dostal seznam epizod. Tyto nuly se nemají izolovaně interpretovat jako potvrzení bezpečí. Neznámý časový podklad není negativní nález.

**Rapid před epizodou:** `post_late_bolus_hypo` počítá epizody, kterým předcházela některá dodaná rapid dávka o 1–3 hodiny včetně. Nevyžaduje dávce další konkrétní pozdněvečerní hodinu. Dvě způsobilé dávky nevytvoří dvě započtení jedné epizody. Rozdíl neporovnatelných naive/aware časů u dávky se přeskočí. Časová blízkost není důkazem příčiny ani chybně vypočtené dávky.

None v argumentu seznamu znamená „spočítej detektorem“, prázdný seznam „již známé prázdné epizody“. Nová sada tuto náhradní cestu zkoušela s označenými paměťovými detektory; původní detekční jádro a neověřená větev SciPy z předchozí evidence se nezapočítávají znovu jako vykonané.

## CALC-REPORT-STACKING-PRODUCER — souběh rapid dávek podle IOB

**Implementace a vstupy:** async `_calc_stacking_stats` přijímá účet, session, rapid dávky a průměrnou denní rapid TDD v U/den. Práh je `max(1,5 U; 0,10 × rapid_TDD)`. Název metody je dynamický jen při raw desetině striktně nad 1,5; vypsaný práh se zaokrouhluje na dvě desetinná místa.

Pro každou dávku se query ptá na poslední IOB účtu **od 20 minut do 1 minuty před dávkou, oba kraje včetně**, sestupně podle času a s limitem jednoho řádku. Nehledá IOB v okamžiku dávky ani po jejím přidání. Hodnota IOB je modelovaný údaj v U, nikoli přímé fyziologické měření.

None znamená neznámý IOB a dávka se nezahrne do jmenovatele. Skutečný IOB 0 je známý a zahrne se. Známá hodnota se nejprve zaokrouhlí na dvě místa a teprve potom porovná striktně s raw prahem. Při prahu 1,5 tedy 1,504 vytvoří 1,50 a neudálost, 1,506 vytvoří 1,51 a událost.

**Matematika a výstup:** podíl je `počet_událostí / dávky_se_známým_IOB ×100`, na jednu desetinu. Combined_iob je zaokrouhlený součet zaokrouhleného IOB a dodané amount; vypsaná dose_u se zvlášť zaokrouhluje na jednu desetinu. Vypsané dílčí hodnoty proto nemusí vždy reprodukovat součet se stejnou přesností.

Například IOB 2/0/None/3 u čtyř dávek tvoří tři známé, jednu neznámou a při prahu 1,5 dvě události: 66,7 %, nikoli 50 % ze všech čtyř. Průměr IOB událostí je 2,5. Bez známého IOB je `has_data=false` a počet neznámých se zachová. Při známém IOB má souhrn data i při nulovém počtu událostí.

**Výřez proti celku:** detaily se řadí podle skutečného datetime a vrací se **nejstarších dvacet**. Počet událostí, průměr IOB a maximum kombinace jsou ze všech událostí před výřezem. Modelových 22 událostí tak dalo vypsaných 20 s maximem 3 U, ale celkové maximum 11 U z vynechané novější události. To není změna souhrnu při omezení seznamu.

Minimum **20 známých dávek** patří do již popsané prezentační brány, nikoli do této datové funkce. Ta může vrátit procento i z jedné známé dávky. [Samostatná karta zobrazení, málo dat a jmenovatel](../medicina/report-souvislosti.md). Práh 1,5, desetina rapid TDD a minimum zobrazení jsou vlastní pravidla projektu; obecná odborná potřeba zohlednit IOB sama nevaliduje tyto konkrétní konstanty.

Funkce nemění dávky, neukládá je a nepřepočítává jejich farmakologický účinek. Chyby query či typů se šíří. Samotný časový souběh a modelované IOB nejsou pokynem další dávku přidat, ubrat nebo ji vynechat.

## Vedlejší účinky a rozsah ověření

Jídelní a noční výpočty nemají vlastní DB zápisy ani cache. Volitelný diagnostický log jídelního okna má vlastní usekávací `_hhmm`; při zapnutém debug příznaku a chybějícím prvním průměru může jiný číselný formát v téže větvi vyvolat TypeError. Ověření používalo výslovné paměťové příznaky/loggery a nečetlo skutečné nastavení či logy.

Šest vlastních definic má samostatné karty. Prošlo 55 nových společných syntetických případů původních těl a formátovačů, se skutečnými dříve popsanými časovými závislostmi. Epizody byly předpočtené vstupy; náhradní detektory a logger byly výslovné nosiče. Neproběhlo nové vykonání původního epizodového jádra ani SciPy. IOB query se jen sestavily a kompilovaly pro PostgreSQL, skalární odpovědi byly vymyšlené; skutečná DB neběžela.

Úzký původní korelační box běžel s výslovným popisným textovým nosičem. Nešlo o celý renderer/report/HTML/PDF, browser či telefon. Nebyla importovaná aplikace/config/skutečné modely, nebyly použité skutečné záznamy/účty/integrace/síť a nebyl ověřen ingest, cache, souběh, executor, nasazení či klinická vhodnost. [Doklad a meze](../vyvoj/overeni-dokumentace.md#overeni-report-jidlo-noc-stacking-20261023).
