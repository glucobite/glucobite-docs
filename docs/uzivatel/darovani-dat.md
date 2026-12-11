# Darování dat pro výzkum

[Uživatelský rozcestník](README.md) · [Souhlasy](souhlasy.md) · [Technický tok mobilu](../technika/darovani-dat-mobil.md)

Darování dovoluje vašemu serveru připravit zašifrovaný balíček zdravotních dat pro výzkum GlucoBite. Aktuální schránková větev nabízí odeslání serverem a podle stavu také ruční stažení a sdílení. Co je právě dostupné, ukazuje stav darování; nabídka v mobilu sama nepotvrzuje převzetí výzkumným příjemcem. Zapnutí je dobrovolné a je určené dospělému člověku darujícímu vlastní data. Odmítnutí nemění výpočet dávky ani upozornění na glykémii.

Návod popisuje poslední doložené zdroje. Konkrétní dostupnost sestavení, nasazení serveru a doklady instalace uvádí jediná [matice vydání](../zmeny/vydani.md). Přítomnost funkce v kódu, číslo verze ani datum commitu samy neprokazují její nasazení nebo průchod telefonem. Aktuální stav zjistíte na jeho stránce; výchozí konfigurace zdrojů není ověřením skutečného nastavení vašeho serveru. [Podklady návodu](../vyvoj/overeni-dokumentace.md).

## Co balíček znamená pro soukromí

Data jsou **pseudonymizovaná**: používají jiná označení a posunutý kalendář, ale nejsou anonymní. Průběh glykémie, čas dne a další okolnosti mohou ve spojení s jinými informacemi člověka určit. Darovat můžete bez kontaktu, nebo s ním: když zapnete [dobrovolný kontakt](#dobrovolný-kontakt), příjemce dostane váš e-mail spolu s daty. Posunuté datum na kartě nebo v náhledu není původní datum vaší zdravotní události. Zachování místního času a přechodů letního času má další meze vysvětlené v [popisu formátu](../technika/darovani-dat-format.md).

Do základního rozsahu patří také **názvy jídel, včetně vlastních názvů tak, jak je zapisujete**. Například název obsahující jméno člověka nebo místo může prozradit další údaje. Názvy jídel nemají samostatný vypínač. Volné poznámky a fotografie mají odlišné zacházení a do tohoto exportu se nečtou. Text „Nikdy neodchází“ nesmí být vykládán jako odstranění libovolného osobního údaje, který jste vložili přímo do názvu jídla.

Příjemce má vlastní šifrovací klíč. Průvodce ukáže jeho jméno a krátký otisk; můžete jej porovnat s důvěryhodně zveřejněným otiskem GlucoBite. Samotné zobrazení názvu příjemce není ověřením jeho identity. Pokud aplikace upozorní, že příjemce přepsalo nastavení serveru, pokračujte jen tehdy, pokud této změně rozumíte a chcete danému příjemci data předat.

V nasazeném backendu 1.56.11 (8. 12. 2026), stejně jako v 1.56.6 až 1.56.10, má souhlas s darováním znění bez označení NÁVRH (poprvé nasazené 16. 11. 2026): data se uchovávají nejdéle 24 měsíců, akademický partner zatím není určen a jméno a kontakt správce výzkumu uvádějí Dokumenty k darování. Server ho vede jako novou verzi souhlasu; kdo souhlas udělil k dřívější verzi, má podle záznamu projektu dostat výzvu k potvrzení nového znění. Na backendu 1.55.1 (12.–16. 11. 2026) měl souhlas v nadpisu dovětek „(NÁVRH)“, začínal větou, že čeká na schválení advokátem, a lhůta uchování a předání akademickému partnerovi v něm byly označené „[doplní se]“. Nové znění odkazuje na cestu Menu → Darovat data pro výzkum, kterou má i nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71); ve starším APK 1.46.0+60 darování otevřete přes Nastavení. Podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026); server je vede ve stavu „schváleno“ (`approved`) a jejich texty se tím nezměnily. Jiné právní posouzení, například znění souhlasu popsaného výše, ani posouzení dopadů a skutečné zapnutí provozovatelem dokumentace nepotvrzuje. Řiďte se zněním, které vám při udělení souhlasu skutečně zobrazí váš server.

