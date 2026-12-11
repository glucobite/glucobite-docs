# Stránka Přehledu a rozvržení

[Jak číst Přehled](../../uzivatel/prehled-obnova-a-karty.md) · [Technické souvislosti](../../technika/prehled-karty-a-obnova.md) · [Úplná mapa oblasti](prehled-reference.md)

Tato stránka vysvětluje vlastní jednotky současného zdroje včetně pomocných funkcí a callbacků. Prototypy zachovávají deklarované typy; neodvozené typy anonymních parametrů se nedoplňují odhadem. Čtení zdroje a analytické příklady nejsou novým spuštěním aplikace.

## Odpovědnost modulu

Stránka poskytne DashboardBloc, hlavičku, volbu období a pořadí karet. Úložiště a medicínské výpočty přebírá přes služby a bloc.

## Jednotky

<a id="symbol-8b1a74feffe3400f"></a>
### `DashboardPage`

**ID:** `SYMBOL-8b1a74feffe3400f`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:85`.

```dart
class DashboardPage extends StatelessWidget
```

**Účel:** Poskytuje vstupní obrazovku Přehledu a její bloc.

**Vstupy:** Flutter context a služby registrované v getIt.

**Výstup:** StatelessWidget DashboardPage.

**Postup:** build vytvoří BlocProvider a vnitřní _DashboardView.

**Účinky:** Samotná deklarace nevytváří datové dotazy.

**Chyby a meze:** Dostupnost jednotlivých hodnot závisí na bloc a připojených službách.

**Volající a návaznosti:** Router pro /dashboard uvnitř hlavní navigace.

**Životní cyklus a souběh:** Bloc patří životnímu cyklu vytvořeného provideru.

<a id="symbol-2d587e3c23cbd16a"></a>
### `DashboardPage.new`

**ID:** `SYMBOL-2d587e3c23cbd16a`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:86`.

```dart
const DashboardPage({super.key})
```

**Účel:** Vytvoří konfiguraci stránky Přehledu.

**Vstupy:** Volitelný Flutter key.

**Výstup:** Konstantní DashboardPage.

**Postup:** Předá key základnímu widgetu.

**Účinky:** Žádná síť ani lokální zápis.

**Chyby a meze:** Nekontroluje přihlášení; to zajišťuje navigační vrstva.

**Volající a návaznosti:** Router a případné widgetové sestavení stránky.

**Životní cyklus a souběh:** Immutable konfigurace; skutečný stav vytváří provider.

<a id="symbol-891007924e65f5d1"></a>
### `DashboardPage.build`

**ID:** `SYMBOL-891007924e65f5d1`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:89`.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví provider dat a vnitřní pohled Přehledu.

**Vstupy:** BuildContext; DI pro DAO, repository, sync, konektivitu a klienty.

**Výstup:** BlocProvider\<DashboardBloc> s _DashboardView.

**Postup:** Factory vytvoří bloc, přidá DashboardStarted a provider jej nabídne potomkům.

**Účinky:** Založí zpracování událostí bloc; datové účinky provádí ten.

**Chyby a meze:** Chybějící povinná DI registrace zde není zachycena.

**Volající a návaznosti:** Flutter build DashboardPage.

**Životní cyklus a souběh:** Provider řídí uzavření bloc při odstranění svého podstromu.

<a id="symbol-275a8b4c51e8676e"></a>
### `DashboardPage.build.@create:1`

**ID:** `SYMBOL-275a8b4c51e8676e`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:91`.

```dart
(_)
```

**Účel:** Vytvoří a odstartuje DashboardBloc pro provider.

**Vstupy:** Ignorovaný kontext a konkrétní služby getIt v těle factory.

**Výstup:** DashboardBloc po přidání DashboardStarted.

**Postup:** Předá glucoseDao, insulinDao, mealRepository, sync, connectivity, LLU, settings, profileRepository a Dio.

**Účinky:** Vytvoření bloc a zařazení startovací události.

**Chyby a meze:** Factory nevrací hotový výsledek synchronizace; chyby DI mohou vzniknout hned.

**Volající a návaznosti:** BlocProvider.create v DashboardPage.build.

**Životní cyklus a souběh:** Událost se zpracuje asynchronně v bloc; callback není opakovaný fetch při každém child buildu.

<a id="symbol-45655d97c2eedda7"></a>
### `_DashboardView`

**ID:** `SYMBOL-45655d97c2eedda7`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:107`.

```dart
class _DashboardView extends StatefulWidget
```

**Účel:** Odděluje vlastní UI stav Přehledu od jeho datového bloc.

**Vstupy:** Data se čtou přes provider a listenery ve State.

**Výstup:** StatefulWidget _DashboardView.

**Postup:** createState vytvoří _DashboardViewState.

**Účinky:** Deklarace sama nemění data.

**Chyby a meze:** Neobsahuje přístupovou bránu účtu.

**Volající a návaznosti:** DashboardPage.build.

**Životní cyklus a souběh:** Stav drží scroll a lifecycle, zatímco medicínské hodnoty přicházejí z bloc.

<a id="symbol-d728eaf8989f361e"></a>
### `_DashboardView.new`

**ID:** `SYMBOL-d728eaf8989f361e`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:108`.

```dart
const _DashboardView()
```

**Účel:** Vytvoří vnitřní widget Přehledu bez dalších parametrů.

**Vstupy:** Žádné vlastní argumenty.

