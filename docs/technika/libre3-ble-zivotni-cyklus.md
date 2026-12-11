# Libre 3 BLE: co zde běží a jak se uklízí

[Navazující úplný výklad pasivní a multi větve](libre3-ble-pasivni-multi.md) doplňuje zdejší základní tok; první část zachovává své vlastní vymezení jednotek.

[Technická příručka](README.md) · [Jednotlivé funkce a datové modely](../reference/mobile/libre3-ble-zakladni-tok.md) · [Příbuzné laboratorní NFC](libre-laboratorni-nfc.md)

Tato část je výklad vývojového BLE experimentu. Odlišuje nalezení zařízení, krátké GATT discovery, místní stav a odpojení od skutečně načtené glukózy. Nejde o postup pro běžné používání LibreLinkUp ani o potvrzení dokončeného Libre 3 protokolu. Výklad je doložen kódem; konkrétní příklady v referenci jsou ruční **NOT_EXECUTED** a žádný skutečný senzor nebyl osloven.

## Kudy lze do ovladače vstoupit

`SensorRegistry.getDriver` může vytvořit `Libre3BleDriver` pro canonical Libre 3 a také pro TODO větev Libre 2 Plus. Jeho `type` přesto vrací legacy `SensorType.libre3`; samotná existence factory nedokládá zapojené běžné měření. Při hledání pod `mobile/lib` nebylo nalezené volání této factory ani externí volání základního `startScanning`, `setActivationData` nebo passive experimentu.

Přímo doložený volající je vývojová `DebugPage`. Konstruuje driver pro multi receiver flow při ručním startu nebo po vhodném NFC výsledku; čte `multiLog` a aktualizuje svůj stav z callbacku. Route `/debug` mimo `kDebugMode` přesměruje na `/`. Tento výklad neprovádí kompletní nový přezkum celé debug stránky. Multi experiment má jiný flow než základní scan popsaný podrobně níže.

## Co drží jedna instance

Konstruktor přijme služby oprávnění a nastavení, založí broadcast controller a místní flagy, pointery a logy. Nevydá žádný BLE ani NFC příkaz. `glucoseStream` zpřístupňuje controller, ale v tomto souboru není žádné vložení `GlucoseReading` ani uzavření controlleru. Nalezená GATT charakteristika nebo doručené raw packet bytes proto nejsou touto třídou převedené na glykémii.

`hasBlePin` zkoumá pouze nenulovou referenci; neověřuje čtyřbajtovou délku. `hasRealKey` neguje placeholder helper, který v současném kódu vždy vrací `true`, takže výsledek je `false` bez ohledu na uložené derived bytes. Úspěšný activation result může nastavovat i `null`; neúspěšný result ponechá předchozí hodnoty. Setter nemá nalezené externí volání v této větvi a neukládá službu nastavení.

## Základní scan a discovery

1. `startScanning` nastaví lokální flag, požádá o oprávnění a čeká na první stav adaptéru. Permission helper je Android-only a žádá scan, connect i location; přijímá granted nebo limited. Odmítnutí a vypnutý adaptér flag shodí. Pro ostatní výjimky chybí celý `finally`.
2. Legacy `_tryDeriveKey` čte uložené UID a patch texty a volá existující helpery. Jejich kryptografie není znovu přezkoumaná. Chybějící či neparsovatelný vstup ponechá předchozí `_derivedKey`; nejde o dokončený BLE handshake.
3. Listener základního scanu nejprve zkusí přesnou adresu bez ohledu na velikost písmen. Pokud se konkrétní výsledek s adresou neshoduje, stále dovolí fallback názvu začínajícího `ABBOTT`, `FSL3` nebo `FreeStyle`. Známá adresa tedy neomezuje celý scan jen na jeden cíl. Přesný target ukončí callback; prefixové kandidáty mohou spustit více attempts.
4. Každý `_attemptConnection` běží bez čekání listeneru a bez jeho vlastního connection locku. Připojí, načte služby, rozpozná několik UUID prefixů a vytvoří `Libre3ScanSummary`, potom se pokusí odpojit. Ani připravené bezpečnostní charakteristiky a PIN nevyvolají autentizaci, subscribe nebo glukózovou událost. Chyba včetně závěrečného disconnect vytvoří chybový summary a vynuluje pointer, bez společného `finally` k fyzickému odpojení.

