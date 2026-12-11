# Reference mobilu: smazání účtu

Souvislý technický tok je v [technické kapitole](../../technika/smazani-uctu-dolozeny-stav.md), postup pro uživatele v [uživatelské kapitole](../../uzivatel/smazani-uctu-dolozeny-stav.md) a širší implementace obrazovky v [Moje data — implementace](moje-data-obrazovka.md).

## Navigace a volající

- `SettingsPage`: dlaždice `settings_my_data_tile` volá `context.push('/my-data')`.
- `app_router.dart`: route `/my-data` sestaví `MyDataPage`.
- `MyDataPage`: dlaždice `my_data_delete_account` volá `_MyDataPageState._deleteAccount`.

## `_MyDataPageState._deleteAccount`

Řídí celý uživatelský tok. Po best-effort kroku darování zachytí aktuální názvy Syai záchran, nabídne export karantény/Syai, zobrazí `_DeleteWarningDialog`, vyžádá potvrzovací slovo a heslo a volá `DataSubjectApiClient.deleteAccount`. Lokální purge a smazání zachyceného seznamu Syai spouští až po úspěchu serveru.

## `nabidnoutExportKarantenyPredSmazanim`

Bez dostupné databáze nebo při chybě čtení vrací `true` a pokračuje bez textu „nevíme“. Při nalezené karanténě nebo záchraně Syai nabídne návrat, pokračování nebo export. Syai přičte do kategorie glykémií. Export volá `showExportKaranteny` s `uvolnit: false`, takže sám karanténu neuvolní ani nesmaže.

## `_DeleteWarningDialog.build`

Vykreslí čtyři obecné kategorie ztráty a doporučení k samostatnému exportu. Vrací pouze boolean rozhodnutí pokračovat nebo se vrátit. Nemá datový souhrn, počty, explicitní neznámý stav ani přímé exportní akce.

## `DataSubjectApiClient.deleteAccount`

Posílá `DELETE /api/v1/account` s `confirm: true` a heslem. Z odpovědi parsuje jen `total_rows` a `files_deleted`.

## `AuthRepositoryImpl.purgeLocalAccountData`

Skládá explicitní lokální úklidové kroky. `AppDatabase.wipeAllHealthData` maže jedenáct tabulek a záměrně vynechává in-DB karanténu. Purge nevolá `AccountSwitchCleanup.smazOsobniNastaveni`. Mnoho kroků zachytává chyby samostatně; `smazExporty` a následný `_forceCleanup` nejsou uvnitř purge obalené společným lokálním `try/catch`, ale volající `_deleteAccount` zachytí selhání purge jako celku.

## `DataSubjectService.hard_delete`

Serverový tok zpracuje 61 hard-delete položek registru, řádek uživatele smaže poslední a `audit_logs` ponechá anonymizované. Databázový commit předchází fyzickému dočištění souborů; pending stav souborů mobil neparsuje.
