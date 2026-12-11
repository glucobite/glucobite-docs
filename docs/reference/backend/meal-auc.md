# Statistická odezva jídla a historické přepočty

[Reference](../README.md) · [Výpočet odezvy](../../medicina/auc-odezva-jidla.md) · [Přepočty](../../technika/odezvy-jidel-a-prepocty.md)

Celý meal_auc_service:14 symbolů,83 izolovaných kontrol původní aritmetiky a syntetických databázových změn. [Platnost](../../zmeny/vydani.md).

## Modul `backend/services/meal_auc_service.py`

<a id="symbol-bcf0a09044d34d74"></a>
### `pokryti_okna_casem`

**ID:** `SYMBOL-bcf0a09044d34d74` · **Umístění:** `backend/services/meal_auc_service.py:49`

```python
pokryti_okna_casem(casy: List[datetime], meal_ts: datetime) -> float
```

Změří čas skutečně zastoupený spojitelnými úseky tříhodinové odezvy.

**Vstupy, výsledek, účinky a meze:** Vstup seznam datetime a čas jídla. Ořízne body na 0–180min včetně, seřadí a sečte jen sousední rozestupy 0<dt<=20min. Procento=sum/180*100, horní limit 100. Duplicity nepřidají trvání. Nešíří jednotlivý bod o7.5min, neinterpoluje okraje a nemá minimální počet bodů. AUC používá stejnou podmínku mezer; odlišné od pokrytí 240min protokolu.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-a4eae695b6158e6b"></a>
### `je_okno_srovnatelne`

**ID:** `SYMBOL-a4eae695b6158e6b` · **Umístění:** `backend/services/meal_auc_service.py:65`

```python
je_okno_srovnatelne(cgm_coverage_pct: Optional[float]) -> bool
```

Rozhodne, zda uložené pokrytí dovoluje porovnávání jídel.

**Vstupy, výsledek, účinky a meze:** None→False; jinak coverage>=70. Neověřuje další kritéria jako is_clean, baseline, typ vstupu nebo senzor. Dostává-li uloženou hodnotu zaokrouhlenou na 1 místo, může 69.96 raw projít jako 70.0. Je to pravidlo srovnání, nikoli podmínka vůbec uložit MealResponse.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-4a231c80cc66c6a7"></a>
### `srovnatelne_okno_clause`

**ID:** `SYMBOL-4a231c80cc66c6a7` · **Umístění:** `backend/services/meal_auc_service.py:71`

```python
srovnatelne_okno_clause()
```

Vrátí SQL podmínku téhož pokrytí pro čtenáře reportu.

**Vstupy, výsledek, účinky a meze:** MealResponse.cgm_coverage_pct>=70. NULL v SQL neprojde. Helper sám dotaz nevykoná ani nepřidá vlastníka/období/čistotu; ty musí doplnit volající. Srovnává uložené zaokrouhlené pole.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-087da00e44cb414c"></a>
### `_severity`

**ID:** `SYMBOL-087da00e44cb414c` · **Umístění:** `backend/services/meal_auc_service.py:77`

```python
_severity(rise: float) -> str
```

Klasifikuje velikost vzestupu pro odvozený nález.

**Vstupy, výsledek, účinky a meze:** Vzestup mmol/l: <4 mild, <6 moderate, jinak severe. Bez spodní datové brány; volající ji používá až po rise>=2.5. Klasifikace probíhá před round 2, takže rise 3.999 vytvoří mild, i když uložené číslo je 4.0. Názvy jsou vlastní klasifikace softwaru.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-9b843853071952bf"></a>
### `_cgm_jednoho_senzoru`

**ID:** `SYMBOL-9b843853071952bf` · **Umístění:** `backend/services/meal_auc_service.py:85`

```python
_cgm_jednoho_senzoru(cgm_all, senzor_podle_id: dict, meal_ts: datetime, prioritni: Optional[str]) -> list
```

Vybere jednu rodinu CGM pro celé posouzení jednoho jídla.

