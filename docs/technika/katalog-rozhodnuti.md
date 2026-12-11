# Obnovení předlohy a rozhodnutí o rozdílech katalogu

[Technická příručka](README.md) · [Katalogová obrazovka](katalog-obrazovka.md) · [Synchronizace](synchronizace.md) · [Návod](../uzivatel/katalog-jidel.md) · [Úplná reference tohoto rozsahu](../reference/mobile/katalog-rozhodnuti.md)

Předloha jídla žije místně i na serveru. Při synchronizaci mohou vzniknout dvě různé otázky: zda znovu aktivovat dříve smazanou serverovou předlohu, nebo která z rozdílných hodnot existující předlohy má platit. Používají rozdílná úložiště a rozhodnutí má v každém případě jiné účinky. Nejde o úpravu jednotlivé konzumace nebo dávky v deníku.

## Dvě čekárny

| Druh | Důvod | Uložení | Kdo rozhodne |
|---|---|---|---|
| Obnovení | Nová místní předloha při pushi narazí na neaktivní serverové jídlo. | JSON seznam v preferenci meal_restore_pending_v1. | Katalogová stránka volá MealRestoreDecisionService. |
| Rozdíl hodnot | Pull odloží rozdíl při porovnávání předlohy. | sync_queue, entityType meal_rozdil, operation porovnat; serverová mapa v lastError. | Sdílený koordinátor dialogu z katalogu nebo detailu. |

Obyčejná fronta úprav meal je ještě jiná: obsahuje záměr odeslat aktuální předlohu. Rozdíl meal_rozdil je záměrně pozastavený a čeká na člověka. Obnovení neaktivní předlohy se v této DB frontě neukládá.

```mermaid
flowchart TD
  A[Push nové předlohy] --> B{Kolize s neaktivním serverovým jídlem}
  B -->|Ano| C[Preference: čekající otázka]
  C --> D[Katalog: Obnovit smazané jídlo?]
  D -->|Obnovit| E[PUT is_active true]
  E -->|200| F[Propojit místní řádek se serverovým ID]
  E -->|Dio 404| G[Uvolnit místní řádek pro nové založení]
  D -->|Nechat smazané| H[Tvrdě odstranit místní předlohu]
  D -->|Zavřít| C
  I[Pull: odložený rozdíl pěti polí] --> J[DB: meal_rozdil]
  J --> K[Co platí?]
  K -->|Telefon| L[Zařadit místní úpravu do odesílací fronty]
  K -->|Server| M[Převzít uloženou serverovou mapu do telefonu]
  K -->|Později| J
```

Diagram ukazuje úspěšné rozhodovací větve. Síťový a místní krok obnovení nejsou jedna transakce; jejich částečné výsledky rozlišuje následující výklad.

## Vznik a platnost otázky obnovení

_pushLocalMeals nejprve přeskočí místní ID vrácená pendingLocalIds. Pokud při založení zjistí konflikt se známým serverovým ID a is_active=false, zavolá markPending a předlohu v této větvi ponechá. PendingMealRestore obsahuje místní ID, serverové ID a zachycený název. Neobsahuje vlastníka, generaci účtu ani verzi řádku.

Katalog otázky kontroluje při úvodním otevření, návratu aplikace, změně čekárny a dokončení synchronizace. Svůj průchod chrání proti souběžnému spuštění. Zavření bez volby přeruší aktuální sérii; neukládá odklad do příštího dne. Potom se otázka může objevit při dalším takovém podnětu. Po vyřešení série může katalog otevřít rozdíly hodnot.

pending postupně kontroluje existenci každého řádku. Ponechá pouze aktivní předlohu bez serverId a ostatní otázky vyřadí uložením kratšího seznamu. Název dialogu zůstává ze záznamu čekárny. Naproti tomu pendingLocalIds přímo vrací uložená ID, bez stejného ověření: čekárna může do úklidu zadržovat již neplatné ID.

