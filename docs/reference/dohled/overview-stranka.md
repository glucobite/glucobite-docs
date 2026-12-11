# Reference stránky Přehled

[Reference](../README.md) · [Návod](../../dohled/prehled.md) · [Technický průchod](../../technika/dohled-prehled-stranka.md)

Vlastník: vývoj dohledu. Celá šablona overview,20 logických jednotek a108 kontrol původního Jinja vykreslení. [Platnost](../../zmeny/vydani.md). Syntetické odpovědi, bez skutečného backendu či osobních údajů.

## Modul `admin-dashboard/app/templates/overview.html`

<a id="symbol-88d8741c446aaf7b"></a>
### `layout`

**ID:** `SYMBOL-88d8741c446aaf7b` · **Umístění:** `admin-dashboard/app/templates/overview.html:1`

```jinja
base, imports, heading
```

Spojí provozní a modelové souhrny do úvodní stránky dohledu.

**Vstupy, výsledek, účinky a meze:** Dědí base, importuje sedm maker a nastaví nadpis Provoz na jedné obrazovce. GET / načítá sedm odpovědí, šablona přímo používá šest: overview, models, shadow_aggregate, shadow_aggregate_history, shadow_history a shadow_comparison. Sedmý shadow se zde nepoužije; jeho změna při přímém renderu nezměnila HTML. Načítání přesto má režii v hlavní route. Stránka nemá editor modelu, účtu ani souhlasu.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-4e686a7084a6018c"></a>
### `privacy_confirmation`

**ID:** `SYMBOL-4e686a7084a6018c` · **Umístění:** `admin-dashboard/app/templates/overview.html:44`

```jinja
confirmation fields and display-only date
```

Připraví rozsah potvrzení odděleně z backendu a konfigurace vlastní instance.

**Vstupy, výsledek, účinky a meze:** Privacy pochází z overview.data nebo prázdné mapy. Confirmed_for_backend uchová backendovou hodnotu, ale confirmed_for ji použije jen při pravdivém provoz.privacy_review_confirmed; jinak None. Datum se formátuje beze změny: tři části řetězce přes Jinja int, bez kalendářové validace, jiný text se ponechá a absence je pomlčka. Nastavení samo nepřepočítává počet ani review; jde o výběr textového potvrzení.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-85749cc654939fcd"></a>
### `privacy_required`

**ID:** `SYMBOL-85749cc654939fcd` · **Umístění:** `admin-dashboard/app/templates/overview.html:50`

```jinja
review required, old/new limit language
```

Zobrazí požadavek na nové posouzení nezávisle na nastavení potvrzení.

**Vstupy, výsledek, účinky a meze:** Review required vždy vytvoří role=alert. S platným lokálním confirmed_for mluví o překročení rozsahu a ukáže potvrzení; jen s confirmed_for_backend mluví o dalším pacientovi a výslovně nenastavené konfiguraci; bez obou zachová starší formulaci o druhém pacientovi. Zobrazuje real_patients a review_limit. Nemá status-badge/data-alert-state a neodesílá webhook. False v konfiguraci tento požadavek nevypíná.

