# Platnost mobilního přihlášení a hlášení odmítnutí

[Reference](../README.md) · [Technický průchod](../../technika/platnost-prihlaseni-mobil.md) · [Uživatelský návod](../../uzivatel/prihlaseni-platnost.md) · [Další autentizační symboly](prihlaseni.md)

Vlastník: mobil / přihlášení. Platnost: [evidence vydání](../../zmeny/vydani.md). Čtyři celé moduly a čtyři vybrané metody background služby, celkem 41 významových karet. Ověření 17.10.2026:162/162 izolovaných kontrol původního Dartu. Nezměněné metody zachovávají také dřívější významový přezkum; nové kontroly jsou cílené na změny. Flutter, pluginové úložiště a skutečné oznámení nebyly spuštěny.


**Platnost dotčených služeb:** 23. října porovnáno všech 17 definic NotificationService a devět dříve popsaných metod pozadí. Současné texty používají společný katalog. Z BackgroundCgmService se tím nepřebírá celá síťová smyčka ani start služby; nové prahové metody mají samostatnou referenci. [Rozsah 66 kontrol](../../vyvoj/overeni-dokumentace.md#overeni-alarmy-texty-opakovani-20261023).

## Modul `mobile/lib/core/services/platnost_prihlaseni.dart`

<a id="symbol-bcc4b0e73fdaf7cb"></a>
### `PlatnostPrihlaseni`

**ID:** `SYMBOL-bcc4b0e73fdaf7cb` · **Umístění:** `mobile/lib/core/services/platnost_prihlaseni.dart:34`

```dart
class PlatnostPrihlaseni
```

Uchovává netajné datum platnosti serverové obnovovací relace a poskytuje pravidla upozornění.

**Vstupy, výsledek, účinky a meze:** Statická třída s privátním konstruktorem, prahem 14 dní a ValueNotifier\<int> zmena v aktuálním izolátu. Nevlastní token ani síť. AuthApi a pozadí předávají serverovou odpověď, pruh Přehledu čte datum a počet dní. Zápisy jsou tolerantní, čtení z předaných prefs samo nechytá typové chyby.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-a0544d66aeaabc2c"></a>
### `PlatnostPrihlaseni._`

**ID:** `SYMBOL-a0544d66aeaabc2c` · **Umístění:** `mobile/lib/core/services/platnost_prihlaseni.dart:35`

```dart
const PlatnostPrihlaseni._()
```

Brání běžnému vytváření instance statické služby platnosti.

**Vstupy, výsledek, účinky a meze:** Privátní const konstruktor bez argumentů a I/O; API se volá staticky.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-7e85900577dde4e2"></a>
### `PlatnostPrihlaseni.zOdpovedi`

**ID:** `SYMBOL-7e85900577dde4e2` · **Umístění:** `mobile/lib/core/services/platnost_prihlaseni.dart:44`

```dart
static DateTime? zOdpovedi(Object? data)
```

Vyjme z mapové odpovědi parsovatelné datum refresh_expires_at a převede je do UTC.

**Vstupy, výsledek, účinky a meze:** Object?; nemapový vstup, chybějící/neřetězcová/prázdná hodnota nebo neparsovatelný řetězec vracejí null. DateTime.tryParse připouští širší formát a normalizaci přetečených dní. Datum bez pásma interpretuje parser místně. Neověřuje budoucnost či identitu relace. Čistá funkce používaná writerem.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-82d5b8ab641b54da"></a>
### `PlatnostPrihlaseni.ulozZOdpovedi`

**ID:** `SYMBOL-82d5b8ab641b54da` · **Umístění:** `mobile/lib/core/services/platnost_prihlaseni.dart:53`

```dart
static Future<void> ulozZOdpovedi(
    Object? data, {
    required bool novePrihlaseni,
    SharedPreferences? prefs,
  })
```

Z odpovědi uloží datum relace nebo při novém přihlášení odstraní již neplatnou místní informaci.

**Vstupy, výsledek, účinky a meze:** Object? data, povinné bool novePrihlaseni, volitelné prefs. Čitelné datum setString UTC ISO; neznámé při novém loginu remove; neznámé při refresh return bez změny. Po zápisu/remove zvýší zmena. Celý blok chytá chyby a loguje; vrácený bool zápisů nezkoumá, notifier není důkaz persistence. Bez generace účtu nebo zámku současných odpovědí. Volají AuthApi.login/refresh a background callback.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-9532dd61157887f5"></a>
### `PlatnostPrihlaseni.vyprsi`

**ID:** `SYMBOL-9532dd61157887f5` · **Umístění:** `mobile/lib/core/services/platnost_prihlaseni.dart:85`

```dart
static DateTime? vyprsi(SharedPreferences prefs)
```

Přečte uložený konec relace pro uživatelské upozornění.

**Vstupy, výsledek, účinky a meze:** SharedPreferences → DateTime? v UTC. Null či neparsovatelný text vrací null, chybu čtení nebo špatného typu propouští. Reload ani síť neprovádí. Volá pruh Přehledu, který má vlastní catch.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-4da62a2b5721658c"></a>
### `PlatnostPrihlaseni.dnyDoVyprseni`

**ID:** `SYMBOL-4da62a2b5721658c` · **Umístění:** `mobile/lib/core/services/platnost_prihlaseni.dart:91`

```dart
static int? dnyDoVyprseni(DateTime? vyprsi, DateTime ted)
```

Vrátí zobrazovaný počet zbývajících dní podle data a předaného času.

**Vstupy, výsledek, účinky a meze:** DateTime? vyprsi a DateTime ted; null → null, rozdíl <=0 →0. Jinak ceil(zbyva.inMinutes/1440). Sekundy se zahodí před zaokrouhlením: 59 s →0, 1 den+59 s →1. Nejde o přesný ceil všech sekund. Bez I/O, používá build pruhu.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-0bd3d4b7f5311bd9"></a>
### `PlatnostPrihlaseni.ukazatVarovani`

**ID:** `SYMBOL-0bd3d4b7f5311bd9` · **Umístění:** `mobile/lib/core/services/platnost_prihlaseni.dart:100`

```dart
static bool ukazatVarovani(DateTime? vyprsi, DateTime ted)
```

Rozhodne, zda známý konec relace leží méně než 14 dní od předaného času.

**Vstupy, výsledek, účinky a meze:** Null → false; difference<Duration(days:14). Přesná hranice 14 dní false, prošlé datum true. Bez kontroly serveru, bez časovače a bez I/O. Používá pruh Přehledu.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

## Modul `mobile/lib/core/services/vynucene_odhlaseni.dart`

<a id="symbol-48d60c0f5d7de846"></a>
### `VynuceneOdhlaseni`

**ID:** `SYMBOL-48d60c0f5d7de846` · **Umístění:** `mobile/lib/core/services/vynucene_odhlaseni.dart:56`

```dart
class VynuceneOdhlaseni
```

Ukládá příznaky nevyžádaného odhlášení a předává oznámení samostatnému kanálu.

**Vstupy, výsledek, účinky a meze:** Statická třída; ID44 a kanál ucet_odhlasen jsou společné pro popředí/pozadí, oddělené od hypo alarmu. Příznak popředí, příznak pozadí a čítač mají rozdílný životní cyklus. Zobrazení, prefs a historie nejsou jedna transakce. Hlásič sám nemaže účet či tokeny ani neřídí alarmový výpočet.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-c8da56ea4a2a0d05"></a>
### `VynuceneOdhlaseni._`

**ID:** `SYMBOL-c8da56ea4a2a0d05` · **Umístění:** `mobile/lib/core/services/vynucene_odhlaseni.dart:57`

```dart
const VynuceneOdhlaseni._()
```

Zakáže běžnou instanci statického hlásiče.

**Vstupy, výsledek, účinky a meze:** Privátní const konstruktor bez I/O; použití přes statické metody.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-c6f5c852816a20fd"></a>
### `VynuceneOdhlaseni.nastalo`

**ID:** `SYMBOL-c6f5c852816a20fd` · **Umístění:** `mobile/lib/core/services/vynucene_odhlaseni.dart:82`

```dart
static Future<void> nastalo({
    SharedPreferences? prefs,
    NotificationGateway? gateway,
    DateTime? now,
  })
```

Oznámí vynucené odhlášení z popředí uložením času a pokusem zobrazit varování.

**Vstupy, výsledek, účinky a meze:** Volitelné prefs, gateway a now. V prvním try zapíše epoch ms do vynuceneOdhlaseniAt, ve druhém zavolá show(44,spec). Chyba jedné větve nebrání druhé; nevrací potvrzení doručení. Opakovaná volání znovu zapisují a zobrazují stejným ID, tato metoda nemá background deduplikaci. Volá forceLogout po úklidu.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-dbb2bc9c4cb84fef"></a>
### `VynuceneOdhlaseni.kdy`

**ID:** `SYMBOL-dbb2bc9c4cb84fef` · **Umístění:** `mobile/lib/core/services/vynucene_odhlaseni.dart:113`

```dart
static DateTime? kdy(SharedPreferences prefs)
```

Vrátí místní DateTime příznaku odhlášení z popředí.

**Vstupy, výsledek, účinky a meze:** Předané prefs, getInt vynuceneOdhlaseniAt; null → null, jinak DateTime.fromMillisecondsSinceEpoch bez isUtc. Nečte nový příznak pozadí a sama nechytá chybu. Používá přihlašovací UI.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-70bd053060d07e2e"></a>
### `VynuceneOdhlaseni.specNaPozadi`

**ID:** `SYMBOL-70bd053060d07e2e` · **Umístění:** `mobile/lib/core/services/vynucene_odhlaseni.dart:148`

```dart
static NotificationSpec specNaPozadi(String payload)
```

Sestaví obsah a metadata oznámení, že pozadí ztratilo přihlášení.

**Vstupy, výsledek, účinky a meze:** String payload → NotificationSpec s českým titulkem/textem, kanálem ucet_odhlasen, názvem/popisným textem ze spec, importance high a předaným payloadem. Bez zobrazení či zápisu; používá obnovaNaPozadiOdmitnuta.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-e23137bbb53b8f88"></a>
### `VynuceneOdhlaseni.obnovaNaPozadiOdmitnuta`

**ID:** `SYMBOL-e23137bbb53b8f88` · **Umístění:** `mobile/lib/core/services/vynucene_odhlaseni.dart:160`

```dart
static Future<bool> obnovaNaPozadiOdmitnuta(
    SharedPreferences prefs, {
    NotificationGateway? gateway,
    DateTime? now,
  })
```

Započítá odmítnutý refresh a od druhého požádá nejvýše jednou za uloženou událost o oznámení.

**Vstupy, výsledek, účinky a meze:** Povinné prefs, volitelné gateway/now. Zvýší čítač; pod 2 vrátí false. Existující příznak pozadí či popředí také false. Jinak nejprve uloží epoch ms, vytvoří history ID a payload kind=prihlaseni, await show44, await record, true. Catch všech chyb loguje a vrací false. Při selhání show příznak zůstane a potlačí další pokusy; při selhání record už mohlo show uspět. Bool zápisů se nezkoumá, souběh není zamčen. Počítá jen volání; intervenující jiné chyby čítač neodstraňují.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-19ac686d44a23dac"></a>
### `VynuceneOdhlaseni.obnovaNaPozadiProsla`

**ID:** `SYMBOL-19ac686d44a23dac` · **Umístění:** `mobile/lib/core/services/vynucene_odhlaseni.dart:201`

```dart
static Future<void> obnovaNaPozadiProsla(
    SharedPreferences prefs, {
    NotificationGateway? gateway,
  })
```

Po uložené úspěšné obnově uklidí background čítač, příznak a podle stavu společné oznámení.

**Vstupy, výsledek, účinky a meze:** Odstraní existující čítač. Bez background příznaku return. Jinak odstraní background příznak a jen bez foreground příznaku cancel44. Jeden try pro celou posloupnost; výjimka logována/pohlcena, může ponechat částečný stav. Historii oznámení nemaže. Volá callback pozadí po secure zápisu access tokenu.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-8022bf3a54eb171e"></a>
### `VynuceneOdhlaseni.cekaNaPrihlaseni`

**ID:** `SYMBOL-8022bf3a54eb171e` · **Umístění:** `mobile/lib/core/services/vynucene_odhlaseni.dart:224`

```dart
static bool cekaNaPrihlaseni(SharedPreferences prefs)
```

Zjistí, zda je uložen některý příznak, který odůvodňuje otevření přihlášení z oznámení.

**Vstupy, výsledek, účinky a meze:** Prefs → bool, OR přítomnosti background a foreground epoch ms. Nekontroluje časové stáří, serverovou relaci ani čítač odmítnutí. Čtení může vyhodit; MainScaffold zachytává.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-2544f37da3983898"></a>
### `VynuceneOdhlaseni.vyreseno`

**ID:** `SYMBOL-2544f37da3983898` · **Umístění:** `mobile/lib/core/services/vynucene_odhlaseni.dart:230`

```dart
static Future<void> vyreseno({
    SharedPreferences? prefs,
    NotificationGateway? gateway,
  })
```

Po ručním úspěšném přihlášení zkusí odstranit oba příznaky a čítač a zrušit oznámení 44.

**Vstupy, výsledek, účinky a meze:** Volitelné prefs/gateway. Tři remove v jednom try v pořadí foreground, background, počet. První výjimka přeskočí zbytek tohoto bloku, ale oddělený try s cancel44 se provede. Chyby pouze loguje, bez potvrzení skutečného doručení/odstranění. Automatický refresh má vlastní užší callback.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

## Modul `mobile/lib/data/remote/auth_api.dart`

<a id="symbol-0b3ac7e143c1d853"></a>
### `AuthApi`

**ID:** `SYMBOL-0b3ac7e143c1d853` · **Umístění:** `mobile/lib/data/remote/auth_api.dart:16`

```dart
class AuthApi
```

Volá autentizační API a ukládá netajné datum platnosti relace.

**Vstupy, výsledek, účinky a meze:** Vlastní Dio a volitelný CookieJar i callback čtení secure zrcadla. Před refresh může doplnit cookie ze zrcadla; přístupový token vrací repository a sama ho neukládá. Odpovědi s datem předává PlatnostPrihlaseni. Závislosti zapojuje injection.dart.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026; soubor `auth_api.dart` je v 1.46.0+60, v 1.46.2+62 i na HEAD `c11ab06b7` shodný): Volitelný callback `jazykAplikace` vrací kód jazyka aplikace. `_jazykovaHlavicka` z něj udělá hlavičku `Accept-Language` (kód o 2–3 písmenech, malými písmeny); chyba callbacku nebo jiný tvar hlavičku vynechá. Posílá ji `login` a `register`.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-83aa0de51da6df38"></a>
### `AuthApi.new`

