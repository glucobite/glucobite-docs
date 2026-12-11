# Záchranné sacharidy a jejich vztah k hypo epizodám

[Technický přehled](README.md) · [Reporty](reporty.md) · [Záchranné sacharidy](../medicina/zachranne-sacharidy.md) · [Zotavení a epizody](report-epizody-zotaveni-frekvence.md) · [Reference šesti definic](../reference/backend/report-rescue.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-rescue-20261023)

Report má samostatný souhrn rescue záznamů a odlišné přiřazení těchto záznamů k hypo epizodám. Následující graf množství a zotavení používá další filtry. Událost proto může být započtená v souhrnu a chybět v grafu. „Rescue“ zde znamená zaznamenanou událost, nikoli samo potvrzené skutečné množství či příčinu zotavení.

```mermaid
flowchart TD
    A[Zaznamenané rescue události] --> B[Samostatný souhrn období]
    A --> C[Časové přiřazení k hypo epizodám]
    C --> D[Obohacené řádky tabulky hypo]
    C --> E[Filtry pro graf množství a zotavení]
    E --> F{Známe požadované množství a časové kotvy?}
    F -->|ne| G[Bod v grafu chybí]
    F -->|ano| H[Osa gramů nebo počtu, přímka a skupiny]
```

Přesná časová okna a jmenovatele jsou různá. Všechny níže popsané výpočty jsou popisné či průzkumné; netvoří návrh optimálního množství sacharidů ani změny inzulinu.

## CALC-REPORT-RESCUE-SUMMARY — množství, původ a části dne

**Implementace a podklad:** `_build_rescue_section` čte nesmazané rescue účtu v intervalu od `period_from` do `period_to`, **oba kraje včetně**. Bez událostí vrátí pouze count=0. Další query získá nesmazaná jídla v oboustranném dvouhodinovém bufferu. CGM dostává už vybrané od hlavního builderu a seřadí je, ale sama nově neřeší zdroj či kvalitu.

### Gramy nejsou počet kusů

Uložené `carbs_grams` mají přednost, včetně známé nuly, a zaokrouhlí se na jednu desetinu. Jen `carbs_source='declared'` se označuje jako neodhadnutý původ: znamená uživatelsky potvrzené gramy, **nikoli laboratorní měření**. Katalogový, odhadnutý či neznámý původ mají příznak odhadu.

Bez uložených gramů tento souhrn násobí libovolné známé `amount` faktorem 5. Neověřuje přitom popisek jednotky. To je rozdíl oproti doménové službě a párování popsaný u FIND-D3-664 níže. Bez gramů i amount zůstane gramáž neznámá.

Součet používá už jednotlivě zaokrouhlené gramáže; průměr jej dělí **počtem událostí se známými gramy**. Nedělí všemi rescue ani počtem událostí s kusovým amount. Například potvrzených 15 g bez kusů, odhad 10 g ze dvou legacy jednotek a třetí událost bez množství dávají známých 25 g, průměr 12,5 g ze dvou gramových záznamů. Počet kusových záznamů je jen jeden.

`total_units` je samostatný starší součet amount. Počet kostek, tablet či jiných položek není bez jejich gramáže společnou sacharidovou jednotkou. Název `grams_est` či `total_g_est` je kompatibilní název pole; hodnota může obsahovat i potvrzené gramy. Skutečný původ určuje doprovodný příznak, ne jméno klíče.

`n_estimated` počítá jen známé gramáže s příznakem odhadu. Událost s neznámou gramáží se do něj nepřičte, přestože má vlastní `grams_is_estimate=true`. `all_estimated=false` při nule známých gramáží tedy neznamená „vše potvrzené“.

### Časové souvislosti a výstup

CGM před událostí je poslední bod nejpozději v jejím čase, nejvýše 20 minut starý, včetně hranic. `after_meal_2h` hledá libovolné jídlo v **±2 hodinách**, včetně obou krajů. Zahrnuje tedy i budoucí jídlo po rescue; není to striktně „po jídle“ ani důkaz příčinné vazby.

Rozdělení dne je podle místní hodiny: noc 00–06, ráno 06–12, odpoledne 12–18 a večer 18–24, vždy bez pravého okraje. Seznam zachovává množství, gramáž a její původ, typ sacharidu, předchozí CGM, vztah k jídlu a poznámku. Typové názvy jsou popisky uloženého záznamu; z této implementační evidence se nepřebírá neověřený obecný fyziologický výklad jejich nástupu.

## CALC-REPORT-RESCUE-REBOUND — vysoký bod po rescue

Tato část stejného producenta používá CGM v intervalu **(čas rescue, čas rescue+2h]**. Bod ve stejném okamžiku patří do „CGM před“, nikoli do následného okna. Bod přesně za dvě hodiny se zahrne. Jeden bod stačí k hodnotitelnosti; maximum striktně nad 10,0 mmol/L označí nález. Přesně 10 nikoli.

