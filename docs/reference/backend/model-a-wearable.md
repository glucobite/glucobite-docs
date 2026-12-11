# Model A-v2: úplná reference wearable ablace

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-a-wearable.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Prošlo 94 kontrol včetně celých čtyř fází na nových syntetických archivech, skutečných malých LightGBM fitů a původních 2 000/5 000 bootstrapů. Původní datasety/cache ani serving modely se nečetly. Negativní zkoušky výslovně měnily pouze dokumentační specifikaci a cache; fáze byly izolovaně načteny z původních těl se všemi cestami uvnitř dokumentace.


## `backend/scripts/model_a_v2_wearable_ablation.py` — celý modul


<a id="symbol-dd8afaec1cf89f8f"></a>

### `CadenceSpec`

Identita `SYMBOL-dd8afaec1cf89f8f`.

```python
CadenceSpec()
```

Frozen dataclass nese verzi, nominální krok, lagy, historii, tolerance cíle/lagů, mezery a session default 30 minut.

**Účinky, chyby a čas:** Pouze kontejner; konstruktor nevynucuje kladnost ani konzistenci parametrů. Dvě používané konstantní konfigurace popisuje kapitola dat.

**Návaznosti a ověření:** _cgm_feature_names a _build_subject_samples; skutečně prověřeny obě časové osnovy.


<a id="symbol-fb11de130e0119bf"></a>

### `_file_sha256`

Identita `SYMBOL-fb11de130e0119bf`.

```python
_file_sha256(path: Path) -> str
```

Čte soubor po 8 MiB a vrátí SHA-256 jako velký hex bez prefixu.

**Účinky, chyby a čas:** Read-only, chybějící soubor nebo přístup propaguje. Sám hash s ničím neporovná.

**Návaznosti a ověření:** Specifikace, ledger, reporty a reprodukce; skutečné syntetické soubory i devět historických agregovaných artefaktů hashovány.


<a id="symbol-aaacf3d0169ccad8"></a>

### `_content_hash`

Identita `SYMBOL-aaacf3d0169ccad8`.

```python
_content_hash(value: Mapping[str, Any]) -> str
```

Rekurzivně převede NumPy typy a spočte malý sha256 s prefixem z kompaktního JSON se setříděnými klíči.

**Účinky, chyby a čas:** Čisté; neodstraňuje předaný content_sha256 a neodmítá automaticky NaN/inf. Volající jej počítají před přidáním tohoto pole.

**Návaznosti a ověření:** Stage 1/2, audit, vývoj a ledger; stabilita při změně pořadí klíčů ověřena.


<a id="symbol-4216978ab2b119b7"></a>

### `_read_json`

Identita `SYMBOL-4216978ab2b119b7`.

```python
_read_json(path: Path) -> dict[str, Any]
```

Načte celý UTF-8 JSON a vrátí dekódovaný objekt, anotovaný jako dict.

**Účinky, chyby a čas:** Čtení, bez vlastní kontroly schématu či hashů; chyby parseru propouští.

**Návaznosti a ověření:** Všechny fáze a report; skutečné nové JSON soubory načteny.


<a id="symbol-e68171cd1cc42a1d"></a>

### `_json_safe`

Identita `SYMBOL-e68171cd1cc42a1d`.

```python
_json_safe(value: Any) -> Any
```

Rekurzivně převede klíče map na text, tuple/list na list, NumPy scalar na Python hodnotu a ndarray na seznamy.

**Účinky, chyby a čas:** Čisté, nevytváří z NaN konečné číslo; nepodporovaný jiný objekt vrátí beze změny a pozdější JSON může selhat.

**Návaznosti a ověření:** Obsahový hash a zápis; NumPy skaláry/pole skutečně ověřeny.


<a id="symbol-fb309c1fa8c4c0de"></a>

### `_write_json`

Identita `SYMBOL-fb309c1fa8c4c0de`.

```python
_write_json(path: Path, value: Mapping[str, Any]) -> None
```

Převede hodnoty, vytvoří kanonický JSON a předá společnému verified_atomic_write.

**Účinky, chyby a čas:** Zápis jednoho artefaktu s ověřením bajtů, bez transakce více souborů nebo kontroly jednorázovosti.

**Návaznosti a ověření:** Všechny fáze; skutečné soubory vznikaly jen v dokumentaci.


<a id="symbol-ed85116f7dfe979f"></a>

### `_source_identity`

Identita `SYMBOL-ed85116f7dfe979f`.

```python
_source_identity(path: Path) -> dict[str, Any]
```

Najde přesnou relativní cestu v souborovém seznamu strukturálního manifestu a vrátí cestu, deklarovanou velikost a sample SHA.

**Účinky, chyby a čas:** Čte manifest, nikoli obsah zdrojového datasetu pro nové ověření; nenalezený záznam StopIteration, cesta mimo RAW_ROOT ValueError.

**Návaznosti a ověření:** _stage1_spec. Původní helper použit na novém manifestu pěti syntetických vstupů.


<a id="symbol-cb62f82c54977839"></a>

### `_datetime_seconds`

Identita `SYMBOL-cb62f82c54977839`.

```python
_datetime_seconds(value: str, formats: Sequence[str]) -> float
```

Zkusí zadané strptime formáty, první shodě připojí UTC a vrátí epochové sekundy.

**Účinky, chyby a čas:** Čisté, po vyčerpání formátů ValueError. Nenahrazuje znalost skutečného lokálního pásma.

**Návaznosti a ověření:** D1 CGM; ověřen začátek epochy i chybný formát.


