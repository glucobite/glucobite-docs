# Editor, callbacky a vysvětlení skrytých karet

[Reference](../README.md) · [Technický výklad](../../technika/prehled-rozlozeni.md) · [Uživatelský postup](../../uzivatel/upravit-prehled.md)

Tato stránka popisuje jednotlivé vlastní deklarace a callbacky v jejich současném zdrojovém stavu. Čtení kódu nebylo průchodem na telefonu. Konkrétní vydání a instalace mají samostatnou [evidenci](../../zmeny/vydani.md).

<a id="symbol-39b1d82db336a0dd"></a>

## `openDashboardLayoutEditor`

**ID:** SYMBOL-39b1d82db336a0dd. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:25–35`.

```dart
Future<void> openDashboardLayoutEditor(
BuildContext context, {
DashboardLayoutStore? store,
})
```

**Účel:** Otevře stejný editor z několika vstupů mobilu.

**Vstupy:** BuildContext s Navigatorem a nepovinný DashboardLayoutStore? store.

**Výstup:** `Future<void>` z Navigator.`push<void>`.

**Postup a větve:** Vytvoří MaterialPageRoute s builderem editoru a předá store.

**Vedlejší účinky:** Přidá stránku na navigační zásobník.

**Chyby a hranice:** Nemá vlastní catch pro neplatný kontext nebo chybu navigace; neposílá potvrzení uložení.

**Volající a souvislosti:** Přehled: ikona, patička, dlouhý stisk Garminu; Nastavení: Upravit přehled.

**Životní cyklus:** Future souvisí s návratem ze stránky, nikoli dokončením všech zápisů zahájených bez čekání.

<a id="symbol-e94b104662d5db52"></a>

## `openDashboardLayoutEditor.@builder:1`

**ID:** SYMBOL-e94b104662d5db52. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:32–32`.

```dart
(_)
```

U anonymní funkce je zobrazen skutečný fragment její hlavičky; místo volání a vracený widget jsou popsány níže.

**Účel:** Sestaví cílový widget navigační route editoru.

**Vstupy:** Ignorovaný BuildContext _; uzavírá volitelný store z openeru.

**Výstup:** DashboardLayoutEditorPage(store: store).

**Postup a větve:** Přímá konstrukce widgetu bez čtení storage.

**Vedlejší účinky:** Samotný callback připraví UI; načítání spouští až State.initState.

**Chyby a hranice:** Neověřuje registraci služeb ani výsledný stav trezoru.

**Volající a souvislosti:** MaterialPageRoute.builder v openDashboardLayoutEditor.

**Životní cyklus:** Může být volán při sestavení route; není samostatná uživatelská akce.

<a id="symbol-315c30fb195c7ac8"></a>

## `dashboardCardLabel`

**ID:** SYMBOL-315c30fb195c7ac8. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:37–50`.

```dart
String dashboardCardLabel(AppLocalizations l10n, String id)
```

**Účel:** Přeloží známé id karty na název v jazyce aplikace.

**Vstupy:** AppLocalizations l10n a String id.

**Výstup:** Lokalizovaný String pro deset známých karet, jinak původní id.

**Postup a větve:** Switch přes deset DashboardCardIds a příslušné t2aDashCard klíče.

**Vedlejší účinky:** Bez změny modelu nebo uložení.

**Chyby a hranice:** Neznámé id se nezamlčí a nevyhodí; vrátí se jako technický řetězec.

**Volající a souvislosti:** _CardsList._cardTile při sestavení titulku.

**Životní cyklus:** Lokalizace se získá z kontextu sestavení, není uloženou identitou karty.

<a id="symbol-319442d095358dae"></a>

## `DashboardLayoutEditorPage`

**ID:** SYMBOL-319442d095358dae. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:52–61`.

```dart
class DashboardLayoutEditorPage extends StatefulWidget
```

**Účel:** Představuje konfigurační stránku s volitelnou injekcí store.

**Vstupy:** Widget key a nepovinný DashboardLayoutStore? store.

**Výstup:** StatefulWidget pro pořadí, skrytí, korekční texty a Garmin sloty.

**Postup a větve:** createState vytvoří soukromý State; null store znamená singleton.