Výjimka při čtení DB nebo při úklidovém zápisu způsobí návrat prázdného seznamu. To může dočasně skrýt i nalezené platné otázky. Prázdné zobrazení samo nedokládá prázdnou persistenci.

## Obnovit, ponechat smazané a dílčí chyby

Obnovit posílá PUT /api/v1/meals/{serverId} pouze s is_active:true. Neodesílá v tomto požadavku novou výživu ani název místního jídla. Po HTTP 200 zapíše do místního řádku serverId, isActive=true a updatedAtLocal, potom vyřadí otázku. Ostatní místní pole ponechá. Ani služba, ani tato rozhodovací větev katalogu samy nespouštějí následný sync.

| Výsledek | Co služba provede |
|---|---|
| HTTP 200, DB a úklid uspějí | Propojí řádek, odstraní otázku, vrátí true. |
| Běžná odpověď jiná než 200, včetně 201/204 | Vrátí false bez místního propojení. |
| DioException s 404 | Pokusí se odstranit otázku, vrátí true a ponechá místní jídlo bez serverId pro budoucí nové založení. |
| Jiná síťová chyba | Vrátí false; běžný katalog zobrazí obecnou chybu. |
| DB selže po úspěšném PUT | Výjimka se šíří; server již mohl být aktivován a otázka zůstává. |
| Aktualizace zasáhne nula řádků | Počet se neověřuje; otázka se odstraňuje a metoda může vrátit true. |
| Úklid otázky selže | Chyba se pohltí; true nemusí znamenat odstraněnou otázku. |

Význam 404 závisí na tom, zda je odpověď vyhozena jako DioException. Aktuální klientská cesta se nesmí zobecnit na libovolného HTTP klienta s jiným validateStatus.

Nechat smazané zavolá hardDeleteMeal na místní ID a teprve potom uklidí čekárnu. Nevolá serverový DELETE ani fotografickou službu. DB chyba se šíří. Metoda před zápisem znovu neověří, zda se řádek od otevření otázky nezměnil nebo nepropojil jinak. Celý seznam operací proto nelze shrnout komentářem „každá chyba znamená, že se nic nestalo“.

## Persistence, souběh a účet

SharedPrefs úložiště nahrazuje celý JSON seznam. Rozparsovaný seznam odfiltruje neplatné položky; poškozený JSON může vyhodit chybu. Návratové false z setString/remove se ignoruje. markPending je čtení, úprava a zápis bez serializace. Dva souběžné zápisy nad stejnou výchozí kopií mohou ztratit jednu novou otázku. Opakování jednoho ID nahrazuje jen první výskyt, nikoli všechny předchozí duplicity.

_changes je broadcast oznámení k novému čtení, ne doručení trvale potvrzeného seznamu. _remove jej emituje i po zachycené chybě zápisu. dispose zavře oznámení, ale nezastaví zahájené operace.

Klíč meal_restore_pending_v1 není vázaný na účet a současný osobní seznam/prefixy v [úklidu účtu](uklid-uctu.md) jej neobsahují. Běžné pending vyřadí chybějící, neaktivní nebo již propojené řádky, ale neověřuje vlastníka. Jde o doloženou mezeru hranice úložiště; tento rozbor neprokazuje, že po skutečném přepnutí účtu automaticky dojde k opětovnému použití místního ID nebo zásahu do jiného účtu. Reálné přepnutí se neprovádělo.

## Pět porovnávaných polí

| Pole | Význam | Normalizace pro porovnání |
|---|---|---|
| name | Název předlohy. | Okolní mezery pryč, doslovné &amp; převedeno na &. |
| carbs_grams | Gramy sacharidů celé výchozí porce. | Null, NaN a záporné hodnoty jako neznámé; známá nula se zachová. |
| default_portion_value | Velikost výchozí porce. | Číselné srovnání; jednotka se porovnává zvlášť. |
| default_portion_unit | Jednotka výchozí porce. | Okolní mezery pryč. |
| is_favorite | Oblíbená předloha. | Bool. |

