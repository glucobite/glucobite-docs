<a id="syai-z-health-connect--reference-nativního-čtenáře-a-mostu-repozitář-nenasazeno"></a>

# Syai z Health Connect — reference nativního čtenáře a mostu (od APK 1.46.0+60)

[Reference](../README.md) · [Technický průchod](../../technika/syai-prijem-a-fronta.md#health-connect) · [Android receiver](syai-broadcast-prijem.md) · [Karta Syai](../mobile/syai-obrazovka.md) · [Uživatelský návod](../../uzivatel/syai.md#health-connect)

**Platnost:** Všechny jednotky na této stránce jsou v repozitáři (commit `2aef011b2`, změna `f4a7898b1`) a v APK 1.46.0+60, které bylo podle `CHANGELOG-APK.md`, `EVIDENCE-BUILDU-APK.md` a README buildu postaveno z tohoto commitu 11. 11. 2026 ve 22:46 a podle `CHANGELOG-APK.md` 12. 11. 2026 dopoledne nainstalováno u majitele. Předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 je nemají. Popis vznikl ručním čtením zdroje; dokumentace nespustila překlad, PSI, analyzer, test, build ani telefon. Projektové ověření na telefonu majitele z 12. 11. 2026 shrnuje oddíl Důkazní hranice na konci stránky. **Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) se mění tři věci:** kdy čtenář čte (SYAI-HC-S2), časový limit volání (S3) a zjištění, zda Health Connect umí čtení na pozadí (S4). Zkušební APK 1.46.0+60, které vzniklo 13. 11. 2026 ve VM z revize `4eba05415`, je postavené ze zdroje, který tyto změny už obsahuje; druhé zkušební APK téhož čísla z revize `d4ab4f08e` je neobsahuje. „APK 1.46.0+60“ na této stránce znamená APK, které měl majitel nainstalované od 12. do 16. 11. 2026; od 16. 11. 2026 má APK 1.46.1+61 a od 17. 11. 2026 APK 1.46.2+62, která změny od `9b636bf08` obsahují. Karty níže u těchto jednotek uvádějí zvlášť chování APK 1.46.0+60 a kódu od `9b636bf08` (vydaná APK od 1.46.1+61). Řádky u karet jsou řádky repozitáře od `9b636bf08`; řádek v APK 1.46.0+60 je v závorce, když se liší.

Pro APK 1.46.0+60 popisuje stránka 27 jednotek: 16 v `SyaiHealthConnect.kt` (Kotlin) a 11 v `syai_health_connect.dart` (Dart). Kotlin jednotky mají jen sémantické záznamy, stejně jako dosavadní přijímač (FIND-D3-975). Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) přibyl nový soubor `SyaiHcRozvrh.kt` (objekt, pět konstant, `maCist` a `sLimitem`), funkce `SyaiHealthConnect.umiCteniNaPozadi`, pole `SyaiHcStav.pozadiUmi`, getter `SyaiHcStav.pozadiNeumi` a tři testy: `SyaiHcRozvrhTest.kt` (7 jednotek), `run10_syai_hc_s2_s4_2026_11_13_test.dart` (10) a `run10_apk_id_vypis_2026_11_13_test.dart` (2). Od 13. 11. 2026 má všech 30 jednotek vlastní identitu a kartu; v repozitáři a ve vydaných APK od 1.46.1+61 má stránka 57 karet, z toho 27 platí i pro APK 1.46.0+60. Nové Kotlin jednotky mají také jen sémantické záznamy. Přehled změn shrnuje oddíl Repozitář od 9b636bf08 na konci stránky. Konstanty `CEKAT_PO_MERENI_MS` a `MAX_PAUZA_CTENI_MS` v objektu `SyaiHealthConnect` od té doby nejsou; s jinými hodnotami jsou v `SyaiHcRozvrh`.

<a id="kanal-mainactivity"></a>
<a id="kanál-v-mainactivity-repozitář-nenasazeno"></a>

## Kanál v MainActivity (od APK 1.46.0+60)

V repozitáři a v APK 1.46.0+60 (nainstalovaném u majitele 12. 11. 2026) má handler kanálu `com.glucobite.mobile/health_connect` v `MainActivity.configureFlutterEngine` dvě nové větve. `syaiHcStav` zavolá `SyaiHealthConnect.stav` v novém vlákně a výsledek vrátí na hlavním vlákně; výjimka vrátí chybu `HC_ERROR`. `syaiHcPozadat` spustí dialog Health Connect jen pro `READ_BLOOD_GLUCOSE` a `READ_HEALTH_DATA_IN_BACKGROUND`; běžící dialog vrátí `HC_BUSY`, chybějící launcher `HC_NO_LAUNCHER`. Ostatní oprávnění Health Connect (`hcReadPermissions`) se v repozitáři nemění. Karty `MainActivity.configureFlutterEngine` a `@event:health.methodCall` v referenci MainActivity je popisují od 12. 11. 2026 (FIND-D3-975).

## `SyaiHealthConnect.kt`

<a id="symbol-83b86508a3b76f49"></a>

### `SyaiHealthConnect`

Identita `SYMBOL-83b86508a3b76f49` · řádek 62 (v APK 1.46.0+60 řádek 61).

```kotlin
object SyaiHealthConnect
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): nativní čtenář glykémie Syai z Health Connect, běží ve vlastním vlákně procesu aplikace. Drží konstanty tik 60 s, čekání 4 min po posledním měření, nejvýš 5 min mezi čteními, pauza 5 min po chybě, okno 24 h při prvním čtení v procesu a jinak 3 h, nejvýš 500 položek na jedno předání, 10 stránek na tik a 2000 zapamatovaných časů; dále jména dvou oprávnění a soubor stavu hc_stav.json. Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) objekt konstanty čekání po měření a nejvýš pauzy mezi čteními nemá; kdy číst, rozhoduje `SyaiHcRozvrh.maCist` (další měření je „na řadě“ až 7 min po čase posledního měření, při tichu nad 15 min nebo bez známého měření se čte jen každé 3 min, do 7 min po měření nejdřív 5 min po posledním čtení) a každé volání Health Connect má limit `SyaiHcRozvrh.sLimitem` 30 s. Konstanty 4 min a 5 min popsané výše platí pro APK 1.46.0+60.

**Vstupy:** Kontext aplikace (předá ho SyaiHealthConnectStart, stav volá MainActivity). Oprávnění READ_BLOOD_GLUCOSE (HealthPermission.getReadPermission(BloodGlucoseRecord::class)) a android.permission.health.READ_HEALTH_DATA_IN_BACKGROUND.

**Účinky:** Paměť procesu: posledniMereniMs, posledniCteniMs, posledniChybaMs (Volatile) a množina predano (LinkedHashSet, při přesahu 2000 odebere nejstarší vložený čas; podle komentáře ji používá jen vlákno syai-hc). Po startu procesu je vše nulové. Hodnoty glykémie se nelogují.

**Chyby a meze:** Všechny vstupní body chytají Throwable a nic nevyhazují. Chování Health Connect a aplikace Syai (zpoždění zápisu asi 2–5 min uvádí jen komentář) nebylo ověřeno ani spuštěno.

**Návaznosti:** Spouští ho SyaiHealthConnectStart; stav pro kartu Syai čte MainActivity metodou kanálu syaiHcStav; měření předává SyaiBroadcastReceiver.pripisZHealthConnect do stejné fronty jako broadcast.

<a id="symbol-484b32efdd7bac53"></a>

### `SyaiHealthConnect.spust`

Identita `SYMBOL-484b32efdd7bac53` · řádek 94 (v APK 1.46.0+60 řádek 95).

```kotlin
fun spust(context: Context)
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): jednou za proces založí jednovláknový plánovač s démonickým vláknem syai-hc a naplánuje tik s první prodlevou 20 s a dále s pevnou prodlevou 60 s mezi koncem jednoho a začátkem dalšího tiku (scheduleWithFixedDelay).

**Vstupy:** Context; plánovač dostane applicationContext.

**Účinky:** Metoda je @Synchronized; když už plánovač existuje, nic neudělá. Sama Health Connect nečte.

**Chyby a meze:** Výjimku při založení spolkne; čtenář pak v tomto procesu neběží a nikde se to neukáže. Dlouhý tik posune další start, protože prodleva se počítá od konce tiku.

**Návaznosti:** Volá ho SyaiHealthConnectStart.onCreate.

<a id="symbol-12204bb0284b0cd2"></a>

### `SyaiHealthConnect.maOpravneni`

Identita `SYMBOL-12204bb0284b0cd2` · řádek 108 (v APK 1.46.0+60 řádek 109).

