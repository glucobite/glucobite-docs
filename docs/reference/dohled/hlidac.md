# Reference provozního hlídače dohledu

[Reference](../README.md) · [Technický průchod](../../technika/dohled-hlidac.md) · [Provozní návod](../../provoz/hlidac-dohledu.md) · [Katalog](../../dohled/upozorneni.md)

Vlastník: vývoj a provoz dohledu. Platnost podle [vydání](../../zmeny/vydani.md). Celý alerting.py, 52 vlastních symbolů a 178 izolovaných kontrol původního modulu. Tři metody z commitu `562be10e6` (17. 11. 2026), `HAAlertWatcher.backend_auth`, `HAAlertWatcher._read_all` a `HAAlertWatcher._startup_payload`, mají karty ze zdroje; izolované kontroly je nepokrývají. Funkce `_backend_nedosazitelny` z commitu `2de86dc6b` (19. 11. 2026, verze dohledu 1.18.1) má kartu ze zdroje; izolované kontroly ji také nepokrývají. Kanály, účty, čtečka stavů a čas byly explicitně syntetické. Žádný skutečný webhook, ping, backend nebo pacientská data nebyly použity.

## Modul `admin-dashboard/app/alerting.py`

<a id="symbol-2f3ec51dbb2bd3bb"></a>
### `AlertDefinition`

**ID:** `SYMBOL-2f3ec51dbb2bd3bb` · **Umístění:** `admin-dashboard/app/alerting.py:82`

```python
AlertDefinition()
```

Uchovává texty a cílovou stránku jednoho provozního upozornění.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass má povinné message, reminder, path a volitelné recovery=None. Statické instance jsou v ALERTS, dynamické vznikají z konkrétních stavů. Sama nekontroluje URL, formátovací značky ani pravdivost textu a nic neodesílá. _payload použije explicitní recovery přednostně; bez něj odvozuje zotavení omezenými textovými náhradami. Frozen neověřuje typy konstruktoru.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-b9980d853298045b"></a>
### `_selhala_definition`

**ID:** `SYMBOL-b9980d853298045b` · **Umístění:** `admin-dashboard/app/alerting.py:343`

```python
_selhala_definition(status: dict, *, predmet: str, log: str) -> AlertDefinition
```

Připraví zprávu o doloženém selhání zálohy podle předaného statusu.

**Vstupy, výsledek, účinky a meze:** status:dict, keyword predmet/log. Celočíselný failures_count mimo bool vloží jako počet po sobě; neprázdný text last_error omezí na prvních 160 znaků. Číselné age_hours mimo bool přidá zaokrouhlené na celé hodiny. Vrací AlertDefinition pro /system bez explicitního recovery. Neověřuje nezápornost, konečnost ani důvod selhání; nečistí libovolný soukromý obsah last_error. Volající nas/backup/server helper musí předat správně omezený status. Bez I/O.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-82f8cfb7580ac4a2"></a>
### `_q24_do_telefonu`

**ID:** `SYMBOL-82f8cfb7580ac4a2` · **Umístění:** `admin-dashboard/app/alerting.py:380`

```python
_q24_do_telefonu(status: dict) -> bool
```

Rozliší, zda nové selhání po posledním úspěchu již splňuje práh zprávy.

**Vstupy, výsledek, účinky a meze:** Pro jiný reason než failing nebo nepravdivé failing_po_uspechu vrací True. Jinak stačí failures_count int mimo bool alespoň 2; pokud ne, age_hours int/float mimo bool alespoň 52. Chybějící nebo nevhodné typy v této větvi vedou k False. Není to obecný test zálohy; aplikuje pouze odklad jedné doložené chyby po úspěchu. Používá _apply_backup_files, který předem vybírá relevantní stav. Bez I/O.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-c38dadfe78b0fe88"></a>
### `stari_potvrzenky`

**ID:** `SYMBOL-c38dadfe78b0fe88` · **Umístění:** `admin-dashboard/app/alerting.py:403`

```python
stari_potvrzenky(status: dict) -> str
```

Sestaví krátkou větu o stáří dostupného dokladu.

**Vstupy, výsledek, účinky a meze:** Z status.get(age_hours) přijme int/float mimo bool a formátuje .0f hodin; jinak text o chybějící čerstvé potvrzence. Samostatně nekontroluje konečnost, kladnost ani existenci skutečného souboru. Používají definice záloh a úklidu. Text neprokazuje, kdy samotná práce proběhla, pouze popisuje předaný status. Bez I/O.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-081112d02f8f3dbb"></a>
### `nas_copy_definition`

**ID:** `SYMBOL-081112d02f8f3dbb` · **Umístění:** `admin-dashboard/app/alerting.py:420`

```python
nas_copy_definition(status: dict) -> AlertDefinition
```

Zvolí zprávu pro stav druhé kopie záloh na NAS.

**Vstupy, výsledek, účinky a meze:** status.reason=failing deleguje _selhala_definition. Důvod v PROVEN_FAILURE_REASONS vede k textu o prázdné kopii; ostatní k NEVÍME, zda kopie proběhla, doplněnému stářím potvrzenky a logem. Vrací AlertDefinition pro /system, bez odeslání a bez explicitního recovery. Množina obsahuje také not_encrypted, takže helper sám nevynucuje konzistenci konkrétního důvodu a slovního vysvětlení; statusové čtečky se posuzují samostatně.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-59f1a7306032481d"></a>
### `backup_definition`

**ID:** `SYMBOL-59f1a7306032481d` · **Umístění:** `admin-dashboard/app/alerting.py:480`

```python
backup_definition(status: dict) -> AlertDefinition
```

Připraví naléhavý text k hlavní denní záloze.

**Vstupy, výsledek, účinky a meze:** Funkce přijme status:dict. Failing → společný formát selhání, PROVEN_FAILURE_REASONS → prázdná záloha, jinak neznámý výsledek s výzvou k ověření logu a údajem o stáří. Vrací definici /system bez explicitního recovery. Sama nespouští zálohu, nečte archiv a nepřepočítává jeho použitelnost. Volá ji _apply_backup_files pro kritický lokální status.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-d7d36ce7d1c02783"></a>
### `server_backup_definition`

**ID:** `SYMBOL-d7d36ce7d1c02783` · **Umístění:** `admin-dashboard/app/alerting.py:538`

```python
server_backup_definition(status: dict) -> AlertDefinition
```

Rozliší nešifrovanou, neúspěšnou a nedoloženou zálohu celého serveru.

**Vstupy, výsledek, účinky a meze:** Reason not_encrypted má první samostatnou větev; failing používá _selhala_definition, další PROVEN_FAILURE_REASONS text o prázdném archivu a ostatní NEVÍME s logem. Vrací AlertDefinition /system. Výrazné texty včetně označení úniku jsou formulací programu nad reason; helper sám nezkoumá skutečný obsah archivu, přístup dalších osob ani zařízení. Neodesílá zprávu a nemá vlastní recovery.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-fe3c52259a69d2fa"></a>
### `cleanup_definition`

