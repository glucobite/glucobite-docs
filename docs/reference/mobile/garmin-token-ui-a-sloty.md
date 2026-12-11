# Garmin: kompatibilní token UI a sloty Přehledu

[Tok nastavení a zobrazení](../../technika/garmin-token-ui-a-sloty.md) · [Reference](../README.md) · [Telefonní služba tokenu](garmin-token-telefon.md)

Tato reference vysvětluje 35 vlastních jednotek dvou souborů: zachované kompatibilní obrazovky `GarminCIQSettingsPage` a čtyřslotové karty `GarminCiqDashboardCard`. Zdroje byly přečteny 5. listopadu 2026. Skutečný token, účet ani data hodinek se při této práci nečetly. Příklady jsou **NOT_EXECUTED**; nebyla spuštěna aplikace, síť, úložiště ani zařízení.

Běžné připojení hodinek dnes začíná [párováním kódem](../../uzivatel/garmin-parovani.md). Zde popsaná route `/garmin-ciq` je zachovaná pro kompatibilitu; její staré pokyny k úpravě zdrojáku widgetu nejsou novým návodem pro současné párování. Datový tok a místní platnost kopie jsou samostatně popsány ve [službě tokenu](../../technika/garmin-token-telefon.md).

Barevný helper `GarminCiqDashboardCard._valueColor` má [dříve přijatou vlastní kartu](cgm-prehled-helpery.md). Ve zdroji po vydaném APK 1.44.0+58 (P5, světlý režim) má signaturu `static Color _valueColor(BuildContext context, String key, num v)` a barvy bere ze `SemanticColors` a z tématu; hranice metrik se nezměnily. Níže zůstává kontextem kompozitu a callerů; nepřičítá se jako nový význam. Pravidla [stáří modelu](../../technika/garmin-hc-modely.md) a [barevné prezentace](../../medicina/zobrazeni-prehledu.md) nejsou nová klinická schválení.

## Pole a typy

Final pole ukládají reference; například předaný seznam slotů se v konstruktoru nekopíruje. Sanitizace nastává až v buildu. `Key? key` je volitelný zděděný parametr všech tří widgetových konstruktorů. `GarminSlotView` má dvě povinná pole a nullable poznámku.

| Vlastník a pole | Typ | Výchozí stav / povinnost |
| --- | --- | --- |
| `_GarminCIQSettingsPageState._tokenService` | `GarminTokenService` | GetIt singleton lookup; final |
| `_GarminCIQSettingsPageState._isGenerating` | `bool` | false |
| `_GarminCIQSettingsPageState._token` | `String?` | null |
| `_GarminCIQSettingsPageState._expiry` | `DateTime?` | null |
| `_GarminCIQSettingsPageState._daysLeft` | `int?` | null |
| `GarminSlotView.value` | `String` | required, final |
| `GarminSlotView.note` | `String?` | null, final |
| `GarminSlotView.missing` | `bool` | required, final |
| `GarminCiqDashboardCard.data` | `GarminCIQData` | required, final |
| `GarminCiqDashboardCard.paused` | `bool` | false, final |
| `GarminCiqDashboardCard.slots` | `List<String>` | GarminMetricKeys.defaultSlots, final reference |
| `GarminCiqDashboardCard.now` | `DateTime Function()?` | null, final |
| `GarminCiqDashboardCard.onLongPress` | `VoidCallback?` | null, final |
| `GarminCiqDashboardCard._red` | `Color` | static const `SemanticColors.garminHigh` (0xFFE24B4A); dřívější `_cream` a `_grey` nahradily barvy tématu `context.gb.text` a `context.gb.text3` |
| `_GarminSlot.label` | `String` | required, final |
| `_GarminSlot.value` | `String` | required, final |
| `_GarminSlot.color` | `Color` | required, final |
| `_GarminSlot.note` | `String?` | null, final |

Dvě samostatné konstanty jsou `int kGarminStaleMinutes = 15` a `int kGarminMetricLagMinutes = GarminCIQData.metricAgeThresholdMinutes`, tedy v přečteném modelu 5. Nejsou to samostatné vykonávané funkce. Příznak červené hlavičky a poznámka starší metriky mají rozdílné podmínky.

## Mapa jednotek

