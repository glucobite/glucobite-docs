# Ruční dávka a pozdější záznam z pera

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/dvoji-zapis-davky.md) · [Přesné pravidlo](../medicina/dvoji-zapis-davky.md) · [Reference](../reference/mobile/dvoji-zapis-davky.md) · [Úklid účtu](uklid-uctu.md)

Funkce propojuje již uloženou ruční dávku s nově importovaným záznamem pera. Účelem je nabídnout člověku kontrolu možného dvojího zápisu. Na rozdíl od deduplikace opakovaného NFC importu sama neodstraňuje ani neslučuje podobné záznamy. Nejde ani o automatické rozpoznávání prostřiku.

**Vlastník:** mobil / dávky. **Stav:** implementovaná funkce doloženého [vydání](../zmeny/vydani.md). Významový přezkum 20. října zahrnuje celý nový párovací modul a vymezené obsluhy v `pen_scan_helper.dart`; celý velký skenovací modul tím není popsán. Skutečný telefonní průchod zůstává oddělený od izolovaného ověření.

## Cesta od importu k rozhodnutí

```mermaid
flowchart TD
    A[Import nových dávek z pera] --> B[Existující označení prostřiků a následné kroky importu]
    B --> C{Okno skenu stále připojené}
    C -->|ne| Z[Uložené záznamy zůstávají]
    C -->|ano| D[Vyhledat podobné ruční dávky]
    D --> E[Dialog jedné dvojice]
    E -->|zavřít| Z
    E -->|dvě dávky| F[Uložit výjimku pro dvojici v telefonu]
    E -->|tatáž| G[Další potvrzení smazání ručního záznamu]
    G -->|zrušit| Z
    G -->|smazat| H[Existující místní tombstone a obnova připomínky]
    H --> I[Zkusit synchronizaci]
    F --> Z
    Z --> J[Deník označí nevyřešené podobné dvojice]
```

Volající předá `imported.inserted`, tedy nové dávky s klíčem skutečně použitým při uložení, a `autoPrimeInsertedKeys` jako výjimky. Běžný import již před dotazem může spustit synchronizaci, přepočet IOB a navazující přiřazení návrhu. Dotaz tedy není blokující brána před prvním přenosem dávky na server.

`najdiDvojiZapisy` zpracovává vstupní dávky postupně. Pro každou nevyloučenou dávku požádá DAO o časové okolí ±30 minut. Skutečný `InsulinDoseDao.getByTimeRange` používá obě meze včetně, vynechává smazané řádky a řadí od nejnovějších. Další filtr odstraní prostřiky, neruční řádky, již přiřazená ruční ID a zapamatované výjimky. Potom zvolí kandidáta s nejmenší vzdáleností času.

Jedno ruční ID se v tomto průchodu nabídne nejvýše jednou. Pořadí nových dávek proto může změnit výsledek; nejde o globální optimalizaci všech dvojic. Při shodné vzdálenosti nemá třídění skenovací větve druhé kritérium. Rozdíl množství funguje jako filtr, nikoli jako další skóre pořadí.

## Zápis odpovědi a skutečné smazání

| Obsluha | Účinek a návrat |
|---|---|
| `provedOdpovedDvojiZapisu`, odpověď null | Bez zápisu, false. |
| Odpověď `dveDavky` | `DvojiZapisVolby.ulozDveDavky`, pak false. |
| Odpověď `tataz` | `akceTatazDavka`, další callback potvrzení a případná cesta smazání. |
| `akceTatazDavka`, potvrzení false | Bez smazání, false. |
| `akceTatazDavka`, potvrzení true | Čeká na `smazatDavkuZHistorie`, pak true. |

`smazatDavkuZHistorie` volá `markDeletedLocally(rucni.localId)` a následnou bezpečnou reconciliaci dávkové připomínky. DAO zapisuje `isDeleted=true`, stav `deleted` a nový čas místní změny. Řádek a jeho idempotentní klíč zůstávají v databázi. Samotná nová obsluha výběru nepočítá IOB; změnou aktivních řádků ale mění jeho navazující vstupy.