<a id="symbol-ac72898656446d44"></a>

### `_seconds_of_day`

Identita `SYMBOL-ac72898656446d44`.

```python
_seconds_of_day(values: pd.Series) -> pd.Series
```

Z pandas textu regexem vytáhne hodiny, minuty a zlomkové sekundy a vrátí h×3600+m×60+s.

**Účinky, chyby a čas:** Čisté, nenalezený vzor dává NaN. Vzor není úplnou validací hodin a může přijmout 25:70:00 jako 94 200 sekund.

**Návaznosti a ověření:** Racial CGM/kontext a časový audit; tento okraj přímo ověřen.


<a id="symbol-e298e1e306d56b31"></a>

### `_physical`

Identita `SYMBOL-e298e1e306d56b31`.

```python
_physical(values: np.ndarray, low: float, high: float) -> np.ndarray
```

Převede vektor na float, ponechá jen konečné hodnoty uvnitř uzavřeného rozsahu, ostatní nahradí NaN.

**Účinky, chyby a čas:** Čisté nové pole, bez změny délky a bez klinické interpretace hranic.

**Návaznosti a ověření:** Agregace kontextu; oba kraje a hodnoty mimo skutečně ověřeny.


<a id="symbol-fb2f363260f6b42d"></a>

### `_linear_slope`

Identita `SYMBOL-fb2f363260f6b42d`.

```python
_linear_slope(times_seconds: np.ndarray, values: np.ndarray) -> float
```

Spočte OLS sklon konečných hodnot proti minutám od prvního vybraného času.

**Účinky, chyby a čas:** Čisté; méně než dvě hodnoty či nulový časový rozptyl NaN. Samostatně nefiltruje neplatné časy; zajišťuje je volající.

**Návaznosti a ověření:** CGM sklon i kontext; přesný dvoubodový příklad a singleton prověřeny.


<a id="symbol-d4be6eb53bb4c201"></a>

### `_aggregate_values`

Identita `SYMBOL-d4be6eb53bb4c201`.

```python
_aggregate_values(times_seconds: np.ndarray, values: np.ndarray, decision_at: float, *, low: float, high: float) -> tuple[float, float, float, int]
```

Z bodů v uzavřeném okně t−1800 až t s platným časem a hodnotou vrátí mean, populační std, sklon/min a počet.

**Účinky, chyby a čas:** Čisté, prázdné okno tři NaN a nula. Duplicity ani nepravidelnou hustotu nevyvažuje.

**Návaznosti a ověření:** Physio mapper; oba časové kraje a vyloučení budoucnosti přímo ověřeny.


<a id="symbol-d0403a77ba352d03"></a>

### `_empty_context`

Identita `SYMBOL-d0403a77ba352d03`.

```python
_empty_context(count: int) -> dict[str, np.ndarray]
```

Vytvoří 13 numerických polí NaN a pět nulových float příznaků dostupnosti zadané délky.

**Účinky, chyby a čas:** Čisté nové mapy a pole; zápornou velikost odmítne NumPy.

**Návaznosti a ověření:** Join i chybějící kontext builderu; uchování vzorků bez kontextu ověřeno.


<a id="symbol-0d912880f05d0c10"></a>

### `_rolling_feature`

Identita `SYMBOL-0d912880f05d0c10`.

```python
_rolling_feature(decision_times: np.ndarray, context_times: np.ndarray, context_values: np.ndarray, *, low: float, high: float) -> tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]
```

Stabilně seřadí proud, filtruje fyzikální rozsah a bisekcí pro každé rozhodnutí vybere 30 minut včetně obou krajů; vrátí mean/std/slope/flag pole.

**Účinky, chyby a čas:** Čisté; žádné platné hodnoty znamenají NaN/flag0, jediný bod std 0 a sklonNaN/flag1. Budoucí body nezahrne.

**Návaznosti a ověření:** _context_from_continuous; původní rolling výpočty provedeny na všech syntetických adaptérech.


<a id="symbol-04a26545f1b09d2c"></a>

### `_context_from_continuous`

Identita `SYMBOL-04a26545f1b09d2c`.

```python
_context_from_continuous(decision_times: np.ndarray, context_times: np.ndarray, raw: Mapping[str, np.ndarray]) -> dict[str, np.ndarray]
```

Pro rodiny HR/activity/EDA/temperature/sleep vytvoří kontextové vektory se zvláštními rozsahy; spánek ukládá jen jako průměrný podíl a flag.

**Účinky, chyby a čas:** Čisté. Chybějící rodina zůstane NaN/0, nevyřadí CGM. Nemá samostatný údaj skutečného doručení senzoru.

**Návaznosti a ověření:** D1NAMO a Racial; kauzalita, chybějící spánek/tep a zachování počtu oken ověřeny.


<a id="symbol-9ef7f8d812cf6cb9"></a>

### `_nearest_indices`

Identita `SYMBOL-9ef7f8d812cf6cb9`.

```python
_nearest_indices(times: np.ndarray, wanted: np.ndarray, *, tolerance_seconds: float) -> np.ndarray
```

V seřazené neprázdné časové řadě najde nejbližší index v toleranci, při shodě vzdálenosti dřívější, mimo toleranci −1.

**Účinky, chyby a čas:** Čisté; prázdná řada nemá vlastní ochranu a při neprázdném dotazu IndexError. Nepřevzorkovává ani neinterpoluje.

**Návaznosti a ověření:** CGM lagy a cíl; ověřena shoda vzdáleností, tolerance i prázdná hranice.


<a id="symbol-c2cdfa0c8eff51d0"></a>

