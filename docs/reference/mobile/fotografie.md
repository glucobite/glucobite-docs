# Fotografické služby mobilu: úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/fotografie-mobil.md) · [Návod](../../uzivatel/fotografie.md)

Všech 68 symbolů čtyř modulů: místní fotografie, event cache, katalogové fronty a fotografie konzumací. 160 kontrol původních těl s výslovnými RAM náhradami. Nativní picker, dekódování, skutečné soubory, pluginy, SQL a HTTP nebyly vykonány.

## Modul `mobile/lib/core/services/food_photo_service.dart`

<a id="symbol-899888922f37476a"></a>
### `FoodPhotoService`

**ID:** `SYMBOL-899888922f37476a` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:8`

```dart
class FoodPhotoService
```

Spravuje místní fotografii katalogové předlohy.

**Vstupy, výsledek, účinky a meze:** Statické služby spojují soubor pod app_documents/food_photos a preferenci food_photo_<místní meals.id>. Nejde o sloupec Drift ani serverové ID. Přenos přidává samostatná MealCatalogPhotoSyncService; samotná kopie není synchronizace.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-319536fd881acad1"></a>
### `FoodPhotoService._`

**ID:** `SYMBOL-319536fd881acad1` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:17`

```dart
FoodPhotoService._()
```

Zabrání běžnému vytváření instancí úložiště.

**Vstupy, výsledek, účinky a meze:** Soukromý prázdný constructor, všechny operace jsou statické. Nevlastní lifecycle, zámek ani odběr účtu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-640c01d7cefd2125"></a>
### `FoodPhotoService._key`

**ID:** `SYMBOL-640c01d7cefd2125` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:25`

```dart
static String _key(int foodId)
```

Odvodí klíč preference podle místního ID předlohy.

**Vstupy, výsledek, účinky a meze:** Připojí int k food_photo_; kladnost ani vlastnictví nekontroluje. Klíč neobsahuje ID uživatele.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-065344dd923a8a4d"></a>
### `FoodPhotoService.getPhotoPath`

**ID:** `SYMBOL-065344dd923a8a4d` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:27`

```dart
static Future<String?> getPhotoPath(int foodId)
```

Vrátí mapovanou cestu, jestliže soubor existuje.

**Vstupy, výsledek, účinky a meze:** Chybějící/prázdná preference nebo chybějící soubor dává null. Chybějící soubor neodstraní staré mapování. Nezkoumá dekódovatelnost obrázku ani HTTP; výjimky preferencí/existsSync se šíří. Detail/katalog a výskyt řeší null nebo chybu každý jinak.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-34b44a71a3757e6c"></a>
### `FoodPhotoService.pickAndSave`

**ID:** `SYMBOL-34b44a71a3757e6c` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:38`

```dart
static Future<String?> pickAndSave({
    required int foodId,
    required ImageSource source,
  })
```

Vybere snímek a nahradí místní fotografii předlohy.

**Vstupy, výsledek, účinky a meze:** Povinné foodId a source kamera/galerie. ImagePicker požádá o maxWidth/maxHeight1280 a quality 85; při zrušení vrátí null bez mazání. Jinak připraví složku a jméno food_ID_časMillis s příponou vybrané cesty, smaže starý soubor, zkopíruje nový a uloží mapování. Po chybě se nevrací automaticky null: výjimky se šíří a starý obrázek už může chybět. False z preference ignoruje, dočasný picker soubor nemaže. Rozměry/dekódování zajišťuje plugin, ne vlastní kopie.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-3c2553360aa45699"></a>
### `FoodPhotoService.saveDownloaded`

**ID:** `SYMBOL-3c2553360aa45699` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:78`

```dart
static Future<String> saveDownloaded({
    required int foodId,
    required List<int> bytes,
  })
```

Uloží stažené bajty do stejného místa jako ručně vybranou fotografii.

**Vstupy, výsledek, účinky a meze:** Vstup místní foodId a bajty; vrací novou cestu food_ID_časMillis.webp. Nejprve smaže starý soubor, potom writeAsBytes(flush:true), následně preferenci. Nevaliduje formát, neprázdnost ani velikost bajtů. Výjimky se šíří; false zápisu preference se ignoruje. Časové jméno v milisekundách není samostatně zaručené UUID.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-ca9bcd1cc1d7ecfe"></a>
### `FoodPhotoService.removePhoto`

**ID:** `SYMBOL-ca9bcd1cc1d7ecfe` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:104`

```dart
static Future<void> removePhoto(int foodId)
```

Odstraní místní soubor a mapování předlohy.

**Vstupy, výsledek, účinky a meze:** Nejprve _deleteExisting, potom remove preference. Souborová chyba uvnitř helperu je pohlcena, takže soubor může zůstat bez mapování; chyba přístupu do prefs se šíří. Metoda sama neodstraňuje serverovou fotografii ani předlohu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-6933a4d5c4a7692a"></a>
### `FoodPhotoService.clearAll`

**ID:** `SYMBOL-6933a4d5c4a7692a` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:111`

```dart
static Future<void> clearAll()
```

Pokusí se vyčistit všechny místní katalogové fotografie.

