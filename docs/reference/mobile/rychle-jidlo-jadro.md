# Rychlé jídlo: hledání, sacharidy a zápis

[Reference](../README.md) · [Technická kapitola](../../technika/rychle-jidlo.md) · [Matematika](../../medicina/sacharidy-rychleho-jidla.md)

Vlastník: mobil / jídlo a katalog. Platnost: [evidence vydání](../../zmeny/vydani.md). Tři celé nové moduly, celý QuickAddState a tři aktualizované importní karty.120 izolovaných kontrol původního Dartu; explicitní RAM DB/API nosiče bez skutečných dat, sítě a Flutteru.

## Modul `mobile/lib/core/nutrition/hledani_jidel.dart`

<a id="symbol-c2d9604725c4def2"></a>
### `normalizovatNazev`

**ID:** `SYMBOL-c2d9604725c4def2` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:42`

```dart
String normalizovatNazev(String text)
```

Připraví z názvu jednoduchý klíč pro hledání jídla.

**Vstupy, výsledek, účinky a meze:** String →String. ToLowerCase, ruční tabulka náhrad vybraných latinských znaků, vše mimo ASCII a-z0-9 změní na mezery, trim. Není Unicode NFC ani jazyková normalizace všech abeced: rozložený akcent může rozdělit slovo, čínské znaky zmizí. Žádné I/O; není to stejný klíč jako katalogová duplicita.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-f42251e21ba8a355"></a>
### `slovaNazvu`

**ID:** `SYMBOL-f42251e21ba8a355` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:53`

```dart
List<String> slovaNazvu(String text)
```

Rozdělí hledaný normalizovaný název na slova.

**Vstupy, výsledek, účinky a meze:** Prázdný výsledek normalizace →const prázdný list; jinak split jediné mezery. Používá substring hledání i podobnost.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-da7b42ba8cf15606"></a>
### `odpovidaHledani`

**ID:** `SYMBOL-da7b42ba8cf15606` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:60`

```dart
bool odpovidaHledani(String nazev, String dotaz)
```

Vyfiltruje katalog podle všech slov dotazu v libovolném pořadí.

**Vstupy, výsledek, účinky a meze:** Nazev,dotaz →bool. Prázdná normalizovaná slova →true. Jinak každé musí být substringem celého normalizovaného názvu; nepotřebuje samostatné slovo ani unikátní výskyt. Dotaz složený jen z interpunkce či neznámé abecedy tak nic nefiltruje. Používá QuickAddState.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-aa6ec308598a4c25"></a>
### `_vyznamnaSlova`

**ID:** `SYMBOL-aa6ec308598a4c25` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:75`

```dart
List<String> _vyznamnaSlova(String text)
```

Pro podobnost vybere delší slova s informací o názvu.

**Vstupy, výsledek, účinky a meze:** Ze slovaNazvu ponechá délku>=3, mimo explicitní výplňová slova a mimo int.tryParse. Duplicity zachová; alfanumerické12a může projít. Nejde o jazykový rozbor potraviny.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-f40ec2a835e2a5b0"></a>
### `_stejneSlovo`

**ID:** `SYMBOL-f40ec2a835e2a5b0` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:84`

```dart
bool _stejneSlovo(String a, String b)
```

Rozpozná přesnou shodu nebo dostatečně dlouhý společný začátek dvou slov.

**Vstupy, výsledek, účinky a meze:** Rovnost →true. Jinak kratší délka<4 →false; porovná prefix a vyžaduje max(4,kratší−2) znaků. Heuristika pro koncovky, může spojit různá slova. Bez I/O.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-e604131d7c5577b0"></a>
### `PodobneJidlo`

**ID:** `SYMBOL-e604131d7c5577b0` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:98`

```dart
class PodobneJidlo
```

Přenáší katalogovou položku a skóre nabídky podobného jídla.

**Vstupy, výsledek, účinky a meze:** MealEntity jidlo a double skore. Skóre udává poměr slov dotazu nalezených v názvu, není pravděpodobnost identity či správné výživy.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-28be6e05442324b8"></a>
### `PodobneJidlo.new`

**ID:** `SYMBOL-28be6e05442324b8` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:100`

```dart
const PodobneJidlo(this.jidlo, this.skore)
```

Uloží jídlo a skóre bez dodatečné validace.

**Vstupy, výsledek, účinky a meze:** Const poziční konstruktor. Callsite počítá skóre v rozsahu 0..1; samotný konstruktor ho neomezuje.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-59214ad642bbdb45"></a>
### `podobnaJidla`

**ID:** `SYMBOL-59214ad642bbdb45` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:108`

```dart
List<PodobneJidlo> podobnaJidla(
  String popis,
  Iterable<MealEntity> katalog, {
  int max = 3,
})
```

Nabídne nejvýše max katalogových jídel podobných popisu.

**Vstupy, výsledek, účinky a meze:** Prázdná významná slova →[]. Pro každé jídlo spočítá oba směry prefixových shod. Přijme všechna slova dotazu v názvu, nebo všechna slova názvu v dotazu při počet(název)*2>=počet(dotaz). Skóre dotazové shody/délka dotazu; řadí skóre sestupně, oblíbené, kratší původní název. Max default 3, záporná hodnota není validovaná a může způsobit RangeError. Bez přesného pořadí úplných remíz; duplicitní slova se počítají vícekrát.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-938d5aa33942ffa4"></a>
### `podobnaJidla.@where:1`

**ID:** `SYMBOL-938d5aa33942ffa4` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:127`

```dart
(d)
```

Počítá slova dotazu, pro která existuje podobné slovo názvu.

**Vstupy, výsledek, účinky a meze:** Pro každé d volá any nad názvem s _stejneSlovo. Každý opakovaný výskyt dotazu je samostatně započten.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-013705b1c066ff78"></a>
### `podobnaJidla.@where:1.@any:1`

**ID:** `SYMBOL-013705b1c066ff78` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:127`

