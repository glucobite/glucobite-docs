# Regresní testy přenosu 90% intervalu

[Reference](../README.md) · [Výklad testů](../../vyvoj/model-a-interval-90-testy.md) · [Implementace](model-a-interval-90.md)

Vlastník: vývoj Modelu A a testů backendu. Úplná statická reference 35 symbolů včetně 12 testových funkcí; dva z nich (pomocná funkce a jeden test) jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód, takže veřejný soubor má 11 testových funkcí; tento modul nebyl při této revizi spuštěn. [Platnost vydání](../../zmeny/vydani.md).

## Modul `backend/tests/test_u7_9_interval_90_2026_10_15.py`

<a id="symbol-ffd93be5d9948e87"></a>
### `setup_schema`

**ID:** `SYMBOL-ffd93be5d9948e87` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:44`

```python
setup_schema()
```

Nahrazuje session fixture vytvoření databázového schématu prázdným průchodem.

**Vstupy, výsledek, účinky a meze:** Pytest fixture pouze yield; sama DB nevytváří ani nemaže. Soubor popisuje běh s --noconftest. Přítomnost prázdné fixture nezaručuje, že libovolné další importy či jiné fixtures jsou bez vedlejších účinků. Dokumentační reference tuto sadu nově nespouštěla.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-1ad7db44bc89e73b"></a>
### `_ConstModel`

**ID:** `SYMBOL-1ad7db44bc89e73b` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:49`

```python
_ConstModel()
```

Zastoupí naučený prediktor konstantním výsledkem.

**Vstupy, výsledek, účinky a meze:** Drží jednu číselnou value a predict vrací jednoprvkový list. Nevlastní modelové váhy, neodhaduje závislost na vektoru. Používá _bundle jako bodový a šest kvantilových modelů.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-9e8e556ca777441d"></a>
### `_ConstModel.__init__`

**ID:** `SYMBOL-9e8e556ca777441d` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:50`

```python
__init__(self, value: float)
```

Uloží konstantu pro syntetický prediktor.

**Vstupy, výsledek, účinky a meze:** Value float se uloží beze změny; žádná validace, inference, DB nebo síť.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-67365b7e2018f0e7"></a>
### `_ConstModel.predict`

**ID:** `SYMBOL-67365b7e2018f0e7` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:53`

```python
predict(self, row)
```

Vrátí očekávaný jednoprvkový modelový výstup.

**Vstupy, výsledek, účinky a meze:** Parametr row se ignoruje, výstup [self.value]. Testuje tvar adaptéru, nikoli citlivost skutečného modelu na vstupy.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-933e28c04ddeeae2"></a>
### `_features`

**ID:** `SYMBOL-933e28c04ddeeae2` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:70`

```python
_features(anchor: float=5.6, slope: float=0.01) -> list[float]
```

Sestaví syntetický vektor příznaků s určenou kotvou a sklonem.

**Vstupy, výsledek, účinky a meze:** List nul délky FEATURE_NAMES, index 0=anchor default 5.6mmol/l, index 7=slope default 0.01mmol/l/min. Všechny ostatní hodnoty 0. Neověřuje skutečný sběr wearable nebo předzpracování. Používají bundle testy.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-93dafb1a2b1f81e2"></a>
### `_bundle`

**ID:** `SYMBOL-93dafb1a2b1f81e2` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:77`

```python
_bundle(*, profile=_PROFILE, conformal=None) -> LightGbmPredictorBundle
```

Sestaví prediktorový balík se stálými bodovými a kvantilovými modely.

**Vstupy, výsledek, účinky a meze:** Profile default _PROFILE, conformal defaultNone. Používá aktuální FEATURE_VERSION/FEATURE_NAMES a contract cgm-contract-v2. Point5.7, kvantily 0.05/0.10/0.25/0.75/0.90/0.95 s konstantami 3.9/4.3/5.0/6.2/6.9/7.4. Profile má fallback qhat0.1/0.2/0.3 pro 50/80/90%. Vytváří objekt služby, nečte skutečné artefakty.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-4a7888f966fc9fc1"></a>
### `_readings`