## Kde darování najdete

1. Ve spodní liště otevřete **Menu**.
2. Zvolte v části **Záznamy & data** řádek **Darovat data pro výzkum**. Starší APK 1.46.0+60 a dřívější tento řádek v Menu nemají; v nich zvolte v části **Aplikace** řádek **Nastavení** a v něm v části **Soukromí** řádek **Darovat data pro výzkum** s podtitulem „Dobrovolné, jen s vaším souhlasem“.
3. Otevře se stránka **Darování dat**. V novější verzi s řádkem v Menu tato položka v **Nastavení** v části **Soukromí** zůstává. Stránku lze otevřít také v **Souhlasy a soukromí dat → Darování dat pro výzkum**. V Souhlasech je stav a odkaz; běžný přepínač pro udělení tohoto účelu tam není.
4. Po návratu ze stránky do Souhlasů se jejich stav znovu načte. Stav „uděleno“ v Souhlasech sám neznamená, že právě probíhá příprava nebo že jste něco odeslali.

Řádek v Menu přibyl úpravou aplikace z 13. 11. 2026, kterou obsahuje i nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71). Starší sestavení aplikace, včetně APK 1.46.0+60, ho ještě nemají; tam darování otevřete přes Nastavení. Od téže úpravy se na obrazovkách darování plovoucí tlačítko **+** neukazuje, takže nezakrývá tlačítka dole na stránce. Spodní lišta záložek zůstává.

**Nabídka na Přehledu.** Aplikace má na Přehledu jednorázovou nabídku **Chcete pomoci výzkumu diabetu?**; starší APK 1.46.0+60 ji nemá. Nabídka se ukáže nejdřív 24 hodin po prvním otevření Přehledu ve verzi, která ji má, jen když váš server darování nabízí a vy darování nemáte zapnuté, neudělili jste k němu souhlas ani nemáte vytvořené označení dárce. V APK 1.46.2+62 nainstalovaném 17. 11. 2026 je nabídka samostatně pod kartou glykémie. Může se ukázat i tehdy, když karta glykémie zrovna žádnou hodnotu nemá, pokud Přehled místo úvodní obrazovky bez dat ukazuje seznam karet. Ve starším APK 1.46.1+61 je nabídka uvnitř karty glykémie a ukáže se jen tehdy, když má karta glykémie k dispozici nějakou hodnotu glykémie (dokud ukazuje, že data nejsou, nabídka se neukáže a 24 hodin se nezačne počítat). Karta glykémie má pevnou výšku; když se v ní nabídka ukáže, karta přeteče a podle projektového záznamu z 16. 11. 2026 může uříznout tlačítka nabídky i graf ([známé problémy](../zmeny/zname-problemy.md)). Když aplikace stav darování nezjistí, nabídka se neukáže. Tlačítko **Teď ne** ji odloží nejméně o 30 dní a po druhém **Teď ne** se už neukáže. **Už se neptat** ji vypne hned. **Zjistit víc** otevře stránku **Darování dat** a počítá se stejně jako **Teď ne**. Samotná nabídka nic nezapíná ani neodesílá. Volby si pamatuje jen tento telefon. Nejde o systémové oznámení. Odmítnutí nemění výpočet dávky ani upozornění na glykémii. [Popis jednotek karty](../reference/mobile/prehled-darovani-karta.md).

Na stránce můžete použít **Obnovit** v horní liště nebo táhnout seznam dolů. Aplikace tím znovu čte serverový stav a seznam; neodesílá balíček. Během některých akcí jsou akční tlačítka šedá. Opakované obnovování nepřináší potvrzení doručení dat.

