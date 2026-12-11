# Zásoby inzulinu a senzorů

[Rozcestník](../README.md) · [Pera a náplně](inzulin-a-pera.md) · [Senzory](senzory.md) · [Upozornění](upozorneni.md) · [Výpočet zásoby](../technika/zasoby.md)

**Menu → Zásoby** vede počet zásobních kusů inzulinu a senzorů. Inzulin uvnitř právě používaného pera se sleduje zvlášť v jeho kartě. Jeden kus zásoby, jedna jednotka inzulinu a jeden záznam dávky představují různé údaje.

Návod popisuje současný zdroj aplikace. [Přehled vydání](../zmeny/vydani.md) rozlišuje zdroj, sestavenou APK a doloženou instalaci; tento návod není novým průchodem v telefonu.

## Přidat zásobu

1. Otevřete **Menu → Zásoby** a zvolte **Přidat zásobu** s ikonou plus. Při prázdném seznamu můžete použít také stejnojmenné tlačítko u prázdného stavu.
2. Ve formuláři **Nová zásoba** vyberte **Senzory** nebo **Inzulín**.
3. Vyplňte **Počet v zásobě** a další pole podle druhu níže. Počet začíná prázdný; údaje převzaté ze senzoru nebo pera jej za vás nevyplní.
4. Před potvrzením ještě jednou zkontrolujte předvyplněná pole. Údaje z propojení nebo konfigurace pera mohou dorazit až po otevření formuláře a změnit předchozí volbu.
5. Zvolte **Uložit**. **Zrušit** formulář zavře bez odeslání změn.

### Senzory

**Typ senzoru** při přidávání nabízí **Libre 2 Plus** a **Dexcom One+**. Nejde o seznam všech CGM modelů podporovaných ostatními částmi aplikace.

| Pole | Předvyplnění a význam |
|---|---|
| **Typ senzoru** | Libre 2 Plus; pokud je označené jen propojení Dexcomu a ne Libre, může se předvybrat Dexcom One+. Propojení samo nerozpoznává skutečný model senzoru. |
| **Dní na jeden senzor** | Libre 2 Plus: 15; Dexcom One+: 10. Po změně typu se dny znovu předvyplní. |
| **Upozornit při počtu ≤** | Výchozí 2 kusy; jde o počet v zásobě. |

Při úpravě starší položky může v nabídce zůstat její původní název. Pokud nerozpoznaný starší název znovu vyberete, aplikace při předvyplnění dnů používá náhradní hodnotu 14; zkontrolujte zobrazené pole. Tyto hodnoty patří evidenci zásob a nezaručují skutečnou životnost výrobku.

### Inzulín

Vyberte **Typ inzulínu**: **Krátký** nebo **Pomalý** (ve starším APK **Dlouhý**), potom název v poli **Inzulín**.

- **Krátký:** Fiasp, NovoRapid, Humalog, Apidra, Lyumjev nebo Rychlý inzulín.
- **Pomalý:** Tresiba, Lantus, Levemir, Toujeo, Abasaglar nebo Bazální inzulín.

Nová položka začíná typem **Krátký**, hodnotou **IU na jedno pero** 300 a prahem **Upozornit při dnech ≤** 14. Tento práh je v odhadovaných dnech, zatímco senzorový práh je v kusech. Počet představuje zásobní pera či náplně; ověřte, kolik jednotek má právě váš zásobní kus. Předvolby evidence neurčují dávkování.

Pokud jsou načtená uložená pera, nový inzulínový formulář nabídne **Předvyplnit z pera (volitelné)**. Při jediném peru může údaje doplnit automaticky. Přebírá typ, název a kladný údaj o **plném objemu náplně**, nikoli aktuálně zbývající inzulin. Počet kusů ani nové dávky tím nevznikají; nepřikládáte kvůli tomu pero k NFC. Údaje zůstávají upravitelné.

