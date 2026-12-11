# Obrazovka priority CGM: úplná reference

[Reference](../README.md) · [Senzory – návod](../../uzivatel/senzory.md) · [Synchronizace](../../technika/priority-zdroju.md)

Celý modul má 20 karet. Třináct izolovaných kontrol původních async metod používá náhrady State/GetIt/preferences; nejde o vykreslení nebo doručení alarmu.

<a id="symbol-3bdc9b47c824faaa"></a>

### CgmSourcePrioritySection

Identita SYMBOL-3bdc9b47c824faaa.

```dart
class CgmSourcePrioritySection
```

Nabízí nastavení aktuálního CGM zdroje na stránce Senzory.

**Účinky, chyby a čas:** Stavová sekce používá celý katalog identit, ne jen právě připojené přístroje. Oproti wearable prioritám má vlastní text čekajícího odeslání.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-c712f2e6ef121869"></a>

### CgmSourcePrioritySection.new

Identita SYMBOL-c712f2e6ef121869.

```dart
const CgmSourcePrioritySection({super.key})
```

Vytvoří widget s nepovinným key.

**Účinky, chyby a čas:** Nezahajuje síť v konstruktoru. Pouze kontrola zdroje, bez Flutter vykreslení.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-288ba123d0bcbc6d"></a>

### CgmSourcePrioritySection.createState

Identita SYMBOL-288ba123d0bcbc6d.

```dart
@override
  State<CgmSourcePrioritySection> createState()
```

Vytvoří samostatný stav sekce CGM.

**Účinky, chyby a čas:** Životní cyklus řídí Flutter. Async metody se ověřovaly v explicitním náhradním State.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-bf2baeb8bad574be"></a>

### _CgmSourcePrioritySectionState

Identita SYMBOL-bf2baeb8bad574be.

```dart
class _CgmSourcePrioritySectionState
```

Vlastní zvolenou preferenci, ready a příznak čekání na server.

**Účinky, chyby a čas:** Výchozí latest, ready=false, čekání=false. Ukládací operace nejsou serializovány zámkem; další kliknutí může předběhnout odpověď.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-ffe84fe3af5bbb4a"></a>

### _CgmSourcePrioritySectionState.initState

Identita SYMBOL-ffe84fe3af5bbb4a.

```dart
@override
  void initState()
```

Po nadřazené inicializaci spustí hydrate.

**Účinky, chyby a čas:** Nevyčkává Future. Hydrate má vlastní celkový catch; samotný Flutter životní cyklus nebyl vykonán.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-830f0b383bcdc6c5"></a>

### _CgmSourcePrioritySectionState._getProfile

Identita SYMBOL-830f0b383bcdc6c5.

```dart
static Future<Map<String, dynamic>?> _getProfile()
```

Vrátí Future z ProfileRepository.getProfile získaného přes GetIt.

**Účinky, chyby a čas:** Bez vlastního catch, transformace či úložiště. Repository vlastní HTTP a identitu.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Původní metoda vykonána v explicitním nosiči.

<a id="symbol-797cb34c7b5f0f24"></a>

### _CgmSourcePrioritySectionState._putProfile

Identita SYMBOL-797cb34c7b5f0f24.

```dart
static Future<void> _putProfile(Map<String, dynamic> body)
```

Vyčká ProfileRepository.updateProfile s připravenými poli.

**Účinky, chyby a čas:** Mapu nepozmění. Chyby předává synchronizátoru/nadřazenému apply.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Původní metoda vykonána v explicitním nosiči.

<a id="symbol-9e89c9738caa7a35"></a>

### _CgmSourcePrioritySectionState._hydrate

Identita SYMBOL-9e89c9738caa7a35.

```dart
  Future<void> _hydrate()
```

Načte místní preference, spustí synchronizační hydrate, pak přebere jeho výsledek a aktuální pending marker.

**Účinky, chyby a čas:** Celý proces včetně místního úložiště chytá výjimky. Při mounted vždy nakonec nastaví ready. Místní pref se sice načte před GET, build ale do ready dál ukazuje načítání. Při unmounted může síť i uložení doběhnout, jen se nepřekreslí UI.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Původní metoda vykonána v explicitním nosiči.

<a id="symbol-f367ff33eb9c8fc7"></a>

### _CgmSourcePrioritySectionState._hydrate.@setState:1

Identita SYMBOL-f367ff33eb9c8fc7.

```dart
()
```

Uloží načtenou místní prioritu do stavu, pokud je stránka mounted.

**Účinky, chyby a čas:** Nezapíná ready; sama tato aktualizace neukončí spinner.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Původní metoda vykonána v explicitním nosiči.

<a id="symbol-74e1a0ff94aa082d"></a>

### _CgmSourcePrioritySectionState._hydrate.@setState:2

Identita SYMBOL-74e1a0ff94aa082d.

```dart
()
```

Převezme vrácenou prioritu a znovu přečte skutečný pending marker pro údaj čekání.

**Účinky, chyby a čas:** Jen při mounted. Čtení markeru může hodit a celkový hydrate to zachytí.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Původní metoda vykonána v explicitním nosiči.

