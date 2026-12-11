# Vývojářská diagnostika: počty, synchronizace a surový export

[Reference 24 jednotek](../reference/mobile/debug-pocty-sync-export.md) · [Běžná diagnostika pro podporu](../uzivatel/diagnostika.md) · [Synchronizace](synchronizace.md)

Tato část stránky `/debug` poskytuje místní počty, stav synchronizace a surový textový export. Není to běžná obrazovka **Diagnostika / Export logů**. Ostatní NFC, BLE, párovací a mazací funkce velké vývojářské stránky nejsou součástí tohoto omezeného popisu.

## Kdo se na stránku dostane

V Nastavení vede sedm klepnutí na verzi do `/debug` pouze při `kDebugMode`; počitadlo po dosažení sedmi začíná znovu. Samotná route má další guard: mimo debug sestavení přesměruje na `/`. Nadřazený router samostatně vyžaduje přihlášení a dokončeného průvodce. Existence souboru nebo změna konfiguračního popisku sama tuto cestu neotevírá. Konstruktor `DebugPage` ověření identity neprovádí; platí navigační brány.

Běžná podpora má samostatnou cestu Nastavení → Podpora → Diagnostika / Export logů na `/diagnostics`. Stejná route se otevírá i z horní položky vývojářské stránky. Klepnutí na ni automaticky nesdílí soubor. Spodní **Export debug log** používá jinou funkci popsanou níže.

## Co se načte a co znamená počet

`initState` spustí `_loadCounts` bez čekání a samostatně načítání LLU konfigurace. Dokud `_loaded` není true, obal stránky ukazuje indikátor. `_loadCounts` po sobě načte `COUNT(*)` ze šesti místních tabulek: jídelních událostí, katalogových jídel, kategorií, synchronizační fronty, glykémií a dávek. Tyto dotazy nemají vlastní filtr `userId`, synchronizačního stavu nebo smazání. Zobrazený počet fronty má popisek „Čekající položky sync“ (`l10n.debugPendingSync`), ale odpovídá celému `COUNT(*)`. Není to automaticky počet jedinečných zdravotních událostí nebo jen položek právě připravených k přenosu.

Dále čte poslední chybu a časové značky, přihlašovací/biometrické příznaky a přítomnost uloženého páru přihlašovacích údajů. UI z tohoto páru odvodí pouze bool `has_credentials`; samo tím neověří správnost hesla, funkci biometrie nebo platnost přihlášení. `countDead` samostatně počítá frontové řádky s počtem pokusů nejméně `maxSyncAttempts`.

Při dokončení a živém State se výsledky jedním `setState` zobrazí. Nula znamená vrácenou číselnou nulu; chyba předchozího čtení nemá vlastní převod na nulu. Metoda nemá catch, timeout ani společnou transakci, takže může ponechat načítací indikátor a dotazy mohou zachytit různé okamžiky. Předvyplnění prázdného ovladače NFC account ID nastává ještě před kontrolou `mounted`; tento guard tedy nekryje všechny změny ovladačů po await.

Malé prezentační widgety pouze zobrazují dodané vstupy. `_SectionHeader` je nadpis, `_FlagTile` má zelenou ikonu pro true a šedou pro false a `_CountTile` vypíše int beze změny. Nemají vlastní dotaz, přepínač, opravnou akci nebo důkaz čerstvosti. I záporný ručně předaný count by poslední widget zobrazil; běžný `COUNT(*)` takový výsledek neočekává.

## Pokus, dokončení a úplný úspěch nejsou jeden čas

Souhrn drží text `Last attempt`, `Last FULL success`, `Last partial`, případně výpis domén a dead-letter počet. **Řádek `Last FULL success` je v tomto debug výkladu potřeba číst opatrně:** proměnná `lastFull` ve `_loadCounts` pochází z `getLastSyncTimestamp`. Aktuální `SyncService` do tohoto klíče ukládá dokončený cyklus i při částečném výsledku. Skutečný úplný úspěch má oddělené `last_full_sync_timestamp`, `_lastFullSyncTime` a `getLastFullSync`. Text vývojářské stránky proto sám není důkazem, že všechny domény prošly. Toto je rozdíl doložený propojením aktuálního getteru a setteru, nikoli pozorovaný telefonní incident.

