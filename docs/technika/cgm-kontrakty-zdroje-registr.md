# CGM kontrakty, zdroje a experimentální továrny

[Úplná reference 32 deklarací](../reference/mobile/cgm-kontrakty-zdroje-registr.md) · [Libre 3 BLE](../reference/mobile/libre3-ble-zakladni-tok.md) · [Libre 3 NFC](../reference/mobile/libre3-nfc-adaptery-a-metadata.md) · [Technická příručka](README.md)

`cgm_sensor_driver.dart` definuje typy a abstraktní driver. `cgm_data_source.dart` označuje předané hodnoty zdrojem a porovnává dvě cache. `sensor_registry.dart` vybírá objekty driverů. Název typu, komentář nebo továrna nejsou potvrzením fungujícího přímého senzoru.

## Skutečné použití a metadata

Debug používá `SensorType` pro dropdown a textové NFC/BLE příznaky. `Libre3BleDriver` a `MockCgmDriver` dědí společné rozhraní. Pro manager, jeho DTO a oba registry nebyl v aktuálním doslovném hledání `mobile/lib` nalezen externí caller. Není tím doložen běžný produkční tok; nejde ani o obecný důkaz nedosažitelnosti ze všech testů nebo jiných programů. Přijaté BLE/NFC a cloudové služby se zde znovu nepřejímají.

Sensor enum má pět rodin, mock, none a dva legacy názvy. Jsou to odlišné hodnoty. Getter `canonical` mapuje libre3 na freestyleLibre3 a libre2 na freestyleLibre2Plus; uložená data sám nemigruje. Komentovaný Deprecated není skutečná anotace.

| Skupina | Deklarované NFC | Deklarované BLE | Výrobce |
|---|---|---|---|
| FreeStyle a oba legacy Libre názvy | true | true | Abbott |
| Tři Dexcom typy | false | true | Dexcom |
| mock a none | false | false | prázdný text |

Pevná tabulka se neptá na telefon, oprávnění nebo připojení. `selectableTypes` vrací novou list literal pěti rodin bez mock/none/aliasů, bez filtru implementovaných driverů. Názvy jsou pevné, bez lokalizačního lookupu. Tato metadata nelze vydávat za potvrzení přímého Dexcom BLE nebo stejného protokolu Libre 2 Plus a Libre 3.

## Rozhraní a aktivační výsledky

`CgmSensorDriver` vyžaduje typ, `Stream<GlucoseReading>`, start/stop typu `Future<void>` a aktivaci `Future<bool>` s `Uint8List` daty. Nemá společný protokol, timeout, oprávnění nebo politiku chyb; přesný význam dokončení musí dodat konkrétní implementace.

Obecný `SensorActivationResult` má bool success a nullable texty MAC/PIN/UID/error. Není to bool návrat rozhraní ani jiný `Libre3ActivationResult`. Konstruktor neparsuje formáty a nevynucuje soulad success/error. Žádná aktivace, uložení nebo klinická přesnost tímto DTO nevzniká.

## Manager: štítky místo přepínání transportů

`ConnectionMode` pojmenovává auto, ble a libreApi. Manager však mode jen uchová; nemá driver, HTTP klient, timer nebo transport subscription. Komentář AUTO fallback není implementací přepínání v tomto těle.

`addReading` přijme hotovou hodnotu a zdroj. BLE přepíše jen BLE cache, API jen API cache; NFC/mock ani jednu. Vždy změní activeSourceType a pošle označené `CgmReading`. Nečte mode a neprovádí deduplikaci, kontrolu kvality, stáří nebo časové pořadí před emission. Aktivní štítek NFC tedy může existovat vedle starého BLE/API páru používaného pro validation.