**Vedlejší účinky:** Sama deklarace widgetu nečte ani nezapisuje.

**Chyby a hranice:** Změna widget.store za běhu nepřesměruje late final _store již vytvořeného State.

**Volající a souvislosti:** Route builder a izolované widgetové testy.

**Životní cyklus:** Není samostatným vlastníkem singleton notifierů.

<a id="symbol-f9df8a4a46c6d48d"></a>

## `DashboardLayoutEditorPage.new`

**ID:** SYMBOL-f9df8a4a46c6d48d. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:53–53`.

```dart
const DashboardLayoutEditorPage({super.key, this.store})
```

**Účel:** Zkonstruuje widget editoru a uchová injekci.

**Vstupy:** Nepovinné super.key a this.store.

**Výstup:** Konstantně konstruovatelný DashboardLayoutEditorPage.

**Postup a větve:** Předá key předkovi a uloží store bez další inicializace.

**Vedlejší účinky:** Bez práce s lokálním úložištěm.

**Chyby a hranice:** Neověřuje načtení store nebo dostupnost GetIt služby.

**Volající a souvislosti:** openDashboardLayoutEditor.@builder a testové obálky.

**Životní cyklus:** Výběr konkrétního store dokončí až State._store.

<a id="symbol-42732f06010d6931"></a>

## `DashboardLayoutEditorPage.createState`

**ID:** SYMBOL-42732f06010d6931. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:58–60`.

```dart
State<DashboardLayoutEditorPage> createState()
```

**Účel:** Vytvoří ovladač stavu editoru.

**Vstupy:** Bez argumentu; metoda StatefulWidget.

**Výstup:** `State<DashboardLayoutEditorPage>` jako _DashboardLayoutEditorPageState.

**Postup a větve:** Přímá konstrukce nové instance State.

**Vedlejší účinky:** Připraví životní cyklus Flutter stránky.

**Chyby a hranice:** Neprovádí uložené čtení ani registraci backendu.

**Volající a souvislosti:** Flutter při vložení DashboardLayoutEditorPage do stromu.

**Životní cyklus:** Jedna instance State má jeden late final výběr store.

<a id="symbol-6035b006d0e160e7"></a>

## `_DashboardLayoutEditorPageState`

**ID:** SYMBOL-6035b006d0e160e7. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:63–186`.

```dart
class _DashboardLayoutEditorPageState extends State<DashboardLayoutEditorPage>
```

**Účel:** Koordinuje čtení a změny uvnitř editorové stránky.

**Vstupy:** widget.store nebo singleton; Flutter context a lokalizace.

**Výstup:** State s _store a metodami pro reset, sloty, korekční texty a build.

**Postup a větve:** initState spustí load bez čekání; callbacky provedou optimistické změny; build naslouchá třem hodnotám.

**Vedlejší účinky:** Zahajuje místní asynchronní zápisy a navigační UI.

**Chyby a hranice:** Nemá vlastní dispose notifierů, indikátor chyby zápisu ani společnou blokaci rozpracovaných akcí.

**Volající a souvislosti:** DashboardLayoutEditorPage.createState.

**Životní cyklus:** _store je late final po dobu State; službu vlastní okolní aplikace.

<a id="symbol-1a6baf62a695e4cb"></a>

## `_DashboardLayoutEditorPageState.initState`

**ID:** SYMBOL-1a6baf62a695e4cb. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:67–71`.

```dart
void initState()
```

**Účel:** Zahájí načtení nastavení při otevření editoru.

**Vstupy:** Bez argumentu; používá zvolený _store.

**Výstup:** void, Flutter initState dokončen bez čekání na storage.

**Postup a větve:** Zavolá super.initState a unawaited(_store.ensureLoaded()).

**Vedlejší účinky:** Může zahájit úvodní čtení a pozdější překreslení notifierů.

**Chyby a hranice:** Během čekání UI používá dosavadní/defaultní hodnoty a umožňuje další akce.

**Volající a souvislosti:** Flutter při vytvoření State.

**Životní cyklus:** Nejde o opakovanou obnovu v build ani o novou vlastní kopii store.

<a id="symbol-f0e97cd81f840e5f"></a>

## `_DashboardLayoutEditorPageState._reset`

