# Proměnlivost glykémie a sestavení blokových přehledů

[Technická příručka](README.md) · [Reporty](reporty.md) · [Statistické vzorce](../medicina/statistiky.md) · [Semafory částí dne](../medicina/report-semafory.md) · [Reference 14 definic](../reference/backend/report-numerika-a-bloky.md)

**TECH-REPORT-NUMERICS-BLOCKS.** Datová část reportu jednak počítá některé ukazatele proměnlivosti, jednak skládá přehledy částí dne. Tyto úlohy sdílejí vybranou CGM řadu, ale mají jiné jednotky, párování a pravidla nedostatku dat. Tato kapitola navazuje na [výběr zdrojů a pokrytí](report-cgm-vyber-a-pokryti.md). Nevytváří vlastní klinické cíle; význam a odborné zdroje ukazatelů zůstávají v medicínské příručce.

## Kudy data procházejí

```mermaid
flowchart TD
    A[Vybrané CGM řádky pro účet a období] --> B[MODD: rozdíly asi po 24 hodinách]
    A --> C[CONGA: rozdíly asi po 1, 2 a 4 hodinách]
    A --> D[Časové váhy nad celou řadou]
    D --> E[Rozdělení do pěti místních bloků]
    E --> F[Podíly pod nebo nad pevnými mezemi]
    F --> G[Společný semafor a datová brána]
    A --> H[Samostatné adaptéry epizod]
    H --> I[Počet událostí podle hodiny začátku]
    I --> J[Blokový záznam]
    G --> J
    J --> K[Po získání věku přehodnocení větve seniora]
    B --> L[advanced data reportu]
    C --> L
    K --> L
    L --> M[HTML: dostupnost, popisky a tabulky]
```

Výpočty nedělají vlastní dotaz na účet a znovu nevybírají senzor či kvalitu. Musí dostat již připravené měření ve standardní jednotce mmol/L. Některé potřebují vzestupné pořadí časů, přestože jiné si ho pro svou větev znovu vytvoří.

## MODD: rozdíly mezi dny

`calculate_modd` pro každý bod v pořadí vyhledá mezi předchozími body poslední čas v tolerančním okně **24 hodin ±7,5 minuty**, obě hranice včetně. Vezme absolutní rozdíl glykémií a z dostupných párů spočítá průměr na dvě desetinná místa. Vstup musí být vzestupně seřazený, protože se používá binární hledání v předchozí části seznamu.

Pro hodnoty 5, 15 a 5 mmol/L ve třech dnech po přesně 24 hodinách jsou rozdíly 10 a 10, takže MODD=10. Hodnoty se před párováním nesmějí seřadit podle velikosti; tím by se ztratila časová návaznost.

Volba „poslední vhodný“ není obecně volba nejbližšího bodu přesným 24 hodinám. Jsou-li předchozí body v minutách 0 a 7 a aktuální v 1440, použije se bod 7. V příkladu hodnot 5, 10 a 11 tak rozdíl vyjde 1, nikoli 6 vůči bodu v minutě 0. Je to přesná současná implementace reportu.

Časový odstup je absolutních 24 hodin nad běžnými UTC řádky. Při přechodu letního času proto nemusí párovat stejnou místní hodinu sousedního dne. Nejde o samostatnou normalizaci kalendářních hodin.

### Nula a chybějící pár

Bez použitelného páru helper vrátí 0,0. Stejný výsledek vrátí i všechny skutečně shodné spárované hodnoty. Samotný návrat proto tyto dvě situace nerozlišuje a neobsahuje počet párů. Hlavní datový builder se k výpočtu dostane při více než deseti hodnotách; tento počet sám nedokazuje existenci páru kolem 24 hodin.

HTML má ještě vlastní dostupnost: pro MODD předává do formatteru pravdivost `bool(modd)`, takže číselná nula není zobrazena jako běžná známá hodnota. Celá sekce pokročilých indexů má navíc vlastní podmínku podle MODD/LBGI/HBGI. API hodnota, vypočtená dostupnost a skutečné zobrazení tabulky jsou tedy odlišné kroky. Zde se četly současné podmínky šablony; nebyl nově vykonán celý HTML report.

## CONGA: rozptyl změn v hodinovém horizontu

`_calc_conga` používá obdobné párování pro předaný horizont n hodin. Zde také vybírá poslední předchozí bod v intervalu `n×60 ±7,5 minuty`, nikoli nutně nejbližší přesnému časovému cíli. Z rozdílů `aktuální−předchozí` počítá **výběrovou směrodatnou odchylku**, s dělením počtem párů minus jedna. Výsledek v mmol/L zaokrouhlí na tři místa.

