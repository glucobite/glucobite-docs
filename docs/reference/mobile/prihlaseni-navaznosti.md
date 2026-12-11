# Vazby přihlášení, upozornění a přepnutí účtu

**F9 přezkum 25. října 2026:** aktuální rozsahy/aliasy a tematické změny jsou zdrojově aktualizované. Dřívější uvedené runtime výsledky zůstávají historické u svých původních snímků; nebyly zopakovány ani rozšířeny na současnou F9 větev. [Mobilní darování](../../technika/darovani-dat-mobil.md).

[Reference](../README.md) · [Technický průchod](../../technika/platnost-prihlaseni-mobil.md) · [Návod](../../uzivatel/prihlaseni-platnost.md)

Vlastník: mobil / přihlášení. Platnost: [evidence vydání](../../zmeny/vydani.md). Přezkum17.10.2026 zahrnuje97 kontrol vybraných původních UI/routových metod a31 kontrol řetězce přihlášení/úklidu. Jsou to izolované RAM nosiče; build/render Flutteru, skutečné služby, navigace a úložiště nejsou tímto ověřené.


**Platnost dotčených služeb:** 23. října porovnáno všech 17 definic NotificationService a devět dříve popsaných metod pozadí. Současné texty používají společný katalog. Z BackgroundCgmService se tím nepřebírá celá síťová smyčka ani start služby; nové prahové metody mají samostatnou referenci. [Rozsah 66 kontrol](../../vyvoj/overeni-dokumentace.md#overeni-alarmy-texty-opakovani-20261023).


**Současná platnost dotčených částí:** MainScaffold, FabAkceSheet a oba U8/U10 testové zdroje porovnány podle celých AST23. října. Devět inline obsluh se přesunulo do společné factory a čtyř obsluh rámce; jejich historické odkazy níže vedou na současný význam. Starší širší sady se neopakovaly. [29 nových kontrol a přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fab-definice-20261023). Další moduly případně uvedené na této stránce tím nejsou nově převzaté.

## Modul `mobile/lib/data/repositories/auth_repository_impl.dart`

<a id="symbol-ad546b398f68c51d"></a>
### `AuthRepositoryImpl`

**ID:** `SYMBOL-ad546b398f68c51d` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 79–795. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `class AuthRepositoryImpl implements AuthRepository`

**Účel:** Spojuje serverovou relaci, místní auth úložiště, identitu dat a návaznosti monitorování. Současná pojistka rozlišuje účet kombinací serveru a ID a může přechod odmítnout před uložením nového access tokenu.

**Vstupy a předpoklady:** AuthApi, AuthStorage a PersistCookieJar; volitelný notifier, AccountScope, AppDatabase a UserSettingsService. Vybrané chybějící závislosti dohledává přes GetIt. Server bere ze ServerConfig. Statický příznak dočasné obnovy je společný instancím, není samostatnou relací.

**Výstup:** Implementuje login, auto-login, běžné/vynucené odhlášení, výmaz místních dat a čtení nenull tokenu. Úspěšný návrat není potvrzení všech úložišť, nových CGM dat, dokončené UI synchronizace nebo doručeného upozornění.

**Postup a pravidla:** Ruční login zvýší generaci, získá token, ověří neodeslaná data, pak ukládá access, smiřuje identitu server+ID, zrcadlí refresh a signalizuje router. Auto-login má sedmidenní místní bránu, dva refresh pokusy, vybrané generační kontroly a stejný předuložovací guard. Cleanup metody mají odlišné dobrovolné/vynucené/výmazové dopady.

**Vedlejší účinky:** Sítě a cookies přes API/jar, zápisy tokenů a identity, případný převod Syai do DB a postupný úklid starého účtu. Části jsou tolerantní, jiné propouštějí chybu. Tato karta vlastní současný přehled třídy; nezměněné pomocné metody mají své původní individuální karty.

**Chyby a meze:** Nečitelný sub nebo nedostupný lokální kontext může kontrolu změny přeskočit. Selhání počítání v dostupném kontextu naopak blokuje zástupnou čekající operací. Neexistuje jedna společná transakce všech úložišť a vzdálených účinků; source komentář o čistém guardu neplatí pro převod Syai.

**Skuteční volající:** Registrována v injection.dart jako AuthRepository. Formulář a biometrická cesta používají login; start/opakování tryAutoLogin; router čte isAuthenticated. Přijaté UI, R-1 a MD-3 mají samostatnou evidenci, tato dávka je znovu nevykonává.

**Čas a souběh:** Generace se mění při ručním loginu a cleanup, ale hlídá jen konkrétní kontrolní body auto-loginu. Po každém await se nekontroluje, ruční login nemá vlastní porovnání výsledku generace. Souběžné přímé požadavky nejsou touto třídou serializované.

<a id="symbol-6f20adf4559e0e04"></a>
### `AuthRepositoryImpl.login`

**ID:** `SYMBOL-6f20adf4559e0e04` · **Umístění:** `mobile/lib/data/repositories/auth_repository_impl.dart`, řádky 218–286. Statické čtení 29. 10. 2026; tato současná jednotka nebyla spuštěna.

Signatura: `Future<void> login({required String email, required String password}) async`

**Účel:** Provede ruční serverové přihlášení a připraví místní relaci, pokud předuložovací pojistka dovolí přechod vlastníka dat.

**Vstupy a předpoklady:** Povinné String email a password předá AuthApi beze zdejšího trimu nebo vlastní validace. Token z API drží nejprve jen jako lokální proměnnou; známý server+ID a neodeslané položky ověřuje přes guard.

**Výstup:** Future\<void>. Při blokujícím výsledku vyhodí NeodeslaneZaznamyException. Úspěšný návrat zahrnuje pokus o návaznosti, ne nový synchronizační pull z UI nebo ověřený systémový monitoring.

**Postup a pravidla:** Bump generace před HTTP. Po API login await guard. Je-li odmítnutí, zkusí deleteAll cookie jar, znovu bumpne generaci a throw. Jinak saveAccessToken→reconcile→mirror→notifier true. Potom ve čtyřech oddělených try vyreseno, zhasnutí chybějícího tokenu, reenableIfWasEnabled, enableByDefaultIfUndecided.

**Vedlejší účinky:** Serverová odpověď a datum/cookies mohou vzniknout ještě před guardem. Odmítnutá větev neuloží nový access token touto metodou a nenaváže ostatní kroky; může ale smazat celý cookie jar a guard mohl zapsat převedené Syai. Povolený přechod může postupně vyčistit starý účet.

**Chyby a meze:** Chyba mazání jar při odmítnutí se skryje a typed exception se přesto vyhodí. Chyby API, guardu, access storage či reconcile před tolerantními návaznostmi mohou propagovat po dílčích účincích. Není rollback tokenu/datum/identity ani záruka, že při odmítnutí nikde nic nezměnilo.

**Skuteční volající:** LoginPage._submit i biometrická cesta. Obě mají samostatný catch NeodeslaneZaznamyException a nenavážou svůj úspěšný sync tok, pokud login vyhodí. Přijaté MD-3 logování a UI error formatter se zde neupravují.

**Čas a souběh:** Ruční login zvýší generaci, ale svou odpověď před použitím s generací znovu neporovná. Dva přímo souběžné loginy nejsou zamčené. Předuložovací count, uložení tokenu, stop pollerů a wipe nejsou atomická transakce.

## Úklid účtu

<a id="symbol-327889e982dbf565"></a>

[Úplná současná reference AccountSwitchCleanup](uklid-uctu.md#symbol-327889e982dbf565) zahrnuje všechny metody a seznamy osobního nastavení.

## Modul `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-6771f920316a0e69"></a>
### `BackgroundCgmService._clearBackendTokenUnavailable`

**ID:** `SYMBOL-6771f920316a0e69` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2175`

```dart
static Future<void> _clearBackendTokenUnavailable(
    SharedPreferences prefs,
  )
```

Odstraní uloženou dvojici čas/chybový kód nedostupného backend tokenu.

**Vstupy, výsledek, účinky a meze:** Předané prefs. Chybí-li bgBackendTokenUnavailableAt, return a osiřelý fault code nechá být. Jinak remove času a kódu v jednom try; první chyba může přeskočit druhé remove. Bez notifieru nebo kontroly serveru; volá login i skutečný sběrný cyklus.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-feab942d772a7c6f"></a>
### `BackgroundCgmService.priPrihlaseniZhasniChybejiciToken`

**ID:** `SYMBOL-feab942d772a7c6f` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2885`

```dart
static Future<void> priPrihlaseniZhasniChybejiciToken()
```

Po loginu odstraní diagnostický příznak chybějícího tokenu bez čekání na další cyklus.

**Vstupy, výsledek, účinky a meze:** GetInstance, await _clearBackendTokenUnavailable; všechny chyby pohltí. Nespouští síť ani sběr dat, jeho úspěch není potvrzení použitelnosti tokenu. Volá AuthRepositoryImpl.login před pokusem o obnovu monitoringu.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

## Modul `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart`

<a id="symbol-65a6b6bc21b91e17"></a>
### `cgmVarovaniCil`

**ID:** `SYMBOL-65a6b6bc21b91e17` · **Umístění:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:51`

```dart
String cgmVarovaniCil(String zprava)
```

Rozliší hlášku o serverovém přihlášení od ostatních CGM varování.

**Vstupy, výsledek, účinky a meze:** Přesná shoda s jedním ze dvou českých konstantních textů →/relogin; cokoli jiného →/sensor. Nejde o typový kód chyby; přidaná mezera už změní výsledek. Čistá funkce, používá _CgmSourceWarningBanner._otevrit.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

## Modul `mobile/lib/presentation/pages/dashboard/dashboard_page.dart`

<a id="symbol-6a95c4abe2743079"></a>
### `_CgmSourceWarningBanner`

**ID:** `SYMBOL-6a95c4abe2743079`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1690`.

Nabízí řešení problému živého CGM zdroje nebo přihlášení.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-6a95c4abe2743079).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-2553a575c7fdab79"></a>
### `_CgmSourceWarningBanner.new`

**ID:** `SYMBOL-2553a575c7fdab79`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1692`.

Přijme hotový text varování zdroje.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-2553a575c7fdab79).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-9653a37a43fcafce"></a>
### `_CgmSourceWarningBanner._otevrit`

**ID:** `SYMBOL-9653a37a43fcafce`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1694`.

Otevře příslušnou opravu připojení a po návratu ověří stav.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-9653a37a43fcafce).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-5d747af3d3ae761c"></a>
### `_CgmSourceWarningBanner.build`

