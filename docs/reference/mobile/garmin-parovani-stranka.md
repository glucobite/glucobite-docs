# Telefonní stránka párování Garminu: reference

[Uživatelský postup](../../uzivatel/garmin-parovani.md) · [Technický tok](../../technika/garmin-parovani-mobil.md) · [Modely Garmin/Health Connect](garmin-hc-modely.md)

Tato reference jednotlivě popisuje všech 48 původních definic stránky a 11 ručně doplněných polí. Stabilní ID pocházejí z již úspěšného AST stejného zdrojového snímku; nový parser se nespouštěl. Každý význam byl doplněn čtením celého současného zdroje. Callbacky mají stálé role podle skutečné akce. Samotná kontrola dokumentace neprovedla telefonní průchod, HTTP ani párování. [Vydání a druhy důkazů](../../zmeny/vydani.md).

## Jednotlivé definice

<a id="symbol-ca6246e395784423"></a>
### `garminPosledniKontaktText`

**ID:** `SYMBOL-ca6246e395784423` · **Druh:** function · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:46–68`

```dart
String garminPosledniKontaktText(DateTime? seen, DateTime now)
```

**Účel:** Převede poslední známý kontakt zařízení na srozumitelnou českou větu.

**Vstupy:** seen je DateTime? posledního kontaktu; now je DateTime pro porovnání. Časy nejsou měření CGM a výsledný věk je v minutách, hodinách nebo dnech.

**Výstup:** String: vlastní věta pro null, právě teď, celé minuty, celé hodiny nebo celé dny.

**Postup:** Null vrátí „Zatím se neozvalo“. Záporný rozdíl nebo méně než jedna celá minuta dá „právě teď“. Pod 60 minut vypíše inMinutes, pod 24 hodin inHours, jinak inDays.

**Vedlejší účinky:** Žádná síť, úložiště ani změna vstupů; pouze nový text.

**Chyby a meze:** Budoucí čas se zobrazí jako právě teď. Funkce neměří čerstvost zdravotních dat, neřeší české skloňování dnů ani chybu serverového času. Server navíc aktualizaci kontaktu omezuje: touch_last_seen mění dosud null údaj nebo čas přísně starší než nyní minus 1 hodina; při přesné hodinové rovnosti jej nepřepíše. Chybu zápisu pohltí. Popisek proto může zůstávat starší i při další komunikaci.

**Volající a návaznosti:** _lastSeenLabel jej volá pro řádek zařízení. Navazuje na lastSeenAt modelu GarminDevice a pravidlo CALC-GARMIN-MOBILE-LAST-CONTACT.

**Čas a souběh:** Synchronní výpočet pro předané now; sám nespouští časovač ani automatické překreslování.

<a id="symbol-7b665dc86177cb9a"></a>
### `GarminPairCodeInputFormatter`

**ID:** `SYMBOL-7b665dc86177cb9a` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:70–99`

```dart
class GarminPairCodeInputFormatter extends TextInputFormatter
```

**Účel:** Definuje jednotný formát psaní osmiznakového kódu z hodinek.

**Vstupy:** TextEditingValue z editace TextField; vlastní nastavení nemá.

**Výstup:** Typ TextInputFormatter s const konstruktorem a implementací formatEditUpdate.

**Postup:** Veškerou normalizaci svěřuje existujícím sanitizeGarminPairCode a formatGarminPairCode; nová hodnota výběru stojí na konci.

**Vedlejší účinky:** Vlastní instance nic neukládá; úpravu textového pole provede Flutter po vrácení hodnoty.

**Chyby a meze:** Není serverovou validací kódu ani kontrolou expirace. Nepřenáší původní composing rozsah a výběr kurzoru.

**Volající a návaznosti:** _codeCard jej registruje v inputFormatters. Klientské helpery drží abecedu a délku.

**Čas a souběh:** Nemá asynchronní práci ani vlastní čas; každá editace se zpracuje samostatně.

<a id="symbol-72941fcba5455b53"></a>
### `GarminPairCodeInputFormatter.new`

**ID:** `SYMBOL-72941fcba5455b53` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:84–84`

```dart
const GarminPairCodeInputFormatter()
```

**Účel:** Vytvoří bezstavový formátovač pro pole párovacího kódu.

**Vstupy:** Bez argumentů a závislostí předávaných uživatelem.

**Výstup:** Const GarminPairCodeInputFormatter.

**Postup:** Pouze zkonstruuje typ; samotný text zpracovává až formatEditUpdate.

**Vedlejší účinky:** Žádné vstupy/výstupy souborů, síť ani přístup k účtu.

**Chyby a meze:** Konstruktor neověřuje obsah budoucí editace nebo připojení hodinek.

**Volající a návaznosti:** Const seznam inputFormatters v _codeCard.

**Čas a souběh:** Synchronní konstrukce bez mutable stavu.

<a id="symbol-71a69db0b8b6f1a5"></a>
### `GarminPairCodeInputFormatter.formatEditUpdate`

**ID:** `SYMBOL-71a69db0b8b6f1a5` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:86–98`

```dart
TextEditingValue formatEditUpdate(
    TextEditingValue oldValue,
    TextEditingValue newValue,
  )
```

**Účel:** Přestaví právě editovaný obsah pole do povoleného tvaru kódu.

**Vstupy:** oldValue a newValue jsou TextEditingValue; obsah oldValue se ignoruje. Z nového textu se použije pouze řetězec.

**Výstup:** TextEditingValue s očištěným a seskupeným textem a collapsed výběrem na formatted.length.

**Postup:** Nejdřív sanitizeGarminPairCode, pak formatGarminPairCode, nakonec nový TextEditingValue. Znaky mimo abecedu se vypustí, počet přijatých je omezen na osm.

**Vedlejší účinky:** Sama metoda jen vrací hodnotu; framework jí nahradí viditelný text. Do sítě nic neposílá.

**Chyby a meze:** Neupozorňuje na jednotlivé vypuštěné znaky. Přepis uprostřed přesune kurzor na konec a nový composing má výchozí prázdný rozsah.

**Volající a návaznosti:** Flutter TextField přes GarminPairCodeInputFormatter v _codeCard; sanitizační helper je v REST klientu.

**Čas a souběh:** Synchronní při editaci; nepočítá platnost nebo dobu čekání.

<a id="symbol-9db2cab9b8e56400"></a>
### `GarminPairPage`

**ID:** `SYMBOL-9db2cab9b8e56400` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:101–117`

```dart
class GarminPairPage extends StatefulWidget
```

**Účel:** Představuje telefonní obrazovku opsání kódu a odvolání evidovaných zařízení.

**Vstupy:** Volitelný widget key, testovací GarminPairApiClient? api a DateTime Function()? clock.

**Výstup:** StatefulWidget; měnitelný stav žije v _GarminPairPageState, nikoli v této immutable deklaraci.

**Postup:** Uchovává volitelné závislosti a createState vytvoří vlastní řízení. Z běžné route se instancuje bez testovacích náhrad.

**Vedlejší účinky:** Samotná deklarace ani konstruktor neprovádějí HTTP; inicializovaný State načítá zařízení.

**Chyby a meze:** Existence widgetu neinstaluje hodinkovou aplikaci. Dostupnost vyžaduje route, přihlášení a síť pro serverové kroky.

**Volající a návaznosti:** AppRouter builder /garmin-pair; HealthHubPage má přímý řádek a připojovací route zdroje Garmin.

**Čas a souběh:** Životní cyklus State je spravovaný Flutterem; widget nemá timer ani uložení kódu napříč restartem.

<a id="symbol-87c2bbb7091e6cdc"></a>
### `GarminPairPage.new`

**ID:** `SYMBOL-87c2bbb7091e6cdc` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:107–107`

```dart
const GarminPairPage({super.key, this.api, this.clock})
```

**Účel:** Předá volitelné závislosti nové telefonní stránce.

**Vstupy:** super.key, this.api a this.clock; oba vlastní parametry mohou být null.

**Výstup:** Const GarminPairPage s danými immutable poli.

**Postup:** Inicializuje pole; API se teprve později vybere v late final poli State.

**Vedlejší účinky:** Konstruktor nemá síť, DB, storage ani registraci listeneru.

**Chyby a meze:** Null api vyžaduje registrovaný GetIt GarminPairApiClient při prvním použití ve State. Clock se zde nevyhodnocuje.

