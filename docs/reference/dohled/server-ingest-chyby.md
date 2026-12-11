# Serverová čerstvost účtů a agregace chyb

[Reference](../README.md) · [Technický výklad](../../technika/dohled-server-ingest-chyby.md) · [Systém](../../dohled/system.md) · [Chyby appky](../../dohled/chyby.md)

Vlastník: vývoj backendu a provozního dohledu. Čtyři původní symboly a 50 izolovaných kontrol se syntetickými odpověďmi. Pátá karta `_phone_only_heartbeat_users` (B-8) je doplněná 13. 11. 2026 statickým čtením zdroje a kontroly ji nezahrnují. [Platnost vydání](../../zmeny/vydani.md).

## Modul `backend/services/admin_dashboard_service.py`

<a id="symbol-c6ea47be12b0419d"></a>
### `get_ingest_health`

**ID:** `SYMBOL-c6ea47be12b0419d` · **Umístění:** `backend/services/admin_dashboard_service.py:2125`

```python
get_ingest_health(db: AsyncSession) -> dict
```

Popíše, u kolika aktivních připojených účtů má každý zdroj čerstvá data.

**Vstupy, výsledek, účinky a meze:** Přijímá async DB; implicitně UTC čas, nastavení prahů, registr připojení a 90denní lookback. Nejprve načte aktivní ID; chyba vrátí unknown/None. Pro šest pevných zdrojů (nově syai (SYAI-1, zdroje `_CGM_SYAI_SOURCES` = `syai_app`)) načte poslední čas každého účtu. Známá množina připojených z registru určuje jmenovatel a filtruje naměřené řádky; jinak jmenovatel tvoří účty s daty v okně. Známá nula je not_configured, neznámá nula unknown. Garmin přepočte čas na nejstarší známou metriku každého účtu přes last_by_metric, se samostatným _probe pro každého. Žádný známý čas účet nevyřadí z registrovaného jmenovatele, ale nedodá jej do stáří. Fresh je age < threshold, rovnost už ne; naivní čas je UTC, budoucí čas dává záporné stáří. Procento na jedno desetinné místo, medián a p90 lineárně přes dostupná stáří. Pipeline ok stačí jeden fresh, jinak při připojených stale. Stav úspěšně spočteného řádku je ok i při pipeline stale. Výjimka jednoho zdroje dává jeho unknown. Obálka je suppressed jen při všech suppressed, unknown jen při všech unknown, jinak ok; její fresh nepotvrzuje všechny zdroje. Souhrnná kohorta je maximum počtů přes zdroje, nikoli sjednocení osob. V dnešním vypnutém k-potlačování zůstává alternativní větev zachována. Výstup obsahuje agregáty bez ID, nikoli zdravotní hodnoty. Volá router ingest-health; SQL jen čte, savepointy izolují dílčí sondy. Nezjišťuje nastavení telefonu ani skutečnou klinickou spolehlivost.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): U zdroje, který posílá jen telefon (`_CGM_PHONE_ONLY_KEYS` = syai), bez známé množiny připojených určí jmenovatel účty s daty v okně a k nim účty, které Syai hlásí v tepu telefonu (`cgm_source`, B-8, 28. 10. 2026); telefon se Syai bez nových dat tak zůstane jako `stale`, nezmizí.

**Souvislosti:** [Výklad čerstvosti a kanálů](../../technika/dohled-server-ingest-chyby.md), [registr připojení](../backend/registr-wearables.md), [systémové sondy](server-system.md), [chybová telemetrie](../../technika/telemetrie-server.md) a [router](router-a-obalka.md).

<a id="symbol-c938fdf38de82a0a"></a>
### `get_ingest_health._per_user_last`

**ID:** `SYMBOL-c938fdf38de82a0a` · **Umístění:** `backend/services/admin_dashboard_service.py:2148`

```python
_per_user_last(model, col, extra_filter=None)
```

Najde poslední zdrojový čas pro každý aktivní účet v 90denním okně.

**Vstupy, výsledek, účinky a meze:** Uzavírá active_ids, since a db v get_ingest_health. Vstupy model, časový sloupec a volitelný SQL filtr. Bez aktivních ID vrací [] bez dotazu; jinak select user_id,max(col), dolní časová mez >= since, ID in active_ids a případný extra_filter, GROUP BY user_id. Neobsahuje horní časovou mez ani samostatný filtr smazání nebo synchronizačního stavu. Vrací řádky (ID,čas); ID zůstávají interní. Výjimku a _probe obstará nadřazený cyklus. CGM filtr vybírá rodinu živých zdrojů, denní modely používají created_at.

**Souvislosti:** [Výklad čerstvosti a kanálů](../../technika/dohled-server-ingest-chyby.md), [registr připojení](../backend/registr-wearables.md), [systémové sondy](server-system.md), [chybová telemetrie](../../technika/telemetrie-server.md) a [router](router-a-obalka.md).

<a id="symbol-d34f6c825e21dfd0"></a>
### `get_ingest_health.lambda#1`

**ID:** `SYMBOL-d34f6c825e21dfd0` · **Umístění:** `backend/services/admin_dashboard_service.py:2177`

```python
lambda
```

Poskytne registru připojených wearables izolaci jednoho databázového čtení.

