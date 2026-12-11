# Diagnostická stránka: oprávnění a místní volby

Tato reference popisuje devět callbacků diagnostické stránky: tři akce pro notifikace/oprávnění a šest malých funkcí pro dva výběry typu zařízení. [Technický průchod](../../technika/debug-opravneni-a-mistni-volby.md) vysvětluje, proč viditelná hláška nebo vybraný model samy nepotvrzují funkční senzor, pero nebo alarm.

Zdroj `mobile/lib/presentation/pages/debug/debug_page.dart` byl ručně čten v omezených vlastních rozsazích 1150–1199 a 1362–1401 dne 5. listopadu 2026. Celý `build`, složený `State`, přihlášení LibreLinkUp a přijaté BLE/NFC postupy nejsou novou součástí tohoto posudku. Žádná z akcí nebyla spuštěna.

## Místní stav a převzaté souvislosti

| Pole | Typ | Počátek a dosah |
|---|---|---|
| `_selectedSensor` | `SensorType` | `SensorType.freestyleLibre2Plus`; jen paměť tohoto State. |
| `_selectedPen` | `PenType` | `PenType.novoPen6`; jen paměť tohoto State. |

Oba dropdowny čtou `initialValue` z příslušného pole. Jejich změna zde nevolá ukládání ani registr driverů. Přehled pod nimi čte popis výrobce a deklarované příznaky NFC/BLE; nejde o zjištění zařízení. Význam seznamů a popisků je už popsán v [CGM kontraktech](cgm-kontrakty-zdroje-registr.md) a [kontraktu pera](pero-kontrakt-typy-adaptery.md); jejich zdrojové otisky se shodují s přijatým stavem.

Podkladové služby mají samostatné reference [oprávnění](cgm-cache-opravneni.md) a [testovací notifikace](cgm-tep-sestaveni.md). Jejich celý soubor má proti dřívějšímu přijetí jiný otisk. Zde byly dočteny jen současné krátké deklarace a návratové vazby potřebné pro tyto tři UI callbacky. Dřívější posudek celé služby se tím neobnovuje.

<a id="symbol-96bc6928be140574"></a>

## _DebugPageState.build.@onTap:2

```dart
Future<void> Function()
```

**Typ cílového API:** `void Function() target GestureTapCallback`. Typ skutečného async těla a typ targetu se nezaměňují.

**Účel:** Volá await BackgroundCgmService.sendTestNotification, poté jen při context.mounted zobrazí pevný snackbar o odeslání.

**Vstupy a zachycený stav:** Žádné argumenty; zachycený BuildContext context ze sestavení ListTile.

**Výstup:** `Future<void>` vlastní async closure. ListTile přijímá void Function() target; nedostává vlastní bool výsledek doručení.

**Průchod:** Volá await BackgroundCgmService.sendTestNotification, poté jen při context.mounted zobrazí pevný snackbar o odeslání. Nemá catch ani vlastní busy gate; snackbar není doklad fyzického doručení nebo otestování hypo alarmu.

**Vedlejší účinky:** Deleguje odeslání testovací notifikace a po úspěšném await podmíněně vyvolá showSnackBar.

**Chyby a meze:** Nemá vlastní catch. Při výjimce await nepokračuje k úspěšnému textu; návrat helperu není doklad slyšitelného alarmu, kanálu nebo viditelného doručení.

**Čas, souběh a životnost:** context.mounted ověřuje až po await; při unmount potlačí snackbar, nevrací již vyvolaný účinek zpět. Nemá busy, timeout nebo cancellation.

**Skutečné volání:** onTap řádku Test notifikace v build. Text je zdrojový název ovladače, nikoli zde provedený test.

**Příklad DBGSEL9-01 — NOT_EXECUTED:** Při návratu helperu po odchodu ze stránky se snackbar nezobrazí; při výjimce se zde úspěšná věta neprovede.

Doslovný vlastní výřez 1150–1159:

```dart
                  onTap: () async {
                    await BackgroundCgmService.sendTestNotification();
                    if (context.mounted) {
                      ScaffoldMessenger.of(context).showSnackBar(
                        const SnackBar(
                          content: Text('Testovací notifikace odeslána'),
                        ),
                      );
                    }
                  },
```

<a id="symbol-fac17b8c22a62f01"></a>

## _DebugPageState.build.@onTap:3

```dart
Future<void> Function()
```

**Typ cílového API:** `void Function() target GestureTapCallback`. Typ skutečného async těla a typ targetu se nezaměňují.

**Účel:** Po await žádosti o battery optimization porovná bool granted; při context.mounted zobrazí jednu ze dvou větví statusu.

**Vstupy a zachycený stav:** Žádné argumenty; zachycený BuildContext a bool granted vrácený pomocníkem.