**Současný kód** (HEAD `b035f4456`; nasazeno od dohledu 1.17.16 z 11. 11. 2026, bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Text pruhu mluví obecně (bez „majitel“). Společný odstavec vysvětluje anonymizaci místo skrývání pod prahem k≥5 a radí rozhodnutí buď potvrdit v konfiguraci serveru (`PRIVACY_REVIEW_CONFIRMED_FOR` / `_ON` / `_REF`) a dohledu (`DASHBOARD_PRIVACY_REVIEW_CONFIRMED`), nebo vrátit skrývání přepínačem `admin_dashboard_service.AGGREGATE_K_SUPPRESSION` v kódu serveru. Odkaz na interní backlog v textu není. Větvení nadpisů se nemění.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-e4bd1171af43e8b6"></a>
### `privacy_confirmed`

**ID:** `SYMBOL-e4bd1171af43e8b6` · **Umístění:** `admin-dashboard/app/templates/overview.html:64`

```jinja
confirmed review for multiple real patients
```

Rozliší zobrazené potvrzení a nenastavené potvrzení pro více pacientů.

**Vstupy, výsledek, účinky a meze:** Review not_required a real_patients>1 mají při truthy confirmed_for tichý role=status s rozsahem, datem a referencí. Existuje-li potvrzení pouze v backendu a lokální flag není pravdivý, vznikne vlastní role=status Potvrzení rozhodnutí o soukromí nenastaveno. Bez backendového rozsahu nebo při nule/jednom pacientovi tyto řádky nevzniknou. Nejde o nový právní nebo odborný závěr.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-10c384ebe1e1b0dd"></a>
### `privacy_unknown`

**ID:** `SYMBOL-10c384ebe1e1b0dd` · **Umístění:** `admin-dashboard/app/templates/overview.html:68`

```jinja
unknown patient count
```

Přizná, že počet skutečných pacientů není známý.

**Vstupy, výsledek, účinky a meze:** Review unknown má vlastní panel role=status a text Nevíme, kolik je skutečných pacientů. Bez známého review či při jiném řetězci žádný z těchto tří panelů nevznikne. Chybějící počet nepřevádí na nulu; obecná metadata overview mohou samostatně signalizovat chybu.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-7a73f414bcd14790"></a>
### `overview_source`

**ID:** `SYMBOL-7a73f414bcd14790` · **Umístění:** `admin-dashboard/app/templates/overview.html:75`

```jinja
source state and local labels
```

Zobrazí metadata souhrnu a připraví názvy služeb.

**Vstupy, výsledek, účinky a meze:** Source_state a unavailable patří obálce overview. Data or{} a pevné mapy popisují pět služeb; neznámý klíč má vlastní název a obecnou nápovědu. Metadata nejsou automaticky metadaty modelů a historií. Nápověda API zmiňuje /health, ale get_overview nastavuje api=ok při úspěšném sestavení odpovědi.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-78da3d546eada554"></a>
### `system_cards`

**ID:** `SYMBOL-78da3d546eada554` · **Umístění:** `admin-dashboard/app/templates/overview.html:77`

```jinja
scalar/mapping service state cards
```

Vykreslí infrastrukturní stavy bez vlastního měření.

**Vstupy, výsledek, účinky a meze:** Sekce vzniká pro data is not none, tedy i prázdný dict. Iteruje system or{}; mapping používá item.state, jinak přímou hodnotu. Stav je hodnotou i stavem metric_card. Šablona nevolá DB ani zápis do úložiště, tyto kontroly provádí backend. Úspěšná smyčka plánované úlohy nedokládá tok konkrétního zdroje.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-287e1c28b24539c6"></a>
### `accounts_privacy`

**ID:** `SYMBOL-287e1c28b24539c6` · **Umístění:** `admin-dashboard/app/templates/overview.html:80`

```jinja
account counts, anonymization and real patients
```

Vykreslí počty účtů, režim agregátů a odpovídající nápovědu soukromí.

**Vstupy, výsledek, účinky a meze:** Celá sekce vyžaduje truthy accounts; total/active/inactive/admin mají vlastní názvy, jiný klíč obecný Počet účtů. Při privacy doplní režim k_suppression nebo anonymizace a real_patients. Nápověda již netvrdí pevné potvrzení ze staré instalace: používá confirmed_for, datum a referenci pouze při lokálně povoleném potvrzení, jinak nenastaveno. Účet, pacient a shadow subjekt jsou různé definice; samotný popisek nedokládá anonymitu.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-690d43fbae55ce28"></a>
### `model_cards`

**ID:** `SYMBOL-690d43fbae55ce28` · **Umístění:** `admin-dashboard/app/templates/overview.html:82`

```jinja
independent registry summary
```

Převezme stručný stav každého záznamu registru.

**Vstupy, výsledek, účinky a meze:** Samostatná metadata models a unavailable; při pravdivých data iteruje models or[]. Model_key má fallback na key. Gate, verdict a deployment mají pro falsy hodnotu pomlčku, serving_approved se vypíše přímo včetněFalse. State obálky je třídou karty, ale state=ok není podmínkou; stale s daty zůstává čitelné. Přítomnost modelu není schválení serving.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-b346fd984008d9cd"></a>
### `shadow_gate`

**ID:** `SYMBOL-b346fd984008d9cd` · **Umístění:** `admin-dashboard/app/templates/overview.html:84`

```jinja
suppressed/no rows/ok, single-person label
```

Rozliší nevydaný, prázdný a dostupný shadow souhrn.

**Vstupy, výsledek, účinky a meze:** Single_subject se určí z anonymization metadat, nikoli z počtu řádků. Suppressed nebo cohort_below_k má přednost, potom no_rows_in_window (i při unknown), potom ok+pravdivá data. Single_subject mění vysvětlení na hodnoty jednoho člověka. Ostatní větev používá unavailable; stale s daty nemá metriky ani další prázdný panel, pouze metadata zdroje.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-f33fa9130f94aef6"></a>
### `shadow_metrics`

**ID:** `SYMBOL-f33fa9130f94aef6` · **Umístění:** `admin-dashboard/app/templates/overview.html:102`

```jinja
counts, medians, raw IQR and p95
```

Zobrazí velikost souboru a převzaté metriky.

**Vstupy, výsledek, účinky a meze:** Active_shadow_users, total_attempts a paired_count jsou přímé počty. MAE median a coverage median používají vnořená pole, jinakNone; suffix zůstává mmol/L nebo%. Celková IQR jde přímo do metric_card a seznam zůstane v hranatých závorkách, bez iqr_range. P95_latency_ms má ms. Šablona nepočítá medián, kvartily, pokrytí ani percentily. Chybějící hodnota není nula.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-557da8c1142254f0"></a>
### `shadow_detail`

**ID:** `SYMBOL-557da8c1142254f0` · **Umístění:** `admin-dashboard/app/templates/overview.html:110`

```jinja
expanded overall MAE and sample count
```

Rozbalí kontext celkové MAE a počtu přispívajících uživatelů.

**Vstupy, výsledek, účinky a meze:** Details/summary opakuje stejnou celkovou MAE a IQR, přidává mae_mmol.n_users. Opakování není nezávislé měření. Bez mae_mmol jsou hodnotyNone a společné makro ukáže pomlčku. Popisky zohledňují single_subject; rozbalení model nespouští.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-53b1bcd1c80a05e8"></a>
### `rapid_metrics`

**ID:** `SYMBOL-53b1bcd1c80a05e8` · **Umístění:** `admin-dashboard/app/templates/overview.html:115`

```jinja
rapid state branches, units and definition
```

Zobrazí podskupinu rychlé změny nebo důvod její absence.

**Vstupy, výsledek, účinky a meze:** Pravdivé rapid_change se state ok ukáže median MAE, IQR přes iqr_range, median coverage a latence p50/p95 s jednotkami, dále definition_version nebo pomlčku. Následují v pořadí suppressed, unknown, no_rows_in_window a obecný fallback neotagovaných řádků. Unknown má přednost před no_rows. Stale bez zvláštního důvodu také padá do neotagovaného fallbacku. Flag, definici ani metriky šablona nedopočítává.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-bd6f11435b54200e"></a>
### `shadow_explanation`

**ID:** `SYMBOL-bd6f11435b54200e` · **Umístění:** `admin-dashboard/app/templates/overview.html:122`

```jinja
explanatory text and unavailable fallback
```

Přidá vysvětlení výzkumného řezu a uzavře agregát.

**Vstupy, výsledek, účinky a meze:** Text Proč tento řez sledujeme je statický a zmiňuje A-v2 experiment; není novou klinickou validací. Vysvětluje srovnání rapid/celkový a nepředstírá chybějící úplnou distribuci latence. Mimo dostupnou větev volá unavailable s obálkou; toto makro rozlišuje explicitníNone/suppressed, nikoli všechny stavy.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-18cdf6fc30521be2"></a>
### `aggregate_history`

**ID:** `SYMBOL-18cdf6fc30521be2` · **Umístění:** `admin-dashboard/app/templates/overview.html:124`

```jinja
aggregate charts or fallback
```

Předá agregovanou historii třem grafům.

**Vstupy, výsledek, účinky a meze:** Ok+data+series vytvoří rapid-mae/coverage/latency canvas a JSON celých data přes tojson. Unknown nebo explicitníNone má Agregovaná historie není dostupná. Ostatní včetně stale/suppressed s body skončí Zatím žádné historické body/not_instrumented. Text nerozlišuje prázdno od nezpůsobilého stavu. Chybějící dny zpracuje charts.js.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-0fd5f94d8eafcf35"></a>
### `shadow_history`

**ID:** `SYMBOL-0fd5f94d8eafcf35` · **Umístění:** `admin-dashboard/app/templates/overview.html:128`

```jinja
shadow charts and window links
```

Předá historii jednoho pozorovaného konta dvěma grafům.

**Vstupy, výsledek, účinky a meze:** Panel s7/30/90d odkazy vzniká vždy; aria-current odpovídá history_window. Ok+data+series vytvoří shadow-volume/quality a JSON pouzeseries. Unknown/None znamená chybu načtení, ostatní včetně stale/suppressed s body Zatím málo historických dat. Okno mění historii, ne pevný 7denní agregát. Populace se liší od platformní agregované historie.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-a673bbc9164efd4b"></a>
### `comparison`

**ID:** `SYMBOL-a673bbc9164efd4b` · **Umístění:** `admin-dashboard/app/templates/overview.html:132`

```jinja
strict ok comparison JSON
```

Předá řadu pro změnu proti předchozímu období.

**Vstupy, výsledek, účinky a meze:** Jen ok a pravdivá data.series vloží shadow-comparison-data přes tojson. Route žádá 60d bez ohledu na zvolené okno. Stale/unknown/suppressed nebo prázdno JSON nevytvoří, panel trendu zůstane. Chybějící dny se tu nezamění za nulu.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-8ca1bf2e9e9c475b"></a>
### `trend`

**ID:** `SYMBOL-8ca1bf2e9e9c475b` · **Umístění:** `admin-dashboard/app/templates/overview.html:133`

```jinja
four metric delta placeholders
```

Připraví čtyři cíle pro browserový výpočet trendů.

**Vstupy, výsledek, účinky a meze:** Panel vždy; délka 30 pro 30d,7 pro 7d, jinak 0 včetně 90d. Availability_pct/interval_coverage_pct preferujíhigher, mae_mmol/p95_latency_ms lower. Výchozí text je nedostatek předchozího okna. Dashboard.js u shadow porovnává průměry dostupných konečných hodnot v oknech; šablona nepočítá trend ani nekontroluje úplnost dní. Barva není klinické schválení.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-2f61579d08ea9e3e"></a>
### `clinical_gate`

**ID:** `SYMBOL-2f61579d08ea9e3e` · **Umístění:** `admin-dashboard/app/templates/overview.html:145`

```jinja
clinical card suppression or unknown
```

Samostatně vysvětlí nevydané nebo neznámé klinické souhrny.

**Vstupy, výsledek, účinky a meze:** Suppressed stačí v obálce overview, privacy.reason=cohort_below_k nebo clinical_cards. Explicitní clinical_cardsNone/unknown má Nevíme, kolik je účtů. Chybějící Undefined nesplní is none ani rovnostunknown a vlastní panel nevytvoří; obecný unknown může být vidět jinde. Nezaměňovat s privacy.review a rozsahem rozhodnutí.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

<a id="symbol-7a73a0da7fbccdd6"></a>
### `instrumentation`

**ID:** `SYMBOL-7a73a0da7fbccdd6` · **Umístění:** `admin-dashboard/app/templates/overview.html:146`

```jinja
future readiness numeric/bool display
```

Vykreslí připravené karty budoucí personalizace.

**Vstupy, výsledek, účinky a meze:** Readiness, per_user_models a training_queue jsou aktivní při booleanTrue nebo number>0. Kladné číslo odlišné odTrue ukáže N aktivních, True text aktivní/data jsou dostupná. False,0,záporné číslo,None,Undefined a číselný string zůstanou neaktivní se state not_started. Aktuální backend všechny tři nastavujeFalse. Zelené syntetické varianty dokazují renderer, nikoli zavedené modely či frontu.

**Souvislosti:** [Technický průchod](../../technika/dohled-prehled-stranka.md), [návod](../../dohled/prehled.md), [grafy](grafy.md), [browserové stavy a trendy](browser.md), [společné šablony](spolecne-sablony.md).

**Doplněný přezkum 22. října:** změny celého souboru porovnány s přesnou starší revizí. Nových 30 kontrol ověřuje původní předání provozních deklarací a skutečné Jinja HTML; ostatní původní doklady zůstávají oddělené. [Rozsah a příprava nosiče](../../vyvoj/overeni-dokumentace.md#overeni-dohled-provozni-deklarace).
