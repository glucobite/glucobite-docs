# Reference záchranných sacharidů v reportu

[Reference](../README.md) · [Modulový kontext a čtyři výpočtové karty](../../technika/report-rescue.md) · [Doména záchranných sacharidů](../../medicina/zachranne-sacharidy.md)

Šest definic: samostatný souhrn, jeho časové řazení, mutující párování, dva množstevní pomocníci a průzkumný scatter/regrese. Gramy, počet kusů, původ a příslušné jmenovatele jsou samostatné informace.

## Modul `backend/routers/export_report.py`

<a id="symbol-f1643edb906c6a91"></a>
### `_build_rescue_section`

**ID:** `SYMBOL-f1643edb906c6a91` · **Umístění:** `backend/routers/export_report.py:5469`

```python
_build_rescue_section(db, user_id: int, period_from: datetime, period_to: datetime, cgm_rows: list) -> dict
```

Vytvoří samostatný souhrn zaznamenaných záchranných sacharidů za období. Rozlišuje množství v kusech, gramáž, její původ a dostupnost okolního CGM.

**Vstupy, výsledek, účinky a meze:** Async vstupy jsou db, user_id, period_from, period_to a již vybrané cgm_rows. Query vybírá účet, nesmazané rescue a oba časové kraje včetně; bez událostí vrátí jen count=0 bez druhé query. Jídla načítá s oboustranným dvouhodinovým bufferem a nesmazaností. Předané CGM seřadí, sama nepřidává kvalitativní či zdrojový filtr.

CGM před je poslední bod nejvýše v čase události a nejvýše 20 minut starý, včetně obou hranic. After_meal_2h ve skutečnosti znamená libovolné jídlo v ±2 hodinách včetně, tedy i jídlo následující. Rebound vyžaduje alespoň jeden bod v (rescue,rescue+2h] a maximum striktně nad pevným 10 mmol/L. Bez postdat je None; podíl se dělí jen počtem událostí s postdaty. Není to potvrzená epizoda ani podíl času.

Stored carbs_grams má přednost včetně známé nuly a zaokrouhlí se na jednu desetinu. Jen carbs_source=declared není odhad; catalog, estimated i None jsou označené jako odhad. Bez uložených gramů převádí libovolné známé amount faktorem 5, bez kontroly popisku jednotky. To je širší fallback než doménová služba a párování, FIND-D3-664. Bez obou množství jsou gramy None. Součet a průměr gramů používají již jednotlivě zaokrouhlené hodnoty a počet událostí se známými gramy; total_units je samostatný historický údaj, nikoli společná gramová jednotka.

Výstup obsahuje počty, jednotkové/gramové souhrny, počty odhadů, typy sacharidů, místní části dne 00–06/06–12/12–18/18–24, rebound a seznam událostí s poznámkou. Neznámá gramáž má příznak odhadu, ale do n_estimated se započítávají jen známé odhadnuté gramáže. Deklarované znamená uživatelem potvrzené, nikoli laboratorně změřené. Funkce nic neukládá ani nemutuje předané události a nemá cache. Query, chybějící standardní atributy a neporovnatelné časy mohou vyvolat chybu. Nové atributy gramů/původu/typu čte tolerantně přes getattr.

**Souvislosti:** [Čtyři karty a aktuální meze](../../technika/report-rescue.md), [zotavení a epizody](../../technika/report-epizody-zotaveni-frekvence.md), [záchranné sacharidy](../../medicina/zachranne-sacharidy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-rescue-20261023).

<a id="symbol-9916e428f47de97a"></a>
### `_build_rescue_section.lambda#1`

**ID:** `SYMBOL-9916e428f47de97a` · **Umístění:** `backend/routers/export_report.py:5516`

```python
lambda c
```

Vybere timestamp CGM jako klíč pro přípravu časového lookup souhrnu rescue.

**Vstupy, výsledek, účinky a meze:** Vstup c je CGM objekt, návrat c.timestamp. Sorted vytváří nový seznam, vstup nemění. Callback sám časy nepřevádí a nepřidává filtr kvality. Chybějící timestamp vyvolá AttributeError; neporovnatelné typy či naive/aware kombinace mohou zneplatnit řazení. Nemá IO, stav ani vlastní validaci.

