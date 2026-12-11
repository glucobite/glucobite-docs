# Reference stránky Studie

[Reference](../README.md) · [Návod](../../dohled/studie.md) · [Technický kontext](../../technika/dohled-studie.md)

Vlastník: vývoj dohledu. Celá původní šablona a vymezené logické jednotky; součást 95 kontrol tří stránek v Jinja. [Platnost](../../zmeny/vydani.md). Bez skutečného prohlížeče nebo účtu.

## Modul `admin-dashboard/app/templates/study.html`

<a id="symbol-6e7d4447b717bc0d"></a>
### `layout`

**ID:** `SYMBOL-6e7d4447b717bc0d` · **Umístění:** `admin-dashboard/app/templates/study.html:1`

```jinja
extends/base/title; heading
```

Zařadí stránku Studie do dohledu a vymezí metadata náboru.

**Vstupy, výsledek, účinky a meze:** Dědí base a sdílená makra, title Studie. GET /study předává oddělené zdroje study_invites/study_summary a konfiguraci study_target. Statický text říká, že web kódy nevydává. Stránka má jen společný odhlašovací formulář; vydávací příkazy jsou zobrazený text.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-e2943f2fa59ada63"></a>
### `invite_source`

**ID:** `SYMBOL-e2943f2fa59ada63` · **Umístění:** `admin-dashboard/app/templates/study.html:6`

```jinja
metadata, unavailable and strict ok gate
```

Zobrazí metadata zdroje pozvánek a rozhodne o jejich tabulce a počtech.

**Vstupy, výsledek, účinky a meze:** invite_source=sources.study_invites, source_state a unavailable, data fallback{},counts fallback{}. Tabulka a čtyři karty vznikají jen při state přesněok a truthy data. Stale s daty se zde skryje; unlike Models nejsou data sama dostačující. Chybějící data mohou ukázat náhradní panel, ale prázdný dict má odlišné chování.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-e9a8f5f461e48222"></a>
### `invite_table`

**ID:** `SYMBOL-e9a8f5f461e48222` · **Umístění:** `admin-dashboard/app/templates/study.html:9`

```jinja
notes/status/times and empty invites
```

Vypíše poznámku a časové údaje pozvánek nebo potvrzený prázdný seznam.

**Vstupy, výsledek, účinky a meze:** Neprázdné invites → tabulka Štítek/Stav/Vytvořeno/Expiruje/Použito kdy. Falsy note→Bez štítku; unused/used/expired mají český text, jiný stav Neznámý. Created vždy time s textem fallback pomlčka, expires/used se vytvářejí jen při truthy času, jinak Bez expirace/pomlčka. Hodnoty se escapují, časy dále lokalizuje dashboard.js. Prázdný seznam→not_started/Zatím nebyl vydán žádný kód. V tabulce není plaintext kódu ani hash a není zde odvolání či editace.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-96958f8855b98f77"></a>
### `invite_counts`

**ID:** `SYMBOL-96958f8855b98f77` · **Umístění:** `admin-dashboard/app/templates/study.html:15`

```jinja
four counts only under ok invite source
```

Ukáže čtyři počty pozvánek ze stejné odpovědi jako tabulka.

**Vstupy, výsledek, účinky a meze:** Pouze uvnitř brány ok/data; metric_card přímo čte issued,used,unused,expired. Šablona nesčítá tabulku ani nekontroluje rovnost počtů. Tvar kontroluje specializovaný klient; chybějící atribut ve vynuceném syntetickém vstupu zůstane hranicí maker.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-6ebd4cf8c59e5bf6"></a>
### `summary_gate`

**ID:** `SYMBOL-6ebd4cf8c59e5bf6` · **Umístění:** `admin-dashboard/app/templates/study.html:23`

```jinja
separate source and strict ok/data gate
```

Vyhodnotí dostupnost souhrnu účtů nezávisle na pozvánkách.

**Vstupy, výsledek, účinky a meze:** summary=sources.study_summary,data or{}. Čísla a graf jen při přesném state=ok a truthy data. Tato větev nemá vlastní source_state, takže oddíl neukazuje samostatně source freshness/as_of. Výpadek pozvánek nemusí skrýt souhrn a naopak. Zbylé stavy přecházejí do summary_fallback.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-3d3c8c1450155cd3"></a>
### `accounts`

**ID:** `SYMBOL-3d3c8c1450155cd3` · **Umístění:** `admin-dashboard/app/templates/study.html:26`

```jinja
total/active/inactive/active_last_7d
```

Vypíše počty studijních účtů a zvlášť nedoloženou týdenní aktivitu.

**Vstupy, výsledek, účinky a meze:** accounts=summary_data.accounts or{}; total,active,inactive přímo do metric_card. active_last_7d=None se výslovně mění na pomlčku; text vysvětluje chybějící schválenou definici aktivity. Makro neprovádí dotaz na účty, nepočítá týdenní aktivitu a nevytváří seznam osob.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-f06e6019717c8e35"></a>
### `progress`

