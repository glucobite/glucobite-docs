# Reference serverové kontroly po jídle a proaktivních záznamů

[Reference](../README.md) · [Výklad upozornění](../../technika/alerty-server.md) · [API](../../api/operace/post_meal_alerts.md)

Vlastník: serverové notifikace. Šestnáct karet tří úplně přečtených modulů. Celek má 91 izolovaných kontrol původních těl včetně skutečného paměťového SQL a FastAPI API. Výpočet proaktivních signálů, přihlášení, zámky a telefon nebyly touto sadou spuštěny. Platnost vymezuje [evidence vydání](../../zmeny/vydani.md).

## Modul `backend/tasks/post_meal_monitor.py`

<a id="symbol-e4392be33e03e4dc"></a>
### `_classify`

**ID:** `SYMBOL-e4392be33e03e4dc` · **Umístění:** `backend/tasks/post_meal_monitor.py:66`

```python
_classify(cgm: float, high_threshold: float) -> Optional[str]
```

Zařadí jednu glykémii do high, hypo, low nebo bez alertu.

**Vstupy, výsledek, účinky a meze:** CGM a high_threshold v mmol/L. Pořadí je >high, pak <3,9, pak <4,5. Rovnost high není high,3,9 je low a4,5 běžně None. Helper nevaliduje konečnost ani vzájemné pořadí prahů. Neplatný příliš nízký high může překrýt hypo; to popisuje odolnost helperu, nikoli běžně dostupné nastavení UI. Klasifikace probíhá před zaokrouhlením uložené hodnoty.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-9cfc9f1711b20367"></a>
### `_get_high_threshold`

**ID:** `SYMBOL-9cfc9f1711b20367` · **Umístění:** `backend/tasks/post_meal_monitor.py:77`

```python
_get_high_threshold(db: AsyncSession, user_id: int) -> float
```

Přečte osobní práh kontroly po jídle a případně vrátí 10 mmol/L.

**Vstupy, výsledek, účinky a meze:** UserProfile podle user_id, scalar_one_or_none. Chybějící/null nebo TypeError/ValueError při float používá 10. Již číselné 0 ani nekonečno helper samostatně neodmítne. Dotaz a víceřádková chyba se nechytají; validaci profilu musí zajišťovat jiné vrstvy.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-25ecdadcc35693fb"></a>
### `_get_latest_cgm`

**ID:** `SYMBOL-25ecdadcc35693fb` · **Umístění:** `backend/tasks/post_meal_monitor.py:96`

```python
_get_latest_cgm(db: AsyncSession, user_id: int) -> Optional[tuple[float, datetime]]
```

Najde nejnovější řádek glykémie daného účtu.

**Vstupy, výsledek, účinky a meze:** Řadí timestamp sestupně a limit 1. Smazané řádky vylučuje (`is_deleted` false, RUN8 R1, 5. 11. 2026). Nemá filtr source, is_calibration, quality_flag, priority senzoru ani horní časovou hranici. Vrátí float(value),timestamp nebo None. Při shodném čase není druhý pořadový klíč. Samotný název CGM proto nedokládá výběr klinicky použitelného senzoru.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-f1ced3dd47c83d79"></a>
### `_evaluate_user`

**ID:** `SYMBOL-f1ced3dd47c83d79` · **Umístění:** `backend/tasks/post_meal_monitor.py:114`

```python
_evaluate_user(user_id: int) -> int
```

Jednorázově vyhodnotí dosud nezkontrolovaná jídla stará 90 až 150 minut.

**Vstupy, výsledek, účinky a meze:** Vlastník, deleted_at=None a post_meal_notified=False; obě časové hranice včetně. Bez glykémie nebo při jejím stáří>20min nechá flagy beze změny. Budoucí čas touto podmínkou projde. Jedna nejnovější hodnota a jeden práh pro všechna vybraná jídla. Nastaví notified=True i pro normální hodnotu s levelNone; CGM uloží round(value,2). Jeden commit po všech jídlech, počet změněných řádků vrátí až poté. Chyba se šíří; nejde o potvrzení mobilního zobrazení.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-684b73384f947f05"></a>
### `check_all_users_post_meal`

**ID:** `SYMBOL-684b73384f947f05` · **Umístění:** `backend/tasks/post_meal_monitor.py:183`

```python
check_all_users_post_meal() -> int
```

Vybere aktivní účty a sečte počty kontrolovaných jídel.

