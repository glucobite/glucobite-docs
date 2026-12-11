# Health Connect v Androidu

[Zdraví a zdroje](zdravi-a-zdroje.md) · [Přehled zdraví](prehled-zdravi.md) · [Připojení Garminu](garmin-parovani.md) · [Upozornění](upozorneni.md)

Health Connect zprostředkovává údaje, které do něj zapisují další aplikace v telefonu. GlucoBite z něj čte vybraná zdravotní a pohybová data. Povolení přístupu samo nevytvoří chybějící měření. Připojení této cesty je samostatné vůči widgetu Garmin, ciferníku a příjmu CGM.

## Otevření nastavení

1. V **Menu** otevřete **Zdraví & wearables**.
2. V části připojení vyberte **Health Connect**, s podtitulkem **Oprávnění (Android Health)**. Otevře se stránka **Nastavení zdraví** s hlavičkou **Android Health Connect**.
3. Vyčkejte na dokončení načítání. Stránka ověří dostupnost a oprávnění a může zobrazit dříve načtené názvy zdrojů.
4. Další krok vyberte podle zobrazeného stavu v následující tabulce.

Pokud karta **Moje zdroje dat** nahoře v rozcestníku hlásí chybu, spodní položka Health Connect zůstává samostatně dostupná. Tlačítko **Připojit** přímo u zdroje může vést na stejnou stránku, ale ukazuje se jen při známém nepřipojení; jeho nepřítomnost sama nepotvrzuje funkční přenos.

## Co znamená zobrazený stav

| Co vidíte | Co můžete udělat |
|---|---|
| **Health Connect není k dispozici** | Použijte **Nainstalovat Health Connect**. Tlačítko otevírá stránku v Obchodu Play; samotná instalace vyžaduje další kroky mimo GlucoBite. |
| **Oprávnění potřeba** | Použijte **Povolit přístup**. Alternativou je **Otevřít Health Connect nastavení**. |
| **Chybí: …** a **V Health Connectu zapněte: …** | Doplňte vypsané položky přes **Otevřít Health Connect nastavení**. Vedlejší volba **Zkusit systémový dialog** znovu požádá o oprávnění. |
| **Připojeno ✅** | Stav oprávnění je vyhodnocen jako úplný. K dispozici je **Aktualizovat oprávnění** a **Otevřít Health Connect nastavení**. Neznamená to, že už přibylo měření nebo bylo odesláno na server. |
| **Stav se nepodařilo ověřit** s textem **Health Connect na dotaz neodpověděl. Data se přesto zkusí načíst.** | Použijte **Zkusit znovu**, případně **Otevřít Health Connect nastavení**. Neznámý stav není zamítnutí ani potvrzení úplných oprávnění. Věta o pokusu o data nepotvrzuje novou synchronizaci. |
| **Stav se nepodařilo ověřit** s textem **Stav Health Connectu se nepodařilo zjistit. Zkuste to prosím znovu.** | Je dostupné **Zkusit znovu**. V tomto chybovém stavu stránka nenabízí instalaci ani otevření nastavení. |

Pokud načítání zůstává dlouho na místě, můžete se vrátit a stránku znovu otevřít. Stránka během načítání nemá vlastní tlačítko obnovy. Opakované stisknutí žádosti o oprávnění neurychlí systémový dialog; vyčkejte na jeho dokončení a přečtěte výslednou zprávu.

## Povolení přístupu

1. Zvolte akci nabízenou pro váš stav: **Povolit přístup**, **Zkusit systémový dialog** nebo **Aktualizovat oprávnění**.
2. Pokud se otevře systémová obrazovka, zkontrolujte přístup GlucoBite k potřebným údajům a potvrďte svou volbu. Podoba a názvy ovladačů této systémové obrazovky se mohou lišit podle telefonu a Androidu.
3. Po dokončení čtěte stav stránky i krátkou zprávu dole. Samotné otevření nebo zavření dialogu není potvrzení všech oprávnění.
4. Pokud něco chybí a dialog další změnu nenabídne, otevřete nastavení Health Connectu a zkontrolujte přístup GlucoBite tam.

Seznam **Oprávnění:** v GlucoBite obsahuje těchto šest položek, v tomto pořadí:

- **Kroky**
- **Spánek**
- **Tepová frekvence**
- **Klidový tep**
- **Saturace kyslíkem**
- **Spálené kalorie**

