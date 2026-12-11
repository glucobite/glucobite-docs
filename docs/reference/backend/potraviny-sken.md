# Reference HTTP obsluhy skenu potraviny

[Reference](../README.md) · [Kontrakt skenu](../../api/potraviny-sken.md) · [Mobil](../../technika/skener-potravin.md)

Jedna karta aktuálního handleruU7-1b.32kontrol přes skutečné FastAPI a původní globální HTTPException handler, lookup a metrika řízenými náhradami. Bez sítě, DB a nasazení.

## Modul `backend/routers/foods.py`

<a id="symbol-21d6ecb2b5450735"></a>
### `get_food_by_barcode`

**ID:** `SYMBOL-21d6ecb2b5450735` · **Umístění:** `backend/routers/foods.py:39`

```python
get_food_by_barcode(barcode: str, db: AsyncSession=Depends(get_db)) -> dict
```

Vyhledá veřejnou potravinu podle kódu a odliší nenalezení, vlastní limit a chybu externí služby.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/foods/barcode/{barcode}, string a DB dependency bez uživatelské autorizace. Await lookup_barcode_detail. Stav limit má přednost i před nenull výsledkem:503 off_rate_limited, retry_after_s60 a bez metriky. Ostatní stavy se nejprve započtou. None+off_neodpovedel→503 off_unavailable; jinéNone→404text; nenull→výsledek. Originální společný HTTPException handler dává error/message/retry_after_s/status_code do kořene a nepřenáší Retry-After. Nečeká, neopakuje ani sám netrimuje kód. Neošetřená chyba lookup předchází metrice. Skutečné rozhodnutí cache/sítě řeší služba; tento běh je nenahrazuje důkazem.

**Souvislosti:** [Kódy a pořadí účinků](../../api/potraviny-sken.md), [agregace metrik](../../provoz/potraviny-nenalezeno.md) a [mobilní větev](../../technika/skener-potravin.md).


**Platnost dotčených modulů:** kompletní změněné zdroje byly porovnány 22. října 2026. Starší nezměněné větve mají zachovaný rozsah a důkazy; [nové cílené výsledky](../../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac) se nepovažují za celý Flutter ani úplný projektový test.
