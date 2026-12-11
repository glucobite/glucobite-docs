# Reference spánkových a Body Battery reportových funkcí

[Reference](../README.md) · [Modulový kontext a výpočtové karty](../../technika/report-spanek-bb.md) · [Priorita zdrojů](../../technika/priorita-wearables.md)

Jedenáct jednotlivých definic: kompatibilní obaly registru a resolveru, místní ranní okno, dva různé korelační postupy, fáze a jejich dva pomocníci, Body Battery před epizodami a hodinový průběh. Původní centrální služba a knihovní závislosti zůstávají dřívějšími kartami.

## Modul `backend/routers/export_report.py`

<a id="symbol-bcc833fe0bb3b0b8"></a>
### `_wearable_source_registry`

**ID:** `SYMBOL-bcc833fe0bb3b0b8` · **Umístění:** `backend/routers/export_report.py:3453`

```python
_wearable_source_registry() -> dict
```

Převede centrální registr priorit wearable metrik do staršího slovníkového rozhraní. Udržuje kompatibilitu starších čtenářů bez druhého rozhodovacího registru.

**Vstupy, výsledek, účinky a meze:** Nemá argumenty. Volá _wear_prio.metric_registry a vrací nové dict/list kontejnery metrika→[(source,model,column)]; objekty modelu a názvy sloupců pouze předává, nekopíruje jejich stav. Neurčuje pořadí mimo službu, neprovádí query, cache ani zápis. Chyby služby se šíří. V nové reprodukci se ověřil přesný převod nad původním výrazem pouze spánkové větve registru; úplný centrální registr je dřívější samostatná reference.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-e71c6bdbf21d4a24"></a>
### `resolved_daily`

**ID:** `SYMBOL-e71c6bdbf21d4a24` · **Umístění:** `backend/routers/export_report.py:3464`

```python
resolved_daily(user_id: int, db, metric: str, from_date, to_date, priority=None, user_prefs=None) -> dict
```

Zachová staré reportové rozhraní pro výběr jedné denní wearable hodnoty. Vlastní prioritu deleguje centrální službě.

**Vstupy, výsledek, účinky a meze:** Async vstupy user_id,db,metric,from_date,to_date a volitelné priority/user_prefs předá službě ve správném pořadí db,user_id,metric,data a jako pojmenované volby. Výstup resolve_daily převede původním to_legacy_dict na {date:{value,source}}; nezachovává objekt ResolvedPoint ani nepřidává source_label. Nula zůstává nulou. Pořadí, inkluzivní data, filtry a chyby vlastní služba; tento obal je nechytá, nic necommituje a nemá vlastní cache. Sada zkoušela obal s výslovnou RAM odpovědí scalar resolveru, nikoli nové vykonání celé scalar služby. Používají jej Fable korelace a další reportové metriky.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-d5299271308e4f51"></a>
### `_resolved_sleep_by_date`

**ID:** `SYMBOL-d5299271308e4f51` · **Umístění:** `backend/routers/export_report.py:3484`

```python
_resolved_sleep_by_date(user_id: int, db, from_date, to_date, user_prefs=None) -> dict
```

Předá požadavek na jednu noc jednomu z prioritních zdrojů a vrátí délku i fáze od stejného vítěze. Spojuje spánkové reportové producenty s centrální službou.

**Vstupy, výsledek, účinky a meze:** Async argumenty user_id,db,from_date,to_date,user_prefs předá _wear_prio.resolve_daily_sleep(db,user_id,from_date,to_date,user_prefs=...). Vrací {date:{duration,deep,rem,light,source}}, časové složky v sekundách. Klíč je datum probuzení. Pořadí a fallback vlastní služba; preferovaný zdroj může ustoupit při chybějící či nekladné délce, ale jednotlivé chybějící fáze se nedoplní z jiného zdroje. Obal nic neukládá a výjimky nechytá. Korelace délky a přehled fází předávají volbu zdroje; korelace hlubokého spánku s ranním vzestupem ji nyní nepředává.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-51ce928a72ca5e6d"></a>
### `_sleep_morning_window`

