# Libre 2 Plus BLE: laboratorní tok

[Úplná reference 37 jednotek](../reference/mobile/libre2plus-ble-fragmenty-a-lab.md) · [Technická příručka](README.md) · [Dřívější mobilní ochrany](../reference/mobile/mobilni-ochrany-r1-md.md)

`Libre2PlusBleDriver` je samostatný laboratorní nástroj vývojářské obrazovky Debug. Jeho smyslem je připojení, uchování surových BLE událostí a diagnostické pokusy. Není napojen jako `CgmSensorDriver` do běžného proudu `GlucoseReading` a zde nevytváří databázové záznamy glykémie. Popis vychází z aktuálního zdroje přečteného 5. listopadu 2026; žádný BLE, NFC ani kryptografický pokus nebyl spuštěn.

## Kde tok začíná

Debug vytváří instanci pro přímé nebo vedené připojení, zobrazuje log a nabízí diagnostický vzorek, dva další handshaky a analýzu paketů. Při nahrazení instance a při opuštění stránky volá `dispose`. Samostatný `performHandshake` nemá v prohledaném `mobile/lib` doložené vnější volání; Debug používá `performAesHandshake` a `performA1Handshake`. `SensorRegistry` tento driver uvádí pouze v TODO komentáři, což není registrace funkčního produkčního zdroje.

Metody `connectDirect`, `_processFullPacket`, `performAesHandshake` a `performA1Handshake` byly popsány dříve v [referenci mobilních ochran](../reference/mobile/mobilni-ochrany-r1-md.md). Zde slouží jako návaznost nově vysvětlených jednotek. Původní přejímka jejich celých těl se neopakuje. Stejně tak platformní bridge pro `decryptF002` slouží jen k vysvětlení argumentů a chyb; vlastní nativní AES algoritmus se tím znovu neověřuje.

## Spojení a GATT nejsou totéž

Connection listener nejprve zapisuje log a teprve poté změní `_connected` při stavu connected nebo disconnected. Ostatní stavy příznak nemění. `isConnected` čte tento místní příznak; nedotazuje se znovu systému a nekontroluje připravenost GATT. Lokálně použitý `flutter_blue_plus` 1.36.8 může connection stream začít hodnotou z cache nebo výchozím disconnected. Ani první událost proto sama neprokazuje právě provedené nové měření stavu systému.

`_setupGatt` bez zařízení vrací false. Po objevení služeb vybere poslední shodu podřetězce `fde3` nebo `ffe0`; uvnitř hledá varianty charakteristik `f001`/`ffe1` a `f002`/`ffe2`. Nejde o striktní rovnost celých UUID. Vlastnosti charakteristik loguje, ale nepoužívá je jako předběžnou podmínku. Existující reference před novým hledáním nečistí.

Pro nenulovou F002 zapne oznámení a přidá listener, potom totéž provede pro F001. Návratovou hodnotu `Future<bool>` z `setNotifyValue` sice awaituje, ale její bool nevyhodnocuje. Nalezená služba s chybějícími oběma charakteristikami může skončit výsledkem true. Výjimka discover/notify zde nemá vlastní catch a může zanechat částečně změněný stav nebo staré reference; další přihlášení nenahrazuje doložené zrušení starého subscription.

## Co se uloží z příchozí události

F002 listener sestaví text `hex`, místní čas `HH:mm:ss` a raw historii. `F002Packet` dostane kopii seznamu bajtů, zatímco do broadcast `f002Stream` odejde původní reference přijatého seznamu. Potom se zavolá assembler. Listener nemá délkový, CRC ani kvalitativní filtr. Podle skutečného lokálního pluginu obsahuje `onValueReceived` úspěšné výsledky čtení i oznámení; nejde výhradně o nové notifikace a tento stream zde nemá počáteční seed `lastValue`.

F001 listener ukládá kopii každé odpovědi, včetně prázdné. Text „Nonce/ACK received“ není kontrola formátu, ACK statusu ani shody s posledním požadavkem. `F002Packet` má jen tři povinná pole `String timestamp`, `String hex` a `List<int> bytes`. Konstruktor nekopíruje seznam a neověřuje soulad textu s bajty; ochranné kopie vytváří konkrétní volající.

<a id="calc-l2p-ble-fragment-assembly"></a>

## Sestavení fragmentů: vlastní technické pravidlo

`_handleF002Fragment` připojí celý vstup do bufferu. Dokud délka dosahuje alespoň 46 položek, odebere prvních 46, ponechá zbytek, uloží sestavený paket a zavolá dříve popsaný `_processFullPacket`. Při nenulovém klíči a nonce následně zahájí `_tryAesDecrypt` bez čekání. Větev pro dlouhý fragment pouze loguje; neprovádí druhé zpracování stejného kusu.

Ruční příklady **NOT_EXECUTED**: 20 + 18 + 8 položek vytvoří jeden kus délky 46; vstup délky 50 ponechá čtyři položky v bufferu; 92 položek může spustit dvě neawaitované AES diagnostiky. Jde o mechanické dělení seznamu, nikoli o ověření hranic zprávy. Chybí resynchronizace, CRC, pořadové číslo, časová mezera a kontrola původu. Výjimka po odebrání kusu nevrací buffer do původního stavu. Historie i buffer nemají zde zavedený celkový limit.