**ID:** `SYMBOL-83aa0de51da6df38` · **Umístění:** `mobile/lib/data/remote/auth_api.dart:17`

```dart
AuthApi({
    required this.dio,
    this.cookieJar,
    this.nactiZrcadloRefreshTokenu,
    this.jazykAplikace,
  })
```

Uloží klienta a volitelné prostředky obnovy při chybějící cookie.

**Vstupy, výsledek, účinky a meze:** Povinný Dio, volitelné cookieJar, callback nactiZrcadloRefreshTokenu (vrací `Future<String?>`) a `jazykAplikace` (vrací `String?`). Konstruktor nic nenačítá ani neposílá. Bez obou závislostí se fallback nepoužije.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-a660af5e19c8e722"></a>
### `AuthApi.login`

**ID:** `SYMBOL-a660af5e19c8e722` · **Umístění:** `mobile/lib/data/remote/auth_api.dart:55`

```dart
Future<String> login({
    required String email,
    required String password,
  })
```

Pošle email/password, z odpovědi uloží datum nové relace a vrátí access token.

**Vstupy, výsledek, účinky a meze:** Hodnoty netrimuje. Response.data musí být mapou a access_token string; chybný cast se propustí před uložením data. Pak await PlatnostPrihlaseni.ulozZOdpovedi(novePrihlaseni:true); chybějící datum vyčistí předchozí. Secure uložení access následuje až v repository, takže datum a token nejsou atomicky společně uloženy. Síťové chyby se propouštějí.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026; soubor `auth_api.dart` je v 1.46.0+60, v 1.46.2+62 i na HEAD `c11ab06b7` shodný): Požadavek nese `options: _jazykovaHlavicka()`, tedy `Accept-Language` podle jazyka aplikace, je-li k dispozici.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-c2a730309c49afc9"></a>
### `AuthApi.register`

