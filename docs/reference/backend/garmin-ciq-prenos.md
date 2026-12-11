# Garmin CIQ — reference přenosu a zobrazení

[Reference](../README.md) · [Výklad přenosu](../../technika/garmin-ciq-prenos.md)

Reference přenosu a zobrazení obsahuje **40 položek**, včetně konstanty filtru historie. Párování a [serverová řada/delta](garmin-cifernik-server.md) mají samostatné referenční části. Původních 142 kontrol a pozdějších 64 případů má vlastní datovaný zdrojový rozsah. Aktuální změna volitelného filtru historie je doložena samostatným statickým čtením; nový běh aplikace, HTTP, skutečných hodinek ani PostgreSQL zde není.

## Modul `backend/routers/garmin_ciq.py`

<a id="symbol-9a2e3afc4c5a67d3"></a>
### `GarminCIQDataRequest`

**ID:** `SYMBOL-9a2e3afc4c5a67d3` · **Umístění:** `backend/routers/garmin_ciq.py:130`

```python
GarminCIQDataRequest(BaseModel)
```

Přijímá jeden starší push čtyř základních metrik.

**Vstupy, výsledek, účinky a meze:** Pět nepovinných int/null polí: heart_rate, body_battery, stress, steps, timestamp. Bez ge/le a bez časových mezí; neaplikuje limity nového batch. Pydantic provádí svou konverzi typu, ne klinickou validaci. Chybějící metrika se ukládá jako null při vložení, při konfliktu původní neprázdnou hodnotu zachová.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-690c016d2622c21f"></a>
### `receive_ciq_data`

**ID:** `SYMBOL-690c016d2622c21f` · **Umístění:** `backend/routers/garmin_ciq.py:149`

```python
receive_ciq_data(data: GarminCIQDataRequest, current_user=Depends(get_current_user_device), db: AsyncSession=Depends(get_db))
```

Uloží kompatibilní push ze staršího widgetu.

**Vstupy, výsledek, účinky a meze:** Přístup přes get_current_user_device. Kladný timestamp interpretuje v Unix sekundách UTC, jinak použije now. Sdílený upsert podle user_id/timestamp uchová nepředané metriky, potom commit a status saved/ISO timestamp. Nemá batch rozsahy, věkové meze ani ochranu převodu extrémního kladného času; izolovaně záporný tep a stress 200 uloženy, obří timestamp vyvolal OverflowError. Skutečná autentizace v nosiči nahrazena.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-6db2e8585ab758cf"></a>
### `_as_utc_dt`

**ID:** `SYMBOL-6db2e8585ab758cf` · **Umístění:** `backend/routers/garmin_ciq.py:240`

```python
_as_utc_dt(dt: datetime) -> datetime
```

Označí naivní čas z databáze za UTC.

**Vstupy, výsledek, účinky a meze:** Aware datetime vrátí beze změny; naivní pouze doplní tzinfo UTC bez posunu. Neřeší None ani lokálně uložený naivní čas. Pomáhá čtení SQLite, produkční DateTime je timezone-aware.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-0a9ced175d4a661f"></a>
### `_latest_samples_per_metric`

**ID:** `SYMBOL-0a9ced175d4a661f` · **Umístění:** `backend/routers/garmin_ciq.py:245`

```python
_latest_samples_per_metric(db: AsyncSession, user_id: int, metrics, *, since: datetime) -> Dict[str, tuple[datetime, float]]
```

Najde poslední vzorek každé z požadovaných metrik napříč zařízeními účtu.

**Vstupy, výsledek, účinky a meze:** Prázdný seznam → prázdný slovník bez SQL. První dotaz vrátí MAX(timestamp) podle metriky od since včetně; pro každou nalezenou metriku samostatný dotaz vybere value pro nejvyšší id na tomtéž čase. Jde o jeden plus N dotazů, nikoli dva celkem, jak zjednodušuje docstring. Neomezuje horní čas. None hodnoty vynechá, nulu ponechá. Výsledek čas UTC/hodnota.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-838404524a49a373"></a>
### `_metric_value`

**ID:** `SYMBOL-838404524a49a373` · **Umístění:** `backend/routers/garmin_ciq.py:290`

```python
_metric_value(raw, decimals: int)
```

Připraví přesnost čísla pro dashboard.

**Vstupy, výsledek, účinky a meze:** None zachová. Při decimals<=0 float převede přes round a int; jinak round(float,decimals). Python zaokrouhluje přesné poloviny k sudému. Nekontroluje konečnost čísla nebo kompatibilitu typu a výjimku neobsluhuje; jde o čtenářské zaokrouhlení, ne validaci vstupu.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-08d0c7f36fb01ee0"></a>
### `_dashboard_metrics`