```kotlin
fun maOpravneni(context: Context, opravneni: String): Boolean?
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): zjistí, zda je oprávnění Health Connect udělené. Na Androidu 14 a novějším (SDK ≥ 34) přes ContextCompat.checkSelfPermission, na starším přes HealthConnectClient.permissionController.getGrantedPermissions uvnitř runBlocking (meziprocesový dotaz). Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) běží tento dotaz uvnitř `SyaiHcRozvrh.sLimitem` (`runBlocking` s `withTimeout` 30 s).

**Vstupy:** Context a jméno oprávnění.

**Účinky:** Na Androidu do verze 13 blokuje volající vlákno po dobu dotazu.

**Chyby a meze:** Vrací true, false, nebo null při jakékoli výjimce (stav nelze zjistit). Tik hodnotu null zapíše stejně jako false, tedy chybi_opravneni (FIND-D3-973). Dotaz v runBlocking nemá časový limit: kdyby nevrátil, stojí volající vlákno (v tiku vlákno syai-hc, ve stav vlákno založené MainActivity, takže karta Syai stav nedostane) (FIND-D3-1016). Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) dotaz po 30 s skončí výjimkou `TimeoutCancellationException`; `maOpravneni` ji chytí a vrátí null, takže vlákno nezůstane stát (FIND-D3-1016 je vyřešený od vydaného APK 1.46.1+61, ve starším APK 1.46.0+60 ne).

**Návaznosti:** tik (oprávnění ke glukóze) a stav (obě oprávnění).

<a id="symbol-544a1cede3666cb4"></a>

### `SyaiHealthConnect.dostupne`

Identita `SYMBOL-544a1cede3666cb4` · řádek 125 (v APK 1.46.0+60 řádek 126).

```kotlin
fun dostupne(context: Context): Boolean
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): vrátí true jen tehdy, když HealthConnectClient.getSdkStatus vrátí SDK_AVAILABLE.

**Vstupy:** Context.

**Účinky:** Bez zápisu.

**Chyby a meze:** Jiný stav SDK i výjimka vrací false; nerozliší tedy „není k dispozici“ od „nelze zjistit“.

**Návaznosti:** tik a stav.

<a id="symbol-337367ec1f92c0a1"></a>

### `SyaiHealthConnect.umiCteniNaPozadi`

Identita `SYMBOL-337367ec1f92c0a1` · řádky 138–146 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
fun umiCteniNaPozadi(context: Context): Boolean?
```

Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Zjistí, zda Health Connect v telefonu umí čtení na pozadí (SYAI-HC-S4). HealthConnectClient.getOrCreate(context).features.getFeatureStatus(FEATURE_READ_HEALTH_DATA_IN_BACKGROUND) porovná s FEATURE_STATUS_AVAILABLE. Výsledek: Boolean?: true = funkce FEATURE_READ_HEALTH_DATA_IN_BACKGROUND je dostupná, false = není, null = nelze zjistit.

**Vstupy:** Context.

**Účinky:** Bez zápisu.

**Chyby a meze:** Jakákoli výjimka (Throwable) vrací null, nikdy false; nezjištěný stav se tak za „neumí“ nevydává. Dotaz nemá vlastní časový limit. Volá se ve vlákně, které pro stav založí MainActivity.

**Návaznosti:** Jen SyaiHealthConnect.stav (klíč pozadi_umi, a to jen při dostupném Health Connect); tik ho nevolá. V Dartu ho čte SyaiHcStav.pozadiUmi.

<a id="symbol-472b2cdeb325c58a"></a>

### `SyaiHealthConnect.stav`

Identita `SYMBOL-472b2cdeb325c58a` · řádek 149 (v APK 1.46.0+60 řádek 135).

```kotlin
fun stav(context: Context): Map<String, Any?>
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): sestaví mapu pro obrazovku Syai bez hodnot glykémie: dostupne; glukoza a pozadi (při nedostupném Health Connect obě false bez dotazu, jinak výsledek maOpravneni včetně null); posledni_cteni_ms a posledni_mereni_ms z hc_stav.json (chybí ⇒ 0) a chyba (null nebo text). Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) má mapa navíc klíč pozadi_umi: při dostupném Health Connect výsledek `umiCteniNaPozadi` (true, false, nebo null při chybě), jinak null.

**Vstupy:** Context; čte hc_stav.json přes nactiStav.

**Účinky:** Bez zápisu. MainActivity ho volá v samostatném vlákně a výsledek vrací na hlavním vlákně.

**Chyby a meze:** posledni_cteni_ms je čas posledního pokusu tiku, ne jen úspěšného čtení (FIND-D3-971).

**Návaznosti:** MainActivity, metoda kanálu syaiHcStav; v Dartu SyaiHealthConnect.stav.

<a id="symbol-1062477ed31624c0"></a>

### `SyaiHealthConnect.tik`

Identita `SYMBOL-1062477ed31624c0` · řádek 163 (v APK 1.46.0+60 řádek 148).

```kotlin
private fun tik(context: Context)
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): jeden krok plánovače v pevném pořadí. (1) Chybí soubor filesDir/syai/zapnuto ⇒ konec, stav se nezapíše. (2) Od poslední výjimky neuplynulo 5 min ⇒ konec. (3) Známé poslední měření je mladší než 4 min a poslední čtení mladší než 5 min ⇒ konec. (4) Health Connect nedostupný ⇒ stav s chybou hc_nedostupne. (5) Oprávnění ke čtení glukózy není true (false i neznámé null) ⇒ stav chybi_opravneni. (6) Jinak precti, poté posledniCteniMs := teď, posledniChybaMs := 0 a stav bez chyby. Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) je krok (3) jiný: tik skončí, když `SyaiHcRozvrh.maCist` vrátí false. Čte se vždy, když se v procesu ještě úspěšně nečetlo nebo když hodiny telefonu šly zpět; když žádné měření známé není nebo je poslední měření starší než 15 min, čte se jen každé 3 min; když je poslední měření mladší než 7 min, čte se nejdřív 5 min po posledním čtení; jinak (7–15 min) v každém tiku.

**Vstupy:** applicationContext, systémový čas, soubor zapnuto, paměť procesu.

**Účinky:** Zapisuje jen hc_stav.json (časy a druh chyby). Oprávnění ke čtení na pozadí předem nekontroluje.

**Chyby a meze:** Výjimka v kroku 6 nastaví posledniChybaMs a do stavu zapíše jen jednoduché jméno třídy výjimky (podle komentáře např. SecurityException, když chybí čtení na pozadí); další čtení nejdřív po 5 min. Větve 4 a 5 pauzu nenastavují a opakují se každý tik. Neúspěšný zápis do fronty (návrat −1) výjimkou není a tik ho zapíše jako bezchybné čtení (FIND-D3-972). Přeskočení v kroku 3 platí jen při splnění obou podmínek: jakmile je nejnovější přečtené měření staré aspoň 4 min, čte se v každém tiku, dokud nepřijde čerstvější záznam; dokud v procesu žádné měření přečteno nebylo (posledniMereniMs = 0), pravidlo přeskočení neplatí. Dostupnost funkce čtení na pozadí (FEATURE_READ_HEALTH_DATA_IN_BACKGROUND) kód nezjišťuje. Visí-li volání Health Connect v runBlocking (bez časového limitu), tik neskončí a scheduleWithFixedDelay další tik nenaplánuje (FIND-D3-1015, FIND-D3-1016). Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) platí pro krok 3 pravidla `maCist` výše, takže bez známého měření a v tichu se čte jen každé 3 min. Každé volání readRecords v `precti` má limit 30 s; vypršení je výjimka, kterou tik chytí jako ostatní (druh chyby do stavu, pauza 5 min). Vypršení dotazu v `maOpravneni` vrátí null, tedy chybi_opravneni. Zaseknutí na jednom volání tak podle kódu netrvá déle než limit. Tik ani v repozitáři čtení na pozadí předem nekontroluje; novou funkci `umiCteniNaPozadi` volá jen `stav`.

**Návaznosti:** Plánovač ze spust; volá dostupne, maOpravneni, precti a zapisStav.

<a id="symbol-541b975763c52600"></a>

### `SyaiHealthConnect.precti`

Identita `SYMBOL-541b975763c52600` · řádek 196 (v APK 1.46.0+60 řádek 186).

```kotlin
private fun precti(context: Context, ted: Long)
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): přečte BloodGlucoseRecord v okně od teď − 24 h (je-li posledniMereniMs = 0) nebo teď − 3 h do teď + 5 min, s dataOriginFilter com.syai.tag, po stránkách, nejvýš 10 stránek. U každého záznamu znovu ověří packageName com.syai.tag, vyřadí čas ≤ 0 a hladinu NaN nebo nekonečnou, převede hladinu na mg/dL a přeskočí časy už předané v tomto procesu. Položky {type: sgv, date: čas měření v ms, sgv: mg/dL} seřadí podle času a předá po nejvýš 500 přes SyaiBroadcastReceiver.pripisZHealthConnect.

**Vstupy:** Context a čas tiku; HealthConnectClient.getOrCreate.

**Účinky:** Časy dávky označí jako předané jen při návratu ≥ 0. Na konci nastaví posledniMereniMs na nejnovější čas ze všech přečtených platných záznamů, i již předaných a i když zápis vrátil −1.

**Chyby a meze:** Výjimka readRecords přeruší čtení dřív, než se posledniMereniMs posune. Po 10 stránkách se zbytek okna v tomto tiku nečte. Rozsah hodnoty ani budoucí čas zde nekontroluje (dělá to Dart fronta); šipku trendu (direction) nepředává. Každá stránka je jedno volání readRecords, v jednom tiku tedy 1 až 10 volání. Volání běží v runBlocking bez withTimeout nebo jiného časového limitu (FIND-D3-1016). Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) běží každé volání readRecords v `SyaiHcRozvrh.sLimitem` s limitem 30 s; vypršení je výjimka se stejným účinkem jako jiná výjimka readRecords.

