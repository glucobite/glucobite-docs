# Reference pravidelného úklidu a jeho spouštěče

[Reference](../README.md) · [Pravidla uchování](../../technika/uchovani-a-uklid.md) · [Provozní postup](../../provoz/uklid-dat.md)

Vlastník: správa serverových dat a provoz. Úplný přezkum 11 funkcí Pythonu a 4 funkcí Bash. 105 kontrol původního modulu s výslovnými náhradami a paměťovým SQL, 28 kontrol původního spouštěče s náhradou Dockeru. Snímek určuje [evidence vydání](../../zmeny/vydani.md).

## Modul `backend/cleanup_tasks.py`

<a id="symbol-2013c11b1feac6ea"></a>
### `cleanup_deleted_events`

**ID:** `SYMBOL-2013c11b1feac6ea` · **Umístění:** `backend/cleanup_tasks.py:222`

```python
cleanup_deleted_events(days: int=90) -> None
```

Fyzicky odstraní dříve smazané záznamy jídel po ochranném okně.

**Vstupy, výsledek, účinky a meze:** Days je počet dní od deleted_at, výchozí 90. SQL vyžaduje nenulové deleted_at a přísné < nyní UTC − days; vlastníka neomezuje. Přesná hranice zůstává. Nula nevypíná mazání, posune hranici na nyní. Vrací None, počet ukládá do logu; vlastní session a commit. Chyba se šíří a zastaví cleanup_all.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-8d61936e47386376"></a>
### `cleanup_expired_tokens`

**ID:** `SYMBOL-8d61936e47386376` · **Umístění:** `backend/cleanup_tasks.py:240`

```python
cleanup_expired_tokens(days_grace: int=7) -> None
```

Odstraní refresh tokeny, jejichž expirace je starší než dodatečná lhůta.

**Vstupy, výsledek, účinky a meze:** Days_grace je výchozích 7 dní po expires_at. Přísná nerovnost ponechá přesnou hranici, příznak odvolání nerozhoduje. Nula znamená bez dodatečné lhůty, nikoli vypnuto. Vrací None po commitu a záznamu počtu; neobnovuje přístup a neodvolává zatím platné tokeny.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-81d1f4ce2d1cf45c"></a>
### `cleanup_app_event_log`

**ID:** `SYMBOL-81d1f4ce2d1cf45c` · **Umístění:** `backend/cleanup_tasks.py:255`

```python
cleanup_app_event_log(days: int=APP_EVENT_LOG_RETENTION_DAYS) -> None
```

Odstraní serverové doplňkové události starší než retenční okno.

**Vstupy, výsledek, účinky a meze:** Days má výchozích 90 dní. Rozhoduje created_at, nikoli klientské event_ts; platí pro všechny účty. DELETE odstraní celý payload včetně šifrované obálky. Název log nezaručuje neklinický obsah. Nula nevypíná, záporný parametr by hranici posunul do budoucnosti. Vrací None; vlastní commit, log a propagace chyb.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-43d860072b754729"></a>
### `cleanup_app_error_log`

**ID:** `SYMBOL-43d860072b754729` · **Umístění:** `backend/cleanup_tasks.py:276`

```python
cleanup_app_error_log(days: int=APP_ERROR_LOG_RETENTION_DAYS) -> None
```

Odstraní technickou diagnostiku podle času přijetí na server.

**Vstupy, výsledek, účinky a meze:** Výchozích 30 dní se porovnává s created_at, nikoli occurred_at. SQL nemá filtr zdroje, platformy ani souhlasu, proto zahrnuje i serverovou telemetrii. Celý řádek včetně šifrovaného detailu mizí. Nula není přepínač vypnutí. Vrací None a loguje počet až po commitu; chyba se šíří.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-d9c1938896cb29c5"></a>
### `cleanup_notification_log`

**ID:** `SYMBOL-d9c1938896cb29c5` · **Umístění:** `backend/cleanup_tasks.py:298`

```python
cleanup_notification_log(text_days: int=NOTIFICATION_TEXT_RETENTION_DAYS, delete_days: int=NOTIFICATION_LOG_RETENTION_DAYS) -> dict
```

Nejprve odstraní starý nadpis a tělo oznámení, poté případně celé řádky.

