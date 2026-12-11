# Serverové jádro dohledu: soukromí, stavy a sondy

[Reference](../README.md) · [Výklad pravidel](../../technika/dohled-server-jadro.md) · [Systém](../../dohled/system.md)

Vlastník: vývoj backendu a provoz dohledu. Patnáct vybraných symbolů služby. Původních čtrnáct mělo 103 izolovaných kontrol; nový konfigurační helper a změny potvrzení mají současné vymezené serverové dokumentační ověření. [Platnost vydání](../../zmeny/vydani.md). Zbytek služby má navazující části reference.

## Modul `backend/services/admin_dashboard_service.py`

<a id="symbol-0a7acb186ac3cf3e"></a>
### `suppress_aggregate`

**ID:** `SYMBOL-0a7acb186ac3cf3e` · **Umístění:** `backend/services/admin_dashboard_service.py:194`

```python
suppress_aggregate(cohort_size: Optional[int]) -> bool
```

Rozhodne, zda velikost kohorty sama zakazuje vrátit agregát.

**Vstupy, výsledek, účinky a meze:** Vstup cohort_size je počet subjektů nebo None. Při aktuálním AGGREGATE_K_SUPPRESSION=False vrací vždy False. V alternativní větvi True vrací True při None nebo počtu pod K_THRESHOLD=5; přesně 5 již není potlačeno. Neprovádí anonymizaci ani kontrolu oprávnění. Komentář o nepotlačení None není pro alternativní větev pravdivý. Volají ji agregace modelů, historie a ingestů; chybu zjištění kohorty musí rozlišit jejich vlastní větev. Bez I/O a změny stavu.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-2625976f4bfd8435"></a>
### `anonymization_meta`

**ID:** `SYMBOL-2625976f4bfd8435` · **Umístění:** `backend/services/admin_dashboard_service.py:211`

```python
anonymization_meta(cohort_size: Optional[int]) -> dict
```

Připojí popis velikosti a režimu agregace pro správný výklad souhrnu.

**Vstupy, výsledek, účinky a meze:** Vrací mode, cohort_size, k_threshold, k_suppression, below_k a single_subject. Při None jsou poslední dva příznaky None; single_subject je jinak přesně cohort_size==1, nikoli počet menší nebo rovný jedné. Nulová kohorta proto není jeden subjekt. Velikost konkrétního řezu není počet pacientů celé platformy. Počet se zde nevaliduje, pravdivost typu bool není zvlášť vyloučena. Volají agregující endpointy; šablony podle příznaků upravují texty. Samotná mapa nedokládá anonymitu nebo odstranění identifikátorů z ostatních polí. Bez I/O.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-f83545a0fd57272f"></a>
### `privacy_review_limit`

**ID:** `SYMBOL-f83545a0fd57272f` · **Umístění:** `backend/services/admin_dashboard_service.py:247`

```python
privacy_review_limit(confirmed_for=_CONFIRMED_DEFAULT) -> int
```

Vrátí počet skutečných pacientů pokrytý zaznamenaným rozhodnutím.

**Vstupy, výsledek, účinky a meze:** Vynechaný argument odliší sentinel a čte počet z _potvrzeni_soukromi. Explicitní None vrátí základ 1; jinak max(1,int(confirmed_for)). Přímý neplatný text může vyvolat ValueError a číselný zlomek se zkrátí. Funkce nečte DB a nevytváří souhlas nebo nové rozhodnutí. Zdrojový default FOR=2 zachovává vlastní instalaci; skutečný počet určuje načtená konfigurace.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-9310a30a875b17dc"></a>
### `privacy_review_state`

**ID:** `SYMBOL-9310a30a875b17dc` · **Umístění:** `backend/services/admin_dashboard_service.py:262`

```python
privacy_review_state(real_patients: Optional[int], confirmed_for=_CONFIRMED_DEFAULT) -> str
```

Porovná zjištěný počet pacientů s potvrzenou hranicí.

**Vstupy, výsledek, účinky a meze:** None vrátí unknown ještě před zpracováním potvrzení. Jinak použije privacy_review_limit: real_patients>limit je required, rovnost a menší počet not_required. Bez explicitního potvrzení závisí limit na nastavení, nikoli na pevné univerzální dvojce. Záporný počet tento helper nevaliduje. Stav neblokuje endpointy ani sám nemění potlačování agregátů.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-2ba91109792edf8e"></a>
### `privacy_review_fields`

**ID:** `SYMBOL-2ba91109792edf8e` · **Umístění:** `backend/services/admin_dashboard_service.py:286`

```python
privacy_review_fields(real_patients: Optional[int]) -> dict
```

Sestaví šest polí upozornění na revizi soukromí pro Přehled.

**Vstupy, výsledek, účinky a meze:** Získá _potvrzeni_soukromi jednou a počet předá explicitně stavu i limitu. Vrací real_patients, review, review_limit a review_confirmed_for/on/ref. FOR nejvýše nula vede na tři None a základní limit 1. Kladný počet zachová, textová metadata ořízne; datum není časem měření a reference není nově provedené odborné posouzení. Nic nezapisuje.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-f78ee6f9af2f60b9"></a>
### `_worst_state`