**Návaznosti:** tik; pripisZHealthConnect; čtení HC přes runBlocking. Od `9b636bf08`: `SyaiHcRozvrh.sLimitem`.

<a id="symbol-71aa8d9072617c20"></a>

### `SyaiHealthConnect.nactiStav`

Identita `SYMBOL-71aa8d9072617c20` · řádek 260 (v APK 1.46.0+60 řádek 250).

```kotlin
private fun nactiStav(context: Context): JSONObject
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): přečte hc_stav.json ze složky syai; chybí-li nebo nejde přečíst, vrátí prázdný JSONObject.

**Vstupy:** Context.

**Účinky:** Jen čtení.

**Chyby a meze:** Chybu nehlásí; prázdný objekt vede ve stav k časům 0 a chybě null.

**Návaznosti:** stav.

<a id="symbol-cbebc34fdad96c02"></a>

### `SyaiHealthConnect.zapisStav`

Identita `SYMBOL-cbebc34fdad96c02` · řádek 270 (v APK 1.46.0+60 řádek 260).

```kotlin
private fun zapisStav(context: Context, slozka: File, cteniMs: Long, chyba: String?)
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): zapíše posledni_cteni_ms = předaný čas, posledni_mereni_ms z paměti a chybu (nebo JSON null) přes dočasný soubor a přejmenování.

**Vstupy:** Context, složka syai, čas, druh chyby.

**Účinky:** Když složka syai neexistuje, nezapíše nic.

**Chyby a meze:** Chyby ignoruje; návratovou hodnotu renameTo nekontroluje. Předaný čas je čas pokusu (také u hc_nedostupne, chybi_opravneni a výjimky).

**Návaznosti:** tik.

<a id="symbol-565c3c200ef4c6df"></a>

### `SyaiHealthConnectStart`

Identita `SYMBOL-565c3c200ef4c6df` · řádek 291 (v APK 1.46.0+60 řádek 281).

```kotlin
class SyaiHealthConnectStart : ContentProvider()
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): ContentProvider registrovaný v manifestu (exported=false, authorities ${applicationId}.syaihcstart). Android ho vytváří při startu procesu aplikace; podle komentáře i tehdy, když proces po restartu telefonu spustí jen monitorovací služba. Jediný účel je spustit čtenáře; data neposkytuje.

**Vstupy:** Systémový kontext procesu.

**Účinky:** Viz onCreate.

**Chyby a meze:** Spuštění aplikací ani telefonem nebylo ověřeno.

**Návaznosti:** AndroidManifest.xml; SyaiHealthConnect.spust.

<a id="symbol-46350fae519ab3a4"></a>

### `SyaiHealthConnectStart.onCreate`

Identita `SYMBOL-46350fae519ab3a4` · řádek 292 (v APK 1.46.0+60 řádek 282).

```kotlin
override fun onCreate(): Boolean
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): je-li kontext k dispozici, zavolá SyaiHealthConnect.spust; výjimku spolkne a vždy vrátí true.

**Vstupy:** context providera.

**Účinky:** Spustí plánovač (jednou za proces).

**Chyby a meze:** Start aplikace nesmí selhat; chyba se nikde neukáže.

**Návaznosti:** Android při startu procesu.

<a id="symbol-cfa48c19583a8c94"></a>

### `SyaiHealthConnectStart.query`

Identita `SYMBOL-cfa48c19583a8c94` · řádek 301 (v APK 1.46.0+60 řádek 291).

```kotlin
override fun query(uri: Uri, projection: Array<out String>?, selection: String?, selectionArgs: Array<out String>?, sortOrder: String?): Cursor? = null
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): prázdná implementace povinné metody ContentProvider; vždy vrací null.

**Vstupy:** Argumenty metody se nepoužijí.

**Účinky:** Žádné.

**Chyby a meze:** Provider je exported=false a data nemá.

**Návaznosti:** Jen kvůli dědění z ContentProvider.

<a id="symbol-00653316ae28502b"></a>

### `SyaiHealthConnectStart.getType`

Identita `SYMBOL-00653316ae28502b` · řádek 309 (v APK 1.46.0+60 řádek 299).

```kotlin
override fun getType(uri: Uri): String? = null
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): prázdná implementace povinné metody ContentProvider; vždy vrací null.

**Vstupy:** Argumenty metody se nepoužijí.

**Účinky:** Žádné.

**Chyby a meze:** Provider je exported=false a data nemá.

**Návaznosti:** Jen kvůli dědění z ContentProvider.

<a id="symbol-45bbd0305cd8d1d4"></a>

### `SyaiHealthConnectStart.insert`

Identita `SYMBOL-45bbd0305cd8d1d4` · řádek 310 (v APK 1.46.0+60 řádek 300).

```kotlin
override fun insert(uri: Uri, values: ContentValues?): Uri? = null
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): prázdná implementace povinné metody ContentProvider; vždy vrací null.

**Vstupy:** Argumenty metody se nepoužijí.

**Účinky:** Žádné.

**Chyby a meze:** Provider je exported=false a data nemá.

**Návaznosti:** Jen kvůli dědění z ContentProvider.

<a id="symbol-98732c4faa3d71db"></a>

### `SyaiHealthConnectStart.delete`

Identita `SYMBOL-98732c4faa3d71db` · řádek 311 (v APK 1.46.0+60 řádek 301).

```kotlin
override fun delete(uri: Uri, selection: String?, selectionArgs: Array<out String>?): Int = 0
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): prázdná implementace povinné metody ContentProvider; vždy vrací 0.

**Vstupy:** Argumenty metody se nepoužijí.

**Účinky:** Žádné.

**Chyby a meze:** Provider je exported=false a data nemá.

**Návaznosti:** Jen kvůli dědění z ContentProvider.

<a id="symbol-7f0d7909ad13b94f"></a>

### `SyaiHealthConnectStart.update`

Identita `SYMBOL-7f0d7909ad13b94f` · řádek 312 (v APK 1.46.0+60 řádek 302).

```kotlin
override fun update(uri: Uri, values: ContentValues?, selection: String?, selectionArgs: Array<out String>?): Int = 0
```

V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): prázdná implementace povinné metody ContentProvider; vždy vrací 0.

**Vstupy:** Argumenty metody se nepoužijí.

**Účinky:** Žádné.

**Chyby a meze:** Provider je exported=false a data nemá.

**Návaznosti:** Jen kvůli dědění z ContentProvider.

## `SyaiHcRozvrh.kt`

Nový soubor z `9b636bf08` (13. 11. 2026), ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026. Objekt bez stavu rozhoduje, kdy tik čtenáře čte Health Connect (SYAI-HC-S2), a obaluje blokující volání časovým limitem (S3). V APK 1.46.0+60 rozhoduje podmínka 4 min / 5 min přímo v `SyaiHealthConnect.tik` a volání limit nemají. Pět konstant má podle zadání dávky vlastní identitu; konstanty objektu `SyaiHealthConnect` jsou dál popsané souhrnně v jeho kartě.

<a id="symbol-a0000e7bf441943b"></a>

### `SyaiHcRozvrh`

Identita `SYMBOL-a0000e7bf441943b` · řádky 32–61 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
object SyaiHcRozvrh
```

Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Rozvrh čtení Health Connect: rozhoduje, kdy má tik čtenáře Syai číst, a dává časový limit každému volání Health Connect. Pět konstant v milisekundách (čekání po měření 7 min, pojistka 5 min, ticho 15 min, pauza v tichu 3 min, limit volání 30 s), rozhodnutí maCist a obal sLimitem. Výsledek: Kotlin object bez stavu.

**Vstupy:** Žádný stav; jen konstanty a dvě čisté funkce.

**Účinky:** Žádné vlastní; účinky má až volající (tik, maOpravneni, precti).

**Chyby a meze:** Podle komentáře jde o čisté funkce bez Androidu, aby je šlo testovat na JVM; chování Health Connect a aplikace Syai dokumentace neměřila. Výpočet dávky ani prahy alarmů se tu nemění. Bez sdíleného stavu; volání z vlákna syai-hc i z vlákna stavu MainActivity se neovlivňují.

**Návaznosti:** SyaiHealthConnect.tik (maCist), SyaiHealthConnect.maOpravneni a SyaiHealthConnect.precti (sLimitem); JVM test SyaiHcRozvrhTest.

<a id="symbol-ab5d2d8d418b4ab5"></a>

### `SyaiHcRozvrh.CEKAT_PO_MERENI_MS`

Identita `SYMBOL-ab5d2d8d418b4ab5` · řádek 34 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
const val CEKAT_PO_MERENI_MS = 7L * 60 * 1000
```

Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Za jak dlouho po čase posledního měření může být v Health Connect vidět další měření: 7 min (420 000 ms). Do té doby se čte jen jako pojistka. Konstanta kompilace 7L * 60 * 1000. Výsledek: Long (milisekundy).

