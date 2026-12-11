# Reference testů dohledu V5

[Reference](../README.md) · [Výklad scénářů a nosičů](../../vyvoj/testy-dohledu-v5.md)

76 explicitních karet celého testového souboru; deset z nich popisuje definice, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód, a zůstávají jen kvůli stabilním odkazům. Současný zdroj 18. října 2026, bez nového spuštění sad. Vložený JS nosič je seskupen se zdůvodněním ve výkladu; jeho callbacky nejsou vydávány za nově inventarizované Python symboly.

## Modul `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py`

<a id="symbol-d46cacc969e5a551"></a>
### `_iso`

**ID:** `SYMBOL-d46cacc969e5a551` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:55`

```python
_iso(moment: datetime) -> str
```

Formátuje čas do testové potvrzenky v UTC.

**Vstupy, výsledek, účinky a meze:** moment.astimezone(UTC).strftime s přesností sekund a koncovým Z. Mikrosekundy zahazuje; naive datetime by astimezone vyložil v místním pásmu prostředí. Žádný zápis. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-fb96367d1c2b87b8"></a>
### `_nas_potvrzenka`

**ID:** `SYMBOL-fb96367d1c2b87b8` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:83`

```python
_nas_potvrzenka(tmp_path: Path, kdy: datetime=PONDELI_OK) -> Path
```

Zapíše syntetickou potvrzenku kopie na NAS.

**Vstupy, výsledek, účinky a meze:** Do tmp_path/nas_copy_status.json přepíše UTF8 JSON: finished_at z _iso(kdy), default pondělí 21.9.2:25 UTC; testové mount/fstype/dest, source_age_hours0, db_bytes12583314, uploads_bytes4479407, model_registry_bytes0, copied3/skipped0. Vrací Path, neprovádí kopírování ani nekontroluje formát skutečné zálohy. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-200e3e3ebdb6eb76"></a>
### `_denik`

**ID:** `SYMBOL-200e3e3ebdb6eb76` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:106`

```python
_denik(tmp_path: Path, *, pocet: int, kdy: datetime | None, chyba: str='NAS je plný') -> Path
```

Zapíše syntetický deník selhání kopie.

**Vstupy, výsledek, účinky a meze:** Přepíše nas_copy_failures.json s consecutive=pocet,last_error=chyba(default NAS je plný),script backup-to-nas.sh; failed_at pouze při nenull kdy. Nevaliduje počet nebo pořadí časů; IO chyba propaguje. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-6b8c41730f7d9b4b"></a>
### `_nas`

**ID:** `SYMBOL-6b8c41730f7d9b4b` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:116`

```python
_nas(tmp_path: Path, denik: Path | None, now: datetime) -> dict
```

Přečte připravenou potvrzenku a deník přes původní read_status.

**Vstupy, výsledek, účinky a meze:** Před každým voláním znovu zapíše defaultní pondělní potvrzenku, předá stale_after_hours52, now a failures_path. Log_path je textová cesta ve výsledku, nikoli potvrzení čtení skutečného logu. Vrací status dict. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-4998be9a6be09947"></a>
### `test_secops17_selhani_novejsi_nez_cerstva_potvrzenka_je_HNED_selhalo`

**ID:** `SYMBOL-4998be9a6be09947` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:126`

```python
test_secops17_selhani_novejsi_nez_cerstva_potvrzenka_je_HNED_selhalo(tmp_path)
```

Požaduje viditelný stav novějšího selhání i nad čerstvou potvrzenkou.

**Vstupy, výsledek, účinky a meze:** Pondělní úspěch a úterní jeden neúspěch, úterý 6:00 UTC: error/failing,count 1; label obsahuje SELHAL, je 28h stará ve skutečném textu s mezerami,NAS je plný a žádné složené závorky. Posuzuje připravený JSON, nikoli skutečný NAS. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-661fdba00bd108ea"></a>
### `test_secops17_selhani_starsi_nez_potvrzenka_zustava_fresh`

**ID:** `SYMBOL-661fdba00bd108ea` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:140`

```python
test_secops17_selhani_starsi_nez_potvrzenka_zustava_fresh(tmp_path)
```

Nechává úspěch přebít starší záznam selhání.

**Vstupy, výsledek, účinky a meze:** Počet 3,failed_at dvě hodiny před pondělním úspěchem, kontrola v úterý ráno; state ok a reason fresh. Nezkouší shodné časové razítko. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-3257546b722bed58"></a>
### `test_secops17_selhani_bez_razitka_nad_cerstvou_potvrzenkou_se_netvrdi`

**ID:** `SYMBOL-3257546b722bed58` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:152`

```python
test_secops17_selhani_bez_razitka_nad_cerstvou_potvrzenkou_se_netvrdi(tmp_path)
```

Nepřisuzuje nečasovanému deníku přednost před potvrzenkou.

**Vstupy, výsledek, účinky a meze:** consecutive 2 bez failed_at, čerstvá pondělní potvrzenka; assert jen state ok. Nekontroluje reason nebo přesný text. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-d5fe55b8cb56a675"></a>
### `test_secops17_snapshot_kopie_na_NAS_neprebarvi_selhani_na_nevime`

**ID:** `SYMBOL-d5fe55b8cb56a675` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:159`

