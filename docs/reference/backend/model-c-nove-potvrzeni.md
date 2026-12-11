# Model C: úplná reference potvrzení čtyř nových kohort

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-nove-potvrzeni.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Prošlo 58 kontrol původních adaptérů, malých skutečných fitů, oddělených bran, rendereru a samostatných ledger/cache větví nad novými dokumentačními soubory. Main se provedl pouze po současnou ochranu labelu s výslovně náhradními SHA. Žádné původní kohorty, cache, úplný běh za ochranou nebo klinické hodnocení.


## `backend/scripts/nightly_model_c_confirm_new_cohorts.py` — celý modul


<a id="symbol-c39d39f8bb965324"></a>

### `_source`

Identita `SYMBOL-c39d39f8bb965324`.

```python
_source(relative: str, sha256: str, **columns: object) -> dict[str, object]
```

Sestaví konfiguraci tabulky z relativní cesty, SHA bez prefixu a názvů sloupců; vrací absolutní Path i normalizovanou relativní cestu.

**Účinky, chyby a čas:** Čisté, bez kontroly existence nebo bezpečnosti cesty. Doplňkové columns mohou přepsat základní klíče.

**Návaznosti a ověření:** Konstantní COHORTS, nikoli veřejný upload. Přepsání klíče synteticky ověřeno.


<a id="symbol-adcd8c8392514290"></a>

### `_pipe_rows`

Identita `SYMBOL-adcd8c8392514290`.

```python
_pipe_rows(path: Path) -> Iterable[dict[str, str]]
```

Líně čte Latin-1 soubor oddělený svislítkem do slovníků.

**Účinky, chyby a čas:** Čtení disku, stream zavře; I/O a chybné CSV propaguje, řádky samo nevaliduje.

**Návaznosti a ověření:** Ingest a početní klinické srovnání, skutečně ověřeno novými tabulkami.


<a id="symbol-919d4b6c9222aadf"></a>

### `_parse_absolute_ns`

Identita `SYMBOL-919d4b6c9222aadf`.

```python
_parse_absolute_ns(value: str) -> int
```

Zkouší osm explicitních kalendářních formátů, potom NumPy datetime64, a vrátí int64 nanosekundy.

**Účinky, chyby a čas:** Čisté; prázdný nebo nepodporovaný text ValueError. Explicitní NaT přesto vrátí int64 minimum. Bez sjednocení pásma.

**Návaznosti a ověření:** PSO1/CTR3/CTR; ověřeny ISO, americké a 12hodinové varianty i prázdný a NaT vstup.


<a id="symbol-e3502bef1ca61852"></a>

### `_time_of_day_ns`

Identita `SYMBOL-e3502bef1ca61852`.

```python
_time_of_day_ns(value: str) -> int
```

Převede podíl dne z intervalu [0,1) nebo 24hodinový/12hodinový čas na nanosekundy od půlnoci.

**Účinky, chyby a čas:** Čisté; prázdný/nepodporovaný čas ValueError. Podíl dne zaokrouhlí na nejbližší celou nanosekundu.

**Návaznosti a ověření:** Relativní MiniDose; ověřeno poledne z čísla i textu, odmítnutí jedničky a prázdna.


<a id="symbol-8ec47b0f48bfea13"></a>

### `_parse_row_time`

Identita `SYMBOL-8ec47b0f48bfea13`.

```python
_parse_row_time(row: Mapping[str, str], config: Mapping[str, object], mode: str) -> int
```

Pro absolute deleguje kalendářní parser; jinak spojí počátek 2000-01-01, int(float(day)) a čas dne.

**Účinky, chyby a čas:** Čisté; neznámý mode kromě absolute spadne do relativní větve. Desetinné dny ořízne směrem k nule, chybějící pole/nekonečný den může chybovat.

**Návaznosti a ověření:** Normalizace. Ověřeny kladné i záporné desetinné dny a shoda pomocného počátku.


<a id="symbol-e3be59cac7d48a34"></a>

### `_read_target_events`

Identita `SYMBOL-e3be59cac7d48a34`.

```python
_read_target_events(study: str, config: Mapping[str, object]) -> tuple[dict, dict]
```

