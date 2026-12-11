# Libre 3 NFC: Dart orchestrace a rozbor odpovědi

[Technická příručka](README.md) · [Reference 15 jednotek](../reference/mobile/libre3-nfc-orchestrace-a-odpovedi.md) · [První část: adaptéry a metadata](libre3-nfc-adaptery-a-metadata.md) · [Oddělený BLE tok](libre3-ble-pasivni-multi.md)

Tato část doplňuje zbývající Dart logiku stejného ovladače. První část už vysvětluje nativní adaptéry, metadata scan a výsledkové modely; její jednotky se zde neopakují. **Výsledek DTO** je pouze datový objekt předaný mezi funkcemi. Úspěch jedné fáze, platný kontrolní součet, uložení PIN, připojení BLE a získání glykémie jsou různé události. Výklad vznikl ručním čtením zdroje. Všechny uvedené příklady jsou **NOT_EXECUTED**; žádný NFC příkaz, senzor, test ani aplikace se při dokumentování nespustily.

## Jak se do této cesty vstupuje

Skutečným volajícím `scanAndActivate` je `DebugPage._scanLibre3Eu`. Tři tlačítka vybírají automatickou volbu, explicitní `0xA0` nebo explicitní `0xA8`. Samotná route `/debug` je chráněna `kDebugMode`. To není nový přezkum celé debug obrazovky nebo důkaz konkrétního APK.

Caller nejdřív čte volitelný text identifikátoru. Neprázdný text zkusí převést přes `int.tryParse`; neúspěch zobrazí a skončí. Úspěšně převedenou hodnotu uloží do nastavení ještě před NFC. Při prázdném vstupu použije `getOrCreateLibre3AccountId`. Tento identifikátor předá jako `receiverId`; z názvu nelze odvodit ověření LibreView účtu. Ovladač sám nečte přihlášeného uživatele ani server a nekontroluje rozsah čísla.

Nová instance má vlastní `_lastScanResult`, ale všechny instance sdílejí pluginovou NFC session. Single-session aktivace tento metadata slot nemění. Statický nativní kanál představuje další cestu, popsanou v první části; Dart algoritmus níže není nové ověření nativního AES, handshake nebo vendor protokolu.

## Dva příkazy v jednom discovered callbacku

1. `scanAndActivate` ověří obecnou dostupnost NFC. Při nedostupnosti vrátí neúspěšný DTO. Úvodní `onStatus` je zavolán před ochranným `try`; pokud callback vyhodí výjimku, nepřevede se zde na failure DTO.
2. Zaregistruje ISO 15693 session a čeká na její setup. Teprve po něm začne nejvýše 30 s čekání na completer. Tento limit tedy není úplný čas od vstupu do metody.
3. Objevený tag musí být převoditelný na `NfcVAndroid`. Callback vyšle první tříbajtový příkaz `0x02, 0xA1, 0x7A`.
4. Pokud odpověď začíná `0xA5` a má nejméně 28 bajtů, vezme posledních 24 informačních bajtů před dvěma závěrečnými CRC bajty. Při shodě místního CRC použije stav na indexu 14. Jiná neprazdná odpověď s nulovým bitem 0 a délkou nad 17 může dodat stav z indexu 17 bez této CRC kontroly.
5. Nezadaný příkaz má výchozí `0xA0`; stav 1 jej mění na `0xA8`, ostatní stavy na `0xA0`. Explicitní argument má přednost a není validován jen na tyto dvě hodnoty. Chyba první odpovědi nebo jejího CRC se zapíše do logu, ale sama nezabrání druhému příkazu.
6. Callback sestaví čas v celých sekundách od epochy minus jedna a receiver identifikátor jako dva 32bitové little-endian úseky. Bere dolní bity, takže záporné či větší číslo samo nevyvolá doménové odmítnutí. K osmi parametrickým bajtům připojí místní CRC; celý příkaz má 13 bajtů. Příkaz se ukládá do jediného bajtu.
7. Druhý přenos proběhne před `stopSession`. Parser zpracuje jeho odpověď. Callback pak čeká na stop a případně dokončí completer výsledkem doplněným o použitý identifikátor, příkaz a log.

