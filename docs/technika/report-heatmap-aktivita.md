# Časové vzorce, aktivní dny a srovnání víkendů

[Technický přehled](README.md) · [Reporty](reporty.md) · [Denní kroky](report-aktivita-dech-tep.md) · [Reference deseti definic](../reference/backend/report-heatmap-aktivita.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023)

Tato kapitola vysvětluje čtyři reportové výpočty. První dva pracují s mapou typického týdne, třetí označuje aktivní dny a hledá vysoké CGM body v pevných oknech, čtvrtý porovnává pracovní dny s víkendem. Jejich četnosti ani datová minima nejsou vzájemně zaměnitelná. Vlastní prahy a jejich reprodukce nepředstavují klinickou validaci ani doporučení dávky.

## CALC-REPORT-HEATMAP-PATTERNS — vzorce v mapě týdne

**Podklad a implementace:** aktivní `_calc_heatmap_patterns` přijímá výstup `_calc_heatmap`. Producent zařazuje body podle místního dne týdne a hodiny. Průměr buňky je bodový a už zaokrouhlený na jednu desetinu, SD je výběrová SD bodů při alespoň dvou hodnotách. Buňka může spojit několik pondělků stejné hodiny; nepředstavuje jednu konkrétní hodinu kalendáře.

Detektor používá buňky se známým průměrem v mmol/L a nejméně třemi **body**, nikoli třemi různými kalendářními dny. Neprovádí vlastní kontrolu pokrytí. Parametr `period_days` je v tomto helperu nepoužitý. Prázdný výsledek sám neprokazuje nepřítomnost vzorce; renderer zvlášť pracuje s počtem hodnotitelných buněk.

| Datový typ vzorce | Přesná podmínka a výběr |
|---|---|
| `hypo_cluster`, jedna hodina | Průměr pod 3,9 ve stejné hodině alespoň ve dvou různých dnech týdne |
| `hypo_cluster`, dvě hodiny | Alespoň dva dny týdne s průměrem pod 3,9 v h **nebo** h+1; jen když už žádná z obou hodin nemá samostatný vzorec |
| `hyper_repeat` | Pevně průměr nad 9,0 alespoň ve třech dnech týdne; není to osobní TAR práh |
| `out_of_range` | Hodina s alespoň třemi průměry buněk, jejich prostý průměr mimo 3,9–10,0; vybere se jediná nejvzdálenější od pásma |
| `stable_window` | Hodina s nejnižším prostým průměrem SD alespoň tří buněk |

Sousední dvojice nepřecházejí přes 23→0. OR znamená, že jeden typ dne může mít nízký průměr v první hodině a jiný ve druhé; nepožaduje se dvouhodinový nízký úsek v každém dni. Samostatná hodina má přednost před dvojicí a může její vznik potlačit.

Průměry vybraných buněk se váží stejně bez ohledu na jejich počet bodů a zaokrouhlují na dvě místa. Při shodné vzdálenosti pro `out_of_range` se vybere pozdější hodina; při shodném SD dřívější hodina. „Stabilní“ není synonymum dobré glykémie: i buňky s průměrem 15 a nízkým SD mohou vytvořit stabilní okno.

**Výstup a výběr pěti:** karta obsahuje typ, popis, dny týdne, hodiny, průměr, interní severity a počty. `Occurrence_count` je počet různých dnů týdne, `total_possible=7`. Severity používá mimo jiné průměr pod 3,5 či nad 13,9; rozhoduje až nad zaokrouhleným průměrem. Seznam se stabilně řadí podle severity a zkrátí na pět. Při stejné severity počet dnů dále pořadí nemění.

Interní confidence mapuje alespoň pět dnů na high, tři až čtyři na medium, dva na low. **Nejde o vypočtenou statistickou jistotu.** Aktuální HTML odstranilo hodnotící barvy a slovní „spolehlivý/pravděpodobný“ výklad. Uvádí neutrální kartu a „N ze 7 dnů týdne“. Pro pevný práh 9,0 používá „opakovaně průměr nad 9,0“, případně osobní cíl při shodě osobní meze s 9,0. Historický název `hyper_repeat` není pokynem vydávat všechny hodnoty nad 9 za standardní hyperglykémii.

**Příklad:** tři body pod 3,9 ve středu kolem půlnoci a tři ve čtvrtek kolem půlnoci mohou vytvořit vzorec se dvěma dny týdne. Nemusí jít o dvě potvrzené hypo epizody ani o opakování přes několik týdnů. Toto minimum, způsob průměrování a pořadí jsou projektová pravidla bez zde doložené populační validace.

## CALC-REPORT-TAR-CLUSTERS — průměry nad osobní horní mezí

`_detect_tar_clusters` používá stejnou mapu a minimum tří bodů na buňku, ale bere **předanou horní mez pacienta** `tir_high`. Ve stejné hodině požaduje průměr striktně nad ní alespoň ve dvou dnech týdne. Následná dvouhodinová cesta používá OR, vynechává již samostatně vybrané hodiny a nespojuje půlnoc.

