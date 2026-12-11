# Přenos dávek z pera a navazující evidence

[Rozcestník](../README.md) · [Uživatelský postup](../uzivatel/inzulin-a-pera.md) · [Výpočet IOB](../medicina/iob.md)

NFC čtení propojuje Android ovladač, Dart modely, přiřazení pera, lokální databázi, synchronizaci, IOB a evidenci spotřeby. Úspěšný přenos není jedna atomická transakce všech těchto vrstev. Je třeba odlišit chybu čtení, chybu zápisu dávky a chybu návazného odečtu náplně.

## Cesta importu

```mermaid
flowchart TD
  A[Akce Skenovat] --> B[PenScanGate: jedno čtení a pauza]
  B --> C[NFC ovladač a výsledek pera]
  C --> D{Známá konfigurace pera?}
  D -->|ne| E[Průvodce přiřazením typu]
  D -->|ano| F[Záznamy se známým množstvím]
  C --> G[Záznamy bez množství]
  F --> H[importPenScanDoses a lokální databáze]
  H --> I[Označení prostřiků]
  H --> J[Spotřeba náplně a jehla]
  H --> K[Čekající synchronizace]
  I --> L[Výběr skutečných dávek pro IOB]
  G --> M[PenUnknownDoseStore]
  M --> N[Ruční doplnění nebo odmítnutí]
```

`PenScanGate` drží procesový zámek a čas posledního skončení. Minimální mezera je pět sekund. Čekání bez detekovaného tagu má 90sekundový limit; po začátku přenosu se stav mění, aby se probíhající čtení nezaměňovalo s marným čekáním.

## Rozpoznání opakovaných záznamů

`importPenScanDoses` třídí dávky od nejnovější. Kandidáty hledá podle idempotentního klíče a také podle stejného pera a množství v okolí ±90 sekund; typ inzulinu se od změny K-RUN-1 (`534d2f78a`, 29. 10. 2026; je i ve vydaném APK 1.44.0+58) neporovnává a spárovaný starší řádek si ponechá svůj typ. Jeden existující záznam může při tomto skenu obsadit jen jedna vstupní dávka. Nově vložené řádky téhož průchodu se nepoužijí jako kandidáti pro potlačení další skutečné dávky.

Při více blízkých kandidátech se porovnává časová vzdálenost. Kandidát bližší některé dosud nezpracované dávce se pro ni rezervuje. Pokud je původní klíč již obsazen jiným záznamem, import vyhledá volný odvozený klíč. Po pěti po sobě rozpoznaných duplikátech import ukončí procházení starší historie. Tato optimalizace předpokládá návaznou historii pera; není to obecný nástroj pro úplné porovnání libovolně přeskupené databáze.

Při vložení vzniká nové místní UUID, původ `novopen6`, identifikátor pera, čas, množství, typ/podtyp a stav `pending`. Při předaném identifikátoru čekajícího jídelního návrhu jej dostane nejvýše první nová rychlá dávka v pořadí tohoto importu, tedy nejnovější vhodná. **Korekční token** se v současném kódu předává jinou cestou: import proběhne bez tohoto ID, po vyhodnocení prostřiků se podle [samostatného pravidla](korekce-a-pero.md) vybere nejstarší nová vhodná dávka v okně času korekce. Samostatný počet podezřelých dvojic stejných dávek slouží pro upozornění na možný prostřik; sám záznam automaticky nemaže.

## Význam prostřiku

`findAutoPrimeIds` je čisté pravidlo popsané v [návodu](../uzivatel/inzulin-a-pera.md#automaticky-rozpoznat-prostřik). `applyPenAutoPrime` načte časové okolí nových záznamů rozšířené o pravidlové okno, omezuje řádky na stejné pero, původ skenu a nesmazané dávky. `setIsPrimeByPenRule` mění příznak v databázi. Automatika může zpětně označit i dávku z minulého skenu, pokud nyní přibyl její následník.

`undoAutoPrime` vrátí `isPrime=false` a pokusí se uložit značku `reverted`. Selhání zápisu ochranné značky se loguje, ale nevynuluje úspěch samotného návratu dávky. V takové poruchové větvi proto nelze slibovat trvalé zabránění novému automatickému označení. Mapa značek je omezená, nejde o neměnný audit všech historických rozhodnutí.

## Náplň a odložený odečet

`onNfcDosesImported` odečítá kladná množství z nových importů ne starších než evidovaná výměna náplně. Množství pod nulou se nepřipouští; výsledek se ořízne na nulu. Prostřik spotřebu zachovává. Jehla má vlastní čas výměny a počítá kladné importované záznamy po něm.

`applyNfcDeductWithDebt` čte uložený dluh odečtu, pokusí se ho vynulovat před použitím, provede odečet a při nevyřešeném výsledku vrací dluh do úložiště spolu s množstvím nových dávek, s horní mezí nastavenou službou. Rozlišuje nenalezené pero, vypnuté hlídání, stav bez odečtu, úspěch a selhání. Tato evidence pomáhá zopakovat spotřebu po selhání dalšího kroku, ale nenahrazuje databázovou transakci spojující dávky s konfigurací v preferencích.

Ruční `onDoseRecorded` při nepředaném sériovém čísle volí sledované pero podle typu a poslední volby. To je heuristické přiřazení pro evidenci spotřeby, nikoli identifikace původu dávky. Ruční doplnění záznamu neznámé velikosti používá běžný místní zápis a samostatné označení neúplného záznamu jako vyřešeného; tento navazující zápis může selhat nezávisle.

## Chyby a ověření

Ovladač a obrazovka odlišují nezachycené pero, přerušení tagu, ukončení relace perem, chybnou polohu kolečka a neznámou konfiguraci. Při posuzování IOB je podstatný i stav neznámých množství: nejsou automaticky převedena na nulu ani zahrnuta do součtu.

Dokumentováno čtením konkrétních implementací ve [snímku](../zmeny/vydani.md). Způsob párování, návratu prostřiku a obnovy odečtu potřebuje při změně ověřit scénáře s opakovaným skenem, dvěma podobnými dávkami, změnou náplně, chybou místního zápisu a následnou synchronizací. Text netvrdí nové ověření fyzického pera ani atomické zpracování všech navazujících úložišť.

Úplná [služba automatických prostřiků](prostriky-pera.md) je nyní významově popsaná a izolovaně vykonaná. [Záloha per](pera-zaloha-a-barvy.md) odděluje místní stav náplně, serverovou kopii konfigurace a samostatné mapování podtypu IOB; uvádí také přesné meze obnovy modelu a vlastnictví.

[Kontrola možného dvojího zápisu ručně a z pera](dvoji-zapis-davky.md) vysvětluje podobnost záznamů, výslovné rozhodnutí a zachování nevyřešených dvojic.

[Úplná obsluha skenovacího panelu a importu](nfc-sken-a-import.md) doplňuje přesné pořadí, tokeny, časovače a poruchu částečného vložení. Její sada 62 izolovaných kontrol používá RAM okolí a není fyzickým testem pera.
