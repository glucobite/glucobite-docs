# Upravit detail jídla a jeho pozdní vzestup

[Uživatelská příručka](README.md) · [Katalog jídel](potraviny-a-katalog.md) · [Výživová pole](vyzivova-pole.md) · [Fotografie](fotografie.md) · [Historie jídla](historie-jidla.md)

Detail slouží ke správě jedné obvyklé položky vašeho katalogu. Obsahuje její název, porci, živiny, fotografii, oblíbenost, případné zadání pozdního vzestupu a minulé výskyty. **Změna katalogu není oprava již snědeného jídla.** Konkrétní výskyt otevřete z historie nebo z [Deníku](denik.md).

Otevřete **Menu → Katalog jídel** a klepněte na položku. Základní údaje se čtou z telefonu. Karta pozdního vzestupu navíc vyžaduje, aby položka už existovala na serveru a odpověď byla dostupná. Platnost jednotlivých novějších funkcí, zejména AI původu, určuje [evidence vydání](../zmeny/vydani.md).

## Upravit katalogové údaje

1. V kartě **Jídlo** zkontrolujte, že jste otevřeli správnou položku.
2. Upravte název, výchozí porci a jednotku. Sacharidy i nepovinné výživové údaje se vztahují k celé výchozí porci; hmotnost porce zůstává v gramech i při hlavní jednotce kus.
3. Pod **Typ** zvolte kategorii. Opětovná volba vybrané kategorie ji může zrušit. Pokud kategorie zatím nejsou k dispozici, lze údaje uložit bez nich.
4. Podle potřeby změňte přepínač **Oblíbené**.
5. Opravte případné chyby čísel a klepněte na **Uložit** nahoře nebo v dolní části karty.
6. Po hlášce **Uloženo** zkontrolujte znovu načtené hodnoty. Pro přenos na server sledujte také [synchronizaci](synchronizace.md).

Tlačítka se objeví po změně pole, kategorie nebo oblíbenosti. Prázdné sacharidy či makra znamenají neznámý údaj; nula je známá nulová hodnota. Desetinná čárka i tečka jsou podporované. Podrobnosti a meze pětice volitelných polí popisuje [návod výživových údajů](vyzivova-pole.md).

Během ukládání vyčkejte a neupravujte další pole: stránka nyní nemá samostatný stav, který by zamkl celé ukládání, a dokončené načtení může novější rozepsaný text přepsat. Opakované klepnutí může spustit více ukládání. Při odchodu zpět stránka nemá vlastní potvrzovací otázku pro neuložené změny. Fotografie a serverová deklarace níže se ukládají samostatně; odchod je nevrací.

## Když se údaje neuloží nebo nepřenesou

| Situace | Co udělat |
|---|---|
| Číselné pole ukazuje chybu | Opravte zápis podle [pravidel čísel](vyzivova-pole.md). Hlavní porce musí být kladná. |
| Uložit nereaguje při prázdném názvu | Doplňte název. V této situaci zatím chybí vlastní chybová hláška. |
| Telefon údaj přijme, ale synchronizace ho odmítne | Zkontrolujte serverové rozsahy níže a stav čekající úpravy. Místní přijetí není potvrzení serverové platnosti. |
| Po otevření trvale běží načítání | Zavřete a znovu otevřete detail. Pokud se stav opakuje, použijte [diagnostiku](diagnostika.md); vlastní chyba čtení jídla či fotografie se na této stránce nemusí zobrazit. |
| „Jídlo nenalezeno“ | Vraťte se do katalogu a zkontrolujte aktuální seznam. Nejde o stejné hlášení jako výpadek serverové karty. |
| Po úspěšné hlášce chybí změna na jiném zařízení | Ověřte přenos. Hláška potvrzuje dokončení místního ukládacího kroku, nikoli úspěšnou synchronizaci. |

Server očekává název dlouhý 2–255 znaků, jednotku 1–50 znaků, hlavní výchozí množství od 0,01 do 2000 a známé sacharidy od 0 do 2000 g. Pro sacharidy navíc používá osobní strop z profilu. Tato obrazovka všechny tyto podmínky předem nekontroluje. Neobcházejte chybu náhodným změněním množství; ověřte správnou jednotku a referenční porci. Prázdná jednotka se při místním uložení doplní na **ks**.

Pokud je jídlo označeno **AI odhad**, jeho hodnoty lze po kontrole výslovně potvrdit. Přesný [postup potvrzení](potraviny-a-katalog.md) vysvětluje, proč je tlačítko při neuložených změnách nedostupné a jak zmizí AI označení.

## Změnit fotografii

Klepnutím na obrázek nebo zástupný kruh otevřete **Vyfotit** a **Z galerie**. Pokud obrázek existuje, nabídka obsahuje také **Odebrat foto**. **Dlouhé podržení existující fotografie ji odebere přímo, bez dalšího potvrzení.**

Fotografie má vlastní uložení a přenosovou frontu; hlavní tlačítko Uložit k ní není potřeba. Zrušení výběru ponechá předchozí obrázek. Změna se může zobrazit místně i při nezdařeném zařazení do fronty. Podrobnosti serverové podpory, historických fotografií a odebrání jsou v [příručce fotografií](fotografie.md).

## Zadat nebo odvolat pozdní vzestup

