# Když může být tatáž dávka zapsaná dvakrát

[Inzulin a pera](inzulin-a-pera.md) · [Deník](denik.md) · [Přesné pravidlo](../medicina/dvoji-zapis-davky.md) · [Technický průchod](../technika/dvoji-zapis-davky.md)

Po ručním zapsání dávky můžete později načíst její záznam také z pera. Pokud aplikace najde podobný ruční záznam, nabídne kontrolu **Možná dvakrát zapsaná dávka**. Samotná shoda času a množství nerozhodne, zda skutečně šlo o jedno podání. Oba záznamy zůstávají uložené, dokud výslovně nepotvrdíte smazání ručního záznamu.

## Kdy se kontrola nabídne

Kontrola následuje po úspěšném načtení nových záznamů pera. Hledá ruční dávku nejvýše 30 minut před nebo po čase načtené dávky, s rozdílem množství nejvýše 0,5 U. Jsou-li u obou známé typy inzulinu, musí se shodovat. Prostřiky se do této kontroly nezahrnují.

Časy se porovnávají mezi záznamy; neznamená to „skenování do třiceti minut od ručního zápisu“. Pero můžete načíst později. Dotaz se po běžném opakovaném skenu nenabízí pro každý již známý záznam. Když okno skenování zavřete, dříve než se kontrola zobrazí, záznamy mohou být uložené a dotaz už se v tomto průchodu neotevře.

## Co udělat v dialogu

Porovnejte oba uvedené časy a množství s tím, co se skutečně stalo. Při více kandidátech aplikace nabídne postupně jednotlivé dvojice.

| Volba | Co aplikace provede |
|---|---|
| **Ano, je to tatáž** | Otevře ještě potvrzení **Smazat inzulín?** pro ruční záznam. |
| Potom **Smazat** | Odstraní ruční záznam z aktivní místní historie. Záznam načtený z pera ponechá; smazání se následně synchronizuje. |
| Potom **Zrušit** nebo zavření potvrzení | Oba záznamy ponechá. |
| **Ne, jsou to dvě dávky** | Oba záznamy ponechá a pokusí se zapamatovat, že tuto dvojici nemá znovu nabízet ani zvýrazňovat. |
| Zavření prvního dialogu bez volby | Oba záznamy ponechá; nevyřešená podobná dvojice může být zvýrazněná v Deníku. |

Hláška **Ruční záznam smazán — zůstává záznam z pera.** se vztahuje k dokončení místní cesty smazání. Sama nepotvrzuje, že už je stejný stav také na serveru. Při chybě se může zobrazit **Ruční záznam se nepodařilo smazat — zůstávají oba, zkontrolujte historii.** Zkontrolujte záznamy v Deníku; tento text používá aplikace i pro některé chyby ukládání odpovědi.

## Co znamená upozornění v Deníku

U nevyřešené dvojice se objevuje **Možná tatáž dávka zapsaná ručně i z pera (do 30 min) — zkontrolujte** (s ikonou otazníku). Není to důkaz dvojího podání ani automaticky rozhodnutá duplicita. Zvýraznění se počítá z právě načteného časového rozsahu Deníku. Pokud druhý záznam leží mimo něj, upozornění nemusí být vidět.

Dokud zůstávají oba záznamy aktivní, zůstávají také vstupem navazujících výběrů dávek. Samotné zobrazení upozornění žádný záznam z výpočtů nevynechává. Opravujte evidenci podle skutečného podání; toto upozornění není návrhem další dávky.

## Když se stejná dvojice objeví znovu

Odpověď **Ne, jsou to dvě dávky** se ukládá pouze v tomto telefonu. Aplikace drží nejvýše 300 posledních uložených dvojic; nejstarší mohou z evidence vypadnout. Při změně účtu se tento seznam uklízí. Ukládání nemá samostatné potvrzení úspěchu pro každý typ chyby, takže se odpověď také nemusela uchovat.

**Platnost a ověření:** funkce je součástí aktuálně doloženého [vydání](../zmeny/vydani.md). Popis vychází ze zdroje a 52 izolovaných kontrol pravidla a obsluhy voleb; tento dokumentační běh neprovedl skutečné NFC čtení ani průchod dialogy na telefonu. Vlastník oblasti: mobil / dávky.
