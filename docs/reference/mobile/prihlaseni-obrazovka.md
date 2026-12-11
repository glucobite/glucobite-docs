# Přihlašovací obrazovka včetně opětovného přihlášení

[Reference](../README.md) · [Technický průchod](../../technika/platnost-prihlaseni-mobil.md) · [Návod](../../uzivatel/prihlaseni-platnost.md)

Vlastník: mobil / přihlášení. Platnost: [evidence vydání](../../zmeny/vydani.md). Přezkum 17.10.2026 zahrnuje 97 kontrol vybraných původních UI/routových metod a31 kontrol řetězce přihlášení/úklidu. Jsou to izolované RAM nosiče; build/render Flutteru, skutečné služby, navigace a úložiště nejsou tímto ověřené.

## Modul `mobile/lib/presentation/pages/auth/login_page.dart`

<a id="symbol-d31d2ca8033204d4"></a>
### `textChybyPrihlaseni`

**ID:** `SYMBOL-d31d2ca8033204d4` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 113–134. Aktuální statické čtení 29. 10. 2026; tato jednotka nebyla spuštěna.

Signatura: `String textChybyPrihlaseni(dynamic data, {required String neplatnyEmail, required String obecna})`

**Účel:** Vybere srozumitelnou viditelnou větu pro chybu přihlášení z již dekódovaného těla odpovědi.

**Vstupy a předpoklady:** Libovolné data a dvě povinné String fallback věty neplatnyEmail/obecna. Funkce sama nedekóduje JSON text a nečte HTTP status. Z Map používá jen detail a message; požadované fallback texty nemusí být neprázdné a sama je neupravuje.

**Výstup:** String vybraný prioritou tvaru dat. Vrácený serverový text trimuje; zadané fallback věty vrací beze změny. Výsledek není strukturovaná validace jednotlivých polí, autentizační výsledek ani kód pro log.

**Postup a pravidla:** Není-li data Map, vrátí obecna. Je-li detail List, pomocí any hledá Map položku s loc List obsahujícím email. Při shodě vrátí neplatnyEmail bez ohledu na message. Jiný nebo prázdný seznam použije neprázdné String message po trim, jinak obecna. Mimo seznam má neprázdný String detail přednost, pak obdobné message, nakonec obecna.

**Vedlejší účinky:** Čtení vstupních map/seznamů a vytvoření či výběr řetězce. Žádné IO, log, storage, token nebo změna UI se zde neprovádí.

**Chyby a meze:** Nevypisuje přímo celý validační seznam a z chybějící hodnoty nedělá automaticky doslovné null. Skutečný String null ovšem vrátit může, protože je neprázdný. Není tu catch ani úplný validátor libovolné vlastní Map/List implementace. Neověřuje skutečnou platnost e-mailu a serverový text neomezuje délkou ani nemaskuje jako log formatter.

**Skuteční volající:** _LoginPageState._submit předává e.response?.data a lokalizované registerInvalidEmail/loginFailed po mounted kontrole, potom zobrazí výsledek. Vnitřní any predicate je samostatná druhá zde popsaná jednotka. Již přijatý kodChybyPrihlaseniProLog má odlišný účel a není přepisován.

**Čas a souběh:** Synchronní výběr bez čekání, cache nebo společného stavu. Z pole loc pouze interpretuje hlášení serveru; nejde o nový síťový dotaz nebo změnu generace.

<a id="symbol-7c504c445fb939ea"></a>
### `textChybyPrihlaseni.@any:1`

**ID:** `SYMBOL-7c504c445fb939ea` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 121–125. Aktuální statické čtení 29. 10. 2026; tato jednotka nebyla spuštěna.

Signatura: `(d)`

**Účel:** Určí, zda jedna položka validačního seznamu označuje e-mailové pole.

**Vstupy a předpoklady:** Položka d z detail List. Očekávaný tvar je Map s hodnotou loc, která je List; jiné tvary jsou záměrně nevyhovující.

**Výstup:** Bool pro List.any; true při loc List obsahujícím hodnotu email podle contains.

**Postup a pravidla:** Není-li d Map, vrátí false. Jinak vezme loc a vrátí loc is List && loc.contains(email). Nepožaduje určitou pozici v loc, nekontroluje typ validační chyby ani HTTP status.

**Vedlejší účinky:** Pouze čtení položky a hledání v loc; nic neopravuje a neposílá.

**Chyby a meze:** Loc jako řetězec body.email nestačí, stejně jako jiná velikost písmen Email v běžném řetězcovém prvku. Callback neověřuje formát adresy a nemá vlastní catch. Chybějící nebo jinak typované loc vrací false.

**Skuteční volající:** Jediný produkční caller je any uvnitř textChybyPrihlaseni. Any může skončit po první true; tato shoda způsobí použití callerovy věty neplatnyEmail.

**Čas a souběh:** Synchronní callback bez zachyceného mutovatelného vnějšího stavu. Kvalifikace podle any je ruční mapa skutečné role na řádcích 121–125, nikoli nově spuštěný AST parser.

<a id="symbol-61b16ac23f031859"></a>
### `loginNabidnoutZkusitZnovu`

**ID:** `SYMBOL-61b16ac23f031859` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:29`

```dart
bool loginNabidnoutZkusitZnovu({
  required bool autoLoginOk,
  required bool prihlaseniZustalo,
  required bool vynuceneOdhlaseni,
})
```

Rozhodne, zda nabídnout opakování automatického přihlášení bez zadání hesla.

**Vstupy, výsledek, účinky a meze:** Vrací true právě při neúspěšném autoLoginOk=false, zachovaném místním přihlášení a nepřítomném vynuceném odhlášení. Tři bool vstupy vyhodnotí bez I/O. Zachovaný token není měření funkčnosti monitoringu.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-04c4391faf503ead"></a>
### `LoginEmailPrefill`

**ID:** `SYMBOL-04c4391faf503ead` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:60`

```dart
class LoginEmailPrefill
```

Přenáší jednorázově e-mail z registrace do existující nebo nové přihlašovací obrazovky.

**Vstupy, výsledek, účinky a meze:** Statická nullable schránka v paměti procesu a ValueNotifier\<int> zmena. RegisterPage volá nastav, LoginPage poslouchá zmena a vyzvedne hodnotu. Není to routové extra, trvalá preference, token ani automatické přihlášení.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-24e37459b90fae37"></a>
### `LoginEmailPrefill._`

