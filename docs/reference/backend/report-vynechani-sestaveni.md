# Reference jednorázového vynechání zdrojů a obalu sestavení reportu

[Reference](../README.md) · [Vynechání zdrojů](../../technika/report-vynechani-zdroju.md)

Jedenáct definic propojuje tenký API endpoint, normalizaci klíčů, přípravné období a počty, dočasný ORM filtr a obnovu reportového kontextu. Jádro ani cache nejsou tímto dílčím ověřením vydávány za celé otestované.

## Modul `backend/routers/export_report.py`

<a id="symbol-2db9e9633295e5ca"></a>
### `get_report_data`

**ID:** `SYMBOL-2db9e9633295e5ca` · **Umístění:** `backend/routers/export_report.py:7779`

```python
get_report_data(request: Request, days: int=Query(default=14, ge=7, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Předá přihlášenému API volajícímu sdílenou datovou část reportu přes cache.

**Vstupy, výsledek, účinky a meze:** Async Request, query days s metadaty default 14/ge7/le90, účet a DB z dependencies. Registrovaná GET /api/v1/export/report-data s response modelem ReportDataResponse; samotné tělo pouze await build_report_data_cached(current_user,days,db,request=request). Nevykresluje HTML/PDF, nesestavuje token ani neposílá vynechané zdroje; snapshot/trend řeší jiné cesty. Autentizaci, query validaci a serializaci zajišťuje framework, nikoli tato funkce. Kooperativní kontrolu odpojení může provést downstream přes předaný request. Delegované chyby se šíří. Původní tělo vykonáno s explicitním RAM cache providerem v 48 společných kontrolách; route/dependencies se pouze přečetly, neprovedl se HTTP/auth ani skutečná cache.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-5df2f51d28bbf308"></a>
### `_normalize_excluded_sources`

**ID:** `SYMBOL-5df2f51d28bbf308` · **Umístění:** `backend/routers/export_report.py:7856`

```python
_normalize_excluded_sources(raw) -> tuple[str, ...]
```

Převede podporované zdroje vynechávané z jednoho reportu na jedinečnou stabilní n-tici podle registru.

**Vstupy, výsledek, účinky a meze:** Raw bývá None či seznam z tokenu/těla; falsey vrací (). Jinak iteruje položky, přes originální is_valid_source_key zachová jen řetězcové přesné klíče a vypíše je v pořadí source_keys, nikoli vstupním pořadí. Neznámé či neřetězcové položky zahodí; nevytváří sama HTTP 422. Truthy neiterovatelný vstup může propagovat TypeError, string se iteruje po znacích a není implicitně jednoprvkový seznam. Bez IO/mutace/cache/retry. Používá wrapper i cache key a striktní validační vrstva generate; ta neznámé klíče naopak odmítá. V48 kontrolách skutečné původní tělo i registry helpery, bez skutečného tokenu/HTTP.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-1a29b51e0ba3a6a9"></a>
### `_export_period_bounds`

**ID:** `SYMBOL-1a29b51e0ba3a6a9` · **Umístění:** `backend/routers/export_report.py:7870`

```python
_export_period_bounds(db: AsyncSession, user_id: int, days: int)
```

Přečte profilovou zónu a odvodí stejné místní půlnoční hranice období jako počátek hlavního builderu.

**Vstupy, výsledek, účinky a meze:** Async DB/user_id/days; jedna query profilu účtu přes scalar_one_or_none. Původní safe_zoneinfo použije Europe/Prague při chybějící nebo neplatné zóně. today_local je aktuální místní půlnoc; period_to její UTC okamžik. Původní prague_period_start odečte kalendářní dny v místní zóně a vrátí UTC počátek. Vrací tuple (tz,today_local,period_from,period_to); nevaliduje rozsah days, nic neukládá. Databázové/typové chyby propaguje, bez vlastního retry/rollback. Období se používá jako polootevřené [from,to). Oba buildery profil/čas čtou samostatně; shoda aritmetiky není atomický snapshot současně měněného profilu či přechodu půlnoci. V48 případech původní helper/safe timezone/kalendářní výpočet, explicitně pevný čas a profilová RAM odpověď; query jen PGcompile. Úzké tři původní core assignments daly shodné meze pro Praha DST/Tokio, nikoli celý core.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-4c58deea3f217097"></a>
### `_count_excluded_days`

**ID:** `SYMBOL-4c58deea3f217097` · **Umístění:** `backend/routers/export_report.py:7890`

```python
_count_excluded_days(db: AsyncSession, user_id: int, keys, period_from, period_to, tz_name: str) -> dict[str, int]
```

Před skrytím měření získá počet dnů vynechávaných zdrojů pro vysvětlení ve zprávě.

**Vstupy, výsledek, účinky a meze:** Async DB/účet/keys/obě hranice/tz_name. Pro každý známý klíč volá přesný registrovaný count_data_days s nezměněnými předanými hranicemi, nikoli s R19 minus mikrosekundou; vrátí dict(key,int(výsledek or 0)). Neznámý spec přeskočí. Chyba count či int konverze znamená zalogovanou náhradní 0 a pokus o rollback; chybu rollbacku také zaloguje a pokračuje dalším zdrojem. Lookup spec_for je mimo catch. Nula po selhání není nezávisle změřená absence dat; může se promítnout do vysvětlující věty. Nic nepersistuje, ale skutečný db.rollback může změnit transakční stav při reálném volání. V48 případech count i rollback explicitně RAM, původní orchestrace se skutečně provedla, nikoli DB služby jednotlivých zdrojů.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-5591a05e45106704"></a>
### `_hide_wearable_sources`

**ID:** `SYMBOL-5591a05e45106704` · **Umístění:** `backend/routers/export_report.py:7917`

```python
_hide_wearable_sources()
```

Dočasně připojí na jednu konkrétní ORM session filtr měřicích modelů zdrojů vynechaných z reportu.

**Vstupy, výsledek, účinky a meze:** Async context manager s DB a klíči. Přes data_models_for vezme jen registrované měřicí modely; tokeny/párování a CGM/inzulin/jídla tento registr neobsahuje. Při vstupu připojí do_orm_execute listener na db.sync_session. Původní handler jen pro SELECT doplní with_loader_criteria(model,false,include_aliases=True); data nemaže. Při odchodu listener odstraní a vrací False, takže chybu bloku netlumí. Bez modelů nic nepřipojí; bez sync_session při existujících modelech pouze varuje a filtr se nevynutí. Není náhradou aplikační autorizace ani obecným filtrem libovolného raw SQL. Izolace předpokládá správně oddělené sessions; stejnou sdílenou session neslibuje izolovat mezi souběžnými úlohami. V48 případech skutečné SQLAlchemy registrace/odstranění a ORM kritéria na syntetických mapováních, ručně vyvolaný event a PGcompile, bez engine či DB.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-0f0ecbc8f16fd271"></a>
### `_hide_wearable_sources.__init__`

**ID:** `SYMBOL-0f0ecbc8f16fd271` · **Umístění:** `backend/routers/export_report.py:7930`

```python
__init__(self, db: AsyncSession, keys) -> None
```

Připraví konkrétní session a deduplikovaný seznam modelů pro dočasné vynechání.

**Vstupy, výsledek, účinky a meze:** DB/keys ukládá jako _session=getattr(db,sync_session,None), _models=data_models_for(keys), _handler=None. Původní registr slučuje modely klíčů bez duplicit a neznámé ignoruje. Sám nepřipojuje hook ani neprovádí query. Případná chyba lookupu či vlastnosti DB se šíří. Přesné skupiny aktuálního registru:3 Oura / 4 Garmin / 2 HC; ověřované modelové identity byly syntetické nosiče původních jmen, ne import skutečných modelů. Původní konstruktor proveden v 48 společných kontrolách.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-41ebc70020004784"></a>
### `_hide_wearable_sources.__aenter__`

**ID:** `SYMBOL-41ebc70020004784` · **Umístění:** `backend/routers/export_report.py:7936`

```python
__aenter__(self)
```

Připojí dočasný ORM SELECT listener, pokud existují modely a sync_session.

**Vstupy, výsledek, účinky a meze:** Bez _models nebo session vrací self; pokud modely jsou, ale session není, logger.warning přizná nevynutitelné vynechání. Jinak vytvoří nested _handler, přes skutečné sa_event.listen připojí do_orm_execute a uloží handler až po úspěšném listen. Vrací stejný manager. Chyba listen se šíří; vlastní retry ani fallback filtru neexistuje. Nemění fyzická data. V48 společných případech se skutečně registroval listener na nebindované syntetické SQLAlchemy Session bez engine/DB.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-19667e10f92a2337"></a>
### `_hide_wearable_sources.__aenter__._handler`

**ID:** `SYMBOL-19667e10f92a2337` · **Umístění:** `backend/routers/export_report.py:7944`

```python
_handler(orm_execute_state)
```

Doplní každému ORM SELECT dočasná false kritéria pro všechny skryté měřicí modely.

**Vstupy, výsledek, účinky a meze:** Vstup ORMExecuteState-like s is_select a statement; při nonselect se ihned vrátí. Jinak opakovaně nahradí statement výsledkem .options(with_loader_criteria(model,lambdaFalse,include_aliases=True)). Nemá vlastní návratovou hodnotu, provedení dotazu ani vyhodnocování výsledků. Aliasům povoluje stejná pravidla; skutečný účinek závisí na ORM tvaru statementu. V48 kontrolách původní handler spuštěný ručním event dispatch nad skutečnými SQLAlchemy SELECT konstrukcemi: entity/column/count/distinct localdates/max/alias i všechny registrové nosiče. SQL pouze PGcompile, nikoli skutečný filtering DB.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-5b3dcc5601ec6b0b"></a>
### `_hide_wearable_sources.__aenter__._handler.lambda#1`