```python
test_secops17_snapshot_kopie_na_NAS_neprebarvi_selhani_na_nevime(tmp_path)
```

Sleduje chybu kopie přes agregovaný snapshot.

**Vstupy, výsledek, účinky a meze:** Ostatní statusové cesty jsou synteticky chybějící, NAS má úspěch a novější selhání. backup_nas musí mít error/failing a mechanism push. Nevykresluje /system navzdory širšímu historickému komentáři. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-a72f5f8604c7d4b7"></a>
### `test_secops17_text_do_telefonu_u_failing_rika_SELHALA_ne_NEVIME`

**ID:** `SYMBOL-a72f5f8604c7d4b7` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:176`

```python
test_secops17_text_do_telefonu_u_failing_rika_SELHALA_ne_NEVIME()
```

Porovnává znění definic chyby NAS a serverové zálohy.

**Vstupy, výsledek, účinky a meze:** Připravený reason failing,count 2,last_error a age 48.6h. NAS message musí obsahovat SELHALA,2× a chybu, bez NEVÍME; server message pouze SELHALA bez NEVÍME. Neodesílá zprávu a neověřuje celý serverový text. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-3639c8f7218881d5"></a>
### `test_secops17_pripominka_failing_se_da_zformatovat`

**ID:** `SYMBOL-3639c8f7218881d5` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:194`

```python
test_secops17_pripominka_failing_se_da_zformatovat()
```

Hlídá, že složené závorky v chybě nerozbijí formát připomínky.

**Vstupy, výsledek, účinky a meze:** Pro obě definice se vstupem last_error rsync {x} zavolá reminder.format(hours="3"). Úspěch znamená absenci výjimky, ne konkrétní výsledný text. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-fed84d5abdc76859"></a>
### `_BackendKlid`

**ID:** `SYMBOL-fed84d5abdc76859` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:202`

```python
_BackendKlid()
```

Zastoupí backend bez dalších aktivních problémů.

**Vstupy, výsledek, účinky a meze:** Synchronní login/get/get_patient_ops; vrací minimální testové struktury, aby sledovaný scénář mohl vyhodnotit potvrzenky záloh. Není úplným modelem API. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-004a0ddcba769e65"></a>
### `_BackendKlid.login`

**ID:** `SYMBOL-004a0ddcba769e65` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:205`

```python
login(self, username, password)
```

Vrátí zástupné credentials.

**Vstupy, výsledek, účinky a meze:** Ignoruje username/password a vrátí BackendCredentials(jwt,refresh); bez sítě. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-2f45d9ad622131ad"></a>
### `_BackendKlid.get`

**ID:** `SYMBOL-2f45d9ad622131ad` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:208`

```python
get(self, endpoint, token, *, window=None)
```

Vrátí stejnou prázdnou ok odpověď pro každý endpoint.

**Vstupy, výsledek, účinky a meze:** Ignoruje endpoint,token,window; dict state ok/data{}. Neověřuje rozdíly kontraktů. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-0649053c3f40c31b"></a>
### `_BackendKlid.get_patient_ops`

**ID:** `SYMBOL-0649053c3f40c31b` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:211`

```python
get_patient_ops(self, token)
```

Vrátí prázdný platně označený pacientský řez.

**Vstupy, výsledek, účinky a meze:** State ok,contract patient-ops-v1,patients[],worst_state ok,counts{}; token ignoruje. Žádná skutečná osoba. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-fc48834dbd6c729e"></a>
### `_hlidac`

**ID:** `SYMBOL-fc48834dbd6c729e` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:218`

```python
_hlidac(reader, sent, cas)
```

Sestaví hlídač s vloženým čtenářem záloh a řízeným časem.

**Vstupy, výsledek, účinky a meze:** Fake backend, RAM sender, now z cas[ted], backup_reader=reader, interval 1s a připomínka 3h. Credentials i URL slouží testu. Konstrukce sama nespouští cyklus. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-6c904350463e1a6f"></a>
### `_hlidac.sender`

**ID:** `SYMBOL-6c904350463e1a6f` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:219`

```python
sender(url, payload)
```

Zachytí odesílaný payload v seznamu.

**Vstupy, výsledek, účinky a meze:** Async append bez kopie, URL ignoruje, bez síťové komunikace. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-be989bca0ff3ef0c"></a>
### `_hlidac.lambda#1`

**ID:** `SYMBOL-be989bca0ff3ef0c` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:231`

```python
lambda
```

Dodá právě nastavený čas scénáře.

**Vstupy, výsledek, účinky a meze:** Čte cas[ted] při každém vyhodnocení, nikoli při konstrukci. Chybějící klíč způsobí KeyError. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-47bdcf8ded7d7304"></a>
### `_snap`

**ID:** `SYMBOL-47bdcf8ded7d7304` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:236`

```python
_snap(tmp_path: Path, denik: Path | None, now: datetime, potvrzenka_kdy: datetime=PONDELI_OK)
```

Připraví souhrn statusů pro callback hlídače.

