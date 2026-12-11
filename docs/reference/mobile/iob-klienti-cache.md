# Mobilní parametry IOB: služba cache a oba API klienti

[Reference](../README.md) · [Životní cyklus a souběh](../../technika/iob-mobil.md) · [Serverové parametry](../../technika/iob-parametry.md)

Všech 52 symbolů tří celých modulů. Původní kód vykonán s paměťovými prefs/Dio a řízeným souběhem; žádný skutečný účet, server ani diskové úložiště.

## Modul `mobile/lib/core/services/iob_parametry_service.dart`

<a id="symbol-3b66f2330ec53ca7"></a>
### `IobParametryService`

**ID:** `SYMBOL-3b66f2330ec53ca7` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:14`

```dart
class IobParametryService
```

Spojuje serverové nastavení aktivního inzulinu, místní cache a statický kalkulátor.

**Vstupy, výsledek, účinky a meze:** Paměť obsahuje poslední serverovou odpověď, čas načtení, čas pokusu při návratu a sdílený probíhající GET. Cache je iob_parametry_cache_v1 s verzí, user_id, tabulkou a UTC časem. Čerstvost 1 hodina, brzda návratu 1 minuta. Poslouchá generaci účtu. Většina čtení chyby potlačí, uložení je propouští. Ochrana generací není atomická přes všechny await; prokázané meze jsou v technickém průchodu.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-70ae7402db228989"></a>
### `IobParametryService.new`

**ID:** `SYMBOL-70ae7402db228989` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:37`

```dart
IobParametryService({
    IobNastaveniApiClient Function()? api,
    Future<SharedPreferences> Function()? prefs,
    DateTime Function()? now,
  })  : _api = api ??
            (() => IobNastaveniApiClient(
                  dio: GetIt.instance<ApiClient>().dio,
                )),
        _prefs = prefs ?? SharedPreferences.getInstance,
        _now = now ?? DateTime.now
```

Vytvoří službu s běžnými nebo výslovně vloženými závislostmi.

**Vstupy, výsledek, účinky a meze:** Volitelné factory API, async prefs a hodiny. Výchozí API bere Dio z GetIt, prefs přes SharedPreferences.getInstance, čas DateTime.now. Hned registruje _onZmenaUctu na generationListenable; nesbírá data ani nespouští první GET. Vlastník musí při nahrazení instance odstranit posluchač.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-294e69a67fe1e00b"></a>
### `IobParametryService.new.@callback:1`

**ID:** `SYMBOL-294e69a67fe1e00b` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:42`

```dart
()
```

Odloží vytvoření běžného HTTP klienta až do potřeby síťového volání.

**Vstupy, výsledek, účinky a meze:** Bez parametrů vrátí IobNastaveniApiClient s Dio z registrovaného ApiClient. Chybějící GetIt závislost může vyhodit; _obnov ji potlačí, uloz propustí. Samotná factory ještě neodesílá požadavek.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-effd3f97db5fb7d8"></a>
### `IobParametryService.instance`

**ID:** `SYMBOL-effd3f97db5fb7d8` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:52`

```dart
static IobParametryService get instance
```

Poskytne jedinou sdílenou instanci služby v aktuálním isolate.

**Vstupy, výsledek, účinky a meze:** Lazy getter vytvoří službu jen při null _instance. Volají main, MainScaffold a nastavení. Nejde o sdílení mezi isolates ani o automatické načtení parametrů.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-d1e1ccbb0aaa3341"></a>
### `IobParametryService.overrideInstance`

**ID:** `SYMBOL-d1e1ccbb0aaa3341` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:56`

```dart
static void overrideInstance(IobParametryService? value)
```

Nahradí sdílenou instanci pro izolované ověření.

**Vstupy, výsledek, účinky a meze:** Nullable služba: předchozí instanci dispose, pak přiřadí value. Null znamená, že příští getter vytvoří běžnou službu. Neprovádí reset kalkulátoru, cache ani zrušení již běžící Future.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-b1056b2d5ecc5a55"></a>
### `IobParametryService.posledni`

**ID:** `SYMBOL-b1056b2d5ecc5a55` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:82`

```dart
IobNastaveni? get posledni
```

Vrátí poslední serverovou odpověď použitou touto instancí během běhu.

