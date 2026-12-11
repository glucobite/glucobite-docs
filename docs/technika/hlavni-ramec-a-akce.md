# Hlavní rámec aplikace a cíle rychlých akcí

[Synchronizace časového pásma](casove-pasmo-telefon-profil.md) vysvětluje samostatnou návratovou brzdu, odpověď profilu a zrcadlo Libre.

[Technika](README.md) · [Reference rámce](../reference/mobile/hlavni-ramec.md) · [Reference definic akcí](../reference/mobile/definice-rychlych-akci.md) · [Nabídka plus a její editor](nabidka-akci.md) · [Uživatelská orientace](../uzivatel/nabidka-akci.md)

**ID:** MOD-MAIN-SCAFFOLD-AND-FAB-DEFINITIONS. Vlastník: mobil / hlavní navigace. Platnost: [dokumentovaný snímek](../zmeny/vydani.md), přezkum 23. října 2026. MainScaffold je společný rámec přihlášené aplikace. Drží přístup ke čtyřem větvím navigace a obsluhuje návrat do popředí, čekající klepnutí na oznámení a tlačítko plus. Jednotlivé stránky, CGM služby a jejich data mají vlastní životní cyklus.

## Čtyři záložky a systémové Zpět

Spodní lišta nabízí Přehled, Deník, Statistiky a Menu. Klepnutí předá index společné TabNavigace, nikoli přímo libovolnému novému routeru. Podrobnosti zachování formuláře a návratu na kořen řeší její pravidla. Centrální plus se vykresluje samostatně mezi záložkami; obal fabMimoKlavesnici řeší viditelnost při otevřené klávesnici. Od RUN10 router na obrazovkách darování dat (`/donation` a vše pod `/donation/`) předá `bezFabu: true` a plus se tam nezobrazí vůbec, protože zakrývalo tlačítka průvodce ([`bezFabuNaCeste`](../reference/mobile/chatgpt-ui.md#symbol-ac63d1716a79c686)). Spodní lišta se čtyřmi záložkami zůstává.

| Stav při systémovém Zpět | Co dělá rámec |
|---|---|
| Lze popnout detail na větvovém nebo root navigátoru | Vrátí false a nechá další navigaci provést obvyklý návrat; sám detail neodstraňuje |
| Jsme na kořeni jiné hlavní záložky než Přehled | Oznámí změnu a přepne shell na index 0; stisk označí za zpracovaný |
| Jsme na kořeni Přehledu, předchozí stisk nebyl před méně než 2 s | Zapamatuje čas a ukáže lokalizované připomenutí dalšího stisku |
| Jsme na kořeni Přehledu a rozdíl proti poslednímu stisku je <2 s | Vrátí false a propustí další obsluhu směrem k ukončení |

Rovnost 2 s už není rychlým druhým stiskem. Čas posledního stisku je statický v procesu a dispose jej nemaže. Metoda sama nevolá ukončení systému. Tyto větve byly v tomto přezkumu přečtené; nový skutečný průchod tlačítkem Androidu se neprovedl.

## Co vzniká při připojení a návratu

InitState zaregistruje lifecycle observer, požádá službu o případnou obnovu IOB parametrů a založí patnáctiminutový časovač pro opakované posouzení jejich stáří. Není to příkaz každých patnáct minut vynutit úspěšný síťový přenos ani přepočet dávky. Vlastní podmínky obnovy a chyby patří do [služby parametrů IOB](iob-parametry.md).

Rámec také poslouchá pendingOpenSignal. Po prvním snímku vyzvedne informaci o spuštění z notifikace a naváže zpracováním čekajícího klepnutí. Při resumed bez čekání zahájí toto zpracování, obnovu cache oprávnění pro provozní heartbeat, kontrolu časové zóny, nabídku nepotvrzeného [upozornění na změnu pásma](casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma) a posouzení obnovy IOB parametrů. Nejde o jednu čekanou transakci. Samotná komentářová věta o neházení chyb není důkazem libovolného selhání všech závislostí.

Dispose zruší vlastní Timer, odebere oba listenery (čekající klepnutí a změna pásma) i observer a zavolá super.dispose. Nezastavuje tím celou CGM službu a automaticky neruší všechny dříve zahájené Future. Při dokumentování nebyl tento nový lifecycle spuštěn: nezaložil se skutečný časovač a nezačaly služby či jejich síťové požadavky.

## Klepnutí na oznámení

`_showPendingNotification` nastaví místní guard ještě před prvním await. Dvě současné události ve stejném stavu proto neotevřou dva detaily touto metodou zároveň. Nejde však o globální zámek notifikací ani o ochranu procesu senzoru.

Nejprve se spotřebuje čekající položka, teprve potom se ověří mounted. Má-li položka známý target, rámec předá navigaci podle tabulky. Jinak při přítomném entry otevře úplný detail textu. Na dokončení cílové stránky nečeká; na zavření detailního dialogu ano. Běžnou výjimku loguje a guard uvolní ve finally. Zánik rámce po spotřebování položky proto nelze vydávat za garantované opakované otevření po dalším mountu.

| Známý target | Navazující místo |
|---|---|
| Zápis dávky | /insulin-entry |
| NFC sken | Existující showPenScanSheet |
| Náplň nebo jehla pera | /insulin-pens |
| Přihlášení | Samostatná kontrola, zda odhlášení stále trvá, pak podporovaná přihlašovací cesta |
| Bez cíle, ale s textovým záznamem | NotificationDetailDialog |

Otevření místa neznamená podání inzulinu, provedený NFC sken nebo uloženou výměnu náplně. [Přihlášení z oznámení](../reference/mobile/prihlaseni-navaznosti.md) a [uživatelská upozornění](../uzivatel/upozorneni.md) rozlišují další předpoklady.

## Jak plus získá své akce

Při otevření plus nejprve existuje výchozí rozvržení a vypnutý tip. Rámec zkusí získat předvolby, načíst osobní pořadí a označit jednorázový tip. Běžná chyba ponechá použitelný výchozí stav. Po načítání kontroluje mounted a otevře modální list se SafeArea. Pokud se předvolby nezískaly, lze list místně upravit, ale rodič změny nemá kam uložit. [Editor a persistence](nabidka-akci.md) popisují úplné důsledky.

Definice nyní sestavuje jediná `fabAkceDefinice`. MainScaffold jí dodá zavření modalu, otevření RescueDialog s cgmValue=null, existující pomocník pera a otevření trasy. Factory pouze připraví devět položek. Vytvoření seznamu samo žádný cíl neotevře.

| Stabilní ID | Název v současné češtině | Akce po zavření listu |
|---|---|---|
| hypo | Léčba hypo | Dodaný RescueDialog |
| tlak | Tlak | /blood-pressure |
| glykemie | Glykémie | /manual-glucose |
| inzulin | Inzulín | /insulin-entry |
| korekce | Korekce | /korekce |
| pero | Pero | Dodaný showPenScanSheet |
| jidlo | Jídlo | /quick-add |
| jidlo_ai | Jídlo s AI | /meal-ai |
| jidlo_rucne | Jídlo bez katalogu | /meal-manual |

Každá akce nejprve zavře list. Hypo a Pero potom uvnitř svých async obsluh vyčkají na dodanou Future. Sedm cest používá různé instance jedné společné closure: zavřít a předat konkrétní řetězec cíle. MainScaffold cestu spouští bez čekání na její pozdější zavření. Pokud zavření samo vyvolá výjimku, další otevření se neprovede; vlastní retry zde není.

Devět produktových ID a jejich cíle jsou samostatná stabilní vazba. Devět dřívějších inline callbacků bylo nahrazeno společnou factory a čtyřmi obsluhami calleru. Starý identifikátor jednoho zdrojového callbacku se proto nemá přidělit sedmi různým instancím generické closure; historické odkazy mají mapu k současnému významu.

## Chybějící definice a velké písmo

Běžná nabídka nejprve porovná viditelné ID rozvržení se skutečnými definicemi. Chybějící ID vypíše do technického logu a nevloží je do seznamu řádků. Přímé vykreslení řádku má další ochranu: pro chybějící položku vrátí prázdný widget s klíčem fab_akce_chybi_[id]. Tato ochrana neobnovuje chybějící cílovou akci a nepřidává ji do počtu uživatelem skrytých dlaždic.

Model stále chrání Hypo proti skrytí v osobním rozvržení. To není obecná záruka, že widget dokáže vytvořit chybějící definici, pokud mu ji libovolný caller vůbec nepředal. Současná factory vrací všech devět položek. Duplicitní ID ve vstupním seznamu widgetu naopak při tvorbě mapy ponechá poslední definici.

Při textovém měřítku scale(10)≥16 se řádkové položky skládají pod sebe. Korekce nadále používá široký řádek. Syntetické kontroly vykonaly původní `_nabidka` a `_radek` se záznamovými widgety při měřítku 1 a1,6; skutečné rozměry písma, zalamování, čtečka a Flutter render tím nejsou převzaté.

## Důkazy a meze

Nová sada má 29/29 kontrol: čtyři porovnání celých Dart AST a25 vykonaných případů původní factory, ID/rozvržení a vybraných builderů. Devět akcí má nezávisle stanovený očekávaný cíl i pořadí close→target. Ověřené jsou také konkrétní české názvy, klíče tří akcí, předaný akcent, chybějící definice, jejich log, prázdný list a čekání async Hypo callbacku.

MainScaffold má všech 31 současných definic referenčně dohledatelných napříč novou a dřívější referencí; nově popsaný lifecycle a systémová navigace jsou source-only. Celý nový text factory má šest definic. Dva změněné projektové testy byly porovnané podle AST; Flutter test runner se neprovedl. Skutečná současná projektová sada vazby ID/cíl je v u15_rizika_drobnosti_2026_10_19_test.dart; starší komentář odkazující na jiné jméno není důkazem chybějící implementace.

Starší 108 izolovaných kontrol nabídky mají zachovaný původní rozsah a nebyly nově spuštěny ani přičteny. Neproběhla skutečná navigace, léčení, NFC, systémové gesta, spuštění služby, klientský účet ani klinické převzetí. [Úplná reference rámce](../reference/mobile/hlavni-ramec.md) · [Factory a closure](../reference/mobile/definice-rychlych-akci.md).