**Vstupy, výsledek, účinky a meze:** Předá původnímu protocol vyber_zdroj_cgm časy/normalizované zdroje v0–240min. Při neurčeném výsledku spočítá řádky v−30 až+180min, včetně baseline. Použije prioritní zdroj, má-li tam řádek, jinak nejvyšší počet a lexikografické ID. Prázdné počty→[]. Vrátí všechny načtené řádky zvolené rodiny, ne pouze body těchto oken; další filtr dělá denní výpočet. Mapování používá id(objektu), volající musí předat stejné instance. Rodiny se nesmíchají ani při neúplném pokrytí.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-61c97faedc6692f1"></a>
### `_cgm_jednoho_senzoru.lambda#1`

**ID:** `SYMBOL-61c97faedc6692f1` · **Umístění:** `backend/services/meal_auc_service.py:113`

```python
lambda z
```

Rozřeší fallbackovou volbu podle četnosti a názvu.

**Vstupy, výsledek, účinky a meze:** Klíč (počet řádků,ID zdroje) pro max. Počítá i opakované časy a baseline. Nejde o časové pokrytí, které předtím hodnotil hlavní selector.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-c5469c6267a8a4da"></a>
### `_group_into_sessions`

**ID:** `SYMBOL-c5469c6267a8a4da` · **Umístění:** `backend/services/meal_auc_service.py:117`

```python
_group_into_sessions(meals: List[MealEvent]) -> List[List[MealEvent]]
```

Spojí časově blízká jídla do jídelních sezení.

**Vstupy, výsledek, účinky a meze:** Předpokládá vzestupně seřazený vstup. Porovnává nové jídlo s posledním jídlem současné skupiny; mezera<=15min zůstává v ní. Řetěz může přesáhnout 15min od prvního jídla. Prázdný vstup[]. Nesetřídí data samo; záporná mezera v chybném pořadí také splní podmínku.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-eda58282ed9358eb"></a>
### `run_daily_meal_calculations`

**ID:** `SYMBOL-eda58282ed9358eb` · **Umístění:** `backend/services/meal_auc_service.py:136`

```python
run_daily_meal_calculations(db: AsyncSession, user_id: int, date_to_process: Optional[datetime]=None) -> Tuple[int, int]
```

Vypočte a uloží odvozené odezvy a nálezy jednoho dne.

**Vstupy, výsledek, účinky a meze:** Default včerejší UTC den; explicitní date_to_process pouze nastaví na 00:00 bez změny pásma. Vybere nesmazaná jídla účtu v[day,day+1), bez nich(0,0) bez commitu/úklidu. CGM se sdíleným filtrem v bufferu±3h, dávky v bufferu±1h dne, nesmazané/neprime, poté kanonický rapid typ včetně aliasů. Sezení jen v tomto dni. Jídla mladší 180min přeskočí bez invalidace. U starších baseline min[-30,0], alespoň 10 AUC řádků, původní časové lichoběžníky a vrchol; upsert(user,meal) obnovuje computed fields. Bez navázané rychlé dávky a rise>=2.5 v0–90min upsert nálezu zachová confirmed. Linked dávka plánuje zrušení nálezu i před CGM bránou; chybějící CGM bez dávky ponechá starý nález. Evaluated bez nové odezvy starou odezvu maže. Na konci commit/log, vrací počty upsertů, nikoli nových řádků. Výjimky propaguje, zámek drží volající.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-491dea99071c8902"></a>
### `run_daily_meal_calculations.lambda#1`

**ID:** `SYMBOL-491dea99071c8902` · **Umístění:** `backend/services/meal_auc_service.py:248`

```python
lambda d
```

Vybere časově nejbližší z navázaných rychlých dávek.

**Vstupy, výsledek, účinky a meze:** Absolutní odstup timestampu dávky a jídla. Výběr probíhá jen z načtených navázaných dávek; nevyhledává libovolnou dávku poblíž. Při stejné vzdálenosti min zachová první, kvůli vzestupnému SQL řazení dřívější. Časování se pak převede int(minuty), tedy směrem k nule.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-3def3f97df489a66"></a>
### `run_full_historical`

**ID:** `SYMBOL-3def3f97df489a66` · **Umístění:** `backend/services/meal_auc_service.py:408`

