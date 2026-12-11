# Pole, callbacky a neprovedené příklady navigace

[23 karet](navigace-zalozek-a-navrat.md) · [Technika](../../technika/zalozky-zpet-a-navrat-nahoru.md) · [Návod](../../uzivatel/zalozky-a-tlacitko-zpet.md)

13 sekundárních deklarací, 5 překryvných rolí a 4 delegace nejsou dalšími funkcemi. Hodnoty jsou deklarace a syntetické modely; skutečné formuláře nebo preference nebyly čteny.

## TabNavigace.prehledIndex

`static const int` · řádek 37 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Konstanta 0 určuje Přehled, používá ji resetovací rozhodnutí a registrace scrollu.

**Inicializace / vstup:** `0`. Typovaný zdrojový default nebo konstanta; absence pole není samostatný povolený stav.

**Čtení:** onTabTapped; registrace Přehledu. **Zápis:** deklarace.

**Jednotka:** Index záložky.

**Meze:** Vázaná na pořadí routeru, není libovolný veřejný identifikátor obrazovky.

**Čas a životnost:** Statický stav žije v isolátu; s instancí jednotlivé stránky se nečistí.

## TabNavigace.menuIndex

`static const int` · řádek 40 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Konstanta 3 určuje Menu, jehož klidná cílová větev se při přechodu resetuje.

**Inicializace / vstup:** `3`. Typovaný zdrojový default nebo konstanta; absence pole není samostatný povolený stav.

**Čtení:** onTabTapped; registrace Menu. **Zápis:** deklarace.

**Jednotka:** Index záložky.

**Meze:** Není dynamicky hledána podle názvu nebo lokalizace.

**Čas a životnost:** Statický stav žije v isolátu; s instancí jednotlivé stránky se nečistí.

## TabNavigace.pocetZalozek

`static const int` · řádek 43 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Konstanta 4 určuje délku seznamu scroll notifierů.

**Inicializace / vstup:** `4`. Typovaný zdrojový default nebo konstanta; absence pole není samostatný povolený stav.

**Čtení:** List.generate initializer. **Zápis:** deklarace.

**Jednotka:** Počet.

**Meze:** Změna počtu větví jinde se sama nepromítne do této konstanty.

**Čas a životnost:** Statický stav žije v isolátu; s instancí jednotlivé stránky se nečistí.

## TabNavigace._naZacatek

`static final List<ValueNotifier<int>>` · řádek 53 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Čtyři různé `ValueNotifier<int>` začínají hodnotou 0; index odpovídá pořadí spodních záložek.

**Inicializace / vstup:** `List.generate(4, (_) => ValueNotifier<int>(0))`. Nula je počáteční pořadový čítač signálu, nikoli poloha nebo čas.

**Čtení:** naZacatek; _poslatNaZacatek. **Zápis:** inicializace; _poslatNaZacatek value++ nebo externí držitel notifieru.

**Jednotka:** Bezrozměrné čítače, nikoli čas nebo scroll pixely.

**Meze:** Hodnota je signál, nikoli pixely. Veřejný getter vrací mutable reference a sám nevaliduje index.

**Čas a životnost:** Statický stav žije v isolátu; s instancí jednotlivé stránky se nečistí.

## TabNavigace._naposledyPlynule

`static bool` · řádek 66 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Počáteční false; _poslatNaZacatek jej přepíše před každou platnou notifikací.

**Inicializace / vstup:** `false`. Typovaný zdrojový default nebo konstanta; absence pole není samostatný povolený stav.

**Čtení:** naposledyPlynule getter. **Zápis:** _poslatNaZacatek před notify.

**Jednotka:** Bez fyzikální jednotky.

**Meze:** Jeden globální režim, nikoli čtyři nezávislé historie; reentrantní signál může hodnotu znovu změnit.

**Čas a životnost:** Statický stav žije v isolátu; s instancí jednotlivé stránky se nečistí.

## TabNavigace.zmenaZalozky

`static final ValueNotifier<int>` · řádek 78 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Samostatný `ValueNotifier<int>`(0) oznamuje změnu záložky; value++ není potvrzení navigace.

**Inicializace / vstup:** `ValueNotifier<int>(0)`. Nula je počáteční pořadový čítač signálu, nikoli poloha nebo čas.

**Čtení:** Deník a Dashboard posluchači. **Zápis:** oznamitZmenuZalozky; externí držitel.

