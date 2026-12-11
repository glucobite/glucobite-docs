# MetaboNet a ShanghaiT1DM: úplná reference externího adaptéru

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/externi-vyzkumna-data.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Modul má 60 syntetických kontrol včetně skutečného čtení nově vytvořených Parquet a XLSX přes PyArrow a pandas/openpyxl. Skutečné kohorty, pacientské exporty a modelový trénink se neotevíraly. Zdrojové licence a projektová výzkumná přípustnost jsou oddělené pojmy.


## `backend/services/metabonet_external.py` — celý modul


<a id="symbol-d5a261820e02e305"></a>

### `StudyPolicy`

Identita `SYMBOL-d5a261820e02e305`.

```python
StudyPolicy()
```

Neměnný záznam studie, výzkumné role, názvu/odkazu licence a odůvodnění.

**Účinky, chyby a čas:** Bez I/O a vlastní právní či obsahové verifikace.

**Návaznosti a ověření:** Politika určuje přípustnost externího zdroje pro konkrétní výzkumnou větev GlucoBite, nikoli obecnou licenci všech dat.


<a id="symbol-b0df06d2182daf55"></a>

### `StudyPolicy.eligible_external`

Identita `SYMBOL-b0df06d2182daf55`.

```python
eligible_external(self) -> bool
```

Vrátí přesnou shodu role s independent_external.

**Účinky, chyby a čas:** Čistá vlastnost.

**Návaznosti a ověření:** Výběr osob a loader odmítnou všechny ostatní role včetně povolené licence, ale dříve použitého trénovacího zdroje.


<a id="symbol-2a0eecce073554a9"></a>

### `policy_for`

Identita `SYMBOL-2a0eecce073554a9`.

```python
policy_for(study: str) -> StudyPolicy
```

Vrátí pevnou politiku pro přesný název studie.

**Účinky, chyby a čas:** Čisté; neznámý název ValueError se zachovanou příčinou KeyError.

**Návaznosti a ověření:** Čtrnáct známých studií, z nich deset externě přípustných. Další studie se nepovolí automaticky.


<a id="symbol-f4ce63de41e88390"></a>

### `_safe_pct`

Identita `SYMBOL-f4ce63de41e88390`.

```python
_safe_pct(numerator: int, denominator: int) -> float
```

Vrátí procentní podíl na čtyři místa, při nulovém jmenovateli 0.

**Účinky, chyby a čas:** Čisté.

**Návaznosti a ověření:** Inventurní podíl necelých CGM hodnot; prázdný soubor není důkazem nulového jevu.


<a id="symbol-d7949a055d08452e"></a>

### `inventory_metabonet`

Identita `SYMBOL-d7949a055d08452e`.

```python
inventory_metabonet(path: Path) -> dict
```

Po Arrow dávkách shromáždí počty, osoby/testové identity, zařízení, časové rozsahy, příznaky a necelé CGM, připojí skutečný hash souboru a politiky.

**Účinky, chyby a čas:** Pouze čtení Parquet a celého souborového hashe. valid znamená ne-null, NaN se může započítat. Neznámá studie ValueError, všechny nulové datumové hrany mohou KeyError; strukturální chyby propouští.

**Návaznosti a ověření:** Zdroj deterministického výběru; celkové inventurní počty obsahují i řádky mimo testový oddíl, samotné následné hodnocení má být test-only.


<a id="symbol-8cbce6cf19149c73"></a>

### `select_subject_ids`

Identita `SYMBOL-8cbce6cf19149c73`.

```python
select_subject_ids(inventory: Mapping, study: str, *, maximum: int) -> tuple[str, ...]
```

Z testových identit povolené studie vybere první maximum podle hashe verze, zdroje, studie, účelu a identity, vrátí je abecedně.

**Účinky, chyby a čas:** Čisté; vyloučená studie ValueError. maximum nevaliduje, záporná hodnota znamená Python řez. Změna zdrojového hashe může změnit vybrané osoby.

**Návaznosti a ověření:** Výběr nepoužívá outcome, ale sám nezachovává předchozí kohortu přes novou verzi souboru.


