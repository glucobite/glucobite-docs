# Model B: úplná reference L2 bezpečnostního auditu

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-b-l2-audit.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 62 syntetických kontrol: původní label C v2, bezpečnostní souhrny, skutečné malé Parquet scannery v jediném procesu a osobní audit s náhradním datovým objektem a umělými CSV. Main, skutečné exporty, víceprocesový scanner, trénink a klinické posouzení provedeny nebyly.


## `backend/scripts/model_b_l2_safety_audit.py` — celý modul


<a id="symbol-ec997096e95da9aa"></a>

### `_iso`

Identita `SYMBOL-ec997096e95da9aa`.

```python
_iso(value: datetime) -> str
```

Převede datetime do UTC ISO s koncovým Z.

**Účinky, chyby a čas:** Čisté, naive datetime výslovně neodmítá a astimezone použije systémové pásmo.

**Návaznosti a ověření:** Serializace auditních časů; vstup má být již aware z adaptéru.


<a id="symbol-7d329ac4561257bd"></a>

### `_sha`

Identita `SYMBOL-7d329ac4561257bd`.

```python
_sha(payload: bytes) -> str
```

Vrátí SHA-256 bajtů s prefixem sha256:.

**Účinky, chyby a čas:** Čisté, bez I/O.

**Návaznosti a ověření:** Otisky reportu, splitu a manifestu.


<a id="symbol-7e4672d70d0b6c5f"></a>

### `_file_sha`

Identita `SYMBOL-7e4672d70d0b6c5f`.

```python
_file_sha(path: Path) -> str
```

Spočte souborový hash přes veřejný helper sha256_file a přidá prefix.

**Účinky, chyby a čas:** Čte soubor, chybějící cestu neproměňuje na None.

**Návaznosti a ověření:** Manifest skutečně požaduje přítomné vstupy včetně AZT archivu a offline carbs.


<a id="symbol-7589b6ed2eba3744"></a>

### `_pct`

Identita `SYMBOL-7589b6ed2eba3744`.

```python
_pct(numerator: int, denominator: int) -> float
```

Vrátí procenta na čtyři desetinná místa, nulový jmenovatel převede na 0.

**Účinky, chyby a čas:** Čisté; rozsahy čísel nevaliduje.

**Návaznosti a ověření:** Auditní podíly, nulová podpora se nesmí vydávat za nulové riziko.


<a id="symbol-65a8d23e2a0d4a09"></a>

### `_json_safe`

Identita `SYMBOL-65a8d23e2a0d4a09`.

```python
_json_safe(value)
```

Rekurzivně převádí NumPy skaláry přes item, datetime přes UTC ISO, mapové klíče na text, sekvence na seznam a set na seřazený seznam.

**Účinky, chyby a čas:** Čisté, hluboce vytváří kontejnery. NumPy item výsledek už znovu neprochází rekurzí; nefiltruje NaN/inf. Směs nesrovnatelných hodnot v set může selhat.

**Návaznosti a ověření:** Před JSON reportu/splitu a personal-only výpisem; ověřeny běžné číselné skaláry, set a aware čas.


<a id="symbol-4b5d3470437cd8a6"></a>

### `_read_rows`

Identita `SYMBOL-4b5d3470437cd8a6`.

```python
_read_rows(path: Path) -> list[dict[str, str]]
```

Načte celý UTF-8-sig CSV do seznamu dict podle hlavičky.

**Účinky, chyby a čas:** Čtení do paměti; chybějící soubor a chyby dekódování propagují, schéma sama nekontroluje.

**Návaznosti a ověření:** Osobní dávky a Garmin realtime export; Garmin soubor je pro tento audit prakticky povinný.


<a id="symbol-edf312d0fd534d65"></a>

### `_subject_token`

Identita `SYMBOL-edf312d0fd534d65`.

```python
_subject_token(dataset: str, subject_id: str) -> str
```

Hashuje auditní verzi, dataset a subject_id do prvních 20 hex znaků.

**Účinky, chyby a čas:** Čisté, stabilní token bez tajného salt; nedokládá anonymitu.

**Návaznosti a ověření:** Veřejné agregace a kolize dnů; identické ID v jiné studii má jiný token.


<a id="symbol-2323c2241728d811"></a>

### `_split_score`

Identita `SYMBOL-2323c2241728d811`.

```python
_split_score(source_sha: str, study: str, subject_id: str) -> float
```

Z prvních osmi bajtů SHA verze splitu, source SHA, studie a ID vrátí číslo v [0,1).

