# Vlastní NovoPen session — reference definic

[Reference](../README.md) · [Úloha v systému](../../technika/novopen-nativni-relace.md) · [Výpočtové a stavové karty](../../medicina/pero-nativni-dekodovani.md) · [Přesné syntetické kontroly](novopen-kontroly.md)

Všech 68 položek aktuální přesné inventury jediného `NovoPenSession.kt`. Zahrnuje i konstruktory, enum stavy, gettery a pojmenované callbacky; nejde o 68 pojmenovaných funkcí. Každá definice má vlastní účel, vstupy, výsledek a vazby. Konkrétní vykonané případy jsou uvedené jen tam, kde mají přímou vazbu; ostatní pole zůstávají zdrojovým přezkumem.

Session neukládá dávky do DB a nerozhoduje o léčebné dávce. Navazuje na Android plugin a předává výsledky Flutter driveru. Vlastnictví stavu, fáze a význam technického úspěchu vysvětluje propojená kapitola.

**Platnost:** zdrojový přezkum 24. října 2026; source SHA-256 `3a87a6b70ae6597f4ee32498db2c3773c8bbb93c1374fc8a8e239a4d0741c230`. Původní JVM kód byl zkompilován pro cílový JVM bytecode 17; nových 53 případů používá RAM provider a čerstvé syntetické APDU. Úplná úspěšná asociace/přenos, Android plugin, NFC, databáze a klinické převzetí neprovedené.

## Obsah