```dart
(n)
```

Porovná jedno slovo dotazu s jedním slovem názvu.

**Vstupy, výsledek, účinky a meze:** Uzávěr používá původní _stejneSlovo(d,n); bez zápisů.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-835abde178083774"></a>
### `podobnaJidla.@where:2`

**ID:** `SYMBOL-835abde178083774` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:129`

```dart
(n)
```

Počítá slova názvu pokrytá dotazem.

**Vstupy, výsledek, účinky a meze:** Pro každé n volá any nad dotazem; duplikáty názvu se nededuplikují. Tento počet vstupuje do větve poloviny popisu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-4989740b6f56b5b9"></a>
### `podobnaJidla.@where:2.@any:1`

**ID:** `SYMBOL-4989740b6f56b5b9` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:129`

```dart
(d)
```

Ověří prefixovou shodu slova názvu s dotazem.

**Vstupy, výsledek, účinky a meze:** _stejneSlovo(d,n) v opačném průchodu kolekcemi; bez I/O.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-719896025de05940"></a>
### `podobnaJidla.@sort:1`

**ID:** `SYMBOL-719896025de05940` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:136`

```dart
(a, b)
```

Upřednostní lépe pokrytý, oblíbený a kratší katalogový název.

**Vstupy, výsledek, účinky a meze:** Nejprve b.skore.compareTo(a.skore), pak isFavorite, pak name.length. Při rovnosti všeho 0 bez dalšího stabilizačního ID.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-4d70d6dc256d3063"></a>
### `nazvyProAi`

**ID:** `SYMBOL-4d70d6dc256d3063` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:155`

```dart
List<String> nazvyProAi(
  Iterable<MealEntity> katalog, {
  Map<int, int> pocetZaznamu = const <int, int>{},
  int max = kMaxNazvuProAi,
})
```

Připraví pouze očištěné názvy katalogu pro AI dotaz.

**Vstupy, výsledek, účinky a meze:** Katalog, počty záznamů dle lokálního ID, max default 200. Řadí oblíbené/časté/vyšší ID. Vynechá názvy odmítnuté vycistitNazev, zkrátí na 80 runes a deduplikuje pomocí klicNazvu. Názvy neposílá sama; nevrací množství ani četnosti. Parametr max může caller zvýšit;200 je default. Max<=0 →[]. Text názvu může sám obsahovat osobní údaj, kód nepřepisuje jeho význam.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-47eeab78b35f139a"></a>
### `nazvyProAi.@sort:1`

**ID:** `SYMBOL-47eeab78b35f139a` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:166`

```dart
(a, b)
```

Určí přednost názvů pro omezený AI seznam.

**Vstupy, výsledek, účinky a meze:** Oblíbené před neoblíbenými, početZaznamu sestupně s default 0, nakonec lokální ID sestupně. Vyšší ID je pořadová heuristika, nikoli čtení času vzniku.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-0bde7ee4dfdb256f"></a>
### `overitShoduKatalogu`

**ID:** `SYMBOL-0bde7ee4dfdb256f` · **Umístění:** `mobile/lib/core/nutrition/hledani_jidel.dart:187`

```dart
MealEntity? overitShoduKatalogu(
  String? shoda,
  Iterable<String> odeslaneNazvy,
  Iterable<MealEntity> katalog,
)
```

Ověří AI vrácený název proti odeslanému seznamu a současnému katalogu.

**Vstupy, výsledek, účinky a meze:** Nullable shoda; null/prázdný klicNazvu/neodeslaný klíč →null. Prochází aktuální katalog, očistí a zkrátí každé jméno stejně na 80 runes; vrátí první shodnou položku. Porovnání ignoruje velikost/mezerování, zachovává diakritiku. Není to stabilní ID: dvě různá dlouhá jména se stejným začátkem mohou kolidovat a vyhraje první aktuální pořadí.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

## Modul `mobile/lib/core/nutrition/rychle_jidlo.dart`

<a id="symbol-dc62799f9aaa9661"></a>
### `PuvodSacharidu`

**ID:** `SYMBOL-dc62799f9aaa9661` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:23`

```dart
enum PuvodSacharidu
```

Rozliší původ čísla pro prezentační kontext.

**Vstupy, výsledek, účinky a meze:** Enum katalog,rucne,odhadAiPotvrzeny. Nevypočítává dávku ani sám nemění hodnotu; vlastní zápis a nabídka používají explicitní parametry.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-a896b6dc9906bf11"></a>
### `ChybaSacharidu`

**ID:** `SYMBOL-a896b6dc9906bf11` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:36`

```dart
enum ChybaSacharidu
```

Rozliší, proč není možné použít součet sacharidů.

**Vstupy, výsledek, účinky a meze:** chybi,mimoRozsah,neznamePolozky,zadnaPolozka. Chybějící hodnota není nula; UI převádí důvod na svůj text.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-bb869f84524d7528"></a>
### `zkontrolovatSacharidy`

**ID:** `SYMBOL-bb869f84524d7528` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:51`

```dart
ChybaSacharidu? zkontrolovatSacharidy(double? g)
```

Zkontroluje konečné kladné číslo sacharidů nejvýše 500g.

**Vstupy, výsledek, účinky a meze:** Double? →null při platnosti; null →chybi, nefinite/<=0/>500 →mimoRozsah. Nezaokrouhluje, takže 0.001 projde. Jde o místní mez vstupu, server má vlastní profilový limit.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-94a9ebbe355616e2"></a>
### `zaokrouhlitDesetiny`

