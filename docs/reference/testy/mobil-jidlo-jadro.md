# Reference mobilních testů jádra jídla

[Reference](../README.md) · [Význam testů](../../vyvoj/testy-jidla-a-prihlaseni.md)

82 vlastních definic a callbacků pěti testových modulů:vyhledání, sacharidy, požadavek/výstup AI, vysvětlení předávaných dat a zápis do místní fronty. Jde o statický významový přezkum, nikoli nový běh sady.

## Modul `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart`

<a id="symbol-265ef732053f2068"></a>
### `_j`

**ID:** `SYMBOL-265ef732053f2068` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:19`

```dart
MealEntity _j(int id, String nazev, {bool oblibene = false})
```

Vytvoří malou syntetickou katalogovou položku.

**Vstupy, výsledek, účinky a meze:** id/nazev a oblibene=False předá MealEntity, vždy 1 porce a50g sacharidů. Nepřistupuje do úložiště; stejné nutriční hodnoty slouží jen hledání názvů.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-8cec1d30371d16e0"></a>
### `main`

**ID:** `SYMBOL-8cec1d30371d16e0` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:28`

```dart
void main()
```

Zaregistruje tři skupiny testů hledání.

**Vstupy, výsledek, účinky a meze:** Skládá normalizaci/QuickAdd, podobnost a seznam názvů pro AI. Registrace sama neprovede asserty callbacků.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-81f3f9909b246879"></a>
### `main.@group:1`

**ID:** `SYMBOL-81f3f9909b246879` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:29`

```dart
()
```

Seskupí normalizaci a napojení QuickAdd.

**Vstupy, výsledek, účinky a meze:** Registruje čtyři testy, bez změny globálního stavu a skutečného widgetu.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-d3632b047fbb8ff9"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-d3632b047fbb8ff9` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:30`

```dart
()
```

Ověří tři normalizované české názvy.

**Vstupy, výsledek, účinky a meze:** Původní normalizovatNazev dostane diakritiku, velká písmena a interpunkci; očekává svickova na smetane, rizek kureci a musli odhad. Nejde o úplnou Unicode sadu.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-f408b47e27fb211b"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-f408b47e27fb211b` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:36`

```dart
()
```

Ověří slova v libovolném pořadí a prázdný dotaz.

**Vstupy, výsledek, účinky a meze:** Shoda pro svickova a smetane svick, neshoda gulas, bílé znaky odpovídají všemu. Tyto příklady neprokazují výživovou shodu.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-2941296823fac78a"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-2941296823fac78a` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:43`

```dart
()
```

Ověří hledání bez diakritiky přes QuickAddState.

**Vstupy, výsledek, účinky a meze:** Dvě položky a dotaz svickova; filteredMeals musí vrátit pouze ID1. Nevytváří obrazovku ani nezkouší vstup uživatele.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-2c488fea088f0a59"></a>
### `main.@group:1.@test:3.@map:1`

**ID:** `SYMBOL-2c488fea088f0a59` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:48`

```dart
(m)
```

Převede nalezenou položku na ID pro porovnání.

**Vstupy, výsledek, účinky a meze:** m.id beze změny, pořadí zachová podle iterable; žádné filtrování navíc.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-b06b7c38e6f21171"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-b06b7c38e6f21171` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:51`

```dart
()
```

Porovná nové hledání se starým contains na čtyřech dotazech.

**Vstupy, výsledek, účinky a meze:** Tři syntetické názvy; pro rohl,Rohlík,zrn a ík cel musí nová množina ID obsahovat všechna dřívější. Netvrdí globální ekvivalenci pro všechny vstupy.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-0d66d5f9acba0bee"></a>
### `main.@group:1.@test:4.@where:1`

**ID:** `SYMBOL-0d66d5f9acba0bee` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:56`

```dart
(m)
```

Napodobí původní lower-case contains.

**Vstupy, výsledek, účinky a meze:** Porovná m.name.toLowerCase s q.toLowerCase. Diakritiku zde neodstraňuje; je to referenční stará větev.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-d760a52425cf9e4f"></a>
### `main.@group:1.@test:4.@map:1`

**ID:** `SYMBOL-d760a52425cf9e4f` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:57`

```dart
(m)
```

Vybere ID ze starého výsledku.

**Vstupy, výsledek, účinky a meze:** Vrací m.id před převodem na množinu; duplicity ID pak množina odstraní.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-847c38320eea4f93"></a>
### `main.@group:1.@test:4.@map:2`

