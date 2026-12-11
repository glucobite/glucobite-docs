# V2 průvodce: pero, Nerušit a baterie

[Reference](../README.md) · [Navigace průvodce](pruvodce-navigace.md) · [Technický kontext](../../technika/pruvodce-navigace.md) · [První spuštění](../../uzivatel/prvni-spusteni.md) · [Správa per](../../uzivatel/sprava-inzulinovych-per.md)

Tato reference vysvětluje všech 67 vlastních tříd, konstruktorů, getterů, metod a callbacků tří kroků. Vychází z celého aktuálního zdroje a nezávislé kontroly jeho historie a návazností. **Ověření je proti kódu; aplikace, databáze, oprávnění, NFC ani telefon se při něm nespouštěly.** Příklady níže jsou ručně odvozené a NEPROVEDENÉ.

## Souvislosti a tok

`/wizard` podle compile-time `WIZARD_V2` vybere V2 (výchozí true) nebo starý průvodce. Registr vytvoří seznam kroků a vyfiltruje platformní podmínky. Baterie a Nerušit jsou na Androidu v části před hranicí „Dokončit teď“; udělení oprávnění však v těchto krocích není podmínkou dalšího postupu. Pero je nepovinné a neprovádí párování ani NFC sken.

- **Baterie:** čte dvě nezávislá oprávnění. Každá žádost vzniká až stiskem; po jejím dokončení se znovu čtou oba stavy. null znamená „stav se nepodařilo zjistit“. Tento State nemá lifecycle observer pro obecný návrat z nastavení.
- **Nerušit:** odděluje přání uživatele, systémový přístup a stav kanálu. Obnovení přes `AlarmDndService.refresh` může po guardech vytvořit kanál a zapisuje ID i most pro provozní tep; není jen čtecím dotazem. Návrat do aplikace vyvolá nové čtení. Zelená hodnota bypassu zde nezahrnuje `channelAudible` a neprokazuje slyšitelnost či doručení alarmu. [Podrobná správa DND](../../technika/alarm-dnd.md).
- **Pero:** načte již známé konfigurace. Pokud existují a penType je prázdné nebo none, předvyplní novopen6, aniž by ověřovalo fyzický model. Změna subtypu zapisuje celý seznam lokálně; tento zápis může vyvolat hook zálohy per. Vedle něj se provádí samostatné best-effort mapování podle názvu inzulínu na serveru. Selhání serveru lokální volbu nevrací. [Záloha per](../../technika/pera-zaloha-a-barvy.md).

## Jak číst jednotlivé karty

Descriptor kroku je oddělený od widgetu a jeho State. Metoda `build` jen vytvoří konfiguraci widgetů; jejich pozdější akce mají vlastní callbacky. `setState` vyvolá svoji closure synchronně a potom naplánuje přestavbu. `buildWhen` vrací bool, vnitřní `builder` vrací widget a `onTap` může zahájit asynchronní uložení. Tyto role se nesmějí slít v obecnou „tvorbu UI“.

Rozsahy níže zachovávají původní raw inventář, který může zahrnout komentář či anotaci. Čistý prototyp a zdrojový SHA jsou samostatné. Callbacky jsou původní identity, nikoli další duplicitně přičtené role. Pole a parametry v závěru se nepočítají jako funkce.

## Baterie a notifikace

<a id="symbol-c98460de41550ce0"></a>

### `BatteryStep`

**ID:** `SYMBOL-c98460de41550ce0` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 10–42.

```dart
class BatteryStep extends WizardStep
```

**Účel:** Popíše krok notifikací a výjimky baterie v registru V2.

**Vstupy:** Bez konfiguračních parametrů.

**Výsledek:** Descriptor kroku, nikoli jeho stavový widget.

**Postup a větve:** ID/title/build poskytuje shellu; showFor pouze Android; optional dědí false.

**Vedlejší účinky:** Samotný descriptor nemění oprávnění, pera ani úložiště.

**Chyby a meze:** Povinný blok neznamená vynucené udělení oprávnění; skutečné akce vykonává až tělo.

**Volající a návaznosti:** buildWizardV2Steps v registru WizardV2Page.

**Čas a souběh:** Descriptor je const; stav vzniká samostatně při připojení widgetu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-9db1bd92559527a1"></a>

### `BatteryStep.new`

**ID:** `SYMBOL-9db1bd92559527a1` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 28–28.

```dart
const BatteryStep()
```

**Účel:** Vytvoří descriptor kroku battery.

**Vstupy:** Bez konfiguračních parametrů.

**Výsledek:** BatteryStep.

**Postup a větve:** Const konstrukce bez pole.

**Vedlejší účinky:** Žádné I/O.

**Chyby a meze:** Neověřuje systém ani dostupnost integrace.

**Volající a návaznosti:** buildWizardV2Steps.

**Čas a souběh:** Synchronní konstrukce, bez await.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-6867e4bc13e2fcb6"></a>

### `BatteryStep.id`

**ID:** `SYMBOL-6867e4bc13e2fcb6` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 30–31.

```dart
String get id
```

**Účel:** Dodá stabilní identitu kroku battery.

**Vstupy:** Žádné explicitní vstupy.

**Výsledek:** Řetězec battery.

**Postup a větve:** Vrátí pevný literál.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není indexem, stavem dokončení ani názvem tlačítka.

**Volající a návaznosti:** WizardController pro progres a návrat ze shrnutí.

**Čas a souběh:** Synchronní getter, stejná hodnota po celý život descriptoru.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-1d0d9d74ec957387"></a>

### `BatteryStep.showFor`

**ID:** `SYMBOL-1d0d9d74ec957387` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 33–34.

```dart
bool showFor(WizardStepContext ctx)
```

**Účel:** Rozhodne o zařazení Android kroku do viditelného registru.

**Vstupy:** WizardStepContext.isAndroid.

**Výsledek:** bool ctx.isAndroid.

**Postup a větve:** Vrátí hodnotu platformního snapshotu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nezkoumá udělená oprávnění; false skryje celý krok.

**Volající a návaznosti:** Filtr where(s.showFor(ctx)) v buildWizardV2Steps.

**Čas a souběh:** Synchronně při sestavení seznamu, nikoli živý posluchač změn OS.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-b8fcb60805e1f5e4"></a>

### `BatteryStep.title`

**ID:** `SYMBOL-b8fcb60805e1f5e4` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 36–38.

```dart
String title(BuildContext context)
```

**Účel:** Vrátí lokalizovaný název kroku battery.

**Vstupy:** BuildContext s AppLocalizations.

**Výsledek:** String z wizardV2PermTitle.

**Postup a větve:** Vyhledá AppLocalizations.of(context)! a příslušný getter.

**Vedlejší účinky:** Žádný zápis ani vytvoření UI stromu.

**Chyby a meze:** Vyžaduje lokalizační delegate; není to callback pro udělení oprávnění.

**Volající a návaznosti:** Horní lišta shellu průvodce.

**Čas a souběh:** Synchronně při stavbě shellu; nový jazyk se projeví při novém buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-87ad15e6ed13bc40"></a>

### `BatteryStep.build`

**ID:** `SYMBOL-87ad15e6ed13bc40` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 40–41.

```dart
Widget build(BuildContext context)
```

**Účel:** Vytvoří stavové tělo kroku battery.

**Vstupy:** BuildContext; žádná další vlastní data.

**Výsledek:** Widget _PermissionsBody.

**Postup a větve:** Vrátí _PermissionsBody const instanci.

**Vedlejší účinky:** Samo neprovádí žádost o oprávnění ani čtení per; následující initState těla může spustit načtení.

**Chyby a meze:** Není výsledkem systémové žádosti; chyby těla řeší jeho vlastní metody.

**Volající a návaznosti:** Shell staví aktuální kroky přes WizardStep.build.

**Čas a souběh:** Synchronní vytvoření konfigurace widgetu; lifecycle State spravuje Flutter.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-cab380666f5be2c5"></a>

### `_PermissionsBody`

**ID:** `SYMBOL-cab380666f5be2c5` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 44–49.

```dart
class _PermissionsBody extends StatefulWidget
```

**Účel:** Drží konfiguraci stavového těla battery.

**Vstupy:** Bez konfiguračních parametrů.

