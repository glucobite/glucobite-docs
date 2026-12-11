# Import paměti pera a význam rozpoznané duplicity

[Medicínská příručka](README.md) · [Technický tok](../technika/nfc-sken-a-import.md) · [Uživatelský postup](../uzivatel/inzulin-a-pera.md#načíst-dávky-přes-nfc) · [Podobné dávky v Deníku](denik-zvyrazneni.md)

**CALC-PEN-IMPORT-DEDUP.** Toto aktivní pravidlo rozhoduje, zda záznam právě čtené paměti vytvoří nový místní řádek. Ovlivňuje vstupy pro IOB, přiřazení návrhu a evidenci náplně. Neověřuje fyzické podání inzulinu. Stejný čas nebo množství samy nepotvrzují totožnost dvou událostí.

## Implementace a vstupy

Pravidlo implementují `importPenScanDoses`, `_samePenRecord`, `_absDiff` a `_nextFreePenKey` v `pen_scan_helper.dart`. Volá je skenovací panel a další importní průchody, například průvodce pera. Místní DAO poskytuje vyhledání podle klíče a časového rozsahu; driver poskytuje již interpretované dávky a jejich identifikátory. Parametry tvoří seznam známých dávek, `userId` a případné ID jídelního návrhu.

Dávka nese U, čas, typ/podtyp, název inzulinu, sériové číslo a idempotentní klíč. Záznamy neznámé velikosti mají oddělené úložiště a do tohoto číselného seznamu se nepřevádějí jako nuly. Helper sám nezavádí další kontrolu kladnosti či konečnosti množství, dostupnosti účtu ani věku dávky. Tyto předpoklady musejí být splněny vstupní cestou.

## Rozhodnutí pro každou dávku

1. Seřadit kopii vstupu od nejnovějšího času. Shodný čas nemá další rozlišovací klíč.
2. Najít dosavadní řádek s přesným idempotentním klíčem. Toto vyhledání neomezuje čas ani smazání.
3. Má-li vstup neprázdnou sérii, doplnit dosavadní aktivní řádky v uzavřeném okně **±90 sekund**, se stejnou sérií a přesně stejným množstvím. Typ inzulinu se od K-RUN-1 (`534d2f78a`, 29. 10. 2026; je i ve vydaném APK 1.44.0+58, [evidence vydání](../zmeny/vydani.md#nasazeni-run8-20261106)) neporovnává: dávka znovu přečtená po přepnutí typu pera se tak neuloží podruhé s novým typem a spárovaný starší řádek si ponechá svůj původní typ. Každé localId mezi kandidáty pouze jednou.
4. Zaznamenat pro pozdější upozornění aktivní neprostřikové dvojče z dřívějšího skenu. Zde se ještě nepoužívá množina již obsazených kandidátů.
5. Vyřadit kandidáty vložené tímto průchodem a kandidáty již spárované jiné vstupní dávce. Ostatní seřadit podle absolutní vzdálenosti času.
6. Kandidáta ponechat dosud nezpracované dávce stejné série a množství, pokud je její čas k němu **přísně blíž**. Rovnost vzdáleností tuto rezervaci nevytváří. Vybrat prvního zbývajícího.
7. Při shodě zvýšit počet duplikátů. Po **pěti po sobě jdoucích** známých záznamech ukončit průchod; starší zbytek už nezkoumat. Nově vložená dávka tento průběžný počet nuluje.
8. Bez shody vložit nový místní `pending` řádek a zaznamenat jeho ID, aby tentýž průchod nepohltil další skutečnou událost. Vznikne nové UUID a DB původ `novopen6`; do řádku se předá účet, množství, čas a inzulin.

Vyhledání podle přesného klíče je samostatná cesta. Existující tombstone s tímto klíčem zabrání novému vložení i mimo 90sekundové okno; re-sken jej neoživuje. Kandidát podle klíče se neověřuje znovu stejnou sadou polí jako časové okolí. Správnost klíče a jeho návaznosti na konkrétní záznam je proto důležitý předpoklad.

Algoritmus není globální optimální párování všech záznamů. Pracuje postupně podle času a místně rezervuje bližšího kandidáta. Ukončení po pěti duplikátech je výkonové pravidlo projektu pro předpokládanou souvislou paměť pera; neprokazuje úplné porovnání libovolně neúplné místní historie.

## Kolize klíče a jídelní návrh

Pokud původní klíč v DB existuje, ale řádek se nemohl použít jako odpovídající kandidát, zkoušejí se driverové varianty pro výskyt **2 až 50**. Přeskočí se původní klíč a vybere první aktuálně volný. Po vyčerpání se použije náhodný UUID. Nově vložený objekt vrácený volajícímu nese skutečný uložený klíč, aby se spotřeba i další vazby opíraly o stejnou identitu.

Není zde společný zámek vyhledání a vložení. Souběžný import může mezitím vybraný klíč obsadit a DB vložení odmítne. Samotné hledání volného klíče není rezervace.

Předané ID jídelního návrhu dostane nejvýše první nová `rapid` dávka v sestupném pořadí, tedy nejnovější vhodná. V této fázi ještě nebylo provedeno navazující automatické označení prostřiků. Korekční návrh z vlastní tokenové cesty má [jiné pravidlo](../technika/korekce-a-pero.md) a import tehdy toto obecné ID nedostává.

## Dvojčata a příklady

Po vložení se pro každý nový záznam zjistí, zda měl starší aktivní dvojče, nebo zda je ve stejném skenu jiný záznam stejné série a množství v okně 90 sekund (typ se neporovnává). Výsledný `suspectedPrimeCount` počítá takové **nové řádky**, nikoli počet párů. Dvě blízké nové dávky mohou dát počet 2. Jde o podnět ke kontrole, automatické smazání ani označení `isPrime` se zde neprovádí.

| Syntetická situace | Očekávaný výsledek |
|---|---|
| První sken dvou 2 U ve 12:00:00 a 12:00:30, i se stejným vstupním klíčem | Dvě vložené události s rozdílnými skutečnými klíči; podezřelé jsou oba nové řádky. |
| Tentýž sken znovu, čas posunut o pět sekund | Oba řádky se najdou jako dřívější; nula nových. |
| Dřívější 2 U ve 12:00:00, nový klíč ve 12:01:30 | Při shodné sérii je to kandidát duplicity na hraně okna. |
| Druhý čas 12:01:30.000001 | Časové okolí už starý řádek nezahrne; bez shody klíče nový záznam. |
| Dřívější 2 U, nový záznam 2,000000001 U | Přesná rovnost množství se nesplní; samotná blízkost času jej nesloučí. |
| Dřívější 2 U rychlého inzulinu ve 12:00:00, nový záznam 2 U téhož pera s bazálním typem ve 12:00:40 | Kandidát duplicity bez ohledu na typ: nový řádek nevznikne a starší si ponechá svůj typ (ručně odvozeno, nespuštěno). |
| Dřívější řádek ve 12:01:00, nové časy 12:01:30 a 12:01:01 | Starý řádek se rezervuje bližšímu 12:01:01; vzdálenější se vloží. |
| Pět známých záznamů a za nimi dosud neznámý starší | Průchod skončí po pěti; nejstarší nový záznam se při tomto běhu nevloží. |

## Částečný zápis a ověření

Vložení probíhá postupně bez jedné obalující transakce. Pokud druhé vložení vyhodí chybu, první může zůstat. Závěrečná smyčka připomínek se provede až po celém průchodu, takže v tomto poruchovém scénáři neproběhne. Opakování první řádek už považuje za známý; příslušná nová obsluha se provede jen pro skutečně doplněný zbytek. To je důvod kontrolovat po chybě existující záznamy i navazující evidenci, nikoli z chybové hlášky odvozovat nulový výsledek.

Sada 62 izolovaných kontrol vykonala 22. 10. 2026 import ve verzi před K-RUN-1 (soubor SHA256 `0c523569d64d2c440113dbf9475cd5756707728eeeb520348966ce155b9e9205`), tedy ještě s porovnáním typu, a související helpery včetně tehdejších příkladů a částečného selhání. Pro současnou verzi bez porovnání typu se znovu nespouštěla; příklad s rozdílným typem je jen ručně odvozený. RAM DAO napodobuje aktivní uzavřený časový dotaz a neomezené vyhledání klíče, nikoli skutečný Drift/SQL. Generování UUID a driverových variant klíče má výslovnou náhradu. Tato sada neověřuje NFC protokol, skutečnou náplň, fyzické podání, synchronizační server ani klinickou výkonnost.

Původ heuristiky dokládá současná implementace a její dokumentovaná návaznost na rozhodnutí projektu. Pro okno 90 sekund, přesnou rovnost množství ani ukončení po pěti duplikátech zde není předkládán externí klinický důkaz. Odborné schválení pravidla z dokumentačních testů neplyne.
