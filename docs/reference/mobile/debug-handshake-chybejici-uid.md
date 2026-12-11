# Diagnostika handshake: chybějící UID z NFC skenu

Dvě malé obsluhy doplňují [šest stavových obsluh handshake](debug-handshake-stavove-callbacky.md). Připojují do diagnostického logu výzvu k NFC skenu, pokud přijatý rodič nezíská UID. Samy neprovádějí NFC, BLE ani kryptografii. [Technický průchod](../../technika/debug-handshake-chybejici-uid.md) vysvětluje vztah k rodiči a hranice chybové zprávy.

Zdroj: `mobile/lib/presentation/pages/debug/debug_page.dart`, ruční čtení 5. listopadu 2026. Vlastní těla jsou 469–472 a 501–504. [Rodičovské metody a získání UID](mobilni-ochrany-r1-md.md) jsou převzatý kontext při shodném zdrojovém otisku; jejich celé algoritmy se zde znovu neposuzují.

## Společný stav a typ

`_l2pBleLog` je pole typu `String` s výchozí prázdnou hodnotou. Obsluhy používají nynější řetězec, nic nemažou a nemění `_l2pBleStatus`. `State.setState` přijímá `VoidCallback`, rozvinutě `void Function()`. Obě těla jsou synchronní bloky bez parametrů. `Future<void>` je deklarovaný návrat rodičů, nikoli těchto callbacků; přesný analyzérový typ neanotované closure nebyl měřen.

Logická přípona `@setState:uid-null` je ruční stabilní pojmenování role. Nepředstírá výstup parseru a nepřiděluje nové fyzické pořadí historickým identitám 1–3.

<a id="symbol-1f40a123ec6893c4"></a>

## Výzva k NFC skenu před AES handshake

Identita: `SYMBOL-1f40a123ec6893c4`. Logické jméno: `_DebugPageState._sendL2pAesHandshake.@setState:uid-null`. Rozsah: 469–472. Cílová signatura: `void Function()`.

**Účel:** Zaznamená, že pro diagnostický AES handshake chybí UID z NFC skenu, aniž by prováděl handshake.

**Vstupy a zachycený stav:** Bez parametrů. Closure zachycuje receiver `_DebugPageState` a mění jeho nenulový `String` `_l2pBleLog`; lokální uid nečte a nepřipojuje jej do zprávy.

**Výstup a typ:** Cíl `State.setState` je `VoidCallback`, rozvinutě `void Function()`. Vlastní blok není async, nevrací Future ani výsledek protokolu. `Future<void>` je návratem nadřazené metody.

**Větvení a návaznost:** Přijatý rodič nejprve odmítne chybějící nebo nepřipojený driver jinou obsluhou. Po získání UID helperem vstoupí při `uid == null` do této větve, předá blok `setState` a bezprostředně po něm vrátí řízení. Vlastní blok pouze provede += obecné výzvy k předchozímu NFC skenu.

**Vedlejší účinky:** Nový spojený řetězec je přiřazen do `_l2pBleLog` a předchozí log zůstává zachován. Text obsahuje jen obecnou chybu a pevný zástupný čas. `_l2pBleStatus`, UID, driver, úložiště ani server nemění; žádnou komunikaci nevyvolává.

**Chyby a omezení:** V těle není `try/catch`, `mounted` guard ani náhradní logika pro neplatný životní cyklus State. Obecná zpráva není důkaz konkrétní příčiny parserového odmítnutí UID; přijatý helper může vrátit `null` i při odmítnutém vstupu.

**Čas, souběh a životnost:** Synchronní blok neobsahuje `await`, timer, zámek, deduplikaci nebo omezení délky logu. Dvě následná vyvolání téže větve připojí dvě výzvy. Nejde o rollback či generační ochranu a tento callback sám nezajišťuje platnost State.

**Místo použití:** Přímým místem použití je `setState` uvnitř `_DebugPageState._sendL2pAesHandshake` na řádcích 469–472. Ostatní přijatá těla rodiče a helperu mají vlastní významy; současný výklad je nepřejímá znovu.

Doslovný bezpečný výřez vlastního těla:

```dart
      setState(() {
        _l2pBleLog +=
            '\n[--:--:--] ❌ Sensor UID unknown — run NFC scan first';
      });
```

**Příklad DUID2-01 — NOT_EXECUTED:** Driver je připojený, ale helper vrátí `null`. Existující symbolický log zůstane a přibude jedna obecná výzva ke skenu. Při dalším stejném vyvolání přibude další; stavový popisek se touto obsluhou nemění. Bez připojeného driveru rodič skončí jinou dříve přijatou větví; při nenulovém UID tuto obsluhu přeskočí.

<a id="symbol-381705ff261e7371"></a>

## Výzva k NFC skenu před A1 handshake

Identita: `SYMBOL-381705ff261e7371`. Logické jméno: `_DebugPageState._sendL2pA1Handshake.@setState:uid-null`. Rozsah: 501–504. Cílová signatura: `void Function()`.

**Účel:** Zaznamená, že pro diagnostický A1 handshake chybí UID z NFC skenu, aniž by prováděl handshake.

**Vstupy a zachycený stav:** Bez parametrů. Closure zachycuje receiver `_DebugPageState` a mění jeho nenulový `String` `_l2pBleLog`; lokální uid nečte a nepřipojuje jej do zprávy.

**Výstup a typ:** Cíl `State.setState` je `VoidCallback`, rozvinutě `void Function()`. Vlastní blok není async, nevrací Future ani výsledek protokolu. `Future<void>` je návratem nadřazené metody.

**Větvení a návaznost:** Přijatý rodič nejprve odmítne chybějící nebo nepřipojený driver jinou obsluhou. Po získání UID helperem vstoupí při `uid == null` do této větve, předá blok `setState` a bezprostředně po něm vrátí řízení. Vlastní blok pouze provede += obecné výzvy k předchozímu NFC skenu.

**Vedlejší účinky:** Nový spojený řetězec je přiřazen do `_l2pBleLog` a předchozí log zůstává zachován. Text obsahuje jen obecnou chybu a pevný zástupný čas. `_l2pBleStatus`, UID, driver, úložiště ani server nemění; žádnou komunikaci nevyvolává.

**Chyby a omezení:** V těle není `try/catch`, `mounted` guard ani náhradní logika pro neplatný životní cyklus State. Obecná zpráva není důkaz konkrétní příčiny parserového odmítnutí UID; přijatý helper může vrátit `null` i při odmítnutém vstupu.

**Čas, souběh a životnost:** Synchronní blok neobsahuje `await`, timer, zámek, deduplikaci nebo omezení délky logu. Dvě následná vyvolání téže větve připojí dvě výzvy. Nejde o rollback či generační ochranu a tento callback sám nezajišťuje platnost State.

**Místo použití:** Přímým místem použití je `setState` uvnitř `_DebugPageState._sendL2pA1Handshake` na řádcích 501–504. Ostatní přijatá těla rodiče a helperu mají vlastní významy; současný výklad je nepřejímá znovu.

Doslovný bezpečný výřez vlastního těla:

```dart
      setState(() {
        _l2pBleLog +=
            '\n[--:--:--] ❌ Sensor UID unknown — run NFC scan first';
      });
```

**Příklad DUID2-02 — NOT_EXECUTED:** Driver je připojený, ale helper vrátí `null`. Existující symbolický log zůstane a přibude jedna obecná výzva ke skenu. Při dalším stejném vyvolání přibude další; stavový popisek se touto obsluhou nemění. Bez připojeného driveru rodič skončí jinou dříve přijatou větví; při nenulovém UID tuto obsluhu přeskočí.