**Výsledek:** StatefulWidget pro notifikací a výjimky baterie.

**Postup a větve:** createState vrací vlastní stav.

**Vedlejší účinky:** Konstrukce sama nic nečte a nezapisuje.

**Chyby a meze:** Nezaměňovat descriptor kroku a jednu připojenou State instanci.

**Volající a návaznosti:** BatteryStep.build.

**Čas a souběh:** Životní cyklus určuje připojení do Flutter stromu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-e136d38a71387b28"></a>

### `_PermissionsBody.new`

**ID:** `SYMBOL-e136d38a71387b28` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 45–45.

```dart
const _PermissionsBody()
```

**Účel:** Vytvoří konfiguraci widgetu _PermissionsBody.

**Vstupy:** Bez konfiguračních parametrů.

**Výsledek:** _PermissionsBody.

**Postup a větve:** Pouze const inicializace.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nespouští initState ani systémový dialog při samotném volání konstruktoru.

**Volající a návaznosti:** BatteryStep.build.

**Čas a souběh:** Synchronně; State vznikne později.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-ea062b39a7610b6c"></a>

### `_PermissionsBody.createState`

**ID:** `SYMBOL-ea062b39a7610b6c` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 47–48.

```dart
State<_PermissionsBody> createState()
```

**Účel:** Založí samostatný stav těla battery.

**Vstupy:** Konfigurace tohoto widgetu.

**Výsledek:** Nová _PermissionsBodyState.

**Postup a větve:** Přímá konstrukce State bez argumentů.

**Vedlejší účinky:** Nový objekt v paměti, žádné HTTP/prefs oprávnění.

**Chyby a meze:** Není factory service ani načítání uloženého stavu.

**Volající a návaznosti:** Flutter StatefulElement při připojení.

**Čas a souběh:** Synchronně před initState dané instance.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-572df3fc4701ca5e"></a>

### `_PermissionsBodyState`

**ID:** `SYMBOL-572df3fc4701ca5e` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 51–172.

```dart
class _PermissionsBodyState extends State<_PermissionsBody>
```

**Účel:** Vlastní stav dvou oprávnění a oddělené příznaky probíhajících žádostí.

**Vstupy:** Služby BackgroundCgmService a widget lifecycle.

**Výsledek:** UI stav bool? notifikací/baterie plus dva busy bool.

**Postup a větve:** initState obnoví stav, akce požádají a znovu načtou obě hodnoty.

**Vedlejší účinky:** Přes delegace může číst/žádat systémová oprávnění.

**Chyby a meze:** null je neznámý stav; nemá WidgetsBindingObserver ani vlastní průběžný polling.

**Volající a návaznosti:** Flutter _PermissionsBody.createState.

**Čas a souběh:** Jeden State po dobu připojení; současné žádosti mají oddělené busy flagy.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-a296b7ad94944976"></a>

### `_PermissionsBodyState.initState`

**ID:** `SYMBOL-a296b7ad94944976` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 58–62.

```dart
void initState()
```

**Účel:** Spustí první zjištění obou oprávnění.

**Vstupy:** Nový State s null hodnotami.

**Výsledek:** void.

**Postup a větve:** super.initState a unawaited(_refresh()).

**Vedlejší účinky:** Zahájí asynchronní čtení systémových stavů.

**Chyby a meze:** Samo nevyvolá request dialog; nečeká výsledek před prvním zobrazením.

**Volající a návaznosti:** Flutter po vytvoření State.

**Čas a souběh:** Jednou pro připojenou instanci; UI nejprve může ukazovat nevíme.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-33ee798bf96c42a8"></a>

### `_PermissionsBodyState._refresh`

**ID:** `SYMBOL-33ee798bf96c42a8` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 64–84.

```dart
Future<void> _refresh()
```

**Účel:** Načte aktuální povolení notifikací a výjimku baterie.

**Vstupy:** BackgroundCgmService.isNotificationPermissionGranted/isBatteryOptimizationIgnored.

**Výsledek:** `Future<void>`; po připojeném widgetu nové dva bool? stavy.

**Postup a větve:** Odděleně await notifikace a baterii v try/catch; potom mounted guard a společný setState.

**Vedlejší účinky:** Čtení nativních stavů, diagnostika při chybě a invalidace widgetu.

**Chyby a meze:** Každá chyba ponechá příslušnou lokální hodnotu null; druhá kontrola přesto proběhne. Staré UI hodnoty se při úspěšném návratu nahradí i null.

**Volající a návaznosti:** initState a finally obou request metod.

**Čas a souběh:** Kontroly jsou sériové, snapshot není atomický; více refresh volání se neserializuje.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-7eaee64d8cf40e26"></a>

### `_PermissionsBodyState._refresh.@setState:1`

**ID:** `SYMBOL-7eaee64d8cf40e26` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 80–83.

```dart
()
```

**Účel:** Provede místní změnu _notifications=notif; _batteryExempt=battery.

**Vstupy:** Uzavřené bool? notif a battery.

**Výsledek:** void.

**Postup a větve:** Pouze _notifications=notif; _batteryExempt=battery.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _PermissionsBodyState._refresh.

**Čas a souběh:** Synchronně při setState, po obou await a mounted kontrole; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-56111feaeeb2a5ea"></a>

### `_PermissionsBodyState._requestNotifications`

**ID:** `SYMBOL-56111feaeeb2a5ea` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 86–96.

```dart
Future<void> _requestNotifications()
```

**Účel:** Po klepnutí požádá o notifikace a obnoví skutečný stav.

**Vstupy:** State a BackgroundCgmService.requestNotificationPermission.

**Výsledek:** `Future<void>`, výsledek bool requestu není přímo UI pravdou.

**Postup a větve:** Busy=true; await request s catch; ve finally await _refresh obou oprávnění, pak mounted busy=false.

**Vedlejší účinky:** Může otevřít systémový permission dialog, čte status a překreslí UI.

**Chyby a meze:** Odmítnutí nebo výjimka nezablokují průvodce; žádost sama neprokazuje udělení.

**Volající a návaznosti:** WizardPermissionRow notifikací při stisku.

**Čas a souběh:** Async; tlačítko tohoto řádku je při busy vypnuté, bateriový řádek má vlastní flag.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-8a28f5d2a1833d72"></a>

### `_PermissionsBodyState._requestNotifications.@setState:1`

**ID:** `SYMBOL-8a28f5d2a1833d72` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 87–87.

```dart
()
```

**Účel:** Provede místní změnu _workingNotifications=true.

**Vstupy:** State flag.

**Výsledek:** void.

**Postup a větve:** Pouze _workingNotifications=true.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _PermissionsBodyState._requestNotifications.

**Čas a souběh:** Synchronně při setState, před žádostí; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-6ae47006f1a8aaf2"></a>

### `_PermissionsBodyState._requestNotifications.@setState:2`

**ID:** `SYMBOL-6ae47006f1a8aaf2` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 94–94.

```dart
()
```

**Účel:** Provede místní změnu _workingNotifications=false.

**Vstupy:** State flag.

**Výsledek:** void.

**Postup a větve:** Pouze _workingNotifications=false.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _PermissionsBodyState._requestNotifications.

**Čas a souběh:** Synchronně při setState, po finally refresh a mounted kontrole; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-7060dac67872fe53"></a>

### `_PermissionsBodyState._requestBattery`

**ID:** `SYMBOL-7060dac67872fe53` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 98–108.

```dart
Future<void> _requestBattery()
```

**Účel:** Po klepnutí požádá o výjimku optimalizace baterie.

**Vstupy:** BackgroundCgmService.requestBatteryOptimization.

**Výsledek:** `Future<void>`, UI se odvozuje z následného čtení.

**Postup a větve:** Busy baterie=true; await request; catch log; finally společný _refresh a mounted busy=false.

**Vedlejší účinky:** Delegovaná nativní žádost, čtení obou oprávnění a změna UI.

**Chyby a meze:** Nevydává samotný návrat requestu za úspěšnou výjimku; chyby jsou zachycené.

**Volající a návaznosti:** WizardPermissionRow baterie při stisku.

**Čas a souběh:** Async bez automatického observeru resumed v této třídě; obnova zde běží init/request finally.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-63be33209ff03a26"></a>

