# Reference profilu a stavů připojení ChatGPT

[Reference](../README.md) · [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) · [Nastavení](../../uzivatel/nastaveni.md)

34 významových karet čtyř celých modulů. 55 izolovaných kontrol původních těl; zabezpečené úložiště a debugPrint nahrazeny výslovným nosičem v paměti. Skutečné přihlášení, HTTP ani telefon tímto během ověřeny nebyly. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/core/ai/siwc/siwc_chyba.dart`

<a id="symbol-0c4d196cac20358f"></a>
### `SiwcDuvod`

**ID:** `SYMBOL-0c4d196cac20358f` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_chyba.dart:3`

```dart
enum SiwcDuvod
```

Vymezuje dvacet důvodů přihlášení, odhlášení a nedostupnosti asistenta.

**Vstupy, výsledek, účinky a meze:** Enum nese pouze stabilní kód důvodu: zrušení, timeout, prohlížeč/posluchač, callback/client_id, síť/server, token/účet/relace, konfigurace/úložiště/oprávnění a nečitelná odpověď. Konkrétní českou větu vybírá textSiwcDuvodu; sám nezachytává chyby.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-92fecca4af014c07"></a>
### `SiwcChyba`

**ID:** `SYMBOL-92fecca4af014c07` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_chyba.dart:73`

```dart
class SiwcChyba
```

Přenáší důvod chyby SIWC s volitelným kódem a HTTP statusem.

**Vstupy, výsledek, účinky a meze:** Nemá pole pro celý token, odpověď nebo e-mail; bezpečnost textu kod však vyžaduje dodržení smlouvy volajícího. Konstruktor ani toString řetězec nesanitizují.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-15f4d4177b854bd0"></a>
### `SiwcChyba.new`

**ID:** `SYMBOL-15f4d4177b854bd0` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_chyba.dart:76`

```dart
const SiwcChyba(this.duvod, {this.kod, this.httpStatus})
```

Uloží důvod, volitelný technický kód a HTTP status.

**Vstupy, výsledek, účinky a meze:** Přijímá libovolný kod; podle záměru má být předem omezen přes SiwcLog.bezpecnyKod. Nevytváří síťový požadavek.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-12b011ee647c2a47"></a>
### `SiwcChyba.toString`

**ID:** `SYMBOL-12b011ee647c2a47` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_chyba.dart:85`

```dart
String toString()
```

Vytvoří technický popis výjimky z jejích polí.

**Vstupy, výsledek, účinky a meze:** Vypíše název důvodu a jen nenulový kód/status. Kód se vloží přímo, takže metoda sama není univerzální redakce tajemství.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-44dd335a0d86ed11"></a>
### `SiwcLog`

**ID:** `SYMBOL-44dd335a0d86ed11` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_chyba.dart:91`

```dart
class SiwcLog
```

Soustředí technické logování přihlašovacího modulu.

**Vstupy, výsledek, účinky a meze:** Nabízí formátovanou událost a filtr externího kódu. Nezajišťuje redakci libovolného vstupního textu ani ostatních logovacích cest.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-4b6f257c11e452b5"></a>
### `SiwcLog.udalost`

**ID:** `SYMBOL-4b6f257c11e452b5` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_chyba.dart:97`

```dart
static void udalost(String udalost, {int? status, String? kod})
```

Zapíše událost SIWC přes debugPrint s případným statusem a očištěným kódem.

**Vstupy, výsledek, účinky a meze:** Udalost je vložena přímo a musí být kontrolovaná konstanta volajícího; pouze kod projde bezpecnyKod. Nenulový kód očištěný na null se ve výsledném řetězci ukáže jako kod=null. Skutečný Flutter logovací kanál test nahrazuje paměťovým seznamem.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-edf7c3eec1f91a29"></a>
### `SiwcLog.bezpecnyKod`

**ID:** `SYMBOL-edf7c3eec1f91a29` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_chyba.dart:105`

```dart
static String? bezpecnyKod(String? kod)
```

Omezí externí chybový kód na krátký technický identifikátor.

