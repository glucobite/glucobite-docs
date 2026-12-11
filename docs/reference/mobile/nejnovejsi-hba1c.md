# Nejnovější HbA1c: výběr, text a souhrnná karta

[Reference](../README.md) · [Průchod souhrnem](../../technika/hba1c-souhrn.md) · [Karta pacienta](../../uzivatel/karta-pacienta.md)

Úplný výklad deseti definic současného nejnovejsi_hba1c.dart. Výběr je čistě čtecí, bez konverze jednotek. Původní funkce a build měly syntetické řádky a záznamové widgety; nejde o Flutter render ani klinickou validaci.

## Modul `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart`

<a id="symbol-3ebe8e71e37d8763"></a>
### `ZdrojHba1c`

**ID:** `SYMBOL-3ebe8e71e37d8763` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:17`

```dart
enum ZdrojHba1c
```

Pojmenuje původ vybrané hodnoty HbA1c.

**Vstupy, výsledek, účinky a meze:** kartaPacienta označuje laboratorní řádek labs/results, profil místní Hba1cRow. Enum neříká nic o správnosti hodnoty ani dokončené synchronizaci.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

<a id="symbol-86bae43df1809736"></a>
### `NejnovejsiHba1c`

**ID:** `SYMBOL-86bae43df1809736` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:19`

```dart
class NejnovejsiHba1c
```

Přenáší vybranou hodnotu, jednotku, datum a původ do souhrnné karty.

**Vstupy, výsledek, účinky a meze:** Nese double, text jednotky, DateTime a ZdrojHba1c. Nevynucuje meze, konečnost, shodu jednotek ani stáří výsledku.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

<a id="symbol-7c76c3ba2f6480f1"></a>
### `NejnovejsiHba1c.new`

**ID:** `SYMBOL-7c76c3ba2f6480f1` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:20`

```dart
const NejnovejsiHba1c({
    required this.hodnota,
    required this.jednotka,
    required this.datum,
    required this.zdroj,
  })
```

Sestaví nosič vybraného výsledku ze čtyř povinných argumentů.

**Vstupy, výsledek, účinky a meze:** Const konstruktor neprovádí výběr, převod jednotek, validaci, DB ani síť.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

<a id="symbol-dbdbb9f53a9b4091"></a>
### `_den`

**ID:** `SYMBOL-dbdbb9f53a9b4091` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:33`

```dart
DateTime _den(DateTime d)
```

Převede okamžik na jeho místní kalendářní den pro mezizdrojové porovnání.

**Vstupy, výsledek, účinky a meze:** Nejprve toLocal, potom nový DateTime(year,month,day). Nejde o UTC půlnoc ani rozdíl celých 24 hodin; kalendářní den může záviset na pásmu telefonu.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

<a id="symbol-cc1a89d7fc40f564"></a>
### `nejnovejsiHba1c`

**ID:** `SYMBOL-cc1a89d7fc40f564` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:38`

```dart
NejnovejsiHba1c? nejnovejsiHba1c({
  required List<Map<String, dynamic>> labs,
  Hba1cRow? profil,
})
```

Vybere jednu souhrnnou hodnotu z laboratoře a z profilu podle jejich dat.

**Vstupy, výsledek, účinky a meze:** V labs přijímá test_code po trim/lowercase pouze hba1c, numerickou nenull value a parsovatelný taken_at. Uvnitř labs vyhraje nejnovější přesný okamžik; při přesné shodě zůstane první řádek. Unit trimuje, null mění na prázdný text. Profil používá value, measuredAt a pevný štítek %. Když jeden zdroj chybí, vrátí druhý; oba chybějí → null. Mezi dvěma známými zdroji vyhraje novější místní DEN, shoda dne vždy laboratoř, i když má profil pozdější čas. Nic neslučuje, neukládá a nepřevádí hodnoty ani jednotky. Přímé casty očekávají správné typy mapy; jejich porušení může vyhodit výjimku. Není zde fyziologická validace, strop stáří ani zákaz budoucího data.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

<a id="symbol-d79e189b528d4ecc"></a>
### `_cislo`

**ID:** `SYMBOL-d79e189b528d4ecc` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:73`