**ID:** `SYMBOL-847c38320eea4f93` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:61`

```dart
(m)
```

Vybere ID z nového výsledku.

**Vstupy, výsledek, účinky a meze:** Vrací m.id pro toSet a containsAll. Porovnání tím ignoruje pořadí i duplicity.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-1c5f5b9683afa9fa"></a>
### `main.@group:2`

**ID:** `SYMBOL-1c5f5b9683afa9fa` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:68`

```dart
()
```

Připraví pět názvů pro příklady podobnosti.

**Vstupy, výsledek, účinky a meze:** V lokálním katalogu svíčková,brambory,řízek,rohlík,rizoto registruje pět testů; žádné preference nebo historii nepřidává.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-97889e3108d2c699"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-97889e3108d2c699` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:77`

```dart
()
```

Ověří delší dotaz se svíčkovou.

**Vstupy, výsledek, účinky a meze:** PodobnaJidla pro svíčková s knedlíkem musí dát jenID1. Test se vztahuje ke konkrétním pěti položkám.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-65b5e8c323dd94d2"></a>
### `main.@group:2.@test:1.@map:1`

**ID:** `SYMBOL-65b5e8c323dd94d2` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:79`

```dart
(x)
```

Vybere ID kandidáta podobnosti svíčkové.

**Vstupy, výsledek, účinky a meze:** x.jidlo.id převádí obal se skóre na samotnou identitu; skóre test neporovnává.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-ce6eafff1c056880"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-ce6eafff1c056880` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:82`

```dart
()
```

Ověří příklad české koncovky.

**Vstupy, výsledek, účinky a meze:** Dotaz svíčkovou musí najítID1. Nejde o obecný morfologický slovník.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-2a8499e00ef1e5f3"></a>
### `main.@group:2.@test:2.@map:1`

**ID:** `SYMBOL-2a8499e00ef1e5f3` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:84`

```dart
(x)
```

Vybere ID kandidáta pro skloňovaný dotaz.

**Vstupy, výsledek, účinky a meze:** Vrací x.jidlo.id, bez úpravy výsledků nebo skóre.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-c9b867628d1656b6"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-c9b867628d1656b6` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:87`

```dart
()
```

Ověří, že samotná příloha nepřeváží celé jídlo.

**Vstupy, výsledek, účinky a meze:** Kuřecí řízek s bramborem musí dát pouzeID3, nikoli samostatné brambory. Ověřuje konkrétní práh podobnosti, ne složení talíře.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-d66895657c47e9cf"></a>
### `main.@group:2.@test:3.@map:1`

**ID:** `SYMBOL-d66895657c47e9cf` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:90`

```dart
(x)
```

Převede výsledky přílohového příkladu na ID.

**Vstupy, výsledek, účinky a meze:** Vrací x.jidlo.id; nutriční hodnoty nečte.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-3c1a6646ca6af8f0"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-3c1a6646ca6af8f0` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:93`

```dart
()
```

Ověří kratší dotaz rohlík.

**Vstupy, výsledek, účinky a meze:** OčekáváID4 rohlík celozrnný. Pořadí případných dalších podobných položek tento katalog nezkouší.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-f6e6e228a5c5d372"></a>
### `main.@group:2.@test:4.@map:1`

**ID:** `SYMBOL-f6e6e228a5c5d372` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:95`

```dart
(x)
```

Vybere ID výsledku rohlíku.

**Vstupy, výsledek, účinky a meze:** Pro porovnání iterable vrací x.jidlo.id.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-8b6d1264abffceab"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-8b6d1264abffceab` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:98`

```dart
()
```

Ověří odstranění množství a jednu nežádoucí podobnost.

**Vstupy, výsledek, účinky a meze:** Dotaz 2 x100 g rizek nesmí obsahovatID5 rizoto; samotné 100 g musí být prázdné. První assert nevyžaduje přesný správný seznam všech výsledků.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-e04af44b169a005e"></a>
### `main.@group:2.@test:5.@map:1`

**ID:** `SYMBOL-e04af44b169a005e` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:99`

```dart
(x)
```

Vybere ID pro kontrolu absence rizota.

**Vstupy, výsledek, účinky a meze:** Vrací x.jidlo.id; následný matcher ověřuje pouze nepřítomnost 5.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-4c450f18bf6e1aaa"></a>
### `main.@group:3`

**ID:** `SYMBOL-4c450f18bf6e1aaa` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:106`

```dart
()
```

Seskupí omezení názvů předávaných AI a validaci vrácené shody.

