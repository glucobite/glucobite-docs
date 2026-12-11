# Souvislosti hypoglykémií a záložní výběr v reportu

[Technika](README.md) · [Reporty](reporty.md) · [Vznik hypo a zotavení](report-epizody-zotaveni-frekvence.md) · [Reportový výběr ISF](report-isf-auc.md) · [Phantom kandidáti](report-phantom-jidla.md) · [Reference čtyř definic](../reference/backend/report-hypo-souvislosti.md) · [Ověření](../vyvoj/overeni-dokumentace.md#overeni-report-hypo-souvislosti-20261023)

Report doplňuje epizodám údaje o zaznamenaném inzulinu, jídle, tepu a CGM a vybírá jednu kategorii. Historické názvy `root_cause`, „bazální přeúčinek“ či „Overcorrection“ jsou kompatibilní klíče; současné krátké popisky vysvětlují **souvislost v datech**. Neprokazují skutečnou příčinu, chybu dávkování ani potřebu terapii změnit.

Hlavní cesta nejprve používá pořadí `_add_hypo_root_cause`, následně může dosud nezjištěnou kategorii doplnit [opožděný phantom úsek](report-phantom-jidla.md). Teprve potom `_m241_probabilistic_fallback` zkoumá stále přesně Nezjistena události. Ostatní kategorie záložní výpočet zachová.

```mermaid
flowchart TD
    A[Hypo epizoda a zaznamenané IOB] --> B[Čtyři kontextové prefetche]
    B --> C[ISF callback a první vyhovující pravidlo]
    C --> D{Kategorie zjištěna?}
    D -->|ano| E[Ponechat popis]
    D -->|ne| F[Případný opožděný phantom kontext]
    F --> G{Stále přesně Nezjistena?}
    G -->|ano| H[CGM vzestup 2–4 h před]
    H --> I{Vzestup nad 2?}
    I -->|ano| E
    I -->|ne| J[Dávkoví kandidáti a časová absence jídla]
    J --> E
```

## CALC-REPORT-HYPO-CONTEXT — původní pořadí souvislostí

### Co se načítá

Prázdný seznam nic nedotazuje. Jinak přijdou čtyři čtecí query účtu:

| Data | Přesný výběr |
|---|---|
| Jídla | Nesmazaná, timestamp před nejpozdějším startem hypo; bez dolní hranice, protože poslední jídlo mohlo být dávno |
| Dávky | Nesmazané, bez prostřiku, rychlé podle `lower(insulin_type)` v původních RAPID_TYPES; [nejstarší start−2h, nejpozdější start) |
| CGM | Od nejstaršího startu minus 2 h 7,5 min do nejpozdějšího startu včetně, původní dynamický CGM_SENSOR_ONLY zdrojový/kvalitativní filtr |
| Tep | Health Connect HR, [nejstarší start−2h, nejpozdější start) |

RAPID_TYPES zahrnuje rapid, novorapid, humalog, apidra, fiasp, lispro a aspart. Dynamický CGM filtr při sestavení query čte reportový zdrojový kontext, vylučuje kalibrace, smazaná data a příslušné quality flags; není to libovolné CGM ze všech senzorů. Jeho samotný výběr a arbitráž mají [samostatnou kartu](report-cgm-vyber-a-pokryti.md).

Pro konkrétní hypo je poslední jídlo **striktně před začátkem**. Jídlo se shodným timestampem se do „před“ nezařadí. Dávkové a tepové okno je [začátek−2h,začátek), levý kraj včetně a pravý bez. CGM pro dvě hodiny před začátkem je nejbližší bod v ±7,5 min včetně, při remíze dřívější.

### Který IOB a ISF se použije

Pokud slovník obsahuje klíč `iob_pri_zacatku`, použije jej **i při hodnotě None**. Neznámý hlavní IOB se nenahrazuje známým starším údajem. Pouze starší slovník, kde klíč úplně chybí, přejde na `iob_2h_before`. Oba údaje jsou v U; tento klasifikátor IOB znovu nepočítá.

Výslovnou výjimkou je níže popsaná Overcorrection: její nerovnost používá **IOB dvě hodiny před hypem** s CGM z téhož okamžiku. Nelze tedy univerzálně napsat, že všechna pravidla používají hlavní IOB.

Vnořený `_isf_ev` volá synchronní callback pro každou epizodu před výběrem kategorie. Truthy hodnotu převede na float; None a nulu považuje pro tuto větev za neznámé. Bez callbacku/odhadu není stará náhrada 0,85. Běžný main používá [původní výběr použitelného ISF](report-isf-auc.md), nikoli průměr denních snapshotů. Vadný vlastní callback zde nemá catch a může výpočet přerušit i před kategorií, která by ISF nepotřebovala.

### Přesné pořadí

`T` níže je předaný dynamický práh v U. Podmínky se provádějí v pořadí první shody.

| Pořadí | Raw kategorie | Podmínka |
|---|---|---|
| 1 | Stacking | Známý hlavní IOB >2×T a alespoň jeden rychlý dávkový řádek v předchozích 2 h |
| 2 | Fyzicka zatez | Alespoň tři HR řádky >100 bpm, nejstarší takové měření striktně více než 20 min před začátkem |
| 3 | Velky bolus | Hlavní IOB >T a poslední známé jídlo před méně než 4 h |
| 4 | Bazalni preucinek | Známý hlavní IOB <0,5 U a předaný nocturnal=true |
| 5 | Tail efekt | Hlavní IOB od 1 U do T včetně a poslední jídlo alespoň 3 h před |
| 6 | Overcorrection | Známý ISF, IOB **2 h před** >1 U a IOB2h×ISF >CGM2h−3,9 |
| 7 | Fyzicka zatez, slabší větev | Existuje alespoň jeden HR řádek >100 bpm více než 20 min před začátkem |
| 8 | Prodlouzene lacneni (IF) | Není nocturnal, hlavní IOB <1 U, známé poslední jídlo před více než 10 h a místní hodina 5 až 11 včetně |
| 9 | Nezjistena | Žádné předchozí pravidlo nevybralo kategorii |

„Alespoň jeden rychlý dávkový řádek“ není počet pouze nepropojených korekcí. Také poznámka o alespoň třech tepových měřeních neplatí pro **slabší sedmou větev**: ta může uspět s jediným dřívějším vysokým bodem, pokud předchozí pravidla nic nevybrala. Řádky nad 100 a čas prvního z nich nedokládají souvislé trvání pohybu. Obecný klinický výrok ze starých komentářů se z těchto podmínek nepřebírá.

Raw noční bazální kategorie nečte žádnou skutečnou bazální dávku ani model jejího účinku. Současný krátký popisek proto výslovně nechává příčinu neurčenou. Overcorrection zase nevyžaduje nalezený řádek nepropojené korekční dávky; její samotná nerovnost nepotvrzuje, že člověk skutečně provedl korekci v tomto okně. Klasifikace se musí číst spolu s dostupným kontextem.

## Co se přidá do epizody

Výpočet mění původní slovník a vrací None. Doplní/přepíše kategorii, `cgm_2h_before` na dvě desetiny, bodový průměr HR na jednu a minuty od nejstarší elevace. Průměr tepu se počítá po měřeních bez časových vah.

`souvislost` nese hlavní IOB přes get, starý 2h IOB, noc, hodiny od jídla na jednu desetinu, součet známých rychlých U a samostatný součet známých U s `meal_event_id=None`. Bez takových množství je None; známá nulová dávka dává známých 0 U. Při legacy výběru může být hlavní položka v kontextu None, i když kategorie využila starý 2h IOB.

CGM „při korekci“ hledá kolem **první** časově nepropojené dávky, ne kolem největší či nejbližší začátku hypo, a tiskne na jednu desetinu. To není tentýž údaj jako CGM dvě hodiny před začátkem. `isf_pouzit` se zapíše jen pokud vyhrála Overcorrection, na dvě desetiny.

Původní úzký `hypo_souvislost_detail` dává přednost známým korekčním U před součtem všech rychlých U, připojí dostupnou glykémii u první z nich, hodiny od jídla jen do 24 včetně a případný M241 vzestup. Neznámé nepíše jako nulu; známá nula je viditelná.

Čtyři prefetche jsou počet **této funkce**, nikoli celé reportové pipeline. Následný fallback může přidat více query na každou stále nezjištěnou událost. Lokální funkce sama nezajišťuje transakční snapshot, retry či cancellation guard a nemá catch chyb DB, dat nebo callbacku. Neprovádí databázové zápisy.

## CALC-REPORT-HYPO-FALLBACK — doplnění dosud nezjištěných

### CGM větev

M241 nejprve vytvoří a seřadí nové CGM dvojice, původní seznam nemění. Zpracuje pouze události s `root_cause` **přesně** Nezjistena; chybějící klíč, None nebo již vybraná kategorie není toutéž hodnotou.

V intervalu **[začátek−4h, začátek−2h] včetně** porovná všechny časově seřazené dvojice, jejichž odstup je nejvýše 60 minut. Najde největší rozdíl pozdější minus dřívější hodnota, s počátečním maximem 0. Je to rozdíl dvou bodů v libovolně kratším úseku, nikoli směrnice přesně za hodinu nebo časově vážená detekce celého jídla.

| Raw maximum | Výsledek |
|---|---|
| ≤2,0 mmol/L | CGM větev kategorii nevybere, pokračuje dávkovou alternativou |
| >2,0 až 3,0 včetně | Raw tail souvislost s m241_confidence=stredni |
| >3,0 | Stejná raw kategorie s vysoka |

Rozhodnutí používá raw rozdíl a teprve pak `m241_cgm_rise` zaokrouhlí na jednu desetinu. Vzestup 2,01 proto může kategorii splnit a v datech být vytištěný jako 2,0. Přesně 2,0 naopak CGM větev nesplní. Úspěšná větev už SQL alternativu nezkouší.

Není zde další minimum počtu bodů nad potřebný pár, kontinuita, pokrytí, baseline, validace skutečného jídla ani vlastní filtr kvality. Výpočet dostává řadu od okolí; samotné řazení není výběr správného senzoru či deduplikace. Názvy „vysoká/střední“ nepocházejí z vypočtené pravděpodobnosti nebo kalibračního modelu.

### Dávková alternativa a její odlišnosti

Bez CGM nálezu query hledá nesmazané neprostřikové dávky účtu v **[začátek−3h, začátek−1h]**, oba kraje včetně. Používá však **přesný typ rapid**, na rozdíl od primární sedmipoložkové množiny RAPID_TYPES. Tento rozdíl je doložen v původním SQL kontraktu; nové ověření neprovádělo skutečnou databázovou filtraci ani se nenormalizovaly uložené typy.

Query má **limit 5 bez ORDER BY**. Nevypovídá tedy „pět nejbližších“ nebo „pět nejstarších“ a neprohlédne zaručeně všechny možné kandidáty. Pro vrácené dávky postupně dotazuje počet nesmazaných jídel účtu v ±90 minutách včetně; první nulový počet vybere střední korekční souvislost. Žádné množstevní minimum dávky se tu nezkoumá.

To je **časová absence jídla**, nikoli kontrola `meal_event_id` jako u [phantom detektoru](report-phantom-jidla.md). Časově blízké jídlo i po dávce může podmínku zablokovat. Návrat count None se kompatibilně stane 0, což je kontrakt této větve, nikoli běžný výsledek skutečného SQL count.

Záložní funkce mění root_cause a m241_confidence, při CGM větvi i m241_cgm_rise. Pokud opakovaný přímý přepočet nic nenajde, stará m241 metadata sama nevymaže. To je mez přímého kontraktu; běžný builder nejprve vytváří nové epizody, takže z toho nelze vyhlásit skutečně zastaralý pacientský report.

## Ověření, historie a limity výkladu

Prošlo 77 nových společných syntetických kontrol původních dvou async funkcí, jejich `_isf_ev` a řadicí lambda. Využily původní již dokumentované časové helpery, původní dynamický CGM filtr a originální RAPID_TYPES; tyto závislosti a staré případy se znovu nepočítají. Vykonal se i původní úzký textový detail s přiznaným čárkovým formátovačem.

Dotazy se skutečně sestavily a kompilovaly pro PostgreSQL. Odpovědi byly výslovné paměťové řádky a skaláry, **žádná query se neprováděla**. Tento výsledek odděluje důkaz paměťové priority od neprovedeného důkazu skutečných DB filtrů, typů, výkonu, transakční izolace a celého reportového průchodu.

Původní historie potvrzuje pozdější hlavní IOB a odstranění záložního ISF; staré klinické a kauzální komentáře nejsou samy platným výkladem aktuální šablony. Parametry a kategorie zde doložily software, nikoli pravděpodobnost příčiny, odborné převzetí nebo použitelnost celé heuristiky pro konkrétní populaci. Nový nález není vyhlašovaný z pouhého přímého neplatného kontraktu.

Neběžely aplikace/config/skutečné modely/DB/API, skutečné účty/data/integrace/síť, celý report/HTML/PDF, browser/telefon, cache/souběh/nasazení nebo klinické převzetí. Bez změn aplikace. [Důkaz a rozsah](../vyvoj/overeni-dokumentace.md#overeni-report-hypo-souvislosti-20261023).