**Vstupy:** Žádné.

**Účinky:** Žádné.

**Chyby a meze:** Hodnotu vysvětluje jen komentář souboru (Syai měří po 5 min a do Health Connect zapisuje se zpožděním 2–5 min); dokumentace ji neměřila. Konstanta kompilace.

**Návaznosti:** SyaiHcRozvrh.maCist.

<a id="symbol-0be4a91be3a480f3"></a>

### `SyaiHcRozvrh.MAX_PAUZA_CTENI_MS`

Identita `SYMBOL-0be4a91be3a480f3` · řádek 35 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
const val MAX_PAUZA_CTENI_MS = 5L * 60 * 1000
```

Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Pojistka: nejdelší pauza mezi čteními v okně „ještě není na řadě“: 5 min (300 000 ms). Konstanta kompilace 5L * 60 * 1000. Výsledek: Long (milisekundy).

**Vstupy:** Žádné.

**Účinky:** Žádné.

**Chyby a meze:** Hodnotu vysvětluje jen komentář souboru (Syai měří po 5 min a do Health Connect zapisuje se zpožděním 2–5 min); dokumentace ji neměřila. Konstanta kompilace.

**Návaznosti:** SyaiHcRozvrh.maCist.

<a id="symbol-36a561380598ac50"></a>

### `SyaiHcRozvrh.TICHO_PO_MS`

Identita `SYMBOL-36a561380598ac50` · řádek 36 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
const val TICHO_PO_MS = 15L * 60 * 1000
```

Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Kdy se Syai považuje za tiché: poslední měření starší než 15 min (900 000 ms). Konstanta kompilace 15L * 60 * 1000. Výsledek: Long (milisekundy).

**Vstupy:** Žádné.

**Účinky:** Žádné.

**Chyby a meze:** Hodnotu vysvětluje jen komentář souboru (Syai měří po 5 min a do Health Connect zapisuje se zpožděním 2–5 min); dokumentace ji neměřila. Konstanta kompilace.

**Návaznosti:** SyaiHcRozvrh.maCist.

<a id="symbol-272966b50c2837b4"></a>

### `SyaiHcRozvrh.PAUZA_V_TICHU_MS`

Identita `SYMBOL-272966b50c2837b4` · řádek 37 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
const val PAUZA_V_TICHU_MS = 3L * 60 * 1000
```

Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Odstup čtení v tichu nebo bez známého měření: 3 min (180 000 ms). Konstanta kompilace 3L * 60 * 1000. Výsledek: Long (milisekundy).

**Vstupy:** Žádné.

**Účinky:** Žádné.

**Chyby a meze:** Hodnotu vysvětluje jen komentář souboru (Syai měří po 5 min a do Health Connect zapisuje se zpožděním 2–5 min); dokumentace ji neměřila. Konstanta kompilace.

**Návaznosti:** SyaiHcRozvrh.maCist.

<a id="symbol-cf0493d778ec463f"></a>

### `SyaiHcRozvrh.LIMIT_VOLANI_MS`

Identita `SYMBOL-cf0493d778ec463f` · řádek 38 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
const val LIMIT_VOLANI_MS = 30L * 1000
```

Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Výchozí časový limit jednoho blokujícího volání Health Connect v sLimitem: 30 s (30 000 ms). Konstanta kompilace 30L * 1000. Výsledek: Long (milisekundy).

**Vstupy:** Žádné.

**Účinky:** Žádné.

**Chyby a meze:** Hodnotu vysvětluje komentář souboru (SYAI-HC-S3: volání Health Connect bez limitu by mohlo zablokovat vlákno syai-hc až do restartu procesu; vypršení je výjimka a tik dá pauzu po chybě 5 min); dokumentace ji neměřila. Konstanta kompilace.

**Návaznosti:** SyaiHcRozvrh.sLimitem (výchozí limitMs); JVM test viselo_volani_skonci_vyjimkou_2026_11_13 ji porovnává s 30 000.

<a id="symbol-53d4a046c14e079f"></a>

### `SyaiHcRozvrh.maCist`

Identita `SYMBOL-53d4a046c14e079f` · řádky 45–56 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
fun maCist(ted: Long, posledniMereniMs: Long, posledniCteniMs: Long): Boolean
```

Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Rozhodne, zda má tik právě teď číst Health Connect. posledniCteniMs ≤ 0 ⇒ true. Záporný čas od čtení (hodiny telefonu šly zpět) ⇒ true. Měření neznámé (≤ 0) nebo starší než 15 min ⇒ true až 3 min po posledním čtení. Měření mladší než 7 min ⇒ true až 5 min po posledním čtení. Jinak (7–15 min po měření) ⇒ true v každém tiku. Výsledek: Boolean: true = číst.

**Vstupy:** ted (současný čas v ms), posledniMereniMs (čas měření nejnovější nalezené hodnoty, 0 = žádná), posledniCteniMs (čas posledního čtení, 0 = ještě nikdy).

**Účinky:** Žádné; jen porovnání čísel.

**Chyby a meze:** Nečte hodiny sám, čas dostane od volajícího. Hranice: přesně 7 min po měření už se čte, přesně 15 min se ještě nebere jako ticho (podmínka je ostře větší). Mezi 7 a 15 min po měření se čte v každém tiku; zápis zpožděný o víc než 15 min se najde až při čtení v tichu (každé 3 min). Čistá funkce, bezpečná pro souběh.

**Návaznosti:** SyaiHealthConnect.tik (krok „je na řadě“); JVM test SyaiHcRozvrhTest (simulace dne a hraniční případy).

<a id="symbol-a1fbaccdb5eb0883"></a>

### `SyaiHcRozvrh.sLimitem`

Identita `SYMBOL-a1fbaccdb5eb0883` · řádky 59–60 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
fun <T> sLimitem(limitMs: Long = LIMIT_VOLANI_MS, blok: suspend () -> T): T
```

Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Provede blokující volání Health Connect s časovým limitem. runBlocking { withTimeout(limitMs) { blok() } }. Výsledek: Výsledek bloku typu T.

**Vstupy:** limitMs (výchozí LIMIT_VOLANI_MS = 30 s) a suspend blok.

**Účinky:** Blokuje volající vlákno nejvýš po dobu limitu.

**Chyby a meze:** Po vypršení vyhodí TimeoutCancellationException; výjimku chytá volající (maOpravneni vrátí null, tik zapíše druh chyby a dá pauzu 5 min). Vlastní výjimky bloku propustí dál. Synchronní obal nad korutinou; zrušení je kooperativní, takže blok, který zrušení ignoruje, může skončit až po limitu.

**Návaznosti:** SyaiHealthConnect.maOpravneni (Android 13 a starší) a každé volání readRecords v SyaiHealthConnect.precti; JVM test viselo_volani_skonci_vyjimkou_2026_11_13.

## `syai_health_connect.dart`

<a id="symbol-926a9a3f9c240e44"></a>

### `SyaiHcStav`

**ID: `SYMBOL-926a9a3f9c240e44`.** Řádky 17–82 (v APK 1.46.0+60 17–71).

```dart
class SyaiHcStav
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): neměnný stav čtení Syai z Health Connect pro obrazovku, bez hodnot glykémie.

**Vstupy:** dostupne (bool), glukoza a pozadi (bool?, null = nevíme), posledniCteni, posledniMereni (DateTime?), chyba (String?). Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) navíc pozadiUmi (bool?, null = nevíme) a odvozený getter pozadiNeumi.

**Výsledek:** Hodnotový objekt.

**Algoritmus:** Pole, dva odvozené gettery a tovární převod z mapy kanálu. Od `9b636bf08` v repozitáři jsou odvozené gettery tři (přibyl pozadiNeumi).

**Účinky:** Žádné.

**Chyby a limity:** Nehodnotí, zda data skutečně chodí.

**Návaznosti:** SyaiHealthConnect.stav, karta Syai.

**Životní cyklus:** Immutable.

<a id="symbol-667530640f0b3394"></a>

### `SyaiHcStav.new`

**ID: `SYMBOL-667530640f0b3394`.** Řádky 18–26 (v APK 1.46.0+60 18–25).

```dart
const SyaiHcStav({required this.dostupne, required this.glukoza, required this.pozadi, this.posledniCteni, this.posledniMereni, this.chyba})
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): vytvoří stav.

**Vstupy:** Tři povinné a tři volitelné argumenty. Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) čtyři volitelné: přibyl this.pozadiUmi (za pozadi).

**Výsledek:** const instance.

**Algoritmus:** Přímé přiřazení.

**Účinky:** Žádné.

**Chyby a limity:** Bez validace.

**Návaznosti:** zMapy a testy.

**Životní cyklus:** —

<a id="symbol-3239fd5bfff91101"></a>

### `SyaiHcStav.pozadiUmi`

