# Léčba hypo: technická pravidla místního záznamu

[Příručka pravidel](README.md) · [Datový tok a meze](../technika/lecba-hypo-uloziste.md) · [Výživový význam](zachranne-sacharidy.md) · [Reference](../reference/mobile/lecba-hypo-dao.md)

Karty zde popisují výběr záznamů, stav odeslání a informační okno. Neurčují léčebné množství sacharidů. Technické výsledky oddělují od klinické platnosti a od chování celého zařízení.

<a id="calc-rescue-local-selection"></a>
## CALC-RESCUE-LOCAL-SELECTION — viditelnost a pracovní výběr

**Vstupy:** místní řádky, předané `from`, `to`, `since` a případně limit. **Výstup:** omezený seznam nebo nejvýše jeden řádek.

| Výběr | Podmínka | Pořadí a limit |
|---|---|---|
| Interval | `syncStatus != deleted`, `from <= timestamp <= to` | čas sestupně, výchozí 500 |
| Poslední od `since` | nesmazaný a `timestamp >= since`, bez horní meze | čas sestupně, pevný 1 |
| Pending | stav přesně `pending`, `pending_update` nebo `deleted` | místní vytvoření vzestupně, pevný 100 |
| Místní/serverová identita | shoda konkrétního ID, stav deleted zahrnutý | nejvýše jeden výsledek, bez vlastního řazení |

**Meze:** DAO neprohazuje obrácené období, nezavádí vlastní limit stáří, nekontroluje klinickou věrohodnost a nepřidává účetní filtr. Měkké místní smazání je stav `deleted`; skutečné hard delete je jiná operace. `updateByServerId` a `hardDeleteByServerId` nejsou omezené na jedinou shodu. Serverové ID nemá v této deklaraci unikátní constraint.

**Ověření:** skutečné SQL intervaly zahrnuly rovnost obou mezí, vyřadily deleted a vybraly sestupné pořadí. Výběr 101 pending řádků byl omezen na 100, interval 501 řádků na 500. Každá vlastnost limitu je jeden případ. Identitní lookup více kopií nevydává jejich pořadí za garantované.

**Implementace a původ:** původní `RescueEventDao`, vlastní technické pravidlo; žádný nezávislý klinický práh. Důkaz platí pro novou paměťovou DB a přesné generované nosiče, nikoli skutečný účet nebo zařízení.

<a id="calc-rescue-ack-state"></a>
## CALC-RESCUE-ACK-STATE — shoda odeslaného snímku

**Vstupy:** snímek odeslaného POST/PATCH ve stavu pending/pending_update, volitelné serverové ID a `vynutitDorovnani`. **Výstup:** možné doplnění ID, změna stavu a boolean, nikoli další HTTP odpověď.

Transakce doplní ID pouze při současném NULL. Bez vynucení potvrdí shodu **localId + syncStatus + timestamp + sedm nullable polí** jako `synced`. Jinak zachová čekající práci přepnutím způsobilého řádku s nenull serverovým ID na `pending_update`. `deleted`, který vznikl až po pending snímku, se neshoduje a do fallbacku nepatří.

Nullable pole jsou jednotka, množství, poznámka, gramy, původ gramů, typ sacharidu a katalogový klíč. Null používá `IS NULL`; není to porovnání `= NULL`. Ze srovnání jsou vynechány vlastník, serverové ID, párovací metadata a místní časy vytvoření/aktualizace. Tento rozsah neprokazuje izolaci účtu; vyšší sync má vlastní generační kontroly.

| Syntetický scénář nad skutečným SQL | Ověřený výsledek |
|---|---|
| Nezměněný pending snímek, nové ID | true, ID připojené, synced |
| Změna obsahu nebo stavu po snímku | false, novější hodnota zachovaná, způsobilý stav pending_update |
| Uživatel mezitím smazal pending záznam | false, ID může být připojené, deleted zůstává |
| Vynucené dorovnání pending s ID | false, pending_update |
| Chyba při potvrzovacím SQL update | rollback i předchozího připojení ID |
| Řádek mezitím fyzicky chybí | false, žádný nový insert |

**Předpoklady volání jsou podstatné.** Přímý původně deleted snímek může být při shodě přepsaný na synced; normální DELETE větev proto tuto metodu nepoužívá. Přímý pending snímek bez známého ID může skončit synced/null. Vynucené volání nad již synced řádkem vrací false, ale nemusí měnit jeho stav. Tyto zkoušky nepopisují běžný transport jako chybný; omezují příliš široké tvrzení o helperu a jeho návratové hodnotě.

**Ověření:** z nové sady 44 skutečných Drift/SQLite paměťových případů. Tři vynucené scénáře porovnávací helpery nevolají; dokumentační vazby tuto skutečnost respektují a první výsledky zůstávají beze změny. Zkoušky nezahrnují skutečné HTTP, uživatelský účet, migrace, šifrování nebo klinické rozhodnutí.

<a id="calc-rescue-recent-notice"></a>
## CALC-RESCUE-RECENT-NOTICE — informační stáří poslední léčby

**Vstupy:** telefonní `now`, registrovaný DAO a poslední nesmazaný řádek od `now − 2 hodiny`. **Výstup:** nullable počet celých minut pro zobrazení.

`BolusCalculatorCubit._recentRescueMinutesAgo` při chybě nebo chybějícím DAO vrací null. Jinak odečte čas vrácené události, převede rozdíl na celé minuty a odmítne záporný počet. DAO má jen dolní mez; budoucí událost do necelé minuty může projít jako 0. Zobrazený údaj sám není výpočtem dávky nebo COB.

**Odborná interpretace:** dvě hodiny jsou vlastní zobrazovací pravidlo současného kódu. Nejsou zde potvrzené jako univerzální čas vstřebání nebo klinický důkaz příčiny následného vzestupu. Chybějící banner rovněž neprokazuje, že žádná léčba neproběhla: výsledek může omezit dostupnost DAO, chyba, nesynchronizovaná data nebo výběr času.

**Ověření:** aktuální pomocná metoda a její návaznosti byly čtené, její stávající významová karta zůstává zachovaná. SQL případ posledního řádku ověřil jen DAO výběr bez horní meze; nevykonává celý tento UI helper, telefonní hodiny ani skutečný banner. Této kartě se nové UI případy nepřičítají.