<a id="symbol-8f5693a995a3d384"></a>

### `select_subject_ids.lambda#1`

Identita `SYMBOL-8f5693a995a3d384`.

```python
lambda subject_id
```

Klíč SHA-256 řetězce verze, source hash, studie, test a subject_id, doplněný samotnou identitou.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí před omezením počtu, nezávislé na chybě predikce.


<a id="symbol-98992711d11f3352"></a>

### `_source_for_device`

Identita `SYMBOL-98992711d11f3352`.

```python
_source_for_device(device: object) -> str
```

Podle textu zařízení mapuje Libre/Abbott, Dexcom/G4–G7, Guardian/Medtronic nebo obecný zdroj s příponou public_metabonet.

**Účinky, chyby a čas:** Čisté; prázdný/neznámý vstup používá obecný cgm.

**Návaznosti a ověření:** Zdroj a složené sensor_serial ovlivňují následné relace a pravidla CGM kontraktu.


<a id="symbol-e57f7f6550f7c81a"></a>

### `_aware_proxy`

Identita `SYMBOL-e57f7f6550f7c81a`.

```python
_aware_proxy(value: datetime) -> datetime
```

Naive datetime označí UTC bez posunu, čas s pásmem převede do UTC.

**Účinky, chyby a čas:** Čisté, bez doložení skutečného geografického pásma naive časů.

**Návaznosti a ověření:** MetaboNet odidentifikovaný čas zařízení slouží jako intervalová proxy, nikoli potvrzené skutečné UTC.


<a id="symbol-bcdcd6ab92a03aec"></a>

### `load_metabonet_study`

Identita `SYMBOL-bcdcd6ab92a03aec`.

```python
load_metabonet_study(path: Path, *, study: str, subject_ids: Sequence[str], source_sha256: str) -> PublicDataset
```

Načte povolenou studii, vybrané identity a is_test=True, odstraní ne-konečné CGM a vytvoří CGM-only dataset s proveniencí výběru.

**Účinky, chyby a čas:** Čtení Parquet, bez zápisu. Prázdný výběr či žádná data ValueError; vybraná osoba bez konečných řádků AssertionError. Neověřuje dodaný source hash ani fyziologické meze a nevyřazuje cross-train/test osoby.

**Návaznosti a ověření:** Externí hodnocení A a inventurní návaznosti. Bez inzulinu/pokrytí není plným B/C vstupem; available_at je fyzický proxy timestamp.


<a id="symbol-d9f2370764a75c65"></a>

### `load_metabonet_study.lambda#1`

Identita `SYMBOL-d9f2370764a75c65`.

```python
lambda item
```

Klíč timestamp a textové reading_id uvnitř osoby.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní pořadí CGM, nikoli deduplikace stejných časů.


<a id="symbol-c8845c1e3fe67b05"></a>

### `_combined_files_sha256`

Identita `SYMBOL-c8845c1e3fe67b05`.

```python
_combined_files_sha256(paths: Iterable[Path]) -> str
```

Seřadí cesty názvem a hash aktualizuje názvem, nulovým oddělovačem, binárním hashem obsahu a koncem řádku.

**Účinky, chyby a čas:** Pouze čte soubory; chyby čtení propouští. Název souboru je součástí identity, přejmenování změní digest.

**Návaznosti a ověření:** Otisk všech přímých Shanghai sešitů, bez závislosti na předaném pořadí různě pojmenovaných cest.


<a id="symbol-74758b711c93668f"></a>

### `_combined_files_sha256.lambda#1`

Identita `SYMBOL-74758b711c93668f`.

```python
lambda item
```

Řadicí klíč jméno souboru.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí souhrnného hashe. Kořenová cesta se do digesta nevkládá.


<a id="symbol-ffecfa8471fb9dc8"></a>

### `load_shanghai_t1dm`

Identita `SYMBOL-ffecfa8471fb9dc8`.

```python
load_shanghai_t1dm(root: Path) -> PublicDataset
```

Načte bezprostřední XLS/XLSX mimo zámkové soubory, spojí je podle prefixu před podtržítkem a vytvoří CGM-only dataset.