**Vstupy, výsledek, účinky a meze:** Zapíše NAS potvrzenku podle potvrzenka_kdy(default pondělí), ostatní cesty jsou chybějící. Předá now a deník do snapshot; každé volání má souborový vedlejší účinek přípravy potvrzenky. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-1d816a7f6b0638be"></a>
### `_o_nas`

**ID:** `SYMBOL-1d816a7f6b0638be` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:248`

```python
_o_nas(sent)
```

Filtruje payloady přesně komponenty backup_nas.

**Vstupy, výsledek, účinky a meze:** Vrací nový seznam původních objektů; chybný tvar nebo chybějící component nezachycuje. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-951165aaed5836dc"></a>
### `test_secops17_Q24_prvni_selhani_do_telefonu_NEJDE`

**ID:** `SYMBOL-951165aaed5836dc` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:252`

```python
test_secops17_Q24_prvni_selhani_do_telefonu_NEJDE(tmp_path)
```

Požaduje žádnou NAS událost po jednom čerstvém selhání.

**Vstupy, výsledek, účinky a meze:** Jeden neúspěch od úterý, dva cykly v úterý ráno a o4h později. _o_nas je prázdné, tedy ani critical ani recovery. Kontroluje zachycené payloady, ne telefon. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-846beaeae9968db4"></a>
### `test_secops17_Q24_prvni_selhani_do_telefonu_NEJDE.lambda#1`

**ID:** `SYMBOL-846beaeae9968db4` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:258`

```python
lambda
```

Dodá hlídači souhrn potvrzenek pro právě řízený cyklus.

**Vstupy, výsledek, účinky a meze:** _snap(tmp_path,denik,cas[ted]) s výchozí pondělní potvrzenkou. Volání deleguje na helper, který pokaždé přepíše syntetickou potvrzenku; není čistým čtením cache. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-67c3743139b5f12c"></a>
### `test_secops17_Q24_druhe_selhani_za_sebou_jde_do_telefonu`

**ID:** `SYMBOL-67c3743139b5f12c` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:265`

```python
test_secops17_Q24_druhe_selhani_za_sebou_jde_do_telefonu(tmp_path)
```

Požaduje událost při druhém selhání pod prahem stáří.

**Vstupy, výsledek, účinky a meze:** První úterní cyklus s count 1, přepis stejného souboru na count 2/středa, posun na středu ráno. NAS severity přesně critical, message SELHALA a2×. Nečeká skutečné dvě noci. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-e2a8f12dd173357a"></a>
### `test_secops17_Q24_druhe_selhani_za_sebou_jde_do_telefonu.lambda#1`

**ID:** `SYMBOL-e2a8f12dd173357a` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:271`

```python
lambda
```

Dodá hlídači souhrn potvrzenek pro právě řízený cyklus.

**Vstupy, výsledek, účinky a meze:** _snap(tmp_path,denik,cas[ted]); stejná cesta deníku obsahuje po přepisu novější count 2. Volání deleguje na helper, který pokaždé přepíše syntetickou potvrzenku; není čistým čtením cache. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-b09b287c07d53cdb"></a>
### `test_secops17_Q24_po_52_h_jde_do_telefonu_i_po_jednom_selhani`

**ID:** `SYMBOL-b09b287c07d53cdb` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:283`

```python
test_secops17_Q24_po_52_h_jde_do_telefonu_i_po_jednom_selhani(tmp_path)
```

Požaduje hlášení staré kopie s jedním doloženým selháním.

**Vstupy, výsledek, účinky a meze:** Čas 60h po pondělní potvrzence, neúspěch před 2h,count 1; jediná critical se SELHALA bez NEVÍME. Přes název netestuje přesnou hranu 52h. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-e288ce0582a35462"></a>
### `test_secops17_Q24_po_52_h_jde_do_telefonu_i_po_jednom_selhani.lambda#1`

**ID:** `SYMBOL-e288ce0582a35462` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:290`

```python
lambda
```

Dodá hlídači souhrn potvrzenek pro právě řízený cyklus.

**Vstupy, výsledek, účinky a meze:** _snap(tmp_path,denik,cas[ted]) s časem 60h po úspěchu. Volání deleguje na helper, který pokaždé přepíše syntetickou potvrzenku; není čistým čtením cache. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-d76329a98b517bc1"></a>
### `test_secops17_Q24_zestarla_potvrzenka_bez_deniku_BUDI_dal`

**ID:** `SYMBOL-d76329a98b517bc1` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:298`

```python
test_secops17_Q24_zestarla_potvrzenka_bez_deniku_BUDI_dal(tmp_path)
```

Zachovává kritickou událost bez doložené čerstvé kopie.

**Vstupy, výsledek, účinky a meze:** Čas 60h po potvrzence a žádný deník; NAS má jedinou critical s NEVÍME. Nezkouší přesnou 52h hranici ani fyzické probuzení. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-4716d1c41c47f622"></a>
### `test_secops17_Q24_zestarla_potvrzenka_bez_deniku_BUDI_dal.lambda#1`