**ID:** `SYMBOL-4a7888f966fc9fc1` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:90`

```python
_readings()
```

Dodá syntetickou pravidelnou historii CGM pro serving testy.

**Vstupy, výsledek, účinky a meze:** Od 2026-01-01UTC vytvoří RawCgmReading každých 5min včetně 0 až 65, hodnota 5+minute/60mmol/l, available_at=timestamp, zdrojdexcom a syntetickýserial. Rozhodný čas je 60min. Vrací list a tentočas; vstup obsahuje i pozdější 65min řádek a původní kontrakt musí pracovat kauzálně.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-f95e275f8eb9be44"></a>
### `_Fake90Predictor`

**ID:** `SYMBOL-f95e275f8eb9be44` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:103`

```python
_Fake90Predictor()
```

Zastoupí prediktor, který umí vrátit i doplňkové 90% meze.

**Vstupy, výsledek, účinky a meze:** Drží předanou output, statická metadata aktuálního kontraktu/příznaků. Predict vrátí první 3, predict_with_interval_90 celý vstup. Umožňuje zkoušet validaci serving bez vah a trénování.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-d4bcc4a2b9092ddb"></a>
### `_Fake90Predictor.__init__`

**ID:** `SYMBOL-d4bcc4a2b9092ddb` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:109`

```python
__init__(self, output)
```

Uloží testovou trojici nebo pětici výsledku.

**Vstupy, výsledek, účinky a meze:** Output se nekontroluje, záměrně může obsahovat None/NaN/nekonečno pro následující test. Žádné I/O.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-729fb8d68249c9d7"></a>
### `_Fake90Predictor.predict`

**ID:** `SYMBOL-729fb8d68249c9d7` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:112`

```python
predict(self, features)
```

Vrátí kompatibilní první tři hodnoty syntetického výsledku.

**Vstupy, výsledek, účinky a meze:** Features se ignorují, vrací output[:3]. Starší rozhraní bod/low80/high80.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-5f3b964b48784b9d"></a>
### `_Fake90Predictor.predict_with_interval_90`

**ID:** `SYMBOL-5f3b964b48784b9d` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:115`

```python
predict_with_interval_90(self, features)
```

Vrátí celý syntetický výsledek včetně 90% dvojice.

**Vstupy, výsledek, účinky a meze:** Features se ignorují. Serving teprve kontroluje obsah/tvar. Tato metoda nic nekalibruje.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-983c4bda495619c7"></a>
### `_serve`

**ID:** `SYMBOL-983c4bda495619c7` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:119`

```python
_serve(output, width=5.0)
```

Prožene syntetický prediktor skutečnou serving službou.

**Vstupy, výsledek, účinky a meze:** Output a width default 5.0mmol/l. Získá _readings, vytvoří ModelAServingService s _Fake90Predictor a maximum_interval_width_mmol, poté CgmDataContract a predict na rozhodnýčas. Vrátí PredictionResponse, bez DB. Používají hlavní serving testy.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-6b6e5fab80fba1c6"></a>
### `test_profil_vraci_90_a_80_je_beze_zmeny_2026_10_15`

**ID:** `SYMBOL-6b6e5fab80fba1c6` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:128`

```python
test_profil_vraci_90_a_80_je_beze_zmeny_2026_10_15()
```

Kontroluje přenos 80/90% mezí z rekalibračního profilu a kompatibilitu starého predict.

**Vstupy, výsledek, účinky a meze:** Bundle a features, pětice z predict_with_interval_90. Očekávání odvozuje voláním téže produkční fixed_bounds_from_recalibration_profile; proto jde o integrační shodu, nikoli nezávislé přepočítání kalibračního algoritmu. Asserty bod5.7, obě dvojice, přísně širší 90 a shodná stará trojice.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-36e2cc2316850089"></a>
### `test_conformal_bundle_90_je_none_2026_10_15`

**ID:** `SYMBOL-36e2cc2316850089` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:146`

```python
test_conformal_bundle_90_je_none_2026_10_15()
```

Ověřuje nepřítomnost 90% mezí u balíku se samotným konformním posunem.

