# Reference registru připojení, hlídání a kvality wearables

[Reference](../README.md) · [Připojení a dostupnost](../../technika/registr-wearables.md) · [Kvalita dat](../../medicina/kvalita-dat-wearables.md)

Vlastník: serverové integrace a reportová vrstva. Celý modul má 57 významových karet včetně callbacku.77 kontrol vykonalo původní registr, jeho metrickou závislost a12 původních ORM modelů s přizpůsobením Base/JSONB. Již popsané modely a metrická služba nejsou nově započtené. Skutečná SQLite pro owner/date/token/anchor; PG časové agregace a upsert jen kompilovány s explicitními odpověďmi. [Platnost](../../zmeny/vydani.md).

## Modul `backend/services/wearable_source_registry.py`

<a id="symbol-ac758e6511fe86a0"></a>
### `FreshnessSpec`

**ID:** `SYMBOL-ac758e6511fe86a0` · **Umístění:** `backend/services/wearable_source_registry.py:166`

```python
FreshnessSpec()
```

Neměnná specifikace čerstvosti: druh, očekávaný interval v minutách, násobek stáří, asynchronní kotva a volitelný klíč akce.

**Vstupy, výsledek, účinky a meze:** Sama nic neměří. Současné záznamy určují Ouru 1440×2 minut a Garmin 30×3 minut; HC tuto specifikaci nemá. Jednotliví čtenáři rozhodují, jak výsledek zobrazit.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-3d94447015d05b80"></a>
### `WearableSourceSpec`

**ID:** `SYMBOL-3d94447015d05b80` · **Umístění:** `backend/services/wearable_source_registry.py:184`

```python
WearableSourceSpec()
```

Neměnný úplný popis jednoho zdroje: identita a popisky, detekce, počty dnů, nepřítomné položky, rady, připojení od, denní model, objem, čerstvost, hromadná detekce a tabulky měření.