**ID:** `SYMBOL-4716d1c41c47f622` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:304`

```python
lambda
```

Dodá hlídači souhrn potvrzenek pro právě řízený cyklus.

**Vstupy, výsledek, účinky a meze:** _snap(tmp_path,None,cas[ted]); žádný deník selhání. Volání deleguje na helper, který pokaždé přepíše syntetickou potvrzenku; není čistým čtením cache. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-57873d12b253753c"></a>
### `test_secops17_po_uspechu_prijde_zotaveni`

**ID:** `SYMBOL-57873d12b253753c` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:311`

```python
test_secops17_po_uspechu_prijde_zotaveni(tmp_path)
```

Požaduje recovery po nové potvrzence a vynulování deníku.

**Vstupy, výsledek, účinky a meze:** Začne dvěma selháními ve středu, pak nastaví novou čtvrteční potvrzenku, přepíše deník na ok_at/consecutive0/prázdnou chybu a čas 1h po úspěchu. NAS severity critical/recovery. Oba doklady úspěchu připravuje test sám. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-7da665149a43f804"></a>
### `test_secops17_po_uspechu_prijde_zotaveni.lambda#1`

**ID:** `SYMBOL-7da665149a43f804` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:318`

```python
lambda
```

Dodá hlídači souhrn potvrzenek pro právě řízený cyklus.

**Vstupy, výsledek, účinky a meze:** _snap(tmp_path,denik,cas[ted],stav[potvrzenka]); oba časy čte dynamicky po změně dict. Volání deleguje na helper, který pokaždé přepíše syntetickou potvrzenku; není čistým čtením cache. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-71ad2f5c8ebd6fb0"></a>
### `test_secops17_karta_na_system_ukaze_selhani_hned`

**ID:** `SYMBOL-71ad2f5c8ebd6fb0` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:332`

```python
test_secops17_karta_na_system_ukaze_selhani_hned(tmp_path)
```

Sleduje text chyby přes testové přihlášení a HTML systému.

**Vstupy, výsledek, účinky a meze:** Zapíše potvrzenku před 1h a selhání před 10min dle aktuálního UTC, vytvoří DashboardSettings (od RUN9d s `nas_copy_card=True`, aby se karta kopie záloh na NAS vykreslila) a app s FakeApiClient. TestClient GET login, regex CSRF, POST se syntetickou identitou a Origin má 303; následné /system HTML obsahuje mount chybu a POSLEDNÍ POKUS SELHAL. Neassertuje status finálního GET ani barvu. Tento test by běžně importoval main a spustil app lifespan; zde se neprováděl. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-c35733aa12009707"></a>
### `_hlidac_s_vypadkem`

**ID:** `SYMBOL-c35733aa12009707` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:379`

```python
_hlidac_s_vypadkem(reader, sent, cas, ha)
```

Sestaví variantu hlídače s přepínatelnou chybou odesílání.

**Vstupy, výsledek, účinky a meze:** Stejné fake služby a nastavení jako _hlidac, sender čte sdílené ha[bezi]; reader může být None. Funkce neprovádí samotný cyklus. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-801a02be4a27c13c"></a>
### `_hlidac_s_vypadkem.sender`

**ID:** `SYMBOL-801a02be4a27c13c` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:380`

```python
sender(url, payload)
```

Vyhodí nebo zachytí payload podle testového přepínače.

**Vstupy, výsledek, účinky a meze:** Při false ha[bezi] OSError, jinak append do sent bez kopie. URL ignoruje; nezapisuje samostatný seznam neúspěšných pokusů. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-e62e777f7795cb6b"></a>
### `_hlidac_s_vypadkem.lambda#1`

**ID:** `SYMBOL-e62e777f7795cb6b` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:394`

```python
lambda
```

Předá aktuální hodnotu řízeného času.

**Vstupy, výsledek, účinky a meze:** Vrací cas[ted], změna dict mezi cykly je okamžitě viditelná. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-800d6719e72fad01"></a>
### `test_p13_pripominka_pri_vypadku_HA_se_zkusi_znovu`

**ID:** `SYMBOL-800d6719e72fad01` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:399`

```python
test_p13_pripominka_pri_vypadku_HA_se_zkusi_znovu(tmp_path)
```

Požaduje retry nedoručené připomínky v dalším cyklu.

**Vstupy, výsledek, účinky a meze:** 60h stará potvrzenka bez deníku; první critical uspěje, po3h1min sender selže, po dalších 5min uspěje. NAS sent severity přesně critical/reminder. Neověřuje skutečné čekání, doručení ani počet síťových pokusů. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-ac1147256e5f01ed"></a>
### `test_p13_pripominka_pri_vypadku_HA_se_zkusi_znovu.lambda#1`

**ID:** `SYMBOL-ac1147256e5f01ed` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:406`

```python
lambda
```

Dodá hlídači souhrn potvrzenek pro právě řízený cyklus.

**Vstupy, výsledek, účinky a meze:** _snap(tmp_path,None,cas[ted]) s60h starou potvrzenkou a řízeným posunem hodin. Volání deleguje na helper, který pokaždé přepíše syntetickou potvrzenku; není čistým čtením cache. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-07850478ac350aa1"></a>
### `test_p13_souhrn_chyb_pri_vypadku_HA_zustane_ve_fronte`

**ID:** `SYMBOL-07850478ac350aa1` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:417`

