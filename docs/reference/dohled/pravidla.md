# Reference společných pravidel dohledu

[Reference](../README.md) · [Výklad pravidel](../../technika/dohled-pravidla.md) · [Systém](../../dohled/system.md)

Vlastník: vývoj a provoz dohledu. Platnost podle [vydání](../../zmeny/vydani.md). Původní souborová evidence pokrývala 19 vlastních symbolů a 102 izolovaných kontrol. Nové karty mapy a helperu serverových událostí mají vlastní aktuální statický přezkum; původní kontroly nejsou novým během této změny. Pravidla zde rozdělují a formátují podklady; nedokládají skutečný tok dat, doručení ani klinickou bezpečnost.

## Datovaný kontext změněných globálních hodnot (5. 11. 2026)

**Datovaná změna globálních hodnot 5. 11. 2026:** Tato aktualizace pokrývá pouze pět níže uvedených zdrojových definic. Devatenáct starších těl má přesnou byteovou shodu s přijatým podkladem, ale jejich globální vstupy se mohly změnit. Dvě dříve přijaté eventové role se neobnovují. Staré vykonané kontroly ani celý katalog nebyly nově spuštěny nebo znovu přezkoumány.

`CRITICAL_STATES` přidává `misconfigured`; `CGM_INGEST_SOURCES` a obě mapy zdrojových názvů rozpoznají také klíč `syai`. U `PATIENT_SOURCE_STATE_LABELS["not_expected"]` se mění pouze třetí chráněný řetězec; jeho znění není přejato. Funkce `ingest_source_text`, `classify_ingest`, `patient_source_text` a `browser_policy` mají stejná těla, ale čtou tyto změněné hodnoty. Nepřímý caller kontext se tím neuzavírá.