**ID:** `SYMBOL-08d0c7f36fb01ee0` · **Umístění:** `backend/routers/garmin_ciq.py:298`

```python
_dashboard_metrics(db: AsyncSession, user_id: int, *, since: datetime, now: datetime, legacy: Dict[str, tuple[datetime, Any]]) -> Dict[str, Dict[str, Any]]
```

Sestaví všech jedenáct polí pro volitelné sloty mobilního dashboardu.

**Vstupy, výsledek, účinky a meze:** Čtyři historické metriky bere z dodaného legacy slovníku, sedm ostatních z posledních vzorků. Každá má value, measured_at, age_seconds, unit, kind. Chybění = null u hodnoty i času/stáří, nula zůstává měřením. Budoucí timestamp má stáří 0, dech se zaokrouhlí na desetinu, jiné na celé. Kind neurčuje čerstvost; day_total ze včerejšího vzorku tu není automaticky vymazán podle půlnoci.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-5c8ff8db5614e1a1"></a>
### `_latest_per_metric`

**ID:** `SYMBOL-5c8ff8db5614e1a1` · **Umístění:** `backend/routers/garmin_ciq.py:331`

```python
_latest_per_metric(db: AsyncSession, user_id: int, *, since: datetime) -> Dict[str, tuple[datetime, int, str]]
```

Čte samostatně poslední neprázdný tep, Body Battery, stres a kroky.

**Vstupy, výsledek, účinky a meze:** Čtyři SQL dotazy podle uživatele, non-null sloupce a timestamp>=since, sestupně po čase limit 1. Vrátí dictionary sloupec→(timestamp,value,source). Nula není absence. Nevybírá jeden společný řádek, neomezuje čas shora a není vázaný na device_id, které kompatibilní tabulka vůbec nemá.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-57219d489f4a3b51"></a>
### `get_latest_ciq`

**ID:** `SYMBOL-57219d489f4a3b51` · **Umístění:** `backend/routers/garmin_ciq.py:400`