```python
test_p13_souhrn_chyb_pri_vypadku_HA_zustane_ve_fronte(tmp_path)
```

Chrání čekající souhrn chyby po selhání odesílače.

**Vstupy, výsledek, účinky a meze:** Přímo vloží server:ValueError do soukromé _error_pending, volá _flush_error_notice při vypnutém HA a požaduje zachování klíče. Po 5min a úspěšném senderu právě jedna message s klíčem a prázdná fronta. Obchází skutečný sběr chyb a run_cycle. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-2d29656c5de69a7d"></a>
### `_brana_potvrzenka`

**ID:** `SYMBOL-2d29656c5de69a7d` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:442`

```python
_brana_potvrzenka(tmp_path: Path, *, pred_hodinami: float, **prepis) -> Path
```

Zapíše modelový výsledek plné testovací brány.

**Vstupy, výsledek, účinky a meze:** Čas TED_BRANA minus pred_hodinami převede do pevného UTC+2, nikoli dynamické Europe/Prague zóny. JSON obsahuje syntetický commit, režim plna, zelená true,kód 0,proslo 2987,padlo/chyb0,preskoceno43,sesbirano3030,trvalo731s,cervene[]; prepis může přepsat libovolné pole. Soubor není důkaz skutečného běhu. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-5feca2900584ce79"></a>
### `_brana_denik`

**ID:** `SYMBOL-5feca2900584ce79` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:466`

```python
_brana_denik(tmp_path: Path, *, kdy: datetime, pocet: int=1, chyba: str) -> Path
```

Zapíše modelový neúspěch noční brány.

**Vstupy, výsledek, účinky a meze:** UTF8 JSON failed_at z _iso(kdy), consecutive default 1,last_error povinné,script nightly-full-gate.sh. Přepíše test_gate_failures.json a vrátí Path, bez spuštění brány. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-d166696832dc2e6a"></a>
### `test_ux04_uspech_pred_24_5_h_a_timeout_dnes_je_SELHALO`

**ID:** `SYMBOL-d166696832dc2e6a` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:479`

```python
test_ux04_uspech_pred_24_5_h_a_timeout_dnes_je_SELHALO(tmp_path)
```

Požaduje přednost novějšího nedokončeného pokusu před úspěchem brány.

**Vstupy, výsledek, účinky a meze:** Potvrzenka před 24.5h a timeout deník před 1h; read_test_gate_status musí být error/failing a label obsahovat timeout,24.5 h,2987. Zkušební timeout 5400s je jen text, žádný proces se zde neukončuje. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-aa88b64d0daae0e0"></a>
### `test_ux04_selhani_starsi_nez_potvrzenka_nechava_zelenou`

**ID:** `SYMBOL-aa88b64d0daae0e0` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:499`

```python
test_ux04_selhani_starsi_nez_potvrzenka_nechava_zelenou(tmp_path)
```

Požaduje fresh pro úspěch novější než neúspěch.

**Vstupy, výsledek, účinky a meze:** Potvrzenka před 2h,deník před 30h; state ok/reason fresh. Nezkouší shodné časy. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-cf579906f1e029ff"></a>
### `test_ux04_novejsi_selhani_prebije_i_cervenou`

**ID:** `SYMBOL-cf579906f1e029ff` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:509`

```python
test_ux04_novejsi_selhani_prebije_i_cervenou(tmp_path)
```

Zachová poslední nedokončený pokus vedle starého červeného výsledku.

**Vstupy, výsledek, účinky a meze:** Potvrzenka před 20h se zelena false/padlo2, deník před 1h docker neběží. Výsledek error/failing, label lower obsahuje červen. Neznamená běh skutečného Dockeru. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-627b7a032fecfbc3"></a>
### `_spust_dashboard_js`

**ID:** `SYMBOL-627b7a032fecfbc3` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:581`

```python
_spust_dashboard_js(tmp_path: Path, **vstup) -> dict
```

Připraví a spustí původní dashboard.js nad minimální náhradou DOM.

**Vstupy, výsledek, účinky a meze:** Hledá node/nodejs předem pomocí shutil.which; chybějící runtime explicitně pytest.fail, ne skip. Zapíše harness.js a vstup.json do tmp_path, sloučí default script/policy s možností přepsání přes vstup; subprocess timeout 30s, returncode0, parse stdout JSON. VM má jen vybrané dokumentové objekty a nečinné časovače/storage; není plný browser. Vložené JavaScript callbacky jsou společně popsány v kapitole a logické jednotce. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-07f666b51d7820b9"></a>
### `_dny`

**ID:** `SYMBOL-07f666b51d7820b9` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:596`

```python
_dny(start: datetime, pocet: int, **hodnoty) -> list[dict]
```

Vytvoří denní syntetické body časové řady.

**Vstupy, výsledek, účinky a meze:** Pocet položek s as_of=(start+i dnů).strftime datum a rozbalenými hodnoty. Hodnoty mohou přepsat i as_of, vnořené objekty sdílí; záporný/0 počet dává prázdný list. Časové pásmo se nepřevádí. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-83a76d434da3a4c6"></a>
### `test_secops16_chybejici_MAE_neni_minus_100_procent`

**ID:** `SYMBOL-83a76d434da3a4c6` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:603`