**Vstupy, výsledek, účinky a meze:** Tři testy pokrývají pořadí/limit, délku a existenci názvu v odeslané i aktuální sadě. Nevolá externí model.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-600a0fb76d9c0088"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-600a0fb76d9c0088` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:107`

```dart
()
```

Ověří výběr omezeného seznamu názvů.

**Vstupy, výsledek, účinky a meze:** 250 položek plus oblíbená,URL a duplicita; očekává kMaxNazvuProAi, oblíbenou první, pak ID7/8 podle četnosti, nejvýše jednu Jídlo 1 a absenci https. Ověřuje konkrétní data, nikoli obecnou filtraci citlivého uživatelského textu.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-c79d8bf13f02d512"></a>
### `main.@group:3.@test:1.@where:1`

**ID:** `SYMBOL-c79d8bf13f02d512` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:119`

```dart
(n)
```

Spočítá výskyt jednoho duplicitního názvu.

**Vstupy, výsledek, účinky a meze:** Propustí jen přesné Jídlo 1. Neověřuje ostatní názvy nebo normalizované varianty.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-1defb272bc0ae332"></a>
### `main.@group:3.@test:1.@any:1`

**ID:** `SYMBOL-1defb272bc0ae332` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:120`

```dart
(n)
```

Hledá podřetězec https v odesílaných názvech.

**Vstupy, výsledek, účinky a meze:** n.contains bez převodu velikosti. Tento test pokrývá vlastní malý URL příklad, ne všechny protokoly a zápisy.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-0ee9816599dc6cbe"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-0ee9816599dc6cbe` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:123`

```dart
()
```

Ověří limit osmdesáti Unicode znaků názvu.

**Vstupy, výsledek, účinky a meze:** Sto znakůÁ se zkrátí na kMaxDelkaNazvuProAi podle runes. Nezkouší kolizi dvou názvů po zkrácení nebo složené graphemy.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-a85fdd7036870560"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-a85fdd7036870560` · **Umístění:** `mobile/test/core/nutrition/u8_hledani_jidel_2026_10_16_test.dart:129`

```dart
()
```

Ověří původ a současnou existenci vrácené shody.

**Vstupy, výsledek, účinky a meze:** Přijme přesný název při změně velikosti písmen, odmítne zkrácený vymyšlený název, neodeslanou položku, mezitím smazanou položku,null a mezery. Jde o shodu jmen, nikoli výživových parametrů.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

## Modul `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart`

<a id="symbol-806cb4415d498f7d"></a>
### `_doc`

**ID:** `SYMBOL-806cb4415d498f7d` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:18`

```dart
Map<String, Object?> _doc(List<Map<String, Object?>> items)
```

Zabalí položky do současného katalogového formátu.

**Vstupy, výsledek, účinky a meze:** Předaný list vloží pod items spolu s kFormatKatalogu/kVerzeKatalogu. Neukládá ani nevaliduje položky.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-e3fa3cb2d5859583"></a>
### `main`

**ID:** `SYMBOL-e3fa3cb2d5859583` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:24`

```dart
void main()
```

Zaregistruje testy sacharidů a katalogové předlohy.

**Vstupy, výsledek, účinky a meze:** Šest samostatných testů a čtyřčlenná skupina; bez widgetu nebo zápisu do DB.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-01ef531a6613ab33"></a>
### `main.@test:1`

**ID:** `SYMBOL-01ef531a6613ab33` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:25`

```dart
()
```

Ověří vybrané meze sacharidů.

**Vstupy, výsledek, účinky a meze:** Null→chybi;0,−5,500.1 aNaN→mimoRozsah;0.1 a500 bez chyby. Název 0 až 500 není důkaz, že nula je přípustná; právě ji odmítá.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-00cc59a6809ba93a"></a>
### `main.@test:2`

**ID:** `SYMBOL-00cc59a6809ba93a` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:35`

```dart
()
```

Ověří přepočet tří ze čtyř knedlíků a součet.

**Vstupy, výsledek, účinky a meze:** 48g/4ks změní na 3ks=36g, přidá 15.5g omáčky, součet 51.5 a text 51,5. Nevykonává skutečné zobrazení ani předání kalkulačce.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-ea7d89afeefe6fb2"></a>
### `main.@test:3`