**Volající a návaznosti:** AppRouter používá const GarminPairPage(); widget test dosazuje mock API a hodiny.

**Čas a souběh:** Synchronní; nevytváří sdílený globální stav.

<a id="symbol-71b0c9ed7f8b0410"></a>
### `GarminPairPage.createState`

**ID:** `SYMBOL-71b0c9ed7f8b0410` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:115–116`

```dart
State<GarminPairPage> createState()
```

**Účel:** Založí oddělený měnitelný stav jedné instance stránky.

**Vstupy:** Implicitně konfigurace GarminPairPage zpřístupněná později jako widget.

**Výstup:** State&lt;GarminPairPage&gt;, konkrétně nová _GarminPairPageState.

**Postup:** Vrátí konstrukci State; inicializaci listeneru a seznamu provede initState.

**Vedlejší účinky:** Vytvoření State alokuje jeho controller a výchozí pole; HTTP začíná až v initState.

**Chyby a meze:** Není obnovením dřívějšího kódu nebo potvrzení. Výjimky životního cyklu nejsou touto metodou zachycované.

**Volající a návaznosti:** Flutter při vložení GarminPairPage do stromu.

**Čas a souběh:** Každý nový State má vlastní pole; žádné periodické úlohy.

<a id="symbol-871ed0c7192bc349"></a>
### `_GarminPairPageState`

**ID:** `SYMBOL-871ed0c7192bc349` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:119–789`

```dart
class _GarminPairPageState extends State<GarminPairPage>
```

**Účel:** Vlastní dočasný vstup, zprávy, seznam zařízení a celý telefonní průchod lookup/dialog/confirm.

**Vstupy:** Widgetové api/clock, TextEditingController, uživatelské události a odpovědi REST klienta.

**Výstup:** State s build, životním cyklem a pomocnými akcemi; účinky jsou síťové požadavky a stavové změny.

**Postup:** Init připojí listener a načte zařízení. Odeslání zachytí kód, provede lookup, vyžádá rozhodnutí a teprve pak confirm. Seznam a odvolání mají samostatné async větve.

**Vedlejší účinky:** GET list, POST lookup/confirm, DELETE zařízení; setState a SnackBar. Stránka sama nezapisuje tokeny ani kód na disk.

**Chyby a meze:** Mounted chrání pozdní setState, nikoli serverovou akci. Chybí celková account-generation a response-order brána; dispose síť neruší.

**Volající a návaznosti:** GarminPairPage.createState; GetIt klient používá sdílený ApiClient/Dio s autentizací. Technický kontext je garmin-parovani-mobil.md.

**Čas a souběh:** Pouze _claiming vylučuje druhý párovací průchod. Refresh a disconnect se mohou překrývat; žádný timer nebo automatický poll stránky.

<a id="symbol-c8cc20431fc3df0a"></a>
### `_GarminPairPageState._now`

**ID:** `SYMBOL-c8cc20431fc3df0a` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:123–123`

```dart
DateTime _now()
```

**Účel:** Získá čas pro místní filtr a věty o posledním kontaktu.

**Vstupy:** Volitelné widget.clock; bez něj systémové DateTime.now.

**Výstup:** DateTime vrácený právě zavolaným zdrojem hodin.

**Postup:** Vybere widget.clock ?? DateTime.now a funkci ihned zavolá.

**Vedlejší účinky:** Pouze čtení hodin nebo vyvolání testovacího callbacku; žádná síť či změna pole.

**Chyby a meze:** Výjimku vlastní vložené clock nezachytává. Nejde o autoritativní čas serverové expirace párovacího kódu.

**Volající a návaznosti:** _devicesCard filtr aktivních zařízení a _deviceRow popisek přes _lastSeenLabel.

**Čas a souběh:** Čte se znovu při každém volání; není jednotným zmrazeným now pro celý seznam a nespouští tikání.

<a id="symbol-8740080ae2e3212d"></a>
### `_GarminPairPageState.initState`

**ID:** `SYMBOL-8740080ae2e3212d` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:147–153`

```dart
void initState()
```

**Účel:** Zahájí pozorování editací a první načtení zařízení.

**Vstupy:** Nově vytvořený State s controllerem a vybraným API klientem.

**Výstup:** void; zaregistrovaný _onCodeChanged a zahájené Future z _loadDevices.

**Postup:** Nejdřív super.initState, poté addListener a zavolání _loadDevices bez await.

**Vedlejší účinky:** Registrace místního listeneru; první GET seznamu a načítací stav.

**Chyby a meze:** Nevlastní catch celé inicializace. Běžné chyby GET zpracuje _loadDevices. Chybějící DI při prvním použití patří mezi konstrukční meze.

**Volající a návaznosti:** Flutter State lifecycle; navazuje na dispose pro odregistraci stejného listeneru.

**Čas a souběh:** Inicializace jednou pro State; seznam se zde pravidelně nepřenačítá.

<a id="symbol-aa9c11e84eda29b0"></a>
### `_GarminPairPageState.dispose`

**ID:** `SYMBOL-aa9c11e84eda29b0` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:155–160`

```dart
void dispose()
```

**Účel:** Uvolní textový controller při zániku telefonní stránky.

**Vstupy:** Stávající _codeCtrl a zaregistrovaný _onCodeChanged.

**Výstup:** void; odregistrovaný listener a disposed controller.

**Postup:** removeListener, controller.dispose, potom super.dispose.

**Vedlejší účinky:** Místní uvolnění UI prostředků; žádné odvolání zařízení nebo změna serverového párování.

**Chyby a meze:** Nevytváří CancelToken a neruší již odeslané HTTP. Pozdní odpovědi dál kontrolují mounted v příslušných akcích.

**Volající a návaznosti:** Flutter při odstranění State ze stromu.

**Čas a souběh:** Synchronní konec UI lifecycle; rozběhnutý serverový commit může doběhnout.

<a id="symbol-96c4c59a9c0adf1e"></a>
### `_GarminPairPageState._onCodeChanged`

**ID:** `SYMBOL-96c4c59a9c0adf1e` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:162–164`

```dart
void _onCodeChanged()
```

**Účel:** Po změně textu požádá o nové vyhodnocení povolení tlačítka.

**Vstupy:** Událost controlleru bez argumentu a implicitní mounted.

**Výstup:** void; případně naplánované překreslení State.

**Postup:** Pokud mounted, zavolá setState s prázdným tělem. Samotná editace textu již proběhla v controlleru.

**Vedlejší účinky:** Pouze invalidace UI; nemaže _claimError, _claimWarning ani _claimSuccess.

**Chyby a meze:** Po unmount nedělá nic. Netvrdí platnost kódu na serveru.

**Volající a návaznosti:** _codeCtrl listener registrovaný v initState; vyvolá jej i clear po potvrzení.

**Čas a souběh:** Synchronní callback; žádné síťové čekání.

<a id="symbol-00973dca00da5c56"></a>
### `_GarminPairPageState._onCodeChanged.@setState:1`

**ID:** `SYMBOL-00973dca00da5c56` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:163–163`

```dart
()
```

**Stálá role:** `garmin.mobile.code.edited.rebuild.`

**Účel:** Prázdným tělem setState vyžádá znovusestavení po editaci kódu.

**Vstupy:** Žádné parametry; text je už změněný v controlleru.

**Výstup:** void bez změny polí v těle.

**Postup:** Tělo je skutečně prázdné. Účinek na build přidává obal setState.

**Vedlejší účinky:** Samo tělo nic nezapisuje; setState naplánuje build.

**Chyby a meze:** Neprovádí dodatečnou validaci ani reset hlášek; mounted ověřuje obal _onCodeChanged.

**Volající a návaznosti:** _onCodeChanged → setState, stálá role garmin.mobile.code.edited.rebuild.

**Čas a souběh:** Synchronní uvnitř setState; žádná closure async práce.

<a id="symbol-67516e8e4046bda6"></a>
### `_GarminPairPageState._bareCode`

**ID:** `SYMBOL-67516e8e4046bda6` · **Druh:** getter · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:168–168`

```dart
String get _bareCode
```

**Účel:** Vrátí normalizovaný obsah vstupu pro kontrolu a odeslání.

**Vstupy:** Aktuální řetězec _codeCtrl.text.

**Výstup:** String povolených nejvýše osmi velkých znaků bez oddělovače.

**Postup:** Deleguje na sanitizeGarminPairCode; nevytváří novou vlastní abecedu.

