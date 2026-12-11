# Android most čtení pera NovoPen

[Technická příručka](README.md) · [Vlastní protokolová session](novopen-nativni-relace.md) · [NFC panel a import](nfc-sken-a-import.md) · [Reference pluginu](../reference/android/novopen-plugin.md) · [Pravidla výsledku a zrušení](../medicina/pero-nativni-dekodovani.md#calc-novopen-android-result)

**Časový kontext (5. listopadu 2026):** [Přijatá evidence vydání](../zmeny/vydani.md#run5-nenasazeno) dokládá backend 1.53.0 a majitelem hlášenou instalaci APK 1.42.0+56 z 1. listopadu; od 4. listopadu backend 1.54.0 a hlášenou instalaci APK 1.43.0+57. Případné zmínky o APK 1.41.0+55 a backendu 1.52.0 označují starší srovnávací stavy. Datum a rozsah původního zdrojového přezkumu zůstávají zachované. Doklad instalace nepotvrzuje všechny popsané větve, zařízení ani nasazení pozdějšího pracovního stromu run7.

`NovoPenPlugin.kt` zajišťuje přechod mezi Flutterem a NFC Androidu. Nativní čtení nespustí samo vytvoření pluginu: čeká na konkrétní volání `startNovoPenScan`. Výsledkem je odpověď kanálu, nikoli již uložená nebo synchronizovaná dávka. O následné operace se stará [Dart driver a importní panel](nfc-sken-a-import.md).

Přezkum k 24. říjnu 2026 popisuje všech 28 položek přesné inventury, včetně 15 pojmenovaných callbacků. Start čtení byl znovu přečten 31. října 2026 kvůli kontrole NFC v revizi `1d4fc0e26` (zdrojový přezkum run5, [run5: doložené nasazení](../zmeny/vydani.md#run5-nenasazeno)). Jde o zdrojové čtení z uvedeného data. Dřívějších 53 syntetických JVM případů patří vlastní session; Android plugin se jimi nevykonal a tento blok nepřidává nový runtime případ.

## Registrace a vlastnictví

`MainActivity.configureFlutterEngine` vytvoří plugin pro svou aktivitu, připojí kanál `com.glucobite/novopen` a předá příchozí metody do `handleMethodCall`. Callback uvolnění reader mode váže na obnovení pasivního NFC v hlavní aktivitě. `MainActivity.onDestroy` naopak volá `cleanup`.

| Stav pluginu | K čemu slouží |
|---|---|
| `channel` | Opačná událost do Flutteru při převzetí tagu. |
| `pendingResult` | Jedna zatím nevyřízená odpověď na start. |
| `sessionRunning` | Probíhá obsluha objeveného tagu. |
| `cancelRequested` | Kooperativní požadavek, který může přečíst session. |
| `readerModeOn` | Vlastní příznak aktivace reader mode; není nezávislé měření adaptéru. |
| `watermarks` | Mapa série pera na časovou hranici pro zkrácení čtení. |

Čtyři pole `pendingResult`, `sessionRunning`, `cancelRequested` a `watermarks` jsou `volatile`. Kontrola obsazenosti a následná změna příznaků zde ale nemají vlastní atomický zámek. Popis tohoto mechanismu není tvrzením, že byl při používání zaznamenán souběžný incident.

## Start a začátek přenosu

`startScan` nejprve odmítne obsazený plugin chybou `ALREADY_SCANNING`. Z příchozí mapy watermarků ponechá jen hodnoty typu `Number`, které převede na `Long`. Chybějící mapa znamená prázdný seznam hranic. Není zde další kontrola rozumného rozsahu epochového času; vlastní pravidlo použití je v [kartě watermarku](../medicina/pero-nativni-dekodovani.md#calc-novopen-watermark).

Bez NFC adaptéru vrátí `NFC_UNAVAILABLE` a při vypnutém NFC `NFC_DISABLED`; ani jedna větev nevytvoří čekající odpověď ani nespustí reader mode, mapa watermarků už ale je přepsaná. Do revize `1d4fc0e26`, tedy i ve starším APK 1.41.0+55, vracel chybějící adaptér `INIT_ERROR` a zapnutí NFC se nekontrolovalo. Při dostupném a zapnutém adaptéru uloží čekající odpověď, vynuluje cancel a zavolá reader mode s `NFC_A | NFC_V | SKIP_NDEF_CHECK`. Zápis `readerModeOn=true` proběhne po návratu této operace. Catch inicializace vymaže pending a odpoví chybou; nevolá automaticky `releaseReader`.

Kontrola `isEnabled` popisuje jen stav při startu; pozdější vypnutí NFC během čekání ani další okolní systémové podmínky neověřuje. Uživatel místo kódu vidí v současném kódu repozitáře českou radu z [`textChybyNfcPera`](../reference/mobile/pero-texty.md#symbol-e7bf6070694e28cf). Příznak `SKIP_NDEF_CHECK` omezuje systémovou kontrolu NDEF; odpovědnost za vlastní komunikaci zůstává aplikaci. Význam příznaku vychází z [Android API `NfcAdapter`](https://developer.android.com/reference/android/nfc/NfcAdapter#FLAG_READER_SKIP_NDEF_CHECK).

Po objevení tagu obsluha:

1. Skončí, pokud už běží relace nebo neexistuje pending.
2. Nastaví `sessionRunning=true` a naplánuje do UI `onNovoPenTransferStarted`.
3. Získá `IsoDep`, otevře spojení a nastaví timeout 1000 ms.
4. Spustí `NovoPenSession` s `NfcDataReader`, watermark funkcí a callbackem čtení cancel příznaku.
5. V `finally` zkusí `IsoDep.close`.
6. V dalším UI kroku nastaví `sessionRunning=false`, uvolní reader mode a teprve pak zavolá `deliver`.

Oznámení začátku se plánuje **před** ověřením `IsoDep` a před zjištěním modelu či série pera. Je to signál převzetí tagu do nativní obsluhy, nikoli potvrzení správného pera nebo úspěšného načtení. Chyba odeslání této události se pohltí.

Timeout 1000 ms patří jednotlivému `IsoDep.transceive`, nikoli celému čekání nebo čtení. Rozsah této vlastnosti stanovuje [Android API `IsoDep.setTimeout`](https://developer.android.com/reference/android/nfc/tech/IsoDep#setTimeout(int)). UI události a dokončení plugin plánuje přes `runOnUiThread`; souvislosti kanálu vysvětluje [dokumentace Flutteru](https://docs.flutter.dev/platform-integration/platform-channels#channels-and-platform-threading).

## Chybová odpověď

`deliver` převezme pending a vymaže jej ještě před sestavením výsledku. Pokud už neexistuje, pouze zaznamená chybějící odpověď a skončí. Neúspěšný nebo chybějící outcome vyhodnotí podle této tabulky:

| Situace | Kód odpovědi |
|---|---|
| `PenEndedException` s důvodem cancel | `SCAN_CANCELLED`. |
| Jiný `PenEndedException` | `PEN_ENDED`. |
| Jiná chyba nebo chybějící výsledek | `SCAN_ERROR`. |

Přednost má explicitní `failure`, jinak `outcome.error`. Je-li outcome dostupný, přiloží jeho strukturovanou diagnostiku. Bez outcome použije fallback `phase=select`, `end_reason=error` a třídu chyby. Fallbacková fáze je výchozí klasifikace této větve, nikoli zaznamenaná časová osa všech předchozích nativních kroků.

Při neúspěšné relaci plugin nepředává částečné dávky k importu. Diagnostické počty přesto mohou zachycovat dříve shromážděné mezivýsledky session. Jejich význam nelze zaměnit za počet uložených dávkových řádků.

## Úspěšný JSON kontrakt

Úspěch se přebírá z `outcome.isSuccess`; plugin už nevynucuje další podmínku `COMPLETE` nebo potvrzené uvolnění asociace. Přesné [meze technického úspěchu](../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end) jsou proto platné také zde.

| Pole | Obsah a význam |
|---|---|
| `model`, `serial` | Zjištěný text, při chybějící hodnotě prázdný řetězec. Série je skutečný identifikátor v datovém kontraktu; není totožná s krátkým logovým otiskem. |
| `start_time` | Hodnota `outcome.startTime` z MDS knihovního výsledku; neplést s novým epochovým časem jednotlivé dávky. |
| `doses` | Jen `record.isValid` položky. |
| `unknown_doses` | Jen položky bez platně známé velikosti; bez dosazených jednotek. |
| `read_log` | Souhrnná diagnostická mapa relace. |

Známá dávka obsahuje `timestamp_ms`, `units`, `pen_serial`, `raw_dose_time` a `raw_start_time`. Obě pole dávkového času kopírují `record.timeMs`; `raw_start_time` kopíruje samostatnou MDS hodnotu. Množství přebírá getter `record.units`, tedy nízkých 16 bitů dělených deseti.

Neúplný záznam obsahuje jen `timestamp_ms` a `pen_serial`. Chybějící množství není nula a plugin jej tak nevyplňuje. Pozdější uživatelská oprava má vlastní postup. Anomální exponent, který nezměnil `isValid`, sám nevyřadí záznam z `doses`; tuto hranici již dokumentuje [karta platnosti](../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity).

JSON je předán jako řetězec přes `success`. Odpověď není transakcí s místní databází ani potvrzením serveru. Vytvoření výsledku a závěrečné doručení nemají v `deliver` další vlastní vnější catch.

## Běžné zrušení a destrukce aktivity

| Operace a stav | Co kód provede | Co tím není potvrzené |
|---|---|---|
| Stop během relace | Nastaví cancel a potvrdí samostatné stop volání. | Původní start a uvolnění asociace se dokončí později podle session. |
| Stop při čekání | Uvolní reader, převezme pending, start dokončí `SCAN_CANCELLED`, potvrdí stop. | Nejde o mazání již importovaných záznamů. |
| `cleanup` při zániku aktivity | Nastaví cancel, přímo zkusí vypnout reader mode a zahodí pending bez odpovědi. | Není zaručené stejné kooperativní ukončení jako u běžného stopu. |

`releaseReader` po pokusu o vypnutí vymaže vlastní flag i při zachycené výjimce. Callback obnovení pasivního NFC volá také tehdy, když flag už byl false. Chyba obnovení je jen zalogovaná. `cleanup` tento callback nepoužívá, protože jde o jinou životní událost.

Dart panel má další časovače a generační ochranu. Jejich průběh popisuje [NFC sken a import](nfc-sken-a-import.md); zde se z nativního `stop.success` neodvozuje, že už skončily všechny jeho Future a zápisy.

## Diagnostika a identifikátory

`readLogMap` přenáší fázi, důvod, počty, dobu a jednotlivé markery ukončení. Nevkládá jednotky nebo konkrétní časy jednotlivých dávek ani plný serial. Stále jde o provozní metadata, jejichž význam má konkrétní rozsah.

V debug zprávě úspěchu se série zobrazuje přes `shortHash`: SHA-256 z UTF-8, prvních osm hex znaků. Prázdný vstup dává `none`, chyba `err`. Krátký otisk není zárukou jedinečnosti nebo anonymity; skutečná série se nadále předává v datovém výsledku driveru pro přiřazení pera.

## Ověření

Všech 28 položek bylo individuálně přečteno proti aktuálnímu source SHA, každá má [vlastní referenci](../reference/android/novopen-plugin.md). Neběžel Android handler, reader mode, `IsoDep`, platformní messenger, JSON doručení do Flutteru ani životní cyklus aktivity. [53 syntetických JVM případů](../reference/android/novopen-kontroly.md) podporuje vybrané vnitřní chování závislé session; nejsou to testy tohoto pluginu a nejsou zde znovu započítané.