**Výstup:** Konstantní _DashboardView.

**Postup:** Inicializuje výchozí widget.

**Účinky:** Bez I/O.

**Chyby a meze:** Žádná vlastní validace.

**Volající a návaznosti:** DashboardPage jako child provideru.

**Životní cyklus a souběh:** Stav se při prvním připojení vytvoří přes createState.

<a id="symbol-28e437a2da82c161"></a>
### `_DashboardView.createState`

**ID:** `SYMBOL-28e437a2da82c161`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:111`.

```dart
State<_DashboardView> createState()
```

**Účel:** Přidělí Přehledu vlastní stavový objekt.

**Vstupy:** Implicitně aktuální _DashboardView.

**Výstup:** State<_DashboardView>.

**Postup:** Vrátí novou _DashboardViewState.

**Účinky:** Konstrukce UI stavu.

**Chyby a meze:** Nevrací stav již jiné připojené obrazovky.

**Volající a návaznosti:** Flutter StatefulWidget lifecycle.

**Životní cyklus a souběh:** Framework následně spustí initState a build.

<a id="symbol-a96c3f5c1bf92a5f"></a>
### `_DashboardViewState`

**ID:** `SYMBOL-a96c3f5c1bf92a5f`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:114`.

```dart
class _DashboardViewState extends State<_DashboardView>
    with WidgetsBindingObserver
```

**Účel:** Vlastní scroll, posluchače nastavení a obnovu hlavní obrazovky.

**Vstupy:** DashboardBloc, AppSettingsNotifier, navrácení na začátek a lifecycle.

**Výstup:** Stateful prezentační řadič Přehledu.

**Postup:** Koordinuje startovní dialogy, foreground služby, notifikace a sestavení obsahu.

**Účinky:** Registruje observer/listenery a vyvolává delegované síťové či cache operace.

**Chyby a meze:** Vlastní resumed větev se liší od background gate nových karet a běží i po dialogu.

**Volající a návaznosti:** _DashboardView.createState a Flutter lifecycle.

**Životní cyklus a souběh:** Dispose uklidí scroll/listenery; neběží zde jednotné čekání na všechny foreground úlohy.

<a id="symbol-4688350b8f9c6e2b"></a>
### `_DashboardViewState.initState`

**ID:** `SYMBOL-4688350b8f9c6e2b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:128`.

```dart
void initState()
```

**Účel:** Připraví Přehled při jeho prvním připojení.

**Vstupy:** DI nastavení a foreground synchronizací, singleton rozložení.

**Výstup:** void; naplánované post-frame kontroly a aktivní listenery.

**Postup:** Založí NavratNaZacatek, přidá observer a settings listener, zajistí layout, spustí HC/Oura a odloží consent a contradiction kontroly.

**Účinky:** Registrace callbacků a spuštění delegovaných úloh.

**Chyby a meze:** Nepovinná HC se vyhledá guardem; jednotlivé async operace nejsou jednou transakcí.

**Volající a návaznosti:** Framework initState _DashboardViewState.

**Životní cyklus a souběh:** Post-frame callbacky se mohou vykonat později; consent kontroluje mounted.

<a id="symbol-854fb224edff40f3"></a>
### `_DashboardViewState.initState.@addPostFrameCallback:1`

**ID:** `SYMBOL-854fb224edff40f3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:145`.

```dart
(_)
```

**Účel:** Spustí consentové kontroly po prvním vykreslení.

**Vstupy:** Ignorovaný timestamp snímku a mounted.

**Výstup:** void; _runConsentStartupChecks spuštěno unawaited.

**Postup:** Při odpojené obrazovce skončí, jinak odstartuje sekvenci dialogů.

**Účinky:** Může prostřednictvím helperů otevřít dialogy.

**Chyby a meze:** Samotný callback nesbírá Future výsledek celé sekvence.

**Volající a návaznosti:** První WidgetsBinding.addPostFrameCallback v initState.

**Životní cyklus a souběh:** Zajišťuje až existující první frame a dostupný context.

<a id="symbol-2afae29926bdd332"></a>
### `_DashboardViewState.initState.@addPostFrameCallback:2`

**ID:** `SYMBOL-2afae29926bdd332`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:160`.

```dart
(_)
```

**Účel:** Po prvním snímku ověří rozpory zdrojů proti serveru.

**Vstupy:** Ignorovaný frame timestamp a singleton DataSourceContradictionNotifier.

**Výstup:** void; kontrola spuštěná unawaited.

**Postup:** Nejprve při !mounted skončí, jinak spustí unawaited checkFromServer bez změny hodnot bloc.

**Účinky:** Delegovaný serverový dotaz a případné upozornění notifieru.

**Chyby a meze:** Chování sítě a chyby určuje notifier, ne tento callback.

**Volající a návaznosti:** Druhý addPostFrameCallback v initState.

**Životní cyklus a souběh:** Jde o jednu startovní kontrolu; další je v resumed větvi.

<a id="symbol-d129bb3ef54379fb"></a>
### `_DashboardViewState._healthConnectForeground`

**ID:** `SYMBOL-d129bb3ef54379fb`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:167`.

```dart
HealthConnectForegroundSync? _healthConnectForeground()
```

**Účel:** Bezpečně získá volitelnou synchronizaci Health Connect.

**Vstupy:** getIt registrace HealthConnectForegroundSync.

**Výstup:** Instance služby nebo null, pokud není registrovaná.