**ID:** `SYMBOL-24e37459b90fae37` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:76`

```dart
LoginEmailPrefill._()
```

Zamezuje veřejným instancím jednorázové schránky.

**Vstupy, výsledek, účinky a meze:** Soukromý bezparametrový konstruktor nemá vedlejší účinky.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-25ce173c509689bb"></a>
### `LoginEmailPrefill.nastav`

**ID:** `SYMBOL-25ce173c509689bb` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:83`

```dart
static void nastav(String email)
```

Uloží oříznutý e-mail a oznámí změnu přihlašovací stránce.

**Vstupy, výsledek, účinky a meze:** String email po trim převede prázdno na null, jinak uloží text. Zmena se zvýší i při stejné nebo prázdné hodnotě. E-mail formát nevaliduje a žádný síťový požadavek neprovádí.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-c5c86caa99510696"></a>
### `LoginEmailPrefill.vyzvednout`

**ID:** `SYMBOL-c5c86caa99510696` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:90`

```dart
static String? vyzvednout()
```

Vezme čekající e-mail a schránku vyprázdní.

**Vstupy, výsledek, účinky a meze:** Bez parametrů vrací String?; druhé volání bez nového nastavení vrátí null. Samotné vyzvednutí nezvyšuje notifier a neřeší mounted spotřebitele.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-51d07fc3d5b877fd"></a>
### `znovuPrihlaseniCilPoUspechu`

**ID:** `SYMBOL-51d07fc3d5b877fd` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:98`

```dart
String? znovuPrihlaseniCilPoUspechu({required bool lzeZpet})
```

Vybere návrat po úspěšném opětovném přihlášení.

**Vstupy, výsledek, účinky a meze:** Povinné bool lzeZpet → null pro pop, jinak /dashboard. Čistá funkce, žádná skutečná navigace; používá _poPrihlaseni.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-dece77eeafaa67ae"></a>
### `LoginPage`

**ID:** `SYMBOL-dece77eeafaa67ae` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:162`

```dart
class LoginPage
```

Zobrazuje běžné přihlášení nebo formulář opětovného přihlášení z upozornění.

**Vstupy, výsledek, účinky a meze:** StatefulWidget s key a bool znovuPrihlaseni default false. True přeskočí úvodní auto-refresh i automatický biometrický dialog a přidá AppBar s návratem. Stav a asynchronní operace vlastní _LoginPageState. Registrovaná route /relogin předává true.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-39fdebb44b77ec54"></a>
### `LoginPage.new`

**ID:** `SYMBOL-39fdebb44b77ec54` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:163`

```dart
const LoginPage({super.key, this.znovuPrihlaseni = false})
```

Vytvoří přihlašovací stránku s volbou režimu.

**Vstupy, výsledek, účinky a meze:** Const konstruktor, volitelný key a znovuPrihlaseni=false. Neprovádí síť, nevkládá e-mail z route.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-3264225b90cba85c"></a>
### `LoginPage.createState`

**ID:** `SYMBOL-3264225b90cba85c` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:171`

```dart
State<LoginPage> createState()
```

Vytvoří nový stav přihlašovací obrazovky.

**Vstupy, výsledek, účinky a meze:** Bez parametrů vrátí _LoginPageState. Inicializace kontrolérů je místní, automatický pokus začne až initState.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-1a19923add99c84b"></a>
### `_LoginPageState`

**ID:** `SYMBOL-1a19923add99c84b` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:175`

```dart
class _LoginPageState
```

Spravuje formulář, automatické i vědomé přihlášení a návrat uživatele.

**Vstupy, výsledek, účinky a meze:** Vlastní textové kontroléry, formKey, loading, autoLoginAttempted, biometricAvailable, forced timestamp a chyby/retry. Init volí běžnou obnovu nebo přípravu relogin podle widgetu. Nemá obecný zámek všech vstupů; jednotlivé cesty mají odlišné timeouty a catch. Používá DI repository/settings/sync a systémové ověření.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Navíc konstanta _kMamKod (výsledek dialogu „Mám kód“). V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026, a v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-69ac8a5f5938307c"></a>
### `_LoginPageState.initState`

**ID:** `SYMBOL-69ac8a5f5938307c` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:282`

```dart
void initState()
```

Připojí předvyplnění e-mailu a zahájí odpovídající režim vstupu.

**Vstupy, výsledek, účinky a meze:** Super, _predvyplnitEmail a listener. Při znovuPrihlaseni nastaví autoLoginAttempted=true a bez čekání připraví dostupnost biometrie; nevolá tryAutoLogin. Jinak původní automatická cesta. Dispose listener odstraní.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-b0fd9d012d8b8d42"></a>
### `_LoginPageState._pripravitZnovuPrihlaseni`

**ID:** `SYMBOL-b0fd9d012d8b8d42` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:297`

```dart
Future<void> _pripravitZnovuPrihlaseni()
```

Pro vědomé opětovné přihlášení zjistí, zda nabídnout biometrické tlačítko.

**Vstupy, výsledek, účinky a meze:** Flag UserSettingsService.isBiometricAuthEnabled a nenulové uložené credentials. Vyhodnocení short-circuit; chyba logována a výsledek false. Jen u mounted nastaví dostupnost. Nevyvolá repository refresh/login ani systémový biometrický dialog; schopnost zařízení se zjišťuje až při použití tlačítka.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-cde6bd22c6ff89d4"></a>
### `_LoginPageState._pripravitZnovuPrihlaseni.@setState:1`

**ID:** `SYMBOL-cde6bd22c6ff89d4` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:309`

```dart
()
```

Zapíše vypočtenou dostupnost biometrie do živého stavu formuláře.

**Vstupy, výsledek, účinky a meze:** Uzávěr přebírá bool biometrie. Bez vlastního I/O; mounted ověřuje obalová metoda před setState.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-119a2388a5da4b28"></a>
### `_LoginPageState._poPrihlaseni`

**ID:** `SYMBOL-119a2388a5da4b28` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:312`

```dart
Future<void> _poPrihlaseni() async
```

Po úspěšném formuláři nebo biometrickém loginu požádá o správnou navigaci.

**Vstupy, výsledek, účinky a meze:** Bez mounted return. V relogin vyhodnotí context.canPop a čistý helper: null →pop, cesta →go. V běžném režimu goNamed dashboard. Neprovádí kontrolu dokončení synchronizace; nemá vlastní catch navigace. Auto-login má svou původní navigační cestu.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Po kontrole mounted nejdřív zavolá `nabidnoutPrenosKaranteny(context)`: při přihlášení k novému serveru se blokujícím dialogem zeptá, zda záznamy ze starého serveru patří uživateli. Bez karantény nic neukáže. Chybu nabídky jen zapíše do logu a přihlášení nikdy nezastaví. Teprve potom naviguje jako dřív.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-39a6ddea6b092591"></a>
### `_LoginPageState._predvyplnitEmail`