```python
get_latest_ciq(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí poslední známé metriky pro telefon s vlastním stářím.

**Vstupy, výsledek, účinky a meze:** Uživatelský JWT. Hledá čtyři historické metriky v48h; timestamp odpovědi je nejnovější z nich. Plochá pole ponechá jen do 60min od tohoto času, blok metrics uchová vlastní časy všech nalezených. Přidá všech 11 dashboard_metrics a dashboard_metrics_as_of=now. Bez historických metrik v okně načte jediný poslední kompatibilní řádek bez věkové meze. Není-li vůbec, vrátí 404 před hledáním ostatních sedmi metrik — i když jsou v samples čerstvé. Neprovádí commit.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-e7a393ddd7965fe2"></a>
### `GarminCIQReadingResponse`

**ID:** `SYMBOL-e7a393ddd7965fe2` · **Umístění:** `backend/routers/garmin_ciq.py:483`

```python
GarminCIQReadingResponse(BaseModel)
```

Přenáší historický řádek kompatibilních metrik.

**Vstupy, výsledek, účinky a meze:** Povinný datetime timestamp a čtyři nepovinné int/null hodnoty; from_attributes dovoluje čtení ORM. Neobsahuje device_id, source ani ostatní metriky batch. Jedna řádka může mít pouze jednu neprázdnou metriku, což musí respektovat graf.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-341750edf0f576ff"></a>
### `HISTORY_METRICS`

**ID:** `SYMBOL-341750edf0f576ff` · **Umístění:** `backend/routers/garmin_ciq.py:480`

```python
HISTORY_METRICS = ("heart_rate", "body_battery", "stress", "steps")
```

Vyjmenovává čtyři názvy metrik, které lze zvolit jako filtr kompatibilní historie. Nemá vstup, vrací pevnou tuple při čtení konstanty a sama nic nefiltruje ani nezapisuje. Není seznamem všech jedenácti raw metrik. Veřejný požadavek validuje samostatný `Literal` ve vedlejším handleru; změna konstanty sama nezmění povolené hodnoty HTTP. Staticky přečtený test1967 porovnává shodu obou seznamů a existenci polí odpovědi. Test nebyl při tvorbě dokumentace spuštěn.

**Souvislosti:** [API historie](../../api/operace/garmin_ciq.md#api-33215443e13e51a8) · [Přenos a význam polí](../../technika/garmin-ciq-prenos.md).

<a id="symbol-f9b2a6ad524a36cb"></a>
### `get_garmin_ciq_history`

**ID:** `SYMBOL-f9b2a6ad524a36cb` · **Umístění:** `backend/routers/garmin_ciq.py:504–521`

```python
get_garmin_ciq_history(hours: int=Query(default=24, ge=1, le=168), metric: Optional[Literal["heart_rate", "body_battery", "stress", "steps"]]=Query(default=None), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí historii kompatibilních čtyř metrik přihlášeného účtu za 1–168 hodin; volitelně vybere jen řádky, ve kterých jedna zadaná metrika není NULL.

**Vstupy a čas:** hours je počet předchozích hodin, integer 1–168 včetně, výchozí 24. metric je nepovinný přesný řetězec heart_rate, body_battery, stress nebo steps; None vynechává filtr. current_user a db dodává FastAPI. Dolní čas se odvozuje od UTC nyní.

**Výsledek a postup:** Vzestupně časově řazený seznam ORM GarminRealtimeReading; FastAPI jej serializuje do List[GarminCIQReadingResponse]. Prázdný seznam je řádný úspěch 200. metric vybírá řádky s neprázdnou hodnotou, neodstraňuje ostatní pole. Nula vybrané metriky projde, NULL nikoli. Jeden await db.execute SELECT. Účet je current_user.id, timestamp>=now−hours včetně; při metric přibude příslušný sloupec IS NOT NULL. Bez vlastního zápisu, commitu, agregace nebo změny zdravotního výpočtu.

**Chyby, opakování a meze:** HTTP validace FastAPI vrátí 422 pro jinou hodnotu metric (včetně prázdné, jiného case a textu null), neplatný typ hours nebo hours mimo 1–168. Přímé volání Python funkce tuto validaci nedělá a má metric předat explicitně (None pro nefiltrovanou větev), jinak zůstane Query objekt. Dotaz nemá horní mez času, stránkování, limit počtu ani sekundární řazení při shodném čase. Společná autentizace a DB mohou odmítnout/selhat. Nejde o všechny raw metriky ani filtr instalace. Opakovaný dotaz nic nezapisuje; vrácený seznam může ovlivnit posun nyní a později přijaté vzorky.

**Volající a návaznosti:** Registrovaný GET /api/v1/garmin-ciq/history přes backend/main.py. Čte kompatibilní čtyřsloupcovou GarminRealtimeReading; datový kontrakt GarminCIQReadingResponse má timestamp a všechny čtyři metriky. Mobilní GarminDashboardPage._fetchGarminHistory aktuálně posílá pouze hours, proto používá nefiltrovanou větev. HISTORY_METRICS je popisná tuple; vykonávanou validaci dělá samostatný Literal, nikoli iterace konstanty.

**Příklad a ověření:** [Syntetické filtrování nulového a chybějícího stresu](../../api/operace/garmin_ciq.md#api-33215443e13e51a8). Aktuální handler a související kontrakt byly ručně staticky přečteny 29. října 2026. Nový filtr nebyl vykonán; staré izolované runtime důkazy platí jen pro své historické zdroje. Nemění výpočet IOB, glykémie, alarm ani návrh dávky.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-0fde2dc53c4b877e"></a>
### `DeviceContext`

**ID:** `SYMBOL-0fde2dc53c4b877e` · **Umístění:** `backend/routers/garmin_ciq.py:1052`

```python
DeviceContext(BaseModel)
```

Nese ověřeného uživatele a identitu z tokenu.

**Vstupy, výsledek, účinky a meze:** Pydantic user:object povinný, jti/token_device_id nepovinné string/null, arbitrary_types_allowed. Obsah se předává mezi autentizační závislostí a handlery; není veřejný JSON request a samotná konstrukce objektu podpis neověřuje.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-eae849590ad161dd"></a>
### `get_device_context`

**ID:** `SYMBOL-eae849590ad161dd` · **Umístění:** `backend/routers/garmin_ciq.py:1062`

```python
get_device_context(credentials: Optional[HTTPAuthorizationCredentials]=Depends(bearer_scheme), db: AsyncSession=Depends(get_db)) -> DeviceContext
```

Připraví kontext pro komunikaci widgetu.

**Vstupy, výsledek, účinky a meze:** Chybějící credentials→401 token_invalid s WWW-Authenticate Bearer. Nejdřív AuthService.get_current_user_from_token s allow_device_token=True, teprve potom znovu verify_access_token a čtení jti/device_id. JWTError druhého ověření→401. Tato funkce nepřidává vlastní podmínku na konkrétní device_type/scope; skutečnou autorizační politiku má společná služba. V nosiči ověřeno pořadí s výslovnými náhradami, nikoli skutečný JWT či revokace.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-679ae77ff8b20ff2"></a>
### `_resolve_device_id`

**ID:** `SYMBOL-679ae77ff8b20ff2` · **Umístění:** `backend/routers/garmin_ciq.py:1110`

```python
_resolve_device_id(ctx: DeviceContext, body_device_id: Optional[str]) -> str
```

Určí identitu instalace pro zápis a kurzor.

**Vstupy, výsledek, účinky a meze:** Pravdivé token_device_id má přednost před tělem; jinak pravdivé body_device_id, jinak legacy. Oba texty ořízne na 64, ale netrimuje. Starší token bez claimu tedy používá klientské ID a běžná mezera je přijata. Záložní identita není reserved legacy-app z párovacích řádků.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-021380d3b830fd39"></a>
### `UnpairResponse`

**ID:** `SYMBOL-021380d3b830fd39` · **Umístění:** `backend/routers/garmin_ciq.py:1145`

```python
UnpairResponse(BaseModel)
```

Potvrdí požadavek na odvolání vlastního přístupu hodinek.

**Vstupy, výsledek, účinky a meze:** Povinný status string (běžně unpaired; není enum), revoked boolean s defaultFalse. False může znamenat nepřítomnost registrovaného jti či již neexistující aktivní řádek, nikoli automaticky síťové selhání. Není zárukou odvolání historického tokenu bez evidence.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-257f0cf96d745297"></a>
### `unpair_device`

**ID:** `SYMBOL-257f0cf96d745297` · **Umístění:** `backend/routers/garmin_ciq.py:1175`

```python
unpair_device(ctx: DeviceContext=Depends(get_device_context), db: AsyncSession=Depends(get_db)) -> UnpairResponse
```

Požádá tokenovou službu o odvolání jti ověřeného volajícího.

**Vstupy, výsledek, účinky a meze:** Předává user_id a ctx.jti, nikoli cizí identitu z requestu; commitne a vrací unpaired/revoked. Loguje user_id, revoked a had_jti, nikoli token. Per-IP limit 10/15min je závislost routeru. Síťová chyba serverové odvolání nedokládá; opakovaný již odvolaný token může zastavit autentizace 401. Nosič ověřil handler a commit, revoke byl výslovná náhrada.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-af418a4631dd1a68"></a>
### `CurrentStats`

**ID:** `SYMBOL-af418a4631dd1a68` · **Umístění:** `backend/routers/garmin_ciq.py:1342`

```python
CurrentStats(BaseModel)
```

Přenáší statistiky posuvného okna pro hodinky.

**Vstupy, výsledek, účinky a meze:** window_h a avg_window_h v hodinách, tir/tbr/below/tar v procentech, avg v jednotce CurrentResponse.unit, count skutečně použitých bodů. below má default 0, ostatní pole povinná. tbr je pod pevnou hranicí 3,9mmol/l; below pod osobním cílem. Do rozkladu celku patří below+tir+tar, ne tbr+tir+tar. Schéma nemá ge/le pro procenta/count; matematiku řeší cgm_window_stats.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-48a0d638a3a4e080"></a>
### `CurrentResponse`

**ID:** `SYMBOL-48a0d638a3a4e080` · **Umístění:** `backend/routers/garmin_ciq.py:1402`

```python
CurrentResponse(BaseModel)
```

Přenáší společný zobrazovací stav CGM, IOB a serverem známého posledního bolusu.

**Vstupy, výsledek, účinky, volající a meze:** Povinné jsou unit/trend/trend_arrow/server_time/stale; ostatní hodnoty mohou být null. last_bolus_ago_s je nově nepovinný integer/null s defaultem None, v sekundách při sestavení odpovědi. Na rozdíl od iob_measured_ago_s bere jen rychlý inzulín. Pole samo nemá minimum, enum nebo časovou validaci; běžný builder dodává nezáporný věk. Nula smí znamenat platnou dávku právě nyní, není náhradou neznámého údaje. Pole bolusu neřídí GARMIN_CIFERNIK_DATA; tento přepínač řídí delta/series. glucose, prahy a stats.avg mají jednotku unit, iob_u má U. Model nepočítá doporučenou dávku. Používá jej build_current_payload pro samostatný GET i BatchResponse.current. Původní Pydantic 2.6.3 ověřil volitelnost/null/0; zbytek třídy se nezměnil.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).

<a id="symbol-13fc5be34573a942"></a>
### `BatchRequest`

**ID:** `SYMBOL-13fc5be34573a942` · **Umístění:** `backend/routers/garmin_ciq.py:1443`

```python
BatchRequest(BaseModel)
```

Přijímá dávku metrik, dokončených aktivit a verzi widgetu.

**Vstupy, výsledek, účinky a meze:** device_id volitelné/null max 64. metrics je dict[str,Any] default nový prázdný slovník; chybný vnitřní vzorek má filtrovat parser, ale ne-dict/null metrics nepřijímá samotný model. activities a widget_version jsou Any/null. Neznámá pole Pydantic standardně ignoruje. Limity 200vzorků/20aktivit jsou v handleru, ne ve schématu.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-a7aca5384c440b87"></a>
### `BatchResponse`

**ID:** `SYMBOL-a7aca5384c440b87` · **Umístění:** `backend/routers/garmin_ciq.py:1492`

```python
BatchResponse(BaseModel)
```

Vrátí potvrzení přenosu a případně aktuální stav pro displej.

**Vstupy, výsledek, účinky a meze:** accepted/duplicates povinné počty vzorků, cursor povinný slovník epochových sekund. rejected default{}, aktivity mají oddělené počty default 0. current může být CurrentResponse nebo null. Neodstraňuje null při serializaci. Rejected může počítat jen zahodenou vzdálenost či opakování aktivity, ne nutně celé odmítnuté položky.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-2a63998ca4b24d7e"></a>
### `receive_batch`

**ID:** `SYMBOL-2a63998ca4b24d7e` · **Umístění:** `backend/routers/garmin_ciq.py:1552`

```python
receive_batch(request: BatchRequest, ctx: DeviceContext=Depends(get_device_context), db: AsyncSession=Depends(get_db)) -> BatchResponse
```

Zvaliduje, zapíše a potvrdí dávku hodinek.

**Vstupy, výsledek, účinky a meze:** Určí uživatele/tokenovou identitu a jediný now. Celý vstup odmítne 400 při>200 položkách list/tuple v metrikách nebo>20 aktivitách; prázdnou dávku dovolí. Parsuje, zaznamená odmítnutí s chráněným dohledovým helperem, INSERT DO NOTHING RETURNING vzorků, zrcadlí všechny parsed (i DB duplicity). Aktivity zapisuje v begin_nested/savepoint; jejich chyba přidá activity_write_failed a zachová vzorky. Touch/verze a commit jsou před čtením kurzorů a před current. Selhání current zachytí, zkusí rollback nové transakce a vrátí current null. Nechráněná chyba hlavního kurzoru po commitu může ztratit odpověď o již uložené dávce. Overflow aktivit při parsování může shodit celý handler před zápisem.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-577b16d40838a9cf"></a>
### `parse_batch_metrics`

**ID:** `SYMBOL-577b16d40838a9cf` · **Umístění:** `backend/routers/garmin_ciq.py:1770`

```python
parse_batch_metrics(metrics: Optional[Dict[str, Any]], *, oldest_allowed: datetime, newest_allowed: datetime) -> tuple[Dict[tuple[str, datetime], float], int, Dict[str, int]]
```

Rozdělí dávku na použitelné body, duplicity a důvody odmítnutí.

**Vstupy, výsledek, účinky a meze:** Pro každý klíč očekává list/tuple, dvojice délky 2; float(timestamp)→UTC a float(value). Chyby typu/čísla/času jsou malformed. Neznámý klíč počítá každý jeho prvek unknown_metric. Čas 48h a +10min včetně a číselné rozsahy včetně; NaN/inf hodnoty neprojdou porovnáním. První platný bod metrika/čas vyhrává, další zvyšuje duplicates. bool float konverzí není vyloučen. Funkce sama nehlídá 200 položek; vstupdict chrání schéma.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-52b5500e77a27c17"></a>
### `parse_batch_metrics._reject`

**ID:** `SYMBOL-52b5500e77a27c17` · **Umístění:** `backend/routers/garmin_ciq.py:1794`

```python
_reject(reason: str) -> None
```

Zvýší počitadlo příčiny vyřazení vzorku.

**Vstupy, výsledek, účinky a meze:** Uzávěra mění lokální rejected slovník pomocí get(reason,0)+1, nic nepersistuje. Počet není nutně počet všech bajtů či požadavků; neznámá metrika ho zvyšuje po položkách a vadný vnější seznam jednou.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-61964870502b66d5"></a>
### `_read_cursor`

**ID:** `SYMBOL-61964870502b66d5` · **Umístění:** `backend/routers/garmin_ciq.py:1847`

```python
_read_cursor(db: AsyncSession, user_id: int, device_id: str, *, metrics: set[str]) -> Dict[str, int]
```

Přečte nejvyšší potvrzený čas každé vyžádané známé metriky.

**Vstupy, výsledek, účinky a meze:** Prázdná/neznámá množina→{} bez SQL. MAX(timestamp) je omezen účtem, device_id a známými klíči, bez omezení stáří. Vrací celé Unix sekundy, naivní čas označíUTC; chybějící metrika se vynechá místo 0. Kurzor může být starší než aktuální přijímací okno; znamená stav úložiště, ne čerstvost.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-d7fe6b1db867c600"></a>
### `parse_batch_activities`

**ID:** `SYMBOL-d7fe6b1db867c600` · **Umístění:** `backend/routers/garmin_ciq.py:1889`

```python
parse_batch_activities(activities: Any, *, oldest_allowed: datetime, newest_allowed: datetime) -> tuple[List[Dict[str, Any]], Dict[str, int]]
```

Zvaliduje intervaly aktivit a sloučí stejné začátky.

**Vstupy, výsledek, účinky a meze:** None→prázdno, jiný ne-seznam→activity_malformed. Vyžaduje dict, platný start_ts, sport 0–255 po int konverzi a délku 60–86400s; časové okno30d/+10min hlídá jen začátek. ended_at vždy dopočte start+duration. Vadnou vzdálenost zahodí s počitadlem, ale aktivitu ponechá. Při stejném začátku poslední položka nahradí první, hlásí activity_dup_in_batch a výsledek seřadí. OverflowError pomocníků není obsloužen, doložen i validní JSON string1e400.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-eedca5736fe8e73b"></a>
### `parse_batch_activities._reject`

**ID:** `SYMBOL-eedca5736fe8e73b` · **Umístění:** `backend/routers/garmin_ciq.py:1910`

```python
_reject(reason: str) -> None
```

Zvýší lokální diagnostiku aktivit.

**Vstupy, výsledek, účinky a meze:** Počítá důvod do slovníku, vždy s prefixem activity_ od volajícího. activity_distance_dropped znamená jen vyřazený údaj, activity_dup_in_batch přepsanou položku, nikoli odmítnutí celé dávky.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-e662a8fd98735d03"></a>
### `_as_enum_value`

**ID:** `SYMBOL-e662a8fd98735d03` · **Umístění:** `backend/routers/garmin_ciq.py:1974`

```python
_as_enum_value(value: Any) -> Optional[int]
```

Převede sport/subsport na malé číslo.

**Vstupy, výsledek, účinky a meze:** None a bool odmítne; jinak int(value), chytá TypeError/ValueError a povolí 0–255. Reálné číslo 1.8 se zkrátí na 1, text 1.8 neprojde. Neověřuje, zda každá hodnota v intervalu je Garminem definovaný sport. int(inf) vyvolá nechycenou OverflowError.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-33defcba3389c0b5"></a>
### `_activity_duration`

**ID:** `SYMBOL-33defcba3389c0b5` · **Umístění:** `backend/routers/garmin_ciq.py:1989`

```python
_activity_duration(raw: Dict[str, Any], started_at: datetime) -> Optional[int]
```

Vybere délku aktivity v celých sekundách.

**Vstupy, výsledek, účinky a meze:** Přednost duration_s, při None rozdíl float(end_ts) a started_at.timestamp. int(float(value)) odsekne desetinnou část a povolí 60–86400 včetně. Konfliktní end_ts při přítomném duration_s ignoruje. TypeError/ValueError→None, OverflowError neobsloužen.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-855e09754a421134"></a>
### `_activity_distance`

**ID:** `SYMBOL-855e09754a421134` · **Umístění:** `backend/routers/garmin_ciq.py:2014`

```python
_activity_distance(value: Any, duration_s: int) -> Optional[int]
```

Ponechá kladnou vzdálenost s přijatelnou průměrnou rychlostí.

**Vstupy, výsledek, účinky a meze:** None→None; int(float(value)), chyby typu/hodnoty→None, <=0→None. Při duration_s>0 odmítá meters/duration>30m/s, rovnost přijme. Při nekladné délce přímý helper rychlost nehlídá; parser dodává platnou délku. Bool může projít jako 1m, OverflowError neobsloužen.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-3a1a660f30af3833"></a>
### `_store_activities`

**ID:** `SYMBOL-3a1a660f30af3833` · **Umístění:** `backend/routers/garmin_ciq.py:2043`

```python
_store_activities(db: AsyncSession, user_id: int, device_id: str, activities: List[Dict[str, Any]]) -> tuple[int, int]
```

Vloží nebo obohatí aktivity se stejným začátkem.

**Vstupy, výsledek, účinky a meze:** SELECT existujících startů podle účtu/zařízení; jejich počet určuje duplicates. UPSERT klíče user/device/started_at mění ended_at,duration,sport; sub_sport a distance COALESCE(nové,staré) zachovají staré jen při novémnull — nová neprázdná hodnota starou přepsat může. updated_at=now. Sám necommitne; volající ho uzavírá savepointem. Počty podle předchozího SELECT nejsou prokázány jako přesné při souběžném vložení jiným requestem.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-4dfd3dc154e105bf"></a>
### `_read_activity_cursor`

**ID:** `SYMBOL-4dfd3dc154e105bf` · **Umístění:** `backend/routers/garmin_ciq.py:2126`

```python
_read_activity_cursor(db: AsyncSession, user_id: int, device_id: str) -> Optional[int]
```

Přečte poslední začátek uložené aktivity zařízení.

**Vstupy, výsledek, účinky a meze:** MAX(started_at) jen pro účet a device_id, bez časové meze. None znamená chybějící kurzor; jinak vrací celé epochové sekundy s naivním časem interpretovaným jako UTC. Nejde o konec, délku nebo počet aktivit.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-059bb2e00831a05a"></a>
### `_mirror_to_realtime`

**ID:** `SYMBOL-059bb2e00831a05a` · **Umístění:** `backend/routers/garmin_ciq.py:2156`

```python
_mirror_to_realtime(db: AsyncSession, user_id: int, parsed: Dict[tuple[str, datetime], float]) -> None
```

Přenese čtyři historické metriky do kompatibilní tabulky.

**Vstupy, výsledek, účinky a meze:** Seskupí parsed podle timestamp, heart_rate/body_battery/stress/steps zaokrouhlí round a int; ostatní ignoruje. Pak sdílený upsert podle user/time bezdevice. Zpracuje všechny parsed, nikoli jen nově vložené řádky; odlišná hodnota duplicitního raw vzorku proto může změnit zrcadlo, i když raw uložená hodnota zůstává první.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-fafad597b4904185"></a>
### `_upsert_realtime_rows`

**ID:** `SYMBOL-fafad597b4904185` · **Umístění:** `backend/routers/garmin_ciq.py:2180`

```python
_upsert_realtime_rows(db: AsyncSession, user_id: int, by_ts: Dict[datetime, dict]) -> None
```

Sloučí kompatibilní metriky ve stejném okamžiku.

**Vstupy, výsledek, účinky a meze:** Prázdný slovník neprovádí SQL. Vloží user_id, timestamp a všechny čtyři sloupce, chybějící jako null. ON CONFLICT pro user/time používá pro každý sloupec COALESCE(nové,staré): nové neprázdné vyhrává a null nemaže. Device není součástí klíče. Sám necommitne, při konfliktu nemění created_at ani source; DB default platí pro vložení.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-cc559095df9293ff"></a>
### `build_current_payload`

**ID:** `SYMBOL-cc559095df9293ff` · **Umístění:** `backend/routers/garmin_ciq.py:2220`

```python
build_current_payload(db: AsyncSession, user_id: int, *, now: Optional[datetime]=None) -> Optional[CurrentResponse]
```

Sestaví jeden společný stav pro samostatné čtení hodinek i přiloženou odpověď po přenosu.

**Vstupy, výsledek, účinky, volající a meze:** Načte profil, cíle a zónu, získá nedávné CGM a arbitráž. Bez chosen vrátí None ještě před statistikami, IOB a bolusem, i kdyby server dávky znal. Stale je age>15 minut; není samostatným zákazem zobrazení bolusu. Jednotku, trend, volitelnou deltu/řadu a statistiky připraví dosavadní cestou. Parametry IOB vloží do ContextVar a resetuje ve finally. Výpočet IOB a zjištění stáří poslední dávky všech typů jsou v jednom try: chyba až druhého kroku může ponechat iob_u, ale null stáří. Poté se nezávisle na přepínači ciferníku provede vlastní try pro _newest_dose_age_seconds(..., insulin_type="rapid"). Běžná chyba této nové větve ponechá last_bolus_ago_s=None a již připravenou glykémii/IOB; varování garmin_ciq.current.last_bolus_failed omezuje text chyby na 200 znaků. Nemá vlastní commit, rollback, nezávislou transakci nebo cache celého těla. Zachycení skutečné chyby SQL neobnovuje PostgreSQL relaci; úspěch Python větve nezaručuje úspěch commitu či HTTP. Volající get_current a receive_batch zachovaly celé AST a své transakční účinky. Nové ověření provádí celé původní tělo s explicitními RAM poskytovateli CGM/profilu/statistik/IOB a skutečným původním SQL pro obě stáří; nejde o nové ověření matematické správnosti IOB.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).