```python
run_full_historical(db: AsyncSession, user_id: int) -> Tuple[int, int]
```

Přepočte všechny živé historické dny účtu až po včerejšek.

**Vstupy, výsledek, účinky a meze:** Nejprve smaže MealResponse a MissedBolusEvent účtu pro jeho soft-deleted jídla a commitne. Pak zjistí nejstarší živé jídlo; chybí→(0,0). Pro každý den od jeho půlnoci do včerejší UTC půlnoci zavolá daily, sečte počty. Dnešek neprojde, i když některá jídla už jsou starší 3h. Bez pevné 90denní meze v této funkci. Každý den se ukládá samostatně, chyba nevrátí předchozí commity. Vlastní zámek nepořizuje; vyžaduje koordinaci volajícího.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-52602192cee96f9c"></a>
### `_utc_pulnoc`

**ID:** `SYMBOL-52602192cee96f9c` · **Umístění:** `backend/services/meal_auc_service.py:484`

```python
_utc_pulnoc(ts: datetime) -> datetime
```

Normalizuje čas na půlnoc příslušného UTC dne.

**Vstupy, výsledek, účinky a meze:** Naivní datum považuje za UTC, aware převede do UTC a nuluje hodinu/minutu/sekundu/mikrosekundu. Používá se při volbě dotčených dnů, aby různé offsety nerozdělily tutéž UTC noc nesprávně. Čistá transformace.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-d6c96012a88a7049"></a>
### `posledni_zpracovany_den`

**ID:** `SYMBOL-d6c96012a88a7049` · **Umístění:** `backend/services/meal_auc_service.py:491`

```python
posledni_zpracovany_den(now: Optional[datetime]=None) -> datetime
```

Vrátí horní den omezeného přepočtu.

**Vstupy, výsledek, účinky a meze:** Použije explicitní now nebo aktuální UTC čas, odečte timedelta 1day a výsledek normalizuje _utc_pulnoc. Běžná cesta tedy vrátí včerejší UTC půlnoc. Dnešek se do run_meal_days nezařadí.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-63407d2eb0f8b78d"></a>
### `dny_po_zalozeni_jidel`

**ID:** `SYMBOL-63407d2eb0f8b78d` · **Umístění:** `backend/services/meal_auc_service.py:497`

```python
dny_po_zalozeni_jidel(casy: Iterable[Optional[datetime]]) -> List[datetime]
```

Sestaví jedinečné UTC dny dotčené novými jídly.

**Vstupy, výsledek, účinky a meze:** Iterable volitelných časů, None ignoruje. Pro každý čas projde půlnoci odUTC dne M−4h doUTC dne M+4h včetně, vrátí seřazený seznam bez duplicit. Sousední den se přidá i při přesném dosažení půlnoci. Zde ještě neomezuje dnešek/budoucnost; to dělá run_meal_days. Není to fyziologické okno účinku jídla.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

<a id="symbol-ee6a2ea0bb705e6f"></a>
### `run_meal_days`

**ID:** `SYMBOL-ee6a2ea0bb705e6f` · **Umístění:** `backend/services/meal_auc_service.py:514`

```python
run_meal_days(db: AsyncSession, user_id: int, dny: Iterable[datetime]) -> Tuple[int, int]
```

Přepočte pouze požadované dokončené UTC dny.

**Vstupy, výsledek, účinky a meze:** Normalizuje dny _utc_pulnoc, deduplikuje a řadí; dny po posledni_zpracovany_den přeskočí. Pro ostatní await daily, součet AUC/missed. Sama neprovádí úvodní historický úklid soft-deleted jídel jako full; tento rozdíl má význam pro prázdné dny. Bez interního zámku, retry a atomické transakce přes dny.

**Souvislosti:** [Matematická karta 180min odezvy](../../medicina/auc-odezva-jidla.md), [orchestrace přepočtů](../../technika/odezvy-jidel-a-prepocty.md), [API čtení](../../technika/statistiky-jidla-api.md), [odlišný jídelní protokol](../../medicina/hodnoceni-jidla.md).