**Vstupy, výsledek, účinky a meze:** Null zůstane null; více než 64 UTF-16 jednotek se celé nahradí kod_prilis_dlouhy ještě před čištěním. Jinak lowercase a ponechání a–z, číslic, podtržítka, tečky a pomlčky; prázdný výsledek null. Nejde o rozpoznávač tokenů: krátký text složený z povolených znaků může projít.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

## Modul `mobile/lib/core/ai/siwc/siwc_stav.dart`

<a id="symbol-cb2739d8a409bb2e"></a>
### `SiwcStav`

**ID:** `SYMBOL-cb2739d8a409bb2e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:3`

```dart
class SiwcStav
```

Společný uzavřený základ stavů přihlášení určených obrazovkám.

**Vstupy, výsledek, účinky a meze:** Stavové třídy neobsahují přístupový, obnovovací ani ID token. Vytváří je služba/Cubit; přihlášený stav může obsahovat e-mail a plán pro zobrazení.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-4d766b8d66a7b2e6"></a>
### `SiwcStav.new`

**ID:** `SYMBOL-4d766b8d66a7b2e6` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:7`

```dart
const SiwcStav()
```

Inicializuje společný konstantní základ stavů.

**Vstupy, výsledek, účinky a meze:** Bez vlastních polí a účinků; používají ho podtřídy.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-5c6a8a694bb85bf5"></a>
### `SiwcNeprihlaseno`

**ID:** `SYMBOL-5c6a8a694bb85bf5` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:10`

```dart
class SiwcNeprihlaseno
```

Popisuje nepřihlášení, případný důvod a existenci známé registrace.

**Vstupy, výsledek, účinky a meze:** Duvod/kod mohou vysvětlit nucené odhlášení. ZnamyUcet označuje uložené client_id, nikoli platné přístupové tokeny nebo serverové ověření účtu.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-6d8a9c9b74095bc5"></a>
### `SiwcNeprihlaseno.new`

**ID:** `SYMBOL-6d8a9c9b74095bc5` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:13`

```dart
const SiwcNeprihlaseno({this.duvod, this.kod, this.znamyUcet = false})
```

Uloží volitelné vysvětlení nepřihlášeného stavu.

**Vstupy, výsledek, účinky a meze:** Výchozí duvod/kod null a znamyUcet false; hodnoty konstruktor nezjišťuje z úložiště.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-6038b70f78c20bef"></a>
### `SiwcPrihlasuje`

**ID:** `SYMBOL-6038b70f78c20bef` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:23`

```dart
class SiwcPrihlasuje
```

Označuje probíhající přihlašovací pokus pro UI.

**Vstupy, výsledek, účinky a meze:** Nemá pole s URL, kódem ani tokeny. Samotná instance nedokládá, že systém skutečně otevřel prohlížeč.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-30fbfea64bf541ac"></a>
### `SiwcPrihlasuje.new`

**ID:** `SYMBOL-30fbfea64bf541ac` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:25`

```dart
const SiwcPrihlasuje()
```

Vytvoří konstantní stav čekání na přihlášení.

**Vstupy, výsledek, účinky a meze:** Bez sítě, systémového dialogu a vedlejších účinků.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-eee75ed9d8c755ed"></a>
### `SiwcPrihlaseno`

**ID:** `SYMBOL-eee75ed9d8c755ed` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:28`

```dart
class SiwcPrihlaseno
```

Odděluje přihlášený účet od oprávnění asistenta využít jeho přístup.

**Vstupy, výsledek, účinky a meze:** Nese asistentPovolen a volitelný e-mail/plán. False může existovat i v přihlášeném stavu; členství/limit předplatného tento datový typ sám neověřuje.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-a1b6f43001388b02"></a>
### `SiwcPrihlaseno.new`

**ID:** `SYMBOL-a1b6f43001388b02` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:30`

```dart
const SiwcPrihlaseno({
    required this.asistentPovolen,
    this.email,
    this.plan,
  })
