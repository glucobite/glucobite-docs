# Model A: reference adaptérů a výzkumného IOB

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-a-data.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření výzkumných modulů má syntetické kontroly původních těl, včetně malých nově vytvořených CSV/ZIP. Náhradní regresor ověřuje datový tok, nikoli přesnost LightGBM. Skutečné datasety, váhy, DB, plný trénink a klinická validace v dokumentačním běhu použity nebyly.


## `backend/services/public_data.py` — celý modul


<a id="symbol-60154583fc6df4d7"></a>

### `InsulinEvent`

Identita `SYMBOL-60154583fc6df4d7`.

```python
InsulinEvent()
```

Frozen záznam dodaného rychlého inzulinu:ID,podání,dostupnost,U,druh a subtype defaultnovorapid.

**Účinky, chyby a čas:** Bez I/O a vlastní validace částky/časů. RychlostU/h není přímo částka.

**Návaznosti a ověření:** Adaptéry a causal_iob; příjemce předpokládá platné dodání.


<a id="symbol-54e732197fb09685"></a>

### `CoverageInterval`

Identita `SYMBOL-54e732197fb09685`.

```python
CoverageInterval()
```

Frozen začátek/konec uzavřeného intervalu úplného inzulinového záznamu.

**Účinky, chyby a čas:** Bez I/O a vlastní kontroly pořadí mezí.

**Návaznosti a ověření:** Rekonstrukce neztotožňuje chybějící data s0U.


<a id="symbol-b581e87e7c7759f5"></a>

### `CoverageInterval.covers_iob_at`

Identita `SYMBOL-b581e87e7c7759f5`.

```python
covers_iob_at(self, at: datetime, *, dia: timedelta=MAX_IOB_DIA) -> bool
```

Vrátí start<=at−dia a at<=end; výchozíDIA300min.

**Účinky, chyby a čas:** Čisté, obě meze včetně.

**Návaznosti a ověření:** Pomocná kontrola pokrytí; hlavní causal_iob provádí vlastní bisekční obdobu.


<a id="symbol-4f60c74f82a58bf5"></a>

### `PublicSubject`

Identita `SYMBOL-4f60c74f82a58bf5`.

```python
PublicSubject()
```

Frozen identita datasetu/osoby, pásmo, tuple CGM/inzulinu/pokrytí a metadata.

**Účinky, chyby a čas:** Bez I/O, mapy nejsou hluboce immutable a časové pořadí není konstruktorem vynuceno.

**Návaznosti a ověření:** PublicSampleSet a další výzkumné kontrakty B/C.


<a id="symbol-8ceab14d7860f531"></a>

### `PublicSubject.subject_key`

Identita `SYMBOL-8ceab14d7860f531`.

```python
subject_key(self) -> str
```

Spojí dataset_id:subject_id.

**Účinky, chyby a čas:** Čisté, nescrubuje oddělovače uvnitř názvů.

**Návaznosti a ověření:** Globální klíč osoby a dělení rolí.


<a id="symbol-8dc7278352b86c8c"></a>

### `PublicDataset`

Identita `SYMBOL-8dc7278352b86c8c`.

```python
PublicDataset()
```

Frozen popis zdroje/verze/licence/URL/archiveSHA/osob a metadat.

**Účinky, chyby a čas:** Bez I/O, deklarovaná metadata nejsou ověřením licence či dostupnosti zdroje.

**Návaznosti a ověření:** Načítají jej konkrétní adaptéry, konzumuje research pipeline.


<a id="symbol-802251aab6ec9d41"></a>

### `PublicDataset.fingerprint`

Identita `SYMBOL-802251aab6ec9d41`.

```python
fingerprint(self) -> str
```

SHA kanonického souhrnu verze/licence/archiveSHA a setříděných osob s počty a intervaly pokrytí.

**Účinky, chyby a čas:** Čisté; neobsahuje každou naměřenou hodnotu. Zachová se při změně hodnoty se stejnými počty a archivem.

**Návaznosti a ověření:** Seed populačního splitu; samostatný content_fingerprint má jiný účel.


<a id="symbol-afeeb4de7da3ee5f"></a>

### `PublicDataset.fingerprint.lambda#1`

Identita `SYMBOL-afeeb4de7da3ee5f`.

```python
lambda item
```

Klíč subject_key pro pořadí osob.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní strukturální otisk.