Prostý průměr vybraných buněk zaokrouhlí na dvě místa. Interní high znamená tento průměr nad 13,9 mmol/L, jinak je medium. Výstup ukládá použitý osobní práh. Počet znamená opět dny týdne ze sedmi. Řazení je severity a poté **klesající počet dnů**, teprve potom limit pěti. To se liší od obecné mapy, kde počet není druhý řadicí klíč.

Příklad: tři buňky s průměrem 9,5 a osobní mezí 10 vytvoří obecný vzorec nad pevným 9,0, ale nevytvoří TAR shluk. Při osobní mezi 8 vytvoří TAR shluk už dvě takové buňky. Přesná rovnost průměru a horní meze do shluku nepatří.

Aktuální HTML popisuje osobní mez odlišnou od 10 jako „nad cílem pacienta“, ukazuje správný práh a počet dnů týdne. Staré datové názvy confidence zůstávají kvůli kompatibilitě, ale nezobrazují se jako klinická spolehlivost. Nevydává se interval nejistoty, počet skutečných epizod ani časový podíl nad cílem. Osobní cíl, buňkový průměr a výskyt jednotlivé vysoké hodnoty jsou odlišné věci.

## CALC-REPORT-ACTIVE-DAY-TAR — vysoké body v oknech aktivních dnů

**Účel:** aktivní `_detect_exercise_tar` spojuje denní aktivitu s CGM. Neurčuje, že konkrétní cvičení časově předcházelo vysoké hodnotě nebo ji způsobilo. Historická příčinná věta a citace v docstringu nejsou v této dokumentaci převzaté jako potvrzený odborný závěr.

### Co vytvoří aktivní den

Spouštěče se spojují logickým NEBO:

1. Kroky jsou striktně nad pevným `steps_threshold`, výchozí 7 500.
2. Kroky jsou striktně nad `round(1,3 × průměr dodaných známých kroků)`. Nuly v průměru zůstávají. Při nekladném průměru se použije pevný práh.
3. Volitelná HR cesta má v daném místním dni alespoň 15 vzorků nad 150 tepů/min a rozpětí mezi jejich prvním a posledním časem alespoň 15 minut.

HR query vybírá účet, hodnoty nad 150 a timestamp od `period_from`, bez horní meze. Počet plus rozpětí není výpočet souvislých minut: například 15 vzorků rozptýlených mezi ráno a večer splní časové rozpětí, aniž by dokazovaly nepřerušený patnáctiminutový úsek. Jde o aplikační heuristiku, nikoli stanovení fyziologické zóny pro konkrétní populaci.

### Co vytvoří hodnotitelný den a nález

Pro **každý** aktivní den se použijí pevná lokální okna:

- Primární: 14:00 včetně až 22:00 bez pravého okraje.
- Opožděné: od 20:00 do půlnoci stejného dne a od půlnoci do 02:00 bez pravého okraje dne následujícího.

Výpočet neověřuje, že se aktivita skutečně odehrála mezi 14–18, ani nezná její přesný začátek. Název opožděného okna nemění tuto podmínku.

Alespoň jeden CGM bod v některém okně vytvoří **hodnotitelný aktivní den**. Alespoň jeden bod striktně nad `tir_high` vytvoří nález v tomto dni. Není požadováno trvání epizody, několik potvrzujících bodů ani 70 % pokrytí. Použití jednotného senzorového podkladu je odpovědností hlavního volajícího; helper přijaté řádky znovu kvalitativně nefiltruje. Naivní čas považuje za UTC a převádí jej do zóny reportu.

Primární nález má přednost před opožděným. Bod ve 20:00 tedy nespustí dvě započtení téhož dne. Podíl je `nálezové_dny / hodnotitelné_aktivní_dny × 100`, na jednu desetinu. Počet všech aktivních dnů není jeho jmenovatelem. Při nulovém počtu hodnotitelných dnů zůstává číselná nula s odděleným počtem nula; nejde o ověřené „žádný výskyt“.

```mermaid
flowchart TD
    A[Denní kroky nebo HR spouštěč] --> B[Aktivní datum]
    B --> C{CGM bod v některém pevném okně?}
    C -->|ne| D[Aktivní, ale nehodnotitelný den]
    C -->|ano| E[Hodnotitelný aktivní den]
    E --> F{Alespoň jeden bod nad předanou mezí?}
    F -->|ne| G[Bez nálezu v pozorovaných bodech]
    F -->|ano| H[Primární, jinak opožděný nález]
    H --> I[Nejvýše jedno započtení aktivního dne]
```

**Příklady:** 7 500 kroků samo nesplní pevný práh, 7 501 ano. Dva dny s 0 a 6 000 kroky mají průměr 3 000 a relativní práh 3 900; druhý den je aktivní i pod pevnými 7 500. Jediný vysoký bod ve 23:00 vytvoří opožděný nález, bod následujícího dne v 02:00 už ne. Jediný bod přesně na cíli vytvoří hodnotitelný den, ale ne nález.