**ID:** SYMBOL-f0e97cd81f840e5f. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:73–78`.

```dart
Future<void> _reset() async
```

**Účel:** Obslouží tlačítko Obnovit výchozí a zobrazí jeho dokončení.

**Vstupy:** Bez argumentu; context poskytne messenger a lokalizovaný text před await.

**Výstup:** `Future<void>`; po resetu případný SnackBar.

**Postup a větve:** Zachytí messenger/text, await resetToDefaults, potom showSnackBar pokud messenger existuje.

**Vedlejší účinky:** Dva postupné zápisy a zpráva v UI.

**Chyby a hranice:** Nemá mounted guard po await a store chyby zápisu pohltí; zpráva nedokazuje diskový úspěch.

**Volající a souvislosti:** TextButton.onPressed v build.

**Životní cyklus:** Asynchronní reset může dobíhat po odchodu ze stránky; text/lokalizace jsou zachyceny před čekáním.

<a id="symbol-64e77c5450ec1b9c"></a>

## `_DashboardLayoutEditorPageState._setSlot`

**ID:** SYMBOL-64e77c5450ec1b9c. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:80–88`.

```dart
void _setSlot(List<String> current, int index, String? metric)
```

**Účel:** Změní metriku jedné Garmin pozice s prohozením existující volby.

**Vstupy:** `List<String>` current, int index a nullable String metric; UI dává index 0..3 a známý klíč.

**Výstup:** void; při null beze změny, jinak zahájené saveGarminSlots.

**Postup a větve:** Zkopíruje current, najde první index metric, případně do něj přesune původní položku cíle; nastaví cíl.

**Vedlejší účinky:** Optimistický lokální save běží unawaited.

**Chyby a hranice:** Sama metoda nekontroluje rozsah indexu ani neznámý String; vstupní duplicity plošně neopraví.

**Volající a souvislosti:** Dropdown callback zachycující aktuální slots a index i.

**Životní cyklus:** Prohození zachová jedinečnost z původně jedinečného platného vektoru, nikoli libovolného uloženého seznamu.

<a id="symbol-560e96fe9118ad0b"></a>

## `_DashboardLayoutEditorPageState._setUpozorneniKorekce`

**ID:** SYMBOL-560e96fe9118ad0b. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:90–97`.

```dart
void _setUpozorneniKorekce(bool value)
```

**Účel:** Přepne textová upozornění při korekci stejnou volbou jako Nastavení.

**Vstupy:** bool value a registrace UserSettingsService v GetIt.instance.

**Výstup:** void; notifier se změní v obou větvích.

**Postup a větve:** Registrovaná služba: unawaited setter; jinak přímo static ValueNotifier.value.

**Vedlejší účinky:** První větev zapisuje secure storage; fallback pouze paměť.

**Chyby a hranice:** Setter služby nemá catch ani rollback; metoda jeho Future nečeká. Neovládá systémové CGM alarmy.

**Volající a souvislosti:** SwitchListTile.onChanged korekční sekce.

**Životní cyklus:** Tento přepínač není součást DashboardLayout JSON ani resetToDefaults.

<a id="symbol-84fbe083fe79a6f8"></a>

## `_DashboardLayoutEditorPageState.build`

**ID:** SYMBOL-84fbe083fe79a6f8. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:99–185`.

```dart
Widget build(BuildContext context)
```

**Účel:** Složí editor se třemi živými oblastmi nastavení.

**Vstupy:** BuildContext; vyžaduje AppLocalizations.of(context)!; store a korekční notifier.

**Výstup:** Scaffold s titulkem, resetem, pevným blokem, kartami, korekcí a čtyřmi Garmin dropdowny.

**Postup a větve:** ListView obsahuje tři ValueListenableBuilder: layout, bool korekce a slots.

**Vedlejší účinky:** Připojuje listenable UI a callbacky, samo nezahajuje další save.

**Chyby a hranice:** Chybějící lokalizace může selhat na !; defaultní UI neobsahuje stav chyby uložení.

**Volající a souvislosti:** Flutter a změny závislostí stránky.

**Životní cyklus:** Změny notifierů obnovují odpovídající podstrom; výchozí hodnoty mohou být vidět před load.

<a id="symbol-a6a62265e8c355cf"></a>

