# Dekódování záznamů a konec čtení paměti pera

[Medicínské a výpočetní karty](README.md) · [Nativní relace](../technika/novopen-nativni-relace.md) · [Reference implementace](../reference/android/novopen-session.md) · [Následný import a deduplikace](import-pameti-pera.md)

Tato stránka popisuje technická pravidla `NovoPenSession.kt` a související výsledkové i životní větve `NovoPenPlugin.kt`. Jednotlivé karty přesně rozlišují vlastní session od Android mostu. Vysvětluje, které číslo lze vrátit jako známou velikost záznamu, jak vzniká jeho čas a kdy čtení končí. Neurčuje vhodnou léčebnou dávku. Nativní výsledek se následně zpracovává podle konfigurace konkrétního pera a pravidel místního importu.

Platnost: zdrojový přezkum k 24. říjnu 2026, původní session a knihovní konstanta `nvplib-core` 0.2.0 připnuté otisky. Nová dokumentační sada má 53 úspěšných syntetických JVM případů. Rozsah jednotlivých karet se liší: vybrané výpočty a parsery byly vykonány, úplný úspěšný přenos a fyzické pero nikoli. Klinická výkonnost ani vhodnost interpretací tím doložené nejsou.

## Společné vstupy a původ

`PenRecord` uchovává `timeMs` v milisekundách od epochy, `rawUnits` jako podepsaný 32bitový nosič bitového pole a `flags`. Protokolová batch navíc obsahuje relativní čas zprávy, počet položek a stavové příznaky. Časy uvnitř záznamů se přepočítávají podle aktuálních hodin telefonu pro každou batch.

Podkladem následujících konkrétních masek, pořadí a větví je aktuální implementace a připnuté knihovní rozhraní, nikoli klinická studie celého GlucoBite. Pětiminutový překryv, limit 400 batch a způsob technického označení úspěchu jsou rozhodnutí této implementace. Dokumentace k nim nepřidává obecné klinické schválení ani záruku pro libovolné pero, chybný čas nebo poškozený vstup.

<a id="calc-novopen-record-validity"></a>
## CALC-NOVOPEN-RECORD-VALIDITY — známá a neznámá velikost

**Účel a implementace:** `PenRecord.isValid`, `PenRecord.exponentOk`, filtrace validní části batch v `run` a rozdělení výsledku v pluginu. Platnost zde znamená použitelnost deklarovaného množství podle konkrétních příznaků.

```text
valid = flags == 0x08000000 AND (rawUnits AND 0xFFFF) != 0xFFFF
exponentOk = unsignedShiftRight(rawUnits, 16) == 0xFF00
```

Přesná rovnost příznaků je důležitá: další přidaný bit může výsledek změnit na neplatný. Nulové nízké množství při správných příznacích je naproti tomu platné podle tohoto getteru. Není to potvrzení skutečného podání.

`exponentOk` je oddělená diagnostika. Záznam se správným hlavním příznakem, použitelnými nízkými bity a odlišným exponentem zůstává `isValid == true`. Anomálie se počítá; tato vlastnost ji sama nevylučuje z pole známých dávek.

**Nezávislé příklady a kontrola:** správný příznak s nízkou hodnotou 15 je validní; stejný záznam s příznakem `0x08000001` není. Nízká hodnota `0xFFFF` je neznámá velikost, nikoli 0 U. Všechny tyto větve a odlišný exponent byly vykonány s původními gettery, s přesným booleovským očekáváním.

**Meze:** žádná kontrola typu inzulinu, konfigurace pera, duplicity, účtu nebo fyzického podání. Nevalidní záznam se uchovává samostatně s časem; další zpracování popisuje uživatelský a importní postup.

<a id="calc-novopen-dose-units"></a>
## CALC-NOVOPEN-DOSE-UNITS — převod raw množství

**Účel a implementace:** `PenRecord.units`, používané pro známé záznamy při sestavení výsledku pluginu.

```text
unitsU = (rawUnits AND 0xFFFF).toDouble() / 10.0
```

Výstup má jednotku U. Horní dva bajty se do této rovnice nezapočítávají. Neprovádí se zaokrouhlení na krok konkrétního pera ani úprava léčebného doporučení.

**Pořadí:** volající musí nejprve rozlišit `isValid`. Getter `units` sám neznámou velikost neodmítá a nevrací null. Mechanický číselný výsledek getteru při sentinelové hodnotě je proto nepoužitelný jako dávka; správná větev jej vrací bez jednotek v `unknown_doses`.

**Příklady a kontrola:** nízké bity 0 → 0 U, 1 → 0,1 U, 15 → 1,5 U. Změna vysokých bitů nechá výsledek 1,5 U stejný. Syntetická kontrola použila absolutní toleranci `1e-12 U` pro převody a zvlášť ověřila, že getter není vlastní validační bránou. Čísla jsou ukázkou dekódování, nikoli návrhem dávky.

