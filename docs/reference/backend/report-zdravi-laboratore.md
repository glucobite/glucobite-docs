# Reference periodových zdravotních řad a laboratorních souhrnů reportu

[Reference](../README.md) · [Tlak a zdravotní řady](../../technika/report-zdravotni-rady.md) · [Laboratorní souhrny](../../technika/report-laboratorni-souhrny.md)

Šest definic propojuje společný SQL výběr zdravotních řad, souhrn tlaku, trend dvou polovin a řazení/výběr laboratorních kandidátů. Periodový trend a nejnovější historický výsledek mají rozdílný časový kontrakt.

## Modul `backend/routers/export_report.py`

<a id="symbol-33387e8bf84e9ee8"></a>
### `_build_report_data_core._trend321`

**ID:** `SYMBOL-33387e8bf84e9ee8` · **Umístění:** `backend/routers/export_report.py:9957`

```python
_trend321(_vals)
```

Určí směr rozdílu první a druhé poloviny číselného seznamu pro HbA1c, váhu a odvozené BMI.

**Vstupy, výsledek, účinky a meze:** Vstup již časově seřazených hodnot, pod 4 vrací stable. Jinak half=n//2, fa=mean(vals[:half]),sa=mean(vals[half:]);sa−fa>0.0001 rising, fa−sa>0.0001 falling, jinak stable. U lichého n má druhá polovina o jeden prvek více. Žádné časové váhy, regrese, test významnosti ani důkaz zdravotní stability. BMI caller předává už zaokrouhlené BMI hodnoty; váha/HbA1c surové hodnoty. Čistý callback bez IO/mutace/retry/catch, vadné hodnoty propagují chybu, kterou outer health try zachytí pro všechny tři souhrny společně. Původní nested funkce vykonaná uvnitř původního health try s RAM query odpověďmi v 51 společných případech, ne celý core/DB/API.

**Souvislosti:** [Tlak, HbA1c, váha a BMI za období](../../technika/report-zdravotni-rady.md) · [Poslední markery a GMI versus měřený HbA1c](../../technika/report-laboratorni-souhrny.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdravi-laboratore-20261023).

<a id="symbol-33b1b38639f8ac95"></a>
### `_build_report_data_core.lambda#3`

**ID:** `SYMBOL-33b1b38639f8ac95` · **Umístění:** `backend/routers/export_report.py:10479`

```python
lambda _m_lb
```

Sestaví řadicí klíč markerů: pořadí původního katalogu a potom lidský název.

**Vstupy, výsledek, účinky a meze:** Vstup marker dict code/label; čte uzavřené _cat_order_lb. Vrací tuple(catalogOrder.get(code,len(catalogOrder)),label). Známé kódy jsou v pořadí katalogu, neznámé až za nimi podle labelu; u neznámého markeru je label jeho kód. Callback sám nemění marker ani neprovádí IO, sort v okolí mění nově sestavený _markers_lb. Chybějící klíče či neporovnatelné hodnoty mohou propagovat chybu do labs catchu. Původní lambda skutečně použita celým původním latest-marker fragmentem v 51 společných případech s přesným katalogovým literálem; žádné klinické hodnocení pořadí.

**Souvislosti:** [Tlak, HbA1c, váha a BMI za období](../../technika/report-zdravotni-rady.md) · [Poslední markery a GMI versus měřený HbA1c](../../technika/report-laboratorni-souhrny.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdravi-laboratore-20261023).

<a id="symbol-e130c272eadecef0"></a>
### `_build_report_data_core.lambda#4`

**ID:** `SYMBOL-e130c272eadecef0` · **Umístění:** `backend/routers/export_report.py:10526`

```python
lambda _c_lb
```

Vybere nejnovějšího kandidáta měřeného HbA1c, při stejném datu preferuje strukturovanější zdroj.

**Vstupy, výsledek, účinky a meze:** Vstup tuple datum/priority/pct/source/conversion/originalvalue/unit. Vrací (datum,priority); max tedy nejprve volí datum a až pak prioritu 2 lab_results / 1 hba1c_readings / 0 profile. Nejde o průměr zdrojů ani přednost laboratoře za všech okolností; novější profil vyhraje nad starší laboratoří. Při shodě obou složek max ponechá první kandidát. Bez IO/mutace/validace; neporovnatelné datum či chybná tuple mohou propagovat chybu do labs catchu. Kandidáty skládá původní surrounding fragment, po výběru round delta a staleness>120days. Původní callback/wholecandidate fragment a original latestquery byly vykonané v 51 společných syntetických případech, SQL jen PG kompilace a paměťové předvybrané řádky, nikoli živélatestDB/fullcore či klinická interpretace.

**Souvislosti:** [Tlak, HbA1c, váha a BMI za období](../../technika/report-zdravotni-rady.md) · [Poslední markery a GMI versus měřený HbA1c](../../technika/report-laboratorni-souhrny.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdravi-laboratore-20261023).

