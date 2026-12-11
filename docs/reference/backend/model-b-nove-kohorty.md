# Model B: úplná reference TN12, CLVer a D1NAMO

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-b-tn12.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 73 úspěšných syntetických kontrol úplných analyzátorů, skutečných parserů pandas, NumPy bootstrapu/OLS a lokálních zápisů. Hlavní příkazy a reportové renderery byly přečteny, nespouštěly se. Žádný pacientský archiv nebyl otevřen. Navazuje také [výklad CLVer a D1NAMO](../../vyvoj/model-b-dalsi-kohorty.md).


## `backend/scripts/nightly_model_b_tn12.py` — celý modul


<a id="symbol-e20f23dfc1783257"></a>

### `_extract_selected`

Identita `SYMBOL-e20f23dfc1783257`.

```python
_extract_selected(source: Path, ingest: Path) -> dict[str, Path]
```

Ze ZIP vybere čtyři přesně pojmenované tabulky do meals/insulin/cgm/roster.txt a vrátí mapu cest.

**Účinky, chyby a čas:** Čte ZIP a zapisuje ingest. Existující soubor správné délky znovu použije bez porovnání obsahu; jinak dočasný zápis, fsync, kontrola délky a replace. Chybějící člen nebo chyba disku se propaguje.

**Návaznosti a ověření:** Main předem kontroluje hash archivu, nikoli obsah již rozbalené cache. Ověřena retence jiných stejně dlouhých bajtů i opětovná extrakce kratšího souboru.


<a id="symbol-36292455d63f45cd"></a>

### `_timestamp_ns`

Identita `SYMBOL-36292455d63f45cd`.

```python
_timestamp_ns(value: str) -> int
```

Ořízne text, převede přes NumPy datetime64 do celočíselných nanosekund.

**Účinky, chyby a čas:** Čisté; neplatný text vyvolá ValueError, NaT se převede na minimální int64. Neověřuje časové pásmo ani čas dostupnosti.

**Návaznosti a ověření:** Časy jídel a fyzických bolusů; proti CGM parseru má odlišné chování chybějícího času.


<a id="symbol-241ba114d5d3aed2"></a>

### `_load_cgm`

Identita `SYMBOL-241ba114d5d3aed2`.

```python
_load_cgm(path: Path) -> tuple[dict[str, tuple[np.ndarray, np.ndarray]], dict]
```

Po 250 000 řádcích pipe tabulky načte PtID/DeviceDtTm/Glucose, vyřadí chybějící a mimo 9–720 mg/dl, parsuje čas a po osobách předá deduplikaci Modelu C.

**Účinky, chyby a čas:** Čte soubor přes pandas, chybná struktura či nečitelný vstup propaguje chybu. Deduplikace seřadí a vezme minimum při stejném čase. finite_cgm_rows počítá před deduplikací.

**Návaznosti a ověření:** Vstup přísných čtyřhodinových oken. Skutečný parser ověřen na umělé tabulce; fyzické časové pásmo studie se zde samostatně neodvozuje.


<a id="symbol-47017667ac3c7b66"></a>

### `_read_pipe`

Identita `SYMBOL-47017667ac3c7b66`.

```python
_read_pipe(path: Path) -> list[dict[str, str]]
```

Načte celý soubor s oddělovačem svislá čára a Latin-1 do seznamu slovníků.

**Účinky, chyby a čas:** Čtení souboru v paměti; neověřuje schema ani hodnoty. Chyby souboru propaguje.

**Návaznosti a ověření:** Tabulky jídel a inzulinu; číselné a časové filtrování provádí až _analyze.


<a id="symbol-511985ba663af847"></a>

### `_low_run`

Identita `SYMBOL-511985ba663af847`.

```python
_low_run(values: np.ndarray, times: np.ndarray, threshold: float) -> bool
```

Najde alespoň patnáctiminutový běh hodnot ostře pod prahem s rozestupy nejvýše deset minut.

**Účinky, chyby a čas:** Čisté nad seřazenými a délkově kompatibilními poli; samo neřadí ani nefiltruje ne-konečné hodnoty. Méně než dvě hraničně vzdálené události nemůže dát patnáctiminutové trvání.

**Návaznosti a ověření:** L1 pod 70 a L2 pod 54 mg/dl, včetně běhu začínajícího v čase jídla. Ověřeny přesné prahy, délka a přerušení mezerou.


<a id="symbol-5080cf9e2f244570"></a>

### `_window_metrics`

Identita `SYMBOL-5080cf9e2f244570`.

```python
_window_metrics(cgm_times: np.ndarray, cgm_values: np.ndarray, at_ns: int) -> dict | None
```

