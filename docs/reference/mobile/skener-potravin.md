# Reference skeneru potravin a rozpoznání přetížení

[Reference](../README.md) · [Technický průchod](../../technika/skener-potravin.md) · [Uživatelský návod](../../uzivatel/skenovani-potravin.md)

31 aktuálních karet: 29 symbolů skeneru a dva helpery klienta. Dalších šest karet na konci modulu popisuje jednotky, které po změně RUN4-ZX (vydané APK 1.44.0+58, vydaná APK od 1.46.0+60 včetně 1.46.2+62 nainstalovaného 17. 11. 2026 i kód repozitáře) neexistují a platí jen pro vydaná APK do 1.41.0+55. Vydaná APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i kód repozitáře (stejně jako vydané APK 1.44.0+58) čtou kódy knihovnou ZXing (`flutter_zxing` 3.1.0); vydaná APK do 1.41.0+55 používala dřívější `mobile_scanner` 6.0.11 s Google ML Kit. U7-1b rozlišuje kódy vlastního limitu a nedostupnosti OFF; mobilní hláška je společná. Výklad je statický, bez buildu, skutečné kamery a telefonu.

## Modul `mobile/lib/presentation/pages/food/barcode_scanner_page.dart`

<a id="symbol-77f9d1bd46951963"></a>
### `PotravinaPodleKodu`

**ID:** `SYMBOL-77f9d1bd46951963` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:18`

```dart
class PotravinaPodleKodu
```

Přenáší výsledek ověření kódu a okolnosti použití místních údajů.

**Vstupy, výsledek, účinky a meze:** Neměnná obálka s nullable PublicFood a datem uložení, plus serverNenasel/offline/pretizeno. Nemá zápis ani odvozené invarianty. NajdiPotravinuPodleKodu nastavuje kombinace; skener a vyhledávání je vykládají různě. Pretizeno sjednocuje vlastní serverový limiter i nedostupnost OFF; samo nerozlišuje jejich příčinu.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-719795a4af191aaf"></a>
### `PotravinaPodleKodu.new`

**ID:** `SYMBOL-719795a4af191aaf` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:20`

```dart
const PotravinaPodleKodu({
    required this.food,
    this.ulozenoDne,
    this.serverNenasel = false,
    this.offline = false,
    this.pretizeno = false,
  })
```

Sestaví výsledek bez dodatečné validace příznaků.

**Vstupy, výsledek, účinky a meze:** Food je povinný argument, jeho hodnota může být null. UlozenoDne default null, tři boolean default false. Konstruktor je const; dovolí například pretizeno=true a offline=false, i když běžný helper vrací obě true. Příjemce se nesmí spoléhat na invariant vynucený typem.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-f3a6782c5d3d195b"></a>
### `potravinaZCache`

**ID:** `SYMBOL-f3a6782c5d3d195b` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:50`

```dart
PublicFood potravinaZCache(PublicFoodCacheRow r)
```

Převede místní potravinu na model zobrazitelný v kartě.

**Vstupy, výsledek, účinky a meze:** Přebírá serverId, barcode, name/nameCz, brand, sacharidy, tuk, bílkoviny, energii, vlákninu, porci/popisek, zdroj, důvěru a kategorii. Datum uložení nese obálka zvlášť. Cache nemá cukry, sourceId ani příznaky sacharidů a needsRefresh: model dostane null/null/null/null/false. Žádná kontrola stáří ani vhodnosti čísel. Bez I/O; používá vnitřní zCache.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-ae2f18203164bae3"></a>
### `potravinaDoCache`

**ID:** `SYMBOL-ae2f18203164bae3` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:69`

```dart
PublicFoodsCacheTableCompanion potravinaDoCache(
  PublicFood food, {
  DateTime? ted,
})
```

Připraví hodnoty pro uložení serverové potraviny do telefonu.

**Vstupy, výsledek, účinky a meze:** Vstup PublicFood a volitelné ted. Vrací insert companion se stejnou sadou výživových a popisných polí jako čtení; nullable Value jsou explicitní i pro null. CachedAt je ted nebo aktuální DateTime.now. Cukry, sourceId, carbsIncludeFiber, carbsNote a needsRefresh neukládá. Sama nezapisuje; upsert obstará callback skeneru či vyhledávání. Datum vyjadřuje uložení v telefonu, ne datum výrobce ani stažení z OFF serverem.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-9e492cdc492f9c08"></a>
### `najdiPotravinuPodleKodu`

