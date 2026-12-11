# Pacientský profil, pohlaví a těhotenství

[Profil a měření](profil-a-mereni.md) · [Darování dat](darovani-dat.md) · [Účet a data](ucet-a-data.md) · [Technické souvislosti](../technika/profil-mobil-demografie.md)

Pacientský profil uchovává zdravotní údaje a parametry, které mohou používat výpočty a reporty. Nová nepovinná pole **Pohlaví** a **Těhotenství** slouží pro darování dat výzkumu. Jejich vyplnění samo darování nezapne a nedává souhlas k odeslání. Podle textu této části nemají vliv na výpočet dávky ani upozornění; nejde o automatické odvozování těhotenství ze zdravotních záznamů.

Tato stránka popisuje současný doložený zdrojový stav. Přítomnost stejného ovládání na konkrétním telefonu závisí na jeho aplikaci a serveru; [vydání a doklady](../zmeny/vydani.md) rozlišují zdroj, sestavení, nasazení a instalaci.

## 1. Otevření a první načtení

Otevřete **Menu → Pacientský profil**. Do stejné stránky vede avatar v horní části Přehledu a karta termínu kontroly. Tlačítko otevření profilu může nabídnout také karta dávky nebo dialog vysvětlující ruční ISF. **Můj profil**, kam vede identita účtu, je jiná stránka.

Vyčkejte na načtení. Při **Nepodařilo se načíst profil** použijte **Zkusit znovu**. Před prvním úspěšným načtením se formulář k ukládání nenabízí. Tím se předchází přepsání existujících parametrů výchozími hodnotami.

Úspěšné načtení může zjistit, že profil dosud neexistuje. Pak se ukáže nový formulář s výchozími hodnotami; nejde o chybu sítě. Pohlaví a těhotenství se v takovém prvním prázdném profilu ještě nemusí nabídnout. Po založení profilu přes **Uložit profil** stránku opusťte a znovu otevřete. Nové načtení může vrátit příslušná podporovaná pole. Nevyplňujte kvůli zobrazení volby smyšlené zdravotní údaje.

Také starší server nemusí nová pole vracet. Jejich nepřítomnost proto sama nerozlišuje starší server a dosud nezaložený profil. Pokud server vrátí klíč s prázdnou hodnotou, nabídka se zobrazit může.

## 2. Kontrola zdravotních a výpočtových údajů

Před jakoukoli změnou zkontrolujte i dříve vyplněné údaje. Při uložení se některé parametry odešlou znovu, přestože jste upravili jen pohlaví nebo jinou jedinou položku.

| Část | Co zkontrolovat |
|---|---|
| Fyzické údaje | Váhu v kg, výšku v cm a datum narození. Prázdný text váhy či výšky automaticky nemaže původní serverovou hodnotu. |
| Diabetes | Datum diagnózy DM1; zde se nevybírá podtyp inzulinu jednotlivého pera. |
| Lab hodnoty | Laboratorní HbA1c v **%** a datum odběru. Hodnota v mmol/mol se sama nepřevede a GMI z CGM je jiné měřítko. |
| Osobní pásmo | Dolní a horní mez; **Reset ADA** nastaví 3,9–10,0 mmol/l. Tím se nepřenastaví všechny alarmy. |
| Korekční cíl | Cíl korekcí po jídle i bez jídla. Bez samostatné volby se zobrazuje střed osobního pásma. Změna pásma nemusí upravit dříve uložený korekční cíl. |
| ISF a ICR | Přesnost ručních hodnot a skutečný zvolený zdroj výpočtu. Prázdné pole odstraní ruční hodnotu ve prospěch dostupné automatické cesty. |
| Stravovací okno | Začátek i konec společně; tato stránka jejich pořadí sama neověřuje. |
| Max. sacharidy na jídlo | Ochranu proti překlepu, nikoli doporučenou porci; prázdné pole při uložení použije 500 g. |
| Kontrola u lékaře | Správný den a čas; zrušení až časového výběru po zvoleném dni znamená tento den v 9:00. |

**ISF a ICR se při načtení předvyplní na jedno desetinné místo.** Například 2,34 se zobrazí jako 2,3 a 9,26 jako 9,3. Při uložení profilu se takto zobrazené hodnoty znovu odešlou. Potřebujete-li zachovat přesnější dříve určenou hodnotu, doplňte ji před uložením. Jednotlivé validační meze, ovládání grafu a místní historické body podrobně vysvětluje [Profil a měření](profil-a-mereni.md).

## 3. Pohlaví: výběr nebo ponechání prázdné hodnoty

Je-li pole dostupné, otevřete nabídku **Pohlaví** a vyberte odpovídající volbu.

| Viditelná volba | Význam uložené volby |
|---|---|
| Neuvedeno | Prázdná hodnota. Pokud server tuto položku podporuje, uložení může vyčistit dřívější hodnotu. |
| Žena | Kód `female`. |
| Muž | Kód `male`; nabídka těhotenství se skryje. |
| Jiné | Kód `other`; těhotenství se může nabídnout. |
| Nechci uvést | Výslovná volba `undisclosed`. Je odlišná od prázdného údaje. |

