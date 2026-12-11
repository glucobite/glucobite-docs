# Testy dávky: relace pera NovoPen, dluh náplně a připomínky dávky

**Vlastník oblasti:** vývoj / testy čtení pera NovoPen na Androidu, odečtu náplně pera s dluhem neodečtených jednotek, opakovaného odeslání prahu po jídle a zrušení, vrácení a textu připomínky dávky inzulinu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/android/app/src/test/kotlin/com/glucobite/mobile/CapturedPen.kt` | `3b4f318020d81e67610bd0b736a6711371ab47a5d2a8d203064877dc08304359` | 149 |
| `mobile/android/app/src/test/kotlin/com/glucobite/mobile/FakePen.kt` | `dae0466ca35f5254a4bb4045f5dd2c1d0cbb3be998af81e19a21f71f47c1a1b6` | 108 |
| `mobile/android/app/src/test/kotlin/com/glucobite/mobile/NovoPenSessionTest.kt` | `e937865006f0a4bbf3db741fc65985e10a0e27e5cc91a8e40ddc92454b594af9` | 323 |
| `mobile/test/core/services/insulin_cartridge_debt_test.dart` | `c54046c2a8c5444f5fb82c3dda3da41d0b3f126d9d33457e36d7e248159396a7` | 273 |
| `mobile/test/core/services/prah_po_jidle_pres_app_settings_2026_09_25_test.dart` | `6fe2ee90324cacf0cd88b06cc1d40ecfed5f896ba00e383a9a8afd8e2941dce5` | 112 |
| `mobile/test/core/services/pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | `a12e37d284b3e9f41223b9b5208d2108b7410062dcab949197cd6c54e3dc8e8e` | 400 |
| `mobile/test/core/services/pripominka_davky_zruseni_2026_10_02_test.dart` | `4f17216d4adec731116089ca1014850ebcdd3a2e0b5f84a1d29b2eb894b221ce` | 478 |
| `mobile/test/core/services/r7_pripominka_rapid_pero_2026_10_03_test.dart` | `1d790f97bfb5c20e5c8fadeacaa321d481bb69e22a678fd301af79bdb1cebbf4` | 87 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Testy dávky: na pero a opravy](davka-na-pero-nabeh-opravy-a-jidla.md) · [Nativní dekódování pera](../../medicina/pero-nativni-dekodovani.md) · [Relace NovoPen](../android/novopen-session.md) · [Evidence náplně a jehly](../../technika/napln-a-jehla-jadro.md) · [Denní připomínka: plán](../../technika/denni-pripominka-plan.md) · [Denní připomínka: stav](../../technika/denni-pripominka-stav.md) · [Místní nastavení](../../technika/mistni-nastaveni.md)

Osm mobilních testových modulů: tři kotlinové soubory JVM testů relace čtení pera NovoPen (testovací data, falešné pero a vlastní testy) a pět modulů Flutteru. Ty hlídají odečet náplně pera s dluhem neodečtených jednotek, opakované odeslání neodeslaného prahu po jídle a zrušení, vrácení a text denní připomínky dávky inzulinu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 141 evidovaných identit: 57 terminálních test cases, 37 vlastních pomocných definic, 20 registračních kořenů (kotlinová třída JUnit, pět mobilních `main`, jejich skupiny a lifecycle `setUp` a `tearDown`) a 27 vnořených callbacků. Každá identita má níže vlastní kotvu a vlastní popis. Navíc jsou popsané 3 nové kotlinové funkce mimo zmrazené universe, které do C1 nepatří.

## Jednotky a vazba na výpočetní karty

Dávky, náplň pera, zůstatek a dluh jsou v jednotkách inzulinu U; surové jednotky záznamu pera jsou podle komentáře testu v násobcích 0,1 U. Práh kontroly po jídle je v mmol/l. Časy jsou místní kalendářní časy testu, délky a tolerance v ms, min nebo h podle textu. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky ani odečtu tato stránka nemění ani nehodnotí. Připomínka dávky dávku neurčuje; počet jednotek v ní je uložené nastavení.

