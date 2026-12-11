# Diagnostické NFC, Libre 3 a pero: předání, stav a smazání

[Úplné kontrakty 36 jednotek](../reference/mobile/debug-libre3-nfc-a-pero.md) · [Technická příručka](README.md) · [Základní Debug přehled](../reference/mobile/debug-pocty-sync-export.md) · [NFC adaptéry](../reference/mobile/libre3-nfc-adaptery-a-metadata.md) · [NFC orchestrace](libre3-nfc-orchestrace-a-odpovedi.md) · [Dávkové DAO](../reference/mobile/inzulinove-davky-dao.md)

Tento okruh popisuje, jak diagnostická obrazovka spouští již existující drivery a zobrazuje jejich výsledky. Nejde o nový výklad nativních protokolů, AES, BLE/NFC algoritmů nebo běžného importu dávek. Rozhraní `/debug` prochází společným přihlášením/průvodcem a má navíc redirect mimo `kDebugMode` na hlavní cestu. Mazání má vlastní nezávislý `kDebugMode` guard přímo v metodě.

Zdrojový stav byl přečten 5. listopadu 2026. Všechny příklady jsou **NOT_EXECUTED**: nebyla spuštěna aplikace, zařízení, NFC/BLE, DB, síť, import nebo smazání. Nejsou použity skutečné identifikátory, nastavení, logy, PIN nebo dávkové záznamy.

## 1. Vstup do NFC akcí

Ve vybraném UI úseku jsou tlačítka Auto, 0xA0, 0xA8, Kotlin, Diag, 0x22, 0x20 a NovoPen. Jejich callbacky předávají příslušné metodě volitelný příkaz nebo žádné argumenty. V tomto úseku nemají společnou podmínku busy, která by všechny metody chránila před souběhem. Hodnota labelu příkazu sama není důkaz skutečně provedené varianty, podpory senzoru nebo úspěšné aktivace.

Dart a Kotlin aktivační cesty nejprve čtou text receiver override z `_accountIdController` a provedou `trim`. Neprázdný řetězec jde přes `int.tryParse`. Neúspěch se vypíše do výsledkového textu a metoda skončí před NFC. Parsovatelná hodnota se uloží přes settings setter; prázdný override použije `getOrCreateLibre3AccountId`. V UI není dodatečná kontrola kladnosti nebo konkrétního bitového rozsahu. Zde se nedokládá skutečná receiver hodnota ani neobnovuje celý helper nastavení.

Tyto první storage await mohou proběhnout před nastavením úvodního promptu, který na tomto místě nemá samostatný mounted guard. GetIt a storage/NFC/BLE volání nejsou v těchto aktivačních metodách obalena vlastním catch. Pozdější chyba může přijít po již provedeném NFC nebo po částečném uložení nastavení; UI zde neprovádí rollback.

## 2. Dart aktivace a podmíněné BLE

`_scanLibre3Eu` vytvoří nový NFC driver a předá `receiverId`, nullable `nfcCommand` a stavovou callback. Ta aktualizuje text jen při mounted. Po výsledku metoda zkontroluje mounted a řeší nullable výsledek; null zobrazí jako neúspěch a vrátí se.

Nenull výsledek se formátuje do bufferu včetně strategy logu. Při `success` se doplní adresa, PIN, čas aktivace a CRC informace. Nenull PIN a nenull adresa se postupně uloží. Samotné zobrazení success zde není nová kontrola CRC nebo úplnosti těchto dat. Konečný buffer se po případných await znovu zobrazuje jen při mounted.

Auto BLE větev má podmínku `result.success && result.bleAddress != null && mounted`. Nevyžaduje vlastní podmínku nenull PIN nebo CRC true. Komentář o získaném PIN proto nesmí být přeložen jako silnější skutečná brána. Metoda vytvoří a uloží nový `_bleDriver`, nastaví running, status zahajování a počet notifikací 0 a deleguje multi-receiver spike.

Status callback je `void Function(Libre3MultiReceiverStatus status)`. Při mounted převezme phase a notificationCount a čte multiLog přes **aktuální** `_bleDriver!`. Nenull error nastaví running false; běžný status bez error jej sám nevypne. Ani finální načtení logu po návratu driverové metody running false nenastavuje. UI příznak tudíž není nezávislé potvrzení fyzického spojení nebo ukončení.

Reference driveru není v těchto callbacks zachycena jako neměnná lokální instance. Pokud jiná akce pole přepíše, starší callback může číst jeho novější obsah. Mounted chrání existenci State pro vybrané UI změny, nikoli identitu operace, účet, storage zápisy nebo doběhnutí nativní session. Samotná obrazovka nevytváří operation generation ani globální mutex. Jde o zdrojové omezení, ne pozorovaný incident.

## 3. Kotlin aktivace a menší diagnostiky

`_scanLibre3Kotlin` řeší receiver stejně, ale volá `runKotlinActivation(receiverId: accountId)`. Jeho již popsaný výsledek není nullable. UI přidá strategy log, při success MAC/PIN a případně persistuje nenull hodnoty, při failure doplní error. Nakonec při mounted zobrazí buffer. V této metodě **není** následný automatický BLE start.

