# Model A: reference kontraktu, výpočtu a sběru

[Reference](../README.md) · [Matematická karta](../../medicina/model-a.md) · [Technický tok](../../technika/model-a.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), základní kontrola 7. října 2026 a porovnání změn U7-9 dne 15. října. Devět celých modulů a výslovný výběr šesti výpočetních helperů, včetně všech jejich vlastních callbacků, tříd a konstruktorů. Automaticky vytvořené metody dataclass jsou vysvětleny u typu; nejsou další vlastní implementací. Typová anotace nezastupuje běhovou validaci.

Historická evidence základní kontroly obsahuje 123 syntetických kontrol s tehdejšími původními těly a umělými měřeními; prediktor byl náhradní se známým výsledkem. Souborové kontroly měly vlastní syntetickou sadu. Tato evidence nepředstavuje nový běh nynější verze provozní pojistky. Její tři zde aktualizované jednotky (dvě konstanty a `_record_rollback_sample`) byly znovu ověřeny ručním statickým čtením a odvozenými příklady, bez spuštění aplikace nebo testů. Skutečná DB, HTTP, váhy LightGBM, trénink a klinické hodnocení se při této dokumentační kontrole nespouštěly. Statická reference DB metod není integrační test.


## `backend/services/cgm_data_contract.py` — celý modul


<a id="symbol-2ffd983aed19e169"></a>

### `ContractConfig`

Identita `SYMBOL-2ffd983aed19e169`.

```python
ContractConfig()
```

Frozen dataclass limitů: session 30 min, čerstvost/souběh 10 min, konflikt 1 mmol/l, horizont 30 min, tolerance labelu ±2:30, mezera labelu 10 min a Libre 16 min.

**Účinky, chyby a čas:** Bez I/O a vlastní validace hodnot; změnou instancí lze změnit význam kontraktu, nikoli automaticky verzi artefaktu.

**Návaznosti a ověření:** CgmDataContract, příznaky a label; úplné hrany v matematické kartě.


<a id="symbol-014a6de37e2c53ea"></a>

### `ContractConfig.path_gap_for`

Identita `SYMBOL-014a6de37e2c53ea`.

```python
path_gap_for(self, source_family: str) -> timedelta
```

Pro přesnou rodinu libre vrací max_label_path_gap_libre, jinak max_label_path_gap.

**Účinky, chyby a čas:** Čisté; neřeší alias zdroje ani vstupní kontinuitu příznaků.

**Návaznosti a ověření:** construct_label po normalizaci rodiny zdroje.


<a id="symbol-2cfff8f9d54b8a24"></a>

### `RawCgmReading`

Identita `SYMBOL-2cfff8f9d54b8a24`.

```python
RawCgmReading()
```

Frozen vstupní záznam: ID int/str, hodnota float, timestamp datetime, source str, volitelný serial, calibration/deleted False a available_at None.

**Účinky, chyby a čas:** Konstruktor dataclass nevaliduje glykémii ani čas. Význam None dostupnosti stanoví prepare_readings jako čas měření.

**Návaznosti a ověření:** Převod DB a offline dat, následně exclusion_reason.


<a id="symbol-2c00dfbdad570af2"></a>

### `ContractReading`

Identita `SYMBOL-2c00dfbdad570af2`.

```python
ContractReading()
```

Frozen normalizovaný bod: ID, hodnota, UTC čas měření/dostupnosti, zdroj/rodina, klíč senzoru a session_id s výchozím prázdným textem.

**Účinky, chyby a čas:** Bez I/O; konstruktorem lze obejít přípravu, proto se výpočty opírají o kontrakt vytvářející tyto body.

**Návaznosti a ověření:** prepare_readings, source decision, historie a label.


<a id="symbol-d44ceb0eb772f401"></a>

### `ContractReading.safe_ref`

Identita `SYMBOL-d44ceb0eb772f401`.

```python
safe_ref(self) -> dict
```

Vrátí dict s textovým ID, oběma časy v ISO UTC, source, session_id a value_mmol; nevrací sensor_key.

**Účinky, chyby a čas:** Bez I/O; obsahuje jednotlivou zdravotní hodnotu a čas, název safe_ref neznamená anonymizaci.

**Návaznosti a ověření:** SourceDecision.to_log_dict; neexportovat jako anonymní agregát.


<a id="symbol-8d205490cbf9ff97"></a>

### `ExcludedReading`

Identita `SYMBOL-8d205490cbf9ff97`.

```python
ExcludedReading()
```

Frozen dvojice původního reading_id a důvodu vyřazení.

**Účinky, chyby a čas:** Bez I/O a validace důvodů.

**Návaznosti a ověření:** PreparationResult vysvětluje ztrátu konkrétních vstupů.


<a id="symbol-21b0d28860a55056"></a>

### `DuplicateGroup`

Identita `SYMBOL-21b0d28860a55056`.

```python
DuplicateGroup()
```

Frozen popis skupiny: source, sensor_key, timestamp, tuple textových ID a reason.

**Účinky, chyby a čas:** Bez I/O; identita senzoru zůstává v tomto interním diagnostickém objektu.

**Návaznosti a ověření:** prepare_readings rozlišuje shodu a konflikt.


<a id="symbol-4796fa3a4c374628"></a>

### `PreparationResult`

Identita `SYMBOL-4796fa3a4c374628`.

```python
PreparationResult()
```

Frozen obálka tuple připravených bodů, vyřazených bodů a skupin duplicit.

**Účinky, chyby a čas:** Bez I/O, výsledek přípravy; neměnnost dataclass nenahrazuje správnost obsahu.

**Návaznosti a ověření:** CgmDataContract.preparation a audit kvality.


<a id="symbol-4dfc710e9b521692"></a>

### `SourceDecision`

Identita `SYMBOL-4dfc710e9b521692`.

```python
SourceDecision()
```

Frozen výběr k času at: selected nebo None, reason, tuple kandidátů a verze kontraktu.

**Účinky, chyby a čas:** Bez I/O. None je abstence; reason není automaticky validovaný enum.

**Návaznosti a ověření:** select_source; vybraná kotva předurčuje příznaky i label.


<a id="symbol-fd7463dacb9a9089"></a>

### `SourceDecision.abstained`

Identita `SYMBOL-fd7463dacb9a9089`.

```python
abstained(self) -> bool
```

Vrátí selected is None.

**Účinky, chyby a čas:** Čistá property bez posouzení čerstvosti navíc.

**Návaznosti a ověření:** Log a volající při rozhodování o nedostupnosti.


<a id="symbol-b99ce94c499cc5e9"></a>

### `SourceDecision.to_log_dict`

Identita `SYMBOL-b99ce94c499cc5e9`.

```python
to_log_dict(self) -> dict
```

Sestaví event, contract_version, UTC čas, reason, abstained, selected.safe_ref a reference všech kandidátů.

**Účinky, chyby a čas:** Bez zápisu sama; obsahuje jednotlivé hodnoty a časy.

**Návaznosti a ověření:** _emit může tento dict předat loggeru.


<a id="symbol-3d8eb57562eaa2c4"></a>

### `LabelResult`

Identita `SYMBOL-3d8eb57562eaa2c4`.

```python
LabelResult()
```

Frozen výsledek pozorování: decision_at, target_at, reading nebo None, reason a verze kontraktu.

**Účinky, chyby a čas:** Bez I/O; prázdné pozorování zůstává odlišné od 0 mmol/l.

**Návaznosti a ověření:** construct_label a doplnění shadow reality.


<a id="symbol-c4d03a82f9152124"></a>

### `LabelResult.value`

Identita `SYMBOL-c4d03a82f9152124`.

```python
value(self) -> float | None
```

Vrátí reading.value, při nepřítomném reading None.

**Účinky, chyby a čas:** Čistá property, bez interpolace.

**Návaznosti a ověření:** Actual-fill a offline hodnocení.


<a id="symbol-bebe297a744b26dd"></a>

### `_iso`

Identita `SYMBOL-bebe297a744b26dd`.

```python
_iso(value: datetime) -> str
```

Datetime převede astimezone(UTC), ISO zápis a koncovku +00:00 nahradí Z.

**Účinky, chyby a čas:** Čistá serializace; neprovádí vlastní kontrolu naive času, tu zajišťuje upstream _aware_utc.

**Návaznosti a ověření:** safe_ref, log, session hash.


<a id="symbol-8726dbeec6e3cef1"></a>

### `_aware_utc`

Identita `SYMBOL-8726dbeec6e3cef1`.

```python
_aware_utc(value: datetime, field_name: str) -> datetime
```

Vyžaduje datetime s tzinfo a platným utcoffset; vrátí UTC datetime.

**Účinky, chyby a čas:** ValueError při chybějícím typu/pásmu/offsetu, další chyby časového objektu propouští. Bez I/O.

**Návaznosti a ověření:** Vstupní validace a čas rozhodnutí.


<a id="symbol-7aaf39fd987a23f0"></a>

### `_source_family`

Identita `SYMBOL-7aaf39fd987a23f0`. Umístění: `backend/services/cgm_data_contract.py:182–191`. Změněný rozsah staticky přečten 29. 10. 2026; bez nového spuštění aplikace.

```python
_source_family(source: str) -> str
```

**Účel.** Přiřadí normalizovanému názvu zdroje rodinu pro datový kontrakt CGM a volbu programové mezery na cestě k budoucímu labelu.

**Vstupy a předpoklady.** source má být řetězec. Helper sám neprovádí strip/lower, kontrolu prázdnosti, whitelist zdrojů, časovou kontrolu nebo validaci hodnoty. Skutečný caller prepare_readings předává raw.source.strip().lower() po exclusion_reason.

**Výstup.** Vrátí libre, dexcom nebo syai při odpovídajícím prefixu; jiný řetězec vrátí beze změny. Nevrací descriptor mobilního katalogu, bool připojení ani potvrzení podpory API.

**Postup a pravidla.** V pořadí zkouší startswith(libre), startswith(dexcom), startswith(syai). První shoda vrátí jméno rodiny. Tedy syai_app i jiný syai-prefixed název spadají do syai; foosyai nikoli. Přímé SYAI_APP ani mezery nenormalizuje. prepare_readings uloží původní normalizovaný source odděleně od source_family.

**Vedlejší účinky.** Čisté třídění textu; žádné IO, log, zápis, přihlášení, převod jednotek nebo aktivace modelu.

**Chyby a meze.** Typová anotace není běhová validace. Nesprávný objekt bez startswith může vyvolat AttributeError; tento helper nemá catch. Prázdný řetězec by přímo vrátil prázdný, ale běžná příprava jej dříve vyloučí jako missing_source. Rozpoznání prefixu nepotvrzuje známý ingest source.