| Dostupné páry | conga_value | n_pairs |
|---|---|---|
| Méně než 10 | None / null | Skutečný počet, včetně nuly. |
| Alespoň 10 | Vypočtená SD; může být i 0,0. | Skutečný počet. |

Deset stejných rozdílů má SD=0 a je to platná známá hodnota. HTML pro CONGA rozlišuje None, takže tuto nulu může formátovat jako známou; to se liší od MODD. Podmínka viditelnosti celé sekce ale stále leží nad jednotlivými buňkami.

Builder počítá horizonty 1, 2 a 4 hodiny v jedné CPU úloze. Předem vytvoří společný seznam časů a předá jej všem třem voláním. `ts_list` je optimalizace: musí mít přesně stejné pořadí, délku a vazbu na hodnoty jako cgm_rows. Helper to sám neověřuje. Záměna seznamu může změnit páry nebo vyvolat chybu.

Obecná knihovní CONGA má jinou volbu partnera; porovnání obou cest je v [přehledu společné statistické knihovny](cgm-statistiky-knihovna.md). Pouhé stejné označení ukazatele nedokládá totožné páry nebo výsledek. Zde nebyla nově posuzována klinická ekvivalence těchto implementací.

## Pět bloků dne spojuje tři různé informace

`_calc_hypo_risk_blocks` a `_calc_tar_risk_blocks` skládají společnou tabulku pěti místních bloků: noc, ráno, odpoledne, večer a pozdní večer. Přesné hranice i společné semaforové prahy mají jediný podrobný výklad v [kartě bloků](../medicina/report-semafory.md).

Každý blok propojuje:

1. **Časové podíly** pod či nad mezemi, vzniklé z vah měření.
2. **Počty epizod**, vzniklé samostatnou detekcí a přiřazením podle začátku.
3. **Dostupnost a barvu**, vzniklé z pokrytí a společného semaforu.

Počet čtení n zůstává dalším samostatným údajem. Počet epizod neurčuje barvu a nízký počet událostí nenahrazuje chybějící pokrytí. Jediný nízký bod může dát pomocné procento 100 %, ale s nedostatečným pokrytím blok zůstane nehodnotitelný.

### Procenta vzniknou před semaforem

Oba producenti používají `_bloky_vazene_b207`: časové váhy nad celou řadou a rozdělení podle místní hodiny bodu. Celá váha bodu patří jeho bloku, nerozděluje se přes časovou hranici. Pokrytí bloku je součet těchto vah vůči nominálnímu počtu dnů a pevné hodinové délce bloku, zaokrouhlený před porovnáním. Tento údaj není voláním souhrnného `_calculate_cgm_coverage` s jeho samostatnou časovou podporou.

Hypo producent počítá podíly přísně pod 3,9 a pod 3,0 mmol/L. Rovnost se spodní mezí nepatří pod ni. TAR producent počítá osobní podíl nad tir_high, standardní nad 10,0 a horní nad 13,9. Rovnost se ani zde nepočítá nad mez. Podíly jsou vnořené, nesčítají se jako oddělené kategorie.

Hyper semafor používá jen standardní a horní podíl, nikoli osobní TAR. Například při všech hodnotách 9 mmol/L a osobní horní mezi 7,8 je osobní TAR 100 %, standardní TAR 0 %; při dostatku dat hyper semafor zůstane v nízké větvi. Při hodnotách 11 a osobní mezi 12 je osobní TAR 0 %, ale standardní 100 % a semafor vysoký. Jde o odlišné měřítko, ne o odlišné vstupní měření.

Bez počtu dnů přebírá semafor kompatibilní minimum čtení, zatímco hlavní report předává days oběma producentům. Při nulovém počtu dnů je pokrytí 0 a blok se nehodnotí.

### Počty epizod patří do bloku podle začátku

Hypo producent před zavoláním epizodového adaptéru seřadí řádky podle timestamp. Z událostí vezme místní hour a `_episode_counts_by_block` spočítá, do kterého bloku začátky patří. TAR producent obdobně používá svůj adaptér. Dlouhá událost nezačne znovu jen proto, že přešla do dalšího bloku; rozdělení počtu není rozdělení jejího trvání.

Podpůrný `_block_index_for_hour` vrací první odpovídající blok. Umí i starší blok označený night přes půlnoc, přestože aktuální společná pětice takový blok nemá. Hodinu mimo předané bloky počítadlo vynechá. Nemá vlastní opravu chybných vstupů.