**ID:** `SYMBOL-39a6ddea6b092591` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:337`

```dart
void _predvyplnitEmail()
```

Přenese jednorázově převzatý e-mail do kontroléru.

**Vstupy, výsledek, účinky a meze:** Nejprve vyzvedne a vyprázdní LoginEmailPrefill, teprve potom ověří null/mounted. Při unmount se tedy hodnota spotřebuje bez zápisu. Heslo nijak nepředvyplňuje.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-69d7bfef82996166"></a>
### `loginVysvetlitDocasnouObnovu`

**ID:** `SYMBOL-69d7bfef82996166` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 49–58. Statické čtení 29. 10. 2026; současná jednotka nebyla spuštěna.

Signatura: `bool loginVysvetlitDocasnouObnovu({required bool autoLoginOk, required bool obnovaDocasneSelhala, required bool prihlaseniZustalo, required bool vynuceneOdhlaseni})`

**Účel:** Rozhodne, zda vysvětlit dočasně nepovedenou obnovu i bez místně rozpoznaného přihlášení.

**Vstupy a předpoklady:** Čtyři povinné bool hodnoty: výsledek automatického pokusu, informační příznak dočasné obnovy, místní přítomnost přihlášení a známý příznak vynuceného odhlášení. Žádný token nebo odpověď serveru se sem nepředává.

**Výstup:** Bool pro následný stav UI. True samo nevykreslí kartu ani neprovede opakování, přihlášení nebo kontrolu alarmů.

**Postup a pravidla:** Vrátí true pouze při současném neúspěchu, dočasném příznaku, nezachovaném místním přihlášení a nevynuceném odhlášení. Při shodném snímku vstupů se tato větev bez tokenu vylučuje s původním loginNabidnoutZkusitZnovu, který naopak vyžaduje zachované přihlášení.

**Vedlejší účinky:** Čisté bool rozhodnutí bez IO a změny uložených údajů.

**Chyby a meze:** Předpokládá bool vstupy a nekontroluje jejich původ nebo čerstvost. True není diagnóza výpadku sítě, důkaz zachování všech dat nebo běhu monitoringu. False neznamená úspěšné přihlášení.

**Skuteční volající:** _tryAutoLogin a _zkusitZnovu ji používají pro _docasnaObnovaBezTokenu. Build navíc vyžaduje dokončenou počáteční přípravu a nepřítomnost načteného forced timestamp.

**Čas a souběh:** Bez vlastního času, cache nebo zámku. Výsledek platí pro předané hodnoty; metoda nesleduje jejich pozdější změny.

<a id="symbol-32b822fb50f74c35"></a>
### `_LoginPageState._obnovaDocasne`

**ID:** `SYMBOL-32b822fb50f74c35` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 279–280. Statické čtení 29. 10. 2026; současná jednotka nebyla spuštěna.

Signatura: `bool get _obnovaDocasne => _autoLoginVyprsel || AuthRepositoryImpl.posledniObnovaDocasneSelhala;`

**Účel:** Spojí místní desetisekundový timeout a informační příznak repository pro rozhodnutí o vysvětlení obnovy.

**Vstupy a předpoklady:** Lokální bool _autoLoginVyprsel a statický getter AuthRepositoryImpl.posledniObnovaDocasneSelhala, jehož vlastní význam jako jednotky změny Q3 popisuje [reference přihlášení](prihlaseni.md#symbol-22b5639da8544af2).

**Výstup:** Bool logického OR. Nejde o přesné časované zjištění dostupnosti serveru nebo aktivní relace.

**Postup a pravidla:** Při true lokálním příznaku vrátí true bez dalšího čtení pravé strany. Jinak přečte společný repository příznak.

**Vedlejší účinky:** Čtení paměťových bool hodnot; nevyvolá refresh, HTTP, storage ani setState.

**Chyby a meze:** Nerozlišuje, která část je příčinou při obou true, a neověřuje ji proti síti. False může vzniknout po resetu dalšího pokusu bez jakékoli úspěšné obnovy.

**Skuteční volající:** _tryAutoLogin před počátečním uložením stavu a konečný setState v _zkusitZnovu. Výsledek vstupuje do loginVysvetlitDocasnouObnovu.

**Čas a souběh:** Lokální příznak resetuje každý wrapper pokus, statický je společný instancím repository. Není zde označení účtu, generace, pořadí pokusu nebo data; nejde o společný atomický stav relace.

<a id="symbol-119df746c7501538"></a>
### `_LoginPageState._tryAutoLogin`

**ID:** `SYMBOL-119df746c7501538` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 344–424. Statické čtení 29. 10. 2026; současná jednotka nebyla spuštěna.

Signatura: `Future<void> _tryAutoLogin() async`

**Účel:** Při běžném vzniku stránky zkusí obnovu a při neúspěchu připraví formulář, obě varianty dočasné karty a případně biometrii.

**Vstupy a předpoklady:** Bez parametrů. AuthRepository a UserSettingsService z GetIt, příznak vynuceného odhlášení z reload prefs, místní isAuthenticated a informační timeout/repository flag.

**Výstup:** Future\<void>. Úspěch u mounted vyvolá pojmenovanou navigaci dashboard a končí. Jinak může zpřístupnit formulář; výjimky mimo lokální try se mohou šířit a není zaručené dosažení konečného state zápisu.

**Postup a pravidla:** Repository získá před try, awaituje _autoLoginSLimitem a úspěch použije jen při mounted. Zachytí chybu tohoto pokusu. Pak získá settings mimo další try, tolerovaně načte biometrické povolení/credentials a prefs s forced timestamp. Přečte místní přihlášení, vypočte původní kartu se zachovaným přihlášením i novou kartu bez tokenu s autoLoginOk=false a při mounted uloží stav. Dostupnou biometrii potom po 500 ms a další mounted kontrole spustí.

**Vedlejší účinky:** Vyvolává autentizační pokus a čtení závislostí, mění lokální UI, může žádat navigaci nebo systémové ověření zařízení. Počet či obsah zdravotních záznamů sám nezkoumá.

**Chyby a meze:** GetIt AuthRepository a UserSettingsService jsou mimo příslušné catch. Chyba prefs vede k neznámému forced timestamp, nikoli důkazu, že vynucené odhlášení nenastalo. _prihlaseniZustalo vlastní chybu převádí na false. Úspěšný repository pokus po zániku State nenaviguje; další příprava může přesto číst závislosti.

**Skuteční volající:** initState v běžném režimu; vědomý /relogin tuto automatickou větev nespouští. Používá oba pure helpery, nový getter a jeden konečný setState. Build jejich stav později zobrazuje.

**Čas a souběh:** Deset sekund omezuje pouze wrapper obnovy, nikoli součet následných settings/prefs/auth čtení a půlsekundové prodlevy. Mounted chrání použití UI, neruší původní Future. Stránka sama nekontroluje AccountScope generaci a nepřidává záruku atomického přihlášení.

<a id="symbol-14ccffd97c4bf574"></a>
### `_LoginPageState._tryAutoLogin.@setState:1`

**ID:** `SYMBOL-14ccffd97c4bf574` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 410–416. Statické čtení 29. 10. 2026; současná jednotka nebyla spuštěna.

Signatura: `()`

**Účel:** Uloží připravené údaje pro formulář a obě varianty dočasného vysvětlení.

**Vstupy a předpoklady:** Zachycené odhlasenoKdy, canUseBiometric, docasne a bezTokenu z okolní metody.

**Výstup:** Void callback pro setState; autoLoginAttempted je po něm true.

**Postup a pravidla:** Uloží forced timestamp, dokončenou počáteční přípravu, biometrickou dostupnost, původní dočasnou kartu a nové _docasnaObnovaBezTokenu.

**Vedlejší účinky:** Pět místních přiřazení a naplánované překreslení; žádný token nebo datum serverové relace nezapisuje.

**Chyby a meze:** Sám neověřuje zdroje snímku ani nenahrazuje chybějící forced timestamp. Zobrazení nového textu není měření skutečných alarmů.

**Skuteční volající:** _tryAutoLogin jej vyvolá po explicitní mounted kontrole. Následující build vybírá kartu a počáteční spinner podle uložených polí.

**Čas a souběh:** Použije předtím vypočtené hodnoty, ne nový DB/server dotaz. Nemá vlastní generační nebo pořadový guard dalších souběžných přihlašovacích cest.

<a id="symbol-a86378da0997e03b"></a>
### `_LoginPageState._autoLoginSLimitem`

**ID:** `SYMBOL-a86378da0997e03b` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 428–440. Statické čtení 29. 10. 2026; současná jednotka nebyla spuštěna.

Signatura: `Future<bool> _autoLoginSLimitem(AuthRepository authRepo) async`

**Účel:** Omezí čekání tohoto UI na jeden automatický pokus a zapamatuje, zda limit vypršel.

**Vstupy a předpoklady:** Povinná instance AuthRepository. Vlastní State má bool _autoLoginVyprsel; adresa, token a retry pravidla jsou záležitostí repository.

**Výstup:** Future\<bool> s původním výsledkem včasného pokusu, nebo false z desetisekundového timeout callbacku. Jiné výjimky neproměňuje univerzálně na false.

**Postup a pravidla:** Nastaví místní timeout příznak na false. Awaituje tryAutoLogin().timeout s Duration(seconds: 10) a onTimeout. Potom vypíše výsledek a vrátí ho.

**Vedlejší účinky:** Spouští repository pokus a zapisuje informační bool/log. Nevolá setState, neodhlašuje ani nemaže přístupové údaje samo.

**Chyby a meze:** Nemá catch. Chyba repository se může propagovat do calleru; z resetu příznaku nelze vyvozovat úspěch. Timeout neprokazuje přesnou síťovou příčinu.

**Skuteční volající:** _tryAutoLogin pro první automatický pokus a _zkusitZnovu pro tlačítko. Oba po výsledku připravují vlastní UI stav.

**Čas a souběh:** Future.timeout původní operaci neruší. Metoda nemá vlastní busy, mounted ani generační guard a oba callery mohou sdílet tentýž lokální příznak. Ochrana retry tlačítka není globální zámek všech loginů.

<a id="symbol-c77bedca87ae1b42"></a>
### `_LoginPageState._autoLoginSLimitem.@onTimeout:1`

**ID:** `SYMBOL-c77bedca87ae1b42` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 432–436. Statické čtení 29. 10. 2026; současná jednotka nebyla spuštěna.

Signatura: `()`

**Účel:** Vrátí UI neúspěšný výsledek při vypršení čekání a označí tuto důvodovou větev pro kartu.

**Vstupy a předpoklady:** Bez parametrů, zachycuje State s _autoLoginVyprsel.

**Výstup:** Bool false pro timeoutovaný wrapper.

**Postup a pravidla:** Vypíše diagnostickou větu, nastaví _autoLoginVyprsel=true a vrátí false.

**Vedlejší účinky:** Log a jeden místní bool zápis. Nepoužívá setState a přímo nemaže tokeny, cookie jar nebo data.

**Chyby a meze:** Nemá vlastní catch. Informační text „timeout“ není samostatný důkaz síťového problému nebo stavu monitoringu.

**Skuteční volající:** onTimeout předané do Future.timeout v _autoLoginSLimitem. Kartu může změnit až následný caller a jeho state přepočet.

**Čas a souběh:** Neruší původní Future ani jeho pozdní účinky. Nemá vlastní kontrolu mounted; přímé pole se může změnit i po zániku UI, ale tento callback neprovádí pozdní setState.

<a id="symbol-c2f28beea6b905b2"></a>
### `_LoginPageState._prihlaseniZustalo`

**ID:** `SYMBOL-c2f28beea6b905b2` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:442`

