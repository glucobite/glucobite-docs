# Připravenost telefonu: síťový bool, oprávnění a opakované čekání

[Úplné kontrakty 16 jednotek](../reference/mobile/platformni-pripravenost-a-polling.md) · [Technická příručka](README.md) · [Oura připojení](oura-pripojeni-v-mobilu.md)

Aplikace používá několik pomocných výsledků, které se nesmějí zaměňovat. `ConnectivityService.isOnline` je odhad podle druhu transportu. `PermissionService` pracuje s vybranými oprávněními nebo jen s platformou. `pollUntil` opakuje callerem dodané ověření. Ani jedno samo nepotvrzuje dosažitelný server, připojený senzor nebo dokončenou vzdálenou operaci.

Zdrojový stav byl přečten 5. listopadu 2026. Veškeré příklady jsou **NOT_EXECUTED**; neběžela aplikace, pluginy, oprávnění, síť, Bluetooth/NFC zařízení ani test. Lokální primární dependency byly pouze čteny a nejsou důkazem konkrétní nainstalované verze telefonu.

## 1. Od konstrukce k odběru změn

DI vytvoří `ConnectivityService`, awaituje `init()` a až poté instanci registruje. Konstrukce může přijmout `Connectivity? connectivity`; jinak vytvoří výchozí pluginovou instanci. Sama síť neověří. Výchozí `_isOnline` je true, proto přímé použití před init neznamená, že už proběhl úspěšný dotaz.

Init nejprve awaituje `checkConnectivity()`, převede seznam na bool a uloží ho. Tuto první hodnotu do veřejného streamu nevloží. Potom založí pluginový listener. Každý další seznam se převede stejnou funkcí a pouze při změně výsledného bool se aktualizuje pole a vloží událost. Přechod wifi→mobile bez false mezikroku proto nemá nový bool event. Plugin sám již uplatňuje list-distinct; vlastní služba navíc zahazuje rozdíly, které zachovávají stejný bool.

Veřejný proud je `Stream<bool>` z default asynchronního broadcast controlleru. Není to stream s počátečním snapshotem nebo replay. Pozdní posluchač nedostane automaticky poslední `isOnline`; události v době bez listeneru se neuchovávají. Pro synchronní první stav slouží getter, jehož limity zůstávají stejné.

<a id="calc-network-radio-bool"></a>

## Pravidlo CALC-NETWORK-RADIO-BOOL

`_hasConnection(List<ConnectivityResult>)` používá `any`: true pouze při alespoň jedné hodnotě wifi, mobile nebo ethernet. Ostatní samotné druhy nestačí. Zcela prázdný seznam dává false; hypotetický smíšený seznam none+wifi dává true. Tyto okraje jsou přímé syntetické vstupy helperu, nikoli pozorované výsledky pluginu: přečtená primární plugin dokumentace říká, že vrácený seznam není prázdný a none má být samostatně.

| Předané výsledky — ruční příklady | Bool |
| --- | --- |
| wifi nebo mobile nebo ethernet | true |
| pouze vpn / bluetooth / none / jiný nepřijatý druh | false |
| prázdný seznam — hypotetický vstup | false |
| none spolu s wifi — hypotetický vstup | true |

Toto pravidlo neprovádí HTTP, ping, DNS, login nebo ověření dat. Samotný plugin výslovně omezuje výsledek na stav rádiového/transportního připojení. Síť může být přítomná a server nedostupný. V bounded calleru Sync změna na true vyvolá vlastní sync, zatímco jeho offline guard při false vrací offline výsledek. Dashboard předává událost do svého stavu. Celý průběh synchronizace nebo UI se touto přejímkou znovu neověřuje.

### Chyby, opakování a konec služby

Init nemá catch, onError/onDone ani guard opakovaného volání. Chyba prvního check propaguje a sama nenastaví false. Stream error bez onError podle lokálního primárního API přejde do zpracování chyb zone; není automatickou offline událostí. Mezi prvním check a přihlášením listeneru je časové okno.

Opakovaný init může založit další odběr a přepsat `_subscription`, aniž předchozí zruší. Dispose zavolá cancel pouze na posledním uloženém odběru a close controlleru; návratové Future neawaituje a nevytváří disposed stav. Rozběhnutý init tím není zrušen a jeho pozdější dokončení není chráněno. To jsou zdrojové meze lifecycle, nikoli pozorovaný incident nebo tvrzení o každém shutdown aplikace.

## 2. Co se pod pojmem BLE oprávnění skutečně kontroluje

`PermissionService` nemá vlastní pole, cache ani explicitní konstruktor. Na neAndroid platformě vracejí oba BLE helpery false. Nejde o doklad spuštěné webové nebo jiné platformní aplikace.

<a id="calc-bluetooth-permission-bool"></a>

## Pravidlo CALC-BLUETOOTH-PERMISSION-BOOL

