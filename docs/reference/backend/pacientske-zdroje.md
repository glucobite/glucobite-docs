# Očekávané zdroje jednoho pacienta

[Reference](../README.md) · [Výklad](../../technika/pacientske-zdroje.md) · [Pacienti](../../dohled/pacienti.md)

Vlastník: backend a provozní dohled. Celý modul: 20 symbolů, 211 izolovaných kontrol. [Platnost vydání](../../zmeny/vydani.md).

## Modul `backend/services/patient_sources_service.py`

<a id="symbol-ac0b136a3a6cd586"></a>
### `_as_utc`

**ID:** `SYMBOL-ac0b136a3a6cd586` · **Umístění:** `backend/services/patient_sources_service.py:97`

```python
_as_utc(dt: Optional[datetime]) -> Optional[datetime]
```

Doplní časové pásmo u naivního času z databáze.

**Vstupy, výsledek, účinky a meze:** None zachová, naivní datetime označí UTC bez posunu hodin, vědomý datetime ponechá v původním pásmu. Používá klasifikace i dotazy. Název neznamená, že každý vrácený objekt má offset nula; normalizaci výstupního textu provádí až _iso.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-ab4439e52eb968f8"></a>
### `_iso`

**ID:** `SYMBOL-ab4439e52eb968f8` · **Umístění:** `backend/services/patient_sources_service.py:103`

```python
_iso(dt: Optional[datetime]) -> Optional[str]
```

Zapíše známou kotvu do jednotného textového formátu UTC.

**Vstupy, výsledek, účinky a meze:** Volá _as_utc, převede na UTC a koncovku +00:00 nahradí Z. None zůstane None. Do výstupu se dostává čas, nikoli zdravotní hodnota; neověřuje, zda je čas v budoucnosti.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-4ef955f71b2b9308"></a>
### `data_within_expected_window`

**ID:** `SYMBOL-4ef955f71b2b9308` · **Umístění:** `backend/services/patient_sources_service.py:112`

```python
data_within_expected_window(last_data_at: Optional[datetime], now: datetime) -> bool
```

Rozhodne, zda poslední data ještě dokládají používání zdroje bez jiného pozitivního důkazu.

**Vstupy, výsledek, účinky a meze:** Last a now; chybějící kterýkoli čas → False. Stáří max(0, int(rozdíl v sekundách)); výsledek True při stáří nejvýše 30 dní. Budoucnost se počítá jako nula, zlomky sekund se odříznou. Proto přesně 30 dní + 0,9 s ještě projde. Sdílené pravidlo pro classify_source a zdravotní oprávnění HC. Neměří pokrytí, pravidelnost ani počet vzorků.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-13f68127df1c41f7"></a>
### `health_connect_expected`

**ID:** `SYMBOL-13f68127df1c41f7` · **Umístění:** `backend/services/patient_sources_service.py:128`

```python
health_connect_expected(*, intent_override: Optional[bool], last_data_at: Optional[datetime], now: datetime) -> bool
```

Určí, zda je chybějící oprávnění Health Connect důvodem pacientského upozornění.

**Vstupy, výsledek, účinky a meze:** Explicitní intent_override má přednost a převede se bool; jinak rozhodne kotva v okně 30 dní. Hlášené oprávnění samo se záměrně nečte: jeho absence je posuzovaná skutečnost, nikoli důkaz, že se služba nepoužívá. Návrat bool. Proto řádek HC může být not_expected kvůli oprávnění False a současně hc_expected True kvůli nedávným datům.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-d266a23ec194686d"></a>
### `health_connect_expected_from_sources`

**ID:** `SYMBOL-d266a23ec194686d` · **Umístění:** `backend/services/patient_sources_service.py:154`

```python
health_connect_expected_from_sources(block: Optional[dict], *, now: datetime) -> Optional[bool]
```

Odvodí očekávání HC z již sestaveného bloku bez dalšího dotazu.

**Vstupy, výsledek, účinky a meze:** Vyžaduje dict a items list; vezme první dict s key health_connect. Chybění nebo detection probe_failed → None. Záměr převezme pouze při detection intent. Neprázdný string času parsuje z ISO/Z, chyba → None i při explicitním intent True; prázdný či netextový čas se považuje za chybějící. Pak volá health_connect_expected. Nekontroluje consent samostatně, spoléhá na producenta, který bez souhlasu nevydá items. None znamená nehlásit tento nález, nikoli oprávnění uděleno.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-4fa580eda2c8124e"></a>
### `classify_source`