**ID:** `SYMBOL-5b3dcc5601ec6b0b` · **Umístění:** `backend/routers/export_report.py:7949`

```python
lambda cls
```

Vrátí SQL false jako kritérium skrytí vybraného měřicího modelu.

**Vstupy, výsledek, účinky a meze:** Parametr cls nepoužívá, volá sa_false(). Výsledkem je SQL výraz, nikoli Python bool nebo příkaz DELETE. Bez IO/mutace/stavu; případná chyba SQLAlchemy se šíří. Callback spotřebovává with_loader_criteria s include_aliases=True. Původní lambda byla použita při skutečné SQLAlchemy kompilaci syntetických ORM dotazů v 48 společných případech, bez skutečných aplikačních modelů či DB.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-272f870fa823c3ff"></a>
### `_hide_wearable_sources.__aexit__`

**ID:** `SYMBOL-272f870fa823c3ff` · **Umístění:** `backend/routers/export_report.py:7956`

```python
__aexit__(self, *_exc)
```

Odstraní připojený session listener a nechá chybu původního bloku pokračovat.

**Vstupy, výsledek, účinky a meze:** Async přijímá nepoužité argumenty výjimky. Je-li _handler známý, sa_event.remove na konkrétní session a do_orm_execute, pak nastaví _handler=None. Vrací False. Bez handleru jen vrátí False. Nepotvrzuje ani nevrací DB transakci, neopravuje data a nemá catch/retry pro chybu remove; ta může propagovat a None se potom nenastaví. Běžné odpojení po úspěchu, RuntimeError i asyncio.CancelledError původního core ověřeno v 48 společných případech se skutečnými nebindovanými Sessions/listenery.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