**Vstupy, výsledek, účinky a meze:** Chybu jednotlivé uživatelské obálky zachytí a pokračuje, nevyvolá souhrnnou chybu. Normální nulový návrat tak nerozlišuje bez práce od zachycených selhání. Počet označuje jídla, nikoli osoby či doručená oznámení. Chyba samotného SQL výběru propadne do smyčky.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-b6594888a381eea3"></a>
### `schedule_post_meal_monitor`

**ID:** `SYMBOL-b6594888a381eea3` · **Umístění:** `backend/tasks/post_meal_monitor.py:208`

```python
schedule_post_meal_monitor() -> None
```

Opakuje dávku kontrol po jídle s15minutovým čekáním.

**Vstupy, výsledek, účinky a meze:** První tick ihned, další po práci+900s. Záznam tick, scheduler lock, při obsazení success0; jinak výsledek dávky. Uniklá Exception se eviduje error, pak se čeká. Zachycené chyby účtů mohou zůstat v success. CancelledError se nepohltí; ukládání flagu neslouží jako pacientský push.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

## Modul `backend/tasks/proactive_alerts_monitor.py`

<a id="symbol-e3446a3e18245118"></a>
### `_already_logged`

**ID:** `SYMBOL-e3446a3e18245118` · **Umístění:** `backend/tasks/proactive_alerts_monitor.py:57`

```python
_already_logged(db, user_id: int, ntype: str, since: datetime) -> bool
```

Ověří, zda je od dané kotvy uložen stejný typ upozornění pro tento účet.

**Vstupy, výsledek, účinky a meze:** User_id, přesný ntype a fired_at>=since včetně rovnosti, limit 1. Nemá horní hranici, proto budoucí záznam může také potlačit nové upozornění. Vrací bool podle přítomnosti řádku. Dotaz a následný INSERT nejsou jednou atomickou deduplikační operací.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-eded32a046eef859"></a>
### `_log_alert`

**ID:** `SYMBOL-eded32a046eef859` · **Umístění:** `backend/tasks/proactive_alerts_monitor.py:71`

```python
_log_alert(db, user_id: int, ntype: str, message: str, extra: dict) -> None
```

Zapíše jedno proaktivní upozornění do notification_log a ihned jej commitne.

**Vstupy, výsledek, účinky a meze:** Type se omezí na 40 znaků, fired_at je nyníUTC. Extra je nešifrovaný objekt {message,...extra}; předané extra může přepsat message. Title/body se tímto konstruk­torem nevyplňují. Kommituje každé upozornění zvlášť; pozdější chyba dalšího jej nevrací. Logger vypisuje původní typ, který se může lišit od oříznutého. Nemá síťové doručení telefonu.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-68961b90294bec91"></a>
### `_evaluate_user`

**ID:** `SYMBOL-68961b90294bec91` · **Umístění:** `backend/tasks/proactive_alerts_monitor.py:88`

```python
_evaluate_user(user_id: int) -> int
```

Spočítá proaktivní signály a v jejich časových oknech zapíše tři podporované typy.

**Vstupy, výsledek, účinky a meze:** Pásmo uživatele dodá resolver, signály služba. Night: elevated a místní hodina 20–23 včetně, dedup od místních 18:00. Exercise: detected a hodina>=17, dedup od místní půlnoci. Weekly: flag bez hodinové brány, dedup od nyníUTC−7dní. Pořadí night→exercise→weekly, každý zápis vlastní commit. Vrací počet nově zapsaných, při chybě se může šířit výjimka po již provedeném prvním zápisu. Nepočítá odborné signály sám a nezmění dávku.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-4d5ea50047e96e3c"></a>
### `check_all_users`

**ID:** `SYMBOL-4d5ea50047e96e3c` · **Umístění:** `backend/tasks/proactive_alerts_monitor.py:149`

```python
check_all_users() -> int
```

Projde aktivní účty a po dokončení skupiny oznámí případná uživatelská selhání.

**Vstupy, výsledek, účinky a meze:** Na každého vlastní _evaluate_user, ostatní účty pokračují po chybě. Sčítá nové alerty pouze z normálně vrácených obálek; již commitnuté části neúspěšné obálky mohou v součtu chybět. Při nejméně jednom neúspěšném účtu nakonec vyvolá ProactiveTickError. Výběr je aktivní účty, nikoli všechny řádky users navzdory starému docstringu.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-819283b206b97e4d"></a>
### `ProactiveTickError`

**ID:** `SYMBOL-819283b206b97e4d` · **Umístění:** `backend/tasks/proactive_alerts_monitor.py:185`

```python
ProactiveTickError(RuntimeError)
```

Označuje dokončenou skupinu, v níž některý účet selhal.