Zelená značka se vztahuje ke konkrétní položce. Otazníky znamenají, že stav není ověřený; nejsou seznamem prokazatelně zamítnutých údajů. Více spánkových fází v datech nevytváří více řádků oprávnění. Systémová žádost této aplikace může obsahovat navíc oprávnění cvičení; jeho chybění se v tomto šestipoložkovém přehledu nevyhodnocuje jako chybějící podmínka běžného čtení.

Při částečném nebo neznámém stavu se aplikace může pokusit získat dostupná data. Pokud pokus selže, krátká výsledná zpráva může stále správně potvrdit samotná oprávnění. Zpráva **Oprávnění uděleno ✅** proto není potvrzení úplných nebo nových měření.

## Výsledné zprávy

| Zpráva | Význam a další krok |
|---|---|
| **Oprávnění uděleno ✅** | Následná kontrola vrátila stav úplných oprávnění. Data ověřte samostatně v přehledu. |
| **Stav oprávnění se nepodařilo ověřit. Data se přesto zkusí načíst.** | Výsledný stav zůstal neznámý. Zkontrolujte jej znovu; nejde o potvrzené odebrání přístupu. |
| **Android už dialog nezobrazí. Otevřete nastavení Health Connectu a zapněte: …** | Aplikace při tomto pokusu nezjistila přidaná oprávnění a stále něco chybí. Přejděte do nastavení. Tato zpráva není přehled počtu vašich předchozích odmítnutí. |
| **Dialog se nepodařilo otevřít. Zapněte v nastavení Health Connectu: …** | Pokus o systémový dialog neproběhl s použitelnou odpovědí. Zkontrolujte přístup v nastavení Health Connectu. |
| **Chybí ještě: …** | Podle posledního výsledku stále chybí vypsané položky. |
| **Oprávnění se nepodařilo vyžádat. Zkuste to prosím znovu.** | Žádost skončila chybou. Vyčkejte a zkuste postup znovu; hláška sama nepotvrzuje změnu oprávnění. |