**ID:** `SYMBOL-fe3c52259a69d2fa` · **Umístění:** `admin-dashboard/app/alerting.py:597`

```python
cleanup_definition(status: dict) -> AlertDefinition
```

Sestaví aktuální zprávu o úklidu dat při chybě nebo chybějícím důkazu.

**Vstupy, výsledek, účinky a meze:** Pro reason=failing vloží celočíselný počet selhání mimo bool a text ÚKLID DAT SELHAL. Jinak použije NEVÍME a stari_potvrzenky. V obou případech přidá log a explicitní recovery převzaté z ALERTS[cleanup]. Vrací definici /system. Neověřuje, které řádky skutečně zůstaly uloženy, a nesmí být interpretována jako samostatná kontrola všech retenčních povinností. Bez I/O.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-0afa9bccfba69406"></a>
### `cert_definition`

**ID:** `SYMBOL-0afa9bccfba69406` · **Umístění:** `admin-dashboard/app/alerting.py:711`

```python
cert_definition(status: dict) -> AlertDefinition
```

Vybere text pro konkrétní důvod certifikátového statusu.

**Vstupy, výsledek, účinky a meze:** Str(status.get(reason)) hledá v _CERT_ALERT_TEXTS. Známé expiring_soon,expiring_soon_stale,wrong_issuer,verify_failed,empty_artifact vytvoří definici /system se společným explicitním zotavením. Neznámý důvod vrátí původní statický ALERTS[cert]. Neprovádí TLS spojení, kontrolu certifikátu ani ověření komunikace hodinek. Texty vycházejí z důvodu předaného čtečkou, nikoli z nového měření helperu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-bb69f735f10f0383"></a>
### `_listed`

**ID:** `SYMBOL-bb69f735f10f0383` · **Umístění:** `admin-dashboard/app/alerting.py:760`

```python
_listed(keys: list[str]) -> str
```

Zkrátí seznam zdrojů pro čitelnou poplachovou zprávu.

**Vstupy, výsledek, účinky a meze:** Přijme list[str], vezme první INGEST_SOURCES_IN_MESSAGE, standardně 3, přeloží ingest_source_list a případný zbytek připojí jako a N další. Prázdný seznam dává prázdný text. Zachovává pořadí, neřadí ani nededuplikuje. Chyby neplatných vstupů se nepřevádějí na obecnou náhradu. Volá dynamická definice ingestu; bez I/O.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-88c9a7a94590898c"></a>
### `pocet_uctu_cesky`

**ID:** `SYMBOL-88c9a7a94590898c` · **Umístění:** `admin-dashboard/app/alerting.py:774`

```python
pocet_uctu_cesky(pocet: int) -> str
```

Skloňuje počet účtů pro upozornění na nedoložený souhlas.

**Vstupy, výsledek, účinky a meze:** pocet:int; pro 1 vrací 1 účet SBÍRÁ, pro 2 až 4 účty SBÍRAJÍ, jinak účtů SBÍRÁ s vloženým číslem. Sama neověří typ či nezápornost. Počet připravuje _apply_consent_collection převodem int. Text popisuje provozní indikátor účtů; helper nevykonává sběr ani právní posouzení souhlasu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-928eb67968981b68"></a>
### `_state`

**ID:** `SYMBOL-928eb67968981b68` · **Umístění:** `admin-dashboard/app/alerting.py:789`

```python
_state(value: object) -> str | None
```

Přečte stav z textu nebo jednoduché stavové struktury.

**Vstupy, výsledek, účinky a meze:** value:object. Je-li str, vrátí jej; je-li dict s textovým state, vrátí toto pole; jinak None. Neprovádí trim, sjednocení velikosti písmen ani kontrolu povolené množiny. Používá evaluate_sources a ingest. Bez I/O a změny původní hodnoty.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-2dde40e7eb748e32"></a>
### `_auth_odmitnuto`

**ID:** `SYMBOL-2dde40e7eb748e32` · **Umístění:** `admin-dashboard/app/alerting.py:797`

```python
_auth_odmitnuto(sources: dict[str, dict]) -> bool
```

Rozpozná explicitní odmítnutí autentizace v libovolném zdroji.

**Vstupy, výsledek, účinky a meze:** sources:dict[str,dict]; vrací any pro dict obálku s error_code unauthenticated/admin_required. Jiné chyby, například timeout, vrací False, nikoli třetí stav nevíme. Nehodnotí data, state či skutečnou roli. Používá run_cycle a _cteni_prokazane. Tento přesný bool má důsledky pro reset počítadla ztráty přístupu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-5a9cff499bead12f"></a>
### `_backend_nedosazitelny`

**ID:** `SYMBOL-5a9cff499bead12f` · **Umístění:** `admin-dashboard/app/alerting.py:805`

```python
_backend_nedosazitelny(sources: dict[str, dict]) -> bool
```

Rozpozná, že backend v tomto cyklu neodpověděl na klíčová čtení.

**Vstupy, výsledek, účinky a meze:** sources:dict[str,dict]; vrací True, když obálka `overview` nebo `patients` je dict s error_code ze sady UNREACHABLE_ERRORS (`source_unavailable`, `timeout`), jinak False. Ostatní zdroje ani jiné kódy (například `upstream_error`) nerozhoduje. Důvod: při výpadku backendu s převzatým tokenem `DashboardApiClient.get` nevyhazuje výjimku, ale vrací náhradní obálku se `source_unavailable`, takže dřív zůstalo `backend_auth` celý výpadek `ok`. Volá ji jen run_cycle, a to jen když čtení neskončilo odmítnutím oprávnění; výsledek řídí pouze hodnotu `unreachable` vlastnosti backend_auth. Poplachy, observed, počítadla ani deadman ping na ní nezávisí. Nečte backend a nic nemění. Kód od commitu `2de86dc6b` (19. 11. 2026), verze dohledu 1.18.1. Test: [Testy oprav serveru z 19. 11. 2026](../testy/opravy-serveru-20261119-nedosazitelny-backend-health-check-a-datum-metodiky.md).

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).


<a id="symbol-4eb0c462059b5eff"></a>
### `_cteni_prokazane`

**ID:** `SYMBOL-4eb0c462059b5eff` · **Umístění:** `admin-dashboard/app/alerting.py:819`

```python
_cteni_prokazane(sources: dict[str, dict]) -> bool
```

Prověří minimální podmínku pro odeslání deadman pingu.