**ID:** `SYMBOL-9e492cdc492f9c08` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:95`

```dart
Future<PotravinaPodleKodu> najdiPotravinuPodleKodu({
  required String barcode,
  required bool online,
  required Future<PublicFood?> Function(String barcode) zeServeru,
  required Future<PublicFoodCacheRow?> Function(String barcode) zTelefonu,
  required Future<void> Function(PublicFood food) ulozDoTelefonu,
})
```

Vybere serverové nebo uložené údaje podle dostupnosti a výsledku ověření.

**Vstupy, výsledek, účinky a meze:** Vstup barcode bez trimu/validace, online snapshot a tři asynchronní funkce čtení serveru, cache a zápisu. Offline volá jen cache. Online vždy server, i s místní kopií. DioException s HTTP 503 a jedním ze dvou známých kódů vede na cache+offline+pretizeno; jiné Dio chyby na cache+offline. Jiné výjimky serveru propouští. Null nebo needsRefresh serverového modelu vede na cache se serverNenasel pouze při místním nálezu. Čerstvý model čeká na zápis; libovolná chyba zápisu je jen debug zpráva a neblokuje výsledek. Chyby čtení cache propouští. Bez retry, časového limitu navíc nebo kontroly aktuálního účtu.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-8b8258abbe7af9bd"></a>
### `najdiPotravinuPodleKodu.zCache`

**ID:** `SYMBOL-8b8258abbe7af9bd` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:118`

```dart
Future<PotravinaPodleKodu> zCache({
    required bool serverNenasel,
    required bool offline,
    bool pretizeno = false,
  })
```

Zabalí místní nález a zachová důvod náhradní cesty.

**Vstupy, výsledek, účinky a meze:** Uzávěr používá barcode a zTelefonu z vnějšího volání. Povinné příznaky serverNenasel/offline, volitelné pretizeno=false. Řádek převádí potravinaZCache a připojí cachedAt; bez řádku obojí null. ServerNenasel je požadovaný příznak AND row!=null, offline/pretizeno se předají beze změny. Cache neomlazuje ani nepřepisuje. Výjimka dotazu/converze se propustí.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-51b54924d686fe19"></a>
### `textNenalezenehoKodu`

**ID:** `SYMBOL-51b54924d686fe19` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:168`

```dart
String textNenalezenehoKodu(
  AppLocalizations l10n,
  PotravinaPodleKodu vysledek,
  String barcode,
)
```

Vybere text, když sken nepřinesl potravinu.

**Vstupy, výsledek, účinky a meze:** Přednost má pretizeno→barcodeDatabaseBusy, pak offline→barcodeOfflineNotCached(barcode), jinak barcodeNotFound(barcode). Nerozhoduje podle food, data ani serverNenasel; volající zajišťuje, že jde o nenalezený výsledek. Text i kód dostane z argumentů, bez I/O a čekání.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-b77256ec5e46157a"></a>
### `kodZeSkenu`

**ID:** `SYMBOL-b77256ec5e46157a` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:180`

```dart
String? kodZeSkenu({required bool platny, required String? text})
```

Převede výsledek čtení ZXing na řetězec kódu, který jde dál do hledání potraviny.

**Vstupy, výsledek, účinky a meze:** Pojmenované povinné platny (bool, z Code.isValid) a text (String?, z Code.text). String?: při platny=false null; jinak text přesně v podobě, v jaké přišel, včetně null. Jediná větev: !platny vrací null, jinak return text. Bez trimu, doplnění či ubrání úvodních nul, kontroly délky, číslic, kontrolní číslice nebo formátu. Žádné. Nevyhazuje. Prázdný řetězec by prošel beze změny; podle přečteného zdroje flutter_zxing 3.1.0 má platný kód vždy neprázdný obsah a neplatný text null. Volající: _BarcodeScannerPageState._onScan. Projektový test [run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-97f54855545d834a) ověřuje identitu na osmi syntetických vzorcích a obě null větve (projektový protokol, zde nespuštěn).

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-1c05352936fcba56"></a>
### `jeOdeprenaKamera`

**ID:** `SYMBOL-1c05352936fcba56` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:194`

```dart
bool jeOdeprenaKamera(Object? chyba)
```

Rozhodne, zda chyba startu kamery vypadá jako odepřený přístup ke kameře.

**Vstupy, výsledek, účinky a meze:** Object? chyba, obvykle Exception z ReaderWidget.onControllerCreated. bool; null vrací false. chyba.toString().toLowerCase() a hledání podřetězců cameraaccessdenied, cameraaccessrestricted nebo permission. Typ výjimky ani strojový kód se samostatně nekontrolují. Žádné. Široká textová shoda: každá zpráva se slovem permission se vyhodnotí jako odepření, například kód CameraPermissionsRequestOngoing pluginu camera_android_camerax při souběžné žádosti. Odepření popsané jiným textem vrátí false a dostane obecnou větu. Volající: popisChybyKamery a _onKamera.@setState:2 (příznak tlačítka Otevřít nastavení); projektový test s CameraAccessDenied, CameraAccessDeniedWithoutPrompt a jinou výjimkou.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

<a id="symbol-1e066d595663124a"></a>
### `popisChybyKamery`

**ID:** `SYMBOL-1e066d595663124a` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:207`

