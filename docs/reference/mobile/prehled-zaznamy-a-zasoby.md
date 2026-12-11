# Poslední záznamy, náplně a zásoby Přehledu

[Jak číst Přehled](../../uzivatel/prehled-obnova-a-karty.md) · [Technické souvislosti](../../technika/prehled-karty-a-obnova.md) · [Úplná mapa oblasti](prehled-reference.md)

Tato stránka vysvětluje vlastní jednotky současného zdroje včetně pomocných funkcí a callbacků. Prototypy zachovávají deklarované typy; neodvozené typy anonymních parametrů se nedoplňují odhadem. Čtení zdroje a analytické příklady nejsou novým spuštěním aplikace.

## Odpovědnost modulu

Dávky, jídla a rescue používají různé aktualizační cesty. Náplň pera a zásoba skladu jsou dvě oddělené evidence.

## Jednotky

<a id="symbol-6db13045badb65b6"></a>
### `_IobHiddenWarningSlotState.naObnovuPrehledu`

**ID:** `SYMBOL-6db13045badb65b6`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3149`.

```dart
void naObnovuPrehledu()
```

**Účel:** Znovu zjistí unknown-dose varování po návratu.

**Vstupy:** Implicitní State.

**Výstup:** void; unawaited _load.

**Postup:** Deleguje loaderu lokálního úložiště.

**Účinky:** Odstartuje asynchronní čtení.

**Chyby a meze:** Nečeká na dokončení a nemění IOB výpočet.

**Volající a návaznosti:** Společný mixin hook.

**Životní cyklus a souběh:** Časovou bránu aplikuje ObnovaPrehledu před voláním.

<a id="symbol-bfc18214b2eb594c"></a>
### `_IobHiddenWarningSlotState.initState`

**ID:** `SYMBOL-bfc18214b2eb594c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3152`.

```dart
void initState()
```

**Účel:** Při vzniku skrytého slotu načte stav varování.

**Vstupy:** Vlastní _load a mixin.

**Výstup:** void.

**Postup:** Super init a unawaited _load.

**Účinky:** Přihlášení obnovy a čtení úložiště.

**Chyby a meze:** Počáteční skrytí není důkaz nepřítomnosti všech unknown dávek.

**Volající a návaznosti:** Framework initState.

**Životní cyklus a souběh:** Loader později hlídá mounted.

<a id="symbol-a5b5fea6c0f872f6"></a>
### `_IobHiddenWarningSlotState._load`

**ID:** `SYMBOL-a5b5fea6c0f872f6`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3157`.

```dart
Future<void> _load()
```

**Účel:** Vyhledá nevyřešené dávky bez velikosti v IOB okně.

**Vstupy:** PenUnknownDoseStore.openWithin(kIobWarningWindow).

**Výstup:** Future\<void>; _warn odpovídá open.isNotEmpty.

**Postup:** Await úložiště a při mounted setState.

**Účinky:** Lokální čtení a cache flagu.

**Chyby a meze:** Catch zachová flag při propagované výjimce. Výchozí store však chybu čtení/JSON převádí na [], takže úspěšně vrácené openWithin prázdno staré true vynuluje; absence varování proto není potvrzení vyřešené dávky.

**Volající a návaznosti:** Init a návratový hook hidden IOB slotu.

**Životní cyklus a souběh:** Žádná kontrola pořadí souběžných odpovědí.

<a id="symbol-a19534c3d56f7dbb"></a>
### `_IobHiddenWarningSlotState._load.@setState:1`

**ID:** `SYMBOL-a19534c3d56f7dbb`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3160`.

```dart
()
```

**Účel:** Uloží výsledek přítomnosti unknown dávky.

**Vstupy:** Seznam open z dokončeného čtení.

**Výstup:** void; _warn=open.isNotEmpty.

**Postup:** Jedno booleovské přiřazení v setState.

**Účinky:** Přestavba slotu.

**Chyby a meze:** Neuchovává ani neopravuje samotné unknown záznamy.

**Volající a návaznosti:** _load po mounted guardu.

**Životní cyklus a souběh:** Flag je snapshot posledního úspěšného čtení.

<a id="symbol-d4a23356fd71f8e9"></a>
### `_IobHiddenWarningSlotState.build`

**ID:** `SYMBOL-d4a23356fd71f8e9`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3167`.

```dart
Widget build(BuildContext context)
```

**Účel:** Podmíněně vrátí skrytou IOB kartu s varováním.

**Vstupy:** _warn a widget.iob.

**Výstup:** Shrink při false, jinak Column s note, IOB, PenUnknownIobWarning a mezerou.

**Postup:** Jediná visibility podmínka a složení čtyř widgetů.

**Účinky:** Jen zobrazení.

**Chyby a meze:** IOB dostává default parametryNenactene=false, ne celý DashboardState.

**Volající a návaznosti:** Flutter build hidden IOB slotu.

**Životní cyklus a souběh:** PenUnknownIobWarning má vlastní načítání a není tou samou cache jako _warn.

<a id="symbol-10a622a4a7ade8fc"></a>
### `_CombinedRecentFeed`

**ID:** `SYMBOL-10a622a4a7ade8fc`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3192`.

```dart
class _CombinedRecentFeed extends StatefulWidget
```

**Účel:** Spojuje nedávné dávky, jídla a léčbu hypo do jedné časové řady.

**Vstupy:** List\<MealEventEntity> recentMeals.

**Výstup:** StatefulWidget seznamu.

**Postup:** State sleduje dávky z DAO a samostatně načítá rescue.

**Účinky:** Deklarace sama neprovádí I/O.

**Chyby a meze:** Jde o výřez sedmi samostatných záznamů, ne úplný deník.

**Volající a návaznosti:** Recent větev movableCard.

**Životní cyklus a souběh:** Jídla aktualizuje parent, dávky stream a rescue loader.

<a id="symbol-e53e8d0b19a3a8af"></a>
### `_CombinedRecentFeed.new`

**ID:** `SYMBOL-e53e8d0b19a3a8af`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3194`.

```dart
const _CombinedRecentFeed({required this.recentMeals})
```

**Účel:** Přijme aktuální jídla do recent feedu.

**Vstupy:** Povinný recentMeals seznam.

**Výstup:** Konstantní _CombinedRecentFeed.

**Postup:** Uloží final pole.

**Účinky:** Bez I/O.

**Chyby a meze:** Nekopíruje ani nevaliduje obsah jídel.

**Volající a návaznosti:** _movableCard recent větev.

**Životní cyklus a souběh:** Parent předává novou konfiguraci při aktualizaci bloc.

<a id="symbol-e420bb9107e07435"></a>
### `_CombinedRecentFeed.createState`

**ID:** `SYMBOL-e420bb9107e07435`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3197`.

```dart
State<_CombinedRecentFeed> createState()
```

**Účel:** Vytvoří stav a streamové cache recent feedu.

**Vstupy:** Implicitní widget.

**Výstup:** _CombinedRecentFeedState.

**Postup:** Nová instance State.

**Účinky:** Konstrukce prezentačních cache a notifier reference.

**Chyby a meze:** Nevytváří synchronně kompletní seznam dat.

**Volající a návaznosti:** Flutter createState.

**Životní cyklus a souběh:** Dávkový stream je late final a vzniká až při prvním přístupu.

<a id="symbol-a6e5fe12d0a5e1e8"></a>
### `_CombinedRecentFeedState`

**ID:** `SYMBOL-a6e5fe12d0a5e1e8`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3200`.

```dart
class _CombinedRecentFeedState extends State<_CombinedRecentFeed>
    with ObnovaPrehleduMixin<_CombinedRecentFeed>
```

**Účel:** Vlastní stream dávek, rescue cache a dočasné zobrazení prostřiků.

**Vstupy:** InsulinDoseDao, recentMeals, rescue API a volba prime.

**Výstup:** State recent feedu.

**Postup:** Kombinuje tři zdroje, řadí a deleguje výřez/meal součty; tab signál ruší dočasnou volbu.

**Účinky:** Síť rescue a lokální streamy; UI cache.

**Chyby a meze:** Stream30dávek není úplná historie; rescue je jen 3dny a chyby drží stará data.

**Volající a návaznosti:** _CombinedRecentFeed.createState.

**Životní cyklus a souběh:** Cache vázaného streamu má klíč ze seznamu meal serverID.

