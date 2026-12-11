# IOB: úplná reference výpočtu a časové osy

[Reference](../README.md) · [Výklad a souvislosti](../../technika/iob-timeline.md)

Vlastník: backend, IOB a časová osa. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

61 kontrol vykonalo původní výpočty a SQL na RAM SQLite s výslovně minimálními testovacími modely dávek/CGM, původním IOBTimeline a adaptérem UTC. Obaly rozsáhlého přepočtu použily záznamník volání. Produkční DB, HTTP a skutečný procesový souběh ověřeny nebyly. Jedna dřívější karta zapůsobeného inzulinu se v celkovém registru nepočítá podruhé.


## `backend/services/iob_service.py` — celý modul


<a id="cfg-59a3511f2dc6a037"></a>
**Místo čtení konfigurace `IOB_DIA`** (`CFG-59a3511f2dc6a037`, ř. 72, `os.environ.get`, výchozí `300`, jednotka minuty). Při importu modulu se hodnota převede přes `int` na konstantu `DIA_MINUTES`; text, který není celé číslo, vyvolá chybu už při importu. Funkce výpočtu časové osy v tomto modulu konstantu nepoužívají, dobu působení berou z tabulky podtypů nebo z osobních parametrů. Konstantu čtou `meal_protocol_rebuild` (dolní mez délky doznívání při výběru dotčených jídel) a `recalc_invalidation` (maximum s tabulkou podtypů pro začátek okna přepočtu). Význam doby působení: [CALC-IOB-PARAMETRY](../../medicina/iob.md); výklad konstant: [časová osa IOB](../../technika/iob-timeline.md).

<a id="cfg-83590e168ac77398"></a>
**Místo čtení konfigurace `IOB_PEAK`** (`CFG-83590e168ac77398`, ř. 73, `os.environ.get`, výchozí `75`, jednotka minuty). Převede se přes `int` na konstantu `IOB_PEAK` se stejným rizikem chyby při importu. Žádný další kód backendu ji na HEAD nečte; vrchol křivky se bere z tabulky podtypů nebo z osobních parametrů, takže změna proměnné výpočet nezmění. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-77d371e6178d9eb2"></a>

### `_get_iob_params_for_subtype`

Identita `SYMBOL-77d371e6178d9eb2`.

```python
_get_iob_params_for_subtype(subtype: Optional[str], tabulka: Optional[Dict[str, Dict[str, int]]]=None) -> Dict[str, int]
```

Vrátí DIA/peak podtypu bez ohledu na velikost písmen; jinak NovoRapid předané tabulky, nebo globální kompatibilní NovoRapid.

**Účinky, chyby a čas:** Čisté, nevaliduje parametry a vrací přímo vnitřní mapu. None tabulka znamená před-B7; prázdná tabulka také skončí globálním fallbackem.

**Návaznosti a ověření:** Všechny příspěvky IOB i výzkumné adaptéry; fallback skutečně ověřen.


<a id="symbol-65f6c4b73652c820"></a>

### `_tabulka_parametru`

Identita `SYMBOL-65f6c4b73652c820`.

```python
_tabulka_parametru(iob_params, t: Optional[datetime]) -> Dict[str, Dict[str, int]]
```

None nahradí kompatibilní tabulkou, objekt s k_casu zavolá pro zadaný čas, jinou mapu vrátí přímo.

**Účinky, chyby a čas:** Čisté či účinky dodaného objektu. Nekopíruje a nekontroluje, zda nalezený atribut k_casu je volatelný.

**Návaznosti a ověření:** Výpočet vybírá čas výsledku; zapůsobený inzulin jednou zafixuje čas startu.


<a id="symbol-354a51b3e83e8ffe"></a>

### `max_dia`

Identita `SYMBOL-354a51b3e83e8ffe`.

```python
max_dia(iob_params=None) -> int
```

Vrátí maximum DIA kompatibilní tabulky, výsledek metody max_dia objektu nebo maximum předané mapy.

**Účinky, chyby a čas:** Čisté, prázdná mapa ValueError; historický objekt zahrnuje staré hodnoty.

**Návaznosti a ověření:** Dávkový lookback; ověřeny globální 300 a objektových540 minut.


<a id="symbol-d32f3db3f5d4c43f"></a>

### `_detect_subtype_from_name`

Identita `SYMBOL-d32f3db3f5d4c43f`.

```python
_detect_subtype_from_name(insulin_name: Optional[str]) -> Optional[str]
```

Najde první podřetězec v pevném pořadí mapy; názvy převede na malá písmena, neznámý vrátí None.

**Účinky, chyby a čas:** Čisté. Vícenásobný název vyhrává pořadím, lispro před lyumjev; novomix mapuje na novorapid.