[Katalog pěti změněných definic](../../instalace/pravidla-dohledu.md#policy-globaly-20261105) uvádí přesnou novou hranici. Pět nových ručních případů je výhradně `NOT_EXECUTED`. Historické lokátory a výsledky starších karet níže se nepřeznačují jako nový běh; žádná nová funkce nebo identita nevznikla.

## Modul `admin-dashboard/app/policy.py`

<a id="symbol-3153723e055adb94"></a>
### `ingest_source_text`

**ID:** `SYMBOL-3153723e055adb94` · **Umístění:** `admin-dashboard/app/policy.py:150`

```python
ingest_source_text(key: str) -> str
```

Převede známý klíč zdroje na společný čitelný název.

**Vstupy, výsledek, účinky a meze:** key:str hledá v INGEST_SOURCE_LABELS: dexcom,libre,garmin,oura,health_connect. Neznámý klíč vrací beze změny. Není to filtr ani escapování; nehashovatelný argument vyvolá TypeError. Používá seznam a souhrn ingestů i hlídač. Bez I/O nebo změny dat.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-afa3f476d8eba5c8"></a>
### `ingest_source_list`

**ID:** `SYMBOL-afa3f476d8eba5c8` · **Umístění:** `admin-dashboard/app/policy.py:154`

```python
ingest_source_list(keys: Iterable[str]) -> str
```

Spojí názvy zdrojů do jedné čárkou oddělené věty.

**Vstupy, výsledek, účinky a meze:** Iterable[str] po pořadí převádí ingest_source_text a join s oddělovačem čárka+mezera. Prázdný vstup → prázdný text, duplicity zůstávají. Sama neomezuje počet názvů; zkrácení do poplachové zprávy řeší hlídač samostatně. Neřetězcový výsledek nebo vadný iterátor může vyvolat chybu. Používá ingest_group_summary pro tekoucí a mlčící zdroje.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-d33ce44d6f7e2077"></a>
### `IngestVerdict`

**ID:** `SYMBOL-d33ce44d6f7e2077` · **Umístění:** `admin-dashboard/app/policy.py:228`

```python
IngestVerdict()
```

Uchovává výsledek rozdělení zdrojů podle společných pravidel.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass obsahuje tuple alerting,cgm_backup_lost,cgm_flowing,exempt_silent, glucose_flowing bool|None a not_configured tuple s default(). classify_ingest ji vytváří; souhrn a hlídač čtou jednotlivé kategorie. Frozen brání běžnému přiřazení pole, ale konstruktor sám neověřuje anotované typy nebo vnitřní konzistenci. Objekt neodesílá alarm a neobsahuje pacientskou identitu. None glucose_flowing znamená nepřítomnost použitelného klasifikačního CGM stavu, nikoli měření glykémie.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-ba826f29649ecb48"></a>
### `classify_ingest`

**ID:** `SYMBOL-ba826f29649ecb48` · **Umístění:** `admin-dashboard/app/policy.py:252`

```python
classify_ingest(states: Iterable[tuple[object, object]], *, watched: Container[str] | None=None) -> IngestVerdict
```

Rozdělí stavy zdrojů na kandidáty upozornění, mlčící CGM zálohy a výjimky.

**Vstupy, výsledek, účinky a meze:** Přijme iteraci dvojic key/state a volitelný watched:Container[str]. Klíč netext/prázdný změní na prázdný text, netextový state na None; vadná délka dvojice vyvolá chybu. První průchod pro dexcom/libre ignoruje None,not_instrumented,not_configured; každý další textový stav činí CGM známým a vše mimo stale/unknown považuje za tekoucí. Tento krok nefiltruje watched. Druhý průchod vždy vypíše not_configured, potom řeší pouze stale/unknown: nepovolený watched přeskočí, výjimku HC dá do exempt_silent, mlčící CGM při tekoucí skupině do backup_lost, jinak alerting. Zachová pořadí i duplicity, vrací IngestVerdict bez I/O.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-1d91a9a636a34c26"></a>
### `ingest_group_summary`

**ID:** `SYMBOL-1d91a9a636a34c26` · **Umístění:** `admin-dashboard/app/policy.py:329`

```python
ingest_group_summary(flow: object) -> dict[str, object]
```

Připraví textový souhrn CGM skupiny a seznam výjimek pro Systém.

**Vstupy, výsledek, účinky a meze:** Přijme object, použije pouze list a jeho dict položky s key/state. Volá classify_ingest bez watched. Text rozliší žádný použitelný CGM stav, žádný tekoucí zdroj, tekoucí zdroj s mlčící zálohou a tekoucí zdroj bez ztráty zálohy. Vrací text,state=None,glucose_flowing,backup_lost,jejich názvy,exempt položky s důvodem a not_configured. State záměrně nebarví platformu. Věta o poplachu je výklad kategorie, nikoli důkaz odeslání; hlídač má ještě watched a vlastní stav. Nevaliduje čas čerstvosti ani identitu pacienta.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-e96c4f5308884b02"></a>
### `is_unhealthy`

**ID:** `SYMBOL-e96c4f5308884b02` · **Umístění:** `admin-dashboard/app/policy.py:567`

```python
is_unhealthy(state: object) -> bool
```

Posoudí textový stav proti explicitní množině zdravých hodnot.

**Vstupy, výsledek, účinky a meze:** Pro str vrací True, pokud není přesně ok,active,running,clear. Tedy unknown, prázdný text, nové označení nebo velká písmena jsou nezdravé. Pro None a jakýkoli netext vrací False; chybějící pole se tu nepovažuje za prokázanou poruchu. Používá vyhodnocení database,migrations,scheduler,storage. Nesplývá s CRITICAL_STATES pro vizuální barvu. Bez I/O.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-bfe63340529171d4"></a>
### `patient_reason_text`

**ID:** `SYMBOL-bfe63340529171d4` · **Umístění:** `admin-dashboard/app/policy.py:670`

```python
patient_reason_text(reason: str) -> str
```

Převede kód důvodu pacientského provozního stavu na text.

**Vstupy, výsledek, účinky a meze:** reason:str vyhledá v PATIENT_REASON_LABELS a jinak vrátí původní klíč. Pokrývá například chybějící CGM, mlčící telefon, oprávnění, monitoring, přihlášení, watchdog a Health Connect. Sám nepočítá práh nebo závažnost a nedokládá, že skutečný alarm zazněl či nezazněl. Nehashovatelný argument vyvolá TypeError; bez I/O. Volá hlídač při sestavení důvodů.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-9a5421c784d98bbe"></a>
### `garmin_metric_text`

**ID:** `SYMBOL-9a5421c784d98bbe` · **Umístění:** `admin-dashboard/app/policy.py:716`

```python
garmin_metric_text(key: str) -> str
```

Dodá český název jednotlivé Garmin metriky.

**Vstupy, výsledek, účinky a meze:** key:str vyhledá v GARMIN_METRIC_LABELS, jinak vrátí vstup. Jedenáct známých klíčů zahrnuje tep,stres,Body Battery,kroky,kalorie,vzdálenost,patra,aktivní minuty,dech,klidový tep aSpO₂. Nemění jednotku či hodnotu. Používá garmin_metric_summary a text hlídače; nehashovatelný vstup vyvolá TypeError. Bez I/O.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-766939136f196406"></a>
### `garmin_metric_summary`

**ID:** `SYMBOL-766939136f196406` · **Umístění:** `admin-dashboard/app/policy.py:711`

```python
garmin_metric_summary(item: object) -> dict[str, object]
```

Zpřehlední rozpis čerstvosti Garminu po metrikách.

**Vstupy, výsledek, účinky a meze:** Z item dict očekává metrics:list; při absenci nebo jiném typu vrátí present=False a prázdné seznamy. Platný list, i prázdný, znamená present=True. Přeskočí položky bez dict nebo textového key; state netext → unknown. Stale sbírá jen při přesném stale, neznámé metriky jen při unknown_metric. Jiný stav zobrazí s otazníkem a původním názvem, ale nezařadí do unknown seznamu. age_seconds předává bez typové/range kontroly. Vrací rows,stale,unknown a spojené názvy, neprovádí vlastní časový výpočet ani odstraňování duplicit.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-a5280aec28538f2c"></a>
### `garmin_reject_reason_text`

**ID:** `SYMBOL-a5280aec28538f2c` · **Umístění:** `admin-dashboard/app/policy.py:813`

```python
garmin_reject_reason_text(reason: str) -> str
```

Pojmenuje důvod odmítnutí vzorku či úpravy aktivity Garminu.

**Vstupy, výsledek, účinky a meze:** reason:str přes GARMIN_REJECT_REASON_LABELS, neznámý kód vrátí původní. Rozlišuje neznámou metriku,vadný tvar,starý/budoucí vzorek,rozsah a aktivitu včetně zahozené vzdálenosti nebo duplicity. Samotný překlad neznamená, že zanikla celá aktivita; význam určuje konkrétní kód. Nehashovatelný argument vyvolá TypeError. Používá garmin_reject_summary; bez I/O.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-822f84beab056104"></a>
### `garmin_reject_summary`

**ID:** `SYMBOL-822f84beab056104` · **Umístění:** `admin-dashboard/app/policy.py:817`

```python
garmin_reject_summary(item: object) -> dict[str, object]
```

Sestaví souhrn čítačů odmítnutých dat od Garminu.

**Vstupy, výsledek, účinky a meze:** Z item.rejected očekává dict. Absence → present=False,state unknown,nulové technické počty a prázdné řádky; nula zde sama není pozorované bezchybné období. Přítomný dict → present=True; neznámý state normalizuje na unknown. by_reason a unknown_metrics ponechá jen textové klíče a int mimo bool, v původním pořadí. total/batches přes _cele, časy jen pokud str, bez parsování. Záporná celá čísla nezamítá a state nepřepočítává z total. Vrací popisky,počty,časy,řádky a seznam neznámých metrik; žádné čítače neukládá ani neodesílá.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-a3562702e84b31a4"></a>
### `garmin_reject_summary._cele`

**ID:** `SYMBOL-a3562702e84b31a4` · **Umístění:** `admin-dashboard/app/policy.py:852`

```python
_cele(v: object) -> int
```

Propustí celočíselný čítač odmítnutí a nahradí jiný typ nulou.

**Vstupy, výsledek, účinky a meze:** v:object vrátí beze změny pouze při isinstance(int) a současně ne bool; jinak 0. Záporné int se zachovají, float i číselný text se nepřevádí. Lokální helper pro total a batches v garmin_reject_summary. Nulový fallback je technický formát výstupu, ne automatické potvrzení, že server žádný vzorek neodmítl. Bez I/O.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-58314d769fb34687"></a>
### `patient_source_text`

**ID:** `SYMBOL-58314d769fb34687` · **Umístění:** `admin-dashboard/app/policy.py:912`

```python
patient_source_text(key: str) -> str
```

Převede klíč očekávaného zdroje pacienta na popisek s ikonou.

**Vstupy, výsledek, účinky a meze:** key:str přes PATIENT_SOURCE_LABELS: Oura,Garmin,Dexcom,Libre,Health Connect. Neznámý klíč vrací původní; nehashovatelný argument vyvolá TypeError. Neprovádí detekci tokenu, párování nebo priority senzoru. Tyto vstupy vznikají na backendu; helper sjednocuje text dohledu a hlídače. Bez I/O.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-4b2a7a407b467282"></a>
### `bez_pripominky`

**ID:** `SYMBOL-4b2a7a407b467282` · **Umístění:** `admin-dashboard/app/policy.py:1025`

```python
bez_pripominky(component: str) -> bool
```

Rozhodne, zda se danému provoznímu upozornění nemá posílat časová připomínka.

**Vstupy, výsledek, účinky a meze:** component:str; True pro členy BEZ_PRIPOMINKY (nyní consent_collection) nebo prefix apk_outdated:. I samotný prázdný zbytek za prefixem vyhoví. Ostatní False, neřetězcový None může vyvolat AttributeError. Používá plánování opakování hlídače; nevypíná první vznik stavu ani zotavení a nemaže upozornění ze stránky. Bez I/O.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-7a6e590f50a851bd"></a>
### `outcome_task_text`

**ID:** `SYMBOL-7a6e590f50a851bd` · **Umístění:** `admin-dashboard/app/policy.py:1073`

```python
outcome_task_text(name: str) -> str
```

Pojmenuje sledovanou úlohu ve výsledcích vyhodnocených upozornění.

**Vstupy, výsledek, účinky a meze:** name:str přes OUTCOME_TASK_LABELS; notification_outcome_monitor má společný popisek pro hypo/high/po jídle/proaktivní upozornění. Neznámý název vrací vstup, nehashovatelný vyvolá TypeError. Nemění výběr měřených úloh ani počet hit/miss. Používá outcome_summary pro řádky Systému; bez I/O.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-71d1a08b98d6a6f3"></a>
### `outcome_summary`

**ID:** `SYMBOL-71d1a08b98d6a6f3` · **Umístění:** `admin-dashboard/app/policy.py:1077`

```python
outcome_summary(items: object) -> dict[str, object]
```

Připraví řádky výsledků upozornění a podíl potvrzených mezi rozhodnutými.

**Vstupy, výsledek, účinky a meze:** Vstup musí být list, jinak present=False/rows=[]. Přeskočí nedict položky a nedict outcome; jakýkoli outcome dict nastaví present=True. Název netext → ?. measured je jen přesné True. Hit/miss/unknown přes _cele; total je jejich součet. Neměřené s total 0 se skryje, měřené total 0 → unknown, měřené nenulové → measured, neměřené nenulové → not_measured. Hit rate=round(100.0*hit/(hit+miss),1), při nulovém jmenovateli None; unknown není ve jmenovateli. Výsledek může mít procento i v not_measured, záporné počty nejsou odmítnuty. Řadí podle textu name. Bez I/O a bez potvrzení zvuku alarmu.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-9e65dca6e7b81eea"></a>
### `outcome_summary._cele`

**ID:** `SYMBOL-9e65dca6e7b81eea` · **Umístění:** `admin-dashboard/app/policy.py:1096`

```python
_cele(v: object) -> int
```

Připraví jednotlivý celočíselný počet hit,miss nebo unknown.

**Vstupy, výsledek, účinky a meze:** Vrátí int mimo bool beze změny, jinak 0. Nepřevádí text či float a neověřuje nezápornost. Volá outcome_summary pro každý počet zvlášť; proto vadná chybějící hodnota může splynout s nulou a záporná hodnota může deformovat procento. Bez stavu, času a I/O.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-7222a43002b1dc09"></a>
### `outcome_summary.lambda#1`

**ID:** `SYMBOL-7222a43002b1dc09` · **Umístění:** `admin-dashboard/app/policy.py:1139`

```python
lambda r
```

Dodá textový klíč pro seřazení řádků výsledků.

**Vstupy, výsledek, účinky a meze:** Callback přijme již sestavený dict r a vrací str(r[name]). Předán rows.sort, což seřadí lokální výstup podle jména, nikoli závažnosti, procenta nebo času. Při shodném jméně zůstává stabilní pořadí. Neprovádí další validaci či I/O; chybějící name by vyvolalo KeyError, ale běžná konstrukce pole vždy vyplní.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).