**Výstup:** `Future<void>` callbacku. Povolení se zobrazuje jako jedna ze dvou textových větví, nevrací se calleru jako bool.

**Průchod:** Po await žádosti o battery optimization porovná bool granted; při context.mounted zobrazí jednu ze dvou větví statusu. Neřeší důvody jiných PermissionStatus, nemá catch ani persistence.

**Vedlejší účinky:** Požádá o výjimku přes službu a případně vloží snackbar do ScaffoldMessenger.

**Chyby a meze:** Není zde vlastní catch ani rozlišení důvodů false. True není samo důkaz pravidelného background zpracování, dodávky dat či nastavení OS mimo tento kontrakt.

**Čas, souběh a životnost:** Po čekání kontroluje context.mounted. Opakované klepnutí nemá vlastní zámek; callback nečeká na uplynutí životnosti snackbar zprávy.

**Skutečné volání:** onTap řádku Battery optimization v build.

**Příklad DBGSEL9-02 — NOT_EXECUTED:** False se zobrazí jako zamítnutí; po unmount se text neukáže. Bool není důkaz skutečného background chodu.

Doslovný vlastní výřez 1165–1179:

```dart
                  onTap: () async {
                    final granted = await BackgroundCgmService
                        .requestBatteryOptimization();
                    if (context.mounted) {
                      ScaffoldMessenger.of(context).showSnackBar(
                        SnackBar(
                          content: Text(
                            granted
                                ? 'Výjimka povolena ✅'
                                : 'Výjimka zamítnuta ❌',
                          ),
                        ),
                      );
                    }
                  },
```

<a id="symbol-e370f1d46b6d0126"></a>

## _DebugPageState.build.@onTap:4

```dart
Future<void> Function()
```

**Typ cílového API:** `void Function() target GestureTapCallback`. Typ skutečného async těla a typ targetu se nezaměňují.

**Účel:** Po await žádosti o notifikační oprávnění použije bool granted pro snackbar; při unmount jej přeskočí.

**Vstupy a zachycený stav:** Žádné argumenty; BuildContext context a bool z requestNotificationPermission.

**Výstup:** `Future<void>` async closure, zatímco cílové UI callback API je void. True/false se pouze promítne do snackbar textu.

**Průchod:** Po await žádosti o notifikační oprávnění použije bool granted pro snackbar; při unmount jej přeskočí. Samotné tělo není omezené explicitním ifAndroid13 a nemá catch/busy guard.

**Vedlejší účinky:** Deleguje žádost o notifikační permission; nevytváří zde testovací notifikaci ani nový vlastní přihlašovací stav.

**Chyby a meze:** Bez místního catch, verzové/Android větve a bez ověření alarmového kanálu či Nerušit. Různé nedovolené stavy se v UI nerozlišují nad rámec vráceného bool.

**Čas, souběh a životnost:** Po await jen context.mounted brána pro snackbar. Neexistuje vlastní busy, timeout nebo zrušení probíhající žádosti.

**Skutečné volání:** onTap řádku Notification permission. Subtitle Android13+ je text UI; není to podmínka v těle callbacku.

**Příklad DBGSEL9-03 — NOT_EXECUTED:** True zobrazí Permission granted, ale sám neodešle zkušební notifikaci ani neověří Nerušit či kanál.

Doslovný vlastní výřez 1185–1199:

```dart
                  onTap: () async {
                    final granted = await BackgroundCgmService
                        .requestNotificationPermission();
                    if (context.mounted) {
                      ScaffoldMessenger.of(context).showSnackBar(
                        SnackBar(
                          content: Text(
                            granted
                                ? 'Permission granted ✅'
                                : 'Permission denied ❌',
                          ),
                        ),
                      );
                    }
                  },
```

<a id="symbol-629e1bbe97eca96f"></a>

## _DebugPageState.build.@map:1

```dart
DropdownMenuItem<SensorType> Function(SensorType t)
```

**Typ cílového API:** `typed map callback`. Typ vlastního těla a typ targetu se nezaměňují.

**Účel:** Z typu t vytvoří položku menu value=t a Text(t.displayName) s fontSize: 12.

**Vstupy a zachycený stav:** Parametr t typu SensorType z SensorTypeExtension.selectableTypes. Není nullable a vstupní enum hodnotu přímo vloží jako value.

**Výstup:** Nový `DropdownMenuItem<SensorType>` s Text(t.displayName) a stylem fontSize: 12.

**Průchod:** Z typu t vytvoří položku menu value=t a Text(t.displayName) s fontSize: 12. Mapuje aktuální selectableTypes; bez filtrace, síťového hledání či vzniku driveru.