**Vedlejší účinky:** Pouze čtení controlleru a tvorba řetězce.

**Chyby a meze:** I neúplný nebo neplatný původní text může dát krátký řetězec. Není to ověření serverové existence.

**Volající a návaznosti:** _codeComplete a _submit před zachycením code.

**Čas a souběh:** Synchronní getter čte aktuální text v okamžiku volání.

<a id="symbol-25dfab294f6af5a1"></a>
### `_GarminPairPageState._codeComplete`

**ID:** `SYMBOL-25dfab294f6af5a1` · **Druh:** getter · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:170–170`

```dart
bool get _codeComplete
```

**Účel:** Rozhodne, zda má normalizovaný vstup potřebných osm znaků.

**Vstupy:** _bareCode a konstantní kGarminPairCodeLength z klienta.

**Výstup:** bool true pouze při délce rovné osm.

**Postup:** Porovná length se sdílenou konstantou. Dlouhý text již sanitize ořízl na osm, takže tento getter sám neodmítá původní nadbytečné znaky.

**Vedlejší účinky:** Žádná síť, čas nebo změna stavu.

**Chyby a meze:** True neznamená nepoužitý kód, správné hodinky ani nevypršelou platnost.

**Volající a návaznosti:** _codeCard pro onPressed a _submit pro místní validační bránu; CALC-GARMIN-MOBILE-CLAIM-GATE.

**Čas a souběh:** Synchronní; vstup se posuzuje znovu při stavbě a odeslání.

<a id="symbol-472f83df9e5dd9ca"></a>
### `_GarminPairPageState._submit`

**ID:** `SYMBOL-472f83df9e5dd9ca` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:172–214`

```dart
Future<void> _submit()
```

**Účel:** Provede první telefonní krok párování a předá výsledek do povinného dialogu.

**Vstupy:** Implicitní _claiming, úplnost vstupu, zachycený normalizovaný code a API klient.

**Výstup:** Future&lt;void&gt;; buď místní chyba, chyba lookupu, nebo dokončení _confirmPairing.

**Postup:** Při _claiming ihned skončí. Neúplný vstup označí chybou bez HTTP. Jinak zapne busy, vymaže zprávy, zachytí code a await lookup. Chybu přeloží, po úspěchu a mounted await dialogový průchod.

**Vedlejší účinky:** POST lookup a následně případný confirm přes _confirmPairing; změny hlášek a busy. Lookup nemění vazbu DB párování, ale router používá limity/logy.

**Chyby a meze:** Catch obaluje pouze lookup. Po zániku stránky se UI nemění; není zde celkové finally ani zachycená generace účtu pro celý dialog.

**Volající a návaznosti:** AppButton v _codeCard a onSubmitted textového pole; _confirmPairing je jediný navazující vlastník confirm.

**Čas a souběh:** Busy zahrnuje čekání na člověka. Code se po await znovu nečte z pole; jiné seznamové a odpojovací akce nejsou tímto busy zamčené.

<a id="symbol-99b1b1947ffc4e4e"></a>
### `_GarminPairPageState._submit.@setState:1`

**ID:** `SYMBOL-99b1b1947ffc4e4e` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:175–178`

```dart
()
```

**Stálá role:** `garmin.mobile.code.incomplete.`

**Účel:** Při neúplném kódu zobrazí místní opravu vstupu.

**Vstupy:** Neúplný vstup z _submit, bez parametrů closure.

**Výstup:** void; _claimError obsahuje větu o osmi znacích a _claimSuccess je null.

**Postup:** Zapíše dvě pole; _claimWarning ani _claiming nemění.

**Vedlejší účinky:** UI stav bez serverového pokusu.

**Chyby a meze:** Předchozí warning může zůstat vedle chyby. Úspěšná síťová kontrola zde neproběhla.

**Volající a návaznosti:** _submit větev !_codeComplete, typicky klávesnicové dokončení; garmin.mobile.code.incomplete.

**Čas a souběh:** Synchronní uvnitř setState před jakýmkoli await.

<a id="symbol-52ba75b20fbb586d"></a>
### `_GarminPairPageState._submit.@setState:2`

**ID:** `SYMBOL-52ba75b20fbb586d` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:182–187`

```dart
()
```

**Stálá role:** `garmin.mobile.claim.started.`

**Účel:** Připraví čistý stav nového úplného párovacího pokusu.

**Vstupy:** Úplný kód a předchozí zprávy ve State.

**Výstup:** void; _claiming true a error/warning/success null.

**Postup:** Nastaví busy a v témže synchronním těle odstraní všechny tři dosavadní hlášky.

**Vedlejší účinky:** Změna UI; input a párovací tlačítko budou při sestavení zakázané.

**Chyby a meze:** Není to získání zámku zařízení/účtu ani potvrzení serveru.

**Volající a návaznosti:** _submit před lookup; garmin.mobile.claim.started.

**Čas a souběh:** Synchronní nastavení před síťovým await; překryv druhého _submit zastaví rodičovská brána.

<a id="symbol-07d05fae5e026aee"></a>
### `_GarminPairPageState._submit.@setState:3`

**ID:** `SYMBOL-07d05fae5e026aee` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:202–205`

```dart
()
```

**Stálá role:** `garmin.mobile.lookup.failed.`

**Účel:** Vrátí formulář z busy po selhání lookupu.

**Vstupy:** Zachycený Object e z lookup catch a implicitní State.

**Výstup:** void; _claiming false a česká chyba z _describeLookupError.

**Postup:** Vypne busy a uloží překlad chyby; pole kódu zachová.

**Vedlejší účinky:** UI přejde zpět na možnost dalšího pokusu; žádný confirm v této větvi.

**Chyby a meze:** Překlad není důkaz konkrétní serverové příčiny. Mounted je ověřené bezprostředně před setState.

**Volající a návaznosti:** _submit catch; garmin.mobile.lookup.failed.

**Čas a souběh:** Synchronní obsluha po ukončeném await lookup; jiný účet se vlastní generací neověřuje.

<a id="symbol-db16f99839308a4f"></a>
### `_GarminPairPageState._describeLookupError`

**ID:** `SYMBOL-db16f99839308a4f` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:216–239`

```dart
static String _describeLookupError(Object error)
```

**Účel:** Přeloží chybu hledání kódu bez zobrazení jeho strojového důvodu.

**Vstupy:** Object error; pro DioException se čte response.statusCode, případně tělo přes obecný helper.

**Výstup:** String určený k zobrazení pod párovacím tlačítkem.

**Postup:** 400/404/422 vrátí větu o neplatném nebo prošlém kódu, 429 větu o mnoha pokusech; ostatní deleguje na describeApiError s fallbackem.

**Vedlejší účinky:** Pouze tvorba textu; neprovádí odhlášení, obnovení kódu ani odklad pokusu.

**Chyby a meze:** Větev seskupuje několik příčin. Obecný helper má vlastní prioritu použitelné serverové zprávy; není vždy vynucený fallback.

**Volající a návaznosti:** _submit lookup catch; server_error_message.dart je skutečný delegovaný helper.

**Čas a souběh:** Synchronní; „za chvíli“ není místní countdown ani automatický retry.

<a id="symbol-e214bd8efd20df35"></a>
### `_GarminPairPageState._describeConfirmError`

**ID:** `SYMBOL-e214bd8efd20df35` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:241–261`

```dart
static String _describeConfirmError(Object error)
```

**Účel:** Vybere text chyby po souhlasu člověka s modelem.

**Vstupy:** Object error z confirm; Dio status může chybět.

**Výstup:** String s vlastní větou pro odmítnutý confirm nebo obecnou síťovou chybu.

**Postup:** 400/404/422 převede na „Kód mezitím vypršel“, 429 na mnoho pokusů, ostatní deleguje na describeApiError.

**Vedlejší účinky:** Pouze text; nepřepisuje server ani neodpojuje případně již vydaný přístup.

**Chyby a meze:** Věta o vypršení sama nedokazuje příčinu: server může stejným 400 odmítnout nesprávné pairingId nebo použitý kód. Ztracená odpověď nevylučuje commit.

**Volající a návaznosti:** _confirmPairing confirm catch; navazuje na API kontrakt a místní nález přesnosti diagnózy.

**Čas a souběh:** Synchronní; délku otevřeného dialogu neměří a nepoužívá lookup.expiresInSeconds.

<a id="symbol-52b469c2119bf83d"></a>
### `_GarminPairPageState._confirmPairing`

**ID:** `SYMBOL-52b469c2119bf83d` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:291–412`

