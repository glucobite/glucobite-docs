# Reference přihlášení, obnovy a odhlášení ChatGPT

[Reference](../README.md) · [Průchod přihlášením](../../technika/chatgpt-prihlaseni.md) · [Datový profil](../../technika/chatgpt-profil-a-stavy.md)

56 karet celé služby a Cubitu; 109 kontrol původních těl s výslovnými nosiči prostředí. Síť, loopback, PKCE, ID ověřovač, trezor a Flutter byly nahrazeny. Žádná skutečná relace nebo kryptografické ověření tímto během nevznikly. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart`

<a id="symbol-e075006ee2dd4193"></a>
### `SiwcVysledekOdhlaseni`

**ID:** `SYMBOL-e075006ee2dd4193` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:20`

```dart
class SiwcVysledekOdhlaseni
```

Přenáší zda vzdálená služba potvrdila odvolání přístupu.

**Vstupy, výsledek, účinky a meze:** Jediný boolean odvolaniPotvrzeno. Úspěšný návrat odhlasit předpokládá dokončené místní uložení; při chybě úložiště může metoda místo výsledku vyhodit. Cubit může vytvořit false i pro tuto místní chybu, takže false samo neodlišuje síť od trezoru.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-026b6fd96450b0e6"></a>
### `SiwcVysledekOdhlaseni.new`

**ID:** `SYMBOL-026b6fd96450b0e6` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:22`

```dart
const SiwcVysledekOdhlaseni({required this.odvolaniPotvrzeno})
```

Uloží výsledek potvrzení odvolání.

**Vstupy, výsledek, účinky a meze:** Povinný boolean; konstruktor neprovádí odvolání ani mazání.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-edaab2292a37cc5b"></a>
### `SiwcNastaveniAsistenta`

**ID:** `SYMBOL-edaab2292a37cc5b` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:30`

```dart
class SiwcNastaveniAsistenta
```

Předává nastavení asistenta bez přístupových tokenů.

**Vstupy, výsledek, účinky a meze:** Obsahuje sub jako klíč cache účtu, volbu modelu, webSearch a uvítání. Sub je identifikátor účtu, nikoli veřejný anonymní údaj.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-b2a1006f80289bfa"></a>
### `SiwcNastaveniAsistenta.new`

**ID:** `SYMBOL-b2a1006f80289bfa` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:32`

```dart
const SiwcNastaveniAsistenta({
    required this.webSearch,
    required this.uvitaniZobrazeno,
    this.ucet,
    this.model,
  })
```

Vytvoří přehled nastavení asistenta.

**Vstupy, výsledek, účinky a meze:** WebSearch a uvitaniZobrazeno jsou povinné, ucet a model volitelné; constructor nevaliduje webSearch proti třem doporučeným hodnotám.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-c4d363f18047604e"></a>
### `SiwcSluzba`

**ID:** `SYMBOL-c4d363f18047604e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:48`

```dart
class SiwcSluzba
```

Řídí místní přihlášení ChatGPT, obnovu, odvolání a nastavení asistenta.

**Vstupy, výsledek, účinky a meze:** Vlastní samostatný HTTP klient, trezor, hodiny, ověřovač ID tokenu, aktivní loopback, sdílenou obnovu a frontu zápisů. V DI je lazy singleton. Nepracuje přes backendový ApiClient, neobsahuje vlastní práci na pozadí. Fronta serializuje jednotlivé akce, nikoli celý přihlašovací pokus.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-e18285d560cf7518"></a>
### `SiwcSluzba.new`

**ID:** `SYMBOL-e18285d560cf7518` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:58`

```dart
SiwcSluzba({
    http.Client? klient,
    SiwcUloziste? uloziste,
    SiwcJwks? jwks,
    SiwcOtevritProhlizec? otevritProhlizec,
    DateTime Function()? hodiny,
    Future<void> Function(Duration)? cekej,
    String Function()? noveHostId,
    Random? nahoda,
    int preferovanyPort = SiwcKonstanty.preferovanyPort,
    Duration limitPrihlaseni = SiwcKonstanty.limitPrihlaseni,
  })  : _klient = klient ?? http.Client(),
        _uloziste = uloziste ?? SiwcUloziste(),
        _hodiny = hodiny ?? DateTime.now,
        _cekej = cekej ?? Future<void>.delayed,
        _noveHostId = noveHostId ?? _vychoziHostId,
        _nahoda = nahoda,
        _port = preferovanyPort,
        _limit = limitPrihlaseni,
        _otevrit = otevritProhlizec ?? otevritVProhlizeci
```