**Vstupy, výsledek, účinky a meze:** V první nezávislé try fázi odstraní preference s prefixem, ve druhé celou složku food_photos rekurzivně. Chyba jednoho remove ukončí zbytek smyčky, ale druhá fáze pokračuje. False se ignoruje. Metoda nehlásí neúplný úklid, neruší zahájený picker/copy a sama nemaže odesílací fronty.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-c32a4a3e18da3f4b"></a>
### `FoodPhotoService.clearAll.@where:1`

**ID:** `SYMBOL-c32a4a3e18da3f4b` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:127`

```dart
(k)
```

Vybere mapování katalogových fotografií pro hromadný úklid.

**Vstupy, výsledek, účinky a meze:** Použije startsWith(food_photo_), takže vybere i jiný koncový text než číselné ID. Seznam klíčů zkopíruje před odstraňováním; jiné prefixy ponechá.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-312fc6d9b9919c0d"></a>
### `FoodPhotoService._deleteExisting`

**ID:** `SYMBOL-312fc6d9b9919c0d` · **Umístění:** `mobile/lib/core/services/food_photo_service.dart:147`

```dart
static Future<void> _deleteExisting(int foodId)
```

Pokusí se odstranit aktuálně mapovaný soubor.

**Vstupy, výsledek, účinky a meze:** Získání prefs a getString jsou mimo catch. Existenci/smazání neprázdné cesty zachytí a ignoruje. Mapování samo nemaže, což využívá výměna obrázku; při následném selhání kopie může preference ukazovat na odstraněný soubor.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/core/services/meal_event_photo_service.dart`

<a id="symbol-13d1a13218c6739e"></a>
### `MealEventPhotoService`

**ID:** `SYMBOL-13d1a13218c6739e` · **Umístění:** `mobile/lib/core/services/meal_event_photo_service.dart:11`

```dart
class MealEventPhotoService
```

Udržuje místní cache fotografií konkrétních konzumací.

**Vstupy, výsledek, účinky a meze:** Používá serverové ID meal_event, nikoli místní ID katalogu. Soubor v meal_event_photos a preference meal_event_photo_\<serverId>. Sync volá stažení při neprázdném photo_path; detail výskytu této cache dává přednost před současnou katalogovou fotografií.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-fe5139f222b05761"></a>
### `MealEventPhotoService._`

**ID:** `SYMBOL-fe5139f222b05761` · **Umístění:** `mobile/lib/core/services/meal_event_photo_service.dart:29`

```dart
MealEventPhotoService._()
```

Vymezí statické používání cache bez instancí.

**Vstupy, výsledek, účinky a meze:** Prázdný soukromý constructor. Žádná vnitřní správa generace účtu, TTL ani souběhových požadavků.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-0cc39fb0016a3a1f"></a>
### `MealEventPhotoService._key`

**ID:** `SYMBOL-0cc39fb0016a3a1f` · **Umístění:** `mobile/lib/core/services/meal_event_photo_service.dart:37`

```dart
static String _key(int serverEventId)
```

Odvodí preferenci jedné serverové konzumace.

**Vstupy, výsledek, účinky a meze:** Připojí serverEventId k meal_event_photo_. Nevaliduje kladnost ID a nepřidává účet; oddělení účtů závisí na okolním úklidu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-39697c7d4b728c2c"></a>
### `MealEventPhotoService.getPhotoPath`

**ID:** `SYMBOL-39697c7d4b728c2c` · **Umístění:** `mobile/lib/core/services/meal_event_photo_service.dart:39`

```dart
static Future<String?> getPhotoPath(int serverEventId)
```

Vyhledá již stažený existující soubor.

**Vstupy, výsledek, účinky a meze:** Null pro chybějící/prázdnou cestu nebo soubor. Bez stahování, opravy mapování, kontroly formátu či stáří. Přímo volaná metoda chyby prefs/souboru propouští; ensureCached ji teprve obaluje catch.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-e35a1a66ca353510"></a>
### `MealEventPhotoService.ensureCached`

**ID:** `SYMBOL-e35a1a66ca353510` · **Umístění:** `mobile/lib/core/services/meal_event_photo_service.dart:50`

```dart
static Future<String?> ensureCached({
    required int serverEventId,
    required Dio dio,
  })
```

Vrátí cache, nebo jednou stáhne dostupný serverový obrázek.

**Vstupy, výsledek, účinky a meze:** Nejprve getPhotoPath, existující cestu neobnovuje. Jinak GET /api/v1/meal-events/{id}/photo s responseType.bytes; pouze 200 a neprázdné bajty zapíše do event_ID.webp s flush a do prefs. Kteroukoli vyhozenou chybu loguje a vrátí null. Bajty sám nedekóduje/nelimituje a false preference ignoruje. Není zámek, TTL, ETag ani kontrola účtu po HTTP; pozdní odpověď může opět uložit cache po clearAll.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-4f6aebc5378c21ce"></a>
### `MealEventPhotoService.remove`

**ID:** `SYMBOL-4f6aebc5378c21ce` · **Umístění:** `mobile/lib/core/services/meal_event_photo_service.dart:91`

```dart
static Future<void> remove(int serverEventId)
```

Pokusí se odstranit jednu cache fotografii a její mapování.

