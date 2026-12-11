# Úložiště softwarového režimu vzhledu

[Reference](../README.md) · [Technický tok](../../technika/rezim-vzhledu-uloziste.md) · [Notifier](app-settings-notifier.md)

Sedm ručně vymezených rolí souboru `mobile/lib/core/theme/appearance_store.dart`: enum, třída, dva konstruktory a tři metody. Čtyři pole patří pod vlastníky, nejsou další funkce. Výklad k 5. 11. 2026 je pouze zdrojový; skutečné preference nebyly čteny.

<a id="symbol-fb8eb499b58369cc"></a>
## `AppearanceMode`

**ID:** `SYMBOL-fb8eb499b58369cc` · **Umístění:** `mobile/lib/core/theme/appearance_store.dart:20`

```dart
enum AppearanceMode
```

Vymezí tři režimy softwarového vzhledu.

**Vstupy:** Enum deklaruje hodnoty dark, light a system; nejde o tři samostatné funkce.

**Výsledek:** `AppearanceMode`.

**Postup:** Hodnoty nesou dvojice dark/`ThemeMode.dark`, light/`ThemeMode.light` a system/`ThemeMode.system`. defaultMode je `AppearanceMode.dark`.

**Účinky a chyby:** Žádné I/O, preference, oznámení nebo výpočet zdravotních hodnot. Deklarace neobsahuje vlastní catch nebo validaci externích dat.

**Čas a souběh:** Neměnné hodnoty, žádný await, čas nebo účet.

**Volající a meze:** `AppearanceMode.fromId` používá values; load vrací tento typ a save ukládá id. Samostatný notifier čte themeMode. Pouze zdrojový softwarový kontrakt. Žádné skutečné preference, logy, plugin, obrazovka, kontrast, klinika ani nasazení nebyly ověřeny.

| Pole | Typ | Význam |
|---|---|---|
| `id` | `final String` | Přesný uložený identifikátor volby. |
| `themeMode` | `final ThemeMode` | Odpovídající Flutter režim. |
| `defaultMode` | `static const AppearanceMode` | `AppearanceMode.dark`. |

**Ruční příklad — NOT_EXECUTED:** Tři deklarované režimy a výchozí dark; system není čtvrtá varianta ani senzorové pravidlo.

<a id="symbol-2d593a68746c3b7b"></a>
## `AppearanceMode.new`

**ID:** `SYMBOL-2d593a68746c3b7b` · **Umístění:** `mobile/lib/core/theme/appearance_store.dart:25`

```dart
const AppearanceMode(this.id, this.themeMode)
```

Naváže identifikátor a Flutter režim při vytvoření deklarovaných enum hodnot.

**Vstupy:** Poziční parametry navázané na pole `this.id` a `this.themeMode` jsou navázané na final `String` id a final `ThemeMode` themeMode.

**Výsledek:** `AppearanceMode`.

**Postup:** Const konstruktor pouze přiřadí obě final pole. Nemá vlastní další tělo nebo normalizaci.

**Účinky a chyby:** Pouze deklarativní inicializace final polí; bez I/O. Žádná vlastní runtime chybová větev.

**Čas a souběh:** Synchronní const inicializace.

**Volající a meze:** Tři enum deklarace na řádcích 21–23; není to factory pro libovolnou novou uživatelskou volbu. Pouze zdrojový softwarový kontrakt. Žádné skutečné preference, logy, plugin, obrazovka, kontrast, klinika ani nasazení nebyly ověřeny.

**Ruční příklad — NOT_EXECUTED:** Páry `String`/`ThemeMode` se přiřadí bez I/O nebo normalizace.

<a id="symbol-12beb7d87f1afee1"></a>
## `AppearanceMode.fromId`

**ID:** `SYMBOL-12beb7d87f1afee1` · **Umístění:** `mobile/lib/core/theme/appearance_store.dart:38`

```dart
static AppearanceMode fromId(String? id)
```

