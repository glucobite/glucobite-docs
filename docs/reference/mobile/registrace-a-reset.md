# Registrace a obnovení hesla: úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/registrace-reset-hlasky.md) · [První nastavení](../../uzivatel/prvni-spusteni.md)

Oba celé formulářové moduly mají 37 významových karet z původní inventury; karta `jeVetaPrvnihoSpravce` přibyla s revizí `1d4fc0e2`. Původní metody odesílání a validátory byly vykonány s paměťovými náhradami; build a skutečný HTTP nikoli.

## Modul `mobile/lib/presentation/pages/auth/register_page.dart`

<a id="symbol-696b8edf090abee3"></a>
### `vycistitZvaciKod`

**ID:** `SYMBOL-696b8edf090abee3` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:21`

```dart
String vycistitZvaciKod(String raw)
```

Odstraní při vložení zvacího kódu bílé znaky a krajní uvozovky.

**Vstupy, výsledek, účinky a meze:** String raw zbaví všech znaků odpovídajících RegExp whitespace, potom opakovaně ořeže povolené české/typografické/ASCII uvozovky z obou krajů. Vnitřní uvozovky, předponu kód: ani jiné znaky nemaže. Vrací text bez kontroly existence, platnosti či skutečné délky kódu.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-9caadc7de3820c87"></a>
### `jeVetaPrvnihoSpravce`

**ID:** `SYMBOL-9caadc7de3820c87` · **Druh:** `bool` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:41–46`

```dart
bool jeVetaPrvnihoSpravce(String text)
```

Pozná serverovou větu o úplně prázdném serveru bez správce.

**Vstupy:** Serverová věta již vybraná funkcí `serverMessageFrom`.

**Výstup:** `true`, když text po `toLowerCase()` obsahuje „nemá správce“ (cs), „nemá správcu“ (sk) nebo „has no administrator“ (en).

**Postup:** Tři `contains` (cs, sk, en) bez normalizace diakritiky a mezer. V současném backendu tomu odpovídají právě tři věty prvního správce: vyhrazená adresa, chybějící nebo špatný instalační kód a neaktivní kód.

**Účinky:** Čistá funkce.

**Chyby a meze:** Kontrakt je doslovný text serveru ve třech jazycích, ne strojový kód. Jiné znění, překlad nebo upravené tělo z proxy dá `false` a registrace se vrátí k vlastní větě; jiná serverová věta se stejnou frází by se ukázala také.

