# Porozumět historii jídla a důvodu, proč se nenabízí dávka

[Uživatelská příručka](README.md) · [Jídlo a návrh dávky](jidlo-a-navrh.md) · [Technický výklad](../technika/historie-jidla-a-nabidka.md)

Historie zobrazená v telefonu a historie použitelná pro serverový návrh mají odlišný účel. Telefon ukazuje předchozí záznamy přiřazené podle katalogové identity a navíc označené shody pouze podle názvu. Návrh **Z historie** používá jen vybraná úspěšně vyhodnocená jídla s vlastní dávkou a odpovídajícím kontextem. Samotné tři záznamy v deníku proto neznamenají tři použitelné podklady.

Výběr místních výskytů v tomto návodu odpovídá APK 1.25.1: zahrnuje shodu podle identity i označenou shodu názvu. Podrobné vysvětlení serverové nabídky vyžaduje backend alespoň 1.37.8. Sestavení a instalace těchto vydání jsou doloženy na stránce [platnosti vydání](../zmeny/vydani.md); nový telefonní průchod dokumentátora tím proveden není. Doložené APK 1.26.0 používá upravené zdvořilé formulace, výběr místních výskytů ponechává.

## Kde začít

1. Otevřete kartu návrhu pro vybrané jídlo běžným [postupem zadání jídla](jidlo-a-navrh.md).
2. Pokud se dávka **Z historie** nenabízí, přečtěte blok pod návrhem nebo vysvětlením nedostatku dat. Hlavní řádek uvádí počet započtených podání a potřebné minimum, běžně tři.
3. Další řádky říkají, proč jiné protokoly nejsou použitelné. Zobrazují se pouze důvody s nenulovým počtem.
4. Předchozí výskyty si prohlédněte v části **Historie tohoto jídla**, případně v přehledu historických výskytů nebo v detailu katalogového jídla. Zápisy a dávky lze ověřovat samostatně také v [Deníku](denik.md).

Vysvětlující blok je dostupný v běžné kartě i ve dvou větvích nedostatku podkladů. Pokud se historie už nabízí nebo návrh skončil dříve kvůli jiné podmínce, blok může chybět. V druhém případě čtěte hlavní zprávu návrhu; nepřítomnost tohoto bloku neznamená, že všechny historické protokoly vyhovují.

## Co jednotlivé důvody znamenají

| Text nebo stav | Význam |
|---|---|
| **Tohle jídlo zatím v historii nemá žádný záznam.** | Server pro tuto katalogovou předlohu nenašel protokoly v dotazovaném rozsahu |
| **Čeká na vyhodnocení** | Protokol ještě nemá dokončené hodnocení; běžná fronta začíná po čtyřech hodinách |
| **Nelze posoudit** | Hodnocení skončilo bez úspěchu/neúspěchu, typicky kvůli nedostatečným CGM datům |
| **Neúspěšné** | Protokol nesplnil pravidlo úspěchu aplikace; samotný text „nevyšla v cíli“ je zkrácené vysvětlení, nikoli úplný vzorec |
| **Sdílený bolus** | Úspěšný protokol je označen jako sdílený; nevstupuje jako samostatné vlastní podání |
| **Bez vlastní dávky** | Úspěšný nesdílený protokol nemá dávkovou akci výslovně přiřazenou tomuto jídlu |
| **Jiné množství aktivního inzulinu** | Existují další použitelné protokoly, které dnešní návrh nezapočítal; server tento rozdíl označuje jako jinou skupinu IOB |

Každý protokol se zařadí podle první odpovídající podmínky. Jedno neúspěšné jídlo se proto současně nevypíše ještě jako sdílený bolus. Součet všech dílčích řádků nemusí být počet záznamů, které vidíte místně v telefonu: jedná se o serverové protokoly, jejich nejnovější verze a výběr pro konkrétní návrh.

Věta **„Nabídne se samo, až bude 3 úspěšných jídel s vlastní dávkou.“** popisuje hranici výběru historie. Stále musí být splněny další podmínky návrhu, například použitelné vstupy a bezpečnostní pravidla. Není zárukou, že přesně po třetím libovolném zápisu vznikne dávka.

Pro přesný význam úspěchu, čekání a mezery CGM pokračujte na [hodnocení jídla](../medicina/hodnoceni-jidla.md). Čtyři hodiny nejsou zárukou, že už v té chvíli bude dost dat nebo že okamžitě doběhne příslušná úloha.

## Když aplikace důvod nezná

