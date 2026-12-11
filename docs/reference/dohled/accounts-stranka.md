# Reference stránky Účty a souhlasy

[Reference](../README.md) · [Návod](../../dohled/ucty-a-souhlasy.md) · [Technický průchod](../../technika/dohled-ucty-souhlasy.md)

Vlastník: vývoj dohledu. Celá accounts_consents.html,16 jednotek a94 původních Jinja kontrol. [Platnost](../../zmeny/vydani.md). Bez skutečných souhlasů, browserového nebo právního posouzení.

## Modul `admin-dashboard/app/templates/accounts_consents.html`

<a id="symbol-b45d1d0f9aa384f5"></a>
### `layout`

**ID:** `SYMBOL-b45d1d0f9aa384f5` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:1`

```jinja
base/title and cohort heading
```

Zařadí souhrn účtů a souhlasů do společné navigace dohledu.

**Vstupy, výsledek, účinky a meze:** GET /accounts-consents předává accounts,accounts_history,accounts_comparison a history_window. Šablona dědí base, importuje společná stavová/číselná makra a nastaví title Účty a souhlasy. Nadpis Pouze kohortní počty vymezuje zobrazení bez detailu konkrétní osoby; malá skupina ale sama o sobě nezaručuje anonymitu. Neobsahuje editor, udělení souhlasu, zastavení úlohy ani publikaci textu.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-14097b8a0d09e07f"></a>
### `source_aliases`

**ID:** `SYMBOL-14097b8a0d09e07f` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:4`

```jinja
source metadata, data/reason fallback and labels
```

Zobrazí stav souhrnné odpovědi a připraví její data, důvod a názvy čítačů.

**Vstupy, výsledek, účinky a meze:** source_state(sources.accounts); data=data or{},reason=sources.accounts.reason or data.reason. Pravdivý vnější důvod má přednost před vnitřním, i kdyby byly rozdílné. Pevná mapa názvů total/active/inactive/admin slouží pouze popiskům. Hlavní metadata se vztahují k accounts, nikoli automaticky ke dvěma dalším historickým zdrojům.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-457804b3288f31b0"></a>
### `suppressed_counts`

**ID:** `SYMBOL-457804b3288f31b0` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:12`

```jinja
suppression or cohort reason; keep account counts
```

Skryje souhlasový rozpis při potlačení a ponechá dostupné počty účtů.

**Vstupy, výsledek, účinky a meze:** Větev pro accounts.state=suppressed nebo zvolený reason=cohort_below_k. Vykreslí Backend souhlasy nevydal se suppressed; při pravdivém data.accounts přesto iteruje jeho items do karet. Nevyplňuje potlačené počty souhlasů nulou. Pozdější panely katalogu/sběru/obnovy jsou mimo tuto větev a vyhodnocují se samostatně. Historický text o vypnutí prahu není zjištění konfigurace nové instalace.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-611515e3acc74530"></a>
### `accounts_consents`

**ID:** `SYMBOL-611515e3acc74530` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:15`

```jinja
normal cards and per-purpose counts
```

Vypíše účtové čítače a počty udělených/odvolaných souhlasů po účelech.

**Vstupy, výsledek, účinky a meze:** Mimo potlačenou větev zavolá unavailable; při pravdivých data iteruje accounts.items, známé klíče přeloží, jiné mají obecný Počet účtů a vlastní technický klíč. Consents seznam se nepřepočítává; každý účel vypíše granted/revoked, explicitní None pomlčku. Prázdný seznam→Žádné agregované souhlasy. Truthy anonymization.single_subject přidá upozornění na jeden aktivní účet. State=ok se tu samostatně nevyžaduje; stale/unknown/conflict s daty mohou zůstat čitelné.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-145af3f9a1cdc56e"></a>
### `catalog_unknown`

**ID:** `SYMBOL-145af3f9a1cdc56e` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:42`

```jinja
consent_texty missing/null uplny
```

Přizná, že úplnost znění nelze potvrdit bez kontrolního výsledku.

**Vstupy, výsledek, účinky a meze:** ct=data.get(consent_texty) při pravdivých data, jinakNone. Falsy ct nebo ct.get(uplny) is none → unknown/Stav znění souhlasů neznáme. Nečte consent_texts.json a sama nekontroluje délku či právní vhodnost textu. Používá default Jinja Undefined z aktuálního main; komentář šablony o StrictUndefined aktuální nastavení nepopisuje.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-117acd88d74ccf35"></a>
### `catalog_complete`

**ID:** `SYMBOL-117acd88d74ccf35` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:46`