```

Uloží povinnou možnost asistenta a volitelnou zobrazovanou identitu.

**Vstupy, výsledek, účinky a meze:** Nevynucuje přítomnost e-mailu/plánu ani oprávnění; rozhodnutí musí dodat služba.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-cb437240b1039454"></a>
### `SiwcChybaStav`

**ID:** `SYMBOL-cb437240b1039454` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:44`

```dart
class SiwcChybaStav
```

Nese poslední neúspěch přihlášení nebo odhlášení pro UI.

**Vstupy, výsledek, účinky a meze:** Má důvod a volitelný kód, bez raw odpovědi/tokenů. Není totéž co uložený profil nebo síťová výjimka.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-c24397ba1c8ce515"></a>
### `SiwcChybaStav.new`

**ID:** `SYMBOL-c24397ba1c8ce515` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_stav.dart:46`

```dart
const SiwcChybaStav(this.duvod, {this.kod})
```

Vytvoří stav chyby z důvodu a kódu.

**Vstupy, výsledek, účinky a meze:** Konstruktor kód nečistí a nic nezapisuje; překlad a další akce jsou mimo model.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

## Modul `mobile/lib/core/ai/siwc/siwc_konstanty.dart`

<a id="symbol-989b9c7b34a10bc5"></a>
### `SiwcKonstanty`

**ID:** `SYMBOL-989b9c7b34a10bc5` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_konstanty.dart:1`

```dart
class SiwcKonstanty
```

Definuje veřejnou konfiguraci přihlašovacího protokolu tohoto klienta.

**Vstupy, výsledek, účinky a meze:** Obsahuje adresy auth/token/revoke/JWKS, šest scopes včetně přímého použití, resource, dynamické client ID, loopback a časové meze. Tyto hodnoty nejsou tajné přístupové údaje. Popis dokládá kód klienta; samotné konstanty nejsou nezávislým potvrzením aktuálních podmínek poskytovatele.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-65b9440ecff77a83"></a>
### `SiwcKonstanty.redirectUri`

**ID:** `SYMBOL-65b9440ecff77a83` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_konstanty.dart:74`

```dart
static String redirectUri(int port)
```

Sestaví návratovou URI z pevného loopback hostu/cesty a předaného portu.

**Vstupy, výsledek, účinky a meze:** Tvar `http://127.0.0.1:<port>/auth/callback`. Port nevaliduje; test s −1 vrací také takový řetězec. Skutečný bind, volbu portu a zachycení callbacku vlastní posluchač.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

## Modul `mobile/lib/core/ai/siwc/siwc_uloziste.dart`

<a id="symbol-7c10cf924a6d4484"></a>
### `SiwcProfil`

**ID:** `SYMBOL-7c10cf924a6d4484` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:7`

```dart
class SiwcProfil
```

Uchovává celý místní profil připojení ChatGPT včetně přístupových tajemství.

**Vstupy, výsledek, účinky a meze:** Odděluje host/client identitu, ověřený ID token jako nápovědu, access/refresh tokeny, časy, scopes, důvod odhlášení a metadata asistenta. ToJson je citlivý kompletní obsah, nikoli výstup do logu. Konstruktor seznam scopes nekopíruje do neměnné struktury.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-6ce7ba2aa4285135"></a>
### `SiwcProfil.new`

**ID:** `SYMBOL-6ce7ba2aa4285135` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:15`

```dart
const SiwcProfil({
    required this.extAgentHostId,
    this.clientId,
    this.sub,
    this.email,
    this.plan,
    this.idToken,
    this.accessToken,
    this.refreshToken,
    this.expiresAt,
    this.earliestRefreshAt,
    this.scopes = const <String>[],
    this.odhlasenoDuvod,
    this.odhlasenoKod,
    this.model,
    this.uvitaniZobrazeno = false,
    this.webSearch = 'nevime',
  })
```

Vytvoří profil s povinným extAgentHostId a volitelnou identitou/tokeny/metadaty.

**Vstupy, výsledek, účinky a meze:** Povinnost je pouze typová; prázdný host či token konstruktor sám neodmítne. Výchozí scopes prázdné, uvítání false a webSearch nevime. Verze serializace je 1.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-bcfac52d5f983bdc"></a>
### `SiwcProfil.maTokeny`