**Jednotka:** Bezrozměrný čítač.

**Meze:** Veřejná mutable reference. Posluchači mohou mít vlastní asynchronní účinky, které se nečekají.

**Čas a životnost:** Statický stav žije v isolátu; s instancí jednotlivé stránky se nečistí.

## NavratNaZacatek.zalozka

`final int` · řádek 227 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Povinný final index sváže jednu instanci helperu s notifierem; Menu používá 3, Přehled 0.

**Inicializace / vstup:** povinný konstruktorový argument; bez defaultu. Povinný konstruktorový vstup nemá fallback.

**Čtení:** konstruktor/dispose. **Zápis:** konstruktor.

**Jednotka:** Index.

**Meze:** Neplatný index selže v getteru při konstrukci; pole samo nemá default.

**Čas a životnost:** Final konfigurace jedné instance; předává se při konstrukci a sama se později nepřepisuje.

## NavratNaZacatek.controller

`final ScrollController` · řádek 228 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Povinná final reference patří stránce; helper pouze používá aktuální positions.

**Inicializace / vstup:** povinný konstruktorový argument; bez defaultu. Povinný konstruktorový vstup nemá fallback.

**Čtení:** _naZacatek. **Zápis:** konstruktor.

**Jednotka:** Bez fyzikální jednotky.

**Meze:** Může být bez klientů nebo před rozměry obsahu. Helper jej při dispose nedisponuje.

**Čas a životnost:** Final konfigurace jedné instance; předává se při konstrukci a sama se později nepřepisuje.

## NavratNaZacatek.animovat

`final bool` · řádek 229 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Final bool s konstruktorovým defaultem false. Pro animaci musí současně platit globální naposledyPlynule.

**Inicializace / vstup:** `false`. Typovaný zdrojový default nebo konstanta; absence pole není samostatný povolený stav.

**Čtení:** _naZacatek. **Zápis:** konstruktor.

**Jednotka:** Bez fyzikální jednotky.

**Meze:** True samo nezaručí animaci; Menu současně používá false, Přehled true.

**Čas a životnost:** Final konfigurace jedné instance; předává se při konstrukci a sama se později nepřepisuje.

## NavratNaZacatek.trvani

`static const Duration` · řádek 232 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Statická konstanta Duration(milliseconds:300) se předává jen větvi animateTo.

**Inicializace / vstup:** `Duration(milliseconds: 300)`. Typovaný zdrojový default nebo konstanta; absence pole není samostatný povolený stav.

**Čtení:** _naZacatek animateTo. **Zápis:** deklarace.

**Jednotka:** Časový interval 300ms.

**Meze:** Požadovaná délka animace není skutečně naměřená doba nebo důkaz jejího dokončení.

**Čas a životnost:** Statický stav žije v isolátu; s instancí jednotlivé stránky se nečistí.

## TabBackHandler.tabIndex

`final int` · řádek 274 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Povinný final index staršího obalu; 0 znamená jeho historickou větev Přehledu, ostatní vedou na /dashboard.

**Inicializace / vstup:** povinný konstruktorový argument; bez defaultu. Povinný konstruktorový vstup nemá fallback.

**Čtení:** legacy State callback. **Zápis:** konstruktor.

**Jednotka:** Index.

**Meze:** Tento obal nemá nalezený současný constructor caller a index sám nevaliduje.

**Čas a životnost:** Final konfigurace jedné instance; předává se při konstrukci a sama se později nepřepisuje.

## TabBackHandler.child

`final Widget` · řádek 275 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Povinný final Widget předaný do PopScope staršího obalu.

**Inicializace / vstup:** povinný konstruktorový argument; bez defaultu. Povinný konstruktorový vstup nemá fallback.

**Čtení:** legacy build. **Zápis:** konstruktor.

**Jednotka:** Bez fyzikální jednotky.

**Meze:** Vytvoření konfigurace child nezakládá dnešní back registraci v routeru.

**Čas a životnost:** Final konfigurace jedné instance; předává se při konstrukci a sama se později nepřepisuje.

## _TabBackHandlerState._lastBackPress

