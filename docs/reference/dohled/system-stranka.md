# Reference stránky Systém

[Reference](../README.md) · [Návod](../../dohled/system.md) · [Technický průchod](../../technika/dohled-system-stranka.md)

Vlastník: vývoj a provoz dohledu. Celá vykonávaná system.html: 30 jednotek včetně makra velikosti, 126 původních Jinja kontrol se syntetickými podklady. [Platnost](../../zmeny/vydani.md). Bez skutečných potvrzenek, služeb, záloh nebo příkazů.

Testy konfigurace a textů stránky Systém (cesta projektu a provozní uživatel z konfigurace, karta Kopie záloh na NAS jen u instalace, která ji zapne, vykání a řádek kontroly nové verze serveru) popisují stránky [Testy dohledu bez údajů majitele a vykání](testy-bez-udaju-majitele-a-vykani.md) a [Testy stavů, popisků a kontroly verze serveru](testy-stavu-popisku-a-verze-serveru.md).

## Modul `admin-dashboard/app/templates/system.html`

<a id="symbol-38b210fef98fa225"></a>
### `layout`

**ID:** `SYMBOL-38b210fef98fa225` · **Umístění:** `admin-dashboard/app/templates/system.html:1`

```jinja
base and system metadata
```

Zařadí systémové části do společného dohledu.

**Vstupy, výsledek, účinky a meze:** Base a 10 společných maker, metadata sources.system a unavailable. Data = data or {}. Mapa překládá DB/migrace/schedulery/storage. Jednotlivé další panely mají jiné zdroje, většina zůstává i při chybě system. Statická věta o tom, že neznámé hodnoty nikdy nejsou OK, není záruka každé větve rendereru.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-2bf5d0586a213fc1"></a>
### `component_cards`

**ID:** `SYMBOL-2bf5d0586a213fc1` · **Umístění:** `admin-dashboard/app/templates/system.html:6`

```jinja
four fixed infrastructure cards
```

Vykreslí čtyři infrastrukturní karty.

**Vstupy, výsledek, účinky a meze:** Jen při truthy system.data; pevné pořadí DB, migrace, schedulery, storage. Item = data[key] or {}. Zobrazená hodnota je item.state or unknown, ale stav karty item.state or system.state. Při chybějící položce a celkové ok tak původní Jinja ukázala unknown se zeleným ok odznakem. Test neprokazuje skutečný neúplný backendový výstup. Šablona žádnou službu sama nezkouší.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-8d55af230e6fa0d6"></a>
### `outcome_summary`

**ID:** `SYMBOL-8d55af230e6fa0d6` · **Umístění:** `admin-dashboard/app/templates/system.html:28`

```jinja
actual policy summaries, neutral counts and missing distinctions
```

Zobrazí převzaté součty a odvozenou úspěšnost upozornění.

**Vstupy, výsledek, účinky a meze:** Použije skutečné policy.outcome_summary nad schedulers.items. Measured řádek vypíše hit/miss/unknown a hit_rate_pct na 1 desetinné místo, None → jen nevíme. Unknown řádek znamená 0 vyhodnocených, další stav nenulový součet u neměřené smyčky. Present bez řádků a nepřítomný outcome mají různé texty. Metric_row dostává state none, tedy údaj nebarví platformu. Poměr počítá policy, nikoli template; neprokazuje klinickou úspěšnost ani doručení.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-8b12ce7726f7b76b"></a>
### `flow_context`

**ID:** `SYMBOL-8b12ce7726f7b76b` · **Umístění:** `admin-dashboard/app/templates/system.html:50`

```jinja
source labels and platform scope
```

Vymezí tok zdrojů jako údaj o celé platformě.

**Vstupy, výsledek, účinky a meze:** Flow = data.ingest or []. Pevná mapa názvů má fallback na klíč. Statické vysvětlení říká maximum napříč účty a odkazuje na Pacienty pro konkrétní osobu. Časy měření a vložení mají různý význam podle zdroje; aktuální výběr kotvy provádí backend. Šablona neměří vlastními dotazy tok ani počet lidí.

