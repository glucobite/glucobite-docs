# Diagnostická stránka: stav a sestavení obrazovky

Tato reference vysvětluje, jak se již popsané akce Debugu skládají do jedné stránky. [Technický průchod](../../technika/debug-state-a-sestaveni.md) propojuje vznik State, načítání a aktualizace UI. Nejde o nový výklad všech algoritmů driverů nebo o provedený test zařízení.

Zdroj je `mobile/lib/presentation/pages/debug/debug_page.dart`, ruční integrační čtení dne 5. listopadu 2026. Vlastní části jsou deklarace, pole, widgetová konstrukce, podmínky a přímá necallbacková volání. Dříve přijaté obsluhy mají vlastní reference a byly převzaty při shodném celém zdrojovém otisku. Pevné identifikační hinty se do příručky nepřebírají.

<a id="symbol-539b9a561ed7871e"></a>

## Stav jedné instance: `_DebugPageState`

Identita: `SYMBOL-539b9a561ed7871e`. Deklarace: `class _DebugPageState extends State<DebugPage>`. Fyzické hranice: 40–2018. Vlastní explicitní konstruktor není deklarovaný; [DebugPage.createState](debug-pocty-sync-export.md#symbol-ef1ae7671e4ab88b) vytvoří nový stav. Tím se nepotvrzuje připojení zařízení ani dostupnost účtu.

### Pole a jejich výchozí stav

Třída má 40 instančních polí a jeden statický kanál. Nula je zde počáteční hodnota pole, nikoli potvrzený počet řádků v DB. `null` u služby či driveru znamená chybějící instanci; nenulová instance sama není důkaz připojení. Čtyři `final` controllery vznikají výrazem `TextEditingController()`; jejich názvy a výchozí konstrukce nejsou skutečné přihlašovací údaje.

| Pole | Typ | Deklarovaný počátek | Úloha |
|---|---|---|---|
| `_isSyncing` | `bool` | `false` | Vypíná synchronizační tlačítko a řídí jeho popisek/spinner. |
| `_mealEventsCount` | `int` | `0` | Snapshot počtu meal_events. |
| `_mealsCount` | `int` | `0` | Snapshot počtu meals. |
| `_categoriesCount` | `int` | `0` | Snapshot počtu meal_categories. |
| `_syncQueueCount` | `int` | `0` | Snapshot fronty v Sync i Local DB. |
| `_deadCount` | `int` | `0` | Snapshot dead-letter položek; kladná hodnota obarví počet chybovou barvou. |
| `_glucoseCount` | `int` | `0` | Snapshot počtu glucose_readings. |
| `_insulinCount` | `int` | `0` | Snapshot počtu insulin_doses. |
| `_loaded` | `bool` | `false` | Přepíná celý obsah mezi spinnerem a seznamem. |
| `_lastSyncResult` | `String` | `empty` | Výsledková karta pouze při neprázdném textu. |
| `_lastSyncError` | `String` | `empty` | Chybová karta pouze při neprázdném textu. |
| `_syncOutcomeInfo` | `String` | `empty` | Souhrn domén pod synchronizací pouze při neprázdném textu. |
| `_nfcScanResult` | `String` | `empty` | Výsledková NFC karta. |
| `_wasLoggedIn` | `bool` | `false` | Prezentační příznak Biometric Auth. |
| `_biometricEnabled` | `bool` | `false` | Prezentační biometrický příznak. |
| `_hasCredentials` | `bool` | `false` | Prezentační příznak přítomnosti credential páru. |
| `_lastScannedPenId` | `String?` | `implicit null` | Zobrazení tlačítka fyzického mazání a jeho popisku. |
| `_accountIdController` | `TextEditingController` | `TextEditingController()` | Místní text override AccountId; prázdný text a jeho zpracování patří přijatému NFC helperu. |
| `_selectedSensor` | `SensorType` | `SensorType.freestyleLibre2Plus` | Lokální počáteční výběr dropdownu a přehled deklarovaných schopností. |
| `_selectedPen` | `PenType` | `PenType.novoPen6` | Lokální počáteční výběr dropdownu a deklarované vlastnosti. |
| `_bleDriver` | `Libre3BleDriver?` | `implicit null` | Nullable receiver instance Libre3 pro přijaté metody. |
| `_isBleRunning` | `bool` | `false` | Libre3 Connect/Disconnect a stavový řádek. |
| `_bleStatus` | `String` | `Idle` | Libre3 stavový popisek. |
| `_bleScanResult` | `String` | `empty` | Libre3 logová karta. |
| `_bleNotifCount` | `int` | `0` | Počet notifikací; kladný počet řídí zelenou barvu, ne validitu glukózy. |
| `_l2pBleDriver` | `Libre2PlusBleDriver?` | `implicit null` | Sdílený nullable driver pro guided i direct sekci. |
| `_l2pBleRunning` | `bool` | `false` | Sdílený běhový příznak guided i direct tlačítek. |
| `_l2pBleStatus` | `String` | `Idle` | Direct Connect popisek. |
| `_l2pBleLog` | `String` | `empty` | Sdílená logová karta L2P. |
| `_l2pGuideUid` | `String?` | `implicit null` | Zobrazené UID průvodce; skutečná hodnota zde nebyla čtena. |
| `_l2pGuideMac` | `String?` | `implicit null` | Zobrazená MAC a brána ručního vstupu/připojení. |
| `_l2pGuidePatchInfo` | `String?` | `implicit null` | Stav přijatého NFC průvodce; v tomto build není přímo zobrazen. |
| `_l2pGuideStatus` | `String` | `empty` | Průvodcovský text; znak úspěchu řídí barvu textu. |
| `_l2pGuideScanning` | `bool` | `false` | Průvodcovský scan popisek/spinner; povolení callbacku je samostatná přijatá karta. |
| `_l2pMacController` | `TextEditingController` | `TextEditingController()` | Ruční MAC vstup při null MAC. |
| `_lluService` | `LibreLinkUpService?` | `implicit null` | Login/logout a zelená barva podle service.isConnected. |
| `_lluStatus` | `String` | `Not connected` | LLU popisek a stavový řádek. |
| `_lluLog` | `String` | `empty` | LLU logová karta. |
| `_lluEmailController` | `TextEditingController` | `TextEditingController()` | Email textového pole; vlastní hodnoty nejsou evidencí čteny. |
| `_lluPasswordController` | `TextEditingController` | `TextEditingController()` | Heslové pole s obscureText; skutečné heslo nebylo čteno. |
| `_utilChannel` | `MethodChannel` | `static const MethodChannel(...)` | Statický kanál použitý přijatým exportem; samotná deklarace neprovádí platformní volání. |

### Vznik, změny a zánik

Přijatý [initState a dispose](debug-librelinkup-a-zivotnost.md) stanoví přesné pořadí. Start zahájí `_loadCounts` a `_lluLoadSavedCredentials` bez společného čekání. Načtení počtů a předvyplnění LLU controllerů proto nejsou jediná dokončená atomická fáze. `_loaded` neoznačuje dokončení všech operací; je to příznak používaný pro hlavní seznam.

Přijaté [načtení a synchronizace](debug-pocty-sync-export.md) pracují se snapshoty různých okamžiků. Čísla v kartách nejsou nově přidaný reaktivní DB přehled. Chyba načítání může ponechat `_loaded=false` a spinner; tato třída nepřidává společnou chybovou obálku.

`dispose` podle svého přijatého kontraktu postupně ruší čtyři controllery, službu a driver a zahajuje další odpojení. Nový integrační výklad nepřidává čekání na všechny budoucí operace, zrušení každého callbacku nebo garanci, že synchronní chyba nezastaví následující krok. Statický `_utilChannel` typu `MethodChannel` slouží přijatému exportu; samotná deklarace neposílá platformní zprávu.

### Sdílený stav a meze

Guided i direct L2P oblast čtou stejný `_l2pBleDriver`, `_l2pBleRunning`, stav a log. Změna z jedné oblasti se tedy může promítnout do druhé. Lokální výběr `_selectedSensor` a `_selectedPen` zajišťují přijaté [volby diagnostiky](debug-opravneni-a-mistni-volby.md); jejich prezentační vlastnosti nejsou samostatné přepojení všech diagnostických driverů.

Třída nepřidává společný zámek, account-generation token nebo transakci všech operací. Jednotlivý `mounted` guard není potvrzení identity stále stejného driveru či účtu. Konkrétní chyby, timeouty a vedlejší účinky zůstávají v individuálních kartách.

<a id="symbol-a7c8b561b9b49dd2"></a>

## Sestavení: `_DebugPageState.build`

Identita: `SYMBOL-a7c8b561b9b49dd2`. Signatura: `Widget build(BuildContext context)`. Fyzický rozsah s anotací `@override`: 1106–2017. Metoda není `async`. `BuildContext` poskytuje lokalizaci a Theme; dalšími vstupy jsou aktuální pole State a přímý lookup `SyncService` pro stream.

Nejprve vyhodnotí `AppLocalizations.of(context)!` a `Theme.of(context)`. Vrátí `Scaffold` s `AppBar` a `SafeArea`. Při `_loaded=false` je tělem jen `Center` s `CircularProgressIndicator`; při `true` vznikne `ListView` s uvedenými widgety. Build zde nezahajuje nové `_loadCounts` a nepotvrzuje, že všechny pozdější akce budou úspěšné.

### Pořadí a podmínky sekcí

| Rozsah | Sekce | Vlastní integrační chování | Přijaté podrobnosti |
|---|---|---|---|
| 1119–1130 | Informace aplikace | AppBuildInfo.display a text Debug/Release z AppConfig.isDebugMode; nejde o důkaz konkrétního nainstalovaného artefaktu. | [Reference](debug-pocty-sync-export.md) |
| 1132–1144 | Samostatná diagnostika | Odkaz do jiné stránky /diagnostics, nikoli její implementace. | [Reference](debug-pocty-sync-export.md) |
| 1146–1202 | Notifikace a oprávnění | Tři přijaté obsluhy; viditelné položky samy neprokazují úspěšné oprávnění nebo doručení. | [Reference](debug-opravneni-a-mistni-volby.md) |
| 1204–1218 | Flags a biometrie | Compile flags jsou read-only hodnoty AppConfig; biometric příznaky jsou snapshoty. Žádné přepojení služby se z těchto _FlagTile neprovádí. | [Reference](debug-pocty-sync-export.md) |
| 1220–1343 | Synchronizace | Busy řídí tlačítko a spinner; samostatné řetězce výsledku/chyby/souhrnu se ukazují pouze při isNotEmpty; dead count má error barvu při >0. | [Reference](debug-pocty-sync-export.md) |
| 1345–1426 | Výběr zařízení | Lokální dropdowny a deklarované supportsNfc/supportsBle/manufacturer. Ostatní diagnostické sekce se zde podle výběru neschovávají. | [Reference](debug-opravneni-a-mistni-volby.md) |
| 1429–1536 | NFC Spike | Controller AccountId a osm přijatých akcí; výsledková karta při neprázdném _nfcScanResult. Pevný hint se zde neopisuje. | [Reference](debug-nfc-ble-tlacitka.md) |
| 1537–1612 | Libre3 BLE | Connect při !running, Disconnect jen při running; stavový řádek při running nebo notifCount>0, zelený při notifCount>0. Log při neprázdném textu. | [Reference](debug-nfc-ble-tlacitka.md) |
| 1614–1727 | Guided L2P | Nullable UID/MAC s čekacími texty, ruční MAC při null; status zelený podle obsaženého znaku úspěchu. Připojení a handshaky mají vlastní rozdílné gates. | [Reference](debug-nfc-ble-tlacitka.md) |
| 1730–1848 | Direct L2P | Sdílí driver/running s guided. Handshake tlačítka vyžadují jen running; offline tlačítko nemá dodatečný místní gate. Packetový text i zelená jsou oddělené podmínky. | [Reference](debug-prime-pristrojove-akce.md) |
| 1850–1941 | LibreLinkUp | Email controller, password controller s obscureText; login/logout podle isLoggedIn, status barva podle isConnected, log při isNotEmpty. | [Reference](debug-llu-prihlasovaci-tlacitka.md) |
| 1943–1955 | Mazání dávek pera | Tlačítko pouze při non-null posledním ID; popisek jej přímo interpoluje. Vlastní ochrany a účinky patří přijatému helperu. | [Reference](debug-prime-pristrojove-akce.md) |
| 1957–1987 | Sync Log | Přijatý builder/map mají vlastní časové a obsahové meze; samotný komentář last20 není nový důkaz query. | [Reference](debug-pocty-sync-export.md) |
| 1989–2000 | Export | Přijatý caller exportního helperu; sestavení tlačítka export nespustí. | [Reference](debug-pocty-sync-export.md) |
| 2002–2009 | Lokální DB | Šest _CountTile z uložených snapshotů; bez watch streamu těchto tabulek v tomto build. | [Reference](debug-pocty-sync-export.md) |

### Různé brány neznamenají totéž

- Guided připojení vyžaduje nenulovou hodnotu ve smyslu `_l2pGuideMac != null` a neběžící L2P. Tato podmínka sama nekontroluje validitu textu MAC. Ruční MAC pole se zobrazuje jen při `null`; jeho přijatý callback má vlastní pravidla.
- Guided A1/AES tlačítka vyžadují `_l2pBleRunning` a `isConnected == true`. Direct A1/AES tlačítka v jiné sekci používají pouze `_l2pBleRunning`. UI brána v žádné z těchto podmínek neověřuje UID; příslušné odmítnutí chybějícího UID patří rodičům a samostatným dvěma obsluhám.
- Libre3 stavový řádek zůstane viditelný při `_bleNotifCount > 0` i po skončení běhového příznaku. Zelená znamená jen kladný počet, nikoli aktuální glykémii nebo úspěšné dešifrování.
- Průvodcovský stav je zelený, pokud jeho text obsahuje znak `✅`. Jde o test textu, nikoli nezávislé ověření protokolu.

### Přímá packetová diagnostika při sestavení

Je-li `_l2pBleDriver` nenulový a alespoň jeden ze seznamů `f002Packets` či `assembledPackets` neprázdný, vyhodnotí se na řádku 1811 přímo `analyzeF002Packets()` uvnitř textu. Není to callback tlačítka. Přijatý [analyzer](libre2plus-ble-fragmenty-a-lab.md#symbol-6a41bc6000d95344) jen čte již existující seznamy a vrací diagnostický `String`; neprovádí nové měření glykémie.

Podmínka zobrazení a barva jsou různé: zelená se řídí jen `f002Packets.length > 1`. Je-li raw seznam prázdný, ale assembled není, text se může zobrazit, přičemž přijatý analyzer vrátí `No fragments`. Historie může přežívat relace; zde nevzniká důkaz čerstvosti, klinického trendu nebo úspěšného handshake.

### LLU, výsledky a citlivé texty

Email a heslo mají samostatné controllery; heslové pole má `obscureText: true`. Login/logout a popisek tlačítka se rozhodují podle `isLoggedIn`, zatímco zelená barva statusu čte samostatně `isConnected`. `null` služba skryje statusřádek a nechá dostupný login podle přijaté UI obsluhy. Není zde nová jednotná brána dokončení všech asynchronních kroků.

Výsledkové a logové karty přímo předávají uložené řetězce do `Text`. Tento build nepřidává společnou redakční funkci před všechny logy. Vizuální skrytí hesla v `TextField` samo neanonymizuje diagnostické texty; případné upstream maskování se řídí jednotlivými přijatými službami. Žádné skutečné hodnoty těchto polí nebyly kvůli dokumentaci čteny.

### Chyby, dostupnost a životní cyklus

Build nemá vlastní `try/catch` pro chybějící lokalizaci nebo nepřipravený DI lookup. Null assertion u lokalizace může selhat ještě před loading větví; není tu samostatná konstrukční chybová karta. Samotné sestavení tlačítka jeho callback nevykoná. UI enable podmínka platí v okamžiku sestavení a není atomickou zárukou celé delegované asynchronní operace.

Přímá route `/debug` je v routeru bráněna přes `kDebugMode`; vstup z nastavení je také jen v debug režimu a po sedmi klepnutích na verzi. Jiná stránka `/diagnostics` má vlastní význam. Samotný State ani tento build nezajišťují nové ověření přihlášení či všech globálních router pravidel. Zdrojová route není důkaz konkrétní instalace.

## Přesné meze integračního výkladu

Ve zdrojové hranici bylo 146 přijatých významových záznamů tohoto souboru, z toho 134 potomků State; ostatní zahrnují konfiguraci DebugPage a sousední prezentační widgety. Vlastní nové čtení pokrývá scaffold a pole, zatímco přijatá těla byla převzata přes konkrétní piny. Chrání se pevné hinty a další označené řádky. Nejde o novou úplnou extrakci všech vnořených closure, přijetí libovolného budoucího callbacku nebo další kryptografické či klinické schválení. Oba UID-null callbacky byly následně samostatně přijaty; [jejich vlastní reference](debug-handshake-chybejici-uid.md) dokládá tento oddělený rozsah. Před přidáním této integrační dvojice tak soubor obsahoval 148 přijatých záznamů; původních 146 a 134 potomků State výše je historická source-first hranice, nikoli nový úplný inventář všech closure.

## Ruční příklady — NOT_EXECUTED

**DBGC2-STATE01: Nový State.** 40 instance polí mají deklarované defaulty; čtyři controllery vznikají konstruktorovým výrazem, služby a drivery jsou nullable. State sám není doklad přihlášení či zařízení.

**DBGC2-STATE02: initState.** Dva již přijaté asynchronní starty nemají společné čekání; build může zůstat ve loading větvi podle výsledku counts, nikoli podle načtení LLU credential controllerů.

**DBGC2-STATE03: dispose.** Použije se přijaté postupné rušení; tento integrační kontrakt nepřidává await-all nebo cancellation generaci.

**DBGC2-BUILD01: _loaded=false.** Po získání lokalizace/theme vznikne spinner, nikoli seznam sekcí; žádné nové načítání není z této větve zahájeno.

**DBGC2-BUILD02: _deadCount>0 /0.** Počet je chybovou barvou jen při kladné hodnotě; nula onSurface. Je to prezentační podmínka.

**DBGC2-BUILD03: prázdné a neprázdné logové řetězce.** Každá karta se zobrazí pouze při svém isNotEmpty, bez společné vlastní maskovací funkce.

**DBGC2-BUILD04: změna dropdownu.** Využije přijaté lokální callbacks; nový widgetový přehled deklarovaných flagů neprokazuje přepojení driveru ani funkčnost senzoru.

**DBGC2-BUILD05: _isBleRunning=false, notifCount>0.** Stavový řádek Libre3 zůstane viditelný a zelený i bez běhového příznaku; není to klinická validace.

**DBGC2-BUILD06: MAC null, driver connected, guide UID null.** Ruční MAC vstup je viditelný; guided handshake gate neověřuje UID, samostatná UID-null větev patří rodiči a novým UID2 jednotkám.

**DBGC2-BUILD07: f002 raw prázdné, assembled neprázdné.** Analyzující text se zobrazí, neboť stačí jeden z obou seznamů; přijatý analyzer ovšem začíná kontrolou raw fragments a může vrátit No fragments. Zelená závisí jen na raw délce>1.

**DBGC2-BUILD08: LLU service null / loggedIn true / connected false.** Bez service není LLU statusřádek, login je dostupný. LoggedIn true přepne tlačítka, ale zelená statusu samostatně vyžaduje isConnected.

**DBGC2-BUILD09: lastScannedPenId null / nonnull.** Tlačítko mazání je skryté / zobrazené; jeho zobrazení není nové povolení přijatého destruktivního helperu.

**DBGC2-BUILD10: nepřipravená lokalizace či DI.** Build má null assertion a přímý service lookup, bez vlastního catch. Není definována vlastní chybová karta pro konstrukční výjimku.

**DBGC2-BUILD11: opakovaný build s historií packetů.** Pokud je podmínka splněna, přímé read-only analyzeF002Packets se vyhodnotí při sestavení textu, nikoli až stisknutím tlačítka.

**DBGC2-BUILD12: celý State/build má dva významy.** Integrace neslouží jako automatické uzavření nových callback identit, chráněných literálů, runtime testu nebo všech aplikačních pravidel.

