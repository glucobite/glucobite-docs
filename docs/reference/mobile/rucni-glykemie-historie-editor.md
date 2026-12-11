# Ruční glykémie v historii: nabídka, editor a místní změny

[Reference implementace](../README.md) · [Tok a souvislosti](../../technika/rucni-glykemie-historie-editor.md) · [Uživatelský postup](../../uzivatel/rucni-glykemie-v-deniku.md)

Klepnutí i dlouhý stisk ručního měření nyní otevírají nabídku. Samotná tlačítka, místní změna přes DAO a následná synchronizace jsou různé kroky. Tato reference popisuje současný zdrojový tok, nikoli nový průchod na telefonu nebo dostupnost v určitém nainstalovaném APK. Hlavičky karet uvádějí polohu v současném kódu repozitáře (`472c9978d`, polohy ověřené 12. 11. 2026). Proti revizi přezkumu `30330677f` z 5. 11. 2026 se deklarace posunuly o pět řádků a callback `onZmeneno` o jeden, protože se mimo ně změnily barvy z tématu (P5, `e4b3ed315`); těla všech třiceti deklarací zůstala bajtově stejná.

Vlastní rozsah tvoří třicet aktuálních rolí. Šest mělo starší individuální význam, dvacet čtyři jsou nově evidované deklarace nebo skutečné callbacky. Třídy zahrnují seskupená pole; pole, collection-for ani předaný tear-off se nevydávají za další funkce. Historická metoda `_info` není aliasem nové nabídky.

<a id="symbol-6c1b070414d865d6"></a>

## `textRucniGlykemieInfo`

**Účel:** Vysvětlí uložený synchronizační stav ručního měření.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2542–2552`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
String textRucniGlykemieInfo(GlucoseReadingRow r, AppLocalizations l10n) {
```

| Parametr | Typ a smlouva |
|---|---|
| `r` | `GlucoseReadingRow`; povinný |
| `l10n` | `AppLocalizations`; povinný |

**Vstupy a předpoklady:** r: GlucoseReadingRow; l10n: AppLocalizations.

**Výstup:** String z lokalizačního katalogu.

**Průběh a větve:** Switch nad syncStatus: synced, pending, čekající oprava/smazání přes DAO konstanty, odmítnutí, jinak unknown.

**Vedlejší účinky:** Pouze výběr textu; nevolá server a stav neobnovuje.

**Chyby a meze:** Neznámý řetězec má fallback; text sám nepotvrzuje nové přijetí serverem.

**Návaznosti:** Menu ruční dlaždice; české i další klíče byly dočteny jen v tomto omezeném rozsahu.

**Čas a životní cyklus:** Bez stavu; kód @visibleForTesting sám neznamená vykonaný test.

**Příklad / kontrola — NOT_EXECUTED:** stav čekající opravy. Vrátí lokalizovaný text přes accessor recordHistoryManualGlucoseChangePending; přesná konstanta DAO je samostatný kontext.

<a id="symbol-a0ef5359f7dc5a05"></a>

## `hodnotaRucniGlykemieZTextu`

**Účel:** Převede text editované glykémie na vlastní číselnou hodnotu editoru.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2557–2565`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
double? hodnotaRucniGlykemieZTextu(String vstup) {
```

| Parametr | Typ a smlouva |
|---|---|
| `vstup` | `String`; povinný |

**Vstupy a předpoklady:** vstup: String; software používá mmol/L.

**Výstup:** double?; neplatný běžný vstup vrací null.

**Průběh a větve:** trim, všechny čárky na tečky, tryParse, odmítnutí null/nonfinite, (v*10).round()/10, potom uzavřené rozmezí 1,0 až 25,0.

**Vedlejší účinky:** Bez I/O, nevytváří měření ani nemění jednotku.

**Chyby a meze:** Nemá catch; .round může při nekonečném mezivýsledku vyvolat UnsupportedError. Konečnost v před násobením není kontrola konečnosti v*10.

**Návaznosti:** _UpravaRucniGlykemieDialogState._ulozit.

**Čas a životní cyklus:** Kontroluje již zaokrouhlené číslo, nikoli původní textovou přesnost; není to léčebný cílový rozsah.

**Příklad / kontrola — NOT_EXECUTED:** text s čárkou a whitespace. Nahradí čárku tečkou a parsuje; jen konečné v projde k round a následnému rozsahu. Parser se nevykoná.

<a id="symbol-ad841c64d35d765f"></a>

## `RucniGlykemieDlazdice`

**Účel:** Vlastní zobrazení a akce jednoho řádku ruční glykémie.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2575–2731`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
class RucniGlykemieDlazdice extends StatelessWidget {
```

**Vlastněná pole:** `reading`: `GlucoseReadingRow` (`final`); `onZmeneno`: `VoidCallback?` (`final`).

**Vstupy a předpoklady:** final GlucoseReadingRow reading; final VoidCallback? onZmeneno; inherited key.

**Výstup:** StatelessWidget, který sestaví ListTile.

**Průběh a větve:** Seskupuje DAO getter, pomocnou zprávu, nabídku, úpravu a potvrzené smazání; jednotlivé metody mají vlastní karty.