Broadcast nemá počáteční replay cache a [neuchovává události bez listenera](https://api.dart.dev/dart-async/StreamController/StreamController.broadcast.html). Emission není ACK. `dispose` zahájí close controlleru, nevrátí jeho Future, nesmaže cache a nezastaví driver, který nevlastní. Nové add po close není povolené, ale lokální pole se mění už před add a chyba je nevrací.

<a id="calc-cgm-source-pair-comparison"></a>
## Technická karta CALC-CGM-SOURCE-PAIR-COMPARISON

Jde o vlastní experimentální heuristiku `CgmManager.validation`, bez nalezeného externího calleru v aktuální lib. Není to kalibrace, schválená přípustná odchylka senzoru nebo pravidlo léčby. Kód ani matematika se tímto přezkumem nemění.

```text
chybí BLE nebo API                 -> null
abs(t_BLE - t_API) > 5 minut       -> null
rozdíl = abs(BLE - API)
průměr = (BLE + API) / 2
procento = průměr > 0 ? rozdíl / průměr * 100 : 0
isValid = rozdíl < 0.5
```

Časová podmínka je **vzájemná vzdálenost timestampů**, nikoli stáří vůči nyní. Přesných pět minut projde, další mikrosekunda už ne. I dávno starý pár se stejným časem může projít; budoucí čas nemá zvláštní větev. Hodnotový práh je ostrý: rozdíl přesně 0,5 dává false. Jmenovatel procenta je aritmetický průměr, ne některá referenční hodnota. Pro průměr nula nebo záporný vrací kód procento 0; to není důkaz nulové chyby. Getter nevynucuje jednotku, finite ani kladnost vstupů a nemá doložené klinické odůvodnění prahu.

`GlucoseValidation` uchová dvě hodnoty, dva časy, rozdíl, procento a flag. Veřejný konstruktor neověřuje jejich soulad a po vytvoření nic automaticky nepřepočítává.

| Neprovedený syntetický příklad | Očekávání z kódu |
|---|---|
| PAIR-01: jedna cache chybí | null. |
| PAIR-02: 5,0 a 5,5 mmol/L, časy přesně 5 minut od sebe | Pár projde časem; rozdíl 0,5, procento 0,5 / 5,25 × 100 a flag false. |
| PAIR-03: oba časy dávno staré, vzájemně do 5 minut | Stáří vůči nyní není samostatná podmínka getteru. |
| PAIR-04: umělé 1 a −1 se stejným časem | Průměr 0, rozdíl 2, procentní fallback 0 a flag false; nejde o doporučený vstup. |

Vše je `NOT_EXECUTED`, nikoli měření senzoru nebo klinické přijetí. Null páru a false flag nejsou stejný návratový stav.

## Továrny a skutečné návraty

`SensorRegistry.getDriver` má přednostní buildový `AppConfig.mockCgm`. Při true vrátí mock bez ohledu na typ. Jinak kanonizuje a vybírá:

| Požadavek | Objekt |
|---|---|
| Libre 3 | `Libre3BleDriver` |
| Libre 2 Plus | také `Libre3BleDriver`, se zdrojovým TODO |
| Tři Dexcom typy | `MockCgmDriver`, přímý driver je TODO |
| mock, none, default | `MockCgmDriver` |

Nevolá startScanning/activateSensor ani GetIt a nevlastní cache instancí. Vrácení Libre3 pro Libre2 neprokazuje kompatibilitu. SupportsBle=true nemění Dexcom návrat mock. Skutečná DI má vlastní explicitní registrace a experimentální továrna se nevydává za její univerzální náhradu.

`PenRegistry` pro novoPen6 vytváří starší `NovoPen6Driver`, jehož readDoses vyhodí `UnimplementedError`. Echo Plus vytváří wrapper delegující `NovoPen6NfcDriver`. Default včetně none/mock/legacy/other vrátí starší NovoPen6Driver, nikoli null nebo mock čtení. Továrna sama readDoses nevolá. Běžný NFC scan má [samostatný výklad](nfc-sken-a-import.md).

## Rozsah a ověření

Celé tři soubory a všech 32 identit byly doslovně přečteny 5. listopadu 2026. [Reference](../reference/mobile/cgm-kontrakty-zdroje-registr.md) má všech 19 polí, plné deklarace, omezené skutečné použití a konkrétní neprovedené příklady. Navazující drivery, protokoly a staré QA zůstávají oddělené. Neběžel parser/AST, aplikace, test, storage/DB/HTTP aplikace, zařízení, build ani rendering aplikace. Dokumentační kontrola není test podporovaného senzoru. [Evidence vydání](../zmeny/vydani.md) má vlastní hranici.