Samotné vybrání možnosti mění rozepsaný formulář. Na server se přenese až stiskem **Uložit profil**. Opuštění před uložením nepotvrzuje tuto editaci.

## 4. Těhotenství a závislost na pohlaví

Pole **Těhotenství** se nabídne jen při podpoře serveru a pokud zobrazené pohlaví není **Muž**. Nabídka může být dostupná i při **Neuvedeno**, **Jiné** nebo **Nechci uvést**. Přítomnost nabídky neznamená, že aplikace zjistila nebo předpokládá těhotenství.

| Viditelná volba | Význam |
|---|---|
| Neuvedeno | Prázdný údaj; podporované uložení může vyčistit předchozí hodnotu. |
| Ano, těhotenství právě probíhá | Výslovný kód `pregnant`. |
| Ne | Kód `not_pregnant`. |
| Nechci uvést | Výslovný kód `undisclosed`. |

Přepnete-li pohlaví na **Muž**, pole těhotenství se skryje. Pokud server údaj těhotenství podporuje, tato mobilní cesta při uložení pošle pro něj prázdnou hodnotu; bez podpory jej z požadavku vynechá. Samotné skrytí však ještě neukládá server. Pokud před uložením pohlaví znovu změníte, dřívější rozepsaná volba těhotenství se může vrátit. Před odesláním proto zkontrolujte konečný stav.

Tato nabídka nevede kalendář menstruace a nepočítá cyklus. Kategorie darování s názvem těhotenství a cyklus má samostatný souhlas a v nynějším toku nese právě stav těhotenství z profilu; chybějící menstruační údaje se nenahrazují domněnkou.

## 5. Uložení, chyba a opětovné otevření

Zkontrolujte ISF, ICR, cíle i ostatní položky a stiskněte **Uložit profil** jednou. Během ukládání se tlačítko nepovolí pro další odeslání. Ostatní pole mohou zůstat editovatelná; další úpravy proto nedokládají změnu již odeslaného požadavku.

**Profil uložen** potvrzuje úspěšnou odpověď profilového požadavku. Při chybě se zobrazí vysvětlení a rozepsaná pole zůstávají. Po opravě lze ukládání zkusit znovu. Místní cíle, termín kontroly a historické body váhy/HbA1c mají samostatné větve; chyba profilu nevrací všechny jejich dřívější účinky. Po nejistém výsledku ověřte zvlášť znovu načtený profil, historii měření a termín kontroly.

Pro ověření uložené demografické volby stránku opusťte a znovu otevřete. Samotné potvrzení úspěchu znovu nenaplňuje všechna rozepsaná pole odpovědí serveru.

Při načtení neznámého staršího nebo budoucího kódu může nabídka ukázat **Neuvedeno**, aby neobsahovala neplatnou položku. To ještě nemusí znamenat prázdnou hodnotu na serveru. Bez nové volby může formulář uchovat původní neznámý kód a server jej při dalším uložení odmítnout. Zvolte výslovně podporovanou možnost, případně skutečné **Neuvedeno**, a výsledek po uložení znovu zkontrolujte.

## 6. Co souvisí s darováním a historií

Vyplnění profilu a souhlas s darováním jsou dva různé kroky. [Darování dat](darovani-dat.md) musí mít vlastní účinný souhlas a nastavení. Pohlaví se používá v základních údajích darovaného balíčku, pokud je uvedeno známým kódem. Výslovné **Nechci uvést** může být předáno jako taková volba. Těhotenství se předává jen při účinně povolené příslušné kategorii a jejím samostatném souhlasu.

Datum narození se nepředává jako přesné datum v základním subjektovém souboru; slouží k odvození věkového pásma. Věkové pásmo i pásmo délky diabetu se pro identitu dárce zmrazují. Pozdější oprava narození nebo diagnózy sama nepřepočítá již zmrazená pásma. Volitelná kategorie tělesných údajů používá výšku zaokrouhlenou po 5 cm. [Technický výklad darovaných základních údajů](../technika/profil-mobil-demografie.md#vazba-na-darování).

Historie léčebných parametrů je oddělená od datované historie váhy a HbA1c. Její seznam jedenácti sledovaných profilových polí neobsahuje pohlaví ani těhotenství. Uložení těchto dvou voleb proto samo nezakládá takový historický záznam. To neslibuje odstranění všech jiných serverových či místních kopií údajů.

Na obrazovce zůstává obecná věta o údajích pouze na vlastním serveru a nesdílení se třetími stranami. Čtěte ji spolu se skutečnými funkcemi aplikace: tato stránka pracuje také s místními údaji a dobrovolné darování může vybrané údaje předat do výzkumného toku. Samotný text profilu nevypíná již udělené souhlasy ani neprokazuje anonymitu nebo skutečné doručení balíčku.

Připravené [mediální scénáře](../media/profil-demografie.md) dosud nejsou snímky skutečného telefonu.
