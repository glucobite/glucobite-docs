# Místní jídelní událost: tabulka a DAO

[Technická příručka](README.md) · [Reference všech 54 definic](../reference/mobile/jidelni-udalosti-dao.md) · [Řadič Deníku](denik-cubit.md) · [Opravy a zobrazení](denik-zaznamy.md) · [Výživové snapshoty](vyziva-a-zaznamy.md)

Jídelní událost je záznam, že bylo určité jídlo snědeno v konkrétním čase a porci. Katalogové jídlo je jeho předloha. Tabulka `meal_events` uchovává místní identitu, odkaz na katalog, zachycený název a další údaje události. `MealEventDao` nad ní nabízí výběry a nízkoúrovňové zápisy. Fronta, síťové odeslání, připomínka a klinické vyhodnocení jsou další samostatné odpovědnosti.

Oba vlastní zdrojové soubory byly celé přečtené 24. října 2026. Reference zahrnuje všech **32 definic DAO a 22 definic tabulky**: dvě třídy, konstruktor DAO, 13 metod, 17 callbacků a 21 getterů schematu. Přesná syntaxe neměla chybu; všech 54 původních ID je zachováno. Toto je zdrojový přezkum. Nejsou mu připsané nové vykonané SQLite, Drift nebo telefonní případy.

## Tři identity a zachycená podoba

| Údaj | Význam | Co z něj nelze odvodit |
|---|---|---|
| `localId` | Místní automaticky přidělený primární klíč události. | Serverovou identitu ani původní čas příjmu. |
| `localUuid` | Povinný unikátní místní text pro idempotenci, frontu, připomínky a návrat ztracené odpovědi. | Viditelnost, serverové potvrzení nebo nepřítomnost tombstone. |
| `serverId` | Volitelné ID jídelní události na serveru. | Unikátnost všech historických místních řádků; deklarace sloupce nemá `unique`. |
| `mealId` | Místní katalogový odkaz nebo náhradní značka překladové služby. | Serverové ID příjmu ani možnost použít serverové ID katalogu bez překladu. |
| `userId` | Vlastník předaný zapisující cestou. | Automatický účetní filtr všech DAO dotazů. |

Název, kategorie a pět výživových polí jsou snapshoty. Změna katalogového receptu je sama automaticky nepřepíše. Výživa je za skutečně zapsanou porci; `null` znamená neznámé, nikoli nulu. Sacharidy, bílkoviny, tuky a vláknina mají gramy, energie kcal. Tabulka sama nepřepočítává jednotky ani neodvozuje dávku inzulinu.

`eventTime` je čas příjmu, `createdAtLocal` čas vytvoření místního řádku a `updatedAtLocal` čas místního zápisu poslední změny. Import staršího jídla může mít nový místní čas vytvoření. Proto se seznam jídel řadí podle `eventTime`, zatímco odesílatelné či obnovované položky podle `createdAtLocal`.

## Viditelnost a existence jsou různé otázky

Běžný seznam a intervalové výběry vyřazují `isDeleted=true`. Identitní lookupy podle UUID nebo serverového ID tuto podmínku nepřidávají. To je záměrný rozdíl: smazaný řádek má stále svou identitu a hledání ho nesmí považovat za dosud neznámý příjem. Soft delete ponechá tombstone; fyzické odstranění je jiná operace.

`findByServerId` používá `getSingleOrNull` bez limitu. Při žádné shodě dostane volající null, při jedné řádek; více shod má přísnou knihovní kardinalitu. `firstByServerId` přidá `limit(1)`, takže starší duplicity nezpůsobí tento konkrétní problém více výsledků. Nemá však `orderBy`: nevybírá výslovně nejnovější, nesmazaný ani jinak „nejlepší“ duplikát a duplicity neopraví. Databázové nebo executorové chyby propouští dál. Historická formulace v komentáři „nikdy nehází“ proto není všeobecná záruka.

Rozdíl byl ověřen také čtením skutečně místně použitého zdroje Drift **2.31.0**: `Selectable.getSingleOrNull` nejprve získá seznam a pro neprázdný použije `single`. Neprováděl se jeho nový běh nad reálnou databází. Současné hledání Deníku používá přísný lookup, zatímco synchronizační `_findMealEventByServerId` deleguje tolerantní variantě. Obě zahrnují tombstony.

## Zápis není automatická synchronizace

| Metoda | Bezprostřední odpovědnost |
|---|---|
| `insertEvent` | Deleguje nový companion do insertu. Nezařazuje sama frontu. |
| `updateEvent` | Deleguje úplnou náhradní podobu existujícího řádku do `update.replace`. Není to insert ani běžný patch. |
| `updateFieldsByLocalId` | Omezí update místním primárním klíčem a zapíše přítomná pole companionu. |
| `markSynced` | Podle UUID nastaví serverové ID, `synced` a místní čas aktualizace. Sama neověřuje odpověď serveru ani nemaže frontu. |

V čteném Driftu `replace` odvozuje podmínku z primárního klíče, validuje vložitelnou podobu a může doplnit nepředané defaultované sloupce. Primární klíč sám neaktualizuje; když odpovídající řádek neexistuje, neprovádí náhradní insert. Částečná oprava přes `write` má jiný kontrakt. Kdo chce změnit pouze porci a čas, nemá tyto dvě cesty zaměňovat.