**ID:** `SYMBOL-51ce928a72ca5e6d` · **Umístění:** `backend/routers/export_report.py:3506`

```python
_sleep_morning_window(wake_date) -> tuple
```

Vytvoří lokální ranní hranice 06:00 a 10:00 pro datum probuzení. Zachovává starší časové rozhraní a využívá zónu kontextu reportu.

**Vstupy, výsledek, účinky a meze:** Vstup wake_date je kalendářní datum. Výstup je dvojice aware datetime od 06:00 do 10:00 v _report_tz(), nikoli pevné UTC hodiny. V Praze odpovídá létu04:00–08:00UTC a zimě 05:00–09:00UTC; jiná zóna změní převod. Helper neprovádí query ani sám neurčuje otevřenost hranic, nemění datum či kontext a typové chyby se šíří. Aktuální calc_sleep_cgm_corr nepoužívá tuto funkci kN query, ale stejné hodiny vytváří v jediném agregovaném SQL.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-3637d8030124d2a9"></a>
### `calc_sleep_cgm_corr`

**ID:** `SYMBOL-3637d8030124d2a9` · **Umístění:** `backend/routers/export_report.py:3518`

```python
calc_sleep_cgm_corr(user_id: int, db, since: datetime, today_date, user_prefs=None) -> dict
```

Spáruje délku spánku s průměrnou glykémií téhož rána podle data probuzení. Vydá starší datový Pearsonův souhrn pro reportový panel.

**Vstupy, výsledek, účinky a meze:** Async přijímá účet/session,since datetime,today_date a volbu zdroje. Resolveru předává to_local(since).date() až today_date včetně; počet nocí musí být alespoň 5, jinak neprovede CGM query. Pořadí vybraných nocí je podle data. Jedna SQL query vybere účet, pouze vybraná data probuzení a lokální čas 06:00≤t≤10:00 v reportové zóně; používá *CGM_SENSOR_ONLY. Jde o SQL bodový avg, nikoli R5 časově vážený průměr, bez vlastní brány pokrytí rána. Datum se neposouvá o další den. Ráno bez průměru vynechá; musí zbýt alespoň 5 párů. Délku převede ze sekund na hodiny a ZAOKROUHLÍ na 1 desetinné místo, glykémii v mmol/L na 2; teprve pak vypočte Pearsonovo r a zaokrouhlí na 3. Nulový rozptyl vrací r0 a availableTrue, rozdíl proti modernímu Fisher helperu, který vrací neznámé r. Vrátí available,r,n,nights_with_data,avg_sleep,pairs a historickou interpretation podle ostrých±0,3; běžný HTML panel následně sestavuje intervalový výklad přes vlastní helper, takže datový text není jedinou současnou interpretací. Nedostatek počátečních nocí vrací nights_with_data, nedostatek párů tento klíč ani n nepřidá. Chyby query/resolveru/typů se šíří; funkce nemá commit/cache. Docstring next-morning a poznámka Oura→Garmin→HC nejsou oprávněním ignorovat současné datum probuzení a předanou preferenci.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-96d44ebc4d7763c1"></a>
### `calc_sleep_phases`

**ID:** `SYMBOL-96d44ebc4d7763c1` · **Umístění:** `backend/routers/export_report.py:3601`

```python
calc_sleep_phases(user_id: int, db, since: datetime, today_date, user_prefs=None) -> dict
```

Shrne zastoupení fází spánku a seznam zdrojů použitých nocí. Je samostatným producentem reportového přehledu, ne hodnocením normálnosti spánku.

