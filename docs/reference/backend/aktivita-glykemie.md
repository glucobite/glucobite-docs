# Aktivity, glykémie a vykreslení reportové sekce

[Reference](../README.md) · [Uživatelské čtení](../../uzivatel/aktivity-v-reportu.md) · [Výpočet](../../medicina/aktivita-glykemie.md) · [Technický tok](../../technika/aktivita-glykemie.md)

Celá služba má 22 významových karet; další dvě popisují místní helpery vykreslení. Původní izolované části mají 135 syntetických kontrol. [Platnost vydání](../../zmeny/vydani.md).

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/services/activity_glucose_service.py`

<a id="symbol-c84224dd6c9b3a74"></a>
### `build_activity_glucose_section`

**ID:** `SYMBOL-c84224dd6c9b3a74` · **Umístění:** `backend/services/activity_glucose_service.py:170`

```python
build_activity_glucose_section(db: AsyncSession, user_id: int, period_from: datetime, period_to: datetime, to_local: Optional[Callable[[datetime], datetime]]=None, hypo_threshold: float=DEFAULT_HYPO_THRESHOLD) -> Dict[str, Any]
```

Sestaví doplňkovou reportovou sekci propojující uložené aktivity Garmin s glykémií a kontextem.

**Vstupy, výsledek, účinky a meze:** Volá ji export_report pro účet, polootevřené období, převod místního času a osobní dolní mez TIR. Vybírá aktivity podle začátku, načte CGM až 12 hodin za poslední konec, tep, IOB, jídla a rescue; _build_item vytvoří řádky a _summarize počty. Bez aktivit vrátí available=False a sondu watch_active. S aktivitami je watch_active vždy True, i bez vzorků. Čte DB, nic neukládá a nemění dávku. Chyby hlavních loaderů propaguje; teprve caller je zachytí a označí degraded.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-72d0158a2bc80516"></a>
### `_summarize`

**ID:** `SYMBOL-72d0158a2bc80516` · **Umístění:** `backend/services/activity_glucose_service.py:241`

```python
_summarize(items: Sequence[Dict[str, Any]]) -> Dict[str, Any]
```

Sečte příznaky jednotlivých aktivit a rozdělí je podle hrubého typu zátěže.

**Vstupy, výsledek, účinky a meze:** Vstupem jsou dict řádky _build_item. Výstup obsahuje počty hodnotitelných oken, nízké důvěry, výskytu nízkých hodnot a aktivity s rescue. Rescue_count počítá aktivity, ne počet rescue událostí. Noční příznak sčítá nezávisle na hypo_late, proto může noční počet překročit počet pozdních epizod. By_load řadí podle LOAD_LABELS; neznámý klíč mimo tento číselník vynechá. Žádné průměry ani odhad pravděpodobnosti; překrývající se aktivity mohou sdílet stejný CGM nález.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-ca5516f4a1ef11ef"></a>
### `_load_activities`

**ID:** `SYMBOL-ca5516f4a1ef11ef` · **Umístění:** `backend/services/activity_glucose_service.py:294`

```python
_load_activities(db: AsyncSession, user_id: int, period_from: datetime, period_to: datetime) -> List[GarminActivity]
```

Vybere aktivity účtu, které začaly v reportovaném období.

**Vstupy, výsledek, účinky a meze:** SQL user_id a started_at>=from, started_at<to, vzestupné řazení. Aktivita jen překrývající začátek období se nevybere; konec může přesáhnout období. Žádný další filtr dokončenosti či deduplikace v této vrstvě. Výjimka SQL jde volajícímu; čte model GarminActivity.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-258815d84703cdb1"></a>
### `_watch_sent_anything`

**ID:** `SYMBOL-258815d84703cdb1` · **Umístění:** `backend/services/activity_glucose_service.py:316`

```python
_watch_sent_anything(db: AsyncSession, user_id: int, period_from: datetime, period_to: datetime) -> bool
```

Zjistí, zda účet v období odeslal alespoň jeden Garmin CIQ vzorek.

**Vstupy, výsledek, účinky a meze:** SQL vybere ID s LIMIT 1 a časem [from,to). Neomezuje metric ani device_id. True tedy není důkaz správného sběru aktivit nebo čerstvého připojení právě daných hodinek. Zachycená Exception vrátí False, takže tento výsledek nerozlišuje žádné vzorky od chyby dotazu. Používá se jen při prázdném seznamu aktivit.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-deffed90913a6349"></a>
### `_load_cgm`

**ID:** `SYMBOL-deffed90913a6349` · **Umístění:** `backend/services/activity_glucose_service.py:345`

```python
_load_cgm(db: AsyncSession, user_id: int, window_from: datetime, window_to: datetime) -> List[Tuple[datetime, float]]
```

Načte časově seřazené dvojice času a glykémie pro rozšířené okno.

**Vstupy, výsledek, účinky a meze:** SQL omezuje účet a oba krajní časy včetně a rozbalí CGM_SENSOR_ONLY z reportu. Tento sdílený filtr může záviset na aktuálním reportovém kontextu; služba si výběr rodin sama nevytváří. Vrací UTC označené časy a float mmol/l. Sama nepřidává strop dneška, interpolaci ani deduplikaci. Chyby dotazu/převodu propagují. Dokumentační SQL test používal výslovnou syntetickou náhradu filtru.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-6dea6195470b347a"></a>
### `_load_hr`

**ID:** `SYMBOL-6dea6195470b347a` · **Umístění:** `backend/services/activity_glucose_service.py:374`

```python
_load_hr(db: AsyncSession, user_id: int, activities: Sequence[GarminActivity]) -> Dict[int, Dict[str, Any]]
```

Doplní počet, aritmetický průměr a maximum tepových vzorků pro každou aktivitu.

**Vstupy, výsledek, účinky a meze:** Jeden SQL dotaz na aktivitu: stejný účet, stejné device_id, metric heart_rate, oba kraje aktivity včetně. Count(value) nezapočte NULL; při nule chybí položka výsledného dict. Průměr a maximum zaokrouhlí na 0 desetinných míst, jednotka tepů/min. Neměří zóny, intenzitu ani časové pokrytí a neprovádí vlastní fyziologickou filtraci. Chyby propagují.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-1682da49747d5931"></a>
### `_load_iob_at_start`

**ID:** `SYMBOL-1682da49747d5931` · **Umístění:** `backend/services/activity_glucose_service.py:422`

```python
_load_iob_at_start(db: AsyncSession, user_id: int, activities: Sequence[GarminActivity]) -> Dict[int, float]
```

Přiřadí k začátkům aktivit nejbližší uložené IOB bez nového výpočtu inzulinu.

**Vstupy, výsledek, účinky a meze:** Jeden dotaz na IOBTimeline účtu v rozsahu nejranější až nejpozdější start ±15 minut. Bisect zkouší předchozí a následující bod, rovná vzdálenost volí dřívější; přesných 15 minut platí. Následující bod je dovolený, jeden bod lze použít vícekrát. IOB v U zaokrouhlí na 2 místa, nula platí. Bez aktivit/body nebo při chybě SQL vrátí prázdnou mapu. Převody float mimo try mohou selhat; neověřuje obnovu transakce.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-6b2384aa981d792a"></a>
### `_load_carbs`

**ID:** `SYMBOL-6b2384aa981d792a` · **Umístění:** `backend/services/activity_glucose_service.py:481`

```python
_load_carbs(db: AsyncSession, user_id: int, window_from: datetime, window_to: datetime) -> List[Tuple[datetime, Optional[float]]]
```

Načte záznamy jídel a odvodí jejich známé sacharidy ze současného katalogu.

**Vstupy, výsledek, účinky a meze:** Výběr účtu, deleted_at=NULL, oba časy včetně; outer join váže ID katalogu i vlastníka. Resolve_meal_carbs přepočte porci při kladných hodnotách a stejných jednotkách, jinak None. Cizí katalog se nepoužije, událost zůstane s neznámou gramáží. Není to historický snapshot a pozdější editace katalogu mění výstup. SQL Exception→[], ale importy a následné převody jsou mimo catch. Vrací čas/g, ne radu ani odhad rescue.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-ee4e0999af9f478c"></a>
### `_load_rescues`

**ID:** `SYMBOL-ee4e0999af9f478c` · **Umístění:** `backend/services/activity_glucose_service.py:531`

```python
_load_rescues(db: AsyncSession, user_id: int, window_from: datetime, window_to: datetime) -> List[Tuple[datetime, Optional[float]]]
```

Načte samostatně zaznamenané rescue sacharidy v rozšířeném okně.

**Vstupy, výsledek, účinky a meze:** RescueEvent stejného účtu, is_deleted přesně False a časy včetně, vzestupně. None gramáže zůstává None, jiné se převádějí na float. Zachycená chyba SQL→[]; následné převody nejsou chráněné. Události se neslévají s jídly. _rescues_around následně zúží rozsah na start konkrétní aktivity až 12 hodin po jejím konci.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-595f13ba9f3e2aed"></a>
### `_build_item`

**ID:** `SYMBOL-595f13ba9f3e2aed` · **Umístění:** `backend/services/activity_glucose_service.py:569`

```python
_build_item(activity: GarminActivity, cgm: Sequence[Tuple[datetime, float]], hr: Optional[Dict[str, Any]], to_local: Optional[Callable[[datetime], datetime]]=None, *, hypo_threshold: float=DEFAULT_HYPO_THRESHOLD, iob_start: Optional[float]=None, carbs: Sequence[Tuple[datetime, Optional[float]]]=(), rescues: Sequence[Tuple[datetime, Optional[float]]]=()) -> Dict[str, Any]
```

Pro jednu aktivitu vytvoří datový řádek pro tabulku, souhrny a odvozenou křivku.

**Vstupy, výsledek, účinky a meze:** Vstup vyžaduje seřazené CGM dvojice (čas, mmol/l); sám je neřadí. Okna: během [start,end], po (end,end+360min], pozdě [end+240,end+720min]. Start/end CGM jsou první/poslední dostupný bod uvnitř, ne interpolované hranice. Delta se zaokrouhlí na 1 místo před _direction. Vyhodnotitelnost znamená >=2 řádky v daném okně, nízká důvěra <3 během; časové pokrytí nepočítá. Noční příznak čte čas minima i u nekvalifikovaného singletonu. Trvání pochází z duration_s, ne rozdílu časů. Připojí číselník sportu, IOB, oddělené jídlo/rescue a tep; bez DB zápisu.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-1e4832f284d03ff7"></a>
### `_direction`

**ID:** `SYMBOL-1e4832f284d03ff7` · **Umístění:** `backend/services/activity_glucose_service.py:707`

```python
_direction(delta: Optional[float]) -> Optional[str]
```

Převede zaokrouhlenou změnu glykémie na neutrální směr.

**Vstupy, výsledek, účinky a meze:** None→neznámý; delta<=−0,6 mmol/l→down, delta>=+0,6→up, mezi tím flat. Volající _build_item nejprve zaokrouhlil rozdíl na 1 místo. Není to regrese, rychlost změny ani posouzení prospěšnosti; samotná funkce nepřevádí jednotky.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-70f7163faab725bc"></a>
### `_hypo_episode`

**ID:** `SYMBOL-70f7163faab725bc` · **Umístění:** `backend/services/activity_glucose_service.py:722`

```python
_hypo_episode(series: Sequence[Tuple[datetime, float]], threshold: float) -> Dict[str, Any]
```

Označí přítomnost alespoň dvou po sobě jdoucích hodnot pod zadanou mezí.

**Vstupy, výsledek, účinky a meze:** Striktní value<threshold v mmol/l; vstupní pořadí bez kontroly časových mezer, duplicit nebo minimálního trvání. Vybere nejdelší souvislou posloupnost řádků pod mezí; při shodě první. Minimum a čas patří této posloupnosti, ne nutně nejnižšímu bodu celého okna. Points počítá všechny nízké body, i mimo vybraný běh. Bez kvalifikace zůstává hypo=False, ale min/at vyplní nejnižší osamocený bod; bez nízkých hodnot None/None/0. Není to časová definice cgm_epizody.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-45805ed69f86dd8b"></a>
### `_hypo_episode.lambda#1`