## `_DashboardLayoutEditorPageState.build.@builder:1`

**ID:** SYMBOL-a6a62265e8c355cf. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:121–124`.

```dart
(context, layout, _)
```

U anonymní funkce je zobrazen skutečný fragment její hlavičky; místo volání a vracený widget jsou popsány níže.

**Účel:** Zobrazí řádky podle právě zveřejněného rozvržení.

**Vstupy:** BuildContext, DashboardLayout layout a ignorovaný child _.

**Výstup:** _CardsList s aktuálním modelem a ukládacím onChanged.

**Postup a větve:** Předá model a closure pro saveLayout bez dalšího kopírování.

**Vedlejší účinky:** Vytvoří callback; samo ještě nic nezapíše.

**Chyby a hranice:** Výstup není diskovým potvrzením modelu; pracuje s notifierem.

**Volající a souvislosti:** `ValueListenableBuilder<DashboardLayout>`.builder.

**Životní cyklus:** Znovu se sestaví při notifikované změně layout.

<a id="symbol-bd7670b4171d4b3b"></a>

## `_DashboardLayoutEditorPageState.build.@builder:1.@onChanged:1`

**ID:** SYMBOL-bd7670b4171d4b3b. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:123–123`.

```dart
(next)
```

U anonymní funkce je zobrazen skutečný fragment její hlavičky; místo volání a vracený widget jsou popsány níže.

**Účel:** Předá novou transformaci karty do sdíleného store.

**Vstupy:** DashboardLayout next z onChanged řádků nebo přetažení.

**Výstup:** void přes unawaited(_store.saveLayout(next)).

**Postup a větve:** Jednokrokové zahájení saveLayout, jeho Future se nečeká.

**Vedlejší účinky:** Okamžitá paměť a pozdější zápis klíče layout.

**Chyby a hranice:** Chybu zápisu řeší pouze store logem; nedává dialog nebo tlačítko retry.

**Volající a souvislosti:** _CardsList.onChanged vytvořený builderem layout.

**Životní cyklus:** Další uživatelská změna může přijít před dokončením předchozího zápisu.

<a id="symbol-66de8f9044529411"></a>

## `_DashboardLayoutEditorPageState.build.@builder:2`

**ID:** SYMBOL-66de8f9044529411. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:131–141`.

```dart
(context, zapnuto, _)
```

U anonymní funkce je zobrazen skutečný fragment její hlavičky; místo volání a vracený widget jsou popsány níže.

**Účel:** Překreslí přepínač textových korekčních upozornění.

**Vstupy:** BuildContext, bool zapnuto a ignorovaný child _.

**Výstup:** SwitchListTile s key editor_upozorneni_korekce a aktuální hodnotou.

**Postup a větve:** Zobrazí lokalizovaný název/popisek a předá _setUpozorneniKorekce.

**Vedlejší účinky:** Připojí callback, žádné nové načtení preference.

**Chyby a hranice:** Není alarmovým vypínačem a hodnota notifieru nemusí dokazovat trvalý zápis.

**Volající a souvislosti:** `ValueListenableBuilder<bool>` nad UserSettingsService.upozorneniKorekceZapnuto.

**Životní cyklus:** Změna stejného notifieru v Nastavení se promítne do stejného ovladače.

<a id="symbol-5262dd3b9dd5ec4d"></a>

## `_DashboardLayoutEditorPageState.build.@builder:3`

**ID:** SYMBOL-5262dd3b9dd5ec4d. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:151–179`.

```dart
(context, slots, _)
```

U anonymní funkce je zobrazen skutečný fragment její hlavičky; místo volání a vracený widget jsou popsány níže.

**Účel:** Sestaví čtyři volby hodnot na Garmin kartě.

**Vstupy:** BuildContext, `List<String>` slots a ignorovaný child; seznam je od store délky 4.

**Výstup:** Column se čtyřmi ListTile/DropdownButton a jedenácti známými položkami.

**Postup a větve:** Iteruje i=0..3, popisek má i+1, value je slots[i], položky z GarminMetricKeys.all.

**Vedlejší účinky:** Vytvoří callback pro každou pozici, samo nečte hodinky.

