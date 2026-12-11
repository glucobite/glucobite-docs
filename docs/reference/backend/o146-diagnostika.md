# O146: reference čtecích SQL dotazů

[Reference](../README.md) · [Provozní výklad](../../provoz/zpozdeni-kotvy-modelu-a.md) · [Model A](../../technika/model-a.md)

Šest logických jednotek nového diagnostického souboru: transakční obálka a pět agregací. Kompletní čtení SQL, schématu a zapisujícího místa; žádná databáze ani SQL nebyly spuštěny. Příklady jsou nezávisle odvozená očekávání.

## Modul `scripts/diagnostika/o146-zpozdeni-kotvy-2026-10-15.sql`

<a id="symbol-a8a841bee93108b0"></a>
### `O146.transaction`

**ID:** `SYMBOL-a8a841bee93108b0` · **Umístění:** `scripts/diagnostika/o146-zpozdeni-kotvy-2026-10-15.sql:15`

```python
BEGIN TRANSACTION READ ONLY; ... ROLLBACK;
```

Zabalí pět čtecích diagnostických dotazů do transakce a vypíše orientační nadpisy.

**Vstupy, výsledek, účinky a meze:** Vstupem je předem zvolené spojení psql a tabulka se sloupci migrace 0094. BEGIN deklaruje READ ONLY, ROLLBACK končí transakci; žádný INSERT/UPDATE/DELETE. Meta-příkazy echo vyžadují psql. Nenastavuje časové pásmo, isolation level, statement_timeout ani ON_ERROR_STOP. Chybné schéma/oprávnění/odpojení může běh přerušit; za úspěch nelze považovat samotný nadpis. V běžném READ COMMITTED mohou dotazy vidět různé stavy. Nespouští jej plánovač ani aplikace: jde o ruční provozní soubor.

**Souvislosti:** [Význam, provozní postup a meze](../../provoz/zpozdeni-kotvy-modelu-a.md), [Model A](../../technika/model-a.md), [modelové hodnocení](../../medicina/model-a-hodnoceni.md).

<a id="symbol-bb736915ca5094a7"></a>
### `O146.rows_with_anchor`

**ID:** `SYMBOL-bb736915ca5094a7` · **Umístění:** `scripts/diagnostika/o146-zpozdeni-kotvy-2026-10-15.sql:18`

```python
SELECT count(*), min(anchor_timestamp)::date, max(anchor_timestamp)::date ...
```

Určí počet řádků s doloženou časovou kotvou a krajní kalendářní dny jejich měření.

**Vstupy, výsledek, účinky a meze:** Vybere anchor_decision, anchor_timestamp i anchor_available_at IS NOT NULL. Vrátí rows_with_anchor, first_day, last_day; prázdný výběr má počet 0 a oba dnyNULL. Převod timestamptz na date závisí na pásmu session. Bez filtru účtu, verze modelu, výsledku predikce nebo období. Počítá řádky predikcí, nikoli jedinečné readingy. Nemá zápisy.

**Souvislosti:** [Význam, provozní postup a meze](../../provoz/zpozdeni-kotvy-modelu-a.md), [Model A](../../technika/model-a.md), [modelové hodnocení](../../medicina/model-a-hodnoceni.md).

<a id="symbol-de0df54a4e0f164a"></a>
### `O146.delay_percentiles`

**ID:** `SYMBOL-de0df54a4e0f164a` · **Umístění:** `scripts/diagnostika/o146-zpozdeni-kotvy-2026-10-15.sql:27`

```python
SELECT round(percentile_cont(...)), round(max(d)) ...
```

Popíše rozdělení zaznamenaného zpoždění příchodu kotvy v minutách.

**Vstupy, výsledek, účinky a meze:** Použije stejný filtr jako rows_with_anchor. d=extract(epoch FROM anchor_available_at-anchor_timestamp)/60.0. Medián,p90,p99 jsou spojité percentily s interpolací, maximum zvlášť; vše převádí na numeric a round(...,1). Nejde o inferenční latency_ms. SQL záporné hodnoty neodmítá; běžný zapisovatel používá max. Bez vstupů jsou agregátyNULL. Bez vedlejších účinků.

