# Reference léčby hypo, ruční glykémie a času v Deníku

[Celá reference Deníku](denik.md) · [Technická příručka](../../technika/denik-zaznamy.md) · [Návod](../../uzivatel/denik.md)

Vlastník: mobil / Deník. Tato část obsahuje 30 z celkových 208 definic stránky. Přezkum k 22. říjnu 2026: původní kód se od sady 69 kontrol z 20. října nezměnil. Úprava `0e3e13f3d` z 31. října 2026 (tehdejší zdrojový stav vedený jako [run5 — nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); pozdější sestavení a hlášení instalací rozlišuje [evidence vydání](../../zmeny/vydani.md)) změnila editor léčby hypo: předvyplnění množství s desetinnou čárkou a čtení čárky i tečky s chybou u pole. Popisují ji tři karty editoru níže; ostatní karty vycházejí z přezkumu z 22. října. Vymezení vykonaných helperů a callbacků je v technickém průchodu; zbytek je ověřen čtením. Žádný skutečný Flutter/SQL průchod se tím neprohlašuje. Přezkum k 12. listopadu 2026 (HEAD `069fd592f`): polohy karet s platnou deklarací odpovídají současnému kódu. Od přezkumu z 22. října přibyly v tomto souboru desetinná čárka podle jazyka (`1d4fc0e26`, `87bf6015d`, `0e3e13f3d`), úprava a smazání ruční glykémie (`85720ba58`) a barvy z tématu (`a570ad11f`, `30330677f`, `e4b3ed315`). Všechny kromě `e4b3ed315` jsou i ve vydaném APK 1.44.0+58; `e4b3ed315` mění jen barvy a je v sestaveních od 1.45.0+59 včetně 1.46.0+60; u majitele bylo podle evidence 17. 11. 2026 nainstalované 1.46.2+62, které ji také obsahuje ([evidence vydání](../../zmeny/vydani.md)).

## Modul `mobile/lib/presentation/pages/record_history/record_history_page.dart`

<a id="symbol-1bd901e6e5fb1545"></a>
### `_RecordTile._buildRescueTile`

**ID:** `SYMBOL-1bd901e6e5fb1545` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2278`

```dart
Widget _buildRescueTile(BuildContext context, RescueEventRow rescue)
```

Zobrazí záznam léčby hypo včetně původu sacharidů.

**Vstupy, výsledek, účinky a meze:** Legacy kostky/lzicky překládá, jinak použije uloženou unitType. Nenull amount na 1místo přes [`mmolUi`](jednotky-a-desetinna-carka.md#symbol-9882ecce8f927d8a) (desetinná čárka podle jazyka aplikace), null obecný název. Gramy jsou neznámé při null; jinak také přes `mmolUi` celočíselně či 1místo a prefix~ pokud carbsSource není přesně declared. Poznámka se zde netrimuje. Klepnutí editor, podržení akce.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-rescue-edit"></a>
<a id="symbol-d4605fa77e1adb38"></a>
### `_RecordTile._buildRescueTile.@onTap:1`

**ID:** `SYMBOL-d4605fa77e1adb38` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2310`

```dart
()
```

Otevře opravu záznamu léčby hypo.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RESCUE-EDIT: předá původní rescue do _showRescueEditDialog.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-rescue-actions"></a>
<a id="symbol-12a9f3bc89a1cde6"></a>
### `_RecordTile._buildRescueTile.@onLongPress:1`

**ID:** `SYMBOL-12a9f3bc89a1cde6` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2311`

```dart
()
```

Otevře nabídku opravy nebo smazání léčby hypo.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RESCUE-ACTIONS: deleguje _showRescueActions, bez předchozího zápisu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-d7f4987eb67f0d01"></a>
### `_RecordTile._showRescueEditDialog`

**ID:** `SYMBOL-d7f4987eb67f0d01` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2316`

```dart
void _showRescueEditDialog(BuildContext context, RescueEventRow rescue)
```

Otevře starší editor množství, jednotky, času a poznámky léčby hypo.

