# Reference společných šablon dohledu

[Reference](../README.md) · [Ovládání](../../dohled/ovladani.md) · [Technický kontext](../../technika/dohled-sablony.md)

Vlastník: vývoj dohledu. Celé base.html/login.html/macros.html:22 logických jednotek a121 původních Jinja kontrol. [Verze a dostupnost](../../zmeny/vydani.md). Skutečný prohlížeč, CSS a síť nebyly tímto během ověřeny.

## Modul `admin-dashboard/app/templates/base.html`

<a id="symbol-44aa1a794f54cb85"></a>
### `document.head`

**ID:** `SYMBOL-44aa1a794f54cb85` · **Umístění:** `admin-dashboard/app/templates/base.html:1`

```jinja
HTML language/head, title block, styles, Chart.js and public JSON
```

Připraví český dokument, vzhled a pořadí klientských skriptů všech přihlášených stránek.

**Vstupy, výsledek, účinky a meze:** Vstup title block a dashboard_policy z webového kontextu. Default titul GlucoBite Dohled; načítá favicon a styles.css, externí Chart.js4.4.0 s integritním hashem/crossorigin/no-referrer, poté místní charts.js a dashboard.js, všechny skripty defer. Pravdivá policy se vkládá jako application/json pomocí tojson, nikoli jako spustitelný text; falsy ji vynechá. Šablona neověřuje dostupnost CDN, cookies ani síťové pravidlo. Dědí ji devět přihlášených obsahových stránek; login je samostatný.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-0b92945f0ba8d94e"></a>
### `navigation`

**ID:** `SYMBOL-0b92945f0ba8d94e` · **Umístění:** `admin-dashboard/app/templates/base.html:17`

```jinja
brand and section-based aria-current navigation
```

Umožní přepínat devět dohledových ploch a označí právě otevřenou.

**Vstupy, výsledek, účinky a meze:** Značka odkazuje na /. Nav uvádí Přehled, Pacienti, Systém, Modely, Chyby appky, Potraviny, Účty a souhlasy, Studie a Provenance; section přesnou shodou přidá aria-current=page. HTML samo neověřuje oprávnění ani nefiltruje položky podle role; vstup chrání webové handlery. Odkazy předávají serveru samostatné GET, ne místní přepnutí bez načtení.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-39f83bcbdea589cf"></a>
### `logout`

**ID:** `SYMBOL-39f83bcbdea589cf` · **Umístění:** `admin-dashboard/app/templates/base.html:30`

```jinja
POST logout form with csrf_token
```

Vytvoří formulář pro ukončení serverové relace dohledu.

**Vstupy, výsledek, účinky a meze:** POST /logout se skrytým csrf_token z kontextu a tlačítkem Odhlásit. Hodnota je HTML escapovaná; cookie a token backendu formulář neobsahuje. Správnost CSRF a zničení relace zajišťuje handler main, šablona jen odeslání.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-1e4d9bac2d14ce52"></a>
### `platform_placeholder`

**ID:** `SYMBOL-1e4d9bac2d14ce52` · **Umístění:** `admin-dashboard/app/templates/base.html:36`

```jinja
unknown live region before JavaScript
```

Zobrazí počáteční neurčitý stav, než jej přepočítá JavaScript.

**Vstupy, výsledek, účinky a meze:** Statický section#platform-status se state-unknown, role=status a aria-live=polite. Text Stav platformy se vyhodnocuje / Čekám na stav komponent. Není zde serverové konečné rozhodnutí; při vypnutém nebo přerušeném dashboard.js může tento stav zůstat.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-d9e7a4ac72a89b85"></a>
### `live_banner`

**ID:** `SYMBOL-d9e7a4ac72a89b85` · **Umístění:** `admin-dashboard/app/templates/base.html:37`

```jinja
fetched_at and path-only refresh link
```

Ukáže čas sestavení stránky a odkaz na ruční načtení aktuální cesty.

**Vstupy, výsledek, účinky a meze:** fetched_at se vloží do textu, datetime a UTC nápovědy, s třídami pro relativní přepočet. Odkaz Obnovit používá request.url.path bez query, a může tedy ztratit parametr historie. Statická věta o serverovém API a nepředávání tokenů není kontrola obsahu konkrétní odpovědi; samotný čas stažení nedokládá čerstvost zdroje.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-9d0efef4541b1cd9"></a>
### `preferences`

**ID:** `SYMBOL-9d0efef4541b1cd9` · **Umístění:** `admin-dashboard/app/templates/base.html:41`