**Souvislosti:** [Význam, provozní postup a meze](../../provoz/zpozdeni-kotvy-modelu-a.md), [Model A](../../technika/model-a.md), [modelové hodnocení](../../medicina/model-a-hodnoceni.md).

<a id="symbol-6fd8709e3b42d0d9"></a>
### `O146.delay_shares`

**ID:** `SYMBOL-6fd8709e3b42d0d9` · **Umístění:** `scripts/diagnostika/o146-zpozdeni-kotvy-2026-10-15.sql:38`

```python
SELECT count(*), round(100.0 * avg((d > limit)::int), 1) ...
```

Vyčíslí podíl způsobilých predikčních řádků s příchodem pozdějším než tři prahy.

**Vstupy, výsledek, účinky a meze:** Stejný filtr a d jako percentily. Limity 5/15/60min používají striktní >: rovnost do zpožděné skupiny nepatří. Každý boolean převádí na int0/1, avg krát 100 dává procento, round1desetinné místo. N je počet všech způsobilých řádků. Bez nich n=0 a procentaNULL, nikoli 0. Prahy jsou provozní otázka O146, ne medicínská doporučení.

**Souvislosti:** [Význam, provozní postup a meze](../../provoz/zpozdeni-kotvy-modelu-a.md), [Model A](../../technika/model-a.md), [modelové hodnocení](../../medicina/model-a-hodnoceni.md).

<a id="symbol-4dbaedb86d56fd9f"></a>
### `O146.by_anchor_source`

**ID:** `SYMBOL-4dbaedb86d56fd9f` · **Umístění:** `scripts/diagnostika/o146-zpozdeni-kotvy-2026-10-15.sql:49`

```python
SELECT coalesce(anchor_source, '?'), count(*), ... GROUP BY 1 ORDER BY 2 DESC;
```

Rozloží stejné zpoždění podle zdroje skutečně zvolené kotvy.

**Vstupy, výsledek, účinky a meze:** Stejná způsobilost, nikoli sensor_source spouštěče. Pro každou skupinu vrací n,median_min,p90_min,pct_over_15_min se stejnými pravidly. Null anchor_source označí ?. Skutečná hodnota ? se tak slije s null; prázdný řetězec je samostatná skupina. Řadí počet sestupně, shody nemají další klíč. Bez dat žádné skupiny; bez potlačení malých skupin.

**Souvislosti:** [Význam, provozní postup a meze](../../provoz/zpozdeni-kotvy-modelu-a.md), [Model A](../../technika/model-a.md), [modelové hodnocení](../../medicina/model-a-hodnoceni.md).

<a id="symbol-fee584739edb5aa8"></a>
### `O146.without_anchor`

**ID:** `SYMBOL-fee584739edb5aa8` · **Umístění:** `scripts/diagnostika/o146-zpozdeni-kotvy-2026-10-15.sql:64`

```python
SELECT coalesce(anchor_decision, '(null = legacy row)'), count(*) ... WHERE anchor_timestamp IS NULL;
```

Shrne řádky bez času kotvy podle uloženého důvodu.

**Vstupy, výsledek, účinky a meze:** Jediný filtr je anchor_timestamp IS NULL. Null decision dostane popisek legacy row, ostatní text se nemění. Počet sestupně, shody neurčené. Nejde o doplněk prvních čtyř dotazů: řádky s časem kotvy, ale bez availability či decision, chybějí v obou skupinách. Označení legacy vychází z konvence migrace, samotný null neurčuje historický původ s jistotou. Bez řádků žádný výstup skupin.

**Souvislosti:** [Význam, provozní postup a meze](../../provoz/zpozdeni-kotvy-modelu-a.md), [Model A](../../technika/model-a.md), [modelové hodnocení](../../medicina/model-a-hodnoceni.md).