**Postup:** Nejprve isRegistered, potom getIt.

**Účinky:** Jen lookup DI.

**Chyby a meze:** Neověřuje oprávnění systému ani funkční synchronizaci.

**Volající a návaznosti:** initState, dispose a lifecycle hlavního pohledu.

**Životní cyklus a souběh:** Vyhodnocuje aktuální registraci při každém zavolání.

<a id="symbol-cb739cd07bfb0dc4"></a>
### `_DashboardViewState._runConsentStartupChecks`

**ID:** `SYMBOL-cb739cd07bfb0dc4`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:175`.

```dart
Future<void> _runConsentStartupChecks()
```

**Účel:** Provede pořadí consentových kontrol při otevření Přehledu.

**Vstupy:** mounted, BuildContext a consentové služby.

**Výstup:** Future\<void>; při úspěchu aktualizuje zastavené účely.

**Postup:** Postupně intro, reconsent a appkaNecela; mezi kroky mounted; nakonec načte zastavené účely do stavu.

**Účinky:** Otevření dialogů a lokální _zastaveneUcely.

**Chyby a meze:** Intro má místní catch; nelze z tohoto těla odvozovat univerzální zachycení všech dalších helperů.

**Volající a návaznosti:** Post-frame consent callback.

**Životní cyklus a souběh:** Dialogy se čekají postupně; zánik obrazovky přeruší další kontextové kroky.

<a id="symbol-22a7c17630066fe0"></a>
### `_DashboardViewState._runConsentStartupChecks.@setState:1`

**ID:** `SYMBOL-22a7c17630066fe0`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:195`.

```dart
()
```

**Účel:** Zapíše právě zjištěné zastavené účely do UI.

**Vstupy:** Seznam zastavené z předchozí consent kontroly.

**Výstup:** void; _zastaveneUcely se změní.

**Postup:** Přiřadí získaný seznam v setState.

**Účinky:** Naplánuje přestavbu Přehledu.

**Chyby a meze:** Neprovádí nové ověření lhůty ani nemění serverový souhlas.

**Volající a návaznosti:** _runConsentStartupChecks po mounted guardu.

**Životní cyklus a souběh:** Snímek z dokončené kontroly, nikoli samostatně živý stream účelů.

<a id="symbol-b7da73a3d5c60d9b"></a>
### `_DashboardViewState.dispose`

**ID:** `SYMBOL-b7da73a3d5c60d9b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:203`.

```dart
void dispose()
```

**Účel:** Uklidí životní cyklus hlavního Přehledu.

**Vstupy:** NavratNaZacatek, ScrollController, app notifier a volitelná HC služba.

**Výstup:** void.

**Postup:** Dispose pomocníka a scrollu, odebere settings listener, oznámí HC background, odebere observer a zavolá super.

**Účinky:** Ukončení listenerů a delegovaný background přechod.

**Chyby a meze:** Neruší automaticky všechny už dříve spuštěné async operace.

**Volající a návaznosti:** Framework při odstranění _DashboardViewState.

**Životní cyklus a souběh:** Vlastníci jednotlivých služeb zůstávají mimo tento State.

<a id="symbol-e164a3613c596bc3"></a>
### `_DashboardViewState._onAppSettings`

**ID:** `SYMBOL-e164a3613c596bc3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:214`.

```dart
void _onAppSettings()
```

**Účel:** Promítne změnu nastavení do datového bloc.

**Vstupy:** mounted a DashboardBloc v contextu.

**Výstup:** void; DashboardSettingsUpdated zařazena, pokud je pohled připojen.

**Postup:** Guard mounted a bloc.add.

**Účinky:** Událost může vyvolat přepočet prezentačního stavu.

**Chyby a meze:** Sama nenastavuje ani neukládá hodnoty nastavení.

**Volající a návaznosti:** AppSettingsNotifier listener registrovaný v initState.

**Životní cyklus a souběh:** Událost se zpracuje později v bloc.

<a id="symbol-855311d162a20865"></a>
### `_DashboardViewState.didChangeAppLifecycleState`

**ID:** `SYMBOL-855311d162a20865`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:221`.

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

**Účel:** Obsluhuje přechody hlavního Přehledu do pozadí a popředí.

**Vstupy:** AppLifecycleState, bloc a služby pozadí/popředí.

**Výstup:** void; pro paused/resumed spustí příslušné delegace.

**Postup:** paused přidá ForegroundPaused a HC background; resumed přidá SettingsUpdated a ForegroundResumed, fetch CGM, HC/Oura, reconciliaci, pendingcartridge a kontrolu rozporů.

**Účinky:** Více nezávislých asynchronních úloh a událostí.

**Chyby a meze:** Tato větev nevyžaduje předchozí paused ani 60 s; neplést s ObnovaPrehledu.

**Volající a návaznosti:** WidgetsBinding observer hlavního pohledu.

**Životní cyklus a souběh:** Vše není awaitováno; pořadí volání neznamená pořadí dokončení služeb.

<a id="symbol-637a8898dc128288"></a>
### `_DashboardViewState.didChangeAppLifecycleState.@catchError:1`

**ID:** `SYMBOL-637a8898dc128288`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:258`.

```dart
(Object e)
```

**Účel:** Zaloguje chybu zpracování čekajících odečtů náplně při návratu.

**Vstupy:** Object e z Future vrácené InsulinCartridgeReminderService.checkPendingOnStartup.

**Výstup:** void po debugPrint.