```python
test_secops16_chybejici_MAE_neni_minus_100_procent(tmp_path)
```

Odmítá falešné zlepšení při chybějícím druhém okně.

**Vstupy, výsledek, účinky a meze:** 7dnů MAE1.8/paired40 a7dnů obě None; delta MAE better lower. Výstup nesmí mít 100 ani trend-good, text přesně nedostatek předchozího okna. Nehodnotí skutečnou přesnost modelu. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-5e6287c52af5aafc"></a>
### `test_secops16_chybejici_paired_count_neni_prestal_parovat`

**ID:** `SYMBOL-5e6287c52af5aafc` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:619`

```python
test_secops16_chybejici_paired_count_neni_prestal_parovat(tmp_path)
```

Nedělá poruchu z chybějícího počtu párování.

**Vstupy, výsledek, účinky a meze:** 7dnů paired 40 a7dnů None; platform string nesmí obsahovat state-error. Není požadována konkrétní náhradní třída nebo text. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-e8e560bdabd1eba4"></a>
### `test_secops16_skutecna_nula_se_porad_pocita`

**ID:** `SYMBOL-e8e560bdabd1eba4` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:629`

```python
test_secops16_skutecna_nula_se_porad_pocita(tmp_path)
```

Odlišuje skutečnou nulu párování od None.

**Vstupy, výsledek, účinky a meze:** 7dnů paired 40 a7dnů0; platform obsahuje state-error. Neověřuje živý ingest nebo příčinu nuly. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-040165c8690bb1db"></a>
### `test_secops16_ciselna_zmena_se_porad_ukaze`

**ID:** `SYMBOL-040165c8690bb1db` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:638`

```python
test_secops16_ciselna_zmena_se_porad_ukaze(tmp_path)
```

Kontroluje číselnou změnu dvou úplných oken.

**Vstupy, výsledek, účinky a meze:** 7dnů MAE2.0 a7dnů1.5,better lower; delta text obsahuje -25.0 % a třídu trend-good. Výsledek testové aritmetiky není klinickou validací predikce. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-df51c87312e6131d"></a>
### `_roadmapa`

**ID:** `SYMBOL-df51c87312e6131d` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:654`

```python
_roadmapa(html: str) -> str
```

Vyřízne část HTML podle přesného nadpisu.

**Vstupy, výsledek, účinky a meze:** Od prvního 🧠 Personalizační platforma do prvního následujícího \</section>, bez koncového tagu. Používá str.index, při chybějícím markeru ValueError; není HTML parser. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-5367700c68dbc3f7"></a>
### `test_ux05_neaktivni_planovane_karty_nemaji_varovny_stav`

**ID:** `SYMBOL-5367700c68dbc3f7` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:659`

```python
test_ux05_neaktivni_planovane_karty_nemaji_varovny_stav(admin_client)
```

Požaduje nealarmující stavy tří plánovaných karet.

**Vstupy, výsledek, účinky a meze:** GET / přes admin_client, výřez _roadmapa, regex přesné class status-badge state-*. Právě 3 nalezené stavy a prázdný průnik s WARNING_STATES. Neassertuje HTTP status nebo kompletní DOM. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-5c96db52b15c6eb2"></a>
### `test_ux05_platforma_jen_s_neaktivnimi_kartami_je_v_poradku`

**ID:** `SYMBOL-5c96db52b15c6eb2` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:668`

```python
test_ux05_platforma_jen_s_neaktivnimi_kartami_je_v_poradku(admin_client, tmp_path)
```

Kontroluje agregaci stavů plánovaných karet v JS náhradě.

**Vstupy, výsledek, účinky a meze:** Z HTML výřezu získá badge stavy, předá je do Node harnessu. Platform musí být přesně platform-status state-ok; test sám neassertuje počet 3 (to dělá sousední test). Žádný skutečný browser. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-b175e95e14388b1b"></a>
### `test_ux05_aktivni_karta_je_porad_ok`

**ID:** `SYMBOL-b175e95e14388b1b` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:676`

```python
test_ux05_aktivni_karta_je_porad_ok(admin_client, fake_api)
```

Rozlišuje aktivované a neaktivované testové karty.

**Vstupy, výsledek, účinky a meze:** Fake overview.instrumentation readiness true,per_user_models2,training_queue false. Regex v roadmapě má 3 stavy a právě 2 ok. Neověřuje reálné trénování nebo připravenost modelů. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-7e88f326fb13eff6"></a>
### `test_ux06_nula_prokazanych_a_4_nevime_NEPOSLE_zotaveni`

**ID:** `SYMBOL-7e88f326fb13eff6` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:703`

```python
test_ux06_nula_prokazanych_a_4_nevime_NEPOSLE_zotaveni()
```

Neprohlašuje úplné obnovení souhlasů při neznámých účtech.

**Vstupy, výsledek, účinky a meze:** Importovaná fixture nejprve 3 prokázané chybějící souhlasy, potom 0 a nevime 4 po dva cykly. Jen critical a interní _critical[CONSENT_COLLECTION_COMPONENT] stále true. Nečte skutečnou evidenci souhlasů. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-793701f76830414a"></a>
### `test_ux06_skutecna_nula_i_bez_nevime_zotaveni_posle`