**ID: `SYMBOL-3239fd5bfff91101`.** Řádky 41–41 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
final bool? pozadiUmi
```

**Účel:** Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Říká, zda Health Connect v telefonu umí čtení na pozadí (FEATURE_READ_HEALTH_DATA_IN_BACKGROUND).

**Vstupy:** Volitelný argument konstruktoru this.pozadiUmi; ze zMapy klíč pozadi_umi přes _bool.

**Výsledek:** bool?: true, false, nebo null = nevíme.

**Algoritmus:** Přímé uložení; zMapy dá null pro chybějící klíč i jiný typ než bool.

**Účinky:** Žádné.

**Chyby a limity:** null nikdy neznamená „neumí“; starší nativní strana bez klíče dá null.

**Návaznosti:** SyaiHcStav.pozadiNeumi; nativní zdroj SyaiHealthConnect.umiCteniNaPozadi přes SyaiHealthConnect.stav.

**Životní cyklus:** Neměnné pole.

<a id="symbol-5fdf75c8cf552eed"></a>

### `SyaiHcStav.pozadiNeumi`

**ID: `SYMBOL-5fdf75c8cf552eed`.** Řádky 44–44 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
bool get pozadiNeumi
```

**Účel:** Od `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) tuto jednotku nemá. Čtení na pozadí chybí, protože ho Health Connect v telefonu neumí.

**Vstupy:** dostupne, pozadi, pozadiUmi.

**Výsledek:** bool.

**Algoritmus:** dostupne && pozadi != true && pozadiUmi == false.

**Účinky:** Žádné.

**Chyby a limity:** Nezjištěný stav (pozadiUmi null) dá false. Udělené čtení na pozadí (pozadi true) dá false i při pozadiUmi false.

**Návaznosti:** SyaiHcStav.nabidnoutPovoleni (bez Povolit, když chybí jen čtení na pozadí a telefon ho neumí); karta Syai (SyaiZapnutiKarta) místo věty o chybějícím čtení na pozadí ukáže větu, že Health Connect čtení na pozadí neumí (klíč syai-hc-pozadi-neumi).

**Životní cyklus:** Getter.

<a id="symbol-9080aa3e8db7568d"></a>

### `SyaiHcStav.vsePovoleno`

**ID: `SYMBOL-9080aa3e8db7568d`.** Řádky 56–56 (v APK 1.46.0+60 46–46).

```dart
bool get vsePovoleno
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): říká, že je vše povoleno pro čtení i se zavřenou aplikací.

**Vstupy:** dostupne, glukoza, pozadi.

**Výsledek:** bool.

**Algoritmus:** dostupne && glukoza == true && pozadi == true.

**Účinky:** Žádné.

**Chyby a limity:** null se počítá jako ne.

**Návaznosti:** _sekceHc.

**Životní cyklus:** Getter.

<a id="symbol-afefa55d0e491da5"></a>

### `SyaiHcStav.nabidnoutPovoleni`

**ID: `SYMBOL-afefa55d0e491da5`.** Řádky 59–60 (v APK 1.46.0+60 49–50).

```dart
bool get nabidnoutPovoleni
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): říká, zda má smysl nabídnout tlačítko Povolit.

**Vstupy:** dostupne, glukoza, pozadi. Od `9b636bf08` i pozadiNeumi.

**Výsledek:** bool.

**Algoritmus:** dostupne && (glukoza != true || pozadi != true). Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62): dostupne && (glukoza != true || (pozadi != true && !pozadiNeumi)); při povolené glukóze a Health Connect, který čtení na pozadí neumí, tedy vrátí false.

**Účinky:** Žádné.

**Chyby a limity:** V repozitáři ho karta nepoužívá (rozhoduje vlastní větví). Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) ho karta používá: tlačítko Povolit ukáže jen při nabidnoutPovoleni.

**Návaznosti:** Jen testy (grep v mobile/lib bez jiného použití). Od `9b636bf08` v repozitáři i _sekceHc.

**Životní cyklus:** Getter.

<a id="symbol-19235fa0f65fb0f9"></a>

### `SyaiHcStav._cas`

**ID: `SYMBOL-19235fa0f65fb0f9`.** Řádky 62–65 (v APK 1.46.0+60 52–55).

```dart
static DateTime? _cas(Object? ms)
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): převede epoch ms z kanálu na místní čas.

**Vstupy:** Object? ms.

**Výsledek:** DateTime? .

**Algoritmus:** Jen int > 0 ⇒ UTC čas převedený na místní; jinak null.

**Účinky:** Žádné.

**Chyby a limity:** 0 znamená „zatím nikdy“ a vrací null, ne čas 0 (DK11).

**Návaznosti:** zMapy.

**Životní cyklus:** Statická.

<a id="symbol-078657afe1d2faa3"></a>

### `SyaiHcStav._bool`

**ID: `SYMBOL-078657afe1d2faa3`.** Řádky 67–67 (v APK 1.46.0+60 57–57).

```dart
static bool? _bool(Object? v)
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): převezme bool z kanálu.

**Vstupy:** Object? v.

**Výsledek:** bool?.

**Algoritmus:** v je bool ⇒ v, jinak null.

**Účinky:** Žádné.

**Chyby a limity:** Neznámý typ je null (nevíme), ne false.

**Návaznosti:** zMapy.

**Životní cyklus:** Statická.

<a id="symbol-9775e32662d67de0"></a>

### `SyaiHcStav.zMapy`

**ID: `SYMBOL-9775e32662d67de0`.** Řádky 70–81 (v APK 1.46.0+60 60–70).

```dart
factory SyaiHcStav.zMapy(Map<Object?, Object?> m)
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): sestaví stav z mapy metody syaiHcStav.

**Vstupy:** Map s klíči dostupne, glukoza, pozadi, posledni_cteni_ms, posledni_mereni_ms, chyba. Od `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) i pozadi_umi.

**Výsledek:** SyaiHcStav.

**Algoritmus:** dostupne jen při == true (chybějící ⇒ false); glukoza a pozadi přes _bool; časy přes _cas; chyba jen neprázdný String. Od `9b636bf08` pozadiUmi z pozadi_umi přes _bool (chybějící klíč ⇒ null).

**Účinky:** Žádné.

**Chyby a limity:** Chybějící dostupne se čte jako nedostupné.

**Návaznosti:** SyaiHealthConnect.stav.

**Životní cyklus:** Factory.

<a id="symbol-bcc0dd19ebec8e55"></a>

### `SyaiHealthConnect`

**ID: `SYMBOL-bcc0dd19ebec8e55`.** Řádky 85–117 (v APK 1.46.0+60 74–106).

```dart
class SyaiHealthConnect
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): most z obrazovky k nativnímu čtenáři Syai z Health Connect.

**Vstupy:** MethodChannel com.glucobite.mobile/health_connect (stejný kanál jako ostatní Health Connect), metody syaiHcStav a syaiHcPozadat.

**Výsledek:** Instance mostu.

**Algoritmus:** Dvě metody nad kanálem.

**Účinky:** Volání kanálu.

**Chyby a limity:** Jen hlavní izolát; v monitorovací službě se nevolá, čtení běží nativně.

**Návaznosti:** Karta Syai.

**Životní cyklus:** Bezstavový.

<a id="symbol-480ac0a92b4afd2b"></a>

### `SyaiHealthConnect.new`

**ID: `SYMBOL-480ac0a92b4afd2b`.** Řádky 86–87 (v APK 1.46.0+60 75–76).

```dart
SyaiHealthConnect({MethodChannel? kanal})
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): vytvoří most.

**Vstupy:** Volitelný MethodChannel (testy).

**Výsledek:** Instance.

**Algoritmus:** kanal ?? const MethodChannel(kanalHc).

**Účinky:** Žádné.

**Chyby a limity:** —

**Návaznosti:** Karta Syai a testy.

**Životní cyklus:** —

<a id="symbol-d2c1bb21c7224d2c"></a>

### `SyaiHealthConnect.stav`

**ID: `SYMBOL-d2c1bb21c7224d2c`.** Řádky 97–106 (v APK 1.46.0+60 86–95).

```dart
Future<SyaiHcStav?> stav() async
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): zeptá se nativní strany na stav.

**Vstupy:** Bez parametrů.

**Výsledek:** SyaiHcStav nebo null.

**Algoritmus:** invokeMethod syaiHcStav; null mapa ⇒ null; jinak zMapy.

**Účinky:** Volání kanálu.

**Chyby a limity:** Výjimka ⇒ debugPrint a null; chyba se nikdy nevydává za „nepovoleno“.

**Návaznosti:** _nactiHc.

**Životní cyklus:** Async.

<a id="symbol-b0f31d1214d5613c"></a>

### `SyaiHealthConnect.pozadat`

**ID: `SYMBOL-b0f31d1214d5613c`.** Řádky 110–116 (v APK 1.46.0+60 99–105).

```dart
Future<void> pozadat() async
```

**Účel:** V repozitáři (commit 2aef011b2; je v APK 1.46.0+60 postaveném z tohoto commitu 11. 11. 2026 ve 22:46 a nainstalovaném u majitele 12. 11. 2026; předchozí APK 1.44.0+58 ani přeskočené, nenainstalované APK 1.45.0+59 to nemají): otevře dialog Health Connect pro glukózu a čtení na pozadí.

**Vstupy:** Bez parametrů.

**Výsledek:** Future\<void>.

**Algoritmus:** invokeMethod syaiHcPozadat.