Rozdíl dvou čísel vznikne až při absolutní odchylce větší než 0,000001. Null a nula se liší. Porovnání názvu nerozlišnost velikosti písmen ani diakritiky nezavádí. Kladné nekonečno propouští normalizátor sacharidů; přímé nevalidní NaN vstupy porovnávací funkce nejsou plně ošetřené. Tato tolerance je pravidlo datové shody, nikoli klinická přesnost.

Energie, bílkoviny, tuky, vláknina, kategorie, původ a fotografie nejsou součástí tohoto dialogu. Jejich nepřítomnost v otázce neprokazuje shodu mezi zařízeními. Telefon se porovnává s mapou uloženou při odložení konfliktu, nikoli s novým načtením serveru v okamžiku stisku tlačítka.

## Načítání a rozhodnutí o rozdílu

nacistRozdilyKatalogu vybírá všechny meal_rozdil podle createdAt vzestupně. Omezení jenJidlo předchází úklidu, takže otevření jediného detailu nečistí cizí neplatné záznamy. Chybějící/neaktivní předloha, neplatný JSON objekt nebo již shodná pole vedou k odstranění frontového záznamu. Prázdná mapa je syntakticky přijatá, nemá samostatnou validaci úplnosti. Chyba DB se šíří volajícímu.

Platí server odstraní konkrétní konflikt a v jedné DB transakci zapíše všech pět hodnot odložené serverové mapy, nejen vypsané rozdíly. Chybějící název nahrazuje titulkem předlohy, sacharidy null, porci 1, jednotku ks a oblíbené false. Ostatní výživu tato metoda nepřepisuje. Nenastavuje samostatné odeslání. Bez opakované kontroly stáří může starší serverová mapa přepsat mezitím provedenou místní úpravu.

Platí telefon deleguje na zaraditUpravuJidlaKatalogu. Tato již samostatně popsaná cesta nahradí staré úpravy a konflikty dané předlohy jednou odesílací položkou a zachová případný záměr potvrzení AI. Odesílání pak pracuje s místním řádkem, ne s neměnnou kopií hodnot vytištěných v dialogu. [Fronta katalogu](zmeny-u5-katalog.md) vysvětluje potvrzení původu a navazující payload.

## Životní cyklus dialogů

Koordinátor používá jeden globální _ptamSe. Druhý souběžný volající vrátí false a nezařadí se do čekání. Před každým dialogem kontroluje mounted, po vrácení volby už tuto kontrolu neprovádí. Odložení přeruší zbývající otázky, ale nevrací již provedená rozhodnutí. Výsledek true znamená alespoň jednu místně provedenou volbu; není potvrzením přijetí změn serverem.

Po řádném dokončení série s alespoň jednou volbou telefonu koordinátor spustí registrovaný sync bez čekání. To platí i při pozdějším odložení. Výjimka při pozdějším dialogu či zápisu však přeskočí tuto závěrečnou část, i když dřívější úprava už čeká ve frontě. Zámek se v finally uvolní. Chyba samostatně rozběhlého sync se pouze vypíše do debug logu.

## Důkaz a jeho meze

Reference obsahuje 55 nových významových karet: celý soubor služby obnovení, celý soubor dialogu a 13 vybraných symbolů SyncService. 93 kontrol vykonalo původní rozhodovací a porovnávací logiku proti výslovným paměťovým náhradám preferencí, HTTP, DAO a UI volby. Služba obnovení byla vložena celá; vybrané metody sync a koordinátor zachovávají původní těla. Lokalizace pochází z aktuálního českého ARB.

Nosič DB transakce pouze zavolá callback a nenapodobuje rollback. Z výsledků proto nelze vyvozovat porušenou atomicitu skutečného Drift. Nebyl vykonán skutečný Flutter dialog, plugin preferencí, HTTP, SQL, přepnutí účtu ani operace s reálnými jídly. Všechny testovací změny zůstaly v paměti a ve složce dokumentace. Dostupnost v sestavené/nasazené variantě určuje [matice vydání](../zmeny/vydani.md); historie implementace patří do pracovní časové osy.