```jinja
timezone, disabled CSV, refresh checkbox and export live region
```

Nabídne export grafových dat a zapnutí automatické obnovy.

**Vstupy, výsledek, účinky a meze:** HTML vytváří timezone-label, výchozí disabled tlačítko export-view-csv, nezaškrtnutý auto-refresh-toggle s textem 60 s a prázdný export-status s aria-live. Charts.js podle dostupných grafů aktivuje export, dashboard.js obnoví uloženou volbu i zónu. Bez skriptů prvky samy neprovedou tyto funkce; HTML default nemusí odpovídat následně obnovené volbě prohlížeče.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-7a17720df48f7de4"></a>
### `content_slot`

**ID:** `SYMBOL-7a17720df48f7de4` · **Umístění:** `admin-dashboard/app/templates/base.html:49`

```jinja
block content
```

Přijme obsah jedné konkrétní dohledové stránky.

**Vstupy, výsledek, účinky a meze:** Jinja block content nemá v base vlastní obsah. Potomek dodá karty/tabulky/JSON zdrojů v rámci společného main; základ tím nemění jejich datové kontrakty nebo dostupnost. Šablona sama nemá žádný obecný editor záznamů.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-342e3ab0c3f876a9"></a>
### `footer`

**ID:** `SYMBOL-342e3ab0c3f876a9` · **Umístění:** `admin-dashboard/app/templates/base.html:51`

```jinja
fixed cache/network labels and timezone target
```

Vypíše časovou zónu a nakonfigurovaný popisek vnějšího omezení IP.

**Vstupy, výsledek, účinky a meze:** Cache-Control: no-store zůstává pevný text a footer-timezone cílový element browserového přepnutí zóny. IP allowlist má nyní truthy provoz.ip_allowlist_label, jinak nenastaveno (s ikonou otazníku). Běžný text prochází HTML autoescape. Značka nepřečte skutečné hlavičky ani nginx; popisek je deklarace z konfigurace, nikoli měření její účinnosti.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

## Modul `admin-dashboard/app/templates/login.html`

<a id="symbol-fd031eb3bc7ed1d3"></a>
### `document`

**ID:** `SYMBOL-fd031eb3bc7ed1d3` · **Umístění:** `admin-dashboard/app/templates/login.html:1`

```jinja
standalone login document, title/styles and session explanation
```

Vytvoří samostatnou přihlašovací stránku bez správní navigace a grafových skriptů.

**Vstupy, výsledek, účinky a meze:** Český dokument s titulkem Přihlášení · GlucoBite Dohled, viewportem, faviconem, styles.css, nadpisem a vysvětlením serverové paměti tokenů. Nedědí base.html a nenačítá charts.js/dashboard.js. K zobrazení jej předává main.login_page nebo chybová větev main.login; nezjišťuje sám dostupnost backendu.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-bb298288d304e928"></a>
### `error`

**ID:** `SYMBOL-bb298288d304e928` · **Umístění:** `admin-dashboard/app/templates/login.html:7`

```jinja
conditional escaped error with role alert
```

Zobrazí předanou chybu přihlášení jako upozornění.

**Vstupy, výsledek, účinky a meze:** Pravdivý error z kontextu → p.error-message s role=alert a escapovaným textem; prázdný nebo chybějící error odstavec nevytvoří. Nerozlišuje sama příčinu chyby a nevkládá do formuláře dřívější heslo.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-b135d94632432f64"></a>
### `form`

**ID:** `SYMBOL-b135d94632432f64` · **Umístění:** `admin-dashboard/app/templates/login.html:8`

```jinja
POST login, hidden csrf, required email/password, submit
```

Vyžádá e-mail a heslo a odešle je webové přihlašovací vrstvě.

**Vstupy, výsledek, účinky a meze:** POST /login, skrytý login_csrf_token, e-mail type=email/autocomplete=username/required a heslo type=password/autocomplete=current-password/required, tlačítko Přihlásit. Required a type jsou klientské požadavky formuláře, nenahrazují serverovou kontrolu. Nevykonává přímý login do backendu; server kontroluje host/origin/CSRF a obstará tokeny.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

## Modul `admin-dashboard/app/templates/macros.html`

<a id="symbol-f0a29f763fcc15d3"></a>
### `status_badge`

**ID:** `SYMBOL-f0a29f763fcc15d3` · **Umístění:** `admin-dashboard/app/templates/macros.html:54`

```jinja
{% macro status_badge(state) -%}
```

Převede stavový klíč na sdílený český odznak s ikonou a nápovědou.