**Vstupy, výsledek, účinky a meze:** Async účet/session,since/today_date a user_prefs předá společnému spánkovému resolveru. Získá sekundové délky a fáze stejného vítěze, seřadí podle data. Za noc s fázemi považuje výhradně deep is notNone, nikoli libovolnou známou fázi; známé deep 0 zahrne, jen REM/light bezdeep vynechá. Při nule fázových nocí vrátí has_enough_dataFalse,počty,reason,sources a source_labels, bez průměrů. Jinak u kladné délky vezme jednotlivé fáze přes or0: chybějící REM/light se tak převedou na 0sekund, přestože je resolver ponechal neznámé. Každé noční procento zaokrouhlí na 1desetinu a hodiny délky také na 1desetinu, potom _avg spočte prostý průměr nočních podílů a délek s dalším zaokrouhlením na 1; není to podíl součtu fází a součtu délek. Dostatek je nights_with_phases≥3, nikoli podmínka pro vytvoření všech průměrů. sources jsou seřazené unikátní zdroje fázových nocí; při žádných fázových nocích zdroje všech nocí. SOURCE_LABELS dává popisky s fallbackem naID. Neomezuje procenta na 0–100 ani nenormalizuje jejich součet. Resolver běžně vylučuje nekladné délky. Žádná DB mutace/cache/commit, chyby se šíří. Výstup avg_rem_pct0 tak sám neprokazuje skutečně naměřených 0REM, FIND658.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-716e492e4a5db702"></a>
### `calc_sleep_phases._pct`

**ID:** `SYMBOL-716e492e4a5db702` · **Umístění:** `backend/routers/export_report.py:3633`

```python
_pct(part, total)
```

Převede délku jedné fáze na zaokrouhlené procento délky noci. Je vnitřním čistým pomocníkem přehledu fází.

**Vstupy, výsledek, účinky a meze:** Vstupy part a total mají stejnou jednotku sekund. Při pravdivém kladném total vrátí round(part/total×100,1), jinakNone. Nula part dává 0. Není zde clamp ani validace part; rodič před voláním převádí chybějící fáze na 0 a volá jej pouze pro kladnou délku. Přímá obranná větev pro total 0/None byla zkoušená zvlášť původním AST; neznamená dosaženou nekladnou noc ze skutečného resolveru. Bez uložení či vedlejších účinků.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-da69c6e419bd0641"></a>
### `calc_sleep_phases._avg`

**ID:** `SYMBOL-da69c6e419bd0641` · **Umístění:** `backend/routers/export_report.py:3660`

```python
_avg(lst)
```

Spočítá zaokrouhlený průměr známých nočních podílů nebo délek. Používá jej jeden běh přehledu fází pro čtyři řady.

**Vstupy, výsledek, účinky a meze:** Vstup je seznam hodnot; vynechá pouzeNone, zachová známé 0. Vrátí round(sum/počet,1), bez známých hodnotNone. Jednotka se dědí ze seznamu: procenta pro fáze nebo hodiny pro délku. Žádné vlastní váhy, doplnění nocí, validace rozsahů, DB či změna vstupního seznamu. Případná typová chyba se šíří do rodiče.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-8431eb21e481f6cd"></a>
### `_compute_dawn_sleep_correlation`

**ID:** `SYMBOL-8431eb21e481f6cd` · **Umístění:** `backend/routers/export_report.py:3684`

```python
_compute_dawn_sleep_correlation(user_id: int, db, cgm_rows: list, since: datetime, today_date, vzestup_po_dnech: dict | None=None) -> dict
```

Spáruje procento hlubokého spánku s již spočteným ranním vzestupem stejného dne. Vydává průzkumnou korelaci s intervalem nejistoty, bez nového vyhodnocení surových CGM.

**Vstupy, výsledek, účinky a meze:** Async přijímá user_id,db,cgm_rows,since,today_date a volitelnou mapu vzestup_po_dnech. cgm_rows je nepoužitý kompatibilní parametr; přímý vstup prázdné mapy nevyvolá alternativní výpočet. Resolver načte podle lokálního prvního data až today_date, ale helper nemá user_prefs a volá _resolved_sleep_by_date bez nich: použije výchozí prioritu i vedle přehledů respektujících volbu. Zahrne deep is notNone, data páruje se str(k) mapy vzestupů; skutečný nulový vzestup je platný. Kladná délka noci je nutná. Procento deep bere bez předchozího zaokrouhlení. Při méně než 5 párech vrátí has_enough_dataFalse,n_pairs,rNone,průměr známých vzestupů na 2 desetiny neboNone a důvod. Při dostatku použije původní korelace_s_nejistotou(min_n=5),vrátí r,ci_low,ci_high,sila,n_pairs,avg_dawn_rise a překlad síly. Nulový rozptyl ponechá rNone a dostatekFalse i při 5 nocích. Nemá vlastní jiste/provenienci zdroje v návratu. Fáze a vzestup mohou mít jiné zdroje; funkce sama nečte prefs, neposkytuje kauzalitu ani terapeutický závěr. Chyby nechytá,nic nezapisuje. Původní resolver nad syntetickými Oura/HC nocemi doložil opačné znaménko kvůli nepředané preferenci, FIND657; není nový skutečný report či klinické zjištění.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-83abda02c30214f8"></a>
### `calculate_bb_hypo_correlation`