### `_deduplicate_series`

Identita `SYMBOL-c2cdfa0c8eff51d0`.

```python
_deduplicate_series(times: Sequence[float], values: Sequence[float]) -> tuple[np.ndarray, np.ndarray]
```

Spojí časy/hodnoty do DataFrame, odstraní NaN/inf a hodnoty mimo 0,5–40 mmol/l, stabilně seřadí a ponechá poslední platný řádek daného času.

**Účinky, chyby a čas:** Čisté výstupní float pole. Délkový nesoulad odmítne pandas; následný context builder vyžaduje již takto očistěný vstup.

**Návaznosti a ověření:** Všichni CGM adaptéři; ověřen výběr poslední hodnoty a vyřazení neplatné.


<a id="symbol-2d000476ece2ad35"></a>

### `_cgm_feature_names`

Identita `SYMBOL-2d000476ece2ad35`.

```python
_cgm_feature_names(spec: CadenceSpec) -> tuple[str, ...]
```

Vrátí názvy lagů a jedenácti souhrnů historie, sklonu, delt, proxy akcelerace, počtu a mezery.

**Účinky, chyby a čas:** Čisté, konkrétní konfigurace dávají 18 nebo 16 položek; sám neověřuje obsah CadenceSpec.

**Návaznosti a ověření:** Matice builderu a modelů, úplné vzorce v datové kapitole; oba počty ověřeny.


<a id="symbol-ae297b69516c9fff"></a>

### `_build_subject_samples`

Identita `SYMBOL-ae297b69516c9fff`.

```python
_build_subject_samples(*, source: str, subject: str, times: Sequence[float], values_mmol: Sequence[float], cadence: CadenceSpec, context: Mapping[str, np.ndarray] | None) -> pd.DataFrame
```

Očistí CGM, ověří případné zarovnání kontextu, rozdělí session, najde lagy/cíl, ověří historii a cestu a vrátí DataFrame příznaků a metadat.

**Účinky, chyby a čas:** Čisté. Kontext při nesouladu délek/pořadí/duplicit ValueError; krátký nebo nepoužitelný vstup prázdná tabulka. Cíl je 30 minut v toleranci, rapid≥0,10, L1<3,9/L2<3,0. Numerika float32, čas není zúžen.

**Návaznosti a ověření:** Všechny tři loadery; původní obě cadence, metadata, budoucí izolace a odmítnutí nesouladu skutečně ověřeny. Podrobné podmínky v kapitole dat.


<a id="symbol-09b28311699a96bb"></a>

### `_d1_cgm`

Identita `SYMBOL-09b28311699a96bb`.

```python
_d1_cgm() -> dict[str, tuple[np.ndarray, np.ndarray]]
```

Načte přesně devět klinických ZIP CSV osob 001–009, vezme jen type cgm a platné hodnoty 0,5–40 mmol/l s UTC označeným časem.

**Účinky, chyby a čas:** Čte ZIP bez extrakce. Chybný konkrétní řádek přeskočí, chybějící člen či nečitelný archiv selže. Neřadí a nededuplikuje zde.

**Návaznosti a ověření:** Loader a audit D1; všech devět nových členů skutečně přečteno, pět záměrně bez řádků.


<a id="symbol-3e6a32f92d061be1"></a>

### `_d1_context`

Identita `SYMBOL-3e6a32f92d061be1`.

```python
_d1_context() -> dict[str, tuple[np.ndarray, dict[str, np.ndarray]]]
```

Ze všech _Summary.csv v senzorovém ZIP čte pět sloupců, parsuje čas day-first UTC, spojí části osoby a stabilně seřadí.

**Účinky, chyby a čas:** Čtení bez extrakce; neplatný čas vyřadí a číslo převede NaN. ID bere z druhé části cesty; strukturu jiných exportů negeneralizuje.

**Návaznosti a ověření:** D1 loader a audit; skutečný nový ZIP se čtyřmi osobami použit.


<a id="symbol-835dedfcd6b47489"></a>

### `_d1_context.lambda#1`

Identita `SYMBOL-835dedfcd6b47489`.

```python
lambda info
```

Klíč názvu ZIP člena pro stabilní pořadí Summary souborů.

**Účinky, chyby a čas:** Čistý callback, bez obsahové kontroly.

**Návaznosti a ověření:** Syntetický adaptér provedl původní řazení.


<a id="symbol-ee34c62b289af663"></a>

### `_d1_context_time_diagnostics`

Identita `SYMBOL-ee34c62b289af663`.

```python
_d1_context_time_diagnostics() -> dict[str, int]
```

Znovu projde všechny Summary soubory, čte jen Time a vrátí počet řádků a neparsovatelných timestampů.

**Účinky, chyby a čas:** Čtení, neověřuje CGM časy ani fyzikální hodnoty senzorů.

**Návaznosti a ověření:** D1 causal audit; syntetických 196 časů bez chyby.


<a id="symbol-df79ada19fc942d8"></a>

### `_d1_context_time_diagnostics.lambda#1`

Identita `SYMBOL-df79ada19fc942d8`.

```python
lambda info
```

Řadí Summary členy podle úplného názvu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí časového auditu.


<a id="symbol-5d90dc83cb2e916c"></a>

### `load_d1namo_samples`

Identita `SYMBOL-5d90dc83cb2e916c`.

```python
load_d1namo_samples() -> pd.DataFrame
```

Spojí oba D1 zdroje po osobách, očistí CGM, přiřadí kontext v minulých 30 minutách a použije pětiminutový builder.