**ID:** `SYMBOL-f78ee6f9af2f60b9` · **Umístění:** `backend/services/admin_dashboard_service.py:332`

```python
_worst_state(states) -> str
```

Vybere souhrnný provozní stav z předaných podčástí.

**Vstupy, výsledek, účinky a meze:** Začne ok a při přísně vyšší hodnotě _SEVERITY převezme položku. Pořadí je ok/not_configured=0, not_instrumented/suppressed=1, degraded=2, stale=3, unknown=4, conflict=5. Při shodě zůstane první, ale samotné not_configured nepřepíše výchozí ok. Neznámý vstup má při porovnání hodnotu 4, neznámý již vybraný stav má však fallback 0: other,degraded vrací degraded, obrácené pořadí other. Není to validátor uzavřené množiny a nehašovatelný vstup vyvolá TypeError. Používají get_overview, get_system a get_app_errors; neodesílá poplach.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-b7a263a444057e9e"></a>
### `_probe`

**ID:** `SYMBOL-b7a263a444057e9e` · **Umístění:** `backend/services/admin_dashboard_service.py:389`

```python
_probe(db: AsyncSession)
```

Obalí diagnostickou databázovou sondu vnořeným transakčním kontextem.

**Vstupy, výsledek, účinky a meze:** Async context manager otevře db.begin_nested(), předá řízení tělu a při návratu nebo výjimce zavolá ukončení kontextu. Sám výjimku nepohlcuje a nevolá rollback celé relace. Používají ho četné nezávislé sondy, aby chybu zpracoval jejich vlastní except. Skutečné vytvoření/vrácení savepointu a případné flush účinky vlastní SQLAlchemy; dokumentační kontrola ověřila pořadí s explicitní náhradou relace, nikoli PostgreSQL izolaci. Neprovádí samostatný dotaz nebo opakování.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-65c72e30b05e31d0"></a>
### `_freshness_from_age`

**ID:** `SYMBOL-65c72e30b05e31d0` · **Umístění:** `backend/services/admin_dashboard_service.py:416`

```python
_freshness_from_age(age_sec, aging_sec, stale_sec, configured=None)
```

Převede stáří podkladu a očekávanost zdroje na čerstvost a stav.

**Vstupy, výsledek, účinky a meze:** age_sec, aging_sec a stale_sec mají jednotku sekund. configured is False má přednost a vrátí unknown/not_configured i při starých existujících datech. None stáří vrátí unknown/not_instrumented. Dále age>stale dává stale/stale, age>aging aging/degraded, ostatní fresh/ok. Přesná hranice ještě nepatří do horší větve. Identita False se liší od číselné nuly. Helper neověřuje konečnost ani nezápornost: NaN a záporné stáří propadnou do fresh, text může vyvolat TypeError. Volá _ingest_freshness; nejde o per-pacientský alarm ani klinický limit.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-e72eb222567380ab"></a>
### `_alembic_heads`

**ID:** `SYMBOL-e72eb222567380ab` · **Umístění:** `backend/services/admin_dashboard_service.py:591`

```python
_alembic_heads() -> set
```

Načte množinu koncových revizí migračních skriptů.

**Vstupy, výsledek, účinky a meze:** Vytvoří Alembic Config z relativní cesty alembic.ini, přes ScriptDirectory.from_config získá get_heads a odstraní duplicity množinou. Pracovní adresář tedy ovlivňuje nalezení konfigurace. Čte migrační soubory, žádnou migraci neaplikuje a nečte aktuální revizi DB. Volá ji _migrations_state v executor vlákně. Vlastní chyby nepohlcuje; zachytí je volající. Ověření použilo náhradní Alembic rozhraní bez otevření skutečné konfigurace.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-1c5169787fd06073"></a>
### `_migrations_state`

**ID:** `SYMBOL-1c5169787fd06073` · **Umístění:** `backend/services/admin_dashboard_service.py:600`

```python
_migrations_state(db: AsyncSession)
```

Porovná skutečně zapsané revize databáze s konci migračních větví.

**Vstupy, výsledek, účinky a meze:** Async funkce nejprve přes run_in_executor načte _alembic_heads, potom v _probe provede SELECT version_num FROM alembic_version a vytvoří množinu prvních sloupců. Shoda je bool(db_revs) and db_revs==heads. Prázdná DB množina není shoda ani s prázdnými heads. Vrací ok nebo degraded a seřazené seznamy current/head s boolean match. Při Exception vrací unknown a tři None, bez textu chyby. Volají get_overview/get_system; neprovádí upgrade, nemění schéma a sama nezkouší kompatibilitu aplikace mimo čísla revizí.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-5c0850cd07aa9a89"></a>
### `_database_state`

**ID:** `SYMBOL-5c0850cd07aa9a89` · **Umístění:** `backend/services/admin_dashboard_service.py:620`

```python
_database_state(db: AsyncSession)
```