**ID:** `SYMBOL-bcfac52d5f983bdc` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:68`

```dart
bool get maTokeny
```

Ověří nenulovou přítomnost access i refresh tokenu.

**Vstupy, výsledek, účinky a meze:** Nezkoumá délku, podpis, rozsah oprávnění nebo vypršení; přímý profil se dvěma prázdnými řetězci vrací true. Parser úložiště prázdné řetězce mění na null.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-bb254d7ba817dc07"></a>
### `SiwcProfil.copyWith`

**ID:** `SYMBOL-bb254d7ba817dc07` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:70`

```dart
SiwcProfil copyWith({
    String? clientId,
    String? sub,
    String? email,
    String? plan,
    String? idToken,
    String? accessToken,
    String? refreshToken,
    DateTime? expiresAt,
    DateTime? earliestRefreshAt,
    List<String>? scopes,
    String? model,
    bool? uvitaniZobrazeno,
    String? webSearch,
    bool smazatEarliestRefreshAt = false,
    bool smazatOdhlaseni = false,
    bool smazatModel = false,
  })
```

Vytvoří změněnou kopii profilu s výslovnými přepínači pro vybraná vymazání.

**Vstupy, výsledek, účinky a meze:** Běžné null argumenty ponechávají staré hodnoty; nelze jimi vymazat token/email. SmazatEarliestRefreshAt, smazatOdhlaseni a smazatModel mají přednost a nastavují příslušná pole na null. Host se nemění, scopes bez nového seznamu sdílejí původní referenci.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-bb92782e5b69cdce"></a>
### `SiwcProfil.bezTokenu`

**ID:** `SYMBOL-bb92782e5b69cdce` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:109`

```dart
SiwcProfil bezTokenu({SiwcDuvod? duvod, String? kod})
```

Vytvoří odhlášenou podobu profilu a zachová identitu pro další přihlášení.

**Vstupy, výsledek, účinky a meze:** Odstraní access/refresh, expiresAt, earliestRefreshAt a scopes. Zachová host, clientId, sub, e-mail, plán, ID token, model, uvítání a webSearch. Důvod/kód vezme z parametrů, výchozí null smaže předchozí důvod. Samo nic neukládá ani neodvolává na serveru.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-1f27e08bafc23b8d"></a>
### `SiwcProfil.toJson`

**ID:** `SYMBOL-1f27e08bafc23b8d` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:126`

```dart
Map<String, dynamic> toJson()
```

Serializuje kompletní profil do jedné mapy pro zabezpečené úložiště.

**Vstupy, výsledek, účinky a meze:** Zahrnuje verze=1 a všechna pole včetně null a tokenů. Časy převede na UTC ISO text, důvod na enum.name. Výsledná mapa se nesmí zaměňovat s bezpečným toString.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-c09ac009cbb995fc"></a>
### `SiwcProfil.fromJson`

**ID:** `SYMBOL-c09ac009cbb995fc` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:146`

```dart
static SiwcProfil fromJson(Map<String, dynamic> j)
```

Načte profil z mapy zabezpečeného úložiště.

**Vstupy, výsledek, účinky a meze:** Host musí být neprázdný String; mezery nebo ne-UUID formát projdou. Verzi JSON neověřuje. Volitelné řetězce musí být neprázdné, časy se tolerantně parsují do UTC, neznámý důvod ignoruje. Scopes filtruje na String bez deduplikace nebo odstranění prázdných; uvítání přijme pouze true, webSearch výchozí nevime. Nevaliduje JWT nebo scopes proti poskytovateli.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-601e2fd5765f97ca"></a>
### `SiwcProfil.fromJson.s`

**ID:** `SYMBOL-601e2fd5765f97ca` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:151`

```dart
String? s(String k)
```

Přečte nepovinný neprázdný řetězec pod daným klíčem.

**Vstupy, výsledek, účinky a meze:** Netextová hodnota, null nebo prázdný řetězec vrací null. Trim neprovádí; samotné mezery zachová.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-05e164deced9617d"></a>
### `SiwcProfil.fromJson.d`

