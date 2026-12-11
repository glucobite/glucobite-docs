# Pruh a oznámení při nepřihlášeném senzoru

[Monitoring na pozadí](stav-monitorovani-na-pozadi.md) · [Uživatelské řešení výpadků](../provoz/vypadky.md) · [Reference funkcí](../reference/mobile/cgm-pruh-a-oznameni.md)

Telefonní připojení senzoru a příchod hodnot ze serveru jsou dvě různé cesty. Zdrojový mobil **1.32.0+46** při chybějícím živém senzoru upravuje text podle nedávného měření. Nemění tím prahy alarmů ani jejich výpočet. Nasazení opravy na telefon zatím není doloženo; stav rozlišuje [evidence vydání](../zmeny/vydani.md).

## Jak vzniká text na Přehledu

Dashboard nejprve zkontroluje příznak resetu zabezpečeného úložiště, nedostupného serverového přihlášení a selhaného přihlášení Dexcomu. Tyto zprávy mají přednost. Pak se ptá registru, zda existuje živý zdroj v telefonu.

Pokud žádný není, uloží značku tohoto stavu pro službu na pozadí. Ze zobrazené aktuální glykémie a uloženého posledního měření použitého službou vybere novější kladný čas. Až potom posoudí jeho stáří:

| Vybraná značka | Textová větev |
|---|---|
| Chybí nebo je nekladná | Bez nedávných dat |
| Je více než 5 minut v budoucnosti | Bez nedávných dat |
| Není starší než 30 minut včetně a neleží za budoucí tolerancí | Nedávná data |
| Je starší než 30 minut | Bez nedávných dat |

Přesná hranice 30 minut i čas přesně 5 minut v budoucnosti projdou. Tato okna jsou vlastní technické rozhodnutí pro zprávu o zdroji. Nejsou prahem hypoglykémie ani důkazem klinické použitelnosti měření.

S nedávnými daty se zobrazuje text začínající **„V telefonu není přihlášený žádný senzor“**, pokračující vysvětlením serverových hodnot se zpožděním. Tento přesný český prefix přepíná pruh na žlutou barvu. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) jsou obě věty pruhu i oznámení 41 v ARB (`z6PruhInfo`, `z6PruhPoplach`, `z6NotifInfo`, `z6NotifPoplach`) a zobrazí se v jazyce aplikace; česká znění se nemění a žlutou variantu aplikace pozná ve všech jazycích (`jePruhBezSenzoruInformativni`). Titulek oznámení „Senzor není připojený k této aplikaci“ zůstává česky. Bez nedávných dat se použije červená varianta začínající **„Není přihlášený žádný senzor“**. Klepnutí v této větvi vede k nastavení senzoru; zprávy o serverovém přihlášení mají vlastní cíl.

## Co žlutý pruh neprokazuje

Větev bez živého zdroje vrací zprávu **před** pozdější kontrolou stáří služby na pozadí a oprávnění k oznámením. Žlutý pruh proto sám nepotvrzuje, že běží vyhodnocení a že může přijít zvukové nebo viditelné upozornění. Jeho věta o počítání alarmů vychází z nedávné značky měření, nikoliv z nové kontroly doručení.

Izolovaný běh původního Dashboard těla se synteticky zamítnutým oprávněním a šest hodin starým cyklem vrátil při nedávném měření informační text. Ani jeden z obou pozdějších pozorovatelů nebyl zavolán. Jde o doloženou hranici této zprávy, evidovanou jako nález; není to nový test skutečného telefonu.

Výběr maxima má další mez. Je-li viditelné měření staré jednu minutu, ale druhá značka leží šest minut v budoucnosti, vybere se budoucí značka a následná kontrola ji odmítne. Platné nedávné měření se pak znovu nezkusí. Výsledkem je negativní text. Dokumentace toto chování popisuje; aplikaci nemění.

## Oznámení ze služby na pozadí

Oznámení **41** používá uložené příznaky resetu, chybného Dexcom přihlášení, žádného živého zdroje a nedostupného serverového tokenu. Reset, Dexcom a token platí hned; příznak žádného živého zdroje až po 10 minutách trvání. S platným příznakem má oznámení dvanáctihodinovou brzdu od posledního hlášení, která platí i při změně textové varianty. Bez příznaku se dříve zobrazené oznámení zruší a brzda smaže až po 10 minutách souvisle bez příznaku; do té doby oznámení i brzda zůstávají. Bez příznaku a bez dřívějšího hlášení se nic neposílá. Ve vydaném APK 1.41.0+55, ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v repozitáři rozhoduje [`id41Krok`](../reference/mobile/mobilni-ochrany-r1-md.md#symbol-2575a8d3a589b339) a kontrola běží v průchodu synchronizace až po kroku tokenu a Syai ([karta](../reference/mobile/cgm-pruh-a-oznameni.md#symbol-bdebf5f03bed5650)).

Priorita textu je: nedostupný backend token → reset úložiště → chybné Dexcom přihlášení → zapnuté a mlčící Syai → obecně žádný senzor ([karta](../reference/mobile/cgm-pruh-a-oznameni.md#symbol-34eddbeb3fb1abb9)). Větev Syai má titulek „Syai neposílá hodnoty“ a vzniká jen pro stav, ve kterém Syai nic neposlalo nebo mlčí; vypnuté, připojené nebo teprve čekající Syai i neznámý stav dávají dosavadní texty. Obecná větev vyjmenuje zdroje z registru zdrojů. Jen poslední větev používá nové posouzení stáří. Na rozdíl od Dashboardu čte pouze uloženou značku posledního měření, nikoliv maximum s právě zobrazenou hodnotou. Oba povrchy se proto mohou v konkrétním okamžiku lišit.

Metoda nejprve požádá o zobrazení oznámení a pak zapíše čas pro brzdu. Stav Syai pro text předává [`_syaiStavNehazi`](../reference/mobile/cgm-pruh-a-oznameni.md#symbol-814fc579b3142f47); chyba při jeho čtení dá `null` a text vznikne bez stavu Syai, kanál ani podmínky zobrazení se nemění. Skutečné doručení závisí na dalších notifikačních vrstvách a Androidu. Tento dokumentační běh žádné oznámení neposlal.

## Vstupní bod služby

U12 přidává anotaci vm:entry-point na třídu BackgroundCgmService; anotace jejího callbacku _onStart zůstává přítomná. Byly ověřeny obě položky přímo v syntaktickém stromu. Jde o zdrojovou opravu místa, na které poukazoval předchozí projektový záznam zkušebny.

Přítomnost anotace není sama důkaz spuštění mobilního izolátu, pravidelných cyklů ani doručeného alarmu. Převzatá zpráva U12 při kontrole stále uváděla nový emulátorový průchod jako čekající. Rozlišení systémově běžící služby a dokončeného cyklu popisuje [monitoring](stav-monitorovani-na-pozadi.md).

## Ověření

**61 kontrol** původních čistých pomocníků a formátovače oznámení ověřilo přesné hranice, výběr značek, textové větve a priority. Dalších **18 kontrol** vykonalo původní Dashboard metodu s řízenými závislostmi. Srovnání dříve popsaných definic našlo deset nezměněných tokenových podob a dvě změněné podoby pruhu; změny jsou přezkoumané.

Neproběhlo vykreslení Flutteru, změna oprávnění, skutečné čtení uživatelského úložiště, spuštění služby, alarmový výpočet ani telefonní průchod. Vlastník: mobilní zdroje a monitoring. Stav dokumentace: uvedené větve přezkoumány; [rozsah kontrol](../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty).