**ID:** `SYMBOL-c2a730309c49afc9` · **Umístění:** `mobile/lib/data/remote/auth_api.dart:73`

```dart
Future<void> register({
    required String email,
    required String password,
    // Studijní režim (invite-only): jednorázový zvací kód od admina. Když je
    // server ve `study_mode`, je povinný (jinak 403). Ve veřejném režimu se
    // ignoruje. Posílá se jen když je vyplněný.
    String? inviteCode,
  })
```

Odešle žádost o vytvoření účtu a zahodí odpovědní data.

**Vstupy, výsledek, účinky a meze:** Pozvánku přidá jen pokud není null a po trim není prázdná; odešle trim hodnotu. Email/heslo ponechá. Nevrací token a neprovádí login; schválení a neenumerující odpověď jsou serverové chování.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026; soubor `auth_api.dart` je v 1.46.0+60, v 1.46.2+62 i na HEAD `c11ab06b7` shodný): Požadavek nese `options: _jazykovaHlavicka()`, tedy `Accept-Language` podle jazyka aplikace, je-li k dispozici.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-8693422a65754b5a"></a>
### `AuthApi.refresh`

**ID:** `SYMBOL-8693422a65754b5a` · **Umístění:** `mobile/lib/data/remote/auth_api.dart:97`