**ID:** `SYMBOL-4fa580eda2c8124e` · **Umístění:** `backend/services/patient_sources_service.py:183`

```python
classify_source(*, key: str, now: datetime, expected: Optional[bool], last_data_at: Optional[datetime], anchor: Optional[str], detection: str, stale_metrics: tuple[str, ...]=(), note: Optional[str]=None) -> dict
```

Sestaví stav, stáří a původ detekce jednoho očekávaného zdroje.

**Vstupy, výsledek, účinky a meze:** Keyword key, now, expected, last_data_at, anchor, detection a pomocná pole. Expected False → not_expected; None bez dat → unknown, s daty nad 30 dní → not_expected/data_old, jinak detekce data a stav podle prahu; True bez dat → no_data. Známá data jsou stale pouze při stáří přísně větším než práh. Stáří je celé sekundové max s nulou, takže zlomky hranice se odříznou. Expected se ve výstupu nevyplňuje zpětně podle dat. Vrací 10 polí včetně stale_metrics jako nového listu, poznámky a prahu; bez dat je anchor None. Pět pevných klíčů, cizí klíč vyhodí KeyError; pomocník není obecný validátor typů. Garmin může stav následně přepsat podle jednotlivých metrik.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-d66ba708f01b383a"></a>
### `_cgm_in_use`

**ID:** `SYMBOL-d66ba708f01b383a` · **Umístění:** `backend/services/patient_sources_service.py:246`

```python
_cgm_in_use(item: Optional[dict]) -> bool
```

Vyhledá pozitivní důkaz, kterým lze vysvětlit absenci druhé rodiny CGM.

**Vstupy, výsledek, účinky a meze:** Chybějící řádek, unknown nebo not_expected → False. Jinak stačí expected is True nebo detection data. Připojený zdroj bez nynějších dat se stále počítá jako používaný. Tato funkce není detekce aktivního senzoru na telefonu a sama neověřuje smlouvu celé mapy.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-74d70d0dcddce2b3"></a>
### `apply_other_cgm`

**ID:** `SYMBOL-74d70d0dcddce2b3` · **Umístění:** `backend/services/patient_sources_service.py:263`

```python
apply_other_cgm(items: list[dict]) -> list[dict]
```

Vysvětlí neznámé druhé CGM u člověka s doloženým prvním.

**Vstupy, výsledek, účinky a meze:** Vytvoří mapu dle key (při duplicitě vyhrává poslední). Pouze CGM z `_CGM_KEYS` (dexcom, libre, syai; SYAI-1) se stavem unknown a detection none se při pozitivním _cgm_in_use aspoň jednoho jiného CGM přepíše na expected False, not_expected, other_cgm a lidskou poznámku; poznámka vyjmenuje všechna používaná CGM spojená „ + “. Nevysvětluje probe_failed, záměr, spojení ani známá data. Nový list, změněné řádky jsou kopie; ostatní sdílejí původní objekty. Neovládá přenosy nebo alarmy.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-33960d4c69bfb841"></a>
### `block_without_consent`

**ID:** `SYMBOL-33960d4c69bfb841` · **Umístění:** `backend/services/patient_sources_service.py:307`

```python
block_without_consent(consent: str) -> dict
```

Vytvoří odpověď bez údajů o zdrojích.

**Vstupy, výsledek, účinky a meze:** Vrací consent podle vstupu, items None a prázdné not_expected. Nepřenáší ani časy, stavy či důkaz vlastnictví. Používá se pro missing i unknown; neznámý souhlas se nepovažuje za udělený.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-7c67784d1ec75a09"></a>
### `_nested`

**ID:** `SYMBOL-7c67784d1ec75a09` · **Umístění:** `backend/services/patient_sources_service.py:316`

```python
_nested(db)
```

Oddělí jednu databázovou sondu savepointem.

**Vstupy, výsledek, účinky a meze:** Pokud objekt db má begin_nested, funkci zavolá; jinak vrátí nullcontext pro jednoduché adaptéry. Collect i čtení souhlasu používají async with. Výjimku sám nepotlačuje. Zkouška se syntetickým SQLite potvrzuje hranice volání, nikoli zotavení skutečného PostgreSQL při jeho konkrétních chybách.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-dc4f098775794a14"></a>
### `_consent_state`

**ID:** `SYMBOL-dc4f098775794a14` · **Umístění:** `backend/services/patient_sources_service.py:321`

```python
_consent_state(db, user_id: int) -> str
```