**Vstupy, výsledek, účinky a meze:** Nejprve odmítne jakoukoli explicitní auth chybu přes _auth_odmitnuto. Potom musí overview a patients existovat jako dict bez pravdivého error_code. Nevyžaduje jejich data, platnou smlouvu nebo čerstvý stav; i prázdné dicty tímto helperem projdou. Volající run_cycle navíc požaduje neaktivní backend problém. Samotný helper nedokládá úplnost přečtených pacientských dat a nic neodesílá.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-bf7d40504aa13862"></a>
### `evaluate_sources`

**ID:** `SYMBOL-bf7d40504aa13862` · **Umístění:** `admin-dashboard/app/alerting.py:837`

```python
evaluate_sources(sources: dict[str, dict], *, ingest_expected: Container[str] | None=None) -> dict[str, bool]
```

Sestaví okamžitou mapu provozních komponent a jejich problémových stavů.

**Vstupy, výsledek, účinky a meze:** Sources a volitelné ingest_expected. Nejprve vloží evaluate_patients. Backend je True při kritickém state kterékoli obálky nebo vyjmenované chybě nedostupnosti, ne při samotné auth chybě. Spojí overview.data.system a system.data s předností system. Známé textové stavy DB/migrací/plánovače/úložiště posoudí is_unhealthy, backup.ok negací bool. Model runtime je kritický jen ve CRITICAL_STATES, rollback cokoli mimo clear. Párování při číselném attempts>0 a paired<=0. Ingest list přes classify_ingest s očekávanými zdroji, serverové chyby problém kromě alive/disabled. Chybějící podklady většinou vynechají klíč. Neprovádí hysterézi nebo doručení; nevynucuje úplný vstupní kontrakt.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-5be935edfb06d016"></a>
### `patient_definitions`

**ID:** `SYMBOL-5be935edfb06d016` · **Umístění:** `admin-dashboard/app/alerting.py:1002`

```python
patient_definitions(sources: dict[str, dict]) -> dict[str, AlertDefinition]
```

Sestaví texty upozornění pro právě dostupné pacientské řádky.

**Vstupy, výsledek, účinky a meze:** Ze _patient_rows vezme textový label, první tři textové důvody přeloží patient_reason_text a zbytek shrne počtem. Vrací dict patient:\<label> → AlertDefinition s cestou /patients a explicitním zotavením sledování. Neověřuje vzor pseudonymu ani soukromí libovolného labelu; tuto kontrolu má provést specializovaný API klient. Duplicita labelu přepíše definici. Bez síťového odesílání.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-853fdba8db04f6a7"></a>
### `_patient_rows`

**ID:** `SYMBOL-853fdba8db04f6a7` · **Umístění:** `admin-dashboard/app/alerting.py:1033`

```python
_patient_rows(sources: dict[str, dict]) -> list[dict]
```

Vybere použitelné pacientské řádky z obálky pro hlídače.

**Vstupy, výsledek, účinky a meze:** Přijme sources. Patients s pravdivým error_code nebo state unknown/stale →[]. Jinak data musí být dict a patients list; vrátí pouze jeho dict položky. Samotné jiné stavy neodmítá, nevaliduje label ani počet pacientů. Chybějící řádek neznamená zotaveného pacienta: navazující evaluator jeho klíč vůbec nevloží. Používají definice, pacientské stavy a aktualizace APK.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-f72428cfa141a74d"></a>
### `evaluate_patients`

**ID:** `SYMBOL-f72428cfa141a74d` · **Umístění:** `admin-dashboard/app/alerting.py:1047`

```python
evaluate_patients(sources: dict[str, dict]) -> dict[str, bool]
```

Převede dostupný provozní stav pacienta na bool kandidáta poplachu.

**Vstupy, výsledek, účinky a meze:** Pro _patient_rows vyžaduje textové label i state. Klíč patient:\<label> je True pouze při členství v PATIENT_PAGING_STATES, nyní critical; unknown/degraded/not_started a další texty jsou False. Nevalidní řádek se přeskočí, duplicitní label přepíše předchozí výsledek. Nevyhodnocuje samotné CGM ani zvuk alarmu. Používá evaluate_sources jako první vloženou skupinu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-65632763629c4573"></a>
### `_error_pipeline_state`

**ID:** `SYMBOL-65632763629c4573` · **Umístění:** `admin-dashboard/app/alerting.py:1064`

```python
_error_pipeline_state(sources: dict[str, dict]) -> str | None
```

Vybere stav serverového kanálu hlášení chyb.

**Vstupy, výsledek, účinky a meze:** Ze sources.errors.data.channels.server.pipeline.state vrátí text nebo None. Nehodnotí mobilní kanál, počet chyb ani jejich stáří. Očekává vnořené struktury odpovídající klientskému kontraktu; nepravdivé hodnoty nahrazuje {}, ale pravdivý objekt nesprávného typu může vyvolat chybu. Používá evaluate_sources pro error_telemetry.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-966338a4e9a0f8e8"></a>
### `_ErrorSlice`

**ID:** `SYMBOL-966338a4e9a0f8e8` · **Umístění:** `admin-dashboard/app/alerting.py:1072`

```python
_ErrorSlice()
```

Uchovává počet událostí jednoho druhu chyby a jeho poslední čas.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass se dvěma poli events:int a last_seen:datetime|None. Vytváří _error_slices a čte _collect_error_notables. Nemá automatickou validaci nezápornosti nebo časového pásma, trvalé úložiště ani I/O. Počet je snímek agregace, ne přírůstek vypočtený samotnou dataclass.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-4289d4d1e6c239d4"></a>
### `_parse_seen_at`

**ID:** `SYMBOL-4289d4d1e6c239d4` · **Umístění:** `admin-dashboard/app/alerting.py:1084`

```python
_parse_seen_at(value: object) -> datetime | None
```

Převede poslední čas chyby na datetime s pásmem.

**Vstupy, výsledek, účinky a meze:** Netext a prázdný text →None. Jinak fromisoformat po nahrazení Z za +00:00; ValueError →None. Naive čas dostane UTC, čas s pásmem se zachová. Neprovádí vlastní kontrolu budoucnosti; tu má textový _error_age_label. Používá _error_slices, bez I/O.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-b839a8190dc0e846"></a>
### `_error_slices`

**ID:** `SYMBOL-b839a8190dc0e846` · **Umístění:** `admin-dashboard/app/alerting.py:1095`

```python
_error_slices(sources: dict[str, dict]) -> dict[str, _ErrorSlice] | None
```

Sjednotí druhy chyb serverového a celkového řezu bez dvojího započtení stejného klíče.