<a id="symbol-f19c62ae517434f6"></a>
### `browser_policy`

**ID:** `SYMBOL-f19c62ae517434f6` · **Umístění:** `admin-dashboard/app/policy.py:1143`

```python
browser_policy() -> dict[str, object]
```

Předá vybraná sdílená pravidla do kontextu JavaScriptu.

**Vstupy, výsledek, účinky a meze:** Bez parametrů vrací šest klíčů: seřazené criticalStates,warningStates,healthyStates a hodnoty pairedWindowCriticalMax,shadowStallCycles,autoRefreshMs. Výchozí obnova 60000ms. Seznamy jsou nové, jejich změna neovlivní frozenset konstanty. Neexportuje všechny prahy hlídače, nesestavuje DOM a sama neobnoví stránku. Main ji vloží do kontextu a frontend ji dále používá; skutečný browserový průchod je oddělené ověření.

**Souvislosti:** [Společná pravidla a výpočty](../../technika/dohled-pravidla.md), [Systém](../../dohled/system.md), [Pacienti](../../dohled/pacienti.md), [hlavní web](hlavni-web.md), [verzová pravidla](verze.md).



<a id="symbol-737aa3600657e900"></a>
### `SERVER_EVENT_LABELS`

**ID:** `SYMBOL-737aa3600657e900` · **Zdroj:** `admin-dashboard/app/policy.py:926–952`.

