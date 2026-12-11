# Reference souvislostí hypo a záložní klasifikace

[Reference](../README.md) · [Dvě karty a modulový kontext](../../technika/report-hypo-souvislosti.md) · [Výběr ISF](../../technika/report-isf-auc.md)

Čtyři definice oddělují primární pořadí souvislostí, ISF callback, záložní CGM/dávkové větve a stabilní časové řazení. Kategorie jsou popis záznamů, nikoli dokázaná příčina.

## Modul `backend/routers/export_report.py`

<a id="symbol-d5acc0d821c89fff"></a>
### `_add_hypo_root_cause`

**ID:** `SYMBOL-d5acc0d821c89fff` · **Umístění:** `backend/routers/export_report.py:6662`

```python
_add_hypo_root_cause(events: list, db, user_id: int, dynamic_threshold: float, isf_pro_udalost=None) -> None
```

Přiřadí hypo epizodám první vyhovující kategorii a zaznamenaný kontext, z něhož report skládá popis souvislosti. Kompatibilní root_cause není prokázaná příčina, posouzení správnosti dávky nebo nový výpočet IOB (CALC-REPORT-HYPO-CONTEXT).

**Vstupy, výsledek, účinky a meze:** Async vstup jsou mutovatelné slovníky se start v ISO, čtecí session/user_id, dynamic_threshold v U a volitelný synchronní ISF callback v mmol/L/U. Prázdné events vrátí None bez query. Jinak čtyři prefetche získají jídla bez dolní časové hranice, rychlé dávky přes původní RAPID_TYPES, CGM přes původní dynamický source/quality filtr a Health Connect HR. Poslední jídlo je striktně před startem, dávky/HR v [−2h,start), CGM nearest ±450s. Hlavní IOB v U používá klíč iob_pri_zacatku i při None; jen nepřítomný klíč dovolí legacy 2h IOB. ISF callback se volá před kategoriemi. První vyhovující pravidlo: stacking, silnější HR, vysoký hlavní IOB s nedávným jídlem, noční nízký IOB, tail, výjimka Overcorrection výslovně z 2h IOB a CGM, slabší HR, denní ranní lačnění, jinak Nezjistena. Přesné nerovnosti, parametry a prioritu vysvětluje CALC-REPORT-HYPO-CONTEXT. Nezkoumá skutečný bazál ani nevyžaduje záznam korekční dávky pro Overcorrection. In-place přepíše kategorii, CGM 2h na dvě desetiny, bodový HR průměr na jednu, čas první elevace a souvislost s IOB, jídlem, součty známých U a CGM první nepropojené dávky; neznámé ponechá None, známou nulu zachová. Použitý ISF se zapíše jen při vyhrané Overcorrection. Žádný DB zápis, ale čtecí query/await; bez vlastního catch/retry/cancellation/snapshotu, chyby callbacku, času, dat či DB propaguje. Main dále spouští post219 a M241 jen na nezjištěné, takže čtyři query nejsou počet celé pipeline. Nových 77 společných případů vykonalo původní definice a dynamický filtr i úzký text; SQL pouze kompilované pro PostgreSQL, odpovědi paměťové, nikoli celý report nebo DB.

**Souvislosti:** [Pořadí, okna a kontext](../../technika/report-hypo-souvislosti.md), [hypo epizody](../../technika/report-epizody-zotaveni-frekvence.md), [ISF](../../technika/report-isf-auc.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-hypo-souvislosti-20261023).

<a id="symbol-12f838efd4d7eca6"></a>
### `_add_hypo_root_cause._isf_ev`

**ID:** `SYMBOL-12f838efd4d7eca6` · **Umístění:** `backend/routers/export_report.py:6768`

```python
_isf_ev(_e)
```

Získá volitelné ISF pro jednu událost ze synchronního callbacku a převede známou truthy hodnotu na float; je jediným lokálním mostem do ISF pravidla klasifikátoru.

**Vstupy, výsledek, účinky a meze:** Closure čte isf_pro_udalost, vstup je slovník události; callback není-li dodán nebo vrátí falsy včetně 0, výsledkem None. Nenahrazuje chybějící odhad hodnotou 0.85, neověřuje rozsah/finite/minimální počet korekcí a neumí await async callback. Volá se pro každou epizodu před aplikací priority, i když by později vyhrála jiná kategorie. ValueError převodu float či chyba callbacku se zde nezachytí a může přerušit celou async klasifikaci; běžný main callback používá jiný původní reportový ISF helper s vlastním catch. Bez vlastního IO/změny události/cache/retry, vlastní účinky callbacku jsou jeho kontrakt. Známé 2h IOB × vrácené ISF je součást CALC-REPORT-HYPO-CONTEXT; numerická značka sama není klinická validace. Nové případy zahrnují None/0/číselný řetězec/chybu přes původní outer.

