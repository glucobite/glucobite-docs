# Syntetické NFC pero a místní zápis

[Jak se mock liší od fyzického čtení](../../technika/mock-nfc-pero.md) · [Reference](../README.md) · [Společný kontrakt pera](pero-kontrakt-typy-adaptery.md)

`MockNfcPenDriver` je syntetická implementace rozhraní pera. Při výslovném zavolání `readDoses()` generuje dávky a před vrácením je předá místnímu DAO k vložení. Není to čtení přiloženého pera ani pouhý návrat neuložených ukázkových objektů.

Výklad čtyř vlastních jednotek odpovídá zdroji `mobile/lib/core/drivers/mock_nfc_pen_driver.dart` přečtenému 5. listopadu 2026. Žádný ovladač, databáze, NFC nebo aplikace nebyly spuštěny. Pevné testovací owner/serial/name hodnoty se neopisují; jejich role je vysvětlena symbolicky. Všechny příklady jsou **NOT_EXECUTED**.

## Pole a dostupnost

| Pole | Typ a vlastnost | Význam |
| --- | --- | --- |
| `_dao` | `final InsulinDoseDao` | tatáž závislost dodaná povinným pojmenovaným parametrem `dao` |
| `_uuid` | `final Uuid` | inicializováno výrazem `const Uuid()`; metoda generuje klíče přes `v4()` |
| `_random` | `final Random` | inicializováno se zdrojovým pevným seedem; jeho hodnotu zde neopisujeme |

Final pole brání výměně reference, nikoli změně vnitřního stavu generátoru. DI vytváří ovladač s místním `insulinDoseDao` a registruje jej jako singleton konkrétního typu. Při cíleném hledání nebyl nalezen další přímý consumer tohoto mock typu. Nalezené běžné skenovací cesty ve wizardu, sheetu a Debug používají `NovoPen6NfcDriver`. Tato omezená návaznost neprokazuje nemožnost libovolného nepřímého volání.

## Přehled jednotek