**ID:** `SYMBOL-94a9ebbe355616e2` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:60`

```dart
double zaokrouhlitDesetiny(double v)
```

Zaokrouhlí hodnotu na desetinu.

**Vstupy, výsledek, účinky a meze:** (v*10).roundToDouble()/10. Neprovádí validaci ani změnu jednotky. Volá škálování jednotlivých maker i součet. Pořadí tohoto kroku vůči sčítání je významné.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-7922825b634b4539"></a>
### `cisloSacharidu`

**ID:** `SYMBOL-7922825b634b4539` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:63`

```dart
String cisloSacharidu(double v)
```

Formátuje již připravené sacharidy s jednou desetinnou číslicí.

**Vstupy, výsledek, účinky a meze:** ToStringAsFixed(1), odstranění koncového .0, desetinná čárka. Předpokládá číslo z výpočtu; přímo předané 12.34 zobrazí 12,3, ale vstupní double nezmění. Není obecnou zárukou stejné přesnosti libovolného calleru.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-01701d20ddc51bf5"></a>
### `cisloPorce`

**ID:** `SYMBOL-01701d20ddc51bf5` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:72`

```dart
String cisloPorce(double v)
```

Formátuje porci nejvýše na dvě desetinná místa.

**Vstupy, výsledek, účinky a meze:** ToStringAsFixed(2), odstranění koncových nul a tečky, desetinná čárka. Nemění uloženou hodnotu ani nevaliduje rozsah.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-2577a01d0bc97844"></a>
### `_krat`

**ID:** `SYMBOL-2577a01d0bc97844` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:81`

```dart
double? _krat(double? v, double f)
```

Přepočítá známé makro faktorem a zaokrouhlí je na desetinu.

**Vstupy, výsledek, účinky a meze:** Nullable v a double f. Null zůstane null; jinak zaokrouhlitDesetiny(v*f). Bez validace porce či faktoru, které zajišťuje okolní tok.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-f88a7c11df4b0f3f"></a>
### `PolozkaOdhadu`

**ID:** `SYMBOL-f88a7c11df4b0f3f` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:84`

```dart
class PolozkaOdhadu
```

Drží původní validovanou položku AI a její současnou snědenou porci.

**Vstupy, výsledek, účinky a meze:** Puvodni PolozkaKatalogu, porce double, zahrnuta bool. Přepočty jsou gettery z původní hodnoty, takže opakovaná změna porce nezačíná z předchozí zaokrouhlené kopie. Constructor sám nevaliduje.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-6d0b10b2492995a9"></a>
### `PolozkaOdhadu.new`

**ID:** `SYMBOL-6d0b10b2492995a9` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:87`

```dart
const PolozkaOdhadu({
    required this.puvodni,
    required this.porce,
    this.zahrnuta = true,
  })
```

Vytvoří položku pro kontrolu AI odhadu.

**Vstupy, výsledek, účinky a meze:** Const required puvodni/porce, zahrnuta=true. Zachová odkazy a hodnoty bez I/O.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-43aa8be9e3ae898d"></a>
### `PolozkaOdhadu.nazev`

**ID:** `SYMBOL-43aa8be9e3ae898d` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:102`

```dart
String get nazev
```

Vrátí původní jméno položky.

**Vstupy, výsledek, účinky a meze:** Puvodni.nazev beze změny; neodstraňuje označení odhad.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-485d51a4cd8d527d"></a>
### `PolozkaOdhadu.jednotka`

**ID:** `SYMBOL-485d51a4cd8d527d` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:103`

```dart
String get jednotka
```

Vrátí jednotku původní i upravované porce.

**Vstupy, výsledek, účinky a meze:** Puvodni.jednotka; změna porce nepřepíná jednotku automaticky.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-38ef1e653e00dc71"></a>
### `PolozkaOdhadu.jeOdhad`

**ID:** `SYMBOL-38ef1e653e00dc71` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:105`

```dart
bool get jeOdhad
```

Pozná přesný textový příznak odhadu v názvu.

**Vstupy, výsledek, účinky a meze:** TrimRight().endsWith("(odhad)") s rozlišením velikosti. Jiný jazyk/velké písmeno neprojde; nejde o posouzení spolehlivosti hodnot.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-8391f4c52ce70d1a"></a>
### `PolozkaOdhadu._faktor`

**ID:** `SYMBOL-8391f4c52ce70d1a` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:108`

```dart
double get _faktor
```

Určí poměr snědené a původní porce.

**Vstupy, výsledek, účinky a meze:** Pokud puvodni.porce>0, porce/puvodni.porce, jinak 1. Fallback není důkaz platnosti nevalidního původního vstupu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-4828b1d0b3165689"></a>
### `PolozkaOdhadu.sacharidy`

**ID:** `SYMBOL-4828b1d0b3165689` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:110`

```dart
double? get sacharidy
```

Vrátí g sacharidů za upravenou snědenou porci.

**Vstupy, výsledek, účinky a meze:** Getter _krat(puvodni.sacharidy,_faktor). Null zůstává neznámé, známé se násobí poměrem porcí a zaokrouhlí na 0.1. Bez zápisu a další validace; zahrnuta se zohlední až v součtu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-bdc06e2904433d65"></a>
### `PolozkaOdhadu.kcal`

**ID:** `SYMBOL-bdc06e2904433d65` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:112`

```dart
double? get kcal
```

Vrátí kcal za upravenou snědenou porci.

**Vstupy, výsledek, účinky a meze:** Getter _krat(puvodni.kcal,_faktor). Null zůstává neznámé, známé se násobí poměrem porcí a zaokrouhlí na 0.1. Bez zápisu a další validace; zahrnuta se zohlední až v součtu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-9f162c20853f43e2"></a>
### `PolozkaOdhadu.bilkoviny`

