# Reference přenosu 90% intervalu Modelu A

[Reference](../README.md) · [Interval a migrace](../../technika/model-a-interval-90.md) · [Celý Model A](model-a.md)

Aktuální U7-9: nové a změněné symboly, včetně tří funkcí celé migrace 0103. 72 izolovaných kontrol původních těl a syntetických závislostí; skutečná migrace, modelové váhy a provoz nejsou součástí tohoto důkazu.

## Modul `backend/services/model_service.py`

<a id="symbol-e242f8b3efb0ff3b"></a>
### `LightGbmPredictorBundle`

**ID:** `SYMBOL-e242f8b3efb0ff3b` · **Umístění:** `backend/services/model_service.py:48`

```python
LightGbmPredictorBundle()
```

Drží načtený bodový model, kvantilové modely a kalibraci pro predikci CGM.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass se stejnou identitou/verzemi a pořadím příznaků; vnitřní dict modelů tím není hluboce neměnný. predict poskytuje dosavadní trojici, predict_with_interval_90 přidává dvě volitelné meze. Dataclass sama obsah nevaliduje, nic netrénuje a nepřistupuje k síti; from_directory načítá artefakty samostatně. Nové rozhraní používá ModelAServingService, které následně ověřuje výsledky.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-9ebff01accff85d9"></a>
### `LightGbmPredictorBundle.predict`

**ID:** `SYMBOL-9ebff01accff85d9` · **Umístění:** `backend/services/model_service.py:104`

```python
predict(self, features: Sequence[float]) -> tuple[float, float, float]
```

Zachovává rozhraní bodového odhadu a 80% intervalu.

**Vstupy, výsledek, účinky a meze:** Předá features do predict_with_interval_90 a vrátí první tři prvky: bod, dolní a horní 80% mez v mmol/l. Další dvě hodnoty zahodí, bez dalšího výpočtu. Chyby volané metody propagují. Dosavadní volající trojice nemusí přejít na pětici. Izolované porovnání se starým původním tělem používá konstantní prediktory, nikoli skutečné trénované váhy.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-a3ecdd7948947991"></a>
### `LightGbmPredictorBundle.predict_with_interval_90`

**ID:** `SYMBOL-a3ecdd7948947991` · **Umístění:** `backend/services/model_service.py:110`

```python
predict_with_interval_90(self, features: Sequence[float]) -> tuple[float, float, float, float | None, float | None]
```

V jednom průchodu modely získá bod, 80% meze a dostupné 90% meze.

**Vstupy, výsledek, účinky a meze:** features:Sequence[float] převádí na jeden řádek. Bodový a každý dodaný kvantilový model volá jednou, výsledky float přeřadí vzestupně podle setříděných kvantilů. Profilová větev používá původní kalibrátor s features[0] a features[7], vybere bounds[0.80] a bounds.get(0.90,(None,None)). Bez profilu vyžaduje conformal_offset_mmol, rozšíří q0.10/q0.90 o tento posun a vrátí None/None pro 90 %. Bez obou kalibrací ValueError; chyby modelů, chybějících kvantilů či krátkého vektoru propagují. Nevynucuje konečnost ani vnoření vůči bodu; to dělá serving. Žádná DB, síť nebo zpětné doplňování starých predikcí.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-96a479f3d81143a7"></a>
### `PredictionResponse`

**ID:** `SYMBOL-96a479f3d81143a7` · **Umístění:** `backend/services/model_service.py:154`

```python
PredictionResponse()
```

Přenáší výsledek predikce včetně volitelného 90% intervalu.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass nese status/reason, at/target_at, verze a model_id, trojici bod/80% meze a nově interval_90_low_mmol/high_mmol s defaultem None na konci. Čísla jsou v mmol/l. Konstruktor sám nevaliduje soulad stavu a čísel. Vytváří serving, normalizuje shadow; nejde o nové veřejné mobilní API. Starý pomocný ShadowRecord tato dvě pole nepřebírá.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-3a32e78ed2b6ac10"></a>
### `_valid_interval_90`

**ID:** `SYMBOL-3a32e78ed2b6ac10` · **Umístění:** `backend/services/model_service.py:172`

```python
_valid_interval_90(low90: object, high90: object, low80: float, high80: float) -> tuple[float | None, float | None]
```

Přijme pouze konečné 90% meze obsahující předaný 80% interval.

**Vstupy, výsledek, účinky a meze:** low90/high90:object mohou být None; chybí-li jedna, vrací dvojici None. Jinak obě převede float a zachytí TypeError/ValueError. Odmítne nekonečno/NaN a nerovnosti low90>low80 nebo high80>high90. Rovnost je povolená; nic nerozšiřuje ani nedopočítává. low80/high80 předpokládá již validované službou. Komentář nikdy nevyhodí je širší než skutečná ochrana: float obrovského int vyvolá nezachycený OverflowError, jiné vlastní výjimky také nejsou obecně zachyceny. Čistý helper serving, bez I/O.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-6404aff73866299e"></a>
### `ModelAServingService.predict`