| Metoda na Androidu | Vstupy z pluginu | Podmínka true |
| --- | --- | --- |
| `requestBluetoothPermissions` | request scan, connect a locationWhenInUse | všechny vrácené hodnoty jsou granted nebo limited |
| `hasBluetoothPermissions` | dvě sekvenční isGranted kontroly scan a connect | obě granted; location zde není |

Request vždy předává tři položky, bez vlastní podmínky na API verzi Androidu. Komentář popisující rozdíl starších a novějších Androidů není implementované větvení. Metoda používá `statuses.values.every`: přímý predikát přijme i limited. Přečtené lokální permission API ovšem dokumentuje limited jako iOS-only; zde není doložen skutečný limited stav Android BLE. Prázdné `every` by dalo true podle Iterable kontraktu, ale to je hypotetický předpoklad o vrácené mapě, nikoli pozorovaný platformní výsledek.

Pokud request predicate nevyhoví, kód provede `debugPrint` statuses a vrátí false. Pluginovou chybu nechytá. Není zde vlastní přesměrování do nastavení, retry, busy flag nebo rozhodnutí po trvalém odmítnutí.

Has naproti tomu čte pouze `Permission.bluetoothScan.isGranted` a potom `Permission.bluetoothConnect.isGranted`. Druhý await se provede i při scanfalse, protože AND je až po obou přiřazeních. Nejde o atomický snapshot. Limited zde není granted a location se nečte. Proto nelze tyto metody považovat za dvě totožné podoby téže podmínky.

V bounded Libre3 BLE driveru request předchází další samostatné kontrole adaptéru. True permission výsledek tedy ještě není zapnuté rádio, navázané spojení ani doklad podporovaného protokolu senzoru. Dříve přijatý celý driver se nereviduje.

### NFC wrapper je pouze platformní příznak

`isNfcAvailable()` ve skutečnosti vrací jen `Platform.isAndroid`. Není uvnitř nfc_manager dotaz, kontrola čipu, zapnutí adaptéru nebo zahájení session. Android true proto nelze přeložit jako „NFC bylo ověřeno a čtení je možné“. Význam této metody je přesné chování wrapperu, nikoli slib plynoucí z názvu.

## 3. Obecná čekací funkce

`pollUntil` přijímá povinné `Future<bool> Function() probe`, `Duration interval` a `Duration timeout`. Volitelně dostane `bool Function()? isActive` a `Future<void> Function(Duration)? sleep`. Pokud sleep chybí, použije callback vracející `Future<void>.delayed(interval)`.

Po určení deadline pomocí `DateTime.now().add(timeout)` postupuje takto:

1. Ověří isActive; pokud callback chybí, bere true. Inaktivita ukončí bez probe.
2. Hned zavolá a awaituje probe. Jen jeho výjimku změní na false.
3. Znovu ověří aktivitu; false má přednost i před úspěšným probe.
4. Při probe true vrátí true dříve, než kontroluje deadline.
5. Při neúspěchu a dosaženém/překročeném deadline vrátí false.
6. Jinak awaituje delay(interval) a cyklus opakuje.

Deadline je kontrola mezi neúspěšnými pokusy, nikoli hard limit trvání jednotlivého requestu nebo celé funkce. Probe true může být přijato i po deadline, jestliže aktivita zůstala true. Při timeoutu zero/negative se první probe stále provede. Po delay se před dalším probe nekontroluje čas, takže další pokus může začít po deadline. Nedokončený probe nebo sleep není touto funkcí zrušen ani časově omezen.

Výjimky isActive a sleep jsou mimo probe catch a propagují. Změny wall-clock času ovlivňují deadline; není použit monotónní stopwatch. Interval/timeout nemají validační guard. Primární Future API uvádí, že výchozí zero/negative delay dokončí nejdříve další event-loop iteraci, nikoli synchronně. Custom sleep může mít vlastní chování.

### Návaznost Oura bez duplicitní přejímky

Oura caller po OAuth dodává probe nad svým stavem, vlastní interval/timeout a `isActive: () => mounted`. Jeho konkrétní pořadí a význam nepotvrzeného výsledku již popisuje `CALC-OURA-CONNECT-POLL` v [kapitole Oura](oura-pripojeni-v-mobilu.md). Nová dokumentace obecného helperu nevytváří další poll CALC a neopakuje staré Oura QA, síťové ověření ani OAuth. False z obecné funkce samo neznamená, že se vzdálená operace definitivně nezdařila; interpretaci zajišťuje caller.

## Rozsah ověření

Každá ze 16 jednotek má v [referenci](../reference/mobile/platformni-pripravenost-a-polling.md) plné typy, vstupy/výstupy, účinky, chyby, lifecycle a vlastní nevykonaný příklad. Doplňkové scénáře jsou ručně odvozené z pořadí kódu, nikoli spuštěné pluginy nebo staré opakované testy. Vlastní platformní brány nemění aplikaci a neposkytují klinické, síťové či hardwarové schválení.
