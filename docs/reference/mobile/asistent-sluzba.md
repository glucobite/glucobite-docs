# Reference služby asistenta katalogu

[Reference](../README.md) · [Řídicí průchod](../../technika/asistent-sluzba.md) · [Datové pomocníky](asistent-format-limit.md)

41 karet celého modulu a116izolovaných kontrol. Originální řízení a pomocné moduly, skutečný http MockClient, výslovná RAM náhrada SIWC a řízené streamy. Žádné skutečné přihlášení, síť, obrázky ani Flutter UI. [Vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/core/ai/asistent/asistent_katalogu.dart`

<a id="symbol-adfdebc9ceb43437"></a>
### `ZruseniDotazu`

**ID:** `SYMBOL-adfdebc9ceb43437` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:17`

```dart
class ZruseniDotazu
```

Přenáší jednorázový pokyn ke zrušení mezi UI a síťovou službou.

**Vstupy, výsledek, účinky a meze:** Vlastní Completer\<void>, nemá vazbu na účet ani reset. Odběratelé mohou sledovat bool nebo Future; samotná třída neuzavírá HTTP klienta.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-62119d400ef67eab"></a>
### `ZruseniDotazu.zruseno`

**ID:** `SYMBOL-62119d400ef67eab` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:21`

```dart
bool get zruseno
```

Oznámí, zda už byl vydán pokyn ke zrušení.

**Vstupy, výsledek, účinky a meze:** Vrací isCompleted vlastního Completeru; neříká, zda poskytovatel zastavil zpracování nebo byl síťový přenos skutečně ukončen.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-0638b7524e93e76a"></a>
### `ZruseniDotazu.kdyz`

**ID:** `SYMBOL-0638b7524e93e76a` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:22`

```dart
Future<void> get kdyz
```

Poskytne Future dokončené při zrušení.

**Vstupy, výsledek, účinky a meze:** Používá se jako abortTrigger i jako soupeřící Future v čekání. Bez pokynu zůstává čekat; přirozený úspěch dotazu jej sám nedokončuje.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-6889528148af2f6b"></a>
### `ZruseniDotazu.zrusit`

**ID:** `SYMBOL-6889528148af2f6b` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:24`

```dart
void zrusit()
```

Jednou oznámí všem posluchačům zrušení.

**Vstupy, výsledek, účinky a meze:** Pokud už dokončené, nic; jinak complete(). Idempotentní, bez vlastního HTTP, logu či úložiště.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-3c3e9cd57d9bee64"></a>
### `AsistentLog`

**ID:** `SYMBOL-3c3e9cd57d9bee64` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:29`

```dart
class AsistentLog
```

Sdružuje technické logování asistenta.

**Vstupy, výsledek, účinky a meze:** Povoluje událost, HTTP status, kód, ID požadavku a model. Datový obsah dotazu/odpovědi nemá samostatné parametry; událost ovšem musí být důvěryhodný statický text.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-4561af84c7f9b2b8"></a>
### `AsistentLog.udalost`

**ID:** `SYMBOL-4561af84c7f9b2b8` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:33`

```dart
static void udalost(
    String udalost, {
    int? status,
    String? kod,
    String? requestId,
    String? model,
  })
```

Vypíše technickou událost s upravenými volitelnými poli.

**Vstupy, výsledek, účinky a meze:** Kód, requestId a model čistí SiwcLog.bezpecnyKod (max 64 UTF-16, lowercase a dovolené znaky). Prázdný upravený req/model se vynechá; nenull kod, který se vyčistí na null, se vypíše jako kod=null. Samotný název události nečistí. Volá debugPrint; neukládá vlastní soubor.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-a7b928e8c3c42c2c"></a>
### `_HttpChyba`

**ID:** `SYMBOL-a7b928e8c3c42c2c` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:52`

```dart
class _HttpChyba
```

Interně odděluje HTTP odmítnutí od doménové chyby asistenta.

**Vstupy, výsledek, účinky a meze:** Nese povinný status a volitelné kod, param, detail, req. Tento typ zachytává smyčka automatických opakování; AsistentChyba ze streamu už do stejné smyčky nevstupuje.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-0774b55318c7e27f"></a>
### `_HttpChyba.new`

**ID:** `SYMBOL-0774b55318c7e27f` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:54`

```dart
const _HttpChyba(this.status, {this.kod, this.param, this.detail, this.req})
```

Převezme metadata odmítnuté HTTP odpovědi.

**Vstupy, výsledek, účinky a meze:** Bez vlastní validace nebo zkrácení; typ obvykle vytváří _rozebratChybu. Neukládá tělo požadavku.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-b56513bb68cbf9f4"></a>

### `AsistentKatalogu`

[Aktuální karta](asistent-shoda-jidla.md#symbol-b56513bb68cbf9f4) zahrnuje předávání katalogových názvů a neověřenou shodu.

<a id="symbol-e773c4f179409e14"></a>
### `AsistentKatalogu.new`

**ID:** `SYMBOL-e773c4f179409e14` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:75`

```dart
AsistentKatalogu({
    required SiwcSluzba siwc,
    http.Client? klient,
    AsistentLimit? limit,
    Future<void> Function(Duration)? cekej,
    DateTime Function()? hodiny,
    Duration limitOdpovedi = AsistentKonstanty.limitOdpovedi,
  })  : _siwc = siwc,
        _klient = klient ?? http.Client(),
        _limit = limit ?? AsistentLimit(hodiny: hodiny),
        _cekej = cekej ?? Future<void>.delayed,
        _hodiny = hodiny ?? DateTime.now,
        _limitOdpovedi = limitOdpovedi
```

Sestaví službu a umožní oddělené ověření závislostí.

**Vstupy, výsledek, účinky a meze:** Povinná SiwcSluzba, volitelný http.Client, AsistentLimit, čekání, hodiny a limit odpovědi. Default vlastní http klient, limit se stejnými injektovanými hodinami, Future.delayed, DateTime.now a120s. Injektované hodiny používá cache a defaultní počítadlo; síťové deadliny v metodách čtou přímo DateTime.now. Konstruktor síť nespouští.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-f49dbf7cb80de720"></a>
### `AsistentKatalogu.pozastavenoLimitemPlanu`

**ID:** `SYMBOL-f49dbf7cb80de720` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:104`

```dart
bool get pozastavenoLimitemPlanu
```

Vrátí místní příznak pozastaveného odesílání po limitu poskytovatele.

**Vstupy, výsledek, účinky a meze:** Je to bool jedné instance; neprovádí dotaz na skutečné využití. Nemá vlastní čas resetu ani vazbu na ID účtu.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-00301d042238ea0f"></a>
### `AsistentKatalogu.obnovitPoLimitu`

**ID:** `SYMBOL-00301d042238ea0f` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:108`

```dart
void obnovitPoLimitu()
```

Umožní po ruční akci znovu zkusit požadavek.

**Vstupy, výsledek, účinky a meze:** Nastaví příznak pauzy na false. Nemaže časy místního limitu, neobnovuje token, modely ani skutečnou kvótu poskytovatele.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-11a970bb290d6926"></a>
### `AsistentKatalogu.bezi`

**ID:** `SYMBOL-11a970bb290d6926` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:111`

```dart
bool get bezi
```

Zpřístupní, zda právě běží jeden uživatelský dotaz této instance.

**Vstupy, výsledek, účinky a meze:** Příznak obklopuje _spustit včetně přípravy a opakování. Samostatné nacistModely tento zámek nepoužívá.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-23af8e7f28daad02"></a>
### `AsistentKatalogu.zbyvaDotazu`

**ID:** `SYMBOL-23af8e7f28daad02` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:113`

```dart
Future<int> zbyvaDotazu()
```

Vrátí počet zbývajících místních dotazů.

**Vstupy, výsledek, účinky a meze:** Deleguje AsistentLimit.zbyva; žádná kontrola vzdálené kvóty ani rezervace. Výjimky úložiště se zachovají podle implementace limitu.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-8c021da2be76ab8a"></a>
### `AsistentKatalogu.casDoDalsihoDotazu`

**ID:** `SYMBOL-8c021da2be76ab8a` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:117`

```dart
Future<Duration?> casDoDalsihoDotazu()
```

Vrátí čekání z místního počítadla.

**Vstupy, výsledek, účinky a meze:** Deleguje casDoDalsiho; null znamená místní volnou pozici, nikoli potvrzenou dostupnost sítě, přihlášení či plánu.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-38d26455f20566d1"></a>
### `AsistentKatalogu.nacistModely`

**ID:** `SYMBOL-38d26455f20566d1` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:122`

```dart
Future<List<AiModel>> nacistModely({
    bool obnovit = false,
    ZruseniDotazu? zruseni,
  })
```

Načte nabídku modelů nebo použije odpovídající paměťovou cache.

**Vstupy, výsledek, účinky a meze:** Nejprve přečte nastavení/sub a hodiny. Cache platí při shodném sub a stáří<24h; záporné stáří po posunu hodin také projde. Čerstvá cache vrací stejný měnitelný seznam, bez kontroly tokenu nebo zrušení. Jinak získá token, GET /v1/models s Bearer/Accept JSON a abortTrigger, přečte tělo. První 401 vynutí jeden refresh, další chyba se mapuje;503 zde neopakuje. Nečitelný JSON či prázdný validní seznam → bezModelu. Úspěch uloží seznam, původní sub a čas odečtený před sítí. Souběžná načtení se neslučují a pozdější dokončení může přepsat cache starším výsledkem. Změnu účtu ani zrušení během čtení hotového těla před uložením znovu nekontroluje.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-4b04df7d732c51bc"></a>
### `AsistentKatalogu.zvolenyModel`

**ID:** `SYMBOL-4b04df7d732c51bc` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:190`

```dart
Future<String> zvolenyModel({ZruseniDotazu? zruseni})
```

Vybere model z nabídky a případně uloží novou volbu.

**Vstupy, výsledek, účinky a meze:** Přečte profil, čeká na nacistModely a zavolá vybratModel s původní uloženou volbou. Null → bezModelu. Při změně uloží model a webSearch=nevime a zaloguje; stejnou volbu nepřepisuje. Zápis SIWC se děje do profilu aktuálního v okamžiku zápisu, bez porovnání původního sub. Chyba zápisu se šíří.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-179be709926b74cd"></a>
### `AsistentKatalogu.zeptatSe`

**ID:** `SYMBOL-179be709926b74cd` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:207`

```dart
Future<AsistentOdpoved> zeptatSe(
    String text, {
    List<AsistentTah> historie = const <AsistentTah>[],
    ZruseniDotazu? zruseni,
    void Function(String text)? priTextu,
  })
```

Spustí textový dotaz uživatele.

**Vstupy, výsledek, účinky a meze:** Předává text, předchozí textové tahy, volitelné zrušení a callback průběžného textu do _spustit. Výstup AsistentOdpoved; funkce neprovádí katalogový import.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-00c0a16725790014"></a>
### `AsistentKatalogu.zeptatSeSFotkou`

**ID:** `SYMBOL-00c0a16725790014` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:226`

```dart
Future<AsistentOdpoved> zeptatSeSFotkou(
    String text, {
    required AsistentFotka fotka,
    List<AsistentTah> historie = const <AsistentTah>[],
    ZruseniDotazu? zruseni,
    void Function(String text)? priTextu,
  })
```

Spustí dotaz s již připravenou obrazovou přílohou.

**Vstupy, výsledek, účinky a meze:** Povinná AsistentFotka, text může být prázdný. Deleguje _spustit s totožnými dalšími volbami. Přípravu překódování U6-8 provádí UI předem; služba pouze kontroluje formát/velikost. Přílohu drží i pro automatická opakování téhož dotazu.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-6751f07c64c9b04f"></a>

### `AsistentKatalogu._spustit`

[Aktuální karta](asistent-shoda-jidla.md#symbol-6751f07c64c9b04f) zahrnuje předávání katalogových názvů a neověřenou shodu.

<a id="symbol-4ff09ffb818add69"></a>

### `AsistentKatalogu._zeptatSe`

[Aktuální karta](asistent-shoda-jidla.md#symbol-4ff09ffb818add69) zahrnuje předávání katalogových názvů a neověřenou shodu.

<a id="symbol-335e34a214d007bb"></a>
### `AsistentKatalogu._jeParamModelu`

**ID:** `SYMBOL-335e34a214d007bb` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:416`

```dart
static bool _jeParamModelu(String? param)
```

Odhadne, zda chybový parametr mluví o modelu.

**Vstupy, výsledek, účinky a meze:** True pro jakýkoli nenull řetězec obsahující po lowercase model. Není to přesné porovnání parametru model; například notamodel také projde.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-f43d753efe44cfda"></a>
### `AsistentKatalogu._jeChybaFotky`

**ID:** `SYMBOL-f43d753efe44cfda` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:419`

```dart
static bool _jeChybaFotky(_HttpChyba e)
```

Odhadne fotografickou chybu podle kódu nebo parametru.

**Vstupy, výsledek, účinky a meze:** Hledá image po lowercase v obou řetězcích, null nahrazuje prázdnem. Nesnaží se parsovat konkrétní strukturu cesty nebo zjistit, zda obraz ve skutečnosti byl vadný.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-66fe48df187e5c5d"></a>
### `AsistentKatalogu._chybaFotky`

**ID:** `SYMBOL-66fe48df187e5c5d` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:427`

```dart
static AsistentChyba _chybaFotky(_HttpChyba e)
```

Převede HTTP odmítnutí na chybu fotografické přílohy.

**Vstupy, výsledek, účinky a meze:** Vytváří fotkaNepodporovana, zachovává kod/status/req a vynechá detail/param. Nenabízí automaticky další formát a samo nic neopakuje.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-1e121ee142532442"></a>
### `AsistentKatalogu._jedenPozadavek`

**ID:** `SYMBOL-1e121ee142532442` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:436`

```dart
Future<(StavOdpovedi, String?)> _jedenPozadavek(
    Map<String, Object?> telo, {
    required String token,
    required ZruseniDotazu zruseni,
    void Function(String text)? priTextu,
  })
```

Odešle jeden POST a čeká na zakončení jedné streamované odpovědi.

**Vstupy, výsledek, účinky a meze:** Vytvoří nový deadline aktuální systémový čas+limit, AbortableRequest s tokenem zrušení, Bearer, JSON Content-Type a Accept text/event-stream. Po _odeslat převezme requestId. Ne 200 přečte tělo a vyhodí _HttpChyba. U200 poslouchá parsovatSse, sleduje stav, timer a zrušení. Po ukončení ruší timer. Hotovo vrací stav/ID, incomplete doménovou chybu s důvodem, failed už mapovanou AsistentChyba se zeStreamu=true, konec bez terminálu preruseno. Neposílá odpovědi na nástroj zpět serveru a neposkytuje absolutní deadline přes více pokusů. Výjimka uživatelského callbacku není explicitně zachycena uvnitř onData.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-662b311ae4ed296a"></a>
### `AsistentKatalogu._jedenPozadavek.skoncit`

**ID:** `SYMBOL-662b311ae4ed296a` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:466`

```dart
void skoncit([AsistentChyba? chyba])
```

Jednou dokončí čekání a požádá o zrušení odběru SSE.

**Vstupy, výsledek, účinky a meze:** Pokud Completer už dokončen, nic. Jinak complete nebo completeError a unawaited(sub.cancel()). Nečeká na skutečné ukončení odběru a nezavírá celý http klient. Opožděné další pokyny na dokončený Completer ignoruje.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-003d08f381164741"></a>
### `AsistentKatalogu._jedenPozadavek.@listen:1`

**ID:** `SYMBOL-003d08f381164741` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:477`

```dart
(u)
```

Předá událost stavovému parseru a případně skončí.

**Vstupy, výsledek, účinky a meze:** Parser může aktualizovat text přes priTextu; při true volá skoncit bez chyby a další rozlišení určuje stav.konec. Výjimky callbacku se zde samostatně nemapují.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-ca4df7536d1a8e2a"></a>
### `AsistentKatalogu._jedenPozadavek.@onError:1`

**ID:** `SYMBOL-ca4df7536d1a8e2a` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:480`

```dart
(Object _)
```

Mapuje chybu přenosového streamu.

**Vstupy, výsledek, účinky a meze:** Pokud je token zrušení dokončen, zruseno, jinak preruseno. Přidá známé ID požadavku; původní obsah výjimky neukazuje a končí přes skoncit.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-8da090b1945e6cef"></a>
### `AsistentKatalogu._jedenPozadavek.@Timer:1`

**ID:** `SYMBOL-8da090b1945e6cef` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:492`

```dart
()
```

Ukončí čekání při vypršení limitu tohoto pokusu.

**Vstupy, výsledek, účinky a meze:** Vytvoří casovyLimit se známým requestId. Nastaven na zbytek deadlinu po hlavičkách, záporný zbytek nula. Neoznamuje zruseni.zrusit a nezjišťuje stav zpracování u poskytovatele.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-3d1e92e5bd9ecac5"></a>
### `AsistentKatalogu._jedenPozadavek.@then:1`

**ID:** `SYMBOL-3d1e92e5bd9ecac5` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:498`

```dart
(_)
```

Reaguje na ruční zrušení v průběhu SSE.

**Vstupy, výsledek, účinky a meze:** Dokončí čekání chybou zruseno s requestId; skoncit chrání dvojí dokončení. Posluchač Future není odregistrovatelný jako streamová subscription, pozdní zrušení tedy zavolá již neúčinné skoncit.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-7b68814d8c1674f3"></a>
### `AsistentKatalogu._odeslat`

**ID:** `SYMBOL-7b68814d8c1674f3` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:533`

```dart
Future<http.StreamedResponse> _odeslat(
    http.BaseRequest req,
    ZruseniDotazu zruseni,
    DateTime konec,
  )
```

Čeká na HTTP hlavičky, zrušení nebo deadline.

**Vstupy, výsledek, účinky a meze:** Nejprve kontrola tokenu, potom Future.any klient.send a zrušení, celé s timeout zbývajícího systémového času. AsistentChyba zachová; TimeoutException → casovyLimit; jiné chyby → zruseno při dokončeném tokenu, jinak sit a log. Timeout sám nedokončí abortTrigger a neuzavře klienta; opožděný send se může dál dokončit.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-855f0eb298a1153e"></a>
### `AsistentKatalogu._odeslat.@then:1`

**ID:** `SYMBOL-855f0eb298a1153e` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:545`

```dart
(_)
```

Přemění dokončení tokenu zrušení na chybu čekání na hlavičky.

**Vstupy, výsledek, účinky a meze:** Vyhodí AsistentChyba(zruseno) jako soupeřící Future. Skutečnou podporu abortu zajišťuje zvolený HTTP klient; tato větev pouze ukončuje čekání volajícího.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-35856e477a1c78da"></a>
### `AsistentKatalogu._precist`

**ID:** `SYMBOL-35856e477a1c78da` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:560`

```dart
Future<String> _precist(
    http.StreamedResponse odp,
    ZruseniDotazu zruseni,
  )
```

Přečte celé nestreamové tělo modelů nebo chyby.

**Vstupy, výsledek, účinky a meze:** Odpověď stream.toBytes s vlastním 10s timeoutem, UTF-8 allowMalformed=true. Čtení nemá limit velikosti a přímo nesoutěží se zrušením. Teprve při výjimce zkontroluje token: zruseno má přednost, jinak u status 200 chyba sit s ID, u ne 200 vrátí prázdný text. Proto úspěšně dočtené tělo může projít i po zrušení a celková doba může překročit původní deadline hlaviček.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-6cc5f73c4c9cd803"></a>
### `AsistentKatalogu._req`

**ID:** `SYMBOL-6cc5f73c4c9cd803` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:579`

```dart
static String? _req(Map<String, String> h)
```

Vyčistí identifikátor odpovědi z hlaviček.

**Vstupy, výsledek, účinky a meze:** Hledá přesný klíč x-request-id v dodané mapě a volá SiwcLog.bezpecnyKod. Sám neprovádí normalizaci názvů hlaviček. Výstup null nebo upravený kód do logu/UI.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-9b3e2ac7ef8687aa"></a>
### `AsistentKatalogu._rozebratChybu`

**ID:** `SYMBOL-9b3e2ac7ef8687aa` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:582`

```dart
static _HttpChyba _rozebratChybu(http.StreamedResponse odp, String telo)
```

Vybere pouze potřebná metadata HTTP chyby.

**Vstupy, výsledek, účinky a meze:** Dekóduje JSON Map; error/Map bere code nebo při null type, param jen String; error/String se stane kódem. Kořenové detail/String ořízne na 300 UTF-16. Nečitelné JSON ignoruje. Kód a requestId čistí; param nad 200 UTF-16 zahodí, jinak zachová bez lowercase. Neukládá kompletní tělo ani provider error.message.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-d8478b90d2310fcb"></a>
### `AsistentKatalogu._statusZKodu`

**ID:** `SYMBOL-d8478b90d2310fcb` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:615`

```dart
static int _statusZKodu(String? kod)
```

Přiřadí orientační HTTP analog známému streamovému kódu.

**Vstupy, výsledek, účinky a meze:** Usage limit →429, user_not_eligible →403, usage_unavailable/user_unavailable →503, vše ostatní 0. Toto číslo není skutečný HTTP stav streamu a _mapovat se zeStreamu jej ve veřejné chybě vynechá.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-3a4c4408be1000bc"></a>
### `AsistentKatalogu._mapovat`

**ID:** `SYMBOL-3a4c4408be1000bc` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:625`

```dart
static AsistentChyba _mapovat(_HttpChyba e, {bool zeStreamu = false})
```

Převede HTTP nebo streamovou chybu na důvod pro UI.

**Vstupy, výsledek, účinky a meze:** Přednost mají známé kódy: kvóta, nárok, dostupnost, unsupported podle model-parametru, invalid_user, route_not_supported/invalid_client a prefix chatpass_v2_. Neznámý streamový kód → chybaOpenAi bez HTTP statusu. Jinak fallback status 401/přihlášení,403/odmitnuto,429/limit,503/nedostupne, ostatní/chybaOpenAi. Samo neprovádí refresh, retry ani změnu pauzy.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-3d7ebad920f08f14"></a>
### `AsistentKatalogu._mapovat.ch`

**ID:** `SYMBOL-3d7ebad920f08f14` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:628`

```dart
AsistentChyba ch(AsistentDuvod d)
```

Sestaví doménovou chybu se společnými metadaty.

**Vstupy, výsledek, účinky a meze:** Zachová kód a requestId; skutečný HTTP status jen při zeStreamu=false. Detail převezme pouze pro odmitnuto, ostatní důvody jej nemají.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-5adc5948276e61af"></a>
### `AsistentKatalogu._token`

**ID:** `SYMBOL-5adc5948276e61af` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:670`

```dart
Future<String> _token({bool vynutitObnovu = false})
```

Získá platný SIWC access token a sjednotí jeho chyby pro asistenta.

**Vstupy, výsledek, účinky a meze:** Deleguje platnyAccessToken s volbou vynutitObnovu. SiwcChyba neprihlaseno/chybiOpravneni/sit/serverOpenAi/chybaKonfigurace převádí na odpovídající důvody; ostatní SIWC důvody na prihlaseniNeplati. Zachová kod/httpStatus/siwcDuvod. Jiné výjimky se šíří, token se neloguje.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-52f7c5fe0c8c003e"></a>
### `AsistentKatalogu._kontrolaZruseni`

**ID:** `SYMBOL-52f7c5fe0c8c003e` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:692`

```dart
static void _kontrolaZruseni(ZruseniDotazu z)
```

Ukončí dané místo řídicího toku, pokud už uživatel zrušil dotaz.

**Vstupy, výsledek, účinky a meze:** Dokončený token → AsistentChyba(zruseno), jinak bez účinku. Nezajišťuje nepřetržitou kontrolu mezi jednotlivými místy.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.

<a id="symbol-8977f4fa93b85578"></a>
### `AsistentKatalogu._pockat`

**ID:** `SYMBOL-8977f4fa93b85578` · **Umístění:** `mobile/lib/core/ai/asistent/asistent_katalogu.dart:696`

```dart
Future<void> _pockat(Duration d, ZruseniDotazu zruseni)
```

Umožní přerušit čekání mezi HTTP opakováními.

**Vstupy, výsledek, účinky a meze:** Future.any injektovaného čekání a tokenu zrušení; potom znovu kontrola zrušení. Nezastavuje samotný podkladový delay a nevytváří další pokus, ten řídí smyčka. Výjimka vlastního čekání se šíří.

**Souvislosti:** [Řídicí průchod služby](../../technika/asistent-sluzba.md) vysvětluje modely, tokeny, místní počet, HTTP a SSE, opakování, zrušení a pozdní výsledky. Volá ji AsistentPage z lazy singleton registrace; profil spravuje SIWC. Návrh pokračuje přes [datový převod a validaci](../../technika/asistent-data-a-odpoved.md) do náhledu importu, ne přímo do databáze.
