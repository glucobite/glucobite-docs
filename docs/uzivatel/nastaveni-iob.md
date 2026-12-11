# Nastavení aktivního inzulinu

[Rozcestník](../README.md) · [Matematika IOB](../medicina/iob.md) · [Pera](inzulin-a-pera.md) · [Návrh dávky](jidlo-a-navrh.md)

Stránka **Aktivní inzulin (pokročilé)** mění dobu působení a čas vrcholu rychlého inzulinu používané ve výpočtu IOB. Je to nastavení modelu, nikoli změna fyzické vlastnosti inzulinu. Ovlivňuje, kolik aktivního inzulinu kalkulačka odečítá od dalšího návrhu. Přístup je z nastavení aplikace; stránka vyžaduje načtení parametrů ze serveru.

## Volby a jejich rozsah

| Volba | Co se ukládá |
|---|---|
| **Výchozí (6 h)** | Projektová předvolba pro všechny podtypy rychlého inzulinu s dobou působení šest hodin. APK 1.48.1+65 a starší ji v popisku přirovnávalo k jinému systému pro řízení pumpy; tím se nepřebíral celý jeho algoritmus. |
| **Kratší (5 h)** | Ve starších APK (1.48.1+65 a dřívějších) ji popisek přirovnával k jinému open-source systému pro řízení pumpy. Druhá projektová sada pro všechny rychlé podtypy, s dobou působení pět hodin a vlastními časy vrcholu. |
| **Vlastní** | Hodnoty pouze pro právě vybraný podtyp. |
| **Vlastní (převzato z dřívější verze)** | Účet si zachoval kompatibilní dřívější nastavení; není automaticky přepnutý na novou předvolbu. |

Přesné tabulky obou sad a náhradní chování jsou v [IOB](../medicina/iob.md). Předvolba pro všechny typy může změnit více položek, než je právě vidět ve výběru jednoho inzulinu.

Doba působení má rozsah **4–9 hodin** po 15 minutách. Vrchol se nastavuje po pěti minutách; u rychlejší skupiny v rozsahu 35–100 minut, u ostatních 50–120. Současně musí být nejvýše polovina doby působení minus pět minut. Stránka při porušení pravidla ukáže konkrétní chybu. Při době pod pěti hodinami zobrazuje dodatečné upozornění. Tyto meze a upozornění popisují chování aplikace; nejsou automatickým potvrzením vhodnosti nastavení pro vás.

## Postup změny

1. V **Nastavení → Inzulín a pera** otevřete **Aktivní inzulin (pokročilé)** a počkejte na načtení serveru. Při chybě použijte **Zkusit znovu**; dostupný místní výpočet ještě neznamená, že lze nastavení editovat.
2. Zkontrolujte vybraný podtyp inzulinu. Aplikace předvybírá první podporovaný podtyp v seznamu per, při nedostupném seznamu začíná na NovoRapidu. Není tím potvrzeno, který inzulin jste použili naposledy.
3. Vyberte předvolbu pro všechny podtypy, nebo **Vlastní** pro právě vybraný. Posuvníky lze měnit pouze u vlastní volby. Při zkrácení doby působení se může automaticky snížit i vrchol, aby nepřesáhl povolenou mez.
4. Přečtěte aktuálně uložená čísla, kandidáta, příklad a případná varování. Chyba blokuje uložení; varování krátké doby samo neblokuje. Pokud se nic nezměnilo, běžné **Uložit** je neaktivní.
5. Přes **Uložit** otevřete potvrzení a zkontrolujte všechny vypsané podtypy. **Uložit změnu** odešle požadavek serveru. Počkejte na výsledek a zkontrolujte převzaté hodnoty.

Rozpracované změny nejsou samostatně ukládaný návrh. Přepnutí na jiný podtyp načte jeho dosavadní hodnoty a předchozí editaci zahodí bez dotazu. Také návrat na **Vlastní** načte uložená čísla znovu. Pouhé označení Vlastní se stejnými čísly nezapisuje nová metadata.

## Náhled a potvrzení

Stránka zobrazuje současnou dobu a vrchol a syntetický příklad: kolik z modelové dávky **4 U** by model počítal za dvě a tři hodiny. Čísla se vztahují k příkladu, ne k vašemu skutečnému IOB.

Po **Uložit** otevře **Změnit aktivní inzulin?** s rozdílem před/po a s porovnáním příkladu. **Zrušit** změnu neuloží. **Uložit změnu** zahájí uložení parametrů. **Vrátit výchozí (6 h)** obnovuje předvolbu, nikoli libovolnou předchozí vlastní kombinaci. Pokud jste nic nezměnili, aplikace to oznámí.

Při nedostupném serveru se změna nepotvrzuje jako uložená: hláška uvádí **Neuloženo — server není dostupný. Zkuste to znovu, až budete online.** Při chybě načtení nastavení nejde měnit. **Parametry aktivního inzulinu nejsou načtené ze serveru — počítá se s dřívějšími hodnotami** je jiný stav: výpočet v telefonu dočasně používá náhradní sadu a musí to přiznat.

