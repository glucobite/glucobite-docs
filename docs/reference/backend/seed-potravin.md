# Reference základního importu veřejných potravin

[Reference](../README.md) · [Provozní a datový výklad](../../provoz/zakladni-katalog-potravin.md) · [HTTP operace](../../api/potraviny-hledani.md)

Jediná vlastní funkce modulu a význam obou pevných seznamů jsou prověřené proti současnému kódu. 33 kontrol původního importu na skutečném SQLAlchemy/SQLite v paměti; žádný produkční import nebo ověření výživové správnosti zdrojových čísel. Vlastník: backend / veřejný katalog. Platnost dle [matice vydání](../../zmeny/vydani.md).

## Modul `backend/scripts/seed_food_data.py`

<a id="symbol-f5b7c6fec1c076eb"></a>
### `run_seed`

**ID:** `SYMBOL-f5b7c6fec1c076eb` · **Umístění:** `backend/scripts/seed_food_data.py:147`

```python
run_seed(db: AsyncSession) -> dict
```

Naplní nebo aktualizuje základní veřejný katalog z obou pevných seznamů v modulu.

**Vstupy, výsledek, účinky a meze:** Vstup AsyncSession; vrací seeded, updated a total. CZ_BASICS + RESTAURANT_CHAINS sdílí původní dicty, do nichž setdefault doplní source manual bez truthy brand, jinak restaurant; confidence default A pro manual, D jinak. Pro každý item SELECT přesný name+source LIMIT 1 bez filtru kódu. Existující řádek přebírá všechny přítomné nonNone položky kromě source, včetně nuly/prázdného textu, a updated_at=UTC now. Nový PublicFood dostává explicitní výživová/popisná pole, bez barcode/source_id/last_fetched_at. Nakonec jediný commit, log a součty. Každá shoda se počítá updated, i když jsou hodnoty stejné. Bez vlastní transakční obálky, rollbacku, uzamčení, vnitřní autorizace nebo dry-run. S aktuálním autoflush=False mohou dvě nové stejné položky v jednom syntetickém vstupu vytvořit duplicity; současné pevné seznamy mají 83 odlišných položek. Používá správní POST /api/v1/foods/seed.

**Souvislosti:** [Import, data a opakování](../../provoz/zakladni-katalog-potravin.md), [veřejné API](../../api/potraviny-hledani.md), [serverové hledání](../../technika/potraviny-server.md).

