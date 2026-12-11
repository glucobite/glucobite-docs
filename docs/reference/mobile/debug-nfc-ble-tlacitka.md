# Diagnostická tlačítka NFC a BLE: přesné předání volání

Tato reference doplňuje šestnáct malých callbacků tlačítek. Každý pouze předá volání již popsané metodě; nepřebírá znovu její algoritmus. [Technický průchod](../../technika/debug-nfc-ble-tlacitka.md) porovnává ovládací větve a jejich místní podmínky. Všechny zdrojové výřezy byly doslovně čteny dne 5. listopadu 2026; žádné tlačítko nebo zařízení se nespustilo.

Zdroj je `mobile/lib/presentation/pages/debug/debug_page.dart`. Vlastní jednotky jsou jednotlivé řádky v rozsazích 1455–1758. Zobrazený řádek může zahrnovat `onPressed:` nebo část ternárního operátoru; není to samostatná funkční definice k přímému spuštění. Celý `State` ani `build` tím nedostávají nový přezkum.

## Stavové podmínky v okolí tlačítek

| Pole | Typ a počátek | Význam pro tento okruh |
|---|---|---|
| `_loaded` | `bool`; `false` | Nadřazená větev volí seznam ovladačů nebo indikátor načítání; nejde o nový přezkum počtů ani DAO. |
| `_isBleRunning` | `bool`; `false` | Řídí zobrazení připojení a odpojení Libre3; samotný příznak nepotvrzuje funkční spojení. |
| `_l2pBleRunning` | `bool`; `false` | Řídí místní brány připojení a inicializace relace Libre2Plus v průvodci i samostatném ovládání. |
| `_l2pGuideScanning` | `bool`; `false` | Při skenu označeném za probíhající vypíná tlačítko NFC v průvodci. |
| `_l2pGuideMac` | `String?`; `null (implicit)` | Podmínka nenull umožňuje připojení v průvodci; konkrétní uložená hodnota nebyla čtena. |
| `_l2pBleDriver` | `Libre2PlusBleDriver?`; `null (implicit)` | Volitelná vlastnost isConnected slouží pouze jako místní brána tlačítek inicializace relace v průvodci. |

Všechna uvedená tlačítka leží v seznamu pod větví `_loaded`. To je pouze zdejší hranice vykreslení; vlastní načítání počtů/DAO zůstává samostatným dříve přijatým kontraktem. Přítomnost tlačítka ani true příznak nejsou důkazem skutečně fungujícího senzoru, pera nebo bezpečné relace.

Podkladové metody jsou popsány v [NFC a peru](debug-libre3-nfc-a-pero.md), [BLE připojování](diagnostika-libre-ble-pripojeni.md) a [mobilních ochranách](mobilni-ochrany-r1-md.md). Všech čtrnáct použitých metod má stejný accepted whole-source otisk jako nynější soubor. Jejich těla, staré QA, nativní kroky ani kryptografie se zde znovu neposuzovaly.

<a id="symbol-9518d9d50139a12a"></a>