<a id="symbol-53169b3cf7912c1c"></a>

### _CgmSourcePrioritySectionState._hydrate.@setState:3

Identita SYMBOL-53169b3cf7912c1c.

```dart
()
```

Po úspěchu či zachycené chybě ukončí načítání nastavením ready.

**Účinky, chyby a čas:** Jen při mounted. Nejde o potvrzení úspěšného serverového dotazu.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Původní metoda vykonána v explicitním nosiči.

<a id="symbol-5014dddcdfe9bd8f"></a>

### _CgmSourcePrioritySectionState._apply

Identita SYMBOL-5014dddcdfe9bd8f.

```dart
Future<void> _apply(CgmSourcePreference next)
```

Nejprve označí novou prioritu na obrazovce, potom zkusí uložit a odeslat přes CgmPriorityServerSync.

**Účinky, chyby a čas:** Výjimky úložiště potlačí bez rollback nebo chybové zprávy. Po dokončeném saveAndPush nastaví čekání podle negace jeho návratu, ne podle markeru. Při opožděném ACK může marker existovat, ale text čekání je skrytý.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Původní metoda vykonána v explicitním nosiči.

<a id="symbol-df3a3341d5e8e6ed"></a>

### _CgmSourcePrioritySectionState._apply.@setState:1

Identita SYMBOL-df3a3341d5e8e6ed.

```dart
()
```

Optimisticky přiřadí next jako vybranou prioritu.

**Účinky, chyby a čas:** Proběhne před úložištěm a sítí. Není důkazem skutečně uloženého stavu; při selhání se opraví až načtením.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Původní metoda vykonána v explicitním nosiči.

<a id="symbol-87db103ca435bf26"></a>

### _CgmSourcePrioritySectionState._apply.@setState:2

Identita SYMBOL-87db103ca435bf26.

```dart
()
```

Při mounted nastaví čekání na !odeslano.

**Účinky, chyby a čas:** True synchronizátoru dokládá přijatý PUT, nikoli prázdnou frontu. Kontrolovaný opačný sled odpovědí prokázal rozdíl proti markeru (FIND-D3-213).

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Původní metoda vykonána v explicitním nosiči.

<a id="symbol-7dc0920a0a034f07"></a>

### _CgmSourcePrioritySectionState.build

Identita SYMBOL-7dc0920a0a034f07.

```dart
@override
  Widget build(BuildContext context)
```

Do ready zobrazuje spinner, potom úvod, Nejaktuálnější hodnotu, volbu každé identity, případný text čekání a vysvětlení alarmové role.

**Účinky, chyby a čas:** Texty jsou lokalizované; identita a popisek senzoru z katalogu. Žádné Uložit, disable během PUT ani potvrzovací dialog. Pouze zdrojová kontrola renderu.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-1a7a4bcc3dbd5cd3"></a>

### _CgmSourcePrioritySectionState.build.@onTap:1

Identita SYMBOL-1a7a4bcc3dbd5cd3.

```dart
()
```

Předá defaults do apply po volbě Nejaktuálnější hodnota.

**Účinky, chyby a čas:** Stejná hodnota může být odeslána znovu. Nevyjadřuje zvláštní příznak již zodpovězené otázky na prioritu.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-10a08d13afceff59"></a>

### _CgmSourcePrioritySectionState.build.@onTap:2

Identita SYMBOL-10a08d13afceff59.

```dart
()
```

Sestaví prefer pro ID zvoleného katalogového senzoru a zavolá apply.

**Účinky, chyby a čas:** Zdroj nemusí být připojený. V případě chybějících dat následný selector použije své pravidlo ústupu.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-36f9867992e6d4d5"></a>

### _OptionTile

Identita SYMBOL-36f9867992e6d4d5.

```dart
class _OptionTile
```

Zobrazuje jednu variantu s titulkem, podtitulem, rádiovou značkou a callbackem.

**Účinky, chyby a čas:** Bez vlastního stavu sítě nebo hodnoty preference.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-f7cada1b1bfb0d88"></a>

### _OptionTile.new

Identita SYMBOL-f7cada1b1bfb0d88.

```dart
const _OptionTile({
    required this.title,
    required this.subtitle,
    required this.selected,
    required this.onTap,
  })
```

Převezme povinné title, subtitle, selected a onTap.

**Účinky, chyby a čas:** Konstrukce callback nevolá a vstupy nemění.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.

<a id="symbol-3a7aec837a5620fa"></a>

### _OptionTile.build

Identita SYMBOL-3a7aec837a5620fa.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí InkWell s ikonou vybráno/nevybráno a dvěma texty.

**Účinky, chyby a čas:** Vybrané má zelenou ikonu a tučnější titulek. onTap je aktivní i u již zvolené varianty; fyzické ovládání či čtečka obrazovky neověřeny.

**Návaznosti:** State → CgmPriorityServerSync → ProfileRepository/preferences. [Algoritmus výběru](../../medicina/volba-cgm.md). Statická kontrola celého zdroje; bez spuštění widgetu.
