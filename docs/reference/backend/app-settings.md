# Uložení a čtení celého objektu nastavení

[Reference backendu](../README.md) · [Souvislosti obnovy](../../technika/obnova-nastaveni.md) · [Postup uživatele](../../uzivatel/obnova-nastaveni.md) · [API](../../api/app-settings.md)

Každá níže uvedená položka byla vyložena po přečtení celého souboru. Pozice řádků se vztahují k dokumentovanému snímku; stabilní identitu nese SYMBOL. Přímá volání z inventury jsou vyhledávací pomůcka, nikoli důkaz vyřešeného dynamického volání.

Mobilní služba má 93 izolovaných kontrol původního Dartu s výslovnými náhradami Dio, preferencí a trezoru. Banner a serverové soubory jsou při tvorbě dokumentace ověřené čtením, bez spuštění Flutteru, HTTP a databáze.

## Modul `backend/repositories/user_app_settings_repo.py`

<a id="symbol-2c59be017d13ced5"></a>
### `UserAppSettingsRepository`

**ID:** `SYMBOL-2c59be017d13ced5` · **Umístění:** `backend/repositories/user_app_settings_repo.py:12`

```python
UserAppSettingsRepository()
```

Soustreďuje SQL jednoho JSON objektu nastavení na účet.

Vlastní předanou session, nikoli transakční commit. Model má jedinečný user_id; široký blob nemá po polích merge.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-754257a33a39e171"></a>
### `UserAppSettingsRepository.__init__`

**ID:** `SYMBOL-754257a33a39e171` · **Umístění:** `backend/repositories/user_app_settings_repo.py:15`

```python
__init__(self, db: AsyncSession) -> None
```

Uloží AsyncSession dodanou handlerem.

Nevytváří připojení ani neprovádí čtení při konstrukci.

**Návaznost:** Součást soukromé operace UserAppSettingsRepository. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-9420a641acf7228d"></a>
### `UserAppSettingsRepository.get_by_user`

**ID:** `SYMBOL-9420a641acf7228d` · **Umístění:** `backend/repositories/user_app_settings_repo.py:18`

```python
get_by_user(self, user_id: int) -> Optional[UserAppSettings]
```

Vyhledá řádek podle přesného user_id.

Vrátí jeden UserAppSettings nebo None přes scalar_one_or_none; nekontroluje oprávnění, ta dodává handler. Více výsledků či DB chyba se šíří.

**Návaznost:** Součást soukromé operace UserAppSettingsRepository. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-d31b6d85dbdd29ca"></a>
### `UserAppSettingsRepository.upsert`

**ID:** `SYMBOL-d31b6d85dbdd29ca` · **Umístění:** `backend/repositories/user_app_settings_repo.py:24`

```python
upsert(self, user_id: int, settings: dict) -> UserAppSettings
```

V existujícím řádku nahradí celý settings objekt, jinak vytvoří nový pro daný účet.

V obou větvích flush a refresh, commit až v routeru. Nezadané staré klíče při nahrazení zmizí; žádný version/ETag compare. Současné vytvoření může narazit na unique a nemá zde retry.

**Návaznost:** Součást soukromé operace UserAppSettingsRepository. Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.


## Modul `backend/routers/app_settings.py`

<a id="symbol-081207d80af47133"></a>

### `put_app_settings`

**ID:** `SYMBOL-081207d80af47133` · **Zdroj:** `backend/routers/app_settings.py:30` · SHA-256 `78b21bb29e1bd91c4caa0bac27846794f860b516cb46cfa33b08ac14384b5ab6`.

```python
put_app_settings(body: AppSettingsUpdate, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> AppSettingsRead
```

**Účel:** Uloží celý zrcadlený objekt nastavení vlastníka a označí původ jeho případné historie.

**Vstupy:** AppSettingsUpdate.settings, request-scoped AsyncSession a ověřený current_user.

**Výsledek:** AppSettingsRead po upsert, commitu a refreshi.

**Postup:** Před původní repository cestou nastaví db.info[profile_history_source]=api_app_settings. Dále upsertuje current_user.id/body.settings, commitne a obnoví objekt; nejde o PATCH.

**Vedlejší účinky:** Ukládá aktuální JSON a globálně registrovaný ORM hook může při flush přidat jeho top-level historické změny. Štítek se v tomto handleru z info znovu nemaže.

**Chyby a meze:** Chyby DB/validace se zde nově neobalují; zachytávač historie není univerzální záruka úspěchu pozdějšího flush. user_id se nepřebírá z těla.

**Návaznosti:** API /app-settings, mobilní záloha nastavení a modelový K9 listener.

**Čas a souběh:** Původní requestová transakční posloupnost se nezměnila; není zde vlastní verze pro zabránění přepsání souběžného celého JSON.

**Ověření:** Současný zdroj a změněné návaznosti byly staticky porovnány 25. října 2026. Původní vykonané kontroly mají vlastní otisk a rozsah; nový přírůstek nebyl spuštěn.

<a id="symbol-816c28d310f81cbf"></a>
### `get_app_settings`

**ID:** `SYMBOL-816c28d310f81cbf` · **Umístění:** `backend/routers/app_settings.py:50`

```python
get_app_settings(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> AppSettingsRead
```

Vrátí uložený objekt a čas změny pro přihlášený účet.

Chybějící řádek znamená 404 detail app_settings_not_found; existující prázdný objekt vrací 200. Nemění uložené hodnoty ani neporovnává nastavení telefonu.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.


## Modul `backend/schemas/app_settings.py`

<a id="symbol-f7fdfc3d75491ca7"></a>
### `AppSettingsUpdate`

**ID:** `SYMBOL-f7fdfc3d75491ca7` · **Umístění:** `backend/schemas/app_settings.py:4`

```python
AppSettingsUpdate(BaseModel)
```

Vyžaduje kořenové pole settings jako slovník.

Neobsahuje whitelist klíčů, validaci prahů, délky mapy ani vnořených typů. Prázdný objekt je platné nahrazení; None/chybějící pole nejsou slovník. Zdravotní správnost čísel nedokládá.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

<a id="symbol-b52d1858b88d55e9"></a>
### `AppSettingsRead`

**ID:** `SYMBOL-b52d1858b88d55e9` · **Umístění:** `backend/schemas/app_settings.py:13`

```python
AppSettingsRead(BaseModel)
```

Přenáší settings a updated_at s časovou zónou.

from_attributes dovoluje čtení atributů ORM. Model neudává revision ID ani počet obnovených položek telefonu.

**Návaznost:** Konkrétní volající a hranice dat vysvětluje [modulový průchod](../../technika/obnova-nastaveni.md).

**Ověření:** Úplné čtení modulu a statické ověření návazností; tento symbol nebyl samostatně spuštěn.

Aktuální zdrojové snímky přezkoumané 25. října 2026: `backend/routers/app_settings.py` SHA-256 `78b21bb29e1bd91c4caa0bac27846794f860b516cb46cfa33b08ac14384b5ab6`. Původní vykonané důkazy si zachovávají vlastní otisk a časový rozsah.
