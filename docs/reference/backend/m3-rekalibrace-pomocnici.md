# Reference pomocníků diagnostiky rekalibrace M3

Tato reference popisuje osm dříve přijatých diagnostických pomocníků a samostatně šest doplněných jednotek orchestrace a výstupů v `backend/scripts/m3_hypo_recalibration.py`. **Pokrytí zde znamená podíl pozorování uvnitř intervalu, nikoli časové pokrytí CGM.** Původní přezkum osmi helperů z 5. listopadu 2026 zůstává zachován; doplnění šesti jednotek bylo ručně čteno 6. listopadu 2026 ve zdroji s SHA-256 `b9a4b1271afdf5de85f51d640fea92f68cbf9a777b7bc61cf0f72de817ec2203`. Žádná data, modely ani helpery se pro dokumentaci nespouštěly.

[Souvislý tok a technické pravidlo](../../technika/m3-rekalibrace-pomocnici.md) propojuje vstupy, jmenovatele a výběr varianty. [Servisní kalibrace](model-a-kalibrace.md) je samostatná přijatá implementace; tento text ji znovu neposuzuje. Přijaté [ladění generalizace](m3-ladeni-generalizace.md) některé pomocníky volá, ale má vlastní volbu kandidáta.

Prvních osm karet níže ponechává svůj původní rozsah a příklady. [Samostatné doplnění šesti jednotek](#m3-rekalibrace-orchestrace-vystupy) zahrnuje `run`, `_fmt`, `_markdown`, `_svg`, vnořenou `_svg.xy` a `main`. Popisuje jejich vstupy, výstupy, větve, chyby a návaznosti. Pevné textové šablony nejsou nově doloženými výsledky studie; podrobnosti jsou oddělené od klinické platnosti a od skutečného provedení programu.

## Společné datové pojmy

- `fixed` a `adaptive` označují dvě vstupní sady mezí; helper je sám nekalibruje.
- `overall` zahrnuje každou předanou predikci, `rapid_change` vybraný sklon a `hypo_observed` vybrané pozorování. Tyto množiny se překrývají.
- Nominální hodnoty `0.50`, `0.80`, `0.90` jsou float klíče akumulátoru; po finalizaci jim odpovídají textové klíče `50pct`, `80pct`, `90pct`.
- Typové anotace popisují očekávání. Samy nevalidují mapy, konečnost čísel, účet, čas ani vstupní jednotky.

<a id="symbol-24c162b856cc0c61"></a>

## `_ids_sha256`

**Identita:** `SYMBOL-24c162b856cc0c61`; zdrojové řádky 54–59.

```python
def _ids_sha256(values: Sequence[str]) -> str:
```

| Parametr | Deklarovaný typ | Výchozí hodnota a význam |
|---|---|---|
| `values` | `Sequence[str]` | Povinný parametr. Seznam textových identifikátorů, nikoli ověřené účty nebo anonymizovaná data. |

**Účel:** Vytvoří opakovatelný otisk seřazených textových položek pro výzkumné metadatové soubory.

**Vstupy:** `values: Sequence[str]` — Seznam textových identifikátorů, nikoli ověřené účty nebo anonymizovaná data.

**Výstup:** `str` s prefixem `sha256:` a hexadecimálním výsledkem `digest.hexdigest()`. Typová anotace neověřuje obsah vstupů.

**Postup a větve:** Seřadí vstup přes `sorted(values)`. Každou položku kóduje do UTF-8, přidá její bajty a jeden LF do nového SHA-256 stavu. Duplicity neodstraňuje a Unicode nenormalizuje; pořadí vstupní posloupnosti tedy nehraje roli, opakování položek ano.

**Vedlejší účinky:** Vytvoří místní hashovací stav a seřazený seznam. Vstup nemění, nic nečte ze souboru ani nezapisuje.

**Chyby a meze:** Nemá vlastní catch, limit délky ani validaci identifikátorů. Neřetězcové či vzájemně neporovnatelné hodnoty a neplatné kódování mohou selhat. LF uvnitř hodnot není escapován: odlišné rozdělení položek může vytvořit stejné spojení bajtů. Otisk není sám o sobě anonymizace nebo kontrola vlastníka.

**Volající a souvislosti:** Omezená doložená místa volání: vlastní `run` na 300/303/306 a `m3_hypo_generalization_tune.run` na 291/294/297. Jejich výběr dat se touto kartou znovu nepřejímá.

**Čas a životní cyklus:** Synchronní bez I/O, cache, sdíleného stavu nebo časového deadline. Prázdný vstup je otisk prázdného bajtového proudu, nikoli chybějící výsledek.

**Ruční příklad M3-RECAL-H01 — NOT_EXECUTED:** Symbolická posloupnost dvou textových položek v obráceném pořadí má stejný seřazený bajtový proud. Přidaná duplicitní položka se započítá znovu; konkrétní hash nebyl vypočítán.

<a id="symbol-7e1c3a1ff2cf0129"></a>

## `_subject_for`

**Identita:** `SYMBOL-7e1c3a1ff2cf0129`; zdrojové řádky 62–63.

```python
def _subject_for(sample_set: PublicSampleSet, sample_id: str) -> str:
```

| Parametr | Deklarovaný typ | Výchozí hodnota a význam |
|---|---|---|
| `sample_set` | `PublicSampleSet` | Povinný parametr. Objekt poskytující mapu context_by_sample. |
| `sample_id` | `str` | Povinný parametr. Klíč položky v této mapě. |

**Účel:** Vrátí položku, kterou výzkumná mapa kontextu eviduje na pozici subjektu.

**Vstupy:** `sample_set: PublicSampleSet` — Objekt poskytující mapu context_by_sample. `sample_id: str` — Klíč položky v této mapě.

**Výstup:** Anotovaný `str`, doslova hodnota `sample_set.context_by_sample[sample_id][1]`; vlastní runtime kontrola typu není.

**Postup a větve:** Provede přímý lookup klíče a index 1 v nalezené hodnotě. Nehledá podle prefixu identifikátoru, účtu, časové značky ani dalšího úložiště.

**Vedlejší účinky:** Pouze čte předanou mapu. Neprovádí DB dotaz, načtení dat ani změnu účtu.

**Chyby a meze:** Chybějící klíč, neúplný kontext nebo neočekávaný typ se propaguje jako příslušná chyba lookupu/indexu. Není fallback na prázdný subjekt ani důkaz aktuálního vlastníka.

**Volající a souvislosti:** Vlastní `run` na 221/226/246; přijatý Tune používá helper při tvorbě map a výběru na 143/194/199/222. Přijatý `PublicSampleSet` je pouze typový a hashově převzatý kontext.

**Čas a životní cyklus:** Synchronní čtení současného obsahu objektu bez kopie, zámku nebo potvrzení konzistence s jinými mapami.

**Ruční příklad M3-RECAL-H02 — NOT_EXECUTED:** U symbolického klíče, který v mapě chybí, zdroj nemá náhradní větev. Příklad neotevřel žádnou skutečnou mapu subjektů.

<a id="symbol-e872604be7277d7e"></a>

## `_coverage_error`

**Identita:** `SYMBOL-e872604be7277d7e`; zdrojové řádky 66–75.

```python
def _coverage_error(summary: Mapping) -> tuple[float, float]:
```

| Parametr | Deklarovaný typ | Výchozí hodnota a význam |
|---|---|---|
| `summary` | `Mapping` | Povinný parametr. Souhrn s každou zónou a buňkami 50pct, 80pct a 90pct. |

**Účel:** Shrne absolutní odchylky dosaženého pokrytí od nominálních procent pro porovnání kandidátů.

**Vstupy:** `summary: Mapping` — Souhrn s každou zónou a buňkami 50pct, 80pct a 90pct.

**Výstup:** Anotovaný `tuple[float, float]`: největší a celková absolutní odchylka v procentních bodech. Zdroj čísla výslovně nepřevádí na float.

**Postup a větve:** Projde `ZONES` a `NOMINAL_COVERAGES`. Klíč buňky sestaví jako `f"{int(nominal * 100)}pct"`. Pokud `empirical_coverage_pct` není None, přidá absolutní rozdíl proti `nominal_coverage_pct`; nakonec vrátí `max(errors), sum(errors)`. Nulu zahrnuje, None vynechá.

**Vedlejší účinky:** Vytváří jen místní seznam chyb. Souhrn nemění a neprovádí kalibraci ani nové predikce.

**Chyby a meze:** Při samých None zůstane seznam prázdný a `max` vyhodí chybu. Chybějící klíče, nečíselné či neporovnatelné hodnoty se nekorigují. Není kontrola konečnosti a nepočítá se vážený průměr ani podíl počtu vzorků.

**Volající a souvislosti:** Vlastní `_choose_method` a vymezená místa volání `run` na 322/325; Tune používá helper na 329/332. Souhrny do něj přicházejí již zaokrouhlené.

**Čas a životní cyklus:** Synchronní jednorázová agregace devíti očekávaných buněk; žádný stav, časové okno nebo měření klinické účinnosti.

**Ruční příklad M3-RECAL-H03 — NOT_EXECUTED:** Pokud mají všechny existující buňky empirickou hodnotu None, není maximum definované. Empirická nula se naopak zpracuje jako skutečná hodnota, nikoli jako chybějící údaj.

<a id="symbol-f770fbeaa256b733"></a>

## `_empty_coverage_accumulator`

**Identita:** `SYMBOL-f770fbeaa256b733`; zdrojové řádky 78–88.

```python
def _empty_coverage_accumulator() -> dict:
```

Funkce nemá formální parametry.

**Účel:** Připraví oddělené čítače pro pozdější diagnostické sčítání intervalů.

**Vstupy:** Bez formálních parametrů.

**Výstup:** Nový `dict` rozdělený podle druhu mezí, zóny a nominálního pokrytí; listové položky jsou `count=0`, `covered=0`, `width_sum=0.0`.

**Postup a větve:** Vnořené comprehensions vytvoří pro `fixed` i `adaptive`, všechny tři zóny a nominální klíče 0.50, 0.80 a 0.90 vlastní slovníky. Stejné listové slovníky nejsou záměrně sdíleným aliasem.

**Vedlejší účinky:** Jen alokuje novou měnitelnou strukturu. Nemění modulové konstanty, nenačítá soubory a nic nespouští na pozadí.

**Chyby a meze:** Číselné klíče nominálu nejsou textové klíče 50pct/80pct/90pct; převod dělá až finalizace. Helper nemá vlastní catch ani validaci pozdějších změn struktury.

**Volající a souvislosti:** Vlastní `run` na 204; Tune na 154/175/239. Následně předávají strukturu do `_accumulate_coverage`.

**Čas a životní cyklus:** Každé volání vytváří nový strom. Životnost a sdílení mezi foldy určují volající, nikoli tento helper.

**Ruční příklad M3-RECAL-H04 — NOT_EXECUTED:** Dvě hypotetická volání mají samostatné měnitelné stromy. Změna čítače jednoho nemá být změnou druhého; žádné instance pro tento příklad nevznikly.

<a id="symbol-c7edfd5a3dcc47dd"></a>

## `_accumulate_coverage`

**Identita:** `SYMBOL-c7edfd5a3dcc47dd`; zdrojové řádky 91–115.

```python
def _accumulate_coverage(accumulator: dict, predictions: Sequence) -> None:
```

| Parametr | Deklarovaný typ | Výchozí hodnota a význam |
|---|---|---|
| `accumulator` | `dict` | Povinný parametr. Měnitelný strom připravený pro fixed/adaptive, zóny a nominální klíče. |
| `predictions` | `Sequence` | Povinný parametr. Posloupnost objektů s sample, fixed_bounds a adaptive_bounds; konkrétní prvek není v podpisu anotován. |

**Účel:** Přičte počty zásahů a šířky predikčních intervalů do diagnostické akumulace.

**Vstupy:** `accumulator: dict` — Měnitelný strom připravený pro fixed/adaptive, zóny a nominální klíče. `predictions: Sequence` — Posloupnost objektů s sample, fixed_bounds a adaptive_bounds; konkrétní prvek není v podpisu anotován.

**Výstup:** `None`; výsledkem práce je změna předaného `accumulator` na místě.

**Postup a větve:** Každou predikci zahrne do overall. Do rapid_change ji zahrne při ne-None sklonu s absolutní hodnotou alespoň 0.10 mmol/l/min; do hypo_observed při observed pod 3.9 mmol/l. Skupiny se mohou překrývat. Pro fixed i adaptive a každou nominální úroveň přečte low/high, zvýší count, přičte 0 nebo 1 podle inkluzivního `low <= observed <= high` a přidá `high - low` do width_sum.

**Vedlejší účinky:** Přepisuje vnořené čítače a součty předaného objektu. Nemění samotné predikce a neprovádí fit, I/O ani odesílání dat.

**Chyby a meze:** Nemá validaci konečnosti, pořadí low/high, jednotek, účtu či stáří. Chybějící klíč, mez nebo nevhodný typ může přerušit dávku po již provedených změnách. Není transakce, rollback ani vlastní zámek; hodnoty NaN mohou poškodit souhrny.

**Volající a souvislosti:** Vlastní `run` na 263; Tune na 155/238/240. Samotný výběr predikcí a oddělení datasetů jsou mimo vlastní tělo helperu.

**Čas a životní cyklus:** Synchronní průchod předanou posloupností. Neodstraňuje budoucí nebo duplicitní časové vzorky a jmenovatelem je počet položek vybraných do konkrétní zóny, nikoli čas.

**Ruční příklad M3-RECAL-H05 — NOT_EXECUTED:** Při sklonu přesně 0.10 se vybere rapid_change. Observed přesně 3.9 se do hypo_observed nevybere, ale overall se stále počítá. Chybějící pozdější mez může ponechat předchozí čítače změněné.

<a id="symbol-a2842e3000405d46"></a>

## `_finalize_coverage`

**Identita:** `SYMBOL-a2842e3000405d46`; zdrojové řádky 118–139.

```python
def _finalize_coverage(accumulator: Mapping, bounds_kind: str) -> dict:
```

| Parametr | Deklarovaný typ | Výchozí hodnota a význam |
|---|---|---|
| `accumulator` | `Mapping` | Povinný parametr. Akumulované počty a width_sum. |
| `bounds_kind` | `str` | Povinný parametr. Klíč fixed nebo adaptive; zdroj nevynucuje enum. |

**Účel:** Převede čítače jedné větve mezí na nový čitelný diagnostický souhrn.

**Vstupy:** `accumulator: Mapping` — Akumulované počty a width_sum. `bounds_kind: str` — Klíč fixed nebo adaptive; zdroj nevynucuje enum.

**Výstup:** Nový `dict` po zónách a textových buňkách 50pct/80pct/90pct, s nominálním procentem, sample_count, empirickým procentem a průměrnou šířkou.

**Postup a větve:** Nominální procento zaokrouhlí na jedno desetinné místo. Je-li count truthy, uloží `100 * covered / count` zaokrouhlené na tři místa a `width_sum / count` na čtyři. Při falsy count uloží u obou metrik None; samotný sample_count zachová. Klíč buňky je `f"{int(nominal * 100)}pct"`.

**Vedlejší účinky:** Pouze vytváří nový souhrn. Původní čítače neresetuje a nemění.

**Chyby a meze:** Nula počtu není nulové empirické pokrytí. Není kontrola kladnosti nebo typu count, takže záporná truthy hodnota se dělí stejně. Chybějící větev či buňka a nečíselné hodnoty se propagují bez catch. Žádná kontrola konečnosti.

**Volající a souvislosti:** Vlastní `run` na 314/315; Tune na 157/241/244/307/308. Výsledek spotřebují `_coverage_error`, `_gate` a následná volba kandidáta.

**Čas a životní cyklus:** Synchronní bez uloženého stavu. Při souběžné změně vstupní mapy nevytváří atomický snapshot.

**Ruční příklad M3-RECAL-H06 — NOT_EXECUTED:** Prázdný čítač zachová sample_count 0 a obě metriky None. Při kladném count a covered 0 vzniká skutečné nulové procento, nikoli None.

<a id="symbol-8aff22b624b17fea"></a>

## `_gate`

**Identita:** `SYMBOL-8aff22b624b17fea`; zdrojové řádky 142–168.

```python
def _gate(summary: Mapping) -> dict:
```

| Parametr | Deklarovaný typ | Výchozí hodnota a význam |
|---|---|---|
| `summary` | `Mapping` | Povinný parametr. Diagnostický souhrn s empirickými procenty ve všech očekávaných buňkách. |

**Účel:** Vyhodnotí vlastní projektová toleranční pásma diagnostického pokrytí.

**Vstupy:** `summary: Mapping` — Diagnostický souhrn s empirickými procenty ve všech očekávaných buňkách.

**Výstup:** `dict` se třemi booleany, mapou empirických hodnot 80pct a třemi číselnými tolerančními pásmy.

**Postup a větve:** Primární flag vyžaduje ve všech zónách ne-None empirické pokrytí 80pct mezi 75 a 85 procenty včetně. Dva oddělené sekundární flagy vyžadují u 50pct 40–60 a u 90pct 85–95 včetně. Vrátí též hodnoty 80pct po zónách a hranice všech pásů. Čte již zaokrouhlený souhrn; sám nic nepřepočítává ze vzorků.

**Vedlejší účinky:** Jen sestaví nový slovník. Nefituje model, nemění vstup a neotevírá holdout ani jiné data.

**Chyby a meze:** None v existující buňce znamená nesplnění příslušného flagu. Chybějící klíč však není None a může vyhodit chybu. Není korekce typů, konečnosti nebo vazby na počty vzorků. Jde o výzkumné procentní tolerance, nikoli klinicky schválené glykemické cíle.

**Volající a souvislosti:** Vlastní `run` na 319 a Tune na 321. `_choose_method` používá jen primary_80pct_passed, zatímco další caller může sekundární flagy posoudit zvlášť.

**Čas a životní cyklus:** Synchronní bez časového nebo souběžného řízení. True není výsledek klinické studie, doklad nasazení ani obecné schválení modelu.

**Ruční příklad M3-RECAL-H07 — NOT_EXECUTED:** Hodnoty 80pct přesně na 75 ve všech třech zónách vyhovují primárnímu flagu. None v existující 50pct buňce může současně zneplatnit sekundární flag; chybějící klíč by místo toho mohl selhat.

<a id="symbol-d9ed930bdc5b6e8a"></a>

## `_choose_method`

**Identita:** `SYMBOL-d9ed930bdc5b6e8a`; zdrojové řádky 171–188.

```python
def _choose_method(candidate_results: Mapping[str, Mapping]) -> str:
```

| Parametr | Deklarovaný typ | Výchozí hodnota a význam |
|---|---|---|
| `candidate_results` | `Mapping[str, Mapping]` | Povinný parametr. Výsledky pro všech šest jmen METHODS, s adaptive_coverage a gate. |

**Účel:** Vybere jediné jméno výzkumné varianty podle přesného lexikografického pořadí hodnotících složek.

**Vstupy:** `candidate_results: Mapping[str, Mapping]` — Výsledky pro všech šest jmen METHODS, s adaptive_coverage a gate.

**Výstup:** `str`: poslední složka nejmenší sestavené pětice, tedy název varianty.

**Postup a větve:** Pro každou ze šesti METHODS sestaví pětici: 0 při truthy primary_80pct_passed, jinak 1; největší absolutní odchylka adaptive coverage; součet těchto odchylek; overall/80pct průměrná šířka, nebo kladné nekonečno při None; název metody. `min(rows)[-1]` vrátí vítězný název. Sekundární 50pct/90pct flagy nejsou součástí této volby. Při shodě prvních čtyř složek rozhoduje lexikograficky název, nikoli pořadí METHODS.

**Vedlejší účinky:** Vytvoří místní seznam hodnocení, nefitují se modely ani neupravují kandidátní výsledky. Nezapisuje vítěze do souboru.

**Chyby a meze:** Chybějící kandidát, buňka nebo gate se neopravuje. `_coverage_error` může selhat pro samé None; chybné či nekonečné/NaN hodnoty nejsou normalizovány. Fallback infinity se použije jen pro šířku None. Kritérium není vážený součet ani klinická validace.

**Volající a souvislosti:** Přímo vlastní `run` na 329. Tune má svou jinou `_selection_key` a tento helper přímo nevolá; podobný název nebo sdílené podklady z něj nedělají stejný algoritmus.

**Čas a životní cyklus:** Synchronní volba nad právě předanými výsledky bez zámku, transakce nebo vlastní generace. Existence vybraného jména neznamená úspěch navazujícího finálního fitu.

**Ruční příklad M3-RECAL-H08 — NOT_EXECUTED:** Při shodě prvních čtyř složek se ručně očekává lexikograficky nejmenší jméno. Samotné false sekundárního flagu50/90 kandidáta v této funkci nevyřazuje.

<a id="m3-rekalibrace-orchestrace-vystupy"></a>
## Orchestrace a výstupy: šest doplněných jednotek

Tato část vysvětluje, jak výzkumný skript propojuje přípravu dat, porovnání metod a vytvoření výstupních souborů. Základem je samostatné čtení šesti jednotek z 6. listopadu 2026. Dříve popsaných osm pomocníků má vlastní rozsah a důkazy. **Zde nebyl spuštěn model, načten dataset ani vytvořen skutečný výzkumný report.** Příklady níže jsou ruční úvahy označené `NOT_EXECUTED`.

Subjekt znamená člověka zastoupeného ve výzkumných datech. Fold je jedno opakování rozdělení vývojových dat; jedna část slouží k učení, druhá ke kalibraci intervalů a další k jejich posouzení. Holdout je předem odložená část, kterou tento postup nesmí použít k výběru metody. Označení OOF zde znamená shromážděné validační předpovědi z jednotlivých foldů. Tento popis rolí sám neověřuje skutečnou nezávislost dat ani klinickou správnost výsledku. Anotace typů rovněž nevynucují validaci za běhu.

<a id="symbol-a85f9f673a2aa629"></a>
### `run`

Řídí vývojové porovnání šesti způsobů úpravy predikčních intervalů a vrací report spolu s manifestem původu. Manifest zachycuje použité rozdělení, identifikátory a kontrolní otisky.

```python
def run(data_root: Path) -> tuple[dict, dict]:
```

**Vstup a výstup.** Povinný `data_root: Path` je kořen vstupních dat. Funkce z něj odvodí pevné relativní cesty pro AZT1D a předá je načítací službě. Výchozí hodnotu parametru nemá. Vrací dvojici slovníků `(report, recalibration_manifest)`; sama nezapisuje výsledné soubory a nevrací artefakt určený k nasazení modelu.

**Postup a vazby.** Načtení, přípravu vzorků a rozdělení dat deleguje navazujícím službám. V každém foldu oddělí subjekty pro učení a kalibraci, validační vzorky převezme ze samostatného seznamu. Ještě před učením kontroluje tři druhy překryvu: použití odložených vzorků, překryv učicích a kalibračních subjektů a překryv validačních subjektů s oběma předchozími skupinami.

Z učicí části získá kvantilové modely a předpovědi pro kalibrační a validační část. Pro každou hodnotu v `METHODS` vytvoří kalibrační profil, aplikuje jej na validaci s `adaptive=True` a shromažďuje pokrytí i počty porušení vnoření intervalů. Výběr kandidáta předává dříve popsanému `_choose_method`. Potom sestaví finální profil ze všech shromážděných syrových validačních předpovědí OOF. **Interní hodnocení však stále vychází z kandidátů v jednotlivých foldech; nejde o nezávislý test tohoto finálního profilu na odložených datech.**

Interní `PASS` vyžaduje všechny tři příznaky brány a nulové počty křížení kvantilů a porušení vnoření intervalů. Celkové hodnocení zůstává pevně `NO_GO_PENDING_REAL_EXTERNAL`; tím se nepovoluje externí validace, další vývojové etapy, použití v aplikaci ani nasazení. Obsah manifestu před vložením jeho vlastního hashového pole převede na seřazený kompaktní JSON, vypočte jeho SHA-256 a otisk vloží i do reportu.

**Chyby a účinky.** Zjištěný překryv vyvolá `AssertionError`. Chyby klíčů, typů, načítání, modelování a navazujících služeb mohou projít ven; obecný záchyt nebo opakování zde není. Případný skutečný běh by četl data a prováděl modelové výpočty. Pevné příznaky o osobních datech či odložených vzorcích nejsou samostatným auditem toho, co se při konkrétním běhu skutečně stalo. Také `RUN_DATE` je zdrojová konstanta `2026-07-17`, nikoli automaticky zjištěné datum běhu. Volajícím je `main`; těla modelových a matematických služeb se tímto doplněním nově neschvalují.

**Ruční příklad M3-D6-01 — NOT_EXECUTED:** Překryv použitých vzorků s odloženou množinou má vyvolat `AssertionError` před učením. Ani interní `PASS` nemění celkové `NO_GO_PENDING_REAL_EXTERNAL`.

<a id="symbol-c35ca05e86fd518a"></a>
### `_fmt`

Připravuje text hodnot pro první porovnávací tabulku v `_markdown`.

```python
def _fmt(value) -> str:
```

**Vstup a výstup.** `value` je povinný parametr bez typové anotace a výchozí hodnoty. Pouze `None` se změní na text `N/A`; pro vše ostatní se použije `str(value)`. Výsledkem je řetězec.

**Meze, chyby a vazby.** Funkce nezaokrouhluje, nekontroluje číselný rozsah ani konečnost a neošetřuje speciální znaky Markdownu. Neprovádí přímé čtení nebo zápis souboru; chyba vlastního převodu objektu na řetězec může projít ven. Náhrada `N/A` platí jen v místech, kde `_markdown` tento pomocník skutečně volá.

**Ruční příklad M3-D6-02 — NOT_EXECUTED:** `None` se má změnit na `N/A`, ale nula pokračuje do `str(value)`. Nula se zde nezaměňuje za chybějící údaj.

<a id="symbol-cb064cc3bf8de8a7"></a>
### `_markdown`

Z připraveného reportu sestaví textovou zprávu s tabulkami a otisky artefaktů.

```python
def _markdown(report: Mapping, json_sha: str, manifest_sha: str) -> str:
```

**Vstupy a výstup.** Všechny tři parametry jsou povinné, bez výchozích hodnot. `report: Mapping` musí obsahovat požadovanou vnořenou strukturu kandidátů, vybraného výsledku, bran a pokrytí jednotlivých zón. `json_sha` a `manifest_sha` jsou předané řetězce vložené do zprávy; funkce sama neověřuje jejich tvar ani odpovídající soubory. Vrací text `str` a nic sama nezapisuje.

**Postup a souvislosti.** Porovnání „před“ bere z adaptivního pokrytí kandidáta `global_symmetric`; porovnání „po“ z adaptivního pokrytí vybrané metody. Výchozí řada tedy již patří rekalibrované variantě, nikoli automaticky původním neupraveným předpovědím. První tabulka obsahuje zóny `overall`, `rapid_change` a `hypo_observed`, pokrytí intervalů 50/80/90 % a průměrnou šířku 80% intervalu. Zde se používá `_fmt`. Tabulka metod hodnoty vkládá přímo a příznaky sekundárních bran převádí na „ano/ne“; jednotná náhrada všech chybějících údajů z toho neplyne.

Zpráva kombinuje pole argumentu `report` s pevnými vysvětlujícími texty šablony a konstantou `RUN_DATE`. Pevné věty o výsledcích nebo počtu pozorování se samy nepřepočítávají podle jiného vstupu a nejsou novým doloženým závěrem tohoto přezkumu. Odkaz na obrázek používá pevný název `M3-HYPO-CALIBRATION-BEFORE-AFTER.svg`; změna cílové cesty SVG v CLI jej sama nepřepíše. Řádky spojuje znakem LF. Volajícím je `main`, který výsledek kóduje do UTF-8 před zápisy.

**Chyby a meze.** Chybějící klíče, nevhodné vnořené objekty nebo chyby převodu na text mohou přerušit sestavení. Není zde obecné ověření schématu, ošetření speciálních znaků Markdownu ani kontrola pravdivosti pevných vět. Funkce neprovádí nový modelový výpočet.

**Ruční příklad M3-D6-03 — NOT_EXECUTED:** Chybějící hodnota v první tabulce jde přes `_fmt`, zatímco tabulka metod hodnotu vkládá přímo. Nelze tedy předpokládat `N/A` ve všech buňkách.

<a id="symbol-6637cb9a0c75b8f3"></a>
### `_svg`

Sestaví obrázek tří porovnávacích panelů jako bajty SVG.

```python
def _svg(report: Mapping) -> bytes:
```

**Vstup a výstup.** Povinný `report: Mapping` nemá výchozí hodnotu. Musí obsahovat číselné empirické pokrytí pro tři zóny a nominální intervaly 50/80/90 %. Návratem jsou `bytes` v UTF-8 se závěrečným LF; funkce sama soubor nezapisuje ani obrázek nezobrazuje.

**Skládání grafu.** Stejně jako `_markdown` porovnává adaptivní `global_symmetric` s vybranou adaptivní variantou. Vytvoří plátno 990 × 390, tři panely, osy, referenční diagonálu a značky 0/50/80/100 %. Vnořená `xy` převádí procenta na souřadnice panelu. Výchozí řada je červená přerušovaná, vybraná modrá plná; body a lomené čáry zapisuje se souřadnicemi na jedno desetinné místo. Při výběru stejné metody mohou řady splývat, což samo nedokládá zlepšení.

**Chyby a vazby.** Chybějící klíč nebo `None` místo číselného pokrytí může přerušit výpočet souřadnic či formátování. Graf nemá náhradu `N/A`, obecnou kontrolu konečnosti ani ořez hodnot do rozsahu panelu. Neprovádí obecné ošetření libovolných vstupních textů pro XML. Volající `main` vyhodnocuje `_svg(report)` až po třech předchozích zápisech; chyba grafu tak může nastat po vytvoření jiných výstupů. Skutečná vizuální použitelnost zde nebyla ověřena.

**Ruční příklad M3-D6-04 — NOT_EXECUTED:** Při vybrané metodě `global_symmetric` mohou obě řady splývat. `None` pro číselné pokrytí zde nemá textovou náhradu jako v `_fmt`.

<a id="symbol-debbf8c206632ca8"></a>
### `_svg.xy`

Vnořený pomocník převádí dvě procentní hodnoty na souřadnice právě sestavovaného panelu.

```python
def xy(nominal: float, observed: float) -> tuple[float, float]:
```

**Vstupy a návrat.** Povinné `nominal: float` a `observed: float` nemají výchozí hodnoty. Oba vstupy používají procentní měřítko 0–100. Výsledkem je dvojice souřadnic podle vzorců `x0 + nominal / 100 * plot` a `y0 + (1 - observed / 100) * plot`. Proměnné `x0`, `y0` a `plot` přebírá z místního kontextu rodičovské `_svg`.

**Meze a vazby.** Nezaokrouhluje, nekontroluje typ ani rozsah a hodnoty neořezává. Formátování na jedno desetinné místo provádí až volající. Nevhodný typ může vyvolat chybu; samotná anotace neodmítá nekonečné hodnoty. Není zde přímé IO ani samostatná statistická metoda. Volajícím je pouze `_svg`, která pomocník používá pro značky os i datové body.

**Ruční příklad M3-D6-05 — NOT_EXECUTED:** Pro nominální 0 a pozorované 100 dává ruční dosazení `(x0, y0)`. Hodnoty mimo 0–100 se neoříznou. Funkce při tomto přezkumu volána nebyla.

<a id="symbol-9ffc1378b7895f98"></a>
### `main`

Propojí argumenty příkazového řádku s výpočtovou částí a následnými zápisy čtyř artefaktů.

```python
def main() -> int:
```

**Vstup.** Formální parametry ani jejich výchozí hodnoty nemá; argumenty získává přes `argparse`. Povinný `--data-root` má typ `Path`. Čtyři výstupní volby `--report-json`, `--report-md`, `--manifest` a `--calibration-svg` mají také typ `Path` a vlastní zdrojové výchozí cesty. Tyto výchozí cesty patří CLI, nikoli signatuře `main`.

**Pořadí a výstup.** Zavolá `run`, serializuje manifest, jeho artefaktový SHA-256 vloží do `report["manifest_artifact_sha256"]` a poté serializuje report. Z obou bajtových podob odvodí otisky a připraví Markdown. Zapisovací službě `verified_atomic_write` předává postupně manifest, JSON report a Markdown. Až pak vypočte SVG jako argument čtvrtého zápisu. Vytiskne JSON se zvolenou metodou, interním verdiktem a otisky obou artefaktů.

Při normálním dokončení vrací `0`, **i když je interní hodnocení `FAIL`**. Nula tedy znamená normální dokončení této řídicí funkce, nikoli úspěšnou kalibraci či klinické schválení. Samostatné spuštění modulu předává návrat do `SystemExit` přes vstupní podmínku na řádcích 655–656.

**Chyby a účinky.** Vyvolá načítání a výpočtovou část a při skutečném běhu zapisuje čtyři cíle i standardní výstup. Neobsahuje společnou transakci, vrácení všech zápisů, obecný záchyt chyb ani kontrolu, že jsou cílové cesty navzájem různé. Chyba při tvorbě SVG může přijít až po třech dřívějších zápisech. Samotný název zapisovací služby neprokazuje společnou atomickou operaci. Chybějící či chybná CLI volba může ukončit `argparse`; další chyby načítání, serializace, modelu a IO mohou projít ven.

**Otisky a souvislosti.** Obsahový otisk manifestu vytvořený v `run` nezahrnuje jeho vlastní hashové pole. Otisk artefaktu v `main` se naopak počítá z již serializovaných bajtů celého manifestu. Jde o různé role; otisk není kryptografický podpis ani potvrzení správnosti modelu. `_markdown` dodané hashové řetězce pouze vypisuje.

**Ruční příklad M3-D6-06 — NOT_EXECUTED:** Pokud tvorba SVG skončí chybou, dřívější tři zápisy už mohly proběhnout. Při normálním dokončení se vrací `0` také pro interní `FAIL`.

