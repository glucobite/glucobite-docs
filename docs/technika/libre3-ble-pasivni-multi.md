# Libre 3 BLE: pasivní a multi experiment podrobně

[Technická příručka](README.md) · [Reference všech jednotek tohoto okruhu](../reference/mobile/libre3-ble-pasivni-multi.md) · [Základní scan, stav a úklid](libre3-ble-zivotni-cyklus.md) · [Oddělené laboratorní NFC](libre-laboratorni-nfc.md)

Tato kapitola vysvětluje dvě vývojové metody `Libre3BleDriver`. Název „pasivní“ neznamená, že pouze čte okolní reklamy: tato metoda také připojuje GATT a zapíná odběr dat. Multi metoda zkouší dalšího přijímače a nechává spojení běžet. Ani jedna zde neprovádí bezpečnostní handshake, dešifrování ani vložení `GlucoseReading` do glukózového streamu. Příjem bajtů, úspěšný odběr, ověřená glykémie a alarm jsou samostatné výsledky.

Popis a příklady vycházejí z ručně přečteného zdroje. Žádná z popsaných operací nebyla při této dokumentaci spuštěna, žádný senzor osloven a žádná skutečná provozní či přístupová hodnota čtena. Příklady jsou **NOT_EXECUTED**.

## Dostupnost a vazba na obrazovku

Nalezeným přímým volajícím multi metody je `DebugPage`. Tlačítko **Connect** založí nový driver a spustí metodu se známou adresou z nastavení; vhodný výsledek samostatné NFC cesty ji může spustit rovněž. Callback obnovuje zobrazenou fázi, počet událostí a text z `multiLog`. Tlačítko **Disconnect** čeká na `disconnectMultiReceiver` a potom obnoví UI samo. Při zániku stránky se stejný úklid spouští bez čekání. Route `/debug` mimo `kDebugMode` přesměruje na `/`.

Pro `startPassiveScanSpike` nebylo pod `mobile/lib` nalezené externí volání. Veřejná deklarace metody sama nedokládá tlačítko nebo běžné použití. Továrna `SensorRegistry` a základní metoda `startScanning` jsou vysvětlené v [první části](libre3-ble-zivotni-cyklus.md); nejde o automatickou registraci těchto dvou experimentů do běžného měření.

## Jak vybírají zařízení

| Větev | Scan pluginu | Když je cílová adresa zadaná | Když adresa není zadaná | Kdy se volba uzavře |
|---|---|---|---|---|
| Základní scan z první části | Bez filtru služby, timeout 15 s | Přesná shoda, ale u jiných výsledků stále funguje jmenný fallback | Název začíná ABBOTT, FSL3 nebo FreeStyle | Může zahájit více souběžných discovery pokusů |
| Pasivní experiment | Filtr Libre 3 služby, timeout 20 s | Pouze přesná adresa bez ohledu na velikost písmen | Známý prefix **nebo libovolný neprázdný název** | První shoda vyplní lokální device a dokončí čekání |
| Multi experiment | Bez filtru služby, timeout 30 s | Pouze přesná adresa bez ohledu na velikost písmen | Název obsahuje LIBRE, ABBOTT, FSL nebo FREESTYLE kdekoli | První shoda se uloží, scan ale pokračuje po celou vlastní čekací dobu |

Prázdný řetězec adresy je stále zadaná hodnota, nikoli `null`. Jmenný fallback se v pasivní a multi metodě použije jen při `null`. UUID reklamy, název a MAC shoda nejsou samy autentizace. Podmínky obou experimentů proto nelze zaměnit se základním scanem.

## Pasivní experiment krok za krokem

1. Při již nastaveném lokálním flagu vrátí nový výsledek s logem `Already scanning`. Interní předchozí log se v této větvi nemaže. Jinak flag nastaví, log vymaže a požádá o oprávnění. Odmítnutí nebo vypnutý adaptér vrátí DTO s výchozími příznaky a vysvětlením v logu.
2. Zaregistruje posluchače výsledků a požádá plugin o UUID filtrovaný scan. Lokálně přečtená dependency `flutter_blue_plus` 1.36.8 vrací ze `startScan` po přípravě a založení timeru, nikoli po celých 20 sekundách. Tato metoda poté navíc čeká až 20 s na svůj completer. Chybu samotného startu pouze zaloguje a k čekání přesto pokračuje.
3. Zastaví globální scan a zruší lokální scan subscription. Bez kandidáta vrací `scanCompleted=true`, `deviceFound=false`. Pro kandidáta zkusí připojení s timeoutem 15 s a `autoConnect=false`. Neúspěch připojení má vlastní `connectionError` a `connected=false`.
4. Načte služby. Při chybě discovery zavolá `_safeDisconnect`, ale ve výsledku ponechá `connected=true`: značí již uskutečněné připojení, nikoli stále živé spojení. `connectionError` vysvětlí selhání discovery.
5. Projde všechny objevené charakteristiky, shromáždí jejich UUID a podle prefixu vybere poslední nalezené `OneMinuteReading`, `PatchStatus` a `SecurityCommands`. Nemá zde nový úplný důkaz výrobce nebo bezpečnostního protokolu.
6. U OneMinute nejprve zavolá `setNotifyValue(true)` a až potom založí listener. První událost, včetně `[]`, dokončí completer. Čeká nejvýš 10 s; timeout vrátí `[]`, nikoli výjimku. Odběr ruší vnitřní `finally`. Neprázdná data vypíše v hex, ale nepřevede je na glukózu.
7. Pokud existuje PatchStatus, samostatně zapne jeho odběr, čeká nejvýš 5 s a vypíše případná data. Tento packet neukládá do hlavního `rawNotificationBytes`, které patří OneMinute. Jeho chybu pouze loguje.
8. Best effort odpojí zařízení, shodí flag a vrátí výsledkový model. Log „Disconnected“ vzniká i po pomocníkovi, který chybu odpojení pohltí; není to nové nezávislé potvrzení fyzického výsledku.