Sestaví přihlašovací službu a její závislosti.

**Vstupy, výsledek, účinky a meze:** Volitelné HTTP, trezor, JWKS, otevření prohlížeče, hodiny, čekání, UUID, náhoda, port a limit. Výchozí ID ověřovač dostane stejný HTTP klient/hodiny. Konstruktor sám nečte profil a nevolá síť; třída nemá vlastní metodu dispose/close klienta.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-f170dfb9ed70ca5d"></a>
### `SiwcSluzba._vychoziHostId`

**ID:** `SYMBOL-f170dfb9ed70ca5d` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:99`

```dart
static String _vychoziHostId()
```

Vytvoří identifikátor hosta nové místní registrace.

**Vstupy, výsledek, účinky a meze:** Předpona urn:uuid: a UUID v4. Skutečný generátor UUID v izolovaném testu nahrazen deterministickou fixture; neprokazuje se kryptografická kvalita náhody.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-8b2268721e776d8d"></a>
### `SiwcSluzba.otevritVProhlizeci`

**ID:** `SYMBOL-8b2268721e776d8d` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:101`

```dart
static Future<bool> otevritVProhlizeci(Uri url)
```

Zvolí systémový prohlížeč pro OAuth.

**Vstupy, výsledek, účinky a meze:** Při dostupnosti inAppBrowserView jej použije, jinak externalApplication. Selhání dotazu na podporu pohltí; výsledek/exception launchUrl předá volajícímu. Nevolí inAppWebView. Otevření skutečného prohlížeče nebylo tímto testem provedeno.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-c6383c8840d1c1e0"></a>
### `SiwcSluzba.stav`

**ID:** `SYMBOL-c6383c8840d1c1e0` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:119`

```dart
Future<SiwcStav> stav()
```

Načte uložený profil a přeloží jej do stavu pro obrazovky.

**Vstupy, výsledek, účinky a meze:** SiwcChyba z načtení vyvolá pokus smazání nečitelného profilu a nepřihlášený stav s důvodem/kódem. Jiný typ chyby se šíří. Nerefreshuje a neposuzuje platnost access tokenu.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-f72d7f100183abc3"></a>
### `SiwcSluzba.stavZProfilu`

**ID:** `SYMBOL-f72d7f100183abc3` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:132`

```dart
static SiwcStav stavZProfilu(SiwcProfil? p)
```

Odvodí zobrazovaný stav z existence profilu, tokenů a scopes.

**Vstupy, výsledek, účinky a meze:** Null→nepřihlášeno; bez tokenů→důvod a znamyUcet podle clientId; s tokeny→přihlášeno a povolení podle přesné přítomnosti scopeDirect. Vypršení tokenu ani síť nezjišťuje.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-3755a1885d84b265"></a>
### `SiwcSluzba.sestavitAuthorizeUrl`

**ID:** `SYMBOL-3755a1885d84b265` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:150`

```dart
static Uri sestavitAuthorizeUrl({
    required SiwcProfil profil,
    required SiwcPokus pokus,
    required String redirectUri,
  })
```

Sestaví authorize URL prvního nebo opakovaného přihlášení.

**Vstupy, výsledek, účinky a meze:** Code flow, S256, scope, resource, state, nonce, ext_agent_host_id a redirect. První registrace přidá dynamic_agent_client/agent_name_hint; opakovaná clientId a nepovinné ID/email hinty. Každé jméno i hodnota URL-encoded samostatně, mezery %20. Vrací citlivou URL, bez HTTP/logu.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-2335cab41b6a1bf3"></a>
### `SiwcSluzba.sestavitAuthorizeUrl.@map:1`

**ID:** `SYMBOL-2335cab41b6a1bf3` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:178`

```dart
(e)
```

Zakóduje jednu dvojici query parametrů.