Návrat true znamená dokončení této asynchronní cesty. Obsluha nepřebírá počet změněných řádků DAO a před smazáním znovu neověřuje podobnost, aktuální obsah kandidáta ani generaci účtu. Uživatelský souhlas a stav úložiště nejsou uzavřené do jedné databázové transakce.

Vnější funkce `zeptatSeNaDvojiZapisyPoSkenu` vytvoří kandidáty jednou a postupně otevírá dialogy. Ověřuje `context.mounted` před a po prvním dialogu. Po smazání může zobrazit hlášku a při registrovaném `SyncService` spustit nečekaný následný sync; jeho chybu pouze loguje. Potvrzení smazání ani snackbar nejsou potvrzením přijetí serverem.

## Paměť odlišných dvojic

Klíč dvojice je `ruční localUuid | importovaný idempotencyKey`. Množství a čas v něm nejsou. Změna těchto hodnot při zachovaných identitách proto sama neodstraní dříve zapamatovanou výjimku.

Preference `u14_dvoji_zapis_dve_davky_v1` obsahuje seznam. Zápis odstraní stejné klíče právě vybrané dvojice, přidá ji na konec a zachová posledních 300 položek. Ostatní duplicitní položky může ponechat; až čtení je převádí na množinu. Nejde o čas expirace ani serverovou historii rozhodnutí.

Čtení při chybě vrátí prázdnou množinu. Zápis chybu propouští, ale nevyhodnotí bool false vrácené `setStringList`. Izolovaná zkouška doložila návrat bez výjimky při neuchovaném seznamu. Uživatel pak nemá samostatnou zprávu o neuložené výjimce a dvojice se může znovu označit. Služba také nemá vlastní mutex ani ochranu proti souběžným zápisům či změně účtu během čekání.

`AccountSwitchCleanup.prefsOsobni` obsahuje tuto preferenci i potvrzení odmítnutých glykémií. Běžný úklid je odstraní, ale celý blok osobních preferencí je postupný: výjimka u dřívějšího klíče přeskočí zbývající; false z remove se neověřuje. Deset nových izolovaných kontrol vykonalo celý původní modul s paměťovými závislostmi a tyto meze potvrdilo.

## Deník a chyby

Deník načítá odpovědi při inicializaci a při změně záložky. Dvojice počítá z dávek v `state.items` aktuálního rozsahu ještě před textovým filtrem seznamu. `nevyreseneDvojiZapisy` vrací mapu oběma směry a pouze doplňuje popisek. Při shodné vzdálenosti ponechá první ruční záznam ve svém vstupu; tím se liší od neurčené rovnosti třídění skenovací větve.

Pokud nelze načíst preference nebo vyhledat kandidáty, vnější obsluha jen zapíše chybu do logu. Uvnitř jednotlivé volby používá při výjimce společný text o neúspěšném smazání, a to i při chybě ukládání odpovědi „dvě dávky“. Samotné získání lokalizace je před vnějším try; komentář „nikdy nehází“ proto nelze chápat jako bezpodmínečnou vlastnost všech vstupů.

## Co bylo skutečně ověřeno

Sada 52 kontrol vykonala původní párovací službu, formátování a obsluhu odpovědí včetně původního helperu smazání. Závislosti DAO, preference a připomínka byly výslovné náhrady v paměti. Zahrnuté jsou hranice času a U, známý/neznámý typ, nejbližší záznam, vyloučení a opakované využití, mapa historie, limit 300, chyby úložiště, zavření, zrušení i potvrzení.

Dalších 10 kontrol patří úklidu účtu. Původní Flutter dialogy, navigace, Drift SQL, fyzické NFC, systémová úložiště, skutečné mazání ani numerický výpočet IOB se nespouštěly. Tyto výsledky nejsou klinickým ověřením pravidla.
