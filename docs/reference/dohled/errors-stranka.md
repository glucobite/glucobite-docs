# Reference stránky Chyby appky

[Reference](../README.md) · [Návod](../../dohled/chyby.md) · [Technický výklad](../../technika/dohled-chyby-stranka.md)

Vlastník: vývoj dohledu. Původní evidence errors.html má 12 jednotek a 63 kontrol tehdejší Jinja se syntetickými daty. Zde změněné `server_slices` a `all_slices` mají aktuální samostatný statický přezkum popisků; staré kontroly nejsou novým ověřením těchto dvou těl. [Platnost](../../zmeny/vydani.md). Nejde o nové načtení skutečné diagnostiky ani vizuální převzetí.

## Modul `admin-dashboard/app/templates/errors.html`

<a id="symbol-fffd2aff094ca748"></a>
### `layout`

**ID:** `SYMBOL-fffd2aff094ca748` · **Umístění:** `admin-dashboard/app/templates/errors.html:1`

```jinja
extends base/title; heading
```

Vymezí stránku agregovaných chyb mobilu a serveru a připojí společné ovládání.

**Vstupy, výsledek, účinky a meze:** GET /errors předává sources.errors a history_window. Šablona dědí base, používá source_state/unavailable/metric_row/empty_state/local_time a title Chyby appky. Nadpis Co se nejčastěji rozbíjí má vysvětlení dvou kanálů. Formulace o nepřítomnosti osobní vazby není novým filtrem: skutečný serverový sběr a případného vlastníka určuje telemetrická služba; stránka vykresluje agregát. Žádný editor, mazání ani grafová plátna.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-09680486dab54133"></a>
### `source_and_data`

**ID:** `SYMBOL-09680486dab54133` · **Umístění:** `admin-dashboard/app/templates/errors.html:4`

```jinja
source state, unavailable and data/channels aliases
```

Zobrazí metadata obálky a připraví oddělené kanály a zapisovací službu.

**Vstupy, výsledek, účinky a meze:** source_state a unavailable nad sources.errors; data=data or{}, channels=data.channels or{}, mobile/server z channels,pipeline=server.pipeline or{}. Stavové makro nemění následnou větev; pravdivá data se mohou vykreslit i při stale nebo unknown. Přímá syntetická suppressed obálka s daty zobrazí varování a obsah, ale tím není doložena její dostupnost přes skutečný klient.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-932cebc2591db2f2"></a>
### `empty_data`

**ID:** `SYMBOL-932cebc2591db2f2` · **Umístění:** `admin-dashboard/app/templates/errors.html:10`

```jinja
falsy data special error
```

Vysvětlí, že celou diagnostiku nelze načíst, pokud data chybí nebo jsou prázdná.

**Vstupy, výsledek, účinky a meze:** Pokud not data, vykreslí empty_state s původním stavem nebo unknown a textem Diagnostiku chyb se nepodařilo načíst; ostatní tělo přeskočí. Při explicitním None může být navíc už zobrazen obecný panel unavailable. Prázdný dict je jiný případ než úplná data s total_rows=0.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-41136feafe80a682"></a>
### `window_and_channels`

**ID:** `SYMBOL-41136feafe80a682` · **Umístění:** `admin-dashboard/app/templates/errors.html:15`

```jinja
7/30/90 links and three channel rows
```

Nabídne interval a ukáže počty mobilního/serverového kanálu a živost sběrače.

**Vstupy, výsledek, účinky a meze:** Odkazy /errors?window=7d,30d,90d mají aria-current podle history_window; data.window je samostatný popisek obdrženého období. Mobil a server vypíší events× a rows; None jako pomlčka, Undefined může být prázdné. Každý řádek dostane vlastní stav kanálu. Sběrač vypíše pipeline.state or pomlčka, ale jeho odznak používá server.state. Šablona tyto hodnoty nepřepočítává, aktivitu sběrače nezjišťuje sama.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-1182a938a66d1eda"></a>
### `pipeline_counters`

**ID:** `SYMBOL-1182a938a66d1eda` · **Umístění:** `admin-dashboard/app/templates/errors.html:22`

```jinja
captured/written/dropped
```

Vypíše tři procesní čítače zachycených, zapsaných a zahozených událostí.

**Vstupy, výsledek, účinky a meze:** Spojí pipeline.captured/written/dropped s lomítky; None nahrazuje pomlčkou. Nezobrazuje pending,počet flush ani last_captured_at, přestože je API může poskytovat. Textová nápověda není důkaz úplnosti; známá chyba zápisu může zahodit dávku bez zvýšení dropped, jak dokládá samostatná telemetrická reference.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-63ea1f2e19e4166d"></a>
### `noise_filter`

**ID:** `SYMBOL-63ea1f2e19e4166d` · **Umístění:** `admin-dashboard/app/templates/errors.html:23`

```jinja
optional named noise-filter count/rules
```

Ukáže počet událostí vynechaných jmenovitým filtrem a rozpis pravidel.

**Vstupy, výsledek, účinky a meze:** Větev pipeline.noise_filtered is not none; pravidla noise_filter_rules or{} se iterují items v pořadí mapy a skládají rule_id ×hits. Pokud je rozpis prázdný, zůstane jen počet×. Explicitní None řádek skryje; chybějící Undefined může podmínkou projít a zanechat prázdné číslo. Makro filtr neprovádí a text o současném pravidle není dynamickým seznamem implementovaných filtrů.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-8c4c9790b101baa5"></a>
### `pipeline_flush`

**ID:** `SYMBOL-8c4c9790b101baa5` · **Umístění:** `admin-dashboard/app/templates/errors.html:25`

```jinja
last flush and conditional last error
```

Vypíše čas posledního průchodu zápisem a případnou poslední chybu.