<a id="symbol-3fe1bad4bf1d4f8d"></a>
### `_CombinedRecentFeedState.naObnovuPrehledu`

**ID:** `SYMBOL-3fe1bad4bf1d4f8d`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3205`.

```dart
void naObnovuPrehledu()
```

**Účel:** Při návratu obnoví pouze serverovou rescue část feedu.

**Vstupy:** Vlastní _loadRescueEvents.

**Výstup:** void; unawaited Future.

**Postup:** Deleguje rescue loaderu.

**Účinky:** Serverový dotaz.

**Chyby a meze:** Dávky/jídla zde znovu nestahuje; ty mají jiné aktualizační cesty.

**Volající a návaznosti:** ObnovaPrehleduMixin hook.

**Životní cyklus a souběh:** Společný signál nečeká na dokončení rescue fetch.

<a id="symbol-0638803081d33dd4"></a>
### `_CombinedRecentFeedState.initState`

**ID:** `SYMBOL-0638803081d33dd4`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3235`.

```dart
void initState()
```

**Účel:** Připraví rescue cache a listener odchodu ze záložky.

**Vstupy:** _loadRescueEvents a TabNavigace.zmenaZalozky.

**Výstup:** void.

**Postup:** Super init, počáteční rescue fetch a addListener(_poOdchodu).

**Účinky:** Síť a listener.

**Chyby a meze:** Dávkový stream není ručně přihlašovaný zde, používá jej StreamBuilder.

**Volající a návaznosti:** Framework initState feedu.

**Životní cyklus a souběh:** Super zároveň připojí návratový mixin.

<a id="symbol-a7bfda539e01c222"></a>
### `_CombinedRecentFeedState.dispose`

**ID:** `SYMBOL-a7bfda539e01c222`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3242`.

```dart
void dispose()
```

**Účel:** Odebere tab listener recent feedu.

**Vstupy:** TabNavigace notifier a _poOdchodu.

**Výstup:** void.

**Postup:** removeListener a super.dispose.

**Účinky:** Úklid tab a mixin odběru.

**Chyby a meze:** Sdílený _zobrazitProstrik notifier není vlastnictvím tohoto stavu a nedisponuje se zde.

**Volající a návaznosti:** Framework dispose feedu.

**Životní cyklus a souběh:** StreamBuilder spravuje své stream odběry sám.

<a id="symbol-50f027e762833069"></a>
### `_CombinedRecentFeedState._poOdchodu`

**ID:** `SYMBOL-50f027e762833069`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3247`.

```dart
void _poOdchodu()
```

**Účel:** Zruší dočasné odkrytí prostřiků při změně záložky.

**Vstupy:** _prostrikyDocasne a mounted.

**Výstup:** void; při true+mounted přepne na false.

**Postup:** Dvojitý guard a setState.

**Účinky:** Změna pouze dočasného zobrazení.

**Chyby a meze:** Nekontroluje cílovou záložku, reaguje na libovolný signál zmenaZalozky.

**Volající a návaznosti:** TabNavigace listener.

**Životní cyklus a souběh:** Globální trvalé nastavení prostřiků zůstává stejné.

<a id="symbol-e6312ed4ad0236b9"></a>
### `_CombinedRecentFeedState._poOdchodu.@setState:1`

**ID:** `SYMBOL-e6312ed4ad0236b9`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3249`.

```dart
()
```

**Účel:** Uloží ukončení dočasné prime výjimky.

**Vstupy:** Stávající _prostrikyDocasne=true.

**Výstup:** void; false.

**Postup:** Přiřadí false v setState.

**Účinky:** Přestavba výřezu seznamu.

**Chyby a meze:** Nemaže prime záznamy z DB.

**Volající a návaznosti:** _poOdchodu po guardu.

**Životní cyklus a souběh:** Trvalá nastavená viditelnost může prostřiky stále ukazovat.

<a id="symbol-300071adefa64f73"></a>
### `_CombinedRecentFeedState._vazaneDavky`

**ID:** `SYMBOL-300071adefa64f73`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3253`.

```dart
Stream<List<InsulinDoseRow>> _vazaneDavky(List<int> serverIdJidel)
```

**Účel:** Zachová stejný stream přiřazených dávek pro stejnou sadu jídel.

**Vstupy:** List\<int> serverIdJidel v dodaném pořadí.

**Výstup:** Stream<List\<InsulinDoseRow>> z cache nebo DAO.

**Postup:** join(',') vytvoří klíč; shoda s existujícím streamem jej vrátí, jinak uloží nový watchByMealEventIds.

**Účinky:** Vytvoření streamu a lokální cache reference.

**Chyby a meze:** Nesortuje ani nededuplikuje ID; prázdný seznam také předá DAO.

**Volající a návaznosti:** Vnitřní StreamBuilder recent feedu.

**Životní cyklus a souběh:** Cache žije do změny klíče nebo zániku State.

<a id="symbol-aaa7c37b30b3320b"></a>
### `_CombinedRecentFeedState._loadRescueEvents`

**ID:** `SYMBOL-aaa7c37b30b3320b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3263`.

```dart
Future<void> _loadRescueEvents()
```

**Účel:** Načte léčbu hypo za poslední tři dny do feedu.

**Vstupy:** RescueService s Dio z ApiClient a DateTime.now.

**Výstup:** Future\<void>; úspěšně přepíše _rescueEvents při mounted.

**Postup:** Await listRescue(startDate=now-3 d, endDate=now), pak setState.

**Účinky:** Serverový dotaz a cache.

**Chyby a meze:** Chybu zaloguje a ponechá staré události; žádný generation guard.

**Volající a návaznosti:** Init a resume hook recent feedu.

**Životní cyklus a souběh:** Třídenní interval je klouzavý od času requestu, ne tři kalendářní dny.

<a id="symbol-5fab850a7f222a50"></a>
### `_CombinedRecentFeedState._loadRescueEvents.@setState:1`

**ID:** `SYMBOL-5fab850a7f222a50`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3271`.

```dart
()
```

**Účel:** Uloží získané rescue události.

**Vstupy:** List\<RescueResponse> events.

**Výstup:** void; _rescueEvents=events.

**Postup:** Jedno přiřazení v setState.

**Účinky:** Přestavba smíšeného feedu.

**Chyby a meze:** Neparsuje timestamp ani neřadí; to dělá build.

**Volající a návaznosti:** _loadRescueEvents po mounted.

**Životní cyklus a souběh:** Předchozí cache se nahradí i prázdným úspěšným seznamem.

<a id="symbol-0f3d453d041dc5ab"></a>
### `_CombinedRecentFeedState._relativeTime`

**ID:** `SYMBOL-0f3d453d041dc5ab`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3279`.

```dart
static String _relativeTime(DateTime timestamp)
```

**Účel:** Formátuje relativní čas záznamu česky.

**Vstupy:** DateTime timestamp a aktuální čas.

**Výstup:** Text právě teď/před/min/h/d nebo den.měsíc.

**Postup:** UTC převede local; budoucnost právě teď;<1 min před<1 min;<60 min min;<24 h h;<7 d d;jinak datum.

**Účinky:** Čisté formátování.

**Chyby a meze:** Není lokalizováno přes l10n; datum nemá rok a čas nemá vlastní timer.

**Volající a návaznosti:** Dávky, jídla a rescue řádky feedu.

**Životní cyklus a souběh:** Celé duration jednotky jsou truncované, ne kalendářní rozdíl dnů.

<a id="symbol-4912bd9b78af57c3"></a>
### `_CombinedRecentFeedState._timeStr`

**ID:** `SYMBOL-4912bd9b78af57c3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3291`.

```dart
static String _timeStr(DateTime t)
```

**Účel:** Formátuje čas záznamu do lokálních hodin a minut.

**Vstupy:** DateTime t.

**Výstup:** HH:MM String.

**Postup:** Pokud UTC, toLocal; hour/minute padLeft2.

**Účinky:** Bez zápisu.

**Chyby a meze:** Výsledkem není informace o datu či časovém pásmu.

**Volající a návaznosti:** Insulin a rescue řádky feedu.

**Životní cyklus a souběh:** Použije lokální pásmo prostředí při formátování.

<a id="symbol-ee033b615772306c"></a>
### `_CombinedRecentFeedState.build`

**ID:** `SYMBOL-ee033b615772306c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3297`.

```dart
Widget build(BuildContext context)
```

**Účel:** Propojí stream dávek s výstavbou recent feedu.