Při přepnutí **Krátký / Pomalý** se může vybraný název vymazat a budete jej muset zvolit znovu. Objem se tím sám nepřepočítá. U starší položky může zůstat původní název nebo se typ odhadne z názvu; před uložením údaje ověřte.

### Číselná pole a práh

Server přijímá následující rozsahy; místní kontrola formuláře je jednodušší, takže samotné uzavření formuláře ještě neznamená přijetí serverem.

| Údaj | Přijímané rozmezí |
|---|---|
| Počet v zásobě | 0 až 10 000 kusů, možné je i desetinné množství |
| IU na jedno pero | 1 až 10 000 jednotek na kus |
| Dní na jeden senzor | 1 až 90 celých dní; zadaná desetinná hodnota se při odeslání zaokrouhlí |
| Práh upozornění | 0 až 10 000; podle druhu v kusech nebo dnech |

**Při úpravě ponechte práh vyplněný.** Prázdný nebo nečitelný práh se může odeslat jako prázdná hodnota, kterou server při úpravě neumí uložit. Prázdné pole proto nepoužívejte jako vypnutí upozornění. Číselná nula se od prázdného pole liší. Jde o [známou mez úpravy zásob](../technika/zasoby.md), nikoli o potvrzení, že se změna uložila.

## Upravit celkový stav

Na kartě zvolte ikonu tužky **Upravit zásobu**. Opravte **Počet v zásobě**, název, parametry nebo práh a zvolte **Uložit**. Změna počtu zde nastavuje nový celkový stav; není to přičtení dalších kusů.

Druh již založené položky **Senzory / Inzulín** se editací nemění. U inzulínové položky můžete změnit **Krátký / Pomalý**. **Zrušit** zavře formulář bez odeslání jeho změn.

## Odečíst jeden kus

**−1 · Vyměněno** odečte z dané položky jeden zásobní kus; počet neklesne pod nulu. Tlačítko neotevírá další potvrzovací formulář a nevytváří záznam dávky. Samotný stisk také neprokazuje fyzickou výměnu nebo aktivaci senzoru.

Při výměně náplně v kartě pera může následovat samostatný odečet zásob. Před dalším ručním odečtem ověřte výsledek, aby se tentýž kus neodečetl dvakrát; podrobnosti jsou v [návodu per a náplní](inzulin-a-pera.md).

## Doplnit další kusy

1. Na kartě zvolte **Doplněno** s ikonou plus.
2. Otevře se dialog **Doplnění zásob**, pole **Kolik kusů jste přidali?** začíná hodnotou 1.
3. Zadejte kladný přidaný počet a zvolte **Doplnit**. Můžete zadat i desetinné množství.

Jde o **přírůstek**, nikoli nový celkový stav. **Zrušit** nic nepřidá. Potvrzení prázdného nebo nečitelného textu dialog zavře bez doplnění; totéž platí pro nulu. Dialog k tomu nemusí ukázat zvláštní validační hlášku. Množství jednoho doplnění je nejvýše 10 000 a výsledný celkový stav server omezí na 10 000.

## Když operace skončí chybou

Po neúspěšném odečtu nebo doplnění může chybová hláška nabídnout **Zkusit znovu**. Použijte tuto konkrétní nabídku: zachovává původní klíč operace a u doplnění také stejné množství. Současný server tak rozezná již provedenou operaci po ztracené odpovědi a neopakuje změnu počtu.

Nové samostatné stisknutí **−1 · Vyměněno** nebo **Doplněno** zahajuje novou operaci s novým klíčem a může počet změnit znovu. Při běžné chybě samotného obnovení seznamu se navíc opakování skladové operace nemusí nabídnout.

Chyba může přijít **až po změně na serveru**, při zpracování odpovědi, novém načtení nebo místní kopii. Nejprve proto ověřte obnovený seznam. Zvlášť po chybě přidání nezakládejte stejnou položku znovu bez kontroly výsledku; nové založení nemá stejné rozpoznání opakování jako odečet a doplnění.

## Obnovit seznam a rozlišit chybové tlačítko