```dart
String popisChybyKamery(AppLocalizations l10n, Object? chyba)
```

Vybere lokalizovanou větu, proč skener nemůže číst kód.

**Vstupy, výsledek, účinky a meze:** AppLocalizations l10n a Object? chyba; null znamená, že se kamera neohlásila. String: null → barcodeCameraUnavailable; odepření podle jeOdeprenaKamera → barcodeCameraDenied; jinak barcodeCameraError s textem výjimky. Pořadí: null, odepření, ostatní. Ostatní chyba vloží do věty interpolaci "$chyba". Žádné. Text výjimky jde uživateli neupravený a nepřeložený, například CameraException(...). Nevyhazuje, pokud nevyhodí toString. Volající: initState.@Timer:1.@setState:1 (null) a _onKamera.@setState:2.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

<a id="symbol-a396fa6326b0e324"></a>
### `BarcodeScannerPage`

**ID:** `SYMBOL-a396fa6326b0e324` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:215`

```dart
class BarcodeScannerPage
```

Zpřístupňuje stránku kamery a předává její výsledek volajícímu.

**Vstupy, výsledek, účinky a meze:** StatefulWidget bez vlastního vstupu kromě key. Rychlé přidání jej otevře přes _openFoodDbAndOfferBolus. Sken může otevřít NutritionCard; úspěšný NutritionCardResult vrátí Navigator.pop. Skener sám nevytváří návrh dávky ani dávku.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-a79ca54e35d60c7f"></a>
### `BarcodeScannerPage.new`

**ID:** `SYMBOL-a79ca54e35d60c7f` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:217`

```dart
const BarcodeScannerPage({super.key})
```

Vytvoří obrazovku skenu pro navigaci.

**Vstupy, výsledek, účinky a meze:** Const konstruktor s nepovinným super.key. Bez předvyplněného kódu, databáze, účtu či callbacku výsledku. Služby získá stav později z GetIt; skutečná inicializace widgetu nebyla vykonána v izolovaném nosiči.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-7e0b13044813cb55"></a>
### `BarcodeScannerPage.createState`

**ID:** `SYMBOL-7e0b13044813cb55` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:219`

```dart
State<BarcodeScannerPage> createState()
```

Vytvoří samostatný stav pro jednu instanci skeneru.

**Vstupy, výsledek, účinky a meze:** Bez parametrů; vrací nový _BarcodeScannerPageState. Životní cyklus řídí Flutter. Každý nový stav má vlastní poslední kód, příznak zpracování a hlídač startu kamery; ovladač kamery vlastní knihovní ReaderWidget. Tělo staticky ověřeno, Flutter render se nespouštěl.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-c63adb537af39fe1"></a>
### `_BarcodeScannerPageState`

**ID:** `SYMBOL-c63adb537af39fe1` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:223`

```dart
class _BarcodeScannerPageState
```

Drží stav jedné obrazovky skeneru: zpracování kódu, poslední kód a hlídání startu kamery.

**Vstupy, výsledek, účinky a meze:** Bez parametrů. Pole _processing=false, _lastBarcode=null, _kameraOhlasena=false, _chybaKamery=null, _kameraOdeprena=false, Timer? _hlidacStartu; konstanta _limitStartuKamery = 15 s. Stav widgetu. Kameru a její ovladač vlastní ReaderWidget z flutter_zxing, ne tento stav. initState plánuje hlídač, ReaderWidget hlásí start přes _onKamera a platné kódy přes _onScan, build skládá vrstvy. FoodCacheDao, FoodApiClient a ConnectivityService se z GetIt berou až při skenu. Vytvoření stavu nic nezapisuje; účinky mají metody. Nemá generaci úlohy ani rušení serverového či cache požadavku. Volající: BarcodeScannerPage.createState.

**Vydané APK do 1.41.0+55:** Stav vlastnil MobileScannerController (DetectionSpeed.normal, zadní kamera) a při otevřené kartě kameru zastavoval.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-906aa86368afd613"></a>
### `_BarcodeScannerPageState.initState`

