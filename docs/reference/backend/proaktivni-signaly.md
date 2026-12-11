# Reference výpočtu proaktivních signálů a API

[Reference](../README.md) · [Výpočtové karty](../../medicina/proaktivni-signaly.md) · [Předání telefonu](../../technika/proaktivni-signaly.md) · [API](../../api/operace/alerts.md)

Vlastník: serverová analytika. Kompletně přečtená služba a router, 31 karet včetně modelů odpovědi a callbacku. Celek 93 izolovaných kontrol. Agregační PostgreSQL výsledky měly explicitní nosiče a SQL bylo zkompilováno; vybrané dotazy a API běžely ve skutečné SQLite v paměti. Zónu, denní resolver, vlastnictví a překlad nahrazovaly pojmenované závislosti. [Verze a meze](../../zmeny/vydani.md).

## Modul `backend/services/proactive_alerts_service.py`

<a id="symbol-02de5927bc88f393"></a>
### `get_alert_message`

**ID:** `SYMBOL-02de5927bc88f393` · **Umístění:** `backend/services/proactive_alerts_service.py:82`

```python
get_alert_message(alert_type: str, locale: str | None=None) -> str
```

Vybere verzovaný text známého proaktivního typu v požadovaném jazyce.

**Vstupy, výsledek, účinky a meze:** ALERT_MESSAGE_KEYS mapuje tři typy na překladový klíč. Neznámý typ vrací prázdný řetězec; známý deleguje translator(locale). Používá API a inicializace českých kompatibilních konstant při importu. Není doručovací službou a neukládá řádek.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-fff5313cfda025ba"></a>
### `_local_today`

**ID:** `SYMBOL-fff5313cfda025ba` · **Umístění:** `backend/services/proactive_alerts_service.py:107`

```python
_local_today(tz: ZoneInfo)
```

Vrací dnešní kalendářní datum v předaném pásmu.

**Vstupy, výsledek, účinky a meze:** Čte datetime.now(tz).date(); stejný UTC okamžik může patřit jinému dni v jiném pásmu. Vstup ZoneInfo, výstup date. Používají všechny místní denní výpočty, bez databázových účinků.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-4bd335a1c5127837"></a>
### `_local_midnight_utc`

**ID:** `SYMBOL-4bd335a1c5127837` · **Umístění:** `backend/services/proactive_alerts_service.py:112`

```python
_local_midnight_utc(d, tz: ZoneInfo) -> datetime
```

Převede místní půlnoc zadaného dne do UTC pro časový filtr.

**Vstupy, výsledek, účinky a meze:** Datum a ZoneInfo; sestaví zónový datetime a astimezone UTC. Respektuje změnu letního času, nepřičítá pevný posun. TDD a poslední bolus pomocí něj vymezují dolní hranici SQL.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-dad1ad747bf1cd6f"></a>
### `_round`

**ID:** `SYMBOL-dad1ad747bf1cd6f` · **Umístění:** `backend/services/proactive_alerts_service.py:117`

```python
_round(v, ndigits=1)
```

Převede dostupné číslo na float a zaokrouhlí výstup.

**Vstupy, výsledek, účinky a meze:** None zůstane None, jinak round(float(v), ndigits), výchozí jedno desetinné místo. Nenumerický vstup může selhat. Jde o prezentaci výsledků; klasifikace většinou předchází tomuto helperu.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-ce91725856c5dc54"></a>
### `_daily_series`

**ID:** `SYMBOL-ce91725856c5dc54` · **Umístění:** `backend/services/proactive_alerts_service.py:121`

```python
_daily_series(db: AsyncSession, user_id: int, metric: str, days: int, tz: Optional[ZoneInfo]=None)
```

Načte denní wearable metriku přes společný resolver a uspořádá ji pro výpočet.