**Účinky, chyby a čas:** Čte ZIP a počítá, nezapisuje. Bez senzorové osoby zachová NaN/0; tabulky osob spojí.

**Návaznosti a ověření:** Development; původní loader vytvořil 148 syntetických oken čtyř osob.


<a id="symbol-8e689ae91afc12ae"></a>

### `_racial_cgm`

Identita `SYMBOL-8e689ae91afc12ae`.

```python
_racial_cgm() -> dict[str, tuple[np.ndarray, np.ndarray]]
```

Čte požadované čtyři pipe sloupce s textovým PtID, tvoří relativní denní sekundy a dělí glukózu 18; vrátí mapu osob na pole.

**Účinky, chyby a čas:** Čtení celé tabulky; odstraní chybějící ID/čas/hodnotu, fyzikální rozsah a duplicity řeší pozdější helper.

**Návaznosti a ověření:** Racial loader/audit; původní syntetický vstup zachoval ID s úvodními nulami.


<a id="symbol-e59f8d2bb8f611c5"></a>

### `_racial_context`

Identita `SYMBOL-e59f8d2bb8f611c5`.

```python
_racial_context(*, chunksize: int=250000) -> dict[str, tuple[np.ndarray, dict[str, np.ndarray]]]
```

Po blocích default 250000 řádků čte ID/čas/teplotu/GSR/Sleep/METs, spojí data po osobách a setřídí čas.

**Účinky, chyby a čas:** Čtení, hodnoty float32; Sleep přijme lowercase true/false bez ořezu. Odstraní jen chybějící ID/čas; fyzikální filtry jsou později.

**Návaznosti a ověření:** Loader/audit; původní průchod s chunksize13 a1000 dal totožné výsledky.


<a id="symbol-c77d7cb34304a8b9"></a>

### `_racial_time_diagnostics`

Identita `SYMBOL-c77d7cb34304a8b9`.

```python
_racial_time_diagnostics() -> dict[str, int]
```

Čte časové sloupce obou Racial tabulek a sčítá NaN po výpočtu relativních sekund.

**Účinky, chyby a čas:** Čtení celých sloupců, bez chunkingu a bez ověření hodinových rozsahů.

**Návaznosti a ověření:** Stage1; nulová parsovací chyba není záruka fyzikálně správného času, samostatný 25:70 okraj prověřen.


<a id="symbol-71d9e04a0f869f21"></a>

### `load_racial_samples`

Identita `SYMBOL-71d9e04a0f869f21`.

```python
load_racial_samples() -> pd.DataFrame
```

Očistí CGM, připojí historický senzorový kontext a použije samostatnou patnáctiminutovou feature konfiguraci.

**Účinky, chyby a čas:** Čte a počítá, žádný pooling s pětiminutovými maticemi, nic nezapisuje.

**Návaznosti a ověření:** Development; 76 syntetických oken, neznámý tep a dostupný spánek ověřeny.


<a id="symbol-08e8bd31d9b6730a"></a>

### `_physio_context`

Identita `SYMBOL-08e8bd31d9b6730a`.

```python
_physio_context(obj: Mapping[str, Any]) -> dict[str, float]
```

Z jednoho objektu vytvoří agregáty E4 HR/EDA/TEMP a Zephyr Activity; pro chybějící HR strukturu použije Zephyr HR.

**Účinky, chyby a čas:** Čisté. Existující ale neplatný E4 proud nevyvolá fallback. Spánek NaN/0; filter měřicího času≤rozhodnutí není důkaz času doručení.

**Návaznosti a ověření:** Physio loader; E4 přednost, fallback jen při chybění a neplatný primární proud skutečně ověřeny.


<a id="symbol-ea19af403e591d7c"></a>

### `_physio_context.stream`

Identita `SYMBOL-ea19af403e591d7c`.

```python
stream(group: str, name: str, value: str) -> tuple[np.ndarray, np.ndarray] | None
```

Vrátí dvojici časů převedených na sekundová čísla a float hodnot z vyžádaného group/name/value, nebo None při chybějící struktuře.

**Účinky, chyby a čas:** Čisté, nesrovnává délky a obecné převodní chyby propaguje. NaT se přes int64 mění na sentinel.

**Návaznosti a ověření:** Vnořený helper Physio mapperu; původní větve proběhly na námi vytvořených mapách.


<a id="symbol-bc355f0c9b9e2a16"></a>

### `_iter_physio_objects`

Identita `SYMBOL-bc355f0c9b9e2a16`.

```python
_iter_physio_objects() -> Iterable[tuple[str, str, Mapping[str, Any]]]
```

Řadí vnější *_processed.zip členy a vnitřní .pkl, čte je přes společný SegmentReader a yieldne osobu/název/deserializovaný objekt.

**Účinky, chyby a čas:** Read-only bez diskové extrakce; vyžaduje uložený vnější ZIP člen a důvěryhodný pickle obsah. Deserializuje celý objekt i pro časový audit.

**Návaznosti a ověření:** Physio loader/audit; skutečný vnořený syntetický ZIP obsahoval 196 vlastních objektů. Původní výzkumný archiv neotevřen.


<a id="symbol-85055b35d80159d0"></a>

### `_iter_physio_objects.lambda#1`

Identita `SYMBOL-85055b35d80159d0`.

```python
lambda item
```

Klíč filename pro pořadí vnějších ZIP členů.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Pořadí osob iteratoru.


<a id="symbol-bb87780c4b0ac234"></a>

### `_iter_physio_objects.lambda#2`

Identita `SYMBOL-bb87780c4b0ac234`.

```python
lambda info
```

