# Jak číst kartu návrhu dávky

[Uživatelský rozcestník](README.md) · [Zapsat jídlo a získat návrh](jidlo-a-navrh.md) · [Historie jídla](historie-jidla.md) · [Platnost verzí](../zmeny/vydani.md)

Karta patří konkrétnímu jídlu. Spojuje jeho množství s aktuálním měřením a údaji o inzulinu. Může ukázat návrh, nulový výsledek, výzvu k sacharidům nebo vysvětlení, proč číslo chybí. **Přijetím návrhu se samo nezapíše skutečně podaná injekce.**

Návod odpovídá doloženému zdrojovému stavu mobilu; aktuální sestavení, hlášení instalace a jejich meze rozlišuje [matice vydání](../zmeny/vydani.md). Ruční cestu přímo z karty mohou starší sestavení postrádat. Texty záleží také na serveru a jazyku.

## 1. Ověřte jídlo a podklady

V horní části zkontrolujte název, množství a jednotku. Poznámka „Sacharidy včetně vlákniny (USDA)“ upozorňuje na původ výživové hodnoty. Aplikace kvůli této poznámce vlákninu automaticky neodečítá. Po přímém potvrzení [odhadu AI](kontrola-odhadu-ai.md) se navíc ukazuje **🍽️ Sacharidy: odhad AI, potvrzeno vámi**. Tento řádek označuje původ vstupu; nemění výpočet a sám nepotvrzuje správnost odhadu. U jídla vybraného běžně z katalogu se tento příznak automaticky neodvozuje z původu předlohy.

Dále rozlište, zda se návrh opírá o senzor nebo glukometr. U glukometru karta výslovně uvádí, že **trend chybí**. Jeden ruční údaj totiž sám neukazuje vývoj hodnoty.

Před načtením návrhu se aktuální aplikace pokusí nejvýše tři sekundy převést čekající hodnoty Syai do místní databáze; při chybě pokračuje s dostupnými údaji. Pod číslem se nově zobrazuje dohledaný zdroj glykémie. Varování o dávkách v karanténě znamená, že IOB je nemusí obsahovat; samo varování dávku ani IOB nepřepočítává.

IOB znamená aktivní inzulin podle záznamů a nastavení aplikace. Pokud karta hlásí neznámé pero, nenačtené parametry nebo nesladěné dávky, přečtěte důvod před dalším krokem. [Význam IOB](../medicina/iob.md) a [správa per](inzulin-a-pera.md) mají samostatné návody.

## 2. Rozlište zobrazený stav

| Co karta ukazuje | Jaký je význam v aplikaci |
|---|---|
| Kladné číslo dávky | Server vrátil návrh pro zadané podklady |
| „0 U — další inzulin není potřeba“ | Samostatný nulový výsledek s důvodem |
| „0 U — aktivní inzulin je na stropu“ | Nulu určila ochranná hranice aktivního inzulinu |
| Výzvu k sacharidům | Odlišná větev odpovědi; není to běžný kladný návrh |
| Dvě odlišná měření | Karta žádá volbu mezi CGM a glukometrem |
| Staré/chybějící měření | Návrh nevznikl z dostupného čerstvého vstupu |
| Nesladěné dávky | Server nemá potvrzenou úplnost dávkových podkladů |
| „Co doplnit“ | Chybí konkrétní podklady, například ICR nebo sacharidy |
| Chybovou zprávu | Výpočet či potvrzení se nepodařilo dokončit |

Chybějící číslo není totéž jako nula. Také tlačítko pro zaznamenání jídla bez dávky není potvrzením, že další inzulin není potřeba; umožňuje pokračovat v evidenci bez přijatého návrhu.

## 3. Porovnejte zdroje a přečtěte vysvětlení

Jsou-li k dispozici obě varianty, můžete přepnout **Z historie** a **Z gramů**. Přepnutí změní číslo podle již vrácené varianty. Aplikace si zapamatuje zvolenou záložku po dobu otevření karty.

U historie může být uveden malý počet podání nebo „zatím informativně“. „Nevyhodnoceno“ znamená, že nelze uvést úspěšnost; neznamená 0%. Štítky typu „Spolehlivé“ jsou označení aplikace podle jejích pravidel, ne samostatné odborné schválení konkrétní dávky.

