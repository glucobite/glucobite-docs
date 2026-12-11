# Laboratorní NFC a BLE pomocníci Libre

[Technická příručka](README.md) · [Android aktivita](android-main-kanaly.md) · [Pravidla a výpočty](../medicina/libre-laboratorni-pravidla.md) · [Reference](../reference/android/main-activity.md) · [Vývojová obrazovka](../vyvoj/laboratorni-nfc.md)

Tato část popisuje vývojové cesty v `MainActivity.kt`. Názvy některých metod obsahují Libre 3, diagnostika přitom skládá také Gen2 příkazy a vlastní interpretaci raw paměti. Název funkce sám neurčuje podporovaný typ senzoru. Z nalezených Dart volajících vedou tyto čtyři NFC operace do debug obrazovky, nikoli do doloženého běžného měření glykémie.

Výklad je doložen aktuálním kódem z 24. října 2026. Vybrané původní pomocné funkce a fragmenty prošly [87 syntetickými kontrolami](../reference/android/main-kontroly.md). Žádný skutečný senzor nebyl osloven. Vlastní ADC a teplotní rovnice nemají tímto výsledkem klinické odůvodnění ani ověřenou shodu s výrobcem.

[Samostatný životní cyklus Dart BLE ovladače](libre3-ble-zivotni-cyklus.md) vysvětluje základní scan/discovery a úklid. GATT nález a stavový report nejsou dokončené načtení glukózy; nejde o nový přezkum zde popsaných nativních NFC a kryptografických helperů.

[Samostatná Dart smlouva adaptérů a metadata scanu](libre3-nfc-adaptery-a-metadata.md) doplňuje zdejší nativní výklad. Rozlišuje log, mapový úspěch, uložené metadata a platnost dalších kroků; nepřebírá znovu nativní kryptografii.

## Vstup a dostupnost

| Obrazovka | Dart volání | Nativní odpovědnost |
|---|---|---|
| `Kotlin` | `runKotlinActivation` | `runLibre3Activation` a `handleLibre3Tag`: aktivní dvoukroková komunikace. |
| `Diag` | `runKotlinDiagnostic` | `runLibre3Diagnostic`: unlock, čtení bloků, vlastní raw výpočet a pokus o enable streaming. |
| `0x22` | `gen2ReadAttribute` | `runGen2SingleCmd`: čtyři varianty readAttribute. |
| `0x20` | `gen2ReadChallenge` | Stejný variantový helper pro readChallenge. |

Router `/debug` vrací mimo `kDebugMode` přesměrování na `/`. Také sedm klepnutí na patičku nastavení je zapojeno pouze v debug režimu; není to pouze zákaz release režimu, protože profile rovněž nesplňuje `kDebugMode`. Registrace nativního kanálu nemá tutéž podmínku ani společný busy příznak pro všechny laboratorní operace.

Pomocný kanál `ble_crypto` používá `Libre2PlusBleDriver`. Nalezená vytvoření této třídy jsou v debug obrazovce. TODO větev `SensorRegistry` pro Libre 2 Plus vrací jiný `Libre3BleDriver`; samotná existence továrny nedokládá běžné aktivní použití níže uvedených kryptografických helperů.

## Aktivační sekvence a odpověď

Po získání NFC V tagu `handleLibre3Tag` připojí technologii a pošle příkaz A1 s výrobcem 07. Odpověď projde odstraněním všech úvodních A5. Jen při nulovém flagu a délce alespoň 25 bajtů se čte stav na pozici 15. Pouze stav 1 přepne následující příkaz na A8; všechny ostatní případy ponechají A0. Také chyba prvního kroku nebo jeho interpretace může pokračovat s tímto výchozím A0.

Druhý příkaz dostane čas telefonu v epochových sekundách snížený o jednu a receiver ID. Obě hodnoty se oříznou na nízkých 32 bitů a vloží little-endian do osmibajtového payloadu. Následuje vlastní CRC nad payloadem, připojené low/high. Celý příkaz má 13 bajtů. Podrobné pořadí a syntetický příklad obsahuje [karta rámce](../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-byte-frame).