**ID:** `SYMBOL-ea7d89afeefe6fb2` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:51`

```dart
()
```

Ověří jednu desetinu při necelém přepočtu.

**Vstupy, výsledek, účinky a meze:** 40g/3porce na 2porce→26.7g, stejný součet i český text,40 se zobrazuje bez desetiny. Netestuje všechny binární hraniční tie případy.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-fed46f6370fe187e"></a>
### `main.@test:4`

**ID:** `SYMBOL-fed46f6370fe187e` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:64`

```dart
()
```

Ověří, že neznámá zahrnutá položka blokuje součet.

**Vstupy, výsledek, účinky a meze:** Null u piva a26g rohlíku dává neznamePolozky/null. Vyřazení piva dovolí 26g; samostatná vyřazená položka vrací zadnaPolozka.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-4b83c40a4432e442"></a>
### `main.@test:5`

**ID:** `SYMBOL-4b83c40a4432e442` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:83`

```dart
()
```

Ověří zachování neplatného řádku s důvodem.

**Vstupy, výsledek, účinky a meze:** Jednopísmenný názevX vedle Banánu vytvoří dva řádky; první bez polozka, s chybou a původním názvem, druhý validní. Neplatný řádek se tiše neztratí.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-644ca29840403bdc"></a>
### `main.@test:6`

**ID:** `SYMBOL-644ca29840403bdc` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:97`

```dart
()
```

Ověří značku odhadu v názvu.

**Vstupy, výsledek, účinky a meze:** Guláš (odhad) musí mít jeOdhad=True. Netestuje libovolný jazyk nebo jiné zápisy značky.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-5be9657dce846407"></a>
### `main.@group:1`

**ID:** `SYMBOL-5be9657dce846407` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:106`

```dart
()
```

Seskupí konstrukci katalogové předlohy za celé jídlo.

**Vstupy, výsledek, účinky a meze:** Čtyři testy:jedna/mnoho položek, žádná zahrnutá a délka složeného názvu.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-d0a93577999cac85"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-d0a93577999cac85` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:107`

```dart
()
```

Ověří zachování jedné položky s upravenou porcí.

**Vstupy, výsledek, účinky a meze:** Knedlík4ks/48g/200g hmotnosti/400kcal změní na 2ks a očekává jméno,jednotku,24g sacharidů,100g hmotnosti,200kcal. Nevytváří serverový import.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-9f692a78059e17a2"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-9f692a78059e17a2` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:129`

```dart
()
```

Ověří složené jídlo a šíření neznámé energie.

**Vstupy, výsledek, účinky a meze:** Svíčková 15g + knedlík48g→63g, jedna porce a spojený název; jedna neznámá kcal ponechá celkovou energii null. Sacharidy musejí odpovídat součtu.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-6d9cedf8730f46c9"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-6d9cedf8730f46c9` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:148`

```dart
()
```

Ověří absenci kandidáta bez zahrnuté položky.

**Vstupy, výsledek, účinky a meze:** Vyřazený Banán má polozkaKataloguZOdhadu=null. Neprovádí import ani zápis jídla.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-f906ce62f9245301"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-f906ce62f9245301` · **Umístění:** `mobile/test/core/nutrition/u8_rychle_jidlo_2026_10_16_test.dart:157`

```dart
()
```

Ověří horní délku dlouhého složeného názvu.

**Vstupy, výsledek, účinky a meze:** Dvacet stejných dlouhých názvů musí vytvořit nejvýše kNazevMax runes. Neověřuje přesné znění, výpustku ani unikátnost.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

## Modul `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart`

<a id="symbol-9c1ab2e7d232e046"></a>
### `_telo`

**ID:** `SYMBOL-9c1ab2e7d232e046` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:27`

```dart
Map<String, dynamic> _telo({List<String> nazvy = const <String>[]})
```

Sestaví a převede syntetický požadavek asistenta přes JSON.

**Vstupy, výsledek, účinky a meze:** Volitelné nazvy, pevný model/testový text a webSearch=True předá původnímu sestavitTeloPozadavku. jsonEncode/decode ověří serializovatelnost a vrátí mapu; nic neodesílá.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-5cc356e0bd470d16"></a>
### `_parametry`

**ID:** `SYMBOL-5cc356e0bd470d16` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:39`

```dart
Map<String, dynamic> _parametry(Map<String, dynamic> t)
```

Vybere schéma funkce z namespace nástroje.

**Vstupy, výsledek, účinky a meze:** Z tools vezme první namespace a jeho jediný tool, vrací parameters. Chybějící namespace,single porušené počty nebo nesprávné typy vyvolají chybu; helper není tolerantní parser.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-70d8c1e13de30694"></a>
### `_parametry.@firstWhere:1`