**Vstupy, výsledek, účinky a meze:** IobNastaveni?; samotné načtení cache ji nenaplní. Při změně generace či smazCache se vynuluje. Nenahrazuje kontrolu aktivního účtu ani stáří.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-90e77f6480c084f7"></a>
### `IobParametryService.nactenoV`

**ID:** `SYMBOL-90e77f6480c084f7` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:85`

```dart
DateTime? get nactenoV
```

Zpřístupní čas, vůči němuž služba rozhoduje o čerstvosti parametrů.

**Vstupy, výsledek, účinky a meze:** DateTime? z _now při odpovědi serveru nebo z uloženého nacteno_v při cache. Neplatná datace může dát null, aniž by znemožnila použití cache. Jde o čas načtení, nikoli čas platnosti každého historického podtypu.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-fff92f2c06f99bcd"></a>
### `IobParametryService.dispose`

**ID:** `SYMBOL-fff92f2c06f99bcd` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:88`

```dart
void dispose()
```

Odpojí službu od budoucích oznámení generace účtu.

**Vstupy, výsledek, účinky a meze:** Odstraní _onZmenaUctu z posluchačů. Nemaže stav, neoznačuje službu jako nepoužitelnou a neruší probíhající HTTP Future; její pozdější odpověď se při stále platné generaci může použít.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-31fb4b14e87cc0af"></a>
### `IobParametryService._onZmenaUctu`

**ID:** `SYMBOL-31fb4b14e87cc0af` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:92`

```dart
void _onZmenaUctu()
```

Zahodí aktuální paměť parametrů při změně účtu či relace.

**Vstupy, výsledek, účinky a meze:** Vynuluje posledni, nactenoV a marker _bezici, pak resetuje kalkulátor. Nemění _posledniNavrat, nemaže cache a nezruší skutečný síťový požadavek. Reset markeru umožní nový GET; starý whenComplete může později zasáhnout marker nové operace.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-efc21838d1c3cd0e"></a>
### `IobParametryService._aktivniUcet`

**ID:** `SYMBOL-efc21838d1c3cd0e` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:102`

```dart
Future<int?> _aktivniUcet(SharedPreferences prefs)
```

Přečte skutečně uložené ID účtu pro vazbu cache.

**Vstupy, výsledek, účinky a meze:** Přijímá prefs a async vrací int? ze známého klíče AccountScope. Nepoužívá fallback userId=1. Při výjimce null. Getter je synchronní, ale async návrat vytváří await hranici v nadřazené metodě; neváže ID ke konkrétní generaci.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-3f147bb758bf0fe5"></a>
### `IobParametryService.nactiZCache`

**ID:** `SYMBOL-3f147bb758bf0fe5` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:110`

```dart
Future<bool> nactiZCache()
```

Pokusí se před prvními výpočty použít místně uložené serverové parametry.

**Vstupy, výsledek, účinky a meze:** Načte neprázdný JSON objekt, await ID a porovná jeho hodnotu s celočíselným user_id cache. Cizí/neznámou cache odstraní a vrátí false. String verze a použitelná tabulka → nastaví kalkulátor, načte volitelný čas a vrátí true; _posledni zůstává prázdné. Nekontroluje stáří ani generaci po await. Všechny výjimky potlačí do false; neplatná cache téhož účtu zůstává uložená. Řízené přepnutí při await může umožnit použití dříve porovnané identity.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-8dbe667011e2b490"></a>
### `IobParametryService.obnovKdyzTreba`

**ID:** `SYMBOL-8dbe667011e2b490` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:141`

```dart
Future<void> obnovKdyzTreba()
```

Obnoví hodnoty, pokud dosud nejsou načtené nebo už nejsou čerstvé.

**Vstupy, výsledek, účinky a meze:** Bez vstupů. Vrátí se jen při načteném kalkulátoru, známém čase a stáří<1 h; čas z budoucnosti je podle stejného pravidla čerstvý. Jinak await sdílený GET; při null a nenahraném kalkulátoru zkusí cache. Pokud už paměť načtená je, síťová chyba ji nepřepíše cache. MainScaffold volá také každých 15 minut.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-d8c071abc4af6aef"></a>
### `IobParametryService.priNavratuDoPopredi`

