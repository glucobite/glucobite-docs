# Hlavní přehled a uspořádání karet

Přepínání spodních záložek a opětovné klepnutí na Přehled vysvětluje [návrat nahoru a systémové Zpět](zalozky-a-tlacitko-zpet.md). Pohyb na začátek není obnova měření ani potvrzení uložení.

[Uživatelská příručka](README.md) · [Senzory](senzory.md) · [Pravidla zobrazení](../medicina/zobrazeni-prehledu.md) · [Nastavení](nastaveni.md)

**Přehled** je úvodní obrazovka s glykémií, grafem a kartami posledních záznamů či připojených zařízení. U každé hodnoty rozlišujte čas měření, čas přenosu a vypočtený odhad. Nově otevřená obrazovka může zobrazovat starší data.

[Podrobný průchod všemi kartami a obnovou po návratu z pozadí](prehled-obnova-a-karty.md) vysvětluje i společnou časovou brzdu, zachování posledních údajů při chybě a rozdíl mezi obnovením karty a úspěšným přenosem.

## Horní část a glykémie

Volbou **3 h, 12 h nebo 24 h** měníte časový výřez grafu a místních statistik. Tato volba se ukládá jako výchozí rozsah pro příští otevření. Klepnutí na ukazatel synchronizace v horní liště vyvolá synchronizaci; stav připojení, probíhající přenos a poslední úplný úspěch mají rozdílný význam, viz [synchronizace](../technika/synchronizace.md).

Když zatím nejsou data, přehled nabídne nastavení senzoru. Samotné povolení karty CGM data nevytvoří. Při načítání se zobrazuje ukazatel práce a při chybě chybová zpráva. Pokud je v lokální historii nějaký údaj, může se již zobrazit běžné rozložení, i když aktuální číslo není dostupné.

Velké číslo obsahuje zdroj a stáří. Při starých datech je číslo utlumené a šipka trendu se skrývá; po překročení meze zobrazení se nahradí upozorněním na příliš starou hodnotu. [Meze stáří](senzory.md) pro aktuální číslo a pro vyhodnocení alarmu nejsou stejné. Při dvou čerstvých senzorech lze vidět dva údaje. Výzva k určení hlavního senzoru a upozornění na jejich neshodu jsou součástí stejné oblasti.

