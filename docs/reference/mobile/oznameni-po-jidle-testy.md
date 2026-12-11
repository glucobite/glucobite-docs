# Testy sdílených kanálů U12 D1

[Reference](../README.md) · [Pravidla a omezení](../../technika/oznameni-po-jidle.md)

Osm definic včetně čtyř testů, jejich registrace a pomocných funkcí. Přezkoumáno proti zdroji; původní Flutter sada nebyla spuštěna. Izolovaných 37 kontrol má samostatný doklad.

## Modul `mobile/test/core/u12_d1_po_jidle_kanaly_2026_10_18_test.dart`

<a id="symbol-3ccaee31ca01b305"></a>
### `_src`

**ID:** `SYMBOL-3ccaee31ca01b305` · **Umístění:** `mobile/test/core/u12_d1_po_jidle_kanaly_2026_10_18_test.dart:22`

```dart
String _src(String p)
```

Přečte zdrojový text pro strukturální tvrzení testu.

**Vstupy, výsledek, účinky a meze:** File(p).readAsStringSync bez vlastní obsluhy chyb, cesta relativní k pracovnímu adresáři testu mobile. Není parser ani bezpečný výběr API. Při tvorbě dokumentace pouze přečten, původní Flutter sada nespouštěna.

**Souvislosti:** [Mobilní implementace](oznameni-po-jidle.md) a [rozsah ověření](../../technika/oznameni-po-jidle.md#rozsah-ověření).

<a id="symbol-1f9c2d45567012ba"></a>
### `_postMealBlokPozadi`

**ID:** `SYMBOL-1f9c2d45567012ba` · **Umístění:** `mobile/test/core/u12_d1_po_jidle_kanaly_2026_10_18_test.dart:24`

```dart
String _postMealBlokPozadi()
```

Vymezí textovou oblast načtení a zobrazení post-meal alertů v pozadí.

**Vstupy, výsledek, účinky a meze:** Přečte background_cgm_service.dart, najde první pending endpoint a následný komentář ACK i při dedup skipu. Expect vyžaduje oba kladné a správně seřazené indexy, vrátí substring před ACK. Netestuje běh sítě, potvrzení ani libovolné jiné větve.

**Souvislosti:** [Mobilní implementace](oznameni-po-jidle.md) a [rozsah ověření](../../technika/oznameni-po-jidle.md#rozsah-ověření).

<a id="symbol-77eee039560f7c4f"></a>
### `main`

**ID:** `SYMBOL-77eee039560f7c4f` · **Umístění:** `mobile/test/core/u12_d1_po_jidle_kanaly_2026_10_18_test.dart:34`

```dart
void main()
```

Zaregistruje skupinu čtyř původních testů změny kanálů D1.

**Vstupy, výsledek, účinky a meze:** Volá group a uvnitř čtyři testy. Část zkouší hodnoty helperu, ostatní zdrojové podřetězce. Sada závisí na flutter_test a místních zdrojích; při tvorbě dokumentace přečtena, nikoli vykonána. 37 vlastních izolovaných kontrol jsou jiný explicitní výsledek.

**Souvislosti:** [Mobilní implementace](oznameni-po-jidle.md) a [rozsah ověření](../../technika/oznameni-po-jidle.md#rozsah-ověření).

<a id="symbol-5b93c54535717b64"></a>
### `main.@group:1`

**ID:** `SYMBOL-5b93c54535717b64` · **Umístění:** `mobile/test/core/u12_d1_po_jidle_kanaly_2026_10_18_test.dart:35`

```dart
()
```

Spojí testy sdíleného kanálu a zapojení obou cest pod názvem U12 D1.

**Vstupy, výsledek, účinky a meze:** Callback zaregistruje čtyři testovací případy bez setup/teardown nebo inicializace Androidu. Doloží deklarovaný rozsah skupiny, nikoli fyzickou slyšitelnost.

**Souvislosti:** [Mobilní implementace](oznameni-po-jidle.md) a [rozsah ověření](../../technika/oznameni-po-jidle.md#rozsah-ověření).

<a id="symbol-6eaa7710af2b2734"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-6eaa7710af2b2734` · **Umístění:** `mobile/test/core/u12_d1_po_jidle_kanaly_2026_10_18_test.dart:36`

```dart
()
```

Kontroluje výběr kanálu, důležitost a základní společné vlastnosti.

**Vstupy, výsledek, účinky a meze:** Očekává hypo high/high/vibrace true, low/high příslušná ID/default importance a xyz→high. U hypo/low/high/xyz vyžaduje ID odlišné od cgm_foreground, importance odlišnou od low, lidský název a shodu importance v androidKanal. Neověřuje enableVibration vytvořeného kanálu, skutečný zvuk ani perzistenci. Statický přezkum původních tvrzení.

**Souvislosti:** [Mobilní implementace](oznameni-po-jidle.md) a [rozsah ověření](../../technika/oznameni-po-jidle.md#rozsah-ověření).

<a id="symbol-7c786f64d31eb9e7"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-7c786f64d31eb9e7` · **Umístění:** `mobile/test/core/u12_d1_po_jidle_kanaly_2026_10_18_test.dart:57`

```dart
()
```

Hlídá textové zapojení nového helperu a zachování opožděné větve pozadí.

**Vstupy, výsledek, účinky a meze:** Ve vymezeném bloku odmítá starý zápis channelId:cgm_foreground a vyžaduje postMealKanal(level), _showPostMealNotification, post_meal_late, Importance.low a dvě původní znění titulků. Podřetězce nejsou provedení větví ani zkouška celého AST.

**Souvislosti:** [Mobilní implementace](oznameni-po-jidle.md) a [rozsah ověření](../../technika/oznameni-po-jidle.md#rozsah-ověření).

<a id="symbol-e8280a713073d0f9"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-e8280a713073d0f9` · **Umístění:** `mobile/test/core/u12_d1_po_jidle_kanaly_2026_10_18_test.dart:71`

```dart
()
```

Kontroluje přítomnost sdílených parametrů a historie v novém helperu pozadí.

**Vstupy, výsledek, účinky a meze:** Vyřízne zdroj od signatury _showPostMealNotification k prvnímu konci bloku a hledá kanal.id/nazev/popis/importance/priority a NotificationCenter.record. Vibrace, payload, chyby a pořadí historie tímto testem výslovně kontrolovány nejsou.

**Souvislosti:** [Mobilní implementace](oznameni-po-jidle.md) a [rozsah ověření](../../technika/oznameni-po-jidle.md#rozsah-ověření).

<a id="symbol-d49963d62fecd304"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-d49963d62fecd304` · **Umístění:** `mobile/test/core/u12_d1_po_jidle_kanaly_2026_10_18_test.dart:88`

```dart
()
```

Hlídá převzetí helperu v popředí a odstranění druhých doslovných ID.

**Vstupy, výsledek, účinky a meze:** V celém NotificationService hledá postMealKanal(alertLevel), importance:kanal.importance a createNotificationChannel(k.androidKanal); odmítá tři quoted literály ID v tomto souboru. Neověřuje vznik kanálů, texty, deduplikaci ani doručení.

**Souvislosti:** [Mobilní implementace](oznameni-po-jidle.md) a [rozsah ověření](../../technika/oznameni-po-jidle.md#rozsah-ověření).