**ID:** `SYMBOL-d8c071abc4af6aef` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:155`

```dart
Future<void> priNavratuDoPopredi()
```

Při návratu aplikace vyžádá aktuální sadu s minutovým omezením opakování.

**Vstupy, výsledek, účinky a meze:** Pokud od předchozího pokusu uplynulo méně než minuta, skončí. Čas pokusu nastaví před GET, takže i neúspěšný pokus je omezený. Přesná minuta obnovuje. Při null a nenahraných hodnotách zkusí cache. Brzda přežívá změnu generace účtu; tato metoda nepoužívá hodinovou podmínku čerstvosti.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-a2fb4753f472abad"></a>
### `IobParametryService.obnovZeServeru`

**ID:** `SYMBOL-a2fb4753f472abad` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:169`

```dart
Future<IobNastaveni?> obnovZeServeru()
```

Sdílí běžný souběžný požadavek na nastavení mezi více volajícími.

**Vstupy, výsledek, účinky a meze:** Vrací existující _bezici, nebo uloží _obnov().whenComplete. V normálním průchodu se vrací stejná Future. Přepnutí generace marker vyprázdní bez zrušení starého požadavku; následné dokončení starého může vyprázdnit i marker nového. Nejde tedy o bezpodmínečné omezení na jediný požadavek napříč přepnutím účtu.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-d029ffa0d2147ab9"></a>
### `IobParametryService.obnovZeServeru.@whenComplete:1`

**ID:** `SYMBOL-d029ffa0d2147ab9` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:172`

```dart
()
```

Po dokončení GET uvolní marker sdíleného požadavku.

**Vstupy, výsledek, účinky a meze:** Bez ohledu na úspěch či chybu nastaví _bezici=null. Nekontroluje, zda marker stále patří této konkrétní Future. Řízený scénář potvrzuje možnost odstranění markeru novějšího požadavku.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-73c59c841eddf8bd"></a>
### `IobParametryService._obnov`

**ID:** `SYMBOL-73c59c841eddf8bd` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:175`

```dart
Future<IobNastaveni?> _obnov()
```

Načte a použije nastavení, pokud se během samotného GET nezměnila generace účtu.

**Vstupy, výsledek, účinky a meze:** Zachytí generaci, zavolá API nacti s receive timeout 15 s. Po odpovědi při neplatné generaci vrací null; jinak await _pouzij a vrátí odpověď. Výjimku zaloguje a vrátí null. Generaci už nekontroluje uvnitř pozdějších await perzistence. Null není potvrzení prázdného nastavení serveru.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-c0802b7e473123fc"></a>
### `IobParametryService.uloz`

**ID:** `SYMBOL-c0802b7e473123fc` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:188`

```dart
Future<IobNastaveni> uloz({
    required List<IobPolozkaUlozit> polozky,
    required String predvolba,
    String? poznamka,
  })
```

Odešle požadovanou sadu serveru a použije jeho potvrzenou odpověď.

**Vstupy, výsledek, účinky a meze:** Povinné List\<IobPolozkaUlozit> a string predvolba, volitelná poznámka. Zachytí generaci před PUT; při stále stejné generaci await _pouzij. Vždy však vrací obdrženou IobNastaveni, i když už generace není platná. Síťové, validační a parserové chyby propouští editoru. Nemá vlastní sdílení požadavků ani timeout navíc.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-581a02e33ff749ca"></a>
### `IobParametryService._pouzij`

**ID:** `SYMBOL-581a02e33ff749ca` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:206`

```dart
Future<void> _pouzij(IobNastaveni n)
```

Předá serverovou odpověď kalkulátoru a pokusí se ji uložit pro další start bez sítě.

**Vstupy, výsledek, účinky a meze:** Nejprve synchronně nastaví tabulku a verzi, _posledni a čas _now. Až potom await prefs a await aktuální uložené ID, s nímž serializuje cache včetně UTC času. Bez ID nezapisuje; chybu zápisu chytá a návratové false ignoruje. Neověřuje znovu generaci. Řízeným přepnutím během await lze starou odpověď uložit pod nové ID; reset paměti při změně účtu tomu pozdějšímu zápisu nezabrání.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-fd3d5996d5d5f214"></a>
### `IobParametryService.smazCache`