**Vedlejší účinky:** Sama deklarace nic neukládá; akce delegují DAO.

**Chyby a meze:** Widget nemá vlastní source/status eligibility filtr, busy stav, lock či obecný error wrapper. Výsledek změny rozhoduje DAO.

**Návaznosti:** _RecordTile.build pro RecordType.manualGlucose z item.manualGlucose!; nově dodává onZmeneno.

**Čas a životní cyklus:** Čte předaný reading objekt; neprovádí obrannou kopii ani vlastní streamový odběr.

**Příklad / kontrola — NOT_EXECUTED:** předaný DTO řádek a žádný callback. Widget drží reading a nullable onZmeneno, sám nic neukládá.

<a id="symbol-338ac1a371220b81"></a>

## `RucniGlykemieDlazdice.new`

**Účel:** Převezme řádek a volitelný callback do dlaždice.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2581–2585`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  const RucniGlykemieDlazdice({
    super.key,
    required this.reading,
    this.onZmeneno,
  });
```

| Parametr | Typ a smlouva |
|---|---|
| `key` | `Key?`; volitelný, výchozí `null`; klíč předaný nadřazenému widgetu; v tomto podpisu bez výslovné anotace typu |
| `reading` | `GlucoseReadingRow`; povinný; přiřazení pole parametrem `this.reading` |
| `onZmeneno` | `VoidCallback?`; volitelný, výchozí `null`; přiřazení pole parametrem `this.onZmeneno` |

**Vstupy a předpoklady:** super.key (inherited Key?); required this.reading: GlucoseReadingRow; this.onZmeneno: VoidCallback? defaultnull.

**Výstup:** RucniGlykemieDlazdice.

**Průběh a větve:** Field-formal přiřazení a předání key nadřazenému widgetu.

**Vedlejší účinky:** Pouze konstrukce objektu, callback se zde nevolá.

**Chyby a meze:** Bez vlastního těla, assertů nebo kontroly upravitelnosti.

**Návaznosti:** _RecordTile.build; ostatní případní callerové nejsou nově inventarizovaní.

**Čas a životní cyklus:** Původní pole reading zůstává required; nový callback je volitelný.

**Příklad / kontrola — NOT_EXECUTED:** konstruktor s onZmeneno. Přiřadí nullable callback; konstruktor jej nevyvolá.

<a id="symbol-6bb959ce024d2202"></a>

## `RucniGlykemieDlazdice._dao`

**Účel:** Získá dostupné rozhraní místního DAO.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2587–2589`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  GlucoseReadingDao? get _dao => GetIt.instance.isRegistered<GlucoseReadingDao>()
      ? GetIt.instance<GlucoseReadingDao>()
      : null;
```

**Vstupy a předpoklady:** Bez argumentů; čte GetIt registraci GlucoseReadingDao.

**Výstup:** GlucoseReadingDao? nebo null.

**Průběh a větve:** `isRegistered<T> ? GetIt.instance<T>() : null`.

**Vedlejší účinky:** Pouze lookup; případné lazy vytvoření instance providerem tato karta neposuzuje.

**Chyby a meze:** Lookup sám může propagovat chybu provideru; absence registrace není exception větev tohoto výrazu.

**Návaznosti:** _upravit a _smazat.

**Čas a životní cyklus:** Provádí se při každém přístupu; null výsledek nemění uložený záznam.

**Příklad / kontrola — NOT_EXECUTED:** DAO v GetIt není registrováno. Getter vrátí null; edit/delete metody pak časně skončí bez své zprávy.

<a id="symbol-d94a4773f205ac61"></a>

## `RucniGlykemieDlazdice._snack`

**Účel:** Pokusí se nahradit viditelnou zprávu výsledkem akce.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2591–2595`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  void _snack(BuildContext context, String text) {
```

| Parametr | Typ a smlouva |
|---|---|
| `context` | `BuildContext`; povinný |
| `text` | `String`; povinný |

**Vstupy a předpoklady:** context: BuildContext; text: String.

**Výstup:** void.

**Průběh a větve:** ScaffoldMessenger.maybeOf(context)?..hideCurrentSnackBar()..showSnackBar(SnackBar(content:Text(text))).

**Vedlejší účinky:** Jen při dostupném messengeru žádá skrytí a zobrazení zprávy.

**Chyby a meze:** Null-shorting cascade při chybějícím messengeru nic neprovede; jiné chyby nekryje catch.

**Návaznosti:** Úspěšná i false větev obou DAO akcí po mounted kontrole.

**Čas a životní cyklus:** Zobrazení nebylo vykresleno; zpráva není serverová potvrzenka.

**Příklad / kontrola — NOT_EXECUTED:** ScaffoldMessenger není dostupný. Null-shorting cascade nic nezobrazí; nevykoná se skutečné UI.

<a id="symbol-54fd4c896b289970"></a>

## `RucniGlykemieDlazdice._nabidka`

**Účel:** Otevře nabídku úpravy nebo smazání.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2597–2640`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  Future<void> _nabidka(BuildContext context) async {
```

| Parametr | Typ a smlouva |
|---|---|
| `context` | `BuildContext`; povinný |

