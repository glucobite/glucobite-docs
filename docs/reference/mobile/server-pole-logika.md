# Pole Server: rozhodovací logika změny

[Reference implementace](../README.md) · [Technický výklad](../../technika/adresa-serveru-a-ladici-mobil.md) · [Přihlašovací obrazovka](prihlaseni-obrazovka.md) · [Síťová vrstva](sitova-vrstva.md) · [Místní databáze](mistni-databaze.md)

Zdroj: `mobile/lib/presentation/pages/auth/server_pole_logika.dart`, ručně staticky ověřený 29. října 2026. Přesné otisky a časová osa jsou v pracovní evidenci. Úplná ruční statická inventura vlastních tříd, výčtů, konstruktorů, metod, getterů, helperů a callbacků; Dart analyzer, AST ani parser nebyl spuštěn.

## Modul `mobile/lib/presentation/pages/auth/server_pole_logika.dart`

<a id="symbol-ff02fbecf25e1f52"></a>
### `StavZmenyServeru`

**ID:** `SYMBOL-ff02fbecf25e1f52` · **Druh:** `enum` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole_logika.dart:24–45`

```dart
enum StavZmenyServeru
```

Pojmenovává sedm výsledků pokusu o změnu serveru.

**Vstupy:** Bez vstupu.

**Výsledek:** ok, bezeZmeny, neplatna, nepovolena, neodeslane, neniGlucoBite, nedostupny.

**Účinky:** Žádné.

**Chyby a meze:** Hodnota sama nic neukládá; je interpretována widgetem.

**Souvislosti:** Je hlavní stav VysledekZmenyServeru.

<a id="symbol-0feda30369796c44"></a>
### `VysledekZmenyServeru`

**ID:** `SYMBOL-0feda30369796c44` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole_logika.dart:49–59`

```dart
class VysledekZmenyServeru
```

Nese stav změny a volitelný normalizovaný origin/počet blokátorů.

**Vstupy:** Konstruktor přijímá stav a volitelné origin/pocet.

**Výsledek:** Neměnný výsledkový objekt.

**Účinky:** Žádné.

**Chyby a meze:** Kombinace polí není typově omezena podle stavu; zmenServer je plní konvenčně.

**Souvislosti:** ServerPole podle něj volí chybu a akce.

<a id="symbol-93ccc243e05ce663"></a>
### `VysledekZmenyServeru.new`

**ID:** `SYMBOL-93ccc243e05ce663` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole_logika.dart:50–50`

```dart
const VysledekZmenyServeru(this.stav, {this.origin, this.pocet})
```

Složí hodnotu výsledku změny serveru.

**Vstupy:** Povinný stav, volitelný origin a PocetNeodeslanych.

**Výsledek:** Const objekt.

**Účinky:** Žádné.

**Chyby a meze:** Nevynucuje, že pocet existuje jen pro neodeslane.

**Souvislosti:** Všechny návraty zmenServer používají tento konstruktor.

<a id="symbol-8402bd3eb978b758"></a>
### `OverServer`

**ID:** `SYMBOL-8402bd3eb978b758` · **Druh:** `typedef` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole_logika.dart:62–63`

```dart
typedef OverServer = Future<({OvereniServeru stav, VersionInfoModuly moduly})> Function(String origin)
```

Popisuje injektovatelnou funkci ověření serveru.

**Vstupy:** Normalizovaný origin.

**Výsledek:** Future recordu stav+moduly.

**Účinky:** Účinky určuje implementace.

**Chyby a meze:** Typ sám chyby neomezuje.

**Souvislosti:** zmenServer používá předanou funkci, jinak ServerConfig.overServer.

<a id="symbol-d68c5e7d2a63e65a"></a>
### `zmenServer`

**ID:** `SYMBOL-d68c5e7d2a63e65a` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole_logika.dart:67–120`

```dart
Future<VysledekZmenyServeru> zmenServer(String vstup, {required Future<PocetNeodeslanych> Function() pocitej, OverServer? over, SharedPreferences? prefs, bool ladici = kDebugMode})
```

Řídí bezpečnou změnu serveru v přesném pořadí lokální kontroly, sítě a zápisu.

**Vstupy:** Text adresy, povinné async počítadlo a volitelné ověření/preference/debug.

**Výsledek:** Výsledkový objekt; jen stav ok znamená nově uložený server.

**Účinky:** Při úspěchu volá ulozOrigin, publikuje moduly a diagnostický otisk.

**Chyby a meze:** Shodný normalizovaný origin vrátí bezeZmeny před počtem i sítí. Výjimku počítání mění na syntetický blokátor, ale callback smí vrátit nic; ServerPole tak činí při chybějící DB. Chyby over/ulozOrigin propaguje.

**Souvislosti:** ServerPole jej volá z _ulozit; musí běžet jen v odhlášeném UI.

<a id="symbol-d1443650e9a523e8"></a>
### `slovoZahoditOpsano`

**ID:** `SYMBOL-d1443650e9a523e8` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole_logika.dart:126–127`

```dart
bool slovoZahoditOpsano(String vstup)
```

Porovná potvrzovací text s konstantou ZAHODIT.

**Vstupy:** Libovolný text.

**Výsledek:** true po trim a převodu na velká písmena při přesné shodě.

**Účinky:** Žádné.

**Chyby a meze:** Jde o UI pojistku, ne autentizaci ani kryptografické potvrzení.

**Souvislosti:** ZahoditNeodeslaneDialog podle něj povoluje destruktivní tlačítko.

<a id="symbol-f3c2f7d28f3ae854"></a>
### `ukazatRegistraci`

**ID:** `SYMBOL-f3c2f7d28f3ae854` · **Umístění:** `mobile/lib/presentation/pages/auth/server_pole_logika.dart:135–141`

```dart
bool ukazatRegistraci({required bool flagBuildu, required bool? registraceNaServeru, bool? pozvankyNaServeru})
```

Vrací `flagBuildu && (registraceNaServeru != false || pozvankyNaServeru == true)`. Household true tedy zpřístupní odkaz i při explicitním `registration=false`, aby bylo kam zadat platný kód. Funkce pouze rozhoduje o viditelnosti odkazu; first-admin, pozvánku a konečné povolení rozhoduje server.

## Pole, konstanty a hodnoty výčtů

- `module`: `kSlovoZahodit = ZAHODIT`. Typ konstanty je `String`.

`VysledekZmenyServeru` má `final StavZmenyServeru stav` (povinný poziční argument), `final String? origin` a `final PocetNeodeslanych? pocet` (oba výchozí `null`). Tyto hodnoty popisují výsledek jednoho pokusu, nikoli trvalou změnu stavu samy o sobě.

- `StavZmenyServeru`: `ok`, `bezeZmeny`, `neplatna`, `nepovolena`, `neodeslane`, `neniGlucoBite`, `nedostupny`.

## Hranice důkazu

Reference popisuje aktuální text podle statického čtení zdroje. Neproběhl import aplikace, Dart/Flutter, test, runtime, AST/parser, databáze, SQL, HTTP, build, deploy ani zařízení. Názvy testů a commitů nejsou potvrzením běhu.
