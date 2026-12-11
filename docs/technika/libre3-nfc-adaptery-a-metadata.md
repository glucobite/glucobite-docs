# Libre 3 NFC: Dart adaptéry a metadata

[Technická příručka](README.md) · [Reference 27 jednotek](../reference/mobile/libre3-nfc-adaptery-a-metadata.md) · [Nativní laboratorní NFC](libre-laboratorni-nfc.md) · [Oddělená BLE cesta](libre3-ble-zivotni-cyklus.md)

Tato část vysvětluje, jak Dart ovladač převádí odpovědi nativního kanálu, jak funguje starší metadata scan a co znamenají tři výsledkové modely. Nenahrazuje samostatný popis nativních operací ani neoznačuje NFC experiment za dokončené klinické měření. Získaný UID, formátově úspěšný příkaz, PIN, otevřené BLE spojení, glykémie a alarm jsou různé výsledky.

Výklad vznikl ručním čtením zdroje a konkrétních smluv. Všechny příklady jsou **NOT_EXECUTED**. Žádný NFC/BLE senzor, skutečný identifikátor nebo přístupová hodnota se při dokumentování nečetly a žádná aktivační operace se nespustila.

## Současné vstupy a dvě odlišné cesty

`Libre3NfcScanDriver` lze vytvořit bez argumentů. Konstrukce nezahájí session. Čtyři nativní adaptéry používají statický `MethodChannel('com.glucobite/libre3nfc')`; metoda `scanSensor` naopak používá plugin `NfcManager`. Nový objekt tak oddělí vlastní `_lastScanResult`, nikoli celou NFC infrastrukturu telefonu.

| Dart metoda | Co předává | Nalezený caller a význam výsledku |
|---|---|---|
| `runKotlinActivation` | `runActivationSequence` s receiver identifikátorem | Debug tlačítko `Kotlin`; převádí mapu na `Libre3ActivationResult` |
| `runKotlinDiagnostic` | `runDiagnostic` | Debug akce `Diag`; vrací textový log, nikoli typované měření |
| `gen2ReadAttribute` | `gen2ReadAttribute` | Debug `0x22` a první krok Libre 2 Plus průvodce; vrací log |
| `gen2ReadChallenge` | `gen2ReadChallenge` | Debug `0x20`; vrací log, nikoli validovaný nonce buffer |
| `scanSensor` | Pluginovou ISO 15693 session a `_processTag` | Zdrojově deprecated; externí volání v aktuálním `mobile/lib` nebylo nalezené |

Vlastní Kotlin registrace tyto názvy skutečně přijímá a předává nativním helperům popsaným v [laboratorní kapitole](libre-laboratorni-nfc.md). Registrace kanálu nemá stejný `kDebugMode` guard jako route `/debug`. To však samo není důkaz dostupnosti libovolného transportu, fyzického zařízení nebo APK chování. Semantika nativních kryptografických helperů se v této části znovu neposuzuje.

Současná běžná debug Dart aktivace `scanAndActivate` je další samostatná metoda. Její úplné tělo spolu se starším `sendFirstCommand`, parserem odpovědi, legacy helpery a kompozitním popisem třídy dokumentuje [navazující část o orchestraci a odpovědích](libre3-nfc-orchestrace-a-odpovedi.md). Vlastní rozsah první části zůstává 27 jednotek; navazující část je znovu nepřezkoumává.

## Nativní aktivace: co zaručí převod mapy

`runKotlinActivation` má volitelný parametr `int receiverId` se zdrojovým defaultem. V referenci jej zastupuje dokumentační symbol `DEFAULT_RECEIVER_ID`, aby se pevný identifikátor zbytečně nekopíroval; tento symbol není nová konstanta aplikace. Přesný zdrojový region je chráněn pracovním otiskem. Debug caller obvykle předá explicitní hodnotu z nastavení nebo vstupu a tento default nepoužije.

1. Wrapper volá `invokeMethod<Map>` s názvem `runActivationSequence`. Sám předtím nevolá `isNfcAvailable`.
2. Null odpověď se změní na `success=false` s textem `Null response from Kotlin`.
3. Pole `success` přetypuje na `bool?` a při chybění použije `false`. `log` musí být seznam; jeho prvky se převádějí přes `toString`, nejde o parser významu řádků.
4. Při `success=true` vybere adresu `bleMac`, hex `blePin` a `resp2Hex`, uloží použitý receiver identifikátor a zkusí parsovat `cmdUsed` v hex. Chybějící `cmdUsed` používá text `a0`, neparsovatelný dává `null`. `activationTime` a `crcValid` tato větev sama nevyplňuje.
5. Při vnitřním `success=false` vrací nativní `error` nebo vlastní fallback, raw `resp1Hex` a log. To je běžná mapová odpověď, nemusí nastat `PlatformException`.
6. `PlatformException` má samostatný text s prefixem `Platform:`. Jiné zachycené chyby, včetně chybných typů nebo hex, se mění na nový neúspěšný DTO.