```dart
String _cislo(double v)
```

Připraví číselný text pro malý souhrn HbA1c.

**Vstupy, výsledek, účinky a meze:** Přesné celé double zobrazí bez desetinného místa, jinak jednu desetinu a pevnou čárku. Nevrací zaokrouhlenou hodnotu do evidence. Nemá parametr jazyka ani kontrolu klinického rozsahu.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

<a id="symbol-370fa5a1e1515092"></a>
### `textNejnovejsihoHba1c`

**ID:** `SYMBOL-370fa5a1e1515092` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:78`

```dart
String textNejnovejsihoHba1c(NejnovejsiHba1c? h, AppLocalizations l10n)
```

Složí číslo s jednotkou, místním datem a lokalizovaným označením zdroje.

**Vstupy, výsledek, účinky a meze:** Null vrátí u14Hba1cZadna, jinak _cislo, neprázdnou jednotku, den.měsíc.rok po toLocal a zdroj Karta/profil. Text jednotky nijak neopravuje. Pevný číselný a datumový formát je oddělený od lokalizovaných vět. Samotný helper nezná stav nedostupného profilu; ten řeší obal karty.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

<a id="symbol-2864892bdbdcacc8"></a>
### `NejnovejsiHba1cKarta`

**ID:** `SYMBOL-2864892bdbdcacc8` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:91`

```dart
class NejnovejsiHba1cKarta
```

Zobrazí souhrn nahoře v záložce Hodnoty Karty pacienta.

**Vstupy, výsledek, účinky a meze:** Stateless prezentace přijímá vybraný nosič a oddělený flag nedostupného profilu. Nemá tap akci, načítání, převod ani zápis.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

<a id="symbol-c7ae755d89ec3f1c"></a>
### `NejnovejsiHba1cKarta.new`

**ID:** `SYMBOL-c7ae755d89ec3f1c` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:93`

```dart
const NejnovejsiHba1cKarta({
    super.key,
    required this.hba1c,
    this.profilNedostupny = false,
  })
```

Předá souhrnu nullable hba1c a příznak dostupnosti profilu.

**Vstupy, výsledek, účinky a meze:** hba1c je povinný argument, může být null; profilNedostupny default false. Key je volitelný. Konstruktor sám neví, zda se oba zdroje podařilo načíst.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

<a id="symbol-0d858f95963e8b05"></a>
### `NejnovejsiHba1cKarta.build`

**ID:** `SYMBOL-0d858f95963e8b05` · **Umístění:** `mobile/lib/presentation/pages/labs/nejnovejsi_hba1c.dart:104`

```dart
Widget build(BuildContext context)
```

Sestaví nadpis, vybranou hodnotu či pomlčku a případné vysvětlení chybějícího profilu.

**Vstupy, výsledek, účinky a meze:** Používá současné AppLocalizations a Theme. Jen při hba1c=null a profilNedostupny=true ukáže samotné — místo tvrzení, že hodnota není ani v jednom zdroji. Při dostupném výsledku jej zachová i s varováním profilu. Flag vždy přidá u14Hba1cProfilNedostupny. Karta i text mají stabilní klíče u14_hba1c_nejnovejsi a u14_hba1c_nejnovejsi_text. Původní build byl vykonán se záznamovými widgety, nikoli ve Flutter layoutu.

**Souvislosti:** [Průchod souhrnem](../../technika/hba1c-souhrn.md) popisuje dvě evidence, místní den, jednotky a neznámý profil. [Laboratorní meze](../../medicina/laboratorni-meze.md) jsou jiná pravidla; výběr nejnovějšího není posouzení odchylky.

