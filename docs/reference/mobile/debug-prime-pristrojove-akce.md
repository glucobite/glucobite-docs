# Přímé diagnostické akce zařízení a místních dat

Tato reference popisuje pouze čtyři malé obsluhy tlačítek. [Technický průchod](../../technika/debug-prime-pristrojove-akce.md) vysvětluje podmínky jejich dostupnosti. Zdroj `mobile/lib/presentation/pages/debug/debug_page.dart` byl čten v přesných vlastních jednovýrazových řádcích dne 5. listopadu 2026. Žádné tlačítko, test, přihlášení nebo data se v této práci nespustily.

Jistý typ cílového UI callbacku je `void Function()`; skutečná neanotovaná arrow closure nebyla analyzérem měřena. Deklarovaný návrat helperu je uložen zvlášť. Podkladové metody mají stejný accepted source otisk jako nynější soubor a jejich algoritmy se nepřejímají znovu.

## Zachycený stav a kontext

| Pole | Typ a počátek | Místní role |
|---|---|---|
| `_l2pBleRunning` | `bool`; `false` | Místní podmínka obou přímých handshake ovladačů, nikoli výsledek připojení. |
| `_lastScannedPenId` | `String?`; `null implicit` | Nenull zpřístupní odstraňovací tlačítko; konkrétní hodnotu práce nečte. |

Tyto ovladače jsou součástí větve `_loaded`; toto vymezení neobnovuje celý State/build, načítání počtů ani routovací podmínky obrazovky.

<a id="symbol-96aca0e5e3a728e0"></a>

## _DebugPageState.build.@callback:7 — A1 Handshake

```dart
void Function()
```