### `_PermissionsBodyState._requestBattery.@setState:1`

**ID:** `SYMBOL-63be33209ff03a26` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 99–99.

```dart
()
```

**Účel:** Provede místní změnu _workingBattery=true.

**Vstupy:** State flag.

**Výsledek:** void.

**Postup a větve:** Pouze _workingBattery=true.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _PermissionsBodyState._requestBattery.

**Čas a souběh:** Synchronně při setState, před žádostí; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-4a41a44680a4482e"></a>

### `_PermissionsBodyState._requestBattery.@setState:2`

**ID:** `SYMBOL-4a41a44680a4482e` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 106–106.

```dart
()
```

**Účel:** Provede místní změnu _workingBattery=false.

**Vstupy:** State flag.

**Výsledek:** void.

**Postup a větve:** Pouze _workingBattery=false.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _PermissionsBodyState._requestBattery.

**Čas a souběh:** Synchronně při setState, po finally refresh a mounted kontrole; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-d6c7e19a4ad751ab"></a>

### `_PermissionsBodyState.build`

**ID:** `SYMBOL-d6c7e19a4ad751ab` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/battery_step.dart`, řádky 110–171.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí dvě nezávislá oprávnění a odpovídající akce.

**Vstupy:** Context/l10n/theme, notifications?,batteryExempt?,oba busy flagy.

**Výsledek:** Column se dvěma WizardPermissionRow, edukací a OEM tipy.

**Postup a větve:** Hlavní ok ikona jen oba==true; každý řádek vlastní true/false/null text a callback.

**Vedlejší účinky:** Samotný build pouze vytvoří widgety, nic nežádá ani neukládá.

**Chyby a meze:** Zelené stavy oprávnění nejsou end-to-end důkaz alarmu; null zůstává nevíme.

**Volající a návaznosti:** Flutter při připojení, setState a změně okolního kontextu.

**Čas a souběh:** Synchronně; akce se vykonají až pozdějším stiskem.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

## Nerušit

<a id="symbol-0b09beabe37f297f"></a>

### `DndStep`

**ID:** `SYMBOL-0b09beabe37f297f` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 10–80.

```dart
class DndStep extends WizardStep
```

**Účel:** Popíše krok přebíjení Nerušit u hypo alarmu v registru V2.

**Vstupy:** Nullable AlarmDndPlatform; null volí produkční MethodChannel cestu.

**Výsledek:** Descriptor kroku, nikoli jeho stavový widget.

**Postup a větve:** ID/title/build poskytuje shellu; showFor pouze Android; optional dědí false.

**Vedlejší účinky:** Samotný descriptor nemění oprávnění, pera ani úložiště.

**Chyby a meze:** Povinný blok neznamená vynucené udělení oprávnění; skutečné akce vykonává až tělo.

**Volající a návaznosti:** buildWizardV2Steps v registru WizardV2Page.

**Čas a souběh:** Descriptor je const; stav vzniká samostatně při připojení widgetu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-9bd21efc09c005ff"></a>

### `DndStep.new`

**ID:** `SYMBOL-9bd21efc09c005ff` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 62–62.

```dart
const DndStep({this.platform})
```

**Účel:** Vytvoří descriptor kroku dnd.

**Vstupy:** Nullable AlarmDndPlatform; null volí produkční MethodChannel cestu.

**Výsledek:** DndStep.

**Postup a větve:** Const konstrukce uloží platform.

**Vedlejší účinky:** Žádné I/O.

**Chyby a meze:** Neověřuje systém ani dostupnost integrace.

**Volající a návaznosti:** buildWizardV2Steps.

**Čas a souběh:** Synchronní konstrukce, bez await.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-3133fa835e2f1d87"></a>

### `DndStep.id`

**ID:** `SYMBOL-3133fa835e2f1d87` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 67–68.

```dart
String get id
```

**Účel:** Dodá stabilní identitu kroku dnd.

**Vstupy:** Žádné explicitní vstupy.

**Výsledek:** Řetězec dnd.

**Postup a větve:** Vrátí pevný literál.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není indexem, stavem dokončení ani názvem tlačítka.

**Volající a návaznosti:** WizardController pro progres a návrat ze shrnutí.

**Čas a souběh:** Synchronní getter, stejná hodnota po celý život descriptoru.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-39fea2d7dd2c8610"></a>

### `DndStep.showFor`

**ID:** `SYMBOL-39fea2d7dd2c8610` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 70–72.

```dart
bool showFor(WizardStepContext ctx)
```

**Účel:** Rozhodne o zařazení Android kroku do viditelného registru.

**Vstupy:** WizardStepContext.isAndroid.

**Výsledek:** bool ctx.isAndroid.

**Postup a větve:** Vrátí hodnotu platformního snapshotu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nezkoumá udělená oprávnění; false skryje celý krok.

**Volající a návaznosti:** Filtr where(s.showFor(ctx)) v buildWizardV2Steps.

**Čas a souběh:** Synchronně při sestavení seznamu, nikoli živý posluchač změn OS.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-e6bb243cd4051bdd"></a>

### `DndStep.title`

**ID:** `SYMBOL-e6bb243cd4051bdd` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 74–76.

```dart
String title(BuildContext context)
```

**Účel:** Vrátí lokalizovaný název kroku dnd.

**Vstupy:** BuildContext s AppLocalizations.

**Výsledek:** String z wizardV2DndTitle.

**Postup a větve:** Vyhledá AppLocalizations.of(context)! a příslušný getter.

**Vedlejší účinky:** Žádný zápis ani vytvoření UI stromu.

**Chyby a meze:** Vyžaduje lokalizační delegate; není to callback pro udělení oprávnění.

**Volající a návaznosti:** Horní lišta shellu průvodce.

**Čas a souběh:** Synchronně při stavbě shellu; nový jazyk se projeví při novém buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-061297ab430b98c7"></a>

### `DndStep.build`

**ID:** `SYMBOL-061297ab430b98c7` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 78–79.

```dart
Widget build(BuildContext context)
```

**Účel:** Vytvoří stavové tělo kroku dnd.

**Vstupy:** BuildContext; platform z descriptoru.

**Výsledek:** Widget _DndBody.

**Postup a větve:** Vrátí _DndBody s předanou platform.

**Vedlejší účinky:** Samo neprovádí žádost o oprávnění ani čtení per; následující initState těla může spustit načtení.

**Chyby a meze:** Není výsledkem systémové žádosti; chyby těla řeší jeho vlastní metody.

**Volající a návaznosti:** Shell staví aktuální kroky přes WizardStep.build.

**Čas a souběh:** Synchronní vytvoření konfigurace widgetu; lifecycle State spravuje Flutter.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-064359c3b54f3eed"></a>

### `_DndBody`

**ID:** `SYMBOL-064359c3b54f3eed` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 82–89.

```dart
class _DndBody extends StatefulWidget
```

**Účel:** Drží konfiguraci stavového těla dnd.

**Vstupy:** Nullable AlarmDndPlatform; null volí produkční MethodChannel cestu.

**Výsledek:** StatefulWidget pro přebíjení Nerušit u hypo alarmu.

**Postup a větve:** createState vrací vlastní stav; platform předává přes widget.

**Vedlejší účinky:** Konstrukce sama nic nečte a nezapisuje.

**Chyby a meze:** Nezaměňovat descriptor kroku a jednu připojenou State instanci.

**Volající a návaznosti:** DndStep.build.

**Čas a souběh:** Životní cyklus určuje připojení do Flutter stromu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-0d058b69c87a5039"></a>

### `_DndBody.new`

**ID:** `SYMBOL-0d058b69c87a5039` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 83–83.

```dart
const _DndBody({this.platform})
```

**Účel:** Vytvoří konfiguraci widgetu _DndBody.

**Vstupy:** Nullable AlarmDndPlatform; null volí produkční MethodChannel cestu.

**Výsledek:** _DndBody.

**Postup a větve:** Pouze const inicializace.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nespouští initState ani systémový dialog při samotném volání konstruktoru.

**Volající a návaznosti:** DndStep.build.

**Čas a souběh:** Synchronně; State vznikne později.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-fdcad27ed75379c1"></a>

### `_DndBody.createState`

**ID:** `SYMBOL-fdcad27ed75379c1` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 87–88.

```dart
State<_DndBody> createState()
```

**Účel:** Založí samostatný stav těla dnd.

**Vstupy:** Konfigurace tohoto widgetu.

**Výsledek:** Nová _DndBodyState.

**Postup a větve:** Přímá konstrukce State bez argumentů.

**Vedlejší účinky:** Nový objekt v paměti, žádné HTTP/prefs oprávnění.

**Chyby a meze:** Není factory service ani načítání uloženého stavu.

**Volající a návaznosti:** Flutter StatefulElement při připojení.

**Čas a souběh:** Synchronně před initState dané instance.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-6f4e7194c5e5c556"></a>

### `_DndBodyState`

**ID:** `SYMBOL-6f4e7194c5e5c556` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 91–251.

```dart
class _DndBodyState extends State<_DndBody> with WidgetsBindingObserver
```

**Účel:** Drží poslední DND snapshot a sleduje návrat aplikace ze systémového nastavení.

**Vstupy:** Volitelná platform z widgetu,AlarmDndService,lifecycle.

**Výsledek:** Nullable AlarmDndStatus a busy bool.

**Postup a větve:** Init přidá observer/načte; resumed načítá znovu; dispose observer odebere.

**Vedlejší účinky:** Přes refresh mohou vzniknout kanál a persistované mosty; akce otevírají systém nebo mění přání.

**Chyby a meze:** UI bypass nevyhodnocuje channelAudible ani doručení konkrétního alarmu.

**Volající a návaznosti:** Flutter _DndBody.createState.

**Čas a souběh:** Žádný vlastní timer nebo generace výsledků; souběžné load mohou doběhnout v jiném pořadí.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-e52983a5a9e5b292"></a>

### `_DndBodyState.initState`

**ID:** `SYMBOL-e52983a5a9e5b292` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 95–100.

```dart
void initState()
```

**Účel:** Přihlásí lifecycle observer a spustí zjištění DND stavu.

**Vstupy:** Nový připojený State.

**Výsledek:** void.

**Postup a větve:** super,addObserver(this),unawaited(_load()).

**Vedlejší účinky:** Registrace observeru a zahájení refresh služby.

**Chyby a meze:** Neotvírá policy settings automaticky; refresh ale není jen čtecí getter kanálu.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Jednou na State, první UI má status=null.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-87cb935441010092"></a>

### `_DndBodyState.dispose`

**ID:** `SYMBOL-87cb935441010092` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 102–106.

```dart
void dispose()
```

**Účel:** Odhlásí tento lifecycle observer.

**Vstupy:** State registrovaný u WidgetsBinding.

**Výsledek:** void.

**Postup a větve:** removeObserver(this),super.dispose().

**Vedlejší účinky:** Ukončí příjem budoucích lifecycle událostí.

**Chyby a meze:** Nevymaže oprávnění, prefs nebo kanál a neruší již rozběhnuté Future.

**Volající a návaznosti:** Flutter při odebrání widgetu.

**Čas a souběh:** Synchronní; pozdní výsledky jiných metod se chrání mounted.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-856d8c608ae6b3ab"></a>

### `_DndBodyState.didChangeAppLifecycleState`

**ID:** `SYMBOL-856d8c608ae6b3ab` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 108–115.

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

**Účel:** Po návratu aplikace znovu zjistí skutečný DND stav.

**Vstupy:** AppLifecycleState state.

**Výsledek:** void.

**Postup a větve:** Pouze pro resumed vyvolá unawaited(_load()).

**Vedlejší účinky:** Zahájí refresh, případně kanál/prefs přes delegaci.

**Chyby a meze:** Jiné lifecycle stavy nic nedělají; nejde o potvrzení, že uživatel změnu provedl.

**Volající a návaznosti:** WidgetsBindingObserver při lifecycle události.

**Čas a souběh:** Na každé resumed, bez čekání a bez zámku proti dalšímu _load.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-1a104507d80e8a98"></a>

### `_DndBodyState._load`

**ID:** `SYMBOL-1a104507d80e8a98` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 117–130.

```dart
Future<void> _load()
```

**Účel:** Získá nový snapshot Nerušit a zobrazí jej, pokud widget ještě žije.

**Vstupy:** AlarmDndService.refresh(platform:widget.platform).

**Výsledek:** `Future<void>`; případně nahrazený _status.

**Postup a větve:** Await refresh s catch, pak jen mounted a nenull s dovolí setState.

**Vedlejší účinky:** Refresh může založit bypass kanál po příslušných guardech, persistovat ID a cache tepu; widget mění status.

**Chyby a meze:** Při zachycené výjimce s zůstane null a původní _status se zde nemaže; neúspěch není nově povoleno.

**Volající a návaznosti:** initState,resumed,_openSettings.

**Čas a souběh:** Async, bez tokenu pořadí; žádná uživatelská žádost o policy přístup v této metodě.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-ce8dafb68af9b43a"></a>

### `_DndBodyState._load.@setState:1`

**ID:** `SYMBOL-ce8dafb68af9b43a` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 129–129.

```dart
()
```

**Účel:** Provede místní změnu _status=s.

**Vstupy:** Uzavřený nenull AlarmDndStatus s.

**Výsledek:** void.

**Postup a větve:** Pouze _status=s.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _DndBodyState._load.

**Čas a souběh:** Synchronně při setState, po nenull výsledku a mounted kontrole; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-c8a09cbf5474c72b"></a>

### `_DndBodyState._openSettings`

**ID:** `SYMBOL-c8a09cbf5474c72b` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 132–162.

```dart
Future<void> _openSettings()
```

**Účel:** Otevře systémovou obrazovku přístupu k Nerušit a obnoví stav.

**Vstupy:** Platform z widgetu,context pro snackbar.

**Výsledek:** `Future<void>`; UI busy a případně osmivteřinový snackbar.

**Postup a větve:** Busy=true; await openPolicySettings s catch; mounted; při false snackbar s ruční cestou; await _load; mounted busy=false.

**Vedlejší účinky:** Může otevřít systémové nastavení, ukázat snackbar a přes refresh aktualizovat kanál/cache.

**Chyby a meze:** opened znamená pokus o otevření, nikoli udělené oprávnění. Po odebrání widgetu další UI nedělá.

**Volající a návaznosti:** DND řádek když přání není explicitně vypnuté.

**Čas a souběh:** Native open vrací po startActivity; výsledná změna se znovu čte přes _load a také resumed observer.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-beb86a3171828049"></a>

### `_DndBodyState._openSettings.@setState:1`

**ID:** `SYMBOL-beb86a3171828049` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 138–138.

```dart
()
```

**Účel:** Provede místní změnu _busy=true.

**Vstupy:** State flag.

**Výsledek:** void.

**Postup a větve:** Pouze _busy=true.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _DndBodyState._openSettings.

**Čas a souběh:** Synchronně při setState, před otevřením systémového nastavení; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-f006aab8dea372ba"></a>

### `_DndBodyState._openSettings.@setState:2`

**ID:** `SYMBOL-f006aab8dea372ba` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 161–161.

```dart
()
```

**Účel:** Provede místní změnu _busy=false.

**Vstupy:** State flag.

**Výsledek:** void.

**Postup a větve:** Pouze _busy=false.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _DndBodyState._openSettings.

**Čas a souběh:** Synchronně při setState, po _load a mounted kontrole; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-559ec5c875e61714"></a>

### `_DndBodyState._enable`

**ID:** `SYMBOL-559ec5c875e61714` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 164–179.

```dart
Future<void> _enable()
```

**Účel:** Na výslovný stisk zapne uživatelské přání bypassu.

**Vstupy:** AlarmDndService.setEnabled(true,platform).

**Výsledek:** `Future<void>`; případně nový _status a busy=false.

**Postup a větve:** Busy=true; await setEnabled; catch; mounted; v setState při nenull přiřadí snapshot a vždy zruší busy.

**Vedlejší účinky:** Přes službu zapíše přání do prefs a refresh kanálu/mostu; změní UI.

**Chyby a meze:** Nenahrazuje chybějící systémové oprávnění; pokud zápis/refresh selže, UI nelze prostě prohlásit za aktivní.

**Volající a návaznosti:** DND řádek pouze když _status.wanted==false.

**Čas a souběh:** Async; nevynutí permission dialog a neurčuje pevný čas dokončení.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-812c7af5f68d4dd7"></a>

### `_DndBodyState._enable.@setState:1`

**ID:** `SYMBOL-812c7af5f68d4dd7` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 167–167.

```dart
()
```

**Účel:** Provede místní změnu _busy=true.

**Vstupy:** State flag.

**Výsledek:** void.

**Postup a větve:** Pouze _busy=true.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _DndBodyState._enable.

**Čas a souběh:** Synchronně při setState, před setEnabled(true); nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-beaf29551a9ddfbd"></a>

### `_DndBodyState._enable.@setState:2`

**ID:** `SYMBOL-beaf29551a9ddfbd` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 175–178.

```dart
()
```

**Účel:** Provede místní změnu if(s!=null) _status=s; _busy=false.

**Vstupy:** Uzavřený nullable AlarmDndStatus s.

**Výsledek:** void.

**Postup a větve:** Pouze if(s!=null) _status=s; _busy=false.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _DndBodyState._enable.

**Čas a souběh:** Synchronně při setState, po await setEnabled a mounted kontrole; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-fb0247c3ff71b7fd"></a>

### `_DndBodyState.build`

**ID:** `SYMBOL-fb0247c3ff71b7fd` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/dnd_step.dart`, řádky 181–250.

