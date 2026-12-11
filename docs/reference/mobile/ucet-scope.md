# Aktivní účet a generace relace — úplná reference

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/profil-a-mereni.md) · [Technické souvislosti](../../technika/profil-a-mereni.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. Všech 13 symbolů; 37 původních Dart kontrol v izolovaném paměťovém prostředí. Souvislosti: [místní uložení](../../technika/mereni-mistni-ulozeni.md).

## `mobile/lib/core/services/account_scope.dart` — celý modul

<a id="symbol-6064875eea134722"></a>

### `AccountScope`

Identita `SYMBOL-6064875eea134722`.

```dart
class AccountScope
```

Udržuje serverové ID pro nové místní zápisy a paměťovou generaci relace pro rozpoznání zastaralé asynchronní práce.

**Účinky, chyby a čas:** ID je cache konkrétní instance; generace je společná statická hodnota v jednom isolate. Třída sama neověřuje token, nepřihlašuje, nemaže zdravotní data a nezastavuje síť. To musí udělat volající.

**Návaznosti a ověření:** Celá původní třída prošla 37 kontrolami s výslovnou paměťovou náhradou SharedPreferences, ValueNotifier a logu. Bez skutečného účtu nebo telefonu.

<a id="symbol-3e87eef30ee942e1"></a>

### `AccountScope.new`

Identita `SYMBOL-3e87eef30ee942e1`.

```dart
AccountScope()
```

Vytvoří instanci s dosud neznámou vlastní cache ID.

**Účinky, chyby a čas:** Nenačítá SharedPreferences a nenuluje společnou generaci. Neznámá cache a číselný fallback jsou dva odlišné stavy.

**Návaznosti a ověření:** Ověřeny dvě instance se společnou generací, ale odlišnými cache.

<a id="symbol-4f3c220156ce7c4d"></a>

### `AccountScope.generation`

Identita `SYMBOL-4f3c220156ce7c4d`.

```dart
/// Aktuální generace účtu (instance getter — pro kód, který má
  /// `AccountScope` z DI). Stejná hodnota jako [currentGeneration].
  int get generation
```

Instančně vrátí aktuální hodnotu společného čítače relace.

**Účinky, chyby a čas:** Nevyvolá I/O ani změnu; čítač patří tomuto Dart isolate, není globálním zámkem všech procesů aplikace.

**Návaznosti a ověření:** Ověřena shoda hodnot mezi dvěma instancemi a statickým getterem.

<a id="symbol-77aec6ef85aa58a1"></a>

### `AccountScope.currentGeneration`

Identita `SYMBOL-77aec6ef85aa58a1`.

```dart
/// Aktuální generace účtu bez instance.
  static int get currentGeneration
```

Umožní zachytit současnou generaci bez získání instance z DI.

**Účinky, chyby a čas:** Hodnota začíná v paměti na nule a není zde perzistována. Žádný časový údaj ani identitu účtu samotnou nevyjadřuje.

**Návaznosti a ověření:** Typická návaznost: zachytit před požadavkem a po návratu prověřit isCurrent.

<a id="symbol-4b866e8ee37e122a"></a>

### `AccountScope.isCurrent`

Identita `SYMBOL-4b866e8ee37e122a`.

```dart
/// `true`, když se od zachycení [captured] účet/session NEZMĚNIL.
  static bool isCurrent(int captured)
```

Porovná dříve zachycené číslo s aktuální generací.

**Účinky, chyby a čas:** Vrací pouze bool. Změnu sám neblokuje, neruší požadavek a nekontroluje uživatelské oprávnění; volající musí při false zabránit příslušnému účinku.

**Návaznosti a ověření:** Ověřena platnost při stejném účtu a neplatnost po změně.

<a id="symbol-3bf419934062449b"></a>

### `AccountScope.isCurrentGeneration`

Identita `SYMBOL-3bf419934062449b`.

```dart
/// Instanční varianta [isCurrent] (pro kód s `AccountScope` z DI).
  bool isCurrentGeneration(int captured)
```

Instanční vstup do stejného statického porovnání generace.

**Účinky, chyby a čas:** Nevytváří vlastní čítač podle instance ani podle userId.

**Návaznosti a ověření:** Ověřeno po změně identity jiné instance.

<a id="symbol-19b563435c37d255"></a>

### `AccountScope.generationListenable`

Identita `SYMBOL-19b563435c37d255`.

```dart
/// Posluchač změny generace — např. pro zrušení běžícího požadavku
  /// (`CancelToken.cancel`) hned ve chvíli přepnutí účtu. Notifikuje
  /// synchronně uvnitř [bumpGeneration].
  static ValueListenable<int> get generationListenable
```

Vystaví ValueListenable společné generace pro připojení posluchače.

**Účinky, chyby a čas:** Umožňuje volajícímu reagovat na změnu například zrušením požadavku; třída sama žádný CancelToken nezná. Posluchače musí spravovat jejich vlastník.

**Návaznosti a ověření:** S dokumentačním synchronním notifierem ověřena notifikace i odpojení; nejde o test Flutter event loop.

<a id="symbol-b11176d0f5419d17"></a>

### `AccountScope.bumpGeneration`

Identita `SYMBOL-b11176d0f5419d17`.

```dart
/// Zvýší generaci a vrátí NOVOU hodnotu. [reason] je jen do logu
  /// (`login`, `logout`, `account_id_changed` …) — ⛔ žádná osobní data.
  static int bumpGeneration(String reason)
```

Zvýší čítač o jedna, zapíše diagnostický důvod a vrátí novou hodnotu.

**Účinky, chyby a čas:** Nemění uložené ID ani cache identity. Důvod je text pro log, nemá vliv na porovnání. Změna notifieru upozorní posluchače.

**Návaznosti a ověření:** Volají ji nadřazené změny přihlášení/session; samostatné vyvolání není logout. Ověřen návrat i zachování ID.

<a id="symbol-4e2cda5d68d5a06e"></a>

### `AccountScope.userId`

Identita `SYMBOL-4e2cda5d68d5a06e`.

```dart
/// Synchronní id aktivního účtu pro LOKÁLNÍ zápisy. Fallback [_fallbackUserId].
  int get userId
```

Vrátí ID z vlastní cache, při null vrací číselný fallback 1.

**Účinky, chyby a čas:** Fallback zachovává historický výchozí stav; není dokladem přihlášení ani oprávnění. V této třídě není kontrola routeru nebo tokenu.

**Návaznosti a ověření:** Pro rozlišení neznámého účtu používat activeAccountUserId. Kontrola ověřila rozdíl null proti 1.

<a id="symbol-e74ca652b7cd5018"></a>

### `AccountScope.activeAccountUserId`

Identita `SYMBOL-e74ca652b7cd5018`.

```dart
/// Aktuální id z cache (null = zatím neznámé). Nezaměňovat s [userId], který
  /// nikdy nevrací null.
  int? get activeAccountUserId
```

Vrátí samotnou cache ID včetně null, pokud ji tato instance dosud nezná.

**Účinky, chyby a čas:** Na rozdíl od userId nepoužívá fallback. Jiná instance může mít po změně vlastní cache stále starou hodnotu.

**Návaznosti a ověření:** Ověřeno, že společná generace automaticky neaktualizuje cache všech instancí.

<a id="symbol-5872bc11711f6a68"></a>

### `AccountScope.load`

Identita `SYMBOL-5872bc11711f6a68`.

```dart
/// Načti uložené id z perzistence do in-memory cache. Volá se jednou při
  /// startu v `configureDependencies()`, aby [userId] fungoval synchronně.
  Future<void> load()
```

Asynchronně načte active_account_user_id ze SharedPreferences do cache.

**Účinky, chyby a čas:** Při úspěchu může převzít i null. Při chybě ji zaloguje a původní cache zachová; chybu nešíří a generaci nezvýší.

**Návaznosti a ověření:** Ověřeno nové načtení staré cache i selhání čtení. Skutečné preferences úložiště nebylo použito.

<a id="symbol-03c3f599ea02f684"></a>

### `AccountScope.getStoredAccountUserId`

Identita `SYMBOL-03c3f599ea02f684`.

```dart
/// Přečti ULOŽENÉ id přímo z perzistence (ne z cache) — pro spolehlivé
  /// porovnání ve wipe-on-switch i v případě, že cache ještě nebyla načtená.
  /// Vrací null = tahle featura ještě nikdy neuložila id (první běh).
  Future<int?> getStoredAccountUserId()
```

Přečte uložené ID přímo z persistence, aby rozhodování o přepnutí nevycházelo jen z cache instance.

**Účinky, chyby a čas:** Při chybě získání nebo čtení preferences vrátí vlastní cache. Ta může po nepovedeném zápisu být novější než skutečně uložená hodnota. Cache touto metodou nemění.

**Návaznosti a ověření:** Ověřena odlišná cache/persistence a fallback při chybě.

<a id="symbol-6d4d4cb60fd954f7"></a>

### `AccountScope.setActiveAccountUserId`

Identita `SYMBOL-6d4d4cb60fd954f7`.

```dart
/// Ulož id aktivního účtu (po úspěšném loginu/auto-loginu) + aktualizuj cache.
  ///
  /// ⭐ V1-C: když se id LIŠÍ od předchozího (cache, jinak uložené), zvýší
  /// [generation] — cokoli rozběhnutého pro předchozí účet je od té chvíle
  /// „cizí". Stejné id generaci NEMĚNÍ (auto-login téhož účtu nesmí rušit
  /// jeho vlastní běžící stahování).
  Future<void> setActiveAccountUserId(int id)
```

Nejprve přepíše vlastní cache novým ID. Známé odlišné původní ID ihned zvýší generaci; při původně null cache rozhoduje také porovnání uloženého ID.

**Účinky, chyby a čas:** Pak zapíše preferences. Výjimku potlačí s logem, cache nevrátí a bool výsledek setInt nekontroluje. Pokud cache byla null a získání preferences selže ještě před porovnáním, generace se touto větví nezvýší, přesto cache už obsahuje nové ID.

**Návaznosti a ověření:** Ověřena první identita, shodná identita jiné instance, změna, neúspěšné čtení/zápis i false výsledek. Zjištění platí pro tuto metodu; skutečné login/cleanup mají vlastní další bump a ochrany.