**Vstupy, výsledek, účinky a meze:** ProfileNone a offset 0.4mmol/l → bod5.7, low 4.3−0.4, high 6.9+0.4,90None/None. Stejnou trojici musí vrátit starý predict. Nevymýšlí 90% interval z80% kalibrace.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-0f6c7c16d942dc15"></a>
### `test_serving_nese_90_a_80_beze_zmeny_2026_10_15`

**ID:** `SYMBOL-0f6c7c16d942dc15` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:155`

```python
test_serving_nese_90_a_80_beze_zmeny_2026_10_15()
```

Ověřuje běžný přenos platně vnořeného intervalu do odpovědi.

**Vstupy, výsledek, účinky a meze:** Vstup 6,5,7,4.5,7.6mmol/l → available, nezměněnýbod/80 a90dvojice. Bez skutečného modelu.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-b48094682f43f092"></a>
### `test_serving_90_neobsahuje_80_je_none_2026_10_15`

**ID:** `SYMBOL-b48094682f43f092` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:163`

```python
test_serving_90_neobsahuje_80_je_none_2026_10_15()
```

Ověřuje zahození užší horní 90% meze bez poškození platného jádra.

**Vstupy, výsledek, účinky a meze:** Vstup 6,5,7,4.5,6.8mmol/l poruší high80<=high90. Očekává available,80[5,7] a90None/None. Nekontroluje odmítnutí celé predikce, protože to není kontrakt této doplňkové větve.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-c4e56b98573fe590"></a>
### `test_serving_90_nan_nebo_chybi_je_none_2026_10_15`

**ID:** `SYMBOL-c4e56b98573fe590` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:172`

```python
test_serving_90_nan_nebo_chybi_je_none_2026_10_15()
```

Prověří tři varianty chybějící nebo nekonečné doplňkové dvojice.

**Vstupy, výsledek, účinky a meze:** Pro low90/high90 (NaN,8),(None,None),(4,Infinity) se zachová available jádro 6/[5,7], obě 90mezeNone. Tyto tři vstupy jsou uvnitř jednoho pytest testu, nikoli tři samostatné testové funkce.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-85abd0106c137c10"></a>
### `test_serving_bez_metody_90_je_none_2026_10_15`

**ID:** `SYMBOL-85abd0106c137c10` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:180`

```python
test_serving_bez_metody_90_je_none_2026_10_15()
```

Zachovává kompatibilitu prediktoru, který poskytuje jen původní trojici.

**Vstupy, výsledek, účinky a meze:** Lokální TripleOnly má metadata a predict, nemá predict_with_interval_90. Syntetická historie→available a chybějící low90. Test přímo assertuje jen dolní 90pole; úplnost dvojice je součástí jiných kontrol implementace.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-dff39f941dbc5f80"></a>
### `test_serving_bez_metody_90_je_none_2026_10_15.TripleOnly`

**ID:** `SYMBOL-dff39f941dbc5f80` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:181`

```python
TripleOnly()
```

Zastupuje starší rozhraní prediktoru uvnitř testu kompatibility.

**Vstupy, výsledek, účinky a meze:** Statická metadata a jediná metoda predict; nová metoda záměrně neexistuje. Žádná paměť vah ani učení.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-e6005d731e15572e"></a>
### `test_serving_bez_metody_90_je_none_2026_10_15.TripleOnly.predict`

**ID:** `SYMBOL-e6005d731e15572e` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:187`

```python
predict(self, features)
```

Vrátí pevnou starší trojici bez 90% mezí.

**Vstupy, výsledek, účinky a meze:** Ignoruje features a vrací 6.0,5.0,7.0mmol/l. Spouští náhradní cestu původního serving rozhraní.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-cf47bc524871b610"></a>
### `test_brana_too_wide_ridi_jen_80_2026_10_15`

