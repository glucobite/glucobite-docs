# Serverové sestavení Přehledu a Systému

[Reference](../README.md) · [Technický průchod](../../technika/dohled-server-system.md) · [Jádro pravidel](server-jadro.md)

Vlastník: vývoj backendu a provoz dohledu. Patnáct symbolů včetně vnořených resolverů. Ověřeno 57 izolovanými kontrolami původního kódu s náhradami závislostí, bez skutečné DB nebo storage sondy. Karta `_ingest_freshness.lambda#6` (řádek Syai) je doplněná 13. 11. 2026 statickým čtením zdroje a tyto kontroly ji nezahrnují. [Platnost](../../zmeny/vydani.md).

## Modul `backend/services/admin_dashboard_service.py`

<a id="symbol-a18c9ea48ff4bd33"></a>
### `_wearable_configured`

**ID:** `SYMBOL-a18c9ea48ff4bd33` · **Umístění:** `backend/services/admin_dashboard_service.py:441`

```python
_wearable_configured(db: AsyncSession) -> dict[str, Optional[bool]]
```

Zjistí, zda jednotlivou nositelnost používá alespoň jeden aktivní účet.

**Vstupy, výsledek, účinky a meze:** V _probe načte ID users s is_active=True a předá je platform_connected_users s callbackem pro izolaci sond. Množiny vlastníků převede na bool, None zachová jako neznámou očekávanost; počty ani ID nevrací. Chyba importu, SQL nebo registru vrátí {}. Samotná iterace owners.items() již leží mimo try, takže neplatný návrat například None může uniknout. Volá _ingest_freshness. Dotaz nefiltruje administrátory či servisní účty; přesné připojení definuje registr nositelností.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-75d381cc62d275da"></a>
### `_wearable_configured.lambda#1`

**ID:** `SYMBOL-75d381cc62d275da` · **Umístění:** `backend/services/admin_dashboard_service.py:461`

```python
lambda
```

Poskytne registru nositelností čerstvý izolační kontext pro každou jeho sondu.

**Vstupy, výsledek, účinky a meze:** Bezejmenný callback isolate bez argumentů zachytí db a vrátí _probe(db). Sám SQL nevykonává; registr jej použije přes async with. Vrací nový context manager při každém zavolání a nemá vlastní ochranu výjimek. Umožňuje izolaci dílčích zdrojů nad stejnou relací.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-d0bbc1f0b4137913"></a>
### `_ingest_freshness`

**ID:** `SYMBOL-d0bbc1f0b4137913` · **Umístění:** `backend/services/admin_dashboard_service.py:470`

```python
_ingest_freshness(db: AsyncSession) -> list[dict]
```

Sestaví šest platformních řádků čerstvosti a očekávanosti dat.

**Vstupy, výsledek, účinky a meze:** Pevné pořadí dexcom, libre, garmin, oura, health_connect a na konci syai (SYAI-1, zdroje `_CGM_SYAI_SOURCES` = `syai_app`); zdroj bez jakýchkoli dat zůstane `not_instrumented`. Čas now jednou na začátku; očekávanost z _wearable_configured. Běžné resolver dotazy v samostatném _probe, age=(now-last).total_seconds(), klasifikace před round(age,1), timestamp přes _iso. CGM má živý allowlist, Oura/HC kotvu created_at; maximum není omezeno na aktivní účty. Garmin má samostatnou per-metrickou cestu a jeho obecný resolver není volán. configured=False přepíše stav, nikoli časy. Selhání jednotlivé sondy dá unknown s None a zachovaným configured; chyba importů modelů nebo očekávanosti před cyklem může uniknout. U ne-Garmin času není před odčítáním normalizace na UTC: naivní timestamp může skončit unknown, budoucí dá záporné stáří. Volá get_system, nikoli klinická alarmová cesta.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-aeed662e87bfe247"></a>
### `_ingest_freshness._glucose`

**ID:** `SYMBOL-aeed662e87bfe247` · **Umístění:** `backend/services/admin_dashboard_service.py:486`

```python
_glucose(sources)
```

Najde nejnovější timestamp pouze ve vybraných skutečných CGM zdrojích.

