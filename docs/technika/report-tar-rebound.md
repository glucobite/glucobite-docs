# Hyper epizody a vzestup glykémie po hypoglykémii

[Technika](README.md) · [Reporty](reporty.md) · [Společné CGM epizody a zotavení](report-epizody-zotaveni-frekvence.md) · [Rescue agregace](report-rescue.md) · [Medicínské souvislosti](../medicina/report-souvislosti.md) · [Reference sedmi definic](../reference/backend/report-tar-rebound.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-tar-rebound-20261023)

Report rozlišuje **epizodu hyperglykémie** a **nález vysokého CGM bodu po hypoglykémii**. První vyžaduje časově vážené potvrzení začátku a konce. Druhému v jeho okně stačí jediný bod. Oba výstupy mohou používat hranici 10,0 mmol/L, ale nemají stejnou definici, časovou kotvu ani jmenovatel.

```mermaid
flowchart TD
    A[Vybraná CGM řada] --> B[Společné časově vážené jádro epizod]
    B --> C[Hyper nad 10: hlavní sada]
    B --> D[Hyper nad odlišnou osobní mezí: doplněk]
    A --> E[CGM body v následném okně hypo]
    F[Hypo: start a zaokrouhlené vážené trvání] --> E
    E --> G{Alespoň jeden bod v okně?}
    G -->|ne| H[Nehodnotitelná: mimo jmenovatel]
    G -->|ano| I[Maximum proti dvěma prahům]
    I --> J[Počet a podíl hodnotitelných epizod]
```

Výpočty jsou aktivními producenty reportu v dokumentovaném [snímku](../zmeny/vydani.md). Izolované ověření níže dokládá jejich software a meze; neprokazuje medicínskou validitu celé rebound metriky, cílovou populaci ani správnost konkrétního senzoru.

## CALC-REPORT-TAR-EVENTS — časově potvrzené hyper epizody

### Vstupy a společná definice

`_detect_tar_episodes` dostává objekty s timestamp a value v mmol/L. Společné `cgm_epizody` vyřadí chybějící čas či hodnotu, seřadí zbytek a použije původní [časové váhy CGM](cgm-statistiky-knihovna.md). Wrapper nevytváří vlastní periodu ani novou volbu zdroje. Neprovádí nezávislou kontrolu fyziologické platnosti, konečnosti či kvality dodaných bodů.

Začátek potřebuje alespoň 15 vážených minut **striktně nad** hranicí; ukončení alespoň 15 souvislých vážených minut na hranici nebo pod ní. Krátký návrat epizodu nemusí rozdělit. Mezery **nad 16 minut** souvislost přeruší a konec zůstane nepozorovaný. Nejde jednoduše o rozdíl prvního a posledního času ani o pevný počet bodů. Tři pravidelné pětiminutové vysoké body mezi normálními mohou zastupovat 15 minut, ačkoli jejich timestampy se liší jen o 10 minut. Jeden bod v pravidelné patnáctiminutové historii může rovněž zastupovat 15 minut.

Úroveň TAR2 vyžaduje uvnitř epizody samostatný souvislý běh alespoň 15 vážených minut nad 13,9 mmol/L. Jedno čtení nad touto mezí samo úroveň nezmění. Přesně 13,9 do této přísné nerovnosti nepatří. `prodlouzena` přebírá samostatné pravidlo jádra: součet alespoň 90 vážených minut nad 13,9 v některém okně kratším než 120 minut podle jeho řezání. Přesný algoritmus a odborné podklady přísluší společnému jádru, nejsou nově dokazované klinickým významem wrapperu.

Kompatibilní argumenty `min_dur_min` a `correction_bolus_ts` jsou **bez účinku**. Není už platný starý výklad „výchozích 30 minut, po korekci jen 15“; dnešní wrapper používá společné jádro s pevným potvrzením.

### Hlavní a osobní sada

`hyper_epizody_dve_meritka` vždy vrátí hlavní sadu za 10,0 s označením `mezinarodni`. Horní mez profilu se pomocník pokusí převést na float. Je-li neznámá, nečíselná nebo se absolutně liší o méně než 0,05, doplněk je **None**. Při odlišné známé mezi vznikne druhá sada s označením `cil` a stejným pravidlem trvání.

None znamená „druhá sada se nevytvářela“, kdežto **[]** znamená „počítala se, žádná epizoda nesplnila podmínky“. Osobní doplněk nenahrazuje standardní sadu. Hlavní volající předává už `_tir_high` s vlastním fallbackem; neznámý profil na úrovni builderu proto nelze automaticky ztotožnit s přímým voláním helperu s None.

### Co nese řádek

