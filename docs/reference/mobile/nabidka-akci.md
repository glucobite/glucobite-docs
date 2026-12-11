# Nabídka plus: pořadí, editor a vykonání akcí

[Reference](../README.md) · [Technická příručka](../../technika/nabidka-akci.md) · [Uživatelský postup](../../uzivatel/nabidka-akci.md)

Vlastník: mobil / navigace. Platnost: [evidence vydání](../../zmeny/vydani.md). Pořadí a editor nabídky plus; hlavní rámec a definice akcí mají navazující samostatnou referenci. Dřívější 108 izolovaných kontrol mají zachovaný původní rozsah. Žádný Flutter render, systémová gesta ani telefon. Podrobné hranice jednotlivých vrstev uvádí technický průchod.


**Současná platnost dotčených částí:** MainScaffold, FabAkceSheet a oba U8/U10 testové zdroje porovnány podle celých AST23. října. Devět inline obsluh se přesunulo do společné factory a čtyř obsluh rámce; jejich historické odkazy níže vedou na současný význam. Starší širší sady se neopakovaly. [29 nových kontrol a přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fab-definice-20261023). Další moduly případně uvedené na této stránce tím nejsou nově převzaté.

## Modul `mobile/lib/presentation/widgets/fab_akce_poradi.dart`

<a id="symbol-b2b33fa5c4c587ef"></a>
### `FabAkceIds`

**ID:** `SYMBOL-b2b33fa5c4c587ef` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:24`

```dart
class FabAkceIds
```

Definuje trvalá ID devíti dlaždic a výchozí pořadí nabídky plus.

**Vstupy, výsledek, účinky a meze:** Konstanty hypo,tlak,glykemie,inzulin,korekce,pero,jidlo,jidlo_ai,jidlo_rucne se ukládají do prefs a nemají se měnit s překladem. NelzeSkryt obsahuje pouze hypo; siroke pouze korekce. Třída bez I/O, podle ID pracují model, widget i definice akcí.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-be5248dd874bad63"></a>
### `FabAkceRozvrzeni`

**ID:** `SYMBOL-be5248dd874bad63` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:64`

```dart
class FabAkceRozvrzeni
```

Představuje pořadí a množinu skrytých akcí bez jejich vykonání.

**Vstupy, výsledek, účinky a meze:** Immutable hodnota; veřejné načítání normalizuje pořadí na známá ID právě jednou a odstraní skryté Hypo. Copy metody vracejí nové hodnoty, no-op může vracet this. Ukládá jen místní prezentaci, žádné zdravotní údaje nebo dávku.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-e1eef20156b4d5db"></a>
### `FabAkceRozvrzeni._`

**ID:** `SYMBOL-e1eef20156b4d5db` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:67`

```dart
const FabAkceRozvrzeni._(this.poradi, this.skryte)
```

Převezme již připravené pořadí a skrytou množinu.

**Vstupy, výsledek, účinky a meze:** Privátní const konstruktor list/set; sám nevaliduje ani nekopíruje. Vnější API předává konstanty nebo unmodifiable kolekce. Při změně kódu uvnitř stejné knihovny je nutné zachovat invarianty.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-89289dd19f79693e"></a>
### `FabAkceRozvrzeni.lzeSkryt`

**ID:** `SYMBOL-89289dd19f79693e` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:79`

```dart
static bool lzeSkryt(String id)
```

Určí, zda je ID známé a není chráněné.

**Vstupy, výsledek, účinky a meze:** String → bool. Jen známá ID mimo hypo vracejí true; bez I/O. Stejné pravidlo používá načítání, setter, čtení i editor.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-78a4702fe6a37e49"></a>
### `FabAkceRozvrzeni.jeSkryta`

**ID:** `SYMBOL-78a4702fe6a37e49` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:83`

```dart
bool jeSkryta(String id)
```

Vyhodnotí účinné skrytí dlaždice.

**Vstupy, výsledek, účinky a meze:** String → lzeSkryt(id) && skryte.contains(id). Hypo a neznámé ID vracejí false i při nepřípustném obsahu skryte. Neověřuje, zda caller dodal definici widgetu.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-3b6f5dd69de5badd"></a>
### `FabAkceRozvrzeni.viditelne`

**ID:** `SYMBOL-3b6f5dd69de5badd` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:85`

```dart
List<String> get viditelne
```

Vrátí neměnitelný seznam neskrytých ID v uloženém pořadí.

**Vstupy, výsledek, účinky a meze:** Getter filtruje poradi pomocí jeSkryta. Nezávisí na definicích, síti či času. Hypo je zachováno za invariantů modelu; widget může dále filtrovat chybějící definice.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-76ab39e11302354b"></a>
### `FabAkceRozvrzeni.viditelne.@where:1`