**ID:** `SYMBOL-9f162c20853f43e2` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:113`

```dart
double? get bilkoviny
```

Vrátí g bílkovin za upravenou snědenou porci.

**Vstupy, výsledek, účinky a meze:** Getter _krat(puvodni.bilkoviny,_faktor). Null zůstává neznámé, známé se násobí poměrem porcí a zaokrouhlí na 0.1. Bez zápisu a další validace; zahrnuta se zohlední až v součtu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-b0b3169b725b2d31"></a>
### `PolozkaOdhadu.tuky`

**ID:** `SYMBOL-b0b3169b725b2d31` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:114`

```dart
double? get tuky
```

Vrátí g tuků za upravenou snědenou porci.

**Vstupy, výsledek, účinky a meze:** Getter _krat(puvodni.tuky,_faktor). Null zůstává neznámé, známé se násobí poměrem porcí a zaokrouhlí na 0.1. Bez zápisu a další validace; zahrnuta se zohlední až v součtu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-6248ac54a0c4b6d5"></a>
### `PolozkaOdhadu.vlaknina`

**ID:** `SYMBOL-6248ac54a0c4b6d5` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:115`

```dart
double? get vlaknina
```

Vrátí g vlákniny za upravenou snědenou porci.

**Vstupy, výsledek, účinky a meze:** Getter _krat(puvodni.vlaknina,_faktor). Null zůstává neznámé, známé se násobí poměrem porcí a zaokrouhlí na 0.1. Bez zápisu a další validace; zahrnuta se zohlední až v součtu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-5a9c5e0bd091006b"></a>
### `PolozkaOdhadu.gramyPorce`

**ID:** `SYMBOL-5a9c5e0bd091006b` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:116`

```dart
double? get gramyPorce
```

Vrátí g hmotnosti za upravenou snědenou porci.

**Vstupy, výsledek, účinky a meze:** Getter _krat(puvodni.gramyPorce,_faktor). Null zůstává neznámé, známé se násobí poměrem porcí a zaokrouhlí na 0.1. Bez zápisu a další validace; zahrnuta se zohlední až v součtu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-8c79985bb3385276"></a>
### `PolozkaOdhadu.copyWith`

**ID:** `SYMBOL-8c79985bb3385276` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:118`

```dart
PolozkaOdhadu copyWith({double? porce, bool? zahrnuta})
```

Změní porci nebo zahrnutí při zachování původního odhadu.

**Vstupy, výsledek, účinky a meze:** Nullable parametry znamenají ponechat současnou hodnotu; lze výslovně zahrnuta=false. Vytváří nový objekt, bez validace a I/O.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-e0c670a147119867"></a>
### `RadekOdhadu`

**ID:** `SYMBOL-e0c670a147119867` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:125`

```dart
class RadekOdhadu
```

Uchová buď platnou položku, nebo její chybu a původní název.

**Vstupy, výsledek, účinky a meze:** Nullable polozka/chyba/nazevZeVstupu. Typ nevynucuje výlučnost stavů, správnou kombinaci vytváří _radek. Neplatný řádek se nemusí ztratit z UI.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-b140388ca8a62551"></a>
### `RadekOdhadu.new`

**ID:** `SYMBOL-b140388ca8a62551` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:128`

```dart
const RadekOdhadu({this.polozka, this.chyba, this.nazevZeVstupu})
```

Převezme data jednoho řádku kontroly.

**Vstupy, výsledek, účinky a meze:** Const konstruktor se třemi optional nullable poli. Žádná validace a zápis.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-98a7307297fa4618"></a>
### `rozebratNavrhAi`

**ID:** `SYMBOL-98a7307297fa4618` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:137`

```dart
List<RadekOdhadu> rozebratNavrhAi(Map<String, Object?> dokument)
```

Přemění položky návrhu na řádky ke kontrole bez tichého zahazování chybných.

**Vstupy, výsledek, účinky a meze:** Map dokument; items není List →[]. Jinak každý raw předá _radek a zachová pořadí. Sama neověřuje format/version ani celkový počet; obálku předem zpracoval asistent.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-d0aca0546cae6d6b"></a>
### `_radek`

**ID:** `SYMBOL-d0aca0546cae6d6b` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:147`

```dart
RadekOdhadu _radek(Object? raw)
```

Zvaliduje jednu raw položku a zachová její důvod odmítnutí.

**Vstupy, výsledek, účinky a meze:** OveritPolozku; jméno vezme jen ze string name mapy. Při neplatnosti vrátí chybu a jméno, jinak PolozkaOdhadu se základní porcí a zahrnuta=true. Bez I/O.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-a0389dc483d2f064"></a>
### `soucetSacharidu`

**ID:** `SYMBOL-a0389dc483d2f064` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:160`

```dart
({double? gramy, ChybaSacharidu? chyba}) soucetSacharidu(
  Iterable<PolozkaOdhadu> polozky,
)
```

Sečte zaokrouhlené sacharidy zahrnutých položek nebo vrátí konkrétní důvod.

**Vstupy, výsledek, účinky a meze:** Nejdřív filtr zahrnuta; prázdné →null/zadnaPolozka. První neznámé sacharidy →null/neznamePolozky. Jinak sečte gettery již zaokrouhlené po jednotlivých porcích, znovu round 0.1, potom zkontrolovatSacharidy. Při 0 či>500 vrátí i vypočtené gramy spolu s chybou.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-56684ddc615fae27"></a>
### `soucetSacharidu.@where:1`