Pro jídlo vyžádá baseline nejvýše deset minut starý, nejméně 40 bodů v 0–240, krajní a vnitřní mezery nejvýše deset minut, minima 6/6/18 v časném/pozdním/TIR okně; vrátí průměry, deltu, TIR, L1/L2 a vrchol.

**Účinky, chyby a čas:** Čisté nad chronologickým CGM v mg/dl. Nesplněné pokrytí vrací None, bez interpolace. TIR 70–180 včetně, vrchol první při shodě; rozdíly se dělí 18. Žádná kontrola inzulinové příčiny.

**Návaznosti a ověření:** Společné outcome TN12, CLVer a D1NAMO. Všechny hranice a rozdíl průměrů skutečně ověřeny; definice se liší od C labelu s počátkem ostře po dávce.


<a id="symbol-f47cd9d010b38066"></a>

### `_bootstrap_fat_contrast`

Identita `SYMBOL-f47cd9d010b38066`.

```python
_bootstrap_fat_contrast(rows: list[dict]) -> dict
```

Vybere low/high tuk, spočte rozdíl řádkových průměrů a 5000 shlukových bootstrapů podle osob se seed 20260721; vrátí 95% interval a dolní mez >0.

**Účinky, chyby a čas:** Čistý výpočet. Bez obou skupin nebo méně dvou osob evaluable False. Výběry bez obou skupin zahodí. Nevyžaduje obě skupiny uvnitř každé osoby a nemá samostatný guard nulových platných replikátů.

**Návaznosti a ověření:** Populační observační asociace. Slovo paired ve spec neznamená párovaný individuální kontrast. Směrová brána není součástí M1 podpůrné brány.


<a id="symbol-56001e613abedbd7"></a>

### `_adjusted_macro_regression`

Identita `SYMBOL-56001e613abedbd7`.

```python
_adjusted_macro_regression(rows: list[dict]) -> dict
```

Na nejméně třiceti řádcích s protein/fat odlišnými od None provede OLS s makry na 10 g, baseline v mmol/l, oběma inzulinovými součty, konstantou a N−1 indikátory osob.

**Účinky, chyby a čas:** Čistý fit v paměti bez uloženého modelu. Konečnost vstupů nekontroluje; numerické chyby propouští. Vrací jen koeficient tuku/proteinu, počty a popisnou roli, žádné CI či validaci.

**Návaznosti a ověření:** Sekundární nekauzální úprava asociace. Na syntetické matici ověřeny známé koeficienty 2 a 3 mmol/l na 10 g.


<a id="symbol-37c6a7ef8a85cfdb"></a>

### `_analyze`

Identita `SYMBOL-37c6a7ef8a85cfdb`.

```python
_analyze(files: Mapping[str, Path]) -> dict
```

Propojí tabulky, sjednotí jídlo podle osoby/času, odmítne rozporné identity a následné jídlo do 240 min, vyžádá CGM a bolusy −45..+30, zabrání opakovanému použití bolusu a překryvu outcome; sestaví základní i makro podmnožinu a čtyři brány podpory.

**Účinky, chyby a čas:** Čte tři tabulky, provádí bootstrap/OLS v paměti. Svačina může do základního clean, NaN maker do macro; chybný text tuku/proteinu vyvolá ValueError. Pozdější inzulin (+30,+240] pouze označí, nevyřadí. Vrací souhrn, nikoli seznam jídel.

**Návaznosti a ověření:** Aktuální RS10 identita/nezávislost, timing čtyř skupin, tuk <=15 / >=35, minima 300 trojic / 20 osob / 20 každé tukové a timing skupiny. Ověřen celý analyzátor se syntetickým skutečným parsováním.


<a id="symbol-d2df4e1b1389d26c"></a>

### `_markdown`

Identita `SYMBOL-d2df4e1b1389d26c`.

```python
_markdown(report: Mapping) -> bytes
```

Z reportu vyrobí český UTF-8 Markdown s počty, tukovým rozdílem, CI, směrovým výsledkem a omezením interpretace.

**Účinky, chyby a čas:** Čisté, očekává strukturu reportu. Chybějící asociaci zobrazí pomlčkou a FAIL; datum přebírá z pevné konstanty RUN_DATE. Neprovádí vědecké ověření vstupu.

**Návaznosti a ověření:** Lidský doprovod JSON. Celý renderer přečten, při tvorbě dokumentace nespouštěn; žádné nové kohortní počty nejsou dokumentačním důkazem.


<a id="symbol-bd1b1efa92f8fd0b"></a>

### `main`

Identita `SYMBOL-bd1b1efa92f8fd0b`.

```python
main() -> None
```

Z CLI vybere zdroje/cíle, ověří hardcoded hash spec a ZIP, extrahuje, analyzuje, připojí otisky ingestu a zapíše JSON a Markdown.