```dart
Future<String> refresh()
```

Získá nový přístupový token s cookie z jaru, případně bezpečně načteným zrcadlem.

**Vstupy, výsledek, účinky a meze:** Nejdřív _zrcadloKdyzJarCookieNema; neprázdný přijatý výsledek přidá explicitní cookie hlavičku, jinak options=null. POST bez těla. String access_token vrátí po uložení data novePrihlaseni:false; absence data zachovává staré. Sama neukládá access, nerotuje token ani neopakuje požadavek. Chybné tělo/cast a Dio chyby se propouštějí.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-1e30097add8221ef"></a>
### `AuthApi._zrcadloKdyzJarCookieNema`

**ID:** `SYMBOL-1e30097add8221ef` · **Umístění:** `mobile/lib/data/remote/auth_api.dart:130`

```dart
Future<String?> _zrcadloKdyzJarCookieNema()
```

Připraví povolené zrcadlo tokenu jen když pro refresh URI chybí neprázdná cookie.

**Vstupy, výsledek, účinky a meze:** Bez jaru/callbacku null. URI je baseUrl.resolve(refreshPath); jar má přednost při přesném názvu refresh_token a neprázdné hodnotě. Jinak await callback a regex [A-Za-z0-9._~+/=-]{1,1024}. Nevyhovující/null →null; chyby uvnitř try loguje a vrací null. Nic nemaže. Log úspěchu neobsahuje token; text výjimky se loguje. Platnost tokenu nerozhoduje.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-f8e5cf43ba10a1e1"></a>
### `AuthApi._zrcadloKdyzJarCookieNema.@any:1`