```dart
Widget build(BuildContext context)
```

**Účel:** Rozliší aktivní, vypnutý a neznámý stav bypassu v DND kroku.

**Vstupy:** Context/l10n/theme,_status?,_busy.

**Výsledek:** Column s jedním WizardPermissionRow a vysvětlením rozsahu.

**Postup a větve:** switchedOff=!wanted; works=switchedOff?false:activeOrUnknown; ok=works==true; vypnutému přání nabídne _enable,jinak _openSettings; !ok přidá časové varování.

**Vedlejší účinky:** Pouze vytvoří widget strom; žádná systémová akce se samotným buildem neděje.

**Chyby a meze:** activeOrUnknown zkoumá bypass, nikoli channelAudible nebo skutečné zaznění; neznámo se nezamění za uděleno.

**Volající a návaznosti:** Flutter build po init,setState a změně kontextu.

**Čas a souběh:** Synchronní snapshot, callbacky proběhnou až po uživatelské události.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

## Pero a subtype

<a id="symbol-c0bbd2a13afbcd71"></a>

### `PenStep`

**ID:** `SYMBOL-c0bbd2a13afbcd71` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 21–61.

```dart
class PenStep extends WizardStep
```

**Účel:** Popíše krok volby pera a subtypu u již známých per v registru V2.