<a id="symbol-0bbc9c3f3044fbfe"></a>
### `get_current`

**ID:** `SYMBOL-0bbc9c3f3044fbfe` · **Umístění:** `backend/routers/garmin_ciq.py:2465`

```python
get_current(ctx: DeviceContext=Depends(get_device_context), db: AsyncSession=Depends(get_db))
```

Obalí společný stav HTTP odpovědí a kontaktem zařízení.

**Vstupy, výsledek, účinky a meze:** Zavolá build_current_payload, pak při pravdivém jti touch_last_seen a commit, i když payload je None. None vrátí jako prázdnou 204, jinak CurrentResponse. Samostatné čtení tedy může zapsat last_seen. Chyba touch/commit není obsloužena; dílčí ochrana výpočtu není zárukou úspěšné odpovědi. Bez jti necommitne.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-b065dd8eeedf67c9"></a>
### `_to_display_unit`

**ID:** `SYMBOL-b065dd8eeedf67c9` · **Umístění:** `backend/routers/garmin_ciq.py:2491`

```python
_to_display_unit(value_mmol: float, unit: str) -> float
```

Převede glykémii, průměr a prahy do jednotného zobrazení.

**Vstupy, výsledek, účinky a meze:** Jen přesné mg/dL násobí 18 a vrací float(round(...)); jinak zaokrouhluje na jedno desetinné místo. Kanonická jednotka v DB se nemění. Nekontroluje konečnost čísla a neprovádí zdravotní rozhodnutí.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-e7425df7676ebded"></a>
### `_resolve_glucose_unit`