**Vstupy, výsledek, účinky a meze:** Vnořená async funkce zachytí db, přijme sekvenci zdrojových klíčů a vykoná max(GlucoseReading.timestamp) s filtrem source.in_(sources). Vrátí scalar včetně None, nemá vlastní except ani savepoint; ty poskytuje vnější cyklus. Nefiltruje uživatele, aktivitu účtu ani stáří. Používají Dexcom a Libre callbacky. Simulátor, manual a další nevyjmenované zdroje tento dotaz neudržují čerstvý.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-6f244b921538a68f"></a>
### `_ingest_freshness._model_max`

**ID:** `SYMBOL-6f244b921538a68f` · **Umístění:** `backend/services/admin_dashboard_service.py:494`

```python
_model_max(model, col)
```

Najde nejnovější hodnotu vybraného časového sloupce modelu.

**Vstupy, výsledek, účinky a meze:** Vnořená async funkce vykoná select(max(getattr(model,col))) bez dalších filtrů a vrátí scalar. Používají Oura/HC callbacky s created_at. Garmin callback je definován s timestamp, ale současná zvláštní větev jej přeskočí. Chyby atributu a SQL zachytí až vnější sonda. Bez zápisu; jde o maximum napříč řádky všech účtů.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-2ffd13612e49bea2"></a>
### `_ingest_freshness.lambda#1`

**ID:** `SYMBOL-2ffd13612e49bea2` · **Umístění:** `backend/services/admin_dashboard_service.py:500`

```python
lambda
```

Spojí řádek Dexcom se dvěma povolenými živými zdroji.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrací coroutine _glucose pro dexcom_share a dexcom_g7. CGM čerstvost má 15/30minutové prahy, vyhodnocené až v hlavní funkci. Coroutine je awaitována uvnitř _probe. Nejde o přihlášení do Dexcom cloudu nebo stažení měření.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-7d3721885584f993"></a>
### `_ingest_freshness.lambda#2`

**ID:** `SYMBOL-7d3721885584f993` · **Umístění:** `backend/services/admin_dashboard_service.py:501`

```python
lambda
```

Spojí řádek Libre se čtyřmi povolenými živými zdroji.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrací coroutine _glucose pro libre_api, libre2, libre3 a libre_ble. Hlavní funkce přidá 15/30minutové prahy a izolaci. Zdroj manual nebo importované výzkumné řady tento callback nebere. Nevolá cloud nebo telefon.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-0a4d64966be6767e"></a>
### `_ingest_freshness.lambda#3`

**ID:** `SYMBOL-0a4d64966be6767e` · **Umístění:** `backend/services/admin_dashboard_service.py:502`

```python
lambda
```

Uchovává obecný resolver Garmin maxima v deklaraci registru.

**Vstupy, výsledek, účinky a meze:** Vytvořil by coroutine _model_max(GarminRealtimeReading,timestamp), ale současný cyklus pro key=garmin vstoupí do samostatné větve per metrika a skončí continue. Resolver proto není při běžném průchodu zavolán; jeho přítomnost není důkazem použitého algoritmu. Pravidla řádku a stáří dodává garmin_metric_freshness.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-c695f972d8124686"></a>
### `_ingest_freshness.lambda#4`

**ID:** `SYMBOL-c695f972d8124686` · **Umístění:** `backend/services/admin_dashboard_service.py:503`

```python
lambda
```

Spojí platformní řádek Oura s časem vložení denního spánku.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrátí _model_max(OuraDailySleep,created_at). Vnější funkce používá 36/72hodinové prahy a configured z registru připojení. Čas created_at není čas skončení spánku, posledního API přihlášení ani maximum všech Oura metrik.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-0f6c43577f3a8e5a"></a>
### `_ingest_freshness.lambda#5`

**ID:** `SYMBOL-0f6c43577f3a8e5a` · **Umístění:** `backend/services/admin_dashboard_service.py:504`

```python
lambda
```

Spojí platformní řádek Health Connect s vložením denního záznamu.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrátí _model_max(HealthConnectDaily,created_at). Vnější funkce použije 36/72hodinové prahy. Není to poslední čas měření každé jednotlivé metriky ani potvrzení aktuálního oprávnění telefonu; ty mají jiné průchody a zdroje.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-b4763452835e6c94"></a>
### `_ingest_freshness.lambda#6`

**ID:** `SYMBOL-b4763452835e6c94` · **Umístění:** `backend/services/admin_dashboard_service.py:507`