Přesná současná definice epizod patří do [společného epizodového jádra](../medicina/epizody.md). V ověření této kapitoly byly výsledné události výslovnými paměťovými nosiči, aby se ověřila návaznost počtů a jejich nezávislost na barvě. Není to nový důkaz správnosti celých epizodových adaptérů reportu.

## Věk se do semaforu promítne v druhém kroku

Samostatný hypo producent má výchozí senior=False a přímé volání může předat True. Hlavní builder nejprve spočítá bloky bez tohoto argumentu, protože věkový profil sestavuje později. **Po získání skupiny senior znovu vyhodnotí semafory již spočtených bloků se senior=True a příznak doplní.** CGM řádky ani procenta se kvůli tomu znovu nepřepočítávají.

Syntetický noční blok s TBR pod 3,9 ve výši 1,4 %, žádným časem pod 3,0 a dostatkem dat tak nejprve prošel dospělou nízkou větví; pozdější původní věkový krok jej změnil na vysokou senior větev. Při nedostatečném pokrytí tento druhý krok správně ponechal nehodnotitelnost. Dospělá a pediatrická skupina bloky v tomto kroku nemění.

Moderní payload má již klíč porusene. Renderer jej proto považuje za vyhodnocený a nepřepočítává semafor podle věku znovu. Z toho plyne nutnost sledovat celý producent včetně pozdějšího kroku; absence senior argumentu při prvním volání sama nedokládá chybu finálního reportu.

## Co zůstává jen kompatibilním helperem

`_run_start_hours` nemá nalezeného současného volajícího v reportu. Umí podle obecného predikátu sbírat začátky běhů, ale délku bere jako poslední−první čas a běh ukončí prvním nevyhovujícím bodem. Mezery nad výchozích 25 minut jej také rozdělí. Současné epizodové jádro používá vlastní váhy, potvrzování návratu a meze výpadků. Tato dvě pravidla se nesmějí smíchat jen kvůli podobnému názvu.

Jeho vnitřní `_close` pouze přidá místní hodinu začátku, pokud dosažená délka splní minimum včetně hranice. Nenese strukturu celé epizody a sám stav neresetuje. Funkce má význam pro čtení vlastního kódu a starší podporované volání; není doloženou další cestou generování dnešního počtu hypoglykémií.

## Pole blokových záznamů

| Pole | Význam / jednotka |
|---|---|
| label, hours | Název a zobrazený místní interval. |
| n | Počet řádků přiřazených bloku. |
| pokryti_pct | Procento nominální délky bloku zastoupené vahami; None při chybějících days. |
| tbr_pct, tbr2_pct | Procenta váženého času pod 3,9 a pod 3,0. |
| tar1_pct, tar_std_pct, tar2_pct | Procenta nad osobní mezí, nad 10,0 a nad 13,9. |
| hypo_count, tar_episode_count | Počet začátků událostí příslušného typu. |
| risk | high, low nebo nodata podle společného semaforu; nejde o přímý odhad pravděpodobnosti příští události. |
| porusene | Seznam známých podílů na nebo nad společnými mezemi. |
| duvod_nodata | Konkrétní důvod nehodnotitelnosti. |
| senior | Hypo větev skutečně použitá při vyhodnocení; v hlavním builderu se může doplnit později. |
| tir_high | Osobní mez použitá pro doplňkový tar1_pct v TAR záznamu. |

## Ověření a hranice důkazu

14 nových definic má jednotlivé významové karty a 81 samostatných syntetických případů. Původní AST funkcí běžela se skutečnými časovými vahami a společnými denními okny; epizody byly výslovným paměťovým nosičem. Nezávislé úplné vyhledání přípustných předchozích partnerů porovnávalo MODD a CONGA s jejich binární implementací. Prověřené jsou hranice, jednotky, počet párů, přímé větve semaforů i pořadí věkového přehodnocení.

Původní první volání builderu a pozdější věkový If byly vykonané jako přesné samostatné AST úseky. Počáteční podezření založené jen na prvním volání se tím vyvrátilo; nebyl založen nález neplatné věkové větve. Původní moderní normalizátor byl pouze již popsanou závislostí, ne další novou kartou. Neběžel celý report, skutečné DB, CPU executor, endpoint, cache, prohlížeč, telefon, síť či nasazení. [Důkaz a omezení](../vyvoj/overeni-dokumentace.md#overeni-report-numerika-bloky-20261023).


[Skutečné reportové převody epizod](report-epizody-zotaveni-frekvence.md) mají navazujících 11 karet a 64 syntetických případů s původním jádrem. Jde o samostatný důkaz od předchozích paměťových nosičů počtů bloků; nevztahuje se na neprovedenou SciPy větev.