**Vstupy, výsledek, účinky a meze:** Errors s error_code, unknown/stale nebo nedict data →None, tedy neplatné pozorování. Server channels.server.slices.kind se čte první, klíč přes _safe_error_key a číselné events přes int; bool i float jsou přijaty, desetinná část se ořízne. Serverové položky dostanou prefix server:. Celkový slices.kind se stejným vyčištěným serverovým klíčem přeskočí. Duplicity mohou přepsat hodnotu. Vrací mapu _ErrorSlice, platná prázdná data mohou dát {}. Neověřuje nezápornost ani všechny vnořené typy; převod nekonečna/NaN může vyvolat chybu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-592b7e810c315d70"></a>
### `_error_age_label`

**ID:** `SYMBOL-592b7e810c315d70` · **Umístění:** `admin-dashboard/app/alerting.py:1146`

```python
_error_age_label(last_seen: datetime | None, now: datetime) -> str
```

Vyjádří stáří posledního výskytu chyby v minutách, hodinách či dnech.

**Vstupy, výsledek, účinky a meze:** last_seen:datetime|None a now:datetime. None nebo budoucnost o více než 1h → stáří neznámé. Jinak celočíselné minuty podlahou, nejméně 0; pod 60 min vypíše minuty, pod 48h celé hodiny, potom celé dny. Přesná budoucnost 1h ještě dává 0min. Časy musí být odečitatelné; helper nechytá chybu směsi naive/aware. Používá souhrnná zpráva chyb, bez I/O.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-4a77546633dfe4e0"></a>
### `_safe_error_key`

**ID:** `SYMBOL-4a77546633dfe4e0` · **Umístění:** `admin-dashboard/app/alerting.py:1167`

```python
_safe_error_key(value: object) -> str | None
```

Omezí znaky a délku technického klíče chyby ve zprávě.

**Vstupy, výsledek, účinky a meze:** Netext →None. Z textu odstraní znaky mimo ASCII písmena,číslice,_.:/{}\- a mezeru, ořízne okraje a ponechá prvních 48 znaků; prázdný výsledek →None. Není to plná anonymizace nebo jedinečný hash: různé vstupy mohou po čištění kolidovat a ASCII identifikátor může zůstat čitelný. Volá _error_slices. Bez I/O.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-baa3576fa1986980"></a>
### `post_webhook`

**ID:** `SYMBOL-baa3576fa1986980` · **Umístění:** `admin-dashboard/app/alerting.py:1174`

```python
post_webhook(url: str, payload: dict[str, str], timeout_seconds: float=4.0) -> None
```

Odešle jednu JSON zprávu na danou webhookovou adresu.

**Vstupy, výsledek, účinky a meze:** url:str,payload:dict[str,str],timeout_seconds=4.0. JSON serializuje kompaktně do UTF-8 a vnitřní send spustí přes asyncio.to_thread. Sama neprovádí deduplikaci, retry nebo volbu příjemce. Serializace probíhá před vláknem; neserializovatelný obsah může vyvolat chybu. Výchozí sender hlídače, ale při dokumentování byl transport výhradně paměťový. Úspěšný návrat dokládá HTTP přijetí, nikoli zprávu přečtenou člověkem.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-6c0f2dc42d7d7d40"></a>
### `post_webhook.send`

**ID:** `SYMBOL-6c0f2dc42d7d7d40` · **Umístění:** `admin-dashboard/app/alerting.py:1177`

```python
send() -> None
```

Vykoná blokující HTTP POST připravené zprávy.

**Vstupy, výsledek, účinky a meze:** Vnitřní callback uzavírá url,body a timeout; vytvoří urllib Request s Content-Type/Accept application/json a metodouPOST. Urlopen otevře v context manageru, akceptuje libovolný status 200–299 a tělo nečte. URLError,TimeoutError,OSError v transportu převádí na OSError(webhook_unavailable) bez původní příčiny. Konstrukce Request je před try, takže její chyba nemusí být obalena. Standardní pravidla urllib včetně přesměrování nejsou zde zvlášť omezena.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-d872517d2f63422b"></a>
### `_default_ping`

**ID:** `SYMBOL-d872517d2f63422b` · **Umístění:** `admin-dashboard/app/alerting.py:1194`

```python
_default_ping(url: str, timeout_seconds: float=4.0) -> None
```

Vyšle jednoduchý GET jako výchozí potvrzení externímu deadman dohledu.

**Vstupy, výsledek, účinky a meze:** url:str,timeout_seconds=4.0; vnitřní send spustí přes asyncio.to_thread a vrátí None. Neposílá payload pacientů a nečte tělo odpovědi; samotná URL ovšem určuje identitu kontrolované služby. Není to plánovač pingu ani nastavení vzdáleného upozornění. Používá _ping_deadman, pokud konstruktor nedostal vlastní pinger.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-77f46f6057a92d97"></a>
### `_default_ping.send`

**ID:** `SYMBOL-77f46f6057a92d97` · **Umístění:** `admin-dashboard/app/alerting.py:1201`

```python
send() -> None
```

Provede blokující GET a zkontroluje jeho HTTP výsledek.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů vytvoří Request(url,method=GET), otevře urlopen s timeoutem a požaduje status 200–299. URLError,TimeoutError,OSError převádí na OSError(ping_unavailable). URL ani jiné podrobnosti původní chyby se touto výjimkou neposílají dál. Konstrukce Request je mimo try. Bez vlastní persistence, opakování a změny konfigurace vzdálené služby.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-bc2f94e73a6ff491"></a>
### `HAAlertWatcher`

**ID:** `SYMBOL-bc2f94e73a6ff491` · **Umístění:** `admin-dashboard/app/alerting.py:1213`

```python
HAAlertWatcher()
```

Řídí cyklické čtení provozních podkladů a oznámení jejich změn.

**Vstupy, výsledek, účinky a meze:** Instance drží klienta a přihlašovací údaje hlídače, hlavní/volitelný kanál, deadman, čtečku potvrzenek, hodiny a paměť stavů. Má oddělené stavy komponent, doby odeslání, očekávané zdroje, párování stínu a frontu změn chyb. Spouští ji lifespan hlavního webu. Restart tyto stavy ztratí; nejsou zde sdílené úložiště, zámek proti souběžnému run_cycle nebo víceprocesová koordinace. Jde o správní dohled, ne přímé zdravotní alarmy telefonu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-963e1fc8c7d3d6b7"></a>
### `HAAlertWatcher.__init__`

**ID:** `SYMBOL-963e1fc8c7d3d6b7` · **Umístění:** `admin-dashboard/app/alerting.py:1214`

```python
__init__(self, *, client: DashboardApiClient, admin_username: str, admin_password: str, webhook_url: str, dashboard_url: str, interval_seconds: float=300, reminder_hours: float=3, sender: Callable[[str, dict[str, str]], Awaitable[None]]=post_webhook, now: Callable[[], datetime] | None=None, secondary_webhook_url: str | None=None, deadman_ping_url: str | None=None, pinger: Callable[[str], Awaitable[None]] | None=None, backup_reader: Callable[[], dict[str, dict]] | None=None, announce_startup: bool=False) -> None
```

