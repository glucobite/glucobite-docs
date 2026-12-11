# Mapování podtypu pera: úplný mobilní klient

[Reference](../README.md) · [Technické souvislosti](../../technika/pera-zaloha-a-barvy.md) · [Návod per](../../uzivatel/inzulin-a-pera.md)

Všech 10 symbolů modelu a klienta mapování insulin_name → podtyp. Původní modul vykonán s Dio nosičem.

## Modul `mobile/lib/data/remote/pen_subtype_api_client.dart`

<a id="symbol-30cb5f2b713c8c3d"></a>
### `PenSubtypeMapping`

**ID:** `SYMBOL-30cb5f2b713c8c3d` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:5`

```dart
class PenSubtypeMapping
```

Spojuje název inzulinu/pera s podtypem pro model IOB.

**Vstupy, výsledek, účinky a meze:** Obsahuje dvě povinné hodnoty insulinName a insulinSubtype. Identitou této mapy je název, na rozdíl od zálohy konfigurací podle pen_id. Sama neprokazuje obsah fyzického pera.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-27dad1f264a74a6a"></a>
### `PenSubtypeMapping.new`

**ID:** `SYMBOL-27dad1f264a74a6a` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:7`

```dart
const PenSubtypeMapping({
    required this.insulinName,
    required this.insulinSubtype,
  })
```

Vytvoří neměnnou dvojici názvu a podtypu.

**Vstupy, výsledek, účinky a meze:** Oba řetězce povinné; neprovádí trim, normalizaci ani kontrolu množiny podtypů.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-744941ffc50492aa"></a>
### `PenSubtypeMapping.fromJson`

**ID:** `SYMBOL-744941ffc50492aa` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:15`

```dart
factory PenSubtypeMapping.fromJson(Map<String, dynamic> json)
```

Načte dvojici ze serverových klíčů insulin_name a insulin_subtype.

**Vstupy, výsledek, účinky a meze:** Obě pole přetypuje na String; chybějící, null či jiný typ vyhodí. Prázdný nebo neznámý řetězec přitom přijme.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-d67a10b087e1d3ee"></a>
### `PenSubtypeMapping.toJson`

**ID:** `SYMBOL-d67a10b087e1d3ee` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:21`

```dart
Map<String, dynamic> toJson()
```

Serializuje mapování do obou serverových klíčů.

**Vstupy, výsledek, účinky a meze:** Vrací novou mapu obou řetězců. Bez změny velikosti písmen a bez vynechání prázdné hodnoty.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-e8964573cd3d24a3"></a>
### `PenSubtypeApiClient`

**ID:** `SYMBOL-e8964573cd3d24a3` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:27`

```dart
class PenSubtypeApiClient
```

Obsluhuje samostatné mapování názvu pera na podtyp IOB.

**Vstupy, výsledek, účinky a meze:** Používá /api/v1/pens/subtypes a Dio. Nesynchronizuje celé PenConfig ani křivky IOB uživatele; chyby přenechává volajícímu.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-918152df12cd9980"></a>
### `PenSubtypeApiClient.new`

**ID:** `SYMBOL-918152df12cd9980` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:28`

```dart
PenSubtypeApiClient({required this.dio})
```

Přijme Dio pro čtení a úpravu mapování podtypů.

**Vstupy, výsledek, účinky a meze:** Povinná síťová závislost; žádný požadavek při vytvoření, vlastní timeout ani scope zde není.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-7873411b6ab7585e"></a>
### `PenSubtypeApiClient.getSubtypes`

**ID:** `SYMBOL-7873411b6ab7585e` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:34`

```dart
Future<List<PenSubtypeMapping>> getSubtypes()
```

Načte a přísně naparsuje seznam mapování.

**Vstupy, výsledek, účinky a meze:** GET očekává List\<dynamic>; null nahradí prázdným seznamem. Každý prvek musí být Map<String,dynamic> a obě pole řetězce, jinak selže celé načtení. Pořadí ponechá serverové.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-ed548d234cc9fb3f"></a>
### `PenSubtypeApiClient.getSubtypes.@map:1`

**ID:** `SYMBOL-ed548d234cc9fb3f` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:39`

```dart
(j)
```

Převede jednu položku odpovědi na PenSubtypeMapping.

**Vstupy, výsledek, účinky a meze:** Explicitní cast mapy a následný fromJson; vadný prvek se nevynechává. Výjimka se šíří do getSubtypes.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-9e0c1399321bbae2"></a>
### `PenSubtypeApiClient.upsertSubtype`

**ID:** `SYMBOL-9e0c1399321bbae2` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:43`

```dart
Future<PenSubtypeMapping> upsertSubtype({
    required String insulinName,
    required String insulinSubtype,
  })
```

Založí nebo nahradí podtyp konkrétního názvu pera.

**Vstupy, výsledek, účinky a meze:** Jméno zakóduje Uri.encodeComponent do cesty; tělo má jen insulin_subtype. Očekává nenulovou mapu odpovědi a vrací její model. Neověřuje soulad vráceného názvu s požadovaným.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

<a id="symbol-9bc56bd04a17aef2"></a>
### `PenSubtypeApiClient.deleteSubtype`

**ID:** `SYMBOL-9bc56bd04a17aef2` · **Umístění:** `mobile/lib/data/remote/pen_subtype_api_client.dart:56`

```dart
Future<void> deleteSubtype(String insulinName)
```

Odstraní serverové mapování pro konkrétní název.

**Vstupy, výsledek, účinky a meze:** DELETE s URI-kódovaným insulinName; výsledek neparsuje. Nemění samotnou konfiguraci pera ani historický podtyp uložený u dávky.

**Souvislosti:** [Průchod modulem a meze ověření](../../technika/pera-zaloha-a-barvy.md), [IOB](../../medicina/iob.md).