**Vstupy a předpoklady:** context: BuildContext; uzavřený reading a metody instance.

**Výstup:** `Future<void>`.

**Průběh a větve:** Získá lokalizaci, await `showModalBottomSheet<String>`; po await mounted; upravit ->await _upravit, smazat ->await _smazat, jiné včetně null bez akce.

**Vedlejší účinky:** Při běhu otevírá UI; mutaci provádí až delegovaná větev.

**Chyby a meze:** Bez obecného catch a bez pre-await mounted brány; chyby UI/delegovaných metod mohou dokončit Future chybou.

**Návaznosti:** onTap a onLongPress dlaždice, jejich těla tento Future neawaitují.

**Čas a životní cyklus:** Bez inflight guardu či explicitního busy stavu; přesné chování více gest nebylo runtime ověřeno.

**Příklad / kontrola — NOT_EXECUTED:** uživatel zavře bottomsheet. Neznámá/null volba po mounted kontrole nevyvolá ani edit, ani delete.

<a id="symbol-68dbe8956b623e33"></a>

## `RucniGlykemieDlazdice._nabidka.@builder:1`

**Účel:** Sestaví obsah nabídky.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2601–2632`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
      builder: (ctx) => SafeArea(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            ListTile(
              title: Text(
                '${mmolUi(ctx, reading.value)} mmol/L · '
                '${l10n.recordHistoryManualGlucoseLabel}',
              ),
              subtitle: Text(textRucniGlykemieInfo(reading, l10n)),
            ),
            ListTile(
              key: const ValueKey('rucni-glykemie-upravit'),
              leading: const Icon(Icons.edit_outlined),
              title: Text(l10n.recordHistoryManualGlucoseEdit),
              onTap: () => Navigator.pop(ctx, 'upravit'),
            ),
            ListTile(
              key: const ValueKey('rucni-glykemie-smazat'),
              leading: Icon(
                Icons.delete_outline,
                color: Theme.of(ctx).colorScheme.error,
              ),
              title: Text(
                l10n.recordHistoryManualGlucoseDelete,
                style: TextStyle(color: Theme.of(ctx).colorScheme.error),
              ),
              onTap: () => Navigator.pop(ctx, 'smazat'),
            ),
          ],
        ),
      ),
```

| Parametr | Typ a smlouva |
|---|---|
| `ctx` | bez anotace typu; cílový typ `BuildContext` |

**Cílová callback smlouva:** `WidgetBuilder = Widget Function(BuildContext context)`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** ctx bez anotace, target WidgetBuilder; uzavírá l10n a reading.

**Výstup:** Widget, konkrétně SafeArea/Column.

**Průběh a větve:** Vloží formátovanou hodnotu s pevným mmol/L a stav; přidá položky Upravit hodnotu a Smazat.

**Vedlejší účinky:** Pouze konstrukce stromu, akce se provedou až stiskem.

**Chyby a meze:** Žádný catch; lokalizace a téma jsou předpoklady calleru.

**Návaznosti:** `showModalBottomSheet<String>` v _nabidka.

**Čas a životní cyklus:** Používá vlastní ctx bottomsheetu pro Navigator.pop.

**Příklad / kontrola — NOT_EXECUTED:** pouhé sestavení nabídky. Vrátí strom SafeArea/Column s info a dvěma možnostmi, žádná DAO mutace.

<a id="symbol-5b0c3bfdf00157e8"></a>

## `RucniGlykemieDlazdice._nabidka.@builder:1.@onTap:1`

**Účel:** Vrátí nabídce volbu úpravy.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2616–2616`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
              onTap: () => Navigator.pop(ctx, 'upravit'),
```

**Cílová callback smlouva:** `GestureTapCallback? = void Function()?`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** Bez formálních argumentů; uzavírá ctx nabídky.

**Výstup:** void cílového GestureTapCallback?; token je argument pop.

**Průběh a větve:** Navigator.pop(ctx,upravit).

**Vedlejší účinky:** Uzavírá route s řídicí hodnotou, samo nevolá DAO.

**Chyby a meze:** Bez catch nebo vlastní mounted kontroly.

**Návaznosti:** ListTile Upravit hodnotu v menu builderu.

**Čas a životní cyklus:** Rodič teprve po await a mounted zavolá _upravit.

**Příklad / kontrola — NOT_EXECUTED:** volba upravit. Pouze Navigator.pop(ctx,upravit), nadřazený await pak vybere _upravit.

<a id="symbol-6370197386453620"></a>

## `RucniGlykemieDlazdice._nabidka.@builder:1.@onTap:2`

**Účel:** Vrátí nabídce volbu smazání.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2628–2628`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
              onTap: () => Navigator.pop(ctx, 'smazat'),
```

**Cílová callback smlouva:** `GestureTapCallback? = void Function()?`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** Bez formálních argumentů; uzavírá ctx nabídky.

**Výstup:** void cílového GestureTapCallback?; token je argument pop.

**Průběh a větve:** Navigator.pop(ctx,smazat).

**Vedlejší účinky:** Pouze navigační výsledek, žádný tombstone.