**Vstupy, výsledek, účinky a meze:** Text_days výchozí 365; delete_days výchozí 0, tedy celé řádky ponechat. Větve jsou aktivní jen pro kladný parametr. Čas je created_at a přísné <; title/body se mění na None jen tam, kde alespoň jeden není None. Strukturovaná pole, extra a outcome zůstávají. Jedna session a commit; obě vypnuté větve stále commitnou. Vrací text_scrubbed a rows_deleted; stejný řádek může být započten v obou. Chyby nepotlačuje.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-4b1bd05d1eaa3005"></a>
### `cleanup_garmin_realtime_readings`

**ID:** `SYMBOL-4b1bd05d1eaa3005` · **Umístění:** `backend/cleanup_tasks.py:376`

```python
cleanup_garmin_realtime_readings(days: int=GARMIN_REALTIME_RETENTION_DAYS) -> int
```

Smaže staré podrobné Garmin záznamy s odpovídajícím denním souhrnem.

**Vstupy, výsledek, účinky a meze:** Days výchozí 365; nula, None či záporné číslo vrátí 0 bez session. Vybere účty se starými řádky, hromadně zjistí pásma a pro každý účet smaže timestamp < cutoff jen při existenci souhrnu stejného účtu a místního dne v pacientově pásmu. Počítá náhradní Prahu. Existence souhrnu nekontroluje úplnost ani stáří. Součet rowcount vrací po jediném společném commitu; chybějící zóna nebo SQL/commit chyba se šíří.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-0d25dfb4f9ca0a2e"></a>
### `cleanup_garmin_ciq_samples`

**ID:** `SYMBOL-0d25dfb4f9ca0a2e` · **Umístění:** `backend/cleanup_tasks.py:438`

```python
cleanup_garmin_ciq_samples(days: int=GARMIN_CIQ_SAMPLES_RETENTION_DAYS) -> int
```

Smaže staré surové vzorky dávkového widgetového příjmu.

**Vstupy, výsledek, účinky a meze:** Výchozí 365 dní podle timestamp, přísná hranice. Nekladný nebo None parametr vrátí 0 bez databáze. Na rozdíl od realtime cesty nemá podmínku denního souhrnu. Vrací rowcount nebo 0 po commitu. Je zapojena do cleanup_all; opačná věta v docstringu není popisem aktuálního těla.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-c59be865f60e393c"></a>
### `audit_glucose_readings_growth`

**ID:** `SYMBOL-c59be865f60e393c` · **Umístění:** `backend/cleanup_tasks.py:467`

```python
audit_glucose_readings_growth(*, dry_run: bool=True) -> dict
```

Změří objem a časové složení glykémií a spočítá provozní odhad růstu.

**Vstupy, výsledek, účinky a meze:** Přijímá jen dry_run=True; False vyvolá RuntimeError před session. Pouze SELECT: počty, velikost a hypotetické počty starší než 365/730/1095 dní. Zahrnuje i mock, kalibrace a soft-delete, které zvlášť sčítá. Denní tempo round(rows_30d/30, 1); roční bajty int(tempo × 365 × total_bytes/total_rows), jen při kladných celkových hodnotách. Warn při >= 20 milionů řádků nebo >= 20 GiB. Chybu velikosti potlačí bez rollbacku; další preview může selhat. Vrací dict, nic nemaže ani necommituje.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-30d0266c3dfed830"></a>
### `cleanup_erasure_leftovers`

**ID:** `SYMBOL-30d0266c3dfed830` · **Umístění:** `backend/cleanup_tasks.py:559`

```python
cleanup_erasure_leftovers() -> dict
```

Samostatně zkusí dočistit koš smazaných účtů a nedokončený výmaz výzkumných artefaktů.

**Vstupy, výsledek, účinky a meze:** Dva helpery běží postupně v oddělených sessions a try blocích. Artefakty se commitují; koš zde explicitní commit nemá. Chyby se logují a nepropagují; obě mohou selhat a funkce vrátí prázdný dict. Artefaktový výsledek vloží do out před commitem, takže jej i po chybě commitu může vrátit a souhrnně logovat. Importy jsou před try a mohou propadnout. Detaily výběru koše řeší služba.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

**Souhrnný log:** zdroj U7 přidává ke smazano/zbylo/purged/failed také kos_neoveren. Hodnota je převzatá přes get; chybějící údaj zůstává null, není potvrzením prázdného koše. Změna logového pole byla ověřena staticky 15.10.; dřívější 133 kontrol nebylo znovu započteno. [Dostupnost](../../zmeny/vydani.md).

