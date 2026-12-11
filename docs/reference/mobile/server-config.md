# ServerConfig: current origin, migrace a identita

[Reference implementace](../README.md) · [Technický výklad](../../technika/adresa-serveru-a-ladici-mobil.md) · [Přihlašovací obrazovka](prihlaseni-obrazovka.md) · [Síťová vrstva](sitova-vrstva.md) · [Místní databáze](mistni-databaze.md)

Zdroj: `mobile/lib/core/config/server_config.dart`, ručně staticky ověřený 29. října 2026. Přesné otisky a časová osa jsou v pracovní evidenci. Úplná ruční statická inventura vlastních tříd, výčtů, konstruktorů, metod, getterů, helperů a callbacků; Dart analyzer, AST ani parser nebyl spuštěn.

## Modul `mobile/lib/core/config/server_config.dart`

<a id="symbol-a847dbe1c78d1225"></a>
### `ServerConfigKlice`

**ID:** `SYMBOL-a847dbe1c78d1225` · **Druh:** `class` · **Umístění:** `mobile/lib/core/config/server_config.dart:36–58`

```dart
class ServerConfigKlice
```

Seskupuje názvy SharedPreferences klíčů serveru a účtu.

**Vstupy:** Nemá běhový vstup; obsahuje šest statických řetězcových konstant.

**Výsledek:** Slouží jako jmenný prostor, nevytváří hodnotu.

**Účinky:** Sám nic nečte ani nezapisuje.

**Chyby a meze:** Správnost shody s AccountScope je hlídaná jen statickým zdrojem/testem; tento audit test nespustil.

**Souvislosti:** Používá jej ServerConfig, AccountScope a kód izolátu.

<a id="symbol-fd627a3e1a85a6fd"></a>
### `ServerConfigKlice._`

**ID:** `SYMBOL-fd627a3e1a85a6fd` · **Druh:** `constructor` · **Umístění:** `mobile/lib/core/config/server_config.dart:37–37`

```dart
ServerConfigKlice._()
```

Zabraňuje vytváření instancí třídy klíčů.

**Vstupy:** Bez parametrů.

**Výsledek:** Soukromý konstruktor bez použitelné instance mimo knihovnu.

**Účinky:** Žádné.

**Chyby a meze:** Přímé zavolání je možné jen uvnitř knihovny, ale nedává význam.

**Souvislosti:** Třída funguje pouze jako statický jmenný prostor.

<a id="symbol-ee6737ee6b62e1e3"></a>
### `normalizujOrigin`

**ID:** `SYMBOL-ee6737ee6b62e1e3` · **Druh:** `function` · **Umístění:** `mobile/lib/core/config/server_config.dart:65–88`

```dart
String? normalizujOrigin(String? vstup)
```

Převede zadanou adresu na kanonický kořen serveru.

**Vstupy:** Volitelný text adresy.

**Výsledek:** Vrací `scheme://host[:port]` s malým schématem/hostem a bez výchozího portu, nebo null.

**Účinky:** Nemění globální stav.

**Chyby a meze:** Vrací null pro prázdný/neparsovatelný vstup, jiné schéma, chybějící host, userInfo, cestu, dotaz či fragment; výjimku Uri.parse zachytí.

**Souvislosti:** Používá ji migrace, volba serveru, getter buildu i účetní identita.

<a id="symbol-6310bdcad8c0505e"></a>
### `jeZkusebniOrigin`

**ID:** `SYMBOL-6310bdcad8c0505e` · **Druh:** `function` · **Umístění:** `mobile/lib/core/config/server_config.dart:91–97`

```dart
bool jeZkusebniOrigin(String origin)
```

Rozpozná HTTP nebo místní origin jako zkušební.

**Vstupy:** Normalizovaný či jiný text originu.

**Výsledek:** true pro neparsovatelný vstup, jiné než HTTPS nebo host 10.0.2.2/localhost/127.0.0.1.

**Účinky:** Žádné.

**Chyby a meze:** Neověřuje dosažitelnost, port ani certifikát.