**Vstupy, výsledek, účinky a meze:** Uri.encodeComponent na klíč i hodnotu; spojení rovnítkem, nadřazená metoda spojí ampersandy. Neprovádí redakci obsahu.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-97a1b8b9d95372f4"></a>
### `SiwcSluzba.prihlasit`

**ID:** `SYMBOL-97a1b8b9d95372f4` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:187`

```dart
Future<SiwcProfil> prihlasit({
    SiwcLoopbackTexty texty = const SiwcLoopbackTexty(),
  })
```

Provede přihlášení od místního posluchače až po uložení ověřené identity.

**Vstupy, výsledek, účinky a meze:** Zruší aktivní callback, načte/obnoví profil, první host uloží před otevřením prohlížeče. Po callbacku uloží nové clientId ještě před výměnou kódu. Výměna vyžaduje refresh a ID token; předaný ověřovač kontroluje ID, jiný sub odmítne a jednou zkusí odvolat nové tokeny. Scope z tokenové odpovědi má přednost před callbackem. Konec zapíše kompletní profil a odstraní důvod odhlášení. Finally uvolní jen vlastní loopback. Výměna a ověření nejsou kryté generací pokusu: pozdní úspěch může obnovit profil po zapomenutí.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-3ecb3171e5bf6f0b"></a>
### `SiwcSluzba.prihlasit.@_poRade:1`

**ID:** `SYMBOL-3ecb3171e5bf6f0b` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:199`

```dart
()
```

Zařadí první uložení hosta do fronty.

**Vstupy, výsledek, účinky a meze:** Zápis zajistí opakované použití extAgentHostId po neúspěšném přihlášení. Chyba zápisu ukončí pokus před spuštěním posluchače.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-e27c3037a07e1679"></a>
### `SiwcSluzba.prihlasit.@_poRade:2`

**ID:** `SYMBOL-e27c3037a07e1679` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:238`

```dart
()
```

Uloží vydaný clientId před výměnou kódu.

**Vstupy, výsledek, účinky a meze:** Zachová registraci i po následném odmítnutí token endpointu; nejde ještě o přihlášený profil.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-186d0a163c1e7e46"></a>
### `SiwcSluzba.prihlasit.@_poRade:3`

**ID:** `SYMBOL-186d0a163c1e7e46` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:280`

```dart
()
```

Zapíše kompletní výsledek přihlášení do trezoru.

**Vstupy, výsledek, účinky a meze:** Použije dříve sestavený profil novy; před zápisem znovu nečte aktuální profil/generaci a nekontroluje zda mezitím proběhlo odhlášení.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-33324480600650f8"></a>
### `SiwcSluzba.zrusitPrihlaseni`

**ID:** `SYMBOL-33324480600650f8` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:294`

```dart
Future<void> zrusitPrihlaseni()
```

Požádá aktivní loopback o zrušení čekání.

**Vstupy, výsledek, účinky a meze:** Bez aktivního posluchače žádný účinek. Dokončený callback už zrušit nelze; metoda neukončuje probíhající HTTP výměnu nebo ověření ID tokenu.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-14ef5f4344feddd3"></a>
### `SiwcSluzba.platnyAccessToken`

**ID:** `SYMBOL-14ef5f4344feddd3` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:299`

```dart
Future<String> platnyAccessToken({bool vynutitObnovu = false})
```

Poskytne asistentovi access token po kontrole přihlášení a oprávnění.

**Vstupy, výsledek, účinky a meze:** Nejdřív načte profil, vyžaduje oba tokeny a scopeDirect. Podle času nebo vynucení sdílí obnovu. Po obnově vrací nový access token bez nové kontroly scopeDirect; odebrané oprávnění se projeví až při dalším volání. Neprovádí vlastní dotaz asistenta.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-3b160f0f06236f63"></a>
### `SiwcSluzba._potrebujeObnovu`