**Chyby a meze:** Bez catch nebo vlastní mounted kontroly.

**Návaznosti:** ListTile Smazat v menu builderu.

**Čas a životní cyklus:** Tento krok sám není potvrzení mazání; rodič otevře další dialog.

**Příklad / kontrola — NOT_EXECUTED:** volba smazat. Pouze Navigator.pop(ctx,smazat), nadřazený await pak vybere _smazat.

<a id="symbol-abfd0063212aa684"></a>

## `RucniGlykemieDlazdice._upravit`

**Účel:** Získá novou hodnotu a požádá DAO o místní změnu.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2642–2665`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  Future<void> _upravit(BuildContext context) async {
```

| Parametr | Typ a smlouva |
|---|---|
| `context` | `BuildContext`; povinný |

**Vstupy a předpoklady:** context: BuildContext; reading.localUuid/value; onZmeneno.

**Výstup:** `Future<void>`; žádný potvrzovací bool pro vlastní caller.

**Průběh a větve:** DAO lookup; null ->return. Await `showDialog<double>` s formátovaným původním textem. Null/unmounted ->return. Await upravitRucni(localUuid,hodnota). Znovu mounted, pokus o snack, při ok callback.

**Vedlejší účinky:** Dialog, delegovaná místní mutace, zpráva a callback; žádný přímý HTTP požadavek.

**Chyby a meze:** Chyby dialogu/DAO/snack/callbacku se zde obecně nechytají. Unmount po await nevrací provedený zápis zpět.

**Návaznosti:** _nabidka; DAO canonical SYMBOL-c9d8054346d24fde je převzatá current smlouva.

**Čas a životní cyklus:** UI nepožaduje nový čas měření; bool ok vyjadřuje úspěch DAO podle počtu změněných místních řádků, nikoli přijetí serverem.

**Příklad / kontrola — NOT_EXECUTED:** dialog úpravy vrátí null. Metoda skončí před dao.upravitRucni a před onZmeneno.

<a id="symbol-c13941d7de1aa8c1"></a>

## `RucniGlykemieDlazdice._upravit.@builder:1`

**Účel:** Sestaví edit dialog s předvyplněným textem.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2648–2650`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
      builder: (_) => _UpravaRucniGlykemieDialog(
        puvodni: mmolUi(context, reading.value),
      ),
```

| Parametr | Typ a smlouva |
|---|---|
| `_` | bez anotace typu; cílový typ `BuildContext` |

**Cílová callback smlouva:** `WidgetBuilder = Widget Function(BuildContext context)`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** _ bez lokální anotace, target BuildContext v WidgetBuilder; uzavřený context a reading.

**Výstup:** Widget _UpravaRucniGlykemieDialog.

**Průběh a větve:** puvodni = mmolUi(context,reading.value), předané jako String.

**Vedlejší účinky:** Konstrukce widgetu, bez DAO mutace.

**Chyby a meze:** Může propagovat chybu formátování; target argument _ se v těle nepoužívá.

**Návaznosti:** `showDialog<double>` v _upravit.

**Čas a životní cyklus:** mmolUi formátuje dle locale a jednotky nepřevádí; přijatý zdrojový SHA přesně sedí.

**Příklad / kontrola — NOT_EXECUTED:** pouhé sestavení edit dialogu. Vytvoří _UpravaRucniGlykemieDialog s puvodni stringem; neukládá hodnotu.

<a id="symbol-ff124d6be4333615"></a>

## `RucniGlykemieDlazdice._smazat`

**Účel:** Po potvrzení požádá DAO o místní smazání.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2667–2710`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  Future<void> _smazat(BuildContext context) async {
```

| Parametr | Typ a smlouva |
|---|---|
| `context` | `BuildContext`; povinný |

**Vstupy a předpoklady:** context: BuildContext; reading.localUuid/value/timestamp; onZmeneno.

**Výstup:** `Future<void>`.

**Průběh a větve:** Null DAO ->return. Sestaví lokální datum a 24hodinový čas. Await potvrzení; pouze true+mounted ->await smazatRucni(localUuid). Po await mounted, zpráva podle ok, při ok callback.

**Vedlejší účinky:** Potvrzovací dialog, delegovaný tombstone, pokus o zprávu a callback.

**Chyby a meze:** Bez obecného catch; true z dialogu není úspěch DAO/serveru. Unmount po zápisu potlačí zprávu/callback, nerollback.

**Návaznosti:** _nabidka; current DAO SYMBOL-be8ca44f53170762.

**Čas a životní cyklus:** Zobrazený čas používá timestamp.toLocal a MaterialLocalizations; nejde o změnu časového pole.

**Příklad / kontrola — NOT_EXECUTED:** potvrzení smazání je false. Metoda skončí před dao.smazatRucni.

<a id="symbol-9fb7e8dcdc2a0e5f"></a>

## `RucniGlykemieDlazdice._smazat.@builder:1`