| Situace | Co karta vysvětlí |
|---|---|
| Jídlo nemá serverové číslo | Nelze dohledat serverovou historii; může jít o položku mimo katalog nebo dosud neodeslané jídlo |
| Starší server pole neposílá | **„Proč přesně, nevíme — server důvod neposílá“** |
| Server pole poslal prázdné | **„Proč přesně, teď nevíme — server důvod tentokrát nespočítal“** |

Dva poslední stavy nejsou tvrzením, že historie neexistuje. Pokud server nemá podrobný výsledek a návrh přesto započítal alespoň tři podání, tento doplňkový blok se nezobrazuje. Při dočasném výpadku lze později otevřít nový návrh; nejde o samostatné potvrzení ani o úkon měnící uloženou dávku.

## Které místní záznamy patří k tomuto jídlu

Telefon ukazuje dvě skupiny. Nejdříve jsou záznamy přiřazené podle katalogových čísel. U běžných kladných čísel musí současně souhlasit uložený název. Za nimi následují další záznamy se stejným názvem, označené **podle názvu**. Mohou pocházet například z dřívějšího skenování, které založilo jinou katalogovou položku. Shoda názvu ovšem může znamenat i jinou potravinu stejného jména; toto omezení aplikace vysvětluje.

Velká písmena a mezery na krajích názvu se neberou v úvahu. Diakritika a mezery uvnitř názvu se zachovávají. Záznamy s katalogovým číslem nula se do žádné skupiny nezařadí. Událost právě zapsaného jídla se v kartě následného návrhu vynechá, aby nevypadala jako dřívější výskyt.

Každá skupina se řadí od nejnovějšího času, ale shoda identity má přednost před shodou názvu. Starší jistěji přiřazený záznam proto může být nad novější položkou „podle názvu“. Kompaktní karta ukazuje nejvýše tři řádky; přehled s listováním standardně pět. Při uplatnění tohoto limitu mohou dřívější shody identity obsadit všechna místa.

I bez jednoznačné místní položky katalogu se nyní hledají označené shody názvu. Teprve když se nenajde nic, karta vysvětlí, proč historii nelze spolehlivě přiřadit. Pokud místní položka existuje, prázdný výběr znamená jinou větev prázdného seznamu. Ani jedna větev nedokazuje, že nikdy neexistoval starší serverový záznam.

Načítání začíná posledními 500 jídelními událostmi obecně a až potom je filtruje. Starší výskyt mimo tento vstup může chybět. Přejmenování předlohy může změnit shodu kladně označených záznamů; v Deníku samotné události zůstávají.

Zobrazení historie nepřepisuje identifikátory ani dávky. Shody názvu se tím nestávají novými podklady serverové kalkulačky. Podrobnosti kompatibility starých čísel a pořadí větví uvádí [technická kapitola](../technika/historie-jidla-a-nabidka.md).

## Stav ověření

Původní serverové vysvětlení má 39 izolovaných kontrol a předchozí mobilní pravidla 34 kontrol. Rozšíření o shodu názvu, jeho použití v kompaktní kartě, přehledu s listováním a detailu jídla bylo 9. října znovu přečteno v aktuálním kódu. Nových 53 izolovaných kontrol mobilních pravidel a textů zahrnuje celá původní těla rozšířené historie, včetně priorit, UUID, nulového ID, řazení, názvů a zachování vstupu. Původních 34 se nepřeznačuje za nový běh. Skutečný telefonní průchod dokumentátora a snímky těchto stavů zatím chybí.

[Historie přímo v detailu katalogu](detail-jidla.md) má globální limit 500 místních událostí a obnovuje se novým otevřením stránky. Její prázdný stav sám nerozlišuje chybu čtení.

[Historie v dávkové kartě](karta-navrhu.md) ukazuje tři řádky a nejvýše pět grafických výskytů. Nápis „Zobrazit vše“ tento druhý limit nezruší.

[Detail jednotlivé konzumace](vyskyt-jidla.md) ukazuje okolí−1 až+4hodiny. Dávky v jeho seznamu jsou vybrané podle času a jejich přítomnost sama neprokazuje přiřazení k jídlu.

Čtecí serverový přehled posledních protokolů má vlastní limit 20 a může zahrnout neúspěšné, sdílené i neurčité výsledky. Jeho počet není automaticky počet použitelných podání pro návrh „Z historie“. [Podrobné rozlišení](../technika/bolus-potvrzeni-korekce.md).