**ID:** `SYMBOL-e7425df7676ebded` · **Umístění:** `backend/routers/garmin_ciq.py:2504`

```python
_resolve_glucose_unit(db: AsyncSession, user_id: int) -> str
```

Načte preferenci jednotky ze synchronizovaného JSON nastavení.

**Vstupy, výsledek, účinky a meze:** SELECT UserAppSettings.settings podle účtu. Při exception zaloguje chybu a vrací mmol/L, bez vlastního rollbacku. Je-li obsah dict a glucose_unit string po strip/lower odpovídá mg/dl nebo mgdl, vrací mg/dL; vše ostatní mmol/L. Místní neodeslané nastavení telefonu server nemůže použít.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-4e4d1a12cf08af7f"></a>
### `_trend_from_series`

**ID:** `SYMBOL-4e4d1a12cf08af7f` · **Umístění:** `backend/routers/garmin_ciq.py:2540`

```python
_trend_from_series(readings, source_id: Optional[str]) -> str
```

Odvodí šipku z posledních tří bodů vybraného zdroje.

**Vstupy, výsledek, účinky a meze:** Při None zdroji vrací unknown. Body nově získá ze společného _points_of_source: filtr zdroje, datetime, převod float a stabilní časové řazení. Vezme poslední tři, ale sklon počítá jen z krajních bodů této trojice. Méně než tři body nebo nekladný časový rozestup znamená unknown. Používá přísné >0.17, >0.06, <-0.17, <-0.06; rovnost 0.17 je rising a 0.06 flat, záporné hranice obdobně. Neomezuje časovou mezeru/kvalitu ani konečnost; přímé NaN body vyjdou flat. Vstupní repository má vlastní filtry, které tento nosič nevykonával.