**Vstupy, výsledek, účinky a meze:** Celý postup má jediný try: chyba mazání souboru přeskočí remove preference a pohltí se. Nevolá server DELETE. Při současném průzkumu nebyl v mobile/lib nalezen přímý volající této volitelné metody.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-d106408e6f14da0e"></a>
### `MealEventPhotoService.clearAll`

**ID:** `SYMBOL-d106408e6f14da0e` · **Umístění:** `mobile/lib/core/services/meal_event_photo_service.dart:106`

```dart
static Future<void> clearAll()
```

Pokusí se vyčistit mapování a adresář všech konzumací.

**Vstupy, výsledek, účinky a meze:** Dvě nezávislé fáze, jako katalogové clearAll; chyby loguje a nezablokují druhou fázi. Nemá návratový údaj o úplnosti. Nemění katalogové fotografie ani meal_event_pending_photo_v1 a neruší právě probíhající stažení.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-ad51d9407a81d933"></a>
### `MealEventPhotoService.clearAll.@where:1`

**ID:** `SYMBOL-ad51d9407a81d933` · **Umístění:** `mobile/lib/core/services/meal_event_photo_service.dart:122`

```dart
(k)
```

Vybere klíče cache událostí podle prefixu.

**Vstupy, výsledek, účinky a meze:** StartsWith(meal_event_photo_) nad kopií klíčů před mazáním. Prefix odesílací fronty meal_event_pending_photo_v1 této podmínce nevyhovuje.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/core/services/meal_catalog_photo_sync_service.dart`

<a id="symbol-7fd12ff32b3fa7ba"></a>
### `_Outcome`

**ID:** `SYMBOL-7fd12ff32b3fa7ba` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:13`

```dart
enum _Outcome
```

Určí, zda fotografický záměr katalogu skončil nebo má čekat.

**Vstupy, výsledek, účinky a meze:** Done znamená přijatý upload/delete, retry ponechání ve frontě a giveUp ukončení neproveditelného záměru. GiveUp nemění samotnou předlohu ani neznamená, že se serverová fotografie úspěšně změnila.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-23fcb6e6fe13725b"></a>
### `MealCatalogPhotoSyncService`

**ID:** `SYMBOL-23fcb6e6fe13725b` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:22`

```dart
class MealCatalogPhotoSyncService
```

Synchronizuje fotografie katalogových předloh.

**Vstupy, výsledek, účinky a meze:** Vlastní Dio, úložiště dvou front a adaptér místních obrázků. Služba zajišťuje registraci upload/delete, jednorázové doplnění starých fotografií a stažení chybějící cache. Fronty jsou mimo Drift. Metody zachycují chyby, nemají vlastní mutex, generační ochranu účtu ani perzistentní limit pokusů.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-2542cfa2821dcbc3"></a>
### `MealCatalogPhotoSyncService.new`

**ID:** `SYMBOL-2542cfa2821dcbc3` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:50`

```dart
MealCatalogPhotoSyncService({
    required Dio dio,
    MealCatalogPhotoQueueStore? queue,
    MealCatalogPhotoFiles? files,
  })  : _dio = dio,
        _queue = queue ?? SharedPrefsMealCatalogPhotoQueueStore(),
        _files = files ?? const FoodPhotoServiceFiles()
```

Propojí síť, frontu a souborový adaptér.

**Vstupy, výsledek, účinky a meze:** Dio povinné; výchozí úložiště SharedPrefsMealCatalogPhotoQueueStore a adaptér FoodPhotoServiceFiles. Volitelné implementace umožňují izolované testy. Constructor nic neodesílá ani nenačítá.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-d55c49a37cf73e4c"></a>
### `MealCatalogPhotoSyncService.registerPendingUpload`

**ID:** `SYMBOL-d55c49a37cf73e4c` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:68`

```dart
Future<void> registerPendingUpload({
    required int localMealId,
    required String path,
  })
```

Zapamatuje poslední požadovanou cestu obrázku předlohy.

**Vstupy, výsledek, účinky a meze:** LocalMealId je místní ID, path cesta již uloženého souboru. Načte frontu, přepíše uploads[id], odstraní stejné ID z deletes a uloží. Síť nevolá. Chybu pouze loguje; neověří existenci souboru ani úspěšnou persistenci potvrzenou bool.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-8062e927184e8f21"></a>
### `MealCatalogPhotoSyncService.registerPendingDelete`

**ID:** `SYMBOL-8062e927184e8f21` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:86`

```dart
Future<void> registerPendingDelete({required int localMealId})
```

Zařadí odstranění serverové fotografie katalogu.

**Vstupy, výsledek, účinky a meze:** LocalMealId odstraní z uploads a přidá do deletes, potom uloží celý stav. Místní obrázek tato metoda nemaže; UI jej odstraňuje před registrací. Chyby pohltí. Souběh s předchozím během není serializovaný.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-b6f1d0e144e0eeb5"></a>
### `MealCatalogPhotoSyncService.processPending`

