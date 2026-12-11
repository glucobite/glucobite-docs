# Jak diagnostická tlačítka předávají NFC a BLE operace

Tato kapitola vysvětluje pouze šestnáct dosud samostatně nepopsaných UI callbacků. Jejich plné typy, přesné argumenty, stavové podmínky a jednotlivé příklady jsou v [referenci](../reference/mobile/debug-nfc-ble-tlacitka.md). Skenování, připojení, parsery a kryptografie jsou již přijaté podkladové metody; tento nový okruh je znovu neověřuje.

## Osm NFC voleb

„Auto“ volá `_scanLibre3Eu()` s vynechaným `nfcCommand`; deklarace helperu je nullable a implicitně používá null. „0xA0“ a „0xA8“ předají právě tyto explicitní hodnoty do stejného helperu. Automatické hledání a skutečné zpracování odpovědi patří jeho [vlastnímu kontraktu](../reference/mobile/debug-libre3-nfc-a-pero.md).

„Kotlin“ zavolá `_scanLibre3Kotlin()`, „Diag“ `_runNfcDiagnostic()`, „0x22“ `_gen2ReadAttribute()`, „0x20“ `_gen2ReadChallenge()` a „NovoPen“ `_scanNovoPen()`. Posledních pět closure nemá explicitní argument. Číslo v popisku tedy není samo argument předaný přímo z tlačítka; kód příslušné metody a nativní návaznosti jsou samostatné doklady. Název Kotlin nebo AES neprokazuje dokončenou aktivaci, kryptografickou správnost či přečtenou dávku.

Těchto osm lokálních `onPressed` nemá další vlastní stavový ternární guard. Všechny jsou ale součástí větve `_loaded`; z tohoto omezeného popisu nelze odvozovat globální dostupnost obrazovky či zařízení. Closure nepřidávají zámek ani další validaci. Omezeně přečtená karta výsledku se vykreslí, když `_nfcScanResult` není prázdné; žádný skutečný obsah výsledku nebyl otevřen.

## Libre3: spuštění a odpojení

Connect použije null `onPressed`, pokud je `_isBleRunning` true. Ve false větvi vytvoří closure pro `_startBleMultiReceiver()`. Disconnect se naopak do UI zahrne jen ve větvi `_isBleRunning`; jeho vlastní closure bez další podmínky předá `_disconnectBle()`. Pole běhu řídí prezentaci, není samostatným důkazem funkčního rádiového nebo datového kanálu. Podrobnosti už jsou v [BLE připojování](../reference/mobile/diagnostika-libre-ble-pripojeni.md).

## Guided Libre2Plus a samostatný Direct Connect

Guided NFC tlačítko je vypnuté při `_l2pGuideScanning`. Guided Connect Direct vyžaduje současně nenull `_l2pGuideMac` a false `_l2pBleRunning`. Nenull test sám neověřuje formát adresy ani existenci zařízení; helper má vlastní dříve popsaná pravidla. Ruční zápis MAC a jeho dva callbacky nejsou součástí tohoto šestnáctijednotkového okruhu.

Obě guided handshake tlačítka vyžadují true `_l2pBleRunning` a zároveň `_l2pBleDriver?.isConnected == true`. Null driver nebo jiná hodnota toto UI vyvolání nepovolí. Povolená closure zavolá A1 nebo AES metodu bez explicitních argumentů; sama nepočítá challenge, nezkoumá odpověď a nemění stav. [Existující mobilní ochrany](../reference/mobile/mobilni-ochrany-r1-md.md) a metody zůstávají zdrojem pro vnitřní pravidla.

Samostatné L2 Connect Direct má slabší místní prezentaci: vypíná se jen při `_l2pBleRunning`; nemá zde dodatečnou guided MAC-null podmínku. Odpojovací button se zobrazí pouze při true flagu a předá `_disconnectL2pBle()`. Tato odlišnost UI není novým důkazem správné adresy ani důvodem přepisovat validaci uvnitř helperu.

## Future, vlastní chyby a meze

Všech šestnáct neanotovaných arrow closure předává volání metodě deklarované jako `Future<void>`. Jistý cílový typ tlačítka je nullable `VoidCallback`; přesný inferovaný typ closure se bez analyzéru netvrdí. Samotná closure není označená `async`, nepřidává `await`, `catch`, timeout, cancellation nebo `mounted` kontrolu. Nevlastní tak celý pozdější asynchronní proces a nepřekládá jeho výsledek na bool úspěchu. Změny stavu, logování a skutečné NFC/BLE účinky jsou odpovědností oddělených metod podle jejich existujících kontraktů.

UI podmínka vzniká při sestavení ovladače; closure ji sama znovu neověřuje. Je to prezentace přístupu k akci, nikoli nová atomická autorizační nebo generační kontrola. Všech šestnáct příkladů je NOT_EXECUTED. Žádné zařízení, aplikace, parser, kryptografie, test, DAO/DB, síť nebo Git nebyly spuštěny. Nevznikl nový CALC ani nové schválení dříve přijatých algoritmů.
