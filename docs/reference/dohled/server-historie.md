# Serverové historie, agregáty a pacientská obálka

[Reference](../README.md) · [Výklad historií](../../technika/dohled-server-historie.md) · [Shadow metriky](server-shadow-metriky.md)

Vlastník: vývoj backendu a dohledu. Třináct symbolů a63 kontrol původních funkcí se syntetickými dotazy. Časové hranice a meze rekonstrukce nejsou nahrazeny grafickým vzhledem. Čtrnáctá karta `get_history_ingest.lambda#6` (řada Syai) je doplněná 13. 11. 2026 statickým čtením zdroje a kontroly ji nezahrnují. [Platnost](../../zmeny/vydani.md).

## Modul `backend/services/admin_dashboard_service.py`

<a id="symbol-aea129bc816a8ef8"></a>
### `get_history_model_a_shadow`

**ID:** `SYMBOL-aea129bc816a8ef8` · **Umístění:** `backend/services/admin_dashboard_service.py:1891`

```python
get_history_model_a_shadow(db: AsyncSession, window: str, bucket: str='day') -> dict
```

Zrekonstruuje denní metriky jediného stínového uživatele z uložených pokusů.

**Vstupy, výsledek, účinky a meze:** Okno7/30/60/90d a bucket přesně day; jinak unknown bez dotazu. SQL pro UID z MODEL_SHADOW_USER_ID přes shadow_user_id() a decision_at>=since; None zůstává NULL filtrem, nikoli časným ukončením bez SQL; LIMIT100000 bez ORDER BY a horní časové meze. SQL/import chyby→unknown. Potom None datum vynechá, naivní datum považuje za UTC a jiné převede do UTC; seskupí podle dne. Seřadí dny vzestupně, vezme nejvýše 180 a použije _shadow_metrics. As_of bodu je začátek UTC dne. Dny bez řádku nedoplňuje. Prázdná řada má obálku ok/fresh. Chyby zpracování po dotazu nejsou v původním try. Bez savepointu nebo změny dat; volá příslušný history router.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-1d5e03cccabf7661"></a>
### `get_history_ingest`

**ID:** `SYMBOL-1d5e03cccabf7661` · **Umístění:** `backend/services/admin_dashboard_service.py:1944`

```python
get_history_ingest(db: AsyncSession, window: str) -> dict
```

Vytvoří šest denních řad počtů a posledních časů přítoku.

**Vstupy, výsledek, účinky a meze:** Okna 7/30/60/90d, nepodporované→unknown. Registry dexcom/libre/garmin/oura/health_connect a syai (SYAI-1, zdroje `_CGM_SYAI_SOURCES` = `syai_app`), každý callback s vlastním Python try, ale bez _probe. Úspěšná řada má points včetně prázdného seznamu; chyba dotazu nebo bodu dá points=None a state=unknown pouze v daném objektu. Celková obálka zůstává ok/fresh i s neúspěšnou dílčí řadou. Modelové importy jsou mimo jednotlivé try. Historie nečte konfigurované vlastníky ani per-metrický Garmin stav. Nejde o log nepřetržité dostupnosti nebo historii aktuálního freshness semaforu.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-621ab619be4214a7"></a>
### `get_history_ingest._grouped`

**ID:** `SYMBOL-621ab619be4214a7` · **Umístění:** `backend/services/admin_dashboard_service.py:1961`

```python
_grouped(col, extra_filter=None)
```

Sestaví SQL denní součet a poslední čas pro jeden časový sloupec.

**Vstupy, výsledek, účinky a meze:** Vnořená async funkce zachytí db/since; date_trunc(day,col), count a max(col), dolní časová mez a volitelný další filtr, GROUP BY a ORDER BY day. Není SQL LIMIT, horní časová mez ani explicitní timezone převod. Skutečné denní hranice proto nelze potvrdit jen z výsledné UTC serializace; závisí na DB výrazu a konfiguraci relace. Vrátí all skupin bez vlastní ochrany nebo savepointu.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-13b1b08c02834c69"></a>
### `get_history_ingest._points`

**ID:** `SYMBOL-13b1b08c02834c69` · **Umístění:** `backend/services/admin_dashboard_service.py:1969`

```python
_points(groups)
```

Převede denní skupiny na body s počtem a stářím posledního řádku.

**Vstupy, výsledek, účinky a meze:** Vezme prvních 180 skupin ještě před vynecháním d=None. Čas bez pásma považuje za UTC. Pokud last existuje, ref=min(d+1den,now), age=round((ref-last).total_seconds(),1); jinak None. As_of přesto odpovídá začátku skupiny d. Reading_count=int(cnt or0), timestamp přes _iso, každý vzniklý bod má ok/fresh bez nové prahové klasifikace. Budoucí last může dát záporné stáří. Chyba formátu kteréhokoli bodu se propíše do vnějšího zneplatnění celé řady zdroje.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-4bb1d1834e84f5d2"></a>
### `get_history_ingest.lambda#1`