**Vstupy, výsledek, účinky a meze:** Amount předvyplněné na 1místo (přes `desetinnaCarkaVTextuUi`: v cs/sk s desetinnou čárkou, v en s tečkou; platí i ve vydaném APK 1.44.0+58, starší APK 1.41.0+55 předvyplňovalo vždy s tečkou), jednotka z původního řádku; nabídka však obsahuje pouze null,kostky,lzicky. Katalogová jednotka mimo tento seznam nemá odpovídající položku. Poznámka max 200znaků. Neobsahuje pole přímé opravy carbsGrams ani busy/chybový stav uložení.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-3ea3611875f55c6f"></a>

**Místo otevření (spodní panel)** `UI-3ea3611875f55c6f` · `showModalBottomSheet` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:2330`: klepnutí na záznam léčby hypo (nebo volba Upravit) otevře posuvný spodní panel „Upravit léčbu hypo“ s řádkem data a času, volbou Jednotka, polem Množství, poznámkou a tlačítky Smazat a Uložit. Uložit (zašedlé při neplatném množství) předá opravu Cubitu a panel zavře; Smazat panel zavře a otevře potvrzení. Zavření panelu nic neuloží.

<a id="symbol-b208cfc87707d563"></a>
### `_RecordTile._showRescueEditDialog.@builder:1`

**ID:** `SYMBOL-b208cfc87707d563` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2333`

```dart
(ctx)
```

Připojí lokální stav editoru léčby hypo.

**Vstupy, výsledek, účinky a meze:** StatefulBuilder nese timestamp,unitType a controllery. Samotný builder nic neukládá.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-080141062deaa460"></a>
### `_RecordTile._showRescueEditDialog.@builder:1.@builder:1`

**ID:** `SYMBOL-080141062deaa460` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2334`

```dart
(ctx, setSheetState)
```

Vykreslí starší pole léčby hypo a akce Smazat/Uložit.

**Vstupy, výsledek, účinky a meze:** Datum, třípoložkový dropdown, pole Množství a poznámka max 200. Ve zdrojové úpravě `0e3e13f3d` z 31. října 2026 (tehdy [vedené jako nenasazené](../../zmeny/vydani.md#run5-nenasazeno); pozdější stavy viz [evidence vydání](../../zmeny/vydani.md)) má pole Množství klíč `lecba_hypo_uprava_mnozstvi` a `errorText` z [`chybaMnozstviLecbyHypo`](denik-helpery.md#symbol-2e4ab6d95637c696). Každá změna textu panel překreslí (`setSheetState`) a tlačítko Uložit (klíč `lecba_hypo_uprava_ulozit`) je vypnuté, dokud chyba trvá. Úprava je poprvé ve vydaném APK 1.42.0+56 a i ve vydaném APK 1.44.0+58 ([evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)); starší APK 1.41.0+55 pole chybu nemá a uložení neblokuje.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-7269eeca3bb728bc"></a>
### `_RecordTile._showRescueEditDialog.@builder:1.@builder:1.@onTap:1`

**ID:** `SYMBOL-7269eeca3bb728bc` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2358`

```dart
()
```

Vyžádá datum a čas léčby hypo z posledních 30 dnů.

**Vstupy, výsledek, účinky a meze:** InitialDate původní timestamp bez ořezu. Datum null či odpojení→return, potom čas a setSheetState. Po druhém dialogu není nová mounted kontrola.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-63be8bbd3c9dfe2f"></a>

**Místo otevření (výběr data)** `UI-63be8bbd3c9dfe2f` · `showDatePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:2359`: v panelu opravy léčby hypo otevře kalendář posledních 30 dnů předvyplněný původním časem. Zvolené datum vede na výběr času; zrušení nebo zánik kontextu nic nezmění.

<a id="ui-284bf62acad9f16d"></a>

**Místo otevření (výběr času)** `UI-284bf62acad9f16d` · `showTimePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:2366`: po zvoleném dni otevře výběr hodiny a minuty. Potvrzení přepíše čas jen v otevřeném panelu, zrušení ponechá původní; zapisuje až Uložit.

<a id="symbol-d02eafe50e933d9a"></a>
### `_RecordTile._showRescueEditDialog.@builder:1.@builder:1.@onTap:1.@setSheetState:1`