**ID:** `SYMBOL-fd3d5996d5d5f214` · **Umístění:** `mobile/lib/core/services/iob_parametry_service.dart:229`

```dart
Future<void> smazCache({SharedPreferences? prefs})
```

Vrátí paměť do nenahraného stavu a pokusí se odstranit místní cache.

**Vstupy, výsledek, účinky a meze:** Volitelné již otevřené prefs, jinak await factory. První krok _onZmenaUctu resetuje paměť; poté remove(prefKlic). Výjimku potlačí a bool false nevyhodnotí. Sám nemění generaci a neruší probíhající operace. Přepnutí účtu má také vlastní hromadný úklid téhož klíče; komentář neznamená, že všechny cesty volají právě tuto metodu.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

## Modul `mobile/lib/data/remote/iob_nastaveni_api_client.dart`

<a id="symbol-7457734e1fe800a7"></a>
### `IobPolozka`

**ID:** `SYMBOL-7457734e1fe800a7` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:6`

```dart
class IobPolozka
```

Uchovává podrobnosti aktuálního řádku nastavení jednoho podtypu pro editor.

**Vstupy, výsledek, účinky a meze:** Subtyp, DIA/peak v minutách, zdroj a označení předvolby, volitelná platnost od a poznámka. Číselná tabulka pro výpočet je v odpovědi samostatně. Objekt řádku sám neprokazuje matematickou ani klinickou platnost.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-1ed96e07af4c8e5d"></a>
### `IobPolozka.new`

**ID:** `SYMBOL-1ed96e07af4c8e5d` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:14`

```dart
const IobPolozka({
    required this.subtyp,
    required this.diaMin,
    required this.peakMin,
    required this.zdroj,
    required this.predvolba,
    this.platneOd,
    this.poznamka,
  })
```

Vytvoří detailní řádek z již připravených polí.

**Vstupy, výsledek, účinky a meze:** Povinné string subtyp/zdroj/predvolba a int diaMin/peakMin, nullable DateTime platneOd a string poznamka. Const konstruktor nevaliduje rozsahy, enumy ani soulad s výpočetní tabulkou; bez vedlejšího účinku.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-4fbc84a8c58412ea"></a>
### `IobPolozka.fromJson`

**ID:** `SYMBOL-4fbc84a8c58412ea` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:36`

```dart
static IobPolozka? fromJson(Object? raw)
```

Převede jeden detailní serverový řádek, nebo jej vynechá jako nečitelný.

**Vstupy, výsledek, účinky a meze:** Neobjekt, chybějící string insulin_subtype nebo nečíselné dia_min/peak_min → null. Čísla konvertuje toInt a zlomky ořízne; nefinite hodnoty mohou vyhodit. Zdroj/předvolba bez stringu jsou prázdné, poznámka bez stringu null. ISO čas tryParse a toLocal, neplatný null. Nevaliduje známý subtyp ani rozsahy.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-f0215ff7f0c04af0"></a>
### `IobVarovani`

**ID:** `SYMBOL-f0215ff7f0c04af0` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:56`

```dart
class IobVarovani
```

Přenáší nezablokující serverovou hlášku po uložení nastavení.

**Vstupy, výsledek, účinky a meze:** String kod/zprava a nullable subtyp. Editor skládá zprávy do oznámení o uložení; existence varování neznamená odmítnutí PUT.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-8f4ed3987ad9b541"></a>
### `IobVarovani.new`

**ID:** `SYMBOL-8f4ed3987ad9b541` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:58`

```dart
const IobVarovani({required this.kod, this.subtyp, required this.zprava})
```

Vytvoří serverové varování z předaných hodnot.

**Vstupy, výsledek, účinky a meze:** Povinný kod a zprava, volitelný subtyp. Bez normalizace, validace a vedlejších účinků.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-aaf615cad0d48411"></a>
### `IobVarovani.fromJson`

**ID:** `SYMBOL-aaf615cad0d48411` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:64`

```dart
static IobVarovani? fromJson(Object? raw)
```

Převede čitelnou položku varování z odpovědi.

**Vstupy, výsledek, účinky a meze:** Neobjekt či nestringový kod → null. Zprava bez stringu používá kod. Subtyp se přímo přetypuje as String?, takže jiný nenulový typ vyhodí a může přerušit celé parsování nastavení. Nevytváří vlastní překlad zprávy.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-3dc344f83b961f30"></a>
### `IobNastaveni`