**ID:** `SYMBOL-56684ddc615fae27` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:165`

```dart
(p)
```

Zahrne do součtu jen zaškrtnuté položky.

**Vstupy, výsledek, účinky a meze:** PolozkaOdhadu.zahrnuta; vyloučená neznámá položka neblokuje součet. Bez dalších pravidel.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-5f58f499ce203a4b"></a>
### `_soucetZnamych`

**ID:** `SYMBOL-5f58f499ce203a4b` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:179`

```dart
double? _soucetZnamych(Iterable<double?> hodnoty)
```

Sečte jedno makro jen tehdy, pokud je známé u všech předaných položek.

**Vstupy, výsledek, účinky a meze:** Iterable<double?>. První null →null, jinak součet a round 0.1. Prázdný vstup vrací 0; tento helper neověřuje rozsah ani finite.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-21cfa707ee2b1d8b"></a>
### `polozkaKataloguZOdhadu`

**ID:** `SYMBOL-21cfa707ee2b1d8b` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:188`

```dart
PolozkaKatalogu? polozkaKataloguZOdhadu(Iterable<PolozkaOdhadu> polozky)
```

Připraví jednu katalogovou položku za celé zahrnuté jídlo.

**Vstupy, výsledek, účinky a meze:** Bez zahrnutých →null. Jedna zachová jméno/jednotku a snědenou porci; více spojí jména, dá 1 porce a nulově nerozšiřované součty maker. Potom zkontrolovatHodnoty a vycistitNazev, při chybě null. Nevolá meal limit 500g ani nevyžaduje známé sacharidy; použitelný návrh dávky kontroluje soucetSacharidu samostatně. Neprovádí serverový import.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-216fe13b3d5eec8c"></a>
### `polozkaKataloguZOdhadu.@where:1`

**ID:** `SYMBOL-216fe13b3d5eec8c` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:196`

```dart
(p)
```

Vybere zahrnuté položky pro společnou katalogovou položku.

**Vstupy, výsledek, účinky a meze:** Podmínka zahrnuta, beze změny hodnot a bez I/O.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-4db44e4146148e3c"></a>
### `polozkaKataloguZOdhadu.@map:1`

**ID:** `SYMBOL-4db44e4146148e3c` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:214`

```dart
(p)
```

Vybere nazev jednotlivých zahrnutých položek pro společný katalogový záznam.

**Vstupy, výsledek, účinky a meze:** Pro každou p vrací p.nazev. Název se spojí zvláštním helperem, číselné hodnoty se předávají součtu, který zachová null. Samotný callback nezapisuje a nepřepočítává dávku.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-6e8044c9435bdc8c"></a>
### `polozkaKataloguZOdhadu.@map:2`

**ID:** `SYMBOL-6e8044c9435bdc8c` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:217`

```dart
(p)
```

Vybere gramyPorce jednotlivých zahrnutých položek pro společný katalogový záznam.

**Vstupy, výsledek, účinky a meze:** Pro každou p vrací p.gramyPorce. Název se spojí zvláštním helperem, číselné hodnoty se předávají součtu, který zachová null. Samotný callback nezapisuje a nepřepočítává dávku.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-c18e639997efbd5a"></a>
### `polozkaKataloguZOdhadu.@map:3`

**ID:** `SYMBOL-c18e639997efbd5a` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:218`

```dart
(p)
```

Vybere sacharidy jednotlivých zahrnutých položek pro společný katalogový záznam.

**Vstupy, výsledek, účinky a meze:** Pro každou p vrací p.sacharidy. Název se spojí zvláštním helperem, číselné hodnoty se předávají součtu, který zachová null. Samotný callback nezapisuje a nepřepočítává dávku.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-9aa08cd748465bd8"></a>
### `polozkaKataloguZOdhadu.@map:4`

**ID:** `SYMBOL-9aa08cd748465bd8` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:219`

```dart
(p)
```

Vybere kcal jednotlivých zahrnutých položek pro společný katalogový záznam.

**Vstupy, výsledek, účinky a meze:** Pro každou p vrací p.kcal. Název se spojí zvláštním helperem, číselné hodnoty se předávají součtu, který zachová null. Samotný callback nezapisuje a nepřepočítává dávku.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-cf5f5b0991af4e91"></a>
### `polozkaKataloguZOdhadu.@map:5`

**ID:** `SYMBOL-cf5f5b0991af4e91` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:220`

```dart
(p)
```

Vybere bilkoviny jednotlivých zahrnutých položek pro společný katalogový záznam.

**Vstupy, výsledek, účinky a meze:** Pro každou p vrací p.bilkoviny. Název se spojí zvláštním helperem, číselné hodnoty se předávají součtu, který zachová null. Samotný callback nezapisuje a nepřepočítává dávku.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-03a861d1744eedd2"></a>
### `polozkaKataloguZOdhadu.@map:6`

**ID:** `SYMBOL-03a861d1744eedd2` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:221`

```dart
(p)
```

Vybere tuky jednotlivých zahrnutých položek pro společný katalogový záznam.

**Vstupy, výsledek, účinky a meze:** Pro každou p vrací p.tuky. Název se spojí zvláštním helperem, číselné hodnoty se předávají součtu, který zachová null. Samotný callback nezapisuje a nepřepočítává dávku.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-32869b6a27c775b7"></a>
### `polozkaKataloguZOdhadu.@map:7`

**ID:** `SYMBOL-32869b6a27c775b7` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:222`

```dart
(p)
```

Vybere vlaknina jednotlivých zahrnutých položek pro společný katalogový záznam.

**Vstupy, výsledek, účinky a meze:** Pro každou p vrací p.vlaknina. Název se spojí zvláštním helperem, číselné hodnoty se předávají součtu, který zachová null. Samotný callback nezapisuje a nepřepočítává dávku.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-fc9c4575ae266fcf"></a>
### `nazevSlozenehoJidla`

**ID:** `SYMBOL-fc9c4575ae266fcf` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:240`

