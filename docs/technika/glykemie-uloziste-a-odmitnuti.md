# Místní glykémie a potvrzení odmítnutých záznamů

[Úplné deklarace tabulek glykémie a fronty](cgm-a-synchronizacni-schema.md) doplňují tento tok o vlastní sloupcové kontrakty. Původní přezkum DAO, potvrzování a synchronizačních helperů se tím neobnovuje.

[Technická příručka](README.md) · [Synchronizace pro uživatele](../uzivatel/synchronizace.md) · [Fronta a opakování](fronta-a-opakovani.md) · [Reference DAO](../reference/mobile/glykemie-dao.md) · [Reference potvrzení](../reference/mobile/odmitnute-glykemie.md)

Mobil ukládá glykémie do vlastní tabulky. Z jednoho uloženého řádku mohou číst grafy, Deník, synchronizace a výběr aktuálního senzoru. Každý z těchto účelů potřebuje jiný filtr. Místní přítomnost měření proto sama neznamená, že bylo přijato serverem nebo že je vhodné jako aktuální hodnota pro kalkulačku.

## Která vrstva co vlastní

`GlucoseReadingDao` provádí dotazy a změny místních řádků přes Drift. Přijímá databázi od aplikace; nepřihlašuje účet ani neposílá síťové požadavky. `SyncService` řeší přenos a rozhoduje, kdy označit řádek za synchronizovaný či odmítnutý. Obrazovky a další služby volí příslušnou čtecí metodu.

`OdmitnuteGlykemiePotvrzeni` spravuje pouze množinu upozornění vzatých na vědomí. Ukládá ji do místních SharedPreferences. Nezapisuje do tabulky měření, nemění jejich hodnoty v mmol/l a neopakuje odesílání. Ikona pozornosti spojuje nepřečtená odmítnutí s jinými problémy synchronizace.

## Výběr dat podle účelu

| Potřeba | Metoda a hranice |
|---|---|
| Nedávné hodnoty | watchRecent: nesmazané, nejnovější první, výchozí limit 200, libovolný zdroj |
| Graf v období | getByTimeRange: from i to včetně hranic, chronologické pořadí, bez limitu |
| Sledovat poslední hodiny | watchLastHours: spodní hranice zachycená při založení streamu; sama časem necestuje |
| Kandidáti aktuálního CGM | getRecentForArbitration: výchozí 45minutové okno a 200 bodů, následné rozhodnutí patří selektoru |
| Poslední libovolné měření | getLastReading: nesmazané, bez priority senzoru; vhodné například pro zjištění mezery |
| Ruční hodnoty v Deníku | getManualByTimeRange: manual, bez kalibrací a tombstonů, včetně hranic období |
| Detail zdroje | getRecentBySource: přesná hodnota source, nesmazané, výchozí limit 12 |
| Odesílání | getPending: pending a nesmazané, nejdříve vytvořené, výchozí limit 500; vyloučené zdroje se filtrují před limitem |
| Upozornění na odmítnutí | watchKliceOdmitnutych: všechny nesmazané rejected řádky jako identita plus čas změny |

Obecné dotazy automaticky neodstraňují kalibrace, nehlídají budoucí čas nebo čerstvost a nerozhodují o prioritě senzoru. Přesnou použitelnost bodu určuje navazující cesta. Metody existence podle času naopak počítají také uložené tombstony; varianta s parametrem source rozlišuje souběžné zdroje, varianta bez něj nikoli.

## Od odeslání k upozornění

```mermaid
flowchart TD
    A[Místní pending řádek] --> B[Odeslání a výsledek serveru]
    B -->|přijato| C[synced a serverové ID]
    B -->|trvale odmítnuto| D[rejected a nový místní čas změny]
    D --> E[DAO vrátí UUID a čas jako klíč]
    E --> F{Je klíč potvrzený v telefonu?}
    F -->|ne| G[Počet glykémií v ikoně pozornosti]
    G --> H[Beru na vědomí]
    H --> I[Uložení aktuálních klíčů do preferencí]
    I --> F
    F -->|ano| J[Pro tuto identitu bez upozornění]
```

`markRejectedIfPending` zapisuje rejected pouze u dosud pending a nesmazaného řádku se shodným místním UUID. Současně nastavuje `updatedAtLocal`. Obsah glykémie zůstává zachovaný. `getPending` takový rejected řádek při dalším běžném čtení nevybere.

Potvrzovací klíč má tvar `localUuid@millisecondsSinceEpoch`. Po další změně času vznikne nová identita a upozornění se může objevit znovu. Shodné UUID a stejný uložený čas však dvě odmítnutí neodliší. Zdrojový komentář upozorňuje také na sekundovou přesnost ukládání času Drift; tato dokumentační sada ověřila tvorbu klíče, nikoli reálný databázový převod času.