Sestaví hlídače a jeho počáteční paměť bez spuštění cyklu.

**Vstupy, výsledek, účinky a meze:** Keyword-only client,admin_username/password,webhook_url,dashboard_url; interval 300s,reminder 3h a rozšiřující sender,now,sekundární URL,deadman URL,pinger,backup_reader a od commitu `562be10e6` announce_startup (výchozí False; verze dohledu 1.18.0, nasazená 18. 11. 2026 z revize `d47ce4be4`; dřívější dohled 1.17.19 z revize `035b7b1a9` tuto změnu neměl). Webhooky a deadman musí odpovídat http(s) bez mezer; jde jen o regex, ne důkaz dostupnosti. Dashboard URL pouze rstrip(/). Interval nejméně1, reminder nejméně 0 převede na timedelta; nekonečno může vyvolat OverflowError. Prázdné volitelné URL →None, chybějící now →čas Prahy, pinger →výchozí GET. Vytvoří prázdné stavy,credentialsNone,čítače 0, příznak čekající zprávy po spuštění podle announce_startup a stav backend_auth unknown, který čte vlastnost backend_auth pro /health a /ready dohledu. V provozu announce_startup=True předává _build_alert_watcher. Samotný konstruktor nečte secrety ani nevolá backend.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-51e3bce25bb9cce9"></a>
### `HAAlertWatcher.__init__.lambda#1`

**ID:** `SYMBOL-51e3bce25bb9cce9` · **Umístění:** `admin-dashboard/app/alerting.py:1272`

```python
lambda
```

Dodá výchozí čas hlídače v pásmu Europe/Prague.

**Vstupy, výsledek, účinky a meze:** Callback bez argumentů vrací datetime.now(PRAGUE). Použije se jen při nepředání pravdivého now. Čas je s pásmem a řídí připomínky i razítka; není monotónní a změna systémových hodin může ovlivnit rozdíly. Syntetické testy používaly explicitní řízené hodiny. Callback sám nespouští cyklus ani I/O.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-614b7e52c8451274"></a>
### `HAAlertWatcher.backend_auth`

**ID:** `SYMBOL-614b7e52c8451274` · **Umístění:** `admin-dashboard/app/alerting.py:1325`

```python
backend_auth(self) -> str
```

Oznámí, zda se hlídač v posledním cyklu přihlásil k backendu a směl číst.

**Vstupy, výsledek, účinky a meze:** Vlastnost (`@property`) bez parametrů. Výsledek: text `ok`, `unauthenticated`, `unreachable` nebo `unknown`. Vrátí `_backend_auth`. Konstruktor ho nastaví na `unknown`; `run_cycle` ho po každém čtení přepíše: odmítnuté přihlášení (401/403) dá `unauthenticated`, backend, který v cyklu neodpověděl (od commitu `2de86dc6b`, verze dohledu 1.18.1), `unreachable`, přijaté `ok`, nezjištěný stav `unknown`. Účinky: žádné; nečte backend ani nemění stav. Je to paměť posledního cyklu, ne nové ověření. Po restartu platí `unknown` až do prvního cyklu. O doručení poplachů nic neříká. Volající: `create_app.backend_auth_status` v `main.py`, který hodnotu dává do pole `backend_auth` odpovědí `/ready` a `/health`. Test: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md). Životní cyklus: existuje po celou dobu instance hlídače; mění se jen v `run_cycle`. Kód od `562be10e6` (17. 11. 2026), verze dohledu 1.18.0, nasazené 18. 11. 2026 z revize `d47ce4be4`. Předchozí dohled 1.17.19 (`035b7b1a9`) ho neměl.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-5c2bbdfee0b2bb9d"></a>
### `HAAlertWatcher.has_secondary_channel`

**ID:** `SYMBOL-5c2bbdfee0b2bb9d` · **Umístění:** `admin-dashboard/app/alerting.py:1335`

```python
has_secondary_channel(self) -> bool
```

Oznámí přítomnost sekundární adresy v sestaveném hlídači.

**Vstupy, výsledek, účinky a meze:** Property bez parametrů vrací _secondary_webhook_url is not None. Nečte soubor secretu, nezkouší síť ani poslední úspěch. Hodnotu používá main.alerting_channels na Systému. True se tedy nesmí zaměnit s potvrzeným doručením či nezávislostí infrastruktury příjemce.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-3944c149ac05529f"></a>
### `HAAlertWatcher.has_deadman_ping`

**ID:** `SYMBOL-3944c149ac05529f` · **Umístění:** `admin-dashboard/app/alerting.py:1346`

```python
has_deadman_ping(self) -> bool
```

Oznámí, zda má sestavený hlídač adresu deadman pingu.

**Vstupy, výsledek, účinky a meze:** Property vrací _deadman_ping_url is not None. Nevypovídá o posledním pingu, konfiguraci vzdálené služby ani tom, zda upozorní člověka. Main ji předává do přehledu kanálů. Bez I/O a změny stavu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-9d13d7b32829f31b"></a>
### `HAAlertWatcher._fetch_sources`

**ID:** `SYMBOL-9d13d7b32829f31b` · **Umístění:** `admin-dashboard/app/alerting.py:1350`

```python
_fetch_sources(self) -> dict[str, dict]
```

Sekvenčně načte devět zdrojů pomocí vlastní backendové relace hlídače.

**Vstupy, výsledek, účinky a meze:** Pokud credentialsNone, nejprve client.login(username,password), poté access token. Načte overview,system,models,system/ingest-health,model-a/status,model-a/shadow7d,errors/top7d, specializované get_patient_ops a accounts-consents. Čtení provádí pomocná metoda _read_all a vrací mapu obálek. Od commitu `562be10e6` (verze dohledu 1.18.0, nasazená 18. 11. 2026 z revize `d47ce4be4`; dřívější dohled 1.17.19 z revize `035b7b1a9` tuto změnu neměl): byl-li token převzat z dřívějšího cyklu a aspoň jedna odpověď nese auth chybu (401/403), zaloguje alert_watcher.relogin_after_auth_error, token zahodí a v témže cyklu se jednou přihlásí a načte vše znovu. Auth chyba po čerstvém přihlášení se už neopakuje: nastaví credentialsNone pro další cyklus a mapa jde dál s odmítnutím. Chyba samotného přihlášení se šíří do run_cycle. Neprovádí proaktivní refresh tokenu. Volá run_cycle přes to_thread, ale uvnitř jsou čtení sekvenční. Neočekávaná chyba může zabránit dokončení celé mapy; není zde per-source gather.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-8fe85c7a91763ad2"></a>
### `HAAlertWatcher._read_all`

