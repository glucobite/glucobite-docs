# Reference potvrzení odmítnutých glykémií

[Reference](../README.md) · [Místní glykémie a odmítnutí](../../technika/glykemie-uloziste-a-odmitnuti.md) · [Uživatelský postup](../../uzivatel/synchronizace.md)

Úplný významový přezkum souboru ze snímku 20. října 2026. Společná sada 27 kontrol vykonává pouze potvrzovací helper a vybrané DAO/UI metody s RAM závislostmi. Skutečný Drift, Flutter, plugin a telefon se nepoužily; ostatní definice jsou ověřené čtením.

## Modul `mobile/lib/core/services/odmitnute_glykemie_potvrzeni.dart`

<a id="symbol-340f88b4d1017f22"></a>
### `OdmitnuteGlykemiePotvrzeni`

**ID:** `SYMBOL-340f88b4d1017f22` · **Umístění:** `mobile/lib/core/services/odmitnute_glykemie_potvrzeni.dart:18`

```dart
class OdmitnuteGlykemiePotvrzeni
```

Spravuje lokální potvrzení přečtení odmítnutých glykémií.

**Vstupy, výsledek, účinky a meze:** Statická třída vlastní pravidla seznamu klíčů v SharedPreferences, nikoli samotná měření. Ikona načte potvrzené identity, spočítá zbývající a může potvrdit současný seznam. Nový klíč není automaticky potvrzený. Přepnutí účtu klíč uklízí přes AccountSwitchCleanup; žádná síťová ani Drift migrace se zde neprovádí.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-19f024f8be8cd6c4"></a>
### `OdmitnuteGlykemiePotvrzeni.nacti`

**ID:** `SYMBOL-19f024f8be8cd6c4` · **Umístění:** `mobile/lib/core/services/odmitnute_glykemie_potvrzeni.dart:19`

```dart
static Set<String> nacti(SharedPreferences prefs)
```

Přečte potvrzené identity nebo vrátí prázdnou množinu.

**Vstupy, výsledek, účinky a meze:** Z klíče PrefKeys.odmitnuteGlykemiePotvrzeno načte StringList, null nahradí prázdným seznamem a toSet odstraní duplicity. Jakákoli zachycená výjimka vrací novou prázdnou množinu bez logu. Nevaliduje formát UUID@čas. Přístup ke SharedPreferences instanci zajišťuje volající.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-02431a4bf5c8504e"></a>
### `OdmitnuteGlykemiePotvrzeni.potvrd`

**ID:** `SYMBOL-02431a4bf5c8504e` · **Umístění:** `mobile/lib/core/services/odmitnute_glykemie_potvrzeni.dart:30`

```dart
static Future<Set<String>> potvrd(
    SharedPreferences prefs,
    Iterable<String> aktualni,
  )
```

Uloží právě předanou množinu odmítnutí jako potvrzenou.

**Vstupy, výsledek, účinky a meze:** Iterable aktualni převede na Set, seřazenou kopii uloží jako StringList a vrátí množinu. Nahrazuje celý předchozí seznam, neslučuje staré klíče; prázdný vstup uloží prázdno. Výjimka zápisu se šíří, ale vrácený bool z setStringList nevyhodnocuje: i false vrátí novou množinu. RAM zkouška tento rozdíl potvrdila; úspěch metody není sám důkaz trvalého uložení na zařízení.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-444dc7adeb129710"></a>
### `OdmitnuteGlykemiePotvrzeni.nepotvrzenych`

**ID:** `SYMBOL-444dc7adeb129710` · **Umístění:** `mobile/lib/core/services/odmitnute_glykemie_potvrzeni.dart:44`

```dart
static int nepotvrzenych(Iterable<String> odmitnute, Set<String> potvrzene)
```

Spočítá aktuální odmítnuté položky, jejichž klíč nebyl potvrzen.

**Vstupy, výsledek, účinky a meze:** Projde Iterable odmitnute a započítá každý výskyt mimo potvrzene. Odmítnutý vstup sama nededuplikuje, takže duplicitní neznámý klíč by zvýšil počet vícekrát. Nečte ani nezapisuje úložiště. Prázdný seznam dává nulu.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

<a id="symbol-e3b9009eaa5d815a"></a>
### `OdmitnuteGlykemiePotvrzeni.nepotvrzenych.@where:1`

**ID:** `SYMBOL-e3b9009eaa5d815a` · **Umístění:** `mobile/lib/core/services/odmitnute_glykemie_potvrzeni.dart:46`

```dart
(k)
```

Rozhodne o zahrnutí jednoho klíče do upozornění.

**Vstupy, výsledek, účinky a meze:** Vrací negaci potvrzene.contains(k). Neznámý klíč zůstane viditelný; mění pouze filtr počtu, nikoli stav měření.

**Souvislosti:** [Účel, životní cyklus a hranice ověření](../../technika/glykemie-uloziste-a-odmitnuti.md), [přenos a opakování](../../technika/fronta-a-opakovani.md), [řešení upozornění](../../uzivatel/synchronizace.md).