## Co přesně potvrzuje „Beru na vědomí“

Volba se v panelu objeví, když souhrn obsahuje alespoň jednu dosud nepotvrzenou odmítnutou glykémii. Panel se zavře a asynchronně se ukládá celý právě předaný seznam odmítnutých identit. Starší potvrzené klíče, které už v tomto seznamu nejsou, se nenesou dál. Uložený seznam je seřazený a bez duplicit.

Ikona počítá pouze klíče, které nejsou v potvrzené množině. Ostatní pozastavené položky, neodeslatelné dávky a čekající vazby se touto volbou nepotvrzují. Ikona proto může po potvrzení zůstat. Tlačítko **Zkusit odeslat znovu** je jiná akce s vlastními pravidly.

Preference se jmenuje `odmitnute_glykemie_potvrzeno_v1` a patří účtu v daném telefonu. Aktuální seznam osobních preferencí ji zahrnuje do úklidu při změně účtu. Není to serverový audit přečtení, synchronizace potvrzení mezi telefony ani smazání zdravotní historie.

## Selhání a životní cyklus

Čtení seznamu přes helper při chybě vrací prázdnou množinu. U nově otevřené ikony se tak odmítnutí raději znovu ukazují. Pokud selže získání samotné instance SharedPreferences, stránka jen zapíše diagnostiku a ponechá dosavadní stav. Příjem výsledku po zrušení widgetu nevolá setState.

Výjimka při zápisu zachová dosavadní potvrzení a zapíše diagnostiku; není zde samostatná uživatelská chybová zpráva. Běžné dokončení zápisu vrátí novou množinu a stránka ji použije.

**FIND-D3-631:** helper nevyhodnocuje bool vrácený `setStringList`. Při explicitně vloženém výsledku false původní stránka převzala novou množinu a skryla upozornění, i když syntetické úložiště uchovalo starý obsah. Tento důkaz ukazuje chybějící kontrolu výsledku, ne skutečný případ selhání telefonu. Pozdější načtení může upozornění vrátit.

Zápis zahájený před zrušením widgetu může doběhnout; mounted chrání aktualizaci UI, nikoli samotné uložení. Stránka ani helper neobsahují vlastní generační kontrolu účtu. Izolovaná sada neprokazuje ochranu celého přepnutí účtu při každém možném souběhu.

## Serverové změny a tombstony

**Zdrojová změna z 5. listopadu 2026:** `markSynced` nyní rozlišuje čekající opravu či smazání (`pending_update/deleted`). Těm podle UUID doplní jen serverové ID; ostatním shodným UUID také nastaví `synced` a místní čas. Obě větve jsou v místní transakci. [Podrobný postup a meze](rucni-glykemie-mistni-zmeny.md) neznamenají nový test databáze nebo celé synchronizace.

Tombstone podle serverového ID nastaví isDeleted=true a synced. Pokud telefon ještě nemá správné serverové ID, druhá metoda vyhledá místní UUID a současně ID doplní. Serverová úprava naopak může řádek obnovit přes isDeleted=false a přepsat hodnotu, čas a zdroj. Ochrana neodeslané místní úpravy není součástí jejího WHERE; musí ji dodržet volající synchronizace.

## Ověření a platnost

Přezkoumáno všech 55 definic DAO a všech pět definic potvrzovací služby ve snímku 20. října. Nových 27 kontrol vykonalo původní potvrzovací třídu, dva DAO helpery a dvě metody stavu ikony, včetně jejich vnořených funkcí. Úložiště, query výrazy, řádky, stream a Flutter stav měly výslovné RAM náhrady. Neprováděl se skutečný SQL dotaz, plugin, telefonní gesto ani změna účtu.

Zbytek reference DAO vychází z úplného čtení kódu. Samotné vykreslení panelu a ostatní UI větve touto sadou nově provedené nejsou. Doložená instalace APK 1.34.0+48 obsahuje tuto funkci, ale majitel hlásí, že ji nemohl ověřit kvůli nepřítomnému upozornění; [evidence vydání](../zmeny/vydani.md).

Celá navazující [reference ikony a panelu](../reference/mobile/sync-pozornost.md) nyní zahrnuje 51 definic ukazatele a 10 definic detailů. Potvrzení a opakované odeslání mají také stabilní pojmenované události, aby jejich význam nezávisel na pořadí callbacků v souboru. Zápis 27 kontrol se tím neopakuje.
