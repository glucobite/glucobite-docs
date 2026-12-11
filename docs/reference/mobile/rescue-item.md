# RescueItem: katalogová hodnota a JSON kontrakt

Vlastník oblasti: odpovědný modul mobilu nebo backendu. Stav: původní těla a individuální významy úplně přezkoumány a nezávisle zkontrolovány 24.10.2026;bez nového aplikačního,SQL nebo klinického důkazu.

**ID modulu:** `MOD-RESCUE-ITEM`. Přehled uzavírá zbývající deklarace celého souboru `mobile/lib/domain/entities/rescue_item.dart` po samostatně zdokumentovaném významu `RescueItem.gramsFor` (`SYMBOL-fb656a13ade37176`). Tyto kontextové funkce se znovu nezapočítávají.

**Rozsah ověření:** celé vlastní tělo modulu a níže uvedené individuální významy; pouze statické čtení původního zdroje. Žádný nový aplikační, SQL, telefonní nebo klinický test. Komentáře o schválení či léčebných účincích nejsou samostatný důkaz.

**Zdroj SHA256:** `aec342cf76a4db86275046acdb9617284813a59f3f58732cfe58aab068a2f01d`.

Výpočtový kontext je existující [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md). Původ gramáže a typ jsou metadata záznamu; zdejší identita nepředstavuje nezávislé klinické potvrzení léčby.

<a id="symbol-86a92f422918d06f"></a>

## `CarbType`

**ID:** `SYMBOL-86a92f422918d06f`. **Druh:** `enum`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:12–37`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
enum CarbType
```

**Účel:** Vymezuje mobilní typy sacharidu a jejich pevné wire tokeny.

**Vstupy:** Čtyři enum hodnoty glucose,sucrose,mixed,other; každá má final String wire.

**Výstup:** Jedna enum identita a token pro JSON; není výpočet absorpce.

**Postup:** Hodnoty mapují 1:1 na stejnojmenné stringy. Const konstruktor uloží wire; fromWire zajišťuje normalizované načtení.

**Vedlejší účinky:** Bez IO a bez měnitelného stavu.

**Chyby a meze:** Názvy ani zdrojové komentáře nedokládají klinické tempo účinku; enum sám nevaliduje složení výrobku ani dávku sacharidů.

**Návaznosti:** RescueItem.carbType a jeho JSON převody; dialog čte carbType.wire pro záznam.

**Čas a souběh:** Statická typová doména bez časového stavu; identity enumu zůstávají oddělené od itemKey.

<a id="symbol-53be391a759db08f"></a>

## `CarbType.new`

**ID:** `SYMBOL-53be391a759db08f`. **Druh:** `constructor`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:22–22`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
const CarbType(this.wire)
```

**Účel:** Uloží pevný wire token při vytvoření enum hodnoty.

**Vstupy:** this.wire: String při deklaraci enumu.

**Výstup:** Const enum hodnota s final wire.

**Postup:** Inicializační parametr přiřadí wire; tělo ani další guardy nejsou.

**Vedlejší účinky:** Pouze inicializace immutable enumu.

**Chyby a meze:** Samotný konstruktor token nečistí; použití je omezené deklarací enum hodnot, nikoli veřejnou továrnou na libovolný vstup.

**Návaznosti:** Čtyři deklarace CarbType hodnot v témže enumu.

**Čas a souběh:** Const inicializace, bez runtime účtu/času/zámku.

<a id="symbol-883afa1ceb825742"></a>

## `CarbType.fromWire`

**ID:** `SYMBOL-883afa1ceb825742`. **Druh:** `method`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:27–36`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
/// Fail-open: neznámý/prázdný řetězec → [CarbType.other]. Nikdy nehází —
  /// tohle je záznam léčby hypoglykémie, ne validace formuláře.
  static CarbType fromWire(String? value)
```

**Účel:** Dekóduje nullable wire string na některou mobilní enum hodnotu.

**Vstupy:** value: String?; null i prázdný vstup jsou povolené.

**Výstup:** CarbType.other při null/prázdném/neznámém tokenu; jinak odpovídající enum.

**Postup:** value?.trim().toLowerCase(); guard null/isEmpty; prochází CarbType.values a porovnává t.wire==v; fallback other.

