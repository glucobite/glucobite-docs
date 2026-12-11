# Diagnostika handshake: šest stavových callbacků

Tato reference popisuje pouze šest malých těles předaných do `State.setState`: dvě chybové zprávy, dva texty průběhu a dvě závěrečná promítnutí statusu a logu. [Technický průchod](../../technika/debug-handshake-stavove-callbacky.md) vysvětluje jejich pořadí a meze. Žádný handshake, widget, zařízení nebo kryptografie se nespustily.

Zdroj je `mobile/lib/presentation/pages/debug/debug_page.dart`, vlastní fyzické rozsahy jsou 459–461, 476, 480–485, 491–493, 516 a 520–525; byly ručně čteny dne 5. listopadu 2026. Přijaté [rodičovské metody](mobilni-ochrany-r1-md.md) mají shodný celý zdrojový otisk a jejich algoritmy se znovu neposuzují. Celý `State` a `build` i ostatní callbacky jsou mimo nový rozsah.

## Zachycený stav a typové rozlišení

| Pole | Typ | Role |
|---|---|---|
| `_l2pBleDriver` | `Libre2PlusBleDriver?` | Volitelné proměnlivé pole aktuálního driveru; výsledkové callbacky používají nenulové tvrzení nad tímto polem, nikoli instanci zachycenou před čekáním. |
| `_l2pBleStatus` | `String` | Text prezentace, nikoli nezávisle ověřený kryptografický výsledek. |
| `_l2pBleLog` | `String` | Varování se připojují; výsledkové callbacky nahrazují celý log aktuální historií driveru. |

Cíl je vždy `VoidCallback`, rozvinutě `void Function()`. Čtyři fyzická těla jsou bloková a dvě jsou assignment arrow. Žádné z nich nemá `async` a nevyvolává handshake. `Future<void>` je deklarovaný návrat nadřazené metody, která čeká mimo tyto callbacky. Přesný analyzérový typ neanotované closure nebyl měřen ani se netvrdí.

Staré identity se nepřesouvají podle nového pořadí callbacků. Dvě přilehlé UID-null větve na 469–472 a 501–504 mají [samostatné ruční logické identity a výklad](debug-handshake-chybejici-uid.md); nejsou některým ze zdejších šesti záznamů.

<a id="symbol-1c3676838e8bb631"></a>

## _DebugPageState._sendL2pAesHandshake.@setState:1

```dart
void Function()
```

**Rozsah signatury:** jistý target `State.setState`; fyzické tělo `block` bez `async`, parent metoda deklaruje `Future<void>`.

**Účel:** Připojí upozornění o nedostupném BLE připojení do logu AES větve.

**Vstupy a zachycený stav:** Bez parametrů. Zachycuje String _l2pBleLog ve State. Nadřazená větev jej volá při null driveru nebo isConnected!=true; vlastní tělo tuto podmínku nevyhodnocuje.

**Výstup:** VoidCallback target, tedy rozhraní void Function(). Změněným výsledkem je textové pole, nikoli návrat bool či Future.

**Průchod:** Připojí k aktuálnímu logu pevný newline, časový placeholder a chybovou větu. Text upozornění je stejný jako v druhé handshake rodině, identita callbacku ale patří jinému rodiči.

**Vedlejší účinky:** Přiřazení nového spojeného String do _l2pBleLog. Nemění _l2pBleStatus, driver, UID nebo úložiště; nevyvolává handshake.

**Chyby a meze:** Není zde vlastní catch, mounted guard, ověření adresy ani dedup zprávy. Pevný časový placeholder není skutečné měření času chyby.

**Čas, souběh a životnost:** Synchronní blok bez async/await. Při dalším vyvolání se připojí další zpráva k tehdy aktuálnímu logu. Parent metoda je async, tento callback žádný Future nevytváří.

**Skutečné volání:** _DebugPageState._sendL2pAesHandshake v časné větvi pro chybějící nebo nepřipojený driver. Přijaté celé rodičovské tělo se zde znovu neposuzuje.

**Příklad DBGHS6-01 — NOT_EXECUTED:** Předchozí neprázdný log se zachová a dostane další řádek; neproběhne statusreset ani handshake uvnitř callbacku.

Doslovný vlastní výřez 459–461:

```dart
      setState(() {
        _l2pBleLog += '\n[--:--:--] ❌ Not connected — connect first';
      });
```

<a id="symbol-4650b01c03b896e5"></a>

## _DebugPageState._sendL2pAesHandshake.@setState:2

```dart
void Function()
```

**Rozsah signatury:** jistý target `State.setState`; fyzické tělo `arrow_assignment` bez `async`, parent metoda deklaruje `Future<void>`.

**Účel:** Nastaví čitelný text průběhu AES handshake na diagnostické stránce.

**Vstupy a zachycený stav:** Bez parametrů. Zachycuje pouze zapisované String pole _l2pBleStatus; nečte odpověď driveru nebo návrat operace.