Připojuje český název a postup pro tři známé serverové události v diagnostice dohledu.

**Vstupy a výstup:** Pevná mapa tří přesných klíčů diagnostics.purge_failed, account.files_path_unverifiable a account.trash_unverifiable. Každá hodnota je dvojice název a vysvětlení s Co dělat. Slovník str → tuple[str,str]. Jde o textové doplnění události, nikoli o změnu jejího počtu, závažnosti, vlastníka nebo příčiny.

**Postup:** Literál mapy definuje popisky. diagnostics.purge_failed: neúplný diagnostický výmaz a kontrola step/error. files_path_unverifiable: stav souborů nešel ověřit, nevydávat za smazání. trash_unverifiable: nečitelný koš neznamená prázdný koš.

**Účinky a meze:** Vznik objektu při importu, čtení bez DB/sítě/zápisu. Typ dict je v procesu měnitelný; anotace není runtime validátor. Mapa neřeší vlastní chybu ani soubory, neprovádí novou anonymizaci a nepotvrzuje dokončení výmazu. Neznámý klíč nemá popisek; samotné vykreslení ponechá původní klíč.

**Volající a návaznosti:** server_event_label; Jinja globals v main a errors.html. Skutečný vznik událostí je v diagnostics_purge, app_errors a data_subject_service; popisek není doklad výskytu.