- [CALC-NOVOPEN-TRANSFER-END](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end) — důvod konce čtení pera a technický úspěch relace.
- [CALC-NOVOPEN-RELEASE](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release) — pokus o uvolnění spojení (RLRQ/RLRE) a jeho potvrzení.
- [CALC-NOVOPEN-WATERMARK](../../medicina/pero-nativni-dekodovani.md#calc-novopen-watermark) — konec inkrementálního čtení podle nejnovější známé dávky.
- [CALC-NOVOPEN-RECORD-VALIDITY](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity) — záznam pera se známou a neznámou velikostí.
- [CALC-NOVOPEN-DOSE-UNITS](../../medicina/pero-nativni-dekodovani.md#calc-novopen-dose-units) — převod surového množství záznamu na U.
- [CALC-NOVOPEN-READ-COUNTERS](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters) — diagnostické počty záznamů a dávek záznamů.
- [CALC-NOVOPEN-RECORD-TIME](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-time) — rekonstrukce času záznamu.
- [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting) — účetní odečet náplně pera v U.
- [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state) — přechody neodečtených jednotek (dluh náplně) v U.
- [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md) — čisté pravidlo, kdy zápis dávky zruší dnešní připomínku (okno 3 h, typ, pero).
- [CALC-DOSE-REMINDER-CANCEL-SNAPSHOT](../../technika/denni-pripominka-plan.md) — záznam zrušení, jeho platnost a shoda dávky při opravě.
- [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md) — text připomínky a otisk obsahu.
- [CALC-DOSE-REMINDER-LOCAL-PLAN](../../technika/denni-pripominka-plan.md) — kalendářní termíny připomínky.
- [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md) — stav po uložení, opravě a smazání dávky.
- [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md) — nasazení sedmi budíků série.
- [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md) — doručení připomínky smyčkou na pozadí.
- [CALC-POSTMEAL-PENDING-RESOLUTION](../../technika/mistni-nastaveni.md) — čekající (neodeslaný) práh kontroly po jídle v mmol/l.

Komentáře, KDoc a docstringy testů uvádějí záměr a odvození čísel. Jde o tvrzení autora testu, ne o nový výpočet této reference. Kde komentář, název proměnné nebo název testu odporuje kódu, platí kód; rozpor je uveden v mezích případu.

## Modul 1: `CapturedPen.kt`

**Zdroj:** `mobile/android/app/src/test/kotlin/com/glucobite/mobile/CapturedPen.kt`

Kotlinový zdroj testovacích dat pro JVM testy relace pera NovoPen. Neobsahuje žádný test; poskytuje zprávy pera pro [`FakePen`](#symbol-c1ac133b60348ed7) a [`NovoPenSessionTest`](#symbol-08e96694ab9981e9). Podle KDoc (ř. 3–13) jde o skutečný záznam komunikace pera převzatý z testovacích dat knihovny nvplib pod licencí Apache License 2.0 a obsahuje jen data autora knihovny, žádné údaje uživatelů. Bajty zpráv se zde neopisují. Jediná číselná hodnota s významem dávky je počet 96 dávek v záznamu. Kotlinový inventář (`symboly-ostatni.json`, evidence „lexical inventory; overloads/callbacks need semantic review“) lambda výrazy jako samostatné identity neeviduje. Strojové hledání našlo 1 lambda výraz na ř. 148; je popsaný v textu svého případu nebo pomocné definice a do C1 se nepočítá.

Modul nemá vlastní test cases.

### Vlastní pomocné definice a registrace

<a id="symbol-5e07057d31c05021"></a>
#### `CapturedPen`

**ID:** `SYMBOL-5e07057d31c05021` · **Umístění:** `14–149` · **KDoc:** ř. 3–13 · **Zmrazený rozsah inventáře:** `2–149` (jen historie) · **Role:** pomocná definice

Objekt se záznamem zpráv pera se sériovým číslem `ABERGX` a 96 dávkami (KDoc). Deklaruje 14 konstant `ByteArray`: AARQ, CONFIG, dvě prázdné zprávy (RETRIEVE_INFO_EMPTY, EMPTY), MDS, SEGMENT_INFO, XFER, šest dávek záznamů BATCH_1 až BATCH_6 a PEN_RLRQ. Dále konstantu `BATCH_HEADER` = 36 B (komentář ř. 131: záhlaví dávky 36 B, záznam 12 B s časem, jednotkami a příznakem) a funkce `script`, `withUnknownSize` a `hex`. Hodnoty zpráv se zde neopisují. Bez vedlejších účinků. Použití: v definici [`FakePen`](#symbol-c1ac133b60348ed7) v `FakePen.kt`; 2 z 13 případů modulu v `NovoPenSessionTest.kt` ([`NovoPenSessionTest.unknownSizeRecords_areReturned_notDropped_andNotCountedAsDoses`](#symbol-e28f9ac2ef1e2734), [`NovoPenSessionTest.confirmation_countsAllReceivedRecords_includingUnknownSize`](#symbol-4dc1a4c2e66bd3a0)); v definicích [`NovoPenSessionTest.batchWithOnlyUnknownSizeRecords_doesNotEndTransferEarly.script`](#symbol-e71b5f0b8ab93c36), [`NovoPenSessionTest.penReleaseRequestDuringConfig_isAnsweredWithRlre_insteadOfCrash.script`](#symbol-9c09284c054a129f), [`NovoPenSessionTest.penAbortDuringTransfer_endsCleanly_withoutPartialImport_andWithoutReply.script`](#symbol-3dc146c807a6be70) v `NovoPenSessionTest.kt`.

<a id="symbol-e3c69f964511c654"></a>
#### `CapturedPen.script`

**ID:** `SYMBOL-e3c69f964511c654` · **Umístění:** `126–129` · **KDoc:** ř. 125 · **Zmrazený rozsah inventáře:** `124–145` (jen historie) · **Role:** pomocná definice · **Vlastník:** [`CapturedPen`](#symbol-5e07057d31c05021)

Vrátí nový měnitelný seznam 14 zpráv v pořadí běžného plného čtení (KDoc ř. 125): AARQ, CONFIG, RETRIEVE_INFO_EMPTY, MDS, SEGMENT_INFO, XFER, EMPTY, BATCH_1 až BATCH_6 a PEN_RLRQ. Seznam je při volání vždy nový, úprava v jednom testu se tedy do jiného nepřenese. Použití: v definici [`FakePen`](#symbol-c1ac133b60348ed7) v `FakePen.kt`; 2 z 13 případů modulu v `NovoPenSessionTest.kt` ([`NovoPenSessionTest.unknownSizeRecords_areReturned_notDropped_andNotCountedAsDoses`](#symbol-e28f9ac2ef1e2734), [`NovoPenSessionTest.confirmation_countsAllReceivedRecords_includingUnknownSize`](#symbol-4dc1a4c2e66bd3a0)); v definicích [`NovoPenSessionTest.batchWithOnlyUnknownSizeRecords_doesNotEndTransferEarly.script`](#symbol-e71b5f0b8ab93c36), [`NovoPenSessionTest.penAbortDuringTransfer_endsCleanly_withoutPartialImport_andWithoutReply.script`](#symbol-3dc146c807a6be70) v `NovoPenSessionTest.kt`.

<a id="symbol-a77ac727ff388b53"></a>
#### `CapturedPen.hex`

**ID:** `SYMBOL-a77ac727ff388b53` · **Umístění:** `147–148` · **Zmrazený rozsah inventáře:** `146–148` (jen historie) · **Role:** pomocná definice · **Vlastník:** [`CapturedPen`](#symbol-5e07057d31c05021)

Převede šestnáctkový řetězec na `ByteArray` po dvou znacích. Prázdný řetězec dá prázdné pole, lichý poslední znak se zahodí a neplatný znak vyhodí výjimku převodu `toInt(16)`. Použití: v definici [`CapturedPen`](#symbol-5e07057d31c05021); v definici [`FakePen`](#symbol-c1ac133b60348ed7) v `FakePen.kt`.

<a id="novy-symbol-capturedpen-withunknownsize"></a>
#### `CapturedPen.withUnknownSize`

**Nová definice mimo zmrazené universe** (bez existujícího ID, do C1 se nepočítá) · **Umístění:** `135–145` · **Vlastník:** [`CapturedPen`](#symbol-5e07057d31c05021)

Vrátí kopii dávky záznamů `batch`, ve které má každý záznam z rozsahu `indexes` (posun `BATCH_HEADER + i * 12` B) jednotky nastavené na bajty FF 00 FF FF a příznak na nulu, tedy záznam „bez velikosti“ (KDoc ř. 134). Originál nemění. Meze indexů nekontroluje. Použití: 2 z 13 případů modulu v `NovoPenSessionTest.kt` ([`NovoPenSessionTest.unknownSizeRecords_areReturned_notDropped_andNotCountedAsDoses`](#symbol-e28f9ac2ef1e2734), [`NovoPenSessionTest.confirmation_countsAllReceivedRecords_includingUnknownSize`](#symbol-4dc1a4c2e66bd3a0)); v definici [`NovoPenSessionTest.batchWithOnlyUnknownSizeRecords_doesNotEndTransferEarly.script`](#symbol-e71b5f0b8ab93c36) v `NovoPenSessionTest.kt`.

## Modul 2: `FakePen.kt`

**Zdroj:** `mobile/android/app/src/test/kotlin/com/glucobite/mobile/FakePen.kt`

Kotlinová atrapa pera NovoPen pro JVM testy. Simuluje NFC Forum Type 4 tag, jehož soubor NDEF slouží jako „poštovní schránka“ protokolu PHDC (KDoc ř. 6–17). Neobsahuje test; používá ji jen [`NovoPenSessionTest`](#symbol-08e96694ab9981e9). Kromě evidovaných identit má modul dvě nové metody mimo zmrazené universe (`sentAt`, `lastSentAt`, níže s vlastní kotvou), blok `init` a companion object. Kotlinový inventář (`symboly-ostatni.json`, evidence „lexical inventory; overloads/callbacks need semantic review“) lambda výrazy jako samostatné identity neeviduje. Strojové hledání lambda výraz v tomto souboru nenašlo.

Modul nemá vlastní test cases.

### Vlastní pomocné definice a registrace

<a id="symbol-c1ac133b60348ed7"></a>
#### `FakePen`

**ID:** `SYMBOL-c1ac133b60348ed7` · **Umístění:** `18–108` · **KDoc:** ř. 6–17 · **Zmrazený rozsah inventáře:** `5–108` (jen historie) · **Role:** pomocná definice

Falešné pero implementuje rozhraní `DataReader` z nvplib, takže stejný objekt přehraje nová relace [`NovoPenSession`](../android/novopen-session.md#symbol-98321195baf43f1e) i původní `NvpController` (KDoc ř. 15–16). Konstruktor přijímá `script` (výchozí `CapturedPen.script()`) a `failAtTransceive` (pořadí transceive od 1, na kterém pero „vypadne“; −1 = nikdy). Stav instance: `sent` (obsah PHD zpráv od aplikace bez potvrzení T4), počítadla `transceives` a `acks` se soukromým zápisem, Capability Container `cc`, příznak `ccSelected` a připravená odpověď `outgoing`. Blok `init` (ř. 35–37) vyjme první zprávu skriptu a připraví ji jako odpověď s pořadím 0. Companion object (ř. 102–107) nese `u16`. Síť, NFC ani zařízení nepoužívá. Použití: 12 z 13 případů modulu v `NovoPenSessionTest.kt` ([`NovoPenSessionTest.fullRead_sameDosesAsNvplib_andAnswersPenReleaseWithRlre`](#symbol-e6f379439862581c), [`NovoPenSessionTest.incrementalRead_stopsAtWatermark_withRlrq_andNoMoreNfcExchangesThanBefore`](#symbol-b56f6060214f55df), [`NovoPenSessionTest.watermarkStop_stillStopsAtStoredWatermark`](#symbol-159189ec2bdac01a), [`NovoPenSessionTest.unknownSizeRecords_areReturned_notDropped_andNotCountedAsDoses`](#symbol-e28f9ac2ef1e2734), [`NovoPenSessionTest.batchWithOnlyUnknownSizeRecords_doesNotEndTransferEarly`](#symbol-f40884a609eef6ae), [`NovoPenSessionTest.confirmation_countsAllReceivedRecords_includingUnknownSize`](#symbol-4dc1a4c2e66bd3a0), [`NovoPenSessionTest.penReleaseRequestDuringConfig_isAnsweredWithRlre_insteadOfCrash`](#symbol-0123f7d0cc3f1769), [`NovoPenSessionTest.penAbortDuringTransfer_endsCleanly_withoutPartialImport_andWithoutReply`](#symbol-4b5711db301007a0), [`NovoPenSessionTest.transportErrorMidTransfer_stillSendsRlrqOnce`](#symbol-025022e3e3ffd032), [`NovoPenSessionTest.cancel_duringTransfer_releasesInsteadOfCuttingTheField`](#symbol-04e0a14e9f210649), [`NovoPenSessionTest.beforeAssociation_errorDoesNotSendAnything`](#symbol-24c9d78b18dc4e36), [`NovoPenSessionTest.neverSendsAnythingButReadingAndReleaseMessages`](#symbol-43a6cef6d8def127)).

<a id="symbol-b1f0a554bc7965b2"></a>
#### `FakePen.readData`

**ID:** `SYMBOL-b1f0a554bc7965b2` · **Umístění:** `39–70` · **Zmrazený rozsah inventáře:** `38–70` (jen historie) · **Role:** pomocná definice · **Vlastník:** [`FakePen`](#symbol-c1ac133b60348ed7)

Přepisuje `DataReader.readData`. Zvýší `transceives`; když se rovná `failAtTransceive`, vyhodí `IOException`. Podle instrukce v bajtu 1: 0xA4 (SELECT) nastaví `ccSelected` pro soubor E1 03 a vrátí 90 00; 0xB0 (READ BINARY) vrátí výřez z `cc` nebo `outgoing` podle posunu a délky, za ním 90 00; 0xD6 (UPDATE BINARY) vezme data od bajtu 7, třibajtové potvrzení začínající 0xD0 zvýší `acks`, jiná zpráva jde do `onManagerMessage`, a vrátí 90 00. Jiná instrukce vrátí 6D 00. Použití: strojové hledání přímé volání v souborech dávky nenašlo; volá ji testovaná relace nebo nvplib přes rozhraní.

<a id="symbol-bf11e3282179f94d"></a>
#### `FakePen.onManagerMessage`

**ID:** `SYMBOL-bf11e3282179f94d` · **Umístění:** `72–84` · **Zmrazený rozsah inventáře:** `71–84` (jen historie) · **Role:** pomocná definice · **Vlastník:** [`FakePen`](#symbol-c1ac133b60348ed7)

Z NDEF záznamu vezme kontrolní bajt (index 6) a obsah od indexu 7, obsah připíše do `sent` a pořadí odpovědi spočítá jako dolní čtyři bity kontrolního bajtu + 1. Podle hlavičky obsahu: 0xE400 (RLRQ) připraví odpověď `NovoPenSession.RLRE_NORMAL`; 0xE500 (RLRE) připraví prázdnou odpověď; jiná zpráva připraví další zprávu skriptu, a když skript došel, prázdnou odpověď. Obsah kratší než 2 B má hlavičku −1. Použití: v definici [`FakePen.readData`](#symbol-b1f0a554bc7965b2).

<a id="symbol-37e10277598ecb86"></a>
#### `FakePen.setOutgoing`

**ID:** `SYMBOL-37e10277598ecb86` · **Umístění:** `86–94` · **Zmrazený rozsah inventáře:** `85–94` (jen historie) · **Role:** pomocná definice · **Vlastník:** [`FakePen`](#symbol-c1ac133b60348ed7)

Zabalí APDU do NDEF záznamu typu `PHD` (D1 03, délka, znaky P, H a D, bajt 0x80 s pořadím) a předřadí dvoubajtovou délku NLEN. Výsledek uloží do `outgoing`. Použití: v definicích [`FakePen`](#symbol-c1ac133b60348ed7), [`FakePen.onManagerMessage`](#symbol-bf11e3282179f94d).

<a id="symbol-247245ed935c9539"></a>
#### `FakePen.ok`

**ID:** `SYMBOL-247245ed935c9539` · **Umístění:** `96` · **Zmrazený rozsah inventáře:** `95–107` (jen historie) · **Role:** pomocná definice · **Vlastník:** [`FakePen`](#symbol-c1ac133b60348ed7)

Vrátí stavové slovo 90 00. Použití: v definici [`FakePen.readData`](#symbol-b1f0a554bc7965b2).

<a id="symbol-bc83cfddf946fe1c"></a>
#### `u16`

**ID:** `SYMBOL-bc83cfddf946fe1c` · **Umístění:** `105–106` · **Zmrazený rozsah inventáře:** `103–109` (jen historie) · **Role:** pomocná definice · **Vlastník:** [`FakePen`](#symbol-c1ac133b60348ed7)

Funkce companion objectu třídy `FakePen`: přečte šestnáctibitové číslo big-endian z pole `b` na posunu `o`. Když pole nemá aspoň `o + 2` bajtů, vrátí −1 (komentář ř. 103–104: `sent` obsahuje i prázdné zprávy). Kvalifikované jméno v inventáři je jen `u16`, bez třídy a companion objectu; vlastníkem je lexikálně obalující `FakePen`. Použití: v definicích [`FakePen.sentAt`](#novy-symbol-fakepen-sentat), [`FakePen.lastSentAt`](#novy-symbol-fakepen-lastsentat); 4 z 13 případů modulu v `NovoPenSessionTest.kt` ([`NovoPenSessionTest.confirmation_countsAllReceivedRecords_includingUnknownSize`](#symbol-4dc1a4c2e66bd3a0), [`NovoPenSessionTest.penReleaseRequestDuringConfig_isAnsweredWithRlre_insteadOfCrash`](#symbol-0123f7d0cc3f1769), [`NovoPenSessionTest.transportErrorMidTransfer_stillSendsRlrqOnce`](#symbol-025022e3e3ffd032), [`NovoPenSessionTest.neverSendsAnythingButReadingAndReleaseMessages`](#symbol-43a6cef6d8def127)).

<a id="novy-symbol-fakepen-sentat"></a>
#### `FakePen.sentAt`

**Nová definice mimo zmrazené universe** (bez existujícího ID, do C1 se nepočítá) · **Umístění:** `98` · **Vlastník:** [`FakePen`](#symbol-c1ac133b60348ed7)

Vrátí hlavičku (`u16` na posunu 0) i-té odeslané zprávy ze `sent`. Použití: strojové hledání přímé volání v souborech dávky nenašlo; metoda je nevyužitá.

<a id="novy-symbol-fakepen-lastsentat"></a>
#### `FakePen.lastSentAt`

**Nová definice mimo zmrazené universe** (bez existujícího ID, do C1 se nepočítá) · **Umístění:** `100` · **Vlastník:** [`FakePen`](#symbol-c1ac133b60348ed7)

Vrátí hlavičku poslední odeslané zprávy; při prázdném `sent` vyhodí výjimku z `last()`. Použití: 5 z 13 případů modulu v `NovoPenSessionTest.kt` ([`NovoPenSessionTest.fullRead_sameDosesAsNvplib_andAnswersPenReleaseWithRlre`](#symbol-e6f379439862581c), [`NovoPenSessionTest.incrementalRead_stopsAtWatermark_withRlrq_andNoMoreNfcExchangesThanBefore`](#symbol-b56f6060214f55df), [`NovoPenSessionTest.penAbortDuringTransfer_endsCleanly_withoutPartialImport_andWithoutReply`](#symbol-4b5711db301007a0), [`NovoPenSessionTest.transportErrorMidTransfer_stillSendsRlrqOnce`](#symbol-025022e3e3ffd032), [`NovoPenSessionTest.cancel_duringTransfer_releasesInsteadOfCuttingTheField`](#symbol-04e0a14e9f210649)).

## Modul 3: `NovoPenSessionTest.kt`

**Zdroj:** `mobile/android/app/src/test/kotlin/com/glucobite/mobile/NovoPenSessionTest.kt`

JUnit testy relace čtení pera [`NovoPenSession`](../android/novopen-session.md#symbol-98321195baf43f1e) (KDoc ř. 13–21: balík P po incidentu NovoPen Echo Plus 29. 9. 2026). Falešné pero [`FakePen`](#symbol-c1ac133b60348ed7) přehrává záznam [`CapturedPen`](#symbol-5e07057d31c05021). Část testů pouští totéž pero i přes původní knihovnu nvplib a porovnává „dnešní“ chování s opravou. Kód knihovny nvplib (`NvpController`, `PenResult`) se nečetl; test ho volá jako knihovnu. Hlavičky zpráv se porovnávají jako šestnáctibitová čísla: AARE 0xE300, RLRQ 0xE400, RLRE 0xE500 a PRST 0xE700. Surové jednotky záznamu jsou podle komentáře testu (ř. 49) v násobcích 0,1 U. Kotlinový inventář (`symboly-ostatni.json`, evidence „lexical inventory; overloads/callbacks need semantic review“) lambda výrazy jako samostatné identity neeviduje. Strojové hledání našlo 20 lambda výrazů na ř. 31, 51, 52, 55, 79, 82, 116, 126, 139, 151, 159, 168, 209, 215, 250, 257, 283, 284 (dva výrazy) a 285; jsou popsané v textu svého případu nebo pomocné definice a do C1 se nepočítají.

### Dohledatelné test cases

<a id="symbol-e6f379439862581c"></a>
#### 1. Plné čtení: stejné dávky jako nvplib a odpověď RLRE na ukončení perem

**ID:** `SYMBOL-e6f379439862581c` · **Funkce:** `37–72` · **Anotace:** ř. 36 · **Původní název:** `fullRead_sameDosesAsNvplib_andAnswersPenReleaseWithRlre`

**Příprava:** Dvě nová falešná pera s plným skriptem. Na prvním proběhne nvplib přes `nvplibBaseline` (výsledek přetypovaný na `PenResult.Success`), na druhém [`NovoPenSession.run`](../android/novopen-session.md#symbol-14e19d5cfc8f3e4d).

**Požadovaný assert contract:** `isSuccess`; sériové číslo `ABERGX`; 96 záznamů, `validCount` 96, `unknownSizeCount` 0. Pole jednotek nvplib se rovná `rawUnits and 0xFFFF` záznamů ve stejném pořadí (surové jednotky v 0,1 U). U každé dvojice je rozdíl času menší než 5 000 ms; model se rovná. Poslední zpráva nvplib je PRST, poslední zpráva nové relace RLRE; ve [`NovoPenSession.Stats`](../android/novopen-session.md#symbol-0558390406169b7b) jsou `releasedByPen` a `rlreSent` `true`, `releaseSent` `false` a `endReason` `COMPLETE`. Nová relace má přesně o 2 transceive víc než nvplib.

**Meze:** Komentář ř. 70 mluví o „+1 krátké výměně“ a v závorce ji rozkládá na zápis RLRE a čtení délky 0; kód porovnává +2 transceive, což odpovídá dvěma operacím v závorce. Komentář „±5 s“ odpovídá ostré nerovnosti `< 5_000` ms. Jednotky se porovnávají jako surová celá čísla, ne převedené U. Vazba: [CALC-NOVOPEN-TRANSFER-END](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end), [CALC-NOVOPEN-RELEASE](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release), [CALC-NOVOPEN-DOSE-UNITS](../../medicina/pero-nativni-dekodovani.md#calc-novopen-dose-units), [CALC-NOVOPEN-RECORD-TIME](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-time), [CALC-NOVOPEN-READ-COUNTERS](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters).

<a id="symbol-b56f6060214f55df"></a>
#### 2. Inkrementální čtení skončí na první dávce záznamů s RLRQ a bez dalších NFC výměn

**ID:** `SYMBOL-b56f6060214f55df` · **Funkce:** `77–103` · **Anotace:** ř. 76 · **Původní název:** `incrementalRead_stopsAtWatermark_withRlrq_andNoMoreNfcExchangesThanBefore`

**Příprava:** nvplib i nová relace dostanou podmínku zastavení, která vždy vrací `true`.

**Požadovaný assert contract:** `isSuccess`; `endReason` `WATERMARK`; počet záznamů se rovná počtu dávek nvplib a je 18; `batches` 1. Poslední zpráva nové relace je RLRQ, `releaseSent` a `releaseConfirmed` jsou `true`; poslední zpráva nvplib je PRST. Počet transceive nové relace není větší než u nvplib.

**Meze:** Podmínka zastavení je umělá konstanta, ne uložený watermark; ten pokrývá [`watermarkStop_stillStopsAtStoredWatermark`](#symbol-159189ec2bdac01a). Rychlost se měří počtem transceive, ne časem. Vazba: [CALC-NOVOPEN-WATERMARK](../../medicina/pero-nativni-dekodovani.md#calc-novopen-watermark), [CALC-NOVOPEN-RELEASE](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release), [CALC-NOVOPEN-READ-COUNTERS](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters).

<a id="symbol-159189ec2bdac01a"></a>
#### 3. Uložený watermark zastaví čtení na první dávce záznamů; jiné pero se čte celé

**ID:** `SYMBOL-159189ec2bdac01a` · **Funkce:** `106–129` · **Anotace:** ř. 105 · **Původní název:** `watermarkStop_stillStopsAtStoredWatermark`

**Příprava:** Pevný čas `now` = 1 000 000 000 000 ms (lambda `clock`), `newestKnown` = `now` − 60 000 ms (60 s). Podmínka zastavení z [`NovoPenStop.watermark`](../android/novopen-session.md#symbol-cb9b75413a2073bc) s mapou `ABERGX` → `newestKnown`; druhé čtení s mapou jen pro pero `JINE-PERO` a novým falešným perem.

**Požadovaný assert contract:** První čtení: `isSuccess`, `endReason` `WATERMARK`, `batches` 1. Druhé čtení: 96 záznamů.

**Meze:** Komentář ř. 107–110 vysvětluje zastavení tím, že časy záznamů dávky 1 jsou „teď − x“; test to vlastním výpočtem času nedokládá. U druhého čtení kontroluje jen počet záznamů, ne `endReason` ani uvolnění. Vazba: [CALC-NOVOPEN-WATERMARK](../../medicina/pero-nativni-dekodovani.md#calc-novopen-watermark), [CALC-NOVOPEN-RECORD-TIME](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-time).

<a id="symbol-e28f9ac2ef1e2734"></a>
#### 4. Záznamy bez velikosti se vrátí, nezahodí a nepočítají jako dávky

**ID:** `SYMBOL-e28f9ac2ef1e2734` · **Funkce:** `134–155` · **Anotace:** ř. 133 · **Původní název:** `unknownSizeRecords_areReturned_notDropped_andNotCountedAsDoses`

**Příprava:** Skript, v němž [`CapturedPen.withUnknownSize`](#novy-symbol-capturedpen-withunknownsize) označí záznamy 0 a 1 dávky BATCH_1 jako záznamy bez velikosti; nvplib dostane vlastní stejně upravenou kopii.

**Požadovaný assert contract:** nvplib vrátí 94 dávek (komentář: 2 záznamy tiše zmizí). Nová relace: `isSuccess`, 96 záznamů, `validCount` 94, `unknownSizeCount` 2; filtr neplatných záznamů dá 2 záznamy a čas prvního z nich se rovná času záznamu 0.

**Meze:** Jednotky neplatných záznamů neověřuje, jen jejich počet a čas prvního. Vazba: [CALC-NOVOPEN-RECORD-VALIDITY](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity), [CALC-NOVOPEN-READ-COUNTERS](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters), [CALC-NOVOPEN-RECORD-TIME](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-time).

<a id="symbol-f40884a609eef6ae"></a>
#### 5. Dávka záznamů jen bez velikosti neukončí přenos předčasně

**ID:** `SYMBOL-f40884a609eef6ae` · **Funkce:** `158–173` · **Anotace:** ř. 157 · **Původní název:** `batchWithOnlyUnknownSizeRecords_doesNotEndTransferEarly`

**Příprava:** Lokální funkce `script` vrací skript s celou dávkou BATCH_1 bez velikosti; nvplib i nová relace dostanou vlastní kopii, nová relace s podmínkou zastavení vždy `false`.

**Požadovaný assert contract:** nvplib vrátí 0 dávek. Nová relace: `isSuccess`, `validCount` 78, `unknownSizeCount` 18, `batches` 6.

**Meze:** Celkový počet záznamů ani jejich jednotky neověřuje. Vazba: [CALC-NOVOPEN-RECORD-VALIDITY](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity), [CALC-NOVOPEN-READ-COUNTERS](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters), [CALC-NOVOPEN-TRANSFER-END](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end).

<a id="symbol-4dc1a4c2e66bd3a0"></a>
#### 6. Potvrzení dávky záznamů počítá i záznamy bez velikosti

**ID:** `SYMBOL-4dc1a4c2e66bd3a0` · **Funkce:** `176–188` · **Anotace:** ř. 175 · **Původní název:** `confirmation_countsAllReceivedRecords_includingUnknownSize`

**Příprava:** Skript se dvěma záznamy bez velikosti v BATCH_1; plné čtení novou relací.

**Požadovaný assert contract:** Odeslaná zpráva `sent[7]` (podle komentáře osmá, potvrzení dávky 1) má hlavičku PRST, `u16` na posunu 8 B je 0x0201 (komentář: SCONFIRMED_EVENT_REPORT_CHOSEN) a na posunu 30 B je 18 (komentář: počet potvrzených záznamů).

**Meze:** Výsledek relace nekontroluje. Pořadí zpráv a význam posunů 8 a 30 B uvádí jen komentář; strukturu zprávy test jinak neověřuje. Vazba: [CALC-NOVOPEN-READ-COUNTERS](../../medicina/pero-nativni-dekodovani.md#calc-novopen-read-counters).

<a id="symbol-0123f7d0cc3f1769"></a>
#### 7. Žádost pera o ukončení během konfigurace dostane RLRE místo pádu

**ID:** `SYMBOL-0123f7d0cc3f1769` · **Funkce:** `193–211` · **Anotace:** ř. 192 · **Původní název:** `penReleaseRequestDuringConfig_isAnsweredWithRlre_insteadOfCrash`

**Příprava:** Lokální funkce `script` vrací jen AARQ a `NovoPenSession.RLRQ_NORMAL` ([`NovoPenSession.Companion`](../android/novopen-session.md#symbol-12b6111a1dc3e928)).

**Požadovaný assert contract:** nvplib vyhodí `ClassCastException`, jinak `fail`. Nová relace: `isSuccess` `false`, chyba je [`PenEndedException`](../android/novopen-session.md#symbol-b4993905ef579e06) s důvodem `RELEASED_BY_PEN`, hlavičky odeslaných zpráv jsou přesně AARE a RLRE, žádné záznamy.

**Meze:** Jiný typ výjimky z nvplib by `catch` nezachytil a případ by skončil chybou. Vazba: [CALC-NOVOPEN-TRANSFER-END](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end), [CALC-NOVOPEN-RELEASE](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release).

<a id="symbol-4b5711db301007a0"></a>
#### 8. Přerušení perem (ABRT) uprostřed přenosu skončí bez částečného importu a bez odpovědi

**ID:** `SYMBOL-4b5711db301007a0` · **Funkce:** `214–235` · **Anotace:** ř. 213 · **Původní název:** `penAbortDuringTransfer_endsCleanly_withoutPartialImport_andWithoutReply`

**Příprava:** Lokální funkce `script` nahradí BATCH_3 zprávou ABRT. Konstanta `sentBeforeAbort` = 9 (komentář: AARE až potvrzení dávky 2).

**Požadovaný assert contract:** nvplib vrátí úspěch s 36 dávkami. Nová relace: `isSuccess` `false`, `PenEndedException` s důvodem `ABORTED_BY_PEN`, žádné záznamy, přesně 9 odeslaných zpráv a poslední z nich PRST.

**Meze:** Komentář ř. 232 se odvolává na normu 11073-20601; test normu neověřuje, jen to, že po ABRT nepřibyla zpráva. Vazba: [CALC-NOVOPEN-TRANSFER-END](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end), [CALC-NOVOPEN-RELEASE](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release).

<a id="symbol-025022e3e3ffd032"></a>
#### 9. Chyba přenosu uprostřed čtení i tak odešle RLRQ právě jednou

**ID:** `SYMBOL-025022e3e3ffd032` · **Funkce:** `240–251` · **Anotace:** ř. 239 · **Původní název:** `transportErrorMidTransfer_stillSendsRlrqOnce`

**Příprava:** Falešné pero s `failAtTransceive` = 45 (komentář: uprostřed čtení dávek, po dávce 1).

**Požadovaný assert contract:** `isSuccess` `false`, `error` není `null`, `endReason` `ERROR`, žádné záznamy, `releaseSent` `true`, poslední zpráva RLRQ a RLRQ je mezi odeslanými zprávami právě jednou.

**Meze:** Že transceive č. 45 padne do přenosu dávek, uvádí jen komentář. `releaseConfirmed` nekontroluje. Vazba: [CALC-NOVOPEN-TRANSFER-END](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end), [CALC-NOVOPEN-RELEASE](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release).

<a id="symbol-04e0a14e9f210649"></a>
#### 10. Zrušení během přenosu uvolní spojení místo přerušení pole

**ID:** `SYMBOL-04e0a14e9f210649` · **Funkce:** `254–266` · **Anotace:** ř. 253 · **Původní název:** `cancel_duringTransfer_releasesInsteadOfCuttingTheField`

**Příprava:** Podmínka zrušení vrátí `true`, jakmile pero zaznamenalo aspoň 8 odeslaných zpráv (komentář: potvrzení dávky 1).

**Požadovaný assert contract:** `isSuccess` `false`, `PenEndedException` s důvodem `CANCELLED`, poslední zpráva RLRQ, `releaseConfirmed` `true`, žádné záznamy.

**Meze:** Počet zpráv po zrušení nekontroluje. Vazba: [CALC-NOVOPEN-TRANSFER-END](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end), [CALC-NOVOPEN-RELEASE](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release).

<a id="symbol-24c9d78b18dc4e36"></a>
#### 11. Chyba před asociací nic neodešle

**ID:** `SYMBOL-24c9d78b18dc4e36` · **Funkce:** `269–276` · **Anotace:** ř. 268 · **Původní název:** `beforeAssociation_errorDoesNotSendAnything`

**Příprava:** Falešné pero s `failAtTransceive` = 2.

**Požadovaný assert contract:** `isSuccess` `false`, pero nezaznamenalo žádnou zprávu, `releaseSent` `false` a fáze je `SELECT` ([`NovoPenSession.Phase`](../android/novopen-session.md#symbol-482a47e93f67cf3b)).

**Meze:** Typ chyby ani `endReason` nekontroluje. Vazba: [CALC-NOVOPEN-TRANSFER-END](../../medicina/pero-nativni-dekodovani.md#calc-novopen-transfer-end), [CALC-NOVOPEN-RELEASE](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release).

<a id="symbol-43a6cef6d8def127"></a>
#### 12. Do pera jdou jen čtecí a uvolňovací zprávy

**ID:** `SYMBOL-43a6cef6d8def127` · **Funkce:** `281–311` · **Anotace:** ř. 280 · **Původní název:** `neverSendsAnythingButReadingAndReleaseMessages`

**Příprava:** Tři pera: plné čtení, čtení s podmínkou zastavení vždy `true` a výpadek na transceive 45.

**Požadovaný assert contract:** Neprázdná odeslaná zpráva smí mít hlavičku AARE, RLRQ nebo RLRE, nebo PRST s volbou 0x0201 či 0x0103, nebo PRST s volbou 0x0107 a akcí 0x0C0D či 0x0C1C (komentáře: SEG_GET_INFO, SEG_TRIG_XFER). Jiná hodnota vede na `fail` nebo neúspěšnou aserci. Prázdné zprávy (vyzvednutí zprávy pera) přeskočí.

**Meze:** Seznam povolených hodnot je vlastní seznam testu. Cesty zrušení a ukončení perem ani zprávy nvplib nezahrnuje. Vazba: [CALC-NOVOPEN-RELEASE](../../medicina/pero-nativni-dekodovani.md#calc-novopen-release).

<a id="symbol-d969d8e0a0721147"></a>
#### 13. Platnost a jednotky jednoho záznamu pera

**ID:** `SYMBOL-d969d8e0a0721147` · **Funkce:** `314–322` · **Anotace:** ř. 313 · **Původní název:** `penRecord_validity`

**Příprava:** Přímo [`PenRecord`](../android/novopen-session.md#symbol-4eef7f27990175ec) s časem 0, surovými jednotkami a příznakem.

**Požadovaný assert contract:** Surová hodnota 0xFF000014 s příznakem 0x08000000 je platná a `units` = 2,0 U (tolerance 1e-9 U); 0xFF000005 dá 0,5 U; 0xFF00FFFF (neznámá velikost) je neplatná; příznak 0 dělá záznam neplatným. `exponentOk` je `true` pro 0xFF000014 a `false` pro 0x00000014.

**Meze:** Čas záznamu a jiné exponenty neověřuje. Vazba: [CALC-NOVOPEN-RECORD-VALIDITY](../../medicina/pero-nativni-dekodovani.md#calc-novopen-record-validity), [CALC-NOVOPEN-DOSE-UNITS](../../medicina/pero-nativni-dekodovani.md#calc-novopen-dose-units).

### Vlastní pomocné definice a registrace

<a id="symbol-08e96694ab9981e9"></a>
#### `NovoPenSessionTest`

**ID:** `SYMBOL-08e96694ab9981e9` · **Umístění:** `22–323` · **KDoc:** ř. 13–21 · **Zmrazený rozsah inventáře:** `12–323` (jen historie) · **Role:** registrační kořen

JUnit třída je jednotka sběru: testy nesou anotaci `@Test` z `org.junit.Test` a spouští je Gradle úloha `testDebugUnitTest` (příkaz v KDoc ř. 20; konfigurace Gradle se nečetla). Deklaruje soukromé konstanty hlaviček zpráv `rlrq` 0xE400, `rlre` 0xE500, `aare` 0xE300 a `prst` 0xE700, pomocnou metodu `nvplibBaseline` a 13 testů. Komentáře oddílů (ř. 34, 74, 131, 190, 237, 278) dělí testy na plné čtení, inkrementální čtení, dávky neznámé velikosti, ukončení ze strany pera, chybu a zrušení a zákaz zápisu do pera. KDoc ř. 17–18 uvádí, že každý test „dnes spadne → po opravě projde“ porovnává i původní nvplib; přes `nvplibBaseline` ji volá 6 z 13 testů.

<a id="symbol-1102e96b9755665e"></a>
#### `NovoPenSessionTest.nvplibBaseline`

**ID:** `SYMBOL-1102e96b9755665e` · **Umístění:** `29–32` · **Zmrazený rozsah inventáře:** `28–31` (jen historie) · **Role:** pomocná definice · **Vlastník:** [`NovoPenSessionTest`](#symbol-08e96694ab9981e9)

Soukromá metoda třídy: přehraje stejné falešné pero původní knihovnou (`NvpController(pen).dataRead(stop)`) a vrátí `PenResult`. Výchozí podmínka zastavení je lambda, která vrací `false` (číst vše). Plán N5 ji vedl jako test case, anotaci `@Test` ale nemá, proto je zde pomocnou definicí. Kód knihovny nvplib (`NvpController`, `PenResult`) se nečetl; test ho volá jako knihovnu. Použití: 6 z 13 případů modulu ([`NovoPenSessionTest.fullRead_sameDosesAsNvplib_andAnswersPenReleaseWithRlre`](#symbol-e6f379439862581c), [`NovoPenSessionTest.incrementalRead_stopsAtWatermark_withRlrq_andNoMoreNfcExchangesThanBefore`](#symbol-b56f6060214f55df), [`NovoPenSessionTest.unknownSizeRecords_areReturned_notDropped_andNotCountedAsDoses`](#symbol-e28f9ac2ef1e2734), [`NovoPenSessionTest.batchWithOnlyUnknownSizeRecords_doesNotEndTransferEarly`](#symbol-f40884a609eef6ae), [`NovoPenSessionTest.penReleaseRequestDuringConfig_isAnsweredWithRlre_insteadOfCrash`](#symbol-0123f7d0cc3f1769), [`NovoPenSessionTest.penAbortDuringTransfer_endsCleanly_withoutPartialImport_andWithoutReply`](#symbol-4b5711db301007a0)).

<a id="symbol-e71b5f0b8ab93c36"></a>
#### `NovoPenSessionTest.batchWithOnlyUnknownSizeRecords_doesNotEndTransferEarly.script`

**ID:** `SYMBOL-e71b5f0b8ab93c36` · **Umístění:** `159–161` · **Role:** pomocná definice · **Vlastník:** [`NovoPenSessionTest.batchWithOnlyUnknownSizeRecords_doesNotEndTransferEarly`](#symbol-f40884a609eef6ae)

Lokální funkce případu: vrátí nový skript, v němž je dávka BATCH_1 nahrazena kopií se záznamy 0 až 17 „bez velikosti“ (celá první dávka záznamů). Použití: uvnitř vlastníka na ř. 163, 167.

<a id="symbol-9c09284c054a129f"></a>
#### `NovoPenSessionTest.penReleaseRequestDuringConfig_isAnsweredWithRlre_insteadOfCrash.script`

**ID:** `SYMBOL-9c09284c054a129f` · **Umístění:** `194` · **Zmrazený rozsah inventáře:** `194–199` (jen historie) · **Role:** pomocná definice · **Vlastník:** [`NovoPenSessionTest.penReleaseRequestDuringConfig_isAnsweredWithRlre_insteadOfCrash`](#symbol-0123f7d0cc3f1769)

Lokální funkce případu: vrátí nový skript jen se dvěma zprávami pera, AARQ a `NovoPenSession.RLRQ_NORMAL` (pero hned po asociaci žádá ukončení). Použití: uvnitř vlastníka na ř. 197, 203.

<a id="symbol-3dc146c807a6be70"></a>
#### `NovoPenSessionTest.penAbortDuringTransfer_endsCleanly_withoutPartialImport_andWithoutReply.script`

**ID:** `SYMBOL-3dc146c807a6be70` · **Umístění:** `215–217` · **Role:** pomocná definice · **Vlastník:** [`NovoPenSessionTest.penAbortDuringTransfer_endsCleanly_withoutPartialImport_andWithoutReply`](#symbol-4b5711db301007a0)

Lokální funkce případu: vrátí nový skript, v němž je dávka BATCH_3 nahrazena šestibajtovou zprávou ABRT (začíná 0xE6). Použití: uvnitř vlastníka na ř. 220, 223.

## Modul 4: `insulin_cartridge_debt_test.dart`

**Zdroj:** `mobile/test/core/services/insulin_cartridge_debt_test.dart`

Mobilní testy odečtu náplně pera po NFC skenu s „dluhem“ neodečtených jednotek (AUD7-013, komentář ř. 1–14: nesmí se odečíst dvakrát ani ztratit). Testovaná služba je [`InsulinCartridgeService`](../mobile/napln-a-jehla-jadro.md#symbol-a500064c1f698150). Příprava `setUp` nahrazuje úložiště stavovými proměnnými `pens`, `debts` a `storageBroken`, aby test viděl dopad, ne jen volání atrapy. Atrapu nastavení vytváří `createMockUserSettingsService()` z `mobile/test/helpers/mock_user_settings_service.dart`; ten soubor je mimo dávku a nečetl se. Popis přípravy vychází jen ze stubů v tomto modulu. Náplň, zůstatek a dluh jsou v jednotkách inzulinu U. Pevné hodnoty modulu: sériové číslo `PEN-SERIAL-1` a výměna náplně 1. 1. 2026.

### Dohledatelné test cases

<a id="symbol-0342d2536a8be817"></a>
#### 1. Úspěšný odečet sníží náplň a nevyrobí dluh

**ID:** `SYMBOL-0342d2536a8be817` · **Callback:** `87–98` · **Původní název:** `úspěšný odečet sníží náplň a nevyrobí dluh`

**Příprava:** Výchozí pero ze `setUp` (zbývá 100 U); [`InsulinCartridgeService.applyNfcDeductWithDebt`](../mobile/napln-a-jehla-jadro.md#symbol-2b1bbfd46b36556f) s dávkami 6 U v 8:10 a 4 U v 8:20 dne 2. 1. 2026.

**Požadovaný assert contract:** Výsledek [`CartridgeDeductOutcome`](../mobile/napln-a-jehla-jadro.md#symbol-433a75b0089842c2) `applied`, `debtSettled` `true`, `deductedUnits` 10 U; zbývá 90 U; mapa dluhů prázdná.

**Meze:** Vazba: [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting), [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="symbol-dedc525c40eebb3c"></a>
#### 2. Chyba úložiště: náplň beze změny, dluh se uloží

**ID:** `SYMBOL-dedc525c40eebb3c` · **Callback:** `100–112` · **Původní název:** `CHYBA úložiště → náplň beze změny, dluh se uloží`

**Příprava:** `storageBroken` = `true` (zápis konfigurace per vyhodí výjimku); dávka 8 U.

**Požadovaný assert contract:** `outcome` `failed`, `debtSettled` `false`; zbývá 100 U (důvod: zápis selhal); dluh pera je 8 U (důvod: jednotky nesmí zmizet).

**Meze:** Zápis dluhu atrapa nezablokuje; výpadek zasahuje jen konfiguraci per. Vazba: [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting), [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="symbol-064e70da5f17c1f8"></a>
#### 3. Regrese AUD7-013: nenalezené pero dluh nevynuluje

**ID:** `SYMBOL-064e70da5f17c1f8` · **Callback:** `115–131` (volání na ř. 114) · **Původní název:** `REGRESE AUD7-013: pero se nenašlo → dluh se NESMÍ vynulovat`

**Příprava:** Dluh 5 U z minulého skenu, seznam per prázdný (pero zmizelo z konfigurace); dávka 7 U.

**Požadovaný assert contract:** `outcome` `penNotFound`, `debtSettled` `false`; dluh je 12 U (důvod: starý dluh 5 U + neodečtený sken 7 U).

**Meze:** Vazba: [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="symbol-4019729c03c332c3"></a>
#### 4. Dluh z minula se doočte při příštím úspěšném skenu

**ID:** `SYMBOL-4019729c03c332c3` · **Callback:** `133–145` · **Původní název:** `dluh z minula se doočte při příštím ÚSPĚŠNÉM skenu`

**Příprava:** Dluh 8 U; dávka 10 U.

**Požadovaný assert contract:** `outcome` `applied`, `deductedUnits` 18 U, zbývá 82 U, mapa dluhů prázdná (důvod: dluh byl doočten).

**Meze:** Vazba: [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting), [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="symbol-98f202584efd3cbe"></a>
#### 5. Dluh se odečte i při skenu bez nových dávek

**ID:** `SYMBOL-98f202584efd3cbe` · **Callback:** `147–158` · **Původní název:** `dluh přežije i sken bez nových dávek`

**Příprava:** Dluh 4 U; prázdný seznam vložených dávek.

**Požadovaný assert contract:** `outcome` `applied`, zbývá 96 U, mapa dluhů prázdná.

**Meze:** Název mluví o tom, že dluh „přežije“ sken bez nových dávek; aserce ověřují, že se při něm dluh odečetl a vynuloval. Vazba: [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting), [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="symbol-d36b99ba0978c1fb"></a>
#### 6. Chyba a opakovaný sken odečtou jednotky právě jednou

**ID:** `SYMBOL-d36b99ba0978c1fb` · **Callback:** `162–189` · **Původní název:** `chyba + opakovaný sken odečte jednotky právě JEDNOU`

**Příprava:** Tři skeny: dávka 9 U při výpadku úložiště, potom prázdný seznam bez výpadku a znovu prázdný seznam.

**Požadovaný assert contract:** Po 1. skenu dluh 9 U a zbývá 100 U; po 2. skenu zbývá 91 U a dluhy jsou prázdné; po 3. skenu zbývá stále 91 U (zpráva aserce: dvojí odečet téže dávky) a dluhy jsou prázdné.

**Meze:** Duplicitní dávku v DB test nesimuluje: podle komentáře duplikát nepřijde v `insertedDoses`, test proto posílá prázdný seznam. Atrapu DAO test nijak nenastavuje ani neověřuje. Vazba: [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting), [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="symbol-a401a75757ec0cf1"></a>
#### 7. Opakovaný sken bez nových dávek a bez dluhu nic neodečte

**ID:** `SYMBOL-a401a75757ec0cf1` · **Callback:** `191–201` · **Původní název:** `re-sken bez nových dávek a bez dluhu neodečte nic`

**Příprava:** Výchozí stav, prázdný seznam dávek.

**Požadovaný assert contract:** `outcome` `nothingToDeduct`, `debtSettled` `true`, zbývá 100 U a `setPenConfigs` se nikdy nevolal.

**Meze:** Vazba: [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting).

<a id="symbol-474dba48ca2a33ff"></a>
#### 8. Dávka před výměnou náplně se neodečte a dluh nevznikne

**ID:** `SYMBOL-474dba48ca2a33ff` · **Callback:** `203–213` · **Původní název:** `dávky před výměnou náplně se neodečtou a dluh nevznikne`

**Příprava:** Dávka 12 U s časem 30. 12. 2025, tedy před výměnou náplně 1. 1. 2026.

**Požadovaný assert contract:** `outcome` `nothingToDeduct`, `debtSettled` `true`, zbývá 100 U, mapa dluhů prázdná.

**Meze:** Vazba: [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting), [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="symbol-e529e01c847b81a3"></a>
#### 9. Dluh se stropuje na jednu plnou náplň

**ID:** `SYMBOL-e529e01c847b81a3` · **Callback:** `215–225` · **Původní název:** `dluh se stropuje na jednu plnou náplň`

**Příprava:** Dluh rovný `InsulinCartridgeService.maxPendingDeductU`, výpadek úložiště a dávka 20 U.

**Požadovaný assert contract:** Dluh po skenu se rovná `maxPendingDeductU`.

**Meze:** Test pracuje s konstantou, ne s číslem; podle reference [Evidence náplně a jehly](../../technika/napln-a-jehla-jadro.md) je `maxPendingDeductU` 300 U. Výsledek volání nekontroluje. Vazba: [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="symbol-4ed180d89b39a4c0"></a>
#### 10. Výměna náplně zahodí dluh staré náplně

**ID:** `SYMBOL-4ed180d89b39a4c0` · **Callback:** `227–238` · **Původní název:** `výměna náplně zahodí dluh staré náplně`

**Příprava:** Dluh 15 U; [`InsulinCartridgeService.changeCartridge`](../mobile/napln-a-jehla-jadro.md#symbol-284a3820d5fb0a0c) se sériovým číslem a plnou náplní 300 U.

**Požadovaný assert contract:** Zbývá 300 U; mapa dluhů prázdná (důvod: dluh patřil staré náplni).

**Meze:** Vazba: [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting), [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

<a id="symbol-86ace182a22659c2"></a>
#### 11. Vypnuté hlídání vrací trackingOff

**ID:** `SYMBOL-86ace182a22659c2` · **Callback:** `242–261` · **Původní název:** `vypnuté hlídání = trackingOff (a dluh smí zaniknout)`

**Příprava:** Seznam per nahrazen perem se zůstatkem 100 U bez nastavení `trackingEnabled` a bez plné náplně; [`InsulinCartridgeService.onNfcDosesImported`](../mobile/napln-a-jehla-jadro.md#symbol-bdf55ec370501a34) s dávkou 5 U.

**Požadovaný assert contract:** `outcome` `trackingOff`, `debtSettled` `true`, `pen` je `null`.

**Meze:** Že je hlídání bez parametru vypnuté, test předpokládá z výchozí hodnoty konstruktoru `PenConfig`, který se nečetl. Zánik dluhu ze závorky názvu neověřuje, dluh se nenastavuje. Vazba: [CALC-CARTRIDGE-ACCOUNTING](../../technika/napln-a-jehla-jadro.md#calc-cartridge-accounting).

<a id="symbol-f8cf374e412b223a"></a>
#### 12. Prázdné sériové číslo vrací penNotFound, nikdy „vyřízeno“

**ID:** `SYMBOL-f8cf374e412b223a` · **Callback:** `263–271` · **Původní název:** `prázdné sérium = penNotFound (nikdy „vyřízeno")`

**Příprava:** `onNfcDosesImported` s prázdným sériovým číslem a dávkou 5 U.

**Požadovaný assert contract:** `outcome` `penNotFound`, `debtSettled` `false`.

**Meze:** Stav náplně ani dluhu nekontroluje. Vazba: [CALC-CARTRIDGE-DEBT-STATE](../../technika/napln-a-jehla-jadro.md#calc-cartridge-debt-state).

### Vlastní pomocné definice a registrace

<a id="symbol-5bb85278ac337ea4"></a>
#### `_MockInsulinDoseDao`

**ID:** `SYMBOL-5bb85278ac337ea4` · **Umístění:** `24` · **Role:** pomocná definice

Atrapa `InsulinDoseDao` (mocktail `Mock`) bez stubů. Předává se službě v `setUp`; žádný případ na ní nic nenastavuje ani neověřuje. Použití: v definici [`main.@setUp:1`](#symbol-cb4db6db2936e35c).

<a id="symbol-1a51f111037761de"></a>
#### `main`

**ID:** `SYMBOL-1a51f111037761de` · **Umístění:** `26–273` · **Role:** registrační kořen

Lokální `void main()`. Deklaruje konstantu `serial` (`PEN-SERIAL-1`), datum výměny náplně `changedAt` (1. 1. 2026), proměnné `settings`, `service` a stavové úložiště `pens`, `debts` a `storageBroken`, lokální funkce `remaining` a `dose`, jeden `setUp` a tři skupiny.

<a id="symbol-1f82ddd08c952532"></a>
#### `main.remaining`

**ID:** `SYMBOL-1f82ddd08c952532` · **Umístění:** `38–39` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-1a51f111037761de)

Lokální funkce `main`: vrátí `cartridgeRemainingU` (U) pera se sériovým číslem `serial` z místního seznamu `pens`. Když pero chybí, `firstWhere` vyhodí `StateError`. Použití: 8 z 12 případů modulu ([`main.@group:1.@test:1`](#symbol-0342d2536a8be817), [`main.@group:1.@test:2`](#symbol-dedc525c40eebb3c), [`main.@group:1.@test:4`](#symbol-4019729c03c332c3), [`main.@group:1.@test:5`](#symbol-98f202584efd3cbe), [`main.@group:2.@test:1`](#symbol-d36b99ba0978c1fb), [`main.@group:2.@test:2`](#symbol-a401a75757ec0cf1), [`main.@group:2.@test:3`](#symbol-474dba48ca2a33ff), [`main.@group:2.@test:5`](#symbol-4ed180d89b39a4c0)).

<a id="symbol-9a4632b37339de7d"></a>
#### `main.dose`

**ID:** `SYMBOL-9a4632b37339de7d` · **Umístění:** `41–42` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-1a51f111037761de)

Lokální funkce `main`: vytvoří záznam dávky `(amount: u, timestamp: 2. 1. 2026 8:mm)`; vstup `u` je v U, minuta `minute` má výchozí hodnotu 10. Použití: 8 z 12 případů modulu ([`main.@group:1.@test:1`](#symbol-0342d2536a8be817), [`main.@group:1.@test:2`](#symbol-dedc525c40eebb3c), [`main.@group:1.@test:3`](#symbol-064e70da5f17c1f8), [`main.@group:1.@test:4`](#symbol-4019729c03c332c3), [`main.@group:2.@test:1`](#symbol-d36b99ba0978c1fb), [`main.@group:2.@test:4`](#symbol-e529e01c847b81a3), [`main.@group:3.@test:1`](#symbol-86ace182a22659c2), [`main.@group:3.@test:2`](#symbol-f8cf374e412b223a)).

<a id="symbol-cb4db6db2936e35c"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-cb4db6db2936e35c` · **Umístění:** `44–84` · **Role:** registrační kořen

Před každým případem vytvoří novou atrapu nastavení, nastaví `storageBroken` na `false`, vyprázdní `debts` a založí jedno pero `serial` s názvem „Pero“, typem `rapid`, plnou náplní 300 U, zůstatkem 100 U, výměnou `changedAt` a zapnutým hlídáním. Stubuje čtyři metody nastavení (vnořené callbacky níže) a vytvoří [`InsulinCartridgeService`](../mobile/napln-a-jehla-jadro.md#symbol-a500064c1f698150) s atrapou `_MockInsulinDoseDao`.

<a id="symbol-6e53bcd3f9d82387"></a>
#### `main.@group:1`

**ID:** `SYMBOL-6e53bcd3f9d82387` · **Umístění:** `86–159` · **Role:** registrační kořen

Registruje skupinu `applyNfcDeductWithDebt — směr „neztratit"` s pěti případy.

<a id="symbol-2e14f0068dad645a"></a>
#### `main.@group:2`

**ID:** `SYMBOL-2e14f0068dad645a` · **Umístění:** `161–239` · **Role:** registrační kořen

Registruje skupinu `applyNfcDeductWithDebt — směr „neodečíst dvakrát"` s pěti případy.

<a id="symbol-850bd76bfc06232a"></a>
#### `main.@group:3`

**ID:** `SYMBOL-850bd76bfc06232a` · **Umístění:** `241–272` · **Role:** registrační kořen

Registruje skupinu „onNfcDosesImported — rozlišení výsledků“ se dvěma případy.

## Modul 5: `prah_po_jidle_pres_app_settings_2026_09_25_test.dart`

**Zdroj:** `mobile/test/core/services/prah_po_jidle_pres_app_settings_2026_09_25_test.dart`

Mobilní testy opakovaného odeslání neodeslaného prahu kontroly po jídle přes [`AppSettingsSyncService.push`](../mobile/obnova-nastaveni.md#symbol-cffbcb11e2a8d382) (docstring třídy `_MockDio`, ř. 10–19: V1-E / M47 → V1-Z, 25. 9. 2026). Práh je v mmol/l; scénář docstringu mění 10,0 na 7,5 mmol/l. `main` volá `TestWidgetsFlutterBinding.ensureInitialized()`. Síť zastupuje atrapa `Dio`; žádné HTTP se neprovádí.

### Dohledatelné test cases

<a id="symbol-71738b9dd55b40a5"></a>
#### 1. Neodeslaný práh 7,5 mmol/l push pošle na profil a shodí příznak

**ID:** `SYMBOL-71738b9dd55b40a5` · **Callback:** `59–80` (volání na ř. 58) · **Původní název:** `neodeslaný práh 7,5 → push ho pošle na /api/v1/profile a shodí příznak`

**Příprava:** `odlozenyPush` s prahem 7,5 mmol/l a příznakem „čeká“; [`AppSettingsSyncService.push`](../mobile/obnova-nastaveni.md#symbol-cffbcb11e2a8d382) s `force: true`.

**Požadovaný assert contract:** PUT `/api/v1/profile` s tělem `post_meal_threshold` 7.5 (mmol/l) proběhne právě jednou; [`UserSettingsService.isPostMealThresholdPending`](../mobile/mistni-nastaveni.md#symbol-3a74094de1bfe519) vrátí `false`; PUT `/api/v1/app-settings` se nevolá.

**Meze:** Komentář ř. 67–68 popisuje stav před V1-Z. Odložení blobu dokládá jen to, že PUT na `/api/v1/app-settings` neproběhl. Vazba: [CALC-POSTMEAL-PENDING-RESOLUTION](../../technika/mistni-nastaveni.md).

<a id="symbol-37e8cfc475a5ae59"></a>
#### 2. Bez příznaku „čeká“ se na profil nic neposílá

**ID:** `SYMBOL-37e8cfc475a5ae59` · **Callback:** `82–90` · **Původní název:** `bez příznaku „čeká" se na profil NIC neposílá`

**Příprava:** `odlozenyPush` s prahem 7,5 mmol/l bez příznaku; push s `force: true`.

**Požadovaný assert contract:** Žádný PUT na žádnou cestu.

**Meze:** Vazba: [CALC-POSTMEAL-PENDING-RESOLUTION](../../technika/mistni-nastaveni.md).

<a id="symbol-7824233595614b71"></a>
#### 3. Selhaný PUT prahu nechá příznak a push nespadne

**ID:** `SYMBOL-7824233595614b71` · **Callback:** `93–111` (volání na ř. 92) · **Původní název:** `PUT prahu selže → příznak zůstane (retry příště), push nespadne`

**Příprava:** Stub PUT `/api/v1/profile` vyhodí `DioException` typu `connectionTimeout`; `odlozenyPush` s prahem 7,5 mmol/l a příznakem; push s `force: true`.

**Požadovaný assert contract:** Push doběhne bez výjimky; příznak „čeká“ zůstane `true`; místní práh je 7,5 mmol/l.

**Meze:** Další pokus o odeslání (retry) test nespouští. Vazba: [CALC-POSTMEAL-PENDING-RESOLUTION](../../technika/mistni-nastaveni.md).

### Vlastní pomocné definice a registrace

<a id="symbol-8d7940ffe8ce2f91"></a>
#### `_MockDio`

**ID:** `SYMBOL-8d7940ffe8ce2f91` · **Umístění:** `10–20` · **Definice:** ř. 20 (rozsah začíná komentářem nebo anotací na ř. 10–19) · **Role:** pomocná definice

Atrapa `Dio` (mocktail). Před definicí na ř. 20 je dokumentační komentář modulu (ř. 10–19), který rozsah registru zahrnuje; popisuje situaci V1-E / M47 a příkaz spuštění. Použití: v definici [`main.@setUp:1`](#symbol-df39839ca0da1fb7).

<a id="symbol-146b8892df363cf3"></a>
#### `_MockUserSettings`

**ID:** `SYMBOL-146b8892df363cf3` · **Umístění:** `22` · **Role:** pomocná definice

Atrapa `UserSettingsService` bez stubů; předává se [`AppSettingsSyncService`](../mobile/obnova-nastaveni.md#symbol-ebc7a07c6fef831d) v `setUp`. Použití: v definici [`main.@setUp:1`](#symbol-df39839ca0da1fb7).

<a id="symbol-f4b8e86a77fc43a8"></a>
#### `main`

**ID:** `SYMBOL-f4b8e86a77fc43a8` · **Umístění:** `24–112` · **Role:** registrační kořen

Lokální `void main()`. Zavolá `TestWidgetsFlutterBinding.ensureInitialized()`, deklaruje `dio` a `service`, registruje jeden `setUp`, lokální funkci `odlozenyPush` a tři případy na nejvyšší úrovni.

<a id="symbol-df39839ca0da1fb7"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-df39839ca0da1fb7` · **Umístění:** `30–40` · **Role:** registrační kořen

Před každým případem vytvoří novou atrapu `Dio`, službu [`AppSettingsSyncService`](../mobile/obnova-nastaveni.md#symbol-ebc7a07c6fef831d) s atrapou nastavení a stub, který na libovolný PUT vrátí odpověď se stavem 200.

<a id="symbol-389556819896b63a"></a>
#### `main.odlozenyPush`

**ID:** `SYMBOL-389556819896b63a` · **Umístění:** `45–56` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-f4b8e86a77fc43a8)

Nastaví mock `SharedPreferences` s výchozím prahem rychlého poklesu (`PrefKeys.defaultRapidFallThreshold`) a s mapou `extra`, zavolá [`AppSettingsSyncService.markSeededDefault`](../mobile/obnova-nastaveni.md#symbol-22b3985b2503c268) pro tento klíč a vrátí preference. Docstring (ř. 42–44): push se tím odloží, blob `/app-settings` neodejde a `_buildSettingsMap` se nevolá; test tak hlídá jen cestu prahu. Použití: 3 z 3 případů modulu ([`main.@test:1`](#symbol-71738b9dd55b40a5), [`main.@test:2`](#symbol-37e8cfc475a5ae59), [`main.@test:3`](#symbol-7824233595614b71)).

## Modul 6: `pripominka_davky_vraceni_opr1_2026_10_02_test.dart`

**Zdroj:** `mobile/test/core/services/pripominka_davky_vraceni_opr1_2026_10_02_test.dart`

Mobilní testy OPR-1 bod 2: smazání nebo oprava dávky, která zrušila dnešní připomínku, zrušení vrátí (docstring `main`, ř. 10–20). Modelová situace: připomínka bazálu 10 U ve 22:00, omylem zapsaná dávka 10 U ve 21:00 a její smazání ve 21:10 dne 2. 10. 2026. `main` volá `TestWidgetsFlutterBinding.ensureInitialized()` a deklaruje `s` (ID primárního budíku `InsulinDoseReminderService.notifId`, hodnota se nečetla), `pripominka` (2. 10. 2026 22:00), `zitra` (3. 10. 2026 22:00), `v2100` a `v2110`. Atrapa budíků [`_FakeGateway`](#symbol-5f2f8c924918f381) je definovaná za `main`. Skupina 2 používá skutečnou databázi Drift v paměti.

### Dohledatelné test cases

<a id="symbol-ca7cf119b3b2cb79"></a>
#### 1. Smazání dávky ve 21:10 vrátí zrušení a budík dnes ve 22:00

**ID:** `SYMBOL-ca7cf119b3b2cb79` · **Callback:** `74–103` (volání na ř. 73) · **Původní název:** `připomínka 22:00, zápis 10 U ve 21:00, smazání ve 21:10 ⇒ klíč pryč a budík dnes 22:00_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U ve 21:00 s identitou `k1` přes `zapis`.

**Požadovaný assert contract:** `zapis` vrátí `true` a primární budík míří na 3. 10. 2026 22:00. [`poZmeneDavky`](../mobile/denni-pripominka-stav.md#symbol-526e0182bfd0b75a) (identita `k1`, původně 21:00 a 10 U, dnešní dávky prázdné, `now` 21:10) vrátí [`VysledekZmenyDavky`](../mobile/denni-pripominka-stav.md#symbol-2a4641d6ac368a9b) `vraceno`; klíč `kZrusenoDnes` je `null`; [`dnesniZrusena`](../mobile/denni-pripominka-plan.md#symbol-2e9a8fe6297c78c7) je `false`; primární budík zase míří na 2. 10. 2026 22:00 a [`nextFireAt`](../mobile/denni-pripominka-plan.md#symbol-b7efa4e4d5a07903) vrátí 2. 10. 2026 22:00.

**Meze:** Řádek na Přehledu (důvod aserce) se zde nevykresluje. Vazba: [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-LOCAL-PLAN](../../technika/denni-pripominka-plan.md).

<a id="symbol-8b96c1f78b4e4b1c"></a>
#### 2. Oprava času dávky na 17:00 (mimo okno) vrátí zrušení

**ID:** `SYMBOL-8b96c1f78b4e4b1c` · **Callback:** `106–127` (volání na ř. 105) · **Původní název:** `oprava času dávky 21:00 → 17:00 (mimo okno) ⇒ zrušení vráceno_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U ve 21:00 (`k1`); dnešní dávky po opravě obsahují `k1` v 17:00.

**Požadovaný assert contract:** `poZmeneDavky` vrátí `vraceno`; klíč `kZrusenoDnes` je `null`; primární budík míří na 2. 10. 2026 22:00.

**Meze:** Vazba: [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-9c67415aaaad7bc1"></a>
#### 3. Oprava typu dávky z long na rapid vrátí zrušení

**ID:** `SYMBOL-9c67415aaaad7bc1` · **Callback:** `130–149` (volání na ř. 129) · **Původní název:** `oprava typu dávky long → rapid ⇒ zrušení vráceno_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U ve 21:00 (`k1`); dnešní dávky obsahují `k1` ve 21:00 s typem `rapid`.

**Požadovaný assert contract:** `poZmeneDavky` vrátí `vraceno`; primární budík míří na 2. 10. 2026 22:00.

**Meze:** Klíč `kZrusenoDnes` nekontroluje. Vazba: [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-f14905e9bbe21e80"></a>
#### 4. Dvě dávky v okně: smazání jedné převede zrušení na druhou

**ID:** `SYMBOL-f14905e9bbe21e80` · **Callback:** `152–183` (volání na ř. 151) · **Původní název:** `dvě dávky v okně, smazaná jen jedna ⇒ zrušení zůstane (převede se na tu druhou)_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis `k1` ve 21:00 a `k2` ve 21:30; po smazání `k1` zbývá `k2` ve 21:30; `now` 21:40.

**Požadovaný assert contract:** Druhý `zapis` vrátí `false` (zrušení už platí). `poZmeneDavky` vrátí `prevedeno`; [`dnesniZruseni`](../mobile/denni-pripominka-plan.md#symbol-ee7c085065e69e21) není `null`, má identitu `k2` a čas dávky 21:30; primární budík dál míří na 3. 10. 2026 22:00.

**Meze:** Vazba: [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-CANCEL-SNAPSHOT](../../technika/denni-pripominka-plan.md).

<a id="symbol-baf22f08dbd0cf8d"></a>
#### 5. Smazání jiné dávky, než která rušila, nic nezmění

**ID:** `SYMBOL-baf22f08dbd0cf8d` · **Callback:** `186–204` (volání na ř. 185) · **Původní název:** `smazání JINÉ dávky (ne té, která rušila) ⇒ nic_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis `k1` ve 21:00; změna dávky s identitou `jina`, dnešní dávky prázdné.

**Požadovaný assert contract:** `poZmeneDavky` vrátí `nic`; `dnesniZrusena` je `true`; primární budík míří na 3. 10. 2026 22:00.

**Meze:** Vazba: [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-CANCEL-SNAPSHOT](../../technika/denni-pripominka-plan.md).

<a id="symbol-3768506fa1a7ca14"></a>
#### 6. Po čase připomínky (22:10) se zrušení nevrací

**ID:** `SYMBOL-3768506fa1a7ca14` · **Callback:** `206–226` · **Původní název:** `po čase připomínky (22:10) ⇒ nic se nevrací_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis `k1` ve 21:00; smazání vyhodnocené v 22:10.

**Požadovaný assert contract:** `poZmeneDavky` vrátí `nic`; klíč `kZrusenoDnes` není `null`.

**Meze:** Budík nekontroluje. Vazba: [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md).

<a id="symbol-9ce976ab8df131a9"></a>
#### 7. Starý záznam zrušení bez identity se pozná podle času a jednotek

**ID:** `SYMBOL-9ce976ab8df131a9` · **Callback:** `229–276` (volání na ř. 228) · **Původní název:** `starý záznam bez id ⇒ pozná se podle času a jednotek_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; do `kZrusenoDnes` se ručně uloží [`ZruseniPripominky`](../mobile/denni-pripominka-plan.md#symbol-f2bb87d594e0900c) bez identity (den, čas 21:00, 10 U, 22:00, `long`) jako JSON.

**Požadovaný assert contract:** Uložený JSON neobsahuje klíč `"id"`. Změna s 4 U vrátí `nic`; změna s časem 21:00 + 400 ms a 10 U vrátí `vraceno` (komentář: databáze ukládá na sekundy); primární budík míří na 2. 10. 2026 22:00.

**Meze:** Podle reference [Denní připomínka: plán](../../technika/denni-pripominka-plan.md) je mezí shody rozdíl času pod 1 000 ms a jednotek pod 0,005 U; test hranice nezkouší, jen 400 ms a rozdíl 6 U. Vazba: [CALC-DOSE-REMINDER-CANCEL-SNAPSHOT](../../technika/denni-pripominka-plan.md), [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md).

<a id="symbol-f28fa0d4b8c3a9e0"></a>
#### 8. Bezpečný obal nehází při chybě čtení dávek

**ID:** `SYMBOL-f28fa0d4b8c3a9e0` · **Callback:** `279–296` (volání na ř. 278) · **Původní název:** `bezpečný obal nikdy nehází (chyba čtení dávek)_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis `k1` ve 21:00; [`poZmeneDavkyBezpecne`](../mobile/denni-pripominka-stav.md#symbol-183bd2ead404f72d) s funkcí čtení dávek, která vyhodí `StateError`.

**Požadovaný assert contract:** Volání skončí bez výjimky (`completes`); `dnesniZrusena` zůstane `true`.

**Meze:** Obal nedostává instanci preferencí; odkud ji bere, se zde nečetlo. Vazba: [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md).

<a id="symbol-9438ecea67367f53"></a>
#### 9. Ruční smazání dávky z historie (Drift) vrátí zrušení a budík dnes

**ID:** `SYMBOL-9438ecea67367f53` · **Callback:** `311–342` (volání na ř. 310) · **Původní název:** `ruční smazání dávky z historie ⇒ zrušení vráceno, budík dnes_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; v databázi v paměti dávka 10 U `long` „Pomalý“ ve 21:00 s UUID a idempotenčním klíčem `k1`, uživatel 1, zdroj `manual`; `zapis` `k1`; řádek se načte, označí jako smazaný (`markDeletedLocally`) a předá [`poZmeneDavkyRadkuBezpecne`](../mobile/denni-pripominka-stav.md#symbol-23603e9f9264f4d1) s `now` 21:10.

**Požadovaný assert contract:** `zapis` vrátí `true`; klíč `kZrusenoDnes` je `null`; primární budík míří na 2. 10. 2026 22:00.

**Meze:** Službě se předává řádek načtený před smazáním. Vazba: [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md).

<a id="symbol-b103231d98d2292f"></a>
#### 10. Mazání z historie s vrácením nehází a dávku smaže

**ID:** `SYMBOL-b103231d98d2292f` · **Callback:** `345–366` (volání na ř. 344) · **Původní název:** `smazatDavkuZHistorie s vrácením nehází a dávku smaže (dávka mimo dnešek)_2026_10_02`

**Příprava:** Dávka 10 U `long` s klíčem `k-stara` a časem `vcera` = skutečné hodiny zařízení − 2 dny; [`smazatDavkuZHistorie`](../mobile/denik-helpery.md#symbol-e0fb2b35712cd7c4) s DAO a načteným řádkem.

**Požadovaný assert contract:** Znovu načtený řádek má `isDeleted` `true` (důvod: smazání proběhlo).

**Meze:** Proměnná `vcera` („včera“) je v kódu `DateTime.now()` − 2 dny; název tedy kódu neodpovídá, platí kód (FIND-D3-1370). Název testu „mimo dnešek“ kódu odpovídá. Připomínka není zapnutá, návrat zrušení se neověřuje; jen to, že funkce nehází a dávku smaže. Závisí na skutečných hodinách. Vazba: [CALC-DOSE-REMINDER-EDIT-STATE](../../technika/denni-pripominka-stav.md).

### Vlastní pomocné definice a registrace

<a id="symbol-a0427e7884052bc9"></a>
#### `main`

**ID:** `SYMBOL-a0427e7884052bc9` · **Umístění:** `10–368` · **Definice:** ř. 21 (rozsah začíná komentářem nebo anotací na ř. 10–20) · **Role:** registrační kořen

Lokální `void main()` (definice na ř. 21 za docstringem ř. 10–20, který rozsah registru zahrnuje). Deklaruje konstanty a časy uvedené v úvodu modulu, jeden `setUp`, lokální funkce `zapnuta`, `zapis` a `davka` a dvě skupiny.

<a id="symbol-14fecf0534e26127"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-14fecf0534e26127` · **Umístění:** `30–33` · **Role:** registrační kořen

Před každým případem nastaví prázdné mock `SharedPreferences` a zavolá `SharedPreferences.resetStatic()`.

<a id="symbol-cfa30f38f9fef9f4"></a>
#### `main.zapnuta`

**ID:** `SYMBOL-cfa30f38f9fef9f4` · **Umístění:** `36–50` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-a0427e7884052bc9)

Zapne připomínku bazálu: `kEnabled` true, `kHour` 22, `kMinute` 0, `kUnits` 10 U, `kType` `long`. Nasadí budíky přes [`ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e) s časem 2. 10. 2026 18:00 a vlastním `expect` ověří, že primární budík míří na 2. 10. 2026 22:00. Vrátí preference. Selhání tohoto `expect` shodí volající případ. Použití: 9 z 10 případů modulu ([`main.@group:1.@test:1`](#symbol-ca7cf119b3b2cb79), [`main.@group:1.@test:2`](#symbol-8b96c1f78b4e4b1c), [`main.@group:1.@test:3`](#symbol-9c67415aaaad7bc1), [`main.@group:1.@test:4`](#symbol-f14905e9bbe21e80), [`main.@group:1.@test:5`](#symbol-baf22f08dbd0cf8d), [`main.@group:1.@test:6`](#symbol-3768506fa1a7ca14), [`main.@group:1.@test:7`](#symbol-9ce976ab8df131a9), [`main.@group:1.@test:8`](#symbol-f28fa0d4b8c3a9e0), [`main.@group:2.@test:1`](#symbol-9438ecea67367f53)).

<a id="symbol-1cbaff40288f2e7a"></a>
#### `main.zapis`

**ID:** `SYMBOL-1cbaff40288f2e7a` · **Umístění:** `53–67` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-a0427e7884052bc9)

Zavolá [`poUlozeniDavky`](../mobile/denni-pripominka-stav.md#symbol-d6c2fb0a301af4a5) pro bazál 10 U v čase `cas` s identitou `id`; `now` = `cas` + 1 min. Vrátí bool výsledek služby. Docstring (ř. 52) říká „zruší připomínku“; výsledek ale určuje pravidlo, druhá dávka v okně vrátí `false`. Použití: 8 z 10 případů modulu ([`main.@group:1.@test:1`](#symbol-ca7cf119b3b2cb79), [`main.@group:1.@test:2`](#symbol-8b96c1f78b4e4b1c), [`main.@group:1.@test:3`](#symbol-9c67415aaaad7bc1), [`main.@group:1.@test:4`](#symbol-f14905e9bbe21e80), [`main.@group:1.@test:5`](#symbol-baf22f08dbd0cf8d), [`main.@group:1.@test:6`](#symbol-3768506fa1a7ca14), [`main.@group:1.@test:8`](#symbol-f28fa0d4b8c3a9e0), [`main.@group:2.@test:1`](#symbol-9438ecea67367f53)).

<a id="symbol-f8ccd6307c7a7053"></a>
#### `main.davka`

**ID:** `SYMBOL-f8ccd6307c7a7053` · **Umístění:** `69–70` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-a0427e7884052bc9)

Vytvoří záznam `DavkaProPripominku` s identitou `id`, typem (výchozí `long`), perem `null`, časem `cas` a 10,0 U. Použití: 3 z 10 případů modulu ([`main.@group:1.@test:2`](#symbol-8b96c1f78b4e4b1c), [`main.@group:1.@test:3`](#symbol-9c67415aaaad7bc1), [`main.@group:1.@test:4`](#symbol-f14905e9bbe21e80)).

<a id="symbol-1ab6b27a935e7dba"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1ab6b27a935e7dba` · **Umístění:** `72–297` · **Role:** registrační kořen

Registruje skupinu „OPR-1 bod 2 — smazání / oprava dávky vrátí zrušení připomínky“ s osmi případy.

<a id="symbol-ecd6a3cc1401f569"></a>
#### `main.@group:2`

**ID:** `SYMBOL-ecd6a3cc1401f569` · **Umístění:** `299–367` · **Role:** registrační kořen

Registruje skupinu „OPR-1 bod 2 — skutečná cesta: smazání z historie (Drift)“ s proměnnou `db`, `setUp`, `tearDown` a dvěma případy.

<a id="symbol-d5905c37818d60b8"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-d5905c37818d60b8` · **Umístění:** `302–304` · **Role:** registrační kořen

Před každým případem skupiny otevře novou databázi `AppDatabase.forTesting(NativeDatabase.memory())` v paměti.

<a id="symbol-70a0abac1c1392ea"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-70a0abac1c1392ea` · **Umístění:** `306–308` · **Role:** registrační kořen

Po každém případu skupiny databázi zavře (`db.close()`).

<a id="symbol-5f2f8c924918f381"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-5f2f8c924918f381` · **Umístění:** `370–400` · **Role:** pomocná definice

Atrapa `NotificationGateway` bez pluginu a bez oznámení: seznamy `shown` a `cancelled` a mapa `scheduled` (ID budíku → čas). Použití: 9 z 10 případů modulu ([`main.@group:1.@test:1`](#symbol-ca7cf119b3b2cb79), [`main.@group:1.@test:2`](#symbol-8b96c1f78b4e4b1c), [`main.@group:1.@test:3`](#symbol-9c67415aaaad7bc1), [`main.@group:1.@test:4`](#symbol-f14905e9bbe21e80), [`main.@group:1.@test:5`](#symbol-baf22f08dbd0cf8d), [`main.@group:1.@test:6`](#symbol-3768506fa1a7ca14), [`main.@group:1.@test:7`](#symbol-9ce976ab8df131a9), [`main.@group:1.@test:8`](#symbol-f28fa0d4b8c3a9e0), [`main.@group:2.@test:1`](#symbol-9438ecea67367f53)); v definicích [`main.zapnuta`](#symbol-cfa30f38f9fef9f4), [`main.zapis`](#symbol-1cbaff40288f2e7a).

<a id="symbol-9a1604928b79b364"></a>
#### `_FakeGateway.new`

**ID:** `SYMBOL-9a1604928b79b364` · **Umístění:** `371` · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-5f2f8c924918f381)

Prázdný konstruktor; stav začíná prázdný. Použití: 9 z 10 případů modulu ([`main.@group:1.@test:1`](#symbol-ca7cf119b3b2cb79), [`main.@group:1.@test:2`](#symbol-8b96c1f78b4e4b1c), [`main.@group:1.@test:3`](#symbol-9c67415aaaad7bc1), [`main.@group:1.@test:4`](#symbol-f14905e9bbe21e80), [`main.@group:1.@test:5`](#symbol-baf22f08dbd0cf8d), [`main.@group:1.@test:6`](#symbol-3768506fa1a7ca14), [`main.@group:1.@test:7`](#symbol-9ce976ab8df131a9), [`main.@group:1.@test:8`](#symbol-f28fa0d4b8c3a9e0), [`main.@group:2.@test:1`](#symbol-9438ecea67367f53)).

<a id="symbol-c6d813e7a07c8aeb"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-c6d813e7a07c8aeb` · **Umístění:** `377–380` · **Definice:** ř. 378 (rozsah začíná komentářem nebo anotací na ř. 377) · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-5f2f8c924918f381)

Přepisuje `show`: připíše ID do `shown`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá testovaná služba přes rozhraní `NotificationGateway`.

<a id="symbol-6d5b31918ae208b9"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-6d5b31918ae208b9` · **Umístění:** `382–390` · **Definice:** ř. 383 (rozsah začíná komentářem nebo anotací na ř. 382) · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-5f2f8c924918f381)

Přepisuje `scheduleExact`: uloží čas `fireAt` pod ID do `scheduled` a vrátí `true`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá testovaná služba přes rozhraní `NotificationGateway`.

<a id="symbol-b1db6c82f2478f1e"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-b1db6c82f2478f1e` · **Umístění:** `392–396` · **Definice:** ř. 393 (rozsah začíná komentářem nebo anotací na ř. 392) · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-5f2f8c924918f381)

Přepisuje `cancel`: připíše ID do `cancelled` a odebere ho ze `scheduled`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá testovaná služba přes rozhraní `NotificationGateway`.

<a id="symbol-1a84929c9b498094"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-1a84929c9b498094` · **Umístění:** `398–399` · **Definice:** ř. 399 (rozsah začíná komentářem nebo anotací na ř. 398) · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-5f2f8c924918f381)

Přepisuje `pendingAlarmIds`: vrátí množinu klíčů `scheduled`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá testovaná služba přes rozhraní `NotificationGateway`.

## Modul 7: `pripominka_davky_zruseni_2026_10_02_test.dart`

**Zdroj:** `mobile/test/core/services/pripominka_davky_zruseni_2026_10_02_test.dart`

Mobilní testy B11: připomínka dávky inzulinu nemá vydat příkaz, když je dávka už zapsaná (docstring `main`, ř. 11–21: medicínský audit 2026-10, M-089). Modelová situace: bazál 10 U, připomínka ve 22:00 dne 2. 10. 2026. Pokrývá zrušení dnešního výskytu po zápisu dávky, text bez příkazu a řádek na hlavní obrazovce. `main` volá `TestWidgetsFlutterBinding.ensureInitialized()` a deklaruje `s` (ID primárního budíku), `pripominka` (2. 10. 2026 22:00) a `zitra` (3. 10. 2026 22:00). Atrapa [`_FakeGateway`](#symbol-dd68324fdec84c4b) tohoto modulu navíc umí odmítnout nasazení (`canSchedule`) a ukládá specifikace oznámení.

### Dohledatelné test cases

<a id="symbol-5f867130b34522a6"></a>
#### 1. Dávka long ve 21:30 zruší dnešní výskyt, zítřejší zůstane

**ID:** `SYMBOL-5f867130b34522a6` · **Callback:** `78–136` (volání na ř. 77) · **Původní název:** `dávka long 21:30 ⇒ dnešní výskyt zrušen, zítřejší nasazen (budík i smyčka mlčí)_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U ve 21:30. Potom [`BackgroundCgmService.checkDailyDoseReminderForTest`](../mobile/cgm-pripominky-a-kontroly.md#symbol-cfe13f92417b2c2b) ve 22:05, vyčištění budíků a značek nasazení a druhá kontrola 3. 10. 2026 ve 22:05 s atrapou, která nesmí nasazovat.

**Požadovaný assert contract:** `zapis` vrátí `true`. Primární budík míří na 3. 10. 2026 22:00, žádný budík na 2. 10. 22:00, celkem 7 budíků (důvod: týden dopředu od zítřka). [`nextFireAt`](../mobile/denni-pripominka-plan.md#symbol-b7efa4e4d5a07903) ve 21:40 vrátí zítřek a `dnesniZrusena` ve 21:40 je `true`. Kontrola ve 22:05 nic neukáže (`shown` prázdné). Dne 3. 10. ve 21:00 je `dnesniZrusena` `false` a po kontrole ve 22:05 je `kLastFiredDate` rovno dni 3. 10. 2026 (důvod: zítřejší připomínka přišla).

**Meze:** Doručení zítřejší připomínky dokládá jen zapsaný den posledního doručení; volání `show` druhé atrapy se nekontroluje. Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md), [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-DELIVERY-RECONCILE](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-LOCAL-PLAN](../../technika/denni-pripominka-plan.md).

<a id="symbol-1969e42d76b57c64"></a>
#### 2. Záznam zrušení nese den, čas a velikost dávky

**ID:** `SYMBOL-1969e42d76b57c64` · **Callback:** `138–152` · **Původní název:** `záznam zrušení nese den, čas a velikost dávky_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U ve 21:30.

**Požadovaný assert contract:** [`dnesniZruseni`](../mobile/denni-pripominka-plan.md#symbol-ee7c085065e69e21) ve 21:40 není `null`: den `2026-10-2`, čas dávky 21:30, 10 U, hodina 22, minuta 0.

**Meze:** Návratovou hodnotu zápisu, typ ani identitu v záznamu nekontroluje. Vazba: [CALC-DOSE-REMINDER-CANCEL-SNAPSHOT](../../technika/denni-pripominka-plan.md).

<a id="symbol-b054c782a7e330b7"></a>
#### 3. Dávka long v 18:30 (3,5 h před, mimo okno) nezruší

**ID:** `SYMBOL-b054c782a7e330b7` · **Callback:** `155–164` (volání na ř. 154) · **Původní název:** `dávka long 18:30 (3,5 h před, mimo okno) ⇒ nezrušeno_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U v 18:30.

**Požadovaný assert contract:** `zapis` vrátí `false`; primární budík míří na 2. 10. 2026 22:00; klíč `kZrusenoDnes` je `null`.

**Meze:** Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-5097b8babfa31228"></a>
#### 4. Hrana okna: 19:00 (přesně −3 h) ruší, 18:59 ne

**ID:** `SYMBOL-5097b8babfa31228` · **Callback:** `166–187` · **Původní název:** `hrana okna: 19:00 (přesně −3 h) ruší, 18:59 ne_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; přímé volání [`rusiDnesniPripominku`](../mobile/denni-pripominka-plan.md#symbol-ce722420552507dc) s typem `long`.

**Požadovaný assert contract:** Dávka 18:59 při `now` 19:00 vrátí `false`; dávka 19:00 při `now` 19:01 vrátí `true`.

**Meze:** Hranici zkouší po minutách, ne po sekundách. Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-5f9effb4f6bba68a"></a>
#### 5. Dávka rapid při připomínce long nezruší

**ID:** `SYMBOL-5f9effb4f6bba68a` · **Callback:** `190–203` (volání na ř. 189) · **Původní název:** `dávka rapid 21:00 při připomínce long ⇒ nezrušeno_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U ve 21:00 s typem `rapid`.

**Požadovaný assert contract:** `zapis` vrátí `false`; primární budík míří na 2. 10. 2026 22:00.

**Meze:** Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-eb63e81be41e765e"></a>
#### 6. Při nastaveném peru ruší jen stejné pero

**ID:** `SYMBOL-eb63e81be41e765e` · **Callback:** `206–234` (volání na ř. 205) · **Původní název:** `jiné pero při nastaveném peru ⇒ nezrušeno; stejné pero ⇒ zrušeno_2026_10_02`

**Příprava:** Připomínka 10 U ve 22:00 s perem `PERO-A`; zápisy ve 21:30 s perem `PERO-B`, ve 21:30 bez pera a ve 21:31 s perem `PERO-A`.

**Požadovaný assert contract:** Zápis s `PERO-B` vrátí `false`, zápis bez pera `false` (komentář: ruční zápis pero nemá) a primární budík míří na 2. 10. 2026 22:00. Zápis s `PERO-A` vrátí `true` a budík míří na 3. 10. 2026 22:00.

**Meze:** Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-52c4b881bb798134"></a>
#### 7. Dávka po čase připomínky (22:10) nic neruší

**ID:** `SYMBOL-52c4b881bb798134` · **Callback:** `237–250` (volání na ř. 236) · **Původní název:** `dávka po čase připomínky (22:10) ⇒ nic se neruší (dnešní už proběhla)_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis dávky z 22:10 vyhodnocený ve 22:12.

**Požadovaný assert contract:** `zapis` vrátí `false`; klíč `kZrusenoDnes` je `null`.

**Meze:** Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-bc3bd9503f9baede"></a>
#### 8. Dávka z 21:30 zapsaná až ve 22:30 nic neruší

**ID:** `SYMBOL-bc3bd9503f9baede` · **Callback:** `253–265` (volání na ř. 252) · **Původní název:** `dávka 21:30 zapsaná (synchronizovaná) až ve 22:30 ⇒ nic se neruší, připomínka už byla_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis dávky z 21:30 vyhodnocený ve 22:30 (komentář: synchronizovaná).

**Požadovaný assert contract:** `zapis` vrátí `false`.

**Meze:** Klíč ani budík nekontroluje. Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-4d5b958d5d805b7b"></a>
#### 9. Vypnutá připomínka nic neruší

**ID:** `SYMBOL-4d5b958d5d805b7b` · **Callback:** `267–275` · **Původní název:** `vypnutá připomínka ⇒ nic_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`, potom `kEnabled` = `false`; zápis 10 U ve 21:30.

**Požadovaný assert contract:** `zapis` vrátí `false`.

**Meze:** Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-e1daf4f91244d1d1"></a>
#### 10. Změna času připomínky po zrušení zneplatní záznam zrušení

**ID:** `SYMBOL-e1daf4f91244d1d1` · **Callback:** `278–290` (volání na ř. 277) · **Původní název:** `změna času připomínky po zrušení ⇒ zrušení neplatí (připomínka přijde)_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U ve 21:30, potom `kHour` = 23.

**Požadovaný assert contract:** `dnesniZrusena` ve 21:40 je `false`.

**Meze:** Že připomínka pak přijde (závorka názvu), test neověřuje; kontroluje jen platnost záznamu zrušení. Vazba: [CALC-DOSE-REMINDER-CANCEL-SNAPSHOT](../../technika/denni-pripominka-plan.md).

<a id="symbol-77a5188c4ed409f3"></a>
#### 11. Bez oprávnění k budíku se dnešní budík i tak zruší

**ID:** `SYMBOL-77a5188c4ed409f3` · **Callback:** `293–300` (volání na ř. 292) · **Původní název:** `budík na zítřek se nenasadil (bez oprávnění) ⇒ dnešní budík se i tak zruší_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`, potom `canSchedule` = `false`; zápis 10 U ve 21:30.

**Požadovaný assert contract:** `zapis` vrátí `true`; pod ID primárního budíku není nic nasazeno a ID je mezi zrušenými.

**Meze:** Vazba: [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md), [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-cebd147e137acd25"></a>
#### 12. Text připomínky bez „Aplikuj“; nová verze obsahu přenasadí sérii

**ID:** `SYMBOL-cebd147e137acd25` · **Callback:** `305–342` (volání na ř. 304) · **Původní název:** `text neobsahuje „Aplikuj", specVersion změněn ⇒ přenasazení_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; [`buildSpec`](../mobile/denni-pripominka-plan.md#symbol-4e78aa3a95cfd88b); potom se otisk [`contentFingerprint`](../mobile/denni-pripominka-plan.md#symbol-dbc5dd5808edccfb) přepíše na starou verzi `k34-bez-tlacitek-1` a [`ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e) se zavolá v 18:05.

**Požadovaný assert contract:** Titulek je `💉 Připomínka: 10 U pomalého inzulinu`; tělo se rovná vykajícímu dvouvětému textu z ř. 314–315; titulek ani tělo neobsahují „Aplikuj“; `specVersion` není `k34-bez-tlacitek-1`. Po novém nasazení je 7 uložených specifikací a žádné tělo neobsahuje „Aplikuj“.

**Meze:** Komentář ř. 310–311 (U4, 11. 10. 2026) popisuje změnu na vykání; test porovnává jen přesný text. Vazba: [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md), [CALC-DOSE-REMINDER-ARM-SERIES](../../technika/denni-pripominka-stav.md).

<a id="symbol-77db72d0ba279058"></a>
#### 13. Text pro rychlý inzulin a překlady en a sk

**ID:** `SYMBOL-77db72d0ba279058` · **Callback:** `344–364` · **Původní název:** `rychlý inzulin + překlady en / sk (B36)_2026_10_02`

**Příprava:** [`textPripominky`](../mobile/denni-pripominka-plan.md#symbol-6e97f98ef7bc0918) pro 7,5 U `rapid`, 7,5 U `long` anglicky a 10 U `long` slovensky.

**Požadovaný assert contract:** Titulky: `💉 Připomínka: 7,5 U rychlého inzulinu`, `💉 Reminder: 7.5 U of long-acting insulin` a `💉 Pripomienka: 10 U pomalého inzulínu`. Anglické tělo obsahuje `do not inject anything more`, slovenské `nič ďalšie nepichaj`.

**Meze:** Celá těla překladů nekontroluje, jen uvedené části. Vazba: [CALC-DOSE-REMINDER-CONTENT](../../technika/denni-pripominka-plan.md).

<a id="symbol-2a7c2c0c6a401521"></a>
#### 14. Hlavní obrazovka ukáže řádek o zrušení

**ID:** `SYMBOL-2a7c2c0c6a401521` · **Callback:** `369–397` (volání na ř. 368) · **Původní název:** `hlavní obrazovka ukáže řádek o zrušení_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U ve 21:30; widget [`PripominkaDavkyZrusenaRadek`](../mobile/pripominka-zrusena-radek.md#symbol-289908c394d9d752) v `MaterialApp` s češtinou a časem 21:45; dvakrát `pump`.

**Požadovaný assert contract:** Právě jeden widget s textem `✔ Dávka 10 U zapsána v 21:30 — dnešní připomínka (22:00) zrušena.`

**Meze:** Komentář ř. 374–375: bez `locale` by se řádek vykreslil anglicky. Vazba: [CALC-DOSE-REMINDER-CANCEL-SNAPSHOT](../../technika/denni-pripominka-plan.md).

<a id="symbol-a14562aaf01a71dd"></a>
#### 15. Druhý den se řádek o zrušení nezobrazí

**ID:** `SYMBOL-a14562aaf01a71dd` · **Callback:** `400–418` (volání na ř. 399) · **Původní název:** `bez zrušení / druhý den ⇒ řádek není_2026_10_02`

**Příprava:** připomínka bazálu 10 U ve 22:00 dne 2. 10. 2026 zapnutá přes `zapnuta`; zápis 10 U ve 21:30; widget v `MaterialApp` bez `locale` s časem 3. 10. 2026 8:00.

**Požadovaný assert contract:** Widget s klíčem `b11_pripominka_zrusena_text` se nenajde.

**Meze:** Název slibuje i případ „bez zrušení“; kód zkouší jen druhý den po zrušení. Vazba: [CALC-DOSE-REMINDER-CANCEL-SNAPSHOT](../../technika/denni-pripominka-plan.md).

<a id="symbol-d148a1bd66bf8003"></a>
#### 16. Text řádku o zrušení v angličtině a slovenštině

**ID:** `SYMBOL-d148a1bd66bf8003` · **Callback:** `420–437` · **Původní název:** `text řádku en / sk (B36)_2026_10_02`

**Příprava:** Záznam [`ZruseniPripominky`](../mobile/denni-pripominka-plan.md#symbol-f2bb87d594e0900c) pro 2. 10. 2026: dávka 10 U ve 21:30, připomínka 22:00, `long`; [`textZruseni`](../mobile/denni-pripominka-plan.md#symbol-0df2996640289d85) pro `en` a `sk`.

**Požadovaný assert contract:** Anglicky `✔ Dose 10 U logged at 21:30 — today's reminder (22:00) cancelled.`, slovensky `✔ Dávka 10 U zapísaná o 21:30 — dnešná pripomienka (22:00) zrušená.`

**Meze:** Češtinu zde nekontroluje (pokrývá ji widgetový případ výše). Vazba: [CALC-DOSE-REMINDER-CANCEL-SNAPSHOT](../../technika/denni-pripominka-plan.md).

### Vlastní pomocné definice a registrace

<a id="symbol-dbc42d96c46d164b"></a>
#### `main`

**ID:** `SYMBOL-dbc42d96c46d164b` · **Umístění:** `11–439` · **Definice:** ř. 22 (rozsah začíná komentářem nebo anotací na ř. 11–21) · **Role:** registrační kořen

Lokální `void main()` (definice na ř. 22 za docstringem ř. 11–21, který rozsah registru zahrnuje). Deklaruje konstanty a časy uvedené v úvodu modulu, jeden `setUp`, lokální funkce `zapnuta` a `zapis` a tři skupiny.

<a id="symbol-6dfd3687ec7dbed8"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-6dfd3687ec7dbed8` · **Umístění:** `29–32` · **Role:** registrační kořen

Před každým případem nastaví prázdné mock `SharedPreferences` a zavolá `SharedPreferences.resetStatic()`.

<a id="symbol-7b440e32e3f3115b"></a>
#### `main.zapnuta`

**ID:** `SYMBOL-7b440e32e3f3115b` · **Umístění:** `35–56` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-dbc42d96c46d164b)

Zapne připomínku 10 U ve 22:00 s typem `typ` (výchozí `long`) a volitelně s perem `pero` (`kPen`). Nasadí budíky přes [`ensureAlarmArmed`](../mobile/denni-pripominka-stav.md#symbol-0d0d8fcef774989e) s časem 2. 10. 2026 18:00 a vlastním `expect` ověří primární budík na 2. 10. 2026 22:00. Vrátí preference. Použití: 14 z 16 případů modulu ([`main.@group:1.@test:1`](#symbol-5f867130b34522a6), [`main.@group:1.@test:2`](#symbol-1969e42d76b57c64), [`main.@group:1.@test:3`](#symbol-b054c782a7e330b7), [`main.@group:1.@test:4`](#symbol-5097b8babfa31228), [`main.@group:1.@test:5`](#symbol-5f9effb4f6bba68a), [`main.@group:1.@test:6`](#symbol-eb63e81be41e765e), [`main.@group:1.@test:7`](#symbol-52c4b881bb798134), [`main.@group:1.@test:8`](#symbol-bc3bd9503f9baede), [`main.@group:1.@test:9`](#symbol-4d5b958d5d805b7b), [`main.@group:1.@test:10`](#symbol-e1daf4f91244d1d1), [`main.@group:1.@test:11`](#symbol-77a5188c4ed409f3), [`main.@group:2.@test:1`](#symbol-cebd147e137acd25), [`main.@group:3.@testWidgets:1`](#symbol-2a7c2c0c6a401521), [`main.@group:3.@testWidgets:2`](#symbol-a14562aaf01a71dd)).

<a id="symbol-1f0706652398c8b3"></a>
#### `main.zapis`

**ID:** `SYMBOL-1f0706652398c8b3` · **Umístění:** `58–74` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-dbc42d96c46d164b)

Zavolá [`poUlozeniDavky`](../mobile/denni-pripominka-stav.md#symbol-d6c2fb0a301af4a5) pro 10 U v čase `cas` s typem `typ` (výchozí `long`) a perem `pero`; `now` je `ted`, jinak `cas` + 1 min. Identitu dávky nepředává. Vrátí bool výsledek služby. Použití: 12 z 16 případů modulu ([`main.@group:1.@test:1`](#symbol-5f867130b34522a6), [`main.@group:1.@test:2`](#symbol-1969e42d76b57c64), [`main.@group:1.@test:3`](#symbol-b054c782a7e330b7), [`main.@group:1.@test:5`](#symbol-5f9effb4f6bba68a), [`main.@group:1.@test:6`](#symbol-eb63e81be41e765e), [`main.@group:1.@test:7`](#symbol-52c4b881bb798134), [`main.@group:1.@test:8`](#symbol-bc3bd9503f9baede), [`main.@group:1.@test:9`](#symbol-4d5b958d5d805b7b), [`main.@group:1.@test:10`](#symbol-e1daf4f91244d1d1), [`main.@group:1.@test:11`](#symbol-77a5188c4ed409f3), [`main.@group:3.@testWidgets:1`](#symbol-2a7c2c0c6a401521), [`main.@group:3.@testWidgets:2`](#symbol-a14562aaf01a71dd)).

<a id="symbol-3acf8310c0d3d4e1"></a>
#### `main.@group:1`

**ID:** `SYMBOL-3acf8310c0d3d4e1` · **Umístění:** `76–301` · **Role:** registrační kořen

Registruje skupinu „B11 bod 1 — zrušení dnešní připomínky po zápisu dávky“ s jedenácti případy.

<a id="symbol-ebf235365cb22311"></a>
#### `main.@group:2`

**ID:** `SYMBOL-ebf235365cb22311` · **Umístění:** `303–365` · **Role:** registrační kořen

Registruje skupinu „B11 bod 2 — text bez příkazu“ se dvěma případy.

<a id="symbol-3a1a6548af0d0e37"></a>
#### `main.@group:3`

**ID:** `SYMBOL-3a1a6548af0d0e37` · **Umístění:** `367–438` · **Role:** registrační kořen

Registruje skupinu „B11 bod 3 — hlavní obrazovka“ se dvěma widgetovými případy a jedním běžným.

<a id="symbol-dd68324fdec84c4b"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-dd68324fdec84c4b` · **Umístění:** `441–478` · **Definice:** ř. 442 (rozsah začíná komentářem nebo anotací na ř. 441) · **Role:** pomocná definice

Atrapa `NotificationGateway` (docstring ř. 441: plugin podědit nejde). Stav: měnitelný příznak `canSchedule`, seznamy `shown` a `cancelled`, mapy `scheduled` (ID → čas) a `scheduledSpecs` (ID → specifikace oznámení). Použití: 14 z 16 případů modulu ([`main.@group:1.@test:1`](#symbol-5f867130b34522a6), [`main.@group:1.@test:2`](#symbol-1969e42d76b57c64), [`main.@group:1.@test:3`](#symbol-b054c782a7e330b7), [`main.@group:1.@test:4`](#symbol-5097b8babfa31228), [`main.@group:1.@test:5`](#symbol-5f9effb4f6bba68a), [`main.@group:1.@test:6`](#symbol-eb63e81be41e765e), [`main.@group:1.@test:7`](#symbol-52c4b881bb798134), [`main.@group:1.@test:8`](#symbol-bc3bd9503f9baede), [`main.@group:1.@test:9`](#symbol-4d5b958d5d805b7b), [`main.@group:1.@test:10`](#symbol-e1daf4f91244d1d1), [`main.@group:1.@test:11`](#symbol-77a5188c4ed409f3), [`main.@group:2.@test:1`](#symbol-cebd147e137acd25), [`main.@group:3.@testWidgets:1`](#symbol-2a7c2c0c6a401521), [`main.@group:3.@testWidgets:2`](#symbol-a14562aaf01a71dd)); v definicích [`main.zapnuta`](#symbol-7b440e32e3f3115b), [`main.zapis`](#symbol-1f0706652398c8b3).

<a id="symbol-36d52691abdb92f5"></a>
#### `_FakeGateway.new`

**ID:** `SYMBOL-36d52691abdb92f5` · **Umístění:** `443` · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-dd68324fdec84c4b)

Konstruktor s pojmenovaným `canSchedule` (výchozí `true`). Použití: 14 z 16 případů modulu ([`main.@group:1.@test:1`](#symbol-5f867130b34522a6), [`main.@group:1.@test:2`](#symbol-1969e42d76b57c64), [`main.@group:1.@test:3`](#symbol-b054c782a7e330b7), [`main.@group:1.@test:4`](#symbol-5097b8babfa31228), [`main.@group:1.@test:5`](#symbol-5f9effb4f6bba68a), [`main.@group:1.@test:6`](#symbol-eb63e81be41e765e), [`main.@group:1.@test:7`](#symbol-52c4b881bb798134), [`main.@group:1.@test:8`](#symbol-bc3bd9503f9baede), [`main.@group:1.@test:9`](#symbol-4d5b958d5d805b7b), [`main.@group:1.@test:10`](#symbol-e1daf4f91244d1d1), [`main.@group:1.@test:11`](#symbol-77a5188c4ed409f3), [`main.@group:2.@test:1`](#symbol-cebd147e137acd25), [`main.@group:3.@testWidgets:1`](#symbol-2a7c2c0c6a401521), [`main.@group:3.@testWidgets:2`](#symbol-a14562aaf01a71dd)).

<a id="symbol-add935fe77c23e50"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-add935fe77c23e50` · **Umístění:** `452–455` · **Definice:** ř. 453 (rozsah začíná komentářem nebo anotací na ř. 452) · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-dd68324fdec84c4b)

Přepisuje `show`: připíše ID do `shown`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá testovaná služba přes rozhraní `NotificationGateway`.

<a id="symbol-34e591abc32839b5"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-34e591abc32839b5` · **Umístění:** `457–467` · **Definice:** ř. 458 (rozsah začíná komentářem nebo anotací na ř. 457) · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-dd68324fdec84c4b)

Přepisuje `scheduleExact`: když `canSchedule` je `false`, vrátí `false` a nic neuloží; jinak uloží čas do `scheduled`, specifikaci do `scheduledSpecs` a vrátí `true`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá testovaná služba přes rozhraní `NotificationGateway`.

<a id="symbol-f1dd9fea75a89a27"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-f1dd9fea75a89a27` · **Umístění:** `469–474` · **Definice:** ř. 470 (rozsah začíná komentářem nebo anotací na ř. 469) · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-dd68324fdec84c4b)

Přepisuje `cancel`: připíše ID do `cancelled` a odebere ho ze `scheduled` i `scheduledSpecs`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá testovaná služba přes rozhraní `NotificationGateway`.

<a id="symbol-72b90125b442ce1f"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-72b90125b442ce1f` · **Umístění:** `476–477` · **Definice:** ř. 477 (rozsah začíná komentářem nebo anotací na ř. 476) · **Role:** pomocná definice · **Vlastník:** [`_FakeGateway`](#symbol-dd68324fdec84c4b)

Přepisuje `pendingAlarmIds`: vrátí množinu klíčů `scheduled`. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá testovaná služba přes rozhraní `NotificationGateway`.

## Modul 8: `r7_pripominka_rapid_pero_2026_10_03_test.dart`

**Zdroj:** `mobile/test/core/services/r7_pripominka_rapid_pero_2026_10_03_test.dart`

Mobilní testy R7 (OPR-2, NOC-B11-03, 3. 10. 2026): připomínku typu `rapid` zruší jen dávka s nastaveným perem, které sedí (docstring `main`, ř. 6–12). Testy volají jen čisté pravidlo [`rusiDnesniPripominku`](../mobile/denni-pripominka-plan.md#symbol-ce722420552507dc). Pevný čas `now` je 3. 10. 2026 9:35. Docstring zmiňuje bolus 4 U; kód velikost dávky pravidlu nepředává.

### Dohledatelné test cases

<a id="symbol-cd241a468e425dbb"></a>
#### 1. Rapid bez nastaveného pera: bolus v 9:30 připomínku nezruší

**ID:** `SYMBOL-cd241a468e425dbb` · **Callback:** `38–49` (volání na ř. 37) · **Původní název:** `rapid bez pera, bolus 9:30 ⇒ připomínka se NEzruší_2026_10_03`

**Příprava:** `pripominka` s typem `rapid` (6 U ve 12:00) bez pera; [`rusiDnesniPripominku`](../mobile/denni-pripominka-plan.md#symbol-ce722420552507dc) s typem `rapid`, dávkou v 9:30 a `now` 9:35.

**Požadovaný assert contract:** Vrátí `false`.

**Meze:** Docstring uvádí bolus 4 U; velikost dávky se pravidlu nepředává. Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-88074ad3caa4d410"></a>
#### 2. Rapid s nastaveným perem: stejné pero ruší, jiné ne

**ID:** `SYMBOL-88074ad3caa4d410` · **Callback:** `51–73` · **Původní název:** `rapid s perem: stejné pero ruší, jiné ne_2026_10_03`

**Příprava:** `pripominka` s typem `rapid` a perem `PERO-A`; dávka v 9:30, `now` 9:35.

**Požadovaný assert contract:** Dávka s perem `PERO-A` vrátí `true`, s perem `PERO-B` vrátí `false`.

**Meze:** Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

<a id="symbol-ea1ebca0a76bd6a0"></a>
#### 3. Long bez pera beze změny ruší

**ID:** `SYMBOL-ea1ebca0a76bd6a0` · **Callback:** `75–86` · **Původní název:** `long bez pera beze změny — ruší_2026_10_03`

**Příprava:** `pripominka` s typem `long` ve 22:00 bez pera; dávka ve 21:00, `now` 21:05.

**Požadovaný assert contract:** Vrátí `true`.

**Meze:** Vazba: [CALC-DOSE-REMINDER-CANCEL-PREDICATE](../../technika/denni-pripominka-plan.md).

### Vlastní pomocné definice a registrace

<a id="symbol-9525c5a4538dcc0c"></a>
#### `main`

**ID:** `SYMBOL-9525c5a4538dcc0c` · **Umístění:** `6–87` · **Definice:** ř. 13 (rozsah začíná komentářem nebo anotací na ř. 6–12) · **Role:** registrační kořen

Lokální `void main()` (definice na ř. 13 za docstringem ř. 6–12, který rozsah registru zahrnuje). Zavolá `TestWidgetsFlutterBinding.ensureInitialized()`, deklaruje `now`, lokální funkci `pripominka` a tři případy na nejvyšší úrovni. `setUp` nemá; preference resetuje až `pripominka`.

<a id="symbol-4d88fbac088a377c"></a>
#### `main.pripominka`

**ID:** `SYMBOL-4d88fbac088a377c` · **Umístění:** `18–35` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-9525c5a4538dcc0c)

Vyprázdní mock `SharedPreferences` (včetně `resetStatic`) a uloží zapnutou připomínku 6 U s typem `typ`, hodinou `hodina` (výchozí 12) a minutou 0, volitelně s perem `pero`. Budíky nenasazuje. Vrátí preference. Použití: 3 z 3 případů modulu ([`main.@test:1`](#symbol-cd241a468e425dbb), [`main.@test:2`](#symbol-88074ad3caa4d410), [`main.@test:3`](#symbol-ea1ebca0a76bd6a0)).

## Dohledatelnost vnořených callbacků

Vnořený callback není samostatný test case. Má původní ID a vlastníka s vlastní kotvou na této stránce. Typové callbacky `when`, `thenAnswer`, `verify` a `verifyNever` mají popis ověřený u každého řádku ve zdroji; callbacky s logikou jsou označené.

| Existující ID a řádek | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-3e75a8e50c8e9c82"></a>`SYMBOL-3e75a8e50c8e9c82` · `39` | `main.remaining.@firstWhere:1`, predikát `firstWhere` | [helper `main.remaining`](#symbol-1f82ddd08c952532) · `insulin_cartridge_debt_test.dart` | Vrátí, zda `penId` pera je `serial`. |
| <a id="symbol-712969fbb5397888"></a>`SYMBOL-712969fbb5397888` · `60` | `main.@setUp:1.@when:1`, `when` | [registrace `main.@setUp:1`](#symbol-cb4db6db2936e35c) · `insulin_cartridge_debt_test.dart` | Zachytí volání `settings.getPenConfigs()` pro stub. |
| <a id="symbol-4e8342bb0e7f7512"></a>`SYMBOL-4e8342bb0e7f7512` · `60` | `main.@setUp:1.@thenAnswer:1`, `thenAnswer` | [registrace `main.@setUp:1`](#symbol-cb4db6db2936e35c) · `insulin_cartridge_debt_test.dart` | Vrátí kopii aktuálního seznamu `pens`. |
| <a id="symbol-7cc51e5e32efc4b4"></a>`SYMBOL-7cc51e5e32efc4b4` · `61` | `main.@setUp:1.@when:2`, `when` | [registrace `main.@setUp:1`](#symbol-cb4db6db2936e35c) · `insulin_cartridge_debt_test.dart` | Zachytí volání `settings.setPenConfigs(any())` pro stub. |
| <a id="symbol-40d26abd7ef83b73"></a>`SYMBOL-40d26abd7ef83b73` · `61–64` | `main.@setUp:1.@thenAnswer:2`, `thenAnswer` s logikou | [registrace `main.@setUp:1`](#symbol-cb4db6db2936e35c) · `insulin_cartridge_debt_test.dart` | Když je `storageBroken`, vyhodí výjimku (simulace výpadku úložiště); jinak nahradí `pens` kopií předaného seznamu. |
| <a id="symbol-afa01a7a71e4cad1"></a>`SYMBOL-afa01a7a71e4cad1` · `65` | `main.@setUp:1.@when:3`, `when` | [registrace `main.@setUp:1`](#symbol-cb4db6db2936e35c) · `insulin_cartridge_debt_test.dart` | Zachytí volání `settings.getPenPendingDeduct(any())` pro stub. |
| <a id="symbol-7b8c6fb693d649e4"></a>`SYMBOL-7b8c6fb693d649e4` · `66` | `main.@setUp:1.@thenAnswer:3`, `thenAnswer` s logikou | [registrace `main.@setUp:1`](#symbol-cb4db6db2936e35c) · `insulin_cartridge_debt_test.dart` | Vrátí dluh pro předané sériové číslo z mapy `debts`, jinak 0,0 U. |
| <a id="symbol-1e34341377c4341c"></a>`SYMBOL-1e34341377c4341c` · `68` | `main.@setUp:1.@when:4`, `when` | [registrace `main.@setUp:1`](#symbol-cb4db6db2936e35c) · `insulin_cartridge_debt_test.dart` | Zachytí volání `settings.setPenPendingDeduct(any(), any())` pro stub. |
| <a id="symbol-9f433f21573dfc19"></a>`SYMBOL-9f433f21573dfc19` · `69–77` | `main.@setUp:1.@thenAnswer:4`, `thenAnswer` s logikou | [registrace `main.@setUp:1`](#symbol-cb4db6db2936e35c) · `insulin_cartridge_debt_test.dart` | Hodnota nejvýš 0 U odstraní sériové číslo z `debts`, kladná hodnota se uloží jako dluh v U. |
| <a id="symbol-155dfacf6e7451cc"></a>`SYMBOL-155dfacf6e7451cc` · `200` | `main.@group:2.@test:2.@verifyNever:1`, `verifyNever` | [případ `main.@group:2.@test:2`](#symbol-a401a75757ec0cf1) · `insulin_cartridge_debt_test.dart` | Popisuje volání `settings.setPenConfigs(any())`, které nesmí nastat. |
| <a id="symbol-ff7babaaad563497"></a>`SYMBOL-ff7babaaad563497` · `33` | `main.@setUp:1.@when:1`, `when` | [registrace `main.@setUp:1`](#symbol-df39839ca0da1fb7) · `prah_po_jidle_pres_app_settings_2026_09_25_test.dart` | Zachytí `dio.put` s libovolnou cestou a daty pro stub. |
| <a id="symbol-64408a408acddb17"></a>`SYMBOL-64408a408acddb17` · `34–38` | `main.@setUp:1.@thenAnswer:1`, `thenAnswer` | [registrace `main.@setUp:1`](#symbol-df39839ca0da1fb7) · `prah_po_jidle_pres_app_settings_2026_09_25_test.dart` | Vrátí `Response` se stavem 200 a s `RequestOptions`, jejichž cesta je první poziční argument volání. |
| <a id="symbol-52476a6a33a55719"></a>`SYMBOL-52476a6a33a55719` · `70–73` | `main.@test:1.@verify:1`, `verify(...).called(1)` | [případ `main.@test:1`](#symbol-71738b9dd55b40a5) · `prah_po_jidle_pres_app_settings_2026_09_25_test.dart` | Popisuje PUT `/api/v1/profile` s tělem `post_meal_threshold` 7.5 (mmol/l), který má proběhnout právě jednou. |
| <a id="symbol-f7c518cb4221d62e"></a>`SYMBOL-f7c518cb4221d62e` · `78` | `main.@test:1.@verifyNever:1`, `verifyNever` | [případ `main.@test:1`](#symbol-71738b9dd55b40a5) · `prah_po_jidle_pres_app_settings_2026_09_25_test.dart` | Popisuje PUT `/api/v1/app-settings` s libovolnými daty, který nesmí nastat. |
| <a id="symbol-4b3e3d69dfacea9a"></a>`SYMBOL-4b3e3d69dfacea9a` · `89` | `main.@test:2.@verifyNever:1`, `verifyNever` | [případ `main.@test:2`](#symbol-37e8cfc475a5ae59) · `prah_po_jidle_pres_app_settings_2026_09_25_test.dart` | Popisuje PUT na libovolnou cestu, který nesmí nastat. |
| <a id="symbol-3aad1e54a75a8fea"></a>`SYMBOL-3aad1e54a75a8fea` · `95` | `main.@test:3.@when:1`, `when(...).thenThrow` | [případ `main.@test:3`](#symbol-7824233595614b71) · `prah_po_jidle_pres_app_settings_2026_09_25_test.dart` | Zachytí PUT `/api/v1/profile`; navazující `thenThrow` vyhodí `DioException` typu `connectionTimeout`. |
| <a id="symbol-13e4cd0a4073cd0c"></a>`SYMBOL-13e4cd0a4073cd0c` · `86` | `main.@group:1.@test:1.@nactiDnesniDavky:1`, argument `nactiDnesniDavky:` | [případ `main.@group:1.@test:1`](#symbol-ca7cf119b3b2cb79) · `pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | Vrátí prázdný seznam: smazaná dávka mezi dnešními není. |
| <a id="symbol-4a9ab1ebfa750df2"></a>`SYMBOL-4a9ab1ebfa750df2` · `117–119` | `main.@group:1.@test:2.@nactiDnesniDavky:1`, argument `nactiDnesniDavky:` | [případ `main.@group:1.@test:2`](#symbol-8b96c1f78b4e4b1c) · `pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | Vrátí dávku `k1` s opraveným časem 2. 10. 2026 17:00 (přes `davka`). |
| <a id="symbol-5addb87e717ff915"></a>`SYMBOL-5addb87e717ff915` · `140–142` | `main.@group:1.@test:3.@nactiDnesniDavky:1`, argument `nactiDnesniDavky:` | [případ `main.@group:1.@test:3`](#symbol-9c67415aaaad7bc1) · `pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | Vrátí dávku `k1` ve 21:00 s opraveným typem `rapid`. |
| <a id="symbol-2bc69311b152ef74"></a>`SYMBOL-2bc69311b152ef74` · `167–169` | `main.@group:1.@test:4.@nactiDnesniDavky:1`, argument `nactiDnesniDavky:` | [případ `main.@group:1.@test:4`](#symbol-f14905e9bbe21e80) · `pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | Vrátí zbývající dávku `k2` ve 21:30. |
| <a id="symbol-71cd506fb34bd750"></a>`SYMBOL-71cd506fb34bd750` · `196` | `main.@group:1.@test:5.@nactiDnesniDavky:1`, argument `nactiDnesniDavky:` | [případ `main.@group:1.@test:5`](#symbol-baf22f08dbd0cf8d) · `pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | Vrátí prázdný seznam. |
| <a id="symbol-3759c38ad40b5fb1"></a>`SYMBOL-3759c38ad40b5fb1` · `216` | `main.@group:1.@test:6.@nactiDnesniDavky:1`, argument `nactiDnesniDavky:` | [případ `main.@group:1.@test:6`](#symbol-3768506fa1a7ca14) · `pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | Vrátí prázdný seznam. |
| <a id="symbol-e3b6bc961aa7ea6e"></a>`SYMBOL-e3b6bc961aa7ea6e` · `256` | `main.@group:1.@test:7.@nactiDnesniDavky:1`, argument `nactiDnesniDavky:` | [případ `main.@group:1.@test:7`](#symbol-9ce976ab8df131a9) · `pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | Vrátí prázdný seznam (změna s 4 U). |
| <a id="symbol-5c978a7a22d5e707"></a>`SYMBOL-5c978a7a22d5e707` · `269` | `main.@group:1.@test:7.@nactiDnesniDavky:2`, argument `nactiDnesniDavky:` | [případ `main.@group:1.@test:7`](#symbol-9ce976ab8df131a9) · `pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | Vrátí prázdný seznam (změna s 10 U a časem + 400 ms). |
| <a id="symbol-16353b8ae82b9d15"></a>`SYMBOL-16353b8ae82b9d15` · `288` | `main.@group:1.@test:8.@nactiDnesniDavky:1`, argument `nactiDnesniDavky:` s logikou | [případ `main.@group:1.@test:8`](#symbol-f28fa0d4b8c3a9e0) · `pripominka_davky_vraceni_opr1_2026_10_02_test.dart` | Vyhodí `StateError` (simulace nedostupné databáze), takže obal musí chybu zachytit. |
| <a id="symbol-3b70f04a41b9a52a"></a>`SYMBOL-3b70f04a41b9a52a` · `383` | `main.@group:3.@testWidgets:1.@nyni:1`, argument `nyni:` widgetu | [případ `main.@group:3.@testWidgets:1`](#symbol-2a7c2c0c6a401521) · `pripominka_davky_zruseni_2026_10_02_test.dart` | Vrátí pevný čas 2. 10. 2026 21:45. |
| <a id="symbol-e92be4a28b075a4c"></a>`SYMBOL-e92be4a28b075a4c` · `409` | `main.@group:3.@testWidgets:2.@nyni:1`, argument `nyni:` widgetu | [případ `main.@group:3.@testWidgets:2`](#symbol-a14562aaf01a71dd) · `pripominka_davky_zruseni_2026_10_02_test.dart` | Vrátí pevný čas 3. 10. 2026 8:00 (druhý den). |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy a komentáře jako „dnes spadne → po opravě projde“, „právě jednou“ nebo „nikdy nic nezapisovat“ popisují záměr nebo historii autora testu; každý případ výše uvádí, co aserce skutečně porovnávají. Kotlinové testy srovnávají novou relaci s původní knihovnou nvplib na stejném zaznamenaném peru; dokládají shodu a rozdíl dvou implementací nad jedním záznamem, ne chování skutečného pera.

Přiřazení všech 141 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky a lokální helpery mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Konstanty, blok `init`, companion object a kotlinové lambda výrazy nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají. U kotlinových souborů je rozsah čerstvě odvozen ze zdroje, protože lexikální inventář má u 12 z 27 kotlinových identit nepřesný rozsah: obvykle začíná prázdným řádkem před KDoc nebo definicí, u výrazových a lokálních funkcí končí jinde než definice a u funkce `u16` až za koncem souboru; zmrazený rozsah je uveden jen jako historie.

Četba neobsahovala běh Gradle, JUnit ani Flutter testů, import aplikace do nástroje, zařízení, NFC, databázi mimo test, HTTP ani zdroj knihovny nvplib. Pomocník `mobile/test/helpers/mock_user_settings_service.dart`, produkční implementace, překlady a hodnoty importovaných konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
