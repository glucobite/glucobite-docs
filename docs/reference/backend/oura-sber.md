# Oura: plánovač, řízení synchronizace a podmíněný endpoint

[Reference](../README.md) · [Průchod a časové meze](../../technika/oura-synchronizace.md) · [API](../../api/oura-synchronizace.md)

Dvanáct definic wearable plánovače a hlavní tělo sync služby: třináct karet. Původních 107 kontrol má zachovaný rozsah; vybraný endpoint je nyní v úplné referenci routeru. Všechny interní načítací helpery a živý poskytovatel nejsou tímto souhrnem pokryti.

## Modul `backend/tasks/wearables_sync.py`

<a id="symbol-f874c3a65ce713ef"></a>
### `_oura_rows_written`

**ID:** `SYMBOL-f874c3a65ce713ef` · **Umístění:** `backend/tasks/wearables_sync.py:100`

```python
_oura_rows_written(res: dict) -> int
```

Sečte kladné celočíselné počty ve čtyřech známých kategoriích Oury.

**Vstupy, výsledek, účinky a meze:** Sleep, readiness, heartrate a spo2; bool, float, text, None, záporné a nulové hodnoty nepřičte. Jiné klíče ignoruje. Vrátí součet bez dotazu. U starší odpovědi bez latest_measurement_at je tento počet náhradním důkazem pokroku, ne počtem různých osob či nových měřicích časů.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-bc343c041f74df81"></a>
### `_parse_watermark`

**ID:** `SYMBOL-bc343c041f74df81` · **Umístění:** `backend/tasks/wearables_sync.py:110`

```python
_parse_watermark(value) -> datetime | None
```

Převede čas nejnovějšího Oura měření z datetime nebo ISO textu.

**Vstupy, výsledek, účinky a meze:** Textové Z nahradí +00:00; neplatný text nebo jiný typ vrátí None. Datetime bez pásma opatří UTC, přítomné pásmo zachová. Neposuzuje stáří ani budoucnost. Naivní čas se zde nevykládá v pásmu pacienta.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-f450c625d711aa4d"></a>
### `_oura_made_progress`

**ID:** `SYMBOL-f450c625d711aa4d` · **Umístění:** `backend/tasks/wearables_sync.py:123`

```python
_oura_made_progress(user_id: int, res: dict) -> bool
```

Rozhodne, zda se posunul nejvyšší známý čas měření Oury.

**Vstupy, výsledek, účinky a meze:** Chybí-li celý klíč latest_measurement_at, použije kladný součet řádků. Přítomný null či neplatný čas je False i s kladnými počty. První platný watermark je True, byť starý; další jen při přísném posunu dopředu. Nižší čas nepřepíše maximum. Platný posun nevyžaduje současně kladné counts ani status completed. Stav je jen v paměti procesu.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-b36a9fbb8af24e3f"></a>
### `_check_oura_ingest_health`

**ID:** `SYMBOL-b36a9fbb8af24e3f` · **Umístění:** `backend/tasks/wearables_sync.py:143`

```python
_check_oura_ingest_health(user_id: int, res: dict, now: datetime) -> None
```

Hlásí dlouhé období bez rozpoznaného pokroku Oura synchronizace.

**Vstupy, výsledek, účinky a meze:** Error/not_connected smaže všechny tři per-user paměti. Status skipped nic nehodnotí ani neposouvá hodiny. Pokrok nastaví čas pozorování nyní a zruší throttle; bez reference první neúspěch založí okno. Bez pokroku >=48 h hlásí error, nejdříve znovu po >=12 h. Stale_sec je doba od pozorovaného pokroku, nikoli přímé stáří latest_measurement_at. Restart ztrácí paměť a zakládá nové okno.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-33dfbf67e706cb37"></a>
### `classify_garmin_ingest`

**ID:** `SYMBOL-33dfbf67e706cb37` · **Umístění:** `backend/tasks/wearables_sync.py:210`

```python
classify_garmin_ingest(*, connected: bool, last_data: datetime | None, since: datetime | None, now: datetime) -> tuple[str, int]
```

Zařadí Garmin do stavu nepřipojený, čerstvý, starý, čekající nebo dosud bez dat.

**Vstupy, výsledek, účinky a meze:** Keyword vstupy connected, last_data, since, now. Nepřipojený vrací not_connected0. S last_data vrací ok pro int(stáří sekund)<48 h, jinak stale. Bez dat a se since vrací pending před hranicí, jinak never_arrived. Bez obou časů pending 0. Budoucí čas vede k zápornému věku a ok/pending; není zvlášť odmítnut. Datetimes musí jít vzájemně odečíst.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-b69fa571679fccb6"></a>
### `_check_garmin_ingest_health`

