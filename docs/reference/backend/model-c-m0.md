# Model C: úplná reference vstupního auditu M0

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-m0.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 32 úspěšných kontrol bran a celé osobní orchestrace se skutečným C kontraktem, původním split helperem a volitelným kontextem. Osobní adapter objekt i dávkové CSV byly vymyšlené. Main, skutečné datasety a renderer se nespouštěly.


## `backend/scripts/model_c_m0_data_audit.py` — celý modul


<a id="symbol-d15136032a14eb21"></a>

### `_sha`

Identita `SYMBOL-d15136032a14eb21`.

```python
_sha(payload: bytes) -> str
```

Vrátí SHA-256 bajtů s malými hex znaky a prefixem sha256:.

**Účinky, chyby a čas:** Čisté, bez validace původu bajtů.

**Návaznosti a ověření:** Otisky reportů/splitu a manifestu.


<a id="symbol-a4c8a600e16f2d94"></a>

### `_iso`

Identita `SYMBOL-a4c8a600e16f2d94`.

```python
_iso(value: datetime) -> str
```

Převede datetime do UTC a nahradí offset znakem Z.

**Účinky, chyby a čas:** Čisté; naive čas explicitně neodmítá.

**Návaznosti a ověření:** Vývojová exclusive hranice a časové reporty.


<a id="symbol-520d1885208444e8"></a>

### `_read_rows`

Identita `SYMBOL-520d1885208444e8`.

```python
_read_rows(path: Path) -> list[dict[str, str]]
```

Přečte celý CSV přes DictReader a UTF-8-sig do seznamu slovníků.

**Účinky, chyby a čas:** Čte soubor, chyby propouští; schema nevaliduje.

**Návaznosti a ověření:** Osobní dávkové řádky. Ověřeno načtení syntetického CSV s BOM.


<a id="symbol-5d5ed5af39cbfac8"></a>

### `_greedy_independent_count`

Identita `SYMBOL-5d5ed5af39cbfac8`.

```python
_greedy_independent_count(times: Sequence[datetime]) -> int
```

Seřadí časy a chamtivě přijímá další nejdříve za 240 minut od posledního přijatého.

**Účinky, chyby a čas:** Čisté; rovnost 240 projde, duplicita se vynechá. Nepočítá komponenty překryvů a nekontroluje časová pásma.

**Návaznosti a ověření:** Efektivní počet oken osobních hodnotitelných příkladů; ověřeny dotyk, duplicita a prázdno.


<a id="symbol-3fbd7c59540b8fb7"></a>

### `_personal_examples`

Identita `SYMBOL-3fbd7c59540b8fb7`.

```python
_personal_examples(export_dir: Path, offline_carbs: Path, prior_personal_split: Mapping) -> tuple[dict, dict]
```

Převezme B adaptér a prior split, zachová sealed hranici, načte kladné skutečné rychlé dávky, ořízne subjekt před H−30 min a hodnotí jen dávky s celým +240 outcome ostře před hranicí; spočte labely, pásma, nezávislost a kontext coverage.

**Účinky, chyby a čas:** Čte export/katalog přes adaptér a vlastní CSV; plný adaptér je načten před ořezem objektů. NaN množství místní filtr výslovně neodmítá, časové chyby propaguje. Akce mají available_at rovno fyzickému času; není to doklad historické znalosti serveru.

**Návaznosti a ověření:** Aktuální RS13 včetně equality exclusion. Celá funkce ověřena s vymyšleným adapter objektem, skutečným C kontraktem, zachováním splitu a prázdným volitelným kontextem. Carbs nejsou C požadavek, ale infrastruktura používá B export/katalog.


<a id="symbol-c1c76b9657d36418"></a>

### `_study_gate`

Identita `SYMBOL-c1c76b9657d36418`.

```python
_study_gate(study: str, item: Mapping) -> dict
```

Pro jednu studii porovná šest požadavků: zdrojová sémantika, 20 osob, 100 unikátních S2 L2, 100 pozitivních, 500 negativních a 500 efektivních oken.

**Účinky, chyby a čas:** Čisté, rovnosti procházejí. Chybějící source_specific_s2_eligible považuje za True; ostatní povinné položky mohou KeyError. Neověřuje vzájemné závislosti počtů.

**Návaznosti a ověření:** M0 pouze podpůrná brána, nikoli modelová/klinická validace. Všechny hrany a explicitní source veto skutečně ověřeny.


<a id="symbol-6ceeae8345a80da9"></a>

### `_report_markdown`

Identita `SYMBOL-6ceeae8345a80da9`.

```python
_report_markdown(report: Mapping) -> str
```

Sestaví osobní a per-study tabulky, CGM strata, gate, duplicity, licenční role a interpretační omezení.

**Účinky, chyby a čas:** Čisté formátování reportu; pevné datum a některé source věty nejsou nové ověření. Vrací text bez koncového LF. Název těžká hypo vychází jen z L2 labelu, neměří potřebu cizí pomoci.

**Návaznosti a ověření:** Celý renderer přečten, nespouštěn. Čistopis používá přesný L2 význam a odlišuje unikátní epizody od action examples.


<a id="symbol-02e6735ef31442a2"></a>

### `main`

Identita `SYMBOL-02e6735ef31442a2`.

```python
main() -> int
```

Vyžádá osobní hlavičku, provede osobní C příklady i B/L2 support, určí veřejné role/audit a per-study gate; při nejméně dvou passing názvech dá GO a zapíše JSON/MD/split/manifest.

**Účinky, chyby a čas:** Čtení osobních/veřejných zdrojů, navazující audity a čtyři atomické zápisy jednotlivých souborů, sada netransakční. Počet passing studií sám nepoužívá duplicate-day audit jako veto ani neprokazuje populační disjunktnost. Vrací 0 i při NO_GO.

**Návaznosti a ověření:** Celé tělo přečteno, skutečně ověřeny jen původní population gate assignments. Main/kohorta neprovedeny. Model netrénuje, registry neaktivuje, serving False.