Klíč filename pro pořadí vnitřních pickle členů.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní čtení oken před pozdějším časovým řazením.


<a id="symbol-4cba5cc38c7fb08c"></a>

### `load_physio_samples`

Identita `SYMBOL-4cba5cc38c7fb08c`.

```python
load_physio_samples() -> pd.DataFrame
```

Z objektů převede Timestamp a glucose/18, platné hodnoty spojí s kontextem, seřadí po osobách a použije pětiminutový builder.

**Účinky, chyby a čas:** Čte všechny objekty, každých 1000 vypíše průběh. Duplicitní zarovnané časy může builder odmítnout; chybějící kontext nevyřazuje.

**Návaznosti a ověření:** Confirm; původní loader dal 148 syntetických oken. Při reproduce nahrazen funkcí, která by selhala při jakémkoli znovuotevření.


<a id="symbol-5f274cd6ce1e2ac0"></a>

### `load_physio_samples.lambda#1`

Identita `SYMBOL-5f274cd6ce1e2ac0`.

```python
lambda item
```

Řadí trojice CGM/kontextu podle rozhodovacího času.

**Účinky, chyby a čas:** Čistý callback, zachovává vzájemné zarovnání hodnot a kontextu.

**Návaznosti a ověření:** Před vytvořením polí pro builder.


<a id="symbol-b90abb0d70597bbc"></a>

### `_causal_window_counts`

Identita `SYMBOL-b90abb0d70597bbc`.

```python
_causal_window_counts(decisions: np.ndarray, context_times: np.ndarray) -> tuple[int, int, int]
```

Pro každé rozhodnutí spočte počet kontextových bodů v uzavřeném minulém 30min okně a počty pokrytých oken.

**Účinky, chyby a čas:** Čisté, kontrola vybraného posledního bodu proti budoucnosti může AssertionError. Chybějící kontext vrací všechna rozhodnutí/0/0.

**Návaznosti a ověření:** Audity spojovaných proudů D1/Racial; přesné obě hranice a budoucí bod ověřeny.


<a id="symbol-3ee362d9122ba9a5"></a>

### `audit_d1namo_causality`

Identita `SYMBOL-3ee362d9122ba9a5`.

```python
audit_d1namo_causality() -> dict[str, Any]
```

Načte CGM i kontext, počítá kauzální okna po osobách a připojí zvláštní diagnostiku časů Summary.

**Účinky, chyby a čas:** Read-only, žádná MAE. CGM hodnoty jsou přesto načítány pro očistu, ne pouze hlavičky časů; violations položky zůstávají 0 pokud helper nevyhodí výjimku.

**Návaznosti a ověření:** Stage1; původní audit na nových ZIP skutečně proběhl.


<a id="symbol-08e9334f7a78fdf1"></a>

### `audit_racial_causality`

Identita `SYMBOL-08e9334f7a78fdf1`.

```python
audit_racial_causality() -> dict[str, Any]
```

Načte oba Racial zdroje, kontroluje vybraná historická okna a připojí časové počty obou tabulek.

**Účinky, chyby a čas:** Read-only, bez outcome metrik. Audit kontroluje timestampy, nikoli reálné doručení údajů.

**Návaznosti a ověření:** Stage1; skutečný syntetický audit a hranice parseru doloženy.


<a id="symbol-f7fd760ac8d75bb7"></a>

### `audit_physio_causality`

Identita `SYMBOL-f7fd760ac8d75bb7`.

```python
audit_physio_causality() -> dict[str, Any]
```

Projede všechny Time proudy e4/zephyr a počítá body za Timestamp a chyby parsování, s výstupem po osobách.

**Účinky, chyby a čas:** Read-only přes úplnou deserializaci objektů. Chybu v těle okna zachytí, chybu iteratoru ne. windows_with_context kopíruje všechna okna; NaT bez proudů projde bez parse error.

**Návaznosti a ověření:** Stage1; původní audit zkoušel nulové porušení, dva budoucí body i NaT/prázdný proud. Tento audit sám neprokazuje přítomnost kontextu.


<a id="symbol-ec8868c39df2db68"></a>

### `_candidate_id`

Identita `SYMBOL-ec8868c39df2db68`.

```python
_candidate_id(panel: str, model_config: str) -> str
```

Spojí jméno panelu a konfigurace dvojitým podtržítkem.

**Účinky, chyby a čas:** Čisté, jména nevaliduje.

**Návaznosti a ověření:** Čtyři kandidáti, výběr a pozdější split ID.


<a id="symbol-9cd6ddd854102b27"></a>

### `_stage1_spec`

Identita `SYMBOL-9cd6ddd854102b27`.

```python
_stage1_spec(causal_sha: str) -> dict[str, Any]
```

Vytvoří zmrazenou mapu zdrojových identit, obou cadence, všech kontextů, čtyř kandidátů, splitů, metrik, bran a guardrails; připojí obsahový hash.

**Účinky, chyby a čas:** Čte strukturální manifest a hash vlastního skriptu; sám nic nezapisuje. Licenční věty jsou pevná metadata, ne nový právní audit.

**Návaznosti a ověření:** run_stage1; původní sestavení spec použito ve všech čtyřech syntetických fázích.


<a id="symbol-46762441eeb122e2"></a>

### `run_stage1`

Identita `SYMBOL-46762441eeb122e2`.

```python
run_stage1() -> None
```

Bez existujícího open ledgeru provede tři audity, vždy zapíše causal manifest a jen při nulových porušeních/parse errors Stage1 spec.