**ID:** `SYMBOL-8fe85c7a91763ad2` · **Umístění:** `admin-dashboard/app/alerting.py:1373`

```python
_read_all(self) -> dict[str, dict]
```

Jednou přečte všech devět zdrojů hlídače s platným přihlášením.

**Vstupy, výsledek, účinky a meze:** Bez parametrů; používá klienta, přihlašovací jméno a heslo hlídače a uložené přihlašovací údaje. Výsledek: slovník s klíči `overview`, `system`, `models`, `ingest`, `model_a`, `shadow`, `errors`, `patients` a `accounts`; hodnoty jsou odpovědi klienta. Když přihlašovací údaje chybí, přihlásí se přes `client.login` a uloží je. Access tokenem pak postupně čte `/overview`, `/system`, `/models`, `/system/ingest-health`, `/model-a/status`, `/model-a/shadow` a `/errors/top` (obojí s oknem 7 dní), stav pacientů přes `get_patient_ops` (s kontrolou soukromí) a `/accounts-consents` (jen počty). Účinky: síťová čtení přes klienta dohledu; případně uloží nové přihlašovací údaje. Chyby přihlášení a klienta nezachytává; propadají do `_fetch_sources` a `run_cycle`. Opakování po odmítnutém převzatém tokenu řeší až `_fetch_sources`. Čtení jsou sekvenční, bez souběhu a bez vlastního časového limitu. Volající: `_fetch_sources`: jednou, a po odmítnutém převzatém tokenu v témže cyklu podruhé. Tělo převzalo čtení, které dřív leželo přímo v `_fetch_sources`. Životní cyklus: volá se v každém cyklu hlídače. Kód od `562be10e6` (17. 11. 2026), verze dohledu 1.18.0, nasazené 18. 11. 2026 z revize `d47ce4be4`. Předchozí dohled 1.17.19 (`035b7b1a9`) ho neměl.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-122d6b0573c2232e"></a>
### `HAAlertWatcher._definition`

**ID:** `SYMBOL-122d6b0573c2232e` · **Umístění:** `admin-dashboard/app/alerting.py:1398`

```python
_definition(self, component: str) -> AlertDefinition | None
```

Najde textovou definici komponenty s předností aktuální dynamické varianty.

**Vstupy, výsledek, účinky a meze:** component:str; vrací _dynamic.get(component) nebo ALERTS.get(component), případně None. Dynamická zpráva může uvést konkrétní zdroj, pacienta, souhlas, APK nebo důvod potvrzenky. None znamená, že _payload nemá co sestavit; samotná tato metoda nemění kritický stav a nic neodesílá. Dynamické definice se při úspěšném hlavním průchodu cyklu znovu sestavují.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-dd89887c18014098"></a>
### `HAAlertWatcher._payload`

**ID:** `SYMBOL-dd89887c18014098` · **Umístění:** `admin-dashboard/app/alerting.py:1415`

```python
_payload(self, component: str, severity: str, now: datetime) -> dict[str, str] | None
```

Sestaví údaje jedné zprávy a vybere text vzniku, připomínky či zotavení.

**Vstupy, výsledek, účinky a meze:** Component,severity,now; bez definice →None. Explicitní recovery má přednost při severity=recovery. Jinak critical použije message, jiné severity provedou šest textových náhrad nad message; reminder nakonec použije reminder.format(hours=nastavený interval). Vrací severity,component,message,url=dashboardURL+path,at=časPrahy na sekundy. Severity se nevaliduje. Odvození textu zotavení je omezené: migrations a storage v aktuálních definicích ponechají původní chybovou větu. Hodiny v připomínce jsou nastavený interval, ne přesná celková délka incidentu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-c5eb7e94bc48670a"></a>
### `HAAlertWatcher._apply_ingest_flow`

**ID:** `SYMBOL-c5eb7e94bc48670a` · **Umístění:** `admin-dashboard/app/alerting.py:1450`

```python
_apply_ingest_flow(self, sources: dict[str, dict], observed: dict[str, bool]) -> None
```

Doplní očekávané zdroje a dynamický problém toku dat z platformní sondy.

**Vstupy, výsledek, účinky a meze:** Sources,mutable observed. Čte system.data.ingest list; použitelné key/state/age. Not_configured odstraní klíč ze západky, jinak číselné age mimo bool <=30d přidá očekávání; záporné stáří neodmítá. Stará data již přidaný zdroj sama nevyřadí. classify_ingest s touto množinou poskytne offenders, jejich bool se ORuje s existujícím ingest_pipeline. Při odpojení a dřívějším problému vytváří explicitní zotavení říkající data nepřitekla. Při problému vypíše nejvýše 3 zdroje, Garmin doplní stale metrikami a u celé CGM skupiny odliší neplynoucí glykémii. Mutuje _ingest_expected,_dynamic,observed; neodesílá.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-461c460405769059"></a>
### `HAAlertWatcher._apply_consent_collection`

**ID:** `SYMBOL-461c460405769059` · **Umístění:** `admin-dashboard/app/alerting.py:1615`

```python
_apply_consent_collection(self, sources: dict[str, dict], observed: dict[str, bool]) -> None
```

Připraví provozní oznámení účtů bez doloženého souhlasu.

**Vstupy, výsledek, účinky a meze:** Accounts obálku s error_code nebo unknown/stale/suppressed přeskočí. Vyžaduje dict data.sber_bez_souhlasu a číselné sbira_bez_souhlasu mimo bool, převede int. Při počtu<=0 vloží False jen pokud nevime je číselné mimo bool a přesně 0; jinak stav nepozoruje. Kladný počet →True a dynamická definice s rozpisem odvolano/chybi, pokud jsou kladné. Neprovádí právní rozhodnutí, nezastavuje sběr a neodesílá výzvu do telefonu; čte indikátor služby. Nehlídá konečnost čísel. Consent komponenta je bez připomínek.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-c185f4995a1f5fbe"></a>
### `HAAlertWatcher._apply_app_outdated`

**ID:** `SYMBOL-c185f4995a1f5fbe` · **Umístění:** `admin-dashboard/app/alerting.py:1722`

```python
_apply_app_outdated(self, sources: dict[str, dict], observed: dict[str, bool]) -> None
```

Připraví stav a zprávu aktualizace APK pro použitelné pacientské řádky.

**Vstupy, výsledek, účinky a meze:** Nejnovější číslo získá latest_app_version_from_system, bez něj končí. Pro _patient_rows s textovým labelem volá app_update_verdict nad app.version. Unknown přeskočí; jinak observed[apk_outdated:label]=needs_update. Definice rozlišuje známou závadu matice a nastavenou adresu aktualizace, recovery uvádí verzi, kterou není potřeba měnit. Nic neposílá ani neinstaluje, samotná informace o URL neověří stažení. Chybějící pacient zůstává mimo observed a minulý stav se automaticky nesmaže.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-1c4b2ab9e0758e73"></a>
### `HAAlertWatcher._apply_shadow_stall`