## Jak číst stav a nedostupnost

Podrobný [průchod stavem a dokumenty](darovani-stav-a-dokumenty.md) vysvětluje každé tlačítko, načítání, prázdný seznam a návrat po chybě. Hlavní karta rozlišuje nedostupnost, zapnutí a vypnutí; nedostupnost má přednost i při dříve zapnutém darování. Čtěte řádek Proč. Zapnout vede do samostatného průvodce, pauza není odvolání.

Horní Obnovit a tažení seznamu dolů načtou stav znovu. Během obnovy může zůstat starý obsah; selhání samostatného seznamu balíčků může skončit prázdným seznamem i při načtené hlavní kartě. Samotné prázdno proto není spolehlivý důkaz, že na serveru nic nečeká.

Automatický schránkový popisek vychází z odpovědi serveru, nikoli z měření jeho práce. Poslední odeslání, stažení a výzkumný import jsou různé události. Při uvedeném kontaktu nebo domácnosti se zobrazují jejich samostatné volitelné údaje. Odvolací kód lze při dostupné místní kopii otevřít tlačítkem Zobrazit odvolací kód.


## Zapnutí krok za krokem

Když je funkce dostupná a vypnutá, zvolte **Zapnout darování**. Průvodce má sedm kroků. Při nedostupnosti ukáže důvod a nenabídne běžné pokračování; při chybě načtení může nabídnout nový pokus. Celý podrobný průchod včetně kontaktu, domácnosti a samostatného souhlasu cyklu je v [příručce průvodce](darovani-pruvodce.md).

### 1. Proč a komu

Přečtěte účel, upozornění na pseudonymitu, názvy jídel a dobrovolnost. Zkontrolujte příjemce a jeho otisk. Varování o přepsaném příjemci nepřehlížejte. **Pokračovat** přejde k výběru; tím ještě neudělujete souhlas.

### 2. Co darovat

Základ tvoří glykémie ze senzoru, dávky inzulinu, jídla se sacharidy a názvy, záchranné sacharidy, nastavení léčby a výměny senzoru. Základní přepínače jsou uzamčené na zapnuto. Když tento rozsah předat nechcete, darování nezapínejte.

Další kategorie dodává server. Současný katalog rozlišuje tuky/bílkoviny/vlákninu/energii, návrhy dávky a vaše rozhodnutí, uložený aktivní inzulin, upozornění a výsledek, Garmin, Ouru, Health Connect, tělesné údaje a cyklus. U nového výběru jsou známé volitelné kategorie vypnuté. U dříve uložených voleb se může obnovit vaše předchozí zapnutí; cyklus má zvláštní pravidlo níže. Ikony a popisky upozorňují na deklarované riziko rozpoznání člověka. „Zatím žádná data“ je informace o současném obsahu, nikoli zákaz samotného přepínače.

Do daru mohou patřit také základní údaje z profilu, například věkové pásmo, pásmo délky diabetu a pohlaví. Tělesné údaje a cyklus mají samostatné kategorie podle současného serverového katalogu. Přesný rozsah rozhoduje server a načtené znění souhlasu; jeho vysvětlení není ověřením vyplněnosti vašeho profilu. [Serverový tok](../technika/darovani-dat-backend.md).

#### Těhotenství a menstruační cyklus

Kategorie cyklu se ukáže jen tehdy, když aplikace načetla její samostatné znění souhlasu. Při novém otevření průvodce začíná vypnutá, i když byla v dřívějším výběru zapnutá.

1. Zapněte přepínač této kategorie. Otevře se stránka **Souhlas: těhotenství a menstruační cyklus**.
2. Přečtěte celý předaný nadpis a text.
3. Chcete-li pokračovat, zaškrtněte samostatné potvrzení a zvolte **Souhlasím a zapnout**. Bez zaškrtnutí je tlačítko nedostupné.
4. Návrat přes **Zpět** nebo systémový odchod kategorii tímto pokusem nezapne. Když text chybí, uvidíte vysvětlení a potvrzení zůstane zakázané.