Podíl je `události s nálezem / rescue události s alespoň jedním následným bodem ×100`, na jednu desetinu. Rescue bez následných dat má `rebound=None` a v jmenovateli není. Dvě rescue, z nichž jen jedna má následný vysoký bod, tak mohou dát 100 % z jediné hodnotitelné, nikoli 50 % ze všech dvou.

Není tu vlastní minimum pokrytí, trvání nad prahem, potvrzení dvou bodů ani ověření, že vysokou hodnotu způsobily sacharidy. Jde o vlastní projektový detektor vysokého bodu po záznamu. Stejný název rebound v jiné části reportu může mít jinou časovou kotvu, například konec hypo epizody; nelze bez kontroly zaměnit oba jmenovatele.

## CALC-REPORT-RESCUE-PAIRING — přiřazení záznamu k epizodě

`_enrich_hypo_with_rescue` načte nesmazané rescue od začátku období minus tři hodiny do konce plus jednu hodinu včetně. Tento horní buffer je užší než následné hledání ±3 hodiny kolem jednotlivé epizody. Rozsah skutečně načtených událostí proto také omezuje dostupného kandidáta.

Pro **každou** hypo epizodu vybere kandidáta v ±3 hodinách včetně. Rozdíl vůči začátku hypo nejprve zaokrouhlí na celé minuty a až podle jeho absolutní hodnoty porovnává blízkost. Při shodě ponechá první v časově seřazených řádcích. Modelový rescue 1,49 minuty před a jiný 0,99 minuty po začátku se oba porovnají jako vzdálenost jedné minuty; zůstane dřívější, i když raw časově nebyl nejbližší.

Přiřazení není vzájemně jednoznačné: stejný rescue může být přiřazen více epizodám. `paired_with_hypo` je počet různých použitých rescue ID, zatímco průměry zotavení mají epizodový jmenovatel. Dvě spárované epizody s jedním společným rescue proto dají paired_with_hypo=1. Blízkost může být i před začátkem nebo až po zotavení a sama nepotvrzuje léčbu během epizody.

Funkce mění původní slovníky epizod: doplní časový rozdíl, text a raw množství, jednotku, gramy, typ sacharidu a poznámku. Bez přiřazení nastaví `has_rescue=false` a většinu polí vyprázdní. Při opakovaném obohacení ale staré `rescue_amount_raw/rescue_unit_type` nemaže; navazující graf je přes has_rescue nevyužije. Návrat je statistický souhrn, obohacené epizody zůstávají v dodaném seznamu.

Doby zotavení s/bez časového přiřazení používají současné `zotaveni_min` B206, nikoli starý údaj od nadiru. Neznámé zotavení se vynechá, známá nula se zachová. Tyto průměry nejsou kontrolovaným srovnáním účinnosti léčby. [Časová kotva zotavení](report-epizody-zotaveni-frekvence.md).

### FIND-D3-663 — popisek ztrácí přesnost počtu kusů

Pomocník `_rescue_amount_str` formátuje amount pomocí `:.1g`, tedy na **jednu významovou číslici**, nikoli na jedno desetinné místo. 1,5 se změní na „2“, 12,3 na „1e+01“. Jednotku pak připojí jako text.

Původní řádek hypo tabulky tento text převezme. Modelový záznam 1,5 kostky s odhadovanými 7,5 g proto vykreslil „2 kostky (7.5 g)“, zatímco raw amount zůstalo 1,5. Jde o ztrátu přesnosti popisku; uložená raw hodnota a gramy se touto funkcí nemění. Úzká buňka byla skutečně vykonaná s označeným neutrálním barevným nosičem a standardním HTML escapováním, nikoli celý report.

### FIND-D3-664 — rozdílný odhad neznámé jednotky

Párovací `_rescue_grams` použije fallback amount×5 pouze pro přesné legacy popisky `kostky` a `lzicky`. Také původní doménová funkce `legacy_grams` vrací pro neznámý popisek bez gramáže None. API dovoluje volný popisek a uložit množství bez známých gramů; při neznámé jednotce je samo nedopočítá.

Samostatný reportový souhrn naproti tomu násobí 5 libovolné známé amount. Stejný modelový záznam amount=2, jednotka „tableta“, gramy neznámé tak dostal v souhrnu **odhad 10 g**, ale v párování a původní doménové funkci gramy neznámé. Souhrn odhad přiznává příznakem; přesto tato hodnota není doloženým převodem libovolné tablety na sacharidy. Rozdíl je popsaný po jednotlivých cestách a nebyl opraven.

## CALC-REPORT-RESCUE-SCATTER — množství a doba od rescue do zotavení

`_compute_rescue_efficacy` vytváří body, popisnou přímku a skupinové průměry. Název funkce neznamená prokázanou účinnost ani dávkovací doporučení.

### Vstupní filtry a společná časová kotva

Vyžaduje `has_rescue`, známé raw amount, časový rozdíl a aktuální `zotaveni_min`. Časový rozdíl musí být mezi 0 a 60 minutami včetně. Už je zaokrouhlený z párování; nejde o novou kontrolu raw časové značky.