**Postup:** Vypíše diagnostické hlášení se zachycenou výjimkou.

**Účinky:** Diagnostický log; žádná oprava skladových dat.

**Chyby a meze:** Tento catchError nepokrývá jiné foreground úlohy.

**Volající a návaznosti:** Resumed větev didChangeAppLifecycleState.

**Životní cyklus a souběh:** Zabrání neobslouženému dokončení právě této Future; retry určuje služba.

<a id="symbol-e01de5ad94fd5111"></a>
### `_DashboardViewState._reconcileNotifications`

**ID:** `SYMBOL-e01de5ad94fd5111`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:272`.

```dart
Future<void> _reconcileNotifications()
```

**Účel:** Nejprve sladí notifikace a poté čekající připomínku dávky.

**Vstupy:** BackgroundCgmService a lokální stav připomínek.

**Výstup:** Future\<void>.

**Postup:** Await reconcileScheduledNotifications v try/catch, pak await _reconcileDoseReminder.

**Účinky:** Delegované rušení/znovusladění plánů a zpracování pending.

**Chyby a meze:** Chyba první operace se loguje a nebrání druhému kroku.

**Volající a návaznosti:** Resumed větev hlavního Přehledu.

**Životní cyklus a souběh:** Pořadí je důležité pro doručení a deduplikaci; nejde o nový klinický výpočet.

<a id="symbol-54562607821ccb6a"></a>
### `_DashboardViewState._reconcileDoseReminder`

**ID:** `SYMBOL-54562607821ccb6a`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:287`.

```dart
Future<void> _reconcileDoseReminder()
```

**Účel:** Vyřídí případnou čekající událost připomínky dávky.

**Vstupy:** Lokální pending úložiště použité InsulinDoseReminderService.

**Výstup:** Future\<void>.

**Postup:** Await delegované pending zpracování v try/catch.

**Účinky:** Účinky určuje reminder služba; sama nevkládá inzulinovou dávku.

**Chyby a meze:** Chybu pouze diagnosticky vypíše, nezablokuje celé UI.

**Volající a návaznosti:** _reconcileNotifications až po sladění plánovaných notifikací.

**Životní cyklus a souběh:** Oddělené od navigace po klepnutí na oznámení v MainScaffold.

<a id="symbol-a6809bdb4800f3d4"></a>
### `_DashboardViewState.build`

**ID:** `SYMBOL-a6809bdb4800f3d4`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:296`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí hlavičku Přehledu, volbu období a datový obsah.

**Vstupy:** Bloc stav, sync stream, rozložení, lokální zastavené účely a scroll.

**Výstup:** Scaffold s AppBar a sloupcem ovladačů/obsahu.

**Postup:** Zobrazí avatar, úpravy, sync badge, 3/12/24 h a větvení loading/error/content.

**Účinky:** Callbacky umožňují navigaci, sync a události bloc; samotné sestavení nic neukládá.

**Chyby a meze:** Starý sync badge není totéž jako stará glykémie; null lastSync je zvláštní fallback.

**Volající a návaznosti:** Flutter build _DashboardViewState.

**Životní cyklus a souběh:** Reaktivní bloky se přestavují nezávisle podle svých streamů/listenable.

<a id="symbol-a47a12a7bbf2d252"></a>
### `_DashboardViewState.build.@builder:1`

**ID:** `SYMBOL-a47a12a7bbf2d252`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:305`.

```dart
(ctx)
```

**Účel:** Sestaví profilový avatar v kontextu hlavičky.

**Vstupy:** Builder ctx a profilová prezentační komponenta.

**Výstup:** Widget avataru s onTap.

**Postup:** Použije lokální kontext pro otevření /profile.

**Účinky:** Vykreslení; navigace až po klepnutí.

**Chyby a meze:** Neaktualizuje profil sám.

**Volající a návaznosti:** AppBar v _DashboardViewState.build.

**Životní cyklus a souběh:** Kontext pochází z vnitřního Builderu hlavičky.

<a id="symbol-8d1e0ae1d92642aa"></a>
### `_DashboardViewState.build.@builder:1.@onTap:1`

**ID:** `SYMBOL-8d1e0ae1d92642aa`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:307`.

```dart
()
```

**Účel:** Otevře profil po klepnutí na avatar.

**Vstupy:** Zachycený ctx.

**Výstup:** Výsledek context.push je předán Flutter callbacku bez vlastního zpracování.

**Postup:** Zavolá push('/profile').

**Účinky:** Přidá profil na navigační zásobník.

**Chyby a meze:** Návrat neprovádí v tomto callbacku explicitní fetch profilu.

**Volající a návaznosti:** Avatar onTap v builder:1.

**Životní cyklus a souběh:** Navigace je interakce uživatele, ne počáteční vedlejší účinek buildu.

<a id="symbol-8a9cb945a3558440"></a>
### `_DashboardViewState.build.@onPressed:1`

**ID:** `SYMBOL-8a9cb945a3558440`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:341`.

```dart
()
```

**Účel:** Otevře editor pořadí a viditelnosti karet.

**Vstupy:** Context Přehledu.

**Výstup:** void; Future editoru spuštěná unawaited.

**Postup:** Deleguje openDashboardLayoutEditor.

**Účinky:** Otevření modálního editoru; zápisy layoutu provádí editor/store.

**Chyby a meze:** Nemá vlastní tlačítko pro potvrzení ani rollback.

