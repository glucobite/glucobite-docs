# Jak pomocné funkce M3 počítají pokrytí a volí variantu

Tento tok patří k výzkumnému skriptu `backend/scripts/m3_hypo_recalibration.py`. [Reference pomocníků, orchestrace a výstupů](../reference/backend/m3-rekalibrace-pomocnici.md) rozlišuje původních osm funkcí a šest samostatně doplněných jednotek. Původní výklad pokrytí a výběru varianty níže se nemění. [Doplnění orchestrace a zápisů](#m3-orchestrace-zapisy) popisuje skutečné řídicí větve; doložené volání není provedený běh ani potvrzení správnosti skutečného datasetu.

## Od jedné predikce k souhrnu

Předaná predikce poskytuje `sample.observed`, volitelný `sample.slope_mmol_per_min` a meze `fixed_bounds` i `adaptive_bounds`. Pomocník neprovádí nový fit ani nezjišťuje, zda jsou vstupy od stejné osoby, ve správných jednotkách nebo ze správného časového období. To musí zajistit jiná vrstva.

`_empty_coverage_accumulator` založí nezávislé buňky. `_accumulate_coverage` je na místě mění a `_finalize_coverage` z nich vytvoří nový souhrn. Tento poslední krok původní čítače nevynuluje.

| Zóna | Podmínka zařazení | Důsledek pro jmenovatel |
|---|---|---|
| `overall` | Každá předaná predikce | Počet všech předaných položek pro příslušnou větev. |
| `rapid_change` | Sklon není `None` a jeho absolutní hodnota je alespoň `0.10` mmol/l/min | Vlastní počet vybraných položek. |
| `hypo_observed` | Pozorování je pod `3.9` mmol/l | Vlastní počet vybraných položek. |

Jedna položka může patřit do více zón. Součet jejich počtů proto není počet unikátních predikcí. Mezní sklon se zahrnuje, hodnota přesně `3.9` se do `hypo_observed` nezahrnuje. Jsou to diagnostické podmínky skriptu; nejsou nově schválenými klinickými nebo alarmovými prahy.

Každá buňka pro konkrétní druh mezí, zónu a nominální pokrytí nese:

| Pole | Co se přičítá |
|---|---|
| `count` | Jedna vybraná predikce. |
| `covered` | `1`, pokud platí `low <= observed <= high`, jinak `0`. Krajní body se zahrnují. |
| `width_sum` | `high - low`. Neověřuje se pořadí ani konečnost mezí. |

Finalizace zapisuje nominální procento zaokrouhlené na jedno místo, empirické procento `100 * covered / count` na tři a průměrnou šířku `width_sum / count` na čtyři desetinná místa. Výstup obsahuje též nezměněný `sample_count`. Při nulovém počtu jsou obě vypočtené metriky `None`. Nulové procento při kladném počtu je skutečná hodnota a nesmí se zaměnit s chybějící hodnotou. Kód ale netestuje, zda je počet kladný; testuje jeho pravdivost.

<a id="calc-m3-recalibration-coverage-gate-selection"></a>

## Pravidlo diagnostického pokrytí a výběru

**ID:** `CALC-M3-RECALIBRATION-COVERAGE-GATE-SELECTION`. Jde o vlastní technické pravidlo výzkumu. [Konformní servisní kalibrace](../medicina/model-a-kalibrace.md) má jinou kartu a své staré doklady; její vzorce, časové piny ani klinický stav se tímto přezkumem neobnovují.

`_coverage_error` počítá v procentních bodech absolutní rozdíly empirického a nominálního procenta. Buňky s empirickým `None` přeskočí a vrátí maximum i součet zbytku. Není to vážený průměr ani nový výpočet nad časy. Při samých `None` nemá `max` z čeho vybírat a vyhodí chybu.

`_gate` čte již zaokrouhlené empirické souhrny a posuzuje každou zónu:

| Výstupní flag | Požadavek ve všech třech zónách |
|---|---|
| `primary_80pct_passed` | Hodnota `80pct` není `None` a leží včetně hranic mezi `75` a `85` procenty. |
| `secondary_50pct_reasonable` | Hodnota `50pct` není `None` a leží mezi `40` a `60` procenty včetně. |
| `secondary_90pct_reasonable` | Hodnota `90pct` není `None` a leží mezi `85` a `95` procenty včetně. |

None v existující buňce znamená nevyhovující příslušný flag. Chybějící klíč je jiná situace a může způsobit chybu. Vrácený slovník současně obsahuje mapu hodnot `80pct` a hranice tří tolerančních pásem.

`_choose_method` pro šest přesných jmen z `METHODS` sestaví pětici a vezme nejmenší podle běžného lexikografického porovnání:

1. `0` pro pravdivý primární flag `80pct`, jinak `1`;
2. největší absolutní odchylka pokrytí v procentních bodech;
3. součet těchto odchylek;
4. průměrná šířka `overall/80pct`, nebo kladné nekonečno, je-li šířka `None`;
5. název metody jako řetězec.

Vrátí pouze vítězné jméno. Sekundární flagy `50pct` a `90pct` nejsou součástí této volby. Při shodě prvních čtyř složek rozhoduje název, **nikoli pořadí v `METHODS`**. Jde o jiný výběr než [samostatná volba v ladění generalizace](m3-ladeni-generalizace.md); společné pomocné výpočty z nich nedělají totožný algoritmus.

## Identifikátory a osoby jsou jiná pomocná vrstva

`_ids_sha256` řadí texty a hashuje jejich UTF-8 bajty, vždy s LF za každou položkou. Neodstraňuje duplicity, neověřuje účet a negarantuje anonymitu. LF uvnitř textu není escapován, proto nejde o obecně jednoznačné kódování posloupnosti. `_subject_for` jen vrací index `1` z hodnoty mapy `context_by_sample`; chybějící klíč ani nesprávný typ nemají fallback. Tato dvě těla sama neprokazují oddělení studijních subjektů nebo správnost pozdějšího výběru datasetu.

## Chyby, souběh a meze důkazu

Všech osm helperů je synchronních a bez vlastního retry, timeoutu, zámku nebo transakce. Při chybě `_accumulate_coverage` mohou dříve provedené změny zůstat. Finalizace nad souběžně měněnou mapou není atomický snapshot. Číselné hodnoty se plošně nekontrolují na `NaN`, nekonečno, kladnost, rozsah či správné jednotky. Typové anotace tyto kontroly nenahrazují.

Osm individuálních příkladů v referenci je označeno `NOT_EXECUTED`. Během dokumentace nebyl proveden žádný fit, generování predikcí, helper, načtení studie, skutečný report ani aplikační test. Brána a vítězné jméno jsou popisem zdrojového rozhodování; nemají význam klinického schválení, potvrzení skutečného pokrytí nebo aktuálního nasazení.

<a id="m3-orchestrace-zapisy"></a>
## Jak navazuje orchestrace a vznikají výstupy

Samostatný přezkum šesti jednotek z 6. listopadu 2026 doplňuje [jejich vstupy, návraty, chyby a příklady](../reference/backend/m3-rekalibrace-pomocnici.md#m3-rekalibrace-orchestrace-vystupy). Původních osm helperů a pravidlo [CALC-M3-RECALIBRATION-COVERAGE-GATE-SELECTION](#calc-m3-recalibration-coverage-gate-selection) se nepřejímají znovu. Nejde o schválení modelových služeb ani klinický standard M3.

`run(data_root: Path) -> tuple[dict, dict]` deleguje načtení a rozdělení dat, před fit kontroluje tři překryvy vzorků či subjektů a po jednotlivých rozděleních vývojových dat (foldech) shromažďuje výsledky šesti metod. Finální rekalibrační profil vzniká ze syrových validačních kvantilových predikcí ze všech foldů; reportovaný interní verdikt zůstává odvozen z foldových kandidátů, není nezávislým testem finálního profilu na předem odložených datech (holdoutu). Interní `PASS` vyžaduje tři příznaky brány a nulové počty křížení kvantilů a porušení vnoření intervalů. Celkový verdikt zůstává `NO_GO_PENDING_REAL_EXTERNAL`; pevná metadata o holdoutu, osobních datech a datu nejsou nezávislým auditem skutečného běhu.

Markdown i SVG porovnávají adaptivní pokrytí `global_symmetric` s adaptivním pokrytím zvolené metody. Výchozí řada tedy již patří rekalibrované variantě. Pokud je zvolena táž metoda, mohou řady splývat. `_fmt` převádí `None` na `N/A` pouze tam, kde je volán; SVG nemá takovou náhradu a jeho souřadnice se neořezávají na rozsah grafu. Žádný graf nebyl pro tento přezkum vykreslen.

`main() -> int` má pět CLI voleb: povinný `--data-root` a čtyři výstupní cesty s přítomnými zdrojovými defaulty. Tyto výchozí hodnoty patří jednotlivým CLI volbám, nikoli parametrům `main`. Nejprve připraví manifest, JSON a Markdown a postupně je předá zapisovacímu helperu. Teprve po těchto třech zápisech vyhodnocuje SVG pro čtvrtý zápis. Chyba SVG tedy může zanechat dřívější tři výstupy; v `main` není společná transakce ani vrácení všech souborů do předchozího stavu. Normální návrat `0` nastává i při interním verdiktu `FAIL` a není důkazem úspěchu modelu.

Obsahový hash manifestu vytvořený v `run` a hash serializovaných bajtů artefaktu vytvořený v `main` mají odlišné role. Převzaté hashové řetězce v Markdownu nejsou ověřovány a hash není podpis. Všechny nové příklady mají stav `NOT_EXECUTED`; žádná studie, model, výstupní soubor ani CLI nebyly spuštěny.