**Účinky:** Systémový dialog; nativní strana vrací seznam udělených, most ho zahodí.

**Chyby a limity:** Výjimka (např. HC_BUSY, HC_NO_LAUNCHER) ⇒ jen debugPrint.

**Návaznosti:** _povolHc.

**Životní cyklus:** Async.

## `SyaiHcRozvrhTest.kt`

JVM unit test z `9b636bf08` (`mobile/android/app/src/test/kotlin/com/glucobite/mobile/SyaiHcRozvrhTest.kt`). Podle hlavičky před opravou padal a po ní projde; spouští se přes Gradle (`:app:testDebugUnitTest`). Dokumentace ho jen přečetla, nespustila (NOT_EXECUTED). Pole `min` a `zaklad` jsou popsaná v kartě třídy.

<a id="symbol-4f21aeafcda42e9c"></a>

### `SyaiHcRozvrhTest`

Identita `SYMBOL-4f21aeafcda42e9c` · řádky 17–115 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
class SyaiHcRozvrhTest
```

Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. JVM test šetrnosti čtení Health Connect a časového limitu volání (SYAI-HC-S2/S3). Simuluje den po minutových ticích a porovnává SyaiHcRozvrh.maCist se starým pravidlem z APK 1.46.0+60; ověřuje hranice rozhodnutí a sLimitem. Výsledek: Čtyři testovací metody.

**Vstupy:** Pole min = 60 000 ms a zaklad = 1 000 000 min (nenulový počátek simulace).

**Účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Kotlin JVM unit test (JUnit); spouští se podle hlavičky souboru přes gradlew :app:testDebugUnitTest. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Testy běží nezávisle; viselo_volani_skonci_vyjimkou měří skutečný čas.

**Návaznosti:** JUnit runner.

<a id="symbol-cd7718bb3dc60fae"></a>

### `SyaiHcRozvrhTest.staraPravidla`

Identita `SYMBOL-cd7718bb3dc60fae` · řádky 23–24 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
private fun staraPravidla(ted: Long, pm: Long, pc: Long): Boolean
```

Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Pravidlo čtení před RUN10 pro srovnání: přeskočit, když je měření mladší než 4 min a čtení mladší než 5 min. `!(pm > 0 && ted - pm < 4 * min && ted - pc < 5 * min)`. Výsledek: Boolean: true = číst.

**Vstupy:** ted, pm (poslední měření), pc (poslední čtení) v ms.

**Účinky:** Žádné.

**Chyby a meze:** Napodobuje podmínku tiku z APK 1.46.0+60 jen pro simulaci; není to kód aplikace. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Čistá funkce.

**Návaznosti:** simulujDen (parametr maCist) v testech beznyDen… a ticho….

<a id="symbol-62d77bda3afb3720"></a>

### `SyaiHcRozvrhTest.simulujDen`

Identita `SYMBOL-62d77bda3afb3720` · řádky 31–63 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
private fun simulujDen(
        zpozdeniMin: Int,
        maCist: (Long, Long, Long) -> Boolean = SyaiHcRozvrh::maCist,
        beznyStart: Boolean = true,
        mericiOkna: (Int) -> Boolean,
    ): Pair<Int, Int>
```

Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Simuluje 24 h po minutových ticích: Syai měří po 5 min a do Health Connect zapisuje se zpožděním zpozdeniMin. Nejdřív sestaví seznam (čas měření, kdy je vidět v Health Connect). Pak pro každou minutu dne zavolá maCist; při čtení zvýší počet, posune čas čtení a převezme všechna už viditelná měření. Zpoždění počítá až od prvního nalezeného měření (při beznyStart = false od začátku). Výsledek: Pair(počet čtení za den, nejhorší zpoždění nalezení od zápisu do Health Connect v minutách).

**Vstupy:** zpozdeniMin, rozhodovací funkce maCist (výchozí SyaiHcRozvrh.maCist), beznyStart a mericiOkna (které minuty dne Syai měří).

**Účinky:** Jen lokální proměnné.

**Chyby a meze:** Simulace nemodeluje chyby, pauzu po chybě ani skutečné limity Health Connect. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Deterministická, bez hodin.

**Návaznosti:** Testy beznyDen_mene_cteni_a_nova_hodnota_do_minuty_2026_11_13 a ticho_v_noci_cte_jen_kazde_3_min_2026_11_13.

<a id="symbol-60336d39647abcf0"></a>

### `SyaiHcRozvrhTest.beznyDen_mene_cteni_a_nova_hodnota_do_minuty_2026_11_13`

Identita `SYMBOL-60336d39647abcf0` · řádky 66–76 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
fun beznyDen_mene_cteni_a_nova_hodnota_do_minuty_2026_11_13()
```

Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Běžný den: nové pravidlo čte méně často než staré a novou hodnotu najde do 1 min od zápisu. Pro zpoždění zápisu 2–5 min požaduje méně čtení než staraPravidla a nejhorší zpoždění nalezení nejvýš 1 min; při zpoždění 3 min nejvýš 600 čtení za den. Výsledek: Unit; výsledek jsou JUnit aserce.

**Vstupy:** Žádné parametry.

**Účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Dokazuje jen logiku SyaiHcRozvrh, ne chování Health Connect. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Viselo… měří skutečný čas; ostatní deterministické.

**Návaznosti:** JUnit (@Test).

<a id="symbol-f9bd9f534b276c88"></a>

### `SyaiHcRozvrhTest.ticho_v_noci_cte_jen_kazde_3_min_2026_11_13`

Identita `SYMBOL-f9bd9f534b276c88` · řádky 79–88 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
fun ticho_v_noci_cte_jen_kazde_3_min_2026_11_13()
```

Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Ticho celý den: čte se jen každé 3 min; po návratu měření se hodnota najde do 3 min. Bez měření požaduje nejvýš 24·60/3 + 1 čtení a u starého pravidla přesně 1 440 čtení (každou minutu). S měřením jen 6:00–12:00 a beznyStart = false požaduje nejhorší zpoždění nejvýš 3 min. Výsledek: Unit; výsledek jsou JUnit aserce.

**Vstupy:** Žádné parametry.

**Účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Dokazuje jen logiku SyaiHcRozvrh, ne chování Health Connect. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Viselo… měří skutečný čas; ostatní deterministické.

**Návaznosti:** JUnit (@Test).

<a id="symbol-20154a2036649bd5"></a>

### `SyaiHcRozvrhTest.hranice_rozhodnuti_2026_11_13`

Identita `SYMBOL-20154a2036649bd5` · řádky 91–100 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
fun hranice_rozhodnuti_2026_11_13()
```

Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Hraniční případy maCist. Ověří: první čtení vždy; 7 min po měření čte; 6 min po měření a 1 min po čtení nečte; 6 min po měření a 5 min po čtení čte (pojistka); ticho 20 min a 2 min po čtení nečte, 3 min po čtení čte; čtení „v budoucnosti“ (hodiny zpět) čte. Výsledek: Unit; výsledek jsou JUnit aserce.

**Vstupy:** Žádné parametry.

**Účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Dokazuje jen logiku SyaiHcRozvrh, ne chování Health Connect. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Viselo… měří skutečný čas; ostatní deterministické.

**Návaznosti:** JUnit (@Test).

<a id="symbol-e90e0fc847d0a9e5"></a>

### `SyaiHcRozvrhTest.viselo_volani_skonci_vyjimkou_2026_11_13`

Identita `SYMBOL-e90e0fc847d0a9e5` · řádky 103–114 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```kotlin
fun viselo_volani_skonci_vyjimkou_2026_11_13()
```

Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Visící volání skončí výjimkou a limit je 30 s. sLimitem(200 ms) s nekonečným delay musí skončit TimeoutCancellationException do 5 s skutečného času; sLimitem(1 000 ms) { 42 } vrátí 42; LIMIT_VOLANI_MS = 30 000. Výsledek: Unit; výsledek jsou JUnit aserce.

**Vstupy:** Žádné parametry.

**Účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Dokazuje jen logiku SyaiHcRozvrh, ne chování Health Connect. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Viselo… měří skutečný čas; ostatní deterministické.

**Návaznosti:** JUnit (@Test).

## `run10_syai_hc_s2_s4_2026_11_13_test.dart`

Flutter test z `9b636bf08` (`mobile/test/core/services/syai/`). Hlídá, že čtenář používá `SyaiHcRozvrh` (S2/S3), že nativní strana zjišťuje čtení na pozadí a že karta Syai místo Povolit ukáže větu „neumí“ (S4). Lokální funkce `postav`, `setUp` a `tearDown` skupiny popisuje karta skupiny. Dokumentace test jen přečetla, nespustila (NOT_EXECUTED).

<a id="symbol-1da4cb23769ff893"></a>

### `_ctenar`

**ID: `SYMBOL-1da4cb23769ff893`.** Řádky 22–23 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
const String _ctenar =
    'android/app/src/main/kotlin/com/glucobite/mobile/SyaiHealthConnect.kt'