**Návaznosti a ověření:** Fallback po per-dose/per-pen; obě neobvyklé kombinace synteticky ověřeny.


<a id="symbol-28ac42aa7d45359c"></a>

### `_is_rapid`

Identita `SYMBOL-28ac42aa7d45359c`.

```python
_is_rapid(insulin_type: Optional[str]) -> bool
```

None pokládá za rychlý; neprázdný jiný typ přijímá jen podle sedmi názvů kanonické RAPID_TYPES.

**Účinky, chyby a čas:** Čisté, neodstraňuje mezery; samotný typ lyumjev neprojde, podtyp lyumjev při typu rapid ano.

**Návaznosti a ověření:** Agregátor i zapůsobený inzulin; rozdíl proti analýze náběhu výslovně vysvětlen.


<a id="symbol-5c3fa97822109c08"></a>

### `_is_fiasp`

Identita `SYMBOL-5c3fa97822109c08`.

```python
_is_fiasp(insulin_name: Optional[str]) -> bool
```

Přesně porovná lower/strip název proti legacy množině Fiasp.

**Účinky, chyby a čas:** Čisté, None False.

**Návaznosti a ověření:** Kompatibilní čtvrtý krok rozpoznání podtypu, skutečně vykonán.


<a id="symbol-fccde6af6cf45ddb"></a>

### `_iob_fraction_biexp`

Identita `SYMBOL-fccde6af6cf45ddb`.

```python
_iob_fraction_biexp(t: float, dia: float, peak: float) -> float
```

Vrátí exponenciální zbývající frakci; t≤0 dává 1, t≥DIA0, vnitřní výsledek omezí do 0–1.

**Účinky, chyby a čas:** Čisté, bez validace parametrů. Vrchol DIA/2 dělí nulou; historický identifikátor není správný název dvou exponenciál.

**Návaznosti a ověření:** Přesná rovnice v medicínské kapitole, původní numerické ověření i nové hranice; široce sdílený runtime/výzkumný helper.


<a id="symbol-667f2865f1733862"></a>

### `_iob_fraction_linear`

Identita `SYMBOL-667f2865f1733862`.

```python
_iob_fraction_linear(t: float, dia: float) -> float
```

Vrátí lineární úbytek 1−t/DIA mezi 0 aDIA a krajní hodnoty 1/0.

**Účinky, chyby a čas:** Čisté, samostatný peak nemá.

**Návaznosti a ověření:** Pouze kompatibilní konfigurační větev linear, poloviční hodnota skutečně ověřena.


<a id="symbol-8937213e238ad80f"></a>

### `calculate_iob_at_time`

Identita `SYMBOL-8937213e238ad80f`.

```python
calculate_iob_at_time(doses: List[InsulinDose], timestamp: datetime, pen_subtypes: Optional[Dict[str, str]]=None, iob_params=None) -> Tuple[float, int]
```

Vybere tabulku v čase výsledku, filtruje rychlé/budoucí/vypršené dávky, určí podtyp, sečte modelové zbytky a vrátí round 3 plus počet aktivních dávek.

**Účinky, chyby a čas:** Čisté, nevyřazuje smazání ani prime, nevaliduje zápornou či nulovou částku. Počet se zvyšuje pro způsobilou dávku i při 0U.

**Návaznosti a ověření:** Kalkulačka, jídelní protokol, timeline, zapůsobený inzulin a výzkum; synteticky ověřeno pořadí všech významných větví a čas volby parametrů.


<a id="symbol-a2cc94d81dfda845"></a>

### `insulin_acted_in_window`

Identita `SYMBOL-a2cc94d81dfda845`.

```python
insulin_acted_in_window(doses: List[InsulinDose], start: datetime, end: datetime, pen_subtypes: Optional[Dict[str, str]]=None, iob_params=None) -> float
```

Vyřadí prime a pro oba konce zafixuje sadu platnou ve start; vrátí max(0, round(IOB_start + rychlé dávky v(start,end] − IOB_end,3)).

**Účinky, chyby a čas:** Čisté, smazání musí filtrovat volající. Neověřuje pořadí start/end; jde o modelový účinek, nikoli přímé měření.

**Návaznosti a ověření:** Odhad ISF, původní karta zachována i v ISF výkladu; hranice dávky na konci a jediné volání časové tabulky znovu ověřeny.


<a id="symbol-35423e7dc37dcbea"></a>

### `recalculate_iob_timeline`

Identita `SYMBOL-35423e7dc37dcbea`.

```python
recalculate_iob_timeline(db: AsyncSession, user_id: int, from_time: Optional[datetime]=None, to_time: Optional[datetime]=None, calculation_basis: str='pen_scan', pen_subtypes: Optional[Dict[str, str]]=None, iob_params=None) -> int
```