**Vstupy:** _davkyStream, recentMeals, _rescueEvents, l10n a theme.

**Výstup:** Vnější StreamBuilder<List\<InsulinDoseRow>>.

**Postup:** Předá stream a vlastní builder smíšeného seznamu.

**Účinky:** Vytvoří streamový odběr spravovaný Flutterem.

**Chyby a meze:** Chyby snapshotu zde nemají samostatný chybový panel.

**Volající a návaznosti:** Flutter build feedu.

**Životní cyklus a souběh:** Další nested listenable/stream reagují na prime volbu a meal dávky.

<a id="symbol-1be6ab9b5de0199b"></a>
### `_CombinedRecentFeedState.build.@builder:1`

**ID:** `SYMBOL-1be6ab9b5de0199b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3303`.

```dart
(context, snapshot)
```

**Účel:** Sestaví časově seřazené kandidáty posledních záznamů.

**Vstupy:** snapshot dávek, widget.recentMeals a rescue cache.

**Výstup:** ValueListenableBuilder volby prostřiků.

**Postup:** Přidá dávky, jídla a rescue s parsovatelným timestamp; sort sestupně; předá další filtrování.

**Účinky:** Lokální seznam _FeedItem.

**Chyby a meze:** Neparsovatelná rescue data vynechá; snapshot.data=null znamená prázdné dávky.

**Volající a návaznosti:** Vnější StreamBuilder feedu.

**Životní cyklus a souběh:** Všechny seznamy se skládají při aktuální streamové přestavbě.

<a id="symbol-6cd270ef5d76d075"></a>
### `_CombinedRecentFeedState.build.@builder:1.@sort:1`

**ID:** `SYMBOL-6cd270ef5d76d075`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3342`.

```dart
(a, b)
```

**Účel:** Seřadí smíšené události od nejnovější.

**Vstupy:** _FeedItem a, b.

**Výstup:** b.timestamp.compareTo(a.timestamp).

**Postup:** Obrácené porovnání timestampů.

**Účinky:** Mutuje pouze lokální items přes sort.

**Chyby a meze:** Neřeší stabilní pořadí pro shodné časy ani dedupe.

**Volající a návaznosti:** items.sort v builder:1 feedu.

**Životní cyklus a souběh:** Následný výřez dostane tuto posloupnost.

<a id="symbol-32267beb3394df27"></a>
### `_CombinedRecentFeedState.build.@builder:1.@builder:1`

**ID:** `SYMBOL-32267beb3394df27`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3349`.

```dart
(context, zobrazitProstrik, _)
```

**Účel:** Použije trvalou nebo dočasnou viditelnost prostřiků.

**Vstupy:** zobrazitProstrik bool, _prostrikyDocasne a seřazené items.

**Výstup:** Vnitřní StreamBuilder přiřazených dávek.

**Postup:** OR obou voleb, _vyrez s limitem 7, z viditelných jídel vezme serverID a získá cache stream.

**Účinky:** Výběr prezentačního výřezu a streamu.

**Chyby a meze:** Součet u jídel není ze stejného omezeného 30dávkového streamu.

**Volající a návaznosti:** ValueListenableBuilder prime volby.

**Životní cyklus a souběh:** Dočasná výjimka nemění trvalou preferenci.

<a id="symbol-4786e9f30114e588"></a>
### `_CombinedRecentFeedState.build.@builder:1.@builder:1.@builder:1`

**ID:** `SYMBOL-4786e9f30114e588`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3362`.

```dart
(context, vazaneSnap)
```

**Účel:** Přidá do řádků jídla součty právě přiřazených dávek.

**Vstupy:** vazaneSnap a zachycený výřez.

**Výstup:** Widget _karta.

**Postup:** Chybějící snapshot data nahradí prázdným seznamem a předá display/vazane/skrytychProstriku.

**Účinky:** Jen sestavení karty.

**Chyby a meze:** Nepřítomný známý součet se později zobrazuje jako neznámo, ne0 U.

**Volající a návaznosti:** StreamBuilder výstupu _vazaneDavky.

**Životní cyklus a souběh:** Reaguje na změny přiřazení v DAO bez nutnosti nového rescue fetch.

<a id="symbol-9ede992429606c4b"></a>
### `_CombinedRecentFeedState._vyrezPoslednichZaznamu`

**ID:** `SYMBOL-9ede992429606c4b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3385`.

```dart
static VyrezVypisu<_FeedItem> _vyrezPoslednichZaznamu(
    List<_FeedItem> items, {
    required bool zobrazitProstriky,
    required int limit,
  })
```

**Účel:** Přizpůsobí smíšené feed položky společnému pravidlu výřezu.

**Vstupy:** items, zobrazitProstriky a limit.

**Výstup:** VyrezVypisu<_FeedItem>.

**Postup:** Zavolá vyrezVypisu s dose/meal adaptéry a vazanyProstrikPodJidlem=false.

**Účinky:** Čistá delegace výřezu.

**Chyby a meze:** Pravidlo seskupení/limitu vlastní sdílená funkce, nevytvářet druhý CALC.

**Volající a návaznosti:** Prime builder recent feedu.

**Životní cyklus a souběh:** Přiřazený prostřik není schován do součtu skutečných dávek u jídla.

<a id="symbol-536b6eeecb65f4ca"></a>
### `_CombinedRecentFeedState._vyrezPoslednichZaznamu.@davka:1`

**ID:** `SYMBOL-536b6eeecb65f4ca`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3392`.

```dart
(it)
```

**Účel:** Vydá dávku z inzulinové feed položky.

**Vstupy:** _FeedItem it.

**Výstup:** InsulinDoseRow? jen při isInsulin, jinak null.

**Postup:** Podmíněný přístup insulinDose.

**Účinky:** Bez zápisu.

**Chyby a meze:** Nevaliduje, že při isInsulin dávka skutečně není null.

**Volající a návaznosti:** vyrezVypisu.davka adaptér.

**Životní cyklus a souběh:** Výřez pracuje s konvencí _FeedItem, nikoli runtime tagged union.

<a id="symbol-ed9546ec36186e0c"></a>
### `_CombinedRecentFeedState._vyrezPoslednichZaznamu.@serverIdJidla:1`

**ID:** `SYMBOL-ed9546ec36186e0c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3393`.

```dart
(it)
```

**Účel:** Vydá meal serverID jen ze skutečně jídelní položky.

**Vstupy:** _FeedItem it.

**Výstup:** int? mealEvent.serverId nebo null.

**Postup:** Vyloučí inzulin i rescue, potom nullable mealEvent.

**Účinky:** Bez vedlejšího účinku.

**Chyby a meze:** Lokální jídlo bez serverID nemá tímto adaptérem vazbu pro seskupení.

**Volající a návaznosti:** vyrezVypisu.serverIdJidla adaptér.

**Životní cyklus a souběh:** Neplete rescue sacharidy s jídelní událostí.

<a id="symbol-ce37e1c226d9b25e"></a>
### `_CombinedRecentFeedState._karta`

**ID:** `SYMBOL-ce37e1c226d9b25e`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3402`.

```dart
Widget _karta({
    required AppLocalizations l10n,
    required ThemeData theme,
    required List<_FeedItem> display,
    required List<InsulinDoseRow> vazane,
    required int skrytychProstriku,
  })
```

**Účel:** Vykreslí sedm samostatných položek a informaci o skrytých prostřicích.

**Vstupy:** l10n, theme, display, vazane a skrytychProstriku.

**Výstup:** AppCard se správnými typy řádků nebo noHistory.

**Postup:** Při prázdném display a0hidden ukáže noHistory; jinak rescue/insulin/meal větve s oddělovači; případně SkryteProstrikyRadek.

**Účinky:** Vytvoří možnost dočasně odkryt prime.

**Chyby a meze:** Nekonzistentní _FeedItem může bez odpovídajících nullable dat nevytvořit řádek.

**Volající a návaznosti:** Vnitřní stream builder recent feedu.

**Životní cyklus a souběh:** Vázané dávky se u jídla agregují externím soucetDavekJidla.

<a id="symbol-e940c4e78abbb867"></a>
### `_CombinedRecentFeedState._karta.@onZobrazit:1`

**ID:** `SYMBOL-e940c4e78abbb867`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3447`.

```dart
()
```

**Účel:** Dočasně odkryje prostřiky v aktuálním feedu.

**Vstupy:** Aktuální State.

**Výstup:** void po setState.