**Meze:** neznámá velikost se nesmí prezentovat jako nula. Konečný význam záznamu závisí i na konfiguraci inzulinu, prostřiku a následné deduplikaci.

<a id="calc-novopen-record-time"></a>
## CALC-NOVOPEN-RECORD-TIME — rekonstrukce času

**Účel a implementace:** `parseSegmentData` a jeho callback dekódování jednotlivých dvanáctibajtových položek; pomocné `s32` čte podepsané relativní sekundy.

```text
timeMs = nowMs − (reportRelTime.toLong() − doseRelTime.toLong()) × 1000
```

`nowMs` se načte jednou na batch. Vstupní relativní sekundy se před rozdílem převedou na `Long`. Parser nepoužívá `startTime` z MDS jako epochový počátek této rovnice a neopravuje neobvyklý výsledek na aktuální čas.

**Nezávislý příklad:** pro syntetické `nowMs = 1800000000000`, zprávu 1000 s a záznam 940 s je rozdíl 60 s, takže výsledek je `1799999940000 ms`. Pro záznam 1060 s vyjde `1800000060000 ms`, tedy budoucí čas; současný parser jej nezkrátí. Zpráva 1 s a záznam −1 s dávají rozdíl 2 s, nikoli unsigned přetečení.

Tyto tři větve byly vykonány na nově sestavených syntetických APDU, s přesnou celočíselnou tolerancí 0 ms. Testovací tvorba bajtů používala samostatný big-endian zápis, ne produkční serializér batch.

**Meze a riziko výkladu:** výsledek závisí na hodinách telefonu a čase čtení každé batch. Parser nemá vlastní bránu čerstvosti, validaci budoucnosti, třídění ani deduplikaci. Existence epochového čísla tedy není samostatným důkazem správného času události. Navazující služby musí uplatnit své doložené podmínky.

<a id="calc-novopen-watermark"></a>
## CALC-NOVOPEN-WATERMARK — konec inkrementálního čtení

**Účel a implementace:** `NovoPenStop.watermark`, vrácený callback a jeho predikát; volající `run` předává jen validní část právě přijaté batch.

```text
overlapMs = 5 × 60 × 1000 = 300000
threshold = watermarkForSerial − overlapMs
stop = batch.any(record.timeMs <= threshold)
```

Bez watermarku konkrétní série je výsledek false. Prázdná batch také nedá true. Přesná rovnost na hranici zastaví. Výsledek nezávisí jen na prvním záznamu: stačí kterýkoli vyhovující záznam. Batch vyvolávající stop už byla připojena k výsledku.

**Příklad a kontrola:** syntetický watermark `1000000 ms` dává hranici `700000 ms`. Záznam `700001` nezastaví; `700000` a `699999` zastaví. Sada ověřila také neznámou sérii, prázdnou batch a kombinaci novějšího a hraničního záznamu; booleovská tolerance je přesná.

Samotná closure znovu nefiltruje `isValid`. Dokumentační kontrola tuto hranici kontraktu výslovně ověřila. Bezpečná cesta předává validní podseznam z `run`; časy neznámých velikostí proto samy nemají ukončit tento běžný průchod.

**Vlastní pravidlo a meze:** pětiminutový překryv je technická rezerva implementace. Není novým klinickým časovým oknem ani důkazem, že při libovolném pořadí nebo posunu hodin nemůže být záznam vynechán. Aktualizaci uloženého watermarku a idempotenci importu provádí Dart a místní úložiště, nikoli tento callback.

<a id="calc-novopen-transfer-end"></a>
## CALC-NOVOPEN-TRANSFER-END — důvod konce a technický úspěch

**Účel a implementace:** `run`, `checkCancelled`, `handlePenControl`, `Result.isSuccess` a enumy `Phase`/`EndReason`.

Technický úspěch je `error == null`. Rozhodování o konci batch má pořadí: count 0, watermark nad neprázdnou validní částí, cancel, dosažení maxBatches, jinak další potvrzení. Výchozí `maxBatches` je 400. Příznak posledního segmentového záznamu se vyhodnotí ještě před těmito větvemi.

| Situace | Důvod a výsledek |
|---|---|
| Žádný první segment | `NO_SEGMENT`, bez vlastní chyby. |
| Není segmentový event před lastEntry | `NO_EVENT_REPORT`, bez vlastní chyby. |
| Není event po lastEntry | `COMPLETE`. |
| RLRQ po lastEntry | Může být běžný `COMPLETE`; session odpovídá RLRE. |
| Předčasné RLRQ nebo ABRT | `PenEndedException`, nepředání records jako úspěšného výsledku. |
| Zrušení uživatelem | `CANCELLED` a chybový výsledek. |
| Dosažení 400 batch | `MAX_BATCHES`, kód sám nevytvoří error. |
| Batch jen s neznámými velikostmi, count > 0 | Není prázdným koncem jen kvůli nulovému počtu validních dávek. |