**Účinky, chyby a čas:** Čisté; změna zdrojového SHA může změnit role člověka.

**Návaznosti a ověření:** MetaboNet hranice 0,20, nejde o přesně dvacetiprocentní velikost ani zachování starého prioru.


<a id="symbol-92544ec94b9f2dbf"></a>

### `_matching_row_groups`

Identita `SYMBOL-92544ec94b9f2dbf`.

```python
_matching_row_groups(parquet: pq.ParquetFile, studies: Sequence[str]) -> list[int]
```

Podle min/max statistik source_file vybere Parquet row groups, jejichž textový interval obsahuje některou požadovanou studii.

**Účinky, chyby a čas:** Čte metadata, při chybějících statistikách skupinu ponechá. Výběr je široký předfiltr, skutečné řádky filtruje scanner.

**Návaznosti a ověření:** Zrychlení inventáře ID a alternativního jednoprocesového scanneru; vyžaduje sloupec source_file.


<a id="symbol-f10181a12136af24"></a>

### `_metabonet_subject_ids`

Identita `SYMBOL-f10181a12136af24`.

```python
_metabonet_subject_ids(parquet_path: Path) -> dict[str, tuple[str, ...]]
```

Projde source_file a id vybraných row groups, po souvislých bězích zdrojů shromáždí unikátní neprázdná ID pěti studií.

**Účinky, chyby a čas:** Čte jen dva sloupce, nic netrénuje. Zahrnuje všechny partition/is_test role; takový sloupec nečte. Uvolňuje Arrow pool a GC.

**Návaznosti a ověření:** Freeze nových bezpečnostních rolí bez čtení CGM outcomes; skutečně ověřeno na malém umělém Parquet.


<a id="symbol-59bb4adc8d58a539"></a>

### `_freeze_metabonet_splits`

Identita `SYMBOL-59bb4adc8d58a539`.

```python
_freeze_metabonet_splits(parquet_path: Path, source_sha: str) -> dict[str, dict]
```

Přiřadí ID se skóre >=0,20 do development a zbytek holdoutu, vyžaduje neprázdné obě části každé z pěti studií.

**Účinky, chyby a čas:** Čte inventář ID a píše stručný stderr. Při prázdné části RuntimeError; výběr nemá prior ani automatickou obnovu starých rolí.

**Návaznosti a ověření:** Vrátí počty, ID, nulový deklarovaný překryv a zavřené outcomes. Testovaný původní algoritmus nad náhradním inventářem výhradně umělých ID.


<a id="symbol-87def9cb0ee20b6e"></a>

### `_deduplicate_cgm`

Identita `SYMBOL-87def9cb0ee20b6e`.

```python
_deduplicate_cgm(times_ns: np.ndarray, values_mgdl: np.ndarray) -> tuple[np.ndarray, np.ndarray, np.ndarray, int]
```

Vyřadí NaT, nekonečná CGM a hodnoty mimo inkluzivní 9–720 mg/dl; stabilně seřadí a v duplicitním čase ponechá minimum.

**Účinky, chyby a čas:** Čisté NumPy. Vrací časy, minima, časy rozdílu max−min >18 mg/dl a počet odstraněných duplicit. Nejde o průměr ani poslední měření.

**Návaznosti a ověření:** Nízká konzervativní křivka pro surveillance; konflikt se eviduje samostatně. Rovné meze a konflikt >18 otestovány.


<a id="symbol-640b4f21a76c3eb7"></a>

### `_deduplicate_boluses`

Identita `SYMBOL-640b4f21a76c3eb7`.

```python
_deduplicate_boluses(times_ns: np.ndarray, amounts: np.ndarray) -> tuple[np.ndarray, np.ndarray]
```

Ponechá konečné kladné množství s platným časem, seřadí a v témže čase dávky sečte.

**Účinky, chyby a čas:** Čisté NumPy, nepozná kopie jednoho fyzického bolusu.

**Návaznosti a ověření:** Veřejné IOB a dávková okna; duplicitní řádky mohou mít význam součtu, který musí potvrdit původ datasetu.


<a id="symbol-abbc3d9cec6824fb"></a>

### `_iob_at_ns`

Identita `SYMBOL-abbc3d9cec6824fb`.

```python
_iob_at_ns(bolus_times_ns: np.ndarray, bolus_amounts: np.ndarray, at_ns: int) -> float | None
```

