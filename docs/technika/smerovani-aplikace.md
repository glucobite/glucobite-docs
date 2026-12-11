# Centrální směrování: větve, vstupy a cílové stránky

Konkrétní reset/obnovu spodních větví, omezenou heuristiku formuláře, scroll signály a rozdíl aktivního Zpět od starého obalu popisuje [navazující technický list](zalozky-zpet-a-navrat-nahoru.md).

AppRouter registruje 50 pojmenovaných stránek a jeden společný stavový shell. Pět stránek stojí mimo spodní navigaci. Dalších 45 tvoří čtyři samostatné navigátory v pořadí Přehled, Deník, Statistiky a Menu. Builder pouze sestaví cílový widget; otevření cesty se nesmí vyložit jako úspěšné uložení dávky, připojení senzoru, udělení souhlasu, export nebo smazání účtu.

[Individuální reference](../reference/mobile/smerovani-aplikace.md) · [Zachované přihlášení](../reference/mobile/prihlaseni-navaznosti.md) · [Zachované U8 vstupy](../reference/mobile/u8-predvyber-a-karta.md) · [UI historie oznámení](historie-oznameni-ui.md)

## Stav a rozsah ověření

Vlastník oblasti:mobil a navigace. Celý router a všech 46 doplněných individuálních významů prošlo zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Čtyři dosavadní auth/U8 karty zůstávají vlastní autoritou;nepřidávají se podruhé. Čtyřicet čtyři nových callbacků má vlastní stálou roli.

Přečtené deklarace 44 cílových konstruktorů nejsou úplným přezkumem všech jejich modulů. Lokální zdroj go_router13.2.5 dokládá konkrétní knihovní pravidla,nikoli běžící verzi instalovaného APK. Žádná aplikace,router,Flutter test,deep-link,DB,prefs,účet nebo síť se nevykonávaly.

## Kde router skutečně vstupuje do aplikace

`GlucoBiteApp` v běžné větvi předává `AppRouter.router` do `MaterialApp.router`. Pokud `AppVersionGate.updateRequired` obsahuje výzvu, jeho větev místo routeru sestaví samostatný MaterialApp s ForceUpdatePage. Router tedy není bezpodmínečně viditelný v každém stavu aplikace. Main se před runApp pokouší inicializovat DI; AppRouter při prvním použití svého statického routeru potřebuje zaregistrovaný `AuthStateNotifier` a redirect později auth/settings služby. Z deklarace nelze zaručit úspěch této inicializace.

`initialLocation: '/login'` je zadaná výchozí adresa. Neznamená, že každý start musí ignorovat platformní URL: lokální knihovna má `overridePlatformDefaultLocation=false`; jiná neprázdná platformní počáteční adresa než `/` má v `_effectiveInitialLocation` přednost. OS registrace, spuštění deep-linku a jeho reálné doručení nebyly tímto blokem ověřeny.

Globální redirect je stará zachovaná karta. Při vyhodnocení zapisuje normalizovaný slug obrazovky do ErrorTelemetry, čte auth a podle potřeby dokončení wizardu. Reset hesla, registrace a relogin mají výjimku; nepřihlášeného ostatní cesta může odvést na login a přihlášeného s nedokončeným průvodcem na wizard. `refreshListenable` je AuthStateNotifier; ten notifikuje jen při skutečné změně svého bool. Jednotlivé nové buildery tuto logiku nekopírují ani nevydávají za vlastní serverovou autorizaci.

## Větve a jejich životnost

| Index a klíč | Výchozí GoRoute | Počet stránek | Obsah |
|---|---|---:|---|
| 0 / `branch-prehled` | `/dashboard` | 7 | Přehled a zápisové vstupy včetně U8 a korekce |
| 1 / `branch-denik` | `/record-history` | 2 | Deník a typovaný detail jídla |
| 2 / `branch-statistiky` | `/insulin-statistics` | 1 | Statistiky inzulínu |
| 3 / `branch-menu` | `/menu` | 35 | Menu, nastavení, senzory a další samostatné stránky |

Všechny čtyři GlobalKey jsou ve stejném pořadí jako `StatefulShellBranch`. Žádná branch zde nedostává explicitní initialLocation; knihovna odvodí její první GoRoute. `StatefulShellRoute.indexedStack` předá navigationShell do MainScaffold, které jej vykreslí jako body a podle currentIndex zvýrazní tab. Od RUN10 builder shellu předá i `bezFabu: bezFabuNaCeste(state.uri.path)`: na cestách darování dat (`/donation…`) MainScaffold plovoucí plus nezobrazí. Historie navštívených větví je podle knihovny oddělená; `goBranch` obnoví uložený match list, nebo otevře odvozený počátek. Není to automatická trvalá historie po restartu.