**ID:** `SYMBOL-45805ed69f86dd8b` · **Umístění:** `backend/services/activity_glucose_service.py:756`

```python
lambda p
```

Zvolí nejnižší bod mezi nequalifikovanými nízkými vzorky.

**Vstupy, výsledek, účinky a meze:** Klíč p[1] pro min(below) v singleton větvi _hypo_episode. Vrací glykémii v mmol/l; při shodě min zachová první vstupní bod. Neprovádí časový výběr ani další validaci.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-8b444835e8897f16"></a>
### `_hypo_episode.lambda#2`

**ID:** `SYMBOL-8b444835e8897f16` · **Umístění:** `backend/services/activity_glucose_service.py:764`

```python
lambda p
```

Zvolí minimum v nejdelší kvalifikované posloupnosti nízkých hodnot.

**Vstupy, výsledek, účinky a meze:** Klíč p[1] pro min(best_run). Výsledek neurčuje počet nebo trvání epizod, jen nadir zvolené posloupnosti. Jiná kratší posloupnost může mít nižší hodnotu.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-7cb71d853f400011"></a>
### `_is_nocturnal`

**ID:** `SYMBOL-7cb71d853f400011` · **Umístění:** `backend/services/activity_glucose_service.py:773`

```python
_is_nocturnal(at: Optional[datetime], to_local: Optional[Callable[[datetime], datetime]]=None) -> bool
```