Načte parametry, dávky včetně lookbacku a CGM, vytvoří pětiminutovou osu, nahradí řádky okna a commitne; vrátí počet bodů.

**Účinky, chyby a čas:** DB čtení/delete/add_all/commit a log. Konec omezí nyní, začátek nezaokrouhluje ani globálně neomezuje. CGM dotaz smazané řádky vylučuje (`GlucoseReading.is_deleted.is_(False)`, RUN8 R1, 5. 11. 2026: smazaná ruční glykémie není vstup), filtry kvality nemá; duplicitní časy mohou zastavit párovací ukazatel. Yield po 200 bodech.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Dotaz na glykémie pro párování `cgm_value` časové osy vylučuje smazané řádky (`is_deleted` false, RUN8 R1, 5. 11. 2026). Vzorce IOB, dávky ani parametry se tím nemění; mění se jen to, které glykémie se k bodům osy přiřadí. Test `test_f9_nesaha_na_matematiku_2026_10_23.py` má pro `iob_service.py` vědomě přepsaný otisk s tímto zdůvodněním.

**Návaznosti a ověření:** Původní SQL nad RAM SQLite a původní model timeline, minimální vstupní modely/UTC adapter explicitní; mutex musí zajistit volající brána.


<a id="symbol-f2286bcd87a3adec"></a>

### `_round_to_5min`

Identita `SYMBOL-f2286bcd87a3adec`.

```python
_round_to_5min(dt: datetime) -> datetime
```

Zaokrouhlí minutu dolů na násobek 5, vynuluje sekundy/mikrosekundy, ponechá pásmo a datum.

**Účinky, chyby a čas:** Čisté, nezaměňuje lokální pásmo zaUTC.

**Návaznosti a ověření:** Full, nové dávky a kotva; ověřeno přesně z12:02:17 na 12:00.


<a id="symbol-00344c1926dc8a60"></a>

### `recalculate_iob_full`

Identita `SYMBOL-00344c1926dc8a60`.

```python
recalculate_iob_full(db: AsyncSession, user_id: int, from_time: Optional[datetime]=None, pen_subtypes: Optional[Dict[str, str]]=None) -> int
```

Bez začátku vybere nejstarší nesmazanou neprime dávku účtu nejvýše nyní; žádná dávka vrací 0. Začátek zaokrouhlí a deleguje timeline.

**Účinky, chyby a čas:** Čtecí dotaz a následná celá mutace/commit timeline. Nejstarší typ nefiltruje a nemá vlastní 400denní strop.

**Návaznosti a ověření:** Syntetická 500denní bazální dávka prokázala rozsah přes explicitní recorder; dlouhý skutečný přepočet ani produkční historie se neprováděly.


<a id="symbol-70f89e6dea9ef80f"></a>

### `recalculate_iob_since_new_doses`

Identita `SYMBOL-70f89e6dea9ef80f`.

```python
recalculate_iob_since_new_doses(db: AsyncSession, user_id: int, new_dose_timestamps: List[datetime], pen_subtypes: Optional[Dict[str, str]]=None) -> int
```

Pro neprázdné nové časy sjednotí naivní UTC, omezí nejstarší do 90dnů/nyní, hledá kotvu nebo vezme 24h zpět, znovu omezí a zaokrouhlí; zavolá timeline.

**Účinky, chyby a čas:** Čtení kotvy a následná mutace timeline. Zaokrouhlení po clampu může začít necelých 5min před přesným 90denním limitem; prázdný vstup 0bezdotazů.

**Návaznosti a ověření:** Původní obal testován se záznamníkem a explicitním no-anchor callbackem; starý/budoucí/naivní čas i minutový přesah ověřeny.


<a id="symbol-d05ce42eb3c16f1b"></a>

### `_find_anchor_point`

Identita `SYMBOL-d05ce42eb3c16f1b`.

```python
_find_anchor_point(db: AsyncSession, user_id: int, before_time: datetime, required_consecutive: int=5, step_minutes: int=5, max_lookback_hours: int=72) -> Optional[datetime]
```

Zpětně po 5min hledá 5po sobě existujících bodů účtu v posledních 72h, vrátí nejstarší bod nalezené pětice neboNone.

**Účinky, chyby a čas:** Jeden SQL dotaz na každý krok, standardně až 864. Kontroluje existenci ID, nikoli hodnoty, správnost, verzi či čerstvost; krok musí být kladný, helper jej nevaliduje.

**Návaznosti a ověření:** Kotva přírůstkové přestavby; skutečné SQL ověřilo reset po díře, návrat pátého bodu a vyčerpání okna.