**Vstupy, výsledek, účinky a meze:** pipeline.last_flush_at → local_time; truthy last_flush_error přidá textový řádek se stavem degraded. Nezobrazuje počet průchodů ani všechny pokusy; nečistí chybu po úspěchu. Význam timestampu a perzistence poslední chyby určuje serverová služba, ne nápověda Poslední zápis.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-fbaadc39ac72fd04"></a>
### `channel_notes`

**ID:** `SYMBOL-fbaadc39ac72fd04` · **Umístění:** `admin-dashboard/app/templates/errors.html:28`

```jinja
instrumented empty/mobile missing/pipeline warning
```

Doplní vysvětlení prázdného sběru, chybějící mobilní instrumentace a nejisté serverové pipeline.

**Vstupy, výsledek, účinky a meze:** Truthy data.empty_but_instrumented zobrazí pozitivní poznámku. mobile.state=not_instrumented zobrazí výslovné vysvětlení, že nula není zdraví. Truthy pipeline.state mimo alive/disabled přidá varování o neúplnosti, včetně starting/not_started. Poznámky jsou nezávislé a sama šablona nekontroluje jejich vzájemnou konzistenci. Současná dosažitelnost empty_but_instrumented z backendu je samostatná otázka; syntetický render pouze dokládá větev.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-790120c08d00dbb0"></a>
### `totals`

**ID:** `SYMBOL-790120c08d00dbb0` · **Umístění:** `admin-dashboard/app/templates/errors.html:33`

```jinja
truthy row total gates summary/slices
```

Rozhodne, zda vykreslit souhrn a skupiny chyb podle přítomnosti řádků.

**Vstupy, výsledek, účinky a meze:** Truthy data.total_rows otevře souhrn total_events a total_rows a všechny další řezy; neověřuje typ ani nezápornost a nepřepočítává data. Falsy total_rows přeskočí všechny řezy včetně případných vyplněných slices a přejde do empty_rows. Události a řádky zůstávají odlišné veličiny.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-c73791e38dd784fb"></a>
### `server_slices`

**ID:** `SYMBOL-c73791e38dd784fb` · **Umístění:** `admin-dashboard/app/templates/errors.html:40`

```jinja
three nonempty server-only groups
```

Vykreslí až tři neprázdné skupiny pouze serverových chyb.

**Vstupy, výsledek, účinky a meze:** server.slices nebo{}; pevné kind,screen,endpoint, každá skupina seznam key/events/rows/last_seen. Nadřazená větev vyžaduje truthy data.total_rows. Panel jen pro neprázdnou skupinu, Top délka · jen server, počet událostí a řádků. Známý klíč zobrazen jako český název · původní key; unknown původní key. Pro každou ze tří skupin vezme rows nebo[]. Pro každou položku zavolá server_event_label(item.key) bez omezení jen na kind. Pokud dostane dvojici, předřadí název ke klíči a vysvětlení před obecnou nápovědu. Poslední výskyt zůstává původní text nebo pomlčka. Jen HTML výstup přes metric_row; žádný sběr, řazení, editace či výmaz. Původní key není nahrazen/ztracen. Neprázdné dodané seznamy se dále nevalidují, netvoří se nový topN ani anonymizační filtr. Nápověda nemusí dokazovat příčinu a nečiní další filesystem/DB kontrolu. Screen znamená modul/logger, nikoli obrazovku telefonu. [Helper popisků](pravidla.md#symbol-2256d7c3673acebb).

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-68a9e0cb37cae063"></a>
### `all_slices`

**ID:** `SYMBOL-68a9e0cb37cae063` · **Umístění:** `admin-dashboard/app/templates/errors.html:47`

```jinja
nine groups and conditional variants
```

Vykreslí devět společných řezů a při dostupnosti počet modelů zařízení.

**Vstupy, výsledek, účinky a meze:** data.slices v pevném pořadí source/platform/kind/endpoint/screen/version/device/manufacturer/os a položky key/events/rows/device_variants/last_seen. Panel vznikne pro každý řez. Prázdný dostane not_instrumented/Žádná data v tomto řezu. Známý key v kind: název · původní key; neznámý nebo jiné řezy zůstávají raw. Pouze key==kind volá server_event_label; ostatní kategorie nepoužívají mapu. Připojí případné vysvětlení před obecnou nápovědu. Truthy device_variants přidá jen pro kind/endpoint/screen/version. Last_seen se nevynucuje local_time. HTML přes makra a autoescape; bez změny počtů, logování, oprav a persistence. Počet variant není počet lidí a text aplikace o verzi/výrobci není prokázaná příčina. Neznámý klíč se neztrácí; samotný popisek nezaručuje úplnost sběru. [Helper popisků](pravidla.md#symbol-2256d7c3673acebb).

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).

<a id="symbol-e332a6f412e74d3b"></a>
### `empty_rows`

**ID:** `SYMBOL-e332a6f412e74d3b` · **Umístění:** `admin-dashboard/app/templates/errors.html:54`

```jinja
zero rows message
```

Vysvětlí nulový počet záznamů s odkazem na stav obou kanálů.

**Vstupy, výsledek, účinky a meze:** Fallback při falsy total_rows: empty_state se sources.errors.state or not_instrumented a textem Za období nedorazil ani jeden záznam. Připomíná, že prázdno není vše v pořádku. Přesto při původním state=ok může mít odznak ok; šablona nevynucuje konzistenci obálky, počtů a poznámky empty_but_instrumented.

**Souvislosti:** [Vykreslení diagnostiky](../../technika/dohled-chyby-stranka.md), [serverový sběr](../../technika/telemetrie-server.md), [datová vrstva](../../technika/diagnostika-vymaz.md), [společná makra](spolecne-sablony.md).
