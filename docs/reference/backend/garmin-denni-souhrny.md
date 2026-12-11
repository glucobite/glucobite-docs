# Garmin: denní souhrny a kompatibilní cloud — reference

[Reference](../README.md) · [Denní souhrny](../../technika/garmin-denni-souhrny.md)

Celá služba, router a schémata:52definic včetně vnořené obsluhy. 94 kontrol s původním kódem, syntetickým Fernet a RAMSQLite. PostgreSQL agregace pouze zachycena přesným SQL a ověřena její řídicí větev; cloudový klient je explicitní náhrada.

## Modul `backend/services/garmin_service.py`

<a id="symbol-95f23e38e0bbc091"></a>
### `_is_rate_limit_or_auth`

**ID:** `SYMBOL-95f23e38e0bbc091` · **Umístění:** `backend/services/garmin_service.py:78`

```python
_is_rate_limit_or_auth(exc: Exception) -> bool
```

Rozpozná chybu celého cloudového spojení, která nemá zmizet jako chybějící metrika.

**Vstupy, výsledek, účinky a meze:** GarminConnectTooManyRequestsError a AuthenticationError vždy True. U GarthHTTPError hledá textové podřetězce 429/401/403, jiné typy False i se stejným textem. Neparsuje strukturovaný status. Nosič použil explicitní náhradní třídy těchto výjimek, nikoli skutečný HTTP klient.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-60b722905ada0b80"></a>
### `GarminDailySummary`

**ID:** `SYMBOL-60b722905ada0b80` · **Umístění:** `backend/services/garmin_service.py:93`

```python
GarminDailySummary()
```

Drží jeden cloudový souhrn v paměti.

**Vstupy, výsledek, účinky a meze:** Dataclass s povinným date:string a volitelnými hodnotami kroků, cíle, Body Battery, stresu, spánku, SpO₂, tepu a last_sync. Neprovádí Pydantic validaci. Parser přidává dynamické _failed_metrics mimo deklarovaná pole; asdict toto počitadlo neobsahuje. Není ORM historické tabulky.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-10ca3acd02746948"></a>
### `GarminService`

**ID:** `SYMBOL-10ca3acd02746948` · **Umístění:** `backend/services/garmin_service.py:116`

```python
GarminService()
```

Spojuje kompatibilní cloudové připojení s denní historií a agregací CIQ.

**Vstupy, výsledek, účinky a meze:** Instance má dodanou DB session a Fernet. Cloud login/fetch/backfill používají externího klienta; CIQ agregace používá jen SQL, ale stejný konstruktor stále vyžaduje platný klíč. Metody mají různé transakční hranice, není společná transakce všech operací. Existence cloudového kódu nedokládá současnou dostupnost přihlášení u poskytovatele.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-ecd9d711a2dcfc4c"></a>
### `GarminService.__init__`

**ID:** `SYMBOL-ecd9d711a2dcfc4c` · **Umístění:** `backend/services/garmin_service.py:119`

```python
__init__(self, db: AsyncSession, encryption_key: str)
```

Připraví službu a šifrovací objekt.

**Vstupy, výsledek, účinky a meze:** Uloží db a z textového klíče vytvoří UTF-8 bytes; netextový předá Fernet přímo. Chybějící/neplatný klíč odmítá knihovna, nepoužívá nešifrovaný fallback. Zdroj klíče určuje router/scheduler settings.cred_encryption_key, nikoli staré jméno v úvodním komentáři.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-d5b1184f2019bc20"></a>
### `GarminService._encrypt_token`

**ID:** `SYMBOL-d5b1184f2019bc20` · **Umístění:** `backend/services/garmin_service.py:123`

```python
_encrypt_token(self, token_data: dict) -> str
```

Zašifruje serializovaný JSON cloudové relace.

**Vstupy, výsledek, účinky a meze:** json.dumps→bytes→Fernet.encrypt→text. Neserializovatelný obsah propaguje chybu. Syntetický roundtrip s náhodným dokumentačním klíčem ověřen; skutečné údaje ani klíč nebyly načteny.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-260bd8bcf197971a"></a>
### `GarminService._decrypt_token`

**ID:** `SYMBOL-260bd8bcf197971a` · **Umístění:** `backend/services/garmin_service.py:127`

```python
_decrypt_token(self, encrypted: str) -> dict
```

Obnoví JSON z uložené šifrované relace.

**Vstupy, výsledek, účinky a meze:** Fernet.decrypt a json.loads; InvalidToken/JSONDecodeError zaloguje bez obsahu a převede na ValueError Failed to decrypt Garmin token. Nevaliduje, že JSON je dict s požadovaným klíčem. Jiné chyby typu či dekódování nemají tuto obsluhu.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-d0d103b21545811c"></a>
### `GarminService._get_connection`