Ze seřazených dávek sečte podání ostře mezi t−300 min a t pomocí globálního NovoRapid modelu; výsledek zaokrouhlí na šest míst.

**Účinky, chyby a čas:** Čisté, bez dávek vrátí 0. Dobovou dostupnost, bazál ani úplnost feedu neověřuje. Parametry nejsou per-user.

**Návaznosti a ověření:** Veřejný safety audit. Volající povolí výpočet až při pěti hodinách rozsahu CGM; to samo nedokládá úplnost inzulinového feedu.


<a id="symbol-ce2b91aedca2f34e"></a>

### `_day_fingerprints`

Identita `SYMBOL-ce2b91aedca2f34e`.

```python
_day_fingerprints(study: str, subject_id: str, cgm_times_ns: np.ndarray, cgm_values_mgdl: np.ndarray) -> list[tuple[str, tuple[str, str, str]]]
```

Rozdělí deduplikované CGM podle UTC/proxy kalendářního dne a hashne relativní celé sekundy od první hodnoty a mg/dl na šest míst.

**Účinky, chyby a čas:** Čisté, bez minima bodů; i jeden bod vytvoří fingerprint. Absolutní datum a časový počátek nejsou v hashi.

**Návaznosti a ověření:** Mezistudijní audit shod, odlišný od externího adaptéru vyžadujícího 100 bodů. Stejný tvar neprokazuje identitu osoby.


<a id="symbol-5e6acaa82086a949"></a>

### `_dose_windows_with_l2_v2`

Identita `SYMBOL-5e6acaa82086a949`.

```python
_dose_windows_with_l2_v2(cgm_times: np.ndarray, cgm_mmol: np.ndarray, bolus_times: np.ndarray) -> np.ndarray
```

Pro každý bolus vybere body v uzavřeném [t,t+240] a původním C detektorem hledá potvrzený běh začínající ostře po t.

**Účinky, chyby a čas:** Čisté NumPy, rychle přeskočí okno bez nízkého bodu. Celých nejméně 15 minut musí být uvnitř okna; potvrzení za hranicí se nepůjčuje.

**Návaznosti a ověření:** Současný label C v2 pro veřejné M0 počty; hrany začátku a konce skutečně ověřeny.


<a id="symbol-83b587041d8f1576"></a>

### `_subject_safety_summary`

Identita `SYMBOL-83b587041d8f1576`.

```python
_subject_safety_summary(*, study: str, subject_id: str, times_ns: np.ndarray, cgm_mgdl: np.ndarray, bolus_units: np.ndarray, carbs_g: np.ndarray) -> tuple[dict, list[dict], list[tuple[str, tuple[str, str, str]]]]
```

Seřadí pole, deduplikuje CGM/dávky, najde souvislé L2 epizody, přiřadí předchozí bolus/IOB/konflikt a zvlášť vyhodnotí čistá dávková okna C.

**Účinky, chyby a čas:** Čisté výpočty. Vrací souhrn, epizody a day fingerprints. Předchozí bolus je [start−240,start), IOB ostře >0,1/0,5 U. Kandidát nevyžaduje carbs; boundary/entry gap jsou jen diagnostické flagy.

**Návaznosti a ověření:** Jedna epizoda versus více C oken nejsou zaměnitelné počty. Původní C kontrakt i veřejný souhrn provedeny na umělé řadě.


<a id="symbol-08a9973007916e82"></a>

### `_aggregate_public_study`

Identita `SYMBOL-08a9973007916e82`.

```python
_aggregate_public_study(study: str, subject_summaries: Sequence[Mapping], episodes: Sequence[Mapping]) -> dict
```

Sečte počty subjektů/řádků/CGM/dávek, epizod, aktivního IOB, kandidátů a C příkladů jedné studie.

**Účinky, chyby a čas:** Čisté, očekává úplné schéma souhrnu. Neodstraňuje mezisubjektové duplicitní identity a neváží na osobu.

**Návaznosti a ověření:** Scanner a následná per-study podpora; část počtů vychází z epizod, jiné ze souhrnů C oken.


<a id="symbol-65fb99660f6e57b8"></a>

### `_scan_metabonet_studies_single_process`

Identita `SYMBOL-65fb99660f6e57b8`.

```python
_scan_metabonet_studies_single_process(parquet_path: Path, *, development_ids: Mapping[str, Sequence[str]]) -> tuple[dict[str, dict], list[tuple[str, tuple[str, str, str]]]]
```