**ID:** `SYMBOL-906aa86368afd613` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:241`

```dart
void initState()
```

Při vzniku obrazovky spustí hlídání, zda se kamera do 15 sekund ohlásí.

**Vstupy, výsledek, účinky a meze:** Bez parametrů; implicitně konstanta _limitStartuKamery = 15 s. Nevrací hodnotu; účinkem je jednorázový Timer v _hlidacStartu. super.initState(), potom _hlidacStartu = Timer(_limitStartuKamery, callback). Naplánuje časovač; nic nezapisuje ani nevolá síť. Bez zachycení chyb; Timer sám nevyhazuje. Volající: Flutter při vložení stavu do stromu.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

<a id="symbol-29f2551bb10dc8ce"></a>
### `_BarcodeScannerPageState.initState.@Timer:1`

**ID:** `SYMBOL-29f2551bb10dc8ce` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:244`

```dart
()
```

Po 15 sekundách bez ohlášení kamery zobrazí kartu s důvodem.

**Vstupy, výsledek, účinky a meze:** Bez parametrů; čte mounted, _kameraOhlasena a context. Nevrací hodnotu. Při !mounted nebo _kameraOhlasena konec. Jinak AppLocalizations.of(context)!, debugPrint a setState s textem popisChybyKamery(l10n, null). Debug log a setState; _kameraOdeprena se nemění, takže tlačítko Otevřít nastavení se neukáže. Bez try; selhání lokalizace by bylo neošetřené. Volající: Timer z initState.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

<a id="symbol-cf5a46b7277140f5"></a>
### `_BarcodeScannerPageState.initState.@Timer:1.@setState:1`

**ID:** `SYMBOL-cf5a46b7277140f5` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:249`

```dart
()
```

Nastaví text karty „kamera se nespustila“.

**Vstupy, výsledek, účinky a meze:** Uzávěr používá l10n z nadřazeného callbacku. Hodnota přiřazení; účinkem je _chybaKamery = barcodeCameraUnavailable. Arrow uzávěr přiřadí výsledek popisChybyKamery(l10n, null). Změna stavu widgetu, překreslení. Žádné vlastní. Volající: initState.@Timer:1.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

<a id="symbol-9bab21e9db6c67fb"></a>
### `_BarcodeScannerPageState.dispose`

**ID:** `SYMBOL-9bab21e9db6c67fb` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:253`

```dart
void dispose()
```

Zruší hlídač startu kamery a ukončí stav.

**Vstupy, výsledek, účinky a meze:** Bez parametrů. Nevrací hodnotu. _hlidacStartu?.cancel(), potom super.dispose(). Zrušení časovače. Kameru uvolní vlastní dispose knihovního ReaderWidget, které nativní úklid nečeká. Nezruší rozběhlé hledání, zápis cache ani uzávěr SnackBar; ty mají dílčí mounted kontroly. Volající: Flutter při odstranění stavu.

**Vydané APK do 1.41.0+55:** Metoda volala nejprve controller.dispose() ovladače mobile_scanner.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-34979f8e3145e8ef"></a>
### `_BarcodeScannerPageState._onKamera`

**ID:** `SYMBOL-34979f8e3145e8ef` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:259`

```dart
void _onKamera(Object? controller, Exception? chyba)
```

Zpracuje hlášení ReaderWidget o úspěšném nebo neúspěšném startu kamery.

**Vstupy, výsledek, účinky a meze:** Object? controller a Exception? chyba z ReaderWidget.onControllerCreated; úspěch je controller != null a chyba == null. Nevrací hodnotu. !mounted → konec. Načte l10n, nastaví _kameraOhlasena = true a zruší hlídač. Úspěch: když je vidět karta chyby, skryje ji. Jinak debugPrint a setState s _kameraOdeprena = jeOdeprenaKamera(chyba) a _chybaKamery = popisChybyKamery(l10n, chyba). Zrušení časovače, debug log, setState. Pozdější úspěch skryje kartu, ale _kameraOdeprena ponechá z dřívějška; bez vlivu, karta není vidět. controller null s chybou null by vedl na obecnou větu „nespustila se“. Volající: ReaderWidget (flutter_zxing 3.1.0): po úspěšné inicializaci (controller, null), při chybě availableCameras nebo initialize (null, výjimka), podle zdroje knihovny i při novém výběru kamery. Prázdný seznam kamer knihovna nehlásí.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

<a id="symbol-a08194c461af34c0"></a>
### `_BarcodeScannerPageState._onKamera.@setState:1`

**ID:** `SYMBOL-a08194c461af34c0` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:267`

```dart
()
```

Skryje kartu chyby kamery po úspěšném startu.

**Vstupy, výsledek, účinky a meze:** Bez parametrů. Přiřazení _chybaKamery = null. Arrow uzávěr; volaný jen tehdy, když karta byla vidět. Překreslení bez karty chyby. Žádné. Volající: _onKamera.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