**ID:** `SYMBOL-6404aff73866299e` · **Umístění:** `backend/services/model_service.py:211`

```python
predict(self, contract: CgmDataContract, at: datetime) -> PredictionResponse
```

Ověří kauzální příznaky a základní predikci, potom připojí platné 90% meze.

**Vstupy, výsledek, účinky a meze:** Nejprve features_at, při nedostupnosti návrat unavailable. Pokud prediktor má callable predict_with_interval_90, očekává pětici; jinak použije trojici predict a None/None. Kontroluje konečnost bodu a 80% mezí, odmítne jejich křížení, rozšíří je o nezměněný bod a odmítne šířku větší než nakonfigurovaný limit. Teprve potom _valid_interval_90 porovná dodané 90% meze s výsledným 80% intervalem. Neplatná devadesátka nezmění platný bod/80%, ale skončí None/None. Výjimka prediktoru nebo špatná délka pětice propaguje; vnější _call_model má vlastní hranici. Bez DB/sítě, nedělá fyziologický clamp.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

## Modul `backend/services/model_shadow_service.py`

<a id="symbol-bd8e97a08da04a09"></a>
### `ModelInferResult`

**ID:** `SYMBOL-bd8e97a08da04a09` · **Umístění:** `backend/services/model_shadow_service.py:83`

```python
ModelInferResult()
```

Sdružuje normalizovaný výsledek modelu pro stínový sběr.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass má původních osm polí status/reason/bod/80% meze/model_id/contract_version/latency_ms; za nimi nová interval_90_low/high s defaultem None. Původní poziční konstrukce osmi hodnot je zachována. Čísla v mmol/l, latence v ms. Konstruktor sám nevaliduje; _coerce_infer_result vytváří konzistentní stav a run_shadow_cycle předává pole do řádku. Nejde o živý dotaz ani o potvrzení nasazení schématu.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-0c77c357c171659c"></a>
### `_coerce_interval_90`

**ID:** `SYMBOL-0c77c357c171659c` · **Umístění:** `backend/services/model_shadow_service.py:373`

```python
_coerce_interval_90(raw: object, low80: float, high80: float) -> Tuple[Optional[float], Optional[float]]
```

Převede dostupnou dvojici názvů 90% mezí na platný vnořený interval.

**Vstupy, výsledek, účinky a meze:** Přijímá objekt raw a validní low80/high80. Pro každou stranu nejprve bere interval_90_low/high; pokud je None, použije interval_90_low_mmol/high_mmol. Obě konvence lze takto i smíchat. _safe_float musí vrátit dvě konečná čísla a platí low90<=low80<=high80<=high90. Neplatný údaj vrátí None/None, nikoli 80% meze. Celý blok zachytí Exception včetně chyby property/OverflowError; BaseException jako přerušení sem obecně nespadá. Čistý helper, volá jej normalizátor jen pro stav ok.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-06c34dc9f2e1f133"></a>
### `_coerce_infer_result`

**ID:** `SYMBOL-06c34dc9f2e1f133` · **Umístění:** `backend/services/model_shadow_service.py:401`

```python
_coerce_infer_result(raw: object, latency_ms: float) -> ModelInferResult
```

Normalizuje odpověď modelu a přebírá 90% interval pouze u platného výsledku.

**Vstupy, výsledek, účinky a meze:** Podporuje atributy ModelInferResult i PredictionResponse. available/ok normalizuje na ok, jiný status na unavailable. Kontroluje konečný bod, přítomné a nekřížící se 80% meze a zahrnutí bodu. Chybné jádro vrací unavailable s důvodem; teprve pro ok zavolá _coerce_interval_90. Nedostupná odpověď má všech pět čísel None. ModelInferResult může předat vlastní latency_ms; typ této latence se nově nevaliduje. Chyby čtení/parsing mění na model_output_unparseable. Volá _call_model před rollback evidencí a ukládáním.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-056bc72261f5cf55"></a>

### `run_shadow_cycle`

**ID:** `SYMBOL-056bc72261f5cf55` · **Umístění:** `backend/services/model_shadow_service.py:926`

```python
run_shadow_cycle(db, user_id: Optional[int] = None) -> int
```

Připraví stínové pokusy vybraného účtu a předá je existující ukládací cestě včetně intervalů a kotvy.

**Vstupy:** Předaná DB session a volitelný user_id. Pouze None spouští konfiguraci přes shadow_user_id; explicitní argument má přednost a zde se nekonvertuje ani neověřuje.

**Výsledek:** 0 při nenastavení účtu, bez aktivních zdrojů či triggerů; jinak délka připravených to_insert řádků, nikoli potvrzený počet po DB konfliktech.

**Postup:** Nejprve vyřeší účet; při None skončí před _utcnow a před datovými loadery. Jinak použije stávající MAX_BACKFILL a watermarky zdrojů, fair-share/dedupe kandidátů, log cyklu a deterministické pořadí. Načte společnou historii, pro každý decision_at jednou získá model/rapid/kotvu a sdílí je mezi zdroji. Doplní intervaly a případný ingest kotvy, předá řádky _insert_predictions a vrátí jejich délku.

