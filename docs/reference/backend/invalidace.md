# Přepočty po změnách: úplná reference invalidace

[Reference](../README.md) · [Výklad a souvislosti](../../technika/prepocty-po-zmenach.md)

Vlastník: backend, navazující přepočty. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

67 kontrol vykonalo původní stavové funkce s pevným časem a výslovnými náhradami spánku, zámku, session, navazujících služeb a plánování. Vnořené volání ověřuje stavovou návaznost, nikoli skutečný paralelní běh. Žádná produkční DB, skutečný advisory lock nebo soukromá data; rescue DB větev pouze čtena.


## `backend/services/recalc_invalidation.py` — celý modul


<a id="symbol-f05488553e5ac400"></a>

### `_PendingIob`

Identita `SYMBOL-f05488553e5ac400`.

```python
_PendingIob()
```

Datový stav čekajícího IOB: přírůstkový začátek, příznak plného přepočtu a jeho začátek.

**Účinky, chyby a čas:** Pouze paměť procesu, bez DB a bez horní časové meze. Plný přepočet s počátkem None znamená od nejstarší dávky.

**Návaznosti a ověření:** Slučování požadavků a pozdější _execute_pending.


<a id="symbol-5c271da390c1dcef"></a>

### `_aware`

Identita `SYMBOL-5c271da390c1dcef`.

```python
_aware(dt: datetime) -> datetime
```

Naive čas opatří UTC, čas s pásmem ponechá.

**Účinky, chyby a čas:** Čisté; neověřuje jiný typ vstupu a nepřepisuje již zadanou zónu.

**Návaznosti a ověření:** Časové vstupy všech front a událostí; konverze skutečně ověřena.


<a id="symbol-bf5ee138dcd961cf"></a>

### `_clamp_window_start`

Identita `SYMBOL-bf5ee138dcd961cf`.

```python
_clamp_window_start(from_time: Optional[datetime]) -> datetime
```

Chybějící začátek nahradí nyní minus 24 hodin; zadaný normalizuje a omezí mezi nyní minus 90 dní a nyní.

**Účinky, chyby a čas:** Čistý výpočet používající hodiny serveru.

**Návaznosti a ověření:** Čekající přírůstkové rozsahy; všechny hranice ověřeny pevným testovacím časem.


<a id="symbol-91ace9fce9d5e636"></a>

### `_merge_pending`

Identita `SYMBOL-91ace9fce9d5e636`.

```python
_merge_pending(user_id: int, *, from_time: Optional[datetime]=None, full: bool=False, full_from: Optional[datetime]=None) -> None
```

Vytvoří nebo rozšíří čekající požadavek účtu: zachová nejstarší začátek a přednost plného přepočtu; plný počátek None má přednost před omezeným.

**Účinky, chyby a čas:** Synchronně mění paměť bez await; neukládá konec okna ani trvalou práci.

**Návaznosti a ověření:** Router a obsazená brána; sloučení a přednost plného požadavku skutečně ověřeny.


<a id="symbol-12dd6a621ebf190a"></a>

### `_execute_iob_job`

Identita `SYMBOL-12dd6a621ebf190a`.

```python
_execute_iob_job(user_id: int, *, kind: str, from_time: Optional[datetime]=None, to_time: Optional[datetime]=None, new_dose_timestamps: Optional[List[datetime]]=None, calculation_basis: str='pen_scan') -> bool
```

Ve vlastní session načte mapu per a deleguje new_doses, full nebo window; vrátí True při úspěchu, běžnou chybu zaloguje a vrátí False.

**Účinky, chyby a čas:** DB a logování, commit delegovaný službě. Neznámý kind použije window; CancelledError se předává.

**Návaznosti a ověření:** Původní obal ověřen s explicitními náhradami session, per a výpočtu, bez skutečné DB.


<a id="symbol-2b4c9b4686c89bac"></a>

### `_execute_pending`

Identita `SYMBOL-2b4c9b4686c89bac`.