<a id="symbol-e0daff5c96c36394"></a>
### `_BarcodeScannerPageState._onKamera.@setState:2`

**ID:** `SYMBOL-e0daff5c96c36394` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:271`

```dart
()
```

Zapíše do stavu důvod, proč se kamera nespustila.

**Vstupy, výsledek, účinky a meze:** Uzávěr používá chyba a l10n z _onKamera. Nevrací hodnotu; mění _kameraOdeprena a _chybaKamery. _kameraOdeprena = jeOdeprenaKamera(chyba); _chybaKamery = popisChybyKamery(l10n, chyba). Překreslení s kartou chyby; při odepření s tlačítkem Otevřít nastavení. Žádné vlastní. Volající: _onKamera.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

<a id="symbol-71b22656ec3dd036"></a>
### `_BarcodeScannerPageState._onScan`

**ID:** `SYMBOL-71b22656ec3dd036` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:277`

```dart
Future<void> _onScan(Code code)
```

Zpracuje platný kód ze skeneru: najde potravinu a otevře kartu, nebo vysvětlí neúspěch.

**Vstupy, výsledek, účinky a meze:** Code code z ReaderWidget.onScan; knihovna volá jen pro isValid=true. Implicitně _processing, _lastBarcode, context, GetIt služby a okamžitý stav ConnectivityService.isOnline. Future\<void>; výsledek karty předává volajícímu přes Navigator.pop. _processing → konec ještě před čtením kódu. barcode = kodZeSkenu(code.isValid, code.text); null nebo shoda s _lastBarcode → konec. Lokalizace a setState (processing, last) před try. V try najdiPotravinuPodleKodu s doslovným barcode, api.lookupBarcode, cacheDao.getByBarcode a upsert. Po návratu !mounted → konec. Nález: await NutritionCard.show s datem uložení a serverNenasel; při mounted nenull výsledek → Navigator.pop(context, result), null → _lastBarcode = null bez setState. Bez nálezu SnackBar textNenalezenehoKodu na 8 s při pretizeno, jinak 4 s, s akcí Zadat ručně; await 2 s a _lastBarcode = null. catch: při mounted SnackBar nutritionError. finally: při mounted setState processing=false. Síťový GET /foods/barcode/{kód} přes klienta, případný zápis místní cache, SnackBar, navigace. Kameru nezastavuje ani nespouští. catch zachytí vše z lookup a karty a nemaže _lastBarcode; tentýž kód zůstane potlačen, jiný projde. Odchod během lookup neruší požadavek ani zápis cache. Volající: ReaderWidget.onScan; knihovna Future nečeká a další snímek zpracuje nejdříve po scanDelaySuccess + scanDelay (výchozí 1 s + 1 s).

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-a25edb8be6fba8c9"></a>
### `_BarcodeScannerPageState._onScan.@setState:1`

**ID:** `SYMBOL-a25edb8be6fba8c9` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:283`

```dart
()
```

Označí přijatý kód jako právě zpracovávaný.

**Vstupy, výsledek, účinky a meze:** Uzávěr používá barcode z _onScan. Nevrací hodnotu; nastaví processing=true a lastBarcode=barcode. Synchronní přiřazení obou polí. Text je shodný s dřívějším _onDetect.@setState:1. Překreslení se spinnerem „Hledám produkt...“. Dokud finally příznak neuvolní, ignorují se i jiné kódy. Žádné. Volající: _onScan po odfiltrování opakování, před lookup.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-ec4aafbac2ced404"></a>
### `_BarcodeScannerPageState._onScan.@ulozDoTelefonu:1`

**ID:** `SYMBOL-ec4aafbac2ced404` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:298`

```dart
(f)
```

Propojí čerstvý serverový výsledek s místním upsert.

**Vstupy, výsledek, účinky a meze:** PublicFood f. Future z cacheDao.upsert(potravinaDoCache(f)). Sestaví companion a vrátí Future zápisu. Text je shodný s dřívějším _onDetect.@ulozDoTelefonu:1. Zápis do místní Drift cache. Chybu zachytí najdiPotravinuPodleKodu jako nefatální; bez mounted ani generační kontroly, zápis může doběhnout po opuštění obrazovky. Volající: najdiPotravinuPodleKodu.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-aa08e875bcc7efd7"></a>
### `_BarcodeScannerPageState._onScan.@onPressed:1`