```

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Relativní cesta ke zdroji nativního čtenáře SyaiHealthConnect.kt.

**Vstupy:** Žádné.

**Výsledek:** String.

**Algoritmus:** Konstanta.

**Účinky:** Žádné.

**Chyby a limity:** Cesta platí jen při běhu testu z adresáře mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** main.@test:1 a main.@test:2.

**Životní cyklus:** Konstanta kompilace.

<a id="symbol-36630bfb0a74b123"></a>

### `_rozvrh`

**ID: `SYMBOL-36630bfb0a74b123`.** Řádky 24–25 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
const String _rozvrh =
    'android/app/src/main/kotlin/com/glucobite/mobile/SyaiHcRozvrh.kt'
```

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Relativní cesta ke zdroji SyaiHcRozvrh.kt.

**Vstupy:** Žádné.

**Výsledek:** String.

**Algoritmus:** Konstanta.

**Účinky:** Žádné.

**Chyby a limity:** Cesta platí jen při běhu testu z adresáře mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** main.@test:1.

**Životní cyklus:** Konstanta kompilace.

<a id="symbol-62089a7f3aa8b6a8"></a>

### `main`

**ID: `SYMBOL-62089a7f3aa8b6a8`.** Řádky 27–160 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
void main()
```

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Registruje čtyři textové a modelové testy a skupinu dvou widgetových testů karty Syai.

**Vstupy:** Žádné.

**Výsledek:** Registrace testů.

**Algoritmus:** TestWidgetsFlutterBinding.ensureInitialized(); čtyři test(...) a group(karta Syai).

**Účinky:** Žádné při registraci.

**Chyby a limity:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** flutter_test runner.

**Životní cyklus:** Registrace synchronní.

<a id="symbol-c06cc300efeb87fb"></a>

### `main.@test:1`

**ID: `SYMBOL-c06cc300efeb87fb`.** Řádky 30–44 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
()
```

**Název testu:** `run10_s2_s3_ctenar_pouziva_rozvrh_a_limit_2026_11_13`

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Hlídá, že čtenář opravdu používá rozvrh a časový limit (S2/S3).

**Vstupy:** Žádné parametry; texty souborů nebo konstantní mapy.

**Výsledek:** Výsledek expect.

**Algoritmus:** Načte text SyaiHealthConnect.kt a SyaiHcRozvrh.kt. Čtenář musí obsahovat volání SyaiHcRozvrh.maCist(ted, posledniMereniMs, posledniCteniMs) a val odpoved = SyaiHcRozvrh.sLimitem {, nesmí obsahovat runBlocking. Rozvrh musí obsahovat runBlocking { withTimeout(limitMs) { blok() } } a konstanty LIMIT_VOLANI_MS 30 s, CEKAT_PO_MERENI_MS 7 min a PAUZA_V_TICHU_MS 3 min.

**Účinky:** Jen čtení souborů zdroje (testy 1–3) nebo práce v paměti (test 4).

**Chyby a limity:** Textové testy hlídají přítomnost řetězců, ne chování na telefonu. Dart (flutter_test); čte soubory relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** Registrace main.@test:1 v main.

**Životní cyklus:** Synchronní.

<a id="symbol-af8235fb9c925613"></a>

### `main.@test:2`

**ID: `SYMBOL-af8235fb9c925613`.** Řádky 46–53 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
()
```

**Název testu:** `run10_s4_kotlin_overuje_funkci_hc_2026_11_13`

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Hlídá, že nativní strana zjišťuje funkci čtení na pozadí (S4).

**Vstupy:** Žádné parametry; texty souborů nebo konstantní mapy.

**Výsledek:** Výsledek expect.

**Algoritmus:** Text SyaiHealthConnect.kt musí obsahovat HealthConnectFeatures.FEATURE_READ_HEALTH_DATA_IN_BACKGROUND a klíč mapy "pozadi_umi" to.

**Účinky:** Jen čtení souborů zdroje (testy 1–3) nebo práce v paměti (test 4).

**Chyby a limity:** Textové testy hlídají přítomnost řetězců, ne chování na telefonu. Dart (flutter_test); čte soubory relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** Registrace main.@test:2 v main.

**Životní cyklus:** Synchronní.

<a id="symbol-e56b97d94921a9ac"></a>

### `main.@test:3`

**ID: `SYMBOL-e56b97d94921a9ac`.** Řádky 55–63 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
()
```

**Název testu:** `run10_s4_text_ve_trech_jazycich_2026_11_13`

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Hlídá větu „Health Connect neumí čtení na pozadí“ v cs, en a sk.

**Vstupy:** Žádné parametry; texty souborů nebo konstantní mapy.

**Výsledek:** Výsledek expect.

**Algoritmus:** Pro každý jazyk načte `lib/l10n/app_<jazyk>.arb` jako JSON; klíč sensorSyaiHcPozadiNeumi musí být String a obsahovat Health Connect.

**Účinky:** Jen čtení souborů zdroje (testy 1–3) nebo práce v paměti (test 4).

**Chyby a limity:** Textové testy hlídají přítomnost řetězců, ne chování na telefonu. Dart (flutter_test); čte soubory relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** Registrace main.@test:3 v main.

**Životní cyklus:** Synchronní.

<a id="symbol-6f5186e011287def"></a>

### `main.@test:4`

**ID: `SYMBOL-6f5186e011287def`.** Řádky 65–90 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
()
```

**Název testu:** `run10_s4_stav_z_mapy_2026_11_13`

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Hlídá převod pozadi_umi z mapy kanálu a odvozené gettery.

**Vstupy:** Žádné parametry; texty souborů nebo konstantní mapy.

**Výsledek:** Výsledek expect.

**Algoritmus:** Mapa s pozadi_umi false a glukózou povolenou ⇒ pozadiNeumi true, nabidnoutPovoleni false. Bez klíče pozadi_umi ⇒ pozadiUmi null, pozadiNeumi false, nabidnoutPovoleni true. Bez glukózy a s pozadi_umi false ⇒ nabidnoutPovoleni true.

**Účinky:** Jen čtení souborů zdroje (testy 1–3) nebo práce v paměti (test 4).

**Chyby a limity:** Textové testy hlídají přítomnost řetězců, ne chování na telefonu. Dart (flutter_test); čte soubory relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** Registrace main.@test:4 v main.

**Životní cyklus:** Synchronní.

<a id="symbol-63233b5eac9dc48f"></a>

### `main.@group:1`

**ID: `SYMBOL-63233b5eac9dc48f`.** Řádky 92–159 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
()
```

**Název testu:** `karta Syai`

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Skupina „karta Syai“: dva widgetové testy karty SyaiZapnutiKarta se stavem Health Connect z napodobeného kanálu.

**Vstupy:** Lokální proměnná base (dočasný adresář) a funkce postav(tester, stav).

**Výsledek:** Registrace setUp, tearDown a dvou testWidgets.

**Algoritmus:** setUp nastaví prázdné SharedPreferences a vytvoří dočasný adresář; tearDown ho smaže. postav zaregistruje napodobený MethodChannel test/syai_hc_run10 (metoda syaiHcStav vrátí předanou mapu), nastaví plochu 1080×6000 a postaví SyaiZapnutiKarta v české lokalizaci s pevnými hodinami 13. 11. 2026 9:00, jeAndroid true a SyaiHealthConnect s tímto kanálem.

**Účinky:** Dočasný adresář v systémovém temp a napodobený kanál jen po dobu testu.

**Chyby a limity:** Dart (flutter_test); čte soubory relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** Registrace main.@group:1 v main.

**Životní cyklus:** Asynchronní setUp/tearDown.

<a id="symbol-6fc6473a33aa3da0"></a>

### `main.@group:1.@testWidgets:1`

**ID: `SYMBOL-6fc6473a33aa3da0`.** Řádky 136–147 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
(tester)
```

**Název testu:** `run10_s4_hc_neumi_pozadi_veta_bez_povolit_2026_11_13`

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Telefon bez čtení na pozadí: věta „neumí“ místo tlačítka Povolit.

**Vstupy:** WidgetTester a mapa stavu.

**Výsledek:** Výsledek expect.

**Algoritmus:** Stav dostupne, glukoza true, pozadi false, pozadi_umi false ⇒ právě jeden prvek syai-hc-pozadi-neumi, žádný syai-hc-chybi-pozadi ani syai-hc-povolit.

**Účinky:** Widgetový strom testu, napodobený kanál.

**Chyby a limity:** Neověřuje skutečný Health Connect ani telefon. Dart (flutter_test); čte soubory relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** Registrace v main.@group:1; používá postav.

**Životní cyklus:** Asynchronní; dvě pump po pumpWidget.

<a id="symbol-f90447e46e0fed76"></a>

### `main.@group:1.@testWidgets:2`

**ID: `SYMBOL-f90447e46e0fed76`.** Řádky 149–158 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
(tester)
```

**Název testu:** `run10_s4_hc_umi_pozadi_dal_povolit_2026_11_13`

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Jednotky, které test hlídá, mají vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) je nemá. Telefon s čtením na pozadí: dál věta o chybějícím oprávnění a tlačítko Povolit.

**Vstupy:** WidgetTester a mapa stavu.

**Výsledek:** Výsledek expect.

**Algoritmus:** Stav dostupne, glukoza true, pozadi false, pozadi_umi true ⇒ právě jeden syai-hc-chybi-pozadi a jeden syai-hc-povolit.