**ID:** `SYMBOL-d02eafe50e933d9a` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2371`

```dart
()
```

Převezme vybraný místní okamžik léčby hypo.

**Vstupy, výsledek, účinky a meze:** Nový DateTime z dne a minuty; sekundy vypustí. Zápis provede až save.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-91c7185adaba1fe7"></a>
### `_RecordTile._showRescueEditDialog.@builder:1.@builder:1.@onChanged:1`

**ID:** `SYMBOL-91c7185adaba1fe7` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2388`

```dart
(v)
```

Převezme jednotku z legacy nabídky.

**Vstupy, výsledek, účinky a meze:** Včetně null; setSheetState nahradí unitType. Význam množství a dopočet sacharidů řeší další vrstvy.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-6a7368cfad03af03"></a>
### `_RecordTile._showRescueEditDialog.@builder:1.@builder:1.@onChanged:1.@setSheetState:1`

**ID:** `SYMBOL-6a7368cfad03af03` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2388`

```dart
()
```

Nahradí rozepsanou jednotku hodnotou v.

**Vstupy, výsledek, účinky a meze:** Neprovádí převod číselného množství při změně jednotky a nevaliduje původní katalogový název.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-rescue-delete-open"></a>
<a id="symbol-55ba1abcbbeaff5d"></a>
### `_RecordTile._showRescueEditDialog.@builder:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-55ba1abcbbeaff5d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2419`

```dart
()
```

Přejde z editoru léčby hypo k potvrzení smazání.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RESCUE-DELETE-OPEN: zavře panel a volá _confirmDelete(context,cubit,localId). Rozepsané změny nezapisuje.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-rescue-save"></a>
<a id="symbol-325b3c5656a634a3"></a>
### `_RecordTile._showRescueEditDialog.@builder:1.@builder:1.@onPressed:2`

**ID:** `SYMBOL-325b3c5656a634a3` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2432`

```dart
()
```