## Od kdy změna platí

Nové hodnoty platí od uložení podle časové evidence parametrů. Server po skutečné změně naplánuje přepočet nedávného okna přibližně devíti hodin; každý jeho bod má nadále používat sadu platnou v příslušném čase. Současný odhad IOB může po změně používat nové parametry i pro dávku podanou před změnou, protože konkrétní výpočet vybírá sadu pro čas vyhodnocení. Serverový historický výpočet používá nastavení platné pro dřívější okamžik. Místní grafy minulých jídel však počítají ze současných parametrů telefonu, a po jejich změně se proto mohou od serverové historie lišit. Podrobnou vazbu výpočtu na historii parametrů vysvětluje [matematická kapitola](../medicina/iob.md).

Po uložení zkontrolujte skutečně zobrazenou sadu a návaznou synchronizaci. Úspěšné použití parametrů v paměti telefonu samo nepotvrzuje jejich zápis do místní cache; chyba tohoto zápisu se nehlásí stejně jako odmítnutí serverem. Při přepínání účtů má současná implementace doloženou mezeru v ochraně souběžného čtení a zápisu cache. Podmínky nálezu a meze ověření jsou v [technickém popisu](../technika/iob-mobil.md). Rozdíl mezi telefonem, serverem a widgetem nelze vyřešit pouhým přečtením starého popisku podtypu v kartě pera.

## Karta odhadu náběhu nanečisto

Karta má nadpis **Náběh z vašich dat (jen pro informaci)**. [Přehled vydání](../zmeny/vydani.md) odděluje zdrojový stav, doloženou instalaci a skutečný průchod dokumentátora.

Na stejné stránce může být informační karta s mikroskopem. Dokud se její samostatné načítání nedokončí, karta není zobrazena. Tlačítko **Zkusit znovu** u chyby nastavení neobnovuje samostatně tento odhad. Ukazuje samostatně vypočtený odhad pro právě vybraný inzulin. **Karta nemění nastavení, IOB ani dávku a nemá tlačítko pro přijetí návrhu.** Její načítání je oddělené od načítání samotných parametrů.

| Co karta ukáže | Jak tomu rozumět |
|---|---|
| Odhad se nepodařilo načíst | Server neposkytl dostupný výsledek. Nejde o nulový odhad ani potvrzení současného nastavení. |
| Pro tento inzulin se odhad zatím nepočítal | V odpovědi není řádek daného podtypu. Může chybět také proto, že žádná korekce neprošla vstupními filtry. |
| Zatím nevím, počet korekcí a dnů | Pro odhad je potřeba alespoň 15 použitelných korekcí z 10 různých dnů; současný počet je menší. |
| Náběh se spolehlivě určit nedá | Počty samy nestačí: může chybět část křivky, kladný pokles nebo použitelný interval nejistoty. |
| Vrchol účinku přibližně X minut, 95% interval | Výsledek konkrétního výpočtu ze zaznamenaných dat. Nejde o pokyn změnit léčbu. |
| Později by se nabídlo X minut | Hypotetický krok do 10 minut. Čtyřtýdenní pravidlo v textu popisuje budoucí nabídku; dnešní karta žádnou změnu neprovádí. |
| Odhad nesvědčí pro změnu | Algoritmus nevytvořil hypotetický návrh; stále jde o výsledek nanečisto. |

Datum „Spočítáno“ pomáhá určit stáří odhadu. Srovnávací text „Appka teď počítá“ používá hodnotu uloženou při tehdejším výpočtu. Pokud jste nastavení mezitím změnili, aktuální hodnotu čtěte z vlastního nastavení nad kartou. U převzaté sady může karta použít stejný text o vlastnoručním zadání jako u ruční změny; zdroj převzetí je přesněji uveden v nastavení.

Korekce, zdroj CGM, výběr dnů i meze této analýzy vysvětluje [technický popis odhadu](../technika/iob-nabeh.md). Nedostatek podkladů není důvod vytvářet další korekce kvůli získání odhadu; karta pouze vyhodnocuje již existující záznamy.

Doklad: `IobNastaveniPage`, validátory a služba parametrů ve [snímku](../zmeny/vydani.md). Nový průchod na telefonu ani klinické schválení vlastní sady nebyly při tvorbě dokumentace provedeny.

Přesná tabulka druhé předvolby (5 h) i rozdíl mezi předvolbou a skutečným zdrojem změny jsou v [technickém popisu nastavení](../technika/iob-parametry.md).

Úplný [technický průchod formulářem](../technika/iob-nastaveni-obrazovka.md) popisuje také doložené meze: ukládací metoda nechrání celý interval čekání na potvrzení a stále připojená stránka může přijmout starou odpověď po změně účtu. Ověření používá původní metody a syntetické prostředí; skutečný výskyt při ovládání telefonu nebyl zjišťován.
