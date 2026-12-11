# Výběr JSON dokumentu na Androidu: úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/json-picker-android.md) · [Import katalogu](../../uzivatel/import-katalogu.md)

Všech 17 deklarací, skupin konstant a vlastních callbacků pluginu. Původní zdroj beze změny vykonán na JVM; 81 kontrol s náhradami Androidu a Flutteru. Nejde o sestavení APK ani průchod na telefonu.

## Modul `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt`

<a id="symbol-358485e252979cc8"></a>
### `JsonFilePickerPlugin`

**ID:** `SYMBOL-358485e252979cc8` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:39`

```kotlin
class JsonFilePickerPlugin : FlutterPlugin, ActivityAware, PluginRegistry.ActivityResultListener
```

Převádí jednorázový výběr dokumentu Androidu na odpověď pro import katalogu ve Flutteru.

**Vstupy, výsledek, účinky a meze:** Vlastní kanál, vazbu na Activity a jeden pending výsledek volby. Registruje jej MainActivity.configureFlutterEngine; Dart volá pickJson. Vrací bajty a název, nikoli cestu či validovaný katalog. Životní cyklus je rozdělen mezi engine a Activity; čtení drží vlastní result a původní Activity. Bez časového limitu, generačního zámku či rušení vláken.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026; soubor `JsonFilePickerPlugin.kt` je v 1.46.0+60, v 1.46.2+62 i na HEAD `c11ab06b7` shodný): Kanál umí i `saveJson`: `ulozitJson` otevře systémové uložení dokumentu (`ACTION_CREATE_DOCUMENT`, typ `application/json`, výchozí název `glucobite-neodeslane.json`) a bajty zapíše až `poUlozeni` po volbě cíle. Odmítá chybějící Activity, chybějící bajty, víc než `MAX_BYTES` a souběh s výběrem nebo jiným ukládáním. Obě metody zatím nemají vlastní identitu.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-4a259b624a3630c4"></a>
### `JsonFilePickerPlugin.Companion`

**ID:** `SYMBOL-4a259b624a3630c4` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:44`

```kotlin
companion object
```

Sdružuje identifikátory propojující kanál, systémový výsledek a limit přijatých dat.

**Vstupy, výsledek, účinky a meze:** CHANNEL=com.glucobite/json_file, REQUEST_CODE=0x4A53, REQUEST_CODE_SAVE=0x4A54 (saveJson), MAX_BYTES=1 048 576 bajtů, TAG=JsonFilePicker. Nemění stav. Limit patří přijatému obsahu; jeden čtecí blok má zvlášť 16 384 bajtů. Konstanty používají handler, onActivityResult a precist.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-d9ea32f84257fe22"></a>
### `JsonFilePickerPlugin.onAttachedToEngine`

**ID:** `SYMBOL-d9ea32f84257fe22` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:58`

```kotlin
override fun onAttachedToEngine(binding: FlutterPlugin.FlutterPluginBinding)
```

Připojí platformní kanál k messengeru Flutter enginu.

**Vstupy, výsledek, účinky a meze:** Vytvoří MethodChannel, připojí callback methodCall a uloží kanál. Ještě neotevírá výběr a nezískává Activity; ta přijde přes ActivityAware. Žádná vlastní obsluha chyby konstrukce kanálu.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-9849df1f033cd4e9"></a>
### `JsonFilePickerPlugin.onAttachedToEngine.methodCall`

**ID:** `SYMBOL-9849df1f033cd4e9` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:60`

```kotlin
setMethodCallHandler { call, result -> … }
```

Přijme žádost pickJson a otevře systémový výběr, pokud má Activity a jiný výběr nečeká.

**Vstupy, výsledek, účinky a meze:** Pořadí: `saveJson` → `ulozitJson(name, bytes, result)` a konec; neznámá metoda → notImplemented; nepřítomná Activity → NO_ACTIVITY; neprázdný pending nebo pendingSave → BUSY. Intent vytvoří callback intent. Před startActivityForResult uloží result do pending. Exception ze spuštění pending vyčistí, zapíše varování se zprávou a vrátí NO_PICKER. Jinak čeká na onActivityResult. Zámek končí převzetím výsledku volby, před čtením bajtů.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-97c9975bef2d88af"></a>
### `JsonFilePickerPlugin.onAttachedToEngine.intent`