<a id="symbol-f7c862b9e9667d18"></a>

### `PublicDataset.content_fingerprint`

Identita `SYMBOL-f7c862b9e9667d18`.

```python
content_fingerprint(self) -> str
```

Hashuje každou CGM hodnotu/čas/flag/zdroj, inzulin a pokrytí v pořadí osoby; připojí pásma a verze.

**Účinky, chyby a čas:** Čisté, obsahuje zdravotní údaje jen jako digest ve výstupu, nikoli anonymizační důkaz. Vnitřní pořadí ovlivňuje hash.

**Návaznosti a ověření:** Ověření skutečného parsovaného obsahu bez změny seed starého splitu.


<a id="symbol-0e8f06a2c380c269"></a>

### `PublicDataset.content_fingerprint.lambda#1`

Identita `SYMBOL-0e8f06a2c380c269`.

```python
lambda item
```

Klíč subject_key pro vnější řazení.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Obsahové otisky osob jsou řazeny stabilně.


<a id="symbol-98923411cb7bfd60"></a>

### `_canonical_row`

Identita `SYMBOL-98923411cb7bfd60`.

```python
_canonical_row(row: list) -> bytes
```

Serializuje řádek do kompaktního UTF-8 JSON+LF, umožňuje NaN/inf standardní konvencí Pythonu.

**Účinky, chyby a čas:** Čisté, typové chyby propouští.

**Návaznosti a ověření:** Obsahový fingerprint; validita čísel se posuzuje jinde.


<a id="symbol-d29c3c4b35f6f748"></a>

### `sha256_file`

Identita `SYMBOL-d29c3c4b35f6f748`.

```python
sha256_file(path: Path) -> str
```

Po1MiB čte bytes souboru a vrátí malý SHA256hex bez prefixu.

**Účinky, chyby a čas:** FS čtení, chyby propouští; nic nezapisuje.

**Návaznosti a ověření:** Archive i rozbalené CSV otisky.


<a id="symbol-7c073a20c473989a"></a>

### `sha256_file.lambda#1`

Identita `SYMBOL-7c073a20c473989a`.

```python
lambda 
```

Read1MiB z otevřeného handle pro sentinel iteraci do prázdnýchbytes.

**Účinky, chyby a čas:** Čtecí callback, posouvá file pointer.

**Návaznosti a ověření:** Paměťově omezené hashování.


<a id="symbol-ffa05cd4a752c499"></a>

### `_iso`

Identita `SYMBOL-ffa05cd4a752c499`.

```python
_iso(value: datetime) -> str
```

Převede datetime doUTC ISO Z.

**Účinky, chyby a čas:** Čisté, naive nevylučuje explicitně.

**Návaznosti a ověření:** Fingerprint časů očekává validní source objekty.


<a id="symbol-4615745df01ac379"></a>

### `_local_to_utc`

Identita `SYMBOL-4615745df01ac379`.

```python
_local_to_utc(value: str, formats: Sequence[str], timezone_name: str) -> datetime
```

Zkouší text podle formátů, první platný opatří ZoneInfo a převedeUTC; bez shody ValueError.

**Účinky, chyby a čas:** Čisté, výslovně neřeší neexistující/dvojznačné DST časy. Chyba pásma propouští.

**Návaznosti a ověření:** HUPA Europe/Madrid a AZT America/Phoenix.


<a id="symbol-3488930a40274c10"></a>

### `_normal_header`

Identita `SYMBOL-3488930a40274c10`.

```python
_normal_header(value: str) -> str
```

NFKD rozloží text, odstraní combining znaménka, ořízne/lower a sjednotí mezery.

**Účinky, chyby a čas:** Čisté, neprovádí libovolný překlad názvů.

**Návaznosti a ověření:** Španělské hlavičky Libre exportů HUPA.


<a id="symbol-21487bc675819cae"></a>

### `_float_or_none`

Identita `SYMBOL-21487bc675819cae`.

```python
_float_or_none(value: str | None) -> float | None
```

Prázdné/nepřevoditelné pole vrátíNone, čárku změní na tečku a parsujefloat.

**Účinky, chyby a čas:** Čisté; NaN/inf zde nejsou filtrovány, validaciCGM řeší kontrakt.

**Návaznosti a ověření:** Číselné vstupy všechadaptérů; odlišné od M4 _optional_float.


