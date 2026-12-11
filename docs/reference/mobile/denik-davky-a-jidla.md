# Reference dávek, událostí jídla a jejich párování

[Celá reference Deníku](denik.md) · [Technická příručka](../../technika/denik-zaznamy.md) · [Návod](../../uzivatel/denik.md)

Vlastník: mobil / Deník. Historický přehled k 22. říjnu 2026 v této části obsahoval 51 z tehdejších 208 definic stránky. Přezkum k 22. říjnu 2026 uváděl, že tehdejší kód se od sady 69 kontrol z 20. října nezměnil; nejde o nové ověření celé současné stránky. Úprava `0e3e13f3d` z 31. října 2026 (datovaný stav kódu k 31. říjnu, [nenasazeno](../../zmeny/vydani.md#run5-nenasazeno)) mění jen předvyplnění opravy dávky; popisuje ji karta `_RecordTile._showInsulinEditSheet`. Vymezení vykonaných helperů a callbacků je v technickém průchodu; zbytek tehdejšího rozsahu byl ověřen čtením. Žádný skutečný Flutter/SQL průchod se tím neprohlašuje. Editor jídla a jeho ukládací callback mají samostatný zdrojový přezkum k 6. listopadu 2026; ostatní karty a původní provedené běhy tím nejsou obnoveny. Přezkum k 12. listopadu 2026 (HEAD `069fd592f`): polohy karet s platnou deklarací odpovídají současnému kódu. Od přezkumu z 22. října přibyly v tomto souboru desetinná čárka podle jazyka (`1d4fc0e26`, `87bf6015d`, `0e3e13f3d`), úprava a smazání ruční glykémie (`85720ba58`) a barvy z tématu (`a570ad11f`, `30330677f`, `e4b3ed315`). Všechny kromě `e4b3ed315` jsou i ve vydaném APK 1.44.0+58; `e4b3ed315` mění jen barvy a je v sestaveních od 1.45.0+59 včetně 1.46.0+60; u majitele bylo podle evidence 17. 11. 2026 nainstalované 1.46.2+62, které ji také obsahuje ([evidence vydání](../../zmeny/vydani.md)).

## Modul `mobile/lib/presentation/pages/record_history/record_history_page.dart`

<a id="symbol-190ffa670ea2a6b4"></a>
### `_RecordTile._buildInsulinTile`

**ID:** `SYMBOL-190ffa670ea2a6b4` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1428`

```dart
Widget _buildInsulinTile(BuildContext context, InsulinDoseRow dose)
```

Zobrazí samostatnou dávku se stavem synchronizace a upozorněními.

**Vstupy, výsledek, účinky a meze:** Rapid s podtypem pojmenuje NovoRapid/obecný other/první písmeno velké; nerapid typy mají základní dlouhý popisek. Unpaired znamená rapid a mealEventId null, nikoli klinicky potvrzenou korekci. Záměr vazby má přednost před textem volné dávky. Upozornění 90s dvojice per má přednost před 30min ruční/pero. Přidá odmítnutou opravu, prostřik, sériové číslo a poznámku. Jedno desetinné místo U přes [`mmolUi`](jednotky-a-desetinna-carka.md#symbol-9882ecce8f927d8a) (desetinná čárka podle jazyka aplikace), TimeChip, při unpaired ikona přiřazení, dlouhý stisk editor.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-dose-link-open"></a>
<a id="symbol-17015bdde115b033"></a>
### `_RecordTile._buildInsulinTile.@onPressed:1`

**ID:** `SYMBOL-17015bdde115b033` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1555`

```dart
()
```

Otevře výběr jídla pro volnou rychlou dávku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-DOSE-LINK-OPEN: _showMealPicker(context,dose); zobrazeno jen při rapid a null mealEventId. Samotné otevření nic nepřiřazuje.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-dose-edit-open"></a>
<a id="symbol-6aaea097032d67c2"></a>
### `_RecordTile._buildInsulinTile.@onLongPress:1`

**ID:** `SYMBOL-6aaea097032d67c2` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1560`

```dart
()
```

Otevře opravu samostatné dávky.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-DOSE-EDIT-OPEN: _showInsulinEditSheet(context,dose); tentýž editor používá připojená dávka pod jídlem.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-34499a33465fdd32"></a>
### `_RecordTile._buildMealTile`

**ID:** `SYMBOL-34499a33465fdd32` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1564`

```dart
Widget _buildMealTile(BuildContext context, MealEventRow meal)
```

Zobrazí událost jídla a proud k ní přiřazených dávek.

**Vstupy, výsledek, účinky a meze:** Název snapshot, porce (desetinná čárka podle jazyka přes `desetinnaCarkaVTextuUi`)/jednotka a poznámka, čas a navigace do detailu výskytu. Pouze při nenull serverId připojí watchByMealEventId. Bez serverId nezobrazuje tento podseznam ani text žádná přiřazená dávka. Nečte katalogový recept jako událost.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-meal-detail"></a>
<a id="symbol-52c92165f404176a"></a>
### `_RecordTile._buildMealTile.@onTap:1`

**ID:** `SYMBOL-52c92165f404176a` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1606`

```dart
()
```

Otevře bohatý detail výskytu jídla.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-MEAL-DETAIL: Navigator.push s MaterialPageRoute\<void> na MealOccurrencePage(occurrence:meal). Nepoužívá katalogovéID jako identifikátor události.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-86018de19eac42bd"></a>
### `_RecordTile._buildMealTile.@onTap:1.@builder:1`

**ID:** `SYMBOL-86018de19eac42bd` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1609`

```dart
(_)
```

Vytvoří cílovou stránku konkrétního výskytu.

**Vstupy, výsledek, účinky a meze:** Předá původní meal do MealOccurrencePage. Načítání grafu a okolních událostí vlastní cílová komponenta.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-meal-edit-open"></a>
<a id="symbol-3db9330b7354146f"></a>
### `_RecordTile._buildMealTile.@onLongPress:1`

**ID:** `SYMBOL-3db9330b7354146f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1612`

```dart
()
```

Otevře místní opravu porce a času události jídla.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-MEAL-EDIT-OPEN: _showMealEditSheet(context,meal); neotevírá úpravu celého receptu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-796bd326f7a392eb"></a>
### `_RecordTile._buildMealTile.@builder:1`

**ID:** `SYMBOL-796bd326f7a392eb` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1617`

```dart
(ctx, snap)
```

Vykreslí přiřazené dávky nebo obecné sdělení o jejich nepřítomnosti.

**Vstupy, výsledek, účinky a meze:** snap.data null nahrazuje prázdným seznamem, tedy i čekání/chyba proudu mohou ukázat Žádná přiřazená dávka. Pro nenulový počet vytváří všechny připojené řádky; zde znovu nefiltruje prostřiky, textové hledání či typové čipy.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-9286425c06a3ff1d"></a>
### `_RecordTile._buildMealTile.@builder:1.@map:1`

**ID:** `SYMBOL-9286425c06a3ff1d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1637`

```dart
(d)
```

Převede každý přiřazený dávkový řádek na poddlaždici.

**Vstupy, výsledek, účinky a meze:** Volá _linkedDoseTile(context,d,meal); používá stále stejné nadřazené jídlo.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-f81e476136a30df8"></a>
### `_RecordTile._linkedDoseTile`

**ID:** `SYMBOL-f81e476136a30df8` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1646`

```dart
Widget _linkedDoseTile(
      BuildContext context, InsulinDoseRow dose, MealEventRow meal,)
```

Zobrazí dávku pod jídlem včetně časového posunu a oprav.

**Vstupy, výsledek, účinky a meze:** Offset Duration.inMinutes, typ přes textTypuDavkyUJidla, rapid modrá jinak oranžová. Popis zahrne odmítnutou opravu, timing, prostřik a záměr; dvojice pera má přednost před ruční/pero. Dlouhý stisk stejný editor, ikona řetězu nabídku změny vazby. Množství U jedno desetinné místo přes [`mmolUi`](jednotky-a-desetinna-carka.md#symbol-9882ecce8f927d8a) (desetinná čárka podle jazyka aplikace), čas TimeChip.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-linked-dose-edit"></a>
<a id="symbol-9570f37c9d075f6e"></a>
### `_RecordTile._linkedDoseTile.@onLongPress:1`

**ID:** `SYMBOL-9570f37c9d075f6e` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1700`

```dart
()
```

Otevře opravu dávky zobrazené pod jídlem.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-LINKED-DOSE-EDIT: deleguje společný _showInsulinEditSheet. Neodstraňuje vazbu automaticky.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-linked-dose-actions"></a>
<a id="symbol-665cfb5475339a1f"></a>
### `_RecordTile._linkedDoseTile.@onPressed:1`

**ID:** `SYMBOL-665cfb5475339a1f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1741`

```dart
()
```

Otevře akce stávajícího přiřazení.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-LINKED-DOSE-ACTIONS: předá context,dose,meal do _showDosePairingActions; jídlo slouží i textu případného odpárování.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-9129e76af23aab1c"></a>
### `_RecordTile._showDosePairingActions`

**ID:** `SYMBOL-9129e76af23aab1c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1750`

```dart
void _showDosePairingActions(
    BuildContext context,
    InsulinDoseRow dose,
    MealEventRow currentMeal,
  )
```

Nabídne odpárování nebo změnu jídla u dávky.

**Vstupy, výsledek, účinky a meze:** Spodní panel nese množství (jedno desetinné místo přes [`mmolUi`](jednotky-a-desetinna-carka.md#symbol-9882ecce8f927d8a)), čas a název současné události; volby odpárovat, přiřadit jiné, zrušit. Text o korekční dávce popisuje vazbu aplikace, ne měření důvodu podání.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-4668182fd16d8503"></a>

**Místo otevření (spodní panel)** `UI-4668182fd16d8503` · `showModalBottomSheet` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1757`: ikona propojení u spárované dávky otevře spodní panel „Párování dávky“ s množstvím, časem a názvem jídla a volbami „Odpárovat od jídla“, „Přiřadit k jinému jídlu“ a „Zrušit“. Odpárování panel zavře a uloží změnu vazby; přiřazení panel zavře a otevře výběr jídla. Zrušit nebo zavření nic nemění.

<a id="symbol-8bb96277c57d3dee"></a>
### `_RecordTile._showDosePairingActions.@builder:1`

**ID:** `SYMBOL-8bb96277c57d3dee` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1760`

```dart
(ctx)
```

Sestaví tři akce existující vazby s kontextovým popiskem.

**Vstupy, výsledek, účinky a meze:** SafeArea a odsazení pro klávesnici, žádná přímá změna. Nabídka jiného jídla vysvětluje okno±4h.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-dose-unlink"></a>
<a id="symbol-56f88cdb38eca512"></a>
### `_RecordTile._showDosePairingActions.@builder:1.@onTap:1`

**ID:** `SYMBOL-56f88cdb38eca512` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1793`

```dart
()
```

Uloží záměr odpárování po zavření panelu.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-DOSE-UNLINK: pop, await _applyLinkChange(context,dose,null,currentMeal.mealNameSnapshot). Původní název je jen pro hlášku.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-dose-relink"></a>
<a id="symbol-c08b2920309bb213"></a>
### `_RecordTile._showDosePairingActions.@builder:1.@onTap:2`

**ID:** `SYMBOL-c08b2920309bb213` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1807`

```dart
()
```

Přejde k výběru jiné události jídla.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-DOSE-RELINK: pop, await _showMealPicker(context,dose). Samotné zavření prvního panelu současnou vazbu nemaže.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-dose-link-cancel"></a>
<a id="symbol-affebdf28b569aae"></a>
### `_RecordTile._showDosePairingActions.@builder:1.@onTap:3`

**ID:** `SYMBOL-affebdf28b569aae` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1815`

```dart
()
```

Zavře nabídku párování beze změny.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-DOSE-LINK-CANCEL: Navigator.pop(ctx), žádná frontová operace.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-5fd810d44b111d83"></a>
### `_RecordTile._showMealPicker`

**ID:** `SYMBOL-5fd810d44b111d83` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1824`

```dart
Future<void> _showMealPicker(
      BuildContext context, InsulinDoseRow dose,)
```

Načte místní jídla kolem dávky a nabídne jednu událost.

**Vstupy, výsledek, účinky a meze:** DAO getByDateRange s timestamp±4h; po await mounted guard. Prázdné→snackbar, jinak panel vysoký nejvýše 70% plochy. Zrušení/null nebo odpojení po výběru→return; jinak _applyLinkChange s vybraným jídlem. Chyba DAO není zachycená a žádné serverové hledání zde neprobíhá.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-b42a9a884d958499"></a>

**Místo otevření (spodní panel)** `UI-b42a9a884d958499` · `showModalBottomSheet` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1842`: pokud jsou v okolí ±4 h od dávky místní jídla, otevře spodní panel „Přiřadit … U k jídlu:“ se seznamem jídel (název, čas, rozdíl v minutách) vysoký nejvýš 70 % obrazovky. Klepnutí na jídlo uloží novou vazbu dávky; zavření panelu nic nemění. Bez jídel se místo panelu ukáže hláška. Znaménko rozdílu v řádku viz FIND-D3-2210.

<a id="symbol-b579c3c28ecc94bb"></a>
### `_RecordTile._showMealPicker.@builder:1`

**ID:** `SYMBOL-b579c3c28ecc94bb` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1845`

```dart
(ctx)
```

Sestaví omezený seznam událostí pro přiřazení dávky.

**Vstupy, výsledek, účinky a meze:** SafeArea, maxHeight70% a titulek s množstvím. Zobrazuje již načtený seznam, nemá vlastní obnovu dat.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-3a350b63509dcfc9"></a>
### `_RecordTile._showMealPicker.@builder:1.@itemBuilder:1`

**ID:** `SYMBOL-3a350b63509dcfc9` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1866`

```dart
(ctx2, i)
```

Ukáže jednu událost s názvem a rozdílem času.

**Vstupy, výsledek, účinky a meze:** diff=dávka.timestamp−meal.eventTime v celých minutách, kladné má plus. Popisek přitom říká od dávky; orientaci je třeba číst podle skutečného vzorce. Čas jídla používá _formatTime bez toLocal.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-meal-select"></a>
<a id="symbol-0a757532f9eff28e"></a>
### `_RecordTile._showMealPicker.@builder:1.@itemBuilder:1.@onTap:1`

**ID:** `SYMBOL-0a757532f9eff28e` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1880`

```dart
()
```

Vrátí zvolenou událost jídla z panelu.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-MEAL-SELECT: Navigator.pop(ctx,meal). Uložení proběhne až po návratu v _showMealPicker.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-d78715960d1ed9b9"></a>
### `_RecordTile._applyLinkChange`

**ID:** `SYMBOL-d78715960d1ed9b9` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1894`

```dart
Future<void> _applyLinkChange(
    BuildContext context,
    InsulinDoseRow dose,
    MealEventRow? newMeal,
    String? oldMealName,
  )
```

Uloží místní záměr přiřazení a následně obnoví pohled.

**Vstupy, výsledek, účinky a meze:** Před await zachytí lokalizaci,DAO,messenger,cubit. Await ulozitRucniVazbu, spustí sync, zavolá loadData bez čekání a jen při mounted zobrazí hlášku. Bez catch, busy guardu či kontroly generace; success text znamená místní záměr, ne přijetí serverem.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-8f6110a8a677d9d7"></a>
### `_RecordTile._formatTime`

**ID:** `SYMBOL-8f6110a8a677d9d7` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1930`

```dart
String _formatTime(DateTime ts)
```

Vytiskne HH:MM z předaných komponent času.

**Vstupy, výsledek, účinky a meze:** Doplní nuly bez toLocal; UTC vstup se zde může zobrazit jinak než v _TimeChip, který UTC převádí.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-82d315053af35f23"></a>
### `_RecordTile._showMealEditSheet`

**ID:** `SYMBOL-82d315053af35f23` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1937`

```dart
void _showMealEditSheet(BuildContext context, MealEventRow meal)
```

Otevře editor porce a času konkrétní události.

**Vstupy a místní stav:** Parametry jsou `BuildContext context` a `MealEventRow meal`. Pole **Porce** předvyplní hodnotou `meal.portionValue`; proměnná `DateTime ts` začíná časem `meal.eventTime`. Název jídla je zobrazený snímek, editor nepřepisuje recept v katalogu.

**Ovládání a validace:** Editor otevře dlouhý stisk řádku jídla. Porce musí projít `parseLocalizedPositive`: přijme kladné konečné číslo s desetinnou čárkou nebo tečkou; neplatný vstup ukáže chybu a vypne **Uložit**. Datum a čas upravují pouze stav otevřeného panelu. Výběr data má sedmidenní okno do dneška; zrušení kteréhokoli výběru ponechá původní čas. Samotné datum se při ukládání ještě kontroluje samostatně.

**Výsledek a meze:** Metoda vrací `void` a na `Future` otevřeného `showModalBottomSheet` nečeká. Teprve ukládací callback žádá změnu záznamu. Tlačítko **Smazat** zavře panel a předá řízení samostatnému potvrzení smazání; tato revize jeho implementaci neobnovuje. Metoda nemá vlastní režim čekání a vytvořený textový controller zde výslovně neuvolňuje. Otevření nebo zavření panelu samo nedokládá uložení.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-b33c10f1257ac89a"></a>

**Místo otevření (spodní panel)** `UI-b33c10f1257ac89a` · `showModalBottomSheet` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1945`: dlouhý stisk řádku jídla otevře posuvný spodní panel „Upravit jídlo“ s názvem, řádkem data a času, polem Porce a tlačítky Smazat a Uložit. Uložit (zašedlé při neplatné porci) odmítne čas v budoucnosti hláškou, jinak uloží opravu do trvalé fronty, přeplánuje navázanou připomínku, obnoví seznam, zavře panel a spustí synchronizaci; Smazat panel zavře a otevře potvrzení. Zavření panelu nic neuloží.

<a id="symbol-5d00d22f8db4774f"></a>
### `_RecordTile._showMealEditSheet.@builder:1`

**ID:** `SYMBOL-5d00d22f8db4774f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1948`

```dart
(ctx)
```

Připojí lokální stav panelu opravy jídla.

**Vstupy, výsledek, účinky a meze:** StatefulBuilder uchovává controllery a ts v uzávěru; neprovádí zápis.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-68f03f2c8398b686"></a>
### `_RecordTile._showMealEditSheet.@builder:1.@builder:1`

**ID:** `SYMBOL-68f03f2c8398b686` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1949`

```dart
(ctx, setSheet)
```

Sestaví název, čas, porci a akce události jídla.

**Vstupy, výsledek, účinky a meze:** ErrorText pochází z chybaLokalizovanehoCisla; save zakázané při null parseLocalizedPositive. Neobsahuje pole změny jednotky nebo receptu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-017392dbf150b995"></a>
### `_RecordTile._showMealEditSheet.@builder:1.@builder:1.@onTap:1`

**ID:** `SYMBOL-017392dbf150b995` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1968`

```dart
()
```

Vyžádá nový čas události jídla v sedmidenním kalendáři.

**Vstupy, výsledek, účinky a meze:** InitialDate=ts bez ořezu; datum od nyní−7dnů do dneška. Po dni kontrola mounted, potom čas a setSheet bez další kontroly. Starší vstup může být mimo povolený kalendář.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-c630c7f161909d17"></a>

**Místo otevření (výběr data)** `UI-c630c7f161909d17` · `showDatePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1969`: v panelu opravy jídla otevře kalendář posledních 7 dnů předvyplněný původním časem události. Zvolené datum vede na výběr času; zrušení nebo zánik kontextu nic nezmění.

<a id="ui-15171c1ef139440c"></a>

**Místo otevření (výběr času)** `UI-15171c1ef139440c` · `showTimePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1972`: po zvoleném dni otevře výběr hodiny a minuty. Potvrzení přepíše čas jen v otevřeném panelu, zrušení ponechá původní; zapisuje až Uložit.

<a id="symbol-836c6da5fe030187"></a>
### `_RecordTile._showMealEditSheet.@builder:1.@builder:1.@onTap:1.@setSheet:1`

**ID:** `SYMBOL-836c6da5fe030187` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1974`

```dart
()
```

Nahradí rozepsaný čas jídla vybraným datem a minutou.

**Vstupy, výsledek, účinky a meze:** Nový místní DateTime z d/t. Do DB se přenese až po uložení a pětiminutové časové kontrole.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-edc94f16e59e211d"></a>
### `_RecordTile._showMealEditSheet.@builder:1.@builder:1.@onChanged:1`

**ID:** `SYMBOL-edc94f16e59e211d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1986`

```dart
(_)
```

Obnoví validaci při psaní porce.

**Vstupy, výsledek, účinky a meze:** Volá setSheet s prázdným callbackem, controller již obsahuje nový text. Neprovádí vlastní parsing ani výpočet živin.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-a55fa11bcf14ce7d"></a>
### `_RecordTile._showMealEditSheet.@builder:1.@builder:1.@onChanged:1.@setSheet:1`

**ID:** `SYMBOL-a55fa11bcf14ce7d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1986`

```dart
()
```

Vyvolá nové sestavení pole porce bez další změny stavu.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo slouží obnovení errorText a stavu Uložit.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-meal-delete-open"></a>
<a id="symbol-0092558b667823fe"></a>
### `_RecordTile._showMealEditSheet.@builder:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-0092558b667823fe` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1991`

```dart
()
```

Zavře opravu jídla a vyžádá potvrzení jeho smazání.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-MEAL-DELETE-OPEN: pop, _confirmDeleteMeal(context,cubit,meal). Rozepsaná porce se neukládá.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-meal-save"></a>
<a id="symbol-8ee485f89b25cb0c"></a>
### `_RecordTile._showMealEditSheet.@builder:1.@builder:1.@callback:1`

**ID:** `SYMBOL-8ee485f89b25cb0c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2002`

```dart
() async { /* tělo callbacku vynecháno */ }
```

Po kontrole vstupů požádá o místní změnu porce a času a zkusí přizpůsobit připomínku.

**Tvar a vstupy:** Jde o anonymní asynchronní callback bez parametrů; v ukázce je jeho tělo vynecháno. Zdroj nemá výslovnou anotaci návratového typu. Cílová vlastnost `FilledButton.onPressed` přijímá `VoidCallback?`. Obsluha znovu načte porci z controlleru; neplatný výsledek parseru ji ukončí před zápisem. Čas pozdější než nyní plus pět minut odmítne pomocí `chybaCasuJidla` a případně zobrazí hlášku.

**Místní změna:** Na `ulozitUpravuJidla` typu `Future<void>` vyčká. Pomocník žádá transakční změnu porce a času podle `meal.localId` a práci s frontou podle `meal.localUuid`. O vytvoření nebo opravě rozhoduje přítomnost `meal.serverId`, nikoli katalogové `meal.mealId`. Číselný výsledek `Future<int>` z aktualizace se nevyhodnocuje, takže normální dokončení není samostatným důkazem změny konkrétního řádku.

**Návaznosti a chyby:** Až po místním kroku zkusí vyhledat serverovou identitu jídla pro připomínku a vyčká na `onMealEventEdited`. Jen tato navazující část má vlastní `try`/`catch`; dřívější lokální chyba jím obsloužená není. Algoritmus připomínky ani výpočty jídla se touto revizí nepřezkoumávají.

**Návrat do Deníku:** `loadData()` (`Future<void>`) spustí bez čekání, při platném kontextu zavře panel a vyvolá synchronizaci na pozadí, je-li služba registrovaná. Nevyčká na `sync()` (`Future<SyncResult>`) jako na potvrzení serveru. Chybí vlastní zámek opakovaného stisku; zavření panelu není zrušením již zahájené operace ani potvrzením dokončeného obnovení seznamu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-1eae9ee7d7dfd4a7"></a>
### `_RecordTile._confirmDeleteMeal`

**ID:** `SYMBOL-1eae9ee7d7dfd4a7` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2067`

```dart
void _confirmDeleteMeal(BuildContext context, RecordHistoryCubit cubit, MealEventRow meal)
```

Otevře potvrzení odstranění události jídla.

**Vstupy, výsledek, účinky a meze:** Český dialog Zrušit/Smazat; nejde o odstranění katalogového receptu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-91c670da72442d9a"></a>

**Místo otevření (dialog)** `UI-91c670da72442d9a` · `showDialog` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:2068`: tlačítko Smazat z panelu jídla otevře dialog „Smazat jídlo?“ s volbami Zrušit a Smazat. Smazat označí událost jídla jako smazanou pro synchronizaci, zruší na ni navázanou připomínku, obnoví seznam, zavře dialog a spustí synchronizaci; Zrušit nebo zavření nic nemaže. Katalogové jídlo se nemaže.

<a id="symbol-a2078fbe52dfe6f8"></a>
### `_RecordTile._confirmDeleteMeal.@builder:1`

**ID:** `SYMBOL-a2078fbe52dfe6f8` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2068`

```dart
(ctx)
```

Sestaví potvrzení smazání jídla se dvěma akcemi.

**Vstupy, výsledek, účinky a meze:** Builder sám nic nemaže; změnu vlastní callback potvrzení.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-meal-delete-cancel"></a>
<a id="symbol-84692b3666687f7e"></a>
### `_RecordTile._confirmDeleteMeal.@builder:1.@onPressed:1`

**ID:** `SYMBOL-84692b3666687f7e` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2071`

```dart
()
```

Zavře potvrzení jídla beze změny.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-MEAL-DELETE-CANCEL: Navigator.pop(ctx).

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-meal-delete-confirm"></a>
<a id="symbol-0a3e65ae82a7590f"></a>
### `_RecordTile._confirmDeleteMeal.@builder:1.@onPressed:2`

**ID:** `SYMBOL-0a3e65ae82a7590f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2072`

```dart
()
```

Označí událost jídla ke smazání a pokusí se zrušit připomínku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-MEAL-DELETE-CONFIRM: updateFieldsByLocalId isDeletedtrue/syncStatusdeleted/now. Potom samostatný try onMealEventDeleted(UUID), loadData, mounted pop a sync. Chyba připomínky jen log; chyba prvního zápisu se propouští. Nemaže všechny dávky ani katalogový recept.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-18ec4579ccbfadd6"></a>
### `_RecordTile._showInsulinEditSheet`

**ID:** `SYMBOL-18ec4579ccbfadd6` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2107`

```dart
void _showInsulinEditSheet(BuildContext context, InsulinDoseRow dose)
```

Otevře opravu množství, času, typu a označení prostřiku.

**Vstupy, výsledek, účinky a meze:** Amount předvyplní na jedno desetinné místo, v současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) v cs/sk s desetinnou čárkou. Uložení přes `ulozitOpravuDavky` čte čárku i tečku a nad 100 U je zablokované; uložení bez změny čísla (například po změně jen času, typu nebo prostřiku) zapíše zaokrouhlenou hodnotu, takže dávka 2,24 U se uloží jako 2,2 U; množství dávky vstupuje do IOB, které se tím tiše posune nejvýš o 0,05 U na dávku (FIND-D3-898). Typ zachová přes vychoziTypOpravyDavky, isPrime z řádku. Nabídka typů respektuje původní slow/mixed. PizzaLabelVolba se zobrazuje podle původního rapid a !isPrime, zapisuje nezávisle na Uložit. Bez busy guardu a explicitního dispose controlleru.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-ac58cdd02cac295e"></a>

**Místo otevření (spodní panel)** `UI-ac58cdd02cac295e` · `showModalBottomSheet` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:2120`: dlouhý stisk řádku dávky otevře posuvný spodní panel „Upravit inzulín“ s řádkem data a času, polem „Dávka (U)“, volbou „Typ inzulínu“, přepínačem „Průtok pera (priming)“, u rychlé dávky volbou štítku a tlačítky Smazat a Uložit. Uložit (zašedlé při chybě v poli dávky) uloží opravu, při chybě ukáže hlášku a panel nechá otevřený, jinak obnoví seznam, zavře panel a spustí synchronizaci; Smazat panel zavře a vede na potvrzení smazání dávky. Výpočty navazující na dávku tento řádek nehodnotí.

<a id="symbol-cd4a6a1f2ffef44c"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1`

**ID:** `SYMBOL-cd4a6a1f2ffef44c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2123`

```dart
(ctx)
```

Připojí lokální stav editoru dávky.

**Vstupy, výsledek, účinky a meze:** StatefulBuilder pro ts,insulinType,isPrime a controller; žádný zápis do DB.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-1abf516baaeef1d4"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1`

**ID:** `SYMBOL-1abf516baaeef1d4` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2124`

```dart
(ctx, setSheet)
```

Sestaví validovaný číselný vstup a další pole opravy dávky.

**Vstupy, výsledek, účinky a meze:** Chyba množství se ukáže u pole a zakáže save; čas se posoudí až v helperu. Podmínka PizzaLabelVolba čte původní dose, ne rozepsané změny typu/primingu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-f11485238c16b375"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@onTap:1`

**ID:** `SYMBOL-f11485238c16b375` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2142`

```dart
()
```

Vyžádá nové datum a čas dávky v posledních sedmi dnech.

**Vstupy, výsledek, účinky a meze:** Používá initialDate=ts bez ořezu, firstDate=nyní−7dnů,lastDate=nyní. Kontrola mounted jen mezi datovým a časovým pickerem. Nevaliduje budoucí minutu při samotném výběru.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-32e0c7e987310989"></a>

**Místo otevření (výběr data)** `UI-32e0c7e987310989` · `showDatePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:2143`: v panelu opravy dávky otevře kalendář posledních 7 dnů předvyplněný původním časem dávky. Zvolené datum vede na výběr času; zrušení nebo zánik kontextu nic nezmění.

<a id="ui-b8abb96b9910b07b"></a>

**Místo otevření (výběr času)** `UI-b8abb96b9910b07b` · `showTimePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:2146`: po zvoleném dni otevře výběr hodiny a minuty. Potvrzení přepíše čas jen v otevřeném panelu, zrušení ponechá původní; zapisuje až Uložit.

<a id="symbol-90ca772a732389f5"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@onTap:1.@setSheet:1`

**ID:** `SYMBOL-90ca772a732389f5` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2148`

```dart
()
```

Převezme vybranou minutu jako rozepsaný čas dávky.

**Vstupy, výsledek, účinky a meze:** Složí místní DateTime z d/t; uložení ještě vyžaduje samostatnou validaci.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-30f83c03266e780a"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@onChanged:1`

**ID:** `SYMBOL-30f83c03266e780a` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2160`

```dart
(_)
```

Obnoví chybu pole množství při psaní.

**Vstupy, výsledek, účinky a meze:** Controller již nese změnu; prázdný setSheet vynutí nový errorText a enabled save.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-205df2e83fc08216"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@onChanged:1.@setSheet:1`

**ID:** `SYMBOL-205df2e83fc08216` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2160`

```dart
()
```

Obnoví chybu pole množství při psaní.

**Vstupy, výsledek, účinky a meze:** Controller již nese změnu; prázdný setSheet vynutí nový errorText a enabled save.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-6d44cbea15c026ee"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@onChanged:2`

**ID:** `SYMBOL-6d44cbea15c026ee` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2176`

```dart
(v)
```

Převezme zvolený typ inzulinu v rozepsaném editoru.

**Vstupy, výsledek, účinky a meze:** Null výběr ponechá stávající insulinType; jinak nahradí v. Nepřepisuje podtyp.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-6c3e813d447c1c97"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@onChanged:2.@setSheet:1`

**ID:** `SYMBOL-6c3e813d447c1c97` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2176`

```dart
()
```

Převezme zvolený typ inzulinu v rozepsaném editoru.

**Vstupy, výsledek, účinky a meze:** Null výběr ponechá stávající insulinType; jinak nahradí v. Nepřepisuje podtyp.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-a79bcd94f179a535"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@onChanged:3`

**ID:** `SYMBOL-a79bcd94f179a535` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2188`

```dart
(v)
```

Převezme rozepsané označení prostřiku.

**Vstupy, výsledek, účinky a meze:** Nahradí isPrime hodnotou v. DB ani značka ručního odznačení se mění až po Uložit.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-bfeafb80b9021293"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@onChanged:3.@setSheet:1`

**ID:** `SYMBOL-bfeafb80b9021293` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2188`

```dart
()
```

Převezme rozepsané označení prostřiku.

**Vstupy, výsledek, účinky a meze:** Nahradí isPrime hodnotou v. DB ani značka ručního odznačení se mění až po Uložit.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-dose-delete-open"></a>
<a id="symbol-be39465dcc323077"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-be39465dcc323077` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2199`

```dart
()
```

Přejde z rozepsané dávky k potvrzení jejího smazání.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-DOSE-DELETE-OPEN: pop editoru, unawaited _confirmDeleteInsulin. Množství ani jiná rozepsaná pole se před smazáním neukládají.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-dose-save"></a>
<a id="symbol-fa7298e623668923"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@callback:1`

**ID:** `SYMBOL-fa7298e623668923` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2210`

```dart
()
```

Uloží opravu dávky a naváže případnou značku ruční změny prostřiku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-DOSE-SAVE: await ulozitOpravuDavky; text chyby→mounted snackbar a return. Při změně isPrime spustí unawaited recordManualPrimeChange a po úspěchu obnovu značek. Pak loadData,mounted pop,sync. Následná značka není součástí transakce opravy a její Future zde nemá onError; chyba jejího uložení může zachovat ochranu proti autooznačení jinak, než odpovídá UI.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-de3af48ed01ef80e"></a>
### `_RecordTile._showInsulinEditSheet.@builder:1.@builder:1.@callback:1.@then:1`

**ID:** `SYMBOL-de3af48ed01ef80e` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2240`

```dart
(_)
```

Po uložení ruční změny prostřiku požádá o obnovení značek.

**Vstupy, výsledek, účinky a meze:** Deleguje onZmenaProstriku; nezaručuje dokončení této větve před zavřením editoru nebo syncem.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-d158cdf4dc81d15b"></a>
### `_RecordTile._confirmDeleteInsulin`

**ID:** `SYMBOL-d158cdf4dc81d15b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:2258`

```dart
Future<void> _confirmDeleteInsulin(
    BuildContext context,
    RecordHistoryCubit cubit,
    InsulinDoseRow dose,
  )
```

Po sdíleném potvrzení smaže místní dávku a spustí navazující obnovu.

**Vstupy, výsledek, účinky a meze:** Await potvrditSmazaniDavky, false return; await smazatDavkuZHistorie s registrovaným DAO, loadData bez await, sync. Dialog již skončil před DB změnou. Chybí vlastní catch/generační kontrola či nová kontrola kandidáta.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).