**ID:** `SYMBOL-b6f1d0e144e0eeb5` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:101`

```dart
Future<int> processPending(MealDao dao)
```

Zpracuje odstraňování a odesílání katalogových fotografií.

**Vstupy, výsledek, účinky a meze:** Po načtení případně doplní staré fotografie. Nejprve deletes: chybějící předlohu zahodí, null serverId ponechá, retry ponechá, jiné výsledky vyřadí. Potom uploads: prázdná cesta, chybějící/neaktivní předloha či soubor záměr odstraní; null serverId čeká. Done započítá a vyřadí, giveUp jen vyřadí, retry ponechá. Uloží celou mapu; výjimku zachytí a vrátí dosavadní počet HTTP úspěchů. Počet nezahrnuje smazání ani potvrzení úklidu fronty. Staré uložené mapy mohou přepsat novější registraci.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-8879235d399b4271"></a>
### `MealCatalogPhotoSyncService._backfillExistingLocalPhotos`

**ID:** `SYMBOL-8879235d399b4271` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:164`

```dart
Future<void> _backfillExistingLocalPhotos(
    MealDao dao,
    MealCatalogPhotoQueue q,
  )
```

Jednorázově zařadí místní fotografie z doby před synchronizací.

**Vstupy, výsledek, účinky a meze:** Z DAO getAll projde aktivní předlohy, přeskočí již čekající upload/delete a doplní nalezenou cestu z adaptéru. Až dokončený průchod nastaví backfillDone a dirty. Chybu loguje, příznak zůstane false; dříve doplněná část mapy přitom může zůstat a být dále zpracována. Neukládá kopie souborů ani historické fotografie konzumací.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-c5cf11b9bf79fbc3"></a>
### `MealCatalogPhotoSyncService._uploadToServer`

**ID:** `SYMBOL-c5cf11b9bf79fbc3` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:188`

```dart
Future<_Outcome> _uploadToServer(int serverMealId, String path)
```

Zkusí jeden multipart POST katalogové fotografie.

**Vstupy, výsledek, účinky a meze:** ServerMealId a lokální path. Přečte délku; nad 10MiB→giveUp, přesně 10MiB prochází. Pole file s basename odešle na /api/v1/meals/{id}/photo.200/201→done, jiné normální statusy→retry. Dio 404/413/415→giveUp, ostatní chyby→retry. Přímé volání s chybějícím souborem tak může vrátit retry; processPending existenci kontroluje dříve.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-122cbdc8411b9485"></a>
### `MealCatalogPhotoSyncService._deleteOnServer`

**ID:** `SYMBOL-122cbdc8411b9485` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:223`

```dart
Future<_Outcome> _deleteOnServer(int serverMealId)
```

Zkusí jedno odstranění katalogové fotografie na serveru.

**Vstupy, výsledek, účinky a meze:** DELETE /api/v1/meals/{serverMealId}/photo.200/204→done, vyhozené Dio 404→giveUp, ostatní statusy/chyby→retry. Metoda sama nemění místní soubor ani frontu; rozhodnutí o vyřazení provádí processPending.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-8b8035f9076fb9eb"></a>
### `MealCatalogPhotoSyncService.ensureCached`

**ID:** `SYMBOL-8b8035f9076fb9eb` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:241`

```dart
Future<String?> ensureCached({
    required int localMealId,
    required int serverMealId,
  })
```

Stáhne chybějící místní fotografii katalogu.

**Vstupy, výsledek, účinky a meze:** LocalMealId určuje úložiště telefonu, serverMealId adresu GET. Existující cestu vrátí ještě před kontrolou fronty. Bez cache přeskočí čekající upload/delete; jinak vyžaduje 200 a neprázdné bajty a deleguje saveDownloaded. Chyby vrací jako null. Sama nekontroluje photo_path, stav předlohy ani účet: podmínku existence serverové fotografie vyhodnocuje volající pull. Nemá obnovu starší cache nebo invalidaci po smazání na serveru.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-b9b4e6ef30b82424"></a>
### `MealCatalogPhotoSyncService.clearAll`

**ID:** `SYMBOL-b9b4e6ef30b82424` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:277`

```dart
Future<void> clearAll()
```

Pokusí se zahodit fronty a příznak zpětného doplnění.

**Vstupy, výsledek, účinky a meze:** Deleguje queue.clear, chyby loguje. Obrázky neodstraňuje a neruší rozběhlý processPending/ensureCached. Pozdější zápis starého běhu může frontu nebo soubor obnovit; nejde o generační bariéru.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-2091d2f0f6462cc3"></a>
### `MealCatalogPhotoQueue`

**ID:** `SYMBOL-2091d2f0f6462cc3` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:292`

```dart
class MealCatalogPhotoQueue
```

Sdruží uploady, smazání a stav doplnění starých fotografií.

**Vstupy, výsledek, účinky a meze:** Uploads mapuje místní ID na cestu, deletes je množina místních ID, backfillDone dokončení jednorázového doplnění. Dirty je dočasný příznak nutnosti uložit backfill i při prázdných frontách, v JSON se neukládá.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-a8e404e094f6c204"></a>
### `MealCatalogPhotoQueue.new`

**ID:** `SYMBOL-a8e404e094f6c204` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:295`

```dart
MealCatalogPhotoQueue({
    Map<int, String>? uploads,
    Set<int>? deletes,
    this.backfillDone = false,
  })  : uploads = uploads ?? <int, String>{},
        deletes = deletes ?? <int>{}
```

Vytvoří měnitelný stav fotografických front.