<a id="symbol-9dd0038c8648b881"></a>

### `_decode_csv`

Identita `SYMBOL-9dd0038c8648b881`.

```python
_decode_csv(path: Path) -> str
```

Čte celý souborbytes, dekóduje UTF-8-sig, při UnicodeDecodeError cp1252.

**Účinky, chyby a čas:** Čtení souborů, další chyby propouští.

**Návaznosti a ověření:** HUPA Libre soubory různých exportních kódování.


<a id="symbol-04b13bbe441c2bbb"></a>

### `_coverage_intervals`

Identita `SYMBOL-04b13bbe441c2bbb`.

```python
_coverage_intervals(timestamps: Iterable[datetime], *, max_gap: timedelta=timedelta(minutes=10)) -> tuple[CoverageInterval, ...]
```

Seřadí unikátní timestamps a rozdělí při mezeře>max_gap default 10min, vrátí uzavřené intervaly.

**Účinky, chyby a čas:** Čisté, singleton dává interval nulové délky. Rovnost 10min je spojitá.

**Návaznosti a ověření:** Pokrytí inzulinových záznamů, nikoli interpolace CGM.


<a id="symbol-3ede255e0999bf69"></a>

### `_read_hupa_libre`

Identita `SYMBOL-3ede255e0999bf69`.

```python
_read_hupa_libre(path: Path, subject_id: str) -> list[RawCgmReading]
```

Najde španělskou hlavičku, oddělovač a typy 0/1, načte historii/scan, dělímgdl18, nastaví source a subjectserial.

**Účinky, chyby a čas:** Čtení souborů; chybějící hlavička/čas chyba, krátký soubor[]; žádná CGM interpolace. Dostupnost=čas měření.

**Návaznosti a ověření:** load_hupa_ucm; syntetické obě varianty a jednotky ověřeny.


<a id="symbol-e6c3dba91941aa8c"></a>

### `_read_hupa_insulin`

Identita `SYMBOL-e6c3dba91941aa8c`.

```python
_read_hupa_insulin(path: Path, subject_id: str, *, pump_subject: bool) -> tuple[list[InsulinEvent], list[datetime]]
```

Ze středníkového předzpracovaného CSV čte kladné bolusy; pumpě i bazální dodané množství a časy pokrytí. Glukózový sloupec nečte.

**Účinky, chyby a čas:** Čtení souborů; časové chyby propouští. MDI nepřidává bazální rychlý inzulin ani schválené pokrytí; bazální částka se již nenásobí intervalem.

**Návaznosti a ověření:** load_hupa_ucm; význam vstupu je předpoklad konkrétního adaptéru.


<a id="symbol-3dce1b6c9a01ad0d"></a>

### `load_hupa_ucm`

Identita `SYMBOL-3dce1b6c9a01ad0d`.

```python
load_hupa_ucm(*, raw_root: Path, preprocessed_root: Path, source_archive: Path) -> PublicDataset
```

Najde syrové Libre a pumpové osoby, připojí případné předzpracované inzuliny, setřídí, vytvoří pokrytí a dataset s SHA archivu a předpoklady.

**Účinky, chyby a čas:** Vyhledání a čtení souborů; bez vstupů FileNotFoundError; rozbalené CSV proti archivu neporovnává.

**Návaznosti a ověření:** Veřejný výzkum; metadata licence a Madrid nejsou automatický licenční ani časový audit.


<a id="symbol-6cae0cfeba9537e6"></a>

### `load_hupa_ucm.lambda#1`

Identita `SYMBOL-6cae0cfeba9537e6`.

```python
lambda item
```

Klíč timestamp a textové ID pro řazení CGM.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Chronologický vstup osoby.


<a id="symbol-71e884a28c8e6917"></a>

### `load_hupa_ucm.lambda#2`

Identita `SYMBOL-71e884a28c8e6917`.

```python
lambda item
```

Klíč timestamp a event_id pro inzulin.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Pořadí rekonstrukce IOB.


<a id="symbol-fdc1d62c53484e90"></a>

### `_read_azt1d_subject`

Identita `SYMBOL-fdc1d62c53484e90`.

```python
_read_azt1d_subject(path: Path, subject_id: str) -> PublicSubject
```

Čte core CSV, CGM dělí 18, interpretuje Phoenix časy, kladné bolusy a bazální U jako aktuální rychlost krát předchozí interval nejvýše 10 min; chybějící rychlost resetuje čas.