**ID:** `SYMBOL-f8e5cf43ba10a1e1` · **Umístění:** `mobile/lib/data/remote/auth_api.dart:142`

```dart
(c)
```

Rozpozná existující použitelně neprázdnou položku cookie jaru pro volbu obnovy.

**Vstupy, výsledek, účinky a meze:** Pro každou cookie kontroluje přesný název kRefreshCookie a value.isNotEmpty. Case-sensitive, bez další regex nebo kontroly expirace; výběr pro URI/expiraci má jar. True potlačí čtení secure zrcadla.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-3e12ea3540e9033f"></a>
### `AuthApi.logout`

**ID:** `SYMBOL-3e12ea3540e9033f` · **Umístění:** `mobile/lib/data/remote/auth_api.dart:156`

```dart
Future<void> logout(String accessToken)
```

Odešle POST logout s výslovným Bearer předaného accessTokenu.

**Vstupy, výsledek, účinky a meze:** Lokální tokeny ani cookie nesmaže; tento krok má následně repository. Metoda vrací void po dokončení Dio požadavku.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

## Modul `mobile/lib/data/remote/auth_storage.dart`

<a id="symbol-00cb9db0325115b7"></a>
### `AuthStorage`

**ID:** `SYMBOL-00cb9db0325115b7` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:8`

```dart
class AuthStorage
```

Uchovává přístupový token, čas jeho zápisu a secure zrcadlo refresh; při odhlášení uklízí i datum relace.

**Vstupy, výsledek, účinky a meze:** Závisí na FlutterSecureStorage a prefs pro legacy migraci/diagnostiku. Neověřuje podpis či serverovou platnost. Nový getter zrcadla je tolerantní a nemaže při chybě; getAccessToken má jinou migrační/úklidovou cestu. clearAll také zkusí odstranit serverPrihlaseniVyprsiAt.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-ec980ec569727049"></a>
### `AuthStorage.new`

**ID:** `SYMBOL-ec980ec569727049` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:14`