Načte CGM a všechny dávkové tabulky, vyfiltruje neplatné hodnoty, sloučí přesné dávkové duplicity maximem a pro průnik osob vytvoří příklady builderu v2.

**Účinky, chyby a čas:** Čtení, bez zápisu. Rozlišuje chybná CGM, syntakticky chybné dávky a prázdné/nekladné dávky. Maximum používá pro všechny studie; ID U96, prázdná matice 0 × 51.

**Návaznosti a ověření:** Hlavní ingest; skutečný builder nad vymyšlenými dvěma osobami a dvěma dávkovými soubory, počty i maximum ověřeny.


<a id="symbol-f1d60c24955b7352"></a>

### `_read_target_events.lambda#1`

Identita `SYMBOL-f1d60c24955b7352`.

```python
lambda item
```

Vrátí délku a text ID pro řazení osob s CGM i dávkou.

**Účinky, chyby a čas:** Čistý callback; neinterpretuje ID jako číslo.

**Návaznosti a ověření:** Deterministické pořadí normalizovaných příkladů.


<a id="symbol-28444f0d8c4e3d36"></a>

### `_adjudication_cross_check`

Identita `SYMBOL-28444f0d8c4e3d36`.

```python
_adjudication_cross_check(study: str, path: Path) -> dict
```

Pro PSO1 spočte řádky a unikátní kladně posouzené relace; pro ostatní předané studie počítá páry PtID/HypoEventID a osoby.

**Účinky, chyby a čas:** Čte celou tabulku do paměti, bez časového přiřazení labelů. MiniDose páry neořezává, ID osob ořezává; prázdný pár se může započíst.

**Návaznosti a ověření:** Primární početní kontrola PSO1/MiniDose. Ověřena deduplikace, odlišná práce s mezerami a žádné přepisování labelu.


<a id="symbol-11e6d7827de619e3"></a>

### `_npz_bytes`

Identita `SYMBOL-11e6d7827de619e3`.

```python
_npz_bytes(arrays: Mapping[str, np.ndarray]) -> bytes
```

Serializuje předaná NumPy pole do komprimovaného NPZ v paměti.

**Účinky, chyby a čas:** Čisté bajty, bez validace struktury a klinického původu.

**Návaznosti a ověření:** _save_normalized; původní funkce provedena v testu cache.


<a id="symbol-55b81194f36d4d41"></a>

### `_save_normalized`

Identita `SYMBOL-55b81194f36d4d41`.

```python
_save_normalized(path: Path, arrays: Mapping[str, np.ndarray]) -> None
```

Zapíše NPZ přes společný verified_atomic_write.

**Účinky, chyby a čas:** Zápis jednoho souboru, záloha při přepsání, chyby propaguje. Není transakcí s JSON souhrnem.

**Návaznosti a ověření:** Primární ingest; skutečné zápisy pouze pod dokumentační složkou.


<a id="symbol-0af5f02e302fb28e"></a>

### `_load_normalized`

Identita `SYMBOL-0af5f02e302fb28e`.

```python
_load_normalized(path: Path) -> dict[str, np.ndarray]
```

Načte všechna pole NPZ s allow_pickle=False jako kopie.

**Účinky, chyby a čas:** Čtení, samo neporovnává SHA ani povinné klíče. Tyto otisky kontroluje až reprodukční orchestrace.

**Návaznosti a ověření:** Samostatně původní cache větev ověřila správné i nesprávné logické a souborové hashe.


<a id="symbol-41ceeae22cbb8bdf"></a>

### `_source_surface`

Identita `SYMBOL-41ceeae22cbb8bdf`.

```python
_source_surface(arrays_by_study: Mapping[str, Mapping[str, np.ndarray]]) -> dict
```

U každé zdrojové studie oddělí fit a kalibrační osoby, fitne sdruženou logistiku a jeden Plattův převod s rovnou vahou studií.

**Účinky, chyby a čas:** Učení v paměti, bez zápisu. Předpokládá použitelné role a obě zdrojové třídy; samo nevynucuje přesnou čtveřici studií.

**Návaznosti a ověření:** Main ověřuje názvy development studií. Skutečný malý fit 2 560 a kalibrace 1 280 řádků ověřeny.