**ID:** `SYMBOL-5d747af3d3ae761c`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1701`.

Vykreslí barvu a text problémové CGM cesty.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-5d747af3d3ae761c).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
<a id="symbol-e2253ccd4b7282ca"></a>
### `_CgmSourceWarningBanner.build.@onTap:1`

**ID:** `SYMBOL-e2253ccd4b7282ca`. **Aktuální zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:1712`.

Spustí cílené otevření opravy CGM po klepnutí.

Úplný aktuální prototyp, vstupy, výstup, postup, chyby a souběh: [samostatná reference Přehledu](prehled-cgm-a-graf.md#symbol-e2253ccd4b7282ca).

Starší doklady zůstávají připnuté k původnímu zdrojovému otisku v interní evidenci. Tento navazující popis má vlastní statickou kontrolu a nepředstavuje nový běh aplikace.

[Kontext obnovy a karet](../../technika/prehled-karty-a-obnova.md).
## Modul `mobile/lib/core/router/app_router.dart`

<a id="symbol-67b138bee7435b20"></a>
### `AppRouter.@redirect:1`

**ID:** `SYMBOL-67b138bee7435b20` · **Umístění:** `mobile/lib/core/router/app_router.dart:93–139`

```dart
(context, state)
```

Udržuje přístupové a průvodcové přesměrování a povoluje přímý relogin.

**Vstupy, výsledek, účinky a meze:** Nejdřív ErrorTelemetry.setCurrentScreen; potom jednou vyzvedne počáteční cestu odkazu pozvánky (`vyzvednoutPocatecniCestu`, studený start z `glucobite://register?…`) a je-li, vrátí ji; teprve pak await AuthRepository.isAuthenticated. Potom reset-password/register/relogin →null bez kontroly wizardu. Nepřihlášený mimo login →/login. Přihlášený na login →dashboard nebo wizard podle isWizardCompleted; přihlášený na jiné chráněné stránce bez wizardDone →wizard. Jinak null. Chyba prvního auth čtení se propustí i pro relogin. Původní callback vykonán v nosiči, nikoli celý GoRouter.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-40fcd02b09077396"></a>
### `AppRouter.@builder:2`

**ID:** `SYMBOL-40fcd02b09077396` · **Umístění:** `mobile/lib/core/router/app_router.dart:154–154`

```dart
(context, state)
```

Vytvoří přihlašovací stránku určenou pro vědomé opětovné přihlášení.

**Vstupy, výsledek, účinky a meze:** Callback aktuální route /relogin, name relogin; vrací const LoginPage(znovuPrihlaseni:true). Context/state přímo nepoužívá. Číselná callback identita platí pro tento inventární snímek; význam je svázán s konkrétní route.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

## Modul `mobile/lib/core/services/notification_center.dart`

<a id="symbol-cd64037dd2b3b21c"></a>
### `NotificationCenter.tapTargetFor`

**ID:** `SYMBOL-cd64037dd2b3b21c` · **Umístění:** `mobile/lib/core/services/notification_center.dart:329`

```dart
static NotifTapTarget? tapTargetFor(String? payload, {String? doseAfter})
```

Přiřadí payloadu cíl klepnutí, včetně nového přihlášení.

**Vstupy, výsledek, účinky a meze:** Přes _field načte kind. insulin_dose→NFC při doseAfter=nfc, jinak zápis; insulin_low→náplň; insulin_needle→jehla; pizza_effect→zápis; prihlaseni→přihlášení; jinak null. Žádné automatické zadání dávky nebo otevírání UI. MainScaffold výsledek zpracuje.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-b1765b60b490170d"></a>
### `NotificationCenter._field`

**ID:** `SYMBOL-b1765b60b490170d` · **Umístění:** `mobile/lib/core/services/notification_center.dart:375`

```dart
static String? _field(String? raw, String key)
```

Bezpečně přečte textové pole JSON payloadu oznámení.

**Vstupy, výsledek, účinky a meze:** String? raw a String key →String?. Null/prázdný/nevalidní JSON, neobjekt nebo neřetězcová hodnota →null. Catch výjimky parseru; bez I/O. Používá mimo jiné tapTargetFor.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-97cafa5244d32d65"></a>
### `NotifTapTarget`

**ID:** `SYMBOL-97cafa5244d32d65` · **Umístění:** `mobile/lib/core/services/notification_center.dart:515`

```dart
enum NotifTapTarget
```

Vyjmenuje pět cílových akcí podporovaných payloadem oznámení.

**Vstupy, výsledek, účinky a meze:** zapisDavky, nfcSken, peroNaplin, peroJehla, prihlaseni. Enum samotný neotevírá stránku; NotificationCenter volí hodnotu a MainScaffold ji vykoná nebo odloží podle svého stavu.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

## Modul `mobile/lib/presentation/widgets/main_scaffold.dart`

<a id="symbol-c2f3fa3eebd7c15a"></a>
### `_MainScaffoldState._otevritPrihlaseniZNotifikace`

**ID:** `SYMBOL-c2f3fa3eebd7c15a` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:226`

```dart
Future<void> _otevritPrihlaseniZNotifikace()
```

Otevře přihlášení z oznámení jen pokud nevyřešený příznak stále trvá.

**Vstupy, výsledek, účinky a meze:** GetInstance, reload, cekaNaPrihlaseni a mounted; bez splnění return. Potom unawaited context.push(/relogin). Catch zachytí chyby čtení a synchronního zahájení, nikoli nutně pozdější chybu nečekané navigační Future. Neověřuje relaci u serveru ani nestartuje monitoring.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

[Nové rozlišení nedávných měření](../../technika/cgm-pruh-a-oznameni.md) je pravidlem textu a barvy, nikoliv samostatným důkazem doručení alarmu.


**Přezkum dotčených modulů 22. října:** celý zdrojový rozdíl je doložený. Starší identity a vymezené runtime důkazy zůstávají zachované. [Nové souhrny a přesné meze kontroly](../../vyvoj/overeni-dokumentace.md#overeni-hba1c-iob-souhrny).
