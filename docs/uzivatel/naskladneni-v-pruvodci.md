# Naskladnit senzory a inzulin v průvodci

[Uživatelská příručka](README.md) · [První spuštění](prvni-spusteni.md) · [Správa zásob](zasoby.md) · [Pera](inzulin-a-pera.md)

Tento návod popisuje okno **Naskladnit do zásob**, které se nabízí po přidání pera a v nepovinném kroku **Zásoby** úvodního průvodce. Vytváří novou skladovou položku. Přičtení kusů k již existující položce má jiný postup: [Doplnit v Zásobách](zasoby.md).

Potřebujete přihlášení, spojení se serverem a skutečný počet náhradních kusů. Údaj o zásobě neznamená podání inzulinu, novou náplň v používaném peru ani nasazení senzoru. Výchozí čísla formuláře jsou předvolby aplikace; nejsou ověřením vlastností vašeho výrobku ani doporučením léčby.

## Otevřít správné místo

V úvodním průvodci najdete **Zásoby** za krokem s perem. Tlačítko **Senzory** otevře senzorový formulář, **Inzulín** formulář inzulinu. Část je nepovinná: bez naskladnění můžete pokračovat tlačítkem **Další**. Zásoby doplníte i později v **Menu → Zásoby**. Nápověda kroku ve starším APK 1.46.0+60 uvádí „Nastavení → Zásoby“, které v aplikaci není; nainstalované APK 1.52.0+72 (stejně jako 1.51.0+71, úprava z 13. 11. 2026) uvádí Menu → Zásoby. Pokud už průvodce nabízí **Dokončit teď**, ukončí tím zbývající nepovinné kroky; není to tlačítko pro uložení rozepsaného skladového formuláře. Základní pohyb vysvětluje [první spuštění](prvni-spusteni.md).

Nabídka po přidání pera se objeví až po jeho místním uložení. **Teď ne** zavře nabídku zásob; již přidané pero tím nesmažete. Toto okno není samostatným potvrzením serverové synchronizace pera.

Ve stávajícím hlavním seznamu zásob otevře **Přidat** jiný editor. Má jiné předvolby a způsob návratu; zde popsané tlačítko **Naskladnit** patří sdílenému oknu průvodce. Sdílené okno otevřete z těchto dvou míst; běžnou správu položek provádíte v hlavních Zásobách.

## Naskladnit náhradní senzory

1. V kroku **Zásoby** zvolte **Senzory**.
2. Vyberte odpovídající senzorový štítek, nebo vyplňte vlastní **Štítek (volitelné)**. Nabídka obsahuje FreeStyle Libre 2, FreeStyle Libre 3, Dexcom G7 a Dexcom G6. Vlastní název není kontrolou připojeného senzoru.
3. Do **Počet senzorů navíc** napište počet kusů mimo právě nasazený senzor. Pole je zpočátku prázdné; předvyplněné dny nejsou již uložená zásoba.
4. Zkontrolujte **Dní na senzor**. Výběr Libre 2 nebo Libre 3 nastavuje 14, Dexcom G7 nebo G6 nastavuje 10. Průvodce před výběrem předává 14; konkrétní název předvyplní jen pro svůj typ Libre 2. Číslo ověřte podle skutečně evidovaného výrobku. Tyto předvolby se liší od jiného editoru s Libre 2 Plus.
5. V **Upozornit ≤ ks** zkontrolujte mez zásoby. Po otevření je předvyplněno 2. Jednotkou jsou kusy, nikoli dny ani glykémie.
6. Po kontrole zvolte **Naskladnit**. Chcete-li odejít bez zahájení vytvoření položky, použijte před odesláním **Teď ne**.

Výběr jiného senzorového štítku znovu nastaví název a počet dní. Již rozepsaný počet kusů ponechá. Před odesláním proto kontrolujte celou kombinaci, nikoli jen zvýrazněnou značku.

## Naskladnit náhradní inzulin

1. V kroku **Zásoby** zvolte **Inzulín**, nebo použijte nabídku po přidání pera.
2. Zkontrolujte **Typ inzulínu**: **Krátký**, **Pomalý** (ve starším APK **Dlouhý**), případně žádná zvolená možnost. V úvodním průvodci se typ předem nevybírá. Po přidání pera se používá zvolený typ pera; v některých neurčených případech může být nabídnut odhad podle názvu. Předvolbu ověřte podle skutečné položky.
3. Vyplňte **Štítek (volitelné)**, aby šla položka poznat. Název po přidání pera může být předvyplněný. Pouhé přepsání štítku samo nepřepočítá ani nerozpozná typ inzulinu.
4. Do **Náplně / pera navíc (bez té v peru)** napište počet náhradních plných náplní nebo jednorázových per. Nezahrnujte právě používanou náplň. Počet kusů není počet jednotek inzulinu.
5. Zkontrolujte **IU na pero**. Jde o kapacitu jedné plné náplně či pera. V úvodním průvodci je předvyplněno 300; po přidání pera se předává zadaná plná kapacita. Nejde o právě zbývající množství v otevřeném peru.
6. V **Upozornit ≤ dní** zkontrolujte mez odhadované výdrže. Po otevření je předvyplněno 14. Jednotkou jsou dny; odhad výdrže závisí na zaznamenané spotřebě a může být neznámý.
7. Zvolte **Naskladnit**, nebo před odesláním **Teď ne**.