| Údaj | Význam |
|---|---|
| start / end | První a poslední pozorovaný bod za hranicí v epizodě; nejsou odvozené z vytištěných minut |
| duration_min / peak | Vážené trvání na celé minuty / maximum na dvě desetiny |
| level / tir_high / meritko | TAR1 nebo TAR2, použitý práh a standardní či osobní sada |
| hour, start_local, start_date_local | Čas podle aktuálního reportového pásma, nikoli pevně UTC |
| nocturnal / pozdni_vecer | Podle začátku: noc 00–06, pozdní večer 22–24, pravý kraj bez |
| pres_pulnoc | Dodatečná poznámka o překročení půlnoci; nemění okno podle začátku |
| konec_pozorovan | Jádro potvrdilo potřebný návrat |
| ongoing_at_data_end | Řada skončila ještě za hranicí; zobrazené trvání je dolní mez |
| prodlouzena / root_cause | Příznak společného jádra / prvotní text Nezjistena před případným doplněním souvislostí |

`ongoing_at_data_end` není přesný opak `konec_pozorovan`. Při krátkém nepotvrzeném návratu před koncem dat mohou být **oba false**. Chybějící potvrzení tedy nelze zjistit jen z ongoing. Wrapper nemění dodané řádky a sám neprovádí IO.

## Paměťové časové lookup pomocníky

Čtyři `_rc_` funkce slouží opakovanému přiřazování souvislostí bez samostatné query na každý bod. Vyžadují už **vzestupné časy a indexově sladěné řádky**. Neřadí je ani neověřují, takže tento předpoklad patří do kontraktu volajícího.

| Helper | Přesné pravidlo |
|---|---|
| `_rc_nearest` | Jen soused vlevo/vpravo od bisect_left; tolerance v sekundách včetně, při shodné vzdálenosti dřívější. Přesná shoda vybere první duplicitní timestamp. Vrací původní řádek nebo None. |
| `_rc_count_between` | Počet v [lo,hi), všechny duplicity. Obrácené meze se nevalidují a mohou dát záporný výsledek. |
| `_rc_slice_incl` | Nový seznam řádků v [lo,hi], duplicity na obou krajích včetně. Nulové okno může mít body. |
| `_rc_slice_left_incl` | Nový seznam řádků v [lo,hi), nulové okno prázdné. |

Řez kopíruje seznam, nikoli objekty uvnitř. Výběr žádným z těchto helperů sám nepotvrzuje kauzální vztah, kvalitu dat, dávku či skutečné zotavení. Neplatné typy či kombinace naive/aware mohou vyvolat chybu, délkově nesladěný index může selhat nebo vrátit nevhodný řádek. Hledání je logaritmické, vytvoření řezu navíc úměrné počtu výsledků.

## CALC-REPORT-REBOUND-EPISODES — vysoký bod po hypo epizodě

### Skutečná kotva a matematika

`_calc_rebound_rate` bere hypo slovníky a **již seřazenou** CGM řadu. Pro každou epizodu provede:

    kotva = parse_ISO(start) + duration_min minut
    okno = [kotva, kotva + 120 minut]
    hodnotitelná = alespoň jeden CGM bod v okně
    nález = hodnotitelná a maximum hodnot v okně > 10,0 mmol/L
    podíl = 100 × počet_nálezů / počet_hodnotitelných

Oba kraje okna jsou včetně. Podíl se zaokrouhlí na jednu desetinu; zobrazení HTML na celé procento. Bez hodnotitelné epizody je podíl **None**, nikoli nula. S jedním normálním bodem je naměřená absence nálezu **0 %**. Dvě hypo, z nichž jen jedna má následná data a vysoký bod, dávají 100 % z jedné hodnotitelné; druhá je samostatně nehodnocená.

`total_hypos` zachovává všechny epizody. `rebound_evaluable` a `rebound_unevaluable` vysvětlují jmenovatel. Jeden bod stačí i po dlouhé mezeře, neexistuje vlastní požadavek kontinuity či minimálního pokrytí následných dvou hodin. Tentýž bod může hodnotit více překrytých epizod. Není potřeba následná hyper epizoda s 15minutovým trváním.

Funkce nečte `end`, `zotaveni_min`, `konec_pozorovan` ani `ongoing_at_data_end`. U chybějícího duration používá 0, výslovné None však není default a způsobí chybu. Helper sám nepřevádí řetězcový osobní práh, neověřuje konečnost, nevytváří vlastní časové pásmo ani nefiltruje kvalitu CGM. Bez IO, změny vstupů a opakování při chybě.

### FIND-D3-665 — kotva nemusí být potvrzené zotavení

Vážené trvání není obecně čas od začátku do potvrzeného zotavení. Původní řetězec na syntetických bodech 0/5/10 minut pod 3,9 a 15/20/25 minut nad touto mezí dal na levém kraji dat **duration_min=20**, ale **zotaveni_min=15** a poslední nízký timestamp=10. Rebound začal na minutě 20. Bod v minutě 15 mohl vynechat; bod v minutě 140 zahrnul, přestože je 125 minut po potvrzeném zotavení. To není tvrzení, že se kotvy liší v každé pravidelné řadě; krajní váhy a nepravidelnost je mohou odlišit.

