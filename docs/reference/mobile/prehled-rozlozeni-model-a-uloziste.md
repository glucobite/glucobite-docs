# Model, úložiště a backend rozvržení Přehledu

[Reference](../README.md) · [Technický výklad](../../technika/prehled-rozlozeni.md) · [Uživatelský postup](../../uzivatel/upravit-prehled.md)

Tato stránka popisuje jednotlivé vlastní deklarace a callbacky v jejich současném zdrojovém stavu. Čtení kódu nebylo průchodem na telefonu. Konkrétní vydání a instalace mají samostatnou [evidenci](../../zmeny/vydani.md).

<a id="symbol-72283da9895b17c8"></a>

## `DashboardCardIds`

**ID:** SYMBOL-72283da9895b17c8. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:28–82`.

```dart
abstract final class DashboardCardIds
```

**Účel:** Vymezuje známé identity karet a jejich oprávnění v editoru.

**Vstupy:** Bez vstupu; deset přesouvatelných a čtyři pevné řetězcové identity.

**Výstup:** Abstraktní final jmenný prostor se sedmnácti statickými konstantami.

**Postup a větve:** defaultOrder určuje výchozí pořadí; fixedTop pevný blok; warningCapable čtyři karty s podmíněným návratem.

**Vedlejší účinky:** Samo nic nenačítá ani nekreslí.

**Chyby a hranice:** Nepočítá skutečné varování ani nezaručuje dostupnost dat pevné karty.

**Volající a souvislosti:** DashboardLayout, editor a _DashboardContent._movableCard.

**Životní cyklus:** Konstanty jsou společné pro běh mobilu; nejsou nastavením klinických mezí.

<a id="symbol-f453e41a99f42cde"></a>

## `DashboardCardRender`

**ID:** SYMBOL-f453e41a99f42cde. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:84–94`.

```dart
enum DashboardCardRender
```

**Účel:** Pojmenuje tři režimy, které rozvržení předá skutečnému vykreslovači.

**Vstupy:** Bez argumentu; členové normal, onlyWhenWarning a none.

**Výstup:** Enum, nikoli číselný zdravotní výsledek.

**Postup a větve:** normal dovolí běžnou větev, onlyWhenWarning podmíní kreslení varováním, none kartu vyřadí.

**Vedlejší účinky:** Sám nezmění UI nebo data.

**Chyby a hranice:** onlyWhenWarning není důkaz, že karta varování skutečně má.

**Volající a souvislosti:** DashboardLayout.renderOf a DashboardPage._movableCard.

**Životní cyklus:** Vyhodnocuje se znovu při sestavení Přehledu z aktuálního modelu.

<a id="symbol-4e8c0e83a1443bb8"></a>

## `DashboardLayout`

**ID:** SYMBOL-4e8c0e83a1443bb8. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:96–231`.

```dart
class DashboardLayout
```

**Účel:** Drží uspořádání deseti volitelných karet a množinu skrytých.

**Vstupy:** order jako `List<String>` a hidden jako `Set<String>` přes privátní konstruktor.

**Výstup:** Hodnotový model s defaults, transformacemi a JSON převodem.

**Postup a větve:** Veřejné transformace vytvářejí nové modely a chrání kolekce; fromJson normalizuje známé identity.

**Vedlejší účinky:** Nevlastní úložiště, síť ani posluchače.

**Chyby a hranice:** Anotace immutable sama kolekce nekopíruje; invariant zajišťují tovární cesty v souboru.

**Volající a souvislosti:** DashboardLayoutStore, _CardsList a _DashboardContent.

**Životní cyklus:** Model lze sdílet mezi obrazovkami; trvání zápisu řeší store.

<a id="symbol-5461630edec2ce0a"></a>

## `DashboardLayout._`

**ID:** SYMBOL-5461630edec2ce0a. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:99–99`.

```dart
const DashboardLayout._(this.order, this.hidden)
```

**Účel:** Zkonstruuje interní model bez další kontroly argumentů.

**Vstupy:** Poziční order a hidden se předají přímo do stejnojmenných final polí.

**Výstup:** DashboardLayout vytvořený soukromým const konstruktorem; konstantní instancí je při použití v konstantním kontextu, jinak se vytvoří běžný objekt s předanými referencemi kolekcí.

**Postup a větve:** Pouze inicializace polí; konstruktor je soukromý pro knihovnu.

**Vedlejší účinky:** Žádné ukládání nebo notifikace.

**Chyby a hranice:** Sám nekontroluje známé identity, délku ani neměnnost předaných kolekcí.

**Volající a souvislosti:** defaults, setHidden, move a fromJson uvnitř knihovny.

**Životní cyklus:** defaults používá konstantní kolekce; ostatní veřejné cesty přidávají unmodifiable obaly.

<a id="symbol-3dc6b6251b3457c9"></a>

## `DashboardLayout.isHidden`

**ID:** SYMBOL-3dc6b6251b3457c9. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:111–111`.

```dart
bool isHidden(String id)
```

**Účel:** Zjistí, zda uživatel označil kartu za skrytou.

**Vstupy:** Řetězcové id; nesouvisí s dostupností měření.

**Výstup:** bool podle hidden.contains(id).

**Postup a větve:** Přímý test členství v uložené množině.

**Vedlejší účinky:** Nemění model ani počítadlo.

**Chyby a hranice:** Neprovádí canHide ani vyhodnocení varování; neznámé id běžně není v normalizované množině.

**Volající a souvislosti:** renderOf, _cardTile a isDefault používá jinou kontrolu hidden.isEmpty.

**Životní cyklus:** Stav označení přetrvává i když se karta dočasně ukáže kvůli varování.

<a id="symbol-d22c564a96122517"></a>

## `DashboardLayout.canHide`

**ID:** SYMBOL-d22c564a96122517. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:113–114`.

