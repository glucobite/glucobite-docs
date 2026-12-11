# Libre3: statické deklarace a historické odvození klíče

Tato reference doplňuje sedm individuálních kontraktů pomocníku `Libre3KeyDerivation`. Čtený zdroj je `mobile/lib/core/drivers/libre3_key_derivation.dart`, vlastní bezpečné struktury byly dočteny dne 5. listopadu 2026. [Technická návaznost a pravidlo kompozice](../../technika/libre3-key-derivation.md) oddělují experimentální placeholder od přijatého nativního kontextu.

Již přijatý [parser UID](mobilni-ochrany-r1-md.md#symbol-fe21e9d1a3286783) má nezměněný otisk celého souboru a jeho tělo zde není znovu přijímáno. [Základní BLE tok](libre3-ble-zakladni-tok.md) zůstává pouze omezeným caller kontextem. Žádný klíč, certifikátový vektor ani skutečný identifikátor se do této dokumentace nekopíruje. Chráněné literal hodnoty nebyly posuzovány; jejich přesné zdrojové řádky zastupují pracovní otisky.

## Skupinově popsané deklarace

Třída má 28 statických deklarací. Nejde o 28 nových funkcí. Názvy a role pocházejí z kódu; nejsou potvrzením vendor specifikace nebo úspěšného připojení. Následující tabulka záměrně nepřenáší pevné UUID, certifikátové ani paketové bajty.

| Člen | Typ a deklarace | Role a omezení |
|---|---|---|
| `bleUuidBase` | `String`, `static const` | Základ identifikátorů vlastního BLE protokolu. |
| `uuidDataService` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidPatchControl` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidPatchStatus` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidOneMinuteReading` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidHistoricalData` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidClinicalData` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidEventLog` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidFactoryData` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidSecurityService` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidSecurityCommands` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidChallengeData` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `uuidCertificateData` | `String`, `static const` | Identifikátor deklarované služby či charakteristiky; konkrétní hodnota zůstává chráněná. |
| `cmdEcdhStart` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdLoadCertData` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdLoadCertDone` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdCertAccepted` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdAuthorized` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdChallengeLoadDone` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdSendCert` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdCertReady` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdKeyAgreement` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdEphemeralLoadDone` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdEphemeralKeyReady` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdEcdhComplete` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `cmdAuthorizeSymmetric` | `int`, `static const` | Pojmenovaný celočíselný kód příkazu; deklarace sama jej neposílá. |
| `packetDescriptors` | `List<List<int>>`, `static const` | Osm deklarovaných tříprvkových deskriptorů; soukromé bajty nejsou přeneseny. |
| `appCertificate0` | `Uint8List`, `static final` | Jedno skutečné pole se 162 literal prvky, vytvořené jako mutable Uint8List. Komentář o dvou certifikátech nepotvrzuje druhé pole ani validitu certifikátů. |

Pevné hodnoty nejsou výsledkem měření. Pole `appCertificate0` je `final`, ale obsah seznamu tím není obecně neměnný. Žádný název `ClinicalData` nebo `Authorized` nepotvrzuje klinickou platnost či úspěšnou autorizaci.

<a id="symbol-abb9f29ed09fd62e"></a>

## Libre3KeyDerivation

```dart
class Libre3KeyDerivation
```

**Účel:** Sdružuje statické deklarace protokolu a malé pomocné metody, které používá experimentální BLE driver.

**Vstupy a typy:** Samotná třída nemá veřejný konstruktor. Obsahuje 28 deklarací: 13 String identifikátorů, 13 int příkazů, jednu `List<List<int>>` tabulku a jednu final Uint8List.

**Výstup:** Přístup ke statickým členům; instance není potřebná pro metody ani konstanty. Názvy protokolu nejsou důkazem podpory skutečného senzoru.

**Průchod:** Soukromý prázdný konstruktor, statické metody odvození a formátování, dva parsovací helpery a konstantní placeholder politika. Přijatý parseSensorUid je pouze odkázaný kontext, ne nový význam v tomto balíku.

**Vedlejší účinky:** Sama deklarace neotevírá BLE/NFC, síť ani storage. appCertificate0 se vytváří z pevného seznamu do Uint8List; final zakazuje náhradu pole, nikoli změnu jeho bajtů.

**Chyby a meze:** Komentáře o certifikátech a ECDH/AES postupu nejsou ověřením vendor protokolu. Chráněné literal hodnoty se nepřezkoumávají; kontrakty jednotlivých metod rozlišují null a propagované chyby.

**Čas, souběh a životnost:** Neobsahuje vlastní timer, stream, account generation ani dispose. Statické členy nejsou vázány k uživatelskému účtu nebo konkrétnímu spojení.

**Skutečné volání:** Libre3BleDriver používá jednotlivé helpery pro placeholder příznak, formát klíče a _tryDeriveKey. Debug UID caller přejímá již popsaný parseSensorUid.

**Příklad L3KEY7-01 — NOT_EXECUTED:** Třída nevyvolá síť ani autentizaci sama; field final appCertificate0 neznamená neměnné bajty Uint8List.

Tato karta je přehledem členů a vlastnictví. Celé tělo třídy se nekopíruje; zahrnuje chráněné řádky a přijatý parser mimo tento nový významový rozsah.

<a id="symbol-2936948252770210"></a>

## Libre3KeyDerivation._

```dart
Libre3KeyDerivation._()
```

**Účel:** Brání běžnému veřejnému vytvoření instance této statické pomocné třídy.

**Vstupy a typy:** Pojmenovaný soukromý konstruktor _ bez parametrů, defaultů a instance polí; není veřejným konstrukčním rozhraním.

**Výstup:** Případná instance v rámci stejné Dart knihovny; zvenčí se používají static členy.

**Průchod:** Tělo je prázdné a nemá inicializační seznam. Neukládá certifikát k senzoru ani nenastavuje session.

**Vedlejší účinky:** Nemá vlastní I/O, log ani volání kryptografie.

**Chyby a meze:** Neobsahuje validaci ani catch. Soukromost názvu je pravidlo knihovny Dart, nikoli ochrana tajného materiálu.

**Čas, souběh a životnost:** Synchronní konstruktor bez asynchronních úloh a bez vlastního dispose.

**Skutečné volání:** V omezeném vyhledání mobile/lib a mobile/test není externí instanční caller; běžní nalezení callerové používají static metody.

**Příklad L3KEY7-02 — NOT_EXECUTED:** Veřejný caller nemá konstruktor Libre3KeyDerivation.new; obsluhuje statické členy.

Doslovný vlastní výřez bez skutečných vstupních hodnot:

```dart
  Libre3KeyDerivation._();
```

<a id="symbol-e98c137caebbd76b"></a>

## Libre3KeyDerivation.deriveKey

```dart
static Uint8List? deriveKey(Uint8List sensorUid, Uint8List patchInfo)
```

**Účel:** Sestaví historický experimentální kandidát klíče z prefixů NFC vstupů pomocí pevného placeholderu.

**Vstupy a typy:** Dva nenull Uint8List vstupy sensorUid a patchInfo. Minimálně osm a šest bajtů; přebytečné bajty se nepoužijí. Pevný šestnáctibajtový placeholder je chráněná opaque hodnota.

**Výstup:** Null při kterémkoli krátkém vstupu. Jinak nová Uint8List s prvními 16 bajty HMAC-SHA256 digestu. Není to potvrzený session klíč senzoru.

**Průchod:** Ověří minimální délky, vytvoří identity délky14, zkopíruje prvních8 UID a prvních6 patchInfo, vytvoří Hmac(sha256, placeholderMasterKey), převede identity a kopíruje digest prefix0–16.

**Vedlejší účinky:** Alokuje místní buffer, placeholder a výslednou kopii. Samotné vstupy nemění, nekomunikuje se senzorem ani neukládá výsledek do persistentního úložiště.

**Chyby a meze:** Nemá vlastní try/catch; případné chyby závislosti či alokace zde nejsou překládány na null. Komentář deprecated není @Deprecated anotace ani runtime blokace a neposkytuje bezpečnostní důkaz.

**Čas, souběh a životnost:** Celý vlastní průchod je synchronní bez await, času nebo account/session generation. Výsledek závisí jen na dvou použitých prefixech a opaque pevném placeholderu.

**Skutečné volání:** Přijatý Libre3BleDriver._tryDeriveKey volá helper po úspěchu dvou parserů a ukládá výsledek do _derivedKey. Tento caller se zde znovu algoritmicky nepřejímá.

**Příklad L3KEY7-03 — NOT_EXECUTED:** UID7 nebo patch5 vrací null; delší vstupní suffix se nepoužije. Očekávání nevypočítává žádný HMAC ani klíč.

Bezpečný nedoslovný výřez: pevné literal řádky jsou nahrazené markerem, nejde o spustitelnou ukázku.

```dart
  static Uint8List? deriveKey(Uint8List sensorUid, Uint8List patchInfo) {
    if (sensorUid.length < 8 || patchInfo.length < 6) {
      return null;
    }

    final identity = Uint8List(14);
    identity.setRange(0, 8, sensorUid);
    identity.setRange(8, 14, patchInfo);

    final placeholderMasterKey = Uint8List.fromList([
// [PROTECTED FIXED LITERAL ROW OMITTED — NONLITERAL EXCERPT]
// [PROTECTED FIXED LITERAL ROW OMITTED — NONLITERAL EXCERPT]
    ]);

    final hmacSha256 = Hmac(sha256, placeholderMasterKey);
    final digest = hmacSha256.convert(identity);

    return Uint8List.fromList(digest.bytes.sublist(0, 16));
  }
```

<a id="symbol-eecd24889927a549"></a>

## Libre3KeyDerivation.parsePatchInfo

```dart
static Uint8List? parsePatchInfo(String hexString)
```

**Účel:** Převede první šest dvojic upraveného textu na šestibajtové patchInfo.

**Vstupy a typy:** Nenull String hexString. Odstraní všechny dvojtečky a whitespace pomocí RegExp; nemá požadavek přesně dvanácti hex znaků v celém vstupu.

**Výstup:** Uint8List délky6 po úspěšném parsování, jinak null. Přebytečný suffix po prvních12 očištěných znacích ignoruje.

**Průchod:** V try vyčistí vstup, krátký text vrátí jako null, vytvoří šestibajtový buffer a šestkrát zavolá int.parse na dvouznakovém výřezu s radix16. Catch vrátí null.

**Vedlejší účinky:** Vytvoří nový String a Uint8List; nemění zdrojový text ani službu a nic neloguje.

**Chyby a meze:** Nejde o globální regex hex-validaci. int.parse podle oficiálního kontraktu přijímá znaménko; Uint8List ukládá nízkých8 bitů, takže vhodná znaménková dvojice nemusí vést k null. Neplatná dvojice v prvních12 vrací null, neplatný suffix se neparsuje.

**Čas, souběh a životnost:** Synchronní metoda bez await, času, účtu nebo zámku. Neověřuje původ dat, vlastnictví senzoru ani kryptografickou pravost.

**Skutečné volání:** Libre3BleDriver._tryDeriveKey po načtení uložených textů. Výstup se předává deriveKey, pokud ani parser UID nevrátil null.

**Příklad L3KEY7-04 — NOT_EXECUTED:** Symbolický platný12znakový prefix plus nehex suffix se přijme; neplatná dvojice uvnitř prvních12 vede k null. Signed dvojice může int.parse přijmout a Uint8List normalizuje nízkých8 bitů.

Doslovný vlastní výřez bez skutečných vstupních hodnot:

```dart
  static Uint8List? parsePatchInfo(String hexString) {
    try {
      final cleaned = hexString.replaceAll(RegExp(r'[:\s]'), '');
      if (cleaned.length < 12) return null;
      final bytes = Uint8List(6);
      for (var i = 0; i < 6; i++) {
        bytes[i] = int.parse(cleaned.substring(i * 2, i * 2 + 2), radix: 16);
      }
      return bytes;
    } catch (_) {
      return null;
    }
  }
```

<a id="symbol-52ace288d86150b4"></a>

## Libre3KeyDerivation.isPlaceholderKey

```dart
static bool isPlaceholderKey()
```

**Účel:** Vrací deklarovanou stálou placeholder politiku tohoto experimentálního helperu.

**Vstupy a typy:** Žádné parametry a žádné čtení konkrétního klíče, účtu nebo sensor state.

**Výstup:** Bool true při každém volání. Neprovádí detekci podle obsahu odvozených bajtů.

**Průchod:** Jednovýrazová metoda přímo vrátí true. Nemá žádnou podmínku ani kryptografické volání.

**Vedlejší účinky:** Žádný vlastní zápis, alokace klíče nebo komunikace se zařízením.

**Chyby a meze:** Bez vlastní chybové větve. True není výsledek kryptografického testu a nesmí být vydáváno za validaci dat.

**Čas, souběh a životnost:** Synchronní, bez stavu a časové závislosti. Nemění se po deriveKey ani po připojení.

**Skutečné volání:** Přijatý Libre3BleDriver.hasRealKey vrací negaci a přehled skenu ukládá stejný placeholder příznak. Tyto významy zůstávají beze změny.

**Příklad L3KEY7-05 — NOT_EXECUTED:** Před i po nastavení libovolného derivedKey vrátí helper true; přijatý BLE hasRealKey používá negaci.

Doslovný vlastní výřez bez skutečných vstupních hodnot:

```dart
  static bool isPlaceholderKey() => true;
```

<a id="symbol-b7ca7d51144827e6"></a>

## Libre3KeyDerivation.keyToHex

```dart
static String keyToHex(Uint8List key)
```

**Účel:** Zformátuje zadané bajty do hexadecimálního textu s dvojtečkami mezi bajty pro diagnostické použití.

**Vstupy a typy:** Nenull Uint8List key, bez omezení délky a bez požadavku na skutečný klíč. Každý člen je int v rozsahu unsigned8.

**Výstup:** String s dvěma lowercase hex znaky na každý bajt a dvojtečkami mezi bajty; prázdný vstup dává prázdný řetězec. Pro n > 0 bajtů má délku 3n − 1.

**Průchod:** Volá map s callbackem převodu do radix16 a doplnění zleva na šířku2, potom join s dvojtečkou jako oddělovačem. Výsledek zachovává pořadí vstupu.

**Vedlejší účinky:** Vytváří diagnostický řetězec, ale sám neloguje ani neprovádí I/O. Nejde o maskování, šifrování nebo hash.

**Chyby a meze:** Neobsahuje vlastní catch, validaci protokolu ani omezení citlivosti výstupu. Caller je odpovědný za případné další zobrazení nebo logování.

**Čas, souběh a životnost:** Synchronní průchod, výsledek není pohled do původního bufferu. Žádný čas, generace nebo kontrola účtu.

**Skutečné volání:** Libre3BleDriver vytváří derivedKeyHex v přehledu skenu a _tryDeriveKey tento formát používá ve vlastním debugPrint. Žádný skutečný výstup nebyl otevřen.

**Příklad L3KEY7-06 — NOT_EXECUTED:** Syntetický buffer s bajty 0, 15 a 255 by dal text 00:0f:ff. Prázdný buffer dává prázdný řetězec; pro n > 0 bajtů má výstup 3n − 1 znaků. NOT_EXECUTED, žádný skutečný klíč nebyl použit.

Doslovný vlastní výřez bez skutečných vstupních hodnot:

```dart
  static String keyToHex(Uint8List key) {
    return key.map((b) => b.toRadixString(16).padLeft(2, '0')).join(':');
  }
```

<a id="symbol-dc2509124f09d164"></a>

## Libre3KeyDerivation.keyToHex.@map:1

```dart
String Function(int b)
```

Jde o cílový rozvinutý typ callbacku; fyzická closure používá neanotovaný parametr.

**Účel:** Převede jeden bajt na dva lowercase hex znaky jako součást mapování.

**Vstupy a typy:** Parametr b typu int z Uint8List. Cílová funkce má typ String Function(int b); fyzická closure ponechává parametr bez anotace.

**Výstup:** String z b.toRadixString(16).padLeft(2, zero znak). Při těchto uint8 vstupech má dvě pozice.

**Průchod:** Nejprve base16 text a potom levé doplnění. Není zde jiná větev, I/O ani kryptografický výpočet.

**Vedlejší účinky:** Alokuje formátovací řetězec bez úpravy původního bajtu nebo bufferu.

**Chyby a meze:** Nemá vlastní catch ani maskování. Šířka2 je doplnění, nikoli obecné zkracování libovolně dlouhého int textu.

**Čas, souběh a životnost:** Synchronní callback se vyhodnotí při spotřebě map iterace navazujícím join; nevrací Future.

**Skutečné volání:** Jediný zde vlastněný caller je map v Libre3KeyDerivation.keyToHex.

**Příklad L3KEY7-07 — NOT_EXECUTED:** Symbolický jednociferný hex výsledek dostane levý nulový znak; nejde o test se skutečným klíčem.

Doslovný vlastní výřez bez skutečných vstupních hodnot:

```dart
    return key.map((b) => b.toRadixString(16).padLeft(2, '0')).join(':');
```