**Účel:** Sestaví potvrzení smazání.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2677–2698`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
      builder: (ctx) => AlertDialog(
        title: Text(l10n.recordHistoryManualGlucoseDeleteTitle),
        content: Text(
          '${l10n.recordHistoryManualGlucoseDeleteBody(mmolUi(ctx, reading.value), kdy)}'
          '\n\n${l10n.recordHistoryManualGlucoseNoRecalc}',
        ),
        actions: [
          TextButton(
            key: const ValueKey('rucni-glykemie-smazat-zpet'),
            onPressed: () => Navigator.pop(ctx, false),
            child: Text(l10n.cancel),
          ),
          TextButton(
            key: const ValueKey('rucni-glykemie-smazat-potvrdit'),
            onPressed: () => Navigator.pop(ctx, true),
            style: TextButton.styleFrom(
              foregroundColor: Theme.of(ctx).colorScheme.error,
            ),
            child: Text(l10n.recordHistoryManualGlucoseDelete),
          ),
        ],
      ),
```

| Parametr | Typ a smlouva |
|---|---|
| `ctx` | bez anotace typu; cílový typ `BuildContext` |

**Cílová callback smlouva:** `WidgetBuilder = Widget Function(BuildContext context)`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** ctx bez anotace, target WidgetBuilder; uzavřené l10n, reading a kdy.

**Výstup:** AlertDialog jako Widget.

**Průběh a větve:** Zobrazí hodnotu/datum a lokalizované upozornění o nepřepočtu; Cancel a Smazat vracejí false/true.

**Vedlejší účinky:** Pouze UI strom, nevykoná smazání.

**Chyby a meze:** Žádný catch pro kontext/lokalizaci; dialog se při dokumentaci nespouštěl.

**Návaznosti:** `showDialog<bool>` v _smazat.

**Čas a životní cyklus:** Parametr barrierDismissible není v tomto volání nově nastaven; skutečné navigační chování nebylo testováno.

**Příklad / kontrola — NOT_EXECUTED:** pouhé sestavení potvrzení. Sestaví AlertDialog s hodnotou/časem a dvěma akcemi; není provedení mazání.

<a id="symbol-22d5145d433d487e"></a>

## `RucniGlykemieDlazdice._smazat.@builder:1.@onPressed:1`

**Účel:** Zruší potvrzení smazání.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2686–2686`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
            onPressed: () => Navigator.pop(ctx, false),
```

**Cílová callback smlouva:** `VoidCallback? = void Function()?`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** Bez argumentů; uzavírá ctx potvrzovacího dialogu.

**Výstup:** void cílového VoidCallback?; false je argument Navigator.pop.

**Průběh a větve:** Navigator.pop(ctx,false).

**Vedlejší účinky:** Pouze navigace; nepřidává ani nemaže data.

**Chyby a meze:** Bez vlastního catch.

**Návaznosti:** TextButton Cancel potvrzení.

**Čas a životní cyklus:** Při false rodič končí před DAO.smazatRucni.

**Příklad / kontrola — NOT_EXECUTED:** stisk Cancel potvrzení. Navigator.pop(ctx,false); návratový token není přímý DAO výsledek.

<a id="symbol-cb29845984d2a903"></a>

## `RucniGlykemieDlazdice._smazat.@builder:1.@onPressed:2`

**Účel:** Potvrdí záměr smazání.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2691–2691`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
            onPressed: () => Navigator.pop(ctx, true),
```

**Cílová callback smlouva:** `VoidCallback? = void Function()?`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** Bez argumentů; uzavírá ctx potvrzovacího dialogu.

**Výstup:** void cílového VoidCallback?; true je argument Navigator.pop.

**Průběh a větve:** Navigator.pop(ctx,true).

**Vedlejší účinky:** Pouze navigace; samotný callback nemění DB.

**Chyby a meze:** Bez vlastního catch.

**Návaznosti:** TextButton Smazat potvrzení.

**Čas a životní cyklus:** DAO se zavolá až v rodiči po další mounted kontrole.

**Příklad / kontrola — NOT_EXECUTED:** stisk Delete potvrzení. Navigator.pop(ctx,true); teprve rodič následně zavolá DAO po mounted kontrole.

<a id="symbol-579fd24e8b8f6372"></a>

## `RucniGlykemieDlazdice.build`

**Účel:** Zobrazí ruční měření a připojí obě gesta k nabídce.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2713–2730`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  Widget build(BuildContext context) {
```

| Parametr | Typ a smlouva |
|---|---|
| `context` | `BuildContext`; povinný |

**Vstupy a předpoklady:** context: BuildContext; předaný reading.

**Výstup:** Widget ListTile.

**Průběh a větve:** Téma pro ikonu/text, mmolUi hodnoty+pevný mmol/L, lokalizovaný štítek, _TimeChip(timestamp), onTap a onLongPress ->_nabidka.

**Vedlejší účinky:** Pouze konstrukce widgetů a registrace akcí.

**Chyby a meze:** Neověřuje klinickou platnost nebo aktuálnost měření; ikona v barvě primary není glykemický semafor.

**Návaznosti:** _RecordTile.build pro ruční typ.

**Čas a životní cyklus:** Obě gesta nyní vedou do nabídky; historická informace-only role je oddělená.

**Příklad / kontrola — NOT_EXECUTED:** sestavení tile. Zobrazí formátovanou hodnotu s pevným mmol/L a přiřadí oba gesto callbacky.