Současný backend tuto kategorii naplňuje uloženým stavem těhotenství; menstruační data zatím nesbírá. Název obrazovky a souhlasu proto nepotvrzuje existenci takových záznamů.

Tato podstránka potvrzuje výběr místně. Serverový samostatný souhlas se zapisuje až při závěrečném zapnutí darování. Samostatná stránka text sama znovu nenačítá; při problému se vraťte a řešte načtení textů v průvodci. Chybějící přepínač sám neprokazuje, že na serveru nemáte žádná historická data cyklu.

#### Dobrovolný kontakt

Pokud server tuto volbu podporuje, můžete zapnout **Připojit můj e-mail, abyste mě mohli kontaktovat**. U nových voleb je vypnutá; dříve uložená hodnota se obnovuje. Aplikace upozorní, že připojení adresy zásadně mění možnost spojit balíček s konkrétním člověkem. Vyplněný e-mail dostane příjemce spolu s daty a může je s vámi spojit; bez zapnuté volby se e-mail k datům nepřikládá.

Po zapnutí se objeví pole **E-mail**. Prázdná nebo místně nesprávně zapsaná adresa ukáže **Zadejte platný e-mail** a nepovolí pokračování z tohoto kroku. Kontrola ověřuje pouze tvar adresy. Neověřuje její doručitelnost a nezaručuje, že projde přísnější serverovou kontrolou délky.

#### Dobrovolné označení domácnosti

Volba **Označit, že jsme jedna domácnost (bez jmen)** dovoluje připojit společné náhodné označení balíčkům na témže serveru. Umožňuje jejich propojení; absence jmen sama není zárukou anonymity. Volbu zapínejte jen tehdy, pokud její význam chcete přijmout. Starší server může některou nebo obě nové volby skrýt.

**Pozor při vypínání dříve uložených voleb:** když v průvodci vypnete kontakt i domácnost současně, současná implementace nemusí jejich vypnutí odeslat. Nespoléhejte proto pouze na místní přepínače a následné Hotovo. Po zapnutí zkontrolujte serverový stav a v editoru **Změnit kategorie a interval** obě volby výslovně uložte. Editor odesílá také známé hodnoty false. Již předané balíčky nebo adresy u příjemce tím zpětně nemizí.

### 3. Jak často

Tento krok nyní zobrazuje vysvětlení denní přípravy a podmíněného automatického odesílání. **V průvodci již není volič Denně/Týdně/Měsíčně.**

Skutečný použitý interval však závisí na načteném nastavení:

| Načtený údaj | Co průvodce odešle při zapnutí |
|---|---|
| Platně uložené 1, 7 nebo 30 dnů | Zachová tuto hodnotu. |
| Údaj chybí nebo je nepodporovaný | Použije nový výchozí 1 den. |

Věta o denním režimu tedy sama nemění dříve uložených 7 nebo 30 dnů. Samostatný editor nastavení stále volbu intervalu má. Přípravu řídí server, nikoli přesný časovač telefonu; další předpokládaný termín se zobrazuje zvlášť.

Příslib „vždy jen nová data od minula“ na obrazovce čtěte s mezemi exportu. Některé proudy mají překryvy a znovu čtená okna, takže se položky mohou úmyslně opakovat. [Čtení a příprava balíčků](../technika/darovani-dat-balicky.md).

### 4. Náhled

Po vstupu počkejte na dokončení přípravy. Zobrazí se počty, posunuté období, upozornění na základní profilové údaje, názvy jídel a serverový seznam odstraněných údajů. Rozbalte **Přesný obsah ukázky**, chcete-li číst vrácený text.

Počty nad ukázkou nejsou počet řádků malé ukázky. Serverový vzorek vychází z krátkého časového okna a používá dočasný posun; nejde o přesný obsah všech budoucích darů. Prázdné počty mají vlastní vysvětlení. Pokud se náhled nepodaří, přečtěte důvod a použijte **Zkusit znovu**.

