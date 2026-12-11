# Odhad a výběr ISF, ICR a denní součty inzulinu

[Reference](../README.md) · [Úplná matematická karta ISF](../../medicina/isf.md) · [Návrh dávky](../../medicina/davka.md)

Vlastník: backend a matematické funkce. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Kompletní moduly isf_service, isf_estimate a insulin_types; z kalkulačky, IOB a statistického routeru výslovně jen uvedené symboly. Vstupy, pořadí bran, všechny konstanty, příklady a omezení jsou rozvedeny v připojené kartě ISF a nejsou nahrazeny stručnou signaturou.

82 izolovaných kontrol používá původní těla, syntetické série a některé náhradní závislosti. DB, scheduler a skutečný mobilní průchod neproběhly. Pracovní evidence rozlišuje úplné statické čtení od konkrétních vykonaných větví; klinické posouzení tím nevzniká. Případné změny otisku zdroje vyžadují novou revizi.



**Platnost bolusového modulu:** celý příslušný zdroj znovu porovnán 23. října 2026. Původní algoritmické doklady jsou zachované; nový přezkum pokrývá výběr vysvětlení chybějících sacharidů a vykání validačních hlášek. Nemění meze ani vstupy výpočtu. [Přesný rozsah 50 nových kontrol](../../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023). Ostatní moduly případně uvedené na této stránce tím nejsou nově převzaté.