**ID:** `SYMBOL-76ab39e11302354b` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:87`

```dart
(id)
```

Propustí do viditelného seznamu jen účinně neskryté ID.

**Vstupy, výsledek, účinky a meze:** Uzávěr neguje jeSkryta(id), bez zápisu. U chráněného hypo vrací true.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-a8d20914d823a57f"></a>
### `FabAkceRozvrzeni.pocetSkrytych`

**ID:** `SYMBOL-a8d20914d823a57f` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:89`

```dart
int get pocetSkrytych
```

Spočítá skrytá ID, která skutečně patří do pořadí.

**Vstupy, výsledek, účinky a meze:** Getter count přes poradi.where(jeSkryta), nikoli prostá velikost libovolné množiny. Používá patička nabídky a jeVychozi.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-0e474ec17cac51c6"></a>
### `FabAkceRozvrzeni.jeVychozi`

**ID:** `SYMBOL-0e474ec17cac51c6` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:91`

```dart
bool get jeVychozi
```

Rozpozná přesné výchozí pořadí bez účinně skrytých dlaždic.

**Vstupy, výsledek, účinky a meze:** PocetSkrytych==0 a listEquals vůči vychoziPoradi. Tento bool rozhodne, zda úložiště klíč smaže místo zápisu JSON.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-e279bb47f7f069cc"></a>
### `FabAkceRozvrzeni.nastavSkryti`

**ID:** `SYMBOL-e279bb47f7f069cc` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:94`

```dart
FabAkceRozvrzeni nastavSkryti(String id, {required bool skryt})
```

Vrátí rozvržení s jedním skrytým nebo zobrazeným ID.

**Vstupy, výsledek, účinky a meze:** String id, povinný bool skryt. Nepovolené ID →this. Jinak kopie množiny, add/remove, unmodifiable set; pořadí se nemění. Žádný zápis prefs, validaci a persistence řeší jiné vrstvy.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-8428b1853b7e4f6f"></a>
### `FabAkceRozvrzeni.presun`

**ID:** `SYMBOL-8428b1853b7e4f6f` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:106`

```dart
FabAkceRozvrzeni presun(int oldIndex, int newIndex)
```

Přesune jednu položku podle indexu cíle před jejím odebráním.

**Vstupy, výsledek, účinky a meze:** OldIndex mimo rozsah →this. Při newIndex>oldIndex nejprve sníží cíl o1, ořízne na 0..length−1; stejná pozice →this. Jinak kopie listu, removeAt a insert, neměnitelný výsledek se stejnou množinou skrytých. Editor onReorderItem převádí svůj index po odebrání na tuto starší sémantiku.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-411a76586c3de027"></a>
### `FabAkceRozvrzeni.toJson`

**ID:** `SYMBOL-411a76586c3de027` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:121`

```dart
Map<String, Object?> toJson()
```

Připraví mapu pro uložení osobního rozvržení.

**Vstupy, výsledek, účinky a meze:** Vrací v=1, order a hidden v pořadí dlaždic. Hidden používá účinné jeSkryta, takže chráněné/nesouvisející položky nevydá. Mapu a seznam hidden vytváří nově; order je původní chráněný list. Bez I/O.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-b80fac0c016eda98"></a>
### `FabAkceRozvrzeni.encode`

**ID:** `SYMBOL-b80fac0c016eda98` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:130`

```dart
String encode()
```

Převede normalizované rozvržení na JSON text.

**Vstupy, výsledek, účinky a meze:** JsonEncode(toJson), bez úložiště a vlastního catch. Platné hodnoty modelu jsou řetězce a číslo verze. Používá uloz.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-ddcd111fdbee5ea0"></a>
### `FabAkceRozvrzeni.decode`

**ID:** `SYMBOL-ddcd111fdbee5ea0` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:132`

```dart
static FabAkceRozvrzeni decode(String? raw)
```

Načte nullable JSON text a při nečitelnosti vrátí výchozí hodnotu.

**Vstupy, výsledek, účinky a meze:** Null/prázdný text →vychozi; jsonDecode a fromJson v catch-all. Neobjekt a chyba parseru skončí výchozím stavem. Neposuzuje původ/identitu účtu ani význam pole v.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-8c8d4a77c20868ef"></a>
### `FabAkceRozvrzeni.fromJson`

**ID:** `SYMBOL-8c8d4a77c20868ef` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:146`

```dart
static FabAkceRozvrzeni fromJson(Object? json)
```

Normalizuje mapu uloženého rozvržení proti současným známým ID.

**Vstupy, výsledek, účinky a meze:** Ne-Map →vychozi. Z order List ponechá první známé stringy; zbývající ID připojí ve výchozím pořadí. Z hidden List ponechá všechna lzeSkryt ID bez vazby na původní order. Doplněné ID tedy může být skryté, pokud bylo v hidden. V se nekontroluje. Výsledek má neměnitelný list/set; běžný JSON neháže, exotický Map může vyhodit při čtení.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-3506cf23fc015864"></a>
### `FabAkceRozvrzeni.==`

**ID:** `SYMBOL-3506cf23fc015864` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:174`

