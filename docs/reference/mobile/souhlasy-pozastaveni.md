# Dialog a pruh pozastavených účelů

[Reference](../README.md) · [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md) · [Návod](../../uzivatel/souhlasy.md)

Úplné významové karty uvedených souborů; celá sada má 99 symbolů pěti modulů. 74 kontrol vykonalo vybrané původní řídicí metody a pomocníky s výslovnými náhradami závislostí. Vizuální stromy byly posouzeny staticky, bez Flutter renderu.

## Modul `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart`

<a id="symbol-24ac7ded75243178"></a>
### `kliceDialoguProVerzi`

**ID:** `SYMBOL-24ac7ded75243178` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:46`

```dart
String kliceDialoguProVerzi(int verze)
```

Vytvoří preferenční klíč appka_necela_dialog_v s globální verzí.

**Vstupy, výsledek, účinky a meze:** Klíč neobsahuje účet, konkrétní účel ani seznam pozastavení. Přijme i verzi 0 použitou při nedostupném katalogu; sám nic neukládá.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-944598c3c4cca9a9"></a>
### `ukazJednouDialogONecelosti`

**ID:** `SYMBOL-944598c3c4cca9a9` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:53`

```dart
Future<bool> ukazJednouDialogONecelosti({
  required BuildContext context,
  required List<ConsentStoppedPurpose> zastavene,
  required int verze,
  SharedPreferences? prefs,
})
```

Pro neprázdné pozastavení a nepoužitý místní klíč zkusí jednorázově otevřít stavový dialog.

**Vstupy, výsledek, účinky a meze:** Načte/reloaduje preference; chybu čtení interpretuje jako možnost ukázat. Značku true zapisuje před skutečným showDialog i před druhou kontrolou mounted. Selhání zobrazení propaguje a uloženou značku nevrátí; zánik kontextu po zápisu dá false se spotřebovaným klíčem. Chyba zápisu se ignoruje a může vést k opakování. Vrácené true značí dokončený dialogový Future, ne rozhodnutí o souhlasu.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="ui-c33891459e296b36"></a>
**Otevření dialogu `UI-c33891459e296b36`** (`showDialog<void>`, `appka_nebezi_cela.dart:91`, vlastník `ukazJednouDialogONecelosti`): Jednorázový dialog „Aplikace teď neběží celá“ pro danou verzi znění; značka zobrazení se zapíše ještě před otevřením. Dialog vyjmenuje pozastavené účely a zvýrazní větu, že alarmy běží dál. „Teď ne“ ho zavře, „Zobrazit souhlasy“ ho zavře a otevře `ConsentsPage`.

<a id="symbol-d4b8811616a75082"></a>
### `ukazJednouDialogONecelosti.@builder:1`

**ID:** `SYMBOL-d4b8811616a75082` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:93`

```dart
(ctx)
```

Sestaví dialog Aplikace teď neběží celá s názvy pozastavených účelů a cestou do správy.

**Vstupy, výsledek, účinky a meze:** Neukazuje důvody ani zbývající dny jednotlivých položek. Věty o zachování senzoru/alarmů popisují rozsah automatické lhůty, ne stav konkrétního připojení. Slib jednorázovosti závisí na funkčních preferencích; UI strom posouzen pouze staticky.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-a9ba44033bf4b1cb"></a>
### `ukazJednouDialogONecelosti.@builder:1.@onPressed:1`

**ID:** `SYMBOL-a9ba44033bf4b1cb` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:154`

```dart
()
```

Zavře stavový dialog akcí Teď ne.

**Vstupy, výsledek, účinky a meze:** Neudělí ani neodvolá souhlas a nevrátí již zapsanou značku zobrazení.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-604bf58d60ed9eef"></a>
### `ukazJednouDialogONecelosti.@builder:1.@onPressed:2`

**ID:** `SYMBOL-604bf58d60ed9eef` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:159`

```dart
()
```

Zavře dialog a přes původní kontext otevře stránku správy souhlasů.

**Vstupy, výsledek, účinky a meze:** Používá MaterialPageRoute a běžnou ConsentsPage, nikoli přímý grant. Nečeká na její výsledek; navigace skutečného Flutter stromu není izolovaným nosičem potvrzena.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-e4c458af3e10f35f"></a>
### `ukazJednouDialogONecelosti.@builder:1.@onPressed:2.@builder:1`

**ID:** `SYMBOL-e4c458af3e10f35f` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:162`

```dart
(_)
```

Vytvoří ConsentsPage pro tlačítko Zobrazit souhlasy.

**Vstupy, výsledek, účinky a meze:** Nová stránka si stav načte sama. Nepřenáší seznam zastavene jako autoritativní snapshot správy.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-fd320325b25c3b49"></a>
### `PasekAppkaNebeziCela`

**ID:** `SYMBOL-fd320325b25c3b49` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:174`

```dart
class PasekAppkaNebeziCela
```

Stateless karta úvodního přehledu pro oznámení pozastavených účelů.

**Vstupy, výsledek, účinky a meze:** Dostává seznam od volajícího; sama nevolá server a neuděluje souhlas. Prázdný seznam skryje pruh, ať vznikl absencí pozastavení nebo chybovým fallbackem volajícího.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-ed516a53e4c438af"></a>
### `PasekAppkaNebeziCela.new`

**ID:** `SYMBOL-ed516a53e4c438af` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:182`

```dart
const PasekAppkaNebeziCela({super.key, required this.zastavene})
```

Uchová povinný seznam pozastavených účelů a volitelný key.

**Vstupy, výsledek, účinky a meze:** Bez normalizace, kopírování či ověření čerstvosti. Stav serveru musí dodat nadřazená cesta.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-ae4106847c528f83"></a>
### `PasekAppkaNebeziCela.build`

**ID:** `SYMBOL-ae4106847c528f83` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:186`

```dart
Widget build(BuildContext context)
```

Pro prázdný seznam vrátí SizedBox.shrink, jinak oranžovou kartu Aplikace neběží celá s počtem a odkazem.

**Vstupy, výsledek, účinky a meze:** Rozlišuje větu pro jeden záznam a ostatní počty. Text o alarmech se vztahuje k automatickému pozastavení vybraných účelů. Skutečné rozložení, kontrast a čtečka obrazovky se při tvorbě dokumentace nevykonávaly.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-0d64b8eaa43766e3"></a>
### `PasekAppkaNebeziCela.build.@onTap:1`

**ID:** `SYMBOL-0d64b8eaa43766e3` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:197`

```dart
()
```

Po klepnutí otevře ConsentsPage přes Navigator.

**Vstupy, výsledek, účinky a meze:** Nevyvolává okamžité udělení nebo automatické potvrzení znění. Nová stránka provede vlastní načtení.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-bf078e2dd20aa335"></a>
### `PasekAppkaNebeziCela.build.@onTap:1.@builder:1`

**ID:** `SYMBOL-bf078e2dd20aa335` · **Umístění:** `mobile/lib/presentation/pages/consents/appka_nebezi_cela.dart:198`

```dart
(_)
```

Vytvoří stránku správy pro trasu otevřenou z pruhu.

**Vstupy, výsledek, účinky a meze:** Bez předání starého snapshotu a bez změny účtového stavu.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