```dart
static bool canHide(String id)
```

**Účel:** Vymezí karty, které lze přepínačem skrýt.

**Vstupy:** String id libovolného původu.

**Výstup:** true jen při členství v DashboardCardIds.defaultOrder.

**Postup a větve:** Zkontroluje deset známých přesouvatelných identit.

**Vedlejší účinky:** Bez změny rozvržení.

**Chyby a hranice:** Pevná i neznámá identita vrátí false; nejde o kontrolu přístupových práv serveru.

**Volající a souvislosti:** setHidden a fromJson při čištění hidden.

**Životní cyklus:** Statické pravidlo platí stejně pro editor i obnovený JSON.

<a id="symbol-76197e958fadcc27"></a>

## `DashboardLayout.isDefault`

**ID:** SYMBOL-76197e958fadcc27. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:116–117`.

```dart
bool get isDefault
```

**Účel:** Pozná přesně výchozí rozvržení bez skrytých karet.

**Vstupy:** Aktuální order a hidden objektu.

**Výstup:** bool; skrytí libovolné karty nebo jiné pořadí znamená false.

**Postup a větve:** hidden.isEmpty a pořadová listEquals s defaultOrder.

**Vedlejší účinky:** Nevytváří nový model.

**Chyby a hranice:** Stejná množina karet v jiném pořadí není výchozí; Garmin sloty se zde neporovnávají.

**Volající a souvislosti:** Volající modelu a testové kontrakty rozvržení.

**Životní cyklus:** Výsledek se týká jen jednoho modelu, nikoli všech nastavení telefonu.

<a id="symbol-00fb69c0d324bd8e"></a>

## `DashboardLayout.renderOf`

**ID:** SYMBOL-00fb69c0d324bd8e. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:119–124`.

```dart
DashboardCardRender renderOf(String id)
```

**Účel:** Převede uživatelské skrytí na režim pro konkrétní kartu.

**Vstupy:** String id, množina hidden a warningCapable.

**Výstup:** normal při neskrytí; jinak onlyWhenWarning pro čtyři varovné karty nebo none.

**Postup a větve:** Nejprve isHidden, potom členství ve warningCapable.

**Vedlejší účinky:** Sám nic nevykreslí ani nepočítá alarm.

**Chyby a hranice:** Neskryté neznámé id dostane normal; až caller rozhoduje, zda pro ně existuje widget.

**Volající a souvislosti:** _DashboardContent a podmínka náhradního korekčního boxu při skrytém IOB.

**Životní cyklus:** Viditelnost při varování se musí vyhodnotit při každém sestavení datové karty.

<a id="symbol-391b77452ed5ca3d"></a>

## `DashboardLayout.setHidden`

**ID:** SYMBOL-391b77452ed5ca3d. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:126–136`.

```dart
DashboardLayout setHidden(String id, {required bool hide})
```

**Účel:** Vytvoří model s novou volbou skrytí jedné známé karty.

**Vstupy:** String id a povinné bool hide; true přidává, false odebírá.

**Výstup:** Pro zakázané id tentýž objekt; pro známé id nový DashboardLayout.

**Postup a větve:** canHide gate, kopie množiny, add/remove, unmodifiable set; order zůstává stejný.

**Vedlejší účinky:** Žádný zápis; nový model teprve předává editor do store.

**Chyby a hranice:** Opakované nastavení téhož stavu může vytvořit obsahově stejný objekt; pevné karty se nezmění.

**Volající a souvislosti:** Přepínač řádku v _CardsList._cardTile.

**Životní cyklus:** Změna je funkční transformace; její uchování je samostatná asynchronní operace.

<a id="symbol-f46fe89f772016c1"></a>

## `DashboardLayout.move`

**ID:** SYMBOL-f46fe89f772016c1. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:138–151`.

```dart
DashboardLayout move(int oldIndex, int newIndex)
```

**Účel:** Přesune kartu při zachování ostatního pořadí a skrytí.

**Vstupy:** oldIndex musí být platný; newIndex má význam před odebráním položky.

**Výstup:** Nový model nebo this pro neplatný oldIndex či nezměněnou cílovou pozici.

**Postup a větve:** Při pohybu dolů odečte jedna; ořízne cíl do 0..length−1; removeAt a insert do kopie.

**Vedlejší účinky:** Nevyvolává ukládání ani převod klinických hodnot.

**Chyby a hranice:** Záporný a příliš velký newIndex se oříznou; editor musí převést novou Flutter sémantiku indexu.

**Volající a souvislosti:** _CardsList.build.@onReorderItem; přímé testy modelu.

**Životní cyklus:** Výsledné order je unmodifiable, hidden se sdílí beze změny.

<a id="symbol-b48377dba54729e5"></a>

## `DashboardLayout.hiddenCount`

**ID:** SYMBOL-b48377dba54729e5. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:153–154`.

```dart
int get hiddenCount
```

**Účel:** Spočítá uživatelem skryté karty pro patičku.

**Vstupy:** Aktuální množina hidden normalizovaného modelu.

**Výstup:** Celé nezáporné číslo hidden.length.

**Postup a větve:** Vrátí velikost množiny bez zkoumání skutečných widgetů.

**Vedlejší účinky:** Žádný vedlejší účinek.

**Chyby a hranice:** Není to počet právě chybějících datových karet: varovná skrytá karta může být vidět.

**Volající a souvislosti:** DashboardHiddenFooter v _DashboardContent.

**Životní cyklus:** Číslo stále zahrnuje kartu dočasně zobrazenou kvůli varování.

<a id="symbol-a4a4582357790375"></a>

## `DashboardLayout.toJson`

**ID:** SYMBOL-a4a4582357790375. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:156–163`.

```dart
Map<String, Object?> toJson()
```

**Účel:** Připraví deterministický objekt pro místní uložení rozvržení.