```dart
bool operator ==(Object other)
```

Porovná hodnotovou shodu rozvržení.

**Vstupy, výsledek, účinky a meze:** Object other musí mít stejný typ, shodné pořadí listu a stejnou množinu skrytých. Hash sám pro rovnost nepoužívá; umožňuje _zmen přeskočit ekvivalentní změny.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-ff1654ae123e5762"></a>
### `FabAkceRozvrzeni.hashCode`

**ID:** `SYMBOL-ff1654ae123e5762` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:180`

```dart
int get hashCode
```

Vytvoří hash kompatibilní s hodnotovou rovností.

**Vstupy, výsledek, účinky a meze:** Object.hash nad hashAll(poradi) a skryte.length. Rozdílné stejně velké skryté množiny mohou mít stejný hash; == je přesto rozliší. Kolize není porušením kontraktu.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-c321db6199396867"></a>
### `FabAkceRozvrzeni.toString`

**ID:** `SYMBOL-c321db6199396867` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:183`

```dart
String toString()
```

Vrátí diagnostický text rozvržení.

**Vstupy, výsledek, účinky a meze:** Obsahuje pořadí a skrytou množinu, žádná síť ani zápis. Nejmenuje účet a neobsahuje zdravotní data.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-7f2fd68740b4a82a"></a>
### `rozlozDoRadku`

**ID:** `SYMBOL-7f2fd68740b4a82a` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:187`

```dart
List<List<String>> rozlozDoRadku(List<String> viditelne)
```

Rozdělí seznam viditelných ID na dvousloupcové řádky a samostatnou širokou Korekci.

**Vstupy, výsledek, účinky a meze:** List\<String> →List<List\<String>>. Před širokým ID dokončí případný jeden rozpracovaný prvek; Korekci vloží samotnou. Ostatní páruje po2, poslední lichý ponechá. Nevaliduje duplicity ani neznámá ID, nic neskrývá. Vrací běžné měnitelné listy; volá běžná nabídka po filtru definic.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-49bf1d4e40725722"></a>
### `FabAkceUloziste`

**ID:** `SYMBOL-49bf1d4e40725722` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:211`

```dart
class FabAkceUloziste
```

Zprostředkuje tolerantní místní načítání, ukládání a jednorázový tip.

**Vstupy, výsledek, účinky a meze:** Statické funkce s předanými SharedPreferences, bez síťové synchronizace. Klíče jsou osobní při změně účtu. Chyby loguje; bool setterů nekontroluje a nemá frontu zapisovacích Future.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-36052766ee4a92a8"></a>
### `FabAkceUloziste.nacti`

**ID:** `SYMBOL-36052766ee4a92a8` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:213`

```dart
static FabAkceRozvrzeni nacti(SharedPreferences prefs)
```

Přečte osobní JSON nebo vrátí výchozí rozvržení.

**Vstupy, výsledek, účinky a meze:** Předané prefs.getString(fabAkcePoradi) →decode. Chyba typu/čtení se loguje a vrací vychozi. Sama nedělá reload, neodstraňuje vadná data a nepřidává jméno účtu do klíče.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-02b33efbc6c7ac2f"></a>
### `FabAkceUloziste.uloz`

**ID:** `SYMBOL-02b33efbc6c7ac2f` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:222`

```dart
static Future<void> uloz(
    SharedPreferences prefs,
    FabAkceRozvrzeni rozvrzeni,
  )
```

Po změně zkusí uložit rozvržení nebo odstranit výchozí klíč.

**Vstupy, výsledek, účinky a meze:** Async prefs + rozvrzeni. JeVychozi →remove; jinak setString encode. Await jednotlivé operace, celý catch loguje/pohltí. Ignoruje false a nevrací potvrzení persistence. Souběžné volání neřadí; hlavní nabídka ji volá unawaited.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-51ce50fbbe3d905e"></a>
### `FabAkceUloziste.tipPoprve`

**ID:** `SYMBOL-51ce50fbbe3d905e` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_poradi.dart:239`

```dart
static Future<bool> tipPoprve(SharedPreferences prefs)
```

Rozhodne o nabídnutí tipu a ještě před zobrazením zapíše jeho spotřebu.

**Vstupy, výsledek, účinky a meze:** Prefs.getBool klíče true →false. Jinak await setBool(true), potom true. Výjimka čtení/zápisu →false; false setter není chyba a může vést k opakovanému true. Nezjišťuje, zda UI tip skutečně vykreslilo.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

## Modul `mobile/lib/presentation/widgets/fab_akce_sheet.dart`

<a id="symbol-899d5180a1a3c471"></a>
### `FabAkceDef`

**ID:** `SYMBOL-899d5180a1a3c471` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:29`

