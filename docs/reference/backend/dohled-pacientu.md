# Reference provozního dohledu pacienta

[Reference](../README.md) · [Příručka Pacienti](../../dohled/pacienti.md) · [Dohled](../../dohled/README.md)

**MOD-BACKEND-PATIENT-OPS.** Modul `backend/services/patient_ops_service.py` převádí provozní časy a hlášení telefonu na stav pacienta. Nenavrhuje dávku ani neposílá zdravotní upozornění. Níže je úplný významový výklad 24 symbolů souboru včetně obou lambda výrazů. Neslouží jako tvrzení úplného pokrytí dalších modulů.

Volající endpoint přidává přístupové kontroly, obálku a fallback. Funkce tohoto modulu samy nemají uživatelskou autorizaci; interní ID vstupuje do SQL a pseudonymizace, ale nepřenáší se do výstupu. Datový postup je `get_patient_ops → collect_patient_ops → resolve_patient_zones / patient_sources_service → evaluate_patient → UI Pacienti`. Resolver pásem má také volající v Garmin službě a úklidu.

## Datové předpoklady a pravidla

Časové vstupy jsou datetime s pásmem; u databázové hodnoty bez pásma vybrané helpery předpokládají UTC. Sekundy, celé hodiny místního dne, procenta pokrytí a počty řádků mají odlišné jednotky. Výběr měření, jmenovatel pokrytí, prahy, pořadí stavů a večerní chování nočního okna jsou společně rozepsány v [příručce Pacienti](../../dohled/pacienti.md). Tato společná specifikace je součástí významu `evaluate_patient`, nikoliv jen uživatelský příklad.

Souborové otisky a původní řádky jsou v pracovním registru. Významová kontrola 7. října 2026 je statická; související sada 95 syntetických kontrol vykonává vybraná nezměněná AST těla v izolovaném prostředí. Neověřuje skutečné SQL, import celého modulu, telefon, hlídač ani klinické výsledky. Funkce bez přímého syntetického případu jsou doloženy čtením těla a volajících.


<a id="symbol-1096197f59a7090b"></a>

## `pseudonym`

Identita `SYMBOL-1096197f59a7090b`.

```python
pseudonym(user_id: int, salt: str='') -> str
```

Nahradí interní ID krátkým stabilním štítkem pro provozní výstup.

**Vstupy, výstup a větve:** ID převádí na int; volitelná salt má přednost před servisním klíčem, poslední fallback je pevný řetězec. HMAC-SHA256 se zkrátí na šest hex znaků s prefixem P-. Krátký výstup nezaručuje bezkoliznost.

**Účinky a chyby:** Bez zápisu; neplatné ID může vyvolat ValueError/TypeError. Čte nastavení, pokud není salt.

**Volající a čas:** collect_patient_ops a resolve_patient_zones; klíč musí být pro stabilitu zachován.


<a id="symbol-6ab15829d511f628"></a>

## `service_account_emails`

Identita `SYMBOL-6ab15829d511f628`.

```python
service_account_emails(raw: Optional[str]=None) -> frozenset[str]
```

Sestaví normalizovanou množinu účtů vyloučených jako servisní.

**Vstupy, výstup a větve:** raw=None použije patient_ops_service_accounts; prázdná hodnota vrací prázdný frozenset. Text rozdělí čárkou, ořízne a převede na malá písmena. Nevaliduje formát e-mailu.

**Účinky a chyby:** Bez I/O, čte již načtenou konfiguraci.

**Volající a čas:** is_service_account a split_service_accounts; změna konfigurace se projeví při dalším vyhodnocení procesu.


<a id="symbol-3c62c5b7881738c7"></a>

## `is_service_account`

Identita `SYMBOL-3c62c5b7881738c7`.

```python
is_service_account(*, email: Optional[str], created_via: Optional[str], service_emails: Optional[Iterable[str]]=None) -> bool
```

Rozhodne, zda daný účet není určen pro pacientské sledování.

**Vstupy, výstup a větve:** Přednost mají původy service/service_account/dashboard po normalizaci. Jinak porovná normalizovaný e-mail s explicitně předanou množinou nebo konfigurací. Neznámý původ/e-mail automaticky nevyloučí účet.

**Účinky a chyby:** Bez účinků, předpokládá textové vstupy dle signatury. Role správce se nečte.

**Volající a čas:** split_service_accounts; výsledkem bool, nikoliv změna účtu.


<a id="symbol-704d6045fd8ce509"></a>

## `split_service_accounts`

Identita `SYMBOL-704d6045fd8ce509`.