```dart
String nazevSlozenehoJidla(Iterable<String> nazvy)
```

Spojí názvy částí jídla a omezí délku celkového názvu.

**Vstupy, výsledek, účinky a meze:** Trim každého jména, vynechat prázdné, join " + ". Do 120 runes ponechá; delší vezme prvních 119, trimRight a připojí výpustku. Unicode surrogate pár nerozdělí. Samotné bezpečnostní či minimální délkové pravidlo neprovádí.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-433b8d71a5bb010c"></a>
### `nazevSlozenehoJidla.@map:1`

**ID:** `SYMBOL-433b8d71a5bb010c` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:242`

```dart
(n)
```

Odstraní okrajové mezery jednoho názvu před spojením.

**Vstupy, výsledek, účinky a meze:** String.trim; vnitřní text ponechá. Bez I/O.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-a5f95fd136912296"></a>
### `nazevSlozenehoJidla.@where:1`

**ID:** `SYMBOL-a5f95fd136912296` · **Umístění:** `mobile/lib/core/nutrition/rychle_jidlo.dart:242`

```dart
(n)
```

Vynechá po trim prázdnou část názvu.

**Vstupy, výsledek, účinky a meze:** IsNotEmpty; nenahrazuje validaci celého názvu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

## Modul `mobile/lib/core/services/zapis_rychleho_jidla.dart`

<a id="symbol-11b8f565822d8adb"></a>
### `StavUlozeniKatalogu`

**ID:** `SYMBOL-11b8f565822d8adb` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:37`

```dart
enum StavUlozeniKatalogu
```

Rozliší výsledek volitelného uložení do katalogu od samotného záznamu jídla.

**Vstupy, výsledek, účinky a meze:** Enum neukladano,ulozeno,uzExistuje,odmitnuto,nepodarilo. Ani ulozeno nepotvrzuje synchronizaci místního eventu; neúspěch katalogu může doprovázet úspěšný event.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-e44f5719236f0caf"></a>
### `VysledekZapisuJidla`

**ID:** `SYMBOL-e44f5719236f0caf` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:56`

```dart
class VysledekZapisuJidla
```

Vrátí vazbu na uložený výskyt jídla a výsledek katalogové volby.

**Vstupy, výsledek, účinky a meze:** MealEventLocalUuid, katalog, optional lokalniMealId a duvodKatalogu. LokalniMealId se vrací pouze u ručně založené lokální katalogové položky; záporné serverové ID AI není zde vráceno jako lokální PK.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-2b104f76c9c24188"></a>
### `VysledekZapisuJidla.new`

**ID:** `SYMBOL-2b104f76c9c24188` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:59`

```dart
const VysledekZapisuJidla({
    required this.mealEventLocalUuid,
    required this.katalog,
    this.lokalniMealId,
    this.duvodKatalogu,
  })
```

Sestaví úspěšně dokončený výsledek zápisové metody.

**Vstupy, výsledek, účinky a meze:** Const required UUID/katalog, dvě optional nullable pole. Bez potvrzení sítě nebo dodatečné validace.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-e83767f35c80800e"></a>
### `RychleJidlo`

**ID:** `SYMBOL-e83767f35c80800e` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:77`

```dart
class RychleJidlo
```

Přenáší již zkontrolované údaje o snědeném jídle.

**Vstupy, výsledek, účinky a meze:** Název,sacharidy za celou snědenou porci,čas; porce default 1, jednotka porce, poznámka/makra/hmotnost nullable. Nejde o hodnoty na 100g ani nový výpočet dávky. Typ nesám vynucuje meze.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-00fe29b88b6528d5"></a>
### `RychleJidlo.new`

**ID:** `SYMBOL-00fe29b88b6528d5` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:80`

```dart
const RychleJidlo({
    required this.nazev,
    required this.sacharidyG,
    required this.cas,
    this.porce = 1,
    this.jednotka = 'porce',
    this.poznamka,
    this.kcal,
    this.bilkoviny,
    this.tuky,
    this.vlaknina,
    this.gramyPorce,
  })
```

Převezme hodnoty pro katalog a výskyt jídla.

**Vstupy, výsledek, účinky a meze:** Const required nazev/sacharidyG/cas, optional porce/jednotka/note/makra/mass. Bez normalizace či validace; UI musí ověřit čísla před vytvořením.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-bcbd0bfc05a9c10f"></a>
### `ZapisRychlehoJidla`

**ID:** `SYMBOL-bcbd0bfc05a9c10f` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:114`

```dart
class ZapisRychlehoJidla
```

Koordinuje volitelný katalog, místní výskyt a frontu synchronizace.

**Vstupy, výsledek, účinky a meze:** Má DB,userId,optional importer a sync callback. Katalog vzniká před eventovou transakcí, takže celé jídlo+katalog není jedna transakce. Žádný dávkový server se zde nevolá.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-bdb017b3e91bc611"></a>
### `ZapisRychlehoJidla.new`

**ID:** `SYMBOL-bdb017b3e91bc611` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:116`

```dart
ZapisRychlehoJidla({
    required AppDatabase db,
    required int userId,
    MealCatalogApiClient? api,
    ImportovatPolozkuAi? importovatAi,
    Future<void> Function()? spustitSync,
  })  : _db = db,
        _userId = userId,
        _importovatAi = importovatAi ??
            (api == null
                ? null
                : (doc) => api.importovat(
                      doc,
                      dryRun: false,
                      zdroj: kZdrojImportuAi,
                    )),
        _spustitSync = spustitSync
```