Přiřadí čas bodu do lokálního nočního intervalu.

**Vstupy, výsledek, účinky a meze:** None→False; jinak použije to_local, byl-li předán, a denni_okna.je_noc(local.hour), tedy [00:00,06:00). Neověřuje spánek ani příznak kvalifikované epizody. Volá jej _build_item nad časem minima a _summarize potom příznak sčítá nezávisle.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-18b283e1d6651e90"></a>
### `_carbs_around`

**ID:** `SYMBOL-18b283e1d6651e90` · **Umístění:** `backend/services/activity_glucose_service.py:789`

```python
_carbs_around(carbs: Sequence[Tuple[datetime, Optional[float]]], start: datetime, end: datetime) -> Tuple[Optional[float], int, int]
```

Sečte známé sacharidy jídel kolem konkrétní aktivity a přizná neznámé gramáže.

**Vstupy, výsledek, účinky a meze:** Okno [start−60min,end+60min]. Návrat (součet g nebo None, počet všech jídel, počet None). Žádné jídlo→(None,0,0), jen neznámá→(None,n,n). Součet známých zaokrouhlí na 1 místo; známá nula je validní, i když katalogový resolver nulu běžně vrací jako neznámou. Záznamy nevytváří a rescue nezahrnuje.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-5c524ea728a1f598"></a>
### `_rescues_around`