Za formátově úspěšnou druhou odpověď se považuje nulový flag a alespoň 17 bajtů po odstranění A5. Z ní se vybere obrácená BLE adresa, čtyřbajtový PIN a raw odpověď v hex textu. Vrácené CRC se zde neověřuje. Výsledek se plánuje na UI vlákně jako `result.success` s vnitřním `success=true` nebo `success=false`. Vnitřní neúspěch proto nemusí vyvolat `PlatformException`.

Debug Dart volající může adresu i PIN zobrazit a uložit do uživatelských nastavení. Úspěch tohoto formátu není uložená CGM hodnota, dokončené BLE připojení, serverové potvrzení ani klinicky platné měření. Ukázky dokumentace používají pouze syntetická data; skutečné diagnostické logy ani přístupové údaje se k vytvoření této kapitoly nepoužily.

V `finally` se zavírá technologie, vypíná konkrétní reader a obnovuje pasivní NFC. Naplánování UI odpovědi předchází tomuto úklidu. Zánik aktivity a další operace proto nelze bez nativního průchodu vydávat za ověřenou bezpečnou souběžnost.

## Dva různé způsoby práce s transportní chybou

| Helper | Počet pokusů a odpověď | Co nedělá |
|---|---|---|
| `tryTransceive` | Jeden transceive; chybový bit 0 vrací null. Při TagLost nebo IO se zkusí close/connect a vrátí null. | Po reconnectu znovu neposílá tentýž příkaz. Prázdná odpověď může projít jeho lokálním OK hodnocením. |
| `transceiveWithRetry` | Výchozí tři pokusy. Po výjimkách čeká 50, 100 a 150 ms, včetně posledního neúspěchu před vyhozením chyby. | Nekontroluje flag, CRC ani věcný obsah odpovědi; nemá reconnect z první řádky. |
| Lokální `readBlock` | Odešle `02 20 block`, odstraní úvodní A5 a požaduje neprázdnou odpověď s nulovým flagem. Vrátí data za flagem. | Nezajišťuje úplnost celé paměti ani klinickou validitu hodnot. |

`runGen2SingleCmd` volí subcommand podle labelu: readAttribute vede na 22, jinak 20. Předaný parametr `cmd` pro sestavení variant nepoužívá. Po Inventory zkusí všechny čtyři varianty: A1–výrobce–subcommand, A1–subcommand–výrobce, A1–subcommand a subcommand–výrobce. První úspěch další pokusy nezastaví. Souhrn vybere první odpověď s flagem 0 a délkou větší než dva bajty.

Výsledkem této cesty je seznam řádků logu, obvykle předaný pomocí `result.success`, i když uvnitř obsahuje `FATAL`. Lokální OK pomocníka, platnost obálky, úspěch celé operace a použitelnost měření jsou různé stupně. Nadpis s redigovanou délkou navíc nezaručuje redigování následujícího výpisu jednotlivých bajtů.

## Diagnostika raw paměti

`runLibre3Diagnostic` připraví vlastní autentizační tag pro 1A a 1E, provede unlock a pokusí se číst bloky 0 až 43. Na konci navíc zkouší enableStreaming 1E. Jde tedy o aktivní komunikaci, která obsahuje i příkazy měnící komunikaci senzoru. Tuto operaci nelze prezentovat jako pasivní read only sondu.

Metadata poskytují čas senzoru, stav, impedanci a gain; při nedostupném čase se použije 0, při chybějícím nebo krátkém gain poli 920. Chybějící bloky mohou ponechat části bufferů nulové. Fallbacky jsou implementovaná aplikační pravidla, ne důkaz, že se chybějící metadata podařilo skutečně obnovit.

Trend používá 16 slotů v 96 bajtech a historie 32 slotů ve 192 bajtech. Každý slot má šest bajtů: little-endian teplotní raw, ADC a status. Teplota se dělí deseti; `isSkin` znamená striktně více než 32 °C. Vlastní výpočet vytváří raw mg/dL, upravené mg/dL a mmol/l z gain, teploty a koeficientu stáří. Rovnice a hranice mají samostatné [karty ADC](../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-adc), [kvality](../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-quality) a [stáří](../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-aging).

