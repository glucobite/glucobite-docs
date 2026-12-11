# Reference stránky Pacienti

[Reference](../README.md) · [Návod](../../dohled/pacienti.md) · [Technický průchod](../../technika/dohled-pacienti-stranka.md)

Vlastník: vývoj dohledu. Celá patients.html:25 jednotek včetně 5 maker,116 původních Jinja kontrol. [Platnost](../../zmeny/vydani.md). Syntetické údaje bez skutečných pacientů a bez telefonního alarmového průchodu.

## Modul `admin-dashboard/app/templates/patients.html`

<a id="symbol-0f5431376677d18d"></a>
### `dur`

**ID:** `SYMBOL-0f5431376677d18d` · **Umístění:** `admin-dashboard/app/templates/patients.html:15`

```jinja
duration floor formatting
```

Převede známý počet sekund na krátkou délku.

**Vstupy, výsledek, účinky a meze:** None→pomlčka; pod 60 vypíše int sekundy, pod 3600 celé minuty přes floor dělení, jinak celé hodiny a zbývající celé minuty.60→1min,3599→59min,3600→1h0min,86400→24h0min; dny se nezavádějí. Žádná validace nezápornosti: -5→-5s. ChybějícíUndefined neníNone a porovnání může vyvolat UndefinedError. Makro neurčuje závažnost ani prahy.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-e2c872f97ff6e11f"></a>
### `age_text`

**ID:** `SYMBOL-e2c872f97ff6e11f` · **Umístění:** `admin-dashboard/app/templates/patients.html:31`

```jinja
age prefix or dash
```

Přidá předponu k stáří známého údaje.

**Vstupy, výsledek, účinky a meze:** None→pomlčka, jinak před plus dur(seconds). Nula je před 0s. Nepracuje s hodinami browseru a nezjišťuje aktuální stáří; používá sekundy připravené backendem. Nepoužívat jako příslib průběžného přepočtu bez obnovení.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-eab5a78d85ed97f5"></a>
### `until_text`

**ID:** `SYMBOL-eab5a78d85ed97f5` · **Umístění:** `admin-dashboard/app/templates/patients.html:42`

```jinja
future/past signed relative duration
```

Rozliší budoucí a minulý termín watchdogu.

**Vstupy, výsledek, účinky a meze:** None→pomlčka; záporná hodnota→před a dur její absolutní hodnoty; jinak za a dur. Nula patří do za 0s. Počty sekund dodá seconds_between z časů dat, nikoli nová komunikace s Androidem.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-bc44ec02df3bd4be"></a>
### `flag`

**ID:** `SYMBOL-bc44ec02df3bd4be` · **Umístění:** `admin-dashboard/app/templates/patients.html:57`

```jinja
unknown/true/falsy flags
```

Rozliší neznámý, pravdivý a nepravdivý příznak.

**Vstupy, výsledek, účinky a meze:** Undefined iNone mají patient-flag flag-unknown a zvolený unknown text. Ostatní se testují pravdivostí: True či neprázdný string false jsouflag-ok, False/0 jsouflag-bad. Makro není typový validátor. Používá patient-flag, nikoli status-badge; samo nevstupuje do browserového provozního pruhu. Texty se escapují.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-b5b41af146212347"></a>
### `patient_badge`

**ID:** `SYMBOL-b5b41af146212347` · **Umístění:** `admin-dashboard/app/templates/patients.html:64`

```jinja
patient state labels and global status class
```

Převede serverový stav pacienta na vlastní odznak.

**Vstupy, výsledek, účinky a meze:** Pět známých stavů: ok/Funguje, degraded/Vidět neřešit hned, critical/Alarmy NEFUNGUJÍ, unknown/Nevíme, not_started/Ještě nezačal. Neznámý stav se vypíše s otazníkem a výzvou ověřit kontrakt. Třída status-badge state-X je vstupem browserového pruhu. Text o nefungujících alarmech a o notifikaci je UI zkratka; render neověřuje skutečný zvuk ani doručení webhooku.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-764d48f51e2a6859"></a>
### `layout`

**ID:** `SYMBOL-764d48f51e2a6859` · **Umístění:** `admin-dashboard/app/templates/patients.html:1`

```jinja
base, imports and title
```

Zařadí stránku do společného dohledu a zpřístupní makra.

**Vstupy, výsledek, účinky a meze:** Dědí base, importuje společné nápovědy, metadata, časy a verze. Titulek Pacienti. Místní makra doplňují jiné stavové názvy než obecný zdroj. Šablona nemá editor účtu ani tlačítko zaslání zdravotního alarmu.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-d5b0c6c529e4fca9"></a>
### `scope_panel`

**ID:** `SYMBOL-d5b0c6c529e4fca9` · **Umístění:** `admin-dashboard/app/templates/patients.html:83`

