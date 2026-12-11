# Migrace původu souhlasu, fotografií a hlášené dávky

[Technická příručka](README.md) · [Všech 12 migračních funkcí](../reference/backend/migrace-puvod-0086-0089.md) · [Start serveru](start-serveru.md) · [Nasazení](../provoz/nasazeni-backendu.md)

Řetězec **0086 → 0089** přidává čtyři nullable pole, která uchovávají odlišný původ nebo kontext záznamu. Žádná z těchto migrací starým řádkům chybějící fakt nedopočítává. Přidání databázového místa není udělení souhlasu, nahrání fotografie, potvrzení reportu ani podání inzulinu. Tento list vysvětluje aktuální zdroj, nikoli zde provedenou migraci nebo zjištěný stav databáze konkrétní instance.

Celé čtyři migrační zdroje byly staticky přečtené; v rámci dokumentace nebyl spuštěn import aplikace, Alembic, SQL, DB nebo test. Příklady níže jsou výslovně **NOT_EXECUTED**. Doložený provoz a verze komponent se posuzují [samostatně](../zmeny/vydani.md). Staré verze APK a formulace o okamžitosti v migračních komentářích nejsou dnešní zárukou prostředí nebo bezblokující změny.

## Čtyři oddělená fakta

| Revize | Cílové pole | Přidaný typ a výchozí stav | Co se nesmí zaměnit |
|---|---|---|---|
| 0086 | `user_consents.shown_locale` | `String(10)`, nullable, bez server defaultu nebo backfillu | Požadovaný `locale` a serverem zvolený jazyk katalogového textu jsou různá pole. NULL není automaticky čeština nebo důkaz konkrétního data vzniku. |
| 0087 | `meals.photo_path` | `String(500)`, nullable, bez defaultu/backfillu | Fotografie položky katalogu `meals` není fotografie zapsaného jídla `meal_events`. DB cesta není obrazový obsah ani důkaz, že soubor existuje. |
| 0088 | `report_tokens.sharing_ack_client` | `String(32)`, nullable, bez defaultu/backfillu | Klientem hlášená verze je vedle času `sharing_acknowledged_at`; není totožná s verzí backendu, ověřenou klientskou binárkou nebo novým trvalým souhlasem. |
| 0089 | `bolus_suggestions.observed_dose` | `Float`, nullable, bez defaultu/backfillu; jednotka U | Dodatečně hlášená suma se liší od přijatého plánu `actual_dose` a rozdílu `override_amount`. NULL není známých 0 U a uložená hodnota sama není nezávislým důkazem fyzické aplikace. |

Žádný z těchto čtyř upgradu nepřidává index, FK nebo CHECK. Délku řetězce/typ/NULL určuje uvedený sloupec, ale ověření povolených jazyků, pravdivosti verze, bezpečnosti cesty a správnosti hlášené dávky tento DDL nevykonává. Pravidlo „první pozorování platí“ v 0089 nevynucuje databázový trigger nebo constraint této migrace; žije ve službě.

## Jednotný mechanický postup a jeho meze

Každý modul má tři vlastní funkce. `_column_exists()` získá inspektor nad `op.get_bind()`, nejprve zjistí existenci tabulky a při jejím nenalezení vrátí False. Jinak projde reflektované sloupce pomocí `any(c["name"] == COLUMN ...)`. True znamená pouze shodu názvu; neověřuje datový typ, délku, nullable, default nebo obsah. Generátor `c` je role tohoto helperu, nikoli další vlastní funkce.

`upgrade()` při True vrátí None bez DDL. Při False zkusí jeden `ADD COLUMN` s nullable typem a komentářem. Chybějící tabulka tedy nevede k jejímu vytvoření nebo bezpečnému přeskočení: helper dá False a následný ADD potřebuje existující tabulku. Stejnojmenné pole špatného typu se naopak přeskočí bez opravy.

`downgrade()` při nenalezeném poli/tabulce vrátí None, jinak provede jeden `DROP COLUMN`. Nedělá záložní export, obnovovací UPDATE nebo zpětný výpočet z jiné tabulky. Ztracené hodnoty se po dalším upgrade nevracejí; vznikne pouze znovu nullable místo. U 0088 se tímto tělem nemaže potvrzovací čas nebo token a u 0089 se nemění přijatý plán.