**Postup:** Nastaví _prostrikyDocasne=true.

**Účinky:** Přestaví výřez.

**Chyby a meze:** Nemění trvalou volbu Nastavení.

**Volající a návaznosti:** SkryteProstrikyRadek.onZobrazit.

**Životní cyklus a souběh:** Výjimku zruší tab signál nebo zánik State.

<a id="symbol-0312a2c5db031378"></a>
### `_CombinedRecentFeedState._karta.@onZobrazit:1.@setState:1`

**ID:** `SYMBOL-0312a2c5db031378`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3447`.

```dart
()
```

**Účel:** Uloží lokální výjimku pro zobrazení prime.

**Vstupy:** _prostrikyDocasne.

**Výstup:** void; true.

**Postup:** Jediné přiřazení v setState.

**Účinky:** UI cache.

**Chyby a meze:** Nezapisuje dávku ani nepřepočítává IOB.

**Volající a návaznosti:** Vnořené tělo onZobrazit.

**Životní cyklus a souběh:** Při příštím buildu se OR spojí s trvalým nastavením.

<a id="symbol-82d9b88b38f229f6"></a>
### `_CombinedRecentFeedState._buildInsulinRow`

**ID:** `SYMBOL-82d9b88b38f229f6`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3458`.

```dart
Widget _buildInsulinRow(ThemeData theme, InsulinDoseRow dose)
```

**Účel:** Připraví dávkový řádek s oběma časovými údaji.

**Vstupy:** ThemeData zde nevyužitý a InsulinDoseRow dose.

**Výstup:** DashboardInsulinDoseRow.

**Postup:** Předá dose, _timeStr(timestamp) a _relativeTime(timestamp).

**Účinky:** Jen sestavení widgetu.

**Chyby a meze:** Typ/prime vzhled deleguje samostatné veřejné komponentě.

**Volající a návaznosti:** _karta inzulinová větev.

**Životní cyklus a souběh:** Oba časové texty vzniknou v okamžiku buildu.

<a id="symbol-dd41b184608d2a02"></a>
### `_CombinedRecentFeedState._buildRescueRow`

**ID:** `SYMBOL-dd41b184608d2a02`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3467`.

```dart
Widget _buildRescueRow(
    ThemeData theme,
    RescueResponse rescue,
    DateTime ts,
  )
```

**Účel:** Vykreslí záznam léčby hypa v posledních záznamech.

**Vstupy:** ThemeData zde nevyužitý, RescueResponse a parsovaný ts.

**Výstup:** DsListRow s healing ikonou, množstvím/poznámkou a časem.

**Postup:** Kostky→kostky cukru, lzicky→lžičky medu, jiný typ prázdná jednotka; nullable amount 1 desetina přes `mmolUi` (čárka mimo jazyk `en`); prázdná note se vynechá.

**Účinky:** Jen zobrazení záznamu.

**Chyby a meze:** Neprovádí převod na g sacharidů ani nedoporučuje další příjem.

**Volající a návaznosti:** _karta rescue větev.

**Životní cyklus a souběh:** Timestamp byl úspěšně parsován už při skládání items.

<a id="symbol-82617512a42f1ae4"></a>
### `_CombinedRecentFeedState._buildMealRow`

**ID:** `SYMBOL-82617512a42f1ae4`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3496`.

```dart
Widget _buildMealRow(
    ThemeData theme,
    MealEventEntity event,
    double? soucetDavekU,
  )
```

**Účel:** Vykreslí jídlo a známý součet jeho dávek.

**Vstupy:** ThemeData zde nevyužitý, MealEventEntity a nullable součet U.

**Výstup:** DsListRow s názvem snapshotu, meta a relativním časem.

**Postup:** Použije dashboardMealRowMeta a _relativeTime. V současném kódu repozitáře předá jazyk z `Localizations.maybeLocaleOf(context)?.languageCode`, bez lokalizace `en`.

**Účinky:** Jen zobrazení.

**Chyby a meze:** Název je uložený snapshot, ne nové načtení katalogu.

**Volající a návaznosti:** _karta meal větev.

**Životní cyklus a souběh:** Součet null zachová pouze porci a neukáže 0 U.

<a id="symbol-19e545924b570aff"></a>
### `_FeedItem`

**ID:** `SYMBOL-19e545924b570aff`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3515`.

```dart
class _FeedItem
```

**Účel:** Nese jednu smíšenou položku feedu a její druh.

**Vstupy:** timestamp, isInsulin, isRescue a nullable dose/meal/rescue objekty.

**Výstup:** Datový obal _FeedItem.

**Postup:** Final pole rozlišují větve podle konvence volajících.

**Účinky:** Samotná třída nemá I/O.

**Chyby a meze:** Nekonzistentní kombinace příznaků a nullable objektů není konstrukcí zakázaná.

**Volající a návaznosti:** Skládání items a _karta.

**Životní cyklus a souběh:** Krátkodobý prezentační objekt, ne persistovaná tabulka.

<a id="symbol-5b99bb3ca71bc2e3"></a>
### `_FeedItem.new`

**ID:** `SYMBOL-5b99bb3ca71bc2e3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3523`.

```dart
const _FeedItem({
    required this.timestamp,
    required this.isInsulin,
    this.isRescue = false,
    this.insulinDose,
    this.mealEvent,
    this.rescueEvent,
  })
```

**Účel:** Sestaví jednu položku feedu.

**Vstupy:** Povinné timestamp/isInsulin, default isRescue=false a nullable payloady.

**Výstup:** Konstantní _FeedItem.

**Postup:** Uloží final parametry beze změny.

**Účinky:** Bez zápisu do úložiště.

**Chyby a meze:** Nevaliduje exkluzivitu payloadů ani časové pásmo.

**Volající a návaznosti:** Sestavení dávek, jídel a rescue ve feed builderu.

**Životní cyklus a souběh:** Přežije jen lokální práci daného sestavení seznamu.

<a id="symbol-eac2969ba679733c"></a>
### `_RescueButton`

**ID:** `SYMBOL-eac2969ba679733c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3561`.

```dart
class _RescueButton extends StatelessWidget
```

**Účel:** Nabízí otevření záznamu léčby hypoglykémie.

**Vstupy:** Nullable cgmValue mmol/L.

**Výstup:** StatelessWidget tlačítkové karty.

**Postup:** build podle hodnoty zvýrazní text a otevře RescueDialog.

**Účinky:** Síť či záznam až v delegovaném dialogu.

**Chyby a meze:** Dashboard ji vkládá jen při currentGlucose<4.0, přes obecný historický komentář.

**Volající a návaznosti:** Pevný blok _DashboardContent.

**Životní cyklus a souběh:** Stejné záznamové možnosti mohou být dostupné také přes hlavní +.

<a id="symbol-14a28dee0c8e05b8"></a>
### `_RescueButton.new`

**ID:** `SYMBOL-14a28dee0c8e05b8`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3563`.

```dart
const _RescueButton({this.cgmValue})
```

**Účel:** Přijme bezpečně zobrazitelnou nebo chybějící glykémii.

**Vstupy:** double? cgmValue, výchozí null.

**Výstup:** Konstantní _RescueButton.

**Postup:** Uloží parametr.

**Účinky:** Bez I/O.

**Chyby a meze:** Sama nekontroluje timestamp; parent předává null při příliš starých datech.

**Volající a návaznosti:** _DashboardContent.build.

**Životní cyklus a souběh:** Null je neznámá/nepředaná hodnota, nikoli normální glykémie.

<a id="symbol-6e5efd897aa4b62d"></a>
### `_RescueButton._isActiveHypo`

**ID:** `SYMBOL-6e5efd897aa4b62d`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3565`.

```dart
bool get _isActiveHypo
```

**Účel:** Rozliší zvýrazněnou nízkou hodnotu uvnitř rescue karty.

**Vstupy:** cgmValue mmol/L.

**Výstup:** bool cgmValue!=null&&value<3.9.

**Postup:** Nullable guard a ostré porovnání.

**Účinky:** Bez zápisu.

**Chyby a meze:** Toto není shodný práh jako parent<4.0; interval 3.9..4.0 má obecný text.

**Volající a návaznosti:** _RescueButton.build.

**Životní cyklus a souběh:** Jen vizuální rozhodnutí; žádný léčebný vzorec.

<a id="symbol-c345c59e075d2d2a"></a>
### `_RescueButton.build`

**ID:** `SYMBOL-c345c59e075d2d2a`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3568`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí vstup do dialogu léčby hypa.

