# Úklid po smazání účtu: datový souhrn a dialogy

[Reference](../README.md) · [Postup a meze úklidu](../../technika/uklid-po-smazani-uctu.md) · [Dosavadní karanténa a přenos](neodeslane-prenos.md)

Zdrojový posudek ze 5. listopadu 2026 pokrývá pouze nově vložený úsek na řádcích 1180–1369. Obsahuje 13 nově evidovaných rolí: datovou třídu, konstruktor, dva gettery, dvě funkce, dva buildery a pět akcí tlačítek. Nejde o 13 nově vydaných funkcí aplikace. Původních osm karanténních rolí se nepřepisuje a jejich odlišné zdrojové období se tímto automaticky nepřemosťuje.

Žádné skutečné soubory, databáze, preference ani dialogy se při posudku neotevřely. Příklady níže jsou pouze odvozené ze zdrojového textu a mají stav NOT_EXECUTED.

<a id="symbol-a69e58c8b9e18987"></a>
## `ZbytekPoSmazaniUctu`

**ID:** `SYMBOL-a69e58c8b9e18987` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1188–1205`

```dart
class ZbytekPoSmazaniUctu
```

**Účel:** Přenáší zjištěný počet karanténních položek a dvě skupiny jmen záchrany.

**Vstupy:** Tři final pole: nullable int karantena a dva seznamy `List<String>` zachranaCitelna/zachranaNecitelna.

**Výsledek:** Instance datové třídy s @immutable a dvěma odvozenými gettery.

**Postup:** Uloží pole přes const konstruktor; zachranaVse spojuje seznamy, nicNezbylo ověřuje známou nulu a prázdnost.

**Účinky:** Deklarace a uložení objektu neotevírají DB ani soubory.

**Chyby:** Bez vlastní validace počtu, jedinečnosti jmen nebo skutečného stavu úložiště.

**Vazby:** Vrací ji nactiZbytekPoSmazaniUctu a čte ji nabidnoutUklidPoSmazaniUctu.

**Životní cyklus a meze:** Final chrání přiřazení polí, ne obsah předaných seznamů; @immutable neznamená hluboké zmrazení.

**Příklad — NOT_EXECUTED:** Externí změna předaného měnitelného seznamu se projeví i přes final pole objektu.

<a id="symbol-613d12c31b982c01"></a>
## `ZbytekPoSmazaniUctu.new`

**ID:** `SYMBOL-613d12c31b982c01` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1189–1193`

```dart
const ZbytekPoSmazaniUctu({this.karantena, this.zachranaCitelna = const <String>[], this.zachranaNecitelna = const <String>[]})
```

**Parametry:** `karantena` — `int?`; výchozí `null`; typ z deklarovaného pole, zápis `this.karantena`; `zachranaCitelna` — `List<String>`; výchozí `const <String>[]`; typ z deklarovaného pole, zápis `this.zachranaCitelna`; `zachranaNecitelna` — `List<String>`; výchozí `const <String>[]`; typ z deklarovaného pole, zápis `this.zachranaNecitelna`.

**Účel:** Sestaví výsledek z volitelných polí.

**Vstupy:** Volitelné field-formal argumenty; výchozí karantena=null a oba seznamy const prázdné.

**Výsledek:** ZbytekPoSmazaniUctu.

**Postup:** Přímo přiřadí argumenty; seznamy nekopíruje ani nededuplikuje.

**Účinky:** Pouze konstrukce objektu, bez přístupu k datům.

**Chyby:** Bez těla, assertu nebo validace.

**Vazby:** Používá návrat nactiZbytekPoSmazaniUctu.

**Životní cyklus a meze:** Výchozí null není známá nula. Explicitně dodané seznamy mohou být měnitelné.

**Příklad — NOT_EXECUTED:** Bez argumentů není nicNezbylo true: karantena zůstává null.

<a id="symbol-29253ae744bd72c0"></a>
## `ZbytekPoSmazaniUctu.zachranaVse`

**ID:** `SYMBOL-29253ae744bd72c0` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1199–1202`

```dart
List<String> get zachranaVse
```

**Účel:** Vrátí spojení obou skupin záchrany.

**Vstupy:** Aktuální zachranaCitelna a zachranaNecitelna.

**Výsledek:** Nový `List<String>` při každém přístupu.

**Postup:** Spread nejprve vloží čitelné, poté nečitelné položky.

**Účinky:** Alokuje nový měnitelný seznam a nemění původní kolekce.

**Chyby:** Bez kontroly jmen nebo duplicit.

**Vazby:** Používá nicNezbylo, popis dialogu a argument mazacího helperu.

**Životní cyklus a meze:** Pořadí i duplicity zůstávají. Nejde o množinu ani hluboký snapshot disku.

**Příklad — NOT_EXECUTED:** Stejné symbolické jméno v obou vstupech se ve výsledku objeví dvakrát.

<a id="symbol-60c896920caed9c6"></a>
## `ZbytekPoSmazaniUctu.nicNezbylo`

**ID:** `SYMBOL-60c896920caed9c6` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1204–1204`