**ID:** `SYMBOL-3b160f0f06236f63` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:319`

```dart
bool _potrebujeObnovu(SiwcProfil p)
```

Rozhodne zda access token potřebuje obnovu podle hodin a nejdřívějšího času.

**Vstupy, výsledek, účinky a meze:** Chybějící nebo již vypršelý expiresAt→true. Zbývá-li nejméně 5 minut→false. Pod 5 minut→true jen bez earliestRefreshAt nebo při nyní>=earliest. Vypršení má přednost před earliest; rovnost na pěti minutách ještě neobnovuje.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-62ffe7985fc9232e"></a>
### `SiwcSluzba._obnovitSerializovane`

**ID:** `SYMBOL-62ffe7985fc9232e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:329`

```dart
Future<SiwcProfil> _obnovitSerializovane({required bool vynutit})
```

Sdílí jednu právě probíhající obnovu mezi souběžnými voláními.

**Vstupy, výsledek, účinky a meze:** Existující _obnova se vrátí i novému vynucenému požadavku. Jinak vytvoří operaci ve frontě, uloží Future a při dokončení ji vyčistí jen pokud je stále totožná. Skutečný výsledek/chybu dostanou všichni volající.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-1100a1b6e71dbf6b"></a>
### `SiwcSluzba._obnovitSerializovane.@_poRade:1`

**ID:** `SYMBOL-1100a1b6e71dbf6b` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:335`

```dart
()
```

Spustí jeden refresh uvnitř společné fronty.

**Vstupy, výsledek, účinky a meze:** Předá vynutit z prvního požadavku; další souběžný volající nevytvoří druhý HTTP refresh.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-e6b764a25173e976"></a>
### `SiwcSluzba._obnovitSerializovane.@then:1`

**ID:** `SYMBOL-e6b764a25173e976` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:337`

```dart
(_)
```

Připojí prázdnou úspěšnou větev pomocného dokončení.

**Vstupy, výsledek, účinky a meze:** Nemění profil ani původní Future pro klienty; umožní návazné vyčištění reference.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-d13f339ce256254c"></a>
### `SiwcSluzba._obnovitSerializovane.@onError:1`

**ID:** `SYMBOL-d13f339ce256254c` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:337`

```dart
(Object _)
```

Pohltí chybu pouze v pomocném řetězci úklidu obnovy.

**Vstupy, výsledek, účinky a meze:** Chyba původního f zůstává doručena klientům. Tento handler neoznačuje refresh jako úspěšný.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-46b647ad9aecb1b1"></a>
### `SiwcSluzba._obnovitSerializovane.@whenComplete:1`

**ID:** `SYMBOL-46b647ad9aecb1b1` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:337`

```dart
()
```

Uvolní ukazatel dokončené obnovy.

**Vstupy, výsledek, účinky a meze:** Nastaví null pouze při identical(_obnova,f); nevymaže novější Future.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-b8932fb45096a78b"></a>
### `SiwcSluzba._obnovitJednou`

**ID:** `SYMBOL-b8932fb45096a78b` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:343`

```dart
Future<SiwcProfil> _obnovitJednou({required bool vynutit})
```

Načte aktuální profil uvnitř fronty a případně obnoví tokenovou dvojici.

**Vstupy, výsledek, účinky a meze:** Po novém čtení ověří tokeny, při nevynucené nepotřebné obnově vrátí profil. Form POST obsahuje grant_type/client_id/refresh_token/resource, bez scope/secretu. Síťová chyba zachová profil; přesná terminální chyba nejdřív uloží bezTokenu a potom vyhodí relaceVyprsela. Při 200 parse, výpočet expiresAt od hodin po odpovědi, rotace refresh pokud dodán, scope změna pokud dodána; chybějící ID při refresh neověřuje/nepřepisuje. Jedno uložení. Nové scopes nekontroluje proti scopeDirect.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-134e6002494c8faa"></a>
### `SiwcSluzba._obnovitJednou.@orElse:1`

**ID:** `SYMBOL-134e6002494c8faa` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:374`

```dart
()
```

Vrátí prázdný indikátor pokud odpověď nemá terminální kód.

**Vstupy, výsledek, účinky a meze:** firstWhere prochází zachycené kódy v pořadí a porovnává přesně včetně velikosti písmen.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-6c6c367b898fee37"></a>
### `SiwcSluzba.nastaveniAsistenta`

**ID:** `SYMBOL-6c6c367b898fee37` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:413`

```dart
Future<SiwcNastaveniAsistenta?> nastaveniAsistenta()
```

Vrátí volby asistenta a identifikátor jeho účtu z profilu.

