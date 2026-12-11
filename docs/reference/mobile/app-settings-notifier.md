# Aplikační notifier: jazyk, vzhled a místní volby

[Reference](../README.md) · [Živý vzhled](../../technika/vzhled-aplikace.md) · [Rozpis dávky](../../technika/rozpis-davky.md)

Historický přehled patnácti karet doplňuje úzká revize šesti aktuálních rolí vzhledu k 5. 11. 2026 a samostatně označený odstraněný wrapper. Ostatní staré karty a jejich data se tím neobnovují. Původní U6 rozpis a jeho 22 dokumentačních kontrol zůstávají historickým dokladem, nikoli novým testem Flutteru. [Vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/core/services/app_settings_notifier.dart`

<a id="symbol-80d4ccac95a14137"></a>
### `AppSettingsNotifier`

**ID:** `SYMBOL-80d4ccac95a14137` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:10`

```dart
class AppSettingsNotifier
```

Drží živý jazyk a vzhled a oznamuje změny UI.

**Vstupy, výsledek, účinky a meze:** Locale, účinný ThemeMode, AccentPreset a oddělené ValueNotifiery prostřiků a výchozího rozpisu dávky. Rozpis je staticky sdílený přes RozpisVypoctuStore; obecná oznámení poslouchá MaterialApp/přehled. Historický přehled čtyř závislostí doplňuje nynější konstruktor o `AppearanceStore`; změna této vazby je popsána v jeho kartě, bez nové revize celého těla třídy. Třída nemá vlastní dispose samostatného notifieru prostřiků.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-948d916d082a68dd"></a>
### `AppSettingsNotifier.new`

**ID:** `SYMBOL-948d916d082a68dd` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:14`

```dart
AppSettingsNotifier({required UserSettingsService settingsService, AccentStore accentStore = const AccentStore(), PenPrimeDisplayStore penPrimeDisplayStore = const PenPrimeDisplayStore(), RozpisVypoctuStore rozpisVypoctuStore = const RozpisVypoctuStore(), AppearanceStore appearanceStore = const AppearanceStore()})
```

Vytvoří aplikační notifier a naváže pět závislostí včetně nového úložiště vzhledu.

**Vstupy a výsledek:** Povinný UserSettingsService settingsService; volitelné AccentStore, PenPrimeDisplayStore, RozpisVypoctuStore a AppearanceStore mají uvedené const výchozí konstruktory. Výsledek: `Nová instance AppSettingsNotifier.`

**Postup a stav:** Předané závislosti uloží do final polí. AppearanceStore se přiřadí do _appearanceStore. Samotný konstruktor nic nenačítá ani neukládá. Pole _appearance je inicializováno na AppearanceMode.defaultMode; dependency deklaruje tento default jako dark. Nevzniká důkaz dříve uložené preference.

**Chyby a účinky:** Vlastní initializer nemá catch. Není zde žádný storage/network await. Chyby případného vytváření předaných závislostí nejsou tímto tělem obsluhovány. Přiřazení závislostí a inicializace instance; bez notifyListeners.

**Čas a souběh:** Synchronní vytvoření. Nezahajuje load, neřídí životnost storage ani konkurenční operace.

**Souvislosti:** injection.dart164–167: konstrukce s settingsService, await load a až poté singleton registrace. [Technický tok](../../technika/vzhled-aplikace.md).

**Doložení:** Vlastní zdrojový výklad aktuálního těla k 5. 11. 2026; žádná aplikace, uložené preference ani obrazovka nebyly vykonány. Dřívější runtime doklady tohoto symbolu zůstávají historií.

<a id="symbol-ab04bf705346d1cb"></a>
### `AppSettingsNotifier.zobrazitRozpisVypoctu`

**ID:** `SYMBOL-ab04bf705346d1cb` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:32`

```dart
ValueNotifier<bool> get zobrazitRozpisVypoctu
```

Zpřístupní jeden sdílený notifier výchozího rozpisu dávky.

**Vstupy, výsledek, účinky a meze:** Vrací RozpisVypoctuStore.zobrazitAutomaticky, nikoli notifier oddělený pro instanci. Konkrétní již otevřená karta si drží vlastní booleanskou kopii.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-6b0f0d33ab92d9d9"></a>
### `AppSettingsNotifier.setZobrazitRozpisVypoctu`

**ID:** `SYMBOL-6b0f0d33ab92d9d9` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:38`

```dart
Future<void> setZobrazitRozpisVypoctu(bool zobrazit)
```

Předá změnu výchozího rozbalení úložišti rozpisu.

**Vstupy, výsledek, účinky a meze:** Deleguje save; nevolá obecné notifyListeners. Store nejprve mění sdílenou paměť a potom zkouší prefs, jeho chyby mají vlastní obsluhu.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-fc98b6ebf6c18d2d"></a>
### `AppSettingsNotifier.setZobrazitProstrikPera`

**ID:** `SYMBOL-fc98b6ebf6c18d2d` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:53`

```dart
Future<void> setZobrazitProstrikPera(bool zobrazit)
```

Okamžitě přepne viditelnost prostřiků a pokusí se ji uložit.

**Vstupy, výsledek, účinky a meze:** Samostatný ValueNotifier, pak PenPrimeDisplayStore.save. Obecný notifyListeners nevolá; chyba persistence může ponechat volbu jen v paměti. Nemění dávky, IOB nebo náplň.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-7f95a133ed021b58"></a>
### `AppSettingsNotifier.locale`

**ID:** `SYMBOL-7f95a133ed021b58` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:67`

```dart
Locale get locale
```

Vrátí aktuální Locale UI.

**Vstupy, výsledek, účinky a meze:** Synchronní paměťový getter bez čtení disku; při selhání zápisu se může lišit od uložené hodnoty.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-651aa7a438e33a9c"></a>
### `AppSettingsNotifier.themeMode`

**ID:** `SYMBOL-651aa7a438e33a9c` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:73`

```dart
ThemeMode get themeMode
```

Poskytne ThemeMode používaný při sestavení MaterialApp.

**Vstupy a výsledek:** Žádné parametry; čte _appearance. Výsledek: `ThemeMode.`

**Postup a stav:** Vrátí _appearance.themeMode. Enum dependency mapuje dark/light/system na stejnojmenné Flutter ThemeMode. Nevolá effectiveThemeMode. Odráží current appearance; samostatný legacy setThemeMode tuto hodnotu nemění.

**Chyby a účinky:** Bez vlastního I/O, await nebo catch. Žádné.

**Čas a souběh:** Synchronní getter; není důkazem skutečně vykreslené obrazovky nebo kontrastu.

**Souvislosti:** app.dart33 a49 jej předává MaterialApp a MaterialApp.router; listenable context20 naslouchá notifieru. [Technický tok](../../technika/vzhled-aplikace.md).

**Doložení:** Vlastní zdrojový výklad aktuálního těla k 5. 11. 2026; žádná aplikace, uložené preference ani obrazovka nebyly vykonány. Dřívější runtime doklady tohoto symbolu zůstávají historií.

<a id="symbol-0775ac8e254095f3"></a>
### `AppSettingsNotifier.accent`

**ID:** `SYMBOL-0775ac8e254095f3` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:77`

```dart
AccentPreset get accent
```

Vrátí aktuální AccentPreset UI.

**Vstupy, výsledek, účinky a meze:** Synchronní paměťový getter bez čtení disku; při selhání zápisu se může lišit od uložené hodnoty.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-ae4893c7e3c4f72c"></a>
### `AppSettingsNotifier.load`

**ID:** `SYMBOL-ae4893c7e3c4f72c` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:80`

```dart
Future<void> load()
```

Sekvenčně načte počáteční místní nastavení notifieru.

**Vstupy a výsledek:** Žádné parametry; používá navázané services/stores. Výsledek: `Future<void>.`

**Postup a stav:** Await getLanguage, nastaví Locale(lang); await AppearanceStore.load do _appearance; await AccentStore.load; await PenPrimeDisplayStore.load do samostatného ValueNotifieru; nakonec await RozpisVypoctuStore.load. Jednotlivá pole se mění průběžně po dokončení příslušného await. AppearanceStore vrací při svém zachyceném selhání defaultMode; nejde o celkový fallback všech kroků.

**Chyby a účinky:** V tomto těle není catch ani rollback. Výjimka nepohlcená závislostí zastaví další kroky a ponechá již přiřazený stav. Při injektované implementaci lze chybu přenést i z load vzhledu. Čtení závislostí a nastavení paměťových polí/notifierů; vlastní obecný notifyListeners chybí. Přijaté účinky sousedních stores nejsou znovu přezkoumány.

**Čas a souběh:** Pořadí await je sekvenční, bez zámku, generačního guardu či kontroly účtu. Souběžný setAppearance může být později přepsán výsledkem load.

**Souvislosti:** injection.dart166 čeká před registrací aplikační instance; vlastní opětovné volání za běhu by zde obecné oznámení nedoplnilo. [Technický tok](../../technika/vzhled-aplikace.md).

**Doložení:** Vlastní zdrojový výklad aktuálního těla k 5. 11. 2026; žádná aplikace, uložené preference ani obrazovka nebyly vykonány. Dřívější runtime doklady tohoto symbolu zůstávají historií.

<a id="symbol-326f62d9f36ba81f"></a>
### `AppSettingsNotifier.setAccent`

**ID:** `SYMBOL-326f62d9f36ba81f` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:98`

```dart
Future<void> setAccent(AccentPreset preset)
```

Přepne akcent a vyvolá překreslení před uložením.

**Vstupy, výsledek, účinky a meze:** Stejná hodnota→nic včetně retry zápisu. Jinak změna pole, notifyListeners, await save. Po neúspěšném uložení může stejná volba další pokus přeskočit.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-089c64c816cba5be"></a>
### `AppSettingsNotifier.setLocale`

**ID:** `SYMBOL-089c64c816cba5be` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:107`

```dart
Future<void> setLocale(String languageCode)
```

Změní jazyk a po uložení oznámí změnu.

**Vstupy, výsledek, účinky a meze:** Locale nastaví před await setLanguage; po úspěchu notifyListeners. Chyba může ponechat změněnou paměť bez oznámení. Podporu languageCode nevaliduje.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-a5f689a148b38b10"></a>
### `AppSettingsNotifier.setThemeMode`

**ID:** `SYMBOL-a5f689a148b38b10` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:126`

```dart
Future<void> setThemeMode(String mode)
```

Zachová delegovaný zápis starší textové volby režimu odděleně od živého vzhledu.

**Vstupy a výsledek:** String mode; vlastní metoda nevaliduje povolené hodnoty. Výsledek: `Future<void>.`

**Postup a stav:** Pouze await _settings.setThemeMode(mode). Nevytváří AppearanceMode, nevolá effectiveThemeMode, nepřiřazuje _appearance a nevolá notifyListeners. Nemění živý appearance; důsledky vlastního legacy settings writeru zůstávají v jeho dřívějším scope.

**Chyby a účinky:** Vlastní tělo nemá catch, přenáší nepohlcené selhání delegované Future. Jen delegovaný zápis UserSettingsService; žádný vlastní zápis nového AppearanceStore.

**Čas a souběh:** Bez lokální synchronizace nebo obnovy vzhledu po await.

**Souvislosti:** settings_cubit.dart136–139 nejprve emitne textový state a pak await tuto metodu; tato návaznost sama nepřepíná MaterialApp. [Technický tok](../../technika/vzhled-aplikace.md).

**Doložení:** Vlastní zdrojový výklad aktuálního těla k 5. 11. 2026; žádná aplikace, uložené preference ani obrazovka nebyly vykonány. Dřívější runtime doklady tohoto symbolu zůstávají historií.

<a id="symbol-0b388ad6961cb6b5"></a>
### `AppSettingsNotifier.pingListeners`

**ID:** `SYMBOL-0b388ad6961cb6b5` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:130`

```dart
void pingListeners()
```

Oznámí změnu nastavení, které notifier přímo nedrží.

**Vstupy, výsledek, účinky a meze:** Jen notifyListeners, bez persistence; používá například změna vyhlazení grafu.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-c33555623c8d0b54"></a>
### `AppSettingsNotifier._parseThemeMode`

**ID:** `SYMBOL-c33555623c8d0b54` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:114`

```dart
static ThemeMode _parseThemeMode(String mode)
```

Historická deklarace byla z aktuálního zdroje odstraněna.

**Vstupy, výsledek, účinky a meze:** Přijatý starý zdroj obsahoval jednořádkový forwarder do `effectiveThemeMode`. Aktuální zdroj již deklaraci ani volání `_parseThemeMode` neobsahuje. Kotva a původní podpis zůstávají pro čtení historie; nejde o alias nového getteru `appearance` ani setteru `setAppearance`.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-c9cd42760fc47c78"></a>
### `AppSettingsNotifier.effectiveThemeMode`

**ID:** `SYMBOL-c9cd42760fc47c78` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:136`

```dart
static ThemeMode effectiveThemeMode(String stored)
```

Historický samostatný pomocník převádí text na tmavý režim; není zdrojem současného getteru `themeMode`.

**Vstupy, výsledek, účinky a meze:** Přijaté tělo pomocníka zůstává beze změny: `dark`/`light`/`system` i neznámý text vedou na `ThemeMode.dark`. Tento výsledek se netýká aktuální volby `AppearanceMode` předávané přes getter `themeMode`; z pomocníka proto nelze odvozovat nedostupnost světlého nebo systémového vzhledu.

**Souvislosti:** [Živý vzhled](../../technika/vzhled-aplikace.md), [rozpis dávky](../../technika/rozpis-davky.md). DI načítá službu před UI, MaterialApp naslouchá obecným změnám; dlaždice prostřiků a rozpisu používají oddělené hodnoty.

<a id="symbol-e7e0916a4c7a631d"></a>
### `AppSettingsNotifier.appearance`

**ID:** `SYMBOL-e7e0916a4c7a631d` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:70`

```dart
AppearanceMode get appearance
```

Vrátí aktuální softwarovou volbu režimu vzhledu.

**Vstupy a výsledek:** Žádné parametry; čte _appearance této instance. Výsledek: `AppearanceMode.`

**Postup a stav:** Jediný výraz vrátí _appearance; nepřekládá starý text režimu. Před prvním load jde o AppearanceMode.defaultMode, po load nebo setAppearance o jejich poslední přiřazený stav.

**Chyby a účinky:** Bez vlastního I/O, await nebo catch. Žádné; neoznamuje ani neukládá.

**Čas a souběh:** Synchronní snapshot pole, nikoli potvrzení trvalého uložení.

**Souvislosti:** appearance_mode_tile.dart46/70 čte aktuální vybraný enum; bounded caller není úplná revize dlaždice. [Technický tok](../../technika/vzhled-aplikace.md).

**Doložení:** Vlastní zdrojový výklad aktuálního těla k 5. 11. 2026; žádná aplikace, uložené preference ani obrazovka nebyly vykonány. Dřívější runtime doklady tohoto symbolu zůstávají historií.

<a id="symbol-10856d94e4ca1e7b"></a>
### `AppSettingsNotifier.setAppearance`

**ID:** `SYMBOL-10856d94e4ca1e7b` · **Umístění:** `mobile/lib/core/services/app_settings_notifier.dart:116`

```dart
Future<void> setAppearance(AppearanceMode mode)
```

Přepne živý appearance enum a pokusí se jej uložit.

**Vstupy a výsledek:** AppearanceMode mode. Výsledek: `Future<void>.`

**Postup a stav:** Pokud mode == _appearance, okamžitě vrátí. Jinak nastaví _appearance, zavolá notifyListeners a až potom await _appearanceStore.save(mode). Paměť i oznámení předcházejí dokončení zápisu. Stejná hodnota neprovádí retry uložení.

**Chyby a účinky:** Vlastní tělo nemá catch/rollback. Výchozí AppearanceStore zachytí své storage výjimky, takže dokončený Future není durability receipt. Injektovaná implementace může chybu propagovat po změně pole a oznámení. Mění _appearance, oznamuje posluchačům, deleguje uložení. V samotném těle není přímá změna dávky ani klinického prahu; účinky registrovaných posluchačů se zde neposuzují.

**Čas a souběh:** Bez busy/zámku/generace. Dva různé režimy mohou zahájit zápisy bez čekání na předchozí; tělo nezaručuje pořadí jejich dokončení.

**Souvislosti:** appearance_mode_tile.dart99–102 zavře panel a spustí unawaited(notifier.setAppearance(mode)); zavření panelu nepotvrzuje zápis. [Technický tok](../../technika/vzhled-aplikace.md).

**Doložení:** Vlastní zdrojový výklad aktuálního těla k 5. 11. 2026; žádná aplikace, uložené preference ani obrazovka nebyly vykonány. Dřívější runtime doklady tohoto symbolu zůstávají historií.