```dart
Future<void> _confirmPairing(String code, GarminPairLookup lookup)
```

**Účel:** Vyžádá kontrolu modelu, odešle výslovné potvrzení a zobrazí mezivýsledek telefonu.

**Vstupy:** String code zachycený před lookupem a GarminPairLookup včetně modelu a pairingId. Implicitně context, mounted a State.

**Výstup:** Future&lt;void&gt;; při zrušení warning bez confirm, při chybě error, při úspěchu success a pokus načíst seznam.

**Postup:** Získá modelLabel, await showDialog\<bool>, ověří mounted. Pouze true volá confirmPairCode(code,pairingId). Po úspěchu preferuje potvrzený model, vyčistí pole a jednou await _loadDevices.

**Vedlejší účinky:** Dialog, případný POST confirm, stavové změny a GET zařízení. Do telefonu neukládá nový device token; ten vyzvedává samostatný widget.

**Chyby a meze:** Null odpověď znamená zrušení. HTTP/parse chyby confirmu se přeloží; výjimky samotného dialogu a pozdějšího UI nemají celkové catch/finally. Modely se vzájemně neporovnávají.

**Volající a návaznosti:** _submit po úspěšném lookupu; builder vlastní dvě tlačítka. Serverová confirm_code ověřuje pairingId a claim_code provádí vazbu.

**Čas a souběh:** Busy zůstává true během dialogu a confirmu; serverová platnost se při potvrzení ověří znovu. Stránka nečeká na widget ready a neváže flow vlastní account generací.

<a id="symbol-c275fac092e0b737"></a>
### `_GarminPairPageState._confirmPairing.@builder:1`

**ID:** `SYMBOL-c275fac092e0b737` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:296–361`

```dart
(ctx)
```

**Stálá role:** `garmin.mobile.pair.confirmation.build.`

**Účel:** Sestaví povinný dialog kontroly modelu a přístupu k údajům.

**Vstupy:** BuildContext ctx dialogu a zachycený String? label z lookupu.

**Výstup:** AlertDialog s modelovým textem, případným warning a akcemi Zrušit/Spárovat.

**Postup:** Zobrazí model nebo „hodinky model neuvedly“. Při null vloží další upozornění. Přidá význam přístupu a požadavek kódu z vlastních hodinek.

**Vedlejší účinky:** Pouze stavba widgetu; network provede až rodič po výsledku dialogu.

**Chyby a meze:** Null model nezakazuje tlačítko Spárovat. Popisek modelu není ověření fyzického vlastníka.

**Volající a návaznosti:** showDialog v _confirmPairing; garmin.mobile.pair.confirmation.build.

**Čas a souběh:** Builder se může vyvolat opakovaně; všechny opakované stavby používají zachycený label téhož lookupu.

<a id="symbol-6c8fb0cb9c843497"></a>
### `_GarminPairPageState._confirmPairing.@builder:1.@onPressed:1`

**ID:** `SYMBOL-6c8fb0cb9c843497` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:350–350`

```dart
()
```

**Stálá role:** `garmin.mobile.pair.cancel.`

**Účel:** Vrátí výslovné zamítnutí párovacího dialogu.

**Vstupy:** Zachycený dialogový BuildContext ctx, bez vstupů tlačítka.

**Výstup:** void; Navigator.pop předá false čekajícímu showDialog.

**Postup:** Ukončí právě dialog s výsledkem false.

**Vedlejší účinky:** Navigační pop; žádný confirm nebo revoke HTTP.

**Chyby a meze:** Nerušení serverového init řádku ani dřívějšího tokenu; rodič pouze vynechá nové potvrzení.

**Volající a návaznosti:** TextButton Zrušit v builderu _confirmPairing; garmin.mobile.pair.cancel.

**Čas a souběh:** Synchronní událost, rodič pokračuje po await dialogu.

<a id="symbol-d90ff859004ebb35"></a>
### `_GarminPairPageState._confirmPairing.@builder:1.@onPressed:2`

**ID:** `SYMBOL-d90ff859004ebb35` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:354–354`

```dart
()
```

**Stálá role:** `garmin.mobile.pair.accept.`

**Účel:** Vrátí kladné rozhodnutí člověka pro zachycený kód.

**Vstupy:** Zachycený dialogový BuildContext ctx.

**Výstup:** void; Navigator.pop vrátí true.

**Postup:** Zavře dialog s true; HTTP neposílá přímo tlačítko, nýbrž navazující rodič.

**Vedlejší účinky:** Navigační změna a uvolnění čekání rodiče.

**Chyby a meze:** True není serverové potvrzení ani připravenost hodinek. Expirace může být odmítnuta až následujícím confirm.

**Volající a návaznosti:** TextButton Spárovat v dialogu; garmin.mobile.pair.accept.

**Čas a souběh:** Synchronní rozhodnutí před asynchronním confirm.

<a id="symbol-859349e90b1d298e"></a>
### `_GarminPairPageState._confirmPairing.@setState:1`

**ID:** `SYMBOL-859349e90b1d298e` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:372–376`

```dart
()
```

**Stálá role:** `garmin.mobile.pair.cancelled.state.`

**Účel:** Oznámí zrušené nové párování a odemkne formulář.

**Vstupy:** False nebo null výsledek dialogu, mounted State.

**Výstup:** void; _claiming false a _claimWarning s větou o zrušení.

**Postup:** Nastaví busy false a warning, ostatní pole zachová; rodič se ihned vrátí.

**Vedlejší účinky:** Pouze UI; nevznikne confirm ani seznamový GET z této větve.

**Chyby a meze:** Text o nepřipojených hodinkách se vztahuje k tomuto novému pokusu, ne k odvolání všech dřívějších přístupů. Kód zůstává v poli.

**Volající a návaznosti:** _confirmPairing ok != true; garmin.mobile.pair.cancelled.state.

**Čas a souběh:** Synchronní po await; zrušení nemění serverovou expiraci původního kódu.

<a id="symbol-32996d37768f3434"></a>
### `_GarminPairPageState._confirmPairing.@setState:2`

**ID:** `SYMBOL-32996d37768f3434` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:389–392`

```dart
()
```

**Stálá role:** `garmin.mobile.confirm.failed.`

**Účel:** Zpracuje chybu explicitního serverového potvrzení.

**Vstupy:** Object e z confirm catch a State po mounted kontrole.

**Výstup:** void; busy false a _claimError přeložená pro confirm.

**Postup:** Zapíše pouze dvě pole, obsah kódu zachová a rodič skončí bez úspěšné hlášky.

**Vedlejší účinky:** UI stav; neprovádí kompenzační odvolání serverové změny.

**Chyby a meze:** Chyba spojení může nastat i po serverovém commitu. Tato closure nedokazuje neprovedení vazby.

**Volající a návaznosti:** _confirmPairing catch; garmin.mobile.confirm.failed.

**Čas a souběh:** Synchronní po await confirm; další pokus je uživatelský, nikoli automatický.

<a id="symbol-252bacb01272f37a"></a>
### `_GarminPairPageState._confirmPairing.@setState:3`

**ID:** `SYMBOL-252bacb01272f37a` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:402–410`

```dart
()
```

**Stálá role:** `garmin.mobile.confirm.accepted.state.`

**Účel:** Zobrazí přijetí potvrzení v telefonu a vyčistí opsaný kód.

**Vstupy:** String? confirmedLabel z confirmu nebo záložního lookup label; State.

**Výstup:** void; busy false, prázdný controller a _claimSuccess se jménem modelu nebo obecnou větou.

**Postup:** Vypne busy, clear vyvolá i textový listener, potom nastaví success. Bez modelu zvolí obecné Potvrzeno.

**Vedlejší účinky:** UI a controller, žádný přístupový token ani storage. Následující GET je mimo tuto closure.

**Chyby a meze:** Věta „během chvíle“ není odměřená záruka ani doklad widget ready. Shodu confirm/lookup modelů neověřuje.

**Volající a návaznosti:** _confirmPairing úspěšná větev; garmin.mobile.confirm.accepted.state.

**Čas a souběh:** Synchronní po serverové odpovědi; callback listeneru může způsobit další naplánované sestavení.

<a id="symbol-52168b19777e6ea1"></a>
### `_GarminPairPageState._loadDevices`