**Současný kód** (HEAD `b035f4456`; nasazeno nejpozději od dohledu 1.17.15 z 6. 11. 2026, bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Pevná mapa názvů obsahuje `dexcom`, `libre`, `syai`, `garmin`, `oura` a `health_connect`. Jiný klíč se dál vypíše syrově.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-6bb1f933e46f9788"></a>
### `flow_group`

**ID:** `SYMBOL-6bb1f933e46f9788` · **Umístění:** `admin-dashboard/app/templates/system.html:117`

```jinja
CGM grouping and freshness exemptions
```

Zobrazí CGM skupinu a dočasné výjimky hlídání.

**Vstupy, výsledek, účinky a meze:** Při neprázdném flow zavolá ingest_group_summary. Souhrnný řádek je neutrální, seznam exempt vypíše label/reason a vysvětlení. Změna policy ovlivní tentýž souhrn i hlídač. Text o odeslání poplachu není dokladem watched seznamu, stavu smyčky nebo skutečného doručení. Současnou HC výjimku nelze prohlásit za odstraněnou podle starého vysvětlení o čekání na APK.

**Současný kód** (HEAD `b035f4456`; nasazeno nejpozději od dohledu 1.17.15 z 6. 11. 2026, bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Nápověda souhrnného řádku jmenuje CGM skupinu Dexcom + Libre + Syai. Odpovídá `policy.CGM_INGEST_SOURCES` (`dexcom`, `libre`, `syai`) na HEAD; skupinu vyhodnocuje policy, šablona ji jen popisuje.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-8a8c5f072ab6a1fe"></a>
### `flow_rows`

**ID:** `SYMBOL-8a8c5f072ab6a1fe` · **Umístění:** `admin-dashboard/app/templates/system.html:122`

```jinja
unconfigured, no rows, backup lost, unknown and age format
```

Vypíše zdroje s prioritou stavů a správným relativním časem.

**Vstupy, výsledek, účinky a meze:** Pořadí: not_configured → neutrální nikdo nepoužívá, od 172800 s celé dny / jinak 1 desetinná h / None bez času; not_instrumented + configured → připojený bez dat; backup_lost → neutrální záloha mlčí a jiný CGM teče; ostatní not_instrumented → nikdy nic; None age → sonda selhala; pod 7200 s celé minuty, jinak 1 desetinná h. Používá printf zaokrouhlení, nikoli pacientské floor. Poslední dvě větve mají item.state. Last_ingest_at/kind jsou v nápovědě.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-ecbc450476840aef"></a>
### `garmin_metrics`

**ID:** `SYMBOL-ecbc450476840aef` · **Umístění:** `admin-dashboard/app/templates/system.html:192`

```jinja
metric breakdown and old backend
```

Doplní jednotlivé metriky Garminu.

**Vstupy, výsledek, účinky a meze:** Jen pro key garmin a stav mimo not_configured/unknown. Policy garmin_metric_summary určí present a rows. Řádky mají garmin-metric state-X, nikoli status-badge; vlastní age se formátuje na minuty/hodiny. Stale a unknown_metric mají zvláštní souhrn. Chybějící breakdown má výslovnou nápovědu ke staršímu backendu; nepřebírá se jako bezproblémový stav.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-0543d0a8239c2ab5"></a>
### `garmin_rejects`

**ID:** `SYMBOL-0543d0a8239c2ab5` · **Umístění:** `admin-dashboard/app/templates/system.html:207`

```jinja
rejected counters and unknown metrics
```

Ukáže provozní počítadlo odmítnutých Garmin vzorků.

**Vstupy, výsledek, účinky a meze:** Pro garmin mimo not_configured, tedy i při unknown hlavního zdroje. Policy vrátí state/help a počty. Present ukáže batches/since; pouze rejecting spolu s present vypíše total, reason counts, neznámé metriky a last_rejected_at. Časy jsou zde přímé texty, ne local_time. Bez present přizná nedodaný čítač. Třída garmin-rejected state-X sama není stavovým odznakem platformy.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-fc735f8389007ba7"></a>
### `flow_empty`

**ID:** `SYMBOL-fc735f8389007ba7` · **Umístění:** `admin-dashboard/app/templates/system.html:220`

```jinja
unknown platform probe
```

Přizná chybějící výsledek platformní sondy.

**Vstupy, výsledek, účinky a meze:** Prázdný nebo chybějící ingest vytvoří unknown/Sonda toku zdrojů nic neposlala. Není to 0 naměřených řádků ani důkaz, že žádný uživatel nemá integraci. Panel vzniká i při nedostupném hlavním system.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-f98e5cbbd27e9fe4"></a>
### `health_gate`

**ID:** `SYMBOL-f98e5cbbd27e9fe4` · **Umístění:** `admin-dashboard/app/templates/system.html:222`

```jinja
suppression/reason and ok sources
```

Oddělí potlačený a dostupný agregát čerstvosti ingestů.

**Vstupy, výsledek, účinky a meze:** Health = sources.ingest_health, data or {}. Suppressed nebo reason cohort_below_k má přednost, práh truthy health.k_threshold nebo 5. Potom se přijme pouze state ok a truthy sources. Nejde o stejnou populaci ani stejné statistiky jako platformní maximum flow. Žádná nová kontrola anonymity.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-16df69e46ba767ce"></a>
### `health_rows`

**ID:** `SYMBOL-16df69e46ba767ce` · **Umístění:** `admin-dashboard/app/templates/system.html:283`

```jinja
pipeline state priority and one/many user display
```

Vykreslí jednotlivé agregáty připojených účtů.

**Vstupy, výsledek, účinky a meze:** Pořadí: suppressed, not_configured, zdroj v backup_lost z platformního flow, unknown, single_subject, ostatní. Backup_lost může předběhnout unknown z této odpovědi. Not_configured a backup_lost nemají odznak; ostatní používají pipeline_state or item.state, tedy přednost pipeline. Single_subject ukáže 1 účet/fresh_users pravdivost/stáří, jinak connected_users/fresh_pct/median. P90 a threshold jsou v nápovědě; metriky se zde nepočítají.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-da3d55e4676b9578"></a>
### `health_fallback`

**ID:** `SYMBOL-da3d55e4676b9578` · **Umístění:** `admin-dashboard/app/templates/system.html:321`

```jinja
shared unavailable fallback
```

Předá ostatní stavy agregátu společnému unavailable.

**Vstupy, výsledek, účinky a meze:** Mimo potlačenou a ok větev zavolá unavailable. Explicitní data None má náhradní text; stale s neprázdnými daty nemá řádky a nevytvoří ani vlastní hlášku o zastarání. Tento panel nemá vlastní source_state. Neodvozovat ze samotného prázdného panelu nulový počet připojených účtů.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-48ebed9d6c5dd1ca"></a>
### `alerting`

**ID:** `SYMBOL-48ebed9d6c5dd1ca` · **Umístění:** `admin-dashboard/app/templates/system.html:322`

```jinja
watcher status and visible channel configuration
```

Vypíše stav hlídače a čitelnost dvou vedlejších kanálů.

**Vstupy, výsledek, účinky a meze:** Sources.alerting je lokální mapa, ne backendová envelope. Status armed/off/misconfigured má přeložený text a odznak; jiné hodnoty fallback. Secondary_channel_configured a deadman_ping_configured se testují pravdivostí a označí configured/not_configured. Dokládá převzatou konfiguraci, nikoli úspěšné odeslání, běžící úlohu nebo doručení uživateli. Šablona žádný webhook nevolá.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-55ab1c7147e015ab"></a>
### `nas_setup`

**ID:** `SYMBOL-55ab1c7147e015ab` · **Umístění:** `admin-dashboard/app/templates/system.html:369`

```jinja
backup objects and scope
```

Spojí lokální stavové záznamy záloh do panelů.

**Vstupy, výsledek, účinky a meze:** Sources.backup mapuje backup_nas/backup a později server_backup/cert/cleanup. Falsy části mají fallback {}, ten však není dostatečný pro všechny numerické formáty (Undefined není None). Statické texty popisují zamýšlenou cestu kopie, ale render soubor neotevírá ani nekontroluje archiv.

**Současný kód** (HEAD `b035f4456`; nasazeno od dohledu 1.17.16 z 11. 11. 2026, bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Karta Kopie záloh na NAS se vykreslí jen při pravdivém `nas_copy_card` (`DASHBOARD_NAS_COPY_CARD=true`; zapíná ho produkční `deploy/redeploy.sh`, výchozí je vypnuto). Jinak panel nese název Denní záloha, nápovědu o denní záloze databáze na tomto serveru a větu, že čerstvá záloha není důkaz obnovitelnosti. V obecné kartě chybí řádky způsobu kopie, času, podrobností i důvodu NAS kopie; zůstane jen řádek Hlavní záloha s kratší nápovědou (práh 36 h). Čtení potvrzenek, stavy ani poplachy se tím nemění, jde jen o zobrazení.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-8a5cc7bcbc62d459"></a>
### `nas_mechanism_time`

**ID:** `SYMBOL-8a5cc7bcbc62d459` · **Umístění:** `admin-dashboard/app/templates/system.html:397`

```jinja
push-only mechanism, last success and age
```

Ukáže doložený způsob kopie, poslední úspěch a stáří.

**Vstupy, výsledek, účinky a meze:** Mechanism přesně push má popisek, jiné → None/pomlčka, nikoli automaticky jiný podporovaný způsob. Finished_at používá local_time nebo text status nedošel, stav nas.state or unknown. Age_hours není None → 1 desetinná h a %g práh, jinak pomlčka. Poslední úspěch zůstává čitelný i při chybovém stavu.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-15182d03b4821515"></a>
### `velikost`

**ID:** `SYMBOL-15182d03b4821515` · **Umístění:** `admin-dashboard/app/templates/system.html:412`

```jinja
bytes filesizeformat or unknown
```

Naformátuje velikost kopie pro jednotlivé položky.

**Vstupy, výsledek, účinky a meze:** Místní makro definované uvnitř push větve: None → neznámo, jinak Jinja filesizeformat s výchozím desítkovým režimem. Nula → 0 Bytes, ne chybějící hodnota. Samotné makro neověřuje velikost archivu nebo úspěch jeho čtení.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-e9caef9cd0b17bcf"></a>
### `nas_details`

**ID:** `SYMBOL-e9caef9cd0b17bcf` · **Umístění:** `admin-dashboard/app/templates/system.html:403`

```jinja
size, source age, target and copy counts
```

Doplní velikosti, stáří zdroje, cíl a počty souborů.

**Vstupy, výsledek, účinky a meze:** Pouze pro push. Db_bytes None skryje celý souhrn velikostí; jinak DB/uploady/model registry přes velikost, jednotlivé None neznámo. Source_age_hours None → pomlčka. Dest/fstype přímé texty. Copied None → pomlčka, jinak copied/skipped včetně 0. Nevyvozuje chybu z 0 kopií, protože již ověřené soubory mohou být přeskočené. Žádné soubory nepřenáší.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-b6e5a7e9d7dc86be"></a>
### `nas_reason`

**ID:** `SYMBOL-b6e5a7e9d7dc86be` · **Umístění:** `admin-dashboard/app/templates/system.html:423`

```jinja
reason, stale hint and unknown path
```

Ukáže důvod a podmíněnou diagnostickou nápovědu.

**Vstupy, výsledek, účinky a meze:** Reason_label nebo fallback. Reason stale má nápovědu rozlišující kopii a zápis potvrzenky. State unknown a reason jiný než stale má cestu push_path a mount nápovědu. Je to text konkrétní instalace, nikoli provedený příkaz nebo obecný důkaz selhání mountu; skutečný důvod je třeba ověřit podle potvrzenky a logu.

**Současný kód** (HEAD `b035f4456`; omezení na kartu NAS je nasazené od dohledu 1.17.16 z 11. 11. 2026 spolu s vykáním, cesta ze `server_ops.data_dir` nejpozději od dohledu 1.17.15 z 6. 11. 2026; bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Důvod i obě nápovědy jsou jen v kartě Kopie záloh na NAS (oblast končí `{% endif %}` přepínače `nas_copy_card`). Cesta na serveru se v nápovědě k neznámému stavu dosazuje z `server_ops.data_dir` (konfigurace `DASHBOARD_SERVER_PROJECT_DIR` + `/data`), už ne pevně.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-947a6118a08e268d"></a>
### `main_backup`

**ID:** `SYMBOL-947a6118a08e268d` · **Umístění:** `admin-dashboard/app/templates/system.html:432`

```jinja
primary source backup time/state
```

Zobrazí stav hlavní denní zálohy; v konfiguraci s kartou NAS ji ukáže vedle NAS kopie.

**Vstupy, výsledek, účinky a meze:** Finished_at → local_time nebo nedošlý status, stav backup.state or unknown a reason_label/fallback. Od RUN9d (10. 11. 2026) rozhoduje proměnná `nas_karta` z kontextu `nas_copy_card` (`DASHBOARD_NAS_COPY_CARD`, výchozí vypnuto): bez ní je to řádek „🗄️ Hlavní záloha“ s obecnou nápovědou o prahu 36 h v obecné kartě „Denní záloha“, s ní řádek „🗄️ Hlavní záloha (zdroj té kopie)“ s nápovědou o vztahu ke kopii na NAS. Hodnota, stav i práh jsou v obou větvích stejné, liší se jen popisek a nápověda. Tím oddělí přípravu zdrojového dumpu od kopie. Neprovádí pg_dump ani zkoušku obnovy; čerstvý status sám nepředstavuje použitelnost obnovené DB.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-59e48c307a984b78"></a>
### `server_scope`

**ID:** `SYMBOL-59e48c307a984b78` · **Umístění:** `admin-dashboard/app/templates/system.html:464`

```jinja
server archive versus logical database backup
```

Vymezí archiv celého stroje vůči logické záloze databáze.

**Vstupy, výsledek, účinky a meze:** Statický úvod popisuje konfigurace/volumes, vyloučené vlastní GlucoBite zálohy a čtení živé databáze. Zobrazení není obnovovací zkouška. Nelze ze zelené karty vyvozovat existenci všech potřebných klíčů mimo stroj nebo konzistenci živě kopírovaného DB volume.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-cae58dec81ee93de"></a>
### `server_time`

**ID:** `SYMBOL-cae58dec81ee93de` · **Umístění:** `admin-dashboard/app/templates/system.html:471`

```jinja
server archive completion and age
```

Ukáže poslední dokončený archiv serveru a stáří jeho potvrzenky.

**Vstupy, výsledek, účinky a meze:** Srv.finished_at přes local_time nebo text nedošel, status srv.state or unknown. Age_hours při is not none na 1 desetinné místo, práh %g. Neodvozuje stav znovu a neověřuje archiv; chybějící povinné numerické klíče nejsou rovnocenné None.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-0456e011875b3cd2"></a>
### `server_encryption`

**ID:** `SYMBOL-0456e011875b3cd2` · **Umístění:** `admin-dashboard/app/templates/system.html:476`

```jinja
encryption and verification text
```

Převede oznámené šifrování a rozsah ověření na text.

**Vstupy, výsledek, účinky a meze:** Encrypted None → pomlčka, pravdivé → zašifrováno/cipher nebo gpg/verified nebo ?, falsy → NENÍ ZAŠIFROVÁNO. Řádek dostává state none; varovný text sám nemění odznak, který přichází ze srv.state v řádku dokončení. Nešifruje ani nedešifruje data a neověřuje držení klíče.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-a3d98b65d7e014e2"></a>
### `server_contents`

**ID:** `SYMBOL-a3d98b65d7e014e2` · **Umístění:** `admin-dashboard/app/templates/system.html:478`

```jinja
volumes, warnings, target, retention and exclusions
```

Vypíše rozsah archivu, varování a retenci.

**Vstupy, výsledek, účinky a meze:** Docker_root_bytes není None → filesizeformat a volumes count nebo ? plus volumes size. Tar_warnings None → pomlčka, jinak počet. Dest/fstype jsou text, retention_deleted None → pomlčka, jinak počet a ha_synced pravdivost. Truthy excluded přidá výčet vyloučení. Žádná retence nebo synchronizace se šablonou nespouští; texty nejsou kontrolou skutečné konzistence.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-e52022160d970969"></a>
### `server_unknown`

**ID:** `SYMBOL-e52022160d970969` · **Umístění:** `admin-dashboard/app/templates/system.html:489`

```jinja
path and restore limitations
```

Přidá cestu neznámého statusu a omezení obnovy.

**Vstupy, výsledek, účinky a meze:** Pouze state unknown přidá srv.path/fallback a lokální postup pro mount nebo chybějící potvrzenku. Závěrečné vysvětlení vždy odděluje čitelnost archivu od skutečné obnovy a nutnosti mít heslo mimo mrtvý stroj. Statické příkazy/cesty se nevykonávají.

**Současný kód** (HEAD `b035f4456`; popsané chování je nasazené nejpozději od dohledu 1.17.15 z 6. 11. 2026, v 1.17.16 z 11. 11. 2026 přibylo jen vykání; bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Cesta statusu na serveru je `server_ops.data_dir` + `/server_backup_status.json` (z konfigurace), už ne pevná cesta jedné instalace.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-524d258fb42f8063"></a>
### `certificate`

**ID:** `SYMBOL-524d258fb42f8063` · **Umístění:** `admin-dashboard/app/templates/system.html:509`

```jinja
extrapolated expiry, issuer, check age and path
```

Ukáže převzatou platnost TLS a stáří nezávislé kontroly.

**Vstupy, výsledek, účinky a meze:** Days_left_extrapolated přes get má přednost při is not none včetně 0 a výslovnou značku DOPOČET. Jinak days_left nebo None. Not_after a issuer jsou přímé hodnoty; age_hours 1 desetinná h a práh. State crt.state or unknown určuje odznak. Reason_label a unknown path doplňují texty. Žádný TLS dotaz ani issuer check neprobíhá v šabloně; nápověda konkrétního hostu/CA není univerzální instalační pravidlo.

**Současný kód** (HEAD `b035f4456`; popsané chování je nasazené nejpozději od dohledu 1.17.15 z 6. 11. 2026, v 1.17.16 z 11. 11. 2026 přibylo jen vykání; bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Jméno serveru v nápovědě je `crt.host` z potvrzenky, jinak `server_host` z konfigurace, jinak text „server (adresa nenastavena — DASHBOARD_PUBLIC_SERVER_HOST)“; pevná doména v šabloně už není. Cesta statusu na serveru v nápovědě k neznámému stavu je `server_ops.data_dir` + `/cert_status.json`.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-ba1ad196b1fc0339"></a>
### `cleanup`

**ID:** `SYMBOL-ba1ad196b1fc0339` · **Umístění:** `admin-dashboard/app/templates/system.html:568`

```jinja
receipt age, completion and fail-open distinction
```

Rozliší stáří dokladu úklidu od tvrzení o jeho vykonání.

**Vstupy, výsledek, účinky a meze:** Age_hours při None pomlčka, jinak 1 desetinná h + práh; hlavní odznak z clr.state or unknown. Finished_at je zde raw text, nikoli local_time. Reason_label/fallback. Dodatečná fail-open nápověda se ukáže, pokud state není ok a reason není failing. Chybějící potvrzenka sama nedokládá neprovedený úklid. Nic se nemaže ani nespouští.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-776d22e11740893d"></a>
### `test_gate`

**ID:** `SYMBOL-776d22e11740893d` · **Umístění:** `admin-dashboard/app/templates/system.html:604`

```jinja
receipt, verdict, counts, commit and duration
```

Vykreslí lokální doklad plné testovací sady.

**Vstupy, výsledek, účinky a meze:** Age a state přichází z test_gate; template prahy neověřuje. Zelena je striktně boolean True/False, jinak pomlčka. Proslo None skryje čtyř počty, jinak 0 zachová a dílčí None ukáže ?. Commit jen prvních 12 znaků. Finished_at raw. Trvalo_s None pomlčka, jinak celočíselné minuty a zbytek sekund. Starý zelený verdikt může být čitelný vedle unknown/stale celkového stavu; není tím aktuálním důkazem.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-b6012c0989f29e9f"></a>
### `test_failures`

**ID:** `SYMBOL-b6012c0989f29e9f` · **Umístění:** `admin-dashboard/app/templates/system.html:624`

```jinja
first25 failing names and status path
```

Zestruční seznam neúspěšných testů a ukáže cestu neznámé potvrzenky.

**Vstupy, výsledek, účinky a meze:** Truthy cervene ukáže celkový počet, prvních 25 názvů a počet zbývajících; názvy jsou escapované. State unknown má path/log_path a statickou diagnostiku. Chybějící/ starý soubor sám není důkazem vypnutého cronu, i když nápověda zjednodušeně tak zní. Žádné testy se návštěvou stránky nespouštějí.

**Současný kód** (HEAD `b035f4456`; popsané chování je nasazené nejpozději od dohledu 1.17.15 z 6. 11. 2026, v 1.17.16 z 11. 11. 2026 přibylo jen vykání; bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Cesta potvrzenky na serveru je `server_ops.data_dir` + `/test_gate_status.json` (z konfigurace), už ne pevná cesta jedné instalace.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-829ab5b1f10a1a19"></a>
### `versions`

**ID:** `SYMBOL-829ab5b1f10a1a19` · **Umístění:** `admin-dashboard/app/templates/system.html:643`

```jinja
backend, observer version and expected matrix
```

Oddělí backendový report od vlastní verze dohledu a matice.

**Vstupy, výsledek, účinky a meze:** Backend_version_verdict z data.backend.version, společné version_line. Versions.dashboard/widget jen při truthy verdiktu; widget předá hodnotu None, nejde o per patient report. Current_app_version a backend_version_expected jsou konstanty lokálního kontextu, nemusí být totéž co backendem oznámená nejnovější APK na Pacientech. Alembic head není verze aplikace. Od P3 RUN9b (10. 11. 2026) panel pod řádkem backendu vypíše i výsledek kontroly nové verze serveru z `data.backend.update_check`: chybějící blok znamená starší backend; dále rozliší `disabled`, `ok` s `newer_available` pravdivým (nová verze, volitelně odkaz na poznámky k vydání), nepravdivým (běží nejnovější) nebo jiným (nejde porovnat), `invalid_repo`, `unknown` (ještě nezkontrolováno) a ostatní stavy jako „nelze ověřit“. Řádek nebarví stav platformy a šablona nic sama nekontroluje; dotaz na veřejný seznam vydání dělá server nejvýš jednou za 24 h.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).

<a id="symbol-62ef878da6671869"></a>
### `history`

**ID:** `SYMBOL-62ef878da6671869` · **Umístění:** `admin-dashboard/app/templates/system.html:669`

```jinja
ingest chart, windows and state fallback
```

Předá denní počty zdrojů grafu a přepínači okna.

**Vstupy, výsledek, účinky a meze:** 7/30/90d odkazy a aria-current podle history_window. Ok + data + series → canvas a JSON series, unknown/None → chyba, jinak včetně stale/suppressed s body → Zatím žádná historie ingestů. Route načítá navíc ingest_comparison 60d, ale zde není trend panel ani použití této odpovědi; změna při renderu nezměnila HTML. Graf kreslí charts.js, static claim o nezobrazeném unknown není náhradou jeho skutečné logiky.

**Souvislosti:** [Technický průchod](../../technika/dohled-system-stranka.md), [praktický návod](../../dohled/system.md), [policy](pravidla.md), [hlídač](hlidac.md), [grafy](grafy.md).