Zjistí oprávnění zveřejnit inventář zdrojů konkrétního účtu.

**Vstupy, výsledek, účinky a meze:** Líně načte ConsentService a v savepointu zavolá has_consent(user_id, third_party_integrations). Pravdivý výsledek → granted, nepravdivý → missing. Jakákoli Exception včetně importu či dotazu → unknown. Collect se při posledních dvou stavech vrací ještě před čtením záměrů a zdravotních kotev. Skutečné uložení souhlasu má vlastní službu a nebylo zde provozně čteno.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-a00e7c89e1aaa70e"></a>
### `_cgm_last`

**ID:** `SYMBOL-a00e7c89e1aaa70e` · **Umístění:** `backend/services/patient_sources_service.py:332`

```python
_cgm_last(db, user_id: int, sources) -> Optional[datetime]
```

Najde nejnovější timestamp dané rodiny CGM pro účet.

**Vstupy, výsledek, účinky a meze:** SELECT max(timestamp) filtruje user_id a předaný seznam zdrojových klíčů. Dexcom: dexcom_share/dexcom_g7; Libre: libre_api/libre2/libre3/libre_ble. Výsledek normalizuje _as_utc. Chybějící výsledek → None. Dotaz nefiltruje is_deleted, is_calibration, quality_flag ani budoucnost; proto se liší od hlavního nočního souhrnu pacienta. Syntetický smazaný budoucí řádek byl vybrán. Není to dotaz na léčebně použitelnou hodnotu.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-ad741cb55e0775fa"></a>
### `_cgm_connection_active`

**ID:** `SYMBOL-ad741cb55e0775fa` · **Umístění:** `backend/services/patient_sources_service.py:342`

```python
_cgm_connection_active(db, model, user_id: int) -> bool
```

Ověří existenci aktivního serverového spojení zadaného typu CGM.

**Vstupy, výsledek, účinky a meze:** COUNT id podle účtu a is_active is True; None nebo nula → False, kladný počet → True. Model předává volající zvlášť pro Dexcom a Libre. Neověřuje funkčnost tokenu u výrobce ani doručení posledního vzorku, pouze stav uloženého spojení. Chybu nechává na savepointu sondy.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-53249ea4fbacd7b6"></a>
### `_hc_anchor`

**ID:** `SYMBOL-53249ea4fbacd7b6` · **Umístění:** `backend/services/patient_sources_service.py:349`

```python
_hc_anchor(db, user_id: int, *, now: Optional[datetime]=None) -> tuple[Optional[datetime], Optional[str]]
```

Vybere novější podklad Health Connectu mezi tepem a denními záznamy.

**Vstupy, výsledek, účinky a meze:** Vždy dva max dotazy pro účet: timestamp tepu a date denního řádku; v současném kódu repozitáře (N19, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) jen řádku s aspoň jednou naměřenou hodnotou, takže řádek se samými null kotvu nevytvoří. Denní datum reprezentuje konec dne v UTC, nejvýše now (výchozí skutečné datetime.now UTC). Datetime datum případně zkrátí na date. Denní kotva vyhraje pouze při přísně pozdějším čase; při shodě má přednost tep. Vrací dvojici čas a date/data, bez obou None/None. Strop se týká denních řádků, nikoli budoucího tepu. Budoucí denní datum může dát kotvu právě teď; nejde o ověření věrohodnosti data.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-55b11d73f6bbf5d5"></a>
### `_cgm_expected_from_heartbeat`

**ID:** `SYMBOL-55b11d73f6bbf5d5` · **Umístění:** `backend/services/patient_sources_service.py:387`

```python
_cgm_expected_from_heartbeat(cgm_source: Optional[str], prefixes: tuple[str, ...]) -> Optional[bool]
```

Přiřadí přesně oznámený telefonní zdroj rodině CGM.

**Vstupy, výsledek, účinky a meze:** Neprázdný řetězec musí být přesným členem tuple prefixes. Přestože se argument jmenuje prefixes, nejde o startswith. Shoda → True, jinak včetně None, netextu nebo jiné rodiny → None. Nevrací False a nedokazuje nepoužívání druhé rodiny.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-c2a6d553d773893c"></a>
### `collect_for_user`

**ID:** `SYMBOL-c2a6d553d773893c` · **Umístění:** `backend/services/patient_sources_service.py:395`

```python
collect_for_user(db, user_id: int, *, now: datetime, heartbeat: Optional[dict]=None) -> dict
```

Složí inventář pěti zdrojů pro jednoho pacienta.