**Vstupy, výsledek, účinky a meze:** Bezpříznakový callback isolate předaný platform_connected_users vrátí nový async context manager _probe(db). Uzavírá stejnou DB session; sám dotaz ani agregaci nespouští. Registr jej použije pro vlastní dílčí sondy. Ověřen přes explicitní syntetický registr, skutečná transakce PostgreSQL se nespouštěla.

**Souvislosti:** [Výklad čerstvosti a kanálů](../../technika/dohled-server-ingest-chyby.md), [registr připojení](../backend/registr-wearables.md), [systémové sondy](server-system.md), [chybová telemetrie](../../technika/telemetrie-server.md) a [router](router-a-obalka.md).

<a id="symbol-db135107af42872a"></a>
### `_phone_only_heartbeat_users`

**ID:** `SYMBOL-db135107af42872a` · **Umístění:** `backend/services/admin_dashboard_service.py:2103`

```python
_phone_only_heartbeat_users(db: AsyncSession, key: str, active_ids, since) -> set
```

Najde aktivní účty, jejichž telefon v tepu hlásí zdroj CGM, který zapisuje jen telefon (dnes Syai).

**Vstupy, výsledek, účinky a meze:** Vstupy: db (AsyncSession), key (klíč zdroje dohledu), active_ids (ID aktivních účtů) a since (dolní časová mez). Výsledek: množina user_id. Prázdná je pro klíč mimo _PHONE_ONLY_HEARTBEAT_SOURCES (dnes jen syai se zdrojem syai_app), pro prázdné active_ids a při jakékoli chybě. Postup: values = _PHONE_ONLY_HEARTBEAT_SOURCES.get(key); bez hodnot nebo bez účtů vrátí prázdnou množinu bez dotazu. Jinak v _probe (SAVEPOINT) vybere DISTINCT user_id z tabulky tepů telefonu (DeviceMonitorHeartbeat), kde cgm_source patří do values, received_at >= since a user_id je mezi aktivními účty. Účinky: jen čtení databáze uvnitř savepointu. Nic nezapisuje ani neloguje. Meze: Každou výjimku (import modelu, SQL) pohltí a vrátí prázdnou množinu; karta se pak chová jako dřív a jmenovatel tvoří jen účty s daty. Neověřuje, že telefon opravdu měří, ani stáří posledního bodu glykémie. ID zůstávají interní, ven nejdou. Volající: get_ingest_health pro klíč z _CGM_PHONE_ONLY_KEYS (syai), když registr připojení množinu nezná; since = now − 90 dní (_CONNECTED_LOOKBACK). Výsledek se sjednotí s účty, které v okně poslaly data, takže telefon se Syai bez nových dat zůstane na kartě jako stale. B-8 (commit 41e37c7bf, 27. 10. 2026). Volá se jednou při každém výpočtu karty ingest-health. Blob souboru na HEAD je bajtově shodný s revizí d240ba394 (backend 1.55.1, nasazený 12. 11. 2026). NOT_EXECUTED.

**Souvislosti:** [Výklad čerstvosti a kanálů](../../technika/dohled-server-ingest-chyby.md), [registr připojení](../backend/registr-wearables.md), [systémové sondy](server-system.md), [chybová telemetrie](../../technika/telemetrie-server.md) a [router](router-a-obalka.md).

<a id="symbol-abe662e3026b1ec6"></a>
### `get_app_errors`

**ID:** `SYMBOL-abe662e3026b1ec6` · **Umístění:** `backend/services/admin_dashboard_service.py:2532`

```python
get_app_errors(db: AsyncSession, window: str='7d') -> dict
```

Složí technické počty chyb, nejčetnější skupiny a stav mobilního i serverového sběru.

**Vstupy, výsledek, účinky a meze:** Vstupy DB a window, default 7d; 7/30/60/90 dní, neznámý interní text použije 7 dní, ale ponechá původní data.window (HTTP router má omezený seznam). Nejprve načte stav serverového sběrače a množinu serverových zdrojů; jakákoli chyba této společné větve vyprázdní i klasifikaci zdrojů. Repository vrátí celkové a serverové počty, mobilní jsou max(0,celkem-server). Devět společných a tři serverové řezy, nejvýše deset skupin, vrací kategorii, řádky, události a poslední čas; společné navíc počet různých modelů zařízení. Nevrací dešifrovaný text/stack, osobní ID ani doprovodné vzorky tuple. Chyba repository nebo projekce skupiny zruší celý payload na unknown/None. Server alive→ok; disabled/not_started→not_instrumented; degraded/starting→degraded; ostatní unknown. Mobil rows>0→ok, jinak not_instrumented. Nejhorší kanál určí obálku; fresh jen při ok. Proto za platných nezáporných počtů není dosažitelné empty_but_instrumented při total_rows=0. Pipeline None bez výjimky způsobí AttributeError mimo try; nevydává se za podporovaný kontrakt. Serverová diagnostika má metadata consent_gated=False/user_linked=False, mobil analytics_diagnostics; podrobné vlastnictví uložených řádků určuje samostatná telemetrie. Projekce pipeline přenáší vybrané čítače, čas a název chyby; neměří doručení pacientských alarmů. Volá správní errors router, žádný zápis, výmaz nebo změna souhlasu.

**Souvislosti:** [Výklad čerstvosti a kanálů](../../technika/dohled-server-ingest-chyby.md), [registr připojení](../backend/registr-wearables.md), [systémové sondy](server-system.md), [chybová telemetrie](../../technika/telemetrie-server.md) a [router](router-a-obalka.md).