```dart
AuthStorage({FlutterSecureStorage? storage})
      : _storage = storage ?? const FlutterSecureStorage()
```

Zvolí předané bezpečné úložiště nebo výchozí FlutterSecureStorage.

**Vstupy, výsledek, účinky a meze:** Nevyvolá čtení ani migraci při konstrukci.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-77a488bd9421a0cb"></a>
### `AuthStorage.saveAccessToken`

**ID:** `SYMBOL-77a488bd9421a0cb` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:19`

```dart
Future<void> saveAccessToken(String token)
```

Postupně zapíše token, aktuální UTC ISO čas a smaže starší plaintext zrcadla.

**Vstupy, výsledek, účinky a meze:** Čas se mění při každém uložení včetně refresh, není pouze čas zadání hesla. První dva await nemají catch; chyba času může nastat až po uloženém tokenu a není rollback.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-84a1cd03820587bb"></a>
### `AuthStorage.saveBackgroundRefreshToken`

**ID:** `SYMBOL-84a1cd03820587bb` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:28`

```dart
Future<void> saveBackgroundRefreshToken(String refreshToken)
```

Zkusí uložit refresh token pro použití v pozadí a odstranit plaintext zrcadla.

**Vstupy, výsledek, účinky a meze:** Celý blok chytá chyby a vrací void, takže caller nedostane potvrzení persistence. Není automatickou rotací serverové cookie.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-9d3bff601b6485e4"></a>
### `AuthStorage.getBackgroundRefreshToken`

**ID:** `SYMBOL-9d3bff601b6485e4` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:43`

```dart
Future<String?> getBackgroundRefreshToken()
```

Přečte secure zrcadlo obnovovacího tokenu pro fallback popředí.

**Vstupy, výsledek, účinky a meze:** Bez parametrů, Future<String?>. Read backgroundRefreshToken; chyba loguje a vrací null bez mazání nebo migrace. Neprovádí trim/regex/ověření serveru; validaci hlavičky má AuthApi. injection jej předává callbackem.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-ce99c690b108a888"></a>
### `AuthStorage.getAccessToken`

**ID:** `SYMBOL-ce99c690b108a888` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:58`

```dart
Future<String?> getAccessToken()
```

Zkusí migrovat legacy zrcadla a vrátí token z migrace nebo z trezoru.

**Vstupy, výsledek, účinky a meze:** Při chybě následného čtení zavolá _uklidPoChybeCteni a vrátí null. Samotné úspěšné čtení může smazat staré plaintext klíče; prázdný string zůstává nenulovou hodnotou.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-03d763c48c724c12"></a>
### `AuthStorage.getLastLoginTime`