Konkrétní uložení jídla vyšší vrstva spojuje s frontou v transakci. `MealEventRepositoryImpl.addMealEvent` například nejprve sestaví snapshot podle katalogu a v transakci vloží událost i operaci `create`. Opravný helper Deníku obdobně koordinuje update a frontu; smazání v Page nastavuje `isDeleted=true` a stav `deleted`. DAO samo takové postupy negarantuje. Po úspěšném lokálním zápisu proto může ještě čekat síťové odeslání, serverové vyhodnocení či samostatná fotografie.

## Účet, indexy a generování

Žádná z uvedených metod nepřidává vlastní podmínku `userId`. Přítomnost sloupce vlastníka tedy sama nedokládá možnost bezpečně držet více aktivních účtů v jedné DB. Vyšší účetní tok používá jiné ochrany; přečtený `AppDatabase.wipeAllHealthData` maže mimo jiné `meal_events` v transakci. Zde se nemaže žádná skutečná databáze a není tím proveden účetní průchod.

Přečtený `AppDatabase` má `schemaVersion=14`. Jeho `beforeOpen` deklaruje běžné, neunikátní indexy pro `server_id`, dvojici `(is_deleted, event_time)` a `sync_status`. Zrychlovací index serverového ID není unikátním constraintem a neřeší existující duplicity. Jejich skutečné vytvoření v konkrétním telefonu se touto kontrolou neověřovalo. Migrace a aplikační verze jsou jiná čísla; [evidence vydání](../zmeny/vydani.md) je neslučuje.

Soubor `meal_event_dao.g.dart` nese hlavičku generovaného kódu a poskytuje přístupové propojení na tabulku a manager. Byl jen podpůrně přečten; přesné stáří konkrétního generování nebylo odvozeno z aktuálně instalované knihovny. Tato kapitola nepřisuzuje všem generovaným souborům nově dokončený audit původu, licencí nebo případných vlastních změn. Rozsah 54 definic se týká přesně dvou vlastních zdrojových souborů uvedených v referenci.

<a id="calc-meal-event-dao-selection"></a>
## CALC-MEAL-EVENT-DAO-SELECTION — přesné výběrové podmínky

**Druh pravidla:** místní technické výběry, nikoli klinické prahy. **Vstupy:** tabulkové řádky, období, identita a případně limit. **Výstup:** proud, seznam nebo nejvýše jeden řádek podle použité metody.

| Metoda | Podmínka | Řazení | Výchozí nebo pevný limit |
|---|---|---|---:|
| `watchRecent` | `isDeleted=false` | `eventTime` sestupně | 50 |
| `getRecent` | `isDeleted=false` | `eventTime` sestupně | 50 |
| `watchByDateRange` | aktivní řádek a `from <= eventTime <= to` | `eventTime` sestupně | 100 |
| `getByDateRange` | aktivní řádek a `from <= eventTime <= to` | `eventTime` sestupně | 500 |
| `getByLocalUuid` | přesná shoda UUID, tombstony zahrnuté | bez vlastního řazení | přísně 0/1 |
| `findByServerId` | přesná shoda serverového ID, tombstony zahrnuté | bez vlastního řazení | přísně 0/1 |
| `firstByServerId` | přesná shoda serverového ID, tombstony zahrnuté | bez vlastního řazení | pevný 1 |
| `getPending` | pouze `syncStatus='pending'` | `createdAtLocal` vzestupně | pevný 100, bez argumentu |
| `getUnsyncedWithoutServerId` | aktivní, `serverId IS NULL`, `syncStatus='pending'` | `createdAtLocal` vzestupně | 200 |

**Hranice:** intervalové výběry zahrnují rovnost obou časových mezí. DAO neprohazuje obrácené období a samo nevaliduje kladnost předaného limitu. Deník může předat jiný limit — při hledání jídel 5 000. Toto rozšíření není defaultem všech metod. Shodné časy nemají druhý řadicí klíč.

`getPending` a obnova osiřelých událostí nejsou stejný výběr: první metoda nemá podmínku nesmazání ani neznámého serverového ID. Druhá ještě sama neprokazuje, že ve frontě neexistuje položka; porovnání fronty provádí `SyncService` ve své vyšší větvi, včetně zastavených položek. Samotný DAO výběr proto není pokyn vložit novou frontovou operaci pro každý vrácený řádek.

**Zotavení a účinky:** chyby dotazů nebo zápisů se v DAO nepřevádějí na prázdný výsledek a neodchytávají. Přísný identitní lookup chybu duplicit neskrývá; tolerantní lookup ji pro více výsledků omezuje, ale data nečistí. Žádná metoda zde samostatně nezvyšuje dávku, nepočítá IOB ani nepotvrzuje fyzický příjem.

**Původ a ověření:** aktuální vlastní zdroj, přesná syntaxe 54 definic a ruční kontrola návazných volání i konkrétní knihovní implementace. Zdejší tabulka je odvozená specifikace, nikoli sada nových vykonaných SQL příkladů. Předchozí izolované kontroly řadiče s RAM DAO zůstávají ve svém původním rozsahu a neprokazují skutečné vykonání těchto query builderů. Klinická platnost se z technického výběru neodvozuje.

[Samostatný doménový repozitář a entita](jidelni-repozitar.md) doplňují dalších 17 definic ve třech vlastních souborech. Popisují transakční návaznost snapshotu, insertu a fronty i následný oddělený provozní log. Samotné DAO tyto vyšší kroky nespojuje.