**ID:** `SYMBOL-3dc344f83b961f30` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:76`

```dart
class IobNastaveni
```

Představuje společnou odpověď GET i PUT nastavení IOB.

**Vstupy, výsledek, účinky a meze:** Obsahuje verzi, příznak bezNastaveni, úplnou tabulku, podrobné řádky a varování. bezNastaveni znamená serverovou náhradní šablonu při absenci řádků, ne absenci výpočetní tabulky. Kolekce nejsou konstruktorem hluboce kopírované; neplést s neměnnou kopií v kalkulátoru.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-59f7d433a0e86339"></a>
### `IobNastaveni.new`

**ID:** `SYMBOL-59f7d433a0e86339` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:78`

```dart
const IobNastaveni({
    required this.verze,
    required this.bezNastaveni,
    required this.parametry,
    required this.polozky,
    this.varovani = const <IobVarovani>[],
  })
```

Zabalí odpověď pro službu a editor.

**Vstupy, výsledek, účinky a meze:** Povinné verze, bezNastaveni, parametry a polozky; varovani výchozí prázdný const list. Konstruktor sám nezajišťuje úplnost či matematickou platnost tabulky, ty hlídá fromJson nebo kalkulátor.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-aedbfd68ac47a802"></a>
### `IobNastaveni.polozka`

**ID:** `SYMBOL-aedbfd68ac47a802` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:97`

```dart
IobPolozka? polozka(String subtyp)
```

Vyhledá detail nastavení zvoleného podtypu.

**Vstupy, výsledek, účinky a meze:** Přesná string shoda bez lowercase/trim, první odpovídající řádek; při absenci null. Duplicitní řádky neodmítá. Nečte síť ani neodvozuje detail z tabulky.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-cd972b3c0f9985ab"></a>
### `IobNastaveni.fromJson`

**ID:** `SYMBOL-cd972b3c0f9985ab` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:105`

```dart
static IobNastaveni fromJson(Object? raw)
```

Odmítne odpověď bez úplné výpočetní sady a vytvoří mobilní model.

**Vstupy, výsledek, účinky a meze:** Musí být Map a nenull verze s neprázdnou stringifikací; číslo verze je tedy přijato také. Tabulka jde přes iobTabulkaZJson, null znamená FormatException. Seznamy detailů a varování parsuje a zahodí null výsledky, ale neodchytí vyhozené parserové chyby. bez_nastaveni je true jen při skutečném bool true. Volitelné seznamy bez List jsou prázdné; pole nad tento model klient ignoruje.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-bd470cc745b38bb5"></a>
### `IobNastaveniOdmitnuto`

**ID:** `SYMBOL-bd470cc745b38bb5` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:141`

```dart
class IobNastaveniOdmitnuto
```

Rozliší serverové odmítnutí parametrů HTTP 422 od běžné síťové chyby.

**Vstupy, výsledek, účinky a meze:** Nese zprávu pro editor a seznam položkových kódů. Nevytváří výsledek úspěšného uložení ani automatické opakování.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-ee4aa920fea8537e"></a>
### `IobNastaveniOdmitnuto.new`

**ID:** `SYMBOL-ee4aa920fea8537e` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:144`

```dart
const IobNastaveniOdmitnuto(this.zprava, {this.kody = const <String>[]})
```

Vytvoří doménovou výjimku se zprávou a volitelnými kódy.

**Vstupy, výsledek, účinky a meze:** String zprava a List\<String> kody, výchozí prázdný const list. Žádný překlad nebo kontrola obsahu; zprávy přicházejí z parseru 422.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-5eaa45895e97695a"></a>
### `IobNastaveniOdmitnuto.toString`

**ID:** `SYMBOL-5eaa45895e97695a` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:149`

```dart
String toString()
```

Vytvoří technický řetězec výjimky pro diagnostiku.

**Vstupy, výsledek, účinky a meze:** Vrací název typu, seznam kódů a zprávu. Editor pro běžné odmítnutí používá přímo zprava, ne tento obal. Bez změny stavu.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-e7153af9451e41ad"></a>
### `IobPolozkaUlozit`

**ID:** `SYMBOL-e7153af9451e41ad` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:153`

