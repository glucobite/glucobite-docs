# Žlutý pruh platnosti přihlášení: úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/platnost-prihlaseni-mobil.md) · [Návod](../../uzivatel/prihlaseni-platnost.md)

Vlastník: mobil / přihlášení. Platnost: [evidence vydání](../../zmeny/vydani.md). Přezkum 17.10.2026 zahrnuje 97 kontrol vybraných původních UI/routových metod a31 kontrol řetězce přihlášení/úklidu. Jsou to izolované RAM nosiče; build/render Flutteru, skutečné služby, navigace a úložiště nejsou tímto ověřené.

## Modul `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart`

<a id="symbol-32192682d486204a"></a>
### `VyprseniPrihlaseniPruh`

**ID:** `SYMBOL-32192682d486204a` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:12`

```dart
class VyprseniPrihlaseniPruh
```

Představuje žluté upozornění na blížící se konec obnovovací relace v CGM kartě Přehledu.

**Vstupy, výsledek, účinky a meze:** StatefulWidget s volitelným testovacím zdrojem času ted. Neznámá platnost nic nezobrazí; rozhodnutí <14 dní a počet dní deleguje PlatnostPrihlaseni. Nevlastní serverové přihlášení ani token.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-d96b03b7bc96b72c"></a>
### `VyprseniPrihlaseniPruh.new`

**ID:** `SYMBOL-d96b03b7bc96b72c` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:24`

```dart
const VyprseniPrihlaseniPruh({super.key, this.ted})
```

Vytvoří pruh se zadaným nebo výchozím časem.

**Vstupy, výsledek, účinky a meze:** Const konstruktor s key a DateTime Function()? ted. Žádné čtení prefs v konstruktoru.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-3a2375dc6a7bf25e"></a>
### `VyprseniPrihlaseniPruh.createState`

**ID:** `SYMBOL-3a2375dc6a7bf25e` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:29`

```dart
State<VyprseniPrihlaseniPruh> createState()
```

Přidělí pruhu vlastní stav s uloženým datem a listenery.

**Vstupy, výsledek, účinky a meze:** Vrátí novou _VyprseniPrihlaseniPruhState; načítání začne při initState, nikoli samotnou tvorbou stavu.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-2416a991a300c280"></a>
### `_VyprseniPrihlaseniPruhState`

**ID:** `SYMBOL-2416a991a300c280` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:33`

```dart
class _VyprseniPrihlaseniPruhState
```

Drží načtenou expiraci a reaguje na návrat aplikace i změnu místního data.

**Vstupy, výsledek, účinky a meze:** Stav _vyprsi, WidgetsBindingObserver a listener PlatnostPrihlaseni.zmena. Nemá timer ani vlastní zamčení souběžných načtení. Dispose odpojí oba odběry; práce rozběhnutého Future se nezruší, mounted chrání zápis.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-26ed97b22373df53"></a>
### `_VyprseniPrihlaseniPruhState.initState`

**ID:** `SYMBOL-26ed97b22373df53` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:37`

```dart
void initState()
```

Přihlásí oba zdroje obnovy a načte datum při vzniku.

**Vstupy, výsledek, účinky a meze:** Super, addObserver(this), zmena.addListener(_nacti), unawaited _nacti. Nepouští síť ani periodický časovač.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-70f3a385fc0667df"></a>
### `_VyprseniPrihlaseniPruhState.dispose`

**ID:** `SYMBOL-70f3a385fc0667df` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:45`

```dart
void dispose()
```

Odpojí listener a pozorování životního cyklu.

**Vstupy, výsledek, účinky a meze:** RemoveListener, removeObserver, super.dispose; rozběhnuté načítání ani navigační Future tím neruší.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-3002ba25603cd27a"></a>
### `_VyprseniPrihlaseniPruhState.didChangeAppLifecycleState`

**ID:** `SYMBOL-3002ba25603cd27a` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:52`

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

Po návratu do popředí načte i změnu provedenou jiným izolátem.

**Vstupy, výsledek, účinky a meze:** Jen AppLifecycleState.resumed vyvolá unawaited _nacti. Ostatní stavy bez účinku.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-8a17fc81755194a9"></a>
### `_VyprseniPrihlaseniPruhState._nacti`

**ID:** `SYMBOL-8a17fc81755194a9` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:58`

```dart
Future<void> _nacti()
```

Obnoví prefs a přenese čitelné datum do živého widgetu.

**Vstupy, výsledek, účinky a meze:** GetInstance, await reload, PlatnostPrihlaseni.vyprsi. Jakákoli chyba →null. Jen při mounted a odlišném výsledku setState. Není kontrola generace požadavku ani účtu; stejné datum zbytečně nepřekresluje.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-40b3081dd2749d79"></a>
### `_VyprseniPrihlaseniPruhState._nacti.@setState:1`

**ID:** `SYMBOL-40b3081dd2749d79` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:68`

```dart
()
```

Při změně uloží načtené datum nebo neznámý stav.

**Vstupy, výsledek, účinky a meze:** Přiřadí _vyprsi=vyprsi z uzávěru. Mounted a nerovnost kontroluje obal; bez dalšího I/O.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-d29755f69252f085"></a>
### `_VyprseniPrihlaseniPruhState.build`

**ID:** `SYMBOL-d29755f69252f085` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:71`

```dart
Widget build(BuildContext context)
```

Sestaví žlutý pruh a tlačítko nebo prázdný widget podle známé platnosti.

**Vstupy, výsledek, účinky a meze:** Čas z widget.ted nebo DateTime.now. UkazatVarovani false →SizedBox.shrink. Jinak počet dní<=0 používá u9LoginExpiresToday, kladný u9LoginExpiresInDays; barva `gb.warn`, ikona hodin a TextButton. Pruhu/tlačítku přidává testovací ValueKey. Datum po expiraci také projde žlutou větví; build neověřuje server. Vykreslení nebylo spuštěno.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-4bb9e8eb7a6b1e28"></a>
### `_VyprseniPrihlaseniPruhState.build.@onPressed:1`

**ID:** `SYMBOL-4bb9e8eb7a6b1e28` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:108`

```dart
()
```

Spustí otevření přihlášení bez blokování obsluhy tlačítka.

**Vstupy, výsledek, účinky a meze:** Unawaited _prihlasit(context); nový samostatný zámek opakovaných klepnutí zde není.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-fee8adba08085eea"></a>
### `_VyprseniPrihlaseniPruhState._prihlasit`

**ID:** `SYMBOL-fee8adba08085eea` · **Umístění:** `mobile/lib/presentation/pages/dashboard/vyprseni_prihlaseni_pruh.dart:117`

```dart
Future<void> _prihlasit(BuildContext context)
```

Otevře relogin a po návratu znovu načte datum.

**Vstupy, výsledek, účinky a meze:** BuildContext; await push(/relogin), potom await _nacti. Nemá vlastní catch navigace; _nacti chrání případný zaniklý stav.

**Souvislosti:** [Platnost, pruhy a přihlášení](../../technika/platnost-prihlaseni-mobil.md), [životní cyklus účtu](../../technika/prihlaseni-mobilu.md) a [formulářové stavy](../../technika/prihlaseni-a-aktualizace-ui.md).