**Vedlejší účinky:** Bez IO; vrací existující enum hodnotu.

**Chyby a meze:** Pro typovanou String? smlouvu nemá explicitní throw. Nezaměňovat s veškerým RescueItem.fromJson: jeho as String? může vyhodit typovou výjimku ještě před voláním. Od serverového normalize_carb_type se liší výsledkem null/prázdné.

**Návaznosti:** RescueItem.fromJson:158.

**Čas a souběh:** Synchronní bez cache a času.

<a id="symbol-788c4bfe8deb98ba"></a>

## `CarbsSource`

**ID:** `SYMBOL-788c4bfe8deb98ba`. **Druh:** `class`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:39–55`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
class CarbsSource
```

**Účel:** Seskupuje pevné mobilní tokeny původu gramáže a pomocnou klasifikaci odhadu.

**Vstupy:** Statické stringy declared,catalog,estimated; private prázdný konstruktor.

**Výstup:** Konstanty pro transport a bool isEstimate; nemá instance pole s gramáží.

**Postup:** declared je jediný token vracející false z isEstimate; ostatní hodnoty včetně null vracejí true.

**Vedlejší účinky:** Žádné IO; konstanta nemění stav katalogu či léčby.

**Chyby a meze:** Token je tvrzení o původu, nikoli nové ověření skutečné gramáže. Privátní konstruktor omezuje instanciaci mimo knihovnu; z třídy nedělá samostatné úložiště.

**Návaznosti:** RescueItem.sourceFor; isEstimate nemá při cíleném zdrojovém hledání další přímý caller v mobile/lib.

**Čas a souběh:** Statické hodnoty bez data platnosti nebo synchronizačního stavu.

<a id="symbol-45fc8e4efa9d4960"></a>

## `CarbsSource._`

**ID:** `SYMBOL-45fc8e4efa9d4960`. **Druh:** `constructor`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:41–41`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
CarbsSource._()
```

**Účel:** Omezuje přímou instanciaci utility třídy mimo vlastní Dart knihovnu.

**Vstupy:** Žádné parametry.

**Výstup:** Instance CarbsSource při interním volání; není potřeba pro statické konstanty.

**Postup:** Prázdný privátně pojmenovaný konstruktor bez těla a bez vlastních polí.

**Vedlejší účinky:** Pouze případná konstrukce objektu; žádné IO.

**Chyby a meze:** Nejde o singleton ani runtime validátor gramáže. Soukromí je na úrovni knihovny.

**Návaznosti:** V přečteném souboru není přímé volání; statické členy fungují bez instance.

**Čas a souběh:** Synchronní bez času a sdíleného měněného stavu.

<a id="symbol-8f382eb7780b633d"></a>

## `CarbsSource.isEstimate`

**ID:** `SYMBOL-8f382eb7780b633d`. **Druh:** `method`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:52–54`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
/// `declared` = ne. Cokoliv jiného VČETNĚ `null` = ano (neznámý původ se
  /// nesmí tvářit jako ověřené číslo). Zrcadlí `rescue_carbs.is_estimate`.
  static bool isEstimate(String? source)
```

**Účel:** Klasifikuje mobilní token původu gramáže jako odhad s jedinou výjimkou declared.

**Vstupy:** source: String?.

**Výstup:** False přesně pro declared, jinak True včetně null, catalog, estimated a neznámého tokenu.

**Postup:** Přímé source != declared; bez trimu nebo změny case.

**Vedlejší účinky:** Žádné IO nebo změna položky.

**Chyby a meze:** Neověřuje číselnou platnost ani skutečné potvrzení gramáže. Stejný porovnávací kontrakt jako Python is_estimate u typovaných vstupů není alias source symbolu.

**Návaznosti:** V cíleném hledání mobile/lib nalezena deklarace bez dalšího přímého volání; RescueItem.sourceFor používá tokeny, nikoli tento helper.

**Čas a souběh:** Synchronní bez datového stáří, cache či účtu.

<a id="symbol-65af002015f02021"></a>

## `RescueItem`

**ID:** `SYMBOL-65af002015f02021`. **Druh:** `class`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:57–173`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
class RescueItem
```