Po prvním přihlášení se historie stahuje od nejstarších záznamů. Je-li i nejnovější hodnota starší než zvolené okno grafu, starší APK 1.41.0+55 může do restartu aplikace ukazovat stáří nejstaršího staženého záznamu. Novější zdrojové chování (oprava N4, [doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) jej po dokončení synchronizace nahradí nejnovější hodnotou uloženou v telefonu; číslo se ani tehdy neukáže, protože jde o hodnotu starší než hodinu. [Technický popis](../technika/dashboard-bloc.md#posledni-znama-hodnota).

**Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.

Při přechodu na náhradní senzor aplikace uvede, že původní zdroj neměří a používá se druhý. **Volba hlavního senzoru sama nezaručuje, že místní graf a procenta obsahují pouze tento zdroj.** V současné cestě se pro graf a místní statistiky používají nesmazané záznamy ve zvoleném okně bez stejného filtru rodiny senzoru. Při souběhu senzorů nebo ručních měření je proto porovnávejte se serverovým reportem s vědomím rozdílných vstupů.

## Graf a čas v rozmezí

Graf je orientační přehled průběhu. Vodorovná osa ukazuje místní čas, svislá glykémii v mmol/l. Barevná pásma a barva křivky se vztahují k osobnímu cílovému rozmezí. Svislé značky vyznačují záznamy inzulinu a jídel; přítomnost značky sama nedokládá podání dávky v přesný čas vůči jídlu.

Přepínač **Vyhlazovat CGM křivku** je v Nastavení. Při zapnutí křivka několikrát zprůměruje sousední body; naměřené záznamy, velké číslo a vstupy alarmu tím neupravuje. Popisek pod grafem uvádí **Vyhlazeno** nebo **Surová data**. Klepnutím na tento popisek s ikonou informací otevřete vysvětlení; zavřete je tlačítkem **Rozumím**. Otevření ani zavření vysvětlení samo nepřepíná vyhlazování. [Souvislosti legendy a zobrazených hodnot](../technika/prehled-ui-legenda-tir-hodnota-stitek.md). Graf nyní nenabízí dotykové odečítání každého bodu. Při delším okně navíc omezuje počet kreslených bodů. Spojnice přes mezeru není nové měření.

Karta **Čas v rozmezí** uvádí podíly v cíli, pod a nad cílem a místní souhrn hodnot. Jde o poměr počtu zaznamenaných bodů, nikoli stejný časově vážený výpočet jako na serveru. Pokud nebyl v okně žádný bod, zdejší pomocný výpočet vrací nuly; nulu nelze vykládat jako změřenou nepřítomnost hypoglykémie. [Přesné rozdíly](../medicina/zobrazeni-prehledu.md) vysvětlují také trend a zaokrouhlení.

## Význam jednotlivých karet

| Karta | Co zobrazuje a kam pokračovat |
|---|---|
| Aktivní inzulín (IOB) | Odhad z rychlého inzulinu v U. Neznámé množství dávky a nenačtené parametry jsou samostatná varování. Běžná číselná hodnota včetně 0 U má neutrální barvu; další větve se používají nad 2 a nad 5 U. Jde o pevnou prezentaci aplikace, ne osobní bezpečnostní limit. Viz [IOB](nastaveni-iob.md). |
| Inzulín v náplni pera | Zbytek odvozený od evidence náplně a odečtených dávkových záznamů. Zobrazují se sledovaná pera se známým zbytkem. Varování se řídí mezí daného pera. Viz [pera](inzulin-a-pera.md). |
| Životnost senzoru | Evidovaná relace senzoru a čas do konce; není to měření skutečné zbývající přesnosti senzoru. Viz [senzory](senzory.md). |
| Docházející zásoby | Jen položky, které server označil jako nízké. Klepnutím otevřete sklad. Prázdná karta se nezobrazuje; při nedostupném načtení to není důkaz dostatku zásob. Viz [zásoby](zasoby.md). |
| Garmin hodinky | Čtyři zvolené veličiny. Záhlaví ukazuje stáří celku, starší jednotlivá veličina může mít vlastní údaj. Denní součet ze včerejška se nevydává za dnešní. Viz níže. |
| Oura — připravenost | Dostupné skóre Readiness, odchylku teploty a datum. Odchylka teploty není tělesná teplota změřená teploměrem. Karta může ukazovat starší poslední dostupný den. Viz [Oura](oura.md). |
| Ranní zátěž | Serverové skóre 0–100 a slovní třídu. Chybějící složky a stáří jsou součást výsledku; při více než jedné neznámé složce nebo příliš starých datech se karta skryje. Jde o vlastní odhad aplikace, nikoli diagnózu. |
| Čas v cílovém rozmezí (TIR) | Místní bodové podíly ve zvoleném okně; význam je popsán výše. |
| Příští kontrola u lékaře | Termín z profilu a počet dnů / informace dnes, zítra či již proběhlo. Bez termínu se karta skryje. Změna v [profilu](profil-a-mereni.md). |
| Poslední záznamy | Společný seznam jídel, dávek a zaznamenané léčby hypoglykémie od nejnovějšího. Součet připojených dávek u jídla nevytváří další dávku. Zobrazení prostřiků lze nastavit a dočasně rozbalit. Podrobnosti a opravy: [deník](denik.md). |

U hlavních hodnot se mohou objevit texty k samostatné korekci, připomínce dávky a opožděné dávce po jídle. Jejich odstranění z přehledu není záznamem, že byla dávka podána. Je-li poslední známá glykémie pod 4,0 mmol/l, nabízí se [záznam léčby hypoglykémie](lecba-hypo.md), a to i tehdy, když je hodnota starší než hodinu a Přehled ji jako číslo nezobrazuje; karta pak číslo neuvádí. Tento formulář eviduje skutečně přijaté položky. Pruh **aplikace neběží naplno** odkazuje na omezení zpracování a souhlasů. Samostatný pruh možné nemoci lze zavřít pro danou instanci obrazovky; zavření neopravuje vstupní data ani nesnižuje klinické riziko.

## Čas posledního bolusu

Pod IOB může být **Poslední bolus před …**: čas nalezeného záznamu rychlého inzulinu v telefonu, i když je samotné IOB 0 U. Nejde o velikost dávky ani potvrzení skutečného podání. Do minuty se ukazuje „právě teď“, potom celé minuty, hodiny s minutami a od 24 hodin celé uplynulé dny. Řádek nemá vlastní akci po klepnutí.

**Nevíme — v telefonu není záznam rychlého inzulinu** není potvrzení, že jste žádnou dávku nepodali. **Záznamy dávek nejde načíst** znamená chybu čtení. V případě nesrovnalosti porovnejte údaj se záznamem v Deníku a stavem synchronizace; časový řádek sám nic nedoplní ani nepřepočítá. Během prvního načtení může být prázdný. Skryje se s kartou IOB, kromě jejího návratu při příslušném varování. [Přesné meze místního výběru a obnovy](../technika/posledni-bolus-radek.md) vysvětlují také budoucí záznamy a rozdíl proti serveru či hodinkám.

## Upravit přehled

[Podrobný postup úprav a řešení potíží s uložením](upravit-prehled.md) popisuje všechny vstupy editoru, skryté varovné karty, prohození Garmin hodnot a hranice resetu.

Otevřete **Nastavení → Upravit přehled** nebo příslušnou úpravu přímo na přehledu. Dlouhé podržení karty Garminu otevře stejný editor. V seznamu karet přesuňte kartu tažením za **☰** a přepínačem ji zobrazte či skryjte. Změny se projeví hned, není samostatné tlačítko Uložit. Ukládají se místně; při neúspěšném zápisu může současné rozložení fungovat jen do restartu. Editor chybu zápisu neoznamuje samostatným dialogem.

Aktuální glykémii s upozorněními, záznam léčby hypoglykémie, pruh omezeného běhu a upozornění na možnou nemoc tímto editorem nelze přesunout nebo skrýt. Karty IOB, náplně, životnosti senzoru a zásob mají zvláštní režim: **při odpovídajícím varování se zobrazí i skryté**, s vysvětlujícím popiskem. U IOB tento návrat konkrétně hlídá neznámé množství dávky; nevztahuje se automaticky ke každému možnému upozornění na parametry.

Přepínač **Upozornění při korekci** ovládá příslušné texty v aplikaci. Není systémovým vypínačem glykémických alarmů a nemění vypočtenou dávku. Význam pravidel popisuje [korekce](korekce.md).

V části **Garmin karta — 4 hodnoty** vyberte tep, Body Battery, stres, kroky, klidový tep, kalorie, patra, aktivní minuty, dechovou frekvenci, SpO₂ nebo vzdálenost. Když vyberete veličinu už použitou jinde, obě pozice se prohodí. Při chybějící hodnotě se ukáže pomlčka. Nula v dodaném číselném poli se zobrazuje jako nula; není náhradou chybějícího pole.

**Obnovit výchozí** vrátí pořadí a viditelnost deseti karet i výchozí čtyři hodnoty Garminu. Tento úkon neresetuje zdravotní data ani všechny ostatní preference, včetně samostatného přepínače korekčních upozornění. Dole na přehledu je při skrytých kartách odkaz **Skryté karty: … · Upravit**.

**ID:** U-DASHBOARD-01. **Vlastník:** mobil. **Stav:** statická revize dosažitelných karet, editoru, DAO a výpočtů; zařízení a přístupnost dosud neověřeny průchodem. **Vydání:** [evidence](../zmeny/vydani.md). **Podklady:** `DashboardBloc`, `DashboardPage`, `DashboardLayoutStore`, `DashboardLayoutEditorPage`, `GarminCiqDashboardCard`, `GlucoseReadingDao.watchLastHours`, `MockCgmService`.

Otázka **Byla to pizza dávka?** se vztahuje k již zapsanému inzulinu. [Samostatný návod](pizza-oznaceni.md) vysvětluje odpověď, odložení i pozdější opravu v Deníku.

Řádek **dnešní připomínka zrušena** vysvětluje [stav denního plánu](denni-pripominka-davky.md), sám podání dávky ani zrušení všech budíků nepotvrzuje. Varování **IOB může být vyšší** má akci **Doplnit** pro nedávný neúplný záznam pera; postup a kontrolu před opakováním popisuje [správa per](sprava-inzulinovych-per.md#varování-u-aktivního-inzulinu-a-návrhu). Tyto prvky se podle současného zdroje obnovují také po návratu z pozadí, se společným časovým omezením a různým zacházením s chybou. [Úplné souvislosti](../technika/prehled-dotazy-a-varovani.md).

Rozvržení karet Přehledu je oddělené od [uspořádání nabídky pod plus](nabidka-akci.md). V nabídce plus můžete přesouvat a skrývat pracovní akce; Léčba hypo zůstává viditelná.

V anglickém zobrazení zdrojového mobilu 1.32.0+46 se nadpis sjednocuje se záložkou **Overview**. Minuty, hodiny a dny stáří synchronizace používají jazyk aplikace; tento čip stále není stářím měření. [Význam a meze stavového textu](../technika/pruvodce-a-stavove-texty.md#platnost-odkazu-a-jazyk-přehledu).

[Jak Přehled skládá a obnovuje údaje](../technika/dashboard-bloc.md) vysvětluje zdroj, stáří, souhrny a chování po návratu do aplikace.