**Vstupy, výsledek, účinky a meze:** Bez profilu null; profil nemusí mít platné tokeny. Výsledkem je sub/model/webSearch/uvítání bez tokenů; nevolá server.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-d3b42fc7efd47be5"></a>
### `SiwcSluzba.ulozitNastaveniAsistenta`

**ID:** `SYMBOL-d3b42fc7efd47be5` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:426`

```dart
Future<void> ulozitNastaveniAsistenta({
    String? model,
    bool smazatModel = false,
    String? webSearch,
    bool? uvitaniZobrazeno,
  })
```

Zařadí změnu voleb asistenta za současné zápisy přihlášení.

**Vstupy, výsledek, účinky a meze:** Uvnitř fronty znovu čte profil, aby nepřepsala nově rotovaný refresh. Bez profilu nic. Model lze smazat zvláštním příznakem; webSearch nevaliduje proti enumu. Výjimka persistence se šíří.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-0e11f5f7d3393384"></a>
### `SiwcSluzba.ulozitNastaveniAsistenta.@_poRade:1`

**ID:** `SYMBOL-0e11f5f7d3393384` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:435`

```dart
()
```

Načte poslední profil a uloží jeho kopii s novými volbami.

**Vstupy, výsledek, účinky a meze:** Pořadí chrání před přepsáním tokenů starou kopií nastavení; neexistující profil nevytváří.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-52c2429d17f4ad1e"></a>
### `SiwcSluzba.odhlasit`

**ID:** `SYMBOL-52c2429d17f4ad1e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:450`

```dart
Future<SiwcVysledekOdhlaseni> odhlasit()
```

Počká na probíhající obnovu, odvolá refresh a uloží profil bez přístupových tokenů.

**Vstupy, výsledek, účinky a meze:** Nejdřív zruší aktivní loopback; chybu čekané obnovy ignoruje. Fronta načte aktuální profil; bez profilu true. S refresh/clientId odvolává až 3 pokusy, potom ukládá bezTokenu i při nepotvrzeném revoke. Chyba tohoto místního zápisu se šíří a může tokeny ponechat. Nečeká na rozpracovanou authorize-code výměnu.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-a0ee71a34afcce79"></a>
### `SiwcSluzba.odhlasit.@_poRade:1`

**ID:** `SYMBOL-a0ee71a34afcce79` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:463`

```dart
()
```

Provede odvolání a místní zápis v sériové frontě.

**Vstupy, výsledek, účinky a meze:** Pracuje s čerstvě načteným profilem; výsledek odvolaniPotvrzeno vrací až po úspěšném místním uložení. Trezor/síť jsou samostatné účinky bez společné transakce.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-29c258325e23b0a2"></a>
### `SiwcSluzba.zapomenoutVse`

**ID:** `SYMBOL-29c258325e23b0a2` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:479`

```dart
Future<SiwcVysledekOdhlaseni> zapomenoutVse()
```

Po odhlášení odstraní celý místní profil včetně registrace.

**Vstupy, výsledek, účinky a meze:** Výjimku odhlášení změní na odvolaniPotvrzeno=false, potom ve frontě smaže klíč. Chyba delete už se šíří. Nemá generaci zabraňující pozdnímu přihlášení profil znovu zapsat.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-fb660312dd66fada"></a>
### `SiwcSluzba._odvolat`

**ID:** `SYMBOL-fb660312dd66fada` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:493`

```dart
Future<bool> _odvolat(
    String? refreshToken,
    String clientId, {
    required int pokusu,
  })
```

Zkusí vzdáleně odvolat refresh token s omezeným opakováním.

**Vstupy, výsledek, účinky a meze:** Null refresh→true. Jen HTTP 200→true; jakýkoli jiný status<500 včetně 204→false bez retry. Síť a>=500 zopakuje do pokusu, mezi kroky čeká 2*i sekund: u3pokusů2 a4s. Výjimky HTTP pohltí; výjimka vlastního čekání se šíří. Posílá token/token_type_hint/client_id, bez jiných údajů.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-6daa5f2cccff33bb"></a>
### `SiwcSluzba._vymenitKod`

**ID:** `SYMBOL-6daa5f2cccff33bb` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:522`

```dart
Future<_Tokeny> _vymenitKod({
    required String code,
    required String verifier,
    required String redirectUri,
    required String clientId,
  })
```