**Účinky, chyby a čas:** Read/write experimentálních cest. Nevyžaduje minimální počet oken a nelockuje atomicky existenci ledgeru. Nenulový audit RuntimeError po uložení manifestu.

**Návaznosti a ověření:** CLI stage1; plný syntetický průchod a odmítnutí po confirmu skutečně ověřeny.


<a id="symbol-408380bc4bfe5540"></a>

### `_subject_rank`

Identita `SYMBOL-408380bc4bfe5540`.

```python
_subject_rank(source: str, fold_id: str, subject: str) -> str
```

Vrátí SHA hex z verze experimentu, zdroje, role fold a osoby.

**Účinky, chyby a čas:** Čisté deterministické pořadí, bez náhodného stavu a bez obsahu výsledků.

**Návaznosti a ověření:** Vnější i kalibrační osobní dělení.


<a id="symbol-a4ca8e7d5eb3ff84"></a>

### `_outer_folds`

Identita `SYMBOL-a4ca8e7d5eb3ff84`.

```python
_outer_folds(source: str, subjects: Sequence[str]) -> list[dict[str, Any]]
```

Očistí a hashově seřadí ID, vytvoří LOSO pro D1/Physio nebo nejvýše 5 skupin; z vnějšího train vyčlení ceil 20 % nejméně1 na kalibraci, zbytek na učení.

**Účinky, chyby a čas:** Čisté; méně než dvě model-train osoby ValueError. Nuly v metadata overlap jsou deklarace struktury, ne samostatné porovnání raw reference IDs.

**Návaznosti a ověření:** Skutečně prověřeno oddělení všech rolí, jediné validační použití osoby, vstupní pořadí a příliš malé populace.


<a id="symbol-acdbd9bd1d14d0a7"></a>

### `_outer_folds.lambda#1`

Identita `SYMBOL-acdbd9bd1d14d0a7`.

```python
lambda subject
```

Klíč hash zdroje/outer/osoby plus osoba pro vnější pořadí.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní vnější rozdělení bez výsledků CGM.


<a id="symbol-69a2a8b59b30c194"></a>

### `_outer_folds.lambda#2`

Identita `SYMBOL-69a2a8b59b30c194`.

```python
lambda subject
```

Klíč hash zdroje/aktuálního foldu/osoby plus osoba pro kalibrační výběr.

**Účinky, chyby a čas:** Čistý callback; hash role je odlišný od vnějšího dělení.

**Návaznosti a ověření:** Vyčlenění kalibrace pouze z nevalidačních osob.


<a id="symbol-768a498536073608"></a>

### `_fit_model`

Identita `SYMBOL-768a498536073608`.

```python
_fit_model(frame: pd.DataFrame, features: Sequence[str], params: Mapping[str, Any])
```

Vytvoří skutečný LGBMRegressor s předanými parametry a naučí jej na float32 zvolených příznacích a observed_mmol.

**Účinky, chyby a čas:** Učení v paměti, neukládá váhy. Chyby LightGBM/tvarů propaguje, sám nevaliduje osobní role.

**Návaznosti a ověření:** Dva modely každého foldu; plný syntetický development a confirm použily originální konfigurace i skutečnou knihovnu.


<a id="symbol-4ae3593b41b35cdf"></a>

### `_conformal_widths`

Identita `SYMBOL-4ae3593b41b35cdf`.

```python
_conformal_widths(observed: np.ndarray, predicted: np.ndarray) -> dict[float, float]
```

Vrátí 50/80/90% empirické higher kvantily absolutních chyb na kalibraci.

**Účinky, chyby a čas:** Čisté; nepoužívá dodatečný finite-sample rank ze společného conformal helperu. Prázdné chyby skončí výjimkou.

**Návaznosti a ověření:** Symetrické intervaly obou regresorů; explicitně ověřeno chyby 1..10 dávají 80% šířku 9.


<a id="symbol-8a06f0de7b21278d"></a>

### `_evaluate_candidate`

Identita `SYMBOL-8a06f0de7b21278d`.

```python
_evaluate_candidate(frame: pd.DataFrame, *, source: str, cadence_key: str, panel: str, model_config: str, bootstrap_replicates: int) -> tuple[dict[str, Any], pd.DataFrame]
```

Pro každý vnější fold naučí CGM-only i CGM+panel, na oddělené kalibraci získá šířky, predikuje validaci a spojí report/metadatovou tabulku.

**Účinky, chyby a čas:** Učení a výpočty, žádné diskové zápisy. Prázdná role ValueError, opakovaný validační sample ID AssertionError. Parametry a feature list bere z aktuálních konstant, ne přímo ze frozen JSON.

**Návaznosti a ověření:** Plné syntetické development/confirm, obě cadence a všechny čtyři kandidátní konfigurace skutečně provedeny.


<a id="symbol-782007f74878d47b"></a>

### `_hierarchical_bootstrap`

Identita `SYMBOL-782007f74878d47b`.

```python
_hierarchical_bootstrap(frame: pd.DataFrame, *, replicates: int, seed_key: str) -> dict[str, Any]
```

Agreguje chyby podle osoby/hodiny, převzorkuje osoby a jejich bloky, vrátí 95% CI relativního zlepšení a rozdílu MAE.

**Účinky, chyby a čas:** Čisté; seed zahrnuje roli i počet replik. Sčítá okna, nejde o nevážený osobní průměr. Prázdné hodnoty interval None; replicates počítá jen relativní zlepšení.

**Návaznosti a ověření:** Skutečných 5000/2000 opakování, přesné 50% zlepšení, −0,5mmol rozdíl, determinismus a nulová baseline ověřeny.