V seznamu je obnova tažením dolů. Gesto závisí na dostupném rolování; u krátkého nebo prázdného obsahu se nemusí nabídnout. Stránka sama pravidelně nenačítá nové údaje.

Pokud se ukáže **Zásoby se nepodařilo načíst**, tlačítko **Přidat zásobu** přímo pod touto chybou nyní **pouze obnovuje seznam**. Formulář neotevře, přestože má stejný text jako přidávání s ikonou plus. Novou položku otevřete tlačítkem s plus nebo přidáním v prázdném stavu.

Spinner znamená probíhající načítání. Chybový ani nezobrazený seznam neznamená nulovou zásobu. Stránka tyto změny odesílá přímo na server; nemá stejnou místní frontu zápisů jako Deník.

## Smazat položku

Ikona koše **Smazat** odstraní položku **bez dalšího potvrzení**. Použijte ji pro odstranění celé evidence položky, ne pro odebrání jednoho kusu. Pokud následně přijde chyba, po obnovení zkontrolujte, zda už položka nezmizela.

Smazání nemění fyzický sklad, nevytvoří podanou dávku a nemaže historii dávek. Samo také nestáhne již zobrazené upozornění na tuto zásobu.

## Co znamená výdrž a neznámá spotřeba

U senzorů se odhad skládá z počtu kusů a dnů na kus. Karta v řádku **Zbývá** ukazuje počet a případně přibližnou výdrž; obě čísla zaokrouhluje na celé hodnoty. Údaj automaticky nezahrnuje stav právě používaného senzoru a nezaručuje jeho životnost.

U inzulinu server odhaduje rezervu z počtu kusů a jednotek na kus, potom ji porovnává se zaznamenanou denní spotřebou příslušného typu z posledních 14 dní. Neúplná historie nebo nesprávný typ se promítnou do odhadu. Karta ukazuje celé dokončené dny směrem dolů; údaj o denní spotřebě má pod 10 jednu desetinu, od 10 se zobrazuje celé číslo.

Bez použitelné historie se ukáže **Spotřeba inzulínu zatím neznámá**. Neznámý počet dní není nula dní a položka s kladným počtem pak nemusí být označená **Dochází**. Nulový počet kusů je nízká zásoba i bez známé spotřeby. Při neznámé výdrži se na kartě neukazuje ani denní spotřeba.

Karta právě používaného pera má jinou místní historii a výpočet než zásobní kusy. Počet dní na kartě pera a v zásobách proto nemusí být stejný. [Technické vysvětlení výpočtu](../technika/zasoby.md) popisuje přesná okna a meze.

## Upozornění na docházející zásoby

Zvýraznění **Dochází** přebírá stav vypočtený serverem. Po načtení se aplikace pokouší uložit také místní kopii pro službu na pozadí. Tato kopie může bez dalšího načtení zůstat stará; sama neměří fyzický sklad a nemá obecnou časovou expiraci.

Služba upozorňuje na nově zjištěnou nízkou zásobu a stejný trvající nízký stav běžně neoznamuje při každé kontrole. Po zjištění dostatečného stavu se možnost dalšího upozornění znovu uvolní. Změna na serveru, nový seznam, místní kopie a oznámení jsou ale oddělené kroky: z jednoho samotného nelze poznat, že všechny další uspěly.

Zobrazený seznam ani záznam oznámení nepotvrzuje, že je systém skutečně doručil nebo že jste je přečetli. Oznámení závisí také na oprávněních a chodu aplikace. Po doplnění nebo opravě proto zkontrolujte nový seznam; samotný zápis není potvrzením budoucího upozornění.

[Obrazové scénáře tohoto návodu](../media/statistiky-a-zasoby.md) jsou připravené; snímky telefonu zatím chybějí.

[Naskladnění v úvodním průvodci a po přidání pera](naskladneni-v-pruvodci.md) vytváří nový řádek; vlastní zásobu tam doplňujte pouze tehdy, když má vzniknout nová položka.