`static DateTime?` · řádek 283 · SHA256 `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

**Význam:** Statické nullable DateTime začíná null; starší callback zapíše DateTime.now při první nebo opožděné dvojici.

**Inicializace / vstup:** `null`. Null znamená dosud chybějící razítko; nejde o čas epochy nebo nulu.

**Čtení:** legacy callback. **Zápis:** starší callback při první nebo opožděné dvojici stisků.

**Jednotka:** Časový okamžik.

**Meze:** Je oddělené od MainScaffold timestampu, nemá zde reset při zániku State ani při přechodu z jiné záložky. Změna hodin může dát záporný rozdíl.

**Čas a životnost:** Statický stav žije v isolátu; s instancí jednotlivé stránky se nečistí.

## Role TabNavigace.@callback:1

[SYMBOL-62a51eee95297a3a](navigace-zalozek-a-navrat.md#symbol-62a51eee95297a3a) · zdrojové řádky 56–56

**Spouštěč:** List.generate initializer.

**Zachycené hodnoty:** žádné vnější hodnoty.

**Účel:** Vytvoří samostatný čítač požadavků na návrat nahoru pro jednu pozici seznamu záložek.

**Vstupy:** Povinný int _ dodaný List.generate; hodnota se v těle nepoužije a nejsou zachyceny vnější hodnoty.

**Výstup:** Nový `ValueNotifier<int>` s výchozí value 0.

**Postup:** List.generate zavolá tělo pro každou ze čtyř pozic; každé volání vytvoří jinou instanci notifieru.

**Potenciální účinky při volání:** Alokace objektu v RAM; samotné vytvoření neoznámí navigační událost.

**Chyby a meze:** Nulová hodnota je počáteční čítač, nikoli scroll pozice nebo důkaz hotového vykreslení stránky.

**Skutečné volající a vazby:** Inicializace statického pole TabNavigace._naZacatek.

**Čas a souběh:** Synchronní generování všech položek při inicializaci pole, nikoli timer nebo postupné zpracování rámců.

## Role TabNavigace.horniRoute.@popUntil:1

[SYMBOL-f21137ef89184e7c](navigace-zalozek-a-navrat.md#symbol-f21137ef89184e7c) · zdrojové řádky 162–165

**Spouštěč:** Navigator.popUntil predicate.

**Zachycené hodnoty:** horni mutable local.

**Účel:** Uloží první horní route do výsledku vnějšího helperu a ukončí jeho průchod.

**Vstupy:** Povinná `Route<dynamic>` route a zachycená mutable lokální proměnná horni.

**Výstup:** Bool true při každém svém vyvolání.

**Postup:** Přiřadí horni=route, potom vrátí true.

**Potenciální účinky při volání:** Pouze přiřazení lokální proměnné; nevolá route.didPop ani navigační akci.

**Chyby a meze:** Při prázdné přítomné historii se vůbec nemusí vyvolat. Žádný obecný filtr podle jména, typu nebo formulářového stavu.

**Skutečné volající a vazby:** NavigatorState.popUntil uvnitř TabNavigace.horniRoute.

**Čas a souběh:** Synchronní predikát; po prvním vyvolání true smyčka SDK skončí bez popu.

## Role TabNavigace._maVyplnenePole.navstiv

[SYMBOL-d1d3a478b86a3230](navigace-zalozek-a-navrat.md#symbol-d1d3a478b86a3230) · zdrojové řádky 194–202

**Spouštěč:** Element visitor.

**Zachycené hodnoty:** nalezeno mutable local; navstiv recursive reference.

**Účel:** Zpracuje jeden element při hledání vyplněného textu.

**Vstupy:** Povinný Element e; zachycené nalezeno a rekurzivní reference navstiv.

**Výstup:** Void; případně změní lokální nalezeno na true.

**Postup:** Pokud je již nalezeno, vrátí se. U EditableText s controller.text.trim().isNotEmpty nastaví true a skončí, jinak zavolá e.visitChildren(navstiv).

**Potenciální účinky při volání:** Změna jen lokálního bool a čtení textu/UI stromu, bez navigace a persistence.

**Chyby a meze:** Neodliší změněný text od předvyplněného nebo readOnly a nezkoumá jiné typy rozpracovaných hodnot.

**Skutečné volající a vazby:** ctx.visitChildElements v rodiči a rekurzivní Element.visitChildren.

**Čas a souběh:** Synchronní rekurze bez vlastní fronty či timeru. Předčasný návrat po nalezení tlumí další práci, nikoli samotnou iteraci frameworku.

## Role NavratNaZacatek._naZacatek

[SYMBOL-ff1d79adee75d73d](navigace-zalozek-a-navrat.md#symbol-ff1d79adee75d73d) · zdrojové řádky 234–247

**Spouštěč:** ValueNotifier listener method tear-off.

**Zachycené hodnoty:** this/controller/animovat; static naposledyPlynule read.

**Účel:** Na požadavek přesune všechny právě připojené scroll pozice na jejich vlastní minimum.

**Vstupy:** Bez parametrů; pole controller/animovat, globální naposledyPlynule a konstanta trvani=300 ms.

**Výstup:** Void; Future z position.animateTo se nevrací ani neawaituje.

**Postup:** Bez clients se vrátí. Pro každou position načte minScrollExtent; je-li pixels již rovno minimu, přeskočí ji. Při animovat && naposledyPlynule zahájí animateTo(min,300 ms,easeOut), jinak provede jumpTo(min).

**Potenciální účinky při volání:** Posun scroll pozic a odpovídající frameworkové notifikace. Nová aktivita může přerušit dřívější animaci nebo uživatelský scroll.

**Chyby a meze:** hasClients nezaručuje hasContentDimensions; minScrollExtent může při příliš časném čtení selhat. Není vlastní catch; při notifier dispatch chybu listeneru hlásí ChangeNotifier. Minimum nemusí být číslo 0.

**Skutečné volající a vazby:** Synchronně volaný listener příslušného TabNavigace.naZacatek; současné registrace Menu/Přehled.

**Čas a souběh:** Iteruje synchronně a skáče okamžitě nebo zahájí animaci bez čekání. 300 ms je požadovaný parametr, nikoli měřená nebo zaručená doba dosažení cíle; další signály mohou animaci přerušit.

## Role _TabBackHandlerState.build.@onPopInvokedWithResult:1

[SYMBOL-d6ef70969e84afa6](navigace-zalozek-a-navrat.md#symbol-d6ef70969e84afa6) · zdrojové řádky 289–315

**Spouštěč:** Legacy PopScope callback.

**Zachycené hodnoty:** this/widget; BuildContext context; static _lastBackPress.

**Účel:** Popisuje zachovanou starší reakci na neprovedený pop: návrat z jiné záložky na Přehled nebo platformní žádost po krátké dvojici stisků.

**Vstupy:** Povinný bool didPop a ignorovaný dynamic výsledek _; zachycený BuildContext, widget a statické _lastBackPress.

**Výstup:** Void callback; případný `Future<void>` SystemNavigator.pop se nečeká.

**Postup:** Při didPop=true se vrátí. Při tabIndex!=0 oznámí změnu a context.go na /dashboard. Jinak porovná DateTime.now s minulým razítkem: rozdíl kratší než 2 s zahájí SystemNavigator.pop; ostatní případy uloží nynější čas a zobrazí Snackbar na 2 s.

**Potenciální účinky při volání:** Podle větve synchronní oznámení a navigace, zobrazení zprávy nebo platformní požadavek na odstranění Flutter instance.

**Chyby a meze:** Nevykonává sama potvrzení rozpracovaného formuláře. Razítko se při přechodu z jiné záložky nenuluje; i záporný rozdíl po změně hodin splní <2 s. Jde o podmíněný nepřipojený zdroj, nikoli dnešní OS incident nebo záruku ukončení.

**Skutečné volající a vazby:** onPopInvokedWithResult staršího PopScope; současný přímý constructor caller jeho obalu nebyl nalezen.

**Čas a souběh:** Synchronní rozhodnutí. Přesně 2 s už podmínku nesplní; 1.9 s či záporný rozdíl ano. Platformní Future není awaitován a neexistuje další lokální zámek.

## Předané metody

| Vlastník a rozsah | Slot → předaná funkce | Kontrakt a účinek |
|---|---|---|
| `NavratNaZacatek.new` 219–225 | `ValueNotifier.addListener` → `NavratNaZacatek._naZacatek` | `VoidCallback`. Registrace metody, bez okamžitého scrollu. |
| `NavratNaZacatek.dispose` 249–250 | `ValueNotifier.removeListener` → `NavratNaZacatek._naZacatek` | `VoidCallback`. Odebrání téhož posluchače, bez dispose controlleru nebo zrušení běžící animace. |
| `TabNavigace._maVyplnenePole` 192–206 | `BuildContext.visitChildElements` → `TabNavigace._maVyplnenePole.navstiv` | `void Function(Element)`. Synchronní návštěva potomků; samotný ctx.widget se nekontroluje. |
| `TabNavigace._maVyplnenePole.navstiv` 194–202 | `Element.visitChildren` → `TabNavigace._maVyplnenePole.navstiv` | `void Function(Element)`. Rekurzivní pokračování s jednou sdílenou lokální proměnnou nalezeno. |

<a id="neprovedene-scenare"></a>

## Neprovedené scénáře

Všech 38 scénářů je **NOT_EXECUTED** a ručně odvozených. Posledních šest popisuje pouze připnutý aktivní MainScaffold jako vnější kontext; nejsou to nové vlastní raw definice ani telefonní testy.

### CASE-TAB-BACK-01

**Vstup:** Přechod z Deníku na Menu, cílová Menu větev bez práce

**Očekávání podle kódu:** Oznámení změny předchází goBranch(3, initialLocation:true); potom se hned vyšle požadavek na okamžitý návrat nahoru. Dokončení layoutu se nečeká.

**Vazba:** `TabNavigace.onTabTapped`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-02

**Vstup:** Přechod na Přehled s cílovým formulářem doNotPop

**Očekávání podle kódu:** Heuristika cílové větve vrátí true; přepnutí obnoví její poslední místo bez resetu. Není to maybePop opouštěné větve.

**Vazba:** `TabNavigace.onTabTapped`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-03

**Vstup:** Přechod z Menu na Deník

**Očekávání podle kódu:** Deník se obnoví na posledním místě přes initialLocation:false; tato větev nepošle scroll signál.

**Vazba:** `TabNavigace.onTabTapped`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-04

**Vstup:** Přechod na Statistiky poprvé

**Očekávání podle kódu:** initialLocation:false dovolí knihovně použít výchozí lokaci při dosud nenavštívené větvi. Vlastní scroll signál se neposílá.

**Vazba:** `TabNavigace.onTabTapped`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-05

**Vstup:** Opětovný tap na kořen bez canPop

**Očekávání podle kódu:** goBranch s initialLocation:true doprovodí plynule=true; oznámení změny záložky se v tomto stejném indexu neposílá.

**Vazba:** `TabNavigace.onTabTapped`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-06

**Vstup:** Opětovný tap s doNotPop podstránkou

**Očekávání podle kódu:** Zahájí maybePop bez await. doNotPop může vést k callbacku s didPop=false a obslouženému požadavku bez odstranění route.

**Vazba:** `TabNavigace.onTabTapped`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-07

**Vstup:** Opětovný tap na imperativní MaterialPageRoute

**Očekávání podle kódu:** Protože settings není Page, heuristika vrátí true a tato větev neprovede reset.

**Vazba:** `TabNavigace.onTabTapped`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-08

**Vstup:** Stránka s předvyplněným readOnly textem

**Očekávání podle kódu:** Neprázdný text po trim může dát true i bez editace. readOnly není výjimkou z kontroly.

**Vazba:** `TabNavigace.vypadaRozpracovane`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-09

**Vstup:** Textové pole obsahuje pouze whitespace

**Očekávání podle kódu:** Text po trim je prázdný, a proto sám nesplní tuto podmínku vyplnění.

**Vazba:** `TabNavigace.vypadaRozpracovane`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-10

**Vstup:** Dirty checkbox bez textu a PopScope

**Očekávání podle kódu:** Změna checkboxu bez textového pole a bez doNotPop nemusí být poznána. Heuristika není všeobecná garance.

**Vazba:** `TabNavigace.vypadaRozpracovane`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-11

**Vstup:** Kořen větve s editorem

**Očekávání podle kódu:** canPop=false vrátí false ještě před kontrolou UI stromu; tento kořenový editor se takto neprohlíží.

**Vazba:** `TabNavigace.vypadaRozpracovane`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-12

**Vstup:** EditableText je samotný ctx.widget

**Očekávání podle kódu:** Helper kontroluje pouze potomky kontextu, nikoli samotný ctx.widget.

**Vazba:** `TabNavigace._maVyplnenePole`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-13

**Vstup:** První vyplněný EditableText v hloubce

**Očekávání podle kódu:** První vyplněný text nastaví nalezeno=true; případné další návštěvy visitoru se ihned vracejí.

**Vazba:** `TabNavigace._maVyplnenePole.navstiv`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-14

**Vstup:** horniRoute nad dvěma přítomnými routes

**Očekávání podle kódu:** Vždy pravdivý predikát zachytí horní přítomnou route a SDK v tomto dotazu neprovede pop.

**Vazba:** `TabNavigace.horniRoute`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-15

**Vstup:** horniRoute nad prázdnou přítomnou historií

**Očekávání podle kódu:** Predikát se nevyvolá a lokální horni zůstane null.

**Vazba:** `TabNavigace.horniRoute`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-16

**Vstup:** naZacatek index−1 nebo 4

**Očekávání podle kódu:** Přímé indexování notifierů může vyhodit RangeError; metoda nemá fallback.

**Vazba:** `TabNavigace.naZacatek`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-17

**Vstup:** _poslatNaZacatek index−1 nebo 4

**Očekávání podle kódu:** Guard neplatného indexu se vrátí před změnou plynulosti i čítače.

**Vazba:** `TabNavigace._poslatNaZacatek`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-18

**Vstup:** onTabTapped index−1 při neprázdných keys

**Očekávání podle kódu:** Podmínka index<length může být splněna i pro −1; záporné indexování keys potom může vyhodit před routerem.

**Vazba:** `TabNavigace.onTabTapped`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-19

**Vstup:** onTabTapped index 4 se čtyřmi větvemi

**Očekávání podle kódu:** Navigátor může být null, ale goBranch s indexem 4 nesplňuje rozsah čtyř větví; chybí zde úplný vstupní guard.

**Vazba:** `TabNavigace.onTabTapped`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-20

**Vstup:** Scroll helper bez clients

**Očekávání podle kódu:** Listener se vrátí bez akce a neplánuje automatické opakování po připojení controlleru.

**Vazba:** `NavratNaZacatek._naZacatek`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-21

**Vstup:** Scroll připojen před content dimensions

**Očekávání podle kódu:** hasClients neprokazuje content dimensions. Čtení minScrollExtent může selhat; při notifier dispatch chybu listeneru hlásí ChangeNotifier.

**Vazba:** `NavratNaZacatek._naZacatek`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-22

**Vstup:** Více pozic s jinými minimy

**Očekávání podle kódu:** Každá pozice se posune na vlastní minScrollExtent. Nemusí to být číslo 0 pro všechny.

**Vazba:** `NavratNaZacatek._naZacatek`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-23

**Vstup:** Menu animovat=false, signál plynule=true

**Očekávání podle kódu:** I při plynule=true se kvůli animovat=false použije jumpTo.

**Vazba:** `NavratNaZacatek._naZacatek`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-24

**Vstup:** Dashboard animovat=true, příchod z jiné záložky

**Očekávání podle kódu:** Při příchodu z jiné záložky se posílá plynule=false, takže i Přehled s animovat=true použije jumpTo.

**Vazba:** `NavratNaZacatek._naZacatek`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-25

**Vstup:** Dashboard animovat=true, opětovný tap na kořen

**Očekávání podle kódu:** Při obou true se zahájí animateTo na 300 ms/easeOut bez await; další uživatelská nebo programová aktivita jej může přerušit.

**Vazba:** `NavratNaZacatek._naZacatek`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-26

**Vstup:** Dispose helperu

**Očekávání podle kódu:** Listener se odebere. Controller se zde nedisponuje a už zahájená animace se automaticky neruší.

**Vazba:** `NavratNaZacatek.dispose`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-27

**Vstup:** Legacy didPop=true

**Očekávání podle kódu:** Starší callback po didPop=true hned skončí bez dalších účinků.

**Vazba:** `_TabBackHandlerState.build.@onPopInvokedWithResult:1`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-28

**Vstup:** Legacy tabIndex!=0

**Očekávání podle kódu:** Starší callback oznámí změnu a použije context.go na /dashboard; své statické razítko v této větvi nenuluje.

**Vazba:** `_TabBackHandlerState.build.@onPopInvokedWithResult:1`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-29

**Vstup:** Legacy první Přehled back

**Očekávání podle kódu:** Při původně null razítku zapíše DateTime.now a zobrazí zprávu na 2 s; SystemNavigator.pop tato větev nevolá.

**Vazba:** `_TabBackHandlerState.build.@onPopInvokedWithResult:1`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-30

**Vstup:** Legacy druhý back přesně po2s

**Očekávání podle kódu:** Rozdíl přesně 2 s nesplní <2 s; uloží se nové razítko a znovu zobrazí zpráva.

**Vazba:** `_TabBackHandlerState.build.@onPopInvokedWithResult:1`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-31

**Vstup:** Legacy druhý back po1.9s nebo záporný rozdíl

**Očekávání podle kódu:** Rozdíl 1.9 s i záporný rozdíl splní <2 s. Starší obal zahájí SystemNavigator.pop bez await; skutečné OS ukončení není doloženo.

**Vazba:** `_TabBackHandlerState.build.@onPopInvokedWithResult:1`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-32

**Vstup:** Současné zapojení aplikace

**Očekávání podle kódu:** Současný router/scaffold zapojuje BackButtonListener. TabBackHandler nemá nalezenou přímou konstrukci; jeho kontrakt není dnešní aktivní obsluha.

**Vazba:** `TabBackHandler`.

**Mez důkazu:** Podmíněný zdrojový scénář, nikoli doložená chyba konkrétní instalace nebo potvrzení fyzického výsledku. **NOT_EXECUTED**.

### CASE-TAB-BACK-33

**Vstup:** Aktivní MainScaffold: branch nebo root navigátor má canPop=true.

**Očekávání podle kódu:** _handleBack vrátí false a předá požadavek routeru. Samotný tento návrat negarantuje odstranění route, protože vlastní pop mechanismus může odchod odmítnout.

**Vazba:** `MainScaffold._handleBack (external context, not new own raw)`.

**Mez důkazu:** Kontext jiné vlastní oblasti; nepřičítá se k23 funkcím ani za skutečně provedený systémový průchod. **NOT_EXECUTED**.

### CASE-TAB-BACK-34

**Vstup:** Aktivní MainScaffold: kořen jiné záložky než Přehled, bez dalších popnutelných route.

**Očekávání podle kódu:** Oznámí změnu, goBranch(0) obnoví Přehled s jeho posledním místem a handler vrátí true. Nevolá resetovací onTabTapped a neposílá jeho scroll signál.

**Vazba:** `MainScaffold._handleBack (external context, not new own raw)`.

**Mez důkazu:** Kontext jiné vlastní oblasti; nepřičítá se k23 funkcím ani za skutečně provedený systémový průchod. **NOT_EXECUTED**.

### CASE-TAB-BACK-35

**Vstup:** Aktivní MainScaffold: kořen Přehledu a dosud null razítko.

**Očekávání podle kódu:** Zapíše DateTime.now, skryje předchozí Snackbar, zobrazí navBackAgainToExit na 2 s a vrátí true.

**Vazba:** `MainScaffold._handleBack (external context, not new own raw)`.

**Mez důkazu:** Kontext jiné vlastní oblasti; nepřičítá se k23 funkcím ani za skutečně provedený systémový průchod. **NOT_EXECUTED**.

### CASE-TAB-BACK-36

**Vstup:** Aktivní MainScaffold: kořen Přehledu, druhý stisk za 1.9 s.

**Očekávání podle kódu:** Vrátí false, takže pokračuje router/systém. Na rozdíl od dormant obalu přímo nevolá SystemNavigator.pop.

**Vazba:** `MainScaffold._handleBack (external context, not new own raw)`.

**Mez důkazu:** Kontext jiné vlastní oblasti; nepřičítá se k23 funkcím ani za skutečně provedený systémový průchod. **NOT_EXECUTED**.

### CASE-TAB-BACK-37

**Vstup:** Aktivní MainScaffold: kořen Přehledu, druhý stisk přesně po 2 s.

**Očekávání podle kódu:** Přísná nerovnost neplatí; uloží se nové razítko, znovu zobrazí zpráva a handler vrátí true.

**Vazba:** `MainScaffold._handleBack (external context, not new own raw)`.

**Mez důkazu:** Kontext jiné vlastní oblasti; nepřičítá se k23 funkcím ani za skutečně provedený systémový průchod. **NOT_EXECUTED**.

### CASE-TAB-BACK-38

**Vstup:** Aktivní MainScaffold: druhý stisk má po změně hodin záporný rozdíl.

**Očekávání podle kódu:** Také splní rozdíl <2 s a handler vrátí false. Jde o podmínku nástěnných hodin v kódu, nikoli pozorovaný incident.

**Vazba:** `MainScaffold._handleBack (external context, not new own raw)`.

**Mez důkazu:** Kontext jiné vlastní oblasti; nepřičítá se k23 funkcím ani za skutečně provedený systémový průchod. **NOT_EXECUTED**.