**ID:** `SYMBOL-793701f76830414a` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:717`

```python
test_ux06_skutecna_nula_i_bez_nevime_zotaveni_posle()
```

Požaduje recovery až při nule problémů i neznámých.

**Vstupy, výsledek, účinky a meze:** Tři cykly nad připravenými souhrny 3/chybi3 →0/nevime4 →0/nevime0. Filtrované severity přesně critical/recovery. Jde o metadata fixture, ne právní nebo pacientské potvrzení. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-dce7cd62fcae300e"></a>
### `test_ux06_prokazany_sber_bez_souhlasu_budi_i_s_nevime`

**ID:** `SYMBOL-dce7cd62fcae300e` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:729`

```python
test_ux06_prokazany_sber_bez_souhlasu_budi_i_s_nevime()
```

Nenechá neznámé účty skrýt doložený problém jiného účtu.

**Vstupy, výsledek, účinky a meze:** Připravený souhrn 1/chybi1/nevime4, jeden cyklus a jediná consent critical. Fyzický zvuk nebo přenos neověřuje. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-c5c6b860c1f2ef7c"></a>
### `test_ux06_dlazdice_s_nevime_neukaze_zelenou`

**ID:** `SYMBOL-c5c6b860c1f2ef7c` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:737`

```python
test_ux06_dlazdice_s_nevime_neukaze_zelenou(admin_client, fake_api)
```

Požaduje text neúplného ověření v testovém HTML.

**Vstupy, výsledek, účinky a meze:** Fake /accounts-consents s0/nevime4; stránka nesmí obsahovat NADPIS_OK ani NADPIS_POPLACH, musí mít Ověření souhlasů není úplné. Neověřuje barevný render nebo stav každého účtu. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-a5e233ad992cf16d"></a>
### `test_ux06_dlazdice_s_nulou_a_bez_nevime_je_zelena`

**ID:** `SYMBOL-a5e233ad992cf16d` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:746`

```python
test_ux06_dlazdice_s_nulou_a_bez_nevime_je_zelena(admin_client, fake_api)
```

Požaduje kladný nadpis při úplném nulovém souhrnu.

**Vstupy, výsledek, účinky a meze:** Fake souhrn 0/nevime0; HTML obsahuje NADPIS_OK a neobsahuje text neúplného ověření. Samotnou zelenou barvu test neměří. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-fcc3cbfbe22af9a9"></a>
### `_cert`

**ID:** `SYMBOL-fcc3cbfbe22af9a9` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:760`

```python
_cert(tmp_path: Path, **pole) -> Path
```

Zapíše syntetickou potvrzenku certifikátu s možností vynechání polí.

**Vstupy, výsledek, účinky a meze:** Default finished_at hodinu před TED_CERT, pevné host/not_after,days_left42,issuer a verify_ok true. Přepis pole hodnotou Ellipsis je smaže; ostatní vloží. Přepíše cert_status.json a vrátí Path. Údaje se neodvozují z navštíveného certifikátu a nejsou jeho aktuální platností. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-cb6b284739d2c24c"></a>
### `test_ops02_prazdny_vydavatel_neni_OK`

**ID:** `SYMBOL-cb6b284739d2c24c` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:779`

```python
test_ops02_prazdny_vydavatel_neni_OK(tmp_path, vydavatel)
```

Odmítá kladný status při chybějícím vydavateli.