**ID:** `SYMBOL-cf47bc524871b610` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:198`

```python
test_brana_too_wide_ridi_jen_80_2026_10_15()
```

Dokládá, že abstence podle šířky zůstává vázaná na 80% interval.

**Vstupy, výsledek, účinky a meze:** První vstup 80[4,8] šířka 4 a90[1.5,10.5] šířka 9 při limitu 5 musí projít. Druhý 80[3,9] šířka 6→prediction_interval_too_wide. Nejde o klinické potvrzení vhodnosti šířkového limitu.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-640a14af80e2b885"></a>
### `test_shadow_coerce_prevezme_90_z_prediction_response_2026_10_15`

**ID:** `SYMBOL-640a14af80e2b885` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:209`

```python
test_shadow_coerce_prevezme_90_z_prediction_response_2026_10_15()
```

Kontroluje mapování odpovědních názvů 90% polí do shadow výsledku.

**Vstupy, výsledek, účinky a meze:** SimpleNamespace statusavailable a fields interval_90_*_mmol s4.5/7.6; _coerce_infer_result latency 1ms → statusok, jádro 6/[5,7], nové90fields4.5/7.6. Bez ukládání.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-05c5a14beb4d044d"></a>
### `test_shadow_coerce_neplatne_90_zahodi_a_80_necha_2026_10_15`

**ID:** `SYMBOL-05c5a14beb4d044d` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:222`

```python
test_shadow_coerce_neplatne_90_zahodi_a_80_necha_2026_10_15()
```

Kontroluje vnoření i zpětnou kompatibilitu ModelInferResult.

**Vstupy, výsledek, účinky a meze:** Nativní dataclass má 80[5,7],90[5.2,7.6]→90None/None,80zůstává. Původní osmipoložkový konstruktor musí dál existovat a defaultlow90None. Nevytváří skutečný DB záznam.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-e63d3a2a00db9d58"></a>
### `test_shadow_insert_radek_nese_90_2026_10_15`

**ID:** `SYMBOL-e63d3a2a00db9d58` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:236`

```python
test_shadow_insert_radek_nese_90_2026_10_15(monkeypatch)
```

Ověřuje připravený INSERT podklad shadow cyklu bez skutečné databáze.

**Vstupy, výsledek, účinky a meze:** Monkeypatch času, zdrojů,watermarků,triggerů,rawloaderu,insertu,logu,modelu. Původní run_shadow_cycle dostane object() a user1; očekává jedenpřipravenýřádek s jádrem a90. Dále čte ORM deklaraci a oba sloupce musí mít nullableTrue. Fake_insert nic nepotvrzuje v DB; test tedy není PostgreSQL INSERT nebo migrace.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-124dc8c2df0e6fce"></a>
### `test_shadow_insert_radek_nese_90_2026_10_15.lambda#1`

**ID:** `SYMBOL-124dc8c2df0e6fce` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:240`

```python
lambda
```

Zafixuje čas shadow cyklu na syntetický okamžik.

**Vstupy, výsledek, účinky a meze:** Nahrazuje svc._utcnow, vrací 2026-10-15T12:00UTC. Během testu nevychází z reálných hodin; monkeypatch obnoví původní hodnotu.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-f4556a549caf3259"></a>
### `test_shadow_insert_radek_nese_90_2026_10_15.fake_sources`

**ID:** `SYMBOL-f4556a549caf3259` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:242`

```python
fake_sources(db, user_id, floor)
```

Nahradí dotaz aktivních zdrojů jednou CGM rodinou.

**Vstupy, výsledek, účinky a meze:** Async db,user_id,floor se ignorují, vrací[dexcom_share]. Žádné čtení DB.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-ac85ac8d76a273af"></a>
### `test_shadow_insert_radek_nese_90_2026_10_15.fake_watermarks`

**ID:** `SYMBOL-ac85ac8d76a273af` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:245`

```python
fake_watermarks(db, user_id)
```

Předstírá prázdné watermarky zdrojů.

**Vstupy, výsledek, účinky a meze:** Async vrátí{}, takže připravenýtrigger není zablokován předchozím zpracováním. Nečte historii.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-7bfa760850149324"></a>
### `test_shadow_insert_radek_nese_90_2026_10_15.fake_triggers`

**ID:** `SYMBOL-7bfa760850149324` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:248`