```jinja
static operational scope and limits
```

Zobrazí statické vysvětlení hranic provozního dohledu.

**Vstupy, výsledek, účinky a meze:** Panel o serveru bez push cesty a alarmu na telefonu vzniká před stavovými branami, tedy i při chybě dat. Je to nápověda, nikoli runtime test dostupnosti notifikací nebo nová klinická revize. Historický odhad 3–5d pro novou infrastrukturu není změřená pracnost instalace. Absolutní tvrzení o síti či vyhodnocení alarmu je nutno číst s aktuálními zdrojovými cestami, které popisuje uživatelská příručka.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-0a4e6c0548a5b24e"></a>
### `source_setup`

**ID:** `SYMBOL-0a4e6c0548a5b24e` · **Umístění:** `admin-dashboard/app/templates/patients.html:119`

```jinja
patients state and latest APK from system
```

Připraví pacientskou obálku a nezávislý údaj o nejnovější APK.

**Vstupy, výsledek, účinky a meze:** Source=sources.patients, metadata a unavailable patří jí. Latest APK pochází z latest_app_version_from_system(sources.system); stale systémový stav s platnými daty bez error_code sám číslo nevymaže. Data=data or{}. Zdroj stavu pacienta a zdroj doporučené verze tedy mohou mít různou dostupnost.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-6dcb9d9e2d2bd1bf"></a>
### `main_gate`

**ID:** `SYMBOL-6dcb9d9e2d2bd1bf` · **Umístění:** `admin-dashboard/app/templates/patients.html:128`

```jinja
unknown/disabled/empty precedence
```

Rozhodne, zda lze vypsat pacientské řádky.

**Vstupy, výsledek, účinky a meze:** Přednost má source.state=unknown, potom pravdivé data.disabled, potom prázdné data.patients, jinak vykreslení. Unknown skryje i přiložený seznam a vysvětlí možné odmítnutí kontraktu. V ostatních stavech jako stale/suppressed/critical mohou data zůstat vidět; při suppressed může společnéunavailable současně ukázat potlačení. Samotná šablona není náhradou klientského bezpečnostního síta.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-a9980c2cf78251b9"></a>
### `summary_counts`

**ID:** `SYMBOL-a9980c2cf78251b9` · **Umístění:** `admin-dashboard/app/templates/patients.html:136`

```jinja
provided counts and excluded service accounts
```

Vypíše oznámené počty stavů a servisních účtů.

**Vstupy, výsledek, účinky a meze:** Counts or{}; každé get(key,0) má default 0 pouze pro chybějící klíč. ExplicitníNone se vypíše jakoNone. Počty se nespočítávají ze seznamu pacientů. Service_accounts_excluded se vysvětluje jen při pravdivé hodnotě. Názvy pravidel v textu nenahrazují čtení skutečné konfigurace.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-b6a7fcd3e7a26b87"></a>
### `summary_table`

**ID:** `SYMBOL-b6a7fcd3e7a26b87` · **Umístění:** `admin-dashboard/app/templates/patients.html:155`

```jinja
ordered rows and night window of first patient
```

Zobrazí pacientské řádky a časové okno.

**Vstupy, výsledek, účinky a meze:** Pořadí zachovává data.patients; text nejhorší nahoře není vlastní sort. Řádek obsahuje pseudonym, patient_badge, CGM stáří/nikdy, mezeru a pokrytí noci, hlášení telefonu, verzi, kompatibilitu a aktualizaci. None u nočních metrik je nevíme. Heartbeat supportedFalse→nikdy se neozval; supportedTrue s ageNone→nevíme. Text okna je dodaný nebo default; přesný start/end se vypíše pouze pro prvního pacienta, nemusí reprezentovat pásma ostatních.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-35c805cc37c2f2bc"></a>
### `patient_heading`

**ID:** `SYMBOL-35c805cc37c2f2bc` · **Umístění:** `admin-dashboard/app/templates/patients.html:204`

```jinja
patient label and badge
```

Otevře detail každého pseudonymního řádku.

**Vstupy, výsledek, účinky a meze:** Pro každý vstupní záznam zopakuje label a patient_badge. Nejde o dotaz na další účet ani drill-down získávající jiné osobní údaje. Pořadí je stejné jako tabulka. Label se escapuje, ale šablona sama nevaliduje tvar P-xxxxxx.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-13a8278c37df3ddc"></a>
### `reasons`

**ID:** `SYMBOL-13a8278c37df3ddc` · **Umístění:** `admin-dashboard/app/templates/patients.html:211`

```jinja
reason translations and explicit empty-state distinction
```

Vysvětlí dodané důvody a odliší absenci nálezů od nejistoty.