Jde o skutečně aktivní větev, ne o pouhé čtení štítku. Chyba po vyslání příkazu nepředstavuje vrácení senzoru do předchozího stavu. Žádný fyzický účinek nebyl v této dokumentační práci ověřen.

### Čas, chyby a souběh

Plugin deklarovaný v lock souboru jako `nfc_manager 4.1.1` očekává `void Function(NfcTag)`. Zaregistrované tělo je přesto asynchronní; dispatcher nečeká na jeho `Future`. Vlastní tělo většinu svých chyb převádí na DTO, ale nemá generační značku, zámek ani ochranu proti opakovanému přenosu z dalšího callbacku. Kontrola `isCompleted` chrání pouze opakované dokončení completeru.

Při vypršení 30 s timeout handler zkusí ukončit sdílenou session a vrátí failure DTO. Na `stopSession` sám čeká bez dalšího časového limitu. Nezruší již spuštěné callbacky a nedokončí původní completer. Pozdní producer může pokračovat, i když už caller dostal timeout. Nejde o pozorovaný incident ani tvrzení o chování konkrétního telefonu.

Při chybě běžného `stopSession` může i dříve úspěšný parser skončit ve failure větvi. Chybový handler se pokusí o další stop a jeho výjimku ignoruje. Metoda nemá vlastní opakování druhého příkazu, reset transportu nebo účetní oddělení. Obecná dostupnost NFC také nepotvrzuje Android NFC-V kompatibilitu tagu.

## Co přesně znamená rozebraná odpověď

Parser nejdřív odmítne původní odpověď kratší než dva bajty. Potom odstraní všechny úvodní `0xA5`; samé padding bajty jsou chyba. Zbytek rozdělí na flag a data.

| Podmínka | Skutečná větev |
|---|---|
| Flag je přesně `0x01` | Chyba; kód z prvního data bajtu, případně 0 |
| Nebyl žádný `0xA5` a flag má nastavený bit 0 | Chyba podle stejného popisku |
| Jiný flag, ale méně než 16 data bajtů | Chyba délky |
| Neodmítnutý flag a alespoň 16 data bajtů | Rozbor prvních 16 bajtů; další bajty se ignorují |

Není zde obecný požadavek `flag == 0`. Například `0x02` bez paddingu nebo `0x03` po paddingu může při dostatečné délce pokračovat. To je doslovná podmínka kódu, nikoli schválený formát odpovědi zařízení.

Prvních šest data bajtů vytvoří adresu v opačném pořadí, uppercase hex a dvojtečky. Následující čtyři tvoří PIN. Další čtyři jsou 32bitové little-endian sekundy a vznikne UTC `DateTime`. Závěrečné dva v této šestnáctici se porovnají s místním CRC prvních čtrnácti bajtů.

**Neplatné CRC samo nezmění `success` na `false`.** Při ostatních průchozích podmínkách vrátí parser `success=true` a současně `crcValid=false`. Odpověď není svázána s očekávaným UID, účtem nebo časovým intervalem. Použitý receiver identifikátor a příkaz jsou ve výsledku jen převzaté argumenty, nikoli potvrzené údaje přečtené ze senzoru.

Skutečný Debug caller při `result.success` uloží nenulový PIN a adresu do nastavení, zobrazí také CRC, ale nepoužije jej jako gate. Při úspěchu, nenulové adrese a stále připojeném widgetu může zahájit již odděleně dokumentovaný BLE multi-receiver tok. Neověřujeme znovu jeho algoritmy a z této návaznosti nelze dovodit přenos glykémie.

**Příklad — NOT_EXECUTED:** syntetická odpověď má flag 0, dostatek dat a úmyslně nesouhlasné CRC. Zdroj očekává úspěšný rozbor s `crcValid=false`. Tato dvojice hodnot není protimluv dokumentace; popisuje rozdíl mezi rozborem formátu a místní CRC informací.