**Volající a návaznosti:** AppBar tlačítko Upravit přehled.

**Životní cyklus a souběh:** Změny se propíší přes DashboardLayoutStore listenable.

<a id="symbol-952094f56de051f1"></a>
### `_DashboardViewState.build.@builder:2`

**ID:** `SYMBOL-952094f56de051f1`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:350`.

```dart
(context, snapshot)
```

**Účel:** Vykreslí stáří posledního dokončeného syncu.

**Vstupy:** AsyncSnapshot<DateTime?>, fallback SyncService.lastSyncTime a partial příznak.

**Výstup:** Kliknutelný badge s časem a barvou.

**Postup:** Null zobrazí cgmAgo(0); jinak <1 min/minuty/hodiny/dny; stale je inMinutes>15 a má přednost před partial.

**Účinky:** Jen čtení stavu a vytvoření onTap pro sync.

**Chyby a meze:** Čerstvý sync nezaručuje čerstvé CGM; budoucí čas padá do <1 min.

**Volající a návaznosti:** StreamBuilder nad SyncService.lastSyncStream v hlavní hlavičce.

**Životní cyklus a souběh:** Čas se počítá při buildu, badge zde nemá samostatný tikající časovač.

<a id="symbol-bb7438482e6cc5a7"></a>
### `_DashboardViewState.build.@builder:2.@onTap:1`

**ID:** `SYMBOL-bb7438482e6cc5a7`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:399`.

```dart
()
```

**Účel:** Ručně vyžádá synchronizaci klepnutím na časový badge.

**Vstupy:** DI SyncService bez vlastních vstupních hodnot.

**Výstup:** Future sync se v callbacku nečeká.

**Postup:** Zavolá getIt\<SyncService>().sync().

**Účinky:** Spustí delegovanou synchronizaci.

**Chyby a meze:** Nejde o potvrzení, že byly obnoveny všechny serverové karty; chyby řeší služba.

**Volající a návaznosti:** onTap badge ve StreamBuilderu posledního syncu.

**Životní cyklus a souběh:** Průběh mohou ukázat navazující sync indikátory a stream, ne návrat tohoto callbacku.

<a id="symbol-f6493529d8471d58"></a>
### `_DashboardViewState.build.@selector:1`

**ID:** `SYMBOL-f6493529d8471d58`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:439`.

```dart
(state)
```

**Účel:** Vybere časové okno potřebné pro ovladač období.

**Vstupy:** DashboardState.

**Výstup:** int selectedHours.

**Postup:** Vrátí state.selectedHours.

**Účinky:** Bez zápisu.

**Chyby a meze:** Nevaliduje povolené hodnoty ani nevypočítává statistiky.

**Volající a návaznosti:** BlocSelector v _DashboardViewState.build.

**Životní cyklus a souběh:** Omezí překreslení ovladače na změnu vybraného období.

<a id="symbol-793db1e8b9fff18c"></a>
### `_DashboardViewState.build.@builder:3`

**ID:** `SYMBOL-793db1e8b9fff18c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:440`.

```dart
(context, selectedHours)
```

**Účel:** Sestaví skupinu tlačítek 3, 12 a 24 hodin.

**Vstupy:** context a selectedHours z BlocSelectoru.

**Výstup:** Widget s interaktivními volbami.

**Postup:** Projde pevné [3,12,24], zvýrazní rovnost a vytvoří jednotlivé dlaždice.

**Účinky:** Vytvoří callbacky pro DashboardPeriodChanged.

**Chyby a meze:** Neslibuje data pro celé zvolené období, pokud chybějí měření.

**Volající a návaznosti:** BlocSelector.builder pro období.

**Životní cyklus a souběh:** Změna dat bez změny selectedHours nemusí tento selector překreslit.

<a id="symbol-46acb7fe62fdcc93"></a>
### `_DashboardViewState.build.@builder:3.@map:1`

**ID:** `SYMBOL-46acb7fe62fdcc93`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:454`.

```dart
(hours)
```

**Účel:** Vytvoří jednu volbu časového okna.

**Vstupy:** hours z pevné trojice a zachycené selectedHours/context.

**Výstup:** Widget s textem hodin a aktivním stylem.

**Postup:** Určí isSelected, styl a onTap událost.

**Účinky:** Samotná map funkce nic nesynchronizuje.

**Chyby a meze:** Neodvozuje časový rozsah podle nejstaršího dostupného bodu.

**Volající a návaznosti:** Map nad [3,12,24] v builder:3.

**Životní cyklus a souběh:** Identita callbacku je volba období, ne obecně libovolná map funkce.

<a id="symbol-3e845f40bf89d1b4"></a>
### `_DashboardViewState.build.@builder:3.@map:1.@onTap:1`

**ID:** `SYMBOL-3e845f40bf89d1b4`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:458`.

```dart
()
```

**Účel:** Změní požadované období grafu a statistik.

**Vstupy:** Zachycené hours 3/12/24.

**Výstup:** void po přidání DashboardPeriodChanged.

**Postup:** Předá hours do bloc.add.

**Účinky:** Spustí datový přechod v DashboardBloc.

**Chyby a meze:** Sama nemaže historická data ani neomezuje stahování na tento rozsah.

**Volající a návaznosti:** onTap jedné volby období.

**Životní cyklus a souběh:** Zobrazení se změní po novém stavu bloc.

<a id="symbol-fd7b02d6544f3054"></a>
### `_DashboardViewState.build.@builder:4`

**ID:** `SYMBOL-fd7b02d6544f3054`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:489`.