<a id="symbol-66e45c4e57448385"></a>
### `cleanup_all`

**ID:** `SYMBOL-66e45c4e57448385` · **Umístění:** `backend/cleanup_tasks.py:604`

```python
cleanup_all() -> None
```

Spustí pevné pořadí retenčních úloh a doplňkového dočištění.

**Vstupy, výsledek, účinky a meze:** Sedm prvních úklidů se volá bez catch; chyba přeruší další běh, dříve commitnuté úlohy zůstávají provedené. Chyba následného auditu glykémií se potlačí. Pak se volá dočištění zbytků a zapisuje cleanup.all_done. Není společná transakce, vlastní zámek, plánovač ani retry. All_done znamená dosažení konce obálky, ne úplný úspěch všech helperů. Vrací None.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-c17e6a96bd057a89"></a>
### `main`

**ID:** `SYMBOL-c17e6a96bd057a89` · **Umístění:** `backend/cleanup_tasks.py:628`

```python
main() -> None
```

Při přímém spuštění modulu počká na databázi a zavolá společný úklid.

**Vstupy, výsledek, účinky a meze:** Definuje se pouze pod __name__ == __main__, kde se nastaví debug logování a provede asyncio.run. Čeká wait_for_db před cleanup_all. Bash spouštěč přímo importuje a volá cleanup_all, takže tuto čekací a nastavovací větev neprochází.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

## Modul `scripts/cleanup.sh`

<a id="symbol-13b53aa1c9817353"></a>
### `log`

**ID:** `SYMBOL-13b53aa1c9817353` · **Umístění:** `scripts/cleanup.sh:42`

```bash
log() {
```

Zapíše zprávu s místním časem do stdout a případně do existujícího zapisovatelného logu.

**Vstupy, výsledek, účinky a meze:** První argument je text. Pokud je LOG zapisovatelný, používá tee -a; jeho selhání nahradí echo. Chybějící log nezaloží, ani když je adresář zapisovatelný. Vrací 0, takže logování nezastaví práci přes set -e. Nemá rotaci ani redakci.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-eab8e184857ef641"></a>
### `_do_logu`

**ID:** `SYMBOL-eab8e184857ef641` · **Umístění:** `scripts/cleanup.sh:80`

```bash
_do_logu() {
```

Převezme stdout a stderr procesu do logu nebo průběžného výstupu.

**Vstupy, výsledek, účinky a meze:** Čte standardní vstup. Při zapisovatelném LOG použije tee -a a při chybě cat; jinak rovnou cat. Vrací 0. Spouštěč správně čte PIPESTATUS[0], nikoli stav posledního členu roury. Pokud tee část vstupu spotřeboval před selháním, následný cat ji nemůže rekonstruovat.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-155290db32e05fdd"></a>
### `_json_text`

**ID:** `SYMBOL-155290db32e05fdd` · **Umístění:** `scripts/cleanup.sh:107`

```bash
_json_text() {
```

Připraví text pro vložení do jednoduchého JSON řetězce.

**Vstupy, výsledek, účinky a meze:** První argument očistí od řídicích znaků C0 a escapuje zpětná lomítka a uvozovky; výsledek vypíše. Nejde o redakci citlivých údajů ani obecný validátor JSON. Používá se pro last_error deníku.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.

<a id="symbol-bcbfc44302e73208"></a>
### `_denik_zapis`

**ID:** `SYMBOL-bcbfc44302e73208` · **Umístění:** `scripts/cleanup.sh:110`

```bash
_denik_zapis() {
```

Přepíše soubor posledního selhání nebo zotavení úklidu.

**Vstupy, výsledek, účinky a meze:** Argumenty jsou klíč času failed_at/ok_at, čítač consecutive a důvod. Zapisuje do existujícího zapisovatelného FAIL_FILE nebo jej vytvoří při chybějícím souboru a zapisovatelném rodiči. Doplní UTC čas a script cleanup.sh. Chybu jen loguje a vrací 0. Přepis je přímý bez atomické výměny či zámku; nejde o úplnou historii.

**Souvislosti:** [Technická kapitola](../../technika/uchovani-a-uklid.md) určuje časy, tabulky, SQL a transakce; [provozní postup](../../provoz/uklid-dat.md) propojuje spouštěč s logem a potvrzenkou. Retence, výmaz účtu a zálohy jsou různé mechanismy.
