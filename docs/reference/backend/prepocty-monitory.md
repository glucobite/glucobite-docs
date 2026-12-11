# Reference přepočtů, sledování rizika a výsledků jídel

[Reference](../README.md) · [Výklad úloh](../../technika/prepocty-monitory.md) · [Zdraví serveru](../../provoz/zdravi-serveru.md)

Vlastník: serverové analytické úlohy. Deset karet tří úplně přečtených modulů; 69 izolovaných kontrol původních těl. Výpočetní služby, zámky a čekání byly nahrazeny, aktivní SQL výběr běžel skutečně v paměti. [Evidence vydání](../../zmeny/vydani.md) vymezuje snímek.

## Modul `backend/tasks/recalc_monitor.py`

<a id="symbol-488c1ded74826554"></a>
### `RecalcTickError`

**ID:** `SYMBOL-488c1ded74826554` · **Umístění:** `backend/tasks/recalc_monitor.py:59`

```python
RecalcTickError(RuntimeError)
```

Označuje dokončený průchod skupinou, v němž nejméně jednomu účtu selhala část přepočtu.

**Vstupy, výsledek, účinky a meze:** Podtřída RuntimeError bez vlastních metod. Vytváří ji recalc_all_users až po pokusu všech vybraných účtů, aby scheduler nahlásil chybu. Počet ve zprávě je počet neúspěšných účtů, ne součet selhaných dílčích služeb.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

<a id="symbol-c79902a9f7f68f16"></a>
### `_recalc_user`

**ID:** `SYMBOL-c79902a9f7f68f16` · **Umístění:** `backend/tasks/recalc_monitor.py:63`

```python
_recalc_user(user_id: int) -> int
```

Postupně zkusí obnovit historii jídel, odhady ISF a poslední IOB jednoho účtu.

**Vstupy, výsledek, účinky a meze:** User_id je vlastník všech tří kroků. Jídla a ISF mají vlastní sessions, vlastní per-user zámky a catch. Jejich obsazení práci přeskočí bez zvýšení failed. IOB deleguje reconcile_iob_recent; přesný status error nebo výjimka zvýší failed, queued se zde nepočítá jako chyba. Vrací počet selhaných částí, obvykle 0–3. Při nule nastaví _last_run i při přeskočených zámcích a queued IOB, takže neprokazuje nový obsah všech tabulek. Importy prvních služeb jsou před try.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

<a id="symbol-d5dc89961c6fda73"></a>
### `recalc_all_users`

**ID:** `SYMBOL-d5dc89961c6fda73` · **Umístění:** `backend/tasks/recalc_monitor.py:140`

```python
recalc_all_users() -> int
```

Vybere aktivní účty, přepočte je postupně a po dokončení celé skupiny vyhodnotí chyby.

**Vstupy, výsledek, účinky a meze:** SQL User.is_active=True. Neúspěšný návrat z _recalc_user nebo uniklá Exception zvýší počet neúspěšných účtů, ale neukončí další účty. Při jakémkoli selhání vyvolá RecalcTickError až po souhrnném logu. Jinak vrací počet bezchybně vyřízených obálek. Není společnou transakcí všech přepočtů ani potvrzením dokončení queued IOB.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

<a id="symbol-f9dc965e6729fa6c"></a>
### `schedule_recalc_monitor`

**ID:** `SYMBOL-f9dc965e6729fa6c` · **Umístění:** `backend/tasks/recalc_monitor.py:180`

```python
schedule_recalc_monitor() -> None
```

Spouští dávku přepočtů s dvanáctihodinovým čekáním po každém průchodu.

**Vstupy, výsledek, účinky a meze:** CHECK_INTERVAL_SEC43200, první tick bez počátečního čekání. Scheduler zámek je nezávislý na per-user zámcích. Obsazení hlavního zámku zaznamená success0. RecalcTickError projde do record_error a pak následuje běžné čekání; příští interval není okamžitý retry. Signál ukončení brání dalšímu tiku a CancelledError se šíří.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

## Modul `backend/tasks/risk_monitor.py`

<a id="symbol-834b18d28b3623f7"></a>
### `check_all_users_risk`

**ID:** `SYMBOL-834b18d28b3623f7` · **Umístění:** `backend/tasks/risk_monitor.py:58`

```python
check_all_users_risk() -> int
```

Vybere aktivní účty a postupně zkusí zkontrolovat jejich rizikové skóre.