Výčet za dvojtečkou používá názvy položek uvedené výše. Poslední známý stav může po pozdější změně v systému zestárnout. Android dovoluje oprávnění následně odebrat, proto aplikace potřebuje jejich stav znovu ověřovat. [Oficiální popis oprávnění Health Connect](https://developer.android.com/health-and-fitness/health-connect/get-started).

## Systémové nastavení, instalace a návrat

**Otevřít Health Connect nastavení** se pokusí otevřít systémová nastavení; pokud tato cesta není dostupná, může otevřít stránku Health Connectu v Obchodu Play. Když se nic neotevře, vyhledejte **Health Connect** ručně v nastavení telefonu. Není zde samostatná hláška potvrzující úspěch otevření.

Po změně oprávnění nebo instalaci se vraťte do GlucoBite a ověřte stav znovu. Pokud je vidět **Zkusit znovu**, použijte jej. Jinak se vraťte z této stránky a znovu otevřete **Health Connect** v rozcestníku. Nespoléhejte na to, že samotný návrat z jiné aplikace vždy obnovil tento konkrétní přehled. Po instalaci nejprve potřebujete nové ověření dostupnosti.

Při neúspěšném otevření instalačního odkazu stránka hlásí: **Obchod Play se nepodařilo otevřít. Health Connect v něm najdete pod názvem „Health Connect".** Tento odkaz nic automaticky neinstaluje.

Podoba systémové části závisí na Androidu. Od Androidu 14 je Health Connect součástí systémového modulu, na Androidu 13 a nižším Google popisuje samostatnou aplikaci. Umístění v nastavení se liší; obecný postup neznamená, že každé zařízení integraci podporuje. [Příprava Health Connectu podle Androidu](https://developer.android.com/health-and-fitness/health-connect/get-started).

## Zdroje a dostupné údaje

Oddíl **Zdroje dat:** se ukáže jen při neprázdném seznamu. Vypisuje názvy z načtených nebo uložených podkladů; zelená značka u názvu nepotvrzuje, že právě proběhl nový přenos. Prázdný seznam sám není důkaz odpojení hodinek. Tento seznam nemá volbu priority.

Pořadí denních zdrojů nastavíte samostatně v **Menu → Zdraví & wearables → Zdroje dat – priorita**. Naměřené hodnoty a jejich původ kontrolujte v **Přehled dat (kroky, spánek, tep…)**. [Celý postup přehledu zdraví](prehled-zdravi.md) rozlišuje místní a serverové podklady.

Touto cestou GlucoBite nečte Body Battery ani stres. Spodní vysvětlení **ℹ️ Body Battery a Stres nejsou dostupné přes Health Connect. Tato data zůstávají v Garmin Connect aplikaci.** čtěte v kontextu této integrace; nejde o příslib dostupnosti konkrétní hodnoty u každé zdrojové aplikace.

## Kdy data přibývají

Automatické čtení a odesílání je v této aplikaci navázáno na popředí. Pro dnešní souhrn je běžná prodleva mezi úspěšnými běhy 20 minut; při ponechaném popředí tiká kontrola po 10 minutách. Doplňování uzavřených dnů má běžnou bránu 6 hodin a okno nejvýše sedmi předchozích dnů. Jde o nastavení GlucoBite, nikoli o dobu uchování dat nebo zaručenou frekvenci zdrojových hodinek.

Po delší době bez otevření GlucoBite mohou souhrny zaostávat. Otevřete aplikaci a obnovte přehled. Prázdné nebo částečně neúspěšné uzavřené dny mají v automatickém doplňování společný limit tří neúplných pokusů. Pozdější data pro takto přeskočený den se nemusejí automaticky doplnit. Absence proto není jistota, že měření nikdy neexistovalo. Samotný nulový počet kroků není totéž co chybějící údaj.

Řada tepu se odesílá odděleně po dávkách. Úspěšný denní souhrn nezaručuje úplnou křivku. Způsob sloučení více zápisových aplikací má vlastní pravidla; sledujte původ a neztotožňujte součty různých aplikací bez znalosti jejich metodiky.

## Chyba čtení není nulové měření

Pokud se některý údaj nepodaří přečíst, aplikace jej má vést jako neznámý. Samotné prázdné pole nebo chybějící počet kroků neznamená naměřenou nulu. Také úplná oprávnění sama nepotvrzují, že právě proběhlo nové čtení nebo odeslání. Při úplném selhání dnešního čtení může zůstat dostupná dřívější místní cache; její přítomnost nepotvrzuje nový přenos. Ověřujte datum, původ a stav v přehledu dat. Den, ze kterého telefon nepřečetl ani jeden údaj, novější zdrojové chování ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) na server vůbec neodešle; starší APK 1.41.0+55 takový dnešní den odesílá jako prázdný.

**Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.

Při potížích pokračujte podle tabulky níže. Uživatel kvůli této ochranné vrstvě nezapíná zvláštní přepínač ani neupravuje knihovnu. [Jak se rozlišuje chyba, prázdný seznam a neznámý údaj](../technika/health-fork-chybove-vetve.md).

## Řešení potíží

| Situace | Postup |
|---|---|
| Oprávnění jsou úplná, měření chybí | Ověřte, zda zdrojová aplikace údaje do Health Connectu zapisuje a zda poskytuje právě chybějící typ. Potom obnovte přehled GlucoBite. |
| Část položek oprávnění chybí | Otevřete nastavení Health Connectu a zkontrolujte přístup GlucoBite k uvedeným skupinám. |
| Neověřený stav | Použijte Zkusit znovu; podle zobrazené větve je dostupná i cesta do systémového nastavení. Nevyvozujte zamítnutí z otazníků. |
| Stav po změně v systému zůstal starý | Znovu ověřte nebo zavřete a znovu otevřete stránku. |
| Systémové čtení se dočasně nezkouší | Ochranná brána GlucoBite může po rozpoznaných nedokončených voláních omezit další pokusy na šest hodin. Samotný text neznámého stavu neurčuje přesnou příčinu; při trvání problému použijte diagnostiku. |
| V telefonu údaje jsou, na serveru chybějí | Obnovte přehled při dostupné síti. Udělení oprávnění, načtení ze systému a přijetí na serveru jsou samostatné kroky. |

Výpadek této integrace sám neurčuje stav alarmů CGM. Zelené oprávnění ani seznam zdrojů nepotvrzují, že telefon právě přijímá aktuální glykémii.

Vlastník: Android a integrace. Postup je ověřen z celého zdroje nastavení a relevantních volání služby, rozcestníku a synchronizace. Nový průchod telefonem, udělení oprávnění, preference, systémové dialogy ani síťové odesílání se v rámci dokumentování neprováděly. [Platnost](../zmeny/vydani.md).

[Připravené obrazové scénáře](../media/health-connect.md) jsou určené pro pořízení skutečných snímků v oddělené syntetické instalaci; snímky nejsou pořízené.