Karta se jmenuje **Pizza efekt (druhý vzestup)**. Jde o vlastnost katalogové položky a její porovnání s dostupnou historií. Samotné zadání zde neurčuje počet jednotek inzulinu a nezapisuje podání dávky. Význam serverového hodnocení vysvětluje [karta opožděného vzestupu](../medicina/druha-davka.md).

1. Zapněte nebo vypněte **Toto jídlo má druhý vzestup** podle údaje, který chcete o této položce uložit.
2. Při zapnutí se objeví **Za jak dlouho po jídle (min)**. Pro známý čas použijte celé číslo od 20 do 300. Pole lze ponechat prázdné, pokud konkrétní čas nezadáváte.
3. Klepněte na **Uložit** přímo v této kartě. Akce komunikuje se serverem; nečeká na hlavní katalogovou frontu.
4. Vyčkejte na hlášku a zkontrolujte obnovený přepínač, čas a případný rozdíl proti měření.

Nepište do tohoto pole desetinná čísla ani text. Chybný zápis, například 60,5 nebo abc, se nyní může odeslat jako prázdný čas bez vysvětlení. Naproti tomu celé číslo mimo rozsah server odmítne. Během ukládání čas dále neupravujte: pole zůstává dostupné, ale odpověď může vaši novější změnu přepsat.

Vypnutý přepínač a zrušené zadání nejsou stejné:

| Akce nebo stav | Význam |
|---|---|
| Uložit vypnutý přepínač | Výslovně zadáváte, že položka druhý vzestup nemá |
| **Zrušit moje zadání** | Odvoláte ruční vyjádření; výsledný pohled se opět řídí měřením |
| **Nezadáno — rozhoduje měření** | K položce není uložené ruční ano/ne |
| Karta se vůbec neukáže | Může chybět serverové ID nebo selhat čtení; není to důkaz nepřítomnosti jevu |

Když uložení oznámí chybu, zůstanou rozepsané hodnoty na obrazovce. Po obnovení spojení nejprve detail znovu otevřete a zkontrolujte serverový stav: některé chyby mohou nastat až při tvorbě odpovědi po zápisu. Tato karta nemá vlastní offline frontu ani viditelné tlačítko opětovného načtení.

## Porozumět shodě a rozporu

Zdrojový štítek může říkat **zadali jste vy**, **naměřila aplikace** nebo **vaše zadání i měření**. Zobrazuje se při výsledném kladném stavu; chybějící štítek tedy sám neznamená, že žádné ruční vyjádření není uložené.

Při nedostatku dat karta vysvětlí počet vyhodnocených záznamů a potřebné minimum. Při naměřeném jevu může uvést četnost. Počty neznamenají počet všech jídel v lokální historii a nejsou individuálním doporučením dávky.

Při rozporu může karta nabídnout:

- **Nechat moje** — ponechá uložené ruční vyjádření a zaznamená, že jste viděli aktuální měření.
- **Přijmout naměřené** — převezme aktuální naměřenou přítomnost a čas.

Po vyjádření mohou tlačítka zmizet, ale text rozporu zůstane. Pokud se měřený podklad později změní, aplikace může nové rozhodnutí znovu vyžádat. Tuto volbu nezaměňujte s označováním již podané dávky **Byla to pizza dávka?**, které má [samostatný návod](pizza-oznaceni.md).

## Projít historii jídla

Pod **Historie → Minulé výskyty tohoto jídla** jsou místní události. Nejprve se zobrazí skupina přiřazená podle identity jídla, potom skupina pouze se stejným názvem; uvnitř každé skupiny jsou novější záznamy výše. Celý seznam proto nemusí být jednou souvislou časovou řadou.

Štítek **podle názvu** upozorňuje, že může jít o jinou katalogovou položku stejného jména, například starší samostatné přidání ze skeneru. Klepnutím na řádek otevřete konkrétní událost. Její miniatura pochází z fotografie tohoto výskytu, nikoli automaticky z právě zobrazeného katalogového obrázku.

Historie hledá pouze mezi 500 nejnovějšími místními jídelními událostmi celkem. Starší výskyty této potraviny proto mohou chybět. Seznam se navíc během jednoho otevření detailu automaticky neobnovuje po přejmenování ani po návratu z úpravy události; pro nové načtení detail zavřete a otevřete z katalogu znovu.

Hláška **Zatím žádné výskyty** může nyní vzniknout i při chybě čtení. Neprokazuje úplnou absenci historie. Pokud záznam očekáváte, zkontrolujte [Deník](denik.md), datum a identitu položky.

## Stav ověření

Celý modul má 100 významových karet. Bylo provedeno 74 izolovaných kontrol jeho původních řídicích metod a 19 kontrol příslušných původních serverových validačních tříd. Databáze, služby, fotografie a UI byly v běhu výslovné paměťové náhrady; na skutečném telefonu tento postup ještě nebyl přijat. Technické souvislosti a přesné hranice popisuje [detail jídla v implementaci](../technika/detail-jidla.md).

[Prohlídka konkrétního výskytu](vyskyt-jidla.md) vysvětluje graf, fotografie a okolní dávky. Opravy konzumace se provádějí podržením jídla v Deníku, odděleně od této katalogové předlohy.
