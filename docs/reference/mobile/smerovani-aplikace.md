# Reference centrálního směrování aplikace

Reference popisuje centrální směrování a jednotlivé role callbacků. Samostatný doplněk `/sensor-syai` vymezuje pouze novou registraci a její vazbu na již popsanou stránku; nepředstavuje nový úplný inventář ani provozní ověření routeru. [Mobilní darování](../../technika/darovani-dat-mobil.md).

[Větve, vstupy a úplná mapa](../../technika/smerovani-aplikace.md)

Čtyři dříve dokumentované karty mají zachované vlastní reference v následující tabulce. Další individuální karty níže ponechávají své stabilní identity; vložení route Syai nepřečíslovává historické callbacky. Konstrukce widgetu neprokazuje dostupnost služby, přihlášení ani příjem měření. [Darování](../../technika/darovani-dat-mobil.md).

## Zachované čtyři karty

| Již popsaná definice | Autorita |
|---|---|
| `AppRouter.@redirect:1` | [Původní karta](prihlaseni-navaznosti.md#symbol-67b138bee7435b20) |
| `AppRouter.@builder:2` | [Původní karta](prihlaseni-navaznosti.md#symbol-40fcd02b09077396) |
| `AppRouter.@builder:11` | [Původní karta](u8-predvyber-a-karta.md#symbol-2e87be4651db3d10) |
| `AppRouter.@builder:12` | [Původní karta](u8-predvyber-a-karta.md#symbol-0818b19538b325db) |

<a id="symbol-586d97f3a7fe8370"></a>
### `AppRouter`

**ID:** `SYMBOL-586d97f3a7fe8370` · **Zdroj:** `mobile/lib/core/router/app_router.dart:72–482`

```dart
class AppRouter
```

**Účel:** Soustředí statické směrování aplikace a čtyři navigační větve.

**Vstupy:** Původní závislosti přihlášení a úvodního průvodce, context, state a navigationShell.

**Výstup:** GoRouter s 50 GoRoute stránkami (ve vydaném APK 1.44.0+58 49) a čtyřmi klíči navigátorů.

**Postup:** Ponechá initialLocation=/login a původní redirect. Větve mají 7/2/1/35 stránek (Menu ve vydaném APK 1.44.0+58 34); nové /donation a /donation/pruvodce patří do Menu.

**Vedlejší účinky:** Připojí auth listenable; původní redirect aktualizuje ErrorTelemetry. Buildery konstruují widgety.

**Chyby a meze:** Nemá vlastní errorBuilder, klíč větve vázaný na účet nebo doklad skutečného OS deep linku.

**Současný kód** (HEAD `c11ab06b7`): V Menu přibyly `/sensor-syai` a pozvánky domácnosti (`kPozvankyDomacnostiRoute`) a registrace dostává z dotazu `invite_code` a `server`; to je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); trasy jsou i v revizích APK 1.46.1+61 a 1.46.2+62. Cesta `/nahlasit-problem` není ve vydaném APK 1.44.0+58, je až od APK 1.45.0+59, tedy i v 1.46.0+60 až 1.46.2+62.

**RUN10** (HEAD `087d726fa`, kód `e430febf5`): builder shellu [`AppRouter.@builder:6`](#symbol-0c3332aa6941b1f8) předává `MainScaffold` i `bezFabu: bezFabuNaCeste(state.uri.path)`, takže obrazovky darování dat nemají plovoucí plus. Komentář u `/donation` uvádí jako vstup Menu › Záznamy a data i Nastavení → Soukromí. Počet tras ani větví se nemění.

**Volající a návaznosti:** GlucoBiteApp.routerConfig, MainScaffold a konkrétní navigační ovladače UI.

**Čas a souběh:** Statická konfigurace. Staré důkazy redirectu zůstávají historické; F9 delta byla pouze přečtena.

**Platnost ověření:** Aktuální F9 delta posouzena zdrojově 25. října 2026. Dřívější izolované runtime důkazy zůstávají v historii u původního SHA; žádný se zde neopakoval.

<a id="symbol-2bc56ac2510de6f3"></a>
### `AppRouter._`

**ID:** `SYMBOL-2bc56ac2510de6f3` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/router/app_router.dart:73–73`

```dart
AppRouter._()
```

Brání běžné vnější konstrukci utility třídy s čistě statickým routerem.

**Vstupy:** Soukromý bezparametrický konstruktor.

**Výstup:** Instance AppRouter jen uvnitř stejné knihovny, pokud by byla vytvořena.

**Postup:** Prázdné tělo; žádný veřejný factory nebo singleton instance se zde nevytváří.

**Vedlejší účinky:** Sám nečte GetIt ani nestartuje navigaci.

**Chyby a meze:** Není obsluha chyb, validace nebo reset routeru. Vlastní runtime instanci konstruktoru ve zdroji caller nepoužívá.

**Volající a návaznosti:** Statické AppRouter.router/branchNavigatorKeys se používají přímo; aktivní invokace AppRouter._ nenalezena.

**Čas a souběh:** Konstruktor neřídí životnost statických polí ani obnovu účtu.

<a id="symbol-f4a316db5d7fc953"></a>
### `AppRouter.@builder:1`

**ID:** `SYMBOL-f4a316db5d7fc953` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:145–145`

```dart
(context, state)
```

Sestaví běžnou přihlašovací stránku bez režimu opětovného přihlášení.

**Stálá role callbacku:** `navigation.router.page.login`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /login, name login, mimo stavový shell.

**Výstup:** const LoginPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Global redirect může přihlášeného odvést podle dokončení průvodce; nejde o volání login API.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Global redirect může přihlášeného odvést podle dokončení průvodce; nejde o volání login API.

**Volající a návaznosti:** GoRouter při sestavení shody /login mimo stavový shell. Konfigurovaná initialLocation; starý top-level redirect posílá nepřihlášeného na /login.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Nejprve může působit zachovaný globální redirect mimo tento callback.

<a id="ui-78fe6fdb7ee8527b"></a>**Registrace cesty** `UI-78fe6fdb7ee8527b`: `app_router.dart:142–146`, path `/login`, name `login`, mimo stavový shell (bez spodní lišty); cíl `LoginPage()` bez režimu opětovného přihlášení (builder `AppRouter.@builder:1` výše). Ochrana: globální `AppRouter.@redirect:1` nepřihlášeného nechá, přihlášeného pošle na `/dashboard`, nebo na `/wizard` bez dokončeného průvodce; cesta je i `initialLocation`.

<a id="symbol-8751f64f97b6bdfb"></a>
### `AppRouter.@builder:3`

**ID:** `SYMBOL-8751f64f97b6bdfb` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:160–162`

```dart
(context, state)
```

Vybere aktuálně zkompilovanou variantu průvodce pro /wizard.

**Stálá role callbacku:** `navigation.router.page.wizard`

**Vstupy:** Context/state nepoužity; AppConfig.wizardV2Enabled z bool.fromEnvironment(WIZARD_V2, defaultValue:true).

**Výstup:** const WizardV2Page() při true, jinak const WizardPage().

**Postup:** Jediný ternární výběr; dokončení wizardu nebo rozhodnutí o potřebě otevření se zde nečte.

**Vedlejší účinky:** Konstrukce jednoho widgetu mimo StatefulShellRoute; nemá spodní navigační shell.

**Chyby a meze:** Bez catch a bez zdejšího serverového flagu. Zdrojový default true neprokazuje hodnotu nainstalovaného APK; oba cíle zůstávají registrovanou možností.

**Volající a návaznosti:** GoRoute /wizard name wizard; starý global redirect a SettingsPage:505 context.go(/wizard).

**Čas a souběh:** Flag je compile-time konstanta, ne časový nebo síťový přepínač; builder je synchronní.

<a id="ui-00f805706996f786"></a>**Registrace cesty** `UI-00f805706996f786`: `app_router.dart:156–163`, path `/wizard`, name `wizard`, mimo stavový shell (bez spodní lišty); cíl `WizardV2Page` při `AppConfig.wizardV2Enabled`, jinak `WizardPage` (builder `AppRouter.@builder:3` výše). Ochrana: globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený projde bez kontroly dokončení průvodce).

<a id="symbol-4f66502dfa2593b4"></a>
### `AppRouter.@builder:4`

**ID:** `SYMBOL-4f66502dfa2593b4` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:167–169`

```dart
(context, state)
```

Předá query token do obrazovky obnovení hesla.

**Stálá role callbacku:** `navigation.router.page.reset-password`

**Vstupy:** GoRouterState state.uri.queryParameters[token]; BuildContext se nepoužije.

**Výstup:** ResetPasswordPage(token: nullable String).

**Postup:** Přečte konkrétní klíč token a bez validace předá konstruktoru. Nečte state.extra ani ID v cestě.

**Vedlejší účinky:** Vytvoří widget; nevolá reset API, nezapisuje heslo a neruší existující session.

**Chyby a meze:** Chybějící/prázdný token není routerem odmítnut. ResetPasswordPage._submit teprve kontroluje null/empty, server řeší svou validaci.

**Volající a návaznosti:** GoRoute /reset-password name reset-password je výjimkou zachovaného auth redirectu. Komentář cíle zmiňuje deep-link, OS doručení nebylo zkoušeno.

**Čas a souběh:** Synchronní předání aktuálního URL snapshotu; žádná lokální expirace tokenu v callbacku.

<a id="ui-ba9335bfb5dacb0e"></a>**Registrace cesty** `UI-ba9335bfb5dacb0e`: `app_router.dart:164–170`, path `/reset-password`, name `reset-password`, mimo stavový shell (bez spodní lišty); cíl `ResetPasswordPage` s dotazovým parametrem `token` (může chybět) (builder `AppRouter.@builder:4` výše). Ochrana: žádná; globální `AppRouter.@redirect:1` ji propustí i bez přihlášení (výjimka spolu s `/register` a `/relogin`).

<a id="symbol-64329eff18b51339"></a>
### `AppRouter.@builder:5`

**ID:** `SYMBOL-64329eff18b51339` · **Umístění:** `mobile/lib/core/router/app_router.dart:177–180`

```dart
(context, state)
```

Vrátí `RegisterPage` s `invite_code` a `server` z query. Builder parametry nevaliduje, kód neposílá a server nemění. Registrace/serverová karta provedou vlastní omezení a potvrzení.

<a id="ui-e7abea2dbe76edac"></a>**Registrace cesty** `UI-e7abea2dbe76edac`: `app_router.dart:173–181`, path `/register`, name `register`, mimo stavový shell (bez spodní lišty); cíl `RegisterPage` s dotazovými parametry `invite_code` a `server` (builder `AppRouter.@builder:5` výše). Ochrana: žádná; globální `AppRouter.@redirect:1` ji propustí i bez přihlášení (výjimka spolu s `/reset-password` a `/relogin`).

<a id="symbol-0c3332aa6941b1f8"></a>
### `AppRouter.@builder:6`

**ID:** `SYMBOL-0c3332aa6941b1f8` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:185–189`

```dart
(context, state, navigationShell)
```

Předá stavový shell do společného MainScaffold.

**Stálá role callbacku:** `navigation.router.shell.main`

**Vstupy:** BuildContext, GoRouterState a StatefulNavigationShell navigationShell; tělo použije navigationShell a od RUN10 i `state.uri.path`.

**Výstup:** `MainScaffold(navigationShell: navigationShell, bezFabu: bezFabuNaCeste(state.uri.path))`.

**Postup:** Konstruktor dostane přesně knihovnou předaný shell; nevytváří jiný GoRouter nebo druhou sadu branch klíčů. Příznak `bezFabu` je true na `/donation` a pod `/donation/` (obrazovky darování dat bez plovoucího plus).

**Vedlejší účinky:** Sestaví společný kontejner pro body a spodní lištu; vlastní lifecycle MainScaffold má oddělené již popsané chování.

**Chyby a meze:** Tento callback neřeší systémové Back, rozepsané formuláře nebo reset indexu; ty patří MainScaffold/TabNavigace. Bez vlastní async práce/catch.

**Volající a návaznosti:** StatefulShellRoute.indexedStack builder v AppRouter. MainScaffold.build zobrazí navigationShell a čtyři taby; při `bezFabu` vynechá plovoucí plus. [`bezFabuNaCeste`](chatgpt-ui.md#symbol-ac63d1716a79c686).

**Čas a souběh:** Knihovna udržuje samostatné navigátory navštívených větví. Builder nepřenáší persistovanou historii mezi restarty nebo účty.

<a id="symbol-c0f4970b01898141"></a>
### `AppRouter.@builder:7`

**ID:** `SYMBOL-c0f4970b01898141` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:197–197`

```dart
(context, state)
```

Otevře kořen větve Přehled.

**Stálá role callbacku:** `navigation.router.page.dashboard`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /dashboard, name dashboard, ve větvi 0.

**Výstup:** const DashboardPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. V tomto builderu nejsou parametry data, zdroj CGM nebo konkrétní graf.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. V tomto builderu nejsou parametry data, zdroj CGM nebo konkrétní graf.

**Volající a návaznosti:** GoRouter při sestavení shody /dashboard ve větvi 0. Global redirect po dokončeném wizardu; TabNavigace branch0.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-b3b1c7c04c26af36"></a>**Registrace cesty** `UI-b3b1c7c04c26af36`: `app_router.dart:194–198`, path `/dashboard`, name `dashboard`, ve větvi 0 (Přehled); cíl `DashboardPage` (builder `AppRouter.@builder:7` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-f99e8f1ddf98b3a0"></a>
### `AppRouter.@builder:8`

**ID:** `SYMBOL-f99e8f1ddf98b3a0` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:202–202`

```dart
(context, state)
```

Otevře ruční zápis glykémie v navigátoru Přehledu.

**Stálá role callbacku:** `navigation.router.page.manual-glucose`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /manual-glucose, name manual-glucose, ve větvi 0.

**Výstup:** const ManualGlucoseEntryPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Nastavení formuláře ani uložení hodnoty není argumentem tohoto builderu.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Nastavení formuláře ani uložení hodnoty není argumentem tohoto builderu.

**Volající a návaznosti:** GoRouter při sestavení shody /manual-glucose ve větvi 0. FabAkceCile.glykemie a společná obsluha FAB.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-5a4893ff8fa84cb2"></a>**Registrace cesty** `UI-5a4893ff8fa84cb2`: `app_router.dart:199–203`, path `/manual-glucose`, name `manual-glucose`, ve větvi 0 (Přehled); cíl `ManualGlucoseEntryPage` (builder `AppRouter.@builder:8` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-cb2377c5f6a1dedd"></a>
### `AppRouter.@builder:9`

**ID:** `SYMBOL-cb2377c5f6a1dedd` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:207–207`

```dart
(context, state)
```

Otevře formulář zápisu inzulínu v první větvi.

**Stálá role callbacku:** `navigation.router.page.insulin-entry`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /insulin-entry, name insulin-entry, ve větvi 0.

**Výstup:** const InsulinEntryPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Nevkládá předvyplněnou dávku z notifikace a sám nic neukládá.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Nevkládá předvyplněnou dávku z notifikace a sám nic neukládá.

**Volající a návaznosti:** GoRouter při sestavení shody /insulin-entry ve větvi 0. FabAkceCile.inzulin; MainScaffold:169 po některých pending tap cílech.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-ba29210a55bcdf0e"></a>**Registrace cesty** `UI-ba29210a55bcdf0e`: `app_router.dart:204–208`, path `/insulin-entry`, name `insulin-entry`, ve větvi 0 (Přehled); cíl `InsulinEntryPage` (builder `AppRouter.@builder:9` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-9e3e8f1c963c636e"></a>
### `AppRouter.@builder:10`

**ID:** `SYMBOL-9e3e8f1c963c636e` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:212–212`

```dart
(context, state)
```

Otevře rychlé přidání jídla jako původní katalogový vstup.

**Stálá role callbacku:** `navigation.router.page.quick-add`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /quick-add, name quick-add, ve větvi 0.

**Výstup:** const QuickAddPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Žádný food ID nebo předaný jídelní návrh se ze state.extra nebere.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Žádný food ID nebo předaný jídelní návrh se ze state.extra nebere.

**Volající a návaznosti:** GoRouter při sestavení shody /quick-add ve větvi 0. FabAkceCile.jidlo; ostatní U8 cesty mají vlastní již popsané buildery.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-2ce329a09044fc32"></a>**Registrace cesty** `UI-2ce329a09044fc32`: `app_router.dart:209–213`, path `/quick-add`, name `quick-add`, ve větvi 0 (Přehled); cíl `QuickAddPage` (builder `AppRouter.@builder:10` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-d3e5868e133ccb0f"></a>
### `AppRouter.@builder:13`

**ID:** `SYMBOL-d3e5868e133ccb0f` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:231–231`

```dart
(context, state)
```

Otevře samostatnou kalkulačku korekce bez jídla.

**Stálá role callbacku:** `navigation.router.page.korekce`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /korekce, name korekce, ve větvi 0.

**Výstup:** const KorekcePage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Jméno kKorekceRoute je korekce bez lomítka, cesta je /korekce; builder výpočet dávky neprovádí.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Jméno kKorekceRoute je korekce bez lomítka, cesta je /korekce; builder výpočet dávky neprovádí.

**Volající a návaznosti:** GoRouter při sestavení shody /korekce ve větvi 0. KorekceTlacitko:55 pushNamed(kKorekceRoute); FabAkceCile.korekce.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-eef76bd06abb577b"></a>**Registrace cesty** `UI-eef76bd06abb577b`: `app_router.dart:228–232`, path `/korekce`, name `kKorekceRoute` (= `korekce`), ve větvi 0 (Přehled); cíl `KorekcePage` (builder `AppRouter.@builder:13` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-188cefce83bd3cac"></a>
### `AppRouter.@builder:14`

**ID:** `SYMBOL-188cefce83bd3cac` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:241–241`

```dart
(context, state)
```

Otevře kořen Deníku ve druhém navigátoru.

**Stálá role callbacku:** `navigation.router.page.record-history`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /record-history, name record-history, ve větvi 1.

**Výstup:** const RecordHistoryPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Nečte query filtry a nevybírá konkrétní záznam ze state.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Nečte query filtry a nevybírá konkrétní záznam ze state.

**Volající a návaznosti:** GoRouter při sestavení shody /record-history ve větvi 1. TabNavigace branch1; fallback view jídelního detailu používá stejnou třídu.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-426963f94a5ac04f"></a>**Registrace cesty** `UI-426963f94a5ac04f`: `app_router.dart:238–242`, path `/record-history`, name `record-history`, ve větvi 1 (Deník); cíl `RecordHistoryPage` (builder `AppRouter.@builder:14` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-f0dc36f9b1e60a09"></a>
### `AppRouter.@builder:15`

**ID:** `SYMBOL-f0dc36f9b1e60a09` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:249–255`

```dart
(context, state)
```

Rozliší typovaný jídelní detail od náhradního zobrazení Deníku.

**Stálá role callbacku:** `navigation.router.page.meal-detail`

**Vstupy:** GoRouterState.extra jako Object?; context nepoužit. Platný typ je skutečný MealEventRow.

**Výstup:** MealDetailPage(meal:meal) pro typovou shodu, jinak const RecordHistoryPage().

**Postup:** Uloží state.extra do meal, otestuje is! MealEventRow a bez dalších podmínek vrátí fallback; pro platný typ předá tentýž objekt.

**Vedlejší účinky:** Pouze výběr cílového widgetu; žádný DB lookup, Navigator.pop nebo změna URL.

**Chyby a meze:** Fallback zachová adresu /meal-detail, nejde o redirect na /record-history. Nekontroluje account ownership, stáří nebo deleted stav row. Parametr /meal-detail/:id není registrovaný.

**Volající a návaznosti:** GoRoute /meal-detail name meal-detail ve větvi 1; literal aktivního vlastního push v mobile/lib nenalezen. Nelze z komentáře o deep-link odvodit fungující OS cestu.

**Čas a souběh:** Extra je paměťový snapshot předaný callerem; samotná URL jej neumí rekonstruovat nebo garantovat po reloadu/restartu.

<a id="ui-a70198e79db6472f"></a>**Registrace cesty** `UI-a70198e79db6472f`: `app_router.dart:246–256`, path `/meal-detail`, name `meal-detail`, ve větvi 1 (Deník); cíl `MealDetailPage`, když `extra` je `MealEventRow`, jinak na téže adrese `RecordHistoryPage` (zmrazený inventář uvádí jen tuto náhradu) (builder `AppRouter.@builder:15` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-405b450dc09e655e"></a>
### `AppRouter.@builder:16`

**ID:** `SYMBOL-405b450dc09e655e` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:265–265`

```dart
(context, state)
```

Otevře kořen větve Statistiky.

**Stálá role callbacku:** `navigation.router.page.insulin-statistics`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /insulin-statistics, name insulin-statistics, ve větvi 2.

**Výstup:** const InsulinStatisticsPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Parametry data, typ inzulínu nebo délka okna se v routeru nepředávají.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Parametry data, typ inzulínu nebo délka okna se v routeru nepředávají.

**Volající a návaznosti:** GoRouter při sestavení shody /insulin-statistics ve větvi 2. TabNavigace branch2.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-61130a44285bc339"></a>**Registrace cesty** `UI-61130a44285bc339`: `app_router.dart:262–266`, path `/insulin-statistics`, name `insulin-statistics`, ve větvi 2 (Statistiky); cíl `InsulinStatisticsPage` (builder `AppRouter.@builder:16` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-d0618691d4f875ce"></a>
### `AppRouter.@builder:17`

**ID:** `SYMBOL-d0618691d4f875ce` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:275–275`

```dart
(context, state)
```

Otevře kořen čtvrté větve Menu.

**Stálá role callbacku:** `navigation.router.page.menu`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /menu, name menu, ve větvi 3.

**Výstup:** const MenuPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Návrat na kořen a ochranu rozepsaného formuláře řídí TabNavigace/MainScaffold, nikoli tento const builder.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Návrat na kořen a ochranu rozepsaného formuláře řídí TabNavigace/MainScaffold, nikoli tento const builder.

**Volající a návaznosti:** GoRouter při sestavení shody /menu ve větvi 3. TabNavigace branch3; MenuPage nabízí další push trasy.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-c625e75f5910fc2a"></a>**Registrace cesty** `UI-c625e75f5910fc2a`: `app_router.dart:272–276`, path `/menu`, name `menu`, ve větvi 3 (Menu); cíl `MenuPage` (builder `AppRouter.@builder:17` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-11ab92143a4871cc"></a>
### `AppRouter.@builder:18`

**ID:** `SYMBOL-11ab92143a4871cc` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:280–280`

```dart
(context, state)
```

Otevře hlavní nastavení v navigátoru Menu.

**Stálá role callbacku:** `navigation.router.page.settings`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /settings, name settings, ve větvi 3.

**Výstup:** const SettingsPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Bez zdejšího předvýběru sekce nebo provedení změny preference.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Bez zdejšího předvýběru sekce nebo provedení změny preference.

**Volající a návaznosti:** GoRouter při sestavení shody /settings ve větvi 3. MenuPage:156 context.push(/settings).

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-cfb1c4ed02aa4529"></a>**Registrace cesty** `UI-cfb1c4ed02aa4529`: `app_router.dart:277–281`, path `/settings`, name `settings`, ve větvi 3 (Menu); cíl `SettingsPage` (builder `AppRouter.@builder:18` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-333973a393d48b38"></a>
### `AppRouter.@builder:19`

**ID:** `SYMBOL-333973a393d48b38` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:285–285`

```dart
(context, state)
```

Otevře společný rozcestník senzorů.

**Stálá role callbacku:** `navigation.router.page.sensor`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /sensor, name sensor, ve větvi 3.

**Výstup:** const SensorHubPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Router nepřipojuje zařízení, nevybírá serial a nedává mu oprávnění.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Router nepřipojuje zařízení, nevybírá serial a nedává mu oprávnění.

**Volající a návaznosti:** GoRouter při sestavení shody /sensor ve větvi 3. MenuPage:81 push(/sensor); podstránky Libre/Dexcom jsou samostatné ploché routy.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-10724a7f8923d9dc"></a>**Registrace cesty** `UI-10724a7f8923d9dc`: `app_router.dart:282–286`, path `/sensor`, name `sensor`, ve větvi 3 (Menu); cíl `SensorHubPage` (builder `AppRouter.@builder:19` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-76466fd0709acede"></a>
### `AppRouter.@builder:20`

**ID:** `SYMBOL-76466fd0709acede` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:291–291`

```dart
(context, state)
```

Otevře detail a připojovací rozhraní rodiny Libre.

**Stálá role callbacku:** `navigation.router.page.sensor-libre`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /sensor-libre, name sensor-libre, ve větvi 3.

**Výstup:** const SensorLibrePage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Přímý sibling /sensor-libre, nikoli nested route pod /sensor; žádný model/serial parametr.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Přímý sibling /sensor-libre, nikoli nested route pod /sensor; žádný model/serial parametr.

**Volající a návaznosti:** GoRouter při sestavení shody /sensor-libre ve větvi 3. GoRoute /sensor-libre v branch3; sensor hub má vlastní UI řízení.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-04f2631a62d27e1f"></a>**Registrace cesty** `UI-04f2631a62d27e1f`: `app_router.dart:288–292`, path `/sensor-libre`, name `sensor-libre`, ve větvi 3 (Menu); cíl `SensorLibrePage` (builder `AppRouter.@builder:20` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-67e70509a2092a10"></a>
### `AppRouter.@builder:21`

**ID:** `SYMBOL-67e70509a2092a10` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:296–296`

```dart
(context, state)
```

Otevře samostatné rozhraní zdroje Dexcom.

**Stálá role callbacku:** `navigation.router.page.sensor-dexcom`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /sensor-dexcom, name sensor-dexcom, ve větvi 3.

**Výstup:** const SensorDexcomPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Nepřebírá účetní přihlašovací údaje ze state a neprovádí spojení se zdrojem.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Nepřebírá účetní přihlašovací údaje ze state a neprovádí spojení se zdrojem.

**Volající a návaznosti:** GoRouter při sestavení shody /sensor-dexcom ve větvi 3. GoRoute /sensor-dexcom v branch3.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-b8a93927cf084f3a"></a>**Registrace cesty** `UI-b8a93927cf084f3a`: `app_router.dart:293–297`, path `/sensor-dexcom`, name `sensor-dexcom`, ve větvi 3 (Menu); cíl `SensorDexcomPage` (builder `AppRouter.@builder:21` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-465c2b5c30c28cd6"></a>
### `AppRouter.@builder:sensor-syai`

**ID:** `SYMBOL-465c2b5c30c28cd6` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:302–302`

```dart
(context, state) => const SensorSyaiPage()
```

**Stálá role callbacku:** `navigation.router.page.sensor-syai`

Kvalifikace je stálá ruční role této nové routy. Číslované historické callbacky zůstávají přiřazené svým původním stránkám.

**Účel:** Sestaví konfiguraci stránky detailu Syai pro samostatnou route v navigační větvi Menu.

**Vstupy:** BuildContext context a GoRouterState state předané GoRouterem; tělo oba parametry ignoruje. Okolní GoRoute má path /sensor-syai, name sensor-syai a je v StatefulShellBranch s indexem 3.

**Výstup:** const SensorSyaiPage() jako widget cílové route. Tato konstanta je konfigurace StatefulWidgetu; sama nepotvrzuje vytvoření či načtení jeho State.

**Postup:** Při vyvolání builderu přímo vrátí SensorSyaiPage bez vlastních argumentů. Nečte query, pathParameters ani extra, nerozlišuje místní stav senzoru a nepředává přihlašovací údaje. Import cílové třídy vede na presentation/pages/cgm/sensor_syai_page.dart.

**Vedlejší účinky:** V samotném builderu není IO ani zapnutí příjmu Syai. Pozdější mount, createState, initState a načítání vlastní stránky jsou jiné již popsané jednotky.

**Chyby a meze:** Bez vlastního catch, validace dat nebo lokálního ověření přihlášení. Zápis route neprokazuje průchod globálním redirectem, registraci OS deep linku, vykreslení telefonu, běh oficiální aplikace Syai ani příjem měření.

**Volající a návaznosti:** GoRouter při sestavení shody /sensor-syai ve větvi Menu. Navazuje na již popsané SensorSyaiPage (SYMBOL-13d637fc92fff7b8), její konstruktor a createState; jejich těla ani dřívější ověření se znovu nepřebírají.

**Čas a souběh:** Synchronní builder bez await, vlastní cache, časového filtru nebo zámku. Délku života State a navigační historii určuje Flutter a router, nikoli tento výraz.

**Souvislosti:** [Stránka Syai](syai-obrazovka.md#symbol-13d637fc92fff7b8), [její životní cyklus a meze](../../technika/syai-obrazovka.md) a [uživatelský návod Syai](../../uzivatel/syai.md). Přítomnost stránky sama nepotvrzuje funkční měření.

<a id="symbol-c435aabd6c48bae4"></a>
### `AppRouter.@builder:22`

**ID:** `SYMBOL-c435aabd6c48bae4` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:307–307`

```dart
(context, state)
```

Otevře zápis krevního tlaku v navigátoru Menu.

**Stálá role callbacku:** `navigation.router.page.blood-pressure`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /blood-pressure, name blood-pressure, ve větvi 3.

**Výstup:** const BloodPressureEntryPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Přestože je FAB společný, route patří do branch3; builder nedosazuje naměřené hodnoty.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Přestože je FAB společný, route patří do branch3; builder nedosazuje naměřené hodnoty.

**Volající a návaznosti:** GoRouter při sestavení shody /blood-pressure ve větvi 3. FabAkceCile.tlak vede přes společný FAB callback na tuto path.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-12e7be16e4cffcbb"></a>**Registrace cesty** `UI-12e7be16e4cffcbb`: `app_router.dart:304–308`, path `/blood-pressure`, name `blood-pressure`, ve větvi 3 (Menu); cíl `BloodPressureEntryPage` (builder `AppRouter.@builder:22` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-3969973b1fbb2929"></a>
### `AppRouter.@builder:23`

**ID:** `SYMBOL-3969973b1fbb2929` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:312–312`

```dart
(context, state)
```

Otevře společný pohled trendu HbA1c a hmotnosti.

**Stálá role callbacku:** `navigation.router.page.hba1c-weight-trend`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /hba1c-weight-trend, name hba1c-weight-trend, ve větvi 3.

**Výstup:** const Hba1cWeightTrendPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Neurčuje datum, filtr, klinický práh nebo konkrétní laboratorní záznam.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Neurčuje datum, filtr, klinický práh nebo konkrétní laboratorní záznam.

**Volající a návaznosti:** GoRouter při sestavení shody /hba1c-weight-trend ve větvi 3. GoRoute v branch3.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-0c5aebd1f040ed94"></a>**Registrace cesty** `UI-0c5aebd1f040ed94`: `app_router.dart:309–313`, path `/hba1c-weight-trend`, name `hba1c-weight-trend`, ve větvi 3 (Menu); cíl `Hba1cWeightTrendPage` (builder `AppRouter.@builder:23` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-5ef5cba42901d4aa"></a>
### `AppRouter.@redirect:2`

**ID:** `SYMBOL-5ef5cba42901d4aa` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:319–319`

```dart
(context, state)
```

Povolí /debug jen v debug buildu a jinak vrátí kořenové lomítko.

**Stálá role callbacku:** `navigation.router.guard.debug-build`

**Vstupy:** Context/state nepoužity; Flutter compile-time kDebugMode.

**Výstup:** null pokud kDebugMode, jinak String /.

**Postup:** Ternární route-level redirect; builder DebugPage je samostatný callback a sám flag netestuje.

**Vedlejší účinky:** Návrat nové adresy pro další vyhodnocení GoRouter; nemaže data a neotevírá přímý widget.

**Chyby a meze:** Path / není v tomto routeru deklarovaná. Nelze přímo slíbit návrat na Přehled; globální auth/wizard redirect může výsledek dál měnit, jinak knihovna používá své zpracování neshody/error. Žádný vlastní errorBuilder.

**Volající a návaznosti:** GoRoute /debug ve větvi 3 před @builder:24; Settings může mít vlastní viditelnost odkazu, nenahrazuje to tuto bránu.

**Čas a souběh:** Synchronní podle režimu buildu; profile/release se zde nepovažují za debug. Nejde o serverové role nebo dynamický feature flag.

<a id="symbol-95406904cac98c2e"></a>
### `AppRouter.@builder:24`

**ID:** `SYMBOL-95406904cac98c2e` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:320–320`

```dart
(context, state)
```

Sestaví vývojovou stránku, jen když ji GoRouter po debug redirectu skutečně pustí.

**Stálá role callbacku:** `navigation.router.page.debug`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /debug, name debug, ve větvi 3.

**Výstup:** const DebugPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Builder sám kDebugMode nekontroluje; ochrana je ve vedlejším route redirectu.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Builder sám kDebugMode nekontroluje; ochrana je ve vedlejším route redirectu.

**Volající a návaznosti:** GoRouter při sestavení shody /debug ve větvi 3. Route má vlastní AppRouter.@redirect:2 před builderem.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-f629699d583b475f"></a>**Registrace cesty** `UI-f629699d583b475f`: `app_router.dart:314–321`, path `/debug`, name `debug`, ve větvi 3 (Menu); cíl `DebugPage` (builder `AppRouter.@builder:24` výše). Ochrana: globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, bez dokončeného průvodce na `/wizard`) a navíc vlastní `AppRouter.@redirect:2`: mimo `kDebugMode` vrátí `/`, které router nedeklaruje.

<a id="symbol-1e4792fcf547635a"></a>
### `AppRouter.@builder:25`

**ID:** `SYMBOL-1e4792fcf547635a` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:325–325`

```dart
(context, state)
```

Otevře diagnostické UI v Menu.

**Stálá role callbacku:** `navigation.router.page.diagnostics`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /diagnostics, name diagnostics, ve větvi 3.

**Výstup:** const DiagnosticsPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Nemá stejný route-level debug gate jako /debug; zdejší otevření samo nic neexportuje ani nemění.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Nemá stejný route-level debug gate jako /debug; zdejší otevření samo nic neexportuje ani nemění.

**Volající a návaznosti:** GoRouter při sestavení shody /diagnostics ve větvi 3. GoRoute /diagnostics v branch3.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-23a593bc49511b97"></a>**Registrace cesty** `UI-23a593bc49511b97`: `app_router.dart:322–326`, path `/diagnostics`, name `diagnostics`, ve větvi 3 (Menu); cíl `DiagnosticsPage` (builder `AppRouter.@builder:25` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-06282434571a7b61"></a>
### `AppRouter.@builder:26`

**ID:** `SYMBOL-06282434571a7b61` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:336–336`

```dart
(context, state)
```

Otevře správu/prohlížení katalogu jídel.

**Stálá role callbacku:** `navigation.router.page.meals-catalog`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /meals-catalog, name meals-catalog, ve větvi 3.

**Výstup:** const MealsCatalogPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Bez query vyhledávání nebo ID potraviny z routeru; nejde o QuickAddPage.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Bez query vyhledávání nebo ID potraviny z routeru; nejde o QuickAddPage.

**Volající a návaznosti:** GoRouter při sestavení shody /meals-catalog ve větvi 3. MenuPage:125 context.push(/meals-catalog).

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-a06a91e2946651eb"></a>**Registrace cesty** `UI-a06a91e2946651eb`: `app_router.dart:333–337`, path `/meals-catalog`, name `meals-catalog`, ve větvi 3 (Menu); cíl `MealsCatalogPage` (builder `AppRouter.@builder:26` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-adca627ad00c61c5"></a>
### `AppRouter.@builder:27`

**ID:** `SYMBOL-adca627ad00c61c5` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:341–341`

```dart
(context, state)
```

Otevře seznam a správu per.

**Stálá role callbacku:** `navigation.router.page.insulin-pens`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /insulin-pens, name insulin-pens, ve větvi 3.

**Výstup:** const InsulinPensPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Nepředává penId ani příkaz výměny náplně/jehly; ačkoli pending payload penId může obsahovat, tento builder jej nečte.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Nepředává penId ani příkaz výměny náplně/jehly; ačkoli pending payload penId může obsahovat, tento builder jej nečte.

**Volající a návaznosti:** GoRouter při sestavení shody /insulin-pens ve větvi 3. MenuPage:87; MainScaffold:175 z pending tap pera.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-639c792936ef7fd3"></a>**Registrace cesty** `UI-639c792936ef7fd3`: `app_router.dart:338–342`, path `/insulin-pens`, name `insulin-pens`, ve větvi 3 (Menu); cíl `InsulinPensPage` (builder `AppRouter.@builder:27` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-338aac6056d6de80"></a>
### `AppRouter.@builder:28`

**ID:** `SYMBOL-338aac6056d6de80` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:347–347`

```dart
(context, state)
```

Otevře vlastní katalog prostředků léčby hypoglykémie.

**Stálá role callbacku:** `navigation.router.page.rescue-items`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /rescue-items, name rescue-items, ve větvi 3.

**Výstup:** const RescueItemsPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Router neprovádí léčbu, nezadává sacharidy a nevybírá aktivní hypo událost.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Router neprovádí léčbu, nezadává sacharidy a nevybírá aktivní hypo událost.

**Volající a návaznosti:** GoRouter při sestavení shody /rescue-items ve větvi 3. MenuPage:102 context.push(/rescue-items).

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-1a2fcb1847383772"></a>**Registrace cesty** `UI-1a2fcb1847383772`: `app_router.dart:344–348`, path `/rescue-items`, name `rescue-items`, ve větvi 3 (Menu); cíl `RescueItemsPage` (builder `AppRouter.@builder:28` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-01b614af2882b792"></a>
### `AppRouter.@builder:29`

**ID:** `SYMBOL-01b614af2882b792` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:352–352`

```dart
(context, state)
```

Otevře nastavení oznámení.

**Stálá role callbacku:** `navigation.router.page.notifications`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /notifications, name notifications, ve větvi 3.

**Výstup:** const NotificationsPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Jde o nastavení, nikoli archiv /notification-history; žádný přepínač se změnou builderu neukládá.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Jde o nastavení, nikoli archiv /notification-history; žádný přepínač se změnou builderu neukládá.

**Volající a návaznosti:** GoRouter při sestavení shody /notifications ve větvi 3. MenuPage:131 context.push(/notifications).

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-994462796e87f49b"></a>**Registrace cesty** `UI-994462796e87f49b`: `app_router.dart:349–353`, path `/notifications`, name `notifications`, ve větvi 3 (Menu); cíl `NotificationsPage` (builder `AppRouter.@builder:29` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-48aad655dc27554a"></a>
### `AppRouter.@builder:30`

**ID:** `SYMBOL-48aad655dc27554a` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:358–358`

```dart
(context, state)
```

Otevře místní archiv oznámení v Menu.

**Stálá role callbacku:** `navigation.router.page.notification-history`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /notification-history, name notification-history, ve větvi 3.

**Výstup:** const NotificationHistoryPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Konkrétní entry se nepředává; stránka načítá archiv sama a toto není potvrzení doručení/read ACK.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Konkrétní entry se nepředává; stránka načítá archiv sama a toto není potvrzení doručení/read ACK.

**Volající a návaznosti:** GoRouter při sestavení shody /notification-history ve větvi 3. MenuPage:139; NotificationDetailDialog:193 router.push(/notification-history).

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-3a10f2df93ba3a95"></a>**Registrace cesty** `UI-3a10f2df93ba3a95`: `app_router.dart:355–359`, path `/notification-history`, name `notification-history`, ve větvi 3 (Menu); cíl `NotificationHistoryPage` (builder `AppRouter.@builder:30` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-14ab410671a6502f"></a>
### `AppRouter.@builder:31`

**ID:** `SYMBOL-14ab410671a6502f` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:363–364`

```dart
(context, state)
```

Otevře placeholder s titulkem Stres.

**Stálá role callbacku:** `navigation.router.page.body-stats-stress`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /body-stats/stress, name body-stats-stress, ve větvi 3.

**Výstup:** const BodyStatsPlaceholderPage(title: 'Stres') jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Lomítka v path nevytvářejí další StatefulShellBranch; cílová stránka má comingSoon obsah, nikoli hotový analytický graf.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Lomítka v path nevytvářejí další StatefulShellBranch; cílová stránka má comingSoon obsah, nikoli hotový analytický graf.

**Volající a návaznosti:** GoRouter při sestavení shody /body-stats/stress ve větvi 3. GoRoute v branch3.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-627a6d8b1bcba7b9"></a>**Registrace cesty** `UI-627a6d8b1bcba7b9`: `app_router.dart:360–365`, path `/body-stats/stress`, name `body-stats-stress`, ve větvi 3 (Menu); cíl `BodyStatsPlaceholderPage(title: 'Stres')` (builder `AppRouter.@builder:31` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-54a328a552aa39ef"></a>
### `AppRouter.@builder:32`

**ID:** `SYMBOL-54a328a552aa39ef` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:369–370`

```dart
(context, state)
```

Otevře placeholder s titulkem Kroky.

**Stálá role callbacku:** `navigation.router.page.body-stats-steps`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /body-stats/steps, name body-stats-steps, ve větvi 3.

**Výstup:** const BodyStatsPlaceholderPage(title: 'Kroky') jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Tato konkrétní route není hotová agregace kroků; title je v routeru pevně český.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Tato konkrétní route není hotová agregace kroků; title je v routeru pevně český.

**Volající a návaznosti:** GoRouter při sestavení shody /body-stats/steps ve větvi 3. GoRoute v branch3.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-2f825b7d046338ad"></a>**Registrace cesty** `UI-2f825b7d046338ad`: `app_router.dart:366–371`, path `/body-stats/steps`, name `body-stats-steps`, ve větvi 3 (Menu); cíl `BodyStatsPlaceholderPage(title: 'Kroky')` (builder `AppRouter.@builder:32` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-aeb14da53895e51b"></a>
### `AppRouter.@builder:33`

**ID:** `SYMBOL-aeb14da53895e51b` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:375–376`

```dart
(context, state)
```

Otevře placeholder s titulkem Spánek.

**Stálá role callbacku:** `navigation.router.page.body-stats-sleep`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /body-stats/sleep, name body-stats-sleep, ve větvi 3.

**Výstup:** const BodyStatsPlaceholderPage(title: 'Spánek') jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Tato konkrétní route nevybírá noční interval nebo zdroj spánku; cílem je comingSoon stránka.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Tato konkrétní route nevybírá noční interval nebo zdroj spánku; cílem je comingSoon stránka.

**Volající a návaznosti:** GoRouter při sestavení shody /body-stats/sleep ve větvi 3. GoRoute v branch3.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-3dc4a92e3e0dd7c6"></a>**Registrace cesty** `UI-3dc4a92e3e0dd7c6`: `app_router.dart:372–377`, path `/body-stats/sleep`, name `body-stats-sleep`, ve větvi 3 (Menu); cíl `BodyStatsPlaceholderPage(title: 'Spánek')` (builder `AppRouter.@builder:33` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-6dfaf0aff0d6187d"></a>
### `AppRouter.@builder:34`

**ID:** `SYMBOL-6dfaf0aff0d6187d` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:381–381`

```dart
(context, state)
```

Otevře rozcestník zdravotních dat a propojených zdrojů.

**Stálá role callbacku:** `navigation.router.page.health-hub`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /health-hub, name health-hub, ve větvi 3.

**Výstup:** const HealthHubPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Není automatické udělení Health Connect oprávnění nebo synchronizační příkaz.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Není automatické udělení Health Connect oprávnění nebo synchronizační příkaz.

**Volající a návaznosti:** GoRouter při sestavení shody /health-hub ve větvi 3. MenuPage:114 context.push(/health-hub).

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-bfe117a844f741cc"></a>**Registrace cesty** `UI-bfe117a844f741cc`: `app_router.dart:378–382`, path `/health-hub`, name `health-hub`, ve větvi 3 (Menu); cíl `HealthHubPage` (builder `AppRouter.@builder:34` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-afb9821fb8ca976f"></a>
### `AppRouter.@builder:35`

**ID:** `SYMBOL-afb9821fb8ca976f` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:390–390`

```dart
(context, state)
```

Otevře samostatné UI priorit zdrojů metrik.

**Stálá role callbacku:** `navigation.router.page.wearable-source-priority`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /wearable-source-priority, name wearable-source-priority, ve větvi 3.

**Výstup:** const WearableSourcePriorityPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Builder sám nerozhoduje pořadí zdrojů ani neukládá prioritu.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Builder sám nerozhoduje pořadí zdrojů ani neukládá prioritu.

**Volající a návaznosti:** GoRouter při sestavení shody /wearable-source-priority ve větvi 3. GoRoute v branch3; dřívější rozbalovací dlaždice je jen historický kontext komentáře.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-79c52be14c28e6f2"></a>**Registrace cesty** `UI-79c52be14c28e6f2`: `app_router.dart:387–391`, path `/wearable-source-priority`, name `wearable-source-priority`, ve větvi 3 (Menu); cíl `WearableSourcePriorityPage` (builder `AppRouter.@builder:35` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-40be5ce4a772e3c1"></a>
### `AppRouter.@builder:36`

**ID:** `SYMBOL-40be5ce4a772e3c1` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:395–395`

```dart
(context, state)
```

Otevře nastavovací stránku propojení Garmin.

**Stálá role callbacku:** `navigation.router.page.garmin-setup`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /garmin-setup, name garmin-setup, ve větvi 3.

**Výstup:** const GarminSetupPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Bez callbacku tokenu nebo serverového párovacího příkazu v routeru.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Bez callbacku tokenu nebo serverového párovacího příkazu v routeru.

**Volající a návaznosti:** GoRouter při sestavení shody /garmin-setup ve větvi 3. GoRoute v branch3.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-6875c147a3b8c9f4"></a>**Registrace cesty** `UI-6875c147a3b8c9f4`: `app_router.dart:392–396`, path `/garmin-setup`, name `garmin-setup`, ve větvi 3 (Menu); cíl `GarminSetupPage` (builder `AppRouter.@builder:36` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-63639840877041ed"></a>
### `AppRouter.@builder:37`

**ID:** `SYMBOL-63639840877041ed` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:400–400`

```dart
(context, state)
```

Otevře samostatný přehled dat Garmin.

**Stálá role callbacku:** `navigation.router.page.garmin-dashboard`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /garmin-dashboard, name garmin-dashboard, ve větvi 3.

**Výstup:** const GarminDashboardPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Router nečte vzorky, neurčuje den ani spouštění stahování.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Router nečte vzorky, neurčuje den ani spouštění stahování.

**Volající a návaznosti:** GoRouter při sestavení shody /garmin-dashboard ve větvi 3. GoRoute v branch3.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-094a7db7b6b8bcb2"></a>**Registrace cesty** `UI-094a7db7b6b8bcb2`: `app_router.dart:397–401`, path `/garmin-dashboard`, name `garmin-dashboard`, ve větvi 3 (Menu); cíl `GarminDashboardPage` (builder `AppRouter.@builder:37` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-e7dc8a02b92a6544"></a>
### `AppRouter.@builder:38`

**ID:** `SYMBOL-e7dc8a02b92a6544` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:405–405`

```dart
(context, state)
```

Otevře nastavení Connect IQ zachované vedle novějšího párování.

**Stálá role callbacku:** `navigation.router.page.garmin-ciq`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /garmin-ciq, name garmin-ciq, ve větvi 3.

**Výstup:** const GarminCIQSettingsPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Nejde o předání párovacího kódu ze state; konkrétní kompatibilitu zařízení tento builder neověřuje.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Nejde o předání párovacího kódu ze state; konkrétní kompatibilitu zařízení tento builder neověřuje.

**Volající a návaznosti:** GoRouter při sestavení shody /garmin-ciq ve větvi 3. GoRoute v branch3; komentář uchovává kompatibilní vstup pro starší widget.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="symbol-6fdc840f2abef818"></a>
### `AppRouter.@builder:39`

**ID:** `SYMBOL-6fdc840f2abef818` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:415–415`

```dart
(context, state)
```

Otevře stránku pro párovací kód z hodinek.

**Stálá role callbacku:** `navigation.router.page.garmin-pair`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /garmin-pair, name garmin-pair, ve větvi 3.

**Výstup:** const GarminPairPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Kód se v routeru nevytváří ani nepředává jako query; samotný builder není provedené spárování.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Kód se v routeru nevytváří ani nepředává jako query; samotný builder není provedené spárování.

**Volající a návaznosti:** GoRouter při sestavení shody /garmin-pair ve větvi 3. GoRoute v branch3; historický komentář popisuje změnu směru opisování kódu.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="symbol-cda1be02dc520c99"></a>
### `AppRouter.@builder:40`

**ID:** `SYMBOL-cda1be02dc520c99` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:420–420`

```dart
(context, state)
```

Otevře samostatné UI exportu/reportu.

**Stálá role callbacku:** `navigation.router.page.export`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /export, name export, ve větvi 3.

**Výstup:** const ExportPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Router sám nevygeneruje dokument, neodešle data a nevytvoří share token.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Router sám nevygeneruje dokument, neodešle data a nevytvoří share token.

**Volající a návaznosti:** GoRouter při sestavení shody /export ve větvi 3. MenuPage:145 context.push(/export).

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-f3dac4c1cf787779"></a>**Registrace cesty** `UI-f3dac4c1cf787779`: `app_router.dart:417–421`, path `/export`, name `export`, ve větvi 3 (Menu); cíl `ExportPage` (builder `AppRouter.@builder:40` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-48765934b0e2e128"></a>
### `AppRouter.@builder:41`

**ID:** `SYMBOL-48765934b0e2e128` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:425–425`

```dart
(context, state)
```

Otevře klinický profil odlišený od identity účtu.

**Stálá role callbacku:** `navigation.router.page.profile`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /profile, name profile, ve větvi 3.

**Výstup:** const ProfilePage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Nepřebírá userId z URL; není to /account a builder neukládá klinické parametry.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Nepřebírá userId z URL; není to /account a builder neukládá klinické parametry.

**Volající a návaznosti:** GoRouter při sestavení shody /profile ve větvi 3. MenuPage:75 první klinická položka.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-15c6fdfab4568958"></a>**Registrace cesty** `UI-15c6fdfab4568958`: `app_router.dart:422–426`, path `/profile`, name `profile`, ve větvi 3 (Menu); cíl `ProfilePage` (builder `AppRouter.@builder:41` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-0d57d61fc9fa69ef"></a>
### `AppRouter.@builder:42`

**ID:** `SYMBOL-0d57d61fc9fa69ef` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:433–433`

```dart
(context, state)
```

Otevře identitu účtu jako samostatnou stránku.

**Stálá role callbacku:** `navigation.router.page.account`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /account, name account, ve větvi 3.

**Výstup:** const AccountPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Router nepřepíná účet a nemění profil; odděluje cílový widget od /profile.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Router nepřepíná účet a nemění profil; odděluje cílový widget od /profile.

**Volající a návaznosti:** GoRouter při sestavení shody /account ve větvi 3. MenuPage:274 klepnutí na účet/jméno.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-169b61f62d4764fe"></a>**Registrace cesty** `UI-169b61f62d4764fe`: `app_router.dart:430–434`, path `/account`, name `account`, ve větvi 3 (Menu); cíl `AccountPage` (builder `AppRouter.@builder:42` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-ddaf9fd376c6cde7"></a>
### `AppRouter.@builder:43`

**ID:** `SYMBOL-ddaf9fd376c6cde7` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:444–444`

```dart
(context, state)
```

Otevře evidenci zásob.

**Stálá role callbacku:** `navigation.router.page.supplies`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /supplies, name supplies, ve větvi 3.

**Výstup:** const SuppliesPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Žádná zásobní položka, počet kusů nebo consume operace se v callbacku nepředává.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Žádná zásobní položka, počet kusů nebo consume operace se v callbacku nepředává.

**Volající a návaznosti:** GoRouter při sestavení shody /supplies ve větvi 3. MenuPage:93 context.push(/supplies).

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-62f4515990ec11b3"></a>**Registrace cesty** `UI-62f4515990ec11b3`: `app_router.dart:441–445`, path `/supplies`, name `supplies`, ve větvi 3 (Menu); cíl `SuppliesPage` (builder `AppRouter.@builder:43` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-afe8f2eb09ebab33"></a>
### `AppRouter.@builder:44`

**ID:** `SYMBOL-afe8f2eb09ebab33` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:449–449`

```dart
(context, state)
```

Otevře laboratorní kartu pacienta.

**Stálá role callbacku:** `navigation.router.page.labs`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /labs, name labs, ve větvi 3.

**Výstup:** const LabsPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Builder nemá lab ID, klinické meze ani zapisovací operaci.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Builder nemá lab ID, klinické meze ani zapisovací operaci.

**Volající a návaznosti:** GoRouter při sestavení shody /labs ve větvi 3. MenuPage:108 context.push(/labs).

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-547250b2f4ff91f5"></a>**Registrace cesty** `UI-547250b2f4ff91f5`: `app_router.dart:446–450`, path `/labs`, name `labs`, ve větvi 3 (Menu); cíl `LabsPage` (builder `AppRouter.@builder:44` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-378ec385e6b72bc5"></a>
### `AppRouter.@builder:45`

**ID:** `SYMBOL-378ec385e6b72bc5` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:454–454`

```dart
(context, state)
```

Otevře UI souhlasů.

**Stálá role callbacku:** `navigation.router.page.consents`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /consents, name consents, ve větvi 3.

**Výstup:** const ConsentsPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Otevření stránky není udělení nebo odvolání souhlasu; router nevyhodnocuje jednotlivé consent scopes.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Otevření stránky není udělení nebo odvolání souhlasu; router nevyhodnocuje jednotlivé consent scopes.

**Volající a návaznosti:** GoRouter při sestavení shody /consents ve větvi 3. GoRoute /consents v branch3.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-27a001cc79ae6a91"></a>**Registrace cesty** `UI-27a001cc79ae6a91`: `app_router.dart:451–455`, path `/consents`, name `consents`, ve větvi 3 (Menu); cíl `ConsentsPage` (builder `AppRouter.@builder:45` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-aa9b4d05c8ae0b11"></a>
### `AppRouter.@builder:46`

**ID:** `SYMBOL-aa9b4d05c8ae0b11` · **Druh:** callback · **Deklarace:** `mobile/lib/core/router/app_router.dart:461–461`

```dart
(context, state)
```

Otevře formuláře práv k vlastním datům.

**Stálá role callbacku:** `navigation.router.page.my-data`

**Vstupy:** BuildContext context a GoRouterState state; vlastní tělo ani jeden nepoužije. Vazba path /my-data, name my-data, ve větvi 3.

**Výstup:** const MyDataPage() jako Widget pro tuto route.

**Postup:** Vrátí přesně cílovou const konstrukci; nečte query, pathParameters ani extra. Pouhé sestavení widgetu není export, deaktivace nebo smazání účtu a nemění data.

**Vedlejší účinky:** Vytvoří konfiguraci widgetu; jeho vlastní mount/build/lifecycle mohou později spustit práci cílové stránky, což není vykonání tohoto dokumentačního bloku.

**Chyby a meze:** Bez vlastního catch nebo lokálního ověření auth/úplnosti dat. Pouhé sestavení widgetu není export, deaktivace nebo smazání účtu a nemění data.

**Volající a návaznosti:** GoRouter při sestavení shody /my-data ve větvi 3. GoRoute v branch3; Nastavení má vlastní vstup soukromí.

**Čas a souběh:** Synchronní builder bez await, časového filtru nebo vlastní cache. Historii navigátoru řídí shell/knihovna; nová const konstrukce sama není nová serverová operace.

<a id="ui-f70a7a8a108939ab"></a>**Registrace cesty** `UI-f70a7a8a108939ab`: `app_router.dart:458–462`, path `/my-data`, name `my-data`, ve větvi 3 (Menu); cíl `MyDataPage` (builder `AppRouter.@builder:46` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

<a id="symbol-d865980eb153b94b"></a>
### `AppRouter.@builder:47`

**ID:** `SYMBOL-d865980eb153b94b` · **Zdroj:** `mobile/lib/core/router/app_router.dart:469–469`

```dart
(context, state)
```

**Stálá role callbacku:** `donation.mobile.app-router.sestavi-hlavni-stranku-darovani`

**Účel:** Sestaví hlavní stránku darování.

**Vstupy:** GoRouter context,state; obojí vlastní tělo ignoruje.

**Výstup:** Const DarovaniPage.

**Postup:** Přímá konstrukce pro path /donation a name donation v Menu větvi.

**Vedlejší účinky:** Builder sám nic nezapíná; stránka následně zahajuje status načtení.

**Chyby a meze:** Není ověření OS deep linku nebo runtime dostupnosti serveru.

**Volající a návaznosti:** GoRouter route /donation z Nastavení a Souhlasů.

**Čas a souběh:** Sdílí globální auth/wizard redirect a navigator Menu větve.

**Platnost ověření:** Aktuální F9 delta posouzena zdrojově 25. října 2026. Dřívější izolované runtime důkazy zůstávají v historii u původního SHA; žádný se zde neopakoval.


<a id="symbol-b2f306370eca5e53"></a>
### `AppRouter.@builder:48`

**ID:** `SYMBOL-b2f306370eca5e53` · **Zdroj:** `mobile/lib/core/router/app_router.dart:474–474`

```dart
(context, state)
```

**Stálá role callbacku:** `donation.mobile.app-router.sestavi-sedmikrokovy-pruvodce-darovanim`

**Účel:** Sestaví sedmikrokový průvodce darováním.

**Vstupy:** GoRouter context,state; vlastní tělo je ignoruje.

**Výstup:** Const DarovaniPruvodcePage.

**Postup:** Přímá konstrukce pro DarovaniPage.cestaPruvodce /donation/pruvodce.

**Vedlejší účinky:** Samotný builder neuděluje souhlas; initState stránky načte status.

**Chyby a meze:** Není souhlasový bypass; průvodce má vlastní brány.

**Volající a návaznosti:** GoRouter donation-pruvodce z _Obsah._otevritPruvodce.

**Čas a souběh:** Zpět po zapnutí obsluhuje PopScope průvodce.

**Platnost ověření:** Aktuální F9 delta posouzena zdrojově 25. října 2026. Dřívější izolované runtime důkazy zůstávají v historii u původního SHA; žádný se zde neopakoval.

<a id="symbol-43829e02374f6601"></a>
### `AppRouter.@builder:49`

**ID:** `SYMBOL-43829e02374f6601` · **Umístění:** `mobile/lib/core/router/app_router.dart:439`

```dart
(context, state)
```

Stabilní nová callback identita bez přečíslování existujících 1–48. Vrací `const PozvankyDomacnostiPage()` pro `/household-invites`. Route je v autentizované větvi, ale builder lokálně nekontroluje `is_admin`; serverový endpoint je konečná role gate.

<a id="ui-household-invites-route"></a>**Registrace cesty** `UI-HOUSEHOLD-INVITES-ROUTE`: `app_router.dart:436–440`, path `kPozvankyDomacnostiRoute` (= `/household-invites`), name `household-invites`, ve větvi 3 (Menu); cíl `PozvankyDomacnostiPage` (builder `AppRouter.@builder:49` výše). Ochrana: jen globální `AppRouter.@redirect:1` (nepřihlášený na `/login`, přihlášený bez dokončeného průvodce na `/wizard`).