<a id="symbol-a9ed988a062c507b"></a>

## `RucniGlykemieDlazdice.build.@onTap:1`

**Účel:** Otevře nabídku při klepnutí.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2727–2727`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
      onTap: () => _nabidka(context),
```

**Cílová callback smlouva:** `GestureTapCallback? = void Function()?`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** Bez argumentů, uzavírá context build.

**Výstup:** void cílového GestureTapCallback?; volaná metoda vrací `Future<void>`.

**Průběh a větve:** Výraz _nabidka(context), bez explicitního await v těle closure.

**Vedlejší účinky:** Delegovaný pokus otevřít bottomsheet.

**Chyby a meze:** Žádný místní catch; přesný inferred typ closure se bez analyzátoru netvrdí.

**Návaznosti:** ListTile.onTap v RucniGlykemieDlazdice.build.

**Čas a životní cyklus:** Přesná historická identita zůstává, aktuální delegovaný cíl se změnil.

**Příklad / kontrola — NOT_EXECUTED:** běžný tap tile. Zavolá _nabidka(context); asynchronní návrat není explicitně awaitován v těle closure.

<a id="symbol-a6324b6637ee257c"></a>

## `RucniGlykemieDlazdice.build.@onLongPress:1`

**Účel:** Otevře stejnou nabídku při dlouhém stisku.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2728–2728`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
      onLongPress: () => _nabidka(context),
```

**Cílová callback smlouva:** `GestureLongPressCallback? = void Function()?`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** Bez argumentů, uzavírá context build.

**Výstup:** void cílového GestureLongPressCallback?; delegovaná metoda `Future<void>`.

**Průběh a větve:** Výraz _nabidka(context), bez explicitního await.

**Vedlejší účinky:** Stejná delegace nabídky, nikoli okamžité odstranění.

**Chyby a meze:** Žádný vlastní catch; nejde o nový přesný analyzer inference claim.

**Návaznosti:** ListTile.onLongPress.

**Čas a životní cyklus:** Stabilní původní ID; aktuální funkční kontrakt se obnovuje podle skutečného těla.

**Příklad / kontrola — NOT_EXECUTED:** long press tile. Stejná delegace na _nabidka(context) jako onTap.

<a id="symbol-dfe7bc0546c9d95d"></a>

## `_UpravaRucniGlykemieDialog`

**Účel:** Vlastní vstupní editor jedné hodnoty.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2735–2743`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
class _UpravaRucniGlykemieDialog extends StatefulWidget {
```

**Vlastněná pole:** `puvodni`: `String` (`final`).

**Vstupy a předpoklady:** final String puvodni; required konstruktor.

**Výstup:** StatefulWidget.

**Průběh a větve:** Předá původní string a vytvoří vlastní State; výpočet čísla proběhne až při uložení.

**Vedlejší účinky:** Samotný widget nevolá DAO ani server.

**Chyby a meze:** Původní text není potvrzením numerické platnosti.

**Návaznosti:** _upravit dialogový builder.

**Čas a životní cyklus:** Nese text, nikoli měření s novým časem/identitou.

**Příklad / kontrola — NOT_EXECUTED:** konstrukce edit widgetu. Drží required původní String, vlastní databázi ani číslo nepřepočítává.

<a id="symbol-d3ca3637c913f505"></a>

## `_UpravaRucniGlykemieDialog.new`

**Účel:** Přiřadí původní text editoru.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2736–2736`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  const _UpravaRucniGlykemieDialog({required this.puvodni});
```

| Parametr | Typ a smlouva |
|---|---|
| `puvodni` | `String`; povinný; přiřazení pole parametrem `this.puvodni` |

**Vstupy a předpoklady:** required this.puvodni: String.

**Výstup:** _UpravaRucniGlykemieDialog.

**Průběh a větve:** Přímé field-formal přiřazení.

**Vedlejší účinky:** Bez I/O a bez přepočtu.

**Chyby a meze:** Bez těla nebo vlastní validace.

**Návaznosti:** Builder v _upravit.

**Čas a životní cyklus:** Nemá volitelný číselný default ani nový callback.

**Příklad / kontrola — NOT_EXECUTED:** konstruktor s původním stringem. Předá puvodni do final pole; žádný default source čísla.

<a id="symbol-be103a77e98a8295"></a>

## `_UpravaRucniGlykemieDialog.createState`

**Účel:** Vytvoří stav editoru.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2741–2742`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  State<_UpravaRucniGlykemieDialog> createState() =>
      _UpravaRucniGlykemieDialogState();
```

**Vstupy a předpoklady:** Bez explicitních argumentů; metoda widgetu.

**Výstup:** `State<_UpravaRucniGlykemieDialog>`.

**Průběh a větve:** Nová _UpravaRucniGlykemieDialogState().

**Vedlejší účinky:** Alokace stavu; controller je deklarovaný v něm.

**Chyby a meze:** Bez catch a bez vlastního úložiště.

**Návaznosti:** Flutter lifecycle StatefulWidget.

**Čas a životní cyklus:** Není to provedení uložení ani dialogová odpověď.