**Souvislosti:** [Čtyři karty a aktuální meze](../../technika/report-rescue.md), [zotavení a epizody](../../technika/report-epizody-zotaveni-frekvence.md), [záchranné sacharidy](../../medicina/zachranne-sacharidy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-rescue-20261023).

<a id="symbol-8e137db12ac4e1bd"></a>
### `_enrich_hypo_with_rescue`

**ID:** `SYMBOL-8e137db12ac4e1bd` · **Umístění:** `backend/routers/export_report.py:5632`

```python
_enrich_hypo_with_rescue(hypo_events: list, db, user_id: int, period_from: datetime, period_to: datetime) -> dict
```

Přiřadí každé hypo epizodě jeden blízký rescue záznam a doplní ji o množství a časový rozdíl. Záměrně mění dodané slovníky na místě.

**Vstupy, výsledek, účinky a meze:** Async vstupy hypo_events, db, účet a časové hranice. Rescue query vybírá nesmazané řádky účtu od period_from−3h do period_to+1h včetně, seřazené časem. Tento horní buffer není celé +3h používané v samotném párování. Pro každou epizodu prochází všechny načtené rescue v ±3h včetně. Rozdíl nejprve zaokrouhlí na celé minuty a teprve podle jeho absolutní hodnoty vybere nejbližší; shoda ponechá první řádek. Dřívější vzdálenější záznam tedy může při stejném zaokrouhlení předběhnout skutečně bližší pozdější.

Stejný rescue může patřit více epizodám. Paired_with_hypo je počet různých použitých rescue ID, nikoli počet spárovaných epizod. Ke každé spárované epizodě přidá has_rescue, delta, text množství, raw amount, jednotku, gramy, typ a poznámku. _rescue_grams použije uložené gramy, jinak pouze kostky/lzicky×5. _rescue_amount_str formátuje počet na jednu významovou číslici, takže například 1,5→2; aktuální hypo tabulka tento popisek převezme, FIND-D3-663.

Souhrnné doby zotavení používají aktuální zotaveni_min B206 pro epizody s/bez přiřazení, známá nula se zahrne a None vynechá. Nejbližší záznam v ±3h není důkaz léčby během epizody ani příčiny zotavení. Nespárovaná epizoda dostane většinu rescue polí None a has_rescue=False; staré rescue_amount_raw a rescue_unit_type se však při opakovaném použití slovníku nemažou. Efektivita je dál přes has_rescue nevyužije. Návrat jsou jen statistiky, rozšířené epizody zůstávají v původním seznamu. Žádný DB zápis/cache/commit, chyby ISO, typů a query se šíří.

**Souvislosti:** [Čtyři karty a aktuální meze](../../technika/report-rescue.md), [zotavení a epizody](../../technika/report-epizody-zotaveni-frekvence.md), [záchranné sacharidy](../../medicina/zachranne-sacharidy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-rescue-20261023).

<a id="symbol-1a21495e61210a09"></a>
### `_enrich_hypo_with_rescue._rescue_amount_str`

**ID:** `SYMBOL-1a21495e61210a09` · **Umístění:** `backend/routers/export_report.py:5650`

```python
_rescue_amount_str(ev) -> str | None
```

Složí kompatibilní text počtu a popisku jednotky pro hypo tabulku. Tento text není přesný číselný nosič původního množství.

**Vstupy, výsledek, účinky a meze:** Vstup ev má amount a unit_type, oba mohou být None. Bez obou vrátí None; jinak spojí dostupné části. Amount formátuje float přes :.1g, tedy jednu významovou číslici, nikoli jedno desetinné místo: 1,5→2, 12,3→1e+01. Unit_type připojí bez změny; HTML escapování provádí až čtenář. Raw amount rodič zachová odděleně. Bez IO a mutace; nevhodný amount může vyvolat chybu float konverze. Ztráta přesnosti popisku je FIND-D3-663.

**Souvislosti:** [Čtyři karty a aktuální meze](../../technika/report-rescue.md), [zotavení a epizody](../../technika/report-epizody-zotaveni-frekvence.md), [záchranné sacharidy](../../medicina/zachranne-sacharidy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-rescue-20261023).