**Souvislosti:** `textChybyRegistrace` ve větvi 403. Dostupné ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře (od `1d4fc0e2`); starší APK 1.41.0+55 funkci nemá. [Změny run5](../../zmeny/vydani.md#run5-nenasazeno) · [Serverové důvody 403](../../technika/registrace-reset-hlasky.md#r2-registracni-brany).

<a id="symbol-93c4e8be64be7666"></a>
### `textChybyRegistrace`

**ID:** `SYMBOL-93c4e8be64be7666` · **Druh:** `String` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:54–92` (starší APK 1.41.0+55: 42–67)

```dart
String textChybyRegistrace(int? status, dynamic data, {required bool pozvanky, required bool sKodem, required AppLocalizations l10n})
```

Vybere bezpečný lidský text registrační chyby.

**Vstupy:** HTTP status, response data, module hint, přítomnost kódu a l10n.

**Výstup:** Lokalizovaný String, nebo doslovná serverová věta prvního správce.

**Postup:** 404 větví podle household hintu. 403 ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře nejdřív vezme `serverMessageFrom(data)`; pokud jde o větu prvního správce podle [`jeVetaPrvnihoSpravce`](#symbol-9caadc7de3820c87), vrátí ji beze změny bez ohledu na hint a kód. Jinak s hintem volí podle kódu `vr1ChybaKodNeplatny` nebo `vr1ChybaBezKodu`, bez hintu serverovou větu, případně `registerFailed`. Starší APK 1.41.0+55 serverovou větu před hintem nezkoumá. 422 rozpozná invite field, 429 limit, ostatní serverMessage/fallback.

**Účinky:** Bez IO; může vrátit serverovou větu.

**Chyby a meze:** Hint může být stale a detektor invite fieldu neurčuje přesný důvod; syrový kód necituje. Serverová věta prvního správce je česká i v jiném jazyce telefonu.

**Souvislosti:** _submit a statické testy. Jedna zachycená Dio odpověď. [Výběr textu podle verze aplikace](../../technika/registrace-reset-hlasky.md#r2-registracni-brany).

<a id="_registerpagestate_chybazvacihokodu"></a>

<a id="symbol-dc8421abc214cd2a"></a>
### `_chybaZvacihoKodu`

**ID:** `SYMBOL-dc8421abc214cd2a` · **Druh:** `bool` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:96–106`

```dart
bool _chybaZvacihoKodu(dynamic data)
```

Rozpozná validační strukturu odkazující na invite_code.

**Vstupy:** Dynamic response data.

**Výstup:** bool.

**Postup:** Vyžaduje Map; kontroluje field přesnou shodou nebo detail list s loc obsahujícím invite_code.

**Účinky:** Čistá funkce.

**Chyby a meze:** Nekontroluje status, type ani max_length; libovolný odpovídající loc je true.

**Souvislosti:** textChybyRegistrace. Jedno vyhodnocení 422 větve.

<a id="_registerpagestate_chybazvacihokoduany1"></a>

<a id="symbol-82372fbebbe398b2"></a>
### `_chybaZvacihoKodu.@any:1`

**ID:** `SYMBOL-82372fbebbe398b2` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:101–105`

```dart
(dynamic d)
```

Prověří jeden prvek detail listu.

**Vstupy:** Dynamic d.

**Výstup:** bool.

**Postup:** Jen Map s List loc obsahujícím invite_code vrací true.

**Účinky:** Čistá callback funkce.

**Chyby a meze:** Jiné tvary tiše false.

**Souvislosti:** List.any v _chybaZvacihoKodu. Do první true nebo konce seznamu.

<a id="symbol-12e9c45581ea53df"></a>
### `NabidkaServeruZOdkazu`

**ID:** `SYMBOL-12e9c45581ea53df` · **Druh:** `enum` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:109–118`

```dart
enum NabidkaServeruZOdkazu
```

Pojmenuje žádnou, neplatnou nebo jinou adresu serveru.

**Vstupy:** Výsledek porovnání URI server parametru.

**Výstup:** Enum pro registrační UI.

**Postup:** Deklaruje zadna/neplatna/jiny.

**Účinky:** Bez IO.

**Chyby a meze:** Neříká nic o dostupnosti serveru nebo auth stavu.

**Souvislosti:** nabidkaServeru a server card. Snímek aktuálního odkazu/nastaveného originu.

<a id="symbol-319a719ffd3a2564"></a>
### `nabidkaServeru`

**ID:** `SYMBOL-319a719ffd3a2564` · **Druh:** `NabidkaServeruZOdkazu` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:121–129`

```dart
NabidkaServeruZOdkazu nabidkaServeru(String? zOdkazu, String? nastaveny)
```

Porovná server parametr s nastaveným originem.

**Vstupy:** Nullable raw server a nullable current origin.

**Výstup:** NabidkaServeruZOdkazu.

**Postup:** Prázdný je zadna; normalizace null neplatna; přesná shoda zadna; jinak jiny.

**Účinky:** Čistá normalizace.

**Chyby a meze:** Předpokládá, že nastaveny už je kanonický; síť ani GlucoBite identitu neověřuje.

**Souvislosti:** initState, didUpdateWidget a testy. Při přijetí/změně odkazu.

<a id="symbol-538d900b6cc40297"></a>
### `_RegisterPageState.initState`

**ID:** `SYMBOL-538d900b6cc40297` · **Druh:** `void` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:189–195`

```dart
void initState()
```

Předvyplní kód a připraví nabídku serveru.

**Vstupy:** Widget parametry a ServerConfig.origin.

**Výstup:** void.

**Postup:** Vyčistí kód, vypočte nabídku a pro jiný server asynchronně zjišťuje auth.

**Účinky:** Mění controllery/state a může zahájit auth read.

**Chyby a meze:** Nečeká na _zjistiPrihlaseni.

**Souvislosti:** Flutter mount. Jednou při vytvoření stránky.

<a id="symbol-e5018b024804e813"></a>
### `_RegisterPageState.didUpdateWidget`

**ID:** `SYMBOL-e5018b024804e813` · **Druh:** `void` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:200–211`

```dart
void didUpdateWidget(covariant RegisterPage oldWidget)
```

Převezme druhý odkaz do již otevřené registrace.

**Vstupy:** Starý a nový RegisterPage.

**Výstup:** void.

**Postup:** Změněný non-null kód předvyplní; změněný server přepočte nabídku, smaže zprávu a případně znovu zjišťuje auth.

**Účinky:** Mění controller/state a může spustit auth read.

**Chyby a meze:** Null nový kód starý text nevymaže; souběžná auth futures nejsou verzovaná.

**Souvislosti:** Flutter update widgetu. Při změně konfigurace stejného state.

<a id="symbol-358deb23373dd10e"></a>
### `_RegisterPageState._zjistiPrihlaseni`

**ID:** `SYMBOL-358deb23373dd10e` · **Druh:** `Future<void>` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:213–227`

```dart
Future<void> _zjistiPrihlaseni()
```

Zjistí, zda lze vůbec nabídnout přepnutí serveru.

**Vstupy:** Injected callback nebo AuthRepository DI.

**Výstup:** Future void.

**Postup:** Použije injection; při výjimce nastaví true fail-closed; mounted uloží bool.

**Účinky:** Čte auth stav a setState.

**Chyby a meze:** Chybějící repo výraz vyhodnotí false bez await; catch brání nabídce.

**Souvislosti:** initState/didUpdateWidget. Jeden async auth probe pro jiný server.

<a id="symbol-db3b4937fed2c6a6"></a>
### `_RegisterPageState._pocitejNeodeslane`

**ID:** `SYMBOL-db3b4937fed2c6a6` · **Druh:** `Future<PocetNeodeslanych>` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:229–232`

```dart
Future<PocetNeodeslanych> _pocitejNeodeslane()
```

Adaptuje DI databázi pro ochranu zmenServer.

**Vstupy:** Registrace AppDatabase v getIt.

**Výstup:** Future PocetNeodeslanych.

**Postup:** Chybějící AppDatabase vrátí nic, jinak deleguje počítání.

**Účinky:** Může číst lokální DB přes DAO.

**Chyby a meze:** Chybějící DI je fail-open nula; vlastní chybu count dál řeší zmenServer.

**Souvislosti:** _prepnoutServer → zmenServer. Jeden pre-switch count.

<a id="symbol-057738215ed49ee3"></a>
### `_RegisterPageState._prepnoutServer`

**ID:** `SYMBOL-057738215ed49ee3` · **Druh:** `Future<void>` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:236–295`

```dart
Future<void> _prepnoutServer()
```

Po potvrzení provede existující bezpečný tok změny originu.

**Vstupy:** serverZOdkazu, UI context a injected/produkční switch.

**Výstup:** Future void.

**Postup:** Normalizuje, zobrazí confirm, nastaví busy, volá injected nebo zmenServer, catch mapuje nedostupný a výsledek lokalizuje.

**Účinky:** Může změnit uložený server, číst lokální count a přestavět UI.

**Chyby a meze:** Sám znovu neověří _prihlaseno; UI tlačítko je gate. Chybějící DB callback vrací nulu.

**Souvislosti:** Server card tlačítko. Jeden potvrzený switch pokus.

<a id="symbol-01bb2a7abc4afcdd"></a>
### `_RegisterPageState._prepnoutServer.@builder:1`

**ID:** `SYMBOL-01bb2a7abc4afcdd` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:242–256`

```dart
(BuildContext ctx)
```

Sestaví potvrzení cílového serveru.

**Vstupy:** Dialog context, cil a l10n.

**Výstup:** AlertDialog.

**Postup:** Nabídne cancel=false a confirm=true.

**Účinky:** Modální UI.

**Chyby a meze:** Neprovádí ověření serveru; to následuje po true.

**Souvislosti:** showDialog v _prepnoutServer. Po dobu potvrzení.

<a id="symbol-759277caf6d8c737"></a>
### `_RegisterPageState._prepnoutServer.@onPressed:1`

**ID:** `SYMBOL-759277caf6d8c737` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:247–247`

```dart
()
```

Odmítne změnu serveru.

**Vstupy:** Navigator dialogu.

**Výstup:** void.

**Postup:** Popne false.

**Účinky:** Zavře dialog.

**Chyby a meze:** Nemění server.

**Souvislosti:** Cancel tlačítko. Jeden stisk.

<a id="symbol-7e410e25ca8315c6"></a>
### `_RegisterPageState._prepnoutServer.@onPressed:2`

**ID:** `SYMBOL-7e410e25ca8315c6` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:252–252`

```dart
()
```

Potvrdí pokračování ke kontrolám serveru.

**Vstupy:** Navigator dialogu.

**Výstup:** void.

**Postup:** Popne true.

**Účinky:** Zavře dialog a dovolí navazující tok.

**Chyby a meze:** Samo server nemění ani neověří.

**Souvislosti:** Confirm tlačítko. Jeden stisk.

<a id="symbol-1e3cf80046409dfd"></a>
### `_RegisterPageState._kartaServeru`

**ID:** `SYMBOL-1e3cf80046409dfd` · **Druh:** `Widget` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:297–361`

```dart
Widget _kartaServeru(BuildContext context, AppLocalizations l10n)
```

Vysvětlí server z odkazu a případně nabídne ruční přepnutí.

**Vstupy:** Nabídka, auth probe, busy/loading a server message.

**Výstup:** Widget.

**Postup:** Pro neplatný ukáže ignorování; pro jiný ukáže current/target, auth true vysvětlení, auth false tlačítko; přidá výsledek.

**Účinky:** Vytváří switch action.

**Chyby a meze:** Při auth null není tlačítko ani explicitní loading; route registrace dál míří na current origin.

**Souvislosti:** RegisterPage.build. Každý rebuild registrační stránky.
<a id="symbol-b490d666a8ad3c02"></a>
### `RegisterPage`

**ID:** `SYMBOL-b490d666a8ad3c02` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:142–167`

```dart
class RegisterPage extends StatefulWidget
```

Registrační stránka nyní přijímá nullable `kodPozvanky`, `serverZOdkazu` a dvě injectable hranice pro zjištění přihlášení a změnu serveru. Kód se předvyplní, server pouze vytvoří nabídku; žádný parametr sám origin nezmění. Úspěch registrace nevytváří login session.

<a id="symbol-166d915728dfabcd"></a>
### `RegisterPage.new`

**ID:** `SYMBOL-166d915728dfabcd` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:143–149`

```dart
const RegisterPage({super.key, this.kodPozvanky, this.serverZOdkazu, this.jePrihlaseno, this.zmenServerFn})
```

Všechny čtyři nové argumenty jsou nepovinné. Null callbacky použijí produkční AuthRepository a `zmenServer`; injected varianty slouží úzkému testování. Konstruktor nevaliduje kód ani adresu.

<a id="symbol-b14a8342253645ae"></a>
### `RegisterPage.createState`

**ID:** `SYMBOL-b14a8342253645ae` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:165–166`

Vrací `_RegisterPageState`, který vedle formuláře drží nabídku serveru a async auth probe.

<a id="symbol-a8f0a700a304cf59"></a>
### `_RegisterPageState`

**ID:** `SYMBOL-a8f0a700a304cf59` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:169–599`

Drží čtyři controllery, loading/error/success a nově `_nabidka`, nullable `_prihlaseno`, `_prepinam` a `_serverZprava`. Neznámý nebo chybový auth stav neukáže tlačítko přepnutí. Formulář však zůstává dostupný na současném originu.

<a id="symbol-1fd537cede4f17be"></a>
### `_RegisterPageState._submit`

**ID:** `SYMBOL-1fd537cede4f17be` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:363–403`

```dart
Future<void> _submit()
```

Po validaci odešle email po trim, heslo beze změny a vyčištěný kód. Úspěch předvyplní login e-mail a ukáže potvrzení bez tokenu. Dio chybu předá `textChybyRegistrace`: 403/404 se vykládají podle household hintu a přítomnosti kódu, 422 rozlišuje invite field, 429 limit. Hint mění text, nikoli serverovou autoritu. Metoda stále nemá vlastní busy guard ani timeout.

<a id="symbol-cf25804fc4353016"></a>
### `_RegisterPageState._submit.@setState:1`

**ID:** `SYMBOL-cf25804fc4353016` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:366–369`

```dart
()
```

Zahájí čekání registračního formuláře a smaže starou chybu.

**Vstupy, výsledek, účinky a meze:** Nastaví loading=true/error=null po validate. Nezamezí dalšímu vyvolání z klávesnice.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-96917e72aace81bf"></a>
### `_RegisterPageState._submit.@setState:2`

**ID:** `SYMBOL-96917e72aace81bf` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:382`

```dart
()
```

Přepne registraci na potvrzovací obrazovku.

**Vstupy, výsledek, účinky a meze:** Nastaví success=true po dokončení AuthApi a jen u mounted. Potvrzuje klientský úspěch požadavku, nikoli nové založení dosud neexistujícího e-mailu.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-c34ccb61c608984a"></a>
### `_RegisterPageState._submit.@setState:3`

**ID:** `SYMBOL-c34ccb61c608984a` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:395`

```dart
()
```

Zobrazí zvolený popis Dio chyby registrace.

**Vstupy, výsledek, účinky a meze:** Error=message připravené prioritou 404 → pole invite_code → obecný parser/fallback. Okolní catch kontroluje mounted.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-2bc56e55a00d3b69"></a>
### `_RegisterPageState._submit.@setState:4`

**ID:** `SYMBOL-2bc56e55a00d3b69` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:398`

```dart
()
```

Zobrazí obecné selhání registrace při jiné výjimce.

**Vstupy, výsledek, účinky a meze:** Používá lokalizované registerFailed místo syrového textu výjimky; pouze u mounted.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-ed7c9e00dd26112a"></a>
### `_RegisterPageState._submit.@setState:5`

**ID:** `SYMBOL-ed7c9e00dd26112a` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:401`

```dart
()
```

Ukončí čekání registračního formuláře.

**Vstupy, výsledek, účinky a meze:** Finally nastaví loading=false u mounted. Při souběhu nepočítá zbývající běžící pokusy.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-eb7d6a8ecd4a832a"></a>
<a id="symbol-338fe24e31a5f4a6"></a>
Současnou logiku registrace popisují [normalizace kódu](#symbol-dc8421abc214cd2a) a její navazující obsluha.

<a id="symbol-75831722c0666538"></a>
### `_RegisterPageState.dispose`

**ID:** `SYMBOL-75831722c0666538` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:406–412`

Uvolní email, password, confirm a invite controllery. Async auth/switch/register futures neruší; jejich UI zápisy používají mounted kontroly.

<a id="symbol-17173a16848956d0"></a>
### `_RegisterPageState.build`

**ID:** `SYMBOL-17173a16848956d0` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:415–598`

Sestaví success obrazovku nebo formulář. Před pole vloží `_kartaServeru`; label/helper kódu volí podle `ServerConfig.moduly.value.pozvankyDomacnosti == true`. Validátory e-mailu, hesel a délky kódu zůstávají; pole kódu je klientsky nepovinné. Server určuje first-admin, veřejnou, studijní nebo household větev. Dokončení pole kódu dál volá `_submit` i bez samostatného busy guardu.

<a id="symbol-912e5102fda8481a"></a>
### `_RegisterPageState.build.@onPressed:1`

**ID:** `SYMBOL-912e5102fda8481a` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:450`

```dart
()
```

Přejde z potvrzení na přihlášení.

**Vstupy, výsledek, účinky a meze:** Context.go(/login), bez automatického přihlášení; e-mail už byl vložen do jednorázové schránky.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-56f041d8df666a79"></a>
### `_RegisterPageState.build.@validator:1`

**ID:** `SYMBOL-56f041d8df666a79` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:489–498`

```dart
(v)
```

Zkontroluje základní podobu registračního e-mailu.

**Vstupy, výsledek, účinky a meze:** Null či trim prázdno vrací fieldRequired; pak vyžaduje přítomnost @ a tečky kdekoli. Například @. projde; plnou platnost posoudí server. Vstupní kontrolér nemění.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-330048fc70a1eb45"></a>
### `_RegisterPageState.build.@validator:2`

**ID:** `SYMBOL-330048fc70a1eb45` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:510–516`

```dart
(v)
```

Vyžádá neprázdné registrační heslo nejméně osmi jednotek délky String.

**Vstupy, výsledek, účinky a meze:** Heslo netrimuje, neomezuje maximum ani běžná hesla. Osm mezer či 129 znaků tímto krokem projde; autoritou zbývá serverová politika.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-46e53eb65549fa5b"></a>
### `_RegisterPageState.build.@validator:3`

**ID:** `SYMBOL-46e53eb65549fa5b` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:527–532`

```dart
(v)
```

Porovná potvrzení s heslem přesnou rovností.

**Vstupy, výsledek, účinky a meze:** Vstup v musí být shodný s _passwordCtrl.text; jinak resetPasswordMismatch. Samostatnou neprázdnost řeší heslové pole.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-3f1e96afc2b090f7"></a>
### `_RegisterPageState.build.@validator:4`

**ID:** `SYMBOL-3f1e96afc2b090f7` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:556–559`

```dart
(v)
```

Odmítne zvací kód delší než 64 po vyčištění.

**Vstupy, výsledek, účinky a meze:** Null bere jako prázdno a to projde. Délku měří na výsledku vycistitZvaciKod, při překročení vrátí lokalizovanou radu vložit samotný kód. Neověřuje 16znakový formát, existenci ani spotřebování.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-ea0a445947af5b98"></a>
### `_RegisterPageState.build.@onFieldSubmitted:1`

**ID:** `SYMBOL-ea0a445947af5b98` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:560`

```dart
(_)
```

Odešle registraci při dokončení pole zvacího kódu.

**Vstupy, výsledek, účinky a meze:** Ignoruje předaný text, bez podmínky loading volá _submit; ani tato metoda nemá vlastní guard.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-8b7e7f4cfc31808b"></a>
### `_RegisterPageState.build.@callback:1`

**ID:** `SYMBOL-8b7e7f4cfc31808b` · **Umístění:** `mobile/lib/presentation/pages/auth/register_page.dart:588`

```dart
()
```

Vrátí se z neodeslaného formuláře na login.

**Vstupy, výsledek, účinky a meze:** Context.go(/login); callback se tlačítku při loading nepředá. Data formuláře tím nevytvářejí účet.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

## Modul `mobile/lib/presentation/pages/auth/reset_password_page.dart`

<a id="symbol-58c4078d9725b73e"></a>
### `vytahniKodObnovy`

**ID:** `SYMBOL-58c4078d9725b73e` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:10`

```dart
String? vytahniKodObnovy(String? vstup)
```

Z ručně vloženého textu vytáhne kód obnovy hesla.

**Vstupy, výsledek, účinky a meze:** Vstupy: Nullable text z pole kódu. Výsledek: Kód, nebo null při prázdném výsledku. Postup: Odstraní všechny bílé znaky (i uprostřed). Obsahuje-li token=, zkusí Uri.tryParse a queryParameters['token']; jinak vezme text za token= do prvního &. Bez token= vrátí celý text bez mezer. Účinky: Žádné. Chyby a meze: Neověřuje délku ani znaky kódu; platnost určí až server. Volající: Validátor pole kódu a _submit v ResetPasswordPage. Životnost: Čistá funkce.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-79ed4b052648be02"></a>
### `ResetPasswordPage`

**ID:** `SYMBOL-79ed4b052648be02` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:35`

```dart
class ResetPasswordPage
```

Nabízí nové heslo k tokenu předanému obnovovacím odkazem.

**Vstupy, výsledek, účinky a meze:** StatefulWidget přijímá nullable token. AppRouter jej bere z queryParameters[token] veřejné routy /reset-password; tato stránka token neověřuje před zobrazením. Platnost a spotřebování určuje server.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Tělo třídy beze změny; nad třídu přibyl doc komentář R2, proto se rozsah záznamu rozšířil. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-f0cccaccda4bfd73"></a>
### `ResetPasswordPage.new`

**ID:** `SYMBOL-f0cccaccda4bfd73` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:43`

```dart
const ResetPasswordPage({super.key, this.token})
```

Převezme token obnovy a volitelný klíč widgetu.

**Vstupy, výsledek, účinky a meze:** Token může být null a v konstruktoru se netrimuje ani nevaliduje. Chyba absence se objeví až při odeslání platného formuláře.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-6458fe78134e37e4"></a>
### `ResetPasswordPage.createState`

**ID:** `SYMBOL-6458fe78134e37e4` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:45`

```dart
State<ResetPasswordPage> createState()
```

Vytvoří stav nového hesla a jeho potvrzení.

**Vstupy, výsledek, účinky a meze:** Bez vstupů vrací _ResetPasswordPageState s vlastními kontroléry; neprovádí dotaz na token.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-b9352bed5fcb193e"></a>
### `_ResetPasswordPageState`

**ID:** `SYMBOL-b9352bed5fcb193e` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:49`

```dart
class _ResetPasswordPageState
```

Řídí formulář resetu a jeho úspěšný/chybový stav.

**Vstupy, výsledek, účinky a meze:** Vlastní formKey, password/confirm kontroléry, loading/error/success. Používá běžný ApiClient z DI. Nevytváří přihlášení ani nový reset token.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Navíc kontrolér _kodCtrl a getter _rucniKod: bez tokenu z odkazu obrazovka nabídne pole pro ruční zadání kódu (R2 „Mám kód“). V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-9bb2c641853129d9"></a>
### `_ResetPasswordPageState._submit`

**ID:** `SYMBOL-9bb2c641853129d9` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:58`

```dart
Future<void> _submit()
```

Odešle nové heslo se stávajícím tokenem a zpracuje Dio odpověď.

**Vstupy, výsledek, účinky a meze:** Validate formuláře předchází kontrole tokenu; null/empty token nastaví invalidToken bez HTTP, samotné mezery projdou. POST resetPasswordPath dostane přesné token a new_password. Úspěch nastaví success u mounted. Dio detail.toString nebo generic fallback; message pole společného parseru nepoužije. Jiná výjimka propaguje, finally u mounted vypne loading. Vlastní zámek/timeout chybí, běžné tlačítko je při loading disabled.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Po validaci formuláře vezme kód z pole (vytahniKodObnovy) v ručním režimu, jinak token z odkazu. 400 se slovy „has expired“ ukáže resetPasswordCodeExpired; jiná 400 v ručním režimu resetPasswordCodeInvalid, z odkazu resetPasswordInvalidToken; jiná chyba s detail zobrazí text serveru (např. 422 pravidla hesla); bez detail resetPasswordFailed. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-b7ae412ace5bd1e4"></a>
### `_ResetPasswordPageState._submit.@setState:1`

**ID:** `SYMBOL-b7ae412ace5bd1e4` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:66`

```dart
()
```

Oznámí chybějící token před odesláním resetu.

**Vstupy, výsledek, účinky a meze:** Nastaví lokalizované resetPasswordInvalidToken pro null/empty. Nevypovídá o ověření expirace serverem; tento případ na server vůbec nešel.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-44300f137b312b58"></a>
### `_ResetPasswordPageState._submit.@setState:2`

**ID:** `SYMBOL-44300f137b312b58` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:70`

```dart
()
```

Zahájí čekání resetu a vyčistí starou chybu.

**Vstupy, výsledek, účinky a meze:** Loading=true/error=null, až po validaci hesla a nepřítomnosti prázdného tokenu.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-9eb47dc73477cb3c"></a>
### `_ResetPasswordPageState._submit.@setState:3`

**ID:** `SYMBOL-9eb47dc73477cb3c` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:84`

```dart
()
```

Zobrazí úspěšné dokončení resetovacího požadavku.

**Vstupy, výsledek, účinky a meze:** Success=true pouze u mounted; automatické přihlášení neprovádí.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-801584428d7844f4"></a>
### `_ResetPasswordPageState._submit.@setState:4`

**ID:** `SYMBOL-801584428d7844f4` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:105`

```dart
()
```

Zobrazí text detailu Dio chyby resetu nebo obecný fallback.

**Vstupy, výsledek, účinky a meze:** Okolní metoda ověřuje mounted. Null detail se může stát textem null; backendová message bez detail se zde nepřevezme.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-687c6bae78d749d8"></a>
### `_ResetPasswordPageState._submit.@setState:5`

**ID:** `SYMBOL-687c6bae78d749d8` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:107`

```dart
()
```

Vypne čekání po dokončení nebo chybě resetu.

**Vstupy, výsledek, účinky a meze:** Finally u mounted nastaví loading=false i když ne-Dio výjimka odchází ven bez uživatelského error.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-ef11fb8e1a369b05"></a>
### `_ResetPasswordPageState._rucniKod`

**ID:** `SYMBOL-ef11fb8e1a369b05` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:111`

```dart
bool get _rucniKod => widget.token == null || widget.token!.trim().isEmpty;
```

Rozhodne, zda obrazovka čeká ruční zadání kódu.

**Vstupy, výsledek, účinky a meze:** Vstupy: widget.token. Výsledek: True, je-li token null nebo po trim prázdný. Postup: widget.token == null || widget.token!.trim().isEmpty. Účinky: Žádné. Chyby a meze: Token složený jen z mezer nyní znamená ruční režim. Volající: _submit a build. Životnost: Konstantní po dobu života widgetu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-16b532e7dfacf943"></a>
### `_ResetPasswordPageState.dispose`

**ID:** `SYMBOL-16b532e7dfacf943` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:114`

```dart
void dispose()
```

Uvolní oba textové kontroléry resetu.

**Vstupy, výsledek, účinky a meze:** Password/confirm dispose a super; právě běžící požadavek neruší.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Uvolní navíc kontrolér kódu. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-7492079dd3bb3452"></a>
### `_ResetPasswordPageState.build`

**ID:** `SYMBOL-7492079dd3bb3452` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:122`

```dart
Widget build(BuildContext context)
```

Zobrazí dvě heslová pole nebo potvrzení dokončení.

**Vstupy, výsledek, účinky a meze:** Neúspěšný stav nabízí nové heslo, shodné potvrzení, případný error a odeslání vypnuté při loading. Success zobrazí potvrzení a Přihlásit se. K tokenu nemá uživatelské editační pole.

**Repozitář a postavená APK (B4, 11. 11. 2026):** V ručním režimu ukáže jiný úvodní text (resetPasswordCodeDesc) a nad hesly pole Kód pro obnovu hesla (key reset_kod_pole, bez autokorekce, 1–3 řádky, nápověda o vložení celého odkazu). V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-77aa9afc185bd35a"></a>
### `_ResetPasswordPageState.build.@onPressed:1`

**ID:** `SYMBOL-77aa9afc185bd35a` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:148`

```dart
()
```

Přejde z úspěšného resetu na login.

**Vstupy, výsledek, účinky a meze:** Context.go(/login); nenastavuje token ani login credentials a neprovádí automatický login.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-0ec3081ecc50f877"></a>
### `_ResetPasswordPageState.build.@validator:1`

**ID:** `SYMBOL-0ec3081ecc50f877` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:193`

```dart
(v)
```

Vyžádá vyplněný kód obnovy v ručním režimu.

**Vstupy, výsledek, účinky a meze:** Validátor pole **Kód pro obnovu hesla** (jen bez tokenu z odkazu). Prázdný výsledek `vytahniKodObnovy` vrátí `fieldRequired`, jinak null. Délku, znaky ani platnost kódu neověřuje; rozhodne server. Ve vydaném APK 1.44.0+58 a v base `96698914b` neslo toto ID validátor nového hesla; ten má nyní `@validator:2` (FIND-D3-986). V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-1d740c2e54e2a0bf"></a>
### `_ResetPasswordPageState.build.@validator:2`

**ID:** `SYMBOL-1d740c2e54e2a0bf` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:206`

```dart
(v)
```

Vyžádá nové heslo nejméně osmi jednotek délky String.

**Vstupy, výsledek, účinky a meze:** Null/empty je povinné pole, kratší než 8 má resetPasswordMinLength. Netestuje maximum, blocklist ani mezerové heslo; plná pravidla má server. Tělo je shodné s dřívějším `@validator:1`. Ve vydaném APK 1.44.0+58 neslo toto ID validátor potvrzení; ten má nyní `@validator:3` (FIND-D3-986). V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).

<a id="symbol-ea0a8358bb1bf793"></a>
### `_ResetPasswordPageState.build.@validator:3`

**ID:** `SYMBOL-ea0a8358bb1bf793` · **Umístění:** `mobile/lib/presentation/pages/auth/reset_password_page.dart:237`

```dart
(v)
```

Ověří shodu potvrzení s novým heslem.

**Vstupy, výsledek, účinky a meze:** Vstupy: Text potvrzení. Výsledek: resetPasswordMismatch, nebo null. Postup: Porovná v s _passwordCtrl.text bez trim. Účinky: Žádné. Chyby a meze: Potvrzení se na server neposílá. Volající: Pole Potvrdit heslo. Životnost: Tělo shodné s dřívějším @validator:2 (base 96698914b, vydané APK 1.44.0+58).

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 (u majitele 12.–16. 11. 2026) a v novějších, včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026.

**Souvislosti:** [Registrace, reset a výklad chyb](../../technika/registrace-reset-hlasky.md).
