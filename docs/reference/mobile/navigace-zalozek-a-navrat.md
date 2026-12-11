# Navigace záložek a návrat — všech 23 identit

[Reference](../README.md) · [Návod](../../uzivatel/zalozky-a-tlacitko-zpet.md) · [Technický tok](../../technika/zalozky-zpet-a-navrat-nahoru.md) · [Pole a scénáře](navigace-zalozek-pole-a-priklady.md)

Stránka od 13. 11. 2026 popisuje 24 identit (přibyla `TabNavigace.zpetNadKorenemZalozky`); nadpis si kvůli stabilní kotvě ponechává původní počet 23. Každá karta má osm konkrétních os, čistý prototyp a zachované raw ID. Stav všech karet je **NOT_EXECUTED**. Aktivní helper a nepřipojený historický obal jsou výslovně odlišené; deklarace není nová provedená operace.

<a id="symbol-44a61fafdcc0e2aa"></a>

## TabNavigace

`SYMBOL-44a61fafdcc0e2aa` · `class` · řádky 9–207

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
class TabNavigace
```

**Účel:** Společný jmenný prostor pro klepnutí na čtyři spodní záložky, oznámení změny a požadavek návratu jejich seznamu nahoru.

**Vstupy:** Statické indexy Přehledu 0 a Menu 3, počet čtyř záložek, čítače ValueNotifier a konkrétní shell/navigátory předané jednotlivým metodám.

**Výstup:** Typ TabNavigace; veřejné metody poskytují notifier nebo provedou jednotlivou navigační akci. Třídní deklarace sama nemá návratovou hodnotu operace.

**Postup:** Metody vybírají cílovou větev, posuzují její horní route a podle konkrétní situace obnoví poslední místo nebo výchozí lokaci. Návrat seznamu nahoru se posílá odděleným signálem. Statická zpetNadKorenemZalozky (RUN5-K9, 3. 11. 2026) je krok 1 systémového Zpět v MainScaffold._handleBack: když kořenový navigátor může popnout (list, dialog nebo stránka nad shellem), zavolá jeho maybePop a vrátí true; jinak vrátí false, když může popnout navigátor větve (detail pak popne go_router), a null, když nad kořenem záložky nic není.

**Potenciální účinky při volání:** Statická pole se inicializují při svém prvním použití a drží notifiery v RAM. Samotná deklarace neprovádí navigaci, ukládání ani síťový požadavek.

**Chyby a meze:** Heuristika není záruka zachování každého formuláře. Současné systémové Zpět obsluhuje MainScaffold, jeho krok 1 je zpetNadKorenemZalozky; starý TabBackHandler je odlišný, dnes přímo nekonstruovaný obal.

**Skutečné volající a vazby:** MainScaffold._onTabTapped a MainScaffold._handleBack (zpetNadKorenemZalozky); Menu a Přehled přes NavratNaZacatek; Deník a Přehled jako posluchači změny záložky.

**Čas a souběh:** Statický stav žije v isolátu. Oznámení listenerům je synchronní a může vyvolat reentrantní akci; navigace a následné rolování nejsou společná transakce.

**Příklady:** [CASE-TAB-BACK-01](navigace-zalozek-pole-a-priklady.md#case-tab-back-01). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-9cfa303ef56fc970"></a>

## TabNavigace._

`SYMBOL-9cfa303ef56fc970` · `constructor` · řádky 34–34

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
TabNavigace._();
```

**Účel:** Uzavře veřejnou konstrukci jmenného prostoru s pouze staticky používanými členy.

**Vstupy:** Žádné parametry; soukromý konstruktor dostupný jen téže Dart knihovně.

**Výstup:** Instance TabNavigace při případném vnitřním zavolání; není to factory ani veřejný singleton.

**Postup:** Prázdný konstruktor nepřidává vlastní inicializační tělo.

**Potenciální účinky při volání:** Žádná vlastní navigace, listener, persistence nebo síť.

**Chyby a meze:** Ve zjištěných současných callerech se používají statické členy, přímá konstrukce nebyla nalezena.

**Skutečné volající a vazby:** Žádný přímý současný caller nalezený ve vymezeném vyhledání mobile/lib.

**Čas a souběh:** Synchronní konstrukce bez await nebo časovače.