- [`MockNfcPenDriver`](#symbol-60fa7e46a6aa16e9)
- [`MockNfcPenDriver.new`](#symbol-918a59436a48a4d1)
- [`MockNfcPenDriver.type`](#symbol-02d082906c5f003e)
- [`MockNfcPenDriver.readDoses`](#symbol-80451d3c450c8dad)

<a id="symbol-60fa7e46a6aa16e9"></a>

## `MockNfcPenDriver`

**Identita:** `SYMBOL-60fa7e46a6aa16e9`. **Umístění:** `mock_nfc_pen_driver.dart:11–70`.

```dart
class MockNfcPenDriver extends InsulinPenDriver {
```

**Účel.** Syntetická implementace rozhraní pera, která vytváří dávkové DTO a při výslovném čtení je předává místnímu DAO.

**Vstupy a typy.** Tři final pole: InsulinDoseDao _dao, Uuid _uuid a Random _random. DAO se dodává konstruktorem; UUID generátor a pevně seedovaný Random vznikají inicializací instance.

**Výsledek.** Instance typu InsulinPenDriver se třemi vlastními členy: konstruktor, getter type a readDoses. Samotná deklarace žádný seznam nevrací.

**Průběh.** Kompozit vlastní všechny tři členy a tři pole. Neobsahuje NFC API, detekci fyzického pera ani obecný importní postup. Konkrétní DI registrace existuje; nalezené běžné skenovací UI používá jinou třídu NovoPen6NfcDriver.

**Chyby a meze.** Deklarace nemá chybový nebo disponibilitní stav. Selhání persistence patří do kontraktu readDoses, nikoli do getteru typu.

**Návaznosti.** injection.dart571–572 vytváří a registruje concrete singleton MockNfcPenDriver. Jiné přímé reference na tento typ nebyly cíleným hledáním v mobile/lib nalezeny; to není důkaz nemožnosti libovolného dynamického volání.

**Vedlejší účinky.** Samotné vyhlášení třídy nemá IO účinek. Konstruktor inicializuje závislosti a pomocné objekty; až readDoses vytváří syntetické záznamy a volá DAO.

**Čas a souběh.** Instance drží proměnlivý stav Random. Třída nemá vlastní dispose, timer, stream, zámek, účetní generaci nebo lifecycle fyzického NFC.

**Ruční příklad MOCK-PEN4-01 — NOT_EXECUTED.** Pouhá deklarace MockNfcPenDriver nevyvolá NFC ani zápis; při výslovném readDoses by syntetické záznamy naopak byly předány DAO.

<a id="symbol-918a59436a48a4d1"></a>

## `MockNfcPenDriver.new`

**Identita:** `SYMBOL-918a59436a48a4d1`. **Umístění:** `mock_nfc_pen_driver.dart:12–12`.

```dart
MockNfcPenDriver({required InsulinDoseDao dao}) : _dao = dao;
```

**Účel.** Vytváří mock ovladač s výslovně dodanou místní persistencí.

**Vstupy a typy.** Povinný pojmenovaný nenulovatelný parametr InsulinDoseDao dao, bez výchozí hodnoty. Žádný owner, serial, čas, seed ani nastavení účtu se předat nedají.

**Výsledek.** Nová instance MockNfcPenDriver, držící stejnou referenci dao v _dao.

**Průběh.** Při inicializaci instance vzniká const Uuid a Random se zdrojovým pevným seedem; seedová číselná hodnota se neopisuje. Initializer _dao = dao neklonuje DAO.

**Chyby a meze.** Žádná vlastní validace DAO, zachytávání chyby nebo náhradní instance. Konstruktor zde nezkouší dostupnost DB či NFC.

**Návaznosti.** injection.dart571 předává insulinDoseDao a následující řádek registruje tentýž mock pod jeho concrete typem.

**Vedlejší účinky.** Uloží referenci DAO a inicializuje stav UUID/Random objektů. Nevolá insertBatch, nevytváří dávky, nečte aktuální účet a nezačíná fyzickou komunikaci.

**Čas a souběh.** Každá instance má svůj Random stav; opakované čtení téže instance jej dál spotřebovává. Vlastní constructor nemá await ani zámek.

**Ruční příklad MOCK-PEN4-02 — NOT_EXECUTED.** Hypotetický DAO A je předán konstruktoru. Vznikne instance s toutéž referencí A; constructor sám insertBatch nevolá a nečte přihlášený účet.

<a id="symbol-02d082906c5f003e"></a>

## `MockNfcPenDriver.type`

**Identita:** `SYMBOL-02d082906c5f003e`. **Umístění:** `mock_nfc_pen_driver.dart:18–19`.

```dart
PenType get type => PenType.mock;
```

**Účel.** Označuje tuto implementaci jako mock v typovém rozhraní pera.

**Vstupy a typy.** Bez parametrů; nečte hardware, účet, historii ani DAO.

**Výsledek.** PenType.mock při každém vyhodnocení. Žádné null, Future nebo prázdný seznam.

**Průběh.** Přímé vrácení enum konstanty, bez podmínky a bez mapování z fyzického modelu.

**Chyby a meze.** Nemá vlastní chybovou větev, fallback ani dostupnostní kontrolu; úspěšné čtení getteru nedokládá úspěch readDoses.

**Návaznosti.** Implementuje InsulinPenDriver.type; DI registrace samotný getter nevolá. PenTypeExtension.selectableTypes mock nenabízí a supportsNfc pro něj není true.

**Vedlejší účinky.** Bez změny Random, generování UUID, zápisu DAO, NFC nebo síťové komunikace.

**Čas a souběh.** Časově nezávislá enum hodnota; nevyjadřuje čerstvost záznamu ani připojení zařízení.

**Ruční příklad MOCK-PEN4-03 — NOT_EXECUTED.** Getter type přečtený bez přiloženého pera vrátí PenType.mock; není důkazem dostupnosti NFC nebo úspěšného čtení.

<a id="symbol-80451d3c450c8dad"></a>

## `MockNfcPenDriver.readDoses`

**Identita:** `SYMBOL-80451d3c450c8dad`. **Umístění:** `mock_nfc_pen_driver.dart:24–69`.

```dart
Future<List<InsulinDose>> readDoses() async {
```

**Účel.** Připravuje syntetickou dávkovou sadu a před jejím vrácením požádá místní DAO o hromadné vložení.

**Vstupy a typy.** Bez parametrů; používá držené DAO, Random a Uuid, jediný zachycený DateTime.now a pevné mock fixture metadata. Aktuální uživatel nebo pero nejsou vstupem.

**Výsledek.** `Future<List<InsulinDose>>`. Při úspěchu DAO vrátí původní nově vytvořený měnitelný seznam DTO v pořadí generování; při chybě není úspěšný seznam vrácen.

**Průběh.** Počet 3 + nextInt(3) dává 3–5 položek. Pro každou se od jediného now odečte nextInt(24) hodin a nextInt(60) minut. nextBool vybere rapid/long a částku (2 + nextInt(10)).toDouble, nebo (6 + nextInt(20)).toDouble: syntetické celé hodnoty 2–11 či 6–25 U, bez klinického významu. Sestaví DTO, připojí do seznamu a vytvoří companion. DTO nese zvolený pevný typ/název, mock zdroj, pevný serial a v4 idempotencyKey; subtype/note zůstanou podle přijatého DTO null. Companion dostává další samostatné v4 localUuid, pevný mock userId, kopie dávkových polí, isDeleted=false, pending syncStatus a stejné now jako lokální vznik/změnu. Po smyčce jednou awaituje insertBatch(companions), pak vrátí doses.

**Chyby a meze.** Bez vlastního catch, retry, náhradního prázdného seznamu, deduplikace, upsert nebo rollback protokolu. Chyba při přípravě či při await DAO projde do Future. DAO kontext dokládá batch.insertAll, nikoli nové ověření atomické DB transakce či serverového přijetí.

**Návaznosti.** Implementuje základní rozhraní. Konkrétní mock je v DI registrován, ale v prohledaném zdroji nebyl nalezen jeho další přímý consumer. Nalezené UI readDoses volá NovoPen6NfcDriver, ne tento mock.

**Vedlejší účinky.** Spotřebuje Random stav, čte hodiny, generuje dva UUID na položku a předá celou sadu companionů DAO. Zápis má pevnou testovací vlastnickou hodnotu a pending označení; metoda nevyhledá přihlášený účet a nepotvrzuje serverový sync. Neprovádí NFC nebo síť.

**Čas a souběh.** Jeden now sdílejí všechny položky i createdAtLocal/updatedAtLocal. Offset může být nulový a nejvýše 23 h 59 min, pořadí není chronologicky tříděné. Pevný seed nefixuje hodiny ani UUID. Více souběžných volání nemá vlastní lock/busy/cancel/timeout/generation; opakování nevytváří stejné idempotency keys podle původní dávky.

**Ruční příklad MOCK-PEN4-04 — NOT_EXECUTED.** Hypotetická chyba DAO při insertBatch způsobí chybu Future readDoses, nikoli úspěšný seznam či náhradní prázdno. Při úspěchu se vrátí vytvořený seznam po jednom batch volání; opakování tvoří nové UUID a není zde deduplikováno.

## Co z tohoto výkladu neplyne

Číselné rozsahy generátoru nejsou doporučené dávky, validace léčby ani údaj z pera. Úspěšné místní vložení není potvrzení synchronizace serveru, správnosti vlastnictví nebo fyzického importu. Přijaté algoritmy DAO, skutečného NFC a obecného kontraktu se zde znovu nepřejímají.