```dart
class IobPolozkaUlozit
```

Popisuje jednu položku požadavku PUT.

**Vstupy, výsledek, účinky a meze:** String subtyp a nullable int DIA/peak. U předvolby vychozi mohou čísla chybět, protože server dosadí šablonu. Třída sama nevynucuje platnou kombinaci předvolby a čísel.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-9b95304a49a309bc"></a>
### `IobPolozkaUlozit.new`

**ID:** `SYMBOL-9b95304a49a309bc` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:155`

```dart
const IobPolozkaUlozit({required this.subtyp, this.diaMin, this.peakMin})
```

Připraví položku požadavku z hodnot editoru.

**Vstupy, výsledek, účinky a meze:** Povinný subtyp, nepovinná čísla; i neznámý subtyp či záporná čísla lze konstruktorem vytvořit. Validují se jinde. Bez vedlejšího účinku.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-17ef46c94338308c"></a>
### `IobPolozkaUlozit.toJson`

**ID:** `SYMBOL-17ef46c94338308c` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:163`

```dart
Map<String, dynamic> toJson()
```

Serializuje položku do přesných klíčů API.

**Vstupy, výsledek, účinky a meze:** Vždy insulin_subtype, dia_min a peak_min jen pokud nejsou null. Nezaměňuje vynechané číslo za nulu. Nevkládá poznámku ani předvolbu, ty jsou na úrovni celého požadavku.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-685ef8269a8c11d7"></a>
### `IobNastaveniApiClient`

**ID:** `SYMBOL-685ef8269a8c11d7` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:170`

```dart
class IobNastaveniApiClient
```

Zajišťuje síťový kontrakt nastavení uživatelova IOB.

**Vstupy, výsledek, účinky a meze:** Vložené Dio, cesta /api/v1/iob/nastaveni, GET a PUT. Autentizaci/interceptory dodává skutečné sdílené Dio; tento klient sám nevytváří token ani cache. Vrací typovaný model a vybrané chyby převádí na doménovou výjimku.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-9ddb8854be665c7c"></a>
### `IobNastaveniApiClient.new`

**ID:** `SYMBOL-9ddb8854be665c7c` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:171`

```dart
const IobNastaveniApiClient({required this.dio})
```

Uloží Dio připravené ostatní síťovou vrstvou.

**Vstupy, výsledek, účinky a meze:** Povinná instance Dio, const konstruktor; okamžitě nic neodesílá. Sdílí její konfiguraci, hlavičky a zacházení s chybami.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-a8740bbcaa50d74f"></a>
### `IobNastaveniApiClient.nacti`

**ID:** `SYMBOL-a8740bbcaa50d74f` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:177`

```dart
Future<IobNastaveni> nacti({Duration? timeout})
```

Načte aktuální úplné nastavení ze serveru.

**Vstupy, výsledek, účinky a meze:** GET<Map<String,dynamic>> na společnou cestu, Options(receiveTimeout:timeout), pak IobNastaveni.fromJson. Volitelný timeout se týká této přijímací volby, nikoli vlastní celkové lhůty Future. Síťové i parserové chyby propouští; služba je následně převádí na null.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-a2091fa46c6b8c83"></a>
### `IobNastaveniApiClient.uloz`

**ID:** `SYMBOL-a2091fa46c6b8c83` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:187`

```dart
Future<IobNastaveni> uloz({
    required List<IobPolozkaUlozit> polozky,
    required String predvolba,
    String? poznamka,
  })
```

Odešle položky a zvolenou předvolbu a načte skutečně vrácenou serverovou sadu.

**Vstupy, výsledek, účinky a meze:** PUT obsahuje seznam serializovaných položek, predvolba a poznamka i při null. Nepřidává vlastní timeout ani kontrolu hodnot. Úspěšné tělo parsuje jako IobNastaveni. DioException se statusem 422 převádí přes odmitnutiZOdpovedi; ostatní Dio chyby znovu vyhodí. Parserové chyby úspěšné odpovědi rovněž propouští.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-6f2a33dac95ca6de"></a>
### `IobNastaveniApiClient.uloz.@map:1`