<a id="symbol-80cf3037b25eed3b"></a>
### `_enrich_hypo_with_rescue._rescue_grams`

**ID:** `SYMBOL-80cf3037b25eed3b` · **Umístění:** `backend/routers/export_report.py:5660`

```python
_rescue_grams(ev) -> float | None
```

Získá gramáž přiřazeného rescue se zpětnou kompatibilitou známých pseudojednotek.

**Vstupy, výsledek, účinky a meze:** Vstup ev: nejprve getattr carbs_grams, včetně známé nuly, vrátí zaokrouhlené na jednu desetinu. Pokud chybí, známé amount násobí 5 jen pro přesné unit_type kostky nebo lzicky. Jinak vrací None. Původ declared/catalog/estimated se tady nezkoumá ani nepřenáší; gramy nemusí být uživatelsky potvrzené. Stejný výsledek pro fallback dává původní doménový legacy_grams; nezávislý reportový souhrn používá širší převod libovolného amount, FIND-D3-664. Nemá IO či vedlejší účinky, typové chyby se šíří.

**Souvislosti:** [Čtyři karty a aktuální meze](../../technika/report-rescue.md), [zotavení a epizody](../../technika/report-epizody-zotaveni-frekvence.md), [záchranné sacharidy](../../medicina/zachranne-sacharidy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-rescue-20261023).

<a id="symbol-0de77c3f746c175d"></a>
### `_compute_rescue_efficacy`

**ID:** `SYMBOL-0de77c3f746c175d` · **Umístění:** `backend/routers/export_report.py:5727`

```python
_compute_rescue_efficacy(hypo_events: list) -> dict
```

Vytvoří průzkumné body množství a doby zotavení po přiřazeném rescue, přímku a skupinové průměry. Nehledá optimální množství ani neprokazuje účinnost léčby.

**Vstupy, výsledek, účinky a meze:** Vstup je seznam obohacených hypo slovníků. Vyžaduje has_rescue a známé raw amount, delta i aktuální zotaveni_min. Kontrola amount nastává před volbou gramové osy: platný záznam jen s gramy a amount=None vypadne, FIND-D3-662. Přijme delta 0–60 minut včetně; z párování už přichází zaokrouhlená na minutu. Y je zotaveni_min−delta, pouze kladná hodnota; nulu či zápornou vynechá a přičte excluded_after_recovery. Pak y zaokrouhlí na celé minuty, amount na dvě místa a gramy na jednu.

Gramovou osu použije jen pokud všechny ponechané body mají známé gramy; jinak všechny přepne na raw amount a x_unit=j. Druhy jednotek se přitom mohou lišit. Známé g=0 je hodnota; gramová osa neprokazuje declared původ, který sem nebyl přenesen. Méně než tři body vrátí has_sufficient_data=False, body a neznámou regresi. Při třech body značí dostatek jen počet, i při konstantním x. Slope je cov/var_x na dvě místa, při nulovém rozptylu 0; intercept je mean_y−zaokrouhlený_slope×mean_x na jedno místo.

Bucket průměry jsou z již zaokrouhlených minut a zaokrouhlí se na celé: g intervaly <5,[5,10),[10,20],>20; j intervaly pod 0,5; od 0,5 včetně do 1 bez pravého kraje; od 1 do 2 včetně; nad 2. Optimum se nepočítá a optimal_* zůstávají None; menší větev ani neobsahuje optimal_grams. Výstup nese body, počty, osu, meze x/y, regresi, buckety, vyřazené po zotavení a recovery_basis. Počet bodů znamená ponechané obohacené epizody; helper neověřuje nezávislost bodů ani nevyřazuje duplicitní ID léčby. Funkce vstup nemění, nemá IO/cache a nevaliduje populační či kauzální význam; chybné numerické typy se šíří.

**Souvislosti:** [Čtyři karty a aktuální meze](../../technika/report-rescue.md), [zotavení a epizody](../../technika/report-epizody-zotaveni-frekvence.md), [záchranné sacharidy](../../medicina/zachranne-sacharidy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-rescue-20261023).