**ID:** `SYMBOL-1c4b2ab9e0758e73` · **Umístění:** `admin-dashboard/app/alerting.py:1818`

```python
_apply_shadow_stall(self, sources: dict[str, dict], observed: dict[str, bool]) -> None
```

Udržuje hysterézi nedostatečného párování stínových predikcí.

**Vstupy, výsledek, účinky a meze:** Ze shadow.data čte číselné eligible_attempt_count a paired_count; bool také prochází kontrolou int/float. Pod 30 způsobilých vynuluje čítač i stalled a ponechá případný základní observed stav. Jinak ratio=paired/eligible: pod 0,35 čítač roste a od 2 cyklů stalledTrue; od 0,55 včetně oba stavy resetuje; mezi mezemi beze změny. Výsledek ORuje s existujícím shadow_pairing. Nízké cykly tak nemusejí být bezprostředně sousední, pokud mezi nimi leží mezilehlé pásmo. Nejde o klinickou přesnost modelu, ale technické párování. Neověřuje úplnou konzistenci nebo konečnost počtů.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-d370b957321170f2"></a>
### `HAAlertWatcher._apply_backup_files`

**ID:** `SYMBOL-d370b957321170f2` · **Umístění:** `admin-dashboard/app/alerting.py:1882`

```python
_apply_backup_files(self, observed: dict[str, bool]) -> None
```

Doplní stavy pěti lokálních potvrzenek nezávisle na backendovém čtení.

**Vstupy, výsledek, účinky a meze:** Bez backup_reader končí; chybu čtečky Exception loguje a ignoruje, nedict snapshot také ignoruje. Pro backup,backup_nas,server_backup,cert,cleanup přijme jen dict se stateok/error; navíc unknown+stale uNAS. Neprošlé _q24_do_telefonu klíč vynechá. Kritické stavy dostanou dynamickou definici. Hlavní backup používá observed.setdefault, takže již přítomný backendový stav má přednost; ostatní přepíše. Unknown nevytváří obecně zotavení. Čtení probíhá synchronně v cyklu a nemá vlastní timeout.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-39551cf04c489a50"></a>
### `HAAlertWatcher._collect_error_notables`

**ID:** `SYMBOL-39551cf04c489a50` · **Umístění:** `admin-dashboard/app/alerting.py:1982`

```python
_collect_error_notables(self, sources: dict[str, dict], now: datetime) -> None
```

Najde nové nebo prudce rostoucí druhy chyb a uchová je do odeslání.

**Vstupy, výsledek, účinky a meze:** Sources a now. _error_slices=None nic nezmění; platné pozorování zvýší počet cyklů, první 1 je pouze baseline. Nový klíč potřebuje nejméně1 událost; existující růst nejméně 25 a při kladném previous alespoň 3× previous. Předchozí oznámení klíče před méně než 6h kandidáta potlačí. Kandidáty vloží do _error_pending s důvodem a časem; u již čekajících klíčů aktualizuje novější last_seen. Nakonec baseline nahradí současnými počty. Není trvalá fronta; reset procesu ztratí baseline i pending. Neodesílá.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-4356809259900057"></a>
### `HAAlertWatcher._error_notice_payload`

**ID:** `SYMBOL-4356809259900057` · **Umístění:** `admin-dashboard/app/alerting.py:2046`

```python
_error_notice_payload(self, now: datetime) -> dict[str, str]
```

Sestaví jednu společnou zprávu pro čekající druhy chyb.

**Vstupy, výsledek, účinky a meze:** Now; klíče _error_pending seřadí lexikograficky, vypíše první 3 s důvodem a _error_age_label, zbytek počtem. Vrací critical payload pro app_errors, cestu /errors a časPrahy na sekundy. Počet znamená počet klíčů, nikoli součet všech událostí. Metoda frontu nemění; její vyprázdnění je až po úspěchu _deliver. Přímé volání s prázdnou frontou by sestavilo 0×, ale _flush předem kontroluje prázdnotu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-5515b5fb57279966"></a>
### `HAAlertWatcher._flush_error_notice`

**ID:** `SYMBOL-5515b5fb57279966` · **Umístění:** `admin-dashboard/app/alerting.py:2072`

```python
_flush_error_notice(self, now: datetime) -> None
```

Zkusí odeslat frontu chyb po uplynutí společného intervalu.

**Vstupy, výsledek, účinky a meze:** Now; při prázdné pending končí. Pokud od _error_last_notice_at uplynulo méně než 30min, frontu zachová; rovnost dovolí odeslání. Sestaví payload a kopii klíčů, await _deliver. False → nic nemaže a čas nemění. True → zapíše globální čas, per-key alerted_at a odstraní právě zachycené klíče. Nezaručuje doručení všemi kanály, neboť _deliver stačí jeden. Má paměťový stav a předpokládá nesouběžné cykly.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-ad778aac8e75cae4"></a>
### `HAAlertWatcher._deliver`

**ID:** `SYMBOL-ad778aac8e75cae4` · **Umístění:** `admin-dashboard/app/alerting.py:2101`

```python
_deliver(self, component: str, payload: dict[str, str] | None) -> bool
```

Pokusí se doručit zprávu oběma nakonfigurovanými cestami.

**Vstupy, výsledek, účinky a meze:** Component a payload dict|None. None →True bez volání senderu. Jinak projde hlavní a sekundární URL sekvenčně; každou pravdivou await sender(url,payload). Výjimku Exception každé cesty zvlášť loguje bez jejího detailu a pokračuje. True stačí pokud alespoň jeden sender normálně vrátí, False pokud žádný. Není potvrzení lidského přijetí, žádné přetrvávající doručenky ani paralelní nezávislost na zdržení prvního kanálu. CancelledError není touto větví obecně pohlcena.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-f3fb23cc357c3e3e"></a>
### `HAAlertWatcher._ping_deadman`

**ID:** `SYMBOL-f3fb23cc357c3e3e` · **Umístění:** `admin-dashboard/app/alerting.py:2125`

```python
_ping_deadman(self) -> None
```

Zkusí potvrdit externímu dohledu, že cyklus splnil podmínku čtení.

**Vstupy, výsledek, účinky a meze:** Bez _deadman_ping_url končí. Jinak await pinger(url), Exception zaloguje a nepředá dál; návratNone neodlišuje úspěch a selhání. Podmínku, zda ping vůbec smí vzniknout, řeší run_cycle, ne tato metoda. Ping neobsahuje pacientský payload. Nastavení vzdáleného intervalu, vypršení a příjemce není součástí tohoto kódu.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-795cc1e3fc4fbfbe"></a>
### `HAAlertWatcher.run_cycle`