**Vstupy:** cgmValue, _isActiveHypo, context.

**Výstup:** AppCard s healing ikonou a šipkou.

**Postup:** Aktivní hypo zvýrazní border a uvede hodnotu 1 desetina přes `mmolUi` (čárka mimo jazyk `en`); jinak obecný text; onTap čeká RescueDialog.show.

**Účinky:** Připraví interakci.

**Chyby a meze:** Nezapisuje automaticky příjem sacharidů pouhým zobrazením.

**Volající a návaznosti:** Flutter build _RescueButton.

**Životní cyklus a souběh:** Číselný text dostane jen hodnotu, kterou parent povolil display gate.

<a id="symbol-783b173c89512c1b"></a>
### `_RescueButton.build.@onTap:1`

**ID:** `SYMBOL-783b173c89512c1b`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3570`.

```dart
()
```

**Účel:** Otevře a vyčká uzavření dialogu léčby hypa.

**Vstupy:** context a cgmValue.

**Výstup:** Future\<void> dokončená po RescueDialog.show.

**Postup:** Await show(context, cgmValue).

**Účinky:** Modální dialog a případné jeho vlastní záznamové operace.

**Chyby a meze:** Callback sám neurčuje množství ani nepotvrzuje automaticky léčbu.

**Volající a návaznosti:** AppCard.onTap rescue karty.

**Životní cyklus a souběh:** Návrat není místní explicitní refresh; další aktualizace zajišťují služby/stav.

<a id="symbol-dc768ce12dff0c05"></a>
### `_AppointmentCountdownCard`

**ID:** `SYMBOL-dc768ce12dff0c05`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3636`.

```dart
class _AppointmentCountdownCard extends StatelessWidget
```

**Účel:** Zobrazuje datum a odpočet k příští lékařské kontrole.

**Vstupy:** Nullable appointmentAt DateTime.

**Výstup:** StatelessWidget termínové karty.

**Postup:** Null skrývá, jinak build určí dnešní/zítřejší/budoucí/minulý termín.

**Účinky:** Jen zobrazení a navigace do profilu.

**Chyby a meze:** Neplánuje notifikaci a nepotvrzuje objednání u lékaře.

**Volající a návaznosti:** Appointment větev movableCard.

**Životní cyklus a souběh:** Termín dodává profilový stav bloc.

<a id="symbol-230d59ef7269b718"></a>
### `_AppointmentCountdownCard.new`

**ID:** `SYMBOL-230d59ef7269b718`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3638`.

```dart
const _AppointmentCountdownCard({required this.appointmentAt})
```

**Účel:** Přijme uložený termín kontroly.

**Vstupy:** Povinný nullable appointmentAt.

**Výstup:** Konstantní _AppointmentCountdownCard.

**Postup:** Uloží final pole.

**Účinky:** Bez síťového účinku.

**Chyby a meze:** Nevaliduje časové pásmo ani datum.

**Volající a návaznosti:** _movableCard appointment.

**Životní cyklus a souběh:** Null znamená nesjednaný/nevyplněný termín a skrytí karty.

<a id="symbol-a7934d3422b65a03"></a>
### `_AppointmentCountdownCard.build`

**ID:** `SYMBOL-a7934d3422b65a03`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3641`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí termín a jeho odpočet.

**Vstupy:** appointmentAt, DateTime.now, l10n a AccentPalette.

**Výstup:** Shrink bez termínu nebo kliknutelná AppCard.

**Postup:** Vytvoří půlnoci z polí roku/měsíce/dne; difference.inDays; větve<0,0,1, ostatní a<=14 barevně; datum přes formatter.

**Účinky:** Jen UI a onTap profil.

**Chyby a meze:** Duration.inDays přes lokální změnu DST nemusí odpovídat počtu kalendářních dnů; explicitní převod appointment UTC zde není.

**Volající a návaznosti:** Flutter build termínové karty.

**Životní cyklus a souběh:** Nevyužívá timer, odpočet se aktualizuje při novém buildu.

<a id="symbol-eb00190ef2697a1c"></a>
### `_AppointmentCountdownCard.build.@onTap:1`

**ID:** `SYMBOL-eb00190ef2697a1c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3675`.

```dart
()
```

**Účel:** Otevře profil pro změnu nebo zrušení termínu.

**Vstupy:** context.

**Výstup:** Future navigace bez místního výsledkového zpracování.

**Postup:** push('/profile').

**Účinky:** Navigace.

**Chyby a meze:** Nezmění termín přímo v kartě.

**Volající a návaznosti:** AppCard.onTap kontroly.

**Životní cyklus a souběh:** Po návratu změnu dat řeší profilové/bloc návaznosti.

<a id="symbol-14b7fa9f29f9ea77"></a>
### `_AppointmentCountdownCard._fmtDateTime`

**ID:** `SYMBOL-14b7fa9f29f9ea77`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3723`.

```dart
static String _fmtDateTime(DateTime d)
```

**Účel:** Formátuje datum a čas termínu.

**Vstupy:** DateTime d.

**Výstup:** d.m.rok HH:MM String.

**Postup:** Použije přímo day/month/year/hour/minute a lokální two helper.

**Účinky:** Čisté formátování.

**Chyby a meze:** Neprovádí toLocal, proto správná reprezentace závisí na upstream DateTime.

**Volající a návaznosti:** Termínová karta build.

**Životní cyklus a souběh:** Výsledek nemá explicitní časové pásmo.

<a id="symbol-c50e04616345c615"></a>
### `_AppointmentCountdownCard._fmtDateTime.two`

**ID:** `SYMBOL-c50e04616345c615`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3724`.

```dart
String two(int n)
```

**Účel:** Doplňuje nulu hodině nebo minutě termínu.

**Vstupy:** int n.

**Výstup:** String s délkou nejméně 2.

**Postup:** n.toString().padLeft(2,'0').

**Účinky:** Bez vedlejších účinků.

**Chyby a meze:** Neomezuje rozsah hodnoty na 0..59.

**Volající a návaznosti:** Dvakrát _fmtDateTime.

**Životní cyklus a souběh:** Čistý lokální helper jedné formátovací funkce.

<a id="symbol-728d7d70ff9e12e0"></a>
### `CartridgeStatusCard`

**ID:** `SYMBOL-728d7d70ff9e12e0`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3736`.

```dart
class CartridgeStatusCard extends StatefulWidget
```

**Účel:** Přehledně ukazuje zbývající inzulin sledovaných per.

**Vstupy:** onlyWhenWarning a volitelný testový loadPens.

**Výstup:** StatefulWidget CartridgeStatusCard.

**Postup:** State načítá per configs a kreslí sledované náplně s množstvím.

**Účinky:** Deklarace nevykonává skladový odečet.

**Chyby a meze:** Jde o evidenční náplň, ne senzor fyzického stavu pera.

**Volající a návaznosti:** Cartridge větev Přehledu a widgetové testy.

**Životní cyklus a souběh:** Obnova nastává při vzniku a společném návratu.

<a id="symbol-bf3475c2f0ed16fc"></a>
### `CartridgeStatusCard.new`

**ID:** `SYMBOL-bf3475c2f0ed16fc`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3737`.

```dart
const CartridgeStatusCard({
    super.key,
    this.onlyWhenWarning = false,
    this.loadPens,
  })
```

**Účel:** Přijme volby náplňové karty.

**Vstupy:** Key, default onlyWhenWarning=false a nullable Future<List\<PenConfig>> loader.

**Výstup:** CartridgeStatusCard.

**Postup:** Uloží final konfiguraci.

**Účinky:** Bez I/O.

**Chyby a meze:** Testový callback nenahrazuje trvalou službu v jiných částech aplikace.

**Volající a návaznosti:** _movableCard a staticky čtené widget testy.

**Životní cyklus a souběh:** Nová konfigurace loadPens sama nemá vlastní didUpdateWidget fetch.

<a id="symbol-82e1b4ffe3ab5859"></a>
### `CartridgeStatusCard.createState`

