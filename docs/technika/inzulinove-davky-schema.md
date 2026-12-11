# Inzulinové dávky: místní schéma, identity a meze

[Technická příručka](README.md) · [Reference všech 22 definic](../reference/mobile/inzulinove-davky-schema.md) · [Ruční zápis](rucni-zapis-davky.md) · [Aktivní inzulin](iob-mobil.md) · [Deník a párování](../reference/mobile/denik-davky-a-jidla.md)

`InsulinDosesTable` uchovává konkrétní záznam inzulinové dávky pro místní čtení a synchronizaci. Množství je v jednotkách inzulinu **U**. Tabulka sama nedoporučuje dávku ani nepotvrzuje fyzické podání. Její deklarace je oddělená od DAO, formuláře, importu pera a transportu.

Celý vlastní zdroj byl přečten 24. října 2026. Má **20 sloupců a 22 vlastních definic**: třídu, getter názvu a 20 sloupcových getterů. Nemá vlastní explicitní konstruktor ani callback. Přezkum je statický; nevznikl nový aplikační/SQL případ, neproběhla migrace ani otevření skutečné databáze.

## Datový slovník

Šest sloupců je nullable, bez vlastního defaultu; chybějící hodnota je SQL NULL. Ze 14 nenull sloupců je localId automatický a tři mají explicitní default. Běžný generovaný insert companion proto vyžaduje deset vstupů bez defaultu: oba textové klíče, userId, amount, insulinType, insulinName, timestamp, source a oba místní časy.

| Sloupec | Význam / jednotka | NULL | Default a deklarované omezení |
|---|---|---|---|
| `localId` | identifikátor | ne | automatické přidělení; PRIMARY KEY AUTOINCREMENT |
| `localUuid` | textový identifikátor | ne | žádný; samostatný UNIQUE |
| `serverId` | serverový identifikátor | ano | žádný; bez UNIQUE, FK a kladnostního CHECK |
| `userId` | identifikátor účtu | ne | žádný; bez lokální FK a vlastního účetního filtru |
| `amount` | U, jednotky inzulinu | ne | žádný; REAL/Drift double; bez CHECK kladnosti, konečnosti a kroku |
| `insulinType` | textový kód | ne | žádný; bez enumového CHECK |
| `insulinName` | textový název | ne | žádný; bez UNIQUE/FK a seznamu povolených názvů |
| `timestamp` | DateTime, okamžik události | ne | žádný; bez automatického now a kontroly budoucnosti |
| `source` | textový kód původu | ne | žádný; bez enumového CHECK |
| `penSerial` | textový identifikátor pera | ano | žádný; bez UNIQUE/FK, neprázdnosti a formátového pravidla |
| `idempotencyKey` | textový klíč | ne | žádný; druhý samostatný UNIQUE |
| `note` | text | ano | žádný; bez délkového pravidla v getteru |
| `insulinSubtype` | textový kód podtypu | ano | žádný; bez enumu/FK a vynuceného vztahu k insulinType |
| `mealEventId` | serverový identifikátor jídelní události | ano | žádný; bez lokální FK/UNIQUE a omezení rapid nebo prime |
| `bolusSuggestionId` | identifikátor návrhu | ano | žádný; bez lokální FK/UNIQUE a vlastní expirace |
| `isPrime` | boolean | ne | false; generovaný CHECK is_prime IN (0,1) |
| `isDeleted` | boolean | ne | false; generovaný CHECK is_deleted IN (0,1) |
| `syncStatus` | textový stav | ne | pending; bez enumu a vztahového CHECK k isDeleted/serverId |
| `createdAtLocal` | DateTime, metadata vytvoření | ne | žádný; bez automatického now, neměnnosti a vazby na timestamp |
| `updatedAtLocal` | DateTime, metadata aktualizace | ne | žádný; bez automatického update triggeru a pořadového CHECK |

## Identity a dva textové klíče

`localId` je jediný místní primární klíč. `localUuid` a `idempotencyKey` jsou dva různé povinné textové sloupce se dvěma samostatnými UNIQUE. Schema nevynucuje jejich rovnost ani syntaxi UUID. Ruční formulář do obou předává tentýž zachycený klíč; import pera má vlastní místní UUID a samostatný klíč opakovaného přijetí. Unikátnost přesného místního textu není důkazem stejné události v reálném světě.

`serverId` je nullable a nemá UNIQUE. Obyčejný index může zrychlit hledání, ale nezakazuje duplicity. DAO kromě NULL používá i 0 jako neznámou serverovou identitu po některých potvrzeních. `markSyncedIfUnchanged` doplňuje chybějící NULL/0 z kladného ID ve snímku, jinak 0. Nelze to zaměnit s větví jiné metody, která testuje pouze NULL. Nenull tedy neznamená automaticky platné kladné ID ani přijetí všech pozdějších oprav.

`userId` označuje vlastníka, ale není lokální FK a automaticky nepřidává účetní podmínku do dotazů. Ochranu relace a přepnutí účtu vlastní vyšší vrstvy.

## Množství, typ a původ

`amount` je double v U bez zdejšího omezení kladnosti, konečnosti nebo kroku. Ruční krok 0,5 U je pravidlo ovládání, nikoli databáze. `insulinType`, `source` a `insulinSubtype` nemají enumový CHECK; příklady v komentářích nejsou vynucenou množinou. `insulinName` není FK na živý katalog a `penSerial` není unikátní ani povinné. NULL sériového označení neprokazuje konkrétní vstupní cestu.