**ID:** `SYMBOL-795cc1e3fc4fbfbe` · **Umístění:** `admin-dashboard/app/alerting.py:2140`

```python
run_cycle(self) -> None
```

Provede jeden úplný cyklus pozorování a řízení oznámení.

**Vstupy, výsledek, účinky a meze:** V to_thread načte zdroje, určí auth odmítnutí a evaluate_sources s aktuální západkou; dále shadow, reset dynamických definic pacienty, ingest, souhlasy a APK. ApiError/OSError/ValueError v tomto úseku zaloguje alert_watcher.read_failed s důvodem (kód ApiError, jinak jen název třídy), zahodí držený token, aby další cyklus začal čerstvým přihlášením, a nastaví statusesNone,observed{}; explicitní auth chybu přitom eviduje. Dva auth cykly aktivují watcher_auth, False jej resetuje, None drží stav. Výsledek cyklu uloží do backend_auth: odmítnutí (True) dá unauthenticated; jinak, když backend neodpověděl, unreachable; jinak False ok a None unknown. Neodpověděl znamená, že obálka overview nebo patients nese error_code source_unavailable nebo timeout (_backend_nedosazitelny, sada UNREACHABLE_ERRORS), nebo že přihlášení či čtení skončilo ApiError s jedním z těchto dvou kódů; platí od commitu `2de86dc6b` (19. 11. 2026, verze dohledu 1.18.1). Předtím výpadek backendu s převzatým tokenem nechal ok, protože klient při výpadku nevyhazuje výjimku, ale vrací náhradní obálky. Hodnota unreachable je jen informace pro /ready a /health: poplachy, observed, počítadlo ztráty přístupu ani deadman ping se podle ní nemění. Při dostatečné podmínce čtení pošle deadman, se zdroji sebere chyby, pak přidá lokální potvrzenky. Iteruje observed v pořadí: první zdravý stav mlčí, změna posílá critical/recovery, stejný kritický po intervalu připomínku kromě výjimek. Stav či čas neúspěšného odeslání vrátí/zachová pro retry. Neviděné klíče drží minulou hodnotu. Pak flush chyb. Úplně nakonec, čeká-li zpráva po spuštění a cyklus prokazatelně přečetl backend (_cteni_prokazane: žádná auth chyba a platné obálky overview a patients), pošle jednu zprávu komponenty watcher_started (_startup_payload): bez aktivních komponent severity recovery s textem, že hlídač běží a vidí data, jinak severity reminder s počtem a nejvýš pěti názvy aktivních komponent tohoto cyklu i dříve ohlášených kritických. Po převzetí aspoň jednou cestou příznak smaže, nedoručenou zprávu zkusí v dalším cyklu. Záznam důvodu chyby čtení, zahození tokenu, backend_auth a zpráva po spuštění platí od commitu `562be10e6` (verze dohledu 1.18.0, nasazená 18. 11. 2026 z revize `d47ce4be4`; dřívější dohled 1.17.19 z revize `035b7b1a9` tuto změnu neměl). Neočekávaná výjimka mimo zachycené typy může cyklus přerušit; následný run ji loguje.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-67a6db3dd89c6fe9"></a>
### `HAAlertWatcher._startup_payload`

**ID:** `SYMBOL-67a6db3dd89c6fe9` · **Umístění:** `admin-dashboard/app/alerting.py:2300`

```python
_startup_payload(self, observed: dict[str, bool], now: datetime) -> dict[str, str]
```

Sestaví jednorázovou zprávu po spuštění hlídače: hlídač běží, přihlásil se k backendu a vidí data, a k tomu co je právě aktivní.

**Vstupy, výsledek, účinky a meze:** `observed: dict[str, bool]` (stavy komponent z tohoto cyklu) a `now: datetime` (čas cyklu). Výsledek: slovník `severity`, `component`, `message`, `url` a `at`. Aktivní jsou komponenty s hodnotou True v `observed` nebo v paměti kritických stavů (dřív ohlášené a nezotavené), seřazené. Když nějaké jsou, zpráva vyjmenuje nejvýš `STARTUP_NAMES_IN_MESSAGE` (5) z nich, zbytek shrne jako „a N další“ a závažnost je `reminder`. Jinak zpráva říká, že žádný poplach není aktivní, a závažnost je `recovery`. Komponenta je `STARTUP_COMPONENT` (`watcher_started`), `url` je adresa dohledu s `/system` a `at` čas v pásmu Prahy s přesností na sekundy. Účinky: žádné; zprávu jen sestaví. Komponenta `watcher_started` není ve stavovém stroji poplachů. Používá jen dosavadní hodnoty závažnosti, takže automatizace v Home Assistantu nemusí znát nic nového. Doručení zprávy sama nezajišťuje. Volající: `run_cycle` jako úplně poslední krok, jen dokud zpráva po spuštění čeká (`announce_startup`, v provozu zapnuté z `_build_alert_watcher`) a čtení je prokázané (`_cteni_prokazane`). Po úspěšném `_deliver` se čekání zruší; nedoručená zpráva se zkusí v dalším cyklu. Test: [Testy nálezů z auditu serveru ve VM](../testy/vm-nalezy-hlidac-dohledu-a-doctor.md). Životní cyklus: v běžném případě jednou po spuštění procesu dohledu. Kód od `562be10e6` (17. 11. 2026), verze dohledu 1.18.0, nasazené 18. 11. 2026 z revize `d47ce4be4`. Předchozí dohled 1.17.19 (`035b7b1a9`) ho neměl.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

<a id="symbol-af6ac5bd0b33fc6c"></a>
### `HAAlertWatcher.run`

**ID:** `SYMBOL-af6ac5bd0b33fc6c` · **Umístění:** `admin-dashboard/app/alerting.py:2340`

```python
run(self) -> None
```

Opakuje cykly hlídače až do zrušení úlohy.

**Vstupy, výsledek, účinky a meze:** Bez argumentů whileTrue: await run_cycle, při Exception pouze obecný warning bez cizí zprávy, poté await sleep(_interval). Interval se počítá až po dokončení nebo chybě cyklu, takže skutečná perioda je délka práce plus čekání. Není to přesný časový scheduler a není zde absolutní timeout celého cyklu. CancelledError se propaguje a umožňuje ukončení přes lifespan. Opakované výjimky mohou držet proces živý bez úspěšného pozorování; příznak armed sám tento rozdíl nepozná.

**Souvislosti:** [Životní cyklus hlídače](../../technika/dohled-hlidac.md), [katalog správních upozornění](../../dohled/upozorneni.md), [provozní diagnostika](../../provoz/hlidac-dohledu.md), [sdílená pravidla](pravidla.md), [API klient](api-klient.md).

