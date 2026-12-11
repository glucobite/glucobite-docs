# Reference helperů oprav, vazeb a popisků Deníku

[Celá reference Deníku](denik.md) · [Technická příručka](../../technika/denik-zaznamy.md) · [Návod](../../uzivatel/denik.md)

Vlastník: mobil / Deník. Tato část obsahuje 33 z celkových 208 definic stránky. Přezkum k 22. říjnu 2026: původní kód se od sady 69 kontrol z 20. října nezměnil. Dne 31. října 2026 doplněny dvě definice čtení množství léčby hypo ([`chybaMnozstviLecbyHypo`](#symbol-2e4ab6d95637c696), [`mnozstviLecbyHypoZTextu`](#symbol-846bd77f43afb584)) z úpravy `0e3e13f3d` v současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)); počet 208 se vztahuje k přezkumu z 22. října. Vymezení vykonaných helperů a callbacků je v technickém průchodu; zbytek je ověřen čtením. Žádný skutečný Flutter/SQL průchod se tím neprohlašuje. Přezkum k 12. listopadu 2026 (HEAD `069fd592f`): polohy karet s platnou deklarací odpovídají současnému kódu. Od přezkumu z 22. října přibyly v tomto souboru desetinná čárka podle jazyka (`1d4fc0e26`, `87bf6015d`, `0e3e13f3d`), úprava a smazání ruční glykémie (`85720ba58`) a barvy z tématu (`a570ad11f`, `30330677f`, `e4b3ed315`). Všechny kromě `e4b3ed315` jsou i ve vydaném APK 1.44.0+58; `e4b3ed315` mění jen barvy a je v sestaveních od 1.45.0+59 včetně 1.46.0+60; u majitele bylo podle evidence 17. 11. 2026 nainstalované 1.46.2+62, které ji také obsahuje ([evidence vydání](../../zmeny/vydani.md)).

## Modul `mobile/lib/presentation/pages/record_history/record_history_page.dart`

<a id="symbol-0b9e9086665cceb9"></a>
### `chybaOpravyDavky`

**ID:** `SYMBOL-0b9e9086665cceb9` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:49`

```dart
String? chybaOpravyDavky(String text, AppLocalizations l10n)
```

Vrátí chybu číselného pole opravy dávky nebo null.

**Vstupy, výsledek, účinky a meze:** Předá text společnému validátoru, znovu načte konečné kladné číslo s čárkou/tečkou a odmítne >100 U. Přesně 100 U prochází. Prázdné, nula a NaN neprojdou parserem. Neřeší čas ani krok fyzického pera. Používá pole i ukládací helper. Hlášku neplatného čísla bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z getteru `neplatneCisloHlaska`, tedy z ARB `invalidPositiveNumber` v jazyce aplikace (česky beze změny „Zadejte kladné číslo, např. 0,5“); APK 1.46.2+62 (nainstalované 17. 11. 2026) vrací pevnou českou konstantu `kNeplatneCisloHlaska`.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-2e4ab6d95637c696"></a>
### `chybaMnozstviLecbyHypo`

**ID:** `SYMBOL-2e4ab6d95637c696` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:62`

```dart
String? chybaMnozstviLecbyHypo(String text)
```

Vrátí chybu pole Množství v úpravě léčby hypo, nebo null, když je text čitelný.

**Vstupy, výsledek, účinky a meze:** V současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, starší APK 1.41.0+55 ji nemá; viz [evidence vydání](../../zmeny/vydani.md)) volá `chybaLokalizovanehoCisla` s `prazdnePovoleno: true` a `nulaPovolena: true`. Prázdný text nebo jen mezery jsou v pořádku (množství neuvedeno), stejně jako `0`. Čárka i tečka projdou („2,5“ i „2.5“), stejně jako „,5“. Hlášku `Zadejte kladné číslo, např. 0,5` vrátí pro záporné číslo, „abc“, „NaN“, „1,2.3“, „12,“, mezeru uvnitř čísla a zápis s exponentem. Hláška je pevně česká a mluví o kladném čísle, přestože nula projde. Horní mez nemá, serverová oprava ale přijímá nejvýš 100 (FIND-D3-897). Bez vedlejších účinků. Volá ji pole Množství (`errorText`) a podmínka tlačítka Uložit v [editoru léčby hypo](denik-rescue-a-glykemie.md#ui-history-rescue-save).

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-846bd77f43afb584"></a>
### `mnozstviLecbyHypoZTextu`

**ID:** `SYMBOL-846bd77f43afb584` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:73`

```dart
double? mnozstviLecbyHypoZTextu(String text)
```

Převede text pole Množství v úpravě léčby hypo na hodnotu k uložení.

**Vstupy, výsledek, účinky a meze:** V současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)): prázdný text nebo jen mezery dají null (množství neuvedeno); jinak `parseLocalizedNumber(text, nulaPovolena: true)`, takže „2,5“ i „2.5“ dají 2.5 a „0“ dá 0.0. Pro nečitelný text by vrátila také null. Editor ji proto volá až tehdy, když [`chybaMnozstviLecbyHypo`](#symbol-2e4ab6d95637c696) vrátí null, a nečitelný text se k ní nedostane. Hodnotu nezaokrouhluje ani neomezuje shora. Bez vedlejších účinků.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-3db112410c2aae17"></a>
### `pocatecniRozsahKalendare`

**ID:** `SYMBOL-3db112410c2aae17` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:78`

```dart
DateTimeRange? pocatecniRozsahKalendare({
  required DateTime od,
  required DateTime doKdy,
  required DateTime firstDate,
  required DateTime lastDate,
})
```

Připraví bezpečný počáteční výběr pro kalendář rozsahu.

**Vstupy, výsledek, účinky a meze:** Z od/doKdy/firstDate/lastDate vezme rok,měsíc,den do místního DateTime; start zdola ořízne firstDate a end shora lastDate. Při end<start vrátí null, jinak DateTimeRange. Hodinové části zahodí, nevynucuje pořadí mezí vstupního kalendáře. Používá _DatePresets._pickRange.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-1a77c63e6777ab71"></a>
### `pocatecniRozsahKalendare.den`

**ID:** `SYMBOL-1a77c63e6777ab71` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:88`

```dart
DateTime den(DateTime d)
```

Převede jeden vstup na místní půlnoc stejného kalendářního data.

**Vstupy, výsledek, účinky a meze:** DateTime(d.year,d.month,d.day); nevolá toLocal před odečtením komponent. UTC vstup proto nepřekládá na jiné místní datum. Pomocný krok ořezu rozsahu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-f1b5c14c0b32bd3a"></a>
### `chybaCasuJidla`

**ID:** `SYMBOL-f1b5c14c0b32bd3a` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:99`

```dart
String? chybaCasuJidla(
  DateTime cas,
  AppLocalizations l10n, {
  DateTime? now,
})
```

Odmítne čas opravy jídla více než pět minut do budoucna.

**Vstupy, výsledek, účinky a meze:** Porovnává cas s now nebo DateTime.now plus 5min; striktní isAfter znamená rovnost povolenou. Vrací lokalizovanou chybu, jinak null. Nemá dolní mez stáří; kalendář editoru ji omezuje samostatně.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-349b1267b320380d"></a>
### `vychoziTypOpravyDavky`

**ID:** `SYMBOL-349b1267b320380d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:123`

```dart
String vychoziTypOpravyDavky(String puvodniTyp)
```

Zachová serverem známý původní typ při otevření editoru dávky.

**Vstupy, výsledek, účinky a meze:** rapid,long,slow,mixed ponechá; cokoli jiného převádí na rapid. Neprovádí trim ani převod velikosti písmen. Tím neznámý starý typ může při uložení přejít na rapid i bez výslovné změny tohoto pole.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-fb8ee70f1914304d"></a>
### `typyOpravyDavky`

**ID:** `SYMBOL-fb8ee70f1914304d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:133`

```dart
List<String> typyOpravyDavky(String puvodniTyp)
```

Sestaví typy dostupné v editoru konkrétní dávky.

**Vstupy, výsledek, účinky a meze:** Vždy rapid a long, navíc původní známý slow nebo mixed. Nejde o úplnou nabídku všech typů při libovolné opravě; nově zvolit mixed z rapid tato nabídka neumožňuje.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-06a421a8307c1720"></a>
### `_popisTypuOpravy`

**ID:** `SYMBOL-06a421a8307c1720` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:146`

```dart
String _popisTypuOpravy(String typ, AppLocalizations l10n)
```

Převede čtyři podporované typy na lokalizované popisky.

**Vstupy, výsledek, účinky a meze:** rapid,long,mixed,slow mapuje na samostatné texty; neznámý řetězec vrátí beze změny. Používá rozbalovací nabídka opravy, žádná změna uloženého typu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-9f61c2803fcc163e"></a>
### `ulozitOpravuDavky`

**ID:** `SYMBOL-9f61c2803fcc163e` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:154`

```dart
Future<String?> ulozitOpravuDavky({
  required InsulinDoseDao dao,
  required InsulinDoseRow dose,
  required String amountText,
  required String insulinType,
  required DateTime timestamp,
  required bool isPrime,
  required AppLocalizations l10n,
})
```

Validuje a uloží místní opravu dávky pro následné odeslání.

**Vstupy, výsledek, účinky a meze:** Text množství projde chybaOpravyDavky, čas nesmí být >nyní+2min. Potom updateDoseFields dostane localId, amount U, insulinType, timestamp,isPrime; následuje bezpečná reconciliace připomínky s původním snímkem dose. Vrací chybový text nebo null po dokončení. Chyby DAO propouští; sám nevaliduje typ, podtyp, generaci účtu ani nevolá síť. Přenos stavu pending_update vlastní DAO a SyncService.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-c5d1dfe5fabe8848"></a>
### `potvrditSmazaniDavky`

**ID:** `SYMBOL-c5d1dfe5fabe8848` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:190`

```dart
Future<bool> potvrditSmazaniDavky(BuildContext context)
```

Získá výslovné potvrzení odstranění jedné dávky.

**Vstupy, výsledek, účinky a meze:** showDialog\<bool> s nadpisem Smazat inzulín? vrací true pro Smazat; Zrušit či zavření vrací false přes ano??false. Tato funkce nic nemaže a nezná DAO. Sdílí ji Deník a kontrola dvojího zápisu po skenu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-1d8f94f8ead8e969"></a>

**Místo otevření (dialog)** `UI-1d8f94f8ead8e969` · `showDialog` · `mobile/lib/presentation/pages/record_history/record_history_page.dart:200`: společné potvrzení smazání dávky otevře dialog „Smazat inzulín?“ s volbami Zrušit a Smazat. Smazat vrátí `true` a mazání provede volající (Deník nebo kontrola dvojího zápisu po skenu pera); Zrušit nebo zavření vrátí `false` a nic se nestane.

<a id="symbol-3ed11004afb0d56c"></a>
### `potvrditSmazaniDavky.@builder:1`

**ID:** `SYMBOL-3ed11004afb0d56c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:202`

```dart
(ctx)
```

Sestaví sdílený dialog potvrzení smazání dávky.

**Vstupy, výsledek, účinky a meze:** Dvě tlačítka vracejí bool přes Navigator; druhé má stabilní widget key potvrzeni_smazani_davky_smazat. Texty jsou přímo česky, nikoli z AppLocalizations. Builder sám neprovádí zápis.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-dose-delete-cancel"></a>
<a id="symbol-99c76b4df9198f06"></a>
### `potvrditSmazaniDavky.@builder:1.@onPressed:1`

**ID:** `SYMBOL-99c76b4df9198f06` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:207`

```dart
()
```

Zruší zamýšlené smazání dávky.

**Vstupy, výsledek, účinky a meze:** Událost UI-HISTORY-DOSE-DELETE-CANCEL; Navigator.pop(ctx,false). Volající při false nevolá mazání.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="ui-history-dose-delete-confirm"></a>
<a id="symbol-5ecb6a47e9ced5d2"></a>
### `potvrditSmazaniDavky.@builder:1.@onPressed:2`

**ID:** `SYMBOL-5ecb6a47e9ced5d2` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:212`

```dart
()
```

Potvrdí záměr smazat dávku a zavře dialog.

**Vstupy, výsledek, účinky a meze:** Událost UI-HISTORY-DOSE-DELETE-CONFIRM; Navigator.pop(ctx,true). Teprve pokračování volajícího provede místní tombstone.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-e0fb2b35712cd7c4"></a>
### `smazatDavkuZHistorie`

**ID:** `SYMBOL-e0fb2b35712cd7c4` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:221`

```dart
Future<void> smazatDavkuZHistorie({
  required InsulinDoseDao dao,
  required InsulinDoseRow dose,
})
```

Označí dávku místně ke smazání a přepočte návaznost připomínky.

**Vstupy, výsledek, účinky a meze:** Await dao.markDeletedLocally(dose.localId), potom poZmeneDavkyRadkuBezpecne(dao,dose). Vrací Future\<void>, počet upravených řádků neověřuje. Chyba DAO se propouští, nevzniká zde síťový požadavek ani smazání fyzické dávky. Vykonáno v sadě dvojího zápisu s RAM náhradami.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-66ab8c4f0080aa0d"></a>
### `serverMealIdProUpravuJidla`

**ID:** `SYMBOL-66ab8c4f0080aa0d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:231`

```dart
Future<int?> serverMealIdProUpravuJidla({
  required MealDao mealDao,
  required MealEventRow meal,
})
```

Rozliší serverové ID katalogového jídla pro aktualizaci připomínky.

**Vstupy, výsledek, účinky a meze:** Pro mealId<=0 deleguje se samotným ID a snapshot názvem. Jinak postupně čte getById i findByServerId a předá službě obě kandidátní trojice localId/serverId/name. Výsledek nullableint může znamenat nejednoznačnost; žádné automatické považování lokálního čísla za serverové. Chyby dotazů propouští do zachytávajícího editoru.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-1fd2ea57c412a7c4"></a>
### `_spustitSyncNaPozadi`

**ID:** `SYMBOL-1fd2ea57c412a7c4` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:267`

```dart
void _spustitSyncNaPozadi()
```

Zkusí zahájit synchronizaci po místní změně.

**Vstupy, výsledek, účinky a meze:** Bez registrace SyncService ihned končí. Jinak unawaited sync s prázdným then a onError logem. Nečeká na přijetí serverem a nevrací stav do editoru.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-b58750e66463efb0"></a>
### `_spustitSyncNaPozadi.@then:1`

**ID:** `SYMBOL-b58750e66463efb0` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:274`

```dart
(_)
```

Ignoruje úspěšný návrat dodatečné synchronizace.

**Vstupy, výsledek, účinky a meze:** Prázdný callback výsledku Future; žádná aktualizace hlášky ani kontrola jednotlivých domén.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-06d0a47520a81f17"></a>
### `_spustitSyncNaPozadi.@onError:1`

**ID:** `SYMBOL-06d0a47520a81f17` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:275`

```dart
(Object e)
```

Zapíše chybu dodatečné synchronizace do logu.

**Vstupy, výsledek, účinky a meze:** Text [History] sync a předané Object e; bez vrácení lokální změny, uživatelského dialogu či vlastního opakování.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-b879b95a10deeb80"></a>
### `ulozitUpravuJidla`

**ID:** `SYMBOL-b879b95a10deeb80` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:282`

```dart
Future<void> ulozitUpravuJidla({
  required AppDatabase db,
  required MealEventRow meal,
  required double porce,
  required DateTime cas,
})
```

Uloží změnu porce a času současně s potřebnou frontovou návazností.

**Vstupy, výsledek, účinky a meze:** ZnamyServeru je meal.serverId!=null. V jedné db.transaction aktualizuje portionValue,eventTime,updatedAtLocal a pending_update/pending. U dosud neznámé události vrátí její existující frontovou položku do zpracování; u známé nahradí staré operace update jednou novou. Nevaliduje číslo/čas sám a nespouští síť ani pizza připomínku.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-f71eca38aafd0ed1"></a>
### `ulozitUpravuJidla.@transaction:1`

**ID:** `SYMBOL-f71eca38aafd0ed1` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:298`

```dart
()
```

Provede místní opravu jídla a změnu fronty jako jednu transakci.

**Vstupy, výsledek, účinky a meze:** Neznámý serverId: po updateFieldsByLocalId zavolá vratitPolozkuDoFronty(meal_event,UUID) a return. Známý: smaže odpovídající staré update položky a enqueue nové update. Selhání má řešit transakce skutečné DB; její rollback nelze dokazovat pouhou RAM náhradou.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-c8f9ad498551b684"></a>
### `ulozitUpravuJidla.@transaction:1.@where:1`

**ID:** `SYMBOL-c8f9ad498551b684` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:325`

```dart
(t)
```

Vybere staré čekající operace opravy téhož jídla.

**Vstupy, výsledek, účinky a meze:** Současná shoda entityType=meal_event, entityLocalUuid a operation=SyncService.operaceUprava. Nemaže všechny operace jiných událostí ani operaci create podle samotného UUID.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-dd7248d356cfa0ce"></a>
### `ulozitRucniVazbu`

**ID:** `SYMBOL-dd7248d356cfa0ce` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:339`

```dart
Future<void> ulozitRucniVazbu({
  required InsulinDoseDao dao,
  required InsulinDoseRow dose,
  required MealEventRow? jidlo,
})
```

Předá nové přiřazení dávky k jídlu do trvalého záměru DAO.

**Vstupy, výsledek, účinky a meze:** Předává původní dose, jidlo?.localUuid a jidlo?.serverId. Null jidlo znamená odpárování; událost bez serverId stále nese místní UUID a není zaměněna za odpárování. Vrací původní Future, bez vlastní hlášky či syncu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-9320d42c65d66e4d"></a>
### `textPoRucniVazbe`

**ID:** `SYMBOL-9320d42c65d66e4d` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:357`

```dart
String textPoRucniVazbe({
  required String? nazevJidla,
  required String? puvodniJidlo,
  required AppLocalizations l10n,
})
```

Vybere pravdivou hlášku po místním uložení vazby.

**Vstupy, výsledek, účinky a meze:** Ne-null nazevJidla má přednost a vrací text přiřazení; jinak ne-null puvodniJidlo dá pojmenované odpárování, oba null obecné odpárování. Prázdný řetězec je stále ne-null. Hláška není doklad úspěchu serveru.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-bde2fb9fb9eb9f7a"></a>
### `textCasovaniDavkyUJidla`

**ID:** `SYMBOL-bde2fb9fb9eb9f7a` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:374`

```dart
String textCasovaniDavkyUJidla(int offsetMin, AppLocalizations l10n)
```

Popíše čas dávky relativně k události jídla.

**Vstupy, výsledek, účinky a meze:** offsetMin je dávka minus jídlo v minutách. <-5 použije prebolus s absolutní hodnotou, -5 až 5 včetně text při jídle, >5 doslovné +N min. Volající používá Duration.inMinutes, tedy ztrácí zlomky minut.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-37a83c732d07a552"></a>
### `textTypuDavkyUJidla`

**ID:** `SYMBOL-37a83c732d07a552` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:383`

```dart
String textTypuDavkyUJidla(String insulinType, AppLocalizations l10n)
```

Přeloží základní typ připojené dávky bez ztráty neznámého označení.

**Vstupy, výsledek, účinky a meze:** rapid/long použije lokalizaci, ostatní řetězce včetně slow/mixed zůstanou doslova. Chování je jiné než samostatná dlaždice, která všechny nerapid typy zobrazí základním dlouhým popiskem.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-b297ae1f136dd3ac"></a>
### `textZameruVazby`

**ID:** `SYMBOL-b297ae1f136dd3ac` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:393`

```dart
String? textZameruVazby(StavZameruVazby? stav, AppLocalizations l10n)
```

Převede místní stav čekající vazby na text nebo null.

**Vstupy, výsledek, účinky a meze:** cekaPrirazeni,cekaOdparovani,odmitnuto mají jednotlivé lokalizace; null žádný doplňkový text. Neprovádí požadavek ani nemění synchronizaci.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-c1f551a48668c4e5"></a>
### `neoznaceneDvojicePera`

**ID:** `SYMBOL-c1f551a48668c4e5` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:402`

```dart
Map<int, int> neoznaceneDvojicePera(Iterable<InsulinDoseRow> davky)
```

Spočítá podobné dosud neoznačené záznamy téhož pera v časovém okolí.

**Vstupy, výsledek, účinky a meze:** Vyloučí smazané a prostřiky a vyžaduje neprázdné penSerial. Pro každý kandidát počítá ostatní odlišná localId se stejným sériovým číslem, typem a přesně stejným amount v okně 90s včetně. Výstup localId→počet obsahuje jen hodnoty>1. Skupina je okolí každého bodu, nikoli tranzitivní cluster; počty mohou být 2/3/2. Nic automaticky neoznačí a neslučuje. Oddělené od nového ručního/perového párování s30min.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-ee0b45b02b314502"></a>
### `neoznaceneDvojicePera.@where:1`

**ID:** `SYMBOL-ee0b45b02b314502` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:416`

```dart
(d)
```

Vybere nesmazané dávky s perem, které nejsou označené jako prostřik.

**Vstupy, výsledek, účinky a meze:** Pouze !isDeleted,!isPrime a neprázdný penSerial. Shodu sériového čísla, typu, množství a90s kontroluje vnitřní porovnání až později.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-6d23bed3d2da6937"></a>
### `textDvojihoZapisu`

**ID:** `SYMBOL-6d23bed3d2da6937` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:439`

```dart
String? textDvojihoZapisu({
  required int localId,
  required Map<int, int> dvojiZapis,
  required AppLocalizations l10n,
})
```

Vrátí upozornění pro řádek patřící do nevyřešené ruční/perové dvojice.

**Vstupy, výsledek, účinky a meze:** Používá jen dvojiZapis.containsKey(localId); hodnotu mapy nečte. Při přítomnosti vrací u14DvojiZapisHistorie, jinak null. Neověřuje pár znovu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-a630aa29ef3822ba"></a>
### `textDvojicePera`

**ID:** `SYMBOL-a630aa29ef3822ba` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:449`

```dart
String textDvojicePera({
  required int pocet,
  required double jednotky,
  required AppLocalizations l10n,
})
```

Sestaví popisek počtu obdobných záznamů z pera.

**Vstupy, výsledek, účinky a meze:** Množství integer tiskne bez desetinných míst, jinak původní double.toString s čárkou. Text recordHistoryPenPair dostane pocet a tento řetězec. Obsah lokalizace mluví o minutě, zatímco vlastní výběr používá 90s.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-f81779734e52162c"></a>
### `textProstrikuDavky`

**ID:** `SYMBOL-f81779734e52162c` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:463`

```dart
String? textProstrikuDavky({
  required InsulinDoseRow dose,
  required Map<String, String> znackyProstriku,
  required AppLocalizations l10n,
})
```

Rozliší ručně a automaticky označený prostřik.

**Vstupy, výsledek, účinky a meze:** Neprime vrací null. Pro prime porovná znackyProstriku[localUuid] s PenAutoPrimeMark.auto; jen tato přesná značka dá automatický text, jinak běžný prostřik. Samotná značka bez isPrime nic nezobrazí.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-a1513905d7ce0e38"></a>
### `vyrezDeniku`

**ID:** `SYMBOL-a1513905d7ce0e38` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:777`

```dart
VyrezVypisu<RecordItem> vyrezDeniku(
  List<RecordItem> polozky, {
  required bool zobrazitProstriky,
})
```

Deleguje pravidla viditelnosti dávkových řádků pro Deník.

**Vstupy, výsledek, účinky a meze:** Předá seznam RecordItem a dvě projekce do vyrezVypisu. Ten skrývá prostřiky podle volby a samostatnou dávku zobrazenou pod viditelným jídlem. Výsledkem je výřez a počet skrytých, nikoli smazání či změna vstupních záznamů.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-702a5ddaa996031b"></a>
### `vyrezDeniku.@davka:1`

**ID:** `SYMBOL-702a5ddaa996031b` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:794`

```dart
(it)
```

Zpřístupní generickému výřezu dávku pouze u inzulinové položky.

**Vstupy, výsledek, účinky a meze:** Pro RecordType.insulin vrací insulinDose, ostatním null. Nesnaží se odvozovat dávku z jiného typu.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).

<a id="symbol-2cf34f9f99a3963f"></a>
### `vyrezDeniku.@serverIdJidla:1`

**ID:** `SYMBOL-2cf34f9f99a3963f` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_page.dart:795`

```dart
(it)
```

Zpřístupní výřezu serverové ID viditelné události jídla.

**Vstupy, výsledek, účinky a meze:** Jen RecordType.meal vrací mealEvent?.serverId, jinak null. Lokální ID nemůže nahradit serverovou vazbu dávky.

**Souvislosti:** [Tok, validace a místní účinky](../../technika/denik-zaznamy.md) · [Uživatelský postup](../../uzivatel/denik.md) · [Pravidla zvýraznění a barev](../../medicina/denik-zvyrazneni.md).