**Vstupy, výsledek, účinky a meze:** REGISTRY obsahuje Ouru, Garmin a HC. Volitelné pole coverage_daily_filter (N19, současný kód repozitáře, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) je funkce bez argumentů vracející SQL podmínku „řádek denní tabulky nese data“; None znamená, že se počítá každý řádek. Nastavuje ji jen HC ([`hc_den_ma_hodnotu`](health-connect-ingest-cas.md#SYMBOL-afbd34e7ca0ca993)), čte ji compute_wearables_coverage. Data_models vynechává tokeny a párování, aby jednorázové skrytí dat nevymazalo fakt připojení. Textový hint_key je jiný než akce freshness.stale_hint.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-0844b5e00e2689e7"></a>
### `_detect_oura`

**ID:** `SYMBOL-0844b5e00e2689e7` · **Umístění:** `backend/services/wearable_source_registry.py:246`

```python
_detect_oura(db, user_id: int) -> Optional[bool]
```

Počet vlastních řádků OuraToken převádí na fakt connected.

**Vstupy, výsledek, účinky a meze:** Nevyhodnocuje is_active, expires_at ani platnost OAuth. I syntetický neaktivní a prošlý uložený token znamenal True; tato odpověď není potvrzením funkčního sběru. Chybu zachytává nadřazený agregátor.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-c087856a87f1b5a4"></a>
### `_detect_garmin`

**ID:** `SYMBOL-c087856a87f1b5a4` · **Umístění:** `backend/services/wearable_source_registry.py:254`

```python
_detect_garmin(db, user_id: int) -> Optional[bool]
```

Detekuje vlastní device token typu garmin_ciq s revoked_at IS NULL.

**Vstupy, výsledek, účinky a meze:** Nečte GarminConnection, poslední kontakt ani expires_at. Neodvolaný prošlý token zde stále znamená připojení; platnost konkrétního požadavku řeší jiná vrstva.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-86e00c0ae8e79802"></a>
### `_detect_health_connect`

**ID:** `SYMBOL-86e00c0ae8e79802` · **Umístění:** `backend/services/wearable_source_registry.py:270`

```python
_detect_health_connect(db, user_id: int) -> Optional[bool]
```

Vrací None, protože serverová evidence neumí pozitivně doložit propojení Health Connectu.

**Vstupy, výsledek, účinky a meze:** Nečte tabulku ani neodvozuje fakt z historických měření. Někteří čtenáři následně použijí data období, mobilní stav může zůstat unknown.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-b40918a30579e927"></a>
### `_connected_users_oura`

**ID:** `SYMBOL-b40918a30579e927` · **Umístění:** `backend/services/wearable_source_registry.py:288`

```python
_connected_users_oura(db, user_ids: Iterable[int]) -> set[int]
```

Hromadně vrací množinu uživatelů z předaného seznamu, kteří mají řádky Oura tokenů.

**Vstupy, výsledek, účinky a meze:** Jeden DISTINCT dotaz s omezením user_id; prázdný vstup vrací prázdnou množinu bez SQL. Pravidlo nečte záměr watch; platformní dohled dostává fakt, nikoli souhlas s hlídáním.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-16992d160bf9a00a"></a>
### `_connected_users_garmin`

**ID:** `SYMBOL-16992d160bf9a00a` · **Umístění:** `backend/services/wearable_source_registry.py:298`

```python
_connected_users_garmin(db, user_ids: Iterable[int]) -> set[int]
```

Hromadně vrací množinu uživatelů z předaného seznamu, kteří mají řádky neodvolaných device tokenů typu garmin_ciq.

**Vstupy, výsledek, účinky a meze:** Jeden DISTINCT dotaz s omezením user_id; prázdný vstup vrací prázdnou množinu bez SQL. Pravidlo nečte záměr watch; platformní dohled dostává fakt, nikoli souhlas s hlídáním.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-017d1302e4cd6652"></a>
### `_as_utc`

**ID:** `SYMBOL-017d1302e4cd6652` · **Umístění:** `backend/services/wearable_source_registry.py:314`

```python
_as_utc(dt: Optional[datetime]) -> Optional[datetime]
```

Ponechá None, naivnímu datetime přiřadí UTC a již zónové datetime zachová.

**Vstupy, výsledek, účinky a meze:** Navzdory názvu neprovádí převod již zónového času do UTC. Srovnávání aware časů pracuje s jejich okamžiky, výstup však může nést původní offset.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-3e59d6b7d6db4733"></a>
### `_since_oura`

**ID:** `SYMBOL-3e59d6b7d6db4733` · **Umístění:** `backend/services/wearable_source_registry.py:323`

```python
_since_oura(db, user_id: int) -> Optional[datetime]
```

Z vlastních OuraToken.created_at bere nejstarší připojení a normalizuje naivní čas.

**Vstupy, výsledek, účinky a meze:** Stejně jako detekce zde ignoruje aktivitu a expiraci. Prázdná tabulka vrací None; agregátor funkci volá jen při kladném connected.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-1eee587a504f14e3"></a>
### `_since_garmin`

**ID:** `SYMBOL-1eee587a504f14e3` · **Umístění:** `backend/services/wearable_source_registry.py:329`

```python
_since_garmin(db, user_id: int) -> Optional[datetime]
```

Bere nejstarší created_at mezi vlastními neodvolanými Garmin CIQ tokeny.

**Vstupy, výsledek, účinky a meze:** Revokované tokeny a jiné typy zařízení vynechá. Opakované párování tedy může zachovat starší datum, pokud starší token nebyl odvolán.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-d844017d02f8818b"></a>
### `_local_dates`

**ID:** `SYMBOL-d844017d02f8818b` · **Umístění:** `backend/services/wearable_source_registry.py:344`

```python
_local_dates(period_from: datetime, period_to: datetime, tz_name: str) -> tuple[_date, _date]
```

Převede oba okamžiky do požadované zóny a vrátí jejich lokální kalendářní data.

**Vstupy, výsledek, účinky a meze:** Od koncového data zde nic neodečítá; docstring to od R-2 c (3. 11. 2026) výslovně uvádí (dřívější věta o exkluzivní půlnoci neplatila). Denní počty pak zahrnou i tento den; build_report_data_quality odečítá den samostatně.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-192279ca3421d81d"></a>
### `_distinct_dates`

**ID:** `SYMBOL-192279ca3421d81d` · **Umístění:** `backend/services/wearable_source_registry.py:363`

```python
_distinct_dates(db, model, user_id: int, d_from: _date, d_to: _date, *extra) -> int
```

Počítá odlišná data vlastníka v denním modelu v uzavřeném intervalu včetně obou konců. Volitelné extra jsou další podmínky WHERE; HC předává hc_den_ma_hodnotu().

**Vstupy, výsledek, účinky a meze:** Bez extra počet řádkových dat nevyžaduje naplněnou konkrétní metriku ani kvalitu měření; u HC se v současném kódu repozitáře řádek se samými null nepočítá. Nula nebo NULL výsledné agregace se vrací jako 0.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-ae834d52c204eebc"></a>
### `_distinct_local_days`

**ID:** `SYMBOL-ae834d52c204eebc` · **Umístění:** `backend/services/wearable_source_registry.py:374`

```python
_distinct_local_days(db, model, user_id: int, period_from: datetime, period_to: datetime, tz_name: str) -> int
```

Počítá odlišné lokální dny timestampových řádků vlastníka pomocí PostgreSQL timezone a date.

**Vstupy, výsledek, účinky a meze:** Interval timestamp >= from a < to je oproti denním tabulkám na pravém konci otevřený. SQL bylo zkompilováno; PostgreSQL agregace nebyla provedena a testy měly explicitní počty.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-f62f650b9d52a24a"></a>
### `_days_oura`

**ID:** `SYMBOL-f62f650b9d52a24a` · **Umístění:** `backend/services/wearable_source_registry.py:386`

```python
_days_oura(db, user_id, period_from, period_to, tz_name) -> int
```

Dny zdroje skládá jako maximum ze dvou počtů: denní spánek a readiness Oury.

**Vstupy, výsledek, účinky a meze:** Nejde o sjednocení množin dat. Dvě disjunktní sady po jednom dni vrátí jeden den, nikoli dva. Denní složka používá uzavřený konec z _local_dates; timestampová složka používá < period_to.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-ac85bced1c8198ee"></a>
### `_days_garmin`

**ID:** `SYMBOL-ac85bced1c8198ee` · **Umístění:** `backend/services/wearable_source_registry.py:393`

```python
_days_garmin(db, user_id, period_from, period_to, tz_name) -> int
```

Dny zdroje skládá jako maximum ze dvou počtů: lokální dny Garmin realtime a denní Garmin řádky.

**Vstupy, výsledek, účinky a meze:** Nejde o sjednocení množin dat. Dvě disjunktní sady po jednom dni vrátí jeden den, nikoli dva. Denní složka používá uzavřený konec z _local_dates; timestampová složka používá < period_to.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-4f91510ed5fb4697"></a>
### `_days_health_connect`

**ID:** `SYMBOL-4f91510ed5fb4697` · **Umístění:** `backend/services/wearable_source_registry.py:401`

```python
_days_health_connect(db, user_id, period_from, period_to, tz_name) -> int
```

Dny zdroje skládá jako maximum ze dvou počtů: denní HC řádky s aspoň jednou naměřenou hodnotou (N19, současný kód repozitáře; dříve každý řádek) a lokální dny HC tepu.

**Vstupy, výsledek, účinky a meze:** Nejde o sjednocení množin dat. Dvě disjunktní sady po jednom dni vrátí jeden den, nikoli dva. Denní složka používá uzavřený konec z _local_dates; timestampová složka používá < period_to.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-d0fd8f5f220cbc3c"></a>
### `_local_day_bounds`

**ID:** `SYMBOL-d0fd8f5f220cbc3c` · **Umístění:** `backend/services/wearable_source_registry.py:424`

```python
_local_day_bounds(d_from: _date, d_to: _date, tz_name: str) -> tuple[datetime, datetime]
```

Z uzavřeného rozsahu lokálních dat tvoří půlnoc začátku a půlnoc po konci a oba okamžiky převede do UTC.

**Vstupy, výsledek, účinky a meze:** ZoneInfo respektuje změnu letního času; původní tělo v Praze dalo 23 a 25 hodin. Nevaliduje pořadí dat; neplatná zóna vyvolá výjimku.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-8832bb7b02998e4d"></a>
### `_count_per_local_day`

**ID:** `SYMBOL-8832bb7b02998e4d` · **Umístění:** `backend/services/wearable_source_registry.py:433`

```python
_count_per_local_day(db, model, user_id: int, d_from: _date, d_to: _date, tz_name: str) -> dict
```

Seskupí řádky timestampového modelu po lokálním dni a vrátí počet pro každý den.

**Vstupy, výsledek, účinky a meze:** Používá vlastníka a UTC hranice _local_day_bounds. None den přeskočí, datetime změní na date, count převede int(n or 0); jiné typy klíče zachová. Neověřuje kvalitu ani úplnost obsahu řádku.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-4b26ff51fd7b89d6"></a>
### `_presence_per_date`

**ID:** `SYMBOL-4b26ff51fd7b89d6` · **Umístění:** `backend/services/wearable_source_registry.py:455`

```python
_presence_per_date(db, model, user_id: int, d_from: _date, d_to: _date, *extra) -> dict
```

Vrací mapu odlišných vlastních dat s hodnotou 1 v uzavřeném rozsahu denního modelu. Volitelné extra zúží řádky; HC záloha předává hc_den_ma_hodnotu().

**Vstupy, výsledek, účinky a meze:** Jde o záložní objem z přítomnosti řádku, nikoli počet vzorků nebo kompletnost metrik. None datum vynechá, ostatní typ vrátí beze změny.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-9ffea3d6ce384331"></a>
### `_merge_presence`

**ID:** `SYMBOL-9ffea3d6ce384331` · **Umístění:** `backend/services/wearable_source_registry.py:473`

```python
_merge_presence(*maps: Mapping) -> dict
```

Sečte int(n or 0) pro shodné klíče více map přítomnosti.

**Vstupy, výsledek, účinky a meze:** Oura tak při absenci tepových vzorků může získat 2 za den se spánkem i readiness. Nevytváří chybějící data ani neomezuje záporné či neplatné vstupy.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-4eecd0d71e47b0cb"></a>
### `_volume_oura`

**ID:** `SYMBOL-4eecd0d71e47b0cb` · **Umístění:** `backend/services/wearable_source_registry.py:481`

```python
_volume_oura(db, user_id, d_from, d_to, tz_name) -> dict
```

Objem zdroje bere z počtu řádků OuraHeartrate za lokální den, případně z součtu přítomnosti spánku a readiness.

**Vstupy, výsledek, účinky a meze:** Záloha se použije pouze při prázdné mapě vzorků za celé období. Jakýkoli vzorkový den zabrání doplnění ostatních dnů denními řádky. Specifikace nevrací údaj o zvoleném druhu jednotky.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-d72dc2d960e0acbc"></a>
### `_volume_garmin`

**ID:** `SYMBOL-d72dc2d960e0acbc` · **Umístění:** `backend/services/wearable_source_registry.py:491`

```python
_volume_garmin(db, user_id, d_from, d_to, tz_name) -> dict
```

Objem zdroje bere z počtu řádků GarminRealtimeReading za lokální den, případně z přítomnosti GarminDailyData.

**Vstupy, výsledek, účinky a meze:** Záloha se použije pouze při prázdné mapě vzorků za celé období. Jakýkoli vzorkový den zabrání doplnění ostatních dnů denními řádky. Specifikace nevrací údaj o zvoleném druhu jednotky.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-dbbd94d263d3ce1c"></a>
### `_volume_health_connect`

**ID:** `SYMBOL-dbbd94d263d3ce1c` · **Umístění:** `backend/services/wearable_source_registry.py:498`

```python
_volume_health_connect(db, user_id, d_from, d_to, tz_name) -> dict
```

Objem zdroje bere z počtu řádků HealthConnectHRReading za lokální den, případně z přítomnosti HealthConnectDaily s aspoň jednou naměřenou hodnotou (N19, současný kód repozitáře).

**Vstupy, výsledek, účinky a meze:** Záloha se použije pouze při prázdné mapě vzorků za celé období. Jakýkoli vzorkový den zabrání doplnění ostatních dnů denními řádky. Specifikace nevrací údaj o zvoleném druhu jednotky.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-c1a7d3414f838e52"></a>
### `_anchor_oura`

**ID:** `SYMBOL-c1a7d3414f838e52` · **Umístění:** `backend/services/wearable_source_registry.py:510`

```python
_anchor_oura(db, user_id: int) -> tuple[Optional[datetime], Optional[str]]
```

Zvolí maximum vlastního času Oura tepu a konce spánku s druhem data.

**Vstupy, výsledek, účinky a meze:** Teprve při absenci obou použije maximum created_at spánku s druhem inserted. Readiness ani její datum nečte. Budoucí čas zde neomezuje; spotřebitel musí určit stáří.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-1bddef6d980afa24"></a>
### `_anchor_garmin`

**ID:** `SYMBOL-1bddef6d980afa24` · **Umístění:** `backend/services/wearable_source_registry.py:530`

```python
_anchor_garmin(db, user_id: int) -> tuple[Optional[datetime], Optional[str]]
```

Vrací maximum vlastního GarminRealtimeReading.timestamp s druhem data, nebo (None,None).

**Vstupy, výsledek, účinky a meze:** Denní souhrn, aktivita ani surový CIQ vzorek nejsou náhradní kotvou. Účet jen s denními Garmin daty tedy touto funkcí ever nedoloží.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-1b9138af5c4ff500"></a>
### `all_sources`

**ID:** `SYMBOL-1b9138af5c4ff500` · **Umístění:** `backend/services/wearable_source_registry.py:667`

```python
all_sources() -> tuple[WearableSourceSpec, ...]
```

Vrací přímo stabilní tuple REGISTRY v pořadí Oura, Garmin, HC.

**Vstupy, výsledek, účinky a meze:** Nekopíruje jej a neprovádí dotaz. Připojení konkrétního uživatele je jiné API.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-c58fac8fb1f26933"></a>
### `source_keys`

**ID:** `SYMBOL-c58fac8fb1f26933` · **Umístění:** `backend/services/wearable_source_registry.py:672`

```python
source_keys() -> tuple[str, ...]
```

Odvodí tuple klíčů ze současného REGISTRY ve stejném pořadí.

**Vstupy, výsledek, účinky a meze:** Seznam není závislý na účtu ani datech; používá se k validaci a vysvětlení chyb.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-9076b48708ed9b3e"></a>
### `spec_for`

**ID:** `SYMBOL-9076b48708ed9b3e` · **Umístění:** `backend/services/wearable_source_registry.py:676`

```python
spec_for(key: str) -> Optional[WearableSourceSpec]
```

Vyhledá specifikaci podle klíče v mapě _BY_KEY vytvořené při importu.

**Vstupy, výsledek, účinky a meze:** Neznámý hashovatelný klíč vrací None. Mapa je odlišný objekt od REGISTRY; runtime změny registru se automaticky nepromítají.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-45fd6fdd26a4d17f"></a>
### `is_valid_source_key`

**ID:** `SYMBOL-45fd6fdd26a4d17f` · **Umístění:** `backend/services/wearable_source_registry.py:680`

```python
is_valid_source_key(key: str) -> bool
```

Ověří, že hodnota je str a přesně odpovídá klíči _BY_KEY.

**Vstupy, výsledek, účinky a meze:** Netrimuje, nemění velikost písmen ani mobilní aliasy. Neřetězcový vstup vrací False bez lookupu.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-43e7a75c2e7727e4"></a>
### `label_for`

**ID:** `SYMBOL-43e7a75c2e7727e4` · **Umístění:** `backend/services/wearable_source_registry.py:688`

```python
label_for(key: str) -> str
```

Vrací běžný popisek zdroje, pro neznámý klíč samotný klíč.

**Vstupy, výsledek, účinky a meze:** Slouží mimo jiné hodnotě ResolvedPoint.source_label; nejde o lokalizační službu.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-4445479374b31cee"></a>
### `device_label`

**ID:** `SYMBOL-4445479374b31cee` · **Umístění:** `backend/services/wearable_source_registry.py:693`

```python
device_label(key: str) -> str
```

Vrací device_noun s prvním písmenem velkým, případně label nebo klíč.

**Vstupy, výsledek, účinky a meze:** Neznámý klíč se vrací beze změny. Text propojuje exportní dialog s vysvětlením vynechaného zdroje ve zprávě.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-2c29d7310a69be9b"></a>
### `hint_key_for`

**ID:** `SYMBOL-2c29d7310a69be9b` · **Umístění:** `backend/services/wearable_source_registry.py:707`

```python
hint_key_for(spec: WearableSourceSpec) -> str
```

Z neprázdného trimovaného reconnect_hint_key bere klíč textové rady; jinak odvodí key_reconnect.

**Vstupy, výsledek, účinky a meze:** Mobil může přeložit známý klíč a u neznámého použít českou větu. Tento helper nepřekládá text a nerozhoduje, zda se rada má zobrazit.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-612e5ede97de5735"></a>
### `data_models_for`

**ID:** `SYMBOL-612e5ede97de5735` · **Umístění:** `backend/services/wearable_source_registry.py:723`

```python
data_models_for(keys: Iterable[str]) -> tuple
```

Z registrovaných zdrojů složí unikátní tuple modelů měření při zachování pořadí vstupu a modelů.

**Vstupy, výsledek, účinky a meze:** Neznámé klíče ignoruje. Nic nemaže ani neskrývá sám; volající export může seznam použít pro jeden build. Tokeny a párování nejsou v seznamu.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-c22a14aef51914f5"></a>
### `_dny`

**ID:** `SYMBOL-c22a14aef51914f5` · **Umístění:** `backend/services/wearable_source_registry.py:739`

```python
_dny(n: int) -> str
```

Převede počet na int a zvolí české den pro 1, dny pro 2–4 a dní jinak.

**Vstupy, výsledek, účinky a meze:** Používá se ve větě o vynechání. Nevaliduje nezápornost; chybně typovaný počet může vyvolat výjimku.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-b9ddc7c643b891da"></a>
### `excluded_note`

**ID:** `SYMBOL-b9ddc7c643b891da` · **Umístění:** `backend/services/wearable_source_registry.py:749`

```python
excluded_note(sources: Iterable[Mapping[str, Any]]) -> str
```

Z položek s excluded_by_patient is True sestaví českou větu v jednotném nebo množném čísle.

**Vstupy, výsledek, účinky a meze:** Uvádí device_label a původní počet dnů s daty; prázdný výběr vrací prázdný text. Přesná bool podmínka nepovažuje libovolnou truthy hodnotu za vynechání.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-02e03bdc0a3698ef"></a>
### `metrics_for`

**ID:** `SYMBOL-02e03bdc0a3698ef` · **Umístění:** `backend/services/wearable_source_registry.py:772`

```python
metrics_for(key: str) -> tuple[str, ...]
```

Lazy importem obrátí registr priorit: pro zdroj vrátí všechny metriky, které jej obsahují.

**Vstupy, výsledek, účinky a meze:** Pořadí odpovídá metrickému registru. Bez zápisu, dotazu nebo potvrzení, že konkrétní zařízení všechny tyto sloupce skutečně dodává.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-7fffe6e9b92d75b5"></a>
### `SourceOwnership`

**ID:** `SYMBOL-7fffe6e9b92d75b5` · **Umístění:** `backend/services/wearable_source_registry.py:790`

```python
SourceOwnership()
```

Neměnný datový objekt odděluje key/label, trojstav connected, since, uživatelův intent a bool watch.

**Vstupy, výsledek, účinky a meze:** Výchozí intent=None a watch=True zachovávají chování bez uložené volby. Samotná konstrukce watch z intent automaticky nepočítá; běžný agregátor jej předává přes watch_from_intent.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-9697227ac08acb69"></a>
### `watch_from_intent`

**ID:** `SYMBOL-9697227ac08acb69` · **Umístění:** `backend/services/wearable_source_registry.py:827`

```python
watch_from_intent(intent: Optional[str]) -> bool
```

Vrací False právě pro dont_use a pause; pro use, None i neznámou hodnotu True.

**Vstupy, výsledek, účinky a meze:** Neprovádí persistenci, odpojení ani kontrolu faktu connected. Neznámá uložená hodnota sama zdroj neumlčí.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-a2de8e432579e73c"></a>
### `is_watched`

**ID:** `SYMBOL-a2de8e432579e73c` · **Umístění:** `backend/services/wearable_source_registry.py:837`

```python
is_watched(own: Optional['SourceOwnership']) -> bool
```

Chybějící vlastnictví chápe jako hlídané; jinak vypne pouze při own.watch is False.

**Vstupy, výsledek, účinky a meze:** Hodnoty 0, prázdný řetězec nebo None v syntetickém objektu tedy neumlčí zdroj. Jde o přesnou identitu False, nikoli obecnou nepravdivost.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-cdf712277b2e7e3a"></a>
### `is_configured`

**ID:** `SYMBOL-cdf712277b2e7e3a` · **Umístění:** `backend/services/wearable_source_registry.py:876`

```python
is_configured(connected: Optional[bool], ever: bool) -> bool
```

Při connected=None vrací bool(ever), jinak bool(connected).

**Vstupy, výsledek, účinky a meze:** Explicitní odpojení False má přednost před historickými daty. Toto pravidlo se liší od reportového classify_presence, který existující data ponechává.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-4d062faecdcf0847"></a>
### `user_source_intents`

**ID:** `SYMBOL-4d062faecdcf0847` · **Umístění:** `backend/services/wearable_source_registry.py:890`

```python
user_source_intents(db, user_id: int) -> dict[str, str]
```

Jedním dotazem přečte jen existující volby vlastníka do mapy source_key→intent, bez doplnění defaultů.

**Vstupy, výsledek, účinky a meze:** Lazy model a dotaz obalí výjimkou; je-li dostupný begin_nested, použije SAVEPOINT. Při selhání loguje a vrací {}, tedy nevyjádřil se. Null klíč či hodnotu vynechá, ostatní převede na str bez validace seznamů.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-0297ac03501884dd"></a>
### `set_source_intent`

**ID:** `SYMBOL-0297ac03501884dd` · **Umístění:** `backend/services/wearable_source_registry.py:935`

```python
set_source_intent(db, user_id: int, source_key: str, intent: str, set_by: str) -> None
```

Validuje přesný klíč zdroje, intent a set_by a sestaví PostgreSQL UPSERT podle user_id/source_key.

**Vstupy, výsledek, účinky a meze:** Při konfliktu mění intent,set_by,updated_at=now(), created_at zachová. Provede execute, nikoli commit. Chyby DB propouští, neplatný vstup ValueError před SQL. PG příkaz byl kompilován, ne spuštěn proti skutečné DB.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-12d9b7a44e3cec24"></a>
### `user_wearable_sources`

**ID:** `SYMBOL-12d9b7a44e3cec24` · **Umístění:** `backend/services/wearable_source_registry.py:983`

```python
user_wearable_sources(db, user_id: int) -> dict[str, SourceOwnership]
```

Načte mapu záměrů a pro každý registrovaný zdroj vytvoří SourceOwnership s odděleným faktem a volbou hlídání.

**Vstupy, výsledek, účinky a meze:** Chyba detekce vede na connected=None; chyba since zachová připojení a since=None. Od se čte pouze při kladném faktu. Kromě čtení záměrů nemá vlastní SAVEPOINT okolo každé detekce.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-7fd330d6ae8a217a"></a>
### `platform_connected_users`

**ID:** `SYMBOL-7fd330d6ae8a217a` · **Umístění:** `backend/services/wearable_source_registry.py:1019`

```python
platform_connected_users(db, user_ids: Iterable[int], *, isolate: Optional[Callable[[], Any]]=None) -> dict[str, Optional[set[int]]]
```

Pro platformní dohled vrací per zdroj množinu vlastníků z předaných ID nebo None při nejistotě.

**Vstupy, výsledek, účinky a meze:** ID převádí int před smyčkou; neplatné ID proto není v per-source catch. Volitelný isolate obaluje každý zdroj, zachycení je až vně kontextu. Výjimka jednoho zdroje se loguje a nezastaví řídicí smyčku; bez isolate není zajištěná obnova PG transakce.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-74b8f33706494a05"></a>
### `_platform_connected_one`

**ID:** `SYMBOL-74b8f33706494a05` · **Umístění:** `backend/services/wearable_source_registry.py:1065`

```python
_platform_connected_one(spec: WearableSourceSpec, db, ids: list[int]) -> Optional[set[int]]
```

Upřednostní hromadnou connected_users; jinak prochází individuální detekce.

**Vstupy, výsledek, účinky a meze:** V záložní větvi prázdná ID nebo jakýkoli verdikt None vrací None pro celý zdroj; true sbírá do množiny. Rychlé současné detektory s prázdnými ID vracejí prázdnou množinu.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-382b713e47f743e9"></a>
### `classify_presence`

**ID:** `SYMBOL-382b713e47f743e9` · **Umístění:** `backend/services/wearable_source_registry.py:1084`

```python
classify_presence(connected: Optional[bool], data_days: int) -> str
```

Pro data_days>0 vrací used, jinak při connected is True connected_no_data, ve zbývajících případech not_used.

**Vstupy, výsledek, účinky a meze:** Nezohledňuje intent ani exclusion sám. Historická data odpojeného zdroje jsou used. Connected_no_data je popis kombinace, nikoli důkaz konkrétní poruchy.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-9970e62c5b95ae46"></a>
### `build_overview`

**ID:** `SYMBOL-9970e62c5b95ae46` · **Umístění:** `backend/services/wearable_source_registry.py:1104`

```python
build_overview(ownership: Mapping[str, SourceOwnership], data_days: Mapping[str, int], excluded: Optional[Mapping[str, int]]=None) -> dict
```

Z ownership, dnů a volitelného jednorázového excluded skládá reportový přehled všech zdrojů a souhrnné seznamy.

**Vstupy, výsledek, účinky a meze:** Pauza bez dat umlčí stav; pauza s daty je used. Exclusion vynutí not_used, ponechá předaný počet dnů a skutečné connected, označí excluded_by_patient a bez rady. Vrací i metriky, absent_items, any_wearable, summary a větu o vynechání.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-b1ad66816fb65e32"></a>
### `summary_sentence`

**ID:** `SYMBOL-b1ad66816fb65e32` · **Umístění:** `backend/services/wearable_source_registry.py:1196`

```python
summary_sentence(sources: Iterable[Mapping[str, Any]]) -> str
```

Sestaví český souhrn používaných zdrojů a počtu dnů, připojených zdrojů bez dat a případného vynechání.

**Vstupy, výsledek, účinky a meze:** Pokud seznam used chybí, začíná větou že pacient žádnou nositelnou elektroniku nepoužívá, i při connected_no_data nebo jednorázovém vynechání. K interpretaci je nutné číst konkrétní stavy a navazující věty.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-4cfacc07c81eb903"></a>
### `build_report_overview`

**ID:** `SYMBOL-4cfacc07c81eb903` · **Umístění:** `backend/services/wearable_source_registry.py:1222`

```python
build_report_overview(db, user_id: int, period_from: datetime, period_to: datetime, tz_name: str='Europe/Prague', excluded: Optional[Mapping[str, int]]=None) -> dict
```

Načte vlastnictví a počet datových dnů každého zdroje, potom použije čistý build_overview.

**Vstupy, výsledek, účinky a meze:** Chybu jednoho počtu loguje a nahradí nulou, což může vytvořit connected_no_data i při poruše dotazu. Zde se nemažou ani neskrývají tabulky; excluded předává volající s původními počty.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-b4cbe10f9742a8a6"></a>
### `states_by_key`

**ID:** `SYMBOL-b4cbe10f9742a8a6` · **Umístění:** `backend/services/wearable_source_registry.py:1247`

```python
states_by_key(overview: Optional[Mapping[str, Any]]) -> dict[str, str]
```

Z přehledu vytvoří mapu key→state; pro chybějící nebo prázdný přehled vrací {}.

**Vstupy, výsledek, účinky a meze:** Při duplicitním klíči rozhodne poslední položka. Nevaliduje úplnost ani hodnoty stavů, poškozená položka může vyvolat KeyError.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-e13f14e29a088804"></a>
### `metric_has_source`

**ID:** `SYMBOL-e13f14e29a088804` · **Umístění:** `backend/services/wearable_source_registry.py:1254`

```python
metric_has_source(metric: str, overview: Optional[Mapping[str, Any]]) -> Optional[bool]
```

Podle výchozích možností metrického resolveru zjišťuje, zda je některý zdroj v used nebo connected_no_data.

**Vstupy, výsledek, účinky a meze:** Bez přehledu vrací None pro kompatibilitu, při přehledu bez vhodného zdroje False. Nepotvrzuje nenulovou hodnotu metriky; i připojený zdroj bez dat vrací True.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-03bba0c3500dd10f"></a>
### `row_availability`

**ID:** `SYMBOL-03bba0c3500dd10f` · **Umístění:** `backend/services/wearable_source_registry.py:1272`

```python
row_availability(days: int, source_names: Iterable[str], overview: Optional[Mapping[str, Any]]) -> Optional[bool]
```

Kladný počet dnů znamená True; bez dat a s používaným či připojeným relevantním zdrojem False; bez zdroje None.

**Vstupy, výsledek, účinky a meze:** Bez přehledu se zachová False pro chybějící data. Kladné days vítězí i nad exclusion; volající musí dodat počet odpovídající skutečně zahrnutým datům.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-4efe16ab1d5e1565"></a>
### `absence_for`

**ID:** `SYMBOL-4efe16ab1d5e1565` · **Umístění:** `backend/services/wearable_source_registry.py:1305`

```python
absence_for(source_keys: Iterable[str], overview: Optional[Mapping[str, Any]]) -> Optional[dict]
```

Vrací důvod prázdné reportové sekce s textem, zařízeními a případnou radou.

**Vstupy, výsledek, účinky a meze:** Bez přehledu/řádků nebo při kterémkoli used vrací None. Jinak precedence no_data před excluded_by_patient před not_collected; rada je jen u no_data. Vynechání jednoho zdroje tedy nemusí skrýt sekci s daty jiného.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-2310ff53345a69ac"></a>
### `data_quality_from_volumes`

**ID:** `SYMBOL-2310ff53345a69ac` · **Umístění:** `backend/services/wearable_source_registry.py:1377`

```python
data_quality_from_volumes(volumes: Mapping[_date, int], d_from: _date, d_to: _date) -> dict
```

Pro uzavřený rozsah dat doplní chybějící objem nulou, najde nejlepší den a spočítá denní procenta a jejich průměr.

**Vstupy, výsledek, účinky a meze:** Objem převádí int, body mimo rozsah ignoruje, každý den zaokrouhlí na 1 desetinné místo a pak průměr znovu. Prázdný rozsah→None; best<=0→0. Záporné vstupy při kladném maximu neomezuje a mohou dát záporná procenta.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-60066c4848e2d5d3"></a>
### `data_quality_from_volumes.lambda#1`

**ID:** `SYMBOL-60066c4848e2d5d3` · **Umístění:** `backend/services/wearable_source_registry.py:1385`

```python
lambda d
```

Callback pro max vrací objem konkrétního dne z již normalizované mapy.

**Vstupy, výsledek, účinky a meze:** Při shodném nejvyšším objemu rozhoduje první datum chronologického seznamu. Den se vybírá podle objemu, nikoli podle stáří nebo počtu validních metrik.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-db5357ce902d0bdd"></a>
### `build_data_quality`

**ID:** `SYMBOL-db5357ce902d0bdd` · **Umístění:** `backend/services/wearable_source_registry.py:1403`

```python
build_data_quality(overview: Mapping[str, Any], per_source: Mapping[str, Mapping[str, Any]]) -> dict
```

Vyřadí not_used zdroje a z ostatních složí prostý průměr procent, detail nejlepšího dne a vysvětlení individuálního 100%.

**Vstupy, výsledek, účinky a meze:** Connected_no_data nebo chybějící procento dá 0. Žádný zahrnutý zdroj→overall=None. Jednotka se bere staticky ze spec, i pokud objem vznikl denním fallbackem; žádné přepočítání na dobu nošení zde neprobíhá.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

<a id="symbol-0dbd0a87bcd30988"></a>
### `build_report_data_quality`

**ID:** `SYMBOL-0dbd0a87bcd30988` · **Umístění:** `backend/services/wearable_source_registry.py:1448`

```python
build_report_data_quality(db, user_id: int, period_from: datetime, period_to: datetime, overview: Mapping[str, Any], tz_name: str='Europe/Prague') -> dict
```

Převede interval na lokální data a od konce odečte jeden den; pro zahrnuté zdroje načte objemy a vytvoří individuální kvalitu.

**Vstupy, výsledek, účinky a meze:** Chybu daily_volume loguje a nahradí prázdnou mapou, která vede na 0 procent. Neznámý zdroj nebo chybějící volume se přeskočí a build_data_quality použije 0. Počítací chyba mimo try může dále propagovat.

**Souvislosti:** [Technický výklad](../../technika/registr-wearables.md) odděluje fakt, záměr, data období a jednorázové vynechání. [Výpočtová karta](../../medicina/kvalita-dat-wearables.md) obsahuje aritmetiku, jednotky a meze procent. Žádné skutečné účty, připojení, data zařízení nebo render reportu nebyly použity.