**ID:** `SYMBOL-d0d103b21545811c` · **Umístění:** `backend/services/garmin_service.py:135`

```python
_get_connection(self, user_id: int) -> Optional[GarminConnection]
```

Načte záznam cloudového připojení účtu.

**Vstupy, výsledek, účinky a meze:** SELECT podle user_id a scalar_one_or_none, bez podmínky is_active. Přes docstring vrací i neaktivní spojení, aby šlo znovu aktivovat či zobrazit cooldown. Jedinečnost účtu zajišťuje modelový index.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-9c462aa6aa21935b"></a>
### `GarminService._create_api_client`

**ID:** `SYMBOL-9c462aa6aa21935b` · **Umístění:** `backend/services/garmin_service.py:144`

```python
_create_api_client(self, email: str='', password: str='')
```

Sestaví kompatibilního klienta Garmin Connect.

**Vstupy, výsledek, účinky a meze:** Garmin(email=email,password=password); login se volá zvlášť bez argumentů. Bez předaných údajů prázdné stringy pro pozdější obnovu relace. V nosiči nahradil klienta čistý záznamník, nebyla volána knihovna poskytovatele ani síť.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-19d43aed5e373159"></a>
### `GarminService._restore_session`

**ID:** `SYMBOL-19d43aed5e373159` · **Umístění:** `backend/services/garmin_service.py:152`

```python
_restore_session(self, api, token_data: dict)
```

Předá serializovanou relaci klientovi garth.

**Vstupy, výsledek, účinky a meze:** api.garth.loads(token_data.get(garth_session,prázdný text)). Bez vlastního catch nebo zápisu. Neplatný dict/relace může selhat ještě před chráněným stahováním; většina routerů to přeloží na obecnou chybu.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-3eb95d74de09f3db"></a>
### `GarminService._check_rate_limit`

**ID:** `SYMBOL-3eb95d74de09f3db` · **Umístění:** `backend/services/garmin_service.py:157`

```python
_check_rate_limit(self, conn: Optional[GarminConnection]) -> None
```

Zastaví cloudový požadavek v uloženém cooldownu.

**Vstupy, výsledek, účinky a meze:** Pokud conn existuje a rate_limited_until>now, ValueError RATE_LIMITED:celé_zbývající_sekundy. Rovnost now je povolená. Nečte externí limit a nevytváří záznam pro dosud nepřipojeného uživatele. Předpokládá časově kompatibilní datetime.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-96be497b426c34e9"></a>
### `GarminService._set_rate_limit`

**ID:** `SYMBOL-96be497b426c34e9` · **Umístění:** `backend/services/garmin_service.py:165`

```python
_set_rate_limit(self, user_id: int, hours: int=24) -> None
```

Uloží odklad dalších cloudových pokusů.

**Vstupy, výsledek, účinky a meze:** Znovu načte spojení, při existenci nastaví now+hours (default 24), updated_at a commitne. Bez spojení nedělá nic; první neúspěšný login proto sice vrátí 24h odklad, ale nemá kam cooldown uložit. Commit může potvrdit i jiné čekající změny téže session.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-e0a944a543757df2"></a>
### `GarminService._clear_rate_limit`

**ID:** `SYMBOL-e0a944a543757df2` · **Umístění:** `backend/services/garmin_service.py:174`

```python
_clear_rate_limit(self, conn: GarminConnection) -> None
```

Připraví vymazání cooldownu po úspěšném obnovení spojení.

**Vstupy, výsledek, účinky a meze:** Při neprázdném rate_limited_until jej nastaví None a změní updated_at. Sám neprovádí commit; úspěšný connect jej následuje. Není to externí zrušení limitu poskytovatele.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-af8458ae29627164"></a>
### `GarminService.get_rate_limit_until`

**ID:** `SYMBOL-af8458ae29627164` · **Umístění:** `backend/services/garmin_service.py:180`

```python
get_rate_limit_until(self, user_id: int) -> Optional[str]
```

Vrátí stále platný uložený konec cooldownu.

**Vstupy, výsledek, účinky a meze:** Načte i neaktivní spojení a pouze při now<until vrací ISO string. Prošlou hodnotu vrací jako None, ale z DB ji nemaže. Neexistující spojení rovněž None.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-724fe897584c2893"></a>
### `GarminService.connect`

**ID:** `SYMBOL-724fe897584c2893` · **Umístění:** `backend/services/garmin_service.py:189`

```python
connect(self, user_id: int, email: str, password: str) -> bool
```

Přihlásí cloudový účet a uloží šifrovanou relaci.