**Vstupy:** Aktuální order a hidden; verze je pevné celé číslo 1.

**Výstup:** `Map<String,Object?>` s klíči v, order a hidden.

**Postup a větve:** hidden vypíše jen pro id v order a v jeho pořadí, aby set neměnil pořadí serializace.

**Vedlejší účinky:** Vrací mapu a seznam; neprovádí zápis.

**Chyby a hranice:** Neobsahuje Garmin sloty ani korekční přepínač; verze při opačném čtení není validována.

**Volající a souvislosti:** encode a možné čisté kontroly modelu.

**Životní cyklus:** Je to schéma preference telefonu, nikoli síťový API kontrakt.

<a id="symbol-1335b712880b0f6e"></a>

## `DashboardLayout.encode`

**ID:** SYMBOL-1335b712880b0f6e. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:165–165`.

```dart
String encode()
```

**Účel:** Zakóduje rozvržení do řetězce pro backend úložiště.

**Vstupy:** Žádný explicitní argument; používá aktuální model.

**Výstup:** String JSON přes jsonEncode(toJson()).

**Postup a větve:** Nejprve vytvoří mapu v/order/hidden, potom použije standardní enkodér.

**Vedlejší účinky:** Jen alokace textu; skutečný zápis provede saveLayout.

**Chyby a hranice:** Nemá vlastní catch; v saveLayout je volání uvnitř chráněného zápisového try.

**Volající a souvislosti:** DashboardLayoutStore.saveLayout.

**Životní cyklus:** Model zůstává beze změny a samostatný JSON neobsahuje Garmin nastavení.

<a id="symbol-c2f7d97854de2092"></a>

## `DashboardLayout.decode`

**ID:** SYMBOL-c2f7d97854de2092. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:167–179`.

```dart
static DashboardLayout decode(String? raw)
```

**Účel:** Obnoví rozvržení ze surového textu s bezpečným návratem na výchozí.

**Vstupy:** String? raw, včetně null, prázdného a neplatného JSON.

**Výstup:** DashboardLayout; při chybě nebo chybějícím textu defaults.

**Postup a větve:** Null/prázdný gate; jinak jsonDecode a fromJson uvnitř try/catch.

**Vedlejší účinky:** Neopraví ani nepřepíše původní řetězec v úložišti.

**Chyby a hranice:** Všechny zachycené chyby mají stejný výsledek; čtenář nedostane důvod návratu na defaults.

**Volající a souvislosti:** DashboardLayoutStore._load.

**Životní cyklus:** Rozdíl mezi dosud neuloženo a poškozeno zde není uchován.

<a id="symbol-04860ff042ece27b"></a>

## `DashboardLayout.fromJson`

**ID:** SYMBOL-04860ff042ece27b. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:181–218`.

```dart
static DashboardLayout fromJson(Object? json)
```

**Účel:** Normalizuje libovolný dekódovaný objekt na úplné známé rozvržení.

**Vstupy:** Object? json; pouze Map a v ní seznamy order/hidden se zpracují.

**Výstup:** Model s každou z deseti známých karet jednou a jen dovolenými hidden.

**Postup a větve:** Neznámé/duplicitní order ignoruje; chybějící id vkládá za nejbližšího přítomného výchozího předchůdce; hidden čistí přes canHide.

**Vedlejší účinky:** Vytváří unmodifiable list i set, nic neukládá.

**Chyby a hranice:** Klíč v ignoruje; ne-Map vrací defaults; chybné typy polí se chovají jako chybějící seznamy.

**Volající a souvislosti:** decode; přímé čisté testové kontrakty.

**Životní cyklus:** Tímto se starší uložené rozvržení doplní o známé novější karty bez ztráty původního relativního pořadí.

<a id="symbol-260de0ce8b4db171"></a>

## `DashboardLayout.==`

**ID:** SYMBOL-260de0ce8b4db171. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:220–224`.

```dart
bool operator ==(Object other)
```

**Účel:** Porovná rozvržení hodnotově pro změny stavu.

**Vstupy:** Libovolný Object other a aktuální model.

**Výstup:** bool; true jen pro DashboardLayout se stejným pořadím a množinou hidden.

**Postup a větve:** Typová kontrola, listEquals(order) a setEquals(hidden).

**Vedlejší účinky:** Bez načítání a zápisu.

**Chyby a hranice:** Pořadí množiny hidden nehraje roli; pořadí order roli hraje.

**Volající a souvislosti:** Dart porovnání a `ValueNotifier<DashboardLayout>`.

**Životní cyklus:** Porovnává rozvržení, nikoli stav asynchronního zápisu či slotů.

<a id="symbol-94d96e7cd13f113f"></a>

## `DashboardLayout.hashCode`

**ID:** SYMBOL-94d96e7cd13f113f. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:226–227`.

```dart
int get hashCode
```

**Účel:** Vytvoří hash slučitelný s hodnotovou rovností modelu.

**Vstupy:** Aktuální order a počet hidden.

**Výstup:** int z Object.hash(Object.hashAll(order), hidden.length).

**Postup a větve:** Hash pořadí kombinuje s velikostí množiny skrytých.

**Vedlejší účinky:** Bez změny stavu.

**Chyby a hranice:** Různé množiny hidden stejné velikosti mohou kolidovat; rovnost je stále rozliší a kolize není porušení hash kontraktu.

**Volající a souvislosti:** Hashové kolekce a standardní Object rozhraní.

**Životní cyklus:** Hash není trvalý identifikátor preference ani bezpečnostní otisk.

<a id="symbol-e8cb53729e6cb5a4"></a>

## `DashboardLayout.toString`

**ID:** SYMBOL-e8cb53729e6cb5a4. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:229–230`.

```dart
String toString()
```

**Účel:** Zpřístupní diagnostický text rozvržení.

