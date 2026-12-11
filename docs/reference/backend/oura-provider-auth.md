<a id="oura-provider-a-autorizace--reference-25-doplněných-definic"></a>

# Oura provider a autorizace — reference 26 doplněných definic

[Technický kontext](../../technika/oura-provider-auth.md) · [Orchestrátor zachovaný zvlášť](oura-sber.md).

Tři celé moduly mají 27 definic. Tato reference obsahuje 26 funkcí; nová `je_nakonfigurovana` dostává nové stabilní ID, ostatní původní identity a bohaté významy se zachovávají. Přijaté `sync_oura_data` se nerozmnožuje a dřívější runtime evidence se nemění. Aktualizace 29. října je pouze statická: individuální čtení těl a skutečných callerů, bez nového SQL, HTTP, tokenového nebo pacientského případu.

## Obsah

- [`latest_oura_measurement_at`](#symbol-682620d207157fef).
- [`_fetch_all_pages`](#symbol-1dbcbd7be413001e).
- [`_is_legacy_readiness_score`](#symbol-5b9a6656a523f43d).
- [`_sync_zamkne_skore`](#symbol-3e3543ebdd7e5fc8).
- [`_zalohuj_historickou_pripravenost`](#symbol-7ed15726e1123a5b).
- [`_sync_sleep`](#symbol-4bd86b6560b9054e).
- [`_sync_daily_sleep`](#symbol-7685e9abfc691a15).
- [`_sync_readiness`](#symbol-249b5ccfc6967adc).
- [`_sync_heartrate`](#symbol-76219c9f29fa1b71).
- [`_sync_spo2`](#symbol-b78ffad92f154586).
- [`_parse_ts`](#symbol-1c1614ba651ed932).
- [`_safe_int`](#symbol-e64dcc13328e266e).
- [`_safe_float`](#symbol-87a8304d9e28dc04).
- [`_as_utc`](#symbol-7520183434b6febd).
- [`needs_reconnect`](#symbol-6627accd53f1cb72).
- [`_fernet`](#symbol-c7279037dc9280c9).
- [`_encrypt`](#symbol-d754cd99aa997c89).
- [`_decrypt`](#symbol-b4103414cb3dd25b).
- [`je_nakonfigurovana`](#symbol-92d906000f68b0ca).
- [`get_authorize_url`](#symbol-69d30dbfa15e0241).
- [`exchange_code`](#symbol-0d12c349682de8b9).
- [`get_valid_token`](#symbol-c4ce0a6c584ce5a2).
- [`disconnect`](#symbol-5308e218aff072cb).
- [`hash_state`](#symbol-e9344e51224d8e15).
- [`create_state`](#symbol-f23d92bf28f5977a).
- [`consume_state`](#symbol-52bdf5bfcae990cc).

<a id="symbol-682620d207157fef"></a>
### `latest_oura_measurement_at`

**ID:** `SYMBOL-682620d207157fef` · **Umístění:** `backend/services/oura_sync_service.py:223` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
async def latest_oura_measurement_at(
    db: AsyncSession, user_id: int, now: datetime,
) -> Optional[datetime]:
```

Najde nejnovější měřicí čas Oury, aby přepis starých řádků neznamenal nový pokrok.

**Vstupy:** AsyncSession db, int user_id, datetime now; OuraHeartrate a OuraDailySleep.

**Výsledek:** Optional[datetime] v aware UTC nebo None.

**Postup a pravidla:** Dva MAX dotazy filtrují user_id a column<=now nad HR.timestamp a sleep.bedtime_end. Datetime bez pásma označí UTC, kandidáty převede do UTC a vybere maximum. Readiness ani created_at nejsou kotva.

**Vedlejší účinky:** Dvě DB čtení.

**Chyby a limity:** Bez kandidátů None. DB chyby propagují; orchestrátor je zvlášť zachytí jako selhání observability.

**Volající:** sync_oura_data po commitu.

**Závislosti:** SQLAlchemy func.max; OuraHeartrate.timestamp; OuraDailySleep.bedtime_end.

**Čas a souběh:** Budoucí měření se nepočítá do kotvy, funkce je ale nemaže. Dvě SELECT zde nejsou zamčený společný snapshot.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-1dbcbd7be413001e"></a>
### `_fetch_all_pages`

**ID:** `SYMBOL-1dbcbd7be413001e` · **Umístění:** `backend/services/oura_sync_service.py: 252` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
async def _fetch_all_pages(
    client: httpx.AsyncClient,
    endpoint: str,
    headers: dict,
    params: dict,
) -> tuple[list, Optional[str]]:
```

Načte stránkovanou denní kolekci a rozliší konec, HTTP chybu, neplatnou strukturu a cursor cyklus.

**Vstupy:** httpx.AsyncClient client, str endpoint, dict headers a params; MAX_PAGES=50.

**Výsledek:** tuple[list, Optional[str]]: dict položky a None nebo http_N, invalid_collection, pagination_token_loop, pagination_limit.

**Postup a pravidla:** Kopíruje query. Každá nejvýše 50 GET stránka musí mít HTTP 200 a dict body s list data. Přidá pouze dict položky. Nepravdivý next_token končí; pravdivý neřetězcový nebo již viděný token vrací chybu; jinak původní params doplní tokenem.

**Vedlejší účinky:** Sekvenční HTTP GET a varování pro cyklus/strop.

**Chyby a limity:** HTTP nebo strukturální návratová chyba zachová dříve nasbírané položky. Transportní výjimku a chybu JSON nechá uniknout; akumulovaný seznam pak callerovi nevrátí. Žádný 429 backoff nebo Retry-After.

**Volající:** _sync_sleep, _sync_daily_sleep, _sync_readiness a _sync_spo2.

**Závislosti:** OURA_BASE; MAX_PAGES; httpx GET.

**Čas a souběh:** Cursor žije pouze v jednom volání; pro pokračování po restartu se neukládá. Padesátá stránka s dalším tokenem znamená pagination_limit.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-5b9a6656a523f43d"></a>
### `_is_legacy_readiness_score`

**ID:** `SYMBOL-5b9a6656a523f43d` · **Umístění:** `backend/services/oura_sync_service.py:292` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
def _is_legacy_readiness_score(rec) -> bool:
```

Rozpozná staré číslo připravenosti v poli skóre spánku podle zachovaných raw údajů.

**Vstupy:** rec s možnými atributy score_legacy_readiness, score a raw_json.

**Výsledek:** bool.

**Postup a pravidla:** Nenull záloha nebo score=None vrací False. raw_json.readiness musí být dict; pak porovná _safe_int(readiness.score)==rec.score.

**Vedlejší účinky:** Žádný zápis.

**Chyby a limity:** Rovnost je heuristika původu. Nové skutečné sleep score se může náhodně rovnat readiness. OverflowError konverze nebo neočekávané atributové chyby vlastní catch nemají.

**Volající:** _sync_zamkne_skore; _kandidati v jednorázovém skriptu oprava_oura_skore_spanku.py:99, 109, který zde nebyl spuštěn.

**Závislosti:** getattr; _safe_int; raw JSON readiness.

**Čas a souběh:** Sama neposuzuje created_at cutover. Nelze ji zaměnit se synchronizačním zámkem.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-3e3543ebdd7e5fc8"></a>
### `_sync_zamkne_skore`

**ID:** `SYMBOL-3e3543ebdd7e5fc8` · **Umístění:** `backend/services/oura_sync_service.py:329` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
def _sync_zamkne_skore(rec) -> bool:
```

Omezí historický zámek skóre na staré řádky před pevnou mezí implementace.

**Vstupy:** rec; _LEGACY_SCORE_CUTOVER=2026-09-27T18:37:00+00:00.

**Výsledek:** bool.

**Postup a pravidla:** Je-li created_at datetime, naivní označí UTC; created_at>=cutover vrací False. Jinak použije _is_legacy_readiness_score. Bez created_at zachová toto rozpoznání.

**Vedlejší účinky:** Žádný zápis.

**Chyby a limity:** Cutover je historická konstanta kódu; tento blok nezávisle nedoložil skutečné nasazení v daný okamžik.

**Volající:** _sync_sleep a _sync_daily_sleep při nalezení existujícího řádku v DB.

**Závislosti:** _LEGACY_SCORE_CUTOVER; _is_legacy_readiness_score.

**Čas a souběh:** Nenull záloha z předchozího běhu následný sync odemkne přes _is_legacy_readiness_score.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-7ed15726e1123a5b"></a>
### `_zalohuj_historickou_pripravenost`

**ID:** `SYMBOL-7ed15726e1123a5b` · **Umístění:** `backend/services/oura_sync_service.py:351` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
def _zalohuj_historickou_pripravenost(rec) -> None:
```

Uchová staré číslo před změnou raw_json a pozdějším přepsáním skóre.

**Vstupy:** rec se score a volitelným score_legacy_readiness.

**Výsledek:** None; mutovaný ORM objekt.

**Postup a pravidla:** Pouze když záloha není vyplněna, nastaví score_legacy_readiness=rec.score. Existující zálohu nepřepíše.

**Vedlejší účinky:** ORM mutace v paměti; samostatný commit neprovádí.

**Chyby a limity:** Sama neposuzuje historický původ. Správný řádek musí předem určit caller přes zámek.

**Volající:** _sync_sleep:461 a _sync_daily_sleep:536.

**Závislosti:** _sync_zamkne_skore v calleru; OuraDailySleep.score_legacy_readiness.

**Čas a souběh:** Legacy set blokuje přepis v nynějším běhu; nenull záloha umožní přepis v dalším.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-4bd86b6560b9054e"></a>
### `_sync_sleep`

**ID:** `SYMBOL-4bd86b6560b9054e` · **Umístění:** `backend/services/oura_sync_service.py:374` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
async def _sync_sleep(
    client: httpx.AsyncClient,
    db: AsyncSession,
    user_id: int,
    headers: dict,
    start_date: str,
    end_date: str,
    sleep_by_day: Optional[dict] = None,
    legacy_score_days: Optional[set] = None,
) -> tuple[int, Optional[str]]:
```

Přenese detail spánku do jednoho řádku za uživatele a den a sdílí jej s dalšími kategoriemi.

**Vstupy:** client, db, user_id, headers, start_date, end_date; volitelné sleep_by_day a legacy_score_days. Trvání jsou sekundy; tep, HRV a teplotní pole přenáší bez jednotkových převodů.

**Výsledek:** tuple[count, Optional[str]]; na úspěšném konci count=len(sdílené mapy), nejde o počet nových INSERTů.

**Postup a pravidla:** Načte sleep. Pro den použije mapu, DB nebo nový ORM řádek. Před změnou raw_json případně vyznačí legacy den a vytvoří zálohu. Detail přepíše jen pro type=long_sleep nebo duration>=dosavadní duration; None ponechá předchozí pole. Skóre z readiness zde nezapisuje.

**Vedlejší účinky:** HTTP, ORM add a mutace, sdílená mapa/legacy set, logy; bez commitu.

**Chyby a limity:** Chybějící day přeskočí. Neplatné datum nebo readiness=None může catch ukončit pro celou kategorii. Count nastavuje až na konci, takže již provedené mutace při výjimce nemusí odpovídat vrácené nule. DB chyba zde nemá rollback.

**Volající:** sync_oura_data jako první datová kategorie.

**Závislosti:** _fetch_all_pages; _parse_ts; _safe_int/_safe_float; legacy helpery; OuraDailySleep UNIQUE(user_id, date).

**Čas a souběh:** Mapa brání opakovanému add při autoflush=False. Přesná OR podmínka závisí na pořadí: pozdější delší session může přepsat dříve vybraný long_sleep. Absolutní prioritu hlavního spánku model neukládá.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-7685e9abfc691a15"></a>
### `_sync_daily_sleep`

**ID:** `SYMBOL-7685e9abfc691a15` · **Umístění:** `backend/services/oura_sync_service.py:483` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
async def _sync_daily_sleep(
    client: httpx.AsyncClient,
    db: AsyncSession,
    user_id: int,
    headers: dict,
    start_date: str,
    end_date: str,
    sleep_by_day: Optional[dict] = None,
    legacy_score_days: Optional[set] = None,
) -> tuple[int, Optional[str]]:
```

Doplní skutečné skóre spánku z odděleného denního endpointu do existujícího řádku.

**Vstupy:** client, db, user_id, headers, start_date/end_date; sdílené sleep_by_day a legacy_score_days.

**Výsledek:** tuple[int, Optional[str]]; počet přiřazení score a chyba. Počet se nepřičítá do veřejného results.sleep.

**Postup a pravidla:** Načte daily_sleep, převede day a score přes _safe_int, přijme 0..100. Najde mapu/DB; při DB zámku přidá legacy den a zálohu. Bez řádku nebo u legacy dne přeskočí a loguje; jinak zapíše score a zvýší count.

**Vedlejší účinky:** HTTP, ORM skóre/záloha, sdílený legacy set a logy; bez commitu.

**Chyby a limity:** Předvyplněný mapový řádek zámek znovu nekontroluje; běžný caller proto sdílí také legacy set. Neplatné datum ukončí kategorii. Konverze int může oříznout zlomkové číslo.

**Volající:** sync_oura_data po detailu spánku.

**Závislosti:** _fetch_all_pages; _safe_int; _sync_zamkne_skore; _zalohuj_historickou_pripravenost.

**Čas a souběh:** V nynějším legacy běhu se záloha vytvoří a score zůstane; následující běh jej smí obnovit. Opakovaný den může počet zvýšit vícekrát.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-249b5ccfc6967adc"></a>
### `_sync_readiness`

**ID:** `SYMBOL-249b5ccfc6967adc` · **Umístění:** `backend/services/oura_sync_service.py:560` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
async def _sync_readiness(
    client: httpx.AsyncClient,
    db: AsyncSession,
    user_id: int,
    headers: dict,
    start_date: str,
    end_date: str,
) -> tuple[int, Optional[str]]:
```

Přenese denní připravenost a její příspěvky do samostatného denního řádku uživatele.

**Vstupy:** client, db, user_id, headers a datumové start_date/end_date.

**Výsledek:** tuple[int, Optional[str]]; počet zpracovaných položek s platným datem, včetně opakovaných dnů.

**Postup a pravidla:** Načte daily_readiness, převede den a contributors. _seen_days drží jednou nalezený nebo vytvořený řádek. Existující row mění jen nonNone hodnotami; nový row vloží s vals včetně None. Do mapy uloží row a přičte count.

**Vedlejší účinky:** HTTP, ORM add/mutace a logy; bez commitu.

**Chyby a limity:** Score nemá kontrolu 0..100. contributors=None, neplatné datum a konverzní OverflowError mohou ukončit kategorii s dosavadním count. DB selhání nemusí být commitovatelný partial.

**Volající:** sync_oura_data po sleep score.

**Závislosti:** _fetch_all_pages; _safe_int/_safe_float; OuraDailyReadiness UNIQUE(user_id, date).

**Čas a souběh:** Mapa chrání opakovaný den v jednom běhu při autoflush=False. Count není počet nových dnů nebo posun měřicí kotvy.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-76219c9f29fa1b71"></a>
### `_sync_heartrate`

**ID:** `SYMBOL-76219c9f29fa1b71` · **Umístění:** `backend/services/oura_sync_service.py:643` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
async def _sync_heartrate(
    client: httpx.AsyncClient,
    db: AsyncSession,
    user_id: int,
    headers: dict,
    start_datetime: str,
    end_datetime: str,
) -> tuple[int, Optional[str]]:
```

Průběžně načítá stránky tepu a přidává body, které nenajde v DB podle uživatele a timestamp.

**Vstupy:** client, db, user_id, headers; start_datetime/end_datetime jsou již vytvořené UTC ISO hranice. bpm je číselný počet tepů za minutu.

**Výsledek:** tuple[int, Optional[str]]; count je počet db.add, nikoli zaručeně commitnutých bodů.

**Postup a pravidla:** Vlastní smyčka nejvýše 50 GET stránek. Převede timestamp a bpm, nepravdivé hodnoty přeskočí. SELECT id podle user/timestamp najde duplicitu, jinak add s bpm/source. Pravdivý next_token vyvolá další stránku.

**Vedlejší účinky:** HTTP, DB lookupy, ORM add a logy; bez commitu.

**Chyby a limity:** Nestřeží strukturu kolekce ani typ/cyklus cursoru jako daily helper. Vyčerpaných 50 stránek pouze zaloguje a vrátí error=None. Transportní, parsovací nebo DB výjimka vrátí dosavadní count a text. Záporné nenulové bpm projde.

**Volající:** sync_oura_data před SpO2.

**Závislosti:** MAX_PAGES; OURA_BASE/heartrate; _parse_ts/_safe_int; OuraHeartrate UNIQUE(user_id, timestamp).

**Čas a souběh:** Nemá mapu již přidaných timestamp ani flush. Při autoflush=False proto může opakovaný bod ve stejném běhu projít SELECT a UNIQUE selhat až při commitu. Existující timestamp neobnovuje bpm/source.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-b78ffad92f154586"></a>
### `_sync_spo2`

**ID:** `SYMBOL-b78ffad92f154586` · **Umístění:** `backend/services/oura_sync_service.py:717` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
async def _sync_spo2(
    client: httpx.AsyncClient,
    db: AsyncSession,
    user_id: int,
    headers: dict,
    start_date: str,
    end_date: str,
    sleep_by_day: Optional[dict] = None,
) -> tuple[int, Optional[str]]:
```

Připojí denní průměr SpO2 ke spánkovému řádku stejného dne.

**Vstupy:** client, db, user_id, headers, start_date/end_date; volitelné sleep_by_day. spo2_percentage.average nebo skalár převede na float bez přepočtu procent.

**Výsledek:** tuple[int, Optional[str]]; počet přiřazených hodnot.

**Postup a pravidla:** Načte daily_spo2. Při http_401 bez přijatých dat loguje scope problém a vrátí 0, None. Jinak převede day a průměr, najde mapu nebo DB a zapíše spo2_average. Den bez spánkového řádku pouze počítá jako skipped.

**Vedlejší účinky:** HTTP, ORM mutace a varování. Spánkový řádek nevytváří a necommitne.

**Chyby a limity:** Nekontroluje rozsah 0..100 ani konečnost. První 401 záměrně nepřidá do errors; completed tak nedokazuje dostupné SpO2. Samotný HTTP 401 neprokazuje příčinu scope.

**Volající:** sync_oura_data po HR; společná mapa obsahuje i nynější neflushnuté sleep řádky.

**Závislosti:** _fetch_all_pages; _safe_float; OuraDailySleep; sleep_by_day.

**Čas a souběh:** Při pozdější 401 s již přijatými položkami data zpracuje a chybu zachová. Výjimky mají samostatný catch s dosavadním počtem.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-1c1614ba651ed932"></a>
### `_parse_ts`

**ID:** `SYMBOL-1c1614ba651ed932` · **Umístění:** `backend/services/oura_sync_service.py:807` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
def _parse_ts(val: Optional[str]) -> Optional[datetime]:
```

Pokusí se převést čas poskytovatele na datetime bez doplnění pásma.

**Vstupy:** Optional[str] val; každá nepravdivá hodnota vrací None.

**Výsledek:** Optional[datetime].

**Postup a pravidla:** Pro pravdivý vstup volá datetime.fromisoformat(val); ValueError a TypeError převádí na None.

**Vedlejší účinky:** Žádný.

**Chyby a limity:** Neposuzuje stáří, budoucnost nebo povinné pásmo. Parsovatelný naivní čas zůstane naivní.

**Volající:** _sync_sleep pro bedtime_start/end; _sync_heartrate pro timestamp.

**Závislosti:** Python datetime.fromisoformat.

**Čas a souběh:** Normalizaci měřicí kotvy vlastní jiný helper; tento parser nedokládá shodu externího pásma s UTC.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-e64dcc13328e266e"></a>
### `_safe_int`

**ID:** `SYMBOL-e64dcc13328e266e` · **Umístění:** `backend/services/oura_sync_service.py:816` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
def _safe_int(val) -> Optional[int]:
```

Převede nepovinné pole poskytovatele pomocí Python int.

**Vstupy:** val: None nebo vstup podporovaný int.

**Výsledek:** Optional[int].

**Postup a pravidla:** None ponechá None; jinak int(val), při ValueError nebo TypeError vrátí None.

**Vedlejší účinky:** Žádný.

**Chyby a limity:** Nekontroluje rozsah ani klinickou platnost. Bool převede na 1/0 a float ořízne. OverflowError například z nekonečna nezachytává.

**Volající:** Legacy rozpoznání; lowest HR; daily sleep score; readiness score; HR bpm.

**Závislosti:** Python int; lokální helper bez DB.

**Čas a souběh:** Neznámé číslo automaticky nenahrazuje nulou. Platná nula má další význam podle konkrétního calleru.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-87a8304d9e28dc04"></a>
### `_safe_float`

**ID:** `SYMBOL-87a8304d9e28dc04` · **Umístění:** `backend/services/oura_sync_service.py:825` · **SHA-256:** `4387a3aaaf486f27c297bd6bf9977b2c83616e8c7f4e0fe76c851219c1641baa`.

```python
def _safe_float(val) -> Optional[float]:
```

Převede nepovinné pole poskytovatele pomocí Python float.

**Vstupy:** val: None nebo vstup podporovaný float.

**Výsledek:** Optional[float].

**Postup a pravidla:** None ponechá None; jinak float(val), při ValueError nebo TypeError vrátí None.

**Vedlejší účinky:** Žádný.

**Chyby a limity:** Neodmítá NaN ani nekonečno a neposuzuje rozsah. Bool se převede na 1.0/0.0. Není to obecná sanitizace dat.

**Volající:** Detail spánku, teploty, HRV, readiness contributors a SpO2.

**Závislosti:** Python float.

**Čas a souběh:** Neprovádí převod jednotek ani zaokrouhlení; použitelnost čísla závisí na dalším spotřebiteli.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-7520183434b6febd"></a>
### `_as_utc`

**ID:** `SYMBOL-7520183434b6febd` · **Umístění:** `backend/services/oura_auth_service.py:39–44` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
def _as_utc(dt: datetime | None) -> datetime | None:
```

Označí naivní expiraci jako UTC pro diagnostiku připojení.

**Vstupy:** datetime | None dt.

**Výsledek:** datetime | None; aware hodnotu ponechá beze změny.

**Postup a pravidla:** None vrátí None; má-li dt tzinfo, vrátí dt, jinak replace(tzinfo=UTC).

**Vedlejší účinky:** Žádný.

**Chyby a limity:** Aware čas v jiném pásmu nepřevádí do UTC. Neopravuje parametr now předávaný reconnect helperu.

**Volající:** needs_reconnect.

**Závislosti:** datetime.timezone.utc.

**Čas a souběh:** Jde o interpretaci naivního času. get_valid_token tento helper před svým porovnáním expirace nepoužívá.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-6627accd53f1cb72"></a>
### `needs_reconnect`

**ID:** `SYMBOL-6627accd53f1cb72` · **Umístění:** `backend/services/oura_auth_service.py:47–55` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
def needs_reconnect(token: "OuraToken | None",
                    now: datetime | None = None) -> bool:
```

Vytvoří diagnostický příznak expirace starší než šest hodin.

**Vstupy:** OuraToken | None token; datetime | None now, výchozí now UTC; TOKEN_DEAD_GRACE=6 h.

**Výsledek:** bool; False bez tokenu nebo expires_at.

**Postup a pravidla:** Vrátí _as_utc(expires_at) < now - 6 h. Rovnost na hranici je False. Nezkouší refresh nebo ověření cloudu.

**Vedlejší účinky:** Žádný.

**Chyby a limity:** Samotný věk expirace nedokazuje spotřebovaný nebo definitivně neplatný refresh token; jde o vlastní heuristiku. is_active se zde nečte. Explicitní naivní now může způsobit TypeError.

**Volající:** Router Oura.status:304; tasks.sync_oura_fast:429; statistics._oura_token_dead:1104.

**Závislosti:** _as_utc; TOKEN_DEAD_GRACE.

**Čas a souběh:** Rychlý tik používá výsledek jako filtr šumu. Plný tik se o obnovu dál pokouší.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-c7279037dc9280c9"></a>
### `_fernet`

**ID:** `SYMBOL-c7279037dc9280c9` · **Umístění:** `backend/services/oura_auth_service.py:62–69` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
def _fernet() -> Fernet:
```

Zkonstruuje šifrovací objekt pro údaje připojení Oury.

**Vstupy:** Implicitní settings.cred_encryption_key; skutečná hodnota nebyla při dokumentování čtena.

**Výsledek:** cryptography.fernet.Fernet.

**Postup a pravidla:** Pokud klíč není pravdivý, vyhodí ValueError. String převede na bytes, jiný vstup předá konstruktoru Fernet.

**Vedlejší účinky:** Alokace objektu; žádný soubor nebo síť.

**Chyby a limity:** Chybějící a neplatný klíč znamená chybu; plaintext fallback neexistuje. Kryptografické a typové chyby mohou propagovat.

**Volající:** _encrypt a _decrypt.

**Závislosti:** settings.cred_encryption_key; Fernet.

**Čas a souběh:** Klíč nevytváří ani nerotuje. Objekt konstruuje při každém použití helperu.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-d754cd99aa997c89"></a>
### `_encrypt`

**ID:** `SYMBOL-d754cd99aa997c89` · **Umístění:** `backend/services/oura_auth_service.py:72–74` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
def _encrypt(plain: str) -> str:
```

Připraví token pro šifrované uložení.

**Vstupy:** str plain; implicitní Fernet klíč.

**Výsledek:** str ciphertext.

**Postup a pravidla:** plain.encode() → _fernet().encrypt(...) → decode().

**Vedlejší účinky:** Kryptografická operace v paměti.

**Chyby a limity:** Chyby klíče, typu nebo kódování propagují. Helper token samostatně neukládá a nevypisuje.

**Volající:** exchange_code; get_valid_token při obnově.

**Závislosti:** _fernet; Fernet.encrypt.

**Čas a souběh:** Za databázový commit zodpovídá caller. Ciphertext není porovnávací identita plaintext tokenu.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-b4103414cb3dd25b"></a>
### `_decrypt`

**ID:** `SYMBOL-b4103414cb3dd25b` · **Umístění:** `backend/services/oura_auth_service.py:77–83` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
def _decrypt(enc: str) -> str:
```

Rozšifruje uložený token těsně před použitím.

**Vstupy:** str enc ciphertext; implicitní Fernet klíč.

**Výsledek:** str plaintext přístupového nebo obnovovacího tokenu.

**Postup a pravidla:** _fernet().decrypt(enc.encode()).decode(). Jen InvalidToken po obecném chybovém logu převede na ValueError s řetězenou příčinou.

**Vedlejší účinky:** Kryptografická operace a případný log oura.token.decrypt_failed bez obsahu tokenu.

**Chyby a limity:** Chybějící nebo neplatný klíč, jiné typové a dekódovací chyby tímto catch nejsou potlačeny.

**Volající:** get_valid_token v rychlé větvi access i ve větvi obnovy.

**Závislosti:** _fernet; Fernet.decrypt; InvalidToken.

**Čas a souběh:** Rychlá access větev je mimo refresh try; stejná chyba dešifrování tam může propagovat, zatímco v obnově se mění na None.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-92d906000f68b0ca"></a>
### `je_nakonfigurovana`

**ID:** `SYMBOL-92d906000f68b0ca` · **Umístění:** `backend/services/oura_auth_service.py:86–92` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
def je_nakonfigurovana() -> bool:
```

Rozliší, zda má tento server základní dvojici údajů pro Oura OAuth.

**Vstupy:** Bez parametrů; čte `settings.oura_client_id` a `settings.oura_client_secret`.

**Výsledek:** Bool pravdivosti obou řetězců.

**Postup a pravidla:** Vrací `bool(client_id and client_secret)`. Hodnoty neořezává a jejich syntaktickou nebo poskytovatelskou platnost nekontroluje.

**Vedlejší účinky:** Žádné I/O ani log.

**Chyby a limity:** True není důkaz platného redirect URI, registrace klienta, šifrovacího klíče, sítě nebo nasazení. Whitespace-only řetězec je pravdivý.

**Volající:** Routerové konfigurační dependency, callback, status a `sync-if-stale`; modul `version-info` používá ekvivalentní booleovské pravidlo.

**Závislosti:** Globální instance settings.

**Čas a souběh:** Čte hodnoty instance načtené při startu procesu; změna prostředí bez nové instance se zde neprojeví.

**Kontrola:** Ruční čtení zdroje 29. října 2026; žádný import aplikace ani runtime.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-69d30dbfa15e0241"></a>
### `get_authorize_url`

**ID:** `SYMBOL-69d30dbfa15e0241` · **Umístění:** `backend/services/oura_auth_service.py:95–114` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
def get_authorize_url(state: str) -> str:
```

Sestaví autorizační adresu Oury s CSRF state a pevně požadovanými scopes.

**Vstupy:** str state; implicitní settings.oura_client_id a oura_redirect_uri.

**Výsledek:** str URL.

**Postup a pravidla:** urlencode parametrů client_id, redirect_uri, response_type=code, scope=daily heartrate spo2 personal, state; předřadí OURA_AUTHORIZE_URL.

**Vedlejší účinky:** Pouze řetězec; žádné HTTP.

**Chyby a limity:** Nevytváří state, neověřuje registraci klienta nebo přidělené scopes a neposílá PKCE code_challenge.

**Volající:** Router `oura_login:277` a `oura_login_url:293`.

**Závislosti:** urlencode; OURA_AUTHORIZE_URL; settings bez čtení tajných hodnot.

**Čas a souběh:** Platnost a jednorázovost state vlastní OAuth state služba. URL není potvrzením připojení.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-0d12c349682de8b9"></a>
### `exchange_code`

**ID:** `SYMBOL-0d12c349682de8b9` · **Umístění:** `backend/services/oura_auth_service.py:117–171` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
async def exchange_code(db: AsyncSession, user_id: int, code: str) -> OuraToken:
```

Vymění autorizační kód a uloží šifrované údaje jediného tokenového řádku uživatele.

**Vstupy:** AsyncSession db, int user_id, str code; konfigurační client id/secret a redirect URI.

**Výsledek:** OuraToken po commit a refresh; nevrací samostatný plaintext access token.

**Postup a pravidla:** AsyncClient s timeout=15 s pošle authorization_code. raise_for_status a JSON předcházejí DB lookupu. Expirace je now+expires_in, default 86400 s. Access zašifruje, při novém refresh jej také zašifruje; existující row obnoví včetně is_active=True. Nový row spoléhá na modelový default. Commit, refresh a info log.

**Vedlejší účinky:** Externí HTTP POST, ORM insert/update, commit a log.

**Chyby a limity:** HTTP/JSON, chybějící access_token, šifrovací a DB chyby propagují. Chybějící nový refresh ponechá u existujícího řádku starý; nový řádek v tomto případě šifruje prázdný text. Scopes nevaliduje.

**Volající:** Router `oura_callback:374` po spotřebování state; caller zachytává chybu a vrací HTML 400.

**Závislosti:** OURA_TOKEN_URL; OuraToken UNIQUE(user_id); _encrypt; httpx.

**Čas a souběh:** Nemá tokenový zámek nebo atomickou vazbu externí výměny s DB. Kód a state již mohou být spotřebovány, i když pozdější uložení selže.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-c4ce0a6c584ce5a2"></a>
### `get_valid_token`

**ID:** `SYMBOL-c4ce0a6c584ce5a2` · **Umístění:** `backend/services/oura_auth_service.py:174–238` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
async def get_valid_token(db: AsyncSession, user_id: int) -> str | None:
```

Vrátí přístupový token nebo se pokusí o obnovu a vynucuje is_active bránu sběru.

**Vstupy:** AsyncSession db, int user_id; uložený OuraToken a now UTC.

**Výsledek:** str plaintext access token nebo None.

**Postup a pravidla:** Bez řádku či při is_active=False vrátí None. Expiry>now+5 min použije decrypt access. Jinak v try rozšifruje refresh a odešle POST s timeout=15 s. Jen HTTP 200 uloží šifrovaný access, případný nový refresh, expiry z původního now a updated_at, commitne a vrátí access. Ostatní kódy loguje a vrátí None.

**Vedlejší účinky:** DB čtení, případný HTTP POST, ORM update/commit a logy.

**Chyby a limity:** První DB lookup, porovnání případné naivní expirace a dešifrování platného access jsou mimo refresh try a jejich chyby propagují. Refresh try chytá Exception a vrací None; session sám nerollbackuje.

**Volající:** sync_oura_data před načtením kategorií.

**Závislosti:** OuraToken; _decrypt/_encrypt; OURA_TOKEN_URL; httpx; is_active.

**Čas a souběh:** Nemá per-user zámek, SELECT FOR UPDATE nebo optimistickou verzi proti souběžné jednorázové obnově. Po 401 datové kategorie token automaticky znovu neobnovuje.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-5308e218aff072cb"></a>
### `disconnect`

**ID:** `SYMBOL-5308e218aff072cb` · **Umístění:** `backend/services/oura_auth_service.py:241–250` · **SHA-256:** `fd48fc4d7cd0ee8ebf57e1fec80cda21597cf4a16f9a402ff5875dbc6d5eecd7`.

```python
async def disconnect(db: AsyncSession, user_id: int) -> None:
```

Odstraní místní tokenový řádek Oury pro uživatele.

**Vstupy:** AsyncSession db, int user_id.

**Výsledek:** None.

**Postup a pravidla:** Vyhledá userId; existuje-li řádek, await delete, commit a info log. Bez řádku nic dalšího necommitne.

**Vedlejší účinky:** DB DELETE tokenu a log.

**Chyby a limity:** DB chyby propagují. Nevolá vzdálené revoke, nemaže zdravotní historii, OAuth state ani paměť _last_sync_ts.

**Volající:** Router `oura_disconnect:455`.

**Závislosti:** OuraToken; AsyncSession.delete/commit.

**Čas a souběh:** Opakování bez řádku je prázdné; není zde zámek proti doběhnutí souběžného syncu.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-e9344e51224d8e15"></a>
### `hash_state`

**ID:** `SYMBOL-e9344e51224d8e15` · **Umístění:** `backend/services/oauth_state_service.py:53` · **SHA-256:** `ed071cabab8600e950e2f841a3fc2fbbb7b3353c154ab1e892c32b87f722f97c`.

```python
def hash_state(state: str) -> str:
```

Vytvoří deterministický otisk náhodného OAuth state pro indexovací lookup.

**Vstupy:** str state v UTF-8.

**Výsledek:** str SHA-256 hex délky 64 znaků.

**Postup a pravidla:** hashlib.sha256(state.encode(utf-8)).hexdigest().

**Vedlejší účinky:** Žádný DB nebo síťový zápis.

**Chyby a limity:** Neověřuje entropii, formát nebo délku; nejde o generátor state. Typové a kódovací chyby propagují.

**Volající:** create_state při uložení a consume_state při hledání.

**Závislosti:** hashlib.sha256.

**Čas a souběh:** Nesolený hash zde pracuje s náhodnou hodnotou, ne s heslem. Plaintext k redirectu vydává create_state.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-f23d92bf28f5977a"></a>
### `create_state`

**ID:** `SYMBOL-f23d92bf28f5977a` · **Umístění:** `backend/services/oauth_state_service.py:60` · **SHA-256:** `ed071cabab8600e950e2f841a3fc2fbbb7b3353c154ab1e892c32b87f722f97c`.

```python
async def create_state(
    db: AsyncSession, user_id: int, provider: str,
    ttl: timedelta = DEFAULT_TTL,
) -> str:
```

Vydá jednorázový OAuth state a uloží jeho hash s identitou a expirací.

**Vstupy:** AsyncSession db, int user_id, str provider, timedelta ttl default 10 min.

**Výsledek:** str plaintext state pro redirect.

**Postup a pravidla:** Zachytí now UTC, smaže všechny expirace<now napříč providery, vygeneruje secrets.token_urlsafe(32), přidá hash/provider/user/now+ttl a commitne.

**Vedlejší účinky:** DB DELETE prošlých + INSERT a commit; náhodná hodnota v paměti.

**Chyby a limity:** Chyby propagují; TTL/provider/user nevaliduje. Router teprve po rollbacku volí vlastní podepsaný fallback. Platnost 10 min není důkaz fyzického úklidu přesně při expiraci.

**Volající:** Router `_create_state:150`; `hash_state`.

**Závislosti:** OAuthState; secrets.token_urlsafe(32); hash_state; DEFAULT_TTL.

**Čas a souběh:** Úklid se provádí při novém vydání; periodický sweeper v tomto modulu není. Skutečný DB commit se v dokumentačním bloku nevykonával.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


<a id="symbol-52bdf5bfcae990cc"></a>
### `consume_state`

**ID:** `SYMBOL-52bdf5bfcae990cc` · **Umístění:** `backend/services/oauth_state_service.py:85` · **SHA-256:** `ed071cabab8600e950e2f841a3fc2fbbb7b3353c154ab1e892c32b87f722f97c`.

```python
async def consume_state(
    db: AsyncSession, state: str, provider: str,
) -> int | None:
```

Jednorázově spotřebuje odpovídající OAuth state a vrátí identitu pouze před expirací.

**Vstupy:** AsyncSession db, str state, str provider.

**Výsledek:** int user_id nebo None.

**Postup a pravidla:** Prázdný vstup nebo len<32 vrátí None bez SQL. DELETE WHERE hash+provider RETURNING user, expires; commit. Chybí-li řádek nebo expirace, None. Naivní expiraci označí UTC; expires<=now vrátí None, jinak user.

**Vedlejší účinky:** DB DELETE a commit také pro nalezený prošlý state; varování při expiraci.

**Chyby a limity:** Jiný provider nebo neexistující hash nic nesmaže. DB chyby propagují; router po rollbacku zkusí pouze podepsaný fallback, který sám ověří.

**Volající:** Router `_pop_state_user_id:166` před výměnou kódu.

**Závislosti:** OAuthState; hash_state; _MIN_STATE_LEN=32; AsyncSession.execute/commit.

**Čas a souběh:** DELETE RETURNING vyjadřuje jednorázovost jednou DB větou. Expirace se posuzuje až po commitnutém smazání; skutečný souběh zde nebyl vykonán.

**Kontrola:** konkrétní tělo a volající přezkoumané 24. října 2026; AST bez syntaktických chyb. Nový runtime/SQL nebo služba se nespouštěly.

**Kontext:** [načítání, tokeny, state a pravidla dostupnosti](../../technika/oura-provider-auth.md).