**Vstupy, výsledek, účinky a meze:** Parametrizace prázdný string,None,Ellipsis(odstranění klíče). read_cert_status má unknown/no_issuer a label bez {. Neprovádí TLS handshake. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-f3e75fe8a8d0dea2"></a>
### `test_ops02_neovereny_retez_nebo_hostname_je_PROBLEM`

**ID:** `SYMBOL-f3e75fe8a8d0dea2` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:787`

```python
test_ops02_neovereny_retez_nebo_hostname_je_PROBLEM(tmp_path)
```

Požaduje chybu podle záporného výsledku ověření potvrzenky.

**Vstupy, výsledek, účinky a meze:** verify_ok false a verify_code řetězec 62; status error/verify_failed. Samotný hostname nebo řetěz certifikátu zde neověřuje. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-304e8175ab8d11a2"></a>
### `test_ops02_potvrzenka_bez_vysledku_overeni_je_NEVIME`

**ID:** `SYMBOL-304e8175ab8d11a2` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:794`

```python
test_ops02_potvrzenka_bez_vysledku_overeni_je_NEVIME(tmp_path)
```

Rozlišuje chybějící výsledek ověření od úspěchu.

**Vstupy, výsledek, účinky a meze:** Ellipsis odstraní verify_ok; status unknown/no_verify. Není to skutečné starší nasazení skriptu. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-791d0e62f9c98f91"></a>
### `test_ops02_dochazejici_certifikat_prebije_nevime`

**ID:** `SYMBOL-791d0e62f9c98f91` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:801`

```python
test_ops02_dochazejici_certifikat_prebije_nevime(tmp_path)
```

Požaduje přednost blízké expirace před neznámým ověřením.

**Vstupy, výsledek, účinky a meze:** days_left10 a chybějící verify_ok; status error/expiring_soon. Nekontroluje přesný hraniční počet dnů ani rozpor days_left/not_after. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-3d3a73c4ca403559"></a>
### `test_ops02_overeny_certifikat_je_OK`

**ID:** `SYMBOL-3d3a73c4ca403559` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:808`

```python
test_ops02_overeny_certifikat_je_OK(tmp_path)
```

Požaduje ok pro úplnou kladnou testovou potvrzenku.

**Vstupy, výsledek, účinky a meze:** Původní read_cert_status nad defaultním _cert, pevný TED_CERT; state ok a verify_ok is True. Žádné čtení certifikátu ze sítě. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-796e9df1e6212054"></a>
### `test_ops02_neovereny_cert_ma_text_do_telefonu`

**ID:** `SYMBOL-796e9df1e6212054` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:814`

```python
test_ops02_neovereny_cert_ma_text_do_telefonu()
```

Hlídá slovní vysvětlení neověřeného certifikátu.

**Vstupy, výsledek, účinky a meze:** Lokálně importuje cert_definition, předá reason verify_failed a požaduje podřetězec ověř v lower message. Neodesílá nic do telefonu. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-800efa3743dd76cd"></a>
### `_volny_port`

**ID:** `SYMBOL-800efa3743dd76cd` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-69e2f77d4f9cf37d"></a>
### `_vyrob_ca_a_server`

**ID:** `SYMBOL-69e2f77d4f9cf37d` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-6e270f3a53b86257"></a>
### `_vyrob_ca_a_server.o`

**ID:** `SYMBOL-6e270f3a53b86257` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-a6d5a339b66287c1"></a>
### `tls_server`

**ID:** `SYMBOL-a6d5a339b66287c1` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-7c85d1fae662e9aa"></a>
### `_spust_cert_skript`

**ID:** `SYMBOL-7c85d1fae662e9aa` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-9b4ebf98136338df"></a>
### `test_ops02_skript_overeni_projde_pro_spravny_host_a_duveryhodnou_CA`

**ID:** `SYMBOL-9b4ebf98136338df` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-db1c017c6919ee33"></a>
### `test_ops02_skript_cizi_hostname_neprojde`

**ID:** `SYMBOL-db1c017c6919ee33` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-256deeffa872fe9d"></a>
### `test_ops02_skript_neduveryhodny_retez_neprojde`

**ID:** `SYMBOL-256deeffa872fe9d` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-50ade37169094bed"></a>
### `test_ops02_skript_se_pta_JEDNIM_spojenim`

**ID:** `SYMBOL-50ade37169094bed` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-c67bc941e5657123"></a>
### `test_v3_18_widget_1_18_0_je_znama_zavada`

**ID:** `SYMBOL-c67bc941e5657123` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:840`

```python
test_v3_18_widget_1_18_0_je_znama_zavada()
```

Hlídá řádkový verdikt widgetu 1.18.0.

**Vstupy, výsledek, účinky a meze:** widget_version_verdict(1.18.0,None) má known_issue a v note ztrác. Nezkouší skutečnou ztrátu vzorků v aktivitě. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-bf3e62a9f9913471"></a>
### `test_v3_18_apk_1_4_0_az_1_6_1_je_znama_zavada`

**ID:** `SYMBOL-bf3e62a9f9913471` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:848`

```python
test_v3_18_apk_1_4_0_az_1_6_1_je_znama_zavada(verze)
```

Kontroluje čtyři historické APK se známou závadou.

**Vstupy, výsledek, účinky a meze:** Parametry 1.4.0,1.5.0,1.6.0,1.6.1 s buildem+1 mají known_issue a note AUD-03/alarm/1.7.0. Proti historickému cíli 1.15.0 musí needs_update true. Není zkouška skutečných alarmů těchto APK. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-bcf75e178f7e5509"></a>
### `test_v3_18_ostatni_verze_se_NEMENI`

**ID:** `SYMBOL-bcf75e178f7e5509` · **Umístění:** `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py:866`

```python
test_v3_18_ostatni_verze_se_NEMENI(tabulka, verze)
```

Rozlišuje současné očekávání vybraných APK a widgetů.

**Vstupy, výsledek, účinky a meze:** Parametrizované app 1.7.0/1.12.1/1.14.0 nyní musí mít known_issue a K-U11-1; widget 1.22.0/1.23.0/1.24.0/1.17.0 stále older_ok. Název se NEMENI ani starý docstring nejsou tvrzením dnešní neměnnosti APK. Nezobecňuje na všechny starší verze. Statický přezkum; původní test ani helper se při tvorbě dokumentace nespouštěly.

**Souvislosti:** [Scénáře V5 a jejich meze](../../vyvoj/testy-dohledu-v5.md), [provozní potvrzenky](../../technika/dohled-provozni-potvrzenky.md), [hlídač](../../technika/dohled-hlidac.md).

<a id="symbol-43c9269cdb64bfd1"></a>
### `test_v3_18_brana_g4c_zustava_zelena`

**ID:** `SYMBOL-43c9269cdb64bfd1` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_dohled_v5_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