```python
split_service_accounts(rows: Iterable[tuple], *, service_emails: Optional[Iterable[str]]=None) -> tuple[list[int], int]
```

Rozdělí načtené účty na sledované identifikátory a počet vyřazených.

**Vstupy, výstup a větve:** Řádky musí mít tři hodnoty id/email/created_via. Jednou získá seznam servisních účtů, zachová pořadí zbývajících ID. Výstup list[int], int.

**Účinky a chyby:** Bez databáze a zápisu, vadný tvar řádku nezachytává.

**Volající a čas:** collect_patient_ops a admin_dashboard_service._real_patient_count sdílejí tento filtr; počty mohou mít rozdílné limity vstupního SQL.


<a id="symbol-faec9b1af592105c"></a>

## `_as_utc`

Identita `SYMBOL-faec9b1af592105c`.

```python
_as_utc(value: Optional[datetime]) -> Optional[datetime]
```

Doplní chybějící pásmo u času, který z databáze přišel bez tzinfo.

**Vstupy, výstup a větve:** None vrátí None; naive datetime označí UTC; aware datetime vrátí beze změny pásma. Název tedy neznamená vždy konverzi offsetu na +00:00.

**Účinky a chyby:** Čistý helper, nesprávný typ nezachytává.

**Volající a čas:** _age_seconds, max_gap_seconds, evaluate_patient a _iso.


<a id="symbol-5263ee61a763cd3d"></a>

## `_appka_umi_hc_pole`

Identita `SYMBOL-5263ee61a763cd3d`.

```python
_appka_umi_hc_pole(app_version: 'str | None') -> bool
```

Odliší starou aplikaci, od které ještě nelze očekávat hlášení oprávnění Health Connectu.

**Vstupy, výstup a větve:** Odřízne +build, tečkové části převádí na int, doplní délku třemi nulami a vezme první tři části. Vrátí verzi >=1.12.0; prázdný nebo nečíselný vstup False. Textový prerelease s pomlčkou může selhat převodem.

**Účinky a chyby:** Bez účinků; TypeError/ValueError převodu zachytává. Nečte matici kompatibility dohledu.

**Volající a čas:** evaluate_patient jen při očekávaném Health Connectu a chybějícím příznaku oprávnění.


<a id="symbol-d075616e93ca1106"></a>

## `_age_seconds`

Identita `SYMBOL-d075616e93ca1106`.

```python
_age_seconds(now: datetime, value: Optional[datetime]) -> Optional[float]
```

Spočítá nezáporné stáří podkladu.

**Vstupy, výstup a větve:** now je referenční aware čas, value volitelný čas. Po _as_utc vrátí max(0, rozdíl sekund); chybějící podklad None. Budoucí hodnota má věk nula.

**Účinky a chyby:** Čistá funkce; naive now s aware stamp může vyvolat chybu.

**Volající a čas:** evaluate_patient pro CGM, heartbeat a spuštění watchdogu.


<a id="symbol-5dd52d8edc16b98a"></a>

## `night_window`

Identita `SYMBOL-5dd52d8edc16b98a`.

```python
night_window(now: datetime, *, tz: ZoneInfo=PRAGUE, start_hour: int=22, end_hour: int=8) -> tuple[datetime, datetime]
```

Určí interval poslední hodnocené noci v místním pásmu a vrátí jej v UTC.

**Vstupy, výstup a větve:** now, pásmo a hodiny výchozí 22/8. Před dnešním koncem noci vrátí včerejší začátek až nyní; jinak včerejší začátek až dnešní konec. I večer po 22:00 zůstává minulá noc. Změna letního času mění délku v UTC.

**Účinky a chyby:** Bez účinků, nevaliduje obecně neobvyklé kombinace hodin; time() odmítá neplatnou hodinu.

**Volající a čas:** evaluate_patient a _union_night_window. Kontroly NIGHT/DST dokazují přesný rozsah, nikoliv zamýšlený design.


<a id="symbol-f39e99c092c9c029"></a>

## `is_night`

Identita `SYMBOL-f39e99c092c9c029`.

```python
is_night(now: datetime, *, tz: ZoneInfo=PRAGUE, start_hour: int=22, end_hour: int=8) -> bool
```

Zvolí noční nebo denní kritický práh aktuálního výpadku.

**Vstupy, výstup a větve:** Porovnává místní celou hodinu se začátkem včetně a koncem výlučně. Umí i rozsah nepřecházející půlnoc; při stejném začátku a konci není žádná hodina noční. Vrací bool.