**Vstupy, výsledek, účinky a meze:** state → HTML span.status-badge se state třídou, title a aria-label. Pevná mapa 15 stavů zahrnuje ok,error,stale,degraded,unknown,suppressed,not_instrumented,not_started,conflict,critical,armed,off,misconfigured,configured,not_configured. Neznámý stav má ikonu? a původní escapovaný text; falsy používá unknown/Neznámé. Sama neověřuje obsah zdroje, doručení ani stav úlohy. Dashboard.js odznaky používá jako signály stránky, ale pouze vybrané klíče z policy mění souhrnnou barvu. Texty armed/off nelze chápat jako nový důkaz fungování nebo úmyslu obsluhy.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-6036a9bd514ea398"></a>
### `version_verdict`

**ID:** `SYMBOL-6036a9bd514ea398` · **Umístění:** `admin-dashboard/app/templates/macros.html:102`

```jinja
{% macro version_verdict(verdict, show_note=false) -%}
```

Vykreslí slovní výsledek kompatibility, který sám nebarví stav platformy.

**Vstupy, výsledek, účinky a meze:** verdict poskytuje css,note,label,icon z versions.py; show_note=false. Odznak používá patient-flag, nikoli status-badge. Title přes note_plain odstraňuje podporované značky a engine escapuje atribut; volitelná poznámka přes note_html dovolí jeho omezené strong/code. Makro neurčuje kompatibilitu samo. Běžné vstupní texty se escapují; explicitně důvěryhodný Markup zachovává svou důvěru podle filtru.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-a8d40ba54e9f4b38"></a>
### `version_line`

**ID:** `SYMBOL-a8d40ba54e9f4b38` · **Umístění:** `admin-dashboard/app/templates/macros.html:111`

```jinja
{% macro version_line(label, code, value, verdict, show_note=true) -%}
```

Spojí název komponenty, technický klíč, verzi a její verdikt.

**Vstupy, výsledek, účinky a meze:** label,code,value,verdict,show_note=true → odstavec. Falsy value včetně číselné 0 nahrazuje nedorazilo nic; text 0 zachová. Vloží version_verdict bez jeho poznámky a samostatně podle show_note jednu note_html. Nemění backendovou matici ani neblokuje aplikaci.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-0c0a6cc4d35b8cce"></a>
### `help_bubble`

**ID:** `SYMBOL-0c0a6cc4d35b8cce` · **Umístění:** `admin-dashboard/app/templates/macros.html:121`

```jinja
{% macro help_bubble(label, text) -%}
```

Vytvoří rozbalitelné vysvětlení metriky bez vlastního JavaScriptu.

**Vstupy, výsledek, účinky a meze:** label,text → HTML details se summary? a aria-label Vysvětlení metriky…, obsah s role=note. U běžných řetězců zachová autoescape. Otevírání a zavírání obstará nativní details v prohlížeči; makro samo nepočítá vysvětlovanou metriku.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-65ab6afa9acecdc1"></a>
### `local_time`

**ID:** `SYMBOL-65ab6afa9acecdc1` · **Umístění:** `admin-dashboard/app/templates/macros.html:128`

```jinja
{% macro local_time(value, style='datetime') -%}
```

Připraví původní čas pro pozdější lokalizaci v prohlížeči.

**Vstupy, výsledek, účinky a meze:** value,style=datetime → při truthy time.js-prague-time s datetime/titleUTC/data-time-style a doslovnou escapovanou hodnotou; při falsy pomlčka. Neparsuje platnost ISO ani nepřevádí zónu. Dashboard.js doplní čas Europe/Prague, ale style v současnosti ignoruje. Neplatný neprázdný čas se může vykreslit doslovně.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-8a6046f6aa3ede10"></a>
### `iqr_range`

**ID:** `SYMBOL-8a6046f6aa3ede10` · **Umístění:** `admin-dashboard/app/templates/macros.html:132`

```jinja
{% macro iqr_range(value) -%}
```

Vypíše dvojici mezí mezikvartilového rozpětí, pokud vstup splní tvarovou podmínku.

**Vstupy, výsledek, účinky a meze:** value musí být Jinja sequence, ne string, length 2; potom vypíše value[0]–value[1], jinak pomlčku. Nepočítá kvartily a neověřuje čísla ani pořadí. Jinja sequence může zahrnout i mapu: mapa se dvěma textovými klíči vede k prázdným položkám kolem pomlčky. Smíšená dvojice či obrácené meze nejsou odmítnuty. Volají modelové souhrny.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-c466f13e13e76b23"></a>
### `metric_card`