**Souvislosti:** Je první vrstvou politiky jePovolenyUzivatelskyOrigin.

<a id="symbol-dd22bd6fe39c11d8"></a>
### `jePovolenyUzivatelskyOrigin`

**ID:** `SYMBOL-dd22bd6fe39c11d8` · **Druh:** `function` · **Umístění:** `mobile/lib/core/config/server_config.dart:101–104`

```dart
bool jePovolenyUzivatelskyOrigin(String origin, {bool ladici = kDebugMode})
```

Uplatní release/debug politiku adresy v poli Server.

**Vstupy:** Origin a volitelný příznak ladicího režimu.

**Výsledek:** true pro nezkušební HTTPS origin; v debug navíc přesně pro http://10.0.2.2:18765.

**Účinky:** Žádné.

**Chyby a meze:** Neověřuje server po síti; jiné lokální adresy odmítá i v debug poli.

**Souvislosti:** Volá ji zmenServer před počítáním neodeslaných a sítí.

<a id="symbol-14212c9be058092e"></a>
### `klicUctu`

**ID:** `SYMBOL-14212c9be058092e` · **Druh:** `function` · **Umístění:** `mobile/lib/core/config/server_config.dart:107–107`

```dart
String klicUctu(String origin, int userId)
```

Složí identitu účtu pro izolát.

**Vstupy:** Normalizovaný origin a serverové celé userId.

**Výsledek:** Řetězec `origin|userId`.

**Účinky:** Žádné.

**Chyby a meze:** Nevaliduje origin ani rozsah ID.

**Souvislosti:** ServerConfig.zapisUcet a migrace jej ukládají do bg_account_key.

<a id="symbol-8ecbbea6d5f04223"></a>
### `klicServeruBezUctu`

**ID:** `SYMBOL-8ecbbea6d5f04223` · **Druh:** `function` · **Umístění:** `mobile/lib/core/config/server_config.dart:110–110`

```dart
String klicServeruBezUctu(String origin)
```

Složí přechodový klíč serveru bez přihlášeného účtu.

**Vstupy:** Normalizovaný origin.

**Výsledek:** Řetězec `origin|`.

**Účinky:** Žádné.

**Chyby a meze:** Nevaliduje origin.

**Souvislosti:** ServerConfig.ulozOrigin jej zapisuje po změně serveru před loginem.

<a id="symbol-35476a2f5bb7b64b"></a>
### `otiskOriginu`

**ID:** `SYMBOL-35476a2f5bb7b64b` · **Druh:** `function` · **Umístění:** `mobile/lib/core/config/server_config.dart:113–114`

```dart
String otiskOriginu(String origin)
```

Vytvoří krátký diagnostický otisk originu bez logování domény.

**Vstupy:** Text originu.

**Výsledek:** Prvních 12 hex znaků SHA-256 UTF-8 textu.

**Účinky:** Žádné.

**Chyby a meze:** Není to bezpečnostní identifikátor ani ochrana proti kolizi.

**Souvislosti:** Používá se v logování a také v identitě, porovnání zdroje a metadatech exportu/karantény neodeslaných.

<a id="symbol-b66d3cb7834b7a72"></a>
### `ucetSeBehemVstupuZmenil`

**ID:** `SYMBOL-b66d3cb7834b7a72` · **Druh:** `function` · **Umístění:** `mobile/lib/core/config/server_config.dart:121–125`

```dart
bool ucetSeBehemVstupuZmenil({required String? naZacatku, required String? ted})
```

Porovná klíč účtu izolátu na začátku a na konci vstupu.

**Vstupy:** Počáteční a aktuální volitelný klíč.

**Výsledek:** true jen když počáteční klíč existoval a nynější se liší.

**Účinky:** Žádné.

**Chyby a meze:** Chybějící počáteční klíč záměrně znamená kompatibilní stav 1.36, nikoli změnu.

**Souvislosti:** Write-guard pozadí chrání před zápisem po přepnutí účtu.