Doba od rescue do zotavení je `zotaveni_min − rescue_delta_min`, obě hodnoty mají společnou kotvu začátku hypo. Jen kladný rozdíl se zahrne. Rescue v okamžiku zotavení či po něm se vyřadí a přičte `excluded_after_recovery`. Tento čítač nezahrnuje všechny ostatní důvody vyřazení, například chybějící množství.

Modelový začátek v 22:00, rescue za 10 minut a potvrzené zotavení za 35 minut dávají 25 minut od rescue. Neznámý konec nevytvoří krátké zotavení. Výsledné minuty se zaokrouhlují na celé číslo, kusový amount na dvě místa a gramy na jedno.

### FIND-D3-662 — známé gramy bez kusového amount z grafu vypadnou

Serverové vstupní schema dovoluje přímé `carbs_grams` bez amount a při uložení zachová amount=None. Samostatný reportový souhrn takovou událost započítá a párování přenese známé gramy.

Graf ale **před volbou osy** vyřadí každou událost s `rescue_amount_raw=None`. Tři platné modelové záznamy po potvrzených 15 g bez počtu kusů proto měly v souhrnu 45 g a v obohacených epizodách 15/15/15 g, ale výsledný scatter count=0 a nedostatek dat. Známá gramáž sama k vykreslení nestačí. Nešlo o skutečné uložení přes API nebo o nový uživatelský účet; byl vykonaný řetězec původních tří reportových helperů nad syntetickými řádky a schema/uložení byly ověřené čtením kódu.

### Osa, regrese a skupiny

Gramová osa se použije jen když **všechny ponechané body** mají známé gramy. Jinak se všechny body přepnou na raw počet s `x_unit='j'`. Tento počet může pocházet z různých popisků jednotek, takže sám netvoří jednotnou sacharidovou veličinu. Známé g=0 se zachová. Ani gramová osa nezaručuje potvrzenou gramáž: mohou v ní být odhady, jejichž příznak se do tohoto podkladu nepřenáší.

Při méně než třech bodech zůstávají přímka a její meze neznámé. Při třech bodech `has_sufficient_data=true` znamená pouze splněný počet. I konstantní x dá tento příznak, slope=0 a intercept rovný průměru y; není to důkaz identifikovaného vztahu.

Sklon je `Σ((x−mean_x)(y−mean_y)) / Σ((x−mean_x)²)`, zaokrouhlený na dvě místa; při nulovém jmenovateli 0. Intercept se pak počítá z **již zaokrouhleného sklonu** a zaokrouhlí na jedno místo. Není to statistický interval ani odhad kauzálního efektu množství.

| Osa | Přesné skupiny hodnot x |
|---|---|
| Gramy | pod 5; od 5 včetně do 10 bez; od 10 do 20 včetně; nad 20 |
| Počet | pod 0,5; od 0,5 včetně do 1 bez; od 1 do 2 včetně; nad 2 |

Průměr zotavení ve skupině se zaokrouhlí na celé minuty. Tři body x=5/10/20 g a y=10/20/40 minut dávají slope=2, intercept=0; je to jen modelový aritmetický příklad. Výpočet neověřuje nezávislost bodů, srovnatelnost okolností, kvalitu celé CGM řady ani vliv jiných faktorů.

**Optimum se nepočítá.** Pole optimal_amount/unit/grams/recovery zůstávají None kvůli kompatibilitě; malá nedostatečná větev některé z těchto klíčů ani neobsahuje. Nejkratší zotavení ve vzorku není návrhem gramáže.

## Ověření a omezení

Šest vlastních definic má jednotlivé významové karty. Prošlo 66 nových společných případů původních těl a formátovačů, původní čisté doménové funkce legacy_grams a úzké původní rescue buňky. Popisná či gramová data byla vymyšlená. Slovníky epizod se měnily jen v paměťové fixture, zdrojový kód ani skutečné záznamy se neměnily.

SQL query se sestavily a kompilovaly pro PostgreSQL, odpovědi byly výslovné paměťové řádky. Neběžela skutečná DB, API zápis či endpoint, aplikace/config/skutečné modely, skutečné účty/data/integrace/síť, ingest, celý report/HTML/PDF, browser/telefon, cache/souběh/executor, nasazení nebo klinické převzetí. Schéma a konstrukce podporované gramové události byly čtené, nikoli skutečně ukládané. [Důkaz a meze](../vyvoj/overeni-dokumentace.md#overeni-report-rescue-20261023).


## Vazba na rebound po hypo epizodě

[Samostatná karta reboundu po hypo](report-tar-rebound.md) používá jiný jmenovatel a interval: uzavřené [start+duration, start+duration+120min], zatímco zde souhrn rescue používá (rescue,rescue+120min]. Odvozená kotva hypo není vždy potvrzené zotavení. Název rebound proto sám nestačí k porovnání obou procent.