**Chyby a hranice:** Nabídka volby nedokládá, že hodinky mají danou hodnotu; chybějící měření řeší karta.

**Volající a souvislosti:** `ValueListenableBuilder<List<String>>` nad _store.garminSlots.

**Životní cyklus:** Při změně slotů se sestaví z nového snapshotu čtyř klíčů.

<a id="symbol-4c71f50c7c1471ac"></a>

## `_DashboardLayoutEditorPageState.build.@builder:3.@onChanged:1`

**ID:** SYMBOL-4c71f50c7c1471ac. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:164–164`.

```dart
(v)
```

U anonymní funkce je zobrazen skutečný fragment její hlavičky; místo volání a vracený widget jsou popsány níže.

**Účel:** Přesměruje volbu konkrétního dropdownu na prohození slotů.

**Vstupy:** Nullable String v; uzavírá slots a konkrétní index i.

**Výstup:** void z _setSlot(slots,i,v).

**Postup a větve:** Bez další transformace předá hodnotu helperu.

**Vedlejší účinky:** Může zahájit místní save; null helper ignoruje.

**Chyby a hranice:** Sama closure nezajišťuje pořadí souběžných zápisů.

**Volající a souvislosti:** DropdownButton.onChanged v builderu čtyř pozic.

**Životní cyklus:** Uzavřený seznam patří aktuálnímu sestavení UI, nikoli živému čtení storage.

<a id="symbol-8ed3e944b116a655"></a>

## `_FixedTopInfo`

**ID:** SYMBOL-8ed3e944b116a655. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:188–223`.

```dart
class _FixedTopInfo extends StatelessWidget
```

**Účel:** Představuje informační kartu o nepřesouvatelné horní oblasti.

**Vstupy:** Povinná AppLocalizations l10n.

**Výstup:** StatelessWidget bez ovládání modelu.

**Postup a větve:** build použije předané překlady, ikonu zámku a texty Vždy nahoře.

**Vedlejší účinky:** Jen informační UI.

**Chyby a hranice:** Nezakládá ani nezaručuje viditelnost každého pevného datového widgetu.

**Volající a souvislosti:** Editor.build jako první položka.

**Životní cyklus:** Neobsahuje přepínač a nepodléhá pořadí deseti volitelných karet.

<a id="symbol-84079280f30a9158"></a>

## `_FixedTopInfo.new`

**ID:** SYMBOL-84079280f30a9158. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:189–189`.

```dart
const _FixedTopInfo({required this.l10n})
```

**Účel:** Uchová jazykové texty informačního bloku.

**Vstupy:** Povinné pojmenované this.l10n.

**Výstup:** Konstantně konstruovatelný _FixedTopInfo.

**Postup a větve:** Pouze inicializace final pole.

**Vedlejší účinky:** Žádná operace store nebo služby.

**Chyby a hranice:** Kontrakt neřeší dostupnost aktuálních měření.

**Volající a souvislosti:** DashboardLayoutEditorPageState.build.

**Životní cyklus:** Při novém sestavení editoru dostane aktuální lokalizace.

<a id="symbol-d76c79fdab38bd13"></a>

## `_FixedTopInfo.build`

**ID:** SYMBOL-d76c79fdab38bd13. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:193–222`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí vysvětlení pevných horních karet.

**Vstupy:** BuildContext a final l10n předané widgetu.

**Výstup:** AppCard s key t2a_edit_fixed_info, zámkem, nadpisem a textem.

**Postup a větve:** Row/Expanded/Column uspořádá dva texty s designovými tokeny.

**Vedlejší účinky:** Pouze sestavení UI.

**Chyby a hranice:** Text Vždy nahoře neznamená, že se datová větev musí vykreslit při chybě nebo bez podmínek.

**Volající a souvislosti:** Flutter build _FixedTopInfo.

**Životní cyklus:** Nemá callback, timer, vlastní notifikátor ani perzistenci.

<a id="symbol-8bb6c04328be0165"></a>

## `_CardsList`