```dart
bool get nicNezbylo
```

**Účel:** Rozhodne o známé nule a prázdných seznamech.

**Vstupy:** karantena a zachranaVse.

**Výsledek:** bool.

**Postup:** Vyhodnotí karantena == 0 && zachranaVse.isEmpty; při nepravdivé první části druhou přeskočí.

**Účinky:** Jen při první pravdivé části vznikne přes getter nový seznam; bez čtení DB/disku.

**Chyby:** Nevysvětluje příčinu neznámého nebo neúplného výsledku.

**Vazby:** První ukončovací podmínka nabidnoutUklidPoSmazaniUctu.

**Životní cyklus a meze:** null není 0. True neprokazuje úspěšné přečtení všech zdrojů, protože chyba záchrany může zanechat prázdné seznamy.

**Příklad — NOT_EXECUTED:** null s prázdnými seznamy vede k false, 0 s prázdnými seznamy k true podle tohoto objektu.

<a id="symbol-1c569bb8d2375795"></a>
## `nactiZbytekPoSmazaniUctu`

**ID:** `SYMBOL-1c569bb8d2375795` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1208–1241`

```dart
Future<ZbytekPoSmazaniUctu> nactiZbytekPoSmazaniUctu({AppDatabase? db, Directory? zachranaSyaiDir}) async
```

**Parametry:** `db` — `AppDatabase?`; výchozí `null`; `zachranaSyaiDir` — `Directory?`; výchozí `null`.

**Účel:** Sestaví souhrn karantény a záchrany pro nabídku úklidu.

**Vstupy:** Volitelné db/adresář, při null fallback _dbZDi a SyaiNastaveni.slozkaZnama. Tělo _dbZDi provádí lookup GetIt; efekty registrace nebo vytvoření instance poskytovatelem se zde neposuzují.

**Výsledek:** `Future<ZbytekPoSmazaniUctu>` s nullable počtem a dvěma seznamy jmen.

**Postup:** Bez d nastaví počet 0; s d začíná null a zkusí await nactiKarantenu(d).pocet. Pro dostupný dir načte vse a seznam spatne z druhého helperu, pak dvě collection-for rozdělí pouze jména z vse podle spatne.contains(j). Vrátí DTO.

**Účinky:** Při běhu deleguje čtení karantény a synchronní zjištění záchrany; sama nemaže a neodesílá. V dokumentaci se data neotevřela.

**Chyby:** Chybu z nactiKarantenu zachytí, zavolá debugPrint s neprůhlednou zprávou a ponechá null. Chyba záchrany ve společném try před přiřazením ponechá výchozí prázdné seznamy. Samotný předchozí lookup DB nebo získání dir jsou mimo tyto try bloky.

**Vazby:** Volá ji smyčka nabidnoutUklidPoSmazaniUctu; algoritmy starých helperů se nepřejímají.

**Životní cyklus a meze:** Chybějící DB znamená 0, chyba čtení DB null. Chyba záchrany nemá unknown příznak. Rozdělení zachová pořadí/duplicity vse a nezahrne jména spatne mimo vse. Nejde o atomický snapshot.

**Příklad — NOT_EXECUTED:** DB chyba dává null a nicNezbylo = false. Chyba záchrany se známou karantena = 0 může dát nicNezbylo = true.

<a id="symbol-a29a4e72c74c100b"></a>
## `nabidnoutUklidPoSmazaniUctu`

**ID:** `SYMBOL-a29a4e72c74c100b` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1249–1368`

```dart
Future<bool> nabidnoutUklidPoSmazaniUctu(BuildContext context, {AppDatabase? db, Directory? zachranaSyaiDir, UlozeniSouboruJson ulozeni = const KanalUlozeniSouboruJson()}) async
```

**Parametry:** `context` — `BuildContext`; povinný; `db` — `AppDatabase?`; výchozí `null`; `zachranaSyaiDir` — `Directory?`; výchozí `null`; `ulozeni` — `UlozeniSouboruJson`; výchozí `const KanalUlozeniSouboruJson()`.

**Účel:** Nabídne ponechání, uložení nebo potvrzený pokus o místní úklid.

