# Korekce bez jídla

[Rozcestník](../README.md) · [Návrh k jídlu](jidlo-a-navrh.md) · [Zapsat inzulin](inzulin-a-pera.md) · [Vzorec a omezení](../medicina/korekce.md)

**Korekce** je samostatný výpočet bez připojeného jídla. Otevřete ji tlačítkem vedle aktivního inzulinu na **Přehledu**, nebo přes prostřední **+ → Korekce**. Druhá cesta je dostupná i po skrytí karty IOB, pokud není skrytá samotná dlaždice Korekce v [nabídce plus](nabidka-akci.md). Skrytou dlaždici znovu zobrazíte přes + → Upravit. Stránka se jmenuje **Korekce bez jídla**.

Výpočet potřebuje spojení se serverem, použitelnou aktuální glykémii, údaje o dávkách pro IOB a použitelnou citlivost na inzulin (ISF). Před žádostí se aplikace pokusí odeslat dosud nesynchronizované dávky, s čekáním nejvýše deset sekund. Pokud nelze spolehlivě určit potřebné vstupy, může vrátit „nevím“ bez číselného návrhu.

## Odkud se vezme glykémie

Použije se čerstvý údaj vybraného CGM. Pokud chybí a existuje čerstvé ruční měření, může se počítat z něho. Potom stránka uvádí **Počítáno z glukometru — trend chybí.** To znamená, že výpočet nedostal trend ze série glukometru.

Před prvním načtením korekce se aplikace pokusí nejvýše tři sekundy převést čekající hodnoty Syai do místní databáze; při chybě pokračuje s tím, co už má. Stránka uvádí dohledaný zdroj zobrazené glykémie a může varovat, že dávky v karanténě nejsou v IOB. Tyto řádky jsou kontext, nikoli nový výpočet. Desetinný oddělovač okolních čísel odpovídá jazyku aplikace.

Při současném čerstvém CGM a ručním měření vznikne výběr **Ze senzoru / Z glukometru**, pokud se liší alespoň o 2,0 mmol/l nebo ruční měření leží pod 3,9. Aplikace ukáže obě hodnoty. Volba platí pro aktuální konflikt, ne jako trvalé přenastavení všech zdrojů. Nové ruční měření může vyžadovat nové rozhodnutí. Při menším rozdílu bez nízkého ručního měření používá tato větev CGM.