### Jak číst pasivní výsledek

| Situace | Podstatná pole a meze |
|---|---|
| Opakovaný start stejné větve | Výchozí DTO a samostatný log `Already scanning`; nejde o nový scan |
| Oprávnění odmítnuté nebo adaptér vypnutý | Výchozí `scanCompleted=false`, `deviceFound=false`, `connected=false`; vysvětlení v logu |
| Scan bez shody | `scanCompleted=true`, `deviceFound=false` |
| Připojení selhalo | `deviceFound=true`, `connected=false`, `connectionError` |
| Discovery selhalo po připojení | `connected=true` jako historie připojení, následný pokus o odpojení a `connectionError` |
| OneMinute chybí nebo jeho blok selhal | `subscriptionError` je nenulový text; není tím prokázána konkrétní autentizační příčina |
| První OneMinute event je `[]` nebo nastal jeho timeout | Bytes jsou prázdné, nikoli `null`; bez další chyby může `authRequired` vrátit `false` i bez měření |
| PatchStatus se podaří, OneMinute nikoli | Patch obsah se pouze vypíše; hlavní OneMinute výsledek tím není nahrazen |

Getter `authRequired` používá jen `subscriptionError != null || (connected && rawNotificationBytes == null)`. Catch v OneMinute větvi zahrnuje nejen odmítnuté zapnutí notifications, ale i chybu dalších kroků včetně `cancel` ve `finally`. Zdrojový log „This confirms: auth is required“ proto nepředstavuje potvrzení příčiny. Podrobnosti a nulové či prázdné varianty popisuje [DTO reference](../reference/mobile/libre3-ble-zakladni-tok.md#symbol-2ba835e011db6f95).

## Multi experiment krok za krokem

1. Nastaví lokální running flag, vymaže log a přes `updateStatus` ohlásí `Checking permissions`. Helper nejprve uloží DTO a potom synchronně zavolá callback. Chyba callbacku není zachycená a může přerušit postup ještě před resetem flagu.
2. Po oprávnění a adaptéru založí nefiltrovaný scan. Každou přesnou MAC přidá do `seenMacs` pro potlačení opakovaného diagnostického výpisu, ale výběr kandidáta posuzuje i u opakovaného výsledku. Obecný výpis zařízení a manufacturer data jsou redacted; vybraná shoda vypisuje název a maskovanou adresu. Nejde o plošnou redakci všech logů.
3. Po scan setupu čeká pevně dalších 30 s, i když už kandidáta má. `scanDone` může dokončit, ale jeho `future` nikde nečeká. Potom zastaví globální scan a zruší lokální listener. Bez kandidáta hlásí `Failed`; chybu startu scanu předtím jen zalogoval.
4. Připojí první vybrané zařízení s timeoutem 15 s, uloží `_multiDevice` a založí listener stavu spojení. Vrácenou subscription tohoto listeneru ale neuloží do seznamu pro pozdější úklid. Discovery chyba vyvolá best effort odpojení a `Failed` report.
5. Ze služeb vytvoří mapu známých UUID prefixů. Pro každý prefix zůstane jediná charakteristika: pozdější shoda nahradí předchozí. Z této mapy přeskočí položky bez `notify` i `indicate`, u zbytku zkusí `setNotifyValue(true)` a založí hodnotové listenery evidované v `_notifSubs`.
6. Vypíše počty setupů, předá `Waiting` a čeká pevně 60 s. První event čekání nezkrátí. Každý event zvyšuje lokální počet, vypisuje raw bytes a předává nový `Receiving` status s hex, labelem a délkou.
7. Po čekání vytvoří závěrečný report `Receiving` nebo `Connected (no data)` s `connected=true`. Záměrně neodpojuje a flag ponechá do úklidu. Tento konec nemá novou kontrolu, zda spojení mezitím opravdu nezaniklo.

### Vybrané charakteristiky nejsou celý GATT

Mapa používá deset prefixů pro OneMinuteReading, PatchStatus, PatchControl, HistoricalData, ClinicalData, EventLog, FactoryData, SecurityCommands, ChallengeData a CertificateData. Neznámá UUID se do ní nedostanou. Více charakteristik stejného prefixu nepřidá více položek a ty bez notify/indicate se nezkoušejí. Výrok logu „Subscribing to ALL data characteristics“ tak znamená pouze průchod touto omezenou mapou. Nejde o důkaz odběru všech dat senzoru.

`subscribeOk` se zvyšuje po úspěšném `setNotifyValue(true)` před registrací listeneru. Není to počet platných glykémií ani průběžná kontrola stále aktivních odběrů. `notifCount` počítá hodnotové události včetně prázdných. Lokálně přečtený `onValueReceived` předává úspěšné read odpovědi i notifications pro dané zařízení a charakteristiku; tento driver sám tyto read operace nevolá, ale callback původ události nerozlišuje.

### Stavové zprávy se neslučují

Každý nový `Libre3MultiReceiverStatus` má své defaulty. Event může přijít už během zakládání dalších odběrů. Následující `Waiting` report přitom nevyplní `notificationCount`, takže UI může dočasně dostat 0 navzdory lokálnímu počtu událostí. Naopak event report nevyplní počty subscriptions, a proto je v něm default 0. Čísla z různých fází nejsou automaticky jeden průběžně sloučený stav.

Také formát pole `lastPacketHex` záleží na produceru: event callback předá samotný hex, závěrečný report předá poslední celý logový `msg`, tedy label, délku a hex. Samotný název pole negarantuje jednotný strojově parsovatelný formát.

Listener `connectionState` při hodnotě `disconnected` spustí úklid bez čekání a okamžitě předá nový report `Disconnected` s textem `Sensor disconnected`. Primární dependency ale poskytuje stav spojení **naší aplikace**, včetně počáteční cache nebo výchozího disconnected. Text „by sensor“ ze zdroje neurčuje iniciátora; stejné hlášení může doprovodit naše ruční odpojení.

Ruční úklid ani odpojení nezruší starý pevně čekající producer. Ten může později přepsat stav na `connected=true` a znovu zavolat původní callback. Jde o mez statické implementace, nikoli o zaznamenaný incident na telefonu. [První část vysvětluje přesný rozsah úklidu](libre3-ble-zivotni-cyklus.md#tři-různé-úklidy).

## Časové a chybové hranice

| Část | Explicitně zadaná doba v driveru | Co tato doba neomezuje |
|---|---|---|
| Pasivní scan | Plugin timeout 20 s a následné vlastní čekání do 20 s | Celé flow, oprávnění, všechny setup a úklid kroky |
| Pasivní připojení | Connect timeout 15 s | Celé discovery a dva odběry |
| OneMinute / PatchStatus | Čekání na první event do 10 / 5 s | Předchozí zapnutí notifications a pozdější cancel |
| Multi scan | Plugin timeout 30 s a explicitní delayed 30 s po setupu | Další připojení, discovery a subscriptions |
| Multi připojení / příjem | Connect timeout 15 s, potom později pevné delayed 60 s | Celkovou délku metody, stav po ručním odpojení a životnost všech listenerů |

Dependency má i vlastní dílčí kontrakty, například výchozí parametr timeoutu `setNotifyValue` 15 s. To z těchto metod nedělá jednu atomickou operaci s celkovým časovým limitem. Globální pluginový mutex start/stop neřeší logiku více driver instancí, mapování pointerů nebo generační platnost opožděných callbacků.

Kolem celého flow není společný `finally`. Jednotlivé chyby se buď převádějí na dílčí report, pouze logují, pohltí v helperu nebo propagují. Popis přesných větví není příslib bezpečného úklidu při libovolném selhání. Odpovídající menší gettery, DTO a úklidové funkce jsou popsány v první části, nikoli znovu vydány jako nové jednotky.

## Rozsah doložení

Tato část vlastní dvě úplné orchestrace, jejich vnořené helpery a callbacky a mapu polí/konstant třídy. Třídní karta propojuje tyto jednotky s první částí; nezavádí umělé funkce pro konstanty a nepřehodnocuje její již odděleně přečtené významy. Dokumentace neprováděla rádiové operace, import aplikace, AST, testy, sestavení, síťové volání ani kryptografické ověřování. Místní zdroj dependency je důkaz kontraktu čtené verze, nikoli důkaz verze v konkrétním APK, nasazení nebo klinické funkčnosti.