```dart
Future<bool> _prihlaseniZustalo(AuthRepository authRepo)
```

Bez výjimky pro UI zjistí přítomnost místního přihlášení.

**Vstupy, výsledek, účinky a meze:** Await authRepo.isAuthenticated; jakoukoli chybu zachytí a vrátí false. Repository zde kontroluje nenulový token, ne jeho serverovou platnost ani běh monitoringu.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-affab02ada5ab39e"></a>
### `_LoginPageState._zkusitZnovu`

**ID:** `SYMBOL-affab02ada5ab39e` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 455–486. Statické čtení 29. 10. 2026; současná jednotka nebyla spuštěna.

Signatura: `Future<void> _zkusitZnovu() async`

**Účel:** Opakuje automatickou obnovu z obou variant dočasné karty bez nového zadání hesla.

**Vstupy a předpoklady:** Bez parametrů. Lokální _zkousimZnovu, AuthRepository z DI, local auth bool a dříve načtený _vynuceneOdhlaseniKdy. Samotná metoda nevyžaduje, aby karta byla právě viditelná.

**Výstup:** Future\<void>. Úspěch u stále mounted žádá navigaci dashboard. Po false/zachycené chybě a dalším čtení může obnovit tlačítko a přepočítat obě karty.

**Postup a pravidla:** Při busy končí, jinak nezměněným prvním setState nastaví busy=true. GetIt lookup je mimo try. Try kryje _autoLoginSLimitem, catch loguje. Po mounted kontrole úspěch naviguje a končí bez resetu busy. Při neúspěchu awaituje _prihlaseniZustalo a po další mounted kontrole final setState sníží busy a vypočte obě alternativy karty.