**Příklad / kontrola — NOT_EXECUTED:** createState. Vytvoří novou _UpravaRucniGlykemieDialogState.

<a id="symbol-03c5d27e710fa2a4"></a>

## `_UpravaRucniGlykemieDialogState`

**Účel:** Vlastní text a příznak chyby editoru.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2745–2815`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
class _UpravaRucniGlykemieDialogState
    extends State<_UpravaRucniGlykemieDialog> {
```

**Vlastněná pole:** `_ctrl`: `TextEditingController` (`late final`); `_chyba`: `bool`; výchozí `false`.

**Vstupy a předpoklady:** widget.puvodni: String z rodičovského widgetu.

**Výstup:** State s late final TextEditingController a bool _chyba=false.

**Průběh a větve:** Sdružuje controller initializer, dispose, _ulozit a build; callbacky popsány jednotlivě.

**Vedlejší účinky:** Místní editovatelný text a UI state; žádná DB.

**Chyby a meze:** Není didUpdateWidget ani onChanged reset chyby; změna widget.puvodni sama zde neaktualizuje controller.

**Návaznosti:** createState rodičovského edit widgetu.

**Čas a životní cyklus:** Controller drží první inicializovaný text; late final field není funkce ani kopie DB řádku.

**Příklad / kontrola — NOT_EXECUTED:** stav má původní controller a chyba=false. Late final controller se seed textem a bool chyba=false; žádný vlastní didUpdateWidget.

<a id="symbol-43fddf2367814b37"></a>

## `_UpravaRucniGlykemieDialogState.dispose`

**Účel:** Uvolní controller editoru.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2752–2755`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  void dispose() {
```

**Vstupy a předpoklady:** Bez argumentů, instance State.

**Výstup:** void.

**Průběh a větve:** Nejprve _ctrl.dispose(), potom super.dispose().

**Vedlejší účinky:** Uvolňuje místní controller a ukončuje lifecycle State.

**Chyby a meze:** Bez vlastního catch; neprovádí uložení rozepsané hodnoty.

**Návaznosti:** Flutter lifecycle.

**Čas a životní cyklus:** Dispose není potvrzení úspěšné editace.

**Příklad / kontrola — NOT_EXECUTED:** dispose. Zavolá _ctrl.dispose a poté super.dispose.

<a id="symbol-14b96c0ed6cacab9"></a>

## `_UpravaRucniGlykemieDialogState._ulozit`

**Účel:** Ověří text a případně vrátí nové číslo dialogu.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2757–2764`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  void _ulozit() {
```

**Vstupy a předpoklady:** Čte _ctrl.text; bez formálních argumentů.

**Výstup:** void; platné číslo je výsledek Navigator.pop, ne návrat metody.

**Průběh a větve:** Parser null ->setState(_chyba=true), return. Jinak Navigator.pop(context,v).

**Vedlejší účinky:** Změna lokální chyby nebo uzavření route; nevolá DAO.

**Chyby a meze:** Parser/kontext výjimky se nechytají; sticky error se při pouhém psaní explicitně nemaže.

**Návaznosti:** Tear-off onPressed uložit a onSubmitted callback.

**Čas a životní cyklus:** Stejná kontrola se použije pro tlačítko i Enter; skutečné uložení až v _upravit.

**Příklad / kontrola — NOT_EXECUTED:** neplatný číselný text. Při parser null nastaví chybu a vrátí se bez Navigator.pop.

<a id="symbol-0d0b231afeba17a7"></a>

## `_UpravaRucniGlykemieDialogState._ulozit.@setState:1`

**Účel:** Nastaví příznak chybného textu.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2760–2760`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
      setState(() => _chyba = true);
```

**Cílová callback smlouva:** `VoidCallback = void Function()`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** Bez argumentů, uzavřená instance State.

**Výstup:** void cílového VoidCallback.

**Průběh a větve:** Pouze _chyba=true v předaném setState callbacku.

**Vedlejší účinky:** Mění UI state; nepřepisuje text ani DB.

**Chyby a meze:** Bez vlastní mounted kontroly/catch; vyvolává jej synchronní _ulozit.

**Návaznosti:** setState při neplatném vstupu.

**Čas a životní cyklus:** Není další parser ani síťová akce.

**Příklad / kontrola — NOT_EXECUTED:** lambda chyby. Při vyvolání pouze přiřadí _chyba=true v setState.

<a id="symbol-ed616c85454ea213"></a>

## `_UpravaRucniGlykemieDialogState.build`

**Účel:** Sestaví textové pole, chybu a akce editoru.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2767–2814`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
  Widget build(BuildContext context) {
```

| Parametr | Typ a smlouva |
|---|---|
| `context` | `BuildContext`; povinný |

**Vstupy a předpoklady:** context: BuildContext; controller, _chyba, widget state.

**Výstup:** Widget AlertDialog.

**Průběh a větve:** TextField s autofocus, decimal keyboard, pevným suffixem mmol/L, případná chyba, poznámka nepřepočtu, Cancel closure a save tear-off _ulozit.

**Vedlejší účinky:** Pouze UI strom a registrace akcí.