**ID:** `SYMBOL-97c9975bef2d88af` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:78`

```kotlin
Intent(Intent.ACTION_OPEN_DOCUMENT).apply { … }
```

Připraví nabídku otevřitelných dokumentů pro jednorázové přečtení.

**Vstupy, výsledek, účinky a meze:** Přidá CATEGORY_OPENABLE, type */* a EXTRA_MIME_TYPES application/json, text/plain, application/octet-stream. Neověřuje příponu ani obsah. Nežádá trvalé oprávnění ani zápis do dokumentu. Výsledek použije handler startActivityForResult.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-3589bd30570b1795"></a>
### `JsonFilePickerPlugin.onDetachedFromEngine`

**ID:** `SYMBOL-3589bd30570b1795` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:98`

```kotlin
override fun onDetachedFromEngine(binding: FlutterPlugin.FlutterPluginBinding)
```

Odpojí příjem nových volání z enginu.

**Vstupy, výsledek, účinky a meze:** Nastaví handler kanálu na null a smaže channel. Neodstraňuje Activity listener, nedokončuje pending ani neruší čtení. Parametr binding se nepoužije. Opožděný callback může použít zachycený Result; skutečný odpojený Flutter engine nebyl testován.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-4ec31bd67b5426a9"></a>
### `JsonFilePickerPlugin.onAttachedToActivity`

**ID:** `SYMBOL-4ec31bd67b5426a9` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:103`

```kotlin
override fun onAttachedToActivity(binding: ActivityPluginBinding)
```

Převezme Activity a přihlásí se k jejím výsledkům výběru.

**Vstupy, výsledek, účinky a meze:** Uloží binding a zavolá addActivityResultListener(this). Bez návratové hodnoty; navazuje na startActivityForResult. Nemění pending, nemá ochranu proti opakovanému připojení bez odpojení; běžné pořadí řídí framework.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-8d56c4fddcdcf64b"></a>
### `JsonFilePickerPlugin.onDetachedFromActivityForConfigChanges`

**ID:** `SYMBOL-8d56c4fddcdcf64b` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:108`

```kotlin
override fun onDetachedFromActivityForConfigChanges() = onDetachedFromActivity()
```

Při změně konfigurace provede stejný úklid Activity jako běžné odpojení.

**Vstupy, výsledek, účinky a meze:** Přímo deleguje na onDetachedFromActivity: odstraní listener a vazbu, pending zůstane. Neoznamuje zrušení importu. Navazuje na onReattachedToActivityForConfigChanges.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-77cafe5e290a8766"></a>
### `JsonFilePickerPlugin.onReattachedToActivityForConfigChanges`

**ID:** `SYMBOL-77cafe5e290a8766` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:110`

```kotlin
override fun onReattachedToActivityForConfigChanges(binding: ActivityPluginBinding) = onAttachedToActivity(binding)
```

Při obnovení konfigurace znovu připojí Activity.

**Vstupy, výsledek, účinky a meze:** Deleguje binding metodě onAttachedToActivity. Zachovaný pending může přijmout pozdější výsledek. Nic znovu nespouští ani nečte; skutečné doručení Androidem závisí na jeho životním cyklu.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-0df9fe3bc8ac577d"></a>
### `JsonFilePickerPlugin.onDetachedFromActivity`

**ID:** `SYMBOL-0df9fe3bc8ac577d` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:113`

```kotlin
override fun onDetachedFromActivity()
```

Odstraní posluchače výsledků a uvolní vazbu na Activity.

**Vstupy, výsledek, účinky a meze:** Volá removeActivityResultListener při přítomném binding, potom activityBinding=null. Nevrátí chybu nebo null do pending. Pokud se výsledek již nedoručí, modul nemá jinou cestu dokončení čekání. Běžící vlákno má vlastní zachycenou Activity a pokračuje.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-b986611688909b59"></a>
### `JsonFilePickerPlugin.onActivityResult`

**ID:** `SYMBOL-b986611688909b59` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:195`

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?): Boolean
```

Rozliší výsledek vlastního výběru a zahájí čtení dokumentu.

**Vstupy, výsledek, účinky a meze:** `REQUEST_CODE_SAVE` předá `poUlozeni(resultCode, data)` a vrátí true; jiný cizí requestCode vrátí false. Vlastní bez pending vrátí true. Jinak zachytí result a hned smaže pending. Neúspěšný resultCode nebo chybějící URI → success(null); chybějící Activity → NO_ACTIVITY. Úspěch spustí nové Thread s backgroundRead a ihned vrátí true. Druhý pick může mezitím otevřít další výběr. Samotné spuštění Thread nemá catch.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-a76e5569ae8cb43d"></a>
### `JsonFilePickerPlugin.onActivityResult.backgroundRead`