Zapojí DB a volitelnou cestu AI importu či spuštění sync.

**Vstupy, výsledek, účinky a meze:** Povinné db/userId. Explicitní importovatAi má přednost před api; bez obou je null. Při api sestaví callback importovat(doc,dryRun:false,zdroj:ai). Konstruktorem se nic neodesílá.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-a90d79c773d5dce7"></a>
### `ZapisRychlehoJidla.new.@callback:1`

**ID:** `SYMBOL-a90d79c773d5dce7` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:127`

```dart
(doc)
```

Předá jednu AI katalogovou obálku skutečnému importnímu klientu.

**Vstupy, výsledek, účinky a meze:** Api.importovat s dryRun=false a kZdrojImportuAi. Případné chyby zachytí až zapsatZAi; tento adapter nevolá běžné vytvoření manual položky.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-6e2124fde5b9fbe3"></a>
### `ZapisRychlehoJidla.zapsatRucne`

**ID:** `SYMBOL-6e2124fde5b9fbe3` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:139`

```dart
Future<VysledekZapisuJidla> zapsatRucne(
    RychleJidlo jidlo, {
    required bool doKatalogu,
  })
```

Zapíše ruční jídlo a podle volby předtím vytvoří lokální katalogovou položku.

**Vstupy, výsledek, účinky a meze:** RychleJidlo a required doKatalogu. True nejprve insertMeal s source manual, současným časem a stejnými hodnotami porce/maker; poté _zapsatZaznam s lokální PK, jinak 0. Výjimky propouští. Neprovádí deduplikaci názvu; selhání pozdějšího eventu neodstraňuje již vložený katalog.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-e5ed9a61e3a6a210"></a>
### `ZapisRychlehoJidla.zapsatZAi`

**ID:** `SYMBOL-e5ed9a61e3a6a210` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:175`

```dart
Future<VysledekZapisuJidla> zapsatZAi(
    RychleJidlo jidlo, {
    PolozkaKatalogu? polozkaKatalogu,
  })
```

Zkusí uložit jednu AI položku serverově a následně vždy připraví samostatný místní výskyt.

**Vstupy, výsledek, účinky a meze:** Optional PolozkaKatalogu. Bez ní neukladano. Bez importeru nepodarilo; jinak obálka format/version/items, první řádek výsledku: created+kladné ID →záporné serverové ID, duplicate →uzExistuje bez vazby, rejected →důvod bez vazby. Created bez platnéhoID stále ulozeno, ale event 0. Filled/prázdný/neznámý →nepodarilo. Chyby importu zachytí; DB event chyby propouští a import nevrací zpět.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-684243c3b21231cb"></a>
### `ZapisRychlehoJidla._zapsatZaznam`

**ID:** `SYMBOL-684243c3b21231cb` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:231`

```dart
Future<String> _zapsatZaznam(RychleJidlo j, {required int mealId})
```

Vloží výskyt i požadavek synchronizace v jednom požadavku na DB transakci.

**Vstupy, výsledek, účinky a meze:** RychleJidlo a int mealId. Nové UUIDv4 a současný čas, trim poznámky/prázdná→null. Transakce insertEvent pak enqueue(create,meal_event). Po jejím dokončení volá sync bez await s catchError na vrácené Future. Synchronní throw callbacku však uniká po commitu. Neobsahuje ochranu opakování ani generační kontrolu účtu.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-74b97c63bf069554"></a>
### `ZapisRychlehoJidla._zapsatZaznam.@transaction:1`

**ID:** `SYMBOL-74b97c63bf069554` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:236`

```dart
()
```

Sváže nový výskyt s odchozí frontou.

**Vstupy, výsledek, účinky a meze:** InsertEvent s identitou, ID, názvovým a výživovým snímkem a časy; pak enqueue stejného UUID. Žádné násobení carbs porcí: jsou již za celé jídlo. Hmotnost porce se neukládá do výživového snímku eventu v tomto těle. Atomicitu poskytuje AppDatabase.transaction; nosič zaznamenal umístění obou volání.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-3edc94848ee6502d"></a>
### `ZapisRychlehoJidla._zapsatZaznam.@catchError:1`

**ID:** `SYMBOL-3edc94848ee6502d` · **Umístění:** `mobile/lib/core/services/zapis_rychleho_jidla.dart:267`

```dart
(Object e)
```

Zaloguje asynchronní neúspěch spuštěného sync.

**Vstupy, výsledek, účinky a meze:** Object e →debugPrint. Nepřidá další frontu ani nezvrátí event. Nechytí chybu vyhozenou před vrácením Future ze sync().

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

## Modul `mobile/lib/core/nutrition/meal_catalog_format.dart`

<a id="symbol-b1c11113d19fb018"></a>
### `VysledekPolozky`

**ID:** `SYMBOL-b1c11113d19fb018` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:732`

```dart
class VysledekPolozky
```

Přenáší jeden výsledek serverového importu, včetně možného ID katalogového jídla.

**Vstupy, výsledek, účinky a meze:** Index,stav a nullable název/důvod/pole/mealId, seznam doplněných polí. Stav a ID jsou oddělené; created může nemít ID u starší odpovědi. Není to lokální PK. SouhrnImportu rekonstruuje výsledky bez přenesení mealId, přímý writer čte původní odpověď.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-d56e6ec885a22391"></a>
### `VysledekPolozky.new`

**ID:** `SYMBOL-d56e6ec885a22391` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:735`

```dart
const VysledekPolozky({
    required this.index,
    required this.stav,
    this.nazev,
    this.kodDuvodu,
    this.duvod,
    this.pole,
    this.doplnenaPole = const [],
    this.mealId,
  })