**Účinky, chyby a čas:** Čtení souboru, časové chyby propouští. Bazál rekonstruuje v původním pořadí CSV a až pak setřídí; dostupnost je timestamp.

**Návaznosti a ověření:** AZT loader a další výzkum; ověřen příklad 1/6 U za 5 min, díra i pásmo.


<a id="symbol-96473702acfb6950"></a>

### `_read_azt1d_subject.lambda#1`

Identita `SYMBOL-96473702acfb6950`.

```python
lambda item
```

Klíč timestamp a textové ID pro výsledné CGM.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Závěrečné řazení neodstraní chybu rekonstrukce bazálu způsobenou pořadím vstupu.


<a id="symbol-fd4bcc473f3390e8"></a>

### `_read_azt1d_subject.lambda#2`

Identita `SYMBOL-fd4bcc473f3390e8`.

```python
lambda item
```

Klíč timestamp a event_id pro výsledný inzulin.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Události předané rekonstrukci IOB.


<a id="symbol-141eb9d7301aa1c4"></a>

### `load_azt1d`

Identita `SYMBOL-141eb9d7301aa1c4`.

```python
load_azt1d(*, tabular_root: Path, source_archive: Path) -> PublicDataset
```

Čte číselně řazené Subject CSV, tvoří standardní ID, ověří jednoznačné členy archivu a vrátí dataset včetně stavu ověření a SHA jednotlivých CSV.

**Účinky, chyby a čas:** Čtení souborů; bez vstupů FileNotFoundError, prokázaný nesoulad ValueError. Stav nelze_overit sám běh nezastaví.

**Návaznosti a ověření:** Trénink a public/M3; skutečný dataset se při dokumentační zkoušce nečetl.


<a id="symbol-dcf93dd62066f3e9"></a>

### `load_azt1d.lambda#1`

Identita `SYMBOL-dcf93dd62066f3e9`.

```python
lambda path
```

Z názvu souboru regexem vezme celé číslo Subject N jako klíč.

**Účinky, chyby a čas:** Čisté; název bez číselné shody může chybovat ještě před pozdějším přeskočením neplatné shody.

**Návaznosti a ověření:** Řazení nalezených souborů.


<a id="symbol-f8c0ce55544d65ec"></a>

### `_verify_tabular_against_archive`

Identita `SYMBOL-f8c0ce55544d65ec`.

```python
_verify_tabular_against_archive(paths: Sequence[Path], *, tabular_root: Path, source_archive: Path) -> tuple[str, dict[str, str]]
```

Hash CSV porovná s jediným přesným nebo koncově shodným členem ZIP; rozdíl odmítne, vrací overeno, castecne_overeno či nelze_overit.

**Účinky, chyby a čas:** Čte soubory, nic nerozbaluje ani nepřepisuje. Nejednoznačného člena přeskočí; neověřuje opačným směrem všechny členy archivu.

**Návaznosti a ověření:** AZT provenience; synteticky ověřena shoda ZIP, změna CSV i nezip vstup.


<a id="symbol-a2ae40be281ef06e"></a>

### `_verify_tabular_against_archive.lambda#1`

Identita `SYMBOL-a2ae40be281ef06e`.

```python
lambda 
```

Čte po 1 MiB z otevřeného ZIP člena.

**Účinky, chyby a čas:** Čtení posouvá stream, chyby archivu propouští.

**Návaznosti a ověření:** Porovnání otisků jednotlivých souborů.


<a id="symbol-b65f70a0fe357554"></a>

### `_read_simglucose_subject`

Identita `SYMBOL-b65f70a0fe357554`.

```python
_read_simglucose_subject(path: Path, subject_id: str) -> PublicSubject
```

CSV převádí cgm_mgdl dělením 18, kladné již dodané insulin_units na události a neprázdné inzulinové pole na pokrytí.

**Účinky, chyby a čas:** Čtení souboru; ISO čas převádí do UTC bez explicitního odmítnutí naive času. Výstupní CGM a inzulin zachovávají vstupní pořadí.

**Návaznosti a ověření:** Simulační data; nejde o klinickou kohortu.


<a id="symbol-c5d61aa3306e322f"></a>

### `load_simglucose`

Identita `SYMBOL-c5d61aa3306e322f`.

```python
load_simglucose(*, generated_root: Path) -> PublicDataset
```