**ID:** `SYMBOL-03d763c48c724c12` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:70`

```dart
Future<DateTime?> getLastLoginTime()
```

Přečte čas posledního zápisu přístupu a použije DateTime.tryParse.

**Vstupy, výsledek, účinky a meze:** Null či neparsovatelný text vrací null. Výjimku úložiště předá klasifikaci úklidu; neparsovatelný text sám auth nemaže. Čas bez pásma parser přijme podle pravidel Dart, funkce nevyžaduje formát původního writeru.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-8495f9530dbc6a99"></a>
### `AuthStorage.isLoggedInWithin`

**ID:** `SYMBOL-8495f9530dbc6a99` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:82`

```dart
Future<bool> isLoggedInWithin(Duration duration)
```

Vrátí, zda rozdíl aktuálního UTC času a uloženého času je menší než zadaná Duration.

**Vstupy, výsledek, účinky a meze:** Chybějící čas znamená false. Není dolní mez rozdílu: budoucí uložený čas podmínkou projde. Jde o lokální bránu auto-loginu, nikoli délku serverové refresh relace.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-78d983893550af19"></a>
### `AuthStorage.clearAll`

**ID:** `SYMBOL-78d983893550af19` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:88`

```dart
Future<void> clearAll()
```

Postupně odstraní auth klíče a zkusí uklidit stará zrcadla i uložené datum platnosti.

**Vstupy, výsledek, účinky a meze:** Tři secure delete bez vlastního catch v pořadí access, lastLogin, backgroundRefresh. Poté jeden try pro legacy access, legacy refresh a serverPrihlaseniVyprsiAt v prefs. Výjimka secure delete přeruší zbytek, první prefs chyba přeskočí další položky a je pohlcena. Nezvyšuje PlatnostPrihlaseni.zmena, nemaže celý trezor ani příznaky VynuceneOdhlaseni.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-8a727df2c8643a62"></a>
### `AuthStorage._migrateLegacyPlaintextMirrors`

**ID:** `SYMBOL-8a727df2c8643a62` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:112`

```dart
Future<String?> _migrateLegacyPlaintextMirrors()
```

Přenese starý access/refresh do trezoru jen pokud odpovídající nový klíč chybí.

**Vstupy, výsledek, účinky a meze:** Existující secure access má přednost. Prázdný string není chybějící. Úspěšný návrat je access nebo null, chyba v try se loguje a vrací null. Finally vždy zkusí oba plaintext klíče smazat, i po neúspěšném zápisu; chyba remove se může šířit z finally. Migrace sama nepřidá čas posledního přihlášení.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-3ec04ba9c394c69a"></a>
### `AuthStorage._deleteLegacyPlaintextMirrors`

**ID:** `SYMBOL-3ec04ba9c394c69a` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:148`

```dart
Future<void> _deleteLegacyPlaintextMirrors()
```

V jednom zachyceném bloku odstraní dvě stará plaintext zrcadla.

**Vstupy, výsledek, účinky a meze:** První výjimka přeskočí druhé remove; caller neobdrží stav jednotlivých smazání. Nemění ostatní preference.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-39306d3d451bf40a"></a>
### `AuthStorage._uklidPoChybeCteni`

**ID:** `SYMBOL-39306d3d451bf40a` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:156`

```dart
Future<void> _uklidPoChybeCteni(Object chyba, String klic)
```

Rozhodne, zda chyba čtení povede k odstranění jmenovaných auth klíčů.

**Vstupy, výsledek, účinky a meze:** Každá PlatformException spouští _smazJenAuthKlice; konkrétní code/message se nerozlišuje. Jiný typ pouze loguje a nic v trezoru nemaže. Komentář o prokázané poruše tedy popisuje širší typovou klasifikaci, nikoli test konkrétní kryptografické chyby.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-d980fc95273c32d6"></a>
### `AuthStorage._smazJenAuthKlice`

**ID:** `SYMBOL-d980fc95273c32d6` · **Umístění:** `mobile/lib/data/remote/auth_storage.dart:210`

```dart
Future<void> _smazJenAuthKlice()
```

Zkusí každý auth klíč smazat samostatně, odstraní legacy zrcadla a zapíše diagnostickou značku resetu.