**ID:** `SYMBOL-82e1b4ffe3ab5859`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3749`.

```dart
State<CartridgeStatusCard> createState()
```

**Účel:** Vytvoří cache sledovaných náplní.

**Vstupy:** Implicitní CartridgeStatusCard.

**Výstup:** _CartridgeStatusCardState.

**Postup:** Nový State.

**Účinky:** Konstrukce prázdného seznamu.

**Chyby a meze:** Před načtením je karta skrytá.

**Volající a návaznosti:** Flutter createState.

**Životní cyklus a souběh:** Mixin připojí obnovu při initState.

<a id="symbol-0f7c91da9a89a272"></a>
### `cartridgeNeedsAttention`

**ID:** `SYMBOL-0f7c91da9a89a272`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3754`.

```dart
bool cartridgeNeedsAttention(PenConfig p)
```

**Účel:** Určí, zda evidovaná náplň pera vyžaduje pozornost.

**Vstupy:** PenConfig trackingEnabled, cartridgeRemainingU a lowThresholdU.

**Výstup:** bool, false bez trackingu/remaining.

**Postup:** Dosadí defaultThresholdU a porovná remaining<=threshold.

**Účinky:** Čisté pravidlo bez odečtu.

**Chyby a meze:** Rovnost prahu již varuje; chybějící množství není 0.

**Volající a návaznosti:** onlyWhenWarning gate CartridgeStatusCard a testy.

**Životní cyklus a souběh:** Změna prahu se projeví po novém načtení configs.

<a id="symbol-9d4f9fd9b7d171a0"></a>
### `_CartridgeStatusCardState`

**ID:** `SYMBOL-9d4f9fd9b7d171a0`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3762`.

```dart
class _CartridgeStatusCardState extends State<CartridgeStatusCard>
    with ObnovaPrehleduMixin<CartridgeStatusCard>
```

**Účel:** Drží poslední úspěšně načtené sledované náplně.

**Vstupy:** UserSettingsService nebo vložený loadPens a návratový signál.

**Výstup:** State s _tracked.

**Postup:** _load filtruje tracking+remaining; build ukáže rows nebo hidden warning variantu.

**Účinky:** Čtení služby a UI cache.

**Chyby a meze:** Místní catch zachovává staré položky při propagované výjimce. Výchozí getPenConfigs však může storage nebo JSON chybu převést na [], který starou cache vyprázdní. Souběh nemá generation guard.

**Volající a návaznosti:** CartridgeStatusCard.createState.

**Životní cyklus a souběh:** Nepoužívá průběžný config stream; změna po pozadí potřebuje refresh.

<a id="symbol-ef35045bb1b7308c"></a>
### `_CartridgeStatusCardState.naObnovuPrehledu`

**ID:** `SYMBOL-ef35045bb1b7308c`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3769`.

```dart
void naObnovuPrehledu()
```

**Účel:** Obnoví množství náplní po návratu.

**Vstupy:** Vlastní _load.

**Výstup:** void; unawaited Future.

**Postup:** Deleguje loaderu.

**Účinky:** Asynchronní načtení nastavení per.

**Chyby a meze:** Nepočítá sama dávkový odečet.

**Volající a návaznosti:** ObnovaPrehleduMixin hook.

**Životní cyklus a souběh:** Sdílená brzda může rychlý návrat odmítnout.

<a id="symbol-d242d501c3298dfa"></a>
### `_CartridgeStatusCardState.initState`

**ID:** `SYMBOL-d242d501c3298dfa`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3772`.

```dart
void initState()
```

**Účel:** Načte náplně při prvním zobrazení karty.

**Vstupy:** _load a mixin.

**Výstup:** void.

**Postup:** Super init a _load().

**Účinky:** Registrace obnovy a fetch konfigurací.

**Chyby a meze:** Inicializace nezaručuje okamžitě dostupná data.

**Volající a návaznosti:** Framework initState.

**Životní cyklus a souběh:** Chyby řeší loader, super zaznamená společný čas už před výsledkem.

<a id="symbol-f7a5b4829509128e"></a>
### `_CartridgeStatusCardState._load`

**ID:** `SYMBOL-f7a5b4829509128e`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3777`.

```dart
Future<void> _load()
```

**Účel:** Načte a vybere sledované náplně.

**Vstupy:** widget.loadPens nebo DI UserSettingsService.getPenConfigs.

**Výstup:** Future\<void>; úspěšně nastaví _tracked při mounted.

**Postup:** Zvolí loader, await pens, vyfiltruje trackingEnabled&&remaining!=null a uloží.

**Účinky:** Načtení konfigurací a UI cache.

**Chyby a meze:** Propagovanou výjimku catch pohltí a cache ponechá. Výchozí UserSettingsService ale při chybě čtení vrací přes _safeRead null a getPenConfigs poté []; také chyba JSON vrací []. Takový běžně vrácený prázdný seznam staré položky odstraní.

**Volající a návaznosti:** Init a návratový hook.

**Životní cyklus a souběh:** Asynchronní odpovědi nemají zámek ani pořadové číslo.

<a id="symbol-f31ba2816944e7ce"></a>
### `_CartridgeStatusCardState._load.@where:1`

**ID:** `SYMBOL-f31ba2816944e7ce`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3783`.

```dart
(p)
```

**Účel:** Vybere pouze pera s evidovanou náplní.

**Vstupy:** PenConfig p.

**Výstup:** bool trackingEnabled&&cartridgeRemainingU!=null.

**Postup:** Dvě podmínky v predikátu.

**Účinky:** Nemutuje konfiguraci.

**Chyby a meze:** Nefiltruje podle nízké hladiny, proto běžná karta ukáže i plná pera.

**Volající a návaznosti:** pens.where v _load náplní.

**Životní cyklus a souběh:** Pozornost se vyhodnotí až v buildu/řádku.

<a id="symbol-d4102a5c9d38e8e9"></a>
### `_CartridgeStatusCardState._load.@setState:1`

**ID:** `SYMBOL-d4102a5c9d38e8e9`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3786`.

```dart
()
```

**Účel:** Uloží úspěšný seznam sledovaných per.

**Vstupy:** Lokální tracked seznam.

**Výstup:** void; _tracked=tracked.

**Postup:** Jediné přiřazení v setState.

**Účinky:** Přestavba náplňové karty.

**Chyby a meze:** Nezapisuje do UserSettingsService.

**Volající a návaznosti:** _load po mounted guardu.

**Životní cyklus a souběh:** I prázdný vrácený seznam odstraní starou kartu. Může jít o skutečně prázdnou evidenci i o [] fallback výchozí služby při storage nebo JSON chybě.

<a id="symbol-1d449144905d8c42"></a>
### `_CartridgeStatusCardState.build`

**ID:** `SYMBOL-1d449144905d8c42`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3793`.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí evidované náplně a skrytou varovnou výjimku.

**Vstupy:** _tracked a onlyWhenWarning.

**Výstup:** Shrink bez dat/bez potřebného warning, jinak Card případně s hidden note.

**Postup:** Empty skončí; hidden režim vyžaduje any cartridgeNeedsAttention; pak mapuje všechny tracked rows.

**Účinky:** Jen UI.

**Chyby a meze:** Pokud jedno pero varuje, objeví se i ostatní sledovaná pera, nikoli jen low.

**Volající a návaznosti:** Flutter build CartridgeStatusCardState.

**Životní cyklus a souběh:** Karta sama neotevírá editaci per a nemá onTap.

<a id="symbol-ed4a5f3f15ce3406"></a>
### `_CartridgeStatusCardState._buildRow`

**ID:** `SYMBOL-ed4a5f3f15ce3406`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3820`.

```dart
Widget _buildRow(PenConfig p)
```

**Účel:** Vykreslí jeden proužek zbývajícího inzulinu.

**Vstupy:** PenConfig name, full, remaining, threshold v U a theme.

**Výstup:** Řádek s názvem, progress a celými U.

**Postup:** Defaults full/threshold; ratio clamp 0..1 při full>0; <=threshold/2 red,<=threshold orange, jinak green; remaining.toStringAsFixed(0).

**Účinky:** Jen zobrazení.

**Chyby a meze:** Text množství je zaokrouhlen na celé U, barva/práh používají nezaokrouhlenou hodnotu.

**Volající a návaznosti:** _tracked.map(_buildRow).

**Životní cyklus a souběh:** Neukládá zaokrouhlení zpět do evidence.

<a id="symbol-04c16acbffea618f"></a>
### `_SupplyStatusCard`

