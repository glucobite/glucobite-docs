# LibreLinkUp: hodnota, jednotka a čas

[Reference](../README.md) · [Technický výklad](../../technika/libre-linkup-hodnota-a-cas.md) · [Serverový převod Libre](../../medicina/prijem-libre.md) · [Profilové a telefonní pásmo](../../technika/casove-pasmo-telefon-profil.md)

Společný mobilní modul odděluje převod hodnoty od rozpoznání času. Obsahuje enum, jednoduché DTO s konstruktorem, statický hodnotový parser a statickou časovou třídu se třemi metodami. Všech devět skutečných jednotek je popsáno samostatně. Tři DTO pole, tři konstanty a tři cache pole jsou uvedena pod svými vlastníky, bez vytváření dalších funkcí.

Rozsah `0.5–40.0 mmol/L` a pravidla přijímání jsou softwarové podmínky, nikoli zde schválená klinická doporučení nebo potvrzení přesnosti senzoru. Jednotkový faktor je již sdílený `kMgdlNaMmol=18.0`; tato reference nezavádí další převodní vzorec. Číselně přijatelná hodnota nemusí být čerstvé nebo správně časově určené měření.

Příklady jsou **NOT_EXECUTED** a rozlišují nežádoucí provider vstup od hypotetického přímého vytváření DTO. Parser, datumové konstruktory, timezone knihovna ani aplikace nebyly v tomto přezkumu spuštěny. Přečtené caller výřezy neznamenají nový úplný přezkum cloudové služby nebo alarmů.

## Přehled jednotek