**Vstupy, výsledek, účinky a meze:** Aktivní existující spojení→ALREADY_CONNECTED; pak kontrola cooldownu. Login synchronního klienta běží přes asyncio.to_thread. Mapuje auth na BAD_CREDENTIALS,429 na RATE_LIMITED:86400 s pokusem uložit cooldown, transport/jiné na GARMIN_UNAVAILABLE; GarthHTTPError posuzuje podle textu. Po loginu získá garth.dumps, zašifruje a vloží/reaktivuje řádek, při reaktivaci změní email a vymaže cooldown, commit. Export/šifrování relace jsou až za login try blokem. Heslo se v tomto modelu neukládá, email ano. Chybný text výjimky se v některých logovacích větvích zkráceně zapisuje bez obecné redakce.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-20818e1de4f08af1"></a>
### `GarminService.disconnect`

**ID:** `SYMBOL-20818e1de4f08af1` · **Umístění:** `backend/services/garmin_service.py:275`

```python
disconnect(self, user_id: int) -> bool
```

Zneaktivní cloudové připojení a vymaže uloženou relaci.

**Vstupy, výsledek, účinky a meze:** Bez záznamu False. Jinak is_active=False, garmin_token_json prázdný text, updated_at=now a commit, True. Email, cache, cooldown a denní historie se zde nemažou; CIQ device tokeny se zde neodvolávají.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-30b5d93e8286b15f"></a>
### `GarminService._fetch_summary`

**ID:** `SYMBOL-30b5d93e8286b15f` · **Umístění:** `backend/services/garmin_service.py:288`

```python
_fetch_summary(self, api, metrics_date_str: str, sleep_date_str: str) -> GarminDailySummary
```

Načte sedm skupin cloudových údajů a přeloží jejich různé tvary.

**Vstupy, výsledek, účinky a meze:** Synchronně volá steps/body battery/stress/sleep/SpO₂/RHR/heart_rates. Metriky používají metrics_date_str, spánek sleep_date_str. U běžné dílčí chyby ponechá část prázdnou a zvýší _failed_metrics, auth/429 propaguje. Prázdná úspěšná odpověď není chyba. Seznam kroků bere poslední položku; seznam BB sčítá pravdivé charged/drained a min/max pravdivých level. Stres používá or fallback či kladné seznamové body. SpO₂ je bodový průměr; RHR může mít fallback z heart_rates. avg_heart_rate se plní restingHeartRate, nikoli průměrem tepové řady. Pravdivostní filtry mohou ztratit nulu.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-7e8a74b2c7dfbd90"></a>
### `GarminService._fetch_summary._fail`

**ID:** `SYMBOL-7e8a74b2c7dfbd90` · **Umístění:** `backend/services/garmin_service.py:309`

```python
_fail(event: str, date_str: str, exc: Exception) -> None
```

Rozliší lokální výpadek metriky od chyby celého spojení.

**Vstupy, výsledek, účinky a meze:** Rozpoznané rate-limit/auth výjimky znovu vyhodí; jinak zvýší dynamický summary._failed_metrics a loguje událost/datum bez samotné odpovědi. Počet znamená výjimky sedmi volání, nikoli počet chybějících polí.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-de11f4712e9a422c"></a>
### `GarminService.fetch_today`

**ID:** `SYMBOL-de11f4712e9a422c` · **Umístění:** `backend/services/garmin_service.py:409`

```python
fetch_today(self, user_id: int) -> GarminDailySummary
```

Aktualizuje jediný cloudový snapshot připojení.

**Vstupy, výsledek, účinky a meze:** Vyžaduje aktivní spojení a konec cooldownu, obnoví relaci. Dnešek je den pacienta z resolveru; metrics dostane dnes, sleep včera. _fetch_summary běží přes to_thread.429 uloží 24h, auth propaguje jako GARMIN_AUTH_FAILED, všech 7 výjimek→GARMIN_UNAVAILABLE se zachováním snapshotu. Částečný nebo prázdný úspěch přepíše všechna pole včetně None. Změní last_sync/updated_at, zkusí obnovit zašifrovanou relaci (chybu ignoruje), commitne. Nezapisuje garmin_daily_data. Konvence sleep argumentu je chování kódu, ne nově ověřená noční chronologie poskytovatele.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-613c8fde4bcce0eb"></a>
### `GarminService.backfill`

**ID:** `SYMBOL-613c8fde4bcce0eb` · **Umístění:** `backend/services/garmin_service.py:499`

```python
backfill(self, user_id: int, days: int=90) -> dict
```

Doplňuje chybějící historické dny cloudovým klientem.

