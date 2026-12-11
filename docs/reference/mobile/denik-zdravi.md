# Reference zobrazení a oprav tlaku, HbA1c a váhy

[Celá reference Deníku](denik.md) · [Technická příručka](../../technika/denik-zaznamy.md) · [Návod](../../uzivatel/denik.md)

Vlastník: mobil / Deník. Tato část obsahuje 39 z celkových 208 definic stránky. Přezkum k 22. říjnu 2026: původní kód se od sady 69 kontrol z 20. října nezměnil. Úprava `0e3e13f3d` z 31. října 2026 (současný kód repozitáře, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) mění jen předvyplnění oprav HbA1c a váhy; popisují ji jejich karty. Vymezení vykonaných helperů a callbacků je v technickém průchodu; zbytek je ověřen čtením. Žádný skutečný Flutter/SQL průchod se tím neprohlašuje. Přezkum k 12. listopadu 2026 (HEAD `069fd592f`): polohy karet s platnou deklarací odpovídají současnému kódu. Od přezkumu z 22. října přibyly v tomto souboru desetinná čárka podle jazyka (`1d4fc0e26`, `87bf6015d`, `0e3e13f3d`), úprava a smazání ruční glykémie (`85720ba58`) a barvy z tématu (`a570ad11f`, `30330677f`, `e4b3ed315`). Všechny kromě `e4b3ed315` jsou i ve vydaném APK 1.44.0+58; `e4b3ed315` mění jen barvy a je v sestaveních od 1.45.0+59 včetně 1.46.0+60; u majitele bylo podle evidence 17. 11. 2026 nainstalované 1.46.2+62, které ji také obsahuje ([evidence vydání](../../zmeny/vydani.md)).

## Modul `mobile/lib/presentation/pages/record_history/record_history_page.dart`

<a id="symbol-0990a3afe3599033"></a>
### `_RecordTile._buildBPTile`

**ID:** `SYMBOL-0990a3afe3599033` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:997`

```dart
Widget _buildBPTile(BuildContext context, BloodPressureRow bp)
```

Zobrazí tlak, případný puls a poznámku s místní barevnou klasifikací.

**Vstupy, výsledek, účinky a meze:** mmHg: systolic>=140 nebo diastolic>=90 dostane barvu `gb.bad` (červený tón); jinak >=130 nebo>=80 `gb.warn` (oranžový); jinak systolic>=120 `gb.gluHigh` (žlutý); jinak `gb.good` (zelený). Barvy bere z tématu aplikace, takže se tón liší mezi tmavým a světlým režimem; prahy a pořadí zůstávají (R8-C3, `30330677f`, je i ve vydaném APK 1.44.0+58). Nejde o individuální cíl ani úplnou diagnostiku. Puls v bpm, poznámka trim, čas přes TimeChip. Dlouhý stisk otevírá editor.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-bp-edit-open"></a>
<a id="symbol-e2837a084623449b"></a>
### `_RecordTile._buildBPTile.@onLongPress:1`

**ID:** `SYMBOL-e2837a084623449b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1026`

```dart
()
```

Otevře opravu záznamu krevního tlaku.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-BP-EDIT-OPEN: deleguje _showBPEditSheet s aktuálním řádkem; zatím nic nezapisuje.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-588883df8c84e078"></a>
### `_RecordTile._showBPEditSheet`

**ID:** `SYMBOL-588883df8c84e078` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1030`

```dart
void _showBPEditSheet(BuildContext context, BloodPressureRow bp)
```

Otevře panel opravy krevního tlaku s původními hodnotami.

**Vstupy, výsledek, účinky a meze:** Pole: systolický a diastolický tlak, nepovinný puls; bez pole poznámky. Vlastní TextEditingController a lokální ts v uzávěru. Panel se přizpůsobí klávesnici, nemá vlastní busy guard ani souhrn chyb zápisu. Nečeká na zavření showModalBottomSheet a explicitní dispose zde vytvořených controllerů chybí.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-038b95134ef5c153"></a>

**Místo otevření (spodní panel)** `UI-038b95134ef5c153` · `showModalBottomSheet` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1037`: dlouhý stisk dlaždice tlaku otevře posuvný spodní panel „Upravit krevní tlak“ s řádkem data a času, poli Systolický, Diastolický a Puls a tlačítky Smazat a Uložit. Uložit zapíše opravu do místní tabulky, obnoví seznam a panel zavře; Smazat panel zavře a otevře potvrzení smazání. Zavření panelu nic neuloží.

<a id="symbol-933c993a76dc51a6"></a>
### `_RecordTile._showBPEditSheet.@builder:1`

**ID:** `SYMBOL-933c993a76dc51a6` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1040`