**ID:** `SYMBOL-6f2a33dac95ca6de` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:198`

```dart
(p)
```

Převede jednotlivé požadované nastavení do JSON položky.

**Vstupy, výsledek, účinky a meze:** Callback IobPolozkaUlozit → toJson. Nemění pořadí, neodstraňuje duplicity, nic neukládá. Výsledný list je tělo polozky v PUT.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-8b597ee7b7c0023b"></a>
### `IobNastaveniApiClient.odmitnutiZOdpovedi`

**ID:** `SYMBOL-8b597ee7b7c0023b` · **Umístění:** `mobile/lib/data/remote/iob_nastaveni_api_client.dart:212`

```dart
static IobNastaveniOdmitnuto odmitnutiZOdpovedi(Object? data)
```

Vysvětlí strukturovanou chybu 422 i přes odlišné obaly serveru.

**Vstupy, výsledek, účinky a meze:** Přednost má error Map, potom detail Map, potom samotné tělo s chyby List nebo zprava String, jinak detail??error. Z mapy sbírá string kody a zpravy položek; hlavní neprázdnou zprávu předsadí a spojí novými řádky. Bez textu vrací iob_parametry_neplatne. Neprázdný string detail použije přímo. Top-level kod a subtyp nepromítá; nestringový nenull detail může zastínit error string. Funkce vždy vrací doménovou výjimku, sama ji nevyhazuje.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

## Modul `mobile/lib/data/remote/iob_nabeh_api_client.dart`

<a id="symbol-504dd5bd2019b7e9"></a>
### `IobNabehOdhad`

**ID:** `SYMBOL-504dd5bd2019b7e9` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:3`

```dart
class IobNabehOdhad
```

Přenáší jeden informační výsledek odhadu vrcholu účinku pro podtyp.

**Vstupy, výsledek, účinky a meze:** Obsahuje stav/důvod, DIA a současný peak zachycený výpočtem, počty korekcí a dnů, fit, interval, hypotetický návrh, příznak ručního nastavení, požadovaná minima a čas výpočtu. Žádný z těchto údajů tento model automaticky neposílá do kalkulátoru nebo uložení nastavení.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-edfd6123bf284340"></a>
### `IobNabehOdhad.new`

**ID:** `SYMBOL-edfd6123bf284340` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:13`

```dart
const IobNabehOdhad({
    required this.subtyp,
    required this.stav,
    this.duvod,
    required this.diaMin,
    required this.peakAktualniMin,
    required this.nKorekci,
    required this.nDni,
    this.nabehFitMin,
    this.intervalOdMin,
    this.intervalDoMin,
    this.navrhMin,
    this.rucniNastaveni = false,
    this.minKorekci = 15,
    this.minDni = 10,
    this.spocitano,
  })
```

Vytvoří datový snímek odhadu pro kartu náběhu.

**Vstupy, výsledek, účinky a meze:** Povinný subtyp, stav, DIA, zachycený peak a počty; nullable odhad/interval/návrh/důvod/čas. Výchozí rucniNastaveni=false, minKorekci=15, minDni=10. Bez validace či výpočtu, bez vedlejšího účinku.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-6daeef1f97f6309f"></a>
### `IobNabehOdhad._int`

**ID:** `SYMBOL-6daeef1f97f6309f` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:51`

```dart
static int? _int(Object? v)
```

Převede číselné pole odhadu na celé číslo nebo zachová neznámou hodnotu.

**Vstupy, výsledek, účinky a meze:** Num → toInt s odříznutím zlomku, ostatní typy včetně číselného stringu → null. Infinity/NaN mohou při konverzi vyhodit. Neověřuje nezápornost ani rozsah.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-5e0c2bed3b3cda92"></a>
### `IobNabehOdhad.fromJson`

**ID:** `SYMBOL-5e0c2bed3b3cda92` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:53`

```dart
static IobNabehOdhad? fromJson(Object? raw)
```

Načte použitelný řádek informačního odhadu z JSONu.

**Vstupy, výsledek, účinky a meze:** Neobjekt nebo chybějící string subtyp/stav či číselné DIA/peak → null. Počty bez čísla default 0, minima 15/10, ostatní číselné odhady nullable. Ruční nastavení jen bool true; čas tryParse/toLocal a důvod jen string. Neověřuje enum stavů, známý subtyp, pořadí intervalu ani rozsahy; výjimky _int neodchytí.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-5d4a0da392fc2349"></a>
### `IobNabehOdpoved`

**ID:** `SYMBOL-5d4a0da392fc2349` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:85`