**Vstupy, výsledek, účinky a meze:** Truthy reasons se vypíší s technickým kódem a mapou českých vysvětlení; neznámý důvod se zopakuje bez překladu. Prázdné reasons a stavok→Žádný nález. U ostatních stavů se výslovně nepovažuje prázdný seznam za potvrzené zdraví. Šablona neodvozuje důvody z oprávnění a časů. Silná slova v mapě nejsou měřením zvuku alarmu.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-c0b41b731bb7bd36"></a>
### `cgm_card`

**ID:** `SYMBOL-c0b41b731bb7bd36` · **Umístění:** `admin-dashboard/app/templates/patients.html:253`

```jinja
server data age and heartbeat source priority
```

Ukáže čas serverového CGM a hlášenou rodinu zdroje.

**Vstupy, výsledek, účinky a meze:** Age_text používá p.cgm.age_seconds; last_at se případně předá local_time. Název preferuje truthy heartbeat.cgm_source, potom cgm.source, jinak pomlčka. Cgm_source_connected se ukáže jen pokud je atributdefined, pak flag včetněNone. Čerstvá serverová data neměří život telefonu, protože může pracovat serverový poller.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-322512afcfd346c3"></a>
### `heartbeat_card`

**ID:** `SYMBOL-322512afcfd346c3` · **Umístění:** `admin-dashboard/app/templates/patients.html:261`

```jinja
supported report versus no report
```

Rozliší chybějící hlášení od potvrzeného vypnutí.

**Vstupy, výsledek, účinky a meze:** Vypíše stáří a případný čas příjmu. Pokud supported není pravdivé, přizná, že monitoring nezná, i kdyby přiložené booleany bylyFalse. Jinak ukáže nezávislé flag pro monitoring_enabled a fgs_running. Chybějící/None příznaky nejsouVYPNUTO. Neurčuje samo stáří ani kritickou kategorii pacienta.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-83bf4469ca3b566b"></a>
### `night_card`

**ID:** `SYMBOL-83bf4469ca3b566b` · **Umístění:** `admin-dashboard/app/templates/patients.html:282`

```jinja
max gap and provided coverage
```

Převezme největší noční mezeru a pokrytí.

**Vstupy, výsledek, účinky a meze:** Night_max_gap_seconds neníNone→dur a pod ním coverage nebo otazník, počet měření. None→nevíme a text o nedodaném senzoru. Šablona nepočítá okno, mezery ani procenta. Text nápovědy o prokazatelně nevyhodnoceném alarmu není dostatečný důkaz skutečného chování telefonu; backend zde měří časy dostupné na serveru.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-d2b00bf00e4e4e51"></a>
### `watchdog_card`

**ID:** `SYMBOL-d2b00bf00e4e4e51` · **Umístění:** `admin-dashboard/app/templates/patients.html:295`

```jinja
supported/armed/enabled/unknown priority
```

Zobrazí hlášený termín pojistky nebo důvod nejistoty.

**Vstupy, výsledek, účinky a meze:** Priorita: nepodporovaný heartbeat→nevíme; truthy armed_for→until_text(seconds_between(armed_for,source.as_of)) a čas; jinak truthy monitoring_enabled→nenasazená; ostatní→nevíme. Armed_for může být minulý nebo vadný a přesto vybere nasazenou větev; vadný parsovatelný typový mix naive/aware vyvolá TypeError až při renderu. Poslední vystřelení/počet jsou převzaté, nikoli nově zjištěné.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-be4abcc7e2a9ef6f"></a>
### `permissions`

**ID:** `SYMBOL-be4abcc7e2a9ef6f` · **Umístění:** `admin-dashboard/app/templates/patients.html:323`

```jinja
six independent permission flags
```

Vypíše šest samostatných oprávnění a nastavení alarmu.

**Vstupy, výsledek, účinky a meze:** Truthy permissions→flag notifications, battery_unrestricted, exact_alarms, dnd_bypass_active, alarm_low_enabled, hc_permissions_granted. KaždéMissing/None máunknown; False má vlastní záporný popis. Falsy blok vede do nevíme. Health Connect je výslovně oddělen od CGM alarmu. Žádný flag samo nečte Android ani neposílá žádost o oprávnění.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-7d1586cc7b373e37"></a>
### `source_gate`

**ID:** `SYMBOL-7d1586cc7b373e37` · **Umístění:** `admin-dashboard/app/templates/patients.html:363`

```jinja
missing block, consent gate and empty source list
```

Omezí zobrazení očekávaných zdrojů podle přítomnosti dat a souhlasu.

**Vstupy, výsledek, účinky a meze:** Missing/None p.sources→starší backend nebo nedodaný blok. Consent jiný nežgranted→missing má Bez souhlasu, ostatní hodnoty Souhlas se nepodařilo zjistit; položky se skryjí. Granted a prázdné items→sonda selhala/nevíme. Nevyvozuje udělení souhlasu z připojeného zařízení ani nově nečte historii souhlasů.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-cebafe2489f55688"></a>
### `source_items`