**Účinky:** V pracovní větvi čte data, volá existující modelovou cestu, loguje a deleguje DB zápis. Nenastavená vstupní větev předanou session pro tyto operace nepoužije.

**Chyby a hranice:** Bez celkového místního catch. Resolver, loadery, konstrukce kontraktu nebo zápis mohou propagovat; fail-safe chování dílčí inference má vlastní přijatou implementaci. Samotný explicitní user_id nevynucuje účet scheduleru ani neprokazuje existenci uživatele.

**Volající a návaznosti:** _run_once předává jedno vyřešené UID explicitně; interní/research callery mohou předat jiné ID. Rollback a source-family helpery se zde nepřebírají znovu.

**Čas a souběh:** Asynchronní pracovní cyklus; účet je zvolený na vstupu.0 a záporné explicitní ID nepovažuje za None. Výběr účtu nemění kauzální čas ani modelové prahy.

**Rozsah doložení:** Aktuální kód přečten staticky. Konfigurace, SQL, model ani aplikace se při této kontrole nespouštěly; nejde o důkaz sběru, instalace nebo nasazení.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).



## Modul `backend/models/model_shadow_prediction.py`

<a id="symbol-8aa61433c9043b15"></a>
### `ModelAShadowPrediction`

**ID:** `SYMBOL-8aa61433c9043b15` · **Umístění:** `backend/models/model_shadow_prediction.py:53`

```python
ModelAShadowPrediction(Base)
```

Definuje uložený pokus predikce a následné párování se skutečností.

**Vstupy, výsledek, účinky a meze:** Jeden řádek po účtu, času rozhodnutí a zdroji, s unikátním klíčem a indexem pro chybějící actual. Nové interval_90_low/high jsou nullable Float bez defaultu, jednotka mmol/l; definice odpovídá migraci 0103. Null může být starý řádek, chybějící kalibrace nebo odmítnutá doplňková dvojice. Model sám nevynucuje matematické vnoření a neprovádí backfill. Tabulka obsahuje skutečné zdravotní hodnoty; není veřejným agregátem ani důkazem vlivu na dávkování. Úplná pole a vazby jsou v datovém slovníku.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

## Modul `backend/migrations/versions/0103_model_shadow_interval_90.py`

<a id="symbol-52b8be046d48759f"></a>
### `_column_exists`

**ID:** `SYMBOL-52b8be046d48759f` · **Umístění:** `backend/migrations/versions/0103_model_shadow_interval_90.py:41`

```python
_column_exists(table: str, column: str) -> bool
```

Ověří existenci jednoho sloupce v aktuálním spojení migrace.

**Vstupy, výsledek, účinky a meze:** table/column:str, sa.inspect(op.get_bind()), nejprve has_table. Pokud tabulka není, vrací False; jinak any přes názvy get_columns. Bez vlastní cache a zachytávání výjimek; reálné použití introspektuje DB. Volají upgrade/downgrade. Test použil explicitní inspector, žádné skutečné spojení.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-73283c7b521bc771"></a>
### `upgrade`

**ID:** `SYMBOL-73283c7b521bc771` · **Umístění:** `backend/migrations/versions/0103_model_shadow_interval_90.py:48`

```python
upgrade() -> None
```

Přidá dva chybějící nullable sloupce 90% intervalu.

**Vstupy, výsledek, účinky a meze:** Migrace 0103 navazuje na 0102. Iteruje COLUMNS v pořadí low/high; pokud sloupec chybí, op.add_column s Float, nullable=True a komentářem. Bez defaultu, backfillu, změny stávajících hodnot či indexů. Opakování při existující tabulce a sloupcích nic nepřidá. Při chybějící tabulce helper vrátí False a add_column selže; deklarovaná idempotence nenahrazuje existenci předchozího schématu. Transakční hranici řídí Alembic, helper sám nedělá commit/rollback.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

<a id="symbol-edc8260b009ecf9b"></a>
### `downgrade`

**ID:** `SYMBOL-edc8260b009ecf9b` · **Umístění:** `backend/migrations/versions/0103_model_shadow_interval_90.py:57`

```python
downgrade() -> None
```

Odstraní existující doplňkové sloupce v opačném pořadí.

**Vstupy, výsledek, účinky a meze:** Iteruje reversed(COLUMNS), pro nalezený sloupec volá op.drop_column. Při opakování nebo neexistující tabulce nemá co odstraňovat. Odstraní i již uložené 90% meze; nejde o bezztrátovou obnovu dat. Žádný vlastní commit, potvrzení uživatele či ochranná záloha uvnitř funkce. Dokumentační běh migraci proti databázi nespouštěl.

**Souvislosti:** [Tok a podmínky intervalu](../../technika/model-a-interval-90.md), [datový slovník](../../technika/data/souhlasy.md#db-model-a-shadow-predictions).