Převede nullable textový identifikátor na známou enum hodnotu.

**Vstupy:** `String?` id; null je přípustný vstup.

**Výsledek:** `AppearanceMode`.

**Postup:** Projde `AppearanceMode.values` v deklarovaném pořadí; při přesné shodě m.id == id vrátí m. Jinak vrátí defaultMode. Neprovádí trim ani změnu velikosti písmen.

**Účinky a chyby:** Žádné účinky mimo vrácenou hodnotu. Neznámý text a null jsou řešeny fallbackem dark, nikoli explicitní výjimkou.

**Čas a souběh:** Synchronní průchod třemi deklarovanými hodnotami bez účtu nebo generace.

**Volající a meze:** `AppearanceStore.load` předává `String` nebo null. Pouze zdrojový softwarový kontrakt. Žádné skutečné preference, logy, plugin, obrazovka, kontrast, klinika ani nasazení nebyly ověřeny.

**Ruční příklad — NOT_EXECUTED:** light vrátí light; Light, mezery navíc nebo null vrátí dark.

<a id="symbol-387db072391583bd"></a>
## `AppearanceStore`

**ID:** `SYMBOL-387db072391583bd` · **Umístění:** `mobile/lib/core/theme/appearance_store.dart:46`

```dart
class AppearanceStore
```

Sdruží čtení a zápis jedné místní předvolby vzhledu.

**Vstupy:** Prázdný const konstruktor; metody load a save mají vlastní vstupy.

**Výsledek:** `AppearanceStore`.

**Postup:** Klíč `prefKey` má hodnotu `app_vzhled_rezim`. Load čte přes preference API, save zapisuje mode.id. Žádná vlastní metoda neprovádí migraci nebo mazání.

**Účinky a chyby:** Až metody získávají preference API; třída sama nevlastní načtenou volbu, účetní namespace nebo vlastní cache pole. To nepopisuje celé interní chování SDK. Samostatné try/catch patří do load/save; nejsou transakcí mezi operacemi.

**Čas a souběh:** Žádný vlastní zámek, generační čítač, expirace nebo kontrola účtu.

**Volající a meze:** `AppSettingsNotifier` má store jako výchozí konstruktorovou závislost a používá load/setAppearance; jeho celá revize není součástí tohoto balíku. Pouze zdrojový softwarový kontrakt. Žádné skutečné preference, logy, plugin, obrazovka, kontrast, klinika ani nasazení nebyly ověřeny.

| Pole | Typ | Význam |
|---|---|---|
| `prefKey` | `static const String` | Software klíč app_vzhled_rezim, nikoli přečtená uživatelská hodnota. |

**Ruční příklad — NOT_EXECUTED:** Dvě instance používají tentýž klíč; není to namespace účtu nebo důkaz vlastní instance cache.

<a id="symbol-02f70c3d2eb8612b"></a>
## `AppearanceStore.new`

**ID:** `SYMBOL-02f70c3d2eb8612b` · **Umístění:** `mobile/lib/core/theme/appearance_store.dart:47`

```dart
const AppearanceStore()
```

Vytvoří bezstavový store bez přístupu k platformě.

**Vstupy:** Žádné parametry.

**Výsledek:** `AppearanceStore`.

**Postup:** Prázdný const konstruktor končí středníkem. Nevolá `SharedPreferences.getInstance()`, load ani save.

**Účinky a chyby:** Žádné čtení preference, log nebo zahájená asynchronní práce. Žádná vlastní chybová větev.

**Čas a souběh:** Synchronní vytvoření, bez vlastních prostředků vyžadujících `dispose`.

**Volající a meze:** Výchozí argument appearanceStore v notifieru. Pouze zdrojový softwarový kontrakt. Žádné skutečné preference, logy, plugin, obrazovka, kontrast, klinika ani nasazení nebyly ověřeny.