**Vstupy, výsledek, účinky a meze:** Chybějící mapu/množinu vytvoří prázdnou, backfillDone výchozí false. Předané kolekce přebírá referencí bez kopie; změna zvenku mění tentýž stav.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-d36e6f3cc75c1286"></a>
### `MealCatalogPhotoQueue.toJson`

**ID:** `SYMBOL-d36e6f3cc75c1286` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:309`

```dart
Map<String, dynamic> toJson()
```

Serializuje přenosové záměry a backfill flag.

**Vstupy, výsledek, účinky a meze:** Uploads má textové klíče ID, deletes seznam int, backfill_done bool. Dirty vynechá. Neověřuje existenci cest ani vzájemný konflikt obou front.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-aab3c81881517afd"></a>
### `MealCatalogPhotoQueue.toJson.@map:1`

**ID:** `SYMBOL-aab3c81881517afd` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:310`

```dart
(k, v)
```

Převede klíče upload mapy do JSON tvaru.

**Vstupy, výsledek, účinky a meze:** ID převede toString, cestu zachová. Nekopíruje obsah souboru a nekóduje jej do JSON.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-6df73d6a0a943972"></a>
### `MealCatalogPhotoQueue.fromJson`

**ID:** `SYMBOL-6df73d6a0a943972` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:315`

```dart
static MealCatalogPhotoQueue fromJson(Object? raw)
```

Tolerantně načte stav katalogových fotografií.

**Vstupy, výsledek, účinky a meze:** Neobjekt vrátí prázdný stav. Upload ID načte int.tryParse(k.toString), přijme jen neprázdné textové cesty. Delete přijme pouze int a deduplikuje. Kladnost ID neověřuje, záporné procházejí. Backfill je true jen při hodnotě==true, text true nestačí. Dirty zůstává false.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-68a3c9d46f94258b"></a>
### `MealCatalogPhotoQueue.fromJson.@forEach:1`

**ID:** `SYMBOL-68a3c9d46f94258b` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:320`

```dart
(k, v)
```

Vybere použitelné páry z upload části JSON.

**Vstupy, výsledek, účinky a meze:** Zahodí neparsovatelný klíč, netextovou nebo prázdnou cestu. Nenulový int může být i0 či záporný; neověřuje cestu vůči adresáři aplikace.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-e913f485422e28bf"></a>
### `MealCatalogPhotoQueueStore`

**ID:** `SYMBOL-e913f485422e28bf` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:340`

```dart
class MealCatalogPhotoQueueStore
```

Vymezí persistence rozhraní fotografických záměrů.

**Vstupy, výsledek, účinky a meze:** Load/save/clear pro celý stav. Rozhraní nezaručuje atomické čtení-modifikaci-zápis, zamykání ani vlastnictví účtem.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-aea9b1057f83bd27"></a>
### `MealCatalogPhotoQueueStore.load`

**ID:** `SYMBOL-aea9b1057f83bd27` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:342`

```dart
Future<MealCatalogPhotoQueue> load()
```

Vyžádá celý současný stav front.

**Vstupy, výsledek, účinky a meze:** Bez argumentů, Future\<MealCatalogPhotoQueue>. Konkrétní implementace určuje chování poškozeného JSON a chyby pluginu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-5b06e43613f7c55c"></a>
### `MealCatalogPhotoQueueStore.save`

**ID:** `SYMBOL-5b06e43613f7c55c` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:343`

```dart
Future<void> save(MealCatalogPhotoQueue q)
```

Předá celý stav k nahrazení úložiště.

**Vstupy, výsledek, účinky a meze:** Vrací Future\<void>; není zde compare-and-swap ani návrat potvrzující počet uložených položek.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-3c3c3947c3d42e4b"></a>
### `MealCatalogPhotoQueueStore.clear`

**ID:** `SYMBOL-3c3c3947c3d42e4b` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:344`

```dart
Future<void> clear()
```

Požádá o odstranění persistence fronty.

**Vstupy, výsledek, účinky a meze:** Bez argumentů; abstraktní operace sama neruší jiné držitele dříve načteného stavu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-cafeb8d2042cea5f"></a>
### `SharedPrefsMealCatalogPhotoQueueStore`

**ID:** `SYMBOL-cafeb8d2042cea5f` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:347`

```dart
class SharedPrefsMealCatalogPhotoQueueStore
```

Uloží obě katalogové fronty pod jedním klíčem.

**Vstupy, výsledek, účinky a meze:** meal_catalog_photo_queue_v1 obsahuje JSON uploads/deletes/backfill_done. Klíč nemá ID účtu; explicitní úklid volá AuthRepositoryImpl přes službu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-423f4d6247ca1bfa"></a>
### `SharedPrefsMealCatalogPhotoQueueStore.load`

**ID:** `SYMBOL-423f4d6247ca1bfa` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:352`

```dart
Future<MealCatalogPhotoQueue> load()
```

Načte JSON nebo nový prázdný stav.

**Vstupy, výsledek, účinky a meze:** Chybějící/prázdný text→prázdno. JSON parsing a fromJson chyby se převádějí na prázdnou frontu. GetInstance/getString jsou před try, takže jejich chyba se může šířit službě. Poškozený obsah se tímto čtením sám nemaže.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-d08a85037438f41b"></a>
### `SharedPrefsMealCatalogPhotoQueueStore.save`