**ID:** `SYMBOL-04c16acbffea618f`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3875`.

```dart
class _SupplyStatusCard extends StatefulWidget
```

**Účel:** Ukazuje docházející zásoby senzorů a inzulinu.

**Vstupy:** onlyWhenWarning a serverová data ze State.

**Výstup:** StatefulWidget zásob.

**Postup:** State načte list, uloží zrcadlo a vybere is_low==true.

**Účinky:** Deklarace nemá skladový zápis.

**Chyby a meze:** Množství skladu je oddělené od náplně právě používaného pera.

**Volající a návaznosti:** Supplies větev movableCard.

**Životní cyklus a souběh:** Už normální karta představuje jen varovné low položky.

<a id="symbol-a2ecba433d402ce4"></a>
### `_SupplyStatusCard.new`

**ID:** `SYMBOL-a2ecba433d402ce4`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3876`.

```dart
const _SupplyStatusCard({this.onlyWhenWarning = false})
```

**Účel:** Nastaví zobrazení poznámky o skryté zásobové kartě.

**Vstupy:** onlyWhenWarning bool s default false.

**Výstup:** Konstantní _SupplyStatusCard.

**Postup:** Uloží flag.

**Účinky:** Bez I/O.

**Chyby a meze:** Flag nemění serverový low výpočet.

**Volající a návaznosti:** _movableCard supplies.

**Životní cyklus a souběh:** Skrytá varianta má stejné položky, navíc vysvětlení proč se ukazuje.

<a id="symbol-ccbf55e3f2e564cc"></a>
### `_SupplyStatusCard.createState`

**ID:** `SYMBOL-ccbf55e3f2e564cc`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3883`.

```dart
State<_SupplyStatusCard> createState()
```

**Účel:** Vytvoří stav cache nízkých zásob.

**Vstupy:** Implicitní _SupplyStatusCard.

**Výstup:** _SupplyStatusCardState.

**Postup:** Nový State s prázdným _low.

**Účinky:** Jen alokace.

**Chyby a meze:** Nenastavuje žádné skutečné množství skladu.

**Volající a návaznosti:** Flutter createState.

**Životní cyklus a souběh:** Init připojí mixin a spustí list fetch.

<a id="symbol-68eaa7c845af9121"></a>
### `_SupplyStatusCardState`

**ID:** `SYMBOL-68eaa7c845af9121`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3886`.

```dart
class _SupplyStatusCardState extends State<_SupplyStatusCard>
    with ObnovaPrehleduMixin<_SupplyStatusCard>
```

**Účel:** Vlastní poslední nízké zásoby a jejich serverové načítání.

**Vstupy:** SuppliesRepository, SupplyMonitorService a společný návratový signál.

**Výstup:** State s List<Map<String, dynamic>> _low.

**Postup:** Nejprve list a mirror, pak filtruje is_low a aktualizuje UI.

**Účinky:** Síť a SharedPreferences mirror prostřednictvím služby.

**Chyby a meze:** Selhání mirroru brání i novému UI seznamu; starý zůstává.

**Volající a návaznosti:** _SupplyStatusCard.createState.

**Životní cyklus a souběh:** Obnova je asynchronní a nemá generation guard.

<a id="symbol-9c707673fdbe65b3"></a>
### `_SupplyStatusCardState.naObnovuPrehledu`

**ID:** `SYMBOL-9c707673fdbe65b3`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3893`.

```dart
void naObnovuPrehledu()
```

**Účel:** Znovu načte zásoby při společném návratu.

**Vstupy:** Vlastní _load.

**Výstup:** void; unawaited Future.

**Postup:** Delegace loaderu.

**Účinky:** Serverový dotaz a pokus o zrcadlo.

**Chyby a meze:** Nepotvrzuje skladový příjem ani nevydává alarm sama.

**Volající a návaznosti:** ObnovaPrehleduMixin hook.

**Životní cyklus a souběh:** Výsledek se nečeká společným notifierem.

<a id="symbol-9890ba5145798c2a"></a>
### `_SupplyStatusCardState.initState`

**ID:** `SYMBOL-9890ba5145798c2a`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3896`.

```dart
void initState()
```

**Účel:** Spustí počáteční načtení zásob.

**Vstupy:** _load a mixin.

**Výstup:** void.

**Postup:** Super init a _load().

**Účinky:** Registrace obnovy a síť.

**Chyby a meze:** Empty počáteční cache nemá chybový indikátor.

**Volající a návaznosti:** Framework initState zásobové karty.

**Životní cyklus a souběh:** Super posune společný čas dříve než fetch skončí.

<a id="symbol-1e243eac40e5f929"></a>
### `_SupplyStatusCardState._load`

**ID:** `SYMBOL-1e243eac40e5f929`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3901`.

```dart
Future<void> _load()
```

**Účel:** Načte zásoby a aktualizuje zrcadlo pro dohled pozadí.

**Vstupy:** SuppliesRepository.list a SupplyMonitorService.saveMirror.

**Výstup:** Future\<void>; _low změněno po obou úspěšných awaitech.

**Postup:** Await list, await saveMirror i při bezlow, filtr is_low==true, mounted setState.

**Účinky:** Serverový GET, delegovaný prefs mirror, UI cache.

**Chyby a meze:** Propagovanou chybu polkne a drží staré UI; mirror může mít částečné účinky. SuppliesApiClient.list ale tělo jiného typu než List převádí na []; pokud následný mirror uspěje, UI cache se vyprázdní.

**Volající a návaznosti:** Init a resume hook zásob.

**Životní cyklus a souběh:** UI update je až po mirroru; nemusí nastat ani po úspěšném GET.

<a id="symbol-22fa16e3cb895e94"></a>
### `_SupplyStatusCardState._load.@where:1`

**ID:** `SYMBOL-22fa16e3cb895e94`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3907`.

```dart
(s)
```

**Účel:** Vybere serverem označené nízké zásoby.

**Vstupy:** Map s.

**Výstup:** bool s['is_low']==true.

**Postup:** Přesné porovnání s true.

**Účinky:** Bez mutace.

**Chyby a meze:** String 'true' ani chybějící pole neprojdou; lokálně se zásoba nepřepočítá.

**Volající a návaznosti:** list.where v zásobovém _load.

**Životní cyklus a souběh:** Výpočet days_left/is_low vlastní serverový kontrakt.

<a id="symbol-d55e319a41cc4b07"></a>
### `_SupplyStatusCardState._load.@setState:1`

**ID:** `SYMBOL-d55e319a41cc4b07`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3908`.

```dart
()
```

**Účel:** Uloží vybraný seznam nízkých zásob.

**Vstupy:** low z dokončeného fetch/mirror.

**Výstup:** void; _low=low.

**Postup:** Jedno přiřazení v setState.

**Účinky:** Přestavba karty.

**Chyby a meze:** Nezapisuje serverové množství.

**Volající a návaznosti:** _load po mounted kontrole.

**Životní cyklus a souběh:** Prázdný úspěšný seznam kartu odstraní.

<a id="symbol-4dd00e08d1c3fbd7"></a>
### `_SupplyStatusCardState.build`

**ID:** `SYMBOL-4dd00e08d1c3fbd7`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3915`.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí seznam nízkých zásob a vstup do jejich správy.

**Vstupy:** _low, onlyWhenWarning, l10n, theme.

**Výstup:** Shrink při empty, jinak Card+InkWell, skrytá varianta přidá note.

**Postup:** Nadpis Dochází a map řádků; onTap /supplies.

**Účinky:** Vytvoří navigační interakci.

**Chyby a meze:** Barva error v tomto UI je skladové upozornění, nikoli glykémický alarm.

**Volající a návaznosti:** Flutter build zásobové karty.

**Životní cyklus a souběh:** Zobrazuje snapshot posledního úspěšného load.

<a id="symbol-db881464a708b1bb"></a>
### `_SupplyStatusCardState.build.@onTap:1`

**ID:** `SYMBOL-db881464a708b1bb`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3923`.

```dart
()
```

**Účel:** Otevře správu zásob z varovné karty.

**Vstupy:** context.

**Výstup:** Future navigace bez místního await zpracování.

**Postup:** push('/supplies').

**Účinky:** Přidá stránku zásob na navigaci.

**Chyby a meze:** Neodečte ani nepřidá zásobu klepnutím.

**Volající a návaznosti:** InkWell.onTap zásobové karty.

**Životní cyklus a souběh:** Po návratu aktuálnost řeší vlastní datové aktualizace a resume.

<a id="symbol-78de328f5adc50f6"></a>
### `_SupplyStatusCardState.build.@map:1`

**ID:** `SYMBOL-78de328f5adc50f6`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3949`.