Diag, attribute a challenge mají kratší postup: úvodní text, nový driver, await odpovídajícího již přijatého wrapperu, mounted kontrola a spojení logů přes newline. Bez vlastní catch/retry/generation. Zobrazený log může obsahovat chybové řádky a není sám potvrzením úspěšného přenosu. Unmount po await přeskočí výsledné setState, ale neprokazuje zrušení zahájené platformní akce.

Výsledkové texty obsahují raw log a dynamické identifikátory/parametry výsledku. Tyto metody nevolají společný redaktor technického textu. Není proto přesné označit je za redigovaný diagnostický export; tento dokument neobsahuje skutečné hodnoty.

## 4. NovoPen: zobrazení není import

`_scanNovoPen` si vezme lokalizaci před async mezerou, vytvoří nový `NovoPen6NfcDriver()` bez explicitně předaných settings a awaituje `readDoses()`. Po návratu kontroluje mounted. Při existujícím scan výsledku bez error zobrazí tag/pen metadata, počet a parse status. `serialMatchedConfig` zde není samostatnou podmínkou zobrazení.

Pro seznam dávkových řádků používá `scan.doses`, vytvoří jeho kopii a řadí ji sestupně podle timestamp. Vybere nejvýše deset prvků, původní seznam nepřerovnává. Čas převede `toLocal()` a z ISO řetězce vezme prvních 19 znaků, tedy obvyklý místní zápis na sekundy bez zbytku formátu. Amount vypíše na jednu desetinu a přidá IU. Je to diagnostická prezentace, ne výpočet doporučené dávky.

Dále může zobrazit raw první paket a komunikační log. Tato UI metoda neinsertuje dávky do DAO ani nevolá běžný import. Lokalizační text o neukládání se vztahuje právě k importu dávek; delegovaný driver může mít jiné účinky, například diagnostické logování. Není to všeobecná záruka bez jakéhokoli zápisu.

Úspěšná zobrazená větev uloží nullable `scan.penId` do `_lastScannedPenId`. Start dalšího skenu jej však předem nemaže a error/fallback větve jej nemění. Po novém neúspěchu proto může zůstat předchozí identita pera. Fallback bez detailního scan výsledku využije jen počet z vráceného `doses`; neprovádí import.

## 5. Samostatné fyzické smazání

Tlačítko cleanup je přítomné při `_lastScannedPenId != null`. To není důkaz nové úspěšné identifikace při posledním pokusu; při předchozí chybě může jít o starší ponechané ID. Vlastní `_deletePenDoses` nejprve vyžaduje `kDebugMode` a nenull identitu; neprázdnost nebo formát zde zvlášť nekontroluje.

Metoda si sérii zachytí do lokální proměnné, vytvoří DAO a awaituje počet. Po `context.mounted` zobrazí dialog s touto sérií a count snapshotem. Cancel vrátí false, Delete true; oba button callbacky jen uzavřou dialog. Fyzické mazání se provede až v pokračování rodiče při `confirmed == true` a mounted.

Přečtené dvě DAO metody mají v query pouze rovnost `penSerial`. Není v nich vlastní explicitní owner/server/isDeleted filtr. Delete používá fyzické `delete(...).go()`, nikoli soft-delete/tombstone. Toto UI nevolá outbox nebo vzdálený sync. Žádná taková DB operace v dokumentačním běhu neproběhla.

Count, dialog a delete nejsou jedna transakce. Během dialogu může počet zastarat; před delete se znovu neověřuje a používá se původní zachycená série, nikoli nově přepsané pole. Po skutečném delete se při mounted připojí počet smazaných řádků do sdíleného textu a zavolá již popsané `_loadCounts`. Pokud se State mezitím odpojí, vynechá se jen zobrazení a obnova počtů — hotové smazání se tím nevrátí.

## 6. Callbacky a hranice tohoto okruhu

Z 29 callbacků je 23 synchronních setState těl s cílovým rozhraním `void Function()`. Dvě stavové callbacky přijímají `String` nebo `Libre3MultiReceiverStatus`; comparator je `int Function(InsulinDose a, InsulinDose b)`, dialog builder `Widget Function(BuildContext ctx)` a dvě dialog tlačítka mají `void Function()`. Bool potvrzení se předává Navigator.pop jako výsledek dialogu, není návratem tlačítkové callback.

Všech 36 individuálních kontraktů a konkrétní ruční příklady jsou v [referenci](../reference/mobile/debug-libre3-nfc-a-pero.md). Již přijaté BLE/NFC/AES/pen algoritmy ani composite State/build nebyly znovu přejímány. Nevzniká nový duplicitní CALC. Žádná aplikace, plugin, zařízení, DB, test nebo export nebyly spuštěny; absence skutečného runtime důkazu se nezaměňuje za schválení hardwarové, klinické nebo provozní správnosti.