<a id="symbol-4d04a8cbd9f69686"></a>

### `_hierarchical_bootstrap.interval`

Identita `SYMBOL-4d04a8cbd9f69686`.

```python
interval(values: Sequence[float]) -> list[float] | None
```

Vrátí kvantily 2,5/97,5 % zaokrouhlené na 6 míst, pro prázdnou sekvenci None.

**Účinky, chyby a čas:** Čisté, další kontrola konečnosti není.

**Návaznosti a ověření:** Vnořená konverze obou bootstrapových sekvencí; původní hranice prázdných intervalů provedena.


<a id="symbol-4fbd2888ef4d6445"></a>

### `_slice_metrics`

Identita `SYMBOL-4fbd2888ef4d6445`.

```python
_slice_metrics(frame: pd.DataFrame) -> dict[str, Any]
```

Vrátí počet, obě MAE a jejich relativní zlepšení, pokrytí a šířky všech tří intervalů.

**Účinky, chyby a čas:** Čisté; MAE zaokrouhlí před zlepšením. Nulová baseline None; nula řádků jen n0. Pokrytí zahrnuje meze.

**Návaznosti a ověření:** Čtyři řezy souhrnu; přesné chyby/100% pokrytí a prázdné L2 ověřeny.


<a id="symbol-b81fc0515ee47de6"></a>

### `_summarize_predictions`

Identita `SYMBOL-b81fc0515ee47de6`.

```python
_summarize_predictions(frame: pd.DataFrame, *, bootstrap_replicates: int, seed_key: str) -> dict[str, Any]
```

Vytvoří overall, rapid, budoucí L1 a L2 metriky; bootstrap připojí jen k overall a rapid s odlišnými seed rolemi.

**Účinky, chyby a čas:** Čisté, očekává bool sloupce a kompletní predikční tabulku. Řezy se překrývají.

**Návaznosti a ověření:** Development i reprodukce confirm; původní souhrny obou velikostí bootstrapu provedeny.


<a id="symbol-14e66ba3792bc932"></a>

### `_dataset_diagnostics`

Identita `SYMBOL-14e66ba3792bc932`.

```python
_dataset_diagnostics(frame: pd.DataFrame) -> dict[str, Any]
```

Vrátí unikátní osoby, řádky, počty rapid/L1/L2 a průměr každého dostupnostního flagu v procentech.

**Účinky, chyby a čas:** Čisté; flagy znovu nevaliduje na 0/1, bez sloupců chyba.

**Návaznosti a ověření:** Vývojový report; skutečné diagnostiky obou syntetických zdrojů vytvořeny.


<a id="symbol-c8ad511d557ed971"></a>

### `_select_candidate`

Identita `SYMBOL-c8ad511d557ed971`.

```python
_select_candidate(results: Mapping[str, Mapping[str, Any]]) -> tuple[str, dict[str, Any]]
```

Porovná kandidáty všech zdrojů: preferuje bodovou overall bezpečnost všude, potom nejhorší a průměrné rapid zlepšení; při žádném bezpečném nejprve minimalizuje nejhorší exces.

**Účinky, chyby a čas:** Čisté. Tie deployable→shallow→ID. Prázdný rapid/None nemá fallback a může KeyError/TypeError. Vrací vítěze a evidenční rows; při eligible větvi rows nemusí být seřazený žebříček.

**Návaznosti a ověření:** Syntetický tie, fallback i None chyba ověřeny; plné dvě vývojové studie prošly.


<a id="symbol-c4e14286670f636b"></a>

### `_select_candidate.lambda#1`

Identita `SYMBOL-c4e14286670f636b`.

```python
lambda row
```

Klíč záporného minima/mean rapid zlepšení a preferencí panelu/konfigurace/ID v bezpečném poolu.

**Účinky, chyby a čas:** Čistý callback; hlavní hodnoty jsou bodové, ne CI.

**Návaznosti a ověření:** Predeklarovaný vývojový výběr.


<a id="symbol-38ec3448c3f7e1df"></a>

### `_select_candidate.lambda#2`

Identita `SYMBOL-38ec3448c3f7e1df`.

```python
lambda row
```

Před stejný klíč vloží nejhorší overall MAE exces pro případ žádného bezpečného kandidáta.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Výběr nejméně nevyhovujícího kandidáta není PASS brány.


<a id="symbol-60a5d0f57c6f3b9e"></a>

### `run_development`

Identita `SYMBOL-60a5d0f57c6f3b9e`.

```python
run_development() -> None
```

Vyžádá Stage1 a absenci open ledgeru, po jednom načte Racial a D1, vyhodnotí 4 kandidáty, vybere a atomicky zapíše development i Stage2 spec.

**Účinky, chyby a čas:** Učení a zápisy, gc mezi kroky. Z guardrails čte jen předčasné outcome metrics; obsahové/propojené hashe spec neověří. Příznaky/parametry bere z kódu.

**Návaznosti a ověření:** Celý původní tok skutečně proběhl na nových archivech; po open ledgeru odmítnut.


<a id="symbol-a070419fc1339b23"></a>

### `_write_prediction_cache`

Identita `SYMBOL-a070419fc1339b23`.

```python
_write_prediction_cache(frame: pd.DataFrame) -> None
```

Vybere 26 polí identit, časů, flagů, predikcí a mezí a zapíše UTF-8 CSV bez indexu s LF a12 významnými místy.

**Účinky, chyby a čas:** Zápis jednoho souboru verified_atomic_write; nezahrnuje kontextové matice ani váhy a neodmítá automaticky přepsání.