Mobil nepovolí další krok během načítání ani bez vráceného modelu. Neověřuje ovšem úplnost každého jeho pole. Když údaje nedávají smysl nebo rozsahu nerozumíte, vraťte se a výběr prověřte před udělením souhlasu.

### 5. Souhlas

Přečtěte skutečně načtený nadpis i celý základní souhlas ze serveru. Jazyk tohoto textu se může lišit od jazyka ovládání. Odkaz **Dokumenty k darování** otevírá související dokumenty k darování; nenahrazuje právě zobrazené znění. Ve starších sestaveních, včetně APK 1.46.0+60, má odkaz ještě dovětek „(NÁVRH)“. Samotný nadpis souhlasu posílá server: backend 1.55.1 (nasazený 12. 11. 2026) ho měl s dovětkem „(NÁVRH)“. Znění upravené 13. 11. 2026 je bez něj a server ho posílá v nasazeném backendu 1.56.11 (8. 12. 2026) stejně jako ve všech backendech nasazených od 16. 11. 2026. [Dokumenty a stav](darovani-stav-a-dokumenty.md).

Když text nebo jeho verze chybí, aplikace vysvětlí problém a nepovolí zapnutí. Zvolte **Zkusit znovu**; chybějící právní text nenahrazujte odhadem.

Samostatně zaškrtněte **Souhlasím s textem výše** a **Je mi 18 let nebo víc a daruji jen svá vlastní data**. Potom použijte **Souhlasím a zapnout darování**. Při zvolené kategorii cyklu aplikace navíc zapisuje její samostatný souhlas. Místní checkbox dospělosti není kontrola dokladu ani ověření skutečného věku.

Operace má několik částí: základní souhlas, případný souhlas cyklu, zapnutí, pokus o uložení kódu a případné uložení kontaktu/domácnosti. Chyba pozdější části automaticky nevrací dřívější úspěch. Pokud se zobrazí chyba nebo se průběh přeruší, zkontrolujte zvlášť stránku Darování a Souhlasy. Nepředpokládejte, že se neuložilo vůbec nic.

### 6. Odvolací kód

Server vydává kód jednorázově. Mobil se jej hned po zapnutí pokusí automaticky uložit do zabezpečeného úložiště telefonu. Karta jasně ukáže úspěch, nebo větu **Kód se do telefonu nepodařilo uložit. Zkopírujte si ho prosím.** Při neúspěchu nabídne **Uložit do telefonu** jako nový pokus. Dále můžete použít **Kopírovat** a **Sdílet**. Sdílení zde předává samotný text kódu; příjemce a vhodné místo uchování vybíráte vy.

**Před Pokračovat zkontrolujte, že jste si kód opravdu uchovali.** Toto tlačítko odstraní jeho viditelnou kopii a přejde na Hotovo i při neúspěšném uložení, bez dalšího potvrzení. Zpět z kódového kroku může na neuložení upozornit; po ručním úspěšném opakování ukládání může toto varování ještě vycházet ze staršího příznaku rodičovské stránky. Při rozhodování sledujte výsledek karty a vlastní uchovanou kopii.

Pokud server řekne, že kód ukázal dříve, průvodce jej znovu nevydá. Jednorázové vydání se eviduje před odesláním odpovědi, takže ztracená odpověď nemusí jít prostým opakováním napravit. Váš server kód uchovává pro přípravu odvolací zprávy; při ztrátě serveru je důležitá vaše další kopie. Nepovažujte neúspěšný přenos za prokázané nezapnutí darování.

### 7. Hotovo

Stránka připomene zapnutí a může uvést přibližný další termín. Pokud selhalo následné uložení kontaktu nebo domácnosti, uvidíte zvláštní zprávu, že **darování je zapnuté, ale volby se nepodařilo uložit**. Zkontrolujte je v editoru a uložte znovu. Jestli odejdete už z kódového kroku, tuto pozdější větu nemusíte vidět.