```python
lambda
```

Spojí řádek Syai s jediným povoleným živým zdrojem syai_app.

**Vstupy, výsledek, účinky a meze:** Vstupy: bez argumentů; uzavírá vnořenou funkci _glucose a konstantu _CGM_SYAI_SOURCES. Výsledek: coroutine _glucose(_CGM_SYAI_SOURCES), tedy maximum GlucoseReading.timestamp se zdrojem syai_app napříč všemi účty. Postup: Řádek syai je v registru zdrojů poslední, aby se pořadí dotazů starších zdrojů nezměnilo. Hlavní funkce coroutine awaituje uvnitř _probe a použije 15/30minutové prahy CGM. Účinky: žádné vlastní; jen čtení přes _glucose. Meze: Registr připojení zdroj syai nevede, configured je proto None a stav určuje jen věk dat. Zdroj, který nikdy nic nedodal, zůstane not_instrumented. Maximum není omezené na aktivní účty. Nevolá telefon ani cloud. Volající: Cyklus _ingest_freshness (resolver řádku syai). SYAI-1 (commit f0a5d2ea7, 26. 10. 2026). Blob souboru na HEAD je bajtově shodný s revizí d240ba394 (backend 1.55.1, nasazený 12. 11. 2026). Karta je doplněná statickým čtením zdroje 13. 11. 2026, izolované kontroly stránky ji nezahrnují; NOT_EXECUTED.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-54931e8b074cc2c0"></a>
### `_accounts_counts`

**ID:** `SYMBOL-54931e8b074cc2c0` · **Umístění:** `backend/services/admin_dashboard_service.py:731`

```python
_accounts_counts(db: AsyncSession)
```

Spočítá všechny, aktivní a administrátorské účty pro Přehled.

**Vstupy, výsledek, účinky a meze:** Jeden SQL dotaz s count(), count FILTER is_active IS True a count FILTER is_admin IS True nad User, obalený _probe. Administrátoři se počítají bez dodatečného filtru aktivity. Vrátí tři int; při jakékoli Exception včetně převodu vrátí tři None. Nejde o kohortu pacientů nebo připojených zařízení. Neaktivní počet dopočte get_overview odečtením.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-57bcd798bea46865"></a>
### `_real_patient_count`

**ID:** `SYMBOL-57bcd798bea46865` · **Umístění:** `backend/services/admin_dashboard_service.py:748`

```python
_real_patient_count(db: AsyncSession) -> Optional[int]
```

Spočítá neservisní účty v omezené množině aktivních uživatelů.

**Vstupy, výsledek, účinky a meze:** V _probe vybere User.id/email/created_via s is_active=True a LIMIT 10000 bez ORDER BY. Původní split_service_accounts vyřadí servisní způsoby vytvoření a explicitní servisní e-maily; is_admin sám není důvod vyřazení. Ven jde pouze délka seznamu pacientů, žádné e-maily nebo ID. Chyba vrací None. Volá get_overview pro privacy_review_fields. Při dosažení limitu je počet dolní mezí: pokud prvních 10000 řádků obsahuje jen servisní účty, vyjde 0 i při možných dalších pacientech mimo výběr. Komentář o zaručeném sepnutí pojistky nad limitem proto obecně neplatí.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-f5c3788135d3b935"></a>
### `_storage_state`

**ID:** `SYMBOL-f5c3788135d3b935` · **Umístění:** `backend/services/admin_dashboard_service.py:784`

```python
_storage_state() -> tuple[str, dict]
```

Převede výsledek aktivní kontroly úložiště na omezenou provozní projekci.

**Vstupy, výsledek, účinky a meze:** Await storage_health.check_upload_dir(); raw ok→ok, error→degraded, ostatní→unknown. Vrací jen writable, checked_at, stage a error_type, bez cesty a raw chyby. Při Exception čtyři None. Volají Přehled i Systém. Závislost může po stáří cache 300 sekund vykonat zápis, fsync, čtení, porovnání a smazání dočasné sondy a logovat výsledek; není to pouhé čtení statusu. Dokumentační test použil pouze náhradní provider, nikdy skutečný upload adresář.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-c52afd4abb088dd2"></a>
### `get_overview`

