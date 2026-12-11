# Model C: úplná reference potvrzení CLVer

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-clver.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Prošlo 42 kontrol původního pandas ingestu, builderu, malých skutečných fitů, metrik a rendereru. Preflight skutečně proběhl na nových hlavičkách s výslovně náhradními SHA; primary a reproduce pouze po současnou ochranu labelu. Původní kohorty, cache ani celý běh za ochranou nebyly použity.


## `backend/scripts/nightly_model_c_confirm_clver.py` — celý modul


<a id="symbol-732ce542598d3a2e"></a>

### `_verify_frozen_inputs`

Identita `SYMBOL-732ce542598d3a2e`.

```python
_verify_frozen_inputs(args: argparse.Namespace) -> None
```

Porovná pevné SHA specifikace, hypotézy, ZIP, CGM, dávek a rosteru.

**Účinky, chyby a čas:** Čte soubory, neshoda RuntimeError. Archiv nerozbaluje; rozbalené soubory ověřuje samostatnými hashi. Při stejné Path mezi argumenty slovník může sloučit očekávání.

**Návaznosti a ověření:** Všechny režimy před kontrolou hlaviček a labelu. Šest kontrol ověřeno s výslovně náhradními SHA, nikoli skutečnými daty.


<a id="symbol-3f924409c2ed6cc6"></a>

### `_verify_headers`

Identita `SYMBOL-3f924409c2ed6cc6`.

```python
_verify_headers(args: argparse.Namespace) -> None
```

Přečte první řádek tří Latin-1 tabulek a vyžaduje množinu názvů sloupců CGM, bolusu a rosteru.

**Účinky, chyby a čas:** Čtení hlaviček, chybějící názvy RuntimeError. Neověřuje pořadí, duplicity, datové řádky ani hodnoty Units.

**Návaznosti a ověření:** Preflight i oba výpočtové režimy. Skutečně ověřeno přijetí, chybějící PtID a přeházený roster.


<a id="symbol-198c87a35154ca78"></a>

### `_parse_device_times`

Identita `SYMBOL-198c87a35154ca78`.

```python
_parse_device_times(values)
```

Pandas převádí texty ve formátu měsíc/den/rok a 12hodinový čas se sekundami; neplatné hodnoty nastaví na NaT.

**Účinky, chyby a čas:** Čistý převod, bez ISO fallbacku a převodu časového pásma. Výsledek dále slouží pro int64 časové pole.

**Návaznosti a ověření:** CGM i dávky; skutečný pandas 2.3.3 ověřil nanosekundy, odmítnutí neplatného času a ISO varianty.


<a id="symbol-18b6ecb3f9e8d589"></a>

### `_read_clver`

Identita `SYMBOL-18b6ecb3f9e8d589`.

```python
_read_clver(args: argparse.Namespace) -> tuple[dict[str, np.ndarray], dict]
```

Po částech načte platné CGM, celou tabulku dokončených Standard bolusů sloučí maximem osoby/času, pro průnik osob vytvoří v2 příklady a přidá audity i počet rosteru.

**Účinky, chyby a čas:** Čtení tabulek, bez zápisu. Units se nečte, neznámý Unusable mimo čtyři truthy texty neodmítá. Prázdné CGM ID chybí ve vylučovacích počtech; roster čte druhý sloupec a osoby jím nefiltruje.

**Návaznosti a ověření:** Celý pandas ingest s původním builderem skutečně ověřen na vymyšlených tabulkách. Deklarace prior-use auditu je konstanta, nikoli nová kontrola historie.


<a id="symbol-59d97d856613d982"></a>

### `_read_clver.lambda#1`

Identita `SYMBOL-59d97d856613d982`.

```python
lambda item
```

Řadí ID průniku CGM a dávek podle délky a textu.

**Účinky, chyby a čas:** Čistý callback, bez číselné interpretace.

**Návaznosti a ověření:** Deterministické pořadí osob a normalizovaného výstupu.


<a id="symbol-6a8b867ccf65559f"></a>

### `_npz_bytes`

Identita `SYMBOL-6a8b867ccf65559f`.

```python
_npz_bytes(arrays: Mapping[str, np.ndarray]) -> bytes
```

Zabalí předaná NumPy pole do komprimovaného paměťového NPZ.

**Účinky, chyby a čas:** Bez diskového zápisu a validace významu polí.

**Návaznosti a ověření:** _save_normalized; syntetický roundtrip proveden.


<a id="symbol-51ae78517f5bcb3f"></a>

### `_save_normalized`

Identita `SYMBOL-51ae78517f5bcb3f`.

```python
_save_normalized(path: Path, arrays: Mapping[str, np.ndarray]) -> None
```

Zapíše NPZ přes verified_atomic_write.