Úspěšná mapová větev nevyžaduje nenulový PIN nebo adresu. Také neověřuje délku PIN, CRC či dokončení BLE handshake. Naopak chyba Dart decode může nastat až po skutečně vykonané nativní operaci: vrácené `success=false` není rollback senzoru a nemusí zachovat původní log. Wrapper nemá vlastní celkový timeout, retry nebo cancel API.

`_hexToBytes` přijímá jen předaný text rozdělený literalem jedné mezery. `null` a přesně prázdný text vracejí `null`, ale trim nebo sloučení mezer neprovádí. Dvojité mezery vytvoří prázdný token; `int.parse` pak může vyhodit `FormatException`. Samotný převod není validace přístupového údaje.

## Logové adaptéry: seznam není stavový automat

Diagnostika, readAttribute a readChallenge vracejí `Future<List<String>>`. Chyby také vyjadřují textovým seznamem. Rozlišují chybějící celou mapu, chybějící log a výjimku, ale nekontrolují význam `FATAL` ani vnitřní `success`. Prázdný seznam je odlišný od `null` a fallback chybové zprávy nevyvolá.

Samotný název readChallenge ani komentář o délce odpovědi neznamená, že Dart wrapper ověřil nonce. Podobně metoda readAttribute sama neparsuje UID či patchInfo. Nativní diagnostika může provádět aktivní příkazy, čtení paměti i zapnutí streaming větve; z názvu `Diagnostic` proto nelze dovodit read only operaci.

### Průvodce může použít uložené údaje

`DebugPage._l2pGuideNfcScan` používá `gen2ReadAttribute`, potom hledá UID a patchInfo v textu. Pokud UID nevyčte, sáhne po `getLibre3SensorUid()` z nastavení; pro BLE adresu používá uloženou Libre 2 Plus adresu. Status `NFC scan OK` odvozuje z `uid != null`, nikoli ze samostatně potvrzeného nového NFC čtení. Vybraná metadata pak může ukládat jako Libre 2 Plus údaje.

To je vymezené omezení čerstvosti a návaznosti podle zdroje, nikoli zaznamenaná záměna konkrétního senzoru. Wrapper vracející log nemá čas, identitu či původ této callerovy náhradní hodnoty jak sám potvrdit. Tento popis neoznačuje celý průvodce nebo jeho následné BLE/AES kroky za nově přezkoumané.

## Starší metadata scan

`scanSensor` přijímá volitelné `accountId`, `nfcCommand`, `libreViewAccountId` a přepínače `skipFirstCommand` a `skipBlockRead`. Nejprve ověří obecnou dostupnost NFC. Založí pluginovou session s `iso15693` a po návratu setupu čeká na vlastní completer nejvýš 30 s. Nedostupnost, timeout a různé chyby mohou všechny skončit `null`; jednoznačný důvod není obsažený v samotném návratovém typu.

Přečtený lokální plugin `nfc_manager` 4.1.1 má `onDiscovered` kontrakt `void Function(NfcTag)`. Android dispatcher uložený callback pouze zavolá; nečeká na jeho async tělo. Driverův callback proto běží odděleně od setup Future. Obecný `isNfcAvailable=true` navíc nepotvrzuje, že tag lze zpracovat Android specifickým `NfcVAndroid` adaptérem nebo že je dostupný vlastní Kotlin kanál.

### Pořadí výsledku a ukončení

Callback čeká na `_processTag`, zapíše `_lastScanResult`, potom čeká na `stopSession` a až následně dokončí completer. V catch zkusí další `stopSession` s chybovou zprávou a teprve pak dokončí `null`. Tento druhý stop nemá vlastní catch; pokud selže, completer může zůstat nedokončený až do timeoutu. Cache přitom už mohla dostat metadata.

Timeout obsluha zkusí zastavit globální session, chybu pohltí a vrátí `null`. Původní completer tím sama nedokončuje a již běžící callback nezneplatňuje. Také ještě čeká na stop bez vlastního limitu, takže „30 s“ není tvrdý celkový limit od začátku volání. Starý callback může později cache změnit.

Driver nemá společný busy příznak nebo generační token. Nový pluginový start může přepsat globální callback a stop jiné operace může zasáhnout sdílenou session. Statické větve popisují možné pořadí, ne nově pozorovaný problém na telefonu. `_lastScanResult` se při startu nebo nativní aktivaci automaticky nečistí; getter je cache metadata, nikoli obecný poslední výsledek všech metod.