Vymění autorizační kód a PKCE verifier za tokenovou odpověď.

**Vstupy, výsledek, účinky a meze:** Form POST s client_id/code/code_verifier/redirect_uri/resource a grant_type=authorization_code, Accept JSON, timeout 30s. Síť→sit/vymena. 4xx mimo invalid_client→vymenaKoduOdmitnuta; invalid_client→konfigurace;5xx→server. Při 200 parse vyžaduje navíc neprázdný refresh; ID token kontroluje až prihlasit. Bez automatického opakování.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-e38c865a65078f77"></a>
### `SiwcSluzba._chybaOdpovedi`

**ID:** `SYMBOL-e38c865a65078f77` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:575`

```dart
static SiwcChyba _chybaOdpovedi(
    http.Response odp,
    List<String> kody,
    String kde,
  )
```

Převede nepřijatý HTTP výsledek na omezenou technickou chybu.

**Vstupy, výsledek, účinky a meze:** Přesné invalid_client má přednost před 5xx, potom serverOpenAi, jinak neocekavanaOdpoved s prvním sanitizovaným kódem nebo názvem operace. Tělo odpovědi neukládá do chyby.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-68d6a25363a8bc2a"></a>
### `SiwcSluzba._kodyChyby`

**ID:** `SYMBOL-68d6a25363a8bc2a` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:602`

```dart
static List<String> _kodyChyby(String telo)
```

Vybere možné chybové kódy z JSON odpovědi.

**Vstupy, výsledek, účinky a meze:** V pořadí error jako text, error.code/type, kořenový code/error_code. Jen neprázdné řetězce délky<=64. Bez lowercase, trim, deduplikace nebo syntaktického filtru; sanitizace se děje až při použití v logu/chybě. Chybný JSON či jiný kořen vrací prázdný seznam.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-285e58bb0a6b6319"></a>
### `SiwcSluzba._kodyChyby.pridat`

**ID:** `SYMBOL-285e58bb0a6b6319` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:609`

```dart
void pridat(Object? v)
```

Připojí jeden přijatelně dlouhý text do seznamu kódů.

**Vstupy, výsledek, účinky a meze:** Null/netext/empty/>64 ignoruje, jinak zachová přesný řetězec i duplicity.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-2e66ba06e27e8f8e"></a>
### `SiwcSluzba._rozdelitScope`

**ID:** `SYMBOL-2e66ba06e27e8f8e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:625`

```dart
static List<String> _rozdelitScope(String? scope)
```

Rozdělí text oprávnění na seznam neprázdných částí.

**Vstupy, výsledek, účinky a meze:** Dělí jen na doslovnou mezeru; tabulátor není oddělovač. Null→prázdný const seznam. Nededuplikuje.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-436df83cc7b170e9"></a>
### `SiwcSluzba._rozdelitScope.@where:1`

**ID:** `SYMBOL-436df83cc7b170e9` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:627`

```dart
(s)
```

Odstraní prázdné části po rozdělení scopes mezerou.

**Vstupy, výsledek, účinky a meze:** Text tvořený jiným whitespace projde. Boolean predikát bez vedlejších účinků.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-171792174db23f60"></a>
### `SiwcSluzba._nacistNeboSmazat`

**ID:** `SYMBOL-171792174db23f60` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:629`

```dart
Future<SiwcProfil?> _nacistNeboSmazat()
```

Načte profil nebo po SiwcChyba zkusí odstranit nečitelný záznam.

**Vstupy, výsledek, účinky a meze:** Po chybném čtení vrací null a potlačí původní důvod, na rozdíl od stav. Jiná výjimka než SiwcChyba se šíří. Smazání je best-effort, ne potvrzení skutečného odstranění.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-409e9edc8cb808b8"></a>
### `SiwcSluzba._smazatNecitelne`

**ID:** `SYMBOL-409e9edc8cb808b8` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:638`

```dart
Future<void> _smazatNecitelne()
```

Zapíše omezenou logovací událost a zkusí smazat poškozený profil.

**Vstupy, výsledek, účinky a meze:** Delete výjimku ignoruje. Volající se tedy může tvářit bez profilu i když nečitelný klíč zůstal.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-04ca9418012675b4"></a>
### `SiwcSluzba._poRade`