**ID:** `SYMBOL-52168b19777e6ea1` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:416–438`

```dart
Future<void> _loadDevices()
```

**Účel:** Načte aktuální evidované tokeny účtu do seznamu stránky.

**Vstupy:** API klient; implicitně dříve uložená _devices a mounted.

**Výstup:** Future&lt;void&gt;; nový seznam při úspěchu nebo ponechaná cache s chybou při selhání.

**Postup:** Zapne loading a vynuluje chybu, await listDevices. Po mounted uloží odpověď a vypne loading; catch uloží překlad chyby a zachová seznam.

**Vedlejší účinky:** GET /api/v1/auth/device-tokens a změny UI stavu. Neodvolává zařízení a nevyzvedává párovací token.

**Chyby a meze:** Staré řádky mohou být zobrazené s warning. Chybí ochrana pořadí souběžných odpovědí a vlastní účetní generace; loading není zámek.

**Volající a návaznosti:** initState, _confirmPairing po úspěchu, _confirmDisconnect po úspěchu a tlačítko Obnovit.

**Čas a souběh:** Více volání může běžet současně a poslední doručená odpověď přepíše _devices bez ohledu na stáří požadavku. Žádný periodický refresh.

<a id="symbol-c39fcdfb1aa3193d"></a>
### `_GarminPairPageState._loadDevices.@setState:1`

**ID:** `SYMBOL-c39fcdfb1aa3193d` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:417–420`

```dart
()
```

**Stálá role:** `garmin.mobile.devices.loading.`

**Účel:** Přepne seznam na načítání bez ztráty posledního seznamu.

**Vstupy:** Dosavadní State při začátku _loadDevices.

**Výstup:** void; _devicesLoading true, _devicesError null.

**Postup:** Změní dva stavové příznaky; samotné _devices nemaže.

**Vedlejší účinky:** UI přejde na „Načítám zařízení…“; staré řádky se při loading nezobrazí.

**Chyby a meze:** Nemá guard proti dalšímu načtení. True neznamená úspěšný nový GET.

**Volající a návaznosti:** _loadDevices start; garmin.mobile.devices.loading.

**Čas a souběh:** Synchronní před await GET; může se opakovat při překryvu požadavků.

<a id="symbol-39ad3605d6c87d63"></a>
### `_GarminPairPageState._loadDevices.@setState:2`

**ID:** `SYMBOL-39ad3605d6c87d63` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:424–427`

```dart
()
```

**Stálá role:** `garmin.mobile.devices.loaded.`

**Účel:** Převezme úspěšně načtený seznam zařízení.

**Vstupy:** List&lt;GarminDevice&gt; devices z klienta a mounted State.

**Výstup:** void; _devices je nová odpověď, loading false.

**Postup:** Přidělí seznam a vypne loading; filtrování aktivních řádků proběhne až v _devicesCard.

**Vedlejší účinky:** Nahrazení místní cache a překreslení seznamu.

**Chyby a meze:** Neověří pořadí požadavku, účetní generaci ani skutečné spojení jednotlivých hodinek.

**Volající a návaznosti:** _loadDevices úspěch; garmin.mobile.devices.loaded.

**Čas a souběh:** Synchronní po await; může přepsat později zahájené, ale dříve doručené načtení.

<a id="symbol-27fe91253c097d7d"></a>
### `_GarminPairPageState._loadDevices.@setState:3`

**ID:** `SYMBOL-27fe91253c097d7d` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:430–436`

```dart
()
```

**Stálá role:** `garmin.mobile.devices.failed.`

**Účel:** Zachová dostupný seznam a vysvětlí neúspěch jeho obnovy.

**Vstupy:** Object e z listDevices catch, mounted State.

**Výstup:** void; loading false a String chyba seznamu.

**Postup:** Získá describeApiError s fallbackem o seznamu, zapíše chybu a vypne loading; _devices nezmění.

**Vedlejší účinky:** UI ukáže warning a případné dřívější aktivní řádky.

**Chyby a meze:** Null/empty cache s chybou se nesmí vykládat jako důkaz žádných tokenů. Výjimky nestandardního UI helperu zde nejsou samostatně zachycované.

**Volající a návaznosti:** _loadDevices catch; garmin.mobile.devices.failed.

**Čas a souběh:** Synchronní po selhání GET; žádný vlastní automatický retry.

<a id="symbol-1f3b5a5926959580"></a>
### `_GarminPairPageState._confirmDisconnect`

**ID:** `SYMBOL-1f3b5a5926959580` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:440–486`

```dart
Future<void> _confirmDisconnect(GarminDevice device)
```

**Účel:** Vyžádá souhlas s odpojením konkrétního evidovaného tokenu.

**Vstupy:** GarminDevice device s ID a title, context a mounted State.

**Výstup:** Future&lt;void&gt;; bez kladné odpovědi bez serverové změny, jinak pokus o DELETE, oznámení a obnovení seznamu.

**Postup:** Await dialog; při ok != true nebo !mounted návrat. Jinak await revokeDevice(id), SnackBar po mounted a await _loadDevices; catch uloží chybu a ukáže SnackBar.

**Vedlejší účinky:** Dialog, DELETE /auth/device-tokens/{id}, GET seznamu a SnackBar. Neodstraňuje dříve přijatá zdravotní data.

**Chyby a meze:** Po ztracené odpovědi může server již mít revoked_at. Vlastní dialog není v try. _loadDevices si své síťové chyby zachytí, takže úspěšný DELETE může současně doprovodit chyba obnovy.

**Volající a návaznosti:** _deviceRow Odpojit closure; backend auth.revoke_device_token a device_token_service.revoke.

**Čas a souběh:** Není per-device busy ani zamčení celé stránky. Více odpojení/obnov může běžet současně; mounted nevrátí serverový commit.

<a id="symbol-744dae725493fd02"></a>
### `_GarminPairPageState._confirmDisconnect.@builder:1`

**ID:** `SYMBOL-744dae725493fd02` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:443–464`

```dart
(ctx)
```

**Stálá role:** `garmin.mobile.disconnect.dialog.build.`

**Účel:** Postaví dialog s následkem odpojení před odesláním DELETE.

**Vstupy:** BuildContext ctx a zachycený GarminDevice device.

**Výstup:** AlertDialog s title „Odpojit …?“, varováním, Zrušit a Odpojit.

**Postup:** Vysvětlí konec serverového přístupu hodinek, ponechání již poslaných dat a nové párování při návratu.

**Vedlejší účinky:** Pouze stavba widgetů; síť provede rodič po true.

**Chyby a meze:** Popis následku není důkaz okamžitého vyčištění offline displeje nebo cache hodinek.

**Volající a návaznosti:** showDialog v _confirmDisconnect; garmin.mobile.disconnect.dialog.build.

**Čas a souběh:** Může se znovu sestavit se stejným zachyceným zařízením; žádný timer.

<a id="symbol-9a912f1d328c24f0"></a>
### `_GarminPairPageState._confirmDisconnect.@builder:1.@onPressed:1`

**ID:** `SYMBOL-9a912f1d328c24f0` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:456–456`

```dart
()
```

**Stálá role:** `garmin.mobile.disconnect.cancel.`

**Účel:** Zavře odpojovací dialog bez souhlasu.

**Vstupy:** BuildContext ctx dialogu.

**Výstup:** void; false z Navigator.pop.

**Postup:** Vrátí false rodiči, který nevolá revokeDevice.

**Vedlejší účinky:** Pouze navigační pop.

**Chyby a meze:** Není rollback předchozích odpojení; tento nový DELETE nevznikne.

**Volající a návaznosti:** Dialogové Zrušit v _confirmDisconnect; garmin.mobile.disconnect.cancel.

**Čas a souběh:** Synchronní před jakýmkoli odpojením z této akce.

<a id="symbol-92e1522a021a42c7"></a>
### `_GarminPairPageState._confirmDisconnect.@builder:1.@onPressed:2`

**ID:** `SYMBOL-92e1522a021a42c7` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:460–460`

```dart
()
```

**Stálá role:** `garmin.mobile.disconnect.accept.`

**Účel:** Potvrdí požadavek odpojit vybraný token.

**Vstupy:** BuildContext ctx dialogu a dříve zachycený device v rodiči.

**Výstup:** void; true z Navigator.pop.

**Postup:** Vrátí kladný výsledek rodiči; ten po mounted provede DELETE.