```dart
class FabAkceDef
```

Sdružuje vzhled a callback jedné akce bez jejího vykonání.

**Vstupy, výsledek, účinky a meze:** ID, ikona, barvy, název, podtitulek, onTap a volitelný testovací klíč. Neměnná pole; skutečné cíle dodává MainScaffold, rozvržení je neodvozuje.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-3aeb9f638c7f7a98"></a>
### `FabAkceDef.new`

**ID:** `SYMBOL-3aeb9f638c7f7a98` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:31`

```dart
const FabAkceDef({
    required this.id,
    required this.icon,
    required this.color,
    required this.background,
    required this.title,
    required this.subtitle,
    required this.onTap,
    this.klic,
  })
```

Uloží povinný popis akce a případný klíč.

**Vstupy, výsledek, účinky a meze:** Const konstruktor; required id/icon/color/background/title/subtitle/onTap, klic nullable. Bez ověření jedinečnosti ID či I/O.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-505bcae44510c767"></a>
### `FabAkceSheet`

**ID:** `SYMBOL-505bcae44510c767` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:55`

```dart
class FabAkceSheet
```

Zobrazí běžnou nabídku nebo editor pořadí a viditelnosti.

**Vstupy, výsledek, účinky a meze:** StatefulWidget s definice, počáteční rozvrzeni, onZmena a ukazTip. Sám nepíše prefs ani nevykonává jinou akci než dodané callbacky. Parent má odpovědnost za uložení.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-378487decd0f692e"></a>
### `FabAkceSheet.new`

**ID:** `SYMBOL-378487decd0f692e` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:56`

```dart
const FabAkceSheet({
    super.key,
    required this.definice,
    required this.rozvrzeni,
    required this.onZmena,
    this.ukazTip = false,
  })
```

Předá počáteční hodnoty stavu nabídky.

**Vstupy, výsledek, účinky a meze:** Const konstruktor, ukazTip=false, volitelný key, ostatní argumenty required. Nevaliduje úplnost definic a neprovádí zápis.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-b4afac64f33ccb38"></a>
### `FabAkceSheet.createState`

**ID:** `SYMBOL-b4afac64f33ccb38` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:74`

```dart
State<FabAkceSheet> createState()
```

Vytvoří stav nabídky pro danou instanci widgetu.

**Vstupy, výsledek, účinky a meze:** Nový _FabAkceSheetState; AnimationController vzniká při initState, nikoli až při dispose.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-7e26b2063800bdf2"></a>

### `_FabAkceSheetState`

**ID:** `SYMBOL-7e26b2063800bdf2` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:78`

```dart
class _FabAkceSheetState
```

Drží místní rozvržení, režim úprav a animaci nabídky.

**Vstupy, výsledek, účinky a meze:** _r vznikne z widget.rozvrzeni, _upravy=false; žádný didUpdateWidget nepřebírá nové rozvržení. Změna se nejprve promítne místně a potom předá onZmena bez čekání na uložení či rollbacku. Běžný řádek se při velkePismo(context) skládá svisle. Režim úprav má samostatný strom; změna řádku není dokladem úplné přístupnosti editoru.

**Souvislosti:** [Volba textu, průvodce a velikost písma](../../technika/pruvodce-a-stavove-texty.md).

<a id="symbol-6e89c0c1aba73c87"></a>
### `_FabAkceSheetState.initState`

**ID:** `SYMBOL-6e89c0c1aba73c87` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:90`

```dart
void initState()
```

Při vzniku založí ovladač animace i pro nabídku, která se nebude upravovat.

**Vstupy, výsledek, účinky a meze:** Super; AnimationController s vsync=this a260ms. Díky nelínému založení dispose nevyvolá první vytvoření tickeru po zániku. Nezahajuje opakování.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-535eee1e2145f754"></a>
### `_FabAkceSheetState.dispose`

**ID:** `SYMBOL-535eee1e2145f754` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:99`

```dart
void dispose()
```

Uvolní existující animaci při zániku nabídky.

**Vstupy, výsledek, účinky a meze:** _kyv.dispose, super.dispose. Neukládá rozvržení a nečeká na rodičovy zápisy.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-ad3fccaf4377bc0f"></a>
### `_FabAkceSheetState._bezAnimaci`

**ID:** `SYMBOL-ad3fccaf4377bc0f` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:105`

```dart
bool get _bezAnimaci
```

Přečte dostupnou systémovou preferenci omezení animací.

**Vstupy, výsledek, účinky a meze:** MediaQuery.maybeDisableAnimationsOf(context)??false. Použita při zapnutí úprav; kód nemá samostatnou reakci na změnu preference během již běžící animace.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-55c36de01a022b2f"></a>
### `_FabAkceSheetState._zapniUpravy`