```dart
class IobNabehOdpoved
```

Sdružuje informaci o dostupnosti odhadů a jejich seznam.

**Vstupy, výsledek, účinky a meze:** Bool dostupne je samostatný údaj, nikoli odvození z délky seznamu. Pro jednotlivý zvolený inzulin může odhad chybět i při dostupném endpointu. Bez automatické změny parametrů.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-08bbf393a037e83b"></a>
### `IobNabehOdpoved.new`

**ID:** `SYMBOL-08bbf393a037e83b` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:87`

```dart
const IobNabehOdpoved({required this.dostupne, required this.odhady})
```

Zabalí dostupnost a seznam již připravených odhadů.

**Vstupy, výsledek, účinky a meze:** Obě pole povinná; list nepřevádí na hluboce neměnnou kopii. Nevaliduje vzájemnou konzistenci dostupnosti a obsahu.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-93158e567b1bbf63"></a>
### `IobNabehOdpoved.pro`

**ID:** `SYMBOL-93158e567b1bbf63` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:93`

```dart
IobNabehOdhad? pro(String subtyp)
```

Najde první odhad přesně odpovídající podtypu v editoru.

**Vstupy, výsledek, účinky a meze:** String subtyp → IobNabehOdhad?; porovnání bez lowercase/trim, při absenci null. Duplicitní odhady neřeší výběrem nejnovějšího času, pořadí určuje odpověď serveru.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-695a029137d1dd98"></a>
### `IobNabehOdpoved.fromJson`

**ID:** `SYMBOL-695a029137d1dd98` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:100`

```dart
static IobNabehOdpoved fromJson(Object? raw)
```

Načte přehled nebo vrátí výslovně nedostupný prázdný výsledek.

**Vstupy, výsledek, účinky a meze:** Neobjekt → dostupne=false, prázdný list. U mapy odhady List parsuje a filtruje null, ostatní typy seznamu jsou prázdné. dostupne jen skutečné bool true, nezávisle na seznamu. Výjimka parseru položky se propaguje volajícímu.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-42f152a3f5117c7e"></a>
### `IobNabehApiClient`

**ID:** `SYMBOL-42f152a3f5117c7e` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:114`

```dart
class IobNabehApiClient
```

Čte samostatný endpoint odhadu náběhu nanečisto.

**Vstupy, výsledek, účinky a meze:** Používá vložené Dio a cestu /api/v1/iob/nabeh-nanecisto. Má pouze čtecí metodu; neobsahuje PUT, přijetí návrhu ani předání odhadu do IobCalculator. Síťový požadavek může selhat a UI to musí odlišit od nuly.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-7b97d97fba6ee14d"></a>
### `IobNabehApiClient.new`

**ID:** `SYMBOL-7b97d97fba6ee14d` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:115`

```dart
const IobNabehApiClient({required this.dio})
```

Připojí klienta k existující síťové vrstvě.

**Vstupy, výsledek, účinky a meze:** Povinné Dio, const konstruktor bez okamžité sítě. Autentizace a společné interceptory patří předané instanci.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

<a id="symbol-fba6746fa3b45ac4"></a>
### `IobNabehApiClient.nacti`

**ID:** `SYMBOL-fba6746fa3b45ac4` · **Umístění:** `mobile/lib/data/remote/iob_nabeh_api_client.dart:121`

```dart
Future<IobNabehOdpoved> nacti({Duration? timeout})
```

Stáhne typovanou odpověď pro informační kartu editoru.

**Vstupy, výsledek, účinky a meze:** GET<Map<String,dynamic>> na cestu náběhu, volitelný receiveTimeout, potom IobNabehOdpoved.fromJson. Bez catch a bez vlastního celkového timeoutu. UI produkčně doplňuje samostatnou lhůtu celé Future; chyby nejsou automaticky zaměněné za odhad 0.

**Souvislosti:** [Služba, cache, změna účtu a API kontrakt](../../technika/iob-mobil.md), [analýza náběhu](../../technika/iob-nabeh.md).