```dart
(ctx)
```

Připojí lokální překreslování panelu krevního tlaku.

**Vstupy, výsledek, účinky a meze:** Vrací StatefulBuilder, zachycuje původní řádek, controllery a ts. Sám žádné hodnoty neukládá.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-3720b16cb4801e6c"></a>
### `_RecordTile._showBPEditSheet.@builder:1.@builder:1`

**ID:** `SYMBOL-3720b16cb4801e6c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1041`

```dart
(ctx, setSheet)
```

Sestaví pole, výběr času a akce opravy krevního tlaku.

**Vstupy, výsledek, účinky a meze:** Obsahuje systolický a diastolický tlak, nepovinný puls; bez pole poznámky; Smazat zavře editor a otevře potvrzení, Uložit má vlastní asynchronní callback. Validace se nepromítá do samostatného errorText.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-ae3689f961868f4c"></a>
### `_RecordTile._showBPEditSheet.@builder:1.@builder:1.@onTap:1`

**ID:** `SYMBOL-ae3689f961868f4c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1057`

```dart
()
```

Vyžádá nové datum a čas záznamu krevního tlaku.

**Vstupy, výsledek, účinky a meze:** Kalendář nabízí posledních 30 dnů; initialDate je původní ts bez ořezu. Po datu kontrola null/mounted, potom čas; při null čase nic. Před setSheet po časovém dialogu už nový mounted guard není. Místní DateTime se složí z komponent.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-8bc0f0831922d359"></a>

**Místo otevření (výběr data)** `UI-8bc0f0831922d359` · `showDatePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1058`: v panelu opravy tlaku otevře kalendář posledních 30 dnů předvyplněný původním časem záznamu. Zvolené datum vede na výběr času; zrušení nebo zánik kontextu panelu nic nezmění.

<a id="ui-bdb7f48946831126"></a>

**Místo otevření (výběr času)** `UI-bdb7f48946831126` · `showTimePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1064`: po zvoleném dni otevře výběr hodiny a minuty. Potvrzení přepíše čas jen v otevřeném panelu, zrušení ponechá původní; zapisuje až Uložit.

<a id="symbol-386edefd2bc2c4a9"></a>
### `_RecordTile._showBPEditSheet.@builder:1.@builder:1.@onTap:1.@setSheet:1`

**ID:** `SYMBOL-386edefd2bc2c4a9` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1069`

```dart
()
```

Převezme zvolené datum a minutu do rozepsaného editoru.

**Vstupy, výsledek, účinky a meze:** Změní pouze ts z komponent d a t pro krevního tlaku; sekundy vynechá, do databáze zapíše až Uložit.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-bp-delete-open"></a>
<a id="symbol-e022602a4f56907b"></a>
### `_RecordTile._showBPEditSheet.@builder:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-e022602a4f56907b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1093`

```dart
()
```

Přejde z opravy krevního tlaku k potvrzení odstranění.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-BP-DELETE-OPEN: Navigator.pop(ctx) a _confirmDeleteBP(context,cubit,row). Rozepsaná pole se neukládají.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-bp-save"></a>
<a id="symbol-4d91e145d764514d"></a>
### `_RecordTile._showBPEditSheet.@builder:1.@builder:1.@onPressed:2`

**ID:** `SYMBOL-4d91e145d764514d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1103`

```dart
()
```

Uloží opravené hodnoty krevního tlaku do místního DAO.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-BP-SAVE: int.tryParse pro systolic/diastolic; null bez hlášky return. Puls nečitelný→null. Neověřuje kladnost, fyziologické meze ani pořadí tlaků. Zapíše systolic,diastolic,pulse,timestamp. BloodPressureDao.updateByLocalId dostane pending_update při serverId!=null, jinak pending a nový updatedAtLocal. Potom cubit.loadData bez await, při mounted zavře panel. Nemá catch ani okamžitý _spustitSyncNaPozadi; DB Future se čeká. Prázdná poznámka u HbA1c/váhy→null, mezery se netrimují.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-e47a7b244cacebde"></a>
### `_RecordTile._confirmDeleteBP`

**ID:** `SYMBOL-e47a7b244cacebde` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1133`