**ID:** `SYMBOL-aa08e875bcc7efd7` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:351`

```dart
()
```

Ukončí skener po volbě Zadat ručně ve zprávě bez nálezu, pokud je stále otevřený.

**Vstupy, výsledek, účinky a meze:** Bez parametrů. Nevrací hodnotu. if (!mounted) return; Navigator.pop(context) bez hodnoty. Text je shodný s dřívějším _onDetect.@onPressed:1. Návrat na předchozí obrazovku; nic nezapisuje ani neotevírá formulář. Guard řeší SnackBar, který přežil obrazovku (historický pád z 10. 9. 2026 v komentáři). Volající: SnackBarAction v _onScan.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-7e30838da6ba66d2"></a>
### `_BarcodeScannerPageState._onScan.@setState:2`

**ID:** `SYMBOL-7e30838da6ba66d2` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:369`

```dart
()
```

Po dokončení pokusu odstraní indikátor hledání.

**Vstupy, výsledek, účinky a meze:** Bez parametrů. Přiřazení processing=false. Volá ho finally pod mounted, i po chybě. Text je shodný s dřívějším _onDetect.@setState:2. Překreslení; lastBarcode nemaže a kameru neovládá. U zaniklého stavu se neprovede. Volající: finally v _onScan.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-937bd0e92c3bd8bb"></a>
### `_BarcodeScannerPageState.build`

**ID:** `SYMBOL-937bd0e92c3bd8bb` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:373`

```dart
Widget build(BuildContext context)
```

Sestaví obrazovku: lištu s titulkem, náhled ZXing, rámeček, indikátor hledání, nápovědu a případnou kartu chyby kamery.

**Vstupy, výsledek, účinky a meze:** BuildContext; stav _processing, _chybaKamery a _kameraOdeprena. Scaffold s AppBar(barcodeTitle) bez akcí a Stack vrstev. ReaderWidget(onScan: _onScan, onControllerCreated: _onKamera, Format.any, cropPercent 0, tryHarder true, bez overlay knihovny, galerie a přepnutí kamery, showFlashlight true, tlačítka nahoře uprostřed s odsazením 16). Rámeček 260×160 v IgnorePointer jen vizuálně. Při _processing karta se spinnerem a barcodeSearching. barcodeHint dole v IgnorePointer. Při _chybaKamery karta s ikonou no_photography_outlined, textem a tlačítky: Otevřít nastavení jen při _kameraOdeprena, Zadat ručně vždy. Žádné mimo stavbu stromu. Tlačítko svítilny kreslí knihovna jen při úspěšném nastavení blesku při startu; jinak chybí. Karta chyby leží nad náhledem; vlastní errorBuilder ani zoom stránka nemá. Volající: Flutter.

**Vydané APK do 1.41.0+55:** Build obsahoval MobileScanner s ovladačem a onDetect, ikonu svítilny v liště přes ValueListenableBuilder a bez karty chyby; při chybě kamery ukázal výchozí ScannerErrorWidget knihovny (v release jen ikona a „An unexpected error occurred.“).

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-59099992e1fb37b1"></a>
### `_BarcodeScannerPageState.build.@onPressed:1`

**ID:** `SYMBOL-59099992e1fb37b1` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:464`

```dart
()
```

Tlačítkem Otevřít nastavení na kartě odepřené kamery otevře systémové nastavení aplikace.

**Vstupy, výsledek, účinky a meze:** Bez parametrů. Future\<bool> z openAppSettings(), který se nečeká ani nevyhodnocuje. Arrow uzávěr volá openAppSettings() z permission_handler. Opustí aplikaci do systémového nastavení. Po návratu stránka kameru sama znovu nespouští. Neúspěch otevření nastavení se uživateli nehlásí. Volající: OutlinedButton na kartě chyby kamery, jen při _kameraOdeprena.

**Vydané APK do 1.41.0+55:** Stejný kvalifikovaný název označoval jiný uzávěr: () => _controller.toggleTorch() v horní liště.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

<a id="symbol-cdcb8b69e506319d"></a>
### `_BarcodeScannerPageState.build.@onPressed:2`

