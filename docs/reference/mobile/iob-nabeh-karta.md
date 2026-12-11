# Karta odhadu náběhu: úplná reference

[Reference](../README.md) · [Stavy karty](../../technika/iob-nastaveni-obrazovka.md) · [Analýza](../../technika/iob-nabeh.md)

Všech 5 symbolů. Čistá textová funkce vykonána na syntetických odhadech a jazycích, widget staticky; žádná změna parametrů nebo dávky.

## Modul `mobile/lib/presentation/pages/settings/iob_nabeh_karta.dart`

<a id="symbol-8afa7679dd623771"></a>
### `textyNabehu`

**ID:** `SYMBOL-8afa7679dd623771` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nabeh_karta.dart:17`

```dart
List<String> textyNabehu(
  IobNabehOdhad? odhad, {
  required String jazyk,
  bool chyba = false,
})
```

Převede odhad náběhu nanečisto na úplný seznam řádků informační karty.

**Vstupy, výsledek, účinky a meze:** Přijímá nullable odhad, jazyk a příznak chyby. Chyba má přednost před daty, chybějící odhad má jiný text než málo dat/neznámý výsledek. Hlavička a upozornění, že se výpočty nemění, jsou vždy. Interval ukáže jen s oběma mezemi; ruční původ pouze ve větvi s fit. Neznámý stav s fit projde obecnou větví. Datum pochází z parserem lokalizovaného času odpovědi. Nic neukládá.

**Souvislosti:** [Dostupnost a textové větve](../../technika/iob-nastaveni-obrazovka.md), [význam analýzy náběhu](../../technika/iob-nabeh.md).

<a id="symbol-12bba9080173c547"></a>
### `textyNabehu.t`

**ID:** `SYMBOL-12bba9080173c547` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nabeh_karta.dart:28`

```dart
String t(String cs, String skText, String enText)
```

Vybere jednu ze tří jazykových variant řádku karty.

**Vstupy, výsledek, účinky a meze:** Přesné en zvolí angličtinu, sk slovenštinu, všechny ostatní kódy češtinu. Jde o vnořený helper pro předané hotové texty; nezávisí na AppLocalizations.

**Souvislosti:** [Dostupnost a textové větve](../../technika/iob-nastaveni-obrazovka.md), [význam analýzy náběhu](../../technika/iob-nabeh.md).

<a id="symbol-752aabb79ca6179e"></a>
### `IobNabehKarta`

**ID:** `SYMBOL-752aabb79ca6179e` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nabeh_karta.dart:159`

```dart
class IobNabehKarta
```

Informační widget zobrazuje analytický odhad a jeho meze bez možnosti použít návrh.

**Vstupy, výsledek, účinky a meze:** Drží pouze odhad a příznak chyby. Nevolá síť, nemění nastavení a nemá akční tlačítko. Stav odhadu se vztahuje ke zdrojové odpovědi, ne k živým hodnotám posuvníků.

**Souvislosti:** [Dostupnost a textové větve](../../technika/iob-nastaveni-obrazovka.md), [význam analýzy náběhu](../../technika/iob-nabeh.md).

<a id="symbol-de34830e9fb89891"></a>
### `IobNabehKarta.new`

**ID:** `SYMBOL-de34830e9fb89891` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nabeh_karta.dart:161`

```dart
const IobNabehKarta({super.key, required this.odhad, this.chyba = false})
```

Vytvoří kartu i pro chybějící odhad.

**Vstupy, výsledek, účinky a meze:** Povinný argument odhad je nullable, chyba výchozí false, key volitelný. Null bez chyby znamená dosud nepočítaný podtyp; chyba tento význam přebíjí.

**Souvislosti:** [Dostupnost a textové větve](../../technika/iob-nastaveni-obrazovka.md), [význam analýzy náběhu](../../technika/iob-nabeh.md).

<a id="symbol-d8faebbfcd4468db"></a>
### `IobNabehKarta.build`

**ID:** `SYMBOL-d8faebbfcd4468db` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nabeh_karta.dart:168`

```dart
Widget build(BuildContext context)
```

Sestaví modře tónovanou kartu z řádků čisté textové funkce.

**Vstupy, výsledek, účinky a meze:** Jazyk získá přes maybeLocaleOf s fallbackem cs. Hlavička má větší tučné písmo, patička méně výraznou barvu. Nevyžaduje delegát AppLocalizations. Kontrast a reálný render nebyly v izolovaném textovém ověření měřeny.

**Souvislosti:** [Dostupnost a textové větve](../../technika/iob-nastaveni-obrazovka.md), [význam analýzy náběhu](../../technika/iob-nabeh.md).