Postupně načítá širší row groups, ale výpočtu předá jen vybrané development identity; slučuje jejich souvislé úseky a kontroluje kompletnost.

**Účinky, chyby a čas:** Čte Parquet, stderr a spravuje paměť; žádné soubory neukládá. Návrat již dokončeného ID nebo chybějící požadované ID vyvolá RuntimeError. Širší Arrow batch může obsahovat i nevybrané řádky, outcomes se jim nevyhodnotí.

**Návaznosti a ověření:** Alternativní scanner; main používá omezené worker dávky. Proveden na syntetickém Parquet a porovnán s batch variantou.


<a id="symbol-c095d7abd2c687b5"></a>

### `_scan_metabonet_studies_single_process.flush`

Identita `SYMBOL-c095d7abd2c687b5`.

```python
flush() -> None
```

Uzavře nasbíranou osobu, spočte její souhrn, připojí epizody/fingerprinty, zaznamená dokončení a vyprázdní chunks.

**Účinky, chyby a čas:** Mění uzavřený stav scanneru, případně stderr pro první/stou osobu. Žádný FS zápis.

**Návaznosti a ověření:** Vnořený krok nutný i po posledním batchi; může spotřebovat paměť celé jedné osoby.


<a id="symbol-d4b7e5099473f9a7"></a>

### `_scan_metabonet_subject_batch`

Identita `SYMBOL-d4b7e5099473f9a7`.

```python
_scan_metabonet_subject_batch(parquet_path: str, study: str, subject_ids: tuple[str, ...]) -> tuple[dict, list[tuple[str, tuple[str, str, str]]]]
```

Pomocí Arrow predicate načte vybranou studii a nejvýše předanou sadu ID, po souvislých úsecích vyhodnotí každou osobu.

**Účinky, chyby a čas:** Čtení Parquet, bez procesního spuštění v těle. Nesouvislé nebo chybějící ID vyvolá RuntimeError. Výstup je agregát a fingerprinty, ne surové dávky.

**Návaznosti a ověření:** Worker vstup do produkčního výzkumného scanneru; zde proveden přímo v hlídaném procesu na umělém souboru.


<a id="symbol-85239bb310739d33"></a>

### `_scan_metabonet_subject_batch.flush`

Identita `SYMBOL-85239bb310739d33`.

```python
flush() -> None
```

Spojí pole jedné osoby, zavolá původní safety souhrn, připojí výsledky a vyčistí chunks.

**Účinky, chyby a čas:** Mění lokální uzavřený stav, bez I/O.

**Návaznosti a ověření:** Stejná epizodová logika jako jednoprocesová alternativa; nespouští model.


<a id="symbol-6cd7dfa1b6d809bb"></a>

### `_merge_public_aggregates`

Identita `SYMBOL-6cd7dfa1b6d809bb`.

```python
_merge_public_aggregates(study: str, values: Sequence[Mapping]) -> dict
```

Sečte číselná pole a sjednocené vnořené počítací klíče partial agregátů jedné studie.

**Účinky, chyby a čas:** Čisté, prázdný seznam RuntimeError. Očekává kompatibilní schéma, převádí hodnoty na int; nejde o obecné slučování libovolného JSON.

**Návaznosti a ověření:** Výsledek několika 32osobových batchů; nespojuje různé studie pro bránu.


<a id="symbol-25e5517941aca489"></a>

### `_scan_metabonet_studies`

Identita `SYMBOL-25e5517941aca489`.

```python
_scan_metabonet_studies(parquet_path: Path, *, development_ids: Mapping[str, Sequence[str]]) -> tuple[dict[str, dict], list[tuple[str, tuple[str, str, str]]]]
```

Pro každou z pěti studií dávkuje ID po 32, sekvenčně zadává práci do jednoho workeru a po každém tasku proces obnoví.

**Účinky, chyby a čas:** ProcessPoolExecutor max_workers=1, max_tasks_per_child=1; čtení, stderr a procesy. Chyba workeru přes result propaguje. V dokumentačním běhu se procesy nespouštěly.

**Návaznosti a ověření:** Omezení paměti Arrow na Windows. Oddělení procesu nemění definici epizody, role ani ID; skutečný multiprocess provoz neověřen.


<a id="symbol-ab0cf7f88c85b889"></a>

### `_azt1d_file`

Identita `SYMBOL-ab0cf7f88c85b889`.

```python
_azt1d_file(tabular_root: Path, subject_key: str) -> Path
```