<a id="calc-l2p-feistel-experiment"></a>

## Feistelové pomocné výrazy

Jde o projektový experiment podle konkrétních bitových výrazů, nikoli potvrzený vendor standard nebo audit kryptografické bezpečnosti. Pevné vendor hodnoty jsou níže symbolicky `K0` až `K3`; původní literály ani zachycené datové vektory se zde neopisují. Všechny příklady jsou **NOT_EXECUTED**.

Příprava a čtyřbajtový tag navazují jako portovaná implementační cesta na již evidovaný [CALC-LIBRE-LAB-AUTH](../medicina/libre-laboratorni-pravidla.md#calc-libre-lab-auth). Tuto společnou část nepočítáme jako nový nezávislý auth algoritmus a neobnovujeme její Kotlin implementaci ani staré kontroly. Samostatným rozsahem této nové dokumentační identity je konkrétní Dart kompozice, osmibajtová little-endian expanze klíčového bloku a XOR prvních nejvýše osmi datových položek. Tím se nepotvrzuje shoda s výrobcem, kryptografická bezpečnost nebo klinická platnost.

`_u16(hi, lo)` odpovídá `((hi & 0xFF) << 8) | (lo & 0xFF)`. `_prepareVariables` potřebuje alespoň šest položek UID, ale tuto podmínku samo nekontroluje. Výstup tvoří čtyři slova, každé maskované `0xFFFF`:

```text
s1 = (u16(uid[5], uid[4]) + x + y) & 0xFFFF
s2 = (u16(uid[3], uid[2]) + K2) & 0xFFFF
s3 = (u16(uid[1], uid[0]) + 2*x) & 0xFFFF
s4 = (0x241A ^ K3) & 0xFFFF
```

`_op(value)` nejprve vezme `(value & 0xFFFF) >> 2`; je-li nastaven bit s hodnotou 1, provede XOR s `K1`, a pro bit s hodnotou 2 XOR s `K0`. Nakonec výsledek maskuje na 16 bitů. Podle [oficiální tabulky operátorů Dart](https://dart.dev/language/operators) má bitové `&` přednost před porovnáním rovnosti; tento jazykový kontext neověřuje správnost protokolu.

`_processCrypto` očekává čtyři vstupní slova. Po maskování vznikají postupně `r0 = op(input[0]) ^ input[3]`, `r1 = op(r0) ^ input[2]`, `r2 = op(r1) ^ input[1]` a `r3 = op(r2) ^ input[0]`; dále `r4 = op(r3)`, `r5 = op(r4 ^ r0)`, `r6 = op(r5 ^ r1)` a `r7 = op(r6 ^ r2)`. Z dvojic `r0/r4` až `r3/r7` vytvoří XOR slova `f1` až `f4` a vrátí je v pořadí `[f4, f3, f2, f1]`. Přesné maskování i pořadí jsou v [kartě metody](../reference/mobile/libre2plus-ble-fragmenty-a-lab.md#symbol-9a8cef67194eca94).

`feistelBlockDecrypt` z těchto čtyř slov vytvoří osm bajtů v pořadí little-endian a provede XOR nejvýše prvních osmi vstupních položek. Nezpracuje celý 46položkový rámec a vstupní hodnoty automaticky nemaskuje na bajt. Příprava UID proběhne i při prázdných datech, takže krátký UID může vyvolat indexovou chybu před vznikem prázdného výsledku.

`usefulFunction` použije stejnou přípravu s `sub` a volitelným `secretVal` typu `int` s existujícím výchozím polem `secret`. První dvě výstupní slova ještě XORuje s `0x4163` a `0x4344`, pak je vrátí jako čtyři little-endian bajty. Návrat není ACK senzoru ani potvrzení autorizace.

## Dva zkušební zápisy a callbacky dalších handshake cest

`performHandshake` bez F001 nebo při UID kratším než osm položek jen loguje a končí. Jinak zkouší délky 12 pro variantu A a délky 20 pro variantu B. Před každou vynuluje uloženou odpověď, awaituje zápis s odpovědí a tři sekundy čeká. B se zkusí i po přítomné odpovědi A. Kontroluje se pouze null odpovědi pro log; samotný závěrečný „complete“ nepotvrzuje platný protokol, AES relaci ani nastavení klíče. B používá `Random()`, nikoli deklarované `Random.secure()`.

Nově popsaný listener pod dříve přijatým AES handshakem přijme prefix `0x21` a délku alespoň devět. Z položek 1–8 dokončí nonce completer; délka 9–11 také vyhoví, dodatečné status bajty při délce alespoň 12 pouze loguje. Timeout `callback` po logu vyhodí `TimeoutException`; věta o jiné aplikaci v logu nezjišťuje skutečnou příčinu.

Listener pod A1 handshakem ukládá i prázdné odpovědi. První filtr požaduje pouze neprázdnost a první položku `0xA2`, takže projde i jednopoložkový seznam. Druhý vyžaduje délku alespoň devět a první položku jinou než `0xA2`; nevyžaduje prefix `0x21`. Jeho alternativa `isEmpty` je při této délce nedosažitelná. Žádný z těchto callbacků nemá vlastní generační identifikátor požadavku.

`setPatchInfo` ukládá kopii bez ověření formátu nebo původu. Debug může předat rozebraný NFC text i vestavěný náhradní diagnostický vzorek. Název pole sám nezaručuje, že argument pochází z právě čteného senzoru.

<a id="calc-l2p-aes-diagnostic-candidates"></a>

## AES diagnostika a číselní kandidáti

`aesDecryptF002` při null klíči či nonce vrátí null. Jinak předá přes `MethodChannel` jména `decryptF002` klíč, šifrované bajty, nonce a aktuální counter. Dart nenastavuje vlastní kontrolu délky, autentizace ani generace relace. Po návratu platformy zvýší counter a teprve potom převádí výsledek na `Uint8List`. Nesprávný návratový typ tedy může skončit null po již zvýšeném counteru; chyba platformy před návratem jej touto větví nezvýší.

Dva neawaitované požadavky mohou před dokončením prvního odeslat stejnou hodnotu counteru. Čekající odpověď může doběhnout po odpojení nebo změně relace; chybí generační ochrana. Nativní bridge přijímá byte arrays a counter jako `Int`, vlastní chybu vrací jako `BLE_CRYPTO_ERROR`. Tento popis neobnovuje význam nativního šifrovacího algoritmu ani nedokládá interoperabilitu.

`_tryAesDecrypt` zkouší little-endian dvojice na offsetech 2, 0 a 6 podle dostupné délky. Pro každou dvojici odpovídá číslo výrazu `raw = (b0 & 0xFF) | ((b1 & 0xFF) << 8)`, pak `mgdl = raw / 10.0` a `mmol = mgdl / kMgdlNaMmol`, kde sdílená konstanta ve zdroji má hodnotu 18.0. U offsetu 2 se dvojice loguje vždy, pokud jsou alespoň čtyři bajty; striktní interval `40 < mgdl < 400` přidá jen značku „GLUCOSE“. Alternativní offsety zapisují číselný kandidát pouze v tomto intervalu. Rovnost 40 nebo 400 nevyhoví.

To je vlastní laboratorní interpretace možných offsetů. Neověřuje správnou polohu glykémie, integritu, jednotky protokolu ani klinickou použitelnost. Výsledek zůstane v logu; nevznikne `GlucoseReading`, DAO zápis nebo léčebné doporučení.

## Historie, analýza a ukončení

`logStream` a `f002Stream` jsou broadcast proudy bez replay historie. Historie zůstává v samostatných veřejných seznamech. `_log` neprovádí univerzální maskování zpráv; diagnostický text může obsahovat surové údaje a následný Debug export je samostatná cesta. Tato dokumentace export neprovedla a zachycené identifikátory či klíčové literály nepřebírá.

`analyzeF002Packets` při prázdných raw fragmentech končí „No fragments“. Jinak porovná množinu `hex` stringů: pokud existují sestavené pakety, použije ty; jinak raw fragmenty. Jedna odlišná hodnota znamená „STATIC“, ostatní „CHANGING“. Nejde o klinický trend ani ověření správného dešifrování. `_bytesToHex` používá minimální šířku dva znaky; syntetická hodnota 256 by měla text `100`, není tedy sama odmítnuta nebo zkrácena na bajt.

| Ukončení | Na co čeká | Co zůstává nebo může doběhnout |
| --- | --- | --- |
| `disconnect()` | postupně na tři uložené cancellation a pokus o odpojení zařízení | Při chybě první cancellation nemusí dojít k dalšímu úklidu. Po běžném úspěšném resetu zůstává PatchInfo, UID, nalezené UUID služby a historie. Čekající platformní úlohy nemají generační zrušení. |
| `dispose()` | nevrací dokončovací `Future`, cancellation, `disconnect` i close zahajuje bez await | Nenuluje pole, klíče ani příznak spojení. Pozdní `callback` může zkusit zápis do zavřeného controlleru. |

`hasAesSession` testuje pouze nenulový klíč a nonce; dvě prázdné `Uint8List` by také vyhověly. Po connection callbacku disconnected mohou tyto hodnoty zůstat. `isConnected` naopak může bez resetu po `dispose` stále vracet true. Proto jsou to dva oddělené místní příznaky s omezeným významem.

`testAssembleAndDecrypt` je diagnostická metoda se třemi pevnými zachycenými seznamy. Ručně je spojí a zavolá starší `_processFullPacket`, obchází však `_handleF002Fragment` i AES dekódování a neobsahuje assertion. Existence názvu „test“ ani očekávané hodnoty v logu není záznam úspěšného běhu. Původní zachycené hodnoty nejsou součástí zdejších příkladů.