Podtyp je uložený přímo u dávky. IOB spotřebitel nejdřív používá nenull neprázdný podtyp řádku, potom další fallbacky; NULL proto neznamená nulové IOB. Getter sám účinek inzulinu nepočítá. Poznámka je samostatný nullable text; trim a převod prázdného textu na NULL v ruční cestě provádí formulář. Obsahový ACK DAO neporovnává poznámku, podtyp, vazby ani všechny identity.

## Vazba k jídlu a návrhu

`mealEventId` je **serverové ID jídelní události**, nikoli místní `meal_events.local_id`. Dokládá to předání `serverMealEventId` z Deníku, `updateMealEventId`, `ulozitZamerVazby` a serverový import. Není zde lokální FK ani omezení rapid/prime. Čekající záměr může být zvlášť ve frontě a tento sloupec zatím NULL. NULL sám neprokazuje korekční dávku nebo neexistenci jídla. Lookup podle vazby filtruje nesmazání, nikoli automaticky typ a prostřik.

`bolusSuggestionId` je případný uložený odkaz na návrh. Nemá v tabulce FK, unikátní constraint nebo časovač. Ruční `_save` zkouší převzít návrh pro rapid bez backfillu. `_peekPendingSuggestionId` vrací NULL při chybě, chybějícím ID nebo stáří větším než 30 minut. To je pravidlo volajícího, nikoli TTL uloženého sloupce. NULL může mít více příčin a neprokazuje, že návrh nebyl zobrazen nebo použit. Nenull odkaz není důkazem potvrzení serverem ani fyzického podání.

## Prostřik, smazání a pracovní stav

`isPrime=false` a `isDeleted=false` jsou defaulty booleanských sloupců; generovaný zdroj deklaruje CHECK IN (0,1). Tabulka sama prostřik nevyřazuje. IOB ho explicitně přeskočí; jiný seznam jej může zobrazovat. Obecné tvrzení „vyloučen ze všech statistik“ z getteru odvodit nelze.

Smazání má samostatný `isDeleted` a nezávislý text `syncStatus`. Běžné místní odstranění DAO nastaví true/deleted a zachová řádek i klíč. Po potvrzení může tombstone zůstat true/synced. Viditelnost vzniká filtrem konkrétního čtení; schema nezakazuje nekonzistentní kombinaci příznaku a stavu. Fyzický výmaz, například `deleteByPenSerial` nebo širší `wipeAllHealthData`, řádek i klíče odstraní.

Default `syncStatus` je **pending**. Další používané stavy pending_update, deleted, synced, rejected a deleted_unresolved nejsou databázovým enumem vynucené. Změna množství, vazby nebo poznámky automaticky nespouští transport ani nepřepíná stav triggerem této deklarace. Synced může patřit i tombstonu nebo řádku s neznámým serverId=0.

## Časy, migrace a indexy

`timestamp` je čas události, `createdAtLocal` vznik místního řádku a `updatedAtLocal` explicitně zapsaná aktualizace. Všechny tři DateTime sloupce jsou povinné bez automatického now. Getter nevynucuje UTC, správné hodiny, pořadí časů ani zákaz budoucnosti. Pending založení/opravy se řadí podle vytvoření, čekající smazání podle aktualizace. Obsahový ACK má vlastní porovnání a neopírá se jen o aktualizační čas.

Aktuální `AppDatabase.schemaVersion` je 14. `onCreate` volá createAll. Relevantní upgrade větve podle `from`:

| Podmínka | Krok přítomný ve zdroji |
|---|---|
| from < 2 | createTable(insulinDosesTable) |
| from < 3 | přidat isPrime, pokud sloupec chybí |
| from < 4 | stejně přidat insulinSubtype |
| from < 9 | stejně přidat mealEventId |
| from < 11 | stejně přidat bolusSuggestionId |
| from < 12 | UPDATE insulin_doses SET sync_status='pending' WHERE is_prime=1 AND is_deleted=0 |

Helper před addColumn čte PRAGMA table_info a porovnává skutečné SQL jméno sloupce. From<12 je datový zápis do všech odpovídajících nesmazaných prime řádků, bez další podmínky předchozího stavu. Číslo aplikace, serverové Alembic číslo a místní schemaVersion jsou různé údaje. Provedení těchto migrací se zde netvrdí.

`beforeOpen` má pro tuto tabulku tři běžné indexy IF NOT EXISTS: `idx_insulin_doses_server_id(server_id)`, `idx_id_deleted_ts(is_deleted,timestamp)` a `idx_id_sync(sync_status)`. Žádný z nich není UNIQUE. Dopad na plán dotazu ani výkon nebyl měřen.

## Rozsah ověření

22 definic má samostatný významový výklad a původní ID. Jediný nový úzký analyzer přečetl syntaxi jednoho souboru bez řešení aplikačních importů a měl 0 diagnostik. Dále byly zdrojově čteny migrační/indexové větve, generované constrainty a konkrétní návaznosti. Generovaná třída sloupcové gettery přepisuje; nebylo jim připsáno runtime pokrytí.

Nebyla otevřena DB ani provedena migrace, SQL, šifrování, HTTP, účet, telefon nebo klinická zkouška. Nebyl opakován žádný přijatý parser/harness. Časová osa Git autorství dokládá změny zdrojů, nikoli sestavení, nasazení nebo použití v zařízení.

[Samostatná reference DAO a přechodů](inzulinove-davky-dao.md) doplňuje dalších 124 definic; zdejších 22 getterů a deklarací schématu se do tohoto počtu nepřičítá znovu.