Předá změnu léčby hypo do Cubitu a ihned zavře panel.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RESCUE-SAVE: ve zdrojové úpravě `0e3e13f3d` z 31. října 2026 (tehdy [vedené jako nenasazené](../../zmeny/vydani.md#run5-nenasazeno); pozdější stavy viz [evidence vydání](../../zmeny/vydani.md)) je callback tlačítku přiřazen jen tehdy, když [`chybaMnozstviLecbyHypo`](denik-helpery.md#symbol-2e4ab6d95637c696) vrátí null. Množství převede [`mnozstviLecbyHypoZTextu`](denik-helpery.md#symbol-846bd77f43afb584): „2,5“ i „2.5“ dají 2.5, „0“ dá 0.0, prázdné pole null (množství neuvedeno). Nečitelný text („abc“, „-1“, „1,2.3“) uložení nespustí; pole ukáže chybu a záznam zůstane beze změny. updateRescue dostane localId,timestamp,unitType,amount,note prázdná→null. Cubit zapíše `Value(amount)` a synchronizace pošle PATCH s `amount` jako číslo, nebo null. Server null u `amount`, `unit_type` ani `note` nemění, takže vymazané množství se na server nepřenese a po dalším stažení se může vrátit (FIND-D3-896). Množství nad 100 server odmítne a oprava zůstane neodeslaná (FIND-D3-897). Future nečeká a pop se provede ihned, takže zavření není doklad úspěšného místního zápisu. Úprava je poprvé ve vydaném APK 1.42.0+56 a i ve vydaném APK 1.44.0+58 ([evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)). Starší APK 1.41.0+55 používá `double.tryParse(amountCtrl.text)` bez převodu čárky a bez hlášky: „2,5“ i nečitelný vstup dají null a místní množství se přepíše na neuvedené (FIND-D3-883).

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-445769f8b033a797"></a>
### `_RecordTile._showRescueActions`

**ID:** `SYMBOL-445769f8b033a797` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2456`

```dart
void _showRescueActions(BuildContext context, RescueEventRow rescue)
```

Nabídne dvě akce pro zvolenou léčbu hypo.

**Vstupy, výsledek, účinky a meze:** Spodní panel Upravit/Smazat, Cubit zachycený z kontextu. Samotné otevření nic nemění.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-693d839f790423d7"></a>

**Místo otevření (spodní panel)** `UI-693d839f790423d7` · `showModalBottomSheet` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:2458`: dlouhý stisk záznamu léčby hypo otevře spodní panel s volbami Upravit a Smazat. Upravit panel zavře a otevře editor, Smazat panel zavře a otevře potvrzení smazání; zavření panelu nic nemění.

<a id="symbol-4a06570a67f517f7"></a>
### `_RecordTile._showRescueActions.@builder:1`

**ID:** `SYMBOL-4a06570a67f517f7` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2460`

```dart
(ctx)
```

Sestaví nabídku opravy a smazání léčby hypo.

**Vstupy, výsledek, účinky a meze:** SafeArea s dvěma ListTile; příslušný callback nejprve zavře nabídku.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-rescue-action-edit"></a>
<a id="symbol-6cb7d1240d2d9062"></a>
### `_RecordTile._showRescueActions.@builder:1.@onTap:1`

**ID:** `SYMBOL-6cb7d1240d2d9062` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2467`

```dart
()
```

Přejde z nabídky do editoru léčby hypo.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RESCUE-ACTION-EDIT: pop nabídky, _showRescueEditDialog(context,rescue).

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-rescue-action-delete"></a>
<a id="symbol-ab83fcab3963af09"></a>
### `_RecordTile._showRescueActions.@builder:1.@onTap:2`

**ID:** `SYMBOL-ab83fcab3963af09` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2475`

```dart
()
```

Přejde z nabídky k potvrzení smazání léčby hypo.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RESCUE-ACTION-DELETE: pop, _confirmDelete(context,cubit,rescue.localId).

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-0132a78ddb35acce"></a>
### `_RecordTile._confirmDelete`

**ID:** `SYMBOL-0132a78ddb35acce` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2486`

```dart
void _confirmDelete(
    BuildContext context,
    RecordHistoryCubit cubit,
    int localId,
  )
```

Vyžádá potvrzení odstranění jednoho záznamu léčby hypo.

**Vstupy, výsledek, účinky a meze:** Používá předané localId, český titulek i vysvětlení. Nepoužívá se jako obecné mazání všech typů Deníku.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-845e187b5ba99d98"></a>

**Místo otevření (dialog)** `UI-845e187b5ba99d98` · `showDialog` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:2491`: otevře dialog „Smazat záznam?“ s vysvětlením „Opravdu chcete smazat tento záznam léčby hypo?“ a volbami Zrušit a Smazat. Smazat předá smazání Cubitu a dialog zavře; Zrušit nebo zavření nic nemaže.

<a id="symbol-260422bc715c59eb"></a>
### `_RecordTile._confirmDelete.@builder:1`

**ID:** `SYMBOL-260422bc715c59eb` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2493`

```dart
(ctx)
```

Sestaví potvrzení smazání léčby hypo.

**Vstupy, výsledek, účinky a meze:** Dvě akce Zrušit/Smazat; změnu deleguje Cubitu až callback potvrzení.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-rescue-delete-cancel"></a>
<a id="symbol-190e92798bbd46fb"></a>
### `_RecordTile._confirmDelete.@builder:1.@onPressed:1`

**ID:** `SYMBOL-190e92798bbd46fb` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2498`

```dart
()
```

Zavře potvrzení léčby hypo beze změny.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RESCUE-DELETE-CANCEL: Navigator.pop(ctx).

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-rescue-delete-confirm"></a>
<a id="symbol-0f8fee9f4ef6e703"></a>
### `_RecordTile._confirmDelete.@builder:1.@onPressed:2`

**ID:** `SYMBOL-0f8fee9f4ef6e703` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2502`

```dart
()
```

Požádá Cubit o odstranění léčby hypo a ihned zavře dialog.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-RESCUE-DELETE-CONFIRM: cubit.deleteRescue(localId) bez await, potom Navigator.pop. Dialog nečeká na výsledek databázové ani síťové operace.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-20f02647296f25b4"></a>
### `_TimeChip`

**ID:** `SYMBOL-20f02647296f25b4` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2514`

```dart
class _TimeChip
```

Nese časový údaj pro kompaktní zobrazení v pravé části řádku.

**Vstupy, výsledek, účinky a meze:** Stateless widget s DateTime ts, bez vlastního časovače nebo výpočtu stáří.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-26855bd660a5e9e3"></a>
### `_TimeChip.new`

**ID:** `SYMBOL-26855bd660a5e9e3` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2516`

```dart
const _TimeChip({required this.ts})
```

Převezme povinný čas řádku.

**Vstupy, výsledek, účinky a meze:** Const konstruktor bez převodu; místní zobrazení připraví build.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-4d3dd649778df23e"></a>
### `_TimeChip.build`

**ID:** `SYMBOL-4d3dd649778df23e` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2518`

```dart
Widget build(BuildContext context)
```

Zobrazí místní HH:MM a den.měsíc.

**Vstupy, výsledek, účinky a meze:** Pokud ts.isUtc, nejprve toLocal; jinak ponechá. Hodinu a minutu doplní nulou, datum bez roku a bez dne v týdnu. Nenaznačuje čerstvost měření ani úspěch syncu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-6c1b070414d865d6"></a>
### `textRucniGlykemieInfo`

Aktuální výklad této role je v [referenci nabídky a editoru](rucni-glykemie-historie-editor.md#symbol-6c1b070414d865d6). Vysvětlí uložený synchronizační stav ručního měření. Původní recenze zůstává dohledatelná v pracovní historii; tento odkaz přivádí čtenáře k poslednímu doloženému rozhraní.

<a id="symbol-ad841c64d35d765f"></a>
### `RucniGlykemieDlazdice`

Aktuální výklad této role je v [referenci nabídky a editoru](rucni-glykemie-historie-editor.md#symbol-ad841c64d35d765f). Vlastní zobrazení a akce jednoho řádku ruční glykémie. Původní recenze zůstává dohledatelná v pracovní historii; tento odkaz přivádí čtenáře k poslednímu doloženému rozhraní.

<a id="symbol-338ac1a371220b81"></a>
### `RucniGlykemieDlazdice.new`

Aktuální výklad této role je v [referenci nabídky a editoru](rucni-glykemie-historie-editor.md#symbol-338ac1a371220b81). Převezme řádek a volitelný callback do dlaždice. Původní recenze zůstává dohledatelná v pracovní historii; tento odkaz přivádí čtenáře k poslednímu doloženému rozhraní.

<a id="symbol-f4f498267cd71cd0"></a>
### `RucniGlykemieDlazdice._info`

**Historická role:** tato metoda v současné třídě není. Níže zůstává původní popis starší recenze; nepopisuje aktuální akci dlaždice. Současnou [nabídku úpravy a smazání](rucni-glykemie-historie-editor.md) vlastní jiné deklarace, nejde o alias nebo pouhé přejmenování `_info`.

**ID:** `SYMBOL-f4f498267cd71cd0` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2503`

```dart
void _info(BuildContext context)
```

Nahradí aktuální snackbar vysvětlením ruční glykémie.

**Vstupy, výsledek, účinky a meze:** AppLocalizations z kontextu, hideCurrentSnackBar a showSnackBar(textRucniGlykemieInfo). Žádná změna měření.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-579fd24e8b8f6372"></a>
### `RucniGlykemieDlazdice.build`

Aktuální výklad této role je v [referenci nabídky a editoru](rucni-glykemie-historie-editor.md#symbol-579fd24e8b8f6372). Zobrazí ruční měření a připojí obě gesta k nabídce. Původní recenze zůstává dohledatelná v pracovní historii; tento odkaz přivádí čtenáře k poslednímu doloženému rozhraní.

<a id="ui-history-manual-glucose-info"></a>
<a id="symbol-a9ed988a062c507b"></a>
### `RucniGlykemieDlazdice.build.@onTap:1`

Aktuální výklad této role je v [referenci nabídky a editoru](rucni-glykemie-historie-editor.md#symbol-a9ed988a062c507b). Otevře nabídku při klepnutí. Původní recenze zůstává dohledatelná v pracovní historii; tento odkaz přivádí čtenáře k poslednímu doloženému rozhraní.

<a id="ui-history-manual-glucose-long-info"></a>
<a id="symbol-a6324b6637ee257c"></a>
### `RucniGlykemieDlazdice.build.@onLongPress:1`

Aktuální výklad této role je v [referenci nabídky a editoru](rucni-glykemie-historie-editor.md#symbol-a6324b6637ee257c). Otevře stejnou nabídku při dlouhém stisku. Původní recenze zůstává dohledatelná v pracovní historii; tento odkaz přivádí čtenáře k poslednímu doloženému rozhraní.