**Ověření:** celá tabulka je odvozená z větví zdrojového kódu. Nová sada vykonala ABRT a nerozpoznaný řídicí typ; při časném neúplném syntetickém vstupu do `run` ověřila neúspěch v ASSOCIATION, prázdné výstupní records a nepokus o release před asociací. Nevykonala plnou úspěšnou asociaci ani všechny uvedené koncové větve. Tyto nedokončené průchody se nesmějí vykázat jako prošlé jen proto, že tabulka existuje.

**Interpretace:** úspěšný technický výsledek není univerzálním potvrzením úplnosti paměti ani místního uložení. Při error je výstupní seznam prázdný, i když diagnostika může počítat dříve shromážděné mezivýsledky.

<a id="calc-novopen-release"></a>
## CALC-NOVOPEN-RELEASE — pokus a potvrzení uvolnění

**Účel a implementace:** `releaseIfNeeded`, `handlePenControl`, `sendPhd`, příznaky `associated`/`closed` a diagnostika release.

Vlastní pokus se provede pouze při `associated && !closed`. RLRQ je žádost, RLRE odpověď. Kolize dvou žádostí se řeší odpovědí na požadavek pera. ABRT označí přerušení. Neznámá odpověď se v závěrečném release dál nerozvíjí.

`releaseSent` se nastaví před transportem. `releaseConfirmed` vyžaduje rozpoznané RLRE. Výjimka závěrečného pokusu se pohltí; může vzniknout diagnostická `errorClass` s prefixem `release:`, ale ne automaticky `Result.error`. `closed` se nastaví i po nezdařeném pokusu.

**Příklady a kontrola:** bez asociace se vlastní release neodesílá; tato větev byla vykonána v časném neúspěšném syntetickém run. ABRT se označí bez dalšího odesílání. Větve skutečné odpovědi pera na vlastní RLRQ jsou zde zdrojově popsané, jejich vykonaný úspěšný protokolový průchod čeká.

**Meze:** marker pokusu není potvrzené doručení. Neúspěch release automaticky nevymaže již přijaté záznamy úspěšné části. Běžný cancel, zmizení tagu a destrukce Android aktivity jsou různé události; nelze jim přisoudit stejný ověřený průběh.

<a id="calc-novopen-read-counters"></a>
## CALC-NOVOPEN-READ-COUNTERS — diagnostické počty a jejich jmenovatel

**Účel a implementace:** `Stats`, `transceive`, `sendPhd` a závěrečné sčítání v `run`; plugin je následně serializuje do `read_log`.

| Pole | Přesný význam |
|---|---|
| `transceives` | Počet zahájených transportních výměn, inkrementace před providerem. |
| `exchanges` | Počet zahájených PHD zpráv; jedna zpráva může vyžadovat několik transceive. |
| `batches` | Přijaté segmentové batch, včetně rozlišovaných koncových případů. |
| `validCount` | Počet interně shromážděných `isValid` záznamů, nikoli počet nových DB řádků. |
| `unknownSizeCount` | Počet interních záznamů s `!isValid`; žádné dosazení 0 U. |
| `unitExponentAnomalies` | `isValid && !exponentOk`; tyto položky se pouze tímto čítačem nefiltrují. |
| `nonOkStatusWords` | Transportní SW odlišné od `0x9000`; samy automaticky nezpůsobují výjimku. |
| `durationMs` | Rozdíl dvou hodnot clock, bez vynucení nezápornosti. |

**Příklady a kontrola:** syntetická RAM odpověď s nenormálním SW měla prázdný payload a zvýšila `nonOkStatusWords` na 1 bez vlastní výjimky. Provider byl volán v pořadí sent → read → received. Odpověď kratší dva bajty naopak vyvolala protokolovou chybu. Očekávání byla přesná.

**Meze:** `statsSnapshot` vrací přímo živý objekt, nikoli jeho nezávislou kopii. Úspěšné čítače nedokládají správnost každého záznamu, celé paměti, databázového importu, přenosu na server ani konkrétní fyzické aplikace inzulinu. Závěrečné počty nad chybovou relací mohou být kladné, ačkoli `Result.records` je záměrně prázdný.

## Oddělené důkazy a další kontrola