Chování klepnutí na tab a ochranu rozepsaných formulářů vlastní `TabNavigace` a MainScaffold. Jejich skutečný caller dostává stejné branchNavigatorKeys. Tato třída sama nezajišťuje reset dat při změně účtu, vlastní generaci nebo zrušení asynchronních akcí stránek; klíče i router jsou statické. Lomítka v `/body-stats/stress` nevytvářejí další branch nebo vnořený GoRoute: v tomto modulu jsou všechny stránky plochými sourozenci uvnitř své větve.

## Úplné vazby stránek

Tabulka obsahuje všech 50 registrovaných stránek. Samotný shell navíc sestaví MainScaffold a nemá vlastní GoRoute URL.

| Cesta | Jméno | Umístění | Cílový widget |
|---|---|---|---|
| `/login` | `login` | mimo shell | `LoginPage` |
| `/relogin` | `relogin` | mimo shell | `LoginPage(znovuPrihlaseni:true)` |
| `/wizard` | `wizard` | mimo shell | `AppConfig.wizardV2Enabled ? WizardV2Page : WizardPage` |
| `/reset-password` | `reset-password` | mimo shell | `ResetPasswordPage(token:state.uri.queryParameters[token])` |
| `/register` | `register` | mimo shell | `RegisterPage(kodPozvanky:state.uri.queryParameters[invite_code], serverZOdkazu:state.uri.queryParameters[server])` |
| `/dashboard` | `dashboard` | větev 0 | `DashboardPage` |
| `/manual-glucose` | `manual-glucose` | větev 0 | `ManualGlucoseEntryPage` |
| `/insulin-entry` | `insulin-entry` | větev 0 | `InsulinEntryPage` |
| `/quick-add` | `quick-add` | větev 0 | `QuickAddPage` |
| `/meal-ai` | `meal-ai` | větev 0 | `JidloSAiPage` |
| `/meal-manual` | `meal-manual` | větev 0 | `JidloBezKataloguPage` |
| `/korekce` | `korekce` | větev 0 | `KorekcePage` |
| `/record-history` | `record-history` | větev 1 | `RecordHistoryPage` |
| `/meal-detail` | `meal-detail` | větev 1 | `MealDetailPage(meal:MealEventRow) or RecordHistoryPage` |
| `/insulin-statistics` | `insulin-statistics` | větev 2 | `InsulinStatisticsPage` |
| `/menu` | `menu` | větev 3 | `MenuPage` |
| `/settings` | `settings` | větev 3 | `SettingsPage` |
| `/sensor` | `sensor` | větev 3 | `SensorHubPage` |
| `/sensor-libre` | `sensor-libre` | větev 3 | `SensorLibrePage` |
| `/sensor-dexcom` | `sensor-dexcom` | větev 3 | `SensorDexcomPage` |
| `/sensor-syai` | `sensor-syai` | větev 3 | `SensorSyaiPage` |
| `/blood-pressure` | `blood-pressure` | větev 3 | `BloodPressureEntryPage` |
| `/hba1c-weight-trend` | `hba1c-weight-trend` | větev 3 | `Hba1cWeightTrendPage` |
| `/debug` | `debug` | větev 3 | `DebugPage` |
| `/diagnostics` | `diagnostics` | větev 3 | `DiagnosticsPage` |
| `/nahlasit-problem` | `nahlasit-problem` | větev 3 | `NahlasitProblemPage` |
| `/meals-catalog` | `meals-catalog` | větev 3 | `MealsCatalogPage` |
| `/insulin-pens` | `insulin-pens` | větev 3 | `InsulinPensPage` |
| `/rescue-items` | `rescue-items` | větev 3 | `RescueItemsPage` |
| `/notifications` | `notifications` | větev 3 | `NotificationsPage` |
| `/notification-history` | `notification-history` | větev 3 | `NotificationHistoryPage` |
| `/body-stats/stress` | `body-stats-stress` | větev 3 | `BodyStatsPlaceholderPage(title:Stres)` |
| `/body-stats/steps` | `body-stats-steps` | větev 3 | `BodyStatsPlaceholderPage(title:Kroky)` |
| `/body-stats/sleep` | `body-stats-sleep` | větev 3 | `BodyStatsPlaceholderPage(title:Spánek)` |
| `/health-hub` | `health-hub` | větev 3 | `HealthHubPage` |
| `/wearable-source-priority` | `wearable-source-priority` | větev 3 | `WearableSourcePriorityPage` |
| `/garmin-setup` | `garmin-setup` | větev 3 | `GarminSetupPage` |
| `/garmin-dashboard` | `garmin-dashboard` | větev 3 | `GarminDashboardPage` |
| `/garmin-ciq` | `garmin-ciq` | větev 3 | `GarminCIQSettingsPage` |
| `/garmin-pair` | `garmin-pair` | větev 3 | `GarminPairPage` |
| `/export` | `export` | větev 3 | `ExportPage` |
| `/profile` | `profile` | větev 3 | `ProfilePage` |
| `/account` | `account` | větev 3 | `AccountPage` |
| `/household-invites` | `household-invites` | větev 3 | `PozvankyDomacnostiPage` |
| `/supplies` | `supplies` | větev 3 | `SuppliesPage` |
| `/labs` | `labs` | větev 3 | `LabsPage` |
| `/consents` | `consents` | větev 3 | `ConsentsPage` |
| `/my-data` | `my-data` | větev 3 | `MyDataPage` |
| `/donation` | `donation` | větev 3 | `DarovaniPage` |
| `/donation/pruvodce` | `donation-pruvodce` | větev 3 | `DarovaniPruvodcePage` |
## Čtyři zvláštní předání a brány