**ID:** SYMBOL-8bb6c04328be0165. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:225–292`.

```dart
class _CardsList extends StatelessWidget
```

**Účel:** Představuje přerovnatelný seznam deseti konfigurovatelných karet.

**Vstupy:** Povinný DashboardLayout layout a `ValueChanged<DashboardLayout>` onChanged.

**Výstup:** StatelessWidget nad jedním snapshotem rozvržení.

**Postup a větve:** build přidá ruční drag handly a _cardTile pro každé id pořadí.

**Vedlejší účinky:** Nový model předá callbackem, sám nezapisuje storage.

**Chyby a hranice:** Neobsahuje pevné horní karty ani ovládání dávkových algoritmů.

**Volající a souvislosti:** Layout builder editoru.

**Životní cyklus:** Při další notifikaci vznikne nový widget s aktuálním modelem.

<a id="symbol-c3fda7807516fb18"></a>

## `_CardsList.new`

**ID:** SYMBOL-c3fda7807516fb18. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:226–226`.

```dart
const _CardsList({required this.layout, required this.onChanged})
```

**Účel:** Uchová model a callback seznamu karet.

**Vstupy:** Povinné this.layout a this.onChanged.

**Výstup:** Konstantně konstruovatelný _CardsList.

**Postup a větve:** Pouze přiřadí final reference bez kopie modelu.

**Vedlejší účinky:** Žádný save nebo notifikace.

**Chyby a hranice:** Nekontroluje callback ani invariant modelu za jeho typem.

**Volající a souvislosti:** Editorový builder rozvržení.

**Životní cyklus:** Widget nevlastní životní cyklus store.

<a id="symbol-692f244e6323ef9d"></a>

## `_CardsList.build`

**ID:** SYMBOL-692f244e6323ef9d. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:231–249`.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví seznam karet se správným přetažením.

**Vstupy:** BuildContext s lokalizacemi a aktuální layout.

**Výstup:** ReorderableListView uvnitř rodičovského ListView.

**Postup a větve:** shrinkWrap true, vlastní scroll vypnut, default handly vypnuté; každá položka z _cardTile; callback převádí index.

**Vedlejší účinky:** Instaluje ovládání pro přetažení a přepínače.

**Chyby a hranice:** Neobsahuje samotný asynchronní zápis; onChanged je odpovědnost rodiče.

**Volající a souvislosti:** Flutter build _CardsList.

**Životní cyklus:** Stabilní klíče položek vycházejí z id, ne z měnícího se indexu.

<a id="symbol-b7c8543093459200"></a>

## `_CardsList.build.@onReorderItem:1`

**ID:** SYMBOL-b7c8543093459200. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:241–243`.

```dart
(oldIndex, newIndex)
```

U anonymní funkce je zobrazen skutečný fragment její hlavičky; místo volání a vracený widget jsou popsány níže.

**Účel:** Převede Flutter index po odebrání na index modelu před odebráním.

**Vstupy:** int oldIndex a newIndex z onReorderItem.

**Výstup:** void; rodiči předá layout.move(oldIndex, adjusted).

**Postup a větve:** Pokud newIndex>oldIndex, přičte 1; jinak beze změny; move pak provede vlastní konverzi.

**Vedlejší účinky:** Volá onChanged, obvykle zahájí saveLayout.

**Chyby a hranice:** Bez adaptéru by pohyb dolů skončil o pozici dříve; přesná sémantika ověřena v primárním SDK zdroji.

**Volající a souvislosti:** ReorderableListView.onReorderItem ve _CardsList.build.

**Životní cyklus:** Nejde o starý onReorder kontrakt, přesto model zachovává jeho předodebírací sémantiku.

<a id="symbol-fc861993fefaa365"></a>

## `_CardsList._cardTile`

**ID:** SYMBOL-fc861993fefaa365. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:251–291`.

```dart
Widget _cardTile(
BuildContext context,
AppLocalizations l10n,
int index,
String id,
)
```

**Účel:** Vykreslí jeden přepínatelný a přesouvatelný řádek.

**Vstupy:** BuildContext, l10n, index pořadí a String id.

**Výstup:** Material/ListTile s drag handlem, titulkem, popiskem a Switch.

**Postup a větve:** Spočítá hidden a warns, sestaví vysvětlení, Switch.value=!hidden a změnu přes setHidden.

**Vedlejší účinky:** Vytvoří ovládání; skutečná změna jde přes onChanged.

**Chyby a hranice:** Varovný popisek vyjadřuje schopnost karty, nikoli aktuálně existující varování; callback používá model snapshot.

**Volající a souvislosti:** _CardsList.build pro každé id v layout.order.

**Životní cyklus:** Handle má 48×48 a sémantický popisek; přístupnost nebyla ověřena na zařízení.

<a id="symbol-00671d503f6f5b86"></a>

## `_CardsList._cardTile.@onChanged:1`

**ID:** SYMBOL-00671d503f6f5b86. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:287–287`.