```dart
(context, state)
```

**Účel:** Rozliší načítání, chybu a obsah Přehledu.

**Vstupy:** DashboardState z vnějšího BlocBuilderu.

**Výstup:** Spinner, chybový obsah nebo ValueListenableBuilder rozložení.

**Postup:** Nejprve state.status == DashboardStatus.loading, potom DashboardStatus.error; jinak předá stav do obsahu s aktuálním layoutem.

**Účinky:** Žádný zápis; vytvoření reaktivního podstromu.

**Chyby a meze:** Chybová větev může zabránit zobrazení i jinak dostupných lokálních karet.

**Volající a návaznosti:** BlocBuilder v hlavním Expanded obsahu.

**Životní cyklus a souběh:** Obsah je platný pro právě dodaný snapshot bloc.

<a id="symbol-d8a4d651d827458d"></a>
### `_DashboardViewState.build.@builder:4.@builder:1`

**ID:** `SYMBOL-d8a4d651d827458d`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:509`.

```dart
(context, layout, _)
```

**Účel:** Promítne změnu pořadí/viditelnosti do obsahu.

**Vstupy:** context, DashboardLayout layout a zachycený DashboardState.

**Výstup:** _DashboardContent se state, zastavenými účely, layoutem a scroll controllerem.

**Postup:** Pouze předá parametry novému immutable widgetu.

**Účinky:** Přestavba karet může změnit jejich připojení; klíče chrání identitu přesunu.

**Chyby a meze:** Nevykonává persistenci layoutu.

**Volající a návaznosti:** Vnitřní ValueListenableBuilder v builder:4.

**Životní cyklus a souběh:** Obsah reaguje na DashboardLayoutStore bez restartu obrazovky.

<a id="symbol-eee31037222c9052"></a>
### `_DashboardContent`

**ID:** `SYMBOL-eee31037222c9052`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:526`.

```dart
class _DashboardContent extends StatelessWidget
```

**Účel:** Skládá pevné a nastavitelné části Přehledu.

**Vstupy:** DashboardState, zastaveneUcely, DashboardLayout, volitelný ScrollController.

**Výstup:** StatelessWidget obsahu.

**Postup:** build nejprve řeší prázdné CGM, pak pevný blok a karty podle order/renderOf.

**Účinky:** Vytváří interaktivní podstrom; vlastní data neukládá.

**Chyby a meze:** Empty stav vynechá i jiné karty; skrytí závisí také na vlastních podmínkách každé karty.

**Volající a návaznosti:** Layout builder hlavního pohledu.

**Životní cyklus a souběh:** Pořadí/viditelnost patří store, nikoli tomuto widgetu.

<a id="symbol-f17b5b9050206c83"></a>
### `_DashboardContent.new`

**ID:** `SYMBOL-f17b5b9050206c83`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:548`.

```dart
const _DashboardContent({
    required this.state,
    this.zastaveneUcely = const [],
    this.layout = DashboardLayout.defaults,
    this.scrollController,
  })
```

**Účel:** Přijme aktuální data a rozvržení obsahu.

**Vstupy:** Povinný state, výchozí prázdné zastavené účely, defaults layout a nullable scrollController.

**Výstup:** Konstantní _DashboardContent.

**Postup:** Uloží hodnoty jako final pole.

**Účinky:** Bez fetchů a úložných zápisů.

**Chyby a meze:** Neověřuje obsah seznamů; odpovědnost mají zdroje dat.

**Volající a návaznosti:** Vnitřní layout builder hlavního Přehledu.

**Životní cyklus a souběh:** Každá konfigurace je snapshot; změna přijde novým widgetem.

<a id="symbol-245e9ef6c6ae40ec"></a>
### `_DashboardContent.build`

**ID:** `SYMBOL-245e9ef6c6ae40ec`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:556`.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí všechny dosažitelné karty Přehledu ve správném pořadí.

**Vstupy:** state, layout, jazyk, theme a MediaQuery insets.

**Výstup:** Empty setup stav nebo ListView s pevnými/volitelnými částmi.

**Postup:** Spočítá maximum spodních insetů; při !hasAnyData a currentGlucose == null vrátí empty stav. Jinak řadí CGM, od commitu 6e7f910f1 (16. 11. 2026; v APK 1.46.2+62, nainstalované u majitele 17. 11. 2026) hned za ní const DarovaniKarta() s jednorázovou nabídkou darování dat (zda se ukáže, rozhoduje sama karta; v APK 1.46.1+61 je nabídka uvnitř CGM karty), upozornění při skrytém IOB, pizza dotaz, zrušenou připomínku, prioritní otázku, pruh zastavených účelů, podmíněnou léčbu hypa při value < 4, pruh karantény záznamů z jiného serveru (`KarantenaPruh`; bez karantény nic, nejde skrýt ani přesunout), nemocový banner a přesouvatelné karty z layout.order; končí odkazem skrytých karet.

**Účinky:** Tlačítka navigují nebo vyvolají delegované editory. Podřízená DarovaniKarta (na tomto místě od 6e7f910f1, tj. od APK 1.46.2+62) si sama čte a zapisuje vlastní klíče SharedPreferences a ptá se serveru na stav darování.

**Chyby a meze:** Práh vstupu léčby je <4.0, zvýraznění uvnitř <3.9; nad hodinu nepředá číslo.