**ID:** `SYMBOL-55c36de01a022b2f` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:109`

```dart
void _zapniUpravy()
```

Zapne editaci a podle preference spustí jemnou vratnou animaci.

**Vstupy, výsledek, účinky a meze:** Pokud už _upravy, return. HapticFeedback.selectionClick bez await, setState true, při !bezAnimaci repeat(reverse:true). Bez vlastního catch a bez persistence; režim lze otevřít tlačítkem nebo podržením.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-27eacfd49b520340"></a>
### `_FabAkceSheetState._zapniUpravy.@setState:1`

**ID:** `SYMBOL-27eacfd49b520340` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:112`

```dart
()
```

Přepne lokální příznak do úprav.

**Vstupy, výsledek, účinky a meze:** Přiřadí _upravy=true; bez vlastní validace, I/O a zápisu nastavení.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-c813099421b258a0"></a>
### `_FabAkceSheetState._hotovo`

**ID:** `SYMBOL-c813099421b258a0` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:116`

```dart
void _hotovo()
```

Vrátí editor do běžné nabídky.

**Vstupy, výsledek, účinky a meze:** Stop animace, value=0, setState false. Nabídku nezavírá a nevolá onZmena; Hotovo není Uložit.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-95a38281dc64d1c0"></a>
### `_FabAkceSheetState._hotovo.@setState:1`

**ID:** `SYMBOL-95a38281dc64d1c0` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:119`

```dart
()
```

Vypne lokální režim úprav.

**Vstupy, výsledek, účinky a meze:** Přiřadí _upravy=false. Samotné rozvržení zachová, nezapisuje prefs.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-b26c2b6aea22d10d"></a>
### `_FabAkceSheetState._zmen`

**ID:** `SYMBOL-b26c2b6aea22d10d` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:122`

```dart
void _zmen(FabAkceRozvrzeni next)
```

Promítne novou hodnotu a oznámí ji rodiči.

**Vstupy, výsledek, účinky a meze:** Hodnotově stejné next →return. Jinak setState _r=next, pak synchronní widget.onZmena(next). Chyba rodičova callbacku se propustí až po lokální změně, bez rollback.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-39bab6b8a29ba5a9"></a>
### `_FabAkceSheetState._zmen.@setState:1`

**ID:** `SYMBOL-39bab6b8a29ba5a9` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:124`

```dart
()
```

Uloží připravené rozvržení do stavu editoru.

**Vstupy, výsledek, účinky a meze:** Uzávěr přiřadí _r=next. Rovnost otestoval obal; persistence následuje odděleně u rodiče.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-3f9b07ca9e5d016d"></a>
### `_FabAkceSheetState.build`

**ID:** `SYMBOL-3f9b07ca9e5d016d` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:128`

```dart
Widget build(BuildContext context)
```

Vybere běžnou či editační podobu a sestaví mapu definic.

**Vstupy, výsledek, účinky a meze:** AppLocalizations required; map podle d.id, při duplicitním ID vyhraje poslední definice. Deleguje _rezimUprav nebo _nabidka. Layout přečten staticky, bez vykreslení.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-190c22affec40b60"></a>
### `_FabAkceSheetState._nabidka`

**ID:** `SYMBOL-190c22affec40b60` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:138`

```dart
Widget _nabidka(AppLocalizations l10n, Map<String, FabAkceDef> defs)
```

Sestaví rolovatelnou nabídku v účinném pořadí.

**Vstupy, výsledek, účinky a meze:** Filtr viditelne podle defs.containsKey, rozlozDoRadku, nadpis, výzva, Upravit a volitelný tip. Patička se řídí všemi _r.pocetSkrytych, ne jen existujícími defs. Chybějící definice se vynechá; současný MainScaffold dodává všech 9. Bez zápisu.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-af8b98c0b5aa44a4"></a>

### `_FabAkceSheetState._radek`

**ID:** `SYMBOL-af8b98c0b5aa44a4` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:212`

```dart
Widget _radek(
    AppLocalizations l10n,
    List<String> radek,
    Map<String, FabAkceDef> defs,
  )
```

Vloží dlaždice do široké, vodorovné nebo svislé podoby podle řádku a písma.

**Vstupy, výsledek, účinky a meze:** Očekává neprázdný řádek a existující definice; jinak first/defs[id]! mohou selhat. Jediná široká položka se vykreslí přímo. Jinak při textScaler.scale(10)>=16 vytvoří Column se stretch, všemi položkami v jejich pořadí a rozestupem12 mezi nimi. Při menším písmu použije dvě Expanded v Row s mezerou 12; chybějící druhé místo zůstane prázdné. Každá dlaždice dostane stabilní klíč, longPressHint a obsluhu editace. Původní pořadí a akce se nemění. Strom byl přečten, nikoli vykreslen ve Flutteru.

**Souvislosti:** [Volba textu, průvodce a velikost písma](../../technika/pruvodce-a-stavove-texty.md).

<a id="symbol-48cf13cf5f40688a"></a>
### `_FabAkceSheetState._radek.dlazdice`

**ID:** `SYMBOL-48cf13cf5f40688a` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:217`

