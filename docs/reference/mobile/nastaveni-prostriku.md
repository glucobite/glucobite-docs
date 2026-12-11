# Nastavení automatického prostřiku: datové typy

[Reference](../README.md) · [Úložiště](../../technika/mistni-nastaveni.md) · [Pera](../../uzivatel/inzulin-a-pera.md)

Všech 13 symbolů neměnné konfigurace a značek. Nastavení popisuje vstupy pravidla; vlastní klasifikace dávky je navazující služba.

## Modul `mobile/lib/core/services/pen_auto_prime_settings.dart`

<a id="symbol-2f83c1cabb1cb246"></a>
### `PenAutoPrimeSettings`

**ID:** `SYMBOL-2f83c1cabb1cb246` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:30`

```dart
class PenAutoPrimeSettings
```

Neměnná konfigurace automatického prostřiku jednoho pera.

**Vstupy, výsledek, účinky a meze:** enabled, maxPrimeU v U, windowMinutes v minutách. Výchozí false/2 U/5 min. UserSettingsService ji ukládá lokálně; samotné pravidlo nad dávkami běží jinde. Konstrukce nenormalizuje.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-fd34e7066232ba9b"></a>
### `PenAutoPrimeSettings.new`

**ID:** `SYMBOL-fd34e7066232ba9b` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:32`

```dart
const PenAutoPrimeSettings({
    this.enabled = false,
    this.maxPrimeU = defaultMaxPrimeU,
    this.windowMinutes = defaultWindowMinutes,
  })
```

Sestaví konfiguraci s výchozím vypnutím.

**Vstupy, výsledek, účinky a meze:** Nepředané hodnoty false/2 U/5 min; přijme i hodnoty mimo meze. Normalizaci dělá normalized/fromJson.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-29ddb02e1725b4a4"></a>
### `PenAutoPrimeSettings.window`

**ID:** `SYMBOL-29ddb02e1725b4a4` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:63`

```dart
Duration get window
```

Vyjádří uložené okno jako Duration.

**Vstupy, výsledek, účinky a meze:** Duration(minutes:windowMinutes), bez ořezu a bez aktuálního času.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-f2706ab07ed3ec32"></a>
### `PenAutoPrimeSettings.normalized`

**ID:** `SYMBOL-f2706ab07ed3ec32` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:65`

```dart
PenAutoPrimeSettings normalized()
```

Vrátí kopii v povolených produktových mezích.

**Vstupy, výsledek, účinky a meze:** Zachová enabled, strop U normalizuje po 0,5 do 0,5–4 U a minuty do 1–10. Původní hodnotu nezmění.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-9fed6967e15ac2ba"></a>
### `PenAutoPrimeSettings.clampMaxPrimeU`

**ID:** `SYMBOL-9fed6967e15ac2ba` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:72`

```dart
static double clampMaxPrimeU(double u)
```

Normalizuje strop automatického prostřiku.

**Vstupy, výsledek, účinky a meze:** NaN/nekonečno →2 U; jinak round(u/0,5)*0,5 s omezením 0,5–4 U, tedy 0,75→1 U. Jde o produktové pravidlo, ne doporučení dávky.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-8fa17ece9846fc9d"></a>
### `PenAutoPrimeSettings.clampWindowMinutes`

**ID:** `SYMBOL-8fa17ece9846fc9d` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:81`

```dart
static int clampWindowMinutes(int m)
```

Omezí okno pravidla na 1–10 minut.

**Vstupy, výsledek, účinky a meze:** Celé číslo pod 1→1, nad 10→10, uvnitř zachová.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-89b02036d1da5a78"></a>
### `PenAutoPrimeSettings.copyWith`

**ID:** `SYMBOL-89b02036d1da5a78` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:87`

```dart
PenAutoPrimeSettings copyWith({
    bool? enabled,
    double? maxPrimeU,
    int? windowMinutes,
  })
```

Vytvoří kopii se změněnými poli.

**Vstupy, výsledek, účinky a meze:** null parametr ponechá původní hodnotu; nenormalizuje, proto lze vytvořit nadlimitní konfiguraci.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-4d680bd7d9290b23"></a>
### `PenAutoPrimeSettings.toJson`

**ID:** `SYMBOL-4d680bd7d9290b23` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:98`

```dart
Map<String, dynamic> toJson()
```

Převede aktuální konfiguraci na mapu.

**Vstupy, výsledek, účinky a meze:** enabled/maxPrimeU/windowMinutes beze změny; nenormalizuje, následný jsonEncode může nečíselné nebo nekonečné U odmítnout.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-761b413e3e8a76f2"></a>
### `PenAutoPrimeSettings.fromJson`

**ID:** `SYMBOL-761b413e3e8a76f2` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:104`

```dart
factory PenAutoPrimeSettings.fromJson(Map<String, dynamic> json)
```

Přečte a normalizuje pravidlo z JSON mapy.

**Vstupy, výsledek, účinky a meze:** enabled musí být bool true; U/minuty num, jinak defaulty. Numerické texty ignoruje. m.toInt před normalizací může pro nekonečno/NaN vyhodit.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-351c30ab172c86fd"></a>
### `PenAutoPrimeSettings.==`

**ID:** `SYMBOL-351c30ab172c86fd` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:116`

```dart
bool operator ==(Object other)
```

Porovná všechny tři konfigurační hodnoty.

**Vstupy, výsledek, účinky a meze:** Identita nebo shodný typ a enabled/maxPrimeU/windowMinutes; bez normalizace a bez speciálního zacházení s NaN.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-12832924d7bf14bc"></a>
### `PenAutoPrimeSettings.hashCode`

**ID:** `SYMBOL-12832924d7bf14bc` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:124`

```dart
int get hashCode
```

Vytvoří hash celé konfigurace.

**Vstupy, výsledek, účinky a meze:** Object.hash tří polí pro kolekce; není stabilní úložné ID ani kryptografický otisk.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-aef860ef6f96c66e"></a>
### `PenAutoPrimeSettings.toString`

**ID:** `SYMBOL-aef860ef6f96c66e` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:127`

```dart
String toString()
```

Vytvoří diagnostický text pravidla.

**Vstupy, výsledek, účinky a meze:** Obsahuje enabled/maxPrimeU/windowMinutes, bez serialu pera a bez ukládání.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

<a id="symbol-8f58f7282c7166e1"></a>
### `PenAutoPrimeMark`

**ID:** `SYMBOL-8f58f7282c7166e1` · **Umístění:** `mobile/lib/core/services/pen_auto_prime_settings.dart:132`

```dart
class PenAutoPrimeMark
```

Pojmenovává místní značky dávek a omezuje jejich historii.

**Vstupy, výsledek, účinky a meze:** auto, reverted a maxEntries=500. Limit používá UserSettingsService při zápisu; proto staré reverted nemusí zůstat uchováno navždy.

**Souvislosti:** [Pravidla a persistence pera](../../technika/mistni-nastaveni.md), [NFC cesta](../../technika/nfc-pera.md).