**ID:** `SYMBOL-d08a85037438f41b` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:364`

```dart
Future<void> save(MealCatalogPhotoQueue q)
```

Nahradí celou preferenci serializovaným stavem.

**Vstupy, výsledek, účinky a meze:** Používá setString i pro prázdné fronty, protože backfillDone je důležitý. Čeká na Future, ale ignoruje false. Vyhozená chyba se šíří nadřazené službě.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-d0f4a84bf1716481"></a>
### `SharedPrefsMealCatalogPhotoQueueStore.clear`

**ID:** `SYMBOL-d0f4a84bf1716481` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:370`

```dart
Future<void> clear()
```

Odstraní jediný klíč celé katalogové fronty.

**Vstupy, výsledek, účinky a meze:** Preference.remove ignoruje bool výsledek. Souborové mapy food_photo_ ani samotné obrázky nejsou součástí této operace.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-3d27add8b7a71f0a"></a>
### `InMemoryMealCatalogPhotoQueueStore`

**ID:** `SYMBOL-3d27add8b7a71f0a` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:377`

```dart
class InMemoryMealCatalogPhotoQueueStore
```

Poskytne izolovanou serializovanou frontu pro testy.

**Vstupy, výsledek, účinky a meze:** Ukládá JSON text v paměti místo živého pluginu. Tím odděluje dříve načtené kolekce od dalších load/save a umožňuje reprodukovat souběh starých snímků.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-6bc3adc9c10e1caa"></a>
### `InMemoryMealCatalogPhotoQueueStore.pendingUploads`

**ID:** `SYMBOL-6bc3adc9c10e1caa` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:382`

```dart
Map<int, String> get pendingUploads
```

Vrátí samostatný náhled čekajících uploadů.

**Vstupy, výsledek, účinky a meze:** Rozparsuje uložený JSON, nebo novou prázdnou mapu. Změna vrácené mapy sama nezapíše stav do úložiště.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-2376934603d20cb4"></a>
### `InMemoryMealCatalogPhotoQueueStore.pendingDeletes`

**ID:** `SYMBOL-2376934603d20cb4` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:386`

```dart
Set<int> get pendingDeletes
```

Vrátí samostatný náhled čekajících smazání.

**Vstupy, výsledek, účinky a meze:** Rozparsuje JSON nebo vytvoří prázdnou množinu. Getter je určen pro testování výsledku, ne jako přímá mutující fronta.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-7e9f58e943b4419c"></a>
### `InMemoryMealCatalogPhotoQueueStore.load`

**ID:** `SYMBOL-7e9f58e943b4419c` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:390`

```dart
Future<MealCatalogPhotoQueue> load()
```

Vytvoří nový stav z paměťového JSON.

**Vstupy, výsledek, účinky a meze:** Bez uloženého JSON vrací výchozí prázdnou frontu. Načtená mapa nesdílí identitu s předchozím save.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-11c71971ec644b66"></a>
### `InMemoryMealCatalogPhotoQueueStore.save`

**ID:** `SYMBOL-11c71971ec644b66` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:394`

```dart
Future<void> save(MealCatalogPhotoQueue q)
```

Zachytí předaný stav jako JSON text.

**Vstupy, výsledek, účinky a meze:** Pozdější změny q samy nepozmění uloženou podobu. Souborové ani systémové preference nevytváří.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-7f4d11ef84337e48"></a>
### `InMemoryMealCatalogPhotoQueueStore.clear`

**ID:** `SYMBOL-7f4d11ef84337e48` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:399`

```dart
Future<void> clear()
```

Zahodí paměťový JSON.

**Vstupy, výsledek, účinky a meze:** Další load vrací nové prázdné fronty a backfillDone=false. Žádná synchronizace s jinými rozběhlými Future.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-f6be571a2bfdcd32"></a>
### `MealCatalogPhotoFiles`

**ID:** `SYMBOL-f6be571a2bfdcd32` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:410`

```dart
class MealCatalogPhotoFiles
```

Oddělí přístup k místní fotografii od síťové fronty.

**Vstupy, výsledek, účinky a meze:** Nabízí lookup a uložení stažených bajtů podle místního ID. Nezajišťuje samotný upload, mazání nebo vlastnictví účtu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-5642223407167e59"></a>
### `MealCatalogPhotoFiles.getPhotoPath`

**ID:** `SYMBOL-5642223407167e59` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:411`

```dart
Future<String?> getPhotoPath(int localMealId)
```

Vyžádá existující cestu fotografie předlohy.

**Vstupy, výsledek, účinky a meze:** Vstup localMealId, výstup Future<String?>. Null značí absenci; chyby záleží na adaptéru a zachycuje je služba.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-e6e1616b4a8456cb"></a>
### `MealCatalogPhotoFiles.saveDownloaded`

**ID:** `SYMBOL-e6e1616b4a8456cb` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:412`

```dart
Future<String> saveDownloaded({required int foodId, required List<int> bytes})
```

Předá stažené bajty místnímu úložišti.

**Vstupy, výsledek, účinky a meze:** FoodId místní předlohy a List\<int>; vrací cestu. Rozhraní neurčuje dekódování, velikost ani atomickou výměnu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-2e0ddc78a281e74d"></a>
### `FoodPhotoServiceFiles`

**ID:** `SYMBOL-2e0ddc78a281e74d` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:415`

