# Obrazovka priorit denních metrik: úplná reference

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/zdravi-a-zdroje.md) · [Technické souvislosti](../../technika/priority-zdroju.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. Pravidla se ověřují nad syntetickými daty. Běh používá původní metody a výslovné náhrady prostředí, nikoli produkční účet či telefon.

## `mobile/lib/presentation/widgets/data_source_priority_section.dart` — celý modul

<a id="symbol-b1aca4c2569a6314"></a>

### `dataSourcePrefKeyFor`

Identita `SYMBOL-b1aca4c2569a6314`.

```dart
String dataSourcePrefKeyFor(WearableSourceFamily family)
```

Odvodí místní klíč rodiny spojením health_data_source_ a family.prefKey.

**Účinky, chyby a čas:** Bez ověření rodiny a bez zápisu; serverový prefKey zůstává bez tohoto prefixu.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-ceddb20584bb9f52"></a>

### `choosableSourceFamilies`

Identita `SYMBOL-ceddb20584bb9f52`.

```dart
List<WearableSourceFamily> get choosableSourceFamilies
```

Vrátí rodiny s více než jedním zdrojem v pevném katalogu.

**Účinky, chyby a čas:** V současném seznamu sleep, hr, steps a spo2; nezávisí na připojených zařízeních. Hlavní build ukazuje i jednozdrojové rodiny.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-7f28b97a5a3730cd"></a>

### `choosableSourceFamilies.@where:1`

Identita `SYMBOL-7f28b97a5a3730cd`.

```dart
(f)
```

Filtruje rodinu podle getteru choosable.

**Účinky, chyby a čas:** Čistý callback při vytvoření seznamu; neprovádí kontrolu dat.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-3e9e5914f3b52cfc"></a>

### `DataSourcePrioritySection`

Identita `SYMBOL-3e9e5914f3b52cfc`.

```dart
class DataSourcePrioritySection
```

Opakovaně vložitelná stavová sekce osmi prioritních rodin.

**Účinky, chyby a čas:** Vlastní stav načítá preferences a profil; obal nemá vlastní síť ani konstrukční parametry dat.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-d246739065b76730"></a>

### `DataSourcePrioritySection.new`

Identita `SYMBOL-d246739065b76730`.

```dart
const DataSourcePrioritySection({super.key})
```

Sestaví widget se standardním nepovinným key.

**Účinky, chyby a čas:** Bez přednačítání a bez vedlejších účinků. Widget se v izolovaných testech nevykresloval.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-8f0eab639ca1fa08"></a>

### `DataSourcePrioritySection.createState`

Identita `SYMBOL-8f0eab639ca1fa08`.

```dart
@override
  State<DataSourcePrioritySection> createState()
```

Vytvoří soukromý stav pro volby a načítání sekce.

**Účinky, chyby a čas:** Životní cyklus spravuje Flutter; testování async metod využilo výslovný náhradní State.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-24104cc55a8e82fe"></a>

### `_DataSourcePrioritySectionState`

Identita `SYMBOL-24104cc55a8e82fe`.

```dart
class _DataSourcePrioritySectionState
```

Vlastní mapu prefKey → zvolená kanonická identita a příznak ready.

**Účinky, chyby a čas:** Mapa neobsahuje Automaticky (je vyjádřeno absencí klíče). Nevede příznak ukládání ani frontu callbacků; pending je ve preferences.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-0b72d2835e4b94d8"></a>

### `_DataSourcePrioritySectionState.initState`

Identita `SYMBOL-0b72d2835e4b94d8`.

```dart
@override
  void initState()
```

Po nadřazené inicializaci spustí _hydrate.

**Účinky, chyby a čas:** Na Future nečeká a nepřipojuje vlastní catch; chybu mimo vnitřní try musí řešit nadřazené prostředí. Životní cyklus nebyl vykonán ve Flutteru.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-9630bdc55324515b"></a>

### `_DataSourcePrioritySectionState._hydrate`

Identita `SYMBOL-9630bdc55324515b`.

```dart
  Future<void> _hydrate()
```

Nejprve přečte místní volby, potom odešle čekající klíče a stáhne profil pro doplnění nečekajících rodin.

**Účinky, chyby a čas:** První získání/čtení prefs je mimo try. Před serverovou smyčkou kontroluje generaci účtu a při každé rodině znovu pending; generaci mezi jednotlivými await zápisy už nekontroluje. Chyba serverové části se potlačí a ready nastaví při mounted. Poškozený vstupní local může ponechat ready=false.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-0aca401b58cd51ff"></a>

### `_DataSourcePrioritySectionState._hydrate.@setState:1`

Identita `SYMBOL-0aca401b58cd51ff`.

```dart
()
```

Po načtení místních hodnot požádá o překreslení bez další změny mapy.

**Účinky, chyby a čas:** Jen při mounted; dovoluje zobrazit místní volbu ještě před dokončením serveru.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-7c1d31feed0493fc"></a>

### `_DataSourcePrioritySectionState._hydrate.@setState:2`

Identita `SYMBOL-7c1d31feed0493fc`.

```dart
()
```

Po dokončení serverové části označí ready=true.

**Účinky, chyby a čas:** Jen při mounted. Toto není potvrzení úspěchu serveru; vykoná se i po zachycené chybě.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-83503638e8f74d92"></a>

### `_DataSourcePrioritySectionState._sourceIdFromPrefValue`

Identita `SYMBOL-83503638e8f74d92`.

```dart
  static String? _sourceIdFromPrefValue(
    String? stored,
    WearableSourceFamily family,
  )
```

Převede místní alias přes HealthDataSource na kanonické ID a ověří, že rodina zdroj nabízí.

**Účinky, chyby a čas:** Neznámé, prázdné nebo nepodporované hodnoty vrací null (Automaticky). Řetězce oura/garmin samy se neberou jako aliasy preferences.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-e9fb95220a0d0255"></a>

### `_DataSourcePrioritySectionState._apply`

Identita `SYMBOL-e9fb95220a0d0255`.

```dart
Future<void> _apply(WearableSourceFamily family, String? sourceId)
```

Okamžitě zobrazí volbu, odvodí ukládací alias/auto, označí rodinu a zrcadla jako čekající, zapíše místní hodnoty a zavolá push.

**Účinky, chyby a čas:** Volba pohybu zapisuje i calories. Chyba markeru se potlačí, chyba získání prefs či místního zápisu nikoli. Návrat push se ignoruje, není rollback/snackbar ani zámek dalšího kliknutí. Optimistická značka sama nepotvrzuje zápis.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-4d7a563ab3673436"></a>

### `_DataSourcePrioritySectionState._apply.@setState:1`

Identita `SYMBOL-4d7a563ab3673436`.

```dart
()
```

Přidá vybranou identitu do mapy, nebo při null odstraní rodinu jako automatickou.

**Účinky, chyby a čas:** Proběhne před získáním preferences a před sítí. Při pozdějším selhání místního zápisu může mapa zůstat změněná.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-f212959be61e3dbe"></a>

### `_DataSourcePrioritySectionState._putProfile`

Identita `SYMBOL-f212959be61e3dbe`.

```dart
static Future<void> _putProfile(Map<String, dynamic> body)
```

Deleguje mapu změn na registrované ProfileRepository.updateProfile a vyčká ji.

**Účinky, chyby a čas:** Bez další validace či catch; nemá vlastní ID účtu ani hlavičky. Ty dodává repository/klient.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-a45806084b1f7f9f"></a>

### `_DataSourcePrioritySectionState.build`

Identita `SYMBOL-a45806084b1f7f9f`.

```dart
@override
  Widget build(BuildContext context)
```

Ukáže malé načítání pouze při !ready a současně prázdné mapě, jinak úvod a všech osm rodinných karet.

**Účinky, chyby a čas:** Při místní volbě se dá sekce vykreslit už během serverového načítání. Vykreslení, scroll a gesta jsou zkontrolované ze zdroje, nikoli průchodem telefonu.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-51b0857300e2709f"></a>

### `_DataSourcePrioritySectionState.build.@onSelect:1`

Identita `SYMBOL-51b0857300e2709f`.

```dart
(source)
```

Předá volbu konkrétní rodiny metodě _apply.

**Účinky, chyby a čas:** Callback sám nečeká na dokončení ukládání ani neblokuje opakovaný výběr.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-7d5ef73e9a9d65e0"></a>

### `_IntroCard`

Identita `SYMBOL-7d5ef73e9a9d65e0`.

```dart
class _IntroCard
```

Vysvětluje význam preference, nezávislé denní hodnoty a oddělení od alarmů.

**Účinky, chyby a čas:** Bez vlastního stavu nebo přístupu k profilu; obsahuje lokalizované texty a tři poznámky.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-723ab61b3d49ceb6"></a>

### `_IntroCard.new`

Identita `SYMBOL-723ab61b3d49ceb6`.

```dart
const _IntroCard()
```

Vytvoří statickou úvodní kartu bez parametrů.

**Účinky, chyby a čas:** Bez účinků; pouze kontrola zdroje.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-7cd05f663058da84"></a>

### `_IntroCard.build`

Identita `SYMBOL-7cd05f663058da84`.

```dart
@override
  Widget build(BuildContext context)
```

Sestaví odstavec a tři _NoteRow s texty dataSourcePriorityIntro/NotePrefer/NotePerValue/NoteAlarms.

**Účinky, chyby a čas:** Použije AppLocalizations.of(context)! a téma. Dostupnost lokalizace předpokládá; nezjišťuje skutečný stav zařízení.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-9e5c526e4a053cd5"></a>

### `_NoteRow`

Identita `SYMBOL-9e5c526e4a053cd5`.

```dart
class _NoteRow
```

Zobrazuje dodanou vysvětlující větu s ikonou a barvou.

**Účinky, chyby a čas:** Nepřidává vlastní akci ani stav; použita úvodem i rodinnými výhradami.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-36678153a1490355"></a>

### `_NoteRow.new`

Identita `SYMBOL-36678153a1490355`.

```dart
const _NoteRow({required this.icon, required this.color, required this.text})
```

Převezme povinnou icon, color a text.

**Účinky, chyby a čas:** Typový nosič widgetu bez I/O.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-79600b1acb8bc6d5"></a>

### `_NoteRow.build`

Identita `SYMBOL-79600b1acb8bc6d5`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí ikonu a zalamovaný text v řádku.

**Účinky, chyby a čas:** Barva je prezentační vstup, nikoli výsledek zdravotního hodnocení.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-1c28b3601a218e33"></a>

### `_FamilyCard`

Identita `SYMBOL-1c28b3601a218e33`.

```dart
class _FamilyCard
```

Zobrazuje jednu rodinu s vysvětlením a buď dostupnými volbami, nebo jediným zdrojem.

**Účinky, chyby a čas:** selected je kanonické ID nebo null pro Automaticky. Událost vlastní rodič přes onSelect.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-d9e47457da46b78f"></a>

### `_FamilyCard.new`

Identita `SYMBOL-d9e47457da46b78f`.

```dart
const _FamilyCard({
    required this.family,
    required this.selected,
    required this.onSelect,
  })
```

Převezme family, selected a onSelect.

**Účinky, chyby a čas:** Nekontroluje, zda selected leží ve family.defaultOrder; rodič normalizuje při načítání.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-1254b6ae815dd88b"></a>

### `_FamilyCard.build`

Identita `SYMBOL-1254b6ae815dd88b`.

```dart
@override
  Widget build(BuildContext context)
```

Vypíše název a pokryté metriky, podle choosable volby nebo výklad a případnou caveat.

**Účinky, chyby a čas:** Title/covers/reason/caveat jsou pevné české hodnoty katalogu; obalové popisky používají lokalizaci. Žádné filtrování podle dnešních dat.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-bb21f85f044c97a2"></a>

### `_FamilyCard._singleSource`

Identita `SYMBOL-bb21f85f044c97a2`.

```dart
  Widget _singleSource(BuildContext context, AppLocalizations l10n)
```

Sestaví informační blok Pouze tento zdroj se zámkem a důvodem omezení.

**Účinky, chyby a čas:** Nenabízí neaktivní radio ani způsob odemčení. Čte defaultSource, který předpokládá neprázdné pořadí.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-9d84fc3362f89cac"></a>

### `_FamilyCard._choices`

Identita `SYMBOL-9d84fc3362f89cac`.

```dart
List<Widget> _choices(AppLocalizations l10n)
```

Připraví Automaticky s pořadím náhrad a zvlášť Přednostně pro každý zdroj.

**Účinky, chyby a čas:** Preferování prvního zdroje má vysvětlení shody s automatikou; další zdroj se přesune dopředu, ostatní zůstávají náhradní. I již vybraný řádek má onTap.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-835dc4f28c310d11"></a>

### `_FamilyCard._choices.@onTap:1`

Identita `SYMBOL-835dc4f28c310d11`.

```dart
()
```

Oznámí null pro návrat rodiny na Automaticky.

**Účinky, chyby a čas:** Předá akci rodiči; vlastní ukládání tu neprobíhá.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-d8c8c0c10cf87e62"></a>

### `_FamilyCard._choices.@onTap:2`

Identita `SYMBOL-d8c8c0c10cf87e62`.

```dart
()
```

Oznámí konkrétní ID zdroje daného řádku.

**Účinky, chyby a čas:** Uzavírá source smyčky, nikoli poslední globální zdroj; dále se vykoná _apply rodiny.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-3f70590899755a8f"></a>

### `_OptionTile`

Identita `SYMBOL-3f70590899755a8f`.

```dart
class _OptionTile
```

Jedna klikací varianta se dvěma texty a příznakem výběru.

**Účinky, chyby a čas:** Bez vlastní persistence či disable stavu; zodpovědnost za změnu nese callback.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-ff8e3f74d4dc61a4"></a>

### `_OptionTile.new`

Identita `SYMBOL-ff8e3f74d4dc61a4`.

```dart
const _OptionTile({
    required this.title,
    required this.subtitle,
    required this.selected,
    required this.onTap,
  })
```

Převezme title, subtitle, selected a onTap.

**Účinky, chyby a čas:** Neobsahuje volbu loading/error. Konstrukce nevolá onTap.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

<a id="symbol-ee84094a8a2f14d7"></a>

### `_OptionTile.build`

Identita `SYMBOL-ee84094a8a2f14d7`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí InkWell s rádiovou ikonou, zvýrazněním vybrané volby a textem.

**Účinky, chyby a čas:** Kliknutí předává přímo dodanému callbacku. Vizuální test, čtečka obrazovky a skutečný dotyk nebyly při tvorbě dokumentace zkoušeny.

**Návaznosti a ověření:** Kontext: [návod priorit](../../uzivatel/zdravi-a-zdroje.md), [průchod synchronizace](../../technika/priority-zdroju.md). Celý modul přečten; _hydrate/_apply a převody spuštěny v nosiči State/GetIt, zbývající widgety mají statický důkaz.

## `mobile/lib/presentation/pages/health/wearable_source_priority_page.dart` — celý modul

<a id="symbol-0f8db92fe303924e"></a>

### `WearableSourcePriorityPage`

Identita `SYMBOL-0f8db92fe303924e`.

```dart
class WearableSourcePriorityPage
```

Samostatná stránka zpřístupňuje sekci priorit z rozcestníku Zdraví & wearables.

**Účinky, chyby a čas:** Bez vlastního datového stavu.

**Návaznosti a ověření:** Navigace z HealthHubPage; [návod](../../uzivatel/zdravi-a-zdroje.md). Pouze zdrojová kontrola celého modulu.

<a id="symbol-29e657020e89b7eb"></a>

### `WearableSourcePriorityPage.new`

Identita `SYMBOL-29e657020e89b7eb`.

```dart
const WearableSourcePriorityPage({super.key})
```

Vytvoří obal stránky s nepovinným key.

**Účinky, chyby a čas:** Žádná síť ani načítání v konstruktoru.

**Návaznosti a ověření:** Stav a data vlastní vložená DataSourcePrioritySection; konstruktor se nevykonával ve Flutteru.

<a id="symbol-e837f7b34dc5235b"></a>

### `WearableSourcePriorityPage.build`

Identita `SYMBOL-e837f7b34dc5235b`.

```dart
@override
  Widget build(BuildContext context)
```

Vytvoří Scaffold s přeloženým titulkem a ListView obsahujícím DataSourcePrioritySection.

**Účinky, chyby a čas:** Dolní odsazení navyšuje o systémový inset. Neobsahuje vlastní tlačítko Uložit ani potvrzení.

**Návaznosti a ověření:** [Technický kontext](../../technika/priority-zdroju.md). Ověřeno čtením, bez renderu telefonu.