**Vedlejší účinky:** Ukončení dialogu; nepřímé zahájení serverové akce rodičem.

**Chyby a meze:** True není úspěšná serverová odpověď. Na chybu se čeká v rodiči.

**Volající a návaznosti:** Dialogové Odpojit; garmin.mobile.disconnect.accept.

**Čas a souběh:** Synchronní rozhodnutí před async revoke.

<a id="symbol-14f955bdab4decb2"></a>
### `_GarminPairPageState._confirmDisconnect.@setState:1`

**ID:** `SYMBOL-14f955bdab4decb2` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:482–482`

```dart
()
```

**Stálá role:** `garmin.mobile.disconnect.failed.state.`

**Účel:** Zapíše čitelnou chybu odpojení do karty zařízení.

**Vstupy:** Zachycený String message z describeApiError.

**Výstup:** void; _devicesError rovno message.

**Postup:** Jedním přiřazením zachová seznam a umožní zobrazení warning vedle starých řádků.

**Vedlejší účinky:** Pouze místní UI; rodič zvlášť vytváří SnackBar stejné zprávy.

**Chyby a meze:** Neověřuje serverový stav po ztracené odpovědi a nic nevrací zpět.

**Volající a návaznosti:** _confirmDisconnect catch; garmin.mobile.disconnect.failed.state.

**Čas a souběh:** Synchronní po mounted kontrole, bez opětovného GET v této chybové větvi.

<a id="symbol-9a99932d23110419"></a>
### `_GarminPairPageState.build`

**ID:** `SYMBOL-9a99932d23110419` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:490–513`

```dart
Widget build(BuildContext context)
```

**Účel:** Poskládá telefonní obrazovku v pořadí, které vede nového uživatele k připojení.

**Vstupy:** BuildContext a MediaQuery dolní safe padding; aktuální State čtou podřízené karty.

**Výstup:** Scaffold s AppBar „Připojit hodinky“ a scrollovacím ListView.

**Postup:** Zobrazí Jak hodinky připojit, Kód z hodinek a Spárovaná zařízení; spodní padding zvětší o bottomInset.

**Vedlejší účinky:** Pouze sestavení UI. Samotný build nevykonává REST operace.

**Chyby a meze:** Texty této stránky jsou pevně české kromě karty návodu, kterou od commitu `5bc4eda02` (APK 1.48.0+64) plní lokalizace; komentář o okolním hubu nepřebíjíme, protože hub již používá l10n.

**Volající a návaznosti:** Flutter render lifecycle; _howToCard, _codeCard a _devicesCard.

**Čas a souběh:** Sestavuje se po setState; není automatický poll nebo tikání času.

<a id="symbol-08948da5e0a070e6"></a>
### `_GarminPairPageState._howToCard`

**ID:** `SYMBOL-08948da5e0a070e6` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:515–566`

```dart
Widget _howToCard()
```

**Účel:** Vysvětlí předpoklad instalovaného widgetu a směr opsání kódu.

**Vstupy:** Texty z lokalizace (`garminPairNeedWidget`, `garminPairRestWorks`, `garminPairStep1` až `garminPairStep3`, `garminPairCodeValidity`; cs/sk/en), designové tokeny a prezentační _step/_noteRow.

**Výstup:** Widget AppCard se třemi kroky, informací o distribuci, pěti minutách a sdílení kódu.

**Postup:** Nejdřív uvede nutnost ruční instalace pro vybrané modely a samostatnost telefonu. Pak otevření widgetu, kód na displeji a opsání do telefonu. Od commitu `5bc4eda02` (APK 1.48.0+64) texty mluví o „widgetu GlucoBite“ v hodinkách (dříve „aplikace GlucoBite“, pevně česky).

**Vedlejší účinky:** Pouze UI; nic neinstaluje, negeneruje kód a nesleduje obchod Garminu.

**Chyby a meze:** Text „NENÍ v obchodě“ je obsah aplikace, nikoli nová internetová kontrola živého obchodu. Platnost je sdělení serverového protokolu, bez místního odpočtu.

**Volající a návaznosti:** build sekce Jak hodinky připojit; samostatný instalační návod a existující guide Garmin.

**Čas a souběh:** Statický obsah bez časového obnovení; pět minut není lokálně vynucených touto kartou.

<a id="symbol-50b29f422fb64653"></a>
### `_GarminPairPageState._codeCard`

**ID:** `SYMBOL-50b29f422fb64653` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:568–646`

```dart
Widget _codeCard()
```

**Účel:** Sestaví vstup kódu, akci odeslání a všechny tři druhy výsledných hlášek.

**Vstupy:** Controller, _claiming, _codeComplete, error/warning/success; sdílený formatter.

**Výstup:** AppCard s TextField, AppButton a podmíněnými ikonovými texty.

**Postup:** Vypne opravy a návrhy klávesnice, nastaví velká písmena, centrování a formatter. Při claiming zamkne pole, při claiming nebo neúplnosti tlačítko. Hlášky zobrazí samostatně v pořadí chyba, varování, úspěch.

**Vedlejší účinky:** Registruje onSubmitted a _submit akci; sama při sestavení HTTP nevolá.

**Chyby a meze:** Neúplná akce klávesnice vede do rodičovské validace. Ikony/barvy nenahrazují text; změna psaní sama staré zprávy nemaže.

**Volající a návaznosti:** build sekce Kód z hodinek; CALC-GARMIN-MOBILE-CLAIM-GATE.

**Čas a souběh:** Busy odpovídá celému párovacímu flow, nikoli jednotlivým HTTP požadavkům seznamu nebo odpojení.

<a id="symbol-43c2a3b4c67ba3db"></a>
### `_GarminPairPageState._codeCard.@onSubmitted:1`

**ID:** `SYMBOL-43c2a3b4c67ba3db` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:581–581`

```dart
(_)
```

**Stálá role:** `garmin.mobile.code.keyboard.submit.`

**Účel:** Předá dokončení psaní z klávesnice do stejné akce jako párovací tlačítko.

**Vstupy:** Textový argument onSubmitted se úmyslně ignoruje; _submit čte controller.

**Výstup:** Future&lt;void&gt; z _submit, předané callbackem frameworku.

**Postup:** Zavolá _submit bez další vlastní validace; _submit ověří busy a úplnost.

**Vedlejší účinky:** Může nepřímo zahájit lookup/confirm, nebo pouze místní chybu neúplnosti.

**Chyby a meze:** Tento callback sám nezachytává chyby; pravidla a catch jsou v _submit/_confirmPairing.

**Volající a návaznosti:** TextField onSubmitted v _codeCard; garmin.mobile.code.keyboard.submit.

**Čas a souběh:** Uživatelská událost, vrací asynchronní Future; rodičovský busy brání dvojímu průchodu.

<a id="symbol-0845611f55376b34"></a>
### `_GarminPairPageState._step`

**ID:** `SYMBOL-0845611f55376b34` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:648–679`

```dart
Widget _step(int number, String text)
```

**Účel:** Vykreslí očíslovaný krok místního návodu.

**Vstupy:** int number a String text bez jednotek a bez další validace.

**Výstup:** Padding/Row s číslem v kruhu a Expanded textem.

**Postup:** Převede number do řetězce, vloží jej vedle textu a použije designové mezery/styly.

**Vedlejší účinky:** Pouze widgety; žádná síť ani změna stavu.

**Chyby a meze:** Neověřuje správnost nebo souvislost čísla kroku; pořadí vlastní volající _howToCard.

**Volající a návaznosti:** _howToCard třikrát pro kroky 1–3.

**Čas a souběh:** Synchronní prezentační helper bez vlastního času.

<a id="symbol-4adac3bf80db2a3c"></a>
### `_GarminPairPageState._devicesCard`

