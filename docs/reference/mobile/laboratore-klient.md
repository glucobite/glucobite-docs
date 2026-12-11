# Laboratoř — mobilní API klient a repository

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/karta-pacienta.md) · [Technické souvislosti](../../technika/laboratore-a-dokumenty.md)

Úplný zdrojový výklad uvedených modulů ve snímku ověřeném 9. října 2026. Identita i podpis odpovídají inventuře; callbacky jsou ponechané kvůli dohledatelnosti a vysvětlené v kontextu nadřazené metody. [63 izolovaných kontrol](../../vyvoj/overeni-dokumentace.md#overeni-laboratore-dart) vykonalo klienta a repository s náhradou sítě a vybraná původní těla formuláře a helperů. Úplné widgety, telefon, picker a sdílení nebyly spuštěny.

## `mobile/lib/data/remote/labs_api_client.dart` — celý modul

<a id="symbol-3b2b51fba00b2e00"></a>

### `LabsApiClient`

Identita `SYMBOL-3b2b51fba00b2e00`.

```dart
class LabsApiClient
```

Převádí devět laboratorních operací na požadavky přes předané Dio; výsledky jsou mapy a seznamy, download jsou bajty.

**Účinky, chyby a čas:** Sám nemá cache, frontu ani opakování. Přihlášení a cookies očekává ve sdíleném klientovi; konstruktor jejich přítomnost nepotvrzuje.

**Návaznosti a ověření:** Používá jej LabsRepository. Přesný serverový kontrakt uvádí laboratorní API.

<a id="symbol-3544702d91ef2226"></a>

### `LabsApiClient.new`

Identita `SYMBOL-3544702d91ef2226`.

```dart
LabsApiClient({required this.dio})
```

Uloží povinně předaný síťový klient dio.

**Účinky, chyby a čas:** Nevytváří přihlášení, neprovádí síťový požadavek ani načtení dat.

**Návaznosti a ověření:** Dio dodává sestavení závislostí aplikace; dokumentární ověření používá záznamník požadavků.

<a id="symbol-b20474b89baa2a0c"></a>

### `LabsApiClient.catalog`

Identita `SYMBOL-b20474b89baa2a0c`.

```dart
/// GET /api/v1/labs/catalog → seznam markerů {code,label,unit,ref_low,
  /// ref_high,category,decimals}. Statická reference (bez PHI).
  Future<List<Map<String, dynamic>>> catalog()
```

Pošle GET /api/v1/labs/catalog a odpověď převede přes _asList.

**Účinky, chyby a čas:** Nenastavuje query, nepřidává vlastní normalizaci markerů. Síťová chyba se propaguje.

**Návaznosti a ověření:** Vrácené mapy předvyplňují jednotku a meze mobilního formuláře.

<a id="symbol-51f4d043c0acd14a"></a>

### `LabsApiClient.listResults`

Identita `SYMBOL-51f4d043c0acd14a`.

```dart
/// GET /api/v1/labs/results (volitelně ?test_code=) → hodnoty (nejnovější první).
  Future<List<Map<String, dynamic>>> listResults({String? testCode})
```

Pošle GET /api/v1/labs/results s test_code jen tehdy, když je testCode neprázdný.

**Účinky, chyby a čas:** Kód netrimuje ani nemění velikost písmen; prázdný/null znamená seznam bez filtru. Pořadí určuje server.

**Návaznosti a ověření:** Repository předává volitelný filtr beze změny; hlavní obrazovka načítá všechny hodnoty.

<a id="symbol-58ee4a94a3dc838e"></a>

### `LabsApiClient.createResult`

Identita `SYMBOL-58ee4a94a3dc838e`.

```dart
/// POST /api/v1/labs/results → vytvoř hodnotu, vrací vytvořenou.
  Future<Map<String, dynamic>> createResult(Map<String, dynamic> fields)
```

Odešle předanou mapu polí jako POST /results a z odpovědi vytvoří novou mapu.

**Účinky, chyby a čas:** Nevaliduje marker, čísla ani datum. Očekává nenulové tělo; chybějící odpověď narazí na r.data!. Nemá klíč pro deduplikaci.

**Návaznosti a ověření:** Původní formulář skládá mapu před zavřením dialogu, _openValueForm potom volá repository.

<a id="symbol-971ccd9405b4663d"></a>

### `LabsApiClient.updateResult`

Identita `SYMBOL-971ccd9405b4663d`.

```dart
/// PATCH /api/v1/labs/results/{id} → partial update, vrací upravenou.
  Future<Map<String, dynamic>> updateResult(
      int id, Map<String, dynamic> fields,)
```

Odešle PATCH /results/{id} s přesně předanou mapou a vrátí kopii odpovědi.

**Účinky, chyby a čas:** Null ani vynechané klíče nepřepisuje; jejich odlišný význam určuje server. Nemá revizní token ani kontrolu souběžné změny.

**Návaznosti a ověření:** Při úpravě poznámky tak může odejít také zaokrouhlené číslo, protože formulář posílá všechna svá pole.

<a id="symbol-d2c3655e8c363439"></a>

### `LabsApiClient.deleteResult`

Identita `SYMBOL-d2c3655e8c363439`.

```dart
/// DELETE /api/v1/labs/results/{id}
  Future<void> deleteResult(int id)
```

Odešle DELETE /results/{id} a čeká na dokončení.

**Účinky, chyby a čas:** Ignoruje tělo úspěšné odpovědi; chyby včetně 404 nepolyká a neopakuje.

**Návaznosti a ověření:** Volá přímá akce smazání výsledku, potom se znovu načítá seznam.

<a id="symbol-8f52b9a229cc3918"></a>

### `LabsApiClient.listDocuments`

Identita `SYMBOL-8f52b9a229cc3918`.

```dart
/// GET /api/v1/labs/documents → metadata dokumentů (nejnovější první).
  Future<List<Map<String, dynamic>>> listDocuments()
```

Pošle GET /documents a zpracuje metadata přes _asList.

**Účinky, chyby a čas:** Neověřuje fyzickou existenci ani dekódovatelnost obsahu; bez stránkování.

**Návaznosti a ověření:** Obsah dokumentu stáhne až jiná operace.

<a id="symbol-974b5f15951e0b7b"></a>

### `LabsApiClient.uploadDocument`

Identita `SYMBOL-974b5f15951e0b7b`.

```dart
/// POST /api/v1/labs/documents (multipart) → nahraj dokument. Server ho uloží
  /// ŠIFROVANĚ. `filePath` = lokální soubor (foto/PDF); `kind` =
  /// lab_report|discharge|imaging|other; `takenAt` = 'YYYY-MM-DD' (volitelné);
  /// `linkedLabId` = volitelné spojení s lab hodnotou.
  Future<Map<String, dynamic>> uploadDocument({
    required String filePath,
    required String kind,
    String? takenAt,
    int? linkedLabId,
  })
```

Z lokálního filePath vytvoří MultipartFile s basename; FormData obsahuje kind, soubor a případně neprázdné takenAt a nenulové linkedLabId.

**Účinky, chyby a čas:** Klient sám nekontroluje limit 15 MiB, MIME ani vlastníka vazby. Čtení souboru a síť mohou selhat. Dio vytváří multipart boundary; návrat očekává nenulovou mapu.

**Návaznosti a ověření:** Mobilní formulář linkedLabId neposílá, ačkoli jej toto rozhraní podporuje. Náhrada MultipartFile v testu nečte skutečný soubor.

<a id="symbol-f652b4a7d66b903d"></a>

### `LabsApiClient.downloadDocument`

Identita `SYMBOL-f652b4a7d66b903d`.

```dart
/// GET /api/v1/labs/documents/{id}/download → syrové (dešifrované) bytes.
  Future<List<int>> downloadDocument(int id)
```

Pošle GET /documents/{id}/download s ResponseType.bytes.

**Účinky, chyby a čas:** Vrací seznam bajtů; null tělo nahradí prázdným seznamem. Nekontroluje MIME, velikost ani obsah a nepoužije serverový název z hlavičky.

**Návaznosti a ověření:** Obrazovka použije original_name ze seznamu pro dočasný soubor a systémové sdílení.

<a id="symbol-30a0c28ea14e3a13"></a>

### `LabsApiClient.deleteDocument`

Identita `SYMBOL-30a0c28ea14e3a13`.

```dart
/// DELETE /api/v1/labs/documents/{id}
  Future<void> deleteDocument(int id)
```

Pošle DELETE /documents/{id} a nevrací obsah.

**Účinky, chyby a čas:** Chyby se propagují bez speciálního zacházení s 503 nebo 404.

**Návaznosti a ověření:** Uživatelská akce poté obnoví metadata; rozhodnutí soubor versus DB je na serveru.

<a id="symbol-6356a1d6d429a5e9"></a>

### `LabsApiClient._asList`

Identita `SYMBOL-6356a1d6d429a5e9`.

```dart
static List<Map<String, dynamic>> _asList(dynamic data)
```

Přijme dynamickou odpověď; pouze u List ponechá prvky typu Map a zkopíruje je do map s textovými klíči.

**Účinky, chyby a čas:** Jiný hlavní typ vrací prázdný seznam, nemapové prvky potichu vynechá. Map s nekompatibilními klíči může při převodu vyvolat chybu.

**Návaznosti a ověření:** Společná normalizace katalogu, hodnot a dokumentů; prázdný výstup nemusí znamenat prázdnou serverovou evidenci.

<a id="symbol-9bf8b11c9801d837"></a>

### `LabsApiClient._asList.@map:1`

Identita `SYMBOL-9bf8b11c9801d837`.

```dart
(e)
```

Zkopíruje jednu již typově vybranou Map do Map<String, dynamic>.

**Účinky, chyby a čas:** Kontroluje kompatibilitu klíčů při převodu, ale obsah jednotlivých polí nevaliduje.

**Návaznosti a ověření:** Lokální callback _asList; nemá síťové ani databázové účinky.

## `mobile/lib/data/repositories/labs_repository.dart` — celý modul

<a id="symbol-b03fa9a9371eb88a"></a>

### `LabsRepository`

Identita `SYMBOL-b03fa9a9371eb88a`.

```dart
class LabsRepository
```

Poskytuje obrazovce jednotnou serverovou evidenci nad LabsApiClient.

**Účinky, chyby a čas:** Neobsahuje místní databázi, cache, frontu, konfliktové slučování ani vlastní opakování. Vrací Future původního klienta.

**Návaznosti a ověření:** Všech devět metod je přímá delegace; její chyby mají stejný význam jako u klienta.

<a id="symbol-3ed938d2dfb900b1"></a>

### `LabsRepository.new`

Identita `SYMBOL-3ed938d2dfb900b1`.

```dart
LabsRepository({required this.apiClient})
```

Uloží povinný apiClient pro další volání.

**Účinky, chyby a čas:** Bez načtení dat a dalších účinků.

**Návaznosti a ověření:** Obrazovka získá repository přes getIt.

<a id="symbol-758afa2ec0009180"></a>

### `LabsRepository.catalog`

Identita `SYMBOL-758afa2ec0009180`.

```dart
Future<List<Map<String, dynamic>>> catalog()
```

Načte katalog pro výběr markeru a mezí.

**Účinky, chyby a čas:** Bez parametrů; vrací seznam map. Chyby klienta se propagují.

**Návaznosti a ověření:** Přímá delegace na LabsApiClient.catalog; konkrétní HTTP a transakční pravidla jsou v laboratorním API.

<a id="symbol-de61f0071ac8f79c"></a>

### `LabsRepository.listResults`

Identita `SYMBOL-de61f0071ac8f79c`.

```dart
Future<List<Map<String, dynamic>>> listResults({String? testCode})
```

Načte hodnoty s volitelným přesným testCode.

**Účinky, chyby a čas:** Parametr předá i jako null; prázdný filtr vynechá až API klient. Chyby klienta se propagují.

**Návaznosti a ověření:** Přímá delegace na LabsApiClient.listResults; konkrétní HTTP a transakční pravidla jsou v laboratorním API.

<a id="symbol-e20bfaed2c8cc83b"></a>

### `LabsRepository.createResult`

Identita `SYMBOL-e20bfaed2c8cc83b`.

```dart
Future<Map<String, dynamic>> createResult(Map<String, dynamic> fields)
```

Předá úplnou mapu nové hodnoty.

**Účinky, chyby a čas:** Výstupem je vytvořený serverový řádek; není lokální provizorní záznam. Chyby klienta se propagují.

**Návaznosti a ověření:** Přímá delegace na LabsApiClient.createResult; konkrétní HTTP a transakční pravidla jsou v laboratorním API.

<a id="symbol-55caa4266d0a980e"></a>

### `LabsRepository.updateResult`

Identita `SYMBOL-55caa4266d0a980e`.

```dart
Future<Map<String, dynamic>> updateResult(int id, Map<String, dynamic> fields)
```

Předá serverové ID a mapu opravovaných polí.

**Účinky, chyby a čas:** Zachová null i vynechání; vrací serverovou odpověď. Chyby klienta se propagují.

**Návaznosti a ověření:** Přímá delegace na LabsApiClient.updateResult; konkrétní HTTP a transakční pravidla jsou v laboratorním API.

<a id="symbol-7db79ca24c8798fb"></a>

### `LabsRepository.deleteResult`

Identita `SYMBOL-7db79ca24c8798fb`.

```dart
Future<void> deleteResult(int id)
```

Předá serverové ID k fyzickému smazání výsledku.

**Účinky, chyby a čas:** Future\<void>; místní seznam se sám nemění. Chyby klienta se propagují.

**Návaznosti a ověření:** Přímá delegace na LabsApiClient.deleteResult; konkrétní HTTP a transakční pravidla jsou v laboratorním API.

<a id="symbol-a983194c292732a6"></a>

### `LabsRepository.listDocuments`

Identita `SYMBOL-a983194c292732a6`.

```dart
Future<List<Map<String, dynamic>>> listDocuments()
```

Načte metadata vlastních dokumentů.

**Účinky, chyby a čas:** Bez souborových bajtů; seznam se neukládá do Drift. Chyby klienta se propagují.

**Návaznosti a ověření:** Přímá delegace na LabsApiClient.listDocuments; konkrétní HTTP a transakční pravidla jsou v laboratorním API.

<a id="symbol-b70bd004a07090a8"></a>

### `LabsRepository.uploadDocument`

Identita `SYMBOL-b70bd004a07090a8`.

```dart
Future<Map<String, dynamic>> uploadDocument({
    required String filePath,
    required String kind,
    String? takenAt,
    int? linkedLabId,
  })
```

Předá filePath, kind, takenAt a linkedLabId do uploadu.

**Účinky, chyby a čas:** Všechny volby předá beze změny; soubor zde nekopíruje ani nešifruje. Chyby klienta se propagují.

**Návaznosti a ověření:** Přímá delegace na LabsApiClient.uploadDocument; konkrétní HTTP a transakční pravidla jsou v laboratorním API.

<a id="symbol-f214ea7f7cdb3400"></a>

### `LabsRepository.downloadDocument`

Identita `SYMBOL-f214ea7f7cdb3400`.

```dart
Future<List<int>> downloadDocument(int id)
```

Načte bajty podle serverového ID dokumentu.

**Účinky, chyby a čas:** Soubor na telefonu vytváří až volající obrazovka. Chyby klienta se propagují.

**Návaznosti a ověření:** Přímá delegace na LabsApiClient.downloadDocument; konkrétní HTTP a transakční pravidla jsou v laboratorním API.

<a id="symbol-1d13b9006b7c7828"></a>

### `LabsRepository.deleteDocument`

Identita `SYMBOL-1d13b9006b7c7828`.

```dart
Future<void> deleteDocument(int id)
```

Předá ID pro odstranění dokumentu.

**Účinky, chyby a čas:** Neprovádí samostatný lokální úklid dříve sdílených kopií. Chyby klienta se propagují.

**Návaznosti a ověření:** Přímá delegace na LabsApiClient.deleteDocument; konkrétní HTTP a transakční pravidla jsou v laboratorním API.