```dart
void _confirmDeleteBP(
      BuildContext context, RecordHistoryCubit cubit, BloodPressureRow bp,)
```

Vyžádá výslovné potvrzení smazání záznamu krevního tlaku.

**Vstupy, výsledek, účinky a meze:** showDialog s českým nadpisem a Zrušit/Smazat. Sám nečeká na výsledek dialogu; změnu provádí callback Smazat.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-4786401b657d9026"></a>

**Místo otevření (dialog)** `UI-4786401b657d9026` · `showDialog` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1135`: tlačítko Smazat z panelu tlaku otevře dialog „Smazat záznam TK?“ s volbami Zrušit a Smazat. Smazat označí záznam jako smazaný, obnoví seznam a dialog zavře; Zrušit nebo zavření nic nemaže.

<a id="symbol-4db94c27b637003b"></a>
### `_RecordTile._confirmDeleteBP.@builder:1`

**ID:** `SYMBOL-4db94c27b637003b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1137`

```dart
(ctx)
```

Sestaví potvrzovací dialog pro odstranění krevního tlaku.

**Vstupy, výsledek, účinky a meze:** Zrušit jen pop, Smazat asynchronně označí místní záznam. Texty jsou přímo česky, bez samostatného zobrazení chyby.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-bp-delete-cancel"></a>
<a id="symbol-c9e405a981eabebe"></a>
### `_RecordTile._confirmDeleteBP.@builder:1.@onPressed:1`

**ID:** `SYMBOL-c9e405a981eabebe` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1141`

```dart
()
```

Zavře potvrzení krevního tlaku bez změny.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-BP-DELETE-CANCEL: Navigator.pop(ctx); nevolá DAO.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-bp-delete-confirm"></a>
<a id="symbol-3edbe36e6088f2ec"></a>
### `_RecordTile._confirmDeleteBP.@builder:1.@onPressed:2`

**ID:** `SYMBOL-3edbe36e6088f2ec` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1144`

```dart
()
```

Označí místní záznam krevního tlaku ke smazání.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-BP-DELETE-CONFIRM: await BloodPressureDao.markDeleted(localId), cubit.loadData bez await a pop jen při mounted. Bez vlastní síťové synchronizace, busy guardu či catch. Význam tombstone definuje příslušné DAO.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-77fc9dc7abb22c17"></a>
### `_RecordTile._buildHba1cTile`

**ID:** `SYMBOL-77fc9dc7abb22c17` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1157`

```dart
Widget _buildHba1cTile(BuildContext context, Hba1cRow r)
```

Zobrazí HbA1c v procentech a pevnou barvu podle hodnoty.