Bez určeného typu server používá celkovou evidovanou spotřebu místo oddělené spotřeby krátkého nebo dlouhého inzulinu. Nemění tím druh skutečného inzulinu. [Význam odhadu a neznámých hodnot](zasoby.md) je samostatný od výpočtu dávky.

## Čísla, prázdná pole a chyba

Číselná pole přijímají číslice, desetinnou čárku nebo tečku. Aplikace čárku při čtení převádí na tečku. Více oddělovačů ještě nevytváří platné číslo. Senzorový počet dní se při odeslání zaokrouhluje na celé číslo; nepovažujte desetinný údaj za záruku přesně takto uložené doby.

Při prázdném, nečitelném nebo nulovém množství se zobrazí **Bez zadaného množství nelze zásobu hlídat** a tato obsluha požadavek na vytvoření neodešle. Po úpravě množství místní hláška zmizí. Trvalá poznámka **Bez zadaného množství se hlídání nevytvoří.** vysvětluje, proč je počet potřeba.

Ostatní číselná pole nemají stejnou úplnou místní validaci jako server. Prázdný práh není výslovně nastavená nula; při vytvoření server doplňuje svou výchozí mez. Příliš velké nebo nevhodné hodnoty může server odmítnout. Zkontrolujte název, typ, počet, jednotku kapacity či délky a mez upozornění před dalším pokusem. Formulář nezobrazuje všechna podrobná serverová omezení u jednotlivých polí.

## Co potvrzuje výsledek

Po úspěšné odpovědi se okno zavře. V úvodním průvodci následuje nové načtení seznamu. Ověřte název a počet nové položky; je to nový řádek, nikoli automatické sloučení se stejně pojmenovanou zásobou. Po nabídce z průvodce perem ověřte zásobu v [hlavním seznamu Zásoby](zasoby.md) a pero zvlášť v [přehledu per](inzulin-a-pera.md).

Při čekání na uložení se tlačítka **Teď ne** a **Naskladnit** vypnou a potvrzovací tlačítko ukáže průběh. Tím nejsou obecně zablokovaná všechna pole ani ostatní možnosti zavření okna. Úprava textu během čekání nezmění již odeslané údaje. Zavření okna po zahájení požadavku tento požadavek neruší.

Při hlášce **Nepodařilo se uložit do zásob** není vždy jisté, že na serveru nic nevzniklo. Odpověď mohla selhat až po uložení. Před dalším samostatným **Naskladnit** otevřete a načtěte hlavní seznam a ověřte skutečný stav. Tento formulář nemá nabídku **Znovu** se zachováním stejné operace, kterou používá odečet a doplnění v hlavních Zásobách. Další vytvoření může přidat další řádek.

Pokud jste okno zavřeli během čekání, ověřte výsledek stejně. Samotné zavření ani návrat do předchozího průvodce nepotvrzují, že server požadavek neprovedl. Při zjištěné duplicitě pokračujte [úpravou či odstraněním existující položky](zasoby.md), ne dalším vytvářením.

## Prázdný přehled a hlídání zásob

Krok průvodce poprvé ukazuje načítání. Text **Zatím žádné zásoby.** se však může objevit také po selhání jeho počátečního dotazu; sám není důkazem prázdného skladu. Krok nemá vlastní chybové tlačítko pro opakování, úpravu řádku ani smazání. Nejasný stav ověřte v hlavních **Zásobách**, kde jsou tyto akce popsané samostatně.

Nový seznam v průvodci sám neobnovuje místní podklad pro upozornění. Založená položka tedy neznamená okamžitě aktualizované hlídání nebo doručené oznámení. Podklad se obnovuje z dalších míst aplikace, například při načtení hlavních Zásob. [Oznámení](upozorneni.md) navíc závisí na běhu aplikace a systému telefonu.

Oznámení **Docházejí zásoby** pracuje s naposledy uloženým přehledem. Klepnutí v současné implementaci může zobrazit dohledaný text v historii; samo nesměruje přímo do konkrétní položky Zásob. Seznam proto otevřete samostatně. [Historie oznámení](historie-oznameni.md) a [Statistiky](statistiky.md) mají vlastní načítání a význam chybějících údajů.

## Oprava nebo změna po uložení

Pro opravu názvu, typu nebo celkového počtu použijte hlavní [Zásoby](zasoby.md). Pro přidání dalších kusů existujícího druhu použijte tamní **Doplnit**; nový formulář by znovu založil samostatnou položku. Změna záznamu zásoby sama nevrací, nemaže ani nepodává dávku inzulinu a nemění skutečně nasazený senzor.

**Rozsah ověření:** současný kód sdíleného formuláře, celého zásobového kroku, konkrétní návaznost přidání pera, API a serverový kontrakt a skutečné české texty. Zdrojový přezkum není vykonaný telefonní průchod, ověření doručení ani výrobní nebo klinické potvrzení. [Technické vazby](../technika/zasoby-tok.md) rozlišují jednotlivá načtení, vytvoření a místní podklady.

[Obrazové scénáře](../media/statistiky-a-zasoby.md) jsou určené pro oddělenou syntetickou instalaci; snímky nejsou pořízené.