**Platnost statistického routeru:** všech 48 současných definic má zachovanou identitu a přezkum celého zdroje z 23. října. Rozdíl obsahuje pouze dvě přídavná pole mezilehlých CGM pásem a jejich předání v obou odpovědích. Předchozí kontroly ostatních větví zůstaly zachované bez nového spuštění. [33 cílených kontrol a meze](../../vyvoj/overeni-dokumentace.md#overeni-statistiky-pasma-20261023). Přezkum nerozšiřuje platnost dalších zdrojů případně uvedených na této stránce.


**Platnost časového pásma TDD a záložního bloku ISF:** `_get_tdd_stats`, nová `_zona_pacienta_z_davek` a `_nacti_vypocteny_isf` jsou ručně přečtené v revizi zdroje z 31. října 2026. Dny průměru TDD se dělí v pásmu pacienta a záložní blok ISF při chybě čtení profilu používá výchozí pásmo serveru. `_vyber_korekce`, `_get_avg_tdd` a `_get_user_icr` mají beze změny tělo, mění se jen TDD, které dostávají. Při tomto přezkumu se nespouštěly žádné kontroly ani projektové testy; revize zdroje není doklad nasazení. [Modelové příklady a meze](../../medicina/isf.md#tdd-dny-v-pasmu-pacienta).

## Modul `backend/services/isf_service.py` — celý


<a id="symbol-b195cf52c022c6d3"></a>

### `_get_time_block`

Identita `SYMBOL-b195cf52c022c6d3`.

```python
_get_time_block(hour: int) -> str
```

Pro celou místní hodinu vrátí rano 6–11, odpoledne 12–17, vecer 18–23, jinak noc.

**Účinky, čas a chyby:** Čistá funkce; mimo 0–23 se nevyvolá validační chyba, ale použije noc.

**Návaznosti a ověření:** blok_dne; hranice ověřeny synteticky. Jednotkou vstupu je hodina, ne UTC timestamp.


<a id="symbol-3ec284ae3f32b276"></a>

### `blok_dne`

Identita `SYMBOL-3ec284ae3f32b276`.

```python
blok_dne(ts: datetime, tz: ZoneInfo) -> str
```

Čas ts převede do ZoneInfo tz a předá místní hodinu mapování bloku. Naive ts nejprve označí jako UTC.

**Účinky, čas a chyby:** Bez I/O, bez čtení profilu; chybný typ/konverze se propouští. DST určuje databáze časových pásem.

**Návaznosti a ověření:** Uložení korekce a výběr aktuálního bloku; léto/zima a naive větev synteticky ověřeny.


<a id="symbol-bc54bdf386c8bdf4"></a>

### `blok_dne_pacienta`

Identita `SYMBOL-bc54bdf386c8bdf4`.

```python
blok_dne_pacienta(db: AsyncSession, user_id: int, ts: datetime) -> str
```

Načte resolve_user_timezone pro user_id a vrátí blok_dne(ts,tz).

**Účinky, čas a chyby:** Asynchronní čtení profilu přes delegáta; neukládá blok. Jeho chyby se zde nepotlačují.

**Návaznosti a ověření:** _nacti_vypocteny_isf; tento volající má při selhání vlastní záložní pásmo serveru `settings.tz` (výchozí Europe/Prague).


<a id="symbol-8262e85dc9b95761"></a>

### `_get_confidence`

Identita `SYMBOL-8262e85dc9b95761`.

```python
_get_confidence(n: int) -> str
```

Z počtu n vrátí high od 10, medium od 3, jinak low.

**Účinky, čas a chyby:** Čisté kategorie, bez pravděpodobnostní kalibrace a bez validace počtu.

**Návaznosti a ověření:** Denní ISFEstimate; hranice není totožná s použitelností bloku od 5.


<a id="symbol-8e36d531a1dd2556"></a>

### `IsfKorekceVzorek`

Identita `SYMBOL-8e36d531a1dd2556`.

```python
IsfKorekceVzorek()
```

Frozen dataclass jedné korekce: ID dávky, čas, blok, ISF mmol/l/U, pokles mmol/l, modelovaný účinek U a původní dávka U.

**Účinky, čas a chyby:** Bez I/O a vlastní numerické validace. Není totéž co samostatná uložená dávka nebo denní snímek.

**Návaznosti a ověření:** odhad_isf překládá DB řádky; spotřebují medianové úrovně a report.


<a id="symbol-bec00c23207f2b65"></a>

### `IsfUroven`

Identita `SYMBOL-bec00c23207f2b65`.

```python
IsfUroven()
```

Frozen výstup mediánu: isf či None, počet, požadované minimum, pouzitelny a volitelný rozsah min–max.

**Účinky, čas a chyby:** Bez I/O. Může obsahovat číslo při pouzitelny=False. Rozsah není interval spolehlivosti.

**Návaznosti a ověření:** _uroven a výběr kalkulačky; kontrola kvality je samostatná od zobrazení čísla.


<a id="symbol-50c94d1ef487014b"></a>

### `IsfOdhad`

Identita `SYMBOL-50c94d1ef487014b`.

```python
IsfOdhad()
```

Frozen obálka všech čtyř bloků, celodenní úrovně, okamžiku, délky okna a tuple korekcí.

**Účinky, čas a chyby:** Dataclass nezajišťuje hlubokou neměnnost vloženého dict. Bez I/O; chybějící klíče neléčí.

**Návaznosti a ověření:** odhad_isf; výběr, report a denní snímky používají tentýž kontrakt.


<a id="symbol-8c9d043b1e755cc1"></a>

### `IsfOdhad.pro_blok`

Identita `SYMBOL-8c9d043b1e755cc1`.

```python
pro_blok(self, blok: str) -> IsfUroven
```

Vrátí self.bloky[blok] jako IsfUroven.

**Účinky, čas a chyby:** Čistý přístup; neznámý klíč vyvolá KeyError, není fallback.

**Návaznosti a ověření:** vyber_isf a _potrebuje_isf_100 používají očekávané stabilní názvy bloků.


<a id="symbol-afeafeea1330bbd3"></a>

### `_uroven`

Identita `SYMBOL-afeafeea1330bbd3`.

```python
_uroven(hodnoty: Sequence[float], min_korekci: int) -> IsfUroven
```

Z konečné sekvence hodnot spočítá medián a min/max na 2 desetinná místa, n a n>=min_korekci. Prázdná sekvence vrací None/0/False/None.

**Účinky, čas a chyby:** Bez I/O; nefiltruje NaN, nevalidní typy či extrémy, spoléhá na dříve kvalifikované řádky. Chyby statistics se propouštějí.

**Návaznosti a ověření:** odhad_isf; 5 pro blok a 10 pro den, synteticky porovnáno s nezávislým mediánem.


<a id="symbol-8451f94727b6eb87"></a>

### `odhad_isf`

Identita `SYMBOL-8451f94727b6eb87`.

```python
odhad_isf(db: AsyncSession, user_id: int, *, k_okamziku: Optional[datetime]=None, okno_dni: int=ODHAD_OKNO_DNI) -> IsfOdhad
```

K zadanému okamžiku (nebo now UTC) vybere uložené korekce od okamžik−okno_dni do okamžik−3 h včetně. Připojená dávka musí být vlastní, nesmazaná a neprostřiková. Vrací IsfOdhad.

**Účinky, čas a chyby:** DB SELECT a konstrukce vzorků, bez zápisu. Nepřepočítává CGM ani nové ISF, nečte denní snímky a nepřekládá uložené bloky podle nového pásma. Chyby DB se propouštějí.

**Návaznosti a ověření:** Kalkulačka teď/před týdnem, report k jeho konci, přepočet dnešních snímků. Historický okamžik vybírá data, není plnou rekonstrukcí starých nastavení.


<a id="symbol-c56f78dae68e1477"></a>

### `_Rada`

Identita `SYMBOL-c56f78dae68e1477`.

```python
_Rada()
```

Dataclass dvou paralelních seznamů časů/hodnot jedné CGM série.

**Účinky, čas a chyby:** Bez automatické kontroly délky, pořadí a duplicit. Volající ji naplňuje chronologickým SQL výsledkem.

**Návaznosti a ověření:** calculate_isf_from_corrections; výběr zdroje spoléhá na setříděné časy.


<a id="symbol-fa8b18cd85b037de"></a>

### `_Rada.mezi`

Identita `SYMBOL-fa8b18cd85b037de`.

```python
mezi(self, a: datetime, b: datetime) -> List[Tuple[datetime, float]]
```

Pomocí bisect_left/right vrátí páry v uzavřeném intervalu [a,b].

**Účinky, čas a chyby:** Bez mutace. Ořez obou paralelních seznamů a zip; špatné pořadí či různé délky nejsou zjištěny vlastní validací.

**Návaznosti a ověření:** _vyber_zdroj načítá t0−15 min až konec tříhodinového okna.


<a id="symbol-0bebc204a69e89b8"></a>

### `_pokryti`

Identita `SYMBOL-0bebc204a69e89b8`.

```python
_pokryti(body: List[Tuple[datetime, float]], t0: datetime, konec: datetime) -> float
```

Pro každý bod vytvoří ±2,5min interval, ořízne na t0/konec, seřadí a spočte délku sjednocení dělenou délkou okna.

**Účinky, čas a chyby:** Bez I/O, při nekladném okně 0. Ignoruje překryvy a duplicity pro délku, neinterpoluje hodnoty. Jednotky převádí na sekundy.

**Návaznosti a ověření:** _vyber_zdroj; příklady 1/5min kadence, duplicity a přesných 80 % v kartě a syntetických kontrolách.


<a id="symbol-7677742bed4afe1c"></a>

### `_vyber_zdroj`

Identita `SYMBOL-7677742bed4afe1c`.

```python
_vyber_zdroj(rady: Dict[str, _Rada], t0: datetime, konec: datetime, preferovane: Optional[Tuple[str, ...]]) -> Optional[Tuple[str, List[Tuple[datetime, float]], float]]
```

Pro každou sérii vybere body od t0−15 min, určí pokrytí. Dostatečný preferovaný zdroj vyhraje; nedostatečný může být nahrazen jiným celým zdrojem >=80 %. Bez preferovaného vybere maximum všech. Bez bodů None.

**Účinky, čas a chyby:** Čisté čtení seznamů. Maximum podle (pokrytí,název); když nikdo nestačí, stále může vrátit nedostatečný zdroj pro další odmítnutí. Neslévá senzory.

**Návaznosti a ověření:** _vyhodnot_korekci samostatně vynutí minimum pokrytí a krajní hodnoty.


<a id="symbol-8bd2d7ab3f907d55"></a>

### `_vyber_zdroj.lambda#1`

Identita `SYMBOL-8bd2d7ab3f907d55`.

```python
lambda k
```

Vrátí dvojici pokrytí a název kandidáta pro max preferovaných.

**Účinky, čas a chyby:** Čistý klíč řazení; při shodě pokrytí vyhraje lexikograficky větší název.

**Návaznosti a ověření:** První preferovaná větev _vyber_zdroj, zahrnuta v testu výběru.


<a id="symbol-f0c256dfe440e278"></a>

### `_vyber_zdroj.lambda#2`

Identita `SYMBOL-f0c256dfe440e278`.

```python
lambda k
```

Vrátí stejnou dvojici pro max dostatečných nepreferovaných kandidátů.

**Účinky, čas a chyby:** Bez účinku; neurčuje pořadí preferencí uživatele, porovnává již vybranou skupinu.

**Návaznosti a ověření:** Fallback na druhý celý zdroj po nedostatečném preferovaném.


<a id="symbol-2a4985c9ad7c4505"></a>

### `_vyber_zdroj.lambda#3`

Identita `SYMBOL-2a4985c9ad7c4505`.

```python
lambda k
```

Vrátí dvojici pro max všech kandidátů, pokud se nepoužila preferenční větev.

**Účinky, čas a chyby:** Bez účinku, stejná pravidla shody.

**Návaznosti a ověření:** Konečný návrat _vyber_zdroj, zahrnut test lexikografické shody.


<a id="symbol-c6394b62dec11fb5"></a>

### `_je_pizza`

Identita `SYMBOL-c6394b62dec11fb5`.

```python
_je_pizza(db: AsyncSession, user_id: int, meal_id: Optional[int], cache: Dict[int, bool]) -> bool
```

Bez meal_id False; s položkou v cache ji vrátí. Jinak v savepointu zavolá detect_delayed_absorption a vybere detected.

**Účinky, čas a chyby:** DB práce delegáta, cache zápis. Běžnou chybu loguje a uloží True pro konzervativní vyloučení; zrušení úlohy se nepolyká běžnou Exception.

**Návaznosti a ověření:** Kontrola jídla 3–5 h před korekcí. Tato reference nepovažuje celý algoritmus detekce pizza efektu za prověřený touto funkcí.


<a id="symbol-5d28bf3dedbad5f6"></a>

### `_vyhodnot_korekci`

Identita `SYMBOL-5d28bf3dedbad5f6`.

```python
_vyhodnot_korekci(db: AsyncSession, user_id: int, dose: InsulinDose, *, tz: ZoneInfo, jidla: List[Tuple[datetime, Optional[int]]], zachrany: List[datetime], rady: Dict[str, _Rada], preferovane: Optional[Tuple[str, ...]], iob_davky: List[InsulinDose], pen_subtypes: Optional[Dict[str, str]], pizza_cache: Dict[int, bool], iob_params=None) -> Optional[dict]
```

Pro dávku a připravená jídla/rescue/série/IOB data projde všech deset bran v kartě ISF: okolí jídla, rescue, zdroj/pokrytí, baseline, vzestup, konec, návrat od minima, pokles, účinek a ISF. Vrátí dict pro DB nebo None.

**Účinky, čas a chyby:** Bez vlastního commit/upsert. Může volat pizza službu s cache a skutečný IOB model; chyby mimo explicitní pizza fallback se propouštějí. Tři hodiny od dávky, lokální blok, přesné zaokrouhlení v kartě.

**Návaznosti a ověření:** calculate_isf_from_corrections. Izolované kontroly hranic používají syntetický účinek a pizza výsledek; neprokazují celý DB tok.


<a id="symbol-efd12306117027fa"></a>

### `_vyhodnot_korekci.lambda#1`

Identita `SYMBOL-efd12306117027fa`.

```python
lambda i
```

Z indexu vrací glykémii bodu v_okne pro min.

**Účinky, čas a chyby:** Čistý klíč; min ponechá první výskyt shodného minima. Následný vzestup se měří od něj včetně.

**Návaznosti a ověření:** Brána návratu od minima v _vyhodnot_korekci.


<a id="symbol-31222c25f3004398"></a>

### `_preferovane_zdroje`

Identita `SYMBOL-31222c25f3004398`.

```python
_preferovane_zdroje(db: AsyncSession, user_id: int) -> Optional[Tuple[str, ...]]
```

V savepointu načte preferences profilu a deleguje parse_preference/preferred_source_values; vrátí tuple zdrojů nebo None.

**Účinky, čas a chyby:** DB čtení. Běžnou chybu loguje zkráceně a vrátí None; neukládá novou preferenci.

**Návaznosti a ověření:** Přepočet následně volí celý senzor podle pokrytí; None není potvrzení nastavené priority.


<a id="symbol-ad00b81f7600ce65"></a>

### `calculate_isf_from_corrections`

Identita `SYMBOL-ad00b81f7600ce65`.

```python
calculate_isf_from_corrections(db: AsyncSession, user_id: int, from_time: Optional[datetime]=None, to_time: Optional[datetime]=None) -> int
```

Koordinuje přepočet uživatele, výchozí rozsah 97 dní až now−3 h. Načte data, účinné IOB parametry a preference, kvalifikuje dávky, upsertuje po dose_id, odstraní neplatné korekce v rozsahu a vytvoří dnešní blokové snímky z 90denního mediánu.

**Účinky, čas a chyby:** DB zápisy, flush a commit, logy. Odstraní dnešní snímky prázdných bloků. Návrat 0–4 je počet uložených bloků, ne počet korekcí. Sama nezískává advisory lock; spouštěč jej musí zajistit. Chyba přeruší tok a propaguje, úspěšný commit je jediná zdejší transakční uzávěra.

**Návaznosti a ověření:** Monitor, statistikové pozadí a recalc_invalidation. Karta ISF přesně popisuje SQL filtry, lookback, hranice, historickou platnost a omezení.


## Modul `backend/models/isf_estimate.py` — celý


<a id="symbol-b3a3353096d8d14e"></a>

### `ISFEstimate`

Identita `SYMBOL-b3a3353096d8d14e`.

```python
ISFEstimate(Base)
```

ORM denního snímku: vlastník, místní datum, blok, medián, kategorie jistoty, počet vzorků, volitelné průměry poklesu/dávky a čas výpočtu.

**Účinky, čas a chyby:** Unique(user_id,date,time_block), FK uživatele s cascade. Model sám nepočítá medián a nevynucuje klinické meze. DB default calculated_at je now.

**Návaznosti a ověření:** Statistiky a reportové návaznosti; opakované denní snímky se nesčítají jako nezávislé korekce.


<a id="symbol-716f58bedc715450"></a>

### `ISFKorekce`

Identita `SYMBOL-716f58bedc715450`.

```python
ISFKorekce(Base)
```

ORM jedné kvalifikované dávky: vlastník/FK dávky, timestamp, blok, ISF, pokles, účinek, dávka, baseline/konec, pokrytí, zdroj a čas výpočtu.

**Účinky, čas a chyby:** Unique insulin_dose_id, index vlastníka/času, oba FK cascade. Není uložena celá použitá CGM série ani verze všech vstupních nastavení.

**Návaznosti a ověření:** Přepočet upsert/delete a odhad SELECT; původ matematických polí je v kartě ISF, typy v datovém registru.


## Modul `backend/utils/insulin_types.py` — celý


<a id="symbol-de4eda65a7d8be88"></a>

### `is_rapid_type`

Identita `SYMBOL-de4eda65a7d8be88`.

```python
is_rapid_type(insulin_type) -> bool
```

Pro pravdivý název zkusí lowercase členství v rapid/novorapid/humalog/apidra/fiasp/lispro/aspart; prázdný vrací False.

**Účinky, čas a chyby:** Čistý helper, neprovádí strip ani obecný převod na str. Vadný pravdivý typ bez lower vyvolá chybu.

**Návaznosti a ověření:** Sdílené součty a klasifikace inzulinu; SQL kandidátů ISF používá užší přesné rapid.


<a id="symbol-b1cf2a2613ac58eb"></a>

### `is_basal_type`

Identita `SYMBOL-b1cf2a2613ac58eb`.

```python
is_basal_type(insulin_type) -> bool
```

Lowercase členství v long/slow; chybějící název False.

**Účinky, čas a chyby:** Čisté, stejná typová omezení jako rapid. Směsný inzulin zde není bazální.

**Návaznosti a ověření:** Statistiky a daily_sum_local s tímto filtrem.


<a id="symbol-5a243bbc835eb5c1"></a>

### `is_tdd_type`

Identita `SYMBOL-5a243bbc835eb5c1`.

```python
is_tdd_type(insulin_type) -> bool
```

Lowercase členství v rapid aliasy + long/slow + mixed.

**Účinky, čas a chyby:** Čisté, neřeší smazání/prostřik ani kladnost množství.

**Návaznosti a ověření:** daily_tdd_local; volající musí dodat způsobilé dávky.


<a id="symbol-03e12726236d3b9d"></a>

### `daily_tdd_local`

Identita `SYMBOL-03e12726236d3b9d`.

```python
daily_tdd_local(doses, tz=None) -> dict
```

Podporované dávky s timestamp seskupí po místním datu, sečte float amount a denní součty zaokrouhlí na 0,1 U; vrátí datumově seřazený dict.

**Účinky, čas a chyby:** Bez DB. Výchozí pásmo Prague; aware časy převede, naive použije jejich date bez konverze. Chybějící dny nevytváří, množství/duplicity/smazání/prostřik sám nefiltruje.

**Návaznosti a ověření:** _get_tdd_stats má SQL filtr a předává zónu pacienta z _zona_pacienta_z_davek. Report předává vlastní reportovou zónu; volající bez tz, například průměrná spotřeba pro zásoby, dostávají Europe/Prague.


<a id="symbol-e32cb4af2c501210"></a>

### `daily_sum_local`

Identita `SYMBOL-e32cb4af2c501210`.

```python
daily_sum_local(doses, type_filter, tz=None) -> dict
```

Stejný denní součet jako daily_tdd_local, avšak přijetí typu rozhoduje předaný type_filter.

**Účinky, čas a chyby:** Čistý výpočet, default Prague, naive bez konverze, round na 0,1. Výjimka filtru nebo množství se propouští.

**Návaznosti a ověření:** Dílčí bolusové/bazální statistiky. Nulový/prázdný denní dict není doplněná nulová časová řada.


<a id="symbol-e690432c46e82c22"></a>

### `uzavrene_dny`

Identita `SYMBOL-e690432c46e82c22`. Umístění: `backend/utils/insulin_types.py`.

```python
uzavrene_dny(daily: dict, *, dnes: date, pocet_dnu: int = 14) -> dict
```

Vybere z denní mapy jen data dnes−pocet_dnu ≤ den < dnes. Při obvyklých čtrnácti dnech zahrne datum přesně před dvěma týdny i včerejšek, vynechá dnešek a starší hodnoty.

**Vstupy a výsledek:** Předaná mapa musí mít porovnatelné datové klíče; `dnes` i počet dnů dodává volající. Vrací nový dict ve vstupním pořadí, se stejnými hodnotami. Nemění jejich jednotku, nezaokrouhluje je a netvoří chybějící dny ani nuly.

**Účinky, čas a chyby:** Bez I/O a bez změny vstupní mapy. Sám nečte hodiny ani časové pásmo. Hodnoty hluboce nekopíruje. Nemá vlastní validaci počtu dnů: nula a záporná hodnota dávají pro běžné date klíče prázdný interval; nesprávný typ parametru či neporovnatelný klíč může vyvolat výjimku.

**Návaznosti a ověření:** `_get_tdd_stats` předá lokální dnešek pacienta a mapu z `daily_tdd_local`; potom volá `avg_tdd_from_daily`. Přítomný den se součtem nula se liší od chybějícího klíče. [Ruční příklady](../../medicina/isf.md#tdd-dny-v-pasmu-pacienta), `NOT_EXECUTED`; žádné schválení léčebné vhodnosti.

<a id="symbol-1e6c5a40504cc879"></a>

### `avg_tdd_from_daily`

Identita `SYMBOL-1e6c5a40504cc879`.

```python
avg_tdd_from_daily(daily: dict) -> float
```

Prázdný dict vrátí 0, jinak round(sum(values)/len(daily),1).

**Účinky, čas a chyby:** Čistý průměr pouze existujících klíčů; neváží časové pokrytí a neověřuje úplnost dne.

**Návaznosti a ověření:** _get_tdd_stats a statistiky; jeho prázdný stav služba TDD předem překládá na (None,0).


## Modul `backend/services/bolus_calculator_service.py` — uvedený výběr


<a id="symbol-389c08cd6b6e28c2"></a>

### `_isf_pro_radu_k_jidlu`

Identita `SYMBOL-389c08cd6b6e28c2`.

```python
_isf_pro_radu_k_jidlu(isf_value: float | None, isf_evidence: dict | None) -> float | None
```

Bez isf_value jej zachová; jinak vrátí maximum použitého a pravdivých noc_isf_nepouzit/noc_dalsi_nepouzit.

**Účinky, čas a chyby:** Čistý výběr čísla pro sacharidovou radu, nikoli změna původní inzulinové evidence. Typové chyby pomocných hodnot propouští.

**Návaznosti a ověření:** _save_eat_carbs_response; izolovaný test maxima neověřuje celý doporučovací tok.


<a id="symbol-525c06707b1973a9"></a>

### `_prebytek_pro_radu_k_jidlu`

Identita `SYMBOL-525c06707b1973a9`.

```python
_prebytek_pro_radu_k_jidlu(*, excess_insulin: float, isf_value: float | None, isf_rada: float | None, correction: float, current_cgm: float, target_cgm: float | None, meal_dose: float, iob_adj: float, trend_adj: float) -> float
```

Bez většího isf_rada, záporné korekce či cíle vrací původní excess. Jinak přepočte korekci s radovým ISF, součet s jídelním základem/IOB/trendem, aplikuje sdílené guardy bez relativního/TDD stropu a omezí přebytek na minimum původního a nového nezáporného přebytku.

**Účinky, čas a chyby:** Čistý výpočet na 0,1 U, předává nové prázdné seznamy guardů/varování. Nezapisuje návrh ani sacharidy. Pravidlo chrání význam nočního srovnání v navazující radě.

**Návaznosti a ověření:** _save_eat_carbs_response; vazba na CALC-ISF-NOC a kartu dávky, klinická vhodnost není doložena samotným přepočtem.


<a id="symbol-53cb19f6e67534b2"></a>

### `_blok_nazev`

Identita `SYMBOL-53cb19f6e67534b2`.

```python
_blok_nazev(blok: str | None, locale: str | None) -> str
```

Vybere en pro locale začínající en, jinak cs a přeloží název bloku; neznámý ponechá, chybějící prázdný text.

**Účinky, čas a chyby:** Bez I/O, slovník display názvů; neprovádí výběr časového pásma.

**Návaznosti a ověření:** Evidence ISF a týdenní text, vedlejší formátovací helper.


<a id="symbol-619a518949f4806f"></a>

### `_isf_txt`

Identita `SYMBOL-619a518949f4806f`.

```python
_isf_txt(hodnota: float | None, locale: str | None) -> str
```

None zobrazí jako ?, jinak na dvě desetinná místa a odstraní nejvýše jednu koncovou nulu; pro neanglické locale nahradí tečku čárkou.

**Účinky, čas a chyby:** Čistá formátovací funkce; 2 se zobrazí 2,0 nebo 2.0. Nezaokrouhluje uloženou hodnotu.

**Návaznosti a ověření:** Texty původu/nesouhlasu/změny ISF; synteticky ověřeny obě jazykové větve.


<a id="symbol-e286c5b8c50ea9a8"></a>

### `vyber_isf`

Identita `SYMBOL-e286c5b8c50ea9a8`.

```python
vyber_isf(odhad, blok: str, *, isf_manual: float | None, isf_100: float | None, korekce_smer: float | None=None) -> dict
```

Z odhadu, bloku, ručního a náhradního ISF sestaví evidence dict. Priorita blok→den→ruční→rule_100→None. Použitelný noční blok porovnává s další úrovní podle znaménka korekce; přesná matice v kartě.

**Účinky, čas a chyby:** Čisté bez mutace odhadu. Hodnoty vybraných úrovní round na 2; obsahuje počty/minima a nevyužité kandidáty. Není validátorem všech možných nekonečných/vadných externích hodnot.

**Návaznosti a ověření:** _vyber_korekce pro nyní i týden, reportové příbuzné výklady. Testy pokrývají prioritu a noční znaménka včetně neznámého směru.


<a id="symbol-7c70d65a7e802a4b"></a>

### `vyber_isf._uroven`

Identita `SYMBOL-7c70d65a7e802a4b`.

```python
_uroven(hodnota, zdroj, pocet=None, min_k=None)
```

Lokální helper převádí číselnou hodnotu na float/round(2) a vrací hodnotu, zdroj, volitelný počet a minimum.

**Účinky, čas a chyby:** Bez I/O, typové chyby propouští. Není totéž co medianová _uroven v isf_service.

**Návaznosti a ověření:** Pouze větve vyber_isf; počty neznámé pro ruční a rule_100 zůstávají None.


<a id="symbol-1b90bcc80c7c2dbe"></a>

### `_potrebuje_isf_100`

Identita `SYMBOL-1b90bcc80c7c2dbe`.

```python
_potrebuje_isf_100(odhad, blok: str, isf_manual: float | None) -> bool
```

Vrátí False při kladném ručním, použitelném dni či použitelném nenocním bloku. Jinak True včetně nočního bloku bez dalšího podkladu.

**Účinky, čas a chyby:** Čisté rozhodnutí o potřebě náhradního výpočtu, nikoli finální volba zdroje. Nespočítá TDD.

**Návaznosti a ověření:** _vyber_korekce potřebuje v noci další úroveň pro srovnání a zvažuje nynější i týdenní odhad.


<a id="symbol-781317c24918eb5e"></a>

### `_isf_evidence_text`

Identita `SYMBOL-781317c24918eb5e`.

```python
_isf_evidence_text(ev: dict, tr, locale: str | None) -> str | None
```

Přeloží evidence do textu: bez hodnoty, noční omezení, blok, den, ruční, jinak rule_100.

**Účinky, čas a chyby:** Čistá práce s translator; neočekávaný nenulový zdroj spadne do závěrečné rule_100 textové větve. Neprovádí nový výpočet.

**Návaznosti a ověření:** _vyber_korekce, klient dostává vysvětlení současně s číslem.


<a id="symbol-10b987c12c79b816"></a>

### `_isf_manual_nesouhlas`

Identita `SYMBOL-10b987c12c79b816`.

```python
_isf_manual_nesouhlas(isf_manual: float | None, odhad, nechat: dict | None, tr, locale: str | None) -> dict | None
```

Kladný ruční ISF srovná s použitelným celodenním odhadem, oba nejprve round(2). Při relativním rozdílu <=25 % None, jinak dict s hodnotami, procenty, počtem, textem a dialogovou volbou.

**Účinky, čas a chyby:** Bez zápisu. Preference Nechat skryje dialog při téměř stejném ručním (<0,005) a změně odhadu <=25 % proti zapamatovanému; chyby převodu preference se ignorují.

**Návaznosti a ověření:** _vyber_korekce a mobilní IsfNesouhlasHlidac. Potlačení dialogu neovlivní vyber_isf ani ruční hodnotu samo.


<a id="symbol-891d5664c415538e"></a>

### `_isf_zmena_tydne`

Identita `SYMBOL-891d5664c415538e`.

```python
_isf_zmena_tydne(ted: dict, tyden: dict, tr, locale: str | None) -> dict | None
```

Porovná kladné/neprázdné vybrané hodnoty teď a před týdnem, alespoň jeden zdroj musí být blok/den. Při absolutní relativní změně >25 % vrátí popis, jinak None.

**Účinky, čas a chyby:** Čisté, jmenovatel je starší hodnota. Nevyžaduje totožný zdroj a nekontroluje shodu historických nastavení.

**Návaznosti a ověření:** _vyber_korekce, text upozornění v návrhu. Přesná hrana 25 % není upozornění.


<a id="symbol-92b609cbe2049336"></a>

### `_nacti_vypocteny_isf`

Identita `SYMBOL-92b609cbe2049336`.

```python
_nacti_vypocteny_isf(db: AsyncSession, user_id: int, now: datetime)
```

V savepointu načte pacientský blok v pásmu profilu přes resolve_user_timezone. Při výjimce zapíše varování suggest.isf_blok_failed a blok určí v pásmu `safe_zoneinfo(settings.tz)`; neplatné serverové pásmo znamená Europe/Prague. Ve druhém savepointu načte odhad nyní i now−7d; chyba kteréhokoli vede na (blok,None,None).

**Účinky, čas a chyby:** DB čtení, logy a savepointy, bez commitu. Zrušení úlohy není pohlceno běžnou Exception.

**Návaznosti a ověření:** _vyber_korekce; nedostupná vypočtená větev může vést k ruční/TDD náhradě.


<a id="symbol-edb9944d113c4428"></a>

### `_vyber_korekce`

Identita `SYMBOL-edb9944d113c4428`.

```python
_vyber_korekce(db: AsyncSession, user_id: int, *, locale: str | None=None, now: datetime | None=None, current_cgm: float | None=None) -> tuple[float, float | None, str | None, str | None, dict]
```

Načte profil/cíl/ruční ISF/preference, odhady a případně TDD; náhradní 100/TDD jen při >=5 dnech. Předá vyber_isf směr round(CGM−cíl,3), připojí texty/nesouhlas/týden a vrátí pětici cíl,ISF,varování,legacy zdroj,evidence.

**Účinky, čas a chyby:** DB čtení bez vlastního commitu. Cíl je target_postmeal round(1), jinak střed low/high s default 3,9/10. Ruční i TDD náhrada jsou v týdenním srovnání současné, TDD helper používá vlastní now. Výběr CGM/IOB a dávkové guardy jsou jiné kroky.

**Návaznosti a ověření:** suggest_dose a korekce_dose; úplná rozhodovací karta ISF. Chyby profilu/TDD mimo vnitřní savepointy se propouštějí.


<a id="symbol-fcc80e9e2d09751f"></a>

### `_get_correction_params`

Identita `SYMBOL-fcc80e9e2d09751f`.

```python
_get_correction_params(db: AsyncSession, user_id: int, *, locale: str | None=None) -> tuple[float, float | None, str | None, str | None]
```

Zavolá _vyber_korekce a vrátí první čtyři položky bez evidence.

**Účinky, čas a chyby:** Kompatibilní obálka, bez předání aktuální CGM/směru. Dědí DB čtení a chyby; nevydává token ani nezapisuje dávku.

**Návaznosti a ověření:** Starší volající/testy potřebující původní tuple; plný nový výstup má _vyber_korekce.


<a id="symbol-b22ca0e313435996"></a>

### `_get_tdd_stats`

Identita `SYMBOL-b22ca0e313435996`.

```python
_get_tdd_stats(db: AsyncSession, user_id: int) -> tuple[float | None, int]
```

Jediným SELECT načte nesmazané neprostřikové dávky vlastníka od prvního nynějšího UTC času minus 16 dní po druhý nynější UTC čas. Korelovaným poddotazem připojí současné `user_profiles.timezone` jako `InsulinDose.tz_pacienta`. `daily_tdd_local` určí podporované typy, místní data a denní součty; následný [výběr uzavřených dnů](#symbol-e690432c46e82c22) ponechá dnes−14 ≤ datum < dnes. Vrací průměr a počet existujících dnů, bez dat `(None, 0)`.

**Účinky, čas a chyby:** Bez vlastního DB zápisu, stále jediný `db.execute`. `populate_existing` obnoví atributy dávek již držených v session; při `autoflush=False` může přepsat jejich nezapsané změny. Den určuje současné pásmo profilu, jinak `settings.tz`, jinak Europe/Prague; nejde o historické pásmo dávky. Šestnáctidenní dotaz je buffer, výsledek je omezen kalendářními daty, nikoli klouzavými 14×24 hodinami. Neověřuje úplnost denní evidence a nedoplňuje chybějící dny nulou. Dva nynější časy vzniknou odděleně. SQL nebo chyba nekorektních vstupních dat se propaguje.

**Návaznosti a ověření:** ISF100, ICR500 a navazující meze; kladný průměr a minimum pěti dnů kontroluje konkrétní fallback caller, nikoli tato služba. `_get_avg_tdd` vrací stejný podklad i bez tohoto minima. [Výklad a modelové příklady](../../medicina/isf.md#tdd-dny-v-pasmu-pacienta). Nový výběr byl ověřen ručním čtením celé vlastněné jednotky, bez běhu aplikace nebo klinické validace.


<a id="symbol-00447bef629d036f"></a>

### `_zona_pacienta_z_davek`

Identita `SYMBOL-00447bef629d036f`.

```python
_zona_pacienta_z_davek(doses)
```

Vrátí ZoneInfo pro dělení dní TDD. První neprázdné `tz_pacienta` v předaných dávkách převede safe_zoneinfo s výchozím pásmem serveru; bez takové hodnoty vrátí `safe_zoneinfo(settings.tz)`.

**Účinky, čas a chyby:** Bez DB a bez zápisu, čte jen atribut objektů. Neplatný či neznámý název pásma výjimku nevyvolá a vrátí výchozí pásmo; neplatné `settings.tz` znamená Europe/Prague. Dávky bez výrazu, například atrapy nebo objekt načtený jiným dotazem, i prázdný seznam vedou na výchozí pásmo. Nekontroluje, zda mají všechny dávky stejné pásmo; v _get_tdd_stats pocházejí z jediného profilu.

**Návaznosti a ověření:** Jediný volající _get_tdd_stats. Pořadí profil → `settings.tz` → Europe/Prague odpovídá resolve_user_timezone, profil se ale čte poddotazem téhož SELECT, ne samostatným dotazem.


<a id="symbol-9adc07c7113a02e1"></a>

### `_get_avg_tdd`

Identita `SYMBOL-9adc07c7113a02e1`.

```python
_get_avg_tdd(db: AsyncSession, user_id: int) -> float | None
```

Z _get_tdd_stats vrátí jen TDD, počet dnů zahodí.

**Účinky, čas a chyby:** Bez dodatečné podmínky minima pěti dnů. Dědí SQL čtení a chyby.

**Návaznosti a ověření:** suggest_dose a korekce_dose předávají výsledek do _apply_shared_guardrails: strop aktivního inzulinu G2 ve výši 0,4 × TDD zaokrouhleno na 0,1 U, text G5 při aktivním inzulinu nad 20 % TDD a upozornění na dávku nad 40 % TDD. Absolutní strop 30 U na TDD nezávisí. Detail jídla jej používá jen pro informaci o druhé dávce nad 40 % TDD a při chybě pokračuje bez ní. Nepřisuzovat mu přísnější dostupnost náhradních ISF/ICR.


<a id="symbol-998e898fd4247692"></a>

### `_get_user_icr`

Identita `SYMBOL-998e898fd4247692`.

```python
_get_user_icr(db: AsyncSession, user_id: int) -> tuple[float | None, str | None]
```

Načte kladné ruční ICR, vrací (hodnota,manual). Jinak při kladném TDD a >=5 dnech vrátí (round(500/TDD,1),rule_500), jinak (None,None).

**Účinky, čas a chyby:** DB SELECT bez zápisu. Za závěrečným tuple zůstává nedosažitelný return None, nemění běhový kontrakt. Neodvozuje ICR z úspěšných protokolů jídel.

**Návaznosti a ověření:** Gramová větev dávky; historie jídla je odlišný zdroj jídelního základu.


## Modul `backend/routers/statistics.py` — uvedený výběr


<a id="symbol-f14cf669cb24b8a6"></a>

### `get_isf_estimates`

Identita `SYMBOL-f14cf669cb24b8a6`.

```python
get_isf_estimates(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Běžnému autentizovanému uživateli vrátí vlastní ISFEstimate řádky sestupně podle calculated_at.

**Účinky, čas a chyby:** SELECT bez limitu/stránkování a bez zápisu. Prázdný seznam úspěch. Nejde o IsfOdhad ani součet nezávislých korekcí za více dnů.

**Návaznosti a ověření:** GET /api/v1/statistics/isf-estimates; mobilní statistická služba čte denní snímky.


<a id="symbol-b56ae30b961dd92d"></a>

### `recalculate_isf`

Identita `SYMBOL-b56ae30b961dd92d`.

```python
recalculate_isf(background_tasks: BackgroundTasks, current_user=Depends(get_current_user))
```

Přidá _bg_isf_calc(user_id) do FastAPI BackgroundTasks a vrátí status started s 202.

**Účinky, čas a chyby:** Naplánování práce po odpovědi; bez výsledného počtu a bez důkazu, že později získá zámek či doběhne.

**Návaznosti a ověření:** POST /api/v1/statistics/recalculate-isf; opakování může založit více pokusů, uživatelský zámek přeskočí kolizi.


<a id="symbol-28e63675669e3e99"></a>

### `_bg_isf_calc`

Identita `SYMBOL-28e63675669e3e99`.

```python
_bg_isf_calc(user_id: int)
```

Zaloguje start, zkusí user_recalc_lock ve třídě ISF, při neúspěchu log+return. Se zámkem otevře vlastní AsyncSession a zavolá celý přepočet.

**Účinky, čas a chyby:** DB/souběhové I/O a log; služba commituje. Běžnou výjimku zachytí a loguje do 200 znaků, klientská 202 zůstane. Zámek se uvolní kontextem.

**Návaznosti a ověření:** FastAPI BackgroundTasks po výslovném přepočtu; tato reference nenahrazuje všechny ostatní statistické endpointy.


## Modul `backend/services/iob_service.py` — uvedený výběr


<a id="symbol-a2cc94d81dfda845"></a>

### `insulin_acted_in_window`

Identita `SYMBOL-a2cc94d81dfda845`.

```python
insulin_acted_in_window(doses: List[InsulinDose], start: datetime, end: datetime, pen_subtypes: Optional[Dict[str, str]]=None, iob_params=None) -> float
```

Z neprostřikových dávek spočte IOB na začátku a konci se stejnou tabulkou účinnou k startu; přičte nové rychlé dávky v (start,end] a vrátí max(0,round(IOB_start+nové−IOB_end,3)).

**Účinky, čas a chyby:** Čistý výpočet bez DB, jednotka U. Podporované typy a časové chování deleguje modelu IOB. Nejde o měření biologického účinku; není zde obecná oprava smazaných dávek, volající je má vyloučit.

**Návaznosti a ověření:** Odhad ISF; dávka přesně na startu patří do IOB_start, ne znovu do součtu. Samostatné numerické kontroly modelu jsou v pilotu.
