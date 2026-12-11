# Co v diagnostice znamená Uložit MAC

[Obě referenční karty](../reference/mobile/debug-rucni-mac.md) · [Místní nastavení](../reference/mobile/mistni-nastaveni.md) · [Technická příručka](README.md)

Tlačítko **Uložit MAC** v ruční části diagnostického průvodce Libre2Plus nejprve nastaví místní stav obrazovky a teprve potom zavolá asynchronní zápis. Proto je potřeba rozlišit přijatý text, zobrazený stav a dokončené uložení. Tento zdrojový popis nedokládá spojení se senzorem nebo provedený telefonní test.

## Kdy je vstup dostupný

Ruční řádek se ukazuje jen při `_l2pGuideMac == null`. Textové pole je svázáno s `_l2pMacController`; tento controller má vlastní deklaraci a jeho dispose je v životním cyklu stránky. Ostatní nastavování nebo nulování stavu průvodce je samostatný kontext. Z této podmínky neplyne, že bude ruční pole viditelné po libovolné předchozí akci.

Obsluha zaškrtnutí nemá vlastní busy nebo disabled větev. Zdroj pouze ořízne krajní mezery a převede text na velká písmena. Propustí délku alespoň 11. Neprovádí regex, kontrolu hex znaků či dvojteček, ověření úplné adresy o délce 17 ani dotaz na skutečný senzor. Pokud zůstane méně než 11 znaků, nemá tato větev přiřazení stavu, zápis ani vlastní chybové hlášení.

## Přesné pořadí účinků

1. Z controlleru se vytvoří lokální `final mac` po `trim().toUpperCase()`.
2. Při délce alespoň 11 zavolá rodič `setState`. Vnitřní closure přiřadí `mac` do nullable `_l2pGuideMac` a okolní `setState` požádá o překreslení.
3. Rodič následně získá `UserSettingsService` z `getIt` a zavolá `setLibre2PlusBleAddress(mac)`. Vrácenou `Future<void>` neawaituje ani nevrací jako výsledek tlačítka.
4. Převzatý setter čeká na `_storage.write` pod svým předdefinovaným klíčem. Není zde další vstupní validace, notifikace nebo přiřazení paměťové adresy v těle setteru.

Při překreslení s nenulovým `_l2pGuideMac` může ruční řádek zmizet a další samostatné tlačítko **Connect Direct** může splnit svoji podmínku adresy, pokud zároveň neběží `_l2pBleRunning`. To nepotvrzuje dokončení storage zápisu. Obě popsané closure samy BLE/NFC nespouštějí a neprovádějí handshake.

## Neúspěch, čas a kontext

Vlastní rodičovská closure nemá `try/catch`, čekání na výsledek, rollback, opakování nebo potvrzovací hlášení. Přiřazení stavu už předchází volání služby. Obsluha zde nevyhodnocuje chybu lookup ani neúspěšné dokončení Future. Nemá vlastní timeout, zámek proti opakovaným stiskům nebo generační kontrolu. Vnitřní closure pouze nastavuje pole, neukládá je.

Callback ani třířádkový setter nepředávají účet nebo server jako argument. Širší vlastnictví úložiště a správa klíčů zůstávají součástí služby nastavení; tento výřez je znovu neposuzuje. Nečetla se skutečná adresa, účet, storage obsah, předvolby nebo tokeny. UI zde pracuje s ručně dodaným textem, neodvozuje MAC z UID.

## Ruční scénáře a rozsah důkazů

- **MACSAVE2-01 (`NOT_EXECUTED`):** Jedenáct syntetických nehexadecimálních znaků po oříznutí projde délkovou branou. Následuje změna stavu a zahájení zápisu; formát ani dokončení nejsou potvrzené.
- **MACSAVE2-02 (`NOT_EXECUTED`):** Vnitřní callback jen převezme zachycený řetězec do pole State. Další úložné či BLE operace nejsou jeho součástí.
- **MACSAVE-B01 (`NOT_EXECUTED`):** Deset znaků po oříznutí nevyvolá přiřazení ani setter a nemá vlastní chybovou zprávu.
- **MACSAVE-B02 (`NOT_EXECUTED`):** Pozdější neúspěch asynchronního zápisu nemá v rodičovské closure větev pro vrácení stavu nebo zobrazení výsledku.
- **MACSAVE-B03 (`NOT_EXECUTED`):** Nenulová hodnota řídí skrytí vstupu a jednu podmínku jiného tlačítka; nedokládá připojení ani úspěšný handshake.

Vlastní rozsah tvoří dvě closure na řádcích 1673–1679 a 1676. Stav, controller a okolní UI jsou jen vymezený kontext. Tělo setteru na řádcích 1064–1066 je přesně shodné s přijatým archivním regionem; celý aktuální soubor nastavení má jiný otisk a není tím obnoven. Dřívější QA služby, celé State/build, dispatchery, BLE/NFC drivery a handshaky se neopakovaly. Scénáře nebyly spuštěny v aplikaci; skutečný zápis, připojení a chování na telefonu tím nejsou potvrzené.