**ID:** `SYMBOL-c466f13e13e76b23` · **Umístění:** `admin-dashboard/app/templates/macros.html:136`

```jinja
{% macro metric_card(label, code, value, help, state=none, suffix='') -%}
```

Vytvoří číselnou kartu s názvem, technickým klíčem, nápovědou a případným stavem.

**Vstupy, výsledek, účinky a meze:** label,code,value,help,state=None,suffix=prázdný. Pouze Python/Jinja None se změní na pomlčku; nula a false se zachovají a suffix se připojí i k pomlčce. Truthy state přidá CSS třídu a status_badge; nápověda deleguje help_bubble. Chybějící Undefined není None a může vytvořit prázdný výsledek. Jednotku určuje volající suffix, makro ji nekontroluje.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-f757c776278da478"></a>
### `metric_row`

**ID:** `SYMBOL-f757c776278da478` · **Umístění:** `admin-dashboard/app/templates/macros.html:148`

```jinja
{% macro metric_row(label, code, value, help, state=none) -%}
```

Vypíše kompaktní řádek metriky se stejnými stavovými pravidly jako karta.

**Vstupy, výsledek, účinky a meze:** label,code,value,help,state=None → div s názvem, klíčem a hodnotou; None→pomlčka, jiné hodnoty se vypíší včetně nuly/false. Volitelně třída a status_badge, vždy help_bubble. Nemá suffix parametr, jednotka tedy musí být v předané hodnotě či popisku. Význam čítačů ani rozsahy nevaliduje.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-214d67bffeb589f3"></a>
### `source_state`

**ID:** `SYMBOL-214d67bffeb589f3` · **Umístění:** `admin-dashboard/app/templates/macros.html:157`

```jinja
{% macro source_state(source, label) -%}
```

Zobrazí metadata jednoho zdroje vedle sdíleného odznaku.

**Vstupy, výsledek, účinky a meze:** source se state,freshness,as_of,error_code a label → role=status, technický state, status_badge, čerstvost a local_time. Pravdivý error_code přidá escapovaný code; chybějící/falsy se skryje. Nevyvozuje nový stav ze stáří, nevolá API a nekontroluje schema_version; očekává již zkontrolovanou obálku klienta.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-6aade91540f8e26a"></a>
### `unavailable`

**ID:** `SYMBOL-6aade91540f8e26a` · **Umístění:** `admin-dashboard/app/templates/macros.html:173`

```jinja
{% macro unavailable(source) -%}
```

Vytvoří náhradní blok, když je obálka potlačená nebo má explicitně data=None.

**Vstupy, výsledek, účinky a meze:** source.state=suppressed má přednost a zavolá empty_state s informací o nevydaném souhrnu, i kdyby data byla vyplněna. Jinak pouze data is none vytvoří Data nejsou dostupná, state nebo unknown a původní state jako code. Prázdný dict a chybějící data jako Undefined nejsou None a nevytvoří žádný blok. Skryté hodnoty nepočítá jako nulu. Historická vysvětlení obsažená v nápovědě nejsou novým ověřením běžícího backendu.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

<a id="symbol-85ba07453065b656"></a>
### `empty_state`

**ID:** `SYMBOL-85ba07453065b656` · **Umístění:** `admin-dashboard/app/templates/macros.html:181`

```jinja
{% macro empty_state(state, title, message, code=none, level='h3') -%}
```

Vykreslí jednotný prázdný či chybový panel s důvodem.

**Vstupy, výsledek, účinky a meze:** state,title,message,code=None,level=h3 → section.empty-state, stavový odznak, nadpis z interně předané úrovně, případně truthy code a zpráva. Role=alert jen pro unknown,error,conflict; ostatní včetně critical mají role=status. HTML autoescape chrání běžné texty. Úroveň nadpisu není validátor libovolných externích značek; současní volající ji předávají interně. Nerozhoduje, zda neúspěch vznikl výpadkem, potlačením či nulovým počtem.

**Souvislosti:** [Vykreslování společných prvků](../../technika/dohled-sablony.md), [webový průchod](hlavni-web.md), [verze](verze.md), [browserové ovládání](browser.md), [uživatelský postup správce](../../dohled/ovladani.md).

**Doplněný přezkum 22. října:** změny celého souboru porovnány s přesnou starší revizí. Nových 30 kontrol ověřuje původní předání provozních deklarací a skutečné Jinja HTML; ostatní původní doklady zůstávají oddělené. [Rozsah a příprava nosiče](../../vyvoj/overeni-dokumentace.md#overeni-dohled-provozni-deklarace).