```dart
(show)
```

U anonymní funkce je zobrazen skutečný fragment její hlavičky; místo volání a vracený widget jsou popsány níže.

**Účel:** Převede zapnutí přepínače řádku na opačnou volbu skrytí.

**Vstupy:** bool show a uzavřené layout/id.

**Výstup:** void; nový model předán onChanged.

**Postup a větve:** Volá layout.setHidden(id,hide:!show); true tedy zobrazuje, false skrývá.

**Vedlejší účinky:** Přes rodičovský callback může změnit paměť a storage.

**Chyby a hranice:** Samotná změna nečeká na disk; fixed id by model odmítl.

**Volající a souvislosti:** Switch.onChanged v _cardTile.

**Životní cyklus:** Callback není samostatně uložený algoritmus a znovu vzniká při sestavení řádku.

<a id="symbol-e0866a090ff22b92"></a>

## `DashboardHiddenFooter`

**ID:** SYMBOL-e0866a090ff22b92. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:294–322`.

```dart
class DashboardHiddenFooter extends StatelessWidget
```

**Účel:** Představuje návratovou akci pro skryté karty na Přehledu.

**Vstupy:** Povinné int count a VoidCallback onEdit, nepovinný key.

**Výstup:** StatelessWidget patičky nebo prázdný widget.

**Postup a větve:** build rozhoduje podle count>0 a zpřístupní textové tlačítko.

**Vedlejší účinky:** Klik deleguje na předanou akci; sám nemění hidden.

**Chyby a hranice:** Počet není počet chybějících datových karet a může zahrnovat viditelné varovné karty.

**Volající a souvislosti:** _DashboardContent s layout.hiddenCount.

**Životní cyklus:** Patička mizí při nulovém počtu; neřídí vlastní refresh.

<a id="symbol-ec4623b6ad18e304"></a>

## `DashboardHiddenFooter.new`

**ID:** SYMBOL-ec4623b6ad18e304. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:296–300`.

```dart
const DashboardHiddenFooter({
super.key,
required this.count,
required this.onEdit,
})
```

**Účel:** Zkonstruuje patičku s počtem a akcí editoru.

**Vstupy:** super.key, povinné count a onEdit.

**Výstup:** Konstantně konstruovatelný DashboardHiddenFooter.

**Postup a větve:** Uchová final pole bez kontroly znaménka count.

**Vedlejší účinky:** Žádný callback se při konstrukci nespustí.

**Chyby a hranice:** Záporný count později build skryje stejně jako nulu.

**Volající a souvislosti:** _DashboardContent a izolované testy patičky.

**Životní cyklus:** Vlastníkem navigace je předaný onEdit.

<a id="symbol-d502a5d9b2b01bd6"></a>

## `DashboardHiddenFooter.build`

**ID:** SYMBOL-d502a5d9b2b01bd6. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:305–321`.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí skrytý počet a dostupnou akci Upravit.

**Vstupy:** BuildContext, count a onEdit widgetu.

**Výstup:** Při count<=0 SizedBox.shrink, jinak Padding/Center/TextButton.icon.

**Postup a větve:** Získá překlad t2aDashFooterHidden(count), nastaví key t2a_dash_hidden_footer a deleguje onPressed.

**Vedlejší účinky:** Pouze klik spouští onEdit; build sám neotevře editor.

**Chyby a hranice:** Při kladném count vyžaduje lokalizace; čítač neověřuje skutečná data všech karet.

**Volající a souvislosti:** Flutter build DashboardHiddenFooter.

**Životní cyklus:** Odvozeno od předaného modelu, bez časovače a čtení úložiště.

<a id="symbol-bc86c47b3fa092bd"></a>

## `DashboardHiddenWarningNote`

**ID:** SYMBOL-bc86c47b3fa092bd. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:324–348`.