- [`NovoPenSession`](#symbol-98321195baf43f1e).
- [`NovoPenSession.<init>`](#symbol-33bf3e126fe455dd).
- [`@event:session.defaultNeverStop`](#symbol-a064372a1e2807c1).
- [`@event:session.defaultNotCancelled`](#symbol-25307db296a6d438).
- [`@event:session.defaultWallClock`](#symbol-5ab75eef3206c4ae).
- [`NovoPenSession.Companion`](#symbol-12b6111a1dc3e928).
- [`NovoPenSession.Phase`](#symbol-482a47e93f67cf3b).
- [`NovoPenSession.Phase.SELECT`](#symbol-e93e8841efedea1b).
- [`NovoPenSession.Phase.ASSOCIATION`](#symbol-624f71770b394bb7).
- [`NovoPenSession.Phase.CONFIG`](#symbol-54caa53e66672fce).
- [`NovoPenSession.Phase.MDS`](#symbol-974d563b5ec19386).
- [`NovoPenSession.Phase.SEGMENT_INFO`](#symbol-6ec4f64267b37c14).
- [`NovoPenSession.Phase.TRANSFER`](#symbol-2564769ab278d286).
- [`NovoPenSession.Phase.RELEASE`](#symbol-9b7eca46a502f27a).
- [`NovoPenSession.Phase.DONE`](#symbol-fc8c5dd2e37079c0).
- [`NovoPenSession.EndReason`](#symbol-8450f88a3acd81c2).
- [`NovoPenSession.EndReason.<init>`](#symbol-938e50d5076a2ed6).
- [`NovoPenSession.EndReason.COMPLETE`](#symbol-ba771aaa0a685bc7).
- [`NovoPenSession.EndReason.EMPTY_BATCH`](#symbol-cfb3c4b993113270).
- [`NovoPenSession.EndReason.WATERMARK`](#symbol-177839d3ce724a3a).
- [`NovoPenSession.EndReason.NO_SEGMENT`](#symbol-3dab0fe1084a43c6).
- [`NovoPenSession.EndReason.NO_EVENT_REPORT`](#symbol-50cc45499473fce2).
- [`NovoPenSession.EndReason.RELEASED_BY_PEN`](#symbol-cc025d96aeb42d46).
- [`NovoPenSession.EndReason.ABORTED_BY_PEN`](#symbol-d340a159299ec716).
- [`NovoPenSession.EndReason.CANCELLED`](#symbol-dfcf4abf70eeee32).
- [`NovoPenSession.EndReason.MAX_BATCHES`](#symbol-42792cf2b1ee8c08).
- [`NovoPenSession.EndReason.ERROR`](#symbol-6f1f979893114fd5).
- [`NovoPenSession.Result`](#symbol-4c72292aba53920c).
- [`NovoPenSession.Result.<init>`](#symbol-130d071000a936d0).
- [`NovoPenSession.Result.isSuccess.get`](#symbol-5190d0ef8662ee76).
- [`NovoPenSession.Stats`](#symbol-0558390406169b7b).
- [`NovoPenSession.run`](#symbol-14e19d5cfc8f3e4d).
- [`@event:session.selectValidBatchRecords`](#symbol-5619f4cfdc7ca1e4).
- [`@event:session.countValidRecords`](#symbol-b98146335126a2ce).
- [`@event:session.countUnknownRecords`](#symbol-5f8a3e7595caa32a).
- [`@event:session.countExponentAnomalies`](#symbol-106e2374350dedbe).
- [`NovoPenSession.statsSnapshot`](#symbol-e339ec6547ba3f4e).
- [`NovoPenSession.releaseIfNeeded`](#symbol-455dcb94f0989556).
- [`NovoPenSession.handlePenControl`](#symbol-ea3ce4fa520348a5).
- [`NovoPenSession.checkCancelled`](#symbol-13414341b7e7ee7c).
- [`NovoPenSession.sendConfirm`](#symbol-703c707992eda379).
- [`NovoPenSession.transceive`](#symbol-2e21ec8f6349db44).
- [`NovoPenSession.sendPhd`](#symbol-059f480df6e84bce).
- [`NovoPenSession.Phd`](#symbol-1fe1568b543384bc).
- [`NovoPenSession.Phd.<init>`](#symbol-bbda5ad22830094f).
- [`NovoPenSession.parsePhdPacket`](#symbol-b5e4423dd488146f).
- [`NovoPenSession.parsePhdPacket.ub`](#symbol-e499d43d45c2a67e).
- [`NovoPenSession.safeParse`](#symbol-41d13db74f24ba5a).
- [`NovoPenSession.SegmentBatch`](#symbol-742c09d38ab852af).
- [`NovoPenSession.SegmentBatch.<init>`](#symbol-3e1ddb201f85e36b).
- [`NovoPenSession.parseSegmentData`](#symbol-b14bede2bdf41770).
- [`@event:session.decodeBatchRecord`](#symbol-7ce863240b5f1e8b).
- [`NovoPenSession.atOf`](#symbol-9cf2a75dcb55b387).
- [`NovoPenSession.u16`](#symbol-9d0efce903814f05).
- [`NovoPenSession.s32`](#symbol-e1fc8053795350c8).
- [`PenRecord`](#symbol-4eef7f27990175ec).
- [`PenRecord.<init>`](#symbol-b79447769457636b).
- [`PenRecord.isValid.get`](#symbol-17db88795437850a).
- [`PenRecord.units.get`](#symbol-bb17c7daac4ea796).
- [`PenRecord.exponentOk.get`](#symbol-37df39eaf5188524).
- [`NovoPenProtocolException`](#symbol-0226cf0086bff027).
- [`NovoPenProtocolException.<init>`](#symbol-732d8871ac703dcb).
- [`PenEndedException`](#symbol-b4993905ef579e06).
- [`PenEndedException.<init>`](#symbol-97013252e84be24c).
- [`NovoPenStop`](#symbol-d52f3b934d2308f4).
- [`NovoPenStop.watermark`](#symbol-cb9b75413a2073bc).
- [`@event:watermark.shouldStop`](#symbol-52bf8e2dddef589c).
- [`@event:watermark.recordAtOrBeforeThreshold`](#symbol-e7d3f1a7e26da728).

<a id="symbol-98321195baf43f1e"></a>
### `NovoPenSession`

**ID:** `SYMBOL-98321195baf43f1e` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:64`.

```kotlin
class NovoPenSession(
    private val reader: DataReader,
    /** Zastavit přenos? Dostává sériové číslo pera a PLATNÉ záznamy dávky (stejně jako nvplib). */
    private val stopCondition: (serial: String, validBatch: List<PenRecord>) -> Boolean = { _, _ -> false },
    /** Uživatel zrušil čtení (zavřel sheet) — kontroluje se mezi výměnami. */
    private val isCancelled: () -> Boolean = { false },
    private val clock: () -> Long = { System.currentTimeMillis() },
    /** Pojistka proti nekonečné smyčce (800 dávek ≈ 45 dávek záznamů). */
    private val maxBatches: Int = 400,
)
```

Řídí jednu relaci stažení paměti pera od výběru NFC aplikace po pokus o ukončení asociace.

**Vstupy:** DataReader vlastní konkrétní transport; stopCondition dostává sérii a platnou část právě přijaté dávky záznamů (batch), isCancelled vrací požadavek uživatele. Clock je epochový čas v ms, maxBatches výchozích 400.

**Výsledek:** run vrací Result; statsSnapshot zpřístupní živou Stats. Instance drží sequence, associated, closed a statistiky jedné relace.

**Postup a invarianty:** Používá příkazy a datové třídy nvplib, ale sama řídí pořadí, přenos všech záznamů, ukončení a chybové výsledky. Stav se při druhém run neresetuje; jde o objekt pro jednu relaci.

**Vedlejší účinky:** Přes předaný reader odesílá protokolové příkazy. Sama nezapisuje databázi, preference ani inzulinové události.

**Chyby a zotavení:** Protokolové a transportní chyby hlavního běhu vrací v Result.error; uvolnění asociace je best effort. Závěrečný clock může vyhodit chybu mimo hlavní catch.

**Volající a závislosti:** NovoPenPlugin.onTagDiscovered vytvoří session s NfcDataReader, watermarkem a cancel callbackem. Dart až po úspěchu parsuje JSON a vlastní import.

**Čas a souběh:** Není thread-safe a neobsahuje vlastní globální zámek NFC. Přenos běží synchronně v callbacku volajícího.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-decoder-time-60-seconds`](novopen-kontroly.md#check-native-pen-jvm-decoder-time-60-seconds), [`CHECK-NATIVE-PEN-JVM-run-synthetic-short-association-fails`](novopen-kontroly.md#check-native-pen-jvm-run-synthetic-short-association-fails). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-33bf3e126fe455dd"></a>
### `NovoPenSession.<init>`

**ID:** `SYMBOL-33bf3e126fe455dd` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:64`.

```kotlin
(
    private val reader: DataReader,
    /** Zastavit přenos? Dostává sériové číslo pera a PLATNÉ záznamy dávky (stejně jako nvplib). */
    private val stopCondition: (serial: String, validBatch: List<PenRecord>) -> Boolean = { _, _ -> false },
    /** Uživatel zrušil čtení (zavřel sheet) — kontroluje se mezi výměnami. */
    private val isCancelled: () -> Boolean = { false },
    private val clock: () -> Long = { System.currentTimeMillis() },
    /** Pojistka proti nekonečné smyčce (800 dávek ≈ 45 dávek záznamů). */
    private val maxBatches: Int = 400,
)
```

Vytvoří NovoPenSession s přesně předanými parametry.

**Vstupy:** reader; stopCondition výchozí false; isCancelled výchozí false; clock výchozí System.currentTimeMillis; maxBatches 400. Vytvoří Stats, sequence 1, associatedfalse,closedfalse. Nezahájí přenos.

**Výsledek:** Nová instance příslušného typu.

**Postup a invarianty:** reader; stopCondition výchozí false; isCancelled výchozí false; clock výchozí System.currentTimeMillis; maxBatches 400. Vytvoří Stats, sequence 1, associatedfalse,closedfalse. Nezahájí přenos.

**Vedlejší účinky:** Alokace a přiřazení polí v paměti, bez přímého NFC nebo DB.

**Chyby a zotavení:** Konstruktor nepřidává domyšlené kontroly dávky, čerstvosti nebo úspěšnosti.

**Volající a závislosti:** NovoPenPlugin.onTagDiscovered při vytvoření jedné relace; dokumentační sada vytváří tutéž třídu s RAM readerem a pevnými hodinami.

**Čas a souběh:** Synchronní vytvoření; uchované referenční objekty se automaticky nekopírují.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-a064372a1e2807c1"></a>
### `@event:session.defaultNeverStop`

**ID:** `SYMBOL-a064372a1e2807c1` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:67`.

```kotlin
_, _ ->
```

Výchozí podmínka nikdy nezkrátí čtení watermarkem.

**Vstupy:** serial a validBatch jsou ignorované.

**Výsledek:** false.

**Postup a invarianty:** Bez vlastní inkrementální hranice; ostatní konce run zůstávají aktivní.

**Vedlejší účinky:** Žádný zápis ani I/O; vždy vrátí false.

**Chyby a zotavení:** Bez vlastní výjimky.

**Volající a závislosti:** Konstruktor jako výchozí stopCondition; run jej může zavolat nad neprázdným validBatch.

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-25307db296a6d438"></a>
### `@event:session.defaultNotCancelled`

**ID:** `SYMBOL-25307db296a6d438` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:69`.

```kotlin
{ ... }
```

Bez předaného uživatelského callbacku se relace nepovažuje za zrušenou.

**Vstupy:** Bez parametrů.

**Výsledek:** false.

**Postup a invarianty:** Neznamená odolnost proti odpojení nebo zániku procesu.

**Vedlejší účinky:** Žádný zápis ani I/O; vždy vrátí false.

**Chyby a zotavení:** Bez vlastní výjimky.

**Volající a závislosti:** Konstruktor jako výchozí isCancelled; checkCancelled a rozhodování po batch v run.

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-5ab75eef3206c4ae"></a>
### `@event:session.defaultWallClock`

**ID:** `SYMBOL-5ab75eef3206c4ae` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:70`.

```kotlin
{ ... }
```

Dodá výchozí epochový čas telefonu.

**Vstupy:** System.currentTimeMillis.

**Výsledek:** Long, milisekundy od epochy.

**Postup a invarianty:** Stejné hodiny slouží rekonstrukci časů a diagnostické době; nejsou monotónním měřidlem.

**Vedlejší účinky:** Přečte systémové nástěnné hodiny; jiný stav nemění.

**Chyby a zotavení:** Nemá vlastní catch. V sadě byly místo něj předané pevné hodiny.

**Volající a závislosti:** Konstruktor jako výchozí clock; run pro začátek/konec a parseSegmentData pro čas batch.

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-RECORD-TIME`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-time), [`CALC-NOVOPEN-READ-COUNTERS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-12b6111a1dc3e928"></a>
### `NovoPenSession.Companion`

**ID:** `SYMBOL-12b6111a1dc3e928` · **Druh:** `KtObjectDeclaration` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:74`.

```kotlin
companion object
```

Sdružuje konstanty zpráv a mezí, které používá vlastní protokol relace.

**Vstupy:** Bez parametrů; RLRQ_NORMAL a RLRE_NORMAL jsou veřejné ByteArray, ostatní pomocné konstanty interní.

**Výsledek:** RLRQ E4/0002/0000, RLRE E5/0002/0000; T4_ACK d0/00/00, chunk 255, event 3361 a LAST_ENTRY0x4000.

**Postup a invarianty:** Zpřístupní opakovaně používané zprávy a identifikátory; MAX_READ_SIZE řídí velikost bloků sendPhd, nikoli kapacitu paměti pera.

**Vedlejší účinky:** Nevykonává I/O; veřejné ByteArray nejsou ochranné kopie.

**Chyby a zotavení:** Samotná přítomnost konstant nevaliduje odpověď pera ani nepřipíná klinickou podporu zařízení.

**Volající a závislosti:** run, releaseIfNeeded, handlePenControl, sendPhd a parseSegmentData.

**Čas a souběh:** Konstanty platí pro tuto implementaci; měnitelné pole sdílené mezi instancemi vyžaduje neměnit obsah.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-482a47e93f67cf3b"></a>
### `NovoPenSession.Phase`

**ID:** `SYMBOL-482a47e93f67cf3b` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:89`.

```kotlin
enum class Phase
```

Pojmenuje aktuální fázi protokolu pro diagnostiku.

**Vstupy:** SELECT,ASSOCIATION,CONFIG,MDS,SEGMENT_INFO,TRANSFER,RELEASE,DONE; fázi mění run a dočasně releaseIfNeeded. DONE vyjadřuje error==null, ne úplnost paměti.

**Výsledek:** Pojmenovaný datový/stavový typ této relace.

**Postup a invarianty:** SELECT,ASSOCIATION,CONFIG,MDS,SEGMENT_INFO,TRANSFER,RELEASE,DONE; fázi mění run a dočasně releaseIfNeeded. DONE vyjadřuje error==null, ne úplnost paměti.

**Vedlejší účinky:** Vytvoření hodnot a uchování dat v paměti; samotný typ nemá transport ani DB.

**Chyby a zotavení:** Další validace nad popsaná pole se nevynucuje jen konstrukcí typu.

**Volající a závislosti:** NovoPenSession.run a související parsery; význam polí rozvádí technická kapitola.

**Čas a souběh:** Životnost jedné relace nebo jejího výsledku; u Stats jde o sdílený měnitelný objekt.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-e93e8841efedea1b"></a>
### `NovoPenSession.Phase.SELECT`

**ID:** `SYMBOL-e93e8841efedea1b` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:89`.

```kotlin
SELECT,
```

Pojmenuje stav: Počáteční výběr NFC aplikace a NDEF souboru.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.Phase.

**Postup a invarianty:** Počáteční výběr NFC aplikace a NDEF souboru.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-624f71770b394bb7"></a>
### `NovoPenSession.Phase.ASSOCIATION`

**ID:** `SYMBOL-624f71770b394bb7` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:89`.

```kotlin
ASSOCIATION,
```

Pojmenuje stav: Čtení počáteční AARQ a zřízení asociace; chyba zde nemusí mít associated=true.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.Phase.

**Postup a invarianty:** Čtení počáteční AARQ a zřízení asociace; chyba zde nemusí mít associated=true.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-54caa53e66672fce"></a>
### `NovoPenSession.Phase.CONFIG`

**ID:** `SYMBOL-54caa53e66672fce` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:89`.

```kotlin
CONFIG,
```

Pojmenuje stav: Přijetí konfigurace po asociaci a ověření knihovní reprezentace.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.Phase.

**Postup a invarianty:** Přijetí konfigurace po asociaci a ověření knihovní reprezentace.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-974d563b5ec19386"></a>
### `NovoPenSession.Phase.MDS`

**ID:** `SYMBOL-974d563b5ec19386` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:89`.

```kotlin
MDS,
```

Pojmenuje stav: Získání modelu,série a relativního času pera.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.Phase.

**Postup a invarianty:** Získání modelu,série a relativního času pera.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-6ec4f64267b37c14"></a>
### `NovoPenSession.Phase.SEGMENT_INFO`

**ID:** `SYMBOL-6ec4f64267b37c14` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:89`.

```kotlin
SEGMENT_INFO,
```

Pojmenuje stav: Vyhledání seznamu segmentů; zvolí se nejvýše první.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.Phase.

**Postup a invarianty:** Vyhledání seznamu segmentů; zvolí se nejvýše první.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-2564769ab278d286"></a>
### `NovoPenSession.Phase.TRANSFER`

**ID:** `SYMBOL-2564769ab278d286` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:89`.

```kotlin
TRANSFER,
```

Pojmenuje stav: Příjem batch, filtrace pouze pro stopCondition a rozhodování o pokračování.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.Phase.

**Postup a invarianty:** Příjem batch, filtrace pouze pro stopCondition a rozhodování o pokračování.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-9b7eca46a502f27a"></a>
### `NovoPenSession.Phase.RELEASE`

**ID:** `SYMBOL-9b7eca46a502f27a` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:89`.

```kotlin
RELEASE,
```

Pojmenuje stav: Dočasná diagnostická fáze při vlastním pokusu o ukončení; poté se předchozí fáze obnoví.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.Phase.

**Postup a invarianty:** Dočasná diagnostická fáze při vlastním pokusu o ukončení; poté se předchozí fáze obnoví.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-fc8c5dd2e37079c0"></a>
### `NovoPenSession.Phase.DONE`

**ID:** `SYMBOL-fc8c5dd2e37079c0` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:89`.

```kotlin
DONE
```

Pojmenuje stav: Závěrečný stav při Result.error==null; sám neznamená kompletní paměť nebo dokončený DB import.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.Phase.

**Postup a invarianty:** Závěrečný stav při Result.error==null; sám neznamená kompletní paměť nebo dokončený DB import.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-8450f88a3acd81c2"></a>
### `NovoPenSession.EndReason`

**ID:** `SYMBOL-8450f88a3acd81c2` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:91`.

```kotlin
enum class EndReason(val wire: String)
```

Rozlišuje konkrétní důvod skončení čtení.

**Vstupy:** Každá hodnota má stabilní wire text pro log; příčina se liší od error a phase. Některé omezené konce nejsou chybou Result.

**Výsledek:** Pojmenovaný datový/stavový typ této relace.

**Postup a invarianty:** Každá hodnota má stabilní wire text pro log; příčina se liší od error a phase. Některé omezené konce nejsou chybou Result.

**Vedlejší účinky:** Vytvoření hodnot a uchování dat v paměti; samotný typ nemá transport ani DB.

**Chyby a zotavení:** Další validace nad popsaná pole se nevynucuje jen konstrukcí typu.

**Volající a závislosti:** NovoPenSession.run a související parsery; význam polí rozvádí technická kapitola.

**Čas a souběh:** Životnost jedné relace nebo jejího výsledku; u Stats jde o sdílený měnitelný objekt.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-938e50d5076a2ed6"></a>
### `NovoPenSession.EndReason.<init>`

**ID:** `SYMBOL-938e50d5076a2ed6` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:91`.

```kotlin
(val wire: String)
```

Vytvoří NovoPenSession.EndReason s přesně předanými parametry.

**Vstupy:** wire:String se uloží k jedné enum hodnotě; nevytváří stavový přechod.

**Výsledek:** Nová instance příslušného typu.

**Postup a invarianty:** wire:String se uloží k jedné enum hodnotě; nevytváří stavový přechod.

**Vedlejší účinky:** Alokace a přiřazení polí v paměti, bez přímého NFC nebo DB.

**Chyby a zotavení:** Konstruktor nepřidává domyšlené kontroly dávky, čerstvosti nebo úspěšnosti.

**Volající a závislosti:** Inicializace jednotlivých enum hodnot EndReason s jejich wire textem.

**Čas a souběh:** Synchronní vytvoření; uchované referenční objekty se automaticky nekopírují.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-ba771aaa0a685bc7"></a>
### `NovoPenSession.EndReason.COMPLETE`

**ID:** `SYMBOL-ba771aaa0a685bc7` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:93`.

```kotlin
COMPLETE("complete"),
```

Pojmenuje stav: complete — po příznaku posledního záznamu a odpovídající další větvi; úspěch protokolového průchodu, bez důkazu DB importu.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** complete — po příznaku posledního záznamu a odpovídající další větvi; úspěch protokolového průchodu, bez důkazu DB importu.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-cfb3c4b993113270"></a>
### `NovoPenSession.EndReason.EMPTY_BATCH`

**ID:** `SYMBOL-cfb3c4b993113270` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:95`.

```kotlin
EMPTY_BATCH("empty_batch"),
```

Pojmenuje stav: empty_batch — přijatá batch s count 0, potvrzená; odlišná od batch s neznámými velikostmi.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** empty_batch — přijatá batch s count 0, potvrzená; odlišná od batch s neznámými velikostmi.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-177839d3ce724a3a"></a>
### `NovoPenSession.EndReason.WATERMARK`

**ID:** `SYMBOL-177839d3ce724a3a` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:97`.

```kotlin
WATERMARK("watermark"),
```

Pojmenuje stav: watermark — validBatch dosáhla známé hranice s překryvem; tato batch je už zahrnutá.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** watermark — validBatch dosáhla známé hranice s překryvem; tato batch je už zahrnutá.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-3dab0fe1084a43c6"></a>
### `NovoPenSession.EndReason.NO_SEGMENT`

**ID:** `SYMBOL-3dab0fe1084a43c6` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:99`.

```kotlin
NO_SEGMENT("no_segment"),
```

Pojmenuje stav: no_segment — seznam neobsahoval první segment; zůstává úspěšným prázdným výsledkem.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** no_segment — seznam neobsahoval první segment; zůstává úspěšným prázdným výsledkem.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-50cc45499473fce2"></a>
### `NovoPenSession.EndReason.NO_EVENT_REPORT`

**ID:** `SYMBOL-50cc45499473fce2` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:101`.

```kotlin
NO_EVENT_REPORT("no_event_report"),
```

Pojmenuje stav: no_event_report — odpověď nebyla segmentový event, bez lastEntrySeen; vlastní run zde nepřidá error.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** no_event_report — odpověď nebyla segmentový event, bez lastEntrySeen; vlastní run zde nepřidá error.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-cc025d96aeb42d46"></a>
### `NovoPenSession.EndReason.RELEASED_BY_PEN`

**ID:** `SYMBOL-cc025d96aeb42d46` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:103`.

```kotlin
RELEASED_BY_PEN("released_by_pen"),
```

Pojmenuje stav: released_by_pen — pero požádalo o předčasné ukončení; řízená výjimka, pokud nejde o běžný konec po posledním záznamu.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** released_by_pen — pero požádalo o předčasné ukončení; řízená výjimka, pokud nejde o běžný konec po posledním záznamu.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-d340a159299ec716"></a>
### `NovoPenSession.EndReason.ABORTED_BY_PEN`

**ID:** `SYMBOL-d340a159299ec716` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:105`.

```kotlin
ABORTED_BY_PEN("aborted_by_pen"),
```

Pojmenuje stav: aborted_by_pen — pero poslalo ABRT; další odpověď se neodesílá.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** aborted_by_pen — pero poslalo ABRT; další odpověď se neodesílá.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-dfcf4abf70eeee32"></a>
### `NovoPenSession.EndReason.CANCELLED`

**ID:** `SYMBOL-dfcf4abf70eeee32` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:106`.

```kotlin
CANCELLED("cancel"),
```

Pojmenuje stav: cancel — uživatelský požadavek, výsledek se nepředává k importu jako úspěšný.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** cancel — uživatelský požadavek, výsledek se nepředává k importu jako úspěšný.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-42792cf2b1ee8c08"></a>
### `NovoPenSession.EndReason.MAX_BATCHES`

**ID:** `SYMBOL-42792cf2b1ee8c08` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:107`.

```kotlin
MAX_BATCHES("max_batches"),
```

Pojmenuje stav: max_batches — dosažen maxBatches, výchozích 400. Kód ho sám nepřevádí na Result.error; nepovažovat za úplné přečtení.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** max_batches — dosažen maxBatches, výchozích 400. Kód ho sám nepřevádí na Result.error; nepovažovat za úplné přečtení.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-6f1f979893114fd5"></a>
### `NovoPenSession.EndReason.ERROR`

**ID:** `SYMBOL-6f1f979893114fd5` · **Druh:** `KtEnumEntry` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:108`.

```kotlin
ERROR("error"),
```

Pojmenuje stav: error — výchozí příčina před zjištěním skutečného konce nebo obecná zachycená chyba.

**Vstupy:** Bez vstupních parametrů; enum hodnota.

**Výsledek:** Jedna diagnostická hodnota NovoPenSession.EndReason.

**Postup a invarianty:** error — výchozí příčina před zjištěním skutečného konce nebo obecná zachycená chyba.

**Vedlejší účinky:** Hodnota sama I/O neprovádí; její přiřazení zajišťuje řídicí kód.

**Chyby a zotavení:** Samostatná hodnota není potvrzení přenosu, úložiště ani klinické události.

**Volající a závislosti:** run, releaseIfNeeded nebo handlePenControl podle popsané větve.

**Čas a souběh:** Platí v okamžiku zaznamenání Stats; nezaměnit s historií všech předchozích fází.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-4c72292aba53920c"></a>
### `NovoPenSession.Result`

**ID:** `SYMBOL-4c72292aba53920c` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:112`.

```kotlin
class Result(
        val model: String?,
        val serial: String?,
        val startTime: Long,
        /** Všechny záznamy v pořadí z pera (od nejnovějšího), platné i „bez velikosti". */
        val records: List<PenRecord>,
        val stats: Stats,
        val error: Throwable?,
    )
```

Nese data jedné ukončené relace a oddělenou informaci o chybě.

**Vstupy:** model/serial nullable, startTime z MDS relativního času, records, živá Stats a error. isSuccess je pouze error==null. Při chybě run předává prázdné records.

**Výsledek:** Pojmenovaný datový/stavový typ této relace.

**Postup a invarianty:** model/serial nullable, startTime z MDS relativního času, records, živá Stats a error. isSuccess je pouze error==null. Při chybě run předává prázdné records.

**Vedlejší účinky:** Vytvoření hodnot a uchování dat v paměti; samotný typ nemá transport ani DB.

**Chyby a zotavení:** Další validace nad popsaná pole se nevynucuje jen konstrukcí typu.

**Volající a závislosti:** NovoPenSession.run a související parsery; význam polí rozvádí technická kapitola.

**Čas a souběh:** Životnost jedné relace nebo jejího výsledku; u Stats jde o sdílený měnitelný objekt.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-130d071000a936d0"></a>
### `NovoPenSession.Result.<init>`

**ID:** `SYMBOL-130d071000a936d0` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:112`.

```kotlin
(
        val model: String?,
        val serial: String?,
        val startTime: Long,
        /** Všechny záznamy v pořadí z pera (od nejnovějšího), platné i „bez velikosti". */
        val records: List<PenRecord>,
        val stats: Stats,
        val error: Throwable?,
    )
```

Vytvoří NovoPenSession.Result s přesně předanými parametry.

**Vstupy:** model:String?,serial:String?,startTime:Long,records:List\<PenRecord>,stats:Stats,error:Throwable?. Předané reference uchová bez kopie a samostatné kontroly úplnosti.

**Výsledek:** Nová instance příslušného typu.

**Postup a invarianty:** model:String?,serial:String?,startTime:Long,records:List\<PenRecord>,stats:Stats,error:Throwable?. Předané reference uchová bez kopie a samostatné kontroly úplnosti.

**Vedlejší účinky:** Alokace a přiřazení polí v paměti, bez přímého NFC nebo DB.

**Chyby a zotavení:** Konstruktor nepřidává domyšlené kontroly dávky, čerstvosti nebo úspěšnosti.

**Volající a závislosti:** Závěr NovoPenSession.run po pokusu o uvolnění a dopočtení diagnostiky.

**Čas a souběh:** Synchronní vytvoření; uchované referenční objekty se automaticky nekopírují.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-5190d0ef8662ee76"></a>
### `NovoPenSession.Result.isSuccess.get`

**ID:** `SYMBOL-5190d0ef8662ee76` · **Druh:** `KtPropertyAccessor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:121`.

```kotlin
get() =
```

Vyhodnotí technický úspěch výsledku relace.

**Vstupy:** error:Throwable?

**Výsledek:** Boolean error==null.

**Postup a invarianty:** Nekontroluje phase, releaseConfirmed, počet záznamů nebo COMPLETE. Proto mohou NO_SEGMENT,NO_EVENT_REPORT a MAX_BATCHES uspět.

**Vedlejší účinky:** Čisté čtení polí, bez změny stavu nebo I/O.

**Chyby a zotavení:** Bez vlastní výjimkové obsluhy; významové omezení uvádí výsledek a karta.

**Volající a závislosti:** run,stopCondition nebo NovoPenPlugin.deliver podle příslušné vlastnosti.

**Čas a souběh:** Synchronní odvozená vlastnost z již drženého záznamu.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-run-synthetic-short-association-fails`](novopen-kontroly.md#check-native-pen-jvm-run-synthetic-short-association-fails). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-0558390406169b7b"></a>
### `NovoPenSession.Stats`

**ID:** `SYMBOL-0558390406169b7b` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:125`.

```kotlin
class Stats
```

Shromažďuje diagnostiku průběhu a ukončení relace.

**Vstupy:** Fáze default SELECT, důvod ERROR, čítače 0, markery false, errorClass null. Obsahuje exchanges/transceives/batches/validCount/unknownSizeCount/unitExponentAnomalies/nonOkStatusWords a čas zahájení/trvání v ms. Počty nejsou klinický výsledek.

**Výsledek:** Pojmenovaný datový/stavový typ této relace.

**Postup a invarianty:** Fáze default SELECT, důvod ERROR, čítače 0, markery false, errorClass null. Obsahuje exchanges/transceives/batches/validCount/unknownSizeCount/unitExponentAnomalies/nonOkStatusWords a čas zahájení/trvání v ms. Počty nejsou klinický výsledek.

**Vedlejší účinky:** Vytvoření hodnot a uchování dat v paměti; samotný typ nemá transport ani DB.

**Chyby a zotavení:** Další validace nad popsaná pole se nevynucuje jen konstrukcí typu.

**Volající a závislosti:** NovoPenSession.run a související parsery; význam polí rozvádí technická kapitola.

**Čas a souběh:** Životnost jedné relace nebo jejího výsledku; u Stats jde o sdílený měnitelný objekt.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-14e19d5cfc8f3e4d"></a>
### `NovoPenSession.run`

**ID:** `SYMBOL-14e19d5cfc8f3e4d` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:154`.

```kotlin
fun run(): Result
```

Provádí celé řízení relace a rozhodne, zda se mohou vrátit načtené záznamy.

**Vstupy:** Stav session, callbacky, reader a clock z konstruktoru. Základní SELECT sekvence probíhá před první explicitní kontrolou zrušení.

**Výsledek:** Result(model,serial,startTime,records,stats,error); při error jsou records prázdné, i když počty v diagnostice zachycují dříve přijaté položky.

**Postup a invarianty:** SELECT→ASSOCIATION(AARQ)→CONFIG→MDS→SEGMENT_INFO; zpracuje jen první segment. V TRANSFER připojí celou batch, vytvoří validBatch a v pořadí vyhodnotí count 0, watermark, cancel, maxBatches, jinak potvrzení. Při lastEntrySeen a následném RLRQ je COMPLETE; jiný předčasný konec vytvoří chybu. Ne-event odpověď bez lastEntrySeen končí NO_EVENT_REPORT bez vlastní chyby. Nakonec releaseIfNeeded, případný CANCELLED převede na error, spočte statistiky a vrátí výsledek.

**Vedlejší účinky:** Čte a odesílá přes reader, mění fázi, sequence, associated/closed a Stats. NO_SEGMENT, NO_EVENT_REPORT a MAX_BATCHES mohou zůstat bez error; neprokazují přečtení celé paměti.

**Chyby a zotavení:** Zachytí Throwable hlavního try. Chyba uvolnění neanuluje automaticky dříve úspěšný přenos. Závěrečný clock a sestavení výsledku nejsou ve stejném catch.

**Volající a závislosti:** NovoPenPlugin; knihovní serializace APDU/konfigurace/MDS, vlastní parseSegmentData, sendPhd a releaseIfNeeded.

**Čas a souběh:** Zrušení kontroluje ve vybraných fázích a po batch, nikoli po každém chunku. Záznamy zůstávají v pořadí příjmu, bez místní deduplikace. Duration=clock−startedAt bez ořezu.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-run-synthetic-short-association-fails`](novopen-kontroly.md#check-native-pen-jvm-run-synthetic-short-association-fails), [`CHECK-NATIVE-PEN-JVM-run-failure-no-partial-records`](novopen-kontroly.md#check-native-pen-jvm-run-failure-no-partial-records), [`CHECK-NATIVE-PEN-JVM-run-failure-phase`](novopen-kontroly.md#check-native-pen-jvm-run-failure-phase), [`CHECK-NATIVE-PEN-JVM-run-no-release-before-associated`](novopen-kontroly.md#check-native-pen-jvm-run-no-release-before-associated). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end), [`CALC-NOVOPEN-RELEASE`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release), [`CALC-NOVOPEN-READ-COUNTERS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-5619f4cfdc7ca1e4"></a>
### `@event:session.selectValidBatchRecords`

**ID:** `SYMBOL-5619f4cfdc7ca1e4` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:255`.

```kotlin
{ ... }
```

Vybere známé velikosti pro posouzení watermarku.

**Vstupy:** PenRecord právě přijaté batch.

**Výsledek:** it.isValid.

**Postup a invarianty:** Samotný seznam všech přijatých records zůstane i s neúplnými záznamy.

**Vedlejší účinky:** Pouze čte isValid; původní records se tím nevyprázdní ani nefiltruje.

**Chyby a zotavení:** Bez vlastní chybové obsluhy, použije ji řídicí run.

**Volající a závislosti:** run při sestavení validBatch hned po records.addAll(batch.records).

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-RECORD-VALIDITY`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity), [`CALC-NOVOPEN-WATERMARK`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-watermark).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-b98146335126a2ce"></a>
### `@event:session.countValidRecords`

**ID:** `SYMBOL-b98146335126a2ce` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:305`.

```kotlin
{ ... }
```

Spočte velikost známé části načtených mezivýsledků.

**Vstupy:** PenRecord z interního shromážděného seznamu.

**Výsledek:** it.isValid pro count.

**Postup a invarianty:** Počítá i při pozdějším error, ačkoli Result.records se pak vyprázdní.

**Vedlejší účinky:** Pouze predikát count; přiřazení diagnostického počtu provádí run.

**Chyby a zotavení:** Bez vlastní chybové obsluhy.

**Volající a závislosti:** Závěr run: records.count do stats.validCount, ještě před rozhodnutím o prázdných Result.records při error.

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-READ-COUNTERS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-5f8a3e7595caa32a"></a>
### `@event:session.countUnknownRecords`

**ID:** `SYMBOL-5f8a3e7595caa32a` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:306`.

```kotlin
{ ... }
```

Spočte záznamy bez platně známé velikosti.

**Vstupy:** PenRecord z interního shromážděného seznamu.

**Výsledek:** !it.isValid pro count.

**Postup a invarianty:** Nejde o počet podaných dávek 0 U ani počet nově uložených DB záznamů.

**Vedlejší účinky:** Pouze neguje isValid pro sčítání; nevyrobí nulovou dávku ani nic neukládá.

**Chyby a zotavení:** Bez vlastní chybové obsluhy.

**Volající a závislosti:** Závěr run: records.count do stats.unknownSizeCount.

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-READ-COUNTERS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-106e2374350dedbe"></a>
### `@event:session.countExponentAnomalies`

**ID:** `SYMBOL-106e2374350dedbe` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:307`.

```kotlin
{ ... }
```

Spočte platně označené záznamy s neobvyklým exponentovým vzorem.

**Vstupy:** PenRecord z interního seznamu.

**Výsledek:** it.isValid&&!it.exponentOk pro count.

**Postup a invarianty:** Je pouze diagnostický, tyto záznamy nejsou tímto filtrem z doses vyloučené.

**Vedlejší účinky:** Pouze vyhodnotí isValid&&!exponentOk; známé dávky z výsledku neodstraňuje.

**Chyby a zotavení:** Bez vlastní chybové obsluhy.

**Volající a závislosti:** Závěr run: records.count do stats.unitExponentAnomalies.

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-READ-COUNTERS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters), [`CALC-NOVOPEN-RECORD-VALIDITY`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-e339ec6547ba3f4e"></a>
### `NovoPenSession.statsSnapshot`

**ID:** `SYMBOL-e339ec6547ba3f4e` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:319`.

```kotlin
fun statsSnapshot(): Stats =
```

Předá aktuální diagnostický stav relace volajícímu.

**Vstupy:** Živý interní objekt Stats.

**Výsledek:** Stejná reference Stats, nikoli neměnná kopie.

**Postup a invarianty:** Vrátí stats bez serializace, zamykání nebo kopírování.

**Vedlejší účinky:** Sama nic nemění; volající dostane měnitelný objekt.

**Chyby a zotavení:** Bez vlastní chybové obsluhy; název snapshot nezaručuje časově konzistentní kopii.

**Volající a závislosti:** Dokumentační kontrola a případní diagnosticky čtoucí volající; Stats jinak vstupuje do Result.

**Čas a souběh:** Při souběžném čtení může být mezi změnami počítadel.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-transport-non-ok-counted`](novopen-kontroly.md#check-native-pen-jvm-transport-non-ok-counted), [`CHECK-NATIVE-PEN-JVM-control-abort-marker`](novopen-kontroly.md#check-native-pen-jvm-control-abort-marker). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-455dcb94f0989556"></a>
### `NovoPenSession.releaseIfNeeded`

**ID:** `SYMBOL-455dcb94f0989556` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:325`.

```kotlin
private fun releaseIfNeeded()
```

Pokusí se nejvýše jednou ukončit otevřenou asociaci vlastní žádostí RLRQ.

**Vstupy:** associated,closed,Stats a aktuální fáze. Při !associated nebo closed okamžitě končí.

**Výsledek:** Unit; markery releaseSent/releaseConfirmed a closed, případně diagnostická errorClass.

**Postup a invarianty:** Zapamatuje fázi, přepne RELEASE, nastaví releaseSent a pošle RLRQ. RLRE potvrzuje, RLRQ řeší přes handlePenControl, ABRT pouze označí. Neznámou odpověď dál neobsluhuje. Finally nastaví closed a obnoví předchozí fázi, pokud zůstala RELEASE.

**Vedlejší účinky:** Může odeslat jednu PHD žádost a případně odpověď při kolizi. Nezapisuje dávky.

**Chyby a zotavení:** Throwable se pohltí. Je-li errorClass prázdná a endReason není ERROR, zapíše release:<třída>. Result.error tím samo nevznikne.

**Volající a závislosti:** Závěr run; sendPhd, atOf a handlePenControl.

**Čas a souběh:** Best effort bez opakování. releaseSent zaznamenává pokus před transportem, nikoli potvrzené uvolnění.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-run-no-release-before-associated`](novopen-kontroly.md#check-native-pen-jvm-run-no-release-before-associated). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-RELEASE`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-ea3ce4fa520348a5"></a>
### `NovoPenSession.handlePenControl`

**ID:** `SYMBOL-ea3ce4fa520348a5` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:355`.

```kotlin
private fun handlePenControl(apduBytes: ByteArray): Boolean
```

Rozpozná žádost pera o ukončení nebo přerušení a zabrání dalšímu běžnému odesílání.

**Vstupy:** APDU bytes; atOf používá první dva bajty, krátké pole znamená nerozpoznáno.

**Výsledek:** True pro RLRQ/ABRT, jinak false; stavové příznaky v Stats.

**Postup a invarianty:** RLRQ označí releasedByPen; při dosavadním ERROR nastaví RELEASED_BY_PEN. Při !closed nastaví closed ještě před pokusem o RLRE. ABRT nastaví abortedByPen, případně ABORTED_BY_PEN a closed, nic neodesílá.

**Vedlejší účinky:** RLRQ může odeslat RLRE přes sendPhd; ABRT jen mění stav.

**Chyby a zotavení:** Výjimka odesílání RLRE se pohltí. True znamená zpracovaný řídicí typ, ne prokázané doručení odpovědi.

**Volající a závislosti:** run při jednotlivých fázích a po batch; releaseIfNeeded při kolizi.

**Čas a souběh:** closed brání druhému pokusu o RLRE v této instanci; nejde o globální transakční zámek.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-control-abort-recognized`](novopen-kontroly.md#check-native-pen-jvm-control-abort-recognized), [`CHECK-NATIVE-PEN-JVM-control-abort-marker`](novopen-kontroly.md#check-native-pen-jvm-control-abort-marker), [`CHECK-NATIVE-PEN-JVM-control-abort-reason`](novopen-kontroly.md#check-native-pen-jvm-control-abort-reason), [`CHECK-NATIVE-PEN-JVM-control-unrelated-false`](novopen-kontroly.md#check-native-pen-jvm-control-unrelated-false). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end), [`CALC-NOVOPEN-RELEASE`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-13414341b7e7ee7c"></a>
### `NovoPenSession.checkCancelled`

**ID:** `SYMBOL-13414341b7e7ee7c` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:381`.

```kotlin
private fun checkCancelled()
```

Převede požadavek uživatele na řízené ukončení relace.

**Vstupy:** Callback isCancelled.

**Výsledek:** Při false Unit; při true PenEndedException(CANCELLED).

**Postup a invarianty:** Při true nejdříve uloží endReason=CANCELLED a potom vyhodí výjimku.

**Vedlejší účinky:** Změní příčinu konce; sama neodpojí reader ani nevypne RF.

**Chyby a zotavení:** Výjimku zpracuje hlavní blok try v run, následně proběhne pokus o uvolnění.

**Volající a závislosti:** run před MDS, segmenty a přenosem. Pozdější batch větev čte isCancelled přímo.

**Čas a souběh:** Je to kooperativní kontrola na určených místech, ne okamžité přerušení blokujícího transportu.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-703c707992eda379"></a>
### `NovoPenSession.sendConfirm`

**ID:** `SYMBOL-703c707992eda379` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:388`.

```kotlin
private fun sendConfirm(batch: SegmentBatch): ByteArray =
```

Potvrdí skutečně přijatou batch protokolových záznamů.

**Vstupy:** SegmentBatch: invokeId,instance,index,count všech záznamů, včetně neznámé velikosti.

**Výsledek:** ByteArray následující APDU z sendPhd.

**Postup a invarianty:** Sestaví confirmedXfer s eventRequestData(instance,index,count,true), serializuje a předá sendPhd.

**Vedlejší účinky:** Odeslání potvrzení může vyzvednout další batch; nejde o databázové potvrzení importu.

**Chyby a zotavení:** Výjimky knihovní serializace/transportu se předávají run.

**Volající a závislosti:** run u count 0 a pokračování přenosu; na watermarku se tato batch dál nepotvrzuje.

**Čas a souběh:** Použije count z protokolu, nikoli velikost filtrovaného validBatch.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-TRANSFER-END`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-2e21ec8f6349db44"></a>
### `NovoPenSession.transceive`

**ID:** `SYMBOL-2e21ec8f6349db44` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:401`.

```kotlin
private fun transceive(command: ByteArray): ByteArray
```

Odešle jednu transportní výměnu a oddělí stavové bajty od payloadu.

**Vstupy:** Command ByteArray a předaný DataReader.

**Výsledek:** Payload odpovědi bez posledních dvou SW bajtů.

**Postup a invarianty:** transceives++, onDataSent, readData, onDataReceived. Odpověď kratší 2 je chyba. SW přečte big-endian; odlišný od0x9000 jen přičte do nonOkStatusWords.

**Vedlejší účinky:** Komunikuje výhradně přes reader a mění počítadla. V dokumentačním běhu reader pouze vrací RAM bytes.

**Chyby a zotavení:** Krátká odpověď NovoPenProtocolException; jiné chyby provideru se šíří. SW!=9000 samo výjimku nevytvoří.

**Volající a závislosti:** run pro SELECT a sendPhd pro zápis/čtení/ACK.

**Čas a souběh:** Synchronní operace bez vlastní retry smyčky a bez kontroly cancel v tomto helperu.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-transport-non-ok-payload-stripped`](novopen-kontroly.md#check-native-pen-jvm-transport-non-ok-payload-stripped), [`CHECK-NATIVE-PEN-JVM-transport-non-ok-counted`](novopen-kontroly.md#check-native-pen-jvm-transport-non-ok-counted), [`CHECK-NATIVE-PEN-JVM-transport-provider-order`](novopen-kontroly.md#check-native-pen-jvm-transport-provider-order), [`CHECK-NATIVE-PEN-JVM-transport-short-response-error`](novopen-kontroly.md#check-native-pen-jvm-transport-short-response-error). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-READ-COUNTERS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-059f480df6e84bce"></a>
### `NovoPenSession.sendPhd`

**ID:** `SYMBOL-059f480df6e84bce` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:414`.

```kotlin
private fun sendPhd(content: ByteArray): ByteArray
```

Vymění jednu PHD zprávu přes NDEF soubor a přečte její odpověď po blocích.

**Vstupy:** Content APDU bytes, sequence a reader. Prázdný content je platný dotaz na další odpověď.

**Výsledek:** Obsah dekódovaného PHD; při délce 0 prázdný ByteArray.

**Postup a invarianty:** exchanges++, PhdPacket(sequence++), T4Update. Přečte u16 délku; při 0 hned vrátí prázdné. Jinak čte po nejvýše 255 bytech, dekóduje packet, nastaví sequence=result.seq+1, odešle T4_ACK a vrátí content.

**Vedlejší účinky:** Několik transceive a změna sequence/počítadel; jedna exchanges není jedna NFC výměna.

**Chyby a zotavení:** U délky 0 není následný ACK ani parse. Chyby transportu/dekódování se šíří volajícímu.

**Volající a závislosti:** run,sendConfirm,releaseIfNeeded,handlePenControl; knihovní PhdPacket/T4Update a vlastní parsePhdPacket.

**Čas a souběh:** Bloková smyčka nemá samostatný cancel callback ani vlastní retry. Není to nativní timeout celé relace.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Pravidla:** [`CALC-NOVOPEN-READ-COUNTERS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-1fe1568b543384bc"></a>
### `NovoPenSession.Phd`

**ID:** `SYMBOL-1fe1568b543384bc` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:439`.

```kotlin
private class Phd(val seq: Int, val content: ByteArray)
```

Uchová dekódovanou sekvenci a obsah jedné PHD obálky.

**Vstupy:** seq:Int a content:ByteArray, bez další vlastní validace nebo ochranné kopie.

**Výsledek:** Pojmenovaný datový/stavový typ této relace.

**Postup a invarianty:** seq:Int a content:ByteArray, bez další vlastní validace nebo ochranné kopie.

**Vedlejší účinky:** Vytvoření hodnot a uchování dat v paměti; samotný typ nemá transport ani DB.

**Chyby a zotavení:** Další validace nad popsaná pole se nevynucuje jen konstrukcí typu.

**Volající a závislosti:** NovoPenSession.run a související parsery; význam polí rozvádí technická kapitola.

**Čas a souběh:** Životnost jedné relace nebo jejího výsledku; u Stats jde o sdílený měnitelný objekt.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-bbda5ad22830094f"></a>
### `NovoPenSession.Phd.<init>`

**ID:** `SYMBOL-bbda5ad22830094f` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:439`.

```kotlin
(val seq: Int, val content: ByteArray)
```

Vytvoří NovoPenSession.Phd s přesně předanými parametry.

**Vstupy:** seq:Int a content:ByteArray uchová bez klonování.

**Výsledek:** Nová instance příslušného typu.

**Postup a invarianty:** seq:Int a content:ByteArray uchová bez klonování.

**Vedlejší účinky:** Alokace a přiřazení polí v paměti, bez přímého NFC nebo DB.

**Chyby a zotavení:** Konstruktor nepřidává domyšlené kontroly dávky, čerstvosti nebo úspěšnosti.

**Volající a závislosti:** parsePhdPacket po přečtení hlavičky, nízkého nibblu sekvence a dostupného obsahu.

**Čas a souběh:** Synchronní vytvoření; uchované referenční objekty se automaticky nekopírují.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-b5e4423dd488146f"></a>
### `NovoPenSession.parsePhdPacket`

**ID:** `SYMBOL-b5e4423dd488146f` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:442`.

```kotlin
private fun parsePhdPacket(bytes: ByteArray): Phd
```

Vyjme sekvenci a dostupný obsah z PHD obálky odpovědi.

**Vstupy:** Bytes obálky, lokální index p.

**Výsledek:** Phd(seq=chk&0x0F, content).

**Postup a invarianty:** Čte opcode, přeskočí typeLength, payloadLen zmenší o sekvenční bajt. ID délku čte jen při bitu 3; přeskočí 3 bajty typu a případné ID, přečte chk. Obsah zkrátí na minimum deklarované nezáporné délky a dostupných bajtů.

**Vedlejší účinky:** Jen lokální alokace a indexy; žádné I/O.

**Chyby a zotavení:** Lokální ub vyhodí NovoPenProtocolException při chybějícím bajtu. Kratší zbývající payload sám neodmítá. Nevaliduje doslova PHD text, typeLength ani všechny NDEF příznaky.

**Volající a závislosti:** run při asociaci a sendPhd při nenulové odpovědi; lokální ub a kontejner Phd.

**Čas a souběh:** Sekvenční číslo omezuje na nízký nibble přijatého chk; helper neřeší souběh.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-phd-sequence-low-nibble`](novopen-kontroly.md#check-native-pen-jvm-phd-sequence-low-nibble), [`CHECK-NATIVE-PEN-JVM-phd-two-content-bytes`](novopen-kontroly.md#check-native-pen-jvm-phd-two-content-bytes), [`CHECK-NATIVE-PEN-JVM-phd-shortened-content-not-rejected`](novopen-kontroly.md#check-native-pen-jvm-phd-shortened-content-not-rejected), [`CHECK-NATIVE-PEN-JVM-phd-short-packet-error`](novopen-kontroly.md#check-native-pen-jvm-phd-short-packet-error). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-e499d43d45c2a67e"></a>
### `NovoPenSession.parsePhdPacket.ub`

**ID:** `SYMBOL-e499d43d45c2a67e` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:444`.

```kotlin
fun ub(): Int
```

Čte jeden bajt PHD obálky jako nezáporný integer a posune lokální kurzor.

**Vstupy:** Uzavřený bytes a p z parsePhdPacket.

**Výsledek:** Int 0..255, p se zvýší o1.

**Postup a invarianty:** Ověří p<bytes.size, potom vrátí bytes[p++]&0xFF.

**Vedlejší účinky:** Mění pouze lokální p nadřazeného volání.

**Chyby a zotavení:** NovoPenProtocolException truncated PHD packet při konci vstupu.

**Volající a závislosti:** Jednotlivé položky hlavičky v parsePhdPacket.

**Čas a souběh:** Synchronní lokální helper pro jednu obálku.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-phd-short-packet-error`](novopen-kontroly.md#check-native-pen-jvm-phd-short-packet-error). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-41d13db74f24ba5a"></a>
### `NovoPenSession.safeParse`

**ID:** `SYMBOL-41d13db74f24ba5a` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:462`.

```kotlin
private fun safeParse(apduBytes: ByteArray): Apdu? =
```

Bezpečně zkusí knihovní dekódování obecné APDU.

**Vstupy:** APDU ByteArray.

**Výsledek:** Apdu nebo null.

**Postup a invarianty:** Při méně 4 bajtech null; jinak ApduDeserializer.fromByteArray, výjimka Exception se změní na null.

**Vedlejší účinky:** Jen dekódování a alokace knihovních dat, bez I/O.

**Chyby a zotavení:** Nepohltí libovolný Throwable. Null je nerozpoznaná nebo chybně dekódovaná APDU, ne prázdná dávka 0 U.

**Volající a závislosti:** run při asociaci,konfiguraci,MDS a segmentových informacích.

**Čas a souběh:** Bez sdíleného mutable stavu v helperu; závisí na verzi knihovny.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-742c09d38ab852af"></a>
### `NovoPenSession.SegmentBatch`

**ID:** `SYMBOL-742c09d38ab852af` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:474`.

```kotlin
private class SegmentBatch(
        val invokeId: Int,
        val instance: Int,
        val index: Int,
        val count: Int,
        val status: Int,
        val records: List<PenRecord>,
    )
```

Předá popis a všechny rekordy jedné batch mezi parserem a řídicí smyčkou.

**Vstupy:** invokeId,instance,index,count,status a List\<PenRecord>; count se používá i v potvrzení, nezaměňovat za počet validních dávek.

**Výsledek:** Pojmenovaný datový/stavový typ této relace.

**Postup a invarianty:** invokeId,instance,index,count,status a List\<PenRecord>; count se používá i v potvrzení, nezaměňovat za počet validních dávek.

**Vedlejší účinky:** Vytvoření hodnot a uchování dat v paměti; samotný typ nemá transport ani DB.

**Chyby a zotavení:** Další validace nad popsaná pole se nevynucuje jen konstrukcí typu.

**Volající a závislosti:** NovoPenSession.run a související parsery; význam polí rozvádí technická kapitola.

**Čas a souběh:** Životnost jedné relace nebo jejího výsledku; u Stats jde o sdílený měnitelný objekt.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-3e1ddb201f85e36b"></a>
### `NovoPenSession.SegmentBatch.<init>`

**ID:** `SYMBOL-3e1ddb201f85e36b` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:474`.

```kotlin
(
        val invokeId: Int,
        val instance: Int,
        val index: Int,
        val count: Int,
        val status: Int,
        val records: List<PenRecord>,
    )
```

Vytvoří NovoPenSession.SegmentBatch s přesně předanými parametry.

**Vstupy:** invokeId,instance,index,count,status a records uchová jako parametry batch. Ověření count/délky provádí parser před konstrukcí.

**Výsledek:** Nová instance příslušného typu.

**Postup a invarianty:** invokeId,instance,index,count,status a records uchová jako parametry batch. Ověření count/délky provádí parser před konstrukcí.

**Vedlejší účinky:** Alokace a přiřazení polí v paměti, bez přímého NFC nebo DB.

**Chyby a zotavení:** Konstruktor nepřidává domyšlené kontroly dávky, čerstvosti nebo úspěšnosti.

**Volající a závislosti:** parseSegmentData po přečtení hlavičky a dekódování count položek.

**Čas a souběh:** Synchronní vytvoření; uchované referenční objekty se automaticky nekopírují.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-b14bede2bdf41770"></a>
### `NovoPenSession.parseSegmentData`

**ID:** `SYMBOL-b14bede2bdf41770` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:483`.

```kotlin
private fun parseSegmentData(apdu: ByteArray): SegmentBatch?
```

Dekóduje batch všech záznamů včetně dávek bez známé velikosti.

**Vstupy:** APDU ByteArray, clock v milisekundách od epochy. Integers protokolu čte big-endian; relativní časy jsou signed 32bitová čísla sekund.

**Výsledek:** SegmentBatch nebo null pro jiný typ; records obsahuje i nevalidní PenRecord.

**Postup a invarianty:** Ověří PRST, confirmed event report a event 3361. Přečte invokeId,reportRelTime,instance,index,count,status; některé deklarované délky pouze přeskočí. Count musí být nezáporný a count*12 se vejít do vstupu. Jednou načte now pro batch; každý record má doseRel,rawUnits,flags a timeMs=now−(reportRelTime.toLong−doseRel.toLong)*1000.

**Vedlejší účinky:** Alokuje list a rekordy. Žádná databáze, filtrování velikosti, třídění, deduplikace ani oprava budoucího času.

**Chyby a zotavení:** Vlastní NovoPenProtocolException se zachová; IndexOutOfBounds změní na segment data: truncated. Není úplným validátorem všech deklarovaných délek ani univerzálním omezením alokace.

**Volající a závislosti:** run po přijetí odpovědi; u16,s32,clock,SegmentBatch a PenRecord.

**Čas a souběh:** Čas telefonu se bere pro každou batch zvlášť. Posun hodin se může promítnout do rekonstruovaných časů. Budoucí i záporné relativní rozdíly se neořezávají.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-decoder-time-60-seconds`](novopen-kontroly.md#check-native-pen-jvm-decoder-time-60-seconds), [`CHECK-NATIVE-PEN-JVM-decoder-units`](novopen-kontroly.md#check-native-pen-jvm-decoder-units), [`CHECK-NATIVE-PEN-JVM-decoder-future-not-clamped`](novopen-kontroly.md#check-native-pen-jvm-decoder-future-not-clamped), [`CHECK-NATIVE-PEN-JVM-decoder-signed-relative-time`](novopen-kontroly.md#check-native-pen-jvm-decoder-signed-relative-time), [`CHECK-NATIVE-PEN-JVM-decoder-keeps-unknown-record`](novopen-kontroly.md#check-native-pen-jvm-decoder-keeps-unknown-record), [`CHECK-NATIVE-PEN-JVM-decoder-keeps-record-order`](novopen-kontroly.md#check-native-pen-jvm-decoder-keeps-record-order), [`CHECK-NATIVE-PEN-JVM-decoder-empty-batch`](novopen-kontroly.md#check-native-pen-jvm-decoder-empty-batch), [`CHECK-NATIVE-PEN-JVM-decoder-short-header-null`](novopen-kontroly.md#check-native-pen-jvm-decoder-short-header-null), [`CHECK-NATIVE-PEN-JVM-decoder-wrong-at-null`](novopen-kontroly.md#check-native-pen-jvm-decoder-wrong-at-null), [`CHECK-NATIVE-PEN-JVM-decoder-wrong-choice-null`](novopen-kontroly.md#check-native-pen-jvm-decoder-wrong-choice-null), [`CHECK-NATIVE-PEN-JVM-decoder-wrong-event-null`](novopen-kontroly.md#check-native-pen-jvm-decoder-wrong-event-null), [`CHECK-NATIVE-PEN-JVM-decoder-truncated-record`](novopen-kontroly.md#check-native-pen-jvm-decoder-truncated-record), [`CHECK-NATIVE-PEN-JVM-decoder-negative-count`](novopen-kontroly.md#check-native-pen-jvm-decoder-negative-count), [`CHECK-NATIVE-PEN-JVM-decoder-declared-lengths-not-validator`](novopen-kontroly.md#check-native-pen-jvm-decoder-declared-lengths-not-validator). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-RECORD-TIME`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-time), [`CALC-NOVOPEN-RECORD-VALIDITY`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity), [`CALC-NOVOPEN-DOSE-UNITS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-dose-units).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-7ce863240b5f1e8b"></a>
### `@event:session.decodeBatchRecord`

**ID:** `SYMBOL-7ce863240b5f1e8b` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:507`.

```kotlin
{ ... }
```

Dekóduje jednu dvanáctibajtovou položku batch a rekonstruuje čas.

**Vstupy:** Opakování count, uzavřené APDU,p,reportRelTime a jednou načtenýnow.

**Výsledek:** Přidání PenRecord do lokálního seznamu.

**Postup a invarianty:** Přečte doseRel/rawUnits/flags signed 32bitová čísla, posune p a použije now−(reportRelTime−doseRel)*1000; bez třídění nebo normalizace budoucnosti.

**Vedlejší účinky:** Posune lokální p o12 bajtů a přidá jeden PenRecord do lokálního seznamu.

**Chyby a zotavení:** Nedostatek bajtů ze s32 zpracuje vnější parser; žádný samostatný catch v callbacku.

**Volající a závislosti:** parseSegmentData: repeat(count) nad právě dekódovanou batch.

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-decoder-time-60-seconds`](novopen-kontroly.md#check-native-pen-jvm-decoder-time-60-seconds), [`CHECK-NATIVE-PEN-JVM-decoder-future-not-clamped`](novopen-kontroly.md#check-native-pen-jvm-decoder-future-not-clamped), [`CHECK-NATIVE-PEN-JVM-decoder-signed-relative-time`](novopen-kontroly.md#check-native-pen-jvm-decoder-signed-relative-time), [`CHECK-NATIVE-PEN-JVM-decoder-keeps-unknown-record`](novopen-kontroly.md#check-native-pen-jvm-decoder-keeps-unknown-record). Připsány pouze konkrétní výše uvedené případy.

**Pravidla:** [`CALC-NOVOPEN-RECORD-TIME`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-time).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-9cf2a75dcb55b387"></a>
### `NovoPenSession.atOf`

**ID:** `SYMBOL-9cf2a75dcb55b387` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:523`.

```kotlin
private fun atOf(apdu: ByteArray): Int? =
```

Rozpozná dvoubajtový typ APDU bez vyžadování celého těla.

**Vstupy:** APDU bytes.

**Výsledek:** Int typu z u16 nebo null při délce < 2.

**Postup a invarianty:** Zkontroluje minimální délku, pak přečte první dva bajty big-endian.

**Vedlejší účinky:** Bez I/O a změny stavu.

**Chyby a zotavení:** Null samo neznamená chybový typ; volající rozhoduje o konci relace.

**Volající a závislosti:** handlePenControl a releaseIfNeeded.

**Čas a souběh:** Čistý synchronní helper.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-control-abort-recognized`](novopen-kontroly.md#check-native-pen-jvm-control-abort-recognized), [`CHECK-NATIVE-PEN-JVM-control-unrelated-false`](novopen-kontroly.md#check-native-pen-jvm-control-unrelated-false). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-9d0efce903814f05"></a>
### `NovoPenSession.u16`

**ID:** `SYMBOL-9d0efce903814f05` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:525`.

```kotlin
private fun u16(b: ByteArray, o: Int): Int
```

Přečte nezáporný big-endian16bitový integer z daného offsetu.

**Vstupy:** ByteArray b a offset o používaný interními parsery.

**Výsledek:** Int 0..65535.

**Postup a invarianty:** Ověří o+2<=size, maskuje oba bajty 0xFF, první posune 8 a spojí OR.

**Vedlejší účinky:** Bez vedlejších účinků.

**Chyby a zotavení:** Při nedostatku bajtů NovoPenProtocolException truncated u16. Nemá samostatnou bránu pro libovolný záporný externí offset.

**Volající a závislosti:** run délka,sendPhd délka,parseSegmentData a atOf.

**Čas a souběh:** Čistý synchronní výpočet.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-decoder-time-60-seconds`](novopen-kontroly.md#check-native-pen-jvm-decoder-time-60-seconds), [`CHECK-NATIVE-PEN-JVM-run-synthetic-short-association-fails`](novopen-kontroly.md#check-native-pen-jvm-run-synthetic-short-association-fails). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-e1fc8053795350c8"></a>
### `NovoPenSession.s32`

**ID:** `SYMBOL-e1fc8053795350c8` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:530`.

```kotlin
private fun s32(b: ByteArray, o: Int): Int
```

Přečte podepsaný big-endian32bitový integer z dat segmentu.

**Vstupy:** ByteArray b a interní offset o.

**Výsledek:** Kotlin Int včetně záporných hodnot.

**Postup a invarianty:** Ověří čtyři dostupné bajty, každý maskuje 0xFF a skládá posuny 24/16/8/0 do signed Int.

**Vedlejší účinky:** Bez vedlejších účinků.

**Chyby a zotavení:** Nedostatek bajtů IndexOutOfBoundsException; parseSegmentData ji převádí na protokolovou chybu.

**Volající a závislosti:** parseSegmentData pro časy,index,count,rawUnits a flags.

**Čas a souběh:** Long převod pro rozdíl času provádí až volající.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-decoder-signed-relative-time`](novopen-kontroly.md#check-native-pen-jvm-decoder-signed-relative-time), [`CHECK-NATIVE-PEN-JVM-decoder-negative-count`](novopen-kontroly.md#check-native-pen-jvm-decoder-negative-count). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-4eef7f27990175ec"></a>
### `PenRecord`

**ID:** `SYMBOL-4eef7f27990175ec` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:544`.

```kotlin
data class PenRecord(val timeMs: Long, val rawUnits: Int, val flags: Int)
```

Zachová čas, raw množství a příznaky jednotlivého záznamu z paměti pera.

**Vstupy:** timeMs v milisekundách od epochy,rawUnits signedInt jako bitové pole,flags. isValid rozhoduje o známé velikosti; units low16/10 U; exponentOk jen diagnostika. Datová třída sama nefiltruje ani neukládá.

**Výsledek:** Pojmenovaný datový/stavový typ této relace.

**Postup a invarianty:** timeMs v milisekundách od epochy,rawUnits signedInt jako bitové pole,flags. isValid rozhoduje o známé velikosti; units low16/10 U; exponentOk jen diagnostika. Datová třída sama nefiltruje ani neukládá.

**Vedlejší účinky:** Vytvoření hodnot a uchování dat v paměti; samotný typ nemá transport ani DB.

**Chyby a zotavení:** Další validace nad popsaná pole se nevynucuje jen konstrukcí typu.

**Volající a závislosti:** NovoPenSession.run a související parsery; význam polí rozvádí technická kapitola.

**Čas a souběh:** Životnost jedné relace nebo jejího výsledku; u Stats jde o sdílený měnitelný objekt.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-b79447769457636b"></a>
### `PenRecord.<init>`

**ID:** `SYMBOL-b79447769457636b` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:544`.

```kotlin
(val timeMs: Long, val rawUnits: Int, val flags: Int)
```

Vytvoří PenRecord s přesně předanými parametry.

**Vstupy:** timeMs:Long,rawUnits:Int,flags:Int uloží bez validačního odmítnutí. Platnost se čte samostatným getterem.

**Výsledek:** Nová instance příslušného typu.

**Postup a invarianty:** timeMs:Long,rawUnits:Int,flags:Int uloží bez validačního odmítnutí. Platnost se čte samostatným getterem.

**Vedlejší účinky:** Alokace a přiřazení polí v paměti, bez přímého NFC nebo DB.

**Chyby a zotavení:** Konstruktor nepřidává domyšlené kontroly dávky, čerstvosti nebo úspěšnosti.

**Volající a závislosti:** Callback session.decodeBatchRecord v parseSegmentData; samostatné syntetické příklady vlastností záznamu.

**Čas a souběh:** Synchronní vytvoření; uchované referenční objekty se automaticky nekopírují.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-17db88795437850a"></a>
### `PenRecord.isValid.get`

**ID:** `SYMBOL-17db88795437850a` · **Druh:** `KtPropertyAccessor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:546`.

```kotlin
get() =
```

Rozliší záznam se známou velikostí od neúplného záznamu.

**Vstupy:** flags a low 16 rawUnits.

**Výsledek:** Boolean exactflags==0x08000000 a low 16!=0xFFFF.

**Postup a invarianty:** Není kontrolou fyzického podání ani správného inzulinu. Nulové množství s platnými příznaky může být validní. Exponent se zde nefiltruje.

**Vedlejší účinky:** Čisté čtení polí, bez změny stavu nebo I/O.

**Chyby a zotavení:** Bez vlastní výjimkové obsluhy; významové omezení uvádí výsledek a karta.

**Volající a závislosti:** run,stopCondition nebo NovoPenPlugin.deliver podle příslušné vlastnosti.

**Čas a souběh:** Synchronní odvozená vlastnost z již drženého záznamu.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-record-valid`](novopen-kontroly.md#check-native-pen-jvm-record-valid), [`CHECK-NATIVE-PEN-JVM-record-extra-flag-invalid`](novopen-kontroly.md#check-native-pen-jvm-record-extra-flag-invalid), [`CHECK-NATIVE-PEN-JVM-record-zero-flag-invalid`](novopen-kontroly.md#check-native-pen-jvm-record-zero-flag-invalid), [`CHECK-NATIVE-PEN-JVM-record-sentinel-invalid`](novopen-kontroly.md#check-native-pen-jvm-record-sentinel-invalid), [`CHECK-NATIVE-PEN-JVM-record-valid-zero`](novopen-kontroly.md#check-native-pen-jvm-record-valid-zero), [`CHECK-NATIVE-PEN-JVM-bad-exponent-remains-valid`](novopen-kontroly.md#check-native-pen-jvm-bad-exponent-remains-valid). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-RECORD-VALIDITY`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-bb17c7daac4ea796"></a>
### `PenRecord.units.get`

**ID:** `SYMBOL-bb17c7daac4ea796` · **Druh:** `KtPropertyAccessor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:549`.

```kotlin
get() =
```

Převede nízkých 16 bitů množství na jednotky inzulinu.

**Vstupy:** rawUnits:Int jako raw bitové pole.

**Výsledek:** Double (rawUnits&0xFFFF)/10.0 U.

**Postup a invarianty:** Sám neověřuje isValid; volající musí neúplné záznamy oddělit před použitím číselné dávky.

**Vedlejší účinky:** Čisté čtení polí, bez změny stavu nebo I/O.

**Chyby a zotavení:** Bez vlastní výjimkové obsluhy; významové omezení uvádí výsledek a karta.

**Volající a závislosti:** run,stopCondition nebo NovoPenPlugin.deliver podle příslušné vlastnosti.

**Čas a souběh:** Synchronní odvozená vlastnost z již drženého záznamu.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-units-zero`](novopen-kontroly.md#check-native-pen-jvm-units-zero), [`CHECK-NATIVE-PEN-JVM-units-tenth`](novopen-kontroly.md#check-native-pen-jvm-units-tenth), [`CHECK-NATIVE-PEN-JVM-units-one-and-half`](novopen-kontroly.md#check-native-pen-jvm-units-one-and-half), [`CHECK-NATIVE-PEN-JVM-units-ignore-high-bits`](novopen-kontroly.md#check-native-pen-jvm-units-ignore-high-bits), [`CHECK-NATIVE-PEN-JVM-invalid-units-getter-unguarded`](novopen-kontroly.md#check-native-pen-jvm-invalid-units-getter-unguarded). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-DOSE-UNITS`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-dose-units).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-37df39eaf5188524"></a>
### `PenRecord.exponentOk.get`

**ID:** `SYMBOL-37df39eaf5188524` · **Druh:** `KtPropertyAccessor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:552`.

```kotlin
get() =
```

Zjistí, zda horních 16 bitů odpovídá očekávanému exponentovému vzoru.

**Vstupy:** rawUnits:Int.

**Výsledek:** Boolean (rawUnits ushr16)==0xFF00.

**Postup a invarianty:** Používá unsigned posun. Jde jen o diagnostický čítač anomálií, ne samostatnou bránu importu.

**Vedlejší účinky:** Čisté čtení polí, bez změny stavu nebo I/O.

**Chyby a zotavení:** Bez vlastní výjimkové obsluhy; významové omezení uvádí výsledek a karta.

**Volající a závislosti:** run,stopCondition nebo NovoPenPlugin.deliver podle příslušné vlastnosti.

**Čas a souběh:** Synchronní odvozená vlastnost z již drženého záznamu.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-exponent-good`](novopen-kontroly.md#check-native-pen-jvm-exponent-good), [`CHECK-NATIVE-PEN-JVM-exponent-bad-only-diagnostic`](novopen-kontroly.md#check-native-pen-jvm-exponent-bad-only-diagnostic), [`CHECK-NATIVE-PEN-JVM-bad-exponent-remains-valid`](novopen-kontroly.md#check-native-pen-jvm-bad-exponent-remains-valid). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-RECORD-VALIDITY`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-0226cf0086bff027"></a>
### `NovoPenProtocolException`

**ID:** `SYMBOL-0226cf0086bff027` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:555`.

```kotlin
class NovoPenProtocolException(message: String) : Exception(message)
```

Označí neplatný nebo zkrácený protokolový vstup vlastní relace.

**Vstupy:** Přebírá message a dědí Exception. run ji vrací v error; nedokazuje chybu fyzické dávky.

**Výsledek:** Pojmenovaný datový/stavový typ této relace.

**Postup a invarianty:** Přebírá message a dědí Exception. run ji vrací v error; nedokazuje chybu fyzické dávky.

**Vedlejší účinky:** Vytvoření hodnot a uchování dat v paměti; samotný typ nemá transport ani DB.

**Chyby a zotavení:** Další validace nad popsaná pole se nevynucuje jen konstrukcí typu.

**Volající a závislosti:** NovoPenSession.run a související parsery; význam polí rozvádí technická kapitola.

**Čas a souběh:** Životnost jedné relace nebo jejího výsledku; u Stats jde o sdílený měnitelný objekt.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-732d8871ac703dcb"></a>
### `NovoPenProtocolException.<init>`

**ID:** `SYMBOL-732d8871ac703dcb` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:555`.

```kotlin
(message: String)
```

Vytvoří NovoPenProtocolException s přesně předanými parametry.

**Vstupy:** message:String předá základní Exception; transport neuzavírá.

**Výsledek:** Nová instance příslušného typu.

**Postup a invarianty:** message:String předá základní Exception; transport neuzavírá.

**Vedlejší účinky:** Alokace a přiřazení polí v paměti, bez přímého NFC nebo DB.

**Chyby a zotavení:** Konstruktor nepřidává domyšlené kontroly dávky, čerstvosti nebo úspěšnosti.

**Volající a závislosti:** run při neočekávaných typech; transceive,u16,parsePhdPacket.ub a parseSegmentData při neplatném nebo zkráceném vstupu.

**Čas a souběh:** Synchronní vytvoření; uchované referenční objekty se automaticky nekopírují.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-b4993905ef579e06"></a>
### `PenEndedException`

**ID:** `SYMBOL-b4993905ef579e06` · **Druh:** `KtClass` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:558`.

```kotlin
class PenEndedException(val reason: NovoPenSession.EndReason) :
    Exception("Pen session ended: ${reason.wire}")
```

Předá řízené skončení od pera nebo požadavek zrušení do hlavního výsledku.

**Vstupy:** Nese EndReason; zpráva používá reason.wire. run ji odlišuje od obecné chyby a zachovává příčinu konce.

**Výsledek:** Pojmenovaný datový/stavový typ této relace.

**Postup a invarianty:** Nese EndReason; zpráva používá reason.wire. run ji odlišuje od obecné chyby a zachovává příčinu konce.

**Vedlejší účinky:** Vytvoření hodnot a uchování dat v paměti; samotný typ nemá transport ani DB.

**Chyby a zotavení:** Další validace nad popsaná pole se nevynucuje jen konstrukcí typu.

**Volající a závislosti:** NovoPenSession.run a související parsery; význam polí rozvádí technická kapitola.

**Čas a souběh:** Životnost jedné relace nebo jejího výsledku; u Stats jde o sdílený měnitelný objekt.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-97013252e84be24c"></a>
### `PenEndedException.<init>`

**ID:** `SYMBOL-97013252e84be24c` · **Druh:** `KtPrimaryConstructor` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:558`.

```kotlin
(val reason: NovoPenSession.EndReason)
```

Vytvoří PenEndedException s přesně předanými parametry.

**Vstupy:** reason:EndReason uloží a sestaví zprávu Pen session ended: \<wire>; další účinek zajišťuje run.

**Výsledek:** Nová instance příslušného typu.

**Postup a invarianty:** reason:EndReason uloží a sestaví zprávu Pen session ended: \<wire>; další účinek zajišťuje run.

**Vedlejší účinky:** Alokace a přiřazení polí v paměti, bez přímého NFC nebo DB.

**Chyby a zotavení:** Konstruktor nepřidává domyšlené kontroly dávky, čerstvosti nebo úspěšnosti.

**Volající a závislosti:** checkCancelled, předčasné řídicí konce v run a převod závěrečného CANCELLED na error.

**Čas a souběh:** Synchronní vytvoření; uchované referenční objekty se automaticky nekopírují.

**Stav kontroly:** individuální čtení aktuální implementace; tomuto symbolu zde není připsán samostatný vykonaný případ.

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-d52f3b934d2308f4"></a>
### `NovoPenStop`

**ID:** `SYMBOL-d52f3b934d2308f4` · **Druh:** `KtObjectDeclaration` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:565`.

```kotlin
object NovoPenStop
```

Sdružuje technické pravidlo překryvu pro inkrementální čtení.

**Vstupy:** WATERMARK_OVERLAP_MS=5*60*1000 a předaná mapa watermarků.

**Výsledek:** watermark vrací rozhodovací callback bez I/O.

**Postup a invarianty:** Překryv omezuje předčasné skončení při znovunačtení starších známých záznamů; přesnou podmínku má watermark.

**Vedlejší účinky:** Bez zápisů do úložiště a bez přímé komunikace s perem.

**Chyby a zotavení:** Není univerzální zárukou proti libovolnému driftu nebo neřazené paměti.

**Volající a závislosti:** NovoPenPlugin→NovoPenSession.stopCondition.

**Čas a souběh:** Sdílená konstanta; skutečný watermark patří účtu/uložišti na Dart straně.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-watermark-overlap`](novopen-kontroly.md#check-native-pen-jvm-watermark-overlap). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-WATERMARK`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-watermark).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-cb9b75413a2073bc"></a>
### `NovoPenStop.watermark`

**ID:** `SYMBOL-cb9b75413a2073bc` · **Druh:** `KtNamedFunction` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:581`.

```kotlin
fun watermark(watermarks: Map<String, Long>): (String, List<PenRecord>) -> Boolean =
```

Vytvoří podmínku pro ukončení inkrementálního čtení známého pera.

**Vstupy:** Map<String,Long> série→milisekundy od epochy poslední známé dávky; vrácenému callbacku předává run pouze validBatch.

**Výsledek:** Funkce (serial,List\<PenRecord>)→Boolean.

**Postup a invarianty:** Bez série v mapě false. Jinak threshold=watermark−300000ms a batch.any(timeMs<=threshold). Přesná rovnost zastaví; spouštěcí batch už je připojená k výsledku.

**Vedlejší účinky:** Nevykonává I/O ani nemění watermark; vrácená closure zachycuje předanou mapu, ne nezávislou kopii.

**Chyby a zotavení:** Nefiltruje sama isValid. Bez dodržení kontraktu volajícího může i nevalidní record vyvolat true. Není zárukou pro libovolné pořadí dat či posun hodin.

**Volající a závislosti:** NovoPenPlugin předává funkci do NovoPenSession; run zavolá až při neprázdném validBatch.

**Čas a souběh:** Pětiminutový překryv je technické rozhodnutí. Setter watermarku a deduplikace jsou v Dart/místním úložišti, nikoli zde.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-watermark-overlap`](novopen-kontroly.md#check-native-pen-jvm-watermark-overlap), [`CHECK-NATIVE-PEN-JVM-watermark-unknown-serial`](novopen-kontroly.md#check-native-pen-jvm-watermark-unknown-serial), [`CHECK-NATIVE-PEN-JVM-watermark-empty-batch`](novopen-kontroly.md#check-native-pen-jvm-watermark-empty-batch), [`CHECK-NATIVE-PEN-JVM-watermark-above-edge`](novopen-kontroly.md#check-native-pen-jvm-watermark-above-edge), [`CHECK-NATIVE-PEN-JVM-watermark-on-edge`](novopen-kontroly.md#check-native-pen-jvm-watermark-on-edge), [`CHECK-NATIVE-PEN-JVM-watermark-below-edge`](novopen-kontroly.md#check-native-pen-jvm-watermark-below-edge), [`CHECK-NATIVE-PEN-JVM-watermark-any-record`](novopen-kontroly.md#check-native-pen-jvm-watermark-any-record), [`CHECK-NATIVE-PEN-JVM-watermark-helper-needs-caller-valid-filter`](novopen-kontroly.md#check-native-pen-jvm-watermark-helper-needs-caller-valid-filter). Rozsah těchto případů nenahrazuje zkoušku ostatních větví.

**Pravidla:** [`CALC-NOVOPEN-WATERMARK`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-watermark).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-52bf8e2dddef589c"></a>
### `@event:watermark.shouldStop`

**ID:** `SYMBOL-52bf8e2dddef589c` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:582`.

```kotlin
serial, batch ->
```

Vyhodnotí hranici pro konkrétní sérii a validní batch.

**Vstupy:** serial:String,batch:List\<PenRecord> a zachycená mapa.

**Výsledek:** false bez watermarku, jinak any(time<=watermark−300000).

**Postup a invarianty:** Při prázdné batch false; neprovádí I/O, kopii mapy ani vlastní isValid filtr.

**Vedlejší účinky:** Pouze čte zachycenou mapu a batch; watermark ani seznam nemění.

**Chyby a zotavení:** Nemá vlastní filtr isValid ani samostatný catch.

**Volající a závislosti:** NovoPenStop.watermark vrací tuto closure; v běžné cestě ji volá run jako stopCondition(serial,validBatch).

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-watermark-unknown-serial`](novopen-kontroly.md#check-native-pen-jvm-watermark-unknown-serial), [`CHECK-NATIVE-PEN-JVM-watermark-empty-batch`](novopen-kontroly.md#check-native-pen-jvm-watermark-empty-batch), [`CHECK-NATIVE-PEN-JVM-watermark-above-edge`](novopen-kontroly.md#check-native-pen-jvm-watermark-above-edge), [`CHECK-NATIVE-PEN-JVM-watermark-on-edge`](novopen-kontroly.md#check-native-pen-jvm-watermark-on-edge), [`CHECK-NATIVE-PEN-JVM-watermark-below-edge`](novopen-kontroly.md#check-native-pen-jvm-watermark-below-edge), [`CHECK-NATIVE-PEN-JVM-watermark-any-record`](novopen-kontroly.md#check-native-pen-jvm-watermark-any-record), [`CHECK-NATIVE-PEN-JVM-watermark-helper-needs-caller-valid-filter`](novopen-kontroly.md#check-native-pen-jvm-watermark-helper-needs-caller-valid-filter). Připsány pouze konkrétní výše uvedené případy.

**Pravidla:** [`CALC-NOVOPEN-WATERMARK`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-watermark).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).


<a id="symbol-e7d3f1a7e26da728"></a>
### `@event:watermark.recordAtOrBeforeThreshold`

**ID:** `SYMBOL-e7d3f1a7e26da728` · **Druh:** `KtLambdaExpression` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/NovoPenSession.kt:588`.

```kotlin
{ ... }
```

Zastaví any při prvním záznamu na hranici nebo starším.

**Vstupy:** PenRecord.timeMs a uzavřený threshold.

**Výsledek:** timeMs<=threshold.

**Postup a invarianty:** Přesná rovnost vyhovuje; short circuit nezmění původní records.

**Vedlejší účinky:** Bez zápisů; první true ukončí jen hledání any.

**Chyby a zotavení:** Bez samostatné chybové obsluhy.

**Volající a závislosti:** Větev se známou sérií uvnitř watermark.shouldStop: batch.any.

**Čas a souběh:** Synchronní callback v jedné session; stabilní identita je pojmenovaná role připnutá k sourceSHA.

**Vykonané vazby:** [`CHECK-NATIVE-PEN-JVM-watermark-above-edge`](novopen-kontroly.md#check-native-pen-jvm-watermark-above-edge), [`CHECK-NATIVE-PEN-JVM-watermark-on-edge`](novopen-kontroly.md#check-native-pen-jvm-watermark-on-edge), [`CHECK-NATIVE-PEN-JVM-watermark-below-edge`](novopen-kontroly.md#check-native-pen-jvm-watermark-below-edge), [`CHECK-NATIVE-PEN-JVM-watermark-any-record`](novopen-kontroly.md#check-native-pen-jvm-watermark-any-record). Připsány pouze konkrétní výše uvedené případy.

**Pravidla:** [`CALC-NOVOPEN-WATERMARK`](../../medicina/pero-nativni-dekodovani.md#calc-novopen-watermark).

**Kontext:** [nativní relace a hranice importu](../../technika/novopen-nativni-relace.md).