<a id="symbol-92be93d2facbc391"></a>

### `_zero_shot_panel`

Identita `SYMBOL-92be93d2facbc391`.

```python
_zero_shot_panel(arrays: Mapping[str, np.ndarray], source: Mapping) -> dict
```

Na všech cílových příkladech bez cílového učení hodnotí zdrojový model; podpůrný výsledek vyžaduje AUROC ≥0,60, AUPRC/četnost ≥1,50 a správné krajní podporované pásmo.

**Účinky, chyby a čas:** Čisté metriky nad predikcemi, nemění formální bránu. Predikce předchází vlastní kontrole prázdna; sklearn nad prázdnou maticí vyvolá ValueError. Jedna neprázdná třída vrátí nehodnotitelnost.

**Návaznosti a ověření:** Popisný výsledek. Ověřeny skutečný model, prázdno a kontrolovaná dvě pásma s výslovným náhradním prediktorem.


<a id="symbol-2f1895a2972a0af1"></a>

### `_absolute_confirmation`

Identita `SYMBOL-2f1895a2972a0af1`.

```python
_absolute_confirmation(study: str, arrays: Mapping[str, np.ndarray], source: Mapping) -> dict
```

Vyhradí šestnáct cílových kalibračních osob, ověří podporu osmi hodnoticích a dvaceti pozitivních oken; pak fitne ridge-Platt a vyhodnotí kalibrační bránu.

**Účinky, chyby a čas:** Nedostatek podpory vrací před predikcí jako insufficient_support. Dostatečná výhradně pozitivní evaluace nemá vlastní ochranu obou tříd a může vrátit AUROC NaN.

**Návaznosti a ověření:** Formální výzkumný průchod, nikoli serving. Ověřeny hraniční počty, izolace labelů i jednotřídní hodnocení.


<a id="symbol-b0ba50b11efd47ec"></a>

### `_markdown`

Identita `SYMBOL-b0ba50b11efd47ec`.

```python
_markdown(report: Mapping[str, object]) -> bytes
```

Vytvoří UTF-8 tabulky ingestu, absolutní kalibrace, zero-shot metrik, počtů podpory a doporučení.

**Účinky, chyby a čas:** Čisté bajty; zásadní chybějící klíče chybují. Pevná věta tvrdí popisný závěr NE i při předaném ANO; datum i metodická tvrzení jsou šablona.

**Návaznosti a ověření:** Skutečně vykreslen syntetický kladný popisný vstup a ověřen rozpor pevné věty s nadpisem.


<a id="symbol-c718fa3784ccb7d0"></a>

### `_verify_frozen_inputs`

Identita `SYMBOL-c718fa3784ccb7d0`.

```python
_verify_frozen_inputs(spec: Path, parent: Path) -> None
```

Ověří pevná SHA specifikace, rodičovské hypotézy a jedenácti datových tabulek.

**Účinky, chyby a čas:** Čte celé soubory pro hash, při odchylce RuntimeError; provádí se před ochranou labelu. Neporovnává význam parametrů JSON.

**Návaznosti a ověření:** Main primary i reproduce. Pořadí třinácti kontrol ověřeno s explicitními náhradními hash výsledky, žádné původní tabulky.


<a id="symbol-1d7a4aabd2ddd562"></a>

### `main`

Identita `SYMBOL-1d7a4aabd2ddd562`.

```python
main() -> None
```

Po ověření původu odmítne současný nekompatibilní label; zachovaná další větev řídí ledger/dodatek, chráněnou cache, source fit, čtyři absolutní a popisná hodnocení a reporty.

**Účinky, chyby a čas:** Současný main za ochranu neprojde. Primární ledger nemá O_EXCL; reprodukce kontroluje invarianty a případný dodatek, odmítne chybějící nebo změněnou cache. Dva reporty atomicky zvlášť, ne jedna transakce; sám neporovnává dva celé běhy.

**Návaznosti a ověření:** Celé tělo přečteno, samostatné původní ledger/cache AST větve ověřeny na nových souborech. Skutečný main pouze po current-label odmítnutí s náhradními SHA; serving/M4 False.