Základní scan předává pluginu timeout **15 sekund**, nemá vlastní čekání na konec scanu. V přečteném lokálním zdroji `flutter_blue_plus` verze odpovídající lockfile `1.36.8` vrací `startScan` po přípravě a založení timeru, který později zavolá `stopScan`. Lokální flag se proto může vrátit na `false` už během aktivního scanu. Log „Scan completed“ není důkaz uplynutí patnácti sekund. Jde o zdrojový kontrakt lokální dependency, nikoli ověření verze v nainstalovaném APK.

Při dalším startu se stará driver subscription automaticky neruší, pouze se přepíše její uložená reference. Současně může více attempts přepisovat jeden device pointer a poslední summary. Mutex globálního pluginového start/stop není lock těchto attempts.

## Tři různé úklidy

| Operace | Co skutečně uklízí | Co z ní nelze slíbit |
|---|---|---|
| `stopScanning` | Základní flag, globální scan, aktuální základní subscription a uložený device pointer. | StopScan nebo cancel výjimka může přeskočit pozdější kroky. Nečeká na všechny rozběhnuté attempts a neuklidí samostatnou multi větev. |
| `_safeDisconnect` | Jednou awaituje disconnect zadaného zařízení a chybu pohltí. | Neověřuje skutečný stav a nemá vlastní explicitní timeout. |
| `disconnectMultiReceiver` / `_cleanupMultiReceiver` | Notification listenery evidované v multi seznamu, multi device a running flag; potom sestaví nový Disconnected status. | Cancel chyba může přerušit úklid před clear/disconnect/flag. ConnectionState listener není v tomto seznamu; chybí generační bariéra vůči stále běžícímu produceru. |

Ruční multi disconnect ponechá v novém statusu jméno, MAC a počet notifications; ostatní nepředané argumenty se vrátí na defaulty, například `connected=false`, `rssi=null` a počty subscriptions na nulu. Tato metoda nevolá původní `onStatusChange`; DebugPage si po svém awaitu nastavuje stav sama. Při dispose ji spouští bez čekání. Další asynchronní producer může novější status znovu přepsat; z textu „Disconnected“ nelze dovodit fyzický výsledek.

## Co přesně znamenají výsledky

`Libre3ScanSummary` je výsledek základního discovery, nikoli měření. RSSI tento jeho aktuální producer vůbec nepředává, takže zůstává `null`. Obsahuje také diagnostické identifikátory a případné key/PIN hex řetězce; maskovaný MAC v jedné logové větě není zárukou maskování všech polí či logů. Skutečné přístupové hodnoty ani provozní logy při dokumentování nebyly čtené.

`Libre3PassiveScanResult` uchovává dílčí výsledek jiného experimentu. Jeho `connected` může znamenat již uskutečněné připojení před následným odpojením. Getter `authRequired` počítá jen `subscriptionError != null || (connected && rawNotificationBytes == null)`. Při `connected=true` a prázdném seznamu bytes je výsledek `false`, zatímco nenulová i prázdná chybová věta dává `true`. To není rozpoznání konkrétního autentizačního protokolu ani potvrzení platné glukózy.

`Libre3MultiReceiverStatus` je stavová zpráva pro UI; každý nový objekt má své defaulty a neslučuje se automaticky s předchozím. Modely nehlídají rozsahy počtů ani soulad příznaků. Passive seznamy jsou final reference bez obranné kopie, kdežto `passiveScanLog` a `multiLog` gettery vracejí neměnitelné kopie aktuálního seznamu. Jeden starý snapshot logu se dále neaktualizuje.

`activateSensor` v tomto BLE driveru zadané bytes nečte a vždy vrací `false`; nevolá oddělený NFC activation driver. Laboratorní NFC cesty jsou popsány [samostatně](libre-laboratorni-nfc.md).

## Rozsah ověření

Reference jednotlivých vlastních jednotek obsahuje plné deklarace, typové kontrakty, větve, účinky a konkrétní ručně odvozené příklady. Tato kapitola neuzavírá velké passive/multi implementace ani celou třídu, neopakuje starou AST analýzu a neprokazuje nasazení, rádiovou součinnost, šifrování měření, běh telefonu nebo klinickou správnost. Zjištěné nesrovnalosti mají pracovní nálezy; aplikace se při této dokumentaci neměnila.