**Dostupnost a původ:** bez kroků a DB existuje časný nedostupný výstup. Bez aktivních dnů později vrátí dostupnost podle přítomnosti krokových párů; známé nulové aktivní dny se liší od chybějících kroků. HR může vytvořit aktivní den i bez krokového páru. `step_days_pct` je počet dodaných krokových párů / parametr days, nikoli procento časového pokrytí CGM. Detaily jsou seřazené podle ISO data a okna; pořadí nezávisí na průchodu množinou.

### FIND-D3-660 — pevný popisek třicetidenního průměru

Datové pole `avg_steps_30d` je průměr známých **dodaných** krokových párů. Helper sám nevybírá posledních 30 kalendářních dnů. Hlavní volající předává páry právě vytvořené pro report a vlastní `days`; datové API dovoluje 7–90 dnů a výchozí má 14.

Současné HTML přesto vytiskne pevné „Průměr kroků 30d“. Původní výpočet nad dvěma dodanými dny 0/6 000 při parametru 90 vytvořil průměr 3 000 a původní popiskový výraz jej označil 30d. Procento dostupných krokových dnů v tomtéž výsledku bylo 2,2 % z 90. Pole ani popisek tak nedokládají konkrétní třicetidenní výběr. Šlo o původní AST s označeným paměťovým formátovačem čísel, nikoli o nový celý report či skutečný případ. Kód se neměnil.

## CALC-REPORT-WEEKDAY-WEEKEND — pracovní dny proti víkendu

`_calc_weekday_weekend` dělí CGM podle **místního data**: pondělí až pátek proti sobotě a neděli. Parametr days je nepoužitý. Hlavní call předává osobní `tir_low/high`; fixní TBR zůstává pod 3,9 a pod 3,0 mmol/L. Nejde o nové pevné mezinárodní měřítko pro všechny osobní cíle.

Každá skupina používá všechny své body: podíly jsou bodové bez R5 vah, průměr je bodový, SD populační se jmenovatelem n a CV `SD/mean ×100` na jednu desetinu. Glykémie se vypisuje na dvě desetiny, podíly na jednu. Nestejná hustota bodů mezi dny mění váhu dnů. Devět bodů v cíli jednoho pracovního dne a jediný bod mimo cíl jiného dávají skupinový TIR 90 %, nikoli průměr dvou denních TIR 50 %.

**Dávky a jmenovatel:** TDD je součet `amount` dodaných dávek jen na místních datech, kde má skupina CGM, dělený počtem těchto CGM dat. Den s CGM bez dávky zůstane ve jmenovateli. Dávka bez CGM data se nepočítá. Typy a výběr dodaného seznamu určuje volající; helper jej sám nerozděluje podle rapid/bazál ani nevyhledává další dávky.

Příklad: CGM ve středu a čtvrtek, dodaná dávka 10 U jen ve středu a 100 U v pátek bez CGM dají pro skupinu 10/2 = 5 U/den. Není to průměr z dávkových dnů ani z celého kalendářního reportu. Dvě CGM hodnoty 6 a 8 mají průměr 7, populační SD 1 a CV 14,3 %.

Prázdná skupina má číselné nuly a `day_count=0`, nikoli null. Rozdíly jsou **víkend minus pracovní den**: TIR v procentních bodech, průměr glykémie v mmol/L a TDD v U/den. Současný renderer dovolí srovnávací část až při alespoň dvou CGM datech v každé skupině. Podíly v osobním cíli mají odlišné barevné zacházení než standardní pásmo; rozdílové rámečky jsou neutrální. Samotné dvě CGM data neznamenají dva plně pokryté dny.

Výběr, zaokrouhlení, prázdná skupina a prezentační minimum jsou pravidla aplikace. Neprokazují příčinu víkendového rozdílu ani spolehlivost rozdílu léčby. Nejistota tohoto skupinového srovnání se tu samostatně nepočítá.

## Rozsah ověření

Deset vlastních definic má jednotlivé karty včetně dvou pomocníků confidence, tří řadicích callbacků a skupinového `_block`. Prošlo 64 nových syntetických případů s původními těly, původním producentem mapy a původními GS/CGM/překladovými závislostmi. Původní producent a knihovny jsou již dříve evidované závislosti, nikoli další nové karty či znovu přičtené staré případy.

HR query se sestavila a kompilovala pro PostgreSQL; odpovědi byly výslovné agregované řádky v paměti, ne vykonaná SQL agregace. Aktuální renderové větve byly čtené a jediný původní výraz popisku průměru vykonaný s výslovným formátovačem. Neběžel celý report/HTML/PDF, browser, telefon ani klinická revize. Nebyla importovaná aplikace/config/skutečné modely či DB ani použitá reálná data/účty/integrace/síť; neproběhl ingest, cache, souběh, executor či nasazení. [Doklad a přesné meze](../vyvoj/overeni-dokumentace.md#overeni-report-heatmap-aktivita-20261023).