**ID:** `SYMBOL-f06e6019717c8e35` · **Umístění:** `admin-dashboard/app/templates/study.html:32`

```jinja
joined/target percentage and clamped progress
```

Porovná počet zapojených účtů s nastaveným náborovým cílem.

**Vstupy, výsledek, účinky a meze:** joined=accounts.total or0, study_target z konfigurace. Text joined z target; procento joined/target×100 přes round(0)|int, při falsy target 0. HTML progress value=min(joined,target),max=target; procentní text se při překročení neomezuje. Synteticky 18/15→120 % a plný pruh,1/40→2 % podle půlení round. Vstupní typy a kladnost tu znovu nevaliduje; běžná konfigurace cíle má vlastní validaci. Měří počet registrací vůči cíli, ne dokončení nebo kvalitu studie.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-6d5035744d602e76"></a>
### `timeline`

**ID:** `SYMBOL-6d5035744d602e76` · **Umístění:** `admin-dashboard/app/templates/study.html:33`

```jinja
JSON/canvas or not_started
```

Předá registrační řadu grafu, nebo vysvětlí, že zatím nemá body.

**Vstupy, výsledek, účinky a meze:** Truthy registrations_series → canvas study-recruitment-chart a bezpečný tojson script study-recruitment-data. Prázdná řada → empty_state(not_started,Timeline zatím nemá body), který sám nebarví platformu. Charts.js vytváří sloupcovou denní a čárovou kumulativní řadu; šablona nic nedopočítává.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-3d06d690316e6834"></a>
### `summary_fallback`

**ID:** `SYMBOL-3d06d690316e6834` · **Umístění:** `admin-dashboard/app/templates/study.html:35`

```jinja
unknown specific error; other states pending aggregate
```

Rozliší neznámý souhrn od společné náhradní větve ostatních stavů.

**Vstupy, výsledek, účinky a meze:** summary.state=unknown → Analýza studie je dočasně nedostupná s označením interního GET. Všechny jiné neúspěšné větve, včetně stale,suppressed,error a ok s falsy data, použijí not_instrumented/Pokročilá analýza čeká na read-only agregát. Text druhé větve proto nerozlišuje zastarání od chybějící implementace a jeho věta o živém přehledu kódů nezjišťuje úspěch zdroje pozvánek. Čísla ani graf se v těchto větvích nevykreslí.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-4b69253fdf877bbd"></a>
### `command_values`

**ID:** `SYMBOL-4b69253fdf877bbd` · **Umístění:** `admin-dashboard/app/templates/study.html:38`

```jinja
server_host or placeholder base and placeholder commands as string blocks
```

Připraví dva textové příklady přihlášení a vydání pozvánky.

**Vstupy, výsledek, účinky a meze:** Jinja set bloky skládají adresu ze `server_host` (viz Současný kód) a obsahují zástupný e-mail/heslo/TOKEN a příklad note/ttl_days30. Žádná hodnota z konkrétní relace se sem nevkládá a nic se nevykoná. Bez nastavené veřejné adresy serveru obsahují příkazy jen zástupnou adresu. Evidence HTML je jen v pracovní složce.

**Současný kód** (HEAD `b035f4456`; popsané chování je nasazené nejpozději od dohledu 1.17.15 z 6. 11. 2026, v 1.17.16 z 11. 11. 2026 přibylo jen vykání; bylo i v dohledu 1.17.17, nasazeném 12. 11. 2026 (`d240ba394`)): Základ adresy je `api_base`: `https://` + `server_host` z kontextu (`DASHBOARD_PUBLIC_SERVER_HOST`), bez nastavené hodnoty doslova `https://ADRESA-SERVERU-NENASTAVENA`. Oba příkazy volají `/api/v1/auth/login` a `/api/v1/auth/study/invite` pod tímto základem; doména konkrétní instalace už v šabloně není.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).

<a id="symbol-3f9203cd3e3cbf25"></a>
### `command_guide`

**ID:** `SYMBOL-3f9203cd3e3cbf25` · **Umístění:** `admin-dashboard/app/templates/study.html:47`

```jinja
details, forceescaped commands and copy targets
```

Zobrazí rozbalovací návod a tlačítka pro kopírování příkladů.

**Vstupy, výsledek, účinky a meze:** Details Jak vydat nový zvací kód je mimo stavové brány, takže zůstává i při výpadku zdrojů. Dva pre/code dostanou příklady přes forceescape; copy-command tlačítka odkazují data-copy-target na příslušné id. Dashboard.js kopíruje textContent a příkaz nikdy nespouští. Poznámka o jednorázovém zobrazení kódu popisuje samostatnou vydávací operaci mimo tuto stránku.

**Souvislosti:** [Výklad stránky](../../technika/dohled-studie.md), [webový handler](hlavni-web.md), [sdílená makra](spolecne-sablony.md), [uživatelský postup](../../dohled/studie.md).