**Vstupy:** context, volitelné závislosti a rozhraní ulozeni. Používá AppLocalizations.of(context)!; přesný překlad se zde nově neposuzuje.

**Výsledek:** `Future<bool>`: false pro nicNezbylo, ztracený context před dalším krokem nebo opuštění první nabídky; true po potvrzeném normálně dokončeném pokusu, i při nesmazano != 0.

**Postup:** Ve while(true) načte souhrn, ověří nicNezbylo/mounted a otevře String dialog. ulozit awaituje void exportní helper a pokračuje novým čtením. Jiná volba než smazat vrací false. smazat otevře bool potvrzení; !mounted vrací false a potvrzeno!=true opakuje smyčku. Pak zkusí d.smazZKaranteny(), při chybě přičte 1, přičte int výsledek SyaiNastaveni.smazZachranu(dir,z.zachranaVse), případně zobrazí zprávu podle nesmazano==0 a vrátí true.

**Účinky:** Dialogy, delegované uložení, místní mazací helpery a případně SnackBar při skutečném běhu. Tlačítka sama pouze uzavírají dialog s hodnotou.

**Chyby:** DB mazací chybu zachytí a započte jako 1, nikoli počet řádků. Chyby exportu, Syai mazání, showDialog nebo chybějící lokalizace obecně nezachytává.

**Vazby:** Skutečný bounded call je my_data_page.dart:325; výskyt245 je komentář. Celý tok smazání serverového účtu se neobnovuje.

**Životní cyklus a meze:** barrierDismissible=false řeší kliknutí na pozadí, ne každý návrat/pop. await void exportu není důkaz uložení. True není úplný úspěch mazání účtu či všech dat. Smyčka nemá limit; závislosti a fallbacky nejsou atomický snapshot. Unmount po úklidu potlačí zprávu, ale ne návrat true.

**Příklad — NOT_EXECUTED:** False nebo null z potvrzení vrátí první nabídku. Zachycená DB chyba může následovat návrat true; nezachycená chyba Syai helperu vede k výjimce.

<a id="symbol-76786f490b2a1c2d"></a>
## `nabidnoutUklidPoSmazaniUctu.@builder:1`

**ID:** `SYMBOL-76786f490b2a1c2d` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1273–1298`

```dart
(ctx) => AlertDialog(...)
```

**Parametry:** `ctx` — `UNANNOTATED`.

**Cílový typ:** `WidgetBuilder = Widget Function(BuildContext context)`. Neanotovaná closure má tuto cílovou typovou smlouvu; přesný typ odvozený analyzátorem se netvrdí.

**Účel:** Sestaví první nabídku zbytků se třemi volbami.

**Vstupy:** Neanotované ctx předané showDialog a uzavřené l10n a předem sestavené casti.

**Výsledek:** Widget podle WidgetBuilder; tělo konstruuje AlertDialog.

**Postup:** Části popisu spojí středníkem a mezerou a předá je poSmazaniZbytekText; titulek určí poSmazaniZbytekTitulek. Přidá TextButton pro nechat, TextButton pro smazat a FilledButton pro ulozit.

**Účinky:** Konstrukce stromu widgetů. Teprve pozdější onPressed uzavře dialog; builder nemaže ani neexportuje.

**Chyby:** Bez catch pro neplatnou lokalizaci nebo motiv. Skutečné widgety se nevytvářely.

**Vazby:** Builder předaný `showDialog<String>`; rodič nastaví barrierDismissible=false.

**Životní cyklus a meze:** ctx je kontext dialogu, odlišný od context rodiče. Framework může builder vyvolat opakovaně; nejde o provedení úklidu.

**Příklad — NOT_EXECUTED:** Sestavení AlertDialog neprovede žádnou akci tlačítek; výsledek zpracuje await v rodiči.

<a id="symbol-a6f6b9a5c3bff73d"></a>
## `nabidnoutUklidPoSmazaniUctu.@builder:1.@onPressed:1`

**ID:** `SYMBOL-a6f6b9a5c3bff73d` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1281–1281`

```dart
() => Navigator.pop(ctx, 'nechat')
```

**Cílový typ:** `VoidCallback? = void Function()?`. Neanotovaná closure má tuto cílovou typovou smlouvu; přesný typ odvozený analyzátorem se netvrdí.

**Účel:** Vrátí prvnímu dialogu volbu ponechat místní zbytky.

**Vstupy:** Bez formálních parametrů; uzavírá ctx svého dialogu. Argumentem pro Navigator je pevná řídicí hodnota 'nechat'.