**Souvislosti:** [Pořadí, okna a kontext](../../technika/report-hypo-souvislosti.md), [hypo epizody](../../technika/report-epizody-zotaveni-frekvence.md), [ISF](../../technika/report-isf-auc.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-hypo-souvislosti-20261023).

<a id="symbol-67e3016ea51accb9"></a>
### `_m241_probabilistic_fallback`

**ID:** `SYMBOL-67e3016ea51accb9` · **Umístění:** `backend/routers/export_report.py:6892`

```python
_m241_probabilistic_fallback(events: list, db, user_id: int, cgm_rows: list) -> None
```

Doplní vybrané dosud Nezjistena hypo podle vlastních CGM nebo dávkových pravidel, ostatní kategorie ponechá. Název probabilistic nepředstavuje vypočítanou pravděpodobnost (CALC-REPORT-HYPO-FALLBACK).

**Vstupy, výsledek, účinky a meze:** Async vstup: event slovníky, session/user_id a CGM timestamp/value v mmol/L. Vytvoří nové dvojice CGM a seřadí je původním callbackem; zpracuje jen root_cause přesně Nezjistena. V uzavřeném [start−4h,start−2h] najde maximum všech rostoucích párů s odstupem ≤60 min. Raw maximum >2 vybere raw tail kategorii; >3 má vysoka, jinak stredni. Výstupní rise zaokrouhlí na jednu desetinu až poté a nepokračuje SQL alternativou. Jinak query účtu vybere nesmazané neprostřikové dávky přesného typu rapid v [start−3h,start−1h], kraje včetně, LIMIT 5 bez ORDER BY. Pro vrácené kandidáty dotazuje počet nesmazaných jídel v ±90 min; první nula (None kompatibilně jako 0) vybere raw korekční kategorii/stredni. Nepoužívá meal_event_id jako phantom ani sedm RAPID_TYPES primární větve, nemá množstevní minimum, vlastní CGM pokrytí/kvalitu/deduplikaci či kalibrovanou pravděpodobnost. Mění původní root_cause/m241_confidence a při CGM větvi m241_cgm_rise, vrátí None; stará metadata neúspěšného přepočtu nevyčistí. Původní CGM seznam nemění. Žádný DB zápis, ale více čtecích query podle událostí a dávkových kandidátů, bez vlastního retry/catch/snapshotu. Chybný čas/hodnota či DB výjimka se propaguje. Současné krátké popisky jsou neutrální; obsah starého raw klíče nedokládá složení či příčinu. Původní algoritmus, query kontrakty a úzký detail prošly v 77 společných případech, PostgreSQL jen kompilace/RAM odpovědi, bez skutečné DB, celého reportu či klinického důkazu.

**Souvislosti:** [Pořadí, okna a kontext](../../technika/report-hypo-souvislosti.md), [hypo epizody](../../technika/report-epizody-zotaveni-frekvence.md), [ISF](../../technika/report-isf-auc.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-hypo-souvislosti-20261023).

<a id="symbol-d04f8a13f8fb1bae"></a>
### `_m241_probabilistic_fallback.lambda#1`

**ID:** `SYMBOL-d04f8a13f8fb1bae` · **Umístění:** `backend/routers/export_report.py:6907`

```python
lambda x
```

Poskytne timestamp jako řadicí klíč nových CGM dvojic záložní klasifikace, aby se dvojice pro porovnání vzestupu procházely v časovém pořadí.

**Vstupy, výsledek, účinky a meze:** Vstup x je dvojice(timestamp,value), výstup x[0]. Sorted vytváří nový seznam a callback nemění původní řádky; nemá IO/log/stav/validaci či retry. Stejné časy zůstávají ve stabilním vstupním pořadí. Chybný tvar může vyvolat IndexError, neporovnatelné naive/aware časy způsobí chybu okolního řazení. Žádné jednotky návratu kromě datetime; hodnoty CGM jsou v mmol/L a používá je až outer. Součást CALC-REPORT-HYPO-FALLBACK a 77 společných kontrol přes původní neseřazený CGM fixture, nikoli samostatná API nebo fyziologický výpočet.

**Souvislosti:** [Pořadí, okna a kontext](../../technika/report-hypo-souvislosti.md), [hypo epizody](../../technika/report-epizody-zotaveni-frekvence.md), [ISF](../../technika/report-isf-auc.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-hypo-souvislosti-20261023).