Také dlaždice poslední synchronizace používá `lastSyncStream`, jehož současné emise odpovídají dokončeným cyklům. Původní komentář o full-success streamu nepřebíjí skutečná přiřazení. `StreamBuilder` čte jen `snapshot.data`, bez `initialData`, rozlišení chyby nebo čekání. Broadcast stream staré emise novému odběrateli nepřehraje; služba přitom může uložený čas načíst již při sestavení závislostí před otevřením stránky. Do nové emise tedy může dlaždice ukazovat „Zatím nesynchronizováno“ i s existující dřívější uloženou značkou.

Časy se převádějí na ISO řetězce bez dalšího místního formátování na této stránce. RAM `lastOutcome` a uložené časové značky také nemusí pocházet ze stejného okamžiku.

## Ruční synchronizace a obnova

Tlačítko **Synchronizovat** (`l10n.debugSyncNow`) se při `_isSyncing` vypne a ukáže průběh. `_triggerSync` nastaví tento příznak, awaituje sdílenou `SyncService.sync()` a vypíše `Pushed`, `Pulled`, případný `Error` a `details`. Nezobrazuje přímo příznaky `skipped`, `fullSuccess` nebo `partial`; samotná dvojice počtů proto není potvrzením kompletního úspěchu.

Ve `finally` při živém State nejprve vrátí tlačítko do klidu a potom čeká na `_loadCounts`. Klidový vzhled tak může předcházet dokončení obnovy. Zde není vlastní catch, account-generation guard ani vnitřní zákaz reentrantního volání; běžné klepnutí omezuje pouze vypnuté tlačítko. Výjimka následného refresh může překrýt dřívější chybu. Síť, transakce a ochrany účtu zůstávají vlastnictvím samotné služby a nejsou tímto omezeným čtením znovu schválené.

Oddíl Sync Log bere současný seznam v paměti při build. Prázdný seznam ukáže vlastní vysvětlení, nikoli důkaz, že synchronizace nikdy neproběhla. Jednotlivé řádky se vypisují beze změny v monospace stylu. Není zde samostatný log stream nebo minutový časovač pro jejich obnovu.

## Co dělá Export debug log

`_exportDebugLog` skládá text z dostupných stavů stránky a služeb: UTC čas a verzi, NFC výsledek, synchronizační log a poslední výsledek/chybu, Libre3 BLE log, Libre2Plus stav a diagnostické položky, LLU stav a případnou poslední hodnotu a šest dříve načtených počtů. Některé položky představují identifikaci zařízení nebo zdravotní obsah. Tato funkce nevolá společný filtr maskování běžné diagnostiky a před exportem znovu nenačítá počty. Ani starší dílčí úprava maskování některého upstream logu z celého souhrnu nedělá anonymní zprávu.

Soubor zapisuje do dočasného adresáře. Název vzniká z UTC ISO času odstraněním dvojteček a `substring(0,15)`; u běžného čtyřmístného roku tedy obsahuje datum, hodinu a minutu. Syntetický čas `2026-11-04T12:34:56Z` dává část názvu `2026-11-04T1234`. Není zde unikátní suffix nebo exportní zámek: dvě operace ve stejné minutě mohou používat stejnou cestu. Funkce nemá vlastní úklid vytvořeného souboru.

Po zápisu se volá `shareFile` na utility kanálu. Přečtená Android větev vytvoří FileProvider URI pro cache soubor, nastaví typ `text/plain`, oprávnění čtení a otevře systémový výběr příjemce. Návrat kanálu není potvrzení doručení příjemci. Zrušení chooseru zde nevytváří vlastní úspěšnou/neúspěšnou větev a dočasný soubor může zůstat. Výjimka zachycená v exportním `try` ukáže `Export failed` pouze při připojeném kontextu.

Surový soubor před případným předáním zkontrolujte stejně pečlivě jako jiný citlivý diagnostický obsah. Tento návod neobsahuje žádnou skutečnou MAC, UID, account ID, heslo ani pacientský záznam. Zápis, systémové sdílení, SQL i synchronizace zde byly pouze čtené ze zdroje a **NOT_EXECUTED**. Konkrétní ruční příklad má každá z 24 referenčních karet; nejde o novou léčebnou radu, test zařízení nebo potvrzení úplnosti velké debug stránky.
