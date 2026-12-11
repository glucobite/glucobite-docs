# MainActivity a Libre2Auth — reference všech definic

[Reference](../README.md) · [Android kanály](../../technika/android-main-kanaly.md) · [Laboratorní NFC](../../technika/libre-laboratorni-nfc.md) · [Pravidla](../../medicina/libre-laboratorni-pravidla.md) · [87 kontrol](main-kontroly.md)

Individuální výklad 75 definic: 37 pojmenovaných funkcí, 33 callbacků, dvě třídy, dva objekty a jeden konstruktor. Umístění a signatury pocházejí z přesné Kotlin inventury. Vazby a významy jsou přezkoumané jednotlivě; syntaxe parseru sama není důkaz rozlišeného call graphu.

**Platnost:** 24. října 2026. Soubor `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt`, SHA-256 `218c6e4c71b46b493d2a398698c2abf52a0140722cf15d13d5db781cf8708c54`. Polohy, piny a texty karet dorovnaných 12. 11. 2026 a karty [`MainActivity.ByteArray.toHexString`](#symbol-2b651dcd01f98f82) dorovnané 13. 11. 2026 platí pro HEAD `b035f4456` (SHA-256 `f664580fe2472a496de284850f212bbf60d2136b4d7c03f043df288fec74f43c`, shodné s APK 1.46.0+60 nainstalovaným u majitele 12. 11. 2026 i s vydanými APK 1.46.1+61 a 1.46.2+62, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62); tyto karty uvádějí novou polohu a pin přímo v řádku Umístění. Karta [`@event:utility.methodCall`](#symbol-6b6ec3125362a614) je obnovena 31. října 2026 na revizi `1d4fc0e2` (SHA-256 `4ffa1fdeb18106f9298dd4993e13ada03f15d91b495d754186cff76d8f092dbb`); ostatní karty se tím neobnovují.

Kontroly se týkají pouze přesně označených původních funkcí nebo literal fragmentů v explicitním JVM obalu. Nevykonaly celou aktivitu, její Android callbacky, messenger, NFC přenos, Health Connect ani klinické ověření. Reference uvádí i helpery bez nalezeného současného volajícího.

## Obsah

- [`Libre2Auth`](#symbol-a4ab8b3d923b8621).
- [`Libre2Auth.u16`](#symbol-928b57c60358635d).
- [`Libre2Auth.prepareVariables`](#symbol-ae5fb6fe83a7b77a).
- [`Libre2Auth.op`](#symbol-9397ba827b2adc0f).
- [`Libre2Auth.processCrypto`](#symbol-e453198161c36947).
- [`Libre2Auth.usefulFunction`](#symbol-815b7e4a1428bbeb).
- [`MainActivity`](#symbol-f875eaf5eaf91995).
- [`MainActivity.Companion`](#symbol-0ec7a42b226d0849).
- [`MainActivity.onCreate`](#symbol-252d5a689994f5cb).
- [`@event:window.configureSystemBars`](#symbol-56c6c0cff67a5b73).
- [`@event:health.permissionResultDelivered`](#symbol-f1ab77b392be9901).
- [`MainActivity.hcReadPermissions`](#symbol-e742ef0142d7d85a).
- [`MainActivity.configureFlutterEngine`](#symbol-da272eb651d70fd1).
- [`@event:novoPen.readerReleasedRestorePassive`](#symbol-00c42b5edf0081be).
- [`@event:novoPen.methodCall`](#symbol-2b435ec04110aa55).
- [`@event:utility.methodCall`](#symbol-6b6ec3125362a614).
- [`@event:health.methodCall`](#symbol-593902195cfcdc1f).
- [`@event:health.permissionIsGranted`](#symbol-3ce9b2327540a26a).
- [`@event:libreNfc.methodCall`](#symbol-654c63b0bb3f4a50).
- [`@event:bleCrypto.methodCall`](#symbol-4f1e8d0a912bcb9e).
- [`MainActivity.bleDeriveRootKey`](#symbol-9797384ed262cd8b).
- [`MainActivity.bleDeriveSessionKey`](#symbol-0fb5f2496ed9e0f1).
- [`MainActivity.bleDecryptF002`](#symbol-9a5f2db7f46d8be2).
- [`MainActivity.shareFile`](#symbol-0f2e09c22635dce5).
- [`@event:fileShare.configureIntent`](#symbol-3d3014c91276ad06).
- [`MainActivity.onResume`](#symbol-ad70ea7c7f8a4690).
- [`MainActivity.onPause`](#symbol-effaafa8f05039f4).
- [`MainActivity.enablePassiveNfcInterceptor`](#symbol-adbdb2f32817d976).
- [`@event:nfc.passiveTagIntercepted`](#symbol-145b7ce0be50987c).
- [`MainActivity.onDestroy`](#symbol-935abeb071cc5a3d).
- [`MainActivity.runLibre3Activation`](#symbol-d8a2d91f03acc526).
- [`@event:libreActivation.tagDiscovered`](#symbol-e1e210891cf7d989).
- [`MainActivity.handleLibre3Tag`](#symbol-29bf4685162be332).
- [`@event:libreActivation.formatMacOctet`](#symbol-79249c2acf2026b4).
- [`@event:libreActivation.formatPinByte`](#symbol-dd84dd55cec0f162).
- [`@event:libreActivation.deliverSuccess`](#symbol-684f794086537825).
- [`@event:libreActivation.deliverFailure`](#symbol-cfa6d6fd8f0a9b5c).
- [`MainActivity.runGen2SingleCmd`](#symbol-c172935ca24f2c8e).
- [`@event:gen2.tagDiscovered`](#symbol-d5670aae61d01f4b).
- [`@event:gen2.rejectNonNfcV`](#symbol-8c80ed9fa9ff8edc).
- [`@event:gen2.deliverLog`](#symbol-76e3696f0a4adfb9).
- [`MainActivity.runLibre3Diagnostic`](#symbol-0768e0fb66edd9a0).
- [`MainActivity.runLibre3Diagnostic.agingFactor`](#symbol-b301667849495a25).
- [`MainActivity.runLibre3Diagnostic.sensorStatus`](#symbol-3ff5019ec57a58ad).
- [`@event:sensorDiagnostic.tagDiscovered`](#symbol-c3291cf19fcb0c1e).
- [`@event:sensorDiagnostic.rejectNonNfcV`](#symbol-53dcdf571c53a8c5).
- [`MainActivity.runLibre3Diagnostic.readBlock`](#symbol-e28c8067e589067e).
- [`MainActivity.runLibre3Diagnostic.u16le`](#symbol-448d5116ee487c83).
- [`MainActivity.runLibre3Diagnostic.GR`](#symbol-47f5af58d75f4deb).
- [`MainActivity.runLibre3Diagnostic.GR.<init>`](#symbol-5940311b320f4869).
- [`@event:sensorDiagnostic.decodeTrendRecord`](#symbol-32badb3617e94987).
- [`@event:sensorDiagnostic.orderTrendRing`](#symbol-90735c1fab534273).
- [`@event:sensorDiagnostic.selectSkinTemperature`](#symbol-810e4710d58931ff).
- [`@event:sensorDiagnostic.formatSkinTemperature`](#symbol-63b840fecba994f1).
- [`@event:sensorDiagnostic.formatAmbientTemperature`](#symbol-405683bf3b2d3ea3).
- [`@event:sensorDiagnostic.decodeHistoryRecord`](#symbol-a276055dd4740e92).
- [`@event:sensorDiagnostic.selectSkinGlucose`](#symbol-d8b141cbd9f44784).
- [`@event:sensorDiagnostic.deliverLog`](#symbol-927b92167a01712f).
- [`MainActivity.logResp`](#symbol-7a93eff82d2664cf).
- [`MainActivity.sensorStateName`](#symbol-db40fca55f5ae9e9).
- [`MainActivity.parseActivationResp`](#symbol-c95a21fd881f8e37).
- [`MainActivity.isActivationError`](#symbol-150d489fd95def0e).
- [`MainActivity.tryTransceive`](#symbol-ad1e3efc0d9fe0ec).
- [`MainActivity.finishReaderMode`](#symbol-94e4aaf9ce660547).
- [`@event:readerMode.deliverError`](#symbol-f74c7d7883c79055).
- [`MainActivity.transceiveWithRetry`](#symbol-609142e90532fcce).
- [`@event:transport.retryAttempt`](#symbol-ef14d1385db1d301).
- [`MainActivity.buildActivationCmd`](#symbol-a1e1b4d57bef0bcf).
- [`MainActivity.crc16Abbott`](#symbol-79e0cdcebc0c29ef).
- [`@event:crc16Abbott.bitStep`](#symbol-7895c34408b89dac).
- [`MainActivity.crc16Lsb`](#symbol-fe30ce6944c3c2a4).
- [`MainActivity.stripLeadingA5`](#symbol-319ccb6cf7422692).
- [`MainActivity.libre3StateName`](#symbol-4a597828573cf8bd).
- [`MainActivity.ByteArray.toHexString`](#symbol-2b651dcd01f98f82).
- [`@event:hex.formatByte`](#symbol-32270374d81766ab).

<a id="symbol-a4ab8b3d923b8621"></a>
### `Libre2Auth`

**ID:** `SYMBOL-a4ab8b3d923b8621` · **Druh:** `KtObjectDeclaration` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:58`.

```kotlin
object Libre2Auth
```

Sdružuje vlastní čtyřbajtový autentizační výpočet laboratorního Gen2 NFC.

**Vstupy:** Vestavěný čtyřslovný key, konstanta SECRET a vstupní uid/sub/secret.

**Výsledek:** usefulFunction vrací 4 B tag.

**Postup a invarianty:** prepareVariables sestaví 16bit stav, processCrypto provede pevný mix přes op a výstup se spojí dvěma XOR konstantami. Kód uvádí technický původ DiaBLE, nikoli ověření výrobcem.

**Vedlejší účinky:** Samotný objekt pouze počítá; skutečný NFC příkaz skládá volající diagnostika.

**Chyby a zotavení:** UID musí mít dostupné indexy 0..5; vlastní délková kontrola zde není. Zahrnutí tagu jen pro některé subcommandy není uvnitř helperu vynucené.

**Volající a závislosti:** MainActivity.runLibre3Diagnostic pro sub 1A a 1E; ostatní knihovní ani běžná CGM cesta tím potvrzená není.

**Čas a souběh:** Zdrojový přezkum bez nového vykonání tohoto auth algoritmu nebo fyzického senzoru.

**Pravidla:** [`CALC-LIBRE-LAB-AUTH`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-auth).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-928b57c60358635d"></a>
### `Libre2Auth.u16`

**ID:** `SYMBOL-928b57c60358635d` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:63`.

```kotlin
private fun u16(hi: Byte, lo: Byte): Int =
```

Spojí dva signed Byte vstupy do nezáporného 16bit slova.

**Vstupy:** hi,lo:Byte.

**Výsledek:** Int((hi&255)<<8)|(lo&255).

**Postup a invarianty:** Každý bajt maskuje a spojí v pořadí high, low.

**Vedlejší účinky:** Bez I/O nebo změny sdíleného stavu.

**Chyby a zotavení:** Bez vlastní validace UID; hranice indexu řeší až caller svou dostupností pole.

**Volající a závislosti:** prepareVariables při obrácených dvojicích UID[5,4],[3,2],[1,0].

**Čas a souběh:** Čistá synchronní operace zdrojově přečtená; nová JVM sada ji nevykonala.

**Pravidla:** [`CALC-LIBRE-LAB-AUTH`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-auth).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-ae5fb6fe83a7b77a"></a>
### `Libre2Auth.prepareVariables`

**ID:** `SYMBOL-ae5fb6fe83a7b77a` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:66`.

```kotlin
private fun prepareVariables(uid: ByteArray, x: Int, y: Int): IntArray
```

Připraví čtyři 16bitová slova pro auth mix.

**Vstupy:** uid:ByteArray,x:Int subcommand,y:Int secret a interní key.

**Výsledek:** IntArray[s1,s2,s3,s4].

**Postup a invarianty:** s1=(u16(uid5,uid4)+x+y)&FFFF; s2=(u16(uid3,uid2)+key2)&FFFF; s3=(u16(uid1,uid0)+2x)&FFFF; s4=(241A xor key3)&FFFF.

**Vedlejší účinky:** Lokální alokace, žádný přenos.

**Chyby a zotavení:** UID kratší než 6 bajtů může způsobit indexovou výjimku. Vstupy x/y se nepovažují za autentizovanou identitu uživatele.

**Volající a závislosti:** usefulFunction před processCrypto.

**Čas a souběh:** 16bit ořez v přesně uvedených místech; žádná klinická nebo manufacturer validace.

**Pravidla:** [`CALC-LIBRE-LAB-AUTH`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-auth).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-9397ba827b2adc0f"></a>
### `Libre2Auth.op`

**ID:** `SYMBOL-9397ba827b2adc0f` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:74`.

```kotlin
private fun op(value: Int): Int
```

Provede jednu 16bitovou lineární operaci auth mixu.

**Vstupy:** value:Int a interní key0/key1.

**Výsledek:** Int 0..65535.

**Postup a invarianty:** Posune low16 value o 2 doprava; při původním bitu 0 XOR key1, při bitu 1 XOR key0, potom low16.

**Vedlejší účinky:** Čistý výpočet.

**Chyby a zotavení:** Nekontroluje původ nebo oprávněnost hodnoty; žádná komunikace.

**Volající a závislosti:** processCrypto opakovaně.

**Čas a souběh:** Pevná bitová transformace; veřejný výklad zachovává přesné pořadí a masky.

**Pravidla:** [`CALC-LIBRE-LAB-AUTH`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-auth).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-e453198161c36947"></a>
### `Libre2Auth.processCrypto`

**ID:** `SYMBOL-e453198161c36947` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:81`.

```kotlin
private fun processCrypto(input: IntArray): IntArray
```

Rozvine čtyřslovný stav do čtyř slov výstupního auth mixu.

**Vstupy:** IntArray aspoň 4 položek a helper op.

**Výsledek:** IntArray[f4,f3,f2,f1].

**Postup a invarianty:** r0=op(s1)xor s4; r1=op(r0)xor s3; r2=op(r1)xor s2; r3=op(r2)xor s1; r4=op(r3); r5=op(r4 xor r0); r6=op(r5 xor r1); r7=op(r6 xor r2), vždy low 16. fi jsou r0..3 xor r4..7, vrací obrácené pořadí.

**Vedlejší účinky:** Pouze výpočet a nové pole.

**Chyby a zotavení:** Bez délkové brány na input; krátké pole vyvolá indexovou chybu.

**Volající a závislosti:** usefulFunction s polem z prepareVariables.

**Čas a souběh:** Pevný počet kroků, ne hash uživatelského hesla nebo bezpečnostní audit.

**Pravidla:** [`CALC-LIBRE-LAB-AUTH`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-auth).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-815b7e4a1428bbeb"></a>
### `Libre2Auth.usefulFunction`

**ID:** `SYMBOL-815b7e4a1428bbeb` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:101`.

```kotlin
fun usefulFunction(uid: ByteArray, sub: Int, secret: Int = SECRET): ByteArray
```

Vytvoří čtyřbajtový tag pro konkrétní subcommand laboratorního NFC.

**Vstupy:** uid,sub:Int,secret:Int s vestavěným defaultem SECRET.

**Výsledek:** 4 B little-endian dvou 16bit slov.

**Postup a invarianty:** prepareVariables(uid,sub,secret),processCrypto; r1=crypto0 xor 4163,r2=crypto1 xor 4344, low/high bajty r1 a r2.

**Vedlejší účinky:** Nevykonává transceive a nic neukládá.

**Chyby a zotavení:** Samo nevynucuje sub<0x20. Aktuální caller používá 1A/1E, rozhodnutí zda tag připojit je v něm. Krátké UID vede k výjimce z přípravy.

**Volající a závislosti:** runLibre3Diagnostic pro unlock a enableStreaming; autorův sourcecomment uvádí technický port DiaBLE.

**Čas a souběh:** Zdrojový popis aktuálního algoritmu; nové 43 pure testy se na něj nepřipisují.

**Pravidla:** [`CALC-LIBRE-LAB-AUTH`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-auth).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-f875eaf5eaf91995"></a>
### `MainActivity`

**ID:** `SYMBOL-f875eaf5eaf91995` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:124`.

```kotlin
class MainActivity : FlutterFragmentActivity()
```

Vlastní Android aktivitu Flutteru, registraci nativních kanálů a společný NFC životní cyklus.

**Vstupy:** FlutterFragmentActivity, engine messenger, Android window a lokální pole pluginu/NFC/HC launcheru.

**Výsledek:** Běžící aktivita s kanály pro pera, sdílení, Health Connect a laboratorní sensor/crypto volání.

**Postup a invarianty:** onCreate nastavuje okno, zkusí BC provider a registruje HC launcher. configureFlutterEngine registruje kanály a pluginy. onResume přepíná pasivní NFC; onPause jej vypíná; onDestroy ukončuje čekající HC odpověď a čistí NovoPenPlugin.

**Vedlejší účinky:** Změny UI okna, platformní kanály, reader mode a jednotlivé popsané legacy úklidy. Pouhá existence třídy neprokazuje získání použitelných zdravotních dat.

**Chyby a zotavení:** Jednotlivé bloky mají vlastní rozsah catch; nevytváří jednu transakci přes engine, oprávnění, NFC a úložiště.

**Současný kód** (HEAD `b035f4456` = APK 1.46.0+60, nainstalované u majitele 12. 11. 2026; soubor je beze změny i ve vydaných APK 1.46.1+61 a 1.46.2+62, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62; od kterého APK je která změna, uvádí text): HEAD přidává tři skupiny změn: registraci `IdentitaAplikacePlugin` (RUN9-APP-ID, kanál `com.glucobite/identita_aplikace` pro ID aplikace a otisk podpisu v Nastavení › O aplikaci; ve vydaném APK 1.44.0+58 není, je od APK 1.45.0+59), metodu `timeZoneId` kanálu utility (RUN5-NAL TZ-N5/N6: vrací mapu `id` = IANA jméno pásma Androidu a `offsetMs` = aktuální posun; poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58) a na kanálu Health Connect metody `syaiHcStav` a `syaiHcPozadat` pro čtení Syai z Health Connect (SYAI-HC; ve vydaném APK 1.44.0+58 ani v nenainstalovaném APK 1.45.0+59 nejsou). Mimo třídu, ale v témže souboru, stojí konstanta `MGDL_NA_MMOL = 18.0`, kterou laboratorní dekódování převádí mg/dL na mmol/l (je i ve vydaném APK 1.44.0+58).

**Volající a závislosti:** AndroidManifest launcher; FlutterFragmentActivity lifecycle, AlarmDndChannel,JsonFilePickerPlugin,NovoPenPlugin,IdentitaAplikacePlugin, `SyaiHealthConnect` a Dart volající kanálů.

**Čas a souběh:** Pořadí lifecycle a callbacků se musí ověřit na Androidu samostatně. Nové JVM případy vykonaly jen devět vybraných původních funkcí ve výslovném obalu, nikdy celou aktivitu.

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-0ec7a42b226d0849"></a>
### `MainActivity.Companion`

**ID:** `SYMBOL-0ec7a42b226d0849` · **Druh:** `KtObjectDeclaration` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:133`.

```kotlin
companion object
```

Sdružuje přesné názvy kanálů a diagnostický tag aktivity.

**Vstupy:** UTIL_CHANNEL=com.glucobite/util, LIBRE3_NFC_CHANNEL=com.glucobite/libre3nfc, BLE_CRYPTO_CHANNEL=com.glucobite/ble_crypto, HC_CHANNEL=com.glucobite.mobile/health_connect a TAG=Libre3NFC.

**Výsledek:** Konstanty pro registraci a logování.

**Postup a invarianty:** Hodnoty používá configureFlutterEngine; samy žádný kanál neaktivují ani neautorizují uživatele.

**Vedlejší účinky:** Bez I/O nebo změny stavu při pouhém čtení konstant.

**Chyby a zotavení:** Název kanálu není síťová adresa, uživatelská identita ani ochrana přístupu k metodě.

**Volající a závislosti:** MainActivity a odpovídající MethodChannel konstanty Dart driverů/služeb.

**Čas a souběh:** Laboratorní volající mají vlastní kDebugMode UI gate; tato sada konstant ji sama neimplementuje.

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-252d5a689994f5cb"></a>
### `MainActivity.onCreate`

**ID:** `SYMBOL-252d5a689994f5cb` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:144`.

```kotlin
override fun onCreate(savedInstanceState: Bundle?)
```

Připraví okno, kryptografický provider a návratový kanál dialogu Health Connect.

**Vstupy:** savedInstanceState a Android lifecycle; okno a lateinit hcPermissionLauncher.

**Výsledek:** Unit; nastavení okna a případně inicializovaný permission launcher.

**Postup a invarianty:** Po super.onCreate zkusí edge-to-edge a transient system bars, od API 29 vypne vynucený kontrast navigační lišty. Samostatně zkusí Security.addProvider(BouncyCastleProvider). Potom vytvoří HC ActivityResultContract a zaregistruje callback vracející raw granted set.

**Vedlejší účinky:** Mění okno, pokouší se přidat provider do procesu a registruje launcher. Nezakládá zde vlastní MethodChannel handlery.

**Chyby a zotavení:** Každý blok zachytí Exception a loguje. Návrat addProvider se nekontroluje; nelze tvrdit, že Android použije právě tuto dodanou BC implementaci. Selhaná registrace launcheru se později hlásí HC_NO_LAUNCHER.

**Volající a závislosti:** Android lifecycle; SDK WindowCompat,WindowInsetsControllerCompat,Security a PermissionController.

**Čas a souběh:** Launcher se registruje v onCreate; aktuální SDK průchod a vzhled nebyly vykonané. JVM fixture připravila provider jinak a není tímto lifecycle důkazem.

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-56c6c0cff67a5b73"></a>
### `@event:window.configureSystemBars`

**ID:** `SYMBOL-56c6c0cff67a5b73` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:152`.

```kotlin
{ ... }
```

Nastaví chování systémových lišt na vytvořeném controlleru.

**Vstupy:** WindowInsetsControllerCompat vytvořený z okna a decorView.

**Výsledek:** systemBarsBehavior=BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE.

**Postup a invarianty:** Tělo apply přiřadí jedinou vlastnost controlleru. Nevytváří vlastní oprávnění nebo NFC session.

**Vedlejší účinky:** Změna okenního UI.

**Chyby a zotavení:** Výjimku řeší obklopující blok onCreate.

**Volající a závislosti:** onCreate při nastavení edge-to-edge.

**Čas a souběh:** Zdrojový popis bez pixelové/Android kontroly.

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-f1ab77b392be9901"></a>
### `@event:health.permissionResultDelivered`

**ID:** `SYMBOL-f1ab77b392be9901` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:171`.

```kotlin
granted: Set<String> ->
```

Předá Flutteru raw množinu oprávnění vrácenou HC launcherem.

**Vstupy:** granted:Set\<String> a uložený hcPermissionResult.

**Výsledek:** Při existujícím pending jeho success(granted.toList).

**Postup a invarianty:** Zaloguje pouze počet, převezme pending, nastaví pole null před odpovědí. Nepřekládá neprázdnou množinu automaticky na plný úspěch všech skupin.

**Vedlejší účinky:** Platformní odpověď a vymazání pending.

**Chyby a zotavení:** Při null pending nic neodpovídá; callback zde nemá samostatný catch nad success.

**Volající a závislosti:** PermissionController launcher registrovaný v onCreate; následný Dart recheck má vlastní výklad.

**Čas a souběh:** Vrácená množina není důkaz, proč se dialog otevřel/neotevřel; stav potřebuje porovnání konkrétních požadovaných skupin.

**Pravidla:** [`CALC-ANDROID-HC-PERMISSIONS`](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-e742ef0142d7d85a"></a>
### `MainActivity.hcReadPermissions`

**ID:** `SYMBOL-e742ef0142d7d85a` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:196`.

```kotlin
private fun hcReadPermissions(): List<String> =
```

Vyjmenuje šest skupin oprávnění, které kontroluje tento vlastní HC kanál.

**Vstupy:** Klasické HealthPermission.getReadPermission pro konkrétní record třídy.

**Výsledek:** List\<String>: Steps,SleepSession,HeartRate,RestingHeartRate,OxygenSaturation,TotalCaloriesBurned.

**Postup a invarianty:** Sestaví šest READ oprávnění. Různé Dart typy spánku mohou sdílet jednu SleepSession skupinu. Exercise zde není, request větev jej přidává zvlášť.

**Vedlejší účinky:** Sestavení seznamu; neotevírá dialog ani nečte zdravotní záznamy.

**Chyby a zotavení:** Seznam není tvrzením o všech oprávněních jiných pluginů nebo všech datových typech celé aplikace.

**Volající a závislosti:** health.methodCall: requestPermissions a getGrantedPermissions.

**Čas a souběh:** Request žádá sedm, stavový dotaz tohoto kanálu filtruje šest. Rozdíl se nesmí vysvětlit jako automatická chyba nebo plné oprávnění ke všem Health Connect datům.

**Pravidla:** [`CALC-ANDROID-HC-PERMISSIONS`](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-da272eb651d70fd1"></a>
### `MainActivity.configureFlutterEngine`

**ID:** `SYMBOL-da272eb651d70fd1` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:207`.

```kotlin
override fun configureFlutterEngine(flutterEngine: io.flutter.embedding.engine.FlutterEngine)
```

Zaregistruje vlastní Android služby a handlery nad Flutter messengerem.

**Vstupy:** FlutterEngine po super.configureFlutterEngine; jeho binaryMessenger a aktuální Activity.

**Výsledek:** Unit; registrované kanály a pluginy (včetně `IdentitaAplikacePlugin`) a reference novoPenPlugin.

**Postup a invarianty:** Registruje AlarmDndChannel. Best effort odstraní jen starou juggluco_cache. Vytvoří NovoPenPlugin s callbackem obnovy pasivního NFC, připojí jeho MethodChannel, přidá JsonFilePickerPlugin a handlery utility,HC,LibreNFC,BLEcrypto.

**Vedlejší účinky:** Registrace, jeden úklid preferencí a vytvoření pluginů. Starý bridge Juggluco tím není znovu aktivní integrací.

**Chyby a zotavení:** Úklid má vlastní catch, registrace jako celek nemá jednu vnější obsluhu chyb. Počet registrací není důkaz úspěšného NFC nebo alarmu.

**Současný kód** (HEAD `b035f4456` = APK 1.46.0+60, nainstalované u majitele 12. 11. 2026; soubor je beze změny i ve vydaných APK 1.46.1+61 a 1.46.2+62, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62; od kterého APK je která změna, uvádí text): HEAD přidává tři skupiny změn: registraci `IdentitaAplikacePlugin` (RUN9-APP-ID, kanál `com.glucobite/identita_aplikace` pro ID aplikace a otisk podpisu v Nastavení › O aplikaci; ve vydaném APK 1.44.0+58 není, je od APK 1.45.0+59), metodu `timeZoneId` kanálu utility (RUN5-NAL TZ-N5/N6: vrací mapu `id` = IANA jméno pásma Androidu a `offsetMs` = aktuální posun; poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58) a na kanálu Health Connect metody `syaiHcStav` a `syaiHcPozadat` pro čtení Syai z Health Connect (SYAI-HC; ve vydaném APK 1.44.0+58 ani v nenainstalovaném APK 1.45.0+59 nejsou). Ostatní registrace a úklid preferencí zůstávají podle textu výše.

**Volající a závislosti:** Flutter lifecycle, vlastní Android pluginy a pojmenované události novoPen.methodCall/utility.methodCall/health.methodCall/libreNfc.methodCall/bleCrypto.methodCall.

**Čas a souběh:** Handlery jsou ve zdroji registrované bez stejného kDebugMode gate jako /debug UI. Dostupnost kódu, UI a skutečného APK průchodu se vede odděleně.

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-00c42b5edf0081be"></a>
### `@event:novoPen.readerReleasedRestorePassive`

**ID:** `SYMBOL-00c42b5edf0081be` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:232`.

```kotlin
{ ... }
```

Po uvolnění readeru pera zkusí obnovit pasivní NFC odchyt.

**Vstupy:** Aktuální MainActivity.nfcAdapter.

**Výsledek:** Delegace enablePassiveNfcInterceptor.

**Postup a invarianty:** Jedno volání helperu; žádný nový import nebo synchronizace.

**Vedlejší účinky:** Může změnit NFC režim podle helperu.

**Chyby a zotavení:** NovoPenPlugin.releaseReader má vlastní catch kolem callbacku; helper má také popsaný lokální catch.

**Volající a závislosti:** Konstruktor NovoPenPlugin v configureFlutterEngine a pozdější releaseReader.

**Čas a souběh:** Nejde o potvrzení zapsaných dávek nebo dokončené serverové operace.

**Pravidla:** [`CALC-ANDROID-NFC-LIFECYCLE`](../../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-2b435ec04110aa55"></a>
### `@event:novoPen.methodCall`

**ID:** `SYMBOL-2b435ec04110aa55` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:236`.

```kotlin
call, result ->
```

Předá metodu kanálu uloženému pluginu pera.

**Vstupy:** call a result z NovoPen MethodChannel.

**Výsledek:** plugin.handleMethodCall(call,result).

**Postup a invarianty:** Samotný callback nepřidává validaci nebo JSON transformaci.

**Vedlejší účinky:** Účinky start/stop vlastní plugin.

**Chyby a zotavení:** Nemá vlastní vnější catch nad delegací.

**Volající a závislosti:** configureFlutterEngine registrace NovoPenPlugin.CHANNEL.

**Čas a souběh:** Pending start může být vyřízený až z dalšího callbacku.

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-6b6ec3125362a614"></a>
### `@event:utility.methodCall`

**ID:** `SYMBOL-6b6ec3125362a614` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:249–275` (HEAD `b035f4456`, APK 1.46.0+60 i APK 1.46.2+62 nainstalované 17. 11. 2026, tělo shodné s revizí `1d4fc0e2` a s vydaným APK 1.44.0+58: 245–271; vydané APK 1.41.0+55: 245–258).

```kotlin
call, result ->
```

Vyřídí volání kanálu `com.glucobite/util` z Flutteru: sdílení souboru a dotaz na časové pásmo Androidu (`timeZoneId`; vydané APK 1.41.0+55 ho ještě nemá, vydané APK 1.44.0+58 a APK 1.46.0+60 ano).

**Vstupy:** call.method; pro shareFile argument path:String?, timeZoneId bez argumentů.

**Výsledek:** shareFile+success(null) nebo INVALID_ARG; timeZoneId success(mapa `id`, `offsetMs`); jinak notImplemented.

**Postup a invarianty:** Přesně shareFile s nenulovým path deleguje; null je INVALID_ARG path is required. Větev timeZoneId (TZ-N5/N6; poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026) vrátí `id` = `TimeZone.getDefault().id` a `offsetMs` = `getOffset(System.currentTimeMillis())` jako Int v milisekundách včetně letního času; hodnotu neověřuje, oprávnění ani síť nepotřebuje. Vydané APK 1.41.0+55 jinou utility operaci než shareFile nemá. [Evidence vydání](../../zmeny/vydani.md#run5-nenasazeno).

**Vedlejší účinky:** Systémové sdílení přes FileProvider a dočasný grant podle shareFile; timeZoneId žádné.

**Chyby a zotavení:** Samotný handler necachtí chybu provideru/chooseru. Path se zde nepovažuje za automaticky existující bezpečný soubor. Přijetí id pásma řeší Dart detektor.

**Volající a závislosti:** configureFlutterEngine UTIL_CHANNEL, registrace bez podmínky kDebugMode. Dart: debug_page (shareFile) a [`nactiNativniPasmo`](../mobile/synchronizace-casoveho-pasma.md#symbol-4a08beebfe6165d3) (timeZoneId, produkčně při startu a návratu do popředí).

**Čas a souběh:** Success následuje návrat helperu, nikoli uživatelské dokončení sdílení. Posun pásma se počítá v okamžiku volání. Komentář zdroje tvrdí, že Android po změně pásma vrací nové výchozí pásmo hned a Dart až po novém spuštění; zařízením neověřeno. [Pásmo z Androidu](../../technika/android-main-kanaly.md#pasmo-z-androidu).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-593902195cfcdc1f"></a>
### `@event:health.methodCall`

**ID:** `SYMBOL-593902195cfcdc1f` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:278`.

```kotlin
call, result ->
```

Rozliší žádost o HC oprávnění, stav konkrétních skupin, dostupnost služby a dvě metody čtení Syai z Health Connect.

**Vstupy:** call.method,launcher,pending,SDK_INT a HC SDK status.

**Výsledek:** Raw granted list nebo konkrétní HC error; isAvailable vrací Boolean.

**Postup a invarianty:** requestPermissions odmítne HC_BUSY nebo HC_NO_LAUNCHER, jinak uloží result a spustí sedm READ permissions (šest helper + Exercise). getGrantedPermissions vyžaduje SDK>=34 a SDK_AVAILABLE, pak filtruje šest helper skupin přes PackageManager. isAvailable porovná SDK status.

**Vedlejší účinky:** Request otevírá systémový dialog a drží pending; stavový dotaz sám nečte zdravotní záznamy.

**Chyby a zotavení:** Request Throwable→clear pending+HC_ERROR. Stavový Throwable→HC_ERROR, starší SDK→HC_UNSUPPORTED_SDK, unavailable→HC_UNAVAILABLE. isAvailable Throwable→false. Chyba stavového dotazu se nesmí popsat jako jisté odebrání oprávnění.

**Současný kód** (HEAD `b035f4456` = APK 1.46.0+60, nainstalované u majitele 12. 11. 2026; soubor je beze změny i ve vydaných APK 1.46.1+61 a 1.46.2+62, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62; předchozí APK 1.44.0+58 ani nenainstalované APK 1.45.0+59 to nemají): Metoda `syaiHcStav` zavolá `SyaiHealthConnect.stav` v novém vlákně (pod Androidem 14 je dotaz meziprocesový) a výsledek vrátí na hlavním vlákně; výjimka nebo `null` vrátí chybu `HC_ERROR` „stav nejde zjistit“. Metoda `syaiHcPozadat` otevře dialog Health Connect jen pro dvě oprávnění, `SyaiHealthConnect.OPRAVNENI_GLUKOZA` a `SyaiHealthConnect.OPRAVNENI_POZADI`; ostatní oprávnění aplikace nemění. Stejně jako `requestPermissions` odmítne běžící dialog (`HC_BUSY`) a chybějící launcher (`HC_NO_LAUNCHER`), jinak uloží čekající výsledek; výjimka ho vymaže a vrátí `HC_ERROR`. Seznam udělených oprávnění vrací společný callback launcheru; závěr dělá Dart novým dotazem na stav. Čtenáře a stav popisuje stránka Syai z Health Connect.

**Volající a závislosti:** configureFlutterEngine HC_CHANNEL; Dart Health Connect služba.

**Čas a souběh:** SDK 34 podmínka platí pro tuto konkrétní native kontrolu, ne univerzálně pro celou podporu HC. Request nemá stejný explicitní SDK guard.

**Pravidla:** [`CALC-ANDROID-HC-PERMISSIONS`](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-3ce9b2327540a26a"></a>
### `@event:health.permissionIsGranted`

**ID:** `SYMBOL-3ce9b2327540a26a` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:335`.

```kotlin
{ ... }
```

Ponechá ze seznamu jen skupiny aktuálně potvrzené PackageManagerem.

**Vstupy:** Jeden permission:String a Activity.

**Výsledek:** checkSelfPermission==PERMISSION_GRANTED.

**Postup a invarianty:** Porovnání každé ze šesti READ skupin; chybu zpracuje vnější handler.

**Vedlejší účinky:** Lokální stavový dotaz, bez čtení zdravotních záznamů.

**Chyby a zotavení:** Výjimku nelokalizuje jako false uvnitř predikátu.

**Volající a závislosti:** health.methodCall getGrantedPermissions filter.

**Čas a souběh:** Vrací stav v okamžiku kontroly, ne záruku příštího datového čtení.

**Pravidla:** [`CALC-ANDROID-HC-PERMISSIONS`](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-654c63b0bb3f4a50"></a>
### `@event:libreNfc.methodCall`

**ID:** `SYMBOL-654c63b0bb3f4a50` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:404`.

```kotlin
call, result ->
```

Rozdělí čtyři laboratorní NFC příkazy kanálu.

**Vstupy:** call.method,result; runActivationSequence receiverId:Number?→Long nebo vestavěný legacy default.

**Výsledek:** Delegace runLibre3Activation/runLibre3Diagnostic/runGen2SingleCmd nebo notImplemented.

**Postup a invarianty:** Gen2 readAttribute/Challenge předávají label a příklad cmd; helper pak cmd ignoruje a skládá vlastní varianty. Handler zde nemá debug gate ani obecný busy stav.

**Vedlejší účinky:** Delegované cesty mohou posílat aktivní NFC příkazy a vracet raw data. Samotný callback není běžné CGM měření.

**Chyby a zotavení:** Není zde jedna vnější catch; konkrétní chyba nebo success mapa vzniká až v příslušném helperu.

**Volající a závislosti:** configureFlutterEngine LIBRE3_NFC_CHANNEL; nalezené Dart volající jsou v kDebugMode DebugPage.

**Čas a souběh:** Registrace kanálu ve zdroji a dosažitelnost debug UI jsou samostatné podmínky; APK/device přijetí neprovedené.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation), [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-4f1e8d0a912bcb9e"></a>
### `@event:bleCrypto.methodCall`

**ID:** `SYMBOL-4f1e8d0a912bcb9e` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:427`.

```kotlin
call, result ->
```

Obslouží nízkoúrovňové kryptografické operace vývojového BLE driveru.

**Vstupy:** ByteArray argumenty pro deriveRootKey/SessionKey/decryptF002, optional patchInfo,counter default 0.

**Výsledek:** Bytes výsledku nebo BLE_CRYPTO_ERROR; generatePhoneNonce vrací 8 SecureRandom bajtů.

**Postup a invarianty:** Povinné arrays získává přes !!, potom deleguje původním helperům. generatePhoneNonce vytvoří nové 8 B a SecureRandom.nextBytes; nevyjednává tím samo spojení.

**Vedlejší účinky:** Výpočty a návrat přes platformní kanál; bez vlastního ukládání klíčů.

**Chyby a zotavení:** Exception včetně chybějících argumentů/provideru vrací error s message a stackTraceString. Neznámá metoda notImplemented.

**Volající a závislosti:** configureFlutterEngine BLE_CRYPTO_CHANNEL; Libre2PlusBleDriver z debug cest.

**Čas a souběh:** 43 pure případy obsahují vybrané helpery, nikoli tento MethodChannel handler nebo Android provider lifecycle.

**Pravidla:** [`CALC-LIBRE-LAB-CRYPTO`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-crypto).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-9797384ed262cd8b"></a>
### `MainActivity.bleDeriveRootKey`

**ID:** `SYMBOL-9797384ed262cd8b` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:473`.

```kotlin
private fun bleDeriveRootKey(
        uid: ByteArray,
        secret: ByteArray,
        patchInfo: ByteArray? = null
    ): ByteArray
```

Spočte kandidátní kořenový klíč laboratorní BLE cesty podle jedné ze dvou byte konstrukcí.

**Vstupy:** uid:ByteArray,secret:ByteArray,patchInfo:ByteArray?; žádná vlastní brána očekávaných délek.

**Výsledek:** 16B AES výsledek A, nebo B při patchInfo.size>=6.

**Postup a invarianty:** Vždy spočte A: key=secret prvních 2 B +UID prvních 8 B ve fixních slotech +nuly; data=UID prvních 8 B doplněné nulami dvakrát. Při patchInfo >= 6 navíc B: key=patch6+UID prvních 6 ve fixním slotu+nuly4; data=prvních8 z obráceného celého UID doplněné nulami dvakrát. Pak vrací B. Obě varianty používají AES/ECB/NoPadding.

**Vedlejší účinky:** Pouze lokální kryptografický výpočet; zde se žádné klíče nelogují ani neukládají, navzdory staršímu komentáři o porovnávacím logu.

**Chyby a zotavení:** Kryptografické chyby se šíří handleru. Krátké vstupy se doplní nulami; dlouhé se částečně ignorují a u B se obrací celé UID před výběrem osmi bajtů.

**Volající a závislosti:** bleCrypto.methodCall deriveRootKey; Dart Libre2PlusBleDriver, jeho nalezené konstrukční cesty jsou v debug UI.

**Čas a souběh:** Nové případy vykonaly stejná těla v explicitním JVM obalu s nezávislým AES oracle; neprokazují klíčový protokol skutečného senzoru.

**Pravidla:** [`CALC-LIBRE-LAB-CRYPTO`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-crypto).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-root-A-full`](main-kontroly.md#check-android-main-pure-root-a-full), [`CHECK-ANDROID-MAIN-PURE-root-A-patch-five-fallback`](main-kontroly.md#check-android-main-pure-root-a-patch-five-fallback), [`CHECK-ANDROID-MAIN-PURE-root-A-short-UID`](main-kontroly.md#check-android-main-pure-root-a-short-uid), [`CHECK-ANDROID-MAIN-PURE-root-B-extra-input-bytes`](main-kontroly.md#check-android-main-pure-root-b-extra-input-bytes), [`CHECK-ANDROID-MAIN-PURE-root-B-patch-six`](main-kontroly.md#check-android-main-pure-root-b-patch-six), [`CHECK-ANDROID-MAIN-PURE-root-B-short-UID`](main-kontroly.md#check-android-main-pure-root-b-short-uid).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-0fb5f2496ed9e0f1"></a>
### `MainActivity.bleDeriveSessionKey`

**ID:** `SYMBOL-0fb5f2496ed9e0f1` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:511`.

```kotlin
private fun bleDeriveSessionKey(
        rootKey: ByteArray,
        phoneNonce: ByteArray,
        sensorNonce: ByteArray
    ): ByteArray
```

Vypočte AES-CMAC nad spojenými nonce pro laboratorní BLE cestu.

**Vstupy:** rootKey,phoneNonce,sensorNonce jako ByteArray; helper sám nevyžaduje osmibajtové nonce.

**Výsledek:** CMAC bytes z provideru s názvem BC.

**Postup a invarianty:** Mac.getInstance(AESCMAC,BC), SecretKeySpec(rootKey,AES), doFinal(phoneNonce+sensorNonce).

**Vedlejší účinky:** Jen výpočet v procesu, bez NFC nebo ukládání.

**Chyby a zotavení:** Chybějící/nevhodný BC provider či klíč vyvolá výjimku do handleru; onCreate nezaručuje konkrétní provider readbackem.

**Volající a závislosti:** bleCrypto.methodCall deriveSessionKey a laboratorní Dart BLE driver.

**Čas a souběh:** NIST prázdný a16B CMAC vektor ověřily primitive ve výslovné JVM fixture s BC1.78.1; nikoli Android registraci nebo handshake zařízení.

**Pravidla:** [`CALC-LIBRE-LAB-CRYPTO`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-crypto).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-CMAC-NIST-16`](main-kontroly.md#check-android-main-pure-cmac-nist-16), [`CHECK-ANDROID-MAIN-PURE-CMAC-NIST-empty`](main-kontroly.md#check-android-main-pure-cmac-nist-empty).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-9a5f2db7f46d8be2"></a>
### `MainActivity.bleDecryptF002`

**ID:** `SYMBOL-9a5f2db7f46d8be2` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:522`.

```kotlin
private fun bleDecryptF002(
        sessionKey: ByteArray,
        encrypted: ByteArray,
        sensorNonce: ByteArray,
        counter: Int
    ): ByteArray
```

Převede laboratorní šifrovaný F002 blok pomocí AES-CTR na raw bytes.

**Vstupy:** sessionKey,encrypted,sensorNonce, counter:Int.

**Výsledek:** ByteArray z AES/CTR/NoPadding decrypt.

**Postup a invarianty:** IV 16 B: nejvýše prvních 8 nonce do začátku, low 16 counter big-endian do pozic 8–9, zbytek nuly. Init DECRYPT_MODE a doFinal(encrypted).

**Vedlejší účinky:** Lokální kryptografický výpočet bez uložení nebo interpretace glykémie.

**Chyby a zotavení:** Výjimky Cipher se šíří handleru. Není zde ověření MAC/autenticity, délky nonce, monotónnosti counteru nebo medicínské platnosti výsledku.

**Volající a závislosti:** bleCrypto.methodCall decryptF002; vývojový Libre2PlusBleDriver.

**Čas a souběh:** Counter se omezuje na 16bit včetně vyšších nebo záporných hodnot. Čtyři syntetické vstupy mají nezávisle vytvořený CTR ciphertext; zařízení se neúčastnilo.

**Pravidla:** [`CALC-LIBRE-LAB-CRYPTO`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-crypto).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-CTR-counter--1`](main-kontroly.md#check-android-main-pure-ctr-counter--1), [`CHECK-ANDROID-MAIN-PURE-CTR-counter-0`](main-kontroly.md#check-android-main-pure-ctr-counter-0), [`CHECK-ANDROID-MAIN-PURE-CTR-counter-1`](main-kontroly.md#check-android-main-pure-ctr-counter-1), [`CHECK-ANDROID-MAIN-PURE-CTR-counter-65536`](main-kontroly.md#check-android-main-pure-ctr-counter-65536).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-0f2e09c22635dce5"></a>
### `MainActivity.shareFile`

**ID:** `SYMBOL-0f2e09c22635dce5` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:541`.

```kotlin
private fun shareFile(path: String)
```

Předá soubor z povolené oblasti aplikace do systémového sdílení.

**Vstupy:** path:String od utility kanálu; skutečný FileProvider authority packageName.fileprovider a file_paths.xml.

**Výsledek:** Unit; otevření chooseru Export debug log.

**Postup a invarianty:** Vytvoří File, content URI přes FileProvider, ACTION_SEND s MIME text/plain, EXTRA_STREAM a FLAG_GRANT_READ_URI_PERMISSION. Aktuální XML povoluje cache-path path=".", nikoli libovolný soubor celého telefonu.

**Vedlejší účinky:** Spustí systémové UI a udělí příjemci dočasné čtení podle intentu. Obsah souboru zde nesanitizuje.

**Chyby a zotavení:** Chyby cesty/provideru/chooseru helper ani utility handler samostatně nezachytí. Existence path není sama potvrzení sdílení nebo bezpečnosti obsahu.

**Volající a závislosti:** utility.methodCall pro shareFile; Android FileProvider/Intent a manifestová konfigurace.

**Čas a souběh:** Odpověď result.success přijde po návratu shareFile; není potvrzením, že uživatel vybral příjemce nebo soubor skutečně odeslal.

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-3d3014c91276ad06"></a>
### `@event:fileShare.configureIntent`

**ID:** `SYMBOL-3d3014c91276ad06` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:548`.

```kotlin
{ ... }
```

Naplní intent pro systémové sdílení konkrétního content URI.

**Vstupy:** Intent ACTION_SEND a URI z FileProvider.

**Výsledek:** text/plain,EXTRA_STREAM,FLAG_GRANT_READ_URI_PERMISSION.

**Postup a invarianty:** Přiřadí MIME,URI a grant; helper následně vytvoří chooser.

**Vedlejší účinky:** Konfigurace objektu intent v paměti.

**Chyby a zotavení:** Sama neověřuje sanitizaci obsahu nebo doručení.

**Volající a závislosti:** MainActivity.shareFile Intent.apply.

**Čas a souběh:** Grant patří systémové operaci, ne trvalému aplikačnímu oprávnění.

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-ad70ea7c7f8a4690"></a>
### `MainActivity.onResume`

**ID:** `SYMBOL-ad70ea7c7f8a4690` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:569`.

```kotlin
override fun onResume()
```

Obnoví vlastní odkaz na NFC adaptér a pasivní odchyt tagů.

**Vstupy:** Aktivita vrácená do popředí.

**Výsledek:** Unit; nfcAdapter z getDefaultAdapter a požadavek enablePassiveNfcInterceptor.

**Postup a invarianty:** Po super.onResume získá adaptér a zavolá pasivní helper.

**Vedlejší účinky:** Mění pole adaptéru a může aktivovat reader mode.

**Chyby a zotavení:** Null adaptér pasivní helper pouze přeskočí. Tento hook neprovádí vlastní načtení glykémie.

**Volající a závislosti:** Android lifecycle a enablePassiveNfcInterceptor.

**Čas a souběh:** Vztah k rozpracovanému skenu a systémovému životnímu cyklu čeká na skutečný nativní průchod.

**Pravidla:** [`CALC-ANDROID-NFC-LIFECYCLE`](../../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-effaafa8f05039f4"></a>
### `MainActivity.onPause`

**ID:** `SYMBOL-effaafa8f05039f4` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:575`.

```kotlin
override fun onPause()
```

Při odchodu aktivity z popředí zkusí vypnout reader mode.

**Vstupy:** Aktuální nfcAdapter.

**Výsledek:** Unit.

**Postup a invarianty:** Po super.onPause zavolá disableReaderMode jen pokud adaptér existuje; Exception pohltí.

**Vedlejší účinky:** Může ukončit režim NFC; sama nevyřizuje všechny pending výsledky kanálů.

**Chyby a zotavení:** Pohlcená chyba není potvrzením fyzického stavu adaptéru ani korektně uzavřené protokolové asociace.

**Volající a závislosti:** Android lifecycle; stejné reader mode sdílejí aktivní i pasivní cesty.

**Čas a souběh:** Není totožné s uživatelským stopNovoPenScan; plugin/session mají vlastní popsanou cestu.

**Pravidla:** [`CALC-ANDROID-NFC-LIFECYCLE`](../../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-adbdb2f32817d976"></a>
### `MainActivity.enablePassiveNfcInterceptor`

**ID:** `SYMBOL-adbdb2f32817d976` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:590`.

```kotlin
fun enablePassiveNfcInterceptor()
```

Přesměruje NFC tagy do pasivního callbacku bez vlastního čtení dat.

**Vstupy:** Pole nfcAdapter a Activity; bez adaptéru okamžitý návrat.

**Výsledek:** Unit; požadavek reader mode s NFC_V|NFC_A|SKIP_NDEF_CHECK|NO_PLATFORM_SOUNDS.

**Postup a invarianty:** Zaregistruje nfc.passiveTagIntercepted. Callback sám nic nečte a v debug pouze zaznamená redacted marker; plné UID neloguje.

**Vedlejší účinky:** Mění režim NFC a loguje technický stav. Pasivní cesta nedělá transceive, parsování glykémie ani import.

**Chyby a zotavení:** Exception enable se pouze zaloguje. Tvrzení o zachování všech systémových režimů nebo úspěchu skenu z tohoto helperu neplyne.

**Volající a závislosti:** onResume, konec nativních sensor čtení a callback NovoPenPlugin.releaseReader.

**Čas a souběh:** Aktivní scan použije vlastní callback a po jeho skončení se helper znovu žádá o pasivní režim. Skutečné časování zařízení se zde nevykonalo.

**Pravidla:** [`CALC-ANDROID-NFC-LIFECYCLE`](../../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-145b7ce0be50987c"></a>
### `@event:nfc.passiveTagIntercepted`

**ID:** `SYMBOL-145b7ce0be50987c` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:595`.

```kotlin
tag: Tag ->
```

Převezme pasivně objevený NFC tag bez datového čtení.

**Vstupy:** tag:Tag, jeho data ani UID se v těle nepoužijí.

**Výsledek:** Unit; případně debug redacted marker.

**Postup a invarianty:** Jen pod BuildConfig.DEBUG zapíše obecný marker. Není transceive ani identifikace senzoru.

**Vedlejší účinky:** Volitelné logování, žádná vlastní komunikace s tagem.

**Chyby a zotavení:** Nemá vlastní try/catch, protože vlastní tělo nic neparsuje.

**Volající a závislosti:** enablePassiveNfcInterceptor enableReaderMode.

**Čas a souběh:** Pozorovaný tag není důkaz čerstvé glukózy nebo funkčního monitorování.

**Pravidla:** [`CALC-ANDROID-NFC-LIFECYCLE`](../../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-935abeb071cc5a3d"></a>
### `MainActivity.onDestroy`

**ID:** `SYMBOL-935abeb071cc5a3d` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:617`.

```kotlin
override fun onDestroy()
```

Zruší čekající HC odpověď a uvolní vlastnictví pluginu pera při konci aktivity.

**Vstupy:** hcPermissionResult a novoPenPlugin.

**Výsledek:** Unit; pending HC=null, reference pluginu=null, zavolané super.onDestroy.

**Postup a invarianty:** Zkusí HC error HC_CANCELLED, výjimku této odpovědi pohltí. Vymaže pending, zavolá plugin.cleanup, zahodí plugin a pokračuje super.

**Vedlejší účinky:** Platformní odpověď, případné přímé vypnutí NFC přes cleanup. Není to výmaz již uložených zdravotních dat.

**Chyby a zotavení:** Plugin cleanup není zde obalen stejným catch jako HC odpověď; nativní výsledek všech ostatních rozpracovaných laboratorních handlerů se v tomto hooku jednotně nevyřizuje.

**Volající a závislosti:** Android lifecycle; NovoPenPlugin.cleanup a HC launcher state.

**Čas a souběh:** Dart Future, běžný cancel a destrukce aktivity mají odlišné cesty. Žádný nativní lifecycle test tímto popisem není přijatý.

**Pravidla:** [`CALC-ANDROID-HC-PERMISSIONS`](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions), [`CALC-ANDROID-NFC-LIFECYCLE`](../../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-d8a2d91f03acc526"></a>
### `MainActivity.runLibre3Activation`

**ID:** `SYMBOL-d8a2d91f03acc526` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:640`.

```kotlin
private fun runLibre3Activation(receiverId: Long, result: MethodChannel.Result)
```

Přepne reader mode na laboratorní aktivaci a předá tag jedné nativní obsluze.

**Vstupy:** receiverId:Long a Result; NfcAdapter.getDefaultAdapter aktuální aktivity.

**Výsledek:** Bez adaptéru NO_NFC, jinak pozdější výsledek z handleLibre3Tag.

**Postup a invarianty:** Zaregistruje callback libreActivation.tagDiscovered s NFC_V|NO_PLATFORM_SOUNDS. Neověřuje zde tag, stav senzoru ani délky odpovědi.

**Vedlejší účinky:** Změna NFC režimu; následná cesta může odeslat aktivní příkazy senzoru.

**Chyby a zotavení:** enableReaderMode v tomto helperu nemá vlastní catch. Není zde vlastní jednotný busy token nebo timeout celé laboratorní operace.

**Volající a závislosti:** libreNfc.methodCall runActivationSequence; debug tlačítko Kotlin přes Dart wrapper.

**Čas a souběh:** UI caller je pod kDebugMode, nativní registrace nemá stejnou podmínku. Žádná skutečná aktivace nebyla provedena.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation), [`CALC-ANDROID-NFC-LIFECYCLE`](../../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-e1e210891cf7d989"></a>
### `@event:libreActivation.tagDiscovered`

**ID:** `SYMBOL-e1e210891cf7d989` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:653`.

```kotlin
tag: Tag ->
```

Předá tag a kontext laboratorní aktivační obsluze.

**Vstupy:** Tag a zachycené receiverId,adapter,result.

**Výsledek:** handleLibre3Tag.

**Postup a invarianty:** Jedna delegace bez dalšího rozlišení typu.

**Vedlejší účinky:** Účinky aktivace podle helperu, včetně NFC příkazů.

**Chyby a zotavení:** Žádný vlastní catcher nebo generační token tohoto callbacku.

**Volající a závislosti:** runLibre3Activation enableReaderMode.

**Čas a souběh:** Zdrojově popsané, bez fyzické aktivace.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-29bf4685162be332"></a>
### `MainActivity.handleLibre3Tag`

**ID:** `SYMBOL-29bf4685162be332` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:661`.

```kotlin
private fun handleLibre3Tag(
        tag: Tag,
        receiverId: Long,
        adapter: NfcAdapter,
        result: MethodChannel.Result,
    )
```

Provede dvoukrokovou laboratorní NFC komunikaci a převede odpověď na metadata pro Dart.

**Vstupy:** Tag,receiverId,NfcAdapter,Result; hodiny telefonu a NfcV.

**Výsledek:** UI success mapa s vnitřním success=true/false; při nevhodném tagu result.error NOT_NFCV přes finishReaderMode.

**Postup a invarianty:** Připojí NfcV a pošle A1 s výrobcem07 přes transceiveWithRetry. Po A5 strip při flagu 0 a>=25 čte state z pozice 15; pouze state 1 zvolí A8, jinak A0. Při chybě/parsing failure přesto zůstane default A0. Sestaví timestamp=epochseconds−1,low32 receiver a CRC přes buildActivationCmd. Druhá odpověď po strip musí mít flag 0 a>=17; vybere BLE MAC/PIN a raw responsehex. Odpověď neověřuje vráceným CRC.

**Vedlejší účinky:** Skutečné NFC příkazy při runtime, raw bytes/identifikátory v datové odpovědi. V docs se používají výhradně syntetické údaje; žádný sensor nebyl osloven.

**Chyby a zotavení:** Flag1 i jiný nesprávný flag/krátká odpověď vytvoří Exception; catch vrací result.success mapu s success=false a logem, ne nutně PlatformException. Finally close,disable a obnova pasivního NFC; disable nemá další místní catch.

**Volající a závislosti:** runLibre3Activation callback; helpery strip,CRC,stateName,bytehex a UI reply callbacky. Debug driver může uložit vrácené credentials do nastavení.

**Čas a souběh:** UI odpověď se plánuje před závěrečným finally úklidem. Čas a případné nastavení stavu skutečného senzoru nejsou ověřené. Čistý predikát isActivationError je jiný, nyní nevolaný helper.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation), [`CALC-LIBRE-LAB-BYTE-FRAME`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-byte-frame).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-79249c2acf2026b4"></a>
### `@event:libreActivation.formatMacOctet`

**ID:** `SYMBOL-79249c2acf2026b4` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:751`.

```kotlin
{ ... }
```

Formátuje oktet obrácené BLE adresy do velkého hex textu.

**Vstupy:** Byte z bleMac.reversedArray.

**Výsledek:** String %02X pro joinToString(:).

**Postup a invarianty:** Formátování každé položky; pořadí obrací nadřazená operace.

**Vedlejší účinky:** Pouze reprezentace identifikátoru v paměti.

**Chyby a zotavení:** Není maskováním nebo hashováním; do veřejného příkladu patří syntetická adresa.

**Volající a závislosti:** handleLibre3Tag po 0flag a dostatečné délce.

**Čas a souběh:** Raw identifikátor se vrací do Dart, logcat text může být zvlášť redacted.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-dd84dd55cec0f162"></a>
### `@event:libreActivation.formatPinByte`

**ID:** `SYMBOL-dd84dd55cec0f162` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:752`.

```kotlin
{ ... }
```

Formátuje jeden bajt BLE PIN do mezery odděleného hex řetězce.

**Vstupy:** Byte z vybraných odpovědních pozic 7..10.

**Výsledek:** String %02x.

**Postup a invarianty:** joinToString s mezerou nad čtyřmi bajty.

**Vedlejší účinky:** Vytváří raw credential text do datového výsledku.

**Chyby a zotavení:** Redacted popisek logu neznamená, že datová odpověď tento údaj neobsahuje.

**Volající a závislosti:** handleLibre3Tag při úspěšné formátové kontrole.

**Čas a souběh:** Žádná skutečná credential se při dokumentaci nenačítala.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-684f794086537825"></a>
### `@event:libreActivation.deliverSuccess`

**ID:** `SYMBOL-684f794086537825` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:759`.

```kotlin
{ ... }
```

Vrátí úspěšnou laboratorní formátovou odpověď do Flutteru.

**Vstupy:** Zachycené MAC,PIN,raw responsehex,patchInfo[14],cmd a logLines.

**Výsledek:** result.success mapa s success=true.

**Postup a invarianty:** Předá všechna uvedená pole včetně raw bytes reprezentací; není to zápis CGM.

**Vedlejší účinky:** Platformní odpověď.

**Chyby a zotavení:** Úspěch formátu není CRC ověření, klinická validace nebo garantovaný pozdější BLE handshake.

**Volající a závislosti:** handleLibre3Tag přes runOnUiThread.

**Čas a souběh:** Naplánováno před finallyclose/disable/restore.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-cfa6d6fd8f0a9b5c"></a>
### `@event:libreActivation.deliverFailure`

**ID:** `SYMBOL-cfa6d6fd8f0a9b5c` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:776`.

```kotlin
{ ... }
```

Vrátí laboratorní neúspěch jako datovou mapu s success=false.

**Vstupy:** Exceptionmessage,raw responses a dosavadnílog.

**Výsledek:** result.success mapa s vnitřním success=false.

**Postup a invarianty:** Není to result.error. Dart wrapper musí přečíst vnitřní success a error.

**Vedlejší účinky:** Platformní odpověď s diagnostikou.

**Chyby a zotavení:** Přítomnost success obálky neznamená úspěšnou aktivaci.

**Volající a závislosti:** Catch handleLibre3Tag přes runOnUiThread.

**Čas a souběh:** Naplánované dokončení a úklid NFC jsou oddělené kroky.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-c172935ca24f2c8e"></a>
### `MainActivity.runGen2SingleCmd`

**ID:** `SYMBOL-c172935ca24f2c8e` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:800`.

```kotlin
private fun runGen2SingleCmd(
        result: MethodChannel.Result,
        label: String,
        @Suppress("UNUSED_PARAMETER") cmd: ByteArray, // ignored — we build variants
    )
```

Vyzkouší čtyři byte varianty jednoho laboratorního subcommandu a vrátí diagnostický log.

**Vstupy:** Result,label a parametr cmd, který je v těle výslovně ignorovaný.

**Výsledek:** Bez adaptéru NO_NFC, nevhodný tag NOT_NFCV; jinak UI success mapa log, i při FATAL textu.

**Postup a invarianty:** Label readAttribute volí 22, ostatní 20. Po Inventory postupně zkusí A1+mfg+sub,A1+sub+mfg,A1+sub,sub+mfg. Nezastaví na prvnímOK. U odpovědí zapisuje také jednotlivé bajty. Za datovýOK považuje first 0 a size>2; shrne první takovou variantu.

**Vedlejší účinky:** Aktivní NFC příkazy a vytvoření logu s raw odpovědními bajty. Není to běžná uživatelská CGM cesta.

**Chyby a zotavení:** tryTransceive vracínull při flag-error/transportní chybě; outer Exception se mění na FATAL v logu. Finally close/disable/restore. Prázdný resp může helper označitOK, souhrn ho ale klasifikuje jako neurčitý.

**Volající a závislosti:** libreNfc.methodCall gen2ReadAttribute/Challenge; debug tlačítka0x22/0x20 přes Dart wrapper.

**Čas a souběh:** Každá varianta proběhne samostatně; reconnect uvnitř tryTransceive neznamená znovuodeslání téhož příkazu.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-d5670aae61d01f4b"></a>
### `@event:gen2.tagDiscovered`

**ID:** `SYMBOL-d5670aae61d01f4b` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:818`.

```kotlin
tag: Tag ->
```

Provede čtyři varianty laboratorního Gen2 příkazu nad objeveným tagem.

**Vstupy:** Tag,adapter,result,label a subcommand.

**Výsledek:** UI odpověď log nebo NOT_NFCV.

**Postup a invarianty:** Ověří NfcV,connect,Inventory,čtyři varianty a souhrn firstOK. Nenulové response může rozepsat na bajty; i úspěch první varianty neukončí další testy.

**Vedlejší účinky:** Aktivní NFC,případný reconnect a raw log.

**Chyby a zotavení:** Outer Exception přidáFATAL, finallyclose/disable/restore a potom success(log). Nesprávný typ tagu končí vlastním UI error callbackem.

**Volající a závislosti:** runGen2SingleCmd reader callback.

**Čas a souběh:** Žádná varianta nebyla vykonaná na senzoru; výsledek není podporovaný CGM kontrakt.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-8c80ed9fa9ff8edc"></a>
### `@event:gen2.rejectNonNfcV`

**ID:** `SYMBOL-8c80ed9fa9ff8edc` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:823`.

```kotlin
{ ... }
```

Odpoví chybou na tag nevhodného typu pro Gen2 test.

**Vstupy:** Result z původního požadavku.

**Výsledek:** NOT_NFCV,Not ISO15693.

**Postup a invarianty:** runOnUiThread result.error po pokusu o disable a restore.

**Vedlejší účinky:** Platformní chyba, bez čtení.

**Chyby a zotavení:** Nemá vlastní další catcher kolem reply.

**Volající a závislosti:** gen2.tagDiscovered větev tech==null.

**Čas a souběh:** Vrací se před hlavním pokusem komunikace.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-76e3696f0a4adfb9"></a>
### `@event:gen2.deliverLog`

**ID:** `SYMBOL-76e3696f0a4adfb9` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:912`.

```kotlin
{ ... }
```

Předá dokončený Gen2 diagnostický log do Flutteru.

**Vstupy:** MutableList log po ukončení readeru.

**Výsledek:** result.success(mapOf(log)).

**Postup a invarianty:** Nevyhodnocuje text firstOK/FATAL na další oddělený Boolean.

**Vedlejší účinky:** Platformní odpověď.

**Chyby a zotavení:** Success obálka může obsahovat pouze chyby aFATAL text.

**Volající a závislosti:** Konec gen2.tagDiscovered přes runOnUiThread.

**Čas a souběh:** Doručení logu není důkaz platného měření.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-0768e0fb66edd9a0"></a>
### `MainActivity.runLibre3Diagnostic`

**ID:** `SYMBOL-0768e0fb66edd9a0` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:938`.

```kotlin
private fun runLibre3Diagnostic(result: MethodChannel.Result)
```

Provede vývojový Gen2 protokolový pokus a vlastní heuristické dekódování raw hodnot.

**Vstupy:** Result,NfcV tag,UID z tagu a několik desítek načtených bloků; lokální agingFactor,sensorStatus,readBlock,u16le.

**Výsledek:** UI success mapa log; text může obsahovat FATAL nebo vlastní vypočtené glukózové hodnoty, nejde o automaticky uložené validní CGM měření.

**Postup a invarianty:** V callbacku vytvoří auth pro 1A/1E, připojí tag, A1+unlock, čte bloky 0..43. Vybere čas/stav/impedanci,gain default 920 nebo block3offset4. Z bufferů sestaví 16 trend a 32 history záznamů, vlastní teplotní a aging přepočet, filtry a souhrn. Nakonec zkusí enableStreaming1E; není to pasivní read-only sonda senzoru.

**Vedlejší účinky:** Aktivní NFC příkazy, čekání 50/15ms, raw diagnostika a odvozená čísla. Žádný takový přenos se při dokumentaci nespustil.

**Chyby a zotavení:** Neúspěšné bloky mohou zůstat nulové. Chybějící sensorTime dává 0 a koeficient 1.10; není samostatnou stop bránou. Nulový čas sám nezpůsobí záporný ring index, protože výběr přičítá rozměr kruhu. Jiné zachycené chyby přejdou do FATAL logu a závěrečný handler přesto vrací success(log).

**Současný kód** (HEAD `b035f4456` = APK 1.46.0+60, nainstalované u majitele 12. 11. 2026; soubor je beze změny i ve vydaných APK 1.46.1+61 a 1.46.2+62, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62; je i ve vydaném APK 1.44.0+58): Převod odvozených hodnot na mmol/l v trendových i historických záznamech dělí konstantou `MGDL_NA_MMOL = 18.0` (rozhodnutí z 27. 10. 2026; dříve 18,0182). Doc-komentář už neuvádí sériové číslo ani UID konkrétního senzoru (MD-2).

**Volající a závislosti:** libreNfc.methodCall runDiagnostic přes DebugPage Diag; Libre2Auth a lokální decode callbacky.

**Čas a souběh:** Současný historický název metody neurčuje podporovaný model nebo klinickou validitu. Zdrojový debug gate a vlastní heuristiky jsou výslovné. Nově se vykonal jen vybraný původní aging helper v samostatném obalu.

**Pravidla:** [`CALC-LIBRE-LAB-ADC`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-adc), [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality), [`CALC-LIBRE-LAB-AGING`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-aging), [`CALC-LIBRE-LAB-AUTH`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-auth), [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-b301667849495a25"></a>
### `MainActivity.runLibre3Diagnostic.agingFactor`

**ID:** `SYMBOL-b301667849495a25` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:948`.

```kotlin
fun agingFactor(sensorTimeMin: Int): Double
```

Vybere vlastní koeficient podle relativního stáří senzoru v minutách.

**Vstupy:** sensorTimeMin:Int; days=sensorTimeMin/1440.0.

**Výsledek:** Double podle pevné tabulky prahů.

**Postup a invarianty:** days<1→1.10;<2→1.07;<3→1.05;<4→1.03;<5→1.02;<7→1.01;<10→1.005;jinak 1.00. Přesná hranice patří další větvi; záporný čas projde první větví.

**Vedlejší účinky:** Čistý výpočet bez I/O.

**Chyby a zotavení:** Žádná vlastní brána neplatného stáří. Úspěch výpočtu neodůvodňuje tyto koeficienty biologicky nebo klinicky.

**Volající a závislosti:** runLibre3Diagnostic metadata a následný rawADC přepočet.

**Čas a souběh:** 16 nezávisle vypsaných časových hranic ověřilo původní literal body v explicitním JVM obalu; celé NFC ani klinické měření neověřené.

**Pravidla:** [`CALC-LIBRE-LAB-AGING`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-aging).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-aging-minute--1`](main-kontroly.md#check-android-main-pure-aging-minute--1), [`CHECK-ANDROID-MAIN-PURE-aging-minute-0`](main-kontroly.md#check-android-main-pure-aging-minute-0), [`CHECK-ANDROID-MAIN-PURE-aging-minute-10079`](main-kontroly.md#check-android-main-pure-aging-minute-10079), [`CHECK-ANDROID-MAIN-PURE-aging-minute-10080`](main-kontroly.md#check-android-main-pure-aging-minute-10080), [`CHECK-ANDROID-MAIN-PURE-aging-minute-1439`](main-kontroly.md#check-android-main-pure-aging-minute-1439), [`CHECK-ANDROID-MAIN-PURE-aging-minute-14399`](main-kontroly.md#check-android-main-pure-aging-minute-14399), [`CHECK-ANDROID-MAIN-PURE-aging-minute-1440`](main-kontroly.md#check-android-main-pure-aging-minute-1440), [`CHECK-ANDROID-MAIN-PURE-aging-minute-14400`](main-kontroly.md#check-android-main-pure-aging-minute-14400), [`CHECK-ANDROID-MAIN-PURE-aging-minute-2879`](main-kontroly.md#check-android-main-pure-aging-minute-2879), [`CHECK-ANDROID-MAIN-PURE-aging-minute-2880`](main-kontroly.md#check-android-main-pure-aging-minute-2880), [`CHECK-ANDROID-MAIN-PURE-aging-minute-4319`](main-kontroly.md#check-android-main-pure-aging-minute-4319), [`CHECK-ANDROID-MAIN-PURE-aging-minute-4320`](main-kontroly.md#check-android-main-pure-aging-minute-4320), [`CHECK-ANDROID-MAIN-PURE-aging-minute-5759`](main-kontroly.md#check-android-main-pure-aging-minute-5759), [`CHECK-ANDROID-MAIN-PURE-aging-minute-5760`](main-kontroly.md#check-android-main-pure-aging-minute-5760), [`CHECK-ANDROID-MAIN-PURE-aging-minute-7199`](main-kontroly.md#check-android-main-pure-aging-minute-7199), [`CHECK-ANDROID-MAIN-PURE-aging-minute-7200`](main-kontroly.md#check-android-main-pure-aging-minute-7200).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-3ff5019ec57a58ad"></a>
### `MainActivity.runLibre3Diagnostic.sensorStatus`

**ID:** `SYMBOL-3ff5019ec57a58ad` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:958`.

```kotlin
fun sensorStatus(code: Int): String =
```

Přeloží stavový bajt metadat diagnostického bloku na vývojový text.

**Vstupy:** code:Int z block0[4], při chybějícím poli default 0.

**Výsledek:** `1 → NotStarted`, `2 → Starting`, `3 → Active`, `4 → Expired`, `5 → Shutdown`, `6 → Error`; ostatní `Unknown(hex)`.

**Postup a invarianty:** Pevné when větve s texty a některými symboly. Nemění filtry ADC; i status Error sám neblokuje dosud sestavené číselné hodnoty.

**Vedlejší účinky:** Pouze text do diagnostiky.

**Chyby a zotavení:** Není univerzální mapa všech stavových polí; sensorStateName a libre3StateName patří jiným konkrétním polím.

**Volající a závislosti:** runLibre3Diagnostic metadata/souhrn.

**Čas a souběh:** Zdrojový přezkum; systémové vykreslení nebo správnost stavu fyzického senzoru neověřené.

**Pravidla:** [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-c3291cf19fcb0c1e"></a>
### `@event:sensorDiagnostic.tagDiscovered`

**ID:** `SYMBOL-c3291cf19fcb0c1e` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:966`.

```kotlin
tag: Tag ->
```

Řídí laboratorní unlock, čtení bloků a vlastní raw výpočty pro jeden NfcV tag.

**Vstupy:** Tag,adapter,result; UID a kolekce bloků.

**Výsledek:** Log s metadaty,heuristickými hodnotami a případnými chybami.

**Postup a invarianty:** Po typeguard připraví auth1A/1E, pak connect,unlock a44bloků. Vlastní buffery,decode,filtry,stabilita a souhrn; na konci také enableStreaming1E. Auth příprava leží před hlavním try komunikace.

**Vedlejší účinky:** NFC příkazy,čekání a sestavení diagnostiky; žádný zde doložený DB import.

**Chyby a zotavení:** Chyby bloků mohou zůstat jako null a nulové části bufferů. Nulový čas není automatický out-of-range index nebo stop. Jiné zachycené Exception→FATALlog; závěrečnýsuccess(log) není kvalifikaceCGM.

**Volající a závislosti:** runLibre3Diagnostic enableReaderMode; lokálnídecode funkce a callbacky.

**Čas a souběh:** Vývojový kDebugMode caller, bez fyzického senzoru nebo klinického převzetí.

**Pravidla:** [`CALC-LIBRE-LAB-ADC`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-adc), [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality), [`CALC-LIBRE-LAB-AGING`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-aging), [`CALC-LIBRE-LAB-AUTH`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-auth).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-53dcdf571c53a8c5"></a>
### `@event:sensorDiagnostic.rejectNonNfcV`

**ID:** `SYMBOL-53dcdf571c53a8c5` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:971`.

```kotlin
{ ... }
```

Odmítne nevhodný typ tagu v laboratorním raw čtení.

**Vstupy:** Result po detekci tech==null.

**Výsledek:** NOT_NFCV,NotISO15693.

**Postup a invarianty:** Po disable/restore naplánuje platformní error a callback se vrátí.

**Vedlejší účinky:** Platformní odpověď bez čtení bloků.

**Chyby a zotavení:** Bez vlastní další chyby nad reply.

**Volající a závislosti:** sensorDiagnostic.tagDiscovered typeguard.

**Čas a souběh:** Zdrojově popsané, ne nativně vykonané.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-e28c8067e589067e"></a>
### `MainActivity.runLibre3Diagnostic.readBlock`

**ID:** `SYMBOL-e28c8067e589067e` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:986`.

```kotlin
fun readBlock(blk: Int): ByteArray?
```

Načte jeden laboratorní NFC blok a odstraní jednoduchou odpovědní obálku.

**Vstupy:** blk:Int a uzavřený tech:NfcV.

**Výsledek:** Payload po strip a úvodním 0 flagu, nebo null.

**Postup a invarianty:** Transceive bytes02,20,blk.toByte. Exception transportu→null. Poté stripLeadingA5, požaduje neprázdný obsah a first 0; vrátí zbytek.

**Vedlejší účinky:** Jedna NFC výměna při skutečném runtime. Dokumentační sada tuto lokální funkci nevolala.

**Chyby a zotavení:** Neověřuje CRC nebo přesnou délku block data. Null vede v nadřazené kolekci k chybějícímu bloku, ne automaticky k ukončení celého čtení.

**Volající a závislosti:** runLibre3Diagnostic smyčka 44 bloků.

**Čas a souběh:** Každá iterace má další 15ms sleep; není to časové rozlišení CGM záznamu.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport), [`CALC-LIBRE-LAB-ADC`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-adc).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-448d5116ee487c83"></a>
### `MainActivity.runLibre3Diagnostic.u16le`

**ID:** `SYMBOL-448d5116ee487c83` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:995`.

```kotlin
fun u16le(data: ByteArray, off: Int): Int =
```

Složí dvoubajtové little-endian pole laboratorního raw bufferu.

**Vstupy:** data:ByteArray,off:Int.

**Výsledek:** Int 0..65535.

**Postup a invarianty:** data[off]&FF OR ((data[off+1]&FF)<<8).

**Vedlejší účinky:** Čisté čtení pole.

**Chyby a zotavení:** Nemá vlastní mez délky nebo catch; nedostatek bajtů propadne do nadřazené diagnostiky.

**Volající a závislosti:** Metadata a trend/history decode runLibre3Diagnostic.

**Čas a souběh:** Odlišné pořadí než big-endian parser NovoPen; nesmějí se zaměnit jen podle podobného názvu.

**Pravidla:** [`CALC-LIBRE-LAB-ADC`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-adc).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-LAB-ADC-nominal-mgdlFinal`](main-kontroly.md#check-android-main-lab-adc-nominal-mgdlfinal), [`CHECK-ANDROID-MAIN-LAB-ADC-nominal-mgdlRaw`](main-kontroly.md#check-android-main-lab-adc-nominal-mgdlraw), [`CHECK-ANDROID-MAIN-LAB-ADC-nominal-mmol`](main-kontroly.md#check-android-main-lab-adc-nominal-mmol), [`CHECK-ANDROID-MAIN-LAB-ADC-nominal-skin`](main-kontroly.md#check-android-main-lab-adc-nominal-skin), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-mgdlFinal`](main-kontroly.md#check-android-main-lab-adc-skin-above-edge-mgdlfinal), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-mgdlRaw`](main-kontroly.md#check-android-main-lab-adc-skin-above-edge-mgdlraw), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-mmol`](main-kontroly.md#check-android-main-lab-adc-skin-above-edge-mmol), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-skin`](main-kontroly.md#check-android-main-lab-adc-skin-above-edge-skin), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-mgdlFinal`](main-kontroly.md#check-android-main-lab-adc-skin-edge-mgdlfinal), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-mgdlRaw`](main-kontroly.md#check-android-main-lab-adc-skin-edge-mgdlraw), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-mmol`](main-kontroly.md#check-android-main-lab-adc-skin-edge-mmol), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-skin`](main-kontroly.md#check-android-main-lab-adc-skin-edge-skin), [`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-mgdlFinal`](main-kontroly.md#check-android-main-lab-adc-temperature-and-aging-mgdlfinal), [`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-mgdlRaw`](main-kontroly.md#check-android-main-lab-adc-temperature-and-aging-mgdlraw), [`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-mmol`](main-kontroly.md#check-android-main-lab-adc-temperature-and-aging-mmol), [`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-skin`](main-kontroly.md#check-android-main-lab-adc-temperature-and-aging-skin), [`CHECK-ANDROID-MAIN-LAB-history-truncated-slot-null-count`](main-kontroly.md#check-android-main-lab-history-truncated-slot-null-count), [`CHECK-ANDROID-MAIN-LAB-trend-truncated-buffer-throws`](main-kontroly.md#check-android-main-lab-trend-truncated-buffer-throws).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-47f5af58d75f4deb"></a>
### `MainActivity.runLibre3Diagnostic.GR`

**ID:** `SYMBOL-47f5af58d75f4deb` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1061`.

```kotlin
data class GR(
                        val idx: Int, val raw: Int,
                        val mgdlRaw: Double, val mgdlFinal: Double, val mmol: Double,
                        val tempC: Double, val status: Int, val minAgo: Int,
                        val isSkin: Boolean,
                    )
```

Uchová jeden vlastní laboratorně dekódovaný trend/history vzorek.

**Vstupy:** idx,raw,mgdlRaw,mgdlFinal,mmol,tempC,status,minAgo,isSkin.

**Výsledek:** Datová třída s předanými hodnotami a generovaným rozhraním.

**Postup a invarianty:** Pouze uchová raw i odvozené hodnoty. Konstrukce nemá validační odmítnutí podle statusu, rozsahu nebo klinické kvality.

**Vedlejší účinky:** Lokální alokace, bez databáze.

**Chyby a zotavení:** Existence instance neznamená použitelné nebo skutečné CGM měření.

**Volající a závislosti:** sensorDiagnostic.decodeTrendRecord a decodeHistoryRecord; filtry a souhrn diagnostiky.

**Čas a souběh:** minAgo je odvozená pozice v kruhu nebo násobek 15 minut; není samostatně ověřený timestamp měření.

**Pravidla:** [`CALC-LIBRE-LAB-ADC`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-adc), [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-5940311b320f4869"></a>
### `MainActivity.runLibre3Diagnostic.GR.<init>`

**ID:** `SYMBOL-5940311b320f4869` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1061`.

```kotlin
(
                        val idx: Int, val raw: Int,
                        val mgdlRaw: Double, val mgdlFinal: Double, val mmol: Double,
                        val tempC: Double, val status: Int, val minAgo: Int,
                        val isSkin: Boolean,
                    )
```

Vytvoří datový kontejner konkrétního laboratorního vzorku.

**Vstupy:** Stejných devět polí jako GR: raw/odvozené hodnoty včetně jednotek mg/dL,mmol/l,°C a relativních minut.

**Výsledek:** Nová GR bez dalších kontrol.

**Postup a invarianty:** Přiřadí parametry. Validitu a třídění zajišťuje až samostatná logika nad seznamem.

**Vedlejší účinky:** Pouze paměť.

**Chyby a zotavení:** Neověřuje chybějící bloky,status ani správnost vlastních kalibračních koeficientů.

**Volající a závislosti:** Dva decode callbacky runLibre3Diagnostic.

**Čas a souběh:** Pro každý raw slot nový objekt; žádné přepočítání timestampu samotným konstruktorem.

**Pravidla:** [`CALC-LIBRE-LAB-ADC`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-adc).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-32badb3617e94987"></a>
### `@event:sensorDiagnostic.decodeTrendRecord`

**ID:** `SYMBOL-32badb3617e94987` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1073`.

```kotlin
idx ->
```

Dekóduje jeden ze šestnácti raw trend slotů vlastní teplotní rovnicí.

**Vstupy:** idx 0..15,trendStream96B,gain,aging,trendLatest.

**Výsledek:** GR s rawADC,teplotou,mg/dL,mmol/l,status a odvozenými minutami.

**Postup a invarianty:** off=idx*6; u16le pro tempRaw,rawADC,status. tempC=tempRaw/10,skin=tempC>32. rawMgdl=ADC*gain/8000; final=raw*(1+0.02*(35-tempC))*aging; mmol=final/MGDL_NA_MMOL, kde MGDL_NA_MMOL=18.0; minAgo=(trendLatest-idx+16)%16.

**Vedlejší účinky:** Pouze lokální výpočty aGR. Není to lékařsky odůvodněná kalibrace senzoru.

**Chyby a zotavení:** Neověřuje status,CRC,zdroj chybějících bloků ani čerstvost. Rozsah/skin se uplatní až při následujícím výběru.

**Volající a závislosti:** runLibre3Diagnostic Array(16) initializer.

**Čas a souběh:** Stáří je pozice v kruhu, ne samostatně ověřený timestamp.

**Pravidla:** [`CALC-LIBRE-LAB-ADC`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-adc), [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-LAB-ADC-nominal-mgdlFinal`](main-kontroly.md#check-android-main-lab-adc-nominal-mgdlfinal), [`CHECK-ANDROID-MAIN-LAB-ADC-nominal-mgdlRaw`](main-kontroly.md#check-android-main-lab-adc-nominal-mgdlraw), [`CHECK-ANDROID-MAIN-LAB-ADC-nominal-mmol`](main-kontroly.md#check-android-main-lab-adc-nominal-mmol), [`CHECK-ANDROID-MAIN-LAB-ADC-nominal-skin`](main-kontroly.md#check-android-main-lab-adc-nominal-skin), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-mgdlFinal`](main-kontroly.md#check-android-main-lab-adc-skin-above-edge-mgdlfinal), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-mgdlRaw`](main-kontroly.md#check-android-main-lab-adc-skin-above-edge-mgdlraw), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-mmol`](main-kontroly.md#check-android-main-lab-adc-skin-above-edge-mmol), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-above-edge-skin`](main-kontroly.md#check-android-main-lab-adc-skin-above-edge-skin), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-mgdlFinal`](main-kontroly.md#check-android-main-lab-adc-skin-edge-mgdlfinal), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-mgdlRaw`](main-kontroly.md#check-android-main-lab-adc-skin-edge-mgdlraw), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-mmol`](main-kontroly.md#check-android-main-lab-adc-skin-edge-mmol), [`CHECK-ANDROID-MAIN-LAB-ADC-skin-edge-skin`](main-kontroly.md#check-android-main-lab-adc-skin-edge-skin), [`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-mgdlFinal`](main-kontroly.md#check-android-main-lab-adc-temperature-and-aging-mgdlfinal), [`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-mgdlRaw`](main-kontroly.md#check-android-main-lab-adc-temperature-and-aging-mgdlraw), [`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-mmol`](main-kontroly.md#check-android-main-lab-adc-temperature-and-aging-mmol), [`CHECK-ANDROID-MAIN-LAB-ADC-temperature-and-aging-skin`](main-kontroly.md#check-android-main-lab-adc-temperature-and-aging-skin), [`CHECK-ANDROID-MAIN-LAB-current-first-skin-can-be-15min-old`](main-kontroly.md#check-android-main-lab-current-first-skin-can-be-15min-old), [`CHECK-ANDROID-MAIN-LAB-missing-data-no-skin-output`](main-kontroly.md#check-android-main-lab-missing-data-no-skin-output), [`CHECK-ANDROID-MAIN-LAB-trend-truncated-buffer-throws`](main-kontroly.md#check-android-main-lab-trend-truncated-buffer-throws).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-90735c1fab534273"></a>
### `@event:sensorDiagnostic.orderTrendRing`

**ID:** `SYMBOL-90735c1fab534273` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1090`.

```kotlin
i ->
```

Seřadí trend sloty od vypočteného posledního směrem do historie.

**Vstupy:** i0..15,trendAll a trendLatest.

**Výsledek:** trendAll[(trendLatest-i+16)%16].

**Postup a invarianty:** Přičte rozměr kruhu před remainder. Pro sensorTime0 je trendLatest−1, ale výsledné sloty jsou stále 0..15.

**Vedlejší účinky:** Pouze reference naexistujícíGR, bez datovéhočtení.

**Chyby a zotavení:** Správný index není důkaz validního sensorTime nebo platného vzorku; nula metadat se sama neodmítá.

**Volající a závislosti:** runLibre3Diagnostic trendSorted map.

**Čas a souběh:** Pořadí a nejnovějšívybranýskin neznamená zaručeně současné měření.

**Pravidla:** [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-LAB-all-u16-times-ring-bounds`](main-kontroly.md#check-android-main-lab-all-u16-times-ring-bounds), [`CHECK-ANDROID-MAIN-LAB-current-first-skin-can-be-15min-old`](main-kontroly.md#check-android-main-lab-current-first-skin-can-be-15min-old), [`CHECK-ANDROID-MAIN-LAB-zero-time-trend-ring`](main-kontroly.md#check-android-main-lab-zero-time-trend-ring).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-810e4710d58931ff"></a>
### `@event:sensorDiagnostic.selectSkinTemperature`

**ID:** `SYMBOL-810e4710d58931ff` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1116`.

```kotlin
{ ... }
```

Vybere teploty nejvýše pěti již přijatých skin vzorků pro stabilitu.

**Vstupy:** GR z skinTrend.take(5).

**Výsledek:** tempC:Double.

**Postup a invarianty:** Pouze extrakce teploty; velikost >= 3 a rozdíl < 3 se vyhodnotí v okolním bloku.

**Vedlejší účinky:** Bez změny vzorků.

**Chyby a zotavení:** Stabilita nevyřadí již vybrané glukózy a nepředstavuje klinickou kvalifikaci.

**Volající a závislosti:** runLibre3Diagnostic teplotnístabilita.

**Čas a souběh:** Dalšívzorky za prvními pěti se do této stability nezahrnou.

**Pravidla:** [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-LAB-stability-below-three`](main-kontroly.md#check-android-main-lab-stability-below-three), [`CHECK-ANDROID-MAIN-LAB-stability-difference-three-excluded`](main-kontroly.md#check-android-main-lab-stability-difference-three-excluded), [`CHECK-ANDROID-MAIN-LAB-stability-only-first-five`](main-kontroly.md#check-android-main-lab-stability-only-first-five), [`CHECK-ANDROID-MAIN-LAB-stability-three-equal`](main-kontroly.md#check-android-main-lab-stability-three-equal).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-63b840fecba994f1"></a>
### `@event:sensorDiagnostic.formatSkinTemperature`

**ID:** `SYMBOL-63b840fecba994f1` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1119`.

```kotlin
{ ... }
```

Formátuje teplotu skin výpisu na jedno desetinné místo.

**Vstupy:** Double z skinTemps.

**Výsledek:** String %.1f.

**Postup a invarianty:** joinToString default oddělovač, připojení jednotky až v okolním textu.

**Vedlejší účinky:** Pouze textlogu.

**Chyby a zotavení:** Zaokrouhlený text nemění hodnotu použitou pro maxDiff.

**Volající a závislosti:** Stabilitnílog runLibre3Diagnostic.

**Čas a souběh:** Formátování JVM/Android a čitelnost fontu nejsou nově převzaté.

**Pravidla:** [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-405683bf3b2d3ea3"></a>
### `@event:sensorDiagnostic.formatAmbientTemperature`

**ID:** `SYMBOL-405683bf3b2d3ea3` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1128`.

```kotlin
{ ... }
```

Formátuje teplotu ambient vzorku v diagnostickém textu.

**Vstupy:** GR z ambientTrend.

**Výsledek:** String %.1f z tempC.

**Postup a invarianty:** Nevyhodnocuje nové pravidlo pro glukózu; ambient filtr je v okolní smyčce.

**Vedlejší účinky:** Pouze text.

**Chyby a zotavení:** Označení ambient není nezávisle ověřené fyzické měření tepelného toku.

**Volající a závislosti:** runLibre3Diagnostic ambientTrend.joinToString.

**Čas a souběh:** Následný heatFlux text je rozdíl prvníchskin/ambient teplot, ne kalibrovaná fyzikální veličina.

**Pravidla:** [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-a276055dd4740e92"></a>
### `@event:sensorDiagnostic.decodeHistoryRecord`

**ID:** `SYMBOL-a276055dd4740e92` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1144`.

```kotlin
i ->
```

Dekóduje jeden ze třiceti dvou historických slotů stejné vlastní ADC rovnice.

**Vstupy:** i0..31,histLatest,histStream192B,gain,aging.

**Výsledek:** GR nebo null při nedostupném 6B rozsahu.

**Postup a invarianty:** idx=(histLatest-i+32)%32,off=idx*6; po délkovém guardu stejné u16le/teplota/ADC přepočty jako trend, včetně mmol=final/MGDL_NA_MMOL, kde MGDL_NA_MMOL=18.0. minAgo=i*15; na konci listfilterNotNull.

**Vedlejší účinky:** Pouze lokální data a výpočty.

**Chyby a zotavení:** Status sám nefiltruje a relativní minuty nejsou přesný čas. Tento callback neprovádí opravu chybějícího bloku.

**Volající a závislosti:** runLibre3Diagnostic histSorted map.

**Čas a souběh:** Pro sensorTime0 dává celočíselné (−1)/15 nulu, history index zůstává vmezích.

**Pravidla:** [`CALC-LIBRE-LAB-ADC`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-adc), [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-LAB-all-u16-times-ring-bounds`](main-kontroly.md#check-android-main-lab-all-u16-times-ring-bounds), [`CHECK-ANDROID-MAIN-LAB-history-final-mgdl`](main-kontroly.md#check-android-main-lab-history-final-mgdl), [`CHECK-ANDROID-MAIN-LAB-history-last-relative-minutes`](main-kontroly.md#check-android-main-lab-history-last-relative-minutes), [`CHECK-ANDROID-MAIN-LAB-history-mmol`](main-kontroly.md#check-android-main-lab-history-mmol), [`CHECK-ANDROID-MAIN-LAB-history-truncated-slot-null-count`](main-kontroly.md#check-android-main-lab-history-truncated-slot-null-count), [`CHECK-ANDROID-MAIN-LAB-zero-time-history-ring`](main-kontroly.md#check-android-main-lab-zero-time-history-ring).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-d8b141cbd9f44784"></a>
### `@event:sensorDiagnostic.selectSkinGlucose`

**ID:** `SYMBOL-d8b141cbd9f44784` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1179`.

```kotlin
{ ... }
```

Vybere již filtrované mmol hodnoty pro vývojový průměr a rozsah.

**Vstupy:** GR ze skinTrend.

**Výsledek:** mmol:Double.

**Postup a invarianty:** Pouze extrakce hodnoty; okolní average/min/max jsou z aktuálního seznamu skinTrend.

**Vedlejší účinky:** Bez nové validace nebo zápisu.

**Chyby a zotavení:** Průměr/rozsah těchto odhadů není statistika schváleného CGM zdroje.

**Volající a závislosti:** runLibre3Diagnostic souhrn při neprázdném skinTrend.

**Čas a souběh:** První skin může být staršíslot; výrazCURRENT není sám čerstvostní bránou.

**Pravidla:** [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-927b92167a01712f"></a>
### `@event:sensorDiagnostic.deliverLog`

**ID:** `SYMBOL-927b92167a01712f` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1218`.

```kotlin
{ ... }
```

Vrátí kompletní laboratorní log přes platformní success.

**Vstupy:** Log po pokusu o close/disable/restore.

**Výsledek:** success(mapOf(log)).

**Postup a invarianty:** Nevaliduje, zda log obsahuje FATAL,unknown status nebo použitelné skin values.

**Vedlejší účinky:** Platformní odpověď.

**Chyby a zotavení:** Success obálka nenahrazuje datovou/klinickou validitu.

**Volající a závislosti:** Konec sensorDiagnostic.tagDiscovered přes runOnUiThread.

**Čas a souběh:** Bez databázového vložení CGM vzorků tímto callbackem.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport), [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-7a93eff82d2664cf"></a>
### `MainActivity.logResp`

**ID:** `SYMBOL-7a93eff82d2664cf` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1229`.

```kotlin
private fun logResp(log: MutableList<String>, resp: ByteArray?)
```

Umí rozepsat laboratorní odpověď na jednotlivé bajty a jednoduchý flag.

**Dosažitelnost:** soukromý helper bez nalezeného dalšího volání v aktuálním MainActivity. Syntetická kontrola není doklad aktivního produktového použití.

**Vstupy:** MutableList\<String>,resp:ByteArray?.

**Výsledek:** Unit; doplněný log.

**Postup a invarianty:** Null označí TagLost; jinak vypíše délku s redacted nadpisem, následně ale každý bajt a jednoduchou chybu podle bitu 0 nebo 0flag.

**Vedlejší účinky:** Mění předaný log, bez nové NFC výměny. Tento konkrétní helper nemá ve čtené třídě nalezené volání.

**Chyby a zotavení:** Nápis redacted nedokládá odstranění bajtového obsahu. Jde o definovaný nevolaný helper, ne důkaz skutečně uniklého logu.

**Volající a závislosti:** Aktuální statické hledání v celé MainActivity našlo jen definici. Gen2 má vlastní podobný inline bajtový výpis.

**Čas a souběh:** Žádný skutečný log se při práci neotevřel nebo nepublikoval.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-db40fca55f5ae9e9"></a>
### `MainActivity.sensorStateName`

**ID:** `SYMBOL-db40fca55f5ae9e9` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1245`.

```kotlin
private fun sensorStateName(state: Int): String =
```

Převede stav readAttribute na text používaný Gen2 variantovým testem.

**Vstupy:** state:Int z konkrétního payloadu readAttribute.

**Výsledek:** `0 → unknown`, `1 → notYetStarted`, `2 → starting`, `3 → ready`, `4 → active`, `5 → expired`, `6 → shutdown`, `7 → failure`; jinak `state=<číslo>`.

**Postup a invarianty:** Pevné when větve, žádné vedlejší rozhodování o léčbě nebo validitě čísel.

**Vedlejší účinky:** Jen text logu.

**Chyby a zotavení:** Nezaměňovat s mapou block0[4] v sensorStatus nebo patchInfo[14] v libre3StateName.

**Volající a závislosti:** runGen2SingleCmd při label readAttribute a dostatečné délce data.

**Čas a souběh:** Zdrojově popsané, bez připojeného senzoru.

**Pravidla:** [`CALC-LIBRE-LAB-QUALITY`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-c95a21fd881f8e37"></a>
### `MainActivity.parseActivationResp`

**ID:** `SYMBOL-c95a21fd881f8e37` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1258`.

```kotlin
private fun parseActivationResp(
        resp: ByteArray?,
        log: MutableList<String>,
        label: String,
    )
```

Umí přidat stručný popis aktivační odpovědi do logu.

**Dosažitelnost:** soukromý helper bez nalezeného dalšího volání v aktuálním MainActivity. Syntetická kontrola není doklad aktivního produktového použití.

**Vstupy:** resp:ByteArray?,log,label.

**Výsledek:** Unit; případně text/logcat.

**Postup a invarianty:** Null přeskočí; strip A5. First0 a>=17 označí credentials redacted; u jiného obsahu vypíše flag nebo error. Nedekóduje skutečný datový výsledek do driveru.

**Vedlejší účinky:** Mění log a může volat Android Log. Aktuální hledání našlo jen definici bez volajícího.

**Chyby a zotavení:** Žádná CRC validace. Z definice helperu nelze odvodit, že byl vykonán v aktivní cestě.

**Volající a závislosti:** Nyní nevolaný soukromý helper; aktivní handleLibre3Tag má vlastní inline parsing.

**Čas a souběh:** Zdrojový přezkum, nikoli nová nativní diagnostická událost.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-150d489fd95def0e"></a>
### `MainActivity.isActivationError`

**ID:** `SYMBOL-150d489fd95def0e` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1280`.

```kotlin
private fun isActivationError(resp: ByteArray): Boolean
```

Poskytne pomocný predikát minimálního formátu aktivační odpovědi.

**Dosažitelnost:** soukromý helper bez nalezeného dalšího volání v aktuálním MainActivity. Syntetická kontrola není doklad aktivního produktového použití.

**Vstupy:** resp:ByteArray.

**Výsledek:** True při empty po strip,first!=0 nebo size<17; jinakfalse.

**Postup a invarianty:** Odstraní úvodní A5 a vyhodnotí tři podmínky. CRC nebo obsah credentials neověřuje.

**Vedlejší účinky:** Čistý výpočet bez komunikace.

**Chyby a zotavení:** Současné hledání našlo jen definici. Aktivní handleLibre3Tag provádí vlastní inline kontrolu a tento helper nevolá.

**Volající a závislosti:** Dokumentační pure fixture volala tento původní helper reflexí; běžný app caller nenalezen.

**Čas a souběh:** Pět syntetických formátových případů neprokazuje průchod skutečné aktivace.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation), [`CALC-LIBRE-LAB-BYTE-FRAME`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-byte-frame).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-activation-empty`](main-kontroly.md#check-android-main-pure-activation-empty), [`CHECK-ANDROID-MAIN-PURE-activation-leading-padding`](main-kontroly.md#check-android-main-pure-activation-leading-padding), [`CHECK-ANDROID-MAIN-PURE-activation-nonzero-flag`](main-kontroly.md#check-android-main-pure-activation-nonzero-flag), [`CHECK-ANDROID-MAIN-PURE-activation-seventeen-zero-flag`](main-kontroly.md#check-android-main-pure-activation-seventeen-zero-flag), [`CHECK-ANDROID-MAIN-PURE-activation-sixteen-bytes`](main-kontroly.md#check-android-main-pure-activation-sixteen-bytes).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-ad1e3efc0d9fe0ec"></a>
### `MainActivity.tryTransceive`

**ID:** `SYMBOL-ad1e3efc0d9fe0ec` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1289`.

```kotlin
private fun tryTransceive(
        tech: NfcV,
        log: MutableList<String>,
        name: String,
        cmd: ByteArray,
    ): ByteArray?
```

Zkusí jednu laboratorní výměnu a při vybraných transportních chybách znovu otevře spojení pro další operaci.

**Vstupy:** NfcV,log,name,cmd:ByteArray.

**Výsledek:** Responsebytes nebo null.

**Postup a invarianty:** Zapíše redacted délku, zavolá transceive. Firstbit0error→null,jinak oznámíOK a vrátí bytes včetně prázdných. TagLost/IOException zkusí close+connect a vracínull; stejný cmd znovu neposílá.

**Vedlejší účinky:** NFC I/O, reconnect a log. Nejde o retry helpera transceiveWithRetry.

**Chyby a zotavení:** Ostatní Exception→null s logem. Reconnect může selhat a je zvlášť zapsaný; návratnull neodliší všechny příčiny.

**Volající a závislosti:** runGen2SingleCmd Inventory a čtyři varianty.

**Čas a souběh:** Žádný delay/backoff v tomto helperu. Následující varianta může použít obnovené spojení.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-94e4aaf9ce660547"></a>
### `MainActivity.finishReaderMode`

**ID:** `SYMBOL-94e4aaf9ce660547` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1326`.

```kotlin
private fun finishReaderMode(
        adapter: NfcAdapter,
        result: MethodChannel.Result,
        code: String,
        message: String,
    )
```

Ukončí konkrétní laboratorní reader a vrátí platformní chybu přes UI.

**Vstupy:** NfcAdapter,Result,code,message.

**Výsledek:** Unit; plánované result.error.

**Postup a invarianty:** disableReaderMode,enablePassiveNfcInterceptor,pak runOnUiThread error.

**Vedlejší účinky:** Změna NFC režimu a platformní odpověď.

**Chyby a zotavení:** Nemá vlastní catch nad disable a plánováním odpovědi; selhání tohoto kroku není automaticky vyřešené.

**Volající a závislosti:** handleLibre3Tag při neNfcV tagu.

**Čas a souběh:** Pořadí úklid před plánovanou chybou; fyzické zařízení neověřené.

**Pravidla:** [`CALC-ANDROID-NFC-LIFECYCLE`](../../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-f74c7d7883c79055"></a>
### `@event:readerMode.deliverError`

**ID:** `SYMBOL-f74c7d7883c79055` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1334`.

```kotlin
{ ... }
```

Doručí konkrétní chybu laboratorního readeru do Flutteru.

**Vstupy:** Zachycené result,code,message.

**Výsledek:** result.error(code,message,null).

**Postup a invarianty:** Pouze odpověď po úklidu požadovaném finishReaderMode.

**Vedlejší účinky:** Platformní chyba.

**Chyby a zotavení:** Bez vlastního catch nebo readback úklidu.

**Volající a závislosti:** finishReaderMode runOnUiThread.

**Čas a souběh:** Není to heartbeat nebo potvrzeníjiných pendingkanálů.

**Pravidla:** [`CALC-ANDROID-NFC-LIFECYCLE`](../../medicina/libre-laboratorni-pravidla.md#calc-android-nfc-lifecycle).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-609142e90532fcce"></a>
### `MainActivity.transceiveWithRetry`

**ID:** `SYMBOL-609142e90532fcce` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1337`.

```kotlin
private fun transceiveWithRetry(
        tech: NfcV,
        cmd: ByteArray,
        retries: Int = 3,
    ): ByteArray
```

Opakuje laboratorní NFC výměnu při Exception s rostoucí krátkou pauzou.

**Vstupy:** NfcV,cmd,retries:Int default 3.

**Výsledek:** První raw odpověď nebo poslední chyba.

**Postup a invarianty:** repeat(retries): return tech.transceive při úspěchu; při Exception uloží lastError a spí 50*(attempt+1)ms. Po smyčce vyhodí lastError nebo obecnou výjimku.

**Vedlejší účinky:** Opakované NFC příkazy a blokující sleep na callbackovém vlákně.

**Chyby a zotavení:** Nehodnotí flag/CRC odpovědi a mezi pokusy nereconnectuje. Pauza proběhne i po posledním selhání před throw. Pro 0 pokusů obecná chyba, ne úspěšná prázdná odpověď.

**Volající a závislosti:** handleLibre3Tag u obou kroků A1 a aktivačního cmd.

**Čas a souběh:** Defaultní čekání při všech třech chybách 50+100+150ms nad dobu jednotlivých transceive; není to pevná délka celé operace.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-ef14d1385db1d301"></a>
### `@event:transport.retryAttempt`

**ID:** `SYMBOL-ef14d1385db1d301` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1343`.

```kotlin
attempt ->
```

Provede konkrétní pokus retry smyčky aktivačního transportu.

**Vstupy:** attempt,tech,cmd a sdílený lastError.

**Výsledek:** Non-localreturn prvnírawodpovědi, jinak pokračovánípo pauze.

**Postup a invarianty:** Exception uloží,lastError loguje a Thread.sleep(50*(attempt+1)). Po třetí default chybě se spí i před konečným throw.

**Vedlejší účinky:** NFC I/O a blokujícíčekání; bezreconnectu.

**Chyby a zotavení:** Nehodnotí flag/CRC odpovědi, výjimky sleep nemusí mít tutéžobsluhu.

**Volající a závislosti:** transceiveWithRetry repeat(retries).

**Čas a souběh:** Nejde ozměřenou dobu čtení ani záruku doručení.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-a1e1b4d57bef0bcf"></a>
### `MainActivity.buildActivationCmd`

**ID:** `SYMBOL-a1e1b4d57bef0bcf` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1355`.

```kotlin
private fun buildActivationCmd(
        cmdByte: Byte,
        timestamp: Long,
        receiverId: Long,
        mfg: Int = 0x07,
    ): ByteArray
```

Sestaví třináctibajtový laboratorní příkaz s nízkými 32 bity času a receiver identity.

**Vstupy:** cmdByte:Byte,timestamp:Long,receiverId:Long,mfg:Int default 07.

**Výsledek:** ByteArray:02,cmd,mfgByte,8Bpayload,2BCRC.

**Postup a invarianty:** timestamp.toInt a receiverId.toInt uloží little-endian do 8 B. CRC16Abbott spočte jen nad tímto payloadem a přidá low/high CRC. mfg se převádí toByte.

**Vedlejší účinky:** Čisté sestavení pole, bez odeslání.

**Chyby a zotavení:** Nevaliduje epochový rozsah nebo jedinečnost receiveru. Vyšší bity se záměrně/nevyhnutelně v toInt/toByte ztratí.

**Volající a závislosti:** handleLibre3Tag pro vybranýA0/A8 příkaz.

**Čas a souběh:** Dva syntetické případy ověřily nezávislý struct/CRC oracle včetně highbits a převodu mfg; kompatibilitu fyzického senzoru neověřily.

**Pravidla:** [`CALC-LIBRE-LAB-BYTE-FRAME`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-byte-frame).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-command-custom-mfg`](main-kontroly.md#check-android-main-pure-command-custom-mfg), [`CHECK-ANDROID-MAIN-PURE-command-low32`](main-kontroly.md#check-android-main-pure-command-low32).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-79e0cdcebc0c29ef"></a>
### `MainActivity.crc16Abbott`

**ID:** `SYMBOL-79e0cdcebc0c29ef` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1378`.

```kotlin
private fun crc16Abbott(data: ByteArray): Int
```

Spočte konkrétní 16bitový kontrolní součet nad příkazovým payloadem.

**Vstupy:** data:ByteArray.

**Výsledek:** Int 0..65535.

**Postup a invarianty:** InitFFFF; každý bajt XOR do horních 8 bit, osm MSB-first kroků s polynomem 1021 a low 16maskou. Finální XOR se nepřidává.

**Vedlejší účinky:** Čistý výpočet.

**Chyby a zotavení:** Název ani starý komentář neurčují všechny možné CRC varianty; platí přesně uvedené parametry.

**Volající a závislosti:** buildActivationCmd; callback crc16Abbott.bitStep.

**Čas a souběh:** Tři nezávislé binascii.crc_hqx příklady včetně prázdného vstupu ověřily původní tělo; další dva příkazy jej používají nepřímo.

**Pravidla:** [`CALC-LIBRE-LAB-BYTE-FRAME`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-byte-frame).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-CRC-MSB-binary`](main-kontroly.md#check-android-main-pure-crc-msb-binary), [`CHECK-ANDROID-MAIN-PURE-CRC-MSB-check-text`](main-kontroly.md#check-android-main-pure-crc-msb-check-text), [`CHECK-ANDROID-MAIN-PURE-CRC-MSB-empty`](main-kontroly.md#check-android-main-pure-crc-msb-empty).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-7895c34408b89dac"></a>
### `@event:crc16Abbott.bitStep`

**ID:** `SYMBOL-7895c34408b89dac` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1382`.

```kotlin
{ ... }
```

Provede jeden MSB-first krok příkazového CRC.

**Vstupy:** Mutablecrc po XOR jednohobajtu.

**Výsledek:** Novýcrc low 16.

**Postup a invarianty:** Při nejvyšším bitu 1 posun vlevo XOR1021, jinak jen posun; vždy &FFFF.

**Vedlejší účinky:** Mění pouzelokálnícrc uzavřeného helperu.

**Chyby a zotavení:** Bez samostatných výjimek nebo I/O.

**Volající a závislosti:** crc16Abbott repeat(8) pro každýbajt.

**Čas a souběh:** Původníbody spolu s tímto loopcallbackem byl v explicitní JVM fixture vykonaný.

**Pravidla:** [`CALC-LIBRE-LAB-BYTE-FRAME`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-byte-frame).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-CRC-MSB-binary`](main-kontroly.md#check-android-main-pure-crc-msb-binary), [`CHECK-ANDROID-MAIN-PURE-CRC-MSB-check-text`](main-kontroly.md#check-android-main-pure-crc-msb-check-text), [`CHECK-ANDROID-MAIN-PURE-CRC-MSB-empty`](main-kontroly.md#check-android-main-pure-crc-msb-empty).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-fe30ce6944c3c2a4"></a>
### `MainActivity.crc16Lsb`

**ID:** `SYMBOL-fe30ce6944c3c2a4` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1393`.

```kotlin
private fun crc16Lsb(data: ByteArray): Int
```

Spočte alternativní CRC se vstupními bity každého bajtu v opačném pořadí.

**Dosažitelnost:** soukromý helper bez nalezeného dalšího volání v aktuálním MainActivity. Syntetická kontrola není doklad aktivního produktového použití.

**Vstupy:** data:ByteArray.

**Výsledek:** Int 0..65535.

**Postup a invarianty:** InitFFFF; vstupní bity 0..7 XOR s nejvyšším bitem crc, posun vlevo a případný XOR 1021, low 16. Výstup se samostatně neobrací.

**Vedlejší účinky:** Čistý výpočet.

**Chyby a zotavení:** Aktuální hledání našlo jen definici. Aktivní buildActivationCmd používá crc16Abbott, ne tento alternativní helper.

**Volající a závislosti:** Dokumentační pure fixture; produkční caller v MainActivity nenalezen.

**Čas a souběh:** Tři očekávání odvozená nezávisle jako bitově obrácený vstup pro binascii.crc_hqx; nejsou manufacturer validací protokolu.

**Pravidla:** [`CALC-LIBRE-LAB-BYTE-FRAME`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-byte-frame).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-CRC-LSB-input-binary`](main-kontroly.md#check-android-main-pure-crc-lsb-input-binary), [`CHECK-ANDROID-MAIN-PURE-CRC-LSB-input-check-text`](main-kontroly.md#check-android-main-pure-crc-lsb-input-check-text), [`CHECK-ANDROID-MAIN-PURE-CRC-LSB-input-empty`](main-kontroly.md#check-android-main-pure-crc-lsb-input-empty).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-319ccb6cf7422692"></a>
### `MainActivity.stripLeadingA5`

**ID:** `SYMBOL-319ccb6cf7422692` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1406`.

```kotlin
private fun stripLeadingA5(data: ByteArray): ByteArray
```

Odstraní všechny úvodní padding bajty A5 před interpretací odpovědi.

**Vstupy:** data:ByteArray.

**Výsledek:** Kopie zbývajícího rozsahu; allA5→prázdné.

**Postup a invarianty:** Zvýší index dokud je bajt A5, potom copyOfRange(index,size). Vnitřní nebo pozdější A5 neodstraňuje.

**Vedlejší účinky:** Pouze alokace výsledného pole.

**Chyby a zotavení:** Nevyhodnocuje úspěch, délku payloadu neboCRC.

**Volající a závislosti:** handleLibre3Tag,diagnostickébloky a pomocné parsování/guard.

**Čas a souběh:** Dva přímé syntetické případy a aktivačníguard s prefixem. Není to nativní komunikační test.

**Pravidla:** [`CALC-LIBRE-LAB-BYTE-FRAME`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-byte-frame).

**Vykonané kontroly:** [`CHECK-ANDROID-MAIN-PURE-strip-no-padding`](main-kontroly.md#check-android-main-pure-strip-no-padding), [`CHECK-ANDROID-MAIN-PURE-strip-only-padding`](main-kontroly.md#check-android-main-pure-strip-only-padding).

Jde o původní vybranou funkci nebo uvedený fragment a jeho závislosti v explicitní syntetické fixture. Vazba případu neznamená úplné větvové pokrytí této definice, celého okolního handleru ani nativní spuštění.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-4a597828573cf8bd"></a>
### `MainActivity.libre3StateName`

**ID:** `SYMBOL-4a597828573cf8bd` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1412`.

```kotlin
private fun libre3StateName(state: Int): String =
```

Přeloží stav vybraný z patchInfo[14] na diagnostický text.

**Vstupy:** state:Int z konkrétního pole aktivace.

**Výsledek:** `0 → manufacturing`, `1 → storage`, `2 → insertionDetection`, `3 → insertionFailed`, `4 → paired`, `5 → expired`, `6 → terminated`, `7 → error`, `8 → errorTerminated`; jinak `unknown(state)`.

**Postup a invarianty:** Pevná mapa textu. Volba A8/A0 je samostatná podmínka v handleLibre3Tag, ne tento překlad.

**Vedlejší účinky:** Jen text.

**Chyby a zotavení:** Nedokládá správnost nebo použitelnost fyzického senzoru. Pole je jiné než v obou Gen2 stavových helperch.

**Volající a závislosti:** handleLibre3Tag při dostatečné A1 odpovědi.

**Čas a souběh:** Zdrojový výklad bez zařízení.

**Pravidla:** [`CALC-LIBRE-LAB-ACTIVATION`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-activation).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-2b651dcd01f98f82"></a>
### `MainActivity.ByteArray.toHexString`

**ID:** `SYMBOL-2b651dcd01f98f82` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1425`.

```kotlin
private fun ByteArray.toHexString() =
```

Formátuje bajtové pole do mezery odděleného hex textu pro datovou odpověď.

**Vstupy:** ByteArray receiver.

**Výsledek:** String %02x pro každý Byte s mezerou jako oddělovačem.

**Postup a invarianty:** joinToString s hex.formatByte callbackem.

**Vedlejší účinky:** Pouze textová reprezentace; sama nic neloguje. Aktivní caller však může raw hex předat do Dart.

**Chyby a zotavení:** Není sanitizací nebo hashováním; raw response může nést identifikátory nebo credentials.

**Volající a závislosti:** handleLibre3Tag pro resp1Hex/resp2Hex.

**Čas a souběh:** Zdrojově popsané; vlastní hex helper dokumentačního harnessu se za test tohoto Android helperu nevydává.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).


<a id="symbol-32270374d81766ab"></a>
### `@event:hex.formatByte`

**ID:** `SYMBOL-32270374d81766ab` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt:1425`.

```kotlin
{ ... }
```

Formátuje jeden raw byte do hex textu laboratorní odpovědi.

**Vstupy:** Byte z receiver ByteArray.

**Výsledek:** String %02x.

**Postup a invarianty:** Krok joinToString v MainActivity.ByteArray.toHexString.

**Vedlejší účinky:** Pouze reprezentace raw data, nikoli sanitizace.

**Chyby a zotavení:** Bez vlastního catch.

**Volající a závislosti:** MainActivity.ByteArray.toHexString.

**Čas a souběh:** Vlastní podobný formatter docs harnessu se sem jako runtime důkaz nepřipisuje.

**Pravidla:** [`CALC-LIBRE-LAB-TRANSPORT`](../../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-transport).

**Ověření:** individuální zdrojový přezkum; této definici zde není připsán nový vykonaný aplikační případ.

**Kontext:** [vlastnictví kanálů a životní cyklus](../../technika/android-main-kanaly.md), [laboratorní protokol a raw výstup](../../technika/libre-laboratorni-nfc.md).