**Výstup:** Uvedený typ void Function() je cíl State.setState. Assignment arrow má String výraz, ale v UI targetu není samostatně použitý návratový výsledek; inferovaný closure typ nebyl zjišťován.

**Průchod:** Jediné přiřazení pevného AES Handshake... do statuspole. Ve vlastním těle není jiná větev, await, driver call nebo práce s logem.

**Vedlejší účinky:** Změní pouze _l2pBleStatus. Předchozí obsah logu ponechá a nic neukládá, neodesílá ani nešifruje.

**Chyby a meze:** Text průběhu není výsledek session a callback nemá vlastní catch či rollback. Pokud později nenastane jiná aktualizace, sám nic dalšího nenaplánuje.

**Čas, souběh a životnost:** Synchronní assignment arrow bez async keyword. Rodič jej volá před vlastním await operace driveru; Future patří rodiči a driveru mimo tento callback.

**Skutečné volání:** _DebugPageState._sendL2pAesHandshake před performAesHandshake. Pořadí je doloženo pouze nutným caller řádkem, ne novým přezkumem protokolu.

**Příklad DBGHS6-02 — NOT_EXECUTED:** Dosavadní log zůstane beze změny; text postupu není potvrzením výsledné session.

Doslovný vlastní výřez 476–476:

```dart
    setState(() => _l2pBleStatus = 'AES Handshake...');
```

<a id="symbol-5a60b8a4311580e0"></a>

## _DebugPageState._sendL2pAesHandshake.@setState:3

```dart
void Function()
```

**Rozsah signatury:** jistý target `State.setState`; fyzické tělo `block` bez `async`, parent metoda deklaruje `Future<void>`.

**Účel:** Promítne aktuální příznak session a historii driveru do závěrečného AES UI textu.

**Vstupy a zachycený stav:** Bez parametrů. Čte nullable State pole _l2pBleDriver přes !, jeho bool hasAesSession a logHistory. Nečte samostatný bool návrat handshake ani identifikátor pokusu.

**Výstup:** VoidCallback target. Zapíše dva textové výsledky do State: status podle property a spojený log. Žádný Future, session objekt či kryptografický důkaz nevrací.

**Průchod:** True hasAesSession vybere AES session ✅, false AES handshake failed. Poté celý _l2pBleLog nahradí aktuální logHistory.join s LF oddělovačem.

**Vedlejší účinky:** Nejprve přiřadí status a potom přepíše log, nepřipojuje jen nový řádek. Nedoplňuje maskování historie, persistence, časovou značku nebo nové ověření session.

**Chyby a meze:** Není zde null guard ani catch. Null v poli při ! vede k chybě před čtením property. Případná chyba pozdějšího čtení historie nevrací už provedené přiřazení statusu zpět.

**Čas, souběh a životnost:** Synchronní blok bez await. Nadřazená metoda před vyvoláním zkontrolovala mounted po svém await, což není kontrola identity nebo nenull hodnoty driveru. Čte aktuální pole, nikoli instanci zachycenou před čekáním.

**Skutečné volání:** _DebugPageState._sendL2pAesHandshake po návratu operace driveru a po vlastní parent mounted bráně. hasAesSession je zde pouze čtená property, ne nově nezávisle ověřená bezpečnost pokusu.

**Příklad DBGHS6-03 — NOT_EXECUTED:** True property vede k AES session UItextu, false k failuretextu; null driver při vlastním vyvolání nemá lokální guard a ! selže.

Doslovný vlastní výřez 480–485:

```dart
    setState(() {
      _l2pBleStatus = _l2pBleDriver!.hasAesSession
          ? 'AES session ✅'
          : 'AES handshake failed';
      _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
    });
```

<a id="symbol-82e1f6fa908546a9"></a>

## _DebugPageState._sendL2pA1Handshake.@setState:1

```dart
void Function()
```

**Rozsah signatury:** jistý target `State.setState`; fyzické tělo `block` bez `async`, parent metoda deklaruje `Future<void>`.

**Účel:** Připojí upozornění o nedostupném BLE připojení do logu A1 větve.

**Vstupy a zachycený stav:** Bez parametrů. Zachycuje String _l2pBleLog ve State. Nadřazená větev jej volá při null driveru nebo isConnected!=true; vlastní tělo tuto podmínku nevyhodnocuje.

**Výstup:** VoidCallback target, tedy rozhraní void Function(). Změněným výsledkem je textové pole, nikoli návrat bool či Future.

**Průchod:** Připojí k aktuálnímu logu pevný newline, časový placeholder a chybovou větu. Text upozornění je stejný jako v druhé handshake rodině, identita callbacku ale patří jinému rodiči.

**Vedlejší účinky:** Přiřazení nového spojeného String do _l2pBleLog. Nemění _l2pBleStatus, driver, UID nebo úložiště; nevyvolává handshake.

**Chyby a meze:** Není zde vlastní catch, mounted guard, ověření adresy ani dedup zprávy. Pevný časový placeholder není skutečné měření času chyby.

**Čas, souběh a životnost:** Synchronní blok bez async/await. Při dalším vyvolání se připojí další zpráva k tehdy aktuálnímu logu. Parent metoda je async, tento callback žádný Future nevytváří.