### Pořadí a význam CURRENT

Trendový poslední slot se počítá jako `(sensorTime - 1) % 16`. Výběr slotů přičítá rozměr kruhu před dalším remainder. Také při času 0 tak zůstávají indexy v rozsahu 0 až 15. Historie používá `((sensorTime - 1) / 15) % 32`; Kotlin dělí celá čísla směrem k nule, takže `-1 / 15` je 0. Jedna vykonaná vlastnost prověřila indexy pro všech 65 536 hodnot u16 času. Nulový čas sám o sobě nevytváří záporný index bufferu.

Nulová metadata ovšem nejsou automatickou validační stopkou. Pokud jsou jiné buffery dostupné, výpočet může pokračovat s časem 0 a koeficientem stáří 1,10. Označení CURRENT potom vybírá první již filtrovaný skin vzorek; nemá samostatnou bránu maximálního stáří. Syntetický případ doložil, že tento vzorek může mít `minAgo=15`. Zobrazené označení nelze zaměňovat za nezávislé potvrzení čerstvosti.

Skin filtr přijímá interval 1 až 30 mmol/l včetně krajů. Status vzorku tento filtr sám neblokuje. Ambient větev používá teploty 15 až 32 °C včetně a `!isSkin`. Vývojová stabilita se zjišťuje při alespoň třech skin vzorcích z nejvýše prvních pěti teplot: rozdíl maxima a minima musí být striktně pod 3 °C. Tato informace zpětně neruší již vybranou glukózu. Šestý vzorek stabilitu neovlivní.

## Vlastní autentizace a kryptografické pomocníky

`Libre2Auth` pracuje se čtyřmi 16bitovými slovy, pevným klíčem a secret konstantou. Z UID čte prvních šest dostupných bajtů bez vlastní délkové kontroly, provádí pevný mix a vytváří čtyřbajtový autentizační tag. Vnitřní helper sám nevynucuje omezení subcommandu; aktuální diagnostické volání používá 1A a 1E. Komentář uvádí původ v [DiaBLE Libre2.swift](https://github.com/gui-dos/DiaBLE/blob/main/DiaBLE/Libre2.swift); přečtené odpovídající funkce slouží jako technická stopa původu, nikoli jako validace výrobcem. Přesný upstream commit se při kontrole nepodařilo připnout.

BLE root helper vždy spočte variantu A a při alespoň šesti bajtech patchInfo ještě variantu B, kterou pak vrátí. Rozdílné rozložení vstupů a pevné nulové sloty popisuje [karta kryptografie](../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-crypto). Session helper počítá AES-CMAC nad spojením phone a sensor nonce. F002 helper používá AES-CTR s IV tvořeným nejvýše osmi bajty nonce, nízkými 16 bity čítače v big-endian a šesti nulami; neověřuje autentizační tag výsledné zprávy.

Dva příklady [NIST AES-CMAC](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/AES_CMAC.pdf) byly použity pro kontrolu primitiva. Shoda těchto příkladů nepotvrzuje správné odvození senzorového klíče, protokolovou kompatibilitu, vyjednání spojení ani raw převod na glykémii.

## Pomocníky bez nalezeného současného volajícího

`logResp`, `parseActivationResp`, `isActivationError` a `crc16Lsb` jsou v aktuálním souboru definované, ale při cíleném hledání nebylo nalezeno jejich další volání. Zůstávají individuálně zdokumentované. Vykonané syntetické kontroly predikátu a alternativního CRC je nepovyšují na aktivní větev produkčního měření. Aktivace kontroluje formát také vlastní inline podmínkou a příkazový rámec používá `crc16Abbott`.

Tři stavové překlady v souboru vycházejí z různých míst: patchInfo, readAttribute a diagnostických metadat. Nemají se sloučit do jediné univerzální mapy stavu senzoru. Každý má vlastní vstup a volajícího ve [funkční referenci](../reference/android/main-activity.md).