**Vstupy, výsledek, účinky a meze:** Nejdříve souhlas, pak user_source_intents a heartbeat nebo prázdná mapa. Každý zdroj v pevném pořadí Oura, Garmin, Dexcom, Libre, HC dostane samostatný savepoint. Exception konkrétní sondy → unknown/probe_failed bez kotvy, ostatní pokračují. Potom apply_other_cgm a souhrnný list not_expected. Dotaz záměrů je mimo tuto smyčku; skutečný registry helper však má vlastní savepoint a záchyt s návratem {}. Nečekaný únik z celého collect zachytí patient_ops_service a skryje celý blok. Bez přenosu zdravotních hodnot, ID či změny alarmového provozu.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-8a2f171941deb83d"></a>
### `collect_for_user._intent_override`

**ID:** `SYMBOL-8a2f171941deb83d` · **Umístění:** `backend/services/patient_sources_service.py:416`

```python
_intent_override(key: str) -> Optional[bool]
```

Rozliší neuvedený záměr od výslovného používání či pauzy.

**Vstupy, výsledek, účinky a meze:** Chybějící nebo None záměr → None, takže rozhodují fakta. Jiný záměr předá původní watch_from_intent: dont_use/pause → False, use i neznámý text → True. Rozdíl mezi use a žádným záznamem je podstatný u nepřipojeného zdroje bez dat. Jde o místní funkci jednoho sestavení, nepersistuje nastavení.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-abb2074e88268c4a"></a>
### `_probe_source`

**ID:** `SYMBOL-abb2074e88268c4a` · **Umístění:** `backend/services/patient_sources_service.py:443`

```python
_probe_source(db, key, user_id, now, hb, intent_override, _wsr) -> dict
```

Spojí skutečnosti o zdroji, kotvu a záměr do jednoho řádku.

**Vstupy, výsledek, účinky a meze:** Oura/Garmin čtou registry detekci a použijí token/device_token; Oura bere registry kotvu, Garmin last_by_metric a čisté metric_rows. CGM (dexcom, libre, syai) nejprve aktivní serverové spojení – Syai ho nemá, rozhoduje tep telefonu a data (SYAI-1), potom přesně hlášený telefonní zdroj, jinak neznámo a rozhodnou data. HC používá jen explicitní boolean oprávnění z heartbeat a svou kotvu; _hc_anchor volá bez předaného now, tedy denní strop vychází ze skutečných hodin. Záměr přepíše očekávání a detection až po dotazech, i dont_use tedy má načtenou kotvu. Po classify_source Garmin přepíše pouze ok/stale podle metrického souhrnu; degraded se zde složí do ok. No_data/not_expected/unknown ponechá. Poznámka HC je pevný text dohledu, nikoli důkaz provedeného přenosu telefonu.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-354c797db3e66d7f"></a>
### `_garmin_anchor`

**ID:** `SYMBOL-354c797db3e66d7f` · **Umístění:** `backend/services/patient_sources_service.py:529`

```python
_garmin_anchor(rows: list[dict]) -> Optional[datetime]
```

Zvolí čas metriky vysvětlující pacientský Garmin stav.

**Vstupy, výsledek, účinky a meze:** Bere jen řádky se známým časem a state ok/degraded/stale; severity 0/2/3. Bez nich None. Při nejhorším ok nejnovější čas ze všech známých; jinak nejstarší čas mezi metrikami pouze nejhorší závažnosti. Unknown se do rozhodnutí nezapočítává. Vyvolá chybu při neparsovatelném známém času; collect ji přeloží na probe_failed pro Garmin. Nejde o stejnou kotvu jako obecný Garmin row_state, který vrací nejnovější čas.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

<a id="symbol-645faf5f955c9629"></a>
### `_garmin_anchor._ts`

**ID:** `SYMBOL-645faf5f955c9629` · **Umístění:** `backend/services/patient_sources_service.py:544`

```python
_ts(r)
```

Převede čas jedné známé metriky pro porovnávání kotev.

**Vstupy, výsledek, účinky a meze:** Čte povinné last_ingest_at, parsuje datetime.fromisoformat a doplní UTC u naivního času. Bez lokálního záchytu chyby; používá se až po vyřazení chybějících časů a neznámých stavů. Hodnoty zdravotních metrik nejsou potřebné.

**Souvislosti:** [Pacientský dohled](dohled-pacientu.md), [Garmin metriky](garmin-dohledove-metriky.md) a [srozumitelný výklad zdrojů](../../technika/pacientske-zdroje.md).