`/wizard` používá `AppConfig.wizardV2Enabled ? WizardV2Page() : WizardPage()`. Zdrojový compile-time flag WIZARD_V2 má default true; nečte se hodnota skutečné instalace ani `.env`. Tento výběr neurčuje dokončení průvodce a sám neukládá onboarding. Samostatná route zůstává mimo spodní lištu. Settings má vlastní `context.go('/wizard')`.

`/reset-password` předá `state.uri.queryParameters['token']` do nullable token konstruktoru. Router nekontroluje neprázdnost, platnost nebo expiraci a neprovádí změnu hesla. Null/empty kontrolu má až `_submit` cílové stránky; server má další vlastní smlouvu. Komentář o `glucobite://...` není nový doklad funkční OS registrace. Relogin používá stejný LoginPage s `znovuPrihlaseni:true`, ale jeho konkrétní stará karta i globální výjimka se nemění.

`/meal-detail` přijímá jedině skutečný `MealEventRow` v `state.extra`. Pro jiný typ nebo null vrátí `const RecordHistoryPage()`. To **nemění URL** na `/record-history`, nevolá pop/go a nevyhledává jídlo podle ID. Zůstane adresa `/meal-detail` s náhradním widgetem. Vlastní parametrická `/meal-detail/:id` není registrovaná, navzdory ilustračnímu příkladu takového slugu v komentáři telemetrie. Extra je paměťový objekt a nepředstavuje serializovanou obnovu po restartu. Builder sám neověřuje account ownership, deleted stav nebo stáří row. Aktivní vlastní literal push této path se mimo deklaraci a komentáře v mobile/lib nenašel.

`/register` existuje vždy v seznamu rout a má globální auth výjimku. `AppConfig.enableRegistration` se používá pro viditelnost odkazu v LoginPage, s default true ve zdroji. Zdejší builder tento flag netestuje. Skrytý link proto není routerový zákaz přímé adresy, a už vůbec ne serverová registrační politika. Otevření widgetu samo nový účet nevytvoří.

`/debug` má samostatný route redirect `kDebugMode ? null : '/'`. Flutter zde definuje debug jako negaci release i profile režimu. Builder DebugPage už flag znovu nekontroluje. Pro nondebug je návrat **doslova `/`**, kterou tento router vůbec nedefinuje; není to explicitní `/dashboard`. Globální auth/wizard redirect může adresu znovu změnit, jinak lokální knihovna pro nenalezenou shodu používá standardní error zpracování. Není vlastní errorBuilder, errorPageBuilder nebo onException v této konfiguraci. Reálné chování konkrétního telefonu se nespouštělo. `/diagnostics` stejnou lokální debug bránu nemá; nelze ji zaměnit za /debug.

## Předání, která se zde nekonají

Ostatní const buildery nečtou context ani state: nedosazují extra, pathParameters nebo query do cílového widgetu. InsulinEntryPage tak z této cesty dostane výchozí nullable initialTime/initialAmount/unknownDoseId a `predvyplnenoZKarty=false`. QuickAddPage zde nedostane predvybraneJidlo ani casJidla. Podobně `/insulin-pens` nepřebírá penId a příkaz výměny z pending tap payloadu; MainScaffold pouze otevře stejnou stránku per. Následná UI doménová práce má své samostatné kontrakty.

Tři `/body-stats/...` stránky jsou opravdu `BodyStatsPlaceholderPage` s pevnými českými title Stres, Kroky a Spánek. Cílové tělo zobrazuje construction ikonu a lokalizované comingSoon texty. Z názvu cesty se nesmí vytvořit příslib hotového grafu nebo zpracování dat. Naopak `/health-hub` a `/wearable-source-priority` mají vlastní konkrétní widgety; toto směrování je nerozšiřuje na vykonané propojení nebo změnu priority.

`/notifications` otevírá nastavení, `/notification-history` místní archiv. Do historie vede MenuPage i odkaz detailu oznámení; tento builder nepřijímá konkrétní entry a sám nic nepotvrzuje. `/profile` míří na klinický profil, zatímco `/account` na identitu účtu. Záměna těchto sousedních vstupů by zkreslila smysl akcí uživatele.