**Účinky a chyby:** Bez účinků; neřeší minuty mimo celé hodinové hranice.

**Volající a čas:** evaluate_patient; nezávislé rozhodnutí proti oknu minulého nočního souhrnu.


<a id="symbol-e74107c656ae3580"></a>

## `resolve_patient_zone`

Identita `SYMBOL-e74107c656ae3580`.

```python
resolve_patient_zone(raw: Optional[str], *, label: str='', purpose: str='noční okno') -> tuple[ZoneInfo, str]
```

Převede profilový název pásma na použitelné pásmo a původ volby.

**Vstupy, výstup a větve:** Prázdná hodnota → Praha/fallback_prague. safe_zoneinfo zkusí název; vrácený klíč odlišný od požadovaného znamená fallback. Platný shodný název → patient.

**Účinky a chyby:** Při náhradě neplatného názvu loguje varování se štítkem a zkráceným názvem; log není souhlas s publikací. Závisí na safe_zoneinfo.

**Volající a čas:** resolve_patient_zones; čte zadaný text, sama nedotazuje DB.


<a id="symbol-845d4d2c13e6a0b8"></a>

## `resolve_patient_zones`

Identita `SYMBOL-845d4d2c13e6a0b8`.

```python
resolve_patient_zones(db: AsyncSession, users: Sequence[int], *, salt: str='', purpose: str='noční okno') -> dict[int, tuple[ZoneInfo, str]]
```

Načte pásma více pacientů společně, aby různé služby používaly stejné pravidlo.

**Vstupy, výstup a větve:** Předvyplní každé ID Prahou, prázdný seznam vrátí bez dotazu. SELECT user_id/timezone; známé řádky převádí resolve_patient_zone s pseudonymem.

**Účinky a chyby:** Asynchronní čtení DB. Chybu dotazu zachytí, zaloguje a vrátí fallback pro všechny. Nevytváří vlastní transakční savepoint ani rollback.

**Volající a čas:** collect_patient_ops, garmin_service a cleanup_tasks pro denní/noční členění; fallback při chybě může změnit význam dne.


<a id="symbol-2a01677671f21c4a"></a>

## `_union_night_window`

Identita `SYMBOL-2a01677671f21c4a`.

```python
_union_night_window(now: datetime, zones: Iterable[ZoneInfo], th: 'Thresholds') -> tuple[datetime, datetime]
```

Zvolí jeden široký databázový interval pokrývající noci všech pásem.

**Vstupy, výstup a větve:** Pro každou zónu volá night_window s hodinami Thresholds; vrátí nejmenší začátek a největší konec. Bez zón použije Prahu.

**Účinky a chyby:** Bez I/O a bez změny prahů.

**Volající a čas:** collect_patient_ops tím omezí SQL; evaluate_patient potom každý účet znovu ořízne jeho vlastní nocí.


<a id="symbol-07afa0a11cabea36"></a>

## `max_gap_seconds`

Identita `SYMBOL-07afa0a11cabea36`.

```python
max_gap_seconds(timestamps: Sequence[datetime], start: datetime, end: datetime) -> Optional[float]
```

Změří nejdelší úsek bez bodu v uzavřeném časovém okně.

**Vstupy, výstup a větve:** Při end<=start None. Normalizuje časy, vybere start<=t<=end a seřadí. Zahrne obě okrajové mezery; prázdný seznam znamená celé trvání. Duplicitní časy neodstraňuje, nulové mezery však nezvětší maximum.

**Účinky a chyby:** Čistý výpočet; očekává porovnatelné datetimes. Nevypočítává procento pokrytí.

**Volající a čas:** evaluate_patient; syntetické kontroly prázdna, středu, nulového intervalu a duplicit.


<a id="symbol-56320c5ac82ab013"></a>

## `_worst`

Identita `SYMBOL-56320c5ac82ab013`.

```python
_worst(states: Iterable[str]) -> str
```

Vybere nejzávažnější stav podle pevného pořadí.

**Vstupy, výstup a větve:** Prázdná iterace → ok; pořadí ok, not_started, unknown, degraded, critical. Každý řetězec musí být v STATE_ORDER.

**Účinky a chyby:** Bez účinků; neznámý text vyvolá ValueError, nepřevádí se potichu na unknown.

**Volající a čas:** evaluate_patient a worst_state; pořadí se používá i při řazení tabulky.


<a id="symbol-136af499dd447ac6"></a>

## `Thresholds`

Identita `SYMBOL-136af499dd447ac6`.

```python
Thresholds()
```

Sdružuje provozní časové prahy pacienta.