```dart
class DashboardHiddenWarningNote extends StatelessWidget
```

**Účel:** Představuje vysvětlení, proč je skrytá karta přesto viditelná.

**Vstupy:** Pouze nepovinný Widget key.

**Výstup:** StatelessWidget s lokalizovanou poznámkou a ikonou.

**Postup a větve:** build vytváří informační řádek bez akcí.

**Vedlejší účinky:** Bez změny nastavení a klinických vstupů.

**Chyby a hranice:** Sama poznámka nezjišťuje varování; musí ji vložit správný caller.

**Volající a souvislosti:** Varovné větve IOB/náplně/senzoru/zásob v Přehledu.

**Životní cyklus:** Je vidět jen tam, kam ji datová karta vloží.

<a id="symbol-469f1ee5e610d2cc"></a>

## `DashboardHiddenWarningNote.new`

**ID:** SYMBOL-469f1ee5e610d2cc. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:326–326`.

```dart
const DashboardHiddenWarningNote({super.key})
```

**Účel:** Zkonstruuje informační poznámku o dočasném zobrazení.

**Vstupy:** Nepovinné super.key, žádné varovné měření.

**Výstup:** Konstantně konstruovatelný DashboardHiddenWarningNote.

**Postup a větve:** Jen předá klíč předkovi.

**Vedlejší účinky:** Bez callbacku nebo stavu.

**Chyby a hranice:** Nevyhodnotí práh, životnost nebo úplnost dávky.

**Volající a souvislosti:** Varovné datové widgety Přehledu.

**Životní cyklus:** Nemá vlastní životní cyklus načítání.

<a id="symbol-9a3f681297938b59"></a>

## `DashboardHiddenWarningNote.build`

**ID:** SYMBOL-9a3f681297938b59. **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_layout_editor_page.dart:328–347`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí text vysvětlující dočasně zobrazenou skrytou kartu.

**Vstupy:** BuildContext s AppLocalizations.

**Výstup:** Padding/Row s ikonou a textem t2aDashHiddenShownWarning, key t2a_dash_hidden_warning_note.

**Postup a větve:** Získá lokalizace a sestaví text v Expanded s designovým stylem.

**Vedlejší účinky:** Pouze UI; nic neukládá nebo neopakuje.

**Chyby a hranice:** Při chybějícím lokalizačním kontextu ! selže; skutečný důvod varování zůstává v okolní kartě.

**Volající a souvislosti:** Flutter build DashboardHiddenWarningNote.

**Životní cyklus:** Poznámka nezruší hidden a nezmění patičkové počítadlo.

## Pole a konstanty bez nových funkcí

- `final DashboardLayoutStore? store;` — Nepovinná injekce pro widget; null vybírá singleton, existující State si vybranou instanci drží. Zdrojový řádek 55; FIELD-DASHBOARD-LAYOUT-29.
- `late final DashboardLayoutStore _store` — Jednou vybraná služba ze widget.store nebo singleton; není automaticky vyměněna při změně widget.store. Zdrojový řádek 63; FIELD-DASHBOARD-LAYOUT-30.
- `final AppLocalizations l10n;` — Překlady informačního bloku; bez samostatných uživatelských voleb. Zdrojový řádek 190; FIELD-DASHBOARD-LAYOUT-31.
- `final DashboardLayout layout;` — Snapshot modelu pro toto sestavení seznamu a jeho closure callbacky. Zdrojový řádek 227; FIELD-DASHBOARD-LAYOUT-32.
- `final ValueChanged<DashboardLayout> onChanged;` — Delegace nového modelu rodiči; seznam sám nemá úložiště. Zdrojový řádek 228; FIELD-DASHBOARD-LAYOUT-33.
- `final int count;` — Počet hidden; nula a záporné číslo patičku skryjí, kladné mohou zahrnovat viditelné varovné karty. Zdrojový řádek 301; FIELD-DASHBOARD-LAYOUT-34.
- `final VoidCallback onEdit;` — Akce tlačítka Upravit předaná rodičem; nevolá se během build. Zdrojový řádek 302; FIELD-DASHBOARD-LAYOUT-35.