**ID:** `SYMBOL-83abda02c30214f8` · **Umístění:** `backend/routers/export_report.py:3752`

```python
calculate_bb_hypo_correlation(user_id: int, db, since: datetime, hypo_events: list) -> dict
```

Vypíše průměrnou Garmin Body Battery dvě hodiny před začátkem jednotlivých hypo epizod a podíl spárovaných epizod s průměrem pod 40. Přes název nepočítá Pearsonovu korelaci ani predikční model.

**Vstupy, výsledek, účinky a meze:** Async účet/session,since a seznam událostí. since se ve funkci nepoužije; query okno určuje start každé události: [start−2h,start). Pro každou epizodu provede samostatný SQL avg nenulových BB řádků účtu. 0 BB je známá hodnota, None průměr epizodu vynechá. Do položky dává hypo_time ze substringu původního start 11:16 bez převodu do zóny, dodané nadir v mmol/L,bb_before zaokrouhlené na 1 a low_bb z NEZAOKROUHLENÉHO průměru<40. Proto se 39,99zobrazí40,0,alelowTrue. Podíl round(100×početlow/početepizodseznámýmBB,1) není podíl ze všech hypo,nezávislých dnů ani času. Bez hypo vrátí availableFalse/data_gapFalse,bez query; při existujících hypo bezBB availableFalse/data_gapTrue. Dostupný návrat tyto reason/data_gap klíče nepřidává. Události neřadí,nededuplikuje,nemutuje; chybné ISO,missingstart/nadir či DBchyba se šíří. Nevydává interval nejistoty,nevaliduje škáluBB a nepředstavuje důkaz, že nízkáBB způsobila nebo předpovídá hypo. Hlavní renderer připravujeJSONpoložek,ale jejich hypo značky na BBgraf v současné JS konfiguraci nepředává; známý staršíFIND648 zůstává oddělený.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

<a id="symbol-65b889f81f533e9e"></a>
### `get_bb_timeline`

**ID:** `SYMBOL-65b889f81f533e9e` · **Umístění:** `backend/routers/export_report.py:3792`

```python
get_bb_timeline(user_id: int, db, since: datetime, period_to: datetime) -> list
```

Vrátí hodinový průběh Garmin Body Battery pro reportový graf. Zveřejňuje agregovaný podklad, nikoli označení hypo epizod.

**Vstupy, výsledek, účinky a meze:** Async user_id,db,since,period_to filtrují účet, nenulový sloupecBB a timestamp≥since, timestamp≤period_to; pravý okraj je zde včetně, na rozdíl od většiny reportového půlotevřeného okna. SQL date_trunc(hour,timestamp)seskupí a seřadí hodiny a SQL avg počítá bodový průměr. Funkce nepřevádí čas do zóny reportu před agregací; interpretace SQL timestamptz/date_trunc závisí na databázovém časovém kontextu. Vrací list {ts:row.hour.isoformat(),bb:round(float(avg_bb),1)}, známé 0 zachová, bez řádků[]. Nemá vlastní početní/pokryvovou bránu,příznak dostupnosti ani zdrojovou alternativu mimo Garmin. Query/typové chyby se šíří; žádný zápis,commit či cache. V této sadě query pouze sestavená/kompilovaná; chování PostgreSQLserverové zóny se nevykonávalo.

**Souvislosti:** [Datový průchod a čtyři výpočtové karty](../../technika/report-spanek-bb.md), [ranní vzestup](../../technika/report-oura-a-rano.md), [korelační pravidla](../../medicina/report-souvislosti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-spanek-bb-20261023).

