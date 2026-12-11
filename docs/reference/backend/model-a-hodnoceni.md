# Model A: reference hodnocení a tvorby balíku

[Reference](../README.md) · [Matematika M4](../../medicina/model-a-hodnoceni.md) · [Artefakty a příkazy](../../vyvoj/model-a-artefakty.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Tři celé moduly, všechny vlastní třídy, funkce a callbacky. Automatické metody dataclass jsou vysvětleny u typu.

73/73 syntetických kontrol zkouší původní těla evaluatoru a vybrané formátovací helpery. Nevzniklo vyhodnocení pacientských dat ani nový trénovaný model; CLI, skutečná DB a klinické hodnocení se nespouštěly. Trénovací závislosti mají vlastní navazující reference.


## `backend/services/model_a_m4_evaluation.py` — celý modul


<a id="symbol-58bccea48ab6761e"></a>

### `ShadowEvaluationRow`

Identita `SYMBOL-58bccea48ab6761e`.

```python
ShadowEvaluationRow()
```

Frozen řádek offline exportu: uživatel, model/kontrakt/zdroj, časy, aktuální CGM, bod, 80/90%meze, stav/důvod, latence a pozorovaný cíl.

**Účinky, chyby a čas:** Dataclass bez I/O a vlastní validace; loader normalizuje hodnoty, přímý konstruktor tuto ochranu nemá.

**Návaznosti a ověření:** Původ decision_cgm musí doložit export; samotný typ jej neověřuje.


<a id="symbol-4c49f2c64e8249c7"></a>

### `ShadowEvaluationRow.available`

Identita `SYMBOL-4c49f2c64e8249c7`.

```python
available(self) -> bool
```

Ořízne status, převede na malá písmena a přijme available nebo ok.

**Účinky, chyby a čas:** Čistá property, nekontroluje přítomnost čísel ani způsobilost pokusu.

**Návaznosti a ověření:** Odlišná normalizace než is_eligible_shadow_attempt; synteticky ověřeno.


<a id="symbol-4cb896a31ef0d55f"></a>

### `EvaluatedPair`

Identita `SYMBOL-4cb896a31ef0d55f`.

```python
EvaluatedPair()
```

Frozen párový vzorek s původním řádkem, hodnotou persistence a volitelným sklonem; predikci a skutečnost čte z řádku.

**Účinky, chyby a čas:** Bez I/O a vlastní validace; párovost vytváří build_evaluated_pairs.

**Návaznosti a ověření:** Všechny bodové a intervalové metriky vycházejí z těchto párů.


<a id="symbol-8f1d86df84a6cd13"></a>

### `EvaluatedPair.rapid`

Identita `SYMBOL-8f1d86df84a6cd13`.

```python
rapid(self) -> bool
```

Vrátí známý absolutní sklon alespoň 0,10 mmol/l/min.

**Účinky, chyby a čas:** Čisté, při None False; rovnost hranici přijme.

**Návaznosti a ověření:** Rapid řez metrik a počet bloků podpory.


<a id="symbol-584e57747a14fa05"></a>

### `EvaluatedPair.hypo_observed`

Identita `SYMBOL-584e57747a14fa05`.

```python
hypo_observed(self) -> bool
```

Vrátí známé actual_cgm<3,9 mmol/l; při None False.

**Účinky, chyby a čas:** Čisté, rovnost 3,9 není hypo; jde o pozdější pozorování.

**Návaznosti a ověření:** Řez pokrytí a seskupení cílových nízkých bodů.


<a id="symbol-73aac525204fa9e8"></a>

### `parse_datetime`

Identita `SYMBOL-73aac525204fa9e8`.

```python
parse_datetime(value: str | None) -> datetime
```

Normalizuje Z, krátké offsety a délku zlomků na mikrosekundy; parsuje ISO a převede na UTC.

**Účinky, chyby a čas:** Bez I/O; naive čas odmítá ValueError, chybné texty propouští jako parserovou chybu.

**Návaznosti a ověření:** CSV oba hlavní časy a volitelné filled_at; zkoušeny offsety i přesnost.


<a id="symbol-6138c7452390f68a"></a>

### `_optional_datetime`

Identita `SYMBOL-6138c7452390f68a`.

```python
_optional_datetime(value: str | None) -> datetime | None
```

Prázdný/None text vrátí None, jinak parse_datetime.

**Účinky, chyby a čas:** Čisté, chyby neprázdného času nepohlcuje.

**Návaznosti a ověření:** actual_filled_at není nutně čas skutečného měření.


<a id="symbol-31450292926195b8"></a>

### `_optional_float`

Identita `SYMBOL-31450292926195b8`.

```python
_optional_float(value: str | None) -> float | None
```

Prázdné pole vrátí None, desetinnou čárku nahradí tečkou a převede float; nekonečné/NaN vrátí None.

**Účinky, chyby a čas:** Bez I/O; nečíselný neprázdný text vyvolá ValueError, fyziologický rozsah nevaliduje.

**Návaznosti a ověření:** Číselná pole exportu; chybějící hodnota není nula.


<a id="symbol-b1cbee3ee0fb03ed"></a>

### `load_shadow_csv`

Identita `SYMBOL-b1cbee3ee0fb03ed`.

```python
load_shadow_csv(path: Path) -> tuple[tuple[ShadowEvaluationRow, ...], str, dict]
```

Přečte bajty pro SHA, CSV UTF-8-sig a povinné sloupce; sestaví řádky, sloučí úplně shodné duplicity user/time a odlišné odmítne. Vrátí řádky a metadata schématu/počtů/otisku.

**Účinky, chyby a čas:** Čtení FS; chybějící soubor/sloupec, parser a konflikt se propouští. Druhé čtení předpokládá neměnný soubor; zdroj není v dedupe klíči.

**Návaznosti a ověření:** Aktuální DB dovoluje stejný čas dvou zdrojů; syntetický takový export je odmítnut.


<a id="symbol-0ab7231aeb5681fe"></a>

### `load_shadow_csv.lambda#1`

Identita `SYMBOL-0ab7231aeb5681fe`.

```python
lambda item
```

Klíč user_id, decision_at, sensor_source a model_id pro konečné pořadí.

**Účinky, chyby a čas:** Čistý callback, neslučuje zdroje.

**Návaznosti a ověření:** Deterministický CSV výstup.


<a id="symbol-1b2f2b72e71a32b7"></a>

### `_series_by_scope`

Identita `SYMBOL-1b2f2b72e71a32b7`.

```python
_series_by_scope(rows: Sequence[ShadowEvaluationRow]) -> dict[tuple[str, str], tuple[tuple[datetime, float], ...]]
```

Seskupí neprázdné decision_cgm podle user/source/time; při rozpětí hodnot nejvýše 1e−9 zachová první, jinak bod vynechá. Vrátí chronologické řady.

**Účinky, chyby a čas:** Čisté; nepřevádí trigger source na skutečný anchor_source.

**Návaznosti a ověření:** Historie pro výpočet sklonu v evaluaci.


<a id="symbol-4b46ad8e34f94a52"></a>

### `_ols_slope`

Identita `SYMBOL-4b46ad8e34f94a52`.

```python
_ols_slope(series: Sequence[tuple[datetime, float]], at: datetime, *, lookback: timedelta=timedelta(minutes=30)) -> float | None
```

Z řady vezme posledních 30min včetně rozhodnutí; vyžaduje tři body a rozpětí 15min, vypočte centrovaný lineární sklon nebo None.

**Účinky, chyby a čas:** Čisté, žádný samostatný limit sousední mezery. Očekává seřazenou řadu.

**Návaznosti a ověření:** Liší se od modelového sklonu s rozpětím 10min a mezerou 10min; odlišnost otestována.


<a id="symbol-cc41fccde6b5493f"></a>

### `build_evaluated_pairs`

Identita `SYMBOL-cc41fccde6b5493f`.

```python
build_evaluated_pairs(rows: Sequence[ShadowEvaluationRow]) -> tuple[EvaluatedPair, ...]
```

Pro dostupný řádek s bodem, actual a decision_cgm vytvoří pár; persistence=decision_cgm, sklon ze stejného user/source.

**Účinky, chyby a čas:** Bez I/O, model znovu nespouští; neměří kauzalitu externího decision_cgm.

**Návaznosti a ověření:** Podklad MAE, intervalů a podpory dat.


<a id="symbol-92fde396cdbc930d"></a>

### `_percentile`

Identita `SYMBOL-92fde396cdbc930d`.

```python
_percentile(values: Sequence[float], fraction: float) -> float | None
```

Na seřazených číslech lineárně interpoluje pozici (n−1)×q; prázdný vstup vrací None.

**Účinky, chyby a čas:** Čisté; není nearest-rank p95, volající předává příslušné q.

**Návaznosti a ověření:** Meze bootstrapu 2,5/97,5%; zkoušeny malé množiny.


<a id="symbol-d666258456bdbcc5"></a>

### `_session_day_key`

Identita `SYMBOL-d666258456bdbcc5`.

```python
_session_day_key(pair: EvaluatedPair) -> str
```

Vrátí textový klíč user, sensor_source a UTC datum decision_at.

**Účinky, chyby a čas:** Čisté; jeden člověk se dvěma zdroji vytvoří dva bloky.

**Návaznosti a ověření:** Bootstrap i rapid podpora; není skutečná senzorová session ani lokální kalendářní den.


<a id="symbol-9315387f6d46ab1f"></a>

### `_paired_metrics`

Identita `SYMBOL-9315387f6d46ab1f`.

```python
_paired_metrics(pairs: Sequence[EvaluatedPair], *, bootstrap_replicates: int, seed_key: str) -> dict
```

Spočte MAE na totožných párech a procentní zlepšení proti kladné chybě persistence. Při >=2blocích a replikacích>0 bootstrapuje bloky deterministickým SHA seedem, vrátí percentilové meze.

**Účinky, chyby a čas:** Čisté lokální random.Random; žádná změna globálního seed. Replikace s nulovou chybou persistence vynechá; výstupní čísla round 4.

**Návaznosti a ověření:** Matematika a příklad v kartě M4; tento interval není interval jednotlivé budoucí CGM.


<a id="symbol-ecc8319c4fe73770"></a>

### `_coverage`

Identita `SYMBOL-ecc8319c4fe73770`.

```python
_coverage(pairs: Sequence[EvaluatedPair], *, nominal: int) -> dict
```

Pro nominální 80/90 vybere správné meze, chybějící a překřížené vynechá z jmenovatele, inkluzivně počítá zásahy. Vrací počet, coverage/miscoverage a splnění pásma ±5procentních bodů.

**Účinky, chyby a čas:** Čisté; nepodporovaný nominal odmítne. Při n0 procenta/příslušný verdikt None.

**Návaznosti a ověření:** Celkový, rapid a hypo_observed řez; žádná imputace 90%mezí z80%.


<a id="symbol-0a97afdb49aa9bab"></a>

### `_coverage.get_interval#variant1`

Identita `SYMBOL-0a97afdb49aa9bab`.

```python
get_interval(row: ShadowEvaluationRow)
```

Lokální callback vrací řádkové interval_low a interval_high.

**Účinky, chyby a čas:** Čisté, používá se jen pro nominal 80.

**Návaznosti a ověření:** Přesný výběr uloženého 80%intervalu.


<a id="symbol-fcbc59cbc0caae31"></a>

### `_coverage.get_interval#variant2`

Identita `SYMBOL-fcbc59cbc0caae31`.

```python
get_interval(row: ShadowEvaluationRow)
```

Lokální callback vrací interval_90_low a interval_90_high.

**Účinky, chyby a čas:** Čisté, používá se jen pro nominal 90.

**Návaznosti a ověření:** Volitelné externí 90%sloupce potřebují doložený původ.


<a id="symbol-976a50f1c1f09e45"></a>

### `_interval_consistency`

Identita `SYMBOL-976a50f1c1f09e45`.

```python
_interval_consistency(pairs: Sequence[EvaluatedPair]) -> dict
```

Na párech s bodem a80%mezemi počítá uspořádání, zahrnutí bodu, šířky a podepsané odchylky. Invariant je neprázdná množina a všechna uspořádání/zahrnutí.

**Účinky, chyby a čas:** Čisté; invariant nevyžaduje zahrnutí skutečnosti. Překřížené meze se vykazují zvlášť.

**Návaznosti a ověření:** Schématická brána připravenosti a diagnostika serving obálky.


<a id="symbol-2d18e927f6e56ec4"></a>

### `_interval_consistency.average`

Identita `SYMBOL-2d18e927f6e56ec4`.

```python
average(values: Sequence[float]) -> float | None
```

Průměr neprázdné číselné sekvence zaokrouhlí na 4místa, jinak None.

**Účinky, chyby a čas:** Čistý vnořený helper.

**Návaznosti a ověření:** Výstupní souhrny šířek a odchylek.


<a id="symbol-f44268eb668cb7db"></a>

### `_calibration`

Identita `SYMBOL-f44268eb668cb7db`.

```python
_calibration(pairs: Sequence[EvaluatedPair]) -> dict
```

Sestaví coverage pro 80/90 a řezy overall, rapid, hypo_observed.

**Účinky, chyby a čas:** Čisté, neprovádí fit kalibrace ani změnu intervalů.

**Návaznosti a ověření:** Výsledky lze porovnat s pásmem, ale samy nemění m4_verdict.


<a id="symbol-59763620e5b7de3b"></a>

### `_independent_window_count`

Identita `SYMBOL-59763620e5b7de3b`.

```python
_independent_window_count(pairs: Sequence[EvaluatedPair]) -> int
```

Po user/source seřadí unikátní decision_at a greedy vybere první a další nejméně 60min po posledním vybraném.

**Účinky, chyby a čas:** Čisté; paralelní zdroje mohou tutéž hodinu započítat vícekrát.

**Návaznosti a ověření:** Podpora alespoň 500; název nezaručuje statistickou nezávislost.


<a id="symbol-613801fd6cfb4af0"></a>

### `_hypo_episode_count`

Identita `SYMBOL-613801fd6cfb4af0`.

```python
_hypo_episode_count(pairs: Sequence[EvaluatedPair]) -> int
```

Po user/source seřadí unikátní časy nízkých cílů; novou skupinu počítá při mezeře>=60min od předchozího nízkého bodu.

**Účinky, chyby a čas:** Čisté, neměří 15min trvání ani CGM pokrytí. I jediný nízký bod může vytvořit skupinu.

**Návaznosti a ověření:** Podpora alespoň 20; neslučovat s klinickým detektorem epizod.


<a id="symbol-06b6eb92c1a14c35"></a>

### `_p95`

Identita `SYMBOL-06b6eb92c1a14c35`.

```python
_p95(values: Iterable[float]) -> float | None
```

Vyfiltruje konečné latence, seřadí a vezme pořadí ceil(0,95×n), prázdné None.

**Účinky, chyby a čas:** Čisté; záporná konečná hodnota není odmítnuta, záporný vstup je odpovědnost exportu.

**Návaznosti a ověření:** Offline eligible latence a diagnostická mez 250ms.


<a id="symbol-d34e232c396c5c1c"></a>

### `empty_m4_report`

Identita `SYMBOL-d34e232c396c5c1c`.

```python
empty_m4_report(*, input_status: str, reason: str) -> dict
```

Sestaví úplný prázdný report s uvedeným stavem/důvodem, nulovou podporou a pevně NOT_EVALUATED/False.

**Účinky, chyby a čas:** Čisté, nezapisuje soubor ani nevyvolává automaticky chybu chybějícího vstupu.

**Návaznosti a ověření:** CLI může úspěšně vytvořit MISSING_SHADOW_EXPORT artefakt.


<a id="symbol-6c7c0a7440446219"></a>

### `evaluate_shadow_rows`

Identita `SYMBOL-6c7c0a7440446219`.

```python
evaluate_shadow_rows(rows: Sequence[ShadowEvaluationRow], *, input_status: str, input_reason: str, input_sha256: str | None, input_schema: Mapping[str, object], bootstrap_replicates: int) -> dict
```

Setřídí řádky, vytvoří páry, metriky, kalibraci, dostupnost a počty podpory. READY vyžaduje podpory 500/20/20 a schéma včetně 90%mezí/invariantu; jinak COLLECTING. Verdikt vždy NOT_EVALUATED a serving False.

**Účinky, chyby a čas:** Čisté, může být výpočetně náročné při bootstrapu. Eligible filtr porovnává celý reason a nenormalizovaný status; tagy a velikost písmen mohou měnit jmenovatel.

**Návaznosti a ověření:** 73 syntetických kontrol včetně 1650řádkové READY situace s neúspěšnou coverage; není klinické schválení.


<a id="symbol-c2d388470b443d50"></a>

### `evaluate_shadow_rows.lambda#1`

Identita `SYMBOL-c2d388470b443d50`.

```python
lambda item
```

Klíč user_id, decision_at a sensor_source pro stabilní chronologii.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí evaluatoru před agregací.


## `backend/scripts/model_a_m4_progress.py` — celý modul


<a id="symbol-4dc66a6db16a6f12"></a>

### `_sha`

Identita `SYMBOL-4dc66a6db16a6f12`.

```python
_sha(payload: bytes) -> str
```

Bytes převede na sha256: a malý hex digest.

**Účinky, chyby a čas:** Čisté; otisk obsahu není podpis vydavatele.

**Návaznosti a ověření:** Manifest a report; nezaměňovat formát s uppercase sha256_hex.


<a id="symbol-5886417e3ae13ee5"></a>

### `_fmt`

Identita `SYMBOL-5886417e3ae13ee5`.

```python
_fmt(value, digits: int=2) -> str
```

None vrací N/A; číslo formátuje na zadaný počet desetinných míst.

**Účinky, chyby a čas:** Čisté, typové chyby propouští.

**Návaznosti a ověření:** Lidská Markdown zpráva nesmí zaměnit chybějící číslo za nulu.


<a id="symbol-2a79ef0065a1c81f"></a>

### `_markdown`

Identita `SYMBOL-2a79ef0065a1c81f`.

```python
_markdown(report: Mapping, *, report_sha: str, manifest_sha: str) -> str
```

Z reportu a manifestu sestaví přehled podpory, párových metrik, coverage, provozních metrik, výhrad a otisků.

**Účinky, chyby a čas:** Čisté textové vykreslení, neprovádí nové statistické rozhodnutí ani I/O.

**Návaznosti a ověření:** Zkoušena prázdná zpráva a chybějící 90%interval; původní anglický export vysvětluje česká karta.


<a id="symbol-499b9b5b8e7cef45"></a>

### `main`

Identita `SYMBOL-499b9b5b8e7cef45`.

```python
main() -> int
```

Parsuje cesty/počet bootstrapů, načte CSV nebo vytvoří prázdný report při neexistenci; sestaví otisky a zapíše JSON, Markdown i manifest jednotlivě ověřeným atomickým zápisem.

**Účinky, chyby a čas:** Čte/zapisuje FS; záporné replikace odmítne, ostatní CSV chyby propouští. Tři soubory nejsou společná transakce. Defaultní cesty míří mimo dokumentaci, proto CLI zde nebylo spuštěno.

**Návaznosti a ověření:** Vývojářská kapitola uvádí všechny explicitní cesty; missing export není PASS ani nutně nenulový exit.


## `backend/scripts/train_model_a_bundle.py` — celý modul


<a id="symbol-865c2215dca17bd3"></a>

### `_normal_model_text`

Identita `SYMBOL-865c2215dca17bd3`.

```python
_normal_model_text(model) -> bytes
```

Booster serializuje model_to_string, sjednotí CRLF na LF a zakóduje UTF-8.

**Účinky, chyby a čas:** Čisté vůči FS, může propustit chybu modelové serializace.

**Návaznosti a ověření:** Stabilní text modelu před hashováním a stagingem.


<a id="symbol-9ca850251a22f810"></a>

### `main`

Identita `SYMBOL-9ca850251a22f810`.

```python
main() -> int
```

Načte argumenty a M3/M2 zprávy, porovná požadovaný hash s deklarací M3; načte AZT1D, vytvoří split a18příznaků, vyloučí holdout z fit vzorků, trénuje bod a7kvantilů a vloží frozen profil nebo legacy posuny. Stage uloží approved False balík.

**Účinky, chyby a čas:** Čtení datasetu/zpráv, výpočet a zápisy do registry_root; assert bez holdout průniku, nejméně 100fit vzorků. M3profil vyžaduje PASS. Nově spočtený split hash se samostatně neporovnává s požadovanou historickou deklarací; trained_at text zde není parserem validován.

**Návaznosti a ověření:** Trénink v tomto běhu neproveden. M2primarygate se kopíruje do provenience, nikoli samostatně vynucuje; stage není nasazení ani M5 schválení.