**Vstupy, výsledek, účinky a meze:** Vyžaduje aktivní spojení/cooldown a obnovenou relaci. Okno [dnes−days,dnes), nejdříve včera. Den s alespoň jednou ne-null metrikou z19položkového registru přeskočí i při původu CIQ; step_goal samotný do pokrytí nepatří. Strop 60 se počítá z pokusů, ne úspěchů.429 neboauth zastaví, běžná exception pokračuje bez zvýšení failed_days a bez pauzy;7 dílčích výjimek zvýší failed_days, den nezapíše a počká 1s. Úspěšný i prázdný souhrn upsertne a počítá fetched. Na konci commit, vrací devět diagnostických polí; přímýdays parametr sám neořezává. Nosič nahradil vlákna, pauzy a síť.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-9f2f2aa65d9e57f1"></a>
### `GarminService.backfill_status`

**ID:** `SYMBOL-9f2f2aa65d9e57f1` · **Umístění:** `backend/services/garmin_service.py:632`

```python
backfill_status(self, user_id: int, days: int=365) -> dict
```

Spočítá pokryté historické dny bez volání Garminu.

**Vstupy, výsledek, účinky a meze:** Stejné pacientské okno a registr alespoň jedné ne-null metriky jako backfill. Vrací connected, window_days, covered/missing, nejstarší/nejnovější pokrytý den, aktuální cooldown a max_fetch_per_call60. Nula metriky je pokrytí, prázdný řádek není; pokrytí neznamená kompletní den nebo všechny metriky. Nepotřebuje aktivní spojení pro samotný počet historie.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-91312f6d78b00701"></a>
### `GarminService._upsert_daily`

**ID:** `SYMBOL-91312f6d78b00701` · **Umístění:** `backend/services/garmin_service.py:677`

```python
_upsert_daily(self, user_id: int, day: date, summary: GarminDailySummary) -> None
```

Doplní jeden den neprázdnými cloudovými poli.

**Vstupy, výsledek, účinky a meze:** SELECT účet/datum, bez řádku nový source backend_backfill. Třináct mapovaných polí včetně step_goal přepíše pouze při hodnotě!=None, včetně 0. Nemění source existujícího řádku, nepřenáší awake_seconds, avg_heart_rate nebo charged/drained. Přímý helper necommitne; select+insert není atomický konfliktový upsert při souběhu.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-4e3e468c1f252490"></a>
### `GarminService._get_agg_watermark`

**ID:** `SYMBOL-4e3e468c1f252490` · **Umístění:** `backend/services/garmin_service.py:712`

```python
_get_agg_watermark(self, user_id: int) -> Optional[datetime]
```

Načte značku dokončené agregace pro účet.

**Vstupy, výsledek, účinky a meze:** SELECT aggregated_through podle user_id, chybějící řádek i null znamená první/plný průchod. Je to serverový created_at posunutý rezervou, nikoli nejnovější klientský čas měření.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-79e5a4f7fb803493"></a>
### `GarminService._max_ingest_created_at`

**ID:** `SYMBOL-79e5a4f7fb803493` · **Umístění:** `backend/services/garmin_service.py:721`

```python
_max_ingest_created_at(self, user_id: int) -> Optional[datetime]
```

Najde nejnovější serverový čas vložení obou vstupních tabulek.

**Vstupy, výsledek, účinky a meze:** Textový SQL UNION ALL maxim created_at z realtime a samples, vždy omezený účtem, potom vnější MAX. Vrací datetime/None; není vázaný na výběr posledníchN dní. Původní SQL byl zaznamenán, ne vykonán na PostgreSQL.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-018d8443e8df359d"></a>
### `GarminService._set_agg_watermark`

**ID:** `SYMBOL-018d8443e8df359d` · **Umístění:** `backend/services/garmin_service.py:745`

```python
_set_agg_watermark(self, user_id: int, value: Optional[datetime]) -> None
```

Vloží nebo nahradí značku agregace.

**Vstupy, výsledek, účinky a meze:** Textový INSERT ON CONFLICT user_id aktualizuje aggregated_through a updated_at=now. None dovoluje reset. Sám necommitne. Nosič zachytil přesné SQL/parametry; zápis této PostgreSQL větve nebyl proveden.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-96847e258b5850e0"></a>
### `GarminService.aggregate_realtime_to_daily`

**ID:** `SYMBOL-96847e258b5850e0` · **Umístění:** `backend/services/garmin_service.py:761`

```python
aggregate_realtime_to_daily(self, user_id: int, days: Optional[int]=None, *, full: bool=False) -> dict
```

Přepočte denní metriky CIQ podle místní zóny účtu.