**Zavřít** vrátí přehled, který znovu načte stav. **Vytvořit balíček hned** požádá server o přípravu; po přijaté odpovědi se průvodce zavře a ukáže zprávu o přípravě. Ta nepotvrzuje hotový soubor, přijetí do schránky ani vyzvednutí výzkumníkem. Výsledek ověřujte na stavové stránce. Při chybě zůstane vysvětlení na Hotovo.

Zavření průvodce již udělené souhlasy ani zapnutí neruší. Pro přerušení, změnu voleb a odvolání použijte odpovídající postup v [hlavním návodu darování](darovani-dat.md).

## Dokumenty k darování

V horní liště je ikona **Dokumenty k darování** (ve starším APK 1.46.0+60 má popisek „Dokumenty k darování (NÁVRH)“), také při vypnutém darování nebo chybě přehledu. Dokumenty se načítají podle jazyka, mají samostatnou chybu/nový pokus a rozbalovací titulky. Podrobný [postup čtení dokumentů](darovani-stav-a-dokumenty.md#dokumenty-k-darování) vysvětluje verzi, jednoduché formátování a možný starší jazyk při překrytých požadavcích. Aplikace (úprava z 13. 11. 2026) k dokumentům nepřidává označení NÁVRH ani pruh (starší sestavení, včetně APK 1.46.0+60, je ještě ukazují); samotné texty a jejich názvy posílá váš server. Samotné otevření souhlas neuděluje. Podle záznamu projektu dokumenty k darování schválil advokát (majitel 2. 12. 2026); aplikace tento stav nezobrazuje.

## Práce s balíčky

Vytvořit balíček teď pouze zahájí přípravu; hotový stav ověřte obnovením. Karty rozlišují data a odvolací zprávu, stav a dostupná metadata. Náhled není samotný šifrovaný soubor. Stáhnout a sdílet otevírá systémové sdílení, ve kterém volíte příjemce; jeho návrat není dokladem doručení.

Odeslat teď u připraveného dosud neodeslaného datového balíčku vyžaduje potvrzení. Po výsledku se přehled obnoví. Ve starším APK 1.46.0+60 může stav Odesláno do schránky stále nabídnout stažení či náhled, současný server je však ve stavu sent odmítá jako nedostupné. Tato chyba sama nevyvrací předchozí odeslání. [Přesný postup a meze](darovani-stav-a-dokumenty.md#stáhnout-sdílet-nebo-odeslat-teď).

**Odeslaný balíček.** Po úpravě aplikace z 13. 11. 2026 (commit `f438c1f66`), kterou obsahuje i nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71) (u majitele od 7. 12. 2026), karta odeslaného balíčku nenabízí **Náhled**, **Stáhnout a sdílet** ani **Smazat**. U datového balíčku místo nich uvidíte větu „Balíček je ve schránce výzkumu. Z vašeho serveru se po odeslání smazal, proto ho už nejde zobrazit ani stáhnout.“ Připravený balíček tato tlačítka má dál. Období balíčku karta ukazuje jen datem, bez času, s popiskem **Období (časově posunuté kvůli soukromí)**. Posunuté datum není původní datum vašich záznamů. Starší APK 1.46.0+60 a dřívější tuto úpravu nemají.

Smazat potvrzuje samostatný dialog. Týká se místních serverových podkladů podle stavu, nikoli zdravotních událostí, dříve stažených souborů nebo již předaných kopií. Smazání sent karty (jen ve starším APK 1.46.0+60 a dřívějších; v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) se u odeslaného balíčku Smazat nenabízí) není odvoláním darování ani vzdáleným výmazem schránky.


## Pauza a změna rozsahu

Přepínačem Darování běží požádejte o pauzu; souhlas a připravené balíčky mají samostatnou životnost. Změnit kategorie a interval otevře editor nad posledním stavem. Uložit odešle místní volby, obyčejný návrat tento požadavek neprovádí.