Druhý příklad přerušil nízkou řadu mezerou nad 16 minut a vrátil nepozorovaný konec / zotavení None. Následný vysoký bod přesto vstoupil do hodnotitelného reboundu. Výstup proto nelze obecně nazývat „podíl po potvrzeném zotavení“ a bez dalšího srovnat se zotavovacími kartami. Oba příklady skutečně vykonaly původní hypo adaptér i rebound. Aplikace nebyla opravována; zamýšlená kotva vyžaduje posouzení.

### Osobní mez a FIND-D3-666

Osobní práh dodává hlavní volající přímo ze známého `target_high`, jinak None; nedosazuje mu 10. Hlavní číslo zůstává za standardním prahem. Osobní počet a procento používají **tentýž jmenovatel**, jen jinou přísnou nerovnost. Bez osobní meze jsou tyto údaje neznámé; při známé mezi a žádné hodnotitelné epizodě je počet 0, ale procento None.

Příznak `patient_threshold_is_intl` je pravdivý při absolutním rozdílu prahů menším než 0,05. To **není důkaz shodných procent**. Modelový vrchol 10,02 a osobní mez 10,04 daly hlavní podíl 100 %, osobní 0 %, příznak shody true. Původní `build_rebound_scale_note` přesto napsal, že obě čísla jsou stejná, a osobní procento nevypsal. Profilové pole má rozsah 5,5–20,0 bez kroku multiple_of; tento desetinný příklad není vyloučen pouhou definicí pole. Skutečné uložení ani průchod editorem profilu nebyly provedeny.

Jde o nesoulad tolerance a slovního výkladu, nikoli o důkaz skutečného pacientského případu. Příručka neslibuje shodu čísel jen podle příznaku a kód zůstává nezměněný.

### Zobrazení a poslední platný stav

Aktuální původní HTML předvýpočet používá neutrální barvu a větu „Vzestup nad … následoval po N z M…“. Staré stupně nízkého/středního/vysokého rizika podle 20/50 % byly odstraněny 5. října; některé komentáře exportu je stále zmiňují a nejsou platným popisem UI. Standardní práh sám nedokládá validitu tohoto projektového detektoru ani klinickou populaci.

Bez následných dat se ukáže nehodnocený počet. Starší slovník bez `rebound_evaluable` má kompatibilní jmenovatel `total_hypos`; takový cache/snapshot nedokládá dnešní výběr. Osobní poznámka má samostatné chybějící/None/shodné/odlišné větve popsané také v [CALC-REPORT-REBOUND-POPIS](../medicina/report-souvislosti.md).

**Rebound po rescue je jiný výstup:** jeho okno je (čas rescue,čas rescue+2h], levý kraj bez a jmenovatel po rescue událostech. Zde je kotva odvozená z hypo a jmenovatel po hypo epizodách. Výsledky se nemají mechanicky rovnat. [Rescue karta](report-rescue.md).

## Ověření, zdroje a hranice důkazu

Prošlo 78 nových společných syntetických kontrol původních sedmi definic, původního čistého CGM jádra, již dříve popsaného hypo adaptéru a úzké původní HTML poznámky/předvýpočtu. Závislosti a jejich staré případy se nezapočítávají znovu. Reportové pásmo bylo výslovně nastavené na Europe/Prague; jedna příprava před tím omylem porovnávala pražské očekávání s UTC kontextem a není kanonický výsledek. SciPy větev nebyla použita ani nahrazena.

Zdrojové SHA a relevantní historie jsou v pracovní evidenci; současný kód určuje software, nikoli odbornou validaci. Citace společných definic epizod jsou vedené u společného jádra. Vlastní rebound okno, minimum jednoho bodu, odvozená kotva a tolerance nejsou zde vydávány za mezinárodně validovaný celek. Klinické převzetí a vymezení populace zůstávají otevřené.

Neběžel celý report, aplikace/config/skutečné modely/DB/API/SQL, skutečné účty/data/integrace/síť, browser, telefon, HTML/PDF export, cache/souběh/nasazení ani klinické posouzení. Úzké HTML fragmenty používaly přiznaný neutrální formátovač čárky, nikoli celý jazykový kontext. [Ověření a rozsah](../vyvoj/overeni-dokumentace.md#overeni-report-tar-rebound-20261023).


## Co následuje po detekci hyper epizod

[Souvislosti hyper epizod](report-tar-souvislosti.md) doplňují počáteční Nezjistena, výběr jídel/dávek, historický poměr U na 10 g, IOB, příznaky a další kontext. Standardní a osobní sadu klasifikuje hlavní builder společně; definice epizody se tím nemění.