**Vedlejší účinky:** Autentizační pokus, log, místní UI a případná navigace. Žádné přímé ruční přihlášení, mazání nebo ukládání formulářových credentials.

**Chyby a meze:** DI chyba po prvním setState je mimo catch a může ponechat busy=true. Úspěšná navigační větev také busy před návratem neruší. Forced timestamp z úložiště znovu nečte; zobrazení karty vychází z předchozího snímku. Neexistuje univerzální finally, které by stav vždy obnovilo.

**Skuteční volající:** Build předává tear-off do tlačítka Zkusit znovu; metoda je stejná pro kartu se zachovaným přihlášením i novou kartu bez tokenu. Používá wrapper a helpery, jejichž výsledek uloží druhý setState.

**Čas a souběh:** Busy ochrana serializuje jen další vyvolání tohoto retry. Nezamyká úvodní automatický pokus, ruční formulář ani biometrii; tlačítko se v tomto build řídí _zkousimZnovu, ne _loading. Po zániku State se výsledek do UI neaplikuje, probíhající IO se tím neruší.

<a id="symbol-efa1adf017cc68e5"></a>
### `_LoginPageState._zkusitZnovu.@setState:1`

**ID:** `SYMBOL-efa1adf017cc68e5` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:457`

```dart
()
```

Označí zahájený opakovaný automatický pokus.

**Vstupy, výsledek, účinky a meze:** Nastaví _zkousimZnovu=true; vypne pouze tlačítko retry v odpovídající kartě.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-c46ad549d6cd1c03"></a>
### `_LoginPageState._zkusitZnovu.@setState:2`

**ID:** `SYMBOL-c46ad549d6cd1c03` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart`, řádky 472–485. Statické čtení 29. 10. 2026; současná jednotka nebyla spuštěna.

Signatura: `()`

**Účel:** Po neúspěšném opakování obnoví možnost dalšího retry a oba důvodové stavy karty.

**Vstupy a předpoklady:** Zachycené zustalo, aktuální místní/repository dočasný příznak přes getter a cached forced timestamp.

**Výstup:** Void callback; busy je false a oba card flags jsou přepočtené.

**Postup a pravidla:** Nastaví _zkousimZnovu=false. Původní helper vypočte _docasnaChyba, nový helper _docasnaObnovaBezTokenu; oběma předá autoLoginOk=false, stejné zustalo a podmínku forced timestamp.

**Vedlejší účinky:** Pouze místní pole a požadavek překreslení. Nemění výsledek repository ani nespouští další obnovu.

**Chyby a meze:** Nezjišťuje forced timestamp znovu a neověřuje čerstvé CGM. False z _prihlaseniZustalo může být i chybová cesta, nikoli jednoznačné serverové odhlášení.

**Skuteční volající:** _zkusitZnovu po neúspěšném wrapperu, await místního auth stavu a druhé mounted kontrole. Build pak vybírá text/key a dostupnost tlačítka.

**Čas a souběh:** Čte informační getter v okamžiku callbacku, zatímco zustalo pochází z předchozího asynchronního čtení a forced timestamp z ještě dřívějšího snímku. Žádný atomický snímek účtu, pořadové číslo požadavku nebo generační zámek tu není.

<a id="symbol-fe06c0c7cc707d68"></a>
### `_LoginPageState._tryBiometricLogin`

**ID:** `SYMBOL-fe06c0c7cc707d68` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:488`

```dart
Future<void> _tryBiometricLogin()
```

Po místním ověření zařízení odešle uložené přihlašovací údaje a vybere návrat podle režimu.

**Vstupy, výsledek, účinky a meze:** Enable flag a credentials čte před hlavním catch. Vyžaduje canCheckBiometrics nebo isDeviceSupported; authenticate má stickyAuth=true,biometricOnly=false. Přijaté ověření u mounted vyvolá repository.login s15s UI timeoutem, sync bez await a _poPrihlaseni. Timeout původní Future neruší. Údaje nepřepisuje. Chyba serverlogin se ukáže; chyba autentizačního dialogu smaže error. Není serverovým biometrickým faktorem.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Výjimku `NeodeslaneZaznamyException` (přihlášení odmítnuté kvůli neodeslaným záznamům ještě před uložením tokenu) zachytí zvlášť: vypne loading, uloží `_odmitnutiNeodeslane` a do chyby dá větu `_textOdmitnuti(e)`.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-73f1ca265dcbf02a"></a>
### `_LoginPageState._tryBiometricLogin.@setState:1`

**ID:** `SYMBOL-73f1ca265dcbf02a` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:519`

```dart
()
```

Zapne čekání po úspěšném ověření zařízení.

**Vstupy, výsledek, účinky a meze:** Nastaví loading=true před serverovým loginem; původní error tím nemaže. Samotný systémový dialog před tímto bodem nemá tento busy příznak.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-0b56a82861a5b5cb"></a>
### `_LoginPageState._tryBiometricLogin.@onTimeout:1`

**ID:** `SYMBOL-0b56a82861a5b5cb` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:528`

```dart
()
```

Ukončí čekání UI na serverové přihlášení po 15s chybou.

**Vstupy, výsledek, účinky a meze:** Vyhodí TimeoutException(Login timed out). Původní Future login není zrušen a může později změnit relaci.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-761b8cd1fb51675e"></a>
### `_LoginPageState._tryBiometricLogin.@setState:4`

**ID:** `SYMBOL-761b8cd1fb51675e` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:539`

```dart
()
```

Po odmítnutí biometrického přihlášení kvůli neodeslaným záznamům jiného účtu nebo serveru vypne čekání a ukáže větu o neodeslaných záznamech.