Editor zachová dřívější výběr, nabízí podporované kontaktní/domácnostní volby a intervaly Denně/Týdně/Měsíčně. Uložit potřebuje alespoň jednu zapnutou položku a při viditelném zapnutém kontaktu místně vyhovující e-mail. Cycle se zde nabízí podle původní již zapnuté volby; nový zvláštní souhlas patří do průvodce. [Úplné kroky, úspěch a chyba](darovani-stav-a-dokumenty.md#pauza-a-změna-nastavení).


## Odvolání darování

Odvolat darování je odlišné od pauzy a může být dostupné také při nedostupném darování, pokud stav uvádí zapnutí, identitu nebo souhlas. Potvrzovací dialog má Zrušit a Odvolat. Před potvrzením si ujasněte, kde máte svůj kód. Serverové odvolání, místní úklid kódu a předání odvolací zprávy nejsou jedna transakce.

Výsledkový dialog ukáže známý počet, nikoli vymyšlenou nulu. Připravenou zprávu lze sdílet a při známé schránce odeslat; jinak mohou být nabídnuty ruční údaje dárce a kód. Nenalezený balíček není sám potvrzením vyzvednutí. Chyba navazujícího share/send automaticky neodhalí ruční údaje a dialog může držet starý balíček i po send. Zavřete jej a obnovte přehled. [Celý postup a omezení](darovani-stav-a-dokumenty.md#odvolání-a-předání-odvolací-zprávy).

Pokud chcete odvolat dříve předaná data, vyřešte odvolání a předání zprávy před smazáním účtu. Stránka Moje data a účet může nabídnout odeslání odvolání do schránky nebo sdílení souboru; při chybě zjištění může postup pokračovat bez nabídky. Samotné smazání účtu ani místního kódu neprokazuje doručenou revokaci nebo výzkumné odstranění. [Celý předvýmazový postup](smazani-uctu-a-darovani.md).


## Změna souhlasu, zařízení nebo účtu

Pokud server požádá o nové znění souhlasu, přejděte do Souhlasů. Dřívější znění souhlasu (backend 1.55.1) i nové znění, které server používá (nasazené 16. 11. 2026, je i v nasazeném backendu 1.56.11 z 8. 12. 2026), uvádí desetidenní lhůtu a následné pozastavení přípravy dalších darů; nepopisuje tím automatický výmaz již připravených balíčků. Od nasazení nového znění může server u souhlasu uděleného k dřívější verzi žádat jeho potvrzení. Přesnou aktuální verzi a stav účelu určuje váš server. Nepotvrzení a výslovné odvolání mají rozdílné důsledky.

Přepnutí účtu se pokouší smazat odvolací kód a dočasné exporty původního účtu. Nejde o záruku přes všechny souběžné operace: již běžící stažení nebo zapnutí může doběhnout později. Před přepnutím účtu nechte darovací akci skončit a zkontrolujte její výsledek. Při návratu na stránku použijte obnovu. Případné kopie uložené jinou aplikací nebo u příjemce tento místní úklid neodstraní.

## Rozsah ověření a související čtení

Návod vznikl úplným čtením deseti nových mobilních souborů a pěti tematicky změněných vazeb, porovnáním historie a textů. Nové mobilní testy byly pouze přečteny. Neproběhlo zapnutí účtu, udělení souhlasu, síťový dotaz, práce se skutečným kódem, sdílení ani pořizování snímku aplikace. Plánované ilustrace se proto nevydávají za skutečné obrazovky.

[Technická cesta mobilu](../technika/darovani-dat-mobil.md) · [API](../api/darovani-dat.md) · [Serverová příprava](../technika/darovani-dat-balicky.md) · [Formát a soukromí](../technika/darovani-dat-format.md) · [Vydání a doklady](../zmeny/vydani.md)