**ID:** `SYMBOL-4adac3bf80db2a3c` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:681–735`

```dart
Widget _devicesCard()
```

**Účel:** Zobrazí loading, chybu, prázdný stav nebo aktivní zařízení a ruční obnovu.

**Vstupy:** _devicesLoading, _devicesError, seznam _devices a _now při filtrování.

**Výstup:** Widget AppCard, buď s načítací řádkou nebo seznamem a tlačítkem Obnovit.

**Postup:** Při loading ihned vrátí spinner. Jinak vyfiltruje d.isActive(_now()). Chybu zobrazí před řádky; prázdný text pouze při bezchybovém prázdném filtru. Zachová pořadí odpovědi.

**Vedlejší účinky:** Registrace _loadDevices a odpojovacích řádků; žádný síťový požadavek z pouhého build.

**Chyby a meze:** Filtr neověřuje deviceType ani skutečný síťový kontakt. Starý seznam může zůstat po chybě. Bez timeru může lokální expirovaný řádek zmizet až při dalším překreslení.

**Volající a návaznosti:** build sekce Spárovaná zařízení; GarminDevice.isActive a _deviceRow.

**Čas a souběh:** Hodiny se čtou v predikátu po položkách; více obnov nemá řadicí bránu. Obnovit je uživatelské, ne periodické.

<a id="symbol-40dffde7504f0d79"></a>
### `_GarminPairPageState._devicesCard.@where:1`

**ID:** `SYMBOL-40dffde7504f0d79` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:702–702`

```dart
(d)
```

**Stálá role:** `garmin.mobile.devices.active.filter.`

**Účel:** Vybere položku bez odvolání a s dosud neuplynulou lokální expirací.

**Vstupy:** GarminDevice d a _now jako volitelný čas pro isActive.

**Výstup:** bool předaný do where.

**Postup:** Deleguje na d.isActive(_now()); revokedAt vylučuje, null expiry přijímá, jinak vyžaduje expiresAt > now.

**Vedlejší účinky:** Pouze čtení a filtrace; nemění serverové tokeny.

**Chyby a meze:** Neověřuje podpis, deviceType ani skutečný stav hodinek. Rovnost expirace vylučuje, null je lokálně aktivní.

**Volající a návaznosti:** _devicesCard where; garmin.mobile.devices.active.filter.

**Čas a souběh:** Synchronní pro každou položku při sestavení; nové _now může být nepatrně jiné u dalšího řádku.

<a id="symbol-435c0cf238500db6"></a>
### `_GarminPairPageState._deviceRow`

**ID:** `SYMBOL-435c0cf238500db6` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:737–770`

```dart
Widget _deviceRow(GarminDevice device)
```

**Účel:** Vykreslí jedno evidované zařízení s časem kontaktu a odpojovací akcí.

**Vstupy:** GarminDevice device; title/model z klienta, lastSeenAt a aktuální _now.

**Výstup:** Padding s Row, ikonou hodinek, dvěma texty a TextButton Odpojit.

**Postup:** Title má ellipsis; druhý řádek deleguje na _lastSeenLabel. Tlačítko zachytí konkrétní device.

**Vedlejší účinky:** Pouze stavba widgetů a registrace tlačítka; žádný DELETE bez klepnutí a dalšího potvrzení.

**Chyby a meze:** Titulek s prefixem Garmin neprověřuje deviceType. Zkrácený viditelný název ani kontakt nejsou důkaz identifikace fyzických hodinek.

**Volající a návaznosti:** _devicesCard pro každý aktivní řádek; _confirmDisconnect a garminPosledniKontaktText.

**Čas a souběh:** Kontakt se přepočte při sestavení řádku, sám se periodicky neaktualizuje.

<a id="symbol-3cea04a2585ef993"></a>
### `_GarminPairPageState._deviceRow.@onPressed:1`

**ID:** `SYMBOL-3cea04a2585ef993` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:764–764`

```dart
()
```

**Stálá role:** `garmin.mobile.device.disconnect.request.`

**Účel:** Zahájí potvrzovací postup odpojení konkrétního řádku.

**Vstupy:** Zachycený GarminDevice device z _deviceRow.

**Výstup:** Future&lt;void&gt; vrácené _confirmDisconnect.

**Postup:** Deleguje na _confirmDisconnect(device); sama ještě nic neodvolává.

**Vedlejší účinky:** Nepřímo otevře dialog a jen po jeho souhlasu může provést DELETE.

**Chyby a meze:** Tlačítko nemá per-device disabled/busy; může začít další odpojovací postup.

**Volající a návaznosti:** TextButton Odpojit v _deviceRow; garmin.mobile.device.disconnect.request.

**Čas a souběh:** Uživatelská událost s async rodičem; žádné vlastní blokování překryvu.

<a id="symbol-bbdf871a260c7d70"></a>
### `_GarminPairPageState._lastSeenLabel`

**ID:** `SYMBOL-bbdf871a260c7d70` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:772–774`

```dart
static String _lastSeenLabel(GarminDevice device, DateTime now)
```

**Účel:** Předá čas posledního kontaktu do společného textového pravidla.

**Vstupy:** GarminDevice device a DateTime now; používá pouze device.lastSeenAt.

**Výstup:** String z garminPosledniKontaktText.

**Postup:** Jedno delegované volání společného helperu bez vlastní změny podmínek.

**Vedlejší účinky:** Žádné vedlejší účinky.

**Chyby a meze:** Přebírá jeho null/budoucí-čas omezení; není popiskem posledního přenosu nového měření.

**Volající a návaznosti:** _deviceRow; CALC-GARMIN-MOBILE-LAST-CONTACT.

**Čas a souběh:** Synchronní pro předané now, bez timeru.

<a id="symbol-88571c0b44247353"></a>
### `_GarminPairPageState._noteRow`

**ID:** `SYMBOL-88571c0b44247353` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:776–788`

```dart
static Widget _noteRow(IconData icon, String message, Color color)
```

**Účel:** Vykreslí textovou poznámku s ikonou a určenou barvou.

**Vstupy:** IconData icon, String message a Color color.

**Výstup:** Row s ikonou, mezerou a Expanded Text.

**Postup:** Použije stejnou barvu pro ikonu i text, text dovolí zabírat zbývající šířku a násobek výšky řádku 1.4.

**Vedlejší účinky:** Pouze widgety; zprávu neupravuje ani neloguje.

**Chyby a meze:** Nerozhoduje o závažnosti: barvu a obsah dodává volající. Neověří pravdivost textu.

**Volající a návaznosti:** _howToCard, párovací dialog, _codeCard a _devicesCard.

**Čas a souběh:** Synchronní bez vlastního stavu nebo časové logiky.

## Doplňkové kontrakty polí

<a id="field-garmin-pair-01"></a>
### `GarminPairPage.api`

**Místní ID:** `FIELD-GARMIN-PAIR-01` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:109–109`

```dart
final GarminPairApiClient? api;
```

**Účel:** Volitelný REST klient stránky, hlavně pro zdrojové widget testy.

**Vstupy:** GarminPairApiClient?; výchozí null.

**Výstup:** Immutable nullable reference.

**Postup:** State použije nenull hodnotu; jinak vyhledá klienta v GetIt.

**Vedlejší účinky:** Pole samo žádné HTTP nevykonává.

**Chyby a meze:** Null není offline režim; bez registrovaného klienta první použití selže.

**Volající a návaznosti:** Konstruktor stránky a late final State._api.

**Čas a souběh:** Již inicializované State._api se při změně widget.api automaticky nepřepne.

<a id="field-garmin-pair-02"></a>
### `GarminPairPage.clock`

**Místní ID:** `FIELD-GARMIN-PAIR-02` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:112–112`

```dart
final DateTime Function()? clock;
```

**Účel:** Umožní dosadit čas pro filtr a věty o kontaktu.

**Vstupy:** DateTime Function()?; výchozí null.

**Výstup:** Immutable reference na funkci nebo null.

**Postup:** State._now zavolá tuto funkci, jinak DateTime.now.

**Vedlejší účinky:** Pouze případné volání dosazených hodin.

**Chyby a meze:** Nevytváří časovač a neurčuje serverovou platnost kódu.

**Volající a návaznosti:** Konstruktor, _now a testovací pevný now.

**Čas a souběh:** Čte se při každém _now; vlastní výjimka clock se místně nechytá.

<a id="field-garmin-pair-03"></a>
### `_GarminPairPageState._api`

**Místní ID:** `FIELD-GARMIN-PAIR-03` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:119–120`

```dart
late final GarminPairApiClient _api =
      widget.api ?? GetIt.instance<GarminPairApiClient>();
