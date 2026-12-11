# Reference řazení denních bodů a návaznosti profilu reportu

[Reference](../README.md) · [Denní profily](../../technika/report-denni-profily.md)

Jedna nová callbacková karta a související charakterizace celého denního while. Přijetí této části nepovažuje celé hlavní jádro za spuštěné či uzavřené.

## Modul `backend/routers/export_report.py`

<a id="symbol-80b754765b076ffd"></a>
### `_build_report_data_core.lambda#2`

**ID:** `SYMBOL-80b754765b076ffd` · **Umístění:** `backend/routers/export_report.py:9601`

```python
lambda r
```

Vybere timestamp pro stabilní časové řazení čistých bodů před odhadem denní chyby třicetiminutové lineární extrapolace.

**Vstupy, výsledek, účinky a meze:** Vstup řádek r s timestamp, návrat r.timestamp. Sorted vytváří nový _cgm_srt, vstupní dclean nemění; při stejném čase zachová pořadí. Callback sám nefiltruje kvalitu, nerozhoduje o senzoru a nepočítá predikci. Původní okolní smyčka používá vzestupné čisté body, sousední odstup 0<dt≤10min, extrapolaci30min s ořezem 1.5..25 a round1; chyba vyžaduje bod se stejnou celočíselnou minutou v cíli. Výstupní report nese prediction_accuracy, ne prediction_30_points. Bez IO/mutace/cache/retry; chybějící timestamp či neporovnatelné časy propagují chybu. Původní callback a celý denní while se vykonaly ve 30 společných kontrolách CALC-REPORT-DAILY-PROFILES. FIND-D3-673 zvlášť dokládá přepsání outer n denním počtem a navazující výběr Wellness vstupu. Zde se přijímá pouze tato jedna karta; outer core a jeho ostatní vnořené symboly zůstávají pending, přestože celé tělo bylo přečteno. Žádný celý core/DB/HTML či klinická validace neběžely.

**Souvislosti:** [Denní souhrny, extrapolace a nález přepsaného počtu](../../technika/report-denni-profily.md) · [Wellness](../../technika/report-wellness.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jadro-denni-profily-20261023).