**Vstupy:** Aktuální order a hidden.

**Výstup:** String DashboardLayout(..., hidden: ...).

**Postup a větve:** Interpoluje seznam a množinu do čitelného označení typu.

**Vedlejší účinky:** Vytvoří diagnostický text; sám jej nikam neposílá.

**Chyby a hranice:** Nejde o JSON ani formát pro decode; pořadí setu není kanonický identifikátor.

**Volající a souvislosti:** Diagnostika a implicitní převod objektu na text.

**Životní cyklus:** Text neobsahuje měření, obsahuje nastavení zobrazení.

<a id="symbol-af6544b7ad1171f0"></a>

## `DashboardLayoutBackend`

**ID:** SYMBOL-af6544b7ad1171f0. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:233–239`.

```dart
abstract class DashboardLayoutBackend
```

**Účel:** Oddělí stav rozvržení od konkrétního místa uložení.

**Vstupy:** Čtyři abstraktní read/write kontrakty surových řetězců.

**Výstup:** Abstraktní rozhraní pro layout a Garmin sloty.

**Postup a větve:** Čtení vrací `Future<String?>`, zápis `Future<void>`; modely se zde neserializují.

**Vedlejší účinky:** Vedlejší účinky určuje implementace, ne deklarace.

**Chyby a hranice:** Neslibuje atomický společný zápis ani automatické zachycení výjimek.

**Volající a souvislosti:** DashboardLayoutStore a UserSettingsDashboardLayoutBackend; testy mají paměťovou implementaci.

**Životní cyklus:** Injekce umožní izolovat testy bez skutečného trezoru.

<a id="symbol-364b2e27657e72be"></a>

## `DashboardLayoutBackend.readLayout`

**ID:** SYMBOL-364b2e27657e72be. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:235–235`.

```dart
Future<String?> readLayout()
```

**Účel:** Deklaruje čtení surového JSON rozvržení.

**Vstupy:** Bez argumentu; konkrétní backend určuje úložiště.

**Výstup:** `Future<String?>`, null označuje chybějící/nepřístupný text podle implementace.

**Postup a větve:** Abstraktní deklarace bez vlastního těla nebo fallbacku.

**Vedlejší účinky:** Samotná deklarace nemá účinek; implementace může číst zařízení.

**Chyby a hranice:** Výjimku může vrátit Future; store._load ji zachytává.

**Volající a souvislosti:** DashboardLayoutStore._load přes _backend.

**Životní cyklus:** Je první ze dvou postupných čtení společné inicializace.

<a id="symbol-101e672901ea231f"></a>

## `DashboardLayoutBackend.writeLayout`

**ID:** SYMBOL-101e672901ea231f. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:236–236`.

```dart
Future<void> writeLayout(String value)
```

**Účel:** Deklaruje uchování surového rozvržení.

**Vstupy:** Povinný String value již zakódovaný modelem.

**Výstup:** `Future<void>`; bez výsledného bool potvrzení.

**Postup a větve:** Abstraktní deklarace bez vlastní validace.

**Vedlejší účinky:** Úložiště mění implementace backendu.

**Chyby a hranice:** Nezaručuje pořadí souběžných zápisů nebo transakci se sloty.

**Volající a souvislosti:** DashboardLayoutStore.saveLayout.

**Životní cyklus:** Dokončení/selhání zpracuje store odděleně od okamžité změny paměti.

<a id="symbol-3db0b97f3696f0ba"></a>

## `DashboardLayoutBackend.readGarminSlots`

**ID:** SYMBOL-3db0b97f3696f0ba. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:237–237`.

```dart
Future<String?> readGarminSlots()
```

**Účel:** Deklaruje čtení čtyř Garmin pozic jako surového JSON.

**Vstupy:** Bez argumentu, bez požadavku na měření hodinek.

**Výstup:** `Future<String?>` surového seznamu nebo null.

**Postup a větve:** Abstraktní kontrakt oddělený od sanitizace metrik.

**Vedlejší účinky:** Vlastní backend může číst místní preference.

**Chyby a hranice:** Chyba implementace může přerušit celou dvojici čtení _load.

**Volající a souvislosti:** DashboardLayoutStore._load po přečtení layout.

**Životní cyklus:** Nepřenáší žádná data Garmin zařízení ani neprovádí párování.

<a id="symbol-5af3b591aa4d97cc"></a>

## `DashboardLayoutBackend.writeGarminSlots`

**ID:** SYMBOL-5af3b591aa4d97cc. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:238–238`.

```dart
Future<void> writeGarminSlots(String value)
```

**Účel:** Deklaruje uchování konfigurace Garmin pozic.

**Vstupy:** String value s JSON seznamem připraveným store.

**Výstup:** `Future<void>`; vlastní implementace bez společné transakce.

**Postup a větve:** Abstraktní deklarace bez parsování nebo kontroly metrik.

**Vedlejší účinky:** Zápis je odpovědnost konkrétního backendu.

**Chyby a hranice:** Nezavazuje volajícího k serializaci konkurenčních volání.

**Volající a souvislosti:** DashboardLayoutStore.saveGarminSlots.

**Životní cyklus:** Kontrakt preference, nikoli odeslání metrik na server.

<a id="symbol-3c7c4259fda50528"></a>

## `UserSettingsDashboardLayoutBackend`

**ID:** SYMBOL-3c7c4259fda50528. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:241–261`.

```dart
class UserSettingsDashboardLayoutBackend implements DashboardLayoutBackend
```

**Účel:** Připojí čtyři úložné kontrakty k UserSettingsService.

**Vstupy:** Volitelná instance UserSettingsService, jinak nová výchozí.

**Výstup:** Konkrétní DashboardLayoutBackend s final delegátem _settings.

**Postup a větve:** Čtyři metody přímo delegují na get/set Dashboard*Raw.