**ID:** `SYMBOL-70d8c1e13de30694` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:41`

```dart
(x)
```

Rozpozná první nástroj typu namespace.

**Vstupy, výsledek, účinky a meze:** Přetypuje x na Map a porovná type snamespace. Neověřuje název konkrétního namespace.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-a8d80b24bcb90e08"></a>
### `_stavSArgumenty`

**ID:** `SYMBOL-a8d80b24bcb90e08` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:46`

```dart
StavOdpovedi _stavSArgumenty(String argumenty)
```

Napodobí ukončenou SSE odpověď s jedním function call.

**Vstupy, výsledek, účinky a meze:** Do StavOdpovedi pošle output_item.done s arguments řetězcem a potom response.completed s prázdným output. Není to stream ze sítě, pořadí je pevné a bez chybových událostí.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-e56b13a78382117e"></a>
### `main`

**ID:** `SYMBOL-e56b13a78382117e` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:73`

```dart
void main()
```

Zaregistruje šest testů požadavku a výstupu asistenta.

**Vstupy, výsledek, účinky a meze:** Bez klíčů,přihlášení nebo volání modelu. Testuje původní lokální sestavení a rozbor syntetických dat.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-cf16bc08074c3953"></a>
### `main.@test:1`

**ID:** `SYMBOL-cf16bc08074c3953` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:74`

```dart
()
```

Ověří starý tvar schématu bez názvů.

**Vstupy, výsledek, účinky a meze:** Požaduje původní instructions,required polozky/poznamka,absenci pole shody a JSON shodu parametrů s výchozím schemaNavrhniPolozky. Nejde o porovnání celého požadavku s uloženou historickou kopií.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-906b0ae77fa3429e"></a>
### `main.@test:2`

**ID:** `SYMBOL-906b0ae77fa3429e` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:88`

```dart
()
```

Ověří doplněk s názvy a povinným nullable polem shody.

**Vstupy, výsledek, účinky a meze:** Dva názvy včetně uvozovek musí být JSON zakódované v instrukci, obsahovat PŘESNÝ název a nikdy jako pokyny. Required přidá shodu typu string/null a additionalProperties=False. Samotný text instrukce není důkaz odolnosti modelu vůči injekci.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-adbccff08d78de3d"></a>
### `main.@test:3`

**ID:** `SYMBOL-adbccff08d78de3d` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:104`

```dart
()
```

Ověří absenci vybraných zdravotních slov v syntetickém těle.

**Vstupy, výsledek, účinky a meze:** Serializuje konkrétní bezpečné názvy i pevný text a hledá šest podřetězců bez velikosti písmen; totéž v doplňku proX. Neprokazuje filtr libovolného uživatelského textu,fotografie nebo názvu položky.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-3ce22a13599a83d9"></a>
### `main.@test:4`

**ID:** `SYMBOL-3ce22a13599a83d9` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:117`

```dart
()
```

Ověří načtení a Trim názvu shody společně s návrhem.

**Vstupy, výsledek, účinky a meze:** Syntetická SSE obsahuje jednu položku a shodu s krajními mezerami; výstup má oříznutý název a nenulový navrh. Existence shody v katalogu se ověřuje jinde.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-482dfe87b35b09fa"></a>
### `main.@test:5`

**ID:** `SYMBOL-482dfe87b35b09fa` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:143`

```dart
()
```

Ověří samostatnou shodu bez navržených položek.

**Vstupy, výsledek, účinky a meze:** Polozky=[] a shodaGuláš má navrh=null,ale shodaGuláš. Netestuje následný dialog ani dostupnost tlačítka v bublině.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-1ec954993776b5c7"></a>
### `main.@test:6`

**ID:** `SYMBOL-1ec954993776b5c7` · **Umístění:** `mobile/test/core/ai/asistent/u8_asistent_nazvy_katalogu_2026_10_16_test.dart:157`

```dart
()
```

Ověří kompatibilitu odpovědi bez pole shody.

**Vstupy, výsledek, účinky a meze:** Jeden Banán a poznamka,null; chybějící pole znamená v.shoda=null. Ostatní pole se testem přesně neporovnávají.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

## Modul `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart`

<a id="symbol-89226e11c1b6a468"></a>
### `_j`