**ID:** `SYMBOL-a76e5569ae8cb43d` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:213`

```kotlin
Thread { … }.start()
```

Přečte dokument mimo vlákno obsluhy výsledku výběru.

**Vstupy, výsledek, účinky a meze:** Zachytí Activity, URI a result. Volá precist; TooLarge předá jako interní hodnotu, ostatní Exception zapíše do varování a také předá jako hodnotu. Potom zachycené Activity zadá runOnUiThread. Nemá timeout, přerušení ani nové ověření attachmentu. Test používal skutečný JVM Thread; Android dispatch nahradila fronta.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-fc443da14ffc74ba"></a>
### `JsonFilePickerPlugin.onActivityResult.uiDelivery`

**ID:** `SYMBOL-fc443da14ffc74ba` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:222`

```kotlin
activity.runOnUiThread { … }
```

Převede výsledek čtení na platformní odpověď pro Dart.

**Vstupy, výsledek, účinky a meze:** TooLarge → TOO_LARGE bez detailů, ostatní Exception → READ_FAILED se zprávou, jiná hodnota → success(odpoved). Neukládá do DB, neporovnává aktuální Activity nebo engine s původním a nerozhoduje o pozdějším výběru.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-53a6b84194c28099"></a>
### `JsonFilePickerPlugin.TooLarge`

**ID:** `SYMBOL-53a6b84194c28099` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:233`

```kotlin
private class TooLarge : Exception()
```

Označuje překročení limitu bajtů při čtení.

**Vstupy, výsledek, účinky a meze:** Prázdný typ výjimky bez polí; vytváří jej precist při překročení MAX_BYTES. Background callback jej zachytí před obecnou Exception, aby Dart dostal TOO_LARGE. Neobsahuje precist; původní lexikální inventář chybně přiřadil helper této třídě.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-b98660f39c1593d7"></a>
### `JsonFilePickerPlugin.precist`

**ID:** `SYMBOL-b98660f39c1593d7` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:235`

```kotlin
private fun precist(activity: Activity, uri: Uri): Map<String, Any>
```

Získá zobrazovaný název a omezený obsah dokumentu.

**Vstupy, výsledek, účinky a meze:** Nejprve query pouze DISPLAY_NAME, s prázdným výchozím názvem; chybu query neobchází. Potom openInputStream, jeho null znamená IllegalStateException. Cursor i stream používají use, zavřou se i při výjimce uvnitř. Vrací mapOf(name nazev, bytes ByteArray). Neověřuje příponu, JSON ani znakovou sadu. Volá pouze backgroundRead.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-ea06729770f01c3e"></a>
### `JsonFilePickerPlugin.precist.displayName`

**ID:** `SYMBOL-ea06729770f01c3e` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:239`

```kotlin
query(…).use { c -> … }
```

Převezme zobrazovaný název z prvního řádku poskytovatele.

**Vstupy, výsledek, účinky a meze:** Null cursor nebo moveToFirst=false ponechá prázdný text; getString(0)==null také. Vrací Unit; nečte metadata velikosti. Exception při query či čtení názvu zastaví precist před streamem → READ_FAILED. Prázdný nebo jiný suffix přijme nativní vrstva; příponu kontroluje importní stránka.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

<a id="symbol-e5e381fb01da586b"></a>
### `JsonFilePickerPlugin.precist.bytes`

**ID:** `SYMBOL-e5e381fb01da586b` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/JsonFilePickerPlugin.kt:247`

```kotlin
stream.use { vstup -> … }
```

Načítá bajty do paměti a odmítne obsah nad 1 MiB.

**Vstupy, výsledek, účinky a meze:** ByteArrayOutputStream a blok16KiB; záporné read ukončí čtení, jinak přičte n. Při celkem > 1 048 576 vyhodí TooLarge před buf.write. Přesný limit i prázdný vstup přijme. Read=0 jen opakuje smyčku. Poskytovatel může vydat až 1MiB+16KiB, nadlimitní blok se však nezapíše do bufferu. toByteArray vytváří kopii; nejde o záruku maxima paměti procesu. Chyba čtení vede na READ_FAILED.

**Souvislosti:** [Životní cyklus a datový tok](../../technika/json-picker-android.md), [Dart obal a import](../../technika/import-katalogu-obrazovka.md) a [platnost vydání](../../zmeny/vydani.md).