**ID:** `SYMBOL-5c524ea728a1f598` · **Umístění:** `backend/services/activity_glucose_service.py:813`

```python
_rescues_around(rescues: Sequence[Tuple[datetime, Optional[float]]], start: datetime, late_to: datetime) -> Tuple[Optional[float], int]
```

Sečte známé rescue gramy od startu do konce pozdního okna aktivity.

**Vstupy, výsledek, účinky a meze:** Oba krajní časy včetně. Vrací (součet známých g na 1 místo nebo None, počet všech událostí). Samostatný počet neznámých gramáží nevrací; částečný součet může být menší než skutečný součet neznámých záznamů. Na rozdíl od jídel nevstupuje hodina před startem.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-097dd20f09abad4d"></a>
### `_curve`

**ID:** `SYMBOL-097dd20f09abad4d` · **Umístění:** `backend/services/activity_glucose_service.py:829`

```python
_curve(window: Sequence[Tuple[datetime, float]], start: datetime) -> List[List[float]]
```

Převede CGM okno na relativní časovou osu a omezí počet vykreslovaných bodů.

**Vstupy, výsledek, účinky a meze:** Do 90 bodů zachová všechny. Nad limit rozdělí vstup na nejvýše 45 košů podle počtu řádků a z každého vezme minimum a maximum v pořadí časů, totožnou dvojici odstraní set. Výstup [[minuty od startu,mmol/l]] zaokrouhlí na 1 místo. Uchová extrémy, nemusí uchovat první/poslední bod nebo tvar mezi nimi. Není to časový průměr; metriky _build_item počítá před proředěním. HTML tabulka tohoto bloku curve přímo nevykresluje.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-0f817bec688e74ee"></a>
### `_curve.lambda#1`