**Vedlejší účinky:** Čte/píše lokální secure storage přes jinou službu.

**Chyby a hranice:** Sám nepřidává catch, validaci JSON nebo serializaci.

**Volající a souvislosti:** Líný getter DashboardLayoutStore._backend.

**Životní cyklus:** Platí pro produkční místní nastavení; test může injektovat jiný backend.

<a id="symbol-66a30cb54c29fbd2"></a>

## `UserSettingsDashboardLayoutBackend.new`

**ID:** SYMBOL-66a30cb54c29fbd2. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:243–244`.

```dart
UserSettingsDashboardLayoutBackend([UserSettingsService? settings])
: _settings = settings ?? UserSettingsService()
```

**Účel:** Vybere službu místních uživatelských nastavení pro adapter.

**Vstupy:** Volitelný poziční UserSettingsService? settings.

**Výstup:** Nová instance adapteru s _settings = settings ?? UserSettingsService().

**Postup a větve:** Pouze zvolí injekci nebo konstrukci výchozí služby.

**Vedlejší účinky:** Konstrukce sama ještě nečte uložené hodnoty.

**Chyby a hranice:** Neověřuje obsah trezoru ani uživatelský účet.

**Volající a souvislosti:** DashboardLayoutStore._backend a izolované testové konstrukce.

**Životní cyklus:** Final reference zůstává adapteru po celou jeho životnost.

<a id="symbol-24b619ff9533f0cd"></a>

## `UserSettingsDashboardLayoutBackend.readLayout`

**ID:** SYMBOL-24b619ff9533f0cd. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:248–249`.

```dart
Future<String?> readLayout()
```

**Účel:** Přečte uložený text rozvržení prostřednictvím nastavení.

**Vstupy:** Bez argumentu; používá _settings.

**Výstup:** `Future<String?>` z getDashboardLayoutRaw.

**Postup a větve:** Jednokroková delegace do _safeRead nad dashboard_layout_v1.

**Vedlejší účinky:** Místní čtení secure storage.

**Chyby a hranice:** Výchozí _safeRead pohltí chybu a vrátí null, stejný výstup jako při absenci klíče.

**Volající a souvislosti:** DashboardLayoutStore._load.

**Životní cyklus:** Adapter sám nedekóduje JSON ani neprovádí účetní kontrolu.

<a id="symbol-8c0cedf758c5adb5"></a>

## `UserSettingsDashboardLayoutBackend.writeLayout`

**ID:** SYMBOL-8c0cedf758c5adb5. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:251–253`.

```dart
Future<void> writeLayout(String value)
```

**Účel:** Zapíše surový JSON rozvržení do nastavení.

**Vstupy:** String value; adapter jej nemění.

**Výstup:** `Future<void>` z setDashboardLayoutRaw.

**Postup a větve:** Přímo deleguje na zápis dashboard_layout_v1.

**Vedlejší účinky:** Zápis do místního secure storage.

**Chyby a hranice:** Výchozí setter chybu nezachytává; zachytí ji až saveLayout, které zachová změnu paměti.

**Volající a souvislosti:** DashboardLayoutStore.saveLayout.

**Životní cyklus:** Jednotlivé volání není zajištěno generačním tokenem účtu.

<a id="symbol-65fc41e20f6914fd"></a>

## `UserSettingsDashboardLayoutBackend.readGarminSlots`

**ID:** SYMBOL-65fc41e20f6914fd. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:255–256`.

```dart
Future<String?> readGarminSlots()
```

**Účel:** Přečte text konfigurace čtyř Garmin pozic.

**Vstupy:** Bez argumentu; používá _settings.

**Výstup:** `Future<String?>` z getDashboardGarminSlotsRaw.

**Postup a větve:** Přímá delegace do _safeRead klíče dashboard_garmin_slots_v1.

**Vedlejší účinky:** Místní čtení secure storage, bez síťových metrik.

**Chyby a hranice:** Chyba čtení výchozí služby vrátí null a může vést k defaultSlots.

**Volající a souvislosti:** DashboardLayoutStore._load jako druhá četba.

**Životní cyklus:** Rozvržení karet se může přečíst dříve, ale publikuje se až po tomto výsledku.

<a id="symbol-0213abdd83cded45"></a>

## `UserSettingsDashboardLayoutBackend.writeGarminSlots`

**ID:** SYMBOL-0213abdd83cded45. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:258–260`.

```dart
Future<void> writeGarminSlots(String value)
```

**Účel:** Zapíše text výběru Garmin metrik do nastavení.

**Vstupy:** Povinný String value, normálně čtyřprvkový JSON seznam.

**Výstup:** `Future<void>` z setDashboardGarminSlotsRaw.

**Postup a větve:** Deleguje bez změny hodnoty na _storage.write.

**Vedlejší účinky:** Mění místní konfiguraci zobrazení.

**Chyby a hranice:** Setter nemá vlastní catch; saveGarminSlots chybu jen loguje.

**Volající a souvislosti:** DashboardLayoutStore.saveGarminSlots.

**Životní cyklus:** Nesynchronizuje pozice na server ani je nezajišťuje proti staršímu souběžnému zápisu.

<a id="symbol-77039100be1ef907"></a>

## `DashboardLayoutStore`

**ID:** SYMBOL-77039100be1ef907. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:263–364`.

```dart
class DashboardLayoutStore
```

**Účel:** Sdílí živé místní rozvržení mezi Přehledem a editorem.

**Vstupy:** Volitelný backend; jinak produkční adapter. Dva ValueNotifier výstupy.

**Výstup:** Store se singletonem instance a veřejnými layout/garminSlots listenables.

**Postup a větve:** Načte dvě části, publikuje modely a optimisticky zapisuje nové volby.

**Vedlejší účinky:** Mění paměť a místní úložiště, loguje chyby.