```python
_execute_pending(user_id: int, p: _PendingIob) -> bool
```

Začátek plného přepočtu případně rozšíří o starší přírůstkový začátek a deleguje; jinak spustí window s důvodem pending.

**Účinky, chyby a čas:** Navazující DB přestavba, bez vlastního opakování selhané práce.

**Návaznosti a ověření:** Rozhodnutí plného a přírůstkového okna vykonáno se záznamníkem požadavků.


<a id="symbol-588787f47fb59bab"></a>

### `run_iob_recalc`

Identita `SYMBOL-588787f47fb59bab`.

```python
run_iob_recalc(user_id: int, *, kind: str='window', from_time: Optional[datetime]=None, to_time: Optional[datetime]=None, new_dose_timestamps: Optional[List[datetime]]=None, calculation_basis: str='pen_scan', source: str='api') -> str
```

Při obsazeném účtu zařadí práci a vrátí queued; jinak spustí první práci a nejvýše deset čekajících kol, agreguje chyby a vždy uvolní příznak běhu.

**Účinky, chyby a čas:** Paměť a navazující DB. Po limitu může vrátit done i se zbytkem fronty; selhaný vyjmutý požadavek se nevrací. Zrušení se předává.

**Návaznosti a ověření:** Ověřeno vnořené zařazení, chyba následovaná úspěchem, deset kol, zrušení a finally; nikoli skutečný paralelní procesový test.


<a id="symbol-824ce675628e7253"></a>

### `_prestav_historii_po_iob`

Identita `SYMBOL-824ce675628e7253`.

```python
_prestav_historii_po_iob(user_id: int, casy_davek: List[Optional[datetime]], *, duvod: str='po_prepoctu_iob') -> None
```

Z časů dávek připraví obnovu existujících jídelních protokolů; při běžícím IOB čeká po půlsekundě nejvýše 300 sekund a poté pokračuje.

**Účinky, chyby a čas:** DB a logování, běžné chyby zachytí, zrušení předá. Po timeoutu obnovuje i při stále běžícím IOB, bez záruky jeho úspěchu.

**Návaznosti a ověření:** Původní obal ověřen s virtuálním časem a náhradou spánku včetně pokračování po 300 sekundách.


<a id="symbol-db71305fcaebf8df"></a>

### `_prepocet_po_ulozeni_davek`

Identita `SYMBOL-db71305fcaebf8df`.

```python
_prepocet_po_ulozeni_davek(user_id: int, dose_timestamps: List[datetime]) -> str
```

Spustí bránu new_doses, pak obnovu protokolů a vrátí původní stav brány.

**Účinky, chyby a čas:** Asynchronní návazné operace; obnovu zkouší i po error nebo queued.

**Návaznosti a ověření:** Plánuje jej schedule_iob_recalc_after_dose_save; celé tělo přečteno a závislosti samostatně prověřeny.


<a id="symbol-638d34968f926d52"></a>

### `schedule_iob_recalc_after_dose_save`

Identita `SYMBOL-638d34968f926d52`.

```python
schedule_iob_recalc_after_dose_save(user_id: int, dose_timestamps: List[datetime]) -> None
```

Prázdné časy přeskočí, jinak zkopíruje seznam a naplánuje obalenou korutinu přes fire_and_forget.

**Účinky, chyby a čas:** Plánování úlohy na pozadí; vlastní zachycení chyby plánování zde není.

**Návaznosti a ověření:** Volající po zápisu syncu má vlastní obal. Prázdná a plánovaná větev ověřeny záznamníkem bez skutečného event loopu.


<a id="symbol-56cb3bb60c6a065e"></a>

### `reconcile_iob_recent`

Identita `SYMBOL-56cb3bb60c6a065e`.

```python
reconcile_iob_recent(user_id: int) -> str
```

Požádá společnou bránu o okno posledních 24 hodin s důvodem reconcile.