## Starší rozdělená první fáze

`sendFirstCommand` má vlastní dostupnost, session a completer. Posílá pouze `0xA1`. V aktuálním `mobile/lib` nebylo nalezené externí volání této metody. Její `success` neznamená kompletní aktivaci.

Validní A5 patchInfo může dodat stav a doporučený příkaz. Při chybné CRC se metadata neuloží, ale fáze nemusí být neúspěšná. Prázdná odpověď nebo chybový flag může po úspěšném stop rovněž skončit `success=true`. Výjimky obsahující text `TagLost`, `tag was lost` nebo `IOException` nastavují `tagLost=true` a dovolují návrat úspěšného fázového DTO i bez response. Text není důkaz resetu senzoru. Ostatní chyby nebo selhání stop mohou vrátit neúspěch.

Starší `_attemptPinExtraction` nezahajuje vlastní session. Sestaví 13bajtový příkaz, pošle jej přes předaný transport a použije stejný parser. Parametr `tagId` se v jeho těle nepoužívá. O opakování může rozhodnout již přijatý deprecated `_processTag`: při nezadaném příkazu může zkusit nejprve A0 a po neúspěchu s nenulovým textem chyby A8. To není retry uvnitř single-session metody. První část také zachovává samostatný nález o neúčinném `skipFirstCommand`.

## Lokální helpery a demonstrační klíč

`_libre3StateName` a `_activationErrorDescription` pouze mapují čísla na text. Neznámý kód má popisný fallback. Příkazová rada uvnitř B1 popisku je doslovný text programu, ne nový pokyn této příručky. Helper sám nic neopakuje ani nepřepíná.

Legacy `_fnv32Hash` začíná nulou, používá `String.codeUnitAt`, tedy UTF-16 code units. V každém kroku násobí přesně `0x811C9DC5`, maskuje na 32 bitů a potom provede XOR s code unit; výsledek opět maskuje. Název a komentář neopravňují zaměnit tento násobitel za obvyklou jinou FNV konstantu. Nebylo provedeno srovnání s cizím vendor algoritmem.

`_crc16` začíná `0xFFFF`. Pro každý bajt zpracuje bity od indexu 0 do 7, porovná je XOR s horním bitem akumulátoru, posune akumulátor doleva s maskou a při výsledném bitu 1 XORuje `0x1021`. Reference uvádí přesný postup. Nevzniklo tím ověření referenčních vektorů či protokolu.

`deriveEncryptionKey` je zdrojově deprecated demonstrační cesta. Chybějící UID nebo patchInfo vrátí `null`; prázdné, ale přítomné buffery pokračují. Použije pevný výslovně nereálný placeholder jako HMAC-SHA256 klíč, spojí UID a patchInfo a vrátí prvních 16 bajtů digestu. Nemá vlastní catch. V aktuálním `mobile/lib` nebylo nalezené externí volání. Takto vzniklý buffer není doložený klíč pro senzor, autentizace ani souhlas s použitím.

## Rozsah ověření

[Reference](../reference/mobile/libre3-nfc-orchestrace-a-odpovedi.md) obsahuje vlastní úplnou signaturu, větve, vedlejší účinky a konkrétní nevykonaný příklad pro každou z 15 jednotek. Třída má kompozitní mapu 31 členů a 10 externích DTO; přijaté jednotky z první části jsou datovaným kontextem, nikoli nově přezkoumanými funkcemi. Staré parserové/AST záznamy zůstávají historické a nebyly regenerovány.

Neposuzovala se klinická vhodnost, vendor kryptografie, původ skutečných identifikátorů ani kompatibilita konkrétního zařízení. Žádné skutečné PIN, adresy, receiver identifikátory či pacientská data zde nejsou příklady. Přesun mezi popsanými fázemi musí čtenář sledovat podle konkrétního návratového typu a podmínek volajícího.