**ID:** `SYMBOL-b69fa571679fccb6` · **Umístění:** `backend/tasks/wearables_sync.py:231`

```python
_check_garmin_ingest_health(db, user_id: int, now: datetime) -> str | None
```

Porovná aktivní párování, databázovou kotvu měření a ping hodinek.

**Vstupy, výsledek, účinky a meze:** Připojení a časy dodá společný registr Garminu. Nepřipojený či zdravý/pending stav maže throttle. Stale/never_arrived loguje nejvýše jednou za 12 h; až při logování čte max last_seen_at neodvolaných garmin_ciq tokenů daného účtu. Watch_pinging vyžaduje ping mladší než 48 h, rovnost už nestačí. Ping nerozhoduje o čerstvosti metrik. Vrací stav; chybu zachytí nadřazená uživatelská obálka.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-eaf863848b448b48"></a>
### `_sync_user_oura`

**ID:** `SYMBOL-eaf863848b448b48` · **Umístění:** `backend/tasks/wearables_sync.py:273`

```python
_sync_user_oura(user_id: int, *, days_back: int, plny: bool) -> dict
```

Provede jeden pokus synchronizace Oury a předá jeho výsledek pozorovateli přísunu.

**Vstupy, výsledek, účinky a meze:** User_id je identita účtu, days_back určuje počátek datového okna, plny pouze hlasitost úspěšného logu. Ve vlastní session volá sync_oura_data s cooldown_sec=1200. Completed nebo not_connected loguje při plném průchodu jako info, při rychlém jako debug; partial a jinou error jako warning. Běžnou výjimku přemění na slovník exception/reason a zaloguje nejvýše 200 znaků textu. Potom vždy zkusí Oura watchdog s nynějším UTC; chybu pozorovatele potlačí. Vrací slovník služby nebo chybový náhradní slovník. Neaktualizuje _last_run plného wearable průchodu. CancelledError není zachycen běžným except.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-ce588b2a01df4aff"></a>
### `_sync_user_wearables`

**ID:** `SYMBOL-ce588b2a01df4aff` · **Umístění:** `backend/tasks/wearables_sync.py:322`

```python
_sync_user_wearables(user_id: int) -> None
```

Zpracuje plný průchod Oura a Garmin pro jeden účet.

**Vstupy, výsledek, účinky a meze:** Nejprve deleguje Oura se sedmidenním parametrem a plny=True. Potom ve vlastní session zkusí inkrementální Garmin agregaci, jen pokud existuje obecný šifrovací klíč; nejde o přihlášení ke Garmin cloudu. Nakonec má Garmin watchdog další vlastní session a catch. Chyba jedné větve nemusí zastavit ostatní. Na konci nastaví procesní _last_run na UTC nyní, i po zachycených chybách. Vrací None; počet přijatých měření z této značky nelze určit.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-190fef9ad83bf937"></a>
### `sync_all_wearables`

**ID:** `SYMBOL-190fef9ad83bf937` · **Umístění:** `backend/tasks/wearables_sync.py:361`

```python
sync_all_wearables() -> int
```

Vybere všechny aktivní uživatele a postupně zpracuje jejich wearable obálky.

**Vstupy, výsledek, účinky a meze:** Na rozdíl od CGM výběru nevyžaduje aktivní připojení zařízení. Předem zjišťuje souhlas pro všechny účty, bool ignoruje. Kladný processed znamená počet obálek, které nepropagovaly výjimku; jednotlivá Oura nebo Garmin větev uvnitř přesto může selhat. Uniklou chybu jednoho uživatele zachytí a pokračuje dalšími. Bez samostatného vlastníka transakce celé dávky.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-123598d4e26c268b"></a>
### `sync_oura_fast`

**ID:** `SYMBOL-123598d4e26c268b` · **Umístění:** `backend/tasks/wearables_sync.py:400`

```python
sync_oura_fast() -> int
```

Vybere účty pro krátký automatický pokus Oury bez Garminu.

**Vstupy, výsledek, účinky a meze:** SQL JOIN OuraToken a User vyžaduje oba is_active=True. Z načtených tokenů původní needs_reconnect vyřadí expiraci striktně starší než nyní minus šest hodin; rovnost i chybějící expirace projdou. ID deduplikuje množinou a seřadí. Pro každý účet postupně volá _sync_user_oura(days_back=2,plny=False). Vrací počet obálek bez uniklé výjimky, nikoliv úspěšných přenosů. Nevolá souhlasový pozorovatel, Garmin ani _last_run. Výběr je filtrem pokusů; vlastní použitelnost tokenu řeší auth služba. Dotaz a přesná hranice expirace ověřeny skutečným SQL v RAM nad minimálními sloupci.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-eb32a4fc4ed6198f"></a>
### `je_plny_tik`