**Životní cyklus a ověření:** Statické texty načtené do procesu dohledu; nový záznam nebo nový neznámý slug nepotřebuje popisek k tomu, aby se zobrazil. Ruční statický přezkum aktuální jednotky, bez běhu aplikace, testů, produkčních dat nebo klinické revize.


<a id="symbol-2256d7c3673acebb"></a>
### `server_event_label`

**ID:** `SYMBOL-2256d7c3673acebb` · **Zdroj:** `admin-dashboard/app/policy.py:955–959`.

Vyhledá doplňující český název a vysvětlení známé serverové události pro šablonu diagnostiky.

**Vstupy a výstup:** key: object; běžný řetězec může mít okrajové mezery. None, čísla a ostatní neřetězce se rovnou odmítnou jako nepopsané. tuple[str,str] pro přesně známý oříznutý klíč, jinak None. Helper sám nevrací původní klíč; jeho zachování provádí šablona.

**Postup:** Pokud not isinstance(key,str), return None. Jinak SERVER_EVENT_LABELS.get(key.strip()). Žádný lower/casefold, podřetězec, překlad libovolné chyby nebo vyjímání prefixů.

**Účinky a meze:** Bez DB, sítě, logování a změny vstupu; vrací existující dvojici ze slovníku. Prázdný/unknown nebo jiná velikost písmen vrací None. Není zde except: tvrzení docstringu nikdy nevyhazuje není obecný sandbox pro libovolnou podtřídu str s vadným strip.

**Volající a návaznosti:** main.TEMPLATES.globals registruje funkci; server_slices ji používá pro klíče všech tří serverových řezů, all_slices pouze pro kind. metric_row a Jinja provádějí zobrazení/HTML escapování.

**Životní cyklus a ověření:** Synchronní čistý lookup v aktuální procesové mapě, bez časového nebo autorizačního rozhodnutí. Není to součást sběrače ani opravného kroku. Ruční statický přezkum aktuální jednotky, bez běhu aplikace, testů, produkčních dat nebo klinické revize.

[Jak popisky číst](../../dohled/chyby.md#české-popisky-serverových-událostí) · [Umístění v šabloně](../../technika/dohled-chyby-stranka.md#skupiny-a-význam-popisků).