- [`GarminCIQSettingsPage`](#symbol-91e9cff79725eeed)
- [`GarminCIQSettingsPage.new`](#symbol-86e6721438b25a29)
- [`GarminCIQSettingsPage.createState`](#symbol-01bbfd927f82e17b)
- [`_GarminCIQSettingsPageState`](#symbol-3e852e071034da8c)
- [`_GarminCIQSettingsPageState.initState`](#symbol-fb6cb3e081bb934f)
- [`_GarminCIQSettingsPageState._loadState`](#symbol-f4084019f05624c7)
- [`_GarminCIQSettingsPageState._loadState.@setState:1`](#symbol-88197519bde027e2)
- [`_GarminCIQSettingsPageState._generate`](#symbol-9c1f0b241a4ff9b6)
- [`_GarminCIQSettingsPageState._generate.@setState:1`](#symbol-8f75fa4449beff6e)
- [`_GarminCIQSettingsPageState._generate.@setState:2`](#symbol-8306214dc0ff053a)
- [`_GarminCIQSettingsPageState._showSuccessDialog`](#symbol-14098a96a0dee532)
- [`_GarminCIQSettingsPageState._showSuccessDialog.@builder:1`](#symbol-d34d1255c9b0c619)
- [`_GarminCIQSettingsPageState._showSuccessDialog.@builder:1.@onPressed:1`](#symbol-b3fedb92a9c1ff1d)
- [`_GarminCIQSettingsPageState._showSuccessDialog.@builder:1.@onPressed:2`](#symbol-3bdc4ad2909b769f)
- [`_GarminCIQSettingsPageState.build`](#symbol-537150959a39e5a9)
- [`_GarminCIQSettingsPageState.build.@onPressed:1`](#symbol-1b824f91797dc327)
- [`_GarminCIQSettingsPageState._step`](#symbol-b336ea7016bf345e)
- [`garminDurationText`](#symbol-e85f5997237eefe7)
- [`garminMetricLabel`](#symbol-f9760520787a3386)
- [`garminMetricEmoji`](#symbol-1316e06dbedb0c52)
- [`garminStressZone`](#symbol-eced2516622d192d)
- [`garminMetricValueText`](#symbol-1f80f06bbe52402e)
- [`garminMetricValueText.whole`](#symbol-0f74ecafe27d516d)
- [`garminMetricValueText.oneDecimal`](#symbol-4745f3c9a76a14c2)
- [`GarminSlotView`](#symbol-0db882ebca60f9cd)
- [`GarminSlotView.new`](#symbol-5eaed3ea4eeb1d17)
- [`_sameDay`](#symbol-4359cf45da005fcc)
- [`garminSlotView`](#symbol-8eca0ff5cc94a765)
- [`GarminCiqDashboardCard`](#symbol-384b0dc69ea7953c)
- [`GarminCiqDashboardCard.new`](#symbol-c1c5cbba2241f5ea)
- [`GarminCiqDashboardCard.build`](#symbol-05ceb6b83471c9bd)
- [`GarminCiqDashboardCard.build.slot`](#symbol-7ddd1adb3eaddf9b)
- [`_GarminSlot`](#symbol-386b629ec108eefe)
- [`_GarminSlot.new`](#symbol-6429b61772408f62)
- [`_GarminSlot.build`](#symbol-e0c1369cef4d1f7c)

<a id="symbol-91e9cff79725eeed"></a>

## `GarminCIQSettingsPage`

**Identita:** `SYMBOL-91e9cff79725eeed`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:9–14`.

**Deklarace:** `class GarminCIQSettingsPage extends StatefulWidget`

**Vstupy a typy.** Volitelný zděděný `Key?` key.

**Účel.** Zachovává kompatibilní obrazovku telefonní kopie CIQ tokenu.

**Průběh.** StatefulWidget vytváří vlastní State; route /garmin-ciq zůstává v routeru, běžný rozcestník Zdraví už nabízí /garmin-pair.

**Výsledek.** `Widget`; jeho konstrukce není vydání ani přenos tokenu.

**Vedlejší účinky.** Sama deklarace nemá IO; State později používá registrovanou službu.

**Chyby a omezení.** Návody na úpravu widgetového zdrojáku patří do této starší větve a nejsou současným párovacím postupem.

**Souběh a životní cyklus.** Vlastní životní cyklus zajišťuje State, nikoli samotný widget.

**Návaznosti.** Router vytváří const `GarminCIQSettingsPage` pro kompatibilní cestu.

**Ruční příklad GAR35-01 — NOT_EXECUTED.** Existence route neznamená viditelnou položku Garmin Connect IQ v dnešním menu.

Kompozitní deklarace je vysvětlena poli výše a vlastními členskými kartami níže. Celé opakované tělo třídy je uchováno v pracovní zdrojové evidenci; zde se neopisuje podruhé.

<a id="symbol-86e6721438b25a29"></a>

## `GarminCIQSettingsPage.new`

**Identita:** `SYMBOL-86e6721438b25a29`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:10–10`.

**Deklarace:** `const GarminCIQSettingsPage({super.key});`

**Vstupy a typy.** Volitelný `Key?` key se předá StatefulWidget.

**Účel.** Umožní vytvořit kompatibilní stránku.

**Průběh.** Nemá vlastní konstruktorové tělo ani další povinné parametry.

**Výsledek.** Instance `GarminCIQSettingsPage`.

**Vedlejší účinky.** Žádná síť ani storage v tomto konstruktoru.

**Chyby a omezení.** Nevkládá token, účet nebo injektovanou službu parametrem.

**Souběh a životní cyklus.** Const konstrukce sama nesdílí State mezi různými vloženími.

**Návaznosti.** Routerův builder.

**Ruční příklad GAR35-02 — NOT_EXECUTED.** Vynechání key nevyplní token; načítání patří až do State.

Doslovný výřez jednotky:

```dart
  const GarminCIQSettingsPage({super.key});
```

<a id="symbol-01bbfd927f82e17b"></a>

## `GarminCIQSettingsPage.createState`

**Identita:** `SYMBOL-01bbfd927f82e17b`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:13–13`.

**Deklarace:** `State<GarminCIQSettingsPage> createState() => _GarminCIQSettingsPageState();`

**Vstupy a typy.** Bez argumentů.

**Účel.** Vytvoří konkrétní stav stránky.

**Průběh.** Zkonstruuje _GarminCIQSettingsPageState; jeho field initializer hned hledá `GarminTokenService` přes GetIt.

**Výsledek.** Nový `State<GarminCIQSettingsPage>`.

**Vedlejší účinky.** Lookup služby při konstrukci stavu.

**Chyby a omezení.** Chybějící registrace může selhat už při vzniku State, před initState a načítáním; není zde fallback.

**Souběh a životní cyklus.** Neuchovává sdílenou instanci State.

**Návaznosti.** Flutter při vložení widgetu.

**Ruční příklad GAR35-03 — NOT_EXECUTED.** Neregistrovaná služba není totéž co načtený null token.

Doslovný výřez jednotky:

```dart
  State<GarminCIQSettingsPage> createState() => _GarminCIQSettingsPageState();
```

<a id="symbol-3e852e071034da8c"></a>

## `_GarminCIQSettingsPageState`

**Identita:** `SYMBOL-3e852e071034da8c`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:16–282`.

**Deklarace:** `class _GarminCIQSettingsPageState extends State<GarminCIQSettingsPage>`

**Vstupy a typy.** Pět polí: služba, isGenerating=false a nullable token/expiry/daysLeft.

**Účel.** Drží lokální načtený stav a ovládá starší tokenovou obrazovku.

**Průběh.** Inicializace spouští _loadState; generování mění busy příznak, načte kopii a otevírá dialog. Žádný vlastní dispose, timer nebo listener storage zde není.

**Výsledek.** Stav pro build a dialogy.

**Vedlejší účinky.** Delegovaná služba může číst/zapisovat secure storage a síť; UI navíc zapisuje do schránky.

**Chyby a omezení.** Lokální hodnoty nejsou atomický snapshot ani serverové ověření tokenu. Změna jiné instance služby se sem sama nereflektuje.

**Souběh a životní cyklus.** Chybí generation/request-order guard; mounted chrání jen některé body po await.

**Návaznosti.** Vytváří jej createState; singleton se registruje v injection.dart.

**Ruční příklad GAR35-04 — NOT_EXECUTED.** Po vnější obnově tokenu může tato otevřená stránka stále zobrazovat dřívější lokální údaje.

Kompozitní deklarace je vysvětlena poli výše a vlastními členskými kartami níže. Celé opakované tělo třídy je uchováno v pracovní zdrojové evidenci; zde se neopisuje podruhé.

<a id="symbol-fb6cb3e081bb934f"></a>

## `_GarminCIQSettingsPageState.initState`

**Identita:** `SYMBOL-fb6cb3e081bb934f`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:24–27`.

**Deklarace:** `void initState()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Při prvním vložení zahájí načtení.

**Průběh.** Zavolá super.initState a _loadState bez await nebo catch.

**Výsledek.** `void`; nevrací dokončení načtení.

**Vedlejší účinky.** Zahájení čtení přes službu.

**Chyby a omezení.** Nenastavuje zvláštní loading flag; první build proto pracuje s null hodnotami. Asynchronní chybu tímto tělem nezachytí.

**Souběh a životní cyklus.** Jednorázový lifecycle hook; neplánuje periodické obnovení.

**Návaznosti.** Flutter.

**Ruční příklad GAR35-05 — NOT_EXECUTED.** První šedý stav bez tokenu může být jen stav před dokončením čtení.

Doslovný výřez jednotky:

```dart
  void initState() {
    super.initState();
    _loadState();
  }
```

<a id="symbol-f4084019f05624c7"></a>

## `_GarminCIQSettingsPageState._loadState`

**Identita:** `SYMBOL-f4084019f05624c7`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:29–40`.

**Deklarace:** `Future<void> _loadState()`

**Vstupy a typy.** Bez argumentů; používá uložený `GarminTokenService`.

**Účel.** Načte tři lokální údaje pro zobrazení.

**Průběh.** Sekvenčně await getToken, getExpiry a getDaysUntilExpiry; pak při mounted v jednom setState přiřadí výsledky. Služba přitom pro dny znovu čte datum.

**Výsledek.** `Future<void>`; při unmounted se pole nepřiřadí.

**Vedlejší účinky.** Čtení úložiště přes službu a případný starší migrační kontext.

**Chyby a omezení.** Není vlastní catch, konzistence token/datum/dny ani potvrzení serverové platnosti. Službové null může znamenat absenci nebo zachycenou chybu čtení.

**Souběh a životní cyklus.** Snapshot je složen ze tří čekání; překryv načítání nemá pořadový guard.

**Návaznosti.** initState a úspěšná _generate.

**Ruční příklad GAR35-06 — NOT_EXECUTED.** Mezi čtením expiry a dnů se může změnit úložiště; dvojice nemusí patřit ke stejnému okamžiku.

Doslovný výřez jednotky:

```dart
  Future<void> _loadState() async {
    final token = await _tokenService.getToken();
    final expiry = await _tokenService.getExpiry();
    final days = await _tokenService.getDaysUntilExpiry();
    if (mounted) {
      setState(() {
        _token = token;
        _expiry = expiry;
        _daysLeft = days;
      });
    }
  }
```

<a id="symbol-88197519bde027e2"></a>

## `_GarminCIQSettingsPageState._loadState.@setState:1`

**Identita:** `SYMBOL-88197519bde027e2`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:34–38`.

**Deklarace:** `() { _token = token; _expiry = expiry; _daysLeft = days; }`

**Typ callbacku v této vazbě:** `VoidCallback = void Function()`.

**Vstupy a typy.** Uzavírá `String?` token, `DateTime?` expiry a `int?` days. Typ `VoidCallback`.

**Účel.** Převezme právě načtené lokální údaje.

**Průběh.** Přiřadí všechna tři pole uvnitř synchronního setState.

**Výsledek.** `void`.

**Vedlejší účinky.** Změna State a vyžádání dalšího buildu.

**Chyby a omezení.** Žádná validace prázdného tokenu nebo vzájemného souladu. Mounted testuje rodič.

**Souběh a životní cyklus.** Sama nemá async krok; zachycené výsledky mohou být ze staršího překryvu.

**Návaznosti.** _loadState po třech await.

**Ruční příklad GAR35-07 — NOT_EXECUTED.** Null datum zůstane null a nenahradí se nulou dnů.

Doslovný výřez jednotky:

```dart
      setState(() {
        _token = token;
        _expiry = expiry;
        _daysLeft = days;
      });
```

<a id="symbol-9c1f0b241a4ff9b6"></a>

## `_GarminCIQSettingsPageState._generate`

**Identita:** `SYMBOL-9c1f0b241a4ff9b6`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:42–57`.

**Deklarace:** `Future<void> _generate()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Vyžádá nový token a promítne telefonní kopii do UI.

**Průběh.** Nejdřív busy=true. V try await generateNewToken; při nenull výsledku a mounted await _loadState a zavolá dialog s původním výsledkem. Při null a mounted ukáže chybu. Finally při mounted resetuje busy.

**Výsledek.** `Future<void>`; null token vede k chybové snackbar větvi.

**Vedlejší účinky.** Delegovaná síť/storage, setState a dialog/snackbar.

**Chyby a omezení.** Nemá catch. Po awaited _loadState chybí nový mounted guard před dialogem. Null nemusí znamenat nulové serverové či částečné lokální účinky.

**Souběh a životní cyklus.** Tlačítko během busy zakáže build, metoda sama ale nemá vstupní in-flight guard ani account generation.

**Návaznosti.** FilledButton onPressed přímo předá tear-off _generate; Flutter callback má `void` kontrakt, Future zde UI neawaituje.

**Ruční příklad GAR35-08 — NOT_EXECUTED.** Unmount během _loadState může nastat po prvním mounted testu, před pokusem otevřít dialog.

Doslovný výřez jednotky:

```dart
  Future<void> _generate() async {
    setState(() => _isGenerating = true);
    try {
      final token = await _tokenService.generateNewToken();
      if (token != null && mounted) {
        await _loadState();
        _showSuccessDialog(token);
      } else if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('Chyba generovani tokenu')),
        );
      }
    } finally {
      if (mounted) setState(() => _isGenerating = false);
    }
  }
```

<a id="symbol-8f75fa4449beff6e"></a>

## `_GarminCIQSettingsPageState._generate.@setState:1`

**Identita:** `SYMBOL-8f75fa4449beff6e`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:43–43`.

**Deklarace:** `() => _isGenerating = true`

**Typ callbacku v této vazbě:** `VoidCallback = void Function()`.

**Vstupy a typy.** Typ `VoidCallback`; bez parametrů.

**Účel.** Zapne místní indikaci generování.

**Průběh.** Synchronně nastaví _isGenerating=true.

**Výsledek.** `void` v setState kontextu; výsledek assignmentu se nevyužívá.

**Vedlejší účinky.** Vyžádá build s vypnutým tlačítkem a spinnerem.

**Chyby a omezení.** Nezískává zámek služby ani nevytváří request ID.

**Souběh a životní cyklus.** Je před try/finally; sama nemá mounted check.

**Návaznosti.** Začátek _generate.

**Ruční příklad GAR35-09 — NOT_EXECUTED.** Dvě přímá volání metody nejsou blokována jen tímto příznakem.

Doslovný výřez jednotky:

```dart
    setState(() => _isGenerating = true);
```

<a id="symbol-8306214dc0ff053a"></a>

## `_GarminCIQSettingsPageState._generate.@setState:2`

**Identita:** `SYMBOL-8306214dc0ff053a`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:55–55`.

**Deklarace:** `() => _isGenerating = false`

**Typ callbacku v této vazbě:** `VoidCallback = void Function()`.

**Vstupy a typy.** Typ `VoidCallback`; bez parametrů.

**Účel.** Ukončí místní busy indikaci.

**Průběh.** Nastaví false; rodič ji spouští ve finally pouze při mounted.

**Výsledek.** `void` v callback kontextu.

**Vedlejší účinky.** Umožní další stisk při příštím buildu.

**Chyby a omezení.** Nerozlišuje úspěch, null ani výjimku.

**Souběh a životní cyklus.** Při více souběžných voláních první finally může vypnout indikaci i pro další běžící požadavek.

**Návaznosti.** Finally _generate.

**Ruční příklad GAR35-10 — NOT_EXECUTED.** False po chybě není potvrzení úspěšného vytvoření tokenu.

Doslovný výřez jednotky:

```dart
      if (mounted) setState(() => _isGenerating = false);
```

<a id="symbol-14098a96a0dee532"></a>

## `_GarminCIQSettingsPageState._showSuccessDialog`

**Identita:** `SYMBOL-14098a96a0dee532`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:59–108`.

**Deklarace:** `void _showSuccessDialog(String token)`

**Vstupy a typy.** `String` token je argument vrácený generováním, nikoli automaticky znovu přečtené pole.

**Účel.** Otevře starší dialog s tokenem.

**Průběh.** Zavolá showDialog s builderem; jeho Future nevrací ani neawaituje.

**Výsledek.** `void`, nikoli potvrzení zavření nebo použití tokenu.

**Vedlejší účinky.** Otevření modálního dialogu.

**Chyby a omezení.** Nemá vlastní mounted guard ani ověření platnosti tokenu; text 365 dní je pevný text dialogu.

**Souběh a životní cyklus.** Dialog může přežít změnu lokálních polí; uzavírá vlastní argument token.

**Návaznosti.** Úspěšná větev _generate po _loadState.

**Ruční příklad GAR35-11 — NOT_EXECUTED.** Argument tokenu může být jiný než pole po souběžném načtení; dialog zobrazuje argument.

Doslovný výřez jednotky:

```dart
  void _showSuccessDialog(String token) {
    showDialog(
      context: context,
      builder: (ctx) => AlertDialog(
        title: const Text('Token vygenerovan'),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            const Text(
              'Zkopiruj token a vloz do GlucoBiteWidgetApp.mc.\n'
              'Platnost: 365 dni.',
              style: TextStyle(fontSize: 13),
            ),
            const SizedBox(height: 12),
            Container(
              padding: const EdgeInsets.all(8),
              decoration: BoxDecoration(
                color: Theme.of(ctx).colorScheme.surfaceContainerHighest,
                borderRadius: BorderRadius.circular(8),
              ),
              child: Row(children: [
                Expanded(
                  child: SelectableText(
                    token,
                    style: const TextStyle(fontFamily: 'monospace', fontSize: 9),
                    maxLines: 4,
                  ),
                ),
                IconButton(
                  icon: const Icon(Icons.copy, size: 18),
                  onPressed: () {
                    Clipboard.setData(ClipboardData(text: token));
                    ScaffoldMessenger.of(context).showSnackBar(
                      const SnackBar(content: Text('Token zkopirovan!')),
                    );
                  },
                ),
              ],),
            ),
          ],
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(ctx),
            child: const Text('Zavrit'),
          ),
        ],
      ),
    );
  }
```

<a id="symbol-d34d1255c9b0c619"></a>

## `_GarminCIQSettingsPageState._showSuccessDialog.@builder:1`

**Identita:** `SYMBOL-d34d1255c9b0c619`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:62–106`.

**Deklarace:** `(ctx) => AlertDialog(...)`

**Typ callbacku v této vazbě:** `Widget Function(BuildContext ctx)`.

**Vstupy a typy.** `Widget Function(BuildContext ctx)`; uzavírá `String` token a State context.

**Účel.** Sestaví obsah modálního dialogu.

**Průběh.** Zobrazí pevné starší instrukce a SelectableText plného tokenu, kopírovací a zavírací tlačítko. Vzhled plochy bere z Theme.of(ctx).

**Výsledek.** AlertDialog jako `Widget`.

**Vedlejší účinky.** Samotný builder pouze vytváří UI; akce vykonají callbacky.

**Chyby a omezení.** Text o úpravě zdrojového souboru není doporučený současný postup párování. Nevytváří token ani jej neposílá hodinkám.

**Souběh a životní cyklus.** Argument je zachycený; není listener aktuální storage.

**Návaznosti.** showDialog v _showSuccessDialog.

**Ruční příklad GAR35-12 — NOT_EXECUTED.** Obnovení State tokenu samo nepřepíše již předaný argument v této closure.

Doslovný výřez jednotky:

```dart
      builder: (ctx) => AlertDialog(
        title: const Text('Token vygenerovan'),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            const Text(
              'Zkopiruj token a vloz do GlucoBiteWidgetApp.mc.\n'
              'Platnost: 365 dni.',
              style: TextStyle(fontSize: 13),
            ),
            const SizedBox(height: 12),
            Container(
              padding: const EdgeInsets.all(8),
              decoration: BoxDecoration(
                color: Theme.of(ctx).colorScheme.surfaceContainerHighest,
                borderRadius: BorderRadius.circular(8),
              ),
              child: Row(children: [
                Expanded(
                  child: SelectableText(
                    token,
                    style: const TextStyle(fontFamily: 'monospace', fontSize: 9),
                    maxLines: 4,
                  ),
                ),
                IconButton(
                  icon: const Icon(Icons.copy, size: 18),
                  onPressed: () {
                    Clipboard.setData(ClipboardData(text: token));
                    ScaffoldMessenger.of(context).showSnackBar(
                      const SnackBar(content: Text('Token zkopirovan!')),
                    );
                  },
                ),
              ],),
            ),
          ],
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(ctx),
            child: const Text('Zavrit'),
          ),
        ],
      ),
```

<a id="symbol-b3fedb92a9c1ff1d"></a>

## `_GarminCIQSettingsPageState._showSuccessDialog.@builder:1.@onPressed:1`

**Identita:** `SYMBOL-b3fedb92a9c1ff1d`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:89–94`.

**Deklarace:** `() { Clipboard.setData(ClipboardData(text: token)); ... }`

**Typ callbacku v této vazbě:** `VoidCallback = void Function()`.

**Vstupy a typy.** `VoidCallback`, uzavírá dialogový `String` token.

**Účel.** Zahájí kopírování celého dialogového tokenu.

**Průběh.** Volá Clipboard.setData bez await a hned ukáže snackbar přes vnější State context.

**Výsledek.** `void`; neposkytuje potvrzení systémového zápisu.

**Vedlejší účinky.** Požadavek na schránku a snackbar.

**Chyby a omezení.** Nemá catch, kontrolu úspěchu nebo clear schránky. Text „zkopírován“ předbíhá dokončení Future.

**Souběh a životní cyklus.** Neserializuje opakované kopírování; vnější context nemá nový mounted guard.

**Návaznosti.** Kopírovací tlačítko dialogu.

**Ruční příklad GAR35-13 — NOT_EXECUTED.** Ihned zobrazený snackbar není důkaz vložení tokenu do hodinek.

Doslovný výřez jednotky:

```dart
                  onPressed: () {
                    Clipboard.setData(ClipboardData(text: token));
                    ScaffoldMessenger.of(context).showSnackBar(
                      const SnackBar(content: Text('Token zkopirovan!')),
                    );
                  },
```

<a id="symbol-3bdc4ad2909b769f"></a>

## `_GarminCIQSettingsPageState._showSuccessDialog.@builder:1.@onPressed:2`

**Identita:** `SYMBOL-3bdc4ad2909b769f`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:102–102`.

**Deklarace:** `() => Navigator.pop(ctx)`

**Typ callbacku v této vazbě:** `VoidCallback = void Function()`.

**Vstupy a typy.** `VoidCallback` s dialogovým `BuildContext` ctx.

**Účel.** Zavře dialogovou route.

**Průběh.** Zavolá Navigator.pop s ctx.

**Výsledek.** `void` v callback kontextu.

**Vedlejší účinky.** Pokus o zavření modální route.

**Chyby a omezení.** Nevydává ani neodvolává token a nepotvrzuje úspěšné párování.

**Souběh a životní cyklus.** Bez async čekání nebo storage úklidu.

**Návaznosti.** Tlačítko Zavřít v dialogu.

**Ruční příklad GAR35-14 — NOT_EXECUTED.** Zavření dialogu token v telefonu nemaže.

Doslovný výřez jednotky:

```dart
            onPressed: () => Navigator.pop(ctx),
```

<a id="symbol-537150959a39e5a9"></a>

## `_GarminCIQSettingsPageState.build`

**Identita:** `SYMBOL-537150959a39e5a9`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:111–259`.

**Deklarace:** `Widget build(BuildContext context)`

**Vstupy a typy.** `BuildContext` a lokální nullable token/expiry/daysLeft plus busy flag.

**Účel.** Zobrazí stav starší telefonní kopie a dvě kopírovací cesty.

**Průběh.** Pořadí barev (z tématu `context.gb`): token null `text3` (šedá); známé dny<=0 `bad` (červená); známé dny<=30 `warn` (oranžová); jinak `good` (zelená). Datum ukazuje prvních 10 znaků, náhled tokenu nejvýše 20 znaků a vždy přidá tři tečky. Busy mění tlačítko na spinner.

**Výsledek.** Scaffold se stavem, generováním a statickými instrukcemi.

**Vedlejší účinky.** Samotný build nečte službu; přiděluje callbacky.

**Chyby a omezení.** Token s null dny padá do zeleného „null dni“. Barva je místní pravidlo CALC-GARMIN-LEGACY-PHONE-EXPIRY, nikoli serverová autorizace. Instrukce a příslib obnovy jsou kompatibilní texty.

**Souběh a životní cyklus.** Není periodický reload; stav závisí na init/generate a jiných rebuild událostech.

**Návaznosti.** Flutter State; technické souvislosti služby v garmin-token-telefon.

**Ruční příklad GAR35-15 — NOT_EXECUTED.** Nenull prázdný token se považuje za přítomný a může ukázat zelené null dny i náhled pouze s tečkami.

Doslovný výřez jednotky:

```dart
  Widget build(BuildContext context) {
    final theme = Theme.of(context);

    // Status color + text
    final Color statusColor;
    final IconData statusIcon;
    final String statusText;

    if (_token == null) {
      statusColor = context.gb.text3;
      statusIcon = Icons.watch_off;
      statusText = 'Zadny token — vygeneruj novy';
    } else if (_daysLeft != null && _daysLeft! <= 0) {
      statusColor = context.gb.bad;
      statusIcon = Icons.error;
      statusText = 'Token EXPIROVAL!';
    } else if (_daysLeft != null && _daysLeft! <= 30) {
      statusColor = context.gb.warn;
      statusIcon = Icons.warning;
      statusText = 'Expiruje za $_daysLeft dni';
    } else {
      statusColor = context.gb.good;
      statusIcon = Icons.check_circle;
      statusText = 'Platny jeste $_daysLeft dni';
    }

    return Scaffold(
      appBar: AppBar(title: const Text('Garmin Connect IQ')),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            // Status card
            Card(
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Row(children: [
                      Icon(statusIcon, color: statusColor, size: 24),
                      const SizedBox(width: 8),
                      Text('Stav tokenu',
                          style: theme.textTheme.titleSmall,),
                    ],),
                    const SizedBox(height: 8),
                    Text(statusText,
                        style: TextStyle(color: statusColor, fontSize: 13),),
                    if (_expiry != null) ...[
                      const SizedBox(height: 4),
                      Text(
                        'Expiruje: ${_expiry.toString().substring(0, 10)}',
                        style: theme.textTheme.bodySmall,
                      ),
                    ],
                    if (_token != null) ...[
                      const SizedBox(height: 8),
                      Row(children: [
                        Expanded(
                          child: Text(
                            '${_token!.substring(0, _token!.length.clamp(0, 20))}...',
                            style: const TextStyle(
                                fontFamily: 'monospace', fontSize: 10,),
                          ),
                        ),
                        TextButton.icon(
                          onPressed: () {
                            Clipboard.setData(ClipboardData(text: _token!));
                            ScaffoldMessenger.of(context).showSnackBar(
                              const SnackBar(
                                  content: Text('Token zkopirovan!'),),
                            );
                          },
                          icon: const Icon(Icons.copy, size: 14),
                          label: const Text('Kopirovat', style: TextStyle(fontSize: 11)),
                        ),
                      ],),
                    ],
                  ],
                ),
              ),
            ),
            const SizedBox(height: 16),

            // Generate button
            FilledButton.icon(
              onPressed: _isGenerating ? null : _generate,
              icon: _isGenerating
                  ? SizedBox(
                      width: 16, height: 16,
                      child: CircularProgressIndicator(
                          strokeWidth: 2, color: context.gb.text2,),)
                  : const Icon(Icons.vpn_key),
              label: Text(_isGenerating
                  ? 'Generuji...'
                  : _token == null
                      ? 'Vygenerovat token'
                      : 'Vygenerovat novy token',),
            ),
            const SizedBox(height: 8),

            // Auto-renewal info
            Card(
              child: Padding(
                padding: const EdgeInsets.all(12),
                child: Row(children: [
                  Icon(Icons.autorenew, color: context.gb.good, size: 18),
                  const SizedBox(width: 8),
                  Expanded(
                    child: Text(
                      'Token se automaticky obnovi 30 dni pred expiraci. '
                      'Dostanes notifikaci s novym tokenem.',
                      style: theme.textTheme.bodySmall,
                    ),
                  ),
                ],),
              ),
            ),
            const SizedBox(height: 16),

            // Instructions
            Card(
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text('Jak nastavit widget:', style: theme.textTheme.titleSmall),
                    const SizedBox(height: 8),
                    _step('1', 'Klikněte na "Vygenerovat token"'),
                    _step('2', 'Zkopirujte token (tlacitko Kopirovat)'),
                    _step('3', 'Na PC otevrete GlucoBiteWidgetApp.mc'),
                    _step('4', 'Vloz token: Application.Storage.setValue("jwt_token", "TOKEN")'),
                    _step('5', 'Zkompilujte widget a nahrajte na hodinky'),
                    const SizedBox(height: 8),
                    Text(
                      'Token plati 365 dni. Auto-obnova 30 dni predem.',
                      style: theme.textTheme.bodySmall,
                    ),
                  ],
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
```

<a id="symbol-1b824f91797dc327"></a>

## `_GarminCIQSettingsPageState.build.@onPressed:1`

**Identita:** `SYMBOL-1b824f91797dc327`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:178–184`.

**Deklarace:** `() { Clipboard.setData(ClipboardData(text: _token!)); ... }`

**Typ callbacku v této vazbě:** `VoidCallback = void Function()`.

**Vstupy a typy.** `VoidCallback`; vytvořen ve větvi token!=null, při vykonání znovu čte _token!.

**Účel.** Zahájí kopírování celého tokenu z hlavní stavové karty.

**Průběh.** Předá aktuální pole do ClipboardData a bez await ukáže snackbar.

**Výsledek.** `void`.

**Vedlejší účinky.** Požadavek zápisu do schránky a snackbar.

**Chyby a omezení.** Neověřuje dokončení zápisu, platnost tokenu ani přenos hodinkám; nonnull předpoklad není samostatný runtime guard callbacku.

**Souběh a životní cyklus.** Neváže se na zachycený původní `String` jako dialogový callback; čte pole při stisku.

**Návaznosti.** Kopírovat ve stavové kartě.

**Ruční příklad GAR35-16 — NOT_EXECUTED.** Zkrácený dvacetiznakový náhled neomezuje délku kopírovaného tokenu.

Doslovný výřez jednotky:

```dart
                          onPressed: () {
                            Clipboard.setData(ClipboardData(text: _token!));
                            ScaffoldMessenger.of(context).showSnackBar(
                              const SnackBar(
                                  content: Text('Token zkopirovan!'),),
                            );
                          },
```

<a id="symbol-b336ea7016bf345e"></a>

## `_GarminCIQSettingsPageState._step`

**Identita:** `SYMBOL-b336ea7016bf345e`. **Umístění:** `mobile/lib/presentation/pages/garmin/garmin_ciq_settings_page.dart:261–281`.

**Deklarace:** `Widget _step(String num, String text)`

**Vstupy a typy.** `String` `num` a `String` text.

**Účel.** Vytvoří jeden řádek starších instrukcí.

**Průběh.** CircleAvatar s číslem a Expanded text; pozadí kruhu je aktuální theme primary, číslo má barvu `colorScheme.onPrimary`.

**Výsledek.** Padding s prezentačním Row.

**Vedlejší účinky.** Žádné IO, clipboard nebo spouštění textového příkazu.

**Chyby a omezení.** Parametry se neparsují ani nevykonávají; text instrukce není automatická akce aplikace.

**Souběh a životní cyklus.** Synchronní helper bez stavu.

**Návaznosti.** Pět volání v build.

**Ruční příklad GAR35-17 — NOT_EXECUTED.** Řádek s PC instrukcí sám nic nekompiluje ani neposílá.

Doslovný výřez jednotky:

```dart
  Widget _step(String num, String text) => Padding(
        padding: const EdgeInsets.only(bottom: 6),
        child: Row(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            CircleAvatar(
              radius: 10,
              backgroundColor: Theme.of(context).colorScheme.primary,
              child: Text(num,
                  style: TextStyle(
                      fontSize: 10,
                      color: Theme.of(context).colorScheme.onPrimary,
                      fontWeight: FontWeight.bold,),),
            ),
            const SizedBox(width: 8),
            Expanded(
              child: Text(text, style: const TextStyle(fontSize: 12, height: 1.4)),
            ),
          ],
        ),
      );
```

<a id="symbol-e85f5997237eefe7"></a>

## `garminDurationText`

**Identita:** `SYMBOL-e85f5997237eefe7`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:40–46`.

**Deklarace:** `String garminDurationText(AppLocalizations l10n, Duration d)`

**Vstupy a typy.** AppLocalizations a Duration d.

**Účel.** Formátuje hrubé stáří.

**Průběh.** Vezme celé inMinutes, záporné nastaví na 0; pod 60 vypíše minuty, pod 48 celými hodinami hodiny, jinak celé dny z hodin/24.

**Výsledek.** Lokalizovaný `String`.

**Vedlejší účinky.** Žádné IO nebo časovač.

**Chyby a omezení.** Ztrácí zbytek sekund/minut a není kalendářní rozdíl dat. Neurčuje důvod chybějících dat.

**Souběh a životní cyklus.** Čistý synchronní helper, žádný aktuální čas sám nečte.

**Návaznosti.** Hlavička/sloty karty a samostatný Garmin dashboard.

**Ruční příklad GAR35-18 — NOT_EXECUTED.** 47 h 59 min je 47 h, 48 h jsou 2 d; záporná Duration se zobrazí jako 0 min.

Doslovný výřez jednotky:

```dart
String garminDurationText(AppLocalizations l10n, Duration d) {
  final m = d.inMinutes < 0 ? 0 : d.inMinutes;
  if (m < 60) return l10n.t2aDurMinutes(m);
  final h = m ~/ 60;
  if (h < 48) return l10n.t2aDurHours(h);
  return l10n.t2aDurDays(h ~/ 24);
}
```

<a id="symbol-f9760520787a3386"></a>

## `garminMetricLabel`

**Identita:** `SYMBOL-f9760520787a3386`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:49–62`.

**Deklarace:** `String garminMetricLabel(AppLocalizations l10n, String key)`

**Vstupy a typy.** Lokalizace a `String` key.

**Účel.** Přeloží známý klíč metriky.

**Průběh.** Switch pro 11 známých klíčů, u neznámého vrátí původní key.

**Výsledek.** `String` popisku.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Nevaliduje existenci hodnoty, serverovou jednotku ani podporu metriky hodinkami.

**Souběh a životní cyklus.** Bez cache a stavu.

**Návaznosti.** Slot karta i nabídky editoru.

**Ruční příklad GAR35-19 — NOT_EXECUTED.** Neznámý key se nevymění za prázdný popisek, ale zobrazí se doslova.

Doslovný výřez jednotky:

```dart
String garminMetricLabel(AppLocalizations l10n, String key) => switch (key) {
      GarminMetricKeys.heartRate => l10n.t2aGarminMetricHeartRate,
      GarminMetricKeys.bodyBattery => l10n.t2aGarminMetricBodyBattery,
      GarminMetricKeys.stress => l10n.t2aGarminMetricStress,
      GarminMetricKeys.steps => l10n.t2aGarminMetricSteps,
      GarminMetricKeys.restingHeartRate => l10n.t2aGarminMetricRestingHr,
      GarminMetricKeys.calories => l10n.t2aGarminMetricCalories,
      GarminMetricKeys.floors => l10n.t2aGarminMetricFloors,
      GarminMetricKeys.activeMinutes => l10n.t2aGarminMetricActiveMinutes,
      GarminMetricKeys.respiration => l10n.t2aGarminMetricRespiration,
      GarminMetricKeys.spo2 => l10n.t2aGarminMetricSpo2,
      GarminMetricKeys.distance => l10n.t2aGarminMetricDistance,
      _ => key,
    };
```

<a id="symbol-1316e06dbedb0c52"></a>

## `garminMetricEmoji`

**Identita:** `SYMBOL-1316e06dbedb0c52`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:65–78`.

**Deklarace:** `String garminMetricEmoji(String key)`

**Vstupy a typy.** `String` key.

**Účel.** Dodá pevný prezentační symbol metriky.

**Průběh.** Mapuje 11 klíčů, jinak tečku; Body Battery používá 💪, nikoli baterii hodinek.

**Výsledek.** `String` se symbolem.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Symbol není měření, zdravotní klasifikace ani důkaz stavu baterie.

**Souběh a životní cyklus.** Synchronní bez stavu.

**Návaznosti.** Lokální slot builder.

**Ruční příklad GAR35-20 — NOT_EXECUTED.** Body Battery může mít symbol svalové síly i při chybějící hodnotě, protože missing řeší jiná funkce.

Doslovný výřez jednotky:

```dart
String garminMetricEmoji(String key) => switch (key) {
      GarminMetricKeys.heartRate => '❤',
      GarminMetricKeys.bodyBattery => '💪', // 💪
      GarminMetricKeys.stress => '😰',
      GarminMetricKeys.steps => '👟',
      GarminMetricKeys.restingHeartRate => '💓', // 💓
      GarminMetricKeys.calories => '🔥', // 🔥
      GarminMetricKeys.floors => '🏢', // 🏢
      GarminMetricKeys.activeMinutes => '⏱', // ⏱
      GarminMetricKeys.respiration => '💨', // 💨
      GarminMetricKeys.spo2 => '🩸', // 🩸
      GarminMetricKeys.distance => '📍', // 📍
      _ => '•',
    };
```

<a id="symbol-eced2516622d192d"></a>

## `garminStressZone`

**Identita:** `SYMBOL-eced2516622d192d`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:81–86`.

**Deklarace:** `String garminStressZone(AppLocalizations l10n, num stress)`

**Vstupy a typy.** Lokalizace a nenull `num` stress.

**Účel.** Vybere textové pásmo stresu.

**Průběh.** Do 25 včetně klidný, do 50 nízký, do 75 střední, ostatní vysoký. Rozsah 0–100 ani finite neověřuje.

**Výsledek.** Lokalizovaný `String`.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Jde o prezentační pravidlo, nikoli klinickou diagnózu. Záporné číslo projde prvním pásmem, NaN nevyhoví porovnáním.

**Souběh a životní cyklus.** Čistý helper.

**Návaznosti.** garminMetricValueText pro stres.

**Ruční příklad GAR35-21 — NOT_EXECUTED.** 25 je klidný;25,1 je nízký;75,1 vysoký, pokud takový `num` přijde přímo.

Doslovný výřez jednotky:

```dart
String garminStressZone(AppLocalizations l10n, num stress) {
  if (stress <= 25) return l10n.t2aGarminStressCalm;
  if (stress <= 50) return l10n.t2aGarminStressLow;
  if (stress <= 75) return l10n.t2aGarminStressMedium;
  return l10n.t2aGarminStressHigh;
}
```

<a id="symbol-1f80f06bbe52402e"></a>

## `garminMetricValueText`

**Identita:** `SYMBOL-1f80f06bbe52402e`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:89–119`.

**Deklarace:** `String garminMetricValueText(AppLocalizations l10n, String key, num value, {String decimalSeparator = ','})`

**Vstupy a typy.** Lokalizace, key, nenull `num` value a volitelný oddělovač.

**Účel.** Formátuje číslo a jednotku podle klíče.

**Průběh.** Použije whole/oneDecimal; tep bpm, BB bez%, stres s pásmem, kroky/patra prostě, kalorie kcal, aktivita min, dech /min, SpO2 %, vzdálenost pod 1000 m jinak na jedno desetinné místo km. Neznámý klíč použije oneDecimal.

**Výsledek.** `String`, nikoli normalizovaná uložená hodnota.

**Vedlejší účinky.** Žádné IO ani změna dat.

**Chyby a omezení.** Nečte m.unit ani neověřuje finite nebo fyziologický rozsah. round nefinite hodnot může vyhodit chybu.

**Souběh a životní cyklus.** Čistý synchronní výpočet bez catch.

**Návaznosti.** garminSlotView při nenull hodnotě.

**Ruční příklad GAR35-22 — NOT_EXECUTED.** 999,6 se může zaokrouhlit na 1000 m; přesně 1000 používá 1,0 km podle větve a oddělovače.

Doslovný výřez jednotky:

```dart
String garminMetricValueText(
  AppLocalizations l10n,
  String key,
  num value, {
  String decimalSeparator = ',',
}) {
  String whole(num v) => v.round().toString();
  String oneDecimal(num v) {
    if (v == v.roundToDouble()) return v.round().toString();
    return v.toStringAsFixed(1).replaceAll('.', decimalSeparator);
  }

  return switch (key) {
    GarminMetricKeys.heartRate => '${whole(value)} bpm',
    // T1-07: index 0–100, ⛔ ne „%" (nečíst jako baterii).
    GarminMetricKeys.bodyBattery => whole(value),
    GarminMetricKeys.stress =>
      '${whole(value)} (${garminStressZone(l10n, value)})',
    GarminMetricKeys.steps => whole(value),
    GarminMetricKeys.restingHeartRate => '${whole(value)} bpm',
    GarminMetricKeys.calories => '${whole(value)} kcal',
    GarminMetricKeys.floors => whole(value),
    GarminMetricKeys.activeMinutes => '${whole(value)} min',
    GarminMetricKeys.respiration => '${oneDecimal(value)} /min',
    GarminMetricKeys.spo2 => '${whole(value)} %',
    GarminMetricKeys.distance => value < 1000
        ? '${whole(value)} m'
        : '${(value / 1000).toStringAsFixed(1).replaceAll('.', decimalSeparator)} km',
    _ => oneDecimal(value),
  };
}
```

<a id="symbol-0f74ecafe27d516d"></a>

## `garminMetricValueText.whole`

**Identita:** `SYMBOL-0f74ecafe27d516d`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:95–95`.

**Deklarace:** `String whole(num v) => v.round().toString();`

**Vstupy a typy.** `num` v.

**Účel.** Zaokrouhlí na celé číslo pro text.

**Průběh.** Použije round a toString.

**Výsledek.** `String` bez desetinného oddělovače.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Neclampuje kladnost nebo maximum; nefinite vstup není chráněn.

**Souběh a životní cyklus.** Lokální čistý helper.

**Návaznosti.** Více větví garminMetricValueText.

**Ruční příklad GAR35-23 — NOT_EXECUTED.** Nula zůstane 0, není přepsána na pomlčku.

Doslovný výřez jednotky:

```dart
  String whole(num v) => v.round().toString();
```

<a id="symbol-4745f3c9a76a14c2"></a>

## `garminMetricValueText.oneDecimal`

**Identita:** `SYMBOL-4745f3c9a76a14c2`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:96–99`.

**Deklarace:** `String oneDecimal(num v)`

**Vstupy a typy.** `num` v; uzavírá decimalSeparator.

**Účel.** Zkrátí desetinné hodnoty nejvýše na jednu pozici v obvyklých větvích.

**Průběh.** Je-li v rovno roundToDouble, vrátí celé round; jinak toStringAsFixed(1) a nahradí tečku předaným oddělovačem.

**Výsledek.** `String`.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Hodnota blízko celému číslu může dát text s koncovou desetinnou nulou, protože test proběhl před formátovacím zaokrouhlením; finite neověřuje.

**Souběh a životní cyklus.** Synchronní uzavření volitelného argumentu.

**Návaznosti.** Dech a neznámá metrika ve formatteru.

**Ruční příklad GAR35-24 — NOT_EXECUTED.** 12 vrátí 12;12,04 může dát 12,0, protože původně nebylo celé.

Doslovný výřez jednotky:

```dart
  String oneDecimal(num v) {
    if (v == v.roundToDouble()) return v.round().toString();
    return v.toStringAsFixed(1).replaceAll('.', decimalSeparator);
  }
```

<a id="symbol-0db882ebca60f9cd"></a>

## `GarminSlotView`

**Identita:** `SYMBOL-0db882ebca60f9cd`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:123–134`.

**Deklarace:** `class GarminSlotView`

**Vstupy a typy.** `String` value, `String?` note, `bool` missing.

**Účel.** Nese už připravený text jednoho slotu.

**Průběh.** Pouze final pole; missing řídí šedou barvu při vykreslení, value může být pomlčka.

**Výsledek.** DTO pro prezentační widget.

**Vedlejší účinky.** Žádné IO nebo výpočet age.

**Chyby a omezení.** Anotace immutable nekontroluje soulad missing a value; přímá konstrukce může vytvořit neobvyklou kombinaci.

**Souběh a životní cyklus.** Bez async stavu.

**Návaznosti.** Vrací garminSlotView, spotřebuje build.slot.

**Ruční příklad GAR35-25 — NOT_EXECUTED.** missing=true a value=123 je konstruktorově možné, ale barva bude podle missing šedá.

Kompozitní deklarace je vysvětlena poli výše a vlastními členskými kartami níže. Celé opakované tělo třídy je uchováno v pracovní zdrojové evidenci; zde se neopisuje podruhé.

<a id="symbol-5eaed3ea4eeb1d17"></a>

## `GarminSlotView.new`

**Identita:** `SYMBOL-5eaed3ea4eeb1d17`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:124–124`.

**Deklarace:** `const GarminSlotView({required this.value, this.note, required this.missing});`

**Vstupy a typy.** Required `String` value a `bool` missing; volitelné `String?` note=null.

**Účel.** Uloží prezentační výsledek.

**Průběh.** Přiřadí pole bez normalizace či dalších podmínek.

**Výsledek.** `GarminSlotView`.

**Vedlejší účinky.** Jen konstrukce objektu.

**Chyby a omezení.** Žádná validace pomlčky, textu stáří nebo missing.

**Souběh a životní cyklus.** Synchronní const konstrukce.

**Návaznosti.** garminSlotView všechny návratové větve.

**Ruční příklad GAR35-26 — NOT_EXECUTED.** Vynechání note nezobrazí vlastní doplňkový řádek.

Doslovný výřez jednotky:

```dart
  const GarminSlotView({required this.value, this.note, required this.missing});
```

<a id="symbol-4359cf45da005fcc"></a>

## `_sameDay`

**Identita:** `SYMBOL-4359cf45da005fcc`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:136–137`.

**Deklarace:** `bool _sameDay(DateTime a, DateTime b) => a.year == b.year && a.month == b.month && a.day == b.day;`

**Vstupy a typy.** Dva `DateTime` argumenty.

**Účel.** Porovná kalendářní složky data.

**Průběh.** Testuje rovnost year/month/day; samo toLocal/toUtc nevolá.

**Výsledek.** `bool`.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Správný časový základ musí dodat caller; stejný okamžik v různých zónách může mít různé datum.

**Souběh a životní cyklus.** Čistá synchronní funkce.

**Návaznosti.** garminSlotView předává local ref/today/yesterday.

**Ruční příklad GAR35-27 — NOT_EXECUTED.** Stejná hodina nestačí; rozhodují všechny tři datumové složky.

Doslovný výřez jednotky:

```dart
bool _sameDay(DateTime a, DateTime b) =>
    a.year == b.year && a.month == b.month && a.day == b.day;
```

<a id="symbol-8eca0ff5cc94a765"></a>

## `garminSlotView`

**Identita:** `SYMBOL-8eca0ff5cc94a765`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:146–192`.

**Deklarace:** `GarminSlotView garminSlotView(AppLocalizations l10n, GarminCIQData data, String key, {required DateTime now, bool paused = false, String decimalSeparator = ','})`

**Vstupy a typy.** Lokalizace, model, key, povinné hodiny now; paused=false a oddělovač čárka.

**Účel.** Rozhodne hodnotu, missing a poznámku slotu.

**Průběh.** Nejdřív null hodnota→pomlčka bez note. Pak m.age. Day_total mimo místní dnešek→pomlčka, včera nebo dostupné stáří. Jinak lag note pouze !paused, age známé, kind!=avg_7d a rozdíl celých minut age−hlavička>= 5. Nakonec formátuje číslo.

**Výsledek.** `GarminSlotView`, nula při známém value není missing.

**Vedlejší účinky.** Žádné IO ani zápis dat.

**Chyby a omezení.** Pause neobchází předchozí day_total maskování a jeho poznámku. Neznámý kind nemá zvláštní pravidlo. Přímé modely mohou obejít parserové validace.

**Souběh a životní cyklus.** Čistá funkce daných vstupů, hodiny dodává caller; bez timeru.

**Návaznosti.** Lokální slot builder v `GarminCiqDashboardCard`.

**Ruční příklad GAR35-28 — NOT_EXECUTED.** Včerejší kroky i při pause dají pomlčku a poznámku včera, nikoli dnešní nulu.

Doslovný výřez jednotky:

```dart
GarminSlotView garminSlotView(
  AppLocalizations l10n,
  GarminCIQData data,
  String key, {
  required DateTime now,
  bool paused = false,
  String decimalSeparator = ',',
}) {
  final m = data.metric(key);
  final v = m.value;
  if (v == null) return const GarminSlotView(value: '—', missing: true);

  final age = m.age(now: now, receivedAt: data.receivedAt);

  if (m.kind == GarminMetricKeys.kindDayTotal) {
    // Starý server nemá u plochého klíče čas ⇒ den podle `timestamp`
    // (ploché klíče jsou ≤ 60 min od něj). Radši přísně než vydávat včerejšek
    // za dnešek.
    final ref = (m.measuredAt ?? data.timestamp).toLocal();
    final today = now.toLocal();
    if (!_sameDay(ref, today)) {
      final yesterday = DateTime(today.year, today.month, today.day - 1);
      final note = _sameDay(ref, yesterday)
          ? l10n.t2aGarminYesterday
          : (age != null ? l10n.t2aAgo(garminDurationText(l10n, age)) : null);
      return GarminSlotView(value: '—', note: note, missing: true);
    }
  }

  String? note;
  if (!paused && age != null && m.kind != GarminMetricKeys.kindAvg7d) {
    final headerMinutes = now.toUtc().difference(data.timestamp.toUtc()).inMinutes;
    if (age.inMinutes - headerMinutes >= kGarminMetricLagMinutes) {
      note = l10n.t2aAgo(garminDurationText(l10n, age));
    }
  }
  return GarminSlotView(
    value: garminMetricValueText(
      l10n,
      key,
      v,
      decimalSeparator: decimalSeparator,
    ),
    note: note,
    missing: false,
  );
}
```

<a id="symbol-384b0dc69ea7953c"></a>

## `GarminCiqDashboardCard`

**Identita:** `SYMBOL-384b0dc69ea7953c`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:195–353`.

**Deklarace:** `class GarminCiqDashboardCard extends StatelessWidget`

**Vstupy a typy.** Required `GarminCIQData` data; volitelné paused, slots, now a onLongPress.

**Účel.** Zobrazí čtyři vybrané Garmin metriky na Přehledu.

**Průběh.** Sestaví hlavičku a mřížku 2 × 2 ze sanitizovaných klíčů; vlastní _valueColor je již dříve přijatý člen a zde jen kontext.

**Výsledek.** Stateless prezentační `Widget`.

**Vedlejší účinky.** Samotná karta nic nestahuje ani nepersistuje; může vyvolat předaný longpress callback.

**Chyby a omezení.** Celý null model řeší vyšší caller. Barevná skóre a text o hodinkách nejsou nová zdravotní nebo přístrojová diagnóza.

**Souběh a životní cyklus.** Nemá vnitřní stream/timer; čas i hodnoty se přepočítají při dalším buildu.

**Návaznosti.** Dashboard z nenull Bloc modelu pod WearableIntentGate a ValueListenableBuilder.

**Ruční příklad GAR35-29 — NOT_EXECUTED.** Budoucí timestamp může dát hlavičku před 0 min, ne potvrzení nové synchronizace.

Kompozitní deklarace je vysvětlena poli výše a vlastními členskými kartami níže. Celé opakované tělo třídy je uchováno v pracovní zdrojové evidenci; zde se neopisuje podruhé.

<a id="symbol-c1c5cbba2241f5ea"></a>

## `GarminCiqDashboardCard.new`

**Identita:** `SYMBOL-c1c5cbba2241f5ea`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:196–203`.

**Deklarace:** `const GarminCiqDashboardCard({super.key, required this.data, this.paused = false, this.slots = GarminMetricKeys.defaultSlots, this.now, this.onLongPress,});`

**Vstupy a typy.** `Key?` key; `GarminCIQData` data required; `bool` paused=false; `List<String>` slots=defaultSlots; `DateTime` Function()? now=null; `VoidCallback?` onLongPress=null.

**Účel.** Předá konfigurační vstupy kartě.

**Průběh.** Uloží reference; slots v konstruktoru nekopíruje ani nesanitizuje.

**Výsledek.** `GarminCiqDashboardCard`.

**Vedlejší účinky.** Jen konstrukce widgetu.

**Chyby a omezení.** Nedokládá správnost modelu nebo délku slots; to řeší pozdější sanitizer pro build.

**Souběh a životní cyklus.** Final reference neznamená hlubokou neměnnost dodaného seznamu.

**Návaznosti.** Dashboard caller předává store slots a longpress editor; now obvykle vynechá.

**Ruční příklad GAR35-30 — NOT_EXECUTED.** Bez now použije build skutečné `DateTime`.now, ale stále nevytvoří periodické tikání.

Doslovný výřez jednotky:

```dart
  const GarminCiqDashboardCard({
    super.key,
    required this.data,
    this.paused = false,
    this.slots = GarminMetricKeys.defaultSlots,
    this.now,
    this.onLongPress,
  });
```

<a id="symbol-05ceb6b83471c9bd"></a>

## `GarminCiqDashboardCard.build`

**Identita:** `SYMBOL-05ceb6b83471c9bd`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:225–333`.

**Deklarace:** `Widget build(BuildContext context)`

**Vstupy a typy.** `BuildContext`; lokalizace přes AppLocalizations.of(context)!; dodaný model/sloty/clock.

**Účel.** Vykreslí kartu, hlavičku stáří a čtyři sloty.

**Průběh.** Clock se vyhodnotí jednou, použijí se celé minuty UTC rozdílu; stale=!paused&&minutes>15. Textové stáří clampna 0. Jazyk en tečka, ostatní čárka. sanitizeSlots pak dvě řádky po dvou. Plocha a okraj: pod měděným akcentem `SemanticColors.garminCardCopperBg` a `garminCardCopperBorder` (stejné hodnoty jako dřív), jinak `context.gb.surface` a `palette.accentTint2`. Titulek má barvu `context.gb.text`, stáří `context.gb.text3`; zastaralost zůstává červená (`_red`).

**Výsledek.** GestureDetector s Container a mřížkou.

**Vedlejší účinky.** Připojí předaný onLongPress, jinak jen synchronní rendering widgetového stromu.

**Chyby a omezení.** Lokalizace je nonnull předpoklad; clock či formatter mohou vyhodit chybu bez catch. Bez zařízení nedokládá kontrast a reálný vzhled.

**Souběh a životní cyklus.** Sama nesleduje čas, přepočet jen při build; paused neznamená vypnutí barev hodnot.

**Návaznosti.** Flutter, Dashboard ValueListenableBuilder a jiné změny nadřazeného stromu.

**Ruční příklad GAR35-31 — NOT_EXECUTED.** 15 min 59 s dává 15 celých minut a není stale;16 min již stale, pokud není pause.

Doslovný výřez jednotky:

```dart
  Widget build(BuildContext context) {
    final l10n = AppLocalizations.of(context)!;
    final clock = (now ?? DateTime.now)();
    final minutes = clock.toUtc().difference(data.timestamp.toUtc()).inMinutes;
    // Pozastaveno = nikdy „stale" (červená se řídí jen tímhle příznakem).
    final isStale = !paused && minutes > kGarminStaleMinutes;
    final sep =
        Localizations.localeOf(context).languageCode == 'en' ? '.' : ',';
    final safeSlots = GarminMetricKeys.sanitizeSlots(slots);

    // 🎨 T1-F akcent: pod výchozí měděnou 1:1 dnešní barvy karty, jinak
    // neutrální plocha s nádechem zvoleného akcentu.
    final palette = AccentPalette.of(context);
    final copper = palette == AccentPalette.copper;
    final bg = copper ? SemanticColors.garminCardCopperBg : context.gb.surface;
    final border = copper ? SemanticColors.garminCardCopperBorder : palette.accentTint2;

    final Duration headerAge = Duration(minutes: minutes < 0 ? 0 : minutes);
    final String headerRight = paused
        ? l10n.dataSourceStatePaused
        : isStale
            ? l10n.t2aGarminNoDataFor(garminDurationText(l10n, headerAge))
            : l10n.t2aAgo(garminDurationText(l10n, headerAge));

    Widget slot(String key) {
      final view = garminSlotView(
        l10n,
        data,
        key,
        now: clock,
        paused: paused,
        decimalSeparator: sep,
      );
      final v = data.metric(key).value;
      return _GarminSlot(
        key: ValueKey<String>('garmin_slot_$key'),
        label: '${garminMetricEmoji(key)} ${garminMetricLabel(l10n, key)}',
        value: view.value,
        note: view.note,
        color: view.missing || v == null
            ? context.gb.text3
            : _valueColor(context, key, v),
      );
    }

    return GestureDetector(
      onLongPress: onLongPress,
      child: Container(
        padding: const EdgeInsets.all(12),
        decoration: BoxDecoration(
          color: bg,
          borderRadius: BorderRadius.circular(14),
          border: Border.all(
            color: isStale ? _red.withValues(alpha: 0.5) : border,
            width: 0.5,
          ),
        ),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
              children: [
                const Text('⌚', style: TextStyle(fontSize: 14)),
                const SizedBox(width: 6),
                Text(
                  l10n.t2aGarminTitle,
                  style: TextStyle(
                    fontSize: 13,
                    color: isStale ? _red : context.gb.text,
                    fontWeight: FontWeight.w500,
                  ),
                ),
                const SizedBox(width: 8),
                Expanded(
                  child: Text(
                    headerRight,
                    key: const ValueKey<String>('garmin_card_header_age'),
                    textAlign: TextAlign.end,
                    maxLines: 2,
                    overflow: TextOverflow.ellipsis,
                    style: TextStyle(
                      fontSize: 11,
                      color: isStale ? _red : context.gb.text3,
                    ),
                  ),
                ),
              ],
            ),
            const SizedBox(height: 10),
            Row(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Expanded(child: slot(safeSlots[0])),
                Expanded(child: slot(safeSlots[1])),
              ],
            ),
            const SizedBox(height: 8),
            Row(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Expanded(child: slot(safeSlots[2])),
                Expanded(child: slot(safeSlots[3])),
              ],
            ),
          ],
        ),
      ),
    );
  }
```

<a id="symbol-7ddd1adb3eaddf9b"></a>

## `GarminCiqDashboardCard.build.slot`

**Identita:** `SYMBOL-7ddd1adb3eaddf9b`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:249–268`.

**Deklarace:** `Widget slot(String key)`

**Vstupy a typy.** `String` key; uzavírá l10n, clock, paused, separator a data.

**Účel.** Sestaví jeden slot mřížky.

**Průběh.** Získá `GarminSlotView`, znovu čte hodnotu metriky, složí emoji+label a ValueKey. missing nebo null barví `context.gb.text3` (šedý text tématu); jinak použije `_valueColor(context, key, v)`.

**Výsledek.** _GarminSlot jako `Widget`.

**Vedlejší účinky.** Žádné IO.

**Chyby a omezení.** Barva určená missing má přednost; vnitřní helper neodstraňuje duplicity key.

**Souběh a životní cyklus.** Synchronní closure se stejným clock pro všechny čtyři sloty daného buildu.

**Návaznosti.** Čtyři volání nad safeSlots[0] až [3].

**Ruční příklad GAR35-32 — NOT_EXECUTED.** Změřené 0 Body Battery má číselnou barvu, chybějící value má šedou pomlčku.

Doslovný výřez jednotky:

```dart
    Widget slot(String key) {
      final view = garminSlotView(
        l10n,
        data,
        key,
        now: clock,
        paused: paused,
        decimalSeparator: sep,
      );
      final v = data.metric(key).value;
      return _GarminSlot(
        key: ValueKey<String>('garmin_slot_$key'),
        label: '${garminMetricEmoji(key)} ${garminMetricLabel(l10n, key)}',
        value: view.value,
        note: view.note,
        color: view.missing || v == null
            ? context.gb.text3
            : _valueColor(context, key, v),
      );
    }
```

<a id="symbol-386b629ec108eefe"></a>

## `_GarminSlot`

**Identita:** `SYMBOL-386b629ec108eefe`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:355–398`.

**Deklarace:** `class _GarminSlot extends StatelessWidget`

**Vstupy a typy.** Required label/value/color a optional note.

**Účel.** Vykreslí již připravený text jednoho pole.

**Průběh.** Zobrazí label, value a při nenull note další řádek; nic nepočítá z modelu.

**Výsledek.** Stateless `Widget`.

**Vedlejší účinky.** Žádné IO nebo callback.

**Chyby a omezení.** Neví, zda je hodnota aktuální, platná nebo chybějící; dostává jen text a barvu.

**Souběh a životní cyklus.** Bez vnitřního stavu a timeru.

**Návaznosti.** Lokální slot helper.

**Ruční příklad GAR35-33 — NOT_EXECUTED.** Prázdná nenull note stále projde podmínkou a vytvoří Text widget.

Kompozitní deklarace je vysvětlena poli výše a vlastními členskými kartami níže. Celé opakované tělo třídy je uchováno v pracovní zdrojové evidenci; zde se neopisuje podruhé.

<a id="symbol-6429b61772408f62"></a>

## `_GarminSlot.new`

**Identita:** `SYMBOL-6429b61772408f62`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:356–362`.

**Deklarace:** `const _GarminSlot({super.key, required this.label, required this.value, required this.color, this.note,});`

**Vstupy a typy.** `Key?` key; required `String` label/value, `Color` color; `String?` note=null.

**Účel.** Uloží prezentační argumenty slotu.

**Průběh.** Field-formal assignment bez validace.

**Výsledek.** _GarminSlot.

**Vedlejší účinky.** Jen konstrukce.

**Chyby a omezení.** Nevytváří vlastní missing flag ani jeho pravidla.

**Souběh a životní cyklus.** Synchronní const kontrakt.

**Návaznosti.** `GarminCiqDashboardCard`.build.slot.

**Ruční příklad GAR35-34 — NOT_EXECUTED.** Vynechání note nemění value nebo barvu.

Doslovný výřez jednotky:

```dart
  const _GarminSlot({
    super.key,
    required this.label,
    required this.value,
    required this.color,
    this.note,
  });
```

<a id="symbol-e0c1369cef4d1f7c"></a>

## `_GarminSlot.build`

**Identita:** `SYMBOL-e0c1369cef4d1f7c`. **Umístění:** `mobile/lib/presentation/pages/dashboard/garmin_slots_card.dart:370–397`.

**Deklarace:** `Widget build(BuildContext context)`

**Vstupy a typy.** `BuildContext`; používá uložené label/value/color/note.

**Účel.** Rozvrhne texty slotu.

**Průběh.** Label nejvýše dva řádky v barvě `context.gb.text3`, value větší semibold v dodané barvě a ellipsis, note při nenull malá v `context.gb.text3`.

**Výsledek.** Column.

**Vedlejší účinky.** Žádné IO, žádné interakce.

**Chyby a omezení.** Zkrácený text není změna uložené metriky; layout negarantuje konkrétní velikost na každém zařízení.

**Souběh a životní cyklus.** Synchronní build bez časového přepočtu metriky.

**Návaznosti.** Flutter po vytvoření slotu.

**Ruční příklad GAR35-35 — NOT_EXECUTED.** Dlouhý label se může zkrátit; helper ho nepřeloží znovu ani nevypočítá jiné číslo.

Doslovný výřez jednotky:

```dart
  Widget build(BuildContext context) {
    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Text(
          label,
          maxLines: 2,
          overflow: TextOverflow.ellipsis,
          style: TextStyle(fontSize: 10, color: context.gb.text3),
        ),
        const SizedBox(height: 2),
        Text(
          value,
          style: TextStyle(
            fontSize: 13,
            fontWeight: FontWeight.w600,
            color: color,
          ),
          overflow: TextOverflow.ellipsis,
        ),
        if (note != null)
          Text(
            note!,
            style: TextStyle(fontSize: 9, color: context.gb.text3),
          ),
      ],
    );
  }
```
