# Model B: úplná reference volitelného kontextu

[Reference](../README.md) · [Výklad a souvislosti](../../medicina/model-b-kontext.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Společné dokumentační ověření adaptérů a kontextu má 100 syntetických kontrol, včetně nově vytvořených CSV, ZIP a malého Parquet souboru. Použita jsou původní těla funkcí a skutečná knihovna PyArrow. Skutečné osobní exporty, veřejné kohorty, DB, modelové učení a klinická validace v dokumentačním běhu použity nebyly.


## `backend/services/model_b_context.py` — celý modul


<a id="symbol-5367bf17e66d18bb"></a>

### `ContextObservation`

Identita `SYMBOL-5367bf17e66d18bb`.

```python
ContextObservation()
```

Neměnný záznam osoby, fyzického času, dostupnosti, poskytovatele a mapy realtime metrik.

**Účinky, chyby a čas:** Bez I/O a vlastní validace konečnosti; vnitřní mapa není hluboce neměnná.

**Návaznosti a ověření:** CSV loader vytváří, context_at filtruje a agreguje. Přímý konstruktor musí dodat stejně čisté hodnoty jako loader.


<a id="symbol-669fd92c21a107ca"></a>

### `NightlyContext`

Identita `SYMBOL-669fd92c21a107ca`.

```python
NightlyContext()
```

Neměnný záznam dokončeného spánku, dostupnosti, metrik, případného skutečného ingest času a významu dostupnosti.

**Účinky, chyby a čas:** Bez I/O a vlastní validace.

**Návaznosti a ověření:** U Oura se dostupnost rekonstruuje na fyzický konec, pozdější created_at zůstává samostatnou proveniencí.


<a id="symbol-96afccb6cebff0fa"></a>

### `ReadinessContext`

Identita `SYMBOL-96afccb6cebff0fa`.

```python
ReadinessContext()
```

Neměnný záznam místního dne připravenosti s dostupností, metrikami, ingestem a základním pravidlem času.

**Účinky, chyby a čas:** Bez I/O; konstruktorem se neověřuje vztah dne a časových pásem.

**Návaznosti a ověření:** Loader páruje readiness se spánkem stejného dne; context_at vybere dnes/včera v předaném pásmu.


<a id="symbol-7ba014204195c2a6"></a>

### `ContextBundle`

Identita `SYMBOL-7ba014204195c2a6`.

```python
ContextBundle()
```

Neměnný obal realtime, nočních a readiness položek a inventury souborů a diagnostiky.

**Účinky, chyby a čas:** Bez I/O a hluboké neměnnosti map.

**Návaznosti a ověření:** Prázdný balík je platný vstup; samotná absence kontextu nemá odmítat základní akci B.


<a id="symbol-059d30ff31ac174f"></a>

### `ContextSnapshot`

Identita `SYMBOL-059d30ff31ac174f`.

```python
ContextSnapshot()
```

Neměnný výsledek pro osobu a čas rozhodnutí: mapy hodnot, dostupnosti a původu.

**Účinky, chyby a čas:** Bez I/O a vlastní úplnostní validace; úplnost 19 názvů hlídá context_at.

**Návaznosti a ověření:** M1 kontextové příznaky a jejich auditní interpretace.


<a id="symbol-7dde4eb50dce3e0c"></a>

### `ContextSnapshot.model_vector`

Identita `SYMBOL-7dde4eb50dce3e0c`.

```python
model_vector(self) -> tuple[float, ...]
```

Vrátí 19 hodnot v přesném pořadí CONTEXT_FEATURE_NAMES, každou převede na float.

**Účinky, chyby a čas:** Čisté; NaN zachová, chybějící klíč vyvolá KeyError. Dostupnostní příznaky do tuple nepřidává.

**Návaznosti a ověření:** Stabilní vstup modelu; případné další masky musí přidat volající výslovně.


<a id="symbol-dadc5b1b79036d92"></a>

### `_parse_datetime`

Identita `SYMBOL-dadc5b1b79036d92`.

```python
_parse_datetime(value: str | None) -> datetime
```

Normalizuje ISO offset, vyžádá neprázdný čas s pásmem, zlomek upraví na mikrosekundy a vrátí UTC.

**Účinky, chyby a čas:** Čistý parser; prázdný, neplatný a bezpásmový čas vyvolá ValueError.

**Návaznosti a ověření:** Časy všech volitelných kontextových CSV; přítomný chybný soubor se nezamění za chybějící zařízení.


<a id="symbol-766af0ff836cde13"></a>

### `_float`

Identita `SYMBOL-766af0ff836cde13`.

```python
_float(value: str | None) -> float | None
```

Ořízne text, sjednotí desetinnou čárku a vrátí pouze konečné číslo.

**Účinky, chyby a čas:** Čistý parser; prázdné, nečíselné i nekonečné pole znamená None. Fyziologické meze nevynucuje.

**Návaznosti a ověření:** _metrics a CIQ hodnoty; odlišné chování od osobního _float.


<a id="symbol-57fb686a3429cb1b"></a>

### `_rows`

Identita `SYMBOL-57fb686a3429cb1b`.

```python
_rows(path: Path) -> list[dict[str, str]]
```

Načte celé UTF-8-sig CSV do seznamu slovníků.

**Účinky, chyby a čas:** Souborové čtení, chyby propouští, žádné zápisy.

**Návaznosti a ověření:** Volitelné kontextové exporty; čtení není streamováno po jednotlivých rozhodnutích.


<a id="symbol-70d5c707f360b8e1"></a>

### `_require_columns`

Identita `SYMBOL-70d5c707f360b8e1`.

```python
_require_columns(path: Path, required: set[str]) -> None
```

Zkontroluje množinu povinných hlaviček CSV a chybějící názvy vypíše ve ValueError.

**Účinky, chyby a čas:** Souborové čtení; řádky ani typy nevaliduje.

**Návaznosti a ověření:** Přítomný špatně strukturovaný export zastaví loader, absence celého souboru je dovolena.


<a id="symbol-e72bd54c8bd27145"></a>

### `_metrics`

Identita `SYMBOL-e72bd54c8bd27145`.

```python
_metrics(row: Mapping[str, str], mapping: Mapping[str, str]) -> dict[str, float]
```

Podle mapy názvů sloupců převede hodnoty a vynechá ty, jejichž parser vrátí None.

**Účinky, chyby a čas:** Čisté mapování, nevytváří chybějící metriky s nulou.

**Návaznosti a ověření:** Sjednocuje Garmin/Oura/Health Connect názvy na interní metriky.


<a id="symbol-82082b767b5b1375"></a>

### `load_optional_context_export`

Identita `SYMBOL-82082b767b5b1375`.

```python
load_optional_context_export(root: Path, *, subject_key: str) -> ContextBundle
```

Načte nalezené soubory šesti podporovaných typů, sjednotí poskytovatele, vyřadí zrcadlené CIQ metriky a vytvoří časové rekonstrukce Oura i diagnostiku.

**Účinky, chyby a čas:** Pouze čte CSV. Chybějící soubor je platný, chybná struktura/čas vyvolá chybu. Neznámou CIQ metriku spočte a přeskočí. Nevytváří otisk celého kontextového exportu.

**Návaznosti a ověření:** Osobní výzkum B a navazující kontextové pokusy. Přesné požadované sloupce a available_at předpoklady uvádí matematická karta.


<a id="symbol-a6269242892c9723"></a>

### `load_optional_context_export.lambda#1`

Identita `SYMBOL-a6269242892c9723`.

```python
lambda item
```

Klíč timestamp a source pro realtime položky.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí balíku, nikoli odstranění duplicit.


<a id="symbol-a5f4583d5553e1e9"></a>

### `load_optional_context_export.lambda#2`

Identita `SYMBOL-a5f4583d5553e1e9`.

```python
lambda item
```

Klíč period_end a source pro noční položky.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Pořadí dokončených spánkových záznamů.


<a id="symbol-5fa2f7c565ce825f"></a>

### `load_optional_context_export.lambda#3`

Identita `SYMBOL-5fa2f7c565ce825f`.

```python
lambda item
```

Klíč local_date a source pro readiness.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Pořadí záznamů podle místního data.


<a id="symbol-ae69c96f792462ac"></a>

### `_slope`

Identita `SYMBOL-ae69c96f792462ac`.

```python
_slope(points: Sequence[tuple[datetime, float]]) -> float | None
```

Spočte OLS sklon hodnot vůči minutám od prvního bodu.

**Účinky, chyby a čas:** Čistý výpočet; méně než dva body nebo nekladný časový rozptyl dává None. Nevyžaduje minimální rozpětí, nekontroluje mezery a nededuplikuje.

**Návaznosti a ověření:** Trend tepu, stresu, Body Battery a respirace; jednotka hodnoty za minutu.


<a id="symbol-86b9093da70a1944"></a>

### `_feature_payload`

Identita `SYMBOL-86b9093da70a1944`.

```python
_feature_payload(*, value: float | None, source: str | None, observed_at: datetime | None, available_at: datetime | None, ingested_at: datetime | None=None, availability_basis: str | None=None) -> tuple[float, bool, Mapping[str, str | None]]
```

Převede hodnotu na float nebo NaN, dostupnost nastaví podle value is not None a časy původu převede na UTC ISO Z.

**Účinky, chyby a čas:** Čistá funkce; NaN předaný přímo zůstane dostupný True. Předpokládá smysluplné vstupní časy, neověřuje jejich kauzalitu.

**Návaznosti a ověření:** Jednotné zapsání výstupu, který již vybrala context_at. Původ agregace představuje poslední bod, ne seznam všech přispěvatelů.


<a id="symbol-1f5ced6023e6942f"></a>

### `context_at`

Identita `SYMBOL-1f5ced6023e6942f`.

```python
context_at(bundle: ContextBundle, *, subject_key: str, at: datetime, timezone_name: str) -> ContextSnapshot
```

Pro osobu a rozhodnutí sestaví 19 příznaků s okny 30/60 min, 12/36 h a dnes/včera. Filtruje fyzický i deklarovaný dostupnostní čas a připojí původ.

**Účinky, chyby a čas:** Čistý výpočet; konvertuje at do UTC bez vlastní výslovné kontroly naive vstupu. Neplatné pásmo propouští; vynechaný známý název vyvolá AssertionError. NaN je zamýšlený výsledek chybějícího kontextu.

**Návaznosti a ověření:** Model B kontext a jeho ablace. Nevolá základní evaluator a sám neposuzuje způsobilost jídla; časové předpoklady jednotlivých zdrojů zůstávají součástí výsledku.


<a id="symbol-b36d1e60c2e053d8"></a>

### `context_at.store`

Identita `SYMBOL-b36d1e60c2e053d8`.

```python
store(name: str, value: float | None, source: str | None=None, observed_at: datetime | None=None, available_at: datetime | None=None, ingested_at: datetime | None=None, availability_basis: str | None=None) -> None
```

Sestaví hodnotu, dostupnost a provenienci přes _feature_payload a uloží je pod jménem do tří lokálních map.

**Účinky, chyby a čas:** Mutuje pouze vznikající snapshot v paměti.

**Návaznosti a ověření:** Všechny větve včetně nedostupných výsledků používají jednotný tvar.


<a id="symbol-d14f841d01e90526"></a>

### `context_at.lambda#1`

Identita `SYMBOL-d14f841d01e90526`.

```python
lambda item
```

Maximum timestamp a source vybere posledního poskytovatele tepu.

**Účinky, chyby a čas:** Čistý callback; při shodném čase vyhraje lexikograficky vyšší source.

**Návaznosti a ověření:** Ostatní tepové body se následně omezí na tohoto poskytovatele.


<a id="symbol-16c47f38a9f5b25a"></a>

### `context_at.realtime_metric`

Identita `SYMBOL-16c47f38a9f5b25a`.

```python
realtime_metric(metric: str, names: tuple[str, str, str]) -> None
```

Pro zadanou metriku a trojici výsledných názvů vybere posledního poskytovatele a vytvoří poslední hodnotu, průměr 30 min a sklon 60 min.

**Účinky, chyby a čas:** Mutuje lokální mapy přes store; bez kandidátů zapíše tři nedostupné hodnoty. Průměr je bodový, žádná interpolace.

**Návaznosti a ověření:** Sdílená větev stresu a respirace; dostupnost jedné hodnoty neznamená dostupnost průměru nebo trendu.


<a id="symbol-60144a5b362183df"></a>

### `context_at.realtime_metric.lambda#1`

Identita `SYMBOL-60144a5b362183df`.

```python
lambda item
```

Klíč timestamp a source pro poslední dostupný bod zadané metriky.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Volba jediného poskytovatele pro stress/respiration agregaci.


<a id="symbol-96cbd4c25ed2d730"></a>

### `context_at.lambda#2`

Identita `SYMBOL-96cbd4c25ed2d730`.

```python
lambda item
```

Klíč timestamp a source pro poslední SpO₂ v 12hodinovém okně.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Poslední saturace může mít jiný původ než minimum stejného okna.


<a id="symbol-5b1b3d8b914d7243"></a>

### `context_at.lambda#3`

Identita `SYMBOL-5b1b3d8b914d7243`.

```python
lambda item
```

Klíč hodnota SpO₂ a timestamp pro minimum ze všech poskytovatelů.

**Účinky, chyby a čas:** Čistý callback; při stejném minimu preferuje dřívější čas.

**Návaznosti a ověření:** Minimální saturace ve vlastním 12hodinovém okně, nikoli v realtime hodině.


<a id="symbol-3cae2c82c1c1132c"></a>

### `context_at.lambda#4`

Identita `SYMBOL-3cae2c82c1c1132c`.

```python
lambda item
```

Klíč timestamp a source pro poslední Body Battery.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Trend potom používá pouze body tohoto poskytovatele.


<a id="symbol-30fec66a70fff5a7"></a>

### `context_at.lambda#5`

Identita `SYMBOL-30fec66a70fff5a7`.

```python
lambda item
```

Klíč timestamp a source řadí dostupné kroky za 30 min.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** První a poslední kumulativní čítač mohou obecně pocházet z různých zdrojů; standardní loader dodává kroky z Garminu.


<a id="symbol-39f5b5003bd17991"></a>

### `context_at.lambda#6`

Identita `SYMBOL-39f5b5003bd17991`.

```python
lambda item
```

Klíč period_end a source pro nejpozději dokončený spánek v 36 h.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Ze stejného záznamu se vezmou všechny tři metriky; chybějící HRV nedoplňuje ze starší noci.


<a id="symbol-f80df35095ee46c3"></a>

### `context_at.lambda#7`

Identita `SYMBOL-f80df35095ee46c3`.

```python
lambda item
```

Klíč local_date a source pro nejnovější dostupnou readiness dneška/včerejška.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Kalendářní dostupnost závisí na předaném časovém pásmu, nikoli pevném stáří 24 h.