```dart
Widget dlazdice(String id)
```

Z konkrétní definice vytvoří přístupnou akční dlaždici.

**Vstupy, výsledek, účinky a meze:** ID →Semantics s nápovědou podržení a _ActionTile. Použije explicitní klic nebo fab_akce_ID; šířku určí siroke. Nenastavuje viditelnost ani vlastní cíl.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-204dacd645ec4e3a"></a>
### `_FabAkceSheetState._rezimUprav`

**ID:** `SYMBOL-204dacd645ec4e3a` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:267`

```dart
Widget _rezimUprav(AppLocalizations l10n, Map<String, FabAkceDef> defs)
```

Sestaví seznam všech ID k přesunu, skrývání a obnovení.

**Vstupy, výsledek, účinky a meze:** Včetně skrytých položek; ReorderableListView s vlastními handles, onReorderItem, tlačítky Obnovit výchozí a Hotovo. _radekUpravy dostane index v plném pořadí. Reset nevyžaduje potvrzovací dialog. Render staticky.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-23efc7ba1af4a4d4"></a>
### `_FabAkceSheetState._rezimUprav.@onReorderItem:1`

**ID:** `SYMBOL-23efc7ba1af4a4d4` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:290`

```dart
(oldIndex, newIndex)
```

Převede nový index po odebrání na kontrakt modelu a oznámí změnu.

**Vstupy, výsledek, účinky a meze:** OldIndex/newIndex od listu; při cíli za původním přičte 1, pak _r.presun a _zmen. Neprovádí samostatný přenos do prefs.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-508926804b02ed49"></a>
### `_FabAkceSheetState._rezimUprav.@onPressed:1`

**ID:** `SYMBOL-508926804b02ed49` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:308`

```dart
()
```

Obnoví výchozí pořadí a odkryje všechny akce.

**Vstupy, výsledek, účinky a meze:** Předá FabAkceRozvrzeni.vychozi do _zmen; toto je reset tlačítko. Nečistí zdravotní data ani příznak tipu.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-8c36818c6fdaadf7"></a>
### `_FabAkceSheetState._radekUpravy`

**ID:** `SYMBOL-8c36818c6fdaadf7` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:327`

```dart
Widget _radekUpravy(
    AppLocalizations l10n,
    int index,
    int pocet,
    String id,
    FabAkceDef? d,
  )
```

Vykreslí jeden editační řádek a jeho ovladače.

**Vstupy, výsledek, účinky a meze:** L10n,index,pocet,id,nullable definice. Bez definice keyed SizedBox. Skrytý řádek poloprůhledný s popiskem, chráněný má zámek. Šipky vypnuté na hranicích, drag handle i podržení, oko jen lzeSkryt. Rámeček a otáčení podle _kyv. Samostatný systémový čtečkový průchod neověřen.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-8f336f3b8f55e0b8"></a>
### `_FabAkceSheetState._radekUpravy.@callback:1`

**ID:** `SYMBOL-8f336f3b8f55e0b8` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:404`

```dart
()
```

Posune editační řádek o jednu pozici nahoru.

**Vstupy, výsledek, účinky a meze:** Uzávěr _zmen(_r.presun(index,index−1)). Widget jej nabízí jen index>0; přímé volání spoléhá na oříznutí modelu.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-96df5ed1388dace2"></a>
### `_FabAkceSheetState._radekUpravy.@callback:2`

**ID:** `SYMBOL-96df5ed1388dace2` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:412`

```dart
()
```

Posune editační řádek o jednu pozici dolů.

**Vstupy, výsledek, účinky a meze:** Uzávěr předá index+2, protože model odečítá vyjímanou položku. Widget jej nabízí jen index<pocet−1.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-9c7b19ea190c20e2"></a>
### `_FabAkceSheetState._radekUpravy.@onPressed:1`

**ID:** `SYMBOL-9c7b19ea190c20e2` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:421`

```dart
()
```

Přepne skrytí konkrétní dlaždice.

**Vstupy, výsledek, účinky a meze:** Zachycené id/skryta →nastavSkryti(skryt:!skryta) a _zmen. Oko existuje jen pro lzeSkryt; model navíc sám chrání Hypo.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-f9a493723fdabab2"></a>
### `_FabAkceSheetState._radekUpravy.@builder:1`

**ID:** `SYMBOL-f9a493723fdabab2` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:452`

```dart
(context, child)
```

Vykreslí aktuální náklon řádku.

**Vstupy, výsledek, účinky a meze:** Transform.rotate s úhlem (value−0.5)*0.017*smer*(isAnimating?1:0), smer střídá znaménko podle indexu. Přibližně ±0,49°; zastavený controller dává 0. Předaný child se znovu nesestavuje tímto callbackem. Pouze statická revize.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-b58ae03ba07dd04b"></a>
### `_Uchyt`