**ID:** `SYMBOL-cdcb8b69e506319d` · **Umístění:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:468`

```dart
()
```

Tlačítkem Zadat ručně na kartě chyby kamery zavře skener bez výsledku.

**Vstupy, výsledek, účinky a meze:** Bez parametrů. Nevrací hodnotu. if (!mounted) return; Navigator.pop(context) bez hodnoty. Návrat do rychlého přidání; nic se nezapisuje, formulář se neotevírá. Guard brání použití contextu po zániku stavu. Volající: FilledButton na kartě chyby kamery v build.

**Souvislosti:** [Kamera a knihovna ZXing](../../technika/skener-potravin.md#skener-kamera-zxing), [rozdíl proti vydanému APK](../../technika/skener-potravin.md#skener-vydane-apk), [návod: když se kamera nespustí](../../uzivatel/skenovani-potravin.md#kamera-se-nespusti).

## Jednotky vydaného APK nahrazené v kódu repozitáře

Tyto jednotky existují ve zdroji vydaného APK do 1.41.0+55 včetně (revize sestavení `e79978bc`), v kódu repozitáře po změně RUN4-ZX už ne. Jejich výklad zůstává beze změny pro tuto vydanou verzi; čísla řádků odpovídají tomuto staršímu zdroji.

<a id="symbol-ae09c5d693107fe5"></a>
### `_BarcodeScannerPageState._onDetect`

**ID:** `SYMBOL-ae09c5d693107fe5` · **Stav:** v kódu repozitáře po RUN4-ZX neexistuje; platí pro vydané APK do 1.41.0+55 · **Umístění ve vydaném zdroji:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:198` · **Nahrazeno:** [`_BarcodeScannerPageState._onScan`](#symbol-71b22656ec3dd036)

```dart
Future<void> _onDetect(BarcodeCapture capture)
```

Zpracuje první kód ze záchytu, zobrazí potravinu a řídí pokračování kamery.

**Vstupy, výsledek, účinky a meze (vydané APK):** Processing blokuje celý další záchyt; null první rawValue a stejný lastBarcode se ignorují, prázdný string nikoli. Po získání l10n nastaví processing/last. Lookup používá aktuálně odečtené online a služby z GetIt. Po návratu kontroluje mounted. Nález: await stop, mounted, await NutritionCard.show s datem/serverNenasel; výsledek popne, zrušenou kartu řeší clear last + await start. Bez nálezu zpráva 8s při pretizeno jinak 4s, ruční akce pop, čekání 2s a clear last. Catch zobrazí chybu pouze mounted; finally pouze mounted uvolní processing. Catch obvykle nevymaže last ani neobnoví kameru. Lokalizace a úvodní setState jsou před try.

Nahrazeno metodou _onScan(Code): kód z kodZeSkenu místo prvního rawValue, bez _controller.stop/start.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-df2d2f470d4696a5"></a>
### `_BarcodeScannerPageState._onDetect.@setState:1`

**ID:** `SYMBOL-df2d2f470d4696a5` · **Stav:** v kódu repozitáře po RUN4-ZX neexistuje; platí pro vydané APK do 1.41.0+55 · **Umístění ve vydaném zdroji:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:204` · **Nahrazeno:** [`_BarcodeScannerPageState._onScan.@setState:1`](#symbol-a25edb8be6fba8c9)

```dart
()
```

Označí přijatý kód jako právě zpracovávaný.

**Vstupy, výsledek, účinky a meze (vydané APK):** Uzávěr synchronně nastaví processing=true a lastBarcode=barcode. Vyvolán až po odfiltrování opakování, před lookup. Dokud finally příznak neuvolní, ignorují se i jiné kódy. Flutter přepočet zobrazení je mimo izolované ověření.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-a2866ea305d979ba"></a>
### `_BarcodeScannerPageState._onDetect.@ulozDoTelefonu:1`

**ID:** `SYMBOL-a2866ea305d979ba` · **Stav:** v kódu repozitáře po RUN4-ZX neexistuje; platí pro vydané APK do 1.41.0+55 · **Umístění ve vydaném zdroji:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:219` · **Nahrazeno:** [`_BarcodeScannerPageState._onScan.@ulozDoTelefonu:1`](#symbol-ec4aafbac2ced404)

```dart
(f)
```

Propojí čerstvý výsledek s místním upsert.

**Vstupy, výsledek, účinky a meze (vydané APK):** Přijme PublicFood f, sestaví potravinaDoCache(f) a vrátí cacheDao.upsert Future. Vnější helper čeká a chybu zachytí jako nefatální. Není zde mounted nebo generační kontrola; zápis může doběhnout po opuštění obrazovky. Bez vlastní transakce.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-6619ae35e9512dbf"></a>
### `_BarcodeScannerPageState._onDetect.@onPressed:1`

**ID:** `SYMBOL-6619ae35e9512dbf` · **Stav:** v kódu repozitáře po RUN4-ZX neexistuje; platí pro vydané APK do 1.41.0+55 · **Umístění ve vydaném zdroji:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:272` · **Nahrazeno:** [`_BarcodeScannerPageState._onScan.@onPressed:1`](#symbol-aa08e875bcc7efd7)

```dart
()
```

Ukončí skener po volbě Zadat ručně, pokud je stále otevřený.

**Vstupy, výsledek, účinky a meze (vydané APK):** Bez parametrů; nejprve if(!mounted)return, až poté používá context a Navigator.pop bez hodnoty. Neotevírá formulář ani nezapisuje jídlo. Kontrola řeší SnackBar, který přežil obrazovku; doložena původním callbackem s nosičem i historií opravy.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-018b8ae5b64d61e0"></a>
### `_BarcodeScannerPageState._onDetect.@setState:2`

**ID:** `SYMBOL-018b8ae5b64d61e0` · **Stav:** v kódu repozitáře po RUN4-ZX neexistuje; platí pro vydané APK do 1.41.0+55 · **Umístění ve vydaném zdroji:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:290` · **Nahrazeno:** [`_BarcodeScannerPageState._onScan.@setState:2`](#symbol-7e30838da6ba66d2)

```dart
()
```

Po dokončení zpracování odstraní indikátor hledání.

**Vstupy, výsledek, účinky a meze (vydané APK):** Uzávěr nastaví jen processing=false. Volá jej finally pod mounted, i po chybě. Nemaže lastBarcode a nespouští kameru. U zaniklého stavu se neprovede; stará hodnota processing již není stavem zobrazené obrazovky.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-a7c5b2800677899c"></a>
### `_BarcodeScannerPageState.build.@builder:1`

**ID:** `SYMBOL-a7c5b2800677899c` · **Stav:** v kódu repozitáře po RUN4-ZX neexistuje; platí pro vydané APK do 1.41.0+55 · **Umístění ve vydaném zdroji:** `mobile/lib/presentation/pages/food/barcode_scanner_page.dart:304` · **Nahrazeno:** [`_BarcodeScannerPageState.build`](#symbol-937bd0e92c3bd8bb)

```dart
(_, state, __)
```

Volí obrázek svítilny podle oznámeného stavu ovladače.

**Vstupy, výsledek, účinky a meze (vydané APK):** Argumenty context, state a child z ValueListenableBuilder; používá jen state.torchState. Při TorchState.on flash_on, pro všechny ostatní flash_off. Neslibuje, že hardware svítilnu podporuje nebo že je přístup povolen. Pouze statická kontrola.

Ikona svítilny v liště zanikla; svítilnu kreslí tlačítko ReaderWidget (showFlashlight).

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

## Modul `mobile/lib/data/remote/food_api_client.dart`

<a id="symbol-bfba238ff34a72a4"></a>
### `_jeKodPretizeni`

**ID:** `SYMBOL-bfba238ff34a72a4` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:15`

```dart
bool _jeKodPretizeni(Object? kod)
```

Rozhodne, zda strojový kód patří k jednotné mobilní zprávě o nedostupné databázi.

**Vstupy, výsledek, účinky a meze:** Přijímá Object? a porovná jej rovností se dvěma string konstantami: off_rate_limited a off_unavailable. Null, jiný text, jiná velikost písmen, seznam či číslo nevyhoví. Bez převodu toString, trimu nebo I/O. Samotný kód neověřuje HTTP 503; to dělá volající jePretizeniDatabazeVyrobku.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).

<a id="symbol-43a3c0a80b5ec23d"></a>
### `jePretizeniDatabazeVyrobku`

**ID:** `SYMBOL-43a3c0a80b5ec23d` · **Umístění:** `mobile/lib/data/remote/food_api_client.dart:19`

```dart
bool jePretizeniDatabazeVyrobku(DioException e)
```

Rozpozná konkrétní odpověď o vlastním limitu nebo nedostupnosti externí databáze výrobků.

**Vstupy, výsledek, účinky a meze:** Vstup DioException. Vyžaduje response.statusCode==503 a data typu Map. Helper _jeKodPretizeni přijímá off_rate_limited nebo off_unavailable v error přímo či v detail Map. Jiný error nahoře nebrání shodě uvnitř; case-sensitive. Samotné status_code v JSON, jiný HTTP status, HTML nebo jiná hodnota nestačí. Bez I/O; volá najdiPotravinuPodleKodu. Oba kódy vedou na stejnou mobilní větu, přesto mají jiný provozní původ a počítání.

**Souvislosti:** [Výběr zdroje a životní cyklus](../../technika/skener-potravin.md), [karta potraviny](../../technika/karta-potraviny.md), [klient a datové typy](potraviny-klient.md).


**Platnost dotčených modulů:** jednotky skeneru byly porovnány se zdrojem 31. října 2026 (revize `246f4a2d`). Text výběru zdroje, převodů cache a stránky `BarcodeScannerPage` je shodný s dříve ověřeným zdrojem; ostatní jednotky stavu obrazovky jsou nové nebo změněné změnou RUN4-ZX a mají jen statický výklad. Starší nezměněné větve mají zachovaný rozsah a důkazy; [nové cílené výsledky](../../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac) se nepovažují za celý Flutter ani úplný projektový test.