**ID:** `SYMBOL-05e164deced9617d` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:156`

```dart
DateTime? d(String k)
```

Převede nepovinný text data na UTC nebo null.

**Vstupy, výsledek, účinky a meze:** Použije s a DateTime.tryParse. Neplatný formát se nevydává za chybu celého profilu; platný čas se neposuzuje proti nyní.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-5c2b4ca18e79362e"></a>
### `SiwcProfil.toString`

**ID:** `SYMBOL-5c2b4ca18e79362e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:187`

```dart
String toString()
```

Poskytne úzký technický přehled bez obsahu identity a tokenů.

**Vstupy, výsledek, účinky a meze:** Vypíše pouze booleany přítomnosti clientId a maTokeny. Nezobrazuje e-mail, host ani tokenové řetězce.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-fb5de48f7278b2f3"></a>
### `SiwcUloziste`

**ID:** `SYMBOL-fb5de48f7278b2f3` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:193`

```dart
class SiwcUloziste
```

Čte a zapisuje jeden JSON profil pod klíčem siwc_profil_v1.

**Vstupy, výsledek, účinky a meze:** Vlastní FlutterSecureStorage nebo předanou náhradu. Jediné write drží dvojici tokenů ve stejném JSON; skutečná platformní atomicita a odolnost proti výpadku tím nejsou samy doloženy. Úložiště není per-user namespace; změna účtu musí profil uklidit.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-613c67743e3a4f30"></a>
### `SiwcUloziste.new`

**ID:** `SYMBOL-613c67743e3a4f30` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:195`

```dart
SiwcUloziste({FlutterSecureStorage? trezor})
      : _trezor = trezor ?? const FlutterSecureStorage()
```

Převezme zabezpečené úložiště nebo vytvoří výchozí FlutterSecureStorage.

**Vstupy, výsledek, účinky a meze:** Konstruktor nečte žádná data. Parametr umožňuje izolované ověření; skutečný Android trezor tím není otestovaný.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-6551c8c52db282b7"></a>
### `SiwcUloziste.nacist`

**ID:** `SYMBOL-6551c8c52db282b7` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:204`

```dart
Future<SiwcProfil?> nacist()
```

Vrátí uložený profil, null při absenci nebo srozumitelný důvod nečitelnosti.

**Vstupy, výsledek, účinky a meze:** Chyba read se převede na ulozisteNecitelne/cteni. Null nebo prázdný text vrací null. Chybný JSON, jiný typ kořene nebo selhání parseru profilu se převede na ulozisteNecitelne/json. Sama poškozený záznam nemaže ani neopravuje.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-0c9ce4570856c16c"></a>
### `SiwcUloziste.ulozit`

**ID:** `SYMBOL-0c9ce4570856c16c` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:223`

```dart
Future<void> ulozit(SiwcProfil profil)
```

Předá celý profil jako jediný JSON řetězec zabezpečenému úložišti.

**Vstupy, výsledek, účinky a meze:** Await vlastní volající. Chybu serializace/write nepřekládá na SiwcChyba, šíří původní výjimku. Neprovádí další read-back ani serverové potvrzení.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

<a id="symbol-6b417fa2b7097bc0"></a>
### `SiwcUloziste.smazat`

**ID:** `SYMBOL-6b417fa2b7097bc0` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_uloziste.dart:226`

```dart
Future<void> smazat()
```

Požádá trezor o odstranění celého profilu.

**Vstupy, výsledek, účinky a meze:** Maže jediný klíč včetně identitních hintů; neprovádí síťové revoke. Původní chyba delete se šíří, odstranění na zařízení nebylo dokumentačním testem provedeno.

**Souvislosti:** [Profil a stavy](../../technika/chatgpt-profil-a-stavy.md) vysvětlují rozdíl interních tokenů, dat pro obrazovky a logů. SiwcSluzba profil čte/ukládá a vytváří stav, SiwcCubit předává změny obrazovkám, [úklid účtu](../../technika/uklid-uctu.md) maže celý klíč při změně účtu GlucoBite.