**Vstupy, výsledek, účinky a meze:** Jedno desetinné místo přes [`mmolUi`](jednotky-a-desetinna-carka.md#symbol-9882ecce8f927d8a) (desetinná čárka podle jazyka aplikace); <7 zelená, od 7 do<8 oranžová, od 8 červená. Poznámka trim a čas measuredAt. Komentář s ADA není samostatným důkazem vhodnosti osobního cíle. Otevírá editor dlouhým stiskem.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-hba1c-edit-open"></a>
<a id="symbol-c3f95be68082c05f"></a>
### `_RecordTile._buildHba1cTile.@onLongPress:1`

**ID:** `SYMBOL-c3f95be68082c05f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1175`

```dart
()
```

Otevře opravu záznamu HbA1c.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-HBA1C-EDIT-OPEN: deleguje _showHba1cEditSheet s aktuálním řádkem; zatím nic nezapisuje.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-0e75accd20aa688e"></a>
### `_RecordTile._showHba1cEditSheet`

**ID:** `SYMBOL-0e75accd20aa688e` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1179`

```dart
void _showHba1cEditSheet(BuildContext context, Hba1cRow r)
```

Otevře panel opravy HbA1c s původními hodnotami.

**Vstupy, výsledek, účinky a meze:** Pole: hodnota v%, poznámka a measuredAt. Hodnota je předvyplněná na jedno desetinné místo, v současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) v cs/sk s desetinnou čárkou. Uložit čte text přes `replaceAll(',', '.')` a `double.tryParse`, takže čárka i tečka dají stejné číslo; nečitelný text nebo hodnota mimo 3–20 se bez hlášky neuloží. Uložení bez změny čísla zapíše zaokrouhlenou hodnotu (FIND-D3-898). Vlastní TextEditingController a lokální ts v uzávěru. Panel se přizpůsobí klávesnici, nemá vlastní busy guard ani souhrn chyb zápisu. Nečeká na zavření showModalBottomSheet a explicitní dispose zde vytvořených controllerů chybí.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-8f8562900d994b8f"></a>

**Místo otevření (spodní panel)** `UI-8f8562900d994b8f` · `showModalBottomSheet` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1188`: dlouhý stisk dlaždice HbA1c otevře posuvný spodní panel „Upravit HbA1c“ s řádkem data a času, polem hodnoty, poznámkou a tlačítky Smazat a Uložit. Uložit při platné hodnotě zapíše opravu, obnoví seznam a panel zavře; Smazat panel zavře a otevře potvrzení. Zavření panelu nic neuloží.

<a id="symbol-35133f4a08c672d7"></a>
### `_RecordTile._showHba1cEditSheet.@builder:1`

**ID:** `SYMBOL-35133f4a08c672d7` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1191`

```dart
(ctx)
```

Připojí lokální překreslování panelu HbA1c.

**Vstupy, výsledek, účinky a meze:** Vrací StatefulBuilder, zachycuje původní řádek, controllery a ts. Sám žádné hodnoty neukládá.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-b4e9c560bcb3282a"></a>
### `_RecordTile._showHba1cEditSheet.@builder:1.@builder:1`

**ID:** `SYMBOL-b4e9c560bcb3282a` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1192`

```dart
(ctx, setSheet)
```

Sestaví pole, výběr času a akce opravy HbA1c.

**Vstupy, výsledek, účinky a meze:** Obsahuje hodnota v%, poznámka a measuredAt; Smazat zavře editor a otevře potvrzení, Uložit má vlastní asynchronní callback. Validace se nepromítá do samostatného errorText.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-a1036a61aafadf84"></a>
### `_RecordTile._showHba1cEditSheet.@builder:1.@builder:1.@onTap:1`

**ID:** `SYMBOL-a1036a61aafadf84` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1206`

```dart
()
```

Vyžádá nové datum a čas záznamu HbA1c.

**Vstupy, výsledek, účinky a meze:** Kalendář nabízí od 1.1.2000 do dneška; initialDate je původní ts bez ořezu. Po datu kontrola null/mounted, potom čas; při null čase nic. Před setSheet po časovém dialogu už nový mounted guard není. Místní DateTime se složí z komponent.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-e12985ffab98263c"></a>

**Místo otevření (výběr data)** `UI-e12985ffab98263c` · `showDatePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1207`: v panelu opravy HbA1c otevře kalendář od roku 2000 do dneška předvyplněný původním časem. Zvolené datum vede na výběr času; zrušení nebo zánik kontextu nic nezmění.

<a id="ui-c74dd85149252d6a"></a>

**Místo otevření (výběr času)** `UI-c74dd85149252d6a` · `showTimePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1213`: po zvoleném dni otevře výběr hodiny a minuty. Potvrzení přepíše čas jen v otevřeném panelu, zrušení ponechá původní; zapisuje až Uložit.

<a id="symbol-01f717fd23305d5c"></a>
### `_RecordTile._showHba1cEditSheet.@builder:1.@builder:1.@onTap:1.@setSheet:1`

**ID:** `SYMBOL-01f717fd23305d5c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1217`

```dart
()
```

Převezme zvolené datum a minutu do rozepsaného editoru.

**Vstupy, výsledek, účinky a meze:** Změní pouze ts z komponent d a t pro HbA1c; sekundy vynechá, do databáze zapíše až Uložit.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-hba1c-delete-open"></a>
<a id="symbol-0fc3bc6f37626cee"></a>
### `_RecordTile._showHba1cEditSheet.@builder:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-0fc3bc6f37626cee` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1235`

```dart
()
```

Přejde z opravy HbA1c k potvrzení odstranění.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-HBA1C-DELETE-OPEN: Navigator.pop(ctx) a _confirmDeleteHba1c(context,cubit,row). Rozepsaná pole se neukládají.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-hba1c-save"></a>
<a id="symbol-9728ab4ab48f9698"></a>
### `_RecordTile._showHba1cEditSheet.@builder:1.@builder:1.@onPressed:2`

**ID:** `SYMBOL-9728ab4ab48f9698` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1245`

```dart
()
```

Uloží opravené hodnoty HbA1c do místního DAO.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-HBA1C-SAVE: double.tryParse s nahrazenou čárkou, null nebo<3 nebo>20 bez hlášky return. Přesné 3 a20 procházejí; chybí isFinite a NaN se těmto nerovnostem vyhne. Zapíše value,note,measuredAt. Hba1cDao.updateByLocalId dostane pending_update při serverId!=null, jinak pending a nový updatedAtLocal. Potom cubit.loadData bez await, při mounted zavře panel. Nemá catch ani okamžitý _spustitSyncNaPozadi; DB Future se čeká. Prázdná poznámka u HbA1c/váhy→null, mezery se netrimují.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-00fe244f177e57e1"></a>
### `_RecordTile._confirmDeleteHba1c`

**ID:** `SYMBOL-00fe244f177e57e1` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1272`

```dart
void _confirmDeleteHba1c(
      BuildContext context, RecordHistoryCubit cubit, Hba1cRow r,)
```

Vyžádá výslovné potvrzení smazání záznamu HbA1c.

**Vstupy, výsledek, účinky a meze:** showDialog s českým nadpisem a Zrušit/Smazat. Sám nečeká na výsledek dialogu; změnu provádí callback Smazat.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-f18d95ff59542602"></a>

**Místo otevření (dialog)** `UI-f18d95ff59542602` · `showDialog` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1274`: tlačítko Smazat z panelu HbA1c otevře dialog „Smazat záznam HbA1c?“ s volbami Zrušit a Smazat. Smazat označí záznam jako smazaný, obnoví seznam a dialog zavře; Zrušit nebo zavření nic nemaže.

<a id="symbol-d4fefc5df7823f70"></a>
### `_RecordTile._confirmDeleteHba1c.@builder:1`

**ID:** `SYMBOL-d4fefc5df7823f70` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1276`

```dart
(ctx)
```

Sestaví potvrzovací dialog pro odstranění HbA1c.

**Vstupy, výsledek, účinky a meze:** Zrušit jen pop, Smazat asynchronně označí místní záznam. Texty jsou přímo česky, bez samostatného zobrazení chyby.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-hba1c-delete-cancel"></a>
<a id="symbol-790b9d02a6491639"></a>
### `_RecordTile._confirmDeleteHba1c.@builder:1.@onPressed:1`

**ID:** `SYMBOL-790b9d02a6491639` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1280`

```dart
()
```

Zavře potvrzení HbA1c bez změny.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-HBA1C-DELETE-CANCEL: Navigator.pop(ctx); nevolá DAO.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-hba1c-delete-confirm"></a>
<a id="symbol-940f21d9f023d50f"></a>
### `_RecordTile._confirmDeleteHba1c.@builder:1.@onPressed:2`

**ID:** `SYMBOL-940f21d9f023d50f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1283`

```dart
()
```

Označí místní záznam HbA1c ke smazání.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-HBA1C-DELETE-CONFIRM: await Hba1cDao.markDeleted(localId), cubit.loadData bez await a pop jen při mounted. Bez vlastní síťové synchronizace, busy guardu či catch. Význam tombstone definuje příslušné DAO.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-15134af50c0d1efc"></a>
### `_RecordTile._buildWeightTile`

**ID:** `SYMBOL-15134af50c0d1efc` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1296`

```dart
Widget _buildWeightTile(BuildContext context, WeightRow r)
```

Zobrazí váhu v kg, poznámku a datum měření.

**Vstupy, výsledek, účinky a meze:** Jedno desetinné místo přes [`mmolUi`](jednotky-a-desetinna-carka.md#symbol-9882ecce8f927d8a) (desetinná čárka podle jazyka aplikace). Ikona je neutrální, bez hodnocení váhového rizika: v současném kódu má barvu `text2` z tématu, v předchozím APK 1.44.0+58 ještě pevnou `Colors.blueGrey` (změna `e4b3ed315` je v sestaveních od 1.45.0+59 včetně 1.46.0+60; 17. 11. 2026 bylo u majitele nainstalované 1.46.2+62, které ji také obsahuje). Poznámku trimuje pouze pro výpis, editor má původní hodnotu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-weight-edit-open"></a>
<a id="symbol-6b256a7ad5c259a8"></a>
### `_RecordTile._buildWeightTile.@onLongPress:1`

**ID:** `SYMBOL-6b256a7ad5c259a8` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1308`

```dart
()
```

Otevře opravu záznamu váhy.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-WEIGHT-EDIT-OPEN: deleguje _showWeightEditSheet s aktuálním řádkem; zatím nic nezapisuje.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-e8f3dff7009a7f3f"></a>
### `_RecordTile._showWeightEditSheet`

**ID:** `SYMBOL-e8f3dff7009a7f3f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1312`

```dart
void _showWeightEditSheet(BuildContext context, WeightRow r)
```

Otevře panel opravy váhy s původními hodnotami.

**Vstupy, výsledek, účinky a meze:** Pole: hodnota vkg, poznámka a measuredAt. Hodnota je předvyplněná na jedno desetinné místo, v současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) v cs/sk s desetinnou čárkou. Uložit čte text přes `replaceAll(',', '.')` a `double.tryParse`, takže čárka i tečka dají stejné číslo; nečitelný text nebo hodnota mimo 20–300 se bez hlášky neuloží. Uložení bez změny čísla zapíše zaokrouhlenou hodnotu (FIND-D3-898). Vlastní TextEditingController a lokální ts v uzávěru. Panel se přizpůsobí klávesnici, nemá vlastní busy guard ani souhrn chyb zápisu. Nečeká na zavření showModalBottomSheet a explicitní dispose zde vytvořených controllerů chybí.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-84139e9c488b122f"></a>

**Místo otevření (spodní panel)** `UI-84139e9c488b122f` · `showModalBottomSheet` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1321`: dlouhý stisk dlaždice váhy otevře posuvný spodní panel „Upravit váhu“ s řádkem data a času, polem hodnoty, poznámkou a tlačítky Smazat a Uložit. Uložit při platné hodnotě zapíše opravu, obnoví seznam a panel zavře; Smazat panel zavře a otevře potvrzení. Zavření panelu nic neuloží.

<a id="symbol-9145f530f4832cc5"></a>
### `_RecordTile._showWeightEditSheet.@builder:1`

**ID:** `SYMBOL-9145f530f4832cc5` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1324`

```dart
(ctx)
```

Připojí lokální překreslování panelu váhy.

**Vstupy, výsledek, účinky a meze:** Vrací StatefulBuilder, zachycuje původní řádek, controllery a ts. Sám žádné hodnoty neukládá.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-59045177c3a4d498"></a>
### `_RecordTile._showWeightEditSheet.@builder:1.@builder:1`

**ID:** `SYMBOL-59045177c3a4d498` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1325`

```dart
(ctx, setSheet)
```

Sestaví pole, výběr času a akce opravy váhy.

**Vstupy, výsledek, účinky a meze:** Obsahuje hodnota vkg, poznámka a measuredAt; Smazat zavře editor a otevře potvrzení, Uložit má vlastní asynchronní callback. Validace se nepromítá do samostatného errorText.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-9d76c0104f997d71"></a>
### `_RecordTile._showWeightEditSheet.@builder:1.@builder:1.@onTap:1`

**ID:** `SYMBOL-9d76c0104f997d71` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1339`

```dart
()
```

Vyžádá nové datum a čas záznamu váhy.

**Vstupy, výsledek, účinky a meze:** Kalendář nabízí od 1.1.2000 do dneška; initialDate je původní ts bez ořezu. Po datu kontrola null/mounted, potom čas; při null čase nic. Před setSheet po časovém dialogu už nový mounted guard není. Místní DateTime se složí z komponent.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-3199828168e771bf"></a>

**Místo otevření (výběr data)** `UI-3199828168e771bf` · `showDatePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1340`: v panelu opravy váhy otevře kalendář od roku 2000 do dneška předvyplněný původním časem. Zvolené datum vede na výběr času; zrušení nebo zánik kontextu nic nezmění.

<a id="ui-a1422b015fdc6c16"></a>

**Místo otevření (výběr času)** `UI-a1422b015fdc6c16` · `showTimePicker` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1346`: po zvoleném dni otevře výběr hodiny a minuty. Potvrzení přepíše čas jen v otevřeném panelu, zrušení ponechá původní; zapisuje až Uložit.

<a id="symbol-3c094c9fa80288d2"></a>
### `_RecordTile._showWeightEditSheet.@builder:1.@builder:1.@onTap:1.@setSheet:1`

**ID:** `SYMBOL-3c094c9fa80288d2` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1350`

```dart
()
```

Převezme zvolené datum a minutu do rozepsaného editoru.

**Vstupy, výsledek, účinky a meze:** Změní pouze ts z komponent d a t pro váhy; sekundy vynechá, do databáze zapíše až Uložit.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-weight-delete-open"></a>
<a id="symbol-635bde494ff1cb06"></a>
### `_RecordTile._showWeightEditSheet.@builder:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-635bde494ff1cb06` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1368`

```dart
()
```

Přejde z opravy váhy k potvrzení odstranění.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-WEIGHT-DELETE-OPEN: Navigator.pop(ctx) a _confirmDeleteWeight(context,cubit,row). Rozepsaná pole se neukládají.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-weight-save"></a>
<a id="symbol-eab81e06390e067a"></a>
### `_RecordTile._showWeightEditSheet.@builder:1.@builder:1.@onPressed:2`

**ID:** `SYMBOL-eab81e06390e067a` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1378`

```dart
()
```

Uloží opravené hodnoty váhy do místního DAO.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-WEIGHT-SAVE: double.tryParse s nahrazenou čárkou, null nebo<20 nebo>300 bez hlášky return. Přesné 20 a300 procházejí; chybí isFinite a NaN se těmto nerovnostem vyhne. Zapíše value,note,measuredAt. WeightDao.updateByLocalId dostane pending_update při serverId!=null, jinak pending a nový updatedAtLocal. Potom cubit.loadData bez await, při mounted zavře panel. Nemá catch ani okamžitý _spustitSyncNaPozadi; DB Future se čeká. Prázdná poznámka u HbA1c/váhy→null, mezery se netrimují.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-1a3cfd320029493b"></a>
### `_RecordTile._confirmDeleteWeight`

**ID:** `SYMBOL-1a3cfd320029493b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1405`

```dart
void _confirmDeleteWeight(
      BuildContext context, RecordHistoryCubit cubit, WeightRow r,)
```

Vyžádá výslovné potvrzení smazání záznamu váhy.

**Vstupy, výsledek, účinky a meze:** showDialog s českým nadpisem a Zrušit/Smazat. Sám nečeká na výsledek dialogu; změnu provádí callback Smazat.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-2699a36cda09ea45"></a>

**Místo otevření (dialog)** `UI-2699a36cda09ea45` · `showDialog` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:1407`: tlačítko Smazat z panelu váhy otevře dialog „Smazat záznam váhy?“ s volbami Zrušit a Smazat. Smazat označí záznam jako smazaný, obnoví seznam a dialog zavře; Zrušit nebo zavření nic nemaže.

<a id="symbol-6f1ab6303f0205e3"></a>
### `_RecordTile._confirmDeleteWeight.@builder:1`

**ID:** `SYMBOL-6f1ab6303f0205e3` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1409`

```dart
(ctx)
```

Sestaví potvrzovací dialog pro odstranění váhy.

**Vstupy, výsledek, účinky a meze:** Zrušit jen pop, Smazat asynchronně označí místní záznam. Texty jsou přímo česky, bez samostatného zobrazení chyby.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-weight-delete-cancel"></a>
<a id="symbol-6aeb9c1139d74e00"></a>
### `_RecordTile._confirmDeleteWeight.@builder:1.@onPressed:1`

**ID:** `SYMBOL-6aeb9c1139d74e00` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1413`

```dart
()
```

Zavře potvrzení váhy bez změny.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-WEIGHT-DELETE-CANCEL: Navigator.pop(ctx); nevolá DAO.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-weight-delete-confirm"></a>
<a id="symbol-fadedf590c4fac1c"></a>
### `_RecordTile._confirmDeleteWeight.@builder:1.@onPressed:2`

**ID:** `SYMBOL-fadedf590c4fac1c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:1416`

```dart
()
```

Označí místní záznam váhy ke smazání.

**Vstupy, výsledek, účinky a meze:** UI-HISTORY-WEIGHT-DELETE-CONFIRM: await WeightDao.markDeleted(localId), cubit.loadData bez await a pop jen při mounted. Bez vlastní síťové synchronizace, busy guardu či catch. Význam tombstone definuje příslušné DAO.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).