```dart
class FoodPhotoServiceFiles
```

Připojí frontu ke skutečnému úložišti katalogových fotografií.

**Vstupy, výsledek, účinky a meze:** Produkční adaptér deleguje dvě metody na FoodPhotoService. Netvoří další složku nebo druhý obrázek téže předlohy.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-be5bf7eafd337821"></a>
### `FoodPhotoServiceFiles.new`

**ID:** `SYMBOL-be5bf7eafd337821` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:417`

```dart
const FoodPhotoServiceFiles()
```

Vytvoří bezstavový produkční adaptér.

**Vstupy, výsledek, účinky a meze:** Const constructor bez argumentů a vlastních prostředků.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-d70a7c9f947a1de7"></a>
### `FoodPhotoServiceFiles.getPhotoPath`

**ID:** `SYMBOL-d70a7c9f947a1de7` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:419`

```dart
Future<String?> getPhotoPath(int localMealId)
```

Deleguje lookup místního katalogového obrázku.

**Vstupy, výsledek, účinky a meze:** Předá localMealId do FoodPhotoService.getPhotoPath. Nepřidává vlastní cache, filtr nebo catch.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-3bb0e83ac40378da"></a>
### `FoodPhotoServiceFiles.saveDownloaded`

**ID:** `SYMBOL-3bb0e83ac40378da` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:423`

```dart
Future<String> saveDownloaded({
    required int foodId,
    required List<int> bytes,
  })
```

Deleguje uložení staženého katalogového obrázku.

**Vstupy, výsledek, účinky a meze:** Předá foodId a bytes beze změny. Přebírá mazání předchozího souboru, časové jméno, mapování a chybové chování FoodPhotoService.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-e316847e48c382d1"></a>
### `InMemoryMealCatalogPhotoFiles`

**ID:** `SYMBOL-e316847e48c382d1` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:431`

```dart
class InMemoryMealCatalogPhotoFiles
```

Poskytne testovací mapu cest a určený adresář souborů.

**Vstupy, výsledek, účinky a meze:** Název InMemory označuje mapu paths, ale původní adaptér sám používá skutečné File.writeAsBytes. V dokumentačním nosiči jsou i tyto File operace výslovně nahrazené pamětí; nejde o vykonání fyzického IO.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-7935e097606ff8fb"></a>
### `InMemoryMealCatalogPhotoFiles.new`

**ID:** `SYMBOL-7935e097606ff8fb` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:433`

```dart
InMemoryMealCatalogPhotoFiles(this.dir)
```

Převezme testovací adresář.

**Vstupy, výsledek, účinky a meze:** Directory dir povinný; constructor jej nevytváří ani nečistí. Paths začíná prázdné.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-dadd91bb1328102a"></a>
### `InMemoryMealCatalogPhotoFiles.getPhotoPath`

**ID:** `SYMBOL-dadd91bb1328102a` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:438`

```dart
Future<String?> getPhotoPath(int localMealId)
```

Vyhledá testovací mapování a ověří soubor.

**Vstupy, výsledek, účinky a meze:** Neznámé ID nebo chybějící soubor→null. Chyby File.existsSync nejsou zachyceny v adaptéru.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-e2849032d92b63cb"></a>
### `InMemoryMealCatalogPhotoFiles.saveDownloaded`

**ID:** `SYMBOL-e2849032d92b63cb` · **Umístění:** `mobile/lib/core/services/meal_catalog_photo_sync_service.dart:445`

```dart
Future<String> saveDownloaded({
    required int foodId,
    required List<int> bytes,
  })
```

Zapíše testovací soubor pod stabilním názvem.

**Vstupy, výsledek, účinky a meze:** Do dir/food_ID.webp uloží bytes s flush, pak aktualizuje paths a vrátí cestu. Adresář nevytváří, nepoužívá prefs a předchozí mapovaný soubor explicitně neodstraňuje; jde o adaptér testů.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/core/services/meal_photo_upload_service.dart`

<a id="symbol-7e697306d9ee51f3"></a>
### `_PhotoUploadOutcome`

**ID:** `SYMBOL-7e697306d9ee51f3` · **Umístění:** `mobile/lib/core/services/meal_photo_upload_service.dart:13`

```dart
enum _PhotoUploadOutcome
```

Rozliší výsledek pokusu o nahrání fotografie konzumace.

**Vstupy, výsledek, účinky a meze:** Uploaded=HTTP200/201, retry=ponechat pro další sync, giveUp=ukončit tento záměr. GiveUp neznamená odstranění samotné konzumace a uploaded se počítá před potvrzením úklidu preference.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-b7b5b64a06b952f6"></a>
### `MealPhotoUploadService`

**ID:** `SYMBOL-b7b5b64a06b952f6` · **Umístění:** `mobile/lib/core/services/meal_photo_upload_service.dart:22`

```dart
class MealPhotoUploadService
```

Odesílá fotografie nově založených konzumací.

**Vstupy, výsledek, účinky a meze:** Vlastní Dio a preferenční JSON mapu localUuid události→cesta katalogové fotografie. Registrace probíhá po úspěchu push nového eventu; všechny stažené události se zpětně nefotografují. Fronta uchovává cestu, ne kopii snímku. Neobsahuje samostatný clearAll nebo vlastnické ID účtu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-6c1ae9e1a6b1721f"></a>
### `MealPhotoUploadService.new`

**ID:** `SYMBOL-6c1ae9e1a6b1721f` · **Umístění:** `mobile/lib/core/services/meal_photo_upload_service.dart:50`

```dart
MealPhotoUploadService({required Dio dio}) : _dio = dio
```

Převezme sdíleného HTTP klienta pro upload.

**Vstupy, výsledek, účinky a meze:** Dio povinné. Constructor sám preference nečte a nevytváří frontu ani synchronizační smyčku.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-20b21400a8342e6b"></a>
### `MealPhotoUploadService.registerPendingPhotoForMeal`

**ID:** `SYMBOL-20b21400a8342e6b` · **Umístění:** `mobile/lib/core/services/meal_photo_upload_service.dart:63`

```dart
Future<void> registerPendingPhotoForMeal({
    required String localUuid,
    required int catalogMealId,
  })