**Vstupy, výsledek, účinky a meze:** User_id, metric, days a pásmo. Resolve_daily žádá od místního dne minus days do dneška, bez user_prefs. Převádí point.value na float, TypeError/ValueError vynechá, nulu zachová a vrátí dvojice date/hodnota vzestupně. Nedoplňuje chybějící dny, zde nevaliduje konečnost. Chyba resolveru se šíří.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-b73f738aa2090fe0"></a>
### `_daily_series.lambda#1`

**ID:** `SYMBOL-b73f738aa2090fe0` · **Umístění:** `backend/services/proactive_alerts_service.py:162`

```python
lambda x
```

Řadí denní body podle jejich data.

**Vstupy, výsledek, účinky a meze:** Callback v _daily_series vrací první položku dvojice. Nemění hodnotu, neurčuje zdroj a neprovádí agregaci. Používá jej sort nad místním seznamem.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-d499eaf6fbb4f759"></a>
### `_last_date`

**ID:** `SYMBOL-d499eaf6fbb4f759` · **Umístění:** `backend/services/proactive_alerts_service.py:166`

```python
_last_date(series)
```

Dohledá datum posledního bodu již seřazené denní řady.

**Vstupy, výsledek, účinky a meze:** Prázdná řada vrátí None, jinak series[-1][0]. Pomáhá vypočítat as_of a stale i tehdy, když current nebyl přijat. Řazení sám neověřuje.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-c35bf53c3575022c"></a>
### `_split_current_baseline`

**ID:** `SYMBOL-c35bf53c3575022c` · **Umístění:** `backend/services/proactive_alerts_service.py:172`

```python
_split_current_baseline(series, today=None, max_age_days: Optional[int]=CURRENT_MAX_AGE_DAYS)
```

Oddělí poslední dostupnou hodnotu od průměru a rozptylu předchozích dnů.

**Vstupy, výsledek, účinky a meze:** Vzestupná řada, volitelné today a max_age_days=2. Starší poslední bod změní current na None, ale baseline ponechá. Průměr a populační odchylka ze všech předchozích bodů, jediný bod má odchylku 0. Vrací current/mean/std/počet baseline; prázdná řada None/None/None/0. Bez today či limitu guard stáří neplatí; budoucí datum neodmítá.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-690eb178004c4dff"></a>
### `_classify_vs_baseline`

**ID:** `SYMBOL-690eb178004c4dff` · **Umístění:** `backend/services/proactive_alerts_service.py:199`

```python
_classify_vs_baseline(today, base_mean, base_std, low_ratio, good_ratio)
```

Klasifikuje HRV vůči vlastnímu průměru a odchylce.

**Vstupy, výsledek, účinky a meze:** Chybějící current nebo nekladná/chybějící baseline → None. Při kladném std z-skóre <=−0,75 low, >=0,75 good; jinak normal. Bez rozptylu používá poměr a předané low_ratio/good_ratio, obě hrany včetně. Čistý výpočet bez minimálního počtu baseline nad rámec calleru.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-45b712d7befc885a"></a>
### `_classify_readiness`

**ID:** `SYMBOL-45b712d7befc885a` · **Umístění:** `backend/services/proactive_alerts_service.py:219`

```python
_classify_readiness(today, base_mean)
```

Použije absolutní a relativní meze readiness ve stanoveném pořadí.

**Vstupy, výsledek, účinky a meze:** Chybějící current → None; <70 low; při baseline current <= baseline−5 low; >=85 good; jinak normal. Poklesová větev předchází good, proto 85 při baseline 90 dává low. Jediný den bez baseline může být klasifikovatelný.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-d5c8f01e8f35d3f5"></a>
### `compute_recovery_status`

**ID:** `SYMBOL-d5c8f01e8f35d3f5` · **Umístění:** `backend/services/proactive_alerts_service.py:234`

```python
compute_recovery_status(db: AsyncSession, user_id: int, tz: Optional[ZoneInfo]=None) -> dict
```

Spojí dnešní dostupnou readiness a HRV do příznaku regenerace.