**Účinky, chyby a čas:** Delegace výpočtu; nedoplňuje automaticky libovolně starou práci ztracenou restartem.

**Návaznosti a ověření:** Pravidelný monitor přepočtů; přesné okno a důvod ověřeny.


<a id="symbol-3e962724141e1c73"></a>

### `_iob_lookback_minutes`

Identita `SYMBOL-3e962724141e1c73`.

```python
_iob_lookback_minutes() -> int
```

Vrátí maximum globální kompatibilní tabulky a konfigurační DIA_MINUTES.

**Účinky, chyby a čas:** Lokální import a výpočet maxima; osobní historii parametrů nečte.

**Návaznosti a ověření:** Předstih invalidace po úpravě dávky. Timeline má navíc vlastní osobní rozsah; v izolované kontrole ověřeno globálních 300 minut.


<a id="symbol-9a6e0caaea20a5b5"></a>

### `_recompute_iob_window`

Identita `SYMBOL-9a6e0caaea20a5b5`.

```python
_recompute_iob_window(user_id: int, from_time: datetime) -> None
```

Požádá bránu o window od zadaného času do nyní s důvodem dose_edit a zaloguje stav.

**Účinky, chyby a čas:** Asynchronní delegace; vrací None i při interním výsledku error.

**Návaznosti a ověření:** Invalidace dávky používá společnou bránu a její řízení souběhu.


<a id="symbol-d42e3bdb7d9b4115"></a>

### `_PendingOkno`

Identita `SYMBOL-d42e3bdb7d9b4115`.

```python
_PendingOkno()
```

Datový stav čekajícího ISF: příznak plného přepočtu a dvě meze.

**Účinky, chyby a čas:** Pouze paměť, bez validace pořadí mezí.

**Návaznosti a ověření:** Slučování časově omezených a plných požadavků ISF.


<a id="symbol-16cdd21f33fb8cb2"></a>

### `_PendingDny`

Identita `SYMBOL-16cdd21f33fb8cb2`.

```python
_PendingDny()
```

Datový stav čekajících jídel: příznak plné historie a množina UTC dnů.

**Účinky, chyby a čas:** Každá instance má vlastní prázdnou množinu; konstruktor neověřuje UTC půlnoc.

**Návaznosti a ověření:** Slučování dotčených dnů a přednost celé historie.


<a id="symbol-8eb8c05e3278e974"></a>

### `_merge_meals`

Identita `SYMBOL-8eb8c05e3278e974`.

```python
_merge_meals(user_id: int, dny: Optional[List[datetime]]) -> None
```

None přepne požadavek na plnou historii a vyčistí dny; jinak u neplného požadavku sjednotí množinu dnů.

**Účinky, chyby a čas:** Synchronní změna paměti. Prázdný seznam nemá stejný význam jako None.

**Návaznosti a ověření:** Ověřeno sjednocení dvou dnů i přebití plným přepočtem.


<a id="symbol-f22753bbfba615dd"></a>

### `_merge_isf`

Identita `SYMBOL-f22753bbfba615dd`.

```python
_merge_isf(user_id: int, od: Optional[datetime], do: Optional[datetime]) -> None
```

Chybění kterékoli meze nastaví plný přepočet; jinak normalizuje a rozšíří začátek a konec neplného požadavku.

**Účinky, chyby a čas:** Synchronní změna paměti, bez odmítnutí obrácených mezí.

**Návaznosti a ověření:** Ověřeno sjednocení intervalů i jediná chybějící mez.


<a id="symbol-d0b71ef43213ec5d"></a>

### `_s_frontou`

Identita `SYMBOL-d0b71ef43213ec5d`.

```python
_s_frontou(user_id: int, *, druh: str, lock_class: int, ceka, vezmi, proved) -> str
```

Nejvýše desetkrát získá advisory lock, vyjme požadavek a provede jej; při obsazení zkouší po dvou sekundách nejvýše 600 sekund. Vrátí done, error nebo left.