**Vstupy:** Bez konfiguračních parametrů.

**Výsledek:** Descriptor kroku, nikoli jeho stavový widget.

**Postup a větve:** ID/title/build poskytuje shellu; optional=true a výchozí showFor=true.

**Vedlejší účinky:** Samotný descriptor nemění oprávnění, pera ani úložiště.

**Chyby a meze:** Povinný blok neznamená vynucené udělení oprávnění; skutečné akce vykonává až tělo.

**Volající a návaznosti:** buildWizardV2Steps v registru WizardV2Page.

**Čas a souběh:** Descriptor je const; stav vzniká samostatně při připojení widgetu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-f0aa39bbdfa23070"></a>

### `PenStep.new`

**ID:** `SYMBOL-f0aa39bbdfa23070` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 46–46.

```dart
const PenStep()
```

**Účel:** Vytvoří descriptor kroku pen.

**Vstupy:** Bez konfiguračních parametrů.

**Výsledek:** PenStep.

**Postup a větve:** Const konstrukce bez pole.

**Vedlejší účinky:** Žádné I/O.

**Chyby a meze:** Neověřuje systém ani dostupnost integrace.

**Volající a návaznosti:** buildWizardV2Steps.

**Čas a souběh:** Synchronní konstrukce, bez await.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-c1c3da3780d1408a"></a>

### `PenStep.id`

**ID:** `SYMBOL-c1c3da3780d1408a` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 48–49.

```dart
String get id
```

**Účel:** Dodá stabilní identitu kroku pen.

**Vstupy:** Žádné explicitní vstupy.

**Výsledek:** Řetězec pen.

**Postup a větve:** Vrátí pevný literál.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není indexem, stavem dokončení ani názvem tlačítka.

**Volající a návaznosti:** WizardController pro progres a návrat ze shrnutí.

**Čas a souběh:** Synchronní getter, stejná hodnota po celý život descriptoru.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-25230bf78280fe1e"></a>

### `PenStep.optional`

**ID:** `SYMBOL-25230bf78280fe1e` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 51–53.

```dart
bool get optional
```

**Účel:** Označí krok pera jako nepovinný pro předčasné dokončení.

**Vstupy:** Žádné.

**Výsledek:** bool true.

**Postup a větve:** Vrátí literál true.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neznamená automaticky, že je pero připojeno nebo uložené; hranici canFinishHere určuje první optional krok v celém seznamu.

**Volající a návaznosti:** WizardController.firstOptionalIndex/canFinishHere.

**Čas a souběh:** Synchronní stabilní příznak.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-1306946add9a8790"></a>

### `PenStep.title`

**ID:** `SYMBOL-1306946add9a8790` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 55–57.

```dart
String title(BuildContext context)
```

**Účel:** Vrátí lokalizovaný název kroku pen.

**Vstupy:** BuildContext s AppLocalizations.

**Výsledek:** String z wizardPenTitle.

**Postup a větve:** Vyhledá AppLocalizations.of(context)! a příslušný getter.

**Vedlejší účinky:** Žádný zápis ani vytvoření UI stromu.

**Chyby a meze:** Vyžaduje lokalizační delegate; není to callback pro udělení oprávnění.

**Volající a návaznosti:** Horní lišta shellu průvodce.

**Čas a souběh:** Synchronně při stavbě shellu; nový jazyk se projeví při novém buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-1bb38c6576d24246"></a>

### `PenStep.build`

**ID:** `SYMBOL-1bb38c6576d24246` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 59–60.

```dart
Widget build(BuildContext context)
```

**Účel:** Vytvoří stavové tělo kroku pen.

**Vstupy:** BuildContext; žádná další vlastní data.

**Výsledek:** Widget _PenStepBody.

**Postup a větve:** Vrátí _PenStepBody const instanci.

**Vedlejší účinky:** Samo neprovádí žádost o oprávnění ani čtení per; následující initState těla může spustit načtení.

**Chyby a meze:** Není výsledkem systémové žádosti; chyby těla řeší jeho vlastní metody.

**Volající a návaznosti:** Shell staví aktuální kroky přes WizardStep.build.

**Čas a souběh:** Synchronní vytvoření konfigurace widgetu; lifecycle State spravuje Flutter.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-2f61f84167d0e177"></a>

### `_PenStepBody`

**ID:** `SYMBOL-2f61f84167d0e177` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 63–68.

```dart
class _PenStepBody extends StatefulWidget
```

**Účel:** Drží konfiguraci stavového těla pen.

**Vstupy:** Bez konfiguračních parametrů.

**Výsledek:** StatefulWidget pro volby pera a subtypu u již známých per.

**Postup a větve:** createState vrací vlastní stav.

**Vedlejší účinky:** Konstrukce sama nic nečte a nezapisuje.

**Chyby a meze:** Nezaměňovat descriptor kroku a jednu připojenou State instanci.

**Volající a návaznosti:** PenStep.build.

**Čas a souběh:** Životní cyklus určuje připojení do Flutter stromu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-849e277eadfd4b92"></a>

### `_PenStepBody.new`

**ID:** `SYMBOL-849e277eadfd4b92` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 64–64.

```dart
const _PenStepBody()
```

**Účel:** Vytvoří konfiguraci widgetu _PenStepBody.

**Vstupy:** Bez konfiguračních parametrů.

**Výsledek:** _PenStepBody.

**Postup a větve:** Pouze const inicializace.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nespouští initState ani systémový dialog při samotném volání konstruktoru.

**Volající a návaznosti:** PenStep.build.

