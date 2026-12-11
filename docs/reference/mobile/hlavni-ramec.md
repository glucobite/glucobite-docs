# Hlavní rámec: životní cyklus, navigace, Zpět a čekající notifikace

[Reference](../README.md) · [Společný rámec](../../technika/hlavni-ramec-a-akce.md) · [Rychlé akce](../../technika/nabidka-akci.md)

27 nově popsaných definic současného MainScaffold. Spolu se čtyřmi dřívějšími kartami přihlášení a otevření nabídky je úplný současný inventář 31 definic dohledatelný. Tyto nové lifecycle/navigační symboly jsou převzaté proti zdroji; nový Flutter nebo systémový průchod zde nebyl vykonán.

Revize `7542ac8a` (31. října 2026, jen v kódu repozitáře) přidala metodu `_onZmenaPasma` a pole `_tzDialogOtevreny` pro [upozornění na změnu časového pásma](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma) a změnila `initState`, jeho post-frame callback, `dispose` a návrat do popředí; inventář měl 32 definic.

RUN10 (`e430febf5`, 13. listopadu 2026, jen v kódu repozitáře) přidal pole [`MainScaffold.bezFabu`](#symbol-f10eafdba2c6d75f): na obrazovkách darování dat (`/donation…`) rámec nezobrazí plovoucí plus, protože zakrývalo tlačítka průvodce. Změnil se konstruktor a `build`; inventář má 33 definic. Pozice všech karet odpovídají HEAD `087d726fa`; karty s nezměněným tělem mají jen novou pozici.

## Modul `mobile/lib/presentation/widgets/main_scaffold.dart`

<a id="symbol-2217c0aa07642393"></a>
### `MainScaffold`

**ID:** `SYMBOL-2217c0aa07642393` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:29`

```dart
class MainScaffold
```

Tvoří společný přihlášený rámec čtyř hlavních záložek a nabídky rychlých akcí.

**Vstupy, výsledek, účinky a meze:** StatefulWidget vlastní vložený StatefulNavigationShell, nikoli jeho jednotlivé větvové navigátory, a od RUN10 i příznak `bezFabu` (bez plovoucího plus na obrazovkách darování). Stav rámce obsluhuje návrat z pozadí, čekající klepnutí na notifikaci, obnovu IOB parametrů a systémové Zpět. Samotná konstrukce nepočítá dávku ani nespouští CGM alarm. Nově je třída referenčně převzatá ze zdroje, bez nového Flutter lifecycle běhu.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-f10eafdba2c6d75f"></a>
### `MainScaffold.bezFabu`

**ID:** `SYMBOL-f10eafdba2c6d75f` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:37`

```dart
final bool bezFabu
```

Příznak, že rámec na obrazovkách darování dat nezobrazí plovoucí plus.

**Vstupy, výsledek, účinky a meze:** Finální bool z volitelného parametru konstruktoru, výchozí false. Router ho nastaví přes `bezFabuNaCeste(state.uri.path)` a `_MainScaffoldState.build` při true dá `floatingActionButton: null`. Spodní lišta se čtyřmi záložkami i její střední mezera zůstávají. Pole nic nevaliduje a nemá vedlejší účinky; alarmů ani výpočtu dávky se netýká.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-3f3e151b0f90fdc7"></a>
### `MainScaffold.new`

**ID:** `SYMBOL-3f3e151b0f90fdc7` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:41`

```dart
const MainScaffold({
    super.key,
    required this.navigationShell,
    this.bezFabu = false,
  })
```

Uloží již vytvořený navigační shell a příznak bez plovoucího plus do hlavního rámce.

**Vstupy, výsledek, účinky a meze:** Const konstruktor přijímá povinný StatefulNavigationShell, volitelný `bezFabu` (výchozí `false`) a volitelný Key. Hodnotu `bezFabu` počítá router přes `bezFabuNaCeste`. Neprovádí přihlášení, registraci tras ani síťový požadavek; tyto kroky mají své vlastníky.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-285378f541392147"></a>
### `MainScaffold.createState`

**ID:** `SYMBOL-285378f541392147` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:47`

```dart
State<MainScaffold> createState()
```

Vytvoří životní stav společného rámce.

**Vstupy, výsledek, účinky a meze:** Vrací nový _MainScaffoldState. Časovač a listenery založí až jeho initState; toto není další registrace trasy ani vytvoření účtu.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-bd4f582508cb9f19"></a>
### `_MainScaffoldState`

**ID:** `SYMBOL-bd4f582508cb9f19` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:51`

```dart
class _MainScaffoldState
```

Spojuje životní cyklus rámce s notifikacemi, periodickou obnovou parametrů, upozorněním na změnu pásma a navigací.

**Vstupy, výsledek, účinky a meze:** Drží _notifBusy, _tzDialogOtevreny a nullable patnáctiminutový Timer; statický _lastBackPress sdílí instance v procesu a dispose jej neresetuje. Widget shell a context patří Flutteru. Místní guardy serializují obsluhu čekajícího klepnutí a dialogu změny pásma v jednom stavu; nejsou zámkem jiného procesu či celé alarmové cesty.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-e8d469329aa7c5f4"></a>
### `_MainScaffoldState._onTabTapped`

**ID:** `SYMBOL-e8d469329aa7c5f4` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:53`

```dart
void _onTabTapped(int index)
```

Předá změnu spodní záložky společnému navigačnímu pravidlu.

**Vstupy, výsledek, účinky a meze:** Dostává index a deleguje TabNavigace.onTabTapped(shell,index,branchNavigatorKeys). Sám neověřuje rozsah indexu a neposouvá shell přímo. Výsledek je vedlejší účinek delegované navigace; pravidla kořene Menu a opakované volby mají vlastní výklad.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-fb09255ca2be9d48"></a>
### `_MainScaffoldState.initState`

**ID:** `SYMBOL-fb09255ca2be9d48` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:90`

```dart
void initState()
```

Při připojení rámce přihlásí pozorovatele a připraví obnovu parametrů, čekající notifikaci a upozornění na změnu pásma.

**Vstupy, výsledek, účinky a meze:** Po super.initState přidá WidgetsBindingObserver, bez čekání požádá IobParametryService o obnovu, vytvoří Timer.periodic 15 min, přidá pendingOpenSignal listener, listener TimezoneSyncService.cekajiciZmena (_onZmenaPasma) a post-frame callback. Není zde lokální try kolem celé sekvence; ochranu jednotlivých závislostí nelze odvozovat jen z komentáře. Tato dokumentace metodu nespouští, aby nezaložila skutečný časovač ani služby.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-dd8a11bcec177e73"></a>
### `_MainScaffoldState.initState.@periodic:1`

**ID:** `SYMBOL-dd8a11bcec177e73` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:100`

```dart
(_)
```

Pravidelně požádá službu IOB parametrů, aby podle vlastních mezí zvážila obnovu.

**Vstupy, výsledek, účinky a meze:** Callback každých 15min volá unawaited(obnovKdyzTreba()). Nepředává léčebné číslo, není novým výpočtem IOB a nečeká na dokončení. Timer ruší dispose; skutečný síťový krok řídí služba.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-92fe74e000ff8674"></a>
### `_MainScaffoldState.initState.@addPostFrameCallback:1`

**ID:** `SYMBOL-92fe74e000ff8674` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:106`

```dart
(_)
```

Po prvním snímku vyzvedne spuštění z oznámení, čekající klepnutí a čekající upozornění na změnu pásma.

**Vstupy, výsledek, účinky a meze:** Async callback postupně await captureLaunchDetails, _showPendingNotification a TimezoneSyncService.instance.nactiCekajiciZmenu, potom synchronně zavolá _onZmenaPasma. Dialog změny pásma tedy přichází až po zpracování notifikace. Nerozhoduje o alarmovém prahu. Výjimku první závislosti tento callback sám neobaluje; načtení upozornění nehází.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-b2e77d58d4836493"></a>
### `_MainScaffoldState._onZmenaPasma`

**ID:** `SYMBOL-b2e77d58d4836493` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:119`

```dart
void _onZmenaPasma()
```

Ukáže čekající upozornění na změnu pásma, nejvýš jeden dialog najednou.

**Vstupy, výsledek, účinky a meze:** Přečte TimezoneSyncService.cekajiciZmena.value. Při null, už otevřeném dialogu (_tzDialogOtevreny) nebo odpojeném stavu nic neudělá. Jinak synchronně nastaví _tzDialogOtevreny a bez čekání spustí async blok: ukazUpozorneniNaZmenuPasma(context, zmena, potvrd: TimezoneSyncService.instance.potvrdUpozorneni); chybu jen zaloguje; ve finally guard vrátí. Zavření bez „Rozumím“ nic nepotvrdí a signál zůstává, takže se dialog nabídne při dalším návratu do popředí nebo novém spuštění. Nová změna během otevřeného dialogu se nezobrazí samostatně. Nemění poměry, nastavení dávky ani alarmy.

**Souvislosti:** [Upozornění na změnu pásma](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma), [dialog a služba](synchronizace-casoveho-pasma.md#dialog-zmeny-pasma) a [návod pro uživatele](../../uzivatel/zmena-casoveho-pasma.md). Služby se při dokumentování nespouštěly.

<a id="symbol-14dfde9de4b91990"></a>
### `_MainScaffoldState.dispose`

**ID:** `SYMBOL-14dfde9de4b91990` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:138`

```dart
void dispose()
```

Ukončí vlastní registrace a časovač při zániku rámce.

**Vstupy, výsledek, účinky a meze:** Zruší nullable Timer, odebere listener pendingOpenSignal, listener cekajiciZmena i lifecycle observer a pak volá super.dispose. Neukončuje sám background CGM službu, nemaže účty, čekající upozornění ani rozvržení plus. Dříve zahájené Future ani otevřený dialog tím automaticky nezruší.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-eed01ab60bd202cc"></a>
### `_MainScaffoldState._onPendingSignal`

**ID:** `SYMBOL-eed01ab60bd202cc` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:147`

```dart
void _onPendingSignal()
```

Zareaguje na oznámení o čekajícím klepnutí bez čekání emitenta.

**Vstupy, výsledek, účinky a meze:** Volá unawaited(_showPendingNotification()). Vlastní reentrance a chyby řeší cílová metoda; callback sám nečte prefs ani neotevírá druhý paralelní dialog.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-fadd837bb2f1d545"></a>
### `_MainScaffoldState.didChangeAppLifecycleState`

**ID:** `SYMBOL-fadd837bb2f1d545` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:151`

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

Po návratu do popředí zahájí obnovu čekající akce a provozních údajů a znovu nabídne nepotvrzené upozornění na změnu pásma.

**Vstupy, výsledek, účinky a meze:** Pouze pro resumed spouští bez čekání _showPendingNotification, refreshPermissionCacheForHeartbeat a TimezoneSyncService.syncOnResume, synchronně zavolá _onZmenaPasma a nakonec IobParametryService.priNavratuDoPopredi. _onZmenaPasma běží dřív, než syncOnResume dokončí; nová změna zjištěná tímto návratem přijde přes listener signálu. Nečeká na společnou transakci; služby vlastní své brzdy a chyby. Ostatní lifecycle stavy ignoruje. Zde nebyl proveden skutečný návrat telefonu ani síť.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-b41b9a63b59fc5c5"></a>
### `_MainScaffoldState._showPendingNotification`

**ID:** `SYMBOL-b41b9a63b59fc5c5` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:180`

```dart
Future<void> _showPendingNotification()
```

Vyzvedne jedno čekající klepnutí a buď otevře jeho cíl, nebo úplný text oznámení.

**Vstupy, výsledek, účinky a meze:** Synchronous guard _notifBusy se nastaví před prvním await. ConsumePendingTap proběhne před kontrolou mounted; zánik rámce tedy může přijít po spotřebování čekající položky. Target má přednost před entry a navede _otevritMistoZNotifikace bez čekání na zavření cílové stránky. Bez target a při entry otevře awaitovaný detailní dialog. Null tap/entry skončí. Běžné výjimky loguje a finally vždy odemkne guard. Není to vyhodnocení čerstvosti CGM ani potvrzení doručení zvuku.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-0b053183c60b2d68"></a>
### `_MainScaffoldState._otevritMistoZNotifikace`

**ID:** `SYMBOL-0b053183c60b2d68` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:206`

```dart
void _otevritMistoZNotifikace(NotifTapTarget target)
```

Přeloží známý cíl klepnutí na navigační akci.

**Vstupy, výsledek, účinky a meze:** ZapisDavky→/insulin-entry, nfcSken→showPenScanSheet, peroNaplin/peroJehla→/insulin-pens, prihlaseni→samostatná ověřující metoda. Každou Future spouští unawaited, aby _notifBusy nečekal na zavření formuláře. Nezadává dávku, neprovede NFC sken samo a nepředvyplňuje klinické číslo.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-f341733d8ad7e1f8"></a>
### `_MainScaffoldState._handleBack`

**ID:** `SYMBOL-f341733d8ad7e1f8` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:250`

```dart
Future<bool> _handleBack()
```

Rozhodne, zda systémové Zpět popne detail, přepne na Přehled, nebo propustí ukončení.

**Vstupy, výsledek, účinky a meze:** Nejprve se zeptá `TabNavigace.zpetNadKorenemZalozky` (RUN5-K9, je i ve vydaném APK 1.44.0+58): list, dialog nebo stránka na kořenovém navigátoru se zavře jako první a funkce vrátí true; detail ve větvi vrátí false a popne ho go_router; teprve když nad kořenem záložky nic není (null), pokračuje. Je-li stav po tomto await odpojený, vrátí true. Na kořeni jiné záložky oznámí změnu a goBranch(0), vrátí true. Na Přehledu druhý stisk s rozdílem<2s vrátí false; jinak uloží statický čas, nahradí snackBar zprávou na 2s a vrátí true. Rovnost 2s již není dvojstisk. Sama nevolá ukončení procesu. Používá DateTime.now, nikoli monotónní čas; tato větev byla nově jen přečtená.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-fcbd30f257653509"></a>
### `_MainScaffoldState._openActionSheet.@builder:1.@zavriList:1`

**ID:** `SYMBOL-fcbd30f257653509` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:340`

```dart
()
```

Uzavře právě otevřený modální list rychlých akcí.

**Vstupy, výsledek, účinky a meze:** Void callback volá Navigator.pop(ctx) s kontextem modalu. Nepopuje cílovou větev a sám neotevírá jinou stránku. Společná factory jej použije před každou z devíti akcí. Zdrojová vazba je ověřená, skutečný Navigator zde nebyl vykonán.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-074091df027ce28c"></a>
### `_MainScaffoldState._openActionSheet.@builder:1.@otevriHypo:1`

**ID:** `SYMBOL-074091df027ce28c` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:341`

```dart
()
```

Předá otevření rychlé pomoci do RescueDialog.

**Vstupy, výsledek, účinky a meze:** Vrací RescueDialog.show(context,cgmValue:null) s contextem hlavního rámce. Předchozí zavření zajišťuje factory. Nepředává novou či starou glykémii, nevytváří léčbu bez obsluhy dialogu a nepočítá dávku.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-679d9ee2d05667f1"></a>
### `_MainScaffoldState._openActionSheet.@builder:1.@otevriPero:1`

**ID:** `SYMBOL-679d9ee2d05667f1` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:343`

```dart
()
```

Předá otevření skenu existujícímu pomocníkovi pera.

**Vstupy, výsledek, účinky a meze:** Vrací showPenScanSheet(context). Neobsahuje nový NFC ovladač, dávku ani výběr pera; další životní cyklus a chyby patří pomocníkovi. Původní cílová akce je zachovaná přes injektovanou vazbu.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-ab31bf3daf26540a"></a>
### `_MainScaffoldState._openActionSheet.@builder:1.@otevriTrasu:1`

**ID:** `SYMBOL-ab31bf3daf26540a` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:344`

```dart
(trasa)
```

Otevře cestu vybranou společnou definicí dlaždice bez čekání na její zavření.

**Vstupy, výsledek, účinky a meze:** Přijímá String trasa a volá unawaited(context.push(trasa)). Sám ji nekontroluje proti seznamu; současná factory dodává sedm pevných známých cest. Není async potvrzením uložení či návratem dat z formuláře.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-98dd78a0fe34d8e6"></a>
### `_MainScaffoldState.build`

**ID:** `SYMBOL-98dd78a0fe34d8e6` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:364`

```dart
Widget build(BuildContext context)
```

Sestaví tělo navigačního shellu, spodní lištu a centrální tlačítko plus.

**Vstupy, výsledek, účinky a meze:** BackButtonListener navazuje _handleBack, Scaffold.body je předaný navigationShell. Při `widget.bezFabu` (router: obrazovky darování `/donation…`) je `floatingActionButton` null a plus se nezobrazí; jinak FAB volá _openActionSheet a obaluje jej fabMimoKlavesnici. Umístění `centerDocked` se nemění; spodní lišta dostává currentIndex, _onTabTapped a čtyři skutečné lokalizované názvy. Builder nepočítá CGM ani nepřipravuje databázovou transakci. Flutter render a safe-area rozměry nebyly při tvorbě dokumentace nově testovány.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-ee6339681da3b65b"></a>
### `V3NavBar`

**ID:** `SYMBOL-ee6339681da3b65b` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:402`

```dart
class V3NavBar
```

Vykresluje čtyři hlavní záložky s mezerou uprostřed pro plus.

**Vstupy, výsledek, účinky a meze:** StatelessWidget přijímá currentIndex, callback indexu a labels. Pevné seznamy ikon mají čtyři prvky, aktivní styl používá akcent. Třída nepřepíná shell sama a nespravuje vlastní stav. Vstupní labels musí obsahovat indexy 0–3; vlastní validace délky zde není.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-3a46156327e637fd"></a>
### `V3NavBar.new`

**ID:** `SYMBOL-3a46156327e637fd` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:407`

```dart
const V3NavBar({
    super.key,
    required this.currentIndex,
    required this.onTap,
    required this.labels,
  })
```

Uloží aktuální index, názvy a akci spodní navigace.

**Vstupy, výsledek, účinky a meze:** Const konstruktor má required currentIndex,onTap,labels a volitelný Key. Neprovádí volání onTap ani validaci počtu názvů.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-4540ca6b28d44b3c"></a>
### `V3NavBar.build`

**ID:** `SYMBOL-4540ca6b28d44b3c` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:431`

```dart
Widget build(BuildContext context)
```

Rozmístí čtyři položky a pevnou střední mezeru.

**Vstupy, výsledek, účinky a meze:** Vrací tematický Container s horním obrysem, SafeArea(top:false), výškou 64 a Row: index 0,1,mezera 76,index 2,3. Nejde o adaptivní přepočet počtu záložek. Hodnoty jsou logické pixely ze zdroje; render telefonu nebyl nově měřen.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-50e2bc0abb4fdba6"></a>
### `V3NavBar._item`

**ID:** `SYMBOL-50e2bc0abb4fdba6` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:457`

```dart
Widget _item(BuildContext context, int index)
```

Připraví jednu popsanou klepací položku se správnou aktivní ikonou.

**Vstupy, výsledek, účinky a meze:** Dostává context a index, porovná jej s currentIndex. Vybere aktivní/neaktivní pevnou ikonu, barvu akcentu nebo `gb.text3` z tématu, jeden řádek labels[index] s ellipsis a callback onTap(index). Vlastní životní cyklus a navigace jsou u rodiče. Chybný index či příliš krátké labels nezachytává.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-085fe6aec527873b"></a>
### `V3NavBar._item.@onTap:1`

**ID:** `SYMBOL-085fe6aec527873b` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:462`

```dart
()
```

Předá rodiči index konkrétní spodní záložky.

**Vstupy, výsledek, účinky a meze:** Uzavírá index z _item a synchronně zavolá onTap(index). Není zde automatický pop formuláře ani přímé goBranch; společné navigační pravidlo je až v rodiči.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-677e102fc9cea8b1"></a>
### `_Fab`

**ID:** `SYMBOL-677e102fc9cea8b1` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:492`

```dart
class _Fab
```

Vykresluje centrální tlačítko plus s dodanou obsluhou.

**Vstupy, výsledek, účinky a meze:** Soukromý StatelessWidget drží pouze VoidCallback. Jeho viditelnost při klávesnici určuje obal v MainScaffold, nikoli tento widget. Barva tlačítka je prezentační akcent, ne zdravotní hodnocení.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-b5f4fe25c8c1f0a5"></a>
### `_Fab.new`

**ID:** `SYMBOL-b5f4fe25c8c1f0a5` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:493`

```dart
const _Fab({required this.onPressed})
```

Uloží obsluhu klepnutí na centrální plus.

**Vstupy, výsledek, účinky a meze:** Const konstruktor přijímá required onPressed. Sám callback nespouští a nezískává preference.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

<a id="symbol-7424ee9b084f61df"></a>
### `_Fab.build`

**ID:** `SYMBOL-7424ee9b084f61df` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:497`

```dart
Widget build(BuildContext context)
```

Sestaví kruhové plus z barev aktuálního akcentu.

**Vstupy, výsledek, účinky a meze:** Container62×62 má kruhový přechod accentStrong→accentPress, obrys `gb.bg` z tématu šířky 4 a dva stíny. Material/InkWell předává onTap:onPressed. Ikona+ velikosti 30 je pro copper pevně0xFF231603, pro jiný akcent onAccent. Nevytváří navigaci navíc; kontrast a vykreslení nebyly při tvorbě dokumentace změřené.

**Souvislosti:** [Rámec a závislosti](../../technika/hlavni-ramec-a-akce.md) popisuje životní cyklus a vlastnictví; [nabídka plus](../../technika/nabidka-akci.md) má samostatný editor a ukládání. Služby se při dokumentování nespouštěly.