| Jednotka | Druh | Karta |
|---|---|---|
| `LibreGlucoseUnit` | `enum` | [Popis](#symbol-914470adeb949df8) |
| `ParsedLibreGlucoseValue` | `class` | [Popis](#symbol-b236f348ae2a82df) |
| `ParsedLibreGlucoseValue.new` | `constructor` | [Popis](#symbol-2c9d8c0cf37a60c0) |
| `LibreLinkUpGlucoseParser` | `class` | [Popis](#symbol-87d6497a87b3508a) |
| `LibreLinkUpGlucoseParser.parse` | `method` | [Popis](#symbol-b56b330ad8b5f507) |
| `LibreAbbottTimestamp` | `class` | [Popis](#symbol-68b3904a80d40648) |
| `LibreAbbottTimestamp._location` | `method` | [Popis](#symbol-92601a2dd5f9f8be) |
| `LibreAbbottTimestamp._fromWallClock` | `method` | [Popis](#symbol-fcef55afa3fc2c84) |
| `LibreAbbottTimestamp.parse` | `method` | [Popis](#symbol-bc33699b71ca7b6e) |

<a id="symbol-914470adeb949df8"></a>
## `LibreGlucoseUnit`

**Umístění:** `mobile/lib/core/services/libre_link_up_glucose_parser.dart:5–5`.

```dart
enum LibreGlucoseUnit { mmolPerL, mgPerDl }
```

Enum má přesně hodnoty `mmolPerL` a `mgPerDl`; wire kódy `0` a `1` k nim přiřazuje parser, nikoli samotná enum deklarace.

**Účel:** Pojmenovává deklarovanou jednotku přijímaného LibreLinkUp měření.

**Vstupy a typy:** Žádné vlastní parametry; hodnoty `mmolPerL` a `mgPerDl`.

**Výstup:** Hodnota enumu `LibreGlucoseUnit` uložená v DTO.

**Postup a větve:** Parser při unitCode 0 volí mmolPerL a při 1 mgPerDl. Enum neobsahuje další kód, převod, lokalizaci ani automatické načtení preference.

**Volající a souvislosti:** LibreLinkUpGlucoseParser.parse a pole ParsedLibreGlucoseValue.unit.

**Vedlejší účinky:** Samotný enum nic nekonstruuje ani nevrací null; pouze pojmenovává dvě jednotky. Nemění cache, úložiště, stream ani alarm.

**Čas a souběh:** Synchronní metoda/konfigurace bez await, síťového nebo databázového I/O. Vlastní glykémie parser nesleduje čas, účet, senzor nebo probíhající cloudový request.

**Chyby a meze:** Neexistuje vlastní parser textové jednotky nebo výchozí fallback. Samotný enum nevaliduje čísla.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický unitCode=0 určí enum mmolPerL, i když čtenář jinde zvolil zobrazení mg/dL. Enum sám nic nepřepočítává.

<a id="symbol-b236f348ae2a82df"></a>
## `ParsedLibreGlucoseValue`

**Umístění:** `mobile/lib/core/services/libre_link_up_glucose_parser.dart:7–17`.

```dart
class ParsedLibreGlucoseValue {
```

### Pole a statické položky

| Název | Typ | Modifikátor | Povinnost nebo počáteční hodnota | Význam |
|---|---|---|---|---|
| `unit` | `LibreGlucoseUnit` | `final` | `required constructor argument` | Kód deklarované vstupní jednotky, ne preference zobrazení. |
| `valueMmol` | `double` | `final` | `required constructor argument` | Výsledná normalizovaná hodnota v mmol/L. |
| `valueMgdl` | `double` | `final` | `required constructor argument` | Výsledná hodnota v mg/dL; podle vstupu může být odvozená. |

**Účel:** Nese výslednou hodnotu současně ve dvou jednotkách a původně deklarovanou jednotku.

**Vstupy a typy:** Tři `final` pole uvedená v tabulce; všechna musí dostat constructor argument.

**Výstup:** Neměnná konfigurace DTO, bez časového údaje, trendu, účtu nebo senzorové identity.

**Postup a větve:** Třída pouze uchovává předané hodnoty. Typy double a enum samy neprokazují konečnost, správný poměr nebo průchod vstupní branou.

**Volající a souvislosti:** Vlastní constructor je použit na úspěšném konci LibreLinkUpGlucoseParser.parse. Foreground/history/background čtou hodnotová pole.

**Vedlejší účinky:** DTO uchovává tři final hodnoty předané konstruktorem; samo neprovádí převod, validaci, zápis, emisi streamu ani alarm.

**Čas a souběh:** Synchronní metoda/konfigurace bez await, síťového nebo databázového I/O. Vlastní glykémie parser nesleduje čas, účet, senzor nebo probíhající cloudový request.

**Chyby a meze:** Nemá validační constructor, error wrapper ani factory normalizaci. Hypotetické ruční vytvoření rozporného DTO nelze zaměnit za výstup parseru.

**Vlastní navazující jednotky:** [`ParsedLibreGlucoseValue.new`](#symbol-2c9d8c0cf37a60c0).

**Příklad / kontrola — NOT_EXECUTED:** Hypoteticky ručně vytvořené DTO může nést rozpornou dvojici hodnot, protože třída nevaliduje poměr; není to tvrzení, že takovou dvojici vrátil parser.

<a id="symbol-2c9d8c0cf37a60c0"></a>
## `ParsedLibreGlucoseValue.new`

**Umístění:** `mobile/lib/core/services/libre_link_up_glucose_parser.dart:8–12`.

```dart
const ParsedLibreGlucoseValue({
    required this.unit,
    required this.valueMmol,
    required this.valueMgdl,
  });
```

Úplný typovaný rozpis field-formálů:

```dart
const ParsedLibreGlucoseValue({
  required LibreGlucoseUnit unit,
  required double valueMmol,
  required double valueMgdl,
});
```

**Účel:** Vytváří DTO s explicitní jednotkou a oběma hodnotami.

**Vstupy a typy:** Povinné named argumenty `LibreGlucoseUnit unit`, `double valueMmol`, `double valueMgdl`; žádný z nich nemá default a nejsou nullable.

**Výstup:** Const-konstruovatelný `ParsedLibreGlucoseValue`.

**Postup a větve:** Field-formály přiřadí argumenty přímo do final polí. Constructor nic nepřepočítává ani nedoplňuje.

**Volající a souvislosti:** Normální vlastní cesta: návrat LibreLinkUpGlucoseParser.parse; další přímé vytváření v příkladu je jen hypotetický kontrakt.

**Vedlejší účinky:** Vytvoří ParsedLibreGlucoseValue a přímo přiřadí tři argumenty do final polí. Nemá větev s návratem null ani vlastní převod, zápis, emisi streamu nebo alarm.

**Čas a souběh:** Synchronní metoda/konfigurace bez await, síťového nebo databázového I/O. Vlastní glykémie parser nesleduje čas, účet, senzor nebo probíhající cloudový request.

**Chyby a meze:** Není vlastní kontrola rozsahu, konečnosti nebo vzájemné konzistence. Chybějící povinný argument není větev s vrácením null tohoto constructoru.

**Příklad / kontrola — NOT_EXECUTED:** Hypotetický přímý constructor potřebuje všechny tři argumenty. Předání záporného double nevyvolá vlastní validační větev constructoru; normální parser má jiné guardy.

<a id="symbol-87d6497a87b3508a"></a>
## `LibreLinkUpGlucoseParser`

**Umístění:** `mobile/lib/core/services/libre_link_up_glucose_parser.dart:22–78`.

```dart
abstract final class LibreLinkUpGlucoseParser {
```

### Pole a statické položky

| Název | Typ | Modifikátor | Povinnost nebo počáteční hodnota | Význam |
|---|---|---|---|---|
| `mgdlPerMmol` | `double` | `static const` | `kMgdlNaMmol = 18.0` | Alias jediné současné mobilní převodní konstanty. |
| `minMmol` | `double` | `static const` | `0.5` | Včetně dolní meze výsledného mmol/L, softwarová vstupní mez. |
| `maxMmol` | `double` | `static const` | `40.0` | Včetně horní meze výsledného mmol/L, nikoli osobní cílový interval. |

**Účel:** Poskytuje společnou statickou normalizaci a vstupní bránu hodnot LibreLinkUp.

**Vstupy a typy:** Vlastní tři konstanty a statická parse metoda. `abstract final` třída slouží jako jmenný prostor; neobsahuje vlastní instanční stav.

**Výstup:** Statická metoda vrací DTO nebo null; není síťovou službou.

**Postup a větve:** Sdílí kMgdlNaMmol 18.0 a dvě inkluzivní meze výsledného mmol/L. Jednotkové větve, přednost raw a konečnost vlastní metoda parse.

**Volající a souvislosti:** Foreground LibreLinkUpService, historie a background normalizace nad přijatými provider mapami.

**Vedlejší účinky:** Statický jmenný prostor zpřístupňuje tři konstanty a metodu parse. Samotná deklarace nekonstruuje DTO ani nevrací null; výsledek a případné chyby patří vlastní metodě parse.

**Čas a souběh:** Synchronní metoda/konfigurace bez await, síťového nebo databázového I/O. Vlastní glykémie parser nesleduje čas, účet, senzor nebo probíhající cloudový request.

**Chyby a meze:** Zdrojový komentář o fail-closed se nesmí přepsat na obecné never-throws: konverze a casty mají vlastní chybové meze.

**Vlastní navazující jednotky:** [`LibreLinkUpGlucoseParser.parse`](#symbol-b56b330ad8b5f507).

**Příklad / kontrola — NOT_EXECUTED:** Konstanty 18.0 a inkluzivní rozsah 0.5–40.0 popisují softwarový příjem. Nejsou osobním cílovým rozmezím a samotná třída nehlídá datum měření.

<a id="symbol-b56b330ad8b5f507"></a>
## `LibreLinkUpGlucoseParser.parse`

**Umístění:** `mobile/lib/core/services/libre_link_up_glucose_parser.dart:28–77`.

```dart
static ParsedLibreGlucoseValue? parse(Map<String, dynamic> measurement) {
```

**Účel:** Převede jednu provider mapu do číselných hodnot v mmol/L a mg/dL.

**Vstupy a typy:** Povinný `Map<String, dynamic> measurement`. Používá jen klíče `GlucoseUnits`, `Value` a `ValueInMgPerDl`; čas nebo účet si z mapy nevybírá.

**Výstup:** `ParsedLibreGlucoseValue?`; null při popsaných nevyhovujících větvích, případně propagace nezachycené chyby.

**Postup a větve:** GlucoseUnits musí být num; toInt a zpětné porovnání double odmítne neintegrální hodnotu. Jednotka 0 nejprve vyžaduje Value přes nullable num cast. Je-li sekundární raw mg/dL číselné a konečné, určí obě výsledná čísla z něj dělením 18.0; jinak použije rawMmol a násobení 18.0. Jednotka 1 vyžaduje ValueInMgPerDl přes num cast a dělí 18.0; Value se v této větvi nečte. Jiný unitCode vrátí null. Oba výsledky musí být konečné a mmol nesmí být pod 0.5 ani nad 40.0. Nezaokrouhluje; úspěch zachová enum deklarované jednotky.

**Volající a souvislosti:** Foreground _parseGlucoseMeasurement:744 chytá chyby do logu/null a samostatně filtruje timestamp/generaci. Historie:890 a background:3874 doplňují GlucoseUnits ze širšího response kontextu, pak aplikují vlastní ukládací/časové guardy.

**Vedlejší účinky:** Nové DTO/vrácení výsledku nebo null; žádný zápis, emise streamu, alarm nebo léčebná akce v této jednotce.

**Čas a souběh:** Synchronní metoda/konfigurace bez await, síťového nebo databázového I/O. Vlastní glykémie parser nesleduje čas, účet, senzor nebo probíhající cloudový request.

**Chyby a meze:** Chybějící/null matching field vede k null. Netypová String/bool hodnota v matching fieldu může selhat při as num?, není to stejná větev jako null. GlucoseUnits nemá finite guard před toInt. Vlastní try/catch není. Jednotka 0 s chybějícím Value nepřijme samotné validní raw. Nekontroluje shodu Value a raw, čerstvost, trend ani klinickou správnost.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické GlucoseUnits=0, Value=7 a ValueInMgPerDl=90 zvolí raw 90 a výsledek mmol/L=90/18. Value=7 nerozhodne o výsledku. Parser ani dávkování se nespouštěly.

<a id="symbol-68b3904a80d40648"></a>
## `LibreAbbottTimestamp`

**Umístění:** `mobile/lib/core/services/libre_link_up_glucose_parser.dart:100–192`.

```dart
abstract final class LibreAbbottTimestamp {
```

### Pole a statické položky

| Název | Typ | Modifikátor | Povinnost nebo počáteční hodnota | Význam |
|---|---|---|---|---|
| `_cachedZoneName` | `String?` | `static` | `null` | Poslední neprázdné zpracované jméno zóny, exact string. |
| `_cachedLocation` | `tz.Location?` | `static` | `null` | Nalezená lokace nebo negativní null výsledek. |
| `_cacheValid` | `bool` | `static` | `false` | Rozliší nepoužitou cache od již uloženého negativního výsledku. |

**Účel:** Sdílí převod Abbott časového textu s explicitním rozlišením absolutního času a wall-clock složek.

**Vstupy a typy:** Statická parse metoda a tři statická cache pole. Jméno IANA zóny předává caller jako nullable String.

**Výstup:** Obyčejný `DateTime?`; nedrží senzorovou identitu, účet nebo databázový klíč.

**Postup a větve:** parse vybírá formát, _fromWallClock konstruuje okamžik podle lokace nebo zařízení a _location zajišťuje kladnou/negativní cache a případnou inicializaci tz databáze. Všechny vlastní metody mají samostatné karty.

**Volající a souvislosti:** Foreground timestamp delegate:795 a background static delegate:2481; hodnotové a časové parsování jsou oddělené operace.

**Vedlejší účinky:** Případná inicializace tz databáze a změna pozitivní/negativní cache přes _location; žádné prefs uložení nebo čas systému.

**Čas a souběh:** Synchronní metoda/konfigurace bez await, síťového nebo databázového I/O. Statická cache a tz databáze patří aktuálnímu isolate, nemají vlastní account/generation klíč. Čerstvost/čas nyní tento helper nekontroluje.

**Chyby a meze:** Třída nezjišťuje skutečnou zónu Abbott účtu a sama nepotvrzuje čerstvost preference. Odlišná zóna zařízení/profilu, normalizace data a DST vyžadují konkrétní výklad; zde není univerzální záruka všech epoch.

**Vlastní navazující jednotky:** [`LibreAbbottTimestamp._location`](#symbol-92601a2dd5f9f8be), [`LibreAbbottTimestamp._fromWallClock`](#symbol-fcef55afa3fc2c84), [`LibreAbbottTimestamp.parse`](#symbol-bc33699b71ca7b6e).

**Příklad / kontrola — NOT_EXECUTED:** Dvě hypotetické isolate mají oddělená statická cache pole; třída sama nepotvrzuje profil ani skutečné pásmo Abbott účtu.

<a id="symbol-92601a2dd5f9f8be"></a>
## `LibreAbbottTimestamp._location`

**Umístění:** `mobile/lib/core/services/libre_link_up_glucose_parser.dart:107–126`.

```dart
static tz.Location? _location(String? zoneName) {
```

**Účel:** Najde IANA lokaci a memoizuje i neúspěšný lookup.

**Vstupy a typy:** Povinný poziční `String? zoneName`; null se musí předat explicitně. Čte statická cache pole a tz databázi aktuálního isolate.

**Výstup:** `tz.Location?`; null znamená, že caller použije fallback zařízení.

**Postup a větve:** Null/empty vrátí null bez přepsání cache. Při cacheValid a přesně stejném jménu vrátí uloženou lokaci včetně null. Jinak v try při prázdných locations inicializuje tz data a zavolá getLocation. Při chybě nastaví loc=null. Potom uloží jméno, lokaci i cacheValid=true a výsledek vrátí.

**Volající a souvislosti:** Pouze _fromWallClock; jde o privátní knihovní helper, nikoli síťové zjištění pásma.

**Vedlejší účinky:** Případná inicializace tz databáze a změna pozitivní/negativní cache přes _location; žádné prefs uložení nebo čas systému.

**Čas a souběh:** Synchronní metoda/konfigurace bez await, síťového nebo databázového I/O. Statická cache a tz databáze patří aktuálnímu isolate, nemají vlastní account/generation klíč. Čerstvost/čas nyní tento helper nekontroluje.

**Chyby a meze:** Netřimuje ani nenormalizuje velikost písmen názvu. Negativní stejný název se bez změny klíče znovu nehledá. Try pokrývá inicializaci/lookup, ne obecnou garanci libovolného okolního prostředí.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické neznámé neprázdné jméno zóny skončí negativní cache s null. Opakování přesně stejného jména vrátí cache bez dalšího lookupu.

<a id="symbol-fcef55afa3fc2c84"></a>
## `LibreAbbottTimestamp._fromWallClock`

**Umístění:** `mobile/lib/core/services/libre_link_up_glucose_parser.dart:131–151`.

```dart
static DateTime _fromWallClock(
    int year,
    int month,
    int day,
    int hour,
    int minute,
    int second,
    String? zoneName,
  ) {
```

**Účel:** Vyloží kalendářní složky jako wall-clock zadané lokace nebo zařízení.

**Vstupy a typy:** Sedm povinných pozičních argumentů: `int year`, `int month`, `int day`, `int hour`, `int minute`, `int second`, `String? zoneName`. Žádné milisekundy, offset nebo DST-choice argumenty.

**Výstup:** Obyčejný `DateTime` s lokální reprezentací zařízení; při známé lokaci vychází okamžik z TZDateTime epoch.

**Postup a větve:** Získá _location. Null lokaci vyřeší přímo DateTime(year,...,second). Jinak v try vytvoří tz.TZDateTime s kalendářními složkami, vezme millisecondsSinceEpoch a vytvoří DateTime.fromMillisecondsSinceEpoch bez UTC flagu. Při chybě tohoto bloku vrátí obyčejný DateTime constructor zařízení.

**Volající a souvislosti:** Obě naivní větve LibreAbbottTimestamp.parse; offsetový isUtc výsledek tento helper obchází.

**Vedlejší účinky:** Případná inicializace tz databáze a změna pozitivní/negativní cache přes _location; žádné prefs uložení nebo čas systému.

**Čas a souběh:** Synchronní metoda/konfigurace bez await, síťového nebo databázového I/O. Statická cache a tz databáze patří aktuálnímu isolate, nemají vlastní account/generation klíč. Čerstvost/čas nyní tento helper nekontroluje.

**Chyby a meze:** Není vlastní přísná kontrola kalendářních rozsahů ani výběr první/druhé opakované DST hodiny. Fallback DateTime constructor v null větvi i catch návratu není uvnitř další ochrany. Konečný vzhled místního času není totéž jako zachovaná původní zóna objektu.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické zoneName=null volí DateTime constructor zařízení. Známá lokace vytvoří epochu přes TZDateTime a vrátí obyčejný DateTime, nikoli objekt s uchovanou IANA lokací.

<a id="symbol-bc33699b71ca7b6e"></a>
## `LibreAbbottTimestamp.parse`

**Umístění:** `mobile/lib/core/services/libre_link_up_glucose_parser.dart:156–191`.

```dart
static DateTime? parse(String ts, {String? zoneName}) {
```

**Účel:** Rozpozná ISO nebo lokální americký Abbott timestamp a vrátí časový objekt.

**Vstupy a typy:** Povinný `String ts`, volitelný named `String? zoneName` s defaultem null. Nečte hodiny, prefs, server ani účet přímo.

**Výstup:** `DateTime?`; nepoužitelná manuální větev vrátí null, ale přesné hranice catch nejsou obecné never-throws.

**Postup a větve:** Nejprve DateTime.tryParse. Nenulový isUtc výsledek vrátí přímo; naivní ISO znovu vyloží přes _fromWallClock z roku/měsíce/dne/hodiny/minuty/sekundy, takže nepředá milisekundy ani mikrosekundy. Při neúspěchu ISO v try splituje doslovnou mezerou. Vyžaduje aspoň dvě části a přesně tři datové i časové tokeny. Třetí část převede na uppercase, další části neověřuje. Int.parse vezme měsíc/den/rok a hodinu/minutu/sekundu. PM s hodinou pod 12 přičte 12, AM s 12 nastaví 0; jiný suffix hodinu nemění. Pak vrací _fromWallClock. Chyba manuální větve nebo nerozpoznaný tvar vede k null.

**Volající a souvislosti:** LibreLinkUpService._parseAbbottTimestamp předává _canonicalTz z preference. Background _parseAbbottTimestampBg předává nullable zoneName, získané z prefs při zpracování. Future/stáří kontrolují callery, nikoli tento helper.

**Vedlejší účinky:** Případná inicializace tz databáze a změna pozitivní/negativní cache přes _location; žádné prefs uložení nebo čas systému.

**Čas a souběh:** Synchronní metoda/konfigurace bez await, síťového nebo databázového I/O. Statická cache a tz databáze patří aktuálnímu isolate, nemají vlastní account/generation klíč. Čerstvost/čas nyní tento helper nekontroluje.

**Chyby a meze:** Není univerzální trim, jediná whitespace tokenizace, locale parser nebo vlastní přísné ověření data. Dvojité/okrajové mezery mohou dát neplatné prázdné tokeny. ISO větev je před manuálním try a _fromWallClock má vlastní přesný catch rozsah. Bez offsetu není zde explicitně doložena volba pro DST gap/fold; negarantuje parity epoch se serverovým parserem.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické naivní ISO s milisekundami se rekonstruuje jen z celých sekund. Offsetový isUtc výsledek se vrátí přímo se svou přesností; zoneName jej dál nepřekládá.