| Syntetický stav katalogu | Helper | Upgrade | Downgrade |
|---|---|---|---|
| Tabulka chybí | False bez get_columns | Zkusí ADD a může selhat; tabulku nevytváří | Návrat bez DROP |
| Tabulka je, sloupec chybí | False | Přidá nullable sloupec | Návrat bez DROP |
| Tabulka i stejné jméno sloupce jsou | True | Návrat bez ověření typu | Zkusí odstranit sloupec |
| Tabulka a jméno jsou, typ/default ale nesprávný | True | Neopraví rozdíl | Stejné DROP podle jména; nikoli cílená datová obnova |

Vlastní těla jsou synchronní a nemají await, lokální commit, retry, catch nebo vlastní zámek. Kontrola a následné DDL nejsou atomická rezervace názvu. Chyby inspekce, přístupu, oprávnění nebo DDL propagují. Jejich transakční výsledek závisí na vnějším migračním a DB kontextu. Nullable ADD samo neslibuje určitou dobu provedení nebo nulové čekání na zámek.

## Registrace a kompatibilita

Alembic dynamicky vyhledává revision/down_revision v `backend/migrations/versions`; řetězec přichází z 0085 a 0090 má jako předchůdce 0089. Všechny čtyři moduly mají `branch_labels=None` a `depends_on=None`. To není číslo vydání aplikace ani doklad aplikovaného schématu. Dnešní modely mají také pole z dalších, vyšších migrací; samotný tento čtyřkrokový řetězec netvoří úplné aktuální schéma aplikace.

Standardní start serveru volá ve vlákně `command.upgrade(..., "head")` pod samostatným blokujícím advisory lockem `(4205, 0)`. V online větvi `env.py::do_run_migrations(connection)` volá `context.run_migrations()` uvnitř `context.begin_transaction()`; nejde o samostatnou lokální funkci env.py s názvem run_migrations. Tyto již připnuté stejné zdrojové smlouvy jsou převzaté, nikoli znovu vykonané. Ruční downgrade se standardním startup voláním neprovádí a souběžná ruční správa tím automaticky nezískává aplikační lock. Inspekční helpery potřebují inspektovatelný bind; přítomná offline větev env.py sama není ověřený provoz těchto helperů bez DB.

Nový ORM nebo router očekávající pole potřebuje odpovídající schéma. Správce postupuje podle [nasazení backendu](../provoz/nasazeni-backendu.md), připraví vlastní [zálohu](../provoz/zalohy.md), určí skutečný migrační uzel a po změně odděleně ověří schéma a funkční zápisy. Návrat starého image není obnova odstraněných údajů. Při částečném schématu se neprokazuje úspěch prostým posunutím čísla revize nebo slepým zopakováním těla. Tento list takový provozní průchod neprovedl.

## Návaznosti dnešních služeb

**Jazyk souhlasu:** `ConsentService.grant` odvozuje `zobrazeny_locale = pouzity_locale(locale)`, ponechává požadovaný `locale` a ukládá obě hodnoty. Katalogová funkce ořízne požadovaný řetězec a zvolí existující jazykovou položku, jinak fallback `cs`. Udělení má navíc bránu dostupného textu a případnou verzi/hash. Zde popsané DDL nezjišťuje, co uživatel skutečně přečetl na zařízení, a samo neosvědčuje právní platnost souhlasu. [Souhlasové brány](souhlasy.md) mají vlastní rozsah.

**Fotografie katalogu:** aktuální upload nejprve ověří vlastníka, omezí vstup a v pracovní větvi uloží soubor přes storage službu; až potom zapíše `MealService.set_photo_path` cestu a commitne. GET nejprve vyžaduje pravdivou `photo_path`, pak zjišťuje existenci deterministické cesty a čte soubor. DELETE souborově maže a teprve potom nastaví DB vazbu na None. Migrace 0087 žádný tento souborový krok neobsahuje. Po DROP a novém ADD se staré soubory samy nenalinkují, i kdyby ještě existovaly. Dostupnost routerů závisí také na `enable_photo_upload`; jeho skutečná hodnota se zde nečte. [Souborový tok](soubory-a-fotografie.md) a [uživatelské fotografie](../uzivatel/fotografie.md) zůstávají samostatné.

**Hlášená verze reportového klienta:** `_kdo_potvrdil` při chybějícím potvrzovacím času nebo těle vrací None. Jinak přijme řetězec, ořízne okraje a prázdný převede na None. `generate_report` ukládá výsledek spolu s potvrzovacím časem. Migrace sloupec pouze přidá; neporovnává údaj s instalací APK ani neuchovává minulým záznamům domnělou verzi. [Vydání a životní cyklus reportu](reporty.md) rozlišuje potvrzení, token a skutečné otevření odkazu.