<a id="symbol-4ae73b25a1d03ee0"></a>
### `health_period_selects`

**ID:** `SYMBOL-4ae73b25a1d03ee0` · **Umístění:** `backend/routers/export_report.py:11121`

```python
health_period_selects(user_id: int, period_from, period_to) -> dict
```

Sestaví tři společné SELECTy manuálního tlaku, HbA1c a váhy pro stejné polootevřené období reportu.

**Vstupy, výsledek, účinky a meze:** Vstupy user_id/period_from/period_to, návrat dict blood_pressure/hba1c/weight. Každý query filtruje účet, is_deleted=False a čas>=from/<to, řadí čas vzestupně. Tlak používá timestamp, HbA1c a váha measured_at. Sestavuje SQL, nic neprovádí ani nevaliduje hranice či jednotky; DB effect vznikne až v calleru. Lazy import skutečných modelů je v běžné aplikaci, v dokumentačním ověření pouze RAM moduly s explicitními SQL table carriers. Hlavní core z těchto výsledků sestaví periodové souhrny. To je jiná cesta než latest labs bez filtru období. Původní helper a tři WHERE/order kontrakty skutečně PG kompilovány v 51 společných případech, nikoli vykonány na DB.

**Souvislosti:** [Tlak, HbA1c, váha a BMI za období](../../technika/report-zdravotni-rady.md) · [Poslední markery a GMI versus měřený HbA1c](../../technika/report-laboratorni-souhrny.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdravi-laboratore-20261023).

<a id="symbol-48f46b0456cca546"></a>
### `_classify_bp`

**ID:** `SYMBOL-48f46b0456cca546` · **Umístění:** `backend/routers/export_report.py:11154`

```python
_classify_bp(s, d) -> str
```

Vrátí strojovou kategorii tlaku podle explicitních hranic systoly nebo diastoly, bez diagnózy či léčebného doporučení.

**Vstupy, výsledek, účinky a meze:** Vstupy s/d v mmHg. Systola≥140 nebo diastola≥90 dává stage2; jinak systola≥130 nebo diastola≥80 stage1; jinak systola≥120 elevated, ostatní normal. Pořadí vyšší podmínky má přednost a kterákoli složka ji může splnit. Čistá funkce bez IO/mutace/retry, nevaliduje klinické podmínky měření či doménu a chybné typy mohou propagovat TypeError. blood_pressure_summary ji volá na jednotlivé řádky i už zaokrouhlené průměry. Aktuální HTML report summary classification nečte a má neutrální prezentaci; čára cíle v grafu je jiný údaj. Původní hraniční pravidla vykonána v 51 společných softwarových případech, klinická vhodnost se tím neprokazuje.

**Souvislosti:** [Tlak, HbA1c, váha a BMI za období](../../technika/report-zdravotni-rady.md) · [Poslední markery a GMI versus měřený HbA1c](../../technika/report-laboratorni-souhrny.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdravi-laboratore-20261023).

<a id="symbol-8ed6cf7893955664"></a>
### `blood_pressure_summary`

**ID:** `SYMBOL-8ed6cf7893955664` · **Umístění:** `backend/routers/export_report.py:11164`

```python
blood_pressure_summary(rows) -> dict | None
```

Shrne předem vybraná vzestupná měření tlaku za období do průměrů, grafových dat a trendu systoly.

**Vstupy, výsledek, účinky a meze:** Rows list/iterable či None, bez dat None. Systola/diastola prostý mean zaokrouhlený Python round na celá mmHg; pulse jen truthy známé, mean round na celé nebo None. Min/max jen systola. Od 4 řádků rozdělí podle počtu half=n//2; raw rozdíl průměrů druhé a první poloviny>BP_TREND_THRESHOLD_MMHG=5 je rising, opačný>5 falling, jinak stable. Delta se samostatně round1, proto raw 5.01 může mít rising a zobrazenou 5.0. Pod 4 vrací kompatibilní stable/deltaNone, ale současný HTML count<4 ukáže nelze určit. Classification počítá helper na zaokrouhlených průměrech, jednotlivé readings mají vlastní kategorie a původní ISOčas. Pořadí sama nemění ani netřídí; předvýběr/tenant/softdelete/čas zajišťuje health_period_selects. Vstupní řádky nemutuje, bez IO/retry/catch, chybné atributy/typy propagují chyby. Vazba CALC-REPORT-BP-SUMMARY, skutečné původní tělo v 51 společných případech, nikoli živá měření či celý renderer.

**Souvislosti:** [Tlak, HbA1c, váha a BMI za období](../../technika/report-zdravotni-rady.md) · [Poslední markery a GMI versus měřený HbA1c](../../technika/report-laboratorni-souhrny.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdravi-laboratore-20261023).