**Vstupy, výsledek, účinky a meze:** Bez days/full inkrementálně: změněné dny zjistí z created_at obou tabulek a přepočte celé rozmezí min–max dne; chybějící watermark→plná historie. Nová značka je max created_at minus 10 minut. Bez nových dat vrátí jen days_written0/scope bez tz. Days=N filtruje timestamp>=now−Ndays, tedy částečný první den, běžně bez změny watermarku. Full=True nastaví watermark podle celého úložiště; při kombinaci days+full se přesto agreguje jen days okno — významná nesourodost. SQL fullouterjoin zachová i dny jen zraw, COALESCE při konfliktu chrání chybějící hodnoty a spánek; zdroj existujícího řádku nemění. Výsledek rowcount/scope/tz/tz_source, commit. Přesná agregace a datové meze v technické kapitole; SQL aritmetika nebyla vykonána.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-cc38a6ec677bccce"></a>
### `GarminService._resolve_agg_zone`

**ID:** `SYMBOL-cc38a6ec677bccce` · **Umístění:** `backend/services/garmin_service.py:1060`

```python
_resolve_agg_zone(self, user_id: int)
```

Použije společný resolver pacientských zón pro denní agregaci.

**Vstupy, výsledek, účinky a meze:** Lazy import resolve_patient_zones, jediný user_id a účel denní agregace Garminu, vrací zones[user_id]. Vlastní pojistku na chybějící mapový klíč nemá; fallback/důkaz původu zóny určuje resolver. Nosič vložil jednoznačnou syntetickou zónu, nedokládá celý resolver.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-dba4b103509c5f50"></a>
### `GarminService.get_cached`

**ID:** `SYMBOL-dba4b103509c5f50` · **Umístění:** `backend/services/garmin_service.py:1080`

```python
get_cached(self, user_id: int) -> Optional[GarminDailySummary]
```

Vrátí uložený cloudový snapshot aktivního spojení.

**Vstupy, výsledek, účinky a meze:** Bez aktivního spojení None; jinak přepíše pouze obálkové date na aktuální den pacienta a vrátí uložená pole i původní last_sync. Stáří snapshotu nekontroluje. Dva dny staré kroky tak mohou být pod dnešním date; nejde o nové stažení ani denní historii CIQ.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-fb73603cb5ac25f6"></a>
### `GarminService.sync_all_users`

**ID:** `SYMBOL-fb73603cb5ac25f6` · **Umístění:** `backend/services/garmin_service.py:1117`

```python
sync_all_users(self) -> int
```

Postupně stáhne cloudový snapshot pro aktivní uživatele s aktivním spojením.

**Vstupy, výsledek, účinky a meze:** JOIN users a garmin_connections s oběma is_active=True. Každé fetch_today chrání vlastní catch, úspěchy počítá, při chybě loguje user_id. Neprovádí vlastní rollback mezi uživateli, takže DB chyba může ovlivnit další průchody. Není to nynější úloha CIQ agregace ve wearables_sync; pouhá existence metody neurčuje plánovač.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

## Modul `backend/routers/garmin.py`

<a id="symbol-91c37b9e5b42946b"></a>
### `_get_encryption_key`

**ID:** `SYMBOL-91c37b9e5b42946b` · **Umístění:** `backend/routers/garmin.py:62`

```python
_get_encryption_key() -> str
```

Vyžádá skutečné konfigurační pole šifrování integrací.

**Vstupy, výsledek, účinky a meze:** settings.cred_encryption_key; prázdné→500 Garmin encryption key not configured, neprázdné vrací bez Fernet validace. Tuto závislost používají i čistě čtecí service endpointy a SQL agregace. Hodnota konfigurace nebyla čtena.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-f77b184b0a6c75e5"></a>
### `_service`

**ID:** `SYMBOL-f77b184b0a6c75e5` · **Umístění:** `backend/routers/garmin.py:73`

```python
_service(db: AsyncSession=Depends(get_db), key: str=Depends(_get_encryption_key)) -> GarminService
```

Sestaví službu pro aktuální požadavek.

**Vstupy, výsledek, účinky a meze:** Závislosti dodají DB a klíč, konstruktor GarminService připraví Fernet. Neplatný neprázdný klíč může selhat zde. push-data/daily-data používají DB přímo a tuto závislost nemají.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-3d6cd9c37a17e571"></a>
### `connect`

**ID:** `SYMBOL-3d6cd9c37a17e571` · **Umístění:** `backend/routers/garmin.py:96`

```python
connect(data: GarminConnectRequest, current_user=Depends(get_current_user), service: GarminService=Depends(_service)) -> GarminConnectResponse
```

Převede výsledek cloudového přihlášení na API.