Bez použitelného údaje stránka nabídne **Zadat glykémii ručně** a **Spočítat znovu**. Zapište skutečné měření a jeho čas podle [návodu k glykémii](senzory.md#zadat-glykémii-ručně). Pouhé otevření formuláře nevytváří měření a předvyplněnou hodnotu nelze pokládat za výsledek měření.

## Jak číst výsledek

| Stav | Výklad a další krok |
|---|---|
| Kladný návrh v U | K dispozici je vypočtený návrh, rozpad na korekci, odpočet aktivního inzulinu a trend, případná omezení a tlačítko přijetí. |
| **0 U** s vysvětlením | Výpočet proběhl a další korekce podle jeho pravidel nevychází: glykémie není nad cílem, IOB ji pokrývá nebo korekci zmírnil pokles. Nula není chybějící výsledek. |
| Dosažený strop aktivního inzulinu | Zvláštní omezený stav. Přečtěte jeho vysvětlení; běžné tlačítko přijetí kladné korekce se zde nezobrazuje. |
| **Nevím — glykémie ze senzoru není čerstvá** | Neexistuje použitelný aktuální vstup. Aktualizujte data nebo zadejte skutečné čerstvé měření. |
| **Nevím — možná nesynchronizovaná dávka** | Mobilní a serverová evidence není dostatečně sladěná. Vyčkejte synchronizace a počítejte znovu. |
| Chybějící ISF | Nelze vytvořit číselnou korekci. Zkontrolujte pacientský profil a vysvětlení zdroje ISF. |
| Nedávný smíšený inzulin | Tato výpočtová větev jej neumí bezpečně zahrnout; číselný návrh není dostupný. |
| Nízká glykémie | Aplikace blokuje inzulinový návrh a zobrazí vlastní informaci o řešení hypoglykémie; nejde o běžnou nulovou korekci. |
| Chyba serveru nebo spojení | Výpočet se nepodařil. Chybová zpráva není výsledek 0 U. |

Nad výsledkem je použitá glykémie a **korekční cíl**. Cíl není automaticky horní mez osobního pásma. Pod výsledkem lze dohledat zdroj ISF a informaci, zda se korekce kvůli poklesu snížila. **Na pero** je další řádek se zaokrouhlením na krok pera a případnou poznámkou; hlavní rozpad stále vysvětluje původní výpočet. Jeho [podmínky zobrazení a vazbu na výpočet](../technika/na-pero-cesta-vystupu.md) popisuje samostatná technická kapitola.

Pokud byl použit strop, **Ukázat spočtenou dávku (bez stropu)** pouze odkryje informaci o mezivýsledku. Nevypíná strop ani nezmění schválenou velikost návrhu. **Schovat spočtenou dávku** ji znovu skryje.

<a id="zdroj-glykemie-a-davky-v-karantene"></a>
## Zdroj glykémie a dávky v karanténě

Řádek **Zdroj glykémie** vysvětluje původ už zobrazeného měření. Může uvést Libre, Dexcom, Syai, ruční měření glukometrem, neznámý kód nebo **nevíme — hodnotu se v telefonu nepodařilo dohledat**. Když je ve stejném čase více různých zdrojů, vypíše jejich názvy a vysvětlí, že nelze určit původ hodnoty výše. Podobné cesty jednoho zdroje, například Libre přes API a BLE, se pro tento popisek sloučí. Popisek sám nemění použitou glykémii a není novou kontrolou její čerstvosti.

**Syai (neověřený odesílatel)** je samostatné výstražné znění podle uloženého stavu příjmu. Nezaměňujte je za běžný popisek známé značky. Během dohledávání může být řádek krátce prázdný; trvá-li čtení déle než tři sekundy, zobrazí nevíme. Pozdější dokončení jej může upřesnit.

Žluté upozornění **Z jiného serveru čekají na potvrzení dávky z posledních 6 h (…) — IOB je neobsahuje** znamená, že vybrané dávky v karanténě nejsou součástí zobrazeného IOB. Přečtěte jejich evidenci v Nastavení a rozhodněte o nich v průchodu karantény. Varování je neimportuje ani nepřepočítá návrh. Když počet nelze přečíst nebo se dlouho načítá, text výslovně uvede **Nevíme, zda z jiného serveru nečekají na potvrzení dávky…**. Neznámý stav není potvrzením, že žádná dávka neexistuje. Šest hodin je hranice tohoto softwarového upozornění, nikoli obecný údaj o účinku každého inzulinu.

Zdrojový řádek a karanténní upozornění se nezobrazují ve všech stavech karty stejně. [Přesné stavy, texty a meze](../technika/davkove-karty-zdroj-a-karantena.md) odlišují nalezený zdroj, více zdrojů, chybu a čekání. Jejich pouhé zmizení není potvrzením úplnosti všech vstupních dat.

## Čas posledního bolusu

Ve výsledku korekce může být také **Poslední bolus před …**. Čte místní záznam rychlého inzulinu a doplňuje časový kontext; nepřepočítává návrh a jeho klepnutí nemá vlastní akci. Nenalezený záznam a rozpoznaná chyba čtení mají odlišné hlášky „nevíme“, nenahrazují se nulou. Během prvního načítání může být řádek zatím prázdný. Řádek není vložen do každého stavu načítání, hypo nebo „nevím“. [Jak údaj číst](prehled.md#čas-posledního-bolusu) a [odkud se bere](../technika/posledni-bolus-radek.md).

## Doprovodná upozornění

Stránka může uvést nedávné jídlo, pokles glykémie, zbývající IOB, více rychlých dávek v poslední hodině nebo nedávný záznam léčby hypoglykémie. Tyto texty čtěte spolu s výsledkem. Samostatná upozornění na jídlo, aktivní inzulin a předchozí léčbu hypo sama dávku nepřepočítávají. Část poklesového chování už je naopak zahrnuta ve vzorci; rozdíl vysvětluje [matematická kapitola](../medicina/korekce.md).

Upozornění na **dávky neznámé velikosti** znamená, že IOB nemusí obsahovat všechno. Informace o **nenačtených parametrech IOB** znamená použití náhradní sady parametrů v telefonu. Tyto informace neignorujte jen proto, že server vrátil číslo.

## Než si dáte korekci a skrývání rad

Box **Než si dáte korekci** může uvést jídlo, pokles glykémie nebo zbývající aktivní inzulin. Jde o text v aplikaci; jeho zavření nemění dávku, IOB ani systémové alarmy. Vypínač **Upozornění při korekci** v Nastavení a v editoru Přehledu ovládá zobrazení těchto textů.

Na Přehledu křížek skryje právě viditelné rady. U jiného jídla nebo po pozdějším vyhodnocení skončené a znovu vzniklé situace se rada může vrátit. Rada o IOB se může vrátit také při překročení vyššího celočíselného pásma dodané hodnoty. Samotný malý vzestup po předchozím poklesu proto nemusí návrat vyvolat. Skrytí je dočasná paměť běžící aplikace, nikoli trvalé vypnutí.

Na stránce Korekce a v kartě návrhu není tento křížek zapnutý; stejná rada se tam může zobrazit bez ohledu na skrytí na Přehledu. Podrobné [podmínky a příklady](../reference/mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility) oddělují viditelnost od výpočtu a jeho omezení.

## Přijetí a následný zápis

Tlačítko **Dám si … U** se nabízí pouze pro kladný běžný návrh. Během potvrzování je blokované, aby nevznikly dvě souběžné akce. Mobil znovu kontroluje aktuálnost a server může potvrzení odmítnout například po změně měření, IOB nebo vypršení návrhu. V takovém případě zůstává nutný nový výpočet.

V současném zdroji se po úspěšném potvrzení a zapamatování stránka zavře. Krátká hláška **Zapamatováno — dávku z pera do 10 minut přiřadím k téhle korekci. Bez pera ji zapište ručně.** nabízí **Zrušit**. Tato změna U2-4 je zahrnuta v [doloženém APK 1.25.1+35](../zmeny/vydani.md). Současné doložené APK1.26.0 používá uvedené vykání; chování přiřazení se nemění.

1. Po přijetí rozlišujte zapamatovaný návrh od skutečně podané a zaznamenané dávky. Stisk nic nepodá a nevytvoří inzulinový záznam.
2. Pokud dávku eviduje podporované pero, načtěte jeho záznamy obvyklým postupem. Aplikace hledá **první novou rychlou dávku podle času v peru**, od dvou minut před stiskem do deseti minut po něm, včetně obou hranic. Další dávky téhož skenu k této korekci nepřičítá.
3. Po skenu zkontrolujte skutečný záznam v [Deníku](denik.md) a stav synchronizace. Hláška **Dávka … U (…) přiřazena ke korekci.** sama nezaručuje, že se uložil odkaz a proběhlo jeho serverové potvrzení; tyto kroky mohou selhat odděleně.
4. Bez pera zapište skutečnou dávku ručně se správným množstvím a časem podle [návodu](inzulin-a-pera.md). Formulář má vlastní předvyplnění; nelze předpokládat, že automaticky převzal přijaté množství.

**Zrušit** v osmivteřinové hlášce odstraní místní čekání na přiřazení. Již přijatý návrh na serveru ani skutečně podanou dávku tím neruší. Pozdější návrh jídla může čekání přepsat; při přepnutí účtu se čekající údaje čistí.

Pokud se zapamatování nepodaří kvůli chybě úložiště nebo v odpovědi chybí ID, aplikace otevře **Přidat dávku** jako náhradní krok. Zapište jen skutečně podanou dávku. Neopakujte podání ani záznam kvůli samotné chybě přiřazení.

## Když přiřazení po skenu chybí

| Situace | Význam |
|---|---|
| Sken přijde později, ale nová dávka má čas v uvedeném okně | Může se přiřadit i při pozdním skenu; rozhoduje čas dávky, nikoli přiložení telefonu. |
| Žádná vhodná nová dávka, okno ještě běží | Aplikace čeká; tato větev samostatnou hlášku nevypisuje. |
| Po konci okna sken nenajde vhodnou dávku | Čekání zruší a uvede, že korekce zůstává bez přiřazené dávky. Pokud byla podána jinak, evidujte skutečnost ručně. |
| Uběhlo deset minut bez dalšího skenu | Samotný čas tuto hlášku nespustí. Nejde o upozornění naplánované na konec okna. |
| Prostřik není označený jako prostřik | Může být omylem prvním kandidátem. Mechanismus vynechává pouze rozpoznané záznamy; po importu ověřte jejich význam. |
| Ruční záznam | Používá vlastní zachované třicetiminutové čekání podle času ukládání. Desetiminutové pravidlo pera se na něj automaticky nepřenáší. |

**Zavřít** opustí stránku bez nového zápisu dávky. Výpočet ani přijetí návrhu neovládá pero a nepodá inzulin. Při pozdějším zápisu či NFC importu se může dávka přiřadit k čekajícímu návrhu; dostupnost této vazby a potvrzení na serveru jsou oddělené od úspěchu místního zápisu dávky.

Doklad: `KorekcePage`, `KorekceToken`, `BolusCalculatorCubit.loadKorekce`, `BolusGlykemieRozhodnuti`, sdílené potvrzení a endpoint `/api/v1/bolus-calculator/korekce` ve [snímku](../zmeny/vydani.md). [Technické párování](../technika/korekce-a-pero.md) vysvětluje přesné pořadí a poruchové větve. Stav: rozbor kódu a 65 izolovaných kontrol tokenu a potvrzovacího pomocníka; bez nového průchodu na telefonu a bez odborného schválení léčebného postupu.

[Technický popis informativních upozornění](../technika/korekcni-upozorneni.md) rozlišuje poslední serverové jídlo, předaný trend a IOB již vypočteného návrhu. Samotné upozornění dávku ani IOB nepřepisuje.