**Skuteční volající a návaznosti.** prepare_readings vytváří ContractReading.source_family. construct_label potom předá anchor.source_family do ContractConfig.path_gap_for: pouze přesná rodina libre používá default 16min, Syai/Dexcom/ostatní default 10min. Session i dedup nadále používají normalizovaný source a sensor_key; společná rodina nespojí syai_app s jiným názvem zdroje.

**Čas a souběh.** Samo nemá čas ani mutovatelný stav. Rodina nekontroluje čerstvost kotvy nebo dostupnost v decision time, nevybírá klinickou akci a nemění modelové příznaky či zapnutí. Programová mezera 10min se týká reálně pozorované label cesty, nikoli garance pětiminutového dodávání dat.

[Společné rozlišení katalogu, rodiny a živosti](../../technika/priority-zdroju.md#katalog-rodina-zivost).

<a id="symbol-887f942706f11246"></a>

### `_sensor_key`

Identita `SYMBOL-887f942706f11246`.

```python
_sensor_key(sensor_serial: str | None) -> str
```

Ořízne serial; prázdný nebo None vrátí jako \<unknown>.

**Účinky, chyby a čas:** Čisté, sloučí neznámé identity stejného zdroje pro další grouping.

**Návaznosti a ověření:** Příprava session a deduplikace.


<a id="symbol-8ae68496cf095571"></a>

### `_session_id`

Identita `SYMBOL-8ae68496cf095571`.

```python
_session_id(source: str, sensor_key: str, started_at: datetime) -> str
```

Spojí verzi, zdroj, klíč senzoru a UTC počátek, spočte SHA-256 a prvních 16 hex znaků s prefixem zdroje.

**Účinky, chyby a čas:** Čisté deterministické ID, není kryptografické ověření původu senzoru; doplnění počátku řady může ID změnit.

**Návaznosti a ověření:** prepare_readings; label vyžaduje stejnou session v rámci aktuálního kontraktu.


<a id="symbol-598426440be91d6a"></a>

### `exclusion_reason`

Identita `SYMBOL-598426440be91d6a`.

```python
exclusion_reason(reading: RawCgmReading) -> str | None
```

V pořadí kontroluje výmaz, manual, mock, kalibraci, zdroj, konečný float 0,5–40 a čas s pásmem. Vrátí první reason nebo None.

**Účinky, chyby a čas:** Bez I/O. Chyby převodu čísla TypeError/ValueError se mění na invalid_value, časový ValueError na invalid_timestamp.

**Návaznosti a ověření:** prepare_readings; synteticky prověřeny každé hlavní odmítnutí a obě číselné hranice.


<a id="symbol-8f2d1e422e81ff3c"></a>

### `prepare_readings`

Identita `SYMBOL-8f2d1e422e81ff3c`.

```python
prepare_readings(raw_readings: Iterable[RawCgmReading], *, config: ContractConfig | None=None) -> PreparationResult
```

Normalizuje vstupy, vyřadí neplatné, seskupí duplicity, shodné drží podle textového ID a konfliktní celé odstraní. Vytvoří session po mezeře >30 min a setříděné tuple výsledků.

**Účinky, chyby a čas:** Bez DB/sítě. Iteruje celý vstup, nemutuje původní dataclasses. Výjimka mimo ošetřené validační větve se propouští.

**Návaznosti a ověření:** Konstruktor kontraktu; přesné klíče všech callbacků jsou uvedeny níže.


<a id="symbol-2d36e30be4455578"></a>

### `prepare_readings.lambda#1`

Identita `SYMBOL-2d36e30be4455578`.

```python
lambda r
```

Klíč (source,sensor_key,timestamp,str(reading_id)) pro první sort normalizovaných bodů.

**Účinky, chyby a čas:** Čistý callback; připravuje sousednost duplicit, ID je lexikografické.

**Návaznosti a ověření:** prepare_readings před groupingem.


<a id="symbol-3d6f469fc6414f73"></a>

### `prepare_readings.lambda#2`

Identita `SYMBOL-3d6f469fc6414f73`.

```python
lambda item
```

Textové ID pro min shodné skupiny.

**Účinky, chyby a čas:** Čisté; nevybírá nejdřívější available_at. ID 10 předchází ID 2.

**Návaznosti a ověření:** Výběr zachované duplicity; pozdní dostupnost otestována.


<a id="symbol-747fdc7e8e1c82ca"></a>

### `prepare_readings.lambda#3`

Identita `SYMBOL-747fdc7e8e1c82ca`.

```python
lambda r
```

Klíč (source,sensor_key,timestamp,str(reading_id)) pro sort deduplikovaných bodů.

**Účinky, chyby a čas:** Čisté deterministické pořadí.

**Návaznosti a ověření:** Příprava session po jednotlivých senzorech.


<a id="symbol-c81b2de142fa917e"></a>

### `prepare_readings.lambda#4`

Identita `SYMBOL-c81b2de142fa917e`.

```python
lambda r
```

Klíč (timestamp,source,session_id,str(reading_id)) pro konečné globální řazení.

**Účinky, chyby a čas:** Čisté; umožňuje bisekci přes paralelní timestamps.

**Návaznosti a ověření:** Výstup PreparationResult.readings.


<a id="symbol-4ed604afd61efa5b"></a>

### `prepare_readings.lambda#5`

Identita `SYMBOL-4ed604afd61efa5b`.

```python
lambda item
```

Klíč (reason,str(reading_id)) pro vyřazené body.

**Účinky, chyby a čas:** Čisté diagnostické pořadí, nikoli časové pořadí dat.

**Návaznosti a ověření:** PreparationResult.excluded.


<a id="symbol-ecada2dfba5eaf71"></a>

### `prepare_readings.lambda#6`

Identita `SYMBOL-ecada2dfba5eaf71`.

```python
lambda item
```

Klíč (timestamp,source,sensor_key) pro skupiny duplicit.

**Účinky, chyby a čas:** Čisté deterministické pořadí.

**Návaznosti a ověření:** PreparationResult.duplicate_groups.


<a id="symbol-1d5d5df08f10f2f4"></a>

### `CgmDataContract`

Identita `SYMBOL-1d5d5df08f10f2f4`.

```python
CgmDataContract()
```

Objekt předzpracované CGM řady s indexem časů a session, pravidly, výběrem kotvy a konstrukcí labelu.

**Účinky, chyby a čas:** V konstruktoru bez I/O; select_source může logovat nebo volat vložený sink. Není DB repository.

**Návaznosti a ověření:** Model A příznaky, shadow a offline backtest.


<a id="symbol-a41fe896a73ab7c5"></a>

### `CgmDataContract.__init__`

Identita `SYMBOL-a41fe896a73ab7c5`.

```python
__init__(self, raw_readings: Iterable[RawCgmReading], *, config: ContractConfig | None=None, decision_sink: DecisionSink | None=None) -> None
```

Použije předané/defaultní config, zavolá prepare_readings a vytvoří globální i per-session seznamy časů pro bisekci; uloží decision_sink.

**Účinky, chyby a čas:** Bez sítě/DB, načte vstup do paměti. Výjimky přípravy propouští.

**Návaznosti a ověření:** Vytváří kontrakt pro více okamžiků rozhodnutí nad stejným souborem bodů.


<a id="symbol-4caa8e1e630c5c2a"></a>

### `CgmDataContract.decision_times`

Identita `SYMBOL-4caa8e1e630c5c2a`.

```python
decision_times(self) -> tuple[datetime, ...]
```

Vrátí setříděné unikátní max(timestamp,available_at) připravených bodů.

**Účinky, chyby a čas:** Čisté, zahrnuje okamžik skutečné deklarované dostupnosti, ne pouze měření.

**Návaznosti a ověření:** Offline plánování rozhodovacích bodů; běhové shadow triggers používají vlastní SQL časy.


<a id="symbol-b08eff6e478edbc9"></a>

### `CgmDataContract.select_source`

Identita `SYMBOL-b08eff6e478edbc9`.

```python
select_source(self, at: datetime) -> SourceDecision
```

K času s pásmem vybere nejnovější dostupný bod každé session v okně min(freshness,concurrent_window). Žádný kandidát či rozdíl >1 znamená abstenci; jinak nejčerstvější deterministický kandidát.

**Účinky, chyby a čas:** Čte indexy, přes _emit může logovat a zavolat sink. Výjimka sinku se nepohlcuje. Žádná síť ani DB v této metodě.

**Návaznosti a ověření:** features_at a uložení kotvy; klinické priority ostatních částí aplikace nepřebírá.


<a id="symbol-c681a1ca9874ce8d"></a>

### `CgmDataContract.select_source.lambda#1`

Identita `SYMBOL-c681a1ca9874ce8d`.

```python
lambda item
```

Klíč (timestamp,available_at,source,session_id,str(reading_id)) řadí kandidáty.

**Účinky, chyby a čas:** Čistý callback, kandidáti již mají splněnou kauzální dostupnost.

**Návaznosti a ověření:** Deterministický seznam pro rozhodnutí a log.


<a id="symbol-ea57a7d84e0c1616"></a>

### `CgmDataContract.select_source.lambda#2`

Identita `SYMBOL-ea57a7d84e0c1616`.

```python
lambda item
```

Tentýž klíč určuje maximum kandidátů při jejich hodnotové shodě do limitu.

**Účinky, chyby a čas:** Čisté; textový název není medicínská priorita senzoru.

**Návaznosti a ověření:** Výběr nejčerstvější kotvy po kontrole konfliktu.


<a id="symbol-0a1acaa083e90fde"></a>

### `CgmDataContract.construct_label`

Identita `SYMBOL-0a1acaa083e90fde`.

```python
construct_label(self, decision: SourceDecision) -> LabelResult
```

Cíl at+horizon hledá v session vybrané kotvy v uzavřené toleranci a po at. Volí nejbližší čas, ověří kotvu a mezery podél cesty; vrátí LabelResult nebo důvod absence.

**Účinky, chyby a čas:** Bez I/O a bez kontroly available_at cílové reality; jde o pozdější pozorování. Neinterpoluje. Nemění SourceDecision.

**Návaznosti a ověření:** Offline label a _construct_anchored_label; toleranční i mezerové hrany otestovány.


<a id="symbol-306c7000547fc6fc"></a>

### `CgmDataContract.construct_label.lambda#1`

Identita `SYMBOL-306c7000547fc6fc`.

```python
lambda item
```

Klíč absolutní vzdálenost od cíle, timestamp, textové ID.

**Účinky, chyby a čas:** Čisté; při stejné vzdálenosti vyhraje dřívější čas, opačně než tie-break příznakového lagu.

**Návaznosti a ověření:** Min nad kandidáty labelu stejné session.


<a id="symbol-221a8aaed310a3ad"></a>

### `CgmDataContract._emit`

Identita `SYMBOL-221a8aaed310a3ad`.

```python
_emit(self, decision: SourceDecision) -> SourceDecision
```

Při INFO zaloguje strukturovaný source decision, potom zavolá volitelný sink a vrátí původní objekt.

**Účinky, chyby a čas:** Vedlejší účinek log/callback; chyby nepohlcuje. Název safe_ref neodstraňuje všechny osobní údaje.

**Návaznosti a ověření:** Každá větev select_source.


<a id="symbol-4786ccd9f5629ef8"></a>

### `independent_window_count`

Identita `SYMBOL-4786ccd9f5629ef8`.

```python
independent_window_count(decisions: Sequence[SourceDecision], *, stride: timedelta=timedelta(minutes=60)) -> int
```

Seřadí rozhodnutí podle at, přeskočí abstence, vezme první a další nejdříve po stride, výchozí 60 min. Vrací počet.

**Účinky, chyby a čas:** Čisté greedy odřezání časové blízkosti; není důkaz statistické nezávislosti a nemá vlastní kontrolu kladného stride.

**Návaznosti a ověření:** Offline souhrny; nesloučit automaticky s per-sensor M4 algoritmem.


<a id="symbol-afd5b7e389623516"></a>

### `independent_window_count.lambda#1`

Identita `SYMBOL-afd5b7e389623516`.

```python
lambda item
```

Klíč decision.at pro chronologický sort.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Pořadí greedy počtu oken.


## `backend/services/model_a_features.py` — celý modul


<a id="symbol-e8cec8d0c15fa1eb"></a>

### `FeatureResult`

Identita `SYMBOL-e8cec8d0c15fa1eb`.

```python
FeatureResult()
```

Frozen obálka at, SourceDecision, tuple 18 hodnot nebo None a reason.

**Účinky, chyby a čas:** Bez I/O a bez vlastní délkové validace.

**Návaznosti a ověření:** features_at vrací plný kontext dostupnosti.


<a id="symbol-bed126b3356c9358"></a>

### `FeatureResult.available`

Identita `SYMBOL-bed126b3356c9358`.

```python
available(self) -> bool
```

Vrátí values is not None.

**Účinky, chyby a čas:** Čisté; prázdný tuple by také byl available, běžný konstruktor vektoru však vrací 18 hodnot.

**Návaznosti a ověření:** ModelAServingService.predict.


<a id="symbol-631ab1a5ae23e4f2"></a>

### `_lag_vector`

Identita `SYMBOL-631ab1a5ae23e4f2`.

```python
_lag_vector(*, decision_at: datetime, anchor: ContractReading, history: Sequence[ContractReading]) -> tuple[float, ...] | None
```

Pro lag 0 vezme anchor.value; pro 5–30 min hledá bod ±2:30 od decision_at−lag. Při chybějícím kandidátu okamžitě None, jinak sedm float hodnot.

**Účinky, chyby a čas:** Čisté; samostatně nefiltruje budoucí/druhou session historii, spoléhá na předaný výběr.

**Návaznosti a ověření:** feature_vector_from_history; kauzalitu zajišťuje features_at nebo příprava backtestového vzorku.


<a id="symbol-cc945324b80ed324"></a>

### `_lag_vector.lambda#1`

Identita `SYMBOL-cc945324b80ed324`.

```python
lambda item
```

Klíč vzdálenost od požadovaného času, záporný timestamp, textové ID.

**Účinky, chyby a čas:** Čisté; při shodě vyhraje pozdější měření.

**Návaznosti a ověření:** Min v každém nenulovém lagu.


<a id="symbol-bad8b7d25fca3141"></a>

### `feature_vector_from_history`

Identita `SYMBOL-bad8b7d25fca3141`.

```python
feature_vector_from_history(*, decision_at: datetime, anchor: ContractReading, history: Sequence[ContractReading]) -> tuple[float, ...] | None
```

Setřídí historii, vyžádá lagy a OLS slope, vrátí None při absenci; jinak 18 hodnot v pevném pořadí včetně populační SD, rozdílů, počtu a maximální mezery.

**Účinky, chyby a čas:** Čisté numerické operace NumPy; chyby typu propouští. Neprovádí vlastní sensor/session filtr.

**Návaznosti a ověření:** Sdílená specifikace pro offline a serving, nezávisle odvozený lineární příklad v kartě.


<a id="symbol-ebc770843b9031c2"></a>

### `feature_vector_from_history.lambda#1`

Identita `SYMBOL-ebc770843b9031c2`.

```python
lambda item
```

Klíč timestamp a textové ID pro historii.

**Účinky, chyby a čas:** Čistý callback; časový sort je nutný pro mezery a OLS kontinuity.

**Návaznosti a ověření:** Začátek feature_vector_from_history.


<a id="symbol-f96bebda3d7d263b"></a>

### `cgm_feature_vector`

Identita `SYMBOL-f96bebda3d7d263b`.

```python
cgm_feature_vector(sample: CgmSample) -> tuple[float, ...] | None
```

Předá decision_at, anchor a history z CgmSample do společné tvorby vektoru.

**Účinky, chyby a čas:** Čistá obálka; nesestavuje vzorek a nepřidává klinická data.

**Návaznosti a ověření:** Trénink/backtest; společná číselná implementace s features_at.


<a id="symbol-91e15fdaebf40a7b"></a>

### `features_at`

Identita `SYMBOL-91e15fdaebf40a7b`.

```python
features_at(contract: CgmDataContract, at: datetime, *, lookback: timedelta=LOOKBACK) -> FeatureResult
```

Vybere zdroj; při abstenci vrací None se stejným důvodem. Vybere historii stejné session od at−lookback do kotvy a s available_at<=at; bez kotvy causal_history_unavailable, bez lagu/sklonu required_cgm_lags_unavailable.

**Účinky, chyby a čas:** Výběr zdroje může logovat; jinak bez I/O. Default lookback 30min. Nevyplňuje díry nulami.

**Návaznosti a ověření:** ModelAServingService; příznaky neobsahují IOB ani jídlo.


## `backend/services/model_registry.py` — celý modul


<a id="symbol-a5048a43897223c0"></a>

### `_artifact_sha256`

Identita `SYMBOL-a5048a43897223c0`.

```python
_artifact_sha256(payload: bytes) -> str
```

Bytes převede na řetězec sha256: a malá hex číslice digestu.

**Účinky, chyby a čas:** Čisté; formát je jiný než uppercase sha256_hex v artifact_io.

**Návaznosti a ověření:** stage_bundle výpočet a následná kontrola artefaktů.


<a id="symbol-16d21ca6350c274f"></a>

### `validate_manifest`

Identita `SYMBOL-16d21ca6350c274f`.

```python
validate_manifest(manifest: Mapping) -> None
```

Ověří přítomnost devíti provenienčních polí, formát model_id, rovnost kontraktu/verze/pořadí příznaků, přesné serving_approved False a prefix dvou vstupních SHA.

**Účinky, chyby a čas:** Bez I/O; ValueError při porušení, nezaručuje platnost celé délky hashe ani obsah metrik/kalibrace.

**Návaznosti a ověření:** stage_bundle před zápisem i po načtení; není totožný s loaderem model_service.


<a id="symbol-91245e8d69f708c8"></a>

### `stage_bundle`

Identita `SYMBOL-91245e8d69f708c8`.

```python
stage_bundle(registry_root: Path, *, manifest: Mapping, artifacts: Mapping[str, bytes]) -> Path
```

Z neprázdné mapy bytes sestaví immutable staging: bezpečné basename, vlastní SHA a schválení False; shodný existující manifest+artefakty vrátí, rozdílný odmítne. Zapíše artefakty a nakonec manifest, znovu ověří.

**Účinky, chyby a čas:** Zápisy do předaného registry_root, čtení a možné OSError/ValueError/FileExistsError. Atomické jednotlivé soubory, ne celý balík; není automatické nasazení ani souběhový zámek.

**Návaznosti a ověření:** Výzkumné skripty tvorby balíku; skutečný syntetický zápis/opakování/konflikt proběhl výhradně pod dokumentací.


## `backend/services/artifact_io.py` — celý modul


<a id="symbol-a00cc1ae0cfd6378"></a>

### `canonical_json`

Identita `SYMBOL-a00cc1ae0cfd6378`.

```python
canonical_json(value: Mapping) -> bytes
```

Mapping serializuje UTF-8 JSON s ensure_ascii False, indent2, seřazenými klíči a koncovým LF do bytes.

**Účinky, chyby a čas:** Čisté, standardní JSON typové chyby se propouštějí; default JSON může serializovat NaN, není přísným schématem.

**Návaznosti a ověření:** Manifesty a deterministické porovnávání bajtů.


<a id="symbol-6f14bf4db1dc82d6"></a>

### `sha256_hex`

Identita `SYMBOL-6f14bf4db1dc82d6`.

```python
sha256_hex(payload: bytes) -> str
```

Vrátí uppercase hex SHA-256 bez prefixu.

**Účinky, chyby a čas:** Čisté, čeká bytes.

**Návaznosti a ověření:** Výzkumné artefakty; nezaměňovat s formátem registry _artifact_sha256.


<a id="symbol-d9683086f38eef7f"></a>

### `verified_atomic_write`

Identita `SYMBOL-d9683086f38eef7f`.

```python
verified_atomic_write(path: Path, payload: bytes) -> None
```

Shodný existující obsah vrátí bez přepisu; jinak temp soubor, flush/fsync, readback, případná záloha, až 8 replace s prodlevou 0,1×pořadí a finální readback. Při vadném readback obnoví dostupnou původní zálohu.

**Účinky, chyby a čas:** Filesystem mutace. Chyba nahrazení se po osmi pokusech propouští; zbytky mohou zůstat. Neúspěšný úklid zálohy se ignoruje. Pevné názvy temp nejsou zámek pro paralelní autory.

**Návaznosti a ověření:** stage_bundle a offline skripty. Testován úspěch/identický obsah, ne skutečný zámek OneDrive či crash.


## `backend/services/model_service.py` — celý modul

<a id="symbol-3a32e78ed2b6ac10"></a>

### `_valid_interval_90`

Identita `SYMBOL-3a32e78ed2b6ac10`.

```python
_valid_interval_90(low90: object, high90: object, low80: float, high80: float) -> tuple[float | None, float | None]
```

Přijme pouze konečné 90% meze obsahující předaný 80% interval.

**Účinky, vstupy, výsledek a čas:** low90/high90:object mohou být None; chybí-li jedna, vrací dvojici None. Jinak obě převede float a zachytí TypeError/ValueError. Odmítne nekonečno/NaN a nerovnosti low90>low80 nebo high80>high90. Rovnost je povolená; nic nerozšiřuje ani nedopočítává. low80/high80 předpokládá již validované službou. Komentář nikdy nevyhodí je širší než skutečná ochrana: float obrovského int vyvolá nezachycený OverflowError, jiné vlastní výjimky také nejsou obecně zachyceny. Čistý helper serving, bez I/O.

**Návaznosti a ověření:** [Aktuální 90% interval a důkaz](../../technika/model-a-interval-90.md); [podrobná reference](model-a-interval-90.md).


<a id="symbol-a3ecdd7948947991"></a>

### `LightGbmPredictorBundle.predict_with_interval_90`

Identita `SYMBOL-a3ecdd7948947991`.

```python
predict_with_interval_90(self, features: Sequence[float]) -> tuple[float, float, float, float | None, float | None]
```

V jednom průchodu modely získá bod, 80% meze a dostupné 90% meze.

**Účinky, vstupy, výsledek a čas:** features:Sequence[float] převádí na jeden řádek. Bodový a každý dodaný kvantilový model volá jednou, výsledky float přeřadí vzestupně podle setříděných kvantilů. Profilová větev používá původní kalibrátor s features[0] a features[7], vybere bounds[0.80] a bounds.get(0.90,(None,None)). Bez profilu vyžaduje conformal_offset_mmol, rozšíří q0.10/q0.90 o tento posun a vrátí None/None pro 90 %. Bez obou kalibrací ValueError; chyby modelů, chybějících kvantilů či krátkého vektoru propagují. Nevynucuje konečnost ani vnoření vůči bodu; to dělá serving. Žádná DB, síť nebo zpětné doplňování starých predikcí.

**Návaznosti a ověření:** [Aktuální 90% interval a důkaz](../../technika/model-a-interval-90.md); [podrobná reference](model-a-interval-90.md).



<a id="symbol-8c43ac105d6c580c"></a>

### `PredictorBundle`

Identita `SYMBOL-8c43ac105d6c580c`.

```python
PredictorBundle(Protocol)
```

Protocol požaduje model_id, contract_version, feature_version, feature_names a metodu predikce bod/dolní/horní CGM t+30.

**Účinky, chyby a čas:** Typová smlouva bez vlastní běhové implementace a bez I/O.

**Návaznosti a ověření:** Dependency injection do ModelAServingService umožňuje syntetický prediktor.


<a id="symbol-2c1c939dd5786027"></a>

### `PredictorBundle.predict`

Identita `SYMBOL-2c1c939dd5786027`.

```python
predict(self, features: Sequence[float]) -> tuple[float, float, float]
```

Deklaruje Sequence příznaků na tuple tří float hodnot v mmol/l.

**Účinky, chyby a čas:** Protokolová metoda nemá algoritmus; nelze ji zaměnit za modelový výpočet.

**Návaznosti a ověření:** Implementuje LightGbmPredictorBundle nebo testový prediktor.


<a id="symbol-e242f8b3efb0ff3b"></a>

### `LightGbmPredictorBundle`

Identita `SYMBOL-e242f8b3efb0ff3b`.

```python
LightGbmPredictorBundle()
```

Drží načtený bodový model, kvantilové modely a kalibraci pro predikci CGM.

**Účinky, vstupy, výsledek a čas:** Frozen dataclass se stejnou identitou/verzemi a pořadím příznaků; vnitřní dict modelů tím není hluboce neměnný. predict poskytuje dosavadní trojici, predict_with_interval_90 přidává dvě volitelné meze. Dataclass sama obsah nevaliduje, nic netrénuje a nepřistupuje k síti; from_directory načítá artefakty samostatně. Nové rozhraní používá ModelAServingService, které následně ověřuje výsledky.

**Návaznosti a ověření:** [Aktuální 90% interval a důkaz](../../technika/model-a-interval-90.md); [podrobná reference](model-a-interval-90.md).

<a id="symbol-4ee8c0e2698cfc90"></a>

### `LightGbmPredictorBundle.from_directory`

Identita `SYMBOL-4ee8c0e2698cfc90`.

```python
from_directory(cls, model_dir: Path, *, require_serving_approved: bool=True) -> 'LightGbmPredictorBundle'
```

Načte JSON, standardně vyžaduje approved True, zkontroluje uvedené SHA, načte šest kvantilových a bodový Booster a kalibraci. Vrací bundle.

**Účinky, chyby a čas:** Čtení FS/import LightGBM; PermissionError při neschválení, OSError při SHA nesouladu, další chyby parseru/modelu se propouštějí. Mapa SHA může chybět a cesty manifestu jsou důvěryhodné.

**Návaznosti a ověření:** _shadow_serving_service výslovně předává False; skutečné váhy tímto dokumentačním během nenačteny.


<a id="symbol-9ebff01accff85d9"></a>

### `LightGbmPredictorBundle.predict`

Identita `SYMBOL-9ebff01accff85d9`.

```python
predict(self, features: Sequence[float]) -> tuple[float, float, float]
```

Zachovává rozhraní bodového odhadu a 80% intervalu.

**Účinky, vstupy, výsledek a čas:** Předá features do predict_with_interval_90 a vrátí první tři prvky: bod, dolní a horní 80% mez v mmol/l. Další dvě hodnoty zahodí, bez dalšího výpočtu. Chyby volané metody propagují. Dosavadní volající trojice nemusí přejít na pětici. Izolované porovnání se starým původním tělem používá konstantní prediktory, nikoli skutečné trénované váhy.

**Návaznosti a ověření:** [Aktuální 90% interval a důkaz](../../technika/model-a-interval-90.md); [podrobná reference](model-a-interval-90.md).

<a id="symbol-96a479f3d81143a7"></a>

### `PredictionResponse`

Identita `SYMBOL-96a479f3d81143a7`.

```python
PredictionResponse()
```

Přenáší výsledek predikce včetně volitelného 90% intervalu.

**Účinky, vstupy, výsledek a čas:** Frozen dataclass nese status/reason, at/target_at, verze a model_id, trojici bod/80% meze a nově interval_90_low_mmol/high_mmol s defaultem None na konci. Čísla jsou v mmol/l. Konstruktor sám nevaliduje soulad stavu a čísel. Vytváří serving, normalizuje shadow; nejde o nové veřejné mobilní API. Starý pomocný ShadowRecord tato dvě pole nepřebírá.

**Návaznosti a ověření:** [Aktuální 90% interval a důkaz](../../technika/model-a-interval-90.md); [podrobná reference](model-a-interval-90.md).

<a id="symbol-feea52363ad01b4f"></a>

### `ModelAServingService`

Identita `SYMBOL-feea52363ad01b4f`.

```python
ModelAServingService()
```

Služba váže kompatibilní PredictorBundle k limitu šířky a kontraktu příznaků.

**Účinky, chyby a čas:** Konstruktor sám nenačítá model ani data; predict může logovat výběr zdroje a volat model.

**Návaznosti a ověření:** infer a syntetické testy; číselná karta vysvětluje všechny větve.


<a id="symbol-6f2300d129cf54db"></a>

### `ModelAServingService.__init__`

Identita `SYMBOL-6f2300d129cf54db`.

```python
__init__(self, predictor: PredictorBundle, *, maximum_interval_width_mmol: float) -> None
```

Ověří verzi kontraktu, příznaků, přesné pořadí názvů a maximum_width<=0; uloží prediktor a mez.

**Účinky, chyby a čas:** ValueError při nesouladu či nekladné mezi; NaN/+inf neodmítá. Bez I/O.

**Návaznosti a ověření:** Při prvním vytvoření cache; testy nulové/záporné i nekonečné konfigurace.


<a id="symbol-6404aff73866299e"></a>

### `ModelAServingService.predict`

Identita `SYMBOL-6404aff73866299e`.

```python
predict(self, contract: CgmDataContract, at: datetime) -> PredictionResponse
```

Ověří kauzální příznaky a základní predikci, potom připojí platné 90% meze.

**Účinky, vstupy, výsledek a čas:** Nejprve features_at, při nedostupnosti návrat unavailable. Pokud prediktor má callable predict_with_interval_90, očekává pětici; jinak použije trojici predict a None/None. Kontroluje konečnost bodu a 80% mezí, odmítne jejich křížení, rozšíří je o nezměněný bod a odmítne šířku větší než nakonfigurovaný limit. Teprve potom _valid_interval_90 porovná dodané 90% meze s výsledným 80% intervalem. Neplatná devadesátka nezmění platný bod/80%, ale skončí None/None. Výjimka prediktoru nebo špatná délka pětice propaguje; vnější _call_model má vlastní hranici. Bez DB/sítě, nedělá fyziologický clamp.

**Návaznosti a ověření:** [Aktuální 90% interval a důkaz](../../technika/model-a-interval-90.md); [podrobná reference](model-a-interval-90.md).

<a id="symbol-0f3907a872c27aab"></a>

### `_shadow_serving_service`

Identita `SYMBOL-0f3907a872c27aab`.

```python
_shadow_serving_service() -> ModelAServingService
```

Jednou úspěšně načte z os.environ cestu/ID/max_width, loader s approved=False, vytvoří službu a uloží lru_cache1.

**Účinky, chyby a čas:** FS/import modelů při první úspěšné inicializaci. Chyba se necacheuje; pozdější změna env nebo artefaktů úspěšnou cache neobnoví.

**Návaznosti a ověření:** infer; DEFAULT_MODEL_REGISTRY_ROOT podle umístění serveru, tři přímé env klíče v technické kapitole.

<a id="cfg-3df79537742694ab"></a>
**Místo čtení `MODEL_A_REGISTRY_ROOT`** (`CFG-3df79537742694ab`, ř. 299–301, `os.environ.get`). Kořen registru modelů, převedený na `Path`. Bez proměnné platí `DEFAULT_MODEL_REGISTRY_ROOT`, tedy `data/model-registry` odvozené od umístění backendu. Všechna tři čtení této funkce proběhnou při každém volání, dokud se služba poprvé nevytvoří bez výjimky (`lru_cache` výjimku neukládá); úspěšný výsledek pak drží do restartu procesu.

<a id="cfg-7f17b8401f64bdd2"></a>
**Místo čtení `MODEL_A_MODEL_ID`** (`CFG-7f17b8401f64bdd2`, ř. 302, `os.environ.get`). Jméno složky balíku v registru, výchozí `model-a-azt1d-v13-shadow`. Spojí se s kořenem registru a balík se načte s `require_serving_approved=False`.

<a id="cfg-aae65122775e9f54"></a>
**Místo čtení `MODEL_A_MAXIMUM_INTERVAL_WIDTH_MMOL`** (`CFG-aae65122775e9f54`, ř. 303–308, `os.environ.get`). Nejvyšší přípustná šířka intervalu predikce v mmol/l, výchozí `5.0`, převod přes `float`; neplatný text vyvolá chybu. Nekladnou hodnotu odmítne konstruktor `ModelAServingService`. Když je interval po zahrnutí bodového odhadu širší, služba vrátí stav `unavailable` s důvodem `prediction_interval_too_wide`. Vazba: [CALC-MODEL-A-INTERVAL](../../medicina/model-a.md).


<a id="symbol-2fb7e51d7638c700"></a>

### `infer`

Identita `SYMBOL-2fb7e51d7638c700`.

```python
infer(contract: CgmDataContract, at: datetime) -> PredictionResponse
```

Vrátí _shadow_serving_service().predict(contract,at).

**Účinky, chyby a čas:** Dědí čtení/cache/modelové chyby; neprovádí auth ani nezapisuje klinický výstup. Jméno samo nevymezuje povolené volající.

**Návaznosti a ověření:** Aktuální běhový import v model_shadow_service; současná verze funkce existuje navzdory starému komentáři v tomto volajícím.


## `backend/services/model_shadow.py` — celý modul




<a id="symbol-bf848c1026f6c80a"></a>

### `MODEL_SELF_ABSTAIN_REASONS`

Identita `SYMBOL-bf848c1026f6c80a`. Programová konstanta v `backend/services/model_shadow.py`, nikoli proměnná prostředí.

Odděluje vlastní abstenci již osloveného Modelu A od skutečného provozního selhání při automatickém zastavení shadow.

**Hodnota a použití:** Neměnná frozenset s jediným přesným důvodem prediction_interval_too_wide; _record_rollback_sample ji používá pro ne-ok výsledek po strip důvodu. Množina důvodů, které se v provozním okně označí model_abstain. Není to seznam kontraktově nezpůsobilých vstupů.

**Postup, účinky a meze:** Literál vytváří frozenset jedné položky; členství nepřijímá reason s dalším tagem jako podřetězec. Při importu modulu vzniká konstantní objekt; vlastní čtení nemá I/O. Konstanta nic nevaliduje a nemá chybovou větev. Nezahrnuje timeout, error, non-finite ani křížící interval.

**Návaznosti a životní cyklus:** Import model_shadow_service a _record_rollback_sample. CONTRACT_ABSTAIN_REASONS ani is_eligible_shadow_attempt ji nepoužívají k vyloučení M4 pokusu. Platí po dobu procesu. M4 eligible dostupnost dále započítává tento unavailable pokus do jmenovatele; provozní available a M4 procento proto mohou být odlišná.

Ověření: ruční statické čtení literálu a používající funkce, bez běhu modelu nebo klinické revize. [Kontext a příklady](../../technika/model-a.md#timeout-nedostupnost-a-automatické-zastavení).

<a id="symbol-188fc21d52777ac9"></a>

### `is_eligible_shadow_attempt`

Identita `SYMBOL-188fc21d52777ac9`.

```python
is_eligible_shadow_attempt(*, status: str, reason: str) -> bool
```

Ořízne reason, vyloučí čtyři kontraktové abstence a dva non-attempt důvody, pak připustí status available/ok/unavailable.

**Účinky, chyby a čas:** Čisté, přesné textové srovnání celého reason. Neznámý status False.

**Návaznosti a ověření:** Runtime ochrana a M4 metriky; připojené label tagy mohou vyžadovat jinou normalizaci u uložených řádků.


<a id="symbol-325279b051e44622"></a>

### `ShadowRecord`

Identita `SYMBOL-325279b051e44622`.

```python
ShadowRecord()
```

Frozen obecný záznam predikce: ID, scope hash, oba časy, status/reason/model/kontrakt, bod/meze/actual a latency.

**Účinky, chyby a čas:** Bez I/O, není ORM model. Obsahuje zdravotní hodnoty, user_scope_hash sám není úplná anonymizace.

**Návaznosti a ověření:** make_shadow_record a čisté evaluate_rollback.


<a id="symbol-3f70d9c31c892435"></a>

### `ShadowRecord.to_log_dict`

Identita `SYMBOL-3f70d9c31c892435`.

```python
to_log_dict(self) -> dict
```

Převede dataclass do dict, přidá shadow schema version a oba časy přes isoformat.

**Účinky, chyby a čas:** Bez logování sama; nezajišťuje převod na UTC ani odmazání hodnot.

**Návaznosti a ověření:** Volitelný ShadowSink či offline logování.


<a id="symbol-2fad97085b5c859a"></a>

### `make_shadow_record`

Identita `SYMBOL-2fad97085b5c859a`.

```python
make_shadow_record(*, prediction_id: str, user_scope_hash: str, response: PredictionResponse, latency_ms: float, actual_mmol: float | None=None) -> ShadowRecord
```

Z PredictionResponse a identity/latence/volitelné reality vytvoří ShadowRecord; odmítne zápornou latenci.

**Účinky, chyby a čas:** Čisté, ValueError při latenci<0, nevaliduje NaN ani vazbu actual na cílový čas.

**Návaznosti a ověření:** Testovací/offline evidence; runtime DB cesta má jinou strukturu ModelInferResult.


<a id="symbol-81f50adb63d6dfda"></a>

### `RollbackPolicy`

Identita `SYMBOL-81f50adb63d6dfda`.

```python
RollbackPolicy()
```

Frozen limity default eligible 95%, p95latency250ms, MAEdegradation0%, identity/causality incidents0.

**Účinky, chyby a čas:** Bez I/O a vlastní rozsahové validace.

**Návaznosti a ověření:** Čistý evaluate_rollback, nikoli totožný aktivní runtime policy objekt.


<a id="symbol-5585fc10e0474738"></a>

### `evaluate_rollback`

Identita `SYMBOL-5585fc10e0474738`.

```python
evaluate_rollback(records: Sequence[ShadowRecord], *, policy: RollbackPolicy, eligible_count: int, baseline_mae_mmol: float | None, identity_or_causality_incidents: int) -> dict
```

Z předaných records a eligible_count spočte dostupné status available, p95 všech latencí, MAE párů a procentní změnu proti kladné baseline. Vrátí metriky a seřazené triggery při překročení policy.

**Účinky, chyby a čas:** Čisté, nic nevypíná. Záporné counts ValueError; bez jmenovatele/metriky None a příslušný trigger nevznikne. Eligible_count musí správně určit volající; může jinak vyjít i >100%.

**Návaznosti a ověření:** Offline/skeleton politika; aktivní `_record_rollback_sample` používá stav `ok`, provozní dostupnost bez vlastní abstence modelu, p95 včetně této abstence a samostatný podíl abstencí. Tento obecný čistý helper automatické zastavení procesu neprovádí.


## `backend/services/model_shadow_service.py` — celý modul

<a id="symbol-0c77c357c171659c"></a>

### `_coerce_interval_90`

Identita `SYMBOL-0c77c357c171659c`.

```python
_coerce_interval_90(raw: object, low80: float, high80: float) -> Tuple[Optional[float], Optional[float]]
```

Převede dostupnou dvojici názvů 90% mezí na platný vnořený interval.

**Účinky, vstupy, výsledek a čas:** Přijímá objekt raw a validní low80/high80. Pro každou stranu nejprve bere interval_90_low/high; pokud je None, použije interval_90_low_mmol/high_mmol. Obě konvence lze takto i smíchat. _safe_float musí vrátit dvě konečná čísla a platí low90<=low80<=high80<=high90. Neplatný údaj vrátí None/None, nikoli 80% meze. Celý blok zachytí Exception včetně chyby property/OverflowError; BaseException jako přerušení sem obecně nespadá. Čistý helper, volá jej normalizátor jen pro stav ok.

**Návaznosti a ověření:** [Aktuální 90% interval a důkaz](../../technika/model-a-interval-90.md); [podrobná reference](model-a-interval-90.md).



<a id="symbol-bd8e97a08da04a09"></a>

### `ModelInferResult`

Identita `SYMBOL-bd8e97a08da04a09`.

```python
ModelInferResult()
```

Sdružuje normalizovaný výsledek modelu pro stínový sběr.

**Účinky, vstupy, výsledek a čas:** Frozen dataclass má původních osm polí status/reason/bod/80% meze/model_id/contract_version/latency_ms; za nimi nová interval_90_low/high s defaultem None. Původní poziční konstrukce osmi hodnot je zachována. Čísla v mmol/l, latence v ms. Konstruktor sám nevaliduje; _coerce_infer_result vytváří konzistentní stav a run_shadow_cycle předává pole do řádku. Nejde o živý dotaz ani o potvrzení nasazení schématu.

**Návaznosti a ověření:** [Aktuální 90% interval a důkaz](../../technika/model-a-interval-90.md); [podrobná reference](model-a-interval-90.md).

<a id="symbol-a4d83520807e8c2a"></a>

### `_ShadowRuntimeState`

Identita `SYMBOL-a4d83520807e8c2a`.

```python
_ShadowRuntimeState()
```

Mutable dataclass window deque dvojic status/latence a rolled_back False.

**Účinky, chyby a čas:** Místní paměť procesu, nesdílí DB stav mezi instancemi.

**Návaznosti a ověření:** Jedna modulová instance s maxlen 200; reset a runtime ochrana.


<a id="symbol-3288c9e406cbb6f0"></a>

### `reset_shadow_runtime_state`

Identita `SYMBOL-3288c9e406cbb6f0`.

```python
reset_shadow_runtime_state() -> None
```

Vyprázdní deque a nastaví rolled_back False.

**Účinky, chyby a čas:** Mutuje paměť; všechny běžné výjimky potlačí. Nemění Settings ani DB.

**Návaznosti a ověření:** Vypnutý plánovací tik, případně explicitní volající/test.


<a id="symbol-b91f49cdd62f3c91"></a>

### `_utcnow`

Identita `SYMBOL-b91f49cdd62f3c91`.

```python
_utcnow() -> datetime
```

Vrátí aktuální timezone-aware UTC datetime.

**Účinky, chyby a čas:** Čte systémový čas, bez zápisu.

**Návaznosti a ověření:** Oba běhové cykly určují časové hranice jedním now.


<a id="symbol-7576d0a824be5b77"></a>

### `_safe_float`

Identita `SYMBOL-7576d0a824be5b77`.

```python
_safe_float(value: object) -> Optional[float]
```

Převede hodnotu na konečný float, při TypeError/ValueError nebo nekonečnosti None.

**Účinky, chyby a čas:** Čisté; jiné výjimky exotického objektu mohou propadnout do vnějšího normalizátoru.

**Návaznosti a ověření:** _coerce_infer_result pro bod i obě meze.


<a id="symbol-b0d5122eb7a9b894"></a>

### `_append_reason`

Identita `SYMBOL-b0d5122eb7a9b894`.

```python
_append_reason(existing: Optional[str], tag: str) -> str
```

Ořízne původní reason, připojí tag přes oddělovač a ořízne na 255 znaků.

**Účinky, chyby a čas:** Čisté, další tag může být zkrácen; nededupuje opakovaný tag sama.

**Návaznosti a ověření:** Actual-fill doplňkové důvody; hromadný SQL close tuto funkci nepoužívá.


<a id="symbol-f9aabf217d4628f1"></a>

### `_sensor_key_sha256`

Identita `SYMBOL-f9aabf217d4628f1`.

```python
_sensor_key_sha256(sensor_key: str) -> str
```

Str klíče senzoru převede na plný malý hex SHA256.

**Účinky, chyby a čas:** Čistý deterministický hash, bez soli.

**Návaznosti a ověření:** Uložení kotvy a pozdější identické párování senzoru.


<a id="symbol-4b98afde5344b488"></a>

### `_anchor_columns`

Identita `SYMBOL-4b98afde5344b488`.

```python
_anchor_columns(decision: SourceDecision) -> dict
```

Z vybrané kotvy připraví dictionary DB anchor polí. Při abstenci uloží reason a None identity; jinak ID text max 64, zdroj, čas a hash klíče. available_at zpočátku None.

**Účinky, chyby a čas:** Čisté, nepersistuje. Důvod max 64; nedělá nový select.

**Návaznosti a ověření:** run_shadow_cycle potom zvlášť doplní čas příjmu.


<a id="symbol-99492739548a8a4b"></a>

### `_anchor_from_row`

Identita `SYMBOL-99492739548a8a4b`.

```python
_anchor_from_row(row) -> Optional[dict]
```

Z atributů řádku sestaví uloženou identitu; bez anchor_decision vrátí None.

**Účinky, chyby a čas:** Čisté; nevrací anchor_available_at a neověřuje úplnost všech polí.

**Návaznosti a ověření:** _construct_anchored_label při actual fill.


<a id="symbol-f060fc6e9610c0c2"></a>

### `_construct_anchored_label`

Identita `SYMBOL-f060fc6e9610c0c2`.

```python
_construct_anchored_label(*, decision_at: datetime, target_at: datetime, readings: Sequence[RawCgmReading], anchor: Optional[Mapping]) -> LabelResult
```

Vyžaduje přesný horizon 30min; bez kotvy vrátí legacy, abstence zvlášť. Sestaví kontrakt v okně decision−3h až target+5min a najde přesně jednu identitu ID/source/time/hash. Z ní tvoří label bez nového výběru senzoru.

**Účinky, chyby a čas:** Čisté kromě možných logů kontraktu při jiných voláních; target mismatch ValueError. Chybějící či změněná kotva je None s důvodem.

**Návaznosti a ověření:** run_actual_fill; syntetický pozdě příchozí konfliktní zdroj nesmí přepsat původní kotvu.


<a id="symbol-06c34dc9f2e1f133"></a>

### `_coerce_infer_result`

Identita `SYMBOL-06c34dc9f2e1f133`.

```python
_coerce_infer_result(raw: object, latency_ms: float) -> ModelInferResult
```

Normalizuje odpověď modelu a přebírá 90% interval pouze u platného výsledku.

**Účinky, vstupy, výsledek a čas:** Podporuje atributy ModelInferResult i PredictionResponse. available/ok normalizuje na ok, jiný status na unavailable. Kontroluje konečný bod, přítomné a nekřížící se 80% meze a zahrnutí bodu. Chybné jádro vrací unavailable s důvodem; teprve pro ok zavolá _coerce_interval_90. Nedostupná odpověď má všech pět čísel None. ModelInferResult může předat vlastní latency_ms; typ této latence se nově nevaliduje. Chyby čtení/parsing mění na model_output_unparseable. Volá _call_model před rollback evidencí a ukládáním.

**Návaznosti a ověření:** [Aktuální 90% interval a důkaz](../../technika/model-a-interval-90.md); [podrobná reference](model-a-interval-90.md).



<a id="symbol-a23dac2a52ff546d"></a>

### `ROLLBACK_MAX_MODEL_ABSTAIN_PCT`

Identita `SYMBOL-a23dac2a52ff546d`. Programová konstanta v `backend/services/model_shadow_service.py`, nikoli proměnná prostředí.

Omezuje podíl vlastní abstence modelu, aby se nevhodný model neschoval za vyloučení abstencí z provozní dostupnosti.

**Hodnota a použití:** Pevná programová konstanta 50.0 v procentech; nemá env/UI přepínač. Čtena v _record_rollback_sample po minimu 30 všech způsobilých pokusů. Srovnávací práh pro 100*model_abstain_count/len(window); přesně 50% samo zastavení nespustí.

**Postup, účinky a meze:** Striktní porovnání abstain_pct>50.0 přidá model_abstain_rate. Nečeká na 30 neabstenčních položek, které potřebuje availability. Samotná konstanta bez I/O; překročení ve volajícím vede k procesovému rollbacku a logu. Nenahrazuje klinické posouzení nejistoty. Pevný práh je provozní pravidlo projektu, nikoli odvozená medicínská hranice.

**Návaznosti a životní cyklus:** _record_rollback_sample; doplňuje oddělené limity availability 95%, p95latency250ms, okno 200 a minimum 30. Účinnost podle právě načtené verze procesu. Nemění zmrazený M4 denominator, obecný RollbackPolicy ani offline evaluate_rollback.

Ověření: ruční statické čtení literálu a používající funkce, bez běhu modelu nebo klinické revize. [Kontext a příklady](../../technika/model-a.md#timeout-nedostupnost-a-automatické-zastavení).

<a id="symbol-ad1b9ce4dfa3c886"></a>

### `_record_rollback_sample`

Identita `SYMBOL-ad1b9ce4dfa3c886`.

```python
_record_rollback_sample(result: ModelInferResult) -> None
```

Provozní pojistka pro skutečná volání Modelu A nanečisto. Vstupem je `ModelInferResult` se stavem, důvodem a latencí v ms; návrat je `None`, výsledkem může být změna procesového stavu.

**Postup:** Nejprve vyřadí nezpůsobilý pokus přes `is_eligible_shadow_attempt`. Neúspěšný pokus s celým oříznutým důvodem `prediction_interval_too_wide` přidá jako `model_abstain`, ostatní s jejich stavem; okno má nejvýše 200 položek. Po zápisu se vrátí, pokud je již `rolled_back`, nebo je v okně méně než 30 položek. Od této chvíle počítá dostupnost `100 × ok / (všechny − vlastní abstence)` pouze při nejméně 30 neabstenčních pokusech, jinak `None`. Podíl abstence používá všechny položky. p95 bere ze všech latencí odlišných od `None`, včetně abstencí i nuly, pořadí `ceil(0,95 × n)`; bez latencí zůstává `None`.

**Rozhodnutí:** Dostupnost pod 95 %, p95 nad 250 ms nebo podíl vlastní abstence nad 50 % přidají po řadě `availability`, `p95_latency`, `model_abstain_rate`. Rovnost limitu nestačí. Při jakémkoli triggeru se nastaví `rolled_back=True` a zapíše log `model_shadow.rollback_triggered` se všemi důvody, dostupností/p95 zaokrouhlenými na dvě místa, počtem a podílem abstencí a velikostí okna. Zaokrouhlení logu přichází po rozhodnutí a nemění porovnání.

**Účinky, chyby a čas:** Mění jen procesové okno a flag, loguje; nemá DB zápis, vlastní zámek ani `await`. `Exception` potlačuje v celém těle; selhání může přerušit evidenci. Latenci zde znovu nevaliduje na konečnost či typ. Flag zůstává do resetu nebo nového procesu; helper jej sám neobnoví. Současný `_call_model` při flagu vrací `shadow_rolled_back` před evidencí; při přímém zavolání helperu po zastavení se položka do okna ještě přidá, další rozhodnutí už neproběhne.

**Návaznosti a ověření:** `_call_model` jej volá po skutečném volání modelu a koerci výsledku nebo po timeoutu či chybě. `model_not_deployed` a `shadow_rolled_back` jsou z něj vráceny dříve. Kontraktový filtr M4 se nemění: vlastní abstence zůstává v jeho jmenovateli. [Tři provozní podmínky a odvozené příklady](../../technika/model-a.md#timeout-nedostupnost-a-automatické-zastavení) doplňuje staticky přečtený [`test_model_a_rollback_abstence_2026_10_26.py`](../testy/backend-pojistka-bezpecnostnich-funkci-otisky-tajemstvi-a-stin-modelu-a.md); tento dokumentační běh testy aplikace ani model nespouští.


<a id="symbol-1f8e3e38f737010f"></a>

### `_call_model`

Identita `SYMBOL-1f8e3e38f737010f`.

```python
_call_model(contract: CgmDataContract, at: datetime) -> ModelInferResult
```

Při rollback/import absence vrací nedostupnost. Jinak měří perf_counter, async volá s wait_for, sync ve výchozím executor vláknu, limit 2s; normalizuje, timeout/error převede na nedostupnost a zaznamená pokus.

**Účinky, chyby a čas:** Spuštění modelu/vlákna a mutace runtime okna. Timeout čekání nezaručuje konec sync vlákna. Zrušení úlohy nepokrývá běžná Exception.

**Návaznosti a ověření:** run_shadow_cycle; async ok/error/missing/timeout otestováno s náhradním modelem.


<a id="symbol-8c33d10d2a3b19cf"></a>

### `_load_raw_readings`

Identita `SYMBOL-8c33d10d2a3b19cf`.

```python
_load_raw_readings(db, user_id: int, start: datetime, end: datetime) -> List[RawCgmReading]
```

SELECT nesmazaných CGM uživatele v uzavřeném čase, chronologicky; převede na RawCgmReading s available_at=timestamp.

**Účinky, chyby a čas:** DB čtení, bez commitu. Nečte skutečnou dostupnost pro příznaky, kalibrace pak vyřadí kontrakt. DB a převodní chyby propouští.

**Návaznosti a ověření:** run_shadow_cycle i run_actual_fill; kauzální omezení popsáno v kartě.


<a id="symbol-5dac8a5171697b3f"></a>

### `_load_ingest_times`

Identita `SYMBOL-5dac8a5171697b3f`.

```python
_load_ingest_times(db, user_id: int, reading_ids: Iterable[object]) -> Dict[str, datetime]
```

Převede předaná ID na int, neplatná přeskočí; bez ID prázdný dict, jinak SELECT created_at vlastních unikátních ID a mapuje neprázdné časy.

**Účinky, chyby a čas:** DB čtení bez zápisu, nenahrazuje commit order.

**Návaznosti a ověření:** Doplnění anchor_available_at po samotné predikci.


<a id="symbol-4b6596d35c27bdec"></a>

### `_rapid_change_at`

Identita `SYMBOL-4b6596d35c27bdec`.

```python
_rapid_change_at(contract: CgmDataContract, decision_at: datetime) -> Optional[bool]
```

Vybere kauzální body za 30min, před filtrem session vyžaduje 3; použije session posledního bodu, OLS slope a abs>=0,10, jinak None.

**Účinky, chyby a čas:** Čistý výpočet s lokálním importem helperu, nevybírá session pomocí uložené SourceDecision. Při souběhu se může lišit od modelové kotvy.

**Návaznosti a ověření:** Příznak is_rapid_change při sběru, není alarm.


<a id="symbol-cbcf24b833f90c0f"></a>

### `ShadowTrigger`

Identita `SYMBOL-cbcf24b833f90c0f`.

```python
ShadowTrigger()
```

Frozen dvojice timestamp a source spouštěcího měření.

**Účinky, chyby a čas:** Bez I/O/validace, zdroj spouštěče není nutně kotvou predikce.

**Návaznosti a ověření:** SQL kandidáti, fair-share a INSERT sensor_source.


<a id="symbol-26fa1cf7b98fed85"></a>

### `SourceWindow`

Identita `SYMBOL-26fa1cf7b98fed85`.

```python
SourceWindow()
```

Frozen dvojice source a since pro další hledání.

**Účinky, chyby a čas:** Bez I/O/validace; SQL používá striktní větší než since.

**Návaznosti a ověření:** plan_source_windows a _load_source_triggers.


<a id="symbol-3c9c98a10e43ed75"></a>

### `plan_source_windows`

Identita `SYMBOL-3c9c98a10e43ed75`.

```python
plan_source_windows(sources: Iterable[str], watermarks: Mapping[str, Optional[datetime]], floor: datetime) -> List[SourceWindow]
```

Setřídí neprázdné unikátní zdroje, pro každý since=max(watermark,floor), bez watermark floor.

**Účinky, chyby a čas:** Čisté, nemění vstupy; očekává porovnatelné časy.

**Návaznosti a ověření:** Oddělené časové hranice brání přeskakování řidšího zdroje hustším.


<a id="symbol-a0f2fd78573a21a2"></a>

### `merge_fair_share`

Identita `SYMBOL-a0f2fd78573a21a2`.

```python
merge_fair_share(per_source: Mapping[str, Sequence[ShadowTrigger]], budget: int) -> List[ShadowTrigger]
```

Střídavě vybírá po jednom ze zdrojů v lexikografickém pořadí do celkového budget; vyčerpané přeskočí. Při budget<=0 prázdný seznam.

**Účinky, chyby a čas:** Čisté, nemění předané sekvence; výstup ještě není časově setříděn.

**Návaznosti a ověření:** run_shadow_cycle limit 30, syntetický příklad nerovnoměrných zdrojů.


<a id="symbol-2d02f70fc8ce847b"></a>

### `dedupe_triggers`

Identita `SYMBOL-2d02f70fc8ce847b`.

```python
dedupe_triggers(triggers: Sequence[ShadowTrigger]) -> List[ShadowTrigger]
```

Zachová první výskyt každé dvojice source/timestamp v původním pořadí.

**Účinky, chyby a čas:** Čisté, neslučuje dva různé zdroje stejného času.

**Návaznosti a ověření:** Před fair-share jednotlivých SQL seznamů.


<a id="symbol-8a80a3526317593c"></a>

### `_load_source_watermarks`

Identita `SYMBOL-8a80a3526317593c`.

```python
_load_source_watermarks(db, user_id: int) -> Dict[str, datetime]
```

SELECT max(decision_at) po sensor_source pro daného uživatele; None source mapuje na unknown a prázdný čas vynechá.

**Účinky, chyby a čas:** DB read-only, bez omezení na status/model verzi.

**Návaznosti a ověření:** run_shadow_cycle může novou verzi začít až nad hranicí starého modelu.


<a id="symbol-8ae352b45deefa7a"></a>

### `_load_active_sources`

Identita `SYMBOL-8ae352b45deefa7a`.

```python
_load_active_sources(db, user_id: int, floor: datetime) -> List[str]
```

SELECT distinct zdrojů nesmazaných/nekalibračních CGM s timestamp>floor a source mimo manual/mock; vynechá prázdné.

**Účinky, chyby a čas:** DB read-only; bez horního now limitu a bez normalizace názvu jako v kontraktu.

**Návaznosti a ověření:** Příprava seznamu zdrojů jednoho tiku.


<a id="symbol-131db9acc9306232"></a>

### `_load_source_triggers`

Identita `SYMBOL-131db9acc9306232`.

```python
_load_source_triggers(db, user_id: int, source: str, since: datetime, limit: int) -> List[ShadowTrigger]
```

SELECT timestamp/source konkrétního zdroje nad since, nesmazané/nekalibrační, ascending, limit.

**Účinky, chyby a čas:** DB read-only, bez stropu now. Duplicitní časy mohou spotřebovat SQL limit před deduplikací.

**Návaznosti a ověření:** run_shadow_cycle načítá max 30 pro každý zdroj.


<a id="symbol-6dd00c610ef060ca"></a>

### `_count_late_arrivals`

Identita `SYMBOL-6dd00c610ef060ca`.

```python
_count_late_arrivals(db, user_id: int, windows: Sequence[SourceWindow], floor: datetime, now: datetime) -> Dict[str, int]
```

Po zdrojích počítá nesmazané/nekalibrační body nadfloor, pod jeho watermark včetně a s created_at odnow−15min.

**Účinky, chyby a čas:** DB read-only, detekce nemusí znamenat trvalou unikátní evidenci ztracených řádků a nic nedohání.

**Návaznosti a ověření:** _log_cycle_state provozní stopa pozdního příjmu.


<a id="symbol-81ac6f66f1485a5f"></a>

### `_insert_predictions`

Identita `SYMBOL-81ac6f66f1485a5f`.

```python
_insert_predictions(db, rows: Sequence[dict]) -> None
```

Hromadný PG insert seznamu s on_conflict_do_nothing na user/decision/source a commit.

**Účinky, chyby a čas:** DB zápis/transakce; výjimky propouští, počet skutečně vložených nevrací. Neupdatuje konfliktní řádky.

**Návaznosti a ověření:** run_shadow_cycle; reálná DB zkouška v dokumentačním běhu neprovedena.


<a id="symbol-a2931b47fcdacf99"></a>

### `_log_cycle_state`

Identita `SYMBOL-a2931b47fcdacf99`.

```python
_log_cycle_state(db, user_id: int, windows: Sequence[SourceWindow], floor: datetime, now: datetime, picked: Mapping[str, int]) -> None
```

Načte pozdní příchody a loguje pro každý source stáří watermarku, počet vybraných a late count.

**Účinky, chyby a čas:** DB čtení/logy, všechny běžné výjimky potlačí. Neúspěch logování nesmí přerušit predikce.

**Návaznosti a ověření:** run_shadow_cycle i při prázdných triggers.


<a id="symbol-25e7262ba434e355"></a>

### `SHADOW_NENASTAVEN_REASON`

**ID:** `SYMBOL-25e7262ba434e355` · **Umístění:** `backend/services/model_shadow_service.py:106`

```python
SHADOW_NENASTAVEN_REASON = "shadow_user_not_configured"
```

Sdílí strojový důvod chybějícího cílového účtu stínového sběru.

**Vstupy:** Žádné vstupy; pevná konstanta.

**Výsledek:** String shadow_user_not_configured. Nejde o selhání jednotlivé predikce ani o naměřený počet dat.

**Postup:** Scheduler jej použije v jednorázovém INFO logu, recent endpoint v summary.reason a producent stavu dohledu v data.reason.

**Účinky:** Samotný řetězec nic nečte ani nezapisuje.

**Chyby a hranice:** Neprokazuje aktivní monitoring této konfigurace, zobrazení v UI ani doručení poplachu.

**Volající a návaznosti:** _run_once, recent_shadow a get_model_a_status.

**Čas a souběh:** Pevná hodnota; četnost logování a čas odpovědi určují její různí volající.

**Rozsah doložení:** Aktuální kód přečten staticky. Konfigurace, SQL, model ani aplikace se při této kontrole nespouštěly; nejde o důkaz sběru, instalace nebo nasazení.



<a id="symbol-545cacdf84ccac48"></a>

### `shadow_user_id`

**ID:** `SYMBOL-545cacdf84ccac48` · **Umístění:** `backend/services/model_shadow_service.py:109`

```python
shadow_user_id() -> Optional[int]
```

Vybere výchozí cílové ID pro interní stínový sběr a jeho provozní pohledy.

**Vstupy:** Atribut model_shadow_user_id na objektu config.settings; chybějící atribut se bere jako None.

**Výsledek:** None při nenastavení, jinak int(uid). Neověřuje existenci takového uživatele.

**Postup:** Uvnitř volání importuje settings, provede getattr s defaultem None a pouze při jiné hodnotě zavolá int. Nemá záložní účet 1.

**Účinky:** Čte sdílenou konfiguraci; sám neprovádí SQL, inference ani zápis. Import může při prvním načtení inicializovat konfigurační modul.

**Chyby a hranice:** Bez vlastního catch. Neconvertibilní hodnota může vyvolat výjimku; 0 či záporný integer zde není odmítnut. Není to autorizační guard ani test existence účtu.

**Volající a návaznosti:** Obě service metody při user_id is None, scheduler, recent endpoint a tři cílené provozní/metrické pohledy dohledu.

**Čas a souběh:** Čte atribut při každém volání, nikoli getenv ani obsah env souboru. settings je globální výsledek cachovaného get_settings; úprava souboru existující objekt sama neobnoví.

**Rozsah doložení:** Aktuální kód přečten staticky. Konfigurace, SQL, model ani aplikace se při této kontrole nespouštěly; nejde o důkaz sběru, instalace nebo nasazení.



<a id="symbol-056bc72261f5cf55"></a>

### `run_shadow_cycle`

Identita `SYMBOL-056bc72261f5cf55` má aktuální úplnou [kanonickou kartu](model-a-interval-90.md#symbol-056bc72261f5cf55). Signatura je `run_shadow_cycle(db, user_id: Optional[int] = None) -> int`. Explicitní jiné než None má přednost; jinak se použije MODEL_SHADOW_USER_ID a při nenastavení skončí před datovými loadery s 0. Tato starší navigační karta není druhou funkcí ani důkazem běhu.

<a id="symbol-2f6ca3ede831fa6d"></a>

### `run_shadow_cycle.lambda#1`

Identita `SYMBOL-2f6ca3ede831fa6d`.

```python
lambda t
```

Klíč trigger.timestamp a trigger.source pro finální časový sort po fair-share.

**Účinky, chyby a čas:** Čistý callback; shodné časy pak sdílejí jeden infer výsledek.

**Návaznosti a ověření:** Příprava hist_start/hist_end a per_decision cache.


<a id="symbol-faf471691646539f"></a>

### `run_actual_fill`

**ID:** `SYMBOL-faf471691646539f` · **Umístění:** `backend/services/model_shadow_service.py:1045`

```python
run_actual_fill(db, user_id: Optional[int] = None) -> int
```

Doplní nebo terminálně uzavře čekající stínové řádky zvoleného účtu podle uložené kotvy.

**Vstupy:** DB session a volitelný user_id se stejnou prioritou explicitního argumentu jako run_shadow_cycle. None použije konfiguraci a další None okamžitě skončí.

**Výsledek:** 0 při nenastavení; jinak closed nebo resolved+closed. Počet zahrnuje i terminálně uzavřené řádky s actual_cgm=None, není počtem nových číselných realit.

**Postup:** Po rozřešení účtu použije stávající tři pasáže: terminální uzavření podle TERMINAL_AGE/TERMINAL_CLOSE_LIMIT, čerstvé pásmo a backlog s vlastními rozpočty. Bez čekajících řádků případně commitne terminální uzavření a vrátí closed. Jinak načte sjednocené CGM okno, pro každý řádek použije kotevní label, vyplní hodnotu či terminální důvod, nebo ponechá otevřeno s prvním reason tagem. Commitne, načte stáří hlavy fronty a zaloguje fill_done.

**Účinky:** Čtení a mutace DB, commit a logy v pracovní větvi. Při nenastaveném účtu nevykoná ani _utcnow, dotazy či doplnění starých řádků. Data jiných účtů nepřesouvá.

**Chyby a hranice:** Per-row Exception se loguje typem; target_mismatch navíc připojí důvod. Tento catch není samostatná transakce ani savepoint. SQL mimo něj, commit nebo závěrečný dotaz mohou propagovat; neúspěšný řádek sám není potvrzenou numerickou realitou.

**Volající a návaznosti:** Druhá oddělená session _run_once; spustí se i po běžné chybě cyklu. Kotevní, intervalové a rollback algoritmy zůstávají ve svých přijatých jednotkách.

**Čas a souběh:** Asynchronní DB práce a dosavadní časová okna; na vstupu se mění pouze volba účtu. None není požadavek na smazání historie; při pozdějším nastavení lze opět zpracovávat čekající řádky podle existujících rozpočtů.

**Rozsah doložení:** Aktuální kód přečten staticky. Konfigurace, SQL, model ani aplikace se při této kontrole nespouštěly; nejde o důkaz sběru, instalace nebo nasazení.


## `backend/tasks/model_shadow_sync.py` — celý modul


<a id="symbol-bcfcda688fdad86b"></a>

### `_run_once`

**ID:** `SYMBOL-bcfcda688fdad86b` · **Umístění:** `backend/tasks/model_shadow_sync.py:49`

```python
_run_once() -> int
```

Provede jeden pracovní tik stínového scheduleru s jedním zvoleným účtem.

**Vstupy:** Aktuálně importované settings, AsyncSessionLocal a service helpery; modulový příznak _hlaseno_bez_uctu.

**Výsledek:** 0 při vypnutém flagu či nenastaveném účtu; jinak počet z run_shadow_cycle. Návrat actual-fill se nezapočítává.

**Postup:** Nejprve při falsey model_shadow_enabled zavolá přijatý reset rollback runtime a vrátí 0. Jinak jednou vyřeší UID. None jednorázově zaloguje model_shadow.skipped na úrovni warning (R3-5, 3. 11. 2026; dřív info), nastaví příznak a vrátí 0. UID odlišné od None příznak smaže a předá jej oběma pracovním metodám ve dvou samostatných sessions/try blocích.

**Účinky:** Vypnutí volá reset helper; nenastavený účet jej nevolá a neotevře obě pracovní sessions. Konfigurovaná větev spouští sběr a fill, mění stav jednorázového logu a loguje jejich běžné chyby.

**Chyby a hranice:** UID resolver a importy jsou mimo vnitřní try. Běžná chyba cyklu se loguje typem a nebrání fill; chyba fill se také potlačí. Zrušení úlohy není běžná Exception. Return0 může znamenat skip, chybu nebo žádné nové kandidáty, ne úspěšný sběr.

**Volající a návaznosti:** schedule_model_shadow po získání scheduler_lock. Vnější zámek může použít DB i při tiku, který tady skončí před pracovními sessions.

**Čas a souběh:** UID se vyřeší jednou pro obě sessions. Log příznak je procesový a resetuje se až v enabled tiku s UID; vypnutý flag jej sám nemaže. Platné zde znamená pouze UID is not None, nikoli kladné/ověřené ID.

**Rozsah doložení:** Aktuální kód přečten staticky. Konfigurace, SQL, model ani aplikace se při této kontrole nespouštěly; nejde o důkaz sběru, instalace nebo nasazení.

<a id="symbol-42ff9a9481572aac"></a>

### `schedule_model_shadow`

Identita `SYMBOL-42ff9a9481572aac`.

```python
schedule_model_shadow() -> None
```

Do signálu shutdown opakuje tick, advisory lock, _run_once při získání, success/error evidenci a přerušitelný spánek 300s.

**Účinky, chyby a čas:** Dlouho běžící async úloha; zámek koordinuje instance, běžné chyby loguje a pokračuje. Zamčený tik vykáže success0.

**Návaznosti a ověření:** main startup; samostatná klinickou cestu nevolající smyčka. _run_once nyní řeší konfigurovaný účet. success0 může následovat také při vypnutém či nenastaveném sběru; není dokladem nových predikcí. Advisory zámek může před tímto skipem použít DB. record_tick a závěrečný sleep leží mimo vnitřní catch; obyčejné chyby v chráněném bloku se evidují, nelze slíbit nezastavitelnou smyčku.


## `backend/routers/model_shadow.py` — celý modul


<a id="symbol-fe6475f3fd1a4fed"></a>

### `recent_shadow`

Identita `SYMBOL-fe6475f3fd1a4fed`.

```python
recent_shadow(days: int=Query(7, ge=1, le=90, description='Kolik dní zpět (1-90).'), x_api_key: str | None=Header(None, alias='X-API-Key'))
```

Po kontrole X-API-Key používá cílový účet z MODEL_SHADOW_USER_ID přes shadow_user_id(). Při nastaveném cíli spočte UTC since z days (1–90, výchozí 7), vybere nejvýše 5000 posledních řádků tohoto účtu a vrátí summary+rows s časovými ISO poli. Nenastavenou větev přesně rozlišuje odstavec níže.

**Účinky, chyby a čas:** DB čtení bez zápisu, 401 při klíči, 422 řeší FastAPI query validace; DB chyby propouští. Bez stránkování, agregační count se vztahuje k limitovanému výběru.

**Návaznosti a ověření:** GET /api/model-shadow/recent pro interní kontrolu; availability ze všech řádků není eligible availability runtime ochrany. Matematika/null význam v technické kapitole.

**Aktuální volba účtu:** Po kontrole servisního klíče resolver přečte konfigurované UID. None vrací 200 s rows=[], nulovými počty, nedostupnou dostupností/MAE a summary.reason=shadow_user_not_configured ještě před vlastní session. Výběr a matematika konfigurované větve se tímto omezeným doplňkem znovu neověřovaly. Popis dekorátoru dosud uvádí user_id=1; tento starý text není aktuální výchozí účet.


## `backend/services/cgm_backtest.py` — uvedený výběr


<a id="symbol-478a4583a03072fa"></a>

### `_history_is_continuous`

Identita `SYMBOL-478a4583a03072fa`.

```python
_history_is_continuous(history: Sequence[ContractReading], *, max_gap: timedelta=timedelta(minutes=10)) -> bool
```

Vrátí False pro prázdnou historii, jinak zda každá sousední mezera<=max_gap default 10min.

**Účinky, chyby a čas:** Čisté; neřadí a nekontroluje záporné mezery. Očekává chronologii.

**Návaznosti a ověření:** linear_slope; pro příznaky nejde o Libre label limit 16min.


<a id="symbol-05beea693ff990fe"></a>

### `linear_slope`

Identita `SYMBOL-05beea693ff990fe`.

```python
linear_slope(history: Sequence[ContractReading], *, minimum_points: int=3, minimum_span: timedelta=timedelta(minutes=10)) -> float | None
```

Vyžaduje minimum 3, kontinuitu a rozpětí>=10min. Centruje minutové časy i hodnoty, vrací kovarianční součet/časový čtvercový součet, při nekladném jmenovateli None.

**Účinky, chyby a čas:** Čisté NumPy; jednotka mmol/l/min, chybné typy se propouštějí.

**Návaznosti a ověření:** Sdílený sklon Modelu A, shadow rapid a další backtest; celý cgm_backtest tímto výběrem není zdokumentován.


## `backend/services/m3_calibration.py` — uvedený výběr


<a id="symbol-7ff88f43ba4bf873"></a>

### `interval_quantiles`

Identita `SYMBOL-7ff88f43ba4bf873`.

```python
interval_quantiles(nominal_coverage: float) -> tuple[float, float]
```

Z nominálního pokrytí p spočte alpha=1−p a kvantily alpha/2 a1−alpha/2, obojí round 10.

**Účinky, chyby a čas:** Čisté, bez vlastní kontroly rozsahu p.

**Návaznosti a ověření:** Pevné 50/80/90% profily, syntetická kontrola 80%=0,1/0,9.


<a id="symbol-437118d9921ca6a6"></a>

### `causal_recalibration_band`

Identita `SYMBOL-437118d9921ca6a6`.

```python
causal_recalibration_band(*, anchor_value: float, slope_mmol_per_min: float, method: str) -> str
```

Pro mondrian_current_zone rozliší anchor<3,9, >10 nebo střed; pro prefix asymmetric_falling_low vybere falling_low při anchor<5,5 nebo slope<−0,05; jinak global.

**Účinky, chyby a čas:** Čisté, ostré hranice, bez výběru podle budoucího výsledku.

**Návaznosti a ověření:** Profil zařazený výhradně podle aktuálních příznaků.


<a id="symbol-2b02ca68da7f0ca3"></a>

### `_nested_bounds`

Identita `SYMBOL-2b02ca68da7f0ca3`.

```python
_nested_bounds(values: Mapping[float, tuple[float, float]]) -> dict[float, tuple[float, float]]
```

Překříženou dvojici stáhne na její střed;50% zachová,80% rozšíří o50% a90% o výsledný 80%.

**Účinky, chyby a čas:** Čisté, nový dict; vyžaduje všechny tři nominální klíče, nefiltruje nekonečna.

**Návaznosti a ověření:** Kalibrace a lehký serving; finální konečnost kontroluje vyšší služba.


<a id="symbol-ccf33963bf80c5fb"></a>

### `fixed_bounds_from_recalibration_profile`

Identita `SYMBOL-ccf33963bf80c5fb`.

```python
fixed_bounds_from_recalibration_profile(*, quantile_values: Mapping[float, float], anchor_value: float, slope_mmol_per_min: float, profile: Mapping) -> dict[float, tuple[float, float]]
```

Pro 50/80/90 vybere kvantily a kauzální pásmo, asymetrické posuny nebo symetrický fallback. U normalized_local_difficulty škáluje qhat podle šířky/aktuálního low/sklonu; vrátí vnořené meze.

**Účinky, chyby a čas:** Čisté, klíčové/typové chyby profilu propouští. Matematická karta uvádí přesné konstanty; výběr tohoto helperu nepokrývá fit kalibrace.

**Návaznosti a ověření:** LightGbmPredictorBundle.predict používá 80% dvojici.