**ID:** `SYMBOL-04ca9418012675b4` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:647`

```dart
Future<T> _poRade<T>(Future<T> Function() akce)
```

Řadí asynchronní akce v pořadí přijetí a předává jejich jednotlivé výsledky.

**Vstupy, výsledek, účinky a meze:** Naváže akci za _fronta, samostatný Completer vrátí klientovi. Chybu/stack předá c, ale pohltí v řídicím řetězci, takže další akce pokračuje. Nezámkuje načítání mimo frontu ani celý životní cyklus login.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-fcacf80c5a302520"></a>
### `SiwcSluzba._poRade.@then:1`

**ID:** `SYMBOL-fcacf80c5a302520` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:650`

```dart
(_)
```

Vykoná čekající akci a uzavře její Completer.

**Vstupy, výsledek, účinky a meze:** Success vrací hodnotu, chyba zachová exception/stack. Samotná fronta nekončí chybou této akce.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-388262e3679a5a6e"></a>
### `_Tokeny`

**ID:** `SYMBOL-388262e3679a5a6e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:661`

```dart
class _Tokeny
```

Přenáší rozparsovanou tokenovou odpověď uvnitř služby.

**Vstupy, výsledek, účinky a meze:** Access je povinný, refresh/ID/scope/nejdřívější obnova volitelné. ExpiresIn v sekundách. ToString neobsahuje tokenové hodnoty.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-6913556147340c4e"></a>
### `_Tokeny.new`

**ID:** `SYMBOL-6913556147340c4e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:663`

```dart
const _Tokeny({
    required this.accessToken,
    required this.expiresIn,
    this.refreshToken,
    this.idToken,
    this.scope,
    this.earliestRefreshAt,
  })
```

Vytvoří interní tokenovou odpověď.

**Vstupy, výsledek, účinky a meze:** Konstruktor přijímá hotové hodnoty bez vlastních validací; parser je jediná zdejší kontrola vstupního JSON.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-d31dc9c90b5594cd"></a>
### `_Tokeny.zJson`

**ID:** `SYMBOL-d31dc9c90b5594cd` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:679`

```dart
static _Tokeny zJson(String telo)
```

Převede JSON token endpointu na interní model.

**Vstupy, výsledek, účinky a meze:** Chybný JSON/kořen→neocekavanaOdpoved/json, chybějící či prázdný access→access_token. Volitelné texty netrimuje. Expires_in kladné num převede toInt, jinak 3600; například 0.5→0. Neověřuje token_type, JWT ani věrohodnost platnosti. Extrémní čísla data mohou vyhodit původní RangeError.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-be1ace6857292a21"></a>
### `_Tokeny.zJson.s`

**ID:** `SYMBOL-be1ace6857292a21` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:697`

```dart
String? s(String k)
```

Přečte volitelný neprázdný text tokenové odpovědi.

**Vstupy, výsledek, účinky a meze:** Null, netext a prázdný text→null; mezery zachová. Neposuzuje formát tokenu/scopes.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-60dd93d7d70aef01"></a>
### `_Tokeny._cas`

**ID:** `SYMBOL-60dd93d7d70aef01` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:714`

```dart
static DateTime? _cas(Object? v)
```

Tolerantně přečte earliest_refresh_at jako epochu nebo ISO datum.

**Vstupy, výsledek, účinky a meze:** Num>1e11 bere jako milisekundy, num>1e9 jako sekundy×1000, v obou případech round; nižší/rovné1e9→null. Text nejdřív zkusí jako číslo, potom ISO→UTC. Neplatný formát→null, extrémní rozsah nemá catch a může vyhodit RangeError.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-5b525eac48572764"></a>
### `_Tokeny.toString`

**ID:** `SYMBOL-5b525eac48572764` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_prihlaseni.dart:738`

```dart
String toString()
```

Vrátí technické označení tokenové odpovědi bez jejího obsahu.

**Vstupy, výsledek, účinky a meze:** Pevné _Tokeny(…); vhodnost ostatních logů tím není doložena.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

## Modul `mobile/lib/core/ai/siwc/siwc_cubit.dart`

<a id="symbol-f59095ee756955b0"></a>
### `SiwcCubit`