<a id="symbol-e4d0a30f08273e0c"></a>
### `VysledekMigraceServeru`

**ID:** `SYMBOL-e4d0a30f08273e0c` · **Druh:** `enum` · **Umístění:** `mobile/lib/core/config/server_config.dart:128–140`

```dart
enum VysledekMigraceServeru
```

Pojmenovává čtyři výsledky migrace serverových klíčů.

**Vstupy:** Bez vstupu.

**Výsledek:** Hodnoty uzProbehla, provedena, izolatBezUctu a bezAdresy.

**Účinky:** Žádné.

**Chyby a meze:** Hodnota sama nedokládá zápis ani běh; význam určuje migrujPokudTreba.

**Souvislosti:** Vrací ji nacti a migrujPokudTreba, čte ji adresaProIzolat.

<a id="symbol-4241d5cf2acef0fd"></a>
### `VersionInfoModuly`

**ID:** `SYMBOL-4241d5cf2acef0fd` · **Druh:** `class` · **Umístění:** `mobile/lib/core/config/server_config.dart:145–182`

```dart
class VersionInfoModuly
```

Nese volitelnou mapu serverových modulů z version-info.

**Vstupy:** Konstruktor dostává mapu nebo null.

**Výsledek:** Objekt s tri-state dotazem na moduly.

**Účinky:** Sám nic nemění.