**Výsledek:** Void cílového onPressed; 'nechat' je argument pop, ne návratová hodnota callbacku.

**Postup:** Zavolá Navigator.pop(ctx, 'nechat').

**Účinky:** Pokus uzavřít navigační route s uvedeným výsledkem. Bez přímého čtení, exportu nebo mazání dat.

**Chyby:** Bez catch nebo vlastní mounted kontroly; vyžaduje platný dialogový kontext Navigatoru.

**Vazby:** onPressed tlačítka s lokalizačním klíčem poSmazaniNechat v @builder:1.

**Životní cyklus a meze:** Nadřazená funkce pro nechat vrací false; tento callback nic nemaže.

**Příklad — NOT_EXECUTED:** Nadřazená funkce pro nechat vrací false; tento callback nic nemaže.

<a id="symbol-e53ac2e85b8abe8d"></a>
## `nabidnoutUklidPoSmazaniUctu.@builder:1.@onPressed:2`

**ID:** `SYMBOL-e53ac2e85b8abe8d` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1286–1286`

```dart
() => Navigator.pop(ctx, 'smazat')
```

**Cílový typ:** `VoidCallback? = void Function()?`. Neanotovaná closure má tuto cílovou typovou smlouvu; přesný typ odvozený analyzátorem se netvrdí.

**Účel:** Vrátí požadavek přejít na potvrzení úklidu.

**Vstupy:** Bez formálních parametrů; uzavírá ctx svého dialogu. Argumentem pro Navigator je pevná řídicí hodnota 'smazat'.

**Výsledek:** Void cílového onPressed; 'smazat' je argument pop, ne návratová hodnota callbacku.

**Postup:** Zavolá Navigator.pop(ctx, 'smazat').

**Účinky:** Pokus uzavřít navigační route s uvedeným výsledkem. Bez přímého čtení, exportu nebo mazání dat.

**Chyby:** Bez catch nebo vlastní mounted kontroly; vyžaduje platný dialogový kontext Navigatoru.

**Vazby:** onPressed tlačítka s lokalizačním klíčem poSmazaniSmazat v @builder:1.

**Životní cyklus a meze:** Výsledek smazat sám není potvrzení ani provedení mazání.

**Příklad — NOT_EXECUTED:** Výsledek smazat sám není potvrzení ani provedení mazání.

<a id="symbol-4db4695fa5e22b49"></a>
## `nabidnoutUklidPoSmazaniUctu.@builder:1.@onPressed:3`

**ID:** `SYMBOL-4db4695fa5e22b49` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1294–1294`

```dart
() => Navigator.pop(ctx, 'ulozit')
```

**Cílový typ:** `VoidCallback? = void Function()?`. Neanotovaná closure má tuto cílovou typovou smlouvu; přesný typ odvozený analyzátorem se netvrdí.

**Účel:** Vrátí požadavek otevřít nabídku uložení.

**Vstupy:** Bez formálních parametrů; uzavírá ctx svého dialogu. Argumentem pro Navigator je pevná řídicí hodnota 'ulozit'.

**Výsledek:** Void cílového onPressed; 'ulozit' je argument pop, ne návratová hodnota callbacku.

**Postup:** Zavolá Navigator.pop(ctx, 'ulozit').

**Účinky:** Pokus uzavřít navigační route s uvedeným výsledkem. Bez přímého čtení, exportu nebo mazání dat.

**Chyby:** Bez catch nebo vlastní mounted kontroly; vyžaduje platný dialogový kontext Navigatoru.

**Vazby:** onPressed tlačítka s lokalizačním klíčem poSmazaniUlozit v @builder:1.

**Životní cyklus a meze:** Callback neprovádí export; helper až rodič a potom nové čtení.

**Příklad — NOT_EXECUTED:** Callback neprovádí export; helper až rodič a potom nové čtení.

<a id="symbol-9729360cf127bfec"></a>
## `nabidnoutUklidPoSmazaniUctu.@builder:2`