**Chyby a meze:** Klávesnice sama nenahrazuje validaci; chybějící lokalizace nebo téma může selhat.

**Návaznosti:** Flutter build lifecycle State.

**Čas a životní cyklus:** Neobsahuje onChanged reset chyby ani busy/progress bránu; viditelná chyba závisí na _chyba.

**Příklad / kontrola — NOT_EXECUTED:** build s chyba=true. Zahrne error widget a poznámku nepřepočtu; skutečný render neproběhl.

<a id="symbol-30ef1a6305da02e4"></a>

## `_UpravaRucniGlykemieDialogState.build.@onSubmitted:1`

**Účel:** Po odeslání pole spustí stejnou kontrolu jako Uložit.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2785–2785`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
            onSubmitted: (_) => _ulozit(),
```

| Parametr | Typ a smlouva |
|---|---|
| `_` | bez anotace typu; cílový typ `String` |

**Cílová callback smlouva:** `ValueChanged<String>? = void Function(String)?`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** _ bez anotace; target `ValueChanged<String>` přijímá String.

**Výstup:** void cílové callback smlouvy.

**Průběh a větve:** Argument ignoruje a zavolá _ulozit(), která čte controller.

**Vedlejší účinky:** Delegovaná lokální validace/pop.

**Chyby a meze:** Bez vlastního catch, chyby delegované metody propagují.

**Návaznosti:** TextField.onSubmitted.

**Čas a životní cyklus:** Nevytváří druhý nezávislý validační algoritmus.

**Příklad / kontrola — NOT_EXECUTED:** Enter submit. Ignoruje formální submit string a deleguje _ulozit, která čte controller.

<a id="symbol-e2626045a0ce6c54"></a>

## `_UpravaRucniGlykemieDialogState.build.@onPressed:1`

**Účel:** Zavře editor bez výsledku.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:2804–2804`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
          onPressed: () => Navigator.pop(context),
```

**Cílová callback smlouva:** `VoidCallback? = void Function()?`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** Bez argumentů; uzavřený context build.

**Výstup:** void cílového VoidCallback?.

**Průběh a větve:** Navigator.pop(context) bez result.

**Vedlejší účinky:** Pouze uzavření route, žádná DAO akce.

**Chyby a meze:** Bez catch nebo zvláštní mounted kontroly.

**Návaznosti:** TextButton Cancel editoru.

**Čas a životní cyklus:** Původní _upravit při null výsledku skončí před mutací.

**Příklad / kontrola — NOT_EXECUTED:** Cancel editoru. Navigator.pop(context) bez číselného výsledku, rodič edit dostane null.

<a id="symbol-d8e5f6a9a7bf91f5"></a>

## `_RecordTile.build.@onZmeneno:1`

**Účel:** Po místní změně požádá o reload historie a synchronizaci.

Zdroj `mobile/lib/presentation/pages/record_history/record_history_page.dart:982–985`. Deklarační výřez či přesná registrace callbacku; nejde o samostatný spustitelný příklad.

```dart
          onZmeneno: () {
            context.read<RecordHistoryCubit>().loadData();
            _spustitSyncNaPozadi();
          },
```

**Cílová callback smlouva:** `VoidCallback? = void Function()?`. Typ odvozený analyzátorem se bez jeho spuštění netvrdí.

**Vstupy a předpoklady:** Bez argumentů, uzavírá context _RecordTile.build.

**Výstup:** void cílového VoidCallback? onZmeneno.

**Průběh a větve:** `context.read<RecordHistoryCubit>().loadData()`; potom `_spustitSyncNaPozadi()`; bez `await` v těle.

**Vedlejší účinky:** Delegované spuštění návazností; neprokazuje jejich dokončení ani serverový úspěch.

**Chyby a meze:** Bez vlastního catch; typ a behavior velkých callee těl nejsou nově potvrzeny.

**Návaznosti:** RucniGlykemieDlazdice volá callback jen při DAO ok a mounted.

**Čas a životní cyklus:** Pouze nová callback island981–984; celý _RecordTile.build ani Cubit se nereviduje.

**Příklad / kontrola — NOT_EXECUTED:** onZmeneno po ok. Zavolá loadData a _spustitSyncNaPozadi bez await, neprokazuje dokončený reload/sync.

## Převzaté rozhraní DAO a související vrstvy

Aktuální [DAO smlouvy](rucni-glykemie-dao-zmeny.md) rozhodují upravitelnost místního řádku: přesný zdroj `manual`, nikoli kalibrace a nikoli tombstone. Nejde o ověření přihlášeného vlastníka nebo fyziologické platnosti. UI samotné má širší dostupnost tlačítek; úspěch potvrzuje až místní bool DAO a nezaručuje přijetí serverem. [Synchronizační transport](synchronizacni-sluzba.md) má vlastní stavové a chybové větve. Jejich těla se zde znovu nezkoušela.

`mmolUi` pouze formátuje dodané číslo dle locale a sám nepřevádí jednotky. Text editoru i suffix používají mmol/L. Cílové typové deklarace ListTile, TextField a tlačítek byly čteny v místním zdroji Flutteru; tento text není důkazem verze SDK nainstalovaného APK ani skutečného vykreslení.