**Volající a návaznosti:** Flutter při sestavení _DashboardContent z hlavního layout builderu; výpočetní data dodává DashboardBloc.

**Životní cyklus a souběh:** ListView zachovává scroll přes controller a přesuny přes KeyedSubtree id/index.

<a id="symbol-76a22d0fb660b246"></a>
### `_DashboardContent.build.@reduce:1`

**ID:** `SYMBOL-76a22d0fb660b246`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:567`.

```dart
(a, b)
```

**Účel:** Vybere největší spodní systémové odsazení.

**Vstupy:** Dvojice double a, b z viewInsets/viewPadding/systemGestureInsets.

**Výstup:** double větší z obou.

**Postup:** Porovná a>b a vrátí příslušnou hodnotu.

**Účinky:** Žádný zápis.

**Chyby a meze:** Hodnoty nesčítá; přídavný prostor přidává až rodičovský build.

**Volající a návaznosti:** Reduce trojice MediaQuery spodních insetů.

**Životní cyklus a souběh:** Čistá redukce při sestavení obsahu.

<a id="symbol-07a8e6338be356bd"></a>
### `_DashboardContent.build.@onPressed:1`

**ID:** `SYMBOL-07a8e6338be356bd`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:598`.

```dart
()
```

**Účel:** Z prázdného Přehledu otevře nastavení připojení.

**Vstupy:** context; tlačítko z empty state.

**Výstup:** Future navigace bez vlastního zpracování výsledku.

**Postup:** pushNamed('settings').

**Účinky:** Otevření Nastavení.

**Chyby a meze:** Neotevírá přímo přihlášení Libre a samo nenakonfiguruje zdroj.

**Volající a návaznosti:** dashboardEmptySetupLlu onPressed.

**Životní cyklus a souběh:** Po návratu data obnovují příslušné služby a bloc.

<a id="symbol-8cd3ee9c9c278253"></a>
### `_DashboardContent.build.@onChosen:1`

**ID:** `SYMBOL-8cd3ee9c9c278253`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:676`.

```dart
()
```

**Účel:** Po zvolení prioritního senzoru znovu načte preferenci do bloc.

**Vstupy:** Zachycený DashboardBloc v contextu.

**Výstup:** void; reloadCgmPreference spuštěno unawaited.

**Postup:** Předá řízení metodě bloc bez změny dávky.

**Účinky:** Nové načtení preference a přestavba navazujícího CGM stavu.

**Chyby a meze:** Callback volá prioritní karta jen při mounted; úspěch serverového mirroru není podmínkou lokální volby.

**Volající a návaznosti:** CgmPriorityPromptCard.onChosen v pevném bloku.

**Životní cyklus a souběh:** Lokální účinek může nastat před dokončením síťového odeslání.

<a id="symbol-7cf0c5ecf1b9bd52"></a>
### `_DashboardContent.build.@onEdit:1`

**ID:** `SYMBOL-7cf0c5ecf1b9bd52`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:744`.

```dart
()
```

**Účel:** Z patičky skrytých karet otevře editor rozvržení.

**Vstupy:** context a kliknutí na Upravit.

**Výstup:** void; unawaited editor.

**Postup:** Zavolá openDashboardLayoutEditor.

**Účinky:** Otevře editor sdílený s tlačítkem v hlavičce.

**Chyby a meze:** Neodkrývá automaticky všechny karty a sám nic neukládá.

**Volající a návaznosti:** DashboardHiddenFooter.onEdit při hiddenCount>0.

**Životní cyklus a souběh:** Výsledek editoru se propíše přes store listenable.

<a id="symbol-3c16e02661db7765"></a>
### `_DashboardContent._movableCard`

**ID:** `SYMBOL-3c16e02661db7765`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:751`.

```dart
List<Widget> _movableCard(
    BuildContext context,
    AppLocalizations l10n,
    String id,
    DashboardCardRender render,
  )
```

**Účel:** Přeloží jednu položku rozvržení na konkrétní widgety.

**Vstupy:** context, l10n, id karty a DashboardCardRender.

**Výstup:** List\<Widget>, prázdný při none/neznámé ID nebo chybějícím Garminu.

**Postup:** Přepne iob/cartridge/sensor/supplies/Garmin/Oura/morning/TIR/appointment/recent, warning varianty a samostatné mezery.

**Účinky:** Vytváří UI včetně integračních bran a callbacků.

**Chyby a meze:** Skrytá karta může mít varovnou variantu; Garmin/Oura dále respektují záměr použití.

**Volající a návaznosti:** Loop layout.order v build obsahu.

**Životní cyklus a souběh:** Klíč id+index přiřazuje rodič, nikoli tento helper.

<a id="symbol-07735415ce5b124a"></a>
### `_DashboardContent._movableCard.@builder:1`

**ID:** `SYMBOL-07735415ce5b124a`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:815`.

```dart
(context, intent)
```

**Účel:** Použije záměr Garminu před sestavením jeho karty.

**Vstupy:** WearableIntent intent, context a zachycená Garmin data.

**Výstup:** Shrink při dontUse, jinak sloupec s kartou/mezí.

**Postup:** Pro dontUse skončí; jinak předá paused a slots listenable.

**Účinky:** Samotné zobrazení nemění glykémické alarmy ani IOB.

**Chyby a meze:** Null intent pokračuje výchozí zobrazovací větví; není potvrzením dostupnosti dat.