**Účinky, chyby a čas:** Čtení přes pandas; bez souborů FileNotFoundError, chybějící Date/CGM sloupec StopIteration. Přepíše pásmo na Asia/Shanghai, převádí mg/dl dělením 18. Nekontroluje skutečné vydání 5 ani T1DM podle obsahu.

**Návaznosti a ověření:** Přímý zdroj má přednost před kopií v MetaboNet. Každý sešit má vlastní sensor_serial a skutečný obsahový hash; version je konstantní štítek.


<a id="symbol-5c5f9dbef4b3a768"></a>

### `load_shanghai_t1dm.lambda#1`

Identita `SYMBOL-5c5f9dbef4b3a768`.

```python
lambda item
```

Klíč timestamp a reading_id pro záznamy téže osoby ze všech sešitů.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Řazení nepřepisuje samostatné identity senzorových relací po souborech.


<a id="symbol-62b0bfd05ae454f5"></a>

### `exact_cross_study_day_duplicates`

Identita `SYMBOL-62b0bfd05ae454f5`.

```python
exact_cross_study_day_duplicates(datasets: Sequence[PublicDataset], *, minimum_points: int=100) -> dict
```

Pro dny s alespoň 100 body sestaví relativní časově-hodnotové hashe a ohlásí shody ve více datasetových částech subject_key.

**Účinky, chyby a čas:** Čisté, pouze paměť; kalendářní datum/čas prvního bodu ignoruje, sekundy jsou celé a CGM na 6 míst. Neověřuje fyziologii ani neodstraňuje duplicity vstupních bodů.

**Návaznosti a ověření:** Audit opakovaných stop odolný vůči posunu data. Nenalezená kolize neprokazuje rozdílné anonymní osoby a den s96 body výchozí filtr neporovná.


<a id="symbol-855141d299a09207"></a>

### `exact_cross_study_day_duplicates.lambda#1`

Identita `SYMBOL-855141d299a09207`.

```python
lambda item
```

Klíč dataset_id pro pořadí datasetů.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní průchod bez vlivu vstupního pořadí na množinu otisků.


<a id="symbol-9c8f2e109a12359a"></a>

### `exact_cross_study_day_duplicates.lambda#2`

Identita `SYMBOL-9c8f2e109a12359a`.

```python
lambda item
```

Klíč subject_key pro osoby datasetu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní pořadí osob před rozdělením do datumů timestampu.


<a id="symbol-7505ba09275c0b02"></a>

### `exact_cross_study_day_duplicates.lambda#3`

Identita `SYMBOL-7505ba09275c0b02`.

```python
lambda item
```

Klíč timestamp a reading_id pro denní body.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Určí první bod jako časový původ a pořadí hodnot v digestu.


<a id="symbol-f1570cc3d4a76510"></a>

### `subject_day_fingerprints`

Identita `SYMBOL-f1570cc3d4a76510`.

```python
subject_day_fingerprints(dataset: PublicDataset, *, minimum_points: int=100) -> tuple[dict, ...]
```

Vrátí seznam denních digestů s identitou, datem a počtem bodů podle téhož relativního časového pravidla.

**Účinky, chyby a čas:** Čisté; minimum 100 se uplatní před výpočtem. local_date pochází přímo z timestamp.date, nikoli z časového pásma osoby.

**Návaznosti a ověření:** Kompaktní vstup pro navazující mezikohortní audity; u standardně načteného Shanghai jde o datum UTC.


<a id="symbol-8d24e70ad584d681"></a>

### `subject_day_fingerprints.lambda#1`

Identita `SYMBOL-8d24e70ad584d681`.

```python
lambda item
```

Klíč subject_key pro pořadí osob.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí výsledného seznamu otisků.


<a id="symbol-44d1144af95d8479"></a>

### `subject_day_fingerprints.lambda#2`

Identita `SYMBOL-44d1144af95d8479`.

```python
lambda item
```

Klíč timestamp a reading_id pro body dne.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Shodné pořadí jako u přímé kontroly cross-study kolizí.