**Chyby a hranice:** Jedno _loaded je společné oběma částem; zápisy nejsou serializované ani generačně chráněné.

**Volající a souvislosti:** DashboardPage, editor a AccountSwitchCleanup.

**Životní cyklus:** Přepnutí účtu resetuje paměť; neukončí již rozběhnuté operace backendu.

<a id="symbol-ac88a25d1a4a1e07"></a>

## `DashboardLayoutStore.new`

**ID:** SYMBOL-ac88a25d1a4a1e07. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:265–266`.

```dart
DashboardLayoutStore({DashboardLayoutBackend? backend})
: _backendOverride = backend
```

**Účel:** Vytvoří samostatný store nad zvoleným backendem.

**Vstupy:** Nepovinný pojmenovaný DashboardLayoutBackend? backend.

**Výstup:** Nová instance s výchozími notifiery, _loaded false a generací 0.

**Postup a větve:** Přiřadí _backendOverride; produkční backend zatím nekonstruuje.

**Vedlejší účinky:** Bez čtení trezoru nebo registrace UI listenerů.

**Chyby a hranice:** Neobnovuje uložený stav automaticky; volající musí zajistit ensureLoaded.

**Volající a souvislosti:** Singleton instance, editorové testy a další izolované konstrukce.

**Životní cyklus:** Každá instance má vlastní paměť; produkční obrazovky sdílí singleton.

<a id="symbol-eef94405e7288553"></a>

## `DashboardLayoutStore._backend`

**ID:** SYMBOL-eef94405e7288553. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:272–273`.

```dart
DashboardLayoutBackend get _backend
```

**Účel:** Líně získá backend pro následující čtení nebo zápis.

**Vstupy:** Aktuální _backendOverride, případně null.

**Výstup:** DashboardLayoutBackend; při null uloží nový produkční adapter.

**Postup a větve:** Použije ??= UserSettingsDashboardLayoutBackend().

**Vedlejší účinky:** Při prvním přístupu vytvoří a zapamatuje adapter.

**Chyby a hranice:** Getter sám neověří, zda patří stále stejnému účtu.

**Volající a souvislosti:** _load, saveLayout a saveGarminSlots.

**Životní cyklus:** debugUseBackend může referenci vyměnit; již získanou operaci tím nezruší.

<a id="symbol-797d6354120acf81"></a>

## `DashboardLayoutStore.debugUseBackend`

**ID:** SYMBOL-797d6354120acf81. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:275–280`.

```dart
void debugUseBackend(DashboardLayoutBackend? backend)
```

**Účel:** Vymění backend a vyčistí paměť pro izolované testy.

**Vstupy:** DashboardLayoutBackend? backend; null vrací budoucí přístup k produkčnímu adapteru.

**Výstup:** void a výchozí hodnoty obou notifierů po resetInMemory.

**Postup a větve:** Přiřadí _backendOverride a zavolá resetInMemory.

**Vedlejší účinky:** Změní paměť, generaci a budoucí backend; nevymaže perzistentní data.

**Chyby a hranice:** Nečeká na staré operace; viditelnost visibleForTesting není provozní ovládání v UI.

**Volající a souvislosti:** Paměťové testy rozvržení a jejich tearDown.

**Životní cyklus:** Během této dokumentace nebyla metoda spuštěna.

<a id="symbol-89e7319e36378c18"></a>

## `DashboardLayoutStore.ensureLoaded`

**ID:** SYMBOL-89e7319e36378c18. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:294–298`.

```dart
Future<void> ensureLoaded()
```

**Účel:** Zajistí sdílené úvodní čtení při dosud nenačteném store.

**Vstupy:** Bez argumentu, používá _loaded a případné _loading.

**Výstup:** `Future<void>`; při _loaded ihned dokončená, jinak sdílená _load.

**Postup a větve:** _loaded gate, následně _loading ??= _load().

**Vedlejší účinky:** Může zahájit dvě místní čtení; samo nedělá síť.

**Chyby a hranice:** Skryté čtecí chyby výchozí služby se projeví jako defaults; předčasný save nastaví _loaded i pro druhou část.

**Volající a souvislosti:** DashboardPage.initState a editor.initState.

**Životní cyklus:** Není to obecná obnova při každém návratu; resetInMemory znovu otevře načítání.

<a id="symbol-a784b0ff03378d9d"></a>

## `DashboardLayoutStore._load`

**ID:** SYMBOL-a784b0ff03378d9d. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:300–316`.

```dart
Future<void> _load() async
```

**Účel:** Načte a společně zveřejní rozvržení i Garmin pozice.

**Vstupy:** Zachytí aktuální generaci a postupně rawLayout, rawSlots z backendu.

**Výstup:** `Future<void>`; při úspěchu oba notifiery a _loaded true.

**Postup a větve:** Await obou čtení, gate gen != _generation nebo _loaded; decode obou a publish; finally ruší _loading jen stejné generaci.

**Vedlejší účinky:** Čte storage, aktualizuje UI notifiery, při výjimce vypíše diagnostiku.

**Chyby a hranice:** Propagovaná druhá chyba nepublikuje ani první čtení; catch zachová dosavadní paměť. Save jedné části může potlačit zveřejnění druhé.

**Volající a souvislosti:** ensureLoaded jako sdílená počáteční Future.

**Životní cyklus:** Generační gate brání starému čtení po resetu, nikoli již běžícím zápisům.

<a id="symbol-a25d8ecbfab9a9a4"></a>

## `DashboardLayoutStore.decodeGarminSlots`

**ID:** SYMBOL-a25d8ecbfab9a9a4. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:318–325`.

```dart
static List<String> decodeGarminSlots(String? raw)
```

**Účel:** Obnoví čtyři Garmin klíče ze surového textu.