**ID:** `SYMBOL-89226e11c1b6a468` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:49`

```dart
MealEntity _j(
  int id,
  String nazev, {
  required double sacharidy,
  required double porce,
  required String jednotka,
  double? gramy,
})
```

Vytvoří katalogovou položku s rozlišitelnými nutričními hodnotami.

**Vstupy, výsledek, účinky a meze:** Povinné id,nazev,sacharidy,porce,jednotka a volitelné gramy; isFavorite=False. Hodnoty později slouží jako hledané zakázané řetězce v požadavku.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-bfba6929996afdb4"></a>
### `_telo`

**ID:** `SYMBOL-bfba6929996afdb4` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:79`

```dart
Map<String, dynamic> _telo({List<String> nazvy = const <String>[]})
```

Připraví serializovaný požadavek pro vysvětlení předávaných dat.

**Vstupy, výsledek, účinky a meze:** Pevný text oběd,model a webSearch=True s volitelnými názvy; JSON roundtrip vrátí mapu. Nevytváří síťový request.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-e4ff77d4d4d89aa0"></a>
### `main`

**ID:** `SYMBOL-e4ff77d4d4d89aa0` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:91`

```dart
void main()
```

Zaregistruje jazykové a datové kontroly vysvětlení AI.

**Vstupy, výsledek, účinky a meze:** Tři skupiny; první registruje tentýž callback pro cs,en,sk. Jeden zdrojový uzel tedy není jeden testový případ.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-70df9f1d1a18a917"></a>
### `main.@group:1`

**ID:** `SYMBOL-70df9f1d1a18a917` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:92`

```dart
()
```

Registruje lokalizační případ pro každý podporovaný jazyk.

**Vstupy, výsledek, účinky a meze:** Iteruje cs/en/sk a předává loc uzavřenému callbacku. Neověřuje jiné jazyky ani obrazovkové zobrazení.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-090f667fbab97f54"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-090f667fbab97f54` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:94`

```dart
()
```

Ověří znění tří vysvětlení v jednom jazyce.

**Vstupy, výsledek, účinky a meze:** lookupAppLocalizations načte settings,welcome,intro; všechny musí obsahovat katalog a frázi o názvech. První dva navíc deklaraci nikdy glykémie,dávky ani sacharidy z katalogu. Testuje podřetězce,ne úplnou právní či obsahovou správnost souhlasu.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-147c1530206f07c0"></a>
### `main.@group:1.@test:1.@forEach:1`

**ID:** `SYMBOL-147c1530206f07c0` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:101`

```dart
(klic, text)
```

Posoudí jednu lokalizovanou větu.

**Vstupy, výsledek, účinky a meze:** klic/text→lowercase a dva contains podle loc; reason nese jazyk/klíč. Názvy jsou automaticky připojená data, nikoli filtr obsahu napsaného uživatelem.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-d384122f79f47676"></a>
### `main.@group:2`

**ID:** `SYMBOL-d384122f79f47676` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:117`

```dart
()
```

Seskupí kontrolu dat v režimu s katalogem.

**Vstupy, výsledek, účinky a meze:** Registruje jeden test nad dvěma umělými katalogovými položkami; nevolá API.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-d629fe07b4eb4c4d"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-d629fe07b4eb4c4d` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:118`

```dart
()
```

Ověří přítomnost názvů a absenci vybraných hodnot katalogu.

**Vstupy, výsledek, účinky a meze:** NazvyProAi musí zachovat obě jména, instrukce je obsahuje. Celé JSON nesmí obsahovat vybrané číslice sacharidů/porcí/hmotností a jednotky talířek/miska. Seznam nepokrývá automaticky všechny možné hodnoty a uživatelský text může taková čísla sám obsahovat.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-11a648d111b97b10"></a>
### `main.@group:3`

**ID:** `SYMBOL-11a648d111b97b10` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:143`

```dart
()
```

Seskupí kontrolu režimu bez seznamu názvů.

**Vstupy, výsledek, účinky a meze:** Registruje jeden případ s výchozím prázdným seznamem.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-8df44fad79a7b933"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-8df44fad79a7b933` · **Umístění:** `mobile/test/core/ai/asistent/u9_f1_text_chatgpt_2026_10_16_test.dart:144`

```dart
()
```

Ověří absenci katalogového doplňku mimo režim.

**Vstupy, výsledek, účinky a meze:** Instructions se rovná kInstrukceAsistenta, celéJSON neobsahuje dvě jména ani značku JÍDLA Z KATALOGU. Neověřuje všechny jiné části payloadu.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

## Modul `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart`

<a id="symbol-0057193fa4932a5f"></a>
### `main`