**Vstupy, výsledek, účinky a meze:** Načítá dvě denní řady s14denní délkou parametru, rozdělí current/baseline a klasifikuje. Readiness má přednost před HRV. Bez výsledku status normal a available False. As_of je maximum posledních dat obou řad, stale podle jeho stáří>2dny; nemusí označovat klasifikační metriku. Číselné výstupy round1. Jen čtení, chyba závislosti se šíří. Používá agregátor a noční skóre.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-b5e6c492301444be"></a>
### `_tdd_today_and_baseline`

**ID:** `SYMBOL-b5e6c492301444be` · **Umístění:** `backend/services/proactive_alerts_service.py:283`

```python
_tdd_today_and_baseline(db: AsyncSession, user_id: int, tz: Optional[ZoneInfo]=None)
```

Sečte vlastní terapeutické dávkové řádky do lokálních dnů a oddělí dnešek od baseline.

**Vstupy, výsledek, účinky a meze:** SQL filtr vlastník, nesmazáno, is_prime IS False a dolní půlnoc dne minus 14. Skupina přes timezone a cast Date, součet amount všech typů. Chybí horní mez a filtr kladného množství. Dnešek bez řádků None, baseline mean všech ostatních vrácených dnů včetně případných budoucích. Nejde o dopočet chybějících dnů nulou.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-21d7687c4c937264"></a>
### `_last_bolus_today`

**ID:** `SYMBOL-21d7687c4c937264` · **Umístění:** `backend/services/proactive_alerts_service.py:311`

```python
_last_bolus_today(db: AsyncSession, user_id: int, tz: Optional[ZoneInfo]=None)
```

Vrací hodinu a množství nejnovější vlastní rapid dávky od místní půlnoci.

**Vstupy, výsledek, účinky a meze:** Vlastník, rapid, nesmazaná a is_prime IS False; timestamp sestupně, limit 1. Nenalezení None. Jinak místní hodina a float U. Chybí horní mez vůči nyní, budoucí řádek tak může vyhrát. Není výpočtem IOB.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-33781a09c0494ac9"></a>
### `compute_night_hypo_risk`

**ID:** `SYMBOL-33781a09c0494ac9` · **Umístění:** `backend/services/proactive_alerts_service.py:339`

```python
compute_night_hypo_risk(db: AsyncSession, user_id: int, recovery: Optional[dict]=None, tz: Optional[ZoneInfo]=None, locale: str | None=None) -> dict
```

Sečte čtyři orientační faktory nočního skóre.

**Vstupy, výsledek, účinky a meze:** Recovery může být dodáno, jinak se dopočte. Low status+30; kroky>=1,4×kladné baseline+25; dnešní TDD>=1,2×kladné baseline+20; poslední rapid v18–23h s>=3U+25. Elevated od 50, jinak normal. Chybějící faktor nepřidá body, celkovou available bránu výstup nemá. Lokalizuje texty faktorů. Čte data, nezapisuje a nemění dávku; čas zobrazení určuje až monitor.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-8aabec47fe87de2b"></a>
### `compute_post_exercise_flag`

**ID:** `SYMBOL-8aabec47fe87de2b` · **Umístění:** `backend/services/proactive_alerts_service.py:392`

```python
compute_post_exercise_flag(db: AsyncSession, user_id: int, tz: Optional[ZoneInfo]=None) -> dict
```

Označí nadobvyklý počet kroků jako příznak vyšší aktivity.

**Vstupy, výsledek, účinky a meze:** Current s dvoudenní tolerancí. True při >=1,5×kladné baseline nebo >=12000, jinak False. Vrací current a baseline převedené int a při detekci českou kompatibilní note. Neověřuje sport ani intenzitu; chybějící data nejsou důkazem žádné aktivity.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-5aebad62bc1a695b"></a>
### `_glucose_cv`

**ID:** `SYMBOL-5aebad62bc1a695b` · **Umístění:** `backend/services/proactive_alerts_service.py:420`

```python
_glucose_cv(db: AsyncSession, user_id: int, days: int) -> Optional[float]
```

Z agregační odpovědi CGM vypočte koeficient variability.