**Účel:** Představuje immutable hodnotu katalogové položky pro záznam léčby a JSON cache/transport.

**Vstupy:** Final pole: itemKey/name/unitLabel String; gramsPerUnit double? g/jednotku; carbType enum; gramsVerified/isDefault bool; sortOrder int; note String?.

**Výstup:** Samostatná položka s helpery gramáže, původu, kopie a JSON. Konstruktor má defaulty ks/other/false/false/0 a nullable gramy/poznámku.

**Postup:** Vlastní pole jsou final. Přímý konstruktor je pouze přiřadí; fromJson přidává částečnou normalizaci, copyWith vytváří nový objekt. itemKey je transportovaný klíč; entita sama nevynucuje jedinečnost, délku ani vazbu na účet.

**Vedlejší účinky:** Bez síťového, DB nebo prefs IO; serializace jen vytváří mapu.

**Chyby a meze:** Není databázová tabulka: nemá serverId, tombstone, datum, owner ani validaci maxima či finite. gramsVerified/isDefault jsou uložené příznaky, nikoli důkaz ověření nebo záruka jediného defaultu. Komentáře o dávce/COB nejsou klinický důkaz z tohoto modelu.

**Návaznosti:** RescueCatalogService pro cache a serverový katalog; rescue_dialog pro snímek léčby; průvodce pro editaci.

**Čas a souběh:** Samotná hodnota nemá čerstvost, generaci účtu ani souběžné zápisy; ty řeší služby. Změna katalogu sama nezmění již vytvořený záznam.

<a id="symbol-1ec5cbe9e5d53e96"></a>

## `RescueItem.new`

**ID:** `SYMBOL-1ec5cbe9e5d53e96`. **Druh:** `constructor`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:59–69`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
const RescueItem({
    required this.itemKey,
    required this.name,
    this.unitLabel = 'ks',
    this.gramsPerUnit,
    this.carbType = CarbType.other,
    this.gramsVerified = false,
    this.isDefault = false,
    this.sortOrder = 0,
    this.note,
  })
```

**Účel:** Vytvoří immutable katalogovou hodnotu z poskytnutých polí a defaultů.

**Vstupy:** Required itemKey,name; unitLabel=ks; gramsPerUnit=null; carbType=other; gramsVerified=false; isDefault=false; sortOrder=0; note=null. Gramáž je g na jednu unitLabel jednotku.

**Výstup:** Const RescueItem s přesně přiřazenými final poli.

**Postup:** Inicializační this parametry, bez těla/guardů. Přímo předané prázdné klíče, záporné gramy či sortOrder a nefinite double zde nejsou odmítnuty.

**Vedlejší účinky:** Pouze konstrukce nové hodnoty.

**Chyby a meze:** Nevynucuje serverová omezení délek/maxim; neodvozuje gramsVerified z gramáže ani platnost výchozí položky. Null gramáž zůstává neznámá.

**Návaznosti:** RescueItem.copyWith/fromJson a ruční lokální katalogové hodnoty; podrobné server/prefs IO jsou mimo konstruktor.

**Čas a souběh:** Const/immutable instance, bez data vytvoření, účtu, mazání či zámků.

<a id="symbol-04aab7e561d9558c"></a>

## `RescueItem.hasGrams`

**ID:** `SYMBOL-04aab7e561d9558c`. **Druh:** `getter`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:90–91`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
/// Má položka použitelnou gramáž?
  bool get hasGrams
```

**Účel:** Rozliší přítomnou kladnou jednotkovou gramáž od chybějící či nekladné.

**Vstupy:** Vlastní gramsPerUnit double? g/jednotku.

**Výstup:** bool: gramsPerUnit!=null && gramsPerUnit!>0.

**Postup:** Krátce vyhodnocené null a přísně kladné porovnání. Nula, záporná hodnota i NaN jsou false; kladné nekonečno není explicitně vyloučeno.

**Vedlejší účinky:** Žádná změna instance.

**Chyby a meze:** Nekontroluje finite ani serverový horní limit, nevyžaduje gramsVerified a nepřezkoumává count. Název použitelná gramáž nesmí být vykládán jako úplná validace.

**Návaznosti:** RescueItem.gramsFor; _RescueQuickEditorState.initState používá getter pro předvyplnění pole.