Načte manifest a CSV, pro každé nalezené CSV vyžaduje shodný SHA; vrátí dataset s deklarovaným content SHA a clinical_evidence False.

**Účinky, chyby a čas:** Čtení souborů; chybějící manifest FileNotFoundError, chybějící nebo odlišný CSV hash ValueError. Neověřuje chybějící CSV uvedené v manifestu ani znovu nepočítá celkový hash.

**Návaznosti a ověření:** Zátěžový test pipeline; prázdná množina osob není explicitně odmítnuta.


## `backend/services/causal_iob.py` — celý modul


<a id="symbol-13598b28be05111c"></a>

### `_fraction_for_age`

Identita `SYMBOL-13598b28be05111c`.

```python
_fraction_for_age(insulin_subtype: str, age_seconds: int) -> float
```

Z globální subtype tabulky vybere DIA/peak, věk v sekundách převede na minuty; mimo [0,DIA) vrátí 0, jinak exponenciální IOB frakci.

**Účinky, chyby a čas:** Čistý výpočet s lru_cache 4096; nepoužívá osobní nastavení. Změna parametrů automaticky cache nezruší.

**Návaznosti a ověření:** _event_iob; historický název biexp zůstává identifikátorem.


<a id="symbol-2aafbe7a9ef82106"></a>

### `_event_iob`

Identita `SYMBOL-2aafbe7a9ef82106`.

```python
_event_iob(event: InsulinEvent, sample: CgmSample) -> float
```

Budoucí nebo v čase rozhodnutí nedostupnou událost vrátí jako 0; jinak věk zaokrouhlí na celé sekundy a násobí dodané U zbývající frakcí.

**Účinky, chyby a čas:** Čisté; částku a typ znovu nevaliduje.

**Návaznosti a ověření:** Rekonstrukce pouze podle deklarované dobové dostupnosti dávek.


<a id="symbol-bce3afd5512c64b2"></a>

### `reconstruct_subject_iob`

Identita `SYMBOL-bce3afd5512c64b2`.

```python
reconstruct_subject_iob(subject: PublicSubject, samples: Sequence[CgmSample]) -> tuple[dict[str, float], dict]
```

Seřadí dávky a pokrytí; pro každý vzorek hledá jeden interval celých t−300 až t, pak sečte dostupné události t−300 < čas_dávky <= t a zaokrouhlí na 6 míst.

**Účinky, chyby a čas:** Čisté; nekryté vzorky nemají klíč. Nula uvnitř pokrytí je platný výsledek. Intervaly zde neslučuje.

**Návaznosti a ověření:** Veřejná IOB ablace; diagnostika počtů aktivních dávek a pokrytí.


<a id="symbol-8cd1ca35225f285e"></a>

### `reconstruct_subject_iob.lambda#1`

Identita `SYMBOL-8cd1ca35225f285e`.

```python
lambda item
```

Klíč čas podání, dostupnosti a event_id pro inzulinové události.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Bisekce časů a deterministický součet.


<a id="symbol-004642236934caf5"></a>

### `reconstruct_subject_iob.lambda#2`

Identita `SYMBOL-004642236934caf5`.

```python
lambda interval
```

Klíč start a end pro intervaly pokrytí.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Vybere poslední start nejvýše v požadované hranici; očekává nepřekrývající se intervaly adaptéru.


<a id="symbol-a48a86b957c7f90a"></a>

### `reconstruct_population_iob`

Identita `SYMBOL-a48a86b957c7f90a`.

```python
reconstruct_population_iob(subjects: Iterable[PublicSubject], samples_by_subject: dict[str, Sequence[CgmSample]]) -> tuple[dict[str, float], dict]
```

Setřídí osoby, rekonstruuje jejich vzorky, odmítne kolizi ID a spojí hodnoty i diagnostiku.

**Účinky, chyby a čas:** Čisté; při průniku ID AssertionError. Chybějící mapa vzorků osoby znamená prázdné vzorky.

**Návaznosti a ověření:** public_data_m1m2 a další offline ablace; běžné osobní IOB tím není nahrazeno.


<a id="symbol-838377086e95dc15"></a>

### `reconstruct_population_iob.lambda#1`

Identita `SYMBOL-838377086e95dc15`.

```python
lambda item
```

Klíč subject_key pro pořadí osob.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministická populační diagnostika.