```

Zachytí současnou fotografickou cestu katalogu pro jednu událost.

**Vstupy, výsledek, účinky a meze:** LocalUuid identifikuje konzumaci, catalogMealId místní předlohu. Bez existující fotografie nic nezmění; stejný UUID/cesta jsou no-op. Jinak přepíše mapu v meal_event_pending_photo_v1. Chyby loguje/pohltí, false setString ignoruje. Soubor nekopíruje a nechrání před následnou výměnou nebo úklidem katalogové fotografie.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-b48f93320b9466a0"></a>
### `MealPhotoUploadService.uploadPending`

**ID:** `SYMBOL-b48f93320b9466a0` · **Umístění:** `mobile/lib/core/services/meal_photo_upload_service.dart:85`

```dart
Future<int> uploadPending(MealEventDao dao)
```

Zpracuje čekající fotografie událostí po jejich založení na serveru.

**Vstupy, výsledek, účinky a meze:** Načte celou mapu, projde kopii klíčů. Prázdná cesta, chybějící/smazaná událost nebo chybějící soubor záměr odstraní; null serverId ponechá. Uploaded odstraní a započítá, giveUp odstraní, retry ponechá. Změněnou mapu uloží, prázdnou preferenci odstraní. Celá metoda chyby pohltí a vrátí dosavadní počet HTTP úspěchů, nikoli potvrzení persistence. Starý snímek mapy může přepsat nové souběžné registrace; nemá vlastní zámek ani kontrolu generace účtu.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-d7dd3632060e3543"></a>
### `MealPhotoUploadService._uploadPhoto`

**ID:** `SYMBOL-d7dd3632060e3543` · **Umístění:** `mobile/lib/core/services/meal_photo_upload_service.dart:151`

```dart
Future<_PhotoUploadOutcome> _uploadPhoto({
    required int serverEventId,
    required String photoPath,
  })
```

Provede jeden multipart upload fotografie konzumace.

**Vstupy, výsledek, účinky a meze:** ServerEventId a photoPath. Chybějící soubor nebo velikost nad 10MiB→giveUp, přesně 10MiB se může odeslat. POST /api/v1/meal-events/{id}/photo s polem file a basename;200/201→uploaded. Vyhozený Dio 404/413/415→giveUp, ostatní výjimky→retry. Jiné nevyhozené statusy včetně 204/404→retry. Skutečné ověření formátu/dekódování patří serveru.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-2b1c46ea14f227ba"></a>
### `MealPhotoUploadService._readMap`

**ID:** `SYMBOL-2b1c46ea14f227ba` · **Umístění:** `mobile/lib/core/services/meal_photo_upload_service.dart:206`

```dart
Map<String, String> _readMap(SharedPreferences prefs)
```

Přečte tolerantní JSON mapu odesílacích záměrů.

**Vstupy, výsledek, účinky a meze:** Chybějící/prázdný/neplatný JSON či neobjekt→prázdná mapa. Klíče a hodnoty validní mapy převádí pomocí toString: null se stane textem null, čísla cestami z jejich textu. Samotné getString je před try a může vyhodit; veřejné metody to zachycují.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

<a id="symbol-4213dd7f145cfe1f"></a>
### `MealPhotoUploadService._readMap.@map:1`

**ID:** `SYMBOL-4213dd7f145cfe1f` · **Umístění:** `mobile/lib/core/services/meal_photo_upload_service.dart:214`

```dart
(k, v)
```

Převede každý pár dekódované mapy na textový pár.

**Vstupy, výsledek, účinky a meze:** ToString na klíči i hodnotě, bez validace UUID, absolutní cesty nebo neprázdnosti. Platnost záměru se dále ověřuje v uploadPending.

**Souvislosti:** [Fotografie mobilu](../../technika/fotografie-mobil.md), [serverové uložení](../../technika/soubory-a-fotografie.md), [výskyt jídla](../../technika/vyskyt-jidla.md), [návod](../../uzivatel/fotografie.md) a [platnost](../../zmeny/vydani.md).