**Vedlejší účinky:** Vytvoří widget položky. Neprovádí žádný hardware lookup, filtr dostupnosti nebo instanci driveru.

**Chyby a meze:** Nemá vlastní catch ani kontrolu, zda zařízení existuje; seznam a displayName jsou přijatý context extension kontrakt.

**Čas, souběh a životnost:** Synchronní map callback, spotřebovaný toList při vytváření položek. Nemá await, timer ani account generation.

**Skutečné volání:** map pro items `DropdownButtonFormField<SensorType>` v build. initialValue čte místní _selectedSensor.

**Příklad DBGSEL9-04 — NOT_EXECUTED:** Každý člen poskytnutého seznamu má položku se stejnou enum hodnotou; samotná nabídka není nalezený senzor.

Doslovný vlastní výřez 1362–1368:

```dart
                                (t) => DropdownMenuItem(
                                  value: t,
                                  child: Text(
                                    t.displayName,
                                    style: const TextStyle(fontSize: 12),
                                  ),
                                ),
```

<a id="symbol-b8586f7cd132bc6c"></a>

## _DebugPageState.build.@onChanged:1

```dart
void Function(SensorType? v)
```

**Typ cílového API:** `ValueChanged<SensorType?> target`. Typ vlastního těla a typ targetu se nezaměňují.

**Účel:** Null vstup nic nedělá.

**Vstupy a zachycený stav:** Parametr v je SensorType?, tedy typovaná hodnota změny nebo null. Žádný profil či služba se nepředává.

**Výstup:** Synchronní void. Při null okamžitě končí bez setState; při nenull naváže vnořenou closure.

**Průchod:** Null vstup nic nedělá. Nenull vstup synchronně předá setState callbacku, který mění místní _selectedSensor. Nevolá prefs, registr ani připojení.

**Vedlejší účinky:** Vyvolá State.setState pro místní _selectedSensor. Nevolá UserSettingsService, server, registr ani připojení.

**Chyby a meze:** Neověřuje členství v selectableTypes ani skutečnou podporu zařízení; typ a nabídka UI jsou oddělené od hardwarové validace. Bez vlastního catch.

**Čas, souběh a životnost:** Synchronní UI callback bez await a zvláštní mounted brány. Neposkytuje žádné odložené dokončení či persistentní potvrzení.

**Skutečné volání:** onChanged `DropdownButtonFormField<SensorType>`; jeho target je `ValueChanged<SensorType?>`.

**Příklad DBGSEL9-05 — NOT_EXECUTED:** Null zachová dosavadní výběr; nenull aktualizuje místní shrnutí, nikoli hardware nebo běžné nastavení CGM.

Doslovný vlastní výřez 1371–1373:

```dart
                          onChanged: (v) {
                            if (v != null) setState(() => _selectedSensor = v);
                          },
```

<a id="symbol-d9db927170d22fb0"></a>

## _DebugPageState.build.@onChanged:1.@setState:1

```dart
void Function()
```

**Typ cílového API:** `VoidCallback target; expression assignment value discarded`. Typ vlastního těla a typ targetu se nezaměňují.

**Účel:** Synchronně přiřadí ověřené nenull v do _selectedSensor uvnitř State.setState.

**Vstupy a zachycený stav:** Bez parametrů; zachycené v se po guardu v!=null použije jako SensorType.

**Výstup:** VoidCallback target, tedy void. Hodnota přiřazovacího výrazu se jako samostatný výsledek UI nepoužívá.

**Průchod:** Synchronně přiřadí ověřené nenull v do _selectedSensor uvnitř State.setState. Bez await, persistence a vlastního runtime ověření podpory.

**Vedlejší účinky:** Přiřadí pouze _selectedSensor. State.setState pak označí stav pro další sestavení; sám nic nepersistuje.

**Chyby a meze:** Nemá vlastní validaci, catch nebo volání oprávnění. Převzetí enum hodnoty není potvrzením schopnosti NFC/BLE.

**Čas, souběh a životnost:** Synchronní tělo; žádný Future nebo asynchronní vedlejší úkol.

**Skutečné volání:** Vnořený setState volaný onChanged:1 při nenull v.

**Příklad DBGSEL9-06 — NOT_EXECUTED:** Výběr lze změnit v paměti na jiný enum; není tím provedeno NFC/BLE ani dotaz na dostupnost.

Doslovný vlastní výřez 1372–1372:

```dart
                            if (v != null) setState(() => _selectedSensor = v);
```

<a id="symbol-1700e8bba4620ad8"></a>

## _DebugPageState.build.@map:2

```dart
DropdownMenuItem<PenType> Function(PenType t)
```

**Typ cílového API:** `typed map callback`. Typ vlastního těla a typ targetu se nezaměňují.