**Příklady:** [CASE-TAB-BACK-01](navigace-zalozek-pole-a-priklady.md#case-tab-back-01). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-62a51eee95297a3a"></a>

## TabNavigace.@callback:1

`SYMBOL-62a51eee95297a3a` · `callback` · řádky 56–56

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
(_)
```

**Účel:** Vytvoří samostatný čítač požadavků na návrat nahoru pro jednu pozici seznamu záložek.

**Vstupy:** Povinný int _ dodaný List.generate; hodnota se v těle nepoužije a nejsou zachyceny vnější hodnoty.

**Výstup:** Nový `ValueNotifier<int>` s výchozí value 0.

**Postup:** List.generate zavolá tělo pro každou ze čtyř pozic; každé volání vytvoří jinou instanci notifieru.

**Potenciální účinky při volání:** Alokace objektu v RAM; samotné vytvoření neoznámí navigační událost.

**Chyby a meze:** Nulová hodnota je počáteční čítač, nikoli scroll pozice nebo důkaz hotového vykreslení stránky.

**Skutečné volající a vazby:** Inicializace statického pole TabNavigace._naZacatek.

**Čas a souběh:** Synchronní generování všech položek při inicializaci pole, nikoli timer nebo postupné zpracování rámců.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `_`: `int` | povinný; bez defaultu; nullable=false | Index generované pozice, tělo jej nepoužije. Jednotka: index od 0; současné záložky 0–3. | `0` |

**Příklady:** [CASE-TAB-BACK-01](navigace-zalozek-pole-a-priklady.md#case-tab-back-01). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-2cac13d6969a5ba9"></a>

## TabNavigace.naZacatek

`SYMBOL-2cac13d6969a5ba9` · `method` · řádky 59–60

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
static ValueNotifier<int> naZacatek(int index);
```

**Účel:** Získá notifier požadavků na návrat nahoru jedné konkrétní záložky.

**Vstupy:** Povinný index int; interní seznam má čtyři položky v pořadí Přehled, Deník, Statistiky, Menu.

**Výstup:** Původní mutable reference `ValueNotifier<int>`, nikoli kopie ani read-only rozhraní.

**Postup:** Vrátí přímo _naZacatek[index].

**Potenciální účinky při volání:** Přímý lookup pouze čte. Příjemce reference může přidat/odebrat listener nebo měnit value, což už může oznámit událost.

**Chyby a meze:** Metoda sama nehlídá rozsah; záporný index nebo index alespoň 4 může vyhodit RangeError. Nemá zde fallback nebo catch.

**Skutečné volající a vazby:** NavratNaZacatek při registraci a dispose; další volající mohou využít veřejný notifier.

**Čas a souběh:** Synchronní návrat reference bez await; lifetime notifieru není svázaný s jednou instancí stránky.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `index`: `int` | povinný; bez defaultu; nullable=false | Přímý index 0–3, jiný může vyhodit. Jednotka: index od 0; současné záložky 0–3. | `3` |

**Příklady:** [CASE-TAB-BACK-16](navigace-zalozek-pole-a-priklady.md#case-tab-back-16). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-aac2540681399125"></a>

## TabNavigace.naposledyPlynule

`SYMBOL-aac2540681399125` · `getter` · řádky 62–65

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
static bool get naposledyPlynule;
```

**Účel:** Přečte režim doprovázející poslední platný požadavek na návrat nahoru.

**Vstupy:** Bez parametrů; čte statické bool _naposledyPlynule.

**Výstup:** Bool; počáteční hodnota pole je false.

**Postup:** Přímý getter bez přepočtu nebo čtení scroll controlleru.

**Potenciální účinky při volání:** Žádná vlastní mutace, notifikace nebo I/O.

**Chyby a meze:** Jedna hodnota je společná všem záložkám; není to historie každého indexu ani potvrzení, že právě probíhá animace.

**Skutečné volající a vazby:** NavratNaZacatek._naZacatek.

**Čas a souběh:** Synchronní čtení; _poslatNaZacatek nastaví tento režim před změnou čítače a synchronním oznámením listenerům.

**Příklady:** [CASE-TAB-BACK-01](navigace-zalozek-pole-a-priklady.md#case-tab-back-01). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-c995505f17ba0ba0"></a>

## TabNavigace._poslatNaZacatek

`SYMBOL-c995505f17ba0ba0` · `method` · řádky 68–72

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
static void _poslatNaZacatek(int index, {required bool plynule});
```

**Účel:** Předá platné záložce požadavek na posun jejího obsahu nahoru.

**Vstupy:** Povinný int index a povinný pojmenovaný bool plynule.

**Výstup:** Void; neplatný index je no-op bez změny režimu nebo čítače.

**Postup:** Nejprve ověří 0 <= index < počet notifierů, potom uloží globální režim plynule a zvýší value notifieru zvoleného indexu.

**Potenciální účinky při volání:** Synchronně vyvolá připojené listenery; jejich vlastní účinky mohou zahrnovat rolování nebo další akce. Metoda sama nemá persistentní zápis.

**Chyby a meze:** Nečeká na animaci ani příští frame a neověří, zda kořenová stránka už má scroll pozice a rozměry obsahu. Chyby listenerů řídí kontrakt ChangeNotifier.

**Skutečné volající a vazby:** Tři resetovací větve TabNavigace.onTabTapped.

**Čas a souběh:** Režim se nastaví před notifikací. Listenery běží synchronně, mohou se reentrantně ozvat další signály; jejich asynchronní pokračování se nečeká.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `index`: `int` | povinný; bez defaultu; nullable=false | Rozsah 0–3 se explicitně ověří. Jednotka: index od 0; současné záložky 0–3. | `3` |
| `plynule`: `bool` | povinný; bez defaultu; nullable=false | Globální režim doprovázející tento signál. Jednotka: bez fyzikální jednotky. | `true` |

**Příklady:** [CASE-TAB-BACK-17](navigace-zalozek-pole-a-priklady.md#case-tab-back-17). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-9937cf69eaec1ace"></a>

## TabNavigace.oznamitZmenuZalozky

`SYMBOL-9937cf69eaec1ace` · `method` · řádky 80–81

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
static void oznamitZmenuZalozky();
```

**Účel:** Upozorní pozorovatele, že navigace opouští nebo mění záložku.

**Vstupy:** Bez parametrů; statický `ValueNotifier<int>` zmenaZalozky.

**Výstup:** Void, nové číslo je jen čítač oznámení.

**Postup:** Zvýší zmenaZalozky.value o jedna.

**Potenciální účinky při volání:** Vyvolá přihlášené listenery. Přehled/Deník například schovají dočasně ukázané prostřiky a Deník může zahájit nové načtení dat; vlastní metoda preference neukládá.

**Chyby a meze:** Oznámení předchází následné navigaci, takže neprokazuje její úspěch. Případný nový datový dotaz patří konkrétnímu posluchači a má vlastní chyby.

**Skutečné volající a vazby:** onTabTapped při odlišném indexu; aktivní MainScaffold._handleBack při změně kořenové záložky; také callback staršího nepřipojeného obalu.

**Čas a souběh:** Synchronní dispatch před goBranch nebo go; asynchronní práce listenerů není awaitovaná tímto oznámením.

**Příklady:** [CASE-TAB-BACK-01](navigace-zalozek-pole-a-priklady.md#case-tab-back-01). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-1e601dbbcdf6ebc2"></a>

## TabNavigace.zpetNadKorenemZalozky

`SYMBOL-1e601dbbcdf6ebc2` · `method` · řádky 83–106

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
static Future<bool?> zpetNadKorenemZalozky({ required NavigatorState? rootNav, required NavigatorState? branchNav, });
```

**Účel:** Krok 1 systémového Zpět: nejdřív zavře cokoli nad shellem na kořenovém navigátoru (list, dialog, stránka), jinak řekne, zda detail ve větvi popne go_router.

**Vstupy:** Povinné pojmenované rootNav a branchNav typu `NavigatorState?`; null znamená, že navigátor není k dispozici.

**Výstup:** `Future<bool?>`: true = zpracováno (kořenový navigátor dostal maybePop), false = detail ve větvi nechá popnout go_router, null = nad kořenem záložky nic není a pokračuje logika záložek.

**Postup:** Když rootNav není null a canPop() vrátí true, počká na rootNav.maybePop() a vrátí true. Jinak vrátí false, když branchNav?.canPop() vrátí true. Jinak vrátí null.

**Potenciální účinky při volání:** Jen v první větvi: maybePop zavře horní route kořenového navigátoru, pokud ji stránka s PopScope neodmítne. Ostatní větve nic nemění.

**Chyby a meze:** Vrací true, i když maybePop zavření odmítne; výsledek maybePop nečte. Výjimky navigátoru nezachytává. Pořadí řeší jen kořen a jednu větev, ne vnořené navigátory.

**Skutečné volající a vazby:** [MainScaffold._handleBack](hlavni-ramec.md#symbol-f341733d8ad7e1f8) jako krok 1; projektový test [`zpet_nad_kartou_davky_2026_11_03_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-e948dd68d81139ba) volá tutéž funkci (test se v této práci nespouštěl).

**Čas a souběh:** Asynchronní jen kvůli await maybePop. Volající po návratu kontroluje mounted; souběžné stisky Zpět nejsou sloučené.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `rootNav`: `NavigatorState?` | povinný; bez defaultu; nullable=true | Kořenový navigátor aplikace; v MainScaffold `Navigator.maybeOf(context, rootNavigator: true)`. Jednotka: bez fyzikální jednotky. | `null` |
| `branchNav`: `NavigatorState?` | povinný; bez defaultu; nullable=true | Navigátor aktuální větve; v MainScaffold `AppRouter.branchNavigatorKeys[shell.currentIndex].currentState`. Jednotka: bez fyzikální jednotky. | `null` |

**Příklady:** Vlastní scénář na stránce [Pole a scénáře](navigace-zalozek-pole-a-priklady.md) nemá; projektový test je jen citován, nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; tělo 83–106 přečteno celé ve zdroji s tímto SHA, statická kontrola bez spuštění aplikace a testů. Doklad je v interní evidenci dokumentace.

<a id="symbol-440bd78ea22b3ff6"></a>

## TabNavigace.onTabTapped

`SYMBOL-440bd78ea22b3ff6` · `method` · řádky 108–154

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
static void onTabTapped({ required StatefulNavigationShell shell, required int index, required List<GlobalKey<NavigatorState>> branchNavigatorKeys, });
```

**Účel:** Rozhodne, kam vede klepnutí na spodní záložku a zda navazující seznam dostane požadavek na návrat nahoru.

**Vstupy:** Povinné pojmenované shell:StatefulNavigationShell, index:int a branchNavigatorKeys:`List<GlobalKey<NavigatorState>>` v pořadí větví. Posuzuje se navigátor CÍLOVÉHO indexu.

**Výstup:** Void; konkrétní větev může zahájit `Future<bool>` maybePop bez čekání na jeho výsledek.

**Postup:** Při jiném indexu oznámí změnu a přepne větev. Menu/Přehled bez známek rozpracování obnoví na initialLocation=true a pošle okamžitý návrat nahoru; ostatní případy obnovují poslední místo. Při stejném indexu root nebo chybějící navigátor vede k resetu a plynulému signálu; horní doNotPop vede k maybePop; jinak heuristicky rozpracovaný detail ponechá, ostatní detail resetuje a pošle okamžitý signál.

**Potenciální účinky při volání:** Přepínání/reset routeru, notifikace pozorovatelům, možné zavolání formulářových pop callbacků a scroll posluchačů. Metoda sama formulář neukládá.

**Chyby a meze:** Nenabízí úplný guard indexů: záporný index může indexovat keys záporně; index mimo shell může selhat v routeru. Heuristika se týká resetované cílové větve, ne porovnání změn odcházejícího formuláře. Bez vlastního catch nebo rollbacku.

**Skutečné volající a vazby:** MainScaffold._onTabTapped, předaný do V3NavBar.onTap.

**Čas a souběh:** Synchronní rozhodnutí a void goBranch. Oznámení změny jde před navigací, scroll signál hned po ní bez čekání na layout; maybePop a případná animace se nečekají.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `shell`: `StatefulNavigationShell` | povinný; bez defaultu; nullable=false | Aktuální shell se čtyřmi branch navigátory. Jednotka: bez fyzikální jednotky. | `"syntetický shell se čtyřmi větvemi"` |
| `index`: `int` | povinný; bez defaultu; nullable=false | Cílová záložka, ne index opouštěné větve. Jednotka: index od 0; současné záložky 0–3. | `3` |
| `branchNavigatorKeys`: `List<GlobalKey<NavigatorState>>` | povinný; bez defaultu; nullable=false | Ve stejném pořadí jako shell branch; currentState může být null. Jednotka: bez fyzikální jednotky. | `"čtyři syntetické GlobalKey<NavigatorState> ve stejném pořadí"` |

**Příklady:** [CASE-TAB-BACK-01](navigace-zalozek-pole-a-priklady.md#case-tab-back-01), [CASE-TAB-BACK-02](navigace-zalozek-pole-a-priklady.md#case-tab-back-02), [CASE-TAB-BACK-03](navigace-zalozek-pole-a-priklady.md#case-tab-back-03), [CASE-TAB-BACK-04](navigace-zalozek-pole-a-priklady.md#case-tab-back-04), [CASE-TAB-BACK-05](navigace-zalozek-pole-a-priklady.md#case-tab-back-05), [CASE-TAB-BACK-06](navigace-zalozek-pole-a-priklady.md#case-tab-back-06), [CASE-TAB-BACK-07](navigace-zalozek-pole-a-priklady.md#case-tab-back-07), [CASE-TAB-BACK-18](navigace-zalozek-pole-a-priklady.md#case-tab-back-18), [CASE-TAB-BACK-19](navigace-zalozek-pole-a-priklady.md#case-tab-back-19). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-f73277fbb45aec17"></a>

## TabNavigace.horniRoute

`SYMBOL-f73277fbb45aec17` · `method` · řádky 156–167

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
static Route<dynamic>? horniRoute(NavigatorState nav);
```

**Účel:** Získá horní přítomnou route navigátoru, aniž tento konkrétní dotaz požaduje její odstranění.

**Vstupy:** Povinný NavigatorState nav s aktuální historií.

**Výstup:** `Route<dynamic>`?; null, jestliže SDK predikát nevyvolá nad žádnou přítomnou route.

**Postup:** Lokální horni začne jako null. popUntil dostane predikát, který uloží první předanou route a ihned vrátí true; helper poté vrátí uloženou referenci.

**Potenciální účinky při volání:** Změna pouze lokálního výsledku. Podle připnutého SDK popUntil při true ihned končí, takže tento vždy pravdivý predikát nic nepopne.

**Chyby a meze:** Tato vlastnost platí pro zdejší predikát, nikoli pro libovolné použití popUntil. Prázdná přítomná historie může vrátit null.

**Skutečné volající a vazby:** onTabTapped a vypadaRozpracovane.

**Čas a souběh:** Synchronní dotaz a predikát v jednom volání; žádný Future, frame nebo čekání na dokončení přechodu.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `nav`: `NavigatorState` | povinný; bez defaultu; nullable=false | Navigátor s historií pro horní přítomnou route. Jednotka: bez fyzikální jednotky. | `"syntetický NavigatorState s detailní route"` |

**Příklady:** [CASE-TAB-BACK-14](navigace-zalozek-pole-a-priklady.md#case-tab-back-14), [CASE-TAB-BACK-15](navigace-zalozek-pole-a-priklady.md#case-tab-back-15). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-f21137ef89184e7c"></a>

## TabNavigace.horniRoute.@popUntil:1

`SYMBOL-f21137ef89184e7c` · `callback` · řádky 162–165

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
(route)
```

**Účel:** Uloží první horní route do výsledku vnějšího helperu a ukončí jeho průchod.

**Vstupy:** Povinná `Route<dynamic>` route a zachycená mutable lokální proměnná horni.

**Výstup:** Bool true při každém svém vyvolání.

**Postup:** Přiřadí horni=route, potom vrátí true.

**Potenciální účinky při volání:** Pouze přiřazení lokální proměnné; nevolá route.didPop ani navigační akci.

**Chyby a meze:** Při prázdné přítomné historii se vůbec nemusí vyvolat. Žádný obecný filtr podle jména, typu nebo formulářového stavu.

**Skutečné volající a vazby:** NavigatorState.popUntil uvnitř TabNavigace.horniRoute.

**Čas a souběh:** Synchronní predikát; po prvním vyvolání true smyčka SDK skončí bez popu.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `route`: `Route<dynamic>` | povinný; bez defaultu; nullable=false | První přítomná kandidátní route popUntil. Jednotka: bez fyzikální jednotky. | `"syntetická horní Route<dynamic>"` |

**Příklady:** [CASE-TAB-BACK-01](navigace-zalozek-pole-a-priklady.md#case-tab-back-01). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-71b0478e3dfbc938"></a>

## TabNavigace.vypadaRozpracovane

`SYMBOL-71b0478e3dfbc938` · `method` · řádky 169–190

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
static bool vypadaRozpracovane(NavigatorState? nav);
```

**Účel:** Odhadne, zda horní podstránka cílové větve vyžaduje opatrnost před resetem.

**Vstupy:** Povinný argument NavigatorState? nav; null je přípustný.

**Výstup:** Bool, nikoli seznam změněných polí nebo potvrzení uloženého formuláře.

**Postup:** Null nebo canPop=false vrátí false. Poté načte horní route; null vrátí false, popDisposition.doNotPop true, settings které není Page true. U ModalRoute s dostupným subtreeContext hledá vyplněného textového potomka, jinak vrátí false.

**Potenciální účinky při volání:** Čte historii route a UI strom. Sama neukládá, nenaviguje a nepotvrzuje dialog.

**Chyby a meze:** Kořen se kvůli canPop guardu neprohlíží. canPop nevyjadřuje PopScope veto. Předvyplněný či readOnly text může dát true, jiné změny bez textu mohou uniknout; nejde o dirty diff ani všeobecnou ochranu.

**Skutečné volající a vazby:** onTabTapped pro větev odpovídající cílovému indexu.

**Čas a souběh:** Synchronní momentální pohled na strom a route; není to zámek změn formuláře ani atomická validace před každým možným odchodem.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `nav`: `NavigatorState?` | povinný; bez defaultu; nullable=true | Null nebo navigátor bez možnosti popu vede na false. Jednotka: bez fyzikální jednotky. | `"syntetický NavigatorState s detailní route"` |

**Příklady:** [CASE-TAB-BACK-08](navigace-zalozek-pole-a-priklady.md#case-tab-back-08), [CASE-TAB-BACK-09](navigace-zalozek-pole-a-priklady.md#case-tab-back-09), [CASE-TAB-BACK-10](navigace-zalozek-pole-a-priklady.md#case-tab-back-10), [CASE-TAB-BACK-11](navigace-zalozek-pole-a-priklady.md#case-tab-back-11). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-53cef11bcefeb2d1"></a>

## TabNavigace._maVyplnenePole

`SYMBOL-53cef11bcefeb2d1` · `method` · řádky 192–206

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
static bool _maVyplnenePole(BuildContext ctx);
```

**Účel:** Zjistí, zda mezi potomky kontextu existuje alespoň jeden EditableText s neprázdným textem po trim.

**Vstupy:** Povinný BuildContext ctx; čtou se pouze jeho potomci a jejich textové controllery.

**Výstup:** Bool nalezeno, původně false.

**Postup:** Vytvoří lokální visitor navstiv a zavolá ctx.visitChildElements(navstiv). Visitor rekurzivně zkoumá widgety; po první vyplněné textové komponentě další návštěvy hned ukončí.

**Potenciální účinky při volání:** Jen čtení controller.text a struktury. Text se tímto helperem neukládá, neloguje ani neposílá.

**Chyby a meze:** Samotný ctx.widget se netestuje. Whitespace po trim nedává vyplnění; předvyplnění/readOnly se od skutečné editace nerozlišuje. Nevhodnou fázi navštívení stromu omezuje framework.

**Skutečné volající a vazby:** vypadaRozpracovane pro subtreeContext ModalRoute.

**Čas a souběh:** Synchronní průchod potomků bez await; po nalezení mohou frameworkové iterace ještě předat další element, jeho visitor se však ihned vrátí.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `ctx`: `BuildContext` | povinný; bez defaultu; nullable=false | Procházejí se jeho potomci, nikoli samotný ctx.widget. Jednotka: bez fyzikální jednotky. | `"syntetický subtreeContext"` |

**Příklady:** [CASE-TAB-BACK-12](navigace-zalozek-pole-a-priklady.md#case-tab-back-12). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-d1d3a478b86a3230"></a>

## TabNavigace._maVyplnenePole.navstiv

`SYMBOL-d1d3a478b86a3230` · `function` · řádky 194–202

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
void navstiv(Element e);
```

**Účel:** Zpracuje jeden element při hledání vyplněného textu.

**Vstupy:** Povinný Element e; zachycené nalezeno a rekurzivní reference navstiv.

**Výstup:** Void; případně změní lokální nalezeno na true.

**Postup:** Pokud je již nalezeno, vrátí se. U EditableText s controller.text.trim().isNotEmpty nastaví true a skončí, jinak zavolá e.visitChildren(navstiv).

**Potenciální účinky při volání:** Změna jen lokálního bool a čtení textu/UI stromu, bez navigace a persistence.

**Chyby a meze:** Neodliší změněný text od předvyplněného nebo readOnly a nezkoumá jiné typy rozpracovaných hodnot.

**Skutečné volající a vazby:** ctx.visitChildElements v rodiči a rekurzivní Element.visitChildren.

**Čas a souběh:** Synchronní rekurze bez vlastní fronty či timeru. Předčasný návrat po nalezení tlumí další práci, nikoli samotnou iteraci frameworku.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `e`: `Element` | povinný; bez defaultu; nullable=false | Aktuální navštívený element a jeho widget. Jednotka: bez fyzikální jednotky. | `"syntetický Element"` |

**Příklady:** [CASE-TAB-BACK-13](navigace-zalozek-pole-a-priklady.md#case-tab-back-13). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-fbecb0248a5b2e71"></a>

## NavratNaZacatek

`SYMBOL-fbecb0248a5b2e71` · `class` · řádky 209–251

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
class NavratNaZacatek
```

**Účel:** Připojí scroll controller kořenové stránky ke společnému signálu návratu nahoru.

**Vstupy:** Konfigurace zalozka, controller a animovat; příslušný statický notifier.

**Výstup:** Životní objekt NavratNaZacatek, nikoli Widget nebo vlastník ScrollControlleru.

**Postup:** Konstruktor přihlásí metodu listeneru; listener posouvá dostupné pozice, dispose přihlášení odebere.

**Potenciální účinky při volání:** Registrace/odebrání listeneru a při pozdější notifikaci scroll. Deklarace typu sama nic neposílá.

**Chyby a meze:** Nezaručuje hotový layout, připojení controlleru nebo dokončení animace. Controller zůstává odpovědností stránky.

**Skutečné volající a vazby:** MenuPage a DashboardPage ve svém State lifecycle.

**Čas a souběh:** Objekt se drží po život State; přečtené callery jej dispose-ují před dispose vlastního controlleru. Nezastavuje tím již zahájenou animaci.

**Příklady:** [CASE-TAB-BACK-01](navigace-zalozek-pole-a-priklady.md#case-tab-back-01). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-d37e81c9bd723556"></a>

## NavratNaZacatek.new

`SYMBOL-d37e81c9bd723556` · `constructor` · řádky 219–225

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
NavratNaZacatek({ required this.zalozka, required this.controller, this.animovat = false, });
```

**Účel:** Přihlásí jednu instanci scroll posluchače k dané záložce.

**Vstupy:** Povinné pojmenované int zalozka a ScrollController controller; nepovinný bool animovat s defaultem false.

**Výstup:** Instance se třemi final poli a zaregistrovanou metodou _naZacatek.

**Postup:** Převezme konfiguraci a zavolá TabNavigace.naZacatek(zalozka).addListener(_naZacatek).

**Potenciální účinky při volání:** Synchronní registrace listeneru; při konstrukci neprovede scroll ani nespustí časovač.

**Chyby a meze:** Neplatný index může vyhodit ještě před registrací. Dodaný controller není převzat do vlastnictví a později jej musí uklidit stránka.

**Skutečné volající a vazby:** Menu initState: index 3, animovat=false; Přehled initState: index 0, animovat=true.

**Čas a souběh:** Synchronní konstrukce před prvním pozdějším signálem; nečeká na připojení klienta, frame ani rozměry obsahu.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `zalozka`: `int` | povinný; bez defaultu; nullable=false | Index notifieru 0–3. Jednotka: index od 0; současné záložky 0–3. | `0` |
| `controller`: `ScrollController` | povinný; bez defaultu; nullable=false | Vlastní jej stránka; helper ho nedisponuje. Jednotka: bez fyzikální jednotky. | `"syntetický ScrollController vlastněný stránkou"` |
| `animovat`: `bool` | nepovinný; default false; nullable=false | Dovolí animaci jen spolu s naposledyPlynule. Jednotka: bez fyzikální jednotky. | `false` |

**Příklady:** [CASE-TAB-BACK-01](navigace-zalozek-pole-a-priklady.md#case-tab-back-01). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-ff1d79adee75d73d"></a>

## NavratNaZacatek._naZacatek

`SYMBOL-ff1d79adee75d73d` · `method` · řádky 234–247

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
void _naZacatek();
```

**Účel:** Na požadavek přesune všechny právě připojené scroll pozice na jejich vlastní minimum.

**Vstupy:** Bez parametrů; pole controller/animovat, globální naposledyPlynule a konstanta trvani=300 ms.

**Výstup:** Void; Future z position.animateTo se nevrací ani neawaituje.

**Postup:** Bez clients se vrátí. Pro každou position načte minScrollExtent; je-li pixels již rovno minimu, přeskočí ji. Při animovat && naposledyPlynule zahájí animateTo(min,300 ms,easeOut), jinak provede jumpTo(min).

**Potenciální účinky při volání:** Posun scroll pozic a odpovídající frameworkové notifikace. Nová aktivita může přerušit dřívější animaci nebo uživatelský scroll.

**Chyby a meze:** hasClients nezaručuje hasContentDimensions; minScrollExtent může při příliš časném čtení selhat. Není vlastní catch; při notifier dispatch chybu listeneru hlásí ChangeNotifier. Minimum nemusí být číslo 0.

**Skutečné volající a vazby:** Synchronně volaný listener příslušného TabNavigace.naZacatek; současné registrace Menu/Přehled.

**Čas a souběh:** Iteruje synchronně a skáče okamžitě nebo zahájí animaci bez čekání. 300 ms je požadovaný parametr, nikoli měřená nebo zaručená doba dosažení cíle; další signály mohou animaci přerušit.

**Příklady:** [CASE-TAB-BACK-20](navigace-zalozek-pole-a-priklady.md#case-tab-back-20), [CASE-TAB-BACK-21](navigace-zalozek-pole-a-priklady.md#case-tab-back-21), [CASE-TAB-BACK-22](navigace-zalozek-pole-a-priklady.md#case-tab-back-22), [CASE-TAB-BACK-23](navigace-zalozek-pole-a-priklady.md#case-tab-back-23), [CASE-TAB-BACK-24](navigace-zalozek-pole-a-priklady.md#case-tab-back-24), [CASE-TAB-BACK-25](navigace-zalozek-pole-a-priklady.md#case-tab-back-25). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-8357d3690c33208c"></a>

## NavratNaZacatek.dispose

`SYMBOL-8357d3690c33208c` · `method` · řádky 249–250

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
void dispose();
```

**Účel:** Odhlásí tuto instanci posluchače při ukončení stránky.

**Vstupy:** Bez parametrů; uložený index zalozka a tear-off _naZacatek.

**Výstup:** Void.

**Postup:** Na notifieru TabNavigace.naZacatek(zalozka) zavolá removeListener(_naZacatek).

**Potenciální účinky při volání:** Odebrání listeneru; nezruší notifier, nevymaže globální čítač a nedisponuje controller.

**Chyby a meze:** Nečeká na již zahájenou animaci ani ji sama nezruší. Nevrací předchozí scroll pozici.

**Skutečné volající a vazby:** MenuPage.dispose a DashboardPage.dispose před jejich _scroll.dispose.

**Čas a souběh:** Synchronní lifecycle krok; po odebrání další běžný signál tuto instanci neposlouchá.

**Příklady:** [CASE-TAB-BACK-26](navigace-zalozek-pole-a-priklady.md#case-tab-back-26). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-d581c937910eed74"></a>

## TabBackHandler

`SYMBOL-d581c937910eed74` · `class` · řádky 253–279

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
class TabBackHandler extends StatefulWidget
```

**Účel:** Zachovaný starší PopScope obal pro jednotlivou záložku; v dnešním routeru nebyla nalezena jeho přímá konstrukce.

**Vstupy:** Konfigurace tabIndex, child a případně zděděný key.

**Výstup:** Typ StatefulWidget; samotná deklarace není obsluha dnešního systémového Zpět.

**Postup:** createState vytváří _TabBackHandlerState; hypotetické chování je v jeho build a callbacku.

**Potenciální účinky při volání:** Pouhá deklarace ani konstrukce nepřepne záložku a nepošle platformní pop.

**Chyby a meze:** Aktivní systémovou obsluhu má MainScaffold s BackButtonListener. Starý komentář o obalování rout není důkaz dnešního zapojení.

**Skutečné volající a vazby:** Ve vymezeném prohledání současného mobile/lib nebyl nalezen přímý constructor caller.

**Čas a souběh:** Framework lifecycle nastane pouze při skutečném vložení widgetu do stromu; jeho existence v souboru neprokazuje dnešní OS chování.

**Příklady:** [CASE-TAB-BACK-32](navigace-zalozek-pole-a-priklady.md#case-tab-back-32). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-83320d11f7799c8c"></a>

## TabBackHandler.new

`SYMBOL-83320d11f7799c8c` · `constructor` · řádky 267–271

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
const TabBackHandler({ super.key, required this.tabIndex, required this.child, });
```

**Účel:** Připraví konfiguraci staršího obalu s indexem záložky a dítětem.

**Vstupy:** Nepovinný Key? key přes super.key; povinné pojmenované int tabIndex a Widget child.

**Výstup:** Const-capable instance TabBackHandler, ne potvrzení nové alokace při každém const použití.

**Postup:** Předá klíč rodiči a uloží field formals tabIndex a child.

**Potenciální účinky při volání:** Pouze konstrukce konfigurace; nevolá callback, navigaci nebo SystemNavigator.

**Chyby a meze:** Nevaliduje věcný rozsah indexu a nemění absenci současného přímého callera.

**Skutečné volající a vazby:** Konkrétní přímý caller v současném mobile/lib nenalezen.

**Čas a souběh:** Synchronní konstrukce bez await; State lifecycle nevytváří samotná izolovaná konstrukce objektu.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `key`: `Key?` | nepovinný; default null; nullable=true | Zděděný widget key. Jednotka: bez fyzikální jednotky. | `null` |
| `tabIndex`: `int` | povinný; bez defaultu; nullable=false | Ve starším obalu znamená 0 Přehled; ostatní indexy přechod na /dashboard. Jednotka: index od 0; současné záložky 0–3. | `0` |
| `child`: `Widget` | povinný; bez defaultu; nullable=false | Vykreslované dítě staršího obalu. Jednotka: bez fyzikální jednotky. | `"syntetický Widget"` |

**Příklady:** [CASE-TAB-BACK-32](navigace-zalozek-pole-a-priklady.md#case-tab-back-32). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-5216f63cccbd2b22"></a>

## TabBackHandler.createState

`SYMBOL-5216f63cccbd2b22` · `method` · řádky 277–278

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
State<TabBackHandler> createState();
```

**Účel:** Vytvoří State staršího obalu pro případ jeho vložení.

**Vstupy:** Bez parametrů; frameworková vazba na widget TabBackHandler.

**Výstup:** Nový _TabBackHandlerState jako `State<TabBackHandler>`.

**Postup:** Vrátí jednoduchý výraz konstrukce State.

**Potenciální účinky při volání:** Lokální alokace State, žádná navigace nebo I/O.

**Chyby a meze:** Neprokazuje registraci starého widgetu v současném routeru ani provedený back event.

**Skutečné volající a vazby:** Flutter lifecycle, pouze pokud by byl TabBackHandler vložen do stromu.

**Čas a souběh:** Synchronní factory před případným build; nevytváří timer ani vlastní sledování času.

**Příklady:** [CASE-TAB-BACK-32](navigace-zalozek-pole-a-priklady.md#case-tab-back-32). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-419976b8d5c3d9bf"></a>

## _TabBackHandlerState

`SYMBOL-419976b8d5c3d9bf` · `class` · řádky 281–319

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
class _TabBackHandlerState extends State<TabBackHandler>
```

**Účel:** Drží render a společné starší razítko pro dvojí stisk Zpět na Přehledu.

**Vstupy:** Statické DateTime? _lastBackPress, konfigurace widget.tabIndex a child.

**Výstup:** Typ `State<TabBackHandler>`; třída sama nevrací výsledek navigace.

**Postup:** build vytvoří PopScope a jeho callback. Není vlastní dispose override ani reset statického timestampu.

**Potenciální účinky při volání:** Deklarace nic nepřepíná; až případný callback může zobrazit zprávu, navigovat nebo požádat platformu o pop.

**Chyby a meze:** Razítko je jiné než současné _MainScaffoldState._lastBackPress. Nesmí se sloučit do jedné historie nebo vydávat za dnešní aktivní mechanismus.

**Skutečné volající a vazby:** Framework přes TabBackHandler.createState při případném vložení staršího obalu.

**Čas a souběh:** Statické razítko je sdílené instancemi tohoto typu v isolátu a přežije odstranění jednotlivé instance; používá nástěnné DateTime.now, nikoli monotónní stopky.

**Příklady:** [CASE-TAB-BACK-32](navigace-zalozek-pole-a-priklady.md#case-tab-back-32). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-e25dbee4a0a25889"></a>

## _TabBackHandlerState.build

`SYMBOL-e25dbee4a0a25889` · `method` · řádky 285–318

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
Widget build(BuildContext context);
```

**Účel:** Připraví PopScope staršího obalu a jeho reakci na pop.

**Vstupy:** Povinný BuildContext context; widget.tabIndex/child a statické razítko.

**Výstup:** PopScope s canPop=false a child=widget.child.

**Postup:** Vytvoří callback onPopInvokedWithResult a předá jej PopScope vedle child.

**Potenciální účinky při volání:** Při připojení se frameworkem registruje pop entry. Samotný build nevolá SystemNavigator ani nenaviguje.

**Chyby a meze:** Dnešní router tento obal přímo nekonstruuje. Build není samotná událost Zpět; canPop=false nevykonává potvrzovací dialog automaticky.

**Skutečné volající a vazby:** Framework build tohoto State pouze při jeho vložení.

**Čas a souběh:** Synchronní opakovatelný render; případný pop callback se vyvolá později podle route/frameworku.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `context`: `BuildContext` | povinný; bez defaultu; nullable=false | Zachycený context pro router,lokalizaci a snackbar. Jednotka: bez fyzikální jednotky. | `"syntetický kontext staršího obalu"` |

**Příklady:** [CASE-TAB-BACK-32](navigace-zalozek-pole-a-priklady.md#case-tab-back-32). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.

<a id="symbol-d6ef70969e84afa6"></a>

## _TabBackHandlerState.build.@onPopInvokedWithResult:1

`SYMBOL-d6ef70969e84afa6` · `callback` · řádky 289–315

Zdroj: `mobile/lib/presentation/widgets/tab_back_handler.dart`  
SHA256: `aab991eb3fa81549e71872ae9081d1b5c27e169865e2c9524dce152df06f8d97`

```dart
(didPop, _)
```

**Účel:** Popisuje zachovanou starší reakci na neprovedený pop: návrat z jiné záložky na Přehled nebo platformní žádost po krátké dvojici stisků.

**Vstupy:** Povinný bool didPop a ignorovaný dynamic výsledek _; zachycený BuildContext, widget a statické _lastBackPress.

**Výstup:** Void callback; případný `Future<void>` SystemNavigator.pop se nečeká.

**Postup:** Při didPop=true se vrátí. Při tabIndex!=0 oznámí změnu a context.go na /dashboard. Jinak porovná DateTime.now s minulým razítkem: rozdíl kratší než 2 s zahájí SystemNavigator.pop; ostatní případy uloží nynější čas a zobrazí Snackbar na 2 s.

**Potenciální účinky při volání:** Podle větve synchronní oznámení a navigace, zobrazení zprávy nebo platformní požadavek na odstranění Flutter instance.

**Chyby a meze:** Nevykonává sama potvrzení rozpracovaného formuláře. Razítko se při přechodu z jiné záložky nenuluje; i záporný rozdíl po změně hodin splní <2 s. Jde o podmíněný nepřipojený zdroj, nikoli dnešní OS incident nebo záruku ukončení.

**Skutečné volající a vazby:** onPopInvokedWithResult staršího PopScope; současný přímý constructor caller jeho obalu nebyl nalezen.

**Čas a souběh:** Synchronní rozhodnutí. Přesně 2 s už podmínku nesplní; 1.9 s či záporný rozdíl ano. Platformní Future není awaitován a neexistuje další lokální zámek.

### Parametry

| Jméno a typ | Povinnost a default | Význam a jednotka | Syntetická ukázka — NOT_EXECUTED |
|---|---|---|---|
| `didPop`: `bool` | povinný; bez defaultu; nullable=false | true znamená již vykonaný pop a callback nic dalšího neprovádí. Jednotka: bez fyzikální jednotky. | `false` |
| `_`: `dynamic` | povinný; bez defaultu; nullable=true | Ignorovaný route result, typ není výslovně anotován. Jednotka: bez fyzikální jednotky. | `null` |

**Příklady:** [CASE-TAB-BACK-27](navigace-zalozek-pole-a-priklady.md#case-tab-back-27), [CASE-TAB-BACK-28](navigace-zalozek-pole-a-priklady.md#case-tab-back-28), [CASE-TAB-BACK-29](navigace-zalozek-pole-a-priklady.md#case-tab-back-29), [CASE-TAB-BACK-30](navigace-zalozek-pole-a-priklady.md#case-tab-back-30), [CASE-TAB-BACK-31](navigace-zalozek-pole-a-priklady.md#case-tab-back-31). U deklarací je vazba modulová: používají se v konkrétním toku uvedeného příkladu; nejde o tvrzení vykonaného testu.

**Důkaz:** přesný rozsah a SHA výše; dřívější celé čtení zdroje a všech čtyř tematických diffů, neměnný záznam statické kontroly zdroje a individuální doklad v interní evidenci dokumentace. Pole, lokální role a příklady se k raw počtu znovu nepřičítají.
