# Reference stránky nastavení oznámení

[Zápisy,ovladače a oprávnění](../../technika/nastaveni-oznameni.md)

Celý aktuální soubor má 1347 řádků a 115 dosud nepopsaných definic: 8 tříd, 6 konstruktorů, 19 metod, 80 callbacků, 1 enum a 1 funkci. Čtyři enum hodnoty mají vlastní vysvětlení v jeho kartě; nevyrábí se jim další ID. Scope nemá vlastní getter. Všechna původní ID/signatury/UTF-16 spany zůstávají; 0 aliasů/identity overrides.

Ke 24. říjnu 2026 source-only: parser jednou 115/0. Žádný původní helper, Flutter widget, permission request, notification diagnostic, prefs, secure storage, DB, účet nebo HTTP nebyl vykonán. 80 callback rolí popisuje konkrétní UI funkci, nikoli nový provozní výsledek.

## Již existující autority

| Závislost | Zachovaná karta |
|---|---|
| `AppSettingsSyncService.markUserSet` | [Původní význam](obnova-nastaveni.md#symbol-387dea89280ccc52) |
| `UserSettingsService.setPostMealCheckEnabled` | [Původní význam](mistni-nastaveni.md#symbol-647aed19c95cdeed) |
| `UserSettingsService.setUpozorneniKorekceEnabled` | [Původní význam](mistni-nastaveni.md#symbol-128cd4f8e566ba0b) |
| `UserSettingsService.setAlarmHypoEnabled` | [Původní význam](mistni-nastaveni.md#symbol-759e2a6ab4872c9f) |
| `UserSettingsService.setAlarmHypoThreshold` | [Původní význam](mistni-nastaveni.md#symbol-e27004562b520f7c) |
| `UserSettingsService.setAlarmHyperEnabled` | [Původní význam](mistni-nastaveni.md#symbol-6462248a65799f90) |
| `UserSettingsService.setAlarmHyperThreshold` | [Původní význam](mistni-nastaveni.md#symbol-5e743ee3415c799f) |
| `UserSettingsService.setAlertRisingThreshold` | [Původní význam](mistni-nastaveni.md#symbol-42eddadf66fb46ae) |
| `UserSettingsService.setAlertFallingThreshold` | [Původní význam](mistni-nastaveni.md#symbol-6de416f7f332dc27) |
| `UserSettingsService.pushPostMealThreshold` | [Původní význam](mistni-nastaveni.md#symbol-5358475d5152d779) |
| `UserSettingsService.flushPendingPostMealThreshold` | [Původní význam](mistni-nastaveni.md#symbol-9d39b10c91e7fae6) |
| `UserSettingsService.resolvePostMealThreshold` | [Původní význam](mistni-nastaveni.md#symbol-00548818765296c0) |
| `SettingsCubit.loadSettings` | [Původní význam](nastaveni-stav.md#symbol-712be6d4a73d0f2c) |
| `NotificationCenter.tapTargetFor` | [Původní význam](prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c) |
| `InsulinDoseReminderService.checkAndReschedule` | [Původní význam](denni-pripominka-stav.md#symbol-a143683407b6edea) |
| `InsulinDoseReminderService.runNotificationDiagnostics` | [Původní význam](denni-pripominka-stav.md#symbol-ac9da3ca6ede3f05) |
| `BpReminderService.checkAndReschedule` | [Původní význam](pripominky-zivotni-cyklus.md#symbol-f6154b2fc431f79c) |
| `PizzaEffectReminderService.onNotificationsDisabled` | [Původní význam](pizza-pripominky.md#symbol-7c450f611dc2930d) |
| `PizzaEffectReminderService.textZrusenePripominky` | [Původní význam](pizza-pripominky.md#symbol-b5a0a69a0c66adce) |

<a id="symbol-9c13a2b9123e4426"></a>
### `NotificationsPage`

**ID:** `SYMBOL-9c13a2b9123e4426` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:28`

```dart
class NotificationsPage extends StatelessWidget
```

Definuje stránku nastavení oznámení s lazy providerem SettingsCubit a vlastním stavovým obsahem.

**Vstupy:** Widget key a BuildContext; create callback požaduje pět GetIt závislostí SettingsCubit.

**Výstup:** StatelessWidget pro route /notifications; build vrací BlocProvider s _NotificationsView.

**Postup:** Provider má callback SettingsCubit(..)..loadSettings(), ale lazy není přepsáno a v lokálním flutter_bloc 8.1.6 je true. Vlastní View, StatusBanner a DataSourcesLinkTile v přečteném subtree SettingsCubit nečtou.

**Vedlejší účinky:** Sama konstrukce widgetu nespustí loadSettings. Vlastní View.initState naopak spouští _loadAll nezávisle na cubitu; permission tile má další vlastní čtení.

**Chyby a meze:** Nelze z cascade uvnitř create slíbit bezpodmínečný load cubitu při build. Hodnoty viditelného UI nejsou odvozené z jeho state; nemá zde BlocBuilder/Listener.

**Volající a návaznosti:** AppRouter /notifications; MenuPage odkaz. Build používá _NotificationsView a samostatné pomocné widgety.

**Čas a souběh:** Provider vytváří a zavírá cubit podle svého lifecycle jen pokud byl skutečně vytvořen; stránka má vlastní průběžně nastavované snapshoty.

<a id="symbol-2375e01df6a449d9"></a>
### `NotificationsPage.new`

**ID:** `SYMBOL-2375e01df6a449d9` · **Druh:** constructor · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:29`

```dart
const NotificationsPage({super.key})
```

Vytvoří stránku oznámení bez datových parametrů.

**Vstupy:** Volitelný super.key.

**Výstup:** const NotificationsPage.

**Postup:** Předá key StatelessWidget; nečte nastavení ani oprávnění.

**Vedlejší účinky:** Pouze widget konfigurace.

**Chyby a meze:** Neověří GetIt registrace, OS nebo lokalizace potřebné později.

**Volající a návaznosti:** AppRouter builder pro /notifications.

**Čas a souběh:** Konstruktor nestartuje load nebo plánování.

<a id="symbol-8427b869edcd0938"></a>
### `NotificationsPage.build`

**ID:** `SYMBOL-8427b869edcd0938` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:32`

```dart
Widget build(BuildContext context)
```

Zabalí vlastní UI do provideru, jehož create callback definuje konstrukci SettingsCubit.

**Vstupy:** BuildContext, GetIt služby odkazované až uvnitř create.

**Výstup:** BlocProvider\<SettingsCubit> s const _NotificationsView.

**Postup:** Předá create callback s pěti závislostmi a cascade loadSettings; child je nezávislá StatefulView. Parametr lazy zůstane true podle lokální knihovny.

**Vedlejší účinky:** Sestavení stromu. Teprve případné vyžádání cubitu může spustit jeho loadSettings; viditelné local fields se načtou ve View.

**Chyby a meze:** Bez vlastní chyby/loading větve pro vytvoření cubitu. Jeho výsledek se zde nebinduje do UI, nepublikuje se stream.

**Volající a návaznosti:** Flutter při otevření NotificationsPage; callback create má vlastní kartu.

**Čas a souběh:** Synchronní build bez await; není dokladem, že create callback vůbec proběhl.

<a id="symbol-b1b62ac4193bdc84"></a>
### `NotificationsPage.build.@create:1`

**ID:** `SYMBOL-b1b62ac4193bdc84` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:34`

```dart
(_)
```

Vytvoří SettingsCubit z konkrétních DI závislostí, pokud si ho lazy provider vyžádá.

**Stálá role callbacku:** `notifications.provider.create-settings-cubit`

**Vstupy:** Nepoužitý callback kontext; GetIt UserSettingsService, AuthRepository, AppSettingsNotifier, LibreLinkUpService, ProfileRepository.

**Výstup:** SettingsCubit; cascade vrací cubit, nikoli Future loadSettings.

**Postup:** Konstruuje cubit s pěti named dependency argumenty a zavolá ..loadSettings() bez await.

**Vedlejší účinky:** Pouze při skutečném vytvoření může loader číst secure nastavení a emitovat state; nejde o _loadAll viditelných fields.

**Chyby a meze:** GetIt/constructor chyby zde catch nemá, load Future se nečeká. Lazy true a absence readeru ve zkontrolovaném subtree znamená, že spuštění nelze z build samotného slíbit.

**Volající a návaznosti:** BlocProvider.create definovaný NotificationsPage.build; lokální flutter_bloc 8.1.6 má default lazy true.

**Čas a souběh:** Knihovna ho volá při požadavku na poskytovanou instanci a později created cubit zavírá; není přímý souběžný loader každého buildu.

<a id="symbol-96acd79a8c4afa74"></a>
### `_NotificationsView`

**ID:** `SYMBOL-96acd79a8c4afa74` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:46`

```dart
class _NotificationsView extends StatefulWidget
```

Oddělí stavové nastavení od obalového provideru.

**Vstupy:** Bez konstruktorových dat.

**Výstup:** StatefulWidget s _NotificationsViewState.

**Postup:** createState vytvoří State s přednastavenými lokálními hodnotami.

**Vedlejší účinky:** Po mount jeho initState spustí vlastní _loadAll.

**Chyby a meze:** Nepřijímá SettingsCubit ani již obnovený serverový snapshot.

**Volající a návaznosti:** NotificationsPage.build jako child provideru.

**Čas a souběh:** Každý nový State začne z deklarovaných defaultů, nikoli z přeneseného seznamu.

<a id="symbol-e25e5067a4463a03"></a>
### `_NotificationsView.new`

**ID:** `SYMBOL-e25e5067a4463a03` · **Druh:** constructor · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:47`

```dart
const _NotificationsView()
```

Vytvoří soukromý stavový obsah stránky bez argumentů.

**Vstupy:** Žádné explicitní parametry.

**Výstup:** const _NotificationsView.

**Postup:** Prázdný konstruktor widgetu.

**Vedlejší účinky:** Bez I/O nebo plánování.

**Chyby a meze:** Nevaliduje defaulty/úložiště; jejich čtení je pozdější.

**Volající a návaznosti:** NotificationsPage.build.

**Čas a souběh:** Nevytváří asynchronní operaci nebo účetní generaci.

<a id="symbol-7c8ba1986a44da45"></a>
### `_NotificationsView.createState`

**ID:** `SYMBOL-7c8ba1986a44da45` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:50`

```dart
State<_NotificationsView> createState()
```

Přidělí View vlastní lokální hodnoty ovládacích prvků.

**Vstupy:** Framework volá bez dalších argumentů.

**Výstup:** _NotificationsViewState jako State<_NotificationsView>.

**Postup:** Vytvoří nový State; field defaulty budou viditelné ještě před asynchronním _loadAll.

**Vedlejší účinky:** Alokace bez přístupu k úložišti.

**Chyby a meze:** Nevytváří chybový nebo načítací model jako SettingsState.

**Volající a návaznosti:** Flutter při připojení _NotificationsView.

**Čas a souběh:** Neobnovuje starý State po zániku widgetu.

<a id="symbol-3e7fbfb975d5f5f1"></a>
### `_NotificationsViewState`

**ID:** `SYMBOL-3e7fbfb975d5f5f1` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:53`

```dart
class _NotificationsViewState extends State<_NotificationsView>
```

Řídí lokální alarmové přepínače, prahy a BP/dávkové připomínky nezávisle na SettingsCubit state.

**Vstupy:** Výchozí field hodnoty, prefs, UserSettingsService, profil a samostatné připomínkové služby.

**Výstup:** Scaffold s ListView a callbacky pro konkrétní změny; bez souhrnného Save tlačítka.

**Postup:** _loadAll po etapách doplní prefs, pera, dva secure bool a postMeal threshold. Build propojí každý ovladač s jeho vlastním setterem nebo helperem a někde následným přepočtem plánu. Od commitu `5bc4eda02` (APK 1.48.0+64) jsou popisky všech sekcí obrazovky z lokalizace (cs/sk/en).

**Vedlejší účinky:** Může psát prefs/secure storage, profilový PUT, označení vědomé změny, cancel či reschedule a aktivní diagnostiku. Source-only blok tyto akce neprovedl.

**Chyby a meze:** Nemá společný loading/error/busy flag, rollback, zámek, request ID, account/generation guard nebo dispose. Ne všechny write cesty volají markUserSet; komentář helperu je širší než skutečné callery.

**Volající a návaznosti:** _NotificationsView.createState; UI používá _SectionHeader, _AlarmTile, _ThresholdSlider, StatusBanner, DataSourcesLinkTile a PermissionTile.

**Čas a souběh:** Počáteční defaulty mohou být viditelné během load; pozdní load může přepsat mezitím provedenou volbu. Řada Futures v synchronních onToggle/onChanged se nečeká.

<a id="symbol-eabc7e06c7b2f6cd"></a>
### `_NotificationsViewState.initState`

**ID:** `SYMBOL-eabc7e06c7b2f6cd` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:94`

```dart
void initState()
```

Zahájí vlastní vícestupňové načtení stránky.

**Vstupy:** Čerstvý State s lokálními defaulty.

**Výstup:** void; _loadAll může dál běžet.

**Postup:** super.initState(), potom _loadAll() bez await.

**Vedlejší účinky:** Spustí čtení prefs/secure nastavení a případné profilové dorovnání/GET uvnitř loaderu.

**Chyby a meze:** Nemá catch nebo initial loading obrazovku. Chyby nechráněných částí loaderu zde nezpracuje.

**Volající a návaznosti:** Flutter lifecycle _NotificationsViewState.

**Čas a souběh:** Nezaregistruje návrat do popředí nebo stream pro obnovu všech hodnot; permission tile má vlastní observer.

<a id="symbol-50e8c9c18b0c33f9"></a>
### `_NotificationsViewState._loadAll`

**ID:** `SYMBOL-50e8c9c18b0c33f9` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:99`

```dart
Future<void> _loadAll()
```

Načte jednotlivé skupiny nastavení a vybere postMeal threshold s předností neodeslané lokální hodnoty.

**Vstupy:** Prefs singleton, UserSettingsService a ProfileRepository. Žádný explicitní user/čas/token parametr.

**Výstup:** Future\<void>; při mounted po částech aktualizuje lokální fields.

**Postup:** Nejprve prefs snapshot v setState, potom catchovaný load per, secure postMeal bool a korekční bool. Následně flushPendingPostMealThreshold přes profilový PUT, catchovaný getProfile a resolvePostMealThreshold; nakonec nastaví threshold.

**Vedlejší účinky:** Čtení dvou typů úložiště, možný pending PUT a profilový GET. Resolve samo serverovou hodnotu do prefs nezapisuje; výsledkem je lokální UI field.

**Chyby a meze:** Pera a GET mají catch, počáteční prefs a secure reads/flush nejsou obalené společným catch. Getter prefs nemá reload v tomto těle. Pending helper může propagovat storage chybu navzdory komentáři nikdy nehází.

**Volající a návaznosti:** initState. Put callback aktualizuje profil; resolve je již popsaná autorita pro pending/server/cache/default.

**Čas a souběh:** Mounted se kontroluje před jednotlivým setState, nepřerušuje další I/O po odpojení. Etapy nejsou atomické a nekontrolují, že uživatel mezitím posunul slider nebo změnil účet.

<a id="symbol-036ac9c32b0f06a2"></a>
### `_NotificationsViewState._loadAll.@setState:1`

**ID:** `SYMBOL-036ac9c32b0f06a2` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:102`

```dart
()
```

Naplní skupinu CGM, rizikových, BP a dávkových fields z prvního prefs snapshotu.

**Stálá role callbacku:** `notifications.load.commit-preferences`

**Vstupy:** Prefs zachycené po getInstance; výchozí bool/čísla a konstanty PrefKeys/N7.

**Výstup:** void callback; lokální fields dostanou getBool/getDouble/getInt/getString hodnoty s konkrétními fallbacky.

**Postup:** Načte low/high, stoupání/klesání/rychlosti, signal loss, risk/night/pizza/prediction, BP enable/interval/clock a dávkové enable/clock/units/type/pen/after. Nenastavuje zde postMealEnabled, correction bool ani postMeal threshold.

**Vedlejší účinky:** Více synchronních přiřazení v jednom setState; gettery samy nový prefs reload nevolají.

**Chyby a meze:** Vnější loader před tímto setState kontroluje mounted. Typově neodpovídající uložená hodnota může vyhodit a blok nemá vnitřní catch; raw čísla/řetězce bez range validace.

**Volající a návaznosti:** _loadAll bezprostředně po prvním getInstance.

**Čas a souběh:** Jedna časná etapa před pozdějšími secure/server reads; není společné dokončení všechnastavení ani potvrzení skutečných oprávnění.

<a id="symbol-760bb904487f1cc6"></a>
### `_NotificationsViewState._loadAll.@setState:2`

**ID:** `SYMBOL-760bb904487f1cc6` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:156`

```dart
()
```

Promítne _doseReminderPens do lokálního UI stavu.

**Stálá role callbacku:** `notifications.load.commit-dose-pens`

**Vstupy:** Zachycený list pens z settings.getPenConfigs.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _doseReminderPens = pens; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _doseReminderPens a následné naplánování buildu.

**Chyby a meze:** Vnější loader nejprve kontroluje mounted. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _loadAll, etapa pera pro dávkový dropdown přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-9eb6c2975a0b2a40"></a>
### `_NotificationsViewState._loadAll.@setState:3`

**ID:** `SYMBOL-9eb6c2975a0b2a40` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:166`

```dart
()
```

Promítne _postMealCheckEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.load.commit-postmeal-enabled`

**Vstupy:** Zachycený bool ze secure getteru.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _postMealCheckEnabled = postMealEnabled; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _postMealCheckEnabled a následné naplánování buildu.

**Chyby a meze:** Vnější loader nejprve kontroluje mounted. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _loadAll, etapa postMeal přepínač přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-88c85f2443efedf7"></a>
### `_NotificationsViewState._loadAll.@setState:4`

**ID:** `SYMBOL-88c85f2443efedf7` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:173`

```dart
()
```

Promítne _upozorneniKorekce do lokálního UI stavu.

**Stálá role callbacku:** `notifications.load.commit-correction-hint`

**Vstupy:** Zachycený bool ze secure getteru a ValueNotifier služby.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _upozorneniKorekce = upozorneniKorekce; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _upozorneniKorekce a následné naplánování buildu.

**Chyby a meze:** Vnější loader nejprve kontroluje mounted. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _loadAll, etapa textové korekční upozornění přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-015848dc3e20e4e5"></a>
### `_NotificationsViewState._loadAll.@flushPendingPostMealThreshold:1`

**ID:** `SYMBOL-015848dc3e20e4e5` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:187`

```dart
(fields)
```

Předá pending postMeal fields skutečnému profilovému update.

**Stálá role callbacku:** `notifications.load.flush-postmeal-profile-put`

**Vstupy:** Map<String, dynamic> fields od helperu flushPendingPostMealThreshold.

**Výstup:** Future<Map<String, dynamic>> z ProfileRepository.updateProfile; helper awaituje dokončení a mapu nevyužije.

**Postup:** getIt\<ProfileRepository>().updateProfile(fields) bez úprav mapy.

**Vedlejší účinky:** Při skutečném volání nepřímý HTTP PUT přes repository/API; dokumentace ho neprovedla.

**Chyby a meze:** Callback necatchuje chyby; helper catch chrání vlastní put await, nikoli všechny dřívější či pozdější prefs operace.

**Volající a návaznosti:** _loadAll před GET profilu; UserSettingsService.flushPendingPostMealThreshold volá jen s čekajícím prahem.

**Čas a souběh:** Asynchronní request bez vlastního účtového/generačního snapshotu v tomto callbacku; server ACK a pozdější UI load jsou různé kroky.

<a id="symbol-6737dda43ad57529"></a>
### `_NotificationsViewState._loadAll.@setState:5`

**ID:** `SYMBOL-6737dda43ad57529` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:201`

```dart
()
```

Promítne _postMealThreshold do lokálního UI stavu.

**Stálá role callbacku:** `notifications.load.commit-postmeal-threshold`

**Vstupy:** Zachycená hodnota resolve(pending/server/cache/default).

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _postMealThreshold = thresholdToUse; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _postMealThreshold a následné naplánování buildu.

**Chyby a meze:** Vnější loader nejprve kontroluje mounted. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _loadAll, etapa postMeal práh po flush/GET přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-a6b51904165270fd"></a>
### `_NotificationsViewState._saveBool`

**ID:** `SYMBOL-a6b51904165270fd` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:209`

```dart
Future<void> _saveBool(String key, bool value)
```

Uloží bool hodnotu do prefs a potom ji označí jako vědomou lokální změnu.

**Vstupy:** String key a bool value; konkrétní klíč dodává vlastní UI caller.

**Výstup:** Future\<void>; nevrací bool potvrzení trvalé perzistence.

**Postup:** Await getInstance, prefs.setBool(key, value), potom AppSettingsSyncService.markUserSet(prefs, key).

**Vedlejší účinky:** Zápis hodnoty a následně lokálního change timestampu/odstranění seeded značky. Sám nevolá serverový push nebo přepočet připomínky.

**Chyby a meze:** Bez catch, validace rozsahu nebo kontroly bool výsledku setteru. Selhání markUserSet může přijít až po hodnotě. Nejsou to dvě atomické operace.

**Volající a návaznosti:** Rising/falling/rapid-rise/rapid-fall/signal-loss onToggle.

**Čas a souběh:** Callery Future obvykle ignorují a UI už změnily předem. Bez pořadového guardu pro rychlé opakované změny.

<a id="symbol-04571de46c19da12"></a>
### `_NotificationsViewState._saveDouble`

**ID:** `SYMBOL-04571de46c19da12` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:215`

```dart
Future<void> _saveDouble(String key, double value)
```

Uloží double hodnotu do prefs a potom ji označí jako vědomou lokální změnu.

**Vstupy:** String key a double value; konkrétní klíč dodává vlastní UI caller.

**Výstup:** Future\<void>; nevrací bool potvrzení trvalé perzistence.

**Postup:** Await getInstance, prefs.setDouble(key, value), potom AppSettingsSyncService.markUserSet(prefs, key).

**Vedlejší účinky:** Zápis hodnoty a následně lokálního change timestampu/odstranění seeded značky. Sám nevolá serverový push nebo přepočet připomínky.

**Chyby a meze:** Bez catch, validace rozsahu nebo kontroly bool výsledku setteru. Selhání markUserSet může přijít až po hodnotě. Nejsou to dvě atomické operace.

**Volající a návaznosti:** Rapid rise/fall slider onChanged.

**Čas a souběh:** Callery Future obvykle ignorují a UI už změnily předem. Bez pořadového guardu pro rychlé opakované změny.

<a id="symbol-9b895299f9b8ed06"></a>
### `_NotificationsViewState._saveInt`

**ID:** `SYMBOL-9b895299f9b8ed06` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:221`

```dart
Future<void> _saveInt(String key, int value)
```

Uloží int hodnotu do prefs a potom ji označí jako vědomou lokální změnu.

**Vstupy:** String key a int value; konkrétní klíč dodává vlastní UI caller.

**Výstup:** Future\<void>; nevrací bool potvrzení trvalé perzistence.

**Postup:** Await getInstance, prefs.setInt(key, value), potom AppSettingsSyncService.markUserSet(prefs, key).

**Vedlejší účinky:** Zápis hodnoty a následně lokálního change timestampu/odstranění seeded značky. Sám nevolá serverový push nebo přepočet připomínky.

**Chyby a meze:** Bez catch, validace rozsahu nebo kontroly bool výsledku setteru. Selhání markUserSet může přijít až po hodnotě. Nejsou to dvě atomické operace.

**Volající a návaznosti:** Signal-loss slider onChanged.

**Čas a souběh:** Callery Future obvykle ignorují a UI už změnily předem. Bez pořadového guardu pro rychlé opakované změny.

<a id="symbol-9d380129e1bff202"></a>
### `_NotificationsViewState.build`

**ID:** `SYMBOL-9d380129e1bff202` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:228`

```dart
Widget build(BuildContext context)
```

Sestaví celé nastavení oznámení z právě držených lokálních hodnot.

**Vstupy:** BuildContext s AppLocalizations; lokální snapshotové fields, pera a hodnoty prahů.

**Výstup:** Scaffold/ListView:historie, odkaz zdrojů, permission tile, alarmy a trendové prahy, rizikové texty, korekční textový přepínač, postMeal, BP a dávková připomínka.

**Postup:** Ovladače zobrazí podmíněně podle enabled. Čísla a texty dostanou přesné rozsahy a lokální/secure/pending zapisovací callbacky; BP a N7 mají vlastní časové volby. Tělo samo nečte cubit state.

**Vedlejší účinky:** Jen vytváří strom a handler vazby; doménové zápisy/OS diagnostika vznikají teprve po konkrétním uživatelském callbacku. Od commitu `5bc4eda02` (APK 1.48.0+64) jsou texty obrazovky z lokalizace (cs/sk/en): riziko hypoglykémie (titulek „Riziko hypoglykémie“ už bez „(AI)“; popis „Upozornění při skóre ≥ 70/100. Max 1× za 30 min.“), noční hypo vzorec, připomínka pizza efektu („se zpožděným vstřebáváním“), prediktivní varování („Max 1× za 30 min“ místo dřívějšího „Cooldown 30 min“), sekce a titulek kontroly po jídle („Kontrola CGM 2 h po jídle“), hranice a doporučení kontroly po jídle s desetinnou čárkou, popisky připomínky tlaku „Interval:“, „7 dní“, „14 dní“ a „30 dní“ (`notifBpIntervalDays`) a „Čas připomínky:“ a sekce i dlaždice denní připomínky dávky. Nadpis, titulek a podtitulek připomínky tlaku jsou z lokalizace už od `1d4fc0e26` (`run5BpSekce`, `run5BpTitulek`, `run5BpPodtitulek`; [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno), poprvé ve vydaném APK 1.42.0+56, viz [evidence vydání](../../zmeny/vydani.md)). Do APK 1.47.0+63 byly ostatní popisky pevně české a popisky připomínky tlaku bez diakritiky („7 dni“, „Cas pripominky:“). Klíče předvoleb, prahy a časování se nezměnily.

**Chyby a meze:** Neprovádí klinické vyhodnocení textů 70/100, 14 d, 30 min, 7,5/10,0. Nápovědu o tlačítku „Uložit dávku“ pod volbou režimu po klepnutí smazal commit `03ce87fa6` (APK 1.48.0+64); tlačítko v připomínce už neexistuje. Chybí společné chybové/loading/busy hlídání.

**Volající a návaznosti:** Flutter; pomocné komponenty a všechna individuální onToggle/onChanged/onTap/onSelectionChanged/onPressed mají samostatné karty.

**Čas a souběh:** Build může nastat mezi částečnými load etapami. UI samo neserializuje časové dialogy, vstupy a pozdější load. Slider thumb clamp není automatická sanitace uložené hodnoty.

<a id="ui-d705b733a52bb83e"></a>
**Otevření dialogu `UI-d705b733a52bb83e`** (`showTimePicker`, `notifications_page.dart:770`, vlastník `_NotificationsViewState.build`): Volba času připomínky měření tlaku (`showTimePicker`). Výchozí čas je z `bp_reminder_hour` a `bp_reminder_minute`, jinak 8:00. Vybraný čas se uloží do týchž klíčů, připomínka se přeplánuje (`BpReminderService.checkAndReschedule`) a obnoví se zobrazený čas; zrušení nic nemění.

<a id="ui-7ae050f68b51d8e9"></a>
**Otevření dialogu `UI-7ae050f68b51d8e9`** (`showDialog<void>`, `notifications_page.dart:843`, vlastník `_NotificationsViewState.build`): Výsledek diagnostiky oznámení (`showDialog<void>`) po tlačítku Diagnostika. Ukáže text z `runNotificationDiagnostics()` a nápovědu `notificationsDiagnosticsHelp`; tlačítko `notificationsClose` dialog zavře.

<a id="ui-f346bd05b3e2e8ed"></a>
**Otevření dialogu `UI-f346bd05b3e2e8ed`** (`showTimePicker`, `notifications_page.dart:881`, vlastník `_NotificationsViewState.build`): Volba času připomínky dávky inzulínu (`showTimePicker`) s výchozím uloženým časem. Zrušení nic nemění. Vybraný čas se uloží pod `InsulinDoseReminderService.kHour` a `kMinute`, připomínka se přeplánuje a obnoví se zobrazený čas.

<a id="symbol-86084b0c52e168c0"></a>
### `_NotificationsViewState.build.@onTap:1`

**ID:** `SYMBOL-86084b0c52e168c0` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:248`

```dart
()
```

Otevře samostatný archiv oznámení z nastavení.

**Stálá role callbacku:** `notifications.action.open-history`

**Vstupy:** Zachycený BuildContext.

**Výstup:** Future návratu z context.push(/notification-history), kterou tap infrastruktura nečeká jako potvrzení.

**Postup:** Volá přesnou routu /notification-history bez extra nebo query.

**Vedlejší účinky:** Navigace do archivu, nikoli čtení/mazání v tomto callbacku.

**Chyby a meze:** Bez vlastního catch a reentrance guardu; není to potvrzení doručení nebo přečtení.

**Volající a návaznosti:** První ListTile s ikonou historie a lokalizovaným notifHistoryTitle.

**Čas a souběh:** Synchronní zahájení navigace; závisí na existujícím GoRouter a jeho globálním redirectu.

<a id="symbol-e8a7ebe8d12d0ad6"></a>
### `_NotificationsViewState.build.@onToggle:1`

**ID:** `SYMBOL-e8a7ebe8d12d0ad6` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:278`

```dart
(v)
```

Změní lokální přepínač nízké glykémie a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.alarm.low`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** void; Future setteru/helperu se v těle neawaituje.

**Postup:** Nejprve setState(_lowEnabled=v), potom getIt\<UserSettingsService>().setAlarmHypoEnabled(v) bez await. 

**Vedlejší účinky:** Secure bool a potom kanonický PrefKeys.notifLowEnabled; nevolá tento helper markUserSet.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; chyba pozdější Future není v tomto callbacku zachycena.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro nízké glykémie v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-d9a8b5e53839ad02"></a>
### `_NotificationsViewState.build.@onToggle:1.@setState:1`

**ID:** `SYMBOL-d9a8b5e53839ad02` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:279`

```dart
()
```

Promítne _lowEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.alarm.low.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _lowEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _lowEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:1 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-030fa0e0de9885b8"></a>
### `_NotificationsViewState.build.@onChanged:1`

**ID:** `SYMBOL-030fa0e0de9885b8` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:293`

```dart
(v)
```

Při posunu ovladače promítne alarm.low.threshold a zahájí jeho perzistenci.

**Stálá role callbacku:** `notifications.slider.alarm.low.threshold`

**Vstupy:** double v z _ThresholdSlider; UI rozsah 2.0..5.0, 30 dílků, mmol/L.

**Výstup:** void; související write Future se nečeká.

**Postup:** Použije v beze změny. Potom setState _lowThreshold=v a getIt\<UserSettingsService>().setAlarmHypoThreshold(v) bez await.

**Vedlejší účinky:** Secure číslo a pak kanonický prefs mirror, bez markUserSet této cesty.

**Chyby a meze:** Bez catch, rollbacku, debounce nebo lokálního klinického ověření. Range pochází z tohoto UI, ne validátoru setteru; pozdější chyba Future se zde neřeší.

**Volající a návaznosti:** Příslušný podmíněný _ThresholdSlider.onChanged ve View.build; viditelný jen při enabled daného alarmu.

**Čas a souběh:** Zápis se zahajuje při každém onChanged, nikoli až onChangeEnd. Více zápisů může běžet souběžně s loaderem.

<a id="symbol-7568cb2a66daf6f3"></a>
### `_NotificationsViewState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-7568cb2a66daf6f3` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:294`

```dart
()
```

Promítne _lowThreshold do lokálního UI stavu.

**Stálá role callbacku:** `notifications.slider.alarm.low.threshold.commit-ui`

**Vstupy:** Zachycené v odvozené z v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _lowThreshold = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _lowThreshold a následné naplánování buildu.

**Chyby a meze:** Synchronní časný commit před nečekaným write Future; samostatný mounted guard není. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:1 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-3546565cd6d576bf"></a>
### `_NotificationsViewState.build.@onToggle:2`

**ID:** `SYMBOL-3546565cd6d576bf` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:308`

```dart
(v)
```

Změní lokální přepínač vysoké glykémie a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.alarm.high`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** void; Future setteru/helperu se v těle neawaituje.

**Postup:** Nejprve setState(_highEnabled=v), potom getIt\<UserSettingsService>().setAlarmHyperEnabled(v) bez await. 

**Vedlejší účinky:** Secure bool a potom kanonický PrefKeys.notifHighEnabled; nevolá tento helper markUserSet.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; chyba pozdější Future není v tomto callbacku zachycena.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro vysoké glykémie v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-bb66b054c717af50"></a>
### `_NotificationsViewState.build.@onToggle:2.@setState:1`

**ID:** `SYMBOL-bb66b054c717af50` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:309`

```dart
()
```

Promítne _highEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.alarm.high.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _highEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _highEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:2 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-4744ab3a669ec614"></a>
### `_NotificationsViewState.build.@onChanged:2`

**ID:** `SYMBOL-4744ab3a669ec614` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:322`

```dart
(v)
```

Při posunu ovladače promítne alarm.high.threshold a zahájí jeho perzistenci.

**Stálá role callbacku:** `notifications.slider.alarm.high.threshold`

**Vstupy:** double v z _ThresholdSlider; UI rozsah 7.0..15.0, 80 dílků, mmol/L.

**Výstup:** void; související write Future se nečeká.

**Postup:** Použije v beze změny. Potom setState _highThreshold=v a getIt\<UserSettingsService>().setAlarmHyperThreshold(v) bez await.

**Vedlejší účinky:** Secure číslo a pak kanonický prefs mirror, bez markUserSet této cesty.

**Chyby a meze:** Bez catch, rollbacku, debounce nebo lokálního klinického ověření. Range pochází z tohoto UI, ne validátoru setteru; pozdější chyba Future se zde neřeší.

**Volající a návaznosti:** Příslušný podmíněný _ThresholdSlider.onChanged ve View.build; viditelný jen při enabled daného alarmu.

**Čas a souběh:** Zápis se zahajuje při každém onChanged, nikoli až onChangeEnd. Více zápisů může běžet souběžně s loaderem.

<a id="symbol-34bcbf602f1c3188"></a>
### `_NotificationsViewState.build.@onChanged:2.@setState:1`

**ID:** `SYMBOL-34bcbf602f1c3188` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:323`

```dart
()
```

Promítne _highThreshold do lokálního UI stavu.

**Stálá role callbacku:** `notifications.slider.alarm.high.threshold.commit-ui`

**Vstupy:** Zachycené v odvozené z v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _highThreshold = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _highThreshold a následné naplánování buildu.

**Chyby a meze:** Synchronní časný commit před nečekaným write Future; samostatný mounted guard není. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:2 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-351f8079da61cc5a"></a>
### `_NotificationsViewState.build.@onToggle:3`

**ID:** `SYMBOL-351f8079da61cc5a` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:339`

```dart
(v)
```

Změní lokální přepínač stoupání a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.alarm.rising`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** void; Future setteru/helperu se v těle neawaituje.

**Postup:** Nejprve setState(_risingEnabled=v), potom _saveBool(PrefKeys.notifRisingEnabled, v) bez await. 

**Vedlejší účinky:** Prefs bool a následně markUserSet přes helper.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; chyba pozdější Future není v tomto callbacku zachycena.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro stoupání v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-2bff4130d8f16da6"></a>
### `_NotificationsViewState.build.@onToggle:3.@setState:1`

**ID:** `SYMBOL-2bff4130d8f16da6` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:340`

```dart
()
```

Promítne _risingEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.alarm.rising.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _risingEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _risingEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:3 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-d04bb0fbbd5bc599"></a>
### `_NotificationsViewState.build.@onChanged:3`

**ID:** `SYMBOL-d04bb0fbbd5bc599` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:352`

```dart
(v)
```

Při posunu ovladače promítne alarm.rising.threshold a zahájí jeho perzistenci.

**Stálá role callbacku:** `notifications.slider.alarm.rising.threshold`

**Vstupy:** double v z _ThresholdSlider; UI rozsah 4.0..12.0, 16 dílků, mmol/L.

**Výstup:** void; související write Future se nečeká.

**Postup:** Odvodí r = double.parse(v.toStringAsFixed(1)). Potom setState _risingThreshold=r a getIt\<UserSettingsService>().setAlertRisingThreshold(r) bez await.

**Vedlejší účinky:** Setter zapisuje secure a kanonický prefs mirror; nevolá zde markUserSet.

**Chyby a meze:** Bez catch, rollbacku, debounce nebo lokálního klinického ověření. Range pochází z tohoto UI, ne validátoru setteru; pozdější chyba Future se zde neřeší.

**Volající a návaznosti:** Příslušný podmíněný _ThresholdSlider.onChanged ve View.build; viditelný jen při enabled daného alarmu.

**Čas a souběh:** Zápis se zahajuje při každém onChanged, nikoli až onChangeEnd. Více zápisů může běžet souběžně s loaderem.

<a id="symbol-3ee4972b1bf7bb78"></a>
### `_NotificationsViewState.build.@onChanged:3.@setState:1`

**ID:** `SYMBOL-3ee4972b1bf7bb78` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:354`

```dart
()
```

Promítne _risingThreshold do lokálního UI stavu.

**Stálá role callbacku:** `notifications.slider.alarm.rising.threshold.commit-ui`

**Vstupy:** Zachycené r odvozené z v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _risingThreshold = r; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _risingThreshold a následné naplánování buildu.

**Chyby a meze:** Synchronní časný commit před nečekaným write Future; samostatný mounted guard není. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:3 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-181558329bdfbe92"></a>
### `_NotificationsViewState.build.@onToggle:4`

**ID:** `SYMBOL-181558329bdfbe92` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:368`

```dart
(v)
```

Změní lokální přepínač klesání a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.alarm.falling`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** void; Future setteru/helperu se v těle neawaituje.

**Postup:** Nejprve setState(_fallingEnabled=v), potom _saveBool(PrefKeys.notifFallingEnabled, v) bez await. 

**Vedlejší účinky:** Prefs bool a následně markUserSet přes helper.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; chyba pozdější Future není v tomto callbacku zachycena.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro klesání v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-21cefdba48121e1a"></a>
### `_NotificationsViewState.build.@onToggle:4.@setState:1`

**ID:** `SYMBOL-21cefdba48121e1a` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:369`

```dart
()
```

Promítne _fallingEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.alarm.falling.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _fallingEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _fallingEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:4 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-576c263045835223"></a>
### `_NotificationsViewState.build.@onChanged:4`

**ID:** `SYMBOL-576c263045835223` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:381`

```dart
(v)
```

Při posunu ovladače promítne alarm.falling.threshold a zahájí jeho perzistenci.

**Stálá role callbacku:** `notifications.slider.alarm.falling.threshold`

**Vstupy:** double v z _ThresholdSlider; UI rozsah 2.5..6.0, 35 dílků, mmol/L.

**Výstup:** void; související write Future se nečeká.

**Postup:** Odvodí r = double.parse(v.toStringAsFixed(1)). Potom setState _fallingThreshold=r a getIt\<UserSettingsService>().setAlertFallingThreshold(r) bez await.

**Vedlejší účinky:** Setter zapisuje secure a kanonický prefs mirror; nevolá zde markUserSet.

**Chyby a meze:** Bez catch, rollbacku, debounce nebo lokálního klinického ověření. Range pochází z tohoto UI, ne validátoru setteru; pozdější chyba Future se zde neřeší.

**Volající a návaznosti:** Příslušný podmíněný _ThresholdSlider.onChanged ve View.build; viditelný jen při enabled daného alarmu.

**Čas a souběh:** Zápis se zahajuje při každém onChanged, nikoli až onChangeEnd. Více zápisů může běžet souběžně s loaderem.

<a id="symbol-08f8c49e052048c3"></a>
### `_NotificationsViewState.build.@onChanged:4.@setState:1`

**ID:** `SYMBOL-08f8c49e052048c3` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:383`

```dart
()
```

Promítne _fallingThreshold do lokálního UI stavu.

**Stálá role callbacku:** `notifications.slider.alarm.falling.threshold.commit-ui`

**Vstupy:** Zachycené r odvozené z v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _fallingThreshold = r; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _fallingThreshold a následné naplánování buildu.

**Chyby a meze:** Synchronní časný commit před nečekaným write Future; samostatný mounted guard není. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:4 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-a5ce88041a06e7d2"></a>
### `_NotificationsViewState.build.@onToggle:5`

**ID:** `SYMBOL-a5ce88041a06e7d2` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:397`

```dart
(v)
```

Změní lokální přepínač rychlého vzestupu a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.alarm.rapid-rise`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** void; Future setteru/helperu se v těle neawaituje.

**Postup:** Nejprve setState(_rapidRiseEnabled=v), potom _saveBool(PrefKeys.notifRapidRiseEnabled, v) bez await. 

**Vedlejší účinky:** Prefs bool a následně markUserSet přes helper.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; chyba pozdější Future není v tomto callbacku zachycena.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro rychlého vzestupu v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-a7ec2788a22b611d"></a>
### `_NotificationsViewState.build.@onToggle:5.@setState:1`

**ID:** `SYMBOL-a7ec2788a22b611d` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:398`

```dart
()
```

Promítne _rapidRiseEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.alarm.rapid-rise.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _rapidRiseEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _rapidRiseEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:5 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-3381b3acae4d0eeb"></a>
### `_NotificationsViewState.build.@onChanged:5`

**ID:** `SYMBOL-3381b3acae4d0eeb` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:410`

```dart
(v)
```

Při posunu ovladače promítne alarm.rapid-rise.threshold a zahájí jeho perzistenci.

**Stálá role callbacku:** `notifications.slider.alarm.rapid-rise.threshold`

**Vstupy:** double v z _ThresholdSlider; UI rozsah 0.1..0.5, 8 dílků, mmol/L/min.

**Výstup:** void; související write Future se nečeká.

**Postup:** Odvodí r = double.parse(v.toStringAsFixed(2)). Potom setState _rapidRiseThreshold=r a _saveDouble(PrefKeys.notifRapidRiseThreshold, r) bez await.

**Vedlejší účinky:** Prefs číslo a markUserSet přes helper; zobrazení wrapperu zůstává jen jedno desetinné.

**Chyby a meze:** Bez catch, rollbacku, debounce nebo lokálního klinického ověření. Range pochází z tohoto UI, ne validátoru setteru; pozdější chyba Future se zde neřeší.

**Volající a návaznosti:** Příslušný podmíněný _ThresholdSlider.onChanged ve View.build; viditelný jen při enabled daného alarmu.

**Čas a souběh:** Zápis se zahajuje při každém onChanged, nikoli až onChangeEnd. Více zápisů může běžet souběžně s loaderem.

<a id="symbol-39b7e72f3f50c39f"></a>
### `_NotificationsViewState.build.@onChanged:5.@setState:1`

**ID:** `SYMBOL-39b7e72f3f50c39f` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:412`

```dart
()
```

Promítne _rapidRiseThreshold do lokálního UI stavu.

**Stálá role callbacku:** `notifications.slider.alarm.rapid-rise.threshold.commit-ui`

**Vstupy:** Zachycené r odvozené z v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _rapidRiseThreshold = r; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _rapidRiseThreshold a následné naplánování buildu.

**Chyby a meze:** Synchronní časný commit před nečekaným write Future; samostatný mounted guard není. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:5 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-3ba71970cd518e39"></a>
### `_NotificationsViewState.build.@onToggle:6`

**ID:** `SYMBOL-3ba71970cd518e39` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:424`

```dart
(v)
```

Změní lokální přepínač rychlého poklesu a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.alarm.rapid-fall`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** void; Future setteru/helperu se v těle neawaituje.

**Postup:** Nejprve setState(_rapidFallEnabled=v), potom _saveBool(PrefKeys.notifRapidFallEnabled, v) bez await. 

**Vedlejší účinky:** Prefs bool a následně markUserSet přes helper.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; chyba pozdější Future není v tomto callbacku zachycena.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro rychlý pokles v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-77280f30fac7b5b7"></a>
### `_NotificationsViewState.build.@onToggle:6.@setState:1`

**ID:** `SYMBOL-77280f30fac7b5b7` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:425`

```dart
()
```

Promítne _rapidFallEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.alarm.rapid-fall.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _rapidFallEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _rapidFallEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:6 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-6a516b35b2e24e21"></a>
### `_NotificationsViewState.build.@onChanged:6`

**ID:** `SYMBOL-6a516b35b2e24e21` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:437`

```dart
(v)
```

Při posunu ovladače promítne alarm.rapid-fall.threshold a zahájí jeho perzistenci.

**Stálá role callbacku:** `notifications.slider.alarm.rapid-fall.threshold`

**Vstupy:** double v z _ThresholdSlider; UI rozsah 0.02..0.2, 9 dílků, mmol/L/min.

**Výstup:** void; související write Future se nečeká.

**Postup:** Odvodí r = double.parse(v.toStringAsFixed(2)). Potom setState _rapidFallThreshold=r a _saveDouble(PrefKeys.notifRapidFallThreshold, r) bez await.

**Vedlejší účinky:** Prefs číslo a markUserSet přes helper; zobrazení wrapperu zůstává jen jedno desetinné.

**Chyby a meze:** Bez catch, rollbacku, debounce nebo lokálního klinického ověření. Range pochází z tohoto UI, ne validátoru setteru; pozdější chyba Future se zde neřeší.

**Volající a návaznosti:** Příslušný podmíněný _ThresholdSlider.onChanged ve View.build; viditelný jen při enabled daného alarmu.

**Čas a souběh:** Zápis se zahajuje při každém onChanged, nikoli až onChangeEnd. Více zápisů může běžet souběžně s loaderem.

<a id="symbol-1fc32930feb03f73"></a>
### `_NotificationsViewState.build.@onChanged:6.@setState:1`

**ID:** `SYMBOL-1fc32930feb03f73` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:439`

```dart
()
```

Promítne _rapidFallThreshold do lokálního UI stavu.

**Stálá role callbacku:** `notifications.slider.alarm.rapid-fall.threshold.commit-ui`

**Vstupy:** Zachycené r odvozené z v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _rapidFallThreshold = r; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _rapidFallThreshold a následné naplánování buildu.

**Chyby a meze:** Synchronní časný commit před nečekaným write Future; samostatný mounted guard není. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:6 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-9ba47abb70427887"></a>
### `_NotificationsViewState.build.@onToggle:7`

**ID:** `SYMBOL-9ba47abb70427887` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:453`

```dart
(v)
```

Změní lokální přepínač ztráty signálu a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.alarm.signal-loss`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** void; Future setteru/helperu se v těle neawaituje.

**Postup:** Nejprve setState(_signalLossEnabled=v), potom _saveBool(PrefKeys.notifSignalLossEnabled, v) bez await. 

**Vedlejší účinky:** Zapíše jen kanonický prefs klíč a markUserSet, nikoli legacy bgcgm kopii.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; chyba pozdější Future není v tomto callbacku zachycena.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro ztráty signálu v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-83a19d671ec06ab8"></a>
### `_NotificationsViewState.build.@onToggle:7.@setState:1`

**ID:** `SYMBOL-83a19d671ec06ab8` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:454`

```dart
()
```

Promítne _signalLossEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.alarm.signal-loss.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _signalLossEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _signalLossEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:7 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-ade8ccf317482221"></a>
### `_NotificationsViewState.build.@onChanged:7`

**ID:** `SYMBOL-ade8ccf317482221` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:469`

```dart
(v)
```

Při posunu ovladače promítne alarm.signal-loss.delay a zahájí jeho perzistenci.

**Stálá role callbacku:** `notifications.slider.alarm.signal-loss.delay`

**Vstupy:** double v z _ThresholdSlider; UI rozsah 5..60, 11 dílků, min.

**Výstup:** void; související write Future se nečeká.

**Postup:** Odvodí mins = v.round(). Potom setState _signalLossMinutes=mins a _saveInt(PrefKeys.notifSignalLossMinutes, mins) bez await.

**Vedlejší účinky:** Prefs integer a markUserSet přes helper; nejde o aktuálně změřené stáří signálu.

**Chyby a meze:** Bez catch, rollbacku, debounce nebo lokálního klinického ověření. Range pochází z tohoto UI, ne validátoru setteru; pozdější chyba Future se zde neřeší.

**Volající a návaznosti:** Příslušný podmíněný _ThresholdSlider.onChanged ve View.build; viditelný jen při enabled daného alarmu.

**Čas a souběh:** Zápis se zahajuje při každém onChanged, nikoli až onChangeEnd. Více zápisů může běžet souběžně s loaderem.

<a id="symbol-e1bc2bbc523db5f5"></a>
### `_NotificationsViewState.build.@onChanged:7.@setState:1`

**ID:** `SYMBOL-e1bc2bbc523db5f5` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:471`

```dart
()
```

Promítne _signalLossMinutes do lokálního UI stavu.

**Stálá role callbacku:** `notifications.slider.alarm.signal-loss.delay.commit-ui`

**Vstupy:** Zachycené mins odvozené z v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _signalLossMinutes = mins; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _signalLossMinutes a následné naplánování buildu.

**Chyby a meze:** Synchronní časný commit před nečekaným write Future; samostatný mounted guard není. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:7 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-1138ff32edb3b87d"></a>
### `_NotificationsViewState.build.@onToggle:8`

**ID:** `SYMBOL-1138ff32edb3b87d` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:484`

```dart
(v)
```

Změní lokální přepínač vícefaktorového hypo rizika a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.risk.multi-factor`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** Future\<void> async handleru; SwitchListTile na něj jako na potvrzení nečeká.

**Postup:** Nejprve setState(_hypoRiskEnabled=v), potom await getInstance a await prefs.setBool('hypo_risk_notifications', v). 

**Vedlejší účinky:** Přímý prefs zápis bez _saveBool/markUserSet; nevyhodnocuje skóre z popisného textu.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; async chyba se může propagovat Future.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro vícefaktorového hypo rizika v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-5b2a24c2cd6fecca"></a>
### `_NotificationsViewState.build.@onToggle:8.@setState:1`

**ID:** `SYMBOL-5b2a24c2cd6fecca` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:485`

```dart
()
```

Promítne _hypoRiskEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.risk.multi-factor.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _hypoRiskEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _hypoRiskEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:8 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-8143a8e3d660c228"></a>
### `_NotificationsViewState.build.@onToggle:9`

**ID:** `SYMBOL-8143a8e3d660c228` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:509`

```dart
(v)
```

Změní lokální přepínač nočního hypo vzorce a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.risk.night-pattern`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** Future\<void> async handleru; SwitchListTile na něj jako na potvrzení nečeká.

**Postup:** Nejprve setState(_nightHypoPatternEnabled=v), potom await getInstance a await prefs.setBool('night_hypo_pattern_notifications', v). 

**Vedlejší účinky:** Přímý prefs zápis bez _saveBool/markUserSet; historické časy/skóre ve vysvětlení se zde nepočítají.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; async chyba se může propagovat Future.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro nočního hypo vzorce v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-4111ddf6a06309fc"></a>
### `_NotificationsViewState.build.@onToggle:9.@setState:1`

**ID:** `SYMBOL-4111ddf6a06309fc` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:510`

```dart
()
```

Promítne _nightHypoPatternEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.risk.night-pattern.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _nightHypoPatternEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _nightHypoPatternEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:9 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-5b9de7cb39abd913"></a>
### `_NotificationsViewState.build.@onToggle:10`

**ID:** `SYMBOL-5b9de7cb39abd913` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:534`

```dart
(v)
```

Při vypnutí pizza připomínek požádá i o zrušení existujícího plánu a případně ukáže zpětnou vazbu.

**Stálá role callbacku:** `notifications.toggle.pizza`

**Vstupy:** bool v; State/context, prefs a PizzaEffectReminderService.

**Výstup:** Future\<void>; při zapnutí po prefs zápisu skončí, další plán se zde nevytváří.

**Postup:** Set UI, prefs pizza_effect_notifications=v; pro true return. Pro false await onNotificationsDisabled; jen nenull zrusena a context.mounted mohou ukázat SnackBar s textZrusenePripominky(zrusena, DateTime.now()).

**Vedlejší účinky:** Přímý prefs bool bez markUserSet, případný cancel přes vlastní service/frontu a UI zpráva.

**Chyby a meze:** Bez catch nebo busy guardu; nenull service výsledek není ověření OS doručení. Počáteční UI změna se při storage/cancel chybě nevrací. Mounted guard je až pro SnackBar.

**Volající a návaznosti:** Pizza _AlarmTile ve View.build; service/text mají již samostatné existující autority.

**Čas a souběh:** Zrušení probíhá až po uložení false; zapnutí starý plán automaticky neobnoví. Čas textu zprávy se bere až po await.

<a id="symbol-4ac47cc463f10670"></a>
### `_NotificationsViewState.build.@onToggle:10.@setState:1`

**ID:** `SYMBOL-4ac47cc463f10670` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:535`

```dart
()
```

Promítne _pizzaEffectEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.pizza.commit-ui`

**Vstupy:** Zachycené bool v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _pizzaEffectEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _pizzaEffectEnabled a následné naplánování buildu.

**Chyby a meze:** Časný synchronní commit před prefs/cancel, bez vlastního rollbacku. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:10 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-50b40b9a0cb26505"></a>
### `_NotificationsViewState.build.@onToggle:11`

**ID:** `SYMBOL-50b40b9a0cb26505` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:578`

```dart
(v)
```

Změní lokální přepínač prediktivního hypo varování a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.risk.prediction`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** Future\<void> async handleru; SwitchListTile na něj jako na potvrzení nečeká.

**Postup:** Nejprve setState(_hypoPredictionEnabled=v), potom await getInstance a await prefs.setBool('hypo_prediction_notifications', v). 

**Vedlejší účinky:** Přímý prefs zápis bez _saveBool/markUserSet; neprovádí predikci z CGM/IOB.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; async chyba se může propagovat Future.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro prediktivního hypo varování v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-2ebbe8d3c568164f"></a>
### `_NotificationsViewState.build.@onToggle:11.@setState:1`

**ID:** `SYMBOL-2ebbe8d3c568164f` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:579`

```dart
()
```

Promítne _hypoPredictionEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.risk.prediction.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _hypoPredictionEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _hypoPredictionEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:11 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-473cefcc66ed7439"></a>
### `_NotificationsViewState.build.@onToggle:12`

**ID:** `SYMBOL-473cefcc66ed7439` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:606`

```dart
(v)
```

Změní lokální přepínač textového upozornění při korekci a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.correction-hint`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** Future\<void> async handleru; SwitchListTile na něj jako na potvrzení nečeká.

**Postup:** Nejprve setState(_upozorneniKorekce=v), potom await getIt\<UserSettingsService>().setUpozorneniKorekceEnabled(v). 

**Vedlejší účinky:** Setter nejprve mění živý ValueNotifier a potom secure bool; nejde o OS notifikaci nebo alarmovou cestu.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; async chyba se může propagovat Future.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro textového upozornění při korekci v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-c442f028220898c6"></a>
### `_NotificationsViewState.build.@onToggle:12.@setState:1`

**ID:** `SYMBOL-c442f028220898c6` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:607`

```dart
()
```

Promítne _upozorneniKorekce do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.correction-hint.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _upozorneniKorekce = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _upozorneniKorekce a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:12 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-842d7828d6da5945"></a>
### `_NotificationsViewState.build.@onToggle:13`

**ID:** `SYMBOL-842d7828d6da5945` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:621`

```dart
(v)
```

Změní lokální přepínač kontroly po jídle a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.postmeal.enabled`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** Future\<void> async handleru; SwitchListTile na něj jako na potvrzení nečeká.

**Postup:** Nejprve setState(_postMealCheckEnabled=v), potom await getIt\<UserSettingsService>().setPostMealCheckEnabled(v). 

**Vedlejší účinky:** Secure bool; callback sám neruší frontu, neposílá serverový threshold a neplánuje nový alarm.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; async chyba se může propagovat Future.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro kontroly po jídle v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-a7d3f6581a774160"></a>
### `_NotificationsViewState.build.@onToggle:13.@setState:1`

**ID:** `SYMBOL-a7d3f6581a774160` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:622`

```dart
()
```

Promítne _postMealCheckEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.postmeal.enabled.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _postMealCheckEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _postMealCheckEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:13 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-d2e44eaa6614b118"></a>
### `_NotificationsViewState.build.@onChanged:8`

**ID:** `SYMBOL-d2e44eaa6614b118` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:657`

```dart
(val)
```

Při tažení postMeal slideru změní pouze viditelnou lokální hodnotu.

**Stálá role callbacku:** `notifications.postmeal.preview-threshold`

**Vstupy:** double val; UI rozsah 5..15, 20 dílků, mmol/L.

**Výstup:** void z setState; žádný Future zápisu.

**Postup:** setState s _postMealThreshold = val.

**Vedlejší účinky:** Překreslení lokálního textu a slideru; neodesílá profil.

**Chyby a meze:** Bez persist/markUserSet nebo vlastní sanitace rozsahu. Přímý Slider používá raw field, na rozdíl od clampovaného _ThresholdSlider.

**Volající a návaznosti:** PostMeal Slider.onChanged, pouze pokud _postMealCheckEnabled.

**Čas a souběh:** Náhled může být přepsán pozdním _loadAll; trvalý pokus začíná až samostatným onChangeEnd.

<a id="symbol-8a4db3abd603160d"></a>
### `_NotificationsViewState.build.@onChanged:8.@setState:1`

**ID:** `SYMBOL-8a4db3abd603160d` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:658`

```dart
()
```

Promítne _postMealThreshold do lokálního UI stavu.

**Stálá role callbacku:** `notifications.postmeal.preview-threshold.commit-ui`

**Vstupy:** Zachycené double val.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _postMealThreshold = val; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _postMealThreshold a následné naplánování buildu.

**Chyby a meze:** Synchronní náhled bez I/O, mounted se zde znovu netestuje. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:8 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-8ad3aec7cb6f9032"></a>
### `_NotificationsViewState.build.@onChangeEnd:1`

**ID:** `SYMBOL-8ad3aec7cb6f9032` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:659`

```dart
(val)
```

Po uvolnění slideru uloží postMeal práh jako pending a pokusí se o profilový PUT.

**Stálá role callbacku:** `notifications.postmeal.commit-threshold`

**Vstupy:** double val, prefs a ProfileRepository; UI přijímá 5..15 mmol/L po 0.5.

**Výstup:** Future\<void>; helper bool ok se používá jen pro případný SnackBar.

**Postup:** Await getInstance, pushPostMealThreshold(prefs, val, updateProfile). Při !ok a context.mounted zobrazí lokalizovanou zprávu Uloženo v telefonu, server nepotvrdil.

**Vedlejší účinky:** Helper nejprve uloží hodnotu a pending flag, pak volá PUT. Vnější UI handler nemění žádný jiný alarm a nevolá markUserSet.

**Chyby a meze:** Bez catch nebo busy/order guardu. Helper catchuje PUT, ale prefs operace mohou propagovat; false je konkrétní request neúspěch, ne obecná garance lokálního durable uložení.

**Volající a návaznosti:** PostMeal Slider.onChangeEnd; load a PostMealCheckService mají vlastní retry autority mimo tento callback.

**Čas a souběh:** Pending příznak se po ACK odstraňuje jen při stále shodné hodnotě, tato UI cesta vlastní account/generation snapshot nemá. Pozdější odpověď a lokální UI nejsou atomické.

<a id="symbol-1f371403df19a919"></a>
### `_NotificationsViewState.build.@onChangeEnd:1.@pushPostMealThreshold:1`

**ID:** `SYMBOL-1f371403df19a919` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:670`

```dart
(fields)
```

Předá helperem sestavené threshold fields profilovému repository.

**Stálá role callbacku:** `notifications.postmeal.commit-profile-put`

**Vstupy:** Map<String, dynamic> fields od pushPostMealThreshold.

**Výstup:** Future<Map<String, dynamic>> z updateProfile; helper mapu nečte.

**Postup:** getIt\<ProfileRepository>().updateProfile(fields).

**Vedlejší účinky:** Při skutečném běhu profilový HTTP PUT, pokud helper dosáhne tohoto kroku.

**Chyby a meze:** Bez lokálního catch nebo porovnání serverem vrácené hodnoty; request chybu řeší helper.

**Volající a návaznosti:** PostMeal onChangeEnd přes pushPostMealThreshold.

**Čas a souběh:** Async request za lokálním pending zápisem; není společný commit s prefs.

<a id="symbol-99b39fe27cd2eeda"></a>
### `_NotificationsViewState.build.@onToggle:14`

**ID:** `SYMBOL-99b39fe27cd2eeda` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:719`

```dart
(v)
```

Změní lokální přepínač připomínky tlaku a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.bp.enabled`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** Future\<void> async handleru; SwitchListTile na něj jako na potvrzení nečeká.

**Postup:** Nejprve setState(_bpReminderEnabled=v), potom await getInstance a await p.setBool('bp_reminder_enabled', v). Poté vlastní BP/dávkový reschedule.

**Vedlejší účinky:** Po await prefs zápisu vytvoří BpReminderService a await checkAndReschedule; výsledek není doklad doručení.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; async chyba se může propagovat Future.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro připomínky tlaku v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-9d81383c18b2bdb3"></a>
### `_NotificationsViewState.build.@onToggle:14.@setState:1`

**ID:** `SYMBOL-9d81383c18b2bdb3` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:720`

```dart
()
```

Promítne _bpReminderEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.bp.enabled.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _bpReminderEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _bpReminderEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:14 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-a12e2819670a3f3e"></a>
### `_NotificationsViewState.build.@onSelectionChanged:1`

**ID:** `SYMBOL-a12e2819670a3f3e` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:744`

```dart
(v)
```

Uloží jeden ze tří BP intervalů a požádá o přepočet připomínky.

**Stálá role callbacku:** `notifications.bp.choose-interval`

**Vstupy:** Set\<int> v ze SegmentedButton s 7, 14, 30 dny.

**Výstup:** Future\<void>.

**Postup:** SetState interval=v.first, await prefs.setInt(bp_reminder_interval, v.first), new BpReminderService().checkAndReschedule().

**Vedlejší účinky:** Prefs integer a pokus o změnu plánu; bez markUserSet helperu.

**Chyby a meze:** Prázdný v nemá guard a first může vyhodit; storage/scheduler chyba zde catch nemá a UI se nevrací.

**Volající a návaznosti:** BP SegmentedButton v zapnuté sekci.

**Čas a souběh:** Žádná serializace s jiným intervalem/časovým dialogem nebo pozdním loaderem; plánování není doručení.

<a id="symbol-4badc0792446452b"></a>
### `_NotificationsViewState.build.@onSelectionChanged:1.@setState:1`

**ID:** `SYMBOL-4badc0792446452b` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:745`

```dart
()
```

Promítne _bpReminderInterval do lokálního UI stavu.

**Stálá role callbacku:** `notifications.bp.choose-interval.commit-ui`

**Vstupy:** Zachycená neověřená Set\<int> v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _bpReminderInterval = v.first; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _bpReminderInterval a následné naplánování buildu.

**Chyby a meze:** První UI commit před await; prázdný set se netestuje. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onSelectionChanged:1 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-634e91f1321ad7a3"></a>
### `_NotificationsViewState.build.@onTap:2`

**ID:** `SYMBOL-634e91f1321ad7a3` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:757`

```dart
()
```

Otevře výběr BP času podle uložených hodnot a po potvrzení přepočte plán.

**Stálá role callbacku:** `notifications.bp.choose-time`

**Vstupy:** Context, prefs BP hour/minute default 8:00; picker vrací TimeOfDay?.

**Výstup:** Future\<void>; null picker se přeskočí.

**Postup:** Nejdřív getInstance, mounted guard, pak showTimePicker z prefs. Pro nenull čas uloží hour a minute zvlášť, await checkAndReschedule, a teprve pak setState obou clock fields.

**Vedlejší účinky:** Dva prefs zápisy, časový modal a pokus o změnu BP plánu.

**Chyby a meze:** Bez catch/busy a bez závěrečného mounted guardu po picker/storage/scheduler await. Dva clock klíče nejsou transakce.

**Volající a návaznosti:** BP InkWell Čas připomínky v zapnuté sekci.

**Čas a souběh:** Počáteční čas bere z prefs, nikoli nutně z právě držených UI clock fields. Pozdější dialog může doběhnout po jiném zápisu nebo zániku stránky.

<a id="symbol-a075db53e71bb57f"></a>
### `_NotificationsViewState.build.@onTap:2.@setState:1`

**ID:** `SYMBOL-a075db53e71bb57f` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:773`

```dart
()
```

Promítne BP hour/minute do lokálního UI stavu.

**Stálá role callbacku:** `notifications.bp.choose-time.commit-ui`

**Vstupy:** Zachycený nenull TimeOfDay time.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _bpReminderHour = time.hour; _bpReminderMinute = time.minute; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field BP hour/minute a následné naplánování buildu.

**Chyby a meze:** Tento pozdní setState nemá nový mounted guard po async čekání. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onTap:2 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-7bbcb5cf69d2ab4c"></a>
### `_NotificationsViewState.build.@builder:1`

**ID:** `SYMBOL-7bbcb5cf69d2ab4c` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:779`

```dart
(ctx)
```

Vykreslí BP hodiny/minuty z lokálních fields v dlaždici.

**Stálá role callbacku:** `notifications.bp.render-time`

**Vstupy:** Nepoužitý ctx; _bpReminderHour a _bpReminderMinute.

**Výstup:** Container s HH:mm Text, ikonou, border a paddingem.

**Postup:** Vezme lokální h, m; toString().padLeft(2, string nula), spojí dvojtečkou.

**Vedlejší účinky:** Pouze render bez prefs read.

**Chyby a meze:** Nevaliduje 0..23/0..59 a sám neobnoví uložený čas; není locale TimeOfDay.format.

**Volající a návaznosti:** Builder child BP InkWell.

**Čas a souběh:** Snapshot buildu; neukazuje datum, zónu nebo skutečně nasazený fireAt.

<a id="symbol-6cb45c2c9f47f1f4"></a>
### `_NotificationsViewState.build.@onToggle:15`

**ID:** `SYMBOL-6cb45c2c9f47f1f4` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:811`

```dart
(v)
```

Změní lokální přepínač denní připomínky dávky a zahájí jeho konkrétní zapisovací cestu.

**Stálá role callbacku:** `notifications.toggle.dose.enabled`

**Vstupy:** bool v z _AlarmTile; zachycený parent State.

**Výstup:** Future\<void> async handleru; SwitchListTile na něj jako na potvrzení nečeká.

**Postup:** Nejprve setState(_doseReminderEnabled=v), potom await getInstance a await p.setBool(InsulinDoseReminderService.kEnabled, v). Poté vlastní BP/dávkový reschedule.

**Vedlejší účinky:** Po await prefs zápisu awaituje GetIt InsulinDoseReminderService.checkAndReschedule; neukládá dávku do DB.

**Chyby a meze:** Bez místního catch, rollbacku nebo blokace dalších změn. UI se změní před perzistencí; async chyba se může propagovat Future.

**Volající a návaznosti:** Konkrétní _AlarmTile.onToggle pro denní připomínky dávky v View.build.

**Čas a souběh:** Rychlé volby se neserializují; není generační guard proti pozdnímu _loadAll nebo jiné změně téhož klíče.

<a id="symbol-911519ec380e8fe2"></a>
### `_NotificationsViewState.build.@onToggle:15.@setState:1`

**ID:** `SYMBOL-911519ec380e8fe2` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:812`

```dart
()
```

Promítne _doseReminderEnabled do lokálního UI stavu.

**Stálá role callbacku:** `notifications.toggle.dose.enabled.commit-ui`

**Vstupy:** Zachycené bool v a State.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _doseReminderEnabled = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _doseReminderEnabled a následné naplánování buildu.

**Chyby a meze:** Jde o časný UI commit před prvním await handleru; není vlastní mounted guard. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onToggle:15 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-db95c02f4b51dd05"></a>
### `_NotificationsViewState.build.@onPressed:1`

**ID:** `SYMBOL-db95c02f4b51dd05` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:829`

```dart
()
```

Spustí aktivní diagnostiku dávkových notifikací a potom zobrazí její text.

**Stálá role callbacku:** `notifications.dose.run-active-diagnostics`

**Vstupy:** GetIt InsulinDoseReminderService a context/l10n.

**Výstup:** Future\<void> čekající na diagnostiku a následný modal.

**Postup:** Await runNotificationDiagnostics; po návratu testcontext.mounted, pak showDialog\<void> s výsledkem a help textem.

**Vedlejší účinky:** Skutečný service může requestovat notification/exact-alarm permission, číst pending alarmy, zobrazit okamžitý test a zonedSchedule test za 60 s. Tato dokumentace jej pouze přečetla.

**Chyby a meze:** Bez místního catch/busy; service vrací text včetně CHYBA, není to důkaz že uživatel notifikaci viděl. Více stisků není blokováno.

**Volající a návaznosti:** OutlinedButton Diagnostika upozornění pouze v zapnuté dávkové sekci.

**Čas a souběh:** UI čeká na helper, potom na zavření modal dialogu. Původní služba používá ID notifId+3 pro okamžitý test a notifId+2 pro jeden plánovaný test za 60 s; nejde o pasivní kontrolu statusu.

<a id="symbol-7e6b0f09f96b0272"></a>
### `_NotificationsViewState.build.@onPressed:1.@builder:1`

**ID:** `SYMBOL-7e6b0f09f96b0272` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:835`

```dart
(dctx)
```

Sestaví posuvný výpis aktivní diagnostiky s lokalizovanou nápovědou.

**Stálá role callbacku:** `notifications.dose.diagnostics-dialog`

**Vstupy:** Dialogový dctx, zachycené res a l10n.

**Výstup:** AlertDialog s výsledkem, help textem a Zavřít.

**Postup:** SingleChildScrollView/Column vloží Text(res), nápovědu a tlačítko s pop callbackem.

**Vedlejší účinky:** Jen strom modal obsahu; další test nespouští.

**Chyby a meze:** Text helperu nebo nápovědy není nezávislé potvrzení OS účinnosti, kanálu nebo OEM příčiny.

**Volající a návaznosti:** showDialog v diagnostickém onPressed.

**Čas a souběh:** Synchronní builder nad výsledkem předchozího pokusu; neaktualizuje se podle později doručeného plánovaného testu.

<a id="symbol-dac929b59ebaa7d3"></a>
### `_NotificationsViewState.build.@onPressed:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-dac929b59ebaa7d3` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:854`

```dart
()
```

Zavře dialog diagnostiky.

**Stálá role callbacku:** `notifications.dose.diagnostics-close`

**Vstupy:** Dialogový dctx.

**Výstup:** void; showDialog Future může dokončit.

**Postup:** Navigator.pop(dctx) bez výsledku.

**Vedlejší účinky:** Navigační pop; nevolá cancel testové notifikace nebo plánovaného testu.

**Chyby a meze:** Bez vlastního catch; zavření není potvrzení úspěchu testu.

**Volající a návaznosti:** TextButton notificationsClose v diagnostickém AlertDialog.

**Čas a souběh:** Synchronní stisk, již naplánovaný test může mít vlastní pozdější čas.

<a id="symbol-b6b9b0c03b64677c"></a>
### `_NotificationsViewState.build.@onTap:3`

**ID:** `SYMBOL-b6b9b0c03b64677c` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:870`

```dart
()
```

Vybere čas denní dávkové připomínky a obnoví její plán.

**Stálá role callbacku:** `notifications.dose.choose-time`

**Vstupy:** UI clock fields jako počáteční TimeOfDay; TimeOfDay? z pickeru.

**Výstup:** Future\<void>; null výsledek končí bez zápisu.

**Postup:** Await showTimePicker, při nenull getInstance, uložit kHour a kMinute samostatně, await GetIt service.checkAndReschedule, potom setState clock fields.

**Vedlejší účinky:** Časový modal, dva prefs zápisy a pokus o přenasazení dávkové série.

**Chyby a meze:** Bez lokálního catch, busy nebo mounted guardu po čekání. Časové klíče a UI nejsou jedna transakce.

**Volající a návaznosti:** Dávkový InkWell v zapnuté N7 sekci.

**Čas a souběh:** Picker začíná z UI snapshotu, nikoli nového prefs read. SetState probíhá až po službě a může zastihnout disposed State.

<a id="symbol-fb921c18555b0edc"></a>
### `_NotificationsViewState.build.@onTap:3.@setState:1`

**ID:** `SYMBOL-fb921c18555b0edc` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:886`

```dart
()
```

Promítne dose hour/minute do lokálního UI stavu.

**Stálá role callbacku:** `notifications.dose.choose-time.commit-ui`

**Vstupy:** Zachycený nenull TimeOfDay time.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _doseReminderHour = time.hour; _doseReminderMinute = time.minute; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field dose hour/minute a následné naplánování buildu.

**Chyby a meze:** Pozdní commit po await bez dalšího mounted guardu. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onTap:3 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-7ace05f5e824d22d"></a>
### `_NotificationsViewState.build.@onChanged:9`

**ID:** `SYMBOL-7ace05f5e824d22d` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:920`

```dart
(v)
```

Změní lokální náhled počtu jednotek připomínky na celé číslo.

**Stálá role callbacku:** `notifications.dose.preview-units`

**Vstupy:** double v ze Slider 1..60, 59 dílků.

**Výstup:** void.

**Postup:** setState _doseReminderUnits = v.roundToDouble().

**Vedlejší účinky:** Pouze UI field, bez DB dávky nebo prefs.

**Chyby a meze:** Nejde o doporučení dávky; číslo zvolí uživatel a uložení je až onChangeEnd. Zobrazený thumb clamp nevaliduje raw dříve uložený field.

**Volající a návaznosti:** Dávkový Slider.onChanged.

**Čas a souběh:** Synchronní náhled při tažení, může být přepsán pozdním load.

<a id="symbol-d2dc164b3e49b629"></a>
### `_NotificationsViewState.build.@onChanged:9.@setState:1`

**ID:** `SYMBOL-d2dc164b3e49b629` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:921`

```dart
()
```

Promítne _doseReminderUnits do lokálního UI stavu.

**Stálá role callbacku:** `notifications.dose.preview-units.commit-ui`

**Vstupy:** Zachycené double v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _doseReminderUnits = v.roundToDouble(); bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _doseReminderUnits a následné naplánování buildu.

**Chyby a meze:** Časný UI commit, bez perzistence a vlastního mounted guardu. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:9 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-d57d3bfd6576a894"></a>
### `_NotificationsViewState.build.@onChangeEnd:2`

**ID:** `SYMBOL-d57d3bfd6576a894` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:923`

```dart
(v)
```

Uloží celé jednotky dávkové připomínky a obnoví plánovaný obsah.

**Stálá role callbacku:** `notifications.dose.commit-units`

**Vstupy:** double v; lokální prefs, N7 kUnits.

**Výstup:** Future\<void>.

**Postup:** GetInstance, await setDouble(kUnits, v.roundToDouble()), await service.checkAndReschedule().

**Vedlejší účinky:** Prefs číslo a přepočet nasazené série/obsahu; neukládá skutečnou injekci do DB.

**Chyby a meze:** Bez catch, rollbacku nebo markUserSet. Pozdější chyba nesnižuje už změněný náhled ani neprokazuje starý či nový OS stav.

**Volající a návaznosti:** Dávkový Slider.onChangeEnd.

**Čas a souběh:** Až po uvolnění slideru; UI náhled má samostatný earlier callback. Rychlá opakování nejsou serializovaná.

<a id="symbol-e36766526181b63f"></a>
### `_NotificationsViewState.build.@onSelectionChanged:2`

**ID:** `SYMBOL-e36766526181b63f` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:944`

```dart
(v)
```

Uloží zvolený typ inzulínu pro text připomínky.

**Stálá role callbacku:** `notifications.dose.type`

**Vstupy:** Set\<String> v s UI možnostmi rapid/long.

**Výstup:** Future\<void>.

**Postup:** setState _doseReminderType=v.first; getInstance; await setString(InsulinDoseReminderService.kType, v.first). Potom await checkAndReschedule().

**Vedlejší účinky:** Prefs řetězec a pokus o přenasazení obsahu.

**Chyby a meze:** Bez empty guardu na first, catch nebo rollbacku. Nejde o aplikaci inzulínu nebo změnu pera.

**Volající a návaznosti:** SegmentedButton\<String> v N7 části View.build.

**Čas a souběh:** UI se mění před zápisem; služba poté čte aktuální prefs pro obsahový otisk.

<a id="symbol-afc4e13eb67c8cf5"></a>
### `_NotificationsViewState.build.@onSelectionChanged:2.@setState:1`

**ID:** `SYMBOL-afc4e13eb67c8cf5` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:945`

```dart
()
```

Promítne _doseReminderType do lokálního UI stavu.

**Stálá role callbacku:** `notifications.dose.type.commit-ui`

**Vstupy:** Zachycená Set\<String> v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _doseReminderType = v.first; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _doseReminderType a následné naplánování buildu.

**Chyby a meze:** Časný commit před prefs; prázdný set se zde neověřuje. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onSelectionChanged:2 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-cbaacb6a464b7148"></a>
### `_NotificationsViewState.build.@any:1`

**ID:** `SYMBOL-cbaacb6a464b7148` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:961`

```dart
(p)
```

Ověří, jestli uložené ID pera vůbec existuje v aktuálně načteném seznamu pro initialValue.

**Stálá role callbacku:** `notifications.dose.pen-check-current-selection`

**Vstupy:** PenConfig p a _doseReminderPen.

**Výstup:** bool p.penId == _doseReminderPen.

**Postup:** Přesná shoda ID při List.any; není filtr podle typu inzulínu.

**Vedlejší účinky:** Pouze porovnání v paměti; neodstraňuje stale uložený klíč.

**Chyby a meze:** False vede v konstrukčním initialValue na null, ale field/prefs zůstává beze změny. Neověřuje unikátnost položek.

**Volající a návaznosti:** DropdownButtonFormField.initialValue v dávkové sekci.

**Čas a souběh:** Snapshot aktuálního _doseReminderPens; nevytváří stream aktualizací per.

<a id="symbol-6c802acec69123aa"></a>
### `_NotificationsViewState.build.@map:1`

**ID:** `SYMBOL-6c802acec69123aa` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:976`

```dart
(pen)
```

Vytvoří jednu volbu pera z načtené konfigurace.

**Stálá role callbacku:** `notifications.dose.pen-build-option`

**Vstupy:** PenConfig pen ze seznamu v jeho uloženém pořadí.

**Výstup:** DropdownMenuItem<String?> s value pen.penId a Text(pen.name) s ellipsis.

**Postup:** Předá ID jako hodnotu, popisné jméno jako text; žádné další třídění nebo typový filtr.

**Vedlejší účinky:** Pouze widget volby.

**Chyby a meze:** Nekontroluje duplicity ID, aktivní tracking nebo shodu _doseReminderType. Samostatná null volba Bez pera je mimo tento callback.

**Volající a návaznosti:** _doseReminderPens.map v položkách dávkového dropdownu.

**Čas a souběh:** Synchronní nad posledním načteným listem per.

<a id="symbol-285f7dabb89ebf68"></a>
### `_NotificationsViewState.build.@onChanged:10`

**ID:** `SYMBOL-285f7dabb89ebf68` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:985`

```dart
(v)
```

Zapamatuje volbu konkrétního pera nebo odstraní volbu Bez pera.

**Stálá role callbacku:** `notifications.dose.choose-pen`

**Vstupy:** String? v z dropdownu.

**Výstup:** Future\<void>.

**Postup:** Set UI pen=v, getInstance; null→remove(kPen), jinak setString(kPen, v).

**Vedlejší účinky:** Prefs klíč pera; nevolá checkAndReschedule, markUserSet nebo DB zápis.

**Chyby a meze:** Bez catch/rollbacku; callback znovu nevaliduje členství v seznamu nebo shodu typu.

**Volající a návaznosti:** Dávkový DropdownButtonFormField.onChanged.

**Čas a souběh:** UI změna je před I/O; nový obsahový otisk s perem zpracuje až jiný reschedule caller.

<a id="symbol-fe7491e42ec082dd"></a>
### `_NotificationsViewState.build.@onChanged:10.@setState:1`

**ID:** `SYMBOL-fe7491e42ec082dd` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:986`

```dart
()
```

Promítne _doseReminderPen do lokálního UI stavu.

**Stálá role callbacku:** `notifications.dose.choose-pen.commit-ui`

**Vstupy:** Zachycené nullable String v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _doseReminderPen = v; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _doseReminderPen a následné naplánování buildu.

**Chyby a meze:** Časný UI commit před prefs, bez own mounted guardu. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onChanged:10 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-17dedfca14c684bb"></a>
### `_NotificationsViewState.build.@onSelectionChanged:3`

**ID:** `SYMBOL-17dedfca14c684bb` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1010`

```dart
(v)
```

Uloží zvolený režim následného otevření po klepnutí na připomínku.

**Stálá role callbacku:** `notifications.dose.after`

**Vstupy:** Set\<String> v s UI možnostmi auto/nfc.

**Výstup:** Future\<void>.

**Postup:** setState _doseReminderAfter=v.first; getInstance; await setString(InsulinDoseReminderService.kAfter, v.first). Nepřepočítá zde plán.

**Vedlejší účinky:** Prefs řetězec bez přímého DB zápisu, NFC skenu nebo změny plánu.

**Chyby a meze:** Bez empty guardu na first, catch nebo rollbacku. Nápovědu o tlačítku „Uložit dávku“ pod volbou smazal commit `03ce87fa6` (APK 1.48.0+64); aktuální buildSpec nemá akční tlačítka a tap routing používá režim nfc zvlášť.

**Volající a návaznosti:** SegmentedButton\<String> v N7 části View.build.

**Čas a souběh:** UI se mění před zápisem; nový obsahový otisk převezme až jiné volání checkAndReschedule; callback jej sám nevolá.

<a id="symbol-1fbbb55c3b79d3e3"></a>
### `_NotificationsViewState.build.@onSelectionChanged:3.@setState:1`

**ID:** `SYMBOL-1fbbb55c3b79d3e3` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1011`

```dart
()
```

Promítne _doseReminderAfter do lokálního UI stavu.

**Stálá role callbacku:** `notifications.dose.after.commit-ui`

**Vstupy:** Zachycená Set\<String> v.

**Výstup:** Výsledek přiřazení se v setState ignoruje.

**Postup:** _doseReminderAfter = v.first; bez samostatného zápisu do prefs, secure storage nebo serveru.

**Vedlejší účinky:** Synchronní změna field _doseReminderAfter a následné naplánování buildu.

**Chyby a meze:** Časný commit před prefs; prázdný set se zde neověřuje. Samotný callback nemá další catch nebo validaci.

**Volající a návaznosti:** _NotificationsViewState.build.@onSelectionChanged:3 přes setState.

**Čas a souběh:** Proběhne synchronně při volání setState; neurčuje dokončení pozdějšího I/O nebo pořadí jiných Futures.

<a id="symbol-0c099be85af097ff"></a>
### `_SectionHeader`

**ID:** `SYMBOL-0c099be85af097ff` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1031`

```dart
class _SectionHeader extends StatelessWidget
```

Vykreslí nadpis skupiny ve velkých písmenech.

**Vstupy:** Required String title.

**Výstup:** StatelessWidget s titulkem v Padding.

**Postup:** Build volá title.toUpperCase a Theme labelSmall s primary barvou/bold/letterSpacing1.2.

**Vedlejší účinky:** Pouze UI; žádný přepínač nebo úložiště.

**Chyby a meze:** Není překladatel ani klinická sekce; lokalizaci musí dodat caller, případně jde o pevný český text.

**Volající a návaznosti:** NotificationsView.build pro skupiny alarmů, korekce, postMeal, BP a dávkové připomínky.

**Čas a souběh:** Synchronní render podle právě dodaného title a Theme.

<a id="symbol-9610f6da80d99c69"></a>
### `_SectionHeader.new`

**ID:** `SYMBOL-9610f6da80d99c69` · **Druh:** constructor · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1032`

```dart
const _SectionHeader({required this.title})
```

Přijme text hlavičky bez odvození názvu sekce.

**Vstupy:** Required this.title.

**Výstup:** const _SectionHeader.

**Postup:** Pouze uloží String pole.

**Vedlejší účinky:** Alokace bez I/O.

**Chyby a meze:** Neodmítá prázdný nebo nelokalizovaný titulek.

**Volající a návaznosti:** Sekce v _NotificationsViewState.build.

**Čas a souběh:** Žádná asynchronní práce.

<a id="symbol-b1de937d1285486b"></a>
### `_SectionHeader.build`

**ID:** `SYMBOL-b1de937d1285486b` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1036`

```dart
Widget build(BuildContext context)
```

Sestaví stylovanou horní hlavičku sekce.

**Vstupy:** BuildContext/Theme a uložené title.

**Výstup:** Padding16/16/16/4 s Text(title.toUpperCase()).

**Postup:** Přidá locale-nezávislou String toUpperCase a copyWith theme labelSmall.

**Vedlejší účinky:** Pouze vytvoření Text widgetu.

**Chyby a meze:** Neprovádí práci s oprávněním nebo alarmem; nullable theme textStyle může zůstat null.

**Volající a návaznosti:** Flutter při buildu _SectionHeader.

**Čas a souběh:** Bez času, prefs nebo uloženého stavu.

<a id="symbol-dcf8586692cd15ce"></a>
### `_AlarmTile`

**ID:** `SYMBOL-dcf8586692cd15ce` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1051`

```dart
class _AlarmTile extends StatelessWidget
```

Předává stav a callback konkrétního přepínače do SwitchListTile.

**Vstupy:** IconData, Color, title, subtitle, enabled a ValueChanged\<bool> onToggle.

**Výstup:** StatelessWidget jednotného alarmového řádku.

**Postup:** Build připojí onToggle přímo jako onChanged; žádný vlastní wrapper nebo await.

**Vedlejší účinky:** Sama třída nepersistuje; efekty jsou výhradně ve vlastním předaném callbacku.

**Chyby a meze:** void callback kontrakt neznamená await async handlerů. Samotný widget neověřuje skutečné OS povolení nebo činnost alarmu.

**Volající a návaznosti:** NotificationsView.build pro patnáct různých přepínačů.

**Čas a souběh:** Zobrazuje parent enabled snapshot; nemá vlastní busy/rollback nebo vnitřní bool.

<a id="symbol-a99063132b4a15a4"></a>
### `_AlarmTile.new`

**ID:** `SYMBOL-a99063132b4a15a4` · **Druh:** constructor · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1052`

```dart
const _AlarmTile({
    required this.icon,
    required this.iconColor,
    required this.title,
    required this.subtitle,
    required this.enabled,
    required this.onToggle,
  })
```

Sestaví konfiguraci jednoho přepínacího řádku.

**Vstupy:** Šest required named parametrů:icon, iconColor, title, subtitle, enabled, onToggle.

**Výstup:** const _AlarmTile s final poli.

**Postup:** Jen přiřadí požadované vstupy; neurčuje default enabled.

**Vedlejší účinky:** Alokace widgetu bez změny nastavení.

**Chyby a meze:** Povinný callback není receipt perzistence; konzistenci popisu a vlastní akce zde nic nevaliduje.

**Volající a návaznosti:** Všechny alarmové a připomínkové řádky View.build.

**Čas a souběh:** Bez I/O nebo plánování před stiskem.

<a id="symbol-845ccf8c47fc05f2"></a>
### `_AlarmTile.build`

**ID:** `SYMBOL-845ccf8c47fc05f2` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1069`

```dart
Widget build(BuildContext context)
```

Vykreslí přepínač s ikonou, popisným titulkem a doplňujícím textem.

**Vstupy:** Context/Theme a šest final polí.

**Výstup:** SwitchListTile; value=enabled, onChanged=onToggle.

**Postup:** Ikona má dodanou barvu, popis theme.bodySmall, callback se jen předá.

**Vedlejší účinky:** Vykreslení a připojení handleru; nic samo neukládá.

**Chyby a meze:** Neřeší asynchronní chyby handleru ani neblokuje další stisk během jeho await.

**Volající a návaznosti:** Flutter pro _AlarmTile; vlastní konkrétní callbacky jsou v parent build.

**Čas a souběh:** Parent může změnit enabled hned při stisku bez dokončení zápisu.

<a id="symbol-60ad7c17c0df534e"></a>
### `_ThresholdSlider`

**ID:** `SYMBOL-60ad7c17c0df534e` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1088`

```dart
class _ThresholdSlider extends StatelessWidget
```

Zobrazuje číselný ovladač s odděleně clampovaným thumb a formátovaným štítkem.

**Vstupy:** value, min, max, divisions, suffix, label a ValueChanged\<double>.

**Výstup:** StatelessWidget pro alarmové prahy a dobu ztráty signálu.

**Postup:** Slider.value používá clamp(min, max), ale displayValue vychází z původního value:pro suffix min zaokrouhlený integer, pro `mmol/L/min` dvě desetinná místa, jinak jedno (`mmolUi`, čárka podle jazyka).

**Vedlejší účinky:** Neukládá hodnotu; onChanged předá parent callbacku.

**Chyby a meze:** Počet míst volí `mistaPrahuNotifikace(suffix)` jen podle jednotky; jde jen o zobrazení. Thumb clamp nemění raw field nebo storage.

**Volající a návaznosti:** Prvních sedm prahových ovladačů v NotificationsView; postMeal a dávka mají odlišný přímý Slider.

**Čas a souběh:** Synchronní render; nemá debounce, onChangeEnd nebo vlastní výsledek uložení.

<a id="symbol-dfba4d3567f3cf29"></a>
### `_ThresholdSlider.new`

**ID:** `SYMBOL-dfba4d3567f3cf29` · **Druh:** constructor · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1089`

```dart
const _ThresholdSlider({
    required this.value,
    required this.min,
    required this.max,
    required this.divisions,
    required this.suffix,
    required this.label,
    required this.onChanged,
  })
```

Přijme přesný rozsah a popis jednoho slideru.

**Vstupy:** Sedm required named parametrů value, min, max, divisions, suffix, label, onChanged.

**Výstup:** const _ThresholdSlider.

**Postup:** Jen uloží final pole; mezí nebo hodnoty nevaliduje.

**Vedlejší účinky:** Pouze widget konfigurace.

**Chyby a meze:** Není vlastní finite guard, ověření min<max nebo klinické doporučení rozsahu.

**Volající a návaznosti:** Podmíněné CGM/trend/signal-loss ovladače View.build.

**Čas a souběh:** Bez práce s uložením při konstrukci.

<a id="symbol-1ac4394991e25ec9"></a>
### `_ThresholdSlider.build`

**ID:** `SYMBOL-1ac4394991e25ec9` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1108`

```dart
Widget build(BuildContext context)
```

Vykreslí clampovaný posuvník a text z neclampované původní hodnoty.

**Vstupy:** Theme a value/min/max/divisions/suffix/label/onChanged.

**Výstup:** Padding/Row s popiskem, Expanded Slider a pravým textem šířky 70.

**Postup:** Pro min suffix value.round, jinak `mmolUi(context, value, mista: mistaPrahuNotifikace(suffix))`: `mmol/L/min` dvě místa, ostatní jedno, čárka podle jazyka. Slider clampuje value, použije přesné bounds/divisions a předá onChanged beze změny.

**Vedlejší účinky:** UI zobrazení; nevolá prefs ani převod mmol/L na mg/dL.

**Chyby a meze:** Dva texty používají raw displayValue i pokud je mimo rozsah. Rychlost 0,02 mmol/L/min se už nezobrazí jako 0,0; nejde o změnu persistované hodnoty.

**Volající a návaznosti:** Flutter pro _ThresholdSlider v sedmi konkrétních řádcích.

**Čas a souběh:** Formátování není záruka krokové hodnoty nebo validace vstupního snapshotu.

<a id="symbol-efd6ad955be331dd"></a>
### `NotificationPermissionUiState`

**ID:** `SYMBOL-efd6ad955be331dd` · **Druh:** enum · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1154`

```dart
enum NotificationPermissionUiState
```

Vymezuje čtyři různé vizuální stavy systémového povolení.

**Vstupy:** Enum granted, deniedCanAsk, deniedGoToSettings, unknown.

**Výstup:** Stav pro výběr ListTile a případného tlačítka.

**Postup:** Konkrétní mapování dělá samostatná funkce; granted zahrnuje v tomto UI i limited, unknown také neobsloužené statusy.

**Vedlejší účinky:** Sám nepovoluje notifikace ani nezapisuje alarmový přepínač.

**Chyby a meze:** Názvy jsou UI kategorie, ne nezávislé ověření všech kanálů, DND, přesných alarmů nebo doručení.

**Volající a návaznosti:** notificationPermissionUiState a _NotificationPermissionTileState.build.

**Čas a souběh:** Enum je snapshot aktuálně načteného statusu, bez vlastní obnovy.

<a id="symbol-a5b15bccc3d92e2f"></a>
### `notificationPermissionUiState`

**ID:** `SYMBOL-a5b15bccc3d92e2f` · **Druh:** function · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1170`

```dart
NotificationPermissionUiState notificationPermissionUiState(
  PermissionStatus? status,
)
```

Převede nullable plugin status na jednu ze čtyř UI kategorií.

**Vstupy:** PermissionStatus? status.

**Výstup:** NotificationPermissionUiState.

**Postup:** Null→unknown; granted nebo limited→granted; permanentlyDenied nebo restricted→deniedGoToSettings; denied→deniedCanAsk; jiné→unknown.

**Vedlejší účinky:** Čisté porovnání enum hodnot; žádný dotaz OS.

**Chyby a meze:** Provisional nemá vlastní větev a podle lokálního platform interface 4.3.0 je odlišné od granted/limited, tedy unknown. Kategorie granted neznamená proof doručení.

**Volající a návaznosti:** PermissionTileState.build po _loaded; samostatné původní testy jsou mimo nové vykonání.

**Čas a souběh:** Deterministický výsledek ze statusu bez času nebo cache expirace.

<a id="symbol-de6d4ccfdf2e682a"></a>
### `NotificationPermissionTile`

**ID:** `SYMBOL-de6d4ccfdf2e682a` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1190`

```dart
class NotificationPermissionTile extends StatefulWidget
```

Zobrazuje samostatný systémový stav a nabízí žádost nebo nastavení telefonu.

**Vstupy:** Volitelné statusReader/requester/settingsOpener Future callbacky; null znamená produkční plugin cestu.

**Výstup:** StatefulWidget se samostatným observerem návratu do popředí.

**Postup:** Vlastní State načítá Permission.notification.status, mapuje UI a podle stavu připojí _request nebo _openSettings.

**Vedlejší účinky:** Při skutečném běhu může číst/requestovat OS permission a otevřít nastavení; není zapojen do vypnutí alarmových preferencí.

**Chyby a meze:** Test seam může poskytovat status odlišný od OS, proto samotná kategorie není atestace zařízení. Tato dokumentace plugin nevolala.

**Volající a návaznosti:** NotificationsView.build jako const widget vedle DataSourcesLinkTile a starého StatusBanner.

**Čas a souběh:** Žije nezávisle na _loadAll; stav obnovuje initState a resumed, nikoli stream všech změn systému.

<a id="symbol-3ef58dc96d395884"></a>
### `NotificationPermissionTile.new`

**ID:** `SYMBOL-3ef58dc96d395884` · **Druh:** constructor · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1191`

```dart
const NotificationPermissionTile({
    super.key,
    this.statusReader,
    this.requester,
    this.settingsOpener,
  })
```

Přijme volitelné zdroje statusu, žádosti a otevření nastavení.

**Vstupy:** super.key; Future\<PermissionStatus> Function()? statusReader/requester; Future\<bool> Function()? settingsOpener.

**Výstup:** const NotificationPermissionTile s třemi final seam poli.

**Postup:** Pouze přiřadí volitelné callbacky; žádný se při konstrukci nevolá.

**Vedlejší účinky:** Alokace bez permission dialogu.

**Chyby a meze:** Nevyžaduje, aby fake requester a reader vracely shodný stav; výsledek žádosti se později přímo nepoužije.

**Volající a návaznosti:** Produkční View předává null všechny seams; vlastní cílové testy mohou injektovat náhrady.

**Čas a souběh:** Žádný timer nebo čtení při konstrukci.

<a id="symbol-db4d37dd3fcbc31f"></a>
### `NotificationPermissionTile.createState`

**ID:** `SYMBOL-db4d37dd3fcbc31f` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1203`

```dart
State<NotificationPermissionTile> createState()
```

Vytvoří vlastní stav zjišťování permission tile.

**Vstupy:** Framework volání nad widgetem.

**Výstup:** _NotificationPermissionTileState.

**Postup:** Výchozí _status=null, _loaded=false; initState následně přidá observer a spustí refresh.

**Vedlejší účinky:** Alokace State, ne OS dotaz uvnitř této metody.

**Chyby a meze:** Nepřebírá výsledek permission z parent loaderu nebo SettingsCubit.

**Volající a návaznosti:** Flutter při mount NotificationPermissionTile.

**Čas a souběh:** Nový State začne Checking UI i pokud dřívější instance už status znala.

<a id="symbol-1292b554ec6aaa76"></a>
### `_NotificationPermissionTileState`

**ID:** `SYMBOL-1292b554ec6aaa76` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1207`

```dart
class _NotificationPermissionTileState extends State<NotificationPermissionTile>
    with WidgetsBindingObserver
```

Řídí načtený stav oprávnění, žádost a návrat z nastavení telefonu.

**Vstupy:** Nullable _status, bool _loaded a widget seam callbacky; AppLifecycleState.

**Výstup:** Jedna z checking/granted/denied/settings/unknown ListTile větví.

**Postup:** Observer při init načte, při resumed znovu načte a při dispose se odhlásí. Refresh catchesstatus chybu jako null, potom jen mounted přepíše stav. Request vyčká a pak provede nezávislé čtení.

**Vedlejší účinky:** Při skutečném běhu OS status/request/openSettings; logy chyb. Není změna kanonických alarmových klíčů.

**Chyby a meze:** Nemá busy flag, request-order ID nebo zrušení běžících Futures; stará pozdější odpověď může přepsat novější. Unknown není granted ani nový zákaz alarmů.

**Volající a návaznosti:** NotificationPermissionTile.createState a Flutter lifecycle; build připojí již pojmenované metody jako tear-off.

**Čas a souběh:** Checking se používá jen před prvním dokončeným read, refresh později _loaded na false neresetuje. Mounted guard chrání commit, nikoli zahájení I/O po dispose.

<a id="symbol-115ea74d31cc9d58"></a>
### `_NotificationPermissionTileState.initState`

**ID:** `SYMBOL-115ea74d31cc9d58` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1213`

```dart
void initState()
```

Zaregistruje návraty do popředí a spustí první permission read.

**Vstupy:** Čerstvý State s loaded=false.

**Výstup:** void; _refresh Future se nečeká.

**Postup:** super.initState, WidgetsBinding.addObserver(this), _refresh().

**Vedlejší účinky:** Observer registrace a asynchronní dotaz přes seam nebo plugin.

**Chyby a meze:** Vnější catch zde není; samotný refresh status výjimky zachytí. Nezískává oprávnění automatickou request cestou.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** První read běží nezávisle na parent _loadAll a může doběhnout po odpojení, commit pak přeskočí.

<a id="symbol-0a574138d8d5f867"></a>
### `_NotificationPermissionTileState.dispose`

**ID:** `SYMBOL-0a574138d8d5f867` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1220`

```dart
void dispose()
```

Odhlásí permission observer při zániku tile.

**Vstupy:** Stávající WidgetsBindingObserver instance.

**Výstup:** void.

**Postup:** removeObserver(this), potom super.dispose().

**Vedlejší účinky:** Ukončí další lifecycle notifikace pro tento State.

**Chyby a meze:** Nezruší rozpracovanou status/request/settings Future a neodvolává OS oprávnění.

**Volající a návaznosti:** Flutter při odpojení NotificationPermissionTile.

**Čas a souběh:** Pozdější refresh chrání pouze závěrečný setState přes mounted; není generační invalidace čtení.

<a id="symbol-ebd9cbb5d1e743f6"></a>
### `_NotificationPermissionTileState.didChangeAppLifecycleState`

**ID:** `SYMBOL-ebd9cbb5d1e743f6` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1226`

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

Při návratu aplikace do popředí znovu zjistí permission status.

**Vstupy:** AppLifecycleState state.

**Výstup:** void; pro resumed zahájí _refresh.

**Postup:** Pouze state == resumed vyvolá nové čtení, ostatní stavy ignoruje.

**Vedlejší účinky:** Může spustit OS/seam read po návratu ze Settings nebo jiné aplikace.

**Chyby a meze:** Není await/busy guard; nemusí to být odpověď na konkrétní vlastní openSettings volání.

**Volající a návaznosti:** WidgetsBinding observer.

**Čas a souběh:** Souběžný první/manual/request refresh se neserializuje a _loaded se při zahájení nemaže.

<a id="symbol-87e0250925994b2f"></a>
### `_NotificationPermissionTileState._refresh`

**ID:** `SYMBOL-87e0250925994b2f` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1230`

```dart
Future<void> _refresh()
```

Načte status nebo přizná unknown a dokončí první Checking stav.

**Vstupy:** widget.statusReader nebo default Permission.notification.status.

**Výstup:** Future\<void>; při mounted nastaví _status a _loaded=true.

**Postup:** Try vybere callback a awaituje jej; Exception loguje a nastaví status=null. Po catch kontroluje mounted a synchronním setState commitne status/loaded.

**Vedlejší účinky:** OS/seam read a UI commit. Nemění nastavení OS nebo alarmové prefs.

**Chyby a meze:** Status failure není tvrzené denied/granted. Chyba setState mimo try se zde nechytá. Nemá pořadový guard proti pozdější starší odpovědi.

**Volající a návaznosti:** initState, resumed a _request po žádosti.

**Čas a souběh:** Na začátku nedává _loaded=false; dosavadní vykreslený stav zůstane během dalších čtení. Po dispose read může proběhnout, commit se přeskočí.

<a id="symbol-743f999adb8a9658"></a>
### `_NotificationPermissionTileState._refresh.@callback:1`

**ID:** `SYMBOL-743f999adb8a9658` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1234`

```dart
()
```

Dodá produkční status Future když statusReader seam nebyl předán.

**Stálá role callbacku:** `notifications.permission.read-platform-status`

**Vstupy:** Bez parametrů; Permission.notification.

**Výstup:** Future\<PermissionStatus> z plugin status getteru.

**Postup:** Vrátí Permission.notification.status.

**Vedlejší účinky:** Při skutečném zavolání může číst OS status; nežádá o povolení.

**Chyby a meze:** Výjimku Future zachytává vnější _refresh; samotný fallback nemá catch nebo value default.

**Volající a návaznosti:** _refresh přes widget.statusReader ?? fallback.

**Čas a souběh:** Asynchronní dotaz bez vlastního pořadí/účtu; mounted se kontroluje až před commit vnější metody.

<a id="symbol-3400ba884f80e367"></a>
### `_NotificationPermissionTileState._refresh.@setState:1`

**ID:** `SYMBOL-3400ba884f80e367` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1241`

```dart
()
```

Zobrazí přečtený nebo unknown status a ukončí počáteční Checking.

**Stálá role callbacku:** `notifications.permission.commit-read-status`

**Vstupy:** Zachycený PermissionStatus? status po try/catch.

**Výstup:** void.

**Postup:** _status=status a _loaded=true v jednom setState.

**Vedlejší účinky:** Lokální field změna; žádná úprava oprávnění.

**Chyby a meze:** Vnější _refresh před callbackem kontroluje mounted; pořadí více dokončených read zde neověří.

**Volající a návaznosti:** _refresh po status Future nebo zachycené chybě.

**Čas a souběh:** Jednorázový commit aktuálně dokončeného read, i pokud je starší než mezitím spuštěný novější pokus.

<a id="symbol-158388e451bcda3b"></a>
### `_NotificationPermissionTileState._request`

**ID:** `SYMBOL-158388e451bcda3b` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1247`

```dart
Future<void> _request()
```

Požádá o permission a potom znovu načte skutečný status pro UI.

**Vstupy:** widget.requester nebo default Permission.notification.request().

**Výstup:** Future\<void>; výsledek requesteru se přímo do _status neukládá.

**Postup:** Try await req(), catch loguje; bez ohledu na výsledek následně await _refresh().

**Vedlejší účinky:** Může otevřít OS permission prompt a provést další status read.

**Chyby a meze:** Bez busy/mounted guardu před requestem nebo po něm; request failure nezastaví refresh a nemá vlastní uživatelskou chybovou zprávu.

**Volající a návaznosti:** FilledButton Povolit pouze ve větvi deniedCanAsk.

**Čas a souběh:** Žádost a následné čtení jsou dvě asynchronní operace, ne jeden atomický status; rapid stisky nejsou blokovány.

<a id="symbol-889918c035844c03"></a>
### `_NotificationPermissionTileState._request.@callback:1`

**ID:** `SYMBOL-889918c035844c03` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1250`

```dart
()
```

Dodá produkční žádost o permission, když requester seam chybí.

**Stálá role callbacku:** `notifications.permission.request-platform`

**Vstupy:** Bez parametrů; Permission.notification.

**Výstup:** Future\<PermissionStatus> request výsledku, který vnější metoda přímo neuloží.

**Postup:** Vrátí Permission.notification.request().

**Vedlejší účinky:** Při skutečném běhu může vyvolat systémový dialog či platformní odmítnutí.

**Chyby a meze:** Vnější _request zachytí Exception a pak stejně provede nový status read. Callback sám neslibuje granted.

**Volající a návaznosti:** _request přes widget.requester ?? fallback.

**Čas a souběh:** Asynchronní request bez busy guardu; výsledek se ověřuje odděleně pomocí _refresh.

<a id="symbol-d29e14a338507401"></a>
### `_NotificationPermissionTileState._openSettings`

**ID:** `SYMBOL-d29e14a338507401` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1258`

```dart
Future<void> _openSettings()
```

Otevře nastavení aplikace a ponechá obnovu statusu na návrat do popředí.

**Vstupy:** widget.settingsOpener nebo default openAppSettings.

**Výstup:** Future\<void>; bool výsledku open se ignoruje.

**Postup:** Try await open(), catch zaloguje; nevolá zde _refresh.

**Vedlejší účinky:** Při produkční cestě může opustit aplikaci do systémového nastavení.

**Chyby a meze:** False bez výjimky se nevypíše ani nevykreslí jako chyba. Žádné automatické změnění oprávnění nebo garantovaný následný resumed.

**Volající a návaznosti:** Tlačítko Nastavení pro deniedGoToSettings i unknown.

**Čas a souběh:** Stav se má obnovit až observerem resumed; metoda sama nečeká na skutečnou uživatelovu změnu.

<a id="symbol-2515dc405133b00b"></a>
### `_NotificationPermissionTileState.build`

**ID:** `SYMBOL-2515dc405133b00b` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/notifications/notifications_page.dart:1269`

```dart
Widget build(BuildContext context)
```

Vybere odpovídající permission řádek a přípustnou akci.

**Vstupy:** Context/l10n, _loaded a nullable _status.

**Výstup:** ListTile Checking nebo granted/denied/denied-settings/unknown s konkrétní ValueKey.

**Postup:** Před loaded jen informace. Po mapování granted nemá tlačítko, deniedCanAsk má FilledButton _request, deniedGoToSettings FilledButton _openSettings, unknown OutlinedButton _openSettings.

**Vedlejší účinky:** Pouze render a tear-off vazby; žádný OS dotaz přímo v buildu.

**Chyby a meze:** UI text Povoleno systémem zahrnuje i limited podle mapperu. Ani tento řádek nedokládá konkrétní kanál, DND, přesný alarm nebo doručení.

**Volající a návaznosti:** Flutter po refresh komitu a při aktualizaci widgetu/lokalizace.

**Čas a souběh:** Nezobrazuje spinner/busy během opakovaných akcí a nezamyká tlačítka při běžící Future.