**Ruční příklad — NOT_EXECUTED:** Vytvoření const store nevolá getInstance a nic nezapisuje.

<a id="symbol-5996c632b5010c5d"></a>
## `AppearanceStore.load`

**ID:** `SYMBOL-5996c632b5010c5d` · **Umístění:** `mobile/lib/core/theme/appearance_store.dart:56`

```dart
Future<AppearanceMode> load()
```

Načte režim a při neznámém typu nebo zachycené chybě použije výchozí volbu.

**Vstupy:** Žádné parametry; použije statický prefKey.

**Výsledek:** `Future<AppearanceMode>`.

**Postup:** V try await `SharedPreferences.getInstance()`, pak prefs.get(prefKey). Do fromId předá v is `String` ? v : null. Catch(e) předá debugPrint diagnostiku obsahující e a vrátí defaultMode.

**Účinky a chyby:** Získání preference API, čtení klíče a při zachyceném selhání diagnostika. Nevolá `setString` ani `notifyListeners`. Selhání try větve včetně getInstance/get jsou zachycena. Samotný debugPrint v catch nemá další vlastní ochranu. Přesný statický logový popisek zůstává opaque.

**Čas a souběh:** Neserializuje se vůči souběžným load/save. Get API má `Object?` a jeho přečtená deklarace přistupuje k preference cache; to není zde nově doložené čerstvé fyzické načtení z disku.

**Volající a meze:** `AppSettingsNotifier.load` čeká na výsledek při svém sekvenčním načítání; nejde o nový runtime důkaz. Pouze zdrojový softwarový kontrakt. Žádné skutečné preference, logy, plugin, obrazovka, kontrast, klinika ani nasazení nebyly ověřeny.

**Ruční příklad — NOT_EXECUTED:** Jiný uložený typ nebo neznámý text vede na default. Selhání getInstance/get vede do diagnostiky a pak na default; další selhání diagnostiky nemá vlastní catch.

<a id="symbol-cf50bcc825df1405"></a>
## `AppearanceStore.save`

**ID:** `SYMBOL-cf50bcc825df1405` · **Umístění:** `mobile/lib/core/theme/appearance_store.dart:68`

```dart
Future<void> save(AppearanceMode mode)
```

Předá identifikátor enum volby k uložení a obslouží chybu zápisu.

**Vstupy:** `AppearanceMode` mode.

**Výsledek:** `Future<void>`.

**Postup:** V try await `SharedPreferences.getInstance()` a await `prefs.setString(prefKey, mode.id)`. Návratový `bool` nevyhodnotí. Catch(e) předá debugPrint diagnostiku obsahující e; explicitně chybu znovu nevyhodí.

**Účinky a chyby:** Delegovaný zápis a případná diagnostika. Nemění pole notifieru ani nevolá notifyListeners. Výjimka try větve je zachycena. `false` z `setString` nemá vlastní chybovou větev; ani catch nezavádí retry, rollback nebo potvrzení durability. Samotná diagnostika nemá další catch.

**Čas a souběh:** Neserializuje dokončení více zápisů a nepřidává generační guard. Každé volání používá stejný klíč, nikoli merge celé mapy předvoleb.

**Volající a meze:** `AppSettingsNotifier.setAppearance` zapisuje až po změně svého pole a oznámení; uzavření panelu není ACK ze store. Pouze zdrojový softwarový kontrakt. Žádné skutečné preference, logy, plugin, obrazovka, kontrast, klinika ani nasazení nebyly ověřeny.

**Ruční příklad — NOT_EXECUTED:** `false` ze `setString` je ignorováno; zachycená storage výjimka vede do diagnostiky bez retry. Dokončená Future nepotvrzuje trvalý zápis.

Popsán je zdrojový tok práce s předvolbou. Dokončení zápisu samo nedokládá skutečný uložený stav; tento přehled neobsahuje skutečné logy ani hodnoty předvoleb. Nejde o plné ověření platformy nebo volajícího notifieru.