**Vstupy:** String? raw, případně chybný JSON, nesprávné typy nebo duplicitní metriky.

**Výstup:** `List<String>` délky 4 z defaultSlots nebo sanitizeSlots.

**Postup a větve:** Null/prázdný gate; jsonDecode a GarminMetricKeys.sanitizeSlots uvnitř catch.

**Vedlejší účinky:** Jen vytváří seznam; nic neměří nebo nezapisuje.

**Chyby a hranice:** Sanitizace ověřuje jednotlivé známé klíče, NE jedinečnost metrik; neplatný slot dostane svůj default.

**Volající a souvislosti:** _load a přímé modelové kontroly.

**Životní cyklus:** Vrací místní výběr položek; pomlčku chybějícího měření řeší jiný widget.

<a id="symbol-c7962a7bf2a5f8ed"></a>

## `DashboardLayoutStore.saveLayout`

**ID:** SYMBOL-c7962a7bf2a5f8ed. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:327–336`.

```dart
Future<void> saveLayout(DashboardLayout next) async
```

**Účel:** Okamžitě zveřejní nový model a pokusí se ho trvale zapsat.

**Vstupy:** DashboardLayout next připravený čistými transformacemi.

**Výstup:** `Future<void>`; při zachycené chybě zápisu se také dokončí bez error výsledku.

**Postup a větve:** Nastaví layout.value a _loaded true před await; v try encode a writeLayout.

**Vedlejší účinky:** Paměť změní ihned, později secure storage; chybu zapisuje do diagnostiky.

**Chyby a hranice:** Nemá rollback, bool potvrzení, write queue ani kontrolu _generation po await.

**Volající a souvislosti:** Editorový callback onChanged a resetToDefaults.

**Životní cyklus:** Novější změna paměti nemusí odpovídat pořadí dokončení dvou souběžných zápisů.

<a id="symbol-5f2c3562b81de69b"></a>

## `DashboardLayoutStore.saveGarminSlots`

**ID:** SYMBOL-5f2c3562b81de69b. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:338–347`.

```dart
Future<void> saveGarminSlots(List<String> slots) async
```

**Účel:** Upraví čtyři Garmin pozice v paměti a zkusí jejich uložení.

**Vstupy:** `List<String>` slots, který může být neúplný nebo obsahovat neznámé klíče.

**Výstup:** `Future<void>`; garminSlots dostane sanitizovaný čtyřprvkový seznam.

**Postup a větve:** sanitizeSlots, notifier a _loaded true před await; jsonEncode a writeGarminSlots v try.

**Vedlejší účinky:** Okamžitá změna karty/editoru a pozdější místní zápis.

**Chyby a hranice:** Chybu zápisu pouze loguje; sanitizace nededupuje a není generační ochrana zápisu.

**Volající a souvislosti:** _setSlot a resetToDefaults.

**Životní cyklus:** Stejné _loaded patří i rozvržení; tato editace během úvodního čtení může potlačit načtení layout.

<a id="symbol-9953e4748b9032c0"></a>

## `DashboardLayoutStore.resetToDefaults`