**Účinky, chyby a čas:** Zámek a delegace DB. Vnitřní catch chrání provedení, nikoli získání/uvolnění zámku či vyjmutí. Po deseti kolech může zbývat práce; selhaný vyjmutý požadavek se nevrací.

**Návaznosti a ověření:** S explicitními náhradami ověřeno opakování, timeout, chyba i limit kol. Skutečný souběh PostgreSQL nebyl proveden.


<a id="symbol-6080d50a69956168"></a>

### `_recalc_meals`

Identita `SYMBOL-6080d50a69956168`.

```python
_recalc_meals(user_id: int, dny: Optional[List[datetime]]=None) -> str
```

Sloučí požadavek; při existujícím pracovníkovi vrátí queued, jinak spustí společnou frontu pod zámkem 4201 a ve finally uvolní příznak pracovníka.

**Účinky, chyby a čas:** Paměťová fronta a navazující DB; plná historie a seznam UTC dnů volají různé metody.

**Návaznosti a ověření:** Obě větve i zařazení během běhu ověřeny s explicitním adaptérem služby.


<a id="symbol-302fe5b92c43e807"></a>

### `_recalc_meals._vezmi`

Identita `SYMBOL-302fe5b92c43e807`.

```python
_vezmi()
```

Vyjme požadavek účtu z jídelní fronty, při absenci vrátí nový plný požadavek.

**Účinky, chyby a čas:** Synchronní změna mapy, žádné vlastní DB čtení.

**Návaznosti a ověření:** Callback spouštěný po získání zámku.


<a id="symbol-0e80761198f06883"></a>

### `_recalc_meals._proved`

Identita `SYMBOL-0e80761198f06883`.

```python
_proved(p: _PendingDny) -> None
```

Ve vlastní session zavolá run_full_historical nebo run_meal_days a zaloguje počty.

**Účinky, chyby a čas:** DB delegace a logování; chybu předává společnému pracovníkovi.

**Návaznosti a ověření:** Obě původní větve ověřeny s náhradní session a výpočtem; vlastní numerika jídla není součástí tohoto ověření.


<a id="symbol-2d62bfaf28fb0ced"></a>

### `_recalc_meals.lambda#1`

Identita `SYMBOL-2d62bfaf28fb0ced`.

```python
lambda 
```

Vrací, zda účet má požadavek v mapě čekajících jídel.

**Účinky, chyby a čas:** Čistý callback nad pamětí procesu.

**Návaznosti a ověření:** Řídí další kolo a zjištění zbytku fronty.


<a id="symbol-a2e36c34b1838346"></a>

### `_recalc_isf`

Identita `SYMBOL-a2e36c34b1838346`.

```python
_recalc_isf(user_id: int, od: Optional[datetime]=None, do: Optional[datetime]=None) -> str
```

Sloučí ISF okno; při běžícím pracovníkovi vrátí queued, jinak použije společnou frontu pod zámkem 4202 a vždy uvolní příznak běhu.

**Účinky, chyby a čas:** Paměť a DB delegace; plný požadavek přebije omezené okno.

**Návaznosti a ověření:** Ověřeny plná, dostatečně stará i dosud nezralá větev; vlastní ISF má samostatnou referenci.


<a id="symbol-95479275e62d166e"></a>

### `_recalc_isf._vezmi`

Identita `SYMBOL-95479275e62d166e`.

```python
_vezmi()
```

Vyjme čekající ISF požadavek, při absenci vytvoří plný.

**Účinky, chyby a čas:** Synchronní změna paměti.

**Návaznosti a ověření:** Po chybě navazujícího výpočtu se vyjmutý požadavek automaticky nevrací.


<a id="symbol-4d3a7b79d6d7a28a"></a>

### `_recalc_isf._proved`

Identita `SYMBOL-4d3a7b79d6d7a28a`.

```python
_proved(p: _PendingOkno) -> None
```

Plný požadavek předá službě; omezený konec zkrátí na nyní minus CGM_WINDOW_H a počítá jen neprázdné zralé okno.