**ID:** `SYMBOL-b58ae03ba07dd04b` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:462`

```dart
class _Uchyt
```

Označuje horní okraj listu vizuálním úchytem.

**Vstupy, výsledek, účinky a meze:** Stateless dekorace bez akcí, vlastní navigace a semantics obsluhy.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-d7933efff4e89bf0"></a>
### `_Uchyt.new`

**ID:** `SYMBOL-d7933efff4e89bf0` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:463`

```dart
const _Uchyt()
```

Vytvoří dekorativní úchyt.

**Vstupy, výsledek, účinky a meze:** Const bez argumentů a bez I/O.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-c30bbfa2cf60509e"></a>
### `_Uchyt.build`

**ID:** `SYMBOL-c30bbfa2cf60509e` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:465`

```dart
Widget build(BuildContext context)
```

Sestaví vystředěný krátký pruh.

**Vstupy, výsledek, účinky a meze:** Container38×4, horní/dolní mezery 4/14, zaoblení 2 a barva border2. Neobsluhuje samotné gesto zavření sheetu.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-7feacc7956347558"></a>
### `_Tip`

**ID:** `SYMBOL-7feacc7956347558` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:481`

```dart
class _Tip
```

Zobrazuje dodanou nápovědu k úpravě nabídky.

**Vstupy, výsledek, účinky a meze:** StatelessWidget s text; rozhodnutí ukazTip je mimo něj. Neukládá informaci o přečtení.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-6d10807ecfb5fb41"></a>
### `_Tip.new`

**ID:** `SYMBOL-6d10807ecfb5fb41` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:482`

```dart
const _Tip({required this.text})
```

Převezme povinný text tipu.

**Vstupy, výsledek, účinky a meze:** Const konstruktor bez I/O a validace.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-0785de047bdd80b5"></a>
### `_Tip.build`

**ID:** `SYMBOL-0785de047bdd80b5` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:486`

```dart
Widget build(BuildContext context)
```

Vloží nápovědu s ikonou žárovky a tématickou barvou.

**Vstupy, výsledek, účinky a meze:** AccentPalette podle context, testovací key fab_tip_poradi, zalomitelný Expanded text. Bez tlačítka zavřít a bez persistence.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-bce27026d0d66d21"></a>
### `_ActionTile`

**ID:** `SYMBOL-bce27026d0d66d21` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:516`

```dart
class _ActionTile
```

Představuje běžnou dlaždici s odděleným klepnutím a podržením.

**Vstupy, výsledek, účinky a meze:** Definice, bool siroka, VoidCallback onLongPress. Stateless; klepnutí vykoná def.onTap, podržení otevře editor. Sama neurčuje cíl ani skrytí.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-cb20439d09e0effb"></a>
### `_ActionTile.new`

**ID:** `SYMBOL-cb20439d09e0effb` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:517`

```dart
const _ActionTile({
    super.key,
    required this.def,
    required this.siroka,
    required this.onLongPress,
  })
```

Uloží definici a způsob zobrazení dlaždice.

**Vstupy, výsledek, účinky a meze:** Const s optional key, required def/siroka/onLongPress. Bez I/O.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

<a id="symbol-e93ba9a476632a3f"></a>
### `_ActionTile.build`

**ID:** `SYMBOL-e93ba9a476632a3f` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:530`

```dart
Widget build(BuildContext context)
```

Sestaví klikací plochu se jménem, podtitulem a ikonou.

**Vstupy, výsledek, účinky a meze:** Material/InkWell, onTap a onLongPress oddělené. Siroka řadí ikonu a text vodorovně, ostatní svisle; rozdílné padding/rozměry. Text bere z definice. Bez samostatného čekání či zamčení akcí. Statická kontrola layoutu.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).

## Modul `mobile/lib/presentation/widgets/main_scaffold.dart`

<a id="symbol-c8924706e1a1862b"></a>

### `_MainScaffoldState._openActionSheet`

**ID:** `SYMBOL-c8924706e1a1862b` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:305`

```dart
Future<void> _openActionSheet()
```

Otevře nabídku akcí s osobním pořadím a pokusem o jednorázový tip.

**Vstupy, výsledek, účinky a meze:** Nejdřív výchozí hodnoty, potom prefs/nacti/tipPoprve v catch. Po await kontrola mounted, lokalizace a showModalBottomSheet s isScrollControlled=true a novým useSafeArea=true. Vnitřní SafeArea navazuje na spodní systémový okraj. Chyba úložiště nebrání otevření, chyba samotného sheetu propaguje. Tip může být označen před zánikem stránky nebo neúspěšným otevřením; chybí zámek více otevření. Změna systémového odsazení byla přezkoumána ve zdroji, ne měřením pixelů telefonu.