**Účinky, chyby a čas:** Jednotlivý souborový zápis, chyby propaguje; transakci s JSON souhrnem nevytváří.

**Návaznosti a ověření:** Primární ingest za historickou ochranou; při dokumentování pouze nový dokumentační soubor.


<a id="symbol-7710846162e9e197"></a>

### `_load_normalized`

Identita `SYMBOL-7710846162e9e197`.

```python
_load_normalized(path: Path) -> dict[str, np.ndarray]
```

Načte kopie všech NPZ polí s allow_pickle=False.

**Účinky, chyby a čas:** Čtení bez vlastního porovnání otisku; logický i souborový SHA kontroluje hlavní reprodukční větev.

**Návaznosti a ověření:** Roundtrip syntetických polí ověřen. Strukturu nevaliduje jako veřejné datové API.


<a id="symbol-2a605b81b9e1e0f7"></a>

### `_source_surface`

Identita `SYMBOL-2a605b81b9e1e0f7`.

```python
_source_surface(arrays_by_study: Mapping[str, Mapping[str, np.ndarray]]) -> dict
```

Oddělí zdrojové fit a kalibrační osoby, fitne společnou logistickou pipeline a zdrojový Plattův převod s rovnou celkovou vahou studií.

**Účinky, chyby a čas:** Skutečné numerické učení bez zápisu; nedostatečné role a třídy mohou selhat v podřízených funkcích.

**Návaznosti a ověření:** Přesné čtyři vývojové studie kontroluje main. Skutečný malý fit a kalibrace na vymyšlených zdrojích provedeny.


<a id="symbol-9383da174c162edb"></a>

### `_absolute_confirmation`

Identita `SYMBOL-9383da174c162edb`.

```python
_absolute_confirmation(arrays: Mapping[str, np.ndarray], source: Mapping) -> dict
```

Deterministicky vyhradí šestnáct osob CLVer pro ridge-Platt, ověří osm hodnoticích osob a dvacet pozitivních oken a při podpoře vyhodnotí kalibrační bránu.

**Účinky, chyby a čas:** insufficient_support předchází predikci. Dostatečnou jednotřídní evaluaci sám neodmítá; může obsahovat AUROC NaN. Hodnoticí labely cílový fit neučí.

**Návaznosti a ověření:** Skutečně ověřeny role, izolace labelů, včasný support guard a jednotřídní metrika.


<a id="symbol-6962b836812c13a7"></a>

### `_zero_shot`

Identita `SYMBOL-6962b836812c13a7`.

```python
_zero_shot(arrays: Mapping[str, np.ndarray], source: Mapping) -> dict
```

Bez cílové kalibrace hodnotí zdrojové predikce, AUROC/AUPRC a pořadí dvou krajních podporovaných pásem.

**Účinky, chyby a čas:** Čisté metriky, formal_gate_effect none. Prázdná matice může selhat při predict_proba před vlastním guardem; jedna neprázdná třída je nehodnotitelná.

**Návaznosti a ověření:** Deskriptivní srovnání, bez osobního relativního skóre a bez globálního přepnutí brány. Skutečný panel a prázdná chyba ověřeny.


<a id="symbol-2225cb2ff8c39b66"></a>

### `_markdown`

Identita `SYMBOL-2225cb2ff8c39b66`.

```python
_markdown(report: Mapping[str, object]) -> bytes
```

Vrátí český UTF-8 report s ingestem, cílovou kalibrací, zero-shot metrikami, počtem celkových úspěchů a doporučením.

**Účinky, chyby a čas:** Čisté bajty; klíčové chybějící položky mohou chybovat. Historie OneDrive kopie a nepoužití kohorty je pevný text, ne provedený audit.

**Návaznosti a ověření:** Skutečný syntetický report vykreslen; metodické věty samy nedokládají současnou dostupnost dat ani jejich nezávislost.


<a id="symbol-fc8dea8c84600cd2"></a>

### `main`

Identita `SYMBOL-fc8dea8c84600cd2`.

```python
main() -> None
```

Ověří šest vstupů a hlavičky; preflight skončí PASS před label guardem, oba ostatní režimy dnes odmítne. Zachované tělo spravuje ledger/cache, source fit, dvě evaluace a reporty.

**Účinky, chyby a čas:** Za ochranou: ledger v reproduce musí být bajtově shodný včetně SHA skriptu, bez technického dodatku; cache vyžaduje oba ověřené hashe. Primární ledger není O_EXCL, zápisy nejsou transakce. Předchozí úspěchy jsou pevně nula, samotný CLVer celkový GO nezpůsobí.

**Návaznosti a ověření:** Celé tělo přečteno. Main pouze syntetický preflight nebo současné odmítnutí, s náhradními SHA a skutečnými novými hlavičkami; globální gate původní AST při hypotetickém PASS ověřena. Serving/M4 False.