**ID:** `SYMBOL-0f817bec688e74ee` · **Umístění:** `backend/services/activity_glucose_service.py:858`

```python
lambda p
```

Vybere nejnižší glykémii v koši prořezávané křivky.

**Vstupy, výsledek, účinky a meze:** Klíč p[1] pro min(chunk). Při shodě volí první výskyt; současně s maximem zachovává dolní extrém koše bez průměrování.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-018ed0b88f1e47fb"></a>
### `_curve.lambda#2`

**ID:** `SYMBOL-018ed0b88f1e47fb` · **Umístění:** `backend/services/activity_glucose_service.py:859`

```python
lambda p
```

Vybere nejvyšší glykémii v koši prořezávané křivky.

**Vstupy, výsledek, účinky a meze:** Klíč p[1] pro max(chunk), při shodě první výskyt. Dvojice s minimem je následně deduplikována podle celé dvojice času a hodnoty.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-11d892278fcefa29"></a>
### `_curve.lambda#3`

**ID:** `SYMBOL-11d892278fcefa29` · **Umístění:** `backend/services/activity_glucose_service.py:861`

```python
lambda p
```

Seřadí dva extrémy jednoho koše podle času.

**Vstupy, výsledek, účinky a meze:** Klíč p[0] pro sorted({lo,hi}); nezajišťuje nové celkové seřazení nesprávně uspořádaného vstupu. Funkce očekává časově seřazené CGM z loaderu.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-edf94b3e361026e2"></a>
### `_utc`

**ID:** `SYMBOL-edf94b3e361026e2` · **Umístění:** `backend/services/activity_glucose_service.py:869`

```python
_utc(value: datetime) -> datetime
```

Doplní UTC k časovému údaji bez zóny.

**Vstupy, výsledek, účinky a meze:** Naivní datetime.replace(tzinfo=UTC); údaj se zónou vrátí beze změny. Neprovádí převod všech offsetů na UTC navzdory krátkému názvu. Uložené UTC časy z RAM SQLite tak lze porovnávat s ostatními časy.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

## Modul `backend/routers/report_html.py`

<a id="symbol-f4f066bc2fc4fd72"></a>
### `_build_html._num`

**ID:** `SYMBOL-f4f066bc2fc4fd72` · **Umístění:** `backend/routers/report_html.py:9270`

```python
_num(v, unit='', nd=1)
```

Naformátuje číselný údaj v tabulce aktivit nebo místo něj zobrazí pomlčku.

**Vstupy, výsledek, účinky a meze:** Lokální helper aktivity v _build_html: int/float formátuje pevným počtem desetinných míst a připojí jednotku; ostatní typy→HTML em dash. Python bool je podtřídou int a projde také. Není vstupní validátor nebo lokalizace celého reportu. Původní izolovaný blok byl vykonán, úplný _build_html nikoli.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).

<a id="symbol-5d695244c1b4c043"></a>
### `_build_html._ag_card`

**ID:** `SYMBOL-5d695244c1b4c043` · **Umístění:** `backend/routers/report_html.py:9273`

```python
_ag_card(label, value, color='#1565C0', note='')
```

Sestaví HTML jedné souhrnné karty aktivit.

**Vstupy, výsledek, účinky a meze:** Vkládá předané label/value/color/note do pevného HTML. Sám nepočítá žádná čísla a neescapuje hodnoty; aktuální caller je skládá z vlastních popisků a souhrnů. Hodnoty karet zahrnují celý seznam, zatímco tabulka jen prvních 20 aktivit. Bez hodnotitelného okna caller zpravidla použije pomlčku.

**Souvislosti:** [Aktivity v reportu](../../uzivatel/aktivity-v-reportu.md) → [výběr dat a chyby](../../technika/aktivita-glykemie.md) → [okna, prahy a počty](../../medicina/aktivita-glykemie.md).