**Návaznosti a ověření:** Confirm, syntetická cache i její záměrná změna pro negativní zkoušku.


<a id="symbol-b53dfc4f1ea941b7"></a>

### `_read_prediction_cache`

Identita `SYMBOL-b53dfc4f1ea941b7`.

```python
_read_prediction_cache() -> pd.DataFrame
```

Načte CSV a vynutí textové identifikační sloupce source/subject/sample/block/fold.

**Účinky, chyby a čas:** Čtení, bez předchozího očekávaného SHA nebo vlastního invariantního auditu polí; zbývající typy odvodí pandas.

**Návaznosti a ověření:** Reprodukce; čtyři syntetické identity zachovány, změněná cache nebyla odmítnuta.


<a id="symbol-a0f01b0760a6e8f2"></a>

### `_gate`

Identita `SYMBOL-a0f01b0760a6e8f2`.

```python
_gate(summary: Mapping[str, Any]) -> dict[str, Any]
```

Vrátí PASS při rapid lowerCI≥10 % a>0 i overall upperCI≤0,05mmol; při chybějící/selhané safety FAIL, jinak INCONCLUSIVE.

**Účinky, chyby a čas:** Čisté, pracuje s již zaokrouhlenými CI a aktuálními konstantami. Interval coverage není brána.

**Návaznosti a ověření:** Všechny tři výsledky, rovnosti obou mezí a chybějící celkové CI skutečně ověřeny.


<a id="symbol-56c0649a81b9d092"></a>

### `_report_payload`

Identita `SYMBOL-56c0649a81b9d092`.

```python
_report_payload() -> dict[str, Any]
```

Načte cache, znovu spočte 5000 bootstrapy, čte specifikace/development/ledger/audit a vytvoří výsledný report s aktuálními hashi a guardrails.

**Účinky, chyby a čas:** Čtení a výpočty bez raw datasetu či fitu. Hashy zapisuje, neověřuje proti starým hodnotám; neprovádí globální audit jiných procesů.

**Návaznosti a ověření:** Původní syntetický report, bajtová reprodukce i přijetí změněné cache provedeny.


<a id="symbol-99233224a582e486"></a>

### `_markdown`

Identita `SYMBOL-99233224a582e486`.

```python
_markdown(report: Mapping[str, Any]) -> bytes
```

Vytvoří české UTF-8 bajty hlavních metrik, CI, kontextového coverage, auditu, výběru, hashů a pevných metodických/licenčních vět.

**Účinky, chyby a čas:** Čisté; některé nuly a tvrzení jsou konstantní text, ne nové ověření. Prázdná metrika dává pomlčku, None může zůstat doslovné.

**Návaznosti a ověření:** Původní renderer i bajtová shoda syntetické reprodukce skutečně ověřeny.


<a id="symbol-cf21aa4b388c7821"></a>

### `reproduce_reports`

Identita `SYMBOL-cf21aa4b388c7821`.

```python
reproduce_reports(*, json_path: Path=FINAL_JSON, md_path: Path=FINAL_MD) -> None
```

Sestaví nový payload, jednotlivě atomicky zapíše JSON a Markdown a vypíše verdikt/nové hashe.

**Účinky, chyby a čas:** Žádný raw Physio loader ani fit; čte také podpůrné JSON. Sám neporovná bajty s předchozími reporty ani očekávanou cache SHA.

**Návaznosti a ověření:** Skutečná dvojí syntetická reprodukce byla porovnána dokumentačním harness. Náhradní raw/fit funkce by při zavolání selhaly, nezavolaly se.


<a id="symbol-b7e19cd5ff5afd51"></a>

### `run_confirm`

Identita `SYMBOL-b7e19cd5ff5afd51`.

```python
run_confirm() -> None
```

Vyžádá Stage2 a nepřítomný ledger, zapíše open 1 před raw čtením, načte Physio, provede LOSO vybraného panelu/config, uloží cache a vytvoří reporty.

**Účinky, chyby a čas:** Učení/zápisy. Ledger není O_EXCL a po pozdějším selhání zůstane. Uložené hyperparametry/obsahový hash Stage2 nevynucuje; jména vyberou aktuální konstanty.

**Návaznosti a ověření:** Původní confirm měl 4osoby/148oken a8skutečných fitů; záměrně změněná syntetická spec nebyla odmítnuta, repeatconfirm ano.


<a id="symbol-7fe304930b079e12"></a>

### `parse_args`

Identita `SYMBOL-7fe304930b079e12`.

```python
parse_args() -> argparse.Namespace
```

Vrátí argparse Namespace jedné ze čtyř povinných subcommands; reproduce má vlastní --json/--md cesty.

**Účinky, chyby a čas:** CLI parser může SystemExit při chybě. Ostatní fáze nemají CLI volbu datových kořenů.

**Návaznosti a ověření:** main; statický přezkum celé definice, fáze ověřeny přímým voláním původních funkcí bez skutečného CLI na produkčních cestách.


<a id="symbol-e54f0121a3605291"></a>

### `main`

Identita `SYMBOL-e54f0121a3605291`.

```python
main() -> int
```

Podle args.stage zavolá stage1/development/confirm/reproduce a při úspěchu vrátí 0; neznámou interní hodnotu odmítne AssertionError.

**Účinky, chyby a čas:** Přebírá účinky zvolené fáze, nezachytává její chyby. Script entry převádí návrat na SystemExit.

**Návaznosti a ověření:** Samostatný výzkumný CLI, v dohledaných běhových serverových voláních není; testový modul jej importuje. V dokumentaci nevyvolán s původními cestami.