**Vstupy, výstup a větve:** Objekt se sloty, konstruktor a načtení z nastavení níže; čísla znamenají sekundy kromě místních hodin. watchdog_recent_sec default 86400.

**Účinky a chyby:** Je měnitelný, bez I/O; není to konfigurace glykémických prahů v mmol/l.

**Volající a čas:** evaluate_patient může dostat explicitní instanci; collect_patient_ops bere from_settings.


<a id="symbol-347fd5c6a832ec88"></a>

## `Thresholds.__init__`

Identita `SYMBOL-347fd5c6a832ec88`.

```python
__init__(self, *, cgm_gap_warn_sec: int=1800, cgm_gap_night_crit_sec: int=10800, cgm_gap_day_crit_sec: int=21600, heartbeat_warn_sec: int=5400, heartbeat_crit_sec: int=10800, night_start_hour: int=22, night_end_hour: int=8, watchdog_recent_sec: int=86400) -> None
```

Převezme hodnoty pro jedno vyhodnocení bez další validace.

**Vstupy, výstup a větve:** Uloží všechny argumenty přímo. Výchozí CGM warn 1800, noc critical 10800, den critical 21600, heartbeat warn 5400/critical10800 sekund, hodiny 22/8, watchdog 86400 sekund.

**Účinky a chyby:** Mění pouze nově vytvořený objekt; neověřuje kladnost nebo pořadí prahů.

**Volající a čas:** Thresholds() v evaluate_patient a Thresholds.from_settings; nesprávné prahy mohou změnit klasifikaci.


<a id="symbol-9cd5cfe092fe1985"></a>

## `Thresholds.from_settings`

Identita `SYMBOL-9cd5cfe092fe1985`.

```python
from_settings(cls) -> 'Thresholds'
```

Vytvoří práhy podle aktuálně načtené serverové konfigurace.

**Vstupy, výstup a větve:** Sedm pojmenovaných nastavení převede na int s výchozí hodnotou. watchdog_recent_sec nepřebírá z konfigurace a ponechá konstruktorový default. Výstup nová instance cls.

**Účinky a chyby:** Bez souborového čtení; chybné nečíselné nastavení může vyvolat ValueError/TypeError.

**Volající a čas:** collect_patient_ops jednou před dotazy; nedochází k průběžnému načítání .env.


<a id="symbol-88ded0bba7418786"></a>

## `Thresholds.from_settings.lambda#1`

Identita `SYMBOL-88ded0bba7418786`.

```python
lambda name, default
```

Sjednotí převod jedné konfigurační hodnoty prahu.

**Vstupy, výstup a větve:** name a default → int(getattr(settings,name,default)). Existující None se nenahradí defaultem a převod selže.

**Účinky a chyby:** Čte paměť settings, bez I/O; výjimku zachytí až okolní endpoint.

**Volající a čas:** Pouze from_settings, synchronní callback okamžitého volání.


<a id="symbol-d8a20ed5bf6e7099"></a>

## `evaluate_patient`

Identita `SYMBOL-d8a20ed5bf6e7099`.

```python
evaluate_patient(*, now: datetime, label: str, cgm_last_at: Optional[datetime], night_timestamps: Sequence[datetime], heartbeat: Optional[dict], thresholds: Optional[Thresholds]=None, tz: ZoneInfo=PRAGUE, widget_version: Optional[str]=None, widget_version_at: Optional[datetime]=None, has_garmin: Optional[bool]=None, tz_source: Optional[str]=None, hc_expected: Optional[bool]=None) -> dict
```

Vytvoří jeden úplný provozní řez z časů a hlášení telefonu.

**Vstupy, výstup a větve:** Vstupy zahrnují now, label, poslední CGM, seznam nočních časů, volitelný heartbeat, Thresholds, pásmo a metadata verzí. Vrací state/reasons, cgm, night_window, heartbeat, permissions, watchdog a app. Úplné pořadí podmínek a prahy rozebírá příručka Pacienti. Bez CGM i heartbeat vrací not_started brzy; jinak se důvody skládají a vybere se nejhorší.

**Účinky a chyby:** Čistá funkce nad vstupy, bez SQL, sítí a alarmů. Početní pokrytí je capped a zaokrouhlené, ale nededuplikuje; stáří se ořízne na nulu. Neplatné typy a neporovnatelné časy nemusí být zachyceny.

**Volající a čas:** collect_patient_ops; žádný globální stav ani vlastní synchronizace. Čte jeden společný now pro celý řez. Výsledky AST kontrol pokrývají více hranic i neznámé stavy, nikoliv telefon.