**ID:** `SYMBOL-f59095ee756955b0` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_cubit.dart:8`

```dart
class SiwcCubit
```

Předává stav připojení ChatGPT obrazovkám.

**Vstupy, výsledek, účinky a meze:** Vlastní aktuální SiwcStav a výsledek posledního odhlášení, deleguje službě. Neobsahuje tokeny. Nemá generaci operace; starší načtení může přepsat stav nového přihlášení.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-72b881c1beb82ba3"></a>
### `SiwcCubit.new`

**ID:** `SYMBOL-72b881c1beb82ba3` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_cubit.dart:14`

```dart
SiwcCubit(this._sluzba) : super(const SiwcNeprihlaseno())
```

Převezme službu a začne nepřihlášeným stavem.

**Vstupy, výsledek, účinky a meze:** Nenačítá profil automaticky; obrazovka vyvolává nacist v initState.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-55ca5c085d0f5198"></a>
### `SiwcCubit.nacist`

**ID:** `SYMBOL-55ca5c085d0f5198` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_cubit.dart:21`

```dart
Future<void> nacist()
```

Načte aktuální stav ze služby a předá jej otevřenému Cubitu.

**Vstupy, výsledek, účinky a meze:** Po await ověří isClosed. Chybu nepolyká, starší úspěšný výsledek neporovnává s novější operací.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-fc422b85505c3f00"></a>
### `SiwcCubit.prihlasit`

**ID:** `SYMBOL-fc422b85505c3f00` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_cubit.dart:26`

```dart
Future<void> prihlasit({
    SiwcLoopbackTexty texty = const SiwcLoopbackTexty(),
  })
```

Zahájí přihlášení a překládá jeho výsledek na stav obrazovky.

**Vstupy, výsledek, účinky a meze:** Ve stavu Prihlasuje nic dalšího nespustí. Počáteční emit probíhá před try; na zavřeném objektu může vyhodit. Úspěch mapuje profil, SiwcChyba zachová důvod/kód, ostatní chyby→neocekavanaOdpoved. Po await kontroluje isClosed. PosledniOdhlaseni neresetuje.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-24e81f86d044b7e3"></a>
### `SiwcCubit.zrusit`

**ID:** `SYMBOL-24e81f86d044b7e3` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_cubit.dart:44`

```dart
Future<void> zrusit()
```

Předá požadavek na zrušení přihlášení službě.

**Vstupy, výsledek, účinky a meze:** Samo neemitne nový stav. Přechod obvykle dorazí z výsledku běžícího prihlasit; po dokončeném callbacku se čekající výměna dál může dokončit.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-2dfa8420f27ae591"></a>
### `SiwcCubit.odhlasit`

**ID:** `SYMBOL-2dfa8420f27ae591` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_cubit.dart:47`

```dart
Future<void> odhlasit()
```

Požádá o odhlášení a potom znovu načte stav profilu.

**Vstupy, výsledek, účinky a meze:** Úspěch uloží posledniOdhlaseni; jakoukoli chybu odhlášení změní na false. Následné nacist je mimo catch a může vyhodit. False proto není důkaz, že místní tokeny byly odstraněny.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

<a id="symbol-09865f38a1f1a8a5"></a>
### `SiwcCubit.zapomenout`

**ID:** `SYMBOL-09865f38a1f1a8a5` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_cubit.dart:57`

```dart
Future<void> zapomenout()
```

Požádá o smazání celého profilu a obnoví stav.

**Vstupy, výsledek, účinky a meze:** Stejná obsluha jako odhlasit, ale deleguje zapomenoutVse. Jakoukoli chybu včetně delete označí odvolaniPotvrzeno=false; následné načtení může ukázat zachovanou identitu nebo vyhodit.

**Souvislosti:** [Přihlašovací průchod](../../technika/chatgpt-prihlaseni.md) spojuje ChatGptSekce → SiwcCubit → lazy singleton SiwcSluzba → samostatný HTTP/loopback/ID ověřovač a trezor. AsistentKatalogu získává přes platnyAccessToken přístup pro svůj dotaz; [profil](../../technika/chatgpt-profil-a-stavy.md) vlastní serializaci a stavy. Fronta chrání jednotlivé zápisy, nikoli celou přihlašovací operaci.

