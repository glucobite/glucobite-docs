# Uspořádat akce pod tlačítkem plus

[Uživatelská příručka](README.md) · [Přehled](prehled.md) · [Nastavení](nastaveni.md) · [Jak nabídka funguje](../technika/nabidka-akci.md)

Tlačítko **+** uprostřed dolní lišty otevírá nabídku **Rychlá akce**. Můžete si změnit pořadí jejích dlaždic a některé skrýt. Upravujete pouze nabídku: změnou pořadí či skrytím se nic nezapíše do zdravotní historie a nemění se nastavení alarmů ani výpočet dávky.

**Platnost:** současná implementace U10, součást sestavené mobilní verze 1.31.2+45. [Evidence vydání](../zmeny/vydani.md) rozlišuje sestavení a skutečnou instalaci; tato dokumentace nedokládá novou instalaci této verze na telefon. Vlastník: mobil / navigace. Postup ověřen proti kódu a izolovanými kontrolami 17.10.2026; skutečná gesta, čtečka obrazovky a snímky zatím nejsou ověřeny.

## Odkud začít

Na některé ze čtyř hlavních záložek otevřete prostřední **+**. Pokud je otevřená klávesnice, tlačítko se skrývá; nejprve ji zavřete. Stránky otevřené přes celou obrazovku mohou být nad hlavní lištou, takže se nejdřív vraťte na hlavní záložku.

Výchozí nabídka má následující pořadí. Uložené osobní rozvržení je může změnit.

| Dlaždice | Co otevře |
|---|---|
| **Léčba hypo** | Dialog pro [záznam skutečně přijatých záchranných sacharidů](lecba-hypo.md). Samotné klepnutí ještě nevytvoří záznam. |
| **Tlak** | Zadání krevního tlaku; souvislosti v [profilu a měřeních](profil-a-mereni.md). |
| **Glykémie** | [Ruční zápis glykémie](senzory.md). |
| **Inzulín** | [Zápis inzulinu](inzulin-a-pera.md). |
| **Korekce** | [Korekci bez jídla](korekce.md); tato dlaždice zabírá celou šířku řádku. |
| **Pero** | Nabídku [načtení inzulinového pera](inzulin-a-pera.md). |
| **Jídlo** | Běžné [zadání jídla](jidlo-a-navrh.md). |
| **Jídlo s AI** | Zadání jídla pomocí odhadu asistenta s následnou kontrolou. Otevření samo nevytvoří záznam ani nepotvrdí dávku. |
| **Jídlo bez katalogu** | Ruční zadání jídla bez nutnosti nejprve vytvořit katalogovou položku. Otevření samo nic neukládá. |

## Přesunout nebo skrýt dlaždici

1. Otevřete **+ → Rychlá akce**.
2. Klepněte na **Upravit**, případně některou dlaždici dlouze podržte. Zobrazí se **Úprava nabídky** se seznamem všech dlaždic včetně skrytých.
3. Přetáhněte řádek za úchyt na nové místo, nebo použijte šipky **Posunout výš** a **Posunout níž**. Šipka na příslušném konci seznamu je vypnutá.
4. Chcete-li dlaždici skrýt, klepněte na její ikonu oka. Skrytá dlaždice zůstává v editoru zesvětlená s označením **Skryto**. Opětovným klepnutím ji zobrazíte.
5. Klepněte na **Hotovo**. Vrátíte se do běžné nabídky v novém pořadí; nabídka se tímto tlačítkem nezavírá.
6. Nabídku zavřete a znovu otevřete přes **+**. Ověřte, že uspořádání zůstalo zachováno.

**Léčba hypo nelze skrýt.** Místo oka je u ní zámek s vysvětlením; přesunout ji můžete. Toto pravidlo platí také při načtení uloženého rozvržení. V editoru klepnutí na ovladače upravuje nabídku; běžné klepnutí na dlaždici mimo editor otevírá její pracovní postup.

Změny se předávají k uložení po každém přesunu nebo přepnutí viditelnosti. Neexistuje samostatné **Uložit** ani **Zrušit změny**. Zavřením nabídky se již provedené úpravy nevracejí. Při aktivním systémovém omezení animací se při vstupu do úprav nepoužije kývání; rámečky a ovladače zůstávají.

## Najít skryté akce a obnovit výchozí stav

Pokud je něco skryté, v běžné nabídce je odkaz **Skryté dlaždice: N · Upravit**. Otevře stejný editor jako **Upravit**. Znovu zobrazte požadovanou dlaždici ikonou oka.

Tlačítko **Obnovit výchozí** v editoru vrátí výchozí pořadí a zobrazí všechny dlaždice. Změna nastane hned, bez dalšího potvrzovacího dialogu. Neobnovuje smazaná zdravotní data, nemění rozvržení karet Přehledu a nemaže ostatní nastavení. Úvodní tip se tím znovu nezapíná.

## Uložení, změna účtu a potíže

Rozvržení se ukládá v tomto telefonu. Nabídka je neposílá na server, takže nepředpokládejte stejné pořadí na druhém zařízení. Při [změně účtu](ucet-a-data.md) osobní úklid odstraní rozvržení i údaj o již nabídnutém tipu.

| Co pozorujete | Co zkontrolovat |
|---|---|
| Dlaždice chybí | Otevřete **Upravit** nebo patičku skrytých dlaždic a zkontrolujte oko. |
| Po dalším otevření se vrátí staré pořadí | Ukládání mohlo selhat. Editor chybu samostatně neoznamuje; zkuste změnu a ověřte ji opětovným otevřením. |
| Vrátilo se celé výchozí pořadí | Může jít o obnovení výchozího stavu, změnu účtu nebo nečitelné místní nastavení. Samotná nabídka nerozliší příčinu. |
| Tip se neukázal | Údaj o tipu se ukládá před otevřením nabídky. Jeho nepřítomnost neznamená, že se nabídka nedá upravit; použijte **Upravit**. |
| Chci zrušit již provedený přesun | Přesuňte dlaždici zpět, nebo použijte **Obnovit výchozí**. Zavření nabídky nefunguje jako vrácení změn. |

Plánované snímky `MEDIA-U10-MENU` a `MEDIA-U10-EDITOR` zatím nebyly pořízeny; nejsou zde nahrazené ilustračními obrázky vydávanými za aplikaci.

## Nabídka při zvětšeném písmu

Zdrojový mobil 1.32.0+46 skládá běžné dlaždice při velkém písmu pod sebe a respektuje horní systémový okraj. Pořadí ani vaše skryté položky se tím nemění. Dlaždice se tak mohou vejít až po posunutí listu; konkrétní zařízení a200%písmo zatím čekají na dokumentační průchod. [Přesná hranice a rozsah změny](../technika/pruvodce-a-stavove-texty.md#velké-písmo-v-nabídce-plus).

## Co otevření akce znamená

Klepnutí nejprve zavře nabídku a potom otevře vybranou stránku nebo dialog. Otevření **Inzulín**, **Pero** nebo **Léčba hypo** samo ještě nevytváří záznam podání ani léčby; dokončení a výsledek ověřte v příslušném postupu. Pokud některou volbu nevidíte, zkontrolujte také **Upravit** a skryté položky. Samotné zavření nabídky není potvrzením provedené akce. [Přehled cílů a meze ověření](../technika/hlavni-ramec-a-akce.md).