**Vstupy, výsledek, účinky a meze:** Vrací počet vybraných účtů, také když jsou v cooldownu nebo _check_user vyvolal zachycenou chybu. Každý účet má samostatný catch, takže ostatní pokračují. Chyba SQL výběru se šíří. Zápis risk.alert není pacientská push zpráva ani záznam do notification_log.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

<a id="symbol-eeee1010dbe6914c"></a>
### `_check_user`

**ID:** `SYMBOL-eeee1010dbe6914c` · **Umístění:** `backend/tasks/risk_monitor.py:82`

```python
_check_user(user_id: int)
```

Při uplynulém cooldownu vypočte rizikové skóre a případně vytvoří varovný log.

**Vstupy, výsledek, účinky a meze:** User_id; čas nyníUTC. Pokud od _last_alerts uplynulo méně než 30min, vrátí se před DB i výpočtem. Jinak volá routers.statistics.calculate_risk_score v nové session. Pro score<70 skončí; při 70 a výše loguje risk.alert se score/factors a nastaví čas. Nízký výsledek se do cooldownu nezapisuje. Paměť se po restartu ztrácí, výpočetní chyby propadají do dávky. Není zde síťové odeslání, pacientský push ani commit.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

<a id="symbol-59616bb9ed282ee3"></a>
### `schedule_risk_monitor`

**ID:** `SYMBOL-59616bb9ed282ee3` · **Umístění:** `backend/tasks/risk_monitor.py:107`

```python
schedule_risk_monitor()
```

Provádí pětiminutové serverové pokusy o kontrolu rizika.

**Vstupy, výsledek, účinky a meze:** Čekání 300s se přičítá k době práce. Obvyklá kostra tick → zámek → dávka → success/error → přerušitelné čekání. Obsazený zámek je success0, zachycené chyby účtů mohou dát success s kladným počtem. Registry a cooldown mají procesní paměť, zámek PostgreSQL samostatnou životnost.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

## Modul `backend/tasks/outcome_monitor.py`

<a id="symbol-cbe0573439361939"></a>
### `check_all_users_outcomes`

**ID:** `SYMBOL-cbe0573439361939` · **Umístění:** `backend/tasks/outcome_monitor.py:37`

```python
check_all_users_outcomes() -> int
```

Vybere aktivní účty a sečte počty vyhodnocených jídelních protokolů.

**Vstupy, výsledek, účinky a meze:** Výběr používá User.is_active=True. Každou uniklou chybu uživatelské obálky zachytí a pokračuje. Součet je počet výsledků, nikoli počet osob. Nulu nelze odlišit od žádné čekající práce, od všech zachycených chyb nebo dalších omezení služby pouze z tohoto čítače. Souhrnný info log píše jen pro kladný součet.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

<a id="symbol-549436cdf3183610"></a>
### `_evaluate_user`

**ID:** `SYMBOL-549436cdf3183610` · **Umístění:** `backend/tasks/outcome_monitor.py:65`

```python
_evaluate_user(user_id: int) -> int
```

Předá jedné session vyhodnocení dosud čekajících výsledků jídel daného účtu.

**Vstupy, výsledek, účinky a meze:** Volá meal_protocol_service.evaluate_pending_outcomes. Při normálním návratu uloží _last_run i pro count 0 a vrátí count. Při Exception ze služby loguje chybu a vrátí 0 bez aktualizace času. Import a vstup do session jsou před vnitřním try; jejich chyby řeší vyšší dávka. Sám necommituje. Výběr protokolů, výpočty a zápisy jsou odpovědností služby.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

<a id="symbol-212b77a98a7c7d33"></a>
### `schedule_outcome_monitor`

**ID:** `SYMBOL-212b77a98a7c7d33` · **Umístění:** `backend/tasks/outcome_monitor.py:82`

```python
schedule_outcome_monitor()
```

Opakuje vyhodnocení výsledků jídel s hodinovým čekáním po každé dávce.

**Vstupy, výsledek, účinky a meze:** Interval 3600s, první pokus ihned. Obsazený zámek i dávka se samými zachycenými uživatelskými chybami mohou skončit success0. Jen uniklá chyba celé dávky vyvolá record_error. Neposkytuje klinické rozhodnutí ani oznámení; je to plánování serverových výpočtů.

**Souvislosti:** [Technická kapitola](../../technika/prepocty-monitory.md) porovnává význam výsledků a chyb. [Invalidace](invalidace.md) popisuje předání IOB do fronty, [protokoly jídel](protokoly-jidel.md) vlastní vyhodnocení. Ověření plánovače není novou validací těchto odborných algoritmů.