**Vstupy, výsledek, účinky a meze:** Klouzavé UTC okno days, vlastní řádky bez manual, kalibrace a smazání. SQL avg/stddev_samp/count, bez horní meze, priority zdroje či pokrytí. Počet<20, falsy mean nebo sd vrací None; také skutečná sd0 se ztratí. Jinak 100×sd/mean. Čte databázi, chyby se šíří.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-260609b181001520"></a>
### `_hrv_zscore`

**ID:** `SYMBOL-260609b181001520` · **Umístění:** `backend/services/proactive_alerts_service.py:446`

```python
_hrv_zscore(db: AsyncSession, user_id: int, week_days: int, base_days: int, tz: Optional[ZoneInfo]=None)
```

Porovná průměr HRV aktuálního týdne s předchozí základní řadou.

**Vstupy, výsledek, účinky a meze:** Denní data base_days; nejméně 4 body celkem. Dny po today−week_days tvoří týden, ostatní baseline. Alespoň 1 týdenní a2 baseline body, kladná populační odchylka. Vrací z, week_mean a base_mean s postupnými None fallbacky. Nepoužívá current guard stáří ani povinné pokrytí celého týdne.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-b5dde002dd87fc13"></a>
### `compute_weekly_recovery_variability`

**ID:** `SYMBOL-b5dde002dd87fc13` · **Umístění:** `backend/services/proactive_alerts_service.py:467`

```python
compute_weekly_recovery_variability(db: AsyncSession, user_id: int, tz: Optional[ZoneInfo]=None) -> dict
```

Spojí vyšší CV a nižší HRV do týdenního příznaku.

**Vstupy, výsledek, účinky a meze:** CGM CV za 7 UTC dní a HRV týden vůči 28denní řadě. Flag jen při CV>36 a z<−0,5, chybějící vstup False. Poté round CV/průměrů1 a z2; viditelná rovnost s prahem může skrývat původní překročení. Jen čtení, není kauzální závěr.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-5e6e82ec4355434a"></a>
### `classify_coverage`

**ID:** `SYMBOL-5e6e82ec4355434a` · **Umístění:** `backend/services/proactive_alerts_service.py:496`

```python
classify_coverage(*, configured: bool, ever: bool, coverage_pct: float, gap_days: Optional[int], since_days: Optional[int], no_attention: bool) -> tuple[Optional[str], bool]
```

Z připojení, historie a mezí určí stav kontinuity zdroje.

**Vstupy, výsledek, účinky a meze:** Nenakonfigurováno → None/False. Pokud někdy přišla data, coverage<50 nebo gap>3 znamená gap, jinak ok. Bez historie since_days>7 dává never_arrived, jinak pending. No_attention vždy potlačí needs_attention, ale nemění state. Čistý helper pro výsledek coverage.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-fbb222475e44ddb1"></a>
### `compute_wearables_coverage`

**ID:** `SYMBOL-fbb222475e44ddb1` · **Umístění:** `backend/services/proactive_alerts_service.py:525`

```python
compute_wearables_coverage(db: AsyncSession, user_id: int, days: int=COVERAGE_DAYS, tz: Optional[ZoneInfo]=None) -> list
```

Spočítá počet dostupných denních dat sledovaných připojených zdrojů.

**Vstupy, výsledek, účinky a meze:** Registr poskytne vlastnictví a modely. Bez denní tabulky, při nehlídání či nenakonfigurování zdroj vynechá. SQL max(date) z celé historie; distinct dat v intervalu dnes−(days−1)…dnes. Má-li zdroj v registru coverage_daily_filter, přidá se do obou dotazů; v současném kódu repozitáře (N19, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) jde o HC, takže řádek se samými null nezaloží ever, last_date ani den v okně. HC účet jen s takovými řádky pak není konfigurovaný a jeho položka v odpovědi chybí. Procento round1, gap místní dny, stáří připojení celéUTCdny nejméně 0. HealthConnect vypíná attention. Vrací seznam metadat a stavů; žádný zápis, obecné days nevaliduje, chyba dotazu se šíří.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-9eecfa3d121b5a67"></a>
### `compute_risky_hours`