Zdrojový přezkum pokrývá všechny uvedené větve a definice session. Vykonané případy mají vlastní přesný výsledek a otisk; nevykonané větve jsou výše pojmenované. Výpočetní kontroly nepředstavují klinickou revizi. Při doplnění fyzického průchodu je potřeba zvlášť doložit konkrétní model pera, verzi aplikace, stav NFC, původ syntetických údajů a pozorovaný výsledek až po import a synchronizaci.

<a id="calc-novopen-android-result"></a>
## CALC-NOVOPEN-ANDROID-RESULT — výsledek kanálu a data dávky

**Účel a implementace:** `NovoPenPlugin.deliver`, `readLogMap` a callbacky sestavení úspěšného/chybového výsledku. Navazují na `Result.isSuccess`, `PenRecord.isValid` a `units` vlastní session.

Pending odpověď se převezme a vymaže před zpracováním. Bez pending se pouze zapíše warning. Při chybějícím nebo neúspěšném outcome má explicitní failure přednost před outcome.error. Cancel dává `SCAN_CANCELLED`, jiný PenEndedException `PEN_ENDED`, ostatní `SCAN_ERROR`. Při dostupném outcome se předá jeho diagnostika, jinak fallback phase=select/end_reason=error. Fallback je výchozí klasifikace, ne doklad celé předchozí časové osy.

Při úspěchu se záznamy rozdělí podle `isValid`: `doses` obsahuje čas, jednotky, sérii a raw metadata; `unknown_doses` pouze čas a sérii. Neznámá velikost se nedosazuje jako 0 U. Anomální exponent bez změny isValid sám záznam nevyloučí. Úspěšný JSON není DB commit ani serverové potvrzení.

**Příklady z větví:** neúspěšný výsledek s interně přijatými záznamy je chybová odpověď, ne částečný úspěšný seznam. Platný a neplatný record v bezchybném outcome patří do různých polí; stejný chybějící model se vyplní prázdným řetězcem. Zmizení pending při cleanup nedává druhou odpověď.

**Ověření:** všechny tyto větve jsou individuálně popsané podle kódu. Plugin a platformní messenger se nevykonaly; příklady nejsou vydávány za prošlé nativní testy. Dřívější 53 JVM případů ověřilo vybrané vlastnosti session, nikoli tento JSON a doručení do Flutteru. Klinické převzetí neprovedené.

<a id="calc-novopen-android-cancel"></a>
## CALC-NOVOPEN-ANDROID-CANCEL — požadavek stop, uvolnění a cleanup

**Účel a implementace:** `startScan`, `onTagDiscovered`, `stopScan`, `releaseReader`, `cleanup` a callback čtení cancel. Výsledek závisí na pending, sessionRunning a readerModeOn; tyto příznaky nemají jeden společný atomický mutex.

| Vstupní stav a událost | Implementovaný účinek |
|---|---|
| Nový start, existuje pending nebo sessionRunning | `ALREADY_SCANNING`, nové čtení se nezahájí. |
| Nový start, telefon nemá NFC adaptér nebo má NFC vypnuté | `NFC_UNAVAILABLE`, resp. `NFC_DISABLED` hned při startu; pending ani reader mode nevzniknou, není co rušit. Současný kód repozitáře (`1d4fc0e26`, [nevydáno](../zmeny/vydani.md#run5-nenasazeno)); APK 1.41.0+55 vracelo bez adaptéru `INIT_ERROR` a vypnutí nekontrolovalo. |
| Stop při sessionRunning | cancel=true, potvrdit pouze stop požadavek; původní start zůstává čekající. |
| Stop bez sessionRunning | releaseReader, vymazat pending a starý start dokončit `SCAN_CANCELLED`, potvrdit stop. |
| Běžně dokončená session | UI krok: sessionRunning=false → releaseReader → deliver. |
| Zánik aktivity/cleanup | cancel=true, pokus o přímé disable reader mode, flag=false a pending=null bez původní odpovědi. |

`releaseReader` volá callback obnovení pasivního odchytu i při již false flagu. Po chybě disable flag také nastaví false. `cleanup` callback obnovy nevolá. Potvrzení stop požadavku tedy není potvrzené uvolnění asociace, úplné doběhnutí všech Future, import ani synchronizace.

**Příklady a hranice:** při běžícím přenosu nemá stop tentýž okamžitý výsledek jako při pouhém čekání. Destrukce aktivity přímo mění NFC a zahazuje pending; nesmí se popsat jako totožný hladký kooperativní konec. Oznámení transferStarted je navíc plánované před ověřením IsoDep a identity pera.

**Ověření:** zdrojový přezkum všech souvisejících funkcí a callbacků, bez vykonaného Android životního cyklu, reader mode nebo platformního kanálu. Časování skutečného telefonu a fyzické přiložení čekají na oddělený průchod. Nevytváří se zde žádný nový klinický ani nativní úspěšný případ.