**ID:** `SYMBOL-4bb1d1834e84f5d2` · **Umístění:** `backend/services/admin_dashboard_service.py:1991`

```python
lambda
```

Vybere historické denní skupiny živých zdrojů Dexcom.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrátí coroutine _grouped nad GlucoseReading.timestamp s přesným allowlistem dexcom_share/dexcom_g7. Čas a počet patří všem odpovídajícím serverovým řádkům, nikoli konkrétnímu aktivnímu účtu. Volá pevný ingest registry cyklus; žádný cloudový dotaz.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-2678d054436bb47e"></a>
### `get_history_ingest.lambda#2`

**ID:** `SYMBOL-2678d054436bb47e` · **Umístění:** `backend/services/admin_dashboard_service.py:1992`

```python
lambda
```

Vybere historické denní skupiny živých zdrojů Libre.

**Vstupy, výsledek, účinky a meze:** Předá _grouped timestamp a allowlist libre_api/libre2/libre3/libre_ble. Bez lokálního stavu, připojení k senzoru nebo samostatné validace; coroutine zpracuje vnější cyklus a _points.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-b94c454633e2aacf"></a>
### `get_history_ingest.lambda#3`

**ID:** `SYMBOL-b94c454633e2aacf` · **Umístění:** `backend/services/admin_dashboard_service.py:1993`

```python
lambda
```

Vybere denní počty historické realtime tabulky Garminu.

**Vstupy, výsledek, účinky a meze:** Vrátí _grouped(GarminRealtimeReading.timestamp) bez dalšího filtru. Tato historie používá tabulku realtime řádků, zatímco současný systémový semafor čte jednotlivé Garmin metriky včetně jiného úložiště. Graf proto není přesnou historií per-metrického semaforu.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-b38f733d30f77187"></a>
### `get_history_ingest.lambda#4`

**ID:** `SYMBOL-b38f733d30f77187` · **Umístění:** `backend/services/admin_dashboard_service.py:1994`

```python
lambda
```

Vybere denní počty vložených spánkových řádků Oura.

**Vstupy, výsledek, účinky a meze:** Vrátí _grouped(OuraDailySleep.created_at). Počítá den vložení, ne den spánku, všechny Oura metriky nebo dotazy do cloudu. Volá registr historie; bez vlastních vedlejších účinků.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-0966b15bbc2e8eba"></a>
### `get_history_ingest.lambda#5`

**ID:** `SYMBOL-0966b15bbc2e8eba` · **Umístění:** `backend/services/admin_dashboard_service.py:1995`

```python
lambda
```

Vybere denní počty vložených souhrnů Health Connectu.

**Vstupy, výsledek, účinky a meze:** Vrátí _grouped(HealthConnectDaily.created_at). Vložení řádku není potvrzením aktuálního oprávnění ani měření všech zdravotních veličin. Převod skupin obstará společný _points.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-63d8ea1b3fdaa027"></a>
### `get_history_ingest.lambda#6`

**ID:** `SYMBOL-63d8ea1b3fdaa027` · **Umístění:** `backend/services/admin_dashboard_service.py:1996`

```python
lambda
```

Vybere denní počty a poslední časy glykémie ze zdroje syai_app.

**Vstupy, výsledek, účinky a meze:** Vstupy: bez argumentů; uzavírá vnořenou funkci _grouped, model GlucoseReading a konstantu _CGM_SYAI_SOURCES. Výsledek: coroutine _grouped(GlucoseReading.timestamp, GlucoseReading.source.in_(_CGM_SYAI_SOURCES)) se skupinami (den, počet, poslední čas). Postup: Řádek syai je v registru historie poslední. Převod skupin na body obstará společný _points; den bez dat v řadě chybí, takže výpadek je v grafu mezera. Účinky: žádné vlastní; jen čtení přes _grouped. Meze: Počítá napříč účty bez filtru aktivity. Chyba dotazu dá řadě syai points=None a unknown, ostatní řady a celkovou obálku nemění. Nejde o historii stavu čerstvosti. Volající: Cyklus get_history_ingest (dotaz řady syai). SYAI-1 (commit f0a5d2ea7, 26. 10. 2026). Blob souboru na HEAD je bajtově shodný s revizí d240ba394 (backend 1.55.1, nasazený 12. 11. 2026). Karta je doplněná statickým čtením zdroje 13. 11. 2026, izolované kontroly stránky ji nezahrnují; NOT_EXECUTED.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-098a6b4c17b21263"></a>
### `get_history_accounts`