**Účel:** Z PenType t vytvoří položku menu value=t a Text(t.displayName) s fontSize: 12.

**Vstupy a zachycený stav:** Parametr t je PenType z PenTypeExtension.selectableTypes. Každý člen dostane hodnotu value=t.

**Výstup:** Nový `DropdownMenuItem<PenType>` s popiskem t.displayName a fontSize: 12.

**Průchod:** Z PenType t vytvoří položku menu value=t a Text(t.displayName) s fontSize: 12. Bez filtru modelu, nativního volání nebo senzoru.

**Vedlejší účinky:** Vytvoří pouze widget. Neaktivuje NFC, nečte dávku a nekontroluje přítomnost pera.

**Chyby a meze:** Žádný vlastní catch, filtrace či ověření podporovaného modelu nad rámec seznamu od extension.

**Čas, souběh a životnost:** Synchronní mapování spotřebované navazujícím toList; bez času, async nebo přihlášeného účtu.

**Skutečné volání:** map pro items `DropdownButtonFormField<PenType>` v build. initialValue čte _selectedPen.

**Příklad DBGSEL9-07 — NOT_EXECUTED:** Člen vrácený selectableTypes se zobrazí jako položka; nabídka nezjišťuje přítomnost pera.

Doslovný vlastní výřez 1390–1396:

```dart
                                (t) => DropdownMenuItem(
                                  value: t,
                                  child: Text(
                                    t.displayName,
                                    style: const TextStyle(fontSize: 12),
                                  ),
                                ),
```

<a id="symbol-d7684bd3b0003bfd"></a>

## _DebugPageState.build.@onChanged:2

```dart
void Function(PenType? v)
```

**Typ cílového API:** `ValueChanged<PenType?> target`. Typ vlastního těla a typ targetu se nezaměňují.

**Účel:** Při null nic nedělá; při nenull volá synchronní setState pro _selectedPen.

**Vstupy a zachycený stav:** Parametr v je PenType?; null je přípustný a nezpůsobí žádnou změnu.

**Výstup:** Void synchronní callback; nenull vstup vede k vnořenému setState.

**Průchod:** Při null nic nedělá; při nenull volá synchronní setState pro _selectedPen. Nepersistuje a nemění jiný účet nebo driver.

**Vedlejší účinky:** Zahájí místní změnu _selectedPen, nikoli uložení konfigurace či čtení z pera.

**Chyby a meze:** Neověřuje přítomnost, model nebo členství v nabídce. Nemá vlastní catch ani chybovou hlášku.

**Čas, souběh a životnost:** Bez await, mounted testu či account generation; nejde o persistentní volbu.

**Skutečné volání:** onChanged `DropdownButtonFormField<PenType>`; target je `ValueChanged<PenType?>`.

**Příklad DBGSEL9-08 — NOT_EXECUTED:** Null nemění pole; nenull změní místní přehled výrobce/NFC flagu, nikoli výsledek čtení pera.

Doslovný vlastní výřez 1399–1401:

```dart
                          onChanged: (v) {
                            if (v != null) setState(() => _selectedPen = v);
                          },
```

<a id="symbol-124303734608a50d"></a>

## _DebugPageState.build.@onChanged:2.@setState:1

```dart
void Function()
```

**Typ cílového API:** `VoidCallback target; expression assignment value discarded`. Typ vlastního těla a typ targetu se nezaměňují.

**Účel:** Po guardu nadřazeného callbacku přiřadí v do _selectedPen.

**Vstupy a zachycený stav:** Bez parametrů; uzavírá nenull PenType v z nadřazeného guardu.

**Výstup:** VoidCallback target. Hodnota assignment výrazu není vrácený výsledek čtení nebo uložení.

**Průchod:** Po guardu nadřazeného callbacku přiřadí v do _selectedPen. Nevrací samostatný uložený stav a nesahá do registru driverů.

**Vedlejší účinky:** Přepíše pouze _selectedPen v State a umožní změnu vysvětlujícího textu při dalším build.

**Chyby a meze:** Bez validace či změny skutečného driveru. Žádné čtení dávek, persistence nebo mazání nevzniká.

**Čas, souběh a životnost:** Synchronní bez odložené práce. Nově vytvořený State má deklarovaný default; tento callback jej neukládá mimo paměť.

**Skutečné volání:** Vnořený setState volaný onChanged:2 při nenull v.

**Příklad DBGSEL9-09 — NOT_EXECUTED:** Při následném novém vytvoření State se bez jiné obnovy použije deklarovaný default, nikoli zde uložená hodnota.

Doslovný vlastní výřez 1400–1400:

```dart
                            if (v != null) setState(() => _selectedPen = v);
```