Řádek **Na pero** vysvětluje zobrazení na krok pera. Nemusí se ukázat u nuly, stropu nebo po změně čísla, ke kterému původně patřil. Přijetí stále pracuje s hlavním číslem karty. [Podrobná cesta hodnoty](../technika/na-pero-cesta-vystupu.md) vysvětluje také rozdíl oproti předvyplnění ručního zápisu.

Výrazný box vysvětluje strop, snížení nebo upozornění. U stropu aktivního inzulinu může být původní výpočet skrytý za tlačítkem pro odkrytí. Odkrytí jej pouze zobrazí; hlavní návrh tím nezvýší.

## 4. Rozbalte podrobnosti, jsou-li ve vaší verzi dostupné

Na kartě najdete **Zobrazit výpočet** a **Skrýt výpočet**. Rozpis odděluje jídlo, korekci, trend, aktivní inzulin a pojistky. Při sbalení zůstává hlavní číslo a příslušná upozornění; dostupné vysvětlení použitého ISF zůstává v posledním zdroji rovněž viditelné.

Výchozí rozbalení pro nové karty nastavuje volba **Výpočet dávky: zobrazit rozpis automaticky** v [Nastavení](nastaveni.md). Klepnutí přímo v kartě tuto uloženou volbu nemění.

Pokud součet rozpisu nesouhlasí s hlavním číslem, karta vypíše vlastní upozornění. Neshodu neřešte ručním přepisem podle neúplného rozpisu; jde o rozdíl, který je potřeba rozlišit podle uvedených podkladů a [technického vysvětlení](../technika/karta-navrhu.md).

## 5. Přijměte návrh a samostatně zaznamenejte podání

Tlačítko se v aplikaci jmenuje **Přijmout doporučení**; jde ale o výpočet podle vašich nastavení a o dávce rozhodujete vy podle plánu od lékaře. Po jeho klepnutí aplikace znovu načte měření a dávky. Při vypršení návrhu nebo změně podkladů přijetí odmítne a požádá o nový výpočet. Po dobu potvrzování vyčkejte na dokončení.

Při úspěchu se karta zavře a navazující průchod dostane přijaté číslo. Skutečnou aplikaci inzulinu zaznamenejte odpovídajícím postupem pro pero nebo ruční dávku. [Návod per a dávek](inzulin-a-pera.md) vysvětluje jejich evidenci. Samotná hláška o přijetí nezastupuje uložený záznam injekce.

Jestliže se potvrzení nezdařilo, vytvořte nový návrh z aktuálních podkladů. Chybová zpráva sama neumožňuje určit, zda se již serverové přijetí stihlo zapsat; skutečnou dávku ověřujte ve své evidenci.

## Zapsat dávku ručně přímo z karty

Pokud zaznamenáváte podání ručně, může být pod přijetím dostupná volba **Zapsat dávku ručně**. **Tutéž dávku, kterou evidujete z pera, znovu ručně nezapisujte.** Tyto dvě cesty nemají společnou ochranu proti zdvojení.

1. Zkontrolujte jídlo, podklady a číslo na kartě, včetně řádku **Na pero**.
2. Klepněte na **Zapsat dávku ručně**. Nejprve proběhne stejné potvrzení a nové ověření podkladů jako u přijetí návrhu. Při odmítnutí se formulář neotevře.
3. Ve formuláři **Přidat dávku** přečtěte **Předvyplněno z karty dávky — zkontrolujte množství a čas a uložte.** Množství pochází z odpovídajícího řádku Na pero, případně z hlavního čísla; není to nový výpočet.
4. Zkontrolujte množství skutečně zaznamenávané dávky, typ/podtyp a **Čas aplikace**. Čas se zde předvyplní podle otevření formuláře, nepřebírá se automaticky z času jídla.
5. Teprve **Uložit** vytvoří místní dávku. Ověřte záznam v historii dávek; uložení a dokončení synchronizace jsou samostatné stavy.

