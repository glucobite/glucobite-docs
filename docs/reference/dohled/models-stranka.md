# Reference stránky Modely

[Reference](../README.md) · [Návod](../../dohled/modely.md) · [Technický kontext](../../technika/dohled-modely-a-puvod.md)

Vlastník: vývoj dohledu. Celá původní šablona a vymezené logické jednotky; součást 95 kontrol tří stránek v Jinja. [Platnost](../../zmeny/vydani.md). Bez skutečného prohlížeče nebo účtu.

## Modul `admin-dashboard/app/templates/models.html`

<a id="symbol-4a5e461f112849b5"></a>
### `layout`

**ID:** `SYMBOL-4a5e461f112849b5` · **Umístění:** `admin-dashboard/app/templates/models.html:1`

```jinja
extends/base/title; heading
```

Zařadí stránku Modely do společného dohledu a vysvětlí její čtecí účel.

**Vstupy, výsledek, účinky a meze:** Dědí base.html, importuje source_state/unavailable/metric_row/help_bubble/local_time a nastaví title Modely. Statický nadpis Lifecycle a runtime říká, že brány a schválení přicházejí z backendu. GET /models dodá sources.models a sources.model_a; stránka neobsahuje spouštění tréninku, nasazení ani změnu dávky.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/modely.md).

<a id="symbol-78719c5ab3e72eef"></a>
### `registry_source`

**ID:** `SYMBOL-78719c5ab3e72eef` · **Umístění:** `admin-dashboard/app/templates/models.html:4`

```jinja
source_state and unavailable for models
```

Ukáže stav a čerstvost zdroje registru modelů před jeho kartami.

**Vstupy, výsledek, účinky a meze:** Vstup sources.models předá source_state a unavailable. Explicitní data=None nebo suppressed může vytvořit náhradní panel; tato makra sama nevracejí řídicí rozhodnutí pro následující karty. Důležité: níže se samostatně testuje pravdivost data, nikoli striktně state=ok.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/modely.md).

<a id="symbol-651b65186e693f43"></a>
### `registry_cards`

**ID:** `SYMBOL-651b65186e693f43` · **Umístění:** `admin-dashboard/app/templates/models.html:5`

```jinja
truthy models.data; loop; fields and Model A hash explanation
```

Vykreslí všechny modelové karty a rozliší nepoužitelný otisk živého Modelu A.

**Vstupy, výsledek, účinky a meze:** Pravdivé sources.models.data → smyčka data.models or[]. model_key má přednost, jinak key. Zobrazí gate,verdict,deployment,serving_approved,model_id,contract_version a source.hash_verified. Většina textů používá or pomlčka; serving zachovává false, otisk je None při chybějícím source. U klíče A a chybějícího/nepoužitelného otisku vysvětluje živý runtime mimo gitový artefakt; u jiného případu obecné ověření SHA. Stale/unknown s truthy data karty neschovají; syntetické suppressed s data může zobrazit zároveň výstrahu i karty. Neznamená to, že současný klient takový rozpor vydává. Prázdný dict nezobrazí karty ani obecné None prázdno.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/modely.md).

<a id="symbol-024dc40c8e7b7686"></a>
### `runtime_source`

**ID:** `SYMBOL-024dc40c8e7b7686` · **Umístění:** `admin-dashboard/app/templates/models.html:14`

```jinja
model_a source_state/unavailable and data fallback
```

Oddělí stav zdroje běhu Modelu A od samotného modelového registru.

**Vstupy, výsledek, účinky a meze:** sources.model_a předá source_state/unavailable; pro další pole nastaví model_a=data or{}. Obě datové odpovědi mohou mít odlišný stav i čas. Šablona neověřuje modelový soubor, záznam predikce ani oprávnění použití sama.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/modely.md).

<a id="symbol-a5767b8966f7fd02"></a>
### `runtime_signals`

**ID:** `SYMBOL-a5767b8966f7fd02` · **Umístění:** `admin-dashboard/app/templates/models.html:15`

```jinja
truthy runtime data; runtime and rollback alert attributes
```

Přidá běhový stav a rollback do souhrnného hodnocení stránky.

**Vstupy, výsledek, účinky a meze:** Jen při truthy model_a.data se vytvoří panel a dva data-alert-state. Runtime používá runtime_state or unknown; rollback převádí clear na ok, jinak rollback_state or unknown. Dashboard.js signály zařadí podle policy; zde nevzniká webhook ani stavová paměť hlídače. Rolled_back je kritický klíč.

**Současný kód** (HEAD `b035f4456`; nasazeno od dohledu 1.17.16 z 11. 11. 2026, bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Před oběma signály je věta pro `model_a.reason == 'shadow_user_not_configured'`. Při `runtime_state == 'misconfigured'` varuje, že model je zapnutý, ale chybí `MODEL_SHADOW_USER_ID` a nic neběží. Jinak sděluje, že model předpovědi není součástí instalace a nejde o poruchu. Věta nemění stav ani poplachové signály; `misconfigured` zůstává podle policy kritickým stavem.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/modely.md).

<a id="symbol-dd269dc1eddaa687"></a>
### `runtime_fields`

**ID:** `SYMBOL-dd269dc1eddaa687` · **Umístění:** `admin-dashboard/app/templates/models.html:20`

```jinja
state, serving approval, rollback and last success
```

Vypíše stav běhu, schválení, rollback a poslední úspěch.

**Vstupy, výsledek, účinky a meze:** Runtime text fallback unknown; samostatný status_badge u této metriky přidá pouze pokud původní runtime_state patří do [unknown]. Falsy runtime má přesto unknown explicitní signál v předchozí jednotce. Serving_approved je přímá hodnota, rollback or pomlčka, last_success_at přes local_time. Údaje nepočítá z času obnovení a neinterpretuje false jako chybu; schválení není totéž co aktivní stínový běh.

**Současný kód** (HEAD `b035f4456`; nasazeno nejpozději od dohledu 1.17.15 z 6. 11. 2026, bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Nápověda řádku Stav běhu vysvětluje i `misconfigured`: model je zapnutý bez `MODEL_SHADOW_USER_ID`, takže nic neběží. Podmínka samostatného odznaku (jen `unknown`) se nemění.

**Souvislosti:** [Výklad stránky](../../technika/dohled-modely-a-puvod.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/modely.md).