**Souvislosti:** [Přenos a význam polí](../../technika/garmin-ciq-prenos.md), [API](../../api/operace/garmin_ciq.md), [párování](../../technika/garmin-parovani-server.md), [widget](../../uzivatel/garmin-widget.md).

<a id="symbol-ce8f0bf7d3c2b428"></a>

Řazení bodů zdroje: [společný klíč časové dvojice](garmin-cifernik-server.md#symbol-02647e537ea9009f).

<a id="symbol-be5dd12a86edaed6"></a>
### `_newest_dose_age_seconds`

**ID:** `SYMBOL-be5dd12a86edaed6` · **Umístění:** `backend/routers/garmin_ciq.py:2664`

```python
_newest_dose_age_seconds(db: AsyncSession, user_id: int, now: datetime, insulin_type: Optional[str]=None) -> Optional[int]
```

Zjistí stáří nejnovější způsobilé dávky známé serveru, volitelně jen jednoho typu inzulínu.

**Vstupy, výsledek, účinky, volající a meze:** Vstupy jsou relace, ID účtu, referenční aware UTC now a nepovinný přesný insulin_type. SQL MAX(timestamp) filtruje stejný účet, is_deleted=False, is_prime=False a timestamp<=now. Pokud insulin_type není None, přidá přesnou rovnost typu; rapid volí bolus, vynechaný parametr zachovává všechny typy pro iob_measured_ago_s. Nemá okno nejvyššího stáří, filtr množství, DIA, typu pera nebo úplnosti synchronizace. Bez max času vrací None; naivní max označí UTC, jinak vrátí max(0,int((now-max_ts).total_seconds())). Platný okamžik now nebo kladný věk menší než sekunda dává 0. Budoucnost je vyřazená před MAX a nezastíní starší bod. Dotaz sám nezapisuje ani nechytá chybu. Volá jej builder dvakrát s odlišným významem. Původní SQL proběhl proti šesti explicitním sloupcům paměťové SQLite, nikoli celému aplikačnímu ORM nebo PostgreSQL.

**Souvislosti:** [Čas bolusu, SQL a složení odpovědi](../../technika/garmin-posledni-bolus.md) · [společný přenos](../../technika/garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md).

[Samostatný výklad posledního bolusu](../../technika/garmin-posledni-bolus.md) doplňuje 22 nových případů. Ostatní AST routeru včetně registrace a endpointů zůstalo shodné; starší datované důkazy nebyly znovu prováděné.