**Souvislosti:** [Volba textu, průvodce a velikost písma](../../technika/pruvodce-a-stavove-texty.md).

<a id="ui-4d59e0e19e94a073"></a>
**Otevření dialogu `UI-4d59e0e19e94a073`** (`showModalBottomSheet<void>`, `main_scaffold.dart:320`, vlastník `_MainScaffoldState._openActionSheet`): Spodní list rychlých akcí pod „+“ (`showModalBottomSheet<void>`, `isScrollControlled` a `useSafeArea`). Pořadí dlaždic a jednorázový tip se načtou z úložiště; při chybě se použije výchozí pořadí a list se otevře vždy. Obsah je `FabAkceSheet` s akcemi Hypo, Pero a trasami; každá změna pořadí se ukládá hned.

<a id="symbol-2d7bdbaecaa88687"></a>
### `_MainScaffoldState._openActionSheet.@builder:1`

**ID:** `SYMBOL-2d7bdbaecaa88687` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:334`

```dart
(ctx)
```

Dodá všech devět definic do upravitelného sheetu.

**Vstupy, výsledek, účinky a meze:** Ctx patří modal sheetu, outer context hlavní stránce. Definice mají stabilní ID, lokalizované texty a původní cíle. Předá načtené rozvrzeni,ukazTip a callback persistence; SafeArea chrání systémový okraj. Úloha nabídky sama nic nepočítá ani nezapisuje dávku.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).










<a id="symbol-100aa408fa5cd971"></a>
### `_MainScaffoldState._openActionSheet.@builder:1.@onZmena:1`

**ID:** `SYMBOL-100aa408fa5cd971` · **Umístění:** `mobile/lib/presentation/widgets/main_scaffold.dart:354`

```dart
(r)
```

Při každé změně zahájí tolerantní uložení bez čekání UI.

**Vstupy, výsledek, účinky a meze:** Zachytí nullable prefs; při nenull unawaited FabAkceUloziste.uloz(p,r). Při chybě získání prefs nemá kam psát. Bez fronty, potvrzení uživateli, čekání při zavření či rollback.

**Souvislosti:** [Rozvržení, ukládání, úpravy a chybové stavy](../../technika/nabidka-akci.md); [přihlášení a osobní úklid](../../technika/uklid-uctu.md).


<a id="symbol-c314ad8dd84d056e"></a>
### `_FabAkceSheetState._nabidka.@where:1`

**ID:** `SYMBOL-c314ad8dd84d056e` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:142`

```dart
(id)
```

Vybere viditelné ID, kterým v předaných definicích chybí odpovídající akce.

**Vstupy, výsledek, účinky a meze:** Callback přijímá String id, zachytává mapu defs a vrací !defs.containsKey(id). Původní where vytvoří seznam chybějících ID, který se použije v technickém logu. Filtr skutečně vykreslovaných řádků je samostatné where(defs.containsKey). Callback nevytváří náhradní akci, nemění rozvržení ani počet uživatelem skrytých položek. Byl vykonán v původním builderu se záznamovými prvky.

**Souvislosti:** [Přítomnost definice a její cíl](../../technika/hlavni-ramec-a-akce.md) · [Pravidla editoru](../../technika/nabidka-akci.md).

<a id="symbol-5de601df784e6764"></a>
<a id="symbol-7a71fa5c060dd86d"></a>
<a id="symbol-b3ec0dd7b8c5cea8"></a>
<a id="symbol-bad03cb699aad5b1"></a>
<a id="symbol-937486a3c6f6d5e6"></a>
<a id="symbol-4e964338c2500191"></a>
<a id="symbol-491fe98d803b5fd9"></a>
<a id="symbol-081a551883d66def"></a>
<a id="symbol-48a830972c8ad155"></a>

### Současné obsluhy devíti rychlých akcí

Stabilní ID dlaždic a jejich cíle vysvětluje [současná factory](definice-rychlych-akci.md). Historické kotvy dřívějších devíti inline callbacků jsou zachované pro odkazy; tyto odstraněné zdrojové funkce se již nepočítají do aktivního inventáře. Sedm tras nyní používá různé instance jedné closure, Hypo a Pero dvě samostatné async obsluhy a rámec dodává čtyři vstupy. [Rámec a pořadí zavření/cíle](../../technika/hlavni-ramec-a-akce.md).

## Současná společná factory

`_MainScaffoldState._openActionSheet` nyní dodává zavření a tři druhy otevření do `fabAkceDefinice`; seznam devíti položek již nesestavuje inline. Callback builder stále vytvoří SafeArea/FabAkceSheet a onZmena zahájí zápis dostupných předvoleb bez čekání. Nové chybějící definice se v běžné nabídce logují a vynechají; v přímém řádku vytvoří prázdný keyed widget. [Všech šest definic factory](definice-rychlych-akci.md) · [Všech 31 současných definic rámce](hlavni-ramec.md).