**Účinky, chyby a čas:** DB delegace a logování. Nezralý požadavek může být spotřebován bez výpočtu; pozdější práci zajišťuje periodická kontrola.

**Návaznosti a ověření:** Ověřeno omezení o tři hodiny i přeskočení celé nezralé části.


<a id="symbol-8fec49d361e2f20f"></a>

### `_recalc_isf.lambda#1`

Identita `SYMBOL-8fec49d361e2f20f`.

```python
lambda 
```

Vrací, zda účet má čekající ISF požadavek.

**Účinky, chyby a čas:** Čistý callback nad mapou.

**Návaznosti a ověření:** Společný pracovník rozpoznává nové a zbývající požadavky.


<a id="symbol-598a364c957980dd"></a>

### `invalidate_after_dose_mutation`

Identita `SYMBOL-598a364c957980dd`.

```python
invalidate_after_dose_mutation(user_id: int, old_timestamp: datetime, new_timestamp: Optional[datetime]=None, recompute_iob: bool=True) -> None
```

Při recompute_iob vybere dřívější čas minus globální předstih a zkusí IOB i protokoly; pak nezávisle zkouší plnou historii jídel a ISF.

**Účinky, chyby a čas:** Navazující práce po commitu, běžné chyby jednotlivých operací loguje. Časová kotva před try předpokládá porovnatelné vstupy.

**Návaznosti a ověření:** Ověřeno pořadí, pokračování po chybě IOB a vynechání IOB/protokolů při pouhé změně vazby. Zdrojová dávka se v testu neupravovala.


<a id="symbol-82d330eb1230cb9e"></a>

### `invalidate_after_meal_change`

Identita `SYMBOL-82d330eb1230cb9e`.

```python
invalidate_after_meal_change(user_id: int, casy_jidel: Optional[List[Optional[datetime]]]=None) -> None
```

Z časů určí dotčené UTC dny; jídla přepočítá, pokud je některý den nejpozději včera, a ISF v okně min času minus tři hodiny až max času plus pět hodin. Bez časů žádá obě plné historie.

**Účinky, chyby a čas:** Dvě oddělená zachycení chyb; nepočítá celkové IOB. Směs starších a dnešních dnů předá dál, další filtr má jídelní služba.

**Návaznosti a ověření:** Ověřeny dnešní a smíšené dny, ISF interval i plný fallback s explicitními náhradami; původní denní helper přečten.


<a id="symbol-88a00df5085b22a2"></a>

### `invalidate_after_rescue_change`

Identita `SYMBOL-88a00df5085b22a2`.

```python
invalidate_after_rescue_change(user_id: int, casy: List[Optional[datetime]]) -> None
```

Po očištění časů obnoví pouze dotčená jídla s existujícím protokolem účtu a nezávisle ISF od min času minus tři hodiny do max času plus tři hodiny.

**Účinky, chyby a čas:** DB čtení, přestavba a ISF; běžné chyby obou částí odděleně loguje, zrušení předává. Nový protokol pouze kvůli rescue nevytváří.

**Návaznosti a ověření:** Celé tělo a uživatelská izolace SQL přečteny. Tato DB větev nebyla v 67 kontrolách vykonána; plánování má samostatné ověření.


<a id="symbol-e3ee7e4d31c48b9a"></a>

### `naplanuj_po_zmene_zachrany`

Identita `SYMBOL-e3ee7e4d31c48b9a`.

```python
naplanuj_po_zmene_zachrany(user_id: int, casy: List[Optional[datetime]]) -> None
```

Vynechá None časy, prázdný seznam přeskočí a jinak naplánuje invalidaci přes fire_and_forget.

**Účinky, chyby a čas:** Plánování úlohy bez vlastního zachycení chyby; zachytává ji routerový obal.

**Návaznosti a ověření:** Prázdná a plánovaná větev ověřeny záznamníkem, bez skutečného plánovače nebo zápisu léčby.