**ID:** `SYMBOL-098a6b4c17b21263` · **Umístění:** `backend/services/admin_dashboard_service.py:2008`

```python
get_history_accounts(db: AsyncSession, window: str) -> dict
```

Zrekonstruuje denní počty účtů a souhlasových záznamů.

**Vstupy, výsledek, účinky a meze:** Okna 7/30/60/90d. _accounts_counts aktivita None→unknown s freshness fresh; případná suppression přes aktivní počet zastaví další čtení. SQL načte až 200000 user created_at/is_active/is_admin a500000 consent granted_at/revoked_at, bez filtru okna a řazení. Pro kalendářní dny od(now-delta).date do dneška včetně (max 180) ref=min(následující UTC půlnoc,now). Counts: ca<=ref, active navíc dnešní is_active, admin dnešní is_admin. Consents_granted je počet řádků g<=ref a(revoked None nebo r>ref), bez seskupení podle člověka, typu či verze. Historické deaktivace nezná. Bez normalizace naivních ca/g/r, takže jejich porovnání může mimo try selhat. Sedmidenní okno obvykle 8 bodů,90denní91. Neprovádí zpětnou změnu souhlasů.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-028bf9e38d422921"></a>
### `get_shadow_aggregate`

**ID:** `SYMBOL-028bf9e38d422921` · **Umístění:** `backend/services/admin_dashboard_service.py:2367`

```python
get_shadow_aggregate(db: AsyncSession, window: str) -> dict
```

Vytvoří souhrnné distribuce stínových výsledků napříč uživateli.

**Vstupy, výsledek, účinky a meze:** Okno24h/7d/30d, SQL decision_at>=since, LIMIT200000, bez user filtru, řazení a horní meze. Chyba čtení→unknown. Grouping podle user_id všech řádků, suppression před prázdnou kohortou; suppressed schová active_shadow_users naNone. Prázdno→not_instrumented/no_rows_in_window s cohort0. Jinak pro každou skupinu _shadow_metrics, součet pokusů/párů, MAE median/IQR/n_users, coverage pouze median/n_users (bez IQR), společný eligible p95 latence a _rapid_block. Není identický tvar jako _shadow_distribution, která má širší coverage a latency. Bez identifikátorů ve výstupu, bez inference a offline M4 verdiktu. Chyby numerické části mimo SQL try.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-825fd59c4073a4bd"></a>
### `get_history_shadow_aggregate`

**ID:** `SYMBOL-825fd59c4073a4bd` · **Umístění:** `backend/services/admin_dashboard_service.py:2472`

```python
get_history_shadow_aggregate(db: AsyncSession, window: str, bucket: str='day') -> dict
```

Vytvoří denní overall a rapid distribuce napříč účty.

**Vstupy, výsledek, účinky a meze:** Okna 7/30/60/90d a pouze day; čtení 200000 řádků od spodní časové meze bez horní meze a řazení. None decision_at vynechá, naivní UTC, ostatní převede do UTC a seskupí. Vzestupně nejvýše 180 dní. As_of je min(konec UTC dne,now), nikoli začátek jako u jednouživatelské historie. Každý bod má _shadow_distribution a _rapid_block, obálka ok/fresh i při potlačených řezech; prázdná historie je[]. Budoucí dny mohou po ořezu získat stejné as_of=now. Výpočetní chyby po SQL try se nezachytí. Žádné doplňování nulových dní ani změna tagů.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).

<a id="symbol-36250f99aff2bd5b"></a>
### `get_patient_ops`

**ID:** `SYMBOL-36250f99aff2bd5b` · **Umístění:** `backend/services/admin_dashboard_service.py:2725`

```python
get_patient_ops(db: AsyncSession) -> dict
```

Zabalí per-pacientský provozní výsledek do obecného dohledového kontraktu.

**Vstupy, výsledek, účinky a meze:** Chybějící patient_ops_enabled má default True; nepravdivé nastavení vrací contract patient-ops-v1, patients[],disabled=True a not_instrumented/unknown bez kolektoru. Jinak await collect_patient_ops(db,now). Import/call chyba→unknown/None. Po návratu mimo try přečte worst_state: ok/not_started→ok, unknown→unknown, degraded/critical→degraded, jiné→unknown. Původní pacientský critical zůstane uvnitř data, freshness úspěšné projekce je fresh. Neplatný návratNone může vyvolat AttributeError. Obal nepřepočítává noční okno a neprokazuje doručení alarmu; konkrétní pravidla vlastní patient_ops_service a následné šablony.

**Souvislosti:** [Historické podklady](../../technika/dohled-server-historie.md), [výpočetní karta](../../dohled/metriky-modelu.md), [grafy](grafy.md), [pacientská pravidla](../backend/dohled-pacientu.md), [router](router-a-obalka.md).