**ID:** `SYMBOL-eb32a4fc4ed6198f` · **Umístění:** `backend/tasks/wearables_sync.py:444`

```python
je_plny_tik(poradi: int) -> bool
```

Určí plný průchod podle pořadového čísla pokusu smyčky.

**Vstupy, výsledek, účinky a meze:** Vrací poradi % FULL_TICK_EVERY == 0, kde FULL_TICK_EVERY=12. Nula znamená první pokus po spuštění. Funkce sama neměří čas ani úspěšnost; záporné celočíselné násobky také splní podmínku, běžný volající však čítá od nuly nahoru. Používá ji schedule_wearables_sync.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

<a id="symbol-8ff6807c640a0de0"></a>
### `schedule_wearables_sync`

**ID:** `SYMBOL-8ff6807c640a0de0` · **Umístění:** `backend/tasks/wearables_sync.py:450`

```python
schedule_wearables_sync() -> None
```

Střídá plný a rychlý wearable průchod a mezi pokusy čeká třicet minut.

**Vstupy, výsledek, účinky a meze:** Začíná poradi=0, bez úvodního čekání. Na každém pokusu spočítá plny, hned zvýší pořadí a zaznamená tick s intervalem 1800 s. Pod společným scheduler_lock spustí plný průchod pro pořadí 0,12,24…; jinak rychlou Ouru. Obsazený zámek vede k success(processed=0). Nezachycená běžná chyba dávky zapisuje error a smyčka pokračuje čekáním. Plný slot se spotřebuje i při obsazeném zámku či chybě; následující pokus není okamžitá oprava. Po práci vždy scheduler_sleep(1800), kromě propagovaného zrušení. Jde o čas práce plus čekání, nikoliv přesný rozvrh nebo záruku šesti hodin. Procesní čítač zanikne restartem; jiná instance má vlastní fázi.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

## Modul `backend/services/oura_sync_service.py`

<a id="symbol-7f89c7055a5a2351"></a>
### `sync_oura_data`

**ID:** `SYMBOL-7f89c7055a5a2351` · **Umístění:** `backend/services/oura_sync_service.py:75`

```python
sync_oura_data(db: AsyncSession, user_id: int, days_back: int=3, force: bool=False, cooldown_sec: float=DEFAULT_AUTO_COOLDOWN_SEC) -> dict
```

Řídí načtení kategorií Oury, jejich společný commit a souhrn výsledku.

**Vstupy, výsledek, účinky a meze:** Vstupy db, user_id, days_back=3, force=False a cooldown_sec=3600. Pokud force není zapnuté a procesní čas posledního dokončení je mladší než cooldown, vrací skipped bez tokenového volání; rovnost už dovolí běh, budoucí značka jej potlačí. Pro výchozích 3600 zachová reason cooldown (1h), jinak počet celých minut. Po get_valid_token bez použitelného tokenu rozliší existující řádek token_invalid proti žádnému not_connected; necommituje ani nestampuje. Z pásma uživatele určí end=today a start=end−days_back; tepové hranice deleguje do UTC. Ve společném HTTP klientu timeout 30 s postupně volá sleep, daily_sleep, readiness, heartrate a spo2, sdílí mapu spánku a množinu historických skóre. Denní sleep skóre se nepřičítá do počtu sleep. Návratové chyby helperů shromáždí; uniklá výjimka přeruší tělo. Po commit nastaví _last_sync_ts, i při všech nulových počtech nebo partial. Nejnovější čas měření načítá až potom; jeho chyba znamená warning a null. Vrací completed/partial, čtyři počty, latest_measurement_at a případnou mapu errors. Nezajišťuje per-user zámek proti souběžným nuceným voláním. Ověřeno původní řídicí tělo s řízenými pěti pomocníky; jejich interní parsing/upsert a skutečný poskytovatel nejsou tímto během nově ověřeny.

**Souvislosti:** [Srozumitelný průchod](../../technika/oura-synchronizace.md) vysvětluje rozdíl pokusu, dokončení a měření. [API](../../api/oura-synchronizace.md) vymezuje fresh a zachycení chyb. [Kontroly](../../vyvoj/overeni-dokumentace.md#overeni-u12-oura) rozlišují původní těla a řízené náhrady.

## Úplná současná reference

[Celý modul](oura-router.md). Zachované vstupy starších odkazů:

<a id="symbol-2ab3f80116553202"></a>

- [`oura_sync_if_stale`](oura-router.md#symbol-2ab3f80116553202).

[26 dalších definic provideru, tokenů a OAuth state](oura-provider-auth.md) má samostatný zdrojový přezkum. Těmto helperům se nepřipisuje dřívější řízené vykonání orchestrátoru s náhradními pomocníky; původní důkazy výše zůstávají zachované.