```jinja
truthy completeness
```

Zobrazí kladné sdělení pro pravdivý příznak úplnosti katalogu.

**Vstupy, výsledek, účinky a meze:** Po předchozí bráně se testuje pravdivost ct.get(uplny), nikoli identita booleanTrue. Kladná větev vykreslí ok/Každý účel má znění. Syntetický text false je také pravdivý a projde; normální backend dodává boolean, test ukazuje hranici šablony. Sdělení potvrzuje převzatý technický příznak, nikoli nezávislé právní posouzení nebo to, co konkrétní člověk přečetl.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-8ab9e8df5a895a78"></a>
### `catalog_incomplete`

**ID:** `SYMBOL-8ab9e8df5a895a78` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:48`

```jinja
conflict and missing-purpose reasons
```

Ukáže nepoužitelné účely a jejich serverové důvody.

**Vstupy, výsledek, účinky a meze:** Zbývající falsy uplny → conflict/Účel bez znění souhlasu. Iteruje bez_textu or[] s purpose a duvod; při truthy s_textem přidá jeho délku. Důvody chybi_uplne,telo_prazdne,telo_prilis_kratke,zastupny_text,katalog_necitelny se vysvětlují v nápovědě. Text zmiňuje správní nápravu, ale stránka nevydá seed příkaz ani sama katalog neopravuje.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-36b5bff54346da9b"></a>
### `collection_status`

**ID:** `SYMBOL-36b5bff54346da9b` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:74`

```jinja
unknown/incomplete/zero/critical decision
```

Rozliší neznámý, neúplný, nulový a kladný výsledek kontroly sběru bez dokladu.

**Vstupy, výsledek, účinky a meze:** sbs=data.get(sber_bez_souhlasu) neboNone. Falsy sbs nebo countNone→unknown. Count==0 a nevime!=0 včetněNone→Ověření souhlasů není úplné. Zbývající count==0→ok. Jinakcritical/Sbíráme data bez dokladu o souhlasu. Neověřuje typ/nezápornost: syntetickéFalse se rovná 0, záporný počet spadne do critical. Stav vzniká z dodaného agregátu, ne z měření nového vzorku, a šablona neodesílá aktivní hlášení.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-5dff23d21c96177d"></a>
### `collection_counts`

**ID:** `SYMBOL-5dff23d21c96177d` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:86`

```jinja
four counts and per-row states
```

Doplní čtyři oddělené počty a jejich konkrétní stavové odznaky.

**Vstupy, výsledek, účinky a meze:** Jen při truthy sbs: sbira_bez_souhlasu,odvolano,chybi,nevime; None→nevíme. První tři kladné hodnoty dostanoucritical; hlavní countNoneunknown. Neznámé účty majíunknown při kladném neboNone. Dílčí odvolano/chybi=None nemají samy unknown state, ačkoli text nevíme zůstane. Nerepočítává vztahy mezi čítači ani neověřuje aktivitu integrace. Přesná definice agregátu a skutečné chování úloh jsou v samostatných návaznostech.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-4fd64eaa8af2a873"></a>
### `reconsent_missing`

**ID:** `SYMBOL-4fd64eaa8af2a873` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:108`

```jinja
missing reconsent fallback
```

Přizná nedostupný stav obnovy souhlasu namísto nuly čekajících.

**Vstupy, výsledek, účinky a meze:** rc=data.get(reconsent) při pravdivých data. Falsy rc→unknown/Stav obnovení souhlasu neznáme, jinak panel pěti řádků. Je oddělený od kontroly vůbec chybějícího či odvolaného souhlasu. Nevytváří výzvu konkrétnímu člověku.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-a4876d386de85117"></a>
### `reconsent_deadline`