**Účinky, chyby a čas:** Čte archiv/spec a zapisuje ingest a dva reporty; každý atomicky, sada netransakční. Spec neparsuje na parametry. relative_to(REPO_ROOT) může odmítnout vnější ingest. Selhání se propaguje.

**Návaznosti a ověření:** Výzkumný příkaz, žádný trénink ani serving. Staticky přečten, nespouštěn nad skutečnými daty. Deklarace sealed_holdout_reads 0 nenahrazuje nový split.


## `backend/scripts/nightly_model_b_additional_m0.py` — celý modul


<a id="symbol-3214bb4988e705a2"></a>

### `_parse_us_ns`

Identita `SYMBOL-3214bb4988e705a2`.

```python
_parse_us_ns(values)
```

Přes pandas parsuje měsíc/den/rok a 12hodinový čas s AM/PM; neplatné hodnoty převede na NaT.

**Účinky, chyby a čas:** Čisté vůči předaným hodnotám; bez samostatného přiřazení pásma. Lazy import pandas nevytváří aplikační kontext.

**Návaznosti a ověření:** Všechny CLVer časy, následně filtr NaT a int64 nanosekundy. Synteticky ověřeno poledne i vadný text.


<a id="symbol-9db6b3f43b82a73a"></a>

### `_clver`

Identita `SYMBOL-9db6b3f43b82a73a`.

```python
_clver(zip_path: Path) -> dict
```

Přímo ze ZIP načte CGM, kladné wizard sacharidy a dokončené kladné bolusy; pro průnik osob vyhodnotí další jídlo, společné CGM okno a párování −45..+30; vrátí počty, L1/L2 a minimum 300/20.

**Účinky, chyby a čas:** Čte tři tabulky a hash ZIP, nezapisuje. Bolusy načítá všechny najednou. Sacharidy/bolusy nejsou deduplikované ani výslovně konečné. Duplicitní stejnočasové jídlo může opakovaně použít stejnou dávku i outcome.

**Návaznosti a ověření:** Místní M0 audit, model_b_m1_eligible není kompletní M1 schválení. Skutečně ověřeny dvě trojice ze dvou duplicitních wizard řádků a jednoho bolusu.


<a id="symbol-3a9936f0b4224884"></a>

### `_d1namo`

Identita `SYMBOL-3a9936f0b4224884`.

```python
_d1namo(zip_path: Path, ingest_dir: Path) -> dict
```

Pro pevných devět osob přečte a atomicky zapíše 27 CSV, parsuje kalorie/CGM/rychlý inzulin a spočte párování s přísným outcome; vždy vrátí chybějící sacharidové gramy a nezpůsobilost B v0.

**Účinky, chyby a čas:** Čte ZIP, zapisuje ingest. Jídla nesetřídí před searchsorted, kalorické číslo neověřuje na konečnost/kladnost. Vadná glukóza může ponechat čas bez hodnoty a vyvolat pozdější ValueError. Chybějící ZIP člen se propaguje.

**Návaznosti a ověření:** Kalorie nejsou gramy sacharidů; žádný nutriční převod. Ověřeno pořadí měnící počet trojic, chyba glukózy a všech 27 syntetických zápisů. license_role je pevný text, ne ověření licence.


<a id="symbol-30b015a1ab13388b"></a>

### `_markdown`

Identita `SYMBOL-30b015a1ab13388b`.

```python
_markdown(report: dict) -> bytes
```

Vykreslí počty CLVer a D1NAMO, místní eligible a chybějící sacharidy do UTF-8 Markdown.

**Účinky, chyby a čas:** Čisté formátování strukturovaného reportu; obsahuje pevné datum i interpretační větu o malém CLVer průniku. Tato věta se podle nových čísel sama nemění.

**Návaznosti a ověření:** Doprovod auditního JSON, bez tréninku/servingu. Celý zdroj přečten, renderer při dokumentačním běhu nespouštěn.


<a id="symbol-09c5b0fdb3eab62c"></a>

### `main`

Identita `SYMBOL-09c5b0fdb3eab62c`.

```python
main() -> None
```

Načte CLI cesty, spustí obě kohortní větve, přidá serving False a zapíše report JSON/Markdown i ingest summary.json.

**Účinky, chyby a čas:** Čtení ZIP a zápisy CSV/JSON/Markdown; tři závěrečné zápisy a rozbalení nejsou transakce. Zdrojové hashe pouze reportuje, nekontroluje předem očekávaný hash. Chyba může ponechat částečné ingest soubory.

**Návaznosti a ověření:** Doplňkový průzkum bez holdout splitu a bez tréninku. Celý main staticky přečten, nepoužit v dokumentaci; umělé analyzátory měly cesty výhradně uvnitř přidělené složky.