Z konce klíče osoby po pomlčce vezme celé číslo a sestaví CGM Records/Subject N/Subject N.csv.

**Účinky, chyby a čas:** Čisté, vadný formát ValueError/IndexError.

**Návaznosti a ověření:** Přímý AZT scanner; nepoužívá glob přes jiné osoby.


<a id="symbol-e4d7e777a4cfc4b4"></a>

### `_scan_azt1d`

Identita `SYMBOL-e4d7e777a4cfc4b4`.

```python
_scan_azt1d(tabular_root: Path, development_subject_keys: Sequence[str]) -> tuple[dict, list[tuple[str, tuple[str, str, str]]]]
```

Načte CSV pouze předaných development osob, převede časy a čtyři číselná pole, potom použije společný veřejný safety souhrn.

**Účinky, chyby a čas:** Čtení souborů; nulu přes or math.nan převádí na NaN. Nezpracovává bazální sloupec ani samostatně neporovnává CSV s archivem.

**Návaznosti a ověření:** Přímý AZT safety zdroj odlišný od plného meal adaptéru. Main hashuje archiv, což samo nedokládá obsahovou shodu této načtené CSV cesty.


<a id="symbol-98f3c7702cf10349"></a>

### `_merge_personal_runs`

Identita `SYMBOL-98f3c7702cf10349`.

```python
_merge_personal_runs(values: Sequence[dict]) -> list[dict]
```

Seřadí běhy a slučuje časově se dotýkající/překrývající intervaly do komponent; sjednotí zdroje/session a sečte body.

**Účinky, chyby a čas:** Čisté vůči vstupním položkám, vytvoří vlastní sety. Délka je krajní konec−začátek; počet bodů z více senzorů není deduplikovaný počet časů.

**Návaznosti a ověření:** Osobní unikátní epizody mají jiný význam než dávkové labely nebo počet senzorových běhů.


<a id="symbol-0ed18587c3b54d27"></a>

### `_merge_personal_runs.lambda#1`

Identita `SYMBOL-0ed18587c3b54d27`.

```python
lambda row
```

Řadí dle start_dt a end_dt.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické slučování osobních senzorových intervalů.


<a id="symbol-aa71991ec003bbad"></a>

### `_personal_activity_steps`

Identita `SYMBOL-aa71991ec003bbad`.

```python
_personal_activity_steps(activity_rows: Sequence[tuple[datetime, datetime, float]], at: datetime) -> float | None
```

V posledních 120 min včetně hran vybere časově dostupné čítače kroků a sčítá jen nezáporné přírůstky mezi sousedy; reset nezačne záporným přírůstkem.

**Účinky, chyby a čas:** Čisté, při méně dvou hodnotách None. Helper sám nesortuje ani neodděluje zdroje, očekává připravený vstup.

**Návaznosti a ověření:** Proxy aktivity, hlavní práh >=500 a citlivost 250/500/1000. Není záznam workoutu ani zátěžový model.


<a id="symbol-ab0080ab4f995757"></a>

### `_personal_source_conflict`

Identita `SYMBOL-ab0080ab4f995757`.

```python
_personal_source_conflict(episode: Mapping, contract: CgmDataContract) -> tuple[bool, float | None]
```

V okolí epizody ±10 min porovná všechny různé source_family/session dvojice s rozdílem času <=5 min; vrátí konflikt při max rozdílu >1 mmol/l.

**Účinky, chyby a čas:** Čisté, kvadratická práce. Jediný zdroj nebo žádná vhodná dvojice vrátí False,None, nikoli doloženou shodu. Používá celý předaný kontrakt, nikoli jen původní development výřez.

**Návaznosti a ověření:** Současná RS01 zahrnuje i druhý senzor, který nízkou epizodu nepotvrdil. Hrany, normální druhý senzor a neznámá větev skutečně testovány.


<a id="symbol-47e3f691a9c544cd"></a>

### `_personal_accepted_segmented_rows`

Identita `SYMBOL-47e3f691a9c544cd`.

```python
_personal_accepted_segmented_rows(personal, development_ids: set[str])
```

Nad development action IDs vyhodnotí segmentovanou variantu se třemi rekonstrukcemi a vrátí přijaté akce s L2 přesně True.

**Účinky, chyby a čas:** Čisté výpočty, znovu sestaví CGM kontrakt. Používá celý osobní zdroj pro features, vlastní outcome omezí varianta.

**Návaznosti a ověření:** Propojení nynějších meal-action labelů s unikátními osobními epizodami; nepřepisuje label podle denního souhrnu.