**ID:** `SYMBOL-c52afd4abb088dd2` · **Umístění:** `backend/services/admin_dashboard_service.py:815`

```python
get_overview(db: AsyncSession) -> dict
```

Sestaví lehký Přehled s infrastrukturou, účty a samostatnou pojistkou soukromí.

**Vstupy, výsledek, účinky a meze:** Postupně načte počty účtů, DB, migrace, snapshot úloh, storage a skutečné pacienty. Počítá inactive=total-active jen při obou známých hodnotách. Snapshot i jeho zpracování má společný try; chyba→scheduler unknown. API stav je ok, protože služba odpovídá. Clinical_cards unknown při total=None, jinak dle suppression; metadata kohorty používají total všech účtů, privacy pojistka jiný real_patients. Tři instrumentation příznaky jsou pevně False. Overall je nejhorší z DB/migrací/scheduleru/storage, bez počtů a privacy. Obálka runtime/fresh s počátečním now; fresh neprokazuje čerstvost všech závislých důkazů. Volá router overview. Čte DB a může přes storage provést dočasný souborový test; žádný zápis pacientských záznamů.

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).

<a id="symbol-3110d547c332df67"></a>
### `_update_check_state`

**ID:** `SYMBOL-3110d547c332df67` · **Umístění:** `backend/services/admin_dashboard_service.py:876`

```python
_update_check_state() -> dict | None
```

Bezpečně vloží stav kontroly nové verze do systémové odpovědi dohledu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Slovník get_state(), nebo None. Postup: Import a volání update_check_service.get_state(); jakákoli výjimka => None. Účinky: Může spustit kontrolu na pozadí. Chyby a meze: Chybu pohltí, aby nespadl /system. Volající: get_system (pole backend.update_check). Životnost: Bez vlastního stavu.

**Dostupnost:** Je v backendu 1.55.0 (`ca77f873d`, nasazen 10. 11. 2026 ve 20:21 a znovu 11. 11. v 6:37) i v backendu 1.55.1 (`d240ba394`, nasazen 12. 11. 2026 v 7:31 podle projektové evidence), který ho nemění.

**Souvislosti:** [Kontrola nové verze serveru](../backend/obnova-hesla-a-verze-serveru.md#kontrola-nove-verze-serveru), [stránka Systém](../../dohled/system.md).

<a id="symbol-810cfb6939e5e94b"></a>
### `get_system`

**ID:** `SYMBOL-810cfb6939e5e94b` · **Umístění:** `backend/services/admin_dashboard_service.py:885`

```python
get_system(db: AsyncSession) -> dict
```

Spojí technické sondy, verze a platformní ingest do systémové odpovědi.

**Vstupy, výsledek, účinky a meze:** Načte DB/migrace, snapshot úloh, ingest a storage. Try zachytí jen samotné získání snapshotu; _scheduler_summary mimo try může propagovat chybný typ. Celkové selhání _ingest_freshness také není zde pohlceno. Overall zahrne infrastrukturu a ingest stavy kromě not_configured. Data obsahují api, backend, database, migrations, schedulers, storage, ingest. BACKEND_VERSION a settings.latest_app_version se přenesou, app_update_url_set je bool po strip, skutečná URL se nevrací. Obálka runtime/fresh může mít celkový state stale; freshness zde patří sestavení odpovědi. Router system nemá vlastní záchyt těchto chyb. Vedle DB čtení může storage provider provést dočasnou souborovou sondu; žádný příkaz ke změně konfigurace, alarmů či migrací.

**Kontrola nové verze (B4, 11. 11. 2026):** B4 (11. 11. 2026): data.backend obsahuje navíc update_check = _update_check_state() (stav kontroly nové verze serveru); do celkového state obálky nevstupuje. Nasazeno od backendu 1.55.0 (ca77f873d); backend 1.55.1 (d240ba394, nasazen 12. 11. 2026) tuto funkci nezměnil. Hodnotu vyrábí [`_update_check_state`](#symbol-3110d547c332df67).

**Souvislosti:** [Serverový průchod](../../technika/dohled-server-system.md), [router a obálka](router-a-obalka.md), [registr nositelností](../backend/registr-wearables.md), [servisní účty a pacienti](../backend/dohled-pacientu.md) a [úložiště](../backend/zivotni-cyklus.md).