**ID:** `SYMBOL-0057193fa4932a5f` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:24`

```dart
void main()
```

Zaregistruje testy writeru nad paměťovou Drift databází.

**Vstupy, výsledek, účinky a meze:** Vypne globální varování více DB,připraví setup/teardown,pevný lokální čas a pomocné funkce. Žádné skutečné synchronizační API; jeho callback jen počítá.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-23fbf9a0c1d5826a"></a>
### `main.@setUp:1`

**ID:** `SYMBOL-23fbf9a0c1d5826a` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:30`

```dart
()
```

Před každým testem vytvoří čistou DB v paměti.

**Vstupy, výsledek, účinky a meze:** syncu=0, AppDatabase.forTesting s NativeDatabase.memory a synchronním zavíráním streamů. Běží původní testovací konfigurace databáze,nikoli telefonní SQLCipher soubor.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-ee01b902f047f3f8"></a>
### `main.@tearDown:1`

**ID:** `SYMBOL-ee01b902f047f3f8` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:40`

```dart
()
```

Po testu zavře paměťovou databázi.

**Vstupy, výsledek, účinky a meze:** Vrací db.close Future; úklid patří frameworku. Sám nemaže žádné skutečné soubory.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-1aba89dd3b0ae5b4"></a>
### `main.jidlo`

**ID:** `SYMBOL-1aba89dd3b0ae5b4` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:43`

```dart
RychleJidlo jidlo({String nazev = 'Jídlo 12:30', double g = 45})
```

Vytvoří syntetické rychlé jídlo.

**Vstupy, výsledek, účinky a meze:** Volitelný název a g=45,pevný cas a poznámka obsahující mezeru. Umožní zkoušet Trim→null.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-87728dc40907f957"></a>
### `main.zapis`

**ID:** `SYMBOL-87728dc40907f957` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:46`

```dart
ZapisRychlehoJidla zapis({ImportovatPolozkuAi? importovat})
```

Sestaví původní writer s náhradou importu a synchronizace.

**Vstupy, výsledek, účinky a meze:** db aktuálního testu,userId7,volitelný ImportovatPolozkuAi. SpustitSync pouze zvýší počítadlo; žádná síť.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-d08ef45742a02694"></a>
### `main.zapis.@spustitSync:1`

**ID:** `SYMBOL-d08ef45742a02694` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:51`

```dart
()
```

Zaznamená spuštění synchronizačního callbacku.

**Vstupy, výsledek, účinky a meze:** Asynchronně vrací výsledek syncu++ a nic nesynchronizuje. Testy používají jen počet volání.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-18551769653d44f5"></a>
### `main.fronta`

**ID:** `SYMBOL-18551769653d44f5` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:54`

```dart
Future<List<SyncQueueRow>> fronta()
```

Načte všechny řádky testové synchronizační fronty.

**Vstupy, výsledek, účinky a meze:** Přímý select syncQueueTable bez explicitního orderBy; testy porovnávají single nebo počet,nikoli pořadí více řádků.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-f695498e49b7eabd"></a>
### `main.@test:1`

**ID:** `SYMBOL-f695498e49b7eabd` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:57`

```dart
()
```

Ověří ruční zápis bez katalogu a frontu.

**Vstupy, výsledek, účinky a meze:** Po writeru očekává neukladano,null katalogID,event mealId0,user7,jméno 45g,čas a null poznámku. Katalog prázdný,fronta jediný create meal_event. Po zero-delay očekává jeden sync callback; neověřuje skutečný server.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-63bdc33f974d5220"></a>
### `main.@test:2`

**ID:** `SYMBOL-63bdc33f974d5220` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:77`

```dart
()
```

Ověří ruční založení katalogové předlohy.

**Vstupy, výsledek, účinky a meze:** Palačinky60g/2ks→ulozeno,lokální meal se source manual a serverId null;event odkazuje na lokální ID a porci 2. Neměří dokončení síťového vytvoření.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-272a8b7f17c41bf1"></a>
### `main.@group:1`

**ID:** `SYMBOL-272a8b7f17c41bf1` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:101`

```dart
()
```

Připraví AI předlohu a tři scénáře importu.

**Vstupy, výsledek, účinky a meze:** Konstantní Svíčková 63g/1porce, úspěch,vynechání a tři fallback výsledky.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-279745cba70b9990"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-279745cba70b9990` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:110`

```dart
()
```

Ověří záporné serverové ID po úspěšném importu.