<a id="symbol-1843cc77ce9aa0d5"></a>
### `build_report_data`

**ID:** `SYMBOL-1843cc77ce9aa0d5` · **Umístění:** `backend/routers/export_report.py:7963`

```python
build_report_data(user, days: int, db: AsyncSession, *, request: Request | None=None, save_snapshot: bool=False, include_trend: bool=False, locale: str | None=None, excluded_sources=None) -> ReportDataResponse
```

Obalí sestavení jednoho reportu dočasným vynecháním zvolených wearable zdrojů a vždy v finally obnoví dřívější kontext.

**Vstupy, výsledek, účinky a meze:** Async user/days/db a keyword request/save_snapshot/include_trend/locale/excluded_sources. Bez normalizovaných klíčů předá argumenty přímo původnímu core a nepočítá vynechané dny ani nepřidává hook. S klíči načte meze, před skrytím spočte dny, uloží dict do _excluded_wearables_var, uvnitř async manageru zavolá stejné core a nakonec resetne přesný context token. Výsledek sám nemění. Přípravná chyba se šíří před set, chyba core či cancellation projde cleanupem; chyba hooku/cleanup se rovněž může šířit. Neprovádí vlastní autentizaci a nemění trvalé preference. Explicitní save_snapshot=True může teprve downstream core ukládat snapshot; tento wrapper není zárukou čistě čtecího celého buildu. V48 případech původní wrapper, normalizer/count/window/manager, ale core i cache byly výslovné async RAM providery bez skutečných výpočtů/DB zápisů. Kontrolováno předání argumentů, filtrované ORM konstrukce, původní kontext po úspěchu/chybě/cancellation a oddělené Sessions; neproběhl celý core nebo skutečné paralelní požadavky.

**Souvislosti:** [Tok, rozsah filtru a příklady](../../technika/report-vynechani-zdroju.md) · [Zobrazení zdrojů](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vynechani-sestaveni-20261023).