**Vstupy, výsledek, účinky a meze:** Jedna chyba delete neblokuje následující klíče. secureStorageResetAt je epoch ms, její selhání se ignoruje. Klíč DB, přístupy CGM a osobní prahy do seznamu nepatří; obecný log není důkaz smazání všech tří klíčů.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

## Modul `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-9b70f0af7abda205"></a>
### `BackgroundCgmService._bgRefreshBackendToken`

**ID:** `SYMBOL-9b70f0af7abda205` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2609`

```dart
static Future<String?> _bgRefreshBackendToken(
    String backendUrl,
  )
```

Obnoví access token pozadí a vrátí jen token; typ výsledku zahodí.

**Vstupy, výsledek, účinky a meze:** String backendUrl → Future<String?>. Ve vydaných APK 1.41.0+55 a 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře je tělo jediný výraz `(await _bgObnovBackendToken(backendUrl)).token`. Čtení zrcadla refresh tokenu, POST na /api/v1/auth/refresh s 15s timeoutem, hlášení odmítnutí jen u 401/403, zápis nového tokenu a úklid po úspěchu dělá [`_bgObnovBackendToken`](cgm-pristup-a-llu.md#symbol-7fb37331afbeaa01); obal z jeho výsledku vrací jen token, jinak null. Volají ho opakování po 401/403 při stažení ze serveru, pushi a pushi Syai. Průchod synchronizace volá obnovu s typem přímo, protože typ rozhoduje o čtení bez tokenu. Dřívější vykonání se týkalo celého těla revize `acea272d`, které je nyní v `_bgObnovBackendToken`; obal je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-3a2272233f3ba1bd"></a>
### `BackgroundCgmService._bgHlasOdmitnutiObnovy`

**ID:** `SYMBOL-3a2272233f3ba1bd` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2851`

```dart
static Future<void> _bgHlasOdmitnutiObnovy()
```

Načte čerstvé prefs a předá odmítnutý refresh počítadlu a oznámení.

**Vstupy, výsledek, účinky a meze:** Bez argumentů, Future\<void>. getInstance, reload, await VynuceneOdhlaseni.obnovaNaPozadiOdmitnuta s _notifGateway. Návratový bool ignoruje; catch loguje. Volá se pouze při 401/403 v _bgRefreshBackendToken.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-cce22663a8f03b20"></a>
### `BackgroundCgmService._bgPoUspesneObnove`

**ID:** `SYMBOL-cce22663a8f03b20` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2866`

```dart
static Future<void> _bgPoUspesneObnove(Map<String, dynamic> data)
```

Po uloženém access tokenu zkusí zapsat datum relace a vyřešit předchozí odmítnutí pozadí.

**Vstupy, výsledek, účinky a meze:** Map<String,dynamic> data. Získá prefs bez vlastního reload, await ulozZOdpovedi(novePrihlaseni:false,prefs), potom obnovaNaPozadiProsla s gateway. Vnitřní tolerantní selhání zápisu data nebrání následnému úklidu. Vnější chyby loguje/pohlcuje; bez opakování nebo potvrzení persistence.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).

<a id="symbol-48738df79b818421"></a>
### `BackgroundCgmService._readSecure`

**ID:** `SYMBOL-48738df79b818421` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2910`

```dart
static Future<String?> _readSecure(String key)
```

Čte jmenovanou secure hodnotu a při chybě nastaví diagnostiku nečitelného trezoru.

**Vstupy, výsledek, účinky a meze:** String key → Future<String?>. Vrátí read, při jakékoli výjimce nastaví _secureReadFault=true, loguje a vrátí null. Nic nemaže a tento příznak sama nevynuluje. Používá mimo jiné background refresh; celkový životní cyklus příznaku patří širšímu sběrači.

**Souvislosti:** [Data, čítače, cookie, upozornění a chybové větve](../../technika/platnost-prihlaseni-mobil.md). [Repository a životní cyklus účtu](../../technika/prihlaseni-mobilu.md); [serverová platnost](../../technika/platnost-prihlaseni-server.md).
