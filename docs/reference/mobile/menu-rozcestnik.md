# Menu mobilní aplikace — úplná reference symbolů

Původní Menu34 rozbor a jeho důkazy jsou zachované. NS-1 přidává jednu horní navigační roli a používá sdílenou konstantu spodní rezervy. V současném kódu repozitáře mění RUN5 N6 a N9 zdroj jména v hlavičce a konec seznamu ([doplněk](#run5-n6-n9)). RUN10 přidává do sekce Záznamy & data řádek Darovat data pro výzkum (tamtéž). Nejde o novou přejímku celé obrazovky Menu. [Aktuální doplněk](../../technika/menu-rozcestnik.md#ns1-horni-nastaveni-a-spodni-rezerva).


[Reference](../README.md) · [Modulový výklad](../../technika/menu-rozcestnik.md) · [Uživatelský návod](../../uzivatel/menu.md)

## Rozsah a důkaz

- Zdroj: `mobile/lib/presentation/pages/menu/menu_page.dart`
- SHA-256: `e3d985378f9a0cb811013d1bfd4f7b42e925e964f251b29bb6b20b876434f650`
- Rozsah: 328 řádků, 34 raw deklarací: 4 třídy, 2 konstruktory, 10 metod a 18 callbacků.
- AST identita, signatury a rozsahy jsou převzaté z existujícího same-SHA `symboly-dart.json`; žádný nový parser nebyl spuštěn.
- Runtime/UI/síť/DB/zařízení: `NOT_EXECUTED`.
- Detail routeru: [Směrování aplikace](smerovani-aplikace.md). Hlavní shell: [Hlavní rámec](hlavni-ramec.md).

## Jak číst karty

Každá karta je jedna raw deklarace. Callback vnořený v metodě má vlastní stabilní událost; jeho role se nezapočítává jako další symbol. `NOT_EXECUTED` označuje pouze způsob ověření, nikoli význam symbolu. Čistý prototyp vynechává dokumentační komentáře a anotace; callback uvádí přesný seznam parametrů a jeho skutečný návrat vysvětluje Výstup. Původní raw signatury zůstávají v pracovních metadatech.

<a id="symbol-4bf82b6d5d24540d"></a>

## 1. `MenuPage`

- ID: `SYMBOL-4bf82b6d5d24540d`
- Druh: `class`
- Čistý prototyp: `class MenuPage extends StatefulWidget`
- Řádky snapshotu: `18–23`; v současném kódu repozitáře `23–28`
- Účel: Veřejný stavový kořen karty Menu v hlavním čtyřkartovém rámci; sám nenese konfigurační data a přenechává rozložení i události svému State.

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

Deklarace typu StatefulWidget, ze které router vytvoří instanci MenuPage.

### Algoritmus

1. Přijme pouze zděděný widgetový key přes konstruktor.
2. Při připojení Flutter vyžádá nový _MenuPageState přes createState.

### Vedlejší účinky

- žádné

### Chyby a hrany

- Chyby vzniklé při vytvoření nebo sestavení State nejsou v této třídě zachyceny.

### Volající a závislosti

- AppRouter.@builder:17 pro cestu /menu.
- Flutter lifecycle po vložení widgetu do stromu.
- SYMBOL-d0618691d4f875ce
- MainScaffold / StatefulNavigationShell

### Čas a souběh

- Každé připojení vytvoří samostatný State; zachování mezi kartami zajišťuje StatefulShellRoute.indexedStack, nikoli tato třída.

### Syntetické příklady — neprovedeno

- Vytvoření přes const MenuPage() má vést k jednomu vlastnímu State po mountu.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-b7c813c4388de377"></a>

## 2. `MenuPage.new`

- ID: `SYMBOL-b7c813c4388de377`
- Druh: `constructor`
- Čistý prototyp: `const MenuPage({super.key});`
- Řádky snapshotu: `19–19`; v současném kódu repozitáře `24–24`
- Účel: Konstantní konstruktor kořene Menu; předává volitelný Key nadřazené třídě a nevytváří žádný aplikační stav.

### Parametry vlastníka

- key: Key?

| Parametr / typ | Povinnost, null a výchozí hodnota | Význam a jednotka | Validace / syntetický příklad |
|---|---|---|---|
| `key`: `Key?` | nepovinný; implicitní null; nullable=true | Zděděný klíč identity Widgetu, ne ID účtu nebo route. Jednotka: bez fyzikální jednotky. | Volitelný null; frameworkový klíč není ID účtu ani záznamu. Příklad NOT_EXECUTED: `null` |

### Vstupy

- key: Key? — volitelná identita widgetu předaná super(key: key).

### Výstup

Nová neměnná konfigurace MenuPage.

### Algoritmus

1. Převezme key.
2. Deleguje jej konstruktoru StatefulWidget.

### Vedlejší účinky

- žádné

### Chyby a hrany

- Neobsahuje vlastní validaci; případné chyby frameworku jsou mimo konstruktor.

### Volající a závislosti

- AppRouter.@builder:17 volá const MenuPage().

### Čas a souběh

- Konstantní a synchronní; žádné I/O ani souběžné operace.

### Syntetické příklady — neprovedeno

- key == null: vznikne const konfigurace bez explicitního klíče.
- Ne-null key: stejný klíč je předán superkonstruktoru.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-16aa9a63f874e09b"></a>

## 3. `MenuPage.createState`

- ID: `SYMBOL-16aa9a63f874e09b`
- Druh: `method`
- Čistý prototyp: `State<MenuPage> createState();`
- Řádky snapshotu: `21–22`; v současném kódu repozitáře `26–27`
- Účel: Vytváří čerstvou instanci _MenuPageState pro jednu životní instanci MenuPage.

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

_MenuPageState.

### Algoritmus

1. Zkonstruuje _MenuPageState bez argumentů.
2. Vrátí jej Flutteru; initState se spouští až frameworkem.

### Vedlejší účinky

- Alokuje nový State; jeho instanční initializer vytvoří ScrollController. Neprovádí storage/API a listener připojí až initState.

### Chyby a hrany

- Nemá lokální větev ani catch; chyba konstrukce by propagovala do Flutter lifecycle.

### Volající a závislosti

- Flutter volá při mountu MenuPage.

### Čas a souběh

- Synchronní O(1); každé volání vrací jiný State.

### Syntetické příklady — neprovedeno

- Dvě samostatná volání createState musí vrátit dvě různé instance.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-82a107f38b4b69f7"></a>

## 4. `_MenuPageState`

- ID: `SYMBOL-82a107f38b4b69f7`
- Druh: `class`
- Čistý prototyp: `class _MenuPageState extends State<MenuPage>`
- Řádky snapshotu: `25–219`; v současném kódu repozitáře `30–260`
- Účel: Soukromý vlastník scrollování, návratu na začátek a sestavení všech tří sekcí Menu, profilové hlavičky, patičky a řádkových akcí (ve snapshotu třináct, v současném kódu repozitáře od RUN10 čtrnáct včetně Darovat data pro výzkum).

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

`State<MenuPage>`, který během života widgetu vrací Scaffold a obsluhuje lifecycle.

### Algoritmus

1. Při konstrukci okamžitě vytvoří ScrollController.
2. initState naváže NavratNaZacatek pro kartu menuIndex 3.
3. build sestaví aktuální lokalizovaný strom.
4. dispose nejprve uvolní listener návratu a pak controller.

### Vedlejší účinky

- Drží ScrollController a odběr globálního signálu návratu.
- Spouští navigaci a odhlášení pouze přes konkrétní callbacky.

### Chyby a hrany

- Late _navrat je platný až po úspěšném initState; přístup dříve by vyhodil LateInitializationError.
- Chyby build/navigace/lifecycle zde nejsou globálně zachyceny.

### Volající a závislosti

- Vlastníkem je jedna instance MenuPage.
- TabNavigace vysílá návrat na začátek aktivní kartě.

### Čas a souběh

- Žije po dobu mountu; indexed stack jej může zachovat při přepnutí karty. Scroll i listener musí být uvolněny přesně jednou.

### Vlastněná pole

- `_scroll` (`ScrollController`): Řídí ListView Menu. Čte: initState (předá controller helperu), build (ListView), dispose (uvolní controller); zapisuje: deklarace/inicializace. Inicializace: final, initializer ScrollController(); nullable=false, zdrojový řádek 29 (v současném kódu repozitáře 34). Sekundární pole, nikoli další funkce.
- `_navrat` (`late final NavratNaZacatek`): Odběr signálu návratu pro kartu index 3. Čte: dispose; zapisuje: initState. Inicializace: late final, přiřazení v initState; nullable=false, zdrojový řádek 30 (v současném kódu repozitáře 35). Sekundární pole, nikoli další funkce.

### Syntetické příklady — neprovedeno

- První mount: controller existuje, _navrat vznikne v initState.
- Opakované přepnutí karet: stejný State může zachovat pozici seznamu.
- Dispose: další signál už nesmí používat zrušený controller.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-a384e9c5e02c4410"></a>

## 5. `_MenuPageState.initState`

- ID: `SYMBOL-a384e9c5e02c4410`
- Druh: `method`
- Čistý prototyp: `void initState();`
- Řádky snapshotu: `32–39`; v současném kódu repozitáře `37–44`
- Účel: Po inicializaci frameworku připojí scroll controller ke signálu návratu na kořen Menu; signál může přijít při návratu z jiné karty i opětovném klepnutí na aktivní kartu.

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

void.

### Algoritmus

1. Zavolá super.initState().
2. Vytvoří NavratNaZacatek se zalozka 3 a _scroll.
3. Uloží helper do late final _navrat.

### Vedlejší účinky

- Přihlásí listener k TabNavigace.naZacatek.
- Inicializuje _navrat.

### Chyby a hrany

- Chyba konstrukce helperu propaguje; lokální catch není.
- Metoda nesmí být frameworkem volána dvakrát pro stejný State.

### Volající a závislosti

- Flutter po vytvoření _MenuPageState.
- TabNavigace.menuIndex == 3
- NavratNaZacatek

### Čas a souběh

- Synchronní; listener začne reagovat po konstrukci helperu. Menu používá skok, protože parametr animovat zůstává false.

### Syntetické příklady — neprovedeno

- Aktivní /menu a opětovné klepnutí na Menu: helper přeskočí k minScrollExtent, má-li controller klienta.
- Bez klienta controlleru je událost no-op v helperu.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-1e7d48960a73a625"></a>

## 6. `_MenuPageState.dispose`

- ID: `SYMBOL-1e7d48960a73a625`
- Druh: `method`
- Čistý prototyp: `void dispose();`
- Řádky snapshotu: `41–46`; v současném kódu repozitáře `46–51`
- Účel: Ukončí odběr návratu na začátek a uvolní scroll controller před dokončením lifecycle State.

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

void.

### Algoritmus

1. Zavolá _navrat.dispose(), čímž odebere listener.
2. Zavolá _scroll.dispose().
3. Nakonec zavolá super.dispose().

### Vedlejší účinky

- Ruší listener a prostředky ScrollControlleru.

### Chyby a hrany

- Pokud initState nedokončilo přiřazení _navrat, přístup k late poli by selhal.
- Po dispose je další použití controlleru programátorská chyba.

### Volající a závislosti

- Flutter při trvalém odebrání _MenuPageState ze stromu.
- NavratNaZacatek.dispose
- ScrollController.dispose

### Čas a souběh

- Synchronní; pořadí brání listeneru v přístupu k již zrušenému controlleru.

### Syntetické příklady — neprovedeno

- Běžný unmount: listener je odstraněn před controllerem.
- Pouhé přepnutí karty v indexed stacku nemusí dispose vyvolat.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-cb02b232f1b0423b"></a>

## 7. `_MenuPageState.build`

- ID: `SYMBOL-cb02b232f1b0423b`
- Druh: `method`
- Čistý prototyp: `Widget build(BuildContext context);`
- Řádky aktuální obálky NS-1: `51–213`; v současném kódu repozitáře `53–234`
- Účel: Sestaví aktuální obrazovku Menu: pevnou AppBar, rolovatelnou profilovou hlavičku, tři lokalizované skupiny řádků a patičku s verzí.

### Parametry vlastníka

- context: BuildContext

| Parametr / typ | Povinnost, null a výchozí hodnota | Význam a jednotka | Validace / syntetický příklad |
|---|---|---|---|
| `context`: `BuildContext` | povinný; absence není vstup; nullable=false | Stromový kontext pro lokalizace/router nebo dialog podle konkrétní metody; není serverová session. Jednotka: bez fyzikální jednotky. | Povinnost/nullability odpovídá typu; konkrétní guardy a chyby této operace jsou v její kartě. Příklad NOT_EXECUTED: `"připravený syntetický BuildContext; není spustitelný fixture"` |

### Vstupy

- context: BuildContext — zdroj lokalizace, MediaQuery a navigačních uzávěrů.

### Výstup

Scaffold s ListView napojeným na _scroll.

### Algoritmus

1. Načte AppLocalizations.of(context)! a spodní systémový inset.
2. Vytvoří Scaffold a AppBar bez automatického tlačítka zpět; pozadí obou bere v současném kódu repozitáře z tématu (`context.gb.bg`, ve snapshotu `DT.bg`). AppBar nyní navíc obsahuje IconButton Nastavení s tooltip settingsTitle a key menu_appbar_settings; stisk požádá o push /settings.
3. Do ListView vloží _ProfileHeaderCard a sekce Zdraví, Záznamy & data, Aplikace. V současném kódu repozitáře (RUN10, `e430febf5`) má sekce Záznamy & data za řádkem Export pro lékaře pátý řádek Darovat data pro výzkum: `MenuRow` s klíčem `menu_donation`, ikonou `Icons.volunteer_activism_outlined` a texty `f9DlazdiceNazev` a `f9DlazdicePodtitul`. Jeho callback zavolá `context.push('/donation')` a má identitu [`_MenuPageState.build.@onTap:14`](#symbol-62f153abdcbfeca1).
4. Každou skupinu předá _menuCard v deklarovaném pořadí.
5. Ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (N9, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) obalí ListView do `Padding` s klíčem `menu_nad_fab` a spodním odsazením `kPresahFabu` (31), takže výřez seznamu končí nad přesahem „+“. Vnitřní spodní padding seznamu je 16 + MediaQuery.of(context).padding.bottom. Na konec přidá AppBuildInfo.display. Starší APK 1.41.0+55 obal nemá a nastaví spodní padding kSpodniOdsazeniNadFab(96) + MediaQuery.of(context).padding.bottom; obsah šel odrolovat, ale v klidové poloze mohl pod „+“ ležet řádek. Jde o původní Menu rezervu 96 přepsanou na sdílenou konstantu, nikoli použití helperového max tří insetů.

### Vedlejší účinky

- Pouze sestaví widgetový strom; data ani route při samotném build nemění.
- Vytváří nové callbackové uzávěry pro aktuální context.

### Chyby a hrany

- Chybějící lokalizace způsobí selhání přes !.
- Chyby potomků nebo MediaQuery propagují do Flutteru.
- Nedostupnost cílové funkce nelze z existence řádku ani route vyvodit.

### Volající a závislosti

- Flutter při prvním sestavení a při změně závislostí widgetu.
- AppLocalizations
- AppBuildInfo.display
- _menuCard
- _ProfileHeaderCard

### Čas a souběh

- Synchronní UI sestavení, které se může opakovat. Vlastní build nečeká na I/O; hlavička může zahájit _load už při svém initState. Navigační/logout práce se zahájí až příslušným tapem.

### Syntetické příklady — neprovedeno

- Spodní inset 0: ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře výřez končí 31 nad spodkem těla a seznam má na konci 16; ve starším APK 1.41.0+55 padding 96.
- Spodní inset 34: ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře 31 a 50; ve starším APK 1.41.0+55 130.
- Změna jazyka vyvolá rebuild s novými popisky; hardcoded podtituly zůstávají stejné.

**Důkazní rozsah:** NS-1 je statický doplněk horní akce a paddingu; starší Menu34 přezkum zůstává historickým základem. Žádný nový průchod na telefonu nebo vykonání build zde neproběhly.

**Rozsah NS-1:** doloženy pouze horní IconButton, sdílená konstanta a současný místní kontext. Stávajících třináct řádkových akcí a jejich samostatné důkazy se nepřehrávají.

<a id="symbol-12d334e73d42db07"></a>

## 8. `_MenuPageState.build.@onTap:1`

- ID: `SYMBOL-12d334e73d42db07`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `75–75`; v současném kódu repozitáře `105–105`
- Účel: Obsluha klepnutí na řádek „Pacientský profil“ v sekci „Zdraví“; vloží na navigační zásobník obrazovku zdravotního profilu.
- Stabilní událost: `menu.route.profile`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/profile').
2. Předá další sestavení routeru SYMBOL-48765934b0e2e128; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /profile do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Pacientský profil.
- SYMBOL-48765934b0e2e128
- FEATURE-PROFILE-HEALTH

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /profile.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-4ab5891629a769a5"></a>

## 9. `_MenuPageState.build.@onTap:2`

- ID: `SYMBOL-4ab5891629a769a5`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `81–81`; v současném kódu repozitáře `111–111`
- Účel: Obsluha klepnutí na řádek „Senzor“ v sekci „Zdraví“; vloží na navigační zásobník obrazovku centra senzorů.
- Stabilní událost: `menu.route.sensor`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/sensor').
2. Předá další sestavení routeru SYMBOL-333973a393d48b38; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /sensor do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Senzor.
- SYMBOL-333973a393d48b38

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /sensor.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-bab06374ca1455e9"></a>

## 10. `_MenuPageState.build.@onTap:3`

- ID: `SYMBOL-bab06374ca1455e9`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `87–87`; v současném kódu repozitáře `117–117`
- Účel: Obsluha klepnutí na řádek „Inzulínová pera“ v sekci „Zdraví“; vloží na navigační zásobník obrazovku správy per.
- Stabilní událost: `menu.route.insulin-pens`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/insulin-pens').
2. Předá další sestavení routeru SYMBOL-adca627ad00c61c5; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /insulin-pens do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Inzulínová pera.
- SYMBOL-adca627ad00c61c5

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /insulin-pens.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-41fe52730fccb595"></a>

## 11. `_MenuPageState.build.@onTap:4`

- ID: `SYMBOL-41fe52730fccb595`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `93–93`; v současném kódu repozitáře `123–123`
- Účel: Obsluha klepnutí na řádek „Zásoby“ v sekci „Zdraví“; vloží na navigační zásobník obrazovku zásob.
- Stabilní událost: `menu.route.supplies`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/supplies').
2. Předá další sestavení routeru SYMBOL-ddaf9fd376c6cde7; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /supplies do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Zásoby.
- SYMBOL-ddaf9fd376c6cde7
- FEATURE-SUPPLIES-PAGE

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /supplies.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-38278b40216f98a0"></a>

## 12. `_MenuPageState.build.@onTap:5`

- ID: `SYMBOL-38278b40216f98a0`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `102–102`; v současném kódu repozitáře `132–132`
- Účel: Obsluha klepnutí na řádek „Čím léčím hypoglykémii“ v sekci „Zdraví“; vloží na navigační zásobník obrazovku katalogu léčby hypoglykémie.
- Stabilní událost: `menu.route.rescue-items`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/rescue-items').
2. Předá další sestavení routeru SYMBOL-338aac6056d6de80; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /rescue-items do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Čím léčím hypoglykémii.
- SYMBOL-338aac6056d6de80
- FEATURE-RESCUE-CATALOG-MANAGEMENT

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /rescue-items.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-4ce587c89a5f3bde"></a>

## 13. `_MenuPageState.build.@onTap:6`

- ID: `SYMBOL-4ce587c89a5f3bde`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `108–108`; v současném kódu repozitáře `138–138`
- Účel: Obsluha klepnutí na řádek „Karta pacienta“ v sekci „Zdraví“; vloží na navigační zásobník obrazovku karty pacienta.
- Stabilní událost: `menu.route.labs`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/labs').
2. Předá další sestavení routeru SYMBOL-afe8f2eb09ebab33; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /labs do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Karta pacienta.
- SYMBOL-afe8f2eb09ebab33

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /labs.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-f4e2873f4aa79c20"></a>

## 14. `_MenuPageState.build.@onTap:7`

- ID: `SYMBOL-f4e2873f4aa79c20`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `114–114`; v současném kódu repozitáře `144–144`
- Účel: Obsluha klepnutí na řádek „Zdraví & wearables“ v sekci „Zdraví“; vloží na navigační zásobník obrazovku centra zdraví a wearables.
- Stabilní událost: `menu.route.health-hub`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/health-hub').
2. Předá další sestavení routeru SYMBOL-6dfaf0aff0d6187d; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /health-hub do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Zdraví & wearables.
- SYMBOL-6dfaf0aff0d6187d
- FEATURE-HEALTH-HUB-SOURCE-INTENTS

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /health-hub.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-93513cc0d149a290"></a>

## 15. `_MenuPageState.build.@onTap:8`

- ID: `SYMBOL-93513cc0d149a290`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `125–125`; v současném kódu repozitáře `155–155`
- Účel: Obsluha klepnutí na řádek „Katalog jídel“ v sekci „Záznamy & data“; vloží na navigační zásobník obrazovku katalogu jídel.
- Stabilní událost: `menu.route.meals-catalog`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/meals-catalog').
2. Předá další sestavení routeru SYMBOL-06282434571a7b61; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /meals-catalog do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Katalog jídel.
- SYMBOL-06282434571a7b61

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /meals-catalog.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-a385b5a013905b67"></a>

## 16. `_MenuPageState.build.@onTap:9`

- ID: `SYMBOL-a385b5a013905b67`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `131–131`; v současném kódu repozitáře `161–161`
- Účel: Obsluha klepnutí na řádek „Upozornění“ v sekci „Záznamy & data“; vloží na navigační zásobník obrazovku nastavení upozornění.
- Stabilní událost: `menu.route.notifications`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/notifications').
2. Předá další sestavení routeru SYMBOL-01b614af2882b792; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /notifications do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Upozornění.
- SYMBOL-01b614af2882b792

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /notifications.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-d54140a44d7cc577"></a>

## 17. `_MenuPageState.build.@onTap:10`

- ID: `SYMBOL-d54140a44d7cc577`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `139–139`; v současném kódu repozitáře `169–169`
- Účel: Obsluha klepnutí na řádek „Historie upozornění“ v sekci „Záznamy & data“; vloží na navigační zásobník obrazovku historie upozornění.
- Stabilní událost: `menu.route.notification-history`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/notification-history').
2. Předá další sestavení routeru SYMBOL-48aad655dc27554a; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /notification-history do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Historie upozornění.
- SYMBOL-48aad655dc27554a
- FEATURE-NOTIFICATION-HISTORY-UI

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /notification-history.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-93495b5b5fc0e5e6"></a>

## 18. `_MenuPageState.build.@onTap:11`

- ID: `SYMBOL-93495b5b5fc0e5e6`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `145–145`; v současném kódu repozitáře `175–175`
- Účel: Obsluha klepnutí na řádek „Export pro lékaře“ v sekci „Záznamy & data“; vloží na navigační zásobník obrazovku exportu pro lékaře.
- Stabilní událost: `menu.route.export`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/export').
2. Předá další sestavení routeru SYMBOL-cda1be02dc520c99; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /export do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Export pro lékaře.
- SYMBOL-cda1be02dc520c99
- FEATURE-REPORT-LINK-LIFECYCLE

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /export.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-03f9a56de217be7b"></a>

## 19. `_MenuPageState.build.@onTap:12`

- ID: `SYMBOL-03f9a56de217be7b`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `156–156`; v současném kódu repozitáře `196–196` (13. `onTap` v pořadí současného kódu; číslo v názvu je pořadí ve snapshotu)
- Účel: Obsluha klepnutí na řádek „Nastavení“ v sekci „Aplikace“; vloží na navigační zásobník obrazovku nastavení aplikace.
- Stabilní událost: `menu.route.settings`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí aktuální BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push('/settings').
2. Předá další sestavení routeru SYMBOL-11ab92143a4871cc; tento callback neověřuje stav cílové funkce.

### Vedlejší účinky

- Přidá cestu /settings do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani zámek; chyba routeru propaguje mimo callback.
- Globální redirect může místo cíle otevřít přihlášení nebo průvodce.
- Rychlá opakovaná klepnutí mohou založit více navigací.

### Volající a závislosti

- MenuRow s popiskem Nastavení.
- SYMBOL-11ab92143a4871cc
- FEATURE-SETTINGS-UI

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný účet s dokončeným průvodcem: očekává se push /settings.
- Neautentizovaný stav: router smí přesměrovat na /login; callback sám dostupnost nepotvrzuje.
- Dvojité rychlé klepnutí: bez lokální ochrany mohou vzniknout dvě push operace.

### Omezení důkazu

- Ověřena registrace route v kódu, nikoli použitelnost cílové stránky na zařízení.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-aabef1873e63b9bc"></a>

## 20. `_MenuPageState.build.@onTap:13`

- ID: `SYMBOL-aabef1873e63b9bc`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `164–164`; v současném kódu repozitáře `204–204` (14. `onTap` v pořadí současného kódu; číslo v názvu je pořadí ve snapshotu)
- Účel: Obsluha řádku „Odhlásit se“; předá aktuální context asynchronnímu workflow _logout bez čekání na jeho Future.
- Stabilní událost: `menu.action.logout-request`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; uzávěr zachytí BuildContext.

### Výstup

Výraz _logout(context) vrací `Future<void>`; MenuRow.onTap/InkWell jej používají jako void callback a návrat nečekají ani nevyhodnocují.

### Algoritmus

1. Zavolá _logout(context).
2. Nevyhodnocuje potvrzení ani výsledek cleanupu; ty řeší _logout.

### Vedlejší účinky

- Může zahájit potvrzovací dialog a následné odhlášení.

### Chyby a hrany

- Protože Future není awaited, neošetřená chyba z _logout není zachycena tímto callbackem.
- Opakované klepnutí není lokálně uzamčeno a může otevřít souběžné workflow.

### Volající a závislosti

- MenuRow s lokalizovaným l10n.logoutButton.
- SYMBOL-4c0deca72cc8ace3
- GUIDE-LOGOUT-CONFIRM

### Čas a souběh

- Návrat z callbacku je okamžitý; dialog, API pokus a cleanup pokračují asynchronně.

### Syntetické příklady — neprovedeno

- Zrušení dialogu: _logout skončí bez změny.
- Potvrzení: workflow nastaví marker, požádá repository o logout a při mounted přejde na /login.
- Dvojité klepnutí: souběh není v tomto symbolu blokován.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-7f7de9287f0c24b5"></a>

## 21. `_MenuPageState._menuCard`

- ID: `SYMBOL-7f7de9287f0c24b5`
- Druh: `method`
- Čistý prototyp: `static Widget _menuCard(BuildContext context, List<Widget> rows);` (ve snapshotu bez `context`: `static Widget _menuCard(List<Widget> rows);`)
- Řádky snapshotu: `195–208`; v současném kódu repozitáře `236–249`
- Účel: Zabalí objednané řádky jedné sekce do AppCard a mezi sousední řádky vloží právě jeden Divider.

### Parametry vlastníka

- context: `BuildContext`
- rows: `List<Widget>`

| Parametr / typ | Povinnost, null a výchozí hodnota | Význam a jednotka | Validace / syntetický příklad |
|---|---|---|---|
| `context`: `BuildContext` | povinný; absence není vstup; nullable=false | Stromový kontext, ze kterého metoda bere barvu oddělovače z tématu (`context.gb.border`); není serverová session. Jednotka: bez fyzikální jednotky. | Povinný a nenullový podle typu; metoda ho jen čte pro barvu z tématu. Příklad NOT_EXECUTED: `"připravený syntetický BuildContext; není spustitelný fixture"` |
| `rows`: `List<Widget>` | povinný; absence není vstup; nullable=false | Uspořádané řádky skupiny; prázdný seznam je přípustný bez divideru. Jednotka: bez fyzikální jednotky. | Seznam ani jeho typované Widget prvky nejsou nullable; prázdný seznam helper přijímá. Příklad NOT_EXECUTED: `[]` |

### Vstupy

- context: `BuildContext` — zdroj barvy oddělovače z tématu (`context.gb.border`).
- rows: `List<Widget>` — řádky v požadovaném pořadí; metoda seznam nemění.

### Výstup

AppCard obsahující Column s původními řádky a N−1 oddělovači pro N>0.

### Algoritmus

1. Vytvoří nový seznam dětí.
2. Pro každý index i>0 přidá Divider(height: 1, color: context.gb.border); ve snapshotu const Divider s `DT.border`.
3. Poté přidá rows[i].
4. Výsledek vloží do Column a AppCard s EdgeInsets.symmetric(horizontal: 12, vertical: 2).

### Vedlejší účinky

- Nemění vstupní seznam ani globální stav; alokuje nový widgetový seznam.

### Chyby a hrany

- Null není typově povolen.
- Chyba při sestavení některého předaného widgetu není zachycena helperem.

### Volající a závislosti

- _MenuPageState.build volá jednou pro každou ze tří sekcí a předává svůj context.
- AppCard
- `context.gb.border` (ve snapshotu `DT.border`)

### Čas a souběh

- Synchronní O(n) v počtu řádků; žádná async práce.

### Syntetické příklady — neprovedeno

- Prázdný seznam: prázdný Column bez Divider.
- Jeden řádek: řádek bez Divider.
- Tři řádky: pořadí zůstane a vzniknou dva Divider.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-4c0deca72cc8ace3"></a>

## 22. `_MenuPageState._logout`

- ID: `SYMBOL-4c0deca72cc8ace3`
- Druh: `method`
- Čistý prototyp: `static Future<void> _logout(BuildContext context);`
- Řádky snapshotu: `210–218`; v současném kódu repozitáře `251–259`
- Účel: Řídí potvrzené odhlášení z Menu: teprve po souhlasu nastaví marker dřívějšího přihlášení, požádá AuthRepository o odhlášení a při stále připojeném contextu otevře /login.
- Stabilní událost: `menu.logout.confirmed-workflow`

### Parametry vlastníka

- context: BuildContext

| Parametr / typ | Povinnost, null a výchozí hodnota | Význam a jednotka | Validace / syntetický příklad |
|---|---|---|---|
| `context`: `BuildContext` | povinný; absence není vstup; nullable=false | Stromový kontext pro lokalizace/router nebo dialog podle konkrétní metody; není serverová session. Jednotka: bez fyzikální jednotky. | Povinnost/nullability odpovídá typu; konkrétní guardy a chyby této operace jsou v její kartě. Příklad NOT_EXECUTED: `"připravený syntetický BuildContext; není spustitelný fixture"` |

### Vstupy

- context: BuildContext — dialog, mounted kontroly a navigace. getIt je globální DI lookup, ne vlastnost contextu.

### Výstup

`Future<void>`; nevrací serverovou odpověď ani stav cleanupu.

### Algoritmus

1. Await showLogoutConfirmDialog(context).
2. Při false okamžitě skončí; showLogoutConfirmDialog již null mapuje na false.
3. Po potvrzení ověří context.mounted.
4. Await setWasLoggedIn(true).
5. Získá AuthRepository přes `getIt<AuthRepository>()` a await logout().
6. Znovu ověří mounted; pak context.go(/login).

### Vedlejší účinky

- Otevře potvrzovací dialog.
- Zapíše místní marker was_logged_in=true; sám tím nepotvrzuje stav serverové relace.
- Repository se pokusí o POST /api/v1/auth/logout, ale DioException serveru ignoruje a pokračuje lokálním cleanupem.
- Cleanup se pokusí zastavit account pollery, smaže auth tokeny/cookies a best-effort uklidí lokální soubory fotografií jídel, jejich mapování/fronty, Garmin token a cache záměrů. Běžná cesta ponechává CGM/biometrické údaje a nevolá výmaz zdravotních DB řádků.
- Mění navigační umístění na /login, pokud je context stále mounted.

### Chyby a hrany

- Zrušení dialogu není chyba.
- setWasLoggedIn nemá zde catch; jeho chyba zabrání volání repository.
- Repository záměrně ignoruje jen DioException vzdáleného logoutu; jiné chyby nebo nechráněné kroky cleanupu mohou Future ukončit a zabránit explicitnímu go(/login).
- Mounted guard po dialogu brání zápisům při již odpojeném contextu; guard po repository brání jen poslední navigaci. Unmount během mezilehlého await nevrací již provedené účinky.
- Není zde mutex proti dvěma souběžným potvrzením.

### Volající a závislosti

- SYMBOL-aabef1873e63b9bc z řádku Odhlásit se.
- showLogoutConfirmDialog
- UserSettingsService.setWasLoggedIn
- AuthRepository.logout
- AuthRepositoryImpl._forceCleanup
- AuthApi.logout
- `getIt<AuthRepository>`
- GUIDE-LOGOUT-CONFIRM

### Čas a souběh

- Asynchronní a sekvenční. Každý await dovoluje změnu lifecycle; mounted se kontroluje po dialogu a po repository, ne mezi markerem a repository. Souběžné invokace nejsou slučovány.

### Syntetické příklady — neprovedeno

- Dialog je zrušen nebo dismissed: helper vrátí false; žádný marker, repository ani navigace.
- Po potvrzení context unmounted: workflow skončí před markerem.
- Server logout vrátí DioException: repository přesto pokračuje lokálním cleanupem; nejde o důkaz úspěchu serveru.
- Cleanup uspěje a context mounted: explicitní go /login.
- Dvě potvrzení současně: kód nemá zámek; pořadí zápisů a cleanupů není garantováno.

### Omezení důkazu

- Zdrojová inspekce nepotvrzuje síťový výsledek ani úplné odstranění uživatelských dat.
- AuthStateNotifier může po cleanupu nezávisle vyvolat router redirect; nevolá tuto metodu Menu.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-db2cb9cff1388c03"></a>

## 23. `_ProfileHeaderCard`

- ID: `SYMBOL-db2cb9cff1388c03`
- Druh: `class`
- Čistý prototyp: `class _ProfileHeaderCard extends StatefulWidget`
- Řádky snapshotu: `221–229`; v současném kódu repozitáře `296–304`
- Účel: Soukromý stavový profilový panel na začátku Menu; jeho jedinou rolí je vlastnit lifecycle odvozeného jména a předat vzhled i navigaci svému State.

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

Deklarace StatefulWidget používaná pouze v _MenuPageState.build.

### Algoritmus

1. Nemá vlastní parametry ani pole.
2. Při mountu vytvoří _ProfileHeaderCardState.

### Vedlejší účinky

- žádné

### Chyby a hrany

- Chyby načtení identity řeší _load; chyby vytvoření State zde zachyceny nejsou.

### Volající a závislosti

- _MenuPageState.build vytváří const _ProfileHeaderCard().
- SYMBOL-5d41dee86e3f8bd9

### Čas a souběh

- Instance může být zachována spolu s Menu State; odvození identity se spustí v initState, ne při každém build.

### Syntetické příklady — neprovedeno

- Před dokončením _load může build používat null fallback; po odvození může setState dodat jméno/iniciály. Není zaručeno, co stihne první viditelný frame.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-183fc785177d3ae8"></a>

## 24. `_ProfileHeaderCard.new`

- ID: `SYMBOL-183fc785177d3ae8`
- Druh: `constructor`
- Čistý prototyp: `const _ProfileHeaderCard();`
- Řádky snapshotu: `225–225`; v současném kódu repozitáře `300–300`
- Účel: Konstantní bezparametrový konstruktor profilové hlavičky.

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

Nová neměnná konfigurace _ProfileHeaderCard.

### Algoritmus

1. Deleguje implicitnímu superkonstruktoru StatefulWidget.
2. Nezahajuje načítání; to patří initState State.

### Vedlejší účinky

- žádné

### Chyby a hrany

- Nemá validaci ani catch; žádná vstupní větev.

### Volající a závislosti

- _MenuPageState.build přes const _ProfileHeaderCard().

### Čas a souběh

- Synchronní, konstantní, bez I/O.

### Syntetické příklady — neprovedeno

- Konstrukce sama nesmí číst biometrická data ani měnit UI state.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-439e607a8b6ffa82"></a>

## 25. `_ProfileHeaderCard.createState`

- ID: `SYMBOL-439e607a8b6ffa82`
- Druh: `method`
- Čistý prototyp: `State<_ProfileHeaderCard> createState();`
- Řádky snapshotu: `227–228`; v současném kódu repozitáře `302–303`
- Účel: Vytvoří nový _ProfileHeaderCardState pro jednu profilovou hlavičku.

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

_ProfileHeaderCardState.

### Algoritmus

1. Zkonstruuje State bez argumentů.
2. Vrátí jej Flutteru; _load začne až v initState.

### Vedlejší účinky

- žádné

### Chyby a hrany

- Lokální catch není; případná chyba konstrukce propaguje.

### Volající a závislosti

- Flutter při mountu _ProfileHeaderCard.

### Čas a souběh

- Synchronní O(1); každé volání vrací novou instanci.

### Syntetické příklady — neprovedeno

- Dvě hlavičky by dostaly nezávislé hodnoty _displayName a _initials.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-5d41dee86e3f8bd9"></a>

## 26. `_ProfileHeaderCardState`

- ID: `SYMBOL-5d41dee86e3f8bd9`
- Druh: `class`
- Čistý prototyp: `class _ProfileHeaderCardState extends State<_ProfileHeaderCard>`
- Řádky snapshotu: `231–328`; v současném kódu repozitáře `306–414`
- Účel: Vlastní dva nullable odvozené textové stavy profilové hlavičky, jednorázově je načte a vykreslí odkaz na správu účtu. Ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře je bere ze jména v profilu účtu, záložně z bezpečně uloženého biometrického e-mailu ([N6](#run5-n6-n9)); starší APK 1.41.0+55 jen z e-mailu.

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

`State<_ProfileHeaderCard>` s widgetovým výstupem z build.

### Algoritmus

1. Obě pole začínají null.
2. initState spustí _load.
3. Úspěšný _load může v jednom setState nastavit jméno i iniciály.
4. build rozlišuje null od jakékoli nenull hodnoty, včetně prázdného String.

### Vedlejší účinky

- Čte biometrické přihlašovací údaje přes DI; samotné heslo nepoužije. V současném kódu repozitáře navíc čte profil účtu ze serveru.
- Mění lokální UI state a při klepnutí naviguje na /account.

### Chyby a hrany

- _load všechny výjimky zahodí a ponechá fallback.
- Neobsahuje dispose ani rušení rozběhnutého Future; mounted kontrola zabrání pozdnímu setState.

### Volající a závislosti

- Vlastníkem je jedna _ProfileHeaderCard.

### Čas a souběh

- Asynchronní odvození může skončit po prvním renderu. Při unmountu se výsledek nepřipojí. Načtení se při obyčejném rebuild neopakuje.

### Vlastněná pole

- `_displayName` (`String?`): Zobrazované jméno hlavičky: jméno a příjmení z profilu účtu spojené mezerou, jinak části lokální části e-mailu s velkým prvním písmenem ([`jmenoHlavickyMenu`](#symbol-8e0f7a1cf18a0a57)); null aktivuje lokalizované Můj profil. Ve snapshotu a ve starším APK 1.41.0+55 jen z e-mailu. Čte: build; zapisuje: _load.@setState:1. Inicializace: implicit null; nullable=true, zdrojový řádek 232 (v současném kódu repozitáře 307). Sekundární pole, nikoli další funkce.
- `_initials` (`String?`): Nejvýše dvě velká počáteční písmena: z jména a příjmení z profilu účtu, jinak z prvních dvou částí lokální části e-mailu ([`jmenoHlavickyMenu`](#symbol-8e0f7a1cf18a0a57)); null aktivuje ikonu osoby. Ve snapshotu a ve starším APK 1.41.0+55 jen z lokální části e-mailu. Čte: build; zapisuje: _load.@setState:1. Inicializace: implicit null; nullable=true, zdrojový řádek 233 (v současném kódu repozitáře 308). Sekundární pole, nikoli další funkce.

### Syntetické příklady — neprovedeno

- Bez credentials: obě pole zůstanou null.
- Platný e-mail jane.doe@example.cz: očekávané Jane Doe / JD.
- Unmount během await: setState se nesmí zavolat.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-c5ef25fb46983147"></a>

## 27. `_ProfileHeaderCardState.initState`

- ID: `SYMBOL-c5ef25fb46983147`
- Druh: `method`
- Čistý prototyp: `void initState();`
- Řádky snapshotu: `235–239`; v současném kódu repozitáře `310–314`
- Účel: Po inicializaci State spustí jednorázové asynchronní odvození zobrazovaného jména a iniciál.

### Parametry vlastníka

- žádné

### Vstupy

- žádné

### Výstup

void.

### Algoritmus

1. Zavolá super.initState().
2. Zavolá _load() bez await; dokončení bude hlídáno uvnitř _load.

### Vedlejší účinky

- Zahájí čtení bezpečného úložiště přes _load.

### Chyby a hrany

- Synchronní výjimka před vznikem Future by propagovala; běžné chyby uvnitř async _load jeho try/catch zahodí.

### Volající a závislosti

- Flutter po vytvoření _ProfileHeaderCardState.
- SYMBOL-f4bf20d716778058

### Čas a souběh

- Vrací se okamžitě; _load pokračuje asynchronně. Opakovaný rebuild initState znovu nespustí.

### Syntetické příklady — neprovedeno

- První frame může používat fallback ještě před dokončením _load.
- Pomalé secure storage nesmí blokovat synchronní návrat initState.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-f4bf20d716778058"></a>

## 28. `_ProfileHeaderCardState._load`

- ID: `SYMBOL-f4bf20d716778058`
- Druh: `method`
- Čistý prototyp: `Future<void> _load();`
- Řádky snapshotu: `241–265`; v současném kódu repozitáře `316–351`
- Účel: Best-effort načte jméno a příjmení z profilu účtu a biometricky uložený e-mail, přes [`jmenoHlavickyMenu`](#symbol-8e0f7a1cf18a0a57) z nich určí zobrazované jméno a nejvýše dvě iniciály a pouze při mounted hodnoty atomicky uloží do State. Tak to platí ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (N6, `1d4fc0e26`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)); starší APK 1.41.0+55 jméno odvozuje jen z e-mailu (viz konec karty).

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; implicitně `ProfileRepository` (jen je-li registrovaný v getIt), `UserSettingsService.getBiometricCredentials` a mounted tohoto State.
- Getter biometrických údajů vrátí dvojici jen při nenull e-mailu i hesle. Použije se pouze e-mail; heslo se v Menu neověřuje.

### Výstup

`Future<void>`; chyby ani stav načtení nevrací.

### Algoritmus

1. Je-li `ProfileRepository` registrovaný, await `getProfile()` s timeoutem 8 s a z mapy vezme `first_name` a `last_name` přes `toString`. Jakákoli výjimka (síť, timeout) nechá obě hodnoty null.
2. V samostatném try načte biometrické údaje a vezme e-mail; chyba nechá e-mail null.
3. Zavolá `jmenoHlavickyMenu(jmeno, prijmeni, email)`.
4. Při výsledku null nebo !mounted skončí bez setState; jinak jediným setState uloží obě hodnoty.

### Vedlejší účinky

- `GET /api/v1/profile` přes `ProfileApiClient`.
- Čte secure storage s biometrickým e-mailem a heslem; heslo nepoužije.
- Při úspěchu vyvolá jeden rebuild profilové hlavičky.

### Chyby a hrany

- Obě chyby polyká bez logu a bez UI chyby; volaná `_safeRead` může chybu čtení secure storage debugPrint zalogovat a vrátit null.
- Offline může čekání na profil trvat až 8 s; do té doby hlavička ukazuje ikonu osoby a teprve potom použije e-mailovou zálohu.
- Profil bez vyplněného jména vede na zálohu z e-mailu. Prázdné řetězce už nevznikají.
- Transformace není locale-aware a pracuje s prvním UTF-16 indexem řetězce.

### Volající a závislosti

- _ProfileHeaderCardState.initState; v tomto souboru jiný caller není.
- ProfileRepository.getProfile
- UserSettingsService.getBiometricCredentials
- `getIt<UserSettingsService>`
- [jmenoHlavickyMenu](#symbol-8e0f7a1cf18a0a57)
- SYMBOL-2f0f8a652edde0f2

### Čas a souběh

- Dva postupné await (profil, potom biometrické údaje). Po nich je mounted guard před setState. Bez cancellation nebo account-generation/revision guardu; obvyklý caller initState běží jednou, rebuild ani návrat z účtu jej neopakuje.

### Syntetické příklady — neprovedeno

- Profil `Jan` / `Novák`: Jan Novák, JN; e-mail se nepoužije.
- Profil bez jména, e-mail jane.doe@example.invalid: Jane Doe, JD.
- Offline (timeout profilu) a uložený e-mail: po až 8 s jméno z e-mailu.
- Bez profilu i bez údajů: návrat bez setState, ikona osoby.
- ---@example.invalid bez jména v profilu: návrat bez setState.
- Unmount po await: návrat bez setState.

### Omezení důkazu

- Jméno z profilu je hodnota vrácená serverem při načtení, ne ověření identity.
- **Starší APK 1.41.0+55:** `_load` čte jen biometricky uložený e-mail, z lokální části odvodí jméno a iniciály přímo v metodě (callbacky 29–31 níže) a lokální část jen z oddělovačů nastaví prázdné řetězce místo fallbacku.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-025997c33119bf26"></a>

## 29. `_ProfileHeaderCardState._load.@where:1`

- ID: `SYMBOL-025997c33119bf26`
- Druh: `callback`
- Čistý prototyp: `(p)`
- Řádky snapshotu: `250–250`
- Stav ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře: callback v `_load` už není (N6); stejnou roli má lambda v [`jmenoHlavickyMenu`](#symbol-8e0f7a1cf18a0a57). Karta popisuje starší APK 1.41.0+55.
- Účel: Predikát filtru částí lokálního e-mailu; propustí pouze neprázdné segmenty.
- Stabilní událost: `profile.email.filter-nonempty`

### Parametry vlastníka

- p: String

| Parametr / typ | Povinnost, null a výchozí hodnota | Význam a jednotka | Validace / syntetický příklad |
|---|---|---|---|
| `p`: `String` | povinný; absence není vstup; nullable=false | Část po split může být prázdná; vrací se pouze predicate. Jednotka: bez fyzikální jednotky. | where přijímá i empty; oba map callbacky dostávají neempty díky předchozímu filtru. Bez trim nebo e-mailového validatoru. Příklad NOT_EXECUTED: `"jan"` |

### Vstupy

- p: String — jeden segment vzniklý split(RegExp([._\-]+)).

### Výstup

bool: true právě když p.isNotEmpty.

### Algoritmus

1. Vyhodnotí p.isNotEmpty.
2. Vrátí výsledek pro Iterable.where.

### Vedlejší účinky

- žádné

### Chyby a hrany

- Pro String nevzniká běžná výjimka; null není typově povolen.

### Volající a závislosti

- _ProfileHeaderCardState._load v řetězci split.where.

### Čas a souběh

- Synchronní O(1) pro délku segmentu; bez sdíleného stavu.

### Syntetické příklady — neprovedeno

- p == "": false.
- p == "doe": true.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-7af5a1bac66fa918"></a>

## 30. `_ProfileHeaderCardState._load.@map:1`

- ID: `SYMBOL-7af5a1bac66fa918`
- Druh: `callback`
- Čistý prototyp: `(p)`
- Řádky snapshotu: `253–253`
- Stav ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře: callback v `_load` už není (N6); stejnou roli má lambda v [`jmenoHlavickyMenu`](#symbol-8e0f7a1cf18a0a57). Karta popisuje starší APK 1.41.0+55.
- Účel: Převede jeden již odfiltrovaný neprázdný segment e-mailu na zobrazovanou část jména s velkým prvním znakem.
- Stabilní událost: `profile.email.segment-to-display`

### Parametry vlastníka

- p: String

| Parametr / typ | Povinnost, null a výchozí hodnota | Význam a jednotka | Validace / syntetický příklad |
|---|---|---|---|
| `p`: `String` | povinný; absence není vstup; nullable=false | Neprázdná část po filtru; zbytek velkých/malých písmen se zachová. Jednotka: bez fyzikální jednotky. | where přijímá i empty; oba map callbacky dostávají neempty díky předchozímu filtru. Bez trim nebo e-mailového validatoru. Příklad NOT_EXECUTED: `"jan"` |

### Vstupy

- p: String — neprázdný segment garantovaný předchozím where.

### Výstup

String: p[0].toUpperCase() + p.substring(1).

### Algoritmus

1. Na indexu 0 vezme první UTF-16 jednotku.
2. Převede ji na uppercase.
3. Připojí zbytek od indexu 1 beze změny.

### Vedlejší účinky

- žádné

### Chyby a hrany

- Prázdný vstup by způsobil RangeError; aktuální caller jej vylučuje filtrem.
- Neprovádí locale-aware změnu velikosti písmen.

### Volající a závislosti

- _ProfileHeaderCardState._load při tvorbě displayName.

### Čas a souběh

- Synchronní O(|p|) kvůli novému řetězci; bez stavu.

### Syntetické příklady — neprovedeno

- p == "jane": "Jane".
- p == "DOE": "DOE", zbytek se nepřevádí na lowercase.
- p == "": mimo invariant calleru a očekává se RangeError.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-13aa829bb0a35a5c"></a>

## 31. `_ProfileHeaderCardState._load.@map:2`

- ID: `SYMBOL-13aa829bb0a35a5c`
- Druh: `callback`
- Čistý prototyp: `(p)`
- Řádky snapshotu: `255–255`
- Stav ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře: callback v `_load` už není (N6); stejnou roli má lambda v [`jmenoHlavickyMenu`](#symbol-8e0f7a1cf18a0a57). Karta popisuje starší APK 1.41.0+55.
- Účel: Z neprázdného segmentu vyrobí jedno velké počáteční písmeno pro iniciály; caller používá nejvýše první dva segmenty.
- Stabilní událost: `profile.email.segment-to-initial`

### Parametry vlastníka

- p: String

| Parametr / typ | Povinnost, null a výchozí hodnota | Význam a jednotka | Validace / syntetický příklad |
|---|---|---|---|
| `p`: `String` | povinný; absence není vstup; nullable=false | Neprázdná část v take(2), první znak pro iniciály. Jednotka: bez fyzikální jednotky. | where přijímá i empty; oba map callbacky dostávají neempty díky předchozímu filtru. Bez trim nebo e-mailového validatoru. Příklad NOT_EXECUTED: `"jan"` |

### Vstupy

- p: String — neprázdný segment z parts.take(2).

### Výstup

String tvořený uppercase prvního UTF-16 znaku.

### Algoritmus

1. Přečte p[0].
2. Vrátí jeho toUpperCase().

### Vedlejší účinky

- žádné

### Chyby a hrany

- Prázdný vstup by způsobil RangeError; současný caller jej nepředá.
- Unicode grapheme může zabírat více než jeden index; algoritmus není grapheme-aware.

### Volající a závislosti

- _ProfileHeaderCardState._load při tvorbě initials.

### Čas a souběh

- Synchronní O(1) až dle uppercase transformace; bez stavu.

### Syntetické příklady — neprovedeno

- p == "jane": "J".
- p == "d": "D".
- Třetí segment se k tomuto callbacku kvůli take(2) vůbec nemusí dostat.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-2f0f8a652edde0f2"></a>

## 32. `_ProfileHeaderCardState._load.@setState:1`

- ID: `SYMBOL-2f0f8a652edde0f2`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `257–260`; v současném kódu repozitáře `347–350` (přiřazuje `vysledek.jmeno` a `vysledek.inicialy`)
- Účel: Atomicky uloží předem vypočtené jméno a iniciály do dvou polí State během jednoho setState.
- Stabilní událost: `profile.state.commit-derived-identity`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; zachytí lokální name a initials z _load.

### Výstup

void pro State.setState.

### Algoritmus

1. Přiřadí _displayName = name.
2. Přiřadí _initials = initials.

### Vedlejší účinky

- Změní dvě pole _ProfileHeaderCardState; obalující setState naplánuje rebuild.

### Chyby a hrany

- Samotná přiřazení nemají catch; callback se volá jen po mounted kontrole v _load.
- Ve starším APK 1.41.0+55 mohou být přiřazeny prázdné řetězce a build je od null odliší. Ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře přiřazuje výsledek [`jmenoHlavickyMenu`](#symbol-8e0f7a1cf18a0a57), který prázdné hodnoty nevrací.

### Volající a závislosti

- _ProfileHeaderCardState._load předává callback State.setState.

### Čas a souběh

- Synchronní a atomické z pohledu jednoho callbacku na UI isolate; nevytváří vlastní async práci.

### Syntetické příklady — neprovedeno

- name Jane Doe, initials JD: obě pole se změní v jednom rebuildu.
- Starší APK 1.41.0+55, name "", initials "": hodnoty nejsou null a build zobrazí prázdný Text místo fallbacku.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-09e35eb4339904a5"></a>

## 33. `_ProfileHeaderCardState.build`

- ID: `SYMBOL-09e35eb4339904a5`
- Druh: `method`
- Čistý prototyp: `Widget build(BuildContext context);`
- Řádky snapshotu: `267–327`; v současném kódu repozitáře `353–413`
- Účel: Vykreslí klikací profilovou hlavičku s akcentovým avatarem, odvozenými iniciálami nebo ikonou, odvozeným jménem nebo lokalizovaným fallbackem a odkazem na účet.

### Parametry vlastníka

- context: BuildContext

| Parametr / typ | Povinnost, null a výchozí hodnota | Význam a jednotka | Validace / syntetický příklad |
|---|---|---|---|
| `context`: `BuildContext` | povinný; absence není vstup; nullable=false | Stromový kontext pro lokalizace/router nebo dialog podle konkrétní metody; není serverová session. Jednotka: bez fyzikální jednotky. | Povinnost/nullability odpovídá typu; konkrétní guardy a chyby této operace jsou v její kartě. Příklad NOT_EXECUTED: `"připravený syntetický BuildContext; není spustitelný fixture"` |

### Vstupy

- context: BuildContext — lokalizace, téma a navigační uzávěr.

### Výstup

AppCard s Row; onTap je samostatný callback na /account.

### Algoritmus

1. Načte AppLocalizations.of(context)!.
2. Vytvoří AppCard bez vlastního padding argumentu: platí jeho default EdgeInsets.all(DT.s4). Potomkem je přímo Row bez dalšího row paddingu.
3. Avatar je kruh 52×52 s LinearGradient(topLeft→bottomRight) z AccentPalette.of(context).accentStrong a accentPress; tento BoxDecoration neuvádí stín.
4. Pokud _initials != null, vykreslí Text i pro prázdný řetězec; jinak ikonu osoby.
5. Titulek je _displayName ?? l10n.menuMyProfile s overflow TextOverflow.ellipsis; maxLines zde explicitně není nastaveno.
6. Podtitulek je l10n.menuAccountSub; napravo chevron.

### Vedlejší účinky

- Samo pouze čte State a sestavuje widgety.
- Callback karty může zahájit push /account.

### Chyby a hrany

- Chybějící lokalizace selže přes !.
- Text požaduje overflow ellipsis; skutečný layout/počet řádků závisí na kontextu a zde nebyl vykonán.
- Prázdný String není null, takže také potlačí fallback podle podmínek _load.

### Volající a závislosti

- Flutter při mountu, změně závislostí a po setState z _load.
- AppLocalizations
- AccentPalette
- SYMBOL-296ff1b37accce06
- UI-ACCOUNT-IDENTITY-PASSWORD

### Čas a souběh

- Synchronní; může nejprve zobrazit fallback a po async _load se jednou přestavět.

### Syntetické příklady — neprovedeno

- _initials null, _displayName null: ikona osoby + Můj profil.
- JD/Jane Doe: text JD + Jane Doe.
- Prázdné stringy: prázdný avatarový Text a prázdný titulek, protože operátor kontroluje jen null.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="symbol-296ff1b37accce06"></a>

## 34. `_ProfileHeaderCardState.build.@onTap:1`

- ID: `SYMBOL-296ff1b37accce06`
- Druh: `callback`
- Čistý prototyp: `()`
- Řádky snapshotu: `274–274`; v současném kódu repozitáře `360–360`
- Účel: Obsluha klepnutí na profilovou hlavičku; vloží na zásobník stránku účtu a identity na /account.
- Stabilní událost: `profile.route.account`

### Parametry vlastníka

- žádné

### Vstupy

- Žádný explicitní parametr; zachytí BuildContext z build.

### Výstup

Výraz context.push vrací `Future<T?>`; void callback slot MenuRow.onTap nebo AppCard.onTap jeho návrat nečeká ani nevyhodnocuje.

### Algoritmus

1. Zavolá context.push(/account).
2. Další zpracování předá builderu AppRouter.@builder:42.

### Vedlejší účinky

- Přidá /account do větve Menu.

### Chyby a hrany

- Nemá lokální catch ani debounce.
- Router redirect může při nesplněném auth/wizard stavu vybrat jinou stránku.
- Rychlé opakované klepnutí může založit více push operací.

### Volající a závislosti

- onTap celé _ProfileHeaderCard.
- SYMBOL-0d57d61fc9fa69ef
- FEATURE-ACCOUNT-IDENTITY-PASSWORD
- UI-ACCOUNT-IDENTITY-PASSWORD

### Čas a souběh

- Při tapu zahájí push. Předaný handler nečeká na pozdější dokončení Future a menu řádek nebo karta jeho návrat nepoužije jako potvrzení výsledku cílové funkce.

### Syntetické příklady — neprovedeno

- Autentizovaný dokončený účet: očekává se /account.
- Neautentizovaný stav: může být redirect na /login.
- Dvojité klepnutí: bez lokální ochrany dvě navigace.

### Omezení důkazu

- Přítomnost route nedokazuje dostupnost všech akcí účtu.

**Stav:** produkt `IMPLEMENTED_SOURCE_INSPECTED`; dokumentace `PROPOSED_NOT_PUBLISHED`; ověření `NOT_EXECUTED`.

<a id="run5-n6-n9"></a>
## RUN5 N6 a N9: jméno v hlavičce a konec seznamu nad „+“

V současném kódu repozitáře (`1d4fc0e26`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) hlavička Menu nejdřív použije jméno a příjmení z profilu účtu a e-mail jen jako zálohu (N6). Seznam Menu zároveň končí nad přesahem plovoucího tlačítka „+“ (N9). Vydané APK 1.41.0+55 (`e79978bc5`) obě změny neobsahuje. Obsahují je vydaná APK od 1.42.0+56 (sestavené z `d196d8631`, u majitele nainstalované 1. 11. 2026), tedy i 1.44.0+58 (z `d8a1bf1c4`), 1.46.0+60 (z `2aef011b2`, nainstalované 12. 11. 2026), 1.46.1+61 (z `e0aa438f1`) a 1.46.2+62 (z `7b0b6e029`) nainstalované 17. 11. 2026. Karty výše s označením „Řádky snapshotu“ popisují dřívější zdroj, pokud u nich není uvedeno jinak.

**RUN10 (`e430febf5`, 13. 11. 2026):** V současném kódu repozitáře má sekce Záznamy & data za řádkem Export pro lékaře nový řádek **Darovat data pro výzkum** (`MenuRow` s klíčem `menu_donation`, ř. 180–186, texty `f9DlazdiceNazev` a `f9DlazdicePodtitul`). Klepnutí zavolá `context.push('/donation')`; odkaz v Nastavení › Soukromí zůstává. Callback řádku má identitu [`_MenuPageState.build.@onTap:14`](#symbol-62f153abdcbfeca1) a kartu níže. Změna RUN10 je od vydaného APK 1.46.1+61, tedy i v 1.46.2+62 nainstalovaném 17. 11. 2026; starší APK 1.46.0+60 ji nemá. Třináct původních řádkových callbacků má stejný text uzávěru jako snapshot, jen o dvě mezery hlubší odsazení. V současném kódu repozitáře leží `@onTap:1` až `@onTap:11` na řádcích 105, 111, 117, 123, 132, 138, 144, 155, 161, 169 a 175, `@onTap:12` (Nastavení) na ř. 196 a `@onTap:13` (Odhlásit se) na ř. 204. Čísla v názvech označují pořadí ve snapshotu: v současném zdroji jsou Nastavení a Odhlásit se 13. a 14. `onTap`, protože před ně přibyl řádek darování. Identity se kvůli stabilitě nepřejmenovávají, a nový callback proto nese další volné číslo 14, ačkoli je v současném kódu 12. `onTap`. [`_MenuPageState`](#symbol-82a107f38b4b69f7) leží na ř. 30–260 a [`_MenuPageState.build`](#symbol-cb02b232f1b0423b) na ř. 53–234.

<a id="symbol-62f153abdcbfeca1"></a>
### `_MenuPageState.build.@onTap:14`

`SYMBOL-62f153abdcbfeca1` · `callback` · `mobile/lib/presentation/pages/menu/menu_page.dart:185` · rozsah 185–185

```dart
() => context.push('/donation')
```

Jde o anonymní roli v konkrétním místě volání (RUN10), nikoli o pojmenovanou deklaraci nové veřejné funkce.

**Pojmenování:** V současném kódu je to 12. `onTap` v `_MenuPageState.build`. Čísla 12 a 13 nesou ze snapshotu [Nastavení](#symbol-03f9a56de217be7b) a [Odhlásit se](#symbol-aabef1873e63b9bc) a identity se nepřejmenovávají. Nový callback proto dostal další volné číslo 14.

**Účel:** Obsluha klepnutí na řádek **Darovat data pro výzkum** v sekci Záznamy & data; vloží na zásobník větve Menu stránku darování dat.

**Vstupy a defaulty:** Bez explicitních parametrů; uzávěr zachytí `BuildContext` z `build`. Řádek je `MenuRow` s klíčem `menu_donation`, ikonou `Icons.volunteer_activism_outlined` a texty `f9DlazdiceNazev` a `f9DlazdicePodtitul`.

**Výsledek:** Výraz `context.push('/donation')` vrací `Future<T?>`; slot `MenuRow.onTap` jeho návrat nečeká ani nevyhodnocuje.

**Postup a větve:** Zavolá `context.push('/donation')`. Další sestavení předá routeru (`AppRouter.@builder:47`, `SYMBOL-d865980eb153b94b`, cíl `DarovaniPage`). Stav darování ani souhlas neověřuje.

**Možné účinky při volání:** Přidá `/donation` do větve Menu. Na cestách darování shell nezobrazí plovoucí plus (`bezFabuNaCeste`). Nic neukládá a darování nezapíná.

**Chyby a meze:** Bez vlastního catch, zámku a debounce; chyba routeru propaguje mimo callback. Globální redirect může místo cíle otevřít přihlášení nebo průvodce. Rychlé opakované klepnutí může založit více navigací. Existence řádku nedokládá funkčnost všech kroků darování.

**Volající a souvislosti:** `MenuRow` v [`_MenuPageState.build`](#symbol-cb02b232f1b0423b). Stejnou stránku otevírá i odkaz v Nastavení › Soukromí. Uživatelský postup popisuje [Darování dat pro výzkum](../../uzivatel/darovani-dat.md).

**Čas a souběh:** Synchronní zahájení push; navigace pokračuje asynchronně.

**Syntetické příklady — neprovedeno:**

- Přihlášený účet s dokončeným průvodcem: očekává se push `/donation`.
- Nepřihlášený stav: router smí přesměrovat na `/login`; callback sám dostupnost nepotvrzuje.

**Ověření:** statické čtení řádku 185 na HEAD a přesný otisk souboru; bez Flutter renderu, telefonu nebo vykonání callbacku.

<a id="symbol-8e0f7a1cf18a0a57"></a>
### `jmenoHlavickyMenu`

`SYMBOL-8e0f7a1cf18a0a57` · `function` · `mobile/lib/presentation/pages/menu/menu_page.dart:262` · rozsah 262–294 · `@visibleForTesting`

```dart
({String jmeno, String inicialy})? jmenoHlavickyMenu({String? jmeno, String? prijmeni, String? email})
```

**Účel:** Určí jméno a nejvýše dvě iniciály hlavičky Menu. Přednost má jméno a příjmení z profilu účtu, záložně část e-mailu před `@`.

**Vstupy a defaulty:** Tři pojmenované nepovinné řetězce `jmeno`, `prijmeni` a `email`; všechny mohou být `null`.

**Výsledek:** Záznam `({String jmeno, String inicialy})?`, nebo `null`, když není z čeho jméno sestavit. Hlavička pak zůstane u ikony osoby a textu `menuMyProfile`.

**Postup a větve:**

1. Z `jmeno` a `prijmeni` vezme v tomto pořadí oříznuté neprázdné části.
2. Je-li aspoň jedna, jméno je jejich spojení mezerou a iniciály první znak nejvýše dvou částí velkým písmenem.
3. Jinak při `null` nebo prázdném e-mailu vrátí `null`.
4. Jinak vezme část e-mailu před prvním `@`, rozdělí ji regexem `[._\-]+` a zahodí prázdné segmenty. Prázdný seznam vrátí jako `null`.
5. Ze segmentů složí jméno (první znak velký, zbytek beze změny, spojeno mezerou) a iniciály z prvních dvou segmentů.

Čtyři anonymní lambdy (`map`, `where`, `map`, `map`) nemají vlastní identitu. Odpovídají dřívějším callbackům `_load` výše, které v současném kódu repozitáře v `_load` už nejsou.

**Možné účinky při volání:** Žádné; jde o čistou funkci.

**Chyby a meze:** Pro běžné řetězce nevyhazuje, protože všechny části jsou neprázdné. Velké písmeno dostane jen první UTF-16 znak (`toUpperCase` bez locale). Samotné příjmení dá jednu iniciálu. Lokální část složená jen z oddělovačů už nevytvoří prázdný text, ale `null`.

**Volající a souvislosti:** [`_ProfileHeaderCardState._load`](#symbol-f4bf20d716778058); projektový test run5 (dokumentací nespuštěn). Jméno se zadává na stránce [Účet a data](../../uzivatel/ucet-a-data.md).

**Čas a souběh:** Synchronní; žádný sdílený stav.

**Syntetické příklady — neprovedeno:**

- `jmeno: 'Jan'`, `prijmeni: 'Novák'`, `email: 'navod.novy@example.invalid'` → `Jan Novák` / `JN`.
- `jmeno: '  '`, `prijmeni: null`, `email: 'jane.doe@example.invalid'` → `Jane Doe` / `JD`.
- `jmeno: null`, `prijmeni: 'Novák'`, `email: null` → `Novák` / `N`.
- `jmeno: null`, `prijmeni: null`, `email: '---@example.invalid'` → `null`.

**Ověření:** statické čtení zdroje na revizi HEAD a přesný otisk rozsahu; bez Flutter renderu, telefonu nebo vykonání funkce.

**Konec seznamu nad „+“ (N9):** [`_MenuPageState.build`](#symbol-cb02b232f1b0423b) v současném kódu repozitáře obalí seznam do `Padding` s klíčem `menu_nad_fab` a spodním odsazením `kPresahFabu` (31). Výřez seznamu tak končí nad přesahem „+“ a pod tlačítkem v klidové poloze neleží žádný řádek. Vnitřní spodní padding seznamu je 16 + spodní systémový inset. Z Menu se nic neubírá.

## Vazba na modul

Všech 34 karet patří do lokálního modulu `mobile-menu-hub`. Navigační callbacky jsou rozhraním k již dokumentovaným cílovým modulům; nejsou jejich druhou implementací. Publikační mapa a keyed návrhy registrů jsou součástí pracovního balíčku.



<a id="ns-1-horni-ikona-nastaveni"></a>
## NS-1: horní ikona Nastavení

<a id="symbol-151af195314b150a"></a>
### `_MenuPageState.build.@onPressed:1`

`SYMBOL-151af195314b150a` · `callback` · `mobile/lib/presentation/pages/menu/menu_page.dart:74` · rozsah 74–74

```dart
() => context.push('/settings')
```

Jde o anonymní roli v konkrétním místě volání, nikoli o pojmenovanou deklaraci nové veřejné funkce.

**Účel:** Otevře Nastavení horní ikonou ozubeného kola v AppBar Menu.

**Vstupy a defaulty:** Bez explicitních parametrů; uzavírá BuildContext z Menu build. Tlačítko má key menu_appbar_settings a lokalizovaný tooltip settingsTitle.

**Výsledek:** Požadavek routeru push /settings; vrácený Future není v této obsluze awaitován.

**Postup a větve:** Při stisku zavolá stejný /settings cíl jako stávající řádek Nastavení v sekci Aplikace. Nevytváří novou cestu routeru.

**Možné účinky při volání:** Navigace až po stisku; build pouze vytvoří callback. Nemění nastavení ani stav účtu.

**Chyby a meze:** Bez vlastního catch, zámku, debounce či nového mounted guardu. Existence tlačítka nedokládá funkčnost všech prvků cílové obrazovky.

**Volající a souvislosti:** IconButton actions v _MenuPageState.build; aktuální GoRoute /settings vytváří SettingsPage.

**Čas a souběh:** Synchronní zahájení push; systémový návrat se řídí stávajícím zásobníkem routeru.

**Ověření:** současný zdrojový rozsah a byte pin; bez nového Flutter renderu, telefonu nebo vykonání metody.

Stejný cíl má [původní řádek Nastavení](#symbol-03f9a56de217be7b); zůstává součástí Menu.