**Čas a souběh:** Synchronně; State vznikne později.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-a97d1fd4aec7e1f5"></a>

### `_PenStepBody.createState`

**ID:** `SYMBOL-a97d1fd4aec7e1f5` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 66–67.

```dart
State<_PenStepBody> createState()
```

**Účel:** Založí samostatný stav těla pen.

**Vstupy:** Konfigurace tohoto widgetu.

**Výsledek:** Nová _PenStepBodyState.

**Postup a větve:** Přímá konstrukce State bez argumentů.

**Vedlejší účinky:** Nový objekt v paměti, žádné HTTP/prefs oprávnění.

**Chyby a meze:** Není factory service ani načítání uloženého stavu.

**Volající a návaznosti:** Flutter StatefulElement při připojení.

**Čas a souběh:** Synchronně před initState dané instance.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-7824f7017cddecbe"></a>

### `_PenStepBodyState`

**ID:** `SYMBOL-7824f7017cddecbe` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 70–366.

```dart
class _PenStepBodyState extends State<_PenStepBody>
```

**Účel:** Vlastní zobrazený seznam již známých per a výběr subtypu.

**Vstupy:** UserSettingsService,WizardCubit,PenSubtypeApiClient a _pens.

**Výsledek:** Stavové UI pera/katalogu subtypů.

**Postup a větve:** Načte pera; případně předvyplní penType; umožní optimistic subtype update a seznam předá storage.

**Vedlejší účinky:** Může číst/zapisovat secure storage a poslat subtype PUT přes delegace.

**Chyby a meze:** Tento krok nevytváří ani neskenuje pero; celé seznamové zápisy nemají vlastní concurrency guard.

**Volající a návaznosti:** Flutter _PenStepBody.createState.

**Čas a souběh:** Načtení je jednorázové na init; neběží vlastní subscription na změny per zvenčí.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-396b9429ca4e23e0"></a>

### `_PenStepBodyState.initState`

**ID:** `SYMBOL-396b9429ca4e23e0` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 73–77.

```dart
void initState()
```

**Účel:** Spustí načtení již uložených per.

**Vstupy:** Nový State s _pens=const[].

**Výsledek:** void.

**Postup a větve:** super.initState();_loadPens() bez await.

**Vedlejší účinky:** Zahájí čtení nastavení, případně pozdější předvyplnění typu.

**Chyby a meze:** První vykreslení nečeká na pera a může mít jen obecné volby.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Jednou pro State; výsledek _loadPens je asynchronní.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-01c90e584e74be68"></a>

### `_PenStepBodyState._loadPens`

**ID:** `SYMBOL-01c90e584e74be68` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 79–98.

```dart
Future<void> _loadPens()
```

**Účel:** Zobrazí uložená pera a při chybějící volbě předvyplní NovoPen6.

**Vstupy:** getPenConfigs,WizardCubit.state.penType,mounted.

**Výsledek:** `Future<void>`; _pens a případně penType=novopen6.

**Postup a větve:** Await seznam; mounted setState; při nonempty a penType empty nebo none await cubit.setPenType(novopen6).

**Vedlejší účinky:** Čtení storage,UI stav a při předvyplnění i zápis penType přes cubit.

**Chyby a meze:** getPenConfigs při chybě decode vrací[]; předvyplnění neodvozuje fyzický model pera, proběhne i pro jakýkoli nonempty seznam. Catch jen loguje, nový seznam může zůstat v UI.

**Volající a návaznosti:** initState.

**Čas a souběh:** Async; vyhodnocení cubit stavu proběhne po načtení, bez generace účtu a bez serializace s obnovou/souběžnou editací.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-7730330a3d49e528"></a>

### `_PenStepBodyState._loadPens.@setState:1`

**ID:** `SYMBOL-7730330a3d49e528` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 85–85.

```dart
()
```

**Účel:** Provede místní změnu _pens=pens.

**Vstupy:** Uzavřený `List<PenConfig>` pens.

**Výsledek:** void.

**Postup a větve:** Pouze _pens=pens.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _PenStepBodyState._loadPens.

**Čas a souběh:** Synchronně při setState, po await getPenConfigs a mounted kontrole; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-faa372519fed29b8"></a>

### `_PenStepBodyState._setSubtype`

**ID:** `SYMBOL-faa372519fed29b8` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 100–137.

```dart
Future<void> _setSubtype(PenConfig pen, String subtype)
```

**Účel:** Uloží zvolený subtyp do všech položek se shodným penId a pokusí se mapovat název inzulínu na serveru.

**Vstupy:** pen,subtype,_pens,UserSettings,volitelný ApiClient.

**Výsledek:** `Future<void>`; aktualizovaný seznam nebo lokální UI rollback při storage výjimce.

**Postup a větve:** previous=_pens; map všech shod penId přes copyWith; optimistic setState; await setPenConfigs(updated); při chybě mounted previous+return; empty subtype=>return; trim pen.name; nonempty a registrovanýApiClient=>upsertSubtype.

**Vedlejší účinky:** Celý seznam zapisuje do storage; setPenConfigs může spustit hook zálohy per; navíc přímý PUT mapování subtype podle názvu.

**Chyby a meze:** Nenastavuje null; empty string lze lokálně uložit, ale server přeskočí. Serverová chyba nevrací místní hodnotu zpět. Není zámek, rollback může překrýt jinou novou UI změnu; metoda nevaliduje rapid nebo seznam hodnot sama.

**Volající a návaznosti:** _subtypePicker.onChanged po nenull volbě.

**Čas a souběh:** Async optimistická změna před I/O; více voleb není serializovaných a serverové mapování je podle pen.name, nikoli penId.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-7788b9e7f286316b"></a>

### `_PenStepBodyState._setSubtype.@setState:1`

**ID:** `SYMBOL-7788b9e7f286316b` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 114–114.

```dart
()
```

**Účel:** Provede místní změnu _pens=updated.

**Vstupy:** Uzavřený nový `List<PenConfig>` updated.

**Výsledek:** void.

**Postup a větve:** Pouze _pens=updated.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _PenStepBodyState._setSubtype.

**Čas a souběh:** Synchronně při setState, optimisticky před storage await; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-33955db3a2592ad4"></a>

### `_PenStepBodyState._setSubtype.@setState:2`

**ID:** `SYMBOL-33955db3a2592ad4` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 119–119.

```dart
()
```

**Účel:** Provede místní změnu _pens=previous.

**Vstupy:** Uzavřený předchozí `List<PenConfig>` previous.

**Výsledek:** void.

**Postup a větve:** Pouze _pens=previous.

**Vedlejší účinky:** Mění odpovídající State pole uvnitř setState; Flutter následně naplánuje přestavbu.

**Chyby a meze:** Closure sama nevolá HTTP,storage nebo systémové oprávnění; guard a catch řeší owner.

**Volající a návaznosti:** Flutter State.setState zavolaný metodou _PenStepBodyState._setSubtype.

**Čas a souběh:** Synchronně při setState, ve storage catch a jen mounted; nikoli až při příštím buildu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-2289542c8b871cff"></a>

### `_PenStepBodyState.build`

**ID:** `SYMBOL-2289542c8b871cff` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 139–227.

```dart
Widget build(BuildContext context)
```

**Účel:** Vloží BlocBuilder reagující na změnu penType.

**Vstupy:** BuildContext s WizardCubit.

**Výsledek:** `BlocBuilder<WizardCubit,WizardState>`.

**Postup a větve:** Předá buildWhen porovnávající penType a builder vykreslující aktuální volby.

**Vedlejší účinky:** Sám netahá pera, nespouští NFC ani nemění data.

**Chyby a meze:** Není samotným callbackem builderu; filtrování BLoC stavů není filtrem asynchronních zápisů per.

**Volající a návaznosti:** Flutter build vlastníka State.

**Čas a souběh:** Synchronní konfigurace, builder později volá BlocBuilder; setState _pens je další cesta přestavby.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-1051826406d38123"></a>

### `_PenStepBodyState.build.@buildWhen:1`

**ID:** `SYMBOL-1051826406d38123` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 142–142.

```dart
(prev, curr)
```

**Účel:** Rozhodne, zda nová BLoC emise vyžaduje přestavbu pro změněný typ pera.