**ID:** `SYMBOL-9eecfa3d121b5a67` · **Umístění:** `backend/services/proactive_alerts_service.py:629`

```python
compute_risky_hours(db: AsyncSession, user_id: int, lookback_days: int=RISKY_HOURS_LOOKBACK_DAYS, tz: Optional[ZoneInfo]=None) -> dict
```

Vybere lokální hodiny s větším počtem historicky nízkých CGM řádků.

**Vstupy, výsledek, účinky a meze:** Klouzavých 60 dní default, vlastní nemanuální nekalibrační nesmazané body<3,9. Počítá řádky, ne epizody; bez horní meze a jmenovatele všech bodů. Při součtu<15 default[0,1,12]. Jinak četnost>=max(3,0,4×maximum), hodiny číselně seřadí a vezme prvních 6. Prázdný výběr opět default. Výstup čte také časné upozornění BG telefonu.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-89c045d578c0e44e"></a>
### `compute_proactive_signals`

**ID:** `SYMBOL-89c045d578c0e44e` · **Umístění:** `backend/services/proactive_alerts_service.py:666`

```python
compute_proactive_signals(db: AsyncSession, user_id: int, tz: Optional[ZoneInfo]=None, locale: str | None=None) -> dict
```

Sestaví všech šest skupin výsledků v jednom požadavku.

**Vstupy, výsledek, účinky a meze:** Když tz chybí, vyřeší je z profilu; stejné user_id a pásmo předá postupně recovery, night, exercise, weekly, coverage a risky hours. Recovery znovu nepočítá pro night. Locale se předává nočním faktorům, nikoli české exercise note. Bez vlastního catch pro dílčí službu; chyba může zrušit celou odpověď. Čte API i hodinový monitor, samotný agregátor nic neukládá.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

## Modul `backend/routers/alerts.py`

<a id="symbol-22c704eba5cf2142"></a>
### `ProactiveAlertItem`

**ID:** `SYMBOL-22c704eba5cf2142` · **Umístění:** `backend/routers/alerts.py:34`

```python
ProactiveAlertItem(BaseModel)
```

Popisuje jednu uloženou proaktivní událost v API odpovědi.

**Vstupy, výsledek, účinky a meze:** Pydantic: type, fired_at a aktuálně lokalizované message jsou povinné řetězce, extra volitelný slovník. Fired_at není zde typově AwareDatetime. Uložený extra.message může mít jiný jazyk než message. Bez metod se zápisem; vytváří handler.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-dc4aa3c5c6505c25"></a>
### `RecoveryStatusOut`

**ID:** `SYMBOL-dc4aa3c5c6505c25` · **Umístění:** `backend/routers/alerts.py:41`

```python
RecoveryStatusOut(BaseModel)
```

Zpřístupňuje klasifikaci regenerace spolu s dostupností a podklady.

**Vstupy, výsledek, účinky a meze:** Povinné status a available; volitelné float HRV/readiness a baseline, as_of string/None a stale False. Normal není důkaz dostupnosti. Datové validace nejsou novou klinickou kontrolou. Plní se výsledkem compute_recovery_status.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-d14b6734ee0160c7"></a>
### `NightHypoRiskOut`

**ID:** `SYMBOL-d14b6734ee0160c7` · **Umístění:** `backend/routers/alerts.py:55`

```python
NightHypoRiskOut(BaseModel)
```

Nese úroveň, bodové skóre a textové faktory nočního signálu.

**Vstupy, výsledek, účinky a meze:** Povinné level string, score int, factors seznam string. Model nestanoví rozsah 0–100 ani enum, význam určuje služba. Skóre není pravděpodobnost.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-71a43d771d6a4802"></a>
### `PostExerciseOut`

**ID:** `SYMBOL-71a43d771d6a4802` · **Umístění:** `backend/routers/alerts.py:61`

```python
PostExerciseOut(BaseModel)
```

Nese příznak vyšší aktivity, kroky a poznámku.