```

Převezme jeden řádek importu.

**Vstupy, výsledek, účinky a meze:** Const required index/stav; mealId a další texty defaultnull, doplnenaPole default[]. Bez validace kladnosti, známého stavu a I/O.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-3ab38fd869c76582"></a>
### `VysledekPolozky.zeServeru`

**ID:** `SYMBOL-3ab38fd869c76582` · **Umístění:** `mobile/lib/core/nutrition/meal_catalog_format.dart:746`

```dart
factory VysledekPolozky.zeServeru(Map<String, dynamic> m)
```

Přečte JSON řádek importu a zachová číselné meal_id.

**Vstupy, výsledek, účinky a meze:** Index num?→toInt/default−1 (chybný typ může vyhodit). Stav string jinak rejected; textová pole jen String; filled_fields filtr String. MealId pouze num→toInt, jinaknull: řetězec se neparsuje, desetinné číslo se ořízne, záporné projde. Kladnost pro vazbu kontroluje zapsatZAi.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

## Modul `mobile/lib/presentation/pages/quick_add/quick_add_state.dart`

<a id="symbol-93b82bfe9e1a22d7"></a>
### `QuickAddStatus`

**ID:** `SYMBOL-93b82bfe9e1a22d7` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_state.dart:5`

```dart
enum QuickAddStatus
```

Rozlišuje průběh místního uložení jídla.

**Vstupy, výsledek, účinky a meze:** idle, saving, saved, error; nevypovídá samostatně o dokončené synchronizaci nebo návrhu dávky.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-a20e4ac27ce0c69e"></a>
### `QuickAddState`

**ID:** `SYMBOL-a20e4ac27ce0c69e` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_state.dart:7`

```dart
class QuickAddState
```

Drží katalog, filtr, formulář a stav rychlého přidání.

**Vstupy, výsledek, účinky a meze:** Final odkazy na seznamy, nikoli hluboké kopie. Nově filtruje normalizovanými slovy odpovidaHledani; kategorie/oblíbené omezují zdrojový stream jinde. Nullable vybrané jídlo a další hodnoty zachovává copyWith.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-461bb735de109489"></a>
### `QuickAddState.new`

**ID:** `SYMBOL-461bb735de109489` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_state.dart:21`

```dart
QuickAddState({
    this.meals = const [],
    this.categories = const [],
    this.selectedCategoryId,
    this.selectedMeal,
    this.portionValue = 1.0,
    this.portionUnit = 'porce',
    DateTime? eventTime,
    this.note = '',
    this.status = QuickAddStatus.idle,
    this.errorMessage,
    this.showFavorites = false,
    this.searchQuery = '',
  }) : eventTime = eventTime ?? DateTime.now()
```

Vytvoří výchozí nebo předaný formulář.

**Vstupy, výsledek, účinky a meze:** Default prázdné seznamy, nic vybráno,1porce, čas nyní, prázdná poznámka/hledání, idle a showFavorites=false. Neprovádí validaci ani uložení; čas se v testu nahradil pevnými hodinami.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-ba4bb031a3790d5f"></a>
### `QuickAddState.filteredMeals`

**ID:** `SYMBOL-ba4bb031a3790d5f` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_state.dart:36`

```dart
List<MealEntity> get filteredMeals
```

Vybere jídla, jejichž normalizovaný název obsahuje všechna slova hledání.

**Vstupy, výsledek, účinky a meze:** Přesně prázdný searchQuery vrací původní meals. Jiný dotaz vytvoří nový list přes odpovidaHledani, ignoruje podporovanou diakritiku/velikost a pořadí slov. Normalizovaně prázdný dotaz také propustí vše, ale vrátí novou kolekci.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-2d60dadc3ec33dc1"></a>
### `QuickAddState.filteredMeals.@where:1`

**ID:** `SYMBOL-2d60dadc3ec33dc1` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_state.dart:42`

```dart
(m)
```

Použije společné hledání na jeden katalogový název.

**Vstupy, výsledek, účinky a meze:** OdpovidaHledani(m.name,searchQuery). Nečte makra, nepřepisuje výběr a nepřidává síťový dotaz.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).

<a id="symbol-2c80eff966099c59"></a>
### `QuickAddState.copyWith`

**ID:** `SYMBOL-2c80eff966099c59` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_state.dart:45`

```dart
QuickAddState copyWith({
    List<MealEntity>? meals,
    List<MealCategoryEntity>? categories,
    int? Function()? selectedCategoryId,
    MealEntity? Function()? selectedMeal,
    double? portionValue,
    String? portionUnit,
    DateTime? eventTime,
    String? note,
    QuickAddStatus? status,
    String? Function()? errorMessage,
    bool? showFavorites,
    String? searchQuery,
  })
```

Vytvoří nový stav se zvolenými změnami.

**Vstupy, výsledek, účinky a meze:** Běžné null parametry ponechají starou hodnotu. selectedCategoryId, selectedMeal a errorMessage mají nullable callback, aby šlo rozlišit ponechat od vymazat. Seznamy nejsou kopírovány. Výslovné note="" poznámku smaže, note=null ji zachová.

**Souvislosti:** [Přesný tok výživy, katalogu a místního eventu](../../technika/rychle-jidlo.md), [rovnice a omezení sacharidů](../../medicina/sacharidy-rychleho-jidla.md), [import katalogu](../../technika/mobilni-katalog-format.md).



**Platnost dotčených zdrojů:** celé změněné moduly byly porovnány 22. října 2026. Starší identity a důkazy nezměněných větví zůstávají zachované. [Přesný rozsah nové kontroly](../../vyvoj/overeni-dokumentace.md#overeni-import-vice-bloku).