**Skutečné volání:** _DebugPageState._sendL2pA1Handshake v časné větvi pro chybějící nebo nepřipojený driver. Přijaté celé rodičovské tělo se zde znovu neposuzuje.

**Příklad DBGHS6-04 — NOT_EXECUTED:** Dvojí samostatné vyvolání připojí chybovou zprávu dvakrát; žádný dedup nebo čtení UID není v tomto těle.

Doslovný vlastní výřez 491–493:

```dart
      setState(() {
        _l2pBleLog += '\n[--:--:--] ❌ Not connected — connect first';
      });
```

<a id="symbol-578ee043b5ddc9dc"></a>

## _DebugPageState._sendL2pA1Handshake.@setState:2

```dart
void Function()
```

**Rozsah signatury:** jistý target `State.setState`; fyzické tělo `arrow_assignment` bez `async`, parent metoda deklaruje `Future<void>`.

**Účel:** Nastaví čitelný text průběhu A1 handshake na diagnostické stránce.

**Vstupy a zachycený stav:** Bez parametrů. Zachycuje pouze zapisované String pole _l2pBleStatus; nečte odpověď driveru nebo návrat operace.

**Výstup:** Uvedený typ void Function() je cíl State.setState. Assignment arrow má String výraz, ale v UI targetu není samostatně použitý návratový výsledek; inferovaný closure typ nebyl zjišťován.

**Průchod:** Jediné přiřazení pevného A1 Handshake... do statuspole. Ve vlastním těle není jiná větev, await, driver call nebo práce s logem.

**Vedlejší účinky:** Změní pouze _l2pBleStatus. Předchozí obsah logu ponechá a nic neukládá, neodesílá ani nešifruje.

**Chyby a meze:** Text průběhu není výsledek session a callback nemá vlastní catch či rollback. Pokud později nenastane jiná aktualizace, sám nic dalšího nenaplánuje.

**Čas, souběh a životnost:** Synchronní assignment arrow bez async keyword. Rodič jej volá před vlastním await operace driveru; Future patří rodiči a driveru mimo tento callback.

**Skutečné volání:** _DebugPageState._sendL2pA1Handshake před performA1Handshake. Pořadí je doloženo pouze nutným caller řádkem, ne novým přezkumem protokolu.

**Příklad DBGHS6-05 — NOT_EXECUTED:** Po přiřazení je status A1, ale callback sám nezajistí další výsledek nebo rollback.

Doslovný vlastní výřez 516–516:

```dart
    setState(() => _l2pBleStatus = 'A1 Handshake...');
```

<a id="symbol-3b04654b191a393e"></a>

## _DebugPageState._sendL2pA1Handshake.@setState:3

```dart
void Function()
```

**Rozsah signatury:** jistý target `State.setState`; fyzické tělo `block` bez `async`, parent metoda deklaruje `Future<void>`.

**Účel:** Promítne aktuální příznak session a historii driveru do závěrečného A1 UI textu.

**Vstupy a zachycený stav:** Bez parametrů. Čte nullable State pole _l2pBleDriver přes !, jeho bool hasAesSession a logHistory. Nečte samostatný bool návrat handshake ani identifikátor pokusu.

**Výstup:** VoidCallback target. Zapíše dva textové výsledky do State: status podle property a spojený log. Žádný Future, session objekt či kryptografický důkaz nevrací.

**Průchod:** True hasAesSession vybere AES session ✅ (A1), false A1 handshake — no session. Poté celý _l2pBleLog nahradí aktuální logHistory.join s LF oddělovačem.

**Vedlejší účinky:** Nejprve přiřadí status a potom přepíše log, nepřipojuje jen nový řádek. Nedoplňuje maskování historie, persistence, časovou značku nebo nové ověření session.

**Chyby a meze:** Není zde null guard ani catch. Null v poli při ! vede k chybě před čtením property. Případná chyba pozdějšího čtení historie nevrací už provedené přiřazení statusu zpět.

**Čas, souběh a životnost:** Synchronní blok bez await. Nadřazená metoda před vyvoláním zkontrolovala mounted po svém await, což není kontrola identity nebo nenull hodnoty driveru. Čte aktuální pole, nikoli instanci zachycenou před čekáním.

**Skutečné volání:** _DebugPageState._sendL2pA1Handshake po návratu operace driveru a po vlastní parent mounted bráně. hasAesSession je zde pouze čtená property, ne nově nezávisle ověřená bezpečnost pokusu.

**Příklad DBGHS6-06 — NOT_EXECUTED:** Předem true property sama nepředstavuje zde ověřenou novou A1 session; callback neporovnává čas nebo identitu pokusu.

Doslovný vlastní výřez 520–525:

```dart
    setState(() {
      _l2pBleStatus = _l2pBleDriver!.hasAesSession
          ? 'AES session ✅ (A1)'
          : 'A1 handshake — no session';
      _l2pBleLog = _l2pBleDriver!.logHistory.join('\n');
    });
```