**Účinky:** Widgetový strom testu, napodobený kanál.

**Chyby a limity:** Neověřuje skutečný Health Connect ani telefon. Dart (flutter_test); čte soubory relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** Registrace v main.@group:1; používá postav.

**Životní cyklus:** Asynchronní; dvě pump po pumpWidget.

## `run10_apk_id_vypis_2026_11_13_test.dart`

Flutter test z `9b636bf08` (`mobile/test/core/`, APK-ID-VYPIS). Netýká se Health Connect: hlídá výpis ID aplikace v Gradle skriptu `mobile/android/gradle/gb-application-id.gradle`, který patří ke stejné změně RUN10. Dokumentace test jen přečetla, nespustila (NOT_EXECUTED).

<a id="symbol-1eb1ed31e777f878"></a>

### `main`

**ID: `SYMBOL-1eb1ed31e777f878`.** Řádky 12–22 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
void main()
```

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Výpis přes `logger.quiet` je v repozitáři od `9b636bf08`, se kterým byla sestavena vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) bylo sestaveno ještě se skriptem, který psal přes `logger.lifecycle`. Registruje jediný textový test skriptu ID aplikace.

**Vstupy:** Žádné.

**Výsledek:** Registrace testu.

**Algoritmus:** Jeden test(...).

**Účinky:** Žádné při registraci.

**Chyby a limity:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** flutter_test runner.

**Životní cyklus:** Synchronní.

<a id="symbol-4f202da9803b4a91"></a>

### `main.@test:1`

**ID: `SYMBOL-4f202da9803b4a91`.** Řádky 13–21 (od `9b636bf08` a APK 1.46.1+61; v APK 1.46.0+60 není).

```dart
()
```

**Název testu:** `run10_id_aplikace_vypis_pres_quiet_2026_11_13`

**Účel:** Testový kód repozitáře od `9b636bf08` (13. 11. 2026); testy nejsou součástí APK. Výpis přes `logger.quiet` je v repozitáři od `9b636bf08`, se kterým byla sestavena vydaná APK od 1.46.1+61 včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.46.0+60 (zdroj `2aef011b2`) bylo sestaveno ještě se skriptem, který psal přes `logger.lifecycle`. Hlídá, že skript gb-application-id.gradle vypisuje řádek „GlucoBite: ID aplikace“ přes logger.quiet (APK-ID-VYPIS).

**Vstupy:** Text android/gradle/gb-application-id.gradle.

**Výsledek:** Výsledek expect.

**Algoritmus:** Soubor nesmí obsahovat logger.lifecycle( a regulární výraz logger.quiet( + bílé znaky + "GlucoBite: ID aplikace musí najít přesně dvě shody.

**Účinky:** Jen čtení souboru.

**Chyby a limity:** Že se řádek opravdu ukáže, ověřuje podle hlavičky až build zkušebního APK bez -v. Dart (flutter_test); čte soubory relativně k adresáři mobile/. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Návaznosti:** Registrace main.@test:1 v main.

**Životní cyklus:** Synchronní.

## Repozitář od 9b636bf08: rozvrh čtení a čtení na pozadí

**Platnost:** od commitu `9b636bf08` (13. 11. 2026), tedy ve vydaných APK od 1.46.1+61 (u majitele od 16. 11. 2026, 1.46.2+62 nainstalované 17. 11. 2026). Ve starším APK 1.46.0+60 nic z tohoto oddílu není. Od 13. 11. 2026 mají jednotky vlastní identitu a kartu: oddíl [`SyaiHcRozvrh.kt`](#symbol-a0000e7bf441943b), karty [`SyaiHealthConnect.umiCteniNaPozadi`](#symbol-337367ec1f92c0a1), [`SyaiHcStav.pozadiUmi`](#symbol-3239fd5bfff91101) a [`SyaiHcStav.pozadiNeumi`](#symbol-5fdf75c8cf552eed); testy mají vlastní oddíly nad tímto shrnutím. Popis vznikl ručním čtením zdroje; nic se nespouštělo.

- **`SyaiHcRozvrh.kt`, `object SyaiHcRozvrh` (ř. 32).** Konstanty `CEKAT_PO_MERENI_MS` = 7 min, `MAX_PAUZA_CTENI_MS` = 5 min, `TICHO_PO_MS` = 15 min, `PAUZA_V_TICHU_MS` = 3 min a `LIMIT_VOLANI_MS` = 30 s (ř. 34–38). Podle komentáře jde o čisté funkce bez Androidu, které testuje JVM test `SyaiHcRozvrhTest`.
- **`maCist(ted, posledniMereniMs, posledniCteniMs)` (ř. 45–56).** Vrátí true, když se ještě nečetlo (posledniCteniMs ≤ 0) nebo když je čas od čtení záporný (hodiny telefonu šly zpět). Když měření známé není (≤ 0) nebo je starší než 15 min, vrátí true až 3 min po posledním čtení. Když je měření mladší než 7 min, vrátí true až 5 min po posledním čtení. Jinak vrátí true. Tik ho volá místo podmínky 4 min / 5 min z APK 1.46.0+60.
- **`sLimitem(limitMs = 30 s, blok)` (ř. 59–60).** `runBlocking { withTimeout(limitMs) { blok() } }`; vypršení vyhodí `TimeoutCancellationException`. Používá ho `maOpravneni` (Android 13 a starší) a každé volání `readRecords` v `precti`.
- **`SyaiHealthConnect.umiCteniNaPozadi(context)` (`SyaiHealthConnect.kt` ř. 138).** Zeptá se `HealthConnectClient.features.getFeatureStatus(FEATURE_READ_HEALTH_DATA_IN_BACKGROUND)`; vrátí true při `FEATURE_STATUS_AVAILABLE`, jinak false, a null při jakékoli výjimce. Volá ho jen `stav` (klíč pozadi_umi), tik ne.
- **`SyaiHcStav.pozadiUmi` (`syai_health_connect.dart` ř. 41)** nese pozadi_umi (bool?, null = nevíme). **`SyaiHcStav.pozadiNeumi` (ř. 44)** je dostupne && pozadi != true && pozadiUmi == false; nezjištěný stav se tedy za „neumí“ nepočítá.

Komentář k S2 uvádí, že dřív vznikalo v tichu asi 1 440 čtení denně a že po návratu měření přijde první hodnota nejvýš o 2 min později než dřív; dokumentace to neměřila. Výpočet dávky, IOB ani prahy alarmů se podle zprávy commitu nemění a dokumentace je nehodnotí.

## Důkazní hranice

Popis platí pro bajty souborů v commitu `2aef011b2`, ze kterého je postaveno APK 1.46.0+60; na pozdějším HEAD `c23642ff8` jsou tyto soubory beze změny a pracovní strom se s nimi shoduje. Dokumentace chování Health Connect, aplikace Syai, oprávnění Androidu a monitorovací služby nespouštěla ani neměřila. Projekt 12. 11. 2026 zapsal ověření na telefonu majitele (`CHANGELOG-APK.md` `[1.46.0+60]`, podle screenshotů majitele a časů na serveru, bez hodnot glykémie): po instalaci bylo Syai v GlucoBite vypnuté a čtení z Health Connect povolené, takže se nic nepřebíralo; po zapnutí Syai se dohnalo 50 minut zpět. Se zamčeným telefonem asi od 11:45 do 12:06 přicházely na server hodnoty zdroje `syai_app` po 5 minutách bez mezer, asi 1 minutu po měření. Kontrola po 24 hodinách (S-2) je naplánovaná na 13. 11. Zápis nedokládá jednotlivé větve popsané výše. Posouzení latence alarmu a viditelnosti chyb (FIND-D3-971 až FIND-D3-973) patří povinnému nezávislému posudku. Počet čtení, limity Health Connect, čtení bez časového limitu a chybějící kontrolu funkce čtení na pozadí popisuje [technický průchod](../../technika/syai-prijem-a-fronta.md#pocet-cteni-a-limity) (FIND-D3-1015, FIND-D3-1016; ověřeno na `c23642ff8` i na pozdějším HEAD `069fd592f`, soubor shodný s `2aef011b2`). Soubory `SyaiHealthConnect.kt` a `syai_health_connect.dart` změnil commit `9b636bf08` (13. 11. 2026) a přidal `SyaiHcRozvrh.kt`; věta „na pozdějším HEAD beze změny“ proto platí jen do `9b636bf08`. Popis repozitáře od `9b636bf08` vznikl ručním čtením blobů na HEAD `087d726fa` (soubory shodné s `9b636bf08`). APK z tohoto zdroje bylo u majitele nainstalované až od 16. 11. 2026 (vydané APK 1.46.1+61, nyní 1.46.2+62); kontrola S-2 po 24 h se proto týká chování APK 1.46.0+60. Nový JVM test `SyaiHcRozvrhTest` a Flutter test `run10_syai_hc_s2_s4_2026_11_13_test.dart` dokumentace jen přečetla, nespustila. Oba mají karty na této stránce, stejně jako `run10_apk_id_vypis_2026_11_13_test.dart`.
