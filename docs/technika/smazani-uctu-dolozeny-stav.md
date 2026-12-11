# Smazání účtu — doložený technický tok

Uživatelský postup je v [uživatelské kapitole](../uzivatel/smazani-uctu-dolozeny-stav.md), hlavní symboly v [mobilní referenci](../reference/mobile/smazani-uctu-dolozeny-stav.md) a širší kontext exportu a práv subjektu údajů v [Moje data](vlastni-data.md).

## Vstup do funkce

Uživatel otevře **Nastavení → Moje data**. Dlaždice v nastavení naviguje na `/my-data`, router sestaví `MyDataPage` a dlaždice `my_data_delete_account` volá `_MyDataPageState._deleteAccount`.

## Co se děje před hlavním varováním

Tok nejprve best-effort nabídne odvolání darování dat, pokud je klient darování zaregistrovaný. Potom si stránka zapamatuje právě existující názvy souborů odložené záchrany Syai a zavolá `nabidnoutExportKarantenyPredSmazanim`.

Tato nabídka nepočítá všechny neodeslané záznamy aktuálního účtu. Řeší karanténu z jiného serveru a zachycené soubory `zachrana_*` Syai. Hodnoty Syai přičítá v zobrazeném souhrnu ke glykémiím, nikoli jako samostatnou frontu. Nabízí návrat, pokračování nebo uložení do souboru; uložení karanténu neuvolní ani nesmaže. Když databáze není k dispozici nebo čtení selže, tok pokračuje bez samostatného stavu „nevíme“.

## Hlavní varování a potvrzení

`_DeleteWarningDialog` zobrazuje čtyři obecné skupiny dopadů: alarmy a upozornění, historii, podklady pro lékaře a naučené dávkování. Doporučuje samostatný export na obrazovce Moje data. Dialog nemá vstupní datový souhrn, počty neodeslaných záznamů, explicitní neznámý stav ani přímé tlačítko pro ZIP nebo uložení všech neodeslaných dat.

Další dialog vyžaduje potvrzovací slovo `SMAZAT` a neprázdné heslo. Mobil potom posílá `DELETE /api/v1/account` s `confirm: true` a heslem.

## Serverový výmaz

Endpoint používá aktuálně přihlášeného uživatele, rate limit a znovuověření hesla. Registr `OWNED_TABLES` má 62 položek; 61 z nich je určeno k hard delete. `audit_logs` se nemažou a po smazání uživatele zůstávají anonymizované. Řádek `users` se maže až po položkách registru.

Server před databázovým mazáním připraví uživatelské soubory v koši, databázovou transakci potvrdí atomicky a fyzický úklid souborů provádí až po commitu. Neúspěšný úklid může zůstat pending. Součástí toku je také tombstone proti obnovení subjektu, výmaz de-identifikovaných artefaktů, externí deník výmazu a úklid odchozí složky darování.

Mobil z odpovědi čte pouze `total_rows` a `files_deleted`. Nečte `files_cleanup_pending` ani další aditivní pole odpovědi, takže úspěšná hláška sama nedokládá okamžitě nulový počet serverových reziduí.

## Lokální úklid po serverovém úspěchu

Po úspěšném serverovém výmazu stránka volá `purgeLocalAccountData`; případnou chybu celého volání zachytí a pokračuje k odhlášení a přechodu na `/login`. Purge postupně zastavuje pollery, maže lokální CGM přihlašovací údaje, sync kurzory, nečitelné záložní databáze v karanténě, exportní cache, autentizační tokeny a cookies, lokální fotografie, Garmin token a cache záměrů wearables.

`AppDatabase.wipeAllHealthData` maže jedenáct vyjmenovaných tabulek: glykémie, dávky inzulínu, události jídel, jídla, kategorie jídel, záchranné události, tlak, HbA1c, váhu, aplikační logy a sync frontu. Záměrně nemaže karanténní tabulku z jiného serveru.

Po purge stránka smaže pouze názvy Syai záchran zachycené před potvrzením. Soubor vzniklý později v seznamu není. Tato cesta také nevolá `AccountSwitchCleanup.smazOsobniNastaveni`, a proto z ní nelze dovodit smazání každého osobního preference klíče. Jednotlivé kroky jsou převážně best-effort a chyba může zanechat lokální reziduum, i když serverový účet už neexistuje.

## Samostatný export

ZIP je samostatná akce na obrazovce Moje data, nikoli tlačítko hlavního varování. Zdroj dokládá otevření systémového povrchu pro sdílení nebo uložení; nedokládá, že uživatel soubor skutečně uložil mimo aplikaci.