## Co přesně dělá `_processTag`

1. Vyžaduje převod na `NfcVAndroid` a UID délky alespoň osm bajtů. Delší UID tím není zkrácený ani nezávisle validovaný.
2. Není-li `skipBlockRead=true`, sekvenčně zkouší bloky 0–15. Chybu jednotlivého čtení jen zaloguje a pokračuje. Odpovědi delší než čtyři bajty zkrátí o první bajt, kratší ponechá celé; v této větvi před uložením neověřuje flag nebo CRC.
3. `patchInfo` vezme z prvních šesti bajtů dostatečně dlouhého bloku 0, jinak z prvních šesti bajtů spojení dostupných bloků 0–2. Chybějící bloky tím nejsou skutečně obnovené a může zůstat `null`.
4. Pro receiver identifikátor má přednost `accountId`; jinak použije neprázdný `libreViewAccountId` přes oddělený legacy hash helper. To není přihlášení k backendu nebo ověření vlastnictví senzoru.
5. S vyřešeným identifikátorem volá buď explicitní příkaz jednou, nebo A0 a podmíněně A8. A8 zkouší jen pokud první nenulový výsledek hlásí `success=false` a má nenulový `error`. Nejde o univerzální retry libovolného neúspěchu.
6. Vrátí metadata DTO i s částečnými bloky, chybějícím patch nebo neúspěšnou aktivací. Není to důkaz platné glykémie.

`skipFirstCommand` se v tomto těle vůbec nepoužívá. Hodnota `true` proto sama neblokuje PIN/aktivační větev. `skipBlockRead=true` znamená jen vynechat blokovou smyčku; identifikace a případný aktivační požadavek mohou zůstat. Starší metoda nazvaná scan proto není automaticky pouze čtecí sondou.

## Tři výsledkové modely a nulové hodnoty

| Model nebo getter | Co znamená | Podstatná hranice |
|---|---|---|
| `Libre3SensorInfo` | UID, patchInfo, rawBlocks a případný activationResult | Bez validace délek či úplnosti; mapy a buffery mohou být sdílené |
| `uidHex` | Lowercase hex oddělený dvojtečkou | `null` UID dává text `unknown`, prázdný buffer prázdný text |
| `Libre3ActivationResult` | Deset polí, povinný `success` a nepovinné údaje různých producerů | `success=true` nevyžaduje PIN/adresu nebo platné CRC; `crcValid=null` není `true` |
| `blePinHex` | Lowercase hex oddělený mezerou | Chybějící buffer dává doslovný String `null`; nejde o maskování |
| `Libre3FirstCmdResult` | Dílčí výsledek starší první fáze | `success=true` se může vyskytnout i s TagLost a bez odpovědi; není to dokončená aktivace |

`final` znamená neměnnou referenci pole, nikoli hlubokou neměnitelnost předaných seznamů, map a bufferů. Konstruktory tyto hodnoty nekopírují ani neověřují soulad příznaků. Zdrojový Dart parser navíc může `crcValid=false` vrátit vedle `success=true`; výsledek CRC je u něj informace, nikoli automatická odmítací brána. Nativní wrapper má jiný kontrakt a toto pole sám nepředává.

Debug caller při úspěchu PIN a adresu zobrazuje a do nastavení ukládá jen nenulové buffery/adresy. `runKotlinActivation` ani gettery samy nic nepersistují. Samotná aktivační mapová odpověď nespustí BLE: navazující příjem má vlastní cestu, vlastní stav a své meze.

## Rozsah a meze doložení

Vlastní rozsah této části je 27 skutečných Dart jednotek včetně callbacků a datových modelů. Driver class jako celek, plné `scanAndActivate`/`sendFirstCommand`, jejich callbacky a legacy parsovací/CRC/derivační helpery tvoří zbývající samostatný rozsah. Jejich vybrané producer/callee souvislosti zde nejsou vydávány za nové úplné funkční karty.

Přijaté nativní NFC/AES/handshake funkce, 31 a 20 jednotek BLE okruhů, UI jako celek ani kryptografie výrobce se znovu neověřovaly. Lokální zdroj dependency dokládá čtený kontrakt 4.1.1, nikoli verzi nebo funkčnost konkrétního nainstalovaného APK. Neběžel parser, AST, Flutter, aplikace, test, DB, Git, zařízení nebo síťové volání aplikace. Příklady obsahují pouze syntetická data a dokládají očekávané větve, nikoli vykonané NFC pokusy.