```python
fake_triggers(db, user_id, source, since, limit)
```

Dodá jediný syntetický spouštěcí čas.

**Vstupy, výsledek, účinky a meze:** Async použije předanýsource a časdecision=now−3min pro ShadowTrigger. Ostatní vstupy ignoruje; nic nehledá v databázi.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-7454be1a0c2cad47"></a>
### `test_shadow_insert_radek_nese_90_2026_10_15.fake_raw`

**ID:** `SYMBOL-7454be1a0c2cad47` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:251`

```python
fake_raw(db, user_id, start, end)
```

Zastoupí historická data prázdným seznamem.

**Vstupy, výsledek, účinky a meze:** Async vrátí[] pro libovolnédb/user/timewindow. Model je také nahrazen, takže test neověřuje kauzální výběr měření ani dostatek skutečné historie.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-0c94c18055442db3"></a>
### `test_shadow_insert_radek_nese_90_2026_10_15.fake_insert`

**ID:** `SYMBOL-0c94c18055442db3` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:254`

```python
fake_insert(db, rows)
```

Zachytí připravené shadow řádky do lokální mapy testu.

**Vstupy, výsledek, účinky a meze:** Async uloží list(rows) do captured[rows], žádnýSQLzápis/commit. Umožní následnou kontrolu 90polí.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-bd97636d63512bda"></a>
### `test_shadow_insert_radek_nese_90_2026_10_15.fake_log`

**ID:** `SYMBOL-bd97636d63512bda` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:257`

```python
fake_log(*args, **kwargs)
```

Potlačí vnější záznam cyklu během syntetického testu.

**Vstupy, výsledek, účinky a meze:** Async přijme libovolnéargs/kwargs a vrátíNone. Nevytváří skutečné logy.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-651e73e9dc5d3902"></a>
### `test_shadow_insert_radek_nese_90_2026_10_15.fake_model`

**ID:** `SYMBOL-651e73e9dc5d3902` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:260`

```python
fake_model(contract, at)
```

Vrátí pevný platný modelový výsledek pro shadow cyklus.

**Vstupy, výsledek, účinky a meze:** Async ignoruje contract/at, vrací ModelInferResultok,jádro 6/[5,7],90[4.5,7.6],latence 1ms a syntetickámetadata. Ověřuje přenos, nikoli samotný model.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-dbc976767c2789b2"></a>
### `test_migrace_0103_jen_dva_nullable_sloupce_2026_10_15`

**ID:** `SYMBOL-dbc976767c2789b2` · **Umístění:** `backend/tests/test_u7_9_interval_90_2026_10_15.py:287`

```python
test_migrace_0103_jen_dva_nullable_sloupce_2026_10_15()
```

Kontroluje deklaraci a zdrojové hranice migrace 0103 bez jejího spuštění.

**Vstupy, výsledek, účinky a meze:** Importuje modul, assertuje revision 0103/down0102,tabulku,jména 2 sloupců a callableupgrade/downgrade. Ve zdroji po odstraněnídocstringu zakazuje execute,server_default,create_table,alter_column,create_index,nullableFalse,UPDATE,INSERT; požadujenullableTrue. Prochází soubory migrací a hledá přesný text down_revision=0102, očekává jedinýnázev. Je to textová strukturální kontrola, nikoli parser libovolného Alembic grafu ani důkaz aplikovaného schématu.

**Souvislosti:** [Meze regresního důkazu](../../vyvoj/model-a-interval-90-testy.md), [tok 90% intervalu](../../technika/model-a-interval-90.md), [M4 výpočet](../../medicina/model-a-hodnoceni.md) a [zásady testování](../../vyvoj/testovani.md).

<a id="symbol-ad6b6589ea54e760"></a>
### `_export_columns`

**ID:** `SYMBOL-ad6b6589ea54e760` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_u7_9_interval_90_2026_10_15.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-6e07aee33679c72e"></a>
### `test_export_a_harness_m4_spocita_90_pokryti_2026_10_15`

**ID:** `SYMBOL-6e07aee33679c72e` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_u7_9_interval_90_2026_10_15.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