**Vstupy, výsledek, účinky a meze:** RuntimeError bez dalších metod. Vzniká až po pokusu ostatních účtů a obsahuje počty osob, ne jejich ID. Scheduler ji zaznamená jako chybu; již uložené notifikace nevrací.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-d08963109620433a"></a>
### `schedule_proactive_alerts_monitor`

**ID:** `SYMBOL-d08963109620433a` · **Umístění:** `backend/tasks/proactive_alerts_monitor.py:189`

```python
schedule_proactive_alerts_monitor() -> None
```

Opakuje výpočet a zápis proaktivních upozornění s hodinovým čekáním.

**Vstupy, výsledek, účinky a meze:** Interval 3600s po práci; první průchod ihned. Scheduler zámek chrání jen průchod. Obsazený zámek je success0, souhrnná ProactiveTickError je record_error. Mezi pokusy přerušitelné čekání, žádný okamžitý retry. Do přímého doručení mobilu se nezapojuje.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

## Modul `backend/routers/post_meal_alerts.py`

<a id="symbol-a50e7525fcd30a22"></a>
### `PostMealAlert`

**ID:** `SYMBOL-a50e7525fcd30a22` · **Umístění:** `backend/routers/post_meal_alerts.py:28`

```python
PostMealAlert(BaseModel)
```

Předá mobilu uložený výsledek kontroly jídla a součet připojených rychlých dávek.

**Vstupy, výsledek, účinky a meze:** Meal_event_id vlastní události, jméno ze snapshotu, meal_timestamp s pásmem, alert_level běžný string, cgm_at_check v mmol/L, linked_dose_total_u v U nebo null a count řádků. Schéma neobsahuje čas samotné kontroly. Level není enum, dávkové součty nejsou návrhem nové dávky.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-b17c5cc2e35ee86f"></a>
### `get_pending`

**ID:** `SYMBOL-b17c5cc2e35ee86f` · **Umístění:** `backend/routers/post_meal_alerts.py:49`

```python
get_pending(limit: int=Query(default=20, ge=1, le=100), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> list[PostMealAlert]
```

Vrátí nejnovější dosud nevyřízené uložené alerty aktuálního účtu.

**Vstupy, výsledek, účinky a meze:** Limit 1–100, default 20; vlastní nesmazaná jídla s notified=True a level!=None, řazení timestamp desc. Bez omezení stáří a bez kurzoru. Ve druhém dotazu rychlé vlastní dávky mimo is_deleted a s is_prime přesněFalse; sčítá amount, round(...,1). Bez dávek totalNone,count 0. Chybějící cgm_at_check se mění na 0.0. GET nemění stav a neověřuje schopnost telefonu zobrazit oznámení.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-2bb26f6078c40acd"></a>
### `mark_seen`

**ID:** `SYMBOL-2bb26f6078c40acd` · **Umístění:** `backend/routers/post_meal_alerts.py:120`

```python
mark_seen(meal_event_id: int, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> None
```

Vymaže level konkrétní vlastní události a commitne změnu.

**Vstupy, výsledek, účinky a meze:** Číselné meal_event_id a vlastník z autentizace. Cizí nebo neexistující vrátí 404 meal_event_not_found; opakované volání vlastní vrací 204. Nevyžaduje deleted_at=None ani předchozí notifiedTrue. Ponechá původní notified, CGM i ostatní pole. Běžný dříve zkontrolovaný řádek se tím znovu nezařadí do monitoru. ACK není důkaz slyšitelnosti ani pacientského potvrzení.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

<a id="symbol-08b34cd156735a65"></a>
### `debug_status`

**ID:** `SYMBOL-08b34cd156735a65` · **Umístění:** `backend/routers/post_meal_alerts.py:149`

```python
debug_status(hours: int=Query(default=12, ge=1, le=72), db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> list[dict]
```

Vrátí nejvýše 50 vlastních nesmazaných jídel s raw kontrolními poli.

**Vstupy, výsledek, účinky a meze:** Hours1–72, default 12; timestamp>=nyníUTC−hours, bez horního omezení budoucích časů. Řadí timestamp desc a vrací všechny stavy notified/level v okně. Nemá stránkování. Handler má běžné přihlášení, nikoli zvláštní admin roli jen kvůli slovu Debug. ISO čas je čas jídla, nikoli přesný čas vyhodnocení.

**Souvislosti:** [Technická kapitola](../../technika/alerty-server.md) vysvětluje volající monitory, databázový stav, mobilní předání a časová okna. [API operace](../../api/operace/post_meal_alerts.md) rozlišují pending, seen a diagnostický status. Místní poplachy popisuje [alarmová karta](../../medicina/alarmy.md).