**ID:** `SYMBOL-9729360cf127bfec` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1315–1339`

```dart
(ctx) => AlertDialog(...)
```

**Parametry:** `ctx` — `UNANNOTATED`.

**Cílový typ:** `WidgetBuilder = Widget Function(BuildContext context)`. Neanotovaná closure má tuto cílovou typovou smlouvu; přesný typ odvozený analyzátorem se netvrdí.

**Účel:** Sestaví druhé potvrzení úklidu se dvěma volbami.

**Vstupy:** Neanotované ctx předané showDialog a uzavřené l10n.

**Výsledek:** Widget podle WidgetBuilder; tělo konstruuje AlertDialog.

**Postup:** Použije poSmazaniPotvrzeniTitulek/Text, ikonu delete_forever a motiv error. Přidá TextButton s výsledkem false a FilledButton s výsledkem true.

**Účinky:** Konstrukce stromu widgetů. Teprve pozdější onPressed uzavře dialog; builder nemaže ani neexportuje.

**Chyby:** Bez catch pro neplatnou lokalizaci nebo motiv. Skutečné widgety se nevytvářely.

**Vazby:** Builder předaný `showDialog<bool>`; rodič nastaví barrierDismissible=false.

**Životní cyklus a meze:** ctx je kontext dialogu, odlišný od context rodiče. Framework může builder vyvolat opakovaně; nejde o provedení úklidu.

**Příklad — NOT_EXECUTED:** Sestavení AlertDialog neprovede žádnou akci tlačítek; výsledek zpracuje await v rodiči.

<a id="symbol-258688033180e734"></a>
## `nabidnoutUklidPoSmazaniUctu.@builder:2.@onPressed:1`

**ID:** `SYMBOL-258688033180e734` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1326–1326`

```dart
() => Navigator.pop(ctx, false)
```

**Cílový typ:** `VoidCallback? = void Function()?`. Neanotovaná closure má tuto cílovou typovou smlouvu; přesný typ odvozený analyzátorem se netvrdí.

**Účel:** Vrátí potvrzovacímu dialogu false.

**Vstupy:** Bez formálních parametrů; uzavírá ctx svého dialogu. Argumentem pro Navigator je pevná řídicí hodnota false.

**Výsledek:** Void cílového onPressed; false je argument pop, ne návratová hodnota callbacku.

**Postup:** Zavolá Navigator.pop(ctx, false).

**Účinky:** Pokus uzavřít navigační route s uvedeným výsledkem. Bez přímého čtení, exportu nebo mazání dat.

**Chyby:** Bez catch nebo vlastní mounted kontroly; vyžaduje platný dialogový kontext Navigatoru.

**Vazby:** onPressed tlačítka s lokalizačním klíčem cancel v @builder:2.

**Životní cyklus a meze:** Rodič opakuje smyčku; false z dialogu není přímý návrat celé funkce.

**Příklad — NOT_EXECUTED:** Rodič opakuje smyčku; false z dialogu není přímý návrat celé funkce.

<a id="symbol-d93d73c6e37b161c"></a>
## `nabidnoutUklidPoSmazaniUctu.@builder:2.@onPressed:2`

**ID:** `SYMBOL-d93d73c6e37b161c` · **Zdroj:** `mobile/lib/presentation/widgets/neodeslane_prenos_dialogy.dart:1331–1331`

```dart
() => Navigator.pop(ctx, true)
```

**Cílový typ:** `VoidCallback? = void Function()?`. Neanotovaná closure má tuto cílovou typovou smlouvu; přesný typ odvozený analyzátorem se netvrdí.

**Účel:** Vrátí potvrzovacímu dialogu true.

**Vstupy:** Bez formálních parametrů; uzavírá ctx svého dialogu. Argumentem pro Navigator je pevná řídicí hodnota true.

**Výsledek:** Void cílového onPressed; true je argument pop, ne návratová hodnota callbacku.

**Postup:** Zavolá Navigator.pop(ctx, true).

**Účinky:** Pokus uzavřít navigační route s uvedeným výsledkem. Bez přímého čtení, exportu nebo mazání dat.

**Chyby:** Bez catch nebo vlastní mounted kontroly; vyžaduje platný dialogový kontext Navigatoru.

**Vazby:** onPressed tlačítka s lokalizačním klíčem poSmazaniPotvrdit v @builder:2.

**Životní cyklus a meze:** Mazací helpery až následně volá rodič; callback nemá přímý přístup k DB nebo souborům.

**Příklad — NOT_EXECUTED:** Mazací helpery až následně volá rodič; callback nemá přímý přístup k DB nebo souborům.

## Typy a hranice důkazů

Cílové smlouvy WidgetBuilder, VoidCallback a Navigator.pop byly přečteny v místním primárním textu Flutteru. Nejde o spuštěný analyzer ani vykreslení. Tři zdrojové logovací zprávy a všechny komentáře zůstaly neprůhledné; normální řídicí klíče dialogu a číselné nuly byly čteny odděleně. Závislosti mají oproti některým starým významovým záznamům rozdílný otisk celého souboru. Byly dočteny pouze potřebné aktuální hlavičky; jejich celé algoritmy, souborový obsah, export a DB mazání nejsou nově schváleny.