**ID:** SYMBOL-9953e4748b9032c0. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:349–353`.

```dart
Future<void> resetToDefaults() async
```

**Účel:** Vrátí dvě části rozvržení na výchozí nastavení.

**Vstupy:** Bez argumentu; defaults model a defaultSlots z konstant.

**Výstup:** `Future<void>` po dvou postupných save operacích.

**Postup a větve:** Await saveLayout(defaults), potom await saveGarminSlots(defaultSlots).

**Vedlejší účinky:** Mění notifiery a dva samostatné místní klíče.

**Chyby a hranice:** Není atomická transakce; obě save pohltí své chyby. Korekční přepínač tím není resetován.

**Volající a souvislosti:** Editor._reset přes tlačítko Obnovit výchozí.

**Životní cyklus:** Zobrazené dokončení není potvrzení úspěšného trvalého zápisu obou klíčů.

<a id="symbol-928995e5b9c9de7f"></a>

## `DashboardLayoutStore.resetInMemory`

**ID:** SYMBOL-928995e5b9c9de7f. **Zdroj:** `mobile/lib/core/services/dashboard_layout_store.dart:355–363`.

```dart
void resetInMemory()
```

**Účel:** Vynuluje sdílenou paměť při účtovém úklidu nebo výměně backendu.

**Vstupy:** Bez argumentu; současná generace a oba notifiery.

**Výstup:** void, _loaded false, _loading null a obě výchozí hodnoty.

**Postup a větve:** Zvýší _generation, uvolní stav čtení a zveřejní defaults.

**Vedlejší účinky:** Přiřadí obě výchozí hodnoty bez dalšího čtení. ValueNotifier oznámí změnu posluchačům pouze při nerovnosti podle ==; při již stejné hodnotě nemusí vzniknout nová notifikace ani překreslení.

**Chyby a hranice:** Sám nemaže storage, neruší pending Future ani nepotlačuje dokončení starého zápisu.

**Volající a souvislosti:** AccountSwitchCleanup po mazání osobních klíčů; debugUseBackend.

**Životní cyklus:** Další ensureLoaded čte znovu, starý _load neprojde generačním gate.

**Podklad notifikace:** [Flutter ValueNotifier.value](https://api.flutter.dev/flutter/foundation/ValueNotifier/value.html); přesný lokální setter se nejprve vrací při `_value == newValue` a teprve jinak volá `notifyListeners()`. Jde o kontrakt SDK, nikoli nový telefonní běh.

## Pole a konstanty bez nových funkcí

- `static const String iob = 'iob'` — Aktivní inzulín; přesouvatelná karta a člen warningCapable pro neúplnou dávku. Zdrojový řádek 31; FIELD-DASHBOARD-LAYOUT-01.
- `static const String cartridge = 'cartridge'` — Náplň pera; přesouvatelná a varovná karta. Zdrojový řádek 32; FIELD-DASHBOARD-LAYOUT-02.
- `static const String sensor = 'sensor'` — Životnost senzoru; přesouvatelná a varovná karta. Zdrojový řádek 33; FIELD-DASHBOARD-LAYOUT-03.
- `static const String supplies = 'supplies'` — Docházející zásoby; přesouvatelná a varovná karta, skutečná větev závisí na nízkých položkách. Zdrojový řádek 34; FIELD-DASHBOARD-LAYOUT-04.
- `static const String garmin = 'garmin'` — Karta Garminu; skrytí nevyvolává návrat při varování. Zdrojový řádek 35; FIELD-DASHBOARD-LAYOUT-05.
- `static const String oura = 'oura'` — Karta připravenosti Oura; závisí na datech i záměru nositelnosti. Zdrojový řádek 36; FIELD-DASHBOARD-LAYOUT-06.
- `static const String morningStrain = 'morning_strain'` — Odvozená ranní zátěž; schování zde nevypíná výpočet. Zdrojový řádek 37; FIELD-DASHBOARD-LAYOUT-07.
- `static const String tir = 'tir'` — Místní čas v rozmezí; zde se mění zobrazení, nikoli výpočet. Zdrojový řádek 38; FIELD-DASHBOARD-LAYOUT-08.
- `static const String appointment = 'appointment'` — Příští kontrola; bez termínu může chybět i při zapnutém zobrazení. Zdrojový řádek 39; FIELD-DASHBOARD-LAYOUT-09.
- `static const String recent = 'recent'` — Poslední záznamy; přesouvatelný seznam. Zdrojový řádek 40; FIELD-DASHBOARD-LAYOUT-10.
- `static const String cgm = 'cgm'` — Pevná horní oblast glykémie, mimo order i hidden. Zdrojový řádek 57; FIELD-DASHBOARD-LAYOUT-11.
- `static const String appNotRunning = 'app_not_running'` — Pevný stavový pruh, jeho existence je podmíněná stavem aplikace. Zdrojový řádek 58; FIELD-DASHBOARD-LAYOUT-12.
- `static const String rescue = 'rescue'` — Pevná akce léčby hypoglykémie; zdejší editor ji neodstraňuje. Zdrojový řádek 59; FIELD-DASHBOARD-LAYOUT-13.
- `static const String sickDay = 'sick_day'` — Pevné upozornění možné nemoci, podmínku řeší datový widget. Zdrojový řádek 60; FIELD-DASHBOARD-LAYOUT-14.
- `static const List<String> defaultOrder` — Deset známých id v pořadí iob, cartridge, sensor, supplies, garmin, oura, morning_strain, tir, appointment, recent. Používá normalizace i výchozí model. Zdrojový řádek 43; FIELD-DASHBOARD-LAYOUT-15.
- `static const List<String> fixedTop` — Čtyři id cgm, app_not_running, rescue, sick_day; editor nemá jejich přepínače. Seznam sám nevynucuje vykreslení. Zdrojový řádek 62; FIELD-DASHBOARD-LAYOUT-16.
- `static const Set<String> warningCapable` — Čtyři id iob/cartridge/sensor/supplies, která ze skrytého stavu dostanou onlyWhenWarning. Zdrojový řádek 76; FIELD-DASHBOARD-LAYOUT-17.
- `static const DashboardLayout defaults` — Konstantní model: defaultOrder a prázdná konstantní množina hidden. Zdrojový řádek 102; FIELD-DASHBOARD-LAYOUT-18.
- `final List<String> order;` — Pořadí známých přesouvatelných karet, veřejné cesty zajišťují každý id právě jednou. Zdrojový řádek 106; FIELD-DASHBOARD-LAYOUT-19.
- `final Set<String> hidden;` — Uživatelské skrytí známých přesouvatelných karet; nezávislé na aktuálních varováních. Zdrojový řádek 109; FIELD-DASHBOARD-LAYOUT-20.
- `final UserSettingsService _settings;` — Finální delegát produkčního adapteru; konkrétní klíče a chybové chování jsou v UserSettingsService. Zdrojový řádek 246; FIELD-DASHBOARD-LAYOUT-21.
- `static final DashboardLayoutStore instance` — Společný produkční store; editor jej nevlastní a nedisponuje jeho notifiery. Zdrojový řádek 269; FIELD-DASHBOARD-LAYOUT-22.
- `DashboardLayoutBackend? _backendOverride;` — Volitelný/líně uložený backend; null přejde na produkční adapter při dalším přístupu. Zdrojový řádek 271; FIELD-DASHBOARD-LAYOUT-23.
- `final ValueNotifier<DashboardLayout> layout` — Živý model pro Přehled i editor, zpočátku defaults; změna předchází zápisu. Zdrojový řádek 282; FIELD-DASHBOARD-LAYOUT-24.
- `final ValueNotifier<List<String>> garminSlots` — Čtyři známé klíče metrik pro editor i kartu; výchozí heart_rate/body_battery/stress/steps. Zdrojový řádek 285; FIELD-DASHBOARD-LAYOUT-25.
- `bool _loaded = false;` — Jeden společný příznak dokončeného načtení nebo libovolného save; není potvrzením zápisu obou částí. Zdrojový řádek 288; FIELD-DASHBOARD-LAYOUT-26.
- `Future<void>? _loading;` — Sdílená počáteční Future; reset ji odpojí, starou operaci tím fyzicky neruší. Zdrojový řádek 289; FIELD-DASHBOARD-LAYOUT-27.
- `int _generation = 0;` — Zneplatní publikaci starého čtení po resetInMemory; zápisy jeho token nekontrolují. Zdrojový řádek 292; FIELD-DASHBOARD-LAYOUT-28.