**ID:** `SYMBOL-cebafe2489f55688` · **Umístění:** `admin-dashboard/app/templates/patients.html:374`

```jinja
expected sources, state, age, anchor, reasons and notes
```

Ukáže očekávané zdroje a metadata jejich čerstvosti.

**Vstupy, výsledek, účinky a meze:** Items se iterují, not_expected se zde přeskočí. Stav, název a kotva používají mapy zpolicy s fallbackem na kód. Age neníNone→stáří, případný last_data_at a kotva; bez stáří se kotva nevypíše. No_data, stale_metrics, unknown s expectedNone a note mají doplňující text. Detection zůstává viditelné. Source-flag nenístatus-badge, tedy sám nebarví platformu; šablona nic neklasifikuje podle vlastního prahu.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-d004c3e33574bc3b"></a>
### `source_not_expected`

**ID:** `SYMBOL-d004c3e33574bc3b` · **Umístění:** `admin-dashboard/app/templates/patients.html:390`

```jinja
compact excluded list and other CGM notes
```

Zestruční seznam zdrojů, které se u člověka nečekají.

**Vstupy, výsledek, účinky a meze:** Při truthy not_expected nejprve sestaví mapu poznámek z items not_expected+other_cgm+note. Potom vypíše seznam klíčůnot_expected s překladem a těmito poznámkami. Oba seznamy sama nekontroluje proti sobě; zdroj skrytý v items a neuvedený vnot_expected by se nevysvětlil. Není to porucha, pouze dodané očekávání.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-ee5eb2f17abc0feb"></a>
### `app_versions`

**ID:** `SYMBOL-ee5eb2f17abc0feb` · **Umístění:** `admin-dashboard/app/templates/patients.html:412`

```jinja
compatibility versus update verdict
```

Oddělí kompatibilitu nainstalované verze od dostupnosti novější APK.

**Vstupy, výsledek, účinky a meze:** Version_line pro p.app.version používá app_version_verdict. Druhý řádek ukazuje latest_apk z nezávislé system odpovědi, ale aktualizační verdikt porovnává hlášenou verzi telefonu s latest. Hodnoty a poznámky se čtou z původního versions.py. Tato stránka nic neinstaluje a čas přijetí hlášení může být starší než skutečná změna telefonu.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-2a43a726cdd66282"></a>
### `widget_version`

**ID:** `SYMBOL-2a43a726cdd66282` · **Umístění:** `admin-dashboard/app/templates/patients.html:436`

```jinja
only boolean false hides widget
```

Podmíněně ukáže verzi widgetu a její stáří.

**Vstupy, výsledek, účinky a meze:** Widget se skryje pouze pokud has_garmin is sameas false, tedy skutečný booleanFalse. None, chybějící údaj a dokonce syntetická 0 jej neskryjí. Jinak používá widget_version_verdict(version,reported_at) a společnéversion_line. Chybějící čas a starý čas mají odlišné chování popsané v referenci verzí; render nedokládá připojení hodinek.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-03e0dbc125e0b3b6"></a>
### `os_last_error`

**ID:** `SYMBOL-03e0dbc125e0b3b6` · **Umístění:** `admin-dashboard/app/templates/patients.html:444`

```jinja
OS, error time and consecutive failures
```

Doplní systém telefonu a poslední hlášenou chybu.

**Vstupy, výsledek, účinky a meze:** Truthy app.os se vypíše s případným os_sdk, jinak systém neznámý. Truthy last_error_code doplní kód a local_time(last_error_at); truthy consecutive_failures přidá počet. Nula se nevypíše. Vše jsou přijaté údaje, nikoli vlastní diagnostika prohlížeče. Textové hodnoty se escapují.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).

<a id="symbol-928d86a7bddd87dd"></a>
### `privacy_footer`

**ID:** `SYMBOL-928d86a7bddd87dd` · **Umístění:** `admin-dashboard/app/templates/patients.html:452`

```jinja
static scope and pseudonym claim
```

Připomene zamýšlený rozsah provozního řezu.

**Vstupy, výsledek, účinky a meze:** Footer je uvnitř větve se seznamem pacientů. Statický text říká časy, počty, přepínače a stabilní pseudonym místo identifikátorů; zobrazení tohoto textu nedokládá provedení anonymizace. Pseudonym není právně potvrzená anonymita a ani provozní metadata nelze považovat za veřejná bez dalšího posouzení. Skutečné obsahové síto provádí API klient se zdokumentovanými mezemi.

**Souvislosti:** [Technický průchod](../../technika/dohled-pacienti-stranka.md), [návod a prahy](../../dohled/pacienti.md), [společné šablony](spolecne-sablony.md), [přenos a validace](../../technika/dohled-api-klient.md), [verze](../../technika/dohled-verze.md).