**Dodatečně hlášená dávka:** vymezená větev `confirm_suggestion` načte vlastní návrh s `FOR UPDATE`. Teprve pokud už má `actual_dose`, rozlišuje replay bez všech tří revalidačních údajů jako pozorování. Pokud je `observed_dose` ještě None, zapíše první dodatečně hlášenou sumu a commitne; jiné pozdější číslo nepřepíše a může zalogovat konflikt. Tato aplikační politika není součástí migrace. [Potvrzení návrhu](bolus-potvrzeni-korekce.md) popisuje službu v jejím vlastním rozsahu. Reportový `_bolus_observed_summary` odlišuje chybějící pozorování od nuly; výběr volitelné F9 kategorie `bolus_suggestions` zahrnuje toto pole také, ale existence sloupce nedokládá zapnutí darování nebo konkrétní předání dat.

<a id="migrace-puvod-priklady"></a>
## Třicet dva syntetických příkladů — NEPROVEDENO

Všechny níže uvedené příklady jsou ručně odvozené a mají stav **NOT_EXECUTED**. Symbolický katalog a zástupné údaje nebyly vytvořeny v DB; neprovedl se žádný SQL nebo službový úkon.

| Příklad / revize | Syntetický vstup | Očekávání ze zdroje |
|---|---|---|
| MIG-PUVOD-01 / 0086 | {"synthetic_schema": "user_consents.shown_locale", "table_present": true, "column_present": true, "wrong_type": false, "explicit_arguments": []} | True z katalogu. |
| MIG-PUVOD-02 / 0086 | {"synthetic_schema": "user_consents.shown_locale", "table_present": true, "column_present": false, "wrong_type": false, "explicit_arguments": []} | None po jediném ADD COLUMN. |
| MIG-PUVOD-03 / 0086 | {"synthetic_schema": "user_consents.shown_locale", "table_present": true, "column_present": true, "wrong_type": false, "explicit_arguments": []} | None po jediném DROP COLUMN. |
| MIG-PUVOD-04 / 0087 | {"synthetic_schema": "meals.photo_path", "table_present": true, "column_present": true, "wrong_type": false, "explicit_arguments": []} | True z katalogu. |
| MIG-PUVOD-05 / 0087 | {"synthetic_schema": "meals.photo_path", "table_present": true, "column_present": false, "wrong_type": false, "explicit_arguments": []} | None po jediném ADD COLUMN. |
| MIG-PUVOD-06 / 0087 | {"synthetic_schema": "meals.photo_path", "table_present": true, "column_present": true, "wrong_type": false, "explicit_arguments": []} | None po jediném DROP COLUMN. |
| MIG-PUVOD-07 / 0088 | {"synthetic_schema": "report_tokens.sharing_ack_client", "table_present": true, "column_present": true, "wrong_type": false, "explicit_arguments": []} | True z katalogu. |
| MIG-PUVOD-08 / 0088 | {"synthetic_schema": "report_tokens.sharing_ack_client", "table_present": true, "column_present": false, "wrong_type": false, "explicit_arguments": []} | None po jediném ADD COLUMN. |
| MIG-PUVOD-09 / 0088 | {"synthetic_schema": "report_tokens.sharing_ack_client", "table_present": true, "column_present": true, "wrong_type": false, "explicit_arguments": []} | None po jediném DROP COLUMN. |
| MIG-PUVOD-10 / 0089 | {"synthetic_schema": "bolus_suggestions.observed_dose", "table_present": true, "column_present": true, "wrong_type": false, "explicit_arguments": []} | True z katalogu. |
| MIG-PUVOD-11 / 0089 | {"synthetic_schema": "bolus_suggestions.observed_dose", "table_present": true, "column_present": false, "wrong_type": false, "explicit_arguments": []} | None po jediném ADD COLUMN. |
| MIG-PUVOD-12 / 0089 | {"synthetic_schema": "bolus_suggestions.observed_dose", "table_present": true, "column_present": true, "wrong_type": false, "explicit_arguments": []} | None po jediném DROP COLUMN. |
| MIG-PUVOD-13 / 0086 | Chybějící tabulka při upgrade. | Helper vrátí False; ADD COLUMN se zkusí, tabulka není vytvořena. Chyba může propagovat. |
| MIG-PUVOD-14 / 0086 | Existující sloupec stejného jména má nesprávný typ/default. | Helper vrátí True a upgrade jej přeskočí; oprava typu ani obsahu se neprovede. |
| MIG-PUVOD-15 / 0086 | Úspěšný downgrade a následný upgrade bez dalších služeb. | Vznikne opět jen nullable sloupec; původní hodnoty jsou neznámé, nedoplní se backfillem. |
| MIG-PUVOD-16 / 0086 | Downgrade nad tabulkou bez cílového sloupce. | Helper False vede k návratu None bez DROP. |
| MIG-PUVOD-17 / 0086 | Požadovaný jazyk v dřívějším záznamu byl sk, nový shown_locale je NULL. | Migrace nedosadí cs a neurčí z NULL skutečný jazyk nebo datum vzniku. Pozdější grant odvozuje jazyk z katalogu, ne z pozorování očí uživatele. |
| MIG-PUVOD-18 / 0087 | Chybějící tabulka při upgrade. | Helper vrátí False; ADD COLUMN se zkusí, tabulka není vytvořena. Chyba může propagovat. |
| MIG-PUVOD-19 / 0087 | Existující sloupec stejného jména má nesprávný typ/default. | Helper vrátí True a upgrade jej přeskočí; oprava typu ani obsahu se neprovede. |
| MIG-PUVOD-20 / 0087 | Úspěšný downgrade a následný upgrade bez dalších služeb. | Vznikne opět jen nullable sloupec; původní hodnoty jsou neznámé, nedoplní se backfillem. |
| MIG-PUVOD-21 / 0087 | Downgrade nad tabulkou bez cílového sloupce. | Helper False vede k návratu None bez DROP. |
| MIG-PUVOD-22 / 0087 | Syntetický soubor 123/meals/456.webp existoval, DB vazba byla odstraněna downgrade. | Tělo soubor nesmaže; opětovný upgrade vazbu neobnoví a dnešní GET bez pravdivé photo_path vrátí 404 ještě před čtením souboru. |
| MIG-PUVOD-23 / 0088 | Chybějící tabulka při upgrade. | Helper vrátí False; ADD COLUMN se zkusí, tabulka není vytvořena. Chyba může propagovat. |
| MIG-PUVOD-24 / 0088 | Existující sloupec stejného jména má nesprávný typ/default. | Helper vrátí True a upgrade jej přeskočí; oprava typu ani obsahu se neprovede. |
| MIG-PUVOD-25 / 0088 | Úspěšný downgrade a následný upgrade bez dalších služeb. | Vznikne opět jen nullable sloupec; původní hodnoty jsou neznámé, nedoplní se backfillem. |
| MIG-PUVOD-26 / 0088 | Downgrade nad tabulkou bez cílového sloupce. | Helper False vede k návratu None bez DROP. |
| MIG-PUVOD-27 / 0088 | Potvrzení přišlo, ale verze klienta je prázdná nebo chybí. | Migrace hodnotu nenahradí verzí serveru. Dnešní _kdo_potvrdil vrátí None; bez potvrzovacího času vrátí None i pro jinak neprázdnou verzi. |
| MIG-PUVOD-28 / 0089 | Chybějící tabulka při upgrade. | Helper vrátí False; ADD COLUMN se zkusí, tabulka není vytvořena. Chyba může propagovat. |
| MIG-PUVOD-29 / 0089 | Existující sloupec stejného jména má nesprávný typ/default. | Helper vrátí True a upgrade jej přeskočí; oprava typu ani obsahu se neprovede. |
| MIG-PUVOD-30 / 0089 | Úspěšný downgrade a následný upgrade bez dalších služeb. | Vznikne opět jen nullable sloupec; původní hodnoty jsou neznámé, nedoplní se backfillem. |
| MIG-PUVOD-31 / 0089 | Downgrade nad tabulkou bez cílového sloupce. | Helper False vede k návratu None bez DROP. |
| MIG-PUVOD-32 / 0089 | Přijatý plán je 6 U, první následné hlášení 0 U, pak jiné hlášení 8 U. | DDL dovoluje nullable Float a nevynucuje první zápis. Dnešní vymezená službová větev ukládá první observed_dose včetně nuly pod zámkem řádku; další jiné číslo nepřepíše plán ani pozorování. Zde se nic nevolalo. |