Zpět před uložením dávku nevytvoří, ale nevrátí již provedené přijetí návrhu. Tlačítko ručního zápisu se při nulovém či příliš malém výsledku nebo nečíselném řádku Na pero nemusí ukázat. Během potvrzování jsou obě přijímací akce vypnuté. [Podrobnosti ruční evidence a chyb](inzulin-a-pera.md#zadat-dávku-ručně) vysvětlují další kroky.

## Pozdní vzestup a připomínka

Karta může ukázat „Pizza efekt“ s uvedením, zda vychází z vašeho zadání, měření nebo obojího. Čas a případné číslo druhé dávky jsou oddělené údaje; ruční označení jídla samo číslo nevytváří.

Po přijetí může aplikace nabídnout připomínku i bez známé druhé dávky. Její čas navazuje na čas jídla předaný průchodem. Podklady a meze vysvětluje [druhá dávka](../medicina/druha-davka.md); ruční deklaraci lze upravit v [detailu jídla](detail-jidla.md).

## Historické výskyty

**Historické výskyty** otevírají stránkovaný pohled na místní záznamy. Ve stavech bez návrhu se několik posledních shod ukazuje přímo dole. Klepnutí na řádek otevře konkrétní výskyt a graf.

Štítek **podle názvu** znamená pomocnou shodu, která může patřit jiné potravině stejného jména. Výskyty podle identity mají v seznamu přednost před názvovými shodami; nejde vždy o jeden společně časově seřazený seznam.

Aplikace hledá mezi posledními 500místními událostmi, přímo ukazuje nejvýše 3řádky a stránkovaný pohled standardně nejvýše 5. Tlačítko „Zobrazit vše“ může uvádět větší nalezený počet, ale současný carousel stále zobrazuje jen 5. Po změně záznamů může být pro nové načtení potřeba kartu znovu otevřít. Prázdná historie může také znamenat chybu čtení; porovnejte ji s Deníkem.

## Když chybí podklady

U konfliktu vyberte odpovídající zdroj pomocí **Počítat z glukometru** nebo **Počítat z CGM**; aplikace návrh znovu načte. Nabízí i zrušení a evidenci jídla bez přijaté dávky.

**Co doplnit** pojmenuje chybějící ICR, ISF, sacharidy nebo historii. Pro údaje profilu použijte **Otevřít pacientský profil**. Karta se zavře; po úpravě je potřeba nový návrh vyvolat příslušným průchodem. Dostatek historie se neposuzuje pouze podle počtu řádků Deníku — [výklad historie](historie-jidla.md) rozlišuje použitelné a nehodnotitelné podklady.

Při chybě nabízí karta **Uložit jídlo i tak**. Tato možnost předává navazujícímu průchodu záznam bez přijaté dávky. Dokončení zkontrolujte v Deníku, protože okamžitá hláška sama nedokládá dokončenou synchronizaci.

Tento průchod je doložen čtením celé karty a izolovanými kontrolami jejích částí. Nový průchod na fyzickém telefonu ani snímky jednotlivých stavů zatím pořízeny nejsou.

[Rychlé přidání](rychle-pridani.md) vysvětluje, proč Zrušit u ručního výběru nechá jídlo nezapsané, zatímco u návrhu po skeneru záznam zůstane.

## Když v rozpisu chybí drobná úprava

Současná karta v rovnici vynechává velmi malé kroky korekce, trendu a aktivního inzulinu, které by po zaokrouhlení obvykle vypadaly jako nula. Řádky korekce a trendu mohou ze stejného důvodu chybět; samotný řádek aktivního inzulinu se tím automaticky neskrývá. Výsledná vypočtená dávka je samostatné číslo a tento způsob zobrazení ji nepřepočítává.

Pokud se součet rozepsaných kroků liší od vypočtené dávky, karta uvádí rozdíl ve vysvětlení. Nevyvozujte chybějící nebo nulovou dávku jen z počtu řádků rozpisu. Plocha návrhu má také obrys v barvě akcentu. [Přesné meze a příklady](../technika/karta-navrhu.md#male-kroky-rozpisu).


[Zdroj zobrazené glykémie a upozornění na dávky v karanténě](jidlo-a-navrh.md#zdroj-glykemie-a-davky-v-karantene) vysvětluje dohledání popisku, nejednoznačnost, čekání a odlišné stavy bez změny výpočtu dávky.


## Ruční ISF a hodnota z historie

Nabídka **Ruční ISF × z historie** může nad hotovým návrhem nebo výzvou k sacharidům otevřít tři volby pro profil. [Samostatný návod](isf-nesouhlas.md) vysvětluje rozdíl mezi Smazat ruční, Upravit, Nechat, zavřením dialogu a skutečně uloženou změnou. Samotný úspěch ukládání v tomto hlídači automaticky nenačítá nový návrh.