<a id="symbol-db5fce8df84651a4"></a>

## `_heartbeat_block`

Identita `SYMBOL-db5fce8df84651a4`.

```python
_heartbeat_block(heartbeat: Optional[dict], hb_age: Optional[float]) -> dict
```

Vybere povolená provozní pole z hlášení telefonu do odpovědi.

**Vstupy, výstup a větve:** None → supported=False a chybějící čas/stáří. Jinak supported=True, čas přes _iso, stáří na celé sekundy, příznaky monitoringu/služby, časy cyklů a přenosu, chyby, zdroj a jeho připojení. None jednotlivých polí zachovává.

**Účinky a chyby:** Bez I/O; supported znamená přítomnost slovníku, nikoliv čerstvost ani podporu všech nových polí.

**Volající a čas:** evaluate_patient; původní id/user_id/device_id odstranil už sběrač.


<a id="symbol-cdcfac5648d70d33"></a>

## `_iso`

Identita `SYMBOL-cdcfac5648d70d33`.

```python
_iso(value: Optional[datetime]) -> Optional[str]
```

Připraví volitelný čas pro JSON.

**Vstupy, výstup a větve:** _as_utc doplní UTC u naive času; isoformat a náhrada +00:00 znakem Z. Aware jiný offset zachovává. None → None.

**Účinky a chyby:** Čistý helper, bez zaokrouhlení času a bez validace jeho stáří.

**Volající a čas:** evaluate_patient a _heartbeat_block; klient musí přijímat čas s pásmem.


<a id="symbol-c4aac865adc22a5a"></a>

## `worst_state`

Identita `SYMBOL-c4aac865adc22a5a`.

```python
worst_state(patients: Iterable[dict]) -> str
```

Shrne provozní stav celé vybrané skupiny pacientů.

**Vstupy, výstup a větve:** Z každého slovníku čte state, při absenci unknown, předá _worst. Prázdná skupina → ok; explicitní neplatný stav může vyvolat ValueError.

**Účinky a chyby:** Bez účinků; nedopočítává počet pacientů ani opětovně nehodnotí důvody.

**Volající a čas:** collect_patient_ops; obálka admin endpointu stav dále mapuje.


<a id="symbol-4c57d709905c89d1"></a>

## `collect_patient_ops`

Identita `SYMBOL-4c57d709905c89d1`.

```python
collect_patient_ops(db: AsyncSession, *, now: Optional[datetime]=None) -> dict
```

Spojí čtení účtů, CGM časů, hlášení telefonu, zdrojů a verzí do omezené odpovědi pro dohled.

**Vstupy, výstup a větve:** db a volitelný aware now; vybere prvních 60 aktivních účtů, odfiltruje servisní a ponechá 50. CGM filtruje is_deleted=False,is_calibration=False,source!=manual,timestamp<=now. Načte poslední časy, sjednocené noční okno s limitem 3000×početúčtů, poslední heartbeat a neodvolanou hlášenou verzi widgetu. Připojení Garminu a zdroje připojí odděleně; každý účet vyhodnotí, seřadí a sečte stavy.

**Účinky a chyby:** Asynchronní SELECT dotazy; žádný vlastní commit ani oprava účtů. Selhání hlavních dotazů propouští do obalu endpointu; widget/registr Garminu a jednotlivé zdroje mají vlastní fallback. Omezený noční SELECT nemá pořadí, proto při dosažení limitu není doložena úplnost. Dotazy probíhají postupně a nemají vlastní záruku atomického snímku.

**Volající a čas:** admin_dashboard_service.get_patient_ops; používá registry zdrojů a sdílené resolver pásma. Vrací i účty bez dat, aby nepřítomnost nebyla skrytá. Neprovádí prokazatelnou kontrolu zvuku notifikace.


<a id="symbol-e00a6d6868ad10bc"></a>

## `collect_patient_ops.lambda#1`

Identita `SYMBOL-e00a6d6868ad10bc`.

```python
lambda p
```

Seřadí hotové pacientské řezy pro nejrychlejší nalezení problému.

**Vstupy, výstup a větve:** p → dvojice záporného indexu stavu a label. Kritické jsou první, shodná závažnost lexikograficky podle štítku.

**Účinky a chyby:** Mutuje se jen lokální seznam prostřednictvím sort; callback sám nic nezapisuje. Chybějící/neplatné klíče mohou selhat.

**Volající a čas:** collect_patient_ops po dokončení všech řezů; pořadí vstupních účtů se tím nepřenáší do UI.