```

**Účel:** Drží klienta pro všechny síťové akce tohoto State.

**Vstupy:** widget.api nebo GetIt GarminPairApiClient.

**Výstup:** late final GarminPairApiClient.

**Postup:** Při prvním čtení jednou vybere vložený nebo registrovaný klient.

**Vedlejší účinky:** Volající přes něj odesílají lookup, confirm, list a revoke.

**Chyby a meze:** Neuchovává vlastní token účtu a nemá opt-in generace; sdílený Dio přidává aktuálně načtený Bearer.

**Volající a návaznosti:** _submit, _confirmPairing, _loadDevices a _confirmDisconnect; injection 330–331.

**Čas a souběh:** Jedna reference pro State; dispose ji neruší a neukončí rozběhnuté HTTP.

<a id="field-garmin-pair-04"></a>
### `_GarminPairPageState._codeCtrl`

**Místní ID:** `FIELD-GARMIN-PAIR-04` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:125–125`

```dart
final TextEditingController _codeCtrl = TextEditingController();
```

**Účel:** Vlastní dočasný opsaný kód a oznamuje jeho editace.

**Vstupy:** TextEditingController() s výchozím prázdným textem.

**Výstup:** final reference s měnitelným textem, selection a composing.

**Postup:** Formatter upravuje editace; listener žádá build; potvrzený úspěch zavolá clear.

**Vedlejší účinky:** RAM obsah a listener; stránka jej neukládá na disk, nekopíruje ani neloguje.

**Chyby a meze:** Je to přístupový kód: nepatří do skutečných screenshotů ani telemetrických doplňků. Zrušení dialogu jej samo nemaže.

**Volající a návaznosti:** initState, dispose, _bareCode, _codeCard a úspěšná _confirmPairing.

**Čas a souběh:** Žije do dispose State; zachycená lokální code pro průchod je oddělená od pozdějšího obsahu controlleru.

<a id="field-garmin-pair-05"></a>
### `_GarminPairPageState._claiming`

**Místní ID:** `FIELD-GARMIN-PAIR-05` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:127–127`

```dart
bool _claiming = false;
```

**Účel:** Brání druhému párovacímu průchodu během lookupu, dialogu a confirmu.

**Vstupy:** bool; výchozí false.

**Výstup:** true zamkne pole a párovací tlačítko, false dovolí nový pokus při úplném vstupu.

**Postup:** Nový úplný _submit zapne; cancel, zachycená chyba a confirm úspěch vypnou.

**Vedlejší účinky:** Místní UI busy a vstupní brána _submit.

**Chyby a meze:** Nezamyká seznam, odpojení ani účet. Výjimka dialogu mimo catch/finally může ponechat true, dokud State neskončí.

**Volající a návaznosti:** _submit, tři dokončovací větve _confirmPairing a _codeCard.

**Čas a souběh:** Jedno State; není serverový distribuovaný zámek nebo potvrzení fyzických hodinek.

<a id="field-garmin-pair-06"></a>
### `_GarminPairPageState._claimError`

**Místní ID:** `FIELD-GARMIN-PAIR-06` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:130–130`

```dart
String? _claimError;
```

**Účel:** Uchová čitelnou chybu validace, lookupu nebo confirmu.

**Vstupy:** String?; výchozí null znamená bez právě uložené chyby.

**Výstup:** Text s chybovou ikonou pod tlačítkem, je-li nenull.

**Postup:** Nastaví místní neúplnost nebo překlad chyby; nový úplný pokus ji vymaže.

**Vedlejší účinky:** Pouze UI stav.

**Chyby a meze:** Text confirmu o vypršení není vždy skutečná příčina. Pouhá další editace chybu nemaže.

**Volající a návaznosti:** _submit, _confirmPairing a _codeCard.

**Čas a souběh:** Poslední uložená zpráva tohoto State, nikoli nově opakovaný dotaz serveru.

<a id="field-garmin-pair-07"></a>
### `_GarminPairPageState._claimWarning`

**Místní ID:** `FIELD-GARMIN-PAIR-07` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:134–134`

```dart
String? _claimWarning;
```

**Účel:** Vysvětlí klidné zrušení nového párování.

**Vstupy:** String?; výchozí null.

**Výstup:** Varovný text a ikona při nenull.

**Postup:** Cancel/null dialog jej nastaví; až nový úplný pokus jej vynuluje.

**Vedlejší účinky:** Pouze UI; neodvolává token ani serverový init.

**Chyby a meze:** Neúplné odeslání i psaní jej mohou ponechat. Věta o nepřipojení nesmí znamenat výmaz dřívějších přístupů.

**Volající a návaznosti:** _confirmPairing cancel, _submit start, _codeCard.

**Čas a souběh:** Přetrvá mezi editacemi do nové úplné akce nebo zániku State.

<a id="field-garmin-pair-08"></a>
### `_GarminPairPageState._claimSuccess`

**Místní ID:** `FIELD-GARMIN-PAIR-08` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:137–137`

```dart
String? _claimSuccess;
```

**Účel:** Oznámí telefonní přijetí confirmu a následující krok hodinek.

**Vstupy:** String?; výchozí null, text s preferovaným modelem confirmu.

**Výstup:** Úspěšná textová zpráva s ikonou; nenahrazuje seznam ani kontrolu hodinek.

**Postup:** Confirm úspěch nastaví obecný nebo modelový text; nový pokus a neúplná validace jej zruší.

**Vedlejší účinky:** Pouze UI stav.

**Chyby a meze:** Neznamená stažený nebo aktivovaný token na hodinkách. Pouhá editace ji nevymaže.

**Volající a návaznosti:** _confirmPairing success, _submit a _codeCard.

**Čas a souběh:** Telefon ukazuje výsledek jedné odpovědi; nemá navazující časový ready poll.

<a id="field-garmin-pair-09"></a>
### `_GarminPairPageState._devices`

**Místní ID:** `FIELD-GARMIN-PAIR-09` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:139–139`

```dart
List<GarminDevice> _devices = const [];
```

**Účel:** Uchová poslední úspěšně načtenou odpověď evidovaných zařízení účtu.

**Vstupy:** List&lt;GarminDevice&gt;; výchozí const prázdný seznam.

**Výstup:** Místní cache v původním pořadí serveru.

**Postup:** Úspěšné _loadDevices ji nahradí; _devicesCard teprve filtruje aktivitu. Při chybě zůstane.

**Vedlejší účinky:** Pouze RAM cache; nejde o DB změnu.

**Chyby a meze:** Neobsahuje důkaz fyzické dostupnosti. Bez generace a pořadí může starší odpověď přepsat novější nebo se projevit při zachovaném State přes změnu účtu.

**Volající a návaznosti:** _loadDevices, _devicesCard, _deviceRow.

**Čas a souběh:** Během loading skrytá, po chybě opět viditelná s warning; žádný automatický interval.

<a id="field-garmin-pair-10"></a>
### `_GarminPairPageState._devicesLoading`

**Místní ID:** `FIELD-GARMIN-PAIR-10` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:140–140`

```dart
bool _devicesLoading = true;
```

**Účel:** Oddělí probíhající načtení od chybového a prázdného výsledku.

**Vstupy:** bool; výchozí true.

**Výstup:** Načítací řádek místo seznamu při true.

**Postup:** Každý _loadDevices zapne; jeho success nebo catch vypne po mounted.

**Vedlejší účinky:** Pouze UI přepnutí.

**Chyby a meze:** Není mutex ani počet aktivních požadavků: první dokončený překryv může dát false při jiném stále běžícím GET.

**Volající a návaznosti:** _loadDevices a časná větev _devicesCard.

**Čas a souběh:** Žádné měření délky/timeoutu této proměnné; síťové timeouty řeší sdílený Dio.

<a id="field-garmin-pair-11"></a>
### `_GarminPairPageState._devicesError`

**Místní ID:** `FIELD-GARMIN-PAIR-11` · **Zdroj:** `mobile/lib/presentation/pages/garmin/garmin_pair_page.dart:144–144`

```dart
String? _devicesError;
```

**Účel:** Odliší selhání obnovy/odpojení od bezchybového prázdného seznamu.

**Vstupy:** String?; výchozí null.

**Výstup:** Warning nad seznamem při nenull; současně se potlačí běžný prázdný text.

**Postup:** Začátek GET ji vynuluje; catch GET nebo revoke uloží zprávu. Staré _devices nemění.

**Vedlejší účinky:** UI stav; rodič odpojení navíc ukáže SnackBar.

**Chyby a meze:** Chyba neprokazuje neexistenci ani nezměněnost serverového tokenu. Nové načtení může odstranit chybu ještě před jeho výsledkem.

**Volající a návaznosti:** _loadDevices, _confirmDisconnect a _devicesCard.

**Čas a souběh:** Sdílená pro souběžné list/revoke akce bez identifikátoru původu požadavku.