**Vstupy:** Dva WizardState prev/curr.

**Výsledek:** bool prev.penType != curr.penType.

**Postup a větve:** Porovná právě dvě řetězcové hodnoty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nekontroluje obsah _pens, subtype ani ostatní pole WizardState.

**Volající a návaznosti:** BlocBuilder jako buildWhen při změně BLoC stavu.

**Čas a souběh:** Synchronní predikát; sám UI nevytváří.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-37b2e94e0c6b9bc8"></a>

### `_PenStepBodyState.build.@builder:1`

**ID:** `SYMBOL-37b2e94e0c6b9bc8` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 143–225.

```dart
(context, state)
```

**Účel:** Sestaví vlastní obsah volby pera podle stavu a již načtených per.

**Vstupy:** BuildContext,WizardState.penType,zachycené _pens.

**Výsledek:** Column s třemi volbami, případným seznamem per a upozorněním EchoPlus.

**Postup a větve:** Titulek/edukace; při nonempty existing card; tiles novopen6/novopen_echo_plus/none; odpovídající learnmore či Echo warning.

**Vedlejší účinky:** Jen widgety; změnu typu vyvolají až onTap callbacky.

**Chyby a meze:** EchoPlus volitelný v kódu není doklad fyzicky ověřené NFC čtečky. empty seznam může být i nedostupné/poškozené nastavení.

**Volající a návaznosti:** BlocBuilder builder při prvním buildu a povolené přestavbě.

**Čas a souběh:** Synchronní, žádný await; nejedná se o Stream ani bool výstup.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-1cfe9ddf60a1c549"></a>

### `_PenStepBodyState._existingPensCard`

**ID:** `SYMBOL-1cfe9ddf60a1c549` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 229–277.

```dart
Widget _existingPensCard(BuildContext context)
```

**Účel:** Zobrazí již nastavená pera, aby se nemusela znovu přidávat.

**Vstupy:** Context/theme a _pens.

**Výsledek:** Card se souhrnem každého pera a případným pickerem.

**Postup a větve:** Pro každé p zavolá _penSummary; picker pouze p.insulinType==rapid; text odkazuje na detailní správu.

**Vedlejší účinky:** Pouze konfigurace widgetů.

**Chyby a meze:** Žádné načtení/NFC přidání, neprovádí se výměna náplně/jehly. Část textů je pevně česky.

**Volající a návaznosti:** Vnitřní builder při nonempty _pens.

**Čas a souběh:** Synchronní; čte aktuální lokální seznam, bez vlastního streamu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-cfe111c2b323f1f1"></a>

### `_PenStepBodyState._subtypePicker`

**ID:** `SYMBOL-cfe111c2b323f1f1` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 279–322.

```dart
Widget _subtypePicker(BuildContext context, PenConfig pen)
```

**Účel:** Nabídne katalog subtypů pro konkrétní zobrazené rychlé pero.

**Vstupy:** Context,PenConfig.insulinSubtype a penId,kInsulinSubtypeOptions/ShortLabel.

**Výsledek:** `DropdownButtonFormField<String>` v edukačním obalu.

**Postup a větve:** InitialValue jen když shortlabel map zná current,jinak null; options jako menu; klíč podle penId; nenull onChanged deleguje _setSubtype.

**Vedlejší účinky:** Sám nevytváří HTTP/storage, jen callback.

**Chyby a meze:** Neznámý/nullable subtype se ukáže jako Neurčeno, ne jako nová nula či klinický default. Není nabídka smazat na null.

**Volající a návaznosti:** _existingPensCard jen pro přesný insulinType rapid.

**Čas a souběh:** Synchronní tvorba widgetu; FormField initialValue není aktivní načítání údajů ze serveru.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-802586db7eb507c8"></a>

### `_PenStepBodyState._subtypePicker.@onChanged:1`

**ID:** `SYMBOL-802586db7eb507c8` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 312–315.

```dart
(v)
```

**Účel:** Předá uživatelskou nenull volbu subtypu k uložení.

**Vstupy:** Nullable String v,zachycené pen a State.

**Výsledek:** void; ukládací Future se nečeká.

**Postup a větve:** Null=>return; jinak unawaited(_setSubtype(pen,v)).

**Vedlejší účinky:** Zahájí optimistický lokální zápis a případný subtype PUT v delegaci.

**Chyby a meze:** Nedělá další validaci ani busy blokaci; null neznamená vymazat.

**Volající a návaznosti:** DropdownButtonFormField.onChanged při změně volby.

**Čas a souběh:** Synchronní callback, async práce může překrývat další volbu.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-e40ddd4afa076876"></a>

### `_PenStepBodyState._penSummary`

**ID:** `SYMBOL-e40ddd4afa076876` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 324–339.

```dart
String _penSummary(PenConfig p)
```

**Účel:** Sestaví textový souhrn jména, typu, zbývající náplně a jehly.

**Vstupy:** PenConfig.name/penId/insulinType,tracking flags,remainingU,needleInjectionCount.

**Výsledek:** String.

**Postup a větve:** Name empty=>penId; long=dlouhý,mixed=mix,jinakkrátký; při trackingEnabled a nonnull remaining přidá fixed 0 U; při needletracking přidá početvpichů.

**Vedlejší účinky:** Žádné I/O ani odečet inzulínu.

**Chyby a meze:** Zaokrouhlený text U není nový výpočet dávky; 0 zobrazuje jako známou hodnotu, null vynechá. Jméno s mezerami není empty.

**Volající a návaznosti:** _existingPensCard pro každý záznam.

**Čas a souběh:** Synchronní formátování snímku, žádná časová aktualizace nebo přepočet jehly.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-7a9e4769f7a3f083"></a>

### `_PenStepBodyState._penTile`

**ID:** `SYMBOL-7a9e4769f7a3f083` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 341–365.

```dart
Widget _penTile(BuildContext context, {required WizardCubit cubit, required String selected, required String value, required IconData icon, required String title, required String subtitle})
```

**Účel:** Sestaví jeden aktivní výběrový řádek typu pera.

**Vstupy:** Context,cubit,selected/value,ikona a texty.

**Výsledek:** Card s ListTile a onTap.

**Postup a větve:** Selected==value určí barvu/check; tap zavolá cubit.setPenType(value).

**Vedlejší účinky:** Pouze widget do okamžiku stisku.

**Chyby a meze:** Nemá parametr enabled; EchoPlus není touto metodou blokované. Nejde o přidání či fyzické párování pera.

**Volající a návaznosti:** Vnitřní builder třikrát pro pevné strojové hodnoty.

**Čas a souběh:** Synchronní build, pozdější tap spustí ukládání přes cubit.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

<a id="symbol-6181c6f4baffced3"></a>

### `_PenStepBodyState._penTile.@onTap:1`