## _DebugPageState.build.@onPressed:1 — Auto

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Vyvolá bezparametrový vstup automatického UI skenu Libre3.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: nfcCommand je vynechán; nullable deklarace helperu má implicitní null.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _scanLibre3Eu(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _scanLibre3Eu(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: kromě nadřazené větve _loaded nemá onPressed další místní podmínku. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek Auto. Gate evidence jen nepodmíněný lokální onPressed. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-01 — NOT_EXECUTED:** Vytvoří volání se stejným bezparametrovým rozhraním; netvrdí úspěšný scan ani přihlášení zařízení.

Doslovný vlastní řádek 1457:

```dart
                        onPressed: () => _scanLibre3Eu(),
```

<a id="symbol-4acdb828ddeadc45"></a>

## _DebugPageState.build.@onPressed:2 — 0xA0

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Vyvolá Libre3 sken s explicitním parametrem příkazu 0xA0.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: přesně nfcCommand:0xA0.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _scanLibre3Eu(nfcCommand: 0xA0), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _scanLibre3Eu(nfcCommand:0xA0). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: kromě nadřazené větve _loaded nemá onPressed další místní podmínku. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek 0xA0. Gate evidence jen nepodmíněný lokální onPressed. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-02 — NOT_EXECUTED:** Předá právě explicitní0xA0; jiné výsledky automatického postupu nejsou příslibem této closure.

Doslovný vlastní řádek 1462:

```dart
                        onPressed: () => _scanLibre3Eu(nfcCommand: 0xA0),
```

<a id="symbol-6b5f3404cf8d869e"></a>

## _DebugPageState.build.@onPressed:3 — 0xA8

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Vyvolá Libre3 sken s explicitním parametrem příkazu 0xA8.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: přesně nfcCommand:0xA8.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _scanLibre3Eu(nfcCommand: 0xA8), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _scanLibre3Eu(nfcCommand:0xA8). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: kromě nadřazené větve _loaded nemá onPressed další místní podmínku. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek 0xA8. Gate evidence jen nepodmíněný lokální onPressed. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-03 — NOT_EXECUTED:** Předá právě explicitní0xA8, bez jiné vlastní validace či fallbacku.

Doslovný vlastní řádek 1467:

```dart
                        onPressed: () => _scanLibre3Eu(nfcCommand: 0xA8),
```

<a id="symbol-b2fdc9422783ea3c"></a>

## _DebugPageState.build.@onPressed:4 — Kotlin

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Předá klepnutí nativnímu ladicímu helperu přes již přijatou stránkovou metodu.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _scanLibre3Kotlin(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _scanLibre3Kotlin(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: kromě nadřazené větve _loaded nemá onPressed další místní podmínku. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek Kotlin. Gate evidence jen nepodmíněný lokální onPressed. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-04 — NOT_EXECUTED:** Pouze zavolá helper; popisek Kotlin sám nedokládá úspěšnou nativní aktivaci.

Doslovný vlastní řádek 1472:

```dart
                        onPressed: () => _scanLibre3Kotlin(),
```

<a id="symbol-7920a0ffcd5a42b0"></a>

## _DebugPageState.build.@onPressed:5 — Diag

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Předá klepnutí do NFC diagnostické metody bez vlastní interpretace odpovědi.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _runNfcDiagnostic(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _runNfcDiagnostic(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: kromě nadřazené větve _loaded nemá onPressed další místní podmínku. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek Diag. Gate evidence jen nepodmíněný lokální onPressed. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-05 — NOT_EXECUTED:** Vyvolá diagnostický helper bez vlastního parsování nebo interpretace odpovědi.

Doslovný vlastní řádek 1483:

```dart
                        onPressed: () => _runNfcDiagnostic(),
```

<a id="symbol-2a632c5dd97e7f7b"></a>

## _DebugPageState.build.@onPressed:6 — 0x22

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Vyvolá pojmenovaný Gen2 attribute helper bez přímého předání packet bajtu.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _gen2ReadAttribute(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _gen2ReadAttribute(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: kromě nadřazené větve _loaded nemá onPressed další místní podmínku. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek 0x22. Gate evidence jen nepodmíněný lokální onPressed. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-06 — NOT_EXECUTED:** Do helperu nepředává číslo z labelu jako argument; vlastní odpověď senzoru zde nečte.

Doslovný vlastní řádek 1491:

```dart
                        onPressed: () => _gen2ReadAttribute(),
```

<a id="symbol-8d831cd63b3f6f60"></a>

## _DebugPageState.build.@onPressed:7 — 0x20

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Vyvolá pojmenovaný Gen2 challenge helper bez vytváření challenge v closure.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _gen2ReadChallenge(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _gen2ReadChallenge(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: kromě nadřazené větve _loaded nemá onPressed další místní podmínku. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek 0x20. Gate evidence jen nepodmíněný lokální onPressed. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-07 — NOT_EXECUTED:** Nevytváří vlastní challenge ani klíč; pouze vyvolá již přijatý helper.

Doslovný vlastní řádek 1499:

```dart
                        onPressed: () => _gen2ReadChallenge(),
```

<a id="symbol-83e81b67da2c8b56"></a>

## _DebugPageState.build.@onPressed:8 — NovoPen

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Předá klepnutí již přijaté stránkové metodě čtení pera.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _scanNovoPen(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _scanNovoPen(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: kromě nadřazené větve _loaded nemá onPressed další místní podmínku. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek NovoPen. Gate evidence jen nepodmíněný lokální onPressed. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-08 — NOT_EXECUTED:** Nečte dávky v closure, pouze deleguje na již přijatou metodu.

Doslovný vlastní řádek 1507:

```dart
                        onPressed: () => _scanNovoPen(),
```

<a id="symbol-9557bd1cdcb165f7"></a>

## _DebugPageState.build.@callback:1 — L3 Connect

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Zpřístupní zavolání L3 multi-receiver připojovací metody v povolené UI větvi.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _startBleMultiReceiver(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _startBleMultiReceiver(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: při _isBleRunning == true je onPressed nastavené na null; funkce je k dispozici pouze ve větvi false. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek L3 Connect. Gate evidence [1543, 1545]. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-09 — NOT_EXECUTED:** Při true flagu nevzniká dostupný onPressed; false zpřístupní pouze vyvolání helperu, nikoli záruku spojení.

Doslovný vlastní řádek 1547:

```dart
                              : () => _startBleMultiReceiver(),
```

<a id="symbol-5b12934a2be971a5"></a>

## _DebugPageState.build.@onPressed:9 — L3 Disconnect

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Zavolá L3 odpojovací metodu z podmíněně vykresleného tlačítka.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _disconnectBle(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _disconnectBle(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: tlačítko je zahrnuto jen ve větvi if(_isBleRunning). Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek L3 Disconnect. Gate evidence [1560, 1563]. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-10 — NOT_EXECUTED:** Při false flagu se tento button nevykreslí; closure sama další podmínku neobsahuje.

Doslovný vlastní řádek 1565:

```dart
                          onPressed: () => _disconnectBle(),
```

<a id="symbol-41caf430e35b4eb7"></a>

## _DebugPageState.build.@callback:2 — Guided NFC

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Vyvolá NFC krok průvodce L2P, pokud UI nepovažuje sken za probíhající.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _l2pGuideNfcScan(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _l2pGuideNfcScan(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: při _l2pGuideScanning == true je onPressed nastavené na null. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek Guided NFC. Gate evidence [1645, 1646]. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-11 — NOT_EXECUTED:** True scanning flag vypne button; false neprokazuje systémovou dostupnost NFC.

Doslovný vlastní řádek 1648:

```dart
                        onPressed: _l2pGuideScanning ? null : () => _l2pGuideNfcScan(),
```

<a id="symbol-c3865bc529dd96f8"></a>

## _DebugPageState.build.@callback:3 — Guided Connect Direct

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Předá guided připojení při splnění místní MAC/running brány.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _l2pGuideConnect(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _l2pGuideConnect(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: _l2pGuideMac != null && !_l2pBleRunning. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek Guided Connect Direct. Gate evidence [1689, 1692]. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-12 — NOT_EXECUTED:** Null MAC nebo true running vypne button. Nenull podmínka sama neověřuje délku ani správnou adresu.

Doslovný vlastní řádek 1693:

```dart
                            ? () => _l2pGuideConnect()
```

<a id="symbol-41061be338ebbd03"></a>

## _DebugPageState.build.@callback:4 — Guided A1 Handshake

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Vyvolá již přijatou A1 metodu z přísnější guided UI větve.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _sendL2pA1Handshake(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _sendL2pA1Handshake(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: _l2pBleRunning && _l2pBleDriver?.isConnected == true. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek Guided A1 Handshake. Gate evidence [1703, 1706]. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-13 — NOT_EXECUTED:** Null driver nebo false connected znemožní tuto UI větev; skutečnou kryptografickou odpověď closure nevyhodnocuje.

Doslovný vlastní řádek 1707:

```dart
                                  ? () => _sendL2pA1Handshake()
```

<a id="symbol-214bcc7a24e56cad"></a>

## _DebugPageState.build.@callback:5 — Guided 0x20 AES

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Vyvolá již přijatou AES metodu z přísnější guided UI větve.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _sendL2pAesHandshake(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _sendL2pAesHandshake(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: _l2pBleRunning && _l2pBleDriver?.isConnected == true. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek Guided 0x20 AES. Gate evidence [1713, 1716]. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-14 — NOT_EXECUTED:** Stejná UI brána jako A1; značka AES není tvrzení úspěšného ověření či dešifrování.

Doslovný vlastní řádek 1717:

```dart
                                  ? () => _sendL2pAesHandshake()
```

<a id="symbol-5e015bffb71ce455"></a>

## _DebugPageState.build.@callback:6 — L2 Connect Direct

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Zavolá samostatnou direct připojovací metodu mimo guided MAC bránu.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _connectL2pDirect(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _connectL2pDirect(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: při _l2pBleRunning == true je onPressed nastavené na null. Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek L2 Connect Direct. Gate evidence [1735, 1738]. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-15 — NOT_EXECUTED:** False running zpřístupní button i bez zdejší explicitní MAC-null brány; validace patří delegované metodě.

Doslovný vlastní řádek 1740:

```dart
                              : () => _connectL2pDirect(),
```

<a id="symbol-8b148bec00ae7029"></a>

## _DebugPageState.build.@onPressed:11 — L2 Disconnect

```dart
void Function()
```

**Cílové API tlačítka:** `VoidCallback? = void Function()? on button`. Uvedená signatura rozvíjí jistý cílový callback. Volaná metoda deklaruje `Future<void>`; neanotovaná arrow closure nebyla analyzérem měřena a nepřidává vlastní `async` tělo.

**Účel:** Předá odpojení L2P již přijaté stránkové metodě.

**Vstupy a zachycený stav:** Closure nemá parametry. Zachycuje receiver State, ne neměnný snapshot účtu nebo zařízení. Předané argumenty: žádné; obsah controllerů nebo stav relace řeší samotná delegovaná metoda.

**Výstup:** Vlastní zdroj pouze vyhodnocuje volání _disconnectL2pBle(), jehož metoda má deklarované `Future<void>`. Uvedená signatura je jistý UI void target, ne analyzérem zjištěný typ neanotované closure. Target sám nezaručuje čekání na výsledek.

**Průchod:** Při vyvolání bez vlastních mezikroků zavolá _disconnectL2pBle(). Není označená async a nepřidává await. Vnější UI podmínka při sestavení: tlačítko je zahrnuto jen ve větvi if(_l2pBleRunning). Vlastní closure tuto podmínku neopakuje.

**Vedlejší účinky:** V tomto těle není přímé přiřazení stavu, persistence, logování ani nativní/rádiové API; účinek vzniká vyvoláním již přijatého helperu. Jeho algoritmus není tímto znovu schválen.

**Chyby a meze:** Žádný vlastní try/catch, překlad chyby nebo validace návratové hodnoty. Případnou práci s chybami provádí helper podle svého odděleného kontraktu. Název tlačítka neprokazuje úspěšný sken, relaci ani kryptografické ověření.

**Čas, souběh a životnost:** Arrow tělo není označené async a samo pouze vyhodnocuje delegované volání. Asynchronní proces patří metodě deklarované `Future<void>`; přesný inferovaný funkční typ closure se nezjišťoval. Není zde vlastní timeout, cancellation, mounted guard, zámek nebo generační kontrola.

**Skutečné volání:** Callback v build pod ancestor _loaded větví, UI popisek L2 Disconnect. Gate evidence [1755, 1758]. Celý build ani State se znovu nepřejímají.

**Příklad DBGDISP16-16 — NOT_EXECUTED:** True running ukáže odpojovací button; Future delegované metody není čekáním frameworku na dokončení.

Doslovný vlastní řádek 1760:

```dart
                          onPressed: () => _disconnectL2pBle(),
```