**Vstupy, výsledek, účinky a meze:** Vstupem je zachycená výjimka `e` typu `NeodeslaneZaznamyException`. Callback nastaví `_loading = false`, `_odmitnutiNeodeslane = e` a `_error = _textOdmitnuti(e)` a překreslí přihlašovací stránku. Podle komentáře zdroje bylo přihlášení odmítnuto ještě před uložením tokenu. Volá se jen při `mounted` (`if (mounted)` před callbackem).

**Pořadí v současném kódu:** Synchronní callback `setState` po `await` přihlášení. Číslo 4 v názvu je další volné pořadové číslo; dřívější identity se nepřejmenovávají. V současném kódu repozitáře (HEAD `bee0ab97b`) jde o 2. volání `setState` v `_tryBiometricLogin` (ř. 539).

**Platnost:** V repozitáři od `e3a717d7d` (26. 10. 2026); je ve vydaných APK 1.44.0+58 a 1.46.0+60 i v APK 1.46.2+62 nainstalovaném 17. 11. 2026 (`login_page.dart` je v `2aef011b2`, v `7b0b6e029` i na HEAD shodný).

**Souvislosti:** Větev `on NeodeslaneZaznamyException` v [`_LoginPageState._tryBiometricLogin`](#symbol-fe06c0c7cc707d68) (ř. 536–544).

<a id="symbol-7835ac98b1e9e5ce"></a>
### `_LoginPageState._tryBiometricLogin.@setState:2`

**ID:** `SYMBOL-7835ac98b1e9e5ce` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:548`

```dart
()
```

Zobrazí selhání serverového přihlášení po místním ověření.

**Vstupy, výsledek, účinky a meze:** Nastaví loading=false a anglický text Login failed s výjimkou. Může jít i o timeout, po němž původní login stále běží.

**Pořadí v současném kódu:** Číslo v názvu `@setState:2` je pořadí z dřívější revize. Identita se kvůli stabilitě nepřejmenovává. V současném kódu repozitáře (HEAD `d11b6634b`) jde o 3. volání `setState` v `_tryBiometricLogin` (ř. 548). Před ním přibylo volání ve větvi `NeodeslaneZaznamyException` (ř. 539) s vlastní identitou [`_LoginPageState._tryBiometricLogin.@setState:4`](#symbol-761b8cd1fb51675e).

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-75b1cb74620b0b35"></a>
### `_LoginPageState._tryBiometricLogin.@setState:3`

**ID:** `SYMBOL-75b1cb74620b0b35` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:558`

```dart
()
```

Potlačí chybu samotného systémového ověřovacího dialogu.

**Vstupy, výsledek, účinky a meze:** Nastaví error=null; nerozlišuje zrušení uživatelem od jiné výjimky authenticate. Neprovádí úklid relace.

**Pořadí v současném kódu:** Číslo v názvu `@setState:3` je pořadí z dřívější revize. Identita se kvůli stabilitě nepřejmenovává. V současném kódu repozitáře (HEAD `d11b6634b`) jde o 4. volání `setState` v `_tryBiometricLogin` (ř. 558). Před ním přibylo volání ve větvi `NeodeslaneZaznamyException` (ř. 539) s vlastní identitou [`_LoginPageState._tryBiometricLogin.@setState:4`](#symbol-761b8cd1fb51675e).

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-f96ca4a84ace6019"></a>
### `_LoginPageState._submit`

**ID:** `SYMBOL-f96ca4a84ace6019` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:563`

```dart
Future<void> _submit()
```

Přihlásí formulářem, uloží credentials a vrátí uživatele podle režimu.

**Vstupy, výsledek, účinky a meze:** Neplatný formulář metodu ukončí beze změny stavu. Jinak jedním `setState` zapne loading a vynuluje chybu i `_odmitnutiNeodeslane`. E-mail předá oříznutý (`trim`), heslo beze změny. Po úspěšném `repository.login` zapíše `setWasLoggedIn(true)`, vždy uloží biometrické přihlašovací údaje, spustí synchronizaci bez `await` a zavolá `_poPrihlaseni`. Nemá vlastní timeout ani zámek proti druhému souběžnému odeslání. Chyba následného zápisu do úložiště skončí v obecném `catch`: formulář ukáže text výjimky a přihlášená repository zůstane bez navigace.

**Větve chyb:** `NeodeslaneZaznamyException` (přihlášení odmítnuté kvůli neodeslaným záznamům ještě před uložením tokenu) při `mounted` uloží `_odmitnutiNeodeslane` a do chyby dá větu `_textOdmitnuti(e)`. `DioException` nejdřív zapíše do logu typ, zprávu, vnořenou chybu, stavový kód s výsledkem [`kodChybyPrihlaseniProLog`](mobilni-ochrany-r1-md.md#symbol-845c4abd6dbd338e) (MD-3) a prvních pět řádků stacku; tělo odpovědi do logu nejde. Potom při odpojeném widgetu skončí (`if (!mounted) return`). Jinak sestaví text přes [`textChybyPrihlaseni`](#symbol-d31d2ca8033204d4) (ZK-8) s lokalizovanými `registerInvalidEmail` a `loginFailed` a nastaví ho jako chybu. Jinou výjimku ukáže jako text jen při `mounted`. Blok `finally` vypne loading jen při `mounted`, i po odmítnutí kvůli neodeslaným záznamům.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-409bdd83e4008031"></a>
### `_LoginPageState._submit.@setState:1`

**ID:** `SYMBOL-409bdd83e4008031` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:567`

```dart
()
```

Na začátku platného ručního odeslání zapne čekání a vyčistí předchozí chybu.

**Vstupy, výsledek, účinky a meze:** Nastaví loading=true/error=null. Není zámkem proti dalšímu přímému nebo klávesnicovému zavolání _submit.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Při novém pokusu kromě loading a chyby vynuluje i `_odmitnutiNeodeslane`.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-e29e84f9ef64aa8a"></a>
### `_LoginPageState._submit.@setState:5`

**ID:** `SYMBOL-e29e84f9ef64aa8a` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:601`

```dart
()
```

Po odmítnutí ručního přihlášení kvůli neodeslaným záznamům jiného účtu nebo serveru uloží výjimku a ukáže větu o neodeslaných záznamech.

**Vstupy, výsledek, účinky a meze:** Vstupem je zachycená výjimka `e` typu `NeodeslaneZaznamyException`. Callback nastaví `_odmitnutiNeodeslane = e` a `_error = _textOdmitnuti(e)` a překreslí přihlašovací stránku. Čekání vypne až blok `finally` ([`_submit.@setState:4`](#symbol-912cb1e5c047e467)). Volá se jen při `mounted` (`if (mounted)` před callbackem).

**Pořadí v současném kódu:** Synchronní callback `setState`. Číslo 5 v názvu je další volné pořadové číslo; dřívější identity se nepřejmenovávají. V současném kódu repozitáře (HEAD `bee0ab97b`) jde o 2. volání `setState` v `_submit` (ř. 601).

**Platnost:** V repozitáři od `e3a717d7d` (26. 10. 2026); je ve vydaných APK 1.44.0+58 a 1.46.0+60 i v APK 1.46.2+62 nainstalovaném 17. 11. 2026 (`login_page.dart` je v `2aef011b2`, v `7b0b6e029` i na HEAD shodný).

**Souvislosti:** Větev `on NeodeslaneZaznamyException` v [`_LoginPageState._submit`](#symbol-f96ca4a84ace6019) (ř. 596–605).

<a id="symbol-973303903490b3a5"></a>
### `_LoginPageState._submit.@setState:2`

**ID:** `SYMBOL-973303903490b3a5` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:627`

```dart
()
```

Zobrazí serverový detail nebo lokalizovanou náhradní hlášku.

**Vstupy, výsledek, účinky a meze:** Callback nastaví error na připravený message. U mapy s klíčem detail není před ním samostatná kontrola mounted, null detail se změní na text null. Nosič tuto post-unmount cestu identifikoval; skutečný Flutter render nebyl spuštěn.

**Současný kód** (HEAD `d11b6634b`): Před tímto `setState` stojí `if (!mounted) return` a `message` sestaví [`textChybyPrihlaseni`](#symbol-d31d2ca8033204d4) (ZK-8). Po odpojení widgetu se proto callback nevolá a chybějící `detail` se nezmění na text null: použije se `message` serveru, jinak lokalizovaná obecná věta. Popis výše odpovídá revizi `1b8deef5ed1b`.

**Pořadí v současném kódu:** Číslo v názvu `@setState:2` je pořadí z dřívější revize. Identita se kvůli stabilitě nepřejmenovává. V současném kódu repozitáře (HEAD `d11b6634b`) jde o 3. volání `setState` v `_submit` (ř. 627). Před ním přibylo volání ve větvi `NeodeslaneZaznamyException` (ř. 601) s vlastní identitou [`_LoginPageState._submit.@setState:5`](#symbol-e29e84f9ef64aa8a).

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-e6f6888605de0e50"></a>
### `_LoginPageState._submit.@setState:3`

**ID:** `SYMBOL-e6f6888605de0e50` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:631`

```dart
()
```

Zobrazí obecnou výjimku ručního přihlášení nebo následného uložení.

**Vstupy, výsledek, účinky a meze:** Nastaví error přes interpolaci výjimky pouze pokud okolní catch ověřil mounted. Neruší už úspěšně uloženou relaci.

**Pořadí v současném kódu:** Číslo v názvu `@setState:3` je pořadí z dřívější revize. Identita se kvůli stabilitě nepřejmenovává. V současném kódu repozitáře (HEAD `d11b6634b`) jde o 4. volání `setState` v `_submit` (ř. 631). Před ním přibylo volání ve větvi `NeodeslaneZaznamyException` (ř. 601) s vlastní identitou [`_LoginPageState._submit.@setState:5`](#symbol-e29e84f9ef64aa8a).

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-912cb1e5c047e467"></a>
### `_LoginPageState._submit.@setState:4`

**ID:** `SYMBOL-912cb1e5c047e467` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:634`

```dart
()
```

Ukončí indikaci čekání ručního formuláře.

**Vstupy, výsledek, účinky a meze:** Finally u mounted nastaví loading=false po úspěchu i chybě. Při dvou souběžných voláních tento příznak nevyjadřuje počet dosud běžících pokusů.

**Pořadí v současném kódu:** Číslo v názvu `@setState:4` je pořadí z dřívější revize. Identita se kvůli stabilitě nepřejmenovává. V současném kódu repozitáře (HEAD `d11b6634b`) jde o 5. volání `setState` v `_submit` (ř. 634). Před ním přibylo volání ve větvi `NeodeslaneZaznamyException` (ř. 601) s vlastní identitou [`_LoginPageState._submit.@setState:5`](#symbol-e29e84f9ef64aa8a).

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-0be6fe5088c759d1"></a>
### `_LoginPageState._showForgotPassword`

**ID:** `SYMBOL-0be6fe5088c759d1` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:641`

```dart
Future<void> _showForgotPassword()
```

Získá e-mail v dialogu a požádá server o odkaz pro obnovu hesla.

**Vstupy, výsledek, účinky a meze:** Dialog má nový prázdný kontrolér, výsledek trim. Jen neprázdný výsledek a mounted vedou k POST requestResetPath přes běžný ApiClient. Úspěch i jakákoli zachycená chyba ukážou stejný forgotPasswordSent text, tedy ani transportní chyba se jím nepotvrdí či nerozliší. Formát e-mailu a busy se zde nevalidují; lokální dialogový kontrolér není explicitně dispose. UI dialog v nosiči vykonán nebyl.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Výsledek _kMamKod otevře context.push('/reset-password') bez tokenu (ruční zadání kódu) a nic neposílá; ostatní větve beze změny. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026, a v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="ui-1b6cf5b9a2a19723"></a>
**Otevření dialogu `UI-1b6cf5b9a2a19723`** (`showDialog<String>`, `login_page.dart:645`, vlastník `_LoginPageState._showForgotPassword`): Dialog „Zapomenuté heslo“ (`showDialog<String>`) s polem pro e-mail. „Mám kód“ vrátí vnitřní značku `_kMamKod` a otevře `/reset-password`, „Zrušit“ vrátí `null` a nic nedělá. Tlačítko `forgotPasswordSend` vrátí oříznutý e-mail; neprázdný e-mail se pošle na `ApiConstants.requestResetPath` a po úspěchu i po chybě se ukáže stejná hláška `forgotPasswordSent`.

<a id="symbol-c7760882d7423de5"></a>
### `_LoginPageState._showForgotPassword.@builder:1`

**ID:** `SYMBOL-c7760882d7423de5` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:647`

```dart
(ctx)
```

Sestaví dialog pro zadání e-mailu k obnově hesla.

**Vstupy, výsledek, účinky a meze:** Lokální ctx slouží Navigator.pop; obsahuje popis, textové pole s autofocus, Zrušit a Odeslat. Pole se nepředvyplní z login kontroléru a nemá form validator.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Dialog má tři tlačítka: Mám kód, Zrušit, Odeslat. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026, a v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-7f85d6013d8314cb"></a>
### `_LoginPageState._showForgotPassword.@builder:1.@onPressed:1`

**ID:** `SYMBOL-7f85d6013d8314cb` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:672`

```dart
()
```

Zavře dialog s výsledkem „Mám kód“.

**Vstupy, výsledek, účinky a meze:** `Navigator.pop(ctx, _kMamKod)`; vnější metoda potom otevře `/reset-password` bez tokenu a nic neposílá. Ve vydaném APK 1.44.0+58 a v base neslo toto ID tlačítko Zrušit; to má nyní `@onPressed:2` (FIND-D3-986). V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026, a v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-35acfc7461bfc1f2"></a>
### `_LoginPageState._showForgotPassword.@builder:1.@onPressed:2`

**ID:** `SYMBOL-35acfc7461bfc1f2` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:676`

```dart
()
```

Zavře obnovovací dialog bez požadavku.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(ctx) vrátí null; vnější metoda následně neposílá HTTP. Tělo shodné s dřívějším `@onPressed:1`. Ve vydaném APK 1.44.0+58 neslo toto ID tlačítko Odeslat; to má nyní `@onPressed:3` (FIND-D3-986). V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026, a v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-99fcc06271b4fc74"></a>
### `_LoginPageState._showForgotPassword.@builder:1.@onPressed:3`

**ID:** `SYMBOL-99fcc06271b4fc74` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:680`

```dart
()
```

Tlačítko Odeslat v dialogu Obnovit heslo.

**Vstupy, výsledek, účinky a meze:** Vstupy: emailController. Výsledek: void. Postup: Navigator.pop(ctx, emailController.text.trim()). Účinky: Zavře dialog. Chyby a meze: Formát e-mailu neověřuje. Volající: FilledButton dialogu. Životnost: Tělo shodné s dřívějším @onPressed:2 (base, vydané APK 1.44.0+58).

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026, a v novějších APK včetně 1.46.2+62 nainstalovaného 17. 11. 2026.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-e9f2c883c926a9c9"></a>
### `_LoginPageState.dispose`

**ID:** `SYMBOL-e9f2c883c926a9c9` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:713`

```dart
void dispose()
```

Odpojí schránku registrace a uvolní textové kontroléry.

**Vstupy, výsledek, účinky a meze:** RemoveListener, dispose email/password a super.dispose. Rozběhnuté login Future ani lokální dialogový kontrolér tímto kódem neruší.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-10efa3e088b34572"></a>
### `_LoginPageState.build`

**ID:** `SYMBOL-10efa3e088b34572` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:722`

```dart
Widget build(BuildContext context)
```

Vykreslí čekání nebo přihlašovací formulář, v relogin i záhlaví umožňující návrat.

**Vstupy, výsledek, účinky a meze:** Před autoLoginAttempted spinner. Ve formuláři forced či dočasná karta, biometrické tlačítko, e-mail/heslo/chyba/reset/login a podmíněná registrace. Relogin přidává AppBar s u9ReloginTitle; jeho init už přeskočil auto-refresh. Loading vypne hlavní tlačítka/registraci, nikoli onFieldSubmitted. AppConfig.enableRegistration ovládá odkaz, ne serverové povolení. Build byl staticky přečten, bez Flutter renderu.

**Samostatně doložená dočasná karta:** větev 801–841 (base `96698914b`, vydané APK 1.44.0+58; v repozitáři `c23642ff8` po vložení „Mám kód“ 817–857) ukáže kartu při `_docasnaChyba || _docasnaObnovaBezTokenu` a chybějícím načteném forced timestamp. Text a key mají přednost podle `_docasnaChyba`; jinak se použije `login-docasna-obnova-bez-tokenu` a vysvětlení při nerozpoznaném místním přihlášení. Tlačítko předává pojmenovanou metodu `_zkusitZnovu`, nevzniká další anonymní callback. Zakazuje je pouze `_zkousimZnovu`, nikoli `_loading`; nejde o globální zámek ručního, biometrického a opakovaného přihlášení. Tato doplněná větev je statická; stav, zdrojový pin a význam ostatní přijaté household větve se tím nepovyšují nebo znovu neověřují.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-76c9706d929d3862"></a>
### `_LoginPageState.build.@validator:1`

**ID:** `SYMBOL-76c9706d929d3862` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:903`

```dart
(v)
```

Vyžádá neprázdný e-mail po odstranění okrajových mezer.

**Vstupy, výsledek, účinky a meze:** String? null či trim.isEmpty vrací lokalizované fieldRequired; libovolný jiný text projde. Nevaliduje formát adresy ani existenci účtu.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-443ad44f02c2c799"></a>
### `_LoginPageState.build.@validator:2`

**ID:** `SYMBOL-443ad44f02c2c799` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:916`

```dart
(v)
```

Vyžádá neprázdné heslo bez ořezání mezer.

**Vstupy, výsledek, účinky a meze:** Null nebo empty vrací fieldRequired; samotné mezery projdou. Login formulář neprovádí registrační pravidlo minimální délky.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-1f9ce33d495afb72"></a>
### `_LoginPageState.build.@onFieldSubmitted:1`

**ID:** `SYMBOL-1f9ce33d495afb72` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:918`

```dart
(_)
```

Předá dokončení heslového pole ručnímu odeslání.

**Vstupy, výsledek, účinky a meze:** Ignoruje předaný text a vždy volá _submit. Nemá podmínku loading ani disabled; sama _submit souběh také nehlídá.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-41f344f15db5d93d"></a>
### `_LoginPageState.build.@callback:1`

**ID:** `SYMBOL-41f344f15db5d93d` · **Umístění:** `mobile/lib/presentation/pages/auth/login_page.dart:996`

```dart
()
```

Otevře registrační stránku z přihlášení.

**Vstupy, výsledek, účinky a meze:** Context.pushNamed(register), pouze při povoleném sestavovacím flagu a nenahrávání, jak určí okolní build. Nevytváří účet ani neobchází serverové povolení.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

[Pole Server a jeho potvrzovací dialog](server-pole.md) navazuje na přihlášení; [konfigurace a identita](server-config.md) určuje cílový server.
