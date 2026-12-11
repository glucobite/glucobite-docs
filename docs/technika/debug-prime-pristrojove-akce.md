# Přímé diagnostické akce zařízení a dat: co předává UI

Čtyři zdejší tlačítka mají společnou hranici: vlastní tělo je jedno volání již přijaté metody. Dvě vyvolávají přímý L2P handshake, jedno nese offline testovací akci a jedno předává správu lokálních dávek pera. [Reference](../reference/mobile/debug-prime-pristrojove-akce.md) dává všem čtyřem samostatné typy, příklady a přesné řádky. Tyto akce netvoří jeden automatický postup; kapitola vysvětluje jejich oddělené UI vstupy.

## Dvě přímé handshake volby

Tlačítka A1 a AES mají callback jen při true `_l2pBleRunning`; jinak je `onPressed` null. Vlastní closure už příznak znovu nekontroluje, nepředává UID, nevytváří challenge a neověřuje výsledek. Zavolá `_sendL2pA1Handshake()` nebo `_sendL2pAesHandshake()` bez argumentů. Metody deklarují `Future<void>`, ale cílové rozhraní tlačítka je `VoidCallback`.

Tato místní UI brána neobsahuje další přímý test `isConnected`. Dříve přijaté metody mají své vlastní ochrany a [samostatný kontrakt](../reference/mobile/mobilni-ochrany-r1-md.md); ten se zde nepřezkoumává. Dostupný button nebo jeho AES popisek sám není potvrzením funkční nebo bezpečné session.

## Offline popisek a deklarace void

„Test 46B Offline“ předá `_testL2pDecrypt()` bez dalšího místního podmíněného `onPressed`. Helper je deklarovaný jako `void`, takže toto rozhraní nevystavuje `Future` pro čekání nebo strojový výsledek do tlačítka. Z názvu nelze odvodit, že se pokus v této práci provedl nebo dopadl úspěšně. Jeho vnitřní fixture, data a kryptografie zůstávají [přijatým BLE kontextem](../reference/mobile/diagnostika-libre-ble-pripojeni.md) a nebyly znovu otevřeny ani vykonány.

## Vstup k odstranění dávek

Odstraňovací button se zahrne do UI při nenull `_lastScannedPenId`; text popisku pracuje s touto proměnnou. Žádná skutečná hodnota identifikátoru nebyla čtena. Vlastní closure volá `_deletePenDoses(context)` a předá pouze `BuildContext`, nikoli kopii penID. Nepřidává vlastní potvrzovací dialog, výběr záznamů, DAO operaci nebo transakci. Tyto podmínky a účinky patří do [přijatého helperu](../reference/mobile/debug-libre3-nfc-a-pero.md).

Podmínka nenull je vnější podmínkou při sestavení a nenahrazuje samostatnou kontrolu v pozdější operaci. Callback nepřidává `mounted`, generační snapshot, `catch` ani další potvrzení. Přesné selekci dávek nebo výsledku mazání tento nový UI kontrakt nepřisuzuje nové ověření.

## Společná hranice důkazů

Jistý target všech čtyř je `void Function()`. Návrat helperu je samostatně `void` nebo `Future<void>`; přesný inferovaný typ expression closure se bez analyzéru netvrdí. Vlastní řádky nejsou `async` a nic dalšího nečekají nebo nevalidují. Všechny příklady jsou NOT_EXECUTED. Popsané akce nebyly vyvolány v aplikaci; nedošlo k ověření připojení, offline výpočtu ani mazání skutečných dávek. State/build composite a dvě UID adjacency zůstávají mimo tento čtyřpoložkový balík.