**Chyby a meze:** Null znamená neznámý/starší server, nikoli false.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); soubor `server_config.dart` je v revizích `2aef011b2`, `e0aa438f1` a `7b0b6e029` shodný s HEAD `c11ab06b7`): Getter `oura` (`modul('oura')`, VV-S7) říká, zda má server nastavenou Ouru; null znamená starší server. Getter má od 13. 11. 2026 vlastní kartu [`VersionInfoModuly.oura`](#symbol-85a6b7a9e118624e).

**Souvislosti:** ServerConfig.moduly ji publikuje pro LoginPage a registraci.

<a id="symbol-955b73965752afa8"></a>
### `VersionInfoModuly.new`

**ID:** `SYMBOL-955b73965752afa8` · **Druh:** `constructor` · **Umístění:** `mobile/lib/core/config/server_config.dart:146–146`

```dart
const VersionInfoModuly(this._hodnoty)
```

Uloží volitelnou mapu modulů.

**Vstupy:** Map<String,bool>? v soukromém poli.

**Výsledek:** Obal uloží předanou referenci na mapu; pouze cesta zJson předává Map.unmodifiable.

**Účinky:** Žádné.

**Chyby a meze:** Veřejný konstruktor může dostat měnitelnou mapu, takže final pole ani @immutable samy nezaručují neměnnost jejího obsahu.

**Souvislosti:** Běžný zdroj hodnot je VersionInfoModuly.zJson.

<a id="symbol-16d647e87b8490d7"></a>
### `VersionInfoModuly.znamo`

**ID:** `SYMBOL-16d647e87b8490d7` · **Druh:** `getter` · **Umístění:** `mobile/lib/core/config/server_config.dart:153–153`

```dart
bool get znamo
```

Řekne, zda server vůbec poslal použitelnou mapu modules.

**Vstupy:** Bez parametrů; čte _hodnoty.

**Výsledek:** true, pokud mapa není null.

**Účinky:** Žádné.

**Chyby a meze:** Prázdná mapa je známá, ale jednotlivé klíče z ní vracejí null.

**Souvislosti:** Umožňuje odlišit starší server od explicitně vypnutého modulu.

<a id="symbol-d455ed01a5b6a636"></a>
### `VersionInfoModuly.modul`

**ID:** `SYMBOL-d455ed01a5b6a636` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:156–156`

```dart
bool? modul(String nazev)
```

Najde hodnotu jednoho serverového modulu.

**Vstupy:** Název modulu.

**Výsledek:** true/false, nebo null při neznámé mapě či chybějícím klíči.

**Účinky:** Žádné.

**Chyby a meze:** Nerozlišuje null mapu a chybějící konkrétní klíč.

**Souvislosti:** Getter registrace jej volá s `registration`.

<a id="symbol-7cf5686aaf14cff3"></a>
### `VersionInfoModuly.registrace`

**ID:** `SYMBOL-7cf5686aaf14cff3` · **Druh:** `getter` · **Umístění:** `mobile/lib/core/config/server_config.dart:159–159`

```dart
bool? get registrace
```

Zpřístupní modul serverové registrace.

**Vstupy:** Bez parametrů.

**Výsledek:** Výsledek modul('registration').

**Účinky:** Žádné.

**Chyby a meze:** Null zachová starší chování a není ekvivalent false.

**Souvislosti:** ukazatRegistraci kombinuje výsledek s buildovým příznakem.


<a id="symbol-afe736d07f09fe13"></a>
### `VersionInfoModuly.pozvankyDomacnosti`

**ID:** `SYMBOL-afe736d07f09fe13` · **Umístění:** `mobile/lib/core/config/server_config.dart:163`

```dart
bool? get pozvankyDomacnosti => modul('household_invites')
```

Vrací `true`, `false` nebo `null` z naposledy načtené mapy `modules`. Null znamená neznámý klíč/mapu, nikoli zákaz. Getter je informační hint pro login, registraci a účet; nedokazuje roli, nasazení migrace ani úspěch endpointu.

<a id="symbol-85a6b7a9e118624e"></a>
### `VersionInfoModuly.oura`

**ID:** `SYMBOL-85a6b7a9e118624e` · **Druh:** `getter` · **Umístění:** `mobile/lib/core/config/server_config.dart:168–168`

```dart
bool? get oura
```

Řekne, zda má server nastavenou Ouru (OAuth klíče správce, VV-S7).

**Vstupy:** Bez parametrů; čte mapu modulů přes modul.

**Výsledek:** bool?: výsledek modul(oura); null = starší server nebo chybějící klíč. modul('oura').

**Účinky:** Žádné.

**Chyby a meze:** null není false: starší server zachová dosavadní chování. Hodnota je jen hlášení serveru, nedokazuje funkční připojení Oury.

**Platnost:** V repozitáři od `534d2f78a` (29. 10. 2026, VV-S7); je ve vydaném APK 1.44.0+58 i ve vydaných APK od 1.46.0+60, včetně 1.46.2+62 nainstalovaného 17. 11. 2026 (`server_config.dart` je v `2aef011b2`, `e0aa438f1` i `7b0b6e029` shodný).

**Souvislosti:** WearablesStepLogic.ouraNenastavenaUradku (věta u řádku Oura v průvodci, jen při false) a ouraNenastavenaNaServeru v oura_connection_tile.dart (false nebo chyba „Oura nenastavená“).

<a id="symbol-a831267812328b5e"></a>
### `VersionInfoModuly.zJson`

**ID:** `SYMBOL-a831267812328b5e` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:170–181`

```dart
static VersionInfoModuly zJson(Object? data)
```

Bezpečně vybere bool položky z pole modules odpovědi.

**Vstupy:** Libovolné dekódované JSON tělo.

**Výsledek:** neznamo pro ne-mapové tělo/modules; jinak objekt s neměnnou mapou pouze String→bool položek.

**Účinky:** Vytváří novou mapu, globální stav nemění.

**Chyby a meze:** Neplatné položky tiše vynechá; prázdná výsledná mapa je stále známá.

**Souvislosti:** Volá ji overServer a AppVersionGate.

<a id="symbol-3f920983b62b75d9"></a>
### `OvereniServeru`

**ID:** `SYMBOL-3f920983b62b75d9` · **Druh:** `enum` · **Umístění:** `mobile/lib/core/config/server_config.dart:185–194`

```dart
enum OvereniServeru
```

Rozlišuje úspěch, cizí odpověď a nedostupnost serveru.

**Vstupy:** Bez vstupu.

**Výsledek:** Hodnoty ok, neniGlucoBite, nedostupny.

**Účinky:** Žádné.

**Chyby a meze:** HTTP odpověď s chybou se klasifikuje jako neniGlucoBite, síťová chyba bez response jako nedostupny.

**Souvislosti:** Je součástí návratového recordu overServer a výsledku zmenServer.

<a id="symbol-79e9be7563d9d293"></a>
### `jeOdpovedGlucoBite`

**ID:** `SYMBOL-79e9be7563d9d293` · **Druh:** `function` · **Umístění:** `mobile/lib/core/config/server_config.dart:199–200`

```dart
bool jeOdpovedGlucoBite(Object? data)
```

Použije minimální značku odpovědi GlucoBite.

**Vstupy:** Libovolné tělo odpovědi.

**Výsledek:** true jen pro mapu s řetězcovým min_supported_version.

**Účinky:** Žádné.

**Chyby a meze:** Neověřuje podpis, verzi ani další pole.

**Souvislosti:** ServerConfig.overServer jej volá po GET version-info.

<a id="symbol-16e3de3b8fd0467b"></a>
### `ServerConfig`

**ID:** `SYMBOL-16e3de3b8fd0467b` · **Druh:** `class` · **Umístění:** `mobile/lib/core/config/server_config.dart:203–446`

```dart
class ServerConfig
```

Drží current origin, zrcadla, moduly a připojené Dio klienty.

**Vstupy:** Používá pouze statické členy.

**Výsledek:** Jediný procesní řídicí bod adresy serveru.

**Účinky:** Čte/zapisuje SharedPreferences, mění Dio baseUrl a ValueNotifier.

**Chyby a meze:** Mnoho metod je best-effort; přesné chyby popisují jejich samostatné karty.

**Souvislosti:** Načítá se v injection před Dio a loginem.

<a id="symbol-43fb108284b420f6"></a>
### `ServerConfig._`

**ID:** `SYMBOL-43fb108284b420f6` · **Druh:** `constructor` · **Umístění:** `mobile/lib/core/config/server_config.dart:204–204`

```dart
ServerConfig._()
```

Zabraňuje vytváření instancí statické konfigurace.

**Vstupy:** Bez parametrů.

**Výsledek:** Soukromý nepoužívaný konstruktor.

**Účinky:** Žádné.

**Chyby a meze:** Neprovádí inicializaci; tu dělá nacti.

**Souvislosti:** Třída je statický singleton podle knihovny.

<a id="symbol-b73875e480408292"></a>
### `ServerConfig.vychoziZBuildu`

**ID:** `SYMBOL-b73875e480408292` · **Druh:** `getter` · **Umístění:** `mobile/lib/core/config/server_config.dart:211–211`

```dart
static String? get vychoziZBuildu
```

Normalizuje compile-time GB_API_BASE_URL.

**Vstupy:** Bez parametrů; čte _zBuildu.

**Výsledek:** Normalizovaný origin nebo null.

**Účinky:** Žádné.

**Chyby a meze:** Prázdný či neplatný define se změní na null.

**Souvislosti:** Používá jej fallback při chybě nacti a migrační tok.

<a id="symbol-4758f3f9f19aef7d"></a>
### `ServerConfig.origin`

**ID:** `SYMBOL-4758f3f9f19aef7d` · **Druh:** `getter` · **Umístění:** `mobile/lib/core/config/server_config.dart:216–216`

```dart
static String? get origin
```

Vrátí origin hlavního izolátu v paměti.

**Vstupy:** Bez parametrů.

**Výsledek:** _origin nebo null.

**Účinky:** Žádné.

**Chyby a meze:** Před nacti může být null; nečte preference synchronně.

**Souvislosti:** Čtou jej UI, login, identita a síťové služby.

<a id="symbol-5e3b60cc5387f631"></a>
### `ServerConfig.baseUrlProDio`

**ID:** `SYMBOL-5e3b60cc5387f631` · **Druh:** `getter` · **Umístění:** `mobile/lib/core/config/server_config.dart:224–224`

```dart
static String get baseUrlProDio
```

Převede volitelný origin na hodnotu pro Dio.

**Vstupy:** Bez parametrů.

**Výsledek:** Origin, nebo prázdný řetězec při neznámém serveru.

**Účinky:** Žádné.

**Chyby a meze:** Prázdný řetězec má způsobit selhání požadavku, nikoli fallback.

**Souvislosti:** ApiClient a authDio jej používají při konstrukci a přepnutí.

<a id="symbol-a037acc7098241f9"></a>
### `ServerConfig.pripojDio`

**ID:** `SYMBOL-a037acc7098241f9` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:227–230`

```dart
static void pripojDio(Dio dio)
```

Připojí Dio k budoucím změnám serveru.

**Vstupy:** Existující Dio instance.

**Výsledek:** void.

**Účinky:** Přidá unikátní referenci do statického seznamu a ihned přepíše baseUrl.

**Chyby a meze:** Nemá odpojení/dispose a neověřuje stav klienta.

**Souvislosti:** Volá ApiClient.create a injection pro authDio.

<a id="symbol-4add62a2fb15b921"></a>
### `ServerConfig._nastavVPameti`

**ID:** `SYMBOL-4add62a2fb15b921` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:232–238`

```dart
static void _nastavVPameti(String? origin)
```

Postupně nastaví procesní origin a promítne jej do klientů a UI.

**Vstupy:** Normalizovaný origin nebo null.

**Výsledek:** void.

**Účinky:** Přepíše _origin, baseUrl všech připojených Dio a zmena.value.

**Chyby a meze:** Není transakční ani atomická: výjimku setteru Dio či notifieru nezachytává a procesní stav může zůstat částečně promítnutý; perzistenci neprovádí.

**Souvislosti:** Volají nacti, ulozOrigin a test-only nastavProTest.

<a id="symbol-10393db45afd22ed"></a>
### `ServerConfig.nastavProTest`

**ID:** `SYMBOL-10393db45afd22ed` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:242–242`

```dart
static void nastavProTest(String? origin)
```

Zpřístupní změnu paměťového originu pro staticky označené testovací použití.

**Vstupy:** Origin nebo null.

**Výsledek:** void.

**Účinky:** Volá _nastavVPameti, tedy přepíše i připojená Dio a notifier; preference nemění.

**Chyby a meze:** Nevaliduje ani nenormalizuje vstup; název/test anotace nejsou runtime ochranou.

**Souvislosti:** Používají ji testové soubory, tento audit je nespustil.

<a id="symbol-c2414199c4fdd15d"></a>
### `ServerConfig.nacti`

**ID:** `SYMBOL-c2414199c4fdd15d` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:247–260`

```dart
static Future<VysledekMigraceServeru> nacti({SharedPreferences? prefs})
```

Inicializuje current origin hlavního izolátu a případně migruje staré klíče.

**Vstupy:** Volitelná instance SharedPreferences pro řízené použití.

**Výsledek:** Výsledek migrace; metoda deklaruje, že nevyhodí.

**Účinky:** Může získat preference, zapsat migraci, nastavit paměť, Dio a notifier.

**Chyby a meze:** Chybu hlavního bloku zachytí, nastaví buildový fallback a vrátí bezAdresy. Po běžné migraci ale čte pouze raw hlavní origin; existující neplatný non-null řetězec se normalizuje na null, i když bg/build poskytl platný cíl.

**Souvislosti:** injection ji awaituje před vytvořením síťových klientů.

<a id="symbol-276eb2789b5f3338"></a>
### `ServerConfig.migrujPokudTreba`

**ID:** `SYMBOL-276eb2789b5f3338` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:267–310`

```dart
static Future<VysledekMigraceServeru> migrujPokudTreba(SharedPreferences prefs, {required bool zIzolatu, String? zBuildu})
```

Idempotentně doplní chybějící serverové klíče z verze 1.36.

**Vstupy:** Preference, příznak izolátu a volitelný buildový override.

**Výsledek:** Jeden ze čtyř výsledků migrace.

**Účinky:** Může zapsat origin, zrcadlo, účetní klíč, active server a marker; nic nemaže.

**Chyby a meze:** Zápisy nejsou transakční a marker je poslední. Hlavní origin se zapisuje jen při raw null; existující prázdný či neplatný non-null řetězec se nepřepíše, přesto může být doplněno bg zrcadlo a marker.

**Souvislosti:** Volá ji nacti i adresaProIzolat.

<a id="symbol-73c80bc0b184bccb"></a>
### `ServerConfig.adresaProIzolat`

**ID:** `SYMBOL-73c80bc0b184bccb` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:319–337`

```dart
static Future<String?> adresaProIzolat(SharedPreferences prefs, {String? zBuildu})
```

Určí server pro izolát bez vlastního hardcoded fallbacku po migraci.

**Vstupy:** Preference a volitelný buildový override.

**Výsledek:** Normalizované bg_backend_url; v předmigrační větvi buildový origin; jinak null.

**Účinky:** Může spustit migraci a její zápisy.

**Chyby a meze:** Chybu migrace zaloguje a pak čte zrcadlo; po existujícím markeru prázdné zrcadlo zůstává null.

**Souvislosti:** Používá BackgroundCgmService a adresaProOdeslani.

<a id="symbol-5a5c38f97375203c"></a>
### `ServerConfig.adresaProOdeslani`

**ID:** `SYMBOL-5a5c38f97375203c` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:341–350`

```dart
static Future<String?> adresaProOdeslani()
```

Dá jednotnou adresu kódu, který nepoužívá připojené Dio.

**Vstupy:** Bez parametrů.

**Výsledek:** Paměťový origin; pokud chybí, výsledek adresaProIzolat; při chybě null.

**Účinky:** Může otevřít SharedPreferences a spustit izolační migraci.

**Chyby a meze:** Veškerou chybu získání preferencí potlačí na null.

**Souvislosti:** Používají ji crash, error telemetry a heartbeat reporter.

<a id="symbol-2ed71d218e2e9480"></a>
### `ServerConfig.klicUctuIzolatu`

**ID:** `SYMBOL-2ed71d218e2e9480` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:353–354`

```dart
static String? klicUctuIzolatu(SharedPreferences prefs)
```

Přečte aktuální klíč účtu, jak jej vidí izolát.

**Vstupy:** SharedPreferences.

**Výsledek:** Hodnota bg_account_key nebo null.

**Účinky:** Pouze synchronně čte preference.

**Chyby a meze:** Null znamená předmigrační stav, nikoli nutně odhlášení.

**Souvislosti:** ucetSeBehemVstupuZmenil porovnává dvě takové hodnoty.

<a id="symbol-314068e2edbdb4fa"></a>
### `ServerConfig.ulozOrigin`

**ID:** `SYMBOL-314068e2edbdb4fa` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:360–380`

```dart
static Future<void> ulozOrigin(String origin, {SharedPreferences? prefs})
```

Normalizuje, uloží nový server a přepne current klienty.

**Vstupy:** Origin a volitelné preference.

**Výsledek:** Future\<void> po dokončení všech zápisů a změny paměti.

**Účinky:** Zapíše origin, bg_backend_url, případně bg_account_key=origin|, marker a přepne Dio/notifier.

**Chyby a meze:** Neplatný origin vyhodí ArgumentError; chyby zápisů propaguje a sekvence není transakční. Sama nevynucuje kontrolu neodeslaných ani version-info; to musí provést volající.

**Souvislosti:** zmenServer ji volá až po pojistce neodeslaných a version-info.

<a id="symbol-1709cf9a3f5a585e"></a>
### `ServerConfig.zapisUcet`

**ID:** `SYMBOL-1709cf9a3f5a585e` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:383–395`

```dart
static Future<void> zapisUcet({required String origin, required int userId, SharedPreferences? prefs})
```

Po úspěšném loginu spojí server a userId pro hlavní i background identitu.

**Vstupy:** Povinný origin/userId a volitelné preference.

**Výsledek:** Future\<void>.

**Účinky:** Zapíše active_account_server a bg_account_key; podle potřeby opraví bg_backend_url.

**Chyby a meze:** Origin znovu nenormalizuje a chyby preference propaguje volajícímu.

**Souvislosti:** _reconcileAccount ji volá po uložení ID v AccountScope.

<a id="symbol-264af611026139fd"></a>
### `ServerConfig.ulozenyServerUctu`

**ID:** `SYMBOL-264af611026139fd` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:399–400`

```dart
static String? ulozenyServerUctu(SharedPreferences prefs)
```

Přečte a normalizuje server patřící k uloženému account ID.

**Vstupy:** SharedPreferences.

**Výsledek:** Normalizovaný active_account_server nebo null.

**Účinky:** Pouze čte.

**Chyby a meze:** Null je kompatibilitní předmigrační stav a volající jej nemá automaticky považovat za změnu.

**Souvislosti:** AuthRepositoryImpl jej používá při blokaci i úklidu přepnutí.

<a id="symbol-97baa96d951be7b9"></a>
### `ServerConfig.overServer`

**ID:** `SYMBOL-97baa96d951be7b9` · **Druh:** `method` · **Umístění:** `mobile/lib/core/config/server_config.dart:407–445`

```dart
static Future<({OvereniServeru stav, VersionInfoModuly moduly})> overServer(String origin, {Dio? dio})
```

Ověří minimální GlucoBite odpověď a přečte moduly cílového serveru.

**Vstupy:** Origin a volitelné testovací Dio.

**Výsledek:** Record se stavem ok/neniGlucoBite/nedostupny a mapou modulů.

**Účinky:** Bez předaného klienta vytvoří jednorázové Dio s 8s timeouty a odešle GET version-info.

**Chyby a meze:** DioException s response klasifikuje jako cizí server; bez response a všechny ostatní chyby jako nedostupnost. Výjimky nepropaguje.

**Souvislosti:** zmenServer ji volá až po lokální pojistce neodeslaných.

## Pole, konstanty a hodnoty výčtů

- `ServerConfigKlice`: `origin = server_config_origin`, `bgBackendUrl = bg_backend_url`, `bgAccountKey = bg_account_key`, `activeAccountServer = active_account_server`, `migraceV1 = server_config_migrace_v1`, `activeAccountUserId = active_account_user_id`.
- `VersionInfoModuly`: `neznamo`, `_hodnoty`.
- `ServerConfig`: `_zBuildu`, `_origin`, `zmena`, `_dio`, `moduly`.

- `VysledekMigraceServeru`: `uzProbehla`, `provedena`, `izolatBezUctu`, `bezAdresy`.
- `OvereniServeru`: `ok`, `neniGlucoBite`, `nedostupny`.

### Typy a počáteční hodnoty procesního stavu

Všech šest položek `ServerConfigKlice` jsou `static const String`; jejich hodnoty jsou názvy předvoleb uvedené výše. `VersionInfoModuly.neznamo` je `static const VersionInfoModuly(null)` a `_hodnoty` má typ `final Map<String, bool>?`. Veřejný konstruktor zachová předanou referenci; neměnnou kopii vynucuje jen `zJson`.

`ServerConfig._zBuildu` je `static const String` z `String.fromEnvironment('GB_API_BASE_URL')`, bez předané hodnoty prázdný řetězec. `_origin` je `static String?`, zpočátku `null`. `zmena` je `static final ValueNotifier<String?>(null)`, `_dio` je `static final List<Dio>` zpočátku prázdná a `moduly` je `static final ValueNotifier<VersionInfoModuly>(VersionInfoModuly.neznamo)`. Samotné `final` nezajišťuje neměnnost obsahu seznamu ani notifieru.

## Hranice důkazu

Reference popisuje aktuální text podle statického čtení zdroje. Neproběhl import aplikace, Dart/Flutter, test, runtime, AST/parser, databáze, SQL, HTTP, build, deploy ani zařízení. Názvy testů a commitů nejsou potvrzením běhu.