**Vstupy, výsledek, účinky a meze:** Uživatelský JWT a brána souhlasu třetích stran. Úspěch 200 connected/message. ValueError podle podřetězce: ALREADY_CONNECTED409, BAD_CREDENTIALS401 (starý popis 400 není aktuální větev), RATE_LIMITED503 s Retry-After a detail.error/retry_after_seconds, GARMIN_UNAVAILABLE502, ostatní 502 GARMIN_ERROR. Čas opakování parsuje číslo za první dvojtečkou, jinak 86400. Jiné výjimky zde nemají obecný catch.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-17f35e838f768efc"></a>
### `disconnect`

**ID:** `SYMBOL-17f35e838f768efc` · **Umístění:** `backend/routers/garmin.py:143`

```python
disconnect(current_user=Depends(get_current_user), service: GarminService=Depends(_service))
```

Zpřístupní odpojení cloudu i bez souhlasové brány.

**Vstupy, výsledek, účinky a meze:** Uživatelský JWT, service.disconnect, návratNone a deklarovaná 204. Ignoruje boolean služby, tedy bez připojení také 204. Není odpojením CIQ hodinek; konstrukce service stále vyžaduje klíč.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-5603122e1314d3ae"></a>
### `get_status`

**ID:** `SYMBOL-5603122e1314d3ae` · **Umístění:** `backend/routers/garmin.py:157`

```python
get_status(current_user=Depends(get_current_user), service: GarminService=Depends(_service)) -> GarminStatusResponse
```

Vrátí uložený stav cloudového připojení a cooldown.

**Vstupy, výsledek, účinky a meze:** get_cached a get_rate_limit_until; Nonecache→connectedFalse, jinakTrue a email z dalšího čtení spojení. Last_sync je uložený čas, connected neověřuje živý login. API email poskytuje vlastnímu přihlášenému účtu, není maskovaný hint jako při párování.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-b625985fc5aad2b9"></a>
### `get_today`

**ID:** `SYMBOL-b625985fc5aad2b9` · **Umístění:** `backend/routers/garmin.py:192`

```python
get_today(current_user=Depends(get_current_user), service: GarminService=Depends(_service)) -> GarminTodayResponse
```

Převede cache do vnořených skupin údajů.

**Vstupy, výsledek, účinky a meze:** Bez aktivní cache 404 No Garmin connection found. Vytváří BodyBattery/Stress/Sleep/Spo2/HeartRate z polí snapshotu, last_sync ponechá. Date pochází z get_cached, tedy dnešní obálka není důkaz dnešních čísel. V této operaci žádné stahování z Garminu neprobíhá.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-b0abf25466987dbb"></a>
### `sync`

**ID:** `SYMBOL-b0abf25466987dbb` · **Umístění:** `backend/routers/garmin.py:241`

```python
sync(current_user=Depends(get_current_user), service: GarminService=Depends(_service)) -> GarminSyncResponse
```

Vyvolá nové cloudové stažení snapshotu.

**Vstupy, výsledek, účinky a meze:** Uživatelský JWT a souhlasová brána. Úspěch 200 synced/message. NOT_CONNECTED404, RATE_LIMITED503 se stejným Retry-After, ostatní ValueError 502 s textem chyby. Jiné exception loguje a vrátí obecné 502. Neplní historickou tabulku a neagreguje CIQ.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-b0d33bad6a4cc8ad"></a>
### `backfill_status`

**ID:** `SYMBOL-b0d33bad6a4cc8ad` · **Umístění:** `backend/routers/garmin.py:295`

```python
backfill_status(days: int=365, current_user=Depends(get_current_user), service: GarminService=Depends(_service))
```

Vrátí DB přehled pokrytí historie.

**Vstupy, výsledek, účinky a meze:** Days query default 365, explicitnímin/max ořízne 1–365 (mimo meze se nevrací 422 rozsahu). Uživatelský JWT, bez souhlasové brány mutace. Předává do service, síť nevolá; konstrukce vyžaduje šifrovací klíč.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-e5445a2f02d9f136"></a>
### `backfill`

**ID:** `SYMBOL-e5445a2f02d9f136` · **Umístění:** `backend/routers/garmin.py:317`

```python
backfill(days: int=90, current_user=Depends(get_current_user), service: GarminService=Depends(_service))
```

Zprostředkuje omezené historické cloudové doplnění.

**Vstupy, výsledek, účinky a meze:** Days default 90, ořez 1–365, Uživatelský JWT a souhlas. Vracíservice slovník i při dílčím rate_limited/auth_failed; HTTP 200 tak nemusí znamenat úplný import. Předběžný NOT_CONNECTED404 nebo cooldown 503; jiné ValueError 502 s textem, další výjimka vede k obecnému 502.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-d0a0c91b50a4ece5"></a>
### `aggregate_daily`