**Volající a návaznosti:** WearableIntentGate.builder v Garmin větvi movableCard.

**Životní cyklus a souběh:** Brána reaguje na záměr nezávisle na pořadí layoutu.

<a id="symbol-82c6dca08812209f"></a>
### `_DashboardContent._movableCard.@builder:1.@builder:1`

**ID:** `SYMBOL-82c6dca08812209f`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:823`.

```dart
(context, slots, _)
```

**Účel:** Promítne vybrané Garmin sloty do karty.

**Vstupy:** List\<String> slots a zachycený intent/data/context.

**Výstup:** GarminCiqDashboardCard.

**Postup:** Předá data, paused, slots a onLongPress editor.

**Účinky:** Vytvoří interakci s editorem; nic neukládá.

**Chyby a meze:** Výpočty slotů a jejich freshness patří Garmin komponentě.

**Volající a návaznosti:** ValueListenableBuilder garminSlots.

**Životní cyklus a souběh:** Přestaví kartu při změně seznamu slotů.

<a id="symbol-d6e8117ee949202c"></a>
### `_DashboardContent._movableCard.@builder:1.@builder:1.@onLongPress:1`

**ID:** `SYMBOL-d6e8117ee949202c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:827`.

```dart
()
```

**Účel:** Otevře rozvržení dlouhým stiskem Garmin karty.

**Vstupy:** context této karty.

**Výstup:** void; Future editoru spuštěná unawaited.

**Postup:** Deleguje openDashboardLayoutEditor.

**Účinky:** Otevře stejný editor Přehledu.

**Chyby a meze:** Není to změna konfigurace hodinek ani jejich přenosových oprávnění.

**Volající a návaznosti:** GarminCiqDashboardCard.onLongPress.

**Životní cyklus a souběh:** Účinek je UI navigace vyvolaná gestem.

<a id="symbol-0504c56bcb61b41b"></a>
### `_DashboardContent._movableCard.@builder:2`

**ID:** `SYMBOL-0504c56bcb61b41b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:852`.

```dart
(context, intent)
```

**Účel:** Použije záměr Oury před vytvořením odznaku.

**Vstupy:** WearableIntent? intent.

**Výstup:** Shrink při dontUse, jinak _OuraReadinessBadge.

**Postup:** Jediným ternárním rozhodnutím nevytvoří odznak pro dontUse.

**Účinky:** Nepřítomný widget nespustí svůj Oura loader.

**Chyby a meze:** pause nemá v tomto odznaku zvláštní ztišující větev; data sama nejsou dohled zdroje.

**Volající a návaznosti:** WearableIntentGate.builder v Oura větvi.

**Životní cyklus a souběh:** Záměr řídí připojení odznaku a tím jeho vlastní lifecycle.

## Datová pole a konstanty

Pole nejsou nové spustitelné symboly. Typy, nullability a deklarované inicializátory pocházejí z jediného uloženého syntaktického inventáře. Konstruktorové defaulty a praktický význam doplňují jednotlivé kontrakty.

### `_DashboardViewState._appNotifier`

**Typ:** `AppSettingsNotifier?`. Inicializace je popsána v kontraktu.

Zachycený AppSettingsNotifier pro odběr změn nastavení.

Nullable pole State; initState provádí povinné nehlídané DI načtení getIt\<AppSettingsNotifier>(). Listener přidá initState a odebere dispose; služba se zde nedisponuje.

### `_DashboardViewState._scroll`

**Typ:** `ScrollController`. **Deklarovaný inicializátor:** `ScrollController()`.

Controller hlavního ListView pro zachování scrollu a návrat na začátek.

Final vytvořený stavem, předává se obsahu a dispose uklízí tento vlastněný controller.

### `_DashboardViewState._navrat`

**Typ:** `NavratNaZacatek`. Inicializace je popsána v kontraktu.

Pomocník navrácení na začátek záložky Přehled.

Late final inicializovaný v initState; dispose před scroll controllerem.

### `_DashboardViewState._zastaveneUcely`

**Typ:** `List<ConsentStoppedPurpose>`. **Deklarovaný inicializátor:** `const []`.

Poslední zjištěný seznam účelů zastavených serverem po lhůtě.

Default prázdný, mění startovní consent sekvence; není součást DashboardBloc ani živého serverového streamu.

### `_DashboardContent.state`

**Typ:** `DashboardState`. Inicializace je popsána v kontraktu.

Úplný datový snapshot bloc pro obsah Přehledu.

Povinný final DashboardState z rodičovského builderu; vlastníkem výpočtů je bloc.

### `_DashboardContent.zastaveneUcely`

**Typ:** `List<ConsentStoppedPurpose>`. Inicializace je popsána v kontraktu.

Předaný seznam zastavených účelů pro trvalý pruh.

Final s default prázdným seznamem v konstruktoru; neprázdný vykreslí PasekAppkaNebeziCela.

### `_DashboardContent.layout`

**Typ:** `DashboardLayout`. Inicializace je popsána v kontraktu.

Uspořádání a pravidla viditelnosti přesouvatelných karet.

Final DashboardLayout, default defaults; skutečné změny vlastní DashboardLayoutStore a editor.

### `_DashboardContent.scrollController`

**Typ:** `ScrollController?`. Inicializace je popsána v kontraktu.

Sdílený controller scrollu z rodičovského stavu.

Nullable final; obsah jej nedisponuje, vlastníkem je _DashboardViewState.