**Vstupy, výsledek, účinky a meze:** Detected povinné bool, kroky a baseline volitelné int, note volitelný string. Chybějící počet není nula. Model neověřuje skutečné cvičení.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-5c51a293341d6486"></a>
### `WeeklyRecoveryOut`

**ID:** `SYMBOL-5c51a293341d6486` · **Umístění:** `backend/routers/alerts.py:68`

```python
WeeklyRecoveryOut(BaseModel)
```

Nese týdenní souběh CV a HRV.

**Vstupy, výsledek, účinky a meze:** Flag povinné bool, glucose_cv,hrv_z a oba průměry volitelné float. Jednotky: procenta, bezrozměrné z a HRV ms. None znamená nevyčíslitelnou část, False samo neprokazuje dostupnost obou vstupů.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-da0b6a18c32e86f0"></a>
### `WearableCoverageOut`

**ID:** `SYMBOL-da0b6a18c32e86f0` · **Umístění:** `backend/routers/alerts.py:76`

```python
WearableCoverageOut(BaseModel)
```

Přenáší stav jednoho připojeného a sledovaného wearable zdroje.

**Vstupy, výsledek, účinky a meze:** Povinné source,label,days_present,coverage_pct,ever a needs_attention. Datum/gap/connected_since mohou chybět; configured defaultTrue, state volitelnýstring. Vynechaný zdroj se neztotožňuje s položkou 0%. Datové typy samy nezaručují pokrytí všech metrik v daném dni.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-4082aeaedd1cbea5"></a>
### `RiskyHoursOut`

**ID:** `SYMBOL-4082aeaedd1cbea5` · **Umístění:** `backend/routers/alerts.py:97`

```python
RiskyHoursOut(BaseModel)
```

Nese hodinová čísla, způsob jejich volby a počet nízkých bodů.

**Vstupy, výsledek, účinky a meze:** Povinné hours seznamint, source string a total_lows int. Místní zóna účtu se číslům nepřipojuje samostatným polem. Total_lows je počet CGM řádků, ne epizod; model nemá vlastní validátor mezí 0–23.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-2db20dc2708860fa"></a>
### `ProactiveAlertsResponse`

**ID:** `SYMBOL-2db20dc2708860fa` · **Umístění:** `backend/routers/alerts.py:103`

```python
ProactiveAlertsResponse(BaseModel)
```

Skládá aktuální signály a dříve uložené aktivní události.

**Vstupy, výsledek, účinky a meze:** Všech osm hlavních polí je povinných: active_alerts, šest skupin signálů a server_time. Vnořené modely validují strukturu. Server_time je string a vzniká před výpočty; nedokládá čerstvost jednotlivých zdrojů. Prázdné seznamy jsou platné.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

<a id="symbol-ff8bf410d0cc7559"></a>
### `get_proactive_alerts`

**ID:** `SYMBOL-ff8bf410d0cc7559` · **Umístění:** `backend/routers/alerts.py:119`

```python
get_proactive_alerts(request: Request, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> ProactiveAlertsResponse
```

Vrátí aktuální signály a časově platné proaktivní záznamy přihlášeného účtu.

**Vstupy, výsledek, účinky a meze:** GET bez parametrů a těla; get_current_user a db dependency. Vyřeší locale z requestu, spočte všechny signály, vybere vlastní tři typy notification_log od−7dní sestupně. Denní typy dále vyřadí při stáří>24h, rovnosti zůstávají; budoucnost, počet ani kurzor neomezuje. Message znovu překládá, extra vrací původní. Nemá commit ani ACK, opakování nezapisuje. Výpočetní nebo DB chyba se zde nepřevádí na částečný úspěch.

**Souvislosti:** [Šest výpočtových karet](../../medicina/proaktivni-signaly.md) vysvětluje metriky a všechny meze. [Technický průchod](../../technika/proaktivni-signaly.md) rozlišuje službu, API, monitor, recovery banner, cache hodin a další notifikace. Mobilní části zde mají statické čtení, nikoli nově ověřené doručení.