**ID:** `SYMBOL-6181c6f4baffced3` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/pen_step.dart`, řádky 362–362.

```dart
()
```

**Účel:** Přepne zvolený typ pera přes WizardCubit.

**Vstupy:** Zachycený cubit a String value.

**Výsledek:** Tělo zavolá `Future<void>` setPenType; ListTile na jeho dokončení nečeká.

**Postup a větve:** Delegace cubit.setPenType(value).

**Vedlejší účinky:** Cubit nejprve emituje stav, pak awaituje secure storage zápis.

**Chyby a meze:** Tento callback nezachytává chybu a nečeká potvrzení persistování; nevytváří PenConfig.

**Volající a návaznosti:** ListTile.onTap po klepnutí.

**Čas a souběh:** Uživatelská událost; žádný debounce, rollback nebo zákaz dalšího tapu v tomto callbacku.

**Ověření:** pouze proti zdroji, `NOT_EXECUTED`.

## Parametry a pole

`AlarmDndPlatform?` je injektované rozhraní systémových operací; není to `TargetPlatform` a nevybírá samo Android. Platformní filtr používá zvlášť `WizardStepContext.isAndroid`. Implicitní vstupy jednotlivých funkcí jsou popsány v jejich kartách. Následující pole jsou důležitá pro interpretaci UI a zápisů.

| Pole | Typ / jednotka | Význam |
| --- | --- | --- |
| `_PermissionsBodyState._notifications` | `bool?` | null=neznámý systémový stav; true/false pouze přečtené notifikační oprávnění. |
| `_PermissionsBodyState._batteryExempt` | `bool?` | null=neznámá výjimka; neurčuje přežití všech OEM omezení. |
| `_PermissionsBodyState._workingNotifications` | `bool` | Defaultfalse; blokuje jen tlačítko žádosti notifikací. |
| `_PermissionsBodyState._workingBattery` | `bool` | Defaultfalse; samostatný busy pro bateriový request. |
| `_DndBodyState._status` | `AlarmDndStatus?` | Poslední přijatý snapshot; při zachycené _load výjimce se s=null nepřiřadí. |
| `_DndBodyState._busy` | `bool` | Defaultfalse; blokuje akční tlačítko DND. |
| `_PenStepBodyState._pens` | `List<PenConfig>` | Zpočátku const[]; lokální snímek, který _setSubtype zapisuje jako celý seznam. |
| `PenConfig.penId` | `String` | Přesná rovnost vybere všechny místní shody; nejde o klíč subtype PUT. |
| `PenConfig.name` | `String` | Souhrnný text nebo po trim klíč serverového subtype mapování; prázdný trim server přeskočí. |
| `PenConfig.insulinType` | `String` | Picker jen přesný rapid; textlong=>dlouhý,mixed=>mix,jinakkrátký. |
| `PenConfig.insulinSubtype` | `String?` | Wire hodnota; neznámé/null jako Neurčeno. CopyWith null nemaže starou hodnotu. |
| `PenConfig.trackingEnabled` | `bool` | Povolí zobrazení zbývající náplně jen při současně nonnull hodnotě. |
| `PenConfig.needleTrackingEnabled` | `bool` | Povolí zobrazení počtu vpichů, bez samotné inkrementace. |
| `PenConfig.needleInjectionCount` | `int` | Počet se pouze vypíše, tady se nepočítá ani nevynucuje výměna. |
| `AlarmDndStatus.wanted` | `bool` | Přání čtené z prefs, absence klíče v callee defaulttrue; false volí akci Zapnout. |
| `AlarmDndStatus.platformKnown` | `bool` | Callee zná policy i ready; false umožní activeOrUnknown=null při wanted=true. |
| `AlarmDndStatus.channelReady` | `bool` | Zdrojový stav bypass kanálu; active=wanted&&channelReady. |
| `AlarmDndStatus.channelAudible` | `bool?` | Oddělený údaj slyšitelnosti; tento DND krok ho v build nevyhodnocuje. |
| `AlarmDndStatus.activeOrUnknown` | `bool?` | Třístavový vstup pro row; bypass není zkouška skutečného zaznění. |
| `WizardState.penType` | `String` | Volbynovopen6/novopen_echo_plus/none; může být automaticky předvyplněna novopen6, když jakákoli pera existují. |
| `kPenTypeEchoPlus` | `const String` | Wire novopen_echo_plus; aktivní výběr s výstrahou, bez NFC operace. |
| `PenConfig.cartridgeRemainingU` | `double?` / U | Při zapnutém tracking a nenull se vypíše toStringAsFixed(0); nula je zobrazená známá hodnota, null se vynechá. |

## Syntetické příklady — NEPROVEDENO

Vstupy jsou smyšlené. Očekávání nejsou výsledkem testu, přepnutí oprávnění, HTTP ani zápisu do úložiště.

| Příklad | Syntetický vstup | Očekávání a omezení |
| --- | --- | --- |
| 1 | {"WIZARD_V2": false} | Route vybere starý WizardPage; tři zde popsané V2 kroky se touto větví nepoužijí. Build flag není stav zařízení. |
| 2 | {"WIZARD_V2": true, "ctx.isAndroid": false} | Battery a DND se vyfiltrují, PenStep zůstane přes zděděný showFor=true. Není tvrzení podpory běhu na jiné platformě. |
| 3 | {"notifications": null, "batteryExempt": true} | Ikona allGranted není OK, první row ukáže nevíme a nabídne request. Při samotném buildu se request nevolá. |
| 4 | {"notifications_request": "odmítnuto", "read_after": false} | Po finally refresh se busy vypne a zůstane nepovoleno; průvodce tento krok permission branou nezablokuje. Žádný plugin nebyl volán. |
| 5 | {"notification_probe": "throw", "battery_probe": true} | První stavnull, druhýtrue; druhá kontrola proběhne i po chybě první. Sériové dotazy nejsou atomický snímek. |
| 6 | {"DND_wanted": false} | works=false a row nabídne Zapnout (_enable), nikoli otevření policy settings. Nepřepisovat přání bez stisku. |
| 7 | {"DND_wanted": true, "platformKnown": false} | works=null, row ukáže neznámý stav a nabídne systémové nastavení. Neznámo není povoleno ani potvrzená porucha. |
| 8 | {"DND_openPolicySettings": false} | Po mounted kontrole zobrazí ruční postup ve snackbar 8s a znovu zavolá_load. Osm sekund je zobrazení zprávy, ne timeout oprávnění. |
| 9 | {"lifecycle": "resumed"} | DND spustí nové_load bezawait; Battery nemá v této třídě observer resumed. Není obecný důkaz automatické aktualizace všech oprávnění. |
| 10 | {"DND_activeOrUnknown": true, "channelAudible": false} | Tento DND build stále pracuje s works=true; slyšitelnost jím není zahrnuta. Zelený bypass není end-to-end alarmový test. |
| 11 | {"pens": "neprázdný seznam jakéhokoli typu", "penType": "none"} | _loadPens po načtení předvyplní novopen6 přes cubit. Neurčuje se skutečný model pera ani nový PenConfig. |
| 12 | {"penType": "novopen_echo_plus"} | Builder zvolí EchoPlus dlaždici a zobrazí warning. Žádné fyzické čtení NFC se tady neprovádí. |
| 13 | {"pen.insulinType": "long"} | Karta zobrazí souhrn bez subtypePickeru. Jde o podmínku vykreslení, ne smazání existujícího subtypu. |
| 14 | {"pen.insulinSubtype": "neznámá wire hodnota"} | Dropdown initialValue=null a hintNeurčeno. Nejde o automatický výběr jiného inzulínu. |
| 15 | {"onChanged_v": null} | Callback se vrátí bez_setSubtype. Null výběr není příkaz vymazat uložený subtype. |
| 16 | {"subtype": "", "storage": "úspěch"} | _setSubtype nejprve uloží empty subtype do celého seznamu, pak přeskočí přímý serverPUT. Dropdown běžně nabízí neprázdné wire hodnoty; příklad vysvětluje privátní helper. |
| 17 | {"storage": "výjimka", "widget_mounted": true} | Po logu se UI vrátí na previous seznam a metoda se vrátí před subtypePUT. Lokální výjimka se v této větvi nepropaguje callerovi. |
| 18 | {"storage": "úspěch", "serverPUT": "výjimka"} | Lokální změna se zachová, serverová chyba se jen loguje. Není potvrzení serverové konzistence. |
| 19 | {"pen.name": "   ", "storage": "úspěch"} | Trim prázdného názvu přeskočí přímý subtypePUT; lokální uložení už proběhlo. penId není náhradou serverového klíče. |
| 20 | {"pen.name": "Syntetické pero A", "matching_penIds": 2} | Lokální comprehension změní obě stejné identity, přímé mapování je podle trim názvu argumentu. Žádná oprava duplicit se v tomto helperu neprovádí. |
| 21 | {"rapid_changes": "A pak B před dokončením prvního storage await"} | Kód neposkytuje vlastní zámek; dokončení nebo rollback starší operace může přepsat novější lokální/UI snímek. Popsána absence garance ze zdroje, nikoli pozorovaný incident. |
| 22 | {"trackingEnabled": true, "remainingU": 0, "needleTrackingEnabled": true, "needleInjectionCount": 0} | Souhrn ukáže zbývá 0U a jehla0.vpich; žádné známé nuly nevynechá. Formátování není dávkové doporučení. |

Návrat na [technický průchod průvodcem](../../technika/pruvodce-navigace.md) nebo [uživatelské první spuštění](../../uzivatel/prvni-spusteni.md).