<a id="symbol-56d08903fc48c73a"></a>

### `_audit_personal`

Identita `SYMBOL-56d08903fc48c73a`.

```python
_audit_personal(export_dir: Path, offline_carbs: Path, prior_split: Mapping) -> tuple[dict, dict]
```

Zachová prior cutoff, omezí CGM/dávky/jídla na čas ostře před cutoff−30 min, spojí senzorové L2 běhy a přidá bolus, IOB, kroky, noc a konflikty.

**Účinky, chyby a čas:** Čte CSV; hlavičku řeší main. Garmin realtime soubor a první insulin coverage interval jsou očekávané. IOB zde vždy globální Fiasp, bez per-dose subtype a ingestu. Primární kontext volí v pořadí jídlo, nespojená korekce, aktivita, noc, jiné.

**Návaznosti a ověření:** Celé tělo provedeno nad náhradním osobním objektem a vymyšlenými CSV s původním M0 helperem. Neznámá shoda senzorů může zůstat kandidátem. Pevné F1 srovnání 7 není nový počet.


<a id="symbol-2313558c91c80860"></a>

### `_duplicate_day_report`

Identita `SYMBOL-2313558c91c80860`.

```python
_duplicate_day_report(values: Sequence[tuple[str, tuple[str, str, str]]]) -> dict
```

Porovná každý fingerprint s prvním původem, shody různých studií tokenizuje a deduplikuje po digestu a dvojici osob; uloží nejvýše 100 položek.

**Účinky, chyby a čas:** Čisté. Klíč nezahrnuje datum, nejde o počet všech párů dnů ani všech párových kombinací mezi mnoha osobami. První původ ovlivňuje reprezentaci.

**Návaznosti a ověření:** Diagnostika přesných tvarových shod, ne důkaz disjunktních identit nebo právo spojit studie pro bránu.


<a id="symbol-faf05ad5106e5d4a"></a>

### `_audit_public`

Identita `SYMBOL-faf05ad5106e5d4a`.

```python
_audit_public(*, metabonet_path: Path, metabonet_source_sha: str, metabonet_splits: Mapping[str, Mapping], azt1d_root: Path, azt1d_split: Mapping) -> dict
```

Spojí přímý AZT a pět MetaboNet studií, přidá jejich policy, vynuluje S2 kandidáty IOBP2 a vyhodnotí podporu >=20 samostatně v každé studii.

**Účinky, chyby a čas:** Čtení a worker procesy přes delegaci; audit zde jako celek nespouštěn. IOBP2 původní počet uchová odděleně, surveillance ani ostatní C počty automaticky nevynuluje. Parametr metabonet_source_sha se v těle nepoužije.

**Návaznosti a ověření:** Součet je pouze inventář, nikoli pooled gate. Ohio a MetaboNet kopie AZT jsou vyloučené; seznam licencí je metadata, ne doklad vyřízeného přístupu.


<a id="symbol-9eaaf898b2dbc452"></a>

### `_report_markdown`

Identita `SYMBOL-9eaaf898b2dbc452`.

```python
_report_markdown(report: Mapping) -> str
```

Vykreslí osobní a veřejné počty, gap diagnostiku, licence a návrh oddělených surveillance/dose-relevant vrstev.

**Účinky, chyby a čas:** Čistý renderer, vyžaduje úplné reportové schéma. Některé metodické návrhy jsou text, nikoli změna kontraktu nebo schválení.

**Návaznosti a ověření:** Staticky celý přečten; nezařazovat navrženou větev mezi automaticky aktivované produktové funkce.


<a id="symbol-7ce3952047415801"></a>

### `main`

Identita `SYMBOL-7ce3952047415801`.

```python
main() -> int
```

Ověří osobní hlavičku/prior, provede osobní audit, případně skončí personal-only výpisem; jinak vytvoří veřejné role, audit, report/split/manifest a čtyři atomické výstupy.

**Účinky, chyby a čas:** Čte soubory a spouští worker procesy, bez modelu a DB zápisu. Personal-only vypíše i detailní časy osobních epizod. Výchozí cíle repo/docs, datum konstantní, sada není transakce, vrací 0 po dokončení i bez dostatečné podpory.

**Návaznosti a ověření:** V dokumentačním běhu nespouštěno; 62 kontrol helperů/scannerů nad umělými daty a jasně vymezený osobní test. Manifest soubor sám neschvaluje klinické využití.