**Čas a souběh:** Synchronní odvození z immutable pole, bez čerstvosti.

<a id="symbol-13cb9043408a4268"></a>

## `RescueItem.sourceFor`

**ID:** `SYMBOL-13cb9043408a4268`. **Druh:** `method`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:99–105`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
/// Původ gramáže pro záznam z téhle položky. Zrcadlí serverové
  /// `rescue_carbs.resolve_carbs_grams`, ať lokální a serverová hodnota
  /// nesouhlasí jen náhodou.
  String? sourceFor(double? count)
```

**Účel:** Vybere mobilní token původu pro gramáž vypočtenou z této položky a počtu.

**Vstupy:** count: double? kusů/jednotek; vlastní gramsPerUnit a gramsVerified.

**Výstup:** Null, pokud gramsFor(count) vrátí null; jinak declared při gramsVerified, jinak catalog.

**Postup:** Nejprve skutečně zavolá gramsFor(count), poté vybere dva tokeny. Žádné číselné srovnání výsledku ani nezávislé ověření.

**Vedlejší účinky:** Bez IO; znovu počítá helper, nevytváří záznam samo.

**Chyby a meze:** Nedoplňuje token estimated. Může vrátit zdroj i pro nulový/záporný počet, protože gramsFor count takto nevaliduje; výjimky či nefinite hodnoty helperu se zde neřeší.

**Návaznosti:** rescue_dialog._saveCount:249 pouze mimo legacy větev; gramy se ve stejném calleru počítají odděleně na 232.

**Čas a souběh:** Synchronní ze současné immutable položky; bez samostatného snapshotového ID nebo účtu.

<a id="symbol-460fef25f098ad05"></a>

## `RescueItem.copyWith`

**ID:** `SYMBOL-460fef25f098ad05`. **Druh:** `method`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:107–130`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
RescueItem copyWith({
    String? itemKey,
    String? name,
    String? unitLabel,
    double? gramsPerUnit,
    bool clearGrams = false,
    CarbType? carbType,
    bool? gramsVerified,
    bool? isDefault,
    int? sortOrder,
    String? note,
  })
```

**Účel:** Vytvoří novou položku s vybranými náhradami, včetně výslovného smazání gramáže.

**Vstupy:** Nullable náhrady všech polí; clearGrams=false. Typy/jednotky jako konstruktor.

**Výstup:** Nová RescueItem; původní objekt beze změny.

**Postup:** Každá náhrada používá ?? staré pole. Výjimka gramsPerUnit: clearGrams má přednost a nastaví null, jinak nová nenull gramáž nebo stará. note:null starou poznámku ponechá; clearNote parametr není.

**Vedlejší účinky:** Alokuje novou hodnotu; neukládá a nemaže katalog.

**Chyby a meze:** Nevynucuje numerické meze ani soulad gramsVerified s vymazanou gramáží. Nelze nullem vymazat note; prázdný string se naopak přijme. Není in-place update ani tombstone.

**Návaznosti:** RescueCatalogService._normalize:341 upravuje isDefault/sortOrder; _RescueQuickEditorState._save:307–315 používá clearGrams při neplatném/prázdném vstupu.

**Čas a souběh:** Synchronní immutable kopie; neřeší souběžný zápis nebo účtovou generaci.

<a id="symbol-aa9404f437ea6699"></a>

## `RescueItem.toJson`

**ID:** `SYMBOL-aa9404f437ea6699`. **Druh:** `method`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:132–143`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
/// Serverový tvar (`GET/PUT /api/v1/rescue/items`) i lokální JSON cache.
  Map<String, dynamic> toJson()
```

**Účel:** Vytvoří wire/cache mapu devíti polí katalogové položky.

**Vstupy:** Aktuální final pole položky; gramsPerUnit g/jednotku, carbType.wire, sortOrder celé pořadí.

**Výstup:** Nová Map<String,dynamic>: item_key,name,unit_label,grams_per_unit,carb_type,grams_verified,is_default,sort_order,note; nullable pole zůstávají přítomná s null.

**Postup:** Přímé mapování polí na snake_case klíče; carbType převádí přes wire. Nevolá JSON encoder, netrimuje ani nefiltruje hodnoty.