Změří jednoduchou odpověď databáze na diagnostický dotaz.

**Vstupy, výsledek, účinky a meze:** Z monotónního času před sondou a po ní spočítá milisekundy, round(...,1). Přes _probe vykoná SELECT 1; úspěch vrací ok a latenci včetně vstupu/ukončení vnořeného kontextu. Chyba uvnitř try vrátí unknown,None. První volání monotonic leží mimo try. Volají get_overview/get_system. Úspěch tohoto lehkého dotazu neprokazuje správnost jiných tabulek, migrací ani zápisu pacientských dat. Žádný retry nebo explicitní commit.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-778ac304d3c83b56"></a>
### `_outcome_projection`

**ID:** `SYMBOL-778ac304d3c83b56` · **Umístění:** `backend/services/admin_dashboard_service.py:631`

```python
_outcome_projection(rec: dict) -> Optional[dict]
```

Vybere a přepočítá provozní součty výsledků jedné plánované úlohy.

**Vstupy, výsledek, účinky a meze:** Pouze dict s klíčem outcome_hit je nový formát; ostatní vstupy vrátí None. Vnořený _cele převede hit/miss/unknown, measured používá bool(). Total je součet všech tří, hit_rate_pct je round(100×hit/(hit+miss),1), při nulovém jmenovateli None. Unknown není ve jmenovateli. Nehlídá nezápornost ani bool vstupy; hit=2,miss=-1 dává 200 %. Jakákoli Exception v celku vrátí None, včetně přetečení celého čísla do float. Volá _scheduler_summary; výpočet nehodnotí klinickou úspěšnost ani skutečné doručení.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-1276fb2c6987481a"></a>
### `_outcome_projection._cele`

**ID:** `SYMBOL-1276fb2c6987481a` · **Umístění:** `backend/services/admin_dashboard_service.py:643`

```python
_cele(v: object) -> int
```

Převede jedno počítadlo výsledků na celé číslo uvnitř projekce.

**Vstupy, výsledek, účinky a meze:** Provede int(v or 0), takže None a falsy hodnoty jsou 0, pravdivý boolean 1, zlomek se zkrátí a číselný text převede. TypeError a ValueError vrátí 0; OverflowError například z infinity se šíří do vnějšího _outcome_projection, které zruší celé outcome na None. Neomezuje záporné číslo. Je lokální helper volaný třikrát pro hit/miss/unknown; bez přímého veřejného API a bez vedlejších účinků.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-7fccc6ca1dadb678"></a>
### `_scheduler_summary`

**ID:** `SYMBOL-7fccc6ca1dadb678` · **Umístění:** `backend/services/admin_dashboard_service.py:667`

```python
_scheduler_summary(snap: dict)
```

Převede snapshot registru úloh na souhrn a omezený seznam provozních položek.

**Vstupy, výsledek, účinky a meze:** Čte tasks a seznamy missing/stale/failing; expected a running přebírá, ostatní počty jsou délky seznamů. Položky seřadí podle jména. Jejich stav: failing→degraded, potom stale→stale, potom nepravdivé ever_ran→unknown, jinak ok. Chybějící jméno pouze v missing nevytvoří novou položku. Přenáší name/state/last_success_at/consecutive_failures/processed_count/interval_sec a případné outcome; raw last_error a osobní pole nejsou kopírována. Souhrn: pravdivé all_ok→ok, jinak missing nebo failing→degraded, jinak stale→stale, jinak unknown. Nezávisle neověřuje konzistenci snapshotu, takže all_ok má přednost i před rozpornými seznamy. Chybné pravdivé typy rec mohou vyvolat výjimku; get_overview a get_system mají odlišné zachycení. Žádný start, restart či doručení upozornění.

**Souvislosti:** [Serverová pravidla a příklady](../../technika/dohled-server-jadro.md), [pravidla klienta](pravidla.md), [Přehled](../../dohled/prehled.md) a [Systém](../../dohled/system.md).

<a id="symbol-4683eb117d616c32"></a>
### `_potvrzeni_soukromi`

**ID:** `SYMBOL-4683eb117d616c32` · **Umístění:** `backend/services/admin_dashboard_service.py:176`

```python
_potvrzeni_soukromi() -> tuple[Optional[int], Optional[str], Optional[str]]
```

Převede nastavení potvrzení soukromí na trojici podkladů pro dohled.

**Vstupy, výsledek, účinky a meze:** Z int(settings.privacy_review_confirmed_for) při TypeError/ValueError udělá nulu. Hodnota nejvýše nula vrací (None,None,None), kladná pak počet a oříznuté ON/REF s prázdnými texty jako None. Nevaliduje kalendářní datum ani existenci rozhodnutí. Čte již vytvořené settings, ne prostředí souboru při každém volání. Používají privacy_review_limit a privacy_review_fields.

**Souvislosti:** [Zdroj a účinnost potvrzení](../../technika/kontakt-a-provozni-nastaveni.md), [serverová pravidla](../../technika/dohled-server-jadro.md) a [konfigurace](../../instalace/konfigurace-backendu.md).
