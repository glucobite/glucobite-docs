# NovoPen Android plugin — reference definic

[Reference](../README.md) · [Android most](../../technika/novopen-android-plugin.md) · [Vlastní session](novopen-session.md) · [Pravidla výsledku a zrušení](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result)

Individuální zdrojový výklad všech 28 položek aktuální přesné inventury `NovoPenPlugin.kt`, včetně 15 callbacků s pojmenovanou rolí. Samostatná nativní kontrola ani Android kanál se v tomto bloku nespouštěly. Případné odkazy na 53 JVM kontrol session jsou pouze rozsahem závislosti, bez nového započtení.

**Platnost:** 24. října 2026, source SHA-256 `5719f2687144736e1572ad617b6f87877111b74fae5e9225a15dad79458d58e4`. Karta [`NovoPenPlugin.startScan`](#symbol-e59f80652e599b95) je znovu přečtená 31. října 2026 nad revizí `1d4fc0e26` (source SHA-256 `f3ca24bc25c852bf49e8cc5f078c0df3423ca67accf862423708a098ad02d3cf`); tato změna je jen v repozitáři a [není ve vydaném APK](../../zmeny/vydani.md#run5-nenasazeno) 1.41.0+55. Ostatní karty popisují těla, která revize nezměnila; jejich čísla řádků za `startScan` jsou v současném zdroji o šest vyšší.

## Obsah

- [`NovoPenPlugin`](#symbol-a2c7abbbcd98d463).
- [`NovoPenPlugin.<init>`](#symbol-4eff84c8e1d8e612).
- [`@event:plugin.defaultReaderReleasedNoop`](#symbol-2026c65908fd2cbd).
- [`NovoPenPlugin.Companion`](#symbol-9812f09938643102).
- [`NovoPenPlugin.attachChannel`](#symbol-eab88005189614a6).
- [`NovoPenPlugin.handleMethodCall`](#symbol-d01d8c8b4028a127).
- [`NovoPenPlugin.startScan`](#symbol-e59f80652e599b95).
- [`@event:scan.loadWatermarkMap`](#symbol-fca0837e29af1a88).
- [`@event:scan.selectNumericWatermarkEntry`](#symbol-808cafb451146ed7).
- [`@event:scan.convertWatermarkNumber`](#symbol-d3421a1c8c323459).
- [`@event:scan.tagDiscovered`](#symbol-6f22f8bc9c96d7de).
- [`NovoPenPlugin.onTagDiscovered`](#symbol-6139f33882bccfbe).
- [`@event:scan.notifyTransferStarted`](#symbol-cdb16778fb894f56).
- [`@event:scan.cancellationRequested`](#symbol-6b8c5f316259b96a).
- [`@event:scan.finishOnUiThread`](#symbol-a428e4413593ba0b).
- [`NovoPenPlugin.deliver`](#symbol-0f778ea79a74ba92).
- [`@event:scan.serializeFailureLog`](#symbol-81ea1c7e667e2ac9).
- [`@event:scan.serializeSuccessEnvelope`](#symbol-39900caea6dbb2fc).
- [`@event:scan.serializeValidDoseArray`](#symbol-396dea9c58cb6c96).
- [`@event:scan.serializeValidDose`](#symbol-72b2729d719e9dec).
- [`@event:scan.serializeUnknownDoseArray`](#symbol-4952623c001f4895).
- [`@event:scan.serializeUnknownDose`](#symbol-f44dcdb3baa304f4).
- [`NovoPenPlugin.readLogMap`](#symbol-ac094cbe91d29135).
- [`NovoPenPlugin.stopScan`](#symbol-4572a63dff93b1a3).
- [`NovoPenPlugin.releaseReader`](#symbol-41d3c1dc99f0a87e).
- [`NovoPenPlugin.shortHash`](#symbol-346022ba07d05716).
- [`@event:privacy.formatDigestByte`](#symbol-d43c30fa5ec7eee8).
- [`NovoPenPlugin.cleanup`](#symbol-820959af8820d8ef).

<a id="symbol-a2c7abbbcd98d463"></a>
### `NovoPenPlugin`

**ID:** `SYMBOL-a2c7abbbcd98d463` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:29`.

```kotlin
class NovoPenPlugin(
    private val activity: Activity,
    /** Po skončení čtení: znovu zapnout pasivní odchyt NFC (M117) v MainActivity. */
    private val onReaderReleased: () -> Unit = {},
)
```

Spojí Flutter požadavek na čtení pera s reader mode Androidu a vlastní protokolovou session.

**Vstupy:** Activity a callback onReaderReleased, výchozí prázdný. Kanál se doplní attachChannel.

**Výsledek:** Výsledky metod startNovoPenScan/stopNovoPenScan a opačná událost onNovoPenTransferStarted.

**Postup a invarianty:** Drží jeden pendingResult, channel, readerModeOn, cancelRequested, sessionRunning a mapu watermarků. Nové čtení odmítne při pending nebo běžící session. Relaci předá NovoPenSession; po konci sestaví výsledek.

**Vedlejší účinky:** Povoluje a vypíná reader mode, otevře/zavře IsoDep, odesílá zprávy do Flutteru. Sama neukládá dávky ani účet do databáze.

**Chyby a zotavení:** Rozlišuje chybějící a vypnuté NFC (v současném kódu repozitáře), chybu inicializace, souběžný scan, zrušení, konec od pera a obecnou chybu. cleanup při zániku aktivity neodpovídá běžnému cancel.

**Volající a závislosti:** MainActivity.configureFlutterEngine vytváří plugin a předává metody kanálu; NovoPen6NfcDriver je Dart volající.

**Čas a souběh:** pendingResult/cancelRequested/sessionRunning/watermarks jsou volatile; samostatný atomický mutex nad kontrolou a změnou zde není. Běh a odpovědi mají různé callbackové kroky.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-4eff84c8e1d8e612"></a>
### `NovoPenPlugin.<init>`

**ID:** `SYMBOL-4eff84c8e1d8e612` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:29`.

```kotlin
(
    private val activity: Activity,
    /** Po skončení čtení: znovu zapnout pasivní odchyt NFC (M117) v MainActivity. */
    private val onReaderReleased: () -> Unit = {},
)
```

Vytvoří jeden most pro konkrétní Android aktivitu.

**Vstupy:** activity:Activity, onReaderReleased:()->Unit s výchozím no-op.

**Výsledek:** Instance s channel=null, pendingResult=null, readerModeOn=false, cancelRequested=false, sessionRunning=false a prázdnou mapou watermarků.

**Postup a invarianty:** Uchová aktivitu a callback; čtení ani reader mode samo nespustí.

**Vedlejší účinky:** Pouze alokace a přiřazení místního stavu.

**Chyby a zotavení:** Neověřuje předem dostupnost nebo zapnutí NFC.

**Volající a závislosti:** MainActivity.configureFlutterEngine předává callback obnovy pasivního NFC.

**Čas a souběh:** Životnost je svázaná s aktivitou; cleanup ji ukončuje bez vytvoření nové instance.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-2026c65908fd2cbd"></a>
### `@event:plugin.defaultReaderReleasedNoop`

**ID:** `SYMBOL-2026c65908fd2cbd` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:32`.

```kotlin
{ ... }
```

Výchozí callback při neuvedeném obnovení NFC nic neudělá.

**Vstupy:** Bez parametrů.

**Výsledek:** Unit bez účinku.

**Postup a invarianty:** Tělo je prázdné.

**Vedlejší účinky:** Pouze lokální čtení, převod nebo výchozí no-op; bez přímého NFC přenosu.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** Konstruktor; releaseReader pokud nebyl předán vlastní callback.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-9812f09938643102"></a>
### `NovoPenPlugin.Companion`

**ID:** `SYMBOL-9812f09938643102` · **Druh:** `KtObjectDeclaration` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:35`.

```kotlin
companion object
```

Sdružuje název kanálu a pevné transportní/diagnostické konstanty.

**Vstupy:** CHANNEL=com.glucobite/novopen, TAG=NovoPenPlugin, ISO_DEP_TIMEOUT_MS=1000.

**Výsledek:** Konstanty používané registrací, logováním a otevřením IsoDep.

**Postup a invarianty:** Timeout 1000 ms se nastaví na konkrétní IsoDep po connect. Je to mez transceive, ne limit celé relace.

**Vedlejší účinky:** Samotný objekt nekomunikuje ani nezapisuje data.

**Chyby a zotavení:** Neobsahuje kontrolu úplnosti paměti nebo léčebné platnosti.

**Volající a závislosti:** MainActivity a onTagDiscovered.

**Čas a souběh:** Pevná hodnota této implementace, nikoli uživatelské nastavení.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-eab88005189614a6"></a>
### `NovoPenPlugin.attachChannel`

**ID:** `SYMBOL-eab88005189614a6` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:51`.

```kotlin
fun attachChannel(channel: MethodChannel)
```

Uloží kanál pro pozdější oznámení začátku přenosu.

**Vstupy:** MethodChannel vytvořený nad messengerem Flutter engine.

**Výsledek:** Unit; channel je nahrazen předanou referencí.

**Postup a invarianty:** Přiřadí this.channel. Samotný handler metod registruje MainActivity, ne tento helper.

**Vedlejší účinky:** Změna místního odkazu, bez NFC nebo DB.

**Chyby a zotavení:** Nemá vlastní catch ani kontrolu původního kanálu.

**Volající a závislosti:** MainActivity.configureFlutterEngine po vytvoření MethodChannel.

**Čas a souběh:** Před očekávanými událostmi přenosu; nepoužívá vlastní synchronizaci.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-d01d8c8b4028a127"></a>
### `NovoPenPlugin.handleMethodCall`

**ID:** `SYMBOL-d01d8c8b4028a127` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:55`.

```kotlin
fun handleMethodCall(call: MethodCall, result: MethodChannel.Result)
```

Rozdělí příchozí metodu kanálu na start nebo stop čtení.

**Vstupy:** MethodCall a MethodChannel.Result.

**Výsledek:** Delegovaná odpověď start/stop; jinak notImplemented.

**Postup a invarianty:** Přesné názvy startNovoPenScan→startScan, stopNovoPenScan→stopScan; ostatní nemají tuto obsluhu.

**Vedlejší účinky:** Účinky delegovaných metod; sama nepřevádí JSON nebo dávky.

**Chyby a zotavení:** Nemá společný try/catch nad všemi voláními.

**Volající a závislosti:** Handler MethodChannel registrovaný v MainActivity.

**Čas a souběh:** Odpověď start může zůstat uložená do pozdějšího NFC callbacku.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-e59f80652e599b95"></a>
### `NovoPenPlugin.startScan`

**ID:** `SYMBOL-e59f80652e599b95` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:63`.

```kotlin
private fun startScan(call: MethodCall, result: MethodChannel.Result)
```

Zahájí čekání na přiložení pera a uchová jednu budoucí odpověď Flutteru.

**Vstupy:** call.argument watermarks: mapa série→Number; result příchozího startu.

**Výsledek:** Při chybě okamžitý error `ALREADY_SCANNING`, `NFC_UNAVAILABLE`, `NFC_DISABLED` nebo `INIT_ERROR`; jinak zůstane pendingResult a odpověď přijde později.

**Postup a invarianty:** Při pendingResult nebo sessionRunning vrátí ALREADY_SCANNING. Z mapy ponechá numerické hodnoty jako Long a uloží je do `watermarks` ještě před kontrolou NFC. Bez adaptéru vrátí `NFC_UNAVAILABLE` („NFC not available“), při vypnutém NFC (`isEnabled` je false) `NFC_DISABLED` („NFC is turned off“); v obou případech nevznikne pending a reader mode se nespustí. Teprve potom pending=result,cancel=false a enableReaderMode s NFC_A|NFC_V|SKIP_NDEF_CHECK. readerModeOn=true nastaví po návratu volání. Do revize `1d4fc0e26`, tedy i v APK 1.41.0+55, vracel chybějící adaptér `INIT_ERROR` se stejnou zprávou a zapnutí NFC se nekontrolovalo.

**Vedlejší účinky:** Mění watermarky/pending/cancel/readerMode a žádá Android o NFC čtení. Při `NFC_UNAVAILABLE` a `NFC_DISABLED` změní jen watermarky. Nevytváří záznamy inzulinu.

**Chyby a zotavení:** Exception při enableReaderMode vymaže pending a vrátí `INIT_ERROR` (text výjimky, jinak „Failed to initialize NFC“). Tato catch sama nevolá releaseReader. Kontrola `isEnabled` popisuje jen stav při startu: vypnutí NFC až během čekání ani další systémová oprávnění nezachytí. České texty kódů vybírá [`textChybyNfcPera`](../mobile/pero-texty.md#symbol-e7bf6070694e28cf).

**Volající a závislosti:** handleMethodCall pro startNovoPenScan; callback scan.tagDiscovered.

**Čas a souběh:** Kontrola obsazenosti a přiřazení nejsou samostatná atomická operace. Není zde vlastní timeout čekání; uživatelský panel má oddělené řízení. Chybějící nebo vypnuté NFC ukončí start okamžitě, takže se na limit panelu nečeká. Tělo znovu přečteno 31. 10. 2026 (řádky 63–111).

**Pravidla:** [`CALC-NOVOPEN-ANDROID-CANCEL`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-cancel).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-fca0837e29af1a88"></a>
### `@event:scan.loadWatermarkMap`

**ID:** `SYMBOL-fca0837e29af1a88` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:72`.

```kotlin
{ ... }
```

Sestaví novou mapu numerických watermarků před startem.

**Vstupy:** call.argument watermarks, chybějící→prázdná mapa.

**Výsledek:** Map<String,Long>.

**Postup a invarianty:** mapNotNull nad položkami a výsledné toMap. Není zde rozsahová nebo časová validace.

**Vedlejší účinky:** Pouze lokální čtení, převod nebo výchozí no-op; bez přímého NFC přenosu.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** startScan před získáním adaptéru.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-808cafb451146ed7"></a>
### `@event:scan.selectNumericWatermarkEntry`

**ID:** `SYMBOL-808cafb451146ed7` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:74`.

```kotlin
(serial, value) ->
```

Ponechá z mapy jen hodnoty typu Number.

**Vstupy:** Dvojice serial,value z příchozí mapy.

**Výsledek:** Pár serial→Long nebo null.

**Postup a invarianty:** Bezpečný cast Number; nečíselné položky mapNotNull vyřadí.

**Vedlejší účinky:** Pouze lokální čtení, převod nebo výchozí no-op; bez přímého NFC přenosu.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** scan.loadWatermarkMap.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-d3421a1c8c323459"></a>
### `@event:scan.convertWatermarkNumber`

**ID:** `SYMBOL-d3421a1c8c323459` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:75`.

```kotlin
{ ... }
```

Převede přijaté číslo na dlouhý celočíselný watermark.

**Vstupy:** Number a uzavřený serial.

**Výsledek:** serial to value.toLong().

**Postup a invarianty:** Žádné dodatečné ověření, zda je číslo rozumným epochovým časem.

**Vedlejší účinky:** Pouze lokální čtení, převod nebo výchozí no-op; bez přímého NFC přenosu.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** scan.selectNumericWatermarkEntry po úspěšném castu.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-6f22f8bc9c96d7de"></a>
### `@event:scan.tagDiscovered`

**ID:** `SYMBOL-6f22f8bc9c96d7de` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:100`.

```kotlin
tag ->
```

Předá objevený tag vlastní obsluze čtení.

**Vstupy:** Tag z enableReaderMode.

**Výsledek:** Unit; delegace do onTagDiscovered.

**Postup a invarianty:** Tělo přidává pouze delegaci.

**Vedlejší účinky:** Účinky delegované onTagDiscovered včetně NFC čtení.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** startScan registrace reader mode.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-6139f33882bccfbe"></a>
### `NovoPenPlugin.onTagDiscovered`

**ID:** `SYMBOL-6139f33882bccfbe` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:114`.

```kotlin
private fun onTagDiscovered(tag: Tag)
```

Přečte jeden objevený tag pomocí vlastní session a dokončení naplánuje do UI.

**Vstupy:** Tag z reader mode, pendingResult, cancel flag a současná mapa watermarků.

**Výsledek:** Následný deliver s Result nebo failure; bez pending nebo při běžící session okamžitě skončí.

**Postup a invarianty:** sessionRunning=true; oznámí transferStarted přes UI. Otevře IsoDep, nastaví 1000 ms, spustí NovoPenSession s NfcDataReader, watermark callbackem a cancel probe. IsoDep zavře v finally. Potom UI krok nastaví sessionRunning=false, uvolní reader a zavolá deliver.

**Vedlejší účinky:** Skutečná NFC komunikace v runtime, místní stav a platformní zprávy. V tomto dokumentačním bloku se funkce nespouštěla.

**Chyby a zotavení:** Null IsoDep vede k IllegalStateException; Exception zachytí do failure. Chybu close pohltí. Událost transferStarted je odeslána před kontrolou IsoDep a identifikací konkrétního pera.

**Volající a závislosti:** scan.tagDiscovered z enableReaderMode; NovoPenSession, NovoPenStop, NfcDataReader a runOnUiThread.

**Čas a souběh:** Relace je synchronní uvnitř NFC callbacku. UI událost a konečné doručení jsou odděleně plánované. Jde o zdrojový popis, bez nativně změřeného časování.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-RESULT`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result), [`CALC-NOVOPEN-ANDROID-CANCEL`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-cancel).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-cdb16778fb894f56"></a>
### `@event:scan.notifyTransferStarted`

**ID:** `SYMBOL-cdb16778fb894f56` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:117`.

```kotlin
{ ... }
```

Oznámí Flutteru, že nativní callback převzal tag.

**Vstupy:** Volitelný channel.

**Výsledek:** invokeMethod onNovoPenTransferStarted s null argumentem.

**Postup a invarianty:** Exception oznámení pohltí. Událost předchází ověření IsoDep i skutečné série pera.

**Vedlejší účinky:** Odeslání události do Flutteru; Exception je zde výslovně pohlcená.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** onTagDiscovered přes activity.runOnUiThread.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-6b8c5f316259b96a"></a>
### `@event:scan.cancellationRequested`

**ID:** `SYMBOL-6b8c5f316259b96a` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:134`.

```kotlin
{ ... }
```

Zpřístupní session aktuální příznak zrušení.

**Vstupy:** Volatile cancelRequested.

**Výsledek:** Boolean bez změny stavu.

**Postup a invarianty:** Čte flag při jednotlivých kontrolách session.

**Vedlejší účinky:** Pouze lokální čtení, převod nebo výchozí no-op; bez přímého NFC přenosu.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** Konstruktor NovoPenSession v onTagDiscovered.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-CANCEL`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-cancel).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-a428e4413593ba0b"></a>
### `@event:scan.finishOnUiThread`

**ID:** `SYMBOL-a428e4413593ba0b` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:148`.

```kotlin
{ ... }
```

Vrátí dokončení relace do stavu pluginu a vyřídí původní start.

**Vstupy:** Uzavřený finalOutcome/finalFailure.

**Výsledek:** sessionRunning=false,releaseReader,deliver v tomto pořadí.

**Postup a invarianty:** Pokud pending zmizel při cleanup, deliver pouze zaloguje chybějící odpověď.

**Vedlejší účinky:** Mění sessionRunning, uvolňuje NFC a doručuje platformní odpověď.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** onTagDiscovered po finallyclose IsoDep.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-CANCEL`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-cancel).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-0f778ea79a74ba92"></a>
### `NovoPenPlugin.deliver`

**ID:** `SYMBOL-0f778ea79a74ba92` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:155`.

```kotlin
private fun deliver(outcome: NovoPenSession.Result?, failure: Exception?)
```

Dokončí čekající start chybou nebo JSON výsledkem známých a neznámých velikostí.

**Vstupy:** outcome:Result? a failure:Exception?, aktuální pendingResult.

**Výsledek:** pr.error nebo pr.success(JSON string); bez pending pouze warning a návrat.

**Postup a invarianty:** Nejprve převezme pending a vymaže ho. Při outcome==null nebo !isSuccess vybere failure před outcome.error, diagnostiku a kód SCAN_CANCELLED/PEN_ENDED/SCAN_ERROR. Při úspěchu vytvoří model/serial/start_time,doses,unknown_doses a read_log. Validní záznamy mají units, nevalidní jen čas a sérii.

**Vedlejší účinky:** Jedna platformní odpověď a případné logování. Žádný DB import ani serverová synchronizace.

**Chyby a zotavení:** Při selhání relace nepředá částečné records k importu. Sestavení JSON a konečné success/error nemají další vlastní vnější catch. isSuccess není dodatečná záruka COMPLETE nebo potvrzeného release.

**Volající a závislosti:** Konečný UI callback onTagDiscovered; Result.isSuccess,PenRecord.isValid/units,readLogMap a JSON objekty.

**Čas a souběh:** pending se vymaže před tvorbou odpovědi; cleanup ho mohl mezitím zahodit. Počet vyřízených odpovědí není transakcí přes následný Dart import.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-RESULT`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result), [`CALC-NOVOPEN-RECORD-VALIDITY`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity), [`CALC-NOVOPEN-DOSE-UNITS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-dose-units).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-81ea1c7e667e2ac9"></a>
### `@event:scan.serializeFailureLog`

**ID:** `SYMBOL-81ea1c7e667e2ac9` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:164`.

```kotlin
{ ... }
```

Převede dostupný chybový outcome na strukturovanou diagnostiku.

**Vstupy:** Nenulový outcome uvnitř let.

**Výsledek:** readLogMap(outcome).

**Postup a invarianty:** Když outcome chybí, použije se samostatná fallback mapa, nikoli tento callback.

**Vedlejší účinky:** Sestavení mapy nebo JSON v paměti, bez DB nebo synchronizace.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** deliver chybová větev.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-RESULT`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-39900caea6dbb2fc"></a>
### `@event:scan.serializeSuccessEnvelope`

**ID:** `SYMBOL-39900caea6dbb2fc` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:185`.

```kotlin
{ ... }
```

Sestaví kořenový JSON úspěšného nativního výsledku.

**Vstupy:** Outcome,serial,model a seznam records.

**Výsledek:** JSONObject s doses,unknown_doses,read_log a metadaty.

**Postup a invarianty:** Uchová validní a nevalidní záznamy odděleně; žádný DB commit.

**Vedlejší účinky:** Sestavení mapy nebo JSON v paměti, bez DB nebo synchronizace.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** deliver success větev přes JSONObject.apply.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-RESULT`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-396dea9c58cb6c96"></a>
### `@event:scan.serializeValidDoseArray`

**ID:** `SYMBOL-396dea9c58cb6c96` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:189`.

```kotlin
{ ... }
```

Vytvoří pole záznamů se známou velikostí.

**Vstupy:** Outcome.records.

**Výsledek:** JSONArray pouze isValid položek.

**Postup a invarianty:** Nevalidní record přeskočí, platný předá vlastnímu JSON callbacku.

**Vedlejší účinky:** Sestavení mapy nebo JSON v paměti, bez DB nebo synchronizace.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** Kořen úspěšného JSON, pole doses.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-RESULT`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-72b2729d719e9dec"></a>
### `@event:scan.serializeValidDose`

**ID:** `SYMBOL-72b2729d719e9dec` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:193`.

```kotlin
{ ... }
```

Zapíše jednu známou velikost a její metadata do JSON.

**Vstupy:** Validní record,serial,outcome.startTime.

**Výsledek:** timestamp_ms,units,pen_serial,raw_dose_time,raw_start_time.

**Postup a invarianty:** Čas kopíruje z timeMs, units z getteru; raw_start_time je samostatná knihovní hodnota MDS.

**Vedlejší účinky:** Sestavení mapy nebo JSON v paměti, bez DB nebo synchronizace.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** scan.serializeValidDoseArray po kontrole isValid.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-RESULT`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-4952623c001f4895"></a>
### `@event:scan.serializeUnknownDoseArray`

**ID:** `SYMBOL-4952623c001f4895` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:204`.

```kotlin
{ ... }
```

Vytvoří oddělené pole záznamů bez platně známého množství.

**Vstupy:** Outcome.records.

**Výsledek:** JSONArray pouze !isValid položek.

**Postup a invarianty:** Platný record přeskočí; nevalidní předá vlastnímu JSON callbacku.

**Vedlejší účinky:** Sestavení mapy nebo JSON v paměti, bez DB nebo synchronizace.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** Kořen úspěšného JSON, pole unknown_doses.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-RESULT`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-f44dcdb3baa304f4"></a>
### `@event:scan.serializeUnknownDose`

**ID:** `SYMBOL-f44dcdb3baa304f4` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:207`.

```kotlin
{ ... }
```

Zachová čas a sérii neúplného záznamu bez dosazených jednotek.

**Vstupy:** Nevalidní record a serial.

**Výsledek:** timestamp_ms a pen_serial.

**Postup a invarianty:** Nevkládá units ani nulu.

**Vedlejší účinky:** Sestavení mapy nebo JSON v paměti, bez DB nebo synchronizace.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** scan.serializeUnknownDoseArray.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-RESULT`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-ac094cbe91d29135"></a>
### `NovoPenPlugin.readLogMap`

**ID:** `SYMBOL-ac094cbe91d29135` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:219`.

```kotlin
private fun readLogMap(outcome: NovoPenSession.Result): Map<String, Any?>
```

Převede diagnostiku relace na strukturovanou mapu pro Dart.

**Vstupy:** Result se živým Stats a volitelným modelem pera.

**Výsledek:** Mapa phase/end_reason/exchanges/transceives/batches/duration_ms/valid_count/unknown_count/exponent_anomalies/non_ok_status/release a error_class/model.

**Postup a invarianty:** Fázi převede na lowercase, důvod na wire. Přenese počty a jednotlivé booleovské markery uvolnění. Nevkládá units, jednotlivé časy dávek ani plný serial.

**Vedlejší účinky:** Pouze sestavení mapy v paměti; trvalý log ukládá až Dart.

**Chyby a zotavení:** Nenulové valid_count v chybové relaci nedokládá import. Pole se čtou přímo z mutable Stats, nejde o samostatný hluboký snapshot.

**Volající a závislosti:** deliver při úspěchu i při chybovém outcome.

**Čas a souběh:** Po skončení session; doba a markery zachovávají omezení původních statistik.

**Pravidla:** [`CALC-NOVOPEN-READ-COUNTERS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters), [`CALC-NOVOPEN-ANDROID-RESULT`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-4572a63dff93b1a3"></a>
### `NovoPenPlugin.stopScan`

**ID:** `SYMBOL-4572a63dff93b1a3` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:242`.

```kotlin
private fun stopScan(result: MethodChannel.Result)
```

Požádá aktivní relaci o kooperativní zrušení nebo ukončí dosud čekající scan.

**Vstupy:** Result samostatného stop volání; sessionRunning,readerModeOn a pendingResult.

**Výsledek:** stop.success(null); původní start se buď dokončí později, nebo hned chybou SCAN_CANCELLED.

**Postup a invarianty:** Při sessionRunning jen cancelRequested=true a úspěšná odpověď stopu. Jinak releaseReader, převzetí a vymazání pending, pr.errorSCAN_CANCELLED, pak stop.success.

**Vedlejší účinky:** Nastavení cancel nebo vypnutí aktivního reader mode a obnova pasivního odchytu; žádný výmaz dávek.

**Chyby a zotavení:** Neznamená okamžité dokončení původní session. Konkrétní release a odpověď původního startu přijdou v jeho řídicím toku.

**Volající a závislosti:** handleMethodCall pro stopNovoPenScan, Dart cancelScan.

**Čas a souběh:** Session si požadavek všimne v určených kontrolních místech; transceive zde násilně nepřeruší.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-CANCEL`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-cancel).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-41d3c1dc99f0a87e"></a>
### `NovoPenPlugin.releaseReader`

**ID:** `SYMBOL-41d3c1dc99f0a87e` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:260`.

```kotlin
private fun releaseReader()
```

Uvolní aktivní reader mode a zkusí vrátit pasivní NFC odchyt.

**Vstupy:** readerModeOn, Activity a callback onReaderReleased.

**Výsledek:** Unit; příznak readerModeOn se nastaví false.

**Postup a invarianty:** Při true zkusí disableReaderMode, chybu pohltí a flag vymaže. Potom zavolá onReaderReleased i tehdy, když flag už byl false.

**Vedlejší účinky:** Může změnit režim NFC a přes callback znovu zapnout pasivní odchyt.

**Chyby a zotavení:** Výjimka obnovení je pouze zalogovaná. false flag není průkazem fyzického stavu adaptéru po chybě.

**Volající a závislosti:** Konec onTagDiscovered a stopScan bez aktivní session; callback v MainActivity.

**Čas a souběh:** Proběhne před deliver při běžném konci. Nejde o potvrzení uložení dat.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-CANCEL`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-cancel).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-346022ba07d05716"></a>
### `NovoPenPlugin.shortHash`

**ID:** `SYMBOL-346022ba07d05716` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:277`.

```kotlin
private fun shortHash(serial: String?): String
```

Vytvoří krátký diagnostický otisk série pera pro debug zprávu.

**Vstupy:** serial:String?, UTF-8 vstup SHA-256.

**Výsledek:** none pro null/prázdný, jinak prvních 8 hex znaků; err při Exception.

**Postup a invarianty:** Spočte SHA256, každý digest bajt formátuje jako dva hex znaky a vezme 8 znaků.

**Vedlejší účinky:** Pouze výpočet v paměti, samotný helper neloguje.

**Chyby a zotavení:** Chybu výpočtu mění na err. Zkrácený otisk může kolidovat a není samostatným důkazem anonymity nebo jednoznačné identity.

**Volající a závislosti:** deliver pouze v debug větvi logování úspěchu; callback privacy.formatDigestByte.

**Čas a souběh:** Deterministický pro stejný serial, bez vlastního ukládání nebo rotace.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-d43c30fa5ec7eee8"></a>
### `@event:privacy.formatDigestByte`

**ID:** `SYMBOL-d43c30fa5ec7eee8` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:282`.

```kotlin
{ ... }
```

Formátuje jeden digest bajt jako dvě hex číslice.

**Vstupy:** Byte digestu.

**Výsledek:** %02x z it.toInt()&0xFF.

**Postup a invarianty:** Maska odstraní znaménkové rozšíření; zkrácení celé hodnoty provádí až shortHash.

**Vedlejší účinky:** Pouze lokální čtení, převod nebo výchozí no-op; bez přímého NFC přenosu.

**Chyby a zotavení:** Chyby se řídí popsaným nadřazeným handlerem; vlastní catch existuje jen tam, kde je výslovně uveden.

**Volající a závislosti:** shortHash při joinToString digestu.

**Čas a souběh:** Identita je konkrétní pojmenovaná role podle aktuálního těla a registrace; řádek je pouze důkaz snímku.

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).


<a id="symbol-820959af8820d8ef"></a>
### `NovoPenPlugin.cleanup`

**ID:** `SYMBOL-820959af8820d8ef` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenPlugin.kt:288`.

```kotlin
fun cleanup()
```

Ukončí vlastnictví reader mode při zániku aktivity a zahodí čekající nativní odpověď.

**Vstupy:** Aktuální cancelRequested,readerModeOn,pendingResult a Activity.

**Výsledek:** Unit; cancel=true,readerModeOn=false,pendingResult=null.

**Postup a invarianty:** Nastaví cancel, při zapnutém flagu zkusí disableReaderMode a flag vymaže. Pending zahodí bez error nebo success. Nepoužívá releaseReader a callback obnovy pasivního režimu zde nevolá.

**Vedlejší účinky:** Může vypnout NFC i při aktivní relaci; neukládá ani nemaže již importované dávky.

**Chyby a zotavení:** Exception disable pohltí. Původní start nemusí tímto helperem dostat odpověď; tato cesta neslibuje stejné hladké uvolnění jako stopScan.

**Volající a závislosti:** MainActivity.onDestroy.

**Čas a souběh:** Životní cyklus aktivity je odlišný od běžného uživatelského zrušení; dokončení probíhajících callbacků nelze předstírat jako ověřené.

**Pravidla:** [`CALC-NOVOPEN-ANDROID-CANCEL`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-android-cancel).

**Ověření:** aktuální tělo a konkrétní registrace přečtené; žádný vykonaný Android/plugin případ.

**Kontext:** [odpovědnost, výsledky a životní cyklus Android mostu](../../technika/novopen-android-plugin.md).