**ID:** `SYMBOL-d0a0c91b50a4ece5` · **Umístění:** `backend/routers/garmin.py:360`

```python
aggregate_daily(days: int | None=None, full: bool=False, current_user=Depends(get_current_user), service: GarminService=Depends(_service))
```

Spustí SQL přepočet denních souhrnů CIQ.

**Vstupy, výsledek, účinky a meze:** Days volitelné int bez rozsahových mezí a full defaultFalse; předá oba současně bez zákazu kombinace. Uživatelský JWT a souhlas, klíč potřebuje konstruktor služby. Výjimku překládá 500 s Aggregate failed a textem výjimky. Návrat obsahuje scope/days_written a obvykle tz/tz_source, bez nových dat zóny chybí.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-00e3128491be284b"></a>
### `push_garmin_data`

**ID:** `SYMBOL-00e3128491be284b` · **Umístění:** `backend/routers/garmin.py:390`

```python
push_garmin_data(data: GarminPushDataRequest, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Sloučí denní údaje poslané přímo klientem.

**Vstupy, výsledek, účinky a meze:** Uživatelský JWT a souhlas, přímá DB. date.fromisoformat až v handleru; modelové date je prostýstring, vadné datum proto může vyvolat neobslouženou ValueError. Časovou minulost ani rozsahy int metrik nehlídá. Existující den přepíše jen non-null pole, ale výchozí source flutter_direct se odesílá také a může změnit starší source. Nový řádek obsahuje všechna pole, potom commit a status=saved/vstupní date. Stejné datum je cílový řádek, select+insert není atomický při souběhu.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-30f71bbbc03a1470"></a>
### `get_daily_data`

**ID:** `SYMBOL-30f71bbbc03a1470` · **Umístění:** `backend/routers/garmin.py:429`

```python
get_daily_data(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí den s nejvyšším datem v denní historii účtu.

**Vstupy, výsledek, účinky a meze:** SELECT user/dateDESC limit 1, bez omezení na dnes a bez podmínky cloudového připojení. Chybění 404; jinak mapuje denní metriky/source/updated_at. Budoucí vloženýden může vyhrát. Chybějící hodnota zůstáváNone; čtení nic nesynchronizuje.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

## Modul `backend/schemas/garmin.py`

<a id="symbol-fa2a34acde783af7"></a>
### `GarminConnectRequest`

**ID:** `SYMBOL-fa2a34acde783af7` · **Umístění:** `backend/schemas/garmin.py:10`

```python
GarminConnectRequest(BaseModel)
```

Údaje pro kompatibilní cloudový login.

**Vstupy, výsledek, účinky a meze:** EmailStr a povinný password:string; žádná minimální délka hesla, prázdný string typově projde. Heslo má být použito pro získání relace, nejde o payload párování widgetu.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-db990c217e4e0335"></a>
### `GarminConnectResponse`

**ID:** `SYMBOL-db990c217e4e0335` · **Umístění:** `backend/schemas/garmin.py:15`

```python
GarminConnectResponse(BaseModel)
```

Výsledek připojení cloudového účtu.

**Vstupy, výsledek, účinky a meze:** Povinné connected:boolean a message:string. True potvrzuje úspěšný průchod connect, nikoli úplnost historie.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-1c0fcc841cf2554a"></a>
### `GarminStatusResponse`

**ID:** `SYMBOL-1c0fcc841cf2554a` · **Umístění:** `backend/schemas/garmin.py:20`

```python
GarminStatusResponse(BaseModel)
```

Stav uloženého cloudového spojení.

**Vstupy, výsledek, účinky a meze:** Connected povinné, last_sync/email volitelné string/null, rate_limited defaultFalse a rate_limited_until volitelný string. Časy nejsou v tomto modelu validované datetime; připojeno není živá zkouška relace.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-633a6155cc530891"></a>
### `GarminBodyBattery`

**ID:** `SYMBOL-633a6155cc530891` · **Umístění:** `backend/schemas/garmin.py:28`

```python
GarminBodyBattery(BaseModel)
```

Čtyři pole Body Battery cloudového snapshotu.

**Vstupy, výsledek, účinky a meze:** Nepovinnéint/null charged,drained,highest,lowest; bez meze 0–100. Nabito/vybito jsou jiné veličiny než momentální skóre a dennímaximum/minimum.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-d7392ddefdb8fc0c"></a>
### `GarminStress`

**ID:** `SYMBOL-d7392ddefdb8fc0c` · **Umístění:** `backend/schemas/garmin.py:35`

```python
GarminStress(BaseModel)
```

Cloudový souhrn stresu.

**Vstupy, výsledek, účinky a meze:** Avg/max jsou volitelné int/null bez rozsahu. Parser může nulu vynechat a u seznamu používá kladné body; nulová měření zbatch a denní agregace proto nejsou stejný výpočet.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-1ce77580fc213f82"></a>
### `GarminSleep`

**ID:** `SYMBOL-1ce77580fc213f82` · **Umístění:** `backend/schemas/garmin.py:40`

```python
GarminSleep(BaseModel)
```

Cloudový souhrn spánku.

**Vstupy, výsledek, účinky a meze:** Duration_seconds,score,deep/light/rem/awake_seconds jsou nepovinné int/null. Jednotka většiny polí sekundy, score skóre. Neověřuje součet fází, nezápornost nebo to, ke které noci date skutečně patří.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-a009ff9555341a7d"></a>
### `GarminSpo2`

**ID:** `SYMBOL-a009ff9555341a7d` · **Umístění:** `backend/schemas/garmin.py:49`

```python
GarminSpo2(BaseModel)
```

Cloudový průměr SpO₂.

**Vstupy, výsledek, účinky a meze:** Avg volitelnéfloat/null, bez vlastní validace konečnosti či rozsahu; jde o výstupní model, ne FiniteFloatModel. Chybění není 0 % a model neobsahuje počet vzorků.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-8e59f9c449088782"></a>
### `GarminHeartRate`

**ID:** `SYMBOL-8e59f9c449088782` · **Umístění:** `backend/schemas/garmin.py:53`

```python
GarminHeartRate(BaseModel)
```

Dvojice cloudových tepových polí.

**Vstupy, výsledek, účinky a meze:** Resting aavg volitelné int/null. Současný parser plní avg z restingHeartRate volání get_heart_rates, nikoli průměrem celé řady; technický výklad tento rozdíl označuje.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-8eb0fa93447f12ef"></a>
### `GarminTodayResponse`

**ID:** `SYMBOL-8eb0fa93447f12ef` · **Umístění:** `backend/schemas/garmin.py:58`

```python
GarminTodayResponse(BaseModel)
```

Vnořená obálka cloudové cache.

**Vstupy, výsledek, účinky a meze:** Povinné date:string, volitelné kroky/cíl/last_sync a vnořené objekty BodyBattery/Stress/Sleep/Spo2/HeartRate s prázdnými defaulty. Date není garantovaný den měření staré cache. Nejde o garmin_daily_data.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-2878271346edfc18"></a>
### `GarminSyncResponse`

**ID:** `SYMBOL-2878271346edfc18` · **Umístění:** `backend/schemas/garmin.py:70`

```python
GarminSyncResponse(BaseModel)
```

Výsledek ručního nového cloudového snapshotu.

**Vstupy, výsledek, účinky a meze:** Povinné synced:boolean/message:string; úspěšná odpověď nezaručuje neprázdnost každé metriky a nepředstavuje dokončený backfill.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-76cdfe3c938bca9c"></a>
### `GarminPushDataRequest`

**ID:** `SYMBOL-76cdfe3c938bca9c` · **Umístění:** `backend/schemas/garmin.py:76`

```python
GarminPushDataRequest(FiniteFloatModel)
```

Přímý denní push klienta.

**Vstupy, výsledek, účinky a meze:** Povinné date:string, volitelné metriky v int/float/null, výchozí source flutter_direct. FiniteFloatModel zakazuje NaN/Infinity u floatu, ale nevaliduje datum ani zdravotní rozsahy. Nové metriky respirace/minSpO₂/počet/patra/aktivníminuty/vzdálenost tu nemají pole; standardníextra se ignoruje.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

<a id="symbol-37d8fa93c55532d3"></a>
### `GarminDailyDataResponse`

**ID:** `SYMBOL-37d8fa93c55532d3` · **Umístění:** `backend/schemas/garmin.py:96`

```python
GarminDailyDataResponse(BaseModel)
```

Výstup nejnovějšího dne historické tabulky.

**Vstupy, výsledek, účinky a meze:** Povinné date:string; metrikyvolitelné int/float/null, source default flutter_direct a updated_at volitelný string. Rozšířené metriky už umí agregace i widget; starý komentář o nepřenosu active_minutes/distance neodpovídá současnému widgetu. Neodvozuje chybějící čísla z jiných metrik.

**Souvislosti:** [Podrobný výklad denních souhrnů](../../technika/garmin-denni-souhrny.md), [API](../../api/operace/garmin.md), [přenosCIQ](../../technika/garmin-ciq-prenos.md), [datovýslovník](../../technika/data/integrace.md).