**ID:** `SYMBOL-a4876d386de85117` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:114`

```jinja
deadline or unspecified
```

Ukáže oznámenou délku lhůty nebo stav nestanovené lhůty.

**Vstupy, výsledek, účinky a meze:** rc.get(lhuta_dnu) neníNone → text N dní bez dalšího stavového odznaku; None → nestanovená aunknown. Šablona nestanoví vlastní default a nepočítá překročení. Aktuální výchozí 10 dní vyplývá z konfigurace backendu, nikoli ze staršího komentáře o neurčené lhůtě. Nápověda o právním základu není novým právním ověřením.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-bc480b345369d7de"></a>
### `reconsent_stop`

**ID:** `SYMBOL-bc480b345369d7de` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:122`

```jinja
reported stop switch and warn state
```

Zobrazí dodaný přepínač zastavování vybraných účelů po lhůtě.

**Vstupy, výsledek, účinky a meze:** None → nevíme/starší backend aunknown. Jiná falsy hodnota → NE, lhůta se jen měří; truthy → ANO a state=warn. Warn aktuální status_badge nepřekládá, CSS nemá příslušný selektor a browser policy jej nezahrnuje mezi warningStates. Výsledkem je ?warn, který sám neobarví souhrnný pruh. Není to doklad skutečně zastavené úlohy ani údaj, že produkční přepínač je zapnutý.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-4cb505dd2d92453a"></a>
### `reconsent_counts`

**ID:** `SYMBOL-4cb505dd2d92453a` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:129`

```jinja
waiting/overdue/oldest and critical gate
```

Vypíše čekající účty, překročení lhůty a nejstarší stáří z backendu.

**Vstupy, výsledek, účinky a meze:** ceka přímá hodnota, None→unknown; po_lhute>0→critical, None→nelze určit aunknown, nula bez kritického odznaku; nejdele_ceka_dnuNone pomlčka, jinak N dní. Podmínky skutečného překročení, výběr aktivních účtů a deduplikaci provádí backend. Šablona nepočítá rozdíl času ani nehledá historické udělení.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-266ba625677ecb43"></a>
### `history`

**ID:** `SYMBOL-266ba625677ecb43` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:135`

```jinja
independent history source and empty branches
```

Rozhodne o grafu účtů podle samostatné historické odpovědi.

**Vstupy, výsledek, účinky a meze:** Vždy vytvoří panel s odkazy 7/30/90d. History suppressed nebo truthy data.reason=cohort_below_k → potlačená hláška; jinak ok+data+series→canvas a tojson. Unknown nebo explicitní dataNone→Historii účtů se nepodařilo načíst. Všeostatní včetně stale s řadou→Zatím málo historických dat/not_instrumented. Poslední text nerozlišuje počet bodů od stáří. Graf konstruuje charts.js, aktuální counts ani souhlasové panely se touto větví nemění.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-439986859d0403f2"></a>
### `comparison`

**ID:** `SYMBOL-439986859d0403f2` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:140`

```jinja
comparison JSON strict ok gate
```

Předá oddělenou srovnávací řadu browserovému výpočtu trendu.

**Vstupy, výsledek, účinky a meze:** accounts_comparison musí mít state=ok a truthy data.series; potom vloží accounts-comparison-data přes tojson. Chyba,stale,suppressed nebo prázdno JSON nevytvoří, aniž to samo zruší panel trendu. History acomparison jsou oddělené zdroje a mohou mít rozdílnou dostupnost.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).

<a id="symbol-a3ce33a7aeb35f08"></a>
### `trend`

**ID:** `SYMBOL-a3ce33a7aeb35f08` · **Umístění:** `admin-dashboard/app/templates/accounts_consents.html:141`

```jinja
one account total delta with7/30/0 days
```

Připraví místo pro změnu celkového počtu účtů mezi dvěma obdobími.

**Vstupy, výsledek, účinky a meze:** Panel vzniká vždy. data-delta-days je 30 pro 30d,7 pro 7d,jinak 0 včetně 90d. Jediný delta-item má sourceaccounts,keytotal,betterhigher a výchozí nedostatek předchozího okna. Dashboard.js použije poslední konečnou hodnotu v každém okně, ne denní průměr; pro 0 výpočet přeskočí. Šablona trend sama nepočítá a nevydává jeho barvu za kvalitativní hodnocení studie.

**Souvislosti:** [Vykreslení účtů a souhlasů](../../technika/dohled-ucty-souhlasy.md), [praktický výklad](../../dohled/ucty-a-souhlasy.md), [společné šablony](spolecne-sablony.md), [trend](browser.md), [serverový hlídač](hlidac.md).