```dart
(s)
```

**Účel:** Převede jednu nízkou zásobu na textový řádek.

**Vstupy:** Map s a zachycené l10n/theme.

**Výstup:** Widget _buildRow.

**Postup:** Deleguje formatteru jedné položky.

**Účinky:** Jen vytvoření widgetu.

**Chyby a meze:** Neukládá změny skladu.

**Volající a návaznosti:** _low.map v zásobové kartě.

**Životní cyklus a souběh:** Zachovává pořadí vrácené serverem.

<a id="symbol-62e1041607754515"></a>
### `_SupplyStatusCardState._buildRow`

**ID:** `SYMBOL-62e1041607754515`. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_page.dart:3964`.

```dart
Widget _buildRow(
      AppLocalizations l10n, ThemeData theme, Map<String, dynamic> s,)
```

**Účel:** Formátuje název a zůstatek nízké zásoby.

**Vstupy:** Map kind, label, quantity, days_left plus l10n/theme.

**Výstup:** Padding s textem label—amount.

**Postup:** Sensor přesně kind=='sensor'; trim label nebo lokalizovaný fallback; sensor quantity num→double default 0→round; jiné typy days_left floor nebo prázdný text.

**Účinky:** Jen zobrazení.

**Chyby a meze:** Neznámý kind spadá do inzulinové větve; neodpovídající typy mohou při as přetypování vyhodit chybu mimo loader catch.

**Volající a návaznosti:** Map callback zásobové karty.

**Životní cyklus a souběh:** Rounding textu nemění serverové is_low.

## Datová pole a konstanty

Pole nejsou nové spustitelné symboly. Typy, nullability a deklarované inicializátory pocházejí z jediného uloženého syntaktického inventáře. Konstruktorové defaulty a praktický význam doplňují jednotlivé kontrakty.

### `_CombinedRecentFeed.recentMeals`

**Typ:** `List<MealEventEntity>`. Inicializace je popsána v kontraktu.

Nedávná jídla přicházející z DashboardState.

Povinný final seznam; výřez je kombinován s dávkami a rescue cache.

### `_CombinedRecentFeedState._rescueEvents`

**Typ:** `List<RescueResponse>`. **Deklarovaný inicializátor:** `[]`.

Serverové události léčby hypo v posledním úspěšném třídenním fetch.

Mutable seznam defaultprázdný; catch drží cache, timestamp se parsuje až v buildu.

### `_CombinedRecentFeedState._pocetRadku`

**Typ:** `int`. **Deklarovaný inicializátor:** `7`.

Počet samostatných viditelných recent položek.

Const int7; dávky seskupené pod jídlo a skryté prime se řídí sdíleným výřezem.

### `_CombinedRecentFeedState._limitDavek`

**Typ:** `int`. **Deklarovaný inicializátor:** `30`.

Počet kandidátních dávek načítaných streamem.

Const int30, oddělené od limitu 7 řádků a od samostatného streamu přiřazených dávek.

### `_CombinedRecentFeedState._zobrazitProstrik`

**Typ:** `ValueNotifier<bool>`. **Deklarovaný inicializátor:** `zobrazitProstrikPeraListenable()`.

Sdílená trvalá preference zobrazení prostřiků.

Final reference ValueNotifier\<bool> získaná helperem; State ji nevlastní a nedisponuje.

### `_CombinedRecentFeedState._prostrikyDocasne`

**Typ:** `bool`. **Deklarovaný inicializátor:** `false`.

Dočasné zobrazení prostřiků v této instanci seznamu.

Defaultfalse, onZobrazit nastavítrue a tab signál vracífalse; bez persistování.

### `_CombinedRecentFeedState._vazaneStream`

**Typ:** `Stream<List<InsulinDoseRow>>?`. Inicializace je popsána v kontraktu.

Cache streamu dávek přiřazených k viditelným jídlům.

Nullable Stream<List\<InsulinDoseRow>>, při změně klíče se nahradí; odběr řídí StreamBuilder.

### `_CombinedRecentFeedState._vazaneKlic`

**Typ:** `String`. **Deklarovaný inicializátor:** `''`.

Klíč pořadí serverID jídel pro cache streamu.

Default prázdný String, join(',') bez sort/dedupe; prázdný klíč s null stream stále založí nový stream.

### `_CombinedRecentFeedState._davkyStream`

**Typ:** `Stream<List<InsulinDoseRow>>`. **Deklarovaný inicializátor:** `getIt<InsulinDoseDao>().watchRecent(limit: _limitDavek)`.

Stabilní stream posledních 30 dávek DAO.

Late final, vznikne při prvním přístupu watchRecent(limit:_limitDavek); nesdílí odpovědnost za rescue.

### `_FeedItem.timestamp`

**Typ:** `DateTime`. Inicializace je popsána v kontraktu.

Čas události pro společné řazení feedu.

Povinný final DateTime; sestupné compareTo, rescue vstup úspěšně DateTime.tryParse.

### `_FeedItem.isInsulin`

**Typ:** `bool`. Inicializace je popsána v kontraktu.

Příznak inzulinového payloadu feed položky.

Povinný final bool; konzistence s insulinDose není konstrukčně vynucena.

### `_FeedItem.isRescue`

**Typ:** `bool`. Inicializace je popsána v kontraktu.

Příznak rescue události feed položky.

Final bool defaultfalse; jídelní adaptér rescue výslovně vyloučí.

### `_FeedItem.insulinDose`

**Typ:** `InsulinDoseRow?`. Inicializace je popsána v kontraktu.

Inzulinový payload feed položky.

Nullable final InsulinDoseRow, očekává se pro isInsulin=true, ale konstruktor nevaliduje.

### `_FeedItem.mealEvent`

**Typ:** `MealEventEntity?`. Inicializace je popsána v kontraktu.

Jídelní payload feed položky.

Nullable final MealEventEntity; serverId může chybět a pak není vazba pro seskupení dávek.

### `_FeedItem.rescueEvent`

**Typ:** `RescueResponse?`. Inicializace je popsána v kontraktu.

Rescue payload feed položky.

Nullable final RescueResponse; kombinace příznaků/payloadu je konvence, nikoli sealed typ.

### `_RescueButton.cgmValue`

**Typ:** `double?`. Inicializace je popsána v kontraktu.

Volitelná zobrazitelná glykémie pro rescue vstup, mmol/L.

Nullable final, defaultnull; parent gate odstraní příliš staré číslo, vnitřní zvýraznění vyžaduje<3.9.

### `_AppointmentCountdownCard.appointmentAt`

**Typ:** `DateTime?`. Inicializace je popsána v kontraktu.

Uložený termín lékařské kontroly.

Nullable final DateTime; null skryje, formatter sám neprovádí toLocal.

### `CartridgeStatusCard.onlyWhenWarning`

**Typ:** `bool`. Inicializace je popsána v kontraktu.

Náplňová karta má být vidět jen kvůli varování při skrytém layoutu.

Final bool defaultfalse; any attention otevře všechny tracked rows a přidá hidden note.

### `CartridgeStatusCard.loadPens`

**Typ:** `Future<List<PenConfig>> Function()?`. Inicializace je popsána v kontraktu.

Volitelný vložený zdroj konfigurací per.

Nullable Future<List\<PenConfig>> Function(); default UserSettingsService.getPenConfigs, testový override je lokální této kartě.

### `_CartridgeStatusCardState._tracked`

**Typ:** `List<PenConfig>`. **Deklarovaný inicializátor:** `const []`.

Poslední úspěšně načtená sledovaná pera se známým remaining.

Mutable seznam, zpočátku prázdný. Propagovaná výjimka cache zachová; vrácené [] ji odstraní, včetně fallbacku getPenConfigs při storage/JSON chybě.

### `_SupplyStatusCard.onlyWhenWarning`

**Typ:** `bool`. Inicializace je popsána v kontraktu.

Zásobová karta je v layoutu skrytá a má ukázat vysvětlující note.

Final bool defaultfalse; samotné položky jsou už vždy is_low.

### `_SupplyStatusCardState._low`

**Typ:** `List<Map<String, dynamic>>`. **Deklarovaný inicializátor:** `const []`.

Nízké zásoby z posledního úspěšného list+mirror.

Mutable List<Map<String, dynamic>> defaultprázdný; neodpovídající typy map může build odmítnout přetypováním.