**Vstupy, výsledek, účinky a meze:** Náhrada vrátí created 812;event musí mít−812 a63g,odeslaný dokument jednu přesnou položku. Lokální katalog zůstává prázdný,převzetí pullu se neprovádí.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-b1a9d66d69056bdd"></a>
### `main.@group:1.@test:1.@importovat:1`

**ID:** `SYMBOL-b1a9d66d69056bdd` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:113`

```dart
(doc)
```

Zachytí importní dokument a vrátí vytvořenou položku.

**Vstupy, výsledek, účinky a meze:** doc uloží do poslano,vrací dryRunFalse a jediný created sID812. Neprovádí validaci serveru ani kontrolu source query.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-e6177ad81209f11f"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-e6177ad81209f11f` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:132`

```dart
()
```

Ověří,že bez předlohy se import vůbec nevolá.

**Vstupy, výsledek, účinky a meze:** Předá null polozkaKatalogu a callback,který by zvýšil počet a vyhodil chybu. Očekává volano 0,neukladano,event mealId0.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-5a4b6973c87991e8"></a>
### `main.@group:1.@test:2.@importovat:1`

**ID:** `SYMBOL-5a4b6973c87991e8` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:135`

```dart
(doc)
```

Zviditelní nežádoucí import při vypnutém katalogu.

**Vstupy, výsledek, účinky a meze:** Zvýší volano a vyhodí StateError. Úspěšný test vyžaduje,aby callback nebyl vykonán.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-835a02697e4b0309"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-835a02697e4b0309` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:147`

```dart
()
```

Ověří zachování jídla při třech neúspěšných výsledcích katalogu.

**Vstupy, výsledek, účinky a meze:** Duplicate, rejected a ChybaSouboruKatalogu vytvoří stavy uzExistuje,odmitnuto,nepodarilo;odmítnutí zachová důvod. Všechna tři jídla mají mealId0 a45g,fronta 3. Duplicate sID5 se v tomto kontraktu nepoužije k vazbě.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-8f14097b2caa867a"></a>
### `main.@group:1.@test:3.s`

**ID:** `SYMBOL-8f14097b2caa867a` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:148`

```dart
Future<VysledekZapisuJidla> s(ImportovatPolozkuAi f)
```

Vyvolá jednu variantu AI zápisu.

**Vstupy, výsledek, účinky a meze:** Importovací funkci f zapojí přes zapis a zavolá zapsatZAi s běžným 45g jídlem a společnou 63g předlohou. Rozdíl ukazuje,že snímek eventu vychází z jídla,ne zpětně z importované předlohy.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-70c16851284a5c31"></a>
### `main.@group:1.@test:3.@s:1`

**ID:** `SYMBOL-70c16851284a5c31` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:152`

```dart
(_)
```

Vrátí syntetickou duplicitu katalogu.

**Vstupy, výsledek, účinky a meze:** Ignoruje dokument;dryRunFalse,skipped_duplicate aID5. Neukládá ani nehledá skutečnou položku.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-ed72e449273b7a2b"></a>
### `main.@group:1.@test:3.@s:2`

**ID:** `SYMBOL-ed72e449273b7a2b` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:162`

```dart
(_)
```

Vrátí syntetické odmítnutí s důvodem.

**Vstupy, výsledek, účinky a meze:** Ignoruje dokument;rejected a text Strop 50g. Tento text je fixture,nikoli zde doložený skutečný serverový limit.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-18d37b993d897a35"></a>
### `main.@group:1.@test:3.@s:3`

**ID:** `SYMBOL-18d37b993d897a35` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:173`

```dart
(_)
```

Napodobí nedostupný import.

**Vstupy, výsledek, účinky a meze:** Ignoruje argument a vyhodí ChybaSouboruKatalogu offline. Nevyvolává skutečné síťové odpojení.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

<a id="symbol-8dc78f643ac8b5fd"></a>
### `main.@test:3`

**ID:** `SYMBOL-8dc78f643ac8b5fd` · **Umístění:** `mobile/test/core/services/u8_zapis_rychleho_jidla_2026_10_16_test.dart:187`

```dart
()
```

Ověří parsování serverového ID importní položky.

**Vstupy, výsledek, účinky a meze:** VysledekPolozky.zeServeru smeal_id812 má 812;bez pole mánull. Nepokrývá všechny chybné typy nebo více výsledků.

**Souvislosti:** [Rozsah testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [jádro jídla](../../technika/rychle-jidlo.md), [asistent a shoda](../../technika/asistent-shoda-jidla.md), [lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md).