**Vedlejší účinky:** Pouze nová mapa; síť/cache zápis provádí caller.

**Chyby a meze:** Není validátor serverového schématu a nemá implicitní id/account/time/tombstone. Nevalidní hodnota z přímého konstruktoru se do mapy dostane; případné odmítnutí JSON encoderem/HTTP je mimo metodu.

**Návaznosti:** RescueCatalogService._writeList:375 mapuje toJson a teprve potom jsonEncode; další transport katalogu používá stejný tvar.

**Čas a souběh:** Synchronní snímek immutable polí; bez data serializace a bez IO.

<a id="symbol-976e4014b387b1c2"></a>

## `RescueItem.fromJson`

**ID:** `SYMBOL-976e4014b387b1c2`. **Druh:** `method`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:145–164`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
/// `null` = nepoužitelný řádek (chybí `item_key`). Zbytek fail-open.
  static RescueItem? fromJson(Map<String, dynamic> j)
```

**Účel:** Dekóduje jednu serverovou/cache mapu na položku s částečnou normalizací.

**Vstupy:** Map<String,dynamic> j s item_key a volitelnými katalogovými poli.

**Výstup:** Null při chybějícím/null/prázdném string item_key po trimu; jinak RescueItem, případně typová/konverzní výjimka pro nesprávné datové typy.

**Postup:** Trim item_key; grams jako num?.toDouble a přijme jen >0; name null→prázdný text bez trimu; unit_label trim a default ks. carb_type přes CarbType.fromWire; bool null→false; sort_order num?.toInt nebo 0; note nullable String. Neznámé klíče ignoruje.

**Vedlejší účinky:** Pouze nová hodnota; žádná aktualizace cache nebo účtu.

**Chyby a meze:** Casty as String?/num?/bool? nejsou fail-open pro špatné typy a nejsou odchyceny. Maxima/délky/kladnost sortOrder/finite se nekontrolují; NaN gramáž skončí null, kladné inf projde >0, nefinite sortOrder může selhat v toInt. Chybějící key vrátí null před zpracováním dalších polí.

**Návaznosti:** RescueCatalogService.refresh:198 a _readList:360; tyto obaly mají catch, _readList při výjimce vrátí celý prázdný seznam.

**Čas a souběh:** Synchronní bez čerstvosti/owner kontroly; služba dělá generační guardy mimo entitu.

<a id="symbol-e59b0741c9bf7492"></a>

## `RescueItem.fromSuggestionJson`

**ID:** `SYMBOL-e59b0741c9bf7492`. **Druh:** `method`. **Zdroj:** `mobile/lib/domain/entities/rescue_item.dart:166–172`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```dart
/// Předvyplněný NÁVRH ze serveru (`suggestions` v `GET /rescue/items`).
  /// Tvar se liší jediným polem: `key` místo `item_key`.
  static RescueItem? fromSuggestionJson(Map<String, dynamic> j)
```

**Účel:** Převádí návrhový katalogový tvar s key na běžný dekodér item_key.

**Vstupy:** Map<String,dynamic> j; povinný použitelný string key po trimu, ostatní pole jako fromJson.

**Výstup:** Null při chybějícím/null/prázdném key; jinak výsledek fromJson nebo jeho výjimka.

**Postup:** (j[key] as String?)?.trim()??prázdno; pokud neprázdné, sestaví novou mapu spread j a následné item_key:key, takže původní item_key přepíše. Pak deleguje fromJson.

**Vedlejší účinky:** Jen nová mapa a položka; návrh nepřijímá, neukládá a nepřepisuje zdrojovou mapu.

**Chyby a meze:** Nesprávný typ key může vyhodit výjimku; existující platné item_key nenahradí chybějící key. Nepotvrzuje gramsVerified ani výchozí volbu a neslučuje návrh se stávajícím katalogem.

**Návaznosti:** RescueCatalogService.refresh:203 pro response.suggestions; _readList později čte uložený běžný toJson tvar přes fromJson.

**Čas a souběh:** Synchronní transformace bez časové platnosti návrhu a bez účetního kontextu.

[Samostatný přepočet gramsFor](../backend/rescue-gramaz-helpery.md) doplňuje zbytek celé entity.