**Typová hranice:** uveden je target; delegovaná metoda deklaruje `Future<void>`. Její [přijatý kontrakt](mobilni-ochrany-r1-md.md#symbol-6ed94edd5456c80c) je samostatný.

**Účel:** Vyvolá přímou A1 metodu z vedlejšího L2P ovládacího panelu.

**Vstupy a zachycený stav:** Bez parametrů a bez explicitních argumentů helperu. Zachycuje receiver State; konfigurační nebo přihlašovací vstupy případně čte až delegovaná metoda.

**Výstup:** Jistý target je void Function(), volaný výraz má deklaraci `Future<void>`. Přesný inferovaný typ neanotované expression closure se netvrdí a UI target sám nezaručuje čekání na dokončení helperu.

**Průchod:** Jediný přímý výraz _sendL2pA1Handshake(). Closure není označená async a nepřidává await nebo další interpretaci výsledku. Při true _l2pBleRunning se použije callback, jinak onPressed=null. Uvnitř vlastního těla se tato vnější podmínka znovu netestuje.

**Vedlejší účinky:** Přímým účinkem je vyvolání již přijaté metody. Vlastní řádek nemá samostatný zápis do State, preferences, DAO či logu; konkrétní účinky helperu mají oddělený kontrakt a nejsou zde znovu ověřeny.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo kontrola výsledku. Popisek tlačítka není důkaz provedeného testu, připojení nebo úspěšného výsledku.

**Čas, souběh a životnost:** Vlastní arrow vyhodnocuje volání bez async/await. Nenabízí nový timeout, cancellation, mounted guard, generační snapshot nebo zámek. Gate vzniká při sestavení ovladače a není atomickou kontrolou celé následné operace.

**Skutečné volání:** Callback v build diagnostické stránky, UI popisek A1 Handshake, fyzický vlastní řádek 1779. Celý State/build není nově přijat; potřeba dalšího I/O či dialogu je výslovně oddělená do přijaté metody.

**Příklad DDEV4-01 — NOT_EXECUTED:** Při true running vzniká callback i bez zdejší doplňkové isConnected UI kontroly; samotný helper má oddělený přijatý kontrakt.

Doslovný vlastní řádek1777, včetně případného UI/ternárního kontextu:

```dart
                              ? () => _sendL2pA1Handshake()
```

<a id="symbol-ed890a62e4292fc4"></a>

## _DebugPageState.build.@callback:8 — 0x20 AES

```dart
void Function()
```

**Typová hranice:** uveden je target; delegovaná metoda deklaruje `Future<void>`. Její [přijatý kontrakt](mobilni-ochrany-r1-md.md#symbol-97975cc567357c26) je samostatný.

**Účel:** Vyvolá přímou AES metodu z vedlejšího L2P ovládacího panelu.

**Vstupy a zachycený stav:** Bez parametrů a bez explicitních argumentů helperu. Zachycuje receiver State; konfigurační nebo přihlašovací vstupy případně čte až delegovaná metoda.

**Výstup:** Jistý target je void Function(), volaný výraz má deklaraci `Future<void>`. Přesný inferovaný typ neanotované expression closure se netvrdí a UI target sám nezaručuje čekání na dokončení helperu.

**Průchod:** Jediný přímý výraz _sendL2pAesHandshake(). Closure není označená async a nepřidává await nebo další interpretaci výsledku. Při true _l2pBleRunning se použije callback, jinak onPressed=null. Uvnitř vlastního těla se tato vnější podmínka znovu netestuje.

**Vedlejší účinky:** Přímým účinkem je vyvolání již přijaté metody. Vlastní řádek nemá samostatný zápis do State, preferences, DAO či logu; konkrétní účinky helperu mají oddělený kontrakt a nejsou zde znovu ověřeny.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo kontrola výsledku. Popisek tlačítka není důkaz provedeného testu, připojení nebo úspěšného výsledku.

**Čas, souběh a životnost:** Vlastní arrow vyhodnocuje volání bez async/await. Nenabízí nový timeout, cancellation, mounted guard, generační snapshot nebo zámek. Gate vzniká při sestavení ovladače a není atomickou kontrolou celé následné operace.

**Skutečné volání:** Callback v build diagnostické stránky, UI popisek 0x20 AES, fyzický vlastní řádek 1789. Celý State/build není nově přijat; potřeba dalšího I/O či dialogu je výslovně oddělená do přijaté metody.

**Příklad DDEV4-02 — NOT_EXECUTED:** False running vypne button; true pouze dovolí zavolat metodu, nepotvrdí úspěšnou session.

Doslovný vlastní řádek1787, včetně případného UI/ternárního kontextu:

```dart
                              ? () => _sendL2pAesHandshake()
```

<a id="symbol-bb5b25c32e7bb7d1"></a>

## _DebugPageState.build.@onPressed:12 — Test 46B Offline

```dart
void Function()
```

**Typová hranice:** uveden je target; delegovaná metoda deklaruje `void`. Její [přijatý kontrakt](diagnostika-libre-ble-pripojeni.md#symbol-fb2dada2a139be6f) je samostatný.

**Účel:** Vyvolá deklarovaný void helper offline diagnostického pokusu.

**Vstupy a zachycený stav:** Bez parametrů a bez explicitních argumentů helperu. Zachycuje receiver State; konfigurační nebo přihlašovací vstupy případně čte až delegovaná metoda.

**Výstup:** Jistý UI target je void Function(). Volaná metoda má také deklarované void; toto rozhraní nenabízí Future k čekání. Návrat vlastní neanotované closure nebyl analyzérem měřen.

**Průchod:** Jediný přímý výraz _testL2pDecrypt(). Closure není označená async a nepřidává await nebo další interpretaci výsledku. Tento lokální onPressed nemá další podmíněný guard; ovladač patří pod celkovou _loaded větev. Uvnitř vlastního těla se tato vnější podmínka znovu netestuje.

**Vedlejší účinky:** Přímým účinkem je vyvolání již přijaté metody. Vlastní řádek nemá samostatný zápis do State, preferences, DAO či logu; konkrétní účinky helperu mají oddělený kontrakt a nejsou zde znovu ověřeny.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo kontrola výsledku. Popisek tlačítka není důkaz provedeného testu, připojení nebo úspěšného výsledku.

**Čas, souběh a životnost:** Vlastní arrow vyhodnocuje volání bez async/await. Nenabízí nový timeout, cancellation, mounted guard, generační snapshot nebo zámek. Gate vzniká při sestavení ovladače a není atomickou kontrolou celé následné operace.

**Skutečné volání:** Callback v build diagnostické stránky, UI popisek Test 46B Offline, fyzický vlastní řádek 1802. Celý State/build není nově přijat; potřeba dalšího I/O či dialogu je výslovně oddělená do přijaté metody.

**Příklad DDEV4-03 — NOT_EXECUTED:** Klepnutí by zavolalo synchronní helper bez argumentů; název Offline není doklad, že se test v této práci provedl nebo uspěl.

Doslovný vlastní řádek1800, včetně případného UI/ternárního kontextu:

```dart
                    onPressed: () => _testL2pDecrypt(),
```

<a id="symbol-964f5679aea24967"></a>

## _DebugPageState.build.@onPressed:14 — Delete doses for pen

```dart
void Function()
```

**Typová hranice:** uveden je target; delegovaná metoda deklaruje `Future<void>`. Její [přijatý kontrakt](debug-libre3-nfc-a-pero.md#symbol-39132a38a404f204) je samostatný.

**Účel:** Předá požadavek na odstranění dávek již přijatému helperu s kontextem obrazovky.

**Vstupy a zachycený stav:** Bez parametrů callbacku. Zachycuje BuildContext context a receiver State. Předává pouze context, nikoli kopii hodnoty _lastScannedPenId.

**Výstup:** Jistý target je void Function(), volaný výraz má deklaraci `Future<void>`. Přesný inferovaný typ neanotované expression closure se netvrdí a UI target sám nezaručuje čekání na dokončení helperu.

**Průchod:** Jediný přímý výraz _deletePenDoses(context). Closure není označená async a nepřidává await nebo další interpretaci výsledku. Tlačítko se zahrne do UI jen při _lastScannedPenId!=null. Uvnitř vlastního těla se tato vnější podmínka znovu netestuje.

**Vedlejší účinky:** Přímým účinkem je vyvolání již přijaté metody. Vlastní řádek nemá samostatný zápis do State, preferences, DAO či logu; konkrétní účinky helperu mají oddělený kontrakt a nejsou zde znovu ověřeny.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo kontrola výsledku. Popisek tlačítka není důkaz provedeného testu, připojení nebo úspěšného výsledku. Vlastní closure nepřidává kontrolu identifikátoru ani potvrzovací dialog; výběr dávek a bezpečnost mazání patří do helperu.

**Čas, souběh a životnost:** Vlastní arrow vyhodnocuje volání bez async/await. Nenabízí nový timeout, cancellation, mounted guard, generační snapshot nebo zámek. Gate vzniká při sestavení ovladače a není atomickou kontrolou celé následné operace.

**Skutečné volání:** Callback v build diagnostické stránky, UI popisek Delete doses for pen, fyzický vlastní řádek 1953. Celý State/build není nově přijat; potřeba dalšího I/O či dialogu je výslovně oddělená do přijaté metody.

**Příklad DDEV4-04 — NOT_EXECUTED:** Nenull penID zobrazí tlačítko. Closure předá BuildContext, nikoli kopii penID, a sama neprovede DAO ani vlastní potvrzovací dialog.

Doslovný vlastní řádek1951, včetně případného UI/ternárního kontextu:

```dart
                      onPressed: () => _deletePenDoses(context),
```
